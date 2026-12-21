# PR #11 — deep analysis

## Executive conclusion

PR #11 is a **closed, draft, unmerged CI-only screenshot mirror** for upstream jeetrex17/TDrive#217. Its title and body explicitly say DO NOT MERGE; the body says the branch should be deleted after the images are collected. Its incremental history refreshes the review screenshots, carries 41 commits of product fixes/tests/docs, and finally replaces normal CI with a screenshot-only workflow.

The branch diverges from PR #10. Comparing PR #10 head 6aeea5a3209a571ff5cca5c38dae6ea8cab191cf to PR #11 head 5ab2662eb4eb5c6da78c4ce83b9f194ea3777c06 returns diverged, 42 ahead / 1 behind, with merge base ec679917604370898f5bdede68823962e3377134 (PR #10 commit #985). PR #10's final workflow commit 6aeea5a is not inherited by PR #11. PR #11 has its own 42-commit suffix, #986–#1027, and re-applies the screenshot workflow at #1027.

**Disposition:** historical screenshot/CI stage only. Do not merge, approve, or treat it as feature delivery. The source repository silicon-valley-mafia/TDrive remains read-only.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#11](https://github.com/silicon-valley-mafia/TDrive/pull/11) |
| Title | [CI only] [DO NOT MERGE] PR 217 screenshot capture |
| State | Closed; draft; merged = false |
| Base | master — d1f8b257f2aecebbbc2da542b2f4d17df86d3c24 |
| Head | ci-only/pr217-screenshots — 5ab2662eb4eb5c6da78c4ce83b9f194ea3777c06 |
| Master-to-head compare | 1,027 commits; 525 changed files; +71,472 / −2,976 |
| PR #10 head → PR #11 head | Diverged; 42 ahead / 1 behind; merge base ec679917604370898f5bdede68823962e3377134 |
| Created / closed | 2026-12-15 00:43:27 / 00:47:19 UTC |

The common ancestry runs through PR #10 commit #985 (ec679917). PR #10 commit #986 (6aeea5a), its screenshot-only workflow replacement, is not in PR #11's ancestry. PR #11 re-adds that workflow in commit #1027. The workflow file at PR #11 head has Git blob SHA 3cd10af9ba8b5a1d6f282ad16f4dcc5c02469d96, identical to PR #10's final workflow.

### Inherited ledger coverage

The common history before PR #11 contains 985 source compare commits. The inherited documentation comprises 955 PR #8 records for its 956-commit compare, 27 PR #9 incremental records (#957–#983), and PR #10's two commits (#984–#985). This is 984 documented entries for 985 inherited source commits; the original unmatched SHA from PR #8 remains unresolved.

PR #9's #984 workflow commit is excluded because it is not an ancestor of PR #11. PR #10's #984 screenshot commit and #985 folder-copy fix are inherited. Adding PR #11's 42 commits yields **1,026 detailed records for 1,027 source compare commits**; the single inherited mismatch is preserved rather than guessed.

## Screenshot refresh (#986)

Commit #986 re-runs the existing Playwright capture suite from the shared base ec679917. It modifies eight existing desktop PNGs: shared-drive view, folder Copy to entry, failed-copy Activity, albums, Settings Language, Settings Photo Backup, Settings Encryption, and Telegram channel. The commit message says the folder-copy fixes did not change the screens and the eight image differences are rendering noise. This is a refresh, not a new feature or a new screenshot inventory.

The screenshot directory is present in the source tree at PR #11 head: 64 PNG files plus INDEX.md (65 entries). Those assets were already introduced by PR #10; PR #11 #986 updates eight images. This proves the PNGs are committed to Git, not that the later Actions workflow uploaded a separate Actions artifact.

## Incremental implementation themes (#987–#1026)

### Copy cancellation, password reset and encryption-hook validation (#987)

The reset-code sender reserves its resend slot under the reset mutex but sends the Telegram Saved Messages message without holding the lock. It conditionally commits reset state only if its sequence number remains current, and rolls back the reservation if delivery fails and no newer request superseded it. This avoids a slow Telegram send blocking a password reset.

Copy cancellation re-reads pending jobs inside the write transaction before changing status, preventing a stale snapshot from overwriting worker progress or a final result. Long download/encryption transforms use a cancellation context polled at one-second intervals; cancellation interrupts the transform and removes staged temp files. The shared-drive encryption hook output is validated for matching plaintext size, positive encryption version, non-empty ciphertext and matching stored-size metadata before upload. Four focused tests cover reset non-blocking behavior, progress-preserving cancellation, stopping a live transform and rejecting an invalid shared-drive envelope.

