Eddy is small. Its state model is not. Read the page that owns the contract instead of collecting
half-remembered fragments from examples.

## Start here

| Need                                | Read                                                                     |
| ----------------------------------- | ------------------------------------------------------------------------ |
| Decide whether eddy is worth adding | [README](https://github.com/askrubberduck/eddy#readme)                   |
| Understand one dispatch end to end  | [[Architecture]]                                                         |
| Build a domain                      | [[Core/Domains]]                                                         |
| Run async work                      | [[Core/Actions-and-commands]]                                            |
| Use React                           | [[Integration/React]]                                                    |
| See the parts working together      | [Shop example](https://github.com/askrubberduck/eddy/tree/main/examples) |

## Core reference

| Page                               | Owns                                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------- |
| [[Core/Domains]]                   | Registry declarations, `defineDomain`, seeds, watchers, `on`, and `effects`     |
| [[Core/Actions-and-commands]]      | `reduce`, `cmd`, addresses, stages, `latest`, versions, and error routing       |
| [[Core/Views]]                     | `view`, dependency resolution, memoisation, cycles, and stable references       |
| [[Core/Scopes]]                    | `createScope`, reads, subscriptions, preload state, SSR snapshots, and disposal |
| [[Core/Equality-and-state-values]] | Supported state values, development checks, freezing, and comparison semantics  |
| [[Core/Logging]]                   | Diagnostic levels, events, records, and data exposure                           |
| [[Core/Testing]]                   | Test scopes, action recording, flushing, and reset helpers                      |

## Integration

| Page                              | Owns                                                  |
| --------------------------------- | ----------------------------------------------------- |
| [[Integration/React]]             | The shipped React 18 binding                          |
| [[Integration/Writing-a-binding]] | The contract any other framework binding must satisfy |

There are no shipped Vue or Solid bindings. Untested framework sketches were deleted; fiction is a
poor compatibility layer.

## Reading rule

Source and tests are authoritative. These pages describe `0.3.0`. If prose and executable behaviour
disagree, the prose has volunteered for removal.
