# PR #13 — deep analysis

## Executive conclusion

PR #13 is a **closed, draft, unmerged CI-only validation branch**, titled “CI only: retry fixes for phone picks, Android folders, folder-import notice (do not merge)”. Its body says the worker-written fixes were being checked before transfer to `integration/pr2-pr3` / the upstream TDrive#217 work and explicitly says not to merge. This PR is not the integration destination; this audit does not claim the commits were subsequently transferred.

The branch adds 46 commits after its merge base with PR #12. Although the title emphasizes phone picks, Android folders and folder-import retry notices, the suffix also changes mount-write encryption, source-copy retry, upload/download recovery, URL-import sizing and timeouts, cache ownership, Telegram message reconciliation, naming conflicts, search, trash restoration and saved failed-upload reports.

**Incremental documentation is complete 46/46.** The common inherited prefix has complete SHA coverage, 1,028/1,028, including the supplemental PR #8 source-position #698 entry; adding 46 gives cumulative coverage of **1,074/1,074**. PR #12's final screenshot-only workflow commit is not an ancestor of PR #13; PR #13 has its own different commit #1029.

**CI was mixed, not green:** the exact PR head ran the regular CI workflow. Six check jobs succeeded, one failed and five were cancelled. Go tests/vet, frontend typecheck/lint/coverage/build, targeted race tests, staticcheck/govulncheck, generated bindings, Android and Windows builds passed. Chromium browser contracts passed 218 tests. The WebKit gallery suite had seven passes and one timeout while clicking the Media navigation button. The overall run concluded `cancelled`, and the failed-job artifact was uploaded.

