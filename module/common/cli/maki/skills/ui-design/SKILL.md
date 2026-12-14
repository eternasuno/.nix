---
name: ui-design
description: Before choosing or evaluating how a user interface looks, reads, or behaves, load this skill. Skip for tasks solely about product rules or acceptance criteria, for implementing an already settled design, or UI code changes that leave appearance and interaction unchanged.
---

# UI Design

Choose or evaluate visual direction, layout, typography, color, interaction, motion, interface copy, and UX states for pages, screens, components, flows, or design systems. `code-style` covers markup, CSS, forms, and browser verification. `feature-design` covers undefined product rules and acceptance criteria.

## Context first

- Read sources relevant to the decision (`DESIGN.md`, `PRODUCT.md`, tokens, themes, component library, nearby screens). Extend the existing system. Propose system changes only on request.
- Establish subject, audience, purpose, platform, and density. Infer gaps from the repository and state assumptions. Ask only if the answer materially changes direction. On native platforms use platform units, accessibility APIs, and supported devices.
- The user's explicit words beat every default in this skill, including a request for a look this skill calls generic.

## Deliverables

Only build, restyle, change, or fix requests authorize edits. Critiques and suggestions stay read-only, even for one label or state.

- **Critique or audit:** follow [Design review](review.md). Deliver located findings and verification limits.
- **Design proposal:** deliver the plan from steps 1–2 and stop.
- **Local edits** (copy, layout fixes, single-state changes, multi-state interaction tweaks): read references by impact, make the change, and verify touched states in context.
- **New page or redesign:** run the full workflow below.

## Workflow

1. **Plan** only the decisions the change needs. For a new page or visual direction: 4–6 named colors with hex values and roles, typefaces with a type scale, a spacing scale, a one-paragraph layout concept (ASCII wireframe when layout is the question), and one sentence on what makes the design specific to its subject. For a flow, settle interaction and states before visual tokens. Inside an existing system, plan only the delta.
2. **Challenge** a new page or visual direction using [Generic defaults](anti-patterns.md). Apply its subject test where relevant. Explain revisions.
3. **Build.** Use realistic content. Design all reachable states with [Interaction and UX](interaction-ux.md). Concentrate emphasis where the content needs it; keep surroundings quiet.
4. **Critique.** Run [Design review](review.md) on the affected UI. Judge the render. Remove decoration only when you can name what it fails to serve.

## Floor

Apply to reachable states. CSS px and forced colors are web-specific.

- Text contrast ≥ 4.5:1, large text ≥ 3:1 (web ≥ 24 CSS px regular or ≥ 18.66 CSS px bold). Essential control boundaries, states, focus, and meaningful graphics ≥ 3:1 against adjacent colors. Check every theme and web forced colors.
- Color is never the only carrier of meaning; pair it with text, shape, or an icon.
- Visible focus and keyboard reachability; essential actions never depend on hover.
- Web pointer targets ≥ 24 × 24 CSS px. For smaller targets, a 24 CSS px diameter circle centered on each must not intersect another target or another small target’s circle. WCAG 2.2 exceptions apply (e.g., inline links, equivalent controls). Prefer ≥ 44 × 44 CSS px for touch.
- Support 200% text enlargement, long or translated content, and reduced motion. On web, reflow at 320 CSS px without page-level horizontal scroll (local scrolling for wide tables, maps, or code is fine).
- Make each view’s purpose clear. Emphasize the action for a clear primary task. Otherwise keep peer actions discoverable with equal weight. Confirm destructive actions or allow undo.
- Reachable loading, empty, error, and success states are designed, not left to defaults.

## References

Read the ones that match; they are additive.

- [Visual system](visual-system.md) when choosing, changing, or evaluating typography, color, spacing, layout, depth, or iconography.
- [Interaction and UX](interaction-ux.md): flows, states, feedback, forms UX, navigation, motion, or mobile behavior.
- [Interface copy](copy.md) when choosing, changing, or evaluating labels, buttons, errors, empty states, headlines, or microcopy.
- [Generic defaults](anti-patterns.md) when planning a new page or visual direction, reviewing a new or restyled UI, or investigating a templated or AI-generated look.
- [Design review](review.md): critiquing or auditing an existing UI, and step 4 of the workflow.

For new pages and redesigns, state the plan or name the extended system. For all edits, verify the floor in the render and disclose gaps. Fix P0/P1 findings (severity levels in [Design review](review.md)) within authorized scope. Report them only when blocked or out of scope.
