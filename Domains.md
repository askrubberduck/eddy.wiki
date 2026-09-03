A domain is a blueprint: a contract, an implementation, and no state at all. The state belongs to
whichever scope hosts it, so two scopes are two carts. Confusing the blueprint with the store is how
module singletons become accidental databases.

## Declare the contract

```ts
import type { Cmd, DomainType, Reduce } from '@askrubberduck/eddy'

type CartState = { items: Item[]; pending: boolean; error: string | null }
type CartViews = { subtotal: number; total: number }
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

`DomainType` has five slots:

| Slot         | Meaning                                 | Default  |
| ------------ | --------------------------------------- | -------- |
| `TState`     | Fields reducers may write               | required |
| `TActions`   | `Cmd` and `Reduce` declarations         | required |
| `TViews`     | Fields view machinery produces          | `{}`     |
| `TUses`      | Neighbour domains this domain may reach | `never`  |
| `TInstanced` | Whether the domain is held per instance | `false`  |

**`TInstanced` is what the instanced surfaces read**, so a domain declared `instanced: true` at
runtime must say so in the registry too — `DomainType<DraftState, DraftActions, {}, never, true>`.
Setting only the runtime flag leaves the registry saying `false`, and `scope.instance`,
`scope.instances` and `useDomainInstance` then refuse the domain at the type while the runtime
accepts it.

The `Domains` augmentation is the type registry. It drives addresses, inputs, results, readable
state, `ctx.read`, `ctx.emit`, `on`, and `effects`. No value import between domains is required.

Three projections are exported for generic code: `StateOf<'cart'>`, `ViewsOf<'cart'>`, and
`Readable<'cart'>` — the flattened, shallow-readonly combination of the first two. Readonly is not a
force field around nested arrays; [[State]] owns the runtime contract.

The registry is program-wide. A domain name must be unique across every augmentation compiled
together, so two applications in one workspace cannot both own a `session` domain with different
shapes. Namespace the names when a shared program may contain third-party definitions.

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
  },

  watch: {
    empty: watch(
      state => state.items.length === 0,
      empty => empty && reportEmptyCart(),
    ),
  },

  on: { 'session.signOut': reduce({ items: [], error: null }) },
  effects: { 'session.signIn.done': effect(action => audit(action.result.id)) },
})
```

`defineDomain(name, uses, options)` takes no explicit type arguments. The literal name resolves the
registry entry; the registry entry checks the implementation.

| Option    | Required                  | Contract                                     |
| --------- | ------------------------- | -------------------------------------------- |
| `state`   | yes                       | Written-state value or factory               |
| `actions` | yes                       | Every registered action, wrapped as declared |
| `views`   | when views are registered | Every registered view, wrapped with `view`   |
| `watch`   | no                        | Named value watchers                         |
| `on`      | no                        | Reducers for reachable addresses             |
| `effects` | no                        | Side effects for reachable addresses         |

## `state`

**Use a factory.** Both forms are copied at the top level only, so `state: { items: [] }` hands every
scope the same `items` array. A factory runs per scope; build nested values inside it. Returning a
module constant still shares that constant — the name was a warning.

Seeds hold written fields only. A view key is rejected when the scope is created.

## `uses`

The second argument names every neighbour reachable through `ctx.read`, `ctx.emit`, `on`, and
`effects`. The domain itself is always reachable. Use `[]` for a self-contained domain.

`createScope` refuses to host a domain whose declared neighbours are not also hosted. One declaration
governs every code path in the domain, so the scope cannot prove today's path avoids the missing wire.

TypeScript is where a violation fails loudly. Off the typed path — a cast, a JavaScript caller, a
definition built from data — the runtime holds the line without throwing:

| Off the typed path                                 | What happens                              |
| -------------------------------------------------- | ----------------------------------------- |
| `ctx.emit` into an undeclared hosted domain        | Promise rejects, naming the missing entry |
| `ctx.read` of an undeclared hosted domain          | **Answers**, and logs the violation       |
| An `on`/`effects` address the scope cannot resolve | Wire dropped at construction and logged   |
| A `preloadedState` key naming no hosted domain     | Ignored, and logged                       |

`read` is the exception on purpose: its type says the state is there, so the only refusal available
is an `undefined` the signature denies. It answers, and the violation goes on the record instead.

