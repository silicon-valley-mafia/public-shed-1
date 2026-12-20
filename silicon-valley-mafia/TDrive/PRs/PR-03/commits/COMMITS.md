# PR #3 — commit-by-commit documentation

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/3
- **Base:** `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`
- **Head:** `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a`
- **Inventory:** 423 PR-specific commits, verified by paging branch commit history back to the exact base commit. The compare endpoint arrays returned by the connector were incomplete, so the branch history reconciled the count and sequence.
- **Audited:** commits 1–24 / 423. Commits 25–423 remain pending.
- Dates are UTC. GitHub reports Deepesh J as author for all records in this batch. Each record separates source changes from review-log claims.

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
- **Detailed record:** Changes review log only. Records run #275 failures: missing ImportURLToDriveFS export blocks frontend, browser, Android, WebKit and race/static downstream builds; typecheck also sees nullable booleans; Go downloader tests fail on no-basename URLs; Windows mode assertions fail; iOS remains queued, Store package skipped. Motivation: capture first CI evidence and actionable failures. Status: no fix; CI snapshot mostly failed. Classification: CI evidence/docs. Pros: clear failing jobs and pending states; no false green. Cons: point-in-time snapshot; queued jobs are not results. Tests are reported by source review log.

## Commit #17 — fix URL downloader tests and binding bootstrap

- **SHA:** [`fc3262738479ca33ef821ae3cba5ee38f55c34bd`](https://github.com/silicon-valley-mafia/TDrive/commit/fc3262738479ca33ef821ae3cba5ee38f55c34bd)
- **Message:** `U1: fix URL downloader tests and binding bootstrap`
- **Author/date:** Deepesh J — 2026-12-08 13:16:03 UTC
- **Detailed record:** Edits review log, url_download.go/test, frontend files API/transfers. Replaces static named binding import with namespace+Reflect.get bootstrap so initial frontend bundle can build before Wails generation; defaults nullable encryption to false; bounds DNS resolution by connect timeout and maps deadline to URL timeout; skips Unix mode-bit tests on Windows; adds filename segments to size/timeout URLs and DNS timeout test. Motivation: repair #275. Status: corrections implemented, revalidation pending; Reflect lookup is runtime-dependent until generated export exists. Classification: bug fix, build/bootstrap, test portability, timeout fix. Pros: lets generator run and test reaches intended code; DNS now bounded. Cons: Reflect weakens compile-time safety. No tests rerun yet.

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
- **Detailed record:** Moves same binding in app.ts from below UnmountDrive to immediately after ImportPathsWithRetryForDrive; logs exact job output. Motivation: run #279 showed required generator order. Status: placement source fix; run #280 later records generated-bindings check passing. Classification: generated-code correction. Pros: exact output position. Cons: generator-specific and fragile to hand-edit.

## Commit #21 — U3: document research delta and platform drop delivery

- **SHA:** [`6febc2ad54ca505c7894790af4412426147595cc`](https://github.com/silicon-valley-mafia/TDrive/commit/6febc2ad54ca505c7894790af4412426147595cc)
- **Message:** `U3: document research delta and platform drop delivery [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:36:04 UTC
- **Detailed record:** Review log only. Records proposal research against U1 coverage and deferrals; notes unresolved opaque staging leaf, aggregate quota/free-space preflight, false/mismatched Content-Length, disk-full, TLS, multi-item partial-failure and uncertain Telegram-outcome tests. Explicitly confirms U1/U2 do not yet stage DataTransfer/clipboard files, parse URL-only drags or decode data URLs. Documents Wails beta.22 Windows evidence and open macOS WKWebView overlay/Linux WebKitGTK URI-list interception questions; specifies manual per-platform cases. Motivation: owner browser-drop requirement. Status: research recorded; U3 not implemented in this commit. Classification: research/docs/manual-test plan. Pros: makes missing behavior visible. Cons: platform payload remains unverified.

## Commit #22 — record CI run 48070568217 results

- **SHA:** [`2314c78cc3c50294609129b5504cd1548194272d`](https://github.com/silicon-valley-mafia/TDrive/commit/2314c78cc3c50294609129b5504cd1548194272d)
- **Message:** `U1: record CI run 48070568217 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:40:27 UTC
- **Detailed record:** Review log only. Records #279: browser contracts, Linux, Windows, Android, static/vulnerability and race pass; frontend lint fails on unused MAX_URL_IMPORT_ITEMS; generated bindings fail only placement; WebKit/macOS/iOS queued. Motivation: validate after binding generation and list blockers. Status: no source fix; CI partial, not fully green. Classification: CI evidence. Pros: clear successes/failures/pending. Cons: lint gate skipped downstream frontend coverage/build and Go test/vet; queued jobs not pass.

## Commit #23 — record CI run 48071231822 results

- **SHA:** [`692e540c2c44113ff5b1ccc64bfa9254261b03e0`](https://github.com/silicon-valley-mafia/TDrive/commit/692e540c2c44113ff5b1ccc64bfa9254261b03e0)
- **Message:** `U1: record CI run 48071231822 results [skip ci]`
- **Author/date:** Deepesh J — 2026-12-08 13:43:04 UTC
- **Detailed record:** Review log only. Records #280 after binding relocation: generated bindings, browser, static/vulnerability, Android, race, Linux and Windows pass; frontend lint still fails on same unused import; macOS/iOS/WebKit queued. Motivation: record next CI. Status: binding fix supported by logged pass; overall workflow incomplete. Classification: CI evidence. Pros: generator mismatch cleared. Cons: lint gate skips downstream suites; queued platforms remain unknown.

## Commit #24 — remove unused URL limit import

- **SHA:** [`e5d7cf71040bda7abd0c63f6aa289f170552a1a5`](https://github.com/silicon-valley-mafia/TDrive/commit/e5d7cf71040bda7abd0c63f6aa289f170552a1a5)
- **Message:** `U1: remove unused URL limit import`
- **Author/date:** Deepesh J — 2026-12-08 13:45:18 UTC
- **Detailed record:** Edits URL-import modal and review log. Removes MAX_URL_IMPORT_ITEMS import because modal consumes parse result.exceededLimit rather than constant directly. Motivation: run #280 lint error. Status: source-level lint defect corrected; post-fix CI verification absent in this 24-commit range. Classification: lint bug fix. Pros: minimal behavior-neutral correction. Cons: no proof entire lint/build/test pipeline is green until next CI. Next commit #25 records active CI progress.

## Next range

- Last documented: #24 `e5d7cf71040bda7abd0c63f6aa289f170552a1a5`.
- Next: #25 `a7a332642aeccbad9bc8550f55c8679b1eb39ad6` (“U1: record active CI progress [skip ci]”).
- Remaining: 399 commits. Continue with actual diffs and identify later fixes/regressions; do not mark the PR complete until all 423 commits are documented.
