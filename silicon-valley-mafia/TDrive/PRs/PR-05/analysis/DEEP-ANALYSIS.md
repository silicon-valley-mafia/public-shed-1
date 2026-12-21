# PR #5 — deep analysis: temporary PR #3 timing baseline

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/5
- **Title:** `[DO NOT MERGE] PR #3 timing baseline (scratch)`
- **Head/base:** `scratch/pr3-timing` at `44fd5662d66da797778df3a58a6f1a14f37856a1` → `master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- **Audit status:** Complete, with the first 422 inherited records reused from the already-audited PR #3 history and the unique PR #5 commit analyzed separately.
- **Source PR state:** Closed, unmerged, draft, and explicitly marked **DO NOT MERGE**. GitHub metadata reports 423 commits, 133 changed files, +24,914/−69.
- **Exact-history relationship:** Comparing PR #3 head `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a` with PR #5 head `44fd5662d66da797778df3a58a6f1a14f37856a1` returns `diverged`, `ahead_by=1`, `behind_by=1`, and merge base `7c34ae191c3bcf945a80a91be1033a966411efe6`. Thus the two histories share the first 422 commits and have different final commits: PR #3 ends with its dependency-security update, while PR #5 ends with the temporary timing probe.

## Objective and scope

PR #5 is a measurement branch, not a second implementation of URL import. Its PR description states that it is PR #3 plus a temporary timing probe on one WebKit test, intended to compare that test's timing with the PR #2 + PR #3 integration branch (#4). It also says the branch would be closed and deleted. The title and body explicitly warn against merging.

The commit inventory is therefore best understood as 422 commits of shared URL-import feature history (already documented in PR-03) plus one PR-specific replacement commit. PR #5 does not add a second independent 423-commit feature. The source PR's count is 423, and the compare relationship establishes the shared ancestry and the single-commit divergence.

The unique change is confined to `frontend/e2e/biometric.spec.ts`. It instruments the existing Playwright journey for a canceled biometric enrollment whose native cleanup fails. It adds named elapsed-time markers around app boot, opening encryption settings, canceling enrollment, switching language to Hindi, releasing the deferred mocked cleanup error, confirming the Hindi error is rendered and persisted without exposing the private native message, switching to English, reloading, and confirming the English notification detail.

After the final assertions, the test deliberately throws an error containing the collected timing markers. Consequently, reaching the end of the scenario produces a failing test by design. The 90-second timeout is a probe accommodation, not a production runtime timeout.

## Architecture and code impact

- **Runtime / backend:** No runtime package, API, data model, configuration, or backend behavior is changed by the unique PR #5 commit.
- **Frontend production code:** No production frontend module is changed by the unique commit.
- **Test architecture:** One existing Playwright E2E test is augmented with an in-test stopwatch and stage labels. It measures wall-clock elapsed time with `Date.now()`; timings are emitted in the thrown error rather than in a structured report or CI artifact.
- **Shared inherited architecture:** PR #5 carries the same URL-import, acquisition, cloud-share, Telegram post, X/YouTube media, Internet Archive, CLI, resolver, egress-policy, prefetch, retry, and related frontend/backend work already documented in PR-03. This audit does not reclassify that inherited feature set as newly introduced by PR #5. See [PR-03 deep analysis](../../PR-03/analysis/DEEP-ANALYSIS.md) and [PR-03 commit ledger](../../PR-03/commits/COMMITS.md).

## Commit-by-commit patterns

The inherited 422 commits form a common parent history with PR #3. Their individual diffs, rationale and follow-up chains are preserved without rewriting them in this ledger. The only PR-specific delta is commit #423:

1. It extends an existing behavioral E2E scenario rather than creating a standalone benchmark.
2. It adds timestamps at meaningful user-visible and asynchronous boundaries so a slow segment can be isolated.
3. It retains functional assertions before emitting timings, meaning the timing report is only available when the preceding test path completes.
4. It ends with an unconditional throw. This is the deliberate mechanism to surface the measurements in the failure report, but it also makes the test fail on every successful traversal.
5. No commit in PR #5 removes or gates the instrumentation after the measurement; the PR is instead closed as a scratch branch.

## Overall findings and resolution status

| Area | Assessment |
|---|---|
| Shared PR #3 feature history | Inherited unchanged through the shared merge base; feature correctness is assessed in PR-03, not re-audited as new work here. |
| Timing instrumentation | Implemented in source: named elapsed-time markers are added to the selected E2E journey. |
| Timing diagnosis/result | Not established: the commit contains no measured durations, comparison output, or performance conclusion. |
| E2E suite compatibility | Deliberately regressed for the probed test: the unconditional final throw makes the test fail after its assertions pass. |
| Production behavior | Unchanged by the unique PR #5 commit. |
| Merge/resolution | Not a candidate for merge. GitHub reports closed and unmerged; title/body explicitly say DO NOT MERGE. |

The probe achieves the narrow objective of exposing stage timings when the scenario completes, but it does not itself establish whether WebKit is slower, identify a bottleneck, or show a before/after comparison. The branch's deliberate closure is consistent with its scratch purpose; closure is not evidence that the timing issue was resolved.

## Pros, cons, and technical risks

**Benefits**
- Named stage markers make it easier to distinguish application startup, UI navigation, deferred native cleanup, localization persistence, reload, and notification rendering costs.
- Retaining the original expectations means a timing report is emitted only after the scenario's functional checks have passed.
- Increasing the test timeout to 90 seconds reduces the chance that a slower baseline run is cut off before instrumentation completes.

**Costs and risks**
- The final `throw new Error(...)` is unconditional. If the test reaches the last line, the E2E job records a failure even though the preceding functional assertions succeeded. It must not be merged as normal test-suite code.
- `Date.now()` is a wall-clock source and can be affected by clock adjustments; a monotonic elapsed-time source would be more appropriate for precise benchmarking.
- If any earlier assertion or action fails, the final timing string is never emitted, so the probe does not guarantee a useful partial trace on failure.
- A single test and a single run do not provide a statistically meaningful performance comparison. No repeated-run protocol, aggregation, baseline artifact, or CI trend output is added.
- The code does not itself compare PR #3 against PR #4; it merely adds instrumentation to the PR #3 baseline candidate. A separate run and equivalent instrumentation in the comparison branch would be needed for a defensible comparison.

## Validation, CI, reviews, and evidence limits

- The unique commit diff was inspected directly. It changes only `frontend/e2e/biometric.spec.ts`.
- The exact commit workflow-run query returned an empty list, and the combined-status query returned no status entries when checked on 2026-12-21. This means no CI result was observed for that SHA in those queries; it is not a test pass.
- PR #5 issue comments, submitted reviews, and inline review threads were empty when queried.
- No local frontend test, Playwright run, or WebKit timing experiment was executed during this documentation pass.
- The scratch branch name `scratch/pr3-timing` was not resolvable when queried later, consistent with the PR body’s stated branch-deletion plan. The head commit remains available by SHA and was inspected.

## Final disposition

PR #5 is **fully documented as a scratch comparison artifact**, not a production change. Its 423 records are represented by the 422 shared PR #3 commit records plus the unique PR #5 timing-probe record. The probe's timing objective is encoded, but no measured result or bottleneck diagnosis is evidenced. The test is intentionally red if it reaches the final throw. PR #5 remains closed, unmerged, and draft; no approval, merge, reopen, retarget, or ready-for-review action was taken during this documentation task.

See [the commit ledger](../commits/COMMITS.md), [the PR index](../../README.md), and [the project tracker](../../PROJECT-TRACKER.md).