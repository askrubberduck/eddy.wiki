# Dispatch

What happens between `scope.emit(…)` and the promise it returns settling. The duck has one rule for
this page: every sentence names a moment, because "eventually" is where state bugs live.

## Addresses

An address is `domain.action`. A command has two more: `domain.action.done` and
`domain.action.failed`. Both segments are identifiers — `[A-Za-z_$][A-Za-z0-9_$]*` — and neither is
`__proto__`.

Only the base address is invocable. The outcomes are observable: `on`, `effects` and `scope.on` may
name them, `emit` may not, and naming an outcome of a `reduce` is refused because a fold has none.

## `emit`

```ts
const item = await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })
await scope.emit('cart.clear')
```

`emit` returns a native promise, always, and rejects rather than throws, always:

- a `reduce` resolves with `undefined` once its fold has committed;
- a `cmd` resolves with what the handler returned, or rejects with what it threw — or with
  `CommandAborted` when the scope cancelled it;
- an address that does not parse, names a domain the scope does not host, names an action the
  domain does not declare, or names an outcome, rejects;
- a fold that throws rejects the promise that caused it;
- an `emit` after `dispose()` rejects with `CommandAborted`.

`emit` validates the address and the scope's lifetime. It does not validate `input`. A typed call
site cannot pass the wrong shape; an untyped one — a socket payload, a form — should be validated
where the data enters the application, before it enters the store.

A top-level `emit` of a `reduce` runs the whole fold, and every fold it cascades into, before it
returns. The promise is already settled by the time you `await` it.

**The promise covers the fold, not the reactions to it.** An effect or a watcher handler runs to
its first `await` inside the dispatch; whatever it does after that happens after the caller has
resumed, and `settled()` from `/testing` does not wait for it either. Work a caller must see
finished is a command the caller awaits — an `auth.init` that awaits the neighbour commands it
depends on — never a reaction the caller cannot see.

## The order of one dispatch

For a `reduce`, one pass. For a `cmd`, three: the call, then the handler, then the outcome.

1. **Stamp.** The action gets `__seq`, a number issued in dispatch order across every scope in the
   process, and is frozen at the top level.
2. **Observe.** `onAction`, if the scope has one, sees a copy of the action before anything folds.
3. **Fold.** Every domain that owns the address or wires it with `on` drafts its stages. Nothing is
   published until every draft is done: a stage that throws in any domain rolls back all of them
   and rejects the promise. This is the transaction; [[Architecture]] has the mechanism.
4. **Commit.** If anything moved, the new state is published, subscribers are notified, and
   watchers run. A dispatch that moves nothing commits nothing, notifies nobody, and runs no
   watcher — but it did happen, and step 5 still sees it.
5. **React.** `effects` wired to the address run, then `scope.on` listeners for the exact address,
   then `scope.on('*')` listeners. Each runs to its first `await`; none is awaited.
6. **Settle.** The promise resolves.

For a command, step 3 folds the `called` stage and step 6 does not happen yet. The handler starts
after the `called` fold has committed, with a `ctx` whose `state` reads live. When the handler
settles, the outcome is dispatched as a second action — `cart.add.done` carrying `result`, or
`cart.add.failed` carrying `error` — and that dispatch runs steps 1 to 5 again, folding `done` or
`failed` and then `finally`. Then step 6: the caller's promise resolves with the result or rejects
with the error.

## Stages

| Stage     | Folds on                        | `action` carries  |
| --------- | ------------------------------- | ----------------- |
| `called`  | `cart.add`                      | `input`           |
| `done`    | `cart.add.done`                 | `input`, `result` |
| `failed`  | `cart.add.failed`               | `input`, `error`  |
| `finally` | either outcome, after its stage | `input`           |

Within one action, stages fold in that order and each one reads the state the previous one
produced, views included: a `finally` that reads `state.subtotal` sees the subtotal after `done`
moved the items. A stage returns a partial, or `undefined`, `null` or `{}` for "nothing moved".

**A terminal stage that throws does not change the outcome.** The handler finished; what it
returned is what the caller asked about. A `done` reducer that throws while recording that result
is a second failure: it is reported through `onUnhandledError`, the fold is rolled back, and the
caller's promise still resolves with the handler's result. A charge that was made must not look
unmade because the bookkeeping tripped.

## `latest`

```ts
search: cmd(async (input, ctx) => api.search(input.text, ctx.signal), {
  latest: true,
  done: (_state, action) => ({ results: action.result }),
}),
```

A second `emit` of a `latest` command while the first is in flight supersedes it:

- the first call's `ctx.signal` aborts, with a `CommandAborted` as its reason;
- the first promise rejects with that `CommandAborted` — message
  `Command 'cart.search' was superseded by a newer call`;
- the first handler's outcome, whenever it arrives, folds nothing: no `done`, no `failed`, no
  `finally`.

