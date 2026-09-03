# Domains

A domain is a blueprint. It declares what one slice of state looks like, which actions fold into it,
which values derive from it, what it watches, and which neighbours it may reach. It owns no live
state: a [[scope|Scopes]] hosts it, and the same blueprint can be hosted by many scopes at once.

Tell the duck the whole shape first; the rest of the page takes it apart.

```ts
import { cmd, defineDomain, effect, reduce, view, watch } from '@askrubberduck/eddy'
import type { Cmd, DomainType, Reduce } from '@askrubberduck/eddy'

type CartState = { items: Item[]; pending: boolean; error: string | null }
type CartViews = { subtotal: number }
type CartActions = {
  add: Cmd<{ sku: string; qty: number }, Item>
  remove: Reduce<{ sku: string }>
  clear: Reduce
}

declare module '@askrubberduck/eddy' {
  interface Domains {
    cart: DomainType<CartState, CartActions, CartViews, 'session' | 'catalog'>
  }
}

export const cart = defineDomain('cart', ['session', 'catalog'], {
  state: () => ({ items: [], pending: false, error: null }),

  actions: {
    add: cmd(
      async (input, ctx) => {
        const product = ctx.read('catalog').products.find(p => p.sku === input.sku)
        if (!product) throw new Error(`no such product: ${input.sku}`)
        return api.reserve(product, input.qty, ctx.signal)
      },
      {
        called: { pending: true, error: null },
        done: (state, action) => ({ items: [...state.items, action.result] }),
        failed: (_state, action) => ({ error: String(action.error) }),
        finally: { pending: false },
      },
    ),
    remove: reduce((state, action) => ({ items: state.items.filter(i => i.sku !== action.input.sku) })),
    clear: reduce({ items: [] }),
  },

  views: {
    subtotal: view(
      state => state.items,
      items => items.reduce((sum, i) => sum + i.price * i.qty, 0),
    ),
  },

  watch: {
    empty: watch(
      state => state.items.length === 0,
      (empty, _was, ctx) => {
        if (empty) void ctx.emit('session.note', { text: 'cart emptied' })
      },
    ),
  },

  on: { 'session.signOut': reduce({ items: [], error: null }) },
  effects: { 'session.signIn.done': effect((action, ctx) => audit(action.result.id, ctx.read('cart'))) },
})
```

## The registry

`declare module '@askrubberduck/eddy' { interface Domains { … } }` is the one thing eddy asks you
to write that is not a value. It registers a name with a shape, and after that every address the
name can form is typed: `'cart.add'` knows its input and its result, `'cart.add.done'` knows it
carries a result, `'cart.clear.done'` does not exist because `clear` is not a command.

```ts
type DomainType<TState, TActions, TViews = {}, TUses extends DomainName = never, TInstanced extends boolean = false>
```

- `TState` — the written fields. Primitives, plain objects, arrays, Dates; see [[State]].
- `TActions` — a record of `Reduce<Input>` and `Cmd<Input, Result>`. Both default `Input` to
  `void`, which makes `emit('cart.clear')` take no second argument.
