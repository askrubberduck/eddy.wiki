You want a cart. You write a module, give it some state, export a few functions — and now every test
in the suite shares that cart, and one of them is failing because another one bought a mug.

A domain is the other answer: a reusable blueprint that owns a contract and an implementation and no
state at all. The state belongs to whichever scope hosts it, so two scopes are two carts. Confusing
the blueprint with the store is how module singletons become accidental databases.

Blueprints are built by `src/domain.ts#defineDomain`.

## Declare the contract

```ts
import type { Cmd, DomainType, Reduce } from '@askrubberduck/eddy'

type CartState = {
  items: Item[]
  pending: boolean
  error: string | null
}

type CartViews = {
  subtotal: number
  total: number
}

type CartActions = {
  add: Cmd<{ sku: string; qty: number }, Item>
  clear: Reduce
}

declare module '@askrubberduck/eddy' {
  interface Domains {
    cart: DomainType<CartState, CartActions, CartViews, 'session'>
  }
}
```

`DomainType` has four slots:

| Slot       | Meaning                                 | Default  |
| ---------- | --------------------------------------- | -------- |
| `TState`   | Fields reducers may write               | required |
| `TActions` | `Cmd` and `Reduce` declarations         | required |
| `TViews`   | Fields view machinery produces          | `{}`     |
| `TUses`    | Neighbour domains this domain may reach | `never`  |

The `Domains` augmentation is the type registry. It drives addresses, inputs, results, readable
state, `ctx.read`, `ctx.emit`, `on`, and `effects`. No value import between domains is required.

Useful projections are exported when generic code needs them:

```ts
type Written = StateOf<'cart'>
type Derived = ViewsOf<'cart'>
type ReadByConsumers = Readable<'cart'>
type Actions = ActionsOf<'cart'>
type Neighbours = UsesOf<'cart'>
```

`Readable<'cart'>` is the flattened, shallow-readonly combination of written fields and views.
Readonly is not a force field around nested arrays. [[Equality-and-state-values]] owns the runtime state contract.

## Implement it

```ts
import { cmd, defineDomain, effect, reduce, view, watch } from '@askrubberduck/eddy'

export const cart = defineDomain('cart', ['session'], {
  state: () => ({ items: [], pending: false, error: null }),

  actions: {
    add: cmd(async (input, ctx) => api.add(input, ctx.signal), {
      called: { pending: true, error: null },
      done: (state, action) => ({ items: [...state.items, action.result] }),
      failed: (_state, action) => ({ error: String(action.error) }),
      finally: { pending: false },
    }),
    clear: reduce({ items: [] }),
  },

  views: {
    subtotal: view(
      state => state.items,
      items => items.reduce((sum, item) => sum + item.price * item.qty, 0),
    ),
    total: view(
      state => state.subtotal,
      subtotal => subtotal * 1.2,
    ),
  },

  watch: {
    empty: watch(
      state => state.items.length === 0,
      empty => empty && reportEmptyCart(),
    ),
  },

  on: {
    'session.signOut': reduce({ items: [], error: null }),
  },

  effects: {
    'session.signIn.done': effect(action => audit(action.result.id)),
  },
})
```

`defineDomain(name, uses, options)` takes no explicit type arguments. The literal name resolves the
registry entry; the registry entry checks the implementation.

## Options

| Option    | Required                  | Contract                                                            |
| --------- | ------------------------- | ------------------------------------------------------------------- |
| `state`   | yes                       | Written-state value or factory                                      |
| `actions` | yes                       | Every registered action, wrapped with `cmd` or `reduce` as declared |
| `views`   | when views are registered | Every registered view, wrapped with `view`                          |
| `watch`   | no                        | Named value watchers for this domain                                |
| `on`      | no                        | Reducers for reachable action addresses                             |
| `effects` | no                        | Side effects for reachable action addresses                         |

### `uses`

The second argument names every neighbour available to `ctx.read`, `ctx.emit`, `on`, and `effects`.
The domain itself is always reachable and is not listed. Use `[]` for a self-contained domain.

`createScope` refuses to host a domain without every declared neighbour. This is deliberately strict:
one declaration governs all possible commands and reactions in the domain, so the scope cannot prove
that today's particular code path will avoid the missing wire.

The fourth `DomainType` parameter and the `defineDomain` tuple must agree. TypeScript checks the
former wherever reachability is resolved from the registry and the latter at the implementation.

