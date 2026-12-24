# PR #19 — deep analysis: direct-download-link import CI check

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/19
- **Title:** [CI only] [DO NOT MERGE] Import files from direct download links
- **Base/head:** master at d1f8b257f2aecebbbc2da542b2f4d17df86d3c24 → feat/import-from-link at fffaf4b61478811222048ba5cf700e3bfdf779bf.
- **PR state:** Closed, unmerged and draft. The PR body explicitly says this is a CI check for the upstream link-import PR and must not be merged.
- **Commit inventory:** 3 commits, 24 changed files, +1,589/−8. The exact source compare confirms 3 commits ahead, 0 behind, with the recorded master SHA as merge base. The current head is `fffaf4b61478811222048ba5cf700e3bfdf779bf`.
- **Upstream relationship:** The run metadata associates the head with jeetrex17/TDrive#220, the open upstream feature PR “Import files from direct download links.” PR #19 is the CI-only fork-side check; it is not a separate unrelated product feature.

## Objective and scope

PR #19 introduces a native “New → Import from link” flow: a user pastes one or more direct HTTP(S) file URLs, TDrive downloads each file into its existing upload-staging area, and the frontend sends the staged paths through the normal upload selection flow. The explicit design goal in the upstream PR description is to avoid downloading a file to the user's normal Downloads folder and then uploading it again, which would double local disk usage and waiting.

This feature deliberately reuses the existing upload path rather than implementing a second uploader. Encryption choice, upload queueing, progress/activity rows, failure reporting and retry remain owned by the established transfer pipeline. The third commit adds a Drive-specific compatibility layer for public Google Drive file-share links; it does not replace the normal upload pipeline.

## Architecture and data flow