`uses` is not an authorization boundary. Same-realm code holding the scope reaches everything it
hosts; `uses` narrows types, states hosting prerequisites, and leaves a trail.

## Views

A view is derived state with an explicit input: name what it reads, and it recomputes only when that
input changes, keeping its previous reference when it does not.

```ts
views: {
  subtotal: view(
    state => state.items,
    items => items.reduce((sum, item) => sum + item.price * item.qty, 0),
  ),
  tax: view(
    state => ({ subtotal: state.subtotal, rate: state.taxRate }),
    ({ subtotal, rate }) => subtotal * rate,
  ),
}
```

Readers get one object. `scope.read('cart').items` is written, `.subtotal` is derived, and a reader
should not need a family history before using a number.

Views resolve through a lens over written state and other views, so reading another view
resolves it recursively — dependencies are lazy and branch-sensitive with no second graph to
maintain. For each view, per pass: run the selector, compare its result with the cached input, return
the cached value if equal, otherwise run the transform and keep the old reference if the new result
is deeply equal.

**The lens is read-only in a development build, and a write to it is dropped in production.** A view
input selector reads state; writing to the lens throws where development can say so, and in
production the assignment silently does nothing — the lens is built per pass and discarded, so
nothing is corrupted either way, but only one of the two builds tells you.

**Select the smallest honest input.** Selecting the whole state makes every unrelated change eligible
to recompute. Memoisation cannot rescue an input contract that declares everything relevant.

**Do not spread the lens.** Lens enumeration includes view keys, including the one being resolved, so
`{ ...state }` can create a self-dependency and correctly fail as a cycle. Name the fields. Brevity
is not improved by making the dependency graph implicit and explosive.

A cycle fails at scope creation, or at the fold that first exposes a conditional one:

```text
Unable to resolve view 'cart.a': it depends on itself, through [a -> b]
```

There is no cycle-breaking priority. A derivation that depends on itself is not waiting for a better
algorithm.

### Reference stability

> `scope.read(domain)` keeps the same object reference until that domain changes, and a view keeps
> its previous value reference while its input or computed value remains equal.

That single contract buys: no-op folds notify nobody, skipped views do not run transforms, a fresh
but equal result does not churn consumers, and React can hand `scope.read(domain)` straight to
`useSyncExternalStore`.

Deep equality costs what the selected structure costs. A view over fifty thousand rows asks eddy to
compare fifty thousand rows. The computer will comply without admiring the architecture.

### Lens rules

The lens is an ordinary object with one accessor per view key — not a proxy — so `in`, `Object.keys`,
descriptors and spread all answer from the language and agree with each other. `Object.keys` names
keys without resolving them; `Object.entries`, spread and `JSON.stringify` read each value and may
resolve views or discover a cycle.

Development refuses writes to it, including `delete`, redefinition and a prototype swap. Production
runs none of that, and a write lands on a copy shared with later selectors in the same pass.
**Selector purity is a contract, not a boundary.** The freeze catches nested writes on every fold
after the first; the first resolution happens before it.

A selector may return the lens whole — `view(state => state, …)` — and receives written state plus
every sibling view that is not itself a whole-state selector. Returning it _inside_ a container is
refused, in development only, and the refusal names the path.

### View keys belong to views

Seeds, preloaded state, and stage output may not write a view key. All three refusals run in every
build. The readable object is assembled as `{ ...written, ...viewValues }`, so derived values win the
final collision — defence, not permission to smuggle a second value under one name.

A view runs inside the fold transaction. If it throws, that action publishes nothing; see
[[Dispatch]] for where the error surfaces.

## `watch`

A watcher selects one supported state value. The source re-runs after a dispatch moves **this domain
or any neighbour declared in `uses`**; the handler runs only when deep equality reports a change.

The source receives a reader for those neighbours, so a watcher can select across domains:

```ts
watch: {
  restricted: watch(
    (_own, read) => read('session').userId !== null && read('profile').balance > 100,
    (restricted, _previous, ctx) => void ctx.emit('vault.setRestricted', restricted),
  ),
}
```

`uses` is the whole trigger set — there is no second dependency list to keep in step. It over-triggers
by design; the equality check decides whether the handler runs. Keep sources cheap.

A handler may return a teardown:

```ts
polling: watch(
  state => state.accountId,
  accountId => {
    const timer = setInterval(() => refresh(accountId), 30_000)
    return () => clearInterval(timer)
  },
)
```

