# TypeScript

Applies to TypeScript, TSX, and JavaScript governed by TypeScript tooling. Check runtime behavior, not only static types.

## Types

- Prefer `type` for ordinary declarations unless project convention, declaration merging, or module augmentation requires `interface`; existing `interface` syntax alone is not a finding. Do not replace runtime classes with type aliases.
- Use inference for obvious local types. Annotate to define public contracts, constrain boundary values, prevent widening, or express a domain restriction.
- Model mutually exclusive states with discriminated unions instead of optional fields or booleans that permit contradictory combinations.
- Treat untrusted data as `unknown` until validated; casts, `any`, and assertions are not validation.
- Add generics only when callers need multiple types and the generic preserves an input/output relationship.
- Use readonly data when callers must not mutate it; do not copy objects without an ownership or representation change.
- Derive library types from its exports (`ReturnType`, `Parameters`, indexed access) instead of local structural copies.
- Put global augmentations (`declare global`, namespace or interface merging) in a dedicated declaration file such as `_types.d.ts`, not in a feature module.
- Use arrows for anonymous functions, callbacks and object members except generators (`Effect.gen`, Solid async generators), dynamic `this` that no library path avoids, or framework-required function syntax.
- Write array types as `ReadonlyArray<T>`/`Array<T>`, not `readonly T[]`/`T[]`, preserving mutability. Keep tuple types such as `readonly [string, number]` (also inside `ReadonlyArray<…>`) and leave array literals unchanged.

## HTTP and async

- Use `fetch` (or official fetch-backed clients) for HTTP, preserving URL validation, credentials, redirect policy, timeouts, body limits, cancellation, and cleanup.
- Do not use Promise `.then()`/`.catch()`/`.finally()` chains, including in tests and scripts; use `async`/`await` with `try`/`catch`/`finally` at the owning boundary (native event and required callback APIs remain valid). No empty catches or catch-and-rethrow boilerplate.
- Handle detached async work at its owning boundary; `void` only marks a Promise unawaited. Event-source callbacks passed to libraries must catch both sync throws and rejections so remote input cannot cause an unhandled rejection.
- `URLSearchParams` reserializes every parameter (`%20` → `+`, `~` → `%7E`); when URL identity or signatures matter, split raw `search` on `&` to keep untouched parameters byte-for-byte. Decode percent-encoded `URL.username`/`URL.password` leniently before building Basic auth (`decodeURIComponent` throws on some valid escapes).

## Modules, builds, and edits

- Use existing module boundaries and direct imports; do not add barrels, wrapper modules, or aliases merely to forward exports. Keep ones that carry public API or boundary responsibility.
- Distinguish TypeScript file selection (`tsconfig.exclude`), workspace linking, bundler externalization (`noExternal`), and deploy packaging; check the pinned package-manager and bundler contracts. Source-exporting workspace packages must be compiled/bundled or runtime-supported; when a server bundle inlines them, externalize dependencies that load runtime assets, list them as direct dependencies of the deployed package, and verify by starting the built artifact from its deploy directory.
- For bulk rewrites of nested declarations, use syntax-aware tools or uniquely anchored exact replacements; leave ambiguous matches unchanged.
