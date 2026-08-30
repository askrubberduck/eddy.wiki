The machine as built. [[Dispatch]] says what you can rely on; this page says how, and assumes you
want the queue rather than a metaphor for it. It starts at `src/scope.ts#createScope`.

## Blueprint and instance

A domain definition is inert: a name, a seed, and declaration maps. `createScope` copies those
declarations and creates the live state, view cache, listeners, command registry and FIFO queue.
Reusing one definition in two scopes creates two stores.

```mermaid
flowchart TD
  D["Domain definitions<br/><i>inert: name, seed, declarations</i>"]
  D -->|createScope| SA
  D -->|createScope| SB

  subgraph A["Scope A"]
    SA["queue · hosted state<br/>view caches · listeners"]
  end

  subgraph B["Scope B"]
    SB["queue · hosted state<br/>view caches · listeners"]
  end

  C(["<b>__seq counter on globalThis</b><br/>one per realm, shared by every scope"])
  SA -.->|stamps| C
  SB -.->|stamps| C
```

Two scopes share code and the action counter. Nothing else — two scopes in one realm emitting one
action each produce consecutive `__seq` values. The counter is per realm rather than per process: it
lives on `globalThis`, so worker threads sharing a process each get their own and their stamps can
collide with one another. An effect that closes over a module variable still shares that variable.
Eddy isolates state; it does not rewrite JavaScript.

## One dispatch

Every action uses the same queue. Pure actions make one pass. Commands make an invocation pass and,
if the handler finishes and the invocation was not cancelled first, one terminal `.done` or `.failed`
pass. An invocation cancelled before its handler settles makes no terminal pass at all, however that
handler goes on to settle. An invocation whose own terminal stage disposes the scope has already made
the pass; what it loses is the outcome, not the fold.

```mermaid
sequenceDiagram
  participant C as Caller
  participant Q as Scope queue
  participant O as onAction
  participant F as Transactional fold
  participant V as Views
  participant S as Subscribers
  participant W as Watchers
  participant E as Effects / scope.on
  participant H as Command handler
  C->>Q: emit cart.add(input)
  Q->>O: copied invocation action
  O-->>Q: observer cannot veto
  Q->>F: draft every affected domain
  F->>V: resolve views after each effective stage
  V-->>F: assembled domain state
  F->>F: validate root, then commit once
  F->>S: notify if any domain identity changed
  F->>W: run changed watchers
  Q->>E: run post-fold reactions
  Q->>H: start handler without awaiting it
  H-->>Q: enqueue cart.add.done or cart.add.failed
  Q->>O: copied terminal action
  Q->>F: repeat the same fold path
  Q->>E: run terminal reactions
  Q-->>C: settle the original promise
```

The order for one successful job is fixed:

1. `onAction` sees a shallow copy.
2. Every affected domain is drafted in host order.
3. Effective stages run in declaration order; views materialise between stages.
4. The new root is validated and all drafts commit together.
5. Scope subscribers run if at least one domain object changed.
6. Changed watchers run.
7. Domain effects and `scope.on` listeners run.
8. For an invocation job, the command handler starts.

A fold that changes nothing skips the commit, the `folded` diagnostic, subscribers and watchers.
Effects still run, because actions are facts rather than excuses to modify state.

The queue never awaits a handler. A handler may await `ctx.emit`; awaiting it inside the queue would
deadlock the queue it needs.

## The transaction boundary

Reducers and views work on drafts, assembled by `src/views.ts#resolveViews`. If a reducer, equality
check, view or root validation throws, nothing from that action is published and the next action
starts from the last committed state.

Where the error goes depends on the pass. On an invocation pass the promise from
`src/scope.ts#emit` rejects with it. On a terminal pass the handler has already settled, so it goes
to `onUnhandledError` and the promise keeps the handler's own outcome — unless the invocation was
cancelled, which outranks both.

The guarantee assumes immutable input. In production a reducer can mutate a nested object already
owned by live state before throwing; that mutation happened outside the transaction because it reused
the live reference. `src/internal/state-value.ts` freezes in development to catch it, and reaches
every value state may hold, since none of them has internal slots. The cure in production is
unchanged: do not mutate state.

## Nested dispatch and the cascade guard

An `emit` from a subscriber, watcher, effect, listener or `onAction` appends a job rather than
re-entering the fold, so a branching cascade is breadth-first:

```text
A emits B and C; B emits D  ->  A, B, C, D
```

