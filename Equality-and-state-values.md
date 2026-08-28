Your reducer returned a new object with the same contents. Did anything change? Every interesting
behaviour here hangs on that one question: whether subscribers hear about it, whether views
recompute, whether a view keeps its previous reference, whether a watcher fires.

Get it wrong in one direction and you waste a render. Get it wrong in the other and a state
transition disappears with nobody notified — which is why this is a contract rather than an
implementation footnote, and why the set of values state may hold is small enough to answer the
question exactly.

The comparison is `src/internal/equal.ts#isEqual`.

## Supported values

State, stage output, view input, view output, and watcher values may contain:

- `undefined`, `null`, booleans, numbers including `NaN`, strings, and bigints;
- arrays, including sparse arrays;
- plain objects whose prototype is this realm's `Object.prototype`;
- cycles made from those containers.

That is the whole list. `Map`, `Set`, `Date`, `RegExp` and `Error` **are not supported state** —
carry a timestamp, a pattern source, an array of entries, or a message and a code.

Container contents must also be supported. Own properties are limited:

| Value        | Allowed own data                               |
| ------------ | ---------------------------------------------- |
| Plain object | Own enumerable string-keyed data properties    |
| Array        | Enumerable array indices; no custom properties |

`StateValue` exports the TypeScript union: primitives, arrays of them, and plain objects of them.
It is still an approximation, because a type cannot express prototypes, descriptors, symbol-key
exclusion, or which realm a value came from — the runtime owns those, since types cannot inspect an
object's childhood. It no longer approximates in the permissive direction: the five values below are
absent from the union rather than listed in it and refused at the fold.

## Unsupported values

The following do not belong in state:

- symbols as keys or values;
- functions, promises, weak collections, and accessors;
- null-prototype objects, plain objects from another realm, and **arrays from another realm**;
- application class instances;
- `Map`, `Set`, `Date`, `RegExp`, `Error`, and any subclass of them;
- `URL`, `ArrayBuffer`, `DataView`, and typed arrays;
- non-enumerable properties, and custom properties on arrays.

Store a URL as a string, a date as a number, a pattern as its source and flags, a map as an array of
entries or a keyed object. Store a typed array outside eddy and expose the summary the UI needs.
Store class identity in behaviour code, not in a tree whose job is comparison.

An array from another realm is refused for a reason worth stating: `Array.isArray` is
realm-independent but equality dispatches on prototype identity, so such an array could never
compare equal to a same-shaped local one, and every fold that replaced it would notify for a
difference no caller can see.

## Development and production

Development checks run only when a `process` global exists and
`process.env.NODE_ENV !== 'production'`.

In that environment, every ingress is walked, unsupported values throw a path-bearing `TypeError`,
and supported objects are frozen in place. In a browser build where `process` is absent, or in a
production build, validation and freezing do not run.

The freeze is deliberately imperfect:

- ordinary object and array property writes are stopped;
- strict-mode assignment throws; sloppy-mode assignment may silently do nothing;
- a live reference mutated in production can defeat change detection through identity equality.

The freeze now reaches everything state may hold — no supported value has internal slots a freeze
cannot cover. It still runs in development only, so it is an alarm on every door of the building
you inspect, and no doors at all in the one you ship.

## Comparison rules

`isEqual` is a narrowed TypeScript derivative of `dequal` 2.0.3. Current semantics are:

| Value         | Equality                                                                |
| ------------- | ----------------------------------------------------------------------- |
| Primitives    | `===`, with `NaN` equal to `NaN`; `-0` equals `0`                       |
| Plain objects | Same supported prototype, same enumerable string keys, recursive values |
| Arrays        | Same length, same holes, recursive present elements                     |
| Cycles        | Pairwise shape and values                                               |

Everything else is unequal unless it is the same reference. A `Date` cast into state compares
unequal to its own twin, so every fold that replaces it notifies — which is why development refuses
it at ingress rather than leaving the churn to be discovered in production.

Two distinct unsupported objects compare unequal in production; the same unsupported reference still
passes the initial identity check. With the model narrowed to plain data there is no longer a class
of values whose custom properties equality ignores: an object is compared by its own enumerable
keys, all of them.

## Where equality is spent

| Site               | Question                                                   |
| ------------------ | ---------------------------------------------------------- |
| Stage application  | Which returned top-level fields differ from written state? |
| View input cache   | Can the transform be skipped?                              |
| View output cache  | Can the previous result reference be kept?                 |
| Final commit check | Did a later stage restore the original written value?      |
| Watcher            | Did the watched value change?                              |

Assembly and React selection add `Object.is` and `shallowEqual` gates respectively. One state change
can therefore traverse the same collection more than once. Complexity remains linear in structure
size, but the constant is not ceremonial. Keep large mutable datasets outside view inputs or measure
the actual workload before announcing that fifty thousand rows are fine.

## `changedKeys`

Stage output is a partial merge, so `changedKeys(next, current)` examines enumerable string keys in
`next` and returns those whose values differ.

It is intentionally one-directional:

- omitted keys mean "leave unchanged", not "delete";
- symbol keys are invisible and unsupported;
- there is no state-key deletion operation.

A reducer returning `{ items: existingItems }` after mutating `existingItems` in place produces the
same reference on both sides and may report no change. The bug is the mutation, not the comparator's
failure to invent a historical copy.

## Clone boundaries

Value seeds and preloaded state are copied at the top level only; neither is deep-cloned. Nested
values are shared, so ownership is the author's to arrange — a factory seed for anything non-trivial,
and no retained reference to a preload payload. `getWrittenState` is the one place that still copies deeply,
because a caller is promised it may edit what it is about to serialize. That copy is eddy's own walk
over supported state, not `structuredClone`.

Every supported value survives a structured clone exactly — plain objects, arrays and primitives have
nothing such a clone discards — so there is no class of clone losses to reject. The narrowed model
bought that: the two rejections this section used to list were both about values state no longer
holds.

A seed factory is still the way to give each scope its own graph without a clone.

## Practical rules

1. Use supported values only: primitives, plain objects, arrays.
2. Return new references from reducers instead of mutating old ones.
3. Keep view inputs as small as their real dependency set.
4. Convert at the edge — a date to a number, a map to entries — rather than casting a built-in in.
5. Validate application schemas at trust boundaries; eddy validates value mechanics, not business
   meaning.

If these rules are inconvenient, a custom external store may be the correct answer. Forcing an
unsupported object through a cast merely schedules the argument with production.

See [[Views]] for memoisation and [[Architecture]] for the transaction that equality gates.
