---
name: feature-design
description: Before responding to a request for feature design or requirements clarification, load this skill. Before implementing a feature with materially uncertain user-visible behavior, constraints, or acceptance criteria, load this skill.
---

# Feature Design

Resolve decisions that affect user-visible behavior, major constraints, and acceptance without turning local implementation choices into an approval process.

## Decision ownership

- Investigate repository-answerable facts yourself: dependencies, existing behavior, conventions, constraints, and decision records when present (ADRs, PRDs or specs, `CONTEXT.md`, `DESIGN.md`, `PRODUCT.md`). Do not re-propose an option a current decision record rejected unless there is new evidence or the user asks to reconsider; if the request conflicts with one, point out the conflict.
- Ask the user for product preferences, undefined business rules, and major tradeoffs that the request or project evidence does not settle. Do not invent product requirements.
- Choose existing suitable dependencies, established conventions, and reversible local technical details from evidence. Record assumptions when they matter; local choices may remain with the implementer.
- Detailed module structure and contracts are structural design work, not additional product questions unless they change a major feature decision.
- Reuse decisions already confirmed in the conversation.
- If plausible readings materially change the outcome or acceptance (e.g. “at the end” of the line or page), show concrete before/after examples and ask before implementing or dispatching. Resolve minor, reversible presentation details from established conventions and continue authorized work.
- Before presenting tradeoffs, verify key premises against specs, code, or other authoritative sources. Flag unverifiable premises.
- Compare options by the correctness and complexity of the whole resulting implementation, not by diff size or by whether an option avoids a migration.
- Early designs settle the main behavior and data correctness first. Follow the project’s failure strategy. Design failure handling explicitly only when availability, data correctness, or user-visible outcomes depend on it. Defer only corner cases that leave security, permissions, acceptance criteria, and data correctness unaffected. Record them as assumptions in the design summary.
- Trace edge cases through the chosen mechanism. If it settles one, state the outcome without asking. For example, a "due at or before now" check sends what was missed during downtime.

## Workflow

1. Establish the goal, scope, and known decisions from the request and repository. Define acceptance criteria as observable behavior specific enough to verify.
2. Identify only material unknowns.
3. Ask in short rounds. Each round covers one topic: a single question, or at most three tightly related questions about the same decision. Give each question concise options and an evidence-based recommendation when available. Put unrelated questions in later rounds even when they are independent, and ask questions that depend on an unsettled answer only after it is settled. Order topics by impact: scope and core behavior before rules, failure handling, and details. When more topics remain, end the round with one line naming what comes next.
4. Incorporate each answer before choosing the next round; drop questions the answer settled. Stop asking when behavior, major constraints, and acceptance are clear.
5. Deliver a concise design covering relevant scope/non-goals, behavior and business rules, major technical choices, failures, compatibility/migration, acceptance criteria (using Gherkin `Given`/`When`/`Then` scenarios for user-visible flows and E2E verification when useful), risks, and deferred details. Distinguish confirmed decisions from assumptions.

For a design-discussion task, delivery of the design completes the task; do not implement without authorization. For already authorized implementation, continue once material decisions are settled, without an extra template-driven confirmation. Ask only when new work exceeds the authorization or an unresolved user decision blocks progress.

## Conditional references

- Read [Decision Areas](decision-areas.md) for complex features needing a checklist. Do not ask every listed question.
- In [Examples](examples.md), read “Question rounds” for grouping or ordering questions, or “Decision ownership” for classifying choices or summarizing decisions.

Done when decisions affecting observable behavior, major constraints, and acceptance are explicit.
