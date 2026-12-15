# Working with pull requests and reviews

Moved out of `AGENTS.md` (§9, and the process lessons that closed §12), text unchanged. Start from [`AGENTS.md`](../../AGENTS.md).

## 9. Working with pull requests & reviews

- **Copilot review is requested automatically on every push** to an open PR by
  `.github/workflows/request-copilot-review.yml`, which is live on `main`.
  **Do not post `@copilot review` by hand.** Push, then wait: the workflow
  appears as the `Request Copilot review` check, and the round follows. Manual
  comments add nothing — three of them on PR #19 produced no round at all, and
  the wait was the same either way.
- A round is tied to the commit that was head when it ran, so a push during a
  review means the next round covers the newer commit, not that the pending one
  was lost.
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
  commit. Also: Copilot reviews the commit that was head when it ran; pushing
  afterwards does **not** re-trigger it, you must re-request explicitly.
