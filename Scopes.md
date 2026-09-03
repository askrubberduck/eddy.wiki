A scope is one running store, reached by holding its reference. There is no global lookup, no
default-scope registry, and no string address masquerading as dependency injection. Hold the
reference or you do not have the store — which is also what makes one scope per server request
possible.

## Create one

```ts
const scope = createScope({
  name: 'checkout',
  domains: [catalog, session, cart],
  preloadedState: { session: { userId: 'usr-1' } },
  onAction: action => record(action),
})
```

`domains` determines both runtime hosting and the compile-time surface of the returned scope:

```ts
scope.read('cart')
scope.read('editor') // compile error when this scope does not host editor
```

Every domain's declared `uses` must also be hosted. Order does not matter for that check; it does
determine fold order.

`name` is an optional diagnostic label. Anonymous scopes get `anonymous-1`, `anonymous-2`. Names need
not be unique and cannot recover a scope. Putting a user ID in one puts it in every diagnostic
record — labels are data when the application makes them data.

`createScope` snapshots every declaration into private records, seeds each domain, applies preload,
resolves views, seeds watcher values, validates the assembled root, and only then returns. It rejects
malformed runtime input: duplicate or invalid names, missing neighbours, malformed declaration maps,
symbol-keyed or non-enumerable views, seed or preload fields colliding with views, and — in
development — unsupported values anywhere.

## Surface

```ts
type Scope<TNames> = {
  readonly name: string
  emit(address, input?): Promise<…>
  read(domain): Readable<domain>        // single-state domains only
  instances(domain): Record<string, Readable<domain> | undefined>   // instanced domains only
  getState(): Record<TNames, unknown>
  getWrittenState(): Record<TNames, unknown>
  on(descriptor | descriptors, handler): () => void
  subscribe(listener): () => void
  inspect(): ScopeReport
  instance(domain, id): { id; read(); emit; dispose() }
  dispose(): void
}
```

### `read` and `getState`

`read(domain)` returns that domain's written fields and views. It takes a single-state domain only:
an instanced one has no single state to answer with, and naming one is a compile error at the
argument. `getState()` returns the root keyed by
hosted domain name, and shows an instanced domain as its aggregate — it is the whole store, not a
read of one thing.

Both references stay stable until their state changes. They are shallow-readonly in TypeScript and
deep-frozen at development ingress. Production returns live, unfrozen objects — mutation corrupts the
store, and the fact that a cast makes it compile is evidence about casts.

Reads still work after disposal. Disposal ends activity, not observability.

### `instances`

`instances(domain)` is the one surface that speaks the aggregate: every live instance of an instanced
domain, keyed by id. It is the mirror of `read`, and refuses an ordinary domain — a compile error at
the argument, and a throw for a caller arriving off the typed path — because `read(domain)` is
already that domain's state.

Every string is a key of the returned record, so a lookup answers `Readable<domain> | undefined`. One
instance, with a lease on it, comes from `instance(domain, id)`.

**The record is an ordinary object, so while no instance holds an id that names a member of
`Object.prototype`, a lookup for that id answers with the member rather than with `undefined`.**
`instances('draft').toString` is a function, and so are `constructor`, `valueOf` and
`hasOwnProperty`; the type says `Readable<domain> | undefined`, so a truthy check passes on something
that is not an instance. An instance actually holding the id shadows it and reads normally, which is
what makes this a lookup edge rather than a refusal. `getWrittenState()` hands back the same shape
and carries the same edge. An id is refused only for being empty or `__proto__`, so a server-issued
one can collide — **reach the aggregate by an id you did not choose through `Object.hasOwn` first**,
or iterate `Object.keys`, which lists own keys only and never sees these.

### `subscribe`

```ts
const unsubscribe = scope.subscribe(() => render(scope.read('cart')))
```

The listener takes no arguments and runs after a successful commit. Subscription is scope-wide: any
hosted domain moving triggers it, so re-read the domain of interest and compare its stable reference.

A no-op fold sends no notification. Registrations are independent even for the same function. Listener
sets are snapshotted before delivery, so one listener unsubscribing another does not alter the current
pass. A throwing listener reaches `onUnhandledError` and does not skip its neighbours.

### `on`

```ts
const stop = scope.on('cart.add.done', action => audit(action.input.sku, action.result.id))
```

`on` observes a typed address after its fold, subscribers and watchers — the same phase as domain
effects. The listener receives the action even when the fold changed no state. The address is
validated when registered.

A list registers each member independently and returns one unsubscriber for all of them:

```ts
scope.on(['cart.add.done', 'session.signOut'], action => {
  if (action.type === 'cart.add.done') audit(action.result.id)
})
```

Every member is validated before any is registered, so a bad member throws and leaves nothing
subscribed — half a subscription observes less than it was asked to and says nothing about it. An
empty list is refused for the same reason. Members are not deduplicated.

