---
name: code-style
description: Before writing, modifying, refactoring, fixing, testing, or reviewing code, or designing or evaluating code architecture, contracts, or ownership boundaries, load this skill. It defines the required structure, style, and review rules for architecture decisions, implementation, and read-only or authorized fix-up reviews.
---

# Code Style

Prefer the simplest readable structure and final code that satisfy actual requirements, not the fewest lines or smallest diff.

## Modes and authority

- Design and implementation: resolve responsibilities, contracts, and lifetimes as part of coding; compare meaningful alternatives only for structural decisions. A design-only request does not authorize implementation.
- Review: inspect and report only; no fixes, dependency changes, or configuration changes.
- Review and fix: implement verified improvements within the authorized scope, then validate them.

Apply rules as written, including their conditions and exceptions; `prefer` lists the required choice order. Domain rules override general ones where they say so. Within the affected execution path or inspected scope, rewrite every violation in files authorized for editing, even where existing code follows a different convention. Report required rewrites elsewhere in that scope and in read-only reviews. Do not hunt for unrelated violations.

Investigate repository-answerable facts yourself. Ask the user about material product uncertainty instead of inventing requirements; choose reversible local technical details from evidence.

## Workflow

1. Establish scope and mode. Read affected code, callers, tests, manifests, installed versions, governing instructions, and decision records when present (`docs/adr/`, `docs/decisions/`, PRDs/specs, `CONTEXT.md`, `DESIGN.md`, `PRODUCT.md`). Preserve unrelated user changes and the Git staging state.
2. Read the matching references below. For review or review-and-fix tasks, also read [Review](review.md).
3. Trace relevant behavior, dependencies, data flow, failures, and resource ownership. Reuse suitable existing structure; add abstractions only for current responsibilities, contracts, or consumers.
4. Implement authorized changes or verify review candidates. Preserve security, accessibility, compatibility, data integrity, required error behavior, cancellation, cleanup, side-effect ordering, transactions, and performance constraints.
5. Derive commands and tool versions from repository configuration and its declared development environment. Run cheap checks (build, typecheck, lint, targeted unit tests) before heavier integration or end-to-end checks, proportional to risk. Inspect the final diff, including blank-line rules; distinguish existing failures from regressions.
6. Report checks run and skipped, unresolved risks, and scope limits. Static inspection is not runtime, browser, performance, or security verification.

## Changing code

- Fix a shared cause when callers share the same contract rather than adding caller-specific patches.
- When two fixes built on the same premise fail the same check, stop and state the premise in one sentence. Remove the assumption or the code enforcing it before another attempt on that premise.
- Do not let the existing implementation bound a rewrite: check the dependency's API for the most direct call (for example one that accepts a path instead of a precompiled object), drop intermediate steps it makes unnecessary, and verify with a probe.
- Before adding structure, subtract: remove code the change makes unnecessary and recheck whether the addition is still needed.
- Add branches, options, flags, generics, registries, extension points, helpers, abstractions, or dependencies only for a current requirement or existing consumer; replace unused flexibility with direct code. Check whether APIs already handle absent resources before adding filesystem prechecks or environment guards. Do not add scripts, config files, fixtures, test servers, or helper commands for convenience, and delete configuration that restates tool defaults.
- Add comments only when permitted and when code cannot explain a constraint or decision; do not narrate visible behavior.

## Readability and composition

