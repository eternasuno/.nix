# Simplification

Read for requests to simplify, clean up, or slim down existing code: removing dead code, tests, or defensive checks, or deduplicating. Writing-time rules live in [general.md](general.md) (helpers, workflows, defensive checks) and [testing.md](testing.md) (removing cases); this file adds the checklist and process for a cleanup pass over existing code.

## Remove

- Dead code: unused exports, parameters, fields, constants, and messages; options every caller passes the same value for (inline the value); branches no caller reaches; production modes only tests use (such as an "unlimited" budget), giving those tests explicit values instead.
- Needless indirection: forwarding wrappers, single-caller helpers or components that read clearly in place, anonymous interfaces restating a named one, parameters carrying a whole object when the callee needs one field it can read itself, return values every production caller discards.
- Redundant tests: a case asserting what another proves at the same or a cheaper layer. Keep the case at the layer that owns the rule (or the one mapped to a spec scenario) and fold any unique assertion into it. Merge end-to-end cases that repeat the same setup into one journey with named steps. Drop assertions of language guarantees, such as mutating a returned copy.
- Defensive checks, only once callers, types, or upstream validation exclude the state on every entry path, including stored data written only through validated paths.

## Keep

- Checks a spec, security boundary (authentication, CSRF, SSRF, resource quotas), or compatibility requirement demands, and decode or protocol integrity checks (general.md, Correctness and failures).
- Splits that keep functions or files within lint limits; re-check the limits before inlining.

## Extract

Extraction follows general.md (Readability and composition): lower cyclomatic complexity, never a merge that adds a branch, shared start and end extracted around a divergent middle, nothing extracted for a few identical lines. Look for same-purpose logic repeated in two or more places that would change together, such as identical list, dialog, or confirmed-delete flows on two pages, one credential comparison used by two auth paths, or a test-harness sequence repeated across files; prefer an existing shared helper or component over a new one.

## Process

1. Review read-only first, split by module. Each finding cites `path:line`, the evidence (callers searched, spec checked), and confidence; drop findings without evidence.
2. Apply verified findings in units with disjoint file ownership.
3. Review the integrated diff independently. When it shows a removed check guarded a real failure, restore the check and its test.
4. Run the full lint, unit, and end-to-end suites. For each deleted test, name the remaining test that covers its behavior.

Done when every removal and extraction has evidence, required checks survive, and the full suites pass.
