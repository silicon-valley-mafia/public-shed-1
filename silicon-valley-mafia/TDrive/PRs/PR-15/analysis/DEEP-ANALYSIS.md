# PR #15 — deep analysis

## Executive conclusion

PR #15 is a **closed, draft, unmerged CI-only staging branch** titled “CI only: translations for upload retry strings (do not merge)”. Its body says it stages work for `integration/pr2-pr3`, explicitly says not to merge, and says it is closed after the changes move to the integration branch. This audit does not independently verify that transfer.

PR #15 has three incremental commits after a merge base at PR #14's first commit, `8cb9642`. The branch intentionally diverges from PR #14's last two commits: it replays the saved failed-upload report privacy/logout change (including its regression test) as one combined commit, then adds desktop translations in two locale batches. PR #14's own commits #1071 and #1072 are not ancestors of PR #15.

**Incremental documentation is complete 3/3.** The 1,070-commit common prefix now has all 1,070 source SHAs documented, including PR #8's supplemental source-position #698 entry. Adding the three PR #15 records gives **1,073/1,073 cumulative coverage**.

The two translation commits modify **24 desktop locale catalogs**, six strings per catalog (144 translated entries total). Source inspection confirms all six keys are present in all 24 catalogs and that the `{drive}` and `{count}` interpolation placeholders are preserved. This is a structural/key-presence check, not a linguistic quality review.

**CI is mixed and the overall run was cancelled:** seven checks succeeded, one failed and four were cancelled. The Linux Wails build and app build succeeded, as did the AppImage generation step; the Linux job then failed when BuildKit could not authenticate to Docker Hub to pull `moby/buildkit:buildx-stable-1`. The Android and Windows builds passed. This is not a reported product-code compilation or test failure, but the AppImage smoke path did not finish and no AppImage artifact was uploaded.

**Disposition:** retain as historical CI-only evidence. Do not merge this PR.

## Source metadata and ancestry