### Mounted-drive plaintext preference and overwrite safety (#988, #1007–#1008)

A new Settings > Mount preference controls whether **new** files saved through an encrypted mounted drive are encrypted. It defaults to encrypted writes, preserving prior behavior. When disabled, new files and replaced plaintext files stay plaintext; the GUI and CLI daemon read the shared preference when the next mount starts. The preference is stored in a bounded mount-preferences.json file in the app data directory and written atomically. A malformed preference leaves the safe encrypted default in effect.

Commit #1007 closes the related rename-overwrite path: when plaintext-new-files mode is enabled, Move refuses to replace an encrypted destination with a plaintext source, returning ErrWriteForbidden before remote mutation. This protects common editors that save to a temporary file and rename it over the original; those editors may surface a failed save until encryption is enabled again. Tests cover encrypted-over-encrypted, plaintext-over-plaintext, plaintext to a new name and the prohibited plaintext-over-encrypted case. #1008 adds targeted coverage that the mount writer reads the preference.

### Copy retry/stranded status, partial cancellation and mobile attention (#990, #994, #1002–#1004)

A copy operation with pending jobs but no in-process worker (for example after an early stop, vault lock or restart) was left showing in progress and offered no Retry. The app layer now settles such an operation as failed, or canceled when cancellation was requested, so Activity can offer Retry. The frontend activity model also stops labeling completed-but-partly-failed/canceled copies as wholly successful.

My Drive saves through SaveSourceCopies run in the caller goroutine rather than the background worker map. #1003 tracks those save batches as active work so idle-settlement logic does not incorrectly mark a live save as stranded. #1002 adds failed Copy to operations to the phone Transfers badge, and #1004 recognizes stranded copies using creation time when no finish time exists.

### URL import encryption, staging lifetime, warnings and privacy (#991–#992, #997–#1001, #1006, #1012, #1017, #1024)

Encrypted browser drops and link imports that bypass the review window now request the vault password before queueing, matching ordinary encrypted uploads. If the prompt is declined, or the link is canceled before upload, the pending item is discarded rather than re-presented as unfinished on the next start. Tests cover unlock/encrypt, prompt dismissal and cancellation cleanup.

If the URL-import staging ownership check returns unknown, the workspace is retained conservatively because a paused upload may still require it; startup cleanup can later remove a retained workspace when no upload references it. Conversely, failed early download/prefetch cleanup explicitly releases the workspace before deletion, preventing a deleted workspace name from remaining falsely tracked as live. Disk-space warnings identify the configured large-temporary-files folder, and the CLI's structured JSON import result redacts signed URLs, credentials and fragments.

The URL-import modal moves rename state from positional row IDs to stable URL/media keys. Removing an earlier row therefore cannot transfer a rename to a different link. #1024 adds a browser regression test. #1017 allows already-queued uploads to continue behind the non-destination-switching import review modal, while the destination-picker flow remains blocking to avoid a drive-switch race.

### Cache location, large temporary files and logout cleanup (#993, #995–#996, #1005, #1009, #1026)

Settings now exposes PendingRestart when a cache folder is saved but is no longer active, not only when currently in use. The large temporary-files directory is prevented from overlapping the cache directory in either direction. A temp folder inside cache could be misclassified as cache data and removed during cleanup; a cache folder containing temp staging could swallow that staging during moves/resets. Cache usage includes TDrive-owned large temporary files in the Temporary files category but excludes foreign files.

Cache selection also refuses to adopt a nonempty, unmarked folder named TDrive that is not the known default cache directory, avoiding accidental deletion of user files on a future move/reset/logout. Commit #1026 adds a deliberate exception for the actual OS default cache folder, recognized using os.SameFile.

Full logout can defer removal of old-account thumbnails and photo-backup staging when the selected cache volume is unplugged. A bounded, atomic pending-logout-cache-wipe.json journal records only allowlisted directories; next cache initialization retries them. Mount-write staging is intentionally excluded because a later login could already have live mount writes there.

### Other frontend, media, mount and Android corrections (#1010–#1015, #1018–#1021)

