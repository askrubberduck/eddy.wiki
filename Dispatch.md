Actions name facts. Commands perform work and turn the outcome into another fact, which is to say
another action. Both go through one queue, in one order, under one set of rules. A separate
async-event theology would not improve it.

## Two action kinds

```ts
type CartActions = {
  clear: Reduce
  remove: Reduce<{ sku: string }>
  add: Cmd<{ sku: string; qty: number }, CartItem>
}
```

| Marker               | Wrapper                 | Behaviour                                                            |
| -------------------- | ----------------------- | -------------------------------------------------------------------- |
| `Reduce<Input>`      | `reduce(stage)`         | Folds one invocation action; no handler or outcome                   |
| `Cmd<Input, Result>` | `cmd(handler, stages?)` | Folds an invocation, runs a handler, then folds `.done` or `.failed` |

The markers are type-only. The wrappers create the declarations `defineDomain` and `createScope`
validate.

## Addresses

For a command named `cart.add`:

| Address           | Payload                                       |
| ----------------- | --------------------------------------------- |
| `cart.add`        | `{ type, input, __seq }`                      |
| `cart.add.done`   | `{ type, input, result, __seq, __originSeq }` |
| `cart.add.failed` | `{ type, input, error, __seq, __originSeq }`  |

A pure action has only its invocation address; `cart.clear.done` is invalid because nothing ran that
could finish. Segments are JavaScript identifiers. `emit` accepts only the first form — outcome
addresses belong to command completion, not to callers impersonating the command runner. `scope.on`,
`on` and `effects` may observe terminal forms, but only for actions declared as commands.

`__seq` is a realm-wide, 1-based action order. `__originSeq` points from an outcome back to the
invocation that caused it:

```text
cart.add        __seq: 41
cart.add.done   __seq: 42  __originSeq: 41
```

The counter lives behind a `Symbol.for` key, so duplicate package instances share it and worker
threads each keep their own.

## `emit`

```ts
const item = await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })
await scope.emit('cart.clear')
```

`emit` always returns a native promise:

- commands resolve with the handler result, or reject with its error — unless the scope cancelled
  the invocation, which rejects with `CommandAborted`;
- pure actions resolve with `undefined`;
- address validation and fold failures reject the same promise;
- a top-level pure action completes its synchronous fold before `emit` returns.

The promise covers the fold, not the reactions to it. An effect or a watcher handler runs to its
first `await` inside the dispatch; whatever it does after that happens after the caller has resumed,
and `settled()` from `/testing` does not wait for it either. Work a caller must see finished is a
command the caller awaits — an `auth.init` that awaits the neighbour commands it depends on — never
a reaction the caller cannot see.

`emit` validates the address, the hosted domain, the declared action, and scope lifetime. It does not
validate `input`. Validate external data before emitting it.

`scope.emit` refuses an instanced domain's address at the type, because a scope-level emit names no
instance for the fold to land in. Emit those from the handle `scope.instance(domain, id)` or
`useDomainInstance` returns, or from `ctx.emit` inside the domain's own command — each carries the
identity. Observing them is unaffected: `scope.on('draft.save')` and both of its terminal addresses
are unchanged.

## Reducers

A reducer that folds nothing declares an action that exists to be observed: `registered: reduce({})`
notifies nobody and commits nothing, and `on`, `effects` and `scope.on` still see it.

`reduce` takes a constant partial state or a function:

```ts
clear: reduce({ items: [] })

remove: reduce((state, action) => ({
  items: state.items.filter(item => item.sku !== action.input.sku),
}))
```

A stage returns a partial object of written fields, or nothing — `undefined` and `null` both mean
"leave state alone". Returned keys are merged; omitted keys are untouched. There is no delete
operation.

Anything else is refused where it is folded, in every build: a reducer returning `'ab'` would
otherwise be enumerated into state fields `'0'` and `'1'`, and every later check would accept them.

Two rules about the fields, also in every build:

- **A view key is refused**, by a `hasOwn` per written key. The alternative was production keeping an
  invisible junk field or losing the write behind the derived value.
- **A key that arrives is a change, even holding `undefined`.** `{ note: undefined }` against a state
  with no `note` publishes the key and notifies.

What a stage may hold is the supported set in [[State]] — primitives, plain objects, arrays, and
nothing else. A fresh object of deeply equal values is a no-op: the existing domain object is
preserved and nobody is notified. Allocating first and discovering equality later is legal, if not a hobby worth
cultivating.

## Commands and stages

```ts
add: cmd(async (input, ctx) => api.add(input, ctx.signal), {
  called: { pending: true, error: null },
  done: (state, action) => ({ items: [...state.items, action.result] }),
  failed: (_state, action) => ({ error: String(action.error) }),
  finally: { pending: false },
})
```

| Action             | Stages, in order         |
| ------------------ | ------------------------ |
| Invocation         | `called`                 |
| Successful outcome | `done`, then `finally`   |
| Failed outcome     | `failed`, then `finally` |

Each effective stage materialises before the next runs, so `finally` reads state and views produced
by `done` or `failed`. A domain's own `on` reducer for the same address runs after its stages.

The handler receives:

```ts
type Ctx<TSelf, TReach> = {
  readonly state: Readable<TSelf>
  readonly signal: AbortSignal
  readonly version: number
  read<D extends TReach>(domain: D): Readable<D>
  emit(address, input?): Promise<…> // narrowed to TReach
}
```

