# Pull request documentation — silicon-valley-mafia/TDrive

This directory contains an evidence-based history of fork PRs #1–#18 in [silicon-valley-mafia/TDrive](https://github.com/silicon-valley-mafia/TDrive).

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
| #2 | [PR-02/](PR-02/) | 522 | 472 | In progress — commits 001–472 documented |
| #3 | [PR-03/](PR-03/) | Pending | Pending | Pending |
| #4 | [PR-04/](PR-04/) | Pending | Pending | Pending |
| #5 | [PR-05/](PR-05/) | Pending | Pending | Pending |
| #6 | [PR-06/](PR-06/) | 7 | 7 | Complete |
| #7 | [PR-07/](PR-07/) | Pending | Pending | Pending |
| #8 | [PR-08/](PR-08/) | Pending | Pending | Pending |
| #9 | [PR-09/](PR-09/) | Pending | Pending | Pending |
| #10 | [PR-10/](PR-10/) | Pending | Pending | Pending |
| #11 | [PR-11/](PR-11/) | Pending | Pending | Pending |
| #12 | [PR-12/](PR-12/) | Pending | Pending | Pending |
| #13 | [PR-13/](PR-13/) | Pending | Pending | Pending |
| #14 | [PR-14/](PR-14/) | Pending | Pending | Pending |
| #15 | [PR-15/](PR-15/) | Pending | Pending | Pending |
| #16 | [PR-16/](PR-16/) | Pending | Pending | Pending |
| #17 | [PR-17/](PR-17/) | Pending | Pending | Pending |
| #18 | [PR-18/](PR-18/) | Pending | Pending | Pending |

See [PROJECT-TRACKER.md](PROJECT-TRACKER.md) for the cross-session checkpoint and [METHODOLOGY.md](METHODOLOGY.md) for the required commit template.


## PR #2 audit update — 2026-12-21

The detailed commit audit now covers **456 of 522 commits**. Phase W has advanced through W-20. #449 adds a crash/restart cache-temp cleanup scenario covering five TDrive-owned scratch prefixes and verifies that startup cleanup removes those artifacts while preserving unrelated cache data, the volume marker and the persisted preference. The restart is simulated by resetting package state and reloading configuration in-process, not by launching a new daemon.

W-18 was initially treated as a Windows 8.3 path-comparison test issue after run 399. #451/#452 replace string assertions with directory identity checks, and #453 makes the W-20 assertion use os.SameFile. The reviewer then identified a product-level defect: CacheDir() itself returns the caller's short path before restart and a canonical long path after persisted reload. #455 records that issue; #456 adds a test-first regression for stable CacheDir() spelling and safe handling of a pending cleanup target that aliases the active cache. The product fix is not in this batch; it begins at #457.

Run 401 on #452 reports Tests/frontend, Static, Generated bindings and Android passing, while Windows failed the W-20 spelling assertion; Linux, Race and Browser were still running at the last agent-log snapshot. #453 adjusts the test, but #456's stronger regression is marked [skip ci] and has no exact-head validation yet. W-18 must therefore remain open at this checkpoint. Direct Actions job retrieval returned 404; statuses are attributed to source reviewer/agent-log entries. No local Go tests, compile, gofmt or frontend tests were run; the source requires Go 1.26.11 while the available toolchain is 1.23.2. The write-path snapshot/telemetry boundaries already documented remain relevant. W-21–W-24 and Phase Z are still to be audited.

The source PR remains open/not draft/not merged. Source TDrive was not modified by this documentation audit.

The next unreviewed commit is **#457**, SHA 554993ea67c1ea2b839b40a366dd2fddc40ca7e6 (W-18 canonicalize selected cache base paths). There are **66 commits remaining** in PR #2.

The source PR remains open, not draft and not merged. Source TDrive remains read-only.


## PR #2 audit update — commits 457–472 (2026-12-21)

The detailed audit now covers **472 of 522 commits**. Commits #457–467 complete the main W-18 path canonicalization/test follow-through: selected bases are canonicalized without creating missing leaves, setter symlink spellings remain fail-closed, and Windows expected paths are adjusted to distinguish existing regular preference files from missing paths. The two incorrect expected-path adjustments for existing preference files were corrected in #467.

The next test additions cover W-21 full logout preservation boundaries (#468), W-22 three concurrent encrypted uploads plus image preview (#469), and W-23 a Windows-only Unicode cache base exceeding 260 characters (#470). Run 48386144220 on #470, as recorded by reviewer #471, found two remaining Windows 8.3-vs-canonical-path expectation failures in updater and services/file tests. #472 fixes both by using datadir.CacheBase() to build expected paths. The reviewer also requested a wider sweep of other exact-path assertions; that sweep is not established by #472's two-file diff and remains open.

No post-#472 CI run is recorded. Run 48386144220's other platform outcomes are not established by the reviewer note. No local Go tests, builds, gofmt or frontend tests were run. W-21/W-22/W-23 are implemented as tests but remain pending exact-head CI evidence.

The next unreviewed commit is **#473**, SHA 1a8cdff9a5656da5f74e16a5affb9587f782e0e8 (review: record remaining Windows path expectation fix). There are **50 commits remaining** in PR #2.


