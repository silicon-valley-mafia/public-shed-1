# PR #4 — deep analysis and interim audit summary

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/4
- **Title:** Add link imports, cache location, Copy to and encrypted imports
- **Source repository:** silicon-valley-mafia/TDrive
- **Base:** master — d1f8b257f2aecebbbc2da542b2f4d17df86d3c24
- **Head at this checkpoint:** integration/pr2-pr3 — aa116db5aac68eb72e04f0a2c99f4c89200811dd
- **Live PR metadata:** 1,079 commits; 663 changed files; +90,198 / −2,458; open, unmerged, not draft, and reported mergeable.
- **Audit status:** In progress. The destination ledger contains commit records #1–#580 from earlier work; this session added detailed records #581–#585. Last audited source commit: fefbeeb0f588f5beeae934d6e26a517b8321955b. Next commit in the verified chronology: #586, 89375c262040f3ee3dcd391389e5c8f4bbcedc9b.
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

The earlier PR4 ledger contains detailed entries for commits #1–#580. The five records added in this session illustrate several different change classes:

- **#581** adds tests requiring pasted URL lists to remain review-first even when browser-file immediate mode is selected, and requiring a second URL list to append to an existing review. It is test coverage, not a product fix.
- **#582** adds a positive test that a staged browser File is not acquired until the user confirms the review. It is test coverage, not implementation.
- **#583** adds a persisted review/immediate preference and a Settings selector. This implements the preference storage and UI, but does not by itself wire the choice into transfer routing or complete the review lifecycle.
- **#584** fixes a test-harness state-restoration defect: the harness had passed an app directory to an API expecting its parent base. It changes test infrastructure, not production cache behavior.
- **#585** records session recovery and an earlier CI matrix in the review log. It is handover documentation only.

The #583 review log reports that a test-first run on #582 passed frontend typecheck/lint and ran 2,528 Vitest tests, with 2,519 passing and nine expected C-U3-7 behavior failures. This is an agent-log-reported red baseline, not a green result, and was not independently retrieved from Actions in this audit. The historical run described in #585 belongs to an earlier code SHA (300b37e1…), not #584 or #585. It reported nine passing jobs, two cancelled macOS jobs and one skipped Windows Store job; the overall workflow was therefore not fully green.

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

- **Documented through:** commit #585, fefbeeb0f588f5beeae934d6e26a517b8321955b.
- **Next source commit:** #586, 89375c262040f3ee3dcd391389e5c8f4bbcedc9b.
- **Remaining by current PR metadata arithmetic:** 494 commits after #585, subject to the pending base-ancestry/count reconciliation.
- **Next action:** fetch and inspect #586's full commit metadata and diff, then continue in bounded chronological batches. Update this summary and the shared tracker only when supported by the newly audited evidence.

See ../commits/COMMITS.md for the chronological commit ledger, ../../PROJECT-TRACKER.md for project status, and ../README.md / ../../METHODOLOGY.md for scope and documentation rules.