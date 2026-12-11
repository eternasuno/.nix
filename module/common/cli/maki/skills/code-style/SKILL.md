---
name: code-style
description: Before writing, modifying, refactoring, fixing, testing, or reviewing code, load this skill. It defines the required structure, style, and review rules for architecture decisions, implementation, and read-only or authorized fix-up reviews.
---

# Code Style

One set of standards for design, implementation, and review. Prefer the simplest readable structure and final code that satisfy actual requirements, not the fewest lines or smallest diff.

## Modes and authority

- Design and implementation: resolve responsibilities, contracts, and lifetimes as part of coding; compare meaningful alternatives only for structural decisions. A design-only request does not authorize implementation.
- Review: inspect and report only; no fixes, dependency changes, or configuration changes.
- Review and fix: implement verified improvements within the authorized scope, then validate them.

Apply rules as written, including their conditions and exceptions; `prefer` lists the required choice order. Domain rules override general ones where they say so. Within the affected execution path or inspected scope, rewrite every violation when editing is authorized, even where existing code follows a different convention; in read-only review, report the required rewrite. Do not widen the task into unrelated files to hunt for violations.

Investigate repository-answerable facts yourself. Ask the user about material product uncertainty instead of inventing requirements; choose reversible local technical details from evidence.

## Workflow

1. Establish scope and mode. Read affected code, callers, tests, manifests, installed versions, governing instructions, and decision records when present (`docs/adr/`, `docs/decisions/`, PRDs/specs, `CONTEXT.md`, `DESIGN.md`, `PRODUCT.md`). Preserve unrelated user changes and the Git staging state.
2. Read the matching references below. For review, also read [Review](review.md).
3. Trace relevant behavior, dependencies, data flow, failures, and resource ownership. Reuse suitable existing structure; add abstractions only for current responsibilities, contracts, or consumers.
4. Implement authorized changes or verify review candidates. Preserve security, accessibility, compatibility, data integrity, required error behavior, cancellation, cleanup, side-effect ordering, transactions, and performance constraints.
5. Derive commands and tool versions from repository configuration and its declared development environment. Run cheap checks (build, typecheck, lint, targeted unit tests) before heavier integration or end-to-end checks, proportional to risk. Inspect the final diff, including blank-line rules; distinguish existing failures from regressions.
6. Report checks run and skipped, unresolved risks, and scope limits. Static inspection is not runtime, browser, performance, or security verification.

## References

Read every matching file; they are additive (a Solid form needs general, web-platform, and solidjs, plus typescript or testing when those are changed or reviewed). Each file holds both the rules and the review checks for its domain.

- [general.md](general.md): all code tasks.
- [architecture.md](architecture.md): changing or evaluating a responsibility, contract (including dependency direction), representation, or lifecycle/ownership boundary.
- [simplification.md](simplification.md): requests to simplify or clean up existing code (remove dead code, tests, or defensive checks; deduplicate).
- [testing.md](testing.md): changing observable behavior, tests, coverage, fakes, or behavior-preserving refactors and migrations.
- [go.md](go.md): Go source, tests, modules, or tooling.
- [typescript.md](typescript.md): TS/TSX or JavaScript governed by TypeScript tooling.
- [effect.md](effect.md): code or tests using `effect`.
- [web-platform.md](web-platform.md): HTML, CSS, DOM, forms, browser behavior, accessibility, or browser verification.
- [solidjs.md](solidjs.md): Solid 2.0 components, reactivity, lifecycle, or framework data flow.
- [tailwindcss.md](tailwindcss.md): Tailwind utilities, responsive variants, or configuration.
- [daisyui.md](daisyui.md): daisyUI components, themes, or configuration, or authorized adoption.

Done when authorized changes meet the applicable rules and relevant checks support them, or review findings pass the evidence gate in [Review](review.md); disclose validation limits and remaining risks.
