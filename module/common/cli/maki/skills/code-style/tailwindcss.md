# Tailwind CSS

Applies to Tailwind markup, utilities, responsive variants and configuration. Check installed Tailwind and component library versions. Adoption (including CDN), upgrades and migrations require explicit authorization.

- Order of choice: the component library's built-in component, style, or variant; then Tailwind utilities; raw CSS only for demonstrated unsupported requirements, framework configuration, and theme tokens. Accept minor visual differences instead of recreating built-in styles unless an explicit requirement, accessibility, or necessary interaction demands otherwise.
- Prefer built-in spacing, typography, radius, width, and breakpoint scales over custom or near-equivalent arbitrary values, except when behavior requires a distinct breakpoint threshold.
- Do not hide complexity in `@apply`, giant class constants, or sprawling descendant selectors; simplify utilities and extract cohesive components.
- Keep utilities on the element or component that owns the presentation; shared utility styles live in the semantic component owning the visual contract, not copied across consumers. Runtime values (measured sizes, generated anchor names) may use inline CSS variables with static utilities; never construct class names the compiler cannot discover.
- Remove superseded and conflicting classes during migration. Use important utilities only when ordinary utilities or scoped overrides cannot work after inspecting the cascade.
- Use CSS-first configuration for new Tailwind 4 setups; migrate JavaScript configuration only in an explicitly authorized migration.
- Verify the installed compiler generates required utilities, especially arbitrary values and variants. In Tailwind 4, register utility-producing tokens in the matching `@theme` namespace; a variable declared only in a component-library theme generates no utility.

## daisyUI

Only for daisyUI projects or authorized adoption.

- Consult version-matched docs when selecting an unfamiliar component or changing its structure or behavior; search by intended interaction, and for a named component check its docs first.
- Keep the version-matched component structure and adapt examples to project syntax; copied markup does not establish a complete interaction contract.
- Use semantic theme colors with their matching content colors; add no dark-mode overrides to theme-aware colors.
- When wrapping controls, keep filled/semantic hover variants instead of forcing ghost-style hovers on every button. Check idle, hover, focus, invalid + focused, and disabled; remove obsolete version-specific classes instead of masking them with overrides.
- If borders disappear or controls look malformed, inspect computed styles and token dependencies before per-control fixes; in daisyUI 5 custom themes check `--border`, `--depth`, `--noise` alongside color/content pairs.
- For authorized setup: newest release compatible with the project's Tailwind and runtime, project package manager, no duplicate plugin setup, package over CDN unless browser-only; override only required tokens, not copied defaults. Follow the version-matched [installation](https://daisyui.com/docs/install/) and [configuration](https://daisyui.com/docs/config/) docs.
