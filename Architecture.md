# Architecture

The machine under the contracts. Nothing here is needed to use eddy; all of it is needed to change
it, and the duck would rather you read it than reconstruct it from a stack trace.

## The modules

| Module                    | Owns                                                                                            | May not                                                       |
| ------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `internal/state-value.ts` | What a value may be, the development walk and freeze, the structural clone                      | Know about scopes, actions or views                           |
| `internal/equal.ts`       | Whether two supported values differ                                                             | Validate; the walk never runs inside equality                 |
| `internal/address.ts`     | The address grammar                                                                             | Anything else                                                 |
| `internal/version.ts`     | The process-wide sequence counter and `isStale`                                                 | Reset outside development                                     |
| `types.ts`                | The registry and every type a consumer meets                                                    | Run                                                           |
| `domain.ts`               | The declaration shape and its refusals, at authoring time                                       | Run anything                                                  |
| `views.ts`                | Deriving values from one domain's written state                                                 | Reach the registry, emit, or outlive a resolution             |
| `hosting.ts`              | Reading definitions into a scope's records once: seeds, preload, neighbours, wires, first state | Run anything after construction                               |
| `scope.ts`                | The queue, the transaction, dispatch, observation, instances, disposal                          | Validate a value, resolve a view, or read a definition itself |
| `config.ts`               | One validated settings record, one contained call                                               | Hold per-scope state                                          |
| `react.ts`                | Binding a scope to React's render lifecycle                                                     | Contain domain logic                                          |
| `testing.ts`              | Recording and waiting                                                                           | Reach anything a consumer cannot                              |

`index.ts` exports the surface and nothing else. `hosting.ts#hostDomains` is the whole of
construction; `scope.ts#createScope` calls it once and runs what it returns.

## Hosting

`createScope` validates settings, then `hostDomains` builds one record per domain: the
declarations copied into private maps (so a definition mutated later cannot enter a live
dispatch), the seed produced and checked, the preload merged over it, `uses` copied, and an empty
view cache. Then it resolves the graph — every neighbour hosted, every `on` and `effects` key
answerable — and assembles the first state of every domain by resolving its views once. Only then
does the scope exist. Watchers are seeded last, by running each source once against that first
state, so "last time" has a value before anything can move.

Everything after that is mutation of three slots per domain — the written fields, the view cache,
the assembled state — and of the scope's own bookkeeping. The records themselves never change.

## One dispatch

```mermaid
flowchart TD
  E["emit(address, input)"] --> V{address valid,<br/>scope live?}
  V -- no --> R1["reject"]
  V -- yes --> Q["enqueue: stamp __seq, freeze"]
  Q --> D{draining?}
  D -- yes --> W["wait in queue"]
  D -- no --> J["run job"]
  J --> OA["onAction(copy)"]
  OA --> F["fold: draft every<br/>participating domain"]
  F -- a stage threw --> RB["roll back; reject"]
  F -- nothing moved --> RX["react"]
  F -- moved --> C["commit: validate, freeze,<br/>publish, notify, watchers"]
  C --> RX
  RX --> S["settle promise"]
  S --> N{queue empty?}
  N -- no --> J
  N -- yes --> X["drain returns"]
```

**The queue is synchronous.** `enqueue` starts a drain unless one is running; a nested `emit` —
from a watcher, an effect, an `on` fold's neighbour — appends and returns, and the running drain
picks it up. A top-level `emit` of a `reduce` therefore returns after the whole cascade it caused
has run. The promise for each job settles inside the drain, at step 6, which is why nothing in a
reaction can be awaited by the dispatch that started it without deadlocking the pump: the pump
never awaits.

**A job is one of three kinds.** A `reduce` job folds and settles. A `called` job folds the
`called` stage, then starts the handler. A `terminal` job folds `done` or `failed` and `finally`,
then settles the invocation the handler belongs to. All three pass the same gate first: after
disposal nothing folds, resolves or publishes.

**The cascade guard** counts jobs per drain and keeps the last ten causes — the address that
emitted each job, or `emit` when it came from outside. Past ten thousand, the queue is dropped,
every dropped promise rejects with one `CascadeAborted`, and the same error is reported. The
counter and the last cause survive in `inspect()`.

## The fold, and the transaction

For one action, every domain that owns the address or wires it with `on` gets a draft: a copy of
its written fields (by reference — nothing is cloned until a stage replaces something), a copy of
its view cache, and its current assembled state. The stages that apply run in order, each one
against the draft the previous one left. After each stage that moved something, the draft's views
are re-resolved, so the next stage — and a `finally` reading `state.subtotal` — sees derived state
that agrees with the written state it is about to read.

A stage's return is checked before it is merged: a plain object of fields or nothing; no view key;
no `__proto__`; and in development, no value the [[State]] contract refuses. Then the keys it
named are compared structurally against the committed state. Only a key that actually differs is a
candidate.