- Keep operations in execution order. Use early returns to reduce nesting without changing cleanup or side-effect ordering. Do not replace simple conditionals with dispatch frameworks or callback machinery.
- Name values and operations for their business meaning. Split expressions mixing distinct steps; introduce intermediate values when their names explain intent or data flow.
- Extract a helper only for substantial reuse or complex logic that obscures the caller. Inline trivial forwarding helpers, thin wrappers around one library call, and short single-caller steps that read clearly in place; repeat a few lines shared by two callers rather than extracting them. A function used by one caller stays in that caller's module.
- Extract a compound condition into a named predicate (a type guard when it narrows) only when non-trivial or reused.
- Define distinct named functions for distinct business workflows. Select the workflow at the entry boundary and compose coherent steps in order; do not merge similar workflows into one parameter-, flag-, option-, or callback-switched function. Similar structure does not establish a shared contract; before deduplicating, compare contracts, failure semantics, and side effects, and extract only steps that genuinely share one. Deduplicate to lower cyclomatic complexity, not line count: never merge paths in a way that adds a branch, at the entry or mid-flow. When flows diverge in the middle, extract the shared start and end only if they share one contract and each spans more than a few lines. Keep the divergent steps in place.
- Keep parameters concrete. Avoid unnecessary generics, nested function types, and option bags that hide the operation.
- Framework handlers, subscriptions, lifecycle callbacks, and established library callback contracts are fine; avoid application-defined callback wrappers that scatter business logic.
- Keep functions flat at module top level and pass dependencies as parameters; do not define workflow closures inside factories, plugin bodies, or other functions. A factory body only creates and wires dependencies. (Effect service methods defined inside their Layer are an explicit exception; see effect.md.)
- Keep a module to its own responsibility. Declarations it does not own (unrelated global configuration, type augmentations) go in a dedicated module. A general-purpose helper must not silently depend on particular DOM fields, object layouts, or caller sequencing.
- For genuinely large modules and capability boundaries, use a mature DI mechanism already suited to the stack; do not invent one.
- Avoid conversions and copies when consumers can use the original representation without violating ownership. Do not trade meaningful names or visible control flow for compactness.

## Correctness and failures

- Handle empty and boundary cases, invalid transitions, errors, async ordering, obsolete async results, and concurrent updates according to the actual contract. Make cancellation, cleanup, transaction boundaries, and resource growth explicit where relevant.
- The baseline is that stored data never becomes wrong and normal operation keeps working. For a rare corner case (an unlikely interleaving, a delete during a long task, an exotic input) that cannot break that baseline, accept a harmless outcome (a no-op write, a failed run, a log line) instead of adding detection, ownership checks, retries, recovery paths, or extra state. This matters most early in a project: in first designs and milestones, build the main path and data integrity, and note accepted corner-case outcomes in one line.
- Keep a transaction around a single statement when a later step depends on its committed result, such as publishing an in-memory snapshot after `UPDATE … RETURNING`: a read cancelled after execution can still commit the write.
- Under a supervisor or restart policy, surface the error and exit immediately on unrecoverable errors or persistent failure of a required dependency, including the app's own database. Allow at most one bounded retry for a transient error in that database marked retryable by the driver (serialization failure, deadlock, dropped connection). Never use catch-alls, silent fallbacks, or endless retries. Keep expected failures non-fatal (external services, user input, shutdown cancellation). Retry external services only when required, safe to replay, and within a bounded budget.
- Validate untrusted input at its entry boundary. Do not repeat already enforced guarantees or use unchecked casts as validation; keep domain checks whose invariants differ from transport validation. Remove a defensive check only after proving it enforces no distinct invariant or required compatibility behavior on any entry path. Keep integrity checks at decode and protocol boundaries whose absence turns a failure into a silent zero-value success (a wrong message kind decoding into an empty reply, a missing row into an empty entity); a trusted peer excuses adversarial validation, not failure detection.
- Do not add limits or defensive policies (length or size caps, batch or page-size maxima, timeouts, retry or concurrency bounds, address or redirect policies) unless a stated requirement, a security boundary the feature depends on, or a measured problem calls for one; plausibility is not enough. Bounding untrusted network input against resource exhaustion is a security boundary. Remove an unjustified existing limit, with the code and tests that exist only for it, when the user asks or evidence shows required guarantees hold; otherwise preserve it. Always keep authentication, authorization, and output sanitizing.
- When a change touches persisted state, session or transcript storage, wire messages, or configuration schemas, older records or payloads missing new fields must still load or migrate safely. Identify the affected consumers of any public or runtime contract change.
- Measure before claiming a runtime performance impact; otherwise argue from workload or algorithmic cost (repeated I/O, hot-path work, unbounded growth).

