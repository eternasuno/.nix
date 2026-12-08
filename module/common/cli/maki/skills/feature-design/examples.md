# Examples

## Good Round

```text
❓ Persistence lifetime

The feature needs state to survive process restarts. The project already uses SQLite for local durable state, and no cross-machine sharing is required.

Storage is settled: the existing SQLite database.

Should this state persist indefinitely, or be removed automatically after some lifecycle event?

➡️ Recommendation: remove it when its job finishes; nothing reads finished-job state today.

Next: handling duplicate requests.
```

One topic, one question, an evidence-based recommendation, and a pointer to the next topic. Duplicate handling is independent, but it is a different topic, so it waits for the next round.

## Good Related Group

```text
❓ Retry limits (retries are already agreed to be configurable)

1. Default number of attempts? (Recommendation: 3, matching the existing webhook sender)
2. Maximum a user may configure? (Recommendation: 10)
```

Both questions are aspects of one decision and each can be answered without the other, so they may share a round. Keep such groups to three questions at most. A question that only matters for one answer of another ("delete automatically?" then "after how long?") waits for the next round.

## Bad Round: Too Many Topics

Do not ask this in one round:

```text
Q1: Should state persist indefinitely?
Q2: How should duplicate requests be handled?
Q3: Who may delete a job?
Q4: Should failures notify by email?
```

Each touches a different topic; the user has to hold four decisions at once. Ask them in separate rounds, starting with the one with the most impact.

## Bad Question Ordering

Do not ask this in one round:

```text
Q1: Should updates be pushed or polled?
Q2: If we use WebSocket, what reconnect policy should we use?
```

Q2 depends on Q1. It belongs to a later round if WebSocket is selected.

## Facts vs Decisions

Bad:

```text
Which serialization library does the project currently use?
```

If the repository can answer this, inspect it yourself.

Better:

```text
The project already uses Effect Schema for boundary validation and serialization. Introducing Zod here would add a second schema system without providing a required capability.

Use the existing Effect Schema convention. No further approval is needed for this evidence-backed local choice.
```

## Do Not Invent Requirements

Bad:

```text
➡️ Recommendation: keep deleted records for 30 days.
```

when no product rule, legal requirement, or project convention supports 30 days.

Better:

```text
The retention period affects user-visible behavior and is not defined by the current system.

How should deleted records be retained, if at all?
```

## Requirement vs Architecture Boundary

Appropriate for `feature-design`:

```text
- persistence = SQLite
- transport = WebSocket
- retry policy = exponential backoff, maximum 3 retries
- existing CLI behavior must remain backward compatible
- use Effect Schema rather than introducing another schema library
```

Usually leave to structural design or local implementation:

```text
- exact domain primitives
- exact interfaces
- module decomposition
- dependency direction
- placement of effect boundaries
- workflow composition
```

## Final Summary Shape

```markdown
# Feature Design

## Goal

## Scope

## Non-goals

## User / System Scenarios

## Business Rules

## Constraints

## Existing System Context

## Technical Decisions

## Dependency Decisions

## Failure and Edge Cases

## Compatibility / Migration

## Acceptance Criteria

## Risks

## Deferred Decisions
```

Omit sections that do not apply. Record confirmed decisions rather than reproducing the whole interview.
