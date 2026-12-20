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
| #2 | [PR-02/](PR-02/) | 522 | 300 | In progress — commits 001–300 documented |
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

The detailed commit audit now covers **300 of 522 commits**. Phase A was reviewer-VERIFIED at the historical head recorded in PR-02/commits/COMMITS.md, with nine successful job groups; iOS and WebKit were still queued and Windows Store sideload was skipped. Phase B memory-setting translations are present in all 24 desktop locale catalogs; commit 277 fixed the last German and Dutch Maximum fallbacks. Commit 264 introduced U+FFFD into six unrelated existing translations: fa.json (Persian Telegram folder-search copy), he.json (Hebrew “Enter fullscreen”), ja.json (Japanese playlist label), ko.json (Korean “Retry started”), pl.json (Polish empty-file warning), and uk.json (Ukrainian “Opening image…”). Parent #263 contains no U+FFFD in any of these six files, confirming that all six regressions were introduced by #264. Commit 265 removed 158 lines from the source agent log despite its append-only rule; the literal truncation marker remains. Run 48102388719 was RED, with frontend Vitest, static analysis and Windows Wails failures; fixes landed in commits 276–279. Run 48104272784's interim results report frontend/Go tests, the targeted app race, Windows Wails, Android, Browser, static analysis and generated bindings passing. Linux Wails was still in progress and macOS Wails/iOS/WebKit queued, so a full green matrix is not established. Commit 283 improves runtime-limit test baseline restoration; commit 284 adds a verbose app race diagnostic workflow step that still needs CI validation. R1 has passed the principal checks in the interim run but remains awaiting a complete platform result. R2 now has an initial implementation across commits 285–300: a 70%-of-effective process admission budget, a 64 MiB service-owned range-cache LRU, direct/external image and thumbnail pixel reservations, bounded fMP4 segments and source-range validation, immutable photo-upload snapshots admitted before copying, and per-worker/sequential Telegram download-buffer reservations. The implementation remains partial: OpenExternal still omits the shared RangeCache option; cache reads do not pin reservations across active consumers; thumbnail source/destination surfaces can coexist under one reservation; fMP4 accounts for max(source range, estimated output), not their combined footprint; and compatibility byte-slice wrappers release reservations before returning bytes. Photo snapshot admission is optional and skips copies that cannot fit. The non-[skip ci] download commit's workflow/status lookups returned no records, and no CI-green conclusion is established for commits 285–300. The next unreviewed commit is #301, SHA 0d0b824c9f0fedbe3338f692518670d465c660e8. Phase C and commits 301–522 remain to be audited. The source PR remains open and unmerged.
