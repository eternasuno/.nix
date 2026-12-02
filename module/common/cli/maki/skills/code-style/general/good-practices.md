# General Good Practices

Apply to all code. Implement required behavior, not hypothetical flexibility.

## Implementation

- Read implementation, callers, and tests before changing behavior. Fix a shared cause when callers share the same contract rather than adding caller-specific patches.
- When two fixes built on the same premise fail the same check, stop and state the premise in one sentence. Remove the assumption or the code enforcing it before attempting another fix on that premise.
- Add branches, options, helpers, abstractions, or dependencies only for a current requirement or existing consumer. Before adding structure, subtract: remove code the change makes unnecessary and recheck whether the addition is still needed. Check whether APIs already handle absent resources before adding filesystem prechecks or environment guards; unsupported hypothetical deployment states do not justify branches.
- Keep operations in execution order. Use early returns to reduce nesting without changing cleanup or side-effect ordering. Do not replace simple conditionals with dispatch frameworks or callback machinery.
- Name values and operations for their business meaning. Split expressions mixing distinct steps; introduce intermediate values when their names explain intent or data flow.
- Extract helpers for substantial reuse or complex logic obscuring the caller. Inline trivial forwarding helpers, thin wrappers around a single library call, and short single-caller steps that read clearly in place; repeat a few lines shared by two callers rather than extracting them. Keep a function that only one caller uses in the caller's module instead of a module or entry point of its own.
- Extract a compound multi-clause condition into a named predicate (a type guard when it narrows) instead of an inline chain of `||`/`&&` checks.
- Do not let the existing implementation bound a rewrite: check the dependency's API for the most direct call (for example, one that accepts a path instead of a precompiled object) and drop intermediate steps it makes unnecessary, verifying the behavior with a probe.
- Avoid conversions and copies when consumers can use the original representation without violating ownership. Do not trade meaningful names or visible control flow for compactness.
- Validate untrusted input at its entry boundary. Do not repeat enforced guarantees or use unchecked casts as validation. Preserve domain-specific checks when their invariants differ from transport validation.
- Fail fast on unexpected or unrecoverable errors (broken invariants, persistent failure of a required dependency such as the app's own database) when the process runs under a supervisor or restart policy: surface and exit rather than recover with `recover()`-style catch-alls, silent fallbacks, or endless retry. Expected failures stay non-fatal: external services, user input, and shutdown cancellation. Retry only within a bounded budget, and unless the project states otherwise.
- Handle empty and boundary cases, errors, async ordering, and concurrent updates according to the actual contract. Make cancellation, cleanup, transaction boundaries, and resource growth explicit where relevant.
- Do not add limits or defensive policies that no requirement or observed runtime problem calls for: length or size caps, batch or page-size maxima, timeouts, retry or concurrency bounds, address or redirect policies. A stated requirement, a security boundary the feature depends on (authentication, authorization, sanitizing untrusted output), or a measured problem justifies one; plausibility alone does not.
- Enforce authentication and authorization at trusted boundaries. Use safe APIs for queries, commands, paths, and output contexts; protect secrets and sensitive data in logs, configuration, and errors.
- In SQL, bind every value as a parameter, including internal or numeric ones such as `LIMIT`; interpolate only constant fragments such as fixed clauses and column names, and inline a value only for a specific stated reason.
- Prefer language/platform built-ins, then suitable existing dependencies, then justified trusted new dependencies, and custom infrastructure only when those alternatives cannot safely satisfy the requirement or cost more overall. Include maintenance, supply-chain, runtime, and deployment costs, not just source lines.
- Check existing dependencies before adding one. For authorized installation or upgrades, choose the newest compatible release; a local edit does not authorize upgrades. Check version-matched documentation for unfamiliar or version-sensitive APIs. Reference GitHub Actions by release tag (`actions/checkout@v7.0.1`), not by commit SHA with a version comment, unless the project requires SHA pinning.
- Add comments only when permitted and when code cannot explain a constraint or decision; do not narrate visible behavior.

## Function composition

- Define distinct named functions for distinct business workflows. Select the workflow at the entry boundary and compose coherent steps in execution order rather than scattering mode checks throughout it.
- Do not consolidate similar workflows into a giant parameter-, flag-, option-, or callback-switched function. Similar structure does not establish a shared contract; extract only steps that genuinely share one.
- Keep parameters concrete and simple. Avoid unnecessary generics, nested function types, and option bags that hide the operation. Preserve meaningful validation and standard library contracts.
- Framework handlers, subscriptions, lifecycle callbacks, and established library callback contracts are appropriate. Avoid application-defined callback workflow wrappers that scatter business logic.
- For genuinely large modules and capability boundaries, prefer mature DI mechanisms already appropriate to the stack. Do not invent a DI framework.
- Keep structure-specific assumptions in their owning module; a general-purpose helper must not silently depend on particular DOM fields, object layouts, or caller sequencing.
- Keep functions flat at module top level. Pass dependencies as parameters instead of defining workflow closures inside factories, plugin bodies, or other functions; a factory body only creates and wires dependencies.
- Keep a module to its own responsibility; declarations it does not own (such as unrelated global configuration or type augmentations) belong in a dedicated module.

## Mandatory blank-line rules

These rules override repository formatting defaults and other formatting preferences in this skill; higher-priority governing instructions and language syntax still apply. Do not touch compliant files or global formatter configuration merely to enforce them; report formatter conflicts rather than dropping these rules.

- Separate top-level declarations with one blank line, and leave one blank line after a complete control-flow block when another statement follows in the same enclosing block.
- Keep connected `else`, `catch`, and `finally` attached, and leave no blank line before the enclosing closing brace.
- Leave one blank line before a noninitial `return` in the same block; keep related branches, handlers, and continuations together.
- Use explicit block bodies where repository convention requires them; follow repository conventions for other formatting choices.