1. **Entry point:** Desktop AppShell passes a link-import action into UploadMenu. The mobile FAB also exposes the menu entry. The UI mounts a dedicated LinkImportModal.
2. **Input parsing:** The frontend link-list parser splits text on whitespace, removes blanks and exact duplicate strings, and preserves first-seen order. The parser does not decide whether a URL is safe or downloadable; backend validation handles that.
3. **Modal/controller:** The modal uses the existing ModalShell and a small modal-store payload for progress. Ctrl+Enter/Cmd+Enter submits while ordinary Enter inserts another line. The controller prevents concurrent submissions in its module state, subscribes to link_download_progress, updates filename/index/count/received/size and calls backend cancellation on close.
4. **Backend bridge:** New Wails methods DownloadLinksForUpload and CancelLinkDownloads are exposed; generated DTOs describe per-link failures and the result paths. The frontend API normalizes the result and filters returned path values.
5. **Download implementation:** A per-App linkImportState permits one active batch. The downloader sequentially fetches up to 100 unique links. It accepts HTTP/HTTPS only, follows no more than ten HTTP(S) redirects, applies connect/TLS/header timeouts and rejects non-2xx results, declared HTML/XHTML, empty bodies and bodies larger than the 40 GiB per-file limit. Unknown-length bodies are capped while streaming. A 60-second no-progress watchdog cancels a stalled file; a slow but continuously progressing download has no overall duration limit.
6. **Google Drive compatibility (commit #3):** Recognizes common public Drive file URL forms (`/file/d/<id>`, account-prefixed variants, `open?id=`, `uc?id=` and Drive's download URL), validates the file ID, preserves selected query parameters such as `resourcekey`, and rewrites the URL to Drive's download endpoint. If Drive still returns HTML, the code reads at most 512 KiB and parses the `download-form` or `uc-download-link` to obtain one confirmation download request. Only an explicitly extracted form/link target on the expected Drive HTTPS hosts is accepted. Folder links get a dedicated error; private/unavailable and quota pages receive targeted messages. Native Google Docs editor links are not converted into file downloads.
7. **Staging and ownership:** Files are placed in the existing resumable-upload-sources/source-* hierarchy with private filesystem permissions and backup exclusion. They are registered as picker-source copies, allowing the existing release/ownership machinery to retain them while queued or uploading. Cancellation deletes already completed staging copies; successful uploads remove their staged copies once the upload journal no longer references them; failed uploads remain available for retry. Startup sweeping is changed to run on desktop as well as mobile.
8. **Normal upload pipeline:** The transfer module captures the current destination, serializes the operation with the upload-selection lock, downloads the links, reports per-link failures, rechecks that the destination is still current, and routes successful staged paths through importSelection. If the destination changed while downloading, the picked-source release path is used instead of importing to a stale folder.

9. **Drive-specific user feedback and docs:** The modal subtitle now names public Google Drive file links as accepted inputs. The architecture guide records supported link forms, the Drive download host and one-time virus-scan confirmation handling.

## Root cause / motivation

The feature removes the manual two-step workflow of saving a remote file locally and then uploading it. It also avoids a parallel upload implementation: the download step only materializes file bytes into TDrive's established staging directory, and the upload step remains the existing file-selection pipeline.

## Resolution and feature status

| Area | Assessment |
|---|---|
| New Import from link UI | Implemented in UploadMenu, mobile FAB and LinkImportModal. |
| Input parsing | Implemented for whitespace-separated links, line-separated links, blanks and duplicates. |
| Backend HTTP download | Implemented for direct HTTP(S) links and public Google Drive file links, with per-link failures and sequential processing. |
| Google Drive link compatibility | Implemented for common public file-link forms; follows one validated Drive confirmation target and distinguishes folder, quota and private-file responses. |
| Filename and MIME handling | Implemented using Content-Disposition, final URL path/host fallback, MIME extension fallback and cross-platform filename sanitization. |
| Progress and cancellation | Implemented through runtime progress events, a single-batch guard, cancellation and staged-file cleanup. |
| Upload integration | Reuses the ordinary encryption, queue, progress, Activity, failure and retry path. |
| Staging lifecycle | Uses the existing resumable-upload source directory; desktop startup sweep is enabled. |
| Generated bindings | Follow-up commit reorders the new operation and exports the result DTO models. |
| CI | Earlier run #559 failed in govulncheck. Latest exact-head run 51329041986 also failed in govulncheck; 8 jobs succeeded, 2 were cancelled and Windows Store packaging was skipped. |
| Security/resource hardening | Not fully established: the new downloader does not show a private-address/DNS egress filter or an aggregate batch-byte cap. |
| Merge/resolution | Closed unmerged draft marked DO NOT MERGE. No acceptance/merge claim is made. |

## Pros and strengths

- **Single upload pipeline:** Link downloads inherit existing encryption choice, upload queue, progress, Activity, failure reporting and retry behavior.
- **No second local-download workflow:** The file is written straight to the app's staging area rather than first being saved into the user's ordinary Downloads folder.
- **Resilient batch semantics:** One bad link does not prevent later links from being attempted; failures are returned individually while successful paths continue into upload.
- **Bounded individual download:** A 40 GiB per-file limit, streaming max-plus-one check, redirect limit, protocol restriction and no-progress timeout are present.
- **Filesystem care:** Names are sanitized, files and directories use private permissions, backup exclusion is applied and startup cleanup checks journal references before deleting retained source copies.
- **Cancellation:** The UI can stop the active batch, and the backend removes already-finished staging paths when cancellation is observed.
- **Test coverage:** The new tests exercise parsing, filename selection, redirects, non-file responses, size boundaries, stalls, cancellation, partial failure, cleanup and single-batch behavior. Commit #3 adds Drive URL-shape/resource-key tests, folder rejection, virus-scan-form following, downloaded filename/content assertions, quota/private/missing/foreign-host cases and staging-cleanup assertions.

## Cons, risks and unaddressed questions

- **No visible private-address/SSRF destination guard:** parseLink validates that the URL has an HTTP(S) scheme and host. The client clones the default HTTP transport and uses a normal net.Dialer; the redirect callback checks scheme and redirect count. The inspected implementation does not reject loopback, private, link-local or metadata-service address ranges, nor does it show DNS-result validation/rebinding protection. Because requests run from the native app process, a pasted URL can reach network endpoints available to the user's machine. This is a security review item, particularly if users may paste links supplied by untrusted parties. This observation is based on the new downloader code; no exploit was executed.
- **No aggregate batch-byte quota:** The code caps each file at the existing 40 GiB large-file limit and caps a batch at 100 unique links, but the inspected batch loop has no aggregate downloaded-byte or reserved-disk budget. The theoretical maximum staging exposure can therefore be very large. A cumulative quota/free-space reservation would be a useful hardening step.
- **HTTP is accepted:** Plain HTTP is deliberately supported alongside HTTPS, but it provides no transport confidentiality or server authentication. Users should understand that an HTTP source can be modified in transit.
- **No overall deadline:** A transfer can run indefinitely while bytes continue to arrive. The watchdog only resets when progress is observed; the per-connection timeouts do not impose an overall batch duration.
- **Content-type checks are header-based:** HTML/XHTML declared by Content-Type is refused. The new code does not prove that arbitrary binary-labeled payloads are content-sniffed to detect mislabeled HTML.
- **Batch failure semantics:** A failure on one link is returned and the remaining links proceed. When every link fails, the modal shows a summary; with partial success, the successful paths upload and individual failures are shown separately. The new UX should keep those two outcomes clear.
- **Drive HTML parser fragility:** The new resolver recognizes a small set of provider-specific HTML signatures and scans only the first 512 KiB. Changes to Drive's markup, form ID, anchor placement or localized quota text can cause a valid public file to be reported as private/unavailable. A 401/403/404 is classified as private before its body is inspected, so a quota page returned with one of those statuses may lose the quota-specific message.
- **Redirect boundary:** The HTML form/action URL is checked against the expected Drive HTTPS hosts, but the shared downloader's `CheckRedirect` callback only checks scheme and hop count. Subsequent HTTP(S) redirects are not restricted to Drive hosts. The new helper therefore does not establish a complete Drive-only redirect chain.
- **Large inherited context:** The three-commit PR is a focused 24-file change, but it depends on existing resumable-upload ownership, journaling and cleanup behavior. Those systems are not newly introduced here and are not re-audited as new changes in this PR.

## Tests, CI, review and validation evidence

- The PR adds backend tests for Content-Disposition filename parsing, URL/MIME fallbacks, redirects, refusal of non-2xx/HTML/empty/unsupported/oversized downloads, streaming size enforcement when length is unknown, stall cancellation, per-link continuation, cancellation cleanup, single active batch, filename sanitization and progress.
- Frontend tests cover link-list parsing, blank input, whitespace, duplicate removal and menu presence/absence depending on whether a handler is supplied.
- PR #19 has no issue comments, review submissions or inline review threads in the retrieved GitHub results.
- Earlier-head Actions run: [CI run #559 — 50582032886](https://github.com/silicon-valley-mafia/TDrive/actions/runs/50582032886), event pull_request, head f9c7b5989d22b615632d12f2865995bd5a182177, completed 2026-12-20 04:51:41 UTC. Overall conclusion: **failure**.
- Successful jobs: Browser frontend contracts, Targeted race detector, WebKit media contracts, Wails Linux/amd64, Generated bindings, Wails Windows/amd64, Wails Darwin/arm64, Tests and frontend build, Android arm64, and iOS simulator/device archive. Windows Store sideload packaging was skipped.
- Failed job: Static and vulnerability analysis. Staticcheck succeeded; govulncheck failed with exit code 3.
- The log identifies four reachable Go standard-library findings in net/http while the CI toolchain was Go 1.26.11, with Go 1.26.12 listed as fixed: GO-2026-7052 (ReverseProxy trailer CPU exhaustion), GO-2026-7051 (IDNA processing CPU exhaustion), GO-2026-7049 (HTTPS-proxy HTTP/2 connection pooling under target authority), and GO-2026-7037 (excessive allocations in media-type parsing). The example call traces point to existing analytics, updater, app-startup and gallery-server code paths; they do not demonstrate that the new link downloader introduced those findings. The scan also reported two findings in imported packages and six in required modules for which it said the analyzed code did not appear to call the vulnerable functionality.
- Latest exact-head Actions run: [51329041986](https://github.com/silicon-valley-mafia/TDrive/actions/runs/51329041986), head `fffaf4b61478811222048ba5cf700e3bfdf779bf`. The 12 returned check runs show 8 success, 1 failure, 2 cancelled and 1 skipped. Successes: Android arm64, Windows Wails, Linux Wails, targeted race detector, WebKit media contracts, browser frontend contracts, tests/frontend build and generated bindings. Failure: Static and vulnerability analysis. Cancelled: macOS Wails and iOS simulator/device archive. Skipped: Windows Store sideload packaging.
- The exact-head failed-job log says Staticcheck completed, then `govulncheck` exited 3. It reports four reachable `net/http` standard-library findings under Go 1.26.11—GO-2026-7052, GO-2026-7051, GO-2026-7049 and GO-2026-7037—with Go 1.26.12 listed as fixed. Example call traces point to existing analytics, updater, app-startup and gallery-server paths, not specifically to the new Drive helper. The scan also reports two imported-package findings and six module findings that it says the analyzed code does not appear to call.
- No local Go, frontend or E2E test was run during this documentation task.- No local Go, frontend or E2E test was run during this documentation task.

## Final disposition

PR #19 is fully documented as a CI-only, closed, unmerged, draft PR explicitly marked DO NOT MERGE. All three source commits are documented and the 3/3 base-to-head inventory is exact. The direct-link import and public Google Drive compatibility implementation are present, but the latest exact-head workflow is not green: govulncheck found inherited Go 1.26.11 standard-library vulnerabilities, macOS and iOS jobs were cancelled, and Windows Store packaging was skipped. Private-network destination filtering, redirect-chain host enforcement and aggregate batch budgeting remain review risks. The PR must not be described as merged or fully cleared by CI.

See [the commit ledger](../commits/COMMITS.md), [the PR index](../../README.md), and [the project tracker](../../PROJECT-TRACKER.md).