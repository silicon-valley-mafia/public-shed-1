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
| #2 | [PR-02/](PR-02/) | 522 | 448 | In progress — commits 001–448 documented |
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

The detailed commit audit now covers **448 of 522 commits**. Phase W has advanced through W-19. W-13 tests desktop photo-backup staging under default/custom roots, including the private resource directory, exact bytes, telemetry and cleanup; #444 corrects the fixture so its source is outside TMPDIR. W-14 tests daemon loading of the shared marker-backed cache preference. W-15/W-16 exercise default-to-custom and custom-to-default transitions, preserving pre-existing cache files. W-17 verifies the daemon warns on a missing selected volume while later cache access fails closed. W-18 tests read-only custom roots (non-Windows), and W-19 injects ENOSPC at encrypted-ciphertext temp creation to verify upload aborts before Telegram send.

Run 398 on #443 failed because the new W-15 test omitted a bytes import; #444 fixes it. Run 399 on #447 reports Windows failures in W-14/W-15/W-16 because string comparisons treated a Windows 8.3 short path and the canonical long path as different directories; major Tests/frontend, Static, race, Linux, Browser, bindings and Android gates were reported passing at the review snapshot. Later reviewer analysis after #448 found that the same path-spelling mismatch also exposed a product inconsistency in CacheDir across selection and persisted reload; the subsequent W-18 follow-up commits address canonicalization and identity-aware equality. That fix is not in the 441–448 range. W-19 uses an injected ENOSPC hook, not a physically full filesystem.

The daemon restart checks reset and reload package state within one test process, rather than launching a new daemon. The missing-volume test deletes the selected base, and does not cover every unmount topology where the mount-point directory remains. The write-path harness's previously documented snapshot/telemetry limits remain. W-20–W-24 and Phase Z are still pending. No local Go tests, gofmt or frontend tests were run; the source requires Go 1.26.11 while the available toolchain is 1.23.2.

CI details are attributed to source agent-log/reviewer notes because direct workflow job retrieval returned 404. The exact #448 head has no verified CI run. The source PR remains open/not draft/not merged; TDrive source was not modified by this audit.

The next unreviewed commit is **#449**, SHA ec80d96e84110bf119fee1be52de7d99939ac497 (W-20 restart cleanup removes only owned cache temps). There are **74 commits remaining** in PR #2.

The source PR remains open, not draft and not merged. Source TDrive remains read-only.
