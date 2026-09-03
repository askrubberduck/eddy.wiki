`@askrubberduck/eddy/react` is the shipped binding. It requires React 18 and exports
`createScopeHooks`, `shallowEqual`, and `type ScopeHooks`.

Hooks come from a scope factory, not from free imports, because the scope — not the global type
registry — knows which domains it actually hosts. A typo is then a compile error instead of an
`undefined` at runtime.

## Create hooks

```tsx
import { createScope } from '@askrubberduck/eddy'
import { createScopeHooks } from '@askrubberduck/eddy/react'
import { cart, session } from './domains'

export const appScope = createScope({ name: 'app', domains: [cart, session] })

export const { ScopeProvider, useScope, useDomain, useDomainValue, useEmit } = createScopeHooks(appScope)
```

The factory captures the hosted domain-name union and a React context defaulting to `appScope`. A
single-scope application needs no provider. A subtree using another scope with the same hosted domain
set does:

```tsx
<ScopeProvider scope={previewScope}>
  <Preview />
</ScopeProvider>
```

A different domain set needs a different factory. Widening the provider type to accept anything would
remove the reason the factory exists.

## `useDomain`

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

Returns the whole readable domain, written fields and views, and re-renders when that domain's object
identity changes. Scope subscriptions are broad, but `useSyncExternalStore` ignores notifications
whose snapshot reference is unchanged, so another domain moving does not re-render this component.
This rides directly on the reference-stability contract in [[Domains]] — there is no second memo
wrapped around `scope.read`.

## `useDomainValue`

```tsx
const total = useDomainValue('cart', state => state.total)
const summary = useDomainValue('cart', state => ({ count: state.itemCount, total: state.total }))
```

Signature: `useDomainValue(domain, selector, isEqual = shallowEqual)`.

The hook caches the source state reference, selector identity, comparator identity and selected value.
When recomputation produces an equal result it returns the previous reference, so
`useSyncExternalStore` sees a stable snapshot.

**Selector identity matters, because selectors close over props:**

```tsx
const item = useDomainValue('cart', state => state.items.find(item => item.id === id))
```

When `id` changes the inline selector changes and runs against current state even if the store did
not move. Memoising only by state would return the old item — a tiny optimisation with the charming
property of being wrong. It is also what stops a render React discarded from handing its result to
the one that commits.

The consequence: an inline selector returning a fresh object is not reference-stable across renders.
Where that matters, make the identity stable with `useCallback`, or define the selector outside the
component.

`shallowEqual` uses `Object.is` for identity and primitives, compares plain objects and arrays by
their own enumerable string and symbol keys one level deep, and compares array `length` as well —
holes are not enumerable, so `[1]` and `[1, <hole>]` present the same keys and are separated only by
length. Non-plain instances are unequal. Supply a comparator when the selected value needs another
rule.

## `useEmit`

```tsx
function ClearCart() {
  const emit = useEmit()
  return <button onClick={() => void emit('cart.clear')}>Clear</button>
}
```

Returns the active scope's stable `emit`, narrowed to hosted domains — and, being the scope's, it
carries no instance identity, so an instanced domain's address is a compile error here. That address
belongs to the `emit` from `useDomainInstance`. Commands return rejecting promises: attach a handler
even when a stage already records the error in state, or the host receives an unhandled rejection.

```tsx
onClick={() => void emit('cart.checkout').catch(report)}
```

`void` silences a lint rule. It does not settle a promise.

`useScope()` returns the current provider scope, for a component that needs `on`, `subscribe` or
`name`.

## Instances

A domain declared `instanced: true` is held once per instance. `useDomainInstance` takes one, owned by
the mount:

```tsx
function UploadDialog({ albumId }: { albumId: string }) {
  const [upload, emit] = useDomainInstance('upload', albumId)
  return <button onClick={() => void emit('upload.start').catch(report)}>Upload {upload.files}</button>
}
```

Pass an id when something outside owns the identity — a row key, a server-issued token — and two
mounts naming it share one instance deliberately. Omit it and the mount gets its own. An id is an
opaque, non-empty application string and may be sensitive; eddy addresses state with it and never puts
it in a diagnostic record. `__proto__` is excluded, because the aggregate is plain state.

- State exists on the first render; a lease that arrives — nothing else holding the id — seeds the
  instance, whatever the render before it read.
- Every handle is one lease. Two handles on one id share state, and the last one out disposes it.
- **A swap that does not overlap is last-one-out.** React runs every cleanup in a commit before any
  setup, so replacing one component with another on the same id disposes the instance before the
  replacement's lease arrives, and the replacement seeds. Overlap the two mounts, or hold a lease
  outside React across the swap, to hand state over.
- Unmount releases the lease; changing the id releases the old and acquires the new.
- **The lease is taken in an effect, so an emit issued before that effect runs addresses the wrong
  instance or none.** A layout effect, or a ref callback, runs first. On a first mount there is no
  lease yet, so the emit resolves with the handler's real outcome and its fold is dropped and
  reported. After an id change it is worse: `emit` still names the instance the previous render
  leased, so if anything else holds that instance the write succeeds — on the old subject, while the
  new one does not move and nothing is reported. Emit from an event handler, or from an effect
  declared after the hook.
