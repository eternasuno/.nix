# Testing Code Smells

Compare behavior, boundaries, cases, and regression risks, not test counts or superficial similarity.

- **Missing behavioral coverage:** identify a changed contract or concrete regression path not exercised by existing tests. Add the smallest case reaching that boundary rather than speculative exhaustive cases.
- **Assertions that pass when behavior breaks:** verify returned, persisted, or emitted results and required failures or interactions. Configuration or registration assertions do not prove an integration executes correctly. Fallback reads such as `rows[0]?.field ?? none` and "some item declares X" searches pass on empty or misassigned results. Exact generated ids or tokens tie a test to generator internals; assert the guarantees of their contract, such as uniqueness, and order only where the generator promises it.
- **Guard tests covered by another guard:** for each staleness or precondition check, confirm its test changes only that condition; scenarios that also bump a second revision, generation, or flag stay green when the check is deleted.
- **Implementation-detail coupling:** check whether tests force private exports, production interfaces, or services solely for mocking. Exercise the smallest existing public boundary that covers the contract.
- **Redundant cases or dependency-internal tests:** establish equivalent contract, boundary, and failure coverage before removing or merging. Preserve distinct regression cases and project-owned integration behavior. Tests of constants, of limits the code does not have, or of a rule the owning layer's test already asserts are redundant.
- **Drifting test doubles:** check that every in-memory double of a repository port runs the same contract suite as the real store; a double exercised only through its consumers can drift from the port.
- **Overbuilt setup:** compare local setup and simple fakes with shared infrastructure. Share only actual repeated complexity; do not introduce public production abstractions for tests.
- **Cross-test state leakage:** trace mutable fake state, directories, environment, and process-wide state under concurrent execution. Keep state local or isolate it; use subprocesses when distinct process state is required, preserving cleanup and diagnostics.
- **Uncontrolled external dependencies:** ensure real network or database usage belongs to explicit integration tests with controlled dependencies and resource cleanup.
- **Incorrect async or failure assertions:** await actual work and distinguish expected failures, defects, cancellation, ordering, and cleanup when their observable semantics differ. Do not assert incidental ordering or internal calls without a contractual reason.
- **Weakened or bypassed checks:** check whether a change deletes, skips, or loosens existing tests, assertions, or linter/typecheck rules to force a passing result without an intentional contract change.
- **Flaky test masking:** check for arbitrary sleeps, retry-until-pass loops, or unexplained skips hiding timing, ordering, or state-isolation defects instead of fixing the root cause.
- **Missing property or differential coverage:** check codecs, parsers, normalizers, idempotent operations, and behavior-preserving rewrites or migrations that rely only on a few hand-picked examples instead of property-based invariants or old-vs-new differential comparisons.
