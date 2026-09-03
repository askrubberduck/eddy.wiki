# Testing

Test scopes, action recording, and waiting without superstition. The duck's view of async tests:
a `setTimeout(…, 50)` is a confession, not a strategy.

```ts
import { createTestScope, flush, resetVersion, settled } from '@askrubberduck/eddy/testing'
```

## `createTestScope`

```ts
const scope = createTestScope({ domains: [catalog, cart] })

await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })

scope.actionTypes() // ['cart.add', 'cart.add.done']
scope.actions() // the same, whole actions, stamps included
scope.clearActions()
```

An ordinary scope — every option `createScope` takes, the same `emit`, `read`, `on` and `dispose` —
that records every action in dispatch order through `onAction`. A recorded action is the copy
`onAction` saw, before the fold, so a stage cannot have touched it. `name` defaults to `test-N`.
Pass your own `onAction` and it runs after the recorder.

Build a scope per test. Two tests sharing one share its state, its listeners and its in-flight
commands, and the failure that produces is the kind that passes alone.

## Waiting

Prefer awaiting the promise that owns the work: `await scope.emit('cart.add', input)` resolves
when the outcome has folded, with the result in hand. Most tests need nothing else.

`settled(scope)` asks the scope. It returns once nothing is queued and no command handler is
outstanding, and throws rather than hangs — naming the scope and the addresses still in flight —
after a timeout that defaults to one second (`settled(scope, { timeout })`). Use it whenever the
thing being waited for is the scope's own work: a cascade of commands an effect started, a
`latest` chain, anything `emit` was not awaited for.

`flush(times = 3)` yields to the host `times` macrotasks. It waits for nothing in particular, which
is exactly right for work the scope does not track: an effect's continuation past its own `await`,
a watcher handler's timer, a superseded handler that is still running. `settled` returns without
those, because they are not the scope's work. The count is wall-clock tuning: `setTimeout(…, 0)`
has a floor, so `flush(20)` buys roughly twenty milliseconds. Where a number is standing in for
"until the scope is quiet", `settled` says so directly, and increasing `times` until CI stops
complaining is how a suite learns to lie.

## Commands

A handler is a function, and a test controls it by controlling what it calls:

```ts
const gate = deferred<Item>()
api.reserve = () => gate.promise

const adding = scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })
expect(scope.read('cart').pending).to.equal(true)

gate.resolve({ sku: 'MUG-1', qty: 2, price: 900 })
expect(await adding).to.deep.equal({ sku: 'MUG-1', qty: 2, price: 900 })
expect(scope.read('cart').pending).to.equal(false)
```

A `latest` command's loser rejects with `CommandAborted`; assert the rejection rather than
swallowing it, or the test passes for the wrong reason. A `join` command's second caller resolves
with the first's result; assert both promises.

## Reactions

Effects and watchers are not awaited by `emit`. A test that asserts what an effect did asserts a
side effect, and the honest shape is a fake with a promise: the effect calls `api.audit`, the fake
records the call and resolves a deferred, the test awaits the deferred. `flush()` is the blunt
alternative for an effect whose only work is another emit.

Errors that reach `onUnhandledError` are the test's to catch: pass a reporter that collects, and
assert the collection is empty at the end. A default reporter writes to `console.error`, which a
suite reads as noise and a bug as camouflage.

## `resetVersion`

Sequence numbers come from one counter shared by every scope in the process. A test that asserts
exact `__seq` values across a fresh scope may reset it in a development build; a production build
ignores the call, because reissuing numbers already in flight would make `isStale` call a stale
response fresh. Most tests should assert order — `a.__seq < b.__seq` — and leave the counter alone.

## React

Render with a scope per test through `ScopeProvider`, and dispose it in `afterEach`. A hook that
subscribed after the scope was disposed registers nothing and logs an `error`; a test that sees that
line has ordered its cleanup wrong. `useDomainInstance` takes its lease in a passive effect, so an
assertion about the aggregate belongs after `act`, not inside the render.
