You need the store. Somewhere across the app, some other file also needs the store, and the usual
fix is a module-level singleton that every test, every server request and every tab now shares.

A scope is one running store, reached by holding its reference. That is the whole access story:
there is no global lookup, no default-scope registry, and no string address masquerading as
dependency injection. Hold the reference or you do not have the store — which is also what makes one
scope per server request possible.

## Create one

```ts
const scope = createScope({
  name: 'checkout',
  domains: [catalog, session, cart],
  preloadedState: {
    session: { userId: 'usr-1' },
  },
  onAction: action => record(action),
})
```

`domains` determines both runtime hosting and the compile-time surface of the returned scope.

```ts
scope.read('cart')
scope.emit('cart.clear')
scope.read('editor') // compile error when this scope does not host editor
```

Every domain's declared `uses` must also be hosted. Order does not matter for neighbour validation;
it does determine fold order.

`name` is an optional diagnostic label. Anonymous scopes receive `anonymous-1`, `anonymous-2`, and
so on per module instance. Names need not be unique and cannot recover a scope. Putting a user ID in
one also puts it in every diagnostic record. Labels are data when the application makes them data.

## Surface

```ts
type Scope<TNames extends DomainName> = {
  readonly name: string
  emit: Emit<TNames>
  read<D extends TNames>(domain: D): ReadableOf<D>
  readServer<D extends TNames>(domain: D): ReadableOf<D>
  getState(): Record<TNames, unknown>
  getWrittenState(): { [D in TNames]: WrittenOf<D> }
  on<A extends SubscribableIn<TNames> | '*'>(descriptor: A, handler: Observer<A, TNames>): () => void
  on<A extends SubscribableIn<TNames> | '*'>(descriptors: readonly A[], handler: Observer<A, TNames>): () => void
  subscribe(listener: () => void): () => void
  inspect(): ScopeReport
  instance<D extends TNames>(
    domain: D,
    id: string,
  ): {
    readonly id: string
    read(): Readable<D>
    emit: Emit<TNames>
    dispose(): void
  }
  dispose(): void
}

// Written out here rather than exported; only `ActionIn` is nameable from the package root.
type Observer<A extends string, TNames extends DomainName> = (
  action: (A extends '*' ? ActionIn<TNames> : ActionAt<A>) & Stamped,
) => void
```

### `read` and `getState`

