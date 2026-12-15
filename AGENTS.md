# AGENTS.md — Technical orientation for AI agents

> **What this file is.** A fast, durable context map so an agent can pick up
> work without re-scanning the whole tree. It captures the _why_ behind the
> architecture, the conventions to follow, and the lessons already learned.
>
> **Where the roadmap lives.** The original product plan (gap analysis, scope,
> phases) was `PLAN.md`, retired once v0.1.0's full scope shipped and
> published — its content is now split across the code and tests (what's
> built), `CHANGELOG.md` (what shipped, and when), and
> [open issues labeled `future`](https://github.com/miguelcolmenares/jsdoc-to-tsdoc/issues?q=is%3Aissue+is%3Aopen+label%3Afuture)
> (what's deliberately deferred). `AGENTS.md` is the _engineering_
> orientation — how the code is shaped and how to extend it safely. When a
> doc disagrees with the code, the code wins; then update whichever doc
> drifted.

---

## 1. Purpose of the repo

`jsdoc-to-tsdoc` is a zero-config CLI (`npx jsdoc-to-tsdoc <command>`) that
migrates a TypeScript project's documentation comments from **JSDoc** to the
**TSDoc** standard, and bootstraps the tooling that keeps them valid.

It exists because the ecosystem has the _pieces_ (`@microsoft/tsdoc` parser,
`eslint-plugin-tsdoc` syntax rule, `eslint-plugin-tsdoc-require-2` presence
rule) but **no tool orchestrates the end-to-end migration** we did by hand
across several real Next.js repos. The workflow it automates is four steps:

```text
init  →  convert  →  scaffold  →  escalate
(bootstrap) (JSDoc→TSDoc)  (stub docs)  (warn→error)
```

---

## Hard rules (a digest; full text and reasons are in the files below)

- **DDD-lite: folder = domain, never tech layer.** No `utils/`, `helpers/`, `services/`. Each domain owns a barrel `index.ts`, its only public contract; import through the barrel (`@/transformer`), never from another domain's internal files (§3).
- **Transforms are pure, deterministic `Rule`s** in a fixed-order pipeline: same input, same output, no time, randomness or I/O (§4 #2).
- **Never rewrite comments with raw regex over the whole string.** Go through `mapCommentLines` (§4 #3).
- **Fallible operations return discriminated unions**, not throws. `throw` is for programmer-error invariants (§4 #10).
- **Non-destructive by default.** Every mutating command supports `--dry-run` and shows a unified diff before writing (§4 #7). `require-param`/`require-returns` stay **off** (§4 #6).
- **ESM-only, `typescript` as a runtime dependency** (never bundled, never a peer), bundle target **< 500 KB gzipped** (§4 #11).
- **A workflow requests a Copilot review on each push to a non-draft PR; do not post `@copilot review`.** A push made while a round is still pending gets no round of its own. After that round lands, re-request (re-run the `Request Copilot review` run, or add the reviewer by API) and check that the latest round's `commit_id` is the head. Detail: [§9](.github/agent-docs/pull-requests-and-reviews.md#9-working-with-pull-requests--reviews).
- **Wait for a clean Copilot round before merging, even when the PR looks done.**
- **The `[Unreleased]` backlog in `CHANGELOG.md` is held on purpose.** Do not bump `version`, push a tag (including the moving `v1` Action tag), create a GitHub Release, or run `publish.yml` by `workflow_dispatch` without the maintainer's explicit go. `.github/workflows/publish.yml` fires on a created GitHub Release or a manual dispatch, never on a merge to `main`.
- **Update [`handoff.md`](.github/agent-docs/handoff.md) as the last step of any iteration that changes what "next up" means.** An iteration is not finished until the decisions it produced are written down there.

---

## 6. Conventions (follow these exactly)

- **Files/folders**: `kebab-case` (`remove-type-braces.ts`). **Exports**:
  `PascalCase` types/interfaces (no `I` prefix), `camelCase` functions/consts,
  `UPPER_SNAKE_CASE` only for module-level frozen config. Filename mirrors its
  primary export (`add-hyphen-separator.ts` → `addHyphenSeparator`).
- **Imports**: absolute `@/…` (never `../../`), ordered node-builtins → external
  → internal → type-only, alphabetized, `import type` for types.
- **TypeScript**: `strict` + `noUncheckedIndexedAccess` + `exactOptionalPropertyTypes`.
  **No `any`. No non-null `!`.** Prove existence or handle `undefined`.
  `readonly` on shared data. Named exports only from library modules (default
  export is reserved for citty command definitions).
- **TSDoc-strict dogfooding**: every exported symbol has valid TSDoc.
  `tsdoc/syntax` and `tsdoc-require-2/require` run at **`error`** over `src/`
  (stricter than what the CLI ships to consumers). Barrels (`index.ts`) and
  `__tests__/` are exempt.
- **SRP / file size**: one module = one responsibility; a file over ~150 lines
  is a smell (command orchestrators are the pragmatic exception).
- **Commits**: Conventional Commits (`feat`/`fix`/`docs`/`refactor`/`test`/
  `chore`/`ci`), **no ticket prefix** (OSS), **no AI-attribution trailers**.
  Branches: `feature/<desc>` or `fix/<desc>`. One reviewable unit per commit.
- **Formatting is Prettier's job for `.ts`/`.json`, and nobody's for `.md`.**
  Markdown is in `.prettierignore` on purpose: Prettier strips the padding
  inside a code span, and this repo's prose is full of spans whose whitespace is
  the subject — the docs describe the content after the ` * ` prefix, which it
  rewrites to `*`, naming a different string. Do not "fix" that ignore.
- **Hooks enforce this locally.** `pre-commit` refuses a direct commit to
  `main`/`master` and runs lint-staged; `pre-push` runs `npm run check` in full,
  dogfood included, in about 11 s. `--no-verify` exists but a bypassed push is a
  push CI will catch anyway.

---

## 7. Testing

- Add a regression test with every bug fix.

**Quality gates (run before every push):**

```bash
npm run typecheck      # tsc --noEmit
npm run lint           # eslint . (includes the TSDoc dogfood)
npm run test           # vitest run   (npm run test:coverage for the gate)
npm run build          # unbuild → dist/  (+ CI asserts the <500 KB gzipped bound)
npm run check:tsdoc    # builds, then runs the CLI's own `check` over this repo
```

`npm run check` chains all of them.

---

## Where the rest lives

The long sections of the old `AGENTS.md` are in [`.github/agent-docs/`](.github/agent-docs/). Open the one that matches the task first. Section numbers cited elsewhere (code comments, `.github/instructions/*`, `CHANGELOG.md`, for example `AGENTS.md §4 decision #10`) keep the old numbering.

| Read when | File | Old section |
|---|---|---|
| You touch module layout, or need a command's data flow | [`architecture.md`](.github/agent-docs/architecture.md) | §3 |
| You need the reason behind a design decision | [`design-decisions.md`](.github/agent-docs/design-decisions.md) | §4 |
| You add or change a command, flag or exit code | [`commands.md`](.github/agent-docs/commands.md) | §5 |
| You write or debug tests | [`testing.md`](.github/agent-docs/testing.md) | §7 |
| You hit a TSDoc, ESLint or idempotency trap | [`lessons-learned.md`](.github/agent-docs/lessons-learned.md) | §8 |
| You open a PR or answer a review | [`pull-requests-and-reviews.md`](.github/agent-docs/pull-requests-and-reviews.md) | §9, and the process lessons at the end of §12 |
| You look for the file that owns a change | [`where-to-look.md`](.github/agent-docs/where-to-look.md) | §10 |
| You start or resume a session | [`handoff.md`](.github/agent-docs/handoff.md) | §2 and §11 |
| You need the history of a decision (newest first) | [`iteration-log.md`](.github/agent-docs/iteration-log.md) | §12 |
| You edit Copilot customization (instructions, skills) | [`copilot-customization.md`](.github/agent-docs/copilot-customization.md) | end of `.github/copilot-instructions.md` |

Path-scoped Copilot rules: `.github/instructions/`. Skills: `.github/skills/`.
