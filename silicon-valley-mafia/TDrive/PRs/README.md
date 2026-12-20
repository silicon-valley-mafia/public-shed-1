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
| #2 | [PR-02/](PR-02/) | 522 | 412 | In progress — commits 001–412 documented |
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

The detailed commit audit now covers **412 of 522 commits**. #367 fixes the missing `strings` import in the active-cache overlap check; reviewer run 48275836171 reports the required compile/static and test gates passing, including both D-R4-1 regression tests. #371 then fixes a Windows short-name/long-name identity edge using `os.SameFile`, and raises the macOS external-image preview test's budget to accommodate ImageIO's 16 MiB buffer.

The #371 head's run 48280084965 is recorded as passing Tests/frontend, static analysis, race, bindings, Browser, Android, Linux, Windows and macOS. WebKit and iOS were still queued; Windows Store sideload was skipped. These outcomes are attributed to the source agent log because direct workflow-run retrieval was unavailable in this audit.

D-R4-1 remains closed for the tested cache overlap and same-root cases. D-R4-2 is closed in the source matrix after #376's missing-base fix and run 48284494808, with the caveat that an actual unmounted volume with a persistent mount-point directory is not tested. D-R4-3's five-file formatter guard is reported passing on run 48301164070, and its Windows test timeout adjustment passes the daemon/mount step. D-R4-4 moves the impossible-request check to admission time, preserving already-admitted waiters through later limit decreases; the cancelled test-first runs mean no pre-fix red was captured, but the post-fix tests are reported passing on run 48308381057.

Owner-directed Phase W (cache write-path identification) and Phase Z (rigorous final testing) were added. The initial write-path harness has only a narrow default/custom cache-temp smoke test. W-B1 moves video-thumbnail and Unix mpv workspaces into the selected cache and remains partial pending the broader W-09 inventory. W-B2 moves archive extraction into per-archive selected-cache workspaces, but #412 is not yet CI-verified; cancellation, workspace-replacement and path-swap tests remain outstanding. The write-path matrix, cache-writes architecture inventory, Phase Z, and broader V/X/Phase A/C work remain incomplete.

No local Go/Node tests or gofmt were run. The source requires Go 1.26.11; the available toolchain is 1.23.2. Phase R remains incomplete.

The next unreviewed commit is **#413**, SHA `516d514fb616d0e4985179a6b123090a6abdc9a7`. There are **110 commits remaining** in PR #2. The source PR remains open, not draft and not merged. Source TDrive remains read-only.
