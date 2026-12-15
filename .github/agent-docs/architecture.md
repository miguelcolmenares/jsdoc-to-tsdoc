# Architecture at a glance

Moved out of `AGENTS.md` (§3), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 3. Architecture at a glance

**DDD-lite: folder = domain, never tech layer.** No `utils/`, `helpers/`,
`services/`. Each domain owns a barrel `index.ts` that is its only public
contract; internal files are private and renameable.

```text
src/
├── cli.ts                # citty entry point + subcommand dispatch (has the shebang)
├── index.ts             # programmatic library surface (re-exports each domain)
├── commands/            # one file per subcommand (citty default export) + convert-file orchestrator
├── parser/              # comment-line traversal, JSDoc→TSDoc tag registry, comment/@property inspection
├── scanner/             # TS-compiler-API comment extraction, export/member inventory, file discovery, globs
├── transformer/         # the deterministic rule pipeline + rules/
├── scaffolder/          # name→prose inference + TSDoc stub rendering for undocumented exports
├── generator/           # init's building blocks: project detection, tag classification, tsdoc.json, eslint patcher
├── escalator/           # escalate's building blocks: preflight ESLint run + rule-severity patch
├── validator/           # check's building block: official @microsoft/tsdoc validation
├── reporter/            # colored diffs, tables, JSON/Markdown output, ANSI colors
├── prompter/            # --interactive per-file review: pure orchestrator + @clack/prompts adapter + $EDITOR launcher
└── writer/              # async file writes
```

**Data-flow of a `convert`:** `scanner.extractJsDocComments` (via
`ts.getLeadingCommentRanges`) + `scanner.collectMemberTargets` (the members of
the declaration under each comment) → for each comment, decide what its
`@property` tags may become, then `transformer.runPipeline` (ordered rules over
the comment text, plus that decision) → `scanner.applyEdits` (one left-to-right
pass over the original text, joined once, mixing comment rewrites with
zero-width member insertions) → `writer` or `reporter`. The shared orchestrator
is [`src/commands/convert-file.ts`](../../src/commands/convert-file.ts) (pure, no
I/O), reused by both `scan` (counting) and `convert` (writing). It is the only
layer holding both the comment and the AST, which is why the `@property`
decision lives there and not in a rule.

**Data-flow of a `scaffold`:** `scanner.collectExportedDeclarations` (via the TS
compiler API — classifies each export, records its insertion offset and indent,
flags existing docs, and for an interface/type-alias also reads its own members
via `scanner.collectMemberDeclarations` — same node, no second parse) →
`scanner.undocumentedDeclarations` → for each, `scaffolder.buildStub` (name
inference + per-kind template) → `scanner.applyEdits` (zero-width insertions,
applied in one left-to-right pass) → `writer` or `reporter`. With `--members`,
every declaration's own undocumented members are additionally stubbed via
`scaffolder.buildMemberStub` (name + declared-type inference — a callback-typed
member gets `@param`/`@returns`, a plain data member gets a noun phrase), each
inserted at its own offset inside the declaration — independent of whether the
declaration's header is itself documented. The shared orchestrator is
[`src/commands/scaffold-file.ts`](../../src/commands/scaffold-file.ts) (pure, no
I/O). Re-exports are skipped; a second run is a no-op (idempotent), members
included.

**Data-flow of an `init`:** `generator.detectProject` (layout) +
`generator.collectProjectTags` (classify tags) → `generator.generateTsdocJson`/
`mergeTsdocJson` + `generator.patchEslintFlatConfig` → `reporter` diffs or
`writer`. See [`src/commands/init.ts`](../../src/commands/init.ts).

**Data-flow of an `escalate`:** `generator.detectProject` (find the flat config)
→ `escalator.updateRuleSeverity` (text patch of the presence rule's severity) →
`escalator.runPreflight` (resolve and run the **project's own** ESLint with the
**project's own** config; collect every `tsdoc-require-2/require` message
regardless of severity) → `reporter` diff or `writer`. Both halves respect an
explicit `off`: the patcher never enables it, and the preflight never overrides
it. See [`src/commands/escalate.ts`](../../src/commands/escalate.ts).

**Data-flow of a `check`:** `validator.createTsdocValidatorResolver` resolves,
per file, the **nearest-ancestor** `tsdoc.json` — walking up from the file's
own directory toward `--cwd`, the same model ESLint's flat config and
`tsconfig.json` use — caching both the walk and the built
`validator.createTsdocValidator` instance per config directory so a project
with one root config (the common case) pays the filesystem/parse cost once,
not per file. The root's own config is still resolved and checked first, on
its own, before any file is discovered — the single-root pre-flight sanity
check this command has always run. Each file's resolved validator then
configures the **official** parser for `commands/check-file.checkSourceText`,
which merges three sources: the official parser's violations,
`scanner.undocumentedDeclarations`, and whether `convert` would still rewrite
the file → `reporter`. Never writes. Exit `3` on problems, `2` when any
`tsdoc.json` in scope — root or nested — is unreadable, before anything is
reported. See [`src/commands/check.ts`](../../src/commands/check.ts) and
[`src/validator/config-resolver.ts`](../../src/validator/config-resolver.ts).

---
