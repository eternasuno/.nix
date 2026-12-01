# daisyUI

Applies to daisyUI components, markup, themes, or configuration, or authorized adoption; read with [tailwindcss.md](tailwindcss.md), whose choice order (library component first) applies. Check installed daisyUI/Tailwind versions; a component edit does not authorize installation, upgrades, CDN adoption, or configuration migration, and the library preference never justifies installing it.

- Start from the daisyUI component matching the required behavior. Consult version-matched docs when selecting an unfamiliar component or changing its structure or behavior; search by intended interaction, and for a named component check its docs first.
- Keep the version-matched component structure and adapt examples to project syntax; copied markup does not establish a complete interaction contract.
- Use semantic theme colors with their matching content colors; add no dark-mode overrides to theme-aware colors.
- When wrapping controls, keep filled/semantic hover variants instead of forcing ghost-style hovers on every button. Check idle, hover, focus, invalid + focused, and disabled; remove obsolete version-specific classes instead of masking them with overrides.
- If borders disappear or controls look malformed, inspect computed styles and token dependencies before per-control fixes; in daisyUI 5 custom themes check `--border`, `--depth`, `--noise` alongside color/content pairs.
- For authorized setup: newest release compatible with the project's Tailwind and runtime, project package manager, no duplicate plugin setup, package over CDN unless browser-only; override only required tokens, not copied defaults. Follow the version-matched [installation](https://daisyui.com/docs/install/) and [configuration](https://daisyui.com/docs/config/) docs.
