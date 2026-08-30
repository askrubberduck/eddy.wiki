Something happened, and something has to happen because of it. The usual split is one system for the
synchronous half and a second, stranger system for the asynchronous half, with its own vocabulary
you get to learn.

Here there is one. Actions name facts. Commands perform work and turn the outcome into another fact,
which is to say another action. Both go through the same stream, in the same order, with the same
rules — a separate async-event theology would not improve it.

Both are emitted through `src/scope.ts#emit`.

## Two action kinds

```ts
type CartActions = {
  clear: Reduce
  remove: Reduce<{ sku: string }>
  add: Cmd<{ sku: string; qty: number }, CartItem>
}
```

| Marker               | Runtime wrapper         | Behaviour                                                            |
| -------------------- | ----------------------- | -------------------------------------------------------------------- |
| `Reduce<Input>`      | `reduce(stage)`         | Folds one invocation action; no handler or outcome                   |
| `Cmd<Input, Result>` | `cmd(handler, stages?)` | Folds an invocation, runs a handler, then folds `.done` or `.failed` |

The markers are type-only. The wrappers create the declarations `defineDomain` and `createScope`
validate.

## Addresses and payloads

For a command named `cart.add`:

| Address           | Action payload                                |
| ----------------- | --------------------------------------------- |
| `cart.add`        | `{ type, input, __seq }`                      |
| `cart.add.done`   | `{ type, input, result, __seq, __originSeq }` |
| `cart.add.failed` | `{ type, input, error, __seq, __originSeq }`  |

A pure action has only its invocation address. `cart.clear.done` is invalid because nothing ran that
could finish.

The exported address types are useful for adapters and generic utilities:

```ts
type Invocable = AddressIn<'cart' | 'session'>
type Commands = CmdAddressIn<'cart' | 'session'>
type Observable = SubscribableIn<'cart' | 'session'>
type Added = ActionAt<'cart.add.done'>
type AddInput = InputOfAddress<'cart.add'>
type AddResult = ResultOfAddress<'cart.add'>
```

`__seq` is a realm-wide action order. `__originSeq` points from an outcome to the
invocation that caused it. See [[Architecture]] for the allocation rules.

## `emit`

```ts
const item = await scope.emit('cart.add', { sku: 'MUG-1', qty: 2 })
await scope.emit('cart.clear')
```

`emit` always returns a native `Promise`:

- commands resolve with the handler result or reject with its error, unless the scope cancelled the
  invocation, which rejects with `CommandAborted`;
- pure actions resolve with `undefined`;
- address validation and fold failures reject the same promise;
- a top-level pure action completes its synchronous fold before `emit` returns, despite returning an
  already-settled promise.

At runtime, `emit` validates the address, hosted domain, declared action, and scope lifetime. It does
not validate `input`. Validate external data before emitting it.

Outcome addresses cannot be emitted through the public API. They belong to command completion, not to
callers impersonating the command runner.

## Pure reducers

`reduce` accepts either a constant partial state or a function:

```ts
clear: reduce({ items: [] })

remove: reduce((state, action) => ({
  items: state.items.filter(item => item.sku !== action.input.sku),
}))
```

Returning `undefined` or `null` means no change. Returned objects are merged into written state;
missing keys remain untouched. There is no delete operation.

A fresh object containing deeply equal values is also a no-op. Eddy preserves the existing domain
object and notifies nobody. Allocating first and discovering equality later is legal, if not a hobby
worth cultivating.

## Commands and stages

```ts
add: cmd(async (input, ctx) => api.add(input, ctx.signal), {
  called: { pending: true, error: null },
  done: (state, action) => ({ items: [...state.items, action.result] }),
  failed: (_state, action) => ({ error: String(action.error) }),
  finally: { pending: false },
})
```

`latest: true` cannot appear beside a `finally` stage; `defineDomain` refuses that pair when it runs.
(`latest: false` is accepted, being the default said out loud.) A superseded invocation never reaches
its terminal stages, so cleanup keyed to the input that started it would strand — do that work in the
handler, around the await, where the cancellation is visible.

| Action             | Stages, in order         |
| ------------------ | ------------------------ |
| Invocation         | `called`                 |
| Successful outcome | `done`, then `finally`   |
| Failed outcome     | `failed`, then `finally` |

Each effective stage is materialised before the next stage runs. `finally` therefore reads state and
views produced by `done` or `failed`. If the domain also declares an `on` reducer for the same
address, the command's stages run first and the `on` reducer runs against their result.

A stage may return a partial state object, `undefined`, or `void`. Writing a view key is refused in
every build, by a `hasOwn` per written key — the alternative was production keeping an invisible junk
field or losing the write behind the derived value. Do not cast around the type system to create
invisible state.

### Command context

