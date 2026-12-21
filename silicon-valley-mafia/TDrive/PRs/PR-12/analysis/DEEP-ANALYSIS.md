# PR #12 — deep analysis

## Executive conclusion

PR #12 is a **closed, draft, unmerged CI-only screenshot mirror** for upstream jeetrex17/TDrive#217. Its title is `[CI only] [DO NOT MERGE] PR 217 screenshot capture (2)`. The PR body says the screenshots are captured after the Mount-row inset fix, and that the branch should be deleted once the images are collected.

This branch adds exactly three commits beyond its merge base with PR #11: a screenshot refresh that adds the Settings > Mount image, a CSS correction for the Mount encryption switch row, and another replacement of the normal CI workflow with the screenshot-only workflow. Its final workflow is byte-for-byte identical at the Git-blob level to the screenshot-only workflow used by PRs #10 and #11.

There is a sequence/evidence mismatch: the screenshot-refresh commit precedes the CSS inset fix. The new Mount screenshot visually shows the switch row content flush to the card edge, and no later commit refreshes it. Consequently, the screenshot inventory does not visibly demonstrate the post-fix layout even though the PR description says the capture is after the fix. This is a screenshot staleness issue, not proof that the CSS correction itself failed.

**Disposition:** historical screenshot/CI stage only. Do not merge, approve, or treat it as a feature-delivery PR. Source repository `silicon-valley-mafia/TDrive` remains read-only.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#12](https://github.com/silicon-valley-mafia/TDrive/pull/12) |
| Title | `[CI only] [DO NOT MERGE] PR 217 screenshot capture (2)` |
| State | Closed; draft; merged = false |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `ci-only/pr217-screenshots-2` — `91289dc9c28bfe187a4e9eb3853122d368eb6a2e` |
| Master-to-head compare | 1,029 commits; 526 changed files; +71,478 / −2,976 |
| PR #11 head → PR #12 head | Diverged; PR #12 ahead 3 / behind 1; merge base `2bb26c637b7faafb86a520090a38d6990b13c592` |
| Created / closed | 2026-12-15 00:57:48 / 01:09:06 UTC |

The merge base is PR #11's commit #1026 (`2bb26c6`). PR #11's own final screenshot-workflow commit #1027 (`5ab2662`) is not an ancestor of PR #12. PR #12 adds a separate three-commit suffix: its own #1027 screenshot refresh, #1028 Mount-row CSS correction and #1029 screenshot-only workflow. The number #1027 therefore identifies different, mutually exclusive branch commits in the PR #11 and PR #12 ledgers; it is not the same SHA.

### Inherited ledger coverage

The common source ancestry before PR #12 contains 1,026 commits. Existing detailed SHA records for that prefix comprise all 956 PR #8 source SHAs (955 numbered legacy records plus the supplemental source-position #698 entry), 27 shared commits from PR #9 (#957–#983), two PR #10 commits (#984–#985), and 41 PR #11 commits (#986–#1026). That is **1,026 documented SHAs for 1,026 common source commits**. PR #11's non-ancestor workflow commit #1027 is excluded.

Adding PR #12's three new commits gives **1,029 detailed SHAs for 1,029 source compare commits**. The formerly unmatched PR #8 SHA is documented in the supplemental source-position #698 entry; no source SHA is missing.

## Screenshot refresh (#1027)

Commit #1027 (`00cd0d4`) changes the existing `docs/screenshots/pr-217/` set and its index. It modifies 13 existing PNGs (media gallery, albums, Settings Account/Imports/Appearance/Language/Photo backup/Encryption/Updates/Storage and password-reset/Telegram views) and adds `25-settings-mount-desktop.png`. `INDEX.md` changes the Settings > Mount row from “not captured” to a desktop link and describes the encryption-preference switch; the drive letter is Windows-only.

At PR #12 head, the screenshot directory contains **65 PNGs plus `INDEX.md`** (66 entries). The index identifies a 1440×900 desktop viewport and a 390×844 Android phone shell, with all data supplied by the Wails mock. The capture adds the missing Mount settings surface to the review set; it does not introduce runtime application behavior.

### Capture-order mismatch

