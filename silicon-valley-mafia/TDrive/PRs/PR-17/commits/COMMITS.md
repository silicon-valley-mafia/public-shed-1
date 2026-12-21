# PR #17 — incremental commit-by-commit record

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/17
- **Title:** CI only: bug fixes round 2 (do not merge).
- **Head:** `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267` on `scratch/stage-bugfix-2`; base `master` `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- **Full compare:** 1,077 commits; 642 changed files; +78,622 / −2,390.
- **Incremental ancestry:** PR #16 head `0242914400ed5a1b7fcefba01fdf6045995e5dc6` to PR #17 is diverged, ahead 5 / behind 1; merge base `697ba6f4799dd659f9aabf5d9bfe13b0caec7bb3` (PR #16 locale commit #1071).
- **Ancestry distinction:** PR #16 #1072 (`0242914`) is not an ancestor. PR #17 #1073 (`433987b`) has the same 29 paths, resulting blob SHAs and patch text as PR #16 #1072. This is an exact file-content replay, not a distinct implementation.
- **Incremental suffix:** five commits, numbered #1073–#1077.
- **Inherited coverage:** The common prefix contains 1,072 source commits and all 1,072 now have SHA records, including the supplemental PR #8 source-position #698 entry. Adding five PR #17 entries gives **1,077/1,077 cumulative coverage**.
- **State:** Closed, draft, unmerged; explicit CI-only staging for `integration/pr2-pr3`; “Do not merge”.
- **Dates:** UTC. Full SHA and direct source commit link are included for each incremental entry.

## Commit records

### #1073 — replay of PR #16's bug-fix patch

- **SHA:** [433987b463e2fb440a965d819592cd9e5bacc101](https://github.com/silicon-valley-mafia/TDrive/commit/433987b463e2fb440a965d819592cd9e5bacc101)
- **Author/date:** silicon-valley-mafia — 2026-12-16 21:15:07 UTC.
- **Subject:** fix: Copy to cancel, link import, CLI, cache, reset and logout bugs.
- **Stats:** 29 files; +918 / −96.
- **Finding:** Compared with PR #16 commit `0242914`, the 29 paths, resulting file blob SHAs and patches are identical.
- **Behavior:** Reintroduces Copy to/source-copy cancellation and cleanup, folder-copy resume totals, URL import prefetch retry, CLI partial JSON/destination validation and daemon upload cancellation, browser retry pending state, cache settings rollback/portable restart, refreshed password-reset decision, Telegram message-ID mapping and full-logout SQLite WAL/SHM cleanup. See [PR #16 ledger #1072](../../PR-16/commits/COMMITS.md) for the full file/test detail.
- **Classification/status:** Replayed bug-fix commit; the file contents are present at PR #17 head. Do not count the replay as an additional independent feature.

### #1074 — auth, daemon, media and mount fixes

- **SHA:** [a05cd80f3bfdf5911f653ce2eb5f3f991c02f500](https://github.com/silicon-valley-mafia/TDrive/commit/a05cd80f3bfdf5911f653ce2eb5f3f991c02f500)
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-16 21:46:42 UTC.
- **Subject:** fix: verified backend bugs (auth, daemon, media, mount).
- **Stats:** 19 files; +470 / −42.
- **Files:** `backend/auth/auth.go`; `backend/auth/config_test.go`; `backend/daemon/auth_drive.go`; `backend/daemon/client_context_test.go`; `backend/daemon/ensure_folder_path_test.go`; `backend/daemon/mount_lifecycle_test.go`; `backend/daemon/server_commands.go`; `backend/daemon/server_connection.go`; `backend/daemon/server_dispatch.go`; `backend/media/remux/matroska.go`; `backend/media/remux/matroska_seekhead_test.go`; `backend/mountadapter/resolver.go`; `backend/mountadapter/resolver_test.go`; `backend/mountdav/pending_create.go`; `backend/mountdav/pending_create_test.go`; `backend/mountdav/resume.go`; `backend/mountdav/resume_test.go`; `backend/mountwrite/coordinator.go`; `backend/mountwrite/recovery.go`; `backend/mountwrite/recovery_test.go`.
- **Changes:** Credentials fail cleanly when the data directory is unavailable; failed logout cleanup stops a daemon already terminally torn down. Daemon idle reads respond to shutdown; the stream mutex stays held until a timed-out handler actually ends. Folder path resolution rejects duplicate sibling names. Matroska probing returns to the element after a nested SeekHead. Mount resolution handles a stale dirent whose live file row disappeared. Deferred WebDAV empty creates use atomic If-None-Match. Resume buffers seed outside the main mutex and discard safely on race/Close. Mount-write recovery has a bounded fallback for missing/unverifiable staging, and receipt-only CleanupPending is not treated as success.
- **Regression coverage:** credential data-dir failure/no-working-directory-leak; daemon logout/idle shutdown; unique/missing/duplicate folder names; nested SeekHead; stale mount file row; deferred-create race; resume concurrency/cleanup; mount-write recovery.

### #1075 — projection, services, sync and Telegram fixes

- **SHA:** [01651c88297f01b9cc62300752b5ed1d5d6ddac7](https://github.com/silicon-valley-mafia/TDrive/commit/01651c88297f01b9cc62300752b5ed1d5d6ddac7)
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-16 21:47:00 UTC.
- **Subject:** fix: verified backend bugs (projection, services, sync, tgclient).
- **Stats:** 17 files; +525 / −70.
- **Files:** `backend/projection/read.go`; `backend/projection/read_test.go`; `backend/services/auth/service.go`; `backend/services/auth/service_test.go`; `backend/services/encryption/service.go`; `backend/services/encryption/service_test.go`; `backend/services/file/rendition.go`; `backend/services/file/rendition_test.go`; `backend/sync/difference.go`; `backend/sync/difference_test.go`; `backend/sync/initial_scan_spool.go`; `backend/sync/initial_scan_spool_test.go`; `backend/sync/sync.go`; `backend/tgclient/gotd.go`; `backend/tgclient/gotd_media_scope_test.go`; `backend/tgclient/gotd_pool.go`; `backend/tgclient/gotd_range.go`.
- **Changes:** Orphan detection terminates folder-parent cycles. Login attempts have generation-scoped cancellation and input isolation; concurrent password creation is serialized. Rendition recheck reuses the original live/trash lookup so trashed thumbnails cache correctly. Failed tombstones keep deletion reconciliation stale so an existence check can retry. Initial-scan spool stores MIME type and migrates legacy table schemas. CDN/file-pool connections cannot register after their owning Telegram run scope ends; duplicate/late dials are closed.
- **Regression coverage:** folder cycle; login generation/input isolation; concurrent password create; trashed-thumbnail cache; failed tombstone/existence reconciliation; legacy spool MIME; stale/duplicate Telegram media connections.

### #1076 — Android, iOS, Windows and frontend fixes

- **SHA:** [62056d639aefb647ffffd7e857e87280943b58e2](https://github.com/silicon-valley-mafia/TDrive/commit/62056d639aefb647ffffd7e857e87280943b58e2)
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-16 21:47:29 UTC.
- **Subject:** fix: verified Android, iOS, Windows build and frontend bugs.
- **Stats:** 30 files; +418 / −69.
- **Files:** `build/android/app/src/main/AndroidManifest.xml`; `build/android/app/src/main/java/com/wails/app/DownloadExport.java`; `build/android/app/src/main/java/com/wails/app/MainActivity.java`; `build/android/app/src/main/java/com/wails/app/WailsBridge.java`; `build/android/app/src/main/java/com/wails/app/WailsForegroundService.java`; `build/android/app/src/main/res/xml/backup_rules.xml`; `build/android/app/src/main/res/xml/data_extraction_rules.xml`; `build/ios/TDrivePhotoBridge.inc`; `build/windows/Taskfile.yml`; `frontend/bindings/TDrive/internal/app/app.ts`; `frontend/e2e/trash.spec.ts`; `frontend/src/api/trash.ts`; `frontend/src/modules/auth-submission.dom.test.ts`; `frontend/src/modules/auth.ts`; `frontend/src/modules/modals/move.dom.test.ts`; `frontend/src/modules/modals/move.ts`; `frontend/src/modules/modals/preview-info-sheet.dom.test.ts`; `frontend/src/modules/modals/preview.ts`; `frontend/src/modules/trash/controller.ts`; `frontend/src/modules/video/video-prefetch.test.ts`; `frontend/src/modules/video/video-prefetch.ts`; `frontend/src/ui/modals/SourceCopyModal.svelte`; `frontend/src/ui/modals/modal-a11y.dom.test.ts`; `frontend/src/ui/modals/modal-a11y.ts`; `frontend/src/ui/viewers/text-viewer.dom.test.ts`; `frontend/src/ui/viewers/text-viewer.ts`; `internal/app/share.go`; `internal/app/share_test.go`; `internal/app/trash.go`; `internal/app/trash_test.go`.
- **Changes:** Android Downloads-only export, identity-safe foreground-service bridge teardown, retryable secure-preference initialization, backup exclusions and expanded config handling. iOS photo bridge trusts only main-frame wails://localhost. Windows signing uses the architecture-specific installer path. Trash deletion pins and validates drive ID. Sharing is Downloads-only with symlink-resolved containment. Bulk move tracks successful items and leaves only unfinished items for retry. Telegram password whitespace is preserved. Interrupted preview drag springs back; video prefetch uses generation ownership; source-copy folder editor handles Escape locally; structured-text URLs cannot normalize into external protocol-relative hosts.
- **Regression coverage:** partial move DOM test; preview drag-cancel DOM test; video prefetch races; modal local Escape; text-viewer URL sanitizer; share path/symlink test; stale-drive trash tests; auth DOM tests; trash E2E update.

### #1077 — thumbnail cache fixture correction

- **SHA:** [47ed560a8bf01ae2cfdd6ddc445c94b84bc83267](https://github.com/silicon-valley-mafia/TDrive/commit/47ed560a8bf01ae2cfdd6ddc445c94b84bc83267)
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-16 22:09:06 UTC.
- **Subject:** test: give the trashed thumbnail test a thumbnail cache.
- **Stats:** 1 file; +1 / −0.
- **File:** `backend/services/file/rendition_test.go`.
- **Change:** Initializes the rendition fixture with `thumbnail.NewCache(t.TempDir(), 1<<20)` before testing that a trashed-file thumbnail is served/cached. Test-only; no production behavior change.

## CI and validation evidence

Exact-head Actions run [#551 / run ID 49917296849](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49917296849) used head `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267`. The workflow-run object reports **failure**; its 12 check-runs report 8 success, 3 cancelled and 1 skipped, with no check-run explicitly failed. The cause of the workflow-level/check-run discrepancy is not present in the retrieved job records.

Successful jobs: Browser frontend contracts; Static and vulnerability analysis; Linux Wails/AppImage smoke; Android arm64; Tests/frontend build (Go tests/vet and frontend typecheck/lint/coverage/build); Generated bindings; Windows Wails/installer; Targeted race detector. Cancelled: macOS/arm64 Wails, iOS simulator/device and separate WebKit media. Skipped: Windows Store sideload packaging.

Artifacts: AppImage smoke `17054324620`; Windows amd64 `17053783107`; Android arm64 `17053238281`. All three were uploaded.

PR review submissions = 0 and issue comments = 0. Review-thread retrieval returned no entries but failed its pagination check; complete zero-thread coverage is not asserted. No local tests were run during this audit.

**Incremental ledger result:** 5/5 commits documented. Cumulative coverage is 1,076/1,077. PR #17 remains closed, draft, unmerged and explicitly CI-only / DO NOT MERGE.