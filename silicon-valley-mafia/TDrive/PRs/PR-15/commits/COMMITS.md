# PR #15 — incremental commit-by-commit record

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/15
- **Title:** CI only: translations for upload retry strings (do not merge).
- **Head:** `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d` on `scratch/stage-retry-i18n`; base `master` `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- **Compare:** 1,073 master-to-head commits; 585 changed files; +76,366 / −2,189.
- **Incremental ancestry:** PR #14 head `f89ace616c49c9fbc02d4aa95fcd1ea9971369d2` to PR #15 is diverged, ahead 3 / behind 2; merge base `8cb9642aa6049f01759d0bc70a64bbbb6f462a3f` (PR #14 commit #1070).
- **Branch-local numbering:** PR #14's #1071 and #1072 privacy/test commits are not ancestors. PR #15 replays them together in its own #1071, then adds its translation commits #1072–#1073.
- **Inherited coverage:** The common prefix has 1,070 source commits and all 1,070 now have SHA records, including the supplemental PR #8 source-position #698 entry. With three PR #15 records, cumulative coverage = **1,073/1,073**.
- **State:** Closed, draft, unmerged; explicit CI-only staging for `integration/pr2-pr3`; “Do not merge”.
- **Dates:** UTC. Full SHA and direct source commit link are included for each incremental entry.

## Commit records

| # | SHA | Subject | Files / behavior, motivation and disposition |
|---:|---|---|---|
| 1071 | [c730da513476ee0a47b1a25abf2ae98a929b9832](https://github.com/silicon-valley-mafia/TDrive/commit/c730da513476ee0a47b1a25abf2ae98a929b9832) | fix: redact saved failed-upload messages and drop saved paths at any logout | **99 additions / 19 deletions across five files:** `frontend/src/modules/modals/logout.ts`; `frontend/src/modules/transfers.ts`; `frontend/src/ui/modals/failed-upload-report-history.dom.test.ts`; `frontend/src/ui/modals/failed-upload-report-history.ts`; `frontend/src/ui/notifications/failed-upload-history.ts`. Combines the saved-report privacy/logout changes with the two regression tests that were separate in PR #14's non-ancestor commits #1071/#1072. Adds shared `safeUploadError` for persisted failure text/import notes, redacts local filesystem locations and capability-style URLs, uses the existing `toAppError` classification/redaction path, preserves the import-interruption note through save/restore and deletes persisted saved-report keys on soft as well as full logout. Exact source paths remain stored for retry until logout. Tests check redaction, restoration of the import note and that soft logout removes only report keys while retaining the current session's in-memory report list. |
| 1072 | [dac4045dcf25b95103956db6d7866717efef5d8c](https://github.com/silicon-valley-mafia/TDrive/commit/dac4045dcf25b95103956db6d7866717efef5d8c) | i18n: translate new upload retry strings (ar-it) | **60 additions across 10 files**, one per desktop locale: `ar.json`, `bn.json`, `de.json`, `es.json`, `fa.json`, `fr.json`, `he.json`, `hi.json`, `id.json`, `it.json` under `frontend/src/ui/i18n/catalogs/desktop/`. Adds six translated messages for opening the original drive before retry, “Retry anyway”, the Telegram duplicate-risk warnings (general and drive-specific), and the two count-bearing “upload again anyway” actions. Translation-only; no runtime behavior change. |
| 1073 | [08abcf76b1a582d35a4cc48b484856b5ab6d4a9d](https://github.com/silicon-valley-mafia/TDrive/commit/08abcf76b1a582d35a4cc48b484856b5ab6d4a9d) | i18n: translate new upload retry strings (ja-zh) | **84 additions across 14 files**, one per desktop locale: `ja.json`, `ko.json`, `nl.json`, `pl.json`, `pt-BR.json`, `pt-PT.json`, `ru.json`, `th.json`, `tr.json`, `uk.json`, `ur.json`, `vi.json`, `zh-CN.json`, `zh-TW.json`. Adds the same six retry/duplicate-warning messages as #1072. A source-content check confirmed six keys in each of all 24 changed desktop locale files and preserved `{drive}`/`{count}` placeholders. This is structural verification, not native-speaker copy review. |

## CI and validation evidence

Exact-head run [49892739154 / CI #546](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154) uses head `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d`. Final run conclusion: `cancelled`; 12 checks = 7 success, 1 failure, 4 cancelled.

Passing jobs: Tests and frontend build (Go tests/vet, frontend typecheck/lint/coverage/build); targeted race detector; static/vulnerability analysis; Browser frontend contracts (including WebKit gallery); generated bindings; Android build; Windows Wails build and installer. The Linux Wails app and AppImage packaging ran, but its AppImage smoke step failed pulling `moby/buildkit:buildx-stable-1` from Docker Hub due to `unauthorized: incorrect username or password`. The AppImage smoke artifact path was empty, so no such artifact was uploaded. macOS/arm64, iOS, separate WebKit media and Windows Store jobs were cancelled.

Uploaded artifacts: [Windows amd64 CI, ID 17045615087](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154/artifacts/17045615087) and [Android arm64 CI, ID 17043893107](https://github.com/silicon-valley-mafia/TDrive/actions/runs/49892739154/artifacts/17043893107).

PR reviews = 0 and issue comments = 0. The review-thread query returned no entries but failed its pagination check; complete zero-thread coverage is not asserted. No local tests were run during this documentation audit.

**Incremental ledger result:** 3/3 commits documented. Cumulative coverage is 1,072/1,073, preserving the one inherited unmatched PR #8 SHA. PR #15 is closed, draft, unmerged and explicitly CI-only / DO NOT MERGE.