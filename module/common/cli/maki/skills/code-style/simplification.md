# Simplification

Consult [SKILL.md](SKILL.md) for helpers, workflows, and defensive checks and [testing.md](testing.md) when removing cases.

## Remove

- Dead code: unused exports, parameters, fields, constants, and messages; options every caller passes the same value for (inline the value); branches no caller reaches; production modes only tests use (such as an "unlimited" budget), giving those tests explicit values instead.
- Needless indirection: forwarding wrappers, single-caller helpers or components that read clearly in place, anonymous interfaces restating a named one, parameters carrying a whole object when the callee needs one field it can read itself, return values every production caller discards.
- Redundant tests: keep equivalent coverage at the owning layer or mapped spec scenario, preserving unique assertions. Merge end-to-end cases only for consecutive steps of one user journey. Independent scenarios stay separate but may share setup helpers. Drop copy assertions only when the language guarantees the copy and the API does not promise it.
- Defensive checks, only once callers, types, or upstream validation exclude the state on every entry path, including stored data written only through validated paths.

## Keep

- Checks a spec, security boundary (authentication, CSRF, SSRF, resource quotas), or compatibility requirement demands, and decode or protocol integrity checks (SKILL.md, Correctness and failures).
- Splits that keep functions or files within lint limits; re-check the limits before inlining.

## Extract

For extraction, follow SKILL.md (Readability and composition). Look for repeated steps that share one contract and change together, such as list, dialog, or confirmed-delete flows on two pages, a credential comparison in two auth paths, or a test-harness sequence across files. Prefer existing shared helpers or components.

## Process

1. Identify candidates by module. Cite `path:line`, evidence (callers, spec), and confidence. Drop unsupported findings. In read-only mode, report and stop.
2. For authorized edits only, apply verified findings in units with disjoint file ownership.
3. Review the integrated diff independently. When it shows a removed check guarded a real failure, restore the check and its test.
4. For each deleted test, name the remaining test covering its behavior.
