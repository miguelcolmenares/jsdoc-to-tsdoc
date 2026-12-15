# Lessons learned

Moved out of `AGENTS.md` (§8), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 8. Lessons learned

### From the real-world migrations (inform features)

- **Scaffolding missing docs is ~80% of the work** — the tool must _generate_
  stubs, not just convert. This is why `scaffold` is the highest-value pending command.
- `@module` is pervasive → `@packageDocumentation` (biggest single batch).
- `require-param`/`require-returns` produce hundreds of false positives on
  interfaces/types/consts → **keep them `off`**.
- `warn → error` progression is a first-class workflow, not a workaround. The
  only line that ever conflicts on long-lived branches is the rule severity.
- `tsdoc/syntax` is stricter than expected. Common breakers to handle: literal
  `{…}` in prose, `@pkg` / `@/alias` names, `>` in breadcrumbs, `@layer`/`@graph`,
  arrow fns and emails in un-fenced `@example`, `@param [x=1]` optional brackets,
  `@param obj.prop` dot notation, `@property` blocks — only sometimes redundant,
  see the iteration log. (Full catalog in
  [`tsdoc-gotchas.instructions.md`](../../.github/instructions/tsdoc-gotchas.instructions.md)
  and the boilerplate's `TSDOC_IMPLEMENTATION_PLAN.md`.)
- **`scan --classify`'s "Valid TSDoc" is not "passes `check`".** Classification
  only compares documented `@param`/`@returns`/`@typeParam` against the
  signature — it never runs the comment through the `@microsoft/tsdoc` parser
  `check` uses. A file with an unescaped `>` in prose was reported `valid` /
  HIGH confidence, "ready for `convert`", while `check` (and real
  `tsdoc/syntax` lint) both failed it. See [`image-optimizer`](./iteration-log.md#image-optimizer--the-5th-real-repo-and-what-it-exposed).
- **`init`'s custom-tag scan doesn't know what `convert` already knows.** A
  legacy tag `convert` will delete outright (`@class`, `@function`, `@enum`, …)
  still gets reported as "unknown — register or remove", asking for a decision
  the very next command in the documented workflow already makes
  deterministically.

### From building the CLI (inform how to code here)

- **Idempotency must key on real intent, not substrings.** The ESLint patcher
  first no-op'd on _any_ `"eslint-plugin-tsdoc"` occurrence, which false-matched
  `eslint-plugin-tsdoc-require-2` and comments. Match an actual import/require.
- **Treat parsed JSON as hostile.** `mergeTsdocJson` must reject arrays/
  primitives and tolerate malformed `tagDefinitions` entries (`null`, missing
  `tagName`) without throwing.
- **Every advertised flag must be implemented.** `--report=md` was documented
  before it existed; keep flag surface and behavior in lockstep across commands.
- **Machine-readable fields should carry usable data**, not booleans whose name
  implies content (`eslintManualSnippet` now emits the snippet text or `null`).
- These all surfaced via **Copilot PR review** — see §9.

---
