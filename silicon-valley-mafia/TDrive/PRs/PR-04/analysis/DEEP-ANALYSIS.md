# PR #4 — deep analysis and interim audit summary

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/4
- **Title:** Add link imports, cache location, Copy to and encrypted imports
- **Source repository:** silicon-valley-mafia/TDrive
- **Base:** master — d1f8b257f2aecebbbc2da542b2f4d17df86d3c24
- **Head at this checkpoint:** integration/pr2-pr3 — aa116db5aac68eb72e04f0a2c99f4c89200811dd
- **Live PR metadata:** 1,079 commits; 663 changed files; +90,198 / −2,458; open, unmerged, not draft, and reported mergeable.
- **Audit status:** In progress. The destination ledger contains records #1–#630 from earlier sessions; this session extended it through #660 with entries #631–#660. Last inspected source commit: #660, c44a359e28a26d2d9b544238877f9d7e6d8b4f99. Next source commit #661: 77fe7faa73f8e134ff8e714c26dd23003b1c7220.
- **Count qualification:** The exact base-to-head compare for the recorded base and head returned `ahead_by=1079`, `total_commits=1079`, and a merge base equal to the exact base SHA. The 1,079 commit inventory count is therefore verified for this head. Re-run the compare if the PR head moves. The earlier 580 records were present in the archive before this session and have not all been independently re-audited in this session.

## Objective and scope

PR #4 is the integration branch combining the configurable cache-location work associated with PR #2 and the URL-import work associated with PR #3. Its owner-authored PR description also reports substantial additional work: Copy to arbitrary destination drives/folders; encrypted uploads and imports; settings for default and per-import encryption; an option controlling encryption of new files written to mounted encrypted drives; a temporary encryption-password reset flow; CLI integration; mobile transfer UI; and a broad set of fixes to copy, retry, cancellation, cache lifecycle, media memory use, mounted-drive semantics, file naming, and upload recovery.

This PR is unusually broad. The PR description is a useful scope map, but it is not proof that every listed behavior is present, correct, or fully validated. Commit-level status must be established from the actual diff, later corrections, tests, and exact-head CI evidence. The summary below distinguishes observed metadata and inspected diffs from claims that remain to be audited across the remaining commit series.

## Architecture and design impact

### Cache location and filesystem safety

The integration retains the configurable cache-location design: a user-selected cache base is validated as a real directory and associated with a filesystem identity marker, rather than trusting that a pathname continues to refer to the same mounted volume. The earlier ledger describes path/handle identity checks, symlink rejection, private marker storage, and fail-closed behavior when the selected removable volume is unavailable. The PR description says PR #4 preserves the safer cleanup behavior from PR #2 while adding URL-import workspaces to startup cleanup.

The PR also describes a large-temp-directory selection rule: use the configured large temporary directory when suitable, otherwise fall back to the cache directory. URL downloads, prefetch, archive staging and related temporary data are intended to follow the selected storage policy. The audit must continue to check every writer and cleanup path, including process restart, logout, interrupted uploads/downloads, portable installs, multiple Windows profiles, unavailable volumes, and path replacement.

### URL import and browser intake

The integrated URL-import subsystem is described as supporting direct links, multiple links, browser drops/pastes, X and YouTube media, playlists/channels, Internet Archive items/collections, cloud-share links, archive extraction and optional media processing. Acquisition may use Go HTTP, aria2c or yt-dlp, with staged files passed through the existing upload pipeline. The PR description also reports an import CLI, destination selection, duplicate review, retry, progress, speed limits and checksum handling.

The key architectural boundary is to keep external acquisition, private staging and the existing upload/encryption path distinct. Important audit dimensions include SSRF and DNS-rebinding prevention, helper-process isolation, authenticated egress proxy enforcement, redaction of credentials and signed URLs, file-name sanitization, disk-space accounting, aggregate quotas, cancellation, resumability, and cleanup after partial failures. The PR body reports fixes in many of these areas, but each must be checked against source changes and tests.

### Copy to and encrypted file handling

The PR description says Copy to replaces a My Drive-only copy flow with file and folder copies to My Drive or writable shared drives, including a destination-folder picker, Keep/Encrypt/Decrypt modes, progress, cancellation and retry. It also describes phone Transfers integration and handling of partially completed copies.

The reported encryption controls include a default for new uploads/imports, a per-import option, and a mounted-drive setting controlling encryption of newly written files. The description specifically states that when the mounted-drive option is disabled, an encrypted file must not be overwritten by plaintext content through save, rename or editor replacement paths. These are security-sensitive data-integrity guarantees; audit the actual write/replace state machine, not only the UI controls.

