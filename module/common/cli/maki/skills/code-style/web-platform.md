# Web Platform

Applies to web markup, styles, layout, forms, accessibility, and UI interactions, including framework templates and JSX/TSX, and to verifying UI in a browser.

When the project has Node and the task builds a UI or platform capability that may have a newer native solution (dialogs, popovers, anchor positioning, view transitions, scroll-driven animation, forms, dark mode, dates, sanitization, container queries, image loading), read [modern-web-guidance.md](modern-web-guidance.md) before writing a custom implementation.

## State and interaction

- Preserve the existing UI stack and design system. Prefer semantic HTML/native behavior, then CSS selectors and pseudo-classes, then DOM properties and native APIs, then framework state — the simplest option meeting semantics, accessibility, interaction, and browser targets. Use framework state when it materially simplifies complex listeners or DOM coordination; this order does not forbid signals.
- Reuse browser-owned state instead of copying it for styling: `<details>`/`open`, `<dialog>`/`showModal()`/`close()`/`:open`, `popover`/`popovertarget`/`:popover-open`, `:checked`, `:disabled`, `:focus-visible`, validity pseudo-classes.
- Keep one owner per state; no bidirectional mirrors of native and framework state. Promote state to the application only when business logic, cross-component coordination, persistence, URL sync, or async workflows need it; reading or controlling native state through its API is not a duplicate.
- An async result that updates the view (fetched record, completed delete, extraction) must check that its item is still current, using an identity captured when the request started; a late answer must not change or close what the user has since opened. When a native transition defers the update (`document.startViewTransition()`), revalidate inside the callback, and make sure a still-valid data update applies even if the transition is skipped.
- Keep responsive branches owning drafts or in-flight work mounted and toggle `hidden` or CSS. Unmount virtualizers and other layout-measuring or scrolling components under `display:none` to avoid zero measurements and misplaced scrolls. Keep resize tracking for visible virtual lists. At teardown save the first visible key, offset and measured sizes. Restore once remounted content height is committed. When JavaScript owns breakpoint visibility, drive the CSS class and mount from one value.
- Choose elements by meaning: buttons for actions, anchors for navigation, native controls for input. A checkbox is not a modal; radio inputs, CSS visibility, or ARIA roles alone do not implement accessible tabs or any interaction contract.
- Preserve labels, accessible names, keyboard operation, visible focus, reading order, dismissal, focus restoration, and form submission. Use JavaScript where focus management, keyboard navigation, or synchronized accessibility state requires it.
- When application state controls a native modal dialog, drive `showModal()`/`close()` from that owner and route native close events (Esc, `method="dialog"`) back to it; this is synchronization, not a second owner. An `open` attribute alone is not modal behavior. Verify close → reopen, focus return, and the success/failure dismissal policy.

## Forms and validation

- Prefer native constraints (`required`, `type="email"`/`url`, `min`/`max`, `minlength`/`maxlength`, `pattern`) with `ValidityState` and `checkValidity()` over duplicating constraints or validity state in JavaScript. Use `setCustomValidity()` for custom constraints and clear it when resolved.
- Associate feedback with its field. Before the first submit attempt, hide errors on untouched fields. Prefer `:user-invalid`/`:user-valid` where supported.
- From the first submit attempt, show all invalid fields with one form-level state (`form.submitted :invalid`) alongside `:user-invalid`. Avoid per-field touched/invalid state.
- Check validation styles together with focus: equal-specificity focus rules can hide invalid borders. Keep a visible idle boundary and distinguish invalid + focused from ordinary focus.
- For custom error UI, `<form novalidate>` disables only automatic submit validation and native popups, not constraints, `ValidityState`, or pseudo-classes. In the submit handler call `form.checkValidity()`, block business submission on failure, and read data only after it passes. Use `reportValidity()` only when native popups are wanted.
- When the submit button's `name`/`value` belongs in the payload, use `new FormData(form, event.submitter)`; handle null/unnamed/disabled submitters, preserve empty strings, account for image buttons' coordinates, and verify two-argument `FormData` support in target browsers.
- Client validation never replaces server validation.

## Styling and compatibility

- Reuse existing tokens, themes, and cascade structure. Keep overrides local; no global reset, theme system, or component-wide override for a local change. Inspect the cascade before escalating specificity or using `!important`.
- Size units: prefer intrinsic, relative, or viewport sizing; when a fixed size is needed, choose the unit by what it should scale with, so a root font-size change (user default font size, a touch-device root scale) moves every size together. Project conventions decide where they differ.
  - Default to `rem` for text, spacing, control and row heights, and icons, including `<img>` icons and sizes set in inline styles (`${px / 16}rem`). A `px` size mixed into a `rem` layout drifts out of alignment when the root changes.
  - Use `em` inside a container whose font size users or content choose (reader body headings, code, tables, captions) so inner elements follow that size; the container's own size stays `rem`.
  - Keep `px` only for hairline borders, small decorative offsets (underline offset, animation translate, blur), and pixel-bound interfaces (canvas, sizes computed by a virtualizer in JS).
  - When JavaScript needs a `rem` size in px (virtualizer estimates, measurements), multiply by the computed root font size; never hardcode 16.
- Prefer CSS layout over observers, spacer elements, or JavaScript sizing. Add breakpoints only when behavior must change at a width.
- Keep async feedback from shifting controls: replace content inside an existing status area or reserved space instead of inserting blocks that move actions, and keep control dimensions stable across changing labels without rigid heights that clip errors, translations, or zoomed text.
- Across responsive panels, check actual visibility and focus without duplicating CSS breakpoints. Restore focus only if the original control was removed, hidden (even while connected) or became unfocusable, and the user neither moved focus elsewhere nor deliberately blurred it.
- Keep visual order consistent with reading and keyboard order. Essential actions must work without hover.
- Derive browser targets from the project. Without a policy, Baseline Widely available features need no fallback; newer features need feature detection and graceful degradation. Optional enhancements must leave content usable without them. For restricted runtimes (Electron, Tauri) or an unclear policy, suggest recording a browser support policy in `AGENTS.md`.
- In frameworks, keep newly shipped attributes (`popover`, `commandfor`, `interestfor`) and adapt typings instead of removing them. Generate per-instance IDs and `anchor-name`s with the framework's unique-ID primitive; keep `:root` and `@starting-style` rules top-level and unscoped.
- Respect reduced motion; never hide content behind an animation that may not run. Reserve media dimensions, and do not lazy-load the likely primary above-the-fold image.
- Auto-sized iframes must shrink as well as grow with their content.
- Anchor positioning only places overlays. To escape clipping, use the top layer (open popover or modal dialog) or move outside the clipping ancestor. An ancestor establishing a fixed containing block can still clip fixed menus. Open affected menus and check actual clipping.

## Shared visual contracts

- Implement a shared visual contract in a shared semantic component. Before declaring styles unified, inspect every consumer (toolbars, menus, navigation, pagination, forms, specialized wrappers).
- The base component owns shared shape, hover, focus, and disabled behavior; specialized components add only their own semantics or layout, and call sites do not redefine shared interaction styles. Preserve native attributes, refs, events, form submission, accessible names, and disabled behavior.
- Do not force identical dimensions or erase selected, primary, destructive, or loading variants, and do not turn links into buttons to share styling.
- Remove superseded local styles during migration and verify representative consumers and state combinations.

- Confirm that added state, JavaScript, or dependencies serve behavior the existing implementation or platform does not already provide.

When verifying in a browser, read [browser-verification.md](browser-verification.md).
