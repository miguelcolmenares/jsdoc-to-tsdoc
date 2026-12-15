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

## Hard rules (a digest; the full text and the reasons are in the files in the table below)

- **DDD-lite: folder = domain, never tech layer.** No `utils/`, `helpers/`, `services/`. Each domain owns a barrel `index.ts` that is its only public contract; import through the barrel (`@/transformer`), never from internal files (§3).
- **Transforms are pure, deterministic `Rule`s** in a fixed-order pipeline: same input, same output, no time, randomness or I/O (§4, decision 2).
- **Never rewrite comments with raw regex over the whole string.** Go through `mapCommentLines` (§4, decision 3).
- **Fallible operations return discriminated unions**, not throws. `throw` is reserved for programmer-error invariants (§4, decision 10).
- **Non-destructive by default.** Every mutating command supports `--dry-run` and shows a unified diff before writing (§4, decision 7). `require-param`/`require-returns` stay **off** by default (§4, decision 6).
- **ESM-only, `typescript` as a runtime dependency** (never bundled, never a peer), bundle target **< 500 KB gzipped** (§4, decision 11).
- **Copilot review is requested automatically on every push** to an open PR. Do not post `@copilot review` by hand (§9).
- **No release, tag or GitHub Release without the maintainer's explicit go.** The release is deferred on purpose. `publish.yml` fires only on a tag or a GitHub Release, never on a merge to `main` (§11).
- **When a doc disagrees with the code, the code wins**; then update whichever doc drifted.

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

The long sections of the old `AGENTS.md` are plain Markdown files in [`.github/agent-docs/`](./.github/agent-docs/). They load only when you open them, so read the one that matches the task before you start. Section numbers cited elsewhere (code comments, `.github/instructions/*`, `CHANGELOG.md`, for example `AGENTS.md §4 decision #10`) keep the old numbering and the table gives the file.

| Read when | File | Old section |
|-----------|------|-------------|
| You touch module layout, or need the data flow of `convert`, `scaffold`, `init`, `escalate` or `check` | [`architecture.md`](./.github/agent-docs/architecture.md) | §3 |
| You change behaviour and need the reasoning behind a design decision (numbered 1 to 11) | [`design-decisions.md`](./.github/agent-docs/design-decisions.md) | §4 |
| You add or change a command, a flag or an exit code | [`commands.md`](./.github/agent-docs/commands.md) | §5 |
| You write or debug tests (patterns, coverage gate, command-test helpers) | [`testing.md`](./.github/agent-docs/testing.md) | §7 |
| You hit a TSDoc, ESLint or idempotency trap, or want the real-world migration findings | [`lessons-learned.md`](./.github/agent-docs/lessons-learned.md) | §8 |
| You open a PR, answer a review, or check a review thread | [`pull-requests-and-reviews.md`](./.github/agent-docs/pull-requests-and-reviews.md) | §9 and the process lessons at the end of §12 |
| You look for the file that owns a change | [`where-to-look.md`](./.github/agent-docs/where-to-look.md) | §10 |
| You start a session or resume after a context reset (shipped state, deferred work, what is next) | [`handoff.md`](./.github/agent-docs/handoff.md) | §2 and §11 |
| You need the history of a decision or a trap that cost time (newest first) | [`iteration-log.md`](./.github/agent-docs/iteration-log.md) | §12 |
| You edit Copilot customization (scoped instruction files and skills) | [`copilot-customization.md`](./.github/agent-docs/copilot-customization.md) | the end of `.github/copilot-instructions.md` |

Path-scoped Copilot rules stay in `.github/instructions/*.instructions.md`. Skills stay in `.github/skills/`.
