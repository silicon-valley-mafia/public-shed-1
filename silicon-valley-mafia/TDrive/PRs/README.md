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
| #2 | [PR-02/](PR-02/) | 522 | 356 | In progress — commits 001–356 documented |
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

The detailed commit audit now covers **356 of 522 commits**. #341 exposes Settings **Use default** for runtime cache-location errors even when the startup issue is empty; 11 malformed locale strings are replaced by English fallbacks. #343–346 document and repair the #339 test-file truncation: the complete 82-test datadir file is restored, the pending-staging regression is isolated in its own test file, and the main agent log plus recovered continuation are preserved.

#348 expands process-budget reservations to random-access TDE1 reads, mount staging/hash buffers, resumable-download workers and desktop poster/image decode paths. #349 and #353 establish session-start, rolling handover, CI cadence and mandatory AGENTS.md / CONTRIBUTING.md rereads for future coding sessions.

#351 adds a deterministic 96-worker memory-budget stress test, but its 16-slot notification channel deadlocks after the initial wave. #354 flags D-R3-1; #356 fixes the test by sizing the channel for all workers and adding a 10-second completion timeout. No production memory-budget code changes in this batch. Reviewer commit #358 reports run 48265819750 passed Tests/frontend, race and WebKit, plus Android, Windows, static analysis, bindings and Browser contracts; Linux was still running and iOS/Darwin were waiting for a Mac runner at that timestamp. The WebKit timeout in the earlier run did not repeat.

CI outcomes above are attributed to source reviewer/agent logs because the Actions/check API queries in this audit returned no run/check entries for #356. No local Go tests or gofmt were run. The repository requires Go 1.26.11; the available toolchain is 1.23.2. Phase R remains in progress: the stress-test defect is closed, but the active-limit/cancellation audit and broader bug hunt are not complete.

The next unreviewed commit is **#357**, SHA `641f426e9f0bf4ff3c87bb976d4759f03aa01810`. There are **166 commits remaining** in PR #2. The source PR remains open, not draft and not merged. Source TDrive remains read-only.