The last point is why `latest` beside a `finally` stage is refused at authoring: cleanup keyed to
the superseded input would never run. Do that cleanup in the handler, around its `await`, where the
cancellation is visible.

A superseded handler that rejects with the reason installed on its signal is a cancellation, not a
fault, and is not reported. One that rejects with anything else — its own error, after the abort —
is a handler bug and reaches `onUnhandledError`, because nothing else will mention it.

`latest` cancels a call. It cannot un-happen a side effect the handler already performed. Pass the
signal to the work.

## `join`

```ts
load: cmd(() => api.load(), { join: true, done: (_state, action) => ({ data: action.result }) }),
```

A second `emit` of a `join` command while the first is in flight does not start a second handler:
the caller receives the first call's promise, computed from the first call's input. One request,
many awaiters. A command declares `latest` or `join`, never both.

**A `join` handler that never settles wedges the address for the life of the scope.** There is no
timeout and no cancel. A handler that can hang must bound its own work.

On an instanced domain both `latest` and `join` are per instance: two instances are two subjects,
and a call on one neither supersedes nor joins a call on the other.

## Stale outcomes

`latest` is cancellation. Where overlapping calls are legitimate and the state should keep only the
newest, correlate instead. Every terminal action carries `__originSeq`, the `__seq` of the call it
came from, and `isStale` compares it with a number the state kept:

```ts
import { isStale } from '@askrubberduck/eddy'

load: cmd(fetchSummary, {
  called: (_state, action) => ({ requestSeq: action.__seq }),
  done: (state, action) => (isStale(action, state.requestSeq) ? undefined : { summary: action.result }),
}),
clear: reduce((_state, action) => ({ summary: null, requestSeq: action.__seq })),
```

`isStale(action, seen)` is `true` when both numbers exist and differ. A plain action that stores
its own `__seq` — `clear` above — drops every response still in flight, which is what a versioned
request pipeline does by hand.

## The cascade guard

An effect that emits, a watcher that emits, an `on` fold whose neighbour reacts — every one of
these enqueues onto the drain already running, and the drain does not return until the queue is
empty. A loop among them never ends on its own. The guard ends it: after 10 000 actions in one
drain, the queue is dropped, every promise in it rejects with a `CascadeAborted`, and the same
error reaches `onUnhandledError`.

`CascadeAborted` is a class, not prose: `scope` is the scope's name, `limit` is the bound, and
`causes` is the last ten addresses that emitted into the loop, oldest first, which is the question
you will actually be asking. Every fold that ran before the guard fired committed atomically; the
store is coherent, and where the sequence stopped is arbitrary. The scope stays usable, and
`inspect().cascades` counts how many times this has happened.

The limit is a constant. A cascade that legitimately approaches ten thousand actions is a design
question, not a configuration one.

## Errors, and where they go

| What failed                                                                        | Who hears about it                                                 |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| An address, an unhosted domain, an undeclared action, a disposed scope             | The `emit` promise, rejected                                       |
| A stage of a `reduce`, or the `called` stage of a `cmd`                            | The `emit` promise, rejected; nothing committed                    |
| A command handler                                                                  | The `emit` promise, rejected, after `failed` and `finally` fold    |
| A `done`, `failed` or `finally` stage                                              | `onUnhandledError`; the promise settles with the handler's outcome |
| A superseded handler rejecting with its own error                                  | `onUnhandledError`                                                 |
| A watcher source, a watcher handler, a teardown, an effect, a listener, `onAction` | `onUnhandledError`; the dispatch continues                         |
| The cascade guard                                                                  | Every queued promise, and `onUnhandledError`                       |

`onUnhandledError` receives the error and a `ReportedAction` — the address and the sequence stamps,
never `input`, `result`, `error` or an instance id, because a reporter is the one channel an
application wires off-process. A command's own rejection never reaches it: that failure has an
owner, and the owner is whoever called `emit`. A "toast on any failure" rule is therefore
`onUnhandledError` plus one `scope.on('*', …)` tap on the `.failed` addresses.

## The action object

```ts
type DispatchedAction = {
  readonly type: string
  readonly input?: unknown
  readonly result?: unknown
  readonly error?: unknown
  readonly __seq?: number
  readonly __originSeq?: number
  readonly __instance?: string
  readonly __generation?: number
}
```

`__seq` is issued at dispatch, in order, from one counter shared by every scope in the process, so
two scopes never issue the same number. `__originSeq` is on terminal actions only. `__instance` and
`__generation` name the instance a command was emitted for; see [[Scopes#instances-and-handles]].
The object is frozen at the top level; the payload is yours and was never copied.

Every `on` reducer, `effects` handler and `scope.on` listener receives the action typed for its
address, stamps included: `action.input` for a base address, `action.result` on `.done`,
`action.error` on `.failed`. A `scope.on('*')` listener receives the union of every address the
scope can dispatch, discriminated by `type`, so a check on `action.type` narrows without a cast.