The PR description explicitly states that shared-drive encryption itself is **not implemented**: a SharedDriveEncryption hook is documented for separate work associated with issue #189. Treat the hook as an extension point, not a completed feature.

### CLI, daemon and generated interfaces

The integration description says the CLI exposes cache and import machine commands, loads custom cache configuration before URL staging, and shares the same cleanup rules as the app. Generated Wails bindings are reported to contain the combined method/type surface from PRs #2 and #3. GUI, CLI and daemon behavior should be checked for parity, especially around encryption defaults, cache-volume availability, cleanup, cancellation, retries and JSON output redaction.

## Cross-commit patterns observed so far

The earlier PR4 ledger contains entries through #630. The first 30 entries added after that checkpoint (#631–#660) span browser drag handling, selected-cache ownership for MountDAV resume uploads, and a write-path test matrix for file uploads. The preceding #581–#585 records are summarized above.

- **#581** adds tests requiring pasted URL lists to remain review-first even when browser-file immediate mode is selected, and requiring a second URL list to append to an existing review. It is test coverage, not a product fix.
- **#582** adds a positive test that a staged browser File is not acquired until the user confirms the review. It is test coverage, not implementation.
- **#583** adds a persisted review/immediate preference and a Settings selector. This implements the preference storage and UI, but does not by itself wire the choice into transfer routing or complete the review lifecycle.
- **#584** fixes a test-harness state-restoration defect: the harness had passed an app directory to an API expecting its parent base. It changes test infrastructure, not production cache behavior.
- **#585** records session recovery and an earlier CI matrix in the review log. It is handover documentation only.

The #583 review log reports that a test-first run on #582 passed frontend typecheck/lint and ran 2,528 Vitest tests, with 2,519 passing and nine expected C-U3-7 behavior failures. This is an agent-log-reported red baseline, not a green result, and was not independently retrieved from Actions in this audit. The historical run described in #585 belongs to an earlier code SHA (300b37e1…), not #584 or #585. It reported nine passing jobs, two cancelled macOS jobs and one skipped Windows Store job; the overall workflow was therefore not fully green.

## Additional patterns from commits #631–#660

The 30 commits added to the ledger after #630 span three connected streams:

