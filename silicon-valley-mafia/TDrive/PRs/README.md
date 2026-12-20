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
| #2 | [PR-02/](PR-02/) | 522 | 348 | In progress — commits 001–348 documented |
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

The detailed commit audit now covers **348 of 522 commits**. #341 exposes the Settings **Use default** action for runtime cache-volume errors, even when the startup issue is empty; 11 malformed locale strings are replaced with English fallbacks. #342, #344 and #347 record owner workflow rules for commit cadence, CI batching and continuing independent work while CI runs.

#343 identifies the root cause of the #339 test-suite loss: the committed file contained a literal tool-output truncation marker and ended mid-Go statement. #345 restores the complete 90,015-byte, 82-test file, moves the new pending-mount-staging regression into its own `cache_cleanup_recovery_test.go`, and restores the complete agent log with later records in a companion file. #346 records reviewer-reported success for all 11 CI jobs on #345, including iOS, macOS and WebKit.

#348 extends process-budget reservations to random-access TDE1 reads, mount-write staging/hash buffers, resumable-download workers and desktop poster/local-image decode paths. New tests cover refusal-before-read, cancellation and release. A remaining API limitation is that staged-file hash verification waits on the budget with `context.Background()` because `Open` accepts no context.

The #345 all-green result is supported by the source reviewer log; the Actions API query in this audit returned no run/check data for that SHA. #348 has zero check-runs and pending combined status. No local Go tests ran because the source requires Go 1.26.11 and the available toolchain is 1.23.2.

The next unreviewed commit is **#349**, SHA `06c2f347001179a9a61b2d4012f6a86db456cb90`. There are **174 commits remaining** in PR #2. The source PR remains open, not draft and not merged. Source TDrive remains read-only.
