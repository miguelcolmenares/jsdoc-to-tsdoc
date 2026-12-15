# Testing

Moved out of `AGENTS.md` (§7, the patterns; the quality gates stay in `AGENTS.md`), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 7. Testing

- **Vitest**, colocated in `__tests__/` next to the code (`<module>.test.ts`).
- **Coverage gate**: ≥ 80% global (CI exit-fails below); transformer rules and
  the generator domain sit at ~100%.
- **Pure units** for rules/generators; **temp-dir integration** for anything
  touching the filesystem — build the fixture with `mkdtemp`, clean up in
  `afterEach`, never share mutable state.
- **Command tests** use the established pattern (see
  [`commands/__tests__/init.test.ts`](../../src/commands/__tests__/init.test.ts)):
  a synthetic citty `CommandContext`, a `runHandler(cmd, args)` helper, and a
  `captureStdout` spy. Reset `process.exitCode` in `afterEach`.
