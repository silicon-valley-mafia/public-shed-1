# PR #14 — deep analysis

## Executive conclusion

PR #14 is a **closed, draft, unmerged CI-only staging branch** titled “CI only: saved failed-upload report nits (do not merge)”. Its description says it stages changes for `integration/pr2-pr3`, explicitly says not to merge, and says the PR is closed after the changes move to the integration branch. This audit does not independently verify that the changes landed on that integration branch.

The PR contributes **three commits** after a merge base at PR #13's commit #1069. Its first commit is a large consolidated/reworked implementation of the phone/Android retry and desktop failed-upload persistence work that appeared in PR #13's later five commits. Those five PR #13 commits are not ancestors of PR #14 and must not be counted as inherited. PR #14 then adds saved-error redaction/logout cleanup and regression tests for those privacy behaviors.

**Incremental documentation is complete 3/3.** The inherited prefix has complete SHA coverage, 1,069/1,069, including the supplemental PR #8 source-position #698 entry; adding three PR #14 records gives **1,072/1,072 cumulative coverage**.

**CI failed overall, but the failure is a Windows dependency-verification transport error rather than a reported product compilation or test assertion failure.** Seven checks passed, one failed, three were cancelled and one was skipped. The Windows Wails job failed while Go was verifying downloaded modules against `sum.golang.org`: the runner received HTTP/2 `INTERNAL_ERROR` stream errors. Wails installation failed before the Windows app build could run. The Linux Wails/AppImage job, tests/frontend build, targeted race detector, static/vulnerability analysis, browser contracts, Android build and generated bindings passed.