- #1010 iterates Android folder-import batches by immutable files-array length rather than totalFiles, which shrinks as rows are canceled; this prevents tail files from being skipped.
- #1011 restores localized strings in fa, he, ko, pl and uk desktop catalogs that had been replaced with English.
- #1013 strengthens shared media range-cache keys to include peer kind, channel, message, document ID, size and photo variant. Replaced media or user/channel peers with the same numeric ID cannot reuse another document's blocks, while refreshed file references keep identity.
- #1014 merges Archive item resolution into the latest selection state and checks whether the user still selected each member after the async request.
- #1015 moves the MPV IPC Unix socket to a short private temp directory when a deep custom cache path would exceed Unix socket path limits; the directory is removed on failure/process close.
- #1018 corrects a Wails binding documentation comment for ResolveArchiveItem.
- #1019 reports whether Android's decoder honors inSampleSize for JPEG, HEIF/HEIC and WebP, allowing memory reservation to reflect sampled thumbnail size; other formats remain conservatively charged for full decode.
- #1020 makes Linux GVFS mount inspection match the endpoint's encoded path prefix as well as host/port, avoiding stale same-port mount identification.
- #1021 prunes unreferenced staging files from legacy cache roots after recovery, retaining keys referenced by recoverable journal operations and files created after the staging store opened.

### Shared range-cache memory reclamation (#1022–#1023)

A shared media block cache registers an LRU reclaimer with the process memory budget. Non-blocking image admission and HLS/fMP4 segment reservations can ask it to free cached blocks before failing. Reclamation stops when sufficient space is available, preserves blocks held by active readers, and does not flush the cache when memory held by unrelated work makes the reservation impossible anyway.

The blocking Budget.Reserve path also attempts reclaiming once before waiting on its condition variable. This addresses a wait that could otherwise last indefinitely when an idle cache holds memory it could release. Tests cover LRU eviction, preserving non-helpful cache contents, unregister behavior and reclaim-before-wait.

## Final workflow replacement (#1027)

The final commit replaces the normal .github/workflows/ci.yml with a screenshot-only workflow. It triggers on pull requests targeting master, checks out the PR head SHA, installs Node 22 dependencies and Chromium, then runs the dedicated Playwright screenshot configuration. On success it copies docs/screenshots/pr-217 into a temporary repository and force-pushes it to scratch/pr217-shots; it uploads pr-217-screenshots for 14 days. On failure it uploads screenshot diagnostics for 7 days. It grants contents: write for scratch-branch publication.

The file has the same Git blob SHA as PR #10's final screenshot workflow. It removes the regular CI matrix: Go tests/vet, frontend tests/build/typecheck/lint, generated-binding comparison, staticcheck/govulncheck, race testing, browser/WebKit contracts and platform builds are no longer run by this workflow. Merging this branch would substitute screenshot capture for normal validation and give the workflow write permission. This is appropriate only for the explicitly disposable CI mirror.

## CI, screenshots and review evidence

- The exact-head check-runs query returned total_count = 0.
- The repository's queried Actions run inventory contained 33 runs; none matched the PR #11 head SHA, PR number or screenshot branch.
- The artifact listing filtered to pr-217-screenshots returned total_count = 0.
- The source tree at PR #11 head contains 64 PNGs plus INDEX.md. Eight desktop images were re-captured in commit #986. This establishes committed screenshots, not successful Actions artifact upload.
- The PR body says the branch is deleted once images are collected, but that statement is not independent verification of an Actions run or artifact retrieval.
- Issue comments: 0; review submissions: 0. The review-thread endpoint returned no entries but reported a pagination error, so an exhaustive zero-thread claim is not made.
- No local Playwright, Go or frontend tests were executed during this documentation pass. Test changes described above are source-diff evidence, not a claim that this audit reran or passed them.

## Risks and final disposition

| Area | Finding |
|---|---|
| Merge safety | **Do not merge.** The final workflow removes the ordinary CI matrix and grants contents: write; the PR explicitly prohibits merging. |
| CI/artifact | **Unverified.** No exact-head checks, matching Actions run or named artifact were found. |
| Screenshot evidence | 64 PNGs plus index exist in the Git tree; eight desktop captures are refreshed at #986. |
| Plaintext mount mode | New/replaced plaintext files can remain plaintext by preference; plaintext rename-over-encrypted is rejected so the setting cannot silently downgrade an existing encrypted file. |
| Cache/data safety | Staging/cache overlap is refused; unrelated user-owned TDrive directories are not adopted; deferred logout cleanup is allowlisted and excludes mount-write staging. |
| Resource budget | Shared range cache can reclaim idle cached blocks for image/HLS admissions, but retains active-reader charges and does not discard cache when unrelated work makes the request impossible. |
| Inherited inventory | One compare SHA remains unmatched in the first 956 commits inherited through PR #8. |

**Final disposition:** historical screenshot/CI stage, closed, draft, unmerged; do not merge. PR #11's own incremental segment is documented 42/42 (#986–#1027). Cumulative coverage is 1,026/1,027 because of the inherited unmatched SHA. Committed screenshot files are present; screenshot workflow execution and artifact publication remain unverified.