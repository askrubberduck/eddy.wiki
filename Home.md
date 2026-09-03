# eddy

A state manager, explained to a rubber duck until only the parts that survived were left.

Every page here owns one contract. When a page and the code disagree, the code is right and the
page has volunteered for correction — the source and its tests are the specification; this is the
specification read aloud.

| Page             | Owns                                                                     |
| ---------------- | ------------------------------------------------------------------------ |
| [[Domains]]      | What you write: state, actions, views, watchers, wiring, instances       |
| [[Dispatch]]     | What `emit` does: stages, cancellation, errors, the action object        |
| [[State]]        | What state may hold, when two values are the same, what a build enforces |
| [[Scopes]]       | The store: reading, observing, preloading, settings, handles, disposal   |
| [[React]]        | The shipped binding, and the three calls any other binding needs         |
| [[Testing]]      | Test scopes, action recording, and waiting without superstition          |
| [[Architecture]] | The machine: hosting, the queue, the transaction, the guard, diagrams    |

New here? The [README](https://github.com/askrubberduck/eddy#readme) makes the case in a minute,
the [shop example](https://github.com/askrubberduck/eddy/tree/main/examples) runs and asserts its
own contracts, and [[Domains]] is where the writing starts. [[Architecture]] is for when you want to
know what the duck is standing on.

There are no Vue or Solid bindings. There is one React binding and a seam of three calls that any
framework's reactivity layer can adapt. The duck does not ship what it has not run.