## Security

- Enforce authentication and authorization at trusted boundaries, including ownership or tenant checks on object access by ID. Do not assign request data wholesale into persistence models.
- Use safe APIs for queries, commands, paths, markup, and logs. Keep secrets, stack traces, internal error details, and personal data out of client responses, logs, error messages, and generated or committed configuration. Use placeholders for real domains, hostnames, registration numbers, and real data in committed or published code; keep real values in local configuration.
- In SQL, bind every value as a parameter, including internal or numeric ones such as `LIMIT`; interpolate only constant fragments such as fixed clauses and column names. Interpolating a value without a specific stated reason is a violation even without an exploit path.
- For HTTP surfaces, check credentialed CORS with broad origins, auth cookies missing `HttpOnly`/`Secure`/`SameSite`, cookie-authenticated state-changing routes without CSRF protection, missing CSP on sensitive browser surfaces, and debug or verbose modes in production configuration.

## Dependencies

- Prefer language/platform built-ins, then suitable existing project dependencies, then a justified trusted new dependency, and custom infrastructure only when those cannot safely meet the requirement or cost more overall (maintenance, supply chain, runtime, deployment, not just source lines). Fewer source lines alone do not justify a new dependency.
- For authorized installation or upgrades, choose the newest compatible release; a local edit does not authorize upgrades. Check version-matched documentation for unfamiliar or version-sensitive APIs.
- Reference GitHub Actions by release tag (`actions/checkout@v7.0.1`), not by commit SHA with a version comment, unless the project requires SHA pinning.

## Mandatory blank-line rules

These override repository formatting defaults and other formatting preferences; higher-priority instructions and language syntax still apply. Fix only noncompliant formatting in the affected scope; leave compliant files and global formatter configuration unchanged, and report formatter conflicts rather than dropping these rules.

- Separate top-level declarations with one blank line, and leave one blank line after a complete control-flow block when another statement follows in the same enclosing block.
- Keep connected `else`, `catch`, and `finally` attached, and leave no blank line before the enclosing closing brace.
- Leave one blank line before a noninitial `return` in the same block; keep related branches, handlers, and continuations together.
- Use explicit block bodies where repository convention requires them; follow repository conventions for other formatting choices.

## References

A Solid form needs web-platform and solidjs, plus typescript, and testing when behavior or tests change.

- [architecture.md](architecture.md): changing or evaluating a responsibility, contract (including dependency direction), representation, or lifecycle/ownership boundary.
- [simplification.md](simplification.md): requests to simplify or clean up existing code (including tests or defensive checks), or evaluating dead-code, deletion, or deduplication candidates.
- [testing.md](testing.md): writing, changing, or reviewing observable behavior, tests, coverage, fakes, or behavior-preserving refactors and migrations.
- [scheduling.md](scheduling.md): designing or changing recurring scheduled work or durable background jobs.
- [go.md](go.md): Go source, tests, modules, or tooling.
- [typescript.md](typescript.md): TS/TSX or JavaScript governed by TypeScript tooling.
- [effect.md](effect.md): code or tests using `effect`.
- [web-platform.md](web-platform.md): HTML, CSS, DOM, forms, browser behavior, accessibility, or browser verification.
- [solidjs.md](solidjs.md): Solid 2.0 components, reactivity, lifecycle, or framework data flow.
- [tailwindcss.md](tailwindcss.md): Tailwind utilities, responsive variants, or configuration; daisyUI components, themes, or adoption.

Done when authorized changes meet the applicable rules and relevant checks support them, or review findings pass the evidence gate in [Review](review.md).
