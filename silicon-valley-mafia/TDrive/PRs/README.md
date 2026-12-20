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
| #2 | [PR-02/](PR-02/) | 522 | 316 | In progress — commits 001–316 documented |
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

The detailed commit audit now covers **316 of 522 commits**. Phase A's custom-cache and mount-write history remains the primary PR purpose. Phase B's R2 work has expanded to process-wide admission, aggregate media range caching, direct/external image and thumbnail decode, bounded fMP4, upload snapshots, Telegram download buffers, native/portable thumbnails and preview working sets. Commits 309–316 remove the unused photo-snapshot wrapper, record the R1 CI closeout and owner scope question, fix pre-admission media range buffers and cache-reader lease lifetime, correct simultaneous fMP4 source/output accounting, strengthen the range cancellation regression test, and pin mount staging to the selected cache volume. Run 48134016311 is recorded in the source reviewer log as passing every executed job on #314, including Go/frontend tests, race, static analysis, bindings, Browser, WebKit, iOS, Android, Linux and Windows; macOS Darwin/ARM64 was cancelled for runner availability and Windows Store sideload skipped. Direct retrieval of that workflow run returned 404 in this audit, so this remains source-recorded CI evidence. #316 is marked [skip ci]; its new path-replacement and symlink tests are not run, and no CI result on #316 is established. The RAM-budget HOLD remains in force pending an owner keep-or-split decision. The implementation is still not a process RSS hard cap: native/WebView/codec allocations remain outside the reservation manager, thumbnail source/destination surfaces can overlap, returned preview payload lifetime extends beyond its reservation, and OpenExternal shared-cache wiring still needs verification. The #313 cache read-lease and fMP4 combined-working-set gaps identified earlier are addressed at the inspected call sites. The next unreviewed commit is #317, SHA eeb4f5a20083a260d58dfc63eefd715f7600ca86. Phase C and commits 317–522 remain to be audited. The source PR remains open and unmerged.
