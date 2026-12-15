# Working with pull requests and reviews

Includes §9 and the review lessons from §12 of the original [`AGENTS.md`](../../AGENTS.md).

## 9. Working with pull requests & reviews

- [Request Copilot review](../workflows/request-copilot-review.yml) requests a
  review when a non-draft PR from a branch in this repository opens, reopens,
  is marked ready, or receives a push. Drafts and fork PRs are skipped.
- A round covers the head commit it reviewed. If you push while a review is
  pending, the workflow can miss the new head. Wait for the pending round to
  finish and compare its `commit_id` with the PR head. If the current head
  still needs a review, rerun `Request Copilot review` or request a round with
  `gh pr edit <number> --add-reviewer @copilot`. Do not post an
  `@copilot review` comment. Verify that the new review covers the current head.
- When addressing review comments: fix + add a regression test, push, then
  **reply to each thread referencing the fixing commit** and **resolve the
  thread** (`resolveReviewThread` via GraphQL). Verify `0` unresolved before
  declaring done.
- Copilot may add "low confidence / suppressed" notes in the review body (not
  as threads) — still evaluate and address them.

---

### Process lessons (apply to every iteration)

- **Verify every review claim empirically before acting on it.** Twice a claim
  turned out to understate the problem, and once the accurate finding was the
  one Copilot filed as _low confidence_ in the review body rather than as a
  thread. Read those too (§9).
- **Prove the net bites.** After fixing, reintroduce the bug and confirm the new
  tests fail. On PR #17 this caught a real hole: the first regression test
  covered only one of the two code paths and passed against the broken build.
- **Sweep for the defect class, not the reported instance.** The comment-mask
  fix surfaced a second case the review never mentioned — one that an existing
  test had pinned as _correct_.
- **The GitHub reviews API misleads in two specific ways.** It is paginated
  (`--paginate` is required), and your own replies are recorded as reviews by
  the repo owner with empty bodies — so a poll must filter on author **and**
  commit.
