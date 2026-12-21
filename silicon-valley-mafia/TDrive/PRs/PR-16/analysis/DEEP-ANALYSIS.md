# PR #16 — deep analysis

## Executive conclusion

PR #16 is a **closed, draft, unmerged CI-only staging branch**, titled “CI only: bug fixes round 1 (do not merge)”. Its body says it stages changes for `integration/pr2-pr3`, explicitly says not to merge, and says the PR is closed after its changes move to the integration branch. This audit does not independently verify that transfer.

The branch has two incremental commits after a merge base at PR #15's first commit: a consolidated translation commit for all desktop locales, followed by a broad bug-fix commit touching daemon cancellation, encryption password reset, source-copy recovery, Telegram message attribution, CLI URL import and cache settings. PR #15's two separate locale commits are not ancestors of PR #16.

**Incremental documentation is complete 2/2.** The common prefix has complete SHA coverage, 1,071/1,071, including PR #8's supplemental source-position #698 entry; adding two branch-specific commits yields **1,073/1,073 cumulative coverage**.

**CI failed overall, but the failure is in the Linux AppImage smoke environment:** the Linux Wails app and AppImage generation completed, then the smoke step failed while BuildKit tried to pull its image from Docker Hub and received a rate-limit/authentication response (“too many failed login attempts”). Seven checks passed, one failed, three were cancelled and one was skipped. Go tests/vet, frontend tests/build, targeted race tests, static/vulnerability checks, generated bindings, browser contracts, Android and Windows Wails/installer builds passed.

