Something dispatched and you would like to know what. Not in production, where a trace is noise and
a cost, but right now, in this scope, while you are looking at it.

Each scope traces its own dispatch path, and the two questions are configured separately because
they have different consequences: the trace is silent by default, and errors are not.

## Configure it

Diagnostics are scope options, so a scope is the unit that owns a logger, a level and a reporter.
Two scopes in one process never write into each other's sinks.

```ts
const scope = createScope({
  domains: [cart],
  logger: myLogger,
  logLevel: 'debug',
  onUnhandledError: (error, action) => report(error, action?.type),
})
```

| Setting            | Default                                      | Job                                            |
| ------------------ | -------------------------------------------- | ---------------------------------------------- |
| `logger`           | `console` adapter                            | Receives diagnostic and error calls            |
| `logLevel`         | `'silent'`                                   | Enables `info` or `debug` diagnostics          |
| `onUnhandledError` | `logger.error('eddy: unhandled error', ...)` | Receives failures with no caller-owned promise |

`createScope` validates these three fields and refuses the settings whole if any is wrong — a logger
missing one of its three methods, an unknown level, a reporter that is not a function. It throws
before the scope exists, because the moment reporting is misconfigured is the moment it is needed,
and a half-configured store is worse than one that never opened.

`onUnhandledError` receives the action that triggered the failure wherever the library knows it,
which now includes subscribers, watcher sources, watcher handlers and watcher teardowns — every one
of those used to report with no action at all, so a production report could not be tied to the
commit that caused it.

It receives a `ReportedAction`, not the dispatched action: `type` and the stamps, never `input`,
`result` or `error`. The reporter is the one channel a host commonly wires to something off-process,
and `logger.error('...', error, action)` is the natural line to write against a two-argument
callback — so the narrowing is in the shape rather than in a warning here. Everything eddy logs
already carried metadata alone; this is the channel that did not.

**The ceiling stops at the error.** The first argument is whatever the host threw, and a rejected
command's error may embed the input that caused it. eddy narrows what it constructs and cannot
narrow what it is given, so a sink that expands `Error` own-properties is still yours to check.

Settings are construction-time state. Passing `logLevel: undefined` means unset, and resolves to the
default `'silent'`; there is no way to re-level a scope afterwards, so a test that needs a different
level builds a second scope.

`logger.error` is never gated by `logLevel`. A silent trace is not a silent failure channel. The two
questions have different settings because they have different consequences.

Three boundary reports take that channel, because each is a promise the documentation makes about
something being on the record:

| Report                                                         | When                                        |
| -------------------------------------------------------------- | ------------------------------------------- |
| a domain reached a neighbour it does not declare in `uses`     | once per neighbour, per domain, per scope   |
| a wire this scope cannot resolve, into a domain outside `uses` | at construction, before the wire is dropped |
| a registration made after disposal                             | every time                                  |

The first is deduplicated because one undeclared read in a hot path would otherwise turn the failure
channel into a stream, and the second occurrence carries nothing the first did not. It is marked
reported only when the line reached the logger: dropped by the re-entrancy guard, thrown out of a
logger, or handed to one that answers with a promise, it is reported again next time rather than
silenced for the life of the scope. A wire whose
domain _is_ declared in `uses` does not report at all — it throws, because there the author named
something they believed existed.

A reporter that throws does not silence what it was reporting. Its own failure and the original
error both reach `console.error` — deliberately not the configured logger, because a caller who
supplied a broken reporter has often supplied the logger beside it, and routing there loses the
error to the same fault twice.

## Levels and events

| Level      | Events                                                            |
| ---------- | ----------------------------------------------------------------- |
| `'silent'` | No `debug` or `info` diagnostics                                  |
| `'info'`   | `rejected`, `superseded`, `disposed`                              |
| `'debug'`  | `started`, `folded`, `effects`, `settled`, plus all `info` events |

| Event        | Meaning                                                       |
| ------------ | ------------------------------------------------------------- |
| `started`    | A queued job began, before `onAction` and the fold            |
| `folded`     | State committed; omitted for a no-op fold                     |
| `effects`    | Domain effects and captured `scope.on` listeners were started |
| `settled`    | A successful command outcome settled the invocation           |
| `rejected`   | A fold failed or a command outcome rejected                   |
| `superseded` | A new `latest` call cancelled its predecessor                 |
| `disposed`   | A scope began disposal                                        |

A state-changing pure action usually emits:

```text
started -> folded -> effects
```

A successful command whose invocation and outcome both change state can emit:

```text
started -> folded -> effects -> started -> folded -> effects -> settled
```

`folded` means committed, not attempted. Removing it from a no-op path preserves that meaning and
also saves a record. Accuracy and laziness occasionally cooperate.

## Record shape

```ts
type LogRecord = {
  scope: string
  type?: string
  address?: string
  __seq?: number
  __originSeq?: number
  fields?: Readonly<Record<string, readonly string[]>>
  cause?: string
}
```

- `scope` is the application's scope label.
- `type` is an action address.
- `address` appears on address-level events such as `superseded`.
- `fields` contains changed top-level field names per domain, including views.
- `cause` says what enqueued the job **on the current synchronous stack**: `'emit'`, an action
  address, or a watcher identifier. It is not a causal chain across time: a command handler that
  emits after an `await` has no stack left to read, and its jobs are caused by `'emit'`. The label
  says what can be proved rather than what would be convenient, which is why an oscillating watcher
  still names itself in a cascade report and an awaited follow-up does not pretend to.

The diagnostic path never includes action input, result, error, state, or derived values. This is a
restriction on eddy's own trace records, not a compliance boundary.

### Privacy ceiling

Three routes can still carry application data:

1. `scope` is an unrestricted application string. Do not put a tenant ID in it unless that ID belongs
   in every trace line.
2. `fields` contains authored keys. A domain using user data as dynamic top-level keys puts that data
   in the trace.
3. `logger.error` receives raw error objects through the default unhandled-error path. Errors contain
   messages, stacks, causes, and whatever the application attached.

An application can also log payloads itself through `onAction`. Eddy cannot prevent the host from
copying data out of a callback the host requested.

## Failure containment

Logger calls are host code inside a dispatch path, so they are contained:

- synchronous throws are swallowed;
- rejected thenables are marked handled without being awaited;
- diagnostics raised by a logger's own synchronous dispatch are dropped by a re-entrancy guard.

A broken reporter has nowhere safer to report itself. Calling the same reporter recursively would
produce more confidence than information.

Async logger completion is unordered and never delays dispatch.

## Cost

At `'silent'`, event gates perform level checks and allocate no records. At `'debug'`, every reached
gate allocates a small record and calls the configured sink synchronously. `fields` is built only after
a commit.

Logging is not development-only. If production enables it, production receives it and pays for it.

## Testing configuration

There is nothing global to reset. A test passes a recording logger to the scope it is testing, and
no other scope sees it — including scopes in other test files running in the same process.

The action version counter is the one thing that remains realm-wide: it lives behind a
`Symbol.for` key, so two copies of this package in one application share staleness and versioning.
That is stated rather than detected — a duplicate install is a dependency-tree problem, and a
library that tried to police it would be guessing at which copy is the real one.

See [[Actions-and-commands]] for error ownership and [[Architecture]] for event positions.
