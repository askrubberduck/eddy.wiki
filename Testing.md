You want to assert that emitting one thing dispatched another. In a store with a module-level
singleton that means remembering to reset it between tests, and finding out you forgot when a
suite passes alone and fails in CI.

Here a test builds its own scope, so isolation is the default rather than a discipline.
`@askrubberduck/eddy/testing` is a separate entry point adding an action recorder and reset helpers
on top of that. What it does not add is a second runtime with kinder semantics for tests — you are
testing the store you ship.

Test scopes come from `src/testing.ts#createTestScope`.

## Surface

```ts
import { createTestScope, flush, resetVersion } from '@askrubberduck/eddy/testing'
```

## `createTestScope`

```ts
const scope = createTestScope({
  name: 'cart-test',
  domains: [cart, session],
})

await scope.emit('cart.clear')

scope.actionTypes() // ['cart.clear']
scope.actions() // copied action records
scope.clearActions()
```

The returned object is an ordinary `Scope` plus:

| Method           | Result                                        |
| ---------------- | --------------------------------------------- |
| `actions()`      | A new array containing recorded action copies |
| `actionTypes()`  | Recorded `type` strings                       |
| `clearActions()` | Clears the recorder, not the scope            |

Recording uses `onAction`, so it happens before each fold. A recorded action proves the queue reached
the job; it does not prove the fold committed. Assert state as well when state is the contract.

`createTestScope` accepts `name`, `domains`, and an optional `onAction`. It does not accept
`preloadedState`. Use `createScope` when preload behaviour is the subject of the test.

## A useful test

```ts
const scope = createTestScope({ domains: [cart, session] })

const item = await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })

expect(item.sku).to.equal('MUG-1')
expect(scope.actionTypes()).to.deep.equal(['cart.add', 'cart.add.done'])
expect(scope.read('cart').items).to.have.length(1)
expect(scope.read('cart').subtotal).to.equal(1800)
```

This asserts the handler result, action protocol, written state, and derived state. An assertion that
would pass if the command never ran is not a test; it is ambient reassurance.

## Async work

Prefer awaiting the promise that owns the work:

```ts
await scope.emit('cart.add', input)
```

Use `flush(times = 3)` only for detached work such as effects or watchers whose promise is not exposed:

```ts
scope.emit('cart.clear')
await flush()
```

`flush` waits for `times` zero-delay timers. It is not a proof that arbitrary network, timer, or
recursive work has settled. If correctness depends on an exact completion signal, expose one from the
test adapter instead of increasing `times` until CI becomes superstitious.

## Reset global state

```ts
beforeEach(() => {
  resetVersion()
})
```

- `resetVersion()` resets the shared action counter so the next action receives version `1`. It is
  a no-op in a production build: a rewind reissues versions that are already in flight, and
  `isStale` compares by equality, so a genuinely new response would read as not stale against an
  older marker. Tests need the reset; nothing else does.

There is nothing else to reset. Diagnostics are `createScope` options, so a test that wants a
recording logger passes one to the scope it is testing and no other scope is affected.

Resetting versions is safe only when tests using the same package instance do not run concurrently.
Most tests should assert correlation and monotonic order rather than hard-coded global numbers.

## Waiting

```ts
await settled(scope)
```

`settled` asks the scope: it returns once nothing is queued and no command handler is outstanding,
and throws — naming the scope and the addresses still in flight — rather than hanging. Prefer it
whenever the thing being waited for is the scope's own work.

```ts
await flush()
```

`flush` yields to the host a fixed number of times. It waits for nothing in particular, which is
exactly right for work the scope does not track: an async effect is detached the moment it starts, so
no amount of asking the scope will reveal it. It is also the tool for a handler that has been
superseded and whose own timer is still running — that invocation is no longer live, so `settled`
returns immediately and correctly.

A count passed to `flush` is wall-clock tuning rather than a number of steps: `setTimeout(…, 0)` has
a floor, so `flush(20)` buys roughly twenty milliseconds, not twenty units of progress. Where that
number is standing in for "until the scope is quiet", `settled` says so directly.

## Failure assertions

Command, validation, reducer, stage, and view failures belong to the returned promise:

```ts
import assert from 'node:assert/strict'

await assert.rejects(scope.emit('cart.add', badInput), /out of stock/)
```

Reaction failures use `onUnhandledError`:

```ts
const errors: unknown[] = []
const scope = createTestScope({ domains: [cart], onUnhandledError: error => errors.push(error) })

await scope.emit('cart.triggerWatcher')
await flush()

expect(errors).to.have.length(1)
```

Ignored command rejections belong to the platform's unhandled-rejection channel, not
`onUnhandledError`. Test that behaviour in an isolated process because test runners install their own
listeners and are rarely neutral observers of process death.

## Assert the actual contract

- Reference stability requires `===` on an object or array, not equality between two numbers.
- `latest` requires proving the old promise rejects, its terminal action is absent, and the new result
  owns state.
- No-op delivery requires proving the action was recorded while the state reference and notification
  count stayed unchanged.
- Disposal requires proving the caller settles and the signal aborts; a handler may still ignore it.
- Logging privacy tests need a non-empty trace and positive proof that each sentinel entered the
  corresponding input, result, and error path.

Tests are executable documentation. Unlike prose, they at least object when reality changes.

See [the shop example](https://github.com/askrubberduck/eddy/tree/main/examples) for a runnable
contract tour.
