# PR #18 — deep analysis

## Executive conclusion

PR #18 is a **closed, draft, unmerged CI-only staging PR**, titled “CI only: bug fixes round 3 (do not merge)”. Its body says it stages changes for `integration/pr2-pr3`, explicitly says not to merge, and says it is closed after its changes move to the integration branch. Exact-head Actions history includes a run on that integration branch; this does not establish a merge into master or production.

The PR has two incremental commits (#1074–#1075). Commit #1074 is an exact repository-tree replay of PR #17's final head: its tree SHA is identical, and its 67 changed paths are exactly the union of PR #17 commits #1074–#1077. It consolidates those changes into one commit without adding tree content. Commit #1075 adds the actual PR #18 delta: WebDAV pending empty-file visibility and ordering, hard-delete post-commit continuation, Android folder-picker generation ownership and notification-action delivery, plus channel E2E mock corrections.

**Incremental documentation is complete 2/2.** The common prefix contains 1,073 source commits and 1,072 detailed records; adding the two PR #18 entries yields **1,074/1,075 cumulative coverage**. One unmatched SHA inherited from PR #8 remains unresolved.

**CI is not green at workflow level.** Exact-head run #553 is marked failure, although its 12 jobs contain nine successes, two cancellations and one skip, with zero failed jobs reported by the failed-job log query. A second run #554 on the same head SHA and `integration/pr2-pr3` branch was cancelled, with eight successful jobs and four cancellations. Neither run is an all-green complete matrix.

**Disposition:** historical CI-only evidence. Do not merge this PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#18](https://github.com/silicon-valley-mafia/TDrive/pull/18) |
| Title | CI only: bug fixes round 3 (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-bugfix-3` — `05b5435378ec766fadf4dbeae2aba6f14f27396f` |
| Master-to-head compare | 1,075 commits; 647 changed files; +79,266 / −2,458 |
| PR #17 head → PR #18 head | Diverged; PR #18 ahead 2 / behind 4 |
| Merge base | `433987b463e2fb440a965d819592cd9e5bacc101` — PR #17 commit #1073 |
| Created / closed | 2026-12-16 22:56:13 / 23:07:38 UTC |

PR #18 branches from PR #17 commit #1073, not PR #17's final head. PR #17 commits #1074–#1077 are outside PR #18's ancestry. PR #18 replaces them with a consolidated #1074, then adds #1075.

### Exact tree replay in commit #1074

PR #18 #1074 `cbc8692236fdf06eaa2960df69e1280b84110673` has tree SHA `c662da7fe3d857dc341a28a1c4dbfb62f5eb4f9e`, exactly the same as PR #17 HEAD `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267`. A path inventory confirms that its 67 changed paths are exactly the union of PR #17 commits #1074–#1077, with no missing or additional path. This is a **tree-identical consolidation/replay**, not a new implementation. It remains part of PR #18's own branch history and is documented below.

The new PR #18 behavior is in #1075 `05b5435`, which modifies 11 files (+644 / −68).

### Cumulative ledger accounting

The master-to-merge-base compare contains 1,073 commits. The inherited documentation covers 1,072 of those, preserving the unmatched SHA from PR #8. Adding the two PR #18 branch-specific records gives **1,074 detailed records against 1,075 source compare commits**.

## Commit #1074 — exact replay of PR #17's final head

This commit is titled “fix: verified backend, mobile and frontend bugs”, with **67 files (+1,414 / −181)**. Its tree is identical to PR #17's final head. The 67 paths are exactly PR #17 commits #1074–#1077 combined.

Its content consolidates credential-path errors, daemon lifecycle/cancellation, folder-name ambiguity, Matroska SeekHead handling, projection and mount resolution, WebDAV atomic create/resume, mount-write recovery, login-generation isolation, encryption-create serialization, rendition caching, deletion reconciliation, MIME-aware scan spool, Telegram media connection scope, Android lifecycle/Downloads/secure-preference/backup changes, iOS bridge origin restriction, Windows installer path correction, drive-pinned trash, Downloads-only sharing, frontend move/auth/preview/prefetch/modal/viewer changes, and their tests.

No distinct functionality is attributed to this replay. See [PR #17's deep analysis](../../PR-17/analysis/DEEP-ANALYSIS.md) and [commit ledger](../../PR-17/commits/COMMITS.md) for the original implementation and regression-test review.

## Commit #1075 — pending WebDAV creates, hard delete, Android picker/notifications

This commit is titled “fix: pending mount creates, hard delete after commit, Android pick ids and notification actions, strict channels e2e”. It modifies **11 files (+644 / −68)**.

### WebDAV pending empty-file visibility and namespace ordering

The mount already defers a brand-new zero-byte PUT for a short grace window. This accommodates clients (the code comments specifically describe macOS WebDAV behavior) that first create an empty placeholder and then issue a second PUT with the actual content. If the follow-up arrives, the placeholder is superseded; otherwise the grace-period reaper commits a deliberate empty file.

The pending-create store now tracks in-flight commits with completion channels. The new `flush(ctx, path)` commits pending entries at the path or below it and waits for commits already in flight. MOVE flushes both source and destination before invoking the write coordinator. This is intended to ensure a just-created empty file exists before a dependent rename and cannot be committed later at the old path.

Pending entries are made visible before remote commit:
- Direct PROPFIND returns a synthetic file entry for a pending path.
- Depth: 1 PROPFIND includes pending empty-file children in the parent listing.
- GET returns the empty representation (200 with an empty body).
- PROPPATCH accepts the pending resource without forcing early commit.

Tests added:
- `TestServeMOVECommitsPendingEmptyCreateBeforeMoving` asserts coordinator ordering (PUT old path before MOVE), `If-None-Match: *`, and no later reaper commit at the old path.
- `TestServePROPPATCHAcceptsPendingEmptyCreate` verifies metadata updates are accepted while the placeholder remains deferred.
- `TestServeReadsSeePendingEmptyCreate` checks direct PROPFIND, parent Depth: 1 listing and GET before remote commit, without triggering an early PUT.

**Residual failure-observability gap:** flush waits for a deferred commit callback to finish, but that callback returns no error. `commitDeferredEmptyCreate` logs a failed Put and returns; flush then proceeds to MOVE. The new ordering test covers a successful placeholder commit, not a failed deferred PUT. MOVE may subsequently fail because the source was not created, but the flush API itself does not report the earlier failure to its caller. This is a test/operational limitation, not a proven data-corruption defect.

### Hard-delete post-commit work is no longer maintenance-timeout bounded

After a hard-delete remote namespace mutation is committed, planning/import, Telegram body deletion and finalization can scale with the deleted tree. `confirmCommitted` now detects `MutationHardDelete` and resumes hard delete with `context.WithoutCancel(ctx)` instead of routing post-commit work through the fixed maintenance timeout.

The durable `StateRemoteCommitted` journal transition still uses the maintenance context. Once that marker is durable, the slow post-commit stages are not cut off by the caller's deadline/cancellation; a remote failure is expected to leave the journal at its latest checkpoint for retry or recovery.

`TestCoordinatorHardDeleteBodyStagesAreNotBoundedByMaintenanceTimeout` uses 150 message IDs (two deletion batches) and a fake remote that rejects deadline-bearing contexts. It asserts both body batches, exactly one finalization and a terminal `StateDone` journal record.

Trade-off: once remote deletion is committed, the caller no longer controls the lifetime of post-commit cleanup. This improves completion reliability for large trees but makes journal checkpoints and recovery essential if remote cleanup later fails.

### Android folder-picker IDs are scoped to a pick generation

The previous Android bridge kept one mutable tree URI, cache and ID→file map. A new folder pick replaced those values. A late upload from the previous pick could present an old manifest ID and accidentally resolve it against the new tree, potentially uploading a different document at the same numeric index.

The bridge now creates a `FolderPick` for each picker generation:
- Manifest IDs carry `g<generation>:<index>`.
- Each pick owns its URI tree, cache directory and file map.
- Only the current pick answers new materialization requests. A stale ID from a replaced generation is rejected rather than looked up against the newer tree.
- A replaced pick retains its URI permission/cache while copies already staged from it are outstanding.
- `releaseFiles` maps IDs back to current or retired picks, releases cache slots and removes staged references. A retired pick releases its permission/cache once no staged files remain.

The frontend Android upload-window function releases the entire ID window in a `finally` block, including when materialization or upload fails. This provides the cleanup path for staged IDs if a batch encounters a stale-pick error partway through materialization.

### Android notification actions wait for the page and respect Android 12+

Problem-notification buttons now use an Activity PendingIntent that opens TDrive to the associated route and carries the action ID plus notification-dismiss ID. The Activity waits for the WebView page to load before dispatching the action, so the page's event listeners are mounted. After dispatch succeeds, it removes the extras and dismisses the problem notification. Delivery is retried from page-finished, new-intent and resume paths while the action remains attached to the Intent.

The broadcast receiver remains for actions that can be dispatched while the page is alive. If an action cannot be delivered, it no longer dismisses the problem row prematurely. On Android 12 (API 31) and later, the receiver does not try to start an Activity from the notification-triggered broadcast; the separate Activity PendingIntent is used for problem actions that must bring the app to the foreground. Older Android versions retain the route fallback.

This avoids losing an action before the WebView is ready, removes stale retry/problem rows only after delivery, and adapts to the Android 12+ notification-trampoline restriction.

### Channel E2E strict-mock updates

`frontend/e2e/channels.spec.ts` uses `test` and `expect` from the Wails mock helper and adds missing mock responses (including `Haptic`, `ListChannelMedia` and `GetMediaStats`) to existing channel picker/media/mobile tests. This aligns E2E cases with the bridge contract; it does not itself add production channel behavior.

## CI and review evidence

### Exact scratch-branch run #553

[Actions run #553 / ID 49926127898](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49926127898) uses the exact PR #18 head SHA `05b5435378ec766fadf4dbeae2aba6f14f27396f`, branch `scratch/stage-bugfix-3`, event `pull_request`; it completed at 2026-12-16 23:26:47 UTC.

- Workflow conclusion: **failure**.
- Twelve jobs: **9 success, 2 cancelled, 1 skipped**.
- The failed-job log query explicitly returned **0 failed jobs** out of 12. The workflow-level failure cause is not visible in the available Actions records; do not call the run all-green.
- Successful jobs: targeted race detector; iOS simulator/device archive; Windows Wails/CLI/installer; Linux Wails/AppImage smoke; Tests and frontend build (frontend typecheck/lint/coverage/build, Go tests/vet and media packaging tests); Browser frontend contracts; Android arm64; Static and vulnerability analysis (`staticcheck` and `govulncheck`); Generated bindings.
- Cancelled: WebKit media contracts and Wails macOS/arm64. Skipped: Windows Store sideload package.
- Uploaded artifacts: [iOS simulator, ID 17059871307](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49926127898/artifacts/17059871307), [AppImage smoke, ID 17059407131](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49926127898/artifacts/17059407131), [Android arm64, ID 17059041538](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49926127898/artifacts/17059041538), and [Windows amd64, ID 17058623266](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49926127898/artifacts/17058623266).

### Exact-head integration-branch run #554

[Actions run #554 / ID 49928170517](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49928170517) uses the same exact head SHA, but its head branch is `integration/pr2-pr3`. It completed with conclusion **cancelled**.

- Twelve jobs: **8 success, 4 cancelled**.
- Successful: Static/vulnerability analysis; Browser frontend contracts; WebKit media contracts; Generated bindings; Android arm64; Windows Wails/installer; targeted race detector; Tests and frontend build.
- Cancelled: Wails macOS/arm64; iOS build; Linux Wails (AppImage smoke was cancelled after app build); Windows Store package.
- Uploaded artifacts: Android arm64 ID `17060120302` and Windows amd64 ID `17059409656`. No AppImage or iOS artifact from this run.

This is evidence that the exact commit tree was staged and exercised on the named integration branch. It does not show a merge into master or release.

### Review and audit limits

- PR review submissions = 0 (review-submission pagination completed).
- Issue comments = 0.
- Review-thread retrieval returned no entries but its pagination check failed, so complete absence of review threads is not asserted.
- No local tests were run during this documentation audit.

## Risks, limitations and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; explicitly CI-only staging. Exact head also ran on `integration/pr2-pr3`, but no master/production merge is established. |
| Ancestry/replay | #1074 is tree-identical to PR #17 HEAD and consolidates its #1074–#1077 commits. It is not new implementation. |
| WebDAV pending empty creates | Pending resources become visible to GET/PROPFIND/PROPPATCH, and MOVE attempts to commit pending source/destination entries first. Flush does not receive deferred commit errors; failed placeholder commits are logged, and the MOVE-order test covers the success path. |
| Hard-delete cleanup | Post-commit work is detached from caller cancellation and maintenance timeout after the durable commit marker; recovery depends on journal checkpoints. |
| Android picker | Generation-scoped IDs prevent an old manifest from resolving against a newly picked tree. Retired grants/caches stay alive only while staged copies remain. |
| Android notification actions | Problem actions wait until the WebView is ready; notification dismissal occurs only after delivery. Android 12+ uses Activity PendingIntent rather than starting an Activity from a receiver. |
| CI | Run #553 workflow reports failure but zero failed jobs are reported; two cancelled / one skipped. Run #554 on integration branch is cancelled (8 success / 4 cancelled). Neither is an all-green full matrix. |
| Inherited inventory | One compare SHA remains unmatched in the common prefix inherited from PR #8. |

**Final disposition:** PR #18's two-commit incremental suffix is documented 2/2. Commit #1074 is an exact tree replay of PR #17's final head; commit #1075 adds WebDAV pending-create visibility/ordering, hard-delete post-commit execution, Android picker-generation identity and notification-action delivery, plus channel E2E mock updates. Cumulative documentation coverage is 1,074/1,075, preserving the inherited unmatched SHA. Exact-head run #553 is marked failure despite zero failed jobs being reported; run #554 on `integration/pr2-pr3` was cancelled. PR #18 remains closed, unmerged and explicitly DO NOT MERGE.