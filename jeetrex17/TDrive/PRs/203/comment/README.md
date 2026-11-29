# PR #203 review study: "Localize the TDrive desktop app"

- PR: https://github.com/jeetrex17/TDrive/pull/203 (related #169)
- Head `28b62306581309dcc616304cd00955ae6c021e44`, base `eae184b5ad47a2238cfbd8043673d0a4df0a4c66`
- 154 files, +24,776 / -1,143, 40 commits. Opened by NithishKumar2772 (fork `master`), but commits from `beb2207f` onward are by Jeet.
- CI: 12/12 checks green on head (2026-11-28 18:10Z).

This folder holds working notes. Each file is one chunk of findings, appended as the study proceeds.
Nothing here has been posted to the PR.

## Ledger
| # | file | what | status |
|---|---|---|---|
| 00 | README.md | index | live |
| 01 | 01-pass0-catalog-scan.md | first scripted scan of the 24 JSON catalogs | done |

## Method rules
- Every finding quotes the exact catalog string or code line at head `28b62306`.
- "VERIFIED" = re-checked against the blob at that SHA. "CLAIM" = reported by an agent, not yet re-checked.
- Native-speaker judgement on wording is marked as such; scripted findings carry counts.
