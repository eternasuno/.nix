---
name: feature-design
description: Before implementing a feature whose user-visible behavior, constraints, or acceptance criteria are materially uncertain, load this skill. It clarifies requirements and major tradeoffs for design discussions and authorized feature work.
---

# Feature Design

Resolve decisions that affect user-visible behavior, major constraints, and acceptance without turning local implementation choices into an approval process.

## Decision ownership

- Investigate repository-answerable facts yourself: dependencies, existing behavior, conventions, constraints, and decision records when present (ADRs, PRDs or specs, `CONTEXT.md`, `DESIGN.md`, `PRODUCT.md`). Do not re-propose an option a current decision record rejected unless there is new evidence or the user asks to reconsider; if the request conflicts with one, point out the conflict.
- Ask the user for product preferences, undefined business rules, and major tradeoffs that the request or project evidence does not settle. Do not invent product requirements.
- Choose existing suitable dependencies, established conventions, and reversible local technical details from evidence. Record assumptions when they matter; local choices may remain with the implementer.
- Detailed module structure and contracts are structural design work, not additional product questions unless they change a major feature decision.
- Reuse decisions already confirmed in the conversation.
- When a requested change reads two plausible ways that materially change the requested outcome or acceptance ("put the link at the end": end of the line or end of the page), ask with a concrete before/after for each reading before implementing; do not dispatch work on a stated assumption. Resolve minor, reversible presentation details from established conventions and continue authorized work.
- Before presenting a tradeoff argument, verify the facts it rests on (ordering keys, ID scheme, cursor format, existing endpoints) in the spec and code; a wrong premise invalidates the recommendation.
- Compare options by the correctness and complexity of the whole resulting implementation, not by diff size or by whether an option avoids a migration.
- Early designs settle the main behavior and data correctness first. Do not ask about or design for rare corner cases that leave stored data correct and the system running; state the accepted outcome in one line and move on. Unrecoverable infrastructure failures (the app's own database) fail fast for an operator to fix, not handled in design.
- Before raising an edge case as a question, trace it through the mechanism already chosen. When that mechanism settles it (for example, a "due at or before now" check already sends what was missed during downtime), state the consequence in the design instead of offering it as a decision.

## Workflow

1. Establish the goal, scope, known decisions, and observable acceptance from the request and repository.
2. Identify only material unknowns. Investigate facts before asking questions.
3. Ask in short rounds. Each round covers one topic: a single question, or at most three tightly related questions about the same decision. Give each question concise options and an evidence-based recommendation when available. Put unrelated questions in later rounds even when they are independent, and ask questions that depend on an unsettled answer only after it is settled. Order topics by impact: scope and core behavior before rules, failure handling, and details. When more topics remain, end the round with one line naming what comes next.
4. Incorporate each answer before choosing the next round; drop questions the answer settled. Stop asking when behavior, major constraints, and acceptance are clear.
5. Deliver a concise design covering relevant scope/non-goals, behavior and business rules, major technical choices, failures, compatibility/migration, acceptance criteria (using Gherkin `Given`/`When`/`Then` scenarios for user-visible flows and E2E verification when useful), risks, and deferred details. Distinguish confirmed decisions from assumptions.

For a design-discussion task, delivery of the design completes the task; do not implement without authorization. For already authorized implementation, continue once material decisions are settled, without an extra template-driven confirmation. Ask only when new work exceeds the authorization or an unresolved user decision blocks progress.

## Conditional references

- Read [Decision Areas](decision-areas.md) when a complex feature needs a checklist for material requirements, dependency, migration, or verification decisions; do not ask every listed question.
- Read [Examples](examples.md) when question ownership, round size and ordering, or the final summary shape needs clarification.

Done when decisions affecting observable behavior, major constraints, and acceptance are explicit. Local implementation choices need not all be settled.
