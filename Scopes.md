# Scopes

A scope is one store. It hosts a set of domains, owns the dispatch queue, and is reached by
reference — by the code that created it, by a provider that was handed it, by nothing else. There
is no global. Two scopes in one process are two stores that share a sequence counter and nothing
else, which is what makes a scope per test, per request, or per tenant an ordinary thing to have.

```ts
import { createScope } from '@askrubberduck/eddy'

const scope = createScope({ name: 'main', domains: [catalog, session, cart] })
```

## `createScope`

```ts
type ScopeOptions = {
  name?: string
  domains: readonly Domain[] // what defineDomain returns
  preloadedState?: { [domain]?: Partial<WrittenState> }
  onAction?: (action: DispatchedAction) => void
  logger?: Logger
  logLevel?: 'silent' | 'info' | 'debug'
  onUnhandledError?: (error: unknown, action: ReportedAction | undefined) => void
}
```

`name` defaults to `anonymous-N`. It appears in every diagnostic and every error, so give a scope a
name if you would like to know which one is complaining.

`domains` is the whole set. The scope's view of each definition is fixed here: declarations are
read once into private records, seeds are produced, neighbours are resolved, wires are checked,
and the first assembled state of every domain is published. Anything that goes wrong throws from
`createScope`, naming the scope and the domain:

- a domain hosted twice, or named with something that is not an identifier;
- a neighbour in `uses` the scope does not host;
- an `on` or `effects` key naming a domain in `uses` that has no such action;
- a seed or a preload that the [[State]] contract refuses;
- a definition whose declarations the runtime could never reach — a symbol key, a non-enumerable
  entry, an inherited one — because a definition may arrive by hand and is checked as if it had.

An `on` or `effects` key naming a domain the scope does not host at all is not an error: the wire
is dropped and logged on the `error` channel. A blueprint written for a larger scope may be hosted
by a smaller one.

The type of the returned scope is `Scope<'catalog' | 'session' | 'cart'>` — the hosted names, and
only those. `emit`, `read`, the hooks built from it: every surface refuses an address the scope
cannot answer, at the keystroke.

## Reading

```ts
scope.read('cart') // { items, pending, error, subtotal } — written fields and views
scope.read('cart').subtotal
scope.getState() // { catalog: …, session: …, cart: … }
scope.getWrittenState() // the same, views omitted and deep-copied
```

`read(domain)` returns the domain's readable state: written fields plus every view, one object,
the same reference until something in it moves. It is shallow-readonly in TypeScript and deep-frozen
in development. A read of a domain the scope does not host is an error; a read of an instanced
domain is refused at the argument, because it has no single state — see below.

`getState()` returns the root, keyed by domain. It shows an instanced domain as its aggregate.

`getWrittenState()` returns written fields only, copied, in exactly the shape `preloadedState`
accepts back. Persist that, `JSON.parse` it later, and hand it to `createScope`; views recompute.
Handing `getState()` back instead is refused, because a preload carrying a view key is refused.

## Preloading

```ts
const scope = createScope({ domains: [cart, session], preloadedState: JSON.parse(saved) })
```

`preloadedState` is keyed by domain name, and each entry is a partial of that domain's written
fields, merged over the seed at the top level. A key naming no hosted domain is ignored and
logged at `info`. A view key is refused. A `Date` is refused in development.

The payload crossed a trust boundary, and one check runs to its leaves in every build: an own
`__proto__` key anywhere inside a domain's preload is refused by path, because `JSON.parse`
preserves it and a reader copying the object out with `Object.assign` would have its prototype
replaced. That is the store's business; whether a cart item has a valid SKU is yours, and belongs
before `createScope`.

Development freezes the accepted payload. Production copies it, so the object you keep holding is
not the object the fold builds on.

An instanced domain preloads by id: `{ draft: { 'row-1': { text: 'hi' } } }`.

## Observing

```ts
const stop = scope.subscribe(() => render(scope.read('cart')))
const off = scope.on('cart.checkout.done', action => track(action.result))
const all = scope.on('*', action => log(action.type, action.__seq))
const some = scope.on(['cart.add.done', 'session.signOut'], action => …)
```

`subscribe` fires after every commit that moved something, with no payload: read what you need.
This is the seam a rendering layer binds to.

`on` fires after the fold of the named action has completed, whether or not it moved anything, with
the typed action. An outcome address may be named only for a command. `'*'` names every action the
scope dispatches, typed as their union, and is the one subscription that keeps observing when a
domain gains an action; a list registers each member independently, checks every member before
registering any, and returns one unsubscriber for all of them. An empty list is refused.

Listeners run after the domain's own `effects`, exact addresses before `'*'`, and none is awaited.
A listener that throws is reported and does not stop its neighbours.

## Settings

```ts
const scope = createScope({
  domains: [cart],
  logger: myLogger,
  logLevel: 'debug',
  onUnhandledError: (error, action) => report(error, action?.type),
})
```

