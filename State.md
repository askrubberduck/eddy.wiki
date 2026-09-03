# State

What state may hold, when two values count as the same, and which build enforces which promise. The
duck keeps this page short because every rule on it is a refusal, and refusals are easiest to
remember when there are few.

## What state may hold

Primitives, plain objects and arrays. That is the whole list.

| Allowed                                            | Refused                                                                  |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| `string`, `number`, `boolean`, `bigint`            | `Date`, `RegExp`, `Error`, `Map`, `Set`                                  |
| `null`, `undefined`                                | functions, symbols, class instances, typed arrays, promises              |
| plain objects with string keys and data properties | accessor properties, non-enumerable properties, symbol keys, `__proto__` |
| arrays with data elements, holes included          | arrays from another realm, objects with a null or foreign prototype      |

Carry what a refused value stands for: a timestamp instead of a `Date`, a pattern source instead of
a `RegExp`, an array of entries instead of a `Map`, a message and a code instead of an `Error`.
Everything on the left survives `JSON.stringify` and comes back the same, which is the point: state
that can be persisted, diffed, and copied by a function fifty lines long that needs no host feature
React Native lacks.

The exported `StateValue` type says the same thing at compile time, so a state type declared
against it is told at the declaration rather than at the first fold.

`NaN`, `undefined` as a value, `bigint` and array holes are preserved exactly where they are
allowed; a JSON round trip would lose them, and `getWrittenState()` does not.

## Development refuses; production trusts

A development build — `process.env.NODE_ENV` anything but `'production'` — walks every value on
its way into state and refuses one the table refuses, naming the path: the seed, a preload, the
partial a stage returned, a view's input and its value, a watcher's source. It then deep-freezes
what it publishes, so a reducer that mutates the state it was handed throws where it stands.

A production build does neither. No walk, no freeze. What you fold is what the store holds, and a
reducer that mutates the previous state mutates the object a rendered component is still reading.
The contract is written this way rather than pretending a hot-path scan makes it true; run your
tests in development and the build catches what the tests reach.

One exception, in every build: `preloadedState` is the ingress eddy intends for data from outside —
`getWrittenState()` output persisted, read back with `JSON.parse`, handed straight back — and
`JSON.parse` keeps an own `__proto__` key. That key is refused to the leaves, in production too,
once per preloaded domain at construction and never on the fold path. Every other `__proto__` check
in production is at the top level of what an application writes itself.

## Immutability

Every object a scope hands out — `read()`, `getState()`, a handle's `read()`, the state a reducer
or a selector receives — is the committed object, not a copy. Development freezes it. Production
trusts you not to write to it, and the types say `readonly` at the top level.

`getWrittenState()` is the one read that copies, because its output is meant to leave the process
and come back, and a caller editing a copy must not be editing the store.

## When two values are the same

Structural equality over the allowed space: two primitives by `Object.is`, two arrays by length and
elements, two plain objects by own enumerable keys and values, recursively, cycles included. Presence
is part of the shape — `{ a: undefined }` and `{}` differ — because a reader asking `'a' in state`
gets different answers.

This comparison decides:

- whether a fold moved anything: a stage returning values equal to what is there commits nothing,
  so `read()` keeps returning the same object and subscribers are not notified;
- whether a view's input moved, and therefore whether its transform runs;
- whether a view's output moved, and therefore whether the previous value keeps its identity;
- whether a watcher's source moved, and therefore whether its handler fires.

Identity is the signal a consumer should use. `useDomainValue` compares selected values shallowly
by default; a binding for another framework needs one `===` on `read()`.

## What moves, exactly

A fold's partial is merged at the top level: `{ items: next }` replaces `items` and leaves every
other field. A field the partial names with a value equal to the current one has not moved. A field
one stage moves and a later stage in the same dispatch puts back has not moved either — the
comparison is against the committed state, after every stage has run.

A no-op is still a dispatch. `on` folds, effects and `scope.on` listeners see the action; only the
commit, the notification and the watchers are skipped.

## Cross-realm

An array or an object built in another realm — an iframe, a `vm` context, a worker's structured
clone in some hosts — has a different `Array.prototype` or `Object.prototype`, and structural
equality dispatches on the prototype. Such a value could never compare equal to its twin, so every
fold would republish. Development refuses it as "from another realm". Copy it into the current
realm at the boundary, as you would copy a `Date`.