When every draft is done, the candidates are compared once more against what is committed — net
movement, not per-stage movement, so a field moved and put back does not commit — and if any
domain moved, the commit runs: a new root is built from the candidates, validated and frozen in
development, and only then assigned. Assignment is the one place state becomes readable. A throw
anywhere before it — a stage, a view, the freeze itself — leaves every domain as it was, and the
job's promise rejects. That is invariant 1: a dispatch publishes all of its drafts or none, within
one scope. A fold that emits into a _second_ scope and then throws leaves the second scope's
commit standing; no store makes a cross-store commit atomic, and neither does this one.

After assignment: subscribers are notified, then watchers run. A watcher runs when its own domain
moved or one of its `uses` neighbours did; its source is recomputed against the new state, compared
with last time, and its handler fires on a difference, after the previous fire's teardown.

Then the reactions — `effects`, exact `on` listeners, `'*'` listeners — and then the promise
settles. A reaction sees the committed state and may emit; what it emits joins the queue behind
whatever is already there.

## Commands

```mermaid
sequenceDiagram
  participant C as caller
  participant S as scope
  participant H as handler
  C->>S: emit('cart.add', input)
  S->>S: job: fold `called`, react
  S->>H: handler(input, ctx)
  Note over H: ctx.state reads live<br/>ctx.signal may abort
  H-->>S: result | throw
  S->>S: job: fold `done` | `failed`, then `finally`, react
  S-->>C: resolve(result) | reject(error)
```

A command is an invocation: the input, an `AbortController`, the promise the caller holds, the
`__seq` of its `called` action (its `version`), and the concurrency slot it occupies. The handler
starts after the `called` fold has committed, with a context whose `state` getter reads the domain's
current assembled state on every access. When the handler settles, the invocation either enqueues
its terminal job or is dropped:

- **superseded** — a newer `latest` call owns the slot: the outcome is dropped, and a rejection
  that is not the installed abort reason is reported;
- **cancelled** — disposal, or a `latest` sibling, already settled the promise: same;
- **otherwise** — a terminal job carrying `__originSeq: version` is enqueued.

The terminal job folds the outcome stages and then settles the invocation with the handler's
outcome — the handler's, even if a stage threw; that throw is reported as a second failure. The
invocation is decided before publication and released after, so disposal between the two still
resolves the caller.

**Slots.** `latest` and `join` ask the same question — is another call to this address running? —
and keep the answer in one map from slot to invocation. `latest` replaces the occupant and cancels
it; `join` returns the occupant's promise. A plain command occupies no slot. On an instanced domain
the slot key includes the instance's id and generation, so two instances never answer for each
other and a call that belongs to a replaced instance is not joined by its successor.

## Instances

An instanced domain's written state is a map from id to instance; the assembled state is the
same map, because an instanced domain has no views. A fold into it must name an instance —
`__instance` on the action, or the fold is refused — and finds it in the map, or the fold is
dropped and reported once per instance: gone, or replaced.

Replacement is what the generation is for. Each seeding of an id increments a per-domain counter,
and a handle carries the generation it acquired; an action emitted through the handle carries both.
When the fold runs, the id may name a later instance wearing the same string, and the generation
says so. Liveness is not identity.

Leases are counted per id. `instance()` claims an owner when the arrival commits, so an arrival
that never publishes claims nothing; `dispose()` on the last owner removes the instance from the
map in a commit of its own, and keeps the generation so a stale handle cannot match a successor.
The React binding prepares an instance's first-render state without publishing, and takes the
lease in the mount effect; that object is private to the binding, and the reason is on the seam.

## Views

A domain's views are resolved from its written fields through a lens: an ordinary object holding
the written fields plus one accessor per view, each accessor resolving its view on demand and
memoising for the pass. A selector receives the lens; what it returns is the view's input. The
input is compared with the input cached from last time, and the transform runs only on a
difference; its output is compared with the cached value, and the previous reference is kept on
equality. The cache lives on the draft during a fold and is committed with it, so a resolution that
throws is rolled back with everything else.

The lens is shared by every selector in one pass, so in development its shape is compared after
each selector runs, and any escape — a redefined key, a swapped prototype, a symbol — is refused
by name. A selector that returns the lens itself gets, as its input, the written fields plus every
sibling view except itself; a selector that hides the lens inside a container is refused, because
an accessor is not state. A view that reaches itself through a sibling is a cycle and is reported
in either declaration order.

## What is deliberately absent

Middleware, a scope registry, runtime domain registration, a post-commit observation seam beyond
`subscribe` and `on`, per-domain error handlers, batching, keyed supersession, a cascade budget
that survives an `await`, a settle marker that makes `emit` wait for reactions, and an adapter for
external streams. Each was weighed against the two applications this was built for and left out.
The duck has watched every one of them become the thing a state manager is remembered for. A scope
is an object the application holds; `socket.on(msg => void scope.emit(…).catch(report))` is the
whole adapter.
