# Pull request documentation — silicon-valley-mafia/TDrive

This directory contains an evidence-based history of fork PRs #1–#19 in [silicon-valley-mafia/TDrive](https://github.com/silicon-valley-mafia/TDrive).

## Scope and method

- Source repository: `silicon-valley-mafia/TDrive` (read-only during this project).
- Target repository: `silicon-valley-mafia/public-shed-1`.
- Every PR receives a numbered directory, a deep-analysis summary, and a commit-by-commit record.
- Commit-level claims must be based on the actual commit diff and available PR context. Author intent is distinguished from observed code behaviour.
- Resolution labels: **Resolved**, **Partially resolved**, **Unresolved**, or **Unverified**. A closed PR is not automatically considered merged or resolved.
- Missing patches, truncated diffs, tests not independently run, and ambiguous intent must be called out explicitly.
- Related PRs and staging-only PRs are documented as such; no assumptions that PR numbers correspond to upstream PR numbers.

## Progress

| PR | Folder | Commit inventory | Diff audit | Documentation |
|---:|---|---|---|---|
| #1 | [PR-01/](PR-01/) | 35 | 35 | Complete |
| #2 | [PR-02/](PR-02/) | 522 | 522 | Complete |
| #3 | [PR-03/](PR-03/) | 423 | 423 | Complete |
| #4 | [PR-04/](PR-04/) | 1,090 | 1,090 (1,089 numbered + 1 supplemental) | Commit ledger and deep analysis refreshed through #1089; latest CI aggregate failed/incomplete |
| #5 | [PR-05/](PR-05/) | 423 | 423 | Complete |
| #6 | [PR-06/](PR-06/) | 7 | 7 | Complete |
| #7 | [PR-07/](PR-07/) | 953 | 953 (952 numbered + 1 supplemental) | Complete |
| #8 | [PR-08/](PR-08/) | 956 | 956 (955 numbered + 1 supplemental) | Complete |
| #9 | [PR-09/](PR-09/) | 984 | 28 incremental (984 cumulative) | Incremental docs complete; CI/artifact unverified |
| #10 | [PR-10/](PR-10/) | 986 | 3 incremental (986 cumulative) | Incremental docs complete; CI/artifact unverified |
| #11 | [PR-11/](PR-11/) | 1,027 | 42 incremental (1,027 cumulative) | Incremental docs complete; CI/artifact unverified |
| #12 | [PR-12/](PR-12/) | 1,029 | 3 incremental (1,029 cumulative) | Incremental docs complete; CI/artifact unverified |
| #13 | [PR-13/](PR-13/) | 1,074 | 46 incremental (1,074 cumulative) | Incremental docs complete; CI mixed/failed; do not merge |
| #14 | [PR-14/](PR-14/) | 1,072 | 3 incremental (1,072 cumulative) | Incremental docs complete; CI failed Windows dependency verification; do not merge |
| #15 | [PR-15/](PR-15/) | 1,073 | 3 incremental (1,073 cumulative) | Incremental docs complete; 24 desktop locales updated; CI cancelled after Linux AppImage smoke auth failure; do not merge |
| #16 | [PR-16/](PR-16/) | 1,073 | 2 incremental (1,073 cumulative) | Incremental docs complete; CI failed Linux AppImage smoke BuildKit pull; do not merge |
| #17 | [PR-17/](PR-17/) | 1,077 | 5 incremental (1,077 cumulative) | Incremental docs complete; workflow marked failure but all completed checks passed; 3 cancelled, 1 skipped; do not merge |
| #18 | [PR-18/](PR-18/) | 1,075 | 2 incremental (1,075 cumulative) | Incremental docs complete; #1074 exact PR17 tree replay; #1075 new pending-create/hard-delete/Android fixes; CI workflow failure unexplained; do not merge |
| #19 | [PR-19/](PR-19/) | 3 | 3 | Complete — public Google Drive file-link support added; exact-head CI failed in govulncheck, 2 jobs cancelled, 1 skipped; do not merge |

