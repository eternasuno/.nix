# SolidJS 2.0

Applies to components, reactivity, UI state, forms, and data flow targeting SolidJS 2.0. Also apply [web-platform.md](web-platform.md) for native state, accessibility, forms, and browser verification.

## Installed package docs

They match the installed runtime; read them when present and follow any project-root `AGENTS.md`:

- Before the first edit: `node_modules/solid-js/CHEATSHEET.md` (2.0 imports, primitives, differences section) and `node_modules/solid-js/skills/solid-2.0/SKILL.md` (run-once components, where reads and writes may happen).
- When a bracketed diagnostic code (`[STRICT_READ_UNTRACKED]`, `[REACTIVE_WRITE_IN_OWNED_SCOPE]`) appears: `node_modules/solid-js/skills/reactivity-diagnostics/SKILL.md`.
- When verifying a reactive change: `node_modules/@solidjs/diagnostics/skills/agent-loops/SKILL.md`.
- When writing `"use server"` components: `node_modules/@solidjs/web/skills/server-components/SKILL.md`.

Without `node_modules`, use `https://docs.solidjs.com/llms.txt`, `https://docs.solidjs.com/llms-small.txt`, or append `.md` to a `docs.solidjs.com` page URL.

## Versions, imports, tooling

- Use Solid 2.0 APIs and semantics. Legacy or React patterns are violations: `solid-js/store`, `solid-js/web`, `jsxImportSource: "solid-js"`, `createResource`, `Suspense`, `SuspenseList`, `ErrorBoundary`, `<Index>`, `mergeProps`, `splitProps`, `unwrap`, `produce`, `onMount`, `batch`, `Context.Provider`, `classList`, `use:` directives, re-render assumptions. Do not upgrade dependencies outside task scope.
- Import from `solid-js`: reactive primitives, stores (`createStore`, `createProjection`, `reconcile`, `snapshot`), prop helpers (`merge`, `omit`), transitions/actions (`action`, `createOptimistic`, `createOptimisticStore`, `isPending`, `latest`, `refresh`, `affects`, `until`), lifecycle (`onSettled`, `onCleanup`), flow (`For`, `Repeat`, `Show`, `Switch`, `Match`), boundaries (`Loading`, `Errored`, `Reveal`), `lazy`, and `JSX`/`ComponentProps` types.
- Import from `@solidjs/web`: `render`, `hydrate`, `renderToString`, `renderToStream`, `Portal`, `dynamic`, `clientOnly`, `isServer`. Configure `"jsxImportSource": "@solidjs/web"` and `@solidjs/vite-plugin` where applicable.
- Name signals, memos, and effects with `{ name }` for diagnostics. Lint with `eslint-plugin-solid/configs/v2` (or `v2-strict`) when configured.

## State ownership

- Prefer declarative code; judge state ownership and correctness, not signal count.
- One signal per independent state boundary (native state ownership follows web-platform).
- Derive scalars with a derived accessor or `createMemo` (when caching helps) and collections with `createProjection` (`{ key: "id" }`). Keep derivations pure; never sync derivable state with signals or effects.
- Do not merge unrelated state into one object signal; use `createStore` for structured data needing property-level updates.

## Components and reactive reads

- Components run once. Read signals, memos, store properties, and props only inside JSX, `createMemo`, an effect's compute function, or the function form of `createSignal`/`createStore`/`createProjection` — never at the top of a component body.
- Flow callbacks (`<For>`, `<Show>`, `<Match>`) are owners, not tracking scopes: read their accessor arguments inside JSX or a tracked computation. Never use `untrack` to silence `[STRICT_READ_UNTRACKED]`; reserve it for intentional one-time reads.
- Read props as `props.name` in tracked scopes; never destructure, spread into plain objects, or snapshot them. Pass values in JSX props (`<Child count={count()} />`) and accessors to hooks (`useThing(() => props.id)`). Use `merge` for defaults/composition and `omit` to split and forward.
- Use `<Show>` for conditional subtrees and `<Switch>`/`<Match>` for multiple branches; simple inline conditions are fine.
- Lists: `<For each={items()}>` for keyed items (`(item, indexAccessor)`), `keyed={false}` when positions are stable and values change (`(itemAccessor, index)`), `<Repeat count={n}>` for counts. Not `.map()` for reactive lists.
- Provide context with `<Context value={value}>`. Use `class={{ active: isActive() }}` or `class={["base", { active: isActive() }]}`, lowercase HTML attributes (`tabindex`), and `ref` (variable, callback, array, or `ref={factory(args)}`). Use stable handlers (`onClick={(e) => cond() ? a(e) : b(e)}`); a conditional handler reference binds once.
- Fixed business forms are explicit compositions of simple controls and field groups. Never generate them from configuration arrays, schemas, or field descriptors, or build a mode-switched universal form, even when that is the existing convention; rewrite such code. Dynamic rendering stays for genuinely dynamic data.
- Keep components focused; no per-component directories, barrels, renderless wrappers, or extra state libraries without concrete need.

## Effects, writes, stores, lifecycle

