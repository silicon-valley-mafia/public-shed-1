# PR #12 — incremental commit-by-commit record

- **Source:** https://github.com/silicon-valley-mafia/TDrive/pull/12
- **Base/head:** `master` `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` → `ci-only/pr217-screenshots-2` `91289dc9c28bfe187a4e9eb3853122d368eb6a2e`.
- **State:** Closed, draft, unmerged; explicit `[DO NOT MERGE]`.
- **Full compare:** 1,029 commits from master; 526 changed files; +71,478 / −2,976.
- **Ancestry:** PR #11 head `5ab2662eb4eb5c6da78c4ce83b9f194ea3777c06` → PR #12 head returns `diverged`, ahead 3 / behind 1, merge base `2bb26c637b7faafb86a520090a38d6990b13c592` (PR #11 commit #1026). PR #11's workflow commit `5ab2662` is not an ancestor. PR #12's own branch-local suffix is #1027–#1029.
- **Inherited history:** The common prefix has 1,026 source commits and 1,026 detailed SHA records: PR #8 contributes all 956 source SHAs (955 numbered legacy entries plus the supplemental source-position #698 record); PR #9 commits #957–#983 contribute 27; PR #10 commits #984–#985 contribute two; PR #11 commits #986–#1026 contribute 41. PR #11's alternate-branch workflow #1027 is excluded. With PR #12's three new records the cumulative coverage is 1,029/1,029.
- **Branch-local numbering note:** #1027 in this ledger is `00cd0d4` (screenshot refresh), not PR #11's #1027 workflow commit `5ab2662`; those commits are on divergent branches.
- Dates are UTC. PNG files are binary; image changes are counted by file rather than meaningful line totals.

| # | Full SHA | Date (UTC) | Subject | Diff | Change summary |
|---:|---|---|---|---|---|
| 1027 | [00cd0d49895c186abc9168b6586d9d22c03d9e5a](https://github.com/silicon-valley-mafia/TDrive/commit/00cd0d49895c186abc9168b6586d9d22c03d9e5a) | 2026-12-15 00:47:04 | docs: refresh PR 217 screenshots | 15 files: 13 PNGs modified, 1 PNG added, INDEX.md +1/−1 | Refreshes 13 desktop screenshots and adds `25-settings-mount-desktop.png`; updates INDEX.md so Settings > Mount is captured and describes the encryption-preference switch. The image commit precedes the next commit's Mount-row inset CSS correction; its new Mount screenshot appears to show the pre-fix layout. |
| 1028 | [78c79f3066e49c194a34e711b3ab5b05ac8f855f](https://github.com/silicon-valley-mafia/TDrive/commit/78c79f3066e49c194a34e711b3ab5b05ac8f855f) | 2026-12-15 00:48:24 | fix: inset the mount encryption switch like other settings rows | +7/−1; 1 file | Adds a wrapper class and applies `padding: 12px 16px` and `border-radius: 0` to the wrapped switch row. The settings group's ordinary row styling targets direct children, while the Mount control has an intervening wrapper. Presentation-only correction; no encryption preference semantics change. |
| 1029 | [91289dc9c28bfe187a4e9eb3853122d368eb6a2e](https://github.com/silicon-valley-mafia/TDrive/commit/91289dc9c28bfe187a4e9eb3853122d368eb6a2e) | 2026-12-15 00:57:35 | CI only: capture screenshots (never merge) | +41/−1,058; 1 file | Replaces normal CI with screenshot-only Playwright workflow, grants `contents: write`, force-pushes captures to `scratch/pr217-shots` and uploads screenshot/failure artifacts. Workflow blob `3cd10af9ba8b5a1d6f282ad16f4dcc5c02469d96` is identical to PRs #10 and #11. |

## Inventory conclusion

PR #12's incremental segment is documented 3/3. PR #11's final workflow commit #1027 is not an ancestor; PR #12 uses a different #1027 screenshot-refresh commit and its own workflow at #1029. The inherited unmatched SHA remains unresolved, so cumulative documentation is 1,028/1,029. CI/artifact success is not verified; the committed Mount screenshot predates the inset styling correction.