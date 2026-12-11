---
name: ui-design
description: Before choosing or evaluating how a user interface looks, reads, or behaves (visual direction, layout, typography, color, interaction, motion, interface copy, UX states, or a design critique of a page, screen, component, flow, or design system), load this skill. Skip it for implementing an already settled design or mockup, for UI code changes that leave appearance and interaction unchanged, and for undefined product rules or acceptance criteria.
---

# UI Design

Make deliberate, subject-specific design decisions and hold them to a usability and accessibility floor. This skill owns choosing and evaluating what the interface looks like, says, and does. Implementation rules for markup, CSS, forms, and browser verification live in the `code-style` skill; undefined product rules and acceptance criteria belong to `feature-design`. A task may match several.

## Context first

- Read existing design sources before deciding: `DESIGN.md`, `PRODUCT.md`, tokens, theme files, the component library, and screens near the target. An existing system wins over personal taste; extend it, do not fork it. Propose a system change only when the task asks for one.
- Establish the subject, audience, the screen's primary purpose, platform (desktop web, mobile web, native), and density (marketing page vs. data-heavy tool). When the brief leaves these open, infer them from the repository and state the assumption; ask only when the answer would change the direction materially.
- The user's explicit words beat every default in this skill, including a request for a look this skill calls generic.

## Deliverables

Identify what the request asks for first; that decides edit authority. Only build, restyle, change, or fix requests authorize edits. A request to critique or suggest ("critique this error message", "suggest a better label") is a critique or proposal even when it concerns copy or one state.

- **Critique or audit:** follow [Design review](review.md); deliver located findings and verification limits. Do not edit.
- **Design proposal:** deliver the plan from workflow steps 1–2 and stop.
- **Copy-only or single-state change** (edit requested): make the change and check it in context against the matching reference; no visual plan is needed.
- **Build or restyle:** run the workflow below.

## Workflow

1. **Plan** only the decisions the change needs. For a new page or visual direction: 4–6 named colors with hex values and roles, typefaces with a type scale, a spacing scale, a one-paragraph layout concept (ASCII wireframe when layout is the question), and one sentence on what makes the design specific to its subject. For a flow, settle interaction and states before visual tokens. Inside an existing system, plan only the delta.
2. **Challenge** a new page or visual direction against [Generic defaults](anti-patterns.md). Revise any part not justified by the brief, the existing system, or the content, and say what changed and why. To test a choice, sketch the plan you would give a similar brief for a different subject; any part that comes out the same is a default, not a decision.
3. **Build.** Use real or realistic content, not lorem ipsum. Design every state the surface can reach (see [Interaction and UX](interaction-ux.md)). Spend boldness in one place; keep everything around it quiet.
4. **Critique.** Render and screenshot when the environment allows; judge the picture, not the code. Run [Design review](review.md) at the affected scope and fix P0/P1 findings. Remove decoration only when you can name what it fails to serve.

## Floor

Applies to what the affected surface can reach.

- Text contrast ≥ 4.5:1; ≥ 3:1 for large text (≥ 24 CSS px regular or ≥ 18.66 CSS px bold). Visual information needed to identify controls, their states, focus, and meaningful graphics ≥ 3:1 against adjacent colors. Check every theme and forced colors.
- Color is never the only carrier of meaning; pair it with text, shape, or an icon.
- Visible focus and keyboard reachability; essential actions never depend on hover.
- Pointer targets ≥ 24 × 24 CSS px or adequately spaced, with WCAG 2.2's exceptions (inline links, equivalent controls). Prefer ≥ 44 × 44 CSS px for touch-primary controls.
- Reflows at 320 CSS px wide without page-level horizontal scroll (local scrolling for wide tables, maps, or code is fine), survives 200% text enlargement, long or translated content, and reduced motion.
- Each view has an identifiable primary purpose and, where it has actions, one dominant primary action. Destructive actions are confirmable or undoable.
- Reachable loading, empty, error, and success states are designed, not left to defaults.

## References

Read the ones that match; they are additive.

- [Visual system](visual-system.md): choosing or changing typography, color, spacing, layout, depth, or iconography.
- [Interaction and UX](interaction-ux.md): flows, states, feedback, forms UX, navigation, motion, or mobile behavior.
- [Interface copy](copy.md): writing or changing labels, buttons, errors, empty states, headlines, or microcopy.
- [Generic defaults](anti-patterns.md): a new page or visual direction, or when a UI "looks AI-generated" or "looks templated".
- [Design review](review.md): critiquing or auditing an existing UI, and step 4 of the workflow.

Done when the requested deliverable is complete: a critique has located findings and stated limits; a proposal has its plan; a build or restyle has its plan stated (or the extended system named), meets the floor in rendered form or discloses unverified parts, designs every reachable state, and has P0/P1 review findings fixed or reported.
