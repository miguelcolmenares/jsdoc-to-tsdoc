# Commands and flags (public surface)

Moved out of `AGENTS.md` (§5), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 5. Commands & flags (public surface)

```bash
npx jsdoc-to-tsdoc init      # bootstrap: tsdoc.json + eslint rules + deps to install
npx jsdoc-to-tsdoc scan      # read-only inventory
npx jsdoc-to-tsdoc convert   # JSDoc → TSDoc
npx jsdoc-to-tsdoc scaffold  # TSDoc stubs for undocumented exports
npx jsdoc-to-tsdoc escalate  # warn → error, gated on a preflight ESLint run
npx jsdoc-to-tsdoc check     # CI gate: validate TSDoc, exit 3 on problems
```

| Flag | Commands | Purpose |
|------|----------|---------|
| `--cwd <dir>` | all | Project directory (default `.`). |
| `--dry-run` / `--preview` | `init`, `convert`, `scaffold`, `escalate` | Show a diff; write nothing. |
| `--strict` | `init` | Start the presence rule at `error` instead of `warn`. |
| `--install` | `init` | Run the detected package manager to install missing dev deps. |
| `--check` | `convert`, `scaffold`, `escalate` | CI mode — exit `3` if anything would change; never writes. |
| `--interactive` / `-i` | `convert`, `scaffold` | Per-file review: accept/skip/edit/quit. Needs a TTY (stdin + stdout); excludes `--dry-run`/`--preview`/`--check`/`--report`. |
| `--syntax-only` | `check` | Only validate comment syntax. |
| `--include-tests` | `check`, `scaffold`, `scan --classify` | Also inspect the test paths `init` exempts. Not on `convert` or the default `scan` inventory — see §12. |
| `--members` | `scaffold` | Also stub each undocumented interface/type-literal member individually, not just the declaration header. Off by default — multiplies boilerplate the way `convert --promote-line-comments` does. |
| `--lite` | `scan`, `convert` | Only `@param`/`@returns` hygiene (`Rule.liteSafe`). |
| `--severity <level>` | `escalate` | Target severity: `error` (default) or `warn`. |
| `--skip-preflight` | `escalate` | Patch without running ESLint first. |
| `--only` / `--exclude <globs>` | `scan`, `convert`, `scaffold`, `check` | Comma-separated include/exclude globs. |
| `--report <fmt>` | all | `json` or `md` to stdout. |
| `--enrich <provider>` | `scan` | Opt-in LLM suggestions for LOW-confidence/STALE cases: `copilot`\|`ollama`\|`anthropic`. Implies `--classify`. Never runs unless passed — see `src/enricher/`. |

**Exit codes:** `0` OK · `1` logic error · `2` parse failure · `3` violations
in `--check` mode.

---