`state` is a live getter: after an `await` it returns current state, not the invocation snapshot. If
a command needs start-time state, read and copy it before awaiting — naming a live getter `snapshot`
in local code does not change its temporal properties. `read` and `emit` are narrowed to the domain
plus its declared `uses`. `version` is the invocation's `__seq`. `signal` aborts on supersession or
scope disposal.

## `latest`

`latest: true` keeps one live invocation per command address, and per instance on an instanced domain
— two instances are two subjects. It cannot appear beside `finally`, because a superseded invocation
never reaches its terminal stages and cleanup keyed to the input that started it would strand. Do that
work in the handler, around the await, where the cancellation is visible.

When a newer invocation arrives the older promise rejects with `CommandAborted`, its `ctx.signal`
aborts, and its terminal action is suppressed. The older `called` stage may already have folded; there
is no rollback, and any side effect the handler performed remains in the universe. Cancellation is
cooperation, not time travel.

```ts
try {
  await scope.emit('search.run', { query })
} catch (error) {
  if (error instanceof CommandAborted) return
  throw error
}
```

Scope-initiated cancellation is marked handled, so ignoring the old promise raises no unhandled
rejection. **A handler that rejects with `ctx.signal.reason` is not reported as a failure** — that is
what passing the signal to cancellable work produces, and reporting it would file one telemetry entry
per keystroke of a typeahead. The test is identity against the reason the scope installed, not the
error's class: a handler raising its own `AbortError` has raised an error.

## `join`

`join: true` is the other answer to the question `latest` answers, and they are refused together.
Where `latest` cancels so the newest caller wins, `join` hands a second caller the invocation already
running:

```ts
refresh: cmd(async () => api.refreshToken(), {
  done: (state, action) => ({ token: action.result }),
  join: true,
})
```

Five components hitting a 401 emit `auth.refresh` five times. A plain command runs five handlers;
`latest` runs five and rejects four callers while a valid token sits in the store they asked for.
`join` runs one: every caller gets the first invocation's promise, one `called` stage folds, one
terminal action follows, one entry appears in `inspect().live`. Joining is per instance too, and lasts
while the invocation does.

**A handler that never settles wedges the address for the life of the scope.** Every later caller
receives the same never-settling promise, and there is no per-address cancel — only `dispose()`, which
costs the whole scope. Eddy will not time this out: a deadline is a policy the library cannot pick,
and it would convert a handler bug into a library-timed failure that may abort work which would have
completed. **Own the settling in the handler**, ordinarily with a transport timeout.
`inspect().inFlight` names the wedged address, which is how "still running" tells itself from "never
going to settle".

**The joiner's outcome is computed from the first caller's input**, and its `.done` action carries
that input. Commands shaped like a token refresh take no meaningful input, which is what makes the
limit acceptable.

There is no queue option. Serialise at the call site with `await`. The scope already owns a dispatch
queue; adding another for handlers would mostly improve the number of clocks involved.

## Stale outcomes

`latest` is cancellation. `isStale` is correlation for workflows that deliberately allow overlap:

```ts
done: (state, action) => (isStale(action, state.originSeq) ? undefined : { result: action.result })
```

It returns `true` only when `action.__originSeq` and the seen value both exist and differ. Absence is
not stale; hand-written `!==` checks commonly discard the first response and then congratulate
themselves for being defensive. Store `ctx.version` when the request starts.

## Order and cancellation

One queue, breadth-first, one transaction per action; a fold that publishes nothing notifies nobody.
[[Architecture]] owns the exact sequence, the cascade guard, the command state machine, and what
`dispose()` stops depending on where it is called from.

## Errors

Two channels, because there are two kinds of ownership.

| Failure origin                                                                | Destination                                                 |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Anything on an invocation pass — reducer, `on`, `called`, a view, the handler | Promise returned by `emit`                                  |
| Anything on a terminal pass — `done`, `failed`, `finally`, `on`, a view       | `onUnhandledError`; the promise keeps the handler's outcome |
| Ignored command promise                                                       | Host unhandled-rejection channel                            |
| `onAction`, subscriber, watcher, effect, teardown, `scope.on` listener        | `onUnhandledError`                                          |
| Logger callback                                                               | Contained and dropped                                       |
| Supersession or disposal                                                      | Awaiting caller; host noise suppressed                      |

**Nothing on a terminal pass changes what the caller gets.** That whole pass runs after the handler
settled, so a throw in it is a second, separate failure: reported, never substituted for the first. A
handler that resolved still resolves the `emit` even if `done` refused its result and nothing was
published.

So a resolved `emit` means the handler succeeded. It says nothing about whether state accepted the
result — deliberately: a completed side effect, a charge made, a row written, must not reach the
caller as a failure it may retry.

A cancelled invocation is the exception. Superseded or disposed, it rejects with `CommandAborted`
whatever its handler goes on to do, and that outranks everything above.

## The action object

One frozen action object reaches every participant of its dispatch. `onAction` is the exception and
receives a shallow copy, so identity comparison against what a reducer saw fails.

The freeze is shallow, on an object the library just built, so an early participant cannot reroute a
later domain's fold by writing `type`. **The payload inside is not covered.** It is the caller's own
object, passed by reference, so a participant that mutates it hands every later one the mutated
version. Treat it as shared and copy before keeping.
