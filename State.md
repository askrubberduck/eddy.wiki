Your reducer returned a new object with the same contents. Did anything change? Whether subscribers
hear about it, whether views recompute, whether a view keeps its reference, whether a watcher fires —
all of it hangs on that one question, which is why the set of values state may hold is small enough
to answer it exactly.

## Supported

State, stage output, view input, view output and watcher values may contain:

- `undefined`, `null`, booleans, numbers including `NaN`, strings, bigints;
- arrays, including sparse ones;
- plain objects whose prototype is this realm's `Object.prototype`;
- cycles made from those containers.

That is the whole list.

| Value        | Allowed own data                               |
| ------------ | ---------------------------------------------- |
| Plain object | Own enumerable string-keyed data properties    |
| Array        | Enumerable array indices; no custom properties |

`StateValue` exports the TypeScript union. It is an approximation — a type cannot express prototypes,
descriptors, symbol-key exclusion, or which realm a value came from, since types cannot inspect an
object's childhood. The runtime owns those.

## Unsupported

- symbols as keys or values;
- functions, promises, weak collections, accessors;
- null-prototype objects, and plain objects **or arrays** from another realm;
- application class instances;
- `Map`, `Set`, `Date`, `RegExp`, `Error`, and any subclass;
- `URL`, `ArrayBuffer`, `DataView`, typed arrays;
- non-enumerable properties, and custom properties on arrays.

Store a URL as a string, a date as a number, a pattern as its source and flags, a map as an array of
entries. Store a typed array outside eddy and expose the summary the UI needs. Store class identity in
behaviour code, not in a tree whose job is comparison.

The foreign-array rule is worth stating: `Array.isArray` is realm-independent but equality dispatches
on prototype identity, so such an array could never compare equal to a same-shaped local one, and
every fold that replaced it would notify for a difference no caller can see.

## Comparison

| Value         | Equality                                                                |
| ------------- | ----------------------------------------------------------------------- |
| Primitives    | `===`, with `NaN` equal to `NaN`; `-0` equals `0`                       |
| Plain objects | Same supported prototype, same enumerable string keys, recursive values |
| Arrays        | Same length, same holes, recursive present elements                     |
| Cycles        | Pairwise shape and values                                               |

Everything else is unequal unless it is the same reference. A `Date` cast into state compares unequal
to its own twin, so every fold that replaces it notifies — which is why development refuses it at
ingress rather than leaving the churn to be discovered in production.

Equality is spent at five sites: deciding which stage-output fields differ, the view input cache, the
view output cache, the final commit check, and the watcher. One state change can therefore traverse
the same collection more than once. Complexity is linear in structure size, but the constant is not
ceremonial. Keep large datasets out of view inputs, or measure before announcing that fifty thousand
rows are fine.

Stage output is a partial merge, so comparison is one-directional: omitted keys mean "leave
unchanged", not "delete", and there is no state-key deletion operation. A reducer returning
`{ items: existingItems }` after mutating `existingItems` in place produces the same reference on both
sides and may report no change. The bug is the mutation, not the comparator's failure to invent a
historical copy.

## Development and production

Development checks run only when a `process` global exists and `NODE_ENV !== 'production'`. There,
every ingress is walked, unsupported values throw a path-bearing `TypeError`, and supported objects
are frozen in place. In a browser build where `process` is absent, or in a production build, neither
happens.

One ingress is scanned to its leaves in every build, and only one: a domain's preloaded state is
walked for an own `__proto__` key. A persisted payload read back with `JSON.parse` keeps that key,
and a reader copying such a value out with `Object.assign` has its target's prototype replaced — so
construction is refused and the refusal names the path. What is exclusive here is the depth, not the
checking: every other ingress still refuses a `__proto__` at the top level in every build, and walks
deeper only in development. It is one walk per preloaded domain at construction and nothing on the
fold path, which is what keeps the rest of this section true.

The freeze is deliberately imperfect: ordinary property writes are stopped, strict-mode assignment
throws, sloppy-mode assignment may silently do nothing, and a live reference mutated in production can
defeat change detection through identity equality. It is an alarm on every door of the building you
inspect, and no doors at all in the one you ship.

## Clone boundaries

Value seeds and preloaded state are copied to their leaves, so nothing you hand in stays shared with
the store — measured in a production build, where a nested object reached through `read` is not the
one that was passed. Retaining a payload and mutating it afterwards changes nothing in the store, and
a factory seed is about giving each scope its own value rather than about defending against aliasing.

`getWrittenState` is the one place that copies deeply, because a caller is promised it may edit what
it is about to serialize. That copy is eddy's own walk over supported state rather than
`structuredClone`, which not every host provides.

## Practical rules

1. Use supported values only: primitives, plain objects, arrays.
2. Return new references from reducers instead of mutating old ones.
3. Keep view inputs as small as their real dependency set.
4. Convert at the edge — a date to a number, a map to entries — rather than casting a built-in in.
5. Validate application schemas at trust boundaries. Eddy validates value mechanics, not business
   meaning.

If these rules are inconvenient, a custom external store may be the correct answer. Forcing an
unsupported object through a cast merely schedules the argument with production.