The handler receives:

```ts
type Ctx<TSelf, TReach> = {
  readonly state: Readable<TSelf>
  readonly signal: AbortSignal
  readonly version: number
  read<D extends TReach>(domain: D): Readable<D>
  emit: Emit<TReach>
}
```

- `state` is a live getter. After an `await`, it returns current state, not the invocation snapshot.
- `read` and `emit` are narrowed to the domain itself plus its declared `uses`.
- `version` is the invocation action's `__seq`.
- `signal` is aborted by `latest` supersession or scope disposal.

If a command needs start-time state, read and copy it before awaiting. Naming a live getter
`snapshot` in local code does not change its temporal properties.

## `latest`

`latest: true` applies per scope and command address — and on an instanced domain, per instance as
well. Two instances running the same command are two subjects, so neither supersedes the other, and a
call belonging to a replaced instance is never superseded by its successor's: they are different
instances that happen to share a name.

When a newer invocation arrives:

1. the older promise rejects with `CommandAborted`;
2. the older `ctx.signal` aborts with that error;
3. the older terminal `.done` or `.failed` action is suppressed;
4. the newer invocation proceeds normally.

The older invocation's `called` stage may already have folded. No rollback occurs. Its handler may
also continue if the underlying work ignores `AbortSignal`; any eventual result is discarded, but
external side effects are not. Cancellation is cooperation, not time travel.

Handle cancellation by type:

```ts
try {
  await scope.emit('search.run', { query })
} catch (error) {
  if (error instanceof CommandAborted) return
  throw error
}
```

Scope-initiated cancellation is marked handled internally, so ignoring the old promise does not emit
an unhandled rejection. An application command that throws its own `CommandAborted` without an
aborted signal receives no such privilege.

**A handler that rejects with `ctx.signal.reason` is not reported as a failure.** That is what
passing the signal to cancellable work produces, and filing it through `onUnhandledError` would put
one entry in the application's telemetry per keystroke of a typeahead. The test is identity against
the reason the scope installed, not the error's class: a handler that raises an `AbortError` of its
own has raised an error, and a handler that fails on its own account after being aborted is still
reported. Both of those are the handler's business, and the library cannot tell them from a real
fault.

## `join`

`join: true` is the other answer to the question `latest` answers, and they are refused together.
Where `latest` cancels the invocation in flight so the newest caller wins, `join` hands a second
caller the invocation already running:

```ts
refresh: cmd(async () => api.refreshToken(), {
  done: (state, action) => ({ token: action.result }),
  join: true,
})
```

Joining is per instance too, for the same reason and one sharper: a joiner of a replaced instance's
call would be handed a result whose fold is dropped, and told it succeeded while nothing was written.

Five components hitting a 401 emit `auth.refresh` five times. A plain command runs five handlers;
`latest` also runs five and rejects four callers while a valid token sits in the store they asked
for. `join` runs one: every caller receives the first invocation's promise, one `called` stage folds,
one terminal action follows, and one entry appears in `inspect().live`.

Joining lasts while the invocation does. Once it settles, the next `emit` starts a fresh one.

**A handler that never settles wedges the address for the life of the scope**, and this is the one
place `join` makes a handler bug worse rather than only sharing its outcome. Without `join`, two
emits are two invocations and a hung one costs its own caller. With `join`, every later caller
receives the same never-settling promise — twenty seconds later or twenty minutes — and there is no
per-address cancel: only `dispose()` clears it, which costs the whole scope.

Eddy will not time this out for you, and that is deliberate: a deadline is a policy the library
cannot pick, and it converts a handler bug into a library-timed failure that may abort work which
would have completed. **Own the settling in the handler.** A transport timeout is the ordinary
way — every HTTP client has one and it is where the reference application puts it, which is why this
failure needs a handler that hangs for some reason other than the network: an unresolved promise, a
forgotten `resolve`, an `await` on something that never comes.

`inspect().inFlight` names the wedged address and `inspect().live` counts it, which is how you tell
"still running" from "never going to settle" — the distinction that reporting exists for.

**The joiner's outcome is computed from the first caller's input**, and its `.done` action carries
that input rather than the joiner's. Commands shaped like a token refresh take no meaningful input,
which is what makes the limit acceptable; keyed joining, where callers join only when their inputs
match, would need a comparison over caller input on every emit, and the state contract governs state
rather than inputs. A handler that emits and awaits its own joined address awaits itself, the same
as any other self-await.

There is no queue option for commands. Serialise at the call site:

```ts
await scope.emit('orders.place', first)
await scope.emit('orders.place', second)
```

The scope already owns a dispatch queue. Adding another queue for handlers would mostly improve the
number of clocks involved.

## Stale outcomes

`latest` is cancellation. `isStale` is correlation for workflows that deliberately allow overlap.

