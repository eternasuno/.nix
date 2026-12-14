---
name: task-model-routing
description: Main agent only. Load before every `task` call, nontrivial exploration, multi-file or multi-step edits, and any security-sensitive, migration, or public-contract change. Use the required model/thinking/subagent_type per role. Do not set `model_tier` or pick a model.
---

# Task model routing

Main agent only. Subagents do not load or apply this skill. They investigate within scope themselves and never dispatch subagents.

## When to delegate

The main agent handles user interaction, requirements, architecture, key tradeoffs, planning, UI and interaction design, decomposition, shared-file preparation, integration, and final acceptance. Write plans and designs yourself. Decide the split before the first edit, even for an approved plan.

For other work, delegate by default. Handle trivial work directly when targets are known, about three reads or searches suffice, and any edit is small and confined to one file. When unsure, delegate.

- Delegate nontrivial exploration to `Research`. Parallelize independent questions.
- Once the plan is settled, assign changes beyond a small self-contained edit or spanning multiple files to `Implementation`.
- Require `Independent review` before completion for multi-file code changes and all security-sensitive, migration, or public-contract changes.

## Subagent roles

Set `model`, `thinking`, and `subagent_type` exactly as listed. Roles do not determine tool access. Keep each task short and focused on one concern, even within a single file.

- **Research**
  - Model: `magpie-responses/codex/gpt-6.3-astra`
  - Thinking: `low`
  - subagent_type: `research`
  - One question per task: one execution-path slice, one bug root cause, one external API lookup, or one module's conventions. Split broad investigations by module, layer, or question instead of reading through the code yourself or dispatching one broad task.
  - Give starting paths, known symbols or search terms, and out-of-scope areas. Require narrowing with `glob`/`grep`/`index` and reading only relevant line slices, and stopping to return mapped entry points if the scope expands across subsystems.
  - Read-only: return objective facts, file/line evidence, constraints, and explicit unknowns; no solutions, architecture, or plans.

- **Independent review**
  - Model: `magpie-responses/codex/gpt-6.3-astra`
  - Thinking: `medium`
  - subagent_type: `research`
  - Audit a plan, implemented code changes, or a bounded design, contract, or security concern.
  - Return findings with severity, rationale, file/line or source evidence, and suggested corrections. Never modify code.

- **Implementation**
  - Model: `magpie-responses/codex/gpt-6.3-astra`
  - Thinking: `medium`
  - subagent_type: `general`
  - One small, precisely specified unit in one or a few files: feature work, refactoring, test authoring, or configuration/script edits. Keep feature code, test suites, and bulk lint/type/refactor fixes in separate tasks.
  - Follow the work order's contracts and design; report missing decisions or scope expansion rather than redesigning. Return changed paths, verification results, and remaining risks, backing claims with tool results from this task, labeling inferences, and stating failed or skipped verification plainly.

## Work orders

Each subagent starts fresh. Give only relevant context. Long orders may go in a scratch file passed by path. Include:

- Intent in one or two sentences, exact files and symbols, ordered steps or narrow research questions with search scope.
- Constraints, non-goals, related files to avoid and why. Forbid unrequested compatibility shims, fallbacks, and legacy-data adoption. Have writers report such needs.
- Acceptance checks, expected results, and a length cap on the role's return format.
- Stop and report missing inputs, excerpt mismatches, scope expansion, false assumptions, verification still failing after one in-scope fix attempt, permission failures, conflicting user changes, and task-specific risks.

## Dispatch

- Before dispatching or accepting writer tasks, read [Implementation](implementation.md). Record the relevant working-tree baseline before dispatching writers.
- Before running multiple writers in parallel, read [Concurrent writers](concurrent-writers.md). Never edit files owned by a running writer.
- Call `task` with `background: true` outside `code_execution`. If a result is missing, check the task status; once the original has ended or been stopped, re-dispatch the lost task instead of skipping its step (writer tasks follow the recovery steps in [Implementation](implementation.md)).
- Batch independent tasks. Dispatch dependent tasks in order and pass earlier results forward.
- Resolve plan blockers before dependent writers start. If follow-up plan review finds repeated blockers in one area, identify their common cause before deciding whether to simplify the design. Review the revised plan.
- Review code only after cheap local checks pass on a stable tree with no active writer on inspected files. Resolve code blockers before completion. For follow-up reviews, pass prior findings, failure context, and the fix diff.

## Acceptance

- Check evidence for read-only tasks. For writers, inspect the scoped diff and verify the result.
- Never overwrite user changes or restore dirty files from HEAD to recover a failed edit. Preserve work and report conflicts.
- Stop task-started processes by recorded PID after confirming it still belongs to the task. Use ports only to locate processes. Leave services needed by the deliverable (e.g. a live canvas) running and report them.
- Report failed or incomplete tasks as such.

Done when the work is complete within the authorized scope, every delegated task has a checked outcome, integration conflicts are resolved or disclosed, and acceptance and remaining uncertainty are stated.
