# Key design decisions

Moved out of `AGENTS.md` (§4), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 4. Key design decisions (and the reasoning)

1. **Subcommand model, not one flow** (`citty`). Each verb mirrors a real
   migration step and is independently re-runnable.
2. **Rule-based deterministic pipeline.** Every transform is an independent,
   pure `Rule` (`name`, `summary`, `liteSafe`,
   `apply(comment, context) => comment`). Same input → same output. No time,
   randomness, or I/O in the pipeline. Order matters and is fixed in
   [`transformer/rules/index.ts`](../../src/transformer/rules/index.ts).
   A rule sees the comment and the `RuleContext` — never the code the comment
   documents. Where a decision depends on that code, the caller makes it and
   passes the answer in; `RuleContext.removableProperties` is the one case so
   far, and its absence must always mean "change nothing".
3. **Fence-aware, format-preserving edits.** Rules operate through
   [`parser/comment-lines.ts`](../../src/parser/comment-lines.ts) (`mapCommentLines`),
   which hands each rule only the _content_ of a line (after ` * `), never the
   structural scaffolding (`/**`, ` *`, `*/`) and never lines inside triple-backtick
   fences. This is why `@example` code is preserved verbatim. **Never rewrite
   comments with raw regex over the whole string — go through `mapCommentLines`.**
4. **TS Compiler API for extraction**, not regex. `getLeadingCommentRanges`
   yields precise offsets and never matches inside strings/templates.
5. **Text-based, idempotent ESLint patching**, not AST re-print. Preserves the
   author's formatting. Recognizes `defineConfig([…])`, the variadic
   `defineConfig(a, b, c)`, `tseslint.config(…)`, a bare
   `export default [ … ]`, and an array assigned to a `const` that is then
   default-exported; falls back to a copy-pasteable snippet when the shape is
   unknown. The last of those is resolved by the *exported identifier* rather
   than by a pattern, because `const \w+ = [` matches any array and would
   happily pick an unrelated one declared above the real config. Idempotency is gated on a real `import`/`require` of the
   syntax plugin, not a bare substring.
6. **Progressive enforcement by default.** `init` starts `tsdoc-require-2/require`
   at `warn`; `--strict` opts into `error`. `require-param`/`require-returns`
   are **off** by default (they false-positive on interfaces/types/consts).
7. **Non-destructive by default.** Every mutating command supports `--dry-run`
   and shows a unified diff before writing.
8. **Machine-readable output.** `--report=json|md` on every command for CI.
9. **No LLM dependency.** Deterministic templates and name inference only;
   LLM enrichment is an explicit, post-v0.1 opt-in.
10. **Fallible operations return discriminated unions**, not throws
    (e.g. `EslintPatchResult = { ok: true; … } | { ok: false; reason; snippet }`).
    `throw` is reserved for programmer-error invariants.
11. **ESM-only, `typescript` as a runtime dependency** (never bundle the
    compiler — it stays in `build.config.ts`'s `externals`),
    bundle target **< 500 KB gzipped** (CI-gated), heavy deps lazy-imported.
    It was a *peer* dependency until it turned out that only npm auto-installs
    peers: `yarn dlx` resolves in an isolated environment and crashed on
    startup with `Cannot find package 'typescript'`. `pnpm dlx` was fine —
    pnpm 8+ auto-installs peers by default — but that was verified rather than
    assumed, after the first write-up guessed it behaved like Yarn. The peer
    pattern is for plugins that must share the host's instance, and this is not
    one — nothing in the public surface takes or returns a `ts.*` type, so
    there is no instance to share. `src/cli.ts` checks the resolved compiler
    for the classic API before dispatching, so a restructured package fails
    with a sentence instead of a stack trace.

---