The screenshot commit is timestamped 2026-12-15 00:47:04 UTC. The CSS inset fix follows at 00:48:24 UTC. Inspection of the committed `25-settings-mount-desktop.png` shows the switch row's title/description aligned flush with the card's left edge; the row does not visibly exhibit the additional 16-pixel inset introduced by the following CSS commit. No later commit in PR #12 modifies this screenshot again.

The PR description says the mirror captures screenshots “after the Mount row inset fix”, but the commit order and captured image do not support that description for the new Mount scene. The accurate conclusion is that PR #12 contains a Mount screenshot captured before the fix; it does not establish the final post-fix visual result.

## Mount-row styling correction (#1028)

Commit #1028 (`78c79f3`) modifies only `frontend/src/ui/mount/MountEncryptionSetting.svelte`. The settings page styles direct `.ui-switch-row` children of its settings group, but the Mount control is wrapped in an additional `div`; it therefore does not receive the same direct-child row inset automatically.

The patch adds a `mount-encryption-setting` class to the wrapper and applies these rules to its direct switch-row child:

- `padding: 12px 16px`
- `border-radius: 0`

This aligns the control's padding with other settings rows without changing the preference's behavior, default or persistence. The commit is a targeted presentation correction. The screenshot in #1027 was committed before it and is not recaptured afterwards.

## Final workflow replacement (#1029)

Commit #1029 (`91289dc`) replaces `.github/workflows/ci.yml` with the screenshot-only job. It triggers for pull requests targeting `master`, checks out the PR head SHA, installs Node 22 dependencies and Chromium, and runs `playwright.screenshots.config.ts` with a 40-minute job timeout. On success it copies `docs/screenshots/pr-217/` into a temporary repository and force-pushes it to `scratch/pr217-shots`. It uploads the screenshot artifact for 14 days and failure diagnostics for 7 days. The workflow grants `contents: write` for the scratch-branch publication.

The workflow at PR #12 head has blob SHA `3cd10af9ba8b5a1d6f282ad16f4dcc5c02469d96`, identical to the final workflow blobs in PRs #10 and #11. It replaces the normal validation matrix: Go tests/vet, frontend tests/build/typecheck/lint, browser/WebKit contracts, generated-binding checks, race testing, staticcheck/govulncheck and platform builds are not run by this workflow. Merging the branch would replace ordinary validation with screenshot capture and grant write permission to the workflow. This is appropriate only for the explicitly disposable CI mirror.

## CI, screenshots and review evidence

- The exact-head check-runs query returned `total_count: 0`.
- The queried repository Actions run inventory contained 33 runs; none matched the PR #12 head SHA, PR number or `ci-only/pr217-screenshots-2` branch.
- The artifact listing filtered to `pr-217-screenshots` returned `total_count: 0`.
- The screenshot files are committed in the Git tree (65 PNGs plus `INDEX.md`). That verifies the files are present in Git, not that the workflow executed or published the separate Actions artifact.
- The PR body says the branch is deleted once screenshots are collected. That statement is not independent evidence of a successful workflow run or artifact retrieval.
- Issue comments: zero; review submissions: zero. The review-thread endpoint returned no entries but reported a pagination error, so no exhaustive zero-thread claim is made.
- No local Playwright, Go or frontend tests were executed during this documentation pass. The CSS commit is documented from its source diff; this audit did not rerun it.

## Risks and final disposition

| Area | Finding |
|---|---|
| Merge safety | **Do not merge.** The final workflow removes the ordinary CI matrix and grants `contents: write`; the PR explicitly prohibits merging. |
| Screenshot freshness | The new Mount capture is committed before the CSS inset fix and does not visibly show the corrected inset. No post-fix recapture is present. |
| CI/artifact | **Unverified.** No exact-head checks, matching Actions run or named screenshot artifact were found. |
| Runtime behavior | #1028 is a styling-only change; it does not alter the encryption preference's behavior. |
| Branch accounting | PR #11's workflow commit #1027 is not an ancestor. PR #12 has its own different #1027 commit and its own #1029 workflow replacement. |
| Inherited inventory | Complete: the prefix inherited from PR #8 covers all source compare SHAs, including the supplemental source-position #698 entry. |

**Final disposition:** historical screenshot/CI stage, closed, draft and unmerged; do not merge. PR #12's own incremental segment is documented 3/3 (#1027–#1029). Cumulative compare-SHA coverage is 1,029/1,029. The Mount screenshot is present, but it predates the inset fix; workflow execution and artifact publication remain unverified.