**Disposition:** retain as historical CI evidence only. Do not merge or approve this PR as a release/integration PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#13](https://github.com/silicon-valley-mafia/TDrive/pull/13) |
| Title | CI only: retry fixes for phone picks, Android folders, folder-import notice (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-retry-all` — `95d6ecf5357d470ea7dd9bf6fdabac5838447794` |
| Master-to-head compare | 1,074 commits; 583 changed files; +76,126 / −2,173 |
| PR #12 head → PR #13 head | Diverged; PR #13 ahead 46 / behind 1 |
| Merge base | `78c79f3066e49c194a34e711b3ab5b05ac8f855f` — PR #12 commit #1028 |
| Created / closed | 2026-12-16 17:43:18 / 18:39:39 UTC |

PR #12's commit #1028 (the Mount encryption switch inset fix) is the merge base. PR #12's own #1029 screenshot-only workflow is not in PR #13's ancestry. PR #13 therefore contributes a separate suffix numbered #1029–#1074. **PR #13 #1029 is a Mount screenshot refresh; it is not PR #12 #1029's screenshot-only workflow.**

### Cumulative ledger accounting

The common prefix at the PR #13 merge base is 1,028 source commits, and all 1,028 source SHAs are documented. PR #8 contributes all 956 source SHAs (955 numbered legacy records plus the supplemental source-position #698 entry); PR #9 adds the 27 shared commits #957–#983; PR #10 contributes #984–#985; PR #11 contributes #986–#1026; and PR #12 contributes its screenshot refresh #1027 and Mount inset fix #1028. PR #11's alternate workflow commit #1027 and PR #12's alternate workflow commit #1029 are excluded because they are not ancestors of PR #13.

Adding PR #13's 46 commits gives complete SHA coverage of 1,074/1,074 against the master-to-head comparison. The formerly unmatched PR #8 source SHA is represented by its supplemental source-position #698 entry.

## Incremental change themes

### Mount encryption safety and source-copy recovery

The first code change after the screenshot refresh protects editors that save an encrypted mounted file by moving/deleting the original before writing a replacement at its old path. When the “encrypt new files” preference is enabled, the mount session remembers recently vacated encrypted paths for a bounded one-minute window, so a replacement PUT is still encrypted. This closes a save pattern that could otherwise downgrade an encrypted file to plaintext. The PR #13 screenshot refresh re-captures the Mount settings row after PR #12's CSS inset fix; visual inspection confirms the updated image has the intended inset.

Source-copy retry receives a related correction: an accepted transformed upload can have a body but still be missing its Telegram document pin. Retrying must re-run body preparation/pinning before publication, otherwise verification repeatedly fails on the unpinned transformed part. Activity now persists “downloading” and “encrypting” stages while long copy transforms are underway. A transient source-drive sync error no longer poisons the worker's cached sync result; it retries on a subsequent file, while success and permanent “copy not allowed” results remain memoized.

### Safe file lifecycle, cache and upload handling

The branch narrows URL-import workspace cleanup to validated absolute payload paths directly inside a `tdrive-url-import-*` directory. This prevents cleanup code from treating an empty or unexpected path's parent as an arbitrary working/user directory. It also corrects Telegram post URL parsing to reject IDs above signed 32-bit maximum, disables automatic updates when the configured cache directory is empty, refreshes the displayed cache path after selecting the default and keeps the restart hint unless the backend explicitly reports that no restart is needed.

Other concurrency and recovery fixes include retrying a process-lock acquisition when a transient status probe temporarily owns the lock; not marking Telegram files deleted when `channels.getMessages` returns an inexact/unconfirmed response; preferring the message ID returned by Telegram's random-ID mapping; and avoiding Telegram pool backoff when only the caller's context timed out.

The CLI receives an explicit cache-location load mode that does not run pending cache cleanup. This avoids deleting a cache directory that may still be in use by the GUI or daemon when a CLI command runs beside it.

### Projection, naming, search and trash correctness

Several changes protect the projection from treating uncertain or ambiguous state as fact:

- CLI path resolution refuses ambiguous duplicate sibling folder names instead of selecting the first result.
- Trash shows encrypted files' plaintext size, not the larger ciphertext size.
- Folder-trash records the exact set of live descendants it removed. Restore revives only those recorded members; files already gone before the folder was trashed remain gone. Old trash entries without membership records retain legacy restore behavior. Membership rows are cleared on restore, hard-delete, channel delete and relevant rebuild/migration paths.
- Search escapes backslash, percent and underscore so they match literally rather than acting as SQL LIKE wildcards. A follow-up test-only commit removes a forbidden backslash filename from a fixture; it does not relax portable filename rules.
- Folder creation, file/folder rename and move, archive import and folder copy gain case-insensitive sibling-name conflict handling. Imported archive roots and subfolders are renamed consistently even when a case-sensitive source contains both `Docs` and `docs`.
- A resumable download discard re-reads its job after stopping the active run, avoiding a stale snapshot deleting the journal while the previous file still needs recovery.
- UTF-8 tool output sanitization removes invalid bytes before truncation, preserving valid trailing text after an invalid byte.
- Resumable upload discard can remove remote parts whose attachment metadata no longer matches the job. A later commit refines resume identity: Telegram may rewrite attachment names, so names are cosmetic; upload ID, sender, part index, size and part hashes are the meaningful checks.

### Shared staging and URL/browser acquisition

Mount-write recovery now distinguishes this install's owned legacy staging roots from a shared legacy root another TDrive installation may still use. Journaled files in a shared root can be read and removed when this install owns the journal entry, but the root is not quota-counted or pruned. This is paired with the CLI cache cleanup isolation above.

URL acquisition excludes transient yt-dlp FFmpeg post-processing files matching `.temp.` from the staging watchdog's byte accounting, avoiding a temporary double charge while a merge is in progress; the completed payload is still checked. Later fixes raise URL downloads and browser drops to the same 40 GiB per-file cap as picked files, remove the default wall-clock overall timeout for large/rate-limited transfers, and enforce a ten-minute no-progress stall timeout for yt-dlp and aria2c. A caller-supplied overall timeout still applies.

The URL/Archive batch budget is increased so it can accommodate every queued item at the per-file limit, with allowance for a full restart from zero. Items are still acquired, staged, uploaded and removed sequentially, and per-file/cache-headroom checks still apply. Staged payloads above the resumable-upload threshold are retained for restart recovery instead of being deleted while a durable upload job still needs them.

The URL review flow also rechecks the current selection after its asynchronous duplicate check. If rows, names, encryption choice or modal payload changed while checking, it queues from the current selection instead of the stale snapshot.

### Failed-upload retry and report persistence

The final sequence makes retry offers safer and more complete across desktop, phone, Android and browser imports:

- Definite failures (for example a rejected upload part, exhausted flood wait or local read error) become retryable. Cases where Telegram may already hold the file, projection is pending, a durable resumable job exists, the source changed/vanished, the file is empty/too large or the operation was cancelled remain excluded from an ordinary fresh retry.
- Unknown send outcomes are reported separately as unconfirmed. They are only resent after an explicit duplicate warning; the UI does not present them as an ordinary safe retry. Folder imports and dropped/pasted browser items use the same separation.
- Browser dropped/pasted sources can be retried while the app session remains alive. Unconfirmed browser items require an Activity confirmation; a retry offer that never starts (queue full, vault still locked or queued row removed) is restored rather than lost.
- Android folder imports can retry only failed entries, preserving their original destination subfolders and reusing the selected folder grant. Closing the picker without choosing another folder does not invalidate the held folder; a genuinely new pick does. Retry errors after the vault prompt are surfaced even when the modal has closed. Staged phone copies are retained while needed, then released when reports/retries are removed or the session ends. Phone picker reports are not restored after restart because the picker copies do not survive it.
- Desktop path-upload failure reports are saved separately from notification history, per account, with bounds of 20 reports, seven days and a 1.5 MB snapshot. They preserve source paths and, for folder imports, per-file relative path/destination metadata so Activity retry review survives restart. They do not save file bytes. Clearing Activity history clears these reports; logout clears them across accounts.
- Follow-up review corrections keep saved-report updates attached to the account that queued the retry, use both source path and import-relative path as the file key, prevent one oversized report from evicting all other reports, and retain unconfirmed state if a retry is cancelled before its outcome is known.

These changes create a consistent distinction between “known not sent, safe to retry” and “possibly already sent, retry only with duplicate acknowledgement.” That distinction is central to the retry UX and its correctness.

## CI and review evidence

The exact PR #13 head has one matching Actions run:

- [CI run #542 / run ID 49872184639](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49872184639), head SHA `95d6ecf5357d470ea7dd9bf6fdabac5838447794`, branch `scratch/stage-retry-all`, event `pull_request`, 2026-12-16 18:28:21–18:39:58 UTC.
- Final run conclusion: `cancelled`. The 12 check runs comprise **6 success, 1 failure, 5 cancelled**.
- Successful checks: Tests and frontend build; Targeted race detector; Static and vulnerability analysis; Android build (arm64-v8a); Wails build (windows/amd64); Generated bindings.
- The Tests and frontend build job reports passing media helper contracts, frontend typecheck, lint, test coverage, frontend build, Go tests and Go vet. The targeted race job, staticcheck and govulncheck job, generated bindings check, Android build and Windows build all report success.
- Browser frontend contracts: Chromium reported **218 passed**. Its subsequent WebKit gallery suite reported **7 passed / 1 failed**. The failing test was `gallery loads binary thumbnails and one explicitly opened original stream` in `frontend/e2e/app.spec.ts:534`; Playwright's 15-second `locator.click()` timed out while trying to click the resolved Media navigation button because it did not become visible/enabled/stable. The logs identify the failing interaction, not a proven root cause in the PR code.
- The failed-browser artifact `playwright-failure-artifacts` was uploaded successfully (artifact ID `17033434569`): [open it from the Actions run](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49872184639/artifacts/17033434569).
- Wails macOS/arm64, Linux/amd64, iOS archive/simulator, separate WebKit media contracts and Windows Store package jobs were cancelled. The Linux job had already completed native cache/auth/logout, mount/folder-download, CLI build/smoke and Wails app-build steps before its AppImage smoke step was cancelled; do not call the whole Linux job successful.
- Exact-head check-runs returned 12. PR review submissions = 0 and issue comments = 0. The review-thread query returned no entries but also a pagination error, so a complete zero-thread assertion is not made.
- No local tests were run during this documentation audit.

## Risks, limitations and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; PR body explicitly prohibits merging and describes a temporary CI check. |
| CI | Mixed and ultimately cancelled: six successes, one Browser frontend contracts failure and five cancellations. Not a green full-matrix run. |
| WebKit failure | One gallery navigation click timed out; seven WebKit tests passed. Logs do not establish whether the cause is test flakiness, environment timing or a product regression. |
| Retry safety | Preserve non-retryable classification for unknown outcomes, projection pending and resumable jobs; require explicit acknowledgement before potentially duplicating a remote file. |
| Persisted reports | Bounded and per-account, but local source paths and failure metadata are persisted locally in app web storage; no file contents are saved. |
| URL acquisition | 40 GiB per-file cap and larger batch budgets are intentional; sequential staging/upload and cache-headroom checks remain important constraints. |
| Integration | PR body says changes are to be transferred to the integration branch; this audit does not verify that transfer. |
| Inherited inventory | Complete: all inherited source compare SHAs are documented, including PR #8's supplemental source-position #698 entry. |

**Final disposition:** PR #13's 46-commit incremental suffix is documented 46/46. Cumulative compare-SHA coverage is 1,074/1,074. The Mount screenshot is refreshed after the inset fix. CI provides substantial passing evidence but is not green: one WebKit gallery test failed and five check jobs were cancelled. PR #13 remains a closed, unmerged, CI-only branch; do not merge.