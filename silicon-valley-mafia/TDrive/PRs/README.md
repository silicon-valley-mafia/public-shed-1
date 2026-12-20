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
| #2 | [PR-02/](PR-02/) | 522 | 432 | In progress — commits 001–432 documented |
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

The detailed commit audit now covers **432 of 522 commits**. The audit has advanced through D-R4-3/D-R4-4 and the first Phase W write-path scenarios. W-B2 now has multiple-archive lifetime, raw-fallback and cancellation cleanup tests; its exact #414 run is reported core-green apart from an external Linux AppImage package-mirror 404. W-B3 moves mountdav resume scratch beneath the selected cache and pins chunk operations with os.Root; its first Windows run exposed a POSIX-mode test assumption, fixed in #420 and later reported passing on a subsequent head. W-B4 documents source-local encrypted multipart staging and fallback when the source directory disappears.

The W-harness now covers W-01 through W-07: plaintext single/multipart upload, encrypted ciphertext placement, Low-memory no-spill, encrypted cancellation, Telegram failure cleanup and destination-local plain download cancellation. The #431 W-07 test run failed to compile because the new test wrapper lacked an io import; #432 fixes that import, but no post-fix CI run is recorded. W-07 still lacks encrypted and folder-download variants. W-B2 extraction still uses path-based writes after a one-time workspace identity check, and RemoveCacheDirIfSame does not propagate the caller's expected child identity into its final removal check; both remain adversarial verification gaps.

CI outcomes are attributed to source agent-log records because direct historical GitHub Actions job retrieval was unavailable. No local Go tests, gofmt or frontend tests were run; the source requires Go 1.26.11 while the available toolchain is 1.23.2. The W-harness's file-only snapshots and 5 ms sampling do not prove absence of every very short-lived or directory-only write. Phase W and Phase Z remain incomplete.

The next unreviewed commit is **#433**, SHA a3ab948984604029d7272099e1eee0953b3c65a4 (W-08 image-preview/video-range measurement). There are **90 commits remaining** in PR #2.

The source PR remains open, not draft and not merged. Source TDrive remains read-only.