**It is a runtime contract as well, enforced quietly.** TypeScript is where a violation fails
loudly; off the typed path — a cast, a JavaScript caller, a definition built from data — the runtime
holds the line without throwing:

| Off the typed path                                          | What happens                                                           |
| ----------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ctx.emit` into a hosted domain the caller does not declare | Refused: the returned promise rejects, naming the missing `uses` entry |
| `ctx.read` of a hosted domain the caller does not declare   | **Answers**, and logs the violation                                    |
| An `on` or `effects` address this scope cannot resolve      | That wire is dropped at construction and logged; the scope builds      |
| A `preloadedState` key naming no hosted domain              | Ignored as before, and now logged                                      |

`read` is the exception on purpose. Its type says the state is there, so the only refusal available
is an `undefined` the signature denies — invisible to a TypeScript caller and a lie to a JavaScript
one. The read answers and the violation goes on the record instead.

None of this makes `uses` an authorization boundary. Same-realm code holding the scope reaches
everything it hosts; `uses` narrows types, states hosting prerequisites, and now leaves a trail.

### `state`

Both forms create isolated top-level state:

```ts
state: {
  items: []
}
state: () => ({ items: [] })
```

- Both seed forms are copied at the **top level only**, per scope. A value seed's nested values are
  shared between scopes exactly as a factory's are: writing `state: { items: [] }` gives every scope
  the same `items` array.
- A factory seed is called for every scope, then shallow-copied. Build nested values inside the
  factory. Returning `SHARED_ITEMS` still shares `SHARED_ITEMS`; the name was a warning.
- Seeds contain written fields only. A view key is rejected when the scope is created.

**Use a factory for non-trivial state.** That has always been the advice and it is now the rule: a
value seed carries no deeper isolation than a factory does. In a development build the fold freezes
what it commits, so a shared nested seed value is caught the first time something writes to it; a
production build neither copies nor freezes it.

### `watch`

A watcher selects one supported state value. Its initial value is captured when the scope is built.
The source runs again after a dispatch moves **this domain or any neighbour it declares in `uses`**;
the handler runs only when deep equality reports a change.

The source receives a reader for those neighbours as its second argument, so a watcher can select
across domains — including one that reads no field of its own:

```ts
watch: {
  restricted: watch(
    (_own, read) => read('session').userId !== null && read('profile').balance > 100,
    (restricted, _previous, ctx) => void ctx.emit('vault.setRestricted', restricted),
  ),
}
```

`uses` is the whole declaration; there is no separate dependency list to keep in step. This
over-triggers on purpose — any declared neighbour moving re-reads the source — and the equality
check is what decides whether the handler runs. A domain that declares many neighbours re-reads its
sources often; keep a source cheap, which it should be anyway.

```ts
watch: {
  polling: watch(
    state => state.accountId,
    accountId => {
      const timer = setInterval(() => refresh(accountId), 30_000)
      return () => clearInterval(timer)
    },
  ),
}
```

A synchronous teardown runs before the watcher's next handler and during scope disposal. A returned
promise is treated as async handler work, not as a teardown. Throws and rejected promises go to
the scope's `onUnhandledError`; they do not reject the action that already committed.

Watchers run after subscribers and before effects. An action emitted by a watcher is queued, so all
watchers in the current pass observe the same committed state.

The handler's third argument is the same `{ read, emit }` context an effect receives, under the same
`uses` rules:

```ts
watch: {
  restricted: watch(
    state => state.balance,
    (balance, _previous, ctx) => {
      if (balance < 0 && ctx.read('session').userId) {
        void ctx.emit('cart.clear')
      }
    },
  ),
}
```

**A declared neighbour moving re-runs the watcher.** The source is handed a reader, and a domain
named in `uses` changing recomputes the source the same way the watcher's own domain changing does —
without that, a source could read a neighbour and then never be re-read, which is most of the reason
to give it a reader at all.

The declaration is the bound: a domain you have not named in `uses` never triggers you, and the
source recomputing is not the handler running — dedup still decides that, so a neighbour moving in a
way that leaves your watched value equal costs one source read and nothing else.

**A watcher that emits can cascade, and equality is not always the bound.** The handler is skipped
when the watched value is unchanged, which stops the common loop. It does not stop a handler whose
emitted action moves the value it watches: that fires again on every fold, and the only thing that
ends it is the scope's cascade guard, which aborts the drain and reports a `CascadeAborted` whose
`causes` name the addresses in the loop. Emit the neighbour's action, or an action that does not move
your own source.

#### The instance contract

Three questions an instanced domain has to answer, because every one of them was found the hard way.

**An instance id is application data.** The React page invites a row key or a server-issued token, so
eddy treats an id as something it must never put anywhere a payload may not go: not in the failure
reporter, not in the diagnostic record's fields, not in the text of a dropped-fold report. Those
channels name the domain and the action; which instance it was is yours to find in your own logs. If
you would not log the id yourself, eddy will not do it for you.

**A read of an instanced domain answers with every instance, keyed by id.** `scope.read`,
`readServer`, `getWrittenState`, `preloadedState` and React's `useDomain` all speak that shape, and
the types say so — `ReadableOf` and `WrittenOf`. One instance is read through the handle that
`scope.instance` returns, or through `useDomainInstance`, or inside a command through `ctx.state`.
A preload is therefore instances keyed by id too: `{ draft: { 'row-1': { text: 'hi' } } }`, not
`{ draft: { text: 'hi' } }` — the second used to typecheck and quietly created an instance called
`text`.

**The last holder disposes.** Two components naming the same id share one instance deliberately, so
taking it counts a holder and disposing releases one; the state goes when the count reaches zero.
Disposing the same handle twice releases once. This is what lets a shared row survive one of its two
viewers unmounting — before it was counted, either unmount destroyed state the other was rendering.

Taking an instance makes it readable during render and announces it from the mount effect, so a
subscriber watching the whole domain learns of it without a component being updated mid-render —
React refuses that, and doing it during render is how the warning appeared. Disposal announces too:
that removes state a reader may be holding.

## `on` and `effects`

Both maps are keyed by reachable invocation or command-outcome addresses.

- Every declaration map is read by own enumerable string keys only. A symbol key, a non-enumerable
  property, or an entry inherited from a prototype is refused where it is written, because the
  runtime would store it and never reach it.
- `on` uses `reduce` and writes this domain's state. Its handler receives the action the address
  names, so a `.done` address carries `result` and a `.failed` address carries `error` — the same
  shape `effects` sees.
- `effects` uses `effect` and writes no state.
- The same address may appear in both.
- A domain may name its own address. Its declared action stage runs first, then its `on` reducer.

Effects receive the typed action **and a context** — `ctx.read` and `ctx.emit`, subject to the same
`uses` rules as everywhere else:

```ts
effects: {
  'session.signIn.done': effect(async (action, ctx) => {
    await ctx.emit('cart.load', { userId: action.result.id })
  }),
}
```

It is deliberately not the command context. An effect reacts to somebody else's action, so it has
no invocation of its own: no stages, no supersession, no `signal`, no `version`. Those belong to a
command, which is a thing you call; an effect is a thing that happens.

This is why closing over a scope reference is no longer the answer for a reaction that needs to
dispatch. Reach for the context; keep module-level scope references for adapters to external
services, where the lifetime is genuinely the module's.

## Validation

Validation is split because the definition site and the hosting site know different facts.

`defineDomain` rejects, among other malformed input:

- invalid domain or action identifiers;
- the special domain name `__proto__`;
- non-object action declarations;
- inherited enumerable declaration entries that runtime lookup would ignore;
- a key declared as both an action and a view;
- a non-plain-object seed;
- unsupported or clone-losing seed values in development.

`createScope` then normalises and copies every declaration. It rejects:

- duplicate hosted domain names;
- missing declared neighbours;
- malformed wrapper records, including forged or incomplete `$` tags;
- symbol-keyed or non-enumerable views;
- view keys present in seeds or preloaded state;
- unsupported initial view values and inputs in development.

Runtime validation exists because JavaScript callers, casts, mutated definitions, proxies, and excess
properties all survive compile time. The compiler is useful. It is not armed.

## Definition lifetime

A scope reads and copies declaration maps during construction. Later mutation of the `DomainDef`
does not change an existing scope. A later scope sees the later definition.

Treat definitions as constants anyway. Depending on construction time to select an implementation is
a factory wearing a fake moustache.

## Registry limits

The registry is program-wide:

- a domain name must be unique across all augmentations;
- augmentation must target the exact module specifier the consumer imports;
- two separately installed libraries declaring the same name cause a TypeScript declaration conflict;
- runtime JavaScript receives no input validation from the registry.

These are architectural limits, not missing convenience helpers. Namespace domain names when a
shared program may contain third-party definitions.

See [[Actions-and-commands]] for action semantics, [[Views]] for derivation, and
[[Scopes]] for instantiation.
