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
| #2 | [PR-02/](PR-02/) | 522 | 364 | In progress — commits 001–364 documented |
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

The detailed commit audit now covers **364 of 522 commits**. #359 closes the external Telegram image-viewer gap with a bounded preview fallback for oversized or over-budget originals, preserved source metadata, a visible preview indicator and coverage across all 24 desktop locales. #361 adds compressed-input, pixel-dimension and ProcessBudget checks to the native Windows seek-preview overlay.

#363 introduces a 63-row requirements matrix: 26 rows were initially tested, while 37 remained untested, partial, missing or contradictory. It adds dedicated spec-verification and adversarial bug-hunt workstreams, with data-loss and recovery defects first. The four priority findings are active-cache overlap/data loss, offline-volume cleanup record loss, gofmt violations in five Go files, and waiting memory reservations failing when the limit is lowered.

#364 implements parent/child active-cache overlap checks in both cache selection and startup cleanup, with regression tests intended to protect active markers and staged mount-write data. However, it omits the strings import needed by strings.EqualFold. The subsequent reviewer record reports run 48273784230 failed compilation, so neither new D-R4-1 test ran on that head; the next code commit adds the missing import. Treat CL-10 as provisional until the corrected head passes CI.

The run results for #359 and #361 are attributed to source agent logs because the Actions endpoints did not expose the runs in this audit. No local Go/Node tests or gofmt were run. The source requires Go 1.26.11; the available toolchain is 1.23.2. Phase R and the new V/X verification work remain incomplete, with D-R4-2, D-R4-3 and D-R4-4 still open.

The next unreviewed commit is **#365**, SHA `896b8d727c21f8bd4bf6a7e5940b9b2cacd4c066`. There are **158 commits remaining** in PR #2. The source PR remains open, not draft and not merged. Source TDrive remains read-only.