`'*'` observes every action whose fold **completes**, and its handler receives the union of every
address, so a check on `action.type` narrows to that address's exact payload. Name the parameter
`ActionIn<D>` when the handler is not written inline.

Completes, not merely dispatched: an action whose own fold throws reaches no listener at all. Nor is
completing the same as changing anything — a fold that commits no state still fires `'*'`, unlike
`subscribe`, which stays silent. Where an exact address and `'*'` both match, the exact address is
delivered first, and a handler registered at both is called twice.

Two things before reaching for it. It sees every input, every result **and every `failed` action's
error**, so a sink attached here records payloads a per-address listener would not. And a listener
that emits unconditionally re-enters itself, because its own emission is another action it observes.
The cascade guard stops it and counts it in `inspect()`, but a backstop is not a licence.

`'*'` names the scope rather than an action, so it resolves against a scope hosting nothing and simply
never fires. It is the one subscription that keeps observing when a domain gains an action.

### `onAction`

A construction option, not a method. It runs before every fold and receives a shallow copy. It cannot
veto, replace or delay dispatch, and mutation affects only the copy. Use it for recording. Throws and
rejections reach `onUnhandledError`; the dispatch continues.

A devtools protocol wanting every `{action, previousState, nextState}` needs a different kernel seam.
Optimism cannot move a pre-fold callback after the fold.

### `inspect`

```ts
const { queueDepth, inFlight, live, cascades } = scope.inspect()
```

What the scope was doing at one instant: jobs queued, addresses of commands whose handlers have not
settled, invocations it still owns, and how many drains its cascade guard aborted with the most
recent cause.

A window, not a lever. Nothing in this library reads it and there is no counterpart that accepts —
the first field that accepted would stop this being a report. `inFlight` names every unsettled
command, addresses only, materialised at the moment of the call. `cascades.count` never resets; a live
loop makes it climb once per `emit`, which is how "last month" tells itself from "right now".

The abort reaches `onUnhandledError` as a `CascadeAborted` carrying `scope`, `limit` and `causes` —
the chain of addresses as an array, since the useful question is which addresses are in the loop. It
is a class so a reporter can branch on it; the alternative was a regular expression over prose.

Every call allocates. Like `read`, it answers after disposal, which is usually when the question gets
asked.

## Preloaded state

```ts
const scope = createScope({ domains: [cart, session], preloadedState: { cart: { items: payload.items } } })
```

- values are partial written state, merged over the domain seed;
- an instanced domain takes an aggregate keyed by id, each value merged over a fresh instance seed;
- view keys are rejected;
- each payload is copied to its leaves, so nothing nested beneath it stays shared with the store —
  retaining a payload and mutating it later changes nothing here;
- omitted domains use their seeds; unknown domain keys are ignored and logged.

`getWrittenState()` produces exactly that shape, so persistence round-trips:

```ts
localStorage.setItem('store', JSON.stringify(scope.getWrittenState()))
createScope({ domains, preloadedState: JSON.parse(localStorage.getItem('store')!) })
```

`getState()` does not and cannot: it returns the assembled root, views included, so feeding it back
names a view key and is refused. The written read composes instead of a blocklist that has to be
updated every time a view is added.

`getWrittenState()` hands out a structural copy, so editing what you are about to serialize cannot
reach committed state. The copy carries exactly what state may hold — including `undefined`, `NaN`,
`bigint`, array holes and cycles, all of which a JSON round-trip destroys. **The codec is still yours:**
`JSON` is not lossless here, and `NaN` and `±Infinity` come back as `null`, which `createScope` then
accepts as a real value.

The payload crossed a trust boundary. Validate its application shape first — development checks the
state-value contract, not whether a cart item has a valid SKU. One of the checks here runs to the
leaves in a production build, because this is the ingress eddy intends for outside data: an own
`__proto__` key anywhere inside a domain's preloaded state, which `JSON.parse` preserves, is refused
by path at construction. The scan is per domain, so it starts at `preloadedState[domain]` rather
than at the object you pass — a key at that outer level names no hosted domain and is ignored and
logged like any other.