**Disposition:** historical CI-only evidence. Do not merge this PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#16](https://github.com/silicon-valley-mafia/TDrive/pull/16) |
| Title | CI only: bug fixes round 1 (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-bugfix-1` — `0242914400ed5a1b7fcefba01fdf6045995e5dc6` |
| Master-to-head compare | 1,073 commits; 588 changed files; +77,209 / −2,210 |
| PR #15 head → PR #16 head | Diverged; PR #16 ahead 2 / behind 2 |
| Merge base | `c730da513476ee0a47b1a25abf2ae98a929b9832` — PR #15's privacy/logout commit #1071 |
| Created / closed | 2026-12-16 20:53:53 / 21:15:29 UTC |

PR #16 shares the history through PR #15 commit `c730da5`, which contains the saved failed-upload report privacy/logout update and its regression tests. PR #15's two later translation commits (`dac4045` and `08abcf7`) are not ancestors of PR #16. PR #16 contributes its own two-commit suffix:

- PR #16 #1071 `697ba6f`: one consolidated translation commit across 24 desktop locale catalogs.
- PR #16 #1072 `0242914`: the round-one bug-fix batch.

The numbering is branch-local: PR #15's #1071 is the privacy/logout commit, while PR #16's #1071 is its locale commit. Likewise, PR #15 #1072–#1073 are not inherited here.

### Cumulative ledger accounting

The merge-base prefix contains 1,071 source commits and all 1,071 now have SHA records, including PR #8's supplemental source-position #698 entry. Adding PR #16's two records gives 1,073 detailed SHAs against its full 1,073-commit master-to-head comparison.

## Commit #1071 — consolidated retry translations

Commit #1071 adds **144 entries across 24 desktop locale catalogs** (six additions per catalog):

`ar`, `bn`, `de`, `es`, `fa`, `fr`, `he`, `hi`, `id`, `it`, `ja`, `ko`, `nl`, `pl`, `pt-BR`, `pt-PT`, `ru`, `th`, `tr`, `uk`, `ur`, `vi`, `zh-CN`, and `zh-TW`.

The six keys cover opening the original drive before retrying, the “Retry anyway” action, two Telegram duplicate-risk warnings (general and drive-specific), “Upload again anyway ({count})”, and “Upload unconfirmed files again ({count})”. Source-content checks at the exact PR #16 head confirmed all six keys are present in all 24 catalogs, with the `{drive}` and `{count}` placeholders preserved where applicable.

The commit message explicitly describes the translations as machine-translated and invites native review. The audit verifies key and placeholder structure, **not** native-speaker linguistic quality. This commit changes display copy only; it does not alter retry semantics.

## Commit #1072 — bug-fix batch

Commit #1072 modifies **29 files (+918 / −96)**. Its changes are grouped below by user-visible behavior and subsystem.

### CLI URL import and cancellation

The CLI import command now validates `--dest` before any link download begins. When an explicit `--drive-id` is supplied, the destination must be an absolute remote folder path; an omitted destination defaults to the drive root (`/`). Without an explicit drive ID, the existing relative-to-daemon-working-directory behavior remains. This moves an invalid-destination failure ahead of download/staging so links are not downloaded only to fail at upload time.

Machine-readable JSON import now reports partial failure consistently: `ok:false`, an `import_failed` error code and the per-link result data are all written to stdout, while the command returns a non-zero error. Previously the command could return a success envelope despite one or more failed links. The human help text explains the new semantics and that Ctrl-C stops the active transfer.

The daemon client gains `UploadInDriveContext`; the existing `UploadInDrive` remains a background-context wrapper for compatibility. Its context-aware stream registers a cancellation callback that closes the socket, and maps the resulting I/O failure back to `ctx.Err()`. The CLI passes its SIGINT/SIGTERM context to this method, allowing cancellation to reach the daemon during a streaming upload. A new pipe-based test verifies the caller returns `context.Canceled` and that the daemon side observes the connection close.

### URL-import prefetch retry and batch accounting

When a URL download launched ahead of its queue turn fails for a transient item-level reason (for example temporary cache pressure or a dropped connection), the importer now discards the failed staging output and retries the download when the item reaches its turn. Batch-level errors—batch unavailable, byte budget exceeded or item-count limit exceeded—are not retried because the same batch condition would still block the item.

The new `acquireReserved` path retrieves the byte-budget callback and live batch context without incrementing the item count again: the prefetch already reserved the item slot. The retry remains charged to the same batch byte budget. Tests cover transient-vs-batch error classification and refetching in a full batch without double-counting the item.

The browser-import retry lifecycle is also corrected. A retried URL is marked pending again while its retry is queued/running, so the persisted import queue can offer it after a restart if needed. If the retry never starts (for example, the queue is full or the vault remains locked), the restore callback removes the pending marker before restoring the failed-item retry offer. A DOM test exercises the pending URL before, during and after a retry.

### Source-copy cancellation and recovery

Folder copy now checks the persisted operation cancel request between destination-folder creations. If cancellation arrives during folder creation, it records the interrupted folder as canceled and returns without recording file jobs. Already-created folders remain available; a retry can resume folder creation and then record/copy the files. Canceled folder statuses count as an incomplete folder phase, so the operation is not mistakenly treated as ready for its file phase.

On resume, the operation totals are updated from the current source manifest actually used to create jobs. If the source folder can no longer be read and the resumed manifest is empty, the operation fails instead of being marked successfully copied with no file jobs.

Transformed source-copy uploads can be interrupted after a hidden body part reached Telegram but before its receipt was persisted. The new `uploadUnsettled` check identifies a transformed staged body with a hash but no recorded parts. Cancellation/recovery performs a fresh sync and attempts to record the hidden body parts; if that is uncertain, the job remains pending rather than deleting something that may still be referenced. If parts are found, they are pinned and reconciled before cleanup. The worker also handles a commit attempt with no saved commit receipt by syncing and checking the commit outcome again; a missing commit after a successful fresh sync can be treated as unsent and its orphan body cleaned, while uncertain outcomes remain pending.

Ciphertext round-trip verification now accepts a context and decrypts through a context-aware reader. Large verification passes can therefore stop when the copy operation is cancelled instead of continuing to read the entire staged ciphertext. New tests cover canceled transforms, unreceipted hidden uploads, folder-copy cancellation/retry and refreshed-manifest totals.

### Encryption password reset safety

Before deciding whether a saved-messages-code password reset can rewrap the existing vault or requires a confirmed new vault, the service refreshes the personal-channel configuration from Telegram. This prevents a stale local vault config from being treated as current after another device has replaced it; otherwise a reset could publish the stale master key over the newer vault.

The refresh happens before acquiring the reset mutex so network latency does not hold the lock for other reset calls. If refresh fails, reset fails closed before the commit callback or config publication; the reset code remains usable for a later attempt. A refreshed replacement vault switches the mode to `new_vault` and requires data-loss confirmation rather than overwriting the other device's vault. Tests cover both a remote replacement and a failed refresh.

### Telegram message attribution and logout cleanup

Telegram send-result extraction now prefers the exact `random_id`→message-ID mapping. For fallback updates, message IDs already claimed by other random-ID mappings are excluded, and the code accepts only a single unclaimed new message ID. If multiple candidates remain, it returns no ID so the caller reports an unknown send outcome rather than attributing another send's message to this operation. The optional self-profile photo failure is also changed from a direct stdout print to a structured warning log.

Full logout now removes the SQLite write-ahead log and shared-memory sidecars for both the projection database (`tdrive.db-wal`, `tdrive.db-shm`) and photo-backup database (`photo-backup.db-wal`, `photo-backup.db-shm`), in addition to the database files. The app is expected to close both database connections before removal. The updated tests assert that soft logout preserves databases and sidecars, full logout removes all user-scoped files, and unrelated/default cache files are preserved.

### Cache settings UI and portable-mode restart state

The cache maintenance settings panel previously left a select/switch showing the user's unpersisted choice when the backend save failed, because the controls were one-way bound and the unchanged store did not trigger a rerender. The save handler now restores the saved select/checkbox value directly on failure, while retaining the error message. A DOM test covers failed thumbnail-limit and clear-on-logout saves.

Restart detection now distinguishes portable mode from platform overrides. Android-style platform cache overrides without a saved preference still need no restart; portable mode also sets an initial cache override, but a saved custom cache preference will replace it on next startup, so it must still show the pending-restart state. A targeted test covers both conditions.

## CI and review evidence

The exact PR #16 head has one matching Actions run:

- [CI run #548 / run ID 49902387269](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269), head SHA `0242914400ed5a1b7fcefba01fdf6045995e5dc6`, branch `scratch/stage-bugfix-1`, event `pull_request`, 2026-12-16 20:53:57–21:09:00 UTC.
- Overall conclusion: **failure**. The 12 checks comprise **7 success, 1 failure, 3 cancelled and 1 skipped**.
- Successful checks: Tests and frontend build; Targeted race detector; Static and vulnerability analysis; Browser frontend contracts; Generated bindings; Android build (arm64-v8a); Wails build (windows/amd64).
- Tests and frontend build reports successful media/package helper tests, frontend typecheck, lint, coverage tests, frontend build, Go tests and Go vet. Browser contracts including the WebKit gallery step passed. Targeted race tests, staticcheck/govulncheck, generated bindings, Android and Windows Wails/installer checks also passed.
- The Wails Linux job passed its native cache/auth/logout, daemon/mount/folder-download, CLI build/smoke, Wails app build, media-runtime qualification and AppImage generation steps. The subsequent AppImage smoke step failed when BuildKit attempted to pull `moby/buildkit:buildx-stable-1` from Docker Hub and received `toomanyrequests: too many failed login attempts for username or IP address`. The artifact upload step found no `appimage-smoke-artifacts/` files, so no AppImage smoke artifact was uploaded. This is an external container-pull/authentication failure after AppImage generation, not a product compilation or test assertion failure.
- Wails macOS/arm64, iOS simulator/device and separate WebKit media-contract jobs were cancelled. Windows Store sideload packaging was skipped. Windows Wails and installer packaging succeeded.
- Two run artifacts were uploaded: [Windows amd64 CI artifact, ID 17048805404](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269/artifacts/17048805404) and [Android arm64 CI artifact, ID 17047274679](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49902387269/artifacts/17047274679).
- PR review submissions = 0 and issue comments = 0. The review-thread query returned no entries but failed its pagination check, so a complete zero-thread assertion is not made.
- No local tests were run during this documentation audit.

## Risks, limitations and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; the body calls this CI-only staging. Its claimed transfer to integration was not independently verified. |
| CI | Overall failure: seven checks passed, Linux AppImage smoke failed at Docker Hub BuildKit pull, three jobs were cancelled and one was skipped. |
| Linux AppImage | AppImage generation completed, but the post-build smoke step could not pull BuildKit after Docker Hub rejected repeated login attempts. No smoke artifact was uploaded. |
| Password reset | Refreshing before selecting rewrap/new-vault improves multi-device safety, but reset now requires Telegram/personal-channel sync to be reachable and intentionally fails closed if refresh cannot complete. |
| Copy cancellation | Uncertain Telegram receipt states remain pending until a fresh sync reconciles them; this avoids deleting or attributing remote data based on an unconfirmed outcome. |
| CLI import | Partial JSON failure now retains per-link results while returning non-zero status; explicit-drive destinations must be absolute and default to the drive root. |
| Localization | Six retry strings are present across 24 desktop catalogs and placeholders are structurally preserved. Translation wording remains machine-translated and needs native-speaker review for quality. |
| Logout | Full logout deletes WAL/SHM sidecars after the app closes both database connections; that close-before-delete ordering is essential. |
| Inherited inventory | Complete SHA coverage in the common prefix, including PR #8's supplemental source-position #698 entry. PR #15's two later locale commits are not ancestors of PR #16. |

**Final disposition:** PR #16's two-commit incremental suffix is documented 2/2. Cumulative compare-SHA coverage is 1,073/1,073. The locale commit adds six retry strings to all 24 desktop language catalogs; the bug-fix commit covers CLI import, daemon cancellation, source-copy safety, password-reset refresh, Telegram message attribution, logout WAL cleanup and cache settings. Exact-head CI passes the main tests and Windows/Android builds but fails the Linux AppImage smoke step due to Docker Hub BuildKit pull rate-limiting/authentication; three jobs were cancelled and one skipped. PR #16 remains a closed, unmerged CI-only branch; do not merge.