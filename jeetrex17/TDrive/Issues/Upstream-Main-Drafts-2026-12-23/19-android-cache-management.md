# Follow-up 19 — Android cache visibility, cleanup and smart maintenance

**Disposition: DRAFT_ISSUE (provisional; scoped to Android user-facing cache management).**

**Prepared by ChatGPT (OpenAI).**

## Proposed issue title

[feature] Add Android storage overview, cache cleanup and smart maintenance

## Summary

Give Android users a safe, in-app way to understand TDrive's local storage use, reclaim disposable cache space, and let TDrive maintain regenerable cache automatically. The Android app should make it clear which bytes are disposable cache and which belong to durable application state or user data.

This proposal is **not** a request to add a second cache-location setting, wipe all app data, or rebuild the Android file-list database. It is a user-facing storage/maintenance layer with an explicit **Clear cache** action and a safe **Smart maintenance** policy.

## Current upstream evidence and overlap

The following current-mainline evidence was inspected at code-search snapshot `d1f9c32b0dcf01f250a30013faed7f7101668810`:

- Android redirects its configuration/cache roots into the app-private sandbox in `internal/app/app.go`; this is not the same as a user-visible cache-management feature.
- The gallery already has a bounded disposable thumbnail cache with LRU eviction. The gallery architecture documents a 256 MiB mobile disk-cache budget and explicitly says cache cleanup must not remove database/WAL history, rendition send intents, backup ledgers or user downloads.
- `internal/app/gallery_storage.go` exposes `GetGalleryStorage` (cache bytes, configured cache limit, entry count and catalog bytes) and `ClearGalleryCache`. The generated frontend bridge exposes both calls.
- The current app E2E smoke test asserts that the tested app surface does not render the “Photo cache” or “Local catalog” labels and does not call `GetGalleryStorage` or `ClearGalleryCache`. The backend capability therefore exists, but it is not exposed in that tested user-facing surface.
- Existing gallery LRU eviction is already automatic. This proposal must not ask maintainers to reimplement that mechanism; it asks for clear visibility, a user-triggered control and a coherent Android maintenance experience around the existing safe cache boundary.

Related upstream items:

