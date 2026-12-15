# Copilot customization

Moved out of `.github/copilot-instructions.md`, text unchanged except the relative links. Start from [`AGENTS.md`](../../AGENTS.md).

## Agent customization

Repository-scoped agent guidance, as path-specific
`.github/instructions/*.instructions.md` files (`applyTo` frontmatter globs)
rather than growing `.github/copilot-instructions.md`, plus reusable skills for the recurring
tasks.

- [x] **Architecture** — [`architecture.instructions.md`](../instructions/architecture.instructions.md)
      (`applyTo: "src/**"`): DDD domains, barrel contract, the rule-pipeline
      model, discriminated-union error handling, when to add a domain vs a file.
- [x] **TSDoc gotcha catalog** — [`tsdoc-gotchas.instructions.md`](../instructions/tsdoc-gotchas.instructions.md)
      (`applyTo: "src/**/*.ts"`): `mapCommentLines` usage and every `tsdoc/syntax`
      breaker this project has actually hit, with the rule that handles each.
      General writing/commit-message policy already lived in
      [`documentation-language.instructions.md`](../instructions/documentation-language.instructions.md) —
      [`tsdoc-gotchas.instructions.md`](../instructions/tsdoc-gotchas.instructions.md) is the deeper technical reference the two together replace.
- [x] **Testing** — already covered by [`tests.instructions.md`](../instructions/tests.instructions.md)
      (`applyTo: "**/*.test.ts"`): Vitest patterns, temp-dir fixtures, the
      command test harness.
- [x] **Reviews** — already covered by [`github-workflow.instructions.md`](../instructions/github-workflow.instructions.md)'s
      "Pull-request reviews" section: triaging comments, reply + resolve
      threads, thread vs. conversation-comment distinction. No separate file
      needed — the content already existed under a broader-scoped one.
- [x] **`add-transformer-rule` skill** — [`.github/skills/add-transformer-rule/`](../skills/add-transformer-rule/SKILL.md):
      write, register, and test a new conversion rule.
- [ ] **Remaining skills**: a `scaffold-template` skill (add a new export-kind
      stub to `scaffolder/`) and an `add-subcommand` skill (wire a new citty
      command through `commands/`). Follow `add-transformer-rule`'s structure
      once a real need for either comes up — write, register, test, verify.

References: VS Code
[custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
and [agent skills](https://code.visualstudio.com/docs/agent-customization/agent-skills);
GitHub
[repository instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions).