| Field | Verified value |
|---|---|
| PR | [#15](https://github.com/silicon-valley-mafia/TDrive/pull/15) |
| Title | CI only: translations for upload retry strings (do not merge) |
| State | Closed; draft; merged = false; mergeable state reported as `unstable` |
| Base | `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` |
| Head | `scratch/stage-retry-i18n` — `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d` |
| Master-to-head compare | 1,073 commits; 585 changed files; +76,366 / −2,189 |
| PR #14 head → PR #15 head | Diverged; PR #15 ahead 3 / behind 2 |
| Merge base | `8cb9642aa6049f01759d0bc70a64bbbb6f462a3f` — PR #14 commit #1070 |
| Created / closed | 2026-12-16 20:06:30 / 20:28:03 UTC |

PR #14's commit #1070 is the merge base. Comparing master to that base gives 1,070 commits. PR #15 adds three commits to that shared prefix.

### Branch-local numbering and replay

PR #14's own commits #1071 (`d940514`, saved-error redaction/logout cleanup) and #1072 (`f89ace6`, privacy/logout regression tests) are **not** on PR #15's ancestry. PR #15 therefore has its own distinct suffix:

- PR #15 #1071 `c730da5` combines the same privacy/logout behavior and the regression test file in one commit.
- PR #15 #1072 `dac4045` translates retry strings for Arabic through Italian.
- PR #15 #1073 `08abcf7` translates the same strings for Japanese through Traditional Chinese.

Although PR #15 #1071 overlaps the content of PR #14 #1071 and #1072, it has a different SHA and is the only version on this branch. Do not count PR #14's separate #1071/#1072 entries as inherited PR #15 commits.

### Cumulative ledger accounting

The merge-base prefix is 1,070 source commits and all 1,070 SHAs are documented. This includes PR #8's supplemental source-position #698 entry. Adding three branch-specific records gives 1,073 detailed SHAs for the full 1,073-commit master-to-head comparison.

## Implementation and localization analysis

### Saved-report privacy follow-up replayed on this branch

PR #15 #1071 modifies five files (99 additions / 19 deletions):

- `frontend/src/modules/modals/logout.ts`
- `frontend/src/modules/transfers.ts`
- `frontend/src/ui/modals/failed-upload-report-history.dom.test.ts`
- `frontend/src/ui/modals/failed-upload-report-history.ts`
- `frontend/src/ui/notifications/failed-upload-history.ts`

It consolidates the privacy follow-up previously split across PR #14's non-ancestor commits. The saved failed-upload report continues to retain exact source paths because a retry needs those paths, but error copy stored in the report is sanitized: local filesystem paths and capability-style URLs are redacted in failure messages, per-file import messages and the import interruption note. The existing `toAppError` classification/secret-redaction path is reused, and the display copy remains bounded.

The `importInterruption` note is included in the saved-report model and reconstructed when a report is restored after restart, preserving context for the user. Any logout removes the persisted `tdrive.failed-upload-reports.v1.*` keys because they contain local source paths. A soft logout removes them from disk but keeps the current session's in-memory report list until the app quits; the full logout path also clears in-memory history. The helper removes only keys with the saved-report prefix, preserving unrelated localStorage entries.

The included DOM test file has two tests: (1) the exact source path remains available for retry while the failure and interruption messages do not contain it, and the note survives an account detach/reattach restart simulation; (2) soft logout deletes the saved report key but leaves an unrelated localStorage key and the current in-memory report list intact.

### Translation coverage: 24 desktop locales

PR #15 #1072 adds six strings to each of ten catalogs: `ar`, `bn`, `de`, `es`, `fa`, `fr`, `he`, `hi`, `id` and `it`.

PR #15 #1073 adds the same six strings to fourteen catalogs: `ja`, `ko`, `nl`, `pl`, `pt-BR`, `pt-PT`, `ru`, `th`, `tr`, `uk`, `ur`, `vi`, `zh-CN` and `zh-TW`.

The six message keys cover:
1. opening the target drive before retrying files;
2. the generic “Retry anyway” action;
3. a warning that Telegram may already have some files and a resend can duplicate them;
4. a drive-specific duplicate warning;
5. the count-bearing “Upload again anyway” action; and
6. the count-bearing “Upload unconfirmed files again” action.

Across the 24 catalogs that is 144 new locale entries (60 + 84 additions). A source-content check at the PR head confirms all six message keys exist in each of the 24 JSON files and that `{drive}` and `{count}` placeholders remain present in the applicable translations. This verifies structural completeness only; it is not an independent native-speaker review of the wording.

The translations are in the desktop locale catalogs. These commits do not change retry behavior or add new backend APIs; the functional behavior is inherited through the common ancestor.

## CI and review evidence

The exact PR #15 head has one matching Actions run:

- [CI run #546 / run ID 49892739154](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154), head SHA `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d`, branch `scratch/stage-retry-i18n`, event `pull_request`, 2026-12-16 20:06:35–20:28:37 UTC.
- Final run conclusion: `cancelled`. The 12 check runs comprise **7 success, 1 failure and 4 cancelled**.
- Successful checks: Tests and frontend build; Targeted race detector; Static and vulnerability analysis; Browser frontend contracts; Generated bindings; Android build (arm64-v8a); Wails build (windows/amd64).
- Tests and frontend build reports successful media/package helper tests, frontend typecheck, lint, coverage tests, frontend build, Go tests and Go vet. The Browser frontend contracts job, including its WebKit gallery contracts step, succeeded. Staticcheck/govulncheck, targeted race tests and generated bindings also passed.
- Windows Wails build, Windows CLI/package checks and installer packaging passed. Android build and APK upload passed.
- The Wails linux/amd64 job built the CLI and Wails app, qualified and bundled the checksum-pinned mpv runtime, generated the AppImage and completed squashfs packaging. It then failed at the AppImage smoke step when BuildKit tried to pull `moby/buildkit:buildx-stable-1` from Docker Hub and received `unauthorized: incorrect username or password`. The failure is in container image authentication after AppImage generation; it is not a compile/test assertion. The later artifact upload step found no files under `appimage-smoke-artifacts/`, so no AppImage smoke artifact was uploaded.
- Wails macOS/arm64, iOS simulator/device, separate WebKit media contracts and Windows Store sideload package jobs were cancelled. They are incomplete, not passing.
- Two run artifacts were uploaded: [Windows amd64 CI artifact, ID 17045615087](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154/artifacts/17045615087) and [Android arm64 CI artifact, ID 17043893107](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154/artifacts/17043893107).
- Exact-head check-runs returned 12. PR review submissions = 0 and issue comments = 0. The review-thread query returned no entries but also a pagination error, so a complete zero-thread assertion is not made.
- No local tests were run during this documentation audit.

## Risks, limitations and disposition

| Area | Finding |
|---|---|
| Merge/release status | **Do not merge.** Closed, draft and unmerged; body explicitly calls this CI-only staging. The claimed transfer to integration was not independently verified. |
| CI | Run conclusion cancelled: seven checks passed, one Linux job failed, four jobs were cancelled. Not a clean full-matrix pass. |
| Linux AppImage | AppImage generation/packaging completed; its later smoke step failed pulling BuildKit from Docker Hub due to an authentication error. The AppImage smoke artifact was not uploaded. |
| Other platforms | Windows Wails/installer and Android succeeded. macOS, iOS, WebKit media and Windows Store jobs were cancelled. |
| Localization | All six keys and placeholders are present across the 24 changed desktop locale catalogs. Translation correctness beyond structural key/placeholder integrity was not independently reviewed. |
| Privacy | Persisted report messages redact local paths/capability URLs, but exact source paths remain stored while the report is needed for retry; any logout removes persisted report keys. |
| Inherited inventory | Complete SHA coverage in the common prefix, including PR #8's supplemental source-position #698 entry. PR #14's own #1071/#1072 are not ancestors; PR #15 replays their combined content in its own #1071. |

**Final disposition:** PR #15's three-commit incremental suffix is documented 3/3. Cumulative compare-SHA coverage is 1,073/1,073. All 24 desktop locale catalogs contain the six new retry strings with interpolation placeholders intact. Exact-head CI passes the main test/build and Windows/Android checks but the overall run is cancelled after a Docker Hub authentication failure in Linux AppImage smoke and cancellation of four jobs. PR #15 remains a closed, unmerged CI-only branch; do not merge.