State emitted by a nested call is not visible until that call's promise settles. Await it when the
next line depends on it.

One drain accepts at most 10,000 jobs. Crossing the limit clears the remaining queue, rejects its work
with a `CascadeAborted` naming the cause tail, and leaves the scope usable.

**What "usable" holds.** Nothing is torn: every fold that ran committed atomically, so a reducer
keeping two fields in a relationship has that relationship intact at the abort. What is arbitrary is
_where the sequence stopped_. There is no rollback, deliberately — subscribers were notified and
effects ran on the way through, up to ten thousand times, some of them reaching the network, and
restoring the pre-drain state would leave every observer contradicting the store while recalling none
of what the effects already did. The state is well-defined and is still not the state your application
designed. A trip is a bug to fix, not a condition to handle.

The bound is a **count, not a clock**: about 50 ms of blocked main thread on V8, more under a
development build, more again on Hermes. A millisecond budget would be cheaper on that axis and would
abort at a different point on every machine, making the same loop irreproducible. For a bug detector,
determinism is worth more than the milliseconds.

A genuine loop re-trips on **every** subsequent emit, burning that cost again each time, which is what
`inspect().cascades.count` climbing is telling you.

**The bound is per synchronous drain, and only that.** A completed command starts a new drain from its
microtask, so a chain of ten thousand awaited commands is ten thousand drains of one job and never
crosses the limit. This guards the synchronous queue — a reducer's own reaction re-entering the fold
forever — not asynchronous work, which is bounded by whatever bounds the awaits.

## Command lifecycle

```mermaid
stateDiagram-v2
  [*] --> Validate
  Validate --> Rejected: invalid address or disposed scope
  Validate --> Called: enqueue invocation
  Called --> Rejected: called fold fails
  Called --> Cancelled: superseded or disposed
  Called --> Running: fold and reactions succeed
  Running --> Cancelled: superseded or disposed
  Running --> Done: handler resolves
  Running --> Failed: handler rejects
  Done --> Fulfilled: done and finally fold
  Done --> Cancelled: a terminal stage disposes
  Failed --> Rejected: failed and finally fold
  Failed --> Cancelled: a terminal stage disposes
  Cancelled --> Rejected: caller receives cancellation
  Fulfilled --> [*]
  Rejected --> [*]
```

`latest: true` keeps one live invocation per command address, and per instance on an instanced domain.
A newer call rejects the older promise with `CommandAborted`, aborts its `ctx.signal`, and prevents its
terminal action. Any earlier `called` stage has already happened and is not rolled back; any external
side effect the old handler performed also remains in the universe. Pass the signal to cancellable
work — wishful thinking is not cancellation.

Disposal rejects a live command with `CommandAborted`, aborts the signal, and suppresses host-level
unhandled-rejection noise for that scope-initiated cancellation. The handler must still cooperate.
JavaScript has no safe `kill this function` button.

### Disposal is one boundary

It falls between `onAction` and the fold. Two things run before it — the `started` diagnostic and
`onAction` — and disposing from either stops the job: a pure reduce does not fold and its promise
rejects, a command is not started, and a terminal outcome already computed is not published. If that
handler later fails on its own account, the failure reaches `onUnhandledError` rather than
disappearing with the fold.

Every other hook runs from inside the fold onwards, where disposal cannot unmake what the fold already
did. A reducer is not "before the commit" in any useful sense: by the time it runs the transaction is
under way, and it will publish.

| `dispose()` called in | A pure action                                 | A command's invocation                                           |
| --------------------- | --------------------------------------------- | ---------------------------------------------------------------- |
| the `started` log     | `emit` rejects, nothing commits, no listeners | `emit` rejects, nothing commits, the handler never starts        |
| `onAction`            | `emit` rejects, nothing commits, no listeners | `emit` rejects, nothing commits, the handler never starts        |
| a reducer             | `emit` resolves, state commits, listeners run | `emit` rejects, `called` state commits, the handler never starts |
| an effect             | `emit` resolves, state commits, listeners run | `emit` rejects, `called` state commits, the handler never starts |
| a `scope.on` listener | `emit` resolves, state commits, listeners run | `emit` rejects, `called` state commits, the handler never starts |

The action kind separates the columns. A pure action's promise settles with its fold, so once the fold
publishes the promise resolves. A command's promise belongs to an invocation, and disposal cancels that
invocation whatever its `called` stage wrote — so a disposed command leaves committed state behind and
still rejects. Two different things settling, not a contradiction.

