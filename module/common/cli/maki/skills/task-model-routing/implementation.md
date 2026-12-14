# Implementation

## Before dispatch

- Include current code excerpts marked `path:line`. Settle decisions affecting contracts, behavior, or cross-file consistency, including edge cases and error handling. For routine details cite a convention ("same as `<example>`").
- Check each invariant (pins, ordering, retention, error handling) against relevant tests and callers. Resolve conflicts in the order. If material design decisions remain, investigate with Research as needed or split further.
- Keep tests, verification scripts, and lint/typecheck configs read-only unless the order explicitly lists them for modification.
- For each deletion, give evidence (callers traced, spec rule checked). Skip items whose evidence fails. Delete with plain `rm`. Forbid writers from touching the Git index or history (`git add`, `git rm`, commit, stash, reset, checkout).
- Order verification from cheap static checks (build, typecheck, lint) through targeted unit tests to integration/E2E checks.

## Acceptance and recovery

- Compare changes against the baseline and allowed files. Separate pre-existing, user-owned, and concurrent changes. Investigate uncertain attribution without overwriting work. Fail task-owned out-of-scope edits and unreported deviations. Judge reported deviations against intent and scope.
- Read the diff against intent and verify claims against the tree. Inspect changed test assertions. Reject weakened checks and assertions that pass with broken behavior.
- Run the order's checks on return and full checks on the final integrated tree after all writers finish. Reuse equivalent verification only if the tree is unchanged since that run. Tests against an old implementation cannot validate a migration.
- Fix small failures directly. Otherwise dispatch a new `Implementation` task with error or diff context. After two failed fix-up rounds on one task, revise the order or plan, or report the blocker.
- For stuck, interrupted, or lost writers, confirm the original task ended or stop it. Inspect partial edits and run its verification before reassigning ownership. Continue from existing changes.