Only written fields belong on the wire. Views recompute. Seeding from storage and hydrating a server
render are the same operation here: there is no declared server role and no pinned baseline, so a
server render is one scope per request and the client is a scope built from what it serialised.
See [[React#ssr-and-hydration]].

## Diagnostics

Logger, level and error reporting are scope options, so two scopes in one process never write into
each other's sinks.

```ts
const scope = createScope({
  domains: [cart],
  logger: myLogger,
  logLevel: 'debug',
  onUnhandledError: (error, action) => report(error, action?.type),
})
```

| Setting            | Default           | Job                                            |
| ------------------ | ----------------- | ---------------------------------------------- |
| `logger`           | `console` adapter | Receives diagnostic and error calls            |
| `logLevel`         | `'silent'`        | Enables `info` or `debug` diagnostics          |
| `onUnhandledError` | `logger.error`    | Receives failures with no caller-owned promise |

The three are validated together and refused whole — a scope with half-valid settings is worse than
one that never opened. They are construction-time state; a test wanting a different level builds a
second scope.

`onUnhandledError` is handed the error and the action's address, not an `emit`. A reporter that
raises a toast closes over the scope it belongs to:

```ts
let scope: Scope<'cart' | 'toasts'>
scope = createScope({
  domains: [cart, toasts],
  onUnhandledError: (error, action) => {
    void scope.emit('toasts.raise', { message: action?.type.startsWith('cart.') ? 'Cart error' : 'Error' })
  },
})
```

A command's own rejection never reaches the reporter — it is the caller's — so a "toast on any
failure" rule is that reporter plus one `scope.on('*', …)` tap on the `.failed` addresses.

`logger.error` is never gated by `logLevel`. A silent trace is not a silent failure channel.

| Level      | Events                                                            |
| ---------- | ----------------------------------------------------------------- |
| `'silent'` | none — but see above: refusals still reach `logger.error`         |
| `'info'`   | `rejected`, `superseded`, `disposed`                              |
| `'debug'`  | `started`, `folded`, `effects`, `settled`, plus all `info` events |

`folded` means committed, not attempted, and is omitted for a no-op fold. A state-changing pure action
emits `started -> folded -> effects`; a successful command doubles that and ends in `settled`.

```ts
type LogRecord = {
  scope: string
  type?: string
  address?: string
  __seq?: number
  __originSeq?: number
  fields?: Readonly<Record<string, readonly string[]>>
  cause?: string
}
```

`fields` holds changed top-level field names per domain, views included. `cause` says what enqueued
the job **on the current synchronous stack** — `'emit'`, an address, or a watcher identifier. It is
not a causal chain across time: a handler that emits after an `await` has no stack left to read. The
label says what can be proved rather than what would be convenient.

**Privacy ceiling.** The diagnostic path never carries action input, result, error, state or derived
values, and `onUnhandledError` receives a `ReportedAction` — `type` and the stamps only. Three routes
can still carry application data: `scope` is an unrestricted string you chose, `fields` contains keys
you authored, and `logger.error` receives raw error objects, which contain whatever the throwing code
attached. Eddy narrows what it constructs and cannot narrow what it is given.

Logger calls are host code inside a dispatch path, so they are contained: synchronous throws are
swallowed, rejected thenables are marked handled without being awaited, and a logger's own dispatch is
dropped by a re-entrancy guard. A reporter that throws does not silence what it was reporting — both
errors reach `console.error`, deliberately not the configured logger, because a caller who supplied a
broken reporter has often supplied the logger beside it.

Logging is not development-only. If production enables it, production pays for it.

## Isolation

Two scopes have separate written state, view caches, queues, commands, listeners, watcher teardowns
and diagnostics. The boundaries:

- factory seeds returning module-owned nested references share those references;
- effect closures can share module state;
- the action counter is realm-global, and duplicate package instances share it.

A per-request scope is necessary for SSR isolation. It is not sufficient if the domain implementation
keeps user data in a module array beside it.

## Disposal

`dispose()` is idempotent and fully synchronous. It marks the scope disposed, rejects queued work,
rejects live command promises and aborts their signals, clears subscribers and listeners, runs watcher
teardowns, and clears watcher values and view caches.

| Operation                     | After disposal                                                      |
| ----------------------------- | ------------------------------------------------------------------- |
| `read`                        | still returns the last committed state                              |
| `getState`, `getWrittenState` | throw `CommandAborted`                                              |
| `emit`                        | rejected promise carrying `CommandAborted`                          |
| `subscribe`, `on`             | no registration, a no-op cleanup, and an ungated `error` diagnostic |
| repeated `dispose`            | no-op                                                               |

`read` survives because a component unmounting mid-render still has to answer, and it answers with
committed history rather than a live cache. The other reads are refused because a disposed scope
serving a snapshot is how ownership bugs stay invisible.

`subscribe` and `on` are refused **without throwing**: React's `useSyncExternalStore` subscribes from
a passive effect, and under StrictMode the captured scope is already disposed and rebuilt. Throwing
would turn an ordinary remount into a crash, so it is a no-op registration and a log line instead.

**Disposing from inside a reaction does not stop the reactions after it.** One boundary is drawn, and
a fold that has already committed delivers everything wired to it. So a logout that disposes the scope
from a subscriber still fires the domain effect wired to that logout, and an effect that POSTs will
POST with the credential the logout was invalidating. A reaction that must not outlive the scope has
to check for itself.

Disposal cannot force a handler to stop. It aborts `ctx.signal`, settles the caller, and ignores any
later outcome. A handler ignoring the signal may continue external work and retain its closure. Own
the lifetime or own the leak.

There is no per-domain disposal. Domain lifetimes that differ belong in different scopes.
