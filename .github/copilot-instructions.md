# Copilot repository instructions — jsdoc-to-tsdoc

These instructions apply to every Copilot request in this repository. They are a
concise summary; the full engineering context lives in
[`AGENTS.md`](../AGENTS.md). Read it before non-trivial work instead of
re-scanning the tree. Deliberately deferred future work is tracked as GitHub
issues labeled `future`, not a roadmap document.

## What this project is

A zero-config CLI (`npx jsdoc-to-tsdoc <command>`) that migrates a TypeScript
project's doc comments from **JSDoc** to the **TSDoc** standard and bootstraps
the ESLint tooling that keeps them valid. Workflow: `init → convert → scaffold →
escalate`, plus the `check` CI gate. Every command has shipped. Pure Node CLI,
ESM only. `typescript` is a runtime **dependency**, never bundled and never a
peer — only npm auto-installs peers, so as a peer the CLI could not run under
`yarn dlx` or `pnpm dlx` at all.

## Where the rules live

- **Hard rules, conventions, quality gates and commit policy:** [`AGENTS.md`](../AGENTS.md).
- **Architecture, design decisions, commands, testing, reviews:** the files in [`.github/agent-docs/`](./agent-docs/), listed by task in `AGENTS.md`.
- **Path-scoped rules:** [`.github/instructions/`](./instructions/). **Skills:** [`.github/skills/`](./skills/).
- **Customization catalog (scoped files, skills, what is left to do):** [`copilot-customization.md`](./agent-docs/copilot-customization.md).
