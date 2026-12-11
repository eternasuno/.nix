---
name: task-model-routing
description: Load this skill before every `task` tool call, and before the first file edit of any change that will touch more than one file or take several steps (including when continuing a plan already discussed or just approved), and before exploratory work, because such work is delegated to subagents rather than done in the main agent. The exact `model`, `thinking`, and `subagent_type` values for each subagent role are listed only here, so do not set `model_tier` or pick a model yourself.
---

# Task model routing

Delegate by default. The main agent owns user interaction, requirements, architecture, key tradeoffs, planning, UI and interaction design, decomposition, integration, and final acceptance. It writes plans and designs itself; there are no planning or design subagents.

## When to delegate

Act in the main agent only when the work is trivial: the target files are already known, it needs at most about three reads or searches, and any edit is small and confined to one file, such as a fix after failed verification or a follow-up tweak whose context is already loaded. When unsure, delegate.

Everything else goes to subagents:

- Exploration needing more than a few reads or searches, or covering more than one aspect → parallel `Research` tasks.
- Changes spanning more than one file or more than a small self-contained edit → `Implementation` tasks after the plan is settled.
- After multi-file code changes, and always for security-sensitive, migration, or public-contract changes → `Independent review` before declaring completion.

Decide the split before the first edit, not after the work is half done. Shared pieces (new primitives, copy keys, icons, tokens, wiring files such as `main.go`, config, or barrel exports) are not a reason to keep the whole change: the main agent creates them first or assigns them to one writer, then delegates the rest.

## Subagent roles

Set the `task` tool's `model`, `thinking`, and `subagent_type` exactly as listed. Roles are not tool-access types. Keep every task to one narrow concern that finishes in a short tool loop well within the 100k context window; a small file count alone does not make a task appropriately bounded.

- **Research**
  - Model: `magpie-responses/codex/gpt-6.1-terra`
  - Thinking: `medium` to locate code, conventions, or documentation; `high` for bug root-cause investigation or tracing behavior across several files.
  - subagent_type: `research`
  - One question per task: one execution-path slice, one bug root cause, one external API lookup, or one module's conventions. Split broad investigations by module, layer, or question instead of reading through the code yourself or dispatching one broad task.
  - Give starting paths, known symbols or search terms, and out-of-scope areas. Require narrowing with `glob`/`grep`/`index` and reading only relevant line slices, and stopping to return mapped entry points if the scope expands across subsystems.
  - Read-only: return objective facts, file/line evidence, constraints, and explicit unknowns; no solutions, architecture, or plans.

- **Independent review**
  - Model: `magpie-responses/codex/gpt-6.2-astra`
  - Thinking: `medium`
  - subagent_type: `research`
  - Audit a plan, implemented code changes, or a bounded design, contract, or security concern.
  - Return findings with severity, rationale, file/line or source evidence, and suggested corrections. Never modify code.

- **Implementation**
  - Model: `magpie-responses/codex/gpt-6.2-sol`
  - Thinking: `medium`; `high` for complex tasks.
  - subagent_type: `general`
  - One small, precisely specified unit in one or a few files: feature work, refactoring, test authoring, or configuration/script edits. Keep feature code, test suites, and bulk lint/type/refactor fixes in separate tasks.
  - Follow the work order's contracts and design; report missing decisions or scope expansion rather than redesigning. Return changed paths, verification results, and remaining risks, backing claims with tool results from this task, labeling inferences, and stating failed or skipped verification plainly.

## Work orders

Subagents execute; they do not plan. Each task starts fresh, so settle the approach in the main agent and write a small, detailed work order with only the relevant context:

