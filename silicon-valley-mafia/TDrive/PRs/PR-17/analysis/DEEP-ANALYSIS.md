# PR #17 — deep analysis

## Executive conclusion

PR #17 is a **closed, draft, unmerged CI-only staging PR**, titled “CI only: bug fixes round 2 (do not merge)”. Its body says it stages changes for `integration/pr2-pr3`, explicitly says not to merge, and says the PR is closed after its changes move to the integration branch. This audit does not independently verify that transfer.

The PR has five incremental commits (#1073–#1077). It branches from PR #16's locale commit, not PR #16's final head. The first commit replays PR #16's final bug-fix commit: all 29 changed-file paths, resulting blob SHAs and patches match exactly. The next three commits add new auth/daemon/media/mount, projection/services/sync/Telegram, and Android/iOS/Windows/frontend fixes. The final commit supplies a missing thumbnail-cache fixture in one test.

**Incremental documentation is complete 5/5.** The common prefix contains complete SHA coverage, 1,072/1,072, including PR #8's supplemental source-position #698 entry; with five PR #17 entries cumulative coverage is **1,077/1,077**.

**Actions run #551 is marked failure overall, but its 12 reported check-runs contain eight successes, three cancellations and one skip—no check-run is explicitly marked failed.** Every job that completed with a success conclusion passed, including Go tests/vet, frontend tests/build, targeted race tests, static/vulnerability analysis, generated bindings, Android, Linux Wails/AppImage smoke and Windows Wails/installer. The reason for the workflow-level failure conclusion is not visible in the retrieved job/check-run records, so the run is not called green.

**Disposition:** historical CI-only evidence. Do not merge this PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#17](https://github.com/silicon-valley-mafia/TDrive/pull/17) |
| Title | CI only: bug fixes round 2 (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-bugfix-2` — `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267` |
| Master-to-head compare | 1,077 commits; 642 changed files; +78,622 / −2,390 |
| PR #16 head → PR #17 head | Diverged; PR #17 ahead 5 / behind 1 |
| Merge base | `697ba6f4799dd659f9aabf5d9bfe13b0caec7bb3` — PR #16's locale commit |
| Created / closed | 2026-12-16 21:47:44 / 22:33:01 UTC |

The merge base is commit #1071 in PR #16's branch-local ledger (the consolidated desktop locale update). PR #16's later bug-fix commit #1072 (`0242914`) is **not** an ancestor of PR #17. PR #17 instead starts with its own #1073 (`433987b`), whose 29 modified/added file paths, resulting blob SHAs and patch content were compared with PR #16 #1072 and match exactly. This is a replay of the earlier bug-fix change, not an additional independent implementation.

PR #17's incremental suffix is #1073–#1077: #1073 replays the bug-fix patch; #1074 adds auth/daemon/media/mount fixes; #1075 adds projection/services/sync/Telegram fixes; #1076 adds Android/iOS/Windows/frontend fixes; #1077 adds a one-line test fixture correction.

### Cumulative ledger accounting

The exact master-to-merge-base comparison contains 1,072 commits, all of which now have source SHA records, including PR #8's supplemental source-position #698 entry. PR #16's locale commit is inherited, while its non-ancestor #1072 bug-fix commit is excluded. Adding PR #17's five branch-specific records produces 1,077 detailed SHAs against the 1,077-commit master-to-head compare.

## Commit #1073 — exact replay of PR #16's bug-fix patch

This commit changes 29 files (+918 / −96). A direct comparison with PR #16 commit `0242914` found the same 29 paths, resulting file blob SHAs and patch text. It restores the PR #16 bug-fix work on this branch after PR #17 diverged at the earlier locale commit.

The replay covers source-copy cancellation and cleanup, folder-copy resume totals, URL import and CLI JSON/destination/cancellation semantics, browser retry persistence and failed-prefetch refetch, cache settings rollback and portable-mode restart hint, refreshed password-reset configuration, SQLite WAL/SHM cleanup on full logout, and safe Telegram message-ID attribution. Full behavior/test details are in [PR #16's analysis](../../PR-16/analysis/DEEP-ANALYSIS.md) and [ledger](../../PR-16/commits/COMMITS.md).

## Commit #1074 — auth, daemon, media and mount hardening

This commit modifies **19 files (+470 / −42)**.

Credentials now fail cleanly when the data directory cannot be resolved, rather than treating an error string as a filesystem path. A regression test blocks the expected data-directory locations and verifies save/load fail without leaking an `imp_config.json` into the working directory.

If logout has already closed the daemon engine and made the mount lifecycle terminal but persistent user-data removal then fails, the daemon schedules its own stop. Daemon connection reads now observe shutdown without waiting for the full idle-read timeout. The streaming dispatcher keeps the stream mutex held by the handler goroutine until the handler actually exits, rather than releasing it when the outer drain wait times out; this avoids overlapping a still-running handler that may emit global events.

The daemon folder-path resolver rejects duplicate sibling names as ambiguous instead of silently picking the first. The Matroska/WebM probe seeks back to the element after a nested/late SeekHead. The projection mount resolver returns not found when a dirent remains but the live file row has disappeared.

Deferred empty WebDAV create now carries an atomic `If-None-Match: *` precondition, closing the race between its preliminary Stat and commit. The resume store prepares/seeds new buffers outside its main mutex and safely discards an unregistered buffer on concurrent winner or store Close. Mount-write recovery can fall back to deleting durably projected parts when staging is missing/unverifiable (not for arbitrary errors); a receipt-only CleanupPending record without a committed ObjectID is returned as an error, not false success.

Regression coverage includes unavailable data-dir credentials, daemon logout stop and idle shutdown, folder-name ambiguity, nested SeekHead fixture, missing mount file row, deferred-create races, resume concurrency/cleanup, and mount-write recovery.

## Commit #1075 — projection, services, sync and Telegram correctness

This commit modifies **17 files (+525 / −70)**.

The recursive orphaned-file query tracks visited folder IDs; a repeated parent ID marks the chain broken and terminates recursion rather than looping. Login attempts carry cancellation contexts and generation numbers. Starting another login cancels the previous one, stale callbacks cannot consume the new attempt's code/password or reset its state, and a stale flow that races to consume input puts it back. Encryption password creation is serialized across existence check, publication and key storage.

Rendition loading now retains the lookup function used to admit the request and uses it again after I/O. This preserves the post-I/O identity check while allowing a trashed-file thumbnail, admitted through the trash lookup, to be cached. Incremental Telegram difference processing tracks failed tombstones: because PTS has advanced, the deletion-reconciliation state stays stale so a later existence check can retry. The initial-scan spool adds a backward-compatible MIME-type column so full history scans preserve MIME-derived media names. Telegram CDN/file-pool connections are registered only while their creating run-scope client is current; late and duplicate dials are closed safely.

Regression tests cover parent cycles, overlapping login attempts, concurrent password creation, trashed-thumbnail caching, failed tombstone followed by existence reconciliation, legacy spool MIME migration, and media-connection scope lifecycle.

## Commit #1076 — Android, iOS, Windows and frontend fixes

This commit modifies **30 files (+418 / −69)**.

Android export is confined to the app's actual Downloads folder (`files/TDrive/Downloads`), rather than anything under its broader private files directory. Activity teardown detaches the foreground-service bridge only if it still belongs to that Activity, and stops the service outside configuration changes because the Go runtime is ending. Secure-preference initialization is synchronized; successful initialization is cached, while transient failure can be retried. Backup and device-transfer rules exclude device-bound secure preferences and download-export receipts. Android activity configuration handling is expanded.

The iOS photo bridge now trusts only main-frame `wails://localhost`, removing the older loopback HTTP/HTTPS and arbitrary `.localhost` allowances. The Windows signing task now passes architecture and points to the architecture-specific installer produced under the configured root/bin directory.

Permanent-delete and empty-trash calls now pin the selected drive ID; the backend validates it and rejects the operation if the active drive changed before arrival. ShareFile is restricted to downloaded files under Downloads and checks symlink-resolved containment, blocking attempts to share session, credential or database files through the WebView bridge.

Bulk move tracks successful items. If a later operation fails, the modal keeps only the remaining items so retry does not resubmit completed moves. Telegram 2FA passwords are sent exactly as typed (whitespace is used only to reject an empty entry). Interrupted preview drags spring back instead of dismissing based on velocity alone. Video prefetch uses a generation counter so an overtaken prepare cannot overwrite a newer session; discard invalidates in-flight work and late results are closed. The source-copy inline folder-name input handles Escape locally without closing the parent modal. Structured-text URL sanitization rejects browser-normalized protocol-relative external URLs while keeping allowed page-relative and HTTP/HTTPS/mailto links.

Targeted tests cover partial bulk move, interrupted preview drag, concurrent prefetch generations, local Escape handling, URL sanitization, symlink-safe sharing and stale-drive trash deletion. Wails bindings are updated for the trash API signatures.

## Commit #1077 — thumbnail cache fixture correction

The final commit changes one line in `backend/services/file/rendition_test.go`: it initializes the rendition test service with a thumbnail cache (`thumbnail.NewCache(t.TempDir(), 1<<20)`) before exercising the “trashed file thumbnail is served and cached” case. This supplies the dependency expected by the regression test introduced in #1075. It is test-fixture-only; production behavior is unchanged.

## CI and review evidence

The exact PR #17 head has Actions run [#551 / run ID 49917296849](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49917296849):

- Head SHA `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267`, branch `scratch/stage-bugfix-2`, event `pull_request`; 2026-12-16 22:09:13–22:24:16 UTC.
- The workflow-run object reports conclusion **failure**.
- The 12 available check-runs show **8 success, 3 cancelled and 1 skipped**; none of the retrieved check-runs has a failure conclusion. The run-level failure cannot be attributed to a specific failed check from the available job records. It is not considered a green full-matrix result.
- Successful checks: Browser frontend contracts (production-build contracts and WebKit gallery); Static and vulnerability analysis; Wails Linux amd64 (including successful AppImage smoke and upload); Android arm64; Tests and frontend build (frontend typecheck, lint, coverage tests/build, Go tests and Go vet); Generated bindings; Wails Windows amd64 (CLI/installer checks); Targeted race detector.
- Cancelled: Wails macOS/arm64, iOS simulator/device and separate WebKit media contracts. Windows Store sideload packaging was skipped.
- Uploaded artifacts: [AppImage smoke, ID 17054324620](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49917296849/artifacts/17054324620), [Windows amd64 CI, ID 17053783107](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49917296849/artifacts/17053783107), [Android arm64 CI, ID 17053238281](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49917296849/artifacts/17053238281).
- PR review submissions = 0 and issue comments = 0. The review-thread query returned no entries but failed its pagination check, so complete absence of review threads is not asserted.
- No local tests were run during this documentation audit.

## Risks, limitations and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; explicitly CI-only. Its claimed transfer to integration was not independently verified. |
| Ancestry/replay | PR #16 #1072 is not an ancestor. PR #17 #1073 repeats the exact same 29 file blobs/patches; do not count it as a new independent feature. |
| CI | Run #551 is marked failure, although all eight completed check-runs succeeded; three jobs were cancelled, one skipped, and no failed check-run was found. The discrepancy is unresolved. |
| Android/iOS bridge | Export/share is confined to Downloads; iOS accepts only main-frame `wails://localhost` for this bridge. These are intentional security-boundary changes. |
| Login concurrency | Generation-bound callbacks and input restoration prevent superseded flows from consuming another attempt's credentials. |
| Telegram deletion sync | Failed tombstones leave reconciliation state stale so an existence check can retry; correctness depends on the later reconciliation pass running. |
| Mount resume/recovery | Seed I/O moves outside the resume mutex; race/Close paths must release the prepared scratch file and quota. Mount-write fallback is restricted to missing/unverifiable staging. |
| Frontend partial operations | Bulk move retains only unfinished items for retry; trash purges pin and validate the original drive. |
| Inherited inventory | Complete SHA coverage in the common prefix, including PR #8's supplemental source-position #698 entry. |

**Final disposition:** PR #17's five-commit incremental suffix is documented 5/5. Cumulative compare-SHA coverage is 1,077/1,077. The first commit exactly replays PR #16's last bug-fix commit; the remaining changes harden auth/daemon lifecycle, mount and sync recovery, Telegram media connection scope, Android/iOS/Windows bridges and frontend behavior. Exact-head Actions run #551 is marked failed at workflow level, despite eight successful check-runs, three cancelled jobs and one skipped job; Linux AppImage smoke succeeded. PR #17 remains closed, unmerged and explicitly DO NOT MERGE.