* PR #4's 2026-12-21 compare snapshot reported 1,079 commits ahead and documented 1,078 numbered records plus the supplemental, unnumbered entry at source compare position #698 (`df4030a98717dab2179ab53fd41edb91af18723b`). The head later advanced; see the 2026-12-24 checkpoint in PROJECT-TRACKER.md and PR-04/analysis/DEEP-ANALYSIS.md.
* PR #4's current head was rechecked on 2026-12-24: `f5be48ef62bdcb4ee7858ca54431c932405bbdd0`, 1,090 compare commits. Commits #1079–#1089 are documented in the PR-04 ledger; cumulative SHA coverage is 1,090/1,090 (1,089 numbered + 1 supplemental). Exact-head Actions run 51366270480 attempt 2 has aggregate failure; eight job groups passed, WebKit/iOS/macOS were cancelled and Windows Store was skipped. Do not describe it as fully green.
* Live verification on 2026-12-24 queried PRs #1–#18 directly: all 18 live head SHAs and commit counts match the destination inventory. No newer commit suffix was found beyond PR #4 #1079–#1089, now documented. The full head snapshot and states are recorded in PROJECT-TRACKER.md.
* PR #7's exact base/head compare reports 953 commits ahead. All 953 source SHAs are documented by 952 numbered records plus the same supplemental source-position #698 entry. Its head remains `e996883b3bc883ed0d43fb16c09762ab19704d5b` (legacy record #952); the supplemental entry preserves all existing record references.
* PR #8's exact base/head compare reports 956 commits ahead. All 956 source SHAs are documented by 955 numbered records plus the supplemental source-position #698 entry. Its head remains `9952dce3f8a3bd1f5d1a43540ac4068ec33ee07f` (legacy record #955).
* PR #9's exact base/head compare reports 984 commits ahead; comparing it with PR #8 confirms 28 incremental commits (#957–#984). The PR #9 ledger links to PR #8 for inherited history; all 984/984 cumulative compare SHAs are documented, including PR #8's supplemental source-position #698 entry. PR #9 is closed, unmerged and explicitly `[DO NOT MERGE]`; its final workflow replaces normal CI with screenshot capture and grants `contents: write`. No exact-head Actions run/checks or current scratch screenshot branch were found, so CI/artifact success is unverified.
* PR #10's master-to-head compare reports 986 commits. PR #9 head and PR #10 head diverge: PR #10 is 3 commits ahead / 1 behind with PR #9 commit #983 as merge base. PR #9's final workflow commit #984 is not an ancestor; PR #10 has its own incremental commits #984–#986. Its #984 commit adds 64 PNG screenshots plus an index; #986 replaces normal CI with the same screenshot-only workflow. No exact-head run/checks or `pr-217-screenshots` artifact was found, so workflow/artifact success remains unverified.
* PR #11's master-to-head compare reports 1,027 commits. PR #10 head and PR #11 head diverge: PR #11 is 42 commits ahead / 1 behind, with PR #10 commit #985 as merge base. PR #10's workflow commit #986 is not an ancestor; PR #11 has its own 42-commit suffix #986–#1027. The screenshot directory contains 64 PNGs plus INDEX.md and #986 refreshes eight images. The final workflow matches PR #10's screenshot-only workflow. No exact-head check runs, matching Actions run or pr-217-screenshots artifact were found, so workflow/artifact success remains unverified; PR #11 is closed, unmerged and explicitly `[DO NOT MERGE]`.
* PR #12's master-to-head compare reports 1,029 commits. PR #11 head and PR #12 head diverge: PR #12 is 3 commits ahead / 1 behind, with PR #11 commit #1026 as merge base. PR #11's workflow commit #1027 is not an ancestor; PR #12's own suffix is #1027–#1029 (a different #1027 SHA). Its screenshot set contains 65 PNGs plus INDEX.md, including the new Settings > Mount scene. Important: that screenshot commit precedes the Mount-row inset CSS fix in the next commit, and the committed image still appears to show the pre-fix inset. The final workflow is identical to the PR #10/#11 screenshot-only workflow. No exact-head checks, matching Actions run or pr-217-screenshots artifact were found; CI/artifact success remains unverified. PR #12 is closed, unmerged and explicitly `[DO NOT MERGE]`.
* PR #13's master-to-head compare reports 1,074 commits (583 changed files; +76,126/−2,173). PR #12 head and PR #13 head diverge: PR #13 is 46 commits ahead / 1 behind, merge base PR #12 commit #1028. PR #12's workflow commit #1029 is not an ancestor; PR #13 has its own #1029–#1074 suffix (its #1029 refreshes the Mount screenshot after the inset fix). It documents 46/46 incremental commits and 1,074/1,074 cumulative source SHAs, including the supplemental PR #8 entry. Exact-head CI run #542 (49872184639) completed cancelled: six checks succeeded, Browser frontend contracts failed (218 Chromium passes; WebKit 7 pass / 1 timeout) and five jobs were cancelled. Failure artifact 17033434569 was uploaded. PR #13 is closed, draft, unmerged and explicitly `[DO NOT MERGE]`; changes are a temporary validation branch, not proof of integration.
* PR #14's master-to-head compare reports 1,072 commits (585 changed files; +76,222/−2,189). It diverges from PR #13: 3 ahead / 5 behind, merge base at PR #13 commit #1069 (`b60dc99`). PR #13's commits #1070–#1074 are not ancestors; PR #14 contributes its own #1070–#1072 suffix. It documents 3/3 incremental commits and 1,072/1,072 cumulative source SHAs, including the supplemental PR #8 entry. Exact-head CI run #544 (49882654474) failed overall: seven checks passed, Windows Wails failed during Go module checksum verification against `sum.golang.org` (HTTP/2 stream `INTERNAL_ERROR`), three jobs were cancelled and Windows Store package was skipped. Linux AppImage smoke and Android artifacts were uploaded. PR #14 is closed, draft, unmerged and explicitly `DO NOT MERGE`; its body says changes move to integration, but that transfer is not independently verified.
* PR #15's master-to-head compare reports 1,073 commits (585 changed files; +76,366/−2,189). It diverges from PR #14: 3 ahead / 2 behind, merge base at PR #14 commit #1070 (`8cb9642`). PR #14 commits #1071–#1072 are not ancestors; PR #15 has its own #1071–#1073 suffix, with #1071 replaying the privacy/logout fix and regression test together. Its two translation commits add six retry strings to 24 desktop locale catalogs; key presence and `{drive}`/`{count}` placeholders were checked in all 24. It documents 3/3 incremental commits and 1,073/1,073 cumulative source SHAs, including the supplemental PR #8 entry. Exact-head CI run #546 (49892739154) concluded cancelled: seven checks passed; the Linux Wails job failed during AppImage smoke after BuildKit received `unauthorized: incorrect username or password` from Docker Hub; four jobs were cancelled. Windows and Android artifacts were uploaded; no AppImage smoke artifact was uploaded. PR #15 is closed, draft, unmerged and explicitly `DO NOT MERGE`; the claimed integration transfer was not independently verified.
* PR #16's master-to-head compare reports 1,073 commits (588 changed files; +77,209/−2,210). It diverges from PR #15: 2 ahead / 2 behind, merge base PR #15 commit #1071 (`c730da5`, the saved-report privacy/logout fix). PR #15's later locale commits #1072–#1073 are not ancestors; PR #16 has its own suffix #1071–#1072 (consolidated translations, then the bug-fix batch). The translation commit adds six retry strings to all 24 desktop locale catalogs; all keys and `{drive}`/`{count}` placeholders were checked at the PR #16 head. Its commit message identifies the translations as machine-generated and invites native review. The bug-fix commit spans 29 files: CLI import/daemon cancellation, URL prefetch retry, source-copy cancellation/recovery, password-reset refresh, Telegram message attribution, logout WAL cleanup and cache-settings behavior. It documents 2/2 incremental commits and 1,073/1,073 cumulative source SHAs, including the supplemental PR #8 entry. Exact-head CI run #548 (49902387269) failed overall: seven checks passed; Linux Wails/AppImage smoke failed after BuildKit's Docker Hub pull hit `toomanyrequests: too many failed login attempts`; three jobs were cancelled and Windows Store packaging was skipped. Windows and Android artifacts were uploaded; no AppImage smoke artifact was uploaded. PR #16 is closed, draft, unmerged and explicitly `DO NOT MERGE`; its claimed transfer to integration is not independently verified.
* PR #17's master-to-head compare reports 1,077 commits (642 changed files; +78,622/−2,390). It diverges from PR #16: 5 ahead / 1 behind, merge base PR #16 commit #1071 (`697ba6f`, desktop locale update). PR #16's bug-fix #1072 is not an ancestor; PR #17 #1073 replays its 29-file patch exactly (identical paths, resulting blob SHAs and patch content). PR #17 then adds #1074 auth/daemon/media/mount recovery fixes, #1075 projection/login/encryption/rendition/sync/Telegram fixes, #1076 Android/iOS/Windows/frontend fixes, and #1077 a one-line thumbnail test-cache fixture correction. Five incremental commits are documented; the 1,072-commit common prefix has complete SHA coverage, giving 1,077/1,077 cumulative coverage including the supplemental PR #8 source-position #698 entry. Exact-head Actions run #551 (49917296849) is marked failure at workflow level, but the 12 reported check-runs show eight success, three cancelled and one skipped, with no failed check-run: the reason for the top-level conclusion is not visible in the job records. All completed jobs passed, including tests/frontend build, race, static/vulnerability, browser contracts, generated bindings, Android, Windows Wails and Linux Wails/AppImage smoke. AppImage smoke, Windows and Android artifacts were uploaded. PR #17 is closed, draft, unmerged and explicitly `DO NOT MERGE`; the stated move to integration is not independently verified.
* PR #18's master-to-head compare reports 1,075 commits (647 changed files; +79,266/−2,458). It diverges from PR #17: 2 ahead / 4 behind, with merge base at PR #17 commit #1073 (`433987b`). PR #18 #1074 has the same Git tree SHA as PR #17 HEAD and exactly consolidates PR #17's four later commits #1074–#1077 (same 67-path union; no new tree content). #1075 adds WebDAV deferred-empty-create visibility and flush-before-MOVE, unbounded post-commit hard-delete cleanup after the durable marker, Android folder-picker generation IDs and retired-pick lifetimes, Android notification-action delivery after page load, and strict channel E2E mock updates. Two incremental commits are documented; the 1,073-commit common prefix has complete SHA coverage, giving 1,075/1,075 cumulative coverage including the supplemental PR #8 source-position #698 entry. Exact-head run #553 (49926127898) is marked failure, but the 12 jobs show 9 success, 2 cancelled, 1 skipped and the failed-job log query returned zero failed jobs. iOS simulator, AppImage, Android and Windows artifacts were uploaded. Run #554 (49928170517) on the same head SHA and `integration/pr2-pr3` was cancelled (8 success, 4 cancelled); Android and Windows artifacts uploaded. PR #18 is closed, draft, unmerged and explicitly `DO NOT MERGE`; the exact head was tested on the integration branch, but master/production merge is not established.
* PR #19 has an exact 3-commit inventory and is fully documented through head `fffaf4b61478811222048ba5cf700e3bfdf779bf`. Commit #3 adds public Google Drive file-link resolution and one-time virus-scan confirmation handling. Latest exact-head Actions run 51329041986 failed in `govulncheck` on four Go 1.26.11 standard-library findings (tool-reported fix: Go 1.26.12), with macOS/iOS cancelled and Windows Store skipped. PR #19 remains closed, unmerged, draft and DO NOT MERGE.

