# Effect

Applies when code or tests use the `effect` package. These rules follow Effect 4 (`Context.Service`, `Schema.TaggedError`, `Effect.catch`, `effect/http`); check the installed version and repository conventions first. When a symbol is unclear, read the installed Effect source and its `LLMS.md`/`ai-docs`, not unrelated external copies.

## Writing Effects

- Use `Effect.gen` for inline code and attach behavior to it with `.pipe`. For reusable functions returning an Effect, use `Effect.fn("name")` where a span helps (service methods as `Service.method`, workflow boundaries) and `Effect.fnUntraced` for internals and hot paths. Never write a function that only returns `Effect.gen`. Pass combinators to `Effect.fn` as extra arguments, never `.pipe` on its result.
- Annotate a reusable function's result with `Effect.fn.Return<A, E, R>` when the type is part of its contract.
- Raise errors in generators with `return yield* new SomeError(...)` so control flow narrows.
- Do not wrap an existing Effect merely for visual consistency.
- Use the direct constructor: `Effect.succeed` (in-memory values), `Effect.sync` (non-throwing side effects), `Effect.try` (throwing code), `Effect.tryPromise` (Promise APIs; map the rejection to a tagged error in `catch`), `Effect.fromNullishOr` (nullable values), `Effect.callback` (callback APIs, returning a finalizer that cancels the source). No `Effect.promise`/`new Promise` around such sources and no intermediate Promise conversions.
- Log with `Effect.log*`, `Effect.annotateLogs`, `Effect.withLogSpan`; annotate spans with `Effect.annotateCurrentSpan`. No `console` in Effect code.

## Services and Layers

- Structure application behavior as services, not free functions, module singletons, or hand-passed dependencies: `class X extends Context.Service<X, Shape>()("package/path/X")` with an identifier including the package and module path, implemented in a static Layer via `Layer.effect(X, Effect.gen(...))` that acquires dependencies with `yield*`, defines methods with `Effect.fn("X.method")`, and returns `X.of({ ... })`. Defining methods inside the Layer is an intended exception to the general flat-function rule.
- Name static Layers by role: `layerNoDeps` leaves requirements open, `layer` provides its own dependencies with `Layer.provide`, `layerTest`/`layerInMemory` provide alternatives. Use `Layer.provideMerge` only when consumers also need the dependency.
- A named service shape uses `interface` (conventionally `I<Service>`, next to its class), consistently across shapes — an exception to the TypeScript `type` preference; a `type` alias here is a style finding. Refer to an inline shape as `X["Service"]` instead of redeclaring it.
- Shape members are methods for parameterized operations and `readonly` Effect properties for parameterless ones.
- Use `Context.Reference` with `defaultValue` for configuration values and flags with defaults; read environment configuration with `Config` (`Config.Redacted` for secrets) inside the Layer that needs it. Choose implementations from configuration with `Layer.unwrap`. Do not make a full service for a plain configuration value.
- Require only services the operation uses, acquired inside the Effect that uses them.
- Compose Layers without changing dependency order, sharing, or lifetime. Provide independent dependencies at the composition root; nest only for real dependency ordering.
- Use services Effect already provides (`HttpClient`, `ChildProcessSpawner`) directly in domain services instead of an application port; provide the implementation (`FetchHttpClient.layer`, `NodeServices.layer`) in the owning Layer or composition root.
- Before writing a provider service, check version-matched official adapters and compose their Layers. Separate application policy (endpoint, timeout, credentials, redirects, tracing, response lifetime) from protocol logic and decorate only the missing policy.
- Use `LayerMap.Service` for resources keyed by an identifier (per-tenant pools) instead of hand-rolled caches.

## Schema and data

- Model domain data and validate untrusted input with `Schema`, not hand-written predicates or parsing. Use `Schema.Class` for domain models; derive types with `typeof X["Type"]`/`typeof X["Encoded"]`.
- Hoist decoders such as `Schema.decodeUnknownEffect(X)` to module level and use Effect-returning decoders so failures stay typed.
- Use `Predicate` helpers (`Predicate.isObject`, `Predicate.and`, …) for small checks; no `isRecord`/`isString` helpers.
- Use `DateTime` with `Clock` (`DateTime.now`, `DateTime.make`, `DateTime.formatIso`, `DateTime.setZoneNamed`) instead of `Date`/`Date.now`.
- Define a value type as one pipe: normalize (`Schema.Trim`), check, `Schema.brand`, then wrap (`Schema.RedactedFromValue`). Do not name intermediate schemas only to compose them.
- Model a discriminated value that selects workflow branches or crosses a boundary as `Schema.TaggedUnion` with `_tag` cases, built with its constructors and dispatched with its `match` or `Match.valueTags`, so a new case fails typechecking until handled. Plain local data shapes may stay a TypeScript union.
- Derive patch schemas from the entity's writable fields with `Schema.optionalKey`, excluding identity, ownership, and immutable fields: omission preserves, `Option.none()` clears, `Option.some(value)` sets. Preserve the distinction in persistence bindings and HTTP encoding.
- For batch mutations, define empty-selection behavior and return matched identifiers when callers must detect concurrent deletion; do not substitute input identifiers for verified matches.

