# PR #5 — commit-by-commit documentation

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/5
- **Base:** `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`
- **Head:** `44fd5662d66da797778df3a58a6f1a14f37856a1` (`scratch/pr3-timing`; branch ref no longer resolves)
- **Inventory:** 423 commits reported by PR metadata. Compare PR #3 head `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a` with this head: `ahead_by=1`, `behind_by=1`, merge base `7c34ae191c3bcf945a80a91be1033a966411efe6`. The common history is commits #1–#422; PR #5 replaces PR #3's final dependency-update commit with one temporary timing-probe commit.
- **Audited:** 423 / 423. Commits #1–#422 are byte-for-byte shared with PR #3 and retain their already audited detailed records; the PR-specific replacement commit #423 is documented below.
- Dates are UTC. The inherited records retain PR #3's commit metadata and diff analysis. PR #5's unique commit is attributed to `svm-mcp-reserve[bot]`.

Every commit has its own record. File paths and behavioral changes below are taken from the commit diffs; where the commit only adds review metadata, it is not described as a product fix.

## Commit #1 — set up the review loop for URL import and browser drop

- **SHA:** [`44b53d768ec4e6c1ce578dc2e2bf544b8534410e`](https://github.com/silicon-valley-mafia/TDrive/commit/44b53d768ec4e6c1ce578dc2e2bf544b8534410e)
- **Message:** `review: set up the review loop for URL import and browser drop [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:05:42 UTC
- **Detailed record:** Adds .review/AGENT-LOG.md, DIRECTIVE.md, README.md and REVIEW.md. No production code. Establishes original feature scope (direct URL, multi-URL, browser drop/paste), out-of-scope phases, append-only evidence, CI budget, generated-binding rules and owner-only merge authority. Motivation: owner requested imports without pre-saving files and a disciplined reviewer/agent loop. Status: process setup complete; product issue not fixed. Classification: process/documentation. Pros: scope, audit trail and authority are explicit. Cons: process overhead and risk of stale review notes; later commits correct timestamp/claim errors. Validation: review-only [skip ci]; no runtime tests.

## Commit #2 — Record PR #3 baseline and intake design

- **SHA:** [`71303db0f26e0b12b5c9d94f110db36724e0aed7`](https://github.com/silicon-valley-mafia/TDrive/commit/71303db0f26e0b12b5c9d94f110db36724e0aed7)
- **Message:** `Record PR #3 baseline and intake design [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:15:52 UTC
- **Detailed record:** Changes .review/AGENT-LOG.md only. Records branch-specific source paths and line references for uploader, app bridge, cancellation, Wails native drop, frontend overlay/queue, cache scratch and updater. Proposes resolve → private staging → existing uploader, with destination/encryption, cleanup, progress and cancellation. Motivation: earlier research referenced a different upstream SHA and needed revalidation against this branch. Status: design recorded; no product defect fixed. Classification: design/documentation. Pros: reuse of existing uploader and separation from durable resumable sources. Cons: provisional; reviewer later requires direct proposal reads and more precise browser payload behavior. Validation: no code change.

## Commit #3 — directive adds F1-F4 from the 12:17 check

- **SHA:** [`f590d4bf826665bdd9a6bb925662a5f9664baadc`](https://github.com/silicon-valley-mafia/TDrive/commit/f590d4bf826665bdd9a6bb925662a5f9664baadc)
- **Message:** `review: directive adds F1-F4 from the 12:17 check [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:18:03 UTC
- **Detailed record:** Changes .review/DIRECTIVE.md only. Adds priority findings: correct timestamps, directly read proposal files, establish HTML5 drop delivery on Windows/macOS/Linux, and prefix commit subjects with work-item IDs. Motivation: review found that code-search was not equivalent to reading the proposal and browser drop behavior was underspecified. Status: review requirements updated; no product issue fixed. Classification: review/process. Pros: makes owner drop requirement testable. Cons: adds platform investigation whose result may require manual tests. No runtime validation.

## Commit #4 — notes on the baseline and design (F1-F4)

- **SHA:** [`33c733765d26842cbd8036c2ca1d11f568ab23c4`](https://github.com/silicon-valley-mafia/TDrive/commit/33c733765d26842cbd8036c2ca1d11f568ab23c4)
- **Message:** `review: notes on the baseline and design (F1-F4) [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:18:07 UTC
- **Detailed record:** Changes .review/REVIEW.md only. Records acceptance of hook-point/security analysis and details timestamp, research-reading, browser payload order and commit-prefix findings. Priority order: native files; HTML DataTransfer.files; uri-list/moz-url/HTML img/video source; bounded data URL; visible unsupported message for blob-only/empty. Motivation: reviewer response to design checkpoint. Status: findings recorded; no product fix. Classification: review documentation. Pros: converts vague drag/drop expectations to concrete behavior. Cons: Wails source alone cannot prove every browser/OS payload. No source change.

## Commit #5 — correct baseline notes and record research findings

- **SHA:** [`7e8f860c8accd287fc2e532e93c206bb39c0ca8c`](https://github.com/silicon-valley-mafia/TDrive/commit/7e8f860c8accd287fc2e532e93c206bb39c0ca8c)
- **Message:** `D: correct baseline notes and record research findings [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:19:52 UTC
- **Detailed record:** Changes .review/AGENT-LOG.md only. Corrects prior 13:00 timestamp labels to actual 12:15; records direct reads of security, verification and browser-intake proposal files; adds stable IDs, credential stripping on cross-origin redirects, header+stream byte limits, random app-owned staging, untrusted names/MIME, disk-full/permission and uncertain-upload tests. Explicitly defers external media tools and Range resume pending validator/206/Content-Range safety. Motivation: close review findings and correct factual record. Status: research gap corrected; no production issue fixed. Classification: security/design documentation. Pros: clearer threat model and explicit deferrals. Cons: written plan is not evidence of implementation.

## Commit #6 — add secure direct URL acquisition and upload bridge

- **SHA:** [`cfa9e1b2248aa774f24fe33bd8cccf705a634300`](https://github.com/silicon-valley-mafia/TDrive/commit/cfa9e1b2248aa774f24fe33bd8cccf705a634300)
- **Message:** `U1: add secure direct URL acquisition and upload bridge [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:25:14 UTC
- **Detailed record:** Adds backend/services/file/url_download.go and tests; edits datadir.go/test and internal/app/app.go. Implements HTTP(S)-only/no-userinfo validation, DNS public-IP policy, pinned dial, redirects/timeouts, content-length/stream limits, 128 KiB streaming, filename sanitization, cache temp prefix and ImportURLToDriveFS bridge into existing uploader. Adds tests for reserved filename, size, unsafe DNS/redirect, cross-origin credentials, timeout/cancel. Motivation: U1 direct-link import. Status: feature introduced but unverified; later test harness and edge fixes needed. Classification: feature/security/tests. Pros: bounded streaming and reuse uploader/encryption/destination. Cons: initial stage lifecycle and test dial setup incomplete; UI and batch not yet wired. [skip ci], no pass claim.

## Commit #7 — correct staged filenames and scratch ownership

- **SHA:** [`999823092abd63a7d596a606816d179a22e206aa`](https://github.com/silicon-valley-mafia/TDrive/commit/999823092abd63a7d596a606816d179a22e206aa)
- **Message:** `U1: correct staged filenames and scratch ownership [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:30:45 UTC
- **Detailed record:** Edits datadir.go/test, url_download.go/test and app.go. Changes flat .part to random tdrive-url-import-* directory (0700) and exclusive sanitized-name file (0600); adds test-only dial override/per-host fake resolver; changes cap to 2,000,000,000 bytes and expands owned temp cleanup. Motivation: stage path must preserve upload name and permit safe cleanup; tests need to exercise public-DNS policy against local test servers. Status: partly fixed; introduces duplicate strings import, fixed in #15. Classification: refinement/test infrastructure plus regression. Pros: collision-resistant private directory and deterministic tests. Cons: recursive cleanup safety depends on owned prefix; remote filename remains local leaf; duplicate import is compile regression. No passing CI evidence.

## Commit #8 — correct redirect naming and private staging cleanup

- **SHA:** [`6ea74d3726400a9ac0e45d2c61c8294f10852004`](https://github.com/silicon-valley-mafia/TDrive/commit/6ea74d3726400a9ac0e45d2c61c8294f10852004)
- **Message:** `U1: correct redirect naming and private staging cleanup [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:33:01 UTC
- **Detailed record:** Changes url_download.go only. Uses response.Request.URL (the final redirect target) rather than the initial URL when deriving fallback filename. Motivation: initial generic URL may redirect to a meaningful file basename. Status: targeted bug fix. Classification: bug fix. Pros: correct name for redirects. Cons: final URL path remains untrusted and depends on sanitizer; no explicit test diff in this commit.

## Commit #9 — wire direct URL import into upload activity

- **SHA:** [`6421d7a704a29039a2711ea2e3b3975c2a3a834a`](https://github.com/silicon-valley-mafia/TDrive/commit/6421d7a704a29039a2711ea2e3b3975c2a3a834a)
- **Message:** `U1: wire direct URL import into upload activity [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:36:52 UTC
- **Detailed record:** Adds frontend files API wrapper, modal controller/store/Svelte modal; wires UploadMenu, AppShell/FeatureLayer and transfers.ts. Adds one-URL prompt, HTTP(S)/credential validation, captures destination/encryption and queues an Activity through existing transfer machinery. Motivation: expose U1 to users. Status: feature wired but build integration incomplete; static-imports Wails method before generated binding exists, later CI failure. Classification: feature/frontend integration. Pros: reuses queue/activity and destination capture. Cons: one URL only, no browser-file data, generated binding missing and error redaction needs follow-up. No tests included.

## Commit #10 — redact URL failure details and tighten acquisition tests

- **SHA:** [`2089a8da8d988f8430fda9081936fea8ab548bd3`](https://github.com/silicon-valley-mafia/TDrive/commit/2089a8da8d988f8430fda9081936fea8ab548bd3)
- **Message:** `U1: redact URL failure details and tighten acquisition tests [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:42:17 UTC
- **Detailed record:** Edits URL downloader/test, frontend transfers, app.go and review log. Stops wrapping low-level HTTP/body errors that may echo signed URL query; fixes URL display regex, cap assertion and Go import grouping. Motivation: signed query tokens must not leak via surfaced errors; correct test expectation and malformed escaped regex. Status: partial privacy fix; frontend still logs raw thrown object until #11, and failure row name sanitization is completed there. Classification: security/privacy fix, test correction, hygiene. Pros: reduces URL credential leakage. Cons: less diagnostic detail; all paths need audit. No CI result.

## Commit #11 — redact URL errors and report download progress

- **SHA:** [`78374650f38c3dbd39d2627847036fc8792a044e`](https://github.com/silicon-valley-mafia/TDrive/commit/78374650f38c3dbd39d2627847036fc8792a044e)
- **Message:** `U1: redact URL errors and report download progress [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:46:42 UTC
- **Detailed record:** Adds url_import_progress runtime event; frontend transfer subscribes, updates Activity/transfer bytes and unsubscribes; app.go adds urlFailureName basename logic and emits byte progress; replaces raw console.error with humanized notification. Motivation: complete signed-URL privacy and make long downloads visible. Status: implementation added, tests not yet evidenced; UTF-8-safe failure-name truncation needs follow-up. Classification: UX improvement and privacy fix. Pros: byte-only event, existing Activity and no raw URL logging. Cons: unknown content length cannot yield meaningful percentage; initial byte slicing can split UTF-8.

## Commit #12 — add multi-URL review and queued uploads

- **SHA:** [`28852bd65fd4ebc1c3dfe0ec05fca351708649b7`](https://github.com/silicon-valley-mafia/TDrive/commit/28852bd65fd4ebc1c3dfe0ec05fca351708649b7)
- **Message:** `U2: add multi-URL review and queued uploads [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:54:09 UTC
- **Detailed record:** Adds url-import-model.ts and Vitest tests; modifies modal/controller/transfers and review log. Parses newline-separated HTTP(S) links, rejects userinfo/invalid schemes, deduplicates after removing fragments, caps 20, creates stable item IDs and safe display names, offers removable review rows, queues items sequentially and maps failures by original index. Motivation: U2 batch import. Status: feature added but duplicate old single-URL exported function remains in transfers.ts, causing duplicate declaration/stale signatures; #13 removes it. Classification: feature, tests, regression. Pros: bounded batch, row-specific failure. Cons: serial throughput, no HEAD preflight, hash-only de-dup not content dedup; conservative unknown outcome nonretryable. Tests added, not yet run.

## Commit #13 — remove the obsolete single-URL importer

- **SHA:** [`19e9cb7232d65e80be59db0f59ccbb8c25c903eb`](https://github.com/silicon-valley-mafia/TDrive/commit/19e9cb7232d65e80be59db0f59ccbb8c25c903eb)
- **Message:** `U2: remove the obsolete single-URL importer [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 12:57:12 UTC
- **Detailed record:** Edits transfers.ts and review log. Removes stale single-URL importURLForCurrentFolder declaration and now-unused safeURLDisplayName helper so only batch importer remains. Motivation: U2 left duplicate exported declarations and stale modal/controller call signatures. Status: targeted source regression fixed; no compile pass in this commit. Classification: bug fix/refactor. Pros: one coherent API. Cons: relies on batch model for name safety. Parser tests not run per log.

## Commit #14 — U1 commits have not run CI yet

- **SHA:** [`bb50423a6ddd1e00668e127830149cb272fd5197`](https://github.com/silicon-valley-mafia/TDrive/commit/bb50423a6ddd1e00668e127830149cb272fd5197)
- **Message:** `review: U1 commits have not run CI yet`
- **Author/date:** Deepesh J — 2026-12-08 12:58:41 UTC
- **Detailed record:** Changes .review/REVIEW.md only. Notes the four-code-commit CI budget had been exceeded with [skip ci] and requires next push to trigger CI, exact generated binding diff and smaller test batches. Motivation: prevent unvalidated code accumulation. Status: process finding only; no product fix. Classification: review/CI governance. Pros: clarifies validation obligations. Cons: late CI means large failure surface. No runtime change.

## Commit #15 — harden direct URL acquisition and staging tests

- **SHA:** [`89e2ae542cb9d7449a26a1ce4ce01bc766d7e54f`](https://github.com/silicon-valley-mafia/TDrive/commit/89e2ae542cb9d7449a26a1ce4ce01bc766d7e54f)
- **Message:** `U1: harden direct URL acquisition and staging tests`
- **Author/date:** Deepesh J — 2026-12-08 12:59:42 UTC
- **Detailed record:** Edits review log, datadir.go/test, url_download.go/test, app.go and adds internal/app/url_import_test.go. Removes duplicate strings import; corrects nested scratch directory fixture; introduces URLIPResolver interface; named redirect/direct-file errors; 512-byte HTML sniff; cross-authority stripping of Authorization/Cookie/Proxy-Authorization/Referer; redirect/error mapping; stronger reserved-name handling; UTF-8-safe app failure names; scratch retention when resumable ownership cannot be checked. Adds resolver, redirect, size, timeout, cancellation, HTML and app privacy tests. Motivation: bug hunt exposed static testability, privacy, cleanup and false-branch assumptions. Status: source defects addressed, CI still pending. Classification: security hardening, bug fixes, tests. Pros: better SSRF test fidelity and avoids deleting potentially owned resumable source. Cons: MIME sniff is heuristic, not full format validation; opaque stage leaf and broader integration cases remain gaps. No local tests run per log.

## Commit #16 — record CI run 48065363282 results

- **SHA:** [`bb639d0f6f6a25c361e53f1977aecbe1dbc88288`](https://github.com/silicon-valley-mafia/TDrive/commit/bb639d0f6f6a25c361e53f1977aecbe1dbc88288)
- **Message:** `U1: record CI run 48065363282 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:14:11 UTC
- **Detailed record:** Changes review log only. Records run #276 failures: missing ImportURLToDriveFS export blocks frontend, browser, Android, WebKit and race/static downstream builds; typecheck also sees nullable booleans; Go downloader tests fail on no-basename URLs; Windows mode assertions fail; iOS remains queued, Store package skipped. Motivation: capture first CI evidence and actionable failures. Status: no fix; CI snapshot mostly failed. Classification: CI evidence/docs. Pros: clear failing jobs and pending states; no false green. Cons: point-in-time snapshot; queued jobs are not results. Tests are reported by source review log.

## Commit #17 — fix URL downloader tests and binding bootstrap

- **SHA:** [`fc3262738479ca33ef821ae3cba5ee38f55c34bd`](https://github.com/silicon-valley-mafia/TDrive/commit/fc3262738479ca33ef821ae3cba5ee38f55c34bd)
- **Message:** `U1: fix URL downloader tests and binding bootstrap`
- **Author/date:** Deepesh J — 2026-12-08 13:16:03 UTC
- **Detailed record:** Edits review log, url_download.go/test, frontend files API/transfers. Replaces static named binding import with namespace+Reflect.get bootstrap so initial frontend bundle can build before Wails generation; defaults nullable encryption to false; bounds DNS resolution by connect timeout and maps deadline to URL timeout; skips Unix mode-bit tests on Windows; adds filename segments to size/timeout URLs and DNS timeout test. Motivation: repair #276. Status: corrections implemented, revalidation pending; Reflect lookup is runtime-dependent until generated export exists. Classification: bug fix, build/bootstrap, test portability, timeout fix. Pros: lets generator run and test reaches intended code; DNS now bounded. Cons: Reflect weakens compile-time safety. No tests rerun yet.

## Commit #18 — align URL acquisition tests with filename validation

- **SHA:** [`2f0a3a1fcbef4a4ee837a3563b43e60ff4a44a07`](https://github.com/silicon-valley-mafia/TDrive/commit/2f0a3a1fcbef4a4ee837a3563b43e60ff4a44a07)
- **Message:** `U1: align URL acquisition tests with filename validation`
- **Author/date:** Deepesh J — 2026-12-08 13:23:54 UTC
- **Detailed record:** Changes url_download_test.go plus review log. Adds /slow.bin path to idle-timeout and cancellation test URLs so valid filename is available and test reaches intended body-read branch. Motivation: prior URL failed filename validation first. Status: test setup fixed; no product behavior changed. Classification: test fix. Pros: correct target branch. Cons: must still be run by CI.

## Commit #19 — apply generated binding from job 147489057599

- **SHA:** [`5556ec3fac9c4e6b831104888d045046353ecf0e`](https://github.com/silicon-valley-mafia/TDrive/commit/5556ec3fac9c4e6b831104888d045046353ecf0e)
- **Message:** `U1: apply generated binding from job 147489057599`
- **Author/date:** Deepesh J — 2026-12-08 13:28:31 UTC
- **Detailed record:** Adds generated ImportURLToDriveFS method to frontend/bindings/TDrive/internal/app/app.ts and logs generator output. Signature rawURL,parentID,encrypt,expectedChannelID; Wails method ID 1051156902. Motivation: generator finally runs after #17. Status: binding present but at wrong insertion position; #20 fixes generator-order mismatch. Classification: generated-code/build integration. Pros: exact generator-produced bridge signature. Cons: generated output location is deterministic and placement-only mismatch still fails freshness. Source log says previous frontend build/typecheck passed; freshness check needed.

## Commit #20 — relocate generated binding from job 147492012090

- **SHA:** [`18fa4ceacbd743f371693f1409473b43e5e017eb`](https://github.com/silicon-valley-mafia/TDrive/commit/18fa4ceacbd743f371693f1409473b43e5e017eb)
- **Message:** `U1: relocate generated binding from job 147492012090`
- **Author/date:** Deepesh J — 2026-12-08 13:32:10 UTC
- **Detailed record:** Moves same binding in app.ts from below UnmountDrive to immediately after ImportPathsWithRetryForDrive; logs exact job output. Motivation: run #280 showed required generator order. Status: placement source fix; run #281 later records generated-bindings check passing. Classification: generated-code correction. Pros: exact output position. Cons: generator-specific and fragile to hand-edit.

## Commit #21 — U3: document research delta and platform drop delivery

- **SHA:** [`6febc2ad54ca505c7894790af4412426147595cc`](https://github.com/silicon-valley-mafia/TDrive/commit/6febc2ad54ca505c7894790af4412426147595cc)
- **Message:** `U3: document research delta and platform drop delivery [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:36:04 UTC
- **Detailed record:** Review log only. Records proposal research against U1 coverage and deferrals; notes unresolved opaque staging leaf, aggregate quota/free-space preflight, false/mismatched Content-Length, disk-full, TLS, multi-item partial-failure and uncertain Telegram-outcome tests. Explicitly confirms U1/U2 do not yet stage DataTransfer/clipboard files, parse URL-only drags or decode data URLs. Documents Wails beta.22 Windows evidence and open macOS WKWebView overlay/Linux WebKitGTK URI-list interception questions; specifies manual per-platform cases. Motivation: owner browser-drop requirement. Status: research recorded; U3 not implemented in this commit. Classification: research/docs/manual-test plan. Pros: makes missing behavior visible. Cons: platform payload remains unverified.

## Commit #22 — record CI run 48070568217 results

- **SHA:** [`2314c78cc3c50294609129b5504cd1548194272d`](https://github.com/silicon-valley-mafia/TDrive/commit/2314c78cc3c50294609129b5504cd1548194272d)
- **Message:** `U1: record CI run 48070568217 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:40:27 UTC
- **Detailed record:** Review log only. Records #280: browser contracts, Linux, Windows, Android, static/vulnerability and race pass; frontend lint fails on unused MAX_URL_IMPORT_ITEMS; generated bindings fail only placement; WebKit/macOS/iOS queued. Motivation: validate after binding generation and list blockers. Status: no source fix; CI partial, not fully green. Classification: CI evidence. Pros: clear successes/failures/pending. Cons: lint gate skipped downstream frontend coverage/build and Go test/vet; queued jobs not pass.

## Commit #23 — record CI run 48071231822 results

- **SHA:** [`692e540c2c44113ff5b1ccc64bfa9254261b03e0`](https://github.com/silicon-valley-mafia/TDrive/commit/692e540c2c44113ff5b1ccc64bfa9254261b03e0)
- **Message:** `U1: record CI run 48071231822 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:43:04 UTC
- **Detailed record:** Review log only. Records #281 after binding relocation: generated bindings, browser, static/vulnerability, Android, race, Linux and Windows pass; frontend lint still fails on same unused import; macOS/iOS/WebKit queued. Motivation: record next CI. Status: binding fix supported by logged pass; overall workflow incomplete. Classification: CI evidence. Pros: generator mismatch cleared. Cons: lint gate skips downstream suites; queued platforms remain unknown.

## Commit #24 — remove unused URL limit import

- **SHA:** [`e5d7cf71040bda7abd0c63f6aa289f170552a1a5`](https://github.com/silicon-valley-mafia/TDrive/commit/e5d7cf71040bda7abd0c63f6aa289f170552a1a5)
- **Message:** `U1: remove unused URL limit import`
- **Author/date:** Deepesh J — 2026-12-08 13:45:18 UTC
- **Detailed record:** Edits URL-import modal and review log. Removes MAX_URL_IMPORT_ITEMS import because modal consumes parse result.exceededLimit rather than constant directly. Motivation: run #281 lint error. Status: source-level lint defect corrected; post-fix CI verification absent in this 24-commit range. Classification: lint bug fix. Pros: minimal behavior-neutral correction. Cons: no proof entire lint/build/test pipeline is green until next CI. Next commit #25 records active CI progress.

## Next range

- Last documented: #24 `e5d7cf71040bda7abd0c63f6aa289f170552a1a5`.
- Next: #25 `a7a332642aeccbad9bc8550f55c8679b1eb39ad6` (“U1: record active CI progress [skip ci]”).
- Remaining: 399 commits. Continue with actual diffs and identify later fixes/regressions; do not mark the PR complete until all 423 commits are documented.


## Commit #25 — record CI #282 progress and Vitest mock gap

- **SHA:** [`a7a332642aeccbad9bc8550f55c8679b1eb39ad6`](https://github.com/silicon-valley-mafia/TDrive/commit/a7a332642aeccbad9bc8550f55c8679b1eb39ad6)
- **Message:** `U1: record active CI progress [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:56:58 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds a CI progress note for run `48073624908` (#282). It records successful generated bindings, browser contracts, race, static/vulnerability, Android, Windows Wails/installer and Linux Wails build stages; Linux AppImage smoke was still running at the recorded time. The frontend job passed typecheck/lint but Vitest coverage failed: eight test files (48 tests) failed mock-export validation because their mocked Wails app module lacked the new `ImportURLToDriveFS` export; 2,297 tests passed. WebKit, Darwin and iOS were still queued in that snapshot.
- **Root cause / motivation:** Preserve the first CI results after removing the unused modal import (#24), and identify why otherwise unrelated tests failed after adding a new generated app binding.
- **Status:** **Evidence only; no code defect fixed.** Identifies a test-fixture contract mismatch.
- **Classification:** CI evidence; review documentation.
- **Pros:** Separates the actual failing test setup from the already-passing product/build jobs and avoids blaming unrelated tests.
- **Cons / risks:** Snapshot contains jobs still running/queued; they are not pass/fail evidence. The eight mock factories remain deficient until #26.
- **Tests / validation:** Source review log reports 2,297 passing tests and 48 failures across eight files. No test was executed by this documentation audit.
- **Follow-up:** #26 adds no-op exports to the eight mocks; #27 records the next CI result.

## Commit #26 — add the new Wails export to eight Vitest mocks

- **SHA:** [`e74c613fe13cca1ea650956ca5a8b2d1df2073fd`](https://github.com/silicon-valley-mafia/TDrive/commit/e74c613fe13cca1ea650956ca5a8b2d1df2073fd)
- **Message:** `U1: add URL import export to Vitest binding mocks`
- **Author/date:** Deepesh J — 2026-12-08 13:59:40 UTC
- **Files:** `.review/AGENT-LOG.md`; `frontend/src/api.media.test.ts`; `frontend/src/main.dom.test.ts`; `frontend/src/modules/modals/delete.dom.test.ts`; `frontend/src/modules/transfers.android-folder.dom.test.ts`; `frontend/src/modules/transfers.dom.test.ts`; `frontend/src/modules/transfers.download-destination.dom.test.ts`; `frontend/src/modules/transfers.download.dom.test.ts`; `frontend/src/modules/updates.dom.test.ts`.
- **Code changes:** Adds `ImportURLToDriveFS: vi.fn()` to the eight mocked Wails app-binding module factories. No production implementation changes. The review log records the preceding CI failure and checks that none of the affected tests actually invokes URL import, so the no-op is a shape-compatible stub.
- **Root cause / motivation:** The production API wrapper now imports a new generated method; Vitest's strict module-mock export validation makes unrelated tests fail if their mock factory does not expose the same module contract.
- **Status:** **Test-fixture defect addressed in source; validated by the following CI record.** Run #283 later records the frontend test/build job passing on this commit.
- **Classification:** Test maintenance; build/test integration fix.
- **Pros:** Restores compatibility of existing mock factories with the expanded Wails binding surface without changing test behavior.
- **Cons / risks:** A no-op mock only proves module shape. It does not test the actual URL-import path; dedicated URL-import tests remain necessary.
- **Tests / validation:** Run `48076234809` (#283) is later recorded with Tests and frontend build passed. Darwin and iOS were cancelled; WebKit passed. No local suite was run here.
- **Follow-up:** #27 records CI #283; #29 adds explicit URL cancellation outcome tests.

## Commit #27 — record CI run #283

- **SHA:** [`6fc494c9827371a23a869508f80f81ce76e526aa`](https://github.com/silicon-valley-mafia/TDrive/commit/6fc494c9827371a23a869508f80f81ce76e526aa)
- **Message:** `U1: record run 48076234809 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 14:33:36 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Appends the job matrix for run #283 on the #26 head: generated bindings, WebKit media, static/vulnerability analysis, frontend tests/build, browser contracts, race detector, Windows Wails/installer, Linux Wails/AppImage and Android passed. Darwin Wails and iOS were cancelled; Windows Store sideload was skipped by workflow conditions.
- **Root cause / motivation:** Preserve the next CI result after mock-export fixes and distinguish platform cancellation from successful execution.
- **Status:** **Test-fixture issue from #25/#26 validated as fixed by the recorded frontend pass; platform validation remains incomplete.** The workflow's overall conclusion remained failure because Darwin and iOS were cancelled.
- **Classification:** CI evidence; documentation.
- **Pros:** Establishes that all nine completed jobs passed and that frontend tests/build did pass after the mock changes.
- **Cons / risks:** A cancelled job is not a pass and does not establish that the Darwin or iOS build works. Windows Store packaging was conditionally skipped.
- **Tests / validation:** Source log reports nine executed job groups passed, two platform jobs cancelled, one conditional skip. No jobs were rerun during this audit.
- **Follow-up:** #28 records reviewer instruction F6; #29 supplies the next code change with CI enabled.

## Commit #28 — reviewer refuses to treat cancelled platforms as green

- **SHA:** [`59b57170b12900e73e6705487cfa696bfb874620`](https://github.com/silicon-valley-mafia/TDrive/commit/59b57170b12900e73e6705487cfa696bfb874620)
- **Message:** `review: U1 CI check at e74c613f`
- **Author/date:** Deepesh J — 2026-12-08 14:34:10 UTC
- **Files:** `.review/REVIEW.md` only.
- **Code changes:** Adds reviewer check of run #283, acknowledging that all jobs that ran passed, but marking Darwin and iOS as unresolved because both were cancelled after long macOS-runner queues. Requires a real later result, either a targeted rerun or a subsequent natural CI run. Reiterates that only bookkeeping commits should use `[skip ci]`; code commits must trigger CI.
- **Root cause / motivation:** Prevent false-green reporting caused by reading the aggregate run status or successful subset without accounting for cancelled matrix jobs.
- **Status:** **Review/verification requirement recorded; no product behavior fixed.**
- **Classification:** Review documentation; CI governance.
- **Pros:** Correctly treats cancellation as unknown evidence, not success, and makes outstanding platform coverage explicit.
- **Cons / risks:** Shared macOS runner capacity can delay validation; continuing without a completed platform run leaves release confidence incomplete.
- **Tests / validation:** No source code changed. It references run #283's statuses.
- **Follow-up:** Later CI results must explicitly settle Darwin/iOS; do not infer they passed from other platform jobs.

## Commit #29 — normalize cancellation in URL-import failure results

- **SHA:** [`3b48b866eec7eed84233893633cc649a7cce7732`](https://github.com/silicon-valley-mafia/TDrive/commit/3b48b866eec7eed84233893633cc649a7cce7732)
- **Message:** `U1: normalize canceled URL import outcomes`
- **Author/date:** Deepesh J — 2026-12-08 14:34:57 UTC
- **Files:** `.review/AGENT-LOG.md`; `frontend/src/modules/transfers.ts`; new `frontend/src/modules/url-import-outcomes.ts`; new `frontend/src/modules/url-import-outcomes.test.ts`.
- **Code changes:** Adds `normalizeURLImportFailures(failures, operationCanceled)`. When the enclosing URL-import operation reports cancellation, it converts a backend `not_sent` result into `canceled` and sets `retryable:false`. It deliberately preserves `outcome_unknown` and all other failure codes. The URL batch invokes this normalization when the operation envelope is not OK. Adds unit tests for canceled acquisition, ambiguous upload outcome and normal retryable pre-send failure.
- **Root cause / motivation:** Cancellation during URL acquisition returns operation-level code `canceled`, while the backend's generic pre-send failure list labels the item `not_sent` and retryable. The Activity store therefore treated the cancelled row as a failed file and counted it in the batch failure notification.
- **Status:** **Targeted classification defect fixed in source; subsequent CI validates this commit's test/build path.** It does not solve the separate per-row cancellation control-flow problem documented in #30/#31.
- **Classification:** Bug fix; failure-state normalization; unit tests.
- **Pros:** Makes canceled acquisition display consistently as canceled, removes misleading retry affordance and preserves the important distinction between known-not-sent and uncertain Telegram outcomes.
- **Cons / risks:** It depends on the enclosing operation accurately identifying cancellation; a bridge rejection remains outcome-unknown and must not be rewritten as canceled without proof.
- **Tests / validation:** Adds three focused Vitest tests. CI run #285 (recorded in #32's review log) reports Tests/frontend and other Linux/Windows/Android jobs passing on this commit. WebKit, Darwin and iOS were cancelled, so that workflow as a whole was not fully green. No local tests were run here.
- **Follow-up:** #30 and #31 discover deeper per-row cancel and event-ID bugs; #32 implements those fixes.

## Commit #30 — discover per-item cancellation does not cancel URL acquisition

- **SHA:** [`0b78849bef118fb5c7f8178af886f8e6a68523e2`](https://github.com/silicon-valley-mafia/TDrive/commit/0b78849bef118fb5c7f8178af886f8e6a68523e2)
- **Message:** `U1: record per-item URL cancellation finding [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 14:40:07 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds a bug-hunt finding after tracing Activity row cancel controls. Normal non-Android row cancellation calls `cancelSingleUpload(file.index)`; the URL import downloader instead runs under the app-level `uploadTransfer` context canceled by `App.CancelUpload`. Each one-file URL upload also starts service upload IDs from zero. Queued Activity rows could be marked canceled in the UI while the sequential URL loop ignored that state and still fetched/uploaded the URL.
- **Root cause / motivation:** URL import reuses the app-level single-transfer cancellation context and uploader API, while generic per-file cancellation assumes stable per-file service upload IDs. Those assumptions do not align for one-at-a-time URL calls.
- **Status:** **Defect identified and documented; not fixed by this commit.** The log explicitly calls for an active index and canceled-index set, a current-request cancellation path and queued-item skipping.
- **Classification:** Bug-hunt documentation; defect analysis.
- **Pros:** Identifies a user-visible cancellation flaw before it is mistaken for a normal per-file uploader issue.
- **Cons / risks:** Until fixed, canceling a queued URL row can still cause a network fetch/upload; active fetch cancellation can also be ineffective.
- **Tests / validation:** No tests changed. The record cites source tracing and asks for frontend regression tests.
- **Follow-up:** #31 adds the upload event-ID and result-envelope detail; #32 contains the implementation and tests.

## Commit #31 — trace URL upload event identity and successful-envelope cancellation

- **SHA:** [`e5060f0152b531126dc1d9ac76723ee3c54dfaef`](https://github.com/silicon-valley-mafia/TDrive/commit/e5060f0152b531126dc1d9ac76723ee3c54dfaef)
- **Message:** `U1: detail per-item URL cancellation paths [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 14:45:56 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Expands #30's diagnosis with three concrete details: (1) generic upload start/progress/complete/error events are mapped by numeric upload ID, but each URL call uploads a single source with default `idOffset=0`, so sequential URL items all emit ID zero and can update Activity row zero; (2) only `App.CancelUpload()` cancels the context covering both download and upload, whereas `CancelUploadByID` only reaches the backend upload service; and (3) a canceled upload can return an OK operation envelope with a `Failures[]` entry coded `canceled`, so the URL loop must inspect structured failures even when `result.ok` is true.
- **Root cause / motivation:** Deep source tracing of transfer event subscriptions, upload ID assignment, app cancellation and failure observer semantics after #30.
- **Status:** **Defect analysis only; implementation remains pending until #32.**
- **Classification:** Bug-hunt documentation; event-flow analysis; regression-test planning.
- **Pros:** Gives a specific causal explanation for wrong-row Activity updates and canceled uploads being incorrectly displayed as successful.
- **Cons / risks:** Without event attribution by active URL index and structured failure inspection, progress/cancel UI can lie about which URL is active or complete.
- **Tests / validation:** Specifies regression scenarios: cancel a queued URL without backend call, cancel active download but continue next, cancellation during upload even when envelope is OK, prevent later events mutating first row, and global cancellation halts remaining items.
- **Follow-up:** #32 implements active-index routing, per-item cancellation and tests.

## Commit #32 — implement per-item URL cancellation and event routing

- **SHA:** [`6e752b2f7f56599b9b2ddfc149aae301aa25d958`](https://github.com/silicon-valley-mafia/TDrive/commit/6e752b2f7f56599b9b2ddfc149aae301aa25d958)
- **Message:** `U1: fix per-item URL import cancellation`
- **Author/date:** Deepesh J — 2026-12-08 14:58:30 UTC
- **Files:** `.review/AGENT-LOG.md`; `frontend/src/modules/transfers.dom.test.ts`; `frontend/src/modules/transfers.ts`.
- **Code changes:** Adds a dedicated active URL-batch run object containing the Activity ID, active item index and canceled-index set. Per-row cancellation now routes to the app-level `cancelUpload()` when the selected row is the active URL request, because that context spans fetch and upload; a queued URL is marked canceled and skipped when the sequential loop reaches it. It keeps whole-batch cancel semantics separate. The upload loop now checks structured `failures` on both OK and failed operation envelopes, avoiding false success when an upload returns `ok:true` plus a canceled failure. Generic upload start/progress/complete/accepted/error events are attributed to the current active URL Activity row instead of assuming the repeated service ID `0) maps to row zero; generic error events are ignored during the URL batch because the structured result is authoritative. Adds frontend DOM regression tests for queued-item skip, active-item cancellation followed by next-item processing, cancellation during upload with an OK envelope, whole-batch cancellation and later URL event attribution.
- **Root cause / motivation:** Fixes the two related defects documented in #30/#31: row cancel was not coupled to acquisition's app-level context, and generic upload events used a per-call ID that restarts at zero for every URL.
- **Status:** **Source-level fix and regression tests added; post-fix CI validation not yet established in this commit range.** The CI summary embedded in this commit's log is run #285 on #29, not #32; it cannot validate this new code. The next natural CI run must include #32.
- **Classification:** Bug fix; UI/cancellation behavior; event-routing correction; regression tests.
- **Pros:** Makes queued cancellation meaningful, can stop an active fetch, preserves serial processing of remaining URLs and avoids row-zero progress corruption. Inspecting structured failures catches canceled uploads hidden by a successful operation envelope.
- **Cons / risks:** Uses the global app upload cancellation slot for active URL cancellation, so correctness depends on URL imports remaining serialized and owning that slot. The dedicated global state must be cleared in every exit/disposal path; later commits should be checked for stale run state, surface-generation early return, cancellation-race and notification behavior. The tests use mocked bridge responses; real backend cancellation behavior still depends on CI/integration coverage.
- **Tests / validation:** Adds multiple DOM tests covering the specific scenarios; no test result after this commit is present in commits #1–32. The log records run #285 on #29: generated bindings, frontend tests/build, browser, static/vulnerability, race, Android, Linux and Windows passed; WebKit, Darwin and iOS were cancelled, and the overall workflow was failure due to those cancellations.
- **Follow-up:** Verify #32 with the next CI-triggering code commit; inspect activeURLImportRun cleanup and lifecycle in later commits.


## Commit #33 — CI #286 progress and browser-drop research

- **SHA:** [a1c7c0fcd0aec444bde52a846dd93b1752fe9bb4](https://github.com/silicon-valley-mafia/TDrive/commit/a1c7c0fcd0aec444bde52a846dd93b1752fe9bb4)
- **Message:** U1: record CI 285 and browser drop research [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:11:01 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records CI run 48088166739 (#286) on commit #32: generated bindings, frontend tests/build (including Go tests/vet and URL-cancel regressions), browser contracts, static/vulnerability, race, Android, Linux and Windows passed; Darwin, iOS and WebKit were still queued. Adds proposal research and source inspection of pinned Wails beta.22. Windows WebView2 non-file drops appear able to reach DOM handlers; macOS WKWebView's native overlay accepts filename pasteboard types only; Linux GTK3 may consume text/uri-list before WebKit DOM dispatch. Confirms U1/U2 still lack browser File/Blob, URL-only drop classification and clipboard-file intake at this point.
- **Root cause / motivation:** Record the #32 validation snapshot and investigate cross-platform drop behavior using exact Wails source rather than assumptions.
- **Status:** **Evidence/research only; no product code changed.** U1 per-item cancellation is supported by the completed tests. The overall #286 workflow remained incomplete at this progress snapshot.
- **Classification:** CI evidence; platform research; documentation.
- **Pros:** Separates typed-URL support from outstanding browser-originated payload support and gives concrete manual tests for all desktop platforms.
- **Cons / risks:** Source inspection cannot prove actual browser payload delivery; macOS/Linux require real manual testing. Queued jobs are not passes.
- **Tests / validation:** The final CI matrix is recorded by #34. No tests ran in this documentation session.
- **Follow-up:** #34 records final results and U1/U2 gaps; U3 remains open.

## Commit #34 — finalize CI #286 and identify remaining gaps

- **SHA:** [a3ea238141d5ac5a7d5d5c02ee0446f234a618dc](https://github.com/silicon-valley-mafia/TDrive/commit/a3ea238141d5ac5a7d5d5c02ee0446f234a618dc)
- **Message:** U1: record CI 285 and remaining bug-hunt findings [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:16:45 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records final run #286: generated bindings, frontend tests/build (typecheck, lint, Vitest, production build, Go tests/vet), browser, static/vulnerability, race, Android, Linux and Windows passed; Darwin, iOS and WebKit were cancelled; Windows Store package was conditionally skipped. Corrects the earlier #285/#286 counts to eight passed jobs, not nine/seven. Bug-hunt findings: there is no 1 GiB cache reserve; aggregate 8 GiB batch budget is absent (serial execution already keeps active concurrency low); no test proves a failed first URL does not block the next; error-summary interpolation uses literal interpolation text inside a single-quoted string, rather than named translation placeholders.
- **Root cause / motivation:** Complete the CI snapshot and compare actual implementation to U1/U2 requirements.
- **Status:** **Evidence and bug findings only; no source fix.** Overall run #286 was failure because three platform jobs were cancelled; Darwin/iOS/WebKit remain unverified.
- **Classification:** CI evidence; bug-hunt documentation; UX defect discovery.
- **Pros:** Corrects earlier status-count errors and identifies concrete storage-safety and partial-result issues.
- **Cons / risks:** A per-file cap alone can still exhaust the cache; the notification's literal placeholders mislead users; batch continuation lacks targeted regression coverage.
- **Tests / validation:** The CI outcomes are reported in the source log; no test files changed in this commit.
- **Follow-up:** #36 adds reserve checks, operation mapping, partial-result copy and tests; #37 hardens the reserve against concurrent disk use.

## Commit #35 — temporary CI push hold

- **SHA:** [25fc17437ef90d755e525b3401e3034517f536b2](https://github.com/silicon-valley-mafia/TDrive/commit/25fc17437ef90d755e525b3401e3034517f536b2)
- **Message:** review: F7 hold CI pushes until 17:45 UTC (shared macOS runners) [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-08 15:17:38 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds reviewer directive F7: until 17:45 UTC (23:15 IST), commit code and review changes with CI suppressed; no reruns/dispatches; afterward push the accumulated batch in one unsuppressed commit so it triggers a single CI run and settles F6's outstanding macOS/iOS checks.
- **Root cause / motivation:** Shared macOS runner capacity and a release/handover dependency, not a TDrive product defect.
- **Status:** **Process decision only; no product issue fixed.** The hold is lifted in #40.
- **Classification:** Review/process; CI scheduling.
- **Pros:** Coordinates scarce macOS runners and avoids multiple partial CI runs.
- **Cons / risks:** Defers verification; a single batch can make failure isolation harder.
- **Tests / validation:** No runtime changes; the commit explicitly suppresses CI.
- **Follow-up:** #36–#39 are committed during the hold; #40 records its early lift.

## Commit #36 — preserve 1 GiB cache headroom and fix partial-result UX

- **SHA:** [2a352974503d5cbb161a25667d8f1cb1c9b3d966](https://github.com/silicon-valley-mafia/TDrive/commit/2a352974503d5cbb161a25667d8f1cb1c9b3d966)
- **Message:** U1: preserve cache headroom and report partial imports [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:25:05 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go; new url_download_space_other.go, url_download_space_unix.go and url_download_space_windows.go; backend/services/file/url_download_test.go; frontend/src/modules/transfers.dom.test.ts; frontend/src/modules/transfers.ts; internal/app/operation.go and operation_test.go.
- **Code changes:** Introduces a 1 GiB minimum-free-cache reserve. Unix-like systems query unix.Statfs; Windows uses GetDiskFreeSpaceEx; unsupported platforms fail closed. Downloader preflights free space before staging, rejects known Content-Length beyond the free-space budget and caps unknown-length streams based on initially available bytes. Adds injectable free-space lookup. Maps the insufficient-storage domain error to the stable insufficient_storage operation code. Fixes partial-import notification to use named {failed}/{total} translation parameters. Adds backend tests for known-size rejection, unknown-length cap/cleanup, allowed download with reserve, unavailable free-space API and operation-code mapping; adds UI test where the first URL fails, second continues and user sees “1 of 2”.
- **Root cause / motivation:** #34 found the per-file 2 GB cap could exhaust the cache and the partial-failure summary showed literal placeholders.
- **Status:** **Source fixes introduced; verification pending.** The initial one-time free-space sample has a race fixed by #37. CI was deliberately suppressed under F7.
- **Classification:** Bug fix; storage safety; platform support; UX/localization fix; regression tests.
- **Pros:** Preserves at least 1 GiB by policy, fails closed on unsupported platforms and reports partial batch outcomes correctly.
- **Cons / risks:** A one-time free-space calculation can become stale if another process writes during download; no 8 GiB aggregate batch cap is introduced. Per-platform build validity still needs CI.
- **Tests / validation:** Adds free-space and partial-result tests. Source log says Go 1.26.11 is required but local Go was 1.23.2 and dependencies/toolchain were unavailable; no local Go pass is claimed. F7 suppresses CI.
- **Follow-up:** #37 refreshes free space before each write.

## Commit #37 — recheck cache headroom during streaming

- **SHA:** [220758b2acf434f33385149d205c6ba579a2c842](https://github.com/silicon-valley-mafia/TDrive/commit/220758b2acf434f33385149d205c6ba579a2c842)
- **Message:** U1: recheck cache headroom while streaming [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:34:42 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go; backend/services/file/url_download_space_unix.go; backend/services/file/url_download_test.go.
- **Code changes:** Removes reliance on the initial free-space-derived stream budget. Before each bounded 128 KiB write, re-queries free space and verifies the chunk leaves the 1 GiB reserve. Keeps the initial Content-Length preflight. Unix helper rejects non-positive statfs block size before unsigned conversion. Tests simulate disk capacity shrinking between writes, assert the stream stops before the original budget is consumed, and verify partial stage cleanup both when reserve is exceeded and when the free-space query fails midstream.
- **Root cause / motivation:** #36's single initial statfs result could become stale if another process consumed disk space during a long download.
- **Status:** **Race-hardening fix added; CI verification pending.**
- **Classification:** Bug fix; resource/race hardening; test expansion.
- **Pros:** Makes the free-space reserve a continuously checked constraint at each write boundary and verifies cleanup on midstream failure.
- **Cons / risks:** Adds a statfs/API call per chunk. The check and subsequent write are not an atomic filesystem reservation, so a concurrent process can still allocate between them; actual write errors and deferred cleanup remain necessary.
- **Tests / validation:** Deterministic free-space mock decreases available capacity over successive checks; new midstream error test verifies partial stage removal. No local Go tests due version mismatch/toolchain download limitation; F7 still active.
- **Follow-up:** Validate Unix and Windows build tags/API in the next CI run after #40 lifts the hold.

## Commit #38 — drain active transfers before logout/shutdown

- **SHA:** [c964aaa54dc93ef45e4dd639f090293a4729dea3](https://github.com/silicon-valley-mafia/TDrive/commit/c964aaa54dc93ef45e4dd639f090293a4729dea3)
- **Message:** U1: drain transfers before logout [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:52:51 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/app.go; internal/app/logout.go; internal/app/transfer_state.go; internal/app/transfer_state_test.go.
- **Code changes:** Adds a bounded 55-second drain mechanism. Transfer state tracks every in-flight transfer generation (including cancelled predecessors still unwinding), a completion channel for each run, a stopping/admission gate and once-only finish. While stopping, ordinary starts return an already-canceled context and exclusive starts return errTransferStopping. stopAndWait closes admission, cancels every tracked generation and waits for completion. Logout drains transfers before account/cache cleanup, keeps the gate closed after success and reopens it if cleanup fails. ServiceShutdown drains before engine teardown. Upload/import entry points check context before side effects.
- **Root cause / motivation:** Full logout removes cache temp directories, including URL-import staging, while an app-level URL fetch/upload could still be using the source. Engine shutdown could likewise race deferred staging/database cleanup. Waiting only for the active slot would miss a replaced transfer still unwinding.
- **Status:** **Major lifecycle fix added, but concurrent-drain race remained.** A concurrent ServiceShutdown could call stopAndWait while Logout owned the gate; this version returned errTransferStopping immediately and ServiceShutdown ignored it, allowing engine close before the first drain finished. #39 repairs that.
- **Classification:** Bug fix; lifecycle/concurrency hardening; tests.
- **Pros:** Prevents logout cache cleanup from deleting an active upload source, drains all generations and rejects new work until cleanup finishes.
- **Cons / risks:** Timeout/gate ownership is subtle. Concurrent callers are not yet correctly joined in this version; #39 is needed before considering it fixed.
- **Tests / validation:** Adds tests for cancellation/draining of superseded and active transfers, gate rejection and timeout reopening. Source log explicitly says no local Go run: required Go 1.26.11 vs available 1.23.2; toolchain/modules could not be downloaded. CI hold still active.
- **Follow-up:** #39 makes concurrent shutdown join the existing drain.

## Commit #39 — join an already-running transfer drain

- **SHA:** [64e1831d78d8a8c02c1ced4250211af306fa56c1](https://github.com/silicon-valley-mafia/TDrive/commit/64e1831d78d8a8c02c1ced4250211af306fa56c1)
- **Message:** U1: join an existing transfer drain [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 15:57:03 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/transfer_state.go; internal/app/transfer_state_test.go.
- **Code changes:** Changes stopAndWait to loop when another caller owns the stopping gate. The second caller snapshots/cancels tracked runs and waits for their completion, then rechecks the gate. If the first drain is still owner and no runs remain, it returns errTransferStopping only after waiting; if the first drain timed out and reopened admission, the second caller loops and takes ownership to drain any later starts. The original owner alone receives the resume callback. Adds TestStopAndWaitJoinsAnExistingDrain and extends the gate test to ensure resumeUpload is also rejected while stopping.
- **Root cause / motivation:** #38's ServiceShutdown ignores errTransferStopping, but the first stopAndWait implementation returned it immediately to concurrent callers. Window close could race logout cleanup and Engine.Close.
- **Status:** **Concurrency defect fixed in source; validation pending.**
- **Classification:** Bug fix; lifecycle/concurrency; regression tests.
- **Pros:** Ensures concurrent shutdown waits for the tracked transfers to finish and handles first-drain timeout/reopen races.
- **Cons / risks:** Lock/gate loop is complex; requires race detector and shutdown-order tests. Only gate owner may resume admission.
- **Tests / validation:** New concurrent-drain test checks the second caller does not return before the active run finishes; resumeUpload gate assertion added. No local Go run; F7 active.
- **Follow-up:** #40 lifts the hold so the held batch can receive CI.

## Commit #40 — lift F7 CI hold

- **SHA:** [72b07a033a94930a451d8166da0b3d63c25aeaed](https://github.com/silicon-valley-mafia/TDrive/commit/72b07a033a94930a451d8166da0b3d63c25aeaed)
- **Message:** review: F7 hold lifted [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-08 16:00:16 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Replaces the hold-until-17:45 directive with “hold lifted 16:10 UTC”, noting the github-mcp release merged. Instructs the owner to push the accumulated suppressed code batch as one unsuppressed commit, which should also settle F6's missing Darwin/iOS results. Thereafter code commits require CI and review-only bookkeeping may use [skip ci].
- **Root cause / motivation:** Runner/release constraint ended earlier than planned.
- **Status:** **Process gate lifted; no product code changed or validated by this commit.**
- **Classification:** Review/process; CI coordination.
- **Pros:** Restores normal CI cadence and identifies the next validation objective.
- **Cons / risks:** The instruction is not a test result; the held implementation remains unverified until a subsequent workflow completes.
- **Tests / validation:** No runtime change. Next unsuppressed code commit must verify the combined #36–#39 batch and pending platform jobs.
- **Follow-up:** Continue from commit #41 and locate the first CI-triggering commit plus its exact results.


## Commit #41 — fence detached URL imports and classify download errors

- **SHA:** [a7eab7ed8187833df182ce49b4576d6f1a6f8508](https://github.com/silicon-valley-mafia/TDrive/commit/a7eab7ed8187833df182ce49b4576d6f1a6f8508)
- **Message:** U1: fence detached imports and classify download errors
- **Author/date:** Deepesh J — 2026-12-08 16:11:47 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and url_download_test.go; frontend/src/modules/transfers.dom.test.ts and transfers.ts; internal/app/operation.go and operation_test.go.
- **Code changes:** Adds dashboard-teardown handling for a running URL batch. ActiveURLImportRun now preserves a transfer ID and cancelRequested state; teardown requests app-level CancelUpload once. Queue admission and transfer recovery are blocked while the detached URL call unwinds. On stale-run completion, its aggregate transfer is marked canceled, upload direction/batch state is cleared and the refreshed queue is woken. Adds a DOM test that tears down, reactivates, proves recovery remains fenced and checks the next URL waits for the old bridge promise. Downloader classifies HTTP 404/410 as ErrURLDownloadNotFound and HTTP 413 as too large. Operation mapping now classifies URL timeout, blocked address, not-found and too-large with stable codes (deadline_exceeded, permission_denied, not_found, file_too_large). Windows filename sanitizer adds COM¹–COM³ and LPT¹–LPT³ device aliases with tests.
- **Root cause / motivation:** Dashboard teardown can remove transfer subscriptions while the URL import promise and repeated upload ID-zero events remain alive. Without explicit fencing, old events can interfere with a newly activated dashboard and leave stale aggregate activity. Separate HTTP statuses were being reduced to generic operation_failed results; Windows superscript device aliases were not rejected by the sanitizer.
- **Status:** **Source fixes implemented; validation in progress.** The next CI run #293 was triggered by this unsuppressed code commit. Its progress is captured in #44 and #48; Darwin was cancelled and Linux remained in progress at the latest recorded snapshot, so do not call all-platform validation complete.
- **Classification:** Bug fixes; lifecycle/event isolation; error taxonomy; platform filename hardening; regression tests.
- **Pros:** Prevents detached URL work from corrupting the next dashboard session, keeps new work from racing the old bridge call, and exposes actionable machine-readable errors for common HTTP failures.
- **Cons / risks:** Teardown uses global CancelUpload and depends on the active URL batch retaining ownership of the single transfer slot. The new queue fencing and cleanup state must be checked for all rejection/teardown paths. Native browser drop is still not delivered by these changes.
- **Tests / validation:** Adds DOM teardown/re-entry test, downloader tests for 404/410 and 413, filename alias tests and operation-code tests. CI #293 later reports tests/frontend passed; iOS passed; macOS was cancelled and Linux still in progress at #48. No local tests run here.
- **Follow-up:** #44/#48 document CI #293; continue monitoring Linux/macOS and audit U2 progress/accounting work.

## Commit #42 — record direct proposal research and security/design deltas

- **SHA:** [4e9b7e3addf5d9ce10e98ac478b12868447472b4](https://github.com/silicon-valley-mafia/TDrive/commit/4e9b7e3addf5d9ce10e98ac478b12868447472b4)
- **Message:** D: record URL import research delta [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:20:03 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Appends a timestamp correction and a research delta sourced from three proposal files read directly at a pinned documentation commit: security/reliability, verification matrix and browser drag/drop/clipboard. Records that downloader controls largely align with the Phase 1 security design; identifies a deliberate design deviation where a sanitized remote filename remains the physical staging basename because the path-based uploader derives the outgoing name from it. Documents outstanding aggregate batch budget/backpressure and missing browser File/Blob/URL-only-drop/clipboard behavior. Rechecks exact Wails beta.22 source for WebView2, WKWebView and GTK3 behavior; Linux's native GTK3 path claims text/uri-list and converts only file URIs, potentially consuming HTTPS-only drops before DOM.
- **Root cause / motivation:** Replace assumptions and earlier incomplete research with direct reads of the requested proposal sources and exact pinned dependency source.
- **Status:** **Research/evidence only; no product code changed.** Identifies unresolved design and cross-platform behavior rather than claiming the feature is implemented.
- **Classification:** Architecture/security research; documentation; validation planning.
- **Pros:** Explicitly separates completed HTTP acquisition safeguards from still-missing browser intake; records the opaque-filename trade-off and an actionable Linux GTK concern.
- **Cons / risks:** The remote filename as physical stage name diverges from the proposal's app-generated storage-name recommendation, though it preserves uploaded display filename through the current path-based API. WebView source analysis is not a substitute for manual platform testing.
- **Tests / validation:** No code tests. The note specifies a manual matrix for Windows, macOS and Linux, including File, URI-list, HTML and unsupported payloads.
- **Follow-up:** #43 narrows the Linux interception finding and asks for a reviewer scope decision on a Wails patch versus a non-equivalent explicit paste/link gesture.

## Commit #43 — document Linux GTK3 URI-list interception and request scope decision

- **SHA:** [234885bbaa322cb4956c121a3d13c6561109a493](https://github.com/silicon-valley-mafia/TDrive/commit/234885bbaa322cb4956c121a3d13c6561109a493)
- **Message:** U3: document GTK3 URI-list interception [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:27:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a focused follow-up showing that TDrive's SetFileDropEnabled(false) only controls forwarding after Wails emits WindowFilesDropped; it does not disable GTK's native interception. Pinned Wails beta.22 GTK3 classifies any target set containing text/uri-list as a file drag, requests that MIME target and claims the drop. Its native callback converts file:// to local paths and can finish the drop even when no path was extracted. The disabled-DND path also consumes URI-list. Records reviewer decision needed: authorize a narrow Wails patch/fork preserving file drops while passing HTTP(S)/HTML payloads through, or adopt an explicit in-app paste/link gesture (which does not satisfy the original browser-drag requirement).
- **Root cause / motivation:** Test whether toggling the existing app file-drop switch could bypass the GTK native URL-only drag interception found in #42.
- **Status:** **Platform blocker documented; no fix.** The proposed app-level toggle is not a workaround for native GTK interception.
- **Classification:** Platform bug investigation; design decision request; documentation.
- **Pros:** Prevents implementing a frontend-only workaround that cannot receive the swallowed event; identifies the actual native layer and decision point.
- **Cons / risks:** Linux browser URL-only drag remains unsupported/unproven; a Wails fork may add maintenance burden and require platform-specific testing.
- **Tests / validation:** No code tests changed. Source-level control-flow analysis only; real browser/GTK drag tests remain required.
- **Follow-up:** Reviewer/owner must decide whether a Wails patch is in scope after platform reproduction; do not claim U3 browser URL-only drop is supported on Linux before this is resolved.

## Commit #44 — record CI #293 progress

- **SHA:** [636e22ea524e127075eb9a371d3e898186299797](https://github.com/silicon-valley-mafia/TDrive/commit/636e22ea524e127075eb9a371d3e898186299797)
- **Message:** U1: record CI run 292 progress [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:28:15 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a progress snapshot for workflow 48102973808 on #41. Generated bindings, browser contracts, static/vulnerability, Windows, WebKit, frontend tests/build, race and Android were successful; Linux was in progress, iOS was in progress and Darwin was queued. The prose says seven jobs completed while its bullet list enumerates eight successful jobs; the individual job matrix is more reliable than the aggregate count.
- **Root cause / motivation:** Capture first CI results from the unsuppressed #41 change and verify held U1 fixes without reruns.
- **Status:** **Evidence only; workflow incomplete.** Eight individually listed jobs are successful at this snapshot; Linux/iOS/Darwin are still pending at this point.
- **Classification:** CI evidence; documentation.
- **Pros:** Shows the first successful validation of the held code batch and preserves per-platform states.
- **Cons / risks:** The success-count sentence is internally inconsistent with its list. Queued/in-progress results are not passes; the overall workflow cannot be treated as complete.
- **Tests / validation:** Job statuses are reported from GitHub Actions in the source log. No local tests were run here.
- **Follow-up:** #48 updates iOS and Darwin outcomes; later CI record needed for Linux and macOS.

## Commit #45 — discover URL batch aggregate-progress accounting defect

- **SHA:** [e43b0d97b81fe34fc09ec125c4f3a09c9db7b0f3](https://github.com/silicon-valley-mafia/TDrive/commit/e43b0d97b81fe34fc09ec125c4f3a09cdb7b0f3)
- **Message:** U2: record batch progress accounting findings [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:31:25 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Static review of URL batch progress finds that after settling items the runner supplies file counts through fields interpreted by the transfer UI as bytes/total. Per-item download events also reuse one aggregate transfer ID and supply only the current URL's received/total, without adding prior completed bytes. The transfer view has dedicated itemsDone/itemsTotal fields, but URL batch does not populate them. Records correction: use cumulative completed bytes plus current bytes, omit total unless a true total is known, and supply item counts as item metadata. Also notes the missing backend-enforced 8 GiB aggregate intake budget; a 20-item UI cap, 2 GB per-file cap, serial downloads and 1 GiB reserve do not provide that aggregate cap.
- **Root cause / motivation:** Audit of the batch runner and transfer UI revealed a mismatch between the semantics of byte fields and file-count progress.
- **Status:** **Defect identified, not fixed by this documentation commit.**
- **Classification:** Bug-hunt documentation; progress/accounting defect analysis; resource-limit gap.
- **Pros:** Pinpoints why progress can display misleading quantities and proposes a field-correct model.
- **Cons / risks:** Users can see byte labels such as “1 B of 2 B” or non-monotonic/partial per-file byte values instead of reliable aggregate batch status. Aggregate staging volume is not bounded by a separate 8 GiB intake quota.
- **Tests / validation:** No tests added in this commit. The note specifies cases for immediate failure and differently sized sequential URLs.
- **Follow-up:** Track the progress fix, item-count metadata and aggregate backend budget separately in later U2 commits.

## Commit #46 — identify queue-overflow handling and qualify paused-admission behavior

- **SHA:** [98fec6a0b6464cc145b25c860c463131e2e19705](https://github.com/silicon-valley-mafia/TDrive/commit/98fec6a0b6464cc145b25c860c463131e2e19705)
- **Message:** U2: record queue admission and backpressure findings [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:33:04 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records two queue-boundary findings. First, the shared upload queue's admission predicate does not include uploadsPaused, while URL acquisition begins before it enters the backend Telegram upload pause gate; therefore a batch queued while paused may download before send waits. Second, upload-queue.add throws synchronously when ten batches are waiting, but URL enqueue uses a fire-and-forget promise path without a catch, potentially producing an unhandled rejection and no actionable user notice. Specifies tests for pause behavior, queue saturation, aggregate progress and aggregate budget.
- **Root cause / motivation:** Static tracing of frontend queue admission, URL-download start, backend upload pause boundary and synchronous queue overflow.
- **Status:** **Queue overflow is a concrete UX/error-handling finding; pause behavior is later qualified as a product-contract question by #47.**
- **Classification:** Bug-hunt documentation; backpressure analysis; test planning.
- **Pros:** Separates queue admission from backend upload gating and identifies an unhandled queue-full path before it creates ghost or confusing activity.
- **Cons / risks:** Without handling the queue-full throw, the user may not know the URL batch was never accepted. Treating pause as a definite bug would overreach the documented pause contract; see #47.
- **Tests / validation:** No tests added. Proposed tests cover overflow, paused queue semantics and aggregate progress.
- **Follow-up:** #47 qualifies pause semantics; queue-overflow handling and progress accounting remain explicit follow-up items.

## Commit #47 — qualify the upload-pause finding

- **SHA:** [629866da75eb6267d8a465ef5284be8e942277f8](https://github.com/silicon-valley-mafia/TDrive/commit/629866da75eb6267d8a465ef5284be8e942277f8)
- **Message:** U2: qualify upload pause boundary finding [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:34:08 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Corrects the prior U2 note: backend Pause Uploads contract pauses interactive Telegram upload starts via awaitUploadTurn, while URL acquisition is a separate pre-upload stage. Therefore, downloading/staging while sends are paused is not automatically a defect. Adds a question/test to determine intended UX: download while paused then wait to send, or keep the entire URL batch queued. Explicitly states not to broaden pause semantics until the product contract is confirmed. Queue overflow and aggregate progress findings remain concrete.
- **Root cause / motivation:** Avoid treating a pause behavior as a bug without checking the backend contract and intended user expectation.
- **Status:** **Prior pause defect allegation downgraded to unverified product-contract question; no code fix.**
- **Classification:** Review correction; scope/contract clarification; documentation.
- **Pros:** Prevents an unnecessary change to pause semantics and preserves separation between network acquisition and Telegram sending.
- **Cons / risks:** UX expectation remains unresolved; test/product-owner decision needed to make behavior explicit.
- **Tests / validation:** No code tests changed. This is a reasoning correction.
- **Follow-up:** Keep the queue-while-paused scenario as a behavior question, not a confirmed defect.

## Commit #48 — record iOS success and macOS cancellation in CI #293

- **SHA:** [510b83f540f29a5e56caec51464626eec2dd0a14](https://github.com/silicon-valley-mafia/TDrive/commit/510b83f540f29a5e56caec51464626eec2dd0a14)
- **Message:** U1: record iOS pass and macOS cancellation [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:37:11 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Updates workflow 48102973808: iOS simulator/device build completed successfully; macOS Wails build was cancelled, not passed; Linux Wails build remained in progress. Other completed jobs in the #44 list (race, browser, static/vulnerability, bindings, Windows, WebKit, tests/frontend and Android) remained successful.
- **Root cause / motivation:** Preserve the changed platform statuses after the #44 progress snapshot.
- **Status:** **Evidence only.** iOS is validated for this run; Darwin/macOS remains unresolved due cancellation; Linux is still pending in this record. Do not mark U1 as fully done or all-platform green.
- **Classification:** CI evidence; documentation.
- **Pros:** Correctly distinguishes iOS success from macOS cancellation and keeps the remaining platform work visible.
- **Cons / risks:** This is still not the final workflow result; Linux remained in progress. A cancelled macOS job does not validate the macOS target.
- **Tests / validation:** Source log reports eight completed successful jobs in the prior matrix plus iOS successful; macOS cancelled; Linux in progress. No local tests run here.
- **Follow-up:** Continue with #49 and later CI records to establish Linux final status and any subsequent macOS run/result.


## Commit #49 — record final CI #293 result

- **SHA:** [d3fc60224f4ff56225ec3981ce05f2bb1f988c22](https://github.com/silicon-valley-mafia/TDrive/commit/d3fc60224f4ff56225ec3981ce05f2bb1f988c22)
- **Message:** U1: record CI run 292 final results [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:39:42 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the final matrix for workflow 48102973808 on commit #41: race, browser, static/vulnerability, generated bindings, Windows, WebKit, tests/frontend (including Go tests/vet), Linux, Android and iOS passed. Darwin/macOS Wails was cancelled; Windows Store package was skipped under the draft-PR condition. Overall workflow result is failure because macOS was cancelled, with no other executed job failure.
- **Root cause / motivation:** Close out the #293 progress record after iOS and Linux completed and distinguish the remaining macOS cancellation.
- **Status:** **Most U1 checks validated, macOS remains unverified.** Do not describe CI #293 as fully green or U1 as done.
- **Classification:** CI evidence; documentation.
- **Pros:** Provides a complete per-job result and confirms Linux and iOS are successful for this run.
- **Cons / risks:** The only remaining platform job, macOS, was cancelled; it did not compile/package successfully or unsuccessfully.
- **Tests / validation:** Run #293 passed ten completed job groups (race, browser, static/vulnerability, bindings, Windows, WebKit, frontend/Go, Linux, Android, iOS); Darwin cancelled; Store skipped. No local tests in this audit.
- **Follow-up:** #50 requests a targeted requeue of only the macOS job; later security commits add another CI run.

## Commit #50 — request a targeted macOS retry

- **SHA:** [7e1647cceaf8e690447ee0bf08eec78896a53074](https://github.com/silicon-valley-mafia/TDrive/commit/7e1647cceaf8e690447ee0bf08eec78896a53074)
- **Message:** review: F6 note, macOS job re-queued on run 48102973808 [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-08 16:40:10 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds F6/F7 update stating run #293 passed all jobs that ran other than the cancelled Darwin Wails build; explicitly lists race, tests, static, bindings, browser/WebKit, Linux/Windows/Android and iOS as passing. States the reviewer re-queued only the macOS job on the same workflow run, avoiding a new commit/push.
- **Root cause / motivation:** F6 required real macOS validation; the previous cancellation was infrastructure/queue-related, not an observed code failure.
- **Status:** **Verification action requested; no product code fixed.** At this point the macOS retry has been re-queued but has no result in this commit.
- **Classification:** Review/process; CI coordination.
- **Pros:** Targets only the missing platform result instead of rerunning all successful jobs.
- **Cons / risks:** A re-queued job is not a pass until it completes; shared runner capacity could still cancel or delay it.
- **Tests / validation:** References #293 results and re-queue action. Does not provide a completed macOS job result.
- **Follow-up:** Later run records must explicitly state whether Darwin completed.

## Commit #51 — identify Azure WireServer as an SSRF target

- **SHA:** [cb175db3cf943961001c8db6e179ae29c38bbac1](https://github.com/silicon-valley-mafia/TDrive/commit/cb175db3cf943961001c8db6e179ae29c38bbac1)
- **Message:** U1: record Azure WireServer SSRF address [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:45:09 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Documents a source-level SSRF review finding: downloader policy checks global-unicast/private/link-local and several IANA blocks, but permits 168.63.129.16 because Go classifies it as global unicast and it is absent from the manual deny list. The note identifies it as Azure WireServer/platform virtual IP used for VM-agent, DNS, DHCP and health-probe services, and notes that an Azure-hosted TDrive instance could reach it using a literal IP or a resolving hostname. Requires adding the /32 deny, policy test and dial-time resolver regression.
- **Root cause / motivation:** Threat-model review found a cloud-platform service address outside ordinary RFC1918/link-local blocks.
- **Status:** **Security defect identified; not fixed by this documentation commit.** #53 adds the deny.
- **Classification:** Security bug-hunt; SSRF threat-model documentation.
- **Pros:** Extends the SSRF model beyond conventional private IP ranges to cloud-infrastructure control-plane endpoints.
- **Cons / risks:** Until fixed, an instance running inside Azure may be able to request the WireServer address; whether any additional network layer blocks it is not assumed.
- **Tests / validation:** No tests changed. The note cites Microsoft documentation and specifies a dial-time rejection test.
- **Follow-up:** #53 explicitly blocks the address and adds resolver/policy tests.

## Commit #52 — identify IPv6 special-purpose and transition-address SSRF gaps

- **SHA:** [c9dd7fc734f1e4bf952efe53153c0f3f478d3a00](https://github.com/silicon-valley-mafia/TDrive/commit/c9dd7fc734f1e4bf952efe53153c0f3f478d3a00)
- **Message:** U1: record IPv6 special-purpose SSRF gaps [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 16:48:40 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a second destination-policy review against IANA IPv6 registries and Go netip classification. Finds that IsGlobalUnicast may return true for special-use IPv6 values not covered by the existing deny list, including documentation, former 6bone, SRv6 SID, discard-only, 6to4 with embedded loopback/private IPv4 and NAT64 embedding link-local metadata. It explicitly distinguishes globally reachable well-known NAT64 64:ff9b::/96 (which should not be blanket-blocked) from local-use NAT64 64:ff9b:1::/48. Proposes a 2000::/3 gate, rejection of special/reserved blocks, 6to4 rejection and embedded IPv4 policy checking for the well-known NAT64 prefix.
- **Root cause / motivation:** IsGlobalUnicast and a manually maintained prefix list alone do not guarantee that special-purpose or transition IPv6 ranges cannot tunnel to private IPv4 destinations.
- **Status:** **Security gaps identified; not fixed in this commit.** #53 implements the proposed policy.
- **Classification:** Security audit; SSRF analysis; documentation.
- **Pros:** Prevents tunnel/translation mechanisms from bypassing IPv4 address restrictions while preserving valid public NAT64 connectivity.
- **Cons / risks:** Registry policy is complex and evolves; prefix changes and Go toolchain classification should be verified against the pinned project toolchain. A too-broad NAT64 deny would break IPv6-only public downloads.
- **Tests / validation:** No tests changed here. Calls for table-driven tests covering rejected private embedded addresses and accepted public NAT64.
- **Follow-up:** #53 implements and tests IPv4/IPv6 separation and NAT64 behavior.

## Commit #53 — harden IPv4/IPv6 destination policy, Azure and NAT64 handling

- **SHA:** [75da4a2b82ded682665660d5e797974ec2bf6a1a](https://github.com/silicon-valley-mafia/TDrive/commit/75da4a2b82ded682665660d5e797974ec2bf6a1a)
- **Message:** U1: harden IPv4 and IPv6 destination policy
- **Author/date:** Deepesh J — 2026-12-08 16:59:12 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Splits the destination policy into IPv4 and IPv6 checks. Explicitly denies Azure WireServer 168.63.129.16/32. Requires native IPv6 addresses to be in 2000::/3 and rejects special/reserved ranges including 6to4 2002::/16, 2d00::/8, 2e00::/7 and 3000::/4 alongside existing documentation/protocol-assignment exclusions. Preserves well-known NAT64 64:ff9b::/96 by extracting the embedded IPv4 address and passing it through the IPv4 policy; a private/link-local/CGNAT/Azure destination is denied after translation, while a public embedded IPv4 remains allowed. Adds policy cases for Azure, private IPv4-mapped IPv6, discard-only, 6bone/documentation/SRv6, 6to4, private NAT64, local-use NAT64 and reserved blocks; adds a positive public NAT64 download test. The dial-time fake-resolver test asserts blocked addresses are rejected before dialing.
- **Root cause / motivation:** Fixes the specific Azure WireServer and IPv6 transition/special-use bypasses documented in #51/#52.
- **Status:** **Source-level SSRF policy fix implemented; validation pending at commit time.** CI run #299 later reports tests/frontend and several checks passing, while its platform jobs were still active/queued in the recorded progress snapshots.
- **Classification:** Security fix; SSRF hardening; regression tests.
- **Pros:** Closes known cloud-platform and IPv6 translation bypasses while preserving public NAT64 use. Maintains one dial-time policy gate for resolved destinations.
- **Cons / risks:** IANA registries and IPv6 address classifications require ongoing review; the source log calls for checking against pinned Go 1.26.11 because local toolchain was older. The policy is still code-based prefix maintenance, not an external live registry.
- **Tests / validation:** Expands TestPublicInternetIPPolicy and TestURLDownloaderRejectsUnsafeDNSAnswersAtDial; adds TestURLDownloaderAllowsPublicWellKnownNAT64Destination. The log states no local Go tests were run due Go 1.23.2 versus required 1.26.11; CI is the validation source.
- **Follow-up:** #54 and #56 record CI #299 progress; #55 records a separate U2 progress-reporting gap.

## Commit #54 — record CI #299 progress after SSRF hardening

- **SHA:** [9770f5447d08e5f6b0baad12ff87eee442701ee6](https://github.com/silicon-valley-mafia/TDrive/commit/9770f5447d08e5f6b0baad12ff87eee442701ee6)
- **Message:** U1: record CI 298 progress [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:08:41 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records workflow 48112722782 on #53. Android, generated bindings, static/vulnerability, race and frontend/Go tests passed. Browser contracts, Linux and Windows were in progress; Darwin, WebKit and iOS queued. No failures were present in that snapshot.
- **Root cause / motivation:** Capture validation status after the IPv4/IPv6 policy code push.
- **Status:** **CI evidence only; workflow incomplete.** It does not establish all platforms or full U1 completion.
- **Classification:** CI evidence; documentation.
- **Pros:** Shows key Go tests/race/static jobs already successful after SSRF policy changes.
- **Cons / risks:** In-progress and queued jobs are not successful results. A later job can still fail or be cancelled.
- **Tests / validation:** Job state is from GitHub Actions. No local tests in this audit.
- **Follow-up:** #56 updates completed/in-progress platform jobs; later final matrix must settle Darwin, WebKit and iOS.

## Commit #55 — identify aggregate upload progress gap during Telegram send

- **SHA:** [0f0a75d1ab59e7e89e7d03754ca14e9d4676fb51](https://github.com/silicon-valley-mafia/TDrive/commit/0f0a75d1ab59e7e89e7d03754ca14e9d4676fb51)
- **Message:** U2: record aggregate upload progress gap [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:13:11 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds another transfer-progress finding. URL-specific aggregate progress is updated from url_import_progress only during HTTP acquisition. Once the backend begins Telegram upload, generic upload_progress updates the current Activity file then returns early when ActiveURLImportRun exists; it does not update the aggregate bell row. Therefore the aggregate progress bar can stall near the end of the download phase while the actual Telegram send continues. Requires a two-stage aggregate-progress model with monotonic completed bytes/item counts plus upload-stage percentage, and a regression that emits final download progress followed by partial/100% upload progress before resolving the bridge.
- **Root cause / motivation:** The U2 progress audit (#45) examined only acquisition bytes and item-count metadata; this commit follows the event flow into Telegram upload and finds the second phase is missing from aggregate updates.
- **Status:** **Defect identified; not fixed by this commit.** #55 is a review-log finding only.
- **Classification:** Bug-hunt documentation; UX/progress correctness.
- **Pros:** Extends the investigation across both HTTP download and Telegram upload stages rather than declaring aggregate progress fixed after the first stage.
- **Cons / risks:** Users may see a stalled overall progress bar despite active upload; simply adding two percentages risks regressing or double-counting progress unless the model tracks phase and item weights.
- **Tests / validation:** No tests changed. Specifies a regression for the active second URL with download completion then upload progress events.
- **Follow-up:** Audit later U2 implementation commits for separate cumulative byte/item counts and monotonic progress across both stages.

## Commit #56 — update CI #299 platform progress

- **SHA:** [7b673e34b76790eb8d96128d6acbae0e197b5935](https://github.com/silicon-valley-mafia/TDrive/commit/7b673e34b76790eb8d96128d6acbae0e197b5935)
- **Message:** U1: record CI 298 platform progress [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:24:06 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Updates workflow 48112722782: browser contracts, Android, generated bindings, static/vulnerability, race, Go/frontend tests, Linux and Windows completed successfully. WebKit media contracts were cancelled; Darwin Wails was still in progress; iOS was queued. The macOS job's native biometric, daemon/mount/folder-download tests, platform vet, CLI build/smoke, media runtime, cache invalidation and signing-isolation steps had passed at the time of the progress snapshot.
- **Root cause / motivation:** Preserve the changing platform matrix after the #54 snapshot.
- **Status:** **Evidence only; workflow incomplete.** WebKit is cancelled (not passed), Darwin still active and iOS queued. U1 remains open in this record.
- **Classification:** CI evidence; documentation.
- **Pros:** Provides detail on macOS checks already passed while clearly preserving final job state as in progress; records WebKit cancellation separately.
- **Cons / risks:** A progress snapshot is not a final result; iOS was still queued and WebKit cancelled. A passed macOS sub-step list does not equal a completed macOS build job.
- **Tests / validation:** GitHub Actions results as recorded by source review log. No local run here.
- **Follow-up:** Continue with #57; obtain the final Darwin/iOS/WebKit status and inspect any fixes required by the matrix.


## Commit #57 — identify missing Windows console device aliases

- **SHA:** [38375580a2329305a5127057308d4e6099f531c5](https://github.com/silicon-valley-mafia/TDrive/commit/38375580a2329305a5127057308d4e6099f531c5)
- **Message:** U1: record Windows console filename aliases [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:25:47 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a Windows filename-sanitizer finding: the current reserved-name list handles ordinary CON/PRN/AUX/NUL, COM/LPT digit names and superscript variants, but omits CONIN$ and CONOUT$. Cites Microsoft's lower-level RtlIsDosDeviceName_U list and recommends reserving both stems plus extension forms, with a Windows filesystem create test.
- **Root cause / motivation:** A follow-up Win32 filename audit found device aliases beyond the common reserved-name page.
- **Status:** **Potential Windows filesystem defect identified; no source fix in this commit.** #58 adds both aliases and a create-file test.
- **Classification:** Security/portability bug-hunt; documentation.
- **Pros:** Extends the untrusted Content-Disposition filename threat model to DOS device namespace behavior.
- **Cons / risks:** Needs Windows runner validation because path handling may differ from Unix; the cited low-level name resolver does not alone prove every file API's behavior.
- **Tests / validation:** No tests changed here; it specifies expected tests for bare and extension forms.
- **Follow-up:** #58 prefixes CONIN$/CONOUT$ and verifies actual staging-basename creation.

## Commit #58 — reserve CONIN$ and CONOUT$ and record CI #299 final result

- **SHA:** [ada9c924c2d9792b1614d2059838dc23cae6ee29](https://github.com/silicon-valley-mafia/TDrive/commit/ada9c924c2d9792b1614d2059838dc23cae6ee29)
- **Message:** U1: reserve Windows console device filenames
- **Author/date:** Deepesh J — 2026-12-08 17:33:04 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Adds CONIN$ and CONOUT$ to the reserved filename stem switch, reusing the existing underscore-prefix path. Adds tests for both bare names and extension forms, asserts expected sanitization and creates each sanitized filename with exclusive file creation. The review log also records final CI #299 for commit #53: browser, Android, Darwin/macOS Wails, generated bindings, static/vulnerability, race, Linux, frontend/Go tests and Windows passed; WebKit and iOS were cancelled; Store package skipped. The macOS Wails app build and macOS media bundle validation completed successfully.
- **Root cause / motivation:** Fixes #57's Windows device namespace gap and documents the results of CI #299 after earlier platform jobs had been pending.
- **Status:** **Filename source fix implemented; the test fixture later causes a Go syntax error.** The CI results logged here validate the earlier #53 head, not this new #58 patch. CI #299 does close the macOS job for its tested head, but WebKit/iOS are still cancelled.
- **Classification:** Bug fix; Windows portability/security hardening; tests; CI evidence.
- **Pros:** Prevents special console device aliases from being used as physical staging filenames and adds a Windows-compatible file creation test.
- **Cons / risks:** One test string literal is escaped incorrectly in the actual patch (double backslash before quotes), causing the Go test file not to parse in later CI #303/#304. The product sanitizer change itself is not implicated by that parser failure.
- **Tests / validation:** Adds TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases for bare and extension variants. No local Go result claimed. The appended CI #299 results apply to commit #53: Darwin passed, iOS and WebKit cancelled; they do not validate the #58 change.
- **Follow-up:** #59 finds a separate long-extension truncation gap; #61 fixes it, but CI #303/#304 are blocked by the malformed test literal until #64.

## Commit #59 — identify filename extension truncation bypass

- **SHA:** [de804b67b30cdb48c99be3eb0e62ee78da010c3b](https://github.com/silicon-valley-mafia/TDrive/commit/de804b67b30cdb48c99be3eb0e62ee78da010c3b)
- **Message:** U1: record filename extension length edge [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:35:31 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Documents a bug in the 180-byte sanitized filename cap. Current code truncates only the basename while retaining filepath.Ext(name). When the extension alone exceeds 180 bytes, basename becomes empty; utf8.DecodeLastRuneInString("") returns width zero, the loop exits and the overlong extension is returned.
- **Root cause / motivation:** Boundary audit of untrusted Content-Disposition names revealed the code assumed the extension would be shorter than the entire cap.
- **Status:** **Defect found; no source fix in this commit.**
- **Classification:** Bug-hunt documentation; filename validation.
- **Pros:** Identifies a concrete cap bypass with a deterministic Unicode test case.
- **Cons / risks:** An oversized single path component may fail at staging creation or behave inconsistently across filesystems/platforms.
- **Tests / validation:** No test changed here; proposes a long Unicode extension test asserting <=180 bytes and valid UTF-8.
- **Follow-up:** #61 truncates complete Unicode runes from basename and then extension until the total limit is met.

## Commit #60 — reconcile proposal requirements and pinned Wails drop behavior

- **SHA:** [8996ac2071f5c4faf72b677603aa27b748e46dc4](https://github.com/silicon-valley-mafia/TDrive/commit/8996ac2071f5c4faf72b677603aa27b748e46dc4)
- **Message:** D: record proposal research and Wails drop routing [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 17:49:32 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds direct proposal-package research and a detailed five-stage browser payload priority: native paths; real DataTransfer.files bytes; URI-list/Mozilla URL/HTML image/video source routed through URL importer; bounded data URL decode (proposal 32 MiB cap); unsupported feedback for blob-only/empty payloads. Confirms Wails beta.22 source routing: Windows WebView2 keeps non-file HTML5 drop events available in source; macOS WKWebView native overlay only registers filename pasteboard types and URL/HTML fall-through remains a question; Linux GTK3 claims text/uri-list and converts only file:// values, so HTTPS browser drags can be silently consumed. Notes TDrive's app-level native file drop forwards paths only. Asks owner/reviewer to decide whether a narrow Wails patch/fork is in scope. Also reconciles proposal scope: draft docs disagree on five phases vs Phase 6, so current reviewer directive governs; community transfer budgets/concurrency proposals are not automatically PR requirements; opaque physical filenames are recommended by proposal but current path-based uploader needs staged basename for Telegram-visible name.
- **Root cause / motivation:** Ensure the product scope and browser behavior are based on direct proposal reads and pinned Wails code rather than assumptions or draft-doc inconsistencies.
- **Status:** **Research and design delta only; no production code fixed.** Linux URL-only webpage drag remains a concrete integration blocker; macOS URL/HTML path remains unverified.
- **Classification:** Architecture/design documentation; platform research; open-decision request.
- **Pros:** Prevents scope creep into media tools, channel monitoring or separate upload scheduler; clarifies the Resolve → Acquire → Upload boundary and avoids claiming universal browser support.
- **Cons / risks:** The proposal package is explicitly draft; a Wails fork adds maintenance burden; a paste-only fallback does not satisfy original browser drag requirement. The physical staging basename remains a documented deviation from opaque app-generated names.
- **Tests / validation:** No code tests changed. Defines platform manual tests for Chrome/Edge, Chrome/Safari and Chrome/Firefox across OSes; CI #303 snapshot recorded in the same review log had test/race/static/Linux/Windows failures caused by a Go parser error in an earlier test fixture.
- **Follow-up:** Resolve browser-drop scope after manual platform verification; #61 fixes a filename-size issue; #62 identifies URL input-length limits; #64 fixes the test compile error.

## Commit #61 — enforce the 180-byte filename limit across basename and extension

- **SHA:** [742abaee4c3b9d7ca3ed5aab5ddb6822d11ba095](https://github.com/silicon-valley-mafia/TDrive/commit/742abaee4c3b9d7ca3ed5aab5ddb6822d11ba095)
- **Message:** U1: enforce URL filename byte limit
- **Author/date:** Deepesh J — 2026-12-08 17:54:50 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Changes safeURLDownloadFilename truncation to remove complete UTF-8 runes from the basename first, then from the extension if the basename is exhausted, until the combined name is <=180 bytes. Adds unicode/utf8 import and TestSafeURLDownloadFilenameCapsLongExtensions using a long multibyte extension, checking both byte limit and valid UTF-8. Also appends final CI #303 accounting: frontend/browser, Android, generated bindings, iOS succeeded; macOS and WebKit cancelled; tests/frontend, static, race, Linux and Windows failed from a syntax error in the console-alias test fixture (two backslashes before quote). Staticcheck's unrelated U1000 messages are secondary to the parser failure.
- **Root cause / motivation:** Fixes the extension-only truncation bypass from #59 and records why the recent CI run is red before another push.
- **Status:** **Filename cap fix implemented; overall CI still blocked by a separate test compile regression from #58.** The CI failures are not evidence that the truncation logic itself is wrong; compilation prevents relevant tests from running.
- **Classification:** Bug fix; input/path hardening; Unicode-safe boundary; regression test; CI evidence.
- **Pros:** Enforces total filename component byte size even with a very long extension and preserves UTF-8 validity.
- **Cons / risks:** The loop still needs careful tests for unusual filepath.Ext behavior and extension-only values, but the specific oversized extension gap is addressed. A malformed neighboring test fixture blocks validation.
- **Tests / validation:** Adds a focused Unicode extension test. CI #303: iOS/browser/Android/bindings passed; macOS/WebKit cancelled; test/frontend, static, race, Linux, Windows failed due Go parser error at url_download_test.go line 425/426. No local Go tests claimed.
- **Follow-up:** #62 logs an unbounded URL input length issue; #63 makes the syntax fix blocking; #64 corrects the malformed string literal.

## Commit #62 — identify missing URL text-length limits and record CI #304 failure

- **SHA:** [4ca537ee484410828b703cb16f9a03b2df1d912a](https://github.com/silicon-valley-mafia/TDrive/commit/4ca537ee484410828b703cb16f9a03b2df1d912a)
- **Message:** U1: record URL input length boundary [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:04:49 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Documents that backend URL downloader accepts rawURL without a byte-length cap before trim/parse; frontend parser splits the full textarea, processes every line and retains invalid strings, while the 20-valid-item cap does not bound invalid paste size or an individual huge URL. Proposes an 8 KiB per-URL cap plus aggregate text cap, rejecting early backend-side and summarizing oversized invalid input instead of retaining it. Also records CI #304 (run 48123966530) on #61: frontend/browser, Android and generated bindings passed, but Tests/frontend, race, static, Linux and Windows failed due the still-malformed console-alias test fixture; macOS/WebKit/iOS were queued in the snapshot.
- **Root cause / motivation:** Separate resource-exhaustion/input-size review after download/file byte limits were established; URL strings and invalid pasted lines are a different memory/transport boundary.
- **Status:** **URL-input length issue identified; not fixed by this commit.** The compile regression is also still present at this point and blocks CI validation.
- **Classification:** Bug-hunt documentation; input validation/security; CI evidence.
- **Pros:** Recognizes that body byte limits, item count and free-space reserve do not constrain untrusted URL text length or invalid-line retention.
- **Cons / risks:** An oversized URL can still consume frontend memory and be passed over the Wails bridge to parsing; arbitrary invalid paste can be retained for display.
- **Tests / validation:** No code tests changed. Proposed Go and Vitest tests for per-line and aggregate input caps. CI #304 results are historical status and are not a pass.
- **Follow-up:** #63 blocks further U1 changes on the Go parser error; #64 fixes that syntax issue. Later commits must be checked to see whether URL text-size caps were implemented.

## Commit #63 — reviewer marks malformed test fixture as blocking F8

- **SHA:** [d680d75084dcd554073445b82dc9c4b50a785d06](https://github.com/silicon-valley-mafia/TDrive/commit/d680d75084dcd554073445b82dc9c4b50a785d06)
- **Message:** review: F8 test file compile error [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-08 18:08:26 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds F8 blocking review note. Explains that the Go string in TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases contains two backslashes before an embedded quote; Go interprets the first pair as a literal backslash and the next quote terminates the string, causing parser errors. Requires copying the known-good literal from the existing superscript-device test, fixing it in one small code commit with CI enabled, and not doing other U1 work until tests/build pass. Also warns to read the first compile error because one syntax error cascaded into five job failures in two runs.
- **Root cause / motivation:** Repeated CI failure #303/#304 had the same source parser error; reviewer isolates and elevates it over feature work.
- **Status:** **Process review only; compile defect remains unresolved until #64.**
- **Classification:** Review/CI blocker; documentation.
- **Pros:** Correctly attributes several job failures to one syntax issue instead of treating them as multiple independent regressions; narrows the next change.
- **Cons / risks:** U1 work is paused until this test compiles; platform jobs may remain queued/cancelled but must be accurately reported.
- **Tests / validation:** No code changed; cites exact source line and required corrected form.
- **Follow-up:** #64 fixes only the malformed literal and triggers CI.

## Commit #64 — fix the Windows console-alias test string literal

- **SHA:** [281face36d9df89649678b1901d9a5d95a35bff5](https://github.com/silicon-valley-mafia/TDrive/commit/281face36d9df89649678b1901d9a5d95a35bff5)
- **Message:** U1: fix Windows console alias test literal
- **Author/date:** Deepesh J — 2026-12-08 18:10:13 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download_test.go.
- **Code changes:** Replaces the malformed Content-Disposition format string in TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases with the same valid Go escaped-quote literal used by the superscript alias test. Appends the exact correction note and states that no other U1 implementation work will begin until this CI-triggering code commit's tests/build are green.
- **Root cause / motivation:** Resolves F8 from #63 and the parser failures in CI #303/#304.
- **Status:** **Source syntax regression fixed; post-fix CI verification not yet available in this commit.**
- **Classification:** Test-only bug fix; compile/build repair.
- **Pros:** Restores valid parsing of the Go test file, allowing tests/static/race/Linux/Windows jobs to run rather than failing at package setup.
- **Cons / risks:** This corrects only the quoted string; it does not by itself prove the new console alias file creation works on Windows or validate the long-extension change. All pending CI jobs still need results.
- **Tests / validation:** No local Go tests claimed. The commit is intended to trigger CI without [skip ci]; verify the resulting workflow rather than inferring success from the one-line syntax correction.
- **Follow-up:** Inspect the next CI run for post-F8 test/frontend, race, static, Linux/Windows, iOS, macOS and WebKit outcomes; then continue with commit #65.


## Commit #65 — record CI #305 progress after the F8 test-literal fix

- **SHA:** [8988ff7bea67b4d6640ed69e07de15c220a01fc8](https://github.com/silicon-valley-mafia/TDrive/commit/8988ff7bea67b4d6640ed69e07de15c220a01fc8)
- **Message:** U1: record CI 304 progress [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:26:32 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records workflow 48127010449 on #64. Go tests/vet, race, static/vulnerability, generated bindings, frontend/browser, Android and Windows passed. Linux Wails build was still in progress; macOS/WebKit queued; iOS was cancelled in the progress snapshot.
- **Root cause / motivation:** Verify the isolated syntax repair from #64 and ensure the malformed test file no longer blocks package compilation.
- **Status:** **Initial validation strongly improved, workflow not complete.** Core tests and builds pass in the snapshot, but platform jobs remain queued/cancelled/in progress.
- **Classification:** CI evidence; documentation.
- **Pros:** Demonstrates the parser fix restored test, race and static jobs, allowing prior code tests to execute.
- **Cons / risks:** The first status is a progress snapshot; do not treat Linux in progress or queued macOS/WebKit as passing. iOS cancellation is unresolved.
- **Tests / validation:** The source log lists passing tests/vet, race, static, bindings, frontend, browser, Android and Windows; Linux was active. No local tests run here.
- **Follow-up:** #66 and #67 provide the final test gate and correct the final platform states.

## Commit #66 — record CI #305 final test gate

- **SHA:** [485e37d2536e70d8903d195e76d07f688341ea41](https://github.com/silicon-valley-mafia/TDrive/commit/485e37d2536e70d8903d195e76d07f688341ea41)
- **Message:** U1: record CI 304 test gate results [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:28:54 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that #64 repaired the malformed Go literal and that CI #305's completed test/build checks passed: Go tests (including the console aliases and long-extension cap regression), Go vet, race, static/vulnerability, generated bindings, frontend typecheck/lint/coverage/build, browser contracts, Android, Windows Wails/installer and Linux Wails/AppImage. At this initial snapshot macOS and WebKit were still described as queued; iOS was cancelled. It explicitly asks whether iOS cancellation should be re-queued or left as an unresolved platform gate.
- **Root cause / motivation:** Document test evidence after the F8 syntax fix and close the code-related CI blocker.
- **Status:** **F8 compile defect resolved in the tested head; core code checks green.** Platform completion remains separate; the subsequent #67 corrects macOS from queued to cancelled in the final job response.
- **Classification:** CI evidence; documentation.
- **Pros:** Confirms the long-extension and Windows console alias tests actually executed after parsing was repaired.
- **Cons / risks:** The first final-gate note uses a pre-completion platform snapshot; iOS cancelled and macOS/WebKit had not all completed.
- **Tests / validation:** CI #305 test/frontend, Go tests/vet, race, static/vulnerability and builds passed; iOS cancelled; macOS/WebKit not yet complete in this entry.
- **Follow-up:** #67 corrects final job statuses; #68 introduces URL text-length bounds after the reviewer gate is clarified.

## Commit #67 — correct final CI #305 platform states

- **SHA:** [ab9177700e01b7d1c28104f6b4966d6fe6726310](https://github.com/silicon-valley-mafia/TDrive/commit/ab9177700e01b7d1c28104f6b4966d6fe6726310)
- **Message:** U1: correct CI 304 platform job states [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:30:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Corrects the pre-completion platform snapshot using the final workflow job response: macOS Wails was cancelled, iOS was cancelled, WebKit remained queued; Linux/AppImage passed. Repeats the other core passes and asks the reviewer whether macOS/iOS cancellations can remain unresolved while U1 proceeds.
- **Root cause / motivation:** The previous #66 status reflected an earlier job snapshot, not the final job state; this commit preserves the precise end-state.
- **Status:** **CI bookkeeping correction only; no source behavior changed.** Code-related tests/builds are green; macOS/iOS are cancelled, WebKit queued, not passes.
- **Classification:** CI evidence correction; documentation.
- **Pros:** Prevents a false statement that macOS remained queued and keeps cancelled jobs distinct from successful jobs.
- **Cons / risks:** Platform confidence is still incomplete. The workflow has no executed code-job failures, but platform cancellations leave gaps.
- **Tests / validation:** Final #305 state: tests/frontend, race, static, bindings, browser, Android, Linux and Windows pass; macOS/iOS cancelled; WebKit queued; Store skipped.
- **Follow-up:** #68 begins URL-text resource bounds; keep platform cancellations in the summary until a later successful run.

## Commit #68 — bound individual URL input and aggregate pasted text

- **SHA:** [2442fc367d8671dae2edb80e7be7f7bdf67ce170](https://github.com/silicon-valley-mafia/TDrive/commit/2442fc367d8671dae2edb80e7be7f7bdf67ce170)
- **Message:** U1: bound URL input size
- **Author/date:** Deepesh J — 2026-12-08 18:36:47 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and url_download_test.go; frontend/src/modules/url-import-model.ts and url-import-model.test.ts; frontend/src/ui/modals/UrlImportModal.svelte.
- **Code changes:** Adds an 8 KiB raw URL byte limit in Go, checked before trim or URL parsing, returning ErrURLDownloadInvalid for oversized input. Adds matching 8 KiB per-line UTF-8 limit in the frontend and an aggregate textarea byte limit calculated as 20 × (8 KiB + newline). Replaces unbounded split-based parsing with a line-boundary scan, retains at most 20 invalid diagnostics, counts/skips overlong lines while preserving valid siblings and rejects an oversized aggregate before parsing. Modal disables submission when the whole payload exceeds the cap and displays translated messages for aggregate overflow and oversized lines. Tests cover exact per-URL boundary, aggregate overflow, large invalid-line diagnostic count and backend rejection before network access.
- **Root cause / motivation:** #62 found arbitrary URL strings reached url.Parse through the Wails bridge, and the frontend could split/retain an arbitrarily large pasted value or invalid lines even though accepted URLs were capped at 20.
- **Status:** **Input-boundary fix implemented; verified by the next CI run #307's core test/frontend checks.** Mac/iOS/WebKit were still queued in that run.
- **Classification:** Security/input-validation fix; resource bounds; frontend UX; regression tests.
- **Pros:** Bounds bridge input, parser work, temporary line-array allocation and invalid diagnostic retention; UTF-8 byte counts correctly handle multibyte content; valid lines can survive alongside oversized siblings.
- **Cons / risks:** The frontend and Go limits must remain synchronized. Aggregate input cap is sized from 20 maximum-length URLs plus separators; if item count/URL limit changes, update both definitions and tests. The URL-text cap does not substitute for aggregate downloaded-byte budget.
- **Tests / validation:** Adds Go TestURLDownloaderRejectsOversizedURLInput and Vitest per-line/aggregate/invalid-diagnostic tests. CI #307 later reports Tests/frontend and Go tests/vet passed, along with race/static/bindings/browser and Linux/Windows/Android. No local tests are claimed here.
- **Follow-up:** #69 documents the exact branch baseline and outstanding U2/U3 requirements; #70 records #307 check results.

## Commit #69 — re-establish PR base, current architecture and remaining gaps

- **SHA:** [b2b742cd85f026bfd794145bbaa3693071571112](https://github.com/silicon-valley-mafia/TDrive/commit/b2b742cd85f026bfd794145bbaa3693071571112)
- **Message:** D: record branch baseline and URL import design [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:53:50 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a broad baseline/design note at PR base d1f8b257 and product head 2442fc36, correcting earlier research snapshot references. Confirms the existing uploader, failure classifier and upload queue remain unchanged; identifies URL-specific additions in downloader, frontend model/modal, Wails API bridge and transfer orchestration. Maps full UI hooks, queue, native path-drop flow, Resolve → Acquire → Upload path, app-private 0700 directory/0600 stage, cleanup on error/logout/crash, and transfer drain. Records 8 KiB URL and aggregate paste limits, 2 GB per-file cap, 1 GiB cache reserve, 20-item cap, one active acquisition and ten waiting batches. Reiterates that no DataTransfer File/Blob or URL/HTML browser payload bridge exists. Explicitly lists remaining U2 defects (aggregate progress field semantics and upload stage, no backend 8 GiB aggregate quota, queue-full UX) and U3 work (browser payloads, bounded staging, Wails platform decision). Notes the physical staged basename still uses sanitized remote filename rather than opaque app-generated leaf because path-based uploader takes its display name from the path. Records strings requiring localization.
- **Root cause / motivation:** The long PR series had multiple research snapshots and code changes; this commit reanchors the architecture against actual PR base and current head instead of relying on older upstream snapshot fc01ebf3.
- **Status:** **Documentation/baseline only; no code issue fixed.** It is a valuable audit snapshot but its outstanding items must be checked against later commits because subsequent fixes may resolve them.
- **Classification:** Architecture documentation; repository baseline; design reconciliation.
- **Pros:** Clarifies which subsystems truly changed and which existing upload primitives were reused, establishes lifecycle/ownership and limits, and distinguishes current functionality from proposed browser intake.
- **Cons / risks:** A large append-only note can become stale immediately as later commits change U2/U3; use it as a dated baseline, not timeless current state. Some design differences (opaque filename) require explicit decision.
- **Tests / validation:** No code/test changes. It records CI #307 checkpoint on #68: tests/frontend, Go test/vet, race, browser, static, bindings, Linux/Windows/Android passed; macOS/iOS/WebKit remained queued.
- **Follow-up:** #70 records the CI checkpoint; #71 implements aggregate progress; #72 corrects the batch-status regression expectation.

## Commit #70 — record CI #307 results after URL input bounds

- **SHA:** [c83a08b52cc0088827fab020352dfdc5162e2580](https://github.com/silicon-valley-mafia/TDrive/commit/c83a08b52cc0088827fab020352dfdc5162e2580)
- **Message:** D: record CI 306 results [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 18:55:53 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records workflow 48132353506 on #68: Tests/frontend (including Go tests/vet, frontend typecheck/lint/coverage/build), generated bindings, race, static/vulnerability, browser contracts, Linux, Windows and Android passed. Darwin, iOS and WebKit remained queued. No executed job failed; no manual rerun/dispatch.
- **Root cause / motivation:** Preserve test status for URL-input-boundary changes and clearly distinguish platform jobs not yet run.
- **Status:** **Core U1 input-boundary validation passed; cross-platform matrix incomplete.** Queued jobs are not counted as passes.
- **Classification:** CI evidence; documentation.
- **Pros:** Confirms the new Go and Vitest boundary tests along with static/race/build checks passed.
- **Cons / risks:** macOS/iOS/WebKit remain unknown. No final all-platform-green claim is justified.
- **Tests / validation:** CI #307 completed core jobs successful; platform jobs queued. No local tests run here.
- **Follow-up:** #71 is the next code change; inspect its CI and ensure aggregate progress remains correct through cancellation/failure.

## Commit #71 — implement cumulative byte and two-stage URL batch progress

- **SHA:** [70aa401533331b80fd0b3d0983788fc0ef9777db](https://github.com/silicon-valley-mafia/TDrive/commit/70aa401533331b80fd0b3d0983788fc0ef9777db)
- **Message:** U2: report cumulative URL batch progress
- **Author/date:** Deepesh J — 2026-12-08 19:00:17 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.ts; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds itemsDone/itemsTotal, completedBytes, activeBytes and itemProgress to ActiveURLImportRun. New updateURLImportAggregateProgress publishes the aggregate Activity progress as settled item count plus current item's fractional progress, stores cumulative acquired bytes separately and does not set total when no actual batch byte total is known. Each item assigns first 0–50% to HTTP acquisition and 50–100% to Telegram upload; upload-start advances to the second half, upload-progress advances through it, and completion/accepted/error settles the active item. Failed/canceled rows are settled once. Removes previous misuse of done+failures as byte counts and current-file Content-Length as whole-batch total. Adds DOM tests for immediate failure before any progress (detail should say “1 of 2 files”, not bytes), cumulative bytes for different file sizes and aggregate progress continuing during the second file's Telegram send.
- **Root cause / motivation:** Fixes concrete U2 findings #45 and #55: file counts masqueraded as bytes, downloads did not aggregate across items, and the overall bell progress stalled after acquisition when Telegram upload began.
- **Status:** **Source implementation and regression coverage added; post-change CI evidence not included in this commit.** #72 further corrects one test's expected Activity outcome.
- **Classification:** Bug fix; progress/observability improvement; regression tests.
- **Pros:** Separates count and byte dimensions, reports cumulative acquired bytes, advances batch UI through both transfer stages and keeps progress monotonic by allocating per-item halves.
- **Cons / risks:** The 50/50 stage weighting is a UI convention rather than a byte-weighted estimate; it can be inaccurate for small downloads with very large Telegram sends or unknown download totals, though it preserves a monotonic aggregate. Cumulative bytes represent acquired local bytes, not Telegram network bytes; this distinction should be clear in UX. Event order and cancellation settlement need tests.
- **Tests / validation:** Adds two DOM regressions, one checks count-vs-byte detail after early failure and one emits download then upload events and checks progress increases. Commit log says no local run and expects next CI.
- **Follow-up:** #72 corrects the partial-failure test to expect failed overall Activity while preserving successful per-file status. Later CI must run these regressions.

## Commit #72 — correct expected activity status after partial failure

- **SHA:** [01e8d9fdec6fa213090c9f0f3abbb4bda544e202](https://github.com/silicon-valley-mafia/TDrive/commit/01e8d9fdec6fa213090c9f0f3abbb4bda544e202)
- **Message:** U2: assert per-item result after partial failure [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:12:24 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts only.
- **Code changes:** Updates the immediate-failure/cumulative-progress test added in #71. Instead of waiting for the overall Activity status to be done when the second file completes, it waits for file 2 to be done and then asserts overall Activity is failed, with per-file states [failed, done] and aggregate progress 100% with itemsDone/itemsTotal = 2.
- **Root cause / motivation:** The previous assertion incorrectly equated successful completion of the queue loop with an all-success batch. A batch that has one failed item and one successful item should finish processing but remain failed overall.
- **Status:** **Test expectation corrected; production code unchanged.**
- **Classification:** Test correction; partial-failure regression coverage.
- **Pros:** Verifies per-item outcome and aggregate completion independently; prevents false green Activity status when one URL failed.
- **Cons / risks:** The test asserts current product semantics that Activity status failed if any item fails. Future UX changes must consciously preserve or update that behavior.
- **Tests / validation:** Test-only edit; no test run result in this commit.
- **Follow-up:** The next CI run must validate #71 progress behavior and #72's partial-failure expectation.


## Commit #73 — handle a full waiting URL-import queue

- **SHA:** [5b200c7da1ecddd0eacdd415e9054da2149cd198](https://github.com/silicon-valley-mafia/TDrive/commit/5b200c7da1ecddd0eacdd415e9054da2149cd198)
- **Message:** U2: handle full waiting URL queue [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:16:00 UTC
- **Files:** frontend/src/modules/transfers.ts; frontend/src/modules/upload-queue.ts and upload-queue.test.ts; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Introduces typed `UploadQueueFullError` at the existing cap of ten waiting batches. `createUploadQueue.add` throws this type before adding an Activity, preserving the invariant that rejected work does not create a phantom row. The URL-import submission path catches this error and shows a warning (“Upload queue is full” / “Finish or remove a waiting batch before adding another”); unexpected errors get a separate error notice, and a stale destination/surface is ignored. Adds a queue unit test asserting the typed error and no extra Activity, plus a DOM test that holds one batch active, adds ten waiting batches, verifies the next attempt warns without an extra Activity/backend call, then releases the first and verifies the eleven accepted batches drain.
- **Root cause / motivation:** #46 found that `queue.add` throws synchronously at the ten-waiting-batch cap while the URL submission caller did not catch it. The detached async selection path could therefore reject without user feedback.
- **Status:** **Source-level queue-overflow handling implemented; CI validation pending at this commit.** #74 later records CI #308 for other changes, not this #73 commit. The later #309/#310 runs test the subsequent aggregate-budget path and are blocked by generated-binding/mocks, not direct queue logic.
- **Classification:** Bug fix; UX/backpressure handling; tests.
- **Pros:** Makes capacity rejection visible, preserves accepted queue contents and avoids phantom Activity entries or unhandled promise rejections.
- **Cons / risks:** The warning is only as accurate as the queue's definition of “waiting”; it should continue to exclude the currently running batch. The new strings need translation catalog entries. Unexpected queue errors remain visible as a generic error rather than silently disappearing.
- **Tests / validation:** Adds a full-queue mounted regression and typed queue assertion. No post-#73 passing test result is isolated in the reviewed evidence yet.
- **Follow-up:** #74 records the CI/test failure from #71; #80 records the later CI failures from the API changes and localization strings.

## Commit #74 — record CI #308 and U2 queue overflow work

- **SHA:** [1eab75a2bec6a2b61327d57d28e0c158d019fc91](https://github.com/silicon-valley-mafia/TDrive/commit/1eab75a2bec6a2b61327d57d28e0c158d019fc91)
- **Message:** D: record CI 307 and U2 queue handling [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:18:38 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records CI run 48136980777 (#308) on #71 head. Tests/frontend failed one assertion: 2,452 tests passed and one failed because the new aggregate-progress test expected an overall Activity state of done after the second URL succeeded, despite the first URL having failed. Typecheck and lint passed, but the failing test stopped later build/Go stages. Generated bindings, race, static/vulnerability, browser, Linux, Windows and Android passed; Darwin, iOS and WebKit were queued. The log also records #73's typed queue-capacity error, visible warning, no phantom Activity and associated test; these are documented as implementation changes, not as CI-verified by #308.
- **Root cause / motivation:** Preserve the actual #308 check matrix and make the failing assertion actionable rather than treating partial batch success as total success.
- **Status:** **CI evidence only; no product behavior changed.** The failed assertion is corrected in #72's test-only patch (already present by the time this record was committed); no passing run for that correction is claimed here. Platform jobs queued are not passes.
- **Classification:** CI evidence; review log; test diagnosis.
- **Pros:** Identifies one incorrect expected outcome rather than misclassifying valid partial-failure behavior as production failure.
- **Cons / risks:** The main test job stopped before its downstream Go/test build steps, so this run does not validate those stages. Several platform results remain unknown.
- **Tests / validation:** Run #308: 2,452 passed / 1 failed; the one failed assertion is the overall status after one failed and one successful URL. Other completed jobs listed above passed.
- **Follow-up:** A future CI run must verify #72's updated expected per-file and aggregate Activity states, plus the queue-capacity regression.

## Commit #75 — enforce a backend-owned 8 GiB cumulative URL-batch acquisition budget

- **SHA:** [8a9f1f5b763c5adfe70f331ca37193e161bd1f1f](https://github.com/silicon-valley-mafia/TDrive/commit/8a9f1f5b763c5adfe70f331ca37193e161bd1f1)
- **Message:** U2: enforce cumulative URL batch byte budget
- **Author/date:** Deepesh J — 2026-12-08 19:23:44 UTC
- **Files:** backend/services/file/url_download.go and url_download_test.go; frontend/src/api/files.ts; frontend/src/modules/transfers.ts and transfers.dom.test.ts; internal/app/app.go; new internal/app/url_import_budget.go and url_import_budget_test.go.
- **Code changes:** Adds `URLDownloader.ConsumeBytes`, invoked for each downloaded body chunk after the per-file cap check but before staging write; a rejected charge aborts and the partial stage is cleaned. Adds an App-owned `urlImportBatchBudget` with an 8 GiB cumulative cap, random 16-byte/32-hex opaque batch token, one active batch, and a 24-hour idle expiration for abandoned tokens. `BeginURLImportBatch` issues the token, `EndURLImportBatch` releases it, and each `ImportURLToDriveFS` call must carry the token. Backend `acquire` holds its mutex across that URL's acquisition and upload, calculates remaining bytes, supplies the consume callback and a release function. The downloader's MaxBytes is reduced to remaining quota where smaller than its normal 2 GB cap; over-quota errors map to the batch-limit domain error. Frontend API exposes begin/end calls and sends the token on every URL request; batch orchestration begins once and releases in finally. Tests cover cumulative 7 GiB + 1 GiB accounting, over-budget rejection, expired-token invalidation, overlap rejection, token shape, charge-before-write and partial-stage cleanup.
- **Root cause / motivation:** #34/#45/#69 found that twenty items × 2 GB each and serial downloads still permit a single user batch to consume far more than the proposed aggregate 8 GiB intake budget. Per-file limits and the 1 GiB free-space reserve are independent controls; neither caps cumulative staged bytes per batch.
- **Status:** **Backend-enforced cumulative budget implemented in source; the immediate CI validation was blocked by binding and test-mock integration gaps.** #80 records #309/#310 failed at frontend coverage/generated bindings, and #77–#79 apply the generated export and mock updates. No CI pass for the complete #75–#79 state is present as of commit #80.
- **Classification:** New backend resource-control feature; security/resource-boundary improvement; frontend/API integration; tests.
- **Pros:** Moves enforcement to the backend, so direct bridge callers cannot bypass a frontend-only sum. Charges each chunk before writing, removes partial data on quota denial, uses an unguessable short-lived batch capability, serializes account updates under a mutex and limits aggregate acquisition to 8 GiB.
- **Cons / risks:** The mutex remains held across download and Telegram upload for each item, intentionally serializing backend batch use but making the lock lifetime long; all completion/error/cancel paths must release it. The frontend must always call End in finally. A batch token is one active backend lease per App, so two URL batches cannot acquire concurrently. The 24-hour expiration is an idle-token safeguard, not a general request timeout. The budget counts downloaded bytes before staging, not post-decompression/archive-expanded bytes or Telegram retransmission traffic; it is not a general storage quota. The current error string needs localization. A separate ordering issue exists in the frontend finally: waking the next queued batch before ending the backend token can make the next Begin collide with the still-active lease; #76 fixes it.
- **Tests / validation:** Go unit tests in url_import_budget_test.go verify 8 GiB math, over-limit rejection, overlap refusal and expiry; downloader regression verifies the callback rejects before writing and no stage remains. Frontend test changes ensure token lifecycle. CI #309/#310 do not establish these Go tests because frontend coverage/bindings failed before the main job reached later test steps. No local Go tests run here.
- **Follow-up:** #76 orders lease release before queue wake; #77 adds generator output; #78/#79 align all frontend test mocks; #80 records those CI failures and the CI-budget deviation.

## Commit #76 — release the backend URL-batch lease before waking the next queued batch

- **SHA:** [56db9ae56007f265e5ca7ba7b1ada224249df4df](https://github.com/silicon-valley-mafia/TDrive/commit/56db9ae56007f265e5ca7ba7b1ada224249df4df)
- **Message:** U2: release URL batch lease before waking queue
- **Author/date:** Deepesh J — 2026-12-08 19:25:06 UTC
- **Files:** backend/services/file/url_download.go; frontend/src/api/files.ts; frontend/src/modules/transfers.ts; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Moves the `ConsumeBytes` comment to the field it documents (no behavior effect). Refines Begin/End binding type aliases to use generated cancellable promise return types. In URL batch `finally`, it no longer wakes the session queue immediately when the transfer surface is being torn down; it records that a wake is needed, calls and awaits `endURLImportBatch(batchID)`, then wakes the queue. Updates the teardown regression so the first batch's End occurs before the second batch's Begin and each batch gets its own opaque token.
- **Root cause / motivation:** #75 introduced a single active backend batch token. If the frontend wakes the next queued batch before its prior End call completes, the next Begin can see the still-active token and fail with `errURLImportBatchActive`, even though the previous URL work has ended.
- **Status:** **Queue/lease ordering race fixed in source; later validation not yet available by #80.** CI #310 still fails on missing generated exports/mocks; #77–#79 address those integration gaps.
- **Classification:** Bug fix; lifecycle/order-of-operations correction; regression test.
- **Pros:** Ensures the backend token is released before another queued batch attempts to acquire it; preserves one-batch-at-a-time backend invariant through teardown.
- **Cons / risks:** The queue now depends on End completing before wake; End failure produces a visible error but the next queue still needs an intentional policy. Ensure End executes on every early return/failure after Begin. Type changes depend on the generated bridge shape.
- **Tests / validation:** Test asserts first End invocation precedes second Begin and that both leases begin/end. CI #310 reports frontend coverage failed while the test still expected one lease; #79 corrects the stale expectation. No pass claimed.
- **Follow-up:** #77 updates generated bindings; #79 corrects the test to expect two tokens and asserts ordering.

## Commit #77 — apply generated Wails bindings for batch-budget API

- **SHA:** [56660ab3efdd8a93675a2e85daf5f107c2dc2e40](https://github.com/silicon-valley-mafia/TDrive/commit/56660ab3efdd8a93675a2e85daf5f107c2dc2e40)
- **Message:** U2: sync generated bindings from CI job 147745271445 [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:27:53 UTC
- **Files:** frontend/bindings/TDrive/internal/app/app.ts only.
- **Code changes:** Adds generated `BeginURLImportBatch(): $CancellablePromise<string>` (Wails method ID 3982248209), `EndURLImportBatch(batchID): $CancellablePromise<void>` (method ID 933438785), and updates generated `ImportURLToDriveFS` to accept/pass the fifth `batchID` argument while retaining method ID 1051156902. These are generator-emitted API bindings, not handwritten backend functions.
- **Root cause / motivation:** CI #309/#310 generated-bindings check found that the App methods/signature changed in Go and the handwritten API wrapper, but the committed generated TypeScript binding was still stale.
- **Status:** **Generated binding synchronized to recorded generator output; post-sync freshness validation not available by #80.** The generated-bindings jobs failed before this change, so this commit is intended to repair that check.
- **Classification:** Generated code; build/bridge integration fix.
- **Pros:** Restores frontend bridge visibility for the new budget begin/end methods and updated ImportURLToDriveFS argument list using exact Wails IDs from the CI generator.
- **Cons / risks:** Any future App method signature or export change must keep generated binding output synchronized; generated IDs must not be invented or manually drifted.
- **Tests / validation:** Source review log says the diff is verbatim from CI generator job 147745271445. No later passing generated-bindings result is included by #80.
- **Follow-up:** #78/#79 update Vitest mock factories for the additional exports; a later CI run must verify both generated binding freshness and frontend test coverage.

## Commit #78 — add URL-batch API exports to four frontend test mocks

- **SHA:** [ed10ece1d299542e042282440401fc2c7b74429c](https://github.com/silicon-valley-mafia/TDrive/commit/ed10ece1d299542e042282440401fc2c7b74429c)
- **Message:** U2: add URL lease exports to API test mocks [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:34:21 UTC
- **Files:** frontend/src/api.media.test.ts; frontend/src/main.dom.test.ts; frontend/src/modules/modals/delete.dom.test.ts; frontend/src/modules/transfers.android-folder.dom.test.ts.
- **Code changes:** Adds `BeginURLImportBatch: vi.fn()` and `EndURLImportBatch: vi.fn()` to four mocked Wails App modules: API media, app bootstrap, delete modal and Android folder-transfer tests. No product code changes.
- **Root cause / motivation:** The new API wrapper imports both generated exports at module initialization. Strict Vitest mock factories that do not provide those names fail module/mock coverage even if that test does not call URL import.
- **Status:** **Four test fixtures updated; remaining mocks still needed.** #79 adds the other three affected fixtures.
- **Classification:** Test maintenance; mock/build integration.
- **Pros:** Keeps test mocks structurally aligned with the generated App binding API and prevents unrelated tests failing at import time.
- **Cons / risks:** Stubs are no-op and do not validate real budget semantics; every mock factory used by modules importing the API wrapper must stay in sync when Wails exports change.
- **Tests / validation:** No tests run in this commit. CI #310 specifically lists eight test files with missing exports; #79 completes the affected set.
- **Follow-up:** #79 updates three more test files and fixes the teardown test lease count.

## Commit #79 — complete URL-batch exports in remaining frontend mocks and fix lease-count expectation

- **SHA:** [cf082379d272a404da41497500336932036b9e35](https://github.com/silicon-valley-mafia/TDrive/commit/cf082379d272a404da41497500336932036b9e35)
- **Message:** U2: cover URL leases in remaining frontend mocks [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:34:57 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts; frontend/src/modules/transfers.download-destination.dom.test.ts; frontend/src/modules/transfers.download.dom.test.ts; frontend/src/modules/updates.dom.test.ts.
- **Code changes:** Adds Begin/End URL-import batch no-op exports to the download-destination, download and update test App-binding mocks. Changes the teardown test's expected Begin/End call count from one to two and asserts that the first End call occurs before the second Begin invocation. The same test already expects the second URL import to use the second token. It also leaves a duplicated pair of exact call-count assertions in the test (a harmless redundancy, but maintainability cleanup opportunity).
- **Root cause / motivation:** CI #310 found missing exports in several additional module mocks and exposed that the teardown test's old single-token expectation no longer matched the correct per-batch lease lifecycle after #76.
- **Status:** **Known Vitest mock/expectation issues corrected in source; verification pending.** No CI pass after #79 is captured in #80.
- **Classification:** Test maintenance; regression-test correction; generated-API integration.
- **Pros:** Completes mock API shape coverage and protects End-before-next-Begin ordering so the single backend budget lease can be reused safely.
- **Cons / risks:** No-op mock functions do not exercise backend lease behavior; duplicated assertions are unnecessary noise. Still requires a subsequent test run.
- **Tests / validation:** Test-only changes; not run locally in this session. CI #310's failures motivated them; no later green run is documented by #80.
- **Follow-up:** #80 records the exact two CI failures and the CI-budget deviation; next verification must run all affected mocks, generated binding freshness and Go budget tests.

## Commit #80 — record CI #309/#310 failures, binding/mock repair plan and CI-budget deviation

- **SHA:** [57edbd7aaf362acb6f96d49e8bc9e4434f8d5255](https://github.com/silicon-valley-mafia/TDrive/commit/57edbd7aaf362acb6f96d49e8bc9e4434f8d5255)
- **Message:** D: record CI 308/309 and U2 mock corrections [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:36:38 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records CI #309 (48141561129) on #75: Tests/frontend failed at coverage due missing generated/ mock API shape; Generated bindings failed because generated app.ts did not yet contain Begin/End and updated import signature. Browser, Linux, Windows, Android and static passed; race was in progress, Darwin/iOS/WebKit queued. Records CI #310 (48141833731) on #76: coverage still failed across eight test files because factories lacked Begin/End; teardown regression still expected one lease although the queued second batch correctly acquired a second lease. Typecheck/lint passed; Generated bindings failed stale diff; race, browser, Linux, Windows, Android, static passed; Darwin/iOS/WebKit queued. Notes #77 applies exact generator output (IDs 3982248209/933438785 and updated import signature) and #78/#79 update the affected mocks and order expectation. Also records a CI-budget mistake: #75 lacked [skip ci] and unexpectedly triggered #309; #76 was the fourth code commit since #308 and triggered #310, exceeding the one-run budget. #77–#79 were suppressed; no rerun or dispatch was made.
- **Root cause / motivation:** Preserve the actual failed run details and explain why the new backend API could not yet be verified: frontend mocks and generated bindings lagged the Go/TS API change. Also maintain an honest record of the CI scheduling mistake.
- **Status:** **Documentation/evidence only; no product issue fixed by this commit.** CI #309/#310 do not show the 8 GiB logic failing; they stopped at front-end coverage/generated binding integration. The fixes #77–#79 are committed but not yet CI-verified as of this checkpoint.
- **Classification:** CI evidence; integration diagnosis; process/CI-budget correction.
- **Pros:** Clearly separates product behavior from test/build integration blockers, preserves job-level outcomes and prevents false claims of success; transparently documents the CI-budget deviation.
- **Cons / risks:** Core batch-budget Go tests are not proven by these workflows because the main test job stopped before later stages. Three platform jobs remained queued in both snapshots; no all-platform result. The missed CI suppression consumed an extra workflow run.
- **Tests / validation:** #309: browser/Linux/Windows/Android/static pass, generated bindings and frontend coverage fail, race in progress, macOS/iOS/WebKit queued. #310: race/browser/Linux/Windows/Android/static pass, generated bindings and frontend coverage fail, Darwin/iOS/WebKit queued. No local test runs. #77–79 are not validated by a later run in this batch.
- **Follow-up:** Next code-triggered CI run must verify #77–#79 (generated binding + test mocks), execute the backend budget unit tests and confirm #73 queue overflow, #71 progress and #75 8 GiB quota. Then continue at #81. Keep the CI skip budget aligned with reviewer directives.



## Commit #81 — revalidate U2 resource controls and document U3 platform constraints

- **SHA:** [04d61526eb9fe4d58f6bc53a8cbda383c28819d3](https://github.com/silicon-valley-mafia/TDrive/commit/04d61526eb9fe4d58f6bc53a8cbda383c28819d3)
- **Message:** D: record U2 research delta and Wails drop delivery [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:43:41 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Re-reads the security/reliability, verification-matrix and browser intake proposals, and rechecks source at #80. Records that U2 now has 20 distinct inputs, 8 GiB backend batch accounting, 2 GB per-response cap, 1 GiB free-space reserve, one active queue worker, ten waiting batches and queue-full feedback. Confirms sequential item handling and that ambiguous bridge failures remain outcome_unknown/non-retryable. Reasserts HTTP non-2xx and HTML/XHTML landing-page rejection. Documents that physical staging still uses the sanitized remote name at this head and why. Rechecks pinned Wails beta.22: Linux GTK3 `text/uri-list` path is claimed and local `file://` conversion is the only native output, so HTTPS URI-list can be consumed before WebKit; Windows WebView2 `AllowExternalDrop` cannot be disabled without also breaking internal HTML5 DnD; macOS has filename-only overlay and URL/HTML behavior remains unverified.
- **Root cause / motivation:** Establish a fresh U2/U3 architecture baseline after the new aggregate controls, and revisit the original browser-drop requirement against the exact pinned Wails source.
- **Status:** **Research/baseline only; no production fix.** It is a timestamped checkpoint at commit #80; subsequent #82 changes the staging-name design and #85–#87 implement some U3 payload handling.
- **Classification:** Architecture/security research; platform investigation; documentation.
- **Pros:** Shows the effective limit layers and separates HTTP acquisition coverage from remaining browser payload limitations; identifies the actual Linux GTK3 interception mechanism rather than proposing an ineffective app flag.
- **Cons / risks:** This is already superseded in part by subsequent commits: #82 separates physical staging and display names, and #85–#87 add URL/data URI parsing and import paths. Linux/macOS cross-platform drag delivery remains unverified. The note's status must not be reused as the current implementation state without applying later commits.
- **Tests / validation:** No code changed. It calls for real Windows Chrome/Firefox, macOS Safari/Chrome and Linux GTK3 Chrome/Firefox tests, including URI-list, HTML, local-file and unsupported blob payloads.
- **Follow-up:** #82 resolves the physical staging-name deviation; #85–#88 implement payload classification, URL routing and bounded data URI decode. Platform delivery and actual File/Blob byte intake still need further audit.

## Commit #82 — separate private staging basename from Telegram display filename

- **SHA:** [9ec5fb9830e6f9d3da392e1a2fa3c9950662dd28](https://github.com/silicon-valley-mafia/TDrive/commit/9ec5fb9830e6f9d3da392e1a2fa3c9950662dd28)
- **Message:** U2: separate URL staging names from upload display names
- **Author/date:** Deepesh J — 2026-12-08 19:48:58 UTC
- **Files:** backend/services/file/upload.go; upload_failures.go and upload_failures_test.go; upload_single.go; url_download.go and url_download_test.go; internal/app/app.go.
- **Code changes:** Downloader now creates a random `payload-*` file inside its private staging directory rather than naming the physical file after the remote resource. The trusted display name is carried separately through a new `UploadWithFailuresNamed` API and `uploadOptions.fileNames`; upload processing validates that display-name count matches file-path count, sanitizes names using `safeURLImportDisplayName`, and passes each name to `uploadSingleWithObserverNamed`. Upload failure observer labels, log messages, failure classification and projection metadata now use that logical name rather than `filepath.Base(stagingPath)`. The existing upload API remains source-compatible by delegating to the named variant with no override. Adds success/failure tests that prove a random staging leaf still produces the expected Telegram/projection name and that failure records retain the display name.
- **Root cause / motivation:** #42/#60/#69/#81 recorded a security/design deviation: proposal required app-generated opaque local staging names while keeping remote filename only as upload metadata. Initial path-based upload code derived Telegram's display filename from the physical local path. This commit changes the upload service contract narrowly so the two concerns can be separated.
- **Status:** **Design deviation corrected in source; immediate CI #311 exposed a missing fmt import in the new validation helper.** The new feature's compile failure is not a behavioral failure in the name-separation logic; #83 adds the missing import. Later CI is required to verify both backend and frontend integration.
- **Classification:** Security/privacy improvement; uploader API enhancement; refactor; regression tests.
- **Pros:** Remote untrusted name no longer becomes a physical cache filename; random staging leaf reduces path/name exposure and collision assumptions; user-visible Telegram filename, thumbnail/projection metadata and failure labels remain preserved. Existing callers keep their behavior.
- **Cons / risks:** Adds a second upload API and parallel named helper; fileNames must remain aligned to filePaths and sanitized consistently. The `uploadOptions.fileNames` optional slice introduces extra internal API state. Any new uploader caller that uses opaque staging paths must supply the intended display name or get `payload-*` as its visible name.
- **Tests / validation:** Adds `TestUploadWithFailuresNamedKeepsDisplayNameSeparateFromStagingPath` and `TestUploadWithFailuresNamedReportsTheDisplayNameOnFailure`, plus a URL downloader assertion that physical basename starts with `payload-`. CI #311 ran against this commit and failed Linux/Windows/Android library compile due `undefined: fmt` at upload_failures.go:60; tests/frontend and race/static/browser jobs were in progress and macOS/iOS/WebKit queued. No local test pass is claimed.
- **Follow-up:** #83 fixes the missing import; #84 records the exact CI #311 state. Audit uploader failure paths and any caller supplying named staging files.

## Commit #83 — fix missing fmt import in named upload validation

- **SHA:** [6a7aeba83f65b408bdd9c06776089b9a4f9a2845](https://github.com/silicon-valley-mafia/TDrive/commit/6a7aeba83f65b408bdd9c06776089b9a4f9a2845)
- **Message:** U2: import fmt for named upload validation [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:51:29 UTC
- **Files:** backend/services/file/upload_failures.go only.
- **Code changes:** Adds `fmt` to the standard-library import block because `UploadWithFailuresNamed` introduced in #82 uses `fmt.Errorf` to identify the invalid item index when a display name sanitizes to empty.
- **Root cause / motivation:** CI #311 reported a compile error at `upload_failures.go:60:11: undefined: fmt` for Linux, Windows and Android library builds.
- **Status:** **Compile defect fixed in source; not validated by #311 because that run was already pinned to #82.** A later CI run is needed.
- **Classification:** Compile/build bug fix.
- **Pros:** Minimal one-import correction restores compilation of the new named upload API.
- **Cons / risks:** No runtime logic change; does not validate the named upload success/failure semantics or platform-specific build matrix.
- **Tests / validation:** No test changes. #311 remains a failure for the exact old head. This corrective commit is marked [skip ci] under the stated CI budget.
- **Follow-up:** #84 records CI #311; #89 or later CI should confirm the import repair and named-uploader tests.

## Commit #84 — record named staging design and CI #311 status

- **SHA:** [ffd18449e6e811127e84fe5d11e7154bfb4a65cd](https://github.com/silicon-valley-mafia/TDrive/commit/ffd18449e6e811127e84fe5d11e7154bfb4a65cd)
- **Message:** D: record generated staging name and CI 310 [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:53:19 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that #82 now uses generated `payload-*` staging leaves while passing a sanitized logical display name through `UploadWithFailuresNamed`, preserving Telegram metadata/projection/failure name. Records CI #311 run 48146528652 on exact #82 SHA: generated bindings passed; Linux/Windows/Android Go-library build failed solely on undefined fmt at upload_failures.go:60; tests/frontend was in progress at coverage stage after typecheck/lint and several media/package checks passed; race/static/browser in progress; macOS/iOS/WebKit queued. Notes #83 imports fmt and is a separate CI-suppressed code commit, so it cannot change the immutable checked-out #311 head.
- **Root cause / motivation:** Preserve a precise validation snapshot and distinguish the production change from its one-line compile integration defect.
- **Status:** **Evidence/documentation only; no code fixed.** #83 fixes the compile issue in the source tree, but #311 itself remains failed for #82 and provides no result for #83.
- **Classification:** CI evidence; architecture decision record.
- **Pros:** Confirms generated bindings were unaffected and isolates the compile blocker to one missing standard-library import; establishes that opaque staging has replaced the earlier design deviation.
- **Cons / risks:** Other jobs remained pending, so #82's tests and overall portability were still unverified; queued jobs must not be treated as passes.
- **Tests / validation:** CI #311: generated bindings PASS; Linux/Windows/Android compile FAILED on missing fmt; tests/frontend, race, static/vulnerability and browser in progress; macOS/iOS/WebKit queued.
- **Follow-up:** Verify #83 in a later run, then continue U3 payload work and platform evidence.

## Commit #85 — classify browser drag/paste payloads

- **SHA:** [35c340e22ea1bf2701e0beadb19a3187af6613e7](https://github.com/silicon-valley-mafia/TDrive/commit/35c340e22ea1bf2701e0beadb19a3187af6613e7)
- **Message:** U3: classify browser drop payloads [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 19:57:53 UTC
- **Files:** new frontend/src/modules/drop-payload.ts and drop-payload.test.ts.
- **Code changes:** Introduces a discriminated-union classifier: `files`, `urls`, `data-uri` or `unsupported` (`blob`/`empty`). It prefers actual `DataTransfer.files`; otherwise checks URI list, Firefox `text/x-moz-url`, HTML image/video sources (`img[src]`, `video[src]`, `video source[src]`) and plain text in that order. URL candidates must be absolute HTTP(S), have a host and contain no embedded username/password; URI-list comments are ignored; duplicate URL strings are removed; HTML is parsed via DOMParser; image/video data URIs are recognized but other data media types are ignored; blob-only payloads are reported as unsupported. A safe getter catches browsers that throw while reading formats.
- **Root cause / motivation:** Implements the first stage of U3 research from #21/#42/#60: browser data arrives in different formats and should be classified before deciding whether to use the URL importer, data decoder or an actionable unsupported response.
- **Status:** **Classifier and unit tests added; no end-to-end routing in this commit.** The discriminant for `files` is present, but later #86/#87 handlers route URLs and data URIs; actual File[] byte intake is not wired by these commits and remains an open gap.
- **Classification:** New feature component; frontend parser; tests.
- **Pros:** Explicit precedence and typed outcomes; guards credentials/non-HTTP schemes; preserves multiple HTTP links; separates unsupported blob references from empty/no-op payloads; tests cover URI-list, Firefox, HTML, data URI and invalid cases.
- **Cons / risks:** `DataTransfer.files` objects are only returned by the classifier; no uploader path consumes their bytes in #85–#88. HTML parsing supports only explicit img/video src elements, not CSS backgrounds, canvas/blob fetching or arbitrary DOM types. Browser APIs may expose different payloads depending on OS/WebView; classifier tests cannot prove native delivery. Duplicate filtering is exact-string based at this stage; canonicalization still occurs in URL list parser.
- **Tests / validation:** Adds seven unit tests for files precedence, multi-URL URI lists, Firefox payload, HTML media sources, data-URI type filtering, URL rejection and blob/empty outcomes. [skip ci], no pass claim.
- **Follow-up:** #86 connects URL payloads and clipboard paste to queue; #87 adds data URI staging; platform-level delivery remains open.

## Commit #86 — route browser URL drops and HTML/URI-list paste into the existing import queue

- **SHA:** [7e5990314f64120c2425a5f2f0c61fbf340fa048](https://github.com/silicon-valley-mafia/TDrive/commit/7e5990314f64120c2425a5f2f0c61fbf340fa048)
- **Message:** U3: route browser URL drops through import queue [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 20:00:10 UTC
- **Files:** frontend/src/modules/drop-overlay.ts; drop-overlay.dom.test.ts; transfers.ts.
- **Code changes:** Adds global drop and paste handlers while preserving the existing overlay. Drop/paste is accepted only over `#file-list`, and not inside input/textarea/select/contenteditable controls; it also requires an active channel and a real folder view. URL candidates are parsed with the existing bounded URL-import model (20-item limit, validation/dedup and text cap), destination/encryption are captured, and valid items are put into the same upload queue/Activity as manually entered URLs. It provides actionable warning for blob-only drops and reports skipped/invalid/oversized links. Extracts `enqueueURLImportItems` so modal-based and browser-originated imports share Activity, queue-full behavior, destination check and serial upload. Adds DOM tests for dropping URL lists only on file list, overlay title, HTML image/video paste and blob warning.
- **Root cause / motivation:** #85 introduced a pure classifier but no user path consumed its `urls` result. This commit wires browser-originated URL payloads and paste into the existing uploader rather than inventing a second upload path.
- **Status:** **URL and supported HTML paste paths implemented in frontend; data URI is explicitly still unsupported here and is addressed in #87.** Browser native delivery on Linux/macOS is not proven; the GTK3 interceptor problem from #43/#60 remains.
- **Classification:** New feature; frontend integration; UX; regression tests.
- **Pros:** Reuses all U2 queue limits, quota lease, destination handling, Activity progress/cancel and privacy rules; blocks arbitrary drops outside intended file list; handles multiple browser URLs.
- **Cons / risks:** `files` payload from #85 is not handled by `handleDropPayload`, which currently acts on URLs and unsupported/blob and data URI only; raw File/Blob byte upload remains missing. Handler depends on receiving DOM events; GTK3 may consume HTTPS uri-list first. The explicit warning for blob URLs is correct because they are origin-bound opaque references inaccessible to the Go process. Text/paste is intentionally filtered to file-list targets.
- **Tests / validation:** Adds DOM tests for off-target drop ignored, URI-list URLs imported, overlay displayed, img/video HTML paste routed and blob warning. No CI result in this commit.
- **Follow-up:** #87 adds bounded data URI decode; #88 improves plain-text detection and input-length guard. Manual cross-platform browser drop validation remains mandatory.

## Commit #87 — decode and stage bounded image/video data URLs

- **SHA:** [6ad5e07970a4c91bd8ae17a22d96d217a3c59954](https://github.com/silicon-valley-mafia/TDrive/commit/6ad5e07970a4c91bd8ae17a22d96d217a3c59954)
- **Message:** U3: decode bounded image and video data URI drops
- **Author/date:** Deepesh J — 2026-12-08 20:06:37 UTC
- **Files:** new backend/services/file/data_url_download.go and data_url_download_test.go; backend/services/file/url_download.go and url_download_test.go; frontend/src/modules/drop-overlay.ts and drop-overlay.dom.test.ts; frontend/src/modules/transfers.ts; internal/app/app.go.
- **Code changes:** Adds `URLDownloader.DownloadDataURI`, a streaming decoder for `data:` media. It accepts only image/* and video/* MIME types using mime.ParseMediaType; supports strict base64 (standard and raw) and a custom percent-decoding reader; maps a controlled set of MIME subtypes to safe extensions and generic `Dropped image.*` / `Dropped video.*` names. Decoded data is limited to 32 MiB; each bounded chunk is checked against the per-file maximum, free-space reserve and existing 8 GiB batch ConsumeBytes callback before writing to a private 0700 directory with 0600 generated `payload-*` file. Partial data is removed on error/cancellation/quota failure. App bridge dispatches `data:` inputs to DownloadDataURI and retains normal URL download path otherwise; failures use generic “Dropped image/video” display rather than logging the large raw URI. Frontend adds `importDataURLForCurrentFolder`, validates image/video media type, applies a preliminary encoded-length ceiling, captures destination and queues one item through U2. Drop/paste now routes data-URI results to this function instead of warning “not supported”. Adds tests for base64 image bytes, percent-encoded video, invalid/text HTML, malformed encodings, over-limit URI, batch budget rejection/cleanup, drop and paste routing.
- **Root cause / motivation:** The accepted U3 behavior includes browser drag/paste where the browser provides a self-contained data URL rather than an HTTP(S) URL. #85/#86 could classify but not stage/import this payload type.
- **Status:** **Image/video data-URI path implemented in code; validation and hardening follow in #88.** This handles `data:` payloads supplied to DOM, not browser File[] bytes nor blob: object URLs. No cross-platform evidence proves all browser engines deliver such data.
- **Classification:** New feature; backend decoder; frontend integration; security/resource hardening; tests.
- **Pros:** Incremental decode avoids holding the decoded 32 MiB file in one in-memory buffer; integrates with per-file cap, 1 GiB free-space reserve and 8 GiB backend batch accounting; private generated staging preserves the new opaque-name design; cleanup on failure avoids partial uploads.
- **Cons / risks:** The MIME type comes from untrusted data URI metadata and is a hint, not content sniff/format validation. 32 MiB decoded limit is separate from encoded string length and is checked while streaming; a later raw-input bound is added in #88. `data:` URI content may be large, so the bridge still receives a large string. It is not a safe mechanism for `blob:` URLs because blob storage is renderer-origin scoped. The code needs robust strict base64/percent handling and memory limits, verified by tests/CI.
- **Tests / validation:** Adds Go tests for successful stage, generated names, byte accounting, percent decode, invalid MIME/syntax, encoded over-limit, callback rejection and no residual stage; frontend DOM tests for image data URL drop and video data URL paste. No CI result for #87 in this commit.
- **Follow-up:** #88 moves a total raw-string bound into the parser before constructing the decoder and repairs malformed test expectations. Remaining U3 gap: File[] bytes and OS/WebView delivery.

## Commit #88 — cap raw data URI length and repair data-drop test assertions

- **SHA:** [9343d04104f3c77fd7f95b19cf7b51abf24882be](https://github.com/silicon-valley-mafia/TDrive/commit/9343d04104f3c77fd7f95b19cf7b51abf24882be)
- **Message:** U3: fix data URI and drag test checks [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 20:10:45 UTC
- **Files:** backend/services/file/data_url_download.go and data_url_download_test.go; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; drop-payload.test.ts.
- **Code changes:** Adds an early raw string size check in `dataURIReader`: `len(raw)` must not exceed `URLDataURIMaxBytes*3 + 512`, returning ErrURLDataURITooLarge before MIME/base64 parsing or reader creation. This closes the gap where the decoder bounded decoded bytes but could still receive an arbitrarily large encoded/percent-escaped input string. Clarifies free-space test constants with parentheses; fixes three `expect(...).toEqual(...)` parenthesis errors in `drop-payload.test.ts`; extends drop overlay logic so `text/plain` only triggers supported drag UI when the target is the file list and classifier returns a supported payload, rather than showing the overlay for arbitrary plain text. Adds a test verifying actionable plain-text data URIs show the overlay.
- **Root cause / motivation:** #87's 32 MiB decoded streaming cap did not place a hard upper bound on the raw bridge string before decoding, and the new classifier tests had unbalanced parentheses. A broad `text/plain` dragover match could show the import overlay for unrelated text.
- **Status:** **Input-boundary and test syntax fixes implemented; no later CI result in #81–#88 validates them yet.**
- **Classification:** Security/resource-boundary fix; test fix; UX filtering improvement.
- **Pros:** Prevents extremely large encoded text from being passed to the streaming decoder; fixes the test suite syntax; avoids noisy overlays for arbitrary plaintext drags while retaining valid image/video data URLs over the file list.
- **Cons / risks:** The raw cap formula allows up to about 96 MiB plus header before rejecting, which is expected for worst-case percent encoding of 32 MiB; browser/bridge still transiently carries that raw string. MIME subtype acceptance is restricted by earlier parser validation but not content-sniffed. The drag classifier only reports File[] as a payload; this commit still does not upload browser File objects.
- **Tests / validation:** Adds a DOM test for `text/plain` data URI overlay and repairs existing payload test assertions. The Go data-URI tests include malformed/oversized base64 and partial-stage cleanup. No CI pass is recorded in this commit; next CI must validate Go test syntax, decoder edge cases, frontend tests and generated binding freshness.
- **Follow-up:** Next commits must verify #82/#83 named-uploader change, #85–#88 U3 URL/data URI flows; explicitly track lack of actual `DataTransfer.files` byte upload and Linux/macOS drag delivery.

## Commit #89 — make browser drops actionable and tighten data-URI parsing

- **SHA:** [a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5](https://github.com/silicon-valley-mafia/TDrive/commit/a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5)
- **Message:** U3: accept browser drops and bound data URI parsing [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 20:16:12 UTC
- **Files:** backend/services/file/data_url_download.go; frontend/src/modules/drop-overlay.dom.test.ts; frontend/src/modules/drop-overlay.ts; internal/app/app.go.
- **Code changes:** The Go data-URI parser checks the data: prefix case-insensitively without lowercasing/copying the entire input and caps the header at 512 characters. The app bridge and frontend failure-name path also use allocation-free, case-insensitive prefix tests. The drop handler now consumes unsupported payload drops rather than allowing browser default navigation/action; blob URLs get a “save first” warning, while other unsupported values get a supported-input warning. Dragover is prevented over the file-list for non-File payloads so the browser continues dispatching the eventual drop. Tests assert default prevention and an FTP/unsupported warning.
- **Root cause / motivation:** The unsupported path could leave the browser to perform its default action, while data URI parsing had an unbounded header and unnecessary full-string lowercase copies.
- **Status:** **Targeted UX and input hardening added; CI #312 later exposes adjacent test/import defects in the #87–#89 series.** This commit has skip-CI; no pass claim.
- **Classification:** UX bug fix; resource/input hardening; allocation reduction; tests.
- **Pros:** Prevents default navigation; bounds metadata parsing; avoids a second raw-size string allocation.
- **Cons / risks:** preventDefault only helps if WebView dispatches the DOM event; it cannot bypass Linux GTK3 URI-list interception documented earlier. The header cap must stay aligned with frontend parsing. blob remains unsupported.
- **Tests / validation:** Drop-overlay DOM tests changed; no CI run for this commit.
- **Follow-up:** #90 records CI #312; #91/#92 add the browser File byte path; #94/#95 repair issues discovered in the next review.

## Commit #90 — record CI #312 failures and remaining U3 requirements

- **SHA:** [1ef159888c36c11d9c423907814d017816befd09](https://github.com/silicon-valley-mafia/TDrive/commit/1ef159888c36c11d9c423907814d017816befd09)
- **Message:** D: record CI 311 and U3 follow-ups [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 20:21:14 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records CI run 48149952237 (#312), whose immutable checked-out head was #87 (6ad5e079), not #89. Frontend coverage failed before later Go checks because three malformed expectation expressions in drop-payload.test.ts did not parse. Race, Linux/Windows/Android builds and static/vulnerability checks failed due to unused imports in data_url_download.go. Generated bindings passed. Browser contracts, WebKit, iOS/macOS and Windows Store jobs were cancelled or had not completed. The note identifies #88 as the correction for test syntax/plain-text filtering and #89 as improvements to default prevention, header bounds and allocation behavior.
- **Root cause / motivation:** Preserve the actual CI snapshot and identify the first failure causes without attributing those failures to code that was pushed after the tested SHA.
- **Status:** **CI evidence only; no product behavior changed.** Run #312 did not validate #88/#89 because it ran on #87. Later #91/#92 introduce additional code requiring a separate CI result.
- **Classification:** CI evidence; documentation; test failure diagnosis.
- **Pros:** Distinguishes the checked-out SHA from later branch changes and makes clear that queued/cancelled jobs are not green.
- **Cons / risks:** This is a time-specific matrix snapshot, not a final test result for #89 or later. Actual browser File intake did not exist at this checkpoint.
- **Tests / validation:** Run #312: generated bindings passed; frontend coverage failed on malformed test expressions; race/static and Linux/Windows/Android failed on unused imports; browser/WebKit/iOS/macOS/Store jobs were cancelled or pending. No local tests run here.
- **Follow-up:** #91 adds backend File staging; #92 adds frontend chunk transport; #93 records the next head’s blockers.

## Commit #91 — add backend-owned private staging for browser File bytes

- **SHA:** [d81d57b5a4f58aa82c6a33431e751fcfe7273faa](https://github.com/silicon-valley-mafia/TDrive/commit/d81d57b5a4f58aa82c6a33431e751fcfe7273faa)
- **Message:** U3: stage browser File bytes in private cache [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 20:22:26 UTC
- **Files:** backend/services/file/url_download.go; internal/app/app.go; new internal/app/browser_file_import.go and browser_file_import_test.go; internal/app/url_import_budget.go and url_import_budget_test.go.
- **Code changes:** Exports SafeURLImportDisplayName and CheckURLImportStagingSpace for use by the App bridge. Adds an App-owned browserFileImportStore keyed by a cryptographically random 16-byte/32-hex token. Each file gets its own tdrive-url-import-* directory (0700) and generated payload-* file (0600), while the safe user-visible name is stored separately. Each stage records batch ID, pinned channel ID, declared byte size, current offset, context, file handle and once-only transfer-finish callback. Begin validates size (at most 2 GB; data URI separately at 32 MiB), context, destination and batch token. Chunk writes require the exact next offset, strict base64, non-empty decoded bytes, a maximum 128 KiB chunk and no overrun of the declared size; current free space is checked and the chunk is charged against the backend batch budget before writing. Completion removes the stage from the registry, requires all declared bytes, fsyncs and closes the file. Abort, batch end and context cancellation close/remove partial staging and finish the transfer exactly once. App bridge methods are added for BeginBrowserFileImport, WriteBrowserFileImportChunk, ImportBrowserFileToDriveFS and AbortBrowserFileImport. EndURLImportBatch also aborts incomplete browser stages. The budget adds a shared 20-item limit for URL and File imports. Tests cover opaque names, restrictive modes, ordered writes, offsets, bytes, quota charging, invalid chunks, incomplete files, abort/cancellation cleanup, data URI cap and item count.
- **Root cause / motivation:** #85–#88 classified browser File payloads but there was no backend-controlled staging endpoint to receive the actual bytes. This commit creates a bounded bridge into the existing path-based uploader.
- **Status:** **Backend staging capability introduced; frontend bridge and generated bindings are not connected yet in this commit.** #92 wires the frontend flow; #94 later adds generated bindings. Skip-CI commit; no pass claim.
- **Classification:** New feature; backend bridge/API; security/resource enforcement; lifecycle; tests.
- **Pros:** Transfers bytes in strict ordered chunks to app-owned private staging; prevents gaps/overruns; uses unguessable tokens; reuses free-space, per-file and 8 GiB quota controls; aborts partial files on lifecycle exit; separates physical path from display name.
- **Cons / risks:** Base64 adds transport overhead. This is a multi-call transaction requiring frontend completion/abort. Failed attempts conservatively consume an item and already charged bytes for the rest of that batch. Correctness depends on the transfer-finish callback running exactly once on complete/error/abort/cancel. Declared browser size is untrusted and actual byte count must match.
- **Tests / validation:** Adds Go tests for store ordering, offset rejection, mode bits, data integrity, charge count, malformed/oversized chunks, cancellation, incomplete stage and batch item limit. No test pass claimed.
- **Follow-up:** #92 adds browser-side chunking and queue integration; #93/#94 expose missing generated bindings and mocks; #96 records no completed post-fix CI yet.

## Commit #92 — wire browser File and data-URI imports through chunked frontend staging

- **SHA:** [31373e8adbf3e5e35f6452cc8516f00535790540](https://github.com/silicon-valley-mafia/TDrive/commit/31373e8adbf3e5e35f6452cc8516f00535790540)
- **Message:** U3: wire chunked browser file intake
- **Author/date:** Deepesh J — 2026-12-08 20:56:32 UTC
- **Files:** frontend/src/api/files.ts; new frontend/src/modules/browser-file-import.ts and browser-file-import.test.ts; frontend/src/modules/drop-overlay.ts and drop-overlay.dom.test.ts; new frontend/src/modules/native-file-drop-state.ts and native-file-drop-state.test.ts; frontend/src/modules/transfers.ts; internal/app/app.go; internal/app/browser_file_import.go and tests; internal/app/url_import_budget.go and tests; .review/AGENT-LOG.md.
- **Code changes:** Adds a common browser-file chunk bridge. File.slice(offset,end).arrayBuffer() reads at most 128 KiB; each chunk is base64-encoded in bounded slices and sent with an opaque token and exact byte offset. The returned offset is checked, progress is reported, and after all bytes are staged the named uploader is called. Abort is always invoked in finally (it is harmless after successful stage consumption). Data URI parsing pre-inspects media type and decoded size; base64 chunks stay 4-character aligned, and percent-encoded content is emitted as bounded decoded byte chunks. Browser File imports are routed through a serial uploadBrowserBatch using the same queue, per-batch lease, destination/encryption capture, Activity rows, aggregate progress, cancellation, partial-failure handling and queue-full warning as URL imports. Up to 20 non-empty browser files, each at most 2 GB, are accepted; larger/extra entries are skipped with a warning; data URI imports retain the 32 MiB cap. The drop overlay now handles kind=files. For a native OS file drag it delays the browser-byte fallback by 250 ms so a matching Wails native path drop can take precedence. The native/browser duplicate matcher uses same-window coordinates within 24 px and a 1-second time window, consuming each native match once. Clipboard File payloads go directly to browser staging. Backend begin/write/import/abort lifecycle applies item count, cache headroom, byte charging, context and channel checks.
- **Root cause / motivation:** Implements the original U3 behavior for actual browser File bytes. Earlier commits could recognize that DataTransfer.files existed but could not move those bytes to app-owned staging. It also preserves Wails' more efficient native path import when both event channels report the same OS drag.
- **Status:** **End-to-end frontend/backend byte-intake path added in source, but integration and logic defects were found immediately afterwards.** Generated binding/mocks were missing and malformed base64 classification/HTML fallback required #93–#95 repairs. No passing CI result for #92.
- **Classification:** New feature; frontend/backend integration; staged transport; UX; tests; lifecycle/resource hardening.
- **Pros:** Implements real File byte intake, not only URL extraction; uses bounded 128 KiB chunks; preserves display name with opaque physical stage; reuses U2 queue/quotas; supports clipboard Files; prefers native path import when a matching event arrives.
- **Cons / risks:** Base64 adds about one-third payload overhead and requires sequential bridge round-trips. The renderer transiently holds one decoded chunk plus its encoded representation. Native-drop de-duplication depends on event coordinate/time proximity (24 px/1 s); platform coordinate differences or delayed events may duplicate or suppress imports, so real WebView/OS testing is important. File metadata is untrusted and must be checked against bytes actually written. The frontend and backend data-URI parsers must remain consistent. The 2 GB per-file, 20-item, 8 GiB batch and 32 MiB data-URI limits are separate constraints.
- **Tests / validation:** Adds Vitest bridge tests for 128 KiB chunks, offsets, progress, data URI streaming/validation and abort-on-write-error; native-drop precedence tests; drop overlay routing tests. The reviewer check in #93 reported missing generated exports/mocks, incorrect base64 error sentinel and broken no-DOM HTML src extraction. No successful post-fix run is recorded by #96.
- **Follow-up:** #93 documents defects; #94 applies generated binding and mock updates plus decoder and HTML fallback repairs; #95 fixes fallback regex escapes; #96 confirms their CI run was queued.

## Commit #93 — reviewer reports three blockers in browser import/drop integration

- **SHA:** [49af9b97b14a969fbee404a23667d94cdf2c7e64](https://github.com/silicon-valley-mafia/TDrive/commit/49af9b97b14a969fbee404a23667d94cdf2c7e64)
- **Message:** review: check 21:10 UTC [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-08 21:07:09 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds reviewer findings for run 48159580871 on #92 head 31373e8a. Three blockers: (1) four App methods (AbortBrowserFileImport, BeginBrowserFileImport, ImportBrowserFileToDriveFS and WriteBrowserFileImportChunk) are absent from generated app.ts and many test mocks; (2) malformed base64 produces a low-level decoder error rather than ErrURLDataURIInvalid, so errors.Is classification fails; (3) HTML media extraction returns unsupported/empty rather than image/video src candidates when DOMParser is unavailable. Reviewer notes static/vulnerability and Android passed before cancellation to prioritize PR #2 macOS runners; other results were incomplete.
- **Root cause / motivation:** #91/#92 App API additions were not reflected in generated bindings and all strict Vitest mocks; decoder errors had inconsistent sentinel typing; the fallback HTML parser failed to extract media URLs.
- **Status:** **Findings only; defects remained at this commit.** #94 patches the bindings, mocks, sentinel and fallback; #95 corrects the regex escaping in that fallback.
- **Classification:** Review findings; CI diagnosis; build integration; functional regression report.
- **Pros:** Isolates actionable defects and requires CI-enabled fixes; explicitly says not to weaken the base64 test to hide the error.
- **Cons / risks:** The original CI run is cancelled/incomplete; it does not validate the rest of the new browser File path. Missing mock exports create broad test failures even if tests do not invoke the new methods.
- **Tests / validation:** Run 48159580871: static/vulnerability and Android passed before reviewer cancellation; generated bindings/frontend coverage identified missing exports; Linux/Windows Go jobs failed base64 sentinel classification; frontend HTML extraction test failed. No matrix-wide pass.
- **Follow-up:** #94 and #95 implement the three repairs; #96 records the follow-up CI state.

## Commit #94 — repair generated bindings, mocks, base64 classification and HTML fallback

- **SHA:** [e74e0c09d7c85bf1f4205ccc517df46d484b7bb7](https://github.com/silicon-valley-mafia/TDrive/commit/e74e0c09d7c85bf1f4205ccc517df46d484b7bb7)
- **Message:** U3: repair browser import and drop handling
- **Author/date:** Deepesh J — 2026-12-08 21:19:50 UTC
- **Files:** backend/services/file/data_url_download.go; generated frontend/bindings/TDrive/internal/app/app.ts; frontend/src/modules/drop-payload.ts and drop-payload.test.ts; App-module mocks in api.media.test.ts, main.dom.test.ts, modals/delete.dom.test.ts, transfers.android-folder.dom.test.ts, transfers.dom.test.ts, transfers.download-destination.dom.test.ts, transfers.download.dom.test.ts and updates.dom.test.ts.
- **Code changes:** Wraps streaming base64 decode errors in ErrURLDataURIInvalid (unless already typed), allowing callers/tests to classify malformed data URLs via errors.Is. Applies four Wails-generated methods with IDs copied from CI output: AbortBrowserFileImport (1987763953), BeginBrowserFileImport (4100068756), ImportBrowserFileToDriveFS (743951975) and WriteBrowserFileImportChunk (1479333715). Adds all four no-op exports to eight Vitest App mocks. Adds a bounded no-DOM HTML source fallback: markup <=64 KiB, up to 20 media sources, each src <=8192 characters; it extracts img/video and source elements only while inside video. Adds tests for quoted/unquoted media URLs and oversized HTML.
- **Root cause / motivation:** Addresses the three #93 findings: generated bridge exports/mocks, malformed base64 sentinel classification, and HTML media source extraction without DOMParser.
- **Status:** **Binding/mock and decoder corrections added, but HTML fallback remains broken in this exact commit.** The regex literals are double-escaped, so ordinary tags/attributes do not match; #95 corrects those patterns. The new generated/mocked exports and error wrapper also lack a completed passing CI result by #96.
- **Classification:** Build/bridge integration; bug fix; bounded parser; test maintenance; generated code.
- **Pros:** Restores frontend method visibility; aligns mock contracts; gives malformed base64 consistent typed failure; bounds HTML parsing effort and retained sources.
- **Cons / risks:** The first regex fallback is defective due source escaping, despite its tests. No-op mocks validate only module shape, not runtime import behavior. Generator IDs must remain exact.
- **Tests / validation:** Adds no-DOM fallback tests, quoted/unquoted src tests and a >64 KiB markup test. Run 48163967443 was created for #94 but was not the final corrected head; no completed pass is recorded by #96.
- **Follow-up:** #95 corrects regex source escaping; #96 records that the #95 run remained queued.

## Commit #95 — correct regex literal escaping in no-DOM HTML fallback

- **SHA:** [bb18e902795f077482e41e1ff4691ae6b9e8e809](https://github.com/silicon-valley-mafia/TDrive/commit/bb18e902795f077482e41e1ff4691ae6b9e8e809)
- **Message:** U3: correct media drop fallback patterns
- **Author/date:** Deepesh J — 2026-12-08 21:20:27 UTC
- **Files:** frontend/src/modules/drop-payload.ts only.
- **Code changes:** Corrects the two regex literals introduced in #94. The tag matcher now uses actual word-boundary, slash and whitespace regex escapes rather than matching literal backslash characters; the src matcher likewise uses true whitespace/word-boundary escapes and retains quoted/unquoted src handling.
- **Root cause / motivation:** #94 had doubled backslashes inside JavaScript regex literals, so the intended fallback failed to recognize normal HTML tags and src attributes.
- **Status:** **Source-level fallback defect fixed; no completed CI validation available by #96.**
- **Classification:** Bug fix; frontend parser correction.
- **Pros:** Restores no-DOM HTML extraction for image and video source URLs while keeping the existing 64 KiB/20-source/8 KiB bounds.
- **Cons / risks:** Regex fallback is deliberately limited, not a full HTML parser. DOMParser remains preferred; cross-platform runtime behavior still needs validation.
- **Tests / validation:** No new tests; relies on #94's fallback tests. CI 48164098987 was created for this corrected head, but all 11 jobs were queued in the #96 checkpoint; no pass/fail result.
- **Follow-up:** Later commit(s) must record the finished run; do not mark the fix validated based only on run creation.

## Commit #96 — record browser-import CI repairs and queued post-fix run

- **SHA:** [3dad38775954dbf803af32c86c1331c0a314b0fc](https://github.com/silicon-valley-mafia/TDrive/commit/3dad38775954dbf803af32c86c1331c0a314b0fc)
- **Message:** U3: record browser import CI repairs [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:21:02 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a U3 CI repair note summarizing #93–#95. It records that run 48159580871 failed frontend coverage on missing Wails mock exports and HTML extraction; Linux/Windows jobs failed malformed-base64 sentinel classification; Android/static passed before cancellation. Records #94's four generated exports and eight mock updates, typed decoder error and 64 KiB/20-source/8 KiB HTML fallback; records #95's regex correction. Distinguishes run 48163967443 (for #94, not final head) from 48164098987 (for corrected #95). At 21:23 UTC all 11 jobs in the latter were queued, with no pass/fail results available.
- **Root cause / motivation:** Preserve exact CI run/head mapping after the reviewer-required repairs and avoid interpreting queueing or run creation as success.
- **Status:** **CI/documentation only; no source behavior changed.** #94/#95 are committed fixes but remain unverified by a completed follow-up CI matrix in this checkpoint.
- **Classification:** CI evidence; review handover; documentation.
- **Pros:** Identifies the SHA each workflow tested and preserves failed causes while avoiding false-green claims.
- **Cons / risks:** Latest workflow had not started/completed at the recorded snapshot. Cross-platform File drop delivery remains unproven by this CI note.
- **Tests / validation:** Run 48159580871 had frontend coverage and Linux/Windows base64 classification failures; Android/static passed before cancellation. Run 48164098987 for #95 had all 11 jobs queued; no results.
- **Follow-up:** Next commit #97 is dc87ea8d0ffc4baab66f1e9d146177e16aa31e21, “U3: record corrected drop fallback and CI state [skip ci]”. Inspect whether it updates the status of run 48164098987, then continue #98.

## Commit #97 — record corrected fallback and updated CI queue state

- **SHA:** [dc87ea8d0ffc4baab66f1e9d146177e16aa31e21](https://github.com/silicon-valley-mafia/TDrive/commit/dc87ea8d0ffc4baab66f1e9d146177e16aa31e21)
- **Message:** U3: record corrected drop fallback and CI state [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:21:20 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a source re-read at #95: the no-DOM HTML fallback now has normal JavaScript regex escapes, 64 KiB markup limit and 8 KiB src limit, and extracts only bounded image/video sources. Records generated methods and all eight mocks present. Reports that CI 48164098987 for #95 had generated-bindings job 147824155393 started, while the other ten jobs remained queued at the last inspection. Notes the current head after this docs-only commit and a reviewer GO state.
- **Root cause / motivation:** Correct the #96 queue snapshot with later runner observations and verify that the source fixes are actually present in the branch.
- **Status:** **Documentation only; no product change.** A started job is not a pass; the run still has no result in this commit.
- **Classification:** CI evidence; source verification; documentation.
- **Pros:** Preserves exact head/run correspondence and rechecks the regex fix in committed source rather than assuming #95 worked.
- **Cons / risks:** No completed workflow result. The note describes PR as draft at this historical time; later current metadata can differ.
- **Tests / validation:** Run 48164098987: generated bindings started; remaining ten jobs queued. No completed pass/fail.
- **Follow-up:** #98/#100 fix binding comment-placement problems subsequently surfaced by generated-bindings freshness checks.

## Commit #98 — remove displaced generated-binding comments

- **SHA:** [fb10da75617504e3cc60e198d60a64748e13e0e4](https://github.com/silicon-valley-mafia/TDrive/commit/fb10da75617504e3cc60e198d60a64748e13e0e4)
- **Message:** U3: restore generated binding comment placement
- **Author/date:** Deepesh J — 2026-12-08 21:24:44 UTC
- **Files:** frontend/bindings/TDrive/internal/app/app.ts only.
- **Code changes:** Removes two generated documentation comment blocks that had become detached from their intended declarations when the new browser-file methods were inserted: the comment describing BeginURLImportBatch had been left immediately before BeginBrowserFileImport, and the ImportPaths comment had been left immediately before ImportBrowserFileToDriveFS. The four new method signatures/IDs are not changed.
- **Root cause / motivation:** Generated Wails output is position-sensitive. Adding methods altered where pre-existing method comments must appear, and the generated-bindings comparison flagged the stale comment positions.
- **Status:** **Incomplete correction.** This removes the misplaced comments but does not restore them above their actual methods; CI 48164919360 subsequently still failed generated bindings for those missing comments. #100 restores both blocks in their correct positions.
- **Classification:** Generated-code correction; CI/build repair attempt.
- **Pros:** Removes misleading comments from the wrong method declarations without changing executable binding code.
- **Cons / risks:** The comments are removed rather than reattached to BeginURLImportBatch and ImportPaths, leaving generated output not yet equal to Wails output. No runtime impact, but CI freshness remains red.
- **Tests / validation:** No tests or method IDs changed. The following CI run 48164919360 reports Generated bindings failed due these two missing comments.
- **Follow-up:** #99 records the generated-binding failure; #100 restores both comment blocks and adds browser upload transfer tests.

## Commit #99 — record generated-binding comment mismatch and targeted parser smoke test

- **SHA:** [9565ed288029c50e64c1606d17f0afe6b8bf53d9](https://github.com/silicon-valley-mafia/TDrive/commit/9565ed288029c50e64c1606d17f0afe6b8bf53d9)
- **Message:** U3: record generated binding correction [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:26:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a CI/research update: generated-bindings job in run 48164098987 failed because the BeginURLImportBatch and ImportPaths method documentation comments were not next to their declarations. It records #98 as the attempted correction, notes a targeted Node regex smoke test extracted both expected image/video source URLs, and records run 48164919360 for #98: Linux Wails was in progress and the other ten jobs queued. It also preserves the earlier run 48164098987 matrix: generated bindings failed, Android passed, browser/race/Linux/Windows/static were running, iOS/macOS/WebKit queued.
- **Root cause / motivation:** Preserve the generator's exact failure reason and distinguish a targeted regex smoke test from the broader frontend suite.
- **Status:** **Documentation only; generated binding remains unresolved at this point.** #100 restores the comments.
- **Classification:** CI evidence; documentation; targeted test record.
- **Pros:** Shows that the HTML regex had a positive narrow smoke test while keeping full Vitest/CI validation separate; points directly to the missing comment blocks.
- **Cons / risks:** Node smoke test covers a single sample and cannot replace no-DOM Vitest/real WebView tests. Run 48164919360 is incomplete here.
- **Tests / validation:** Node regex smoke test reportedly extracted two links. CI 48164919360: generated bindings on #98 later failed; Linux in progress, ten jobs queued at this snapshot. No complete passing workflow.
- **Follow-up:** #100 restores method docs and adds UI tests to satisfy coverage and behavior requirements.

## Commit #100 — restore generated binding docs and add browser-import transfer regressions

- **SHA:** [f6d23f56abc091aa9fb077b148eaa96fe61bc8d1](https://github.com/silicon-valley-mafia/TDrive/commit/f6d23f56abc091aa9fb077b148eaa96fe61bc8d1)
- **Message:** U3: restore binding docs and test browser uploads
- **Author/date:** Deepesh J — 2026-12-08 21:31:19 UTC
- **Files:** frontend/bindings/TDrive/internal/app/app.ts; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Restores the BeginURLImportBatch description immediately before that generated method and the ImportPaths description immediately before its declaration, aligning the generated binding comment placement with Wails output. Adds browser-import mocks to the transfer DOM suite and five transfer-level tests: browser File bytes enter the shared upload queue and Activity row; valid pasted image data URI follows the bounded browser staging path; unsupported data URI is rejected before creating an Activity; empty, over-20 and oversized browser selections are skipped without beginning an upload batch; and staging failure records a failed browser import while releasing its batch lease.
- **Root cause / motivation:** #99 records the generated-bindings mismatch. #101 also records that the previous frontend suite passed all assertions but did not reach the global branch coverage threshold (79.78%); the added tests exercise new transfer branches and restore method docs to exact generated position.
- **Status:** **Source/generated-output corrections and test coverage added; CI #48166167090 validates the code/coverage head but finds a Windows-only test portability failure.** The binding freshness and frontend coverage checks pass in that run.
- **Classification:** Generated-code fix; test coverage expansion; U3 integration regression tests.
- **Pros:** Aligns generator-owned comments and covers browser File/data URI end-to-end orchestration, unsupported inputs, item/size caps and lease cleanup after staging failure.
- **Cons / risks:** The transfer suite mocks the lower-level chunk uploader, so it proves orchestration/Activity behavior, not actual Wails native drag delivery or byte transport (those are separately tested in browser-file-import.test.ts). It does not fix the Windows directory-mode assumption in the Go staging test that surfaces in CI.
- **Tests / validation:** Five new DOM tests. CI 48166167090 on this exact head: tests/frontend, browser contracts, generated bindings, race, static/vulnerability, Android and Linux passed; Windows Wails failed due a test asserting POSIX 0700 directory permissions on Windows. macOS/iOS/WebKit/Store were cancelled at final snapshot.
- **Follow-up:** #102 records the Windows test failure; #103 makes that assertion platform-aware and defers stage cleanup; #104 records the final matrix and a follow-up run.

## Commit #101 — record CI #48164919360 and corrected-head workflow

- **SHA:** [b5b0e47fa4031b3719b48a2f06c5a79c862657f1](https://github.com/silicon-valley-mafia/TDrive/commit/b5b0e47fa4031b3719b48a2f06c5a79c862657f1)
- **Message:** U3: record combined repair and CI state [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:31:54 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records run 48164919360 on #98: Generated bindings failed because the two method comments were missing; Tests/frontend failed only the global branch-coverage threshold at 79.78% despite all 246 test files / 2,481 tests passing with no assertion failures. Linux/Windows Wails, browser, race, Android and static jobs were still running at this snapshot; iOS/macOS/WebKit queued. Records #100 as the repair: restores the comments and adds five transfer tests. Records corrected-head run 48166167090 for #100 as queued at 21:31:43 UTC.
- **Root cause / motivation:** Provide a complete enough checkpoint for the #98 run and state why #100 was created before claiming validation.
- **Status:** **CI evidence only; no code changed.** It records a real coverage-gate failure and generated-binding failure on #98, plus a newly queued workflow for #100. Later #102/#104 provide the final #100 matrix.
- **Classification:** CI evidence; coverage diagnosis; documentation.
- **Pros:** Separates test assertion status (all passed) from coverage-gate failure and keeps each run attached to the correct SHA.
- **Cons / risks:** 79.78% is below the configured coverage gate, so the suite remains failed despite no assertion failures. Queued status is not a pass.
- **Tests / validation:** Run 48164919360: 2,481 tests in 246 files passed, but coverage 79.78% failed; Generated bindings failed; other jobs were running/queued. Run 48166167090 for #100 was queued at the time.
- **Follow-up:** #102 records final #100 results; #103 fixes the Windows-only test issue.

## Commit #102 — record Windows staging-test mode assertion failure

- **SHA:** [ce93d93c65f0ceb18c36e85667c3288a4600b2b0](https://github.com/silicon-valley-mafia/TDrive/commit/ce93d93c65f0ceb18c36e85667c3288a4600b2b0)
- **Message:** U3: record Windows staging test failure [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:43:59 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that run 48166167090 on #100 passed tests/frontend, browser contracts, generated bindings, race, static/vulnerability, Android and Linux. Windows Wails failed in a Go test because TestBrowserFileImportStoreStagesOrderedChunksAndCleans expected os.FileMode.Perm() == 0700; Windows reports 0777 because the API does not expose POSIX mode bits. The later TempDir cleanup warning is collateral: fatal assertion happened while the stage was still open, before takeComplete/cleanup. It notes the existing datadir test uses inherited per-user ACL semantics on Windows and proposes using the same exception plus defer store.abort(token).
- **Root cause / motivation:** Diagnose the remaining failure in the completed #100 CI matrix without attributing the platform's mode representation to a production permission defect.
- **Status:** **Test portability problem identified; not fixed in this documentation commit.** #103 fixes both the assertion and test cleanup.
- **Classification:** CI evidence; Windows portability diagnosis; documentation.
- **Pros:** Correctly distinguishes a test assertion mismatch from an observed production privacy failure and explains the collateral tempdir warning.
- **Cons / risks:** Until corrected, Windows CI remains red and the failing test leaks its stage on fatal early exit. POSIX permission bits are not a portable assertion on Windows; platform ACL semantics need to be reflected in tests.
- **Tests / validation:** Run 48166167090 on #100: seven job groups passed (Tests/frontend, browser, bindings, race, static, Android, Linux), Windows Wails failed; macOS/iOS/WebKit/Store cancelled. No code changed.
- **Follow-up:** #103 skips the POSIX mode check on Windows and defers abort immediately after stage creation; #104 records the run's final matrix.

## Commit #103 — make browser staging test portable on Windows and ensure cleanup on failure

- **SHA:** [084eb7c4cfba9982130f23bb0e776454a469ca3f](https://github.com/silicon-valley-mafia/TDrive/commit/084eb7c4cfba9982130f23bb0e776454a469ca3f)
- **Message:** U3: make staging test portable on Windows
- **Author/date:** Deepesh J — 2026-12-08 21:44:14 UTC
- **Files:** internal/app/browser_file_import_test.go only.
- **Code changes:** Imports runtime, adds defer store.abort(token) immediately after a stage is created, and only asserts the staging directory's POSIX 0700 permission bits when GOOS is not Windows. The comment explains Windows relies on inherited per-user ACLs and os.FileMode does not expose the POSIX directory mode semantics there.
- **Root cause / motivation:** Fixes #102's Windows-only Go test failure; also prevents stage files remaining open/left in TempDir when a fatal test assertion returns early.
- **Status:** **Test fix implemented; new CI run 48168568254 is active per #104 but no final result is recorded in that commit.** It fixes the test expectation rather than weakening production file creation permissions.
- **Classification:** Test portability fix; test cleanup hardening.
- **Pros:** Aligns the assertion with Windows ACL semantics and guarantees stage cleanup on any early exit, reducing noisy TempDir cleanup warnings.
- **Cons / risks:** Windows-specific directory privacy now relies on inherited per-user ACLs as used by the existing datadir implementation; this test no longer checks a numeric mode bit on Windows, so platform ACL validation is indirectly inherited from the parent-cache contract.
- **Tests / validation:** Test-only change; no new tests. A subsequent run is required to prove Windows and the rest of the matrix pass.
- **Follow-up:** #104 records the final #100 matrix and identifies an additional DataTransfer.items fallback gap; the next code commits should address it and confirm run 48168568254.

## Commit #104 — record CI #48166167090 final matrix and identify DataTransfer.items gap

- **SHA:** [4873a21d9b27ec4a03bb85e6d352e66b73d983c4](https://github.com/silicon-valley-mafia/TDrive/commit/4873a21d9b27ec4a03bb85e6d352e66b73d983c4)
- **Message:** U3: record final CI matrix and research delta [skip ci]
- **Author/date:** Deepesh J — 2026-12-08 21:49:59 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records final workflow 48166167090 on #100: Tests/frontend, browser contracts, generated bindings, race, static/vulnerability, Android and Linux passed; Windows Wails failed the POSIX directory mode assertion; macOS, iOS, WebKit and Windows Store were cancelled. It records corrected-head workflow 48168568254 for #103 as active, without a final matrix. It also re-reads proposal files and identifies a new U3 gap: implementation handles native paths, DataTransfer.files, URI-list/Firefox URL/HTML media sources, bounded image/video data URLs and unsupported feedback, but does not inspect DataTransfer.items as a fallback when files is empty. The note specifies a bounded defensive file-kind items fallback and regression tests. It confirms input/contenteditable targets remain excluded, no background clipboard polling/arbitrary scraping is used, and platform delivery still requires manual testing.
- **Root cause / motivation:** Preserve the exact final CI state and compare actual implementation with the full browser intake proposal, including the distinct DataTransfer.items API rather than assuming it is interchangeable with DataTransfer.files.
- **Status:** **CI/documentation only; no product fix.** The Windows test failure remained on the tested #100 head, #103 is pending validation, and the DataTransfer.items gap is newly identified for later implementation.
- **Classification:** CI evidence; architecture/research delta; implementation gap analysis.
- **Pros:** Gives correct job-level validation and catches a real interoperability gap that might occur when the DataTransfer.files list is empty but items contains file-kind entries.
- **Cons / risks:** The proposed fallback must be bounded, handle getAsFile returning null, preserve file count/size constraints, avoid duplicate files already exposed in files, and keep browser item access in the renderer. Platform tests remain essential.
- **Tests / validation:** CI 48166167090 on #100: seven passes, Windows failed, four platform/package jobs cancelled. CI 48168568254 for #103 was active, not concluded. No claim that the Windows test fix passed.
- **Follow-up:** Continue at #105; inspect reviewer direction about commit/CI cadence, then #106 for the browser-drop arbitration changes expected to address native/browser event races and the DataTransfer.items gap.


## Commit #105 — establish owner-controlled CI cadence

- **SHA:** [4d9f6402367d74e0ba4f8bd07cb7936b4ba6dfc5](https://github.com/silicon-valley-mafia/TDrive/commit/4d9f6402367d74e0ba4f8bd07cb7936b4ba6dfc5)
- **Message:** `review: owner rule on commit and CI cadence [skip ci]`
- **Author/date:** silicon-valley-mafia — 2026-12-08 21:57:14 UTC
- **Files:** `.review/REVIEW.md` only.
- **Code changes:** Adds an owner directive limiting CI-triggering code commits to at most one per ten minutes. It requires every code-changing commit to trigger CI and expressly prohibits using `[skip ci]` to hide code changes. The rationale is that every push queues an 11-job matrix, including three jobs that use scarce macOS runners, and older runs are not automatically cancelled.
- **Root cause / motivation:** CI congestion and the need to batch related fixes rather than push multiple code changes back-to-back while older full matrices are still consuming runners.
- **Status:** **Process policy introduced; no product issue fixed.**
- **Classification:** Review/process; CI scheduling governance.
- **Pros:** Makes CI capacity predictable, discourages fragmented pushes and prevents unvalidated code from being hidden behind skip directives.
- **Cons / risks:** A batch may contain more than one logical fix and therefore be harder to isolate if the workflow fails. The ten-minute cadence is a scheduling rule, not a guarantee that any particular matrix finishes within ten minutes.
- **Tests / validation:** Documentation-only change; no runtime tests.
- **Follow-up:** #106 is a code commit and triggers the next run; subsequent repair work is batched according to this cadence.

## Commit #106 — preserve browser File drops across native-drop arbitration

- **SHA:** [ae1dd3399e86efab55b7a51383de5ca22427207b](https://github.com/silicon-valley-mafia/TDrive/commit/ae1dd3399e86efab55b7a51383de5ca22427207b)
- **Message:** `U3: preserve browser drops across native arbitration`
- **Author/date:** Deepesh J — 2026-12-08 22:00:13 UTC
- **Files:** `frontend/src/modules/drop-overlay.dom.test.ts`, `drop-overlay.ts`, `drop-payload.test.ts`, `drop-payload.ts`, `native-file-drop-state.test.ts`, `native-file-drop-state.ts`, `transfers.dom.test.ts`, `transfers.ts`.
- **Code changes:** Adds a fallback to read file-kind entries from `DataTransfer.items` when `DataTransfer.files` is empty, while preserving `DataTransfer.files` as the preferred source. String-kind items are ignored; expired, null or throwing `getAsFile()` items are skipped without preventing URL/HTML formats from being considered. The file scan is bounded to 21 candidates (20 accepted plus one sentinel used to signal the existing over-limit warning).
  
  Native/browser event arbitration is changed from a single replaceable fallback timer and one native marker to bounded collections: one 250 ms browser fallback timer per pending drop, and a 20-entry native Wails marker queue with a one-second matching window and coordinate matching. Matching notices are consumed once, so multiple closely spaced or out-of-order native/browser events do not overwrite each other. The delayed browser callback captures the current drive, destination folder and transfer-surface generation at the time of drop; if navigation or drive/view changes during the grace period, it refuses to retarget the staged bytes and shows a destination-changed warning. Browser File payloads enqueue directly into the existing serialized upload queue instead of going through the native-picker selection guard, which could reject a second quick drop.
- **Root cause / motivation:** #104 found that the code used `DataTransfer.files` but did not directly fall back to file-kind `DataTransfer.items` when the file list was empty. The existing native/browser deduplication also had a single-timer/single-marker design that could lose events in rapid or out-of-order drops. Delayed callbacks previously risked using whichever destination was active when the timer fired rather than where the user dropped the file.
- **Status:** **Major U3 interoperability and race-handling improvements implemented, with two newly exposed defects requiring follow-up.** The ESLint `prefer-const` rule rejects the single-assignment timer variable; #108 records this. The native marker is still registered before the native drop hit-test verifies the drop landed on `#file-list`; #109 identifies that it can leave a stale marker for an out-of-surface drop. #110 fixes both.
- **Classification:** New interoperability support; race-condition fixes; resource bounding; destination-safety fix; frontend regression tests.
- **Pros:** Covers browsers exposing files only through DataTransfer.items; bounds per-drop scan; supports multiple in-flight drop correlations; prevents destination retargeting; avoids selection-guard rejection of rapid browser File drops; preserves one-shot native event consumption.
- **Cons / risks:** The 250 ms fallback window and 24-pixel/one-second coordinate matching remain heuristics; unusual display scaling, multi-monitor coordinates, browser scheduling or delayed native events can still cause duplicate/suppressed behavior. The timer collection is not yet explicitly capped in this commit, retaining closures/File references until their timers fire; #110 adds a cap. The callback's destination-generation guard must be cleared/checked correctly on teardown.
- **Tests / validation:** Adds tests for file-kind items fallback and null/throwing item continuation, independent out-of-order native matches, two close browser drops retaining independent timers, dual drops reaching the queue, and navigation preventing destination retargeting. CI run `48171508574` was triggered for this exact head; the final state is captured in #111. No claim that all jobs passed.
- **Follow-up:** #107 records design/CI notes; #108 documents the lint failure; #109 identifies stale native markers; #110 adds timer bounds and moves native marker registration after the hit-test.

## Commit #107 — record DataTransfer.items support and CI run #48168568254 / #48171508574

- **SHA:** [8a6778fdd223c68c9e9ba5e9481780756584a909](https://github.com/silicon-valley-mafia/TDrive/commit/8a6778fdd223c68c9e9ba5e9481780756584a909)
- **Message:** `U3: log browser drop race fixes [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:01:11 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds the missing destination-changed warning to the localization backlog and records the full #106 implementation/evidence. It documents file-kind DataTransfer.items fallback, 21-entry scan bound, per-drop timers, bounded native marker queue, destination capture/generation guard, direct queue insertion and the new regression scenarios. It also records the preceding CI #48168568254 result for #103: frontend tests/build, browser contracts, generated bindings, race, static/vulnerability, Android, Linux and Windows passed; macOS Wails, iOS and standalone WebKit were cancelled; Windows Store package was skipped. The code-triggered run #48171508574 for #106 had eight jobs in progress and three platform jobs queued at the time of this log.
- **Root cause / motivation:** Preserve the detailed design and test intent for the new browser drop arbitration, record localization work and close the earlier #103 validation snapshot accurately.
- **Status:** **Documentation/evidence only; no product code changed.** The #103 test portability fix is supported by its completed core CI jobs, but its macOS/iOS/WebKit matrix was incomplete. The #106 run was still in progress/queued at this commit.
- **Classification:** CI evidence; implementation notes; architecture/design documentation.
- **Pros:** Records why the event collections and destination capture exist and preserves exact test scenarios so future regressions can be detected.
- **Cons / risks:** The recorded #106 CI state is only a progress snapshot; it must not be treated as a green run. The destination-changed string remains to be added to translation catalogs, not just the review backlog.
- **Tests / validation:** #48168568254 passed eight core jobs (frontend, browser, generated bindings, race, static, Android, Linux, Windows); Darwin/iOS/WebKit cancelled; Store skipped. #48171508574 had eight jobs in progress and macOS/iOS/WebKit queued at the snapshot.
- **Follow-up:** #108 records that the first run failed lint; #109 adds a separate stale-marker finding; #110 includes both corrections and a new bounded timer test.

## Commit #108 — record ESLint prefer-const failure

- **SHA:** [e5afbb58d4403a4b5450e9da779444440a107ed5](https://github.com/silicon-valley-mafia/TDrive/commit/e5afbb58d4403a4b5450e9da779444440a107ed5)
- **Message:** `U3: record frontend lint failure [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:03:02 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Records the exact first failure in run `48171508574`: the `Tests and frontend build` job passed TypeScript typecheck and Svelte diagnostics (zero errors/warnings), then stopped at `npm run lint` because `drop-overlay.ts:72:13` uses `let timer` even though the variable is assigned only once. ESLint requires `const timer = setTimeout(...)`, followed by adding that timer to the Set. The remaining browser, generated-binding, race, static, Android, Linux and Windows jobs were still active, while macOS/iOS/WebKit were queued.
- **Root cause / motivation:** CI feedback on #106; the timer code needed a style-compliant declaration before the main job could proceed to Vitest and Go tests/vet.
- **Status:** **CI defect documented; not fixed by this commit.** #110 makes the `const` correction while also applying the timer-cap and marker-order fixes.
- **Classification:** CI evidence; lint failure diagnosis.
- **Pros:** Identifies one deterministic lint failure and supplies the exact minimal correction; makes clear that no frontend tests or Go stages had run yet.
- **Cons / risks:** A lint gate can block all downstream tests even when typecheck passes; the other concurrently running jobs do not validate the failed main test/frontend job.
- **Tests / validation:** Run `48171508574` had TypeScript/Svelte checks pass but lint fail. Other seven jobs remained in progress and three platform jobs queued at this timestamp. No test assertion failure had yet been observed.
- **Follow-up:** #109 identifies the stale native marker issue; #110 includes the lint correction and marker ordering fix under the CI cadence rule.

## Commit #109 — identify stale native-drop markers from drops outside the import surface

- **SHA:** [184359145b0994e471dd8cedc5a717f9fa382762](https://github.com/silicon-valley-mafia/TDrive/commit/184359145b0994e471dd8cedc5a717f9fa382762)
- **Message:** `U3: record native drop marker finding [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:06:21 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds a targeted bug-hunt note: `activateFileDropEvents` called `noteNativeFileDrop(x, y)` before `document.elementFromPoint(x, y)` verified that the event landed on the file-list import surface. A native file drop on the sidebar or another non-import region could therefore leave a correlation marker which would later match nearby coordinates and suppress a legitimate browser File fallback.
- **Root cause / motivation:** A second review of #106's native/browser arbitration traced marker creation independently from the later target-surface check. The existing one-shot correlation mechanism assumed every native drop notification was relevant to the file list.
- **Status:** **Defect identified; no source fix in this commit.** #110 moves marker creation after the hit-test and adds a regression.
- **Classification:** Bug-hunt documentation; native-event correctness; regression-test planning.
- **Pros:** Identifies a subtle false-suppression path that is distinct from the multiple-timer race and DataTransfer.items fallback.
- **Cons / risks:** Without a fix, an out-of-surface native drag can leave a stale marker and incorrectly cause a later valid browser File drop not to run its fallback.
- **Tests / validation:** No code/tests changed. The note specifies a transfer test proving an outside-surface native drop leaves no consumable marker and asks tests to reset the correlator around each case.
- **Follow-up:** #110 moves marker registration to after the file-list hit test and covers outside-surface drops.

## Commit #110 — bound delayed browser fallback timers and register native markers only for accepted drops

- **SHA:** [00cd938a8c48cfde17d6e3461448a5870f14f3db](https://github.com/silicon-valley-mafia/TDrive/commit/00cd938a8c48cfde17d6e3461448a5870f14f3db)
- **Message:** `U3: bound delayed browser drop fallbacks`
- **Author/date:** Deepesh J — 2026-12-08 22:10:25 UTC
- **Files:** `frontend/src/modules/drop-overlay.dom.test.ts`, `frontend/src/modules/drop-overlay.ts`, `frontend/src/modules/transfers.dom.test.ts`, `frontend/src/modules/transfers.ts`.
- **Code changes:** Replaces the single-assignment `let timer` with `const timer = setTimeout(...)`, fixing the exact ESLint `prefer-const` failure from #108. Adds an explicit maximum of ten outstanding 250 ms browser fallback timers; an additional drop while all ten slots are occupied is refused with a user-visible “Too many browser drops are waiting” warning. This bounds the number of retained pending timer closures/File references during a burst. In the native event handler, moves `noteNativeFileDrop(x, y)` after `elementFromPoint(x, y)` verifies that the drop actually targeted `#file-list`; a native drop on the sidebar or other non-import area no longer leaves a marker that might suppress a later valid browser File fallback. Adds tests for the ten-timer cap/visible overflow feedback and for outside-surface native drops leaving no marker; test setup/teardown resets the native correlator to prevent cross-test state leakage.
- **Root cause / motivation:** Combines two independently identified defects: #108's lint failure on a mutable timer variable and #109's stale native marker from drops outside the import surface. It also addresses the resource-retention concern that #106 created one timer per pending drop without an explicit upper bound.
- **Status:** **Source fixes and regressions added; validation pending in the evidence captured by #111.** The run triggered for this exact head was queued in the contemporaneous review log; no green result is inferred.
- **Classification:** Bug fix; resource bound; native/browser event correctness; frontend tests.
- **Pros:** Restores lint compatibility, prevents an unbounded number of pending browser File closures, gives clear feedback when the timer queue is full and ensures only native events over the intended file-list surface participate in duplicate arbitration.
- **Cons / risks:** A hard ten-drop timer cap deliberately rejects subsequent browser drops during a burst; users must retry. The timer cap and 250 ms arbitration delay are UI-level limits and do not guarantee native event arrival. The coordinate/time heuristic remains platform-sensitive and still requires manual OS/WebView testing.
- **Tests / validation:** Adds DOM coverage for timer maximum and warning, and transfer coverage for native drop outside file-list producing no marker. CI run `48173466630` was created for this code head with the 11-job matrix; at the #111 log snapshot it was queued. No passing result recorded here.
- **Follow-up:** #111 documents the completed/partial state of run #48171508574 and queued run #48173466630; #112 requires the agent to keep working while CI runs rather than waiting idle.

## Commit #111 — record CI #48171508574 final snapshot and queue run #48173466630

- **SHA:** [413d13ecc715e7991569bdeba59f077ff28805fa](https://github.com/silicon-valley-mafia/TDrive/commit/413d13ecc715e7991569bdeba59f077ff28805fa)
- **Message:** `U3: record bounded drop fallback correction [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:10:49 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds the timer-overflow warning to the localization backlog and records #110's timer-cap, const and marker-order changes. It updates the final snapshot of run `48171508574` on #106: generated bindings, Android, static/vulnerability analysis, race detector, browser contracts and Windows Wails passed; Tests/frontend failed at ESLint `prefer-const`; Linux Wails remained in progress; macOS Wails, iOS and standalone WebKit were queued. It also records exact-head run `48173466630` for #110 as created/queued with the full 11-job matrix.
- **Root cause / motivation:** Keep CI state tied to the right immutable source SHA and ensure the #110 fix is tested by its own run rather than retroactively attributing it to #106's failed run.
- **Status:** **CI evidence/documentation only; no code fix.** #106's frontend gate failed, and the #110 head had only a queued workflow at this point.
- **Classification:** CI evidence; documentation; localization backlog.
- **Pros:** Clearly separates passed jobs from failed/in-progress/queued ones; prevents the six completed successes from being reported as an all-green run.
- **Cons / risks:** Linux had not finished, and three scarce platform jobs were queued; the run for #110 was not yet started/completed in the record. User-facing warning strings are listed for localization, not yet integrated into translation catalogs.
- **Tests / validation:** Run `48171508574`: six named jobs passed (bindings, Android, static/vulnerability, race, browser and Windows), Tests/frontend failed at lint, Linux in progress, macOS/iOS/WebKit queued. Run `48173466630` for #110: 11 jobs queued at recording time.
- **Follow-up:** #112 supplies an owner process instruction to continue code/review work in parallel with CI; next commits should check the actual final run results and complete localization.

## Commit #112 — require continued work while CI runs

- **SHA:** [8676b70a038d1fad61d45132674d1c184ee1ee17](https://github.com/silicon-valley-mafia/TDrive/commit/8676b70a038d1fad61d45132674d1c184ee1ee17)
- **Message:** `review: owner rule, keep working while CI runs [skip ci]`
- **Author/date:** silicon-valley-mafia — 2026-12-08 22:11:28 UTC
- **Files:** `.review/REVIEW.md` only.
- **Code changes:** Adds a second owner process rule: after pushing a code batch, the agent must continue working on the next item, tests, docs or review notes while CI executes; it must not idle waiting for the workflow. It combines this with the ten-minute CI cadence: push one batched code commit, continue local/review work, commit progress at least every ten minutes (skip-CI permitted only for notes), and do not push the next code-triggering commit before the ten-minute interval. If the workflow fails, include the fix in the next batched code push rather than rushing another push.
- **Root cause / motivation:** The full 11-job matrix takes time and consumes scarce runners; agent time should be used for parallel review/documentation while it runs, while still respecting the owner's rate/capacity rule.
- **Status:** **Process instruction only; no product issue fixed.**
- **Classification:** Review/process; CI workflow governance.
- **Pros:** Prevents wasted idle time and supports parallel progress on subsequent commit analysis, tests and notes without exceeding CI cadence.
- **Cons / risks:** Requires disciplined separation of code changes from CI evidence; a later CI failure must be incorporated into the next allowed batch, and an agent must not infer pass/fail before the run reports it.
- **Tests / validation:** Documentation-only commit; no runtime test.
- **Follow-up:** Continue with commit #113 and later while periodically checking run `48173466630`; do not wait idle for CI and do not make a false-green claim.


## Commit #113 — record browser-drop timer test failure and plain-text feedback gap

- **SHA:** [760c4e7f034787bafb224ffe31c62da7bfe9b909](https://github.com/silicon-valley-mafia/TDrive/commit/760c4e7f034787bafb224ffe31c62da7bfe9b909)
- **Message:** `U3: record timer test and plain-text feedback findings [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:17:14 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds two U3 findings from the CI #48173466630 frontend job. The pending browser-file fallback timer regression expected ten captures, but observed eleven. The CI DOM runtime had no global `DragEvent`; the test helper then created a plain `Event`, while production code used `event instanceof DragEvent` to choose the coordinate/timer branch. All eleven synthetic events therefore bypassed the ten-timer cap through the immediate fallback path. It also notes that `isSupportedDrag` rejected unsupported `text/plain` payloads during `dragover`. Browsers that require `dragover.preventDefault()` can then suppress the subsequent `drop` event, so the explicit blob-only warning cannot be shown. The log records a proposed structural check using `event.type === 'drop'` plus finite client coordinates, explicit coordinates in the test fallback Event, and accepting plain text on the non-editable file-list target so the drop handler can classify it. It also records a startup cleanup check: `backend/core.New()` calls `datadir.CleanupCacheTemps()`, which owns the `tdrive-url-import-` prefix and removes orphan URL staging directories while preserving unrelated cache data.
- **Root cause / motivation:** CI showed that the test runtime does not provide the browser constructor assumed by the implementation/test path. Separately, the dragover filter blocked the very unsupported plain-text drop that should receive user feedback.
- **Status:** **Defects identified, not fixed by this documentation commit.** #114 implements the structural coordinate route and plain-text acceptance.
- **Classification:** CI/test diagnosis; browser-event compatibility; UX defect discovery; lifecycle cleanup audit.
- **Pros:** Distinguishes a test/runtime constructor assumption from actual timer-cap logic; identifies why blob feedback was unreachable; confirms crash cleanup is covered by startup cleanup.
- **Cons / risks:** Until fixed, timer caps are not exercised in DOM environments without DragEvent and plain-text blob drops may disappear without explanation. The startup cleanup note verifies orphan cache cleanup, not every live cancellation path.
- **Tests / validation:** Run `48173466630` frontend job failed one test (2,493 passed, one failed) because it observed 11 captures instead of 10; typecheck/lint passed and downstream build/Go steps were skipped. Generated bindings, Android, static and vulnerability checks passed; Browser/race/Linux/Windows were in progress; macOS/iOS/WebKit queued at that snapshot. Run history could not be retrieved from the Actions endpoint during this continuation (the referenced run returned 404), so these outcomes are attributed to the source branch review log.
- **Follow-up:** #114 fixes the two frontend issues and adds plain-text drop tests; #115 records CI and marker-correlation analysis.

## Commit #114 — harden drop feedback, coordinate detection and native/browser correlation

- **SHA:** [18570db9a81e9367ca346ab480985847b473d495](https://github.com/silicon-valley-mafia/TDrive/commit/18570db9a81e9367ca346ab480985847b473d495)
- **Message:** `U3: harden browser drop feedback and native matching`
- **Author/date:** Deepesh J — 2026-12-08 22:20:50 UTC
- **Files:** `frontend/src/modules/drop-overlay.dom.test.ts`, `drop-overlay.ts`, `drop-payload.test.ts`, `native-file-drop-state.test.ts`, `native-file-drop-state.ts`.
- **Code changes:** Changes the drop handler so native/browser correlation uses structural event properties: it only reads `clientX/clientY` when `event.type === 'drop'`, verifies those values are finite, and no longer requires `event instanceof DragEvent`. This allows cross-realm WebView events and test Events with real coordinates to use the delayed 250 ms browser-byte fallback. The test helper now defines coordinates on its Event fallback when DragEvent is unavailable. Changes `isSupportedDrag` so any `text/plain` drag over the non-editable file-list import surface is accepted for dragover prevention, even when the contents are not a usable URL. The later classifier still decides whether to import or show unsupported feedback; editable controls are excluded. Updates native drop correlation so an unmatched browser lookup no longer shifts/discards the oldest pending native marker; unmatched notifications stay available for their own coordinate match and expire via the existing time-based cleanup. Tests add blob-only plain-text drag feedback, ordinary unsupported plain-text feedback, editable textarea paste exclusion, trimmed plain-text HTTP URL classification, FileList/DataTransfer.items sentinel counts and multiple independent native marker matching.
- **Root cause / motivation:** #113 found that constructor-based event detection bypassed the timer cap in CI's DOM runtime and that plain-text blob drops could not reach the warning. Review also found that consuming the oldest unmatched native marker can break two rapid drops: a fallback for drop A may consume drop B's native marker before B's own fallback, causing duplicate browser-byte import.
- **Status:** **Source corrections implemented; the exact-head CI run exposed a new test syntax issue later fixed by #118, and #120 then identified a separate TypeScript type error still unresolved at #120.** Do not call this commit verified.
- **Classification:** Bug fixes; browser event compatibility; UX; native/browser event correlation; regression tests.
- **Pros:** Removes reliance on a global DragEvent constructor; ensures unsupported plain-text drags can receive feedback; preserves unmatched notifications for their intended later event; adds coverage for editable controls and multiple outstanding drops.
- **Cons / risks:** The coordinate/time correlation remains heuristic and platform-sensitive. Retaining unmatched native markers relies on correct TTL and queue caps; #118 adds tests for the one-second expiry and 20-entry bound. Accepting all text/plain on the import surface means ordinary text can trigger visible unsupported feedback, though it is not imported and editable targets remain exempt.
- **Tests / validation:** Adds multiple DOM and state tests. CI run `48175388970` targeted this exact code head; its later log reports the frontend typecheck passed and lint passed, but frontend coverage failed on one separate test syntax error introduced in this commit. The run also had a Windows coordinator timeout; other completed Browser, Race, Generated bindings, Static and Android jobs passed, Linux had passed in the later snapshot, and Apple/WebKit jobs were queued. No local repository-wide test run is claimed.
- **Follow-up:** #115 documents the run and race analysis; #116/#117 isolate the missing test parenthesis; #118 fixes it and adds stronger bounds/expiry tests; #120 finds the subsequent TypeScript narrowing defect.

## Commit #115 — record drop event and native-correlation hardening evidence

- **SHA:** [d937d233cc6f53d05787f7b61cf415d60c53b600](https://github.com/silicon-valley-mafia/TDrive/commit/d937d233cc6f53d05787f7b61cf415d60c53b600)
- **Message:** `U3: log drop event and correlation hardening [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:21:28 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Records exact-head workflow `48175388970` for #114 as created at 22:20:58 UTC, with all 11 jobs queued or in progress at first poll. Documents #114's structural event detection, plain-text drag feedback and native marker preservation. Adds the second native-correlation finding: the prior code removed the oldest pending marker after any unmatched coordinate lookup. With two rapid drops, fallback A could run before native B, fail the coordinate match and consume B's marker; B's own fallback then cannot detect the native duplicate and may upload the same file bytes. It records #114's change to preserve unmatched markers until expiry. It also clarifies that startup cleanup removes only owned URL-import staging dirs under TDrive's cache root.
- **Root cause / motivation:** Capture the corrected event routing and explain the separate race in a multi-drop interleaving, while attaching CI state to the exact immutable #114 head.
- **Status:** **Evidence/documentation only; no product code fixed.** #114 contains the changes; its CI validation remained incomplete.
- **Classification:** CI evidence; bug-hunt analysis; lifecycle documentation.
- **Pros:** Explains why a simple “consume oldest on mismatch” fallback is unsafe when native and browser callbacks arrive out of order; keeps completed and queued CI jobs distinct.
- **Cons / risks:** At this checkpoint the 11-job run had no final outcome; the native correlation algorithm remained unverified by a completed suite.
- **Tests / validation:** The review log reports run `48175388970`: Generated bindings passed; frontend test failed at one assertion (2,493 passed, one failed); Race, Browser, Android, Static/Vulnerability and Linux passed; Windows failed a separate existing coordinator test timeout; macOS, iOS and standalone WebKit were queued. This differs from #113's earlier progress snapshot and is preserved as a later status update. A direct Actions lookup during this continuation returned 404 for referenced historical runs; no independent run/job detail is claimed.
- **Follow-up:** #116 diagnoses the test assertion syntax; #118 fixes it and adds bounded scan/marker lifecycle tests.

## Commit #116 — record missing parenthesis in the browser payload test

- **SHA:** [b0be39abf513f229d294f628b584fc86dc8960e4](https://github.com/silicon-valley-mafia/TDrive/commit/b0be39abf513f229d294f628b584fc86dc8960e4)
- **Message:** `U3: log classifier test syntax failure [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 22:23:51 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Adds the exact CI typecheck failure for `src/modules/drop-payload.test.ts(57,11)`: TypeScript reports `TS1005: ')' expected`. The new plain-text URL classifier test had closed `transfer(...)` and `readDropPayload(...)` but omitted the closing parenthesis for outer `expect(...)`. The note records a proposed one-character repair and further queued tests for a 21-entry scan sentinel and native marker expiry/queue caps.
- **Root cause / motivation:** Run `48175388970` reached frontend typecheck and stopped before lint/tests because one assertion was syntactically incomplete.
- **Status:** **Test compile defect identified; no fix in this commit.** #118 supplies the missing parenthesis.
- **Classification:** CI/test diagnosis; documentation.
- **Pros:** Identifies the exact file/line and smallest safe correction rather than misattributing the failure to production drag logic.
- **Cons / risks:** Until repaired, no frontend Vitest tests or downstream Go/build stages in the main job can validate #114.
- **Tests / validation:** The source log reports TypeScript typecheck failed at line 57; other matrix jobs were still pending at the snapshot. No test changes in this commit.
- **Follow-up:** #117 elevates the defect to a blocking reviewer finding; #118 fixes it.

## Commit #117 — reviewer blocks further U3 work on the frontend syntax failure

- **SHA:** [7ac95500d632e87c475ff4947fc1fda1d9d3e896](https://github.com/silicon-valley-mafia/TDrive/commit/7ac95500d632e87c475ff4947fc1fda1d9d3e896)
- **Message:** `review: drop-payload test syntax note [skip ci]`
- **Author/date:** silicon-valley-mafia — 2026-12-09 01:03:34 UTC
- **Files:** `.review/REVIEW.md` only.
- **Code changes:** Adds a blocking review note (DEFECT 5) that run `48175388970` fails the frontend typecheck at `drop-payload.test.ts(57,11)` with TS1005. It gives the exact missing-parenthesis change and says it has been logged but not yet pushed. It states the other recorded jobs were green for race, static, generated bindings, browser contracts, Linux and Android and instructs the code change to be a single CI-triggering commit, with no `[skip ci]`, followed by continued work while CI executes. It also asks for `npm run check` locally before the test-file change.
- **Root cause / motivation:** Ensure the test syntax issue is fixed before adding more U3 behavior; avoid continuing with a red frontend compile gate.
- **Status:** **Review/process blocker only; the source syntax issue remains open until #118.**
- **Classification:** Reviewer directive; CI governance; test/build blocker.
- **Pros:** Prevents new code from accumulating on top of a broken frontend test file; gives a minimal correction and preserves code-CI cadence.
- **Cons / risks:** The note's shorthand “everything else green” is corrected by #119's later fuller snapshot, which records a separate Windows coordinator timeout and several jobs pending. Treat per-job states in the source log as more authoritative than broad summary wording.
- **Tests / validation:** No code change. It cites run `48175388970`; later #119 provides the more detailed final snapshot.
- **Follow-up:** #118 applies the syntax and bounds fixes; #119 records the resulting CI run.

## Commit #118 — fix test syntax and bound browser-item scans and native markers

- **SHA:** [92f70603ee96b1debb9eb286558036ff18988370](https://github.com/silicon-valley-mafia/TDrive/commit/92f70603ee96b1debb9eb286558036ff18988370)
- **Message:** `U3: bound transfer scans and native marker lifecycle`
- **Author/date:** Deepesh J — 2026-12-09 06:13:06 UTC
- **Files:** `frontend/src/modules/drop-payload.test.ts`, `drop-payload.ts`, `native-file-drop-state.test.ts`.
- **Code changes:** Fixes the missing outer `expect(...)` close in the plain-text URL test. Hardens both `DataTransfer.files` and `DataTransfer.items` extraction loops to bound the scanned index at `MAX_BROWSER_DROP_FILES` (the 21-entry sentinel) as well as the number of extracted File objects. This closes a denial-of-service/performance edge where many non-file/string-kind items could precede one File and the prior loop would keep scanning past the sentinel because it counted only successful File extractions. Adds a test proving 21 string-only items hide a later File and URI-list fallback still works. Adds state tests for native-marker expiry after 1,001 ms and a maximum pending native-marker queue of 20; the existing state module drops the oldest entry when the bound is reached.
- **Root cause / motivation:** Repairs #116's compile error and makes the resource bounds apply to inspected transfer items, not merely extracted files. Also turns the one-second marker TTL and 20-entry queue cap into explicit regression tests.
- **Status:** **Source/test corrections implemented, but a new TypeScript narrowing defect is identified by #120.** The line that checks `event.type === 'drop'` stores narrowed coordinates in `x/y`, but then still passes `event.clientX/clientY` to the correlator while `event` remains typed as `ClipboardEvent | DragEvent`. The test syntax is fixed; the drop handler typecheck is not yet fixed at this commit.
- **Classification:** Bug fix; resource-bound hardening; test correction; regression tests.
- **Pros:** Makes both collection scan paths truly bounded; preserves URI fallback when the bounded prefix contains no File; tests marker TTL and pending queue bound; fixes the blocking syntax error.
- **Cons / risks:** The newly added scan caps are hard limits; the 21st item is a sentinel to detect overflow rather than an extra import allowance. The coordinate expression is not fully narrowed for TypeScript, causing the next compile blocker. The native marker queue remains an event-correlation heuristic.
- **Tests / validation:** Adds Vitest tests for the sentinel scan, TTL expiry and 20-marker cap. A local standalone TypeScript snippet reportedly type-checked, but the full repository `npm run check` was not run because outbound GitHub/DNS was unavailable and the pinned toolchain/repository could not be fetched. CI run `48242007818` targeted this exact commit; at first poll all 11 jobs were queued or in progress. The source log says it later failed typecheck on `drop-overlay.ts(72,50/65)`; no green result.
- **Follow-up:** #119 records the exact #118 CI state; #120 diagnoses the remaining union access and proposes using already-computed `x/y`.

## Commit #119 — record U3 repair, test-bound rationale and CI run 48242007818

- **SHA:** [d115b6d0ee931f71db980d37460bdf97d0e9de72](https://github.com/silicon-valley-mafia/TDrive/commit/d115b6d0ee931f71db980d37460bdf97d0e9de72)
- **Message:** `U3: record bounded payload and native marker repairs [skip ci]`
- **Author/date:** Deepesh J — 2026-12-09 06:14:11 UTC
- **Files:** `.review/AGENT-LOG.md` only.
- **Code changes:** Documents #118's one-character syntax repair, bounded scan index for FileList and DataTransfer.items, and native TTL/queue-cap tests. Records workflow `48242007818` targeting exact head `92f70603...`, which was queued/in progress at first poll. Records prior run `48175388970` more completely: frontend typecheck failed on the missing parenthesis; Windows also failed a separate existing coordinator test entry timeout at `backend/mountwrite/coordinator_test.go:1113`; Linux, Browser, Generated bindings, Race, Static and Android passed; Apple/WebKit jobs were queued. It explicitly rejects a different green run `48176650493` on unrelated head `bc5c5037` as evidence for this PR.
- **Root cause / motivation:** Preserve exact commit-to-CI mapping, distinguish the repaired test from independent Windows failure and stop cross-attributing successful workflows from unrelated branch histories.
- **Status:** **Evidence only; no new product fix.** #118 includes the code/test changes. Run #48242007818 later fails typecheck as described in #120; there is no green validation at this point.
- **Classification:** CI evidence; review documentation; test/build diagnosis.
- **Pros:** Correctly separates the typecheck failure, unrelated Windows timeout and successful jobs; preserves exact SHA relationship and prevents false-green claims from unrelated runs.
- **Cons / risks:** The #118 run had not completed at first poll; platform coverage remains incomplete. The coordinator test timeout is independent of this browser-drop code and should not be incorrectly attributed as a regression from #118.
- **Tests / validation:** Source log reports #48242007818 first poll: all 11 jobs queued/in progress; Linux at daemon/mount/folder-download tests and Windows at native media contract tests. It later records frontend typecheck failure from #120. No local full project tests claimed.
- **Follow-up:** #120 pinpoints the type union issue. The next code commit should replace `event.clientX/clientY` with the already narrowed `x/y`, run local frontend checks where possible, then trigger CI according to the owner cadence.

## Commit #120 — reviewer identifies TypeScript union access after structural drop detection

- **SHA:** [22c8e0a54fc13ceb2fb923cd4ffd9c7e0c04dfa0](https://github.com/silicon-valley-mafia/TDrive/commit/22c8e0a54fc13ceb2fb923cd4ffd9c7e0c04dfa0)
- **Message:** `review: drop-overlay typecheck note [skip ci]`
- **Author/date:** silicon-valley-mafia — 2026-12-09 06:17:12 UTC
- **Files:** `.review/REVIEW.md` only.
- **Code changes:** Adds a blocking review note for run `48242007818`: frontend typecheck reports TS2339 at `drop-overlay.ts(72,50)` and `(72,65)` because `event` remains the union `ClipboardEvent | DragEvent` and does not expose `clientX/clientY` on the ClipboardEvent member. The code had already computed narrowed finite coordinates in local `x` and `y`; the reviewer instructs using `consumeNativeFileDropMatch(x, y)` instead of re-reading `event.clientX/clientY`. It also reiterates that code changes must not use `[skip ci]`, local `npm run typecheck` should be run first, and work should continue while CI runs.
- **Root cause / motivation:** The structural type guard introduced in #114 correctly avoids relying on the global DragEvent constructor, but #118's updated path still accesses coordinates through the un-narrowed union variable.
- **Status:** **TypeScript compile defect identified, not fixed by this documentation commit.** Next source commit #123 (after another research/process record at #121/#122) corrects the coordinate expression.
- **Classification:** Reviewer finding; TypeScript/build blocker; code review/process.
- **Pros:** Identifies the precise type-safe correction and avoids reverting to `instanceof DragEvent`, which would reintroduce the cross-realm/test-runtime defect.
- **Cons / risks:** Until fixed, frontend typecheck blocks Vitest and downstream frontend/Go stages in the main workflow. A local standalone snippet is not a substitute for the real project typecheck.
- **Tests / validation:** CI run `48242007818` reports the typecheck error. The source log at #119 confirms no successful run for #118. No code or tests changed here.
- **Follow-up:** #121 records additional pinned Wails platform evidence, #122 repeats the exact typecheck finding, and #123 applies the narrow `x/y` correction with CI enabled.

## Commit #121 — revalidate browser drag delivery against the exact pinned Wails version

- **SHA:** [1e49db999211cfd9db30ea2b486f030b9a7b4a27](https://github.com/silicon-valley-mafia/TDrive/commit/1e49db999211cfd9db30ea2b486f030b9a7b4a27)
- **Message:** U3: record pinned Wails drop delivery research [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 06:20:15 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds platform research tied to the exact Wails v3.0.0-beta.22 pinned in go.mod. For Windows/WebView2, it records that AllowExternalDrop is used for external and internal HTML5 DnD, while the Wails runtime file-drop shim only handles payload types containing Files; URL/HTML-only payloads should therefore remain available to page-level DOM listeners. For Linux, it examines GTK4 GtkDropTarget and notes it accepts GDK_TYPE_FILE_LIST only, but explicitly does not conclude whether rejected URL/HTML payloads then reach WebKitGTK DOM. For macOS, it records that the native WKWebView overlay registers NSFilenamesPboardType and processes filename payloads only, but does not prove whether AppKit falls through to WKWebView for URL/HTML-only drags. Defines a manual OS/browser matrix for link/image/video drags, URI-list, HTML media source, data URI, blob-only feedback and ordinary editable paste, with actual DOM event formats recorded per platform.
- **Root cause / motivation:** Earlier source analysis found conflicting platform assumptions and needed to be pinned to the actual Wails dependency used by TDrive. The reviewer requires evidence that the WebView emits browser DOM events, not just proof that native file-path drops work.
- **Status:** **Research only; no code behavior fixed.** It narrows the Windows case but leaves Linux WebKitGTK and macOS WKWebView delivery as open questions.
- **Classification:** Platform compatibility research; verification planning; documentation.
- **Pros:** Avoids conflating native file drops with browser URL/HTML drags; distinguishes confirmed source behavior from unresolved dispatch behavior and provides a concrete reproducible manual test matrix.
- **Cons / risks:** Source inspection cannot establish end-to-end runtime delivery. Linux's CI build uses GTK3, so GTK4 source findings must not be substituted for the actual CI path. Manual tests on each supported renderer remain necessary.
- **Tests / validation:** No tests or source code changed. The note cites exact pinned Wails source paths and required manual checks.
- **Follow-up:** #122 restates the typecheck blocker while preserving this research; actual Windows/macOS/Linux tests must be recorded before claiming U3 universal support.

## Commit #122 — restate structural event typecheck blocker and exact Wails scope

- **SHA:** [58d7e6f9434e728c4804c530c0e8a8e2562e3be9](https://github.com/silicon-valley-mafia/TDrive/commit/58d7e6f9434e728c4804c530c0e8a8e2562e3be9)
- **Message:** U3: record structural event typecheck finding [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 06:20:50 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a follow-up note that run 48242007818 is still tied to #118's head and fails frontend typecheck on the un-narrowed ClipboardEvent | DragEvent property access at drop-overlay.ts. Records a locally compiled standalone strict TypeScript example using the 'clientX' in event / 'clientY' in event guards to prove the proposed guard shape, while acknowledging the complete repository could not be cloned/checked locally. It restates the exact Wails beta.22 source analysis from #121: Windows page-level non-file DOM handling is supported by source; Linux GTK4 and macOS WKWebView use file-oriented native routes but DOM fall-through remains unproven. Manual browser tests remain required.
- **Root cause / motivation:** Keep the reviewer typecheck finding and platform research in the branch log so the next code change is bounded and based on the exact dependency version.
- **Status:** **Documentation only; TypeScript defect remains open until #123.**
- **Classification:** CI/test evidence; platform research; documentation.
- **Pros:** Separates the narrowly type-related build blocker from native event delivery uncertainty; states the limits of the standalone compile.
- **Cons / risks:** A standalone snippet does not validate the actual Svelte/DOM module or the full frontend dependency graph. PR CI remains authoritative.
- **Tests / validation:** Source log says the standalone strict TypeScript sample compiled; exact-head run 48242007818 still failed typecheck. No local full repository run.
- **Follow-up:** #123 applies the in-operator narrowing and uses the local x/y values; #124 records the CI trigger.

## Commit #123 — narrow drop-event coordinates before native matching

- **SHA:** [714b42983fbe97d19815333c4a38ce3aa6d05d1c](https://github.com/silicon-valley-mafia/TDrive/commit/714b42983fbe97d19815333c4a38ce3aa6d05d1c)
- **Message:** U3: narrow drag event coordinates
- **Author/date:** Deepesh J — 2026-12-09 06:23:26 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Replaces cast-based event.type === 'drop' coordinate extraction with structural type guards: the event must be a drop and must contain clientX/clientY properties. The results are assigned to x/y; the native marker matcher now receives consumeNativeFileDropMatch(x, y) rather than reading event.clientX/event.clientY again from the un-narrowed union.
- **Root cause / motivation:** #120 records TypeScript errors TS2339 because handleDropPayload accepts DragEvent | ClipboardEvent and ClipboardEvent does not define pointer coordinates. The prior code correctly computed x/y but then accidentally bypassed them and re-read the union properties.
- **Status:** **Targeted typecheck defect addressed in source; exact-head verification pending at commit time.** The source review log says run 48243381855 was created for this SHA; #125 later identifies a separate DOM test helper issue in that run.
- **Classification:** TypeScript/build bug fix; defensive event handling.
- **Pros:** Keeps the cross-realm-safe structural design from #114 and avoids reverting to instanceof DragEvent; the existing Number.isFinite check remains in place.
- **Cons / risks:** The in-operator checks establish property presence, not numeric type by themselves; Number.isFinite remains necessary. The DOM test environment may construct DragEvent objects without usable coordinates, identified separately in #125.
- **Tests / validation:** No test diff. A standalone strict TypeScript example passed according to the review log, but full PR CI was still needed. No independent full test pass claimed.
- **Follow-up:** #124 logs exact run; #125 discovers happy-dom's DragEvent coordinate behavior; #127 repairs the test fixture.

## Commit #124 — record structural event narrowing correction and CI trigger

- **SHA:** [62d3266e66c5618c7b573a1625647a8af0f67bc5](https://github.com/silicon-valley-mafia/TDrive/commit/62d3266e66c5618c7b573a1625647a8af0f67bc5)
- **Message:** U3: record structural event narrowing fix [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 06:23:57 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #123's exact change and says the standalone strict TypeScript compile passed with the in-operator guard. Records new run 48243381855 created at 06:23:35 UTC on exact head 714b429..., initially queued. It also states that 48242007818 remains associated with #118 and retains the previous typecheck failure.
- **Root cause / motivation:** Preserve exact-head CI traceability and prevent a fix from being attributed to a run that checked the prior SHA.
- **Status:** **CI documentation only; no product fix.** #123 is the code repair; the run outcome is unresolved at this point.
- **Classification:** CI evidence; documentation.
- **Pros:** Maintains correct immutable-head mapping and avoids a false green claim based on a queued workflow.
- **Cons / risks:** A queued workflow does not validate the narrowing; a separate test failure can still block the frontend job.
- **Tests / validation:** Standalone strict TS snippet reported pass; PR Actions run queued. No local repository-wide run.
- **Follow-up:** #125 records a failure in the browser drop timer-cap DOM test; #127 fixes the fixture and adds an assertion for the warning count.

## Commit #125 — reviewer diagnoses happy-dom DragEvent without pointer coordinates

- **SHA:** [9d4855613c38a949e6a387895d75c2aaa942be5f](https://github.com/silicon-valley-mafia/TDrive/commit/9d4855613c38a949e6a387895d75c2aaa942be5f)
- **Message:** review: drop-overlay bounds test note (happy-dom DragEvent has no clientX) [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 06:34:04 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds reviewer analysis of run 48243381855: typecheck and lint pass, but frontend coverage has one failure (2,501 passed, one failed) in the pending browser-byte fallback timer cap test; expected ten browser import captures but observed eleven. The reviewer traces this to happy-dom's DragEvent implementation: it can be a DragEvent without inheriting usable MouseEvent coordinates, so the helper's existing “only add coordinates when not DragEvent” guard leaves clientX undefined. The production handler then derives NaN coordinates and takes the immediate fallback path, bypassing the timer cap. The note proposes making the helper add coordinates whenever clientX is absent or non-numeric, and adding an explicit one-warning assertion.
- **Root cause / motivation:** #123 repairs the TypeScript union access, but the subsequent test still fails because the test DOM implementation does not match browser DragEvent coordinate inheritance.
- **Status:** **Test-only defect identified; no source fix in this reviewer commit.** #127 changes the helper and assertion.
- **Classification:** Reviewer finding; test harness portability; CI diagnosis.
- **Pros:** Separates the new test-environment limitation from the production browser path and gives a minimal deterministic helper fix.
- **Cons / risks:** If the helper relies only on instanceof DragEvent, it can silently generate events without the fields required to exercise the production fallback logic. Without a warning assertion the test may fail for an unclear reason.
- **Tests / validation:** Run 48243381855 reported 2,501 tests passed and one failed; typecheck/lint passed. No source code changed.
- **Follow-up:** #126 repeats the owner commit cadence; #127 updates the fixture.

## Commit #126 — repeat the owner’s ten-minute commit and CI cadence rule

- **SHA:** [174a459469a7fa9dd4199f8894872f2d4cc20879](https://github.com/silicon-valley-mafia/TDrive/commit/174a459469a7fa9dd4199f8894872f2d4cc20879)
- **Message:** review: owner reminder, commit at least every 10 min [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 06:39:36 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Repeats that work should be committed at least every ten minutes while the agent is active, with one CI-triggering code push at most per ten-minute interval. It clarifies that [skip ci] is allowed only for review/log/documentation commits and never for code, and that work should continue while CI runs. The next actionable item is the #125 fixture correction and warning assertion.
- **Root cause / motivation:** The reviewer reports the prior push interval exceeded fifteen minutes and reminds the agent to keep a durable progress trail without violating CI capacity rules.
- **Status:** **Process reminder only; no product or test issue fixed.**
- **Classification:** Review/process; CI governance.
- **Pros:** Maintains frequent checkpointing while conserving CI capacity and prevents test/code fixes being hidden behind skip-CI messages.
- **Cons / risks:** The ten-minute interval is a project-specific owner rule, not a technical system constraint; it requires tracking the last code-triggering push separately from documentation commits.
- **Tests / validation:** No runtime change and no CI trigger.
- **Follow-up:** #127 supplies the test fixture fix as a code commit with CI enabled.

## Commit #127 — supply fallback coordinates in the happy-dom drag fixture

- **SHA:** [e5ab9749a8d68ef75fc57d6a6327b02b1699d981](https://github.com/silicon-valley-mafia/TDrive/commit/e5ab9749a8d68ef75fc57d6a6327b02b1699d981)
- **Message:** U3: supply fallback coordinates in DOM drag fixture
- **Author/date:** Deepesh J — 2026-12-09 06:41:12 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Changes the test helper to add clientX=240 and clientY=180 whenever clientX is absent or not numeric, rather than only when the event is not an instance of DragEvent. Adds an explicit expect(mocks.notify).toHaveBeenCalledTimes(1) after the eleven-drop loop, before asserting only ten imports were accepted; this proves the overflow warning actually fired once.
- **Root cause / motivation:** #125 found that happy-dom may expose a DragEvent object without usable coordinate properties, so the test helper left coordinates missing and the production handler took the immediate fallback route.
- **Status:** **Test harness correction implemented; exact-head CI result was in progress when #128 recorded it.** No production drop behavior changed.
- **Classification:** Test fix; CI harness compatibility; regression-test assertion.
- **Pros:** Exercises the finite-coordinate branch as a real browser event would and makes the cap's user-facing warning part of the test contract.
- **Cons / risks:** Fixed synthetic coordinates cover the cap but not coordinate matching across monitors/scaling. Native/browser dedup still needs real WebView tests.
- **Tests / validation:** Updates the DOM helper and timer-cap regression. Full repository tests were not run locally. Source log records workflow 48245717215 was created on this exact head and remained in progress; no pass claim.
- **Follow-up:** #128 records the test diagnosis, exact CI head and proposal research; get the final run result before claiming this regression passes.

## Commit #128 — record DOM fixture correction, proposal alignment and remaining platform qualification

- **SHA:** [aed8eedd8ed191c975fa667d4a86364ac76849d8](https://github.com/silicon-valley-mafia/TDrive/commit/aed8eedd8ed191c975fa667d4a86364ac76849d8)
- **Message:** U3: record DOM fixture analysis and research delta [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 06:44:06 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Corrects the earlier baseline timestamp discrepancy (13:00 labels were future-dated; reviewer recorded the actual write at 12:15:52 UTC on Dec 8). Records #127's happy-dom fixture change and says application code was not altered to satisfy the test. Re-reads proposal sources for security/reliability, verification matrix, browser drag/drop/clipboard and community requirements. It records that the current code path uses actual File bytes via a 128 KiB chunk bridge, enforces backend staging limits, per-batch item/byte budget, free-space headroom, cancellation ownership and opaque staging names; browser URL-only items use the backend URL downloader. MIME is treated as a hint, not authority. It records that run 48245717215 was still in progress at the time of the log. It retains the unresolved platform question: Windows/WebView2 source favors DOM delivery for non-file drags, but macOS WKWebView and Linux WebKitGTK need manual runtime tests.
- **Root cause / motivation:** Preserve the test correction, reconcile timestamps and revalidate U3 against the proposal and current source rather than relying only on earlier notes.
- **Status:** **Evidence/research only; no product code changed.** The #127 test fix was waiting for its run result at this checkpoint.
- **Classification:** CI evidence; architecture/security research; documentation.
- **Pros:** Links the DOM test issue to its actual test runtime, confirms no production workaround was introduced, and distinguishes implemented byte staging from unverified native DOM delivery.
- **Cons / risks:** Source-level confirmation that required checks exist is not proof until the exact CI run completes. Windows source analysis is not a substitute for a WebView2 app/browser test; macOS and Linux remain unresolved.
- **Tests / validation:** Source log reports run 48245717215 created for #127 and in progress. Dedicated commit-to-workflow lookup during this continuation returned an empty list for #127, so status is attributed to the branch review log. No full local Vitest/Go suite run.
- **Follow-up:** Continue with #129, check whether run 48245717215 completed and inspect subsequent reviewer/CI findings. Keep the macOS/Linux drag test matrix open.

## Commit #129 — bound URI-list drop parsing before classification

- **SHA:** [3511ae346b32d27c58753bab3bd1217473df93b3](https://github.com/silicon-valley-mafia/TDrive/commit/3511ae346b32d27c58753bab3bd1217473df93b3)
- **Message:** U3: bound URI-list drop parsing
- **Author/date:** Deepesh J — 2026-12-09 06:53:49 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; drop-payload.test.ts; drop-payload.ts.
- **Code changes:** Adds URI-list size validation to browser payload classification before parsing. A custom UTF-8 byte counter stops as soon as the text exceeds MAX_URL_IMPORT_TEXT_BYTES, aligned with the URL-import parser's UTF-8 limit. Instead of uriList.split(/?
/) and constructing/filtering a full line array, a generator walks the input line-by-line, strips CR from CRLF records, ignores blank/comment lines and yields candidates incrementally. The candidate collector retains no more than MAX_URL_IMPORT_ITEMS + 1 unique HTTP(S) URLs (20 accepted plus one overflow sentinel) and stops once the sentinel is reached. Adds a third unsupported reason, too-large, and maps it to the existing localized URL-list-too-large warning. Tests cover oversized URI lists being rejected before import, the 21-item sentinel and the warning display.
- **Root cause / motivation:** A very large external text/uri-list was split into a potentially huge array before the existing URL parser applied its 8 KiB-per-item / aggregate text limit. That later rejection did not prevent the earlier allocation and per-line processing.
- **Status:** **Source resource-bound fix implemented; its first CI run found a test-fixture literal defect, not a demonstrated product parser defect.** #131 diagnoses the bad separators; #132 fixes both test literals.
- **Classification:** Security/resource-bound improvement; browser intake hardening; tests; UX feedback.
- **Pros:** Enforces the byte ceiling before line enumeration, bounds retained unique URL candidates to 21, avoids a large temporary split array and gives a clear user warning instead of silently dropping an oversized list.
- **Cons / risks:** The custom UTF-8 counter is security-relevant and must remain equivalent to TextEncoder / Go UTF-8 byte semantics for surrogate pairs and malformed UTF-16. The 21st unique URL is intentionally retained as an overflow sentinel, not accepted for upload. The line iterator still walks the entire URI-list when it has many duplicate/invalid lines but remains bounded by the aggregate text limit.
- **Tests / validation:** Adds tests in drop-payload.test.ts for URI-list item sentinel and early oversize rejection, and a DOM test for visible warning with no importer call. CI run 48247417007 later fails exactly one new frontend test because the fixture joined with literal backslash-r/backslash-n text, not an actual CRLF; #131 records 2,504 passing and one failing test. Other jobs were still running at that time. No local full Vitest run is claimed.
- **Follow-up:** #130 records the preceding green run for #127; #131 identifies the URI-list test fixture issue; #132 fixes actual CRLF/newline literals and triggers a new CI run.

## Commit #130 — record all-green CI run for the preceding browser-drop fixture fix

- **SHA:** [5daf1b7f590cf56226ae58bbc0f76bcfe3e2c548](https://github.com/silicon-valley-mafia/TDrive/commit/5daf1b7f590cf56226ae58bbc0f76bcfe3e2c548)
- **Message:** review: all CI jobs green on e5ab974 incl. macOS + iOS [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 06:53:54 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Appends a reviewer report that workflow 48245717215 on exact head e5ab974 (#127) completed successfully: 11/11 CI jobs passed, including Generated bindings, static/vulnerability analysis, Tests/frontend (typecheck, lint, Vitest and Go tests), browser contracts, WebKit media contracts, targeted race detector, Android, Linux, Windows, macOS and iOS. Windows Store sideload was skipped by the workflow as designed.
- **Root cause / motivation:** Close out the CI run for #127's happy-dom fixture correction and provide a verified green baseline before continuing the next U3 item.
- **Status:** **CI evidence only; no code changed.** The test helper correction in #127 is validated by the recorded green run. This does not validate later commit #129, which changes URI-list parsing and adds a new test that fails in run #48247417007.
- **Classification:** CI evidence; review documentation.
- **Pros:** Provides a full cross-platform green checkpoint, including previously cancelled Apple jobs; ties the result to the correct #127 SHA.
- **Cons / risks:** This green result applies only to #127. New code after it restarts the validation requirement; do not cite it as validation for #129 or later code.
- **Tests / validation:** Source reviewer log explicitly reports 11/11 jobs success on #127; Store sideload intentionally skipped. Direct workflow-run lookup during this audit did not return historical run objects, so this status is attributed to the source review record.
- **Follow-up:** #131 reports a new test-only defect introduced in #129; #132 repairs the test fixture and requires its own CI result.

## Commit #131 — identify literal backslash separators in URI-list regression tests

- **SHA:** [9ca9888d6af5e0677e23c1c01b6b389f21fbb7c6](https://github.com/silicon-valley-mafia/TDrive/commit/9ca9888d6af5e0677e23c1c01b6b389f21fbb7c6)
- **Message:** review: drop-payload test joins with literal backslash text, not CRLF [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 07:10:51 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds a reviewer finding for run 48247417007 on #129. The URI-list test used urls.join('\\r\\n') in the source literal, producing the four visible characters backslash-r-backslash-n between URLs rather than an actual CRLF pair. The parser therefore saw one long candidate rather than multiple URI-list records, so the expected 21-item result could not be reached. The reviewer also notices the oversized URI-list test used '\\n'.repeat(...), which met the byte count but did not exercise a multi-line string. Requires replacing them with actual JS escape literals '
' and '
'.
- **Root cause / motivation:** The source change in #129 introduced new line-oriented parsing tests, but the fixtures encoded escape characters as literal text.
- **Status:** **Test fixture defect identified; product parser behavior not shown to be broken by this failure.** #132 corrects both test fixtures.
- **Classification:** Reviewer finding; test-data correction; CI diagnosis.
- **Pros:** Correctly isolates the failing assertion to malformed test input and fixes the coverage quality for both parsing and oversized multi-line input.
- **Cons / risks:** If the fixture is not corrected, the test can falsely suggest that the streaming URI-list parser fails to find multiple entries. The oversized input case also would not verify actual line-boundary behavior.
- **Tests / validation:** Run 48247417007: Tests/frontend reported 2,504 passed and one failed at drop-payload.test.ts:57; race, browser, Android, WebKit, static/vulnerability, bindings passed in the snapshot, with Windows/Linux/macOS/iOS still running. The source reviewer explicitly retracts an earlier “no defects” assessment for #129.
- **Follow-up:** #132 changes the fixtures to actual CRLF/newline escapes; #133 adds the new user-facing strings to the translation backlog.

## Commit #132 — correct URI-list test separators and oversized newline fixtures

- **SHA:** [43556251429859ee38ad834b3bbbc6104cb40d0b](https://github.com/silicon-valley-mafia/TDrive/commit/43556251429859ee38ad834b3bbbc6104cb40d0b)
- **Message:** U3: correct URI-list test separators
- **Author/date:** Deepesh J — 2026-12-09 07:23:02 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; frontend/src/modules/drop-payload.test.ts.
- **Code changes:** Changes the URI-list fixture from literal backslash sequences to actual CRLF separators via the JS '\r\n' escape, so each URL is a separate text/uri-list record. Changes the oversized fixtures in drop-payload.test.ts and drop-overlay.dom.test.ts to actual newline characters using '\n', so the tests create real multi-line values instead of a single line containing slash characters. No production source code changes.
- **Root cause / motivation:** Fixes the exact test-fixture bug identified in #131 for run 48247417007.
- **Status:** **Test-only defect corrected; subsequently recorded as passing in CI run 48251548361.**
- **Classification:** Test fix; CI regression correction.
- **Pros:** Makes the 21-URL sentinel and early oversized URI-list tests exercise their intended line-based behavior.
- **Cons / risks:** Does not change or independently harden the parser. Its value depends on CI running the corrected fixtures, which #136 records as 11/11 passing.
- **Tests / validation:** Changes only test files and the review log. The subsequent source review entry #136 reports run 48251548361 on this exact head: 11/11 jobs passed (frontend, bindings, static/vulnerability, race, browser, WebKit, Android, Linux, Windows, macOS and iOS); Windows Store sideload skipped by design. No full local test execution claimed.
- **Follow-up:** #133 adds warning strings to the translation queue; #134/#135 establish the standing session/rolling handover process; #136 records the session start and CI result.

## Commit #133 — add URI-list overflow messages to the translation backlog

- **SHA:** [c25233c160dc1effc4c80855fa4023647554cfc4](https://github.com/silicon-valley-mafia/TDrive/commit/c25233c160dc1effc4c80855fa4023647554cfc4)
- **Message:** T: record URI-list warning strings [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 07:24:13 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds two source strings used by the new oversized URI-list feedback to the translation queue: “URL drop is too large” and “The pasted URL list exceeds the text limit.” The second string was already used by the URL-import modal, and the drop path reuses it. It explicitly says catalog files are not modified yet; localization remains for the later T phase.
- **Root cause / motivation:** #129/#132 add user-visible warning feedback for oversized URI-list drops; those strings must be tracked for all desktop locales.
- **Status:** **Translation tracking added; actual localization not completed by this commit.**
- **Classification:** Documentation; localization backlog.
- **Pros:** Prevents new UX copy from being forgotten during the dedicated translation pass and avoids duplicating an already-used message.
- **Cons / risks:** The warning remains dependent on English fallback until every catalog is updated and verified; a backlog entry alone is not translation support.
- **Tests / validation:** No code or catalog changes; no CI needed.
- **Follow-up:** Complete the catalog audit under item T; #134 moves that item into the updated reviewer queue.

## Commit #134 — replace the initial reviewer workflow with standing START-HERE rules and a refreshed directive

- **SHA:** [1e526729366c9a470788f6b3b1f08fb3fb09aa6b](https://github.com/silicon-valley-mafia/TDrive/commit/1e526729366c9a470788f6b3b1f08fb3fb09aa6b)
- **Message:** review: START-HERE standing rules, copy-paste agent prompt, refreshed directive [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 07:26:26 UTC
- **Files:** creates .review/PROMPT.md and .review/START-HERE.md; substantially rewrites .review/DIRECTIVE.md.
- **Code changes:** Adds a fixed copy/paste session prompt, a reviewer-owned START-HERE guide and a new ordered directive. The directive records D1 (URI-list test correction) as addressed, says the run 48251548361 was still in progress at issue time, and trims the active queue to: fix future-dated AGENT-LOG entries; finish U3; perform translations T; run combined U1–U3 sweep; prepare wrap-up and manual per-OS results. It clarifies the original scope (U1 direct URL, U2 multiple URLs, U3 browser drag/drop/paste) and out-of-scope phases (yt-dlp/page resolution, aria2c/resumable acquisition, FFmpeg/format choice, cookies/logins, channel monitoring and browser extensions). START-HERE sets process precedence, 10-minute heartbeat, one code push per ten minutes, CI on every code commit, no idle while CI runs, owner-only merge, append-only log/review, branch isolation and exact-time/SHA recording. The initial version tells new sessions to read START-HERE, directive and README, inspect recent review/log changes and publish a session-start record.
- **Root cause / motivation:** Previous sessions were losing detailed owner/reviewer instructions, and older README/directive CI budget rules conflicted. This commit creates a standing top-level session guide and explicitly changes the remaining queue after the major U1/U2/U3 feature implementation.
- **Status:** **Review-process infrastructure added; no product issue fixed.** The documented run status was pending when this file was first written; #136 later records that run as fully green.
- **Classification:** Review workflow; documentation/process infrastructure.
- **Pros:** Centralizes task order, owner permissions, CI cadence and session start/end steps; makes it harder to accidentally merge/approve/close PRs or push to another branch; provides a copyable new-session prompt.
- **Cons / risks:** The prompt and START-HERE are process documentation, not enforcement by GitHub. The first version does not yet make every push carry a rolling handover and does not make AGENTS.md explicitly binding; #135 strengthens both. Future reviewer directives may supersede the active queue, so the current file must be reread each session.
- **Tests / validation:** Documentation-only; [skip ci]. No runtime tests.
- **Follow-up:** #135 makes the handover rules per-push and establishes AGENTS.md re-read checkpoints; #136 appends the first session-start and rolling-state log under the new system.

## Commit #135 — require a rolling handover with every push and bind AGENTS.md into session procedure

- **SHA:** [887d15baee827a6be90df5d4183eb206577625dc](https://github.com/silicon-valley-mafia/TDrive/commit/887d15baee827a6be90df5d4183eb206577625dc)
- **Message:** review: rolling state handover (sessions end abruptly), AGENTS.md binding with re-read points [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 08:01:54 UTC
- **Files:** .review/PROMPT.md; .review/START-HERE.md.
- **Code changes:** Strengthens the copy/paste prompt to assume sessions may end at any moment and adds a mandatory state record to every push. START-HERE now says every push (code or notes) must carry a 3–6 line AGENT-LOG state entry containing the post-push head SHA, active item/substep, done/left, exact next action, open questions and last CI run/result. Adds a “push small” rule (commit complete compiling steps; do not hold more than roughly ten minutes of unpushed work). Makes root AGENTS.md and CONTRIBUTING.md mandatory at session start; AGENTS.md is binding for architecture/code, while owner rules govern process. Adds re-read points: entire AGENTS.md/CONTRIBUTING at start; task-specific row and linked architecture guide before a new item; “Commands and generated files” and “Verification” before code pushes; skim approximately every hour. Updates the start checklist to inspect the latest log state and any commits made after it, recover from abrupt termination and record all newly completed CI jobs. Adds exact procedure for conflict with AGENTS.md and notes that reviewer-owned START-HERE/DIRECTIVE/REVIEW files are read-only to the agent.
- **Root cause / motivation:** Reviewer expects sessions to end abruptly, with no guarantee of a final handover. The prior procedure only requested a handover at session end, which may never happen. The project agent guide also needs to be treated as authoritative for architecture, safety and verification rather than relying only on reviewer prompt.
- **Status:** **Process safeguard strengthened; no product feature or bug fixed.**
- **Classification:** Review workflow; session resilience; documentation/process.
- **Pros:** Every push becomes independently recoverable, avoids relying on final cleanup, binds work to project-specific code/data safety guidance, and requires generated-file/verification instructions to be re-read before implementation pushes.
- **Cons / risks:** Adds bookkeeping overhead and requires state entries to stay factual and precise. Re-reading AGENTS.md sections is a process control, not proof those tests or commands actually ran; verification results still need explicit evidence.
- **Tests / validation:** Documentation-only; [skip ci]. No production tests.
- **Follow-up:** #136 starts a session using the new rules, records the previously unlogged CI result, checks review state and sets the next queue item.

## Commit #136 — record session recovery and all-green validation for the URI-list test correction

- **SHA:** [aa530a163d3fe42ecc11f039f5f8381efe0dfb4b](https://github.com/silicon-valley-mafia/TDrive/commit/aa530a163d3fe42ecc11f039f5f8381efe0dfb4b)
- **Message:** D: log session start and rolling state [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 08:05:57 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a session-start recovery entry and an initial rolling-state entry under #135's new procedure. Records branch feature/url-import at head 1e526729..., fetch/checkout/rebase with a clean worktree; the equivalent fetch+checkout+rebase was used because the runner rejected git pull. Records reading START-HERE, DIRECTIVE, README, REVIEW, AGENTS.md and CONTRIBUTING.md; inspection of recent review commits and last agent-log entries; and notes that no REVIEW finding newer than prior agent log was missed. Records the previously unlogged CI result for URI-list fixture correction commit #132: run 48251548361 passed all 11 jobs including Tests/frontend, Generated bindings, static/vulnerability, race, browser, WebKit, Android, Linux, Windows, macOS and iOS; Windows Store sideload was skipped by workflow condition. It also states PR remains open/draft and owner-only merge/ready actions were not taken. The next queue item is correcting two future-dated baseline/design log headings, then remaining U3 sweep, T translations, integrated sweep and wrap-up. It preserves the open QUESTION that non-file DOM drag delivery on WKWebView and WebKitGTK remains unproven from source and requires manual checks.
- **Root cause / motivation:** Implement the new session-recovery standard and capture CI completion that was still described as in progress in an earlier log entry.
- **Status:** **Process/session bookkeeping completed; no product source change.** D1's test fixture repair is now supported by a reported full 11/11 green CI run on #132.
- **Classification:** Session recovery; CI evidence; documentation.
- **Pros:** Reconciles the prior “in progress” status with the later complete run, captures branch/head and reading checklist, and leaves a precise next task and unresolved platform question.
- **Cons / risks:** The CI evidence is transcribed from the source agent log; historical Actions queries during this documentation continuation returned empty run lists. Manual DOM delivery on macOS/Linux remains unknown. A new session record is only a checkpoint, not evidence of additional product functionality.
- **Tests / validation:** Run 48251548361 is reported as 11/11 successful on #132; Store package skipped as designed. No local full test suite was run in this documentation session.
- **Follow-up:** Next source commit #137 begins correcting the timestamp research/logging issue; continue U3, then T, sweep and wrap-up as directed by the branch's current reviewer-owned DIRECTIVE.

## Commit #137 — correct future-dated baseline and design log timestamps

- **SHA:** [d03cc0d487d7f246b24881b9621fb47bbc89e3bd](https://github.com/silicon-valley-mafia/TDrive/commit/d03cc0d487d7f246b24881b9621fb47bbc89e3bd)
- **Message:** D: correct baseline and design timestamps [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 08:11:04 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Appends a correction for the original Baseline and Design headings previously labelled 2026-12-09 18:52 UTC. Git metadata for b2b742cd85f026bfd794145bbaa3693071571112 shows AuthorDate and CommitDate 2026-12-09T00:23:50+05:30, equivalent to 2026-12-08 18:53:50 UTC. Preserves the original append-only entries but explicitly supersedes their headings. Adds a rolling state: D1 is closed by #132 and run 48251548361; timestamp correction is complete; U3 is the next item.
- **Root cause / motivation:** The two earlier headings were future-dated because local time and UTC were confused; the owner required correction from actual Git history.
- **Status:** **Documentation/timestamp correction complete; no product behavior changed.**
- **Classification:** Documentation correction; audit process; session state.
- **Pros:** Restores reliable chronology without rewriting the append-only history and identifies the exact timestamp source.
- **Cons / risks:** The old headings remain visible, relying on the appended correction to supersede them.
- **Tests / validation:** No code or tests changed; [skip ci] appropriate. The log cites run 48251548361 as 11/11 green on #132.
- **Follow-up:** #138 resumes U3 payload hardening.

## Commit #138 — bound browser URL and HTML payload parsing

- **SHA:** [7fb42ab6dbc76420c4e6d428681642722707ea0a](https://github.com/silicon-valley-mafia/TDrive/commit/7fb42ab6dbc76420c4e6d428681642722707ea0a)
- **Message:** U3: bound browser URL and HTML payloads
- **Author/date:** Deepesh J — 2026-12-09 08:30:36 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; drop-payload.test.ts; drop-payload.ts.
- **Code changes:** Adds the shared 8 KiB UTF-8 URL limit before constructing URL objects for URI-list, Firefox and plain-text candidates. Overlong candidates are counted and skipped; valid siblings continue to import with a warning, and an all-overlong set returns a dedicated url-too-large result. Duplicate keys are now parsed URLs with fragments removed while preserving the first original URL string for the actual import, so fragment-only variants do not consume the 21-entry overflow sentinel. The HTML source ceiling expands to roughly 96 MiB plus 64 KiB for a 32 MiB percent-encoded data URI; small fragments (up to 64 KiB) use DOMParser, while larger markup uses a bounded scanner with at most 1,024 tags and 21 extracted media sources. Tests cover normalized fragment dedupe, overlong URLs, valid sibling retention, large HTML data URI and HTML media-source overflow.
- **Root cause / motivation:** The previous classifier could construct URL objects from arbitrarily long candidates, count fragment-only URL variants as separate items, and reject all HTML over 64 KiB even when it contained an eligible large data URI.
- **Status:** **Source hardening implemented; first CI exposed malformed test separators rather than a demonstrated production parser defect.** #139 identifies the fixture errors; #140 corrects them. The separate obsolete HTML-size expectation is updated in #141.
- **Classification:** Resource-bound/security hardening; browser intake improvement; deduplication fix; frontend tests/UX.
- **Pros:** Enforces the URL byte cap before parsing, prevents fragment variants exhausting the item cap, preserves valid links alongside skipped oversized candidates, and extracts large HTML media sources without constructing a second large DOM.
- **Cons / risks:** The large HTML text ceiling can be about 96 MiB plus markup because of percent-encoding expansion. The custom UTF-8 counter and regex scanner are security-sensitive. The 21st candidate is an overflow sentinel, not accepted for upload.
- **Tests / validation:** Adds classifier and DOM regressions. CI 48261533097 on #138 recorded three URI-list fixture failures and one obsolete HTML-size expectation failure; typecheck/lint and seven other jobs passed in the snapshot, while macOS/iOS/WebKit were queued. No local full suite claimed.
- **Follow-up:** #139 isolates the CRLF fixture defect; #140 fixes those fixtures; #141 updates the stale HTML expectation and adds cleanup/duplicate-prevention coverage.

## Commit #139 — reviewer identifies malformed URI-list CRLF fixtures

- **SHA:** [a2b200a0fd14888c0e6c9c6de0d5368d59a9e152](https://github.com/silicon-valley-mafia/TDrive/commit/a2b200a0fd14888c0e6c9c6de0d5368d59a9e152)
- **Message:** review: D-U3-2 on 7fb42ab - 3 new tests join with literal backslash text, not CRLF [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 08:40:33 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds DEFECT D-U3-2. Three new URI-list tests joined items using two literal backslashes before r/n, so the runtime string contained literal backslash characters, not CRLF line boundaries. The affected cases were fragment-normalized 21-item deduplication, mixed oversized/valid URI-list retention, and the overlay warning for an oversized line with a valid sibling. The reviewer also noted that an oversized input test used literal backslash-n and thus did not exercise real line boundaries.
- **Root cause / motivation:** CI 48261533097 showed failures in tests added by #138; reviewer traced the common cause to malformed fixture serialization.
- **Status:** **Test-fixture defect identified; no product fix in this commit.** #140 fixes the three joins.
- **Classification:** Reviewer defect; test diagnosis; CI review.
- **Pros:** Separates malformed test input from parser behavior and avoids unnecessary production changes.
- **Cons / risks:** Without correction, the tests do not exercise separate URI-list records and may misdiagnose the generator/parser.
- **Tests / validation:** Reviewer records three failing tests on run 48261533097; the independent stale HTML-threshold expectation is addressed later. No source behavior changed.
- **Follow-up:** #140 corrects the three joins; #141 updates the HTML expectation.

## Commit #140 — correct browser URI-list CRLF fixtures

- **SHA:** [896ec6536eba70eca6b0b96293cd0e99040c1099](https://github.com/silicon-valley-mafia/TDrive/commit/896ec6536eba70eca6b0b96293cd0e99040c1099)
- **Message:** U3: correct browser URI-list CRLF fixtures
- **Author/date:** Deepesh J — 2026-12-09 08:43:14 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-payload.test.ts.
- **Code changes:** Replaces the three malformed literal-backslash joins with actual JS CRLF escapes in the URI-list regression inputs. No production TypeScript source is changed. The log retains the fixture diagnosis and says the separate obsolete HTML >64 KiB expectation remains.
- **Root cause / motivation:** Direct correction for D-U3-2 from #139; multi-record URI-list tests need actual CRLF boundaries.
- **Status:** **Test-data defect corrected; CI verification pending here.** #141's later log records the CRLF cases passing in the next run.
- **Classification:** Test-only bug fix; CI regression correction.
- **Pros:** Restores valid multi-record test inputs without changing parser implementation.
- **Cons / risks:** The correction alone does not prove parser correctness; it must be covered by CI.
- **Tests / validation:** Only test files and review log changed. No local full suite result claimed. The new CI run was intended to validate it; #141 records the later result.
- **Follow-up:** #141 updates the HTML threshold expectation and adds native-path and batch-cleanup tests.

## Commit #141 — test large HTML extraction, native-path precedence and batch-scoped staging cleanup

- **SHA:** [682a4c7d827e56af7d4ae5f85cfebbbad79c75fa](https://github.com/silicon-valley-mafia/TDrive/commit/682a4c7d827e56af7d4ae5f85cfebbbad79c75fa)
- **Message:** U3: test HTML drops and batch stage cleanup
- **Author/date:** Deepesh J — 2026-12-09 08:54:43 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; drop-payload.test.ts; internal/app/browser_file_import_test.go.
- **Code changes:** Updates the old classifier test from expecting all HTML over 64 KiB to be rejected to asserting that a media source is extracted from markup padded beyond the DOMParser threshold. Adds a DOM test that a matching native Wails path notification during the 250 ms browser-file fallback window suppresses duplicate browser-byte upload. Corrects mixed-payload warning title to “Some dropped items were skipped” and tests that an HTML data URI still imports while an oversized URL sibling is reported. Adds TestEndURLImportBatchAbortsOnlyItsBrowserFileStages: ending a batch removes only its own incomplete browser stage and accounting lease, invokes its completion callback once, preserves a different batch's stage, and later explicit abort cleans the other stage.
- **Root cause / motivation:** #138 changes HTML parsing semantics, making the old oversized-HTML test stale. Native path and browser-byte channels can both report one OS drop, so precedence needs a regression. EndURLImportBatch must clean unfinished owned stages without affecting other batches.
- **Status:** **Tests and wording correction implemented; core frontend/Go test job later passed.** Full cross-platform validation was incomplete/cancelled.
- **Classification:** Regression tests; lifecycle/resource cleanup hardening; UX wording correction.
- **Pros:** Tests dual-channel duplicate suppression, batch-scoped staging cleanup, and mixed valid/skipped payload feedback.
- **Cons / risks:** The stage-ownership test uses distinct batch ids/local temp roots and does not cover a highly concurrent End-vs-begin interleaving. The native marker test simulates state notification rather than a real Wails runtime timing. Translation catalogs are still pending.
- **Tests / validation:** Run 48265440505 on this head reports frontend/Go tests, bindings, static/vulnerability, browser, Android and race passing; Windows passed. Linux AppImage, WebKit, iOS and macOS were cancelled/unfinished by the reviewer to release macOS runners. Run 48263604039 on #140 failed only on the stale HTML threshold assertion after the CRLF tests were fixed. No local test result claimed.
- **Follow-up:** #142 protects internal row move handling; #143 flags a possible stale drag-state risk; #144 records the per-run matrices.

## Commit #142 — protect internal row-move drops from browser-payload classification

- **SHA:** [ab296ed71f053d81c908059547b887202434c722](https://github.com/silicon-valley-mafia/TDrive/commit/ab296ed71f053d81c908059547b887202434c722)
- **Message:** U3: protect internal row moves during browser drops
- **Author/date:** Deepesh J — 2026-12-09 09:04:51 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; internal/app/browser_file_import_test.go.
- **Code changes:** Adds an early if (state.dragState) return in the window drop handler after hiding the overlay, so TDrive's own row move interaction (text/plain = tdrive-move) is not classified as browser data. Adds a DOM regression asserting that while dragState is set, an internal row-move drop is not prevented, routed to URL/data/File import or surfaced as a warning. Strengthens TestBrowserFileImportStageCleansWhenTransferContextIsCanceled by writing and reading a four-byte partial chunk before canceling, then confirming the partial stage directory/token registration is removed.
- **Root cause / motivation:** Internal row drags can bubble to the global browser import drop listener. The listener should leave internal move payloads to the list's own drop handler. Cancellation cleanup should be tested after an actual partial write, not only for empty stages.
- **Status:** **Internal row-move guard and partial-stage cancellation test implemented; reviewer flags a potential overbroad guard risk in #143.**
- **Classification:** Bug fix; internal/external drag routing; cancellation cleanup regression.
- **Pros:** Prevents unrelated browser-import warning on internal row moves; exercises cleanup of partial bytes after cancellation.
- **Cons / risks:** It checks global dragState rather than the exact tdrive-move sentinel. If the source row disappears before dragend bubbles to the list, state can remain set and suppress later browser drops. This risk was raised in #143 and remains unresolved at #144.
- **Tests / validation:** Adds DOM and Go tests. Run 48267102181 on this head: frontend typecheck/lint/coverage/build, Go tests/vet, generated bindings, static/vulnerability, Android, race and browser contracts passed; Linux/Windows/iOS were still in progress and WebKit/macOS queued. This is a partial matrix, not a complete pass.
- **Follow-up:** #143 records R-U3-3; #144 captures the risk and exact CI states. Next source code step should suppress only the tdrive-move payload and test URI-list import with stale dragState.

## Commit #143 — reviewer flags stale drag-state risk in the row-move guard

- **SHA:** [9798f46e3aa3b26d74c1795446c9f2b997977428](https://github.com/silicon-valley-mafia/TDrive/commit/9798f46e3aa3b26d74c1795446c9f2b997977428)
- **Message:** review: D-U3-2 closed; RISK R-U3-3 stale dragState can silence browser drops [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 09:12:20 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Closes D-U3-2 based on run 48265440505 on #141, where frontend/Go tests passed, including CRLF fixtures, HTML extraction behavior and batch stage cleanup. Adds RISK R-U3-3: drop-overlay.ts's broad if (state.dragState) return can leave later browser drops silently ignored if the dragged source row is removed or re-rendered before dragend reaches #file-list. The reviewer notes dragend is attached to the file list, so an element removed during the drag may prevent the event from clearing state. Suggests payload-specific suppression based on text/plain === tdrive-move, or a window capture dragend cleanup. Required regression: stale dragState set, then a URI-list drop should still import.
- **Root cause / motivation:** #142 fixes a legitimate internal-row-drop interaction but uses a broad transient-state test that can suppress unrelated browser drops indefinitely.
- **Status:** **Risk identified; not fixed in this review commit.** D-U3-2 is closed.
- **Classification:** Code-review risk; reliability analysis; regression-test requirement.
- **Pros:** Identifies a potential silent disablement of browser import before it is mistaken for intentional filtering; gives a simple payload sentinel and a reproducer.
- **Cons / risks:** If left in place, a stale dragState can make all subsequent browser drops disappear until a later internal drag resets it.
- **Tests / validation:** Reviewer records run 48265440505 core frontend/Go tests passed; run was then cancelled on platform jobs to free scarce Mac runners. No code changed.
- **Follow-up:** #144 records the risk; #145 should switch to checking the exact tdrive-move payload and add the URI-list-with-stale-state regression.

## Commit #144 — record CI reconciliation and reviewer risk R-U3-3

- **SHA:** [854d8a3345ac2c0bbc922d74e20f0dfea19aac23](https://github.com/silicon-valley-mafia/TDrive/commit/854d8a3345ac2c0bbc922d74e20f0dfea19aac23)
- **Message:** U3: record recovered CI and review risk [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 09:16:20 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Reconciles job states for three source workflows and adds the current rolling state. Run 48263604039 on #140: Browser, Android, race, Windows, generated bindings, static/vulnerability and Linux passed; frontend build failed on obsolete HTML-size expectation; iOS later passed; WebKit and macOS were cancelled; Windows Store sideload was cancelled. Run 48265440505 on #141: frontend/Go tests, bindings, static, browser, Android, race and Windows passed; WebKit, iOS, macOS and Linux/AppImage were cancelled by the reviewer to free Mac runners; Windows Store sideload cancelled. Run 48267102181 on #142: frontend, Go tests/vet, bindings, static, Android, race and browser passed; Linux/Windows/iOS were in progress, WebKit/macOS queued at this snapshot. The log records reviewer risk R-U3-3 and the next source inspection task.
- **Root cause / motivation:** Attach CI results to the exact commit head, distinguish completed jobs from cancelled/queued/in-progress jobs and preserve the newly identified stale-drag-state risk.
- **Status:** **CI/session documentation only; no product fix.** R-U3-3 remains open at this checkpoint. The #142 test job was green, but its full platform matrix was not completed in the log.
- **Classification:** CI evidence; session recovery; risk handover.
- **Pros:** Prevents false-green reporting, gives exact per-run platform status and defines the next reproducible bug fix.
- **Cons / risks:** Job states are snapshots and can change later; queued/in-progress is not a pass. The broad dragState guard remains in source.
- **Tests / validation:** No tests changed. CI records transcribed from branch agent/reviewer logs; historical Actions lookup returned no run objects in this continuation.
- **Follow-up:** #145 should implement exact payload sentinel suppression plus stale dragState URI-list test, then continue U3 batch/cancellation and disk-full audit. WKWebView and WebKitGTK remain manual platform questions.

## Commit #145 — identify internal row moves by exact drop payload

- **SHA:** [c3d4440e998dafd669639de4c2c4eb2f4ebb565c](https://github.com/silicon-valley-mafia/TDrive/commit/c3d4440e998dafd669639de4c2c4eb2f4ebb565c)
- **Message:** U3: identify internal moves by drop payload
- **Author/date:** Deepesh J — 2026-12-09 09:17:48 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/drop-overlay.dom.test.ts; drop-overlay.ts; internal/app/browser_file_import_test.go.
- **Code changes:** Replaces the broad global dragState suppression from #142 with an exact payload test: the window drop handler returns early only when dataTransfer.getData('text/plain') equals 'tdrive-move'. Ordinary browser URI-list/File/data-URI drops are processed even if the source row's drag state is stale. Adds a DOM regression that sets stale dragState and sends a normal URI-list drop, asserting it is prevented and imported; the existing internal-move test still verifies the sentinel does not enter the browser importer. Adds Go tests for browser-stage cleanup on a disk-space check failure after a previously written chunk, and for transferState.stopAndWait draining a partially written browser stage via its cleanup callback before returning. The drain test confirms the stage directory/token are gone and the transfer state can be resumed cleanly.
- **Root cause / motivation:** Directly addresses reviewer risk R-U3-3: dragState is only cleared by a dragend listener on the file list and can remain stale if the source row disappears before dragend bubbles. The exact payload sentinel is the reliable discriminator. Additional Go tests expand staging failure and shutdown evidence.
- **Status:** **R-U3-3 source fix and requested regression added; CI on this head pending in the log.** Disk-full and transfer-drain tests are added, but later runs must prove them.
- **Classification:** Bug fix; UI drag routing; staging cleanup and shutdown regression tests.
- **Pros:** Prevents stale internal drag state from silencing unrelated browser drops; retains suppression for real TDrive row moves; exercises partial stage cleanup on a later-chunk disk-space rejection and verifies transfer drain waits for stage cleanup.
- **Cons / risks:** Exact sentinel matching depends on TDrive's row-move code continuing to use text/plain = tdrive-move. A future different internal payload could reach the browser classifier. Tests use injected callbacks and state simulation; actual WebView event delivery remains separate.
- **Tests / validation:** Adds stale-state URI-list DOM test, disk-space-check failure after a partial write, and transfer-drain cleanup regression. Run 48267102181 on #142: frontend/Go tests, Browser, Android, Static, bindings and race passed; Linux/Windows/iOS in progress; WebKit/macOS queued. The new #145 CI result was pending. No local Go/Vitest run claimed.
- **Follow-up:** #146 expands the requirements audit and adds new blocking findings; #147/#148 address gzip byte corruption; #150/#151 start test-first coverage for batch-lock/reload defects.

## Commit #146 — add formal spec matrix and expanded verification directive

- **SHA:** [73d194c1408d9a42312826449e709b47eb2e39b2](https://github.com/silicon-valley-mafia/TDrive/commit/73d194c1408d9a42312826449e709b47eb2e39b2)
- **Message:** review: spec audit vs public-shed-1 (SPEC-MATRIX 77+32 rows), DEFECTs D-U3-4/5/6, C-U3-7, DIRECTIVE adds V + X [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 09:24:34 UTC
- **Files:** .review/DIRECTIVE.md; .review/REVIEW.md; new .review/SPEC-MATRIX.md.
- **Code changes:** Adds a 77-row requirement matrix and a 32-row verification matrix with status categories T (implemented+tested), U (implemented but untested), P (partial), M (missing), C (contradicts spec) and D (owner decision). At pinned #142, reviewer counts are 40 T and 37 unresolved requirement rows: 13 U, 20 P, 3 M and 1 C. The new directive puts defects first, then U3, a row-by-row spec audit V (write tests first and update evidence/status with code), adversarial suite X, translations, cross-feature sweep and wrap-up. Every matrix row must be T or D before the PR can be considered ready. New findings: D-U3-4 says Go's HTTP transport transparently decompresses Content-Encoding: gzip by default, corrupting .tar.gz/.tgz/.svgz payload bytes under their original compressed names; proposed fix DisableCompression=true and an exact-byte test. D-U3-5 says urlImportBatchBudget.acquire retains the mutex until its release callback, spanning the whole download and upload, blocking begin/end/reserveItem/charge. Also, a renderer reload loses its batch id while begin rejects another batch until the stale batch expires; proposed short critical sections and renderer-start replacement/cancellation tests. D-U3-6 says Windows reserved-name checking strips only the last extension, so NUL.tar.gz/CON.a.b can bypass; illegal Windows characters < > " | ? * also remain. New C-U3-7 says drops/pastes start acquisition immediately although the workflow spec describes a review/remove/confirm step. This is held for an explicit owner decision; do not resolve it unilaterally. The matrix also records suspect cases: 30-minute deadline versus 2GB cap, dataURI flag trusting renderer, abandoned stage holding transfer/keep-awake, startup sweep versus retained multipart stage, retryable URL failures without an action, zero-byte rejection.
- **Root cause / motivation:** Owner required PR #3 to satisfy the broader proposal/verification content in public-shed-1, so reviewer systematically compared the implementation to exact spec files and converted gaps into checkable requirements.
- **Status:** **Process/spec audit expansion; no product defect fixed here.** D-U3-4/5/6 remain open at this commit; C-U3-7 awaits owner decision.
- **Classification:** Specification audit; reviewer findings; test/verification governance.
- **Pros:** Makes omissions measurable, separates partial/missing/unverified/contradictory items and establishes test-first evidence requirements.
- **Cons / risks:** The matrix is reviewer-owned and broad; statuses must remain synced with actual diffs/tests. Passing tests must demonstrably fail without a fix. C-U3-7 cannot close without owner direction.
- **Tests / validation:** Documentation-only. Matrix pins review to #142 and provides initial counts; no product tests run.
- **Follow-up:** #147 starts the gzip data-integrity test-first fix; #150/#151 start lock contention and renderer-reset tests; D-U3-6 and C-U3-7 remain.

## Commit #147 — add test-first gzip byte-preservation regression

- **SHA:** [64f03114c11fa97d7ba30d2f99f684f0f66c74c7](https://github.com/silicon-valley-mafia/TDrive/commit/64f03114c11fa97d7ba30d2f99f684f0f66c74c7)
- **Message:** U3: add gzip byte-preservation regression
- **Author/date:** Deepesh J — 2026-12-09 09:30:18 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download_test.go.
- **Code changes:** Adds TestURLDownloaderPreservesEncodedGzipDownloadBytes. An httptest server sends known gzip bytes with Content-Encoding: gzip, Content-Disposition filename a.tar.gz and matching Content-Length. The test records the request's Accept-Encoding, downloads via URLDownloader and local dialer, then asserts staged bytes exactly equal the original compressed response, the request did not ask for gzip, and display name remains a.tar.gz. Test-only change; production downloader is not fixed yet.
- **Root cause / motivation:** Go's http.Transport enables transparent gzip decompression when it adds Accept-Encoding itself. A server serving .tar.gz/.tgz/.svgz could therefore cause TDrive to stage decompressed bytes while retaining the compressed filename.
- **Status:** **Test-first regression added and later shown to fail on the parent; fix comes in #148.**
- **Classification:** Data-integrity regression test; security/reliability validation.
- **Pros:** Checks exact byte identity, compression negotiation and filename together using a deterministic local server.
- **Cons / risks:** Covers transport-negotiated gzip. A server can send Content-Encoding: gzip unsolicited; policy for that remains a separate item-X question.
- **Tests / validation:** Source log reports run 48271435959 on the test commit failed exactly the new case (43 staged bytes vs 67 original and Accept-Encoding contained gzip); frontend/browser/static/bindings/Android passed, Go tests/race/Linux/Windows failed on this regression and Apple/WebKit jobs were queued. No local Go result claimed.
- **Follow-up:** #148 applies DisableCompression=true; #149 closes the defect and records a separate unsolicited-encoding question.

## Commit #148 — preserve gzip-encoded response bytes

- **SHA:** [6b426e6e56f04ad53ccd2cd25489787add5153b8](https://github.com/silicon-valley-mafia/TDrive/commit/6b426e6e56f04ad53ccd2cd25489787add5153b8)
- **Message:** U3: preserve gzip-encoded URL download bytes
- **Author/date:** Deepesh J — 2026-12-09 09:40:52 UTC
- **Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md; backend/services/file/url_download.go.
- **Code changes:** Adds DisableCompression: true to the private http.Transport used by URLDownloader. Updates the spec matrix P1-12 evidence to reference the gzip regression. The #147 test remains unchanged.
- **Root cause / motivation:** Fixes D-U3-4: Go's default transparent decompression changed downloaded bytes while leaving the remote compressed filename unchanged.
- **Status:** **Source fix implemented; reviewer later closed D-U3-4 based on CI run 48273259649.**
- **Classification:** Bug fix; data-integrity/transport behavior.
- **Pros:** Prevents the transport from negotiating gzip and transparently transforming payload bytes; no application-level decompression or recompression added.
- **Cons / risks:** An origin can still send Content-Encoding: gzip without being asked. The code will preserve those bytes under the server's name; reviewer treats this as item-X policy question, not a defect.
- **Tests / validation:** Run 48273259649 on #148 reported eight non-Apple job groups green: Tests/frontend, race, Static/vulnerability, Browser, bindings, Linux, Windows and Android. macOS still in progress; iOS and WebKit queued in the cited snapshot. No independent historical Actions result retrieved in this session; status attributed to source review.
- **Follow-up:** #149 records D-U3-4 closure and asks for an item-X decision on unsolicited Content-Encoding; #150 begins D-U3-5 lock testing.


## Commit #149 — close gzip data-integrity defect and retain unsolicited encoding as a policy question

- **SHA:** [30e0c2307081a73431eb2b9c3cbf99eec3c7c8d7](https://github.com/silicon-valley-mafia/TDrive/commit/30e0c2307081a73431eb2b9c3cbf99eec3c7c8d7)
- **Message:** review: D-U3-4 closed (run 48273259649), X note on unrequested Content-Encoding [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 09:53:04 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Records D-U3-4 closure using test-first evidence: run 48271435959 on #147's parent failed the new test (43 staged bytes vs 67 expected and Accept-Encoding requested gzip), while run 48273259649 on #148 passed eight non-Apple CI groups: Tests, race, static/vulnerability, browser, generated bindings, Linux, Windows and Android. The reviewer cancelled the baseline run to free macOS runner capacity. Adds a distinct item-X question: a server may send Content-Encoding: gzip even when the client did not request gzip, and the downloader will preserve those encoded bytes under the server-provided filename (for example report.txt). The reviewer asks whether to keep raw bytes as delivered or reject/flag an unexpected content encoding when the filename lacks a compressed extension; this is explicitly not declared a defect.
- **Root cause / motivation:** Preserve the test-first closure and distinguish automatic transport decompression (confirmed corruption) from unsolicited server encoding (a separate product/security policy question).
- **Status:** **D-U3-4 closed according to reviewer CI evidence; unsolicited encoding remains an item-X decision/test question.**
- **Classification:** Reviewer closure; CI evidence; adversarial test planning.
- **Pros:** Uses exact-head CI evidence and avoids reopening a fixed defect based on a different edge case.
- **Cons / risks:** The cited run had eight non-Apple jobs green; macOS/iOS/WebKit were still incomplete in that record. The unsolicited encoding behavior needs a reasoned disposition.
- **Tests / validation:** Run 48273259649 on #148: eight non-Apple groups passed. Run 48271435959 on #147 confirmed the parent failure and was then cancelled by reviewer. No code changed.
- **Follow-up:** #150/#151 add test-first coverage for D-U3-5; item X must document the unsolicited Content-Encoding choice.

## Commit #150 — add test-first URL-batch lock-contention regression

- **SHA:** [3262b4b180aed330cc561c9632a128814931bcd1](https://github.com/silicon-valley-mafia/TDrive/commit/3262b4b180aed330cc561c9632a128814931bcd1)
- **Message:** U3: test URL import batch lock contention
- **Author/date:** Deepesh J — 2026-12-09 09:56:03 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/url_import_budget_test.go.
- **Code changes:** Adds TestURLImportBatchAcquireDoesNotHoldMutexForWholeAttempt. It creates a batch, calls acquire and keeps the returned release callback outstanding, then launches begin from a separate goroutine. The competing begin must return errURLImportBatchActive within 100 ms rather than block on the first attempt's mutex. A sync.Once wrapper guarantees the first lease is released even if the test takes the failure path, and the test verifies the waiting begin then returns.
- **Root cause / motivation:** D-U3-5 says urlImportBatchBudget.acquire retains b.mu until the caller calls release, which spans an entire download and Telegram upload. This unnecessarily blocks begin/end/reserveItem/charge for the duration of network work.
- **Status:** **Test-first regression added; source is expected to fail on the parent.** Run 48275889883 later confirms that failure in both the main Go test and targeted race job.
- **Classification:** Test-first concurrency regression; lock-lifetime verification.
- **Pros:** Separates active-batch rejection from mutex contention; gives a bounded 100 ms criterion and avoids leaking the lock/goroutine on failure.
- **Cons / risks:** A wall-clock threshold can be sensitive to extreme CI load, though the test targets a short in-memory critical section rather than throughput.
- **Tests / validation:** Source log reports run 48275889883 on #150 failed specifically at this new test because begin remained blocked >100 ms, both in main Tests and targeted race. Frontend typecheck/lint/coverage/build passed; Static, Generated bindings, WebKit and Android passed in the snapshot; other platforms were still in progress/queued. No local Go execution claimed.
- **Follow-up:** #151 adds the separate renderer-restart/stale-stage regression. Implement short critical sections and per-attempt identity only after both failing-parent cases are understood.

## Commit #151 — add test-first renderer-restart batch reset and browser-stage cleanup regression

- **SHA:** [94e48e7ce686f5588d6b410c34d1b9501c0ddbee](https://github.com/silicon-valley-mafia/TDrive/commit/94e48e7ce686f5588d6b410c34d1b9501c0ddbee)
- **Message:** U3: test URL import batch reset after renderer restart
- **Author/date:** Deepesh J — 2026-12-09 10:05:48 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/browser_file_import_test.go.
- **Code changes:** Adds TestBeginURLImportBatchReplacesAbandonedRendererBatchAndAbortsItsBrowserStages. It opens a URL batch through App.BeginURLImportBatch, registers an incomplete browser-file stage owned by that token, then simulates a fresh renderer calling BeginURLImportBatch without access to the old token. The new begin must return a distinct token, unregister/delete the old browser stage and invoke its finish callback exactly once.
- **Root cause / motivation:** D-U3-5 identifies that a WebView reload/crash can lose the in-memory batch token. The existing strict begin path rejects a second begin while the old token remains active until its idle expiry or application restart, locking out imports after renderer recovery.
- **Status:** **Second test-first regression added; expected to fail on the parent.** At this point the log records no CI result for the new test yet.
- **Classification:** Test-first lifecycle regression; stale renderer recovery.
- **Pros:** Tests recovery at the App API boundary and includes cleanup of incomplete browser stages as part of replacing the abandoned batch.
- **Cons / risks:** Final behavior must distinguish a genuinely abandoned renderer from a still-live renderer's active batch. A reset must cancel old contexts and prevent late charge/end callbacks from mutating a replacement batch.
- **Tests / validation:** Adds one Go test only; no local run claimed. The previous run 48275889883 confirmed #150's lock contention test fails on the parent. The renderer-reset test is newly added and its own failing-parent CI evidence is pending.
- **Follow-up:** #152 confirms the #150 failure and records the new test as pending; the eventual D-U3-5 fix must address both tests together.

## Commit #152 — confirm D-U3-5 lock failure and record independent SSRF audit

- **SHA:** [c9bb39a37ae6b70956dd14449c5608b6401e47df](https://github.com/silicon-valley-mafia/TDrive/commit/c9bb39a37ae6b70956dd14449c5608b6401e47df)
- **Message:** review: D-U3-5 baseline confirmed, SSRF audit (no defect) + mixed-DNS test for X [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 10:09:55 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Confirms the test-first baseline for D-U3-5: run 48275889883 on #150 failed TestURLImportBatchAcquireDoesNotHoldMutexForWholeAttempt because begin remained blocked beyond 100 ms in both main Tests and targeted race. Reviewer then cancelled remaining jobs to free macOS capacity. Separately audits the SSRF implementation at #148: DNS lookup is performed inside DialContext, every answer is checked, the connection dials the validated IP, proxy use is disabled, redirects are revalidated/re-dialed through the same path, and sensitive headers are removed across authorities. The reviewed IP policy includes IPv4-mapped addresses, well-known NAT64 with embedded IPv4 checks, local-use NAT64, 6to4, Teredo, documentation/reserved IPv6 blocks, CGNAT, loopback/private/link-local, Oracle/AWS/GCP/Azure metadata endpoints, benchmark and multicast ranges. Reviewer reports no new SSRF defect. Adds an item-X test request for mixed DNS answers: if a hostname resolves to both public and private/loopback addresses (example 8.8.8.8 and 127.0.0.1), the entire resolution must be rejected and the private address must never be dialed.
- **Root cause / motivation:** Preserve the concrete failing-parent evidence for D-U3-5 and perform an independent security audit after the recent downloader changes; add a regression for reject-all mixed DNS answers to prevent a future “skip unsafe addresses” relaxation.
- **Status:** **D-U3-5 baseline confirmed; implementation not yet fixed.** SSRF review found no current defect, but the mixed-DNS regression requested for item X remains outstanding.
- **Classification:** Reviewer finding; CI/test evidence; SSRF security audit; adversarial-test planning.
- **Pros:** Confirms the concurrency test genuinely fails on the parent and documents the actual dial-time SSRF control chain. Adds a precise mixed-DNS requirement.
- **Cons / risks:** Source audit is not a substitute for a dedicated mixed-answer regression covering every resolver behavior. The renderer-reset test from #151 has no failing-parent CI proof in this record.
- **Tests / validation:** Run 48275889883 on #150 fails the lock-contention test in main Go tests and targeted race; reviewer cancelled the remaining jobs. No local Go tests in this audit; no result for #151's renderer-reset case is recorded.
- **Follow-up:** Implement D-U3-5 with both test-first cases (short mutex critical sections and renderer-start replacement/cleanup), then add the mixed public/private DNS regression for item X and proceed to D-U3-6 Windows filename tests.

## Commit #153 — scope URL import quota and transfer lifetime to renderer batches

- **SHA:** [5198077d31cb075fca43cc7125eb70032e6046c4](https://github.com/silicon-valley-mafia/TDrive/commit/5198077d31cb075fca43cc7125eb70032e6046c4)
- **Message:** U3: scope URL import quota to renderer batches
- **Author/date:** Deepesh J — 2026-12-09 10:18:44 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/app.go; browser_file_import_test.go; url_import_budget.go; url_import_budget_test.go.
- **Code changes:** Replaces scalar budget state with a per-batch object containing opaque ID, context/cancel function, byte/item counters and, initially, in-flight accounting. Adds replace(parent) to create a new renderer batch, cancel the previous batch and return its previous ID for cleanup. Budget callbacks validate pointer identity and context liveness so an old callback cannot charge a replacement batch. acquire is refactored to release the mutex before network/filesystem work and return the batch context. App.BeginURLImportBatch uses replace and aborts incomplete browser stages from the previous ID. Direct URL downloads/uploads and browser-file staging/uploads are parented to that batch context. Tests cover replacement, context cancellation and stale callback rejection.
- **Root cause / motivation:** D-U3-5 had two test-first failures: the quota mutex was retained across a full download/upload, blocking other budget methods; a renderer reload losing its batch ID could not start a new batch while the old token remained active.
- **Status:** **Core design implemented, but the initial batch needed follow-up test/API cleanup.** CI 48279827742 on this head exposed stale test signatures and unused strict-begin/inFlight paths; #154/#155 address those.
- **Classification:** Concurrency/lifecycle bug fix; resource-accounting refactor; tests.
- **Pros:** Shortens critical sections; cancels renderer-owned work; prevents stale callbacks changing new quota state; ties browser-file and direct URL work to one cancelable context.
- **Cons / risks:** The replacement operation must only be used at the renderer-start boundary. Every callback must retain pointer/context validation. Initial inFlight/release bookkeeping and strict begin semantics were unnecessary and were removed later.
- **Tests / validation:** Adds/updates replacement and stale callback tests. The source log reports run 48279827742 failed Go/race/static compilation because of stale test call signatures and dead symbols; frontend, generated bindings, browser and Android passed in the snapshot. No local Go run claimed.
- **Follow-up:** #154 removes dead paths and aligns tests; #155 fixes remaining return arities; #157 records the corrected CI outcome.

## Commit #154 — align URL-batch tests and callers with renderer replacement

- **SHA:** [db630359c1cb9c5c0b8f0049540215950d4d0f13](https://github.com/silicon-valley-mafia/TDrive/commit/db630359c1cb9c5c0b8f0049540215950d4d0f13)
- **Message:** U3: align URL batch tests with replacement lifecycle
- **Author/date:** Deepesh J — 2026-12-09 10:32:08 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/app.go; browser_file_import_test.go; url_import_budget.go; url_import_budget_test.go.
- **Code changes:** Removes the obsolete strict begin() API and errURLImportBatchActive because App renderer start now always uses replace(). Removes the redundant inFlight counter and release callback; pointer identity and context liveness bind consume callbacks to their owning attempt. acquire now returns remaining bytes, a consume callback, batch context and error. App no longer defers a no-op release. Tests use replace() through a shared helper, test that ending an old ID cannot end a replacement and test that replacement completes promptly while the earlier attempt has a live context. Browser stage tests are migrated to the replacement API.
- **Root cause / motivation:** CI 48279827742 exposed stale test signatures, an unused batch context and redundant strict-begin/inFlight paths after the architecture changed.
- **Status:** **Refactor/test alignment implemented; compile errors remained in early return arities and one test call, fixed in #155.**
- **Classification:** Refactor; compile/test integration; concurrency lifecycle simplification.
- **Pros:** Removes unnecessary state and no-op cleanup; clarifies that batch identity/context protects every callback.
- **Cons / risks:** Return arity changes touched multiple tests and early-return branches; missing one call site prevented compilation until #155.
- **Tests / validation:** CI 48282144290 on this head reported Generated bindings and Browser pass; Static and Android failed because three acquire error returns and one browser test still used the old five-result shape. Main Go/race were in progress in the snapshot. No local run claimed.
- **Follow-up:** #155 corrects the four-result call shape; #157 later records D-U3-5 validation.

## Commit #155 — correct four-result acquire return arity

- **SHA:** [0cea51f16ed9e16a2f2cc6447f8c900a0f9916f8](https://github.com/silicon-valley-mafia/TDrive/commit/0cea51f16ed9e16a2f2cc6447f8c900a0f9916f8)
- **Message:** U3: correct URL batch acquire return arity
- **Author/date:** Deepesh J — 2026-12-09 10:39:52 UTC
- **Files:** .review/AGENT-LOG.md; internal/app/browser_file_import_test.go; url_import_budget.go.
- **Code changes:** Changes acquire error branches to return four values, consistent with the new signature (remaining bytes, consume callback, batch context, error). Updates TestEndURLImportBatchAbortsOnlyItsBrowserFileStages to use the four-result form and updates the function comment after the release callback was removed.
- **Root cause / motivation:** CI 48282144290 found three compile errors in acquire error paths and one stale test call after #154's signature change.
- **Status:** **Compile correction implemented; later run 48283898153 validates the D-U3-5 implementation.**
- **Classification:** Compile/build fix; test integration.
- **Pros:** Minimal correction restores consistency across API return paths and tests.
- **Cons / risks:** No new runtime behavior; correctness still depends on the batch context/pointer design.
- **Tests / validation:** Run 48283898153 on this exact head later reports main Tests/frontend, race, static/vulnerability, generated bindings, Browser, Android, iOS, Linux, Darwin and Windows passed; WebKit remained queued and Windows Store skipped. No local Go run claimed.
- **Follow-up:** #156 records the owner's C-U3-7 ruling; #157 records D-U3-5 completion.

## Commit #156 — owner rules both import behaviours as a persisted Settings choice

- **SHA:** [c7199f688e41ce9b7069d4150143e2ac64c15461](https://github.com/silicon-valley-mafia/TDrive/commit/c7199f688e41ce9b7069d4150143e2ac64c15461)
- **Message:** review: owner ruling C-U3-7 (both behaviours, Settings choice, default = review) + directive 10:45 UTC
- **Author/date:** silicon-valley-mafia — 2026-12-09 10:44:56 UTC
- **Files:** .review/DIRECTIVE.md; .review/REVIEW.md.
- **Code changes:** Records the owner's decision for spec contradiction C-U3-7. Adds a persisted Settings option “Dropped and pasted files” with “Review before importing” (default, matching spec) and “Import immediately” (preserves existing behavior). In review mode, browser byte drops, file drops, Ctrl/Cmd+V file pastes, URL drops and data URIs open the shared review modal; entries can be removed and one confirm starts acquisition. Cancel must delete staged bytes. A second drop while the modal is open must merge into the current review list. Pasted URL lists keep their review step in both modes. Directive asks for six test-first cases: default review/no acquisition before confirm; removing an item prevents acquisition; Cancel cleans stages; immediate mode starts acquisition without modal; setting persists across restart; second drop joins open list. C-U3-7 should become T only with those tests and CI evidence.
- **Root cause / motivation:** The current drop/paste path starts acquisition immediately, while the workflow spec requires review/remove/confirm before transfer. The owner resolves the contradiction by preserving both behaviors and letting the user choose.
- **Status:** **Owner decision recorded; no product implementation in this commit.** C-U3-7 is no longer an owner question, but remains an implementation task.
- **Classification:** Product requirement decision; UX contract; review directive.
- **Pros:** Satisfies the review-first spec while retaining immediate import for users who prefer it.
- **Cons / risks:** Requires persisted setting, modal integration, item merging, cancellation cleanup and careful prevention of premature acquisition.
- **Tests / validation:** Documentation/reviewer instruction only; no code/tests changed.
- **Follow-up:** #157 records D-U3-5 closure and schedules C-U3-7 after D6; #162 begins its test-first implementation.


## Commit #157 — record D-U3-5 CI completion and next work

- **SHA:** [af1667d72032332dee4c0be239f2c32846269a6f](https://github.com/silicon-valley-mafia/TDrive/commit/af1667d72032332dee4c0be239f2c32846269a6f)
- **Message:** U3: record D-U3-5 CI checkpoint and next steps [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 10:53:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records run 48283898153 on #155: Tests/frontend, targeted race, Static/vulnerability, Generated bindings, Browser, Android, iOS, Linux, Darwin and Windows passed; WebKit media contracts remained queued and Windows Store sideload skipped. Reconciles the failing-parent runs 48275889883 (#150) and 48277587253 (#151) with the passing fix-head run. Records D-U3-5 done: quota mutex held only for state admission/charges, renderer replacement cancels stale batch contexts, old browser stages are aborted, stale callbacks cannot charge the replacement budget, and End only clears a matching ID. Direct URL and browser-file transfers now share the batch context. Sets D-U3-6 as next; records the owner ruling for C-U3-7 (both modes, review default) and mixed-DNS test as an item-X task.
- **Root cause / motivation:** Preserve exact-head evidence for the D-U3-5 concurrency/lifecycle fix and hand over the next required defect.
- **Status:** **D-U3-5 recorded as done with test-first failure and passing fix-head CI evidence.** C-U3-7 is decided but still unimplemented.
- **Classification:** CI evidence; bug-hunt closure; session handover.
- **Pros:** Connects both parent failures to the actual passing fix-head test and platform matrix; keeps queued WebKit distinct from green jobs.
- **Cons / risks:** WebKit remains unvalidated; renderer replacement is covered through backend/App tests, not a live manual WebView restart.
- **Tests / validation:** Source log reports run 48283898153 on #155 with main Go/frontend, race, static, bindings, Browser and named platform jobs green; WebKit queued; Store skipped. No local test execution claimed.
- **Follow-up:** #158 adds D-U3-6 test-first cases; #159 fixes the sanitizer; #160 records validation.

## Commit #158 — add test-first Windows filename sanitizer regressions

- **SHA:** [2dd959767ae939ebf00458bcbfca76e1f3ef07bf](https://github.com/silicon-valley-mafia/TDrive/commit/2dd959767ae939ebf00458bcbfca76e1f3ef07bf)
- **Message:** U3: test Windows URL download filename safety
- **Author/date:** Deepesh J — 2026-12-09 10:56:18 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download_test.go.
- **Code changes:** Adds tests for multi-extension DOS device names: NUL.tar.gz must become _NUL.tar.gz and CON.a.b must become _CON.a.b. Adds expected replacement cases for Windows-invalid punctuation: a<b>|c?.mp4 becomes a_b__c_.mp4 and a"b*c.mp4 becomes a_b_c.mp4. No production code changes.
- **Root cause / motivation:** D-U3-6 found that the sanitizer only removed the final extension before comparing reserved device stems and preserved six Windows-invalid characters.
- **Status:** **Test-first regressions added; run 48286314402 later confirms both fail on this parent.**
- **Classification:** Test-first security/portability regression; Windows filename validation.
- **Pros:** Gives exact expected names for both the multi-extension reserved-name bypass and invalid-character mapping.
- **Cons / risks:** Until #159, production code retains the demonstrated Windows filename gaps.
- **Tests / validation:** Source log says run 48286314402 on #158 failed both new tests in Linux and Windows Go test jobs. No local Go run claimed.
- **Follow-up:** #159 compares the name before the first dot and replaces all six invalid characters; #160 records the pass.

## Commit #159 — fix Windows reserved-name and invalid-character handling

- **SHA:** [805ee0857552d5f41c3063a92a24c814b18f6d34](https://github.com/silicon-valley-mafia/TDrive/commit/805ee0857552d5f41c3063a92a24c814b18f6d34)
- **Message:** U3: fix Windows URL download filename safety
- **Author/date:** Deepesh J — 2026-12-09 11:01:47 UTC
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go.
- **Code changes:** Updates safeURLDownloadFilename's rune mapper to replace <, >, double quote, pipe, question mark and asterisk with underscores. Reserved DOS device detection now compares the normalized stem before the first dot, rather than removing only filepath.Ext (the last extension). This catches NUL.tar.gz and CON.a.b while retaining suffix text and existing control/colon/separator removal, trailing dot/space cleanup and UTF-8-safe 180-byte cap.
- **Root cause / motivation:** Fixes the exact D-U3-6 cases proven by #158.
- **Status:** **Source fix implemented; CI run 48288043876 later records both new regressions passing on this exact head.**
- **Classification:** Security/portability bug fix; filename sanitization hardening.
- **Pros:** Prevents multi-extension device-name aliases and maps all six Windows-prohibited punctuation characters to safe underscores.
- **Cons / risks:** Sanitization can map distinct remote names to the same safe name; existing behavior must continue to preserve duplicate files as distinct queue items. This is code-level Windows validation, not a test on a physical Windows device.
- **Tests / validation:** #158 tests retained. Run 48288043876 on 805ee08 reports Tests/frontend, race, Static/vulnerability, Generated bindings, Browser, Android, Linux and Windows passed; Darwin was in progress and iOS/WebKit queued in the cited snapshot. No local Go run claimed.
- **Follow-up:** #160 records D6 closure and sets C-U3-7 review-mode implementation as next.

## Commit #160 — record D-U3-6 CI validation and next handover

- **SHA:** [12a915e3171b0c454d9cdc48d78b7b35e4780b76](https://github.com/silicon-valley-mafia/TDrive/commit/12a915e3171b0c454d9cdc48d78b7b35e4780b76)
- **Message:** U3: record D-U3-6 CI and handover [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 11:26:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Reconciles D-U3-6 baseline and fix-head evidence. Run 48286314402 on #158 failed both new tests in Linux and Windows. Run 48288043876 on #159 passed Tests/frontend, targeted race, Static/vulnerability, Generated bindings, Browser, Android, Linux and Windows; Darwin remained in progress, iOS and WebKit queued, Windows Store sideload skipped. Records adjacent filename coverage (path separators, RFC 5987 UTF-8 names, reserved-name padding, COM/LPT superscript aliases, CONIN$/CONOUT$ and long multibyte extensions) and sets the owner-decided C-U3-7 dual-mode review behavior as next.
- **Root cause / motivation:** Close D-U3-6 using exact test-first and fix-head evidence, then preserve the next step and remaining matrix.
- **Status:** **D-U3-6 recorded done; C-U3-7 implementation is pending.**
- **Classification:** CI evidence; bug-hunt closure; session handover.
- **Pros:** Shows both named tests failing before and passing after the fix, including Windows job coverage; carries forward remaining platform caveats.
- **Cons / risks:** Darwin/iOS/WebKit were not all completed in the snapshot; no physical device manual testing is implied. The review-before-import Settings behavior has not yet been implemented.
- **Tests / validation:** Run 48288043876 on #159: Tests/frontend, race, static, generated bindings, browser, Android, Linux and Windows passed; Darwin in progress, iOS/WebKit queued; Store skipped.
- **Follow-up:** #162 begins test-first coverage for the owner-ratified Settings review gate. V/X/T, integrated U1–U3 sweep and wrap-up remain outstanding.

## Commit #161 — add test-first review gating for dropped URL lists

- **SHA:** [a51c7015d3d8ab7961594650f097ca9c411cf3ce](https://github.com/silicon-valley-mafia/TDrive/commit/a51c7015d3d8ab7961594650f097ca9c411cf3ce)
- **Message:** U3: test review gate for dropped URL lists
- **Author/date:** Deepesh J — 2026-12-09 11:33:38 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts; 34 additions.
- **Code changes:** Adds a transfer DOM regression named “opens URL-list drops in the review modal before starting any acquisition.” It submits two parsed URL-list entries through importURLsForCurrentFolder, expects one call to the shared openURLImportModal with both URLs, and verifies Cancel/null resolution starts neither ImportURLToDriveFS nor BeginURLImportBatch. The commit adds the import function to the test module's import list but makes no production change.
- **Root cause/motivation:** The current URL-list path called enqueueURLImportItems directly and bypassed openURLImportModal, violating the owner ruling that URL-list drops must remain reviewable in both the default Review and Immediate settings modes.
- **Status:** **Test-first regression only; expected to fail on the parent.** The source log states the test is deliberately red until URL-list drops are routed into the shared review session.
- **Classification:** Test-first behavior regression; URL-list import gating; no-premature-acquisition invariant.
- **Pros/cons:** Tests the important negative invariant (no upload and no backend batch on Cancel) while proving both list entries are handed to a single modal. Does not yet cover browser File/data-URI append or Settings persistence; those follow in later commits.
- **Tests/validation:** [skip ci], one frontend DOM test added. No local Vitest execution claimed. The commit message records that the parent `12a915e3171b0c454d9cdc48d78b7b35e4780b76` lacks the review gate, so the modal expectation should fail there.
- **Follow-up:** #162 records the new D-U3-7 security finding; the subsequent C-U3-7 batch extends review gating to browser File/data-URI sources, Settings persistence, cancellation cleanup and appending later drops.

## Commit #162 — close D-U3-5/D-U3-6 and add D-U3-7 filename-control security defect

- **SHA:** [fd5f34caab24307f2b3d9af4bebbd61e2cf4e043](https://github.com/silicon-valley-mafia/TDrive/commit/fd5f34caab24307f2b3d9af4bebbd61e2cf4e043)
- **Message:** review: D-U3-5/6 closed, new DEFECT D-U3-7 (bidi/C1 controls in downloaded names) + directive 11:45 UTC [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 11:35:20 UTC
- **Files:** .review/DIRECTIVE.md; .review/REVIEW.md.
- **Code changes:** Closes D-U3-5 using test-first runs 48275889883/48277587253 as failing-parent evidence and run 48283898153 on the replacement-context fix. Closes D-U3-6 using run 48286314402 on the failing Windows-name tests and 48288043876 on the sanitizer fix. Adds D-U3-7: safeURLDownloadFilename removes C0/DEL and path punctuation but preserves Unicode bidi controls (e.g. U+202E RIGHT-TO-LEFT OVERRIDE), other C1 controls U+0080–U+009F, and uses a private DOS-device-name list that differs from mountpath.IsWindowsReservedComponent. Example Content-Disposition filename*=UTF-8''invoice%E2%80%AEgpj.exe retains U+202E. Reviewer asks for tests that prove bidi/C1 deletion, empty-after-cleaning fallback, shared Windows device-name coverage (including CLOCK$, CONIN$, CONOUT$) and single RFC 2231 decode; use unicode.IsControl and unicode.Bidi_Control, reuse mountpath's shared predicate, and remove redundant second PathUnescape. Adds R-U3-8 as a non-blocking double-percent-decode issue to fix in the same small change if trivial.
- **Root cause / motivation:** A focused filename security review found that C0/DEL checks are not sufficient for untrusted filenames that can reorder or visually disguise text, and the URL-download sanitizer has diverged from the repository's shared portable-name policy.
- **Status:** **D-U3-5 and D-U3-6 closed; D-U3-7 newly identified and not fixed in this commit.** R-U3-8 is an associated parser correctness risk.
- **Classification:** Reviewer security finding; validation closure; new defect; directive update.
- **Pros:** Closes two earlier defects with exact CI evidence, finds a practical file-list/display spoofing issue and directs the implementation to shared path policy rather than a third divergent list.
- **Cons / risks:** Until fixed, malicious Content-Disposition/URL names can carry bidi/C1 characters into staged names and user-facing metadata. The double-decode issue can change literal percent sequences in filenames.
- **Tests / validation:** Documentation-only; no code changed. Cites exact test-first and fix-head runs for D-U3-5/6; D7 tests are the next required action.
- **Follow-up:** #163 adds failing-parent tests for D-U3-7 and R-U3-8; #165 implements the sanitizer; #165 adds R-U3-9 for other Unicode format/separator characters.


## Commit #163 — add test-first bidi/C1, shared-device-name and RFC 2231 regressions

- **SHA:** [b07e168c4794640127f787b1277c1e1442a3e090](https://github.com/silicon-valley-mafia/TDrive/commit/b07e168c4794640127f787b1277c1e1442a3e090)
- **Message:** U3: test bidi and shared device-name rules
- **Author/date:** Deepesh J — 2026-12-09 11:42:22 UTC
- **Files:** .review/AGENT-LOG.md; backend/mountpath/path_test.go; backend/services/file/url_download_test.go; internal/app/browser_file_import_test.go.
- **Code changes:** Adds URL sanitizer tests for RLO U+202E (invoice%E2%80%AEgpj.exe -> invoicegpj.exe), bidi isolate controls U+2066/U+2069, C1 U+0085, empty-after-cleaning fallback to the URL basename, shared Windows aliases CLOCK$, CONIN$ and CONOUT$, and RFC 2231 double decode (100%2525.txt must remain 100%25.txt). Adds tests proving safeURLImportDisplayName sanitizes browser/data-URI display names through the shared name boundary, including a direct browser-stage test. Extends mountpath.IsWindowsReservedComponent's test cases for CONIN$/CONOUT$ and case/extension variants.
- **Root cause / motivation:** Test-first proof required for D-U3-7: current URL code retains bidi/C1 characters, the local reserved-name switch lacks CLOCK$, the shared path helper lacks CONIN$/CONOUT$, a cleaned empty value needs fallback, and mime.ParseMediaType already decodes RFC 2231 filename*.
- **Status:** **Test-only regressions added; the source review log reports baseline failures on the current code.** #165 implements the fix.
- **Classification:** Test-first security regression; filename sanitization; parser correctness; shared policy consistency.
- **Pros:** Covers URL-path/Content-Disposition, browser File and data-URI naming boundaries; consolidates device-alias expectations and proves the double-decode case.
- **Cons / risks:** These are unit/integration boundary tests; they do not themselves validate OS file creation for every bidi/C1 codepoint. The baseline run also contains an independent C-U3-7 frontend failure.
- **Tests / validation:** Source log reports run 48294438513 on this test-only head: D7 tests failed in Linux, Windows and race jobs; Static, Generated bindings, Browser and Android passed; frontend coverage failed separately on the C-U3-7 modal baseline (2,517 passed, one failed); Darwin, iOS and WebKit were cancelled; Store sideload skipped. No local Go run claimed.
- **Follow-up:** #164 captures the baseline; #165 updates the shared sanitizer and reserved-name helper.

## Commit #164 — record D-U3-7 test-first baseline and session recovery

- **SHA:** [09c107757901749889736a524315509eac7a7ce0](https://github.com/silicon-valley-mafia/TDrive/commit/09c107757901749889736a524315509eac7a7ce0)
- **Message:** U3: record D-U3-7 recovery state [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:10:34 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the recovered branch head and work state, and preserves run 48294438513's distinction between D7 backend/race/Windows failures and the independent C-U3-7 frontend test-first failure. Logs that the proposed source patch is to update url_download.go and mountpath/path.go after the failing-parent evidence has been captured, with focused Go verification required.
- **Root cause / motivation:** Make the active work recoverable across a session boundary and avoid misattributing the C-U3-7 frontend failure to the D7 sanitizer tests.
- **Status:** **Documentation/session recovery only; no product fix.** D-U3-7 test-first baseline is now recorded.
- **Classification:** CI evidence; session handover; bug triage.
- **Pros:** Keeps exact parent head, test failure causes and next source action together; distinguishes unrelated failing requirements.
- **Cons / risks:** The status is a point-in-time CI snapshot; queued/cancelled platform jobs are not passes.
- **Tests / validation:** Source log reports D7 tests red in Linux/Windows/race; 2,517 frontend tests passed with one C-U3-7 failure. No local Go execution claimed.
- **Follow-up:** #165 applies the D7/R-U3-8 fix; #165 reviews its diff and raises R-U3-9.

## Commit #165 — sanitize bidi/C1 runes, reuse shared device list and avoid double decoding

- **SHA:** [8d59872037a5bd37a0d0c58ebe6fb3e2c84110e5](https://github.com/silicon-valley-mafia/TDrive/commit/8d59872037a5bd37a0d0c58ebe6fb3e2c84110e5)
- **Message:** U3: sanitize bidi and C1 characters in imported names
- **Author/date:** Deepesh J — 2026-12-09 12:15:06 UTC
- **Files:** .review/AGENT-LOG.md; backend/mountpath/path.go; backend/services/file/url_download.go.
- **Code changes:** Adds unicode-aware filename cleaning: removes runes for which unicode.IsControl or unicode.Is(unicode.Bidi_Control, r) is true, while retaining underscore replacement for Windows-invalid punctuation. Extracts sanitizeURLDownloadFilename so direct URL Content-Disposition/path fallback and safeURLImportDisplayName use the same sanitizer. Reuses mountpath.IsWindowsReservedComponent instead of the URL service's private DOS-device list, and adds CONIN$/CONOUT$ to the shared predicate. If a server-provided Content-Disposition name sanitizes to empty, it falls back to the URL path basename and sanitizes that. Removes the extra url.PathUnescape: mime.ParseMediaType already RFC 2231-decodes filename*, and url.URL.Path is already decoded by url.Parse. This intentionally means plain filename="caf%C3%A9.mp4" and browser file name a%20b.txt remain literal percent strings; only filename* is RFC 2231 decoded once.
- **Root cause / motivation:** Fixes D-U3-7 and R-U3-8 proven by the failing-parent tests in #163.
- **Status:** **Source fixes implemented; reviewer later closed D-U3-7 using run 48299674446.** A new R-U3-9 remains for non-bidi Unicode format and separator characters.
- **Classification:** Security fix; filename sanitization; shared policy refactor; RFC 2231 parsing correction.
- **Pros:** Removes bidi/C1 spoofing/control runes; one shared device-alias rule for file paths and URL staging names; keeps names valid UTF-8 within existing length cap; prevents double percent-decoding; guarantees a usable URL-path fallback when the server name cleans empty.
- **Cons / risks:** unicode.IsControl plus the Bidi_Control property does not cover all Unicode Cf format characters or Zl/Zp separators; reviewer flags this in #165. Literal percent in plain filename= and browser File names is a deliberate semantic change that must be documented, not later reverted.
- **Tests / validation:** Run 48294438513 on #163 records failing-parent evidence for the new cases. Fix-head run 48299674446 on #165 reports targeted race, Linux and Windows Go tests, Static/vulnerability, generated bindings, Browser and Android passing; the main frontend suite still failed only the separate C-U3-7 modal baseline (2,517 passed, one failed). Darwin/iOS/separate WebKit remained queued/cancelled. No local Go/gofmt run claimed.
- **Follow-up:** #165 closes D-U3-7 and adds R-U3-9 (Cf/Zl/Zp, preserving ZWNJ/ZWJ); #167 records closure and the new C-U3-7 next task.

## Commit #166 — reviewer confirms D-U3-7 sanitizer review and opens R-U3-9

- **SHA:** [99378d805a0faea6d1d163b5a0f43c393db64abf](https://github.com/silicon-valley-mafia/TDrive/commit/99378d805a0faea6d1d163b5a0f43c393db64abf)
- **Message:** review: D-U3-7 fix read (close on CI 48299674446), RISK R-U3-9 format characters [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 12:23:48 UTC.
- **Files:** .review/REVIEW.md only; 14 lines added.
- **Code changes:** The reviewer assesses D-U3-7 commit 8d59872: sanitizer drops Unicode controls and bidi-control runes, uses the shared Windows-reserved-component helper (including CONIN$/CONOUT$), falls back to the URL basename if cleaning empties the name, and removes the second percent decode (R-U3-8). Plain filename= stays literal while filename* is decoded once by MIME parsing. The reviewer identifies R-U3-9: Unicode format characters (Cf) and line/paragraph separators (Zl/Zp) survive. The proposed rule removes them except ZWNJ U+200C and ZWJ U+200D, which preserve Persian/Indic spellings and emoji join sequences.
- **Root cause/motivation:** Confirm the sanitizer against the requested requirements, preserve the filename parsing decision, and record remaining visually deceptive or line-breaking characters for the adversarial X phase.
- **Status:** Reviewer assessment is conditional on exact-head CI; the note says to close D-U3-7 only after run 48299674446 on 8d59872 shows race, Linux and Windows Go jobs green. R-U3-9 remains open and non-blocking here.
- **Classification:** Reviewer feedback; Unicode filename security; sanitizer acceptance criteria.
- **Pros/cons:** Documents the plain filename versus filename* distinction and defines a concrete policy for remaining invisible characters while preserving ZWNJ/ZWJ. It is a review note, not implementation or test evidence.
- **Tests/validation:** Review-only [skip ci]; no product tests changed. It cites test-first run 48294438513 on b07e168 and requests exact-head closure through run 48299674446 on 8d59872; it does not claim the latter has completed.
- **Follow-up:** #167 records D-U3-7 closure/C-U3-7 handover; later R-U3-9 work applies and tests the Cf/Zl/Zp policy while preserving ZWNJ/ZWJ.

## Commit #167 — record D-U3-7 closure and C-U3-7 implementation handover

- **SHA:** [a86691599f71a72359daf14b1f06002fe6edd4a8](https://github.com/silicon-valley-mafia/TDrive/commit/a86691599f71a72359daf14b1f06002fe6edd4a8)
- **Message:** U3: record D-U3-7 closure and C-U3-7 next step [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:26:33 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records D-U3-7 completion and the exact test-first/CI mapping: #163 parent tests failed in 48294438513; #165 fix-head 48299674446 had race/Linux/Windows/Static/bindings/Browser/Android green. The main Tests/frontend job failed only on the C-U3-7 URL-list drop modal baseline: 2,517 passed, one failed because openURLImportModal was not called. Logs that browser File and data-URI display names route through the shared safe name sanitizer; plain filename= percent escapes and browser literal percent names are preserved. Adds the next queue: implement the six test-first review/immediate Settings cases; then U3 stale drag-state confirmation; V spec verification; X starting with R-U3-9; T translations; integrated sweep and wrap-up.
- **Root cause / motivation:** Close the D7 task in the cross-session log and ensure the known frontend failure is attributed to the next owner-directed feature, not the sanitizer.
- **Status:** **D-U3-7 done in source log; C-U3-7 still unimplemented.**
- **Classification:** CI evidence; bug-hunt closure; session handover.
- **Pros:** Preserves exact fix-head evidence and the separate C-U3-7 failure; creates a clear next task.
- **Cons / risks:** WebKit/macOS/iOS manual delivery remains unknown; R-U3-9 is still open and queued for adversarial review.
- **Tests / validation:** Run 48299674446 on #165: race, Linux, Windows, Static, generated bindings, Browser and Android passed. Frontend coverage failure only at C-U3-7 modal baseline; 2,517 tests passed / 1 failed. Darwin/iOS/WebKit queued/cancelled; Store skipped.
- **Follow-up:** #168 adds Phase F1–F10 and Phase Z final acceptance criteria; #169 corrects the CI workflow budget rule.

## Commit #168 — add Phase F feature build-out and Phase Z rigorous final testing

- **SHA:** [d10d5b1863c3492a19e7cd9828b5a8f3e21dc181](https://github.com/silicon-valley-mafia/TDrive/commit/d10d5b1863c3492a19e7cd9828b5a8f3e21dc181)
- **Message:** review: Phase F (feature build-out F1-F10) + Phase Z (rigorous final testing) per owner 2026-12-09 18:05 IST
- **Author/date:** silicon-valley-mafia — 2026-12-09 12:40:27 UTC
- **Files:** .review/DIRECTIVE.md; .review/REVIEW.md; .review/SPEC-MATRIX.md.
- **Code changes:** Expands the reviewer directive based on the owner's request to finish missing/partial user-facing features as well as rigorous tests. Adds ten feature workstreams F1–F10: (F1) backend URL preflight through the same pinned SSRF dialer, HEAD with Range GET fallback, per-URL validity/accessibility/size states and bounded parallelism; (F2) review modal destination/encryption details and deselect controls; (F3) stable crypto.randomUUID item identity across modal, queue, Activity and retry; (F4) distinct resolving/downloading/staged/uploading/done states and phase-specific failures; (F5) real URL acquisition+upload retry only when Telegram outcome is known not-unknown; (F6) pause remaining queue if active drive changes, then resume original drive or cancel; (F7) .part staging/atomic rename and startup/hourly 24h cleanup for owned abandoned stages; (F8) content sniffing plus warning on MIME/name mismatch, blocking HTML error pages, never rendering SVG inline; (F9) WHATWG Fetch bad-port rejection, no HTTPS-to-HTTP redirect, idle timeout policy instead of a fixed 30-minute total; (F10) Playwright E2E for URL list, selection, confirm, partial failure, duplicate names, queue saturation, drive switch, file drops, clipboard image paste and both C-U3-7 modes. All F rows begin M (missing).
  Adds Phase Z with nine rigorous acceptance checks: Go fuzz targets for filename sanitizer/Content-Disposition/URL/IP policy; frontend seeded property tests for drop parser and stable IDs; mutation checks on ten critical safeguards with at least five proven on throwaway branches by the reviewer; three consecutive full CI runs green on one final head; race detector -count=3; manual OS test steps; and reviewer-run extended fuzz/live URL tests. All Z rows begin M.
  The directive preserves C-U3-7, U3 finish, V (all matrix rows T or D), X adversarial audit, T translations, combined sweep and wrap-up. Defines reviewer defaults (RD) for policy points: bad ports, refuse HTTPS→HTTP, 60-second idle timeout, 24-hour scratch expiry, warn rather than block MIME mismatch, SVG stored as file only. They may be overridden by owner and must be listed in PR wrap-up under decisions to confirm.
- **Root cause / motivation:** Owner clarified that PR #3 must deliver the missing user-facing functionality and undergo rigorous final verification, not merely close the first three U1–U3 defects and produce a summary.
- **Status:** **Specification/acceptance scope expanded; no product code fixed.** F1–F10 and Z-01–Z-09 are additional mandatory work before PR readiness.
- **Classification:** Specification expansion; feature roadmap; verification/quality gate.
- **Pros:** Converts 33 non-T feature/behavior gaps into ten staged feature workstreams and a formal final test gate. Makes explicit that “all commits audited” is not equivalent to “PR satisfies spec.”
- **Cons / risks:** Substantially increases scope and effort; feature IDs and underlying matrix rows must remain synchronized. Reviewer defaults are not owner decisions until confirmed. All F and Z statuses begin missing.
- **Tests / validation:** Documentation-only. The commit itself omitted [skip ci] and triggered run 48304064489, which the reviewer later cancelled; #169 clarifies that only one workflow run is permitted per four code commits, so review-only commits must carry [skip ci].
- **Follow-up:** #169 clarifies the owner CI budget; #162 test-first Settings review gate remains the next product implementation, followed by F1–F10, V/X/T, sweep and Z.

## Commit #169 — re-confirm four-code-commit CI budget and push semantics

- **SHA:** [7b1127f8a492b0b2897bdf08e7eb91c62f358ca9](https://github.com/silicon-valley-mafia/TDrive/commit/7b1127f8a492b0b2897bdf08e7eb91c62f358ca9)
- **Message:** review: CI budget is owner rule 2 again - one workflow run per 4 code commits (owner 2026-12-09 18:11 IST) [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 12:45:13 UTC
- **Files:** .review/DIRECTIVE.md; .review/REVIEW.md; .review/START-HERE.md.
- **Code changes:** Re-establishes the owner rule: at most one workflow run per four code commits. Code commits 1–3 in a batch carry [skip ci]; the fourth triggers the run and must be the final commit on that push, because GitHub evaluates skip directives on the pushed HEAD. Reviewer-only .review changes always use [skip ci] and do not count. Heartbeat/rolling-state pushes should still occur about every ten minutes; test-first red evidence must be arranged within the four-code-commit batch rather than triggering an extra run. Phase Z's three full runs and mutation checks are the reviewer's own runner responsibility; the implementation agent should not push mutation branches or trigger extra CI.
- **Root cause / motivation:** START-HERE still incorrectly said every code commit runs CI, conflicting with the older four-commit budget and owner intent. The owner explicitly reconfirmed that the budget is authoritative and corrected the precedence.
- **Status:** **Process/CI governance correction; no product source change.**
- **Classification:** Reviewer workflow; CI budget clarification; process safety.
- **Pros:** Prevents accidental extra workflow consumption and clarifies the subtle rule that the CI-triggering commit must be the last commit in the pushed batch; reserves Phase Z independent runs to the reviewer.
- **Cons / risks:** Requires tracking code commit count separately from documentation/reviewer-only commits. Pushing a [skip ci] documentation commit after the fourth code commit can suppress the intended workflow for the batch.
- **Tests / validation:** Documentation-only and [skip ci]. Reviewer notes #168 inadvertently triggered run 48304064489 because its review commit lacked [skip ci]; it was cancelled after the budget was clarified.
- **Follow-up:** New code and test commits must follow the four-code-commit cadence; continue from #170 and include a rolling handover entry on every push. No merging, approval, closing or ready action is permitted.

## Commit #170 — recover C-U3-7 implementation state and restate acceptance cases

- **SHA:** [c3e8a5cbf425ab89be0c7c8b884859bd5b8fbe79](https://github.com/silicon-valley-mafia/TDrive/commit/c3e8a5cbf425ab89be0c7c8b884859bd5b8fbe79)
- **Message:** U3: record recovered C-U3-7 session state [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:50:02 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a recovery/rolling-state entry after the Phase F/Z expansion and owner decision. Records recovered source head #169, current directive GO, D-U3-7 closure, known C-U3-7 frontend failure from run 48299674446 (2,517 tests passed / one failure at the URL-list review-modal expectation), and the six acceptance cases: default review without acquisition; remove before confirm; Cancel cleans staged sources; immediate mode; Settings persistence across restart; and append a second drop into the open review.
- **Root cause / motivation:** Handover from filename sanitizer work into the owner-decided review/immediate workflow; the existing code still acquires browser drops without the required review default.
- **Status:** **Session documentation only; C-U3-7 remains unimplemented.** Preserves the exact known baseline failure before adding test-first coverage.
- **Classification:** Session recovery; CI evidence; implementation planning.
- **Pros:** Keeps product policy, known baseline failure and six acceptance cases explicit; distinguishes C-U3-7 from the previously closed D-U3-7 sanitizer.
- **Cons / risks:** A state record is not product implementation or validation. The review-first workflow must clean all source references if the modal closes or destination changes.
- **Tests / validation:** No code/test change. It cites run 48299674446 on #165: race/Linux/Windows/static/bindings/browser/Android passed; frontend had one C-U3-7 failure; Apple/WebKit jobs incomplete.
- **Follow-up:** #171–#178 build test-first coverage; then implement the settings preference and shared review session.

## Commit #171 — add test-first browser File review and Cancel cleanup

- **SHA:** [d177b1328a160451728c846a4fc864572125129d](https://github.com/silicon-valley-mafia/TDrive/commit/d177b1328a160451728c846a4fc864572125129d)
- **Message:** C-U3-7: test staged browser file review cancellation [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:57:49 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds mock seams for stageBrowserFileForReview, stageBrowserDataURIForReview, discardBrowserFileReviewStage and appendURLImportReviewItems. Adds a DOM test that clears the persisted mode (exercising default review), drops a File, expects a review source to be staged and the modal opened, verifies neither direct browser import nor URL upload happens before confirmation, then resolves the modal with Cancel and checks the stage is discarded and no backend upload bridge is called.
- **Root cause / motivation:** The owner requires review-before-import by default and Cancel must discard unconfirmed sources; the previous path imported a browser File immediately.
- **Status:** **Test-first case added; production behavior unchanged and expected to fail on the current implementation.**
- **Classification:** Test-first UX/transfer regression; mock seam preparation.
- **Pros:** Tests the negative condition (no acquisition before confirm) and cleanup after Cancel, not just modal visibility.
- **Cons / risks:** The bridge methods are mocked at this point; passing the test later will not alone prove backend staging lifecycle.
- **Tests / validation:** [skip ci], code commit 1/4 of the test-first batch. No local Vitest run. Existing red baseline is source-log run 48299674446.
- **Follow-up:** #172 tests data-URI review/cancel and immediate-mode compatibility.

## Commit #172 — add test-first data-URI review and immediate File mode

- **SHA:** [d9c09ebb6bd4735ca31510fae1778ed45ea42381](https://github.com/silicon-valley-mafia/TDrive/commit/d9c09ebb6bd4735ca31510fae1778ed45ea42381)
- **Message:** C-U3-7: test data URL review and immediate mode [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:58:39 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds a test where a pasted image data URI is inspected and staged for review, opens the shared modal in default-review mode, and when the user cancels verifies the review source is discarded and direct data-URI import never runs. Adds a test that explicitly selects immediate mode, then verifies a dropped File goes directly to importBrowserFile without opening the modal or creating a review stage.
- **Root cause / motivation:** Completes two sides of the owner ruling: default review also applies to pasted image/video data URIs; immediate mode preserves previous behavior when explicitly selected.
- **Status:** **Test cases added; no production implementation yet.**
- **Classification:** Test-first feature behavior; regression coverage.
- **Pros:** Prevents a partial implementation that gates File drops but forgets data-URI paste, and protects immediate mode.
- **Cons / risks:** Mocked staging/inspection functions do not yet verify real cleanup or bridge chunking. Immediate data-URI behavior is added in #176.
- **Tests / validation:** [skip ci], code commit 2/4. No local suite run.
- **Follow-up:** #173 adds remove-before-confirm and second-drop append behavior; #176 adds immediate data-URI coverage.

## Commit #173 — test selection removal and appending a second File drop

- **SHA:** [7399730c1299703ef3be786cbd3ba981a077b157](https://github.com/silicon-valley-mafia/TDrive/commit/7399730c1299703ef3be786cbd3ba981a077b157)
- **Message:** C-U3-7: test review selection and second-drop append [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 12:59:30 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds a test where the review modal returns only the retained first URL from a two-URL input; only that URL may reach ImportURLToDriveFS, proving a removed URL is not acquired. Adds a second test that opens a review for a URL list, leaves its modal promise pending, then imports another browser File. The second File must be staged and passed to appendURLImportReviewItems; the modal must not reopen and neither source is acquired before the first review resolves.
- **Root cause / motivation:** The owner requires removable entries to have real effect, and close-together drops must merge into one active review instead of opening nested dialogs or bypassing review.
- **Status:** **Test-first cases added; production behavior unchanged.**
- **Classification:** Test-first UX regression; selection semantics; review-session concurrency.
- **Pros:** Covers URL selection and multi-source intake into one review session, with no early acquisition.
- **Cons / risks:** The append function is mocked; production must handle append failure, destination changes, list cap and cancellation cleanup.
- **Tests / validation:** [skip ci], code commit 3/4. No local Vitest run.
- **Follow-up:** #174 adds Settings persistence; #177 extends append tests to a second URL list.

## Commit #174 — test default review setting and persistence across Settings remount

- **SHA:** [a06f04501e2dcc2f58b42f4087deee02e219d419](https://github.com/silicon-valley-mafia/TDrive/commit/a06f04501e2dcc2f58b42f4087deee02e219d419)
- **Message:** C-U3-7: test dropped-file Settings default and persistence
- **Author/date:** Deepesh J — 2026-12-09 13:00:31 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/ui/settings/settings-window.dom.test.ts.
- **Code changes:** Adds a Settings DOM test that clears tdrive.dropped-paste-mode.v1, mounts and opens Settings, verifies the selector defaults to review and offers exactly review/immediate, changes the setting to immediate, checks localStorage, unmounts/remounts Settings and checks that the value is restored.
- **Root cause / motivation:** The owner ruling requires a persisted Settings preference, review as default and immediate as alternate. A store-only unit test would not prove the Settings UI is connected.
- **Status:** **Test-first Settings requirement added; product setting/UI does not yet exist.**
- **Classification:** Test-first Settings feature; persistence regression.
- **Pros:** Verifies default and persisted value through the mounted UI.
- **Cons / risks:** First test version reads module-scoped host after it is reset to null; TypeScript can narrow it to never. #175 corrects the test fixture.
- **Tests / validation:** This is code commit 4/4 and the CI-triggering push for the baseline batch. Source log later records run 48307613860 failing frontend typecheck on the remount assertion before Vitest ran; intended behavioral failures were therefore not captured on this head.
- **Follow-up:** #175 corrects the test-only host lookup; #180 records the exact run and expected next test-batch CI.

## Commit #175 — fix Settings remount test host lookup

- **SHA:** [8e21cc5d652b4855d49f0b34bfa27bce733ab61f](https://github.com/silicon-valley-mafia/TDrive/commit/8e21cc5d652b4855d49f0b34bfa27bce733ab61f)
- **Message:** C-U3-7: fix Settings remount test host lookup [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 13:04:02 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/ui/settings/settings-window.dom.test.ts.
- **Code changes:** Replaces the post-remount optional-chain access through module-scoped host with a fresh document.getElementById('settings-modal') query, preserving the persistence assertion.
- **Root cause / motivation:** CI 48307613860 typecheck narrowed the mutable module-level host to null after teardown assignments; the old query inferred an invalid never property access.
- **Status:** **Test compile defect fixed; no product code changed.** The prior CI run checked #174 and cannot validate this correction.
- **Classification:** Test-only TypeScript fix; CI repair.
- **Pros:** Queries the mounted DOM after remount and avoids stale variable narrowing.
- **Cons / risks:** The test remains coupled to the settings modal DOM id. Vitest still needs to run.
- **Tests / validation:** [skip ci], test correction. #180 records #48307613860; no behavioral result for the corrected fixture yet.
- **Follow-up:** #176 adds immediate-mode data URI coverage; #177 covers URL lists in both modes and second URL append.

## Commit #176 — test immediate-mode data URI import

- **SHA:** [9ca28109dce7bcdf8b9826c922a21b83846f2848](https://github.com/silicon-valley-mafia/TDrive/commit/9ca28109dce7bcdf8b9826c922a21b83846f2848)
- **Message:** C-U3-7: test immediate data URI behavior [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 13:07:24 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds a test selecting immediate mode and invoking image data-URI intake; it asserts importBrowserDataURI is called, the review modal is not opened and no review-stage source is created.
- **Root cause / motivation:** The #172 immediate-mode test protected File drops only; the Settings mode also applies to inline image/video data URI drops.
- **Status:** **Test-first immediate data-URI coverage added; production routing still absent.**
- **Classification:** Test-first compatibility regression.
- **Pros:** Prevents a mode-specific regression affecting pasted image/video data.
- **Cons / risks:** Test uses mocked inspection/import functions; later code must retain the backend 32 MiB cap and aggregate batch accounting.
- **Tests / validation:** [skip ci], code commit 2 in the subsequent four-code batch. No local run.
- **Follow-up:** #177 tests URL lists in immediate mode and second URL append; #178 tests confirmation-only acquisition.

## Commit #177 — test URL-list review in immediate mode and second URL-list append

- **SHA:** [9444d5a61a8d8063174339aa64c8538ac85c5c9c](https://github.com/silicon-valley-mafia/TDrive/commit/9444d5a61a8d8063174339aa64c8538ac85c5c9c)
- **Message:** C-U3-7: test URL review mode and second URL append [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 13:08:07 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds a test selecting immediate mode and then pasting a URL list; it must still open the review modal and not start URL upload before confirmation. Adds a second test where a first URL list opens a pending modal and a second URL list arrives; appendURLImportReviewItems must be called, the modal must not reopen and no acquisition starts while the review remains open.
- **Root cause / motivation:** The owner decision intentionally treats URL-list paste differently from browser File/data URI: URL lists are always reviewable regardless of the immediate File/data-URI preference.
- **Status:** **Test cases added; production behavior unchanged.**
- **Classification:** Test-first UX consistency; review-session append.
- **Pros:** Makes mode semantics explicit and covers append for both browser Files and URL lists.
- **Cons / risks:** Mocked append does not prove production modal state merging or combined 20-item enforcement; #181 implements this.
- **Tests / validation:** [skip ci], code commit 3/4 of the next batch. No local Vitest run.
- **Follow-up:** #178 adds the positive confirm gate and triggers the next baseline CI.

## Commit #178 — test confirmation starts a staged browser File import

- **SHA:** [f7e4cd8785004bb9c3892027eb87b8d74a3fa802](https://github.com/silicon-valley-mafia/TDrive/commit/f7e4cd8785004bb9c3892027eb87b8d74a3fa802)
- **Message:** C-U3-7: test confirmation starts staged browser import
- **Author/date:** Deepesh J — 2026-12-09 13:09:12 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Adds a mock for takeBrowserFileReviewStage and a positive confirmation test. In default-review mode, a dropped File is staged and the modal remains pending; the test proves importBrowserFile is not called before confirmation. It then resolves the modal with the selected staged item, expects the source to be taken once and verifies importBrowserFile is called with the File, destination, encryption, expected channel/batch identity and progress callback.
- **Root cause / motivation:** Earlier tests showed Cancel avoids acquisition; this adds the positive case that confirmation actually passes the selected File into the existing bounded chunk-upload path.
- **Status:** **Test-first acceptance case added; expected baseline red until #181.**
- **Classification:** Test-first feature regression; confirmation gating; integration test.
- **Pros:** Prevents a review modal that appears correct but drops the selected payload or starts acquisition too early.
- **Cons / risks:** Tests File confirmation, not the equivalent positive data-URI confirmation path. Source map take-once semantics are separately covered in #181.
- **Tests / validation:** Code commit 4/4 and CI-triggering push. #180 records run 48309172243 on this head: typecheck/lint passed, Vitest 2,528 tests with 2,519 passing and nine expected C-U3-7 failures. Frontend build and Go tests/vet skipped after the failing test suite; race/Linux/Windows/Android/static/bindings/browser passed; Apple/WebKit jobs cancelled. No local Vitest claimed.
- **Follow-up:** #179 supplies the preference store/UI; #181 implements mixed review session. Check the exact failing tests before calling the baseline complete.

## Commit #179 — implement persisted dropped/pasted-file mode in Settings

- **SHA:** [c14c9373d7e3b5297c8e9ecac562a6dae64fac35](https://github.com/silicon-valley-mafia/TDrive/commit/c14c9373d7e3b5297c8e9ecac562a6dae64fac35)
- **Message:** C-U3-7: persist dropped-file import mode in Settings [skip ci]
- **Author/date:** Deepesh J — 2026-12-09 13:16:55 UTC
- **Files:** .review/AGENT-LOG.md; new frontend/src/modules/drop-import-preferences.ts; frontend/src/ui/settings/SettingsWindow.svelte.
- **Code changes:** Adds Svelte writable preference type DroppedPasteMode = review | immediate, storage key tdrive.dropped-paste-mode.v1, guarded localStorage read, and setter that updates the live store and persists while tolerating storage failures. Missing/invalid/inaccessible value defaults to review. Adds Settings selector labelled “Dropped and pasted files”, explanatory copy, and exact options “Review before importing” (default) and “Import immediately”.
- **Root cause / motivation:** Implements the owner ruling's persisted Settings choice needed to distinguish default-review and explicit-immediate File/data-URI intake.
- **Status:** **Preference persistence and Settings UI implemented; import routing is not yet wired in this commit.**
- **Classification:** New Settings feature; persisted preference; UX.
- **Pros:** Safe review default, invalid-storage fallback, storage-error resilience and a central Svelte store.
- **Cons / risks:** Strings are not yet localized. Without routing integration, the preference has no behavioral effect yet. Intake getter must fall back to the current in-memory value if storage becomes inaccessible.
- **Tests / validation:** Adds no product tests in this commit; #174 Settings acceptance test exists. [skip ci], first code commit in the implementation batch. No local tests run.
- **Follow-up:** #181 adds getter, review session, File/data URI and URL routing. #180 records the baseline run that was red only on current C-U3-7 behavior.

## Commit #180 — reconcile test-first CI and recover the first C-U3-7 implementation batch

- **SHA:** [9dd5a2a91a8bc5505faa46545ef6acd0fcaa3cd5](https://github.com/silicon-valley-mafia/TDrive/commit/9dd5a2a91a8bc5505faa46545ef6acd0fcaa3cd5)
- **Message:** U3: record C-U3-7 recovery and CI state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:01:30 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Reconciles run 48307613860 on #174: Tests/frontend failed at typecheck, so Vitest never ran; Generated bindings, Static/vulnerability, Android, Browser, Linux, Windows and targeted race passed; WebKit/iOS/Darwin were cancelled; Windows Store skipped. Records run 48309172243 on #178: frontend typecheck/lint passed and Vitest ran 2,528 tests (2,519 passed, nine C-U3-7 failures); frontend build and Go tests/vet skipped after the test failure; race, Linux, Windows, Android, Static, bindings and Browser passed; WebKit/iOS/Darwin cancelled; Store skipped. Also records reviewer run 48304064489 on #168 cancelled after Generated bindings alone passed because the reviewer-only commit missed [skip ci].
- **Root cause / motivation:** Separate the first test-only batch compile failure from the corrected behavioral baseline. Owner requires test-first failures to be demonstrated before implementation.
- **Status:** **CI evidence/recovery only; no product code changed.** The C-U3-7 baseline is demonstrated by nine expected frontend failures on #178; #174's run never reached Vitest.
- **Classification:** CI evidence; session recovery; handover.
- **Pros:** Exact-head result attribution and distinction between test compile failure and behavioral failures.
- **Cons / risks:** Go test/vet and production frontend build were skipped after Vitest failure; platform coverage was incomplete/cancelled. The implementation batch must prove tests green.
- **Tests / validation:** Run 48309172243 on #178: 2,519/2,528 Vitest pass, nine expected C-U3-7 failures; completed race/Linux/Windows/Android/static/bindings/browser pass; Darwin/iOS/WebKit cancelled.
- **Follow-up:** #179 adds Settings preference; #181 implements the shared review path; #183/#184 handle the implementation typecheck issue.

## Commit #181 — implement one mixed review session for browser Files, data URIs and URLs

- **SHA:** [fdb187663231b56de3af56487513f0cb91c9efa1](https://github.com/silicon-valley-mafia/TDrive/commit/fdb187663231b56de3af56487513f0cb91c9efa1)
- **Message:** C-U3-7: review dropped and pasted browser items
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:14:14 UTC
- **Files:** frontend/src/modules/browser-file-import.test.ts; browser-file-import.ts; drop-import-preferences.ts; modules/modals/url-import.ts; modules/transfers.ts; url-import-model.ts; ui/modals/UrlImportModal.svelte; url-import-modal-store.ts.
- **Code changes:** Adds a bounded in-memory browserFileReviewSources map retaining source references by token. Browser File staging stores the original File object without copying bytes; data-URI review stores the raw URI plus derived display-name/size metadata. IDs use crypto.randomUUID when available with a monotonic fallback; at most 20 source references may be outstanding. takeBrowserFileReviewStage is one-shot; discardBrowserFileReviewStage removes unconfirmed references. Adds getDroppedPasteMode(), which reads valid localStorage values and falls back to the current Svelte store if storage access fails.
  
  Generalizes the URL modal from URL-only choices to a union of URL and staged File/data-URI items. The modal renders supplied staged rows alongside typed URL input, supports removal for both kinds, returns a combined selection and enforces the combined 20-item ceiling. The modal controller accepts initial mixed items and can append subsequent items to the open modal without opening another instance.
  
  Adds activeBrowserImportReviewSession holding folder/destination identity and the mixed review items. New intake appends only if folder, drive, personal destination and generation still match; otherwise it discards new source refs with a warning. The session caps at 20 and discards overflow. On confirmation, selected IDs govern which source refs survive; removed sources are discarded; selected refs are taken once and converted to the existing browser File/data-URI upload items. Cancel, destination change, errors and completion discard remaining source references. File/data-URI mode consults Settings: review is default, immediate mode retains the old importer. URL drops and typed URL import remain review-first in either setting. A second drop while the modal is open appends to the same review.
- **Root cause / motivation:** Implements C-U3-7 owner ruling: browser File/clipboard/data URI inputs should default to review, with explicit immediate mode; URLs remain reviewed; selection/removal and Cancel cleanup work; close-together drops merge into one review.
- **Status:** **Core review-session and preference routing implemented, but exact-head CI did not validate it.** Run 48321415193 on #181 failed Tests/frontend typecheck because url_import_progress event fields are unknown and were passed into a numeric progress callback. #183 normalizes the event boundary; no post-fix passing run is present by #184.
- **Classification:** New UX feature; state/lifecycle management; import orchestration; source-reference ownership; tests.
- **Pros:** One mixed modal/session; destination identity validation; source payloads are referenced instead of duplicated in renderer memory; Cancel releases references without starting backend upload; URLs and Files/data-URI share existing queue and uploader; immediate mode preserves backwards compatibility.
- **Cons / risks:** Browser File/data-URI “staging” at review time is an in-memory source reference registry, not a backend disk stage; actual bounded chunked backend staging begins after confirmation. References can remain alive while the modal remains open, although item count is capped at 20. URL IDs use Date.now plus a local sequence, not crypto.randomUUID, so F3 stable UUID semantics remain open. The singleton session and destination generation checks need auditing on force-close, selection busy, destination switch and stage failure. Mixed-append, count-overflow and destination-change cleanup need full test coverage.
- **Tests / validation:** Adds browser-file-import unit tests for one-shot File reference take and data-URI source discard without invoking backend begin. C-U3-7 test-first suite covers Cancel, no acquisition before confirm, immediate File/data URI, URL review in immediate mode, URL/File append, removed URL selection and Settings persistence. Run 48321415193 failed frontend typecheck at transfers.ts:775 (unknown event values); Vitest, lint/build and Go tests/vet were skipped. Generated bindings passed; other jobs were in progress/queued. No local full Vitest run claimed.
- **Follow-up:** #182 records the exact blocker; #183 coerces progress event values; #184 records correction. Validate the fixed head before marking C-U3-7 complete.

## Commit #182 — record mixed browser review implementation and exact-head CI blocker

- **SHA:** [015f2111defca87a4ef18711eba24a07aaf321b3](https://github.com/silicon-valley-mafia/TDrive/commit/015f2111defca87a4ef18711eba24a07aaf321b3)
- **Message:** U3: record mixed browser review implementation state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:15:49 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #181 implementation scope: File/data URI source references in a bounded in-memory map; URL/File/data URI entries share an appendable modal; confirmation routes selected items through existing queue/Activity; URL lists remain review-first in either setting; File/data URI can use immediate mode. Records tests for one-shot source ownership and data-URI cancellation without backend staging. Captures workflow 48321415193 on exact #181 head: frontend typecheck failed because URL progress event fields received at runtime are unknown and were passed to a numeric progress callback; lint, Vitest, frontend build and Go tests/vet were skipped. Generated bindings passed; Android/race/WebKit/static/Windows/Browser/Linux were running; Darwin/iOS queued.
- **Root cause / motivation:** Mandatory rolling handover and exact-head CI record before more changes accumulate.
- **Status:** **Documentation/CI evidence only; no product code fix.** C-U3-7 implementation remains unvalidated because typecheck blocked the main job.
- **Classification:** CI evidence; session handover.
- **Pros:** Separates implementation inventory from tests that actually ran; records the exact blocker.
- **Cons / risks:** Main test/build stages were skipped; in-progress/queued jobs are not pass results.
- **Tests / validation:** Run 48321415193 typecheck failure at transfers.ts:775; Generated bindings pass, other matrix jobs in progress/queued at snapshot.
- **Follow-up:** #183 normalizes runtime progress values; #184 records fix and next batch count.

## Commit #183 — normalize URL progress event values at the browser review boundary

- **SHA:** [953cdafe981e7b7fc65d28777ec2654253b35cab](https://github.com/silicon-valley-mafia/TDrive/commit/953cdafe981e7b7fc65d28777ec2654253b35cab)
- **Message:** C-U3-7: normalize browser URL progress event bytes [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:17:42 UTC
- **Files:** frontend/src/modules/transfers.ts only.
- **Code changes:** Changes the url_import_progress callback inside browserReviewItemToUpload to coerce received/total into nonnegative numbers using Math.max(0, Number(value) || 0) before calling the typed BrowserImportProgress callback. Keeps the same event subscription and finally unsubscription around ImportURLToDriveFS.
- **Root cause / motivation:** #181 TypeScript compile failure: runtime event tuple fields are unknown but BrowserImportProgress expects numbers.
- **Status:** **Type boundary correction implemented; no post-fix CI result yet in #184.**
- **Classification:** TypeScript compile fix; runtime event validation.
- **Pros:** Makes the event boundary explicit and prevents negative, NaN or nonnumeric values from reaching progress UI.
- **Cons / risks:** Numeric strings are coerced; invalid values collapse to zero rather than erroring. This does not prove progress is monotonic or total semantics correct.
- **Tests / validation:** No tests changed; skip-CI code commit 1/4 of the next batch. No new CI result in the source log through #184.
- **Follow-up:** #184 records the correction; next code commit in the batch must be #4 and trigger the single CI run under owner rule.

## Commit #184 — record progress-event typecheck correction and rolling state

- **SHA:** [69ea5bacce59485ab69d6c7eeefc371966cedbec](https://github.com/silicon-valley-mafia/TDrive/commit/69ea5bacce59485ab69d6c7eeefc371966cedbec)
- **Message:** U3: record progress event typecheck correction [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:18:19 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #181's exact-head typecheck failure, #183's numeric conversion and current source head #183. Sets the next action to inspect remaining review-session ownership/tests and validate the four-code-commit batch. Repeats that a passing result must not be claimed until the main job reaches Vitest and Go tests/vet.
- **Root cause / motivation:** Rolling session state after the narrowly scoped TypeScript correction.
- **Status:** **Documentation/CI handover only; no product code change.** The #183 fix is not yet validated by a later run.
- **Classification:** CI evidence; session recovery.
- **Pros:** Preserves the exact blocker, corrected head and CI cadence.
- **Cons / risks:** C-U3-7 suite remains unverified after the compile repair. Later code changes in the current batch must be included in the one allowed CI-triggering commit.
- **Tests / validation:** Run 48321415193 on #181 failed typecheck; #183 addresses it. No post-fix CI result in this log entry; historical workflow fetch returned no run objects in this audit.
- **Follow-up:** Continue with #185. Owner budget: code commits #179, #181 and #183 are first three of current batch; next code commit is fourth and should trigger CI. Review-only commits use [skip ci].

## Commit #185 — add mounted mixed-review modal coverage

- **SHA:** [d4a9914d16b5054989f5b7f826b32d0463df8644](https://github.com/silicon-valley-mafia/TDrive/commit/d4a9914d16b5054989f5b7f826b32d0463df8644)
- **Message:** C-U3-7: test mixed URL import review modal [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:20:49 UTC
- **Files:** new frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds a mounted Svelte DOM test suite for UrlImportModal. The primary test opens the modal with a staged File item and URL item, verifies both appear and the count is two, appends a staged data-URI item through appendURLImportReviewItems, verifies the count becomes three, removes the URL row through its Remove URL accessible name, then confirms and asserts only the remaining File/data-URI entries are returned to onConfirm. A second test opens with a staged File and clicks Cancel, asserting onCancel is invoked and onConfirm is not.
- **Root cause / motivation:** Previous C-U3-7 transfer tests used mocked modal functions and did not exercise the real mixed-items Svelte modal, append controller, row removal or confirm payload.
- **Status:** **Mounted modal integration coverage added; production code was already present in #181.** This test is intended to expose defects in the actual component/controller integration.
- **Classification:** Integration/regression tests; modal UX; review-session acceptance.
- **Pros:** Verifies real render/count/append/remove/confirm behavior and not just mocked call routing; includes an explicit Cancel path.
- **Cons / risks:** Does not itself test the transfer session's browser source map or backend stage cleanup. The test's direct call to appendURLImportReviewItems exercises the controller but not a real WebView second drop.
- **Tests / validation:** [skip ci]. The prior exact-head run 48321415193 on #181 failed at typecheck; no CI result for this new mounted test is included here.
- **Follow-up:** #186 records the mounted tests; #187 adds the 20-source map limit test; #189 is the fourth code commit in the batch and triggers CI.

## Commit #186 — record mounted mixed-review coverage and batch count

- **SHA:** [cd53df9e961a2b94e2a19967b0bbd796ce12e803](https://github.com/silicon-valley-mafia/TDrive/commit/cd53df9e961a2b94e2a19967b0bbd796ce12e803)
- **Message:** U3: record mounted mixed review tests [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:21:14 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a rolling-state note that #185 introduced mounted Svelte modal tests for mixed File/URL/data-URI display, append, removal, confirm payload and Cancel callback. Records code commit 2/4 in the current CI batch (#183 progress fix and #185 modal test), identifies #187 as the next source-cap test, and reiterates the older #181 CI progress state.
- **Root cause / motivation:** Required rolling handover after push and preservation of the next bounded action.
- **Status:** **Documentation only; no product code changed.**
- **Classification:** Session/CI handover; test progress record.
- **Pros:** Keeps the four-code-commit cadence explicit and distinguishes mounted tests from transfer-layer tests.
- **Cons / risks:** It does not report a new test result; run 48321415193 remains a prior-head failure.
- **Tests / validation:** No code or tests changed; skip-CI appropriate.
- **Follow-up:** #187 adds bounded source-map capacity coverage; #189 updates the generic limit message and triggers the batch run.

## Commit #187 — test the maximum retained browser review-source count

- **SHA:** [1b280eea24f245e3526ab443552cf5ba101ae390](https://github.com/silicon-valley-mafia/TDrive/commit/1b280eea24f245e3526ab443552cf5ba101ae390)
- **Message:** C-U3-7: test browser review source limit [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:22:01 UTC
- **Files:** frontend/src/modules/browser-file-import.test.ts only.
- **Code changes:** Adds a test that retains 20 browser File references through stageBrowserFileForReview, asserts the 21st throws a limit error, then discards all 20 in a finally block and proves a new source can be staged and taken. This exercises the module's in-memory map bound and release behavior.
- **Root cause / motivation:** The review modal caps the mixed list at 20, but the new source-reference map also needs an independent resource bound so callers cannot retain arbitrarily many large File objects before they are appended to the modal/session.
- **Status:** **Test added; the expected cap exists in #181, but the new assertion expects a generic error string that the code still phrases as a 20-URL limit.** #189 corrects the wording.
- **Classification:** Resource-bound test; memory/lifecycle regression.
- **Pros:** Verifies the map cap and that discarding references releases capacity; uses cleanup in finally to avoid test pollution.
- **Cons / risks:** The test only checks source count, not byte totals or stale sources after a forced modal teardown. It depends on the module-level map being clean between tests; each created source is discarded.
- **Tests / validation:** [skip ci]. No local Vitest result claimed. The source agent log identifies the message mismatch and next correction.
- **Follow-up:** #188 records the expected wording change; #189 makes the production error accurately describe review items rather than URLs.

## Commit #188 — record browser review source-cap regression and wording correction

- **SHA:** [fe5cb5ef7770fb1607c274ce1dfdc796db493c32](https://github.com/silicon-valley-mafia/TDrive/commit/fe5cb5ef7770fb1607c274ce1dfdc796db493c32)
- **Message:** U3: record browser review source cap regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:22:24 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a state note for #187: the test expects “The review is limited to 20 items.” while current browser-file-import source code still reports “The import list is limited to 20 URLs.” The exact next change is a wording correction, and that string must be put in the localization backlog. Records that #187 is code commit 3/4 after run 48321415193; the fourth commit should trigger CI.
- **Root cause / motivation:** The same 20-item ceiling applies to File/data-URI source references, not merely URL entries, so the old URL-only wording is inaccurate.
- **Status:** **Documentation only; wording defect remains until #189.**
- **Classification:** CI handover; UX copy correction; localization tracking.
- **Pros:** Prevents URL-specific copy from leaking into mixed File review flows; keeps the upcoming CI trigger and exact correction clear.
- **Cons / risks:** String change must be added to “Strings to localize”; no behavior is modified by this log.
- **Tests / validation:** No source test execution claimed. The prior run 48321415193 still fails at the earlier progress event typecheck on #181.
- **Follow-up:** #189 fixes the message and records it for localization; run the current four-code batch after that fourth code commit.

## Commit #189 — correct browser review source-limit wording

- **SHA:** [720406c5eae77842b4642cd0e5464ec30745b075](https://github.com/silicon-valley-mafia/TDrive/commit/720406c5eae77842b4642cd0e5464ec30745b075)
- **Message:** C-U3-7: clarify browser review source limit
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:23:24 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/browser-file-import.ts.
- **Code changes:** Changes the overflow error thrown by createBrowserFileReviewStage from “The import list is limited to 20 URLs.” to “The review is limited to 20 items.” The log adds the exact string to the localization queue. No limit value or source-map behavior changes.
- **Root cause / motivation:** #187's regression accurately distinguishes the generic mixed-review source map from the URL-only parser list; previous message was misleading for File and data-URI items.
- **Status:** **Targeted UX wording defect fixed in source.** This is the fourth code commit in the batch after #183/#185/#187 and is the CI-triggering head.
- **Classification:** UX copy bug fix; localization backlog.
- **Pros:** Error copy now describes the actual capped resource regardless of source type; the limit remains 20 and the source map release behavior is unchanged.
- **Cons / risks:** New English copy still needs locale catalog translations; any consumers that match exact error strings should be reviewed, although the source primarily surfaces the message to users.
- **Tests / validation:** Test from #187 expects this new wording. No CI result for the #189 head is included through #189 itself; the next reviewer/log commit should record the triggered workflow.
- **Follow-up:** #190 starts the next test/code batch with dashboard teardown cancellation; inspect the CI triggered by #189 before claiming the source-cap and modal integration tests pass.

## Commit #190 — test cancellation of a pending mixed review when the dashboard unmounts

- **SHA:** [937d549de8493c6a5bddc0ed45162e0022dc2657](https://github.com/silicon-valley-mafia/TDrive/commit/937d549de8493c6a5bddc0ed45162e0022dc2657)
- **Message:** C-U3-7: test review cancellation on dashboard teardown [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:26:33 UTC
- **Files:** frontend/src/ui/modals/url-import-modal.dom.test.ts only.
- **Code changes:** Makes the test component handle being explicitly unmounted within a test by changing the component variable to nullable and guarding the common afterEach unmount. Adds a mounted test that opens a pending URL review modal, unmounts its Svelte component to simulate dashboard teardown, and asserts the modal's onCancel callback is called once while onConfirm is never called.
- **Root cause / motivation:** The review session owns in-memory browser File/data-URI references while the modal is open. A dashboard/transfer-surface teardown must cancel the pending review, otherwise its Promise can remain unresolved and retained sources can survive the view that owned them.
- **Status:** **Test-first teardown regression added; production modal lifecycle fix follows in #191.**
- **Classification:** Test-first lifecycle regression; modal teardown.
- **Pros:** Tests component destruction rather than only the visible Cancel button, covering an important unmount path.
- **Cons / risks:** The DOM test directly unmounts the component; the higher-level dashboard/drive transition still needs integration coverage to prove the real teardown order.
- **Tests / validation:** [skip ci], code commit 1 in the next four-code-commit batch. No local Vitest run.
- **Follow-up:** #191 binds onDestroy to the existing Cancel path; #192 tests runtime progress delivery through event flush.

## Commit #191 — cancel pending URL review when the modal component is destroyed

- **SHA:** [e9d61f52a57ab6c4b7c6e91067738b7aca7af45c](https://github.com/silicon-valley-mafia/TDrive/commit/e9d61f52a57ab6c4b7c6e91067738b7aca7af45c)
- **Message:** C-U3-7: cancel review when modal is destroyed [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:26:58 UTC
- **Files:** frontend/src/ui/modals/UrlImportModal.svelte only.
- **Code changes:** Imports Svelte onDestroy and registers onDestroy(onCancel). When the modal component is destroyed, it now invokes the same cancellation callback as the explicit Cancel button, settling the pending modal Promise with null so the review-session finally path discards any still-owned browser sources.
- **Root cause / motivation:** #190's test-first unmount case found a pending review could be destroyed by dashboard teardown without resolving the URL modal controller promise or releasing source references.
- **Status:** **Lifecycle fix implemented in source; validation is pending in the current CI batch.**
- **Classification:** Bug fix; component lifecycle; cancellation cleanup.
- **Pros:** Reuses the existing Cancel semantics rather than creating a second teardown-only code path; allows the caller's finally cleanup to run.
- **Cons / risks:** onDestroy may also run after an explicit Cancel has already settled the Promise; the modal controller's pending callback must be idempotent/cleared, which should be verified by tests. A higher-level teardown test remains useful.
- **Tests / validation:** No test diff in this commit; it implements #190. [skip ci], code commit 2/4. No local test run.
- **Follow-up:** #192 adds a URL progress event-flush regression; the fourth code commit in this batch should carry the CI run.

## Commit #192 — test that URL progress survives Wails event flush

- **SHA:** [340164604907e8b29e7161bde207610659d15af3](https://github.com/silicon-valley-mafia/TDrive/commit/340164604907e8b29e7161bde207610659d15af3)
- **Message:** C-U3-7: test URL progress survives event flush [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:29:11 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts only.
- **Code changes:** Adds a test that imports one URL item through the review modal, mocks App.FlushEvents to emit a url_import_progress payload (50,100) and then the events_flushed signal for that token, waits for the Activity to complete and asserts updateTransferProgress received 50 bytes. This verifies that URL progress handler remains subscribed until Wails has flushed queued events, rather than being unsubscribed as soon as the bridge Promise resolves.
- **Root cause / motivation:** The browser review adapter subscribes to url_import_progress around the ImportURLToDriveFS Promise. Because Wails event emission can be asynchronous/buffered until FlushEvents, cleanup timing may unsubscribe before the final progress event is delivered.
- **Status:** **Test-only regression added; expected to establish whether the existing finally(offProgress) timing loses buffered events.** No production fix is in this commit.
- **Classification:** Test-first event lifecycle regression; progress/observability.
- **Pros:** Tests progress during the event-flush boundary rather than only while the backend call is pending; protects the progress UI for URL entries selected through the mixed browser review session.
- **Cons / risks:** The test assumes FlushEvents delivers the event before the events_flushed notification. The existing event subscription helper's exact ordering and listener cleanup semantics need to be read before changing production behavior.
- **Tests / validation:** [skip ci], code commit 3/4 in the current batch. No local Vitest execution claimed.
- **Follow-up:** #193 should add the fourth code change, triggering CI under the owner budget; inspect source listener and FlushEvents ordering before applying any progress-subscription fix.

## Commit #193 — keep URL progress subscribed through the Wails event flush and remove the legacy URL-only runner

- **SHA:** [4761c5cd03f5bba222a415fe31964b09d7e36024](https://github.com/silicon-valley-mafia/TDrive/commit/4761c5cd03f5bba222a415fe31964b09d7e36024)
- **Message:** C-U3-7: keep URL progress listener through event flush
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:32:32 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.ts.
- **Code changes:** Adds optional progress subscription to BrowserImportItem. URL review rows now provide a subscription function separately from their upload function. The shared uploadBrowserBatch subscribes before starting the operation, executes the bridge inside withEventsDelivered, and unsubscribes in finally only after queued Wails events have flushed. Moves shared progress accounting into that one runner for URL, browser File and data-URI entries. Removes the obsolete uploadURLBatch / enqueueURLImportItems path (approximately 190 lines), including its duplicate cancellation, Activity status, batch context, failure summary and queue handling. Removes the now-unused URLImportItem import.
- **Root cause / motivation:** #192 introduces a test showing Wails may flush runtime events after the bridge Promise resolves. The prior URL adapter used Promise.finally to unsubscribe, risking loss of the last progress event. The older URL-only runner duplicated the new common runner.
- **Status:** **Progress listener lifecycle fix and runner consolidation implemented; this head's CI later exposed summary and test-isolation failures corrected by #195.**
- **Classification:** Bug fix; orchestration refactor; progress event lifecycle; dead-code removal.
- **Pros:** Listener lifetime now follows event-flush completion; URL and browser sources share one runner, cancellation policy, progress accounting and cleanup.
- **Cons / risks:** Every future event-backed source must subscribe before upload and remain subscribed through the flush. URL-only summary behavior needs to be retained after consolidation; #195 adds source-kind classification.
- **Tests / validation:** #192 adds a progress-through-flush regression. CI 48325124145 on this head later recorded TypeScript/lint passing but Vitest failing three tests (2,532 passed / 3 failed): URL-only summary text and two tests affected by persisted immediate-mode leakage. Frontend build and Go tests/vet were skipped. Browser, generated bindings, static and Android passed; race/Linux/Windows were still running and Apple/WebKit queued at that snapshot. No local full suite claimed.
- **Follow-up:** #194 adds mounted staged-row removal coverage; #195 fixes URL summary and preference test isolation; #196 records the CI cadence deviation.

## Commit #194 — add mounted test for removing a staged File before confirmation

- **SHA:** [9b19cc600664cf5651cd80be2ed5abef9517abf2](https://github.com/silicon-valley-mafia/TDrive/commit/9b19cc600664cf5651cd80be2ed5abef9517abf2)
- **Message:** C-U3-7: test removing staged files from review
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:36:42 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds a mounted modal test with a staged File row and a URL row. Clicking the File row's accessible Remove control must remove its name from the modal, preserve the URL entry, and cause onConfirm to return only the URL.
- **Root cause / motivation:** #185 tested URL row removal; the staged File/data-URI branch additionally owns a source-map token and must be excluded from confirmation when removed.
- **Status:** **Modal selection test added; it checks confirm payload but not immediate release of the source-map reference.** #199 later adds that resource-lifecycle behavior.
- **Classification:** Mounted integration test; selection/removal regression.
- **Pros:** Tests the actual Svelte modal and confirm payload for a mixed source list.
- **Cons / risks:** At this point, the backing File object can remain in the in-memory map until the overall review session ends.
- **Tests / validation:** No skip-CI marker, so this commit triggered run 48325978725 (source log #196). Its test job repeated the three pre-existing failures reported for #193; no new failure was attributed to this test.
- **Follow-up:** #195 fixes summary wording and test storage isolation; #199 makes source release immediate on removal.

## Commit #195 — preserve URL-specific summaries and isolate drop-mode state in transfer tests

- **SHA:** [a788c61ddf0a2506a653b3a6334e8bb6e05e8950](https://github.com/silicon-valley-mafia/TDrive/commit/a788c61ddf0a2506a653b3a6334e8bb6e05e8950)
- **Message:** C-U3-7: preserve URL summaries and isolate drop preference tests
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:41:17 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts; frontend/src/modules/transfers.ts.
- **Code changes:** Adds sourceKind (URL, File or data URI) to BrowserImportItem and assigns it in each adapter. Failure notification now distinguishes URL-only lists, which retain URL-specific title/body, from mixed/File/data-URI batches, which use browser-item wording. Adds localStorage mode reset before each transfer DOM test so an immediate-mode preference from one test does not leak into tests expecting the review default.
- **Root cause / motivation:** Run 48325124145 exposed three failures: URL-only batches received browser-item wording, and immediate-mode localStorage leaked into later browser File/URL tests.
- **Status:** **Source/test fixes implemented, but the exact-head workflow was still in progress when #196 recorded it.**
- **Classification:** User-facing bug fix; test isolation; source classification.
- **Pros:** Preserves stable URL-only error text after runner consolidation; makes tests independent of stored mode from prior test cases.
- **Cons / risks:** Source-kind tagging must be updated if more BrowserImportItem kinds are introduced. Immediate-mode tests must opt in explicitly; absent setting is now review.
- **Tests / validation:** Commit triggered run 48326924551 because it also lacked skip-CI, contributing to a CI budget deviation. That run was still in progress at the recorded checkpoint; no full green result claimed.
- **Follow-up:** #196 records process deviation; #197 hardens modal destroy cancellation; #199/#200 release source refs on row removal.

## Commit #196 — record unintended extra CI runs and current recovery state

- **SHA:** [779f9d501481fa48436335de2aba72786616ef26](https://github.com/silicon-valley-mafia/TDrive/commit/779f9d501481fa48436335de2aba72786616ef26)
- **Message:** U3: record CI budget deviation and latest recovery state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:44:12 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that #194 and #195 were both pushed without skip-CI, starting workflows 48325978725 and 48326924551 only two code commits apart. This violates the owner rule of no more than one workflow per four code commits. Reconciles run 48325124145 on #193: TypeScript/lint passed; Vitest failed three tests (2,532 pass / 3 fail) for URL-summary wording and mode leakage; frontend build/Go tests/vet skipped; Browser, bindings, static and Android passed; race/Linux/Windows were in progress and Apple/WebKit queued. Run 48325978725 on #194 repeated the pre-fix failures. Run 48326924551 on #195 was still in progress with no failure recorded at the last poll. Next workflow is to wait until four new code commits have accrued.
- **Root cause / motivation:** Preserve exact run/commit mapping and transparently record the CI scheduling error.
- **Status:** **CI/process evidence only; no source behavior changed.** #195 had not yet received a final green result.
- **Classification:** CI evidence; process governance; session handover.
- **Pros:** Prevents false-green reporting and makes the next permitted validation point explicit.
- **Cons / risks:** Extra workflows consumed CI capacity; in-progress and queued jobs are not passes.
- **Tests / validation:** Source review log records results above; no code tests changed.
- **Follow-up:** #197–#200 are the next code batch; #200 is identified in the source rolling log as its fourth code commit and intended CI trigger.

## Commit #197 — cancel a pending review only when the modal is still open at destruction

- **SHA:** [3d356ab3614754589de5ac206322b1f0b1078f51](https://github.com/silicon-valley-mafia/TDrive/commit/3d356ab3614754589de5ac206322b1f0b1078f51)
- **Message:** C-U3-7: cancel open modal through current destroy callback [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:45:36 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/ui/modals/UrlImportModal.svelte.
- **Code changes:** Replaces direct onDestroy(onCancel) from #191 with an onDestroy closure that checks the current reactive modal open state before invoking onCancel. Cancellation now occurs only if the modal remains open at destruction.
- **Root cause / motivation:** #191 added teardown cancellation, but unconditional onDestroy(onCancel) can invoke Cancel after the user already confirmed or explicitly closed the modal.
- **Status:** **Targeted lifecycle hardening implemented; exact CI validation pending.**
- **Classification:** Bug fix; Svelte lifecycle; cancellation/idempotency.
- **Pros:** Retains dashboard-teardown cleanup while avoiding cancellation after a completed confirmation.
- **Cons / risks:** Correctness depends on the reactive open state being updated before component destruction. Tests should cover confirm then unmount, explicit cancel then unmount, and unmount while pending.
- **Tests / validation:** No test diff; [skip ci], code commit 1/4 after the #195 workflow batch. No local Svelte run.
- **Follow-up:** #198 isolates legacy immediate-mode tests; #199 releases source refs on row removal; #200 adds data-URI cleanup coverage.

## Commit #198 — pin legacy direct-import tests to explicit immediate mode

- **SHA:** [b172d2a38c17e3b492dec18231afc31e84a2fb9f](https://github.com/silicon-valley-mafia/TDrive/commit/b172d2a38c17e3b492dec18231afc31e84a2fb9f)
- **Message:** C-U3-7: pin legacy browser import tests to immediate mode [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:48:32 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.dom.test.ts.
- **Code changes:** Sets localStorage preference to immediate in four legacy tests that intentionally exercise direct behavior: dropped File upload/Activity, two close-together File drops, valid pasted image data URI and browser staging failure cleanup.
- **Root cause / motivation:** The product default changed to review mode by owner requirement. Legacy tests must state their intended mode rather than rely on the old implicit immediate default.
- **Status:** **Test isolation/correct contract fix; production code unchanged.**
- **Classification:** Test maintenance; compatibility regression.
- **Pros:** Makes test intent explicit and avoids order/storage leakage.
- **Cons / risks:** Future tests must choose review or immediate deliberately; missing preference now means review.
- **Tests / validation:** [skip ci], code commit 2/4 after #195. No local suite run.
- **Follow-up:** #199 consolidates row-removal handling and releases references; #200 tests data-URI source cleanup.

## Commit #199 — release retained browser File/data-URI references immediately when a review row is removed

- **SHA:** [f426c2a90d27a4b84e34a6449eaf4a986a8da528](https://github.com/silicon-valley-mafia/TDrive/commit/f426c2a90d27a4b84e34a6449eaf4a986a8da528)
- **Message:** C-U3-7: release staged sources when review rows are removed [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:52:23 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/modals/url-import.ts; frontend/src/ui/modals/UrlImportModal.svelte; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds removeURLImportReviewItem(id) to the modal controller. It finds the row in the open payload and, for staged File/data-URI rows, calls discardBrowserFileReviewStage before removing it. The Svelte modal calls this helper first; typed URL rows continue to be removed by rewriting the URL textarea. Adds mounted test that creates a real File review source, removes the row, and checks takeBrowserFileReviewStage returns null immediately.
- **Root cause / motivation:** #194 proved removed File rows were absent from the confirm payload, but their underlying File reference remained in the in-memory map until the overall review ended.
- **Status:** **Immediate source-release behavior implemented for staged rows; data-URI counterpart is added in #200.**
- **Classification:** Lifecycle/resource cleanup fix; modal controller refactor; regression test.
- **Pros:** Releases source memory as soon as the user removes the row, rather than waiting for Confirm/Cancel; centralizes row removal so callers share cleanup behavior.
- **Cons / risks:** The helper returns false for a typed URL row, which remains handled by component textarea logic. Future source types must be recognized by the staged-source property and discarded here.
- **Tests / validation:** Adds a File source map take-null test. [skip ci], code commit 3/4. No local Vitest run claimed.
- **Follow-up:** #200 adds data-URI counterpart and is the fourth code commit/CI trigger in this batch.

## Commit #200 — test immediate release of a removed data-URI review source

- **SHA:** [ad3fb33091493374bfada56b68c7b266373863db](https://github.com/silicon-valley-mafia/TDrive/commit/ad3fb33091493374bfada56b68c7b266373863db)
- **Message:** C-U3-7: test releasing data URI sources on review removal
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:54:03 UTC
- **Files:** .review/AGENT-LOG.md; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds the data-URI counterpart to #199's File source release test. It creates a staged image data URI, opens the modal with that row, removes it through the accessible Remove control, then asserts takeBrowserFileReviewStage returns null.
- **Root cause / motivation:** The in-memory source registry retains both File objects and raw data-URI strings; #199 covered File only.
- **Status:** **Test-only regression added; exact-head CI result remains to be inspected.**
- **Classification:** Regression test; source-reference lifecycle cleanup.
- **Pros:** Verifies both staged browser source kinds release retained references when removed, not just on Cancel.
- **Cons / risks:** The test proves map deregistration, not timing of JavaScript garbage collection. The map's cap is count-based rather than a byte-weighted cap; data-URI raw string size is bounded separately by the data-URI input validator.
- **Tests / validation:** The source rolling log identifies this as code commit 4/4 and the intended CI-triggering push. No workflow result is in this commit. Earlier run 48326924551 on #195 had 2,532/2,536 Vitest passing with four legacy immediate-mode tests failing; #198 pins those tests to immediate and #199/#200 add source release tests. The new run on #200 must validate the combined fixes.
- **Follow-up:** Inspect the exact-head workflow triggered by #200, including Vitest, Go tests/vet, race and all platform jobs, before marking C-U3-7 complete.

## Commit #201 — record review-session capacity reuse gap

- **SHA:** [64e0b95c7234bf9c89298a2ee9ed74d70b5e5d83](https://github.com/silicon-valley-mafia/TDrive/commit/64e0b95c7234bf9c89298a2ee9ed74d70b5e5d83)
- **Message:** U3: record review-session slot reuse follow-up [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:56:36 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a rolling-state finding that the open review session's internal items array still contains rows the user has removed from the visible modal. With 20 initial entries, removing one in the UI and then receiving another drop still leaves the session's capacity calculation at 20, so the new row is rejected as overflow. It specifies that the session must reconcile its items against the current modal payload's visible IDs before computing available capacity.
- **Root cause / motivation:** #199/#200 release the retained source reference on row removal, but that cleanup does not automatically update the separate review-session array used for the 20-item cap.
- **Status:** **Defect documented; no code fix in this commit.** #202 implements pruning and a 20→remove→append regression.
- **Classification:** Bug-hunt finding; review-session state consistency; UX/resource-bound follow-up.
- **Pros:** Separates source-reference cleanup from visible-list capacity accounting and provides a small deterministic reproduction.
- **Cons / risks:** Without reconciliation, a removed row frees memory but not a logical slot; users cannot replace an item in a full open review.
- **Tests / validation:** No tests changed; documentation-only. Source log identifies #202 as the fourth code commit after run 48326924551 and the planned CI trigger.
- **Follow-up:** #202 filters session items by the currently visible modal IDs before accepting another batch.

## Commit #202 — reclaim review capacity when a row is removed

- **SHA:** [e7397119a54758b7ce6c8d440a75d4f946875c21](https://github.com/silicon-valley-mafia/TDrive/commit/e7397119a54758b7ce6c8d440a75d4f946875c21)
- **Message:** C-U3-7: reclaim removed slots in an open review
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 14:58:13 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts; frontend/src/modules/transfers.ts.
- **Code changes:** Adds a DOM regression that starts a review containing 20 URL rows, removes one row from the open modal payload, then submits one replacement URL. It asserts appendURLImportReviewItems receives the replacement without opening a second modal or starting acquisition. In queueBrowserImportReview, after verifying the captured destination is still current, the implementation reads urlImportModal.state; when it is open, it builds a set of currently visible item IDs and filters the session's internal items to that set before calculating available capacity. This makes a removed row free a slot for the next drop.
- **Root cause / motivation:** Fixes #201: the modal's visible list had dropped the row but activeBrowserImportReviewSession.items still counted it toward the combined 20-item ceiling.
- **Status:** **Source-level capacity accounting fix and regression implemented; run 48330400975 later validates the frontend test suite on this head.**
- **Classification:** Bug fix; review-session state reconciliation; regression test.
- **Pros:** Keeps the UI list and internal capacity accounting synchronized; supports a user replacing a removed row while the same review remains open.
- **Cons / risks:** Correctness relies on the modal payload being the authoritative visible selection while open. Any future non-modal source of session entries must be reconciled deliberately. It should not prune items while the modal is closed or during confirmation.
- **Tests / validation:** Source log records run 48330400975 on this head: frontend typecheck/lint/Vitest/production build and Go tests passed; Go vet was still running at the initial snapshot; Static, generated bindings, Android and Browser passed; targeted race/Linux were active; Windows later failed an unrelated coordinator timeout; iOS/Darwin/WebKit were queued. No local test run claimed.
- **Follow-up:** #203–#209 address the separate stale-row-drag state/browser dragover regression.

## Commit #203 — record the stale dragover test-first plan

- **SHA:** [6686fdd9fb10aa3fb45140c397f1f8aac6706bb7](https://github.com/silicon-valley-mafia/TDrive/commit/6686fdd9fb10aa3fb45140c397f1f8aac6706bb7)
- **Message:** U3: record R-U3-3 stale drag regression plan [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:02:38 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a new rolling state for R-U3-3. The required test must set stale internal drag state and dispatch a real external URI-list dragover before drop, asserting defaultPrevented is true so the browser will continue to send the drop. A paired internal TDrive row-move dragover with text/plain equal to tdrive-move must remain unprevented. The next production change should accept external Files/URI-list/Mozilla URL/HTML formats even when state.dragState is set, while retaining exact sentinel protection in the drop handler.
- **Root cause / motivation:** The previous #142 broad dragState guard was replaced by exact sentinel suppression, but the dragover guard still rejected all browser payloads while stale drag state existed. Browsers often require dragover.preventDefault() to emit drop.
- **Status:** **Test plan documented; no product change.** #204 and #206 add the two test cases.
- **Classification:** Bug-hunt handover; browser-event compatibility; test planning.
- **Pros:** Tests the dragover prerequisite, not just the final drop handler, and pairs external and internal behavior.
- **Cons / risks:** A drop-only test can pass while the browser never delivers the drop because dragover was rejected. Platform WebView dispatch still needs manual validation.
- **Tests / validation:** No tests changed in this commit. Run 48330400975 on #202 had the core frontend suite passing; Windows coordinator timeout and Linux package-smoke environment error were separate CI issues.
- **Follow-up:** #204 adds the stale URI dragover assertion; #206 adds the internal sentinel guard assertion.

## Commit #204 — assert a URI-list dragover is accepted when row drag state is stale

- **SHA:** [3f2d969c63b743f5d0aa8baae89133ca2ecce74e](https://github.com/silicon-valley-mafia/TDrive/commit/3f2d969c63b743f5d0aa8baae89133ca2ecce74e)
- **Message:** U3: assert URI dragover survives stale row-drag state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:03:01 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Updates the stale-drag-state URI-list test to dispatch a text/uri-list dragover first, assert dragover.defaultPrevented is true, then dispatch the matching drop and verify the URL importer is called. Previously the test asserted only that the drop event was handled.
- **Root cause / motivation:** #203 identified that a browser may not deliver the drop unless the app accepts dragover; the broad stale-state guard returned too early.
- **Status:** **Test-first regression added; production code still has the expected failure until #208/#209.**
- **Classification:** Test fix; browser dragover/drop regression.
- **Pros:** Proves the necessary event sequence rather than testing an isolated drop.
- **Cons / risks:** Test covers URI-list only in this commit; Mozilla URL and HTML variants are added in #211/#213.
- **Tests / validation:** [skip ci], test-only code commit. No local Vitest execution claimed.
- **Follow-up:** #205 records the failing-parent expectation; #206 adds the internal row-move dragover counterpart.

## Commit #205 — record stale URI dragover regression and CI batch position

- **SHA:** [158479c6a17e53fe15828a143127c589f2dc07f6](https://github.com/silicon-valley-mafia/TDrive/commit/158479c6a17e53fe15828a143127c589f2dc07f6)
- **Message:** U3: record stale URI dragover regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:03:32 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that #204 adds the dragover-before-drop check and that the current implementation should fail it because onDragOver returns while state.dragState is set. Notes the code batch since run 48330400975 has two code commits (#204 and the prior #202; the log separately tracks the new batch start after the run).
- **Root cause / motivation:** Required rolling state and explicit test-first evidence before changing production drag handling.
- **Status:** **Documentation only; no production behavior changed.**
- **Classification:** CI/process handover; regression diagnosis.
- **Pros:** Captures the exact test requirement and next action.
- **Cons / risks:** Test has not been run at this point; no baseline CI failure is claimed yet.
- **Tests / validation:** No code/test changes. Existing CI 48330400975 is recorded as passing the core frontend tests on #202, while unrelated Windows/Linux runner failures remained.
- **Follow-up:** #206 adds internal tdrive-move dragover behavior to prevent a fix from capturing TDrive's own row moves.

## Commit #206 — protect the internal row-move dragover path

- **SHA:** [7fa43ffad4dc977ed3772eeac1939e480ebd8d33](https://github.com/silicon-valley-mafia/TDrive/commit/7fa43ffad4dc977ed3772eeac1939e480ebd8d33)
- **Message:** U3: preserve internal row-move dragover behavior [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:05:40 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Extends the internal row-move test to dispatch dragover with text/plain = tdrive-move before drop. It asserts dragover is not defaultPrevented, the browser file overlay stays hidden, and the subsequent internal drop remains unprevented/unconsumed.
- **Root cause / motivation:** The intended production change must accept browser external URI formats in a stale drag state without accepting the TDrive-specific row-move payload.
- **Status:** **Test-only regression added; no production fix in this commit.**
- **Classification:** Regression test; internal/external drag discrimination.
- **Pros:** Gives the paired negative case for #204's positive browser URI dragover.
- **Cons / risks:** A MIME-type helper that treats all text/plain as a browser URL could regress internal row movement; this test makes that observable.
- **Tests / validation:** [skip ci]. No local Vitest result claimed.
- **Follow-up:** #207 records current test batch and previous CI; #208 implements the guard adjustment, then #209 fixes its syntax.

## Commit #207 — record stale-drag tests and unrelated CI runner failures

- **SHA:** [2c766752d14cfe0b28a6eb097b78094086064fef](https://github.com/silicon-valley-mafia/TDrive/commit/2c766752d14cfe0b28a6eb097b78094086064fef)
- **Message:** U3: record stale-drag preservation tests and Windows CI flake [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:07:22 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the paired #204/#206 tests and reconciles two earlier workflows. Run 48330400975 on #202: frontend typecheck/lint/Vitest/build and Go tests passed; Go vet was still active in the initial poll; Static, generated bindings, Android and Browser passed; targeted race/Linux were active; Windows later timed out in unrelated TestCoordinatorBoundsAdmittedAndConcurrentOperations at coordinator_test.go:1133 while waiting for bounded-4; iOS/Darwin/WebKit queued. Run 48329554935 on #200: frontend/Go tests, static, race, Android, Windows, Browser and generated bindings passed; Linux packaging had been active and the same Windows coordinator test passed in that run; Apple/WebKit queued. The source log reports Linux AppImage smoke failure in #48330400975 because the Docker smoke image apt package mirror returned 404, while AppImage build itself succeeded.
- **Root cause / motivation:** Preserve the test-first task and distinguish flaky/external CI failures from the URL-import changes.
- **Status:** **CI evidence and handover only; no code behavior changed.** The stale-drag tests have not yet been run; next production batch is still required.
- **Classification:** CI evidence; process handover; environment failure analysis.
- **Pros:** Avoids blaming modified code for an unrelated coordinator test timeout or package mirror outage; retains the successful earlier run as comparison.
- **Cons / risks:** The CI states are snapshots; runner problems still need eventual successful platform coverage. The exact stale-drag production fix remains unvalidated at this point.
- **Tests / validation:** Run 48330400975 records frontend/Go passing plus Windows coordinator timeout and Linux AppImage smoke apt 404; run 48329554935 records the corresponding checks and Windows/Linux passing. Apple jobs remained queued in the logged snapshots.
- **Follow-up:** #208 adjusts stale drag handling; #209 corrects its syntax; #210 records the missed CI trigger.

## Commit #208 — accept browser URL/HTML dragover while row-drag state is stale (first attempt)

- **SHA:** [f67a1f83b2dcf267a777341232f8884e6d985a72](https://github.com/silicon-valley-mafia/TDrive/commit/f67a1f83b2dcf267a777341232f8884e6d985a72)
- **Message:** U3: accept browser URI drags while row drag state is stale [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:07:48 UTC
- **Files:** frontend/src/modules/drop-overlay.ts.
- **Code changes:** Introduces BROWSER_URL_DRAG_TYPES = {text/uri-list, text/x-moz-url, text/html}; changes onDragOver so stale dragState no longer rejects those browser URL/HTML types, but continues to reject other drag payloads (including the plain-text TDrive row-move sentinel). The intent is to preserve the overlay's normal supported-drag checks and use the same MIME set for stale-state exception.
- **Root cause / motivation:** #204/#206 establish that browser URI dragover must be prevented even with stale row state, while an internal tdrive-move dragover must remain unprevented.
- **Status:** **First implementation attempt is syntactically malformed.** The diff adds a new function body but leaves the previous isSupportedDrag body fragment below the closing brace, creating statements outside a function. #209 repairs this. No CI validation occurred on #208.
- **Classification:** Intended bug fix; TypeScript syntax regression; browser event routing.
- **Pros:** The approach separates external browser URL/HTML types from the internal row move sentinel and aligns stale-state handling with explicit MIME types.
- **Cons / risks:** The orphaned old body fragment prevents compilation; no behavior should be considered delivered until the helper structure is repaired and the CI-triggering batch passes.
- **Tests / validation:** [skip ci], code commit 3/4 since run 48330400975. No test run on this head. The next planned code commit was #209, but it mistakenly carries [skip ci].
- **Follow-up:** #209 extracts hasBrowserURLDragPayload correctly and restores isSupportedDrag; #210 documents that no CI workflow was triggered for the corrected fourth commit.

## Commit #209 — repair browser payload helper syntax and restore drag classification

- **SHA:** [795dd6e6038e39e554a3fbfda083696cd1657a01](https://github.com/silicon-valley-mafia/TDrive/commit/795dd6e6038e39e554a3fbfda083696cd1657a01)
- **Message:** U3: preserve external URI dragovers with stale row state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:08:26 UTC
- **Files:** frontend/src/modules/drop-overlay.ts.
- **Code changes:** Corrects #208's malformed edit by defining a standalone hasBrowserURLDragPayload(event) helper that checks the shared BROWSER_URL_DRAG_TYPES set. Restores isSupportedDrag with its original Files/URI/Mozilla/HTML/plain-text filtering. onDragOver continues to allow supported browser URL/HTML payloads while state.dragState is present and leaves the internal text/plain tdrive-move path guarded.
- **Root cause / motivation:** The initial production patch left the remainder of the old isSupportedDrag implementation outside the function, making the module invalid TypeScript.
- **Status:** **Syntax/source structure corrected, but exact-head validation was skipped accidentally.** #209 is the fourth code commit of the previous batch but still contains [skip ci], so the expected workflow was not triggered.
- **Classification:** Compile fix; browser dragover bug fix; CI process deviation.
- **Pros:** Restores valid function structure and implements the intended explicit MIME-based external/internal distinction.
- **Cons / risks:** The code was not CI-validated at this head. It also duplicates MIME classification between isSupportedDrag and hasBrowserURLDragPayload until #215 shares the Set.
- **Tests / validation:** No workflow was triggered on this commit because it carried [skip ci]. Source log #210 explicitly states that this was a budget/cadence mistake; do not infer green status.
- **Follow-up:** #210 records the skipped run and starts a new four-code batch; #211–#213 add Mozilla/HTML and boundary tests; #215 consolidates the MIME policy and triggers run 48334391111.

## Commit #210 — record missed fourth-commit CI trigger and corrected drag handling

- **SHA:** [266807e9e77b69a7227eed21da14bc9670abbd7f](https://github.com/silicon-valley-mafia/TDrive/commit/266807e9e77b69a7227eed21da14bc9670abbd7f)
- **Message:** U3: record corrected stale drag handling and CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:12:45 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records corrected source head #209, clean tree and git diff --check. Summarizes the now-separate hasBrowserURLDragPayload helper, restored isSupportedDrag, stale-state exception for browser URI/HTML and continued internal row-move protection. Corrects CI budget accounting: following run 48330400975, code commits were #204/#206/#208/#209 (four), but all four used [skip ci], so no workflow was triggered for the fixed #209 head. Declares a fresh four-code-commit budget starting at #209.
- **Root cause / motivation:** The fourth code commit was incorrectly suppressed, so the malformed #208 attempt and #209 syntax fix received no CI run. The source log records this rather than claiming validation.
- **Status:** **Documentation only; stale-drag source change remains unverified at #209.**
- **Classification:** CI process correction; session handover.
- **Pros:** Exact branch head and test status are durable; prevents another unintentional extra workflow.
- **Cons / risks:** No CI validation exists for the corrected #209 helper; subsequent commits must reach a correctly configured fourth-code-commit trigger.
- **Tests / validation:** No tests changed. Run 48330400975 validated earlier #202 and had unrelated Windows timeout/Linux smoke package failure; it does not validate #209.
- **Follow-up:** #211/#213 add stale-state Mozilla/HTML coverage; #212 tests no-drive/virtual/editable target boundaries; #215 is the correctly unsuppressed fourth code commit and triggers run 48334391111.

## Commit #211 — test Mozilla URL and HTML data-URI drags with stale row state

- **SHA:** [8e3bafb09d04a86292dc6a7a33b31cc387843d1f](https://github.com/silicon-valley-mafia/TDrive/commit/8e3bafb09d04a86292dc6a7a33b31cc387843d1f)
- **Message:** U3: cover Mozilla URL and HTML drags with stale row state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:13:53 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts.
- **Code changes:** Adds two DOM cases under stale state. Mozilla text/x-moz-url dragover must be defaultPrevented and subsequent drop must invoke URL import with the first URL line, without warning. HTML containing an image data URI must likewise have dragover accepted and then call the data-URI importer, with no warning.
- **Root cause / motivation:** The new stale-state exception initially had URI-list coverage only; the same browser URL MIME helper also claims Mozilla and HTML formats, so those should be tested explicitly.
- **Status:** **Test coverage added; production helper from #209 remains not yet CI-validated.**
- **Classification:** Regression tests; browser dragover matrix expansion.
- **Pros:** Ensures Firefox URL drags and HTML-carried data URI use the same stale-state allowance and preserve correct import routing.
- **Cons / risks:** Does not test actual native WebView delivery of these payloads, only DOM event behavior once delivered.
- **Tests / validation:** [skip ci], code commit 1/4 in the new batch; no local run.
- **Follow-up:** #212 adds target eligibility boundaries; #213 adds HTML URL case; #215 triggers CI.

## Commit #212 — test no-drive, virtual-view and editable-control drop boundaries

- **SHA:** [2f00a1d6959b5f09d44452a57c08fd4a35d54fd6](https://github.com/silicon-valley-mafia/TDrive/commit/2f00a1d6959b5f09d44452a57c08fd4a35d54fd6)
- **Message:** U3: test URI drops outside active file-list import targets [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:15:19 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts.
- **Code changes:** Adds a test that a URI-list drop with no active channel is not prevented and does not invoke import. A second case sets active channel but switches to a virtual Photos view and asserts the URI drop is ignored. A third places a textarea inside file-list and verifies a URI drop on that editable control is not prevented and invokes neither URL nor data importer and no warning.
- **Root cause / motivation:** Ensure the stale-state exception does not widen browser import outside valid target/view contexts or steal content from text-edit controls.
- **Status:** **Test-only boundary coverage added; no production source change.**
- **Classification:** Regression tests; target eligibility; UX interaction.
- **Pros:** Protects drive/view and input-field semantics while broadening supported drag payloads.
- **Cons / risks:** Tests target the DOM behavior; actual native drag target geometry and WebView hit testing remain manual verification.
- **Tests / validation:** [skip ci], code commit 2/4 in new batch; no local tests claimed.
- **Follow-up:** #213 expands stale-state HTML URL coverage; #215 is the CI-triggering fourth code commit.

## Commit #213 — test HTML URL drags with stale row state

- **SHA:** [27e4c8e8d89f849fcdf2297947c387b62258f189](https://github.com/silicon-valley-mafia/TDrive/commit/27e4c8e8d89f849fcdf2297947c387b62258f189)
- **Message:** U3: cover HTML URL drags with stale row state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:15:52 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts.
- **Code changes:** Adds a stale-state HTML drag test carrying an image src URL. It verifies dragover is accepted, drop is handled, the URL importer receives the extracted image URL and no unsupported-payload warning is shown.
- **Root cause / motivation:** #211 covers HTML data URI but not an ordinary HTTP(S) image src; classifier supports both and both need stale-state dragover coverage.
- **Status:** **Test-only coverage added; no product code change.**
- **Classification:** Regression test; HTML drag payload handling.
- **Pros:** Covers the remaining common HTML media-source case under stale row state.
- **Cons / risks:** DOMParser extraction is tested with synthetic HTML, not an actual browser/WebView payload.
- **Tests / validation:** [skip ci], code commit 3/4 in new batch.
- **Follow-up:** #214 records the matrix; #215 centralizes the MIME type set and triggers CI.

## Commit #214 — record expanded stale drag payload test matrix

- **SHA:** [4d6efc9c1f988d3e4ee2cca1b5230775fd1e19b8](https://github.com/silicon-valley-mafia/TDrive/commit/4d6efc9c1f988d3e4ee2cca1b5230775fd1e19b8)
- **Message:** U3: record expanded stale drag payload coverage [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:16:47 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds rolling state for #211–#213, summarizing stale-state coverage for Mozilla URL, HTML data URI, HTML image/video URL, plus URI-list, internal row move, no active drive, virtual view and editable textarea. Records that these are code commits 1–3 of the batch after #209, all appropriately [skip ci]. The next action is a fourth production change to share BROWSER_URL_DRAG_TYPES between support detection and stale-state detection, with CI on that exact head.
- **Root cause / motivation:** Preserve the test matrix and exact code-commit budget before the consolidation commit.
- **Status:** **Documentation only; no code changed.**
- **Classification:** Session/CI handover; test coverage inventory.
- **Pros:** Makes the required case matrix explicit and prevents an extra workflow before the fourth code commit.
- **Cons / risks:** Tests are only synthetic DOM payloads; do not treat them as proof of native WebView delivery.
- **Tests / validation:** No test run; next code commit expected to trigger the workflow.
- **Follow-up:** #215 consolidates the shared MIME policy; #216 records its exact CI state.

## Commit #215 — share the browser URL drag-type policy across overlay and stale-state checks

- **SHA:** [8843b96b8417f9a322c5e665eec5bf0d87a04b52](https://github.com/silicon-valley-mafia/TDrive/commit/8843b96b8417f9a322c5e665eec5bf0d87a04b52)
- **Message:** U3: share browser URL drag type policy
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:17:13 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Changes isSupportedDrag to use the shared BROWSER_URL_DRAG_TYPES Set rather than a duplicated literal array, while preserving Files as a distinct supported type. The stale-state helper and overlay eligibility now use the same set of text/uri-list, text/x-moz-url and text/html payload types.
- **Root cause / motivation:** The stale-state exception and general overlay supported-drag check previously had duplicated MIME lists which could drift and create a state where a payload is accepted by one path but rejected by the other.
- **Status:** **Small source consistency fix; exact-head CI run triggered but no final result was present by #216.**
- **Classification:** Refactor; maintainability; drag payload routing consistency.
- **Pros:** One shared set defines which browser URL/HTML formats are eligible; Files remains separately supported for the native path.
- **Cons / risks:** Future formats need explicit classification: adding plain text without preserving the tdrive-move sentinel exclusion could recapture internal drags. This does not improve native platform delivery itself.
- **Tests / validation:** Code commit 4/4 in the batch beginning at #209; commit intentionally has no [skip ci] and triggers run 48334391111 on exact SHA 8843b96. At first poll (recorded in #216), 11 jobs created: generated bindings, targeted race, Browser, Android, Linux, Windows and frontend tests were in progress; static/vulnerability, iOS, Darwin and WebKit queued. No failures at first poll; no all-green claim.
- **Follow-up:** #216 records the exact run/job snapshot; inspect the run before the next implementation change and keep WKWebView/WebKitGTK manual delivery open.

## Commit #216 — record exact-head CI trigger for stale-drag MIME consolidation

- **SHA:** [ab7bc98e2a1bf38de07fb39ab66ffd1cd28a8379](https://github.com/silicon-valley-mafia/TDrive/commit/ab7bc98e2a1bf38de07fb39ab66ffd1cd28a8379)
- **Message:** U3: record stale drag matrix and exact-head CI trigger [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:18:06 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Appends a rolling state confirming the four-code-commit batch since #209: #211 (Mozilla/HTML stale drag tests), #212 (no-drive/virtual/editable boundaries), #213 (HTML URL drag test), and #215 (shared MIME set). Records workflow 48334391111 on exact head #215, with 11 jobs created. At first poll, Generated bindings, targeted race, Browser contracts, Android, Linux, Windows and Tests/frontend were in progress; Static/vulnerability, iOS, Darwin and WebKit queued. No failures at that first poll. Specifies the next action is to inspect each job, especially frontend typecheck/lint/Vitest/build, Browser contracts, race and native platform lanes.
- **Root cause / motivation:** Mandatory rolling state after the CI-triggering push; establish exact-head traceability for the stale-drag fix.
- **Status:** **CI evidence/handover only; no source code changed.** The run was in progress/queued at the recorded time and must not be called green.
- **Classification:** CI evidence; session recovery; process.
- **Pros:** Makes it unambiguous which SHA the workflow checks and preserves the complete stale-drag test matrix.
- **Cons / risks:** In-progress/queued jobs are not results. Native non-file drag delivery on WKWebView/WebKitGTK still requires manual verification even if CI passes.
- **Tests / validation:** Workflow 48334391111 created on #215; first-poll states as listed. A direct commit-to-workflow lookup in this session returned an empty list; therefore this result is attributed to the source agent log rather than independently verified. No local tests run here.
- **Follow-up:** Poll run 48334391111, then continue at #217. Do not claim R-U3-3 resolved until stale URI/Mozilla/HTML tests pass on exact code head and native platform manual evidence is recorded.

## Commit #217 — reiterate the four-code-commit CI budget and cancel superseded workflows

- **SHA:** [4fb64ba8443db65264ddac27bbe83d7ab6f45bb2](https://github.com/silicon-valley-mafia/TDrive/commit/4fb64ba8443db65264ddac27bbe83d7ab6f45bb2)
- **Message:** REVIEW: CI budget reminder (max 4 code commits per CI run) [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 15:38:56 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Reiterates the owner rule: no more than one CI workflow per four code commits, and the fourth code commit must be the HEAD of its push without [skip ci]. Records that workflows 48325978725, 48326924551, 48329554935 and 48330400975 were superseded/cancelled, retaining 48334391111 on exact head 8843b96. It also flags the opposite failure: seven code commits (#204, #206, #208, #209, #211, #212, #213) were pushed with [skip ci] before #215 finally triggered CI, exceeding the four-code-commit cap. Requires waiting for run 48334391111 before the next code commit.
- **Root cause / motivation:** Repeated process mistakes caused both too many queued workflows and a long unvalidated code sequence. GitHub's skip directive on the pushed HEAD determines whether a workflow triggers.
- **Status:** **Process/CI governance only; no product behavior changed.**
- **Classification:** Reviewer directive; CI process correction.
- **Pros:** Identifies superseded run IDs, the retained exact-head run and the seven-commit overrun; makes the next allowed push timing unambiguous.
- **Cons / risks:** CI capacity was consumed by redundant workflows and fixes across several suppressed commits remain unvalidated until an allowed run covers them.
- **Tests / validation:** Documentation-only and [skip ci]. The reviewer says run 48334391111 is retained on #215; #224 later records eight green jobs and three Apple/WebKit jobs queued.
- **Follow-up:** #218 audits native File dragover under stale state; continue only after reconciling the #215 run as recorded by the review log.

## Commit #218 — record native File dragover gap under stale internal drag state

- **SHA:** [6dc54e7d020f720435d0e130615a7c5934909617](https://github.com/silicon-valley-mafia/TDrive/commit/6dc54e7d020f720435d0e130615a7c5934909617)
- **Message:** U3: record stale Files drag audit [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:45:14 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a follow-up audit of the stale-drag exception. The shared external set contains Files for normal overlay classification, but hasBrowserURLDragPayload only accepts URI-list, Mozilla URL and HTML. Thus while state.dragState is stale, a native/browser Files dragover is still rejected even though File drop fallback is part of U3. The log asks for a separate Files dragover test and a consistent external-payload predicate; it also says the explicit tdrive-move sentinel must remain protected at the drop handler.
- **Root cause / motivation:** #215 unified URI/HTML drag MIME checks but the stale-state exception did not include Files, leaving the native browser File fallback path inconsistent.
- **Status:** **Defect identified; no production fix in this commit.** #219 adds the test; #221 changes the external set.
- **Classification:** Bug-hunt documentation; browser event routing.
- **Pros:** Finds a distinct remaining case rather than declaring stale drag handling complete after URI tests pass.
- **Cons / risks:** If unaddressed, native File payloads can fail at dragover and the browser may not deliver the subsequent drop/fallback bytes while a stale row drag state remains.
- **Tests / validation:** No test changes. The note cites the #215 run as retained; #224 later records eight completed jobs green and iOS/Darwin/WebKit queued.
- **Follow-up:** #219 adds a stale Files dragover/drop test, #221 includes Files in the shared external type set, #223 extends native-path duplicate suppression.

## Commit #219 — add a stale-state browser File drop regression

- **SHA:** [2b3150b0d6c672e35add00968d3ff101cb25abca](https://github.com/silicon-valley-mafia/TDrive/commit/2b3150b0d6c672e35add00968d3ff101cb25abca)
- **Message:** U3: cover File drop with stale drag state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:46:10 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a mounted DOM test with state.dragState set to a synthetic internal row-drag record. A File is placed in DataTransfer.files. The test dispatches dragover and requires defaultPrevented, dispatches drop and requires it be prevented, expects the native/browser fallback capture to be scheduled once, advances the 250 ms timer, and asserts importBrowserFilesForCurrentFolder receives the File without invoking URL import.
- **Root cause / motivation:** #218 found that stale-state exception covers URL formats but not Files, despite File drop being a supported fallback route.
- **Status:** **Test-first regression added; production helper remains incomplete until #221.**
- **Classification:** Test; browser File dragover/drop regression.
- **Pros:** Covers the full dragover → drop → delayed byte fallback sequence for Files under stale internal drag state.
- **Cons / risks:** It exercises synthetic DOM event dispatch and the fallback timer, not real OS/WebView native-path delivery; that remains a separate dedup/manual platform concern.
- **Tests / validation:** [skip ci], code/test commit 1 in the batch after #215. No local Vitest run claimed.
- **Follow-up:** #220 records the regression and next fix; #221 changes the shared external payload type set.

## Commit #220 — record stale File drag regression and batch state

- **SHA:** [f173816e1b3e384d3b24a172d0bd5e84c2bb497c](https://github.com/silicon-valley-mafia/TDrive/commit/f173816e1b3e384d3b24a172d0bd5e84c2bb497c)
- **Message:** U3: record stale File regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:47:40 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #219's stale-state File drag regression and describes the expected red result on the current code: isSupportedDrag knows Files, but hasExternal/hasBrowserURLDragPayload used for stale-state bypass does not. It confirms the four-commit CI budget starts at #215 and identifies #221 as the next implementation change. The state entry preserves that #215's run 48334391111 had eight jobs green, with iOS/Darwin/WebKit queued at the last source-log poll.
- **Root cause / motivation:** Rolling-state handover and exact issue triage before the production correction.
- **Status:** **Documentation only; defect remains until #221.**
- **Classification:** CI/session handover; defect diagnosis.
- **Pros:** Keeps the expected failure and allowed batch sequence explicit.
- **Cons / risks:** No CI run yet validates #219; stale Files import can still be suppressed at dragover.
- **Tests / validation:** No test run in this commit; #215 run status is transcribed from the source log.
- **Follow-up:** #221 includes Files in the external payload set; #223 adds native-path precedence with stale state; next batch CI follows the four-code-commit rule.

## Commit #221 — allow native/browser File dragovers while row-drag state is stale

- **SHA:** [6be9a8c434f38cbda3d71900ec606721208a4ab5](https://github.com/silicon-valley-mafia/TDrive/commit/6be9a8c434f38cbda3d71900ec606721208a4ab5)
- **Message:** U3: allow File drops through stale drag state
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:48:55 UTC
- **Files:** frontend/src/modules/drop-overlay.ts.
- **Code changes:** Renames BROWSER_URL_DRAG_TYPES to EXTERNAL_DROP_TYPES and expands the set to include Files along with text/uri-list, text/x-moz-url and text/html. Renames hasBrowserURLDragPayload to hasExternalDropPayload and uses the broader set in the stale-state exception and isSupportedDrag. The row-move protocol remains text/plain = tdrive-move and is still excluded from the external set; the drop handler continues to suppress that sentinel explicitly.
- **Root cause / motivation:** Fixes #218/#219: stale internal row state previously allowed URL/HTML payloads but still rejected Files dragover.
- **Status:** **Source fix implemented; exact batch validation scheduled for the fourth code commit after #215.**
- **Classification:** Bug fix; browser/native File drop routing; helper refactor.
- **Pros:** Uses one set of external formats across normal support detection and stale-state exception; restores File fallback while preserving internal text sentinel.
- **Cons / risks:** The external MIME set is now a policy boundary. Adding text/plain broadly would risk capturing TDrive's own move payload. Native path/browser byte precedence still requires an event ordering test.
- **Tests / validation:** #219 adds the failing-parent regression; #221 is code commit 2 after #215. No CI triggered at this commit.
- **Follow-up:** #222 records the implementation; #223 extends existing native path suppression coverage; #225 adds target boundary coverage and serves as the fourth code commit/CI trigger.

## Commit #222 — record external File drag fix and remaining native precedence test

- **SHA:** [cd5c8817b31011e9398abef8145445548f67e70f](https://github.com/silicon-valley-mafia/TDrive/commit/cd5c8817b31011e9398abef8145445548f67e70f)
- **Message:** U3: record external File drag fix [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:49:26 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the EXTERNAL_DROP_TYPES change and the stale Files drag regression. Calls out the remaining requirement to extend native Wails path precedence coverage: a native path notification arriving while stale drag state is active must still suppress the delayed browser-byte fallback, preventing duplicate upload.
- **Root cause / motivation:** Rolling handover; the external File exception is implemented but native/browser dual-path dedup must also work in this state.
- **Status:** **Documentation only; no product change.** Native path precedence regression is added by #223.
- **Classification:** Session/CI handover; regression planning.
- **Pros:** Keeps native-vs-browser duplicate prevention in scope rather than equating dragover acceptance with end-to-end File drop correctness.
- **Cons / risks:** Without the paired test, accepting Files might enable the browser fallback without proving native path notification still cancels it.
- **Tests / validation:** No tests changed. No CI run on this batch yet.
- **Follow-up:** #223 extends the native path test to stale state; #225 adds nested target, no-drive and virtual-view boundaries before the fourth code commit.

## Commit #223 — test native path precedence when a File drag starts under stale row state

- **SHA:** [0a6abae2e0652dc8dac2535b4575fc418ca4f3b3](https://github.com/silicon-valley-mafia/TDrive/commit/0a6abae2e0652dc8dac2535b4575fc418ca4f3b3)
- **Message:** U3: guard native File precedence with stale drag state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:50:17 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Extends the existing matching-native-path suppression test by setting state.dragState, dispatching a Files dragover and asserting it is defaultPrevented before dispatching the File drop. The remainder of the test verifies the matching native Wails path notification suppresses the 250 ms browser byte fallback, so the same OS file is not imported through both channels.
- **Root cause / motivation:** File dragover is now accepted even with stale internal drag state; native/browser dedup must remain intact under that newly allowed path.
- **Status:** **Test extension added; exact CI validation pending.**
- **Classification:** Regression test; native/browser event precedence; duplicate-upload prevention.
- **Pros:** Covers accepted dragover plus native path arrival suppressing browser-byte fallback in a single scenario.
- **Cons / risks:** Test simulates the Wails path notification through application state rather than using an actual OS drag/WebView; manual platform coverage is still needed.
- **Tests / validation:** [skip ci], code commit 3 of the new batch after #215. Source log #224 records eight CI jobs green on #215, with iOS/Darwin/WebKit queued.
- **Follow-up:** #224 records this case; #225 is the fourth code commit and adds target boundary coverage to trigger the next CI workflow.

## Commit #224 — record stale File/native-path precedence and exact CI status

- **SHA:** [8444afa4649aae6349203aecec93eab6c246924e](https://github.com/silicon-valley-mafia/TDrive/commit/8444afa4649aae6349203aecec93eab6c246924e)
- **Message:** U3: record native File precedence regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:51:01 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a rolling-state entry that the existing native path precedence regression now sets stale dragState, dispatches a Files dragover and requires it to be prevented before dispatching the drop. The test then checks the matching Wails native path event suppresses the 250 ms browser-byte fallback, avoiding duplicate upload. Records run 48334391111 on #215 as eight jobs green, with iOS, Darwin and WebKit still queued at the last poll and no failures. Notes that internal row movement remains text/plain=tdrive-move and is excluded from the external MIME set/drop handler.
- **Root cause / motivation:** Preserve the exact stale File/native-path test state and reconcile the workflow triggered by #215 before starting another code batch.
- **Status:** **Evidence/handover only; no product code changed.** The run has eight successful job groups in the source log; three Apple/WebKit jobs remained queued.
- **Classification:** CI evidence; session handover; regression inventory.
- **Pros:** Keeps native path precedence and stale drag state in one test scenario; preserves the exact SHA-to-run mapping.
- **Cons / risks:** The source log reports the workflow's last poll, not a fully completed all-platform matrix. Native WebView delivery remains a manual owner check.
- **Tests / validation:** Source log reports run 48334391111 on #215: eight jobs passed, iOS/Darwin/WebKit queued, no failures at that snapshot. No local test execution claimed.
- **Follow-up:** #225 adds nested-target, active-drive and virtual-view File boundary coverage and is the fourth code commit triggering the next workflow.

## Commit #225 — bound stale File drops to the active real file list

- **SHA:** [79606a7a2b9e90ff464896f94d4e7a570b4589f7](https://github.com/silicon-valley-mafia/TDrive/commit/79606a7a2b9e90ff464896f94d4e7a570b4589f7)
- **Message:** U3: cover File drop target boundaries
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:54:26 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a DOM test placing a child div inside #file-list and setting stale dragState. A Files dragover/drop on that descendant must be accepted, captured once and, after the 250 ms fallback timer, imported through importBrowserFilesForCurrentFolder. The same test then removes the active channel and checks a Files dragover is not accepted; it then restores the channel, switches to the virtual Photos view and checks dragover is not accepted and neither extra capture nor import occurs.
- **Root cause / motivation:** Verify the stale-state exception remains bounded by the ordinary import target rules: descendant of real file list, active drive and non-virtual view. The earlier stale Files case only used the list root.
- **Status:** **Test coverage expanded; first CI run exposed one test expectation that conflated drop consumption with import eligibility.** #227 corrects that assertion.
- **Classification:** Regression test; target-boundary behavior; browser File drop.
- **Pros:** Checks a descendant hit target and ensures stale drag state does not widen import to absent drives or virtual views.
- **Cons / risks:** The initial no-drive/virtual-view assertions incorrectly expected the synthetic drop itself to remain unprevented; the list's own drop listener can consume an event even when no import is started. The actual eligibility boundary should be asserted on dragover and by checking no new source capture/import.
- **Tests / validation:** This is the fourth code commit in the batch after #215 and was pushed without [skip ci] to trigger CI 48342261078. Source log #228 records frontend typecheck/lint passed, 2,545 tests passed / 1 failed at the synthetic no-drive drop defaultPrevented assertion; Generated bindings, Static and Android passed, other jobs were in progress/queued. No local suite result.
- **Follow-up:** #226 records the exact run/batch; #227 changes the test to assert dragover acceptance and no extra import rather than drop.defaultPrevented.

## Commit #226 — record the stale File boundary batch and CI trigger

- **SHA:** [5a5c38eb8299702ca97fec3054785a8524ad9e8f](https://github.com/silicon-valley-mafia/TDrive/commit/5a5c38eb8299702ca97fec3054785a8524ad9e8f)
- **Message:** U3: record File drag batch and CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 15:55:25 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records exact code head #225 and the four code commits after run 48334391111: #219 stale File drag regression; #221 include Files in EXTERNAL_DROP_TYPES; #223 stale-state native path precedence test; #225 nested file-list/active-drive/virtual-view test. Records the stale File exception and the boundaries it must preserve. Notes run 48334391111 on #215 with eight successful jobs and iOS/Darwin/WebKit queued. Establishes run 48342261078 on #225 as the next CI workflow.
- **Root cause / motivation:** Mandatory rolling checkpoint and exact four-code-commit accounting.
- **Status:** **Documentation only; no product behavior changed.**
- **Classification:** CI evidence; handover; test inventory.
- **Pros:** Provides a clear commit batch and separates the new run from the previous one.
- **Cons / risks:** Run 48342261078 was still in progress apart from the frontend failure later captured in #228; other queued jobs are not passes.
- **Tests / validation:** No tests changed. Source log identifies the code batch and exact CI workflow.
- **Follow-up:** #227 repairs the overly strict test expectation; #231 forms the next fourth-code-commit trigger after #225.

## Commit #227 — assert File target eligibility at dragover, not synthetic drop consumption

- **SHA:** [437cdad7e39f009e0b048d73679d1ecf717c288e](https://github.com/silicon-valley-mafia/TDrive/commit/437cdad7e39f009e0b048d73679d1ecf717c288e)
- **Message:** U3: assert File dragover boundaries without coupling drop consumption
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:04:34 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Updates #225's boundary test. For no active channel and virtual Photos view, it now dispatches a Files dragover and asserts defaultPrevented is false. It then dispatches the synthetic drop but no longer asserts the drop's defaultPrevented state; instead, it asserts the existing browser File capture/import counts remain unchanged. This avoids coupling import eligibility to another list-level drop listener that may consume a synthetic event regardless of whether a backend import is allowed.
- **Root cause / motivation:** Run 48342261078 showed the single failed assertion was the no-drive synthetic drop's defaultPrevented value. Review identified that dragover is the app's acceptance gate; the eventual drop may be prevented by another list event handler even when this importer ignores it.
- **Status:** **Test expectation corrected; production code unchanged.** The run 48342261078 remains red for its pinned #225 head; this correction needs a later CI run.
- **Classification:** Test correction; CI failure triage.
- **Pros:** Asserts the actual product contract (do not accept external drag when there is no real import target) without relying on a global event-consumption side effect.
- **Cons / risks:** The test should still assert both no capture and no import after the synthetic drop, which it does; actual WebView event routing remains manual.
- **Tests / validation:** Test-only correction; [skip ci], code commit 1 in the next four-code-commit window. #228 records run 48342261078 as 2,545 passed / one failed; no post-fix test result yet.
- **Follow-up:** #228 records exact failure; #229 adds outside-file-list File drop coverage; #231 adds the fourth code commit and triggers the next CI run.

## Commit #228 — record the first File boundary CI failure

- **SHA:** [c61576b7873ee24dc789b641d2f473ae4578e98a](https://github.com/silicon-valley-mafia/TDrive/commit/c61576b7873ee24dc789b641d2f473ae4578e98a)
- **Message:** U3: record frontend test failure triage [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:05:08 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records run 48342261078 on #225: main frontend job typecheck/lint passed; Vitest had 2,545 pass and one failure at drop-overlay.dom.test.ts line 588, where the no-drive synthetic drop was expected not to be defaultPrevented. Generated bindings, Static/vulnerability and Android passed; Browser/race/Linux/Windows were active; Apple/WebKit queued. It identifies the failure as a test expectation issue because dragover acceptance, not subsequent synthetic drop consumption, is the import eligibility check. Records #227's correction.
- **Root cause / motivation:** Preserve the exact CI failure and its test-only diagnosis before adding more boundary cases.
- **Status:** **Evidence only; no source change.** The #225 head remains the failed workflow head; #227 corrects the test, not the old checked-out commit.
- **Classification:** CI evidence; failure triage; handover.
- **Pros:** Distinguishes one incorrect assertion from production behavior and avoids overclaiming other jobs that were still in progress.
- **Cons / risks:** The fixed test is not green until a later run. The status of in-progress jobs must not be interpreted as pass.
- **Tests / validation:** Run 48342261078: 2,545 frontend tests passed, one failed; TypeScript/lint passed; several other jobs passed or were in progress; iOS/Darwin/WebKit queued.
- **Follow-up:** #229/#230 add remaining File surface boundary tests; #231 tests internal sentinel precedence and is the fourth code commit.

## Commit #229 — test browser File drops outside the import surface

- **SHA:** [beb72c8dfbe791143c6c5d922c7bf6e4e8f9833e](https://github.com/silicon-valley-mafia/TDrive/commit/beb72c8dfbe791143c6c5d922c7bf6e4e8f9833e)
- **Message:** U3: test File drops outside import surface [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:06:00 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a stale-state File drag test dispatched to a normal div outside #file-list. It asserts dragover and drop are not prevented, the delayed browser File capture is not scheduled and no browser File importer is called.
- **Root cause / motivation:** The stale-state exception must not widen the drag overlay to accept Files from arbitrary app regions; only the actual file-list surface should accept an import.
- **Status:** **Test-only target-boundary coverage added; no production change.**
- **Classification:** Regression test; target filtering.
- **Pros:** Explicitly guards against imports from outside the designated file list.
- **Cons / risks:** Synthetic target test; does not prove hit testing on real nested UI/webview layers.
- **Tests / validation:** [skip ci], code commit 2 of the current batch. No local Vitest run.
- **Follow-up:** #230 adds editable-control exclusion; #231 adds internal sentinel precedence and triggers CI.

## Commit #230 — test browser File drops on editable controls are ignored

- **SHA:** [6aac666613cc6e4683ff54b0630bc3a6fddd6e1b](https://github.com/silicon-valley-mafia/TDrive/commit/6aac666613cc6e4683ff54b0630bc3a6fddd6e1b)
- **Message:** U3: test File drops on editable controls [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:06:22 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a stale-state File drag test with a textarea nested inside #file-list. It asserts Files dragover/drop are not accepted, no browser-file capture timer is scheduled and no importer call occurs. This covers the isFileListTarget editable-element exclusion.
- **Root cause / motivation:** The importer should not steal file drops intended for a textarea or other editable UI, even when stale internal row-drag state exists.
- **Status:** **Test-only regression added; no product code changed.**
- **Classification:** Regression test; editable-target interaction.
- **Pros:** Keeps drag/drop import from interfering with user text input while stale state is present.
- **Cons / risks:** Adds textarea coverage but the production selector also includes input/select/contenteditable; those remain covered by existing URL/paste tests or need their own cases if verification matrix requires each.
- **Tests / validation:** [skip ci], code commit 3 of the four-code-commit batch.
- **Follow-up:** #231 verifies the tdrive-move sentinel wins even if Files is also offered; then inspect the triggered CI.

## Commit #231 — keep the internal row-move sentinel authoritative when Files is also offered

- **SHA:** [8ff9fa6f29ad5c744439b4f2de43d6f7c575aa25](https://github.com/silicon-valley-mafia/TDrive/commit/8ff9fa6f29ad5c744439b4f2de43d6f7c575aa25)
- **Message:** U3: preserve internal row-move sentinel with Files payload
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:06:47 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a regression with stale dragState and a DataTransfer that offers both Files and text/plain='tdrive-move'. The Files dragover should be accepted so browser/native path handling can proceed, but on drop the explicit internal move sentinel remains authoritative: event.defaultPrevented stays false, no browser File fallback timer/capture is started and no File importer is called.
- **Root cause / motivation:** Expanding the stale dragover allowlist to Files could inadvertently capture TDrive's own internal row move if a runtime reports both Files and the plain-text sentinel.
- **Status:** **Test-only precedence regression added; no production code change.** It is the fourth code commit after #225 and is intended to trigger the next CI workflow.
- **Classification:** Regression test; internal/external drag precedence.
- **Pros:** Makes the intended precedence explicit: accept dragover for Files but suppress actual browser import when tdrive-move identifies an internal row move.
- **Cons / risks:** Uses a synthetic DataTransfer with both types; actual native drag data may differ across platform runtimes. Manual Windows/macOS/Linux drop tests remain necessary.
- **Tests / validation:** No [skip ci] marker; code commit 4/4 after #225 and intended CI trigger. The run/result is recorded in a subsequent review log, not in this commit.
- **Follow-up:** Poll the workflow triggered by #231, especially all stale-state File tests and frontend/browser/race/native jobs. Then continue with #232.

## Commit #232 — record File boundary batch and CI run 48344887976

- **SHA:** [605960d72ff8438b5418df372001d434e6595be5](https://github.com/silicon-valley-mafia/TDrive/commit/605960d72ff8438b5418df372001d434e6595be5)
- **Message:** U3: record File boundary regression batch and CI run [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:08:20 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the four code commits after run 48334391111: #219 added stale-state File drag, #221 added Files to EXTERNAL_DROP_TYPES, #223 covered native Wails path precedence while stale state is set, and #225 added descendant-target/no-drive/virtual-view cases. Captures run 48342261078 on exact head #225: initial progress poll reported 2,545 passing frontend tests and one failed assertion in the synthetic no-drive drop case; TypeScript and lint passed; Generated bindings, Static and Android passed; Browser, race, Linux and Windows were active; Apple/WebKit queued. A later state in the same log identifies the single test-oracle problem and the final platform status.
- **Root cause / motivation:** Rolling handover for the File boundary test batch and exact CI-head mapping.
- **Status:** **Documentation only; no code behavior changed.** The run's single frontend assertion is corrected by #227; it was not reported as a production import failure.
- **Classification:** CI evidence; session handover; regression batch inventory.
- **Pros:** Distinguishes the exact #225 code head, records the completed vs active lanes and lists the covered scenarios.
- **Cons / risks:** A first-poll snapshot is not a final run; queued/running lanes must not be represented as passes.
- **Tests / validation:** Workflow 48342261078 on #225 had TypeScript/lint success, 2,545 tests passing, one frontend test failing; other jobs as above.
- **Follow-up:** #233/#234 record the failure oracle and final platform states; #235 corrects the test.

## Commit #233 — record frontend test-oracle failure in the File boundary suite

- **SHA:** [881f4b1a4c711b384b931073673fdf5e2f0138d3](https://github.com/silicon-valley-mafia/TDrive/commit/881f4b1a4c711b384b931073673fdf5e2f0138d3)
- **Message:** U3: update failing boundary test oracle and CI state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:17:29 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds a follow-up state explaining that the four new negative-boundary tests assert defaultPrevented=false on synthetic events. But drop events can be prevented by surrounding list-level drop handling independently of the importer's dragover eligibility. The test should assert dragover acceptance for eligible targets, and for ineligible targets assert that no File capture/import occurs; it should not couple the latter to whether a later synthetic drop was prevented by another listener.
- **Root cause / motivation:** Run 48342261078 found four assertions failing before the no-import/capture counters ran; the test was checking global event cancellation, not importer eligibility.
- **Status:** **Test oracle issue documented; no source change.** #235 removes the brittle assertions.
- **Classification:** CI/test diagnosis; regression-test quality.
- **Pros:** Narrows the contract to the behavior owned by this import controller and avoids a brittle assumption about other DOM handlers.
- **Cons / risks:** The test must still prove no source capture or upload occurred; simply removing all assertions would weaken coverage.
- **Tests / validation:** Source log records run 48344887976/48342261078 status: frontend typecheck/lint passed; 2,545 existing tests passed and four newly added negative-boundary assertions failed; other jobs had statuses updated in #234.
- **Follow-up:** #234 reconciles final job states; #235 changes only the four test expectations.

## Commit #234 — reconcile core CI lanes and queued Apple/WebKit jobs

- **SHA:** [7e5dfdbdf6f07e80530830188e3e95f8057c80e5](https://github.com/silicon-valley-mafia/TDrive/commit/7e5dfdbdf6f07e80530830188e3e95f8057c80e5)
- **Message:** U3: record core CI results and queued Apple lanes [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:20:55 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Reconciles run 48344887976 on #231's test predecessor/head #231? The run checked code head 8ff9fa6 (the #231 test head in that sequence): passed Windows Wails, Linux Wails/AppImage, targeted race, Android, Static/vulnerability, generated bindings and Browser frontend contracts. The main Tests/frontend job failed only four negative defaultPrevented assertions in the newly added outside/no-drive/virtual/editor/sentinel tests; 2,545 existing tests passed, typecheck/lint passed. Darwin Wails, iOS simulator/device archive and WebKit media tests remained queued with no runners; the workflow itself was still not terminal. Records the proposed fix: remove only brittle negative cancellation assertions and retain side-effect/capture checks plus positive active-file-list dragover assertions.
- **Root cause / motivation:** Record final core test status and separate the one test-oracle error from product behavior, while preserving Apple/WebKit lanes as outstanding.
- **Status:** **CI evidence only; no code fix.** The core build/test lanes except the specific frontend test assertions passed; the overall run is not all-platform complete because Darwin/iOS/WebKit were queued.
- **Classification:** CI evidence; review handover.
- **Pros:** Distinguishes passing native/Linux/Windows/browser/race checks from the one frontend test failure and queued Apple/WebKit validation.
- **Cons / risks:** The workflow overall was not terminal; queued jobs are not passes. Native non-file browser drag still requires owner-manual platform verification.
- **Tests / validation:** Run 48344887976: Windows/Linux/Android/Browser/race/Static/bindings passed; frontend suite 2,545 passed plus four failing boundary assertions; Darwin/iOS/WebKit queued.
- **Follow-up:** #235 removes only the brittle negative defaultPrevented checks; #237/#239 add further positive File metadata/items cases.

## Commit #235 — assert File import boundaries through side effects rather than incidental drop cancellation

- **SHA:** [6bbeea7e5824d89ce95c9ac90a75b4c3d65d841c](https://github.com/silicon-valley-mafia/TDrive/commit/6bbeea7e5824d89ce95c9ac90a75b4c3d65d841c)
- **Message:** U3: assert File drop import boundaries by side effect [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:21:13 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Removes seven assertions that expected the synthetic dragover/drop event's defaultPrevented=false for no-drive, virtual-view, outside-file-list, editable textarea and internal move boundary cases. Preserves positive active file-list dragover assertions and the negative side-effect checks that the browser File capture timer/importer are not invoked.
- **Root cause / motivation:** The synthetic drop event can be consumed by a list-level listener even when the browser import handler decides not to accept it. The event cancellation flag is not a reliable test oracle for the importer boundary.
- **Status:** **Test-only oracle correction implemented; the previous 48344887976 run remains failed on its immutable #231 head.** A future run is required.
- **Classification:** Test correction; regression hardening.
- **Pros:** Tests the importer contract directly by checking no capture/no upload, while keeping positive dragover acceptance checks where the import overlay owns that behavior.
- **Cons / risks:** The removed negative cancellation assertions reduce visibility into event propagation itself; other event-contract tests must cover where preventDefault is intentionally required. The side-effect checks remain the primary import gate.
- **Tests / validation:** Test-only change, [skip ci], code commit 1 in the new batch. No local Vitest run.
- **Follow-up:** #236 records the correction; #237 verifies File bytes take precedence over text/plain preview metadata.

## Commit #236 — record test-oracle correction and reviewer state

- **SHA:** [22f1e2ca78904d35c42d7c429dace789efc82d12](https://github.com/silicon-valley-mafia/TDrive/commit/22f1e2ca78904d35c42d7c429dace789efc82d12)
- **Message:** U3: record frontend boundary failure triage [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:22:22 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the exact #235 changes and prior 48344887976 CI state. Confirms #235 changed only tests: removed negative defaultPrevented assertions for no-drive, virtual view, outside list, editable control and internal row-move cases; retained capture/import side-effect checks and the positive active file-list dragover assertions. Re-reads AGENTS.md, CONTRIBUTING.md, START-HERE, DIRECTIVE, README and TESTING/transfer/mounts architecture; reviewer state GO and no newer DEFECT as of its timestamp. Sets next step to inspect parser precedence for simultaneous Files and text/plain metadata and add a regression.
- **Root cause / motivation:** Mandatory rolling recovery after the test-oracle correction.
- **Status:** **Documentation only; no production change.**
- **Classification:** CI/test handover; process.
- **Pros:** Maintains the exact test correction and makes the next test-first subcase explicit.
- **Cons / risks:** The correction remains unverified until a later CI run; the previous run checked the old #231 head.
- **Tests / validation:** No new test result; run 48344887976 still had four failures on #231 before #235 was committed.
- **Follow-up:** #237 adds stale File plus text/plain preview metadata; #239 adds DataTransfer.items-only File; next CI-triggering fourth code commit is still to come.

## Commit #237 — prove File bytes win over simultaneous text/plain preview metadata

- **SHA:** [dc67479a0b091259ed0442b5f6197017f7ed9fee](https://github.com/silicon-valley-mafia/TDrive/commit/dc67479a0b091259ed0442b5f6197017f7ed9fee)
- **Message:** U3: cover stale File drops with text metadata [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:23:16 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a stale-state browser drop test where DataTransfer offers Files and text/plain, and text/plain contains a URL-like preview string while DataTransfer.files contains the actual image File. The test asserts dragover is accepted, the delayed browser File capture happens once, the File importer receives the original File, and URL import is not called.
- **Root cause / motivation:** #236 identifies a possible ambiguity: browsers may offer both File bytes and text metadata/preview. Classifier precedence must prefer actual File bytes, rather than accidentally downloading the text URL.
- **Status:** **Test-only regression added; current classifier already has FileList-first precedence, now covered through stale-state drop routing.**
- **Classification:** Regression test; payload precedence; security/data correctness.
- **Pros:** Demonstrates the actual file bytes remain authoritative when string metadata is also exposed.
- **Cons / risks:** Covers DataTransfer.files; the separate DataTransfer.items-only path is added in #239.
- **Tests / validation:** [skip ci], code commit 2 in the current four-code batch. No local test run claimed.
- **Follow-up:** #238 records the new precedence test; #239 tests items-only File payloads with an empty FileList.

## Commit #238 — record File/text metadata precedence regression

- **SHA:** [523e5f09086eccfa5d3f4990756f2a32b02134f6](https://github.com/silicon-valley-mafia/TDrive/commit/523e5f09086eccfa5d3f4990756f2a32b02134f6)
- **Message:** U3: record mixed File metadata regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:23:46 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Adds rolling state for #237 and records the classifier precedence: FileList is evaluated before URI/Mozilla/HTML/plain-text strings, and the test proves actual File bytes are imported instead of a text/plain preview URL. Records code batch count 2/4 and the next test-first action for an empty FileList with file-kind DataTransfer.items.
- **Root cause / motivation:** Mandatory session recovery and explicit next action.
- **Status:** **Documentation only; no product change.**
- **Classification:** Session handover; regression inventory.
- **Pros:** Keeps the payload precedence guarantee and code-batch count clear.
- **Cons / risks:** The test covers FileList but not items-only source payloads; a WebView may expose the latter.
- **Tests / validation:** No tests changed; no CI result for #235–#237 yet.
- **Follow-up:** #239 adds item-only File test; next production/test commit before the CI-triggering fourth.

## Commit #239 — test DataTransfer.items-only File import under stale row drag state

- **SHA:** [d2234330335221362bce4d2272efb2d498776912](https://github.com/silicon-valley-mafia/TDrive/commit/d2234330335221362bce4d2272efb2d498776912)
- **Message:** U3: cover item-only File drops with stale drag state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:24:19 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Extends the shared test helper to accept an explicit itemFiles list separate from DataTransfer.files. Adds an item-only File scenario where DataTransfer.types includes Files, DataTransfer.files is empty and DataTransfer.items contains one file-kind item whose getAsFile returns the File. With stale dragState, the test asserts dragover is accepted, the fallback capture timer is scheduled and the importer receives the actual File.
- **Root cause / motivation:** Some WebViews expose actual file entries through DataTransfer.items even when DataTransfer.files is empty; the classifier has an items fallback that needs integration coverage under stale row-drag state.
- **Status:** **Test-only regression added; production classifier is unchanged.**
- **Classification:** Regression test; browser/WebView compatibility.
- **Pros:** Covers the alternate standards-based File enumeration path and verifies it reaches the delayed File-byte importer.
- **Cons / risks:** Synthetic getAsFile behavior is not equivalent to every native WebView implementation; manual Wails WebView checks remain necessary.
- **Tests / validation:** [skip ci], code commit 3 in the batch started after #231; the fourth code commit should trigger CI.
- **Follow-up:** Continue with #240 and #241; inspect the exact-head CI run after the fourth code commit.

## Commit #240 — record FileList/items-only regression and next editable-target case

- **SHA:** [48c05cc89e21a70015f279efb584bc0a48e57fe1](https://github.com/silicon-valley-mafia/TDrive/commit/48c05cc89e21a70015f279efb584bc0a48e57fe1)
- **Message:** U3: record item-only File drop regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:25:16 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #239's new stale-state File-kind DataTransfer.items test and reiterates classifier precedence: FileList first, then file-kind items, then string metadata. The log records current code commit 3/4 after run 48344887976 and identifies the next case: File drops on input, select and contenteditable surfaces while stale drag state is active.
- **Root cause / motivation:** Required rolling state and next test-first step after adding items-only File coverage.
- **Status:** **Documentation only; no production source changed.**
- **Classification:** Session handover; regression inventory.
- **Pros:** Preserves FileList/items precedence and the next editable-surface requirement.
- **Cons / risks:** Items-only tests are synthetic; native WebView behavior still requires manual validation.
- **Tests / validation:** No tests changed. CI 48344887976 on #231 had the four newly added negative event-cancellation assertions failing; #235 corrects their oracle.
- **Follow-up:** #241 adds input/select/contenteditable File drop cases.

## Commit #241 — test File drops on input, select and contenteditable targets

- **SHA:** [998d1318972fcf243eb643846c5daa3621bf2734](https://github.com/silicon-valley-mafia/TDrive/commit/998d1318972fcf243eb643846c5daa3621bf2734)
- **Message:** U3: cover all editable File drop boundaries
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:26:14 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds one test that nests input, select and contenteditable=true elements inside the file list, sets stale dragState and dispatches Files dragover/drop on each. It asserts that neither browser File capture nor importBrowserFilesForCurrentFolder is called.
- **Root cause / motivation:** The File-drop path needs to respect the same editable-target exclusion as URL paste/drop; existing coverage did not test all editor element types while stale row state is set.
- **Status:** **Test-only boundary coverage added; production guard still only explicitly matches contenteditable=true at this point.**
- **Classification:** Regression test; editor interaction boundaries.
- **Pros:** Groups three common editable surfaces under a single no-import invariant.
- **Cons / risks:** Does not yet cover contenteditable empty value, plaintext-only, or nested contenteditable=false islands; #242/#244 add those semantics.
- **Tests / validation:** No [skip ci] marker was present in the commit subject; source log says it triggered run 48349029697 on this exact head. At first poll, frontend typecheck/lint/coverage/build, generated bindings, Android and static/vulnerability passed; Go/race/Browser/Linux/Windows were active; iOS/Darwin/WebKit queued. No failure reported at that snapshot.
- **Follow-up:** #242 adds empty and plaintext-only contenteditable tests; #244 adds contenteditable=false island behavior; #245 fixes the production predicate.

## Commit #242 — test empty and plaintext-only contenteditable states

- **SHA:** [26529173c8405d6a1179df58ce9781f5bd8b4c21](https://github.com/silicon-valley-mafia/TDrive/commit/26529173c8405d6a1179df58ce9781f5bd8b4c21)
- **Message:** U3: cover non-true editable drop targets [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:33:35 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds test cases for a div with contenteditable="" and another with contenteditable="plaintext-only", both nested in the file list. While stale dragState is set, File dragover/drop on either must not capture or import the File.
- **Root cause / motivation:** HTML contenteditable is an enumerated attribute; empty and plaintext-only values also enable editing. Existing selector only excluded the literal [contenteditable="true"].
- **Status:** **Test-first regression added; production code still fails these cases until #245.**
- **Classification:** Test-first browser interaction regression; editor boundary.
- **Pros:** Expands coverage beyond the simplest true value and exposes an exact selector gap.
- **Cons / risks:** The tests do not yet cover inherited contenteditable state or explicit false islands; #244 supplies the latter.
- **Tests / validation:** [skip ci], code commit 1 in the new editable-boundary batch after run 48349029697. No local Vitest result claimed.
- **Follow-up:** #243 records the test-first state; #244 tests the nearest false ancestor exception.

## Commit #243 — record contenteditable edge-case test-first state

- **SHA:** [2d7f88c2155f022b844527fe06cdfbacae0609b7](https://github.com/silicon-valley-mafia/TDrive/commit/2d7f88c2155f022b844527fe06cdfbacae0609b7)
- **Message:** U3: record editable contenteditable edge-case regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:34:23 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that #242 adds tests for empty and plaintext-only editable values, while the current isFileListTarget selector matches only input, textarea, select and contenteditable="true". Describes the planned fix: resolve the nearest contenteditable ancestor, interpreting empty/true/plaintext-only as editable and false as a non-editable island.
- **Root cause / motivation:** Rolling state before the last test in the batch and production predicate repair.
- **Status:** **Documentation only; no product code changed.**
- **Classification:** Test handover; DOM semantics research.
- **Pros:** Makes the HTML enumerated-attribute semantics explicit, including the necessary false exception.
- **Cons / risks:** Incorrectly blocking all descendants of a contenteditable ancestor would also block a nested false island; a nearest-ancestor implementation is needed.
- **Tests / validation:** No tests changed. Run 48349029697 on #241 had frontend, bindings, Android and static green at the snapshot; Go/race/Browser/Linux/Windows still in progress; Apple lanes queued.
- **Follow-up:** #244 tests a false island; #245 implements nearest-ancestor semantics.

## Commit #244 — verify a contenteditable=false island remains a valid drop target

- **SHA:** [e67ff76f806e9950bce4e566fcecfa527d163b8e](https://github.com/silicon-valley-mafia/TDrive/commit/e67ff76f806e9950bce4e566fcecfa527d163b8e)
- **Message:** U3: cover explicit contenteditable=false drop regions [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:35:07 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds an outer contenteditable=true div inside the file list and a nested child with contenteditable=false. With stale dragState, a File dragover on the false island must be prevented/accepted; drop should schedule browser File capture and ultimately invoke the File importer.
- **Root cause / motivation:** Nearest contenteditable state determines whether a nested region is editable. A selector such as target.closest('[contenteditable]') that rejects every match would incorrectly block the explicitly non-editable island.
- **Status:** **Test-first regression added; production implementation follows in #245.**
- **Classification:** Regression test; nested editor hit-testing semantics.
- **Pros:** Protects the important exception to broad contenteditable exclusion and forces the production check to inspect the nearest ancestor's actual value.
- **Cons / risks:** Synthetic DOM only; browser-specific editable inheritance and hit testing need manual validation if this UI pattern is used in production.
- **Tests / validation:** [skip ci], code commit 2 in the batch. No local Vitest result claimed.
- **Follow-up:** #245 implements the nearest-ancestor predicate; #246 records batch status.

## Commit #245 — interpret nearest contenteditable ancestor for File drop eligibility

- **SHA:** [28651b718bb155f6e2adf8ea4408387e100ee7de](https://github.com/silicon-valley-mafia/TDrive/commit/28651b718bb155f6e2adf8ea4408387e100ee7de)
- **Message:** U3: honor all contenteditable states for File drops [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:35:37 UTC
- **Files:** frontend/src/modules/drop-overlay.ts.
- **Code changes:** Adds isEditableSurface(target). Input, textarea and select remain excluded. For contenteditable, it obtains the nearest [contenteditable] ancestor and treats every value except "false" as editable; that covers the empty enumerated value, "true" and "plaintext-only". The nearest false ancestor remains a valid non-editable island inside an editable parent. isFileListTarget now delegates to this helper rather than matching only [contenteditable="true"].
- **Root cause / motivation:** Fixes the selector gap exposed by #242/#244; the previous literal selector missed two valid editing values and could not model a nested false island.
- **Status:** **Source-level predicate fix implemented; validation was pending at the next handover.**
- **Classification:** Bug fix; HTML editing-state semantics; drop target eligibility.
- **Pros:** Aligns with the enumerated contenteditable attribute and resolves inheritance by nearest ancestor; keeps standard form controls excluded.
- **Cons / risks:** Attribute values are normalized to lowercase but are not trimmed; this is consistent with enumerated attribute parsing, but unusual malformed values should remain explicitly tested if needed. The helper is shared by URL/File/data URI intake and therefore alters all drop/paste acceptance checks using isFileListTarget.
- **Tests / validation:** Tests from #241/#242/#244 exercise input/select/true/empty/plaintext-only/false-island cases. #246 records run 48349029697 on the preceding head #241, not #245; this fix is code commit 3/4 in the batch. No post-fix CI result yet.
- **Follow-up:** #246 records CI progress and batch count; #247 adds clipboard FileList/items-only tests as code commit 4/4 and triggers the next run.

## Commit #246 — record editable target checks and prepare clipboard File paste coverage

- **SHA:** [565104e75d99b36d0ddea98fbabc12a51b425dcc](https://github.com/silicon-valley-mafia/TDrive/commit/565104e75d99b36d0ddea98fbabc12a51b425dcc)
- **Message:** U3: record editable target implementation and paste test [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:36:36 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the editable-target batch: #242 tests empty/plaintext-only values, #244 tests a nested contenteditable=false island, and #245 changes isEditableSurface/isFileListTarget to check the nearest contenteditable ancestor. It records that run 48349029697 targets #241 and, at the log snapshot, frontend coverage and production build, Browser contracts, race, generated bindings, Android and static/vulnerability passed; Linux native dependencies were still installing, Windows in update/package identity checks; iOS/Darwin/WebKit queued. It declares code commit count 3/4 and specifies the fourth commit should add clipboard FileList and items-only File paste tests with CI enabled.
- **Root cause / motivation:** Maintain rolling state and distinguish run #241's completed checks from the later #242–#245 source changes.
- **Status:** **Documentation only; no product behavior changed.** #245 is not yet validated by run 48349029697 because that run checked #241.
- **Classification:** CI evidence; process handover; regression inventory.
- **Pros:** Correctly pins the CI evidence to #241 and preserves the new code/test batch position.
- **Cons / risks:** The later source fix #245 is not covered by the run cited in this entry. Queued Apple/WebKit are not passes.
- **Tests / validation:** Source log reports run 48349029697 on #241; frontend/Browser/race/bindings/Android/static passed; Linux/Windows still in progress; iOS/Darwin/WebKit queued.
- **Follow-up:** #247 adds clipboard FileList and items-only File tests and is the fourth code commit intended to trigger new CI.

## Commit #247 — test clipboard FileList and items-only File paste routing

- **SHA:** [e69bbd239f64527ab5ee4705614196457048d2c9](https://github.com/silicon-valley-mafia/TDrive/commit/e69bbd239f64527ab5ee4705614196457048d2c9)
- **Message:** U3: cover clipboard File and item-only pastes
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:37:08 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Extends the clipboardPaste test helper to accept a real FileList-equivalent files array and a separate items array of file-kind items with getAsFile. Adds one test where ClipboardEvent.clipboardData.files contains an image File and the file list receives the paste; the browser-file stage/capture path must receive that File. Adds a second case with an empty files array but one file-kind item in items, verifying the items fallback imports that File as well. Both cases assert neither URL import nor data-URI import was selected.
- **Root cause / motivation:** Owner ruling C-U3-7 explicitly requires Ctrl/Cmd+V file pastes to use the same review/immediate path as drag. FileList-only tests do not cover WebViews that expose file-kind clipboard items with an empty files collection.
- **Status:** **Test-only coverage added; exact-head CI result still needs inspection.**
- **Classification:** Regression tests; clipboard browser intake; WebView compatibility.
- **Pros:** Covers both standard clipboard file representations and verifies they reach the shared File importer rather than URL/data URI branches.
- **Cons / risks:** Synthetic ClipboardEvent does not demonstrate every OS/WebView exposes these formats; native paste behavior on supported platforms remains a manual check. These tests assert the shared staging/capture path but not the persisted review-vs-immediate setting by themselves.
- **Tests / validation:** [skip ci] marker is absent in the commit subject, making this the fourth code commit in the batch since #241 and the intended CI trigger. No exact-head workflow result is recorded in this commit.
- **Follow-up:** Inspect the CI run triggered by #247 and continue with #248. Do not mark C-U3-7 complete until test, CI, source-ownership and manual platform requirements are satisfied.


## Commit #248 — record editable-target CI handover

- **SHA:** [eafa8e79da50dcdd015d049cdba2e83aee8e9f63](https://github.com/silicon-valley-mafia/TDrive/commit/eafa8e79da50dcdd015d049cdba2e83aee8e9f63)
- **Message:** U3: record editable target CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:42:24 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Replaces the earlier “next step” note with a concrete checkpoint for code head #247. Records that run 48349029697 is terminal with frontend, Browser, race, bindings, Android, static/vulnerability and Windows Wails successful, while Linux Wails, Darwin, iOS, WebKit and optional Windows Store were cancelled before completion. Records run 48351341134 triggered on exact #247 SHA e69bbd2; at this poll Android, generated bindings and static/vulnerability were successful, while frontend, Browser, targeted race, Linux and Windows were active and Darwin/iOS/WebKit queued.
- **Root cause / motivation:** Preserve the exact CI handover after the clipboard FileList/items-only tests became code commit 4/4, without changing application code.
- **Status:** **Documentation only.** The log's later #253 entry advances run 48351341134 to frontend and Browser success; race/Linux/Windows remain pending there. Apple/WebKit were still queued at that later poll.
- **Classification:** CI handover; process documentation.
- **Pros:** Clearly ties run 48351341134 to #247 and distinguishes active/queued from completed jobs.
- **Cons / risks:** The entry does not itself prove the eventual terminal result for all jobs; a direct Actions lookup for the historical run is unavailable in this audit, so later state is attributed to repository logs.
- **Tests / validation:** [skip ci]. No product tests changed. CI evidence is the source AGENT-LOG, not an independently retrieved workflow run.
- **Follow-up:** #249–#250 refine invalid contenteditable value inheritance; #255 triggers run 48353346344 on the case-insensitive keyword test head.

## Commit #249 — add invalid contenteditable inheritance regression

- **SHA:** [acc16905d4def200040076eefde60ac8e342f3a2](https://github.com/silicon-valley-mafia/TDrive/commit/acc16905d4def200040076eefde60ac8e342f3a2)
- **Message:** U3: test inherited contenteditable values [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:43:15 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a DOM regression with an invalid contenteditable value nested below a false ancestor, where File import must be allowed, and another invalid value nested below a true editing host, where File import must remain blocked. The test verifies that only the allowed File is captured/imported.
- **Root cause / motivation:** The #245 implementation treated any explicit value other than false as editable. HTML's enumerated contenteditable attribute instead makes invalid values inherit the nearest ancestor's valid state; invalid values are not automatically editing hosts.
- **Status:** **Test-first regression.** The editable-host case exposes the broad “anything except false” predicate and is intended to fail before #250.
- **Classification:** Regression test; HTML attribute inheritance semantics; stale drag-state File-drop boundary.
- **Pros:** Pins both sides of inheritance: invalid under false is non-editable, invalid under true remains editable. Also tests actual File-import capture rather than only event cancellation.
- **Cons / risks:** This commit covers true/false ancestors only; root default and plaintext-only inheritance follow in #252. No case-insensitive keyword coverage yet.
- **Tests / validation:** [skip ci], code commit 1/4 in the next editable-state batch after run 48351341134. No local Vitest result claimed.
- **Follow-up:** #250 changes production lookup to walk ancestors until the nearest valid enumerated keyword; #251 records the batch and current CI state.

## Commit #250 — resolve invalid contenteditable values through nearest valid ancestor

- **SHA:** [c75224545b0183a370e824fc094168244dfaef63](https://github.com/silicon-valley-mafia/TDrive/commit/c75224545b0183a370e824fc094168244dfaef63)
- **Message:** U3: inherit invalid contenteditable values [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:43:47 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Rewrites isEditableSurface to walk from the target element up through parentElement ancestors. It skips elements without the attribute and ignores invalid values; the first valid enumerated value determines state: false returns non-editable, while empty, true and plaintext-only return editable. If no valid ancestor is found, the default is non-editable. Input, textarea and select exclusion remains.
- **Root cause / motivation:** Implements the HTML inheritance contract exposed by #249. The prior nearest-[contenteditable] test incorrectly treated an invalid keyword as editable and stopped instead of inheriting.
- **Status:** **Production fix implemented; batch-level validation pending.** The code change is directly covered by #249, with broader inheritance cases added in #252.
- **Classification:** Bug fix; DOM semantic correctness; external File drop/paste filtering.
- **Pros:** Correctly handles nested false islands, invalid values, editable true/plaintext-only ancestors and the non-editable default; avoids relying on CSS selector equality.
- **Cons / risks:** The loop is specific to Element ancestry; Shadow DOM composed ancestry is not covered. Existing tests are synthetic DOM and do not replace actual browser/WebView validation.
- **Tests / validation:** [skip ci], code commit 2/4. No exact-head CI triggered for this commit; #255 is the fourth code commit and triggers the batch run.
- **Follow-up:** #252 covers invalid root and inherited plaintext-only cases; #254 checks ASCII case-insensitive keywords; #255 records run 48353346344.

## Commit #251 — record contenteditable inheritance fix and CI state

- **SHA:** [b5d69969f3100be07fb81ee3f83bab4808d68a1a](https://github.com/silicon-valley-mafia/TDrive/commit/b5d69969f3100be07fb81ee3f83bab4808d68a1a)
- **Message:** U3: record contenteditable inheritance fix [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:44:34 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the #249 test-first regression and #250 ancestor-walk implementation. States code batch 2/4 after CI run 48351341134. It also records run 48349029697 terminal state and the latest poll of 48351341134.
- **Root cause / motivation:** Keep validation claims tied to the SHA actually tested and update the rolling CI cadence before adding more code/tests.
- **Status:** **Documentation only.** At the recorded poll, run 48351341134 had no reported failures; frontend, Go tests/vet, Browser, Android, bindings and static/vulnerability were successful, while targeted race and Linux/Windows Wails remained active and Darwin/iOS/WebKit queued.
- **Classification:** CI evidence; batch process state.
- **Pros:** Explicitly records code commit count and separates completed checks from active/queued checks. It does not mislabel the earlier cancelled Linux/Apple lanes in 48349029697 as passes.
- **Cons / risks:** The evidence is a point-in-time poll, not final status for the batch. Apple/WebKit were not yet verified.
- **Tests / validation:** [skip ci], log-only. No product tests changed.
- **Follow-up:** #252 adds the invalid-root/plaintext-only inheritance matrix; #254 supplies the final case-insensitive keyword test; #255 triggers CI on that exact head.

## Commit #252 — test invalid-value default and plaintext-only inheritance

- **SHA:** [f51bfc6036ef9193941da7377d2192428441c673](https://github.com/silicon-valley-mafia/TDrive/commit/f51bfc6036ef9193941da7377d2192428441c673)
- **Message:** U3: cover default and plaintext contenteditable inheritance [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:45:09 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a File-drop regression for an invalid contenteditable keyword at the root; since there is no valid editable ancestor, the default non-editable state permits import. Adds another invalid keyword below a plaintext-only editing host; inherited editable state must block import. The test checks the capture stage is called only for the allowed root case.
- **Root cause / motivation:** Complete the valid/invalid ancestor matrix around the #250 nearest-valid-state walk, including the default state when no valid ancestor exists and inheritance from plaintext-only.
- **Status:** **Regression coverage added; implementation already present in #250.**
- **Classification:** DOM semantics regression test; File drop eligibility.
- **Pros:** Tests both default and inherited editable semantics in one focused case.
- **Cons / risks:** Only checks capture call count for the blocked case; browser-native event delivery and WebView implementations still require platform verification.
- **Tests / validation:** [skip ci], code commit 3/4. No local test output claimed.
- **Follow-up:** #253 records the batch status; #254 adds uppercase keyword cases as commit 4/4.

## Commit #253 — record inheritance test coverage and CI progress

- **SHA:** [91487eb6eb727540382956088ef1a5955e4e6c7a](https://github.com/silicon-valley-mafia/TDrive/commit/91487eb6eb727540382956088ef1a5955e4e6c7a)
- **Message:** U3: record editable value inheritance coverage [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:45:57 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #249–#252 as code commits 1–3/4: invalid values inherit true/false, the production loop resolves nearest valid enumerated state, and tests cover root default and plaintext-only inheritance. It records run 48351341134 on #247 as having frontend typecheck/lint/coverage/build/Go tests/vet and Browser contracts successful, plus Android, bindings and static/vulnerability successful. Targeted race remained active, Linux Wails was in AppImage packaging/smoke test, Windows Wails was installing Wails, and Darwin/iOS/WebKit remained queued.
- **Root cause / motivation:** Keep the F-CI cadence and validation state current before the final code commit.
- **Status:** **Documentation only.** It gives a later, stronger poll for run 48351341134, but still not a fully terminal cross-platform result.
- **Classification:** CI evidence; review handover.
- **Pros:** Pins the run to the exact #247 SHA and lists the exact successful versus active/queued lanes.
- **Cons / risks:** No final race/Linux/Windows/Apple/WebKit outcome is present in this entry; queued platforms are not passes.
- **Tests / validation:** [skip ci]. No application code or test changes.
- **Follow-up:** #254 is the intended fourth code commit and triggers run 48353346344; #255 records that trigger.

## Commit #254 — cover case-insensitive contenteditable keywords

- **SHA:** [8a8b565517bec062c1a0ba7d657b0b935c317da3](https://github.com/silicon-valley-mafia/TDrive/commit/8a8b565517bec062c1a0ba7d657b0b935c317da3)
- **Message:** U3: test case-insensitive contenteditable keywords
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:46:36 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a regression with uppercase contenteditable="TRUE" and contenteditable="PLAINTEXT-ONLY". With stale dragState present, File drops on both editor surfaces must not call the File capture stage or importer.
- **Root cause / motivation:** HTML enumerated contenteditable keywords are ASCII case-insensitive. The test prevents the nearest-state parser from regressing to a case-sensitive comparison.
- **Status:** **Test coverage added; implementation uses toLowerCase() in #250.**
- **Classification:** DOM standards regression test; editor boundary.
- **Pros:** Protects case-insensitive parsing for the two valid editable keywords and verifies import is blocked.
- **Cons / risks:** The test covers uppercase forms but not every mixed-case permutation; ASCII keyword normalization is nevertheless exercised.
- **Tests / validation:** This is code commit 4/4 in the batch and intentionally omits [skip ci] to trigger one workflow on the exact head. No local Vitest result claimed.
- **Follow-up:** #255 records run 48353346344 on this SHA; inspect its jobs before treating the inheritance batch as validated.

## Commit #255 — record exact-head CI trigger for contenteditable inheritance batch

- **SHA:** [3c52ed2b55aa85ee0cee4bf2bbab878e8f5642a9](https://github.com/silicon-valley-mafia/TDrive/commit/3c52ed2b55aa85ee0cee4bf2bbab878e8f5642a9)
- **Message:** U3: record editable inheritance CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:47:27 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a clean branch head and passing git diff --check before #254, the code 4/4 counter, and CI run 48353346344 triggered on exact SHA 8a8b565. It also records that run 48351341134 on #247 had frontend and Browser success plus Android/bindings/static success, with targeted race, Linux and Windows still active and Darwin/iOS/WebKit queued.
- **Root cause / motivation:** Hand over the new exact-head workflow and preserve the separation between the #247 CI evidence and the new #254 batch.
- **Status:** **Documentation only.** Run 48353346344 was triggered on #254; this entry does not contain any job completion results. P6-12 remains C pending the latest exact-head validation.
- **Classification:** CI handover; process log.
- **Pros:** Names exact run ID and exact SHA, and does not claim the just-triggered run passed.
- **Cons / risks:** No job results for 48353346344 are present here; U3 and P6-12 cannot be called complete on this evidence alone.
- **Tests / validation:** [skip ci]. No product tests changed in this commit.
- **Follow-up:** Inspect run 48353346344 and any subsequent source log updates; then continue U3 bug hunt before moving to F1. Apple/WebKit remain unverified until separately demonstrated.


## Commit #256 — test external drops bubbling from stale folder-row drag state

- **SHA:** [dcd4cac2c98d1d5cadf8958daf8ecb9ac46def2c](https://github.com/silicon-valley-mafia/TDrive/commit/dcd4cac2c98d1d5cadf8958daf8ecb9ac46def2c)
- **Message:** U3: test external drops bypass stale folder moves [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:50:27 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Adds a payload-aware DOM drag helper. Updates internal folder-move tests to send the text/plain tdrive-move sentinel explicitly. Adds a regression where an external File plus non-sentinel text/plain preview URL is dropped on a folder row while stale state.dragState exists; the file-list handler must not prevent the event, call canDropOnFolder/performDropMove, or stop the event from bubbling to the window importer.
- **Root cause / motivation:** File-list folder drop handler claimed any event when stale dragState existed, so it could consume external drops before the shared window-level browser importer.
- **Status:** **Test-first regression.** Existing production code still fails until #259 adds a sentinel check.
- **Classification:** Regression test; drag-and-drop event propagation; stale internal state.
- **Pros:** Tests the real conflict between stale app state and external browser payload; explicitly checks window bubbling.
- **Cons / risks:** Initial case covers File + preview text on drop; external URI-list/plain-URL dragover and private marker follow in #262–#264.
- **Tests / validation:** [skip ci], code commit 1/4 after run 48353346344. No local DOM test run claimed.
- **Follow-up:** #259 guards the drop handler; later tests harden dragover and require an explicit private MIME marker.

## Commit #257 — reviewer flags recurring upstream AppImage apt-index failure

- **SHA:** [bad0906596f39cc7393a7c9e37ca3b5278cb30cb](https://github.com/silicon-valley-mafia/TDrive/commit/bad0906596f39cc7393a7c9e37ca3b5278cb30cb)
- **Message:** review: recurring AppImage smoke apt 404 - ask for retry hardening [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 16:50:54 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds a reviewer note that run 48351341134 had green frontend, Browser, race, binding, static and Android/Windows checks, but Linux AppImage smoke failed during Docker apt install because security.ubuntu.com returned 404 for pinned Ubuntu package versions (libdbus-1-3, dbus, dbus-x11). The AppImage itself built. Reviewer proposes bounded apt retries/fresh index and asks this to be a small environment-hardening change if the smoke Dockerfile belongs in this PR; also notes superseded runs cancelled to free Mac capacity.
- **Root cause / motivation:** Repeated external package mirror 404s caused avoidable red CI runs and reviewer overhead.
- **Status:** **Review/process note only; no CI config or product changes.** #258 verifies .github/appimage-smoke.Dockerfile is identical to master and keeps it out of this feature PR pending owner decision.
- **Classification:** Reviewer feedback; CI infrastructure/environment issue; scope-control note.
- **Pros:** Gives reproducible failure context and a concrete mitigation suggestion while distinguishing a successful AppImage build from the failed smoke container setup.
- **Cons / risks:** The suggested Dockerfile change may be out of scope because the file is upstream-identical; package mirror availability remains an external CI dependency.
- **Tests / validation:** [skip ci]. No tests changed. The CI evidence is stated in the reviewer note.
- **Follow-up:** #258 compares the smoke Dockerfile blob with master and records the owner-scope question; no change should be inferred from the proposed snippet.

## Commit #258 — record stale folder-drop defect and upstream-owned smoke issue

- **SHA:** [a52e3f1f7ae25144212573f941c6717e8c1b6c2f](https://github.com/silicon-valley-mafia/TDrive/commit/a52e3f1f7ae25144212573f941c6717e8c1b6c2f)
- **Message:** U3: record stale folder drop and upstream smoke scope [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:53:47 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the 16:55 UTC reviewer note and verifies .github/appimage-smoke.Dockerfile is byte-identical to master at base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24 (blob b2a2c213...). No unrelated infrastructure change is introduced. Records run 48351341134 on #247 with frontend/Go, Browser, race, Android, bindings, static and Windows successful; Linux AppImage smoke failed only due external apt 404; Darwin/iOS/WebKit queued. Also records run 48353346344 on #254 with bindings and Android successful, other core lanes active, Apple/WebKit queued, and no failures at that poll.
- **Root cause / motivation:** Preserve new reviewer feedback and document the U3 folder-row stale-drag issue without expanding scope into inherited CI infrastructure.
- **Status:** **Documentation only.** Starts a new 4-code-commit folder-row batch with #256.
- **Classification:** CI evidence; reviewer handover; defect-tracking note.
- **Pros:** Separates external CI infrastructure failure from product defects and keeps platform-queued states explicit.
- **Cons / risks:** #533 run status was only a point-in-time poll; not all jobs had finished. The AppImage issue remains unresolved upstream.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #259 guards folder drops; #262 adds URI-list/plain-URL and internal marker coverage; do not fold AppImage Dockerfile changes into PR without owner approval.

## Commit #259 — require the internal row-move sentinel for folder drops

- **SHA:** [1d42cf6350cc2b755c367640a5ad7119a6476b6c](https://github.com/silicon-valley-mafia/TDrive/commit/1d42cf6350cc2b755c367640a5ad7119a6476b6c)
- **Message:** U3: require row-move sentinel for folder drops [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:55:11 UTC
- **Files:** frontend/src/modules/file-list.ts only.
- **Code changes:** handleListDrop now returns unless dataTransfer.getData('text/plain') equals 'tdrive-move' and state.dragState is present. Adds a comment explaining that stale row selection must not consume external browser File/URL drops. Internal test fixtures are updated by #256 to carry the sentinel.
- **Root cause / motivation:** Fixes the test-first bug in #256. Stale app drag state is not enough to claim that an incoming drop is an internal folder move.
- **Status:** **Initial production guard implemented.** Later #264 strengthens it with a private MIME marker and validates that marker's value.
- **Classification:** Bug fix; drag/drop source discrimination; stale state safety.
- **Pros:** Prevents most ordinary external drops from being treated as internal moves and leaves their event available to bubble.
- **Cons / risks:** The public text/plain sentinel is not strong proof of app origin; an external payload could coincidentally contain the same text. Dragover was not yet guarded by this change.
- **Tests / validation:** [skip ci], code commit 2/4. #256 adds the failing external drop test; no local test output claimed.
- **Follow-up:** #262 expands dragover/drop cases and adds private marker expectations; #264 implements the marker.

## Commit #260 — record first folder-row sentinel guard and environment scope

- **SHA:** [d8dc89f120d3d55500e7a96e3481a3ca1e041092](https://github.com/silicon-valley-mafia/TDrive/commit/d8dc89f120d3d55500e7a96e3481a3ca1e041092)
- **Message:** U3: record folder-row sentinel fix and AppImage scope [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:55:49 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #256 as the external File folder-row bubbling regression and #259 as the text/plain sentinel guard. Confirms the AppImage smoke Dockerfile is byte-identical to master and no CI infrastructure change was made. Records #254 run 48353346344 with frontend, Browser, race, bindings, Android, static/vulnerability and Windows successful, Linux package/smoke and Windows package active at that poll, and Apple jobs queued.
- **Root cause / motivation:** Update the test/fix handover and CI snapshot before continuing the batch.
- **Status:** **Documentation only.**
- **Classification:** CI handover; implementation log; scope management.
- **Pros:** Clearly distinguishes exact completed checks from active/queued lanes and records the no-change decision on upstream-owned smoke infrastructure.
- **Cons / risks:** Run 48353346344 was not yet terminal at this commit's poll; no full cross-platform completion claim is justified here.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #261 refreshes the rolling batch note; #262 adds URI-list/plain-URL and private marker assertions.

## Commit #261 — record row-move sentinel continuation and next test scope

- **SHA:** [b63150cf7a3659d4de9a96dcf9976d5d94411f53](https://github.com/silicon-valley-mafia/TDrive/commit/b63150cf7a3659d4de9a96dcf9976d5d94411f53)
- **Message:** U3: record private row-drag marker continuation [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 16:59:06 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a clean head at #259, the 2/4 code-commit batch state, and the next step to add URI-list/plain-URL folder-row bubbling plus dragover coverage. Repeats the exact CI state for run 48353346344 and the upstream-identical AppImage Dockerfile decision.
- **Root cause / motivation:** Maintain the four-code-commit cadence and preserve the remaining regression scope.
- **Status:** **Documentation only.** Run 48353346344 is recorded as frontend, Browser, race, bindings, Android, static and vulnerability green; Linux and Windows jobs active; Apple/WebKit queued.
- **Classification:** Process handover; CI evidence.
- **Pros:** Keeps code batch count and next test explicit.
- **Cons / risks:** Does not add the missing URI-list-only folder drop or dragover checks itself; Apple/WebKit remain unverified.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #262 adds broad external payload tests and private marker fixtures; #263 records the resulting batch status.

## Commit #262 — test that only private-marked internal drags claim folder rows

- **SHA:** [9fb06efb13ecc04cc1333b12f950057c33b4cf6b](https://github.com/silicon-valley-mafia/TDrive/commit/9fb06efb13ecc04cc1333b12f950057c33b4cf6b)
- **Message:** U3: require private marker for internal folder drags [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:03:19 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Extends the drag helper to accept a DataTransfer-like object. Adds external dragover cases for Files, text/uri-list and plain URL; none may call folder permission/highlight logic with stale dragState. Adds URI-list and plain-URL folder-drop bubbling checks. Updates all positive internal dragover/drop fixtures to carry application/x-tdrive-row-move plus text/plain: tdrive-move, and asserts dragstart writes both formats.
- **Root cause / motivation:** The #259 text/plain-only check was insufficient as an origin discriminator, and external dragovers could still be claimed/highlighted before drop.
- **Status:** **Test-first coverage.** The private marker is expected by positive tests but production only gains it in #264.
- **Classification:** Regression tests; DnD source authentication; event routing.
- **Pros:** Covers File, URI-list and plain-URL external payloads on both hover and drop; asserts the internal drag-start contract.
- **Cons / risks:** A synthetic DataTransfer does not establish native behavior of every browser/WebView; marker interoperability needs platform testing.
- **Tests / validation:** [skip ci], code commit 3/4. No local test output claimed.
- **Follow-up:** #264 implements the private marker and its checks; #263 records the CI snapshot and batch position.

## Commit #263 — record folder-drag marker CI handover

- **SHA:** [df4030a98717dab2179ab53fd41edb91af18723b](https://github.com/silicon-valley-mafia/TDrive/commit/df4030a98717dab2179ab53fd41edb91af18723b)
- **Message:** U3: record folder drag marker CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:05:33 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #256, #259 and #262 as the 3/4 code batch: external File-folder drop regression, text/plain sentinel guard, and broader external File/URI-list/plain-URL dragover/drop tests with private marker expectations. Records run 48353346344 as terminal for core lanes: frontend, Browser contracts, targeted race, generated bindings, static/vulnerability, Android, Linux Wails/AppImage and Windows Wails all successful; iOS, Darwin and WebKit remained queued, not passed. It notes the previous #247 run's Linux smoke failure was external apt 404 and the newer Linux run passed.
- **Root cause / motivation:** Capture CI outcome and prepare the final code change without exceeding the owner-imposed four-code-commit cadence.
- **Status:** **Documentation only.** Core Windows/Linux and test lanes green at the cited run; Apple/WebKit still queued.
- **Classification:** CI evidence; process handover.
- **Pros:** Explicit terminal status for core checks and distinguishes still-queued platforms.
- **Cons / risks:** Apple/WebKit jobs are not proven; CI is not the same as real native OS/WebView verification.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #264 is the final 4/4 code commit and should trigger run 48357535634 on its exact SHA.

## Commit #264 — add a private MIME marker for internal row moves

- **SHA:** [d5dd6782de557e45185789ae9e938522fe29294d](https://github.com/silicon-valley-mafia/TDrive/commit/d5dd6782de557e45185789ae9e938522fe29294d)
- **Message:** U3: mark internal row drags with a private MIME type
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:06:36 UTC
- **Files:** frontend/src/modules/file-list.ts only.
- **Code changes:** Adds INTERNAL_ROW_DRAG_TYPE application/x-tdrive-row-move, marker value 1, and text sentinel tdrive-move. Row dragstart now writes both the existing text/plain sentinel and the private MIME marker. hasInternalRowDragMarker checks the DataTransfer type list case-insensitively. List dragover now requires state.dragState and the private type; list drop requires state.dragState plus both the private marker value and text sentinel. Drop-overlay continues to rely on the existing text/plain sentinel.
- **Root cause / motivation:** Resolves two problems: external dragovers were still claiming folder targets, and text/plain alone could be spoofed/coincidentally match. A private type/value pair better distinguishes TDrive row moves.
- **Status:** **Production fix implemented.** First exact-head CI later exposed a fixture typing issue in #266, which is a test-only TypeScript correction.
- **Classification:** Bug fix; DnD source discrimination; internal marker protocol.
- **Pros:** Checks both drag type and payload value; preserves compatibility with drop-overlay's plain-text sentinel; external browser payloads no longer win solely because app dragState is stale.
- **Cons / risks:** Custom MIME transfer formats may be filtered or transformed by some native browser/WebView/OS drag bridges; confirm actual dragstart/drop delivery on supported platforms. The helper's Array.from(types) assumes a readable DataTransfer types collection.
- **Tests / validation:** Code commit 4/4, intentionally omits [skip ci], triggering run 48357535634 on the exact SHA. #262 contains the positive and negative DOM regressions. No local test result claimed.
- **Follow-up:** #265 records initial workflow status; #266 fixes TypeScript inference in the new test fixtures; verify CI on the corrected head.

## Commit #265 — record private row-marker CI trigger

- **SHA:** [3e99ec5ab05aa1a15b3212d95e4a4dddb546a347](https://github.com/silicon-valley-mafia/TDrive/commit/3e99ec5ab05aa1a15b3212d95e4a4dddb546a347)
- **Message:** U3: record private row-drag marker CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:07:42 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records run 48357535634 triggered on exact SHA d5dd678 after the 4/4 code commit. Initial poll had frontend, Browser, race, bindings, static, Android, Linux and Windows active; Darwin/iOS/WebKit queued. It records run 48353346344 on #254 core lanes green (including Linux/Windows), Apple/WebKit queued.
- **Root cause / motivation:** Preserve the workflow trigger and distinguish the previous complete core run from the newly started marker-validation run.
- **Status:** **Documentation only.** This is a point-in-time poll, not a passing result for run 48357535634.
- **Classification:** CI handover; process log.
- **Pros:** Records exact run and commit association.
- **Cons / risks:** No terminal results are in this entry; a following compile/type failure is described by #266.
- **Tests / validation:** [skip ci]. No test or product code changed.
- **Follow-up:** #266 corrects the TypeScript fixture shape after the run found a compile-time inference issue; inspect the subsequent CI run before treating the batch as green.

## Commit #266 — give mixed drag payload fixtures explicit TypeScript types

- **SHA:** [2efb0d85c3118d899a2b016d5d1566a874521207](https://github.com/silicon-valley-mafia/TDrive/commit/2efb0d85c3118d899a2b016d5d1566a874521207)
- **Message:** U3: type external drag payload test fixtures [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:10:01 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Adds the explicit fixture type { types: string[]; values: Record<string, string> }[] to the two mixed payload arrays used by external dragover and drop tests. No behavior or production code changes.
- **Root cause / motivation:** The exact-head CI run on #264 inferred optional undefined properties for missing DataTransfer formats in heterogeneous object literals; this caused a TypeScript error. Explicit fixture typing keeps absent MIME payload values represented by an empty record.
- **Status:** **Test-only compile correction.** It does not modify the drag/drop marker implementation.
- **Classification:** TypeScript test-fixture fix; CI correction.
- **Pros:** Narrows fixture shape to the intended data contract and avoids widened optional properties.
- **Cons / risks:** This fixes compile-time inference only; it does not demonstrate the full exact-head test/CI suite passed after the change.
- **Tests / validation:** [skip ci], beginning of the next code batch after #264's CI trigger. The commit message records the first run finding; no independent local test execution claimed.
- **Follow-up:** Inspect the post-#266 CI record in later commits; ensure the original marker tests, dragover bubbling and drop bubbling all pass.


## Commit #267 — record TypeScript fixture correction and first marker-run failure

- **SHA:** [4df822fafadb1472329039a08fe3bdbdb6a9a13d](https://github.com/silicon-valley-mafia/TDrive/commit/4df822fafadb1472329039a08fe3bdbdb6a9a13d)
- **Message:** U3: record frontend fixture typecheck correction [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:11:02 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that run 48357535634 on #264 failed only at frontend Typecheck with TS2345 in the new mixed payload arrays (lines 240 and 662); bindings passed and other core jobs were still active at the poll. It records #266 as a type-only correction and starts a new 1/4 code batch.
- **Root cause / motivation:** The CI trigger on the private marker implementation exposed widened optional undefined properties in the newly added test fixture arrays.
- **Status:** **Documentation only.** The TypeScript failure is pinned to #264; #266 fixes the two arrays from the preceding batch. No application code changed here.
- **Classification:** CI failure handover; test-fixture correction tracking.
- **Pros:** Identifies the failure as a test typecheck issue rather than a production regression and records exact source lines.
- **Cons / risks:** The run was still partly in progress in this entry; final core results are captured later in #270.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #268 adds negative marker tests; #269 extends sentinel-only hover and File-only external drop coverage; #271 is the next exact-head trigger after the four code commits.

## Commit #268 — reject incomplete or forged private row-drag markers

- **SHA:** [bb64ffe07a5fc1c5434ca620248addd775b28df1](https://github.com/silicon-valley-mafia/TDrive/commit/bb64ffe07a5fc1c5434ca620248addd775b28df1)
- **Message:** U3: reject incomplete private row-drag markers [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:11:42 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Adds folder-drop cases for (1) private MIME marker only, (2) text/plain tdrive-move sentinel only, and (3) both types but with a forged private marker value. Each must remain unprevented and bubble to the window, without folder permission or move calls.
- **Root cause / motivation:** Ensures the new private MIME marker and existing text sentinel are jointly required; neither one alone nor a forged marker value should claim an internal move.
- **Status:** **Regression tests added.** The production predicate in #264 already requires both, but there is no new implementation in this commit.
- **Classification:** Negative security/robustness tests; internal drag marker validation.
- **Pros:** Tests the incomplete marker combinations explicitly and checks event bubbling, not just the move callback.
- **Cons / risks:** These are synthetic DataTransfer tests; native bridge filtering remains a manual platform concern.
- **Tests / validation:** [skip ci], code commit 2/4 in the correction batch after #264's run. No local test output claimed.
- **Follow-up:** #269 expands dragover and File-only drop payloads; #271 updates the drop-overlay internal-move fixture to satisfy both markers.

## Commit #269 — cover sentinel-only hover and File-only folder drops

- **SHA:** [ad4129ae0fc178f4a9c13b39e5858925c1c36a69](https://github.com/silicon-valley-mafia/TDrive/commit/ad4129ae0fc178f4a9c13b39e5858925c1c36a69)
- **Message:** U3: cover sentinel-only hover and File-only folder drops [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:13:16 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Adds a text/plain-only tdrive-move dragover payload to the external hover matrix; it must not highlight or invoke folder permission checks without the private MIME marker. Expands external folder drop tests to include a Files-only payload with no text/plain metadata, alongside Files plus preview URL metadata; both must bubble to the browser importer.
- **Root cause / motivation:** Covers two edge cases in the row-move discrimination contract: a plain-text sentinel cannot prove internal origin, and native File payloads may contain no text/plain field at all.
- **Status:** **Regression coverage added.** No production code changed.
- **Classification:** Drag event boundary tests; external File intake.
- **Pros:** Prevents overfitting to a specific browser DataTransfer shape; covers sentinel-only and Files-only cases.
- **Cons / risks:** File event behavior still requires native OS/WebView smoke tests; the test helper represents synthetic payloads.
- **Tests / validation:** [skip ci], code commit 3/4. No local test result claimed.
- **Follow-up:** #271 updates the remaining drop-overlay internal row-move fixture and triggers CI as code commit 4/4.

## Commit #270 — record private marker correction batch and CI state

- **SHA:** [ba4bc7bde16737391a01d51e17f2b29378d67f81](https://github.com/silicon-valley-mafia/TDrive/commit/ba4bc7bde16737391a01d51e17f2b29378d67f81)
- **Message:** U3: record private marker test batch correction [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:14:25 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #266 as the TS2345 fix and #268/#269 as new marker negative/edge-case tests, with code count 3/4. Records run 48357535634 on #264 as frontend Typecheck-only failure; generated bindings, static/vulnerability, race and Android succeeded; Browser, Linux and Windows were active; Apple jobs queued.
- **Root cause / motivation:** Track the correction batch and identify the required final fixture update before the next CI trigger.
- **Status:** **Documentation only.**
- **Classification:** CI handover; regression inventory; batch tracking.
- **Pros:** Preserves the precise failure category and the distinction between passed, active and queued lanes.
- **Cons / risks:** The run is not yet fully terminal in this point-in-time note; later #272 records the terminal core status.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #271 updates drop-overlay tests to carry both private marker and text sentinel; #272 records the next exact-head run.

## Commit #271 — preserve the internal row-move marker in drop-overlay tests

- **SHA:** [4a9559dcdfe92a1e6089d0dfd7020b086c362b8a](https://github.com/silicon-valley-mafia/TDrive/commit/4a9559dcdfe92a1e6089d0dfd7020b086c362b8a)
- **Message:** U3: preserve row-move sentinel through drop overlay
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:18:15 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Updates the internal row-move dragover and drop fixtures to include both text/plain: tdrive-move and application/x-tdrive-row-move: 1. This keeps the overlay-level tests aligned with the new row-drag protocol.
- **Root cause / motivation:** #264 requires the private marker in the file-list handlers, but the existing drop-overlay internal-move test fixture only carried the old text/plain sentinel. The new fixture shape represents the complete internal drag payload.
- **Status:** **Test-only compatibility correction.** It completes code commit 4/4 after #266/#268/#269 and triggers run 48359974356 on this exact SHA.
- **Classification:** Regression-fixture update; cross-module drag protocol alignment.
- **Pros:** Keeps the overlay from mistakenly treating internal row drags as browser imports and aligns the test contract across file-list and drop-overlay.
- **Cons / risks:** This only updates the synthetic fixture; actual platform DataTransfer behavior with custom MIME types still needs manual testing.
- **Tests / validation:** No [skip ci] marker; exact-head run 48359974356 was triggered. Its later terminal result appears in #273/#275, where frontend Typecheck failed due to two other untyped arrays.
- **Follow-up:** #272 records initial run; #273 reports the failure; #274 fixes the remaining fixture arrays.

## Commit #272 — record exact-head private marker CI handover

- **SHA:** [f8512f4ff330f98240644cc81f2028493b7e48df](https://github.com/silicon-valley-mafia/TDrive/commit/f8512f4ff330f98240644cc81f2028493b7e48df)
- **Message:** U3: record exact-head private marker CI handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 17:19:01 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the corrected batch as #266, #268, #269 and #271, with run 48359974356 triggered on exact #271 SHA. Initial poll showed frontend, Browser, race, Linux, Windows, Android, bindings and static checks running, with iOS/Darwin/WebKit queued.
- **Root cause / motivation:** Maintain a clean exact-head CI handover for the private MIME marker correction.
- **Status:** **Documentation only.** The initial no-failure poll was not terminal and is superseded by the reviewer finding in #273.
- **Classification:** CI handover; process record.
- **Pros:** Pins the run to exact SHA and states clearly that the job set is newly started.
- **Cons / risks:** Initial poll could not establish final status; #273 later corrects that snapshot.
- **Tests / validation:** [skip ci]. No product code or tests changed.
- **Follow-up:** #273 records the typecheck failure; #274 applies the fix; #275 records the corrected state and next work item.

## Commit #273 — reviewer reports second TS2345 failure in mixed drag fixtures

- **SHA:** [18398bed4a18ff9787383a10b34709122688bb2e](https://github.com/silicon-valley-mafia/TDrive/commit/18398bed4a18ff9787383a10b34709122688bb2e)
- **Message:** review: CI red on 4a9559d - TS2345 in new drag fixtures (lines 644/693) [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 17:45:02 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Adds reviewer feedback that run 48359974356 on #271 failed frontend Typecheck with TS2345 at file-list.desktop.dom.test.ts lines 644 and 693. Both remaining mixed payload arrays widened absent values to optional undefined, incompatible with Record<string,string>. Reviewer notes other jobs in that run were green, including Linux AppImage, and asks to annotate all remaining arrays consistently before pushing.
- **Root cause / motivation:** The previous TS fix #266 covered the two arrays present in the earlier diff but missed two arrays introduced in #268/#269.
- **Status:** **Review note only; #274 applies the exact test-only fix.**
- **Classification:** Reviewer CI feedback; TypeScript test fixture compile defect.
- **Pros:** Identifies precise lines, diagnostic, and the repeated inference cause; it distinguishes the frontend failure from the successful Linux AppImage lane.
- **Cons / risks:** The failure demonstrates that the #266 correction was incomplete; repeated compile errors wasted another workflow cycle.
- **Tests / validation:** [skip ci]. The recorded CI result is run 48359974356: frontend Typecheck failed; other jobs green, per reviewer note.
- **Follow-up:** #274 annotates the two remaining arrays; #275 records the new status. Search all mixed fixture arrays to avoid a third occurrence.

## Commit #274 — type the remaining external folder-drop test payload arrays

- **SHA:** [3f87463c241fa5d6caa17d906cfb7a305d610f78](https://github.com/silicon-valley-mafia/TDrive/commit/3f87463c241fa5d6caa17d906cfb7a305d610f78)
- **Message:** U3: type external folder-drop test payloads [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:02:52 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Adds the explicit { types: string[]; values: Record<string, string> }[] type annotation to the remaining two mixed payload arrays: the external File drop test and incomplete private marker test.
- **Root cause / motivation:** Resolves the exact TS2345 errors from #273. Empty/missing values records must be typed consistently rather than inferred as object unions with optional undefined fields.
- **Status:** **Test-only typecheck correction.** Production DnD code is unchanged.
- **Classification:** TypeScript fixture fix; CI repair.
- **Pros:** Fixes both reported locations and makes payload representation consistent with the other typed fixtures.
- **Cons / risks:** No local typecheck is reported; exact workflow confirmation is deferred to the next log update.
- **Tests / validation:** [skip ci], first code commit in the new correction batch after #271's run. No local test result claimed.
- **Follow-up:** #275 records run 48359974356 terminal state; #276 begins the next stale text/plain URL test.

## Commit #275 — record second typecheck correction and next U3 test scope

- **SHA:** [ea5031836dc9c74c4329530b89808916c04e1da9](https://github.com/silicon-valley-mafia/TDrive/commit/ea5031836dc9c74c4329530b89808916c04e1da9)
- **Message:** U3: record typecheck fixture correction [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:03:28 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #274 as correction batch code commit 1/4 and identifies run 48359974356's terminal core result: frontend failed only Typecheck due TS2345, while Browser, race, generated bindings, static/vulnerability, Android, Linux and Windows succeeded; Darwin/iOS/WebKit were queued/not run. Confirms the AppImage Dockerfile remains identical to master and unchanged. Next scope is reviewing stale drag/paste handling.
- **Root cause / motivation:** Pin the corrected typecheck status and avoid claiming all of U3 is complete before the next focused regression is handled.
- **Status:** **Documentation only.** The #274 fix is outside the failed run; no post-fix CI result is supplied here.
- **Classification:** CI evidence; process handover.
- **Pros:** Accurately separates the exact frontend compile failure from the green platform lanes and names remaining unverified platforms.
- **Cons / risks:** The next batch has not yet run; no local TypeScript/Vitest command was run in this GitHub-only session.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #276 adds a stale-state plain-text URL dragover regression; #278 implements the external text/plain classification.

## Commit #276 — test plain-text-only URL dragovers with stale internal state

- **SHA:** [ace50625110afe663bfaf801b4f0b21772f39f44](https://github.com/silicon-valley-mafia/TDrive/commit/ace50625110afe663bfaf801b4f0b21772f39f44)
- **Message:** U3: cover stale plain-text URL dragover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:05:54 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a regression with stale TDrive row dragState and a DataTransfer offering only text/plain containing an HTTPS URL. Dragover must be prevented so the browser delivers the subsequent drop; drop must import the URL through importURLsForCurrentFolder and must not show unsupported feedback.
- **Root cause / motivation:** Some browsers expose address-bar/direct URL drags only as text/plain. The existing stale-state bypass only recognized Files, URI-list, Mozilla URL and HTML payload types, so it discarded this legitimate external URL before the importer.
- **Status:** **Test-first regression.** Production EXTERNAL_DROP_TYPES does not yet include external plain text; #278 changes the classification.
- **Classification:** Browser interoperability regression; URL drag-and-drop.
- **Pros:** Covers both dragover acceptance and final URL-import routing, not just event cancellation.
- **Cons / risks:** Accepting generic text/plain requires careful exclusion of internal TDrive row moves; #278 uses the private MIME marker to distinguish them without reading protected drag data.
- **Tests / validation:** [skip ci], code commit 2/4 in the batch after #271 CI. No local DOM/Vitest output claimed.
- **Follow-up:** #278 treats text/plain as external only when the private row marker is absent; #279 covers cleared internal drag state; #280 records the exact-head CI run 48370213039.

## Commit #277 — record stale plain-text URL regression and CI context

- **SHA:** [98311d23e052f02a2ec5327f5d9c0c590960da1a](https://github.com/silicon-valley-mafia/TDrive/commit/98311d23e052f02a2ec5327f5d9c0c590960da1a)
- **Message:** U3: record stale plain-text URL drag regression [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:06:16 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #274 as the TS fixture correction, #276 as the test-first plain-text URL drag regression, and the exact run 48359974356 failure/success split. Records Typecheck as the only frontend failure, with Browser, race, bindings, static/vulnerability, Android, Linux and Windows successful; Apple jobs queued. It also notes the AppImage Dockerfile remains upstream-identical.
- **Root cause / motivation:** Keep the new regression batch and reviewer feedback in the rolling audit state.
- **Status:** **Documentation only.** The log marks the new batch as code 2/4 and states the next implementation task.
- **Classification:** CI handover; regression tracking.
- **Pros:** Associates CI results with correct head and preserves the pending production change.
- **Cons / risks:** No new implementation or validation; CI result remains frontend typecheck red on #271.
- **Tests / validation:** [skip ci]. No tests changed.
- **Follow-up:** #278 distinguishes external plain text from internal row moves using MIME types only; #279 ensures cleared internal rows stay out of browser import.

## Commit #278 — classify plain-text URL drags separately from internal row moves

- **SHA:** [e7dbf8ffece6b4438eef6dd2b5b5e75a7e01e3ad](https://github.com/silicon-valley-mafia/TDrive/commit/e7dbf8ffece6b4438eef6dd2b5b5e75a7e01e3ad)
- **Message:** U3: distinguish plain-text URL drags from row moves [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:07:05 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Normalizes DataTransfer type names to lowercase; adds the private row MIME type constant. hasExternalDropPayload now treats text/plain as an external payload only when the private row type is absent. isSupportedDrag likewise accepts text/plain only when the private marker is absent and the target is a supported non-editable File-list surface. It explicitly avoids getData during dragover, because drag data is protected then. The shared external type set now uses the normalized lowercase 'files' key.
- **Root cause / motivation:** Fixes #276 without reintroducing interception of TDrive row moves, including when dragState is stale.
- **Status:** **Production fix implemented; test coverage follows in #279.**
- **Classification:** Bug fix; browser drag payload classification; internal/external event separation.
- **Pros:** Handles browsers that expose URL drags only as plain text, normalizes MIME casing, and distinguishes internal row moves by private type without reading protected payload bytes on dragover.
- **Cons / risks:** Any non-internal plain-text drag on the non-editable list may enter the overlay and later receive unsupported feedback if it is not a valid URL; this is an intentional tradeoff so the browser can deliver the drop. The private MIME marker still requires platform/WebView verification.
- **Tests / validation:** [skip ci], code commit 3/4. #276 is the test-first URL case; no local test run claimed.
- **Follow-up:** #279 asserts marker-bearing row drags are excluded after dragState clears; #280 triggers CI on that completed four-commit batch.

## Commit #279 — keep cleared internal row drags out of browser import

- **SHA:** [b5f9495ece25ef442434bb15d60df396c3154256](https://github.com/silicon-valley-mafia/TDrive/commit/b5f9495ece25ef442434bb15d60df396c3154256)
- **Message:** U3: keep cleared row drags out of the import overlay
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:08:28 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a regression with dragState already cleared but DataTransfer still offering both private row marker and text/plain sentinel. Dragover must not be prevented and the overlay must remain hidden; drop must not be captured/imported as File, URL or data URI and must not show notification.
- **Root cause / motivation:** Completes the inverse case to #276: accepting plain text as external when stale state exists must not accidentally turn a still-marked internal row drag into a browser import after app drag state is cleared.
- **Status:** **Regression coverage added; implementation in #278 is the behavior under test.**
- **Classification:** Regression test; stale state lifecycle; internal/external drag boundary.
- **Pros:** Covers lifecycle after app state clears and asserts all three importer branches stay unused.
- **Cons / risks:** Synthetic DOM does not model every native drag lifecycle and DataTransfer marker persistence across WebView boundaries.
- **Tests / validation:** Fourth code commit in this batch; no [skip ci] marker. Intended to trigger run 48370213039 on the exact SHA. No local test result claimed.
- **Follow-up:** #280 records the exact-head workflow; later entries should provide final job status before closing the defect.

## Commit #280 — record plain-text URL and private-marker batch CI handover

- **SHA:** [f3a4f4298d6df81869495d58c07c1a4222781a5d](https://github.com/silicon-valley-mafia/TDrive/commit/f3a4f4298d6df81869495d58c07c1a4222781a5d)
- **Message:** U3: record plain-text URL and private-marker batch [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:09:31 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the 4/4 correction batch as #274 (fix remaining TypeScript payload fixture arrays), #276 (test stale-state plain-text URL), #278 (treat plain text as external unless private row marker is present), and #279 (marker-bearing internal drag remains excluded after dragState clears). Records exact-head run 48370213039 created on #279, initially queued. It records the prior 48359974356 terminal core split: frontend typecheck failed on two arrays; Browser, race, bindings, static/vulnerability, Android, Linux and Windows succeeded; Apple/WebKit lanes were queued/cancelled.
- **Root cause / motivation:** Preserve exact-head CI association and hand over final verification of the stale text/plain URL fix.
- **Status:** **Documentation only.** Run 48370213039 was only queued at this poll; no success claim is made.
- **Classification:** CI handover; batch completion log.
- **Pros:** Explicitly pins new workflow to #279 and separates its state from the previous typecheck failure.
- **Cons / risks:** Does not record eventual results for 48370213039; platform-native drag behavior remains manual.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** Inspect subsequent source log entries for the final #279 workflow result; only then close the stale text/plain URL regression.


## Commit #281 — assert external File drops actually bubble, not that they are uncancelled

- **SHA:** [0bc9eabae03248e6a08492db18426f9c9dbd295f](https://github.com/silicon-valley-mafia/TDrive/commit/0bc9eabae03248e6a08492db18426f9c9dbd295f)
- **Message:** U3: assert external File drops still bubble past row handling [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:17:55 UTC
- **Files:** frontend/src/modules/file-list.desktop.dom.test.ts only.
- **Code changes:** Changes the external File folder-drop regression to capture the DataTransfer types observed by a window-level drop listener. It no longer asserts defaultPrevented is false; instead, it asserts both external payload variants bubble with their original MIME types, and the folder permission/move handlers are not called.
- **Root cause / motivation:** Run 48370213039 showed the File drop event may already be defaultPrevented by host/browser drag handling yet still bubble. That flag does not prove the file-list handler consumed the drop.
- **Status:** **Test oracle correction.** Product code is unchanged.
- **Classification:** Test correction; browser event semantics; propagation contract.
- **Pros:** Tests the actual requirement—external payload reaches the window importer and is not converted into an internal move—rather than relying on global event cancellation state.
- **Cons / risks:** The regression depends on the window listener and synthetic DOM event propagation, not actual Wails native event routing.
- **Tests / validation:** [skip ci], code commit 1/4 in a new batch. The source log states run 48370213039 had 2,563 frontend tests pass and one failure in this assertion; typecheck/lint passed.
- **Follow-up:** #282 records the full run/job state; #283 adds unsupported text/plain feedback coverage.

## Commit #282 — record File-drop test oracle correction and CI failure

- **SHA:** [177dc355c684ff29aca336a2b135525de836f88e](https://github.com/silicon-valley-mafia/TDrive/commit/177dc355c684ff29aca336a2b135525de836f88e)
- **Message:** U3: record external File folder-drop test oracle fix [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:18:25 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #281's corrected observable contract and gives a job-by-job state for run 48370213039 on #279: frontend completed failure with 2,563 passed/1 failed (the defaultPrevented assertion); typecheck/lint passed; Browser contracts, Android, bindings, race and static/vulnerability passed; Linux and Windows remained in progress; iOS, WebKit and Darwin queued. It records that #281 now checks bubbled MIME types and no internal folder move.
- **Root cause / motivation:** Preserve the exact CI finding and correct the next-step decision based on the failure being a test oracle rather than product behavior.
- **Status:** **Documentation only.** The frontend failure remains on #279; #281 corrects the assertion outside that run.
- **Classification:** CI evidence; test-oracle investigation; process handover.
- **Pros:** Explains why defaultPrevented is unreliable for this test and gives the complete available job state.
- **Cons / risks:** Linux/Windows and Apple/WebKit were not terminal in this snapshot; no all-platform pass claim.
- **Tests / validation:** [skip ci]. No application test or production behavior changed here.
- **Follow-up:** #283 adds unsupported plain-text feedback coverage; #284 tests private marker precedence over generic Files MIME.

## Commit #283 — test unsupported plain-text drops with stale internal drag state

- **SHA:** [76aa94d2e64c52945f83b16948a37b8a597074d0](https://github.com/silicon-valley-mafia/TDrive/commit/76aa94d2e64c52945f83b16948a37b8a597074d0)
- **Message:** U3: cover unsupported plain-text drops with stale drag state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:19:47 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a stale-state dragover/drop with text/plain content that is not a URL. Dragover must be prevented and show the browser import overlay; drop must issue the explicit unsupported-payload warning and must not invoke the URL importer.
- **Root cause / motivation:** Any external text/plain drag should be allowed through the overlay so the drop can provide clear unsupported feedback rather than disappearing silently. URL-looking text is not the only possible clipboard/address-bar/browser drag.
- **Status:** **Regression coverage added.** #278 supplies plain-text classification; this test covers the unsupported branch.
- **Classification:** Browser UX regression; unsupported external payload feedback; stale-state handling.
- **Pros:** Ensures users receive actionable warning feedback for unsupported text instead of silent failure.
- **Cons / risks:** Generic text/plain payloads can now be intercepted on supported non-editable list surfaces unless they carry the private internal marker; ensure internal marker precedence is enforced.
- **Tests / validation:** [skip ci], code commit 2/4 in the test-oracle correction batch. No local test result claimed.
- **Follow-up:** #284 verifies Files plus private marker stays internal even after state clears; #285 makes the marker override generic external MIME types.

## Commit #284 — test that private row markers override Files payloads

- **SHA:** [badccebc8ff804eb85bca26b61ae4d8721b9e3e4](https://github.com/silicon-valley-mafia/TDrive/commit/badccebc8ff804eb85bca26b61ae4d8721b9e3e4)
- **Message:** U3: keep marker-bearing Files drags out of the browser overlay [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:20:37 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a case where DataTransfer advertises Files, text/plain and the private row-move MIME marker while state.dragState is null. Dragover must not be prevented; the overlay must remain hidden; drop must not call File, URL or data-URI importers or show a notification.
- **Root cause / motivation:** The recent external text/plain logic and generic Files recognition must not allow an internal row drag to flash the browser import overlay after its application drag state has cleared.
- **Status:** **Test-first regression.** At this point isSupportedDrag/hasExternalDropPayload still accept generic external MIME types before checking whether the private marker is present; #285 reverses the precedence.
- **Classification:** Regression test; internal marker precedence; stale state lifecycle.
- **Pros:** Tests a mixed payload with both external-looking Files and the internal marker; explicitly verifies no overlay or import side effects.
- **Cons / risks:** The test represents an internal drag carrying Files, a defensive edge case; native transfer bridges may vary in what MIME types they preserve.
- **Tests / validation:** [skip ci], code commit 3/4. No local test result claimed.
- **Follow-up:** #285 changes the classifier so the private marker takes precedence over all generic external types; #286 records CI status and batch count.


## Commit #285 — make private row marker authoritative over external MIME types

- **SHA:** [971a08ea58417c0f3e874c5649cf86db7989480a](https://github.com/silicon-valley-mafia/TDrive/commit/971a08ea58417c0f3e874c5649cf86db7989480a)
- **Message:** U3: make the private row marker override external MIME types
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:21:18 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Moves the private marker check to the front of both payload classifiers. If application/x-tdrive-row-move appears in DataTransfer.types, hasExternalDropPayload and isSupportedDrag return false before inspecting Files, URI-list, HTML or text/plain types. Otherwise the generic external types and text/plain are accepted as appropriate. No getData call is added during dragover.
- **Root cause / motivation:** Implements #284's mixed-payload precedence rule. A row move must not become a browser import merely because a host also advertises a generic Files type or because app dragState has already cleared.
- **Status:** **Production fix implemented.** It is intended to satisfy the #284 regression; #287/#289 adjust the event-cancellation test oracle and investigate an unexpected test result.
- **Classification:** Bug fix; event classifier precedence; internal/external DnD boundary.
- **Pros:** Makes the private MIME type authoritative in both overlay display and payload intake, including after state clears.
- **Cons / risks:** The private type may be filtered by native WebView/OS drag bridges; actual platform transfer behavior remains a manual verification item.
- **Tests / validation:** [skip ci], code commit 4/4 in the batch after #279's CI; run 48372808062 was triggered on the exact head. No local test result claimed.
- **Follow-up:** #286 records the run; #287 initially removes two brittle defaultPrevented assertions; #288 reviewer requires caller tracing; #289 adds targeted instrumentation.

## Commit #286 — record marker-precedence batch and workflow trigger

- **SHA:** [b5dc1691e5ba2c84aabd7d08416078c7fc974269](https://github.com/silicon-valley-mafia/TDrive/commit/b5dc1691e5ba2c84aabd7d08416078c7fc974269)
- **Message:** U3: record marker precedence regression batch [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:22:11 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the #281/#283/#284/#285 four-commit batch: correct File-folder drop observation, unsupported text/plain feedback, private-marker precedence regression, and production classifier precedence fix. Records run 48370213039 on #279 as one frontend coverage failure (2,563 pass/1 fail) with the failing defaultPrevented expectation; TypeScript/lint, Browser, Android, bindings, race and static/security passed while Linux/Windows were active and Apple jobs queued. Records run 48372808062 created on #285.
- **Root cause / motivation:** Hand over the exact batch and CI evidence before moving to the next regression.
- **Status:** **Documentation only.** Run 48372808062 had just been created; this commit does not claim it passed.
- **Classification:** CI handover; batch summary.
- **Pros:** Keeps the workflow/SHA association explicit and identifies the prior failed assertion.
- **Cons / risks:** The current run had no terminal result in this entry; Apple/WebKit jobs remained unverified.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #287 revises the internal-marker test's cancellation assertions; #288 requires a root-cause investigation before accepting that change.

## Commit #287 — remove internal-marker defaultPrevented assertions

- **SHA:** [d21271890c7f67964d8a3b0aa1d269b91bd49477](https://github.com/silicon-valley-mafia/TDrive/commit/d21271890c7f67964d8a3b0aa1d269b91bd49477)
- **Message:** U3: assert internal marker outcome rather than drag cancellation flag [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:27:22 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Deletes assertions that the synthetic Files + private-marker dragover and drop have defaultPrevented=false. Retains the stronger side-effect checks: overlay hidden; no File, URL or data-URI import; no notification.
- **Root cause / motivation:** Commit message attributes the unexpected cancellation to native/browser drag handling and treats defaultPrevented as unrelated to overlay/import behavior.
- **Status:** **Test-oracle weakening; reviewer immediately challenges the rationale in #288.** The assertion removal is not accepted as a proven fix because the test runs in a synthetic DOM and the event source had not been identified.
- **Classification:** Test change; assertion removal; review issue.
- **Pros:** Retains meaningful checks for absence of overlay/import side effects.
- **Cons / risks:** Removes a useful signal about unintended event interception without locating the preventDefault caller; risks masking a leaked or unexpected listener.
- **Tests / validation:** [skip ci]. Commit message cites run 48372808062 as failing the defaultPrevented check; no production change.
- **Follow-up:** #288 demands tracing the caller before weakening the assertion; #289 restores both assertions and instruments Event.prototype.preventDefault.

## Commit #288 — reviewer requires finding the preventDefault caller before weakening the test

- **SHA:** [0f55cf7e95e0e934c5a57047bebe4412f63a7a2d](https://github.com/silicon-valley-mafia/TDrive/commit/0f55cf7e95e0e934c5a57047bebe4412f63a7a2d)
- **Message:** review: find the preventDefault caller before dropping the assert [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 18:27:51 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Reviewer notes run 48372808062 failed at drop-overlay.dom.test.ts:541 for the Files + private-marker payload with dragState=null. At the inspected production head, drop-overlay onDragOver should return because isSupportedDrag is false for the marker; file-list handleListDragOver should also return because dragState is null. The review says a native/Wails caller is not plausible in this synthetic DOM test and asks for a focused Event.prototype.preventDefault stack capture, including checking for leaked listeners/teardown.
- **Root cause / motivation:** The test's assertion is exactly what detects unintended event cancellation; deleting it without identifying the caller would turn the regression test vacuous.
- **Status:** **Review directive; #289 implements targeted instrumentation.**
- **Classification:** Reviewer feedback; test integrity; event listener leak investigation.
- **Pros:** Requires a causal explanation instead of accepting a symptom-based assertion deletion; points to likely leaked listeners or unexpected handlers.
- **Cons / risks:** Adds investigation work and can expose a latent cross-test teardown defect rather than a production classifier issue.
- **Tests / validation:** [skip ci]. No product changes.
- **Follow-up:** #289 restores the cancellation checks with a scoped spy; #290 adds explicit listener teardown verification.

## Commit #289 — trace preventDefault calls on private-marker drag events

- **SHA:** [4359bbb69878c5d0a68de8abdcf00ec069c8ef50](https://github.com/silicon-valley-mafia/TDrive/commit/4359bbb69878c5d0a68de8abdcf00ec069c8ef50)
- **Message:** U3: trace the private-marker dragover preventDefault caller [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:30:24 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Restores both defaultPrevented=false assertions for the private-marker dragover and drop. Wraps Event.prototype.preventDefault only for the two tracked events, captures stack traces, calls the original method, and includes captured traces in assertion messages. The spy is restored in a finally block.
- **Root cause / motivation:** Implements reviewer #288's requested diagnosis rather than discarding the test assertion.
- **Status:** **Diagnostic test instrumentation added.** It should identify whether an unexpected listener or leaked activation calls preventDefault.
- **Classification:** Test instrumentation; event listener leak diagnosis; regression assertion restoration.
- **Pros:** Preserves the original behavioral assertion and collects evidence only for the events under test; cleanup runs even after assertion failures.
- **Cons / risks:** Temporarily monkey-patches Event.prototype during the focused test; the finally restoration is essential and must remain reliable.
- **Tests / validation:** [skip ci]. No local test command or stack output is available in this audit; subsequent commits document the investigation.
- **Follow-up:** #290 adds explicit overlay listener teardown checks; inspect later trace evidence before considering the issue resolved.


## Commit #290 — track drag listener registration and teardown across DOM tests

- **SHA:** [fd62cc73a3fd8d2d3767c4565b193cb60e13defc](https://github.com/silicon-valley-mafia/TDrive/commit/fd62cc73a3fd8d2d3767c4565b193cb60e13defc)
- **Message:** U3: assert drag listener teardown between DOM tests [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:32:27 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Wraps EventTarget.prototype.addEventListener and removeEventListener for dragover/drop registrations. Tracks target, type, callback and capture mode; after each test, asserts the tracked set is empty. Restores the spies after the suite. This is intended to identify leaked drag listeners that could explain the unexpected preventDefault call.
- **Root cause / motivation:** Reviewer #288 said a TDrive listener or one leaked from an earlier test might explain why the private-marker test saw cancellation even though production handlers should return.
- **Status:** **Diagnostic test instrumentation.** The initial teardown asserts before waiting for asynchronous Svelte unmount; #292 fixes the ordering and duplicate-listener tracking.
- **Classification:** Test instrumentation; event-listener leak detection; lifecycle regression.
- **Pros:** Audits listener ownership and removal across the test suite rather than guessing from event state.
- **Cons / risks:** The first implementation can report an active listener if async unmount has not completed. Listener tracking must mirror EventTarget duplicate-registration semantics.
- **Tests / validation:** [skip ci]. No product behavior changed; no local test result claimed.
- **Follow-up:** #291 records the async teardown concern; #292 awaits unmount before asserting the registry.

## Commit #291 — record preventDefault trace and listener-teardown handover

- **SHA:** [262ae6ab388183a6bf3917731d3da1bcbfa1c457](https://github.com/silicon-valley-mafia/TDrive/commit/262ae6ab388183a6bf3917731d3da1bcbfa1c457)
- **Message:** U3: record preventDefault trace and teardown handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:45:18 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the scoped Event.prototype.preventDefault trace from #289 and listener registry from #290. It explicitly notes that afterEach asserts the registry before awaiting Svelte unmount, so asynchronous listener disposal has not yet been proven. It also records run 48372808062 on #285 as a single frontend coverage failure (2,565 passed/1 failed) at the private-marker dragover cancellation assertion; other core lanes were green or pending/queued as detailed in the log.
- **Root cause / motivation:** Maintain an evidence-based handover while the reviewer requested a causal trace instead of removing the assertion.
- **Status:** **Documentation only.** No application or test behavior changed.
- **Classification:** Investigation handover; CI evidence; teardown concern.
- **Pros:** Keeps the failing assertion and listener leak hypothesis explicit.
- **Cons / risks:** The listener registry was not yet trustworthy until unmount was awaited; the preventDefault caller was still unknown in this entry.
- **Tests / validation:** [skip ci]. Run 48372808062 reported frontend coverage failure only; Browser, Android, bindings, race and static/security passed; Linux/Windows status was active at the referenced poll; Apple lanes queued.
- **Follow-up:** #292 fixes the teardown ordering and duplicate registration model; #294 records the stack-trace result.

## Commit #292 — await Svelte unmount before checking drag-listener leaks

- **SHA:** [22eb32a01fff3046d5397a33e8c080343c7d4481](https://github.com/silicon-valley-mafia/TDrive/commit/22eb32a01fff3046d5397a33e8c080343c7d4481)
- **Message:** U3: await drag listener teardown before checking leaks
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:46:32 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Changes afterEach to async and awaits unmount(overlayComponent, { outro: false }) before asserting the listener registry. The registry now avoids duplicate entries with the same target, event type, callback and capture flag, mirroring EventTarget's duplicate-registration rule.
- **Root cause / motivation:** The previous registry could observe listeners that had not yet been removed because Svelte unmount was fire-and-forget; it could also overcount repeated registrations that the DOM ignores.
- **Status:** **Test-infrastructure correction.** Keeps the preventDefault stack assertions intact while making listener leak checks meaningful.
- **Classification:** Test harness lifecycle fix; DOM listener semantics.
- **Pros:** Corrects teardown ordering and makes the registry's identity rules consistent with EventTarget.
- **Cons / risks:** The monkey-patched listener registry is global to this test file; afterAll must continue restoring the spies even if a test fails.
- **Tests / validation:** [skip ci]. No local Vitest result claimed.
- **Follow-up:** #293 records the next CI run; #294 identifies the real cancellation caller.

## Commit #293 — record exact-head preventDefault trace run

- **SHA:** [526240156b97b54453cc0d27239d7def1630263c](https://github.com/silicon-valley-mafia/TDrive/commit/526240156b97b54453cc0d27239d7def1630263c)
- **Message:** U3: record exact-head preventDefault trace run [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:47:44 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records run 48377927882 on exact SHA 22eb32a after the fourth code commit. At the first poll, Tests/frontend, Browser, Linux, Android and bindings were active; race, static/vulnerability, Windows, Darwin, iOS and WebKit were queued, with no failures reported at that snapshot.
- **Root cause / motivation:** Pin the asynchronous teardown/stack-trace diagnostic to a specific head and workflow.
- **Status:** **Documentation only.** The first poll is not terminal CI evidence.
- **Classification:** CI handover; test investigation log.
- **Pros:** Ties the run to the precise commit and does not overstate queued jobs as successful.
- **Cons / risks:** The failing test's actual stack and final job state were not yet known.
- **Tests / validation:** [skip ci]. Source log reports the initial workflow state only.
- **Follow-up:** #294 records the preventDefault stack root cause and later run outcome.

## Commit #294 — identify Wails runtime as the drag cancellation caller

- **SHA:** [0e2c29adbf5b288073567194fe97da137ebdd4a9](https://github.com/silicon-valley-mafia/TDrive/commit/0e2c29adbf5b288073567194fe97da137ebdd4a9)
- **Message:** U3: record Wails runtime preventDefault root cause [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:54:07 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that the preventDefault stack from #289 points to HTMLHtmlElement in @wailsio/runtime/dist/window.js:642:15, during bubbling to document.documentElement. The repository pins @wailsio/runtime 3.0.0-beta.22. Its global dragenter/dragover/drop handlers recognize Files payloads and call preventDefault to prevent browser navigation before app-level handlers decide whether to import. The log concludes that cancellation is expected for Files plus the private row marker, even though TDrive's own overlay rejects it; it is not a leaked TDrive listener.
- **Root cause / motivation:** Resolve the reviewer-required causal investigation; the test runtime itself installs the global Wails handlers even in the synthetic DOM environment.
- **Status:** **Root cause documented.** The assertion should be updated to expect one Wails-originated cancellation per event while continuing to assert no overlay/import side effects.
- **Classification:** Root-cause analysis; runtime integration; reviewer investigation.
- **Pros:** Identifies the exact caller and dependency version, avoiding an incorrect test weakening.
- **Cons / risks:** Wails global handling is separate from TDrive filtering; tests must distinguish cancellation for navigation safety from TDrive's own import/consumption behavior.
- **Tests / validation:** [skip ci]. Run 48377927882 on #292 failed only the old cancellation expectation (2,565 passed/1 failed); other lanes were green, active or queued as documented in the log.
- **Follow-up:** #295 makes the expected Wails cancellation explicit and verifies the stack origin.

## Commit #295 — assert expected Wails global cancellation for Files payloads

- **SHA:** [91b41d7801737aa732c85741f13adca26b4684f4](https://github.com/silicon-valley-mafia/TDrive/commit/91b41d7801737aa732c85741f13adca26b4684f4)
- **Message:** U3: assert Wails global Files drag cancellation
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:55:04 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Updates the private-marker Files test to expect dragover and drop to be defaultPrevented by the Wails runtime. The captured stack is filtered per event; the test requires exactly one preventDefault call for dragover and one for drop, and checks each stack includes @wailsio/runtime/dist/window.js. It continues asserting the overlay remains hidden and File/URL/data-URI importer functions and notifications remain unused.
- **Root cause / motivation:** Implements the #294 root cause and preserves meaningful cancellation checks instead of deleting them.
- **Status:** **Test expectation corrected to actual runtime behavior.** No production code changed.
- **Classification:** Regression test correction; Wails runtime contract.
- **Pros:** Verifies the cancellation comes from the expected runtime handler and independently verifies TDrive does not surface or import the internal row drag.
- **Cons / risks:** Depends on a pinned Wails runtime stack path; upgrades may move the callsite and require updating the assertion with equivalent evidence.
- **Tests / validation:** [skip ci]. No local test result claimed.
- **Follow-up:** #296 records the correction; #301 later adds a separate production fix for marker-bearing drops without the text sentinel.

## Commit #296 — record Wails cancellation test correction

- **SHA:** [19647c6d761c6cb5603c1ea03b48ea9ca2d25b39](https://github.com/silicon-valley-mafia/TDrive/commit/19647c6d761c6cb5603c1ea03b48ea9ca2d25b39)
- **Message:** U3: record Wails runtime cancellation assertion fix [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:56:27 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #295 as code commit 1/4 after run 48377927882, identifies the Wails runtime 3.0.0-beta.22 as the global Files drag cancellation source, and records the earlier test failure as an incorrect expectation. It also states that async unmount is awaited and the listener registry remains as a separate leak check.
- **Root cause / motivation:** Preserve diagnostic conclusions and open the next bounded test batch.
- **Status:** **Documentation only.**
- **Classification:** CI investigation handover; runtime behavior note.
- **Pros:** Separates Wails navigation-prevention behavior from TDrive import behavior and keeps the next step explicit.
- **Cons / risks:** The commit does not itself validate the changed test; the next exact-head workflow must do so.
- **Tests / validation:** [skip ci]. No product code changed. The referenced 48377927882 run had a single frontend failure on the superseded expectation; some job states remained active/queued at the recorded poll.
- **Follow-up:** #297 adds another inherited contenteditable regression; #301 closes the missing-text-sentinel drop path.

## Commit #297 — test inherited contenteditable states in the browser drop overlay

- **SHA:** [8eefcb7fe1a0f44709965fe4910961a18e28e400](https://github.com/silicon-valley-mafia/TDrive/commit/8eefcb7fe1a0f44709965fe4910961a18e28e400)
- **Message:** U3: cover inherited contenteditable drop targets [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:58:00 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a DOM test with stale dragState. A File target carrying an invalid contenteditable value below a true editing host must not be captured or imported. The corresponding invalid value below a contenteditable=false host must be accepted, captured and sent to the browser File importer.
- **Root cause / motivation:** Extends the nearest-valid-ancestor semantics previously fixed in #250 into the actual drop-overlay intake path, not only the file-list predicate.
- **Status:** **Regression coverage added; no production code changed.**
- **Classification:** Browser DOM regression; editor boundary; stale drag-state behavior.
- **Pros:** Verifies both blocked and allowed inheritance paths all the way through the shared File importer.
- **Cons / risks:** Synthetic DOM cannot prove all native WebView event targets or editing boundaries; platform verification remains required.
- **Tests / validation:** [skip ci]. No local test output claimed.
- **Follow-up:** #298 records the batch state; native WebView testing remains separate from this test.

## Commit #298 — record Wails cancellation and inherited editor boundary coverage

- **SHA:** [ea798d6d6f09114ad02735f94e4230c018008eb3](https://github.com/silicon-valley-mafia/TDrive/commit/ea798d6d6f09114ad02735f94e4230c018008eb3)
- **Message:** U3: record Wails cancellation and inherited editable boundary tests [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 18:58:59 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #295's runtime-origin cancellation checks and #297's inherited contenteditable File-drop test. It records run 48377927882 on #292 as failing only the prior cancellation expectation, with Browser/Android/static lanes successful and other lanes pending/queued at the referenced poll. It also records directive State GO and reviewer note 18:40 UTC as latest at that point.
- **Root cause / motivation:** Maintain the four-commit cadence and track the U3 test hardening before the next exact-head run.
- **Status:** **Documentation only.**
- **Classification:** CI handover; regression inventory.
- **Pros:** Carries forward the exact runtime root cause and added editor-boundary coverage.
- **Cons / risks:** Does not give a fresh CI result for #295/#297; it reports the prior run on #292.
- **Tests / validation:** [skip ci]. No product code changed.
- **Follow-up:** #299 adds a test for private-marker File payloads missing the text/plain sentinel; #301 fixes the corresponding drop path.


## Commit #299 — test private-marker File drops without the text/plain sentinel

- **SHA:** [f30e68a071e298c6f0ad8c8cc596869e83767583](https://github.com/silicon-valley-mafia/TDrive/commit/f30e68a071e298c6f0ad8c8cc596869e83767583)
- **Message:** U3: test private MIME marker without text sentinel [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:00:42 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Adds a File payload that advertises Files plus application/x-tdrive-row-move but omits text/plain. With dragState null, the overlay must remain hidden; dropping must not stage/capture the File, invoke any File/URL/data-URI importer, or show a notification.
- **Root cause / motivation:** The overlay's dragover classifier recognizes the private marker, but the onDrop handler at this point only rejects the text/plain tdrive-move sentinel. If the sentinel is stripped or absent, the same internal drag can fall through to browser File intake.
- **Status:** **Test-first regression.** It exposes a production gap fixed in #301.
- **Classification:** Regression test; internal/external drop protocol; marker consistency.
- **Pros:** Checks the drop path separately from dragover and covers the missing-sentinel shape directly.
- **Cons / risks:** Synthetic DataTransfer payload; native bridge behavior may alter types and must be checked on supported platforms.
- **Tests / validation:** [skip ci], code commit 3/4 after run 48377927882. No local test result claimed.
- **Follow-up:** #300 records the exact gap and batch state; #301 shares the private marker predicate with onDrop.

## Commit #300 — record private-marker drop gap and Linux environment failure

- **SHA:** [44c2889d2be731404e08c78aed443af8e3ad705b](https://github.com/silicon-valley-mafia/TDrive/commit/44c2889d2be731404e08c78aed443af8e3ad705b)
- **Message:** U3: record private marker drop regression and Linux environment failure [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:03:31 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the Wails runtime cancellation test correction, inherited contenteditable test and #299 missing-text-sentinel regression. It records run 48377927882 on #292 as frontend failing the former cancellation expectation, while Browser, Windows, bindings, Android, static/vulnerability and race passed; Linux AppImage failed on external Ubuntu security mirror 404s; Darwin/iOS/WebKit were queued. It also reconfirms the AppImage Dockerfile is identical to master and is left unchanged pending owner scope decision.
- **Root cause / motivation:** Track the latest U3 finding and separate the Linux package-source issue from product behavior.
- **Status:** **Documentation only.** The source log points to a concrete production bug in onDrop: it must reject private-marker payloads even without text/plain.
- **Classification:** CI status handover; environment issue; bug-tracking record.
- **Pros:** Explicitly separates the Wails cancellation test fix, the new drop-path defect and the unrelated apt mirror issue.
- **Cons / risks:** AppImage smoke remains intermittently failing due upstream package mirror behavior; no change is made to the inherited Dockerfile.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #301 fixes marker precedence on drop and triggers exact-head run 48381508936.

## Commit #301 — make the private MIME marker authoritative on drop

- **SHA:** [e85ea73205f0cedcd4968b042af6999453242e43](https://github.com/silicon-valley-mafia/TDrive/commit/e85ea73205f0cedcd4968b042af6999453242e43)
- **Message:** U3: keep private MIME marker authoritative on drop
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:04:26 UTC
- **Files:** frontend/src/modules/drop-overlay.ts only.
- **Code changes:** Adds hasInternalRowDragMarker(event), which normalizes DataTransfer type names to lowercase and checks for application/x-tdrive-row-move. Both hasExternalDropPayload and isSupportedDrag now return false for any payload carrying that private marker. onDrop also returns early when the private marker exists, or when text/plain still equals tdrive-move. The guard no longer depends on dragState, which may be stale or cleared.
- **Root cause / motivation:** Fixes #299. The earlier implementation guarded dragover/overlay display by private type but used only the text/plain sentinel at drop, allowing a private-marker Files payload with missing text/plain to be imported.
- **Status:** **Production bug fixed in source.** Reviewer later signs off the fix and exact-head non-macOS CI.
- **Classification:** Bug fix; DnD marker protocol; browser intake guard.
- **Pros:** One shared predicate protects overlay classification and drop acquisition; the private marker remains authoritative if text/plain is absent or rewritten.
- **Cons / risks:** Reliance on the private MIME type surviving native OS/WebView drag bridges remains a platform-specific compatibility concern; the text sentinel remains a secondary check.
- **Tests / validation:** Code commit 4/4 in the batch after #295, #297 and #299; no [skip ci] marker. Exact-head run 48381508936 was triggered. No local test execution claimed.
- **Follow-up:** #302 records the run; #306 contains reviewer sign-off after all 8 non-macOS jobs passed.

## Commit #302 — record private-marker drop guard and exact-head CI trigger

- **SHA:** [a3f38f10d2556fd8cea961c00bc3518d3c10d04d](https://github.com/silicon-valley-mafia/TDrive/commit/a3f38f10d2556fd8cea961c00bc3518d3c10d04d)
- **Message:** U3: record private marker drop guard and exact-head CI [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:05:29 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the #295 Wails cancellation test, #297 contenteditable inheritance test, #299 private-marker/no-text regression and #301 production drop guard as a 4/4 code batch. Records exact-head CI run 48381508936 on #301; at the first poll, frontend, Browser, Android, static/vulnerability and race were active, with Linux, Windows, bindings and Apple jobs queued. It also reports the prior 48377927882 outcomes including the old frontend cancellation assertion and external Linux apt mirror failure.
- **Root cause / motivation:** Preserve the run/SHA association and distinguish current-run initial state from results of the prior run.
- **Status:** **Documentation only.** This entry's initial poll contains no pass result for run 48381508936.
- **Classification:** CI handover; test batch record.
- **Pros:** Identifies the exact head and the four code changes included in the workflow.
- **Cons / risks:** First-poll status is not a completed run. Later reviewer note #306 provides the terminal non-macOS result.
- **Tests / validation:** [skip ci]. No product tests changed.
- **Follow-up:** #303 adds persisted-settings restart coverage; #306 later records exact CI success and reviewer sign-off.

## Commit #303 — verify dropped/pasted mode persistence across a fresh module load

- **SHA:** [4d3b3f5078d9aed2b104fa569efc508f4c8844b3](https://github.com/silicon-valley-mafia/TDrive/commit/4d3b3f5078d9aed2b104fa569efc508f4c8844b3)
- **Message:** U3: verify dropped-file mode survives module restart [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:13:17 UTC
- **Files:** frontend/src/ui/settings/settings-window.dom.test.ts only.
- **Code changes:** Adds an isolated test with stubbed localStorage. It resets the module registry and imports drop-import-preferences; the first fresh store must default to review. It then sets immediate, verifies the value is persisted under tdrive.dropped-paste-mode.v1, resets modules again to model renderer restart, and verifies the new module instance hydrates immediate from storage. Cleanup unstubs globals and resets modules.
- **Root cause / motivation:** Existing component remount coverage proved the settings UI reflects a value but did not prove the preference module itself reloads persisted state after a fresh module instance.
- **Status:** **Regression coverage added; production persistence code unchanged.**
- **Classification:** Settings persistence test; module rehydration; C-U3-7 preference.
- **Pros:** Tests the durable storage boundary and fresh module initialization instead of only a UI remount.
- **Cons / risks:** A module reset is a test-level restart simulation; native app process restart behavior still depends on normal localStorage persistence in the runtime.
- **Tests / validation:** [skip ci], code commit 1/4 after run 48381508936. No local test result claimed.
- **Follow-up:** #304 records the prior CI state; #305 covers staged File cleanup when a user removes it from mixed review.

## Commit #304 — record settings restart persistence test and CI state

- **SHA:** [fcea5b5859f4d3bf04b4da42ccbe24c1ac361a23](https://github.com/silicon-valley-mafia/TDrive/commit/fcea5b5859f4d3bf04b4da42ccbe24c1ac361a23)
- **Message:** U3: record settings restart persistence coverage [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:13:56 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #303 as code commit 1/4 after run 48381508936. Records that the #301 exact-head run had passed frontend typecheck/lint/coverage/build, Browser contracts, targeted race, Android, generated bindings and static/vulnerability; Linux AppImage, Windows Wails and iOS build were still active, while Darwin/WebKit were queued at the poll.
- **Root cause / motivation:** Carry forward the CI progress and the new C-U3-7 settings persistence coverage.
- **Status:** **Documentation only.** The entry does not claim all platforms completed.
- **Classification:** CI handover; preference-test evidence.
- **Pros:** Explicitly identifies which frontend and platform checks were green vs active/queued.
- **Cons / risks:** It is a point-in-time poll and still does not provide Apple/WebKit completion.
- **Tests / validation:** [skip ci]. No product behavior changed.
- **Follow-up:** #305 adds transfer-side source-discard proof; #306 records reviewer sign-off on #301.

## Commit #305 — verify removed staged Files are never acquired from a mixed review

- **SHA:** [10527a10979f44285b3bf9db98df3c54b160eab5](https://github.com/silicon-valley-mafia/TDrive/commit/10527a10979f44285b3bf9db98df3c54b160eab5)
- **Message:** U3: verify removed staged Files are never acquired [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:16:33 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts only.
- **Code changes:** Adds a mixed URL/File review integration test. The modal initially contains a URL plus a staged File; the test retains only the URL when resolving the review. It asserts the URL is imported, the removed File's stage is discarded, and neither takeBrowserFileReviewStage nor the browser File importer/upload APIs are called for that File.
- **Root cause / motivation:** The modal already tested row removal, but there was no transfer-side proof that a deselected staged File is discarded and never acquired/uploaded when a mixed review is confirmed.
- **Status:** **Regression coverage added; no production behavior changed.**
- **Classification:** Integration test; review selection; staged source lifecycle and memory cleanup.
- **Pros:** Verifies end-to-end that user deselection has a real acquisition side effect: the removed staged source is released instead of uploaded.
- **Cons / risks:** Tests the staged File mixed with a URL; other source combinations still rely on adjacent review tests.
- **Tests / validation:** [skip ci], code commit 2/4 after #301's exact-head CI. No local test result claimed.
- **Follow-up:** #306 records reviewer sign-off and CI; #307 updates the next C-U3-7 evidence gap.

## Commit #306 — reviewer corrects Wails runtime assumption and signs off the marker fix

- **SHA:** [fb091a43b3eec70602e842af08d52f8d41cc64b5](https://github.com/silicon-valley-mafia/TDrive/commit/fb091a43b3eec70602e842af08d52f8d41cc64b5)
- **Message:** review: correction - Wails runtime is the preventDefault caller; sign-off [skip ci]
- **Author/date:** silicon-valley-mafia — 2026-12-09 19:17:04 UTC
- **Files:** .review/REVIEW.md only.
- **Code changes:** Reviewer explicitly corrects their earlier claim that native/Wails cancellation was impossible in the DOM test; Wails JS runtime is loaded in the test and registers global dragenter/dragover/drop listeners. Reviewer confirms #295 correctly traced and asserted the runtime's preventDefault. Reviewer also signs off the separate production fix #301 for Files + private marker without text/plain. It records run 48381508936 on #301 as passing all 8 non-macOS jobs. Reviewer cancelled superseded runs 48377927882 and 48379627985 which were waiting only for Mac jobs.
- **Root cause / motivation:** Close the preventDefault investigation with a verified explanation and acknowledge the private-marker drop fix.
- **Status:** **Reviewer sign-off on the two findings.** Non-macOS CI was green; macOS/WebKit jobs are not evidenced as passed and were cancelled while queued.
- **Classification:** Reviewer sign-off; CI evidence; runtime correction.
- **Pros:** Confirms the exact runtime-origin explanation, preserves test integrity and acknowledges the missing-sentinel production fix.
- **Cons / risks:** "All 8 non-macOS jobs green" does not mean iOS/Darwin/WebKit all passed; those jobs were waiting on Mac and were cancelled. The AppImage Dockerfile apt retry remains an owner decision because it is unchanged from master.
- **Tests / validation:** Reviewer cites run 48381508936 on #301: all 8 non-macOS jobs passed, including frontend, Browser, race, Android, bindings, static/vulnerability, Linux and Windows. Superseded 48377927882 and 48379627985 were cancelled; Apple/WebKit not independently green.
- **Follow-up:** #307 records C-U3-7 evidence and next step. Native WKWebView/WebKitGTK manual delivery checks remain separate.

## Commit #307 — record reviewer sign-off, settings persistence and mixed-review cleanup evidence

- **SHA:** [ccf5fef9cd249c8571f3f672d089a82d71d55a69](https://github.com/silicon-valley-mafia/TDrive/commit/ccf5fef9cd249c8571f3f672d089a82d71d55a69)
- **Message:** U3: record reviewer sign-off and mixed review tests [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:18:15 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the source head and current code count of 2/4 after #301's CI: #303 adds fresh-module persistence rehydration coverage and #305 proves a removed File stage is discarded and never acquired in mixed review. It records reviewer 19:16 UTC correction/sign-off for the Wails runtime caller and private-marker drop fix. It attributes run 48381508936 to #301 and notes all 8 non-macOS jobs green, with iOS/Darwin/WebKit still waiting on Mac and subsequently cancelled by reviewer. It retains the AppImage apt retry as an owner question because the file is identical to master.
- **Root cause / motivation:** Update the rolling audit and distinguish completed C-U3-7 behavior from remaining acceptance-matrix and native-platform evidence.
- **Status:** **Documentation only.** It does not close C-U3-7 or P6-12; additional review/source-ownership evidence and platform manual tests remain.
- **Classification:** CI handover; reviewer sign-off; requirement evidence tracking.
- **Pros:** Precisely records the test and CI head, non-macOS pass scope and outstanding platform caveats.
- **Cons / risks:** Apple/Darwin/WebKit jobs are not passes; the requirements matrix has not yet been updated here; native WKWebView/WebKitGTK delivery remains manual.
- **Tests / validation:** [skip ci]. No product tests changed. CI result is attributed to reviewer/source log: run 48381508936 on #301, all 8 non-macOS jobs green.
- **Follow-up:** Continue C-U3-7 evidence review and inspect/update the requirements matrix only against demonstrated behavior; then proceed through the current directive's next phase. Do not mark P6-12 complete solely from this handover.


## Commit #308 — assert clipboard File paste reaches the shared File importer

- **SHA:** [73212d8c3a60d609e40e417f7536250ad6bde274](https://github.com/silicon-valley-mafia/TDrive/commit/73212d8c3a60d609e40e417f7536250ad6bde274)
- **Message:** U3: assert clipboard File pastes reach importer [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:25:12 UTC
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts only.
- **Code changes:** Strengthens the clipboard FileList and item-only File paste test. In addition to asserting captureBrowserFileImport receives each File, it now asserts importBrowserFilesForCurrentFolder is called for the first FileList paste and second file-kind DataTransfer.items paste. URL and data-URI import handlers must remain unused.
- **Root cause / motivation:** Earlier clipboard tests proved a File was captured/staged but did not prove that the shared File import callback actually ran.
- **Status:** **Test assertion strengthened; no production behavior changed.**
- **Classification:** Browser clipboard regression; importer routing.
- **Pros:** Confirms both common clipboard File representations reach the shared File importer rather than stopping at capture.
- **Cons / risks:** Synthetic ClipboardEvent coverage cannot prove every Wails/WebView clipboard bridge exposes both FileList and items consistently.
- **Tests / validation:** [skip ci]. No local test result claimed.
- **Follow-up:** #309 records the extended clipboard evidence; #310 verifies selective acquisition in a mixed URL/File/data-URI review.

## Commit #309 — record clipboard File paste importer-path coverage

- **SHA:** [266cb0aceeb993b9ed087a499c8a3df1b2a49666](https://github.com/silicon-valley-mafia/TDrive/commit/266cb0aceeb993b9ed087a499c8a3df1b2a49666)
- **Message:** U3: record clipboard File paste path test [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:25:37 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #308's explicit callback assertions and a current test batch 3/4 after run 48381508936: #303 settings persistence across module restart, #305 removal/discard of staged File, and #308 clipboard FileList/items importer routing. It records the prior run on #301 as eight non-macOS jobs passed; iOS, Darwin and WebKit remained queued at the last poll.
- **Root cause / motivation:** Keep test evidence and CI budget position current before finalizing mixed source review behavior.
- **Status:** **Documentation only.** It does not claim a workflow was triggered on #308.
- **Classification:** Review/test handover; CI evidence.
- **Pros:** Ties the tests to the correct last validated code head and leaves Apple/WebKit jobs explicitly unverified.
- **Cons / risks:** The three test commits are not yet validated by a newer exact-head workflow.
- **Tests / validation:** [skip ci]. Source log attributes the eight non-macOS successes to run 48381508936 on #301, not #308.
- **Follow-up:** #310 adds selective mixed-source confirmation; #311 records the new exact-head CI run.

## Commit #310 — verify selective confirmation of a mixed URL, File and data-URI review

- **SHA:** [e8e7530111d0272c34126acfc0aec348a7d60a61](https://github.com/silicon-valley-mafia/TDrive/commit/e8e7530111d0272c34126acfc0aec348a7d60a61)
- **Message:** U3: verify selective mixed-source review confirmation
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:27:26 UTC
- **Files:** frontend/src/modules/transfers.dom.test.ts only.
- **Code changes:** Adds an integration test that opens one review containing a URL, a staged browser File and a staged data URI. The test resolves the modal with only the URL and data-URI rows selected. It verifies the URL import and data-URI acquisition/import run, the File stage is discarded, the File stage is never taken, and the browser File importer is not invoked. All sources share the same review session/modal.
- **Root cause / motivation:** Existing separate tests covered File row removal and source discard, but did not prove that selective confirmation of one mixed-source review consumes only retained sources across URL, File and data-URI categories.
- **Status:** **Integration regression coverage added; no product behavior changed.**
- **Classification:** Mixed-source review integration; selection semantics; staged source lifecycle.
- **Pros:** Covers one open review session with three source types and verifies both acquisition and discard side effects for the selected/unselected rows.
- **Cons / risks:** The test mocks backend stages and importer callbacks; real backend staging cleanup and native clipboard/drop delivery remain complementary validation areas.
- **Tests / validation:** No [skip ci] marker; code commit 4/4 in the batch after #301, intended to trigger run 48386121416. No local test execution claimed.
- **Follow-up:** #311 records run 48386121416 and its initial job state; inspect the terminal result before changing P6-12 or C-U3-7 status.

## Commit #311 — record mixed-source review evidence and exact-head CI

- **SHA:** [43d6e84ffb0b45993a59e0a3cd85b1088ea95288](https://github.com/silicon-valley-mafia/TDrive/commit/43d6e84ffb0b45993a59e0a3cd85b1088ea95288)
- **Message:** U3: record mixed-source review evidence and CI [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:29:05 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a completed 4/4 batch: #303 fresh-module Review/Immediate preference rehydration, #305 removed File stage not acquired from a mixed review, #308 clipboard FileList/items actually invoking the shared importer, and #310 selective URL/File/data-URI review confirmation. It records exact-head run 48386121416 on #310, with 11 jobs created and no initial failures; frontend, Linux, Browser, Android, Windows, bindings, race and static jobs were active, while iOS, Darwin and WebKit were queued.
- **Root cause / motivation:** Preserve the exact code-head/CI association for the expanded C-U3-7 test batch.
- **Status:** **Documentation only.** At this commit's first poll the workflow was still active; there is no terminal pass result here.
- **Classification:** CI handover; requirement-evidence tracking.
- **Pros:** Lists the four code commits covered and keeps queued Apple/WebKit distinct from running checks.
- **Cons / risks:** Initial no-failure poll is not a completed CI result; C-U3-7/P6-12 should remain unclosed until a terminal result and matrix update are inspected.
- **Tests / validation:** [skip ci]. Run 48386121416 was created on exact SHA e8e7530; first poll reports 11 jobs and no failures, with multiple core jobs still in progress and Apple jobs queued.
- **Follow-up:** Inspect later source logs/reviewer notes for run 48386121416's terminal status, update the requirements matrix only with verified evidence, and continue the ordered U3/F1 workflow.


## Commit #312 — update SPEC-MATRIX for mixed review and clipboard File paste

- **SHA:** [99de275a2075815ecf9a5ad8b0c4969eee0f43ca](https://github.com/silicon-valley-mafia/TDrive/commit/99de275a2075815ecf9a5ad8b0c4969eee0f43ca)
- **Message:** U3: mark mixed review and clipboard paste requirements tested [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:35:31 UTC
- **Files:** .review/SPEC-MATRIX.md only.
- **Code changes:** Changes P6-12 from C to T and records the mixed-source review evidence: tests for removed File never acquired, selective URL/File/data-URI review confirmation, appending another dropped File to the active modal, settings default/restart persistence, and exact-head run 48386121416 Tests/frontend success on e8e7530. Changes P6-13 from U to T, citing the FileList and item-only clipboard File paste test reaching the importer and the same exact-head frontend run.
- **Root cause / motivation:** Consolidate the completed frontend proof for user review of mixed batches and clipboard image/file paste, rather than leaving rows incomplete despite new behavioral coverage.
- **Status:** **Requirements matrix updated to T.** This is a review-only matrix change; implementation and tests were committed in #303/#305/#308/#310.
- **Classification:** Requirements traceability; evidence closure; documentation.
- **Pros:** Names concrete tests and ties them to a specific head/run; distinguishes P6-12 mixed review from P6-13 clipboard File paste.
- **Cons / risks:** The evidence is for the frontend Tests/frontend job; platform lanes on run 48386121416 were still running or queued in the contemporaneous log, so T here means the frontend requirement has demonstrated test evidence, not that every platform is green.
- **Tests / validation:** [skip ci]. Source log #313 reports Tests/frontend and Browser green on run 48386121416; other jobs had not all completed.
- **Follow-up:** #313 records the exact CI state; #314 records the C-U3-7/R-U3-3 closeout and transitions to Phase F1.

## Commit #313 — record mixed-review verification and stale-drag completion

- **SHA:** [f662e949937c6fe16dfbc178a8745d70962dc191](https://github.com/silicon-valley-mafia/TDrive/commit/f662e949937c6fe16dfbc178a8745d70962dc191)
- **Message:** U3: record mixed review and stale drag verification [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:37:08 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #312's matrix change and marks C-U3-7 and R-U3-3 complete at frontend scope on exact-head run 48386121416 / SHA e8e7530. It records Tests/frontend success (typecheck, lint, full coverage, build, Go tests/vet) and Browser contracts success. Android, bindings, race and static/vulnerability were also green; Linux, Windows and Darwin were active; iOS and WebKit queued. It documents mixed source review behavior and tests, with a reminder that the overall platform matrix was not yet complete.
- **Root cause / motivation:** Preserve concrete evidence for the U3 workstream and stop treating tested frontend requirements as unresolved.
- **Status:** **Documentation-only closeout for C-U3-7 and R-U3-3 frontend scope.** It does not assert all platforms passed.
- **Classification:** Requirement closure; CI handover; bug-hunt summary.
- **Pros:** Provides test names, exact head/run and a structured summary of cleanup, capacity, destination ownership, clipboard, editor boundaries and internal drag filtering.
- **Cons / risks:** Native browser-tab/physical OS drag delivery remains a manual verification requirement; iOS/WebKit were queued and Linux/Windows/Darwin active at the stated poll.
- **Tests / validation:** [skip ci]. Exact-head run 48386121416 on e8e7530: Tests/frontend PASS; Browser PASS; Android, bindings, race, static/vulnerability PASS; Linux, Windows, Darwin active; iOS/WebKit queued.
- **Follow-up:** #314 expands the closeout note and specifies Phase F1 as the next work item; implement URL preflight test-first through existing pinned transport and SSRF policy.

## Commit #314 — record C-U3-7/R-U3-3 closeout and transition to Phase F1

- **SHA:** [a3b1cd73855ea8e49115f5edc43f9c1fd36917b9](https://github.com/silicon-valley-mafia/TDrive/commit/a3b1cd73855ea8e49115f5edc43f9c1fd36917b9)
- **Message:** U3: record review and stale drag completion
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:38:10 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Expands the U3 closeout. Lists the six owner-required mixed review behaviors (default Review, confirm-time acquisition, removal/cancel cleanup, Immediate mode, restart persistence, appended drops), additional mixed URL/File/data-URI selective confirmation, clipboard FileList/items import path, editable/disabled target edges, private marker precedence and Wails runtime cancellation attribution. Records P6-12/P6-13 T in SPEC-MATRIX and R-U3-3 tests for stale dragState URL handling. It attributes exact-head frontend success to run 48386121416 on e8e7530, while noting other platform lanes were active/queued.
- **Root cause / motivation:** Close out the completed U3 workstream with evidence and hand over the next planned phase.
- **Status:** **Documentation-only closeout and phase transition.** C-U3-7/R-U3-3 are marked DONE for the frontend evidence scope; the wider cross-platform / native drag matrix is not marked fully green.
- **Classification:** Workstream closeout; defect review summary; phase handover.
- **Pros:** Captures review state, tests and follow-up in one durable source log entry; explicitly distinguishes tested frontend behavior from manual native platform verification.
- **Cons / risks:** Native WKWebView/WebKitGTK drag delivery remains owner-manual; some CI jobs were still pending/queued in the snapshot. The AppImage apt retry remains an owner decision because the Dockerfile was unchanged from master.
- **Tests / validation:** [skip ci]. Run 48386121416 on e8e7530: frontend/Browser successful and several other lanes green; Linux/Windows/Darwin active; iOS/WebKit queued in the 19:36 UTC poll.
- **Follow-up:** Phase F1 is next: inspect backend URL downloader ownership and introduce httptest coverage for metadata classification, timeouts and SSRF non-contact before implementing through the shared pinned transport/dialer.


## Commit #315 — add the test-first URL preflight contract

- **SHA:** [17184926275105ee65d1e8ab7715c08e5655c281](https://github.com/silicon-valley-mafia/TDrive/commit/17184926275105ee65d1e8ab7715c08e5655c281)
- **Message:** F1: add test-first URL preflight baseline [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:43:47 UTC
- **Files:** backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Adds URLImportPreflightState values valid, unknown-size, invalid, unsupported-scheme, unsafe, inaccessible and too-large, plus a result structure containing URL, state, suggested name, content type and size. Adds a Resolve method as an intentionally incomplete stub returning invalid. Adds httptest cases for HEAD metadata without body acquisition, fallback to GET Range bytes=0-0 when HEAD is refused, unsupported/invalid URLs, private DNS rejection without dialing, HTTP failures, oversized content and redirect-to-private-address revalidation.
- **Root cause / motivation:** Begins Phase F1 by defining a metadata-only validation stage before a user confirms a URL import. The review UI needs size/name/type and per-URL classifications without staging the content.
- **Status:** **Test-first scaffold, not a working implementation.** Resolve deliberately returns invalid and the tests are expected to fail behaviorally until later implementation commits.
- **Classification:** Backend API contract; SSRF defense; test-first design.
- **Pros:** Establishes the result vocabulary and security-sensitive behavior with local httptest servers and injected resolver/dialer; explicitly tests that unsafe private addresses are never contacted.
- **Cons / risks:** Result naming and fallback semantics still need to align with shared HTTP transport, redirect handling and frontend bindings. This commit itself performs no network preflight.
- **Tests / validation:** [skip ci]. New Go tests cover HEAD, Range fallback, URL classification, private DNS, HTTP failure, size cap and private redirect. No passing test result claimed.
- **Follow-up:** #316 adds a timeout configuration; #317 covers unknown size, DNS failure and timeout; #319 adds bounded ResolveMany scheduling.

## Commit #316 — define a ten-second per-URL preflight timeout

- **SHA:** [fcde60122d9c6fbe3c788efd2c69644ac75fa33e](https://github.com/silicon-valley-mafia/TDrive/commit/fcde60122d9c6fbe3c788efd2c69644ac75fa33e)
- **Message:** F1: pin per-URL preflight timeout contract [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:45:05 UTC
- **Files:** backend/services/file/url_download.go only.
- **Code changes:** Adds urlDownloadPreflightTimeout = 10 seconds and a PreflightTimeout field to URLDownloader. The Resolve method remains a deliberately incomplete stub.
- **Root cause / motivation:** A metadata endpoint may stall even before download begins; each URL needs a bounded independent preflight budget.
- **Status:** **Configuration contract only.** No functional timeout is enforced in the stub yet.
- **Classification:** Backend timeout policy; test configuration.
- **Pros:** Separates the short preflight budget from longer download overall and connection/header/idle timeouts.
- **Cons / risks:** The constant/field are not effective until Resolve actually creates and enforces a per-URL deadline; callers must handle cancellation consistently.
- **Tests / validation:** [skip ci]. No new tests in this commit.
- **Follow-up:** #317 tests timeout, DNS failure and unknown size; implementation must apply the configured timeout.

## Commit #317 — test unknown-size, DNS-failure and preflight timeout results

- **SHA:** [f76e24e08b2405c9dff6b9fff34e3517dde80f8d](https://github.com/silicon-valley-mafia/TDrive/commit/f76e24e08b2405c9dff6b9fff34e3517dde80f8d)
- **Message:** F1: test unknown-size and preflight failure states [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:45:39 UTC
- **Files:** backend/services/file/url_download_test.go only.
- **Code changes:** Adds a failing DNS resolver helper; tests a successful HEAD response with no Content-Length and requires unknown-size with Size=-1 rather than silently treating the length as zero; tests DNS resolver errors classified as inaccessible; tests an injected 30ms preflight timeout is bounded and classified inaccessible.
- **Root cause / motivation:** UI must distinguish unknown length from a zero-byte resource, and DNS/deadline failures need deterministic per-URL states rather than hanging or reporting a false size.
- **Status:** **Regression tests added against the test-first stub.** They describe intended behavior but are not proof of implementation.
- **Classification:** Backend error-state semantics; timeout and metadata validation tests.
- **Pros:** Explicitly tests the important ambiguity around absent Content-Length and deterministic timeout behavior.
- **Cons / risks:** The timeout regression only checks overall elapsed time and returned classification; later implementation should also preserve context cancellation and response-body cleanup.
- **Tests / validation:** [skip ci]. No local Go test result claimed.
- **Follow-up:** #318 records the red test-first phase; #319 adds bounded parallel batch semantics.

## Commit #318 — record Phase F1 test-first batch state

- **SHA:** [eb6a63503aab206b493001a29aad385db39afe17](https://github.com/silicon-valley-mafia/TDrive/commit/eb6a63503aab206b493001a29aad385db39afe17)
- **Message:** F1: record test-first preflight batch state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:47:26 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #315–#317 as the first three code commits in an F1 test-first batch: preflight result contract and SSRF/metadata tests, 10-second timeout configuration, and unknown-size/DNS/timeout tests. States Resolve/ResolveMany are intentionally incomplete scaffolds and this is a red baseline, not a feature-complete implementation. It records the previous U3 run 48386121416 on e8e7530 as frontend, Browser, Android, bindings, race, static/vulnerability, Linux and Windows green, with Darwin still building and iOS/WebKit queued at the poll.
- **Root cause / motivation:** Keep F1's test-first sequencing and one-run-per-four-code-commits budget explicit.
- **Status:** **Documentation only.** F1 implementation is not complete.
- **Classification:** Phase handover; CI cadence; test-first status.
- **Pros:** Prevents the scaffold from being mistaken for functional preflight and keeps the test-first strategy explicit.
- **Cons / risks:** The cited U3 CI snapshot still had platform jobs active or queued; no newer workflow triggered for F1 yet.
- **Tests / validation:** [skip ci]. No product changes in this log entry.
- **Follow-up:** #319 adds an order-preserving batch resolver test that requires exactly four concurrent requests; then inspect red CI before implementation.

## Commit #319 — add a four-worker concurrency contract for multi-URL preflight

- **SHA:** [0b7dfd633aa3b092cf40da44c10aa18d86b1a7b8](https://github.com/silicon-valley-mafia/TDrive/commit/0b7dfd633aa3b092cf40da44c10aa18d86b1a7b8)
- **Message:** F1: test bounded multi-URL preflight scheduling
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:51:50 UTC
- **Files:** backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Introduces ResolveMany as a sequential stub that preserves input order. Adds a concurrent httptest regression for eight URLs; it counts active requests and requires exactly four simultaneous metadata requests, all eight requests completed, and results returned in original input order.
- **Root cause / motivation:** Multi-URL review needs bounded parallel preflight rather than unbounded fan-out or a slow sequential waterfall. The intended bound is four concurrent metadata requests.
- **Status:** **Test-first concurrency contract; stub deliberately fails.** ResolveMany currently loops sequentially and therefore cannot reach the required concurrency of four.
- **Classification:** Backend scheduling contract; bounded concurrency; order-preserving batch API.
- **Pros:** Tests the actual active request ceiling and verifies input/result order, not merely a semaphore constant.
- **Cons / risks:** Exact concurrency equality relies on the test server's timed overlap; implementation must handle cancellation and preserve a result for every input when individual preflights fail.
- **Tests / validation:** This is code commit 4/4 and omits [skip ci], triggering the F1 red-baseline workflow. No passing test result claimed.
- **Follow-up:** Inspect the exact-head CI failures from the deliberately incomplete Resolve/ResolveMany stubs; implement preflight using existing pinned URL dialing/redirect validation and a bounded four-worker scheduler in the next batch.


## Commit #320 — record F1 session recovery and red-baseline CI

- **SHA:** [d6c3c9d3676dc88b0071e94ff3bb3ab1be540b47](https://github.com/silicon-valley-mafia/TDrive/commit/d6c3c9d3676dc88b0071e94ff3bb3ab1be540b47)
- **Message:** F1: record session-start recovery state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 19:54:20 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the F1 test-first batch as 4/4 code commits: #315 preflight result states and HEAD/Range/SSRF tests, #316 the 10-second timeout field, #317 unknown-size/DNS/deadline tests, and #319 the four-concurrent ResolveMany requirement. Records run 48390911292 on #319 as in progress across frontend, Browser, race, bindings, static, Android, Linux and Windows, with Darwin/iOS/WebKit queued. It also records that the prior U3 run 48386121416 had completed the non-Apple core lanes.
- **Root cause / motivation:** Recover the branch/workflow context at the point the deliberately incomplete preflight scaffold was pushed.
- **Status:** **Documentation only.** Resolver and batch scheduler are still stubs in the test-first baseline.
- **Classification:** Session recovery; CI handover; test-first batch status.
- **Pros:** Distinguishes the F1 red baseline from a working feature and records which lanes were still running.
- **Cons / risks:** It reports only a point-in-time run state; no local Go/frontend pass is claimed.
- **Tests / validation:** [skip ci]. Run 48390911292 is tied to #319; later log entries #321/#322 explain the expected red result.
- **Follow-up:** #321 records the implementation and source push context; #323 implements the shared pinned transport and metadata resolver.

## Commit #321 — record backend preflight implementation batch and test-first CI findings

- **SHA:** [ada6982d5714d9d909bf8d07df0bc7e235d9a759](https://github.com/silicon-valley-mafia/TDrive/commit/ada6982d5714d9d909bf8d07df0bc7e235d9a759)
- **Message:** F1: record backend preflight batch state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:09:08 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records a local backend implementation batch that extracts one shared pinned/redirect-validating HTTP client for Download and Resolve; implements HEAD and ranged GET fallback; classifies preflight outcomes; caps ResolveMany at four workers while preserving input order; adds a cancellable batch context that does not consume normal item/byte quota; and adds the App.ResolveURLImports bridge with destination and 20-item checks. It states frontend adapter, review modal integration, state display and confirm gating are still outstanding. It records run 48390911292 on the test-first head as failing only the expected Resolve/ResolveMany scaffold cases in Linux, Windows, frontend and race jobs; generated bindings, static/vulnerability, Android and Browser contracts passed. Darwin/iOS/WebKit remained queued.
- **Root cause / motivation:** Hand over the implementation state and explain why the intentionally incomplete scaffold run was red before moving into the production implementation batch.
- **Status:** **Documentation only.** Describes local implementation work and pending push; it does not itself contain code. F1 remains incomplete because frontend integration is still missing.
- **Classification:** Implementation handover; CI failure analysis; API integration planning.
- **Pros:** Enumerates the backend responsibilities and clarifies that preflight uses a separate batch context without consuming normal transfer quota.
- **Cons / risks:** The implementation is described as locally committed/awaiting push in this log; do not treat the claims as tested until the rebased code head receives CI. Frontend state display and confirmation gating are not implemented yet.
- **Tests / validation:** [skip ci]. Run 48390911292: expected scaffold assertions fail; Browser, Android, generated bindings and static/vulnerability pass; other listed core jobs fail on the expected preflight scaffold tests; Apple lanes queued.
- **Follow-up:** #322 corrects SHA references after rebase; #323 contains the shared transport and resolver production diff; subsequent commits expose the backend bridge to the frontend.

## Commit #322 — correct rebased backend batch SHA references

- **SHA:** [f06b1445ed24692a3a0d976682ae160d61bec69c](https://github.com/silicon-valley-mafia/TDrive/commit/f06b1445ed24692a3a0d976682ae160d61bec69c)
- **Message:** F1: correct rebased backend batch SHAs [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:09:45 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Corrects the four backend implementation commit identifiers after rebase. It states that the actual authoritative code sequence is now 73c47e46 (shared transport + Resolve), bd7bfc4 (four-worker ResolveMany), eb0ca54 (batch context + quota test), and 17e91a8 (App bridge). The previous log entry's pre-rebase identifiers are superseded.
- **Root cause / motivation:** Preserve reproducible commit references after the implementation batch was rebased onto the latest state-log commit.
- **Status:** **Documentation only.** No application code changed.
- **Classification:** Rebase bookkeeping; provenance correction.
- **Pros:** Prevents stale pre-rebase SHAs from being used in later CI/audit handovers.
- **Cons / risks:** The log's four implementation commits are described by short SHAs; later source commit #323 includes the first implementation and should be traced against the full commit history.
- **Tests / validation:** [skip ci]. No tests changed; this is a record correction.
- **Follow-up:** #323 contains the pushed shared-client/Resolve implementation. Later run evidence must attach to the rebased exact head, not the pre-rebase scaffold.

## Commit #323 — implement metadata preflight using the shared pinned URL HTTP client

- **SHA:** [e97ebc3ef47d5b46a715350107d9e3ef2fd65eb5](https://github.com/silicon-valley-mafia/TDrive/commit/e97ebc3ef47d5b46a715350107d9e3ef2fd65eb5)
- **Message:** F1: share pinned URL transport and resolve metadata [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:12:18 UTC
- **Files:** backend/services/file/url_download.go only.
- **Code changes:** Replaces the invalid Resolve stub with metadata-only HTTP preflight. It trims and validates URLs, enforces the URL length bound, accepts only HTTP/HTTPS, rejects credentials/opaque/hostless URLs and direct private IP literals, applies a per-URL timeout, and issues HEAD first. If HEAD returns 405/501, it falls back to GET with Range bytes=0-0. It classifies inaccessible HTTP/network errors, blocked/too-many-redirects as unsafe, known oversized objects as too-large, absent size as unknown-size, and otherwise valid. It extracts a safe filename from Content-Disposition/URL and content type from headers. A ranged response parses total representation size from Content-Range rather than mistaking the one-byte Content-Length for the full size.
- **Shared transport:** Refactors Download to use a newHTTPClient helper also used by Resolve. The transport disables proxies and compression, resolves DNS through the configured resolver, rejects the entire DNS answer set if any IP is not public, dials the vetted IPs directly, validates redirects before following, caps redirects, strips credentials on redirect, and closes idle connections via a returned cleanup function.
- **Root cause / motivation:** Implements the Phase F1 backend preflight contract while ensuring metadata inspection and actual download share the same SSRF-resistant dial/redirect policy. Prevents policy drift between validation and subsequent acquisition.
- **Status:** **Production backend preflight implemented.** Multi-URL worker scheduling, batch context and app bridge are recorded in the following implementation commits/rebase logs; frontend state/confirm wiring remains incomplete.
- **Classification:** Backend feature; SSRF hardening; HTTP transport refactor; metadata resolver.
- **Pros:** Reuses the pinned DNS/redirect transport instead of inventing a second network policy; HEAD avoids body acquisition; bounded Range fallback obtains total size; private redirect targets are revalidated before the next dial; result states distinguish unknown size from zero.
- **Cons / risks:** Preflight remains subject to server variability: servers can misreport Content-Length/Content-Range or change metadata between preflight and download. A ranged fallback must be carefully closed without downloading more than necessary. The helper still relies on transport policy and configured resolver correctness. This commit does not implement the frontend review UI or its confirm gating.
- **Tests / validation:** [skip ci]. Implements the HEAD/Range, private DNS/redirect, classification and timeout contracts introduced in #315–#317. The preceding run 48390911292 tested only the deliberate stubs and is not evidence for this production implementation.
- **Follow-up:** Verify the rebased implementation with the next exact-head CI run; audit the four-worker ResolveMany scheduler, per-batch cancellation/quota behavior and App bridge in their own commits; then wire preflight to initial, typed and appended URL rows in the frontend.


## Commit #324 — implement four-worker ordered URL preflight

- **SHA:** [2da277c4afd1ad05abfcabc81bf8cc5575289fb2](https://github.com/silicon-valley-mafia/TDrive/commit/2da277c4afd1ad05abfcabc81bf8cc5575289fb2)
- **Message:** F1: cap URL preflight concurrency at four [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:12:37 UTC
- **Files:** backend/services/file/url_download.go; backend/services/file/url_download_test.go.
- **Code changes:** Replaces the sequential ResolveMany stub with a worker pool capped at four (or fewer when the batch contains fewer than four URLs). Each worker resolves a distinct input index, storing results at the same index to preserve order. The test is strengthened from a timing-based overlap to a deterministic first-wave barrier: it waits until exactly four requests are active before releasing the server, then verifies all eight requests complete, the maximum active count is exactly four, and results remain in input order.
- **Root cause / motivation:** Implements the multi-URL review requirement for bounded parallel metadata preflight, ensuring a batch doesn't issue unbounded concurrent requests or serialize all checks.
- **Status:** **Production scheduler implemented.** The shared metadata resolver arrives in #323; #324 adds bounded parallelism and deterministic coverage.
- **Classification:** Backend concurrency; ordered worker pool; resource bound.
- **Pros:** Enforces a hard four-worker cap; uses indexed result slots to preserve request order; makes the concurrency test deterministic with a barrier rather than relying on a sleep.
- **Cons / risks:** ResolveMany currently enqueues all indices before waiting; cancellation is observed inside each Resolve, but the feeder itself does not select on ctx cancellation. The worker result slots are safe because each worker owns a unique index, but caller-level cancellation semantics should be tested.
- **Tests / validation:** [skip ci]. The concurrency test checks request count, exact maximum concurrency and ordered results. No passing test output claimed here.
- **Follow-up:** #325 adds a batch-owned cancellable context without consuming transfer quota; #327 records the first implementation CI.

## Commit #325 — expose the active batch context without reserving quota

- **SHA:** [f245ddc2b295c001ae72fcb87dbffced8035feb2](https://github.com/silicon-valley-mafia/TDrive/commit/f245ddc2b295c001ae72fcb87dbffced8035feb2)
- **Message:** F1: expose cancellable preflight batch context [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:12:52 UTC
- **Files:** internal/app/url_import_budget.go; internal/app/url_import_budget_test.go.
- **Code changes:** Adds contextFor(id), which locks the budget, validates the active batch using activeLocked, and returns its context without incrementing item count or byte usage. Adds a test that verifies the context is initially live, no item/byte quota is reserved, ending the batch cancels the context, and requesting the context for the ended batch returns unavailable.
- **Root cause / motivation:** Preflight must be tied to the modal/review batch lifecycle and cancelled when that review closes, but checking metadata must not spend the acquisition quota before user confirmation.
- **Status:** **Batch context accessor implemented and unit test added.**
- **Classification:** Backend lifecycle; cancellation; quota accounting.
- **Pros:** Reuses existing batch cancellation ownership while keeping metadata preflight separate from confirmed acquisition accounting.
- **Cons / risks:** Callers must stop using a returned context once the batch ends; the accessor returns the underlying context and does not itself reserve or lock the batch for the duration of resolution.
- **Tests / validation:** [skip ci]. New test verifies live context, zero quota use, cancellation after EndURLImportBatch and unavailable lookup after end. No local test output claimed.
- **Follow-up:** #326 exposes the resolver through App; #327 records the combined backend push and exact-head CI state.

## Commit #326 — expose the batch-bound URL preflight API through App

- **SHA:** [d4bf9defd2c8da99b7429d8721c21b84d43c0496](https://github.com/silicon-valley-mafia/TDrive/commit/d4bf9defd2c8da99b7429d8721c21b84d43c0496)
- **Message:** F1: expose batch-bound URL preflight bridge
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:13:06 UTC
- **Files:** internal/app/app.go only.
- **Code changes:** Adds ResolveURLImports(rawURLs, expectedChannelID, batchID). Rejects batches exceeding the existing URL import item cap, rejects missing/changed active destination, obtains the active batch context without reserving acquisition quota, constructs the URLDownloader and calls ResolveMany. The method returns structured preflight results plus error to the Wails bridge.
- **Root cause / motivation:** Connects the downloader-level preflight to the application ownership boundary. The API must be bound to the review's active batch/destination so closing or switching the destination cannot let stale preflight continue as if still current.
- **Status:** **App bridge added.** The UI adapter/modal integration remains a separate outstanding task.
- **Classification:** Backend/App API; session binding; destination validation.
- **Pros:** Applies the existing max-item limit, validates the expected destination, and ties all preflight requests to the same cancellable batch context without charging acquisition quota.
- **Cons / risks:** The bridge itself creates a new downloader instance for each call; any shared injected resolver/test configuration must be passed or constructed consistently. Destination identity uses the active channel ID; folder-level destination identity is handled in the frontend/session layer.
- **Tests / validation:** This is the fourth code commit in the F1 backend batch and intentionally omits [skip ci], triggering run 48395097962 on exact head d4bf9de. No local Go test result claimed.
- **Follow-up:** #327 records push/CI state; #328 describes the frontend adapter and modal state machine still required.

## Commit #327 — record backend preflight push and exact-head CI state

- **SHA:** [08951cf73f6cfc50f35e797ef0d87b35909922a2](https://github.com/silicon-valley-mafia/TDrive/commit/08951cf73f6cfc50f35e797ef0d87b35909922a2)
- **Message:** F1: record backend preflight push and CI state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:14:06 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the actual remote branch head at d4bf9de after pushing four backend commits, and names the final rebased code SHAs for shared transport/Resolve, four-worker ResolveMany, batch context and the App bridge. Records exact-head run 48395097962 starting on d4bf9de; its first poll had Linux, Windows, Android, Browser, static/vulnerability, frontend, race and generated bindings in progress, with Darwin/iOS/WebKit queued.
- **Root cause / motivation:** Preserve the pushed implementation commit sequence and exact CI-run identity.
- **Status:** **Documentation only.** The first workflow poll is not a completed validation result.
- **Classification:** CI handover; rebase provenance; phase progress.
- **Pros:** Corrects previous local/rebased SHA references and ties CI to the exact fourth code commit.
- **Cons / risks:** No terminal CI state is given in this commit; frontend integration is still unfinished.
- **Tests / validation:** [skip ci]. Run 48395097962 is the first implementation run on d4bf9de; initial status only.
- **Follow-up:** #328 records frontend work and the generated-bindings blocker; inspect the later workflow outcome before considering backend F1 stable.

## Commit #328 — record frontend preflight batch handover and generated-bindings failure

- **SHA:** [e1857549ef2f49c22213565800fe2a0f5217d2e0](https://github.com/silicon-valley-mafia/TDrive/commit/e1857549ef2f49c22213565800fe2a0f5217d2e0)
- **Message:** F1: record frontend preflight batch handover [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:32:59 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records that a four-commit frontend/session batch was developed locally at 8318df1 on top of the then-remote d4bf9de state. The batch includes test-first modal status/confirm-gating cases, a typed preflight API model/wrapper, an independent cancellable preflight-session manager with tests that it does not cancel acquisition, modal preflight for initial/typed/appended URLs in groups of at most four, destination capture, and transfer/docs integration. It explicitly lists remaining exact-head CI, generated Wails bindings, translation sweep and additional verification.
- **Root cause / motivation:** Hand over frontend F1 integration work while preserving the generated-code and CI acceptance constraints.
- **Status:** **Documentation-only handover; frontend implementation is described as locally committed but not yet validated/pushed at this point.** F1 remains in progress.
- **Classification:** Frontend integration handover; generated-code/CI risk; phase state.
- **Pros:** Lists the complete intended frontend scope and states that generated files must be produced by the generator, never hand-edited.
- **Cons / risks:** Run 48395097962 on backend head d4bf9de had generated bindings failure because the new preflight DTO/state and ResolveURLImports changed expected generated output. Darwin/iOS/WebKit were queued in the referenced poll. The locally described frontend batch still needs a push, generated bindings regeneration and exact-head validation.
- **Tests / validation:** [skip ci]. The log reports run 48395097962: Tests/frontend, Browser, targeted race, Android, Linux, Windows and static/vulnerability passed; Generated bindings failed with a diff for the new Wails API/DTO; Darwin, iOS and WebKit queued. No local test output claimed.
- **Follow-up:** Inspect #329–#332 for frontend implementation commits, exact generated-binding output and workflow recovery; do not hand-edit generated bindings or mark F1 complete until all modal states and confirm gates are validated.


## Commit #329 — define modal preflight status and Queue-gating tests

- **SHA:** [c8b1fcb361b2111c545c381faa5a2f36a1483042](https://github.com/silicon-valley-mafia/TDrive/commit/c8b1fcb361b2111c545c381faa5a2f36a1483042)
- **Message:** F1: specify URL review preflight states and queue gates [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:34:43 UTC
- **Files:** frontend/src/ui/modals/url-import-modal-store.ts; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds optional preflightID and expectedChannelID to URLImportPayload. Introduces test mocks for resolveURLImports and adds modal tests for unsafe/too-large states disabling Queue, valid/unknown-size states allowing Queue, newly typed URLs being preflighted before Queue, and growing URL lists being requested in groups of at most four. Existing tests that open the modal are updated with a preflight session ID and expected channel ID.
- **Root cause / motivation:** Define the frontend contract for F1: each URL needs a resolved classification before confirm/Queue; unsafe and too-large entries must block queuing, while a valid or unknown-size item may proceed.
- **Status:** **Test-first modal contract.** This commit adds the payload fields and tests but no full modal implementation.
- **Classification:** Frontend state-machine contract; confirmation gating; preflight UX.
- **Pros:** Specifies the critical allowed/blocked states and enforces the same four-at-a-time batch limit as the backend.
- **Cons / risks:** Tests mock the API and do not prove cancellation on modal close, destination changes, or preflight-session isolation; separate session work follows.
- **Tests / validation:** [skip ci]. New DOM tests describe preflight status rendering, typed URL handling and batching. No passing result claimed.
- **Follow-up:** #330 adds the typed API wrapper/model; #331 tests independent preflight-session lifecycle; #333 implements the session manager.

## Commit #330 — add typed frontend URL preflight API and result validation

- **SHA:** [379db3ae9dc103ce5e812b8c764873fcd99b1301](https://github.com/silicon-valley-mafia/TDrive/commit/379db3ae9dc103ce5e812b8c764873fcd99b1301)
- **Message:** F1: expose validated URL preflight API [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:35:08 UTC
- **Files:** frontend/src/api/files.ts; frontend/src/modules/url-import-model.ts.
- **Code changes:** Adds URLImportPreflightState and URLImportPreflightResult types to the shared URL import model. Adds a ResolveURLImportsBinding signature and obtains the Wails App binding via Reflect.get. Exposes resolveURLImports(rawURLs, expectedChannelID, batchID), validates that the backend returns an array of exactly matching length, validates each state against the known state set and validates size as -1 or a nonnegative safe integer, then normalizes each result's URL from the corresponding original input rather than trusting returned URL text.
- **Root cause / motivation:** Give the modal a typed, defensive frontend API while avoiding unchecked backend bridge payloads and maintaining one result per request in order.
- **Status:** **Typed API adapter implemented.** This expects the generated binding for ResolveURLImports to be present; generated bindings were not hand-edited.
- **Classification:** Frontend API integration; runtime binding validation; data model.
- **Pros:** Validates state/size/result cardinality and maps results to original input ordering; centralizes the state vocabulary.
- **Cons / risks:** String coercion for result.name/content_type can normalize malformed values to empty strings rather than fail; API adapter relies on the generated Wails App binding existing at build time.
- **Tests / validation:** [skip ci]. No explicit new tests in this commit; #329 supplies modal tests using a mocked function.
- **Follow-up:** #331 adds session lifecycle tests; later generation CI must verify Wails bindings match the new API signature.

## Commit #331 — specify independent preflight session lifecycle

- **SHA:** [b323aa62ddf2b7907d54f596bac923c5078913f5](https://github.com/silicon-valley-mafia/TDrive/commit/b323aa62ddf2b7907d54f596bac923c5078913f5)
- **Message:** F1: specify independent preflight session lifecycle [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:35:40 UTC
- **Files:** internal/app/url_import_preflight_test.go (new).
- **Code changes:** Adds tests requiring distinct preflight session IDs, cancellation of only the selected session, continued liveness of another preflight session, no cancellation of the separate acquisition batch when one preflight session ends, inheritance of parent App cancellation, and rejection of empty/unknown/cancelled session IDs.
- **Root cause / motivation:** Metadata preflight has its own lifecycle; closing/replacing one modal must cancel only that modal's metadata requests and must not cancel confirmed acquisition or another open preflight session.
- **Status:** **Test-first lifecycle contract.** The manager implementation is added by #333.
- **Classification:** Backend lifecycle tests; cancellation isolation; session identity.
- **Pros:** Covers independent session cancellation, acquisition-batch isolation and app shutdown propagation.
- **Cons / risks:** These tests exercise the in-memory manager only; App bridge wiring and frontend lifecycle need separate integration tests.
- **Tests / validation:** [skip ci]. No local Go test output claimed.
- **Follow-up:** #332 records the split/recovery constraint; #333 adds the independent manager implementation.

## Commit #332 — record split integration recovery after large-file push blocker

- **SHA:** [827ce58a8c618702adc264f107bf93f1ae6fdd78](https://github.com/silicon-valley-mafia/TDrive/commit/827ce58a8c618702adc264f107bf93f1ae6fdd78)
- **Message:** F1: record split integration recovery plan [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:42:00 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records the F1 frontend/session batch position: #329 modal gate/status tests, #330 typed DTO/API adapter, #331 independent preflight lifecycle tests (3/4 code commits). It documents that a larger local integration commit was not pushed because a connector dry-run truncated roughly 60KB responses in large transfer TypeScript files and the connector's push guard denied the attempted push. It states the local integration commit was retained only for reference and no remote changes were made from it. The revised plan was to make #333 the fourth code commit by adding only the manager and tests, without new exported App methods, then wire App/session/UI integration in a separate batch.
- **Root cause / motivation:** Avoid incomplete or partial file mutations caused by truncation and stay within the CI trigger cadence.
- **Status:** **Documentation-only recovery plan.** The failed push attempt did not update the source branch; the fourth code change is deliberately split into a smaller self-contained commit.
- **Classification:** Workflow/process recovery; connector limitation; commit-splitting plan.
- **Pros:** Clearly records what was and was not pushed; prevents mistakenly treating the unpushed full integration as part of the source branch.
- **Cons / risks:** Large-file patch operations remain risky; follow-up work should use small server-side patches and verify final commit contents.
- **Tests / validation:** [skip ci]. No product code changed. The log attributes the previous run 48395097962 to backend head d4bf9de: frontend, Browser, targeted race, Android, Linux, Windows and static/vulnerability passed; generated bindings failed with the expected DTO/App API diff; Apple jobs were queued.
- **Follow-up:** #333 is the 4/4 isolated manager implementation; the next batch must add App begin/end/Resolve integration, frontend lifecycle, transfer and modal state wiring, then regenerate bindings through the official generator.

## Commit #333 — implement independent cancellable preflight-session manager

- **SHA:** [4637b875eacede98d82417ef0aec55efa74652b3](https://github.com/silicon-valley-mafia/TDrive/commit/4637b875eacede98d82417ef0aec55efa74652b3)
- **Message:** F1: add independent preflight session manager
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:42:28 UTC
- **Files:** internal/app/url_import_preflight.go (new).
- **Code changes:** Adds a manager that owns a map of opaque session IDs to context/cancel pairs. begin inherits a supplied parent context (or background), rejects an already-cancelled parent, generates a 128-bit random ID, prunes expired sessions and stores the new cancellable context. contextFor rejects empty, unknown or cancelled IDs and returns the live context. end removes the selected session under lock and cancels it after releasing the lock.
- **Root cause / motivation:** The existing acquisition budget owns one active upload batch and cannot be reused for multiple concurrent review modals without coupling their cancellation. F1 needs independent metadata preflight lifecycles that do not consume acquisition quota or cancel confirmed transfers.
- **Status:** **Manager implementation added.** App bridge wiring and frontend integration are still separate.
- **Classification:** Backend session manager; context lifecycle; cancellation isolation.
- **Pros:** Uses cryptographically random opaque IDs; locks map operations; gives each session an independent context and parent cancellation; ends only the requested session.
- **Cons / risks:** There is no explicit maximum active-session count; expired sessions are pruned on the next begin or context lookup rather than by a timer. Random ID generation errors are returned directly, with no fallback.
- **Tests / validation:** This is code commit 4/4 after #329–#331 and is the CI-triggering commit. The test-first cases are in #331. No local Go test result claimed.
- **Follow-up:** #334 records exact-head CI for the manager; next batch wires App APIs and frontend begin/end/preflight lifecycle without reusing the acquisition batch.


## Commit #334 — record independent preflight manager CI and next App wiring

- **SHA:** [6c39d76b0b581cbc103e99f1564459e0ac77932f](https://github.com/silicon-valley-mafia/TDrive/commit/6c39d76b0b581cbc103e99f1564459e0ac77932f)
- **Message:** F1: record independent preflight manager CI state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:43:14 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records F1 cycle 1 as 4/4 code commits, ending with #333's independent cancellable preflight manager. Records exact-head run 48400760419 starting on #333, with Browser, frontend, targeted race, Linux, Windows, Android and static/vulnerability in progress, while generated bindings, Darwin, iOS and WebKit were queued. It also preserves the earlier generated-bindings diff failure on run 48395097962.
- **Root cause / motivation:** Preserve the manager implementation's CI identity and begin the next App/frontend wiring cycle.
- **Status:** **Documentation only.** Run 48400760419 was still in progress at the first poll.
- **Classification:** CI handover; batch boundary; generated-bindings risk.
- **Pros:** Tracks the four-code-commit cadence and separates expected Wails binding failure from the new session-manager verification.
- **Cons / risks:** No terminal result for run 48400760419 is supplied by this entry; App methods still use the acquisition batch context until #335.
- **Tests / validation:** [skip ci]. No code changes. Initial run status only.
- **Follow-up:** #335 moves App preflight onto the independent manager; #338 records the frontend/API state and the resulting job failures.

## Commit #335 — bind App preflight APIs to independent review sessions

- **SHA:** [8c7a130008d242f250dea4b21b147607d7e1bed2](https://github.com/silicon-valley-mafia/TDrive/commit/8c7a130008d242f250dea4b21b147607d7e1bed2)
- **Message:** F1: bind URL preflight to independent review sessions [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:43:57 UTC
- **Files:** internal/app/app.go only.
- **Code changes:** Adds an App-owned urlImportPreflightSessions manager field. Adds BeginURLImportPreflight() bound to appContext(), EndURLImportPreflight(preflightID) to cancel only that review, and changes ResolveURLImports to use the independent preflight session context rather than the acquisition-budget batch context. The existing item cap and expected active channel check remain.
- **Root cause / motivation:** Resolves the lifecycle coupling introduced by #326: a metadata review must be cancellable independently of confirmed uploads and must not consume or cancel the transfer acquisition batch.
- **Status:** **App bridge lifecycle corrected.** Frontend wrappers and transfer/modal session lifecycle follow in later commits.
- **Classification:** Backend/App integration; independent session lifecycle; cancellation isolation.
- **Pros:** Separates review-time metadata requests from acquisition budget/cancellation; retains active-destination validation and max-item cap.
- **Cons / risks:** The commit changes the ResolveURLImports third argument from batchID to preflightID; frontend wrappers and generated bindings must be updated consistently.
- **Tests / validation:** [skip ci]. Session-manager unit tests are in #331; no exact-head result for this App change yet.
- **Follow-up:** #336 records App API progress; #337 updates frontend Begin/End/Resolve bindings and lazy binding access.

## Commit #336 — record App preflight bridge and exact manager CI state

- **SHA:** [3cca50686309200d822ec52776380e76bc85296f](https://github.com/silicon-valley-mafia/TDrive/commit/3cca50686309200d822ec52776380e76bc85296f)
- **Message:** F1: record App preflight bridge state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:45:27 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #335 as cycle 2 code commit 1/4 and states that ResolveURLImports is now tied to a separately cancellable preflight session. It records that run 48400760419 was still running on the earlier manager-only #333 head; that workflow does not include App commit #335. The next intended change is frontend API wrappers and required modal session identifiers.
- **Root cause / motivation:** Avoid attributing an existing CI run to code that was committed after its head.
- **Status:** **Documentation only.**
- **Classification:** CI handover; source-head provenance; integration sequence.
- **Pros:** Explicitly says run 48400760419 does not cover #335.
- **Cons / risks:** No test or CI evidence for #335 itself at this point.
- **Tests / validation:** [skip ci]. Run 48400760419 initial statuses are preserved for the earlier #333 head only.
- **Follow-up:** #337 implements frontend preflight session wrappers and lazy checked bindings; #338 records the new frontend state and the prior run's terminal failures.

## Commit #337 — expose independent preflight-session API wrappers in the frontend

- **SHA:** [c3a4db1a589e32d4b94b1b2b0757dd200bd7b6d7](https://github.com/silicon-valley-mafia/TDrive/commit/c3a4db1a589e32d4b94b1b2b0757dd200bd7b6d7)
- **Message:** F1: expose independent preflight API session bindings [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:54:03 UTC
- **Files:** frontend/src/api/files.ts only.
- **Code changes:** Changes ResolveURLImportsBinding's last argument from batchID to preflightID. Adds lazy checked binding getters for ResolveURLImports, BeginURLImportPreflight and EndURLImportPreflight; each rejects with a clear error if the App export is unavailable in the current build. Adds beginURLImportPreflight and endURLImportPreflight wrappers, validates the returned session ID, and routes resolveURLImports through the preflight session ID.
- **Root cause / motivation:** Connect the UI API to the independent backend preflight-session lifecycle without breaking tests that provide partial Wails binding mocks. Previous eager Reflect.get for the new export made import-time loading fail when a test mock did not contain ResolveURLImports.
- **Status:** **Frontend API wrapper implemented.** The modal payload/session wiring and generated binding output are separate remaining work.
- **Classification:** Frontend API integration; Wails binding compatibility; review-session lifecycle.
- **Pros:** Lazy checked lookups avoid module import failures in partial mocks; Begin/End/Resolve operations are exposed through typed wrappers.
- **Cons / risks:** Any flow that actually calls these wrappers requires the generated App binding and relevant test mocks; missing exports fail at call time by design.
- **Tests / validation:** [skip ci]. No explicit new tests in this commit; #338 records the prior workflow failure that motivated lazy binding access.
- **Follow-up:** #338 records API state; #339–#340 wire transfer session lifetime and tests.

## Commit #338 — record frontend preflight API adapter state and CI failure analysis

- **SHA:** [8b9583cbcc70632b0a21bc24a19f26d75e8925c8](https://github.com/silicon-valley-mafia/TDrive/commit/8b9583cbcc70632b0a21bc24a19f26d75e8925c8)
- **Message:** F1: record preflight API adapter state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 20:54:29 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records cycle 2 progress through #337: App Begin/End/Resolve methods use independent preflight sessions, and frontend Begin/End/Resolve wrappers are now added with lazy checked Wails binding getters. It records run 48400760419 on #333 as Browser, race, Linux, Windows, Android and static/vulnerability passing; Tests/frontend failed on expected preflight modal tests and import-time missing ResolveURLImports in partial Wails mocks; generated bindings failed due to expected Wails API diff; Darwin/iOS/WebKit remained queued. It notes that the run does not include later App/API commits.
- **Root cause / motivation:** Preserve the exact failing-run diagnosis and move on to transfer/session wiring without weakening test contracts.
- **Status:** **Documentation only.** Cycle 2 code commit 2/4; transfer lifecycle and modal gate/UI are still missing.
- **Classification:** CI failure handover; frontend integration state; generated-binding gate.
- **Pros:** Attributes failures to the actual tested head and identifies why eager binding lookup broke partial mocks.
- **Cons / risks:** The generated-binding failure is still expected until generation output is committed; Tests/frontend failures are not yet verified fixed on a later head.
- **Tests / validation:** [skip ci]. The recorded run 48400760419 was on #333, not #337. Browser/race/Linux/Windows/Android/static passed; frontend and generated bindings failed; Darwin/iOS/WebKit queued.
- **Follow-up:** #339 wires independent session start/end around the modal and transfer review lifecycle; #341 implements the modal preflight display/gating.


## Commit #339 — bind transfer review lifetime to independent preflight sessions

- **SHA:** [4b54830365cc3ecfda3e93873b7e269ff859a858](https://github.com/silicon-valley-mafia/TDrive/commit/4b54830365cc3ecfda3e93873b7e269ff859a858)
- **Message:** F1: bind URL review lifecycle to cancellable preflight sessions [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:04:16 UTC
- **Files:** frontend/src/modules/transfers.ts; frontend/src/modules/transfers.dom.test.ts; frontend/src/ui/modals/url-import-modal-store.ts.
- **Code changes:** The transfer review flow now starts BeginURLImportPreflight before opening the modal, passes the resulting preflightID plus the captured expectedChannelID in the modal payload, and calls EndURLImportPreflight in a finally block after confirm/cancel/close. The modal payload makes both fields required. It re-reads session.items immediately before opening so URL items appended while session creation is pending are included. Tests assert Begin/End calls and the destination-bound payload.
- **Root cause / motivation:** Complete the frontend lifecycle binding for the backend's independent preflight session. The review must own cancellation of metadata checks without ending or replacing the acquisition batch.
- **Status:** **Transfer lifecycle wired.** Modal preflight display/gating and full API behavior tests follow in #341.
- **Classification:** Frontend session lifecycle; cancellation; destination binding.
- **Pros:** Uses try/finally to end the review session; captures destination identity; handles an item appended while BeginURLImportPreflight is pending; keeps acquisition budget independent.
- **Cons / risks:** End failure is surfaced as a warning when the destination is still current; close/unmount races need to ensure the modal resolver settles and finally always executes. The session ID and destination are now required modal payload fields.
- **Tests / validation:** [skip ci]. Transfer test mocks and assertions cover Begin/End, captured destination and appended URL. No local test result claimed.
- **Follow-up:** #340 records lifecycle status; #341 adds modal status display and Queue gating.

## Commit #340 — record transfer review preflight-session lifecycle

- **SHA:** [491e14654ea2763df66a3590d7091d02ee7f4e9c](https://github.com/silicon-valley-mafia/TDrive/commit/491e14654ea2763df66a3590d7091d02ee7f4e9c)
- **Message:** F1: record transfer review session lifecycle state [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:04:47 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #339 as cycle 2 code commit 3/4, notes preflight session start/end and destination capture, and distinguishes run 48400760419 on the earlier manager-only #333 head from the subsequent transfer/API changes. It records the earlier run's frontend failures (the modal was not yet implemented and partial Wails mocks lacked the lazy binding behavior) and generated-bindings diff failure.
- **Root cause / motivation:** Keep exact CI head provenance and the four-code-commit counter aligned before the modal implementation.
- **Status:** **Documentation only.** #339 itself is not included in run 48400760419.
- **Classification:** CI handover; commit sequence; test plan.
- **Pros:** Clearly identifies the exact code head and remaining fourth commit scope.
- **Cons / risks:** No new CI evidence for the transfer lifecycle code; previous workflow results cannot validate it.
- **Tests / validation:** [skip ci]. Run 48400760419 is attributed to #333 only; frontend and generated bindings failed on then-current code.
- **Follow-up:** #341 is the fourth code commit: implement modal preflight scheduling, status/metadata rendering, stale-result invalidation, and Queue gating, with matching tests and architecture documentation.

## Commit #341 — implement modal preflight statuses, metadata display and Queue gating

- **SHA:** [3dbcf12862d14c84a48f335f1093befa9e4ee11c](https://github.com/silicon-valley-mafia/TDrive/commit/3dbcf12862d14c84a48f335f1093befa9e4ee11c)
- **Message:** F1: show URL preflight results and gate confirmation
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:15:35 UTC
- **Files:** docs/architecture/transfers-and-mounts.md; frontend/src/api.media.test.ts; frontend/src/modules/transfers.dom.test.ts; frontend/src/modules/transfers.ts; frontend/src/modules/url-import-model.test.ts; frontend/src/modules/url-import-model.ts; frontend/src/ui/modals/UrlImportModal.svelte; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds frontend API-level test coverage for Begin/Resolve/End preflight calls. Transfer tests cover a URL appended while session creation is pending. The URL parser now preserves syntactically parseable unsupported schemes as candidates for preflight, while still rejecting credentials and malformed lines. The modal uses per-review preflightID and expectedChannelID, queues new URL checks sequentially in groups of at most four, tracks pending/result state, ignores stale results after close/reopen via a generation/session guard, shows sanitized name, status, content type and size, and enables Queue only when every URL item is valid or unknown-size. It displays unsupported/unsafe/inaccessible/too-large states while keeping those rows visible but unconfirmable. Confirm callbacks substitute the resolver's safe display filename. It updates the prior help text to say name/type/size are checked before queuing.
- **Architecture documentation:** Adds a section explaining independent review sessions, HEAD then one-byte Range fallback, shared pinned DNS/redirect policy, four concurrent checks, ten-second deadlines, queueable states, stale result invalidation and the separation between metadata preflight and acquisition quota.
- **Root cause / motivation:** Completes frontend Phase F1 integration, making URL metadata and safety classification visible before acquisition and preventing unsafe or too-large links from entering the upload queue.
- **Status:** **Feature implementation pushed for CI; not yet validated in this commit.** The next log #342 records the exact-head workflow start; #343 records two code-related failures.
- **Classification:** Frontend feature; user-facing review state machine; security confirmation gate; architecture documentation.
- **Pros:** Implements preflight for initial and appended URLs; batches checks at <=4; blocks Queue until every URL has allowed state; invalidates stale results across review lifecycle; separates preflight context from transfer quota.
- **Cons / risks:** The component uses a native mutable Set for requestedURLs, which violates the repo's Svelte reactivity lint rule and is fixed in #344. The Wails generated bindings were not committed with this batch and CI later detects stale bindings. Resolver errors collapse to inaccessible; status UX depends on localized string support. Network metadata may change between preflight and actual download, so backend acquisition validation remains authoritative.
- **Tests / validation:** This is cycle 2 code commit 4/4 and omits [skip ci], triggering run 48407072354 on exact head. New tests cover status/gates, typed URL, four-item batches, appended URLs, stale-session response, unsupported schemes and API session lifecycle. The CI failure is documented in #343; no local Svelte/TypeScript run claimed.
- **Follow-up:** #342 records exact run/string additions; #343 records the SvelteSet lint blocker and precise generated-bindings diff. Fix lint and use generator-produced bindings only.

## Commit #342 — record modal preflight UI CI handover and localization strings

- **SHA:** [49f14b41ffd034a9d94035d96b45500532f3d79d](https://github.com/silicon-valley-mafia/TDrive/commit/49f14b41ffd034a9d94035d96b45500532f3d79d)
- **Message:** F1: record preflight UI CI handover and strings [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:16:23 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records cycle 2 code commit 4/4 at #341, remote PR head, and exact run 48407072354. At the first poll all 11 jobs were queued. Appends a Strings to localize section covering the updated name/type/size hint and status copy: Checking, Waiting for validation, Ready, Size unknown, Invalid URL, Unsupported URL scheme, Blocked for safety, Could not access URL, File is too large, and Type unknown.
- **Root cause / motivation:** Preserve the workflow trigger and identify every new user-facing string for localization.
- **Status:** **Documentation only.** Initial poll does not establish success or failure.
- **Classification:** CI handover; localization inventory.
- **Pros:** Ties the run to the exact modal head and inventories all status copy introduced by the UI.
- **Cons / risks:** All jobs were merely queued at this first poll; translation/catalog work and generated binding validation remain outstanding.
- **Tests / validation:** [skip ci]. Run 48407072354 created on #341; no results in this commit.
- **Follow-up:** #343 records code-caused CI failures and the exact generator output; #344 should use SvelteSet and apply generator-produced files.

## Commit #343 — record Svelte reactivity lint and generated-binding blockers

- **SHA:** [6b23e8156525bf3dfb0ba39a44278445c9438afb](https://github.com/silicon-valley-mafia/TDrive/commit/6b23e8156525bf3dfb0ba39a44278445c9438afb)
- **Message:** F1: record lint and generated binding blockers [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:19:27 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records two failures in run 48407072354 on #341. Tests/frontend job 148672133273: TypeScript and svelte-check passed with zero errors/warnings, but ESLint failed at UrlImportModal.svelte line 20, column 27 because requestedURLs used a mutable native Set instead of SvelteSet. Generated bindings job 148672133288 successfully ran Wails generator and found the committed bindings stale: exact generated output adds state/type entries in backend/services/file bindings and BeginURLImportPreflight, EndURLImportPreflight and ResolveURLImports exports in App bindings. Other lanes (Browser, Windows, Linux, static/vulnerability, targeted race, Android) were still active at the 21:18 poll; Darwin/iOS/WebKit queued.
- **Root cause / motivation:** Identify code-related blockers before declaring F1 validated and give exact corrective action.
- **Status:** **Documentation only.** The modal implementation exists, but exact-head CI is red on lint and generated bindings.
- **Classification:** CI failure analysis; generated-code drift; Svelte reactivity correction.
- **Pros:** Separates successful typecheck/svelte-check from ESLint failure and specifies the exact generated-binding change required.
- **Cons / risks:** Bindings must come from the generator's recorded diff, not manual edits. Other platform jobs were still in progress/queued; no full workflow result.
- **Tests / validation:** [skip ci]. Run 48407072354 on #341: TypeScript and svelte-check PASS; ESLint FAIL; generated bindings FAIL due stale generator output. Other lanes not terminal at the poll.
- **Follow-up:** After the commit-spacing window, #344 should replace requestedURLs with SvelteSet and commit only the exact generated three-file diff from job 148672133288; further preflight failure-state tests and validation follow.


## Commit #344 — fix Svelte reactivity lint and regenerate Wails bindings

- **SHA:** [da2a86efa6e3018b19e45e57aeeb94276ec7c2cd](https://github.com/silicon-valley-mafia/TDrive/commit/da2a86efa6e3018b19e45e57aeeb94276ec7c2cd)
- **Message:** F1: regenerate preflight bindings and fix reactive Set [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:26:04 UTC
- **Files:** frontend/bindings/TDrive/backend/services/file/index.ts; frontend/bindings/TDrive/backend/services/file/models.ts; frontend/bindings/TDrive/internal/app/app.ts; frontend/src/ui/modals/UrlImportModal.svelte.
- **Code changes:** Replaces the component's native mutable Set with SvelteSet from svelte/reactivity, resolving the Svelte reactivity lint rule. Applies the exact Wails generator output from run 48407072354: exports URLImportPreflightState and URLImportPreflightResult from backend file bindings and adds BeginURLImportPreflight, EndURLImportPreflight and ResolveURLImports App binding functions with generated call IDs.
- **Root cause / motivation:** Addresses both exact-head blockers recorded in #343: the new Set must be reactive under Svelte's lint rules, and generated Wails bindings must reflect the backend methods/result DTO.
- **Status:** **Lint and generated binding corrections applied.** This commit itself does not rerun the workflow; a following exact-head run is needed to verify the diff is current and compile succeeds.
- **Classification:** Lint correction; generated binding regeneration; F1 CI repair.
- **Pros:** Uses Svelte's reactive collection rather than disabling the lint rule; generated binding files are updated from the CI generator output rather than manually invented.
- **Cons / risks:** The generated enum contains a zero-value entry alongside the seven semantic states; frontend state validation intentionally uses the string union model. Future regeneration must preserve generator ordering and comments.
- **Tests / validation:** [skip ci]. The previous run 48407072354 supplied the generator diff and lint diagnostic; no local generator or lint success claimed here.
- **Follow-up:** #345 records the correction and remaining test scope; later commits add deterministic async modal assertions and other preflight regressions.

## Commit #345 — record SvelteSet and generated binding correction

- **SHA:** [14132e0f469d0a60a1b0ff280294b9eb10d32dd3](https://github.com/silicon-valley-mafia/TDrive/commit/14132e0f469d0a60a1b0ff280294b9eb10d32dd3)
- **Message:** F1: record SvelteSet and generated bindings fix [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-09 21:27:24 UTC
- **Files:** .review/AGENT-LOG.md only.
- **Code changes:** Records #344 as the first code commit in the next four-code-commit batch. It states that SvelteSet fixes the ESLint rule and that the exact three-file Wails generator diff from run 48407072354 was applied without unrelated binding changes. It records the earlier run's completed checks: TypeScript/svelte-check, Browser, Windows, Linux, Android, targeted race and static/vulnerability passed; ESLint failed on the Set and generated bindings failed on the three-file diff; Darwin/iOS/WebKit remained queued.
- **Root cause / motivation:** Preserve the correction provenance and the remaining preflight-state coverage plan.
- **Status:** **Documentation only.** #344 is not yet validated on a new exact head.
- **Classification:** CI handover; generated-code provenance; follow-up test plan.
- **Pros:** Keeps the generated-binding change tied to a specific CI-produced diff and does not claim the correction has passed.
- **Cons / risks:** The run being described predates #344, so it cannot validate the fix; more invalid/inaccessible UI tests and parser-state semantics remain in scope.
- **Tests / validation:** [skip ci]. No tests changed.
- **Follow-up:** Later test commits #347/#348 improve isolation and deterministic rendering; inspect the next workflow/commit sequence for the post-fix result.

## Commit #346 — delete the branch-local review/control directory

- **SHA:** [953e2fd8f4185d6ea46a1ed33eb646aae233a650](https://github.com/silicon-valley-mafia/TDrive/commit/953e2fd8f4185d6ea46a1ed33eb646aae233a650)
- **Message:** Delete .review directory
- **Author/date:** Deepesh J — 2026-12-09 21:37:30 UTC
- **Files:** Removes the entire .review directory, including AGENT-LOG.md, DIRECTIVE.md, PROMPT.md, README.md, REVIEW.md, SPEC-MATRIX.md and START-HERE.md (3,291 lines deleted in total).
- **Code changes:** No application code changes. The removal deletes the reviewer-owned phase directive, CI/process instructions, append-only reviewer feedback, rolling agent state, requirements/verification matrix and session-start guidance. The last retained directive defined F1–F10 followed by verification, adversarial bug hunt, translations, sweep and Phase Z; F2–F10 and Phase Z were not yet completed at this commit point.
- **Root cause / motivation:** The commit message states only the cleanup action. The removed README said the whole .review folder should be deleted in a final pre-merge commit, but the retained directive at the time still listed further feature phases and rigorous testing. No additional rationale is present in this diff.
- **Status:** **Documentation/process artifacts deleted; product status unchanged.** This does not complete the URL import feature or the remaining acceptance phases.
- **Classification:** Repository cleanup; review traceability deletion; process artifact removal.
- **Pros:** Removes agent/reviewer scaffolding from the product branch, consistent with the README's stated eventual cleanup requirement.
- **Cons / risks:** Appears premature relative to the retained directive's own exit criteria: the directive still required F2–F10, verification, bug hunt, translations, and Phase Z. It also removes the branch's source of truth for CI decisions, review findings, requirement statuses and session handovers. Future auditing must rely on preserved commit history and external documentation rather than current .review files.
- **Tests / validation:** The commit changes only .review documentation and has no [skip ci] marker. No test result or workflow association is supplied in this diff; do not infer product validation from the deletion.
- **Follow-up:** Preserve the deleted directive/matrix snapshot in the documentation repository (this audit already summarizes its phases and baseline counts); continue auditing feature commits rather than treating cleanup as approval/readiness. Owner-only merge/approval restrictions remain unchanged.

## Commit #347 — reset the preflight resolver mock between modal tests

- **SHA:** [5a0cab74330058dffb0c69cb43dcb441f0334dc2](https://github.com/silicon-valley-mafia/TDrive/commit/5a0cab74330058dffb0c69cb43dcb441f0334dc2)
- **Message:** test: reset the preflight resolver mock between modal tests [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:05:35 UTC
- **Files:** frontend/src/ui/modals/url-import-modal.dom.test.ts only.
- **Code changes:** Adds apiMocks.resolveURLImports.mockReset() in beforeEach before installing the default valid-result mock implementation.
- **Root cause / motivation:** A resolver mock implementation or queued one-time response can leak from one modal test into the next, making cases order-dependent or causing an unintended response to be reused.
- **Status:** **Test isolation correction.** No production code changed.
- **Classification:** Test hygiene; mock lifecycle.
- **Pros:** Clears prior calls/implementations/one-shot responses before configuring the known default behavior.
- **Cons / risks:** Reset must continue to precede the default mock implementation; it does not repair any production behavior.
- **Tests / validation:** [skip ci]. One-line test setup change; no test execution result included.
- **Follow-up:** #348 fixes assertions that checked rendered state before Svelte had completed the UI update.

## Commit #348 — wait for Svelte preflight state rendering in DOM tests

- **SHA:** [8d386f540ded20c617ef4e240bb425e1c5da156f](https://github.com/silicon-valley-mafia/TDrive/commit/8d386f540ded20c617ef4e240bb425e1c5da156f)
- **Message:** test: wait for preflight state to render before asserting it [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:07:35 UTC
- **Files:** frontend/src/ui/modals/url-import-modal.dom.test.ts only.
- **Code changes:** Replaces immediate DOM assertions for unsafe, too-large, valid, unknown-size, typed URL, appended URL, stale-response and unsupported-scheme labels with vi.waitFor assertions. The tests already waited for resolveURLImports invocation; this patch also waits for Svelte's asynchronous state update/render before querying data-state text.
- **Root cause / motivation:** The API mock can be called before the Svelte component has applied the asynchronous result to reactive state and rerendered. Immediate DOM assertions raced that render.
- **Status:** **Test timing/oracle correction.** Production code unchanged.
- **Classification:** Async DOM test reliability; Svelte rendering synchronization.
- **Pros:** Waits on the visible UI contract rather than assuming that API invocation and DOM update happen in the same tick.
- **Cons / risks:** vi.waitFor can still time out if the production state transition is genuinely broken; it should not be used to mask a missing render. No new user-visible behavior is added.
- **Tests / validation:** [skip ci]. Six categories of status rendering assertions now wait for the expected result; no local test execution claimed.
- **Follow-up:** Inspect subsequent CI results and code commits after #348; note that .review was deleted in #346, so branch-local directive and CI log evidence no longer advance after that point.

## Commit #349 — extend downloader for platform metadata, aria2c and resumable HTTP

- **SHA:** [815b11d3d2a44e09381cc7f2b9548f025acf3f3c](https://github.com/silicon-valley-mafia/TDrive/commit/815b11d3d2a44e09381cc7f2b9548f025acf3f3c)
- **Message:** feat: route URL import through platform resolvers, aria2c and resumable Go HTTP [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:18:32 UTC
- **Files:** backend/services/file/url_download.go.
- **Code changes:** Extends URLImportPreflightResult with platform, media and message fields. Adds controls for aria2c threshold/disable switch, X syndication disable switch and test-only endpoints/work directories. Resolve recognizes X/Twitter and YouTube URL shapes and routes platform URLs to a platform resolver. A direct page with text/html or XHTML can also be offered to yt-dlp when available. Refactors newHTTPClient to use the shared policyDialer. Download now uses private staging-directory creation, optionally hands large range-capable files with validators to aria2c, rejects HTML output and reports final size/progress. Go HTTP download attempts Range + If-Range resume after transient interruption when the source advertises ranges and a validator; it allows up to three resume attempts and one full restart if the representation changes, with length checks, idle timeout, byte cap, sync and cleanup.
- **Root cause / motivation:** Expand direct-file URL import into a common acquisition framework that can use platform resolution, parallel download tools and resilient HTTP streaming while preserving the existing public-address dial policy.
- **Status:** **Major production implementation, initially untested in this commit.** Platform resolvers and tool execution arrive in #350; focused tests are added in #352; subsequent commits harden the egress proxy, tool lifecycle and byte accounting.
- **Classification:** Backend feature; download reliability; platform routing; SSRF policy reuse.
- **Pros:** Direct download and preflight now share the pinned policy dialer; resumes avoid restarting large downloads after short network drops; changed representations restart rather than blindly append; aria2c only takes ownership when the server supplies range support and a validator.
- **Cons / risks:** An aria2c failure currently fails the item rather than transparently falling back to Go HTTP; this may reduce robustness. The Last-Modified-only resume path deserves a close validator comparison audit in addition to ETag verification, because If-Range behavior is ultimately server-enforced. Platform and aria2c paths materially expand the threat surface and need explicit tool/network tests. The UI's F1-only direct-file preflight still lacks platform-media selection at this point.
- **Tests / validation:** [skip ci]. No tests changed here. #352 adds resume and platform resolver tests; do not infer that this large implementation passed before those tests ran.
- **Follow-up:** #350 adds platform resolvers, external acquisition owners and authenticated policy proxy; #352 adds tests for resumability, X/YouTube parsing and proxy policy.

## Commit #350 — add platform resolvers, helper tools, egress proxy and acquisition owners

- **SHA:** [41e1f4ad4c8e5c7c8f3afeb232ee531cf9096d13](https://github.com/silicon-valley-mafia/TDrive/commit/41e1f4ad4c8e5c7c8f3afeb232ee531cf9096d13)
- **Message:** feat: platform URL resolvers, policy egress proxy and external acquisition owners [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:19:09 UTC
- **Files:** Adds backend/services/file/url_acquire.go (700 lines), url_egress_proxy.go (334), url_media.go (1,005), url_tools.go (383), url_tools_unix.go and url_tools_windows.go.
- **Code changes:** Implements X/Twitter status recognition and an unofficial X syndication resolver; accepts only HTTPS media hosted under twimg.com, parses photos and MP4 variants, and falls back to yt-dlp when syndication data is unavailable. Adds yt-dlp metadata parsing for YouTube and generic pages, normalizes muxed/separate video+audio/audio-only variants, excludes DRM/storyboards/live/upcoming streams, and marks merge-required formats unavailable when FFmpeg is absent. Re-resolves the page at acquisition time and selects a media/format by opaque IDs; signed CDN URLs are not exposed to the frontend. Adds three acquisition owners: TDrive Go HTTP, aria2c for qualifying large direct files, and yt-dlp for platform streams. Adds an authenticated loopback HTTP/CONNECT proxy whose outbound dials reuse the same public-IP policy; external tool environment strips ambient proxy variables and passes proxy credentials through private config files. Tool discovery checks explicit TDRIVE_*_PATH overrides, PATH and known install directories, probes versions, caches results, caps tool concurrency at three, bounds stdout/stderr, and uses argument vectors rather than a shell. Adds private temporary workspaces, watchdog checks for staging size/cache headroom/batch budget, FFmpeg processing, progress/stage events, output filename checks, and platform-specific process-tree termination.
- **Root cause / motivation:** Supply first-class media extraction for web pages rather than only direct file URLs, while ensuring third-party tools cannot independently bypass the application's DNS/public-address policy.
- **Status:** **Large feature implementation; no tests in this commit.** #352 supplies focused tests. Frontend controls are added in #354. Documentation is in #358.
- **Classification:** Platform integration; external process orchestration; SSRF/egress control; media processing; cross-platform process lifecycle.
- **Pros:** Uses a single acquisition owner per media item; page is resolved again so short-lived CDN URLs are refreshed; signed media URLs remain backend-only; HTTP proxy applies public-address/redirect policy to helper-tool network requests; process concurrency, output, environment and temporary config are bounded; Windows and Unix process cleanup are both considered.
- **Cons / risks:** This is a very large 2,479-line production addition with no tests in the same commit. X syndication is unofficial and brittle; yt-dlp/FFmpeg/aria2c availability and upstream format changes add operational variability. The proxy applies public-address screening but does not implement the separate WHATWG bad-port and HTTPS-downgrade policy described for Phase F9 at this stage. The earlier retained directive explicitly excluded platform/yt-dlp resolution, aria2c/resumable acquisition and FFmpeg from this PR; this commit brings all of those topics into the branch, a substantial scope change requiring owner acceptance. Native helper behavior also requires platform testing.
- **Tests / validation:** [skip ci]. No tests included. #352 later tests resume behavior, X/YouTube parsing, egress authentication, private destination blocking and public tunneling; #364 adds further process/proxy tests.
- **Follow-up:** Inspect #352 and #364 security hardening; verify helper traffic remains inside the policy proxy and process trees die on cancellation. Confirm the scope expansion is intentional.

## Commit #351 — route selected platform media through shared import/upload ownership

- **SHA:** [ea68a3ab009ae2154e0763696fe9f8c987061492](https://github.com/silicon-valley-mafia/TDrive/commit/ea68a3ab009ae2154e0763696fe9f8c987061492)
- **Message:** feat: import selected platform media through the shared URL import path [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:19:56 UTC
- **Files:** internal/app/app.go only.
- **Code changes:** Refactors ImportURLToDriveFS to use a shared importURLSource closure, with the direct/data-URI choice supplied as an acquirer. Adds ImportURLMediaToDriveFS(pageURL, mediaID, variantID, ...) which calls AcquireMedia and emits URL acquisition stages. Adds URLImportTools() for optional helper status. The shared helper retains active-drive validation, upload batch budget/cancellation, private cache staging, progress callbacks and the final upload path.
- **Root cause / motivation:** Reuse the existing batch, destination and Telegram upload ownership for platform-selected media instead of creating a second transfer pipeline.
- **Status:** **App integration added.** Frontend selection and generated bindings follow later.
- **Classification:** Backend App bridge; acquisition ownership; transfer integration.
- **Pros:** Direct URLs and platform-selected media use the same destination, cancellation, byte-budget, staging and upload handoff; helper tool availability can be surfaced to Settings.
- **Cons / risks:** Stage events add another asynchronous signal channel; frontend must subscribe/unsubscribe per item and not let a late event update another row. The App bridge depends on generated Wails bindings that must remain synchronized.
- **Tests / validation:** [skip ci]. No tests changed in this commit.
- **Follow-up:** #352 tests acquisition primitives; #354 wires media selection and stage display; #363 regenerates bindings for the new methods and DTOs.

## Commit #352 — add tests for resumable downloads, platform normalization and egress proxy

- **SHA:** [c6edb0fa00bc1a3e0668acab771f9a684bf29921](https://github.com/silicon-valley-mafia/TDrive/commit/c6edb0fa00bc1a3e0668acab771f9a684bf29921)
- **Message:** test(url-import): cover platform resolution, egress proxy and resume [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:22:31 UTC
- **Files:** Adds backend/services/file/url_acquire_test.go (218 lines) and url_media_test.go (383).
- **Code changes:** Tests resumable Go downloads after a cut connection, a source representation changing during resume, absence of resume without a validator, Content-Range parsing, resume validator requirements, safe media filenames, ignoring yt-dlp partial files, and rejecting merged variants when FFmpeg is unavailable. Platform tests cover X/YouTube URL shape recognition, JS-radix token formatting, X syndication parsing into photo/video media, tombstones/unavailable posts, yt-dlp normalization for muxed/audio/video pairs, multi-video expansion, live-stream rejection, default variant selection and unavailable error classification. Egress proxy tests require credentials, block private destinations without dialing, and permit public destinations through an injected dial path.
- **Root cause / motivation:** Add deterministic test coverage for the substantial #349–#351 downloader/resolver/proxy implementation.
- **Status:** **Test coverage added.** This commit does not alter production logic.
- **Classification:** Backend regression tests; security tests; platform format parser tests; download reliability.
- **Pros:** Exercises key SSRF boundaries, source changes during resume and the distinction between missing validators and resumable resources; verifies that the X parser discards a media URL on an unrelated host.
- **Cons / risks:** Tests use synthetic servers, injected dialers, and representative resolver JSON; they do not prove the live X syndication endpoint, YouTube extractor compatibility, actual installed helper binaries, native process cleanup on all OSes or the policy proxy against all protocol variants. X token tests check deterministic format rather than a live known-good service token.
- **Tests / validation:** [skip ci]. Adds 601 lines of Go tests; no passing CI result claimed by this commit.
- **Follow-up:** #364 adds tests for protocol filtering, hop-by-hop headers, process-tree cleanup and tool discovery edge cases.

## Commit #353 — preserve original yt-dlp playlist positions when entries are unavailable

- **SHA:** [99bf916174de3c72c1fe45c8ba7cb85b7de8ccb7](https://github.com/silicon-valley-mafia/TDrive/commit/99bf916174de3c72c1fe45c8ba7cb85b7de8ccb7)
- **Message:** fix(url-import): keep yt-dlp playlist positions across unavailable entries [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:25:00 UTC
- **Files:** backend/services/file/url_media.go only.
- **Code changes:** Keeps a parallel positions array with each non-null yt-dlp playlist entry's original 1-based index. playlistIndex is now taken from that original position, rather than the compressed index of available entries.
- **Root cause / motivation:** yt-dlp can return null/unavailable entries in a playlist. Filtering them first shifted later items, but acquisition uses --playlist-items against the original positions, so it could acquire the wrong video.
- **Status:** **Production bug fix.**
- **Classification:** Playlist indexing correctness; selected-media acquisition.
- **Pros:** Keeps user-selected media IDs aligned with the original playlist position even when earlier entries are unavailable.
- **Cons / risks:** If yt-dlp changes its playlist/entry indexing conventions, the 1-based original position assumption needs to be rechecked; this logic depends on preserving null positions in the metadata JSON.
- **Tests / validation:** [skip ci]. No new test is added in this change; broader playlist parsing tests were added in #352.
- **Follow-up:** Check playlist selection through a live resolver and confirm the backend acquisition command selects the same original entry.

## Commit #354 — add platform media and format selection to the review dialog

- **SHA:** [deef2f43d3d9c764d610e085c5e4a7801b11b928](https://github.com/silicon-valley-mafia/TDrive/commit/deef2f43d3d9c764d610e085c5e4a7801b11b928)
- **Message:** feat(url-import): platform media and format selection in the review dialog [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:30:16 UTC
- **Files:** frontend/src/api/files.ts; frontend/src/api/runtime.ts; frontend/src/modules/transfers.ts; frontend/src/modules/url-import-model.ts; frontend/src/ui/modals/UrlImportModal.svelte; frontend/src/ui/modals/url-import-modal.dom.test.ts.
- **Code changes:** Adds typed URLImportMedia/Variant/Owner DTOs and platform/tool-missing/unavailable preflight states. Frontend API normalization bounds text, media count and variants, validates kind/owner/variant IDs and size values, discards malformed objects and falls back to a real available default variant. Adds a pure model helper to choose a default available variant and expand each selected platform media into an individual URLImportItem while keeping page URL and opaque media/variant IDs (not signed CDN URLs). The modal renders a checkbox per media item, format selector, size/bitrate/container/dimensions labels and unavailable/needs-FFmpeg states. Queue count reflects expanded selected media, and Queue is blocked when all media are deselected or selection expands beyond the 20-item limit. Transfer routing sends media items to ImportURLMediaToDriveFS. Adds url_import_stage events and maps resolving/acquiring/processing to Activity progress labels; standard upload events continue to represent uploading.
- **Root cause / motivation:** Complete the user-visible platform review contract after backend resolvers and acquisition owners were added.
- **Status:** **UI implementation added.** Tests are expanded in #355; generated Wails bindings are regenerated in #363.
- **Classification:** Frontend feature; media-selection UX; input normalization; activity-stage reporting.
- **Pros:** User chooses which post media to import and which variant; default choices are only available formats; signed CDN URLs remain server-side and are refreshed at acquisition; the UI enforces a 20-item expanded-queue cap.
- **Cons / risks:** The frontend's 12-variant cap is looser than backend's ten-variant resolver cap but still bounded. User-facing strings such as “needs FFmpeg”, media kinds, and new status messages require localization. Platform media can expand one URL row into multiple queue items and must preserve stable activity IDs across those expanded rows. The UI relies on normalized backend variants and opaque IDs; backend must reject stale or changed variants at acquisition.
- **Tests / validation:** [skip ci]. Adds modal tests for listing media, changing a variant, selecting/deselecting media and blocking Queue when all media are deselected; #355 adds API normalization and media-import bridge tests.
- **Follow-up:** #355 validates malformed backend media results and selected media API calls; #356 formats affected Go files; #363 updates generated Wails bindings.

## Commit #355 — test platform media result normalization and media import API

- **SHA:** [e33aed06b79f826189c35c0d9bdef8cf2991984b](https://github.com/silicon-valley-mafia/TDrive/commit/e33aed06b79f826189c35c0d9bdef8cf2991984b)
- **Message:** test(url-import): cover platform preflight normalization and media import API [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:30:36 UTC
- **Files:** frontend/src/api.media.test.ts only.
- **Code changes:** Adds mocked Wails binding tests for platform result normalization: valid variants are retained, unknown owners and invalid media kinds are dropped, default variant falls back to an available option, empty platform pages are downgraded to unavailable with an explanatory message, and tool-missing status passes through. Tests ImportURLMediaToDriveFS argument order and sanitization of URLImportTools status entries.
- **Root cause / motivation:** Defend the new frontend boundary against malformed/unexpected backend DTO contents and verify the new media acquisition API wrapper.
- **Status:** **Regression tests added.**
- **Classification:** Frontend API contract tests; untrusted backend data normalization.
- **Pros:** Checks bounded/sanitized model output and the bridge call signature; confirms empty platform results are not shown as selectable media.
- **Cons / risks:** Uses mocked bindings and representative JSON; does not validate live resolver output or generated App binding behavior.
- **Tests / validation:** [skip ci]. No test results claimed.
- **Follow-up:** #356 applies gofmt; #363 regenerates actual bindings; verify the UI and backend stay in sync.

## Commit #356 — gofmt URL-import backend files and adjacent touched code

- **SHA:** [e129c9a0304de2e8b798ea9e78f69ff043a0a523](https://github.com/silicon-valley-mafia/TDrive/commit/e129c9a0304de2e8b798ea9e78f69ff043a0a523)
- **Message:** style(url-import): gofmt [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:33:23 UTC
- **Files:** backend/services/file/url_acquire.go, url_download.go, url_download_test.go, url_media.go and internal/app/app.go.
- **Code changes:** Applies Go formatting: alignment of constants/struct fields, whitespace and blank-line removal, spacing around expressions and composite literals. No intended logic change is visible.
- **Root cause / motivation:** Normalize formatting after the large backend implementation and test additions.
- **Status:** **Formatting only.**
- **Classification:** Code style; gofmt.
- **Pros:** Consistent Go formatting across new resolver/downloader code and tests.
- **Cons / risks:** Broad formatting noise makes later diffs larger to read; it should not be interpreted as semantic validation.
- **Tests / validation:** [skip ci]. Formatting diff only; no local formatting command independently claimed.
- **Follow-up:** #357 updates the Go toolchain; #363 regenerates bindings.

## Commit #357 — explain platform media unavailability reasons to users

- **SHA:** [4800e4d660df28381e977ebb7feee2b53c04fed3](https://github.com/silicon-valley-mafia/TDrive/commit/4800e4d660df28381e977ebb7feee2b53c04fed3)
- **Message:** fix(url-import): report why platform media is unavailable (bot check, sign-in, private) [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:33:54 UTC
- **Files:** backend/services/file/url_media.go only.
- **Code changes:** Adds a reason-carrying error type wrapping ErrURLMediaUnavailable, a default private/deleted/unavailable message and ordered yt-dlp stderr marker groups for bot verification, private video, members-only, age restriction, sign-in/authentication, no media found and suspended accounts. The resolver surfaces the specific reason rather than a single generic unavailable message.
- **Root cause / motivation:** Help the user distinguish inaccessible content from bot checks, sign-in requirements, private/deleted posts and pages with no downloadable media.
- **Status:** **Error classification/UX improvement.**
- **Classification:** Error taxonomy; user feedback; yt-dlp diagnostic parsing.
- **Pros:** Specific reasons make failures actionable and ordered matching puts precise conditions before generic ones.
- **Cons / risks:** Classification is based on upstream stderr text and can drift with yt-dlp/extractor changes; broad phrase matches such as sign-in markers require refinement, which happens in #367.
- **Tests / validation:** [skip ci]. #360 adds test cases for selected reasons; no passing workflow claimed here.
- **Follow-up:** #360 tests specific reasons; #367 narrows false-positive markers and separates site HTTP errors from policy refusals.

## Commit #358 — document platform resolution, helper tools, resume and processing architecture

- **SHA:** [1b158dc02c2becc5bdac28ab5d2bceb68bb255dd](https://github.com/silicon-valley-mafia/TDrive/commit/1b158dc02c2becc5bdac28ab5d2bceb68bb255dd)
- **Message:** docs(url-import): platform resolution, helper tools, resume and processing [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:40:40 UTC
- **Files:** docs/architecture/transfers-and-mounts.md only.
- **Code changes:** Documents X and YouTube page resolution; X syndication and yt-dlp fallback; media/variant limits; signed URL isolation; acquisition owner selection; optional helper discovery; bounded tools and private config; authenticated policy proxy; aria2c direct-file eligibility; Go HTTP resume/restart; yt-dlp caps; staging watchdog; FFmpeg processing stage; and non-durable, session-only acquisition behavior.
- **Root cause / motivation:** Bring architecture documentation in line with the substantial new platform and helper-tool implementation.
- **Status:** **Documentation updated.** Does not test or complete remaining URL import phases.
- **Classification:** Architecture documentation; implementation handover.
- **Pros:** Documents the intended threat model and operational assumptions, including proxy-only network access by helpers and no durable resume journal.
- **Cons / risks:** Documentation describes behavior with platform/dependency assumptions (X syndication, yt-dlp, deno, FFmpeg) that can change independently of TDrive. The new platform/tool/resume/FFmpeg scope directly conflicts with the earlier retained directive's “not in this PR” exclusions, and no approval/change to that directive exists because .review was deleted at #346.
- **Tests / validation:** [skip ci]. Documentation only.
- **Follow-up:** Validate documented claims against later test/CI evidence; confirm the scope expansion was accepted by the PR owner. Keep platform/API errors, media format support and helper installation behavior localized.


## Commit #359 — treat yt-dlp formats with unknown codecs as muxed media when metadata supports it

- **SHA:** [a54c5688e6ef46fa84ce48ea2daa8ade4cae8ca5](https://github.com/silicon-valley-mafia/TDrive/commit/a54c5688e6ef46fa84ce48ea2daa8ade4cae8ca5)
- **Message:** fix(url-import): treat yt-dlp formats with unreported codecs as muxed media [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:42:21 UTC
- **Files:** backend/services/file/url_media.go only.
- **Code changes:** Adds codecsUnknown and looksLikeVideo helpers. When both vcodec/acodec fields are blank, a format with dimensions or a recognized video container is treated as video and audio-capable/muxed; explicit "none" remains the marker for an absent stream. This allows MP4/HLS formats whose extractor omits codec fields to remain selectable.
- **Root cause / motivation:** Some yt-dlp extractors, notably X progressive MP4 and generic pages, omit codec fields; the previous strict non-empty codec check discarded usable media.
- **Status:** **Production format-classification fix.**
- **Classification:** Format normalization; extractor compatibility.
- **Pros:** Recovers useful muxed formats where codec metadata is incomplete, without overriding explicit "none".
- **Cons / risks:** Container/dimensions are heuristics, not proof of actual audio/video tracks; unusual MP4 or WebM files could be misclassified as muxed. Media probing could validate tracks more accurately where needed.
- **Tests / validation:** [skip ci]. #360 adds a three-format regression with missing codecs and verifies bitrate ordering and no FFmpeg requirement.
- **Follow-up:** #360 covers unknown-codec variants and specific unavailable messages.

## Commit #360 — test unknown-codec format handling and specific unavailability reasons

- **SHA:** [9b5d299fbed62692df75e0179b3dc3b6c35c51d9](https://github.com/silicon-valley-mafia/TDrive/commit/9b5d299fbed62692df75e0179b3dc3b6c35c51d9)
- **Message:** test(url-import): unknown-codec formats and specific unavailable reasons [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:42:39 UTC
- **Files:** backend/services/file/url_media_test.go only.
- **Code changes:** Adds an unknown-codec regression for three MP4/HLS formats with dimensions but empty codec metadata; verifies they are offered as muxed/non-audio-only variants without FFmpeg and sorted by bitrate. Adds classifier assertions for bot check, private, members-only and no-media reasons, plus default fallback.
- **Root cause / motivation:** Pin the heuristic introduced in #359 and protect the UI's reason-specific status copy from common yt-dlp message changes.
- **Status:** **Regression tests added.**
- **Classification:** Backend format tests; error mapping tests.
- **Pros:** Covers both the previously discarded variant class and the user-facing error reasons.
- **Cons / risks:** Message tests use representative strings rather than an actual yt-dlp binary/version corpus; classifier behavior may need ongoing fixture updates.
- **Tests / validation:** [skip ci]. No passing test output claimed.
- **Follow-up:** #367 later adds tests for false-positive phrase matching, site 403 versus policy block and UTF-8-safe diagnostic redaction.

## Commit #361 — format Go files changed by URL-import work

- **SHA:** [a4229078c6159b0db0184df0b2a9fa8bb12303a9](https://github.com/silicon-valley-mafia/TDrive/commit/a4229078c6159b0db0184df0b2a9fa8bb12303a9)
- **Message:** style: gofmt files touched by the URL import work [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:45:39 UTC
- **Files:** backend/datadir/datadir.go; backend/services/file/data_url_download.go and test; backend/services/file/upload.go; backend/services/file/upload_failures.go; backend/services/file/url_media_test.go; internal/app/browser_file_import_test.go; internal/app/url_import_budget.go.
- **Code changes:** Formatting only: fixes Go alignment, braces/spacing and extra blank lines across URL-import and adjacent touched files. Some changed files are not specific to platform resolver behavior but were included because the URL-import work had touched surrounding code.
- **Root cause / motivation:** Run gofmt over all affected Go files after the accumulated edits.
- **Status:** **Formatting only.**
- **Classification:** Code style; formatting sweep of touched files.
- **Pros:** Restores consistent Go formatting after multiple feature commits.
- **Cons / risks:** Includes incidental files and can obscure functional review; no logic change should be attributed to it.
- **Tests / validation:** [skip ci]. Formatting diff only; no local gofmt command independently claimed.
- **Follow-up:** #362 updates the Go toolchain baseline; #364 follows with substantive helper/proxy hardening.

## Commit #362 — update the Go toolchain baseline to 1.26.12

- **SHA:** [573835356114c5526d480488a2d48edf1a01e50b](https://github.com/silicon-valley-mafia/TDrive/commit/573835356114c5526d480488a2d48edf1a01e50b)
- **Message:** build: Go 1.26.12 for net/http security fixes [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:45:50 UTC
- **Files:** go.mod only.
- **Code changes:** Changes the Go directive from 1.26.11 to 1.26.12.
- **Root cause / motivation:** The commit message cites net/http security fixes; it updates the required Go toolchain baseline.
- **Status:** **Build/toolchain change.**
- **Classification:** Toolchain baseline; security maintenance.
- **Pros:** Moves the repository to the patched Go release claimed by the commit message.
- **Cons / risks:** CI, developer machines and supported build environments must have the matching Go release; no exact CVE/advisory is named in the diff.
- **Tests / validation:** [skip ci]. One-line go.mod change; no CI result included here.
- **Follow-up:** Verify supported CI images use Go 1.26.12 and the complete source build passes.

## Commit #363 — regenerate Wails bindings for platform media import and tool status

- **SHA:** [aeff46c45bd722fa7741e546f5ef2d47c5fe5153](https://github.com/silicon-valley-mafia/TDrive/commit/aeff46c45bd722fa7741e546f5ef2d47c5fe5153)
- **Message:** chore(bindings): regenerate for platform media import
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 16:49:03 UTC
- **Files:** frontend/bindings/TDrive/backend/services/file/index.ts and models.ts; frontend/bindings/TDrive/internal/app/app.ts.
- **Code changes:** Adds generated URLImportMedia, URLImportVariant, URLToolStatus and related preflight DTO fields/states to backend file bindings. Adds generated App exports for ImportURLMediaToDriveFS and URLImportTools with generated call IDs and typed return signatures.
- **Root cause / motivation:** Bring frontend TypeScript binding output into sync with the new backend App API and platform metadata DTO.
- **Status:** **Generated-code update.**
- **Classification:** Wails binding regeneration; frontend/backend contract synchronization.
- **Pros:** Frontend can now call the media import API and retrieve installed helper status with generated types.
- **Cons / risks:** Generated binding drift will recur whenever App DTOs or methods change; do not hand-edit these outputs.
- **Tests / validation:** This commit has no [skip ci] marker and may trigger workflow under repository configuration; no test result is included in the commit.
- **Follow-up:** Verify that generated output matches current backend structs/methods and that the full frontend build consumes it.

## Commit #364 — harden helper-tool execution, process cleanup, proxy tunnels and staging budgets

- **SHA:** [5b868f78ccab98c9571b331288cd9d32345d1425](https://github.com/silicon-valley-mafia/TDrive/commit/5b868f78ccab98c9571b331288cd9d32345d1425)
- **Message:** fix(url-import): harden helper tools and egress proxy [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 17:24:09 UTC
- **Files:** backend/services/file/url_acquire.go; url_download.go; url_egress_proxy.go; url_media.go; url_tools.go; url_tools_test.go; url_tools_unix.go and url_tools_windows.go.
- **Code changes:** Forces yt-dlp's native downloader so network transfers remain behind the policy proxy; partial/fragment files stay under the watched staging root rather than an excluded tool work directory. Charges aria2c's validated size to the batch budget before process launch. Adds a 2-minute idle deadline on each egress tunnel direction, a server 30-second idle timeout and a 32 KiB header limit. Removes both fixed hop-by-hop headers and every header named by Connection. Connects forwarded request cancellation to client disconnect and proxy shutdown. Changes tool line streaming to io.Pipe so exec.WaitDelay bounds orphaned inherited stdout handles; kills leftover process groups/jobs after the parent exits. Windows helper uses a Job Object with KILL_ON_JOB_CLOSE and bounded taskkill fallback. Version probes bypass busy helper slots and cancelled probes are not cached as missing.
- **Security/testing changes:** Filters protocols that could make FFmpeg/rtmpdump perform direct network connections (RTMP/RTSP/MMS/F4M/websocket/live fragments); permits only HTTP(S), HLS/native HLS and HTTP DASH for yt-dlp native download. Adds tests for protocol filtering, Connection-token header removal, orphaned stdout handles, process-group cancellation, success-vs-post-exit-cancel race, cancelled version probe caching and version probes not blocking behind full helper slots.
- **Root cause / motivation:** Prevent helper processes/protocols from bypassing the proxy, stop orphan processes and hanging tunnels, and make temporary bytes subject to the same cache/batch caps as other staging data.
- **Status:** **Substantive hardening implemented with focused tests.**
- **Classification:** Security hardening; external process lifecycle; proxy robustness; resource accounting.
- **Pros:** Reduces direct-connect bypass paths, bounds idle tunnel lifetime and proxy headers, closes leaked process trees, avoids false "tool missing" from cancellation/slot starvation, and counts yt-dlp fragments.
- **Cons / risks:** Process-tree guarantees are platform-specific; Windows Job Object assignment can fail and then loses the extra kill-on-close guarantee. The protocol allowlist may drop legitimate formats, trading compatibility for policy enforcement. Helper/proxy tests do not cover all real installed tool combinations.
- **Tests / validation:** [skip ci]. Adds url_tools_test.go (138 lines) and tests for protocol restrictions and proxy header semantics; no full CI pass claimed here.
- **Follow-up:** #365 fixes a byte-budget accounting defect found in the aria2c/watchdog and resume-restart integration; confirm helper subprocess lifecycle on supported OSes in CI/manual smoke tests.

## Commit #365 — charge the transfer batch budget exactly once across helper downloads and restarts

- **SHA:** [ed53160a9f6c15e295b0d59b88cc2989f6584558](https://github.com/silicon-valley-mafia/TDrive/commit/ed53160a9f6c15e295b0d59b88cc2989f6584558)
- **Message:** fix(url-import): charge the batch budget exactly once
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 17:38:33 UTC
- **Files:** backend/services/file/url_acquire.go; url_acquire_test.go; url_download.go.
- **Code changes:** Sets the aria2c staging watchdog's initial charged high-water mark to the validator's pre-charged size. On Go HTTP streaming, tracks chargedBytes separately from current written size and only charges the increase above the prior high-water mark. When a changed representation restarts from zero, bytes already counted are not charged again.
- **Root cause / motivation:** aria2c had been charged only for what the 500ms watchdog happened to observe (under-counting a 10MiB test transfer to about 2MiB); Go HTTP restarts could charge bytes a second time because the write position resets.
- **Status:** **Batch byte-budget accounting fix, with regression test.**
- **Classification:** Quota correctness; resource accounting; resumable acquisition.
- **Pros:** Makes aria2c charge deterministic rather than watchdog-sampling-dependent; ensures a restart does not double-consume cumulative byte budget; keeps watchdog enforcement for unexpected growth.
- **Cons / risks:** Charging the full aria2c validated length before the helper starts is conservative if the helper later fails or transfers fewer bytes; confirm whether the batch budget intentionally counts attempted/reserved bytes or only actual bytes. The Go path uses a high-water mark, so a larger replacement charges only the incremental difference.
- **Tests / validation:** [skip ci]. Adds TestURLDownloaderRestartDoesNotDoubleChargeBatchBudget and updates watchdog setup. No passing workflow result claimed.
- **Follow-up:** #366 triggers the hardening workflow; inspect its terminal results and any later corrections.

## Commit #366 — trigger checks for the URL-import hardening round

- **SHA:** [bd8ae43d4fb9345b88d84235550f75d08fcb8b32](https://github.com/silicon-valley-mafia/TDrive/commit/bd8ae43d4fb9345b88d84235550f75d08fcb8b32)
- **Message:** ci: run checks for URL-import hardening round
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 17:43:11 UTC
- **Files:** No file changes; empty CI-trigger commit.
- **Code changes:** Creates a branch commit solely to run checks for the current URL-import hardening state.
- **Root cause / motivation:** Trigger validation after the platform resolver, helper execution, egress proxy, byte-budget and process-lifecycle fixes.
- **Status:** **CI trigger only.** It does not alter product code.
- **Classification:** CI orchestration; validation checkpoint.
- **Pros:** Creates a discrete commit/ref to identify the validation head for the hardening round.
- **Cons / risks:** The previous directive's workflow budget required one trigger per four code commits; this explicit empty trigger should be evaluated against current CI policy rather than treated as a product change. No run result can be inferred from the commit itself.
- **Tests / validation:** Commit has no file changes. Exact run/result must come from subsequent workflow evidence.
- **Follow-up:** #367 and #368 add further correctness fixes after this trigger; the run on #366 cannot validate those later changes.

## Commit #367 — correct platform error reasons, presigned URL preflight and safe filenames

- **SHA:** [722620c5ff9ecbc3180d978a9d3a36eaedf7aeed](https://github.com/silicon-valley-mafia/TDrive/commit/722620c5ff9ecbc3180d978a9d3a36eaedf7aeed)
- **Message:** fix(url-import): accurate error reasons, presigned preflight, safer names
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 18:08:18 UTC
- **Files:** backend/services/file/url_download.go and test; url_egress_proxy.go; url_media.go and test; url_tools.go.
- **Code changes:** Preflight now retries HEAD responses 405, 501, 403 and 400 with a GET Range bytes=0-0 request, accommodating presigned object-store URLs signed for GET only. The egress proxy counts policy-based blocks separately so a website's own 403 is not automatically classified as TDrive's SSRF policy refusal. yt-dlp error matching is narrowed to avoid false positives such as "catalog in" or format-not-available being reported as private media; site-level 403 is an access failure unless the proxy records a policy block. Adds specific messages for common bot-check, private, members-only, age, sign-in and unavailable cases. Root-path downloads use the hostname as a fallback filename; truncation strips trailing dots/spaces; tool diagnostics are truncated on UTF-8 boundaries and redact URL userinfo as well as query strings.
- **Root cause / motivation:** Fix inaccurate preflight/error classification for object stores and platform pages, prevent proxy refusals from being confused with site responses, and close filename/diagnostic edge cases.
- **Status:** **Production correctness and diagnostic hardening.**
- **Classification:** HTTP compatibility; security diagnostics; filename sanitation; error taxonomy.
- **Pros:** Makes presigned GET-only object links usable; avoids misleading security-block messages for ordinary site 403s; reduces false unavailable classifications; prevents credential/query leakage in diagnostics; retains valid UTF-8.
- **Cons / risks:** Range GET after 400/403 may still fail on servers requiring signed headers beyond URL query; proxy.blocked is a session-level counter, so an earlier refused request can influence classification of a later yt-dlp failure in the same session. Error parsing remains extractor-version-dependent.
- **Tests / validation:** [skip ci]. Adds tests for presigned URL HEAD-403 fallback, safe root names/truncation, false-positive classifier phrases, policy-vs-site 403, UTF-8 and credential redaction.
- **Follow-up:** #368 fixes another deterministic preflight failure: HTML landing pages must not be queueable direct files when no media is extracted.

## Commit #368 — stop offering HTML landing pages as downloadable files

- **SHA:** [875db9dcf948b7a0d14eb4d4825b38d2a4e2d2ba](https://github.com/silicon-valley-mafia/TDrive/commit/875db9dcf948b7a0d14eb4d4825b38d2a4e2d2ba)
- **Message:** fix(url-import): web pages without media are not offered as files
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 18:22:07 UTC
- **Files:** backend/services/file/url_download.go and url_download_test.go.
- **Code changes:** When preflight sees text/html or XHTML, it treats the response as a web page, not a direct file. If yt-dlp is installed and platform resolution returns media or a specific unavailable reason, that platform result is retained. Otherwise preflight returns inaccessible with an explanation that the page is not a file and no downloadable media was found (or recommends installing yt-dlp when absent). Adds a regression test for an HTML landing page with yt-dlp unavailable.
- **Root cause / motivation:** Before this change, an HTML landing page with unknown content length could be presented as an unknown-size downloadable file, but Download always rejects HTML, guaranteeing a failed queued import.
- **Status:** **Preflight behavior corrected; regression test added.**
- **Classification:** URL validation; preflight/UI correctness; HTML response rejection.
- **Pros:** Prevents a predictable queue-then-fail path and explains what the user can do next.
- **Cons / risks:** The special case handles parsed text/html and application/xhtml+xml content types; malformed/missing Content-Type HTML depends on body sniffing at download time. A landing page with yt-dlp installed but an unclassified extraction error receives a generic no-media message.
- **Tests / validation:** [skip ci]. Adds an httptest asserting an HTML page with no yt-dlp tool is marked inaccessible with a web-page explanation.
- **Follow-up:** Inspect the hardening-round CI and continue with later preflight edge cases; preserve the documented scope and network-policy caveats.

## Commit #369 — trigger CI after the URL-import error-reason round

- **SHA:** [beeae2afaa5f4c78fc80d5eecc385e3cf5aff58f](https://github.com/silicon-valley-mafia/TDrive/commit/beeae2afaa5f4c78fc80d5eecc385e3cf5aff58f)
- **Message/author/date:** ci: run checks for URL-import error-reason round — svm-mcp-reserve[bot], 2026-12-11 18:27:05 UTC.
- **Files/code:** No file changes; empty CI-trigger commit.
- **Motivation/status:** Establishes a validation point after #367–#368 (presigned URL fallback, error-reason refinement, safe filenames and HTML landing-page rejection). CI orchestration only; it does not alter product behavior.
- **Classification:** CI trigger.
- **Pros/cons:** Easy to associate a run with the hardening round, but the source .review CI log had already been deleted at #346 and this commit has no terminal workflow result. Do not infer success.
- **Tests/validation:** No changed files; exact workflow outcome is not yet established.
- **Follow-up:** #370 and later archive commits postdate this trigger and are not validated by a run on #369.

## Commit #370 — implement Internet Archive item, folder and collection import

- **SHA:** [185458830138ad82fb060d7f42b9f001ca3965b5](https://github.com/silicon-valley-mafia/TDrive/commit/185458830138ad82fb060d7f42b9f001ca3965b5)
- **Message:** feat(url-import): Internet Archive item, folder and collection import [skip ci]
- **Author/date:** svm-mcp-reserve[bot], 2026-12-11 19:00:35 UTC.
- **Files:** Adds backend/services/file/url_archive.go (867 lines), url_archive_test.go (345), frontend/src/modules/archive-import-model.ts (372), archive-import-model.test.ts (140), api.archive.test.ts (90); modifies backend/services/file/url_download.go, backend/services/folder/service.go and frontend/src/api/files.ts.
- **Code changes:** Recognizes archive.org/www.archive.org item detail/download URLs and optional item-relative paths. Leaves direct ia*.us.archive.org file hosts in the normal single-file flow. Validates identifiers and rejects traversal, dot/empty segments, backslashes, controls/bidi controls, encoded separators/dots/NUL, excessive path depth/length. Fetches metadata via shared policy HTTP client (32 MiB cap, 45s timeout); parses flexible metadata fields defensively; classifies original/derivative/metadata/unclassified; excludes private records and unsafe paths; NFC-normalizes and sanitizes display paths, merges case/Unicode-fold equivalent folders and renames collisions. Bounds one item to 5,000 entries and collections to 200 paginated members, deduplicating results and marking truncation. A linked file/folder can be preselected. API normalization independently validates identifiers, paths, groups, MD5 and sizes, and bounds warnings/results.
- **Acquisition:** Re-reads the item manifest, finds the selected source path, compares expected size/MD5, constructs an escaped Archive download URL, downloads through the shared policy client, verifies final byte count and MD5, and deletes staged output on integrity failure. MD5 is an Archive metadata integrity hint, not proof of authenticity. A global cache keeps up to 16 manifests for two minutes to reduce repeated metadata fetches across files.
- **Tests:** Eight Go tests cover URL/path recognition, traversal, safe/collision-free listing, metadata typing, item preflight and preselection, collection pagination, manifest/checksum verification and URL escaping. Frontend tests cover model selection/tree and API normalization/bridge args.
- **Motivation/status:** Adds safe multi-file/archive collection discovery and selection while reusing the existing download policy, budget and upload pipeline. Backend and pure selection model implemented here; picker/queue integration is completed in #372–#375.
- **Classification:** New source provider; manifest ingestion; path security; multi-file import; collection browsing; integrity validation.
- **Pros:** Bounded metadata/listing sizes, sanitized collision-free names, no unsafe/private entries, reuses policy client, verifies source manifest and downloaded bytes before upload, supports file/folder/item/collection selection.
- **Cons/risks:** Acquisition uses a process-wide TTL cache; first acquisition re-fetches after preflight, but subsequent files from the same item may reuse that cached manifest for two minutes, so not literally every file triggers a fresh metadata fetch. MD5 is weak and only compares against Archive metadata. Unicode/case folding and collisions require cross-platform consistency. Collection and item results are intentionally truncated at 200/5,000. Concurrent cache misses may duplicate manifest requests.
- **Tests/validation:** [skip ci]. Tests added but no CI result attached here; mocked/test-server Archive data does not prove all live Archive variants or throttling behavior.
- **Follow-up:** #371 regenerates Wails bindings; #372 fixes picker lint; #373 tests nested folders/partial failure; #374 documents caps and flow; #375 completes transfer test mocks. Confirm the scope expansion is accepted and test with real public items/collections.

## Commit #371 — regenerate Wails bindings for Internet Archive import

- **SHA:** [2b816fd2ff00e4e2f058ceca57cbae55e48ce47c](https://github.com/silicon-valley-mafia/TDrive/commit/2b816fd2ff00e4e2f058ceca57cbae55e48ce47c)
- **Message/author/date:** chore(bindings): regenerate for Internet Archive import [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:11:22 UTC.
- **Files/code:** Updates generated file index/models and App bindings with URLImportArchive, URLImportArchiveEntry and URLImportArchiveMember DTOs, plus BeginURLImportBatchFor, CreateImportFolderForDrive, ImportArchiveFileToDriveFS and ResolveArchiveItem exports/call IDs. Also formats a composite literal in url_archive_test.go.
- **Motivation/status:** Synchronizes generated TypeScript bindings with the new backend DTOs and bridge APIs. Generated-code update only; no new feature logic.
- **Classification:** Wails binding regeneration.
- **Pros/cons:** Allows typed UI calls into the archive APIs; generated IDs and signatures must stay in sync with backend output. Includes a minor test formatting change.
- **Tests/validation:** [skip ci]. No generator/CI result is included in the commit.
- **Follow-up:** #372 fixes an archive picker lint issue; #373 tests queue integration and batch sizing.

## Commit #372 — extract archive collection-member toggle logic for lint

- **SHA:** [701602f31ed1cb8e77b2e66cc83df3208787f3dd](https://github.com/silicon-valley-mafia/TDrive/commit/701602f31ed1cb8e77b2e66cc83df3208787f3dd)
- **Message/author/date:** fix(url-import): lint for archive picker [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:11:32 UTC.
- **Files/code:** Updates archive-import-model.ts, transfers.ts and ArchiveImportPicker.svelte. Extracts pure toggleArchiveMember(selection, identifier, on), copies the chosen-member Set, and removes the member's already-loaded file source when the member is unticked. Picker delegates to this helper. Removes an obsolete beginURLImportBatch import.
- **Motivation/status:** Keeps state transformation out of the Svelte component and clears the unselected member's previously loaded files. Lint/refactor correction only.
- **Classification:** Frontend state-model refactor; lint cleanup.
- **Pros/cons:** The helper makes behavior reusable and directly testable; normal Set mutation is safe only because the enclosing selection is replaced. No direct helper test was added in this commit.
- **Tests/validation:** [skip ci]; no test output supplied.
- **Follow-up:** #373 adds transfer-level nested folder and partial failure tests.

## Commit #373 — test Archive queue hierarchy, folder failures and large batches

- **SHA:** [ad983224502aa3f240a741c75c0e0073da075e20](https://github.com/silicon-valley-mafia/TDrive/commit/ad983224502aa3f240a741c75c0e0073da075e20)
- **Message/author/date:** test(url-import): Internet Archive queue folders and partial failure [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:13:17 UTC.
- **Files:** Adds frontend/src/modules/transfers.archive.dom.test.ts (195 lines).
- **Code changes:** Transfer-level tests verify folder creation once, parents-first, nested file parent IDs, root-level files to the selected destination, isolated failure when a destination folder cannot be created, and use of BeginURLImportBatchFor for selections >20 (example 25). One failed folder is attempted once and only its descendants fail; unrelated files continue to upload.
- **Motivation/status:** Proves archive selection expands to hierarchical transfer items and uses the shared queue without merging into existing folders. Regression/integration coverage only.
- **Classification:** Transfer integration; hierarchical destination handling; partial failure; batch sizing.
- **Pros/cons:** Tests the queue layer, shared folder reuse and failure isolation. Mocks do not prove real shared-drive permissions, database uniqueness under races or actual upload service behavior.
- **Tests/validation:** [skip ci]. Three main transfer scenarios added; no CI result claimed.
- **Follow-up:** #374 documents Archive behavior and #375 fixes missing Browser File bindings in the test mock.

## Commit #374 — document Internet Archive import architecture and limits

- **SHA:** [1cd930007c2297b6627a4e5e6c785a58a8043c3e](https://github.com/silicon-valley-mafia/TDrive/commit/1cd930007c2297b6627a4e5e6c785a58a8043c3e)
- **Message/author/date:** docs(url-import): Internet Archive item and collection import [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:13:40 UTC.
- **Files/code:** Updates docs/architecture/transfers-and-mounts.md with supported Archive URLs; path/identifier rules; 32 MiB metadata cap; 5,000 entry and 200 member limits; auxiliary-file classification; collection pagination and selected-item limits; tree picker semantics; 1,000-file/64 GiB batch; folder creation and per-folder failure; manifest revalidation; shared policy download; size/MD5 verification; and destination behavior.
- **Motivation/status:** Architecture documentation only.
- **Classification:** Architecture documentation; provider capability specification.
- **Pros/cons:** Makes limits and end-to-end flow explicit. However, it says selected files are revalidated against a fresh manifest, whereas AcquireArchiveFile uses a 2-minute global manifest cache after the first fetch; that wording is stronger than the implementation. The documented “three chosen items at a time” and other UI details should be checked against later integration commits.
- **Tests/validation:** [skip ci]; no code/tests changed.
- **Follow-up:** Reconcile the manifest freshness wording or change the caching semantics; keep limits aligned with code.

## Commit #375 — complete Browser File binding mocks for the Archive queue tests

- **SHA:** [ea02cff9c734aca665589705d74d1803ab950579](https://github.com/silicon-valley-mafia/TDrive/commit/ea02cff9c734aca665589705d74d1803ab950579)
- **Message/author/date:** test(url-import): complete bindings mock for archive queue test [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:19:16 UTC.
- **Files/code:** Updates frontend/src/modules/transfers.archive.dom.test.ts to add BeginBrowserFileImport, WriteBrowserFileImportChunk, ImportBrowserFileToDriveFS and AbortBrowserFileImport to the mocked Wails App surface.
- **Motivation/status:** The transfers module imports the Browser File APIs statically; the archive test mock omitted these exports and could fail during module initialization. Test-harness compatibility fix only.
- **Classification:** Test mock completeness.
- **Pros/cons:** Allows the new test module to load without altering product code. Mock surfaces can drift again as bindings grow; this does not validate the Browser File methods themselves.
- **Tests/validation:** [skip ci]; four mock exports added, no CI result included.
- **Follow-up:** Inspect the next picker/queue commits and verify generated bindings remain in sync with backend APIs.

## Commit #376 — add an explicit “Files only” selection for Archive folders

- **SHA:** [f7162067fa1eb3b7138220fab8ff808cb2dc7c11](https://github.com/silicon-valley-mafia/TDrive/commit/f7162067fa1eb3b7138220fab8ff808cb2dc7c11)
- **Message/author/date:** feat(url-import): explicit "files only" choice for archive folders [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:22:33 UTC.
- **Files/code:** Adds selectFolderFilesOnly to archive-import-model.ts and a model test. The helper selects files directly under the chosen folder and clears selections inside descendant subfolders. ArchiveImportPicker shows a “Files only” action only where a folder has both direct files and nested folders.
- **Motivation/status:** Gives users a non-recursive alternative to the folder checkbox, which continues to select recursively. Small UX/model enhancement.
- **Classification:** Archive selection behavior; picker usability.
- **Pros/cons:** Explicit semantics avoid forcing users to manually untick nested folders. Existing folder checkbox remains recursive; no queue or backend logic changes.
- **Tests/validation:** [skip ci]. Test proves direct child file inclusion and nested file exclusion; no CI result claimed.
- **Follow-up:** #377 triggers checks for the Archive import round.

## Commit #377 — trigger CI for Internet Archive import

- **SHA:** [4b4e5d44d8de80aa9c46f26453ec783e5f61ef01](https://github.com/silicon-valley-mafia/TDrive/commit/4b4e5d44d8de80aa9c46f26453ec783e5f61ef01)
- **Message/author/date:** ci: run checks for Internet Archive import — svm-mcp-reserve[bot], 2026-12-11 19:28:29 UTC.
- **Files/code:** No file changes; empty CI-trigger commit.
- **Motivation/status:** Requests workflow validation after Archive backend, model, binding, picker, queue tests and Files-only behavior. CI orchestration only.
- **Classification:** CI trigger.
- **Pros/cons:** Separates the Archive validation point; no workflow outcome is included here, and .review CI logs were deleted earlier at #346, so the result must be independently established rather than assumed.
- **Tests/validation:** No changed files or result attached to commit.
- **Follow-up:** #378 adds the first optional destination-picker flow, not covered by this trigger.

## Commit #378 — add optional Save to folder picker for URL, Archive and reviewed drops

- **SHA:** [256803a279799201de81bd7ef6a4e4e85f834f3d](https://github.com/silicon-valley-mafia/TDrive/commit/256803a279799201de81bd7ef6a4e4e85f834f3d)
- **Message:** feat(import): optional Save to picker for URL / Archive / reviewed drop imports [skip ci]
- **Author/date:** svm-mcp-reserve[bot], 2026-12-11 19:49:55 UTC.
- **Files:** Adds import-destination-preferences.ts, import-destination.ts, import-destination.dom.test.ts and ImportDestinationPicker.svelte; modifies transfers.ts, url-import-modal.ts/store, UrlImportModal.svelte and SettingsWindow.svelte; updates Archive picker props and tests.
- **Code changes:** Adds Settings > Account > “Choose where imports are saved”, default off and persisted in localStorage. When enabled, URL/Archive/reviewed browser drops show a Save to line and Change button. The picker browses folders in the currently open drive, starting at the folder captured when intake began; it shows breadcrumbs, sorts folders naturally, retries failed listings, and saves selected folder as the common parent for queued items. Archive-generated folder trees are created beneath that parent. The modal result now returns both selected rows and the final payload/destination. A reviewed drop from another folder of the same drive may join an existing review when this setting is enabled. With the preference off, imports continue into the open folder. Immediate-mode drops are not moved to the picker.
- **Root cause / motivation:** Let users choose a destination at review time without needing to navigate away and lose the current URL/file review.
- **Status:** **Initial same-drive picker implementation.** Later #381 expands to recent destinations, new folder creation and cross-drive switching.
- **Classification:** Frontend feature; destination selection; local preference; review flow.
- **Pros:** Keeps the review rows and selections intact while browsing; binds destination choice into the review result; preserves the old default behavior.
- **Cons/risks:** The initial implementation is same-drive only; another drive requires cancelling and switching first. Folder browsing results are read through getFolderContents and the current destination may have changed while a drop was staged, so the captured ID/path reconciliation matters. No server-side destination capability token is added; the backend checks active drive identity.
- **Tests/validation:** [skip ci]. Tests cover persisted setting, cross-window setting read, storage rehydration, folder ordering, path fallback, labels, destination update on confirmation and cancellation preserving the prior destination. No CI pass claimed.
- **Follow-up:** #379 updates architecture docs; #381 later expands the picker and adds history, cross-drive, retry, duplicate warning, file/clipboard link ingestion and Archive filtering.

## Commit #379 — document the import destination picker

- **SHA:** [43710f49082123ebed0486ad70f0aae071a42062](https://github.com/silicon-valley-mafia/TDrive/commit/43710f49082123ebed0486ad70f0aae071a42062)
- **Message/author/date:** docs: import destination picker [skip ci] — svm-mcp-reserve[bot], 2026-12-11 19:51:29 UTC.
- **Files/code:** Updates docs/architecture/transfers-and-mounts.md to describe the Save to row, default-off account preference, same-drive folder browser, destination inheritance for Archive tree creation, reviewed same-drive drop merging, and the restriction that another drive requires cancel/switch at this stage.
- **Motivation/status:** Documentation only.
- **Classification:** Architecture documentation.
- **Pros/cons:** Makes the current same-drive limitation explicit. The documentation is superseded by the cross-drive capability introduced in #381, so later docs or implementation must update it.
- **Tests/validation:** [skip ci]; no code or test change.
- **Follow-up:** #380 triggers exact review of the destination picker; #381 expands it across drives.

## Commit #380 — trigger CI for the import destination picker

- **SHA:** [dd1a6db5d960323b577127399f6f1a3a6caf4150](https://github.com/silicon-valley-mafia/TDrive/commit/dd1a6db5d960323b577127399f6f1a3a6caf4150)
- **Message/author/date:** ci: verify import destination picker — svm-mcp-reserve[bot], 2026-12-11 19:51:39 UTC.
- **Files/code:** No file changes; empty CI-trigger commit.
- **Motivation/status:** Validation checkpoint after #378–#379. No product change.
- **Classification:** CI orchestration.
- **Pros/cons:** Provides a discrete validation ref, but the commit itself does not prove any job passed. The prior source-side .review run log is absent after #346, so a later exact workflow result is needed.
- **Tests/validation:** No file changes; no terminal result available within this commit.
- **Follow-up:** #381 contains several new behaviors not covered by this pre-expansion trigger; assess them on later exact heads.

## Commit #381 — add cross-drive destinations, retry, file/clipboard URLs and duplicate detection

- **SHA:** [796abb77f27c18468c8ce07ab41186c5b62b0f07](https://github.com/silicon-valley-mafia/TDrive/commit/796abb77f27c18468c8ce07ab41186c5b62b0f07)
- **Message:** feat(import): new folder, recents, cross-drive, retry, file/clipboard links, duplicate check, Archive filter
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 20:18:16 UTC
- **Files:** 18 frontend files across modules, URL/Archive/destination modals, Activity details and Settings; 1,426 additions and 42 deletions.
- **Code changes:** Expands the destination preference/history store. It remembers up to five recent folders per drive and up to 50 drives, validates bounded history records and breadcrumb lengths, optionally starts at the last destination, and supports creating folders from the picker with a 255-character/name/path-character guard. The destination picker can switch among available personal/shared drives and retains the review while changing drive; it refreshes destination context and browses the remembered folder on the newly active drive. Archive picker gains a filter grammar for comma-separated glob terms (case-insensitive) and folder-path text; filtering keeps only matching files and ancestor folders.
- **Additional intake paths:** Adds URL extraction from local .txt, .csv, .tsv, .list and .md files, with a 1 MiB file-size bound and HTTP(S)-only extraction. On desktop, the modal can inspect Wails clipboard text up to 64 KiB and offer extracted links; it never auto-imports clipboard URLs without the user selecting “Add”. It deliberately skips mobile/not-ready gateway contexts and catches clipboard errors.
- **Duplicate detection:** Before queuing to the chosen parent folder, builds candidates for direct browser files, direct Archive files, selected platform variants and preflighted direct URLs when both name and positive size are known. It compares case-insensitive name plus size against the immediate destination folder listing. The user can continue anyway or skip duplicates; errors retrieving destination contents fail open, so the import proceeds rather than being blocked.
- **Retry:** Adds an Activity retry store and keeps up to 20 finished URL/Archive batches with failed or cancelled link items. Browser-staged bytes are excluded because those sources have been consumed. A retry reuses the original target folder and any Archive folder IDs already created, avoiding duplicate directory creation.
- **Queue/UI integration:** The URL modal allows switching destination drive when canSwitchURLImportDrive() says it is safe, captures the destination on confirm and records successful choices in recent history. A cross-drive switch is refused while the upload flow or URL import run is active. The modal re-preflights remaining URL rows for a changed destination generation while keeping previously successful results.
- **Root cause / motivation:** Turns the initial same-drive destination picker into a broader import workflow: recent folder reuse, cross-drive review, manual folder creation, retries, duplicate warnings, local link lists, clipboard link offers and Archive filtering.
- **Status:** **Large frontend feature expansion.** Additions are implemented in this commit; test files cover preference/history validation, folder creation and recent destinations, URL extraction, Archive filters, cross-drive destination selection, retry visibility, and Archive transfer retry/folder-ID reuse. No exact-head CI result is available from this commit or the earlier empty trigger #380.
- **Classification:** Import destination workflow; cross-drive review; retry subsystem; duplicate detection; file/clipboard ingestion; Archive picker usability.
- **Pros:** Preserves the review rather than discarding it to switch drives; provides recent destinations and new-folder creation; clipboard inspection is opt-in at the point of adding links; bounded input sizes and history reduce unbounded storage/processing; retries only links that can be fetched again and reuse created Archive folders; duplicate check is explicit and user-overridable.
- **Cons / risks:** retryFailedImports() removes the retry record and publishes the new list before checking isCurrentDestination(retry.target). If the user invokes retry while the original drive/folder is not current, the handler returns false after deleting the only retry record; the Activity action can therefore be lost instead of remaining available until the user returns to the correct destination. This needs a later test/fix or an explicit UI guarantee that the retry action is hidden/disabled until its destination is active. The duplicate check is only immediate-folder name+size, case-insensitive: it does not detect Unicode-normalization variants, hashes, nested duplicates or unknown-size entries; a listing error intentionally fails open. Local clipboard parsing relies on the desktop Wails clipboard text API and its platform availability; no clipboard bytes are uploaded automatically. switchReviewDrive() awaits the global drive switch before rechecking that the review session is still active, so closing the modal during that await could still change the app's active drive even though the now-closed session rejects afterward. The destination history is a convenience cache; old breadcrumbs can become stale and must be handled by browse failure/recovery. Retry state is in-memory and bounded, not durable across app restart; it is cleared when transfer surfaces are torn down.
- **Tests / validation:** Adds tests for remembered destination parsing/recent history and new folder names; URL extraction from CSV/notes/lists including punctuation and duplicate removal; Archive glob/path filtering; cross-drive picker visibility, recent navigation and switch handling; and Archive retry folder-ID reuse. No workflow result is attached here. Do not infer green CI from #380.
- **Follow-up:** Check whether a later commit preserves retry offers on a destination mismatch and covers the close-during-drive-switch race. Inspect duplicate detection error handling and Unicode/case normalization. #382–#384 are immediate environment/type/docs corrections; #385 is a wider import workflow expansion requiring independent scope/security review.

## Commit #382 — replace Array.prototype.at in the archive transfer test

- **SHA:** [9236faaed047493f0e689975d76a11574b25c04a](https://github.com/silicon-valley-mafia/TDrive/commit/9236faaed047493f0e689975d76a11574b25c04a)
- **Message/author/date:** test: avoid Array.prototype.at for the ES2020 lib — svm-mcp-reserve[bot], 2026-12-11 20:23:17 UTC.
- **Files/code:** frontend/src/modules/transfers.archive.dom.test.ts; replaces mock.calls.at(-1) with an explicit calls[calls.length - 1] lookup.
- **Motivation/status:** Compatibility correction because the project compiles against ES2020 library declarations, where Array.prototype.at is not available. Test-only fix; no runtime behavior changes.
- **Classification:** TypeScript target compatibility; test maintenance.
- **Pros/cons:** Preserves the latest mock-call lookup without changing runtime requirements. Slightly more verbose; no semantic change.
- **Tests/validation:** One-line test expression update; no new result attached.
- **Follow-up:** #383 avoids adding links that are already present in the review; #384 updates workflow documentation.

## Commit #383 — deduplicate file/clipboard links against items already in the review

- **SHA:** [10fab70736eb59cd31311aa6770d68742137c654](https://github.com/silicon-valley-mafia/TDrive/commit/10fab70736eb59cd31311aa6770d68742137c654)
- **Message/author/date:** fix(import): file/clipboard links skip ones already listed; test fixtures use drop ids — svm-mcp-reserve[bot], 2026-12-11 20:28:07 UTC.
- **Files/code:** UrlImportModal.svelte and url-import-destination.dom.test.ts. appendURLs() now returns the number appended, filters out URLs already represented by review rows, and emits an “already in the list” note when none are new. The tests open the modal with an actual dropped URL row (drop-url-1) and confirm clipboard/file additions do not duplicate it; the CSV test also includes a duplicate link.
- **Root cause/motivation:** File/clipboard link extraction could append a URL that had already arrived as a dropped/reviewed row, creating duplicate queue entries.
- **Status:** **Production UI fix with DOM regression coverage.**
- **Classification:** Import list deduplication; review UX.
- **Pros/cons:** Avoids re-adding identical URL strings from these secondary intake sources and reports when everything was already present. Comparison is exact-string against current review rows; canonical URL equivalence (case/fragment/query normalization) is not established by this patch.
- **Tests/validation:** Tests cover clipboard and CSV additions when the review already contains the same dropped URL; no workflow result attached.
- **Follow-up:** #384 describes the expanded destination/retry/link intake; continue to inspect canonical duplicate handling separately from destination-folder duplicate detection.

## Commit #384 — document cross-drive destinations, retry and additional link intake

- **SHA:** [309dc262239ac4ecd8e08178fbca416571c05efe](https://github.com/silicon-valley-mafia/TDrive/commit/309dc262239ac4ecd8e08178fbca416571c05efe)
- **Message/author/date:** docs: import destination picker, retry, duplicates, file/clipboard links, Archive filter [skip ci] — svm-mcp-reserve[bot], 2026-12-11 20:28:27 UTC.
- **Files/code:** docs/architecture/transfers-and-mounts.md only. Expands the destination section to cover New folder, five recent destinations per drive, optional last-folder startup, cross-drive switching while retaining review selections/results, re-preflighting links after a drive change, duplicate warning behavior, failed/cancelled URL/Archive retries, local URL-list file import, desktop clipboard offers, and Archive glob/path filters.
- **Motivation/status:** Documentation-only update to reflect #381 and the previous same-drive picker description.
- **Classification:** Architecture documentation; workflow specification.
- **Pros/cons:** Removes obsolete “cannot cross drives” description and explains the new workflows and limits. The duplicate section says known-size links and Archive files are checked before queueing, but implementation is a best-effort immediate-folder name+size comparison and fails open when listing fails; readers should not treat it as content-hash deduplication. Retry remains in-memory and excludes consumed browser File bytes.
- **Tests/validation:** [skip ci]; no code/tests changed.
- **Follow-up:** #385 introduces a broader import pipeline (playlist expansion, download-ahead, speed limit, checksums, rename, filters, history, presets, pause and shortcuts); audit each backend/UI subsystem and test contract separately.


## Commit #385 — add advanced import controls, playlists, checksums and download-ahead

- **SHA:** [052513f6f1c64c5d6585b00b241062b73b4f2355](https://github.com/silicon-valley-mafia/TDrive/commit/052513f6f1c64c5d6585b00b241062b73b4f2355)
- **Message:** URL import: playlists, download-ahead, speed limit, checksums, rename, filters, history, presets, pause, shortcuts [skip ci]
- **Author/date:** svm-mcp-reserve[bot] — 2026-12-11 21:00:40 UTC.
- **Files:** 23 files across backend URL acquisition/download/limits/playlist, App prefetch, frontend API/transfer/model, Archive picker, URL modal, settings, feature layer, and focused tests; 2,448 additions and 62 deletions.
- **Code changes — rate control and integrity:** Adds a configurable process-wide URL-import speed limit, clamps non-zero values to an implementation-defined floor/maximum, applies a shared token bucket to Go HTTP readers, and stretches the overall timeout to accommodate the cap. External helper processes receive a rate share calculated when each starts. Adds parsing for Repr-Digest, Content-Digest, legacy Digest and Content-MD5; supported checksums are ranked by strength and the selected digest is verified against the staged file when the response is not content-encoded.
- **Code changes — playlists:** Adds YouTube playlist/channel recognition and flat listing through yt-dlp, capped at 50 video entries. It preserves title/duration/total/truncation metadata, filters duplicates and unavailable/private/deleted entries, and normalizes selected videos into ordinary video watch URLs.
- **Code changes — prefetch:** Adds an App-owned prefetch manager for URL/platform and Archive file acquisition. It deduplicates a prefetch by batch/source key, caps pending downloads at two per batch, tracks progress/stage, and lets the import path take the staged result once. Batch cancellation/removal cancels still-owned prefetches and asynchronously removes their staging directories. Prefetch calls reserve normal item/byte budget before acquisition.
- **Code changes — review tools:** Adds per-item filename overrides; playlist selection; one-copy-per-file Archive mode; file-type/size filters; download speed/concurrency and download-ahead preferences; media format presets; bounded recent-link history with URL-secret redaction; and a keyboard shortcut to open import review. Settings expose these preferences and the URL modal carries per-item options through the shared transfer path.
- **Root cause / motivation:** Extend URL import from preflight-and-queue into a richer review and acquisition pipeline with playlist expansion, staged downloads ahead of queue order, user-configurable download behavior, integrity verification and more granular selection.
- **Status:** **Broad feature implementation.** #386 updates generated bindings, #387 corrects enum/UI placement and #388 documents the new behavior. CI on this feature head is not established by the inspected commits alone.
- **Classification:** Backend download controls; checksum validation; playlist resolver; prefetch lifecycle; review tooling; user preferences; keyboard integration.
- **Pros:** Digest verification can detect byte mismatches when a supported digest is published; prefetch can overlap user review/earlier uploads with later download work; the prefetch queue is bounded and handover is one-shot; playlists are bounded; per-item name/format/filter settings improve selection.
- **Cons / risks:** The speed limit is not a strict aggregate cap across all acquisition owners. Go HTTP readers use one shared token bucket, but urlToolRateLimit assigns a rate to each external helper only when it starts; an already-running helper is not rebalanced when another starts or exits. A first helper can therefore continue at the original full limit while a second helper starts at a divided rate, temporarily exceeding the configured aggregate. A dynamic shared scheduler or explicit documentation is needed. Digest verification is skipped for content-encoded responses and when no supported digest is present. YouTube playlist support is capped at 50 and depends on yt-dlp. Prefetch consumes batch item/byte budget before the user confirms import and transfers ownership out of the manager at take; the importing path must guarantee staged cleanup on every success/failure/cancellation path. The helper process rate floor can itself make the sum exceed the cap if enough helpers run concurrently. Recent-link secret redaction is best-effort. This commit adds many unrelated user-facing controls and meaningfully expands the scope from the earlier F1-only direction.
- **Tests / validation:** Adds Go tests for checksum selection/mismatch, cancellation-aware pacing, helper-rate calculation and YouTube playlist recognition/parsing; adds prefetch lifecycle tests for single handover, max two pending, batch-drop cleanup and cancellation. Adds frontend review-tool tests. Tests cover selected helper/rate cases, but do not demonstrate live YouTube compatibility, strict aggregate bandwidth scheduling across a changing helper set, every encoded/checksum case, or every prefetch cleanup race. No post-#385 all-green CI result is claimed.
- **Follow-up:** #386 regenerates bindings; #387 fixes enum/control placement; #388 documents advanced behavior. Continue auditing whether the transfer path cleans staged results after prefetch is taken, and whether rate changes are applied to already-running helpers.

## Commit #386 — regenerate Wails bindings for advanced URL import APIs

- **SHA:** [1840540d08e6335d7860871bc496abd7eaaec86e](https://github.com/silicon-valley-mafia/TDrive/commit/1840540d08e6335d7860871bc496abd7eaaec86e)
- **Message/author/date:** Regenerate bindings for URL import options, prefetch, speed limit and playlists — svm-mcp-reserve[bot], 2026-12-11 21:08:40 UTC.
- **Files/code:** Updates generated backend file models/index and App model/index bindings. Adds URLImportPlaylist/URLImportPlaylistEntry DTOs, the playlist preflight enum value, URLImportRequest, ImportURLWithOptions, PrefetchArchiveFile, PrefetchURLImport and SetURLImportSpeedLimit. It also updates the EndURLImportBatch generated comment to mention unused prefetch cleanup.
- **Motivation/status:** Synchronizes TypeScript generated bindings with the backend API and DTOs introduced in #385. Generated-code-only change.
- **Classification:** Wails binding regeneration; API contract sync.
- **Pros/cons:** Gives frontend typed access to new playlist/request/prefetch methods. This commit initially places the playlist enum entry in the middle of the generated enum block; #389 moves it to the end, so #386’s exact generated enum layout is not the final form.
- **Tests/validation:** No test changes and no independent generator/CI result attached to this commit.
- **Follow-up:** #387 corrects enum placement and filter control styling; #389 regenerates the enum ordering again.

## Commit #387 — correct playlist state enum placement and separate the filter control

- **SHA:** [d8bbc55dd202149698ca3e2cf04522b2c8eb31c7](https://github.com/silicon-valley-mafia/TDrive/commit/d8bbc55dd202149698ca3e2cf04522b2c8eb31c7)
- **Message/author/date:** Keep the playlist preflight state in the main enum block; separate filter select from variant selects [skip ci] — svm-mcp-reserve[bot], 2026-12-11 21:23:50 UTC.
- **Files/code:** Changes backend/services/file/url_media.go and url_playlist.go plus frontend/src/ui/modals/UrlImportModal.svelte. Moves the playlist-state constant into the primary preflight enum/type block and separates the file-filter select presentation from media-variant selectors.
- **Motivation/status:** Correct the playlist state declaration/layout and avoid applying media-format selector styling/behavior to the file filter control. Small implementation/UI correction.
- **Classification:** Backend enum organization; frontend control styling.
- **Pros/cons:** Makes the state part of the normal preflight vocabulary and improves the visual distinction between filtering and format selection. This commit is superseded by #389’s generated binding adjustment to place the playlist enum at the end of the generated enum block.
- **Tests/validation:** No test additions and no workflow result attached.
- **Follow-up:** #388 documents the controls; #389 contains the follow-up generated binding layout correction.

## Commit #388 — document playlists, prefetch, speed limits and review tools

- **SHA:** [8010ac8e3294f83bdbf4164bb86d742c56f46241](https://github.com/silicon-valley-mafia/TDrive/commit/8010ac8e3294f83bdbf4164bb86d742c56f46241)
- **Message/author/date:** Document playlists, prefetch, speed limits, checksums and review tools [skip ci] — svm-mcp-reserve[bot], 2026-12-11 21:24:36 UTC.
- **Files/code:** Updates docs/architecture/transfers-and-mounts.md to describe playlist expansion, item options/renaming, checksum validation, download-ahead, configurable rate/concurrency, format presets, filters, recent-link history, keyboard entry and staged-result transfer from prefetch to normal import.
- **Motivation/status:** Architecture documentation only; aligns the design guide with #385–#387.
- **Classification:** Architecture documentation; feature handover.
- **Pros/cons:** Gives maintainers a high-level explanation of the expanded workflow. The rate-limit section should not imply a strict aggregate cap while helper processes are assigned static launch-time shares and are not dynamically rebalanced. Prefetch ownership and budget consumption also require careful description.
- **Tests/validation:** Documentation-only change; no CI result claimed.
- **Follow-up:** #389 adjusts the generated playlist enum entry; later commits should be checked for prefetch cleanup, rate scheduling and playlist correctness.

## Commit #389 — regenerate playlist enum bindings at the end of the generated enum

- **SHA:** [323aa6296e21e1287fcf6b03e98a2e8839a586ce](https://github.com/silicon-valley-mafia/TDrive/commit/323aa6296e21e1287fcf6b03e98a2e8839a586ce)
- **Message/author/date:** Regenerate bindings — svm-mcp-reserve[bot], 2026-12-11 21:29:12 UTC.
- **Files/code:** frontend/bindings/TDrive/backend/services/file/models.ts only. Removes the URLImportPreflightPlaylist enum entry from immediately after Archive and adds it at the end after Unavailable; one line added and five removed.
- **Root cause / motivation:** Aligns generated enum ordering with the backend source declaration after #387 moved the playlist constant to the end of the state block.
- **Status:** **Generated binding correction.** No runtime implementation change.
- **Classification:** Generated code; enum declaration synchronization.
- **Pros/cons:** Keeps generated TypeScript enum layout aligned with source order. The patch is limited to the generated enum and avoids unrelated churn.
- **Tests/validation:** No tests changed; no workflow result supplied by the commit.
- **Follow-up:** Continue with #390’s transport/SSRF and filename hardening; verify generated bindings from the official generator after further backend DTO/API changes.


## Commit #390 — harden partial HTTP responses, timeout classification, numeric hosts and filenames

- **SHA:** [da4adee151b908b30f96876bff899f6d97a3cf2d](https://github.com/silicon-valley-mafia/TDrive/commit/da4adee151b908b30f96876bff899f6d97a3cf2d)
- **Message/date:** url import: harden partial responses, header timeouts, numeric hosts, invisible filename chars [skip ci] — 2026-12-11 22:31:37 UTC.
- **Files/code:** backend/services/file/url_download.go. Adds ErrURLDownloadPartialResponse; rejects HTTP 206 from a normal GET unless Content-Range covers the whole representation and known Content-Length equals the total. Adds isURLTimeout for net.Error transport timeouts. Adds numericLookingHost to reject abbreviated, integer, octal and hexadecimal IPv4 spellings before resolution. Extends filename sanitation to Unicode line/paragraph separators and U+200B/U+2060/U+FEFF/U+00AD.
- **Motivation/status:** Prevent partial files from being staged as complete, classify dial/TLS/header timeouts accurately, close alternate numeric-address SSRF paths and remove deceptive invisible filename characters. Production hardening; #391–#393 refine/test it.
- **Classification:** HTTP validation; timeout taxonomy; SSRF hostname validation; filename security.
- **Pros/cons:** Rejects known partial 206 responses and common legacy numeric host forms. numericLookingHost also treats any numeric final DNS label as unsafe (the test includes example.123), a conservative false-positive possibility for unusual hosts.
- **Tests/validation:** No new tests here; #393 adds broad 206, timeout, numeric-host and filename coverage.
- **Follow-up:** Ensure the external-tool proxy uses the same final host check and retain exact-head Linux/Windows evidence.

## Commit #391 — remove a duplicate blocked-error check

- **SHA:** [a41c223f71503e9aa4b2dacbc8bd17aed88177c8](https://github.com/silicon-valley-mafia/TDrive/commit/a41c223f71503e9aa4b2dacbc8bd17aed88177c8)
- **Message/date:** url import: drop duplicate blocked check [skip ci] — 2026-12-11 22:31:47 UTC.
- **Files/code:** backend/services/file/url_download.go; removes three lines from Download error handling because the blocked-error case was already returned immediately above.
- **Motivation/status:** Dead-code cleanup only; no observable behavior change.
- **Classification:** Redundant branch removal.
- **Tests/validation:** No tests or CI result supplied.
- **Follow-up:** #392 carries numeric-host rejection into the egress proxy.

## Commit #392 — refuse inet_aton-style numeric hosts in the helper egress proxy

- **SHA:** [50ab35bbf56effa6b1dcfbe6019ec77c76e22b3b](https://github.com/silicon-valley-mafia/TDrive/commit/50ab35bbf56effa6b1dcfbe6019ec77c76e22b3b)
- **Message/date:** url import: egress dialer refuses inet_aton-style hosts [skip ci] — 2026-12-11 22:31:56 UTC.
- **Files/code:** backend/services/file/url_egress_proxy.go; policyDialer now rejects numericLookingHost(host) alongside empty or malformed hosts.
- **Motivation/status:** External helpers must not reach private destinations through numeric host aliases even if the ordinary URL preflight is bypassed. Production egress hardening.
- **Classification:** SSRF policy; helper network boundary.
- **Pros/cons:** Applies the shared numeric host predicate at the proxy's final outbound dial. Inherits its conservative numeric-final-label behavior.
- **Tests/validation:** One-line change; no new test in this commit. #393 adds the adversarial suite.
- **Follow-up:** Keep the direct downloader and helper proxy on the same host-validation policy.

## Commit #393 — add adversarial server, SSRF, filename, race, leak, fuzz and Windows tests

- **SHA:** [b44cd18275927bb35641339f46a67f7c847a8c97](https://github.com/silicon-valley-mafia/TDrive/commit/b44cd18275927bb35641339f46a67f7c847a8c97)
- **Message/date:** url import: misbehaving-server, SSRF, filename, race, leak, fuzz and Windows tests [skip ci] — 2026-12-11 22:34:19 UTC.
- **Files:** url_download_windows_test.go (57 lines), url_fuzz_test.go (113), url_hardening_test.go (523), url_stress_test.go (227); 920 additions.
- **Tests:** Misbehaving-server matrix covers short bodies, partial 206, malformed/missing Content-Range, endless chunks, oversized lengths, header/body stalls, unsafe redirects, redirect loops, HTML disguised as binary, 204/500 and path traversal. Raw HTTP tests cover conflicting/negative Content-Length, invalid chunks, malformed status/header lines and truncated bodies. SSRF matrix covers private/link-local/metadata IPs, mixed public/private DNS, IPv6 mapped/NAT64/Teredo/unspecified/loopback/zone IDs, numeric aliases, credentials, ports and schemes, plus DNS rebinding from a public preflight answer to loopback at download time. Filename tests cover Windows reserved names, ADS colons, bidi/invisible characters, Unicode separators, traversal, truncation and UTF-8. Fuzz targets cover filename sanitation, Content-Disposition parsing, URL validation and numeric hosts. Stress tests cover 200-file descriptor leaks, ResolveMany race/order and cancellation before staging. Windows-only test covers a staging path over 300 characters and reserved Windows names.
- **Motivation/status:** Extend security and reliability coverage beyond ordinary happy paths. Test suite added; this commit does not itself show that the new tests passed.
- **Classification:** Security tests; fuzz targets; race/stress/resource-leak tests; platform-specific Windows tests.
- **Pros/cons:** Broad coverage includes DNS rebinding and staging cleanup. Fuzz seeds are not sustained fuzz campaigns; descriptor accounting is Linux-specific; the Windows test must run on Windows CI.
- **Tests/validation:** Adds test code only; no passing workflow result is attributed to this commit.
- **Follow-up:** Confirm Linux, Windows, race and fuzz lanes execute and pass on a later exact head.

## Commit #394 — hook cloud share-link rewrites into URL preflight/download

- **SHA:** [df759b280f1c96266db225959a2f21084d3ecb9b](https://github.com/silicon-valley-mafia/TDrive/commit/df759b280f1c96266db225959a2f21084d3ecb9b)
- **Message/date:** url import: rewrite Google Drive/Docs, Dropbox and OneDrive share links to direct downloads [skip ci] — 2026-12-11 22:35:17 UTC.
- **Files/code:** backend/services/file/url_download.go. Adds Provider to URLImportPreflightResult and invokes cloudShareDirectURL before playlist/platform/direct-file resolution and before Download. If the rewritten cloud endpoint still returns HTML, preflight returns a provider-specific inaccessible message rather than treating it as a generic media page.
- **Motivation/status:** Viewer links need to be normalized to direct file/export endpoints and continue through the ordinary URL policy. Hook only; #395 adds rewrite rules/tests.
- **Classification:** Cloud share provider integration; URL normalization.
- **Pros/cons:** Same transformation is applied at preflight and download, and the UI can show a provider label. Supported URL patterns are limited to those recognized by the rewriter.
- **Tests/validation:** No test in this commit; #395 adds representative provider cases.
- **Follow-up:** Keep strict host/path matching and validate provider-specific redirect behavior.

## Commit #395 — implement and test cloud share-link rewrites

- **SHA:** [20bcb975af0e4832dc9c5463ef40dae153a6ed3f](https://github.com/silicon-valley-mafia/TDrive/commit/20bcb975af0e4832dc9c5463ef40dae153a6ed3f)
- **Message/date:** url import: cloud share link rewriter and tests [skip ci] — 2026-12-11 22:36:00 UTC.
- **Files:** Adds url_cloud_share.go (115 lines) and url_cloud_share_test.go (54).
- **Code changes:** Rewrites Google Drive file/open/uc/Workspace shares to drive.usercontent.google.com/download with export=download, confirm=t and optional validated resourcekey. Google Docs document/spreadsheet/presentation/drawing links become DOCX/XLSX/PPTX/PDF exports. Dropbox s/scl/sh links are normalized to dl=1. 1drv.ms/OneDrive shares are converted to the shares API's u! base64url URL; supported SharePoint paths gain download=1. All rewritten URLs pass through the ordinary public-IP/redirect policy.
- **Motivation/status:** Support common public cloud shares without generic viewer-page extraction. Provider rewriter and unit tests added.
- **Classification:** Provider integration; URL rewrite; direct-download routing.
- **Pros/cons:** Exact recognized hosts/paths only; validates IDs and keeps unrelated links untouched. Provider endpoint behavior can change; tests do not cover live auth, quotas, password restrictions, large-file confirmation or every tenant-specific variant. Google Docs export is a format conversion, not a native online document.
- **Tests/validation:** Table-driven test covers representative Google Drive, Docs, Dropbox, OneDrive/SharePoint and rejects unsupported/unrelated URLs. No CI result claimed.
- **Follow-up:** Verify public/restricted live share behavior without weakening the URL security policy.

## Commit #396 — add cache-space state and cloud-provider row details

- **SHA:** [225d1106b93c240ece8f6b7a07ed48800f42caf2](https://github.com/silicon-valley-mafia/TDrive/commit/225d1106b93c240ece8f6b7a07ed48800f42caf2)
- **Message/date:** url import: flag items that cannot fit in the cache folder; show cloud provider and row messages [skip ci] — 2026-12-11 22:37:45 UTC.
- **Files/code:** Updates backend/services/file/url_download.go, frontend/src/api/files.ts, frontend/src/modules/url-import-model.ts, UrlImportModal.svelte and internal/app/app.go. Adds URLImportPreflightNoSpace and InsufficientSpace; normalizes provider/message fields and renders provider/type/size/row-specific information. ResolveURLImports calls AnnotateURLImportSpace after resolution when cache directory lookup succeeds.
- **Motivation/status:** Detect known items that cannot be staged while retaining the 1 GiB reserve before user confirmation. State/UI plumbing; calculation follows in #397.
- **Classification:** Storage preflight; provider UX; queue validation.
- **Pros/cons:** Converts a predictable download-stage failure into a review-time explanation. The boolean InsufficientSpace duplicates the no-space state and needs to remain consistent.
- **Tests/validation:** No new tests in this commit; #397 supplies helper coverage.
- **Follow-up:** Check per-item calculation against simultaneous prefetch use.

## Commit #397 — annotate preflight results that exceed available cache space

- **SHA:** [8298c746f7d998cd022bb8a30b55492133c3e3ed](https://github.com/silicon-valley-mafia/TDrive/commit/8298c746f7d998cd022bb8a30b55492133c3e3ed)
- **Message/date:** url import: free-space check during review [skip ci] — 2026-12-11 22:38:01 UTC.
- **Files:** Adds backend/services/file/url_import_space.go (50 lines) and url_import_space_test.go (47).
- **Code changes:** Reads free cache space once, subtracts the mandatory 1 GiB reserve, and marks each valid result with known positive size as no-space if that one item exceeds the remaining budget. Unknown-size/non-valid rows are unchanged; statfs errors leave rows unchanged. Adds human-readable byte formatting.
- **Motivation/status:** Move insufficient-storage feedback to review time. Implementation and two focused tests added.
- **Classification:** Disk budget preflight; storage validation.
- **Pros/cons:** Preserves the reserve and clearly communicates required/available space. The same available budget is compared independently to every row; it does not aggregate bytes of multiple prefetches. #385 allows two pending prefetch downloads per batch, so two individually fitting items can jointly exceed available cache space and race their start-time free-space checks. There is no reservation of predicted bytes during preflight.
- **Tests/validation:** Tests cover within-budget/no-space, unknown/invalid rows, statfs failure and formatting. No CI result claimed.
- **Follow-up:** Reconcile the single-item staging assumption with concurrent download-ahead; add a cache reservation or aggregate budget at prefetch start.

## Commit #398 — copy public Telegram post attachments into My Drive natively

- **SHA:** [fb37a7ef3b71612be1b2e8232d30befecc570adf](https://github.com/silicon-valley-mafia/TDrive/commit/fb37a7ef3b71612be1b2e8232d30befecc570adf)
- **Message/date:** url import: copy public Telegram posts into My Drive [skip ci] — 2026-12-11 22:41:06 UTC.
- **Files:** Adds internal/app/url_telegram_post.go (237 lines) and url_telegram_post_test.go (51).
- **Code changes:** Parses public t.me/telegram.me post URLs, including /s/ preview routes, rejecting private /c/, invites, malformed IDs, ports, credentials and other hosts. Preflight resolves the source without connecting it or causing side effects. On confirm it connects an unconnected public source through the existing permission gate, finds the message attachment and calls the existing journaled SaveSourceCopies path to copy within Telegram into My Drive. It refuses encryption before doing work and emits a copying stage. If My Drive is active it uses the reviewed parent folder; otherwise it targets the My Drive root.
- **Motivation/status:** Avoid downloading and uploading bytes already hosted by Telegram. Backend source-copy flow and parser/refusal tests added.
- **Classification:** Native provider/source-copy integration; permission checks; transfer routing.
- **Pros/cons:** Uses existing permission gates and copy identity, avoids re-upload and keeps preflight side-effect-free. Only copyable attachments in supported public post formats work. Destination behavior is surprising when another drive is active: the reviewed target is ignored and the copy goes into My Drive root. Encryption is refused, which the review UI should explain before queueing.
- **Tests/validation:** Tests cover URL parsing/rejections and encryption refusal before backend work. No CI pass claimed.
- **Follow-up:** Test connected/unconnected sources, protected channels, text-only/deleted posts, copy failures and destination selection UX.

## Commit #399 — route Telegram post URLs through native source copy

- **SHA:** [cf68c6e8992d617824cb51143406519087ad691d](https://github.com/silicon-valley-mafia/TDrive/commit/cf68c6e8992d617824cb51143406519087ad691d)
- **Message/date:** url import: route Telegram post links through source copy [skip ci] — 2026-12-11 22:41:12 UTC.
- **Files/code:** Adds Telegram preflight state and frontend normalization/label; ResolveURLImports partitions Telegram links out from downloader ResolveMany while preserving result order. ImportURLWithOptions dispatches these rows to importTelegramPost; PrefetchURLImport is a no-op because there is no HTTP payload to fetch. Queue gate accepts Telegram state.
- **Motivation/status:** Connect the source-copy path to the shared review and queue instead of trying to download a Telegram web page.
- **Classification:** Provider preflight; queue routing; acquisition ownership.
- **Pros/cons:** Mixed batches retain order and avoid unnecessary HTTP prefetch. No-op prefetch must not be mistaken for completed work; the actual copy is done in the import operation. Requires generated binding/state synchronization.
- **Tests/validation:** No new test files in this commit; #398 supplies parser/refusal tests. No CI result claimed.
- **Follow-up:** Verify generated bindings and test mixed batches, copy-stage progress and failure behavior.

## Commit #400 — paginate long YouTube playlists and channels

- **SHA:** [d3bd06abbbb3f901f74d475f5d7454772c2a28d3](https://github.com/silicon-valley-mafia/TDrive/commit/d3bd06abbbb3f901f74d475f5d7454772c2a28d3)
- **Message/date:** url import: load more videos of long playlists and channels [skip ci] — 2026-12-11 22:42:37 UTC.
- **Files:** backend/services/file/url_playlist.go, frontend/src/api/files.ts, frontend/src/modules/url-import-model.ts and internal/app/url_archive_import.go.
- **Code changes:** Adds a 2,000-position ceiling and Start/NextStart metadata. ResolvePlaylistPage canonicalizes the YouTube list URL again, validates the 1-based page start, and asks yt-dlp for a 50-position window. Adds ListURLImportPlaylistPage bound to current destination and preflight session. Frontend normalizes NextStart and exposes a page-fetch API wrapper.
- **Motivation/status:** Allow users to inspect larger lists beyond the initial 50 entries while keeping each page bounded. Backend and API added; UI appears in #401.
- **Classification:** Playlist pagination; bounded metadata retrieval; preflight-session binding.
- **Pros/cons:** Re-canonicalizes input, caps page size and total range, and ties calls to the review session/destination. No new pagination tests are present here; generated App bindings also need to include the new method.
- **Tests/validation:** No test changes or CI result supplied.
- **Follow-up:** Add tests for page bounds, repeated pages, duplicates, deleted entries, cancellation and the 2,000-position cap.

## Commit #401 — add the playlist “Load 50 more videos” action

- **SHA:** [eacc8134f478020f0739092e0adc41084f2c1665](https://github.com/silicon-valley-mafia/TDrive/commit/eacc8134f478020f0739092e0adc41084f2c1665)
- **Message/date:** url import: Load more button for playlists [skip ci] — 2026-12-11 22:43:08 UTC.
- **Files:** frontend/src/modules/url-import-model.ts and frontend/src/ui/modals/UrlImportModal.svelte.
- **Code changes:** Makes nextStart optional for older payloads; adds per-playlist loading/error state and loadMorePlaylist. Captures preflight ID/channel/generation, ignores stale responses after close/reopen, appends unseen video URLs and updates total/truncated/nextStart. Renders a Load 50 more videos button and an error/retry message.
- **Motivation/status:** Surface the bounded page API without letting old page results mutate a new review.
- **Classification:** Playlist UX; async state/generation guard.
- **Pros/cons:** Reuses the same review session and filters duplicate URLs. No focused DOM/API tests are added in this commit; behavior is unverified by test output.
- **Tests/validation:** No tests or workflow result supplied.
- **Follow-up:** Add tests for loading, error retry, repeated pages, selection preservation and modal closure while a page request is pending.

## Commit #402 — register CLI import command and JSON dispatch

- **SHA:** [27c34d5354073109d93d8933aeea6de929371be7](https://github.com/silicon-valley-mafia/TDrive/commit/27c34d5354073109d93d8933aeea6de929371be7)
- **Message/date:** cli: wire tdrive import into dispatch, JSON mode and help [skip ci] — 2026-12-11 22:46:21 UTC.
- **Files:** cmd/tdrive/help.go, machine.go and main.go.
- **Code changes:** Registers import in command dispatch, explicit-drive support and machine command specs; adds help for direct/cloud/platform links, encryption, extraction, destination, format preset, keep-going and JSON output. Help says signed query strings are never printed and directs Telegram, Archive items and YouTube playlists to the app.
- **Motivation/status:** Expose local URL downloading and daemon upload to CLI and automation. Routing/help only; #403 implements it.
- **Classification:** CLI command registry; machine-readable command support.
- **Pros/cons:** Integrates with standard command help and requires explicit drive in JSON mode. Its signed-URL promise is contradicted by #403's JSON result structure.
- **Tests/validation:** No test changes or CI result in this commit.
- **Follow-up:** Audit CLI data redaction and multi-file staging in #403.

## Commit #403 — implement local CLI URL/platform download and daemon upload

- **SHA:** [161ceb91f587ea080a12e3f110944434412ee9c6](https://github.com/silicon-valley-mafia/TDrive/commit/161ceb91f587ea080a12e3f110944434412ee9c6)
- **Message/date:** cli: tdrive import <url...> [skip ci] — 2026-12-11 22:46:24 UTC.
- **Files:** Adds cmd/tdrive/import.go (388 lines) and import_test.go (67).
- **Code changes:** Adds parser for up to 100 URLs and options --encrypt, --extract, --dest, --preset (best/smallest/audio/height) and --keep-going. Each link is resolved locally with URLDownloader; valid/unknown-size files are downloaded into private cache staging, platform pages acquire one available variant per media item according to the chosen preset, and staged outputs are uploaded through daemon UploadInDrive. Archive/playlist multi-file states and Telegram posts direct users to app import. JSON mode outputs per-file records and totals; terminal errors redact credentials, query strings and fragments.
- **Motivation/status:** Provide a CLI path for direct/cloud/platform URLs while reusing the existing daemon upload interface.
- **Classification:** CLI feature; local URL acquisition; daemon upload; machine JSON.
- **Pros/cons:** Reuses the same URLDownloader security rules; caps a command at 100 links; supports keep-going and media presets; staged directories are cleaned after upload. However, importResult.URL stores the raw URL and runMachineImport serializes it directly, leaking signed query values and userinfo in JSON despite the redaction helper and the #402 help claim. The unit test validates redactImportURL alone, not the actual JSON result path. For a platform page, all selected media are staged before uploading any, which increases peak cache use. CLI intentionally does not import Telegram/Archive/playlist listing items itself.
- **Tests/validation:** Adds parser, preset selection and redaction helper tests. No test covers JSON URL redaction. No passing CI claimed.
- **Follow-up:** Redact importResult.URL at serialization and add a signed-URL JSON regression. Consider streaming one platform media acquisition into upload at a time to reduce staging peak.

## Commit #404 — fix playlist resolver error redeclaration

- **SHA:** [d86513c29ef51bd3fc921829d273eaa06ee70f16](https://github.com/silicon-valley-mafia/TDrive/commit/d86513c29ef51bd3fc921829d273eaa06ee70f16)
- **Message/date:** url import: fix playlist page err shadowing [skip ci] — 2026-12-11 22:46:38 UTC.
- **Files/code:** backend/services/file/url_playlist.go; one-line change reuses the function's existing err variable instead of attempting a short declaration with no new variable.
- **Motivation/status:** Fixes a Go compile error introduced by the earlier playlist page implementation. Build correction; no semantic behavior change.
- **Classification:** Go compilation fix.
- **Pros/cons:** Corrects variable redeclaration and retains normal error propagation. The immediate #400 code was not compile-validated before this fix.
- **Tests/validation:** One-line fix; no test or CI result included.
- **Follow-up:** Verify the corrected code compiles and run page-resolution tests.

## Commit #405 — add opt-in archive extraction and media extras

- **SHA:** [f19529be10b6771315e95a5b062d6678158c419c](https://github.com/silicon-valley-mafia/TDrive/commit/f19529be10b6771315e95a5b062d6678158c419c)
- **Message/date:** url import: unpack downloaded archives and embed subtitles/cover art (opt-in) [skip ci] — 2026-12-11 22:50:42 UTC.
- **Files:** backend/services/file/url_acquire.go, url_download.go, internal/app/app.go and url_import_prefetch.go.
- **Code changes:** Adds EmbedMediaExtras on URLDownloader. When enabled with FFmpeg and a supported MP4/M4V/MOV/MKV/M4A/MKA/MP3 container, yt-dlp embeds thumbnails as JPG and, for non-audio-only media, downloads/embeds subtitles (all languages except live_chat). Adds Extract and MediaExtras to URLImportRequest. The prefetch key distinguishes media-extra requests so a stage without extras is not reused. Adds importURLSourceWithUpload; when Extract is enabled for a recognized archive, it renames the staged payload to a safe archive name and calls existing RunImport to unpack into a folder.
- **Motivation/status:** Offer opt-in archive unpacking and caption/cover-art embedding without changing defaults. Backend path only; #406 adds frontend payload wiring.
- **Classification:** Archive extraction integration; media post-processing; request identity.
- **Pros/cons:** Reuses the existing archive import pipeline and makes extras opt-in. No tests are added. The yt-dlp staging output selector must distinguish the main media from subtitle/thumbnail sidecars; if it relies solely on largest file, tiny audio may be smaller than artwork. Extraction failure/cancellation must still remove staged private data. Generated request DTOs need synchronization.
- **Tests/validation:** No tests or CI result supplied.
- **Follow-up:** Test tiny audio vs artwork, subtitles, FFmpeg missing, allowed containers and cancellation cleanup; verify RunImport path safety and error cleanup.

## Commit #406 — wire archive extraction, media extras, source provenance and unfinished-import offers

- **SHA:** [c0b5f7785a4560828f3bca76a6b2a94e90569622](https://github.com/silicon-valley-mafia/TDrive/commit/c0b5f7785a4560828f3bca76a6b2a94e90569622)
- **Message/date:** url import: frontend wiring for unpack, media extras, source links and resumable queue [skip ci] — 2026-12-11 22:51:36 UTC.
- **Files:** frontend/src/api/files.ts and frontend/src/modules/transfers.ts; 61 additions and 7 deletions.
- **Code changes:** Extends the frontend URLImportRequest payload with extract/mediaExtras and passes them through to the backend. Transfer rows query Settings for archive extraction and media extras, choose ImportURLWithOptions when options are needed, include mediaExtras in prefetch, remember source URL by uploaded drive/file ID and track pending non-data-URI URLs until the row settles. Adds offerPendingImports() to display a notification for pending URLs when persistence is enabled; its Review action clears pending links and reopens them in the current folder.
- **Motivation/status:** Connect #405 options to the transfer queue and offer recovery of URL rows still running when TDrive last closed.
- **Classification:** Frontend transfer integration; source provenance; unfinished queue recovery.
- **Pros/cons:** Tracks pending URL work and removes the marker in finally; avoids persisting data URI/browser File bytes. The new import is incomplete at this exact head: transfers.ts imports ./import-extras, but the frontend/src/modules tree at this SHA contains no import-extras module or index, so this is a concrete TypeScript build blocker unless a later commit adds it. FeatureLayer.svelte at this SHA does not call offerPendingImports(); I found no other call site in the inspected source, so startup notification wiring remains unproven. Wails request DTO generation predates Extract/MediaExtras and the new ListURLImportPlaylistPage App method also needs binding synchronization. offerPendingImports clears the pending set before it knows importURLsForCurrentFolder can open a review, so missing active destination/virtual-view rejection could lose the recovery list. Pending recovery preserves URLs only; it does not prove preservation of playlist variant, rename, encryption, destination or other item options.
- **Tests/validation:** No new tests or CI results. Exact-SHA tree listing confirmed no import-extras module under frontend/src/modules; FeatureLayer.svelte at the same SHA did not invoke offerPendingImports().
- **Follow-up:** Add and test import-extras store/preferences, hook pending review recovery into startup activation, preserve the pending list if review open fails, regenerate Wails bindings and add tests for restart, duplicate pending URLs, source-link persistence and missing destination.


## Commit #407 — add the optional import extras, source-link and pending-queue store

- **SHA:** [01abb481a8924e96c643aae8072610c39407baab](https://github.com/silicon-valley-mafia/TDrive/commit/01abb481a8924e96c643aae8072610c39407baab)
- **Message/date:** url import: optional extras store (unpack, media extras, source links, resumable queue) [skip ci] — 2026-12-11 22:51:57 UTC.
- **Files:** Adds frontend/src/modules/import-extras.ts (209 lines).
- **Code changes:** Adds local Settings flags for unpack archives, embed media extras, remember source links and persist unfinished queue. Adds shareableSourceURL to reject non-HTTP(S), credentials, URLs over 2,048 chars and common signed/expiring query keys, while stripping fragments. Stores at most 2,000 source mappings keyed by drive/file identity. Stores at most 100 pending URL rows with generated IDs and timestamps; pending entries are removed when finished, de-duplicated when read for the recovery offer, and cleared when the option is disabled.
- **Root cause/motivation:** Supplies the missing module imported by #406 and centralizes the optional local-only state behind Settings.
- **Status:** **Resolves the missing-module build blocker observed at #406.** The actual startup notification wiring and Settings/context-menu UI are supplied in #408; tests follow in #409.
- **Classification:** Frontend persistence; local preferences; source provenance; restart recovery.
- **Pros/cons:** Bounds localStorage data, rejects common credential/signed query forms, makes all options opt-in, and keeps state on-device. Signed-query detection is heuristic; uncommon provider keys (for example provider-specific access/resource keys not listed in SIGNED_QUERY_KEY) may still be stored. Queue rows store only URL, not media variant, rename, encryption, target folder or other review options, so a restart reopens a simplified review rather than restoring the exact original queued operation.
- **Tests/validation:** No test in this commit. #409 adds coverage for signed/credential rejection, source cap, queue cap/finish and corrupted storage.
- **Follow-up:** Ensure the recovery offer is called on application startup; test failed review reopen behavior and query-key coverage for cloud providers.

## Commit #408 — add Settings toggles, Copy source link and unfinished-import notification

- **SHA:** [3dec002f14443d52d8cf962c6f6ea4bbaa6e57ca](https://github.com/silicon-valley-mafia/TDrive/commit/3dec002f14443d52d8cf962c6f6ea4bbaa6e57ca)
- **Message/date:** url import: Settings toggles, Copy source link, unfinished-import offer [skip ci] — 2026-12-11 22:52:01 UTC.
- **Files:** frontend/src/modules/auth.ts, context-menu.ts and ui/settings/SettingsWindow.svelte.
- **Code changes:** Adds four Settings switches for archive unpacking, media extras, source-link remembering and unfinished-import persistence. Adds Copy source link to a file context menu when a stored source mapping is available; copies via navigator.clipboard and shows success/warning notification. After dashboard restoration and confirmation that the active personal-drive flow is still current, auth.ts lazily imports transfers and calls offerPendingImports().
- **Root cause/motivation:** Complete the UI/startup side of #407; #406 had added the pending offer function but no observed call site.
- **Status:** **Completes the missing UI/startup wiring for the #406 flow.**
- **Classification:** Settings integration; context-menu action; startup recovery notification.
- **Pros/cons:** Lazy import avoids pulling the transfer module into the auth startup bundle; the offer runs after place restoration and current-flow checks. The recovery action still clears the persisted URLs before trying to open the review; if importURLsForCurrentFolder refuses because destination/view state is unsuitable, the stored list may be lost. A clipboard-copy failure shows the sanitized stored URL in a warning body, which is acceptable because the store filters many credentials but remains heuristic.
- **Tests/validation:** No tests in this commit; #409 adds module persistence tests and #412 adds E2E coverage for the review flow. No CI pass claimed.
- **Follow-up:** Add an integration test that sign-in/restoration triggers the offer and that a rejected review open does not discard the saved links.

## Commit #409 — test import extras storage, source redaction and unfinished queue

- **SHA:** [766ef9251d0865511040bc98d5f634b6352997f6](https://github.com/silicon-valley-mafia/TDrive/commit/766ef9251d0865511040bc98d5f634b6352997f6)
- **Message/date:** url import: tests for import extras [skip ci] — 2026-12-11 22:52:26 UTC.
- **Files:** Adds frontend/src/modules/import-extras.dom.test.ts (88 lines).
- **Tests:** Verifies non-HTTP, credential-bearing, long and common signed URL forms are not persisted; ordinary shareable URLs lose fragments. Verifies source remembering only works when enabled, stops and clears when disabled, and caps at 2,000 entries. Verifies unfinished URLs are not recorded while disabled, are retained while enabled, deduplicate when exposed, disappear when their individual IDs finish, are cleared manually/when disabled, and survive corrupted localStorage safely.
- **Motivation/status:** Add direct regression coverage for #407's local storage helpers. Test-only change.
- **Classification:** Frontend storage tests; privacy/redaction; recovery state.
- **Pros/cons:** Covers the principal option gates, bounds, cleanup and corruption behavior. The signature-key list itself is only tested against representative AWS/GCS/Azure/CloudFront/generic token examples; unlisted provider parameters are not guaranteed to be caught.
- **Tests/validation:** Five Vitest tests added; no local or CI pass result attached to the commit.
- **Follow-up:** Add an end-to-end startup offer test and expand signed-query fixtures for provider-specific resource/access keys.

## Commit #410 — gofmt URL import tests

- **SHA:** [9aba1e384de7113ba67d637c1f82bbd6b18cfbf7](https://github.com/silicon-valley-mafia/TDrive/commit/9aba1e384de7113ba67d637c1f82bbd6b18cfbf7)
- **Message/date:** gofmt url import tests [skip ci] — 2026-12-11 22:52:44 UTC.
- **Files/code:** Formatting-only changes in url_download_windows_test.go and url_hardening_test.go; aligns composite-literal spacing and columns.
- **Motivation/status:** Normalize the newly added test files. No intended semantic change.
- **Classification:** Go formatting.
- **Pros/cons:** Consistent formatting; adds diff noise only.
- **Tests/validation:** No tests changed and no formatter execution result is independently claimed.
- **Follow-up:** None beyond keeping later Go diffs formatted.

## Commit #411 — preserve the literal OneDrive share-token prefix

- **SHA:** [ba0334fefa96af76f87f40242529c2bd403af428](https://github.com/silicon-valley-mafia/TDrive/commit/ba0334fefa96af76f87f40242529c2bd403af428)
- **Message/date:** url import: keep OneDrive share token unescaped [skip ci] — 2026-12-11 22:52:47 UTC.
- **Files/code:** backend/services/file/url_cloud_share.go; constructs a sharePath and sets both Path and RawPath so the documented u! prefix remains literal instead of becoming %21 in URL.String().
- **Root cause/motivation:** OneDrive shares API token format expects the literal u! prefix. Go URL serialization escaped the exclamation mark in the generated path.
- **Status:** **Provider rewrite correctness fix.**
- **Classification:** URL serialization; OneDrive integration.
- **Pros/cons:** Preserves the provider's documented token representation. RawPath must remain a valid escaped form of Path if the URL encoding logic changes.
- **Tests/validation:** No test file change in this commit; existing cloud-share table case should assert the serialized URL exactly.
- **Follow-up:** Verify OneDrive share resolution against a live public share and keep the raw-path expectation in tests.

## Commit #412 — add E2E journeys for URL review, Telegram posts and playlist pagination

- **SHA:** [0d9485f2770e7d8b5665aa06f6b8218144a6b32b](https://github.com/silicon-valley-mafia/TDrive/commit/0d9485f2770e7d8b5665aa06f6b8218144a6b32b)
- **Message/date:** e2e: URL import review journeys [skip ci] — 2026-12-11 22:54:20 UTC.
- **Files:** Adds frontend/e2e/url-import.spec.ts (114 lines).
- **Tests:** First E2E scenario boots the Wails mock, opens URL import, enters valid, cloud-share, unsafe and no-space links, checks provider/error rows and that the Queue count reflects the two eligible links; it then confirms import calls only include the valid/cloud rows. Second scenario verifies a Telegram post is shown as a Telegram row with “nothing is re-uploaded” copy and queues it. Third scenario loads a YouTube playlist with 50 rows, clicks Load 50 more, expects 70 rows and confirms the page API call uses start 51 and the current review/destination IDs.
- **Motivation/status:** Add full user-flow tests for the new provider and review behaviors. Initial E2E tests added; #413 corrects their runtime mock/type setup and #416 changes the blocked-row Queue expectation.
- **Classification:** Playwright/Wails E2E; URL review; Telegram routing; playlist pagination.
- **Pros/cons:** Tests visible modal behavior and Wails method calls rather than only pure models. The initial first test assumes blocked/no-space rows can coexist with queueing the eligible subset; #416 later changes the contract so such rows disable Queue until removed. Thus this commit's queue assertion is superseded by #416.
- **Tests/validation:** Adds three E2E scenarios; no workflow result in this commit.
- **Follow-up:** #413 fixes mock/type issues; #416 updates the expected Queue-gating semantics and regression.

## Commit #413 — fix transfer send() return typing and clipboard mock

- **SHA:** [42c9824719f63ed565a486ade42e91811dde421d](https://github.com/silicon-valley-mafia/TDrive/commit/42c9824719f63ed565a486ade42e91811dde421d)
- **Message/date:** URL import: fix send() type and e2e mock for clipboard read [skip ci] — 2026-12-11 22:58:28 UTC.
- **Files:** frontend/e2e/wails-mock.ts and frontend/src/modules/transfers.ts.
- **Code changes:** Adds SetURLImportSpeedLimit to default Wails E2E mock methods and returns an empty value for the Wails Clipboard.Text object/method used by URL review. Changes the local send helper return type from Promise<UploadResult> to ReturnType<typeof importURLToDriveFs>, matching the actual binding contract.
- **Root cause/motivation:** The previous E2E boot failed when the app applied its saved speed preference and read clipboard text; TypeScript also rejected the manually specified Promise type for the dynamic API helper.
- **Status:** **Test harness and type correction.** No product logic change.
- **Classification:** Wails mock completeness; TypeScript typing.
- **Pros/cons:** Keeps tests aligned with actual runtime calls and uses the API helper's declared return type. The clipboard mock returns empty text, so it does not exercise populated clipboard behavior.
- **Tests/validation:** No new test file; updates the Wails E2E harness. No CI result claimed.
- **Follow-up:** Ensure the E2E suite still tests opt-in clipboard handling separately.

## Commit #414 — regenerate Wails bindings for playlist paging, no-space and import options

- **SHA:** [020b9ce4e3ea1b83f016ced91e159589496d2655](https://github.com/silicon-valley-mafia/TDrive/commit/020b9ce4e3ea1b83f016ced91e159589496d2655)
- **Message/date:** URL import: regenerate bindings [skip ci] — 2026-12-11 22:58:53 UTC.
- **Files:** Generated backend file models, App API and App model bindings.
- **Code changes:** Adds playlist Start/NextStart, provider and insufficient_space fields, no-space and Telegram preflight enum states, ListURLImportPlaylistPage App export/call ID, and Extract/MediaExtras fields on URLImportRequest.
- **Motivation/status:** Bring generated TypeScript types and Wails App exports into sync with #396, #399, #400 and #405.
- **Classification:** Generated binding synchronization.
- **Pros/cons:** Corrects the API/type drift introduced by multiple backend additions. Generated enum order is still a known source of churn and is stabilized by #419–#422.
- **Tests/validation:** Generated code only; no direct generator or workflow result in this commit.
- **Follow-up:** Verify the official generator produces the same enum order consistently after #419's source consolidation.

## Commit #415 — key remembered source links by Telegram/drive message ID

- **SHA:** [665b2657ea6ff40635d5c7890efac8beec0cb242](https://github.com/silicon-valley-mafia/TDrive/commit/665b2657ea6ff40635d5c7890efac8beec0cb242)
- **Message/date:** URL import: remember sources by message id [skip ci] — 2026-12-11 23:05:50 UTC.
- **Files/code:** frontend/src/modules/transfers.ts; changes rememberImportSource from file.id to file.msgId.
- **Root cause/motivation:** The context-menu source lookup is keyed to the file row's message identity, not the unrelated file ID. Using file.id caused Copy source link not to find the stored mapping.
- **Status:** **Source provenance key correction.**
- **Classification:** Frontend identity/key consistency.
- **Pros/cons:** Aligns the writer key with the message identity used by the file context menu. The code still depends on msgId being present and unique within the drive.
- **Tests/validation:** One-line correction; no new test or CI result.
- **Follow-up:** Add an integration test from URL import result through the file context menu and verify the correct source link is offered.

## Commit #416 — hold the whole review until blocked rows are removed

- **SHA:** [103d66d4bd043e843d5af8275feb3dbb39bbd92b](https://github.com/silicon-valley-mafia/TDrive/commit/103d66d4bd043e843d5af8275feb3dbb39bbd92b)
- **Message/date:** e2e: blocked rows hold the queue until removed [skip ci] — 2026-12-11 23:07:35 UTC.
- **Files:** frontend/e2e/url-import.spec.ts; adds four lines.
- **Code changes:** In the first URL import E2E, asserts Queue is disabled while unsafe/no-space rows remain, removes those rows by editing the URL text area down to the valid and cloud URLs, then asserts Queue becomes enabled and reflects count two.
- **Root cause/motivation:** The initial #412 E2E incorrectly expected the user to queue a valid subset while leaving blocked rows visible. The actual modal contract is stricter: every row in the review must have an allowed/queueable state, or the user must remove the blocked row.
- **Status:** **E2E contract correction.** Production modal code is unchanged in this commit; #396/#385 already supply the gate.
- **Classification:** E2E assertion fix; confirmation gating.
- **Pros/cons:** Prevents accidentally treating blocked/oversized rows as harmless ignored entries and makes the test reflect the all-rows Queue invariant. The text-area edit simulates row removal through list rebuild rather than exercising an explicit row-delete control.
- **Tests/validation:** E2E expectation changed; no test-run result supplied.
- **Follow-up:** Keep unit/DOM and E2E Queue gating expectations aligned for unsafe, inaccessible, no-space, too-large and unsupported rows.


## Commit #417 — consolidate URL import source, CLI, extras and hardening documentation

- **SHA:** [9d294813d714a18b796d55e19057a71bb374fafc](https://github.com/silicon-valley-mafia/TDrive/commit/9d294813d714a18b796d55e19057a71bb374fafc)
- **Message/date:** docs: URL import sources, CLI, extras and hardening [skip ci] — svm-mcp-reserve[bot], 2026-12-11 23:08:21 UTC.
- **Files:** docs/architecture/transfers-and-mounts.md; 54 lines added.
- **Code changes:** Adds architecture notes covering public Telegram post URLs and native SaveSourceCopies flow; cloud-share URL rewrites for Google Drive/Docs, Dropbox, OneDrive and SharePoint; no-space preflight; YouTube playlist pagination to 2,000 positions; opt-in archive extraction/media extras/source links/persisted queue; CLI options and app-only provider boundaries; partial 206, numeric host, DNS rebinding and filename hardening; server/fuzz/stress/Windows/E2E test inventory.
- **Root cause/motivation:** Consolidate the accumulated feature work into the architecture guide after multiple separate implementation/documentation commits.
- **Status:** **Documentation only.** No product code or test changes.
- **Classification:** Architecture documentation; cross-feature handover.
- **Pros/cons:** Provides a single guide to the broad URL import workflow and records the hardening/test suites. It states signed/credential-bearing links are never stored, but #407's denylist is heuristic rather than a complete signature detector. It describes the CLI as redacting queries/credentials from its log, which is true for terminal text, but #403's JSON result still serializes the raw URL and can expose signed query values/userinfo.
- **Tests/validation:** Documentation-only; no CI result claimed.
- **Follow-up:** Align docs with actual JSON redaction and storage-key coverage; continue keeping aggregate throttling and cache-space concurrency caveats visible.

## Commit #418 — state that the Windows long-path test runs in Windows CI

- **SHA:** [a128febd8ca643305486b4079b53afee4ece3ce5](https://github.com/silicon-valley-mafia/TDrive/commit/a128febd8ca643305486b4079b53afee4ece3ce5)
- **Message/date:** docs: note where the Windows URL import checks run — svm-mcp-reserve[bot], 2026-12-11 23:12:09 UTC.
- **Files:** docs/architecture/transfers-and-mounts.md; two additions and one deletion.
- **Code changes:** Adds the statement that url_download_windows_test.go runs in the Windows CI job, rather than merely being a Windows-only test file.
- **Root cause/motivation:** Make the documented execution location of the Windows long-path/reserved-name test explicit.
- **Status:** **Documentation correction.**
- **Classification:** CI documentation; platform test traceability.
- **Pros/cons:** Clarifies where to expect the platform-specific test. The commit itself does not include a workflow result or prove a particular run executed the test.
- **Tests/validation:** Documentation-only; no new CI evidence.
- **Follow-up:** Check a subsequent exact workflow if a claim about the test passing is required.

## Commit #419 — declare every URL preflight state in one Go const block

- **SHA:** [867dda090fa0fc9c3a10c1ca0f2284fc58f6bb8b](https://github.com/silicon-valley-mafia/TDrive/commit/867dda090fa0fc9c3a10c1ca0f2284fc58f6bb8b)
- **Message/date:** URL import: declare every preflight state in one block so generated bindings are deterministic [skip ci] — svm-mcp-reserve[bot], 2026-12-12 00:37:39 UTC.
- **Files:** backend/services/file/url_archive.go, url_download.go and url_media.go.
- **Code changes:** Removes URLImportPreflightArchive from the URL Archive source file and moves Platform, ToolMissing, Unavailable, Playlist and Archive state values into the single URLImportPreflightState const block in url_download.go. Other archive/media constants remain in their existing files.
- **Root cause/motivation:** The Wails binding generator collects enum members declared across multiple files in nondeterministic order, producing flaky generated-bindings diffs. Consolidating all values for this enum into one declaration block gives it a deterministic source order.
- **Status:** **Source declaration/build-generation determinism fix.**
- **Classification:** Generated-code stability; enum organization.
- **Pros/cons:** Establishes one source of truth for the enum ordering. It is a source-layout fix rather than runtime behavior.
- **Tests/validation:** No test changes or workflow result supplied.
- **Follow-up:** #420 moves the generator-order note to the type declaration so it does not attach to an individual generated enum member; #421–#422 align generated output.

## Commit #420 — move the generator-order explanation out of generated enum member documentation

- **SHA:** [586445a18ecb19421aa5dfeb4a228c285ea41dca](https://github.com/silicon-valley-mafia/TDrive/commit/586445a18ecb19421aa5dfeb4a228c285ea41dca)
- **Message/date:** URL import: keep the ordering note out of the generated enum docs [skip ci] — svm-mcp-reserve[bot], 2026-12-12 00:38:02 UTC.
- **Files:** backend/services/file/url_download.go.
- **Code changes:** Moves the explanation that all URLImportPreflightState values belong in one block from inside the const list to a comment immediately above the block/type declaration. Keeps the Telegram enum member's own comment attached to that member.
- **Root cause/motivation:** Prevent the generator-order explanation from being emitted as documentation for the first enum member rather than as a note about the enum declaration as a whole.
- **Status:** **Source comment/documentation correction.**
- **Classification:** Generated documentation cleanup; source organization.
- **Pros/cons:** Preserves accurate generated member documentation and keeps the generator rationale at declaration scope. No runtime change.
- **Tests/validation:** No test change or CI result supplied.
- **Follow-up:** #421 reorders generated members to match the now-consolidated source declaration; #422 fixes the generated comment attachment.

## Commit #421 — align generated enum member order with the consolidated Go declaration

- **SHA:** [37fecc66cfb3a1bce72b8fe20f4a2f6b54051d51](https://github.com/silicon-valley-mafia/TDrive/commit/37fecc66cfb3a1bce72b8fe20f4a2f6b54051d51)
- **Message/date:** bindings: preflight states in their single declaration order — svm-mcp-reserve[bot], 2026-12-12 00:38:13 UTC.
- **Files:** frontend/bindings/TDrive/backend/services/file/models.ts.
- **Code changes:** Moves URLImportPreflightArchive from immediately after the generated zero-value entry to the end of the generated enum, after Playlist, matching the declaration order consolidated in #419.
- **Root cause/motivation:** Remove generated binding drift after the source enum moved into a single block.
- **Status:** **Generated binding order correction.**
- **Classification:** Wails generated-code synchronization.
- **Pros/cons:** Aligns enum values with the source declaration; no runtime behavior change. The subsequent #422 is still needed to make the generated comment placement match generator output.
- **Tests/validation:** Generated file only; no test or generator execution result included.
- **Follow-up:** #422 applies the exact generated comment/order output.

## Commit #422 — match the generated URL preflight enum comment output

- **SHA:** [7c34ae191c3bcf945a80a91be1033a966411efe6](https://github.com/silicon-valley-mafia/TDrive/commit/7c34ae191c3bcf945a80a91be1033a966411efe6)
- **Message/date:** bindings: match generator output for URLImportPreflightState — svm-mcp-reserve[bot], 2026-12-12 00:47:59 UTC.
- **Files:** frontend/bindings/TDrive/backend/services/file/models.ts.
- **Code changes:** Adds the single-block/generator-order explanation as documentation on URLImportPreflightState and removes the extra blank line before the Platform/ToolMissing/Unavailable members so the generated TypeScript enum follows the Go source comments/order.
- **Root cause/motivation:** Complete the generated-bindings correction after consolidating source constants and moving the explanatory comment in #420.
- **Status:** **Generated binding correction.**
- **Classification:** Wails binding generator determinism; generated documentation.
- **Pros/cons:** Brings the committed generated file into line with the intended generator output and avoids repeated enum reorder/comment churn.
- **Tests/validation:** Generated bindings only; no workflow result attached.
- **Follow-up:** Future URLImportPreflightState values must be declared in the single Go const block and regenerated, not hand-appended in a different order.

## Commit #423 — add temporary timing instrumentation to the canceled-enrollment WebKit test (scratch-only)

- **SHA:** [44fd5662d66da797778df3a58a6f1a14f37856a1](https://github.com/silicon-valley-mafia/TDrive/commit/44fd5662d66da797778df3a58a6f1a14f37856a1)
- **Parent / shared-history boundary:** `7c34ae191c3bcf945a80a91be1033a966411efe6` (PR #3 ledger commit #422). PR #5 and PR #3 share history through this commit; PR #3 then adds its dependency-update commit `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a`, while PR #5 adds this timing probe instead.
- **Message:** `TEMP: time the canceled-enrollment test steps (PR #3 baseline)`
- **Author / date:** `svm-mcp-reserve[bot]`; 2026-12-12 01:19:51 UTC.
- **Files changed:** `frontend/e2e/biometric.spec.ts` (14 additions, no deletions).
- **Code changes:** Modifies the existing Playwright test `canceled enrollment saves cleanup guidance that follows the selected desktop language`. It raises that test's timeout to 90 seconds; captures a start timestamp with `Date.now()`; adds a `marks` array and helper that records elapsed milliseconds; and adds checkpoints named `boot`, `encryptionOpen`, `enrollCanceled`, `languageOpen`, `released`, `hindiSaved`, `english`, `reloaded` and `done`. The checkpoints bracket app startup, opening encryption settings, canceling the biometric enrollment UI, switching to Hindi, releasing the mocked native cleanup failure, verifying the Hindi message is displayed and persisted without exposing the private native error, switching back to English, reloading, and verifying the English notification detail. After the final assertions, it throws `Error("TEMP-TIMINGS " + marks.join(" "))` so the timing string is emitted as a test failure.
- **Root cause / motivation:** The commit subject explicitly says this is a temporary timing probe for the canceled-enrollment test as a PR #3 baseline. The PR description says the scratch branch was intended to compare a WebKit test's timing with the PR #2 + PR #3 integration branch (#4). This commit measures one test's stages; it does not itself contain the comparison results.
- **Status:** **Diagnostic objective encoded; not a product fix.** If the test reaches its final line, the intentional throw makes the test fail after the functional assertions pass. The change therefore leaves a deliberately red E2E test in the branch and must not be treated as mergeable production/test-suite code without removing or gating the probe. No timing values are included in the commit itself.
- **Classification:** Temporary test instrumentation; performance/timing diagnostic; deliberate test failure.
- **Pros:** Exposes per-stage elapsed time in a deterministic named sequence; increases the timeout to tolerate a slow WebKit run; retains the existing behavior and privacy assertions so timings are only emitted after those assertions complete.
- **Cons / risks:** The unconditional throw guarantees failure when the test reaches the end and can block a green E2E suite. `Date.now()` is wall-clock time rather than a monotonic timer, so clock adjustments can distort intervals. The probe covers only one test, adds no machine-readable artifact or persistent timing report, and the commit does not show measured values or a resulting performance diagnosis. A timeout or earlier assertion failure prevents the timing summary from being emitted.
- **Tests / CI evidence:** The changed file is an E2E test. The exact commit's workflow-run lookup returned no runs and its combined-status lookup returned no status entries at the time queried (2026-12-21). This is **no observed CI evidence**, not a pass. No local test was run during this documentation task.
- **Follow-up / relationship:** PR #5 is explicitly marked `[DO NOT MERGE]`, was closed unmerged as a scratch timing baseline, and is still marked draft in GitHub metadata. The source branch ref `scratch/pr3-timing` was no longer resolvable when checked, consistent with the stated branch-deletion plan. Do not carry this intentional throw into PR #3 or PR #4.