See [PROJECT-TRACKER.md](PROJECT-TRACKER.md) for the cross-session checkpoint and [METHODOLOGY.md](METHODOLOGY.md) for the required commit template.


## PR #2 audit update — 2026-12-21

The detailed commit audit now covers **456 of 522 commits**. Phase W has advanced through W-20. #449 adds a crash/restart cache-temp cleanup scenario covering five TDrive-owned scratch prefixes and verifies that startup cleanup removes those artifacts while preserving unrelated cache data, the volume marker and the persisted preference. The restart is simulated by resetting package state and reloading configuration in-process, not by launching a new daemon.

W-18 was initially treated as a Windows 8.3 path-comparison test issue after run 399. #451/#452 replace string assertions with directory identity checks, and #453 makes the W-20 assertion use os.SameFile. The reviewer then identified a product-level defect: CacheDir() itself returns the caller's short path before restart and a canonical long path after persisted reload. #455 records that issue; #456 adds a test-first regression for stable CacheDir() spelling and safe handling of a pending cleanup target that aliases the active cache. The product fix is not in this batch; it begins at #457.

Run 401 on #452 reports Tests/frontend, Static, Generated bindings and Android passing, while Windows failed the W-20 spelling assertion; Linux, Race and Browser were still running at the last agent-log snapshot. #453 adjusts the test, but #456's stronger regression is marked [skip ci] and has no exact-head validation yet. W-18 must therefore remain open at this checkpoint. Direct Actions job retrieval returned 404; statuses are attributed to source reviewer/agent-log entries. No local Go tests, compile, gofmt or frontend tests were run; the source requires Go 1.26.11 while the available toolchain is 1.23.2. The write-path snapshot/telemetry boundaries already documented remain relevant. W-21–W-24 and Phase Z are still to be audited.