**Disposition:** historical CI-only evidence; do not merge this PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#14](https://github.com/silicon-valley-mafia/TDrive/pull/14) |
| Title | CI only: saved failed-upload report nits (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-retry-nits` — `f89ace616c49c9fbc02d4aa95fcd1ea9971369d2` |
| Master-to-head compare | 1,072 commits; 585 changed files; +76,222 / −2,189 |
| PR #13 head → PR #14 head | Diverged; PR #14 ahead 3 / behind 5 |
| Merge base | `b60dc9950a940c945e39517029893beab314e7e6` — PR #13 commit #1069 |
| Created / closed | 2026-12-16 19:18:13 / 19:39:15 UTC |

The merge base is PR #13's commit #1069, `fix: keep retry offers that never ran and stop unsafe one-click resends`. Comparing master to that merge base gives 1,069 commits. PR #14 therefore has a 1,069-commit common prefix and its own three-commit suffix.

### Important branch-local numbering

PR #13 commits #1070–#1074 are the five commits after this merge base on PR #13's branch. **None is an ancestor of PR #14.** PR #14 has three different commits numbered #1070–#1072:

- PR #14 #1070 `8cb9642` is a consolidated/reworked retry and report-persistence implementation that overlaps those later PR #13 changes.
- PR #14 #1071 `d940514` adds privacy redaction and logout cleanup.
- PR #14 #1072 `f89ace6` adds regression tests.

Do not transfer PR #13's #1070–#1074 SHAs into the PR #14 ledger. The numbering is local to each branch's ancestry.

### Cumulative ledger accounting

The merge-base prefix contains 1,069 source commits. Existing detailed records cover 1,068 because the inherited PR #8 compare/ledger mismatch remains unresolved. The PR #14 suffix adds three detailed entries, giving 1,071 documented records against the full 1,072-commit master-to-head compare.

## Implementation analysis

### Consolidated phone, Android and desktop retry implementation

PR #14 #1070 combines the major retry and saved-report behavior into one 21-file change (1,789 additions, 60 deletions). It brings together the following areas:

**Phone file picks.** Large picker-origin files are moved into durable upload staging. If the original picker path disappears and a retryable or unknown-outcome failure occurs, TDrive retains the staged copy and maps the original path to it. A retry resolves the original path back to the retained copy. If a new picker selection reuses that path, the old retained copy is released instead of accidentally uploading stale bytes. Retained copies are released after they are no longer referenced, on logout, or by startup cleanup.

**Android folder imports.** A generation counter identifies the currently valid picked document tree. A retry is allowed only while its original tree is still current; a new folder pick invalidates the old opaque document IDs. Android failure reports preserve document IDs, relative paths and the folder IDs created by the first import. Retrying materializes only the failed entries and reuses their original destination folders, rather than recreating the folder tree. A thrown upload window is treated conservatively: files in flight are unconfirmed (Telegram may already have accepted them), while entries not yet attempted remain safe to retry. The UI uses the same distinction between safe Retry and a duplicate-warning resend.

**Mobile Transfers navigation.** A failed upload row that belongs to a known batch gains a Details action. It opens the batch's Activity details, where the failed-file review and retry action live. No Details action is offered for an unrelated failed upload row that has no Activity batch.

**Folder-import notices.** Failed Android folder imports can attach a **Review failed files** action to the completion notice. Desktop import completion notices can also be updated with that action after the report is created, rather than losing the review affordance because the completion event arrived first.

**Bounded report list and desktop restart recovery.** The in-memory failed-upload report list is capped at 20, evicting reports whose retries already started first. Desktop path-based upload reports are persisted separately from notification history, per account, so Activity can restore the Review failed files action after a restart. The persisted report is bounded to 20 entries, seven days and a 1.5 MB snapshot. It stores file paths and retry metadata, not file contents. The report carries the original drive/folder, encryption choice and, for folder imports, per-file destination-relative information. A retry temporarily marks selected files as unknown while it may be sending; after a successful/settled retry they leave the old report, while files that fail again get their own report. If queueing never starts, the original saved failures are restored.

The first commit touches architecture documentation, three new transfer retry/restart test files, transfer orchestration, mobile Transfers UI and tests, failed-upload modal/store/history, Activity persistence, Android upload staging and native upload retry tests. It brings together Android/phone retry handling and desktop persisted failed-file review rather than changing the core Telegram upload protocol.

### Privacy and logout corrections

PR #14 #1071 refines what the desktop report stores and when local paths are removed:

- Failure messages, per-file import messages and the import interruption note pass through `safeUploadError` before they are persisted/restored. The redaction removes local absolute paths and capability-style URLs (including file/content/blob/TG URI forms), and then uses the existing `toAppError` classification/secret-redaction path. Stored display text is bounded to 300 characters.
- The report retains the original source path itself because retry needs that exact path. The regression test deliberately verifies that the path is preserved while the same path is absent from the saved failure message.
- The optional `importInterruption` note is now carried through the saved-report schema and reconstructed after restart; otherwise the reason the import was interrupted would disappear from the restored review.
- Both soft and full logout remove all `tdrive.failed-upload-reports.v1.*` localStorage records. Soft logout removes the persisted records but leaves the current in-memory reports for the running session; full logout also clears the in-memory reports through the existing full-history cleanup. Unrelated localStorage keys are not removed by the soft-logout helper.

The result is a deliberate trade-off: disk persistence still contains the source path required for retry while the account is active, but error copy no longer duplicates private local locations or capability URLs. The paths are removed from local storage on any logout and reports expire after seven days or when dismissed/evicted/settled.

### Regression tests

PR #14 #1072 adds `failed-upload-report-history.dom.test.ts`. It verifies that:
1. the source path remains in the saved record for retry, while failure and interruption messages do not contain the private path;
2. a report survives an account detach/reattach (the test's restart simulation) with its interruption note; and
3. the soft-logout helper removes the saved report key but preserves an unrelated localStorage entry and leaves the current session's report list intact.

The combined PR #14 #1070 change also adds tests for Android folder retries, browser/URL import retries, desktop restart retry, mobile Activity Details navigation and upload-source retention. The end-to-end restart test is changed to expect Review failed files to remain available until Activity history is cleared.

## CI and review evidence

The exact PR #14 head has a matching Actions run:

- [CI run #544 / run ID 49882654474](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49882654474), head SHA `f89ace616c49c9fbc02d4aa95fcd1ea9971369d2`, branch `scratch/stage-retry-nits`, event `pull_request`, 2026-12-16 19:18:18–19:35:44 UTC.
- Final run conclusion: **failure**. Its 12 checks comprise **7 success, 1 failure, 3 cancelled and 1 skipped**.
- Successful checks: Tests and frontend build; Static and vulnerability analysis; Android build (arm64-v8a); Generated bindings; Browser frontend contracts; Targeted race detector; Wails build (linux/amd64).
- Tests and frontend build reports successful media parser/runtime and packaging helper tests, frontend typecheck, lint, coverage tests, frontend build, Go tests and Go vet.
- Browser frontend contracts and its WebKit gallery-contract step succeeded. This differs from PR #13's run, where the Browser frontend contracts job failed.
- The Windows Wails job failed at **Install Wails** before **Build Wails app**. Its log shows successful earlier Windows media parser/packaging, cache/auth/logout, daemon/mount/folder-download, Windows CLI package and offline CLI smoke checks. The failure then occurs while Go verifies downloaded module checksums against `sum.golang.org`: several lookups return `stream error: ... INTERNAL_ERROR; received from peer`. This is a dependency-verification transport failure, not a reported Go compile error or failing product test. It nevertheless means the Windows Wails app build and downstream Windows installer steps did not run.
- Wails macOS/arm64, iOS simulator/device and the separate WebKit media-contract job were cancelled. Windows Store sideload package was skipped. Linux Wails build and AppImage smoke packaging completed successfully.
- Two run artifacts were uploaded: [Android arm64 CI artifact, ID 17040185650](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49882654474/artifacts/17040185650) and [AppImage smoke artifact, ID 17039343184](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49882654474/artifacts/17039343184).
- PR review submissions = 0 and issue comments = 0. The review-thread query returned no entries but also a pagination error, so a complete zero-thread assertion is not made.
- No local tests were run during this documentation audit.

## Risks, limits and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; body says CI-only staging. Its statement that changes move to integration was not independently verified here. |
| CI | Overall failure, not green: seven checks passed, Windows Wails dependency verification failed, three jobs were cancelled and one was skipped. |
| Windows validation | The job's earlier native/CLI checks passed, but Wails installation failed at Go checksum-database lookup; Windows app build and installer did not run. |
| Report privacy | Error copy is redacted, but the exact local source paths remain in per-account local storage while needed for retry. Logout removes persisted paths; the report list is also bounded by count, age and snapshot size. |
| Retry safety | Preserve the distinction between safe-to-retry files and unconfirmed sends. Unknown outcomes must require explicit acknowledgement because Telegram may already contain the file. |
| Android source ownership | Retry depends on the same still-valid document-tree generation; a new picker selection invalidates old IDs. |
| Inherited inventory | Complete SHA coverage in the common prefix, including PR #8's supplemental source-position #698 entry. The five PR #13 post-merge-base commits are not in PR #14 ancestry. |
| Patch visibility | Commit stats enumerate 21 files for PR #14 #1070; the available GitHub commit-detail patch response exposed only 10 file patches. Core transfer, report-history, logout and staging files were additionally inspected at the PR head; the ledger records the complete stats-based file inventory and does not claim all 21 patch hunks were independently available. |

**Final disposition:** PR #14's three-commit suffix is documented 3/3. Cumulative compare-SHA coverage is 1,072/1,072. The saved-report nits meaningfully improve privacy and logout cleanup, but the exact-head CI run failed in Windows dependency checksum verification and had three cancelled jobs. PR #14 remains a closed, unmerged CI-only branch; do not merge.