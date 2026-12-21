# PR #16 — incremental commit-by-commit record

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/16
- **Title:** CI only: bug fixes round 1 (do not merge).
- **Head:** `0242914400ed5a1b7fcefba01fdf6045995e5dc6` on `scratch/stage-bugfix-1`; base `master` `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- **Compare:** 1,073 master-to-head commits; 588 changed files; +77,209 / −2,210.
- **Incremental ancestry:** PR #15 head `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d` to PR #16 is diverged, ahead 2 / behind 2; merge base `c730da513476ee0a47b1a25abf2ae98a929b9832` (PR #15's privacy/logout commit #1071).
- **Branch-local numbering:** PR #15's locale commits #1072–#1073 are not ancestors. PR #16 has its own suffix #1071–#1072: one consolidated 24-locale translation commit, followed by the bug-fix batch.
- **Inherited coverage:** The common prefix has 1,071 source commits and all 1,071 now have SHA records, including the supplemental PR #8 source-position #698 entry. With the two PR #16 records, cumulative coverage = **1,073/1,073**.
- **State:** Closed, draft, unmerged; explicit CI-only staging for `integration/pr2-pr3`; “Do not merge”.
- **Dates:** UTC. Full SHA and direct source commit link are included for each incremental entry.

## Commit records

| # | SHA | Subject | Files / behavior, motivation and disposition |
|---:|---|---|---|
| 1071 | [697ba6f4799dd659f9aabf5d9bfe13b0caec7bb3](https://github.com/silicon-valley-mafia/TDrive/commit/697ba6f4799dd659f9aabf5d9bfe13b0caec7bb3) | i18n: translate upload retry strings in every desktop language | **144 additions across 24 desktop locale JSON files** (six strings per file): `ar`, `bn`, `de`, `es`, `fa`, `fr`, `he`, `hi`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt-BR`, `pt-PT`, `ru`, `th`, `tr`, `uk`, `ur`, `vi`, `zh-CN`, `zh-TW`. Adds the “Open {drive} before retrying” prompt, “Retry anyway”, two Telegram duplicate-risk warnings, and the two count-bearing upload-again actions. At the exact head, all six keys are present in all 24 catalogs and `{drive}`/`{count}` placeholders match. The commit description says machine-translated and welcomes native review: structural completeness verified, linguistic quality not independently checked. |
| 1072 | [0242914400ed5a1b7fcefba01fdf6045995e5dc6](https://github.com/silicon-valley-mafia/TDrive/commit/0242914400ed5a1b7fcefba01fdf6045995e5dc6) | fix: open Copy to, link import, CLI, cache, reset and logout bugs | **918 additions / 96 deletions across 29 files:** `backend/auth/logout.go`, `backend/auth/logout_test.go`, `backend/daemon/client.go`, `backend/daemon/client_context_test.go`, `backend/services/encryption/password_reset.go`, `backend/services/encryption/password_reset_test.go`, `backend/services/file/source_copy_cancel_test.go`, `backend/services/file/source_copy_folder.go`, `backend/services/file/source_copy_folder_test.go`, `backend/services/file/source_copy_operations.go`, `backend/services/file/source_copy_run.go`, `backend/services/file/source_copy_transform.go`, `backend/tgclient/gotd.go`, `backend/tgclient/send_msg_id_test.go`, `cmd/tdrive/help.go`, `cmd/tdrive/import.go`, `cmd/tdrive/import_test.go`, `docs/architecture/transfers-and-mounts.md`, `frontend/src/modules/transfers.dom.test.ts`, `frontend/src/modules/transfers.ts`, `frontend/src/ui/settings/CacheStoragePanel.svelte`, `frontend/src/ui/settings/settings-window.dom.test.ts`, `internal/app/app.go`, `internal/app/cache_location.go`, `internal/app/cache_location_test.go`, `internal/app/url_import_budget.go`, `internal/app/url_import_budget_test.go`, `internal/app/url_import_prefetch.go`, and `internal/app/url_import_prefetch_test.go`. |

### Commit #1072 — behavior-level breakdown

| Subsystem | Change and test evidence |
|---|---|
| CLI URL import | Validates `--dest` before download; with explicit `--drive-id`, requires an absolute remote folder and defaults to `/`. JSON partial failure now emits `ok:false`, `import_failed` and retains per-link results while returning non-zero status. Ctrl-C is passed through a context-aware daemon upload method. Tests cover partial JSON envelopes and destination normalization/rejection. |
| Daemon upload cancellation | Adds `UploadInDriveContext` and context-aware streaming; cancellation closes the connection and returns the context error. A pipe test asserts the caller gets `context.Canceled` and the daemon sees the socket close. The legacy API remains a background-context wrapper. |
| URL prefetch retry | Transient per-item prefetch errors are retried when the item reaches its turn; batch unavailable/byte/item-limit errors remain terminal. `acquireReserved` reuses the already-reserved item slot while charging refetched bytes against the same batch budget. Adds tests for classification and a full-batch refetch. |
| Browser retry lifecycle | Adds a `requeue` hook to mark a retried URL pending again; failed-to-start retries discard the pending marker before restoring the retry offer. DOM test checks pending URL retention until retry completion. |
| Folder copy and source-copy cancellation | Checks cancel requests between folder creates, records interrupted folder state and defers file-job recording until retry. Resumed totals use the current manifest. Transformed uploads with no part receipt are synced/reconciled before cleanup; uncertain state stays pending. Commit-without-receipt is rechecked after a fresh sync. Ciphertext verification now reads through a context-aware reader. Adds cancellation/cleanup, folder retry and verification tests. |
| Password reset | Refreshes the personal-channel vault config before deciding rewrap vs new vault; fails closed on refresh failure and requires data-loss confirmation if another device replaced the vault. Refresh happens before reset lock acquisition. Tests cover remote replacement and a failed refresh leaving the code usable. |
| Telegram sends | Prefers the exact random-ID→message-ID mapping; fallback ignores IDs claimed by other sends and accepts only one unique unclaimed message. Ambiguous updates become unknown outcome instead of a guessed ID. Optional self-photo failure is logged through slog rather than printed to stdout. |
| Full logout | Removes projection and photo-backup SQLite WAL/SHM sidecars as well as the DB files. App closes database connections before removal. Tests check soft logout preservation, full logout removal, and unrelated/default cache protection. |
| Cache settings | Restores the last saved select/switch choice if the backend rejects a cache-maintenance save. Portable mode is distinguished from platform cache override when calculating pending restart. DOM and Go tests cover both. |

## CI and validation evidence

Exact-head run [49902387269 / CI #548](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269) uses head `0242914400ed5a1b7fcefba01fdf6045995e5dc6`. Final conclusion: **failure**. Twelve checks: 7 success, 1 failure, 3 cancelled, 1 skipped.

Passing jobs: Tests and frontend build (frontend typecheck/lint/coverage/build plus Go tests/vet and media/package helper tests); targeted race detector; static/vulnerability analysis; browser contracts including WebKit gallery; generated bindings; Android arm64 build; Windows Wails and installer/package checks. The Linux Wails job built the app and generated the AppImage, but its smoke step failed pulling `moby/buildkit:buildx-stable-1` from Docker Hub with `toomanyrequests: too many failed login attempts for username or IP address`. No AppImage smoke artifact was uploaded. macOS/arm64, iOS and separate WebKit media jobs were cancelled; Windows Store packaging was skipped.

Uploaded artifacts: [Windows amd64 CI, ID 17048805404](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269/artifacts/17048805404) and [Android arm64 CI, ID 17047274679](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269/artifacts/17047274679).

PR review submissions = 0 and issue comments = 0. Review-thread retrieval returned no entries but failed its pagination check; complete zero-thread coverage is not asserted. No local tests were run during this documentation audit.

**Incremental ledger result:** 2/2 commits documented. Cumulative coverage is 1,072/1,073 due to the inherited unmatched PR #8 SHA. PR #16 is closed, draft, unmerged and explicitly CI-only / DO NOT MERGE.