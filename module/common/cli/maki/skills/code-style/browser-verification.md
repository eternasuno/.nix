# Browser verification

Check only dimensions the change affects, and report checks not run; static inspection is not browser verification.

- Interaction: keyboard/pointer/touch operation, dismissal, focus entry and return, submission, state exposure. For deferred transitions, rapid overlapping actions keep the latest valid state, and skipping the animation still applies valid updates.
- Presentation: narrow widths, long content, zoom, themes, contrast, forced colors (control boundaries, focus, selection), reduced motion, and affected hover/focus/selected/disabled states. Exercise essential actions without hover, and open collapsed navigation by keyboard and touch. For async feedback, compare idle → pending → success/error → retry and check that inserted feedback, changing or translated labels, and wrapping errors do not shift nearby actions or clip content.
- Layout, scrolling, and hidden-panel bugs (virtualizers, ResizeObserver, scroll restoration under `display:none`): reproduce in the engine the user reported; Chromium-only checks miss Firefox/WebKit behavior.
- For virtual lists, check measured row heights after scrolling and row reuse before changing estimates or clipping overflow. Verify restoration after reveal.
- Auto-sized `srcdoc`/same-origin iframes take their height from `body.scrollHeight`/`offsetHeight`, not `documentElement.scrollHeight` (the root never shrinks below the iframe viewport). Sandboxed iframes without `allow-same-origin` have no `contentDocument`; verify them by screenshot and outer size.
- Compatibility: exercise required fallbacks on affected project targets, including submitter payloads where two-argument `FormData` is unsupported.
- Reference-driven UI: inspect real default/hover/focus states and computed styles rather than guessing; keep nested hit areas inside hover surfaces.
- After changing the viewport, read `window.innerWidth`/`innerHeight` and the relevant media queries (including `pointer` and `hover`; automated browsers may emulate coarse touch) before claiming responsive or desktop coverage. A real window resize can be clamped at the browser's minimum width: compare `innerWidth` with the window size before calling right-edge clipping a bug, and for narrower widths embed the app in a same-origin `<iframe>` (a cross-site `data:` iframe loses session cookies).
- Screenshot tools may return the frame before the last action: act, capture in a separate call, and re-capture before judging. Split long scripted flows to fit tool time limits.
- To observe transient pending states, slow the specific request in the page (wrap `window.fetch` to delay matching URLs) instead of relying on timing.
- Verify saved settings after reload. For unsaved changes, verify the confirmation and that cancel preserves the view and draft; distinguish the native prompt from a test stub.
- Against the user's dev data, create temporary records, exercise the flow (including cancel), delete them, restore toggled preferences, and say what changed. Confirm the running backend is newer than the change and that the page loaded new asset hashes before judging behavior.
