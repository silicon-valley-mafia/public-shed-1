# PR #203 review study: "Localize the TDrive desktop app"

- PR: https://github.com/jeetrex17/TDrive/pull/203 (related #169)
- Head `28b62306581309dcc616304cd00955ae6c021e44`, base `eae184b5ad47a2238cfbd8043673d0a4df0a4c66`
- 154 files, +24,776 / -1,143, 40 commits. Opened by NithishKumar2772 (fork `master`), but commits from `beb2207f` onward are by Jeet.
- CI: 12/12 checks green on head (2026-11-28 18:10Z). No comments/reviews as of 2026-11-29 06:30 UTC.

Working notes, one chunk per file. Nothing here has been posted to the PR.

## Ledger
| # | file | what | status |
|---|---|---|---|
| 00 | README.md | index | live |
| 01 | 01-pass0-catalog-scan.md | first scripted scan of the 24 JSON catalogs | done (1 item withdrawn in 03) |
| 02 | 02-agent-round1-claims.md | 6 agents, 1 angle each, raw claims | done |
| 03 | 03-verify-pass1-catalogs.md | my pass 1: all catalog claims vs blobs | done |
| 04 | 04-verify-pass2-code.md | my pass 2: code-level claims | done |
| 05 | 05-agent-round2-and-pass3.md | red-team, TS catalogs, safety sweep, fix-list, lint run | done |
| 06 | 06-proposed-corrections-eu.md | agent-drafted corrections (not native-reviewed) | done |
| 07 | 07-draft-v2.md | comment draft v2 | awaiting Deepesh |

## Method rules
- Every finding quotes the exact catalog string or code line at head `28b62306`.
- "VERIFIED" = re-checked against the blob at that SHA. "CLAIM" = agent-reported, not yet re-checked.
- Native-speaker judgement on wording is marked as such; scripted findings carry counts.

## Headline
TS catalogs (Settings, sidebar) = hand quality. Desktop JSON (818 keys x 24) = reads like raw MT; single-key-per-English-string puts the worst errors on the most-used buttons (Undo, Clear, Move, Dismiss, Resume). Two encryption-flow meaning changes (tr, fa). fa/ur shifted entries. 60 lost "of" connectors.