A synchronous teardown runs before the next handler and during disposal. A returned promise is async
handler work, not a teardown. Throws and rejections reach `onUnhandledError`; they do not reject the
action that already committed.

Watchers run after subscribers and before effects. An action a watcher emits is queued, so every
watcher in the pass observes the same committed state.

**A watcher that emits can cascade, and equality is not always the bound.** Skipping the handler on an
unchanged value stops the common loop. It does not stop a handler whose emitted action moves the value
it watches: that fires on every fold until the cascade guard aborts the drain. Emit the neighbour's
action, or one that does not move your own source.

## `on` and `effects`

Both maps are keyed by reachable invocation or command-outcome addresses.

- `on` uses `reduce` and writes this domain's state. Its handler receives the action the address
  names, so a `.done` address carries `result` and a `.failed` address carries `error`.
- `effects` uses `effect` and writes nothing.
- The same address may appear in both. A domain may name its own address: its action stage runs
  first, then its `on` reducer.

Effects receive the typed action and a context — `ctx.read` and `ctx.emit`, under the same `uses`
rules:

```ts
effects: {
  'session.signIn.done': effect(async (action, ctx) => {
    await ctx.emit('cart.load', { userId: action.result.id })
  }),
}
```

Not the command context. An effect reacts to somebody else's action, so it has no invocation of its
own: no stages, no supersession, no `signal`, no `version`. Those belong to a command, which is a
thing you call; an effect is a thing that happens.

Reach for the context rather than closing over a scope reference. Keep module-level scope references
for adapters to external services, where the lifetime is genuinely the module's.

## Instanced domains

`instanced: true` holds the domain once per instance rather than once per scope. `state` is what one
instance holds; the scope keeps as many as are live. Everything else is declared exactly as usual and
folds against one instance's state. Shared state is a separate domain — the unit this library already
has for it — so nothing here needs a second seed or a second action map.

Three rules, each found the hard way:

**An instance id is application data.** Ids are row keys and server-issued tokens, so eddy never puts
one in a failure report, a diagnostic record, or a dropped-fold message. Those name the domain and
the action; which instance it was is yours to find in your own logs.

**An instanced domain has no single state, and every instance keyed by id is a separate surface.**
One instance comes from `scope.instance(domain, id)`, from `useDomainInstance`, or from `ctx.state`
inside its own command. The live aggregate comes from `scope.instances(domain)`, and nowhere else:
`scope.read`, `useDomain`, `useDomainValue` and `ctx.read` are single-state surfaces
and do not accept an instanced domain. Persistence speaks the aggregate shape independently —
`getWrittenState` and `preloadedState` are about the whole domain, not a read of one thing — so a
preload is `{ draft: { 'row-1': { text: 'hi' } } }`, never `{ draft: { text: 'hi' } }`: the second
creates an instance called `text`.

**The last holder disposes.** Two components naming one id share one instance; taking it counts a
holder and disposing releases one. State goes when the count reaches zero, so a shared row survives
one of its two viewers unmounting.

The identity travels on the action, so a command's terminal stages fold back into the instance they
were emitted from. There is no registry to register with and nothing to unregister. It is also why
`scope.emit` and `useEmit` refuse an instanced domain's address: they carry no identity, so there is
no instance for the fold to land in. The handle's `emit`, the one `useDomainInstance` returns, and
`ctx.emit` inside the domain's own command all carry one and accept it.

An instanced domain may not declare views: a view derives from one readable state and this has one
per instance. Derive in the reader, or hold the value in a domain that is not instanced.

See [[React#instances]] for the component-level contract.

## Validation

`defineDomain` rejects invalid identifiers, the domain name `__proto__`, non-object action
declarations, a key declared as both action and view, a non-plain seed, and inherited declaration
entries that runtime lookup would ignore. `createScope` then copies every declaration and rejects
duplicate names, missing neighbours, forged wrapper records, symbol-keyed or non-enumerable views,
and view keys in seeds or preload. In development it also rejects unsupported seed and view values.

Rechecking at both sites is not an insult to TypeScript. JavaScript callers, casts, mutated
definitions and proxies all survive compile time. The compiler is useful; it is not armed.

A scope copies declarations at construction, so mutating a definition afterwards changes nothing for
an existing scope. Treat definitions as constants: depending on construction time to select an
implementation is a factory wearing a fake moustache.
