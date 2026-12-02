# Testing

Applies to writing, modifying, or reviewing tests, test boundaries, and behavior-preserving refactors or migrations. Browser verification details live in [web-platform.md](web-platform.md).

## Test-first

- When changing observable behavior and an honest test is practical, write the failing test first, confirm it fails for the expected reason, then make the smallest change that passes. Start the next case only after the current one passes.
- When a regression test is written after its fix, temporarily revert only the fix, confirm the test fails, then restore the source byte-identically. If it still passes, find what masks the scenario (automatic follow-up writes, refreshes, retries, reloads) and assert that interaction too, or reshape the scenario so only the fix keeps it green.
- If an honest test is impractical, do not write a misleading one; state the behavior as unverified.
- Do not weaken, skip, or delete existing assertions, tests, or lint/typecheck rules to make a change pass unless the contract intentionally changed.

## Coverage and assertions

- Test observable behavior through the smallest public boundary that exercises the contract. Do not expose private details, production interfaces, or services solely for tests or mocking.
- Before adding a case, name the behavior or regression risk existing coverage misses; add the smallest case reaching it. Before removing or merging cases, compare contracts, boundaries, and failure paths; similar code or test count does not establish redundancy.
- Await the actual work under test, and distinguish expected failures from defects and cancellation where their observable semantics differ.
- Assert returned, persisted, or emitted results and contractually required failures or interactions. Assert ordering, cancellation, cleanup, and internal calls only where they are part of the contract. For generated ids and tokens, assert their contract (uniqueness; order only if promised), never exact values.
- Reject assertions that pass when behavior is broken. An assertion through optional chaining or a fallback (`rows[0]?.field ?? none`) passes on empty results: assert count and identity first. For a table of expectations over many items, assert each item's own set exactly, not that each expected entry exists somewhere.
- A test for a guard ("discard if X changed", "skip unless Y") must fail when only that guard is removed; change only the guarded condition, since a second changed flag or revision lets another guard pass the test.
- For a race whose contract names the winner ("last answer wins"), drive each request with a controllable deferred and test every completion order, including all-success orders.
- Do not test dependency internals, language/framework guarantees, constants, or limits the code does not have; assert each rule at the layer that owns it, not again above.
- Query-plan and performance checks run the statements the code actually emits, through the production statement builder, with representative bound values.
- Integration tests exercise the actual integration boundary, not registration or configuration alone, with the execution context and resource ownership that boundary requires; real networks or databases are controlled by the test and cleaned up.
- Give each repository or storage port one contract suite run by every implementation, including in-memory doubles, so doubles cannot drift.
- Use property-based tests for round-trip encoding/parsing, invariants, idempotency, and equivalence against a simpler reference.

## Setup and isolation

- Prefer local setup and simple fakes at existing dependency boundaries; share test infrastructure only for actual repeated complexity, never through new public production abstractions.
- Keep mutable fake state local to each test. Isolate directories, environment variables, and process-wide state in concurrent tests; use subprocesses when distinct process state is required, preserving cleanup and diagnostics.
- Unit tests are environment-independent: no disk, network, sockets, external services, or real time. Fake side effects at the boundary the code already injects (clock and IDs, the HTTP client's transport instead of a test server, an in-memory database instead of a file, module mocks of frontend request functions) and embed fixtures at build time. Without such a boundary, add the smallest injection point (a constructor field, an in-memory open function), not a new interface. Do not wrap a well-implemented library call (UUID generation, JSON encoding) just to make its output deterministic; call it directly and do not assert generated values unless the test genuinely needs them.
- Behavior that exists only on disk or in real time (file locks, permissions, SQLite WAL or multi-connection pool behavior, wall-clock limits) stays out of unit tests; test it only in a separate integration suite when the user asks.
- Never mask flakiness with sleeps, retry-until-pass loops, or skips. Fix the root cause (race, shared state, uncontrolled clock or dependency); if that is out of scope and removal is authorized, delete the test and record the reason and unverified risk.

## End-to-end

For user-facing flows, cross-layer integrations, or startup/configuration changes, verify the running system end to end (local service, API harness, simulator, or browser), structured as Gherkin (`Given`/`When`/`Then`) flows with observable outcomes and diagnostics captured on failure.

## Refactoring and migration

- Pin current observable behavior with tests, change structure without changing behavior, re-run the pinned tests, and report behavior unchanged.
- For rewrites or migrations that must match an existing system, run differential tests of old and new on the same representative or generated inputs, normalizing only irrelevant differences and listing approved behavioral changes.
- Tests passing against the old implementation do not validate a pending migration. If no honest test can pin the behavior, report the change as unverified rather than claiming equivalence.
