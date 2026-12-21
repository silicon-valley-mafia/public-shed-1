# PR #3 — deep analysis

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/3
- **Title:** URL import: direct links, cloud shares, Telegram posts, X/YouTube media, Internet Archive and a CLI
- **Branch:** `feature/url-import`
- **Base:** `master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`
- **Head:** `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a`
- **GitHub state at inspection:** open, not merged, mergeable, not draft.
- **Commit inventory:** 423 PR-specific commits. The branch commit list was paginated back to the exact base SHA; the companion commit file follows base-to-head order.
- **Audit progress:** 24 / 423 commits diff-reviewed and documented. This is a partial audit, not a completion claim. See [commit-by-commit records](../commits/COMMITS.md).

## Objective and scope evolution

The original reviewer directive in commit #1 described three capabilities: (1) import one direct HTTP(S) file/video URL into private staging and feed it to TDrive's existing uploader; (2) review and queue multiple URLs; and (3) browser drag-and-drop and clipboard paste for image/file bytes or URL-only payloads. The directive initially limited implementation to research phases 1, 2 and 06, explicitly deferring yt-dlp/platform extraction, aria2c/resumable acquisition, FFmpeg/format selection, cookies/logins and browser extensions.

The final PR title and description describe a materially broader product surface: cloud-share resolution (Google Drive/Docs, Dropbox, OneDrive and SharePoint); Telegram post copying; X/YouTube media extraction and variant selection; playlist/channel paging; Internet Archive item/folder/collection imports; destination selection, duplicate handling, retry, optional archive unpacking and media extras; a resumable queue; and a CLI `tdrive import` command with JSON output. These PR-level statements are leads, not proof that each capability is correctly implemented. The remaining 399 commits must be audited to establish what shipped and whether later fixes or regressions occurred.

## Architecture and data flow

The initial implementation reuses the established upload path rather than creating a second upload/storage subsystem:

1. The frontend Upload menu opens a dedicated URL-import modal.
2. The URL input is validated as absolute HTTP(S), rejects embedded credentials and is parsed into stable review items. The first batch implementation supports up to 20 unique URLs, strips fragments for duplicate comparison, sanitizes display basenames and permits removing entries before queueing.
3. The Go downloader resolves the host, validates every resolved address against the public-internet policy and dials the validated address. Redirects are revalidated and bounded. Response data streams with a fixed 128 KiB buffer into private app-cache scratch.
4. The app bridge passes the staged path through the existing upload service, retaining destination selection, encryption choice, upload semantics, Activity reporting and existing failure structures.
5. The upload Activity consumes byte-only progress events. Scratch is removed after ownership is no longer required; crash leftovers are targeted by app-owned cache-temp cleanup.

Early implementation files include `backend/services/file/url_download.go` and tests, `backend/datadir/datadir.go`, `internal/app/app.go`, `frontend/src/api/files.ts`, `frontend/src/modules/transfers.ts`, the URL-import modal/store/model and Wails-generated bindings. The final PR description identifies later resolver modules for media, archive, playlist, cloud-share and Telegram-post URLs, with helper processes behind a loopback egress proxy. Those later architectural claims remain to be checked against subsequent commit diffs.

## Cross-commit patterns observed in commits 1–24

### Review workflow and design control

The opening commits create an append-only review workspace, changing reviewer directive, explicit scope boundaries, CI budget and owner-only merge rules. These are control-plane/documentation commits, not product fixes. The history corrects review-log timestamps and distinguishes planned work from committed implementation.

### Security-first direct acquisition

The first downloader establishes HTTP(S)-only input, no URL user-info, DNS/IP checks, pinned dialing, bounded redirects/timeouts, streamed byte limits, filename sanitization and private staging. Follow-ups improve testability and edge handling: injectable resolver/test dial, HTML landing-page rejection, DNS timeouts, cross-authority credential stripping, redacted errors, safe failure names and byte-count progress.