| Setting            | Default        | Job                                                                               |
| ------------------ | -------------- | --------------------------------------------------------------------------------- |
| `logger`           | `console`      | `debug`, `info` and `error` functions                                             |
| `logLevel`         | `'silent'`     | `'info'` for supersessions, rejections and disposal; `'debug'` for every dispatch |
| `onUnhandledError` | `logger.error` | Receives every failure that has no caller-owned promise                           |

They are validated together and refused whole, and they are construction-time: a test that wants a
different level builds a second scope. `error` lines are never gated by `logLevel` — a silent trace
is fine, a silent failure channel is not — and a log record is metadata only: scope, address,
sequence stamps, the names of fields that moved. No payload reaches a sink through any channel
eddy hands a host.

`onUnhandledError` is handed the error and a `ReportedAction` — `type`, `__seq`, `__originSeq` —
never an `input`, a `result` or an instance id. It receives no `emit`. A reporter that raises a
toast closes over the scope it belongs to:

```ts
let scope: Scope<'cart' | 'toasts'>
scope = createScope({
  domains: [cart, toasts],
  onUnhandledError: (error, action) => {
    void scope.emit('toasts.raise', { message: action?.type.startsWith('cart.') ? 'Cart error' : 'Error' })
  },
})
```

A command's own rejection never reaches the reporter — it is its caller's — so "toast on any
failure" is that reporter plus one `scope.on('*', …)` tap on the `.failed` addresses. A reporter
that itself throws is backstopped to `console.error`, not to the supplied logger, because a broken
reporter usually arrived with a broken logger beside it.

`onAction` is different from all of these: it sees a copy of every action before the fold, in
dispatch order. It is what `/testing`'s `createTestScope` uses to record.

## `inspect`

```ts
scope.inspect() // { queueDepth, inFlight: ['cart.add'], live, cascades: { count, lastCause } }
```

A window, never a lever. `queueDepth` is non-zero only when read from inside a dispatch;
`inFlight` names every command whose handler has not settled, addresses only; `live` counts the
invocations the scope still owns; `cascades` counts how many drains the guard has aborted. Nothing
in eddy reads it; `/testing`'s `settled` does.

## Instances and handles

```ts
const handle = scope.instance('draft', 'row-1') // { id, read(), emit, dispose() }
handle.read().text
await handle.emit('draft.type', 'hello')
scope.instances('draft') // { 'row-1': { text: 'hello', saved: false } }
handle.dispose()
```

An instanced domain ([[Domains#instanced-domains]]) is reached through handles. `instance(domain,
id)` takes a lease on the instance called `id`, seeding it if it does not exist yet, and returns a
handle whose `emit` carries the identity: the terminal fold of a command emitted through it lands
in that instance, even if the id was released and retaken while the handler ran, in which case the
fold is dropped and reported rather than landing on a stranger.

Leases count. The last handle to `dispose` removes the instance and its state. A handle that has
been released refuses `read` and `emit`; take a new one. `instances(domain)` is the live aggregate
keyed by id, `undefined` for an id nobody holds, and it is the only surface that speaks the
aggregate: `read`, `useDomain`, `useDomainValue` and `ctx.read` refuse an instanced domain at the
argument, and `instances` refuses an ordinary one.

Two handles on one id share the instance and each holds its own lease. A command in flight when
the last lease goes still settles its caller's promise with the handler's outcome.

## `dispose`

```ts
scope.dispose()
```

Idempotent and synchronous. It rejects everything queued and every command still in flight with
`CommandAborted`, aborts their signals, clears subscribers and listeners, runs every watcher
teardown, and clears the view caches. A terminal outcome that had committed before disposal
interrupted its reactions still resolves.

| After disposal                | Answer                                                           |
| ----------------------------- | ---------------------------------------------------------------- |
| `read`, `instances`           | The last committed state, still                                  |
| `getState`, `getWrittenState` | Throw `CommandAborted`                                           |
| `emit`, a handle's `emit`     | A rejected promise carrying `CommandAborted`                     |
| `instance`                    | Throws `CommandAborted`                                          |
| `subscribe`, `on`             | No registration, a no-op unsubscriber, and an `error` diagnostic |
| `inspect`                     | Zeros, and the cascade count it had                              |
| `dispose` again               | Nothing                                                          |

`read` survives because a component unmounting mid-render still has to answer with something, and
the last committed state is the truthful something. `subscribe` and `on` refuse without throwing
because React subscribes from a passive effect, and under StrictMode the scope a component captured
may already be disposed and rebuilt; a throw there turns a remount into a crash. A subtree that
renders once and never updates is the shape that leaves the diagnostic instead.

A watcher or an effect already scheduled by a fold that committed before `dispose()` still runs.
Disposal draws one boundary for every job kind, and it is at the queue, not inside a reaction. An
effect that POSTs with a credential a logout invalidated has to check for itself.
