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
| #2 | [PR-02/](PR-02/) | 522 | 276 | In progress — commits 001–276 documented |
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


## PR #2 audit update — 2026-12-20

The detailed commit audit now covers **276 of 522 commits**. Phase A was reviewer-VERIFIED at the historical head recorded in PR-02/commits/COMMITS.md, with nine successful job groups; iOS and WebKit were still queued and Windows Store sideload was skipped. Phase B memory-setting translations are present in all 24 desktop locale catalogs; commit 277 corrected the remaining German and Dutch Maximum labels. The Ukrainian catalog still has an unrelated U+FFFD replacement character. Commit 265 removed 158 lines from the source agent log despite its append-only rule; the literal truncation marker remains in that log. Phase R's RAM calculator, persistence, Settings, bindings and startup application are in place. Commits 269–276 include writer-hardening churn, a transient malformed Go source commit, and an R1 startup-order correction. Run 48102388719 is reported partially successful (frontend typecheck/lint) while the main test/build matrix was still pending; Actions retrieval was unavailable, so a full green CI result is not verified. R1 remains awaiting clean CI confirmation, and R2 consumer reservations remain outstanding. Phase C and the remaining history remain to be audited. The source PR remains open and unmerged.
