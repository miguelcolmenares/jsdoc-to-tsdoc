# Current state and resuming work

Moved out of `AGENTS.md` (§2 and §11), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 2. Current status (what is shipped)

| Command   | State        | What it does |
|-----------|--------------|--------------|
| `init`    | **shipped**  | Generates/merges `tsdoc.json`, patches the ESLint flat config, reports deps to install. |
| `scan`    | **shipped**  | Read-only inventory of what `convert` would change, plus `--classify`: documentation topology, confidence levels, and the `--fail-on-missing` / `--fail-on-stale` gates. |
| `convert` | **shipped**  | Transforms existing JSDoc comments into TSDoc syntax (14-rule pipeline). |
| `scaffold`| **shipped**  | Generates TSDoc stubs for undocumented exports (the ~80% of real-world work). |
| `escalate`| **shipped**  | Bumps `tsdoc-require-2/require` from `warn` → `error`, gated on a preflight ESLint run. |
| `check`   | **shipped**  | CI gate — validates comments with the official `@microsoft/tsdoc` parser, reports undocumented exports and leftover JSDoc. |

Domains present: `parser`, `scanner`, `transformer`, `scaffolder`, `generator`,
`escalator`, `validator`, `classifier`, `enricher`, `reporter`, `prompter`,
`writer`, `commands`.
Every command in the table above has shipped; v0.1.0's full scope is done and
v0.2.0 is published (see `CHANGELOG.md`).

**Picking work up again?** Go to §11 — it carries what to do next and why, and
§12 carries the decisions and traps behind the code that is already here.

---

## 11. Resuming work after a context reset (read this first)

This section is the handoff. When a session is compacted or a new one starts,
read §2, then this, and you have enough to continue without re-deriving the
state of the repo from its git history.

**Update it as the last step of any iteration that changes what "next up"
means** — together with `CHANGELOG.md` when something ships. An iteration is
not finished until the decisions it produced are written down here — the
context that produced them is gone by the next session.

### The loop we follow

Develop locally → update all docs that describe the change → `/prepare-pr` →
`/create-github-pr` → address review, iterating until a review adds no new
comments → `/finalize-github-pr`. Then pick the next item and repeat.

**Wait for a clean Copilot round before merging, even when the PR looks done.**
PR #19 was deliberately parked for one while the quota was out, and that round
and the two after it each found something — a docstring contradicting the design
it documented, then a Markdown nit whose class turned out to include a broken
`AGENTS.md`. The reviews on #16, #17, #18 and #19 all found defects the author
had missed, including two false-positive classes that survived a deliberate
hunt for exactly those. The cloud alternative (`/code-review ultra`) failed
twice with 30-minute timeouts and cannot be relied on as a substitute.

### Current state

v0.1.0's full scope shipped, dogfooded end-to-end on a 4th real repo
(the reference repo, closed two scaffolding gaps), and published to npm on
2026-08-20. v0.2.0 followed on 2026-08-24: `convert` now proves its own output
is no worse than the input before writing it, the trailing-blank-line cleanup
landed, and `PLAN.md` — the original product-plan document — was retired once
everything in it was either shipped, superseded by `AGENTS.md` and
`CHANGELOG.md`, or filed as a tracked issue. `scan --classify --enrich=copilot|
ollama|anthropic` (#55) followed: opt-in LLM suggestions for the LOW-confidence
and STALE cases classification already finds, with zero effect on the
deterministic pipeline when the flag is absent — see the iteration log.
**1.0.0** is prepared on `release/1.0.0-prep`, calling stable everything
accumulated in `[Unreleased]` since 0.2.1 — five features (#55, #57, #58,
#60, #62) and their fixes — but not yet released: no tag or GitHub Release
has been created, and `publish.yml` fires only on those, never on a merge to
`main`. Nothing is currently in flight.

### Next up

Nothing is scheduled. Five items are deliberately deferred, each as its own GitHub
issue labeled `future` (#54, #56, #57, #59, #61) — [browse the list](https://github.com/miguelcolmenares/jsdoc-to-tsdoc/issues?q=is%3Aissue+is%3Aopen+label%3Afuture)
rather than trusting a summary here to stay in sync with it. Picking one up
means reading its issue for the full context, not just its title. (#58, the
GitHub Action / Bitbucket Pipe wrapper; #60, the escalation-line merge-driver;
#62, `scaffold --members`; and #55, LLM-assisted enrichment — all four shipped,
see the iteration log.) #55's issue named "Anthropic / OpenAI" as one option;
only `anthropic` matches the flag enum it also specified and is what shipped —
an equally-shaped OpenAI provider (`--enrich=openai`) is the one part of it
still open, and has no tracked issue yet.

**#57 is partially shipped and deliberately stays open.** `check` resolves
`tsdoc.json` by nearest ancestor now, so a monorepo can give each package its
own custom tags — see the iteration log for the design and what backward
compatibility required. `init`, `convert`, `scaffold` and `escalate` still
assume one project-wide `tsdoc.json` and one ESLint flat config; extending
them is the part of #57 still open, and it is a harder problem than the part
that shipped — "which flat config applies to which workspace" has no
nearest-ancestor answer the way "which `tsdoc.json` applies to which file"
does.

---