- `createEffect(compute, apply)` is only for external synchronization and imperative side effects, always with two functions: `compute` does tracked reads and returns a value; `apply` runs untracked, performs effects, and may return cleanup (or pass `{ effect, error }`).
- Use `onSettled(() => { setup(); return cleanup; })` for post-settle client setup; `onCleanup` for owner disposal or custom primitives. An owned `onSettled` is a child computation, so its cleanup runs before the parent's `onCleanup`; when teardown must read third-party state before unsubscribing (snapshot, cancel, unsubscribe), do it all in one `onCleanup` and unsubscribe in `finally`. A `ref` callback may run before dynamic attributes, layout, or children exist; do layout-dependent work in `onSettled`. For virtualized lists, keep resize tracking and verify measured row heights after scrolling and reuse before changing estimates or clipping overflow.
- Read reactive inputs in `compute` or before the first `await`; later reads are untracked. Stale-result checks do not cancel requests; use `AbortController`.
- Never write signals or stores in `createMemo`, an effect's compute, or a component body; write from handlers, `onSettled`, an effect's apply, or `action`s.
- Writes batch per microtask: reads right after a setter return the old value until the next microtask or `flush()`. Call `flush()` before synchronous reads or assertions that need the new value, never inside an `action`.
- Write stores through the draft setter (`setStore(s => { s.user.name = "Ada"; })`), never the exposed proxy. Use `createProjection` for derived keyed stores, `reconcile` to merge fresh data by key, and `snapshot` for a plain untracked copy (mutating it updates nothing).

## Async, mutations, SSR

- Model async derived state with async `createMemo(() => fetchX(id()))`, `createStore(async () => …)`, `createProjection`, or `createDeferred`, not manual loading/error signals.
- Wrap async reads in `<Loading fallback={…}>` (`on={deps}` to re-arm on input changes) and order sibling reveals with `<Reveal>`. Use `isPending(() => …)` and `latest(…)` for transition state.
- `<Errored fallback={(err, reset) => …}>` receives an error accessor (`err()`) and recovers when reset or resolved. It does not catch event-handler or detached async errors; handle those at their own boundaries.
- Coordinate mutations and optimistic UI with `action(function* (…) { … })`, `createOptimistic`, `createOptimisticStore`, `refresh`, `affects`, `until`; abort requests (`AbortController`) when superseded or when their owner is disposed.
- Use `lazy` for justified route or heavy-component splitting and `dynamic(() => …)` for reactive component selection. Measure before adding splitting, virtualization, memoization, throttling, or dependencies.
- SSR: keep server and initial client output consistent. Browser APIs (`window`, `document`, `localStorage`) stay out of module scope and render paths, inside `onSettled`, an effect's apply, `!isServer`, or `clientOnly(() => import(…))`. No per-user mutable module-scope signals or stores on the server. Retain and call the disposer from `render`.
- Render untrusted content as JSX text; `innerHTML` only for trusted or sanitized HTML. Client-exposed environment variables are not secret.

## Router and server functions

Only when `@solidjs/router` or Solid server functions are present; verify installed exports.

- Use `createRouter`, `defineRoute`, `defineRoutes`, caching (`query`, `liveQuery`, `revalidate`), and form mutations (`formAction`, `useSubmissions`) with matching query keys and arguments. Reuse cached queries between preload and component reads where they deduplicate.
- Keep route parameter reads reactive and preloads non-blocking behind `<Loading>`; do not await preloads to gate rendering.
- Keep database access and credentials inside `"use server"` functions, and validate input and enforce authentication/authorization there for every query and mutation; client validation and query keys are not security boundaries.

## Forms

- Follow the native form rules in web-platform; preserve router `formAction` and progressive-enhancement contracts.
- Use field signals or stores only when values drive live reactive consumers (search, conditional UI, dependent fields, live preview, sharing, URL sync, async work). Keep workflow state (submitting, server error, step, submit-attempted) at form level.
- Do not bind `value` to a committed or initial value while typed text lives only in the DOM: another dynamic attribute in the template (`aria-invalid`, a hint) re-runs the binding and erases input (`UNCOMMITTED_INPUT_OVERWRITTEN`). Use `defaultValue` for uncontrolled fields and remount with a keyed `<Show>` to replace saved values; bind `value` only to a draft signal updated from `onInput`.
- JSX `undefined` may still call a numeric DOM property setter (`<progress value={undefined}>` throws in Firefox). Render indeterminate `<progress>` without `value` and determinate progress with a finite number; verify in a real browser when available.

## Verification

- Every bracketed runtime diagnostic is a defect: look it up in the reactivity-diagnostics doc and fix the cause; never suppress it.
- Run the Solid lint config, existing tests, and production client/server builds when applicable; a typecheck alone does not verify reactive or SSR behavior.
- In tests, `flush()` after writes or synthetic events before asserting; cover observable updates, list insert/remove/reorder, loading/error transitions, cleanup, and hydration. Verify scopes and rerun budgets with `@solidjs/diagnostics` (`captureArtifact`, `expectNoDiagnostics`, `expectRerunBudget`, or vitest matchers `toHaveNoDiagnostics`/`toStayWithinRerunBudget`) or `POST /__solid/diagnostics` (`begin`, `end`, `active`, `whyDidRun`, `costs`; needs `diagnostics: true` on `@solidjs/vite-plugin`).