`read(domain)` returns that domain's written fields and views. For an instanced domain it returns the
aggregate of live instances keyed by id; there is no single domain state to return. `getState()`
returns the root object keyed by hosted domain name and contains that same aggregate. See
[[React#instances]] for the complete instance contract.

Both references remain stable until their relevant state changes. They are shallow-readonly in
TypeScript and deep-frozen at development ingress where possible. Production returns live,
unfrozen objects. Mutation corrupts the store and may defeat change detection; the fact that a cast
makes it compile is evidence about casts.

Reads still work after disposal. Disposal ends activity, not observability.

### `inspect`

```ts
const { queueDepth, inFlight, live, cascades } = scope.inspect()
```

What the scope was doing at one instant: how many jobs are queued, the addresses of commands whose
handlers have not settled, how many invocations it still owns, and how many drains its own cascade
guard aborted with the most recent cause.

It is a window, not a lever. Nothing in this library reads it, nothing keyed to it reaches `emit` or
the fold, and it has no counterpart that accepts — there is no way to clear the cascade count, because
the first field that accepted would stop this being a report.

`inFlight` names every command whose handler has not settled — not only those declared `latest`,
which are tracked separately for supersession. It carries addresses and never inputs, results or
state, which is the same ceiling the
diagnostic records keep. The array is materialised at the moment of the call rather than a live view,
so consuming it later still describes that instant.

`cascades.count` is a count rather than a flag, because one aborted drain last month and a loop
aborting now are different answers and a boolean gives them the same one. It never resets. A loop
that is still live makes it climb once per `emit`, because each one re-trips the guard — which is how
the two answers actually tell themselves apart.

The abort itself reaches `onUnhandledError` as a **`CascadeAborted`**, exported from the package
root. It carries `scope`, `limit`, and `causes` — the chain of addresses as an array rather than the
joined string the message reads with, since the useful question is usually which addresses are in
the loop. It is a class so that a reporter can branch on it: distinguishing a runaway fold from an
application failure otherwise meant a regular expression over prose.

Every call allocates a fresh object and array. Polling it inside a reaction is a cost the consumer
chooses; nothing here caches.

Like `read`, it answers after disposal — that is usually when the question gets asked. A disposed
scope reports no queue, nothing in flight and nothing live, and still remembers what it aborted.

### `subscribe`

```ts
const unsubscribe = scope.subscribe(() => render(scope.read('cart')))
```

The listener receives no arguments and runs after a successful state commit. Subscription is
scope-wide: any hosted domain moving triggers it. Re-read the domain of interest and compare its
stable object reference.

A no-op fold sends no notification. Registrations are independent even when they use the same
function. Listener sets are snapshotted before delivery, so one listener unsubscribing another does
not alter the current pass. A throwing or rejecting listener is routed to `onUnhandledError` and
does not skip its neighbours.

### `on`

```ts
const stop = scope.on('cart.add.done', action => {
  audit(action.input.sku, action.result.id)
})
```

`on` observes a typed address after its fold, subscribers, and watchers. It runs at the same phase
as domain effects. The listener receives the action even when the fold changed no state.

The address is validated synchronously when registered. Registering after disposal returns a no-op
unsubscriber.

#### Observing more than one address

```ts
const stop = scope.on(['cart.add.done', 'session.signOut'], action => {
  if (action.type === 'cart.add.done') {
    audit(action.result.id)
  }
})
```

A list registers each member independently and hands back one unsubscriber that removes all of them.
The handler's action narrows to the union of exactly those addresses.

Every member is validated before any is registered, so a bad member throws and leaves nothing
subscribed — half a subscription observes less than it was asked to and says nothing about it. An
empty list is refused for the same reason. Members are not deduplicated: two entries are two
registrations, exactly as two calls would be.

#### `'*'` — every action

```ts
const stop = scope.on('*', action => record(action.type, action.input))
```

`'*'` observes every action whose fold **completes** — pure actions, a command's call, and its `done`
or `failed` outcome. Its handler receives the union of every address, so an ordinary check on
`action.type` narrows to that address's exact payload. Name the parameter with `ActionIn<D>` when the
handler is not written inline.

Completes, not merely dispatched. An action whose own fold throws — a reducer that raises, a view
that refuses, state validation rejecting what a stage produced — reaches **no** listener at all, on
`'*'` or on an exact address, and where that failure surfaces depends on the stage: a pure action or
a command's call stage rejects the `emit` promise, while a terminal `done`/`failed` stage goes to
`onUnhandledError`, because its command had already produced the outcome the caller asked about.
Every one of them is logged as `rejected`. A tap that must see attempts rather than outcomes reads
`onAction`, which is pre-fold, or the diagnostics.

Completing is not the same as changing anything: a fold that commits no state still fires `'*'`, the
same way it still fires an exact-address listener and unlike `subscribe`, which stays silent.

Unlike every other descriptor, `'*'` names the scope rather than an action, so it resolves against a
scope that hosts nothing and simply never fires. It is the one subscription that keeps observing when
a domain gains an action, which is the reason to reach for it over a list.

Where an exact address and `'*'` both match, the exact address is delivered first. A handler
registered at both is two subscriptions and is called twice — the same rule that already governs one
address registered twice.

Two things to know before reaching for it. It sees every action's input, every result, **and every
`failed` action's error** — so a sink attached here records payloads and thrown errors that a
per-address listener would not, and an error carries whatever the throwing code put in it. That is
the host's choice, and the same ceiling `Logging` describes applies. And a listener that emits
unconditionally re-enters
itself, because its own emission is another action it observes — at one address that takes emitting
your own action, at `'*'` it takes emitting anything. The scope's cascade guard stops it, reports
through `onUnhandledError`, and counts it in `inspect().cascades`, but the guard is a backstop rather
than a licence.

### `onAction`

`ScopeOptions.onAction` runs before every fold and receives a shallow copy of the action. It cannot
veto, replace, or delay dispatch. Mutation affects only the copy.

It is installed at construction and has no public setter. Use it for recording or inspection. A
devtools protocol requiring every `{action, previousState, nextState}` transition needs a different
kernel seam; optimism cannot move a pre-fold callback after the fold.

Throws and rejected promises go to `onUnhandledError`. The dispatch continues unless that handler
finds some independent way to stop the process.

## Construction

`createScope` snapshots every declaration into private records, seeds each domain, applies preload,
resolves initial views, seeds watcher values, validates the assembled root, and only then returns.

It rejects malformed runtime input including:

- duplicate or invalid domain names;
- missing declared neighbours;
- malformed declaration maps or wrappers;
- symbol-keyed or non-enumerable views;
- non-plain seeds and preloaded domain payloads in development;
- seed or preload fields colliding with views;
- unsupported initial state, view inputs, or view outputs in development.

Definitions may come from JavaScript, casts, proxies, or object construction. Rechecking them is not
an insult to TypeScript. It is an acknowledgement that TypeScript has already left the building.

## Preloaded state

```ts
const scope = createScope({
  domains: [cart, session],
  preloadedState: {
    cart: { items: payload.items },
  },
})
```

Preload follows these rules:

- values are partial written state, merged over the domain seed;
- an instanced domain instead takes an aggregate keyed by id; each value is partial written state
  for one instance and is merged over a fresh instance seed;
- view keys are rejected;
- each supplied payload is copied at the top level; **what is nested beneath it becomes the store's,
  so do not retain or mutate a payload after handing it over**;
- views recompute from the merged written fields;
- omitted hosted domains use their seeds;
- unknown top-level domain keys are ignored;
- in development, the map and supplied domain payloads must be plain objects.

`getWrittenState()` produces exactly that shape. `getState()` does not and cannot: it returns the
assembled root, and views live inside the readable object, so feeding it back names a view key and is
refused — by the compiler first, and by `createScope` if you cast past it. Persistence composes
through the written read instead of through a blocklist that has to be updated every time a view is
added:

```ts
localStorage.setItem('store', JSON.stringify(scope.getWrittenState()))
// later
createScope({ domains, preloadedState: JSON.parse(localStorage.getItem('store')!) })
```

For an instanced domain the round-trip shape is explicit:

```ts
preloadedState: {
  upload: {
    albumA: { files: 2 },
    albumB: { progress: 50 },
  },
}
```

The top-level keys under `upload` are application-owned instance ids. A single instance state such
as `upload: { files: 2 }` is not accepted: it would make `files` an id and `2` its state.

`getWrittenState()` hands out a structural copy, so editing what you are about to serialize cannot
reach committed state. The copy is eddy's own rather than `structuredClone`, which not every host
provides: it carries exactly what state may hold — including `undefined` values, `NaN`, `bigint`,
array holes and cycles, all of which a JSON round-trip destroys — and refuses anything outside that,
naming the domain.

What round-trips here is the _shape_: no key is refused and nothing has to be stripped. The codec is
still the caller's problem, and `JSON` is not lossless over supported state — `NaN` and `±Infinity`
come back as `null`, which `createScope` then accepts as a real value. A domain holding either needs
a codec that carries them, or a field that does not hold them.

The payload crossed a trust boundary. Validate its application shape before calling `createScope`.
Development checks the state-value contract, not whether a cart item has a valid SKU.

### `readServer` and `serverRender`

`serverRender` declares what this scope is doing about server rendering. It is declared, never
inferred:

| `serverRender` | `readServer` returns                                  | For                                  |
| -------------- | ----------------------------------------------------- | ------------------------------------ |
| `'hydrate'`    | the assembled state captured at construction, forever | the client receiving a server render |
| `'render'`     | live state                                            | the server render itself             |
| omitted        | live state                                            | everything else                      |

This exists for framework hydration. The client may receive a store update before hydration commits;
`readServer` still reproduces the state used to generate the HTML while `read` reports current state.
Using `read` for both creates a hydration snapshot the server never rendered. React is understandably
unimpressed.

**`preloadedState` does not declare a server render.** It used to: its presence pinned `readServer`
for every hosted domain, so a purely client-side scope restoring a cart or a wizard step from storage
handed React a baseline it never rendered — the mismatch this feature prevents, running backwards,
with a symptom pointing at React. Seeding and hydrating are separate questions and now have separate
options. `'render'` and omitting the option answer `readServer` the same way; saying it out loud is
for the reader who would otherwise have to work out which of the two a scope is.

Only written fields belong on the wire. Views are recomputed. Serialization, escaping, schema
validation, and payload transport belong to the application.

## Isolation

```ts
const requestA = createScope({ domains: [cart, session] })
const requestB = createScope({ domains: [cart, session] })
```

These scopes have separate written state, view caches, queues, commands, listeners, and watcher
teardowns.

Isolation has boundaries:

- factory seeds that return module-owned nested references share those references;
- effect closures can share module state;
- action versions are deliberately realm-global, so worker threads each keep their own counter;
- duplicated package instances share the version counter.

Diagnostics are not among them: each scope carries its own `logger`, `logLevel` and
`onUnhandledError`, so two scopes in one process never report into each other's sinks.

A per-request scope is necessary for SSR isolation. It is not sufficient if the domain implementation
keeps user data in a module array beside it.

## Disposal

`dispose()` is idempotent. The first call:

1. marks the scope disposed and emits the `disposed` diagnostic when enabled;
2. rejects queued work;
3. rejects live command promises and aborts their signals;
4. clears subscribers and action listeners;
5. runs watcher teardowns;
6. clears watcher values and view caches.

All six are synchronous and complete before `dispose()` returns. Read the next section before
relying on step 6 as final: a reaction to a fold that disposal interrupted runs _after_ it and
writes a watcher value back.

After disposal:

| Operation          | Result                                                                        |
| ------------------ | ----------------------------------------------------------------------------- |
| `read`             | still returns the last committed state — the one thing a disposed scope does  |
| `getState`         | throws `CommandAborted`                                                       |
| `getWrittenState`  | throws `CommandAborted`                                                       |
| `readServer`       | throws `CommandAborted`                                                       |
| `emit`             | rejected promise carrying `CommandAborted`                                    |
| `subscribe`, `on`  | no registration; a no-op cleanup, and an ungated `error` diagnostic saying so |
| repeated `dispose` | no-op                                                                         |

`read` survives because a component unmounting mid-render still has to answer, and the value it
answers with is committed history rather than a live cache. The other two reads are refused because
a disposed scope serving a snapshot is how ownership bugs stay invisible.

`subscribe` and `on` are refused **without throwing**, which is deliberate: React's
`useSyncExternalStore` subscribes from a passive effect, and under StrictMode the scope that effect
captured has already been disposed and rebuilt. Throwing there would turn an ordinary remount into a
crash, so the refusal is a no-op registration and a log line instead.

Observers get no abort signal and disposal joins nothing. Effects, watcher handlers and listeners
are detached work by definition: `dispose` clears their registrations, and whatever has already
started runs to completion on its own. A handler that fails afterwards still reaches
`onUnhandledError` — the fold is dropped because its state is stale, but an operational bug is not
the library's to swallow.

**Disposing from inside a reaction does not stop the reactions after it, including ones that had not
started.** One boundary is drawn, at registration and at `emit`, and a fold that has already
committed delivers everything wired to it. Disposing from a subscriber therefore still runs that
fold's watchers and its effects, and it is deliberately the same whichever kind of reaction
disposed — a listener, an effect and a subscriber all deliver identically. The consequence to plan
for, because it is not what "disposed" suggests: a logout that disposes the scope from a subscriber
still fires the domain effect wired to that logout, so an effect that POSTs will POST with the
credential the logout was invalidating. A reaction that must not outlive the scope has to check for
itself; disposal will not do it.

The one place this is visibly untidy rather than merely surprising is step 6 above: a watcher that
runs after disposal writes its value back into the map disposal just cleared. The scope is disposed
either way and nothing reads it again, so this is a bookkeeping inconsistency rather than a leak
into live state.

Disposal cannot force a command handler to stop. It aborts `ctx.signal`, settles the caller, and
ignores any later handler outcome. A handler that ignores the signal may continue external work and
retain its closure until it finishes. Own the lifetime or own the leak.

There is no per-domain disposal. Domain lifetimes that differ belong in different scopes.

See [[Architecture]] for dispatch ordering and [[React]] for provider and hydration use.