- `emit` keeps one identity for the life of the mount, and always addresses the instance the mount
  leases. A changed id moves it in the mount effect, with the lease, rather than in the render that
  names it — so a render React abandons cannot redirect a committed mount's writes.
- A command in flight when the instance is disposed still settles its caller's promise with the
  handler's real outcome. Only the fold is dropped, and the drop is reported once.

**The instance lives in the scope the provider supplies, not a private one.** So it declares `uses`,
reads its neighbours, folds in the same transaction as every other domain, and survives a hide that
keeps the mount — `display: none`, a class, an `aria-hidden` wrapper — because nothing there runs
cleanup.

A hide that unmounts effects is an unmount. React 19's `<Activity mode="hidden">` keeps the DOM and
tears the effects down, so the mount effect's cleanup releases the lease; if it was the last one, the
instance and its state go, and showing the subtree again starts from the seed. To keep the state,
give the instance an id and hold a second lease outside React — `scope.instance('upload', id)`, until
you dispose it — which is the same rule as anywhere else: the last handle out disposes.

One instance comes from `useDomainInstance`, from `scope.instance(…).read()`, and from a command's
own `ctx.state`. The aggregate has exactly one accessor, `scope.instances('upload')`. The
single-state surfaces — `scope.read`, `useDomain`, `useDomainValue`, `ctx.read` — do
not accept an instanced domain, and naming one is a compile error. Nor do the identity-less emits,
`scope.emit` and `useEmit`, accept one of its addresses. `getState()` still shows the
aggregate under the domain's name, because it is the whole store rather than a read of one thing.

React cannot notify external-store subscribers during render, so `useDomainInstance` prepares its
first snapshot without changing the scope, then acquires and publishes the lease after commit.
Aggregate subscribers learn of the instance at commit, and a render React abandons never adds a live
key — nor disturbs one. The lease follows the identity rather than the render, so a re-render after a
discarded one keeps it instead of releasing and retaking it, which would drop the fold of anything
already in flight. What that re-render prepares is not a lease and holds no snapshot of one, so
mounting it later — which is what React 19 does when it shows a hidden subtree again — seeds the
instance instead of restoring what the rebuild read. Taking a handle directly through
`scope.instance` publishes immediately.

See [[Domains#instanced-domains]] for the declaration side.

## SSR and hydration

One scope per request, passed through `ScopeProvider`; serialize written state; construct the client
scope with that payload as `preloadedState`.

```tsx
// server
const requestScope = createScope({ domains: [cart, session] })
await requestScope.emit('cart.load', { userId })

const html = renderToString(
  <ScopeProvider scope={requestScope}>
    <App />
  </ScopeProvider>,
)
```

```tsx
// client
const clientScope = createScope({
  domains: [cart, session],
  preloadedState: payload,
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

There is no pinned server snapshot. The binding hands `useSyncExternalStore` the live read as its
server snapshot too, so the client must hold still until hydration commits: a store that moves during
the hydration pass is a recoverable mismatch and a replaced DOM, as it is for any external store.
Emit after `hydrateRoot` has committed, not from a render.

Serialize written fields only; views recompute. Validate and safely embed the payload — binding code
does not sanitize a script tag on the application's behalf.

## Ownership

- Dispose scopes created for a bounded subtree or request.
- Do not dispose a module-level application scope while components still use its hooks.
- A provider scope must host the same domain set as the factory type.
- Do not mutate values returned by hooks. Development freezing is a diagnostic, not an API.
- Handle command promises.
- Selector and comparator functions run during render through `getSnapshot`. Keep them pure.

Runnable components are in
[examples/shop/ui.tsx](https://github.com/askrubberduck/eddy/blob/main/examples/shop/ui.tsx).

## Another framework

A binding is an adapter, not a runtime. Your framework almost certainly already has a reactivity
layer; reimplementing one would add code and remove evidence. Three calls are the whole seam:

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

Subscribe once, re-read after notification, publish only when the reference changed. The subscription
is scope-wide and carries no payload, so one `===` decides whether the binding cares.

Publish the readable object; do not clone it and do not wrap it in deep mutable reactivity. Cloning
destroys the identity signal and pays a traversal on every update, and a deep reactive proxy can write
into nested live state in production. The core owns change detection; a binding should not stage a
rival election.

Where the framework distinguishes a server snapshot, hand it the same read; eddy keeps no separate
baseline.

A selector helper needs to cache four things — source state reference, selector identity, comparator
identity, selected value — and return the previous result when a new one compares equal. Use the
framework's own memo primitive where it already provides those semantics.

Expose the scope's `emit` directly; it is stable and already narrowed. Do not convert its promise to
fire-and-forget by default: a binding should not silently consume application failures to make event
handlers prettier.

Unsubscribe when the framework owner dies. Dispose the scope only when the binding created and solely
owns it — a per-component or per-request scope, never a module application scope.

Before calling it done, prove: initial render, state-changing and no-op actions, unrelated-domain
notification, selector result identity, a changed selector with unchanged store state, cleanup and
command cancellation, two simultaneous scopes, and SSR plus hydration with a pre-commit update. An
unexecuted binding sketch is not documentation. It is a note to the future, and the future already
has enough notes.
