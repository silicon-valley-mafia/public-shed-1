# Source 01 - Direct URL/file/video import

**Disposition: ALREADY_TRACKED** for direct HTTP(S) file import.
**Residual scope: NEEDS_CLARIFICATION** for extractor-backed YouTube/media sources.

## Source request

The community proposal asks users to import direct HTTP(S) file/media links without first downloading them manually, then considers extractor-backed YouTube/media sources as a later phase. It calls for progress, cancellation, retry, safe filename handling, bounded staging, redirect/destination validation and size limits. The source explicitly says the original roadmap was rough and needs revision.

Source: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/01-url-import.md (blob 51777e0ec78e5ff57c551763d4e17dac1ef04930).

## Current upstream evidence

- Repository: jeetrex17/TDrive. Dynamically resolved default branch: master.
- Default-branch HEAD at this check: d1f8b257f2aecebbbc2da542b2f4d17df86d3c24 (2026-12-06 12:48:33 UTC).
- Latest stable release: v2.4.0, published 2026-12-06 15:45:57 UTC, target master.
- PR #220 - Import files from direct download links - is OPEN and UNMERGED. Base: master at d1f8b257f2aecebbbc2da542b2f4d17df86d3c24. Head: silicon-valley-mafia:feat/import-from-link at f9c7b5989d22b615632d12f2865995bd5a182177. Two commits: e7256e9b014e487e9b2a2c4448286fad2d1445e0 and f9c7b5989d22b615632d12f2865995bd5a182177.
- PR: https://github.com/jeetrex17/TDrive/pull/220

PR #220 implements New > Import from link. It accepts direct HTTP(S) file links (one per line, up to 100), downloads into staging and hands paths to the ordinary upload pipeline, preserving encryption choice, queue, Activity, failures and Retry. It rejects non-HTTP(S), HTML, empty and over-limit files; derives names from Content-Disposition/URL; reports progress; cancels and cleans partial files; and allows one bad link not to stop the batch.

The changed-file list includes internal/app/link_import.go (489 lines), internal/app/link_import_test.go (299 lines), frontend modal/queue integration, transfer architecture documentation and staging cleanup. Tests in the PR cover filenames, redirects, invalid/non-file responses, size limits, stalled downloads, cleanup, partial batch failure, cancellation, duplicate links and staged-source ownership.

## Disposition rationale

Classify direct-file import as ALREADY_TRACKED, not ALREADY_IMPLEMENTED. The open PR has implementation and tests on its head branch, but it is not merged into upstream master and is not in v2.4.0. Do not create a duplicate issue for this scope.

The extractor-backed YouTube/media phase is not part of PR #220's direct-file scope. The source calls it a later phase and does not settle interaction model, extractor dependencies, source-site terms, authentication/access restrictions or supported platform boundaries. Do not expand PR #220 or create a separate issue without a fresh product-scope decision. Keep this residual as NEEDS_CLARIFICATION.

## Confidence and remaining checks

- Direct HTTP(S) scope already tracked: HIGH confidence.
- Mainline/release implementation: NOT IMPLEMENTED at recorded HEAD/tag because PR #220 remains open and unmerged.
- Extractor-backed YouTube/media support: NEEDS_CLARIFICATION; no evidence it is implemented or tracked by PR #220.
- Recheck PR #220 after merge/close and inspect later review comments before finalizing the overall 18-item tracker.

Upstream remains strictly READ-ONLY. No upstream issue, comment, PR, branch, commit or code was created or modified.

**Prepared by ChatGPT (OpenAI).**