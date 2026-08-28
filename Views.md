You have a cart total. You could recompute it in every component that shows it — and then you would
be recomputing it in every component that shows it.

A view is the other answer: derived state with an explicit input. Name what it reads, and it
recomputes only when that input actually changes, keeping its previous reference when it does not.
It is not a selector re-run by every consumer, and it is not writable state wearing a decorative
type.

Resolution lives in `src/views.ts#resolveViews`.

## Declare and define

Views have their own type:

```ts
type CartState = {
  items: Item[]
  taxRate: number
}

type CartViews = {
  subtotal: number
  tax: number
  total: number
}

interface Domains {
  cart: DomainType<CartState, CartActions, CartViews>
}
```

Each implementation has an input selector and a transform:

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
  total: view(
    state => ({ subtotal: state.subtotal, tax: state.tax }),
    ({ subtotal, tax }) => subtotal + tax,
  ),
}
```

Readers receive one object:

```ts
scope.read('cart').items
scope.read('cart').total
```

The first field is written. The second is derived. A reader should not need a family history before
using a number.

## Resolution

Views resolve through a read-only lens over written state and other views. Reading another view
resolves it recursively. This makes dependencies lazy and branch-sensitive without maintaining a
second dependency graph.

Every view is materialised when a scope is created. After a stage changes written state, all view
entries are visited again, but a transform runs only when its selected input changed.

For each view:

1. run the input selector against the lens;
2. validate the input in development;
3. compare it with the cached input using eddy equality;
4. return the cached value if equal;
5. otherwise run the transform and validate its result;
6. if the new result is deeply equal to the old one, keep the old reference;
7. cache the input and settled value.

The cache belongs to one domain in one scope. Disposal clears it.

### Select the smallest honest input

```ts
view(
  state => state.items,
  items => expensiveTotal(items),
)
```

This transform ignores `pending`, so its input should too. Selecting the whole state makes every
unrelated change eligible to recompute the view. Memoisation cannot rescue an input contract that
declares everything relevant.

Do not spread the lens in a selector. Lens enumeration includes view keys, including the view being
resolved, so `{ ...state }` can create a self-dependency and correctly fail as a cycle. Name the
fields. Brevity is not improved by making the dependency graph implicit and explosive.

## Cycles

Recursive resolution tracks the views currently in progress. A cycle fails during scope creation or
the fold that first exposes a conditional cycle:

```text
Unable to resolve view 'cart.a': it depends on itself, through [a -> b]
```

There is no topological-sort configuration and no cycle-breaking priority. A derivation that depends
on itself is not waiting for a better algorithm.

A selector that returns the lens whole is not making that kind of dependency. It asks for what is
available rather than naming a sibling, so **a whole-state selector receives written state plus every
sibling view that is not itself a whole-state selector.** Two of them therefore see the same thing
and neither is a cycle, whatever order they were declared in; one of them still sees every ordinary
sibling. Naming a sibling is different, and still a cycle — including naming it by spreading the
lens, which reads every accessor.

## Reference stability

After views resolve, `assemble` combines written fields and view values. If every key is `Object.is`
equal to the previous readable state, it returns the previous object.

The contract is:

> `scope.read(domain)` keeps the same object reference until that domain changes, and a view keeps its
> previous value reference while its input or computed value remains equal.

Consequences:

- no-op folds do not notify subscribers;
- a view skipped by its input cache does not run its transform;
- a transform producing a fresh but equal object does not churn consumers;
- React can pass `scope.read(domain)` directly to `useSyncExternalStore`;
- bindings can subscribe scope-wide, re-read one domain, and bail out with `===`.

Deep equality has a cost proportional to the selected structure. A view over a 50,000-row array asks
eddy to compare a 50,000-row array. The computer will comply without admiring the architecture.

## The lens

The lens is an **ordinary object** with one accessor per view key, built once per resolution pass
from a copy of written state and handed to every selector in it. It is not a proxy, so `in`, `Object.keys`,
`Object.getOwnPropertyDescriptor`, spread and `structuredClone` all answer from the language and
therefore agree with each other and with what reading the property does. A descriptor for a view key
carries its getter, so descriptor-copying code keeps the view instead of losing it.

Because it is an ordinary object, inherited names answer the way they do everywhere else:
`'toString' in lens` is `true`, and `lens.toString` is the function it names.

Writes are refused in development:

- assignment to any key — written field or view — throws, naming the key;
- `delete`, `Object.defineProperty` — including a redefinition that leaves the key list unchanged —
  and a prototype swap are caught by comparing the lens's shape after the selector returns, which
  reports the same refusal whether or not the selector runs in strict mode;
- in production none of this runs, and a write lands on the pass's copy, which is discarded when the
  pass ends — but is shared, so a selector that writes can be observed by a later one in the same
  fold. Development refuses the write that would do it.

The shape comparison covers the lens itself: its own keys and their order, symbol keys included,
every descriptor and its flags, its extensibility, and its prototype. It reads the intrinsics it
needs — `Reflect.ownKeys` and three `Object` methods — as they were at module load, so replacing one
does not let a selector answer the question about itself. It does not reach through the lens. A selector that mutates a nested object under a written field, or the contents of a shared
prototype, changes what a later selector reads — in the parent design too, because the lens is a
shallow copy either way. Nested writes are caught by the state freeze on every fold after the first;
the first resolution happens before that freeze. **Selector purity is a contract, not a boundary.**

The type is shallow-readonly, so nested mutation may still compile. Development freezing catches
ordinary nested object and array writes, which is everything state may hold.
Selectors are pure because the contract says so, not because every JavaScript object agreed to help.

Enumeration has one deliberate edge. `Object.keys(lens)` names written and view keys without
resolving their values, because the accessors are not read. `Object.entries`, spread, and
`JSON.stringify` then read each value and may resolve views or discover a cycle.

### Returning the lens

A selector that returns the lens itself — `view(state => state, …)` — receives a plain snapshot of
written state **and every sibling view that is not itself a whole-state selector**, resolved once.
Returning the lens _inside_ a container is refused instead: its accessors are not supported state,
and the refusal names the path and says to return a plain copy of what the transform needs.

**That refusal is development-only**, unlike the view-key refusals above it, which run in every
build. The difference is what each costs: a view-key collision is one `hasOwn` per written key, while
finding a lens inside a container means validating the whole returned structure. Measured, that walk
is 12 µs for a hundred-element array and 1.3 ms for ten thousand — per resolution, on the path a view
over a large list already pays for. Production trusts what development
refused, so a container holding a lens reaches production state, where its accessors resolve as
ordinary getters.

## Failures

A view runs inside the fold transaction. If its selector, transform, validation, or assembly fails:

- the action publishes no drafted domain state;
- subscribers, watchers, and effects for that job do not run;
- the next action starts from the last committed state;
- on an invocation pass the promise returned by `emit` rejects with that error; on a terminal pass
  the handler has already settled, so it reaches `onUnhandledError` instead and the promise keeps
  the handler's own outcome — unless the invocation was cancelled, which outranks both.

A view should still avoid throwing as ordinary control flow. Transactions prevent corruption; they
do not turn exceptions into a pleasant API.

## View keys are owned by views

Seeds and preloaded state may not contain view keys. `createScope` rejects both. Stage output writing
a view key is refused too, and all three refusals run in every build; it should already have failed
at compile time.

The readable object is assembled as `{ ...written, ...viewValues }`, so derived values win the final
key collision. That ordering is defence, not permission to smuggle a second value under the same
name.

## Value contract

View inputs and outputs must be supported state values. Typed arrays, promises, functions, URLs, and
class instances are not clever memo inputs; they are unsupported. See [[Equality-and-state-values]] for the exact
rules and the development/production difference.

See [[Architecture]] for where views run in a transaction and [[React]] for how React
spends the reference-stability guarantee.
