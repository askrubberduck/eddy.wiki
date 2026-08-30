You have a scope and a component tree, and you would like the second to re-render when the first
changes — without a context provider per domain, and without a selector that fires on every action
in the store.

`@askrubberduck/eddy/react` is the shipped binding. Hooks are built from a scope rather than
imported loose, so they only accept domains that scope actually hosts and a typo is a compile error
instead of an undefined at runtime.

It starts at `src/react.ts#createScopeHooks`, requires React 18, and exports:

```ts
createScopeHooks
shallowEqual
type ScopeHooks
```

There are no free `useDomain` or `useEmit` exports. Hooks come from a scope factory because the scope,
not the global type registry, knows which domains it actually hosts.

## Create hooks

```tsx
import { createScope } from '@askrubberduck/eddy'
import { createScopeHooks } from '@askrubberduck/eddy/react'
import { cart, session } from './domains'

export const appScope = createScope({
  name: 'app',
  domains: [cart, session],
})

export const { ScopeProvider, useScope, useDomain, useDomainValue, useEmit } = createScopeHooks(appScope)
```

The factory captures two things:

- the hosted domain-name union, so unhosted reads and emits fail at compile time;
- a React context whose default value is `appScope`.

A single-scope application needs no provider. A subtree using another scope with the same hosted
domain set does:

```tsx
<ScopeProvider scope={previewScope}>
  <Preview />
</ScopeProvider>
```

A different domain set needs a different hook factory. Widening the provider type to accept anything
would remove the reason the factory exists.

## Hooks

### `useScope`

```ts
const scope = useScope()
```

Returns the current provider scope or the factory scope. Use it when a component needs `on`,
`subscribe`, `name`, or another scope method. `useEmit` is clearer when emission is the only need.

### `useDomain`

```tsx
function CartSummary() {
  const cart = useDomain('cart')
  return (
    <output>
      {cart.itemCount} items — {cart.total}
    </output>
  )
}
```

Returns the whole readable domain: written fields and views. It re-renders when that domain's object
identity changes. Scope subscriptions are broad, but `useSyncExternalStore` ignores notifications
whose snapshot reference is unchanged, so another domain moving does not re-render this component.

This relies directly on the core reference-stability contract in [[Views]]. There is no second
memo wrapped around `scope.read`.

### `useDomainValue`

```tsx
const total = useDomainValue('cart', state => state.total)
const summary = useDomainValue('cart', state => ({ count: state.itemCount, total: state.total }))
```

Signature:

```ts
useDomainValue(domain, selector, (isEqual = shallowEqual))
```

The hook caches the source state reference, selector identity, comparator identity, and selected
value. When recomputation produces an equal result, it returns the previous result reference so
`useSyncExternalStore` sees a stable snapshot.

Selector identity matters because selectors close over props:

```tsx
const item = useDomainValue('cart', state => state.items.find(item => item.id === id))
```

When `id` changes, the inline selector changes and is run against the current state even if the store
did not move. Memoising only by state would return the old item—a tiny optimisation with the charming
property of being wrong.

The cached value is reused **only when the selector and the comparator are both the same functions
as last time**. An inline selector is a new function on every render, so it recomputes rather than
reusing a value some other identity produced — which is also what stops a render React discarded
handing its result to the one that commits. The same is true of an inline comparator, since the
comparator is part of the same identity.

The consequence is that an inline selector returning a fresh object is not reference-stable across
renders. Where that matters, make the identity stable:

```tsx
const summarise = useCallback((state: CartState) => ({ total: state.subtotal }), [])
const summary = useDomainValue('cart', summarise)
```

A selector defined outside the component is already stable and needs nothing.

`shallowEqual` uses `Object.is` for identity and primitives. It compares plain objects and arrays by
their own enumerable string and symbol keys, one level deep, and compares array `length` as well —
holes are not enumerable, so `[1]` and `[1, <hole>]` present the same keys and are separated only by
length. Distinct `Date`, `Map`, `Set`, `RegExp`,
class, and other non-plain instances are unequal. Supply a comparator when the selected value needs a
different rule.

### `useEmit`

```tsx
function ClearCart() {
  const emit = useEmit()
  return <button onClick={() => void emit('cart.clear')}>Clear</button>
}
```

Returns the active scope's stable `emit` function, narrowed to hosted domains.

Commands return rejecting promises. If a component needs the error, catch it. If a command stage
already records the error in state, still attach a rejection handler so the host does not receive an
unhandled rejection:

```tsx
onClick={() => {
  void emit('cart.checkout').catch(error => report(error))
}}
```

`void` silences a lint rule. It does not settle a promise.

## Instances

A domain declared `instanced: true` is held once per instance rather than once per scope. Its
`state` is what **one** instance holds; the scope keeps as many as are live. `useDomainInstance`
takes one, owned by the mount:

