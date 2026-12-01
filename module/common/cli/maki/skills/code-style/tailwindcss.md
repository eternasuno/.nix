# Tailwind CSS

Applies to Tailwind markup, utility classes, responsive variants, or configuration, with or without a component library. Preserve the installed version; styling work does not authorize adopting, upgrading, or migrating Tailwind.

- Order of choice: the component library's built-in component, style, or variant; then Tailwind utilities; raw CSS only for demonstrated unsupported requirements, framework configuration, and theme tokens. Accept minor visual differences instead of recreating built-in styles unless an explicit requirement, accessibility, or necessary interaction demands otherwise.
- Prefer built-in spacing, typography, radius, width, and breakpoint scales over custom or near-equivalent arbitrary values. Use built-in breakpoint variants unless behavior requires a distinct threshold.
- Do not hide complexity in `@apply`, giant class constants, or sprawling descendant selectors; simplify utilities and extract cohesive components.
- Keep utilities on the element or component that owns the presentation; shared utility styles live in the semantic component owning the visual contract, not copied across consumers. Runtime values (measured sizes, generated anchor names) may use inline CSS variables with static utilities; never construct class names the compiler cannot discover.
- Remove superseded and conflicting classes during migration. Use important utilities only when ordinary utilities or scoped overrides cannot work after inspecting the cascade.
- Use CSS-first configuration for new Tailwind 4 setups; migrate JavaScript configuration only in an explicitly authorized migration.
- Verify the installed compiler generates required utilities, especially arbitrary values and variants. In Tailwind 4, register utility-producing tokens in the matching `@theme` namespace; a variable declared only in a component-library theme generates no utility. Compiler success does not prove rendering or interaction.