The source PR remains open/not draft/not merged. Source TDrive was not modified by this documentation audit.

The next unreviewed commit is **#457**, SHA 554993ea67c1ea2b839b40a366dd2fddc40ca7e6 (W-18 canonicalize selected cache base paths). There are **66 commits remaining** in PR #2.

The source PR remains open, not draft and not merged. Source TDrive remains read-only.








## PR #2 audit update — commits 473–492 (2026-12-21)

The detailed audit now covers **492 of 522 commits**. This 20-commit batch records the broader Windows path expectation sweep (#473), closes D-R4-4 with its waiter/limit-decrease contract and prior CI evidence (#474), strengthens the two W-23 Windows assertions against self-confirming expectations (#475–476), and adds Phase W coverage for source-local multipart staging, download cancellation, encrypted preview, thumbnail failure cleanup, WebDAV remote-failure recovery, encrypted archive import, photo-backup cancellation, malformed daemon preferences and daemon startup-loader transitions (#477–492).

The CI chronology is important. Run 48400399597 on #482 exposed four write-path harness expectation/parser defects, not four established product regressions; #483 corrected the component/category mapping, folder workspace event count, quoted cache-path parsing and HTTP 503 expectation. Run 48405066064 on #487 then exposed one remaining unquoted cache_dir parser defect on Linux/Windows; #488 fixed it and #489–491 record reviewer acceptance. Neither run gives a complete green result for the corrected head. In particular, W-23's updater/services tests were not reached in the failing Windows native step.

D-R4-4 is marked DONE. W-B1–W-B3 are marked T based on recorded prior runs; W-B4 remains pending because the new source-local Linux scenario has not been validated. No local Go tests/build/gofmt/frontend tests were run.

The next unreviewed commit is **#493**, SHA 96617a8f8d93af74e9ec6981744944f5031f6936 (W-17 reject replacement cache volume identity at daemon startup). There are **30 commits remaining** in PR #2.

## PR #2 audit update — commits 493–512 (2026-12-21)

The detailed audit now covers **512 of 522 commits**. This 20-commit batch adds W-17/W-18/W-20 safety test cases, deletes the source-side .review workspace, introduces bounded Windows cache-workspace deletion retries and canonical-path test helpers, then adds Settings > Storage/cache housekeeping with DOM and browser coverage.

The main feature commit is #505: cache usage by category, selective clearing, thumbnail limits/age cleanup, health testing, free-space checks, thumbnail copy/restart, separate large-temp staging, portable mode, diagnostics and the tdrive cache CLI. #507 fixes an initial health-probe panic caused by slicing an undersized repeated string to 1 MiB. The initial age cleaner did not distinguish a long-running active scratch file from an old orphan; later live-temp tracking is the next audit item. The original CLI clear path guarded thumbnail deletion but not temporary/update deletion with the process lock, and the initial GUI update clear lacked the later updater-state guard.

For #512, the owner reported Tests/frontend build, Generated bindings, Static/vulnerability analysis, Race detector, Browser frontend contracts, Wails Linux, Wails Windows and Android passing. macOS, iOS and WebKit were still queued for a hosted macOS runner. This is 8/8 jobs that ran, not full all-platform CI. The three CI-marker commits #499/#501/#503 had no source patch and their historical workflow results were not independently retrievable.

The source PR remains open and unmerged. The source repository remains read-only in this audit.

The next unreviewed commit is **#513**, SHA 819f7364c588ec517f3dcbb474275dbd44f7e3b5 (note browser-journey coverage for the Storage panel). #514 is ac4dd3b39e453e1fdb0f333925c2b933943f4caa (live scratch tracking). There are **10 commits remaining** in PR #2.

## PR #2 final audit update — commits 513–522 (2026-12-21)

The commit-by-commit audit is now complete: **522 / 522 commits**. The final ten commits correct a missing test-inventory note, add process-local live scratch tracking and staging-folder age cleanup, preserve the original startup/sign-out cleanup behavior, block CLI clearing while TDrive is running, protect update payloads in Downloading/Ready/Installing phases, add the cache rigor/race suite, make portable mode verify writability and expose fallback diagnostics, update the architecture documentation and refresh Go security dependencies.

The final PR description reports run 48970070991 on the #522 head passing every listed job, including tests, generated bindings, vulnerability analysis, race detection, browser/WebKit contracts and Windows/Linux/macOS/Android/iOS builds. The owner also explicitly reported 12/12 green on #521 in a PR comment. The historical Actions run object for #522 was not independently retrievable; these pass claims are attributed to the repository's PR verification text.

Three audit findings remain worth addressing despite the green CI: (1) the age-based cleaner appears able to recurse into a foreign directory whose name matches a TDrive temp prefix and remove old descendants; #496 only covers preservation in the separate startup/sign-out cleanup route; (2) the live-record 4096-entry setting is not a hard cap when all existing paths are still present; and (3) #517's process-lock and updater-state guard branches lack dedicated behavioral tests in the inspected cache-specific test files. The final cache-rigor file contains 14 top-level Test functions, while the PR body says 16 tests.

The previous checkpoint named the live-temp commit as #513. Compare order shows that #513 is actually 819f7364 (the test-inventory documentation note); live-temp tracking is #514 (ac4dd3b3). The checkpoint is corrected in the tracker.

**PR #2's commit audit is complete.** The source PR remains open and unmerged; no source-repository changes were made by this documentation audit.







## PR #3 audit update — commits 1–80 (2026-12-21)

The detailed audit now covers **80 of 423 commits**. U1 has gained per-item cancellation/event attribution, active-run fencing, cache free-space headroom, transfer draining during logout/shutdown, expanded IPv4/IPv6 SSRF policy, Windows filename hardening and an 8 KiB URL/aggregate-text input bound. U2 now has accurate cumulative/two-stage progress, partial-failure expectations, visible handling for the ten-waiting-batch limit and a backend-owned 8 GiB cumulative acquisition budget. Commits #77–#79 synchronize generated Wails bindings and Vitest mocks for the new batch-token API.

The latest CI evidence is incomplete. CI #307 had one incorrect partial-failure assertion (2,452 passing tests, one failing assertion); #308/#309 were blocked at generated-binding freshness and frontend mock coverage after the budget API expansion. Those checks do not establish a failure of the quota implementation, but neither do they validate it. The generated binding and mock corrections are committed after #309 with no subsequent green run recorded by #80. Darwin, iOS and WebKit also remained queued in the #308/#309 snapshots. The next CI checkpoint must exercise the 8 GiB Go budget tests, URL queue overflow and progress tests, generated bindings and all affected mock factories.

**Last audited commit:** #80, `57edbd7aaf362acb6f96d49e8bc9e4434f8d5255`. **Next:** #81, `04d61526eb9fe4d58f6bc53a8cbda383c28819d3`. **343 commits remain.** The source PR remains open and unmerged; source TDrive was not modified.


## PR #3 audit update — commits 1–88 (2026-12-21)

The audit covers **88 of 423 commits**. Recent changes introduce opaque physical staging names with separately preserved Telegram display names (#82), browser drag/paste classification and URL-list routing (#85–#86), and a bounded streaming importer for image/video data URIs (#87–#88). The earlier proposal deviation around remote names becoming physical staging filenames is now addressed.

U3 is only partially implemented. HTTP(S) URI lists, Firefox URL drags, HTML image/video sources and inline image/video data URIs route through the existing queue. The classifier recognizes `DataTransfer.files`, but no handler in this range uploads those browser File bytes. `blob:` object URLs remain unsupported. Linux GTK3 can consume HTTPS URI-list before WebKit receives it, and macOS/Windows behavior still needs actual application testing.

CI #310 on #82 failed Linux/Windows/Android compilation because the new named-upload validator omitted `fmt`; #83 adds the import but has no later green CI result by #88. #85–#88 also have no successful exact-head CI evidence in this range. The next run must validate the named upload path, Go data URI decoder, browser handlers, generated bindings and the U2 aggregate budget/queue/progress tests.

**Last audited:** #88 `9343d04104f3c77fd7f95b19cf7b51abf24882be`. **Next:** #89 `a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5`. **335 commits remain.**


## PR #3 audit update — commits 1–96 (2026-12-21)

The detailed audit now covers **96 of 423 commits**. Recent U3 commits add backend-owned private browser File staging and a real frontend byte path: browser Files are read and transferred in ordered 128 KiB chunks, staged under opaque generated filenames, then sent through the existing named uploader. Data URIs use the same bounded staging path (32 MiB decoded cap). The shared 20-item/8 GiB batch controls, 2 GB per-file cap, 1 GiB cache reserve, queue, progress and cancellation machinery are reused. The native file-drop path is preferred when a matching Wails event arrives within the implemented coordinate/time window.

The #92 implementation was not immediately green: #93 found missing generated exports/mocks, malformed-base64 error classification and a broken no-DOM HTML fallback. #94 repairs the exports/mocks and error classification and adds a bounded fallback; #95 corrects its regex escaping. CI #96 records that the run created for #95 had all 11 jobs queued, not passed. The earlier #311 run was for #87 and reported adjacent test/import failures. Thus browser File byte intake exists in source, but the latest code repairs still need completed validation. Real browser/WebView delivery on Windows, macOS and Linux remains separate from unit tests; Linux GTK3 URI-list interception is an outstanding platform concern.

**Last audited:** #96, `3dad38775954dbf803af32c86c1331c0a314b0fc`. **Next:** #97, `dc87ea8d0ffc4baab66f1e9d146177e16aa31e21`. **327 commits remain.** Current PR #3 is open, unmerged, mergeable and not draft. A current-head check query on 2026-12-21 returned no check runs; the PR description claims a later all-green run, but that claim remains distinct from independently observed check data.


## PR #3 audit completion — all 423 commits (2026-12-21)

The commit-by-commit documentation is complete for **423/423 source commits**, from `44b53d768ec4e6c1ce578dc2e2bf544b8534410e` through final head `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a`. The ledger has headings 1–423 with no gaps/duplicates and 423 distinct source SHAs. See [PR-03 commit ledger](PR-03/commits/COMMITS.md).

PR #3 is still **open, unmerged and not draft**. The observed metadata reports 423 commits, 133 changed files, +24,924/−93, and mergeable/clean. The current-head check query returned `no_checks` (0 check runs). The PR body mentions an older full-green run on an earlier head; that is not evidence for the final commit. Audit completion is not approval or merge readiness.

Important review findings retained in the ledger:
- Scope expanded materially beyond the initial direct-file F1 proposal: X/YouTube resolvers, yt-dlp/aria2c/FFmpeg, resumable downloads, Internet Archive, cloud shares, Telegram source-copy, CLI, prefetch, playlists and extra review controls.
- The source `.review/` control directory was deleted before these feature additions were complete, removing the branch-local directive and CI handover record.
- Remaining technical concerns include helper-tool rate shares not forming a strict aggregate bandwidth cap; preflight free-space checks not reserving combined bytes for concurrent prefetch; CLI JSON output serializing raw signed URLs despite terminal redaction; in-memory retry and simplified restart-pending state; and native browser/WebView behavior requiring real-platform verification.
- No merge, approval, close or ready action was performed.

**Completed audit counts (refreshed 2026-12-24):** PR #1 35/35; #2 522/522; #3 423/423; #4 1,090/1,090 compare SHAs (1,089 numbered + supplemental source-position #698); #5 423/423; #6 7/7; #7 953/953; #8 956/956; PRs #9–#18 each have complete incremental documentation and 1:1 cumulative compare-SHA coverage; #19 3/3. These are documentation inventory counts, not statements of CI success or merge readiness.

## PR #4 audit update — commits 701–720 (2026-12-21)

The detailed PR #4 ledger now covers **720 of 1,079 commits**. This batch completes the row-drag marker test/handover group (#701–#710) and documents cache/write-path coverage through W-19 (#711–#720): video-range/archive assertion corrections, photo-backup staging, daemon cache-preference loading, both restart transitions, missing-volume fail-closed handling, read-only custom-cache behavior and an injected ENOSPC encrypted-upload failure. #718 is the only production-code change in #711–#720; the surrounding additions are tests, fixture corrections, review notes and specification/agent-log updates.

The exact parent graph was retained, including #717 as a parallel U3 reviewer-note commit descending from #709 rather than the W-13–W-19 cache chain. Historical CI reports for runs 48362189885, 48364679105 and 48366084536 remain attributed source-log snapshots; no terminal exact-head green result for #720 was independently verified. No local Go or frontend tests were run during this documentation pass.

**Last documented:** #898, `ff5c0f9661d9f630706da97009007fa49eb0f524`. **Next:** #899, `4d58656496fac000e28a4310253ba89978a87bd6`. **181 commits remain.** Source TDrive remains read-only.

## PR #4 audit update — commits 721–898 (2026-12-21)

The detailed PR #4 ledger now covers **898 of 1,079 commits**. These records span multiple parallel parent branches and include Windows/cache-path identity fixes and fail-closed volume handling; U3 drag/drop and selective-review hardening; URL preflight and cancellable review sessions; X/YouTube platform resolution with policy-controlled helper tools and resumable acquisition; Internet Archive item/folder/collection import; the optional Save To picker with recents, cross-drive switching, retries and duplicate checks; playlist discovery, download-ahead, shared rate limiting and response-digest checks; and the Storage settings/CLI system with cache usage, cleanup, separate staging, portable mode and diagnostics.

The parent graph was preserved across playlist, cache-storage, platform-import and Archive branches. The source `.review/` handover directory was deleted by #841/#842 while feature work continued; that housekeeping does not constitute review sign-off or proof that all requirements passed. CI notes remain attributed source snapshots unless terminally verified. No local Go, frontend, race, build or Wails-generation tests were run during this documentation pass.


## PR #5 audit completion — 423/423 commits (2026-12-21)

PR #5 is a scratch timing-baseline branch, not a distinct URL-import implementation. A direct compare with PR #3 confirms 422 shared commits through merge base `7c34ae191c3bcf945a80a91be1033a966411efe6`; PR #5 replaces PR #3's final dependency-update commit with its own #423 timing probe. The unique commit instruments one biometric-enrollment Playwright test with elapsed-time markers and an unconditional final throw, so a completed traversal deliberately fails. No workflow run/status was observed for the probe SHA, and no timing measurements were present in the commit. PR #5 is closed, unmerged, draft and explicitly marked DO NOT MERGE. Its inherited 422 detailed records are retained from the completed PR-03 ledger, while the PR-specific #423 record and deep analysis are documented in [PR-05](PR-05/).

PR #4's 1,079-commit compare inventory is now fully reconciled: all source SHAs are present in its ledger (1,078 numbered records plus one supplemental, unnumbered entry at source compare position #698). The legacy numbering is preserved for downstream cross-references.