- `TViews` — the derived fields, keyed by view name. Absent by default.
- `TUses` — the union of neighbour names this domain may reach. Absent by default.
- `TInstanced` — `true` for a domain held per instance. See [[Domains#instanced-domains]].

`defineDomain(name, uses, options)` takes no type arguments. The literal name looks the shape up,
the `uses` array must agree with `TUses`, and the compiler holds every declaration in `options` to
the registered contract: an action declared in `TActions` and missing from `actions` is an error, and
so is one present that was never declared.

The registry is one global namespace per TypeScript program. Two packages compiled together cannot
both own a domain called `cart`. Name domains for what they are, not for what the file is called.

## `state`

A value, copied at the top level for every scope that hosts the domain, or a factory, called once
per scope. The factory has to build a fresh object each time: a development build refuses a factory
that returns the same root twice, because every scope would then share one state graph, and the
first symptom of that is a test that passes alone and fails in a suite.

The seed is validated like any other state on the way in. A seed holding a `Map` is refused at
construction, not at the first fold that happens to touch it.

## `actions`

Every key is an address segment: `[A-Za-z_$][A-Za-z0-9_$]*`, and never `__proto__`. The full
address is `domain.action`.

### `reduce`

```ts
remove: reduce((state, action) => ({ items: state.items.filter(i => i.sku !== action.input.sku) })),
clear: reduce({ items: [] }),
registered: reduce({}),
```

A reducer returns a partial of the written fields, or nothing. `undefined`, `null` and `{}` all
mean "nothing moved". A constant partial works where the fold does not depend on the state. The
handler receives the readable state — written fields and views — and the action, whose payload is
`action.input`.

A reducer that folds nothing declares an action that exists to be observed. `registered: reduce({})`
notifies nobody, commits nothing, and still reaches every `on`, `effects` and `scope.on` listener.

A reducer must not mutate what it is handed. A development build has frozen it and the assignment
throws; a production build has not, and the mutation lands in state the previous render still
holds. Return new objects. The duck has watched this bug ship in three frameworks.

### `cmd`

```ts
add: cmd(handler, { called, done, failed, finally, latest, join }),
```

The handler is `(input, ctx) => Result | Promise<Result>`. What it returns is what the caller's
`await scope.emit('cart.add', …)` resolves with; what it throws is what the promise rejects with.

The stages are folds keyed to the moments of the call:

| Stage     | Folds when                       | `action` carries  |
| --------- | -------------------------------- | ----------------- |
| `called`  | Before the handler starts        | `input`           |
| `done`    | The handler resolved             | `input`, `result` |
| `failed`  | The handler rejected or threw    | `input`, `error`  |
| `finally` | After `done` or `failed`, always | `input`           |

Each is a partial or a `(state, action) => partial | void` function, exactly like `reduce`. A stage
that is absent is a stage that folds nothing. Every stage is optional; a command with no stages is
a typed async function with a promise and an action stream.

`latest: true` makes a second call supersede the first: the earlier handler's signal aborts, its
promise rejects with `CommandAborted`, and its outcome never folds. `join: true` does the opposite:
a second caller while the first is in flight receives the first promise, and no second handler
runs. They are opposite answers to one question and a command may declare only one. `latest` beside
a `finally` stage is refused too, because a superseded call never reaches its terminal stages and a
`finally` written for cleanup would strand. [[Dispatch]] has the timing.

### `Ctx`

The handler's second argument.

| Field     | What it is                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------- |
| `state`   | This domain's readable state, live: after an `await` it reads what has committed since.        |
| `read(d)` | A neighbour's readable state. `d` is this domain or one named in `uses`.                       |
| `emit`    | Dispatch into this domain or a declared neighbour. Returns the same promise `scope.emit` does. |
| `signal`  | An `AbortSignal`. Aborted when `latest` supersedes this call or the scope is disposed.         |
| `version` | The dispatch sequence number of this call. The terminal action carries it as `__originSeq`.    |

Pass `ctx.signal` to anything that can be cancelled. `latest` aborts the signal; it cannot reach
into a `fetch` you started without one.

## `views`

```ts
subtotal: view(
  state => state.items,
  items => items.reduce((sum, i) => sum + i.price * i.qty, 0),
),
```

A view is a derived field. `input` selects from the readable state — written fields and every
sibling view, which resolves on demand — and `transform` runs only when the selected input has
moved by structural equality. When the transform returns a value equal to the previous one, the
previous reference is kept, so a consumer comparing by identity sees no change.

Views live in the readable state: `scope.read('cart').subtotal` is a field like any other, and a
reducer receives it too. Views are not written state: a fold that returns a view key is refused, a
preload that carries one is refused, and `getWrittenState()` omits them.

A selector that returns the whole state keeps every sibling view in its input, minus itself. A
selector that returns a container holding the state object is refused, because the lens it was
handed resolves views through accessors and accessors are not state — copy what you need. A view
that depends on itself, directly or through a sibling, is refused as a cycle. A selector that
writes through the lens is refused in development.

An instanced domain declares no views: there is no single state to derive from.

## `watch`

```ts
empty: watch(
  (state, read) => state.items.length === 0 && read('session').userId !== null,
  (next, previous, ctx) => { … },
),
```

A watcher reacts to state rather than to an action. `source` runs after every commit that moved
this domain or one of its declared neighbours — `read` inside it reaches exactly the domains in
`uses` — and the handler fires when the result differs from last time by structural equality. The
handler receives the new value, the previous one, and the same context an effect gets. It may return
a teardown, which runs before the next fire and when the scope is disposed.

The source is evaluated once at construction to seed "last time"; the handler does not fire for the
seed. A source that throws is reported through `onUnhandledError` and the watcher skips that commit.

A watcher that emits an action which moves its own watched value fires again on the next commit,
and again. The only bound is the cascade guard ([[Dispatch#the-cascade-guard]]). Watch a value,
not the thing you are about to change.

An instanced domain declares no watchers: a source has no instance to be about.

## `on`

```ts
on: {
  'session.signOut': reduce({ items: [], error: null }),
  'catalog.reprice': reduce((state, action) => ({ items: reprice(state.items, action.input) })),
  'session.signIn.done': reduce((_state, action) => ({ owner: action.result.id })),
},
```

`on` folds someone else's action into this domain, in the same transaction as the owner's own fold.
The key is any address of a domain in `uses` — or of this domain — including the `.done` and
`.failed` outcomes of its commands, whose actions carry `result` and `error` respectively. The
reducer is an ordinary `reduce`.

Wiring is checked when the scope is built. A key naming a domain in `uses` that has no such action
is a typo and construction throws. A key naming a domain the scope does not host at all is dropped
and logged on the `error` channel: a blueprint may legitimately carry wires a smaller scope cannot
resolve.

## `effects`

```ts
effects: {
  'session.signIn.done': effect(async (action, ctx) => {
    await ctx.emit('cart.load', { owner: action.result.id })
  }),
},
```

An effect reacts after the fold has committed, without folding. It receives the action and a
context of `read` and `emit` over this domain and its `uses` — deliberately not the command `Ctx`:
an effect reacts to somebody else's action, so it has no invocation, no stages, no supersession, no
signal. It may be async; nothing awaits it. A throw or a rejection reaches `onUnhandledError`.

`on` and `effects` may both name the same address. The fold runs first.

## `uses`

The second argument to `defineDomain` is the contract of reach: the domains this one may `read`,
`emit` into, fold with `on`, react to with `effects`, and watch through a source's `read`. It is
checked twice. The compiler refuses an address outside it at the keystroke. The runtime, met off the
typed path, refuses an undeclared `emit` with a rejected promise, answers an undeclared `read` and
reports it once per neighbour on the `error` channel, and requires every neighbour named to be
hosted by the scope, or construction throws.

`uses` is a contract, not authorization. Application code holding the scope reaches every domain
it hosts; `uses` is what a domain promises about itself, so that a reader of one file knows what
the rest of the graph looks like from there.

## Instanced domains

```ts
declare module '@askrubberduck/eddy' {
  interface Domains {
    draft: DomainType<DraftState, DraftActions, {}, 'session', true>
  }
}

export const draft = defineDomain('draft', ['session'], {
  instanced: true,
  state: () => ({ text: '', saved: false }),
  actions: { type: reduce((_s, a) => ({ text: a.input })), save: cmd(…) },
})
```

An instanced domain is held once per instance rather than once per scope. `state` is the seed for
one instance; the declaration is otherwise the same. Instances live in the scope, beside every other
domain, so they read neighbours and fold in the same transaction as everything else — an editor
panel, a row in a list, a wizard step, each with state of its own and none of them a separate store.

One instance is reached through a handle: `scope.instance('draft', id)` outside React,
`useDomainInstance('draft', id)` inside it. The handle's `emit` carries the identity, so the
command's terminal fold lands in the instance it came from even if the id was released and retaken
meanwhile. The aggregate — every live instance keyed by id — is `scope.instances('draft')`, and
nowhere else: `scope.read`, `useDomain`, `useDomainValue` and `ctx.read` refuse an instanced domain
at the argument, because there is no single state for them to answer with.

Handles are leases. The first handle for an id seeds the instance; the last one released removes it.
A command in flight when its instance goes still settles its caller's promise with the handler's
outcome; only the fold is dropped, and that is reported once.

What an instanced domain cannot declare: `views` and `watch`, above. What it folds through `on`:
only an action that names an instance. A neighbour's plain action names none, and a fold that
cannot say which instance it is for is refused — the neighbour's own `emit` rejects — so wire
reactions to neighbours through `effects`, which run as usual.

Persistence speaks the aggregate: `getWrittenState().draft` is `{ [id]: written }`, and
`preloadedState: { draft: { 'row-1': { text: 'hi' } } }` seeds an instance called `row-1`. A preload
of `{ draft: { text: 'hi' } }` seeds an instance called `text`, which is not what you meant, and the
type says so.

## Refusals at authoring

`defineDomain` throws — it is the one place in eddy that throws rather than rejecting, because no
promise exists yet — for a name or an action that is not an identifier or is `__proto__`; a
declaration map carrying a symbol key, a non-enumerable property, or an inherited entry, none of
which the runtime could ever reach; a view named `__proto__` or sharing a name with an action;
`latest` beside `join`; and `latest` beside `finally`. A scope re-checks all of it at construction,
because a definition may arrive by cast or by hand, and adds what only a seed can show: a factory
that returns the same root twice, and a seed holding a value the [[State]] contract refuses.