```ts
done: (state, action) =>
  isStale(action, state.originSeq)
    ? undefined
    : { result: action.result },
```

```ts
isStale(action, seen)
```

returns `true` only when `action.__originSeq` and `seen` both exist and differ. Store
`ctx.version` when the request starts if the domain wants to compare the outcome later.

## What a stage may return

A stage returns a **partial object of written fields**, or nothing at all — `undefined` and `null`
both mean "leave state alone". Anything else is refused where it is folded, in every build: a
reducer that returned `'ab'` used to be enumerated into state fields `'0'` and `'1'`, and every
later check accepted them because by then they were ordinary string fields.

Two rules about the fields themselves, also in every build:

- **A view key is refused.** Development always refused it; production kept an invisible junk field
  or lost the write behind the derived value, so the same `hasOwn` per key now runs everywhere.
- **A key that arrives is a change, even holding `undefined`.** `{ note: undefined }` against a
  state with no `note` publishes the key and notifies, where before both sides read `undefined` and
  the shape change was discarded.

## The action object

One action object reaches every participant of its dispatch: every reducer that folds it, every
`on` entry, every effect, and every listener. `onAction` is the exception and receives a shallow
copy, so identity comparison against what a reducer saw fails.

It is frozen before it enters the queue, in every build — a shallow freeze on an object the library
just built, not the state walk development owns. An early participant therefore cannot reroute a
later domain's fold by writing `type`.

**The freeze stops there, and the payload inside is not covered.** It is the caller's own object,
passed by reference, so a participant that mutates it hands every later participant the mutated
version — `onAction` first, then the reducers, then any `on` reducer in another domain. Treat it as
shared and copy before keeping. One consequence runs the other way: if a reducer stores that object
in state, development's state freeze reaches back and freezes the caller's own object, where
production leaves it writable.

## Error routing

There are two channels because there are two kinds of ownership.

| Failure origin                                                                                                                         | Destination                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Address validation, or anything failing on an invocation pass — a reducer, an `on` reducer, the `called` stage, a view, or the handler | Promise returned by `emit`                                                          |
| Anything failing on a terminal pass — a `done`, `failed` or `finally` stage, an `on` reducer, or a view                                | The scope's `onUnhandledError`; the promise keeps the handler's outcome             |
| Ignored command promise                                                                                                                | Host `unhandledrejection` / `unhandledRejection` channel                            |
| `onAction`, subscriber, watcher, effect, watcher teardown, or `scope.on` listener                                                      | The scope's `onUnhandledError`                                                      |
| Logger callback                                                                                                                        | Contained and dropped; reporting a broken reporter through itself is not a strategy |
| Scope-caused supersession or disposal                                                                                                  | Awaiting caller; host-level noise suppressed if ignored                             |

A command handler rejection emits and folds `.failed` before the original promise rejects — unless
the invocation was cancelled first, in which case nothing terminal is emitted at all and the late
rejection reaches `onUnhandledError` instead.

**Nothing on a terminal pass changes what the caller gets.** The whole pass — `done`, `failed`,
`finally`, any `on` reducer wired to the outcome address, and every view recomputed beside them —
runs after the handler has already settled, so a throw anywhere in it is a second, separate failure:
reported through the scope's `onUnhandledError`, never substituted for the first. A handler that
resolved still resolves the `emit`, even if the `done` stage refused its result and nothing was
published; a handler that rejected still rejects with its own error, not with whatever the `failed`
stage threw on the way past. It is the pass that decides this, not which kind of participant failed.

So a resolved `emit` means the handler succeeded. It says nothing about whether state accepted the
result. That is the limit, and it is deliberate: a completed side effect — a charge made, a row
written — must not reach the caller as a failure it may retry.

A cancelled invocation is the other case, and the one the rule above does not cover. Superseded or
disposed, it rejects with `CommandAborted` whatever its handler goes on to do; usually it never
reaches its terminal stages, and if a stage is what disposed the scope, the cancellation still wins
over the outcome that stage was recording.

Install application error handling per scope:

```ts
const scope = createScope({
  domains: [cart],
  onUnhandledError: (error, action) => report(error, action?.type),
})
```

Omit it and failures reach that scope's `logger.error`, which defaults to the console. A reporter
that throws does not silence the failure it was handling: the original error and the reporter's own
go to `console.error`, deliberately not to the configured logger, because a caller who supplied a
broken reporter has often supplied the logger beside it.

This handler is for reaction code with no caller-owned promise. It does not consume ignored command
rejections. Wire the platform channel if the application uses fire-and-forget commands.

## Dispatch order

For exact ordering, nested emits, transaction boundaries, and the command state diagram, see
[[Architecture]]. That contract has one owner. Once is enough.
