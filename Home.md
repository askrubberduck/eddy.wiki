You are about to keep some state. You could reach for the store you already know, and then spend a
week learning which of its rules are real.

Eddy is small. Its state model is not, and that is the trade: the surface fits in an afternoon, the
contracts underneath are exact and this wiki is where they are written down. Read the page that owns
the contract you need. Collecting half-remembered fragments from examples is how the rules get
learned twice.

## Start here

| Need                                | Read                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------ |
| Decide whether eddy is worth adding | [README](https://github.com/askrubberduck/eddy#readme)                   |
| Understand one dispatch end to end  | [[Architecture]]                                                         |
| Build a domain                      | [[Domains]]                                                              |
| Run async work                      | [[Actions-and-commands]]                                                 |
| Use React                           | [[React]]                                                                |
| See the parts working together      | [Shop example](https://github.com/askrubberduck/eddy/tree/main/examples) |

## Core reference

| Page                          | Owns                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------- |
| [[Domains]]                   | Registry declarations, `defineDomain`, seeds, watchers, `on`, and `effects`     |
| [[Actions-and-commands]]      | `reduce`, `cmd`, addresses, stages, `latest`, versions, and error routing       |
| [[Views]]                     | `view`, dependency resolution, memoisation, cycles, and stable references       |
| [[Scopes]]                    | `createScope`, reads, subscriptions, preload state, SSR snapshots, and disposal |
| [[Equality-and-state-values]] | Supported state values, development checks, freezing, and comparison semantics  |
| [[Logging]]                   | Diagnostic levels, events, records, and data exposure                           |
| [[Testing]]                   | Test scopes, action recording, flushing, and reset helpers                      |

## Integration

| Page                  | Owns                                                  |
| --------------------- | ----------------------------------------------------- |
| [[React]]             | The shipped React 18 binding                          |
| [[Writing-a-binding]] | The contract any other framework binding must satisfy |

There are no shipped Vue or Solid bindings. Untested framework sketches were deleted; fiction is a
poor compatibility layer.

## Reading rule

Source and tests are authoritative. These pages describe `0.3.0`. If prose and executable behaviour
disagree, the prose has volunteered for removal.