The initial staging model uses a random private directory and sanitized remote filename as the file leaf, created exclusively with restrictive permissions. The contemporaneous research note flags a trade-off: an opaque leaf plus separate display-name metadata would expose less remote naming data to the filesystem, if the uploader can accept an explicit name. Whether later commits change this remains open.

### Multi-URL throughput versus correctness

The first batch implementation caps the review list at 20 unique entries, preserves per-item indexes and downloads serially. The stated reason is the existing single cancellable upload-transfer slot and one active upload batch per drive. This avoids a second scheduler and simplifies cancellation but increases latency. The initial modal performs no size preflight; size becomes known during download. Later changes must be evaluated independently.

### Generated-binding integration problems

The first frontend integration statically imports a Wails method before the generated binding exists. CI reports missing-export failures before the generator can run. A namespace lookup via `Reflect.get` allows frontend bootstrap; generated output is then added but initially at the wrong insertion point. A subsequent run identifies the required location, and a later run records the freshness check passing. The binding was copied from generator output, not manually invented.

### Regressions and corrective commits

The multi-URL patch leaves the obsolete single-URL exported function, creating a duplicate declaration and stale signatures; #13 removes it. The staging-directory correction introduces a duplicate `strings` import; #15 removes it. Initial tests fail before reaching their intended paths because test URLs lack filename components, and Windows mode-bit assertions are not portable; #17/#18 update them. Run #280 fails lint on an unused import; #24 removes it, but no later CI result in this audited range verifies that correction.

### Browser drop is still a requirement, not a delivered feature in this window

The opening directive requires webpage image/video drops to save even when the browser supplies only a URL. Review establishes payload priority: native paths; actual HTML `DataTransfer.files`; URI-list/Mozilla URL/HTML image/video source; bounded `data:` decode; then visible unsupported feedback for blob-only/empty payloads. The research note in #21 confirms U1/U2 at that point accept typed URL text only and do not stage browser File/Blob bytes or parse webpage drag payloads. Wails source review narrows platform expectations but leaves macOS/Linux native interception questions requiring manual tests. Later U3 commits must be assessed for end-to-end payload delivery, not only event handlers.

## Resolution and validation at this checkpoint

**PR status is not implementation status.** GitHub reports the PR open and unmerged. Its description discusses a merge strategy involving PR #4 and PR #2 and warns against merging all three. No source PR was changed in this documentation work.