## Errors

- Define errors with `Schema.TaggedError<E>()("E", { ... })`; carry an unknown cause as `cause: Schema.Defect()` and a typed lower-level error as a field. Never name a payload field `name` (it shadows `Error.name`; the language service reports `errorPayloadShadowsName`) — use a specific key such as `folderName`.
- Keep expected failures in the typed channel and keep defects and interruption distinct. Handle with `Effect.catchTag` (single or array), `Effect.catchTags`, `Effect.catch`; use `Effect.orDie` only for intentionally unrecoverable failures.
- Map lower-level errors to the service's own error at the service boundary (`Effect.mapError` or an `Effect.fn` combinator). Do not catch just to rewrap elsewhere or drop information early.
- For many failure kinds, wrap them in one error with a tagged `reason` union and handle with `Effect.catchReason`, `Effect.catchReasons`, or `Effect.unwrapReason`.

## Resources, concurrency, scheduling

- Acquire resources with `Effect.acquireRelease` inside the owning Layer or scoped Effect; use `Effect.scoped` for request lifetimes.
- Register callbacks with `Effect.callback` plus finalizer, or `Stream.callback`/`Stream.fromEventListener` with `acquireRelease`; handle registration failure and late callbacks where reachable.
- Run background work with `Layer.effectDiscard` and `Effect.forkScoped`; never fork detached fibers.
- Express retries, repeats, and polling with `Schedule` (`Effect.retry`, `Effect.repeat`, `Stream.fromEffectSchedule`): capped exponential backoff, jitter, bounded attempts, `Schedule.while` for non-retryable errors. No sleep loops.
- Use `Stream` constructors (`fromIterable`, `paginate`, `fromAsyncIterable`, `NodeStream.fromReadable`) for sequences, `PubSub` for in-process fan-out, and `RequestResolver` with `Effect.request` to batch and deduplicate lookups.

## HTTP, Promises, and runtimes

- Use `HttpClient` from `effect/http` with `FetchHttpClient`, configured once in the owning Layer: `HttpClient.mapRequest` (`HttpClientRequest.prependUrl`, `acceptJson`), `HttpClient.filterStatusOk`, `HttpClient.retryTransient`; decode with `HttpClientResponse.schemaBodyJson`. No per-request base URLs, manual status checks, retry loops, or `JSON.parse`. Keep existing URL validation, credentials, redirect checks, timeouts, bounded reads, cancellation, and cleanup; add such policies only for a requirement.
- Adapt Promise APIs with Effect's Promise adapters (the TypeScript no-Promise-chain rule applies before and after adaptation); keep sequencing, failures, and cleanup in Effect.
- Run programs only at the edge: `NodeRuntime.runMain`/`BunRuntime.runMain` for entry points, `Layer.launch` when the app is a Layer, one shared `ManagedRuntime` for non-Effect frameworks (with a shared `Layer.makeMemoMapUnsafe()` memo map if several exist), disposed on shutdown. No `Effect.runPromise`/`runSync` in application code.
- Expose one execution form per boundary unless callers need both Promise and Effect APIs; never duplicate workflows to provide both.

## Tests

- Use `@effect/vitest` (`it.effect`, `it.effect.each`, `it.effect.prop` with Schema arbitraries, `it.live` for real services) and its `assert` helpers instead of manual runtime wrappers. Control time with `TestClock`, not real sleeps.
- Fakes are `layerTest` Layers of the real service, composed onto `layerNoDeps` with `Layer.provideMerge` when tests inspect a backing `Ref`. They satisfy the full contract without casts hiding missing members. Use `layer(...)` from `@effect/vitest` only when tests may observe shared state, never with order-dependent tests; otherwise `Effect.provide` per test. Use production Layers only when their dependencies and lifecycle belong in the test boundary.
- Cover acquisition, release, cleanup, and interruption when project behavior depends on them and existing tests miss the risk.