- the intent in one or two sentences, so the subagent can judge details that do not match;
- exact files and symbols, with current code excerpts marked `path:line` for implementation tasks;
- every decision the writer would otherwise make itself (edge cases, error handling, naming, which existing convention to follow), settled either as "same as `<existing example>`" or spelled out case by case; writers take contract wording literally, so loose absolutes (e.g. "exactly one argument") become checks stricter than the surrounding code;
- ordered concrete steps, or narrow questions with search scope for research;
- constraints and non-goals, including related-looking files that must not be touched and why; unless the task is about tests, treat existing tests, linter/typecheck configs, and verification scripts as read-only; forbid unrequested compatibility shims, fallbacks, or legacy-data adoption code, so the writer reports such a need instead of adding it; writers never touch the Git index or history (no `git add`, `git rm`, commit, stash, reset, or checkout) and delete files with plain `rm`;
- for deletions, the evidence for each item (callers traced, spec rule checked), letting the writer skip items whose evidence does not hold;
- acceptance checks with expected results, ordered from cheap static checks (build, typecheck, lint) to targeted unit tests to heavier integration/E2E checks, and the return format;
- stop-and-report conditions: missing inputs, code not matching the excerpts, needing files outside scope, a key assumption proving false, verification still failing after one in-scope fix attempt, permission failures, user-owned changes conflicting, plus task-specific risks.

If a subagent could not finish from the work order and the repository alone without making material design decisions, investigate (with Research tasks when needed) or split further first. Before dispatch, check every invariant the order imposes (pins, ordering, retention, error handling) against the existing tests and callers that exercise it; settle conflicts in the order instead of letting the subagent discover them as a stop condition. Long work orders may be written to a scratch file and passed by path; `task` is not callable from `code_execution`.

## Dispatch

- Dispatch every subagent with `background: true`; a silent foreground call can be killed at the tool timeout without a failure notice. When a result does not arrive, check whether the task is still running, and re-dispatch a lost task rather than skipping its step.
- Dispatch independent tasks together in one batch; dispatch dependent tasks in order, feeding earlier results forward. Cap each task's report length in its work order (a findings table, no code dumps): a large batch's combined result can overflow into storage the main agent cannot read, and only some tasks also arrive as separate messages.
- Concurrent writers get disjoint file ownership. Before dispatch, the main agent sets up files every writer would touch (workspace manifests, package skeletons, lint or import-boundary config, dependency installation, lockfile). When writers depend on each other's modules, write the binding interface (owners, exported names and signatures, import rules) to a file and create typed stubs each owner replaces. Tell writers that builds and tests may fail transiently in packages they do not own and to run and report only their own. When writers share one Go package, another owner's stale test file blocks every test in it; have them verify with `go test -overlay` mapping the other owner's test files to empty, rather than editing those files.
- Do not edit files owned by a running writer.
- Review only stable working-tree states with no active writer on the inspected files, after cheap local checks pass. On follow-up rounds, pass prior findings, failure context, and the fix diff. Resolve blocking findings on a plan before dispatching writers that rely on it, and on code before completion. When a follow-up plan review again finds blockers in the same area, stop adding rules to the current approach: identify the representation or model causing them and revise the plan around a simpler one, then review that.

## Acceptance

- Record the relevant working-tree state before dispatch. On return, re-run the work order's verification; compare changes with the allowed files, separating pre-existing, user-owned, and concurrent-task changes, failing task-owned out-of-scope edits, and investigating uncertain attribution without overwriting work; read the diff against the intent; and read what new or changed tests assert, rejecting assertions that pass when behavior is broken or edits that weaken existing checks. Judge reported deviations by intent and scope; treat unreported deviations as failures. Verify claims against the tree, not the report.
- Once all writers return, re-run the full checks against the final integrated implementation; tests passing against the old implementation do not validate a pending migration.
- Fix small failures directly; otherwise dispatch a new `Implementation` task with the error or diff context. After two unsuccessful fix-up rounds on the same task, revise the work order or plan, or report the blocker.
- When a task is stopped, interrupted, or stuck, inspect its partial edits and run its verification before re-dispatching; continue from its changes instead of overwriting them.
- Never restore dirty files from HEAD to recover a failed edit; report the conflict and preserve current work.
- Stop servers or processes a task started by port or PID (`ss -ltnp`); `pkill -f` patterns can miss relative-path binaries or kill the shell itself.
- Report failed or incomplete tasks instead of counting them complete.

Done when the work is complete within the authorized scope, every delegated task has a checked outcome, integration conflicts are resolved or disclosed, and acceptance and remaining uncertainty are stated.
