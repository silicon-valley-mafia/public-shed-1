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
| #2 | [PR-02/](PR-02/) | 522 | 440 | In progress — commits 001–440 documented |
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

The detailed commit audit now covers **440 of 522 commits**. The audit has advanced through W-12 in the Phase W write-path measurement matrix. W-08 tests image previews and in-memory video range-cache reads without disk writes; #440 fixes the reader's expected startup-prefix plus aligned-block fetch accounting. W-09 tests selected-cache image/video thumbnail persistence and cache hits, and #435 adds explicit video-workspace creation telemetry. W-10 measures rendition source staging, thumbnail/preview publication and idempotent retry for plaintext/encrypted files across default/custom cache roots; #436 repairs a test-only vet-format mismatch. W-11 drives a 64 MiB WebDAV PUT through the local mount-write stack and samples the overlapping PUT buffer and mount staging file; #438 makes this peak sample deterministic. W-12 measures ZIP extraction workspace/file writes and cleanup.

Run 394 on #435 exposed a test-format error on Linux/Windows. Run 397 on #439 exposed incorrect W-08 range-byte and W-12 upload-order expectations; #440 repairs those assertions. A post-fix green run was not retrievable, so W-08–W-12 remain unverified at exact head. W-09's video generator is a test fake, W-11 uses a fake remote, and W-12 uses a small benign ZIP. The write-path harness still omits directory-only changes, can miss sub-5 ms writes without deterministic sampling, and depends on explicit telemetry for classification. W-01–W-24 and Phase Z remain incomplete.

CI outcomes are attributed to source agent-log records because direct historical Actions/check-run retrieval was unavailable for the final fix. No local Go tests, gofmt or frontend tests were run; the source requires Go 1.26.11 while the available toolchain is 1.23.2. The previously recorded W-B2 extraction path-swap and RemoveCacheDirIfSame expected-identity gaps remain open.

The next unreviewed commit is **#441**, SHA bcd652ce25b402873b881e1308a9b4c2dd07e6a7 (W-13 desktop photo-backup staging measurement). There are **82 commits remaining** in PR #2.

The source PR remains open, not draft and not merged. Source TDrive remains read-only.
