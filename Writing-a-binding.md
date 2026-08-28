Your framework is not React and you want the same thing React gets. The temptation is to write a
reactivity layer; the shorter answer is that your framework almost certainly already has one.

A binding is an adapter, not a runtime. It takes the stable snapshots a scope already hands out and
feeds them to whatever external-store primitive the framework provides. Reimplementing reactivity
would add code and remove evidence.

The surface being adapted is `src/scope.ts#Scope`.

## The seam

```ts
scope.subscribe(listener)
scope.read(domain)
scope.readServer(domain)
scope.emit(address, input?)
scope.dispose()
```

Only three are required for a shared client store:

1. subscribe once;
2. re-read the domain after notification;
3. publish only when the domain reference changed.

The core guarantees `scope.read(domain)` keeps the same reference until that domain changes. The
subscription is scope-wide and carries no payload, so an unrelated domain may trigger the callback;
one `===` decides whether the binding cares.

```ts
function connect<TNames extends DomainName, D extends TNames>(
  scope: Scope<TNames>,
  domain: D,
  publish: (state: Readable<D>) => void,
): () => void {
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

That is the minimum client binding. Add framework lifecycle, server snapshots, and selectors only
when the framework needs them.

## Snapshot contract

Readable state combines written fields and views in one shallow-readonly object. A binding should
publish that object, not clone it and not wrap it in deep mutable reactivity.

Cloning destroys the identity signal and pays a traversal on every update. A deep reactive proxy can
also write into nested live state in production. The core owns change detection; a binding should not
stage a rival election.

The guarantee depends on application immutability. Development catches many mutations through
freezing. Production does not, and collection internal slots cannot be frozen in either build. See
[[Equality-and-state-values]].

## Notification timing

A subscriber runs:

- after all affected domains and views commit;
- before watchers and effects;
- once per state-changing action;
- never for a no-op fold.

The callback set is snapshotted, and each callback is failure-contained. A nested `emit` queues
another action instead of changing state during the current pass.

There is no batching primitive. A command may notify for `called` and again for `.done` or `.failed`.
Use the framework's scheduler if one render per task is required. Do not hide intermediate snapshots
if synchronous consumers are promised them.

## Server snapshots

Frameworks that distinguish server and live snapshots must map both:

```ts
getSnapshot: () => scope.read(domain)
getServerSnapshot: () => scope.readServer(domain)
```

When a client scope declares `serverRender: 'hydrate'`, `readServer` remains fixed at its initial
assembled state while `read` can advance. Otherwise — including with `preloadedState` and no
declaration — `readServer` returns live state, because seeding is not hydrating.

Server rendering also requires one scope per request and an explicit provider or injection channel.
Creating an isolated scope without binding the tree to it is merely an allocation.

## Selectors

A selector helper needs more than `selector(scope.read(domain))` if its framework requires stable
snapshot identity.

Cache at least:

- source state reference;
- selector identity;
- comparator identity;
- selected value.

When a new result compares equal, return the previous result reference. Selector identity cannot be
ignored because selectors close over component inputs. Comparator identity cannot be ignored because
changing the definition of equality changes the result.

Use the framework's native memo or computed primitive when it already provides the required
semantics. Copying React's cache into every ecosystem would be less portable than it sounds.

## Emission

Expose the scope's own `emit` function. It is stable and already narrowed to hosted domains.

Do not convert its promise into fire-and-forget by default. Command failures reject, and ignored
rejections reach the host. A binding may offer an explicit error boundary or reporting helper, but it
should not silently consume application failures to make event handlers prettier.

## Ownership and cleanup

Unsubscribe when the framework owner dies. Dispose the scope only when the binding created and solely
owns it.

| Binding owns                         | Cleanup                                         |
| ------------------------------------ | ----------------------------------------------- |
| Subscription to an application scope | Unsubscribe only                                |
| Per-component scope                  | Unsubscribe and dispose scope                   |
| Per-request server scope             | Dispose after request work and rendering finish |
| Module application scope             | Application decides lifetime                    |

Disposal aborts command signals but cannot force handlers to stop. A framework unmount is not a
process signal.

## Checklist

- [ ] Initial state is available synchronously; no invented `undefined` frame.
- [ ] Unrelated domains do not publish a changed snapshot.
- [ ] No-op folds do not re-render.
- [ ] Subscriptions are released on owner cleanup.
- [ ] Locally created scopes are disposed exactly once.
- [ ] SSR uses one scope per request and the correct server snapshot.
- [ ] Hydration can tolerate a live update before commit.
- [ ] Selector caches include selector and comparator identity.
- [ ] Command rejections remain observable.
- [ ] State is not cloned, mutated, or deep-proxied without an explicit reason and tests.
- [ ] Strict or development lifecycle replay does not leak or reuse a disposed scope.

## Prove it

At minimum, test:

- initial render;
- state-changing and no-op actions;
- unrelated-domain notification;
- selector result identity;
- changed selector with unchanged store state;
- cleanup and command cancellation;
- two simultaneous scope instances;
- SSR plus hydration with a pre-commit update.

An unexecuted binding sketch is not documentation for a supported integration. It is a note to the
future, and the future already has enough notes.

See [[React]] for the shipped implementation and [[Architecture]] for the queue it sits
on.
