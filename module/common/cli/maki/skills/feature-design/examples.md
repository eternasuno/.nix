# Examples

## Question rounds

The project uses SQLite for local state that must survive restarts. No other machine needs access. Ask about lifetime first.

```text
Should we keep finished jobs indefinitely or delete them automatically?
I recommend automatic deletion because no current workflow reads finished jobs.

Next up is the retention period if you choose automatic deletion, then duplicate requests.
```

Only after the user chooses automatic deletion, ask “How long should we keep jobs after completion?” Avoid suggesting 30 days without a product rule, legal requirement, or project convention supporting it. Handle duplicates in a separate round even though that question is independent.

When configurable retries are confirmed, ask these together.

```text
1. What should the default attempt count be? I suggest 3 to match the existing webhook sender, provided the cap allows it.
2. What maximum attempt count may a user configure?
```

## Decision ownership

- Settle material constraints such as whether machines must share state, which CLI behavior must remain compatible, and what retries the system guarantees.
- Treat a specific library or protocol as a feature decision only when it affects those constraints. For example, local SQLite alone cannot serve jobs shared across machines.
- Inspect the repository for serialization conventions. If the existing Effect Schema setup meets the requirements, reuse it without asking the user to choose a library.

A short design summary after the user chooses immediate deletion might read as follows.

- **Confirmed** — Delete local job state on completion. Keep unfinished jobs across restarts.
- **Assumption** — If several jobs finish simultaneously, their deletion order is immaterial.
- **Acceptance** — Given two running jobs, when one finishes and the process restarts, then only the unfinished job appears in the job list.