What disposal stops, from a reducer onwards, is everything enqueued next.

## Sequence stamps

Every queued action receives a realm-wide, 1-based `__seq` from
`src/internal/version.ts#nextVersion`. The counter lives behind
`Symbol.for('@askrubberduck/eddy/sequence-counter@1')`, so duplicate package instances share it.

A terminal action also carries `__originSeq`, the invocation's `__seq`:

```text
cart.add        __seq: 41
cart.add.done   __seq: 42  __originSeq: 41
```

`src/internal/version.ts#isStale` returns `true` only when both versions exist and differ. Absence is
not stale; hand-written `!==` checks commonly discard the first response and then congratulate
themselves for being defensive.

## Address enforcement

Compile time and runtime enforce different parts of one contract.

| Layer        | Source                                               | Enforces                                                                                               |
| ------------ | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Compile time | The augmented `Domains` registry                     | Domain names, action names, input/result types, command outcomes, declared neighbours                  |
| Runtime      | `src/internal/address.ts`, hosted definitions, state | Identifier syntax, hosted domains, declared actions, invocable versus terminal addresses, and disposal |

The parser accepts `domain.action`, `domain.action.done`, and `domain.action.failed`, with segments as
JavaScript-style identifiers. `emit` accepts only the first form.

**A registry belongs to a package identity, not to a specifier and not to a file.** Two aliases
pointing at one installed copy share one registry. So do two _separate installs of the same name and
version_, because TypeScript treats them as one package — the ordinary monorepo case, and the one
worth knowing. Only differing versions split the registry, and then an augmentation written against one
is invisible from the other. Renaming the specifier in a `paths` entry changes nothing either way.

The consequence reaches past packages. Any two things compiled as one program against one copy share
one set of domain names, so two applications in a workspace cannot both own a `session` domain with
different shapes:

```
error TS2717: Subsequent property declarations must have the same type. Property 'session'
must be of type 'DomainType<{ userId: string; }, {}, {}>', but here has type
'DomainType<{ token: number; }, {}, {}>'.
```

The remedy is renaming a domain, which reaches every address string that names it — worth knowing
before a workspace is laid out rather than after.

## Extension points

| Hook                    | Position                                       | Payload                  | Can mutate the action? |
| ----------------------- | ---------------------------------------------- | ------------------------ | ---------------------- |
| `ScopeOptions.onAction` | Before every fold                              | Shallow action copy      | No effect on dispatch  |
| `scope.subscribe`       | After a committed state change                 | None                     | No action supplied     |
| `watch`                 | After subscribers, when selected value changes | Next and previous values | No                     |
| Domain `effects`        | After watchers for one address                 | Typed action             | No                     |
| `scope.on`              | Same post-fold position as effects             | Typed action             | No                     |

`onAction` is fixed at construction, pre-fold, and cannot veto. It suits recording an action stream,
not reconstructing `{previousState, action, nextState}`. There is no public action injection API, so
terminal-action replay and transparent cross-tab replication require kernel work rather than a
sufficiently confident wrapper.

## Deliberate limits

- No batching primitive. Each state-changing action notifies once, so a command may notify for its
  invocation and again for its outcome.
- Async effects start in declaration order and are not awaited. Completion order is undefined.
- A subscriber receives no changed-domain list. Re-read the domain and compare the stable reference.
- `scope.name` is a diagnostic label, not an address and not unique.
- Diagnostics belong to a scope, not the process. The version counter is the one thing still shared
  across duplicate package instances.

## File map

| File                          | Responsibility                                          |
| ----------------------------- | ------------------------------------------------------- |
| `src/types.ts`                | Registry, addresses, public state and action types      |
| `src/domain.ts`               | Declaration wrappers and `src/domain.ts#defineDomain`   |
| `src/scope.ts`                | Hosting, queue, fold, reactions, commands, and disposal |
| `src/views.ts`                | View resolution, caching, and state assembly            |
| `src/config.ts`               | Logger and unhandled-error configuration                |
| `src/react.ts`                | React binding                                           |
| `src/testing.ts`              | Test scope and reset helpers                            |
| `src/internal/equal.ts`       | Deep equality and changed keys                          |
| `src/internal/state-value.ts` | Development validation, cloning, and freezing           |

The contracts live on the other pages. This one owns the path between them; repeating every option
here would only create a second version to become wrong.
