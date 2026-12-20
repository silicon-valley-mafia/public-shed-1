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
| #2 | [PR-02/](PR-02/) | 522 | 324 | In progress — commits 001–324 documented |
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

The detailed commit audit now covers **324 of 522 commits**. Commits 317–319 finish F4 pinned-staging identity, Unicode/concurrency and Drain-before-Close tests. #320 records the owner's decision that the RAM-budget work stays in PR #2 and lifts the previous hold. #321 adds exclusions for cache locations inside the default cache tree or a known active mount, including Linux GVFS path discovery. #322 reserves gotd multipart upload working buffers before starting uploads. #323 records the first real macOS failure of the 50 MP JPEG preview test; #324 changes ImageIO JPEG/HEIC/HEIF accounting to a sampled-output working-set estimate and adds unit/Apple metadata tests. Run 48142270317 on #319 records Go/race, static, bindings, Browser, Android, Linux and Windows jobs successful; reviewer rerun reports iOS success, Wails darwin/arm64 failure on TestOpenImageSamples50MegapixelJPEG, WebKit cancelled and Windows Store sideload skipped. Direct Actions retrieval returned 404, so these results are source-artifact evidence. #324 intentionally triggers CI, but no workflow/check/status is visible on that commit yet; the fix remains unvalidated. The audit also flags two T3 risks: ambiguous/symlinked GVFS entries fall back to a non-path label that validation skips, and cache selection does not hold the mount lifecycle gate across its status snapshot and save. The #324 encoder's 8 MiB result check occurs after CFData encoding, so the 16 MiB allowance is not a strict allocation cap. Remaining R2 boundaries include external OpenExternal shared RangeCache wiring, native/WebView/codec memory and preview payload lifetime beyond reservation. The next unreviewed commit is #325, SHA 0a9574837946841f8b8dd71fc92855b70558aef4. Phase C and commits 325–522 remain to be audited. The source PR remains open and unmerged.