```tsx
function UploadDialog({ albumId }: { albumId: string }) {
  const [upload, emit] = useDomainInstance('upload', albumId)

  return <button onClick={() => void emit('upload.start').catch(report)}>Upload {upload.files}</button>
}
```

Pass an id when something outside owns the identity — a row key or a server-issued token — and two
mounts naming the same id share one instance deliberately. Omit it and the mount gets its own. An id
is an opaque, non-empty application string, not a diagnostic key; it may be sensitive. Eddy uses it
to address state but does not put it in metadata-only error reports, debug records, or orphan-fold
causes. `__proto__` is excluded because the aggregate is plain state and that key cannot safely
round-trip through ordinary object consumers.

Properties:

- state exists on the first render; the instance is seeded on first use;
- every handle is one lease. Two handles naming the same id share state, and disposing either one
  leaves it alive until the last lease is disposed;
- `useDomainInstance` holds one lease for each committed mount. Unmount releases it; changing the id
  releases the old lease and acquires the new one;
- the identity travels **on the action**, so a command's terminal stages fold back into the instance
  it was emitted from — there is no registry to register with and nothing to unregister;
- `emit` keeps one identity for the life of the mount;
- a command already in flight when the instance is disposed still settles its caller's promise with
  the handler's real outcome. Only the fold is dropped, and the drop is reported once.

**The instance lives in the scope the provider supplies, not a private one.** That is the point, and
it is what the previous `useLocalDomain` could not do: an instanced domain declares `uses` and reads
its neighbours, folds in the same transaction as every other domain, and survives being hidden and
shown again. Shared state is a separate domain — the unit this library already has for it — so an
instanced domain needs no second seed and no second action map.

An instanced domain may not declare views. A view derives from one readable state, and this has one
per instance; derive in the reader, or hold the derived value in a domain that is not instanced.

Domain-level reads always answer the aggregate of live instances:

```ts
scope.read('upload') // Readonly<Record<string, Readable<'upload'>>>
useDomain('upload') // the same aggregate
ctx.read('upload') // the same aggregate, including inside an upload command
```

`readServer`, `getState`, and `useDomainValue` follow the same rule. Only
`scope.instance('upload', id).read()`, `useDomainInstance`, and a command's own `ctx.state` answer
with one instance.

Taking a handle directly through `scope.instance` publishes a newly created key immediately.
React cannot notify external-store subscribers during render, so `useDomainInstance` prepares its
first snapshot without changing the scope, then acquires and publishes the lease after commit.
Aggregate subscribers therefore learn of the instance at commit, and a render React abandons never
adds a live key.

## SSR and hydration

Use one scope per request, pass it through `ScopeProvider`, serialize written state, and construct the
client scope with that payload as `preloadedState`.

```tsx
// server
const requestScope = createScope({ domains: [cart, session] })
await requestScope.emit('cart.load', { userId })

const html = renderToString(
  <ScopeProvider scope={requestScope}>
    <App />
  </ScopeProvider>,
)

const payload = {
  cart: { items: requestScope.read('cart').items },
  session: { userId: requestScope.read('session').userId },
}
```

```tsx
// client
const clientScope = createScope({
  domains: [cart, session],
  preloadedState: payload,
  serverRender: 'hydrate',
})

hydrateRoot(
  document.getElementById('root')!,
  <ScopeProvider scope={clientScope}>
    <App />
  </ScopeProvider>,
)
```

Both providers are required. The factory scope is a valid fallback, so React cannot detect that a
request scope was created and then left beside the tree like an unused fire extinguisher.

On the client, `serverRender: 'hydrate'` captures the initial assembled state for `readServer`. React
uses it as `getServerSnapshot` during hydration while `read` remains free to advance. This prevents a
store update during hydration from making React compare the server DOM with a state the server never
rendered.

**`preloadedState` alone does not do this**, and must not: seeding a cart from `localStorage` is not
a server render, and pinning `readServer` for it hands React a baseline nothing produced. Declaring
`'hydrate'` is what pins. Omitting it while hydrating is the mismatch this section exists to prevent
— run without it, the same payload produced two recoverable hydration errors and replaced the server
DOM instead of adopting it.

Serialize written fields only. Views recompute. Validate and safely embed the payload; React binding
code does not sanitize a script tag on the application's behalf.

## Notification behaviour

- `useDomain` re-renders on a changed domain snapshot.
- `useDomainValue` re-renders on a changed selected value under its comparator.
- One command can cause separate invocation and outcome notifications.
- React may batch renders according to its own scheduler; eddy has no batching API.
- Selector and comparator functions run during render through `getSnapshot`; keep them pure.

## Ownership rules

- Dispose scopes created for a bounded subtree or request.
- Do not dispose a module-level application scope while components still use its hooks.
- A provider scope must host the same domain set as the factory type.
- Do not mutate values returned by hooks. Development freezing is a diagnostic, not an API.
- Handle command promises.

The runnable component examples are in
[examples/shop/ui.tsx](https://github.com/askrubberduck/eddy/blob/main/examples/shop/ui.tsx).