For commits 1–24:
- Direct HTTP(S) acquisition and one/multiple-URL UI/backend plumbing have been added.
- Run `48065363282` (#275), as recorded in the source review log, had multiple failures: missing generated binding, TypeScript nullability errors, downloader tests failing before intended branches and Windows mode-bit assumptions. iOS was queued.
- Run `48070568217` (#279) recorded Linux, Windows, Android, static/vulnerability, race and browser checks passing; frontend lint failed on an unused import; generated bindings failed on insertion position. WebKit, macOS and iOS were queued in that snapshot.
- Run `48071231822` (#280) recorded generated bindings, browser, static/vulnerability, Android, race, Linux and Windows checks passing; frontend lint still failed on the same unused import; macOS, iOS and WebKit remained queued. Commit #24 removes the import, but no later CI result in the audited range verifies the fix.
- These CI summaries are transcribed from source-branch review logs and commit records. They are not evidence of tests run in this documentation session. No local tests were run here.

Thus U1 is substantially implemented, but the exact post-#24 state is not fully verified by CI evidence in this range. U2 exists at the UI/queue level with serial execution and no size preflight. U3 is not implemented in the first 24 commits. The remaining 399 commits may close these gaps or introduce regressions; PR #3 must remain **audit in progress**.

## Risks and trade-offs to follow

- SSRF controls must remain enforced at actual dial time and on every redirect, including helper/extractor traffic.
- Full signed URLs must not leak through logs, errors, saved history or Activity metadata.
- Scratch must be bounded by bytes/free-space policy and lifecycle ownership; startup cleanup must not remove resumable sources still owned by the uploader.
- Serial import is safer with the initial cancellation slot but is a throughput constraint; later concurrency must preserve cancellation, aggregate limits and partial-failure semantics.
- Remote filenames are untrusted and initially influence the local staging leaf. Audit path, reserved-name, Unicode, control-character and length handling on every platform.
- Generated bindings must match generator output exactly.
- Browser drag formats differ by browser/OS; verify WebView2, WKWebView and WebKitGTK with actual payload tests.
- The final feature surface is much larger than the initial directive. Each new resolver, helper process, source integration, archive path and CLI path needs validation, egress policy, limits, cancellation behavior and tests.

## Next audit checkpoint

- **Last documented commit:** #24, `e5d7cf71040bda7abd0c63f6aa289f170552a1a5`.
- **Next commit:** #25, `a7a332642aeccbad9bc8550f55c8679b1eb39ad6` — “U1: record active CI progress [skip ci]”.
- **Remaining:** 399 commits.
- Continue in base-to-head order; distinguish source-code changes from tests, documentation, review metadata and CI evidence.


## Audit update — commits #25–#80 (checkpoint 2026-12-21)

The commit-by-commit companion file now covers #1–#80 of the 423-commit PR history. The initial architecture and scope summary above remains the baseline; this section records how implementation and open risks evolved after #24.

### Implementation evolution after #24

**Transfer lifecycle and cancellation.** #29 normalizes cancellation outcomes without rewriting ambiguous send results. #30/#31 identify that URL fetch uses the app-level transfer cancellation context while per-file controls target ordinary upload IDs; each URL upload also emits generic ID 0, and an OK operation envelope can still carry a canceled failure. #32 adds active-index cancellation, queued-item skipping, URL-batch event routing and nested-failure inspection. #41 fences detached runs during dashboard teardown and improves error classification for 404/410 and 413. #38/#39 drain all tracked transfer generations before logout/cache cleanup and engine shutdown, including a concurrent caller joining an existing drain.

**Storage and resource limits.** #36 preserves 1 GiB free cache headroom using platform-specific statfs/free-space APIs; #37 rechecks before each 128 KiB write, narrowing the race with other processes consuming disk. #68 adds 8 KiB per-URL and 163,860-byte aggregate paste text limits, bounds invalid diagnostics and rejects overlong values before parsing/bridge work. #75 adds the missing backend 8 GiB cumulative URL-batch download budget: a random 32-hex batch capability is created by BeginURLImportBatch; each downloaded chunk is charged before staging; a batch token cannot overlap another active batch; the token expires after 24 hours idle; and EndURLImportBatch releases it. This is separate from the 2 GB per-file cap and 1 GiB free-space reserve.

**SSRF and filename hardening.** #51–#53 identify and close the Azure WireServer 168.63.129.16 exception and IPv6 special/transition-address bypasses, including policy-checking the IPv4 address embedded in well-known NAT64. #57/#58 add Windows CONIN$/CONOUT$ aliases. #59/#61 fix an extension-only filename truncation case, enforcing the 180-byte UTF-8-safe cap even when the extension itself is oversized. CI #302/#303 exposed a malformed test string introduced in #58; #63 records it as a blocking test-file parser issue, and #64 corrects it. #62/#68 close the separate unbounded raw URL text input issue.

**U2 queue and progress.** #45/#55 document that counts were being passed as byte values and aggregate progress stalled once Telegram upload began. #71 adds cumulative acquired bytes, separate itemsDone/itemsTotal and a monotonic per-item two-stage progress convention: acquisition 0–50%, Telegram upload 50–100%. #72 corrects the test to expect an overall failed Activity when any URL failed, even if later items complete. #73 adds typed queue-full rejection and a visible warning without creating a phantom Activity. #75 adds backend aggregate budget enforcement. #76 fixes a lease/queue ordering race by awaiting EndURLImportBatch before waking the next queued batch. #77 adds generated binding exports and the updated import signature; #78/#79 add the new exports to all affected Vitest mocks and adjust the lease lifecycle test to expect a separate token for each queued batch.

### Validation evolution and current status

The source review log records that CI #304 passed test/frontend, Go tests/vet, race, static/vulnerability, generated bindings, browser, Android, Linux and Windows after the #64 parser correction; macOS and iOS were cancelled and WebKit queued. CI #306 passed core test/frontend, Go test/vet, race, static, binding, browser, Linux/Windows/Android checks after #68 URL text caps; macOS/iOS/WebKit remained queued.

CI #307 on #71 had 2,452 passing tests and one failing test assertion: the test expected the overall Activity to be done after one failed and one successful URL, contrary to the intended partial-failure semantics. #72 fixes that test expectation. CI #308 on #75 failed generated bindings and frontend coverage because the generated Begin/End lease methods and test mocks had not been synchronized. CI #309 on #76 failed at the same front-end coverage boundary: seven mock factories lacked both new methods, and a teardown test still expected one lease instead of two. Typecheck/lint passed, and other completed Linux/Windows/Android/browser/static/race jobs passed in the snapshots; Darwin/iOS/WebKit remained queued. #77–#79 supply the generated binding and missing mocks, but **there is no later passing CI result recorded by commit #80**.

Accordingly, the 8 GiB quota and its token lifecycle are implemented in source and have targeted Go tests, but this checkpoint does not establish that those tests ran. The queue-capacity and aggregate-progress changes also await a passing post-fix frontend suite. Do not mark U2 complete yet. macOS/iOS/WebKit coverage is still unresolved in the latest cited CI snapshots.

### Design and remaining requirements

- The 8 GiB budget is charged on bytes downloaded before staging; it does not limit archive expansion or all later storage growth. The backend mutex is held across the individual URL's acquisition and Telegram upload. This enforces the single active token/accounting model but lengthens the lock lifetime; EndURLImportBatch must run on all batch exits.
- #76 fixes the discovered race where the next session queue item could wake before EndURLImportBatch released the prior token. Keep testing that End-before-next-Begin invariant for normal completion, cancellation and dashboard teardown.
- The remote filename remains the physical staged basename within a private per-transfer directory. This remains a documented deviation from the proposal's opaque physical staging-name recommendation, retained because the existing path-based uploader derives the remote displayed name from the path.
- Browser-originated File/Blob, URL/HTML and clipboard payload acquisition is still not implemented by #80. The pinned Wails beta.22 source review records Windows non-file HTML5 drop handling as plausible, macOS WKWebView as requiring runtime confirmation, and Linux GTK3 as consuming text/uri-list while forwarding only file:// paths. A Wails patch/fork versus explicit in-app paste gesture remains an unresolved scope decision. No cross-platform webpage image/video drop completion claim is justified.
- The 8 GiB aggregate quota is now in code; older 8 GiB “proposed/missing” observations in #45/#69 are historical and superseded by #75. Preserve the chronology rather than rewriting the original findings.

### Next checkpoint

- Last audited: #80, `57edbd7aaf362acb6f96d49e8bc9e4434f8d5255`.
- Next: #81, `04d61526eb9fe4d58f6bc53a8cbda383c28819d3` — “D: record U2 research delta and Wails drop delivery [skip ci]”.
- Remaining: 343 of 423 commits.
- PR #3 remains audit-in-progress; inspect every subsequent diff and exact CI result before any completion claim.


## Audit update — commits #81–#88 (checkpoint 2026-12-21)

### New implementation changes

**Opaque physical staging names.** #82 resolves the earlier design deviation recorded in #42/#60/#69/#81. URL downloads now use a generated `payload-*` physical basename inside the private staging directory. A separate display-name parameter flows through `UploadWithFailuresNamed`, upload options, Telegram-visible filename metadata, failure observer labels and projection metadata. The existing upload API delegates to the named variant so existing callers retain prior behavior. #83 adds the missing `fmt` import needed by the new validation path. CI #310 against #82 failed the Linux/Windows/Android library build because `fmt` was undefined; #83 was skip-CI, so it has not yet been proven green.

**Browser payload classification and URL routing.** #85 introduces a typed classifier with precedence `DataTransfer.files` → `text/uri-list` → Firefox `text/x-moz-url` → HTML `img`/`video` sources → plain text. It validates absolute HTTP(S) URLs, rejects embedded credentials and non-HTTP schemes, extracts multiple media sources and explicitly reports blob-only/empty payloads. #86 wires URL lists and HTML image/video paste through the existing URL parser, destination capture, Activity and upload queue; it only accepts the event over the file-list surface and avoids inputs/contenteditable controls.

**Image/video `data:` URI import.** #87 adds a Go streaming decoder for image/* and video/* `data:` URIs, supporting strict base64 and percent-encoded payloads. It generates safe display names and opaque `payload-*` files, streams decoded data in bounded chunks, enforces a 32 MiB decoded ceiling, the regular per-file cap, the free-space reserve and the backend 8 GiB batch `ConsumeBytes` accounting. Partial files are removed on invalid input, cancellation or quota/storage errors. The app dispatches `data:` strings to this decoder, and the frontend sends accepted data URIs through the same queue. #88 adds an early total encoded-string cap (`32 MiB × 3 + 512 bytes`) before parsing/decoding, repairs test syntax and filters plain-text dragover so random text does not display the import overlay.

### Remaining browser intake gaps

The new code does **not** complete the original browser file-drop requirement. `readDropPayload` returns `{kind:'files'}` when `DataTransfer.files` is populated, but the current drop handler only acts on URL, data-URI and blob-unsupported outcomes; no code in #85–#88 converts those browser `File` objects to the upload service. `blob:` URL payloads are explicitly rejected because browser object URLs are renderer-origin scoped and cannot be fetched by the Go backend as ordinary URLs. The supported cases at this point are HTTP(S) links in browser drag formats, HTML image/video `src` URLs, and inline image/video data URIs. A true File/Blob byte handoff is still missing.

Also, a frontend classifier/handler is only useful if the platform exposes the drag payload. The earlier pinned Wails GTK3 investigation says Linux may consume `text/uri-list` at the native level and only forward local `file://` paths; WKWebView behavior remains to be manually checked. Windows WebView2 source evidence is more promising but still not equivalent to a real app/browser test. Therefore U3 is **partially implemented, cross-platform delivery unverified**, not complete.

### Validation and open integration risk

CI #310 on #82 failed Linux, Windows and Android library compilation because the named upload validator used `fmt.Errorf` without importing `fmt`; #83 adds that import, but there is no later passing CI result in commits #81–#88. #84 records that generated bindings passed on #82, while frontend/race/static/browser jobs were in progress and macOS/iOS/WebKit queued at that time. #85–#88 are marked `[skip ci]` or no exact successful CI result is recorded in this range. The next CI run must verify the named uploader, the Go data URI decoder, the frontend classifier and handlers, generated bindings, and U2's budget/queue/progress regressions.

### Current checkpoint

- Last audited commit: #88, `9343d04104f3c77fd7f95b19cf7b51abf24882be`.
- Next commit: #89, `a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5` — “U3: accept browser drops and bound data URI parsing [skip ci]”.
- Remaining: 335 of 423 commits.
- PR #3 remains open, unmerged and audit-in-progress. Source TDrive remains unchanged.

## Audit update — commits #89–#96 (checkpoint 2026-12-21)

### Browser File byte intake is now implemented in source

The material change since #88 is #91/#92. #91 creates backend-owned browser-file staging rather than trusting renderer filenames or accepting one unbounded byte payload. Each browser item receives a random token, a private 0700 directory, an opaque 0600 payload file, a separate sanitized display name and a pinned batch/channel context. The bridge accepts ordered, strict-base64 chunks of at most 128 KiB, checks exact offsets and declared size, checks the cache free-space reserve and charges each chunk against the existing 8 GiB batch quota before writing. Completion requires the full declared size, fsync and close; abort, batch termination and context cancellation clean partial staging.

#92 connects this backend to the frontend. Browser File.slice/arrayBuffer reads bounded 128 KiB pieces which are base64-encoded and sent sequentially; the backend response offset is checked. The staged file then goes through the named existing uploader. File batches use the same serial queue, batch lease, destination/encryption capture, Activity rows, progress, per-item cancellation, partial failure handling and queue-full warning as URL imports. The item ceiling is 20, each browser File is limited to 2 GB, the batch remains limited to 8 GiB, cache headroom is preserved and data URIs retain their stricter 32 MiB decoded limit. The data-URI path now uses the same staging lifecycle rather than a separate in-memory decode/upload route.

The native-vs-browser drop path adds a 250 ms grace period. If a Wails native file-path drop arrives at approximately the same screen point (24 px) within one second, it is preferred and consumed once; otherwise the browser File[] fallback is used. This attempts to avoid uploading the same OS file twice when both event channels observe the same drag. The coordinate/time heuristic still needs real cross-platform validation.

Thus the statement in the #88 checkpoint that browser File bytes were not uploaded is historical and is superseded by #92. Actual File byte transport is now present in the reviewed source range. This does not mean every browser/OS can deliver the File payload to the WebView, nor does it make blob: object URLs usable; blob references remain a separate unsupported case.

### CI-discovered integration defects and corrections

#93's reviewer check of #92 identified three concrete issues:
1. Four new App bridge methods were absent from generated TypeScript bindings, and the new methods were absent from multiple Vitest App mocks.
2. Malformed base64 returned the low-level decoding error instead of the typed ErrURLDataURIInvalid sentinel.
3. The no-DOM HTML media fallback did not extract image/video src links.

#94 copies the four generated method exports and their CI-generated IDs, adds all four functions to eight test mocks, wraps base64 decode failures in the sentinel and adds a bounded no-DOM HTML fallback (64 KiB input, at most 20 media sources, 8 KiB per src). However, the regex literals in #94 are double-escaped and therefore do not match normal markup. #95 fixes those regex literal escapes. #96 records that the corrected-head CI run 48164098987 had just been created and all 11 jobs were queued at the recorded snapshot; it does not report a pass.

The earlier run 48159580871 was cancelled after reporting the #92 issues: generated binding/frontend coverage failures, the base64 sentinel test failure on Linux/Windows and the HTML extraction test failure; Android and static/vulnerability passed before cancellation. A separate run 48163967443 was for #94, not the final #95 head. Keep these runs tied to their exact immutable heads.

### Current validation and PR state

At the latest source review-log checkpoint (#96), there is no completed validation of #94/#95. A live check-status query on 2026-12-21 for current PR head e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a returned no check runs/statuses. The current PR metadata reports open, unmerged, mergeable and not draft (updated 2026-12-12). Its PR description currently claims a later CI run 48970072721 passed all jobs, but that claim has not yet been independently confirmed by the current check-status query; retain it as PR-description evidence, not as an independently observed live result. The PR head contains 423 commits and 133 changed files.

### Remaining U3 and security/UX caveats after #96

- Browser File bytes now have an actual chunked staging/uploader path, but DOM delivery is still platform-specific. Linux GTK3 may consume HTTPS text/uri-list before WebKit dispatches the event; macOS WKWebView and Windows WebView2 behavior still require real application/browser tests. A unit test of the classifier is not a native drag test.
- blob: object URLs remain unsupported because they are renderer-origin scoped. Supported browser payloads include actual DataTransfer.files, HTTP(S) URI-list/Firefox URL/HTML media src values and bounded image/video data URIs, when delivered to the app.
- The native file path vs browser byte fallback depends on a coordinate/time match. Test duplicate suppression, fallback on no native event, cross-monitor scaling and event delays.
- The new bridge has four generated methods; all mocks and generated bindings must remain synchronized.
- The no-DOM HTML fallback is a bounded regex extractor, not a complete HTML parser. DOMParser remains the preferred path.
- The 8 GiB aggregate budget, 20-item limit, 2 GB browser file cap, 32 MiB data-URI cap and 1 GiB free-space reserve are separate controls. Do not conflate the caps.
- The named physical staging design from #82 remains: payload-* is a private opaque filename; the sanitized remote/display filename is metadata passed to the existing uploader.

### Next checkpoint

- Last audited commit: #96, `3dad38775954dbf803af32c86c1331c0a314b0fc`.
- Next: #97, `dc87ea8d0ffc4baab66f1e9d146177e16aa31e21` — CI/drop fallback status log.
- 327 commits remain.
- PR #3 remains open, unmerged and audit-in-progress. Do not infer a complete green matrix solely from the PR body; independently reconcile the latest run and exact head.


## Final audit assessment — PR #3, 423/423 commits (2026-12-21)

### Repository and commit-history integrity

The source PR is https://github.com/silicon-valley-mafia/TDrive/pull/3. Base/merge-base is d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; final branch head is e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a. GitHub PR metadata reports 423 commits, 133 changed files, +24,924/−93. The completed ledger has sequential headings 1 through 423, no numbering gaps or duplicates, and 423 distinct SHA fields. The source repository remained read-only; all documentation was written to public-shed-1.

### Review conclusion

The commit history has been audited; this is not a statement that the feature is accepted or merge-ready. PR metadata still reports open, unmerged, not draft and mergeable/clean. A current-head status query returned no checks (zero runs). The PR description references a green workflow on an earlier SHA, but the final head is later than that evidence. There is no independently observed full green matrix on e82ffb0.

The feature scope expanded far beyond direct-file URL import into X/YouTube platform resolution, yt-dlp/aria2c/FFmpeg, resumable downloads, Internet Archive collections, cloud-share rewriting, Telegram native source-copy, CLI, playlists, prefetch and multiple review/preferences features. The source .review directive/control directory was deleted before the new expansion was complete, so later work no longer has the branch-local process/CI ledger. The external commit ledger preserves the previously known scope and handovers.

### Principal technical follow-ups retained

1. **Aggregate bandwidth:** Go HTTP readers share a token bucket, but external helpers receive static rate shares at process launch. Existing helper processes are not rebalanced when another helper starts/exits; configured speed is not a strict aggregate cap across mixed owners.
2. **Cache-space reservations:** preflight checks every result against the same available cache space independently. Two concurrent prefetches may each pass even when their combined expected bytes exceed headroom; no aggregate reservation is taken at preflight.
3. **CLI URL secrecy:** terminal errors redact credentials/query/fragment, but machine JSON serializes the raw input URL in the per-file result, potentially exposing signed query strings or userinfo.
4. **Restart/retry semantics:** URL/Archive retry state and unfinished-import recovery are in-memory or simplified; exact variants, rename, encryption and destination metadata are not fully restored, and the pending list can be cleared before review reopening is known to succeed.
5. **Provider destinations:** Telegram native copies are placed in My Drive (root if another drive is active) and encryption is refused; ensure the UI communicates that before queueing.
6. **Archive freshness/integrity:** manifest metadata is cached for two minutes; MD5 compares against Archive metadata and is not authenticity proof. Architecture text should not overstate per-file fresh manifests.
7. **Native drag/paste:** DOM tests do not prove Windows WebView2, macOS WKWebView or Linux WebKitGTK delivery. Physical browser/OS tests remain necessary.
8. **Scope/acceptance:** the platform/media/tool and archive/CLI expansions are broader than the initial F1-only direction; retain owner acceptance and final requirement-matrix evidence as separate acceptance items.

### Audit status and next target

- PR #1: 35/35 complete.
- PR #2: 522/522 complete.
- PR #3: 423/423 complete.
- PR #6: 7/7 complete.
- PR #4 is the next audit target; #5 and #7–#18 remain pending.

No PR approval, merge, close, retarget or ready action was taken. The source branch remains untouched.
