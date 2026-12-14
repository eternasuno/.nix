# Design Review

Review the narrowest target that answers the request. In review-only mode, report and do not edit.

## Method

1. Reuse established context. Fill gaps in tasks from design sources relevant to the decision.
2. When possible, render affected states in each theme and separately at 200% text enlargement. On web, capture screenshots at 320 CSS px and desktop width.
3. Walk the checklist below. Record only findings you can point to (file:line or a screenshot region) with a concrete fix.
4. Grade each finding by impact. When `code-style` review also applies, merge duplicate findings and cite both UI and source locations.

## Checklist

- **Purpose:** key information is obvious.
- **Hierarchy:** clear reading order, no skipped heading levels, sparse emphasis.
- **Consistency:** spacing, radius, type, color, and icons follow the system; equivalent things look equivalent, different things look different. Check for cramped padding, uneven spacing, misaligned icons and text, mixed icon families or stroke widths, and inconsistent radius, type, or color.
- **Accessibility:** text and control boundary contrast across themes and web forced colors, non-color cues, focus visibility and order, target sizes, labels, accessible names, reduced motion, 200% text enlargement.
- **States:** check reachable loading, empty, error, success, disabled, long content, and overflow states. Watch for layout shifts as content loads or labels change.
- **Responsive:** web reflow at 320 CSS px per the floor, readable line lengths, mobile touch targets and safe areas, sensible use of wide screens.
- **Copy:** specific action labels, consistent terms, errors with recovery.
- **Distinctiveness (new or restyled UI):** check [Generic defaults](anti-patterns.md); flag defaults not justified by the brief, the existing system, or the content.
- **Motion:** purposeful, short, interruptible, with a reduced-motion path.

## Severity

- **P0 blocking:** prevents completing the task or excludes users (unreachable by keyboard, unreadable contrast, broken flow, data loss).
- **P1 major:** errors or confusion for many users (missing error/empty states, unclear action for a primary task, hidden peers, misleading labels).
- **P2 minor:** inconsistency or friction (off-scale spacing, mixed icon styles, weak hierarchy).
- **P3 polish:** refinement (optical alignment, typographic details, motion tuning).

## Output

Group by severity, highest first. Give location, observation, impact, and fix. End with unchecked states, themes, widths, or devices. Omit praise and generic advice.
