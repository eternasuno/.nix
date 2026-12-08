# Interaction and UX

## Principles

- Visibility of status: acknowledge every action immediately (~100ms); show indeterminate activity for longer work, and measurable progress when the amount of work is known; long operations say what is happening.
- Match the user's world: name things by user concepts ("notifications", not "webhook config"); follow platform conventions before inventing new ones.
- User control: undo over confirm where feasible; every modal, sheet, and flow has an obvious exit; Back works.
- Recognition over recall: show options, recent items, and current values instead of making users remember them.
- Prevent errors before reporting them: sensible defaults, constrained inputs that still accept typing, and clear affordances.
- Progressive disclosure: show what most users need; reveal advanced options on demand.

## States

Design each state the affected surface can actually reach: default, hover, focus, active/pressed, selected, disabled, loading, empty (first use, no results, cleared), partial/sparse, dense/overflow, error, success, and offline or permission-denied when relevant.

- Loading: skeletons that match the final layout for content; spinners only for short actions. Avoid flicker on fast responses (short show delay, minimum visible time). Buttons keep their label while loading.
- Empty: explain what belongs here; offer the action that fills it when the viewer can take one.
- Error: say what happened and how to recover, next to where it happened; keep the user's input.
- Results: show an action's outcome next to its trigger, and bound tall regions (fixed-height editors, scrolling logs) so it lands in view. Fix placement with layout before adding auto-scroll or focus moves, which fight the user's own position.
- Feedback appearing or labels changing during async states must not move or resize surrounding actions, nor clip errors, translations, or zoomed text.
- Optimistic updates when success is likely. On rejection, reconcile with the authoritative state, mark what was not saved, and keep the input so the user can retry. Offer undo for successful reversible actions.
- No dead ends: every screen offers a next step or recovery path.

## Forms

- Visible labels (placeholders are examples, not labels). Group related fields; single column for most forms.
- Validate on blur or submit, not on every keystroke. Before a submit attempt, show no errors on untouched fields; on submit, reveal every invalid field and focus the first; update shown errors as the user corrects them.
- Keep submit available so an attempt explains what is missing, and disable it while the request is in flight. When an action is unavailable for a real prerequisite (permission, read-only state), show why.
- Use correct input types and autocomplete so keyboards and autofill help. Never block paste.
- Warn before losing unsaved changes.

## Navigation and structure

- Users should always know where they are (title, active nav item, breadcrumbs for deep hierarchies) and how to go back.
- Deep-link meaningful state: filters, tabs, pagination, open panels.
- Mobile: bottom navigation ≤ 5 items; keep primary actions in thumb reach; respect safe areas.
- Navigation collapsed on narrow screens stays reachable and keyboard-operable.
- Links navigate, buttons act; keep that distinction visible.

## Motion

- Animate only to explain cause and effect (what opened, where it came from, what changed) or for one deliberate moment of delight. One orchestrated page-load or reveal beats scattered entrance effects.
- Starting durations by distance and size: ~100–150ms for micro feedback, ~200–300ms for panels and dialogs, longer only for large spatial moves. Ease-out for entering, ease-in for leaving. A shared duration is fine when it suits every affected transition.
- Anchor transforms to their physical origin (a menu grows from its trigger). Animations are interruptible and never block input.
- Provide a reduced-motion variant that still communicates the state change (crossfade or instant).
- Tooltips: delay the first one in a group, show peers instantly; prefer inline help over tooltips.
