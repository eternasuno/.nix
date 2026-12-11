# General

Applies to all code. Implement required behavior, not hypothetical flexibility.

## Changing code

- Read implementation, callers, and tests before changing behavior. Fix a shared cause when callers share the same contract rather than adding caller-specific patches.
- When two fixes built on the same premise fail the same check, stop and state the premise in one sentence. Remove the assumption or the code enforcing it before another attempt on that premise.
- Do not let the existing implementation bound a rewrite: check the dependency's API for the most direct call (for example one that accepts a path instead of a precompiled object), drop intermediate steps it makes unnecessary, and verify with a probe.
- Before adding structure, subtract: remove code the change makes unnecessary and recheck whether the addition is still needed.
- Add branches, options, flags, generics, registries, extension points, helpers, abstractions, or dependencies only for a current requirement or existing consumer; replace unused flexibility with direct code. Check whether APIs already handle absent resources before adding filesystem prechecks or environment guards. Do not add scripts, config files, fixtures, test servers, or helper commands for convenience, and delete configuration that restates tool defaults.
- Add comments only when permitted and when code cannot explain a constraint or decision; do not narrate visible behavior.

## Readability and composition

- Keep operations in execution order. Use early returns to reduce nesting without changing cleanup or side-effect ordering. Do not replace simple conditionals with dispatch frameworks or callback machinery.
- Name values and operations for their business meaning. Split expressions mixing distinct steps; introduce intermediate values when their names explain intent or data flow.
- Extract a helper only for substantial reuse or complex logic that obscures the caller. Inline trivial forwarding helpers, thin wrappers around one library call, and short single-caller steps that read clearly in place; repeat a few lines shared by two callers rather than extracting them. A function used by one caller stays in that caller's module.
- Extract a compound multi-clause condition into a named predicate (a type guard when it narrows) instead of an inline `||`/`&&` chain.
- Define distinct named functions for distinct business workflows. Select the workflow at the entry boundary and compose coherent steps in order; do not merge similar workflows into one parameter-, flag-, option-, or callback-switched function. Similar structure does not establish a shared contract; before deduplicating, compare contracts, failure semantics, and side effects, and extract only steps that genuinely share one. Deduplicate to lower cyclomatic complexity, not line count: never merge paths in a way that adds a branch, at the entry or mid-flow. When two flows share their beginning and end but diverge in the middle (`a → b → c` and `a → d → c`), extract `a` and `c` and keep `b` and `d` in place in each flow.
- Keep parameters concrete. Avoid unnecessary generics, nested function types, and option bags that hide the operation.
- Framework handlers, subscriptions, lifecycle callbacks, and established library callback contracts are fine; avoid application-defined callback wrappers that scatter business logic.
- Keep functions flat at module top level and pass dependencies as parameters; do not define workflow closures inside factories, plugin bodies, or other functions. A factory body only creates and wires dependencies. (Effect service methods defined inside their Layer are an explicit exception; see effect.md.)
- Keep a module to its own responsibility. Declarations it does not own (unrelated global configuration, type augmentations) go in a dedicated module. A general-purpose helper must not silently depend on particular DOM fields, object layouts, or caller sequencing.
- For genuinely large modules and capability boundaries, use a mature DI mechanism already suited to the stack; do not invent one.
- Avoid conversions and copies when consumers can use the original representation without violating ownership. Do not trade meaningful names or visible control flow for compactness.

## Correctness and failures

- Handle empty and boundary cases, invalid transitions, errors, async ordering, obsolete async results, and concurrent updates according to the actual contract. Make cancellation, cleanup, transaction boundaries, and resource growth explicit where relevant.
- Spend effort in proportion to impact. The baseline is that stored data never becomes wrong and normal operation keeps working. For a rare corner case (an unlikely interleaving, a delete during a long task, an exotic input) that cannot break that baseline, accept a harmless outcome (a no-op write, a failed run, a log line) instead of adding detection, ownership checks, retries, recovery paths, or extra state. This matters most early in a project: in first designs and milestones, build the main path and data integrity, and note accepted corner-case outcomes in one line.
- Keep a transaction around a single statement when a later step depends on its committed result, such as publishing an in-memory snapshot after `UPDATE … RETURNING`: a read cancelled after execution can still commit the write.
- Fail fast on unexpected or unrecoverable errors (broken invariants, persistent failure of a required dependency such as the app's own database) when the process runs under a supervisor or restart policy: surface and exit rather than recover with catch-alls, silent fallbacks, or endless retry. Expected failures stay non-fatal: external services, user input, shutdown cancellation. Never retry or work around failures of the app's own database: log and exit, and let an operator fix the cause. Retry external services only when a requirement calls for it, within a bounded budget.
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
- In review, run the ecosystem's audit command read-only and prioritize critical/high advisories reachable from runtime or build paths; report lower-rated ones only when project-specific impact warrants it. Also report costly lag (end of life, security-fix cutoff, ecosystem incompatibility), deprecated APIs with announced removal, unmaintained dependencies on critical paths, duplicate dependencies for one job, and manifest/lockfile drift, with each migration's blast radius.

## Mandatory blank-line rules

These override repository formatting defaults and other formatting preferences; higher-priority instructions and language syntax still apply. Fix only noncompliant formatting in the affected scope; leave compliant files and global formatter configuration unchanged, and report formatter conflicts rather than dropping these rules.

- Separate top-level declarations with one blank line, and leave one blank line after a complete control-flow block when another statement follows in the same enclosing block.
- Keep connected `else`, `catch`, and `finally` attached, and leave no blank line before the enclosing closing brace.
- Leave one blank line before a noninitial `return` in the same block; keep related branches, handlers, and continuations together.
- Use explicit block bodies where repository convention requires them; follow repository conventions for other formatting choices.