- **Browser File drag handling (#636–#653):** a stale internal drag state originally allowed URL-like payloads to bypass the stale-state guard but still rejected Files. #636 reproduces this; #638 adds Files to the shared external payload set while keeping text/plain tdrive-move separate. Later tests cover native Wails path precedence, active-drive and virtual-view gates, nested file-list targets, outside-list drops, editable textareas and the mixed Files + internal move sentinel. #647 removes a brittle assertion about synthetic drop defaultPrevented after the first exact-head test run reported one failure; the expected product contract is tested at dragover plus absence of import side effects. The source log then reports four additional frontend assertion failures on run 48344887976, but that historical run could not be independently retrieved and its correction occurs after #660.
- **MountDAV cache-root ownership (#642–#646):** #642 adds intermediate and assembled-file deletion tests that rename the original workspace and create replacements at the old path; the pinned store must delete from the original opened root and leave replacements intact. #643 tests writable Server.Start failure after the selected-volume marker changes, including an OS-temp sentinel check. #646 skips only the POSIX permission-bit assertion on Windows; it does not change production directory creation. Run 48341846881 is described in the source log as failing the Windows assertion on #643, with the test guard then added in #646. That run ID was not available from the current Actions API.
- **Write-path/cache staging coverage (#648, #651, #655–#660):** #648 and #651 test the desktop encrypted multipart source-local staging exception, custom-cache precedence and fallback to the selected cache if the source parent disappears. #655 introduces a real file-service upload fixture; #656 adds multipart receipt measurement; #657 corrects its test fixture to 13 bytes with 4/4/4/1 part sizes; #658 checks plaintext versus encrypted staging and captures the actual cache_dir for ciphertext temp events. #660 applies the desktop Low memory calculation using a fixed 8 GiB input (256 MiB effective Go limit and a 70% transient budget) and verifies a 1 MiB multipart plaintext upload does not produce extra scratch files. These commits add tests, evidence and architecture notes; they do not themselves change the production upload or memory-limit algorithms.

### CI evidence quality for this batch

- The source log attributes run 48342261078 to #644 and says the frontend typecheck/lint passed, 2,545 tests passed and one new synthetic-drop assertion failed. #647 changes that test oracle; this is a source-log assertion, not an independently retrieved run result.
- The source log attributes run 48344887976 to #653 and later reports four new boundary-test assertions failing (all tied to defaultPrevented expectations), with existing tests passing. At its initial poll, it reported multiple successful jobs and others in progress/queued. The exact run could not be fetched from the current Actions API; its final result is therefore unverified here.
- Run 48341846881 is attributed to #643 and described as passing frontend, static, Linux, Android, bindings and browser checks while failing the Windows POSIX-mode assertion. #646 changes the test guard. The exact run was not independently retrievable.

No local Go, frontend, race, build or platform test execution was performed during this documentation session. Do not turn an agent-log poll into a final green CI claim.

## Overall status and resolution

- **PR state:** Open; not merged; not draft. GitHub metadata reported it as mergeable at the time checked.
- **Review/discussion state:** The queried issue comments, submitted reviews and inline review threads returned empty collections at this checkpoint. This is a point-in-time observation.
- **Current-head CI:** The workflow-run query for the observed PR head returned no run objects. Do not infer that CI passed or failed from the PR's mergeable flag or from older review-log entries.
- **Feature resolution:** Not yet assessed globally. Some components are clearly introduced or extended by the described scope; other items are test-only, documentation-only, or explicitly unimplemented. A final resolved/partially resolved/unresolved classification requires the complete commit audit and validation review.

## Integration and merge guidance

The PR description says to merge **either PR #4 alone or PRs #2 and #3**, not all three, because #4 combines their work. PR #6 is described as independently mergeable. PR #5 is a closed, unmerged, draft scratch timing baseline for PR #3 and is marked do-not-merge; it is not an integration candidate.

These are source PR instructions, not actions taken in this documentation task. No PR was approved, merged, closed, retargeted or marked ready by this audit.

## Key risks and remaining audit questions

1. **Inventory completeness:** The current compare verifies 1,079 commits ahead of the exact base at head aa116db5aac68eb72e04f0a2c99f4c89200811dd. Continue auditing the individual diffs and rerun the compare if the head changes.
2. **Cache and staging ownership:** Verify all writers and cleanup paths respect the selected volume, ownership boundaries, pinned directory handles and process-lock constraints. Check crash recovery, logout, portable/multiple-profile scenarios and unavailable-volume behavior.
3. **Encryption integrity:** Verify that plaintext writes cannot replace encrypted mounted-drive files when the setting is disabled, including temporary-file rename and editor-save paths. Verify password reset/rewrap semantics and ensure shared-drive encryption is not represented as implemented.
4. **Copy and retry correctness:** Audit partial folder copies, cancellation during transformation/upload, retries after missing receipts, duplicate risk, restart recovery and orphaned remote parts.
5. **URL import safety:** Verify SSRF defenses at preflight and acquisition time, helper-process network confinement, secret redaction in logs/CLI JSON, archive path traversal defenses, filename handling, resumable transfers and aggregate storage/batch budgets.
6. **Memory and media interactions:** Verify cache reclaim under pressure, thumbnail decode reservations, range-reader limits, HLS/fMP4 behavior and that idle media caches cannot indefinitely block writes or uploads.
7. **Cross-platform behavior:** Separate unit-test claims from actual Linux, Windows, macOS, iOS, Android and WebKit runs. Record queued/cancelled/skipped lanes as such.
8. **Claims versus tests:** Some fixes are described in the PR body or review log. Each needs a corresponding commit diff and meaningful test or explicit unverified label.

## Validation limits

No local Go, frontend, race, build or platform tests were run as part of this documentation session. The exact-head Actions lookup returned no workflow runs for the PR head queried. Historical run summaries quoted above are attributed to review-log text and are not independent current-head verification.

## Continuation checkpoint

- **Documented through:** commit #660, c44a359e28a26d2d9b544238877f9d7e6d8b4f99.
- **Next source commit:** #661, 77fe7faa73f8e134ff8e714c26dd23003b1c7220.
- **Remaining by verified compare count:** 419 commits after #660 at the recorded head; rerun the compare if the PR head moves.
- **Next action:** fetch and inspect #661's full metadata and diff; continue in bounded chronological batches. Reconcile the latest U3 and W-write-path CI evidence before describing any new test as passed.

See ../commits/COMMITS.md for the chronological commit ledger, ../../PROJECT-TRACKER.md for project status, and ../README.md / ../../METHODOLOGY.md for scope and documentation rules.