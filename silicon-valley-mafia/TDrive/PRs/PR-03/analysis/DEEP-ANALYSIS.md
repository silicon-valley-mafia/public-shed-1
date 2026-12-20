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
