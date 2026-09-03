# React

The shipped binding, and the seam any other binding adapts. The duck's position on bindings: a
framework already has a reactivity layer, so a binding is three calls and no opinions.

```tsx
import { createScopeHooks } from '@askrubberduck/eddy/react'

export const { ScopeProvider, useScope, useDomain, useDomainValue, useEmit, useDomainInstance } =
  createScopeHooks(scope)
```

Hooks are built from a scope. That is what types them: `useDomain('cart')` compiles only for a
domain the scope hosts, and `useEmit()('cart.add', …)` only for an address it can dispatch. A
different scope of the same shape — a test's, a request's — is supplied through the provider and
the hooks accept it unchanged.

## `ScopeProvider`

```tsx
<ScopeProvider scope={requestScope}>
  <App />
</ScopeProvider>
```

Optional for the scope the hooks were built from, which is the default. Required when a subtree
needs a different one. The provider scope must host the same domains the factory scope did; the
types promise that and the runtime refuses an address the provided scope cannot answer.

## `useDomain`

```tsx
const cart = useDomain('cart')
```

The domain's readable state — written fields and views — re-rendering when the reference changes,
which is exactly when something in it moved. Through `useSyncExternalStore`, so a render never
tears across domains: every hook in one pass reads one committed root.

## `useDomainValue`

```tsx
const total = useDomainValue('cart', state => state.subtotal)
const summary = useDomainValue('cart', state => ({ n: state.items.length, total: state.subtotal }))
```

A selected value, re-rendering when the selection changes by the comparator — `shallowEqual` by
default, or the third argument. The hook caches on three identities: the state reference, the
selector, and the comparator. An inline selector is a new function every render and recomputes
every render, which is correct and cheap; `useCallback` buys stability back where a selector is
expensive.

`useSyncExternalStore` requires an equal snapshot to keep its reference, or it re-renders forever.
The cache is what keeps that promise for a selector that returns a fresh object.

## `useEmit`

```tsx
const emit = useEmit()
<button onClick={() => void emit('cart.clear')}>Clear</button>
```

The scope's `emit`, stable for the life of the provider. It returns the same promise `scope.emit`
does, so a handler that ignores a command's rejection has an unhandled rejection; attach a
`.catch` or await it. `void` is for reducers you have decided cannot fail.

`useEmit` refuses an instanced domain's address at the type: a scope-level emit names no instance.
Those come from `useDomainInstance`.

## `useDomainInstance`

```tsx
function DraftEditor({ id }: { id?: string }) {
  const [draft, emit] = useDomainInstance('draft', id)
  return <textarea value={draft.text} onChange={e => void emit('draft.type', e.target.value)} />
}
```

One instance of an instanced domain ([[Domains#instanced-domains]]), owned by this mount and living
in the provider's scope, so it reads neighbours and folds in the same transaction as everything
else. Pass an `id` when something outside owns the identity — a row key, a server token — and every
component naming it shares the instance; omit it and the mount gets an instance of its own. The
`emit` returned is the handle's: it carries the identity, so it takes the instanced addresses
`useEmit` refuses.

The first render reads the seed without publishing anything, because React cannot notify external
subscribers during render. The mount effect takes the lease after commit; the aggregate learns of
the instance then. Unmount releases the lease, and if it was the last one the instance goes.
`<Activity mode="hidden">` unmounts effects and so releases the lease too: shown again, the mount
starts from the seed. To keep state across a hide, hold a second lease outside React with
`scope.instance(domain, id)` until you mean to let it go.

A render React abandons — a transition that suspends, a StrictMode replay — runs the component
body without committing. The lease follows the identity `(scope, domain, id)`, not the render, so
an abandoned render neither takes nor releases one, and the emit a committed mount holds keeps
pointing at the instance it mounted.

## Server rendering

One scope per request, through the provider; serialise `getWrittenState()`; build the client scope
with that payload as `preloadedState`.

```tsx
// server
const requestScope = createScope({ domains: [cart, session] })
await requestScope.emit('cart.load', { userId })
const html = renderToString(
  <ScopeProvider scope={requestScope}>
    <App />
  </ScopeProvider>,
)
const payload = JSON.stringify(requestScope.getWrittenState())

// client
const clientScope = createScope({ domains: [cart, session], preloadedState: JSON.parse(payload) })
hydrateRoot(
  root,
  <ScopeProvider scope={clientScope}>
    <App />
  </ScopeProvider>,
)
```

Both providers are required. The factory scope is a valid fallback, so React cannot tell you that
a request scope was built and then left beside the tree like an unused fire extinguisher.

There is no pinned server snapshot. The binding hands `useSyncExternalStore` the live read as its
server snapshot too, so the client must hold still until hydration commits: a store that moves
during the hydration pass is a recoverable mismatch and a replaced DOM, as it is for any external
store. Emit after `hydrateRoot` has committed, not from a render.

Serialise written fields only; views recompute. Embedding the payload in HTML is your escaping
problem, not the store's.

## Ownership

- Dispose a scope created for a subtree or a request when the subtree or the request is gone.
- Never dispose the application scope while components still use its hooks. They will read the
  last committed state forever and update never.
- Do not mutate what a hook returns. Development freezing is a diagnostic, not an API.
- Selectors and comparators run during render. Keep them pure.

Runnable components are in
[examples/shop/ui.tsx](https://github.com/askrubberduck/eddy/blob/main/examples/shop/ui.tsx).

## Another framework

The seam is three calls:

```ts
function connect(scope, domain, publish) {
  let current = scope.read(domain)
  return scope.subscribe(() => {
    const next = scope.read(domain)
    if (next !== current) {
      current = next
      publish(next)
    }
  })
}
```

Subscribe once, re-read after each notification, publish when the reference changed. The
subscription is scope-wide and carries no payload, so one `===` on `read()` decides whether this
binding cares.

Publish the readable object itself. Do not clone it — that destroys the identity signal and pays a
traversal per update — and do not wrap it in deep mutable reactivity, which in production writes
straight into live state. The core owns change detection; a binding should not run a rival
election.

Where the framework distinguishes a server snapshot, hand it the same read; eddy keeps no separate
baseline. Where it wants a selector cache, cache on the same three identities `useDomainValue`
does. Expose `scope.emit` directly and do not make its promise fire-and-forget on the binding's
behalf: a binding that swallows application failures to make handlers prettier has taken a side.
