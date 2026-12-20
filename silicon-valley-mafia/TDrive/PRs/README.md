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
| #2 | [PR-02/](PR-02/) | 522 | 340 | In progress — commits 001–340 documented |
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

The detailed commit audit now covers **340 of 522 commits**. #333 records that run 48161838268 ended cancelled, with only generated bindings successful. #334–337 close the custom Linux GVFS display-path gap by honouring `XDG_RUNTIME_DIR`, preserving legacy and canonical roots, and adding MountView boundary tests. #338 restores the Settings **Use default** action when a selected cache volume is unavailable.

#339 adds a test for preserving old mount-staging cleanup records until recovery, and #340 implements the corresponding no-retry-increment retention rule. However, #339 also removes 982 lines from `backend/datadir/datadir_test.go`: 35 existing tests disappear and one new test is added, reducing the test inventory from 82 to 48. The deleted coverage includes cache temp safety, marker validation, symlink/replacement defenses, unavailable-cache behavior and cleanup resilience. This unexplained test-suite truncation is a high-priority finding and is documented in the commit ledger.

No clean CI verification is available: #337 has zero check runs/statuses and pending status; #338–340 are skipped. No local Go tests ran because the source requires Go 1.26.11 and the available toolchain is 1.23.2.

The next unreviewed commit is **#341**, SHA `f845e81bc37a04dbeddae46918d1f77336a6871d`. There are **182 commits remaining** in PR #2. The source PR was checked on 2026-12-21 and remains open, not draft and not merged. Source TDrive remains read-only.
