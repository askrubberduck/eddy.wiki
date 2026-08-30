Six pages own a contract each. One owns the machine underneath them. Source and tests are
authoritative; if prose disagrees with executable behaviour, the prose has volunteered for removal.

| Page             | Answers                                                                |
| ---------------- | ---------------------------------------------------------------------- |
| [[Domains]]      | What you write: state, actions, views, watchers, cross-domain wiring   |
| [[Dispatch]]     | What happens when you emit: stages, cancellation, errors               |
| [[Scopes]]       | The store: create, read, subscribe, preload, SSR, diagnostics, dispose |
| [[State]]        | What state may hold, and when two values are the same                  |
| [[React]]        | The shipped React binding, and the seam any other one adapts           |
| [[Testing]]      | Test scopes, action recording, and waiting without superstition        |
| [[Architecture]] | The queue, the transaction, the cascade guard, and the diagrams        |

New here? The [README](https://github.com/askrubberduck/eddy#readme) sells it in thirty seconds, the
[shop example](https://github.com/askrubberduck/eddy/tree/main/examples) runs, and [[Domains]] is
where the writing starts. [[Architecture]] is for when you want the machine, not the contract.

There are no shipped Vue or Solid bindings. Untested framework sketches were deleted; fiction is a
poor compatibility layer.
