A test builds its own scope, so isolation is the default rather than a discipline.
`@askrubberduck/eddy/testing` adds an action recorder and reset helpers on top of that. What it does
not add is a second runtime with kinder semantics — you are testing the store you ship.

```ts
import { createTestScope, flush, resetVersion, settled } from '@askrubberduck/eddy/testing'
```

## `createTestScope`

```ts
const scope = createTestScope({ name: 'cart-test', domains: [cart, session] })

await scope.emit('cart.clear')

scope.actionTypes() // ['cart.clear']
scope.actions() // copied action records
scope.clearActions() // clears the recorder, not the scope
```

An ordinary `Scope` plus those three. Recording uses `onAction`, so it happens before each fold: a
recorded action proves the queue reached the job, not that the fold committed. Assert state as well
when state is the contract.

It accepts `name`, `domains` and an optional `onAction`. It does not accept `preloadedState` — use
`createScope` when preload behaviour is the subject.

## A useful test

```ts
const scope = createTestScope({ domains: [cart, session] })

const item = await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })

expect(item.sku).to.equal('MUG-1')
expect(scope.actionTypes()).to.deep.equal(['cart.add', 'cart.add.done'])
expect(scope.read('cart').items).to.have.length(1)
expect(scope.read('cart').subtotal).to.equal(1800)
```

Handler result, action protocol, written state, derived state. An assertion that would pass if the
command never ran is not a test; it is ambient reassurance.

## Waiting

Prefer awaiting the promise that owns the work: `await scope.emit('cart.add', input)`.

`settled(scope)` asks the scope. It returns once nothing is queued and no command handler is
outstanding, and throws — naming the scope and the addresses still in flight — rather than hanging.
Use it whenever the thing being waited for is the scope's own work. A reaction's continuation past
its own `await` is not the scope's work, and `settled` returns without it.

`flush(times = 3)` yields to the host a fixed number of times. It waits for nothing in particular,
which is exactly right for work the scope does not track: an async effect is detached the moment it
starts, so no amount of asking the scope will reveal it. It is also the tool for a superseded handler
whose own timer is still running — that invocation is no longer live, so `settled` returns
immediately and correctly.

A count passed to `flush` is wall-clock tuning, not steps: `setTimeout(…, 0)` has a floor, so
`flush(20)` buys roughly twenty milliseconds. Where that number stands in for "until the scope is
quiet", `settled` says so directly. Increasing `times` until CI stops complaining is how a suite
becomes superstitious.

## Reset

```ts
beforeEach(() => resetVersion())
```

`resetVersion()` rewinds the shared action counter so the next action is version `1`. It is a no-op in
a production build: a rewind reissues versions already in flight, and `isStale` compares by equality,
so a genuinely new response would read as not stale. Safe only when tests sharing a package instance
do not run concurrently — prefer asserting correlation and monotonic order over hard-coded numbers.

There is nothing else to reset. Diagnostics are `createScope` options, so a test wanting a recording
logger passes one to its own scope and no other scope is affected.

## Failures

Command, validation, reducer, stage and view failures belong to the returned promise:

```ts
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
`onUnhandledError`. Test that in an isolated process: test runners install their own listeners and
are rarely neutral observers of process death.

## Assert the actual contract

- Reference stability needs `===` on an object or array, not equality between two numbers.
- `latest` needs proof that the old promise rejects, its terminal action is absent, and the new
  result owns state.
- A no-op fold needs proof that the action was recorded while the state reference and notification
  count stayed unchanged.
- Disposal needs proof that the caller settles and the signal aborts. A handler may still ignore it.
- Diagnostic privacy needs a non-empty trace and positive proof that each sentinel entered the
  corresponding input, result and error path.

Tests are executable documentation. Unlike prose, they at least object when reality changes.
