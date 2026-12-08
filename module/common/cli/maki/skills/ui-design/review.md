# Design Review

Review the narrowest target that answers the request; a single section reviewed closely beats a whole page at a glance. In review-only mode, report and do not edit.

## Method

1. Identify the screen's purpose, audience, and primary action. Read design sources (`DESIGN.md`, tokens, sibling screens) so findings compare against the project's system, not personal taste.
2. Render it when possible: screenshot at 320 CSS px and a desktop width, separately at 200% text enlargement, in each theme, and in the states the change affects. Say which states and widths were not rendered.
3. Walk the checklist below. Record only findings you can point to (file:line or a screenshot region) with a concrete fix.
4. Rank and report.

## Checklist

- **Purpose:** the key information, and the primary action where the view has actions, are identifiable within seconds; nothing competes with them.
- **Hierarchy:** clear first/second/third reading order; headings nest correctly; emphasis is scarce.
- **Consistency:** spacing, radius, type, color, and icons follow the system; equivalent things look equivalent; different things look different.
- **Accessibility:** contrast in every theme, non-color cues, focus visibility and order, target sizes, labels and accessible names, reduced motion, 200% zoom.
- **States:** the states the reviewed surface can reach (loading, empty, error, success, disabled, long content, overflow) are designed; do not report states it cannot reach.
- **Responsive:** no page-level horizontal scroll at 320 CSS px (local scroll for wide tables, maps, or code is fine), readable line lengths, touch targets and safe areas on mobile, sensible use of wide screens.
- **Copy:** specific action labels, consistent terms, errors with recovery.
- **Distinctiveness (new or restyled UI):** check [Generic defaults](anti-patterns.md); flag defaults not justified by the brief, the existing system, or the content.
- **Motion:** purposeful, short, interruptible, with a reduced-motion path.

## Severity

- **P0 blocking:** prevents completing the task or excludes users (unreachable by keyboard, unreadable contrast, broken flow, data loss).
- **P1 major:** causes errors or confusion for many users (missing error/empty states, unclear primary action, misleading labels).
- **P2 minor:** inconsistency or friction (off-scale spacing, mixed icon styles, weak hierarchy).
- **P3 polish:** refinement (optical alignment, typographic details, motion tuning).

## Output

Group findings by severity, most important first. Each finding: location, the problem as observed, why it matters, and the fix. End with what was not checked (unrendered states, themes, devices). Do not pad the report with praise or generic advice.