- [#206 — cache/temp storage location](https://github.com/jeetrex17/TDrive/issues/206) is the existing cache/storage-location proposal. Do not duplicate its path-configuration scope.
- [#148 — “Could not open your saved drive”](https://github.com/jeetrex17/TDrive/issues/148) reports that an Android OS cache wipe temporarily helped. This is historical symptom evidence, not proof that cache growth caused the failure.
- [#221 — Android file/folder listing fails after extended use](https://github.com/jeetrex17/TDrive/issues/221) is an open bug report describing a listing failure after days of use and thousands of files, with reinstall/wipe-data as the reported workaround. Keep that defect and its root-cause investigation in #221; do not claim that a Clear cache button fixes it or that cache is its cause.
- Android photo-backup staging, resumable transfer state, the local catalog/projection, SQLite WAL files and other recovery-related state are not interchangeable with disposable thumbnails.

## User-facing behavior

Add an Android **Storage & cache** area under the existing account/settings experience. It should show a concise breakdown with refreshable values, such as:

- **Disposable media cache:** current bytes, configured limit and entry count; identify this as regenerable thumbnail/media data.
- **Local catalog and database:** report separately from disposable cache where supported. Explain that this is durable index/state, not something the Clear cache button removes.
- **Temporary and transfer staging:** show only if it can be measured accurately and safely attributed. Distinguish active work from abandoned/orphaned files; do not label active staging as disposable.
- **Available device storage:** show the OS-reported free-space figure if it can be obtained reliably, and avoid implying TDrive controls storage used by other apps.

Provide a clearly labelled **Clear cache** button. It should state the scope before confirmation (initially, the existing disposable gallery/thumbnail cache), show progress where useful, and report how much space was reclaimed and any cleanup failures. Refresh the displayed storage values after the operation.

Provide **Smart maintenance** using the existing bounded/LRU cache policy and safe ownership rules. Where additional maintenance is implemented, it may remove only TDrive-owned temporary artifacts proven to be abandoned and no longer referenced by an active operation or recovery journal. It should run at safe lifecycle points and/or when low storage is detected, without repeatedly interrupting foreground work.

## Acceptance criteria

1. Android users can open a discoverable Storage & cache screen and see the current disposable media-cache usage, configured limit and entry count.
2. The screen distinguishes disposable cache from the local catalog/database and any other durable or recovery-critical state. The labels explain the difference in plain language.
3. A **Clear cache** action is available on Android. It confirms the exact data class being removed and initially delegates only to the existing gallery-cache clear operation unless a separately audited safe category is added.
4. Clearing the disposable cache does not log the user out, remove Telegram credentials/session data, delete or rebuild the local catalog, alter SQLite database/WAL history, delete photo-backup sources or ledgers, discard resumable transfer state, remove active upload/download staging, delete user downloads, or touch Telegram-hosted files/messages.
5. Cleanup is scoped to the current app/account/cache ownership and cannot remove another account's data or another TDrive installation's files.
6. Smart maintenance retains the current size-bounded LRU behavior for regenerable thumbnails and may clean only explicitly classified, TDrive-owned orphaned temporary files after proving they are not active or journal-referenced.
7. If deletion fails or the cache is in use, the UI reports a partial/failed result accurately, preserves accounting for undeleted files, and offers a safe retry; it must not claim all space was reclaimed.
8. The UI refreshes usage after cleanup and reports reclaimed bytes from measured before/after values rather than estimating.
9. Android low-storage behavior is conservative: it must not interrupt or corrupt active transfers, and it must not promise to free space that belongs to durable state.
10. Add tests for cache usage display, clear confirmation/scope, successful and partial cleanup, restart persistence, low-storage behavior, active transfer protection, account/drive switching, and preservation of catalog/WAL, backup and resumable-transfer state. Include physical Android-device verification for actual disk reclamation and OS storage reporting.

## Explicit non-goals and safety boundaries

- Do not add another configurable cache directory or cache-path preference; keep that under #206.
- Do not expose an unrestricted **Clear app data** or **Delete all local data** action as “Clear cache”.
- Do not delete the SQLite catalog/projection, WAL/SHM files, backup ledgers, sync/recovery journals, rendition send intents, Telegram sessions/API credentials, encryption keys, vault state, user downloads, or active transfer staging.
- Do not delete remote Telegram messages/files or change drive contents.
- Do not assume all files in Android's app-private storage are disposable.
- Do not conflate this feature with the file-list failure in #221. Diagnose and fix that bug independently.

## Open questions for implementation

- Which Android-owned temporary directories beyond the thumbnail cache can be measured and safely classified as orphaned without racing active work?
- Should the first release expose only the gallery cache, with additional categories added after ownership and recovery guarantees are proven?
- Which Android low-storage signals are reliable across the supported API range, and at what safe lifecycle points should maintenance run?
- Should the storage overview show total app-private usage, or only categories TDrive can attribute precisely? Never display a misleading total if OS/WebView-managed storage cannot be separated.

## Publication status

This is a planning draft in `silicon-valley-mafia/public-shed-1`, not an upstream issue. Recheck current upstream code and issue/PR state before publication. Upstream `jeetrex17/TDrive` remains READ-ONLY; no issue, comment, PR, branch or source change is authorized by this draft.


## Current-mainline revalidation — 2 January 2027 04:36 IST

- Current upstream master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3; latest stable v2.4.0 (2026-12-06).
- Upstream issue #221 remains the separate open Android file/folder listing failure report; do not claim that cache cleanup resolves it or that cache growth is the cause.
- Open PR #232 adds a separate private TDrive/updates APK-update cache on its branch. It is not merged into master and is not the gallery's disposable thumbnail cache. If merged, cache-maintenance scope must preserve an active/ready update APK until the installer consumes or safely invalidates it; do not clear update staging as ordinary gallery cache.
- PR #230's mobile file-sharing staging is a separate one-day private share cache and likewise must not be conflated with thumbnail cache or durable catalog state.
- No new mainline user-facing Storage & cache screen or Clear cache action was established in this revalidation. Existing backend gallery-storage capabilities and bounded LRU remain distinct from the requested Android UI. Source 19 remains a separate DRAFT_ISSUE follow-up; it is not one of the original 18 source rows.
- Sources: https://github.com/jeetrex17/TDrive/issues/221 ; https://github.com/jeetrex17/TDrive/pull/230 ; https://github.com/jeetrex17/TDrive/pull/232 . Prepared by ChatGPT (OpenAI).
