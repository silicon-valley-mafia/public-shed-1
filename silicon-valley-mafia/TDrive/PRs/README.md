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
| #2 | [PR-02/](PR-02/) | 522 | 332 | In progress — commits 001–332 documented |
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

The detailed commit audit now covers **332 of 522 commits**. #325 removes the duplicate `err` declaration introduced by the #322 upload-reservation integration; #326 documents the parent-head compile failure, and #327 records a separate Linux test/race regression in `mountView`. #328 narrows Linux path redaction to standard runtime and legacy GVFS roots so ordinary absolute paths remain available; #329 adds the missing test import, #330 is whitespace-only cleanup, and #331 adds Unicode/path-boundary tests. #332 records the fix and validation cadence.

The Linux regression is corrected for `/run/user/<uid>/gvfs` and `$HOME/.gvfs`, but the view helper does not yet honour a custom `XDG_RUNTIME_DIR` even though the connector does. Such a path can be exposed in `MountView.Location`; cache validation continues to use raw controller status. The earlier #321 ambiguous/symlink GVFS fallback and unguarded mount-status snapshot risks also remain.

Run 48159078979 on #325 is recorded by the source reviewer: Android, Browser, Windows Wails, bindings, static analysis and Linux Wails succeeded, but Linux Tests/frontend and targeted race failed on the mount-view regression; other platform jobs were cancelled/skipped. Run 48161838268 was created by #331; at the #332 log snapshot the main jobs were in progress and Mac/iOS/WebKit jobs queued. Current check/status queries show zero checks and pending status, and direct run retrieval returns 404. No green result is claimed. No local Go tests or repository-wide gofmt ran because the source requires Go 1.26.11 and the available local toolchain is 1.23.2.

The next unreviewed commit is **#333**, SHA `91154abea0757e8a14b99b4bfdf52aea4bb05330`. There are **190 commits remaining** in PR #2. The source PR was checked on 2026-12-21 and remains open, not draft and not merged. Source TDrive remains read-only.
