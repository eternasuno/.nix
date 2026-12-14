# Behavior validation

Use when wording has uncertain effects or a consequential change warrants comparison. This is an optional method, not a mandatory fresh-agent loop for every edit.

## Representative scenarios

Check contradictions and reference conditions first. For each input, state what loads, who decides, when to ask the user, what to check, and where to stop.

Example inputs for `self-improving` outside a commit workflow:

- Match — “Run self-improving.” Load it and review task evidence.
- Near miss — “What does self-improving do?” Answer from the description without running it.
- Unclear authorization — “Run self-improving. Maybe update AGENTS.md?” Run the review and seek approval before editing AGENTS.md.

## Baseline experiments

Where uncertainty warrants it, compare bounded scenarios in fresh contexts with old/new guidance and optionally a no-guidance control. Hold inputs and criteria stable; inspect actual decisions, omissions, and scope expansion rather than verbosity. For review or verification rules, check both defect recall on known bad changes and false positives (over-flagging) on clean changes; add rules only for failures actually observed. Repeat as risk warrants, without a fixed sample count.

Record guidance versions, inputs, observations, and limitations. A static scenario walkthrough is not a measured model-behavior test.

## Writing hypotheses

Concrete triggers, nearby definitions, short workflows, and checkable completion can improve usability, but effects depend on model and context. Claims that leading words always improve reliability, prohibitions inherently backfire, or hidden later steps prevent premature completion are hypotheses, not runtime facts. Keep precise prohibitions that protect authorization, security, or user work, and pair them with a safe action where useful.
