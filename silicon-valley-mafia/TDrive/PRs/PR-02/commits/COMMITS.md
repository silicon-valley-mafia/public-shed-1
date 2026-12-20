# PR #2 — Commit-by-commit documentation

Source: [TDrive PR #2](https://github.com/silicon-valley-mafia/TDrive/pull/2)  
Comparison: master (d1f8b257f2aecebbbc2da542b2f4d17df86d3c24) → feature/configurable-cache-location (192927422396f664a18aa0919a0d433321d1c8d7)  
Inventory: 522 commits. This file currently documents commits 1–8 only. Entries are kept in compare order.

---

## 001 — a846deba3f0c63e66b4426dbe7f6a2744cf7fba7

**Message:** feat: add desktop configurable cache location  
**Git author/date:** Deepesh J — 2026-12-01 01:23:45 UTC  
**GitHub account:** silicon-valley-mafia  
**Diff scope:** 42 files; introduction of the initial custom-cache implementation.

### Code changes

The initial change spans backend storage, service integrations, desktop UI, generated bindings, localization, tests, documentation, screenshots, and CI.

**Backend and service files**
- backend/datadir/datadir.go: adds CacheVolumeMarkerName, marker state alongside the cache override, SetCustomCache, CustomCacheConfigured, CacheBase, read-only volume validation, marker verification, safe directory checks, guarded custom-cache directory creation, and volume validation before/after temp creation and stale-temp cleanup.
- backend/datadir/datadir_test.go: adds tests for read-only volume validation, missing/mismatched markers, symlinked base/marker/cache roots, override distinctions, cache-base reporting, and cleanup behavior after a simulated volume identity change.
- backend/core/engine.go: changes startup cleanup failure handling so a configured custom cache being unavailable produces a warning and skipped cleanup rather than aborting engine construction; default-cache cleanup errors still fail construction.
- backend/services/file/service.go and new backend/services/file/service_cache_location_test.go: make an explicitly configured cache base take precedence over source-local staging for upload temporary files; test placement under the configured cache.
- backend/thumbnail/cache.go and backend/thumbnail/cache_test.go: add NewCacheWithValidator, validate the root around cache operations and eviction, and test rejection of symlinked entries.
- backend/updater/cache.go, cache_test.go, download.go, download_test.go, service.go, and service_test.go: add cache validators to updater options and cache lifecycle; validate before directory creation/pruning/download writes; create partial files with exclusive creation; guard cleanup after volume loss; reject symlink/non-regular payloads; and test fail-closed behavior.
- internal/app/cache_location.go: introduces the CacheLocation DTO and preference model, native folder selection, persistent preference loading, marker generation/validation, persistent-data overlap checks, writable-directory probing, marker persistence, and selection/read APIs.
- internal/app/cache_location_test.go: covers loading/saving preferences, path safety, volume markers, data/cache directory privacy, and unavailable/replaced locations.
- internal/app/app.go: wires cache preference loading into application startup before cache-backed services are created.
- internal/app/media.go: directs thumbnail cache storage to the selected cache and disables fallback to the system temp path when a configured cache is unavailable.
- internal/app/photo_backup.go, photo_backup_staging.go, and photo_backup_test.go: use the selected cache for desktop photo-backup staging, add staging-root and cleanup helpers, and validate cache availability around staging writes/cleanup.
- internal/app/updates.go and updates_test.go: set the updater cache directory from the selected cache and supply a validator; tests cover configured-cache use and disabling the updater when the custom volume is unavailable.
- internal/app/trash_sweep.go: makes trash-sweep startup idempotent by retaining a local stop channel and refusing duplicate starts; stop safely clears and closes the existing channel.

**Frontend and generated API**
- frontend/bindings/TDrive/internal/app/app.ts: adds bindings for GetCacheLocation and SelectCacheLocation.
- frontend/bindings/TDrive/internal/app/models.ts and index.ts: add/export the CacheLocation DTO with directory and base.
- frontend/src/api.ts and new frontend/src/api/cache-location.ts: expose cache-location API functionality to the frontend.
- frontend/src/ui/chrome/ProfileMenu.svelte and ProfileMenu.dom.test.ts: surface the cache-location action in the account/profile menu and test the DOM contract.
- frontend/src/ui/i18n/catalogs/workspace/{east-asia,en,europe-mena,south-southeast,west}.ts: add localized workspace strings for the new UI.
- frontend/e2e/settings.spec.ts: adds/updates browser-level checks for the new profile-menu action and cache-location flow.

**Documentation and CI**
- .github/workflows/ci.yml: uploads cache-location screenshot artifacts (14-day retention; absent screenshots are ignored).
- docs/architecture/README.md: links the cache-storage architecture page.
- docs/architecture/cache-storage.md: documents persistent-versus-disposable data, selection, marker checks, failure semantics, platform behavior, and tests.
- docs/architecture/runtime-and-platforms.md: records startup behavior when a configured cache volume is unavailable.
- docs/screenshots/cache-location-menu-preview.svg: adds a UI preview asset.

### Root cause / motivation

The commit message identifies the new feature. The implementation addresses the operational problem of allowing users to move disposable cache data off the default OS cache volume, including onto removable storage, while preventing an unmounted volume's leftover mount-point directory from being treated as the selected disk. It also avoids treating the cache as durable user data.

### Status

**Partially resolved at this commit level.** The initial desktop selection and service-routing path is implemented. However, the first implementation still contains hardening gaps that are addressed by subsequent commits in this same PR:
- Marker reads use os.ReadFile without a size limit; commit 005 introduces a strict maximum.
- Several cleanup/access paths still validate a pathname and then operate by pathname; later commits centralize temp removal and continue moving operations toward opened-root/descriptor-based checks.
- The complete PR objective is not resolved by this one commit; cache housekeeping, CLI, portable mode, live scratch tracking, and other stated PR scope must be audited in their own introducing commits.

### Classification

**New feature + architecture integration + security hardening + tests + documentation + CI.**

### Pros

- Separates persistent state from disposable cache.
- Provides desktop folder selection and a persisted preference.
- Uses a volume marker instead of trusting path existence alone.
- Integrates the cache path with thumbnails, updater payloads, upload/encryption scratch, and photo-backup staging.
- Preserves application startup for non-cache functionality when a custom volume is unavailable.
- Adds targeted tests and architecture documentation with the initial implementation.

### Cons / risks / edge cases

- Fail-closed behavior protects the wrong filesystem but makes cache-backed features unavailable when the selected disk is offline.
- Existing caches are not migrated; cache contents may be regenerated and old cache data remains behind.
- Changes take effect after restart because services capture the path at construction.
- Initial marker reads are unbounded (fixed by commit 005).
- Pathname validation and subsequent pathname operations leave race windows around unmounts and path replacement; later commits address these cases.
- The initial preference replacement comment describes a Windows remove-then-rename path, which is not atomic like a Unix rename.

---

## 002 — 27ccaf60446699705075ab26c15f1dc2e9dbfa88

**Message:** fix: address configurable cache location CI findings  
**Git author/date:** Deepesh J — 2026-12-01 01:57:58 UTC  
**Files:** 5 — frontend/e2e/settings-helpers.ts, internal/app/auth_startup_test.go, internal/app/cache_location.go, internal/app/cache_location_test.go, internal/app/updates_test.go.

### Code changes

- Changes the E2E settings helper from a translated accessible-name lookup (menuitem named “Settings…”) to the stable #profile-menu-settings selector.
- Adjusts the auth-startup construction-failure test to create the SQLite path blocker at the actual TDrive/tdrive.db path beneath the data root. It now creates the parent directory first and then creates a directory at the database filename to force the post-lock open failure.
- Refactors the cache-location write-probe handle in validateCacheBaseOnOpenDirectory: uses a separate probeHandle and openErr rather than reassigning the incoming root handle variable. It stats the opened handle and checks it against the directory metadata.
- Updates cache-location tests to compare the TDrive child against the already canonicalized base, avoid an unused returned directory variable, and compare the selected mount point using os.SameFile when its original filesystem is not mounted. The test verifies that the selected base still refers to the intended directory object and that cache resolution fails when its marker is absent.
- Changes the updater unavailable-cache test to use SetCustomCache with a required marker instead of a plain SetCache override, accurately exercising custom-volume semantics.

### Root cause / motivation

The commit message explicitly says it addresses CI findings. The visible changes show three categories of CI/test correction: a locale-sensitive E2E selector, a test fixture that no longer blocks the SQLite file at the real path, and test/implementation adjustments around directory-handle validation and custom-volume behavior.

### Status

**Partially resolved / targeted corrections applied.** The affected selectors and fixtures are updated in this commit. The diff does not prove all CI findings are resolved or that every platform run passes; no tests were executed as part of this documentation audit.

### Classification

**Bug/test fix + E2E robustness improvement + path-validation refactor.**

### Pros

- Removes one locale-sensitive menu selector.
- Makes the auth-startup test exercise the database path actually used by the application.
- Tests custom-cache failure semantics through the correct API.
- Keeps the opened-directory identity check explicit in the cache-path probe.

### Cons / risks / edge cases

- Only the menu selector is stabilized here; the settings dialog and section navigation still use accessible names at this point. Commit 004 replaces those too.
- The diff is narrowly scoped and does not demonstrate complete resolution of all cache-path races.
- CI is referenced by the commit message but its individual failing jobs/results are not included in this commit diff.

---

## 003 — dc4af0a6afc28dcc1bcec1169928de99fd54f672

**Message:** fix: restore cache location test binding  
**Git author/date:** Deepesh J — 2026-12-01 02:05:50 UTC  
**File:** internal/app/cache_location_test.go.

### Code changes

Changes the assignment directory, err = datadir.CacheDir() to a short declaration directory, err := datadir.CacheDir() in the cache-location preference test.

### Root cause / motivation

The preceding test refactor removed or changed the variable binding that the old assignment depended on. The short declaration introduces the local directory and err bindings at that scope while preserving the test's intended cache-directory lookup.

### Status

**Fixed for the shown compile/binding issue.** This is a one-line source-level correction. No broader runtime behavior changes.

### Classification

**Build/test fix.**

### Pros

- Restores valid local variable declaration at the call site.
- Keeps the test focused on loading the cache preference and resolving the cache directory.

### Cons / risks / edge cases

- No product code behavior is changed.
- The commit diff does not itself prove the full test package compiles or passes on every platform.

---

## 004 — 87ea1123c039b96b9ad047884537f8006b069e13

**Message:** test: use stable settings selectors after locale changes  
**Git author/date:** Deepesh J — 2026-12-01 02:07:15 UTC  
**File:** frontend/e2e/settings-helpers.ts.

### Code changes

- Locates the settings dialog through #settings-modal [role="dialog"] instead of a dialog accessible name of “Settings”.
- Keeps the profile-menu action on the stable #profile-menu-settings ID.
- Replaces the section-button accessible-name lookup with a stable nav ID: #settings-nav- followed by the section ID.
- Derives the section ID with a special mapping for “Photo backup” → backup, and otherwise lowercases the supplied section string.

### Root cause / motivation

The commit message states that settings selectors need to remain usable after locale changes. Accessible names are translated, so helpers that locate dialogs/buttons by English labels can fail when the workspace language is changed.

### Status

**Targeted E2E selector issue addressed.** The helper now uses stable DOM IDs for dialog, menu and navigation. Whether all settings sections are correctly covered depends on the caller's section names and matching IDs; the special-case mapping is visible in the diff.

### Classification

**Test reliability improvement.**

### Pros

- Reduces reliance on translated UI strings in browser tests.
- Aligns tests with stable DOM hooks, making locale-switch tests less brittle.

### Cons / risks / edge cases

- The fallback section.toLowerCase() assumes the remaining section names map directly to their DOM ID suffixes.
- “Photo backup” requires an explicit special-case mapping; future labels whose DOM IDs differ from their lowercased display names need similar mapping or a typed ID input.

---

## 005 — 226f08f4db7c0ea02959f9fe4c00d7b5bbcbdf2c

**Message:** fix: bound cache volume marker reads  
**Git author/date:** Deepesh J — 2026-12-01 02:28:00 UTC  
**Files:** 4 — backend/datadir/datadir.go, backend/datadir/datadir_test.go, internal/app/cache_location.go, internal/app/cache_location_test.go.

### Code changes

- Adds CacheVolumeMarkerMaxBytes = 1024 in backend/datadir/datadir.go, with a comment that generated marker tokens are 65 bytes including newline.
- Adds ReadCacheVolumeMarker, which reads the marker through a bounded reader rather than an unbounded io.ReadAll.
- Replaces direct marker-file reads in the datadir and app-level preference loader with the bounded helper. The app loader also rejects a saved marker longer than the configured maximum before further validation.
- Adds a datadir test that writes a marker of max+1 bytes and expects CacheDir to reject it without creating the cache child.
- Adds an app-level test that writes an oversized marker, persists a matching oversized preference, then verifies loading fails and cache resolution remains unavailable.

### Root cause / motivation

The initial commit reads marker contents with os.ReadFile, so a corrupted or replaced marker could cause an unbounded allocation on startup and repeated cache-volume validation. The commit message and code comments directly identify bounding marker reads as the goal.

### Status

**Fixed for the oversized-marker allocation path represented by these code paths.** Reads are capped at 1 KiB and tests cover max+1 input. The patch does not claim a global maximum for every arbitrary file read in TDrive; the bound applies to the cache-volume marker.

### Classification

**Security/resource-exhaustion fix + regression tests.**

### Pros

- Prevents arbitrarily large marker files from being loaded into memory.
- Makes the accepted marker size an explicit shared constant.
- Tests both low-level cache validation and application preference loading.

### Cons / risks / edge cases

- The 1 KiB cap is intentionally much larger than the generated token; a different marker format must update the constant and tests deliberately.
- The test covers an oversized marker one byte beyond the limit; other malformed marker variants remain the responsibility of the surrounding validation tests.

---

## 006 — faebb02a76fdf8c206b085a713972d94caf9189f

**Message:** style: format cache location test imports  
**Git author/date:** Deepesh J — 2026-12-01 02:29:46 UTC  
**File:** internal/app/cache_location_test.go.

### Code changes

Moves the strings import after runtime in the standard-library import block. No executable statements, tests, API, or behavior change.

### Root cause / motivation

The message identifies an import-formatting cleanup, most likely to align the file with Go's import formatting conventions after commit 005 added strings usage to the test.

### Status

**Formatting-only change completed.** No functional issue is fixed or introduced by the diff.

### Classification

**Style / formatting.**

### Pros

- Keeps imports in conventional gofmt order.
- Removes avoidable formatting noise from subsequent diffs.

### Cons / risks / edge cases

- No runtime or test coverage effect.
- Does not itself demonstrate that gofmt was run or that tests passed.

---

## 007 — 6085763c28ac03245e737edcce2d661b84bca886

**Message:** fix: preserve mount-point files during upload cleanup  
**Git author/date:** Deepesh J — 2026-12-01 02:37:55 UTC  
**Files:** 2 — backend/services/file/service.go, backend/services/file/service_cache_location_test.go.

### Code changes

- Replaces the inline close-and-os.Remove(tmp.Name()) cleanup used after upload encryption/seek failures and partial-upload staging failures with a shared discardStagedTemp helper.
- The helper obtains metadata from the open file descriptor, closes the file, validates the selected cache volume, checks the current pathname with Lstat, requires a regular file, and requires os.SameFile(openedInfo, currentInfo) before unlinking.
- If descriptor inspection/close fails, volume validation fails, the path is missing, the path is non-regular, or it no longer names the opened inode, cleanup stops rather than deleting by a potentially stale path.
- Adds a test that changes the marker after creating a staged temp and verifies the file remains; adds a valid-cache test verifying ordinary cleanup still removes the temp.

### Root cause / motivation

The commit message explicitly identifies preserving mount-point files. After a removable cache volume disappears, the same pathname can resolve to an unrelated file in the underlying mount-point directory. Unconditional os.Remove(tmp.Name()) after an upload error could delete that unrelated file.

### Status

**Partially resolved.** The upload service now validates volume identity and opened-file identity before its cleanup deletion. The helper remains local to the file service in this commit and uses pathname deletion after checks; commit 008 centralizes the operation in datadir.RemoveCacheTemp, and later commits in the PR further harden path operations.

### Classification

**Bug fix + filesystem-safety hardening + regression tests.**

### Pros

- Avoids deleting a replacement file after volume identity changes.
- Uses SameFile to ensure the pathname still identifies the original opened file.
- Adds tests for both normal cleanup and preservation after simulated volume loss.

### Cons / risks / edge cases

- The helper intentionally leaves a staged file behind when validation is inconclusive; this favors data safety over cleanup completeness.
- Errors are not surfaced to the caller by the discardStagedTemp helper; callers retain their original operation error and cleanup is best-effort.
- The validation and Lstat/remove sequence is still pathname-based and has a residual race window that later work needs to address.

---

## 008 — b5d2abf4a18ef42d40feff79ffad7e965372a2fc

**Message:** fix: centralize safe cache temp cleanup  
**Git author/date:** Deepesh J — 2026-12-01 02:39:43 UTC  
**Files:** 4 — backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/encryption/service.go, backend/services/file/service.go.

### Code changes

- Adds exported datadir.RemoveCacheTemp(file *os.File) error.
- The function handles nil, records the opened file's metadata, closes it, validates the custom volume, checks the pathname with Lstat, accepts a missing path as already cleaned, rejects non-regular replacements, compares the path with the original descriptor via os.SameFile, and only then removes the path.
- Returns contextual errors for stat, close, volume validation, path inspection, identity mismatch, and removal failures.
- Changes encryption-service failure cleanup from duplicated close/remove sequences to datadir.RemoveCacheTemp.
- Changes the upload-service discardStagedTemp wrapper to delegate to the centralized datadir helper.
- Adds tests for successful cleanup on a valid cache and preservation/error on a changed custom-volume marker.

### Root cause / motivation

Commit 007 implemented mount-aware temporary-file cleanup locally in the file service. Encryption has the same scratch-file lifecycle and could still perform unconditional pathname deletion. This commit moves the safety rule into the shared datadir package so both upload and encryption paths use one implementation.

### Status

**Shared cleanup primitive implemented for the shown call sites.** The caller integrations are present. The service call sites deliberately ignore the cleanup error (_ = datadir.RemoveCacheTemp(tmp)), so a stale temp can remain when cleanup refuses; that is consistent with the fail-safe goal but means cleanup failure is not independently reported by these call sites.

### Classification

**Bug fix + refactor/API addition + regression tests.**

### Pros

- Eliminates duplicated and divergent cleanup logic in two services.
- Preserves the descriptor/path identity check and volume validation in one reusable function.
- Exposes cleanup failures to direct callers through an error return.
- Tests normal removal and fail-closed preservation.

### Cons / risks / edge cases

- The implementation still performs a path-based Lstat followed by os.Remove(name); a rename/swap race between those operations is not eliminated solely by SameFile. Later commits must be checked for opened-root-relative removal.
- Current encryption and file-service call sites discard the returned cleanup error, so telemetry/diagnostic visibility is limited there.
- Leaving the temp file in place after volume mismatch is intentional but can cause orphaned storage until the selected volume is restored and cleanup can safely retry.

---

## Checkpoint after commit 008

- **Diffs reviewed:** 8 / 522.
- **Last audited SHA:** b5d2abf4a18ef42d40feff79ffad7e965372a2fc.
- **Next commit SHA:** b35ab1821d8f6c972764efa7d230947bd56ba652 — fix: guard cache scratch cleanup across services.
- **CI execution:** not run by this documentation task. PR comments report a final 12/12 run on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 9–522 remain unaudited.


---

## 009 — b35ab1821d8f6c972764efa7d230947bd56ba652

**Message:** fix: guard cache scratch cleanup across services  
**Git author/date:** Deepesh J — 2026-12-01 02:41:13 UTC  
**Files:** 3 — backend/mountdav/put_body_buffer.go, backend/services/file/rendition_prepare.go, backend/services/file/upload.go.

### Code changes

- In backend/mountdav/put_body_buffer.go, replaces duplicated close + absolute-path removal logic with datadir.RemoveCacheTemp for failures while buffering an unknown-length WebDAV PUT and when rewinding the temp file fails. The shared close/remove helper also delegates to the same datadir function.
- In backend/services/file/rendition_prepare.go, replaces deferred direct close and os.Remove of the stored temporary rendition source with datadir.RemoveCacheTemp.
- In backend/services/file/upload.go, replaces direct close/remove cleanup for the encrypted source temp and multipart staged part cleanup with the shared helper.
- These call sites now use the selected-volume and file-identity checks introduced in commit 008 rather than bypassing them with ordinary pathname deletion.

### Root cause / motivation

The shared safe cleanup primitive had been introduced for encryption and the original upload-service paths, but other scratch-file owners still performed unconditional path-based deletion. The commit message and changed call sites establish the goal: apply the same mount-aware cleanup policy across remaining temporary-file lifecycles.

### Status

**Fixed for the cleanup call sites shown in this commit.** The three affected areas now delegate to RemoveCacheTemp. Callers ignore the returned cleanup error, so a file may intentionally remain when volume/path identity cannot be proven. Other scratch-file owners not included in this diff must be found and audited in later commits.

### Classification

**Bug fix + consistency refactor + filesystem-safety hardening.**

### Pros

- Extends the common safe cleanup behavior to WebDAV PUT buffering, rendition preparation, normal upload and multipart upload.
- Removes duplicated close/remove logic and reduces the chance that a future caller uses unsafe pathname cleanup.
- Keeps the “do not delete after a mount change” policy in a single package.

### Cons / risks / edge cases

- Cleanup errors are discarded at these call sites; the original operation error is preserved, but secondary cleanup failures are not necessarily visible to diagnostics.
- A refused cleanup may leave temporary data behind until a later safe orphan-cleanup pass.
- The commit only changes three identified areas; it does not prove every scratch-file producer in the repository uses the helper.

---

## 010 — 41b6077b3b12453bd1a57845fafbceb8f7d4cf01

**Message:** test: protect replaced cache temp paths  
**Git author/date:** Deepesh J — 2026-12-01 02:50:55 UTC  
**Files:** 2 — backend/datadir/datadir_test.go and docs/architecture/cache-storage.md.

### Code changes

- Adds TestRemoveCacheTempDoesNotRemoveReplacedPath.
- The test creates a cache temp file and writes original content, removes the pathname while the original file handle remains open, then creates an unrelated replacement file at the same path.
- It calls RemoveCacheTemp and requires an error rather than accepting cleanup.
- It then reads the replacement path and verifies the replacement contents remain intact.
- The test skips Windows because the test's open-file replacement operation is not supported there.
- Updates the cache-storage architecture document to state that upload, multipart staging, rendition preparation and unknown-length WebDAV PUT buffering share RemoveCacheTemp, and that abandoned files can be retried by startup cleanup.

### Root cause / motivation

The test targets the stale-path hazard in RemoveCacheTemp: the original file descriptor can remain open after its pathname is removed and replaced. A cleanup routine must not unlink the new file merely because it occupies the original name.

### Status

**Regression scenario covered by a test on supported non-Windows platforms.** This commit adds a test; it does not change the implementation. The test does not run in this documentation session.

### Classification

**Regression test + documentation.**

### Pros

- Exercises a concrete replacement-file case rather than only a changed-volume marker.
- Verifies both the expected error and preservation of replacement contents.
- Makes the cleanup ownership model explicit in architecture documentation.

### Cons / risks / edge cases

- The test is skipped on Windows, so this exact pathname-replacement behavior has no coverage there in this commit.
- A test passing would prove the targeted scenario only; it would not prove all race windows are eliminated.
- No implementation changes are included.

---

## 011 — 92f4897f75306a410427b245caeefe8f688b67db

**Message:** fix: pin cache temp removal to its parent [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 02:53:08 UTC  
**File:** backend/datadir/datadir.go.

### Code changes

- Changes RemoveCacheTemp so it opens the temporary file's parent directory with os.OpenRoot before validating the cache volume.
- Uses the opened root's Lstat with only the basename to inspect the current entry, rather than Lstat on the full absolute path.
- Retains the regular-file and os.SameFile checks against the opened file metadata.
- Revalidates the selected cache volume before deletion.
- Uses root.Remove on the basename instead of os.Remove on the original absolute path. The root handle pins the directory object so a later mount-point path change does not redirect the deletion to a different filesystem.

### Root cause / motivation

Commit 008 centralized cleanup and compared the path inode against the original open file, but it still used an absolute path for the final removal. The path could be resolved against a different directory if the selected mount disappeared or the path was swapped between validation and deletion. This commit pins the parent directory and makes the unlink relative to that opened directory object.

### Status

**Path-resolution race materially reduced for RemoveCacheTemp.** The final deletion is now relative to the parent directory handle that was opened before the final validation. This is a focused fix for the centralized helper; other cache cleanup routines must be audited independently.

### Classification

**Filesystem race-condition fix + descriptor-rooted hardening.**

### Pros

- Avoids re-resolving the full absolute pathname for the final unlink.
- Keeps inode identity comparison and volume validation.
- Limits the impact of mount-point replacement between path validation and removal.

### Cons / risks / edge cases

- The change does not itself convert every filesystem operation in TDrive to opened-root-relative access.
- If opening the parent directory fails, cleanup fails safely and the temp can remain.
- The helper still depends on the caller passing a temporary file whose parent is the intended cache/staging directory; broader parent ownership constraints are validated elsewhere.

---

## 012 — f458bfc7e9d523e5a41dbc2f64943b1d9671f069

**Message:** fix: pin startup cache cleanup to its root [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 02:54:20 UTC  
**Files:** 2 — backend/datadir/datadir.go and docs/architecture/cache-storage.md.

### Code changes

- Changes CleanupCacheTemps to validate the custom cache volume before opening the directory.
- Opens the cache directory using os.OpenRoot and compares the opened root's metadata to os.Lstat of the configured path using os.SameFile.
- Validates the volume again after opening the root.
- Reads entries through a directory handle opened from the root, rather than os.ReadDir on the absolute cache path.
- For each owned temp entry, checks the directory-entry metadata against root.Lstat of the same name. Missing or replaced entries are skipped.
- Revalidates the custom volume before each deletion and removes the name with root.Remove, keeping the deletion relative to the pinned cache root.
- Updates architecture documentation to describe descriptor-pinned startup orphan cleanup and the possibility that unsafe-to-remove files remain for a later pass.

### Root cause / motivation

Startup orphan cleanup previously enumerated and deleted cache temp files by absolute pathname. On removable storage, a mount can disappear between enumeration and removal, making the same path resolve into an underlying mount-point directory. The change applies the opened-root strategy to startup cleanup as well as per-file cleanup.

### Status

**Startup temp cleanup is hardened in the shown implementation.** Entries are checked against the opened root and removed relative to that root after repeated volume validation. Entries whose identity cannot be confirmed are left in place. No new test is included in this commit diff, so direct regression-test coverage for each race branch is not established by this commit alone.

### Classification

**Bug fix + filesystem-safety hardening + architecture documentation.**

### Pros

- Avoids using a newly resolved absolute path for each startup deletion.
- Verifies the opened root matches the selected cache directory path.
- Verifies each entry still matches the originally enumerated entry.
- Stops if selected-volume validation fails and leaves ambiguous files alone.

### Cons / risks / edge cases

- A volume-validation failure aborts the cleanup pass, potentially leaving later owned temp files for a future startup.
- Entry metadata errors and replaced entries are skipped, trading cleanup completeness for safety.
- This patch changes startup orphan cleanup but does not yet establish that all other cache consumers use descriptor-relative operations.

---

## 013 — 3dbe5e11961236bb3eecef38c22094b22c78cdc5

**Message:** fix: pin updater pruning to its cache root [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 02:55:35 UTC  
**File:** backend/updater/cache.go.

### Code changes

- Adds openValidatedCacheRoot, which validates the selected cache volume, opens the update cache directory as an os.Root, compares the root handle with the current path using os.SameFile, and validates the volume again.
- Adds cacheEntries, which reads the directory through a file opened relative to the root handle.
- Adds removeCacheEntry, which checks the enumerated entry against root.Lstat, validates the selected cache volume, and removes the entry with root.Remove.
- Changes pruneCacheWithValidator and pruneCacheExceptWithValidator to use the opened root and root-relative removal rather than os.ReadDir plus os.Remove on absolute paths.
- The non-validator/default cache path continues to use the same helper with a nil validator, preserving normal updater cache behavior.

### Root cause / motivation

Updater pruning removes obsolete or partial release payloads. With a removable configured cache, path-based pruning could target the underlying mount-point filesystem if the volume disappeared after a path check. The commit moves updater pruning to a pinned directory root and identity-checked entries.

### Status

**Updater pruning gains descriptor-rooted deletion, but stop-on-volume-loss behavior was not complete in this commit.** The helper returns no signal when its validator fails, so the caller's loop does not have an explicit way to stop immediately. Commit 014 changes the helper contract and caller loops to stop on validation failure.

### Classification

**Bug fix + filesystem-safety hardening + refactor.**

### Pros

- Pins the updater cache directory and performs deletion relative to it.
- Validates the directory path against the opened root's identity.
- Checks enumerated entry identity before attempting deletion.
- Preserves default-cache behavior when there is no custom validator.

### Cons / risks / edge cases

- The first version of removeCacheEntry returns no status; when volume validation fails, pruning silently skips that entry but the outer loop continues.
- Errors from root.Remove are ignored by the helper in this version.
- The implementation hardens pruning, not updater download writes or all updater file reads; those are separate code paths.

---

## 014 — 15017a435c1d69ca1f7751253cf3394026a52552

**Message:** fix: stop updater pruning when cache volume changes  
**Git author/date:** Deepesh J — 2026-12-01 02:56:13 UTC  
**Files:** 3 — backend/updater/cache.go, backend/updater/cache_test.go, docs/architecture/cache-storage.md.

### Code changes

- Changes removeCacheEntry to return a boolean. It returns true when the selected-volume validator fails, giving the caller an explicit stop signal.
- It returns false when the entry cannot be inspected or is not the same inode; those cases skip that entry without representing a volume-wide stop.
- Both pruneCacheWithValidator and pruneCacheExceptWithValidator now stop iterating when removeCacheEntry reports the validator failure.
- Adjusts TestPruneCacheRevalidatesBeforeEachDeletion so simulated volume loss occurs on the third validator call rather than the second, and asserts that old payloads and partial files are not deleted once the selected volume becomes unavailable.
- Updates architecture documentation to describe updater pruning as root-relative and guarded by volume and entry identity checks.

### Root cause / motivation

Commit 013 introduced rooted updater pruning but did not propagate a volume-validation failure to the outer loop. This commit closes that control-flow gap so the operation stops as soon as the validator detects volume loss rather than continuing to inspect later entries.

### Status

**Control-flow gap addressed in the two pruning loops shown.** A focused regression test now exercises a volume change during the pass and checks that the later cleanup does not remove protected files. The test was inspected but not executed during this documentation audit.

### Classification

**Bug fix + regression test + documentation.**

### Pros

- Propagates cache-volume failure from the low-level helper to the outer pruning loop.
- Distinguishes a validation failure (stop the pass) from a single entry inspection/identity failure (skip that entry).
- Extends the test to assert preservation after the simulated volume loss.

### Cons / risks / edge cases

- The boolean's meaning is “stop because the validator failed,” not “the removal succeeded”; maintainers must preserve this distinction.
- root.Remove errors remain ignored by this helper, so failed deletion does not stop pruning.
- The test verifies selected files are not deleted after the simulated loss but does not itself validate every possible filesystem race.

---

## 015 — 1586492491aa8115fe7780e7cf19719fca31513e

**Message:** fix: import datadir for upload temp cleanup  
**Git author/date:** Deepesh J — 2026-12-01 02:57:01 UTC  
**File:** backend/services/file/upload.go.

### Code changes

Adds the TDrive/backend/datadir import to upload.go. No executable statements are changed in this commit.

### Root cause / motivation

Commit 009 changed upload.go to call datadir.RemoveCacheTemp but the package import was not added in the same patch. This commit supplies the missing import needed for that new reference to compile.

### Status

**Fixed for the missing import in the affected file.** This is a build correction, not a change to upload semantics.

### Classification

**Build fix / import correction.**

### Pros

- Completes the dependency declaration required by commit 009.
- Keeps the upload cleanup call sites on the shared safe-temp-removal API.

### Cons / risks / edge cases

- No behavioral code or tests are changed.
- The commit diff alone does not establish that the full repository builds across all supported platforms.

---

## 016 — 9959e85aa2b5d1275f164c26dcdebbdaad9111d7

**Message:** fix: pin photo backup staging cleanup to cache root [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:00:13 UTC  
**Files:** 3 — docs/architecture/cache-storage.md, internal/app/photo_backup_staging.go, internal/app/photo_backup_test.go.

### Code changes

- Adds a named staging-root constant and a bounded number of attempts for creating per-resource stage directories.
- Adds openPhotoBackupCacheRoot, which opens the TDrive cache directory with os.OpenRoot, compares its identity with the path using os.SameFile, and revalidates the custom volume.
- Adds openPhotoBackupStagingRoot, which opens the photo-backup staging child relative to the cache root, verifies that it is a real directory and that the open root matches its directory entry, then revalidates the volume.
- Changes ensurePhotoBackupCacheRoot to use root-relative Lstat and Mkdir and to verify that the resulting staging root remains the same directory object.
- Replaces path-based recursive cleanup with opened-root-relative RemoveAll after checking that the target path is a direct owned child, is a real directory, and still matches the opened directory entry.
- Changes root cleanup to remove the owned photo-backup staging directory through the pinned cache root.
- Adds createPhotoBackupStageDirectory, which uses a random hexadecimal directory name and a bounded retry count to create the directory through the opened staging root.
- Changes stagePhotoBackupFile to open the staging root, create the private resource directory through that root, and open the output file relative to the root. The returned cleanup callback uses the hardened cleanup helper.
- Adds TestRemovePhotoBackupCacheRootPreservesDataWhenVolumeUnavailable, which changes the marker and verifies cleanup refuses to remove the staging payload.
- Updates cache-storage architecture documentation to state that photo-backup staging creation and removal are relative to opened cache-root handles.

### Root cause / motivation

The earlier photo-backup staging implementation had volume validation around pathname-based directory creation and recursive removal. That left a risk that a selected volume could disappear or a path could be replaced between validation and a later absolute-path operation. The commit message explicitly targets pinning photo-backup staging cleanup to the cache root.

### Status

**Substantial descriptor-rooted hardening applied to photo-backup staging and cleanup.** Directory creation, output-file open and recursive deletion are now relative to opened roots in the changed code. A test covers preservation when the marker no longer matches. The implementation still has to be evaluated alongside later changes to the same file; this entry does not claim that all photo-backup races are solved permanently.

### Classification

**Filesystem-safety bug fix + refactor + regression test + architecture documentation.**

### Pros

- Removes the principal reliance on absolute-path RemoveAll for photo-backup cache cleanup.
- Pins staging and cache directory operations to opened roots and checks directory identity.
- Uses random directory names with bounded collision retries.
- Preserves staging data when selected-volume validation fails.
- Adds focused test coverage for volume-loss cleanup behavior.

### Cons / risks / edge cases

- If volume validation fails, cleanup is intentionally refused and scratch data can remain.
- The per-resource directory creation can fail after the bounded attempts; this is safer than falling back to a predictable or shared path.
- The path-to-open-root identity checks and volume validation are still interleaved with other operations; later commits must be examined for additional race closure.
- The regression test exercises marker mismatch; it does not demonstrate every replacement/symlink/race condition.

---

## Checkpoint after commit 016

- **Diffs reviewed:** 16 / 522.
- **Last audited SHA:** 9959e85aa2b5d1275f164c26dcdebbdaad9111d7.
- **Next commit SHA:** 9c9b2297e457fe2387b664391777aa59d8e76410 — fix: verify photo backup staging after writes.
- **CI execution:** not run by this documentation task. PR comments report a final 12/12 run on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 17–522 remain unaudited.


## 017 — 9c9b2297e457fe2387b664391777aa59d8e76410

**Message:** fix: verify photo backup staging after writes [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:00:46 UTC  
**File:** internal/app/photo_backup_staging.go.

### Code changes

- Makes removePhotoBackupCachePath treat a missing staging root (os.ErrNotExist from opening it) as an already-cleaned result. This makes cleanup tolerant of a resource directory whose parent has already disappeared.
- Removes an extra selected-volume validation immediately before opening the output file. The output is opened relative to the already pinned staging root, so the descriptor-rooted open and root identity checks are the central path-safety boundary.
- Captures output file metadata with output.Stat before closing it.
- Includes outputStatErr in the joined staging error set, alongside copy, close and source-stat errors.
- After the copy and close succeed, validates the custom cache volume again, Lstats the final destination, requires a regular file, and confirms os.SameFile against the open output file metadata.
- On volume or file-identity failure, it invokes the safe cleanup callback and returns a contextual error rather than handing an unverified path to the caller.

### Root cause / motivation

The previous photo-backup commit rooted the output open and cleanup operations but did not verify the staged file's identity after the copy was complete. A path could still be replaced before the staged file is returned for later use. The commit message identifies post-write verification as the objective.

### Status

**Post-write identity check added for the shown staging operation.** A successful return now requires a regular destination file that matches the file descriptor used for writing and, for a custom cache, a still-valid selected volume. Missing staging roots are treated as already removed during cleanup.

### Classification

**Bug fix + filesystem-safety hardening.**

### Pros

- Verifies the final file after all writes rather than relying only on the initial open.
- Detects a replaced or non-regular staged destination before publication to the caller.
- Joins output-stat errors into the reported failure.
- Makes cleanup idempotent when the staging root has already disappeared.

### Cons / risks / edge cases

- The diff does not add a new test in this commit; follow-up commit 018 adds explicit absent-root idempotency coverage.
- Cleanup can be refused after volume loss, intentionally leaving an orphan instead of risking deletion on a different filesystem.
- This is a targeted staging check; later diffs must be checked for how the staged file is consumed and published.

---

## 018 — 1160d0650507a63ee956e7b10d5bc8a09dba0597

**Message:** test: keep photo backup cleanup idempotent [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:02:37 UTC  
**File:** internal/app/photo_backup_test.go.

### Code changes

Adds TestRemovePhotoBackupCacheCleanupIsIdempotentWithoutStagingRoot. The test resolves the cache directory without creating the photo-backup staging child, then calls both resource-path cleanup and staging-root cleanup for paths that do not exist. Both helpers must return no error.

### Root cause / motivation

Commit 017 changed cleanup so a missing staging root is treated as already removed. This test locks down that behavior and ensures repeated or late cleanup callbacks do not turn an already-absent cache subtree into an error.

### Status

**Test coverage added for the absent-root/idempotent-cleanup case.** This is a test-only commit; it does not change runtime behavior.

### Classification

**Regression test.**

### Pros

- Protects cleanup callbacks from failing when initialization, a previous cleanup, or another lifecycle event has already removed the staging root.
- Exercises both resource staging cleanup and whole-root cleanup with no existing staging directory.

### Cons / risks / edge cases

- The test covers absence, not races where the root is replaced between validation and removal.
- The test was inspected but not run during this documentation audit.

---

## 019 — 6eab7698670c09e0fa3ab15e4963b386e0025350

**Message:** test: verify photo backup staging cleanup  
**Git author/date:** Deepesh J — 2026-12-01 03:03:33 UTC  
**File:** internal/app/photo_backup_test.go.

### Code changes

- Changes the staged-file test from a simple deferred cleanup call to t.Cleanup(cleanup), ensuring cleanup remains registered even if the test exits early.
- Captures the temporary resource staging directory before cleanup.
- Calls cleanup explicitly after verifying the staged snapshot contents.
- Asserts the staging directory no longer exists after cleanup.

### Root cause / motivation

The test previously verified that the staged file contained the expected snapshot but did not explicitly assert that the per-resource directory was removed. The commit adds a direct assertion for cleanup effectiveness.

### Status

**Test coverage strengthened.** It proves the test expects the staging directory to be removed after the cleanup callback. Since cleanup is also registered through t.Cleanup, the callback may be invoked again when the test ends; this indirectly exercises repeated cleanup for the successful case.

### Classification

**Test improvement / cleanup regression test.**

### Pros

- Tests resource-directory deletion, not only staged-file content.
- Uses t.Cleanup so the fixture is cleaned even if an assertion fails before the explicit cleanup point.
- Explicitly checks the post-cleanup filesystem state.

### Cons / risks / edge cases

- This tests the happy-path cleanup after a successful stage, not preservation after a volume change; that is covered by separate tests.
- No production code is modified.

---

## 020 — 707f1d050639dfe98c31205cecce024543e31edb

**Message:** fix: pin thumbnail cache cleanup to opened roots [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:05:29 UTC  
**Files:** 2 — backend/thumbnail/cache.go and backend/thumbnail/cache_test.go.

### Code changes

- Adds Cache.openPinnedRoot, which checks the configured cache path, opens it with os.OpenRoot, compares opened-root metadata against the current path with os.SameFile, and revalidates the custom volume before returning the root.
- Adds removeRelativeFile. Production deletion now checks that the absolute path names a regular file, opens the cache root, confirms that the relative entry is the same file, validates the cache again, then calls root.Remove. The replaceable removeFile hook is retained as a test-only failure injector.
- Adds removeEmptyDirectory, which rejects unsafe relative names, checks directory metadata and identity against the opened root, and removes empty shard directories relative to that root.
- Changes removeIfAvailable to compare the path entry with the root-relative entry and remove it using root.Remove instead of os.Remove on the absolute path.
- Changes Cache.Clear to use a new removeCacheRoot helper instead of os.RemoveAll(c.dir). removeCacheRoot opens the cache parent, verifies its identity, checks the cache child and selected-volume validity, then calls root.RemoveAll on the child name.
- Changes LRU eviction/startup index trimming to resolve the relative entry and use removeRelativeFile.
- Changes removeLocked to use the new relative-file helper and relative empty-directory cleanup for shard parents.
- Adds tests that simulate replacing a thumbnail cache directory path during orphan removal and Clear. The tests ensure files created at the replacement path are not deleted by operations pinned to the previously opened directory. Both race tests skip Windows.

### Root cause / motivation

Thumbnail cache cleanup, LRU eviction, and Clear still had path-based destructive operations even though the other cache consumers were being converted to opened-root operations. The commit message explicitly targets pinning thumbnail cleanup to opened roots.

### Status

**Root-relative cleanup and Clear implemented in the shown code paths.** The cache now pins the root for destructive operations and compares entry identity before removal. Two regression tests exercise directory replacement during orphan cleanup and Clear.

### Classification

**Filesystem-safety bug fix + refactor + regression tests.**

### Pros

- Reduces the risk that thumbnail eviction or Clear deletes data in a replacement mount-point directory.
- Applies the opened-root approach to file deletion, empty shard-directory removal and whole-cache removal.
- Preserves the test-only removal failure hook without keeping absolute-path deletion as the production default.
- Adds targeted tests for two path-replacement scenarios.

### Cons / risks / edge cases

- The new race tests skip Windows due to platform-specific directory rename behavior.
- Some cleanup operations intentionally ignore removal failures; stale cache entries may remain and affect actual disk usage.
- The change secures destructive operations in this cache package; all reads, writes, index rebuild paths and interactions with a changing volume still require review in later commits.
- Clear resets in-memory index/accounting after the removal helper returns; the exact behavior on an error must be evaluated from the surrounding method and subsequent fixes.

---

## 021 — a7bbad66ed0754b2e2a46e57afcf557fd687a6cc

**Message:** fix: add thumbnail cleanup imports [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:05:53 UTC  
**Files:** 2 — backend/thumbnail/cache.go and backend/thumbnail/cache_test.go.

### Code changes

Adds fmt to the thumbnail cache package imports and runtime to the thumbnail cache test imports. No executable statements are changed.

### Root cause / motivation

Commit 020 introduced fmt.Errorf calls in cache.go and runtime.GOOS checks in tests, but those imports were not included in the same change. This commit supplies the missing imports needed by the new implementation and regression tests.

### Status

**Fixed for the missing import declarations.** This commit makes no behavioral change by itself.

### Classification

**Build fix / import correction.**

### Pros

- Completes the imports required by the previous rooted-cleanup implementation and tests.
- Keeps the implementation and regression tests buildable at the source level.

### Cons / risks / edge cases

- No tests or product behavior are changed.
- The commit diff does not establish that the package or repository compiles on all platforms.

---

## 022 — 789a46f8dee0ee55b0850781c7b07a1b0d966599

**Message:** docs: record rooted thumbnail cache cleanup [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:06:48 UTC  
**File:** docs/architecture/cache-storage.md.

### Code changes

Updates the architecture description to state that thumbnail cache eviction, crash-temp cleanup and Clear remove entries relative to opened directory roots after checking path and file identity. It explains that this prevents a late path resolution from redirecting destructive operations to the underlying mount-point directory after an unmount.

### Root cause / motivation

Commit 020 introduced root-relative thumbnail cache cleanup. This documentation-only commit updates the architecture record so the described behavior matches the implementation.

### Status

**Documentation updated.** No code or tests change.

### Classification

**Documentation / architecture record.**

### Pros

- Captures the security rationale and scope of rooted thumbnail cleanup.
- Makes the cache-storage documentation more specific about eviction, crash-temp cleanup and Clear.

### Cons / risks / edge cases

- Documentation does not independently prove the implementation works; the source and tests remain the evidence.
- A docs-only commit does not change or repair runtime behavior.

---

## 023 — bede60a20e511e0428647d1029ed88f3c78b57a7

**Message:** test: cover rooted thumbnail LRU eviction  
**Git author/date:** Deepesh J — 2026-12-01 03:07:28 UTC  
**File:** backend/thumbnail/cache_test.go.

### Code changes

Adds TestCacheEvictionPinsRootAgainstPathReplacement. The test stores an entry, then injects a directory replacement during the validator call sequence: the original thumbnail directory is renamed away, a new directory is created at the old path, and an unrelated replacement file is written at the matching cache-entry path. It invokes removeLocked and verifies that the operation reports removal from the originally opened cache root while the replacement file at the re-created path remains unchanged. The test skips Windows because the directory rename scenario is not supported there.

### Root cause / motivation

Commit 020 added rooted deletion for thumbnail eviction and tests for orphan cleanup and Clear. This commit adds a specific regression test for the LRU/removeLocked path, which is a separate destructive operation.

### Status

**Test coverage added for the LRU eviction path.** The production code is unchanged. The test's expected behavior is that deletion remains anchored to the original opened cache directory and does not touch the replacement at the original pathname.

### Classification

**Regression test.**

### Pros

- Exercises the actual removeLocked path used by eviction rather than only the direct cleanup helper.
- Simulates a replaced cache directory and asserts preservation of unrelated replacement data.
- Complements the earlier tests for orphan cleanup and Clear.

### Cons / risks / edge cases

- Test skips Windows.
- Does not cover every possible symlink, mount, or concurrent write sequence.
- The test was inspected but not run during this documentation audit.

---

## 024 — c718b5335d9c36b68f58ad2d8a781e90e220ed42

**Message:** fix: pin updater partial downloads to cache root [skip ci]  
**Git author/date:** Deepesh J — 2026-12-01 03:09:45 UTC  
**Files:** 3 — backend/updater/download.go, backend/updater/download_test.go, docs/architecture/cache-storage.md.

### Code changes

- Adds openDownloadPartRooted, which opens the updater cache directory through openValidatedCacheRoot and retains the returned os.Root for the complete download operation.
- Creates the partial file with root.OpenFile using O_CREATE, O_EXCL and mode 0600. It checks the open descriptor and root-relative path metadata, requiring regular-file types and os.SameFile identity, and validates the selected volume again after opening.
- When a stale partial file already exists, it inspects it relative to the root, requires a regular file, rechecks identity and volume validity, then removes it with root.Remove before retrying exclusive creation.
- Keeps openDownloadPart as a compatibility wrapper that calls the rooted helper and closes the root before returning the file descriptor. The main download implementation uses openDownloadPartRooted and retains the root for the transfer.
- Changes downloadFileWithLimitsAndValidator to keep the root open, check that the opened partial file is regular, and perform error cleanup relative to the same root. Cleanup verifies the current root-relative name still identifies the originally opened file and validates the volume before removal.
- Changes final publication from path-based os.Rename to root.Rename using the partial-file basename and destination basename, keeping rename inside the opened cache root.
- Adds TestOpenDownloadPartPinsParentAgainstPathReplacement. It simulates the update parent directory being renamed and replaced during validation, writes through the rooted descriptor, and verifies that the replacement file at the original path remains unchanged while the payload is written under the originally opened directory.
- Updates cache-storage documentation to describe rooted partial-file creation, stale-part removal, error cleanup and final publication.

### Root cause / motivation

Updater pruning had been moved to an opened root, but partial download creation, cleanup and publication still performed operations by absolute pathname. A mount-point path could be replaced during a long-running download, so a later write, delete or rename might target a different filesystem. The commit message explicitly extends the pinned-root design to partial downloads.

### Status

**Descriptor-rooted partial download lifecycle implemented in the main download path.** Creation, error cleanup and final rename now use the same opened cache root, with identity and volume checks around destructive operations. A path-replacement regression test is added.

### Classification

**Filesystem-safety bug fix + refactor + regression test + architecture documentation.**

### Pros

- Keeps the selected update-cache directory pinned across a long-running transfer.
- Uses exclusive creation and owner-only mode for the partial file.
- Avoids re-resolving the partial-file absolute path for cleanup and publication.
- Verifies file identity before deleting the partial file after an error.
- Adds a test simulating the cache parent being replaced during creation.

### Cons / risks / edge cases

- The new regression test skips Windows.
- openDownloadPart remains as a wrapper that closes the root immediately; callers requiring the parent to remain pinned must use openDownloadPartRooted, as the main download path now does.
- The helper assumes the destination is in the same cache directory as the part file; this is consistent with part being dest plus the partial suffix in the shown call path, but callers must preserve that assumption.
- This is partial-download lifecycle hardening; cached-payload verification, install operations, and other updater filesystem behavior require separate audit.
- The test was inspected but not executed during this documentation audit.

---

## Checkpoint after commit 024

- **Diffs reviewed:** 24 / 522.
- **Last audited SHA:** c718b5335d9c36b68f58ad2d8a781e90e220ed42.
- **Next commit SHA:** 798c7c9c3c9be1b330b27fd6

- **CI execution:** not run by this documentation task. PR comments report a final 12/12 run on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 25–522 remain unaudited.


---

## 025 — 798c3f8d2c4f7bb4b6af7e2d119e336f47ad5fd6

**Message:** fix: import filepath for rooted updater downloads [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:11:10 UTC  
**File:** backend/updater/download.go.

### Code changes
Adds the standard-library path/filepath import. The preceding rooted-download implementation uses filepath operations for cache-root-relative names, basenames and/or joining.

### Root cause / motivation
The preceding change introduced filepath references without adding the import. This commit supplies the missing dependency.

### Status
**Build correction applied for the missing import.** No behavior or tests are changed.

### Classification
**Build fix / import-only correction.**

### Pros
- Completes the import list needed by the rooted updater download helper.
- Keeps the implementation on the platform-aware filepath API.

### Cons / risks / edge cases
- No runtime logic is changed.
- The commit message's [skip ci] means this commit itself does not provide CI verification.
- The diff does not prove the earlier rooted-download implementation builds or passes tests.

---

## 026 — e234da523ea615e346d0610e6bdca0e850f7398b

**Message:** test: preserve replacement updater partial after unmount [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:11:52 UTC  
**File:** backend/updater/download_test.go.

### Code changes
Adds TestDownloadFileLeavesReplacementWhenVolumeDisappearsAfterOpen. The test starts an HTTP server that streams an update payload in two chunks and blocks before sending the second chunk. During the progress callback, it renames the directory holding the open updater cache root, creates a replacement directory at the original pathname, places unrelated partial-file content at the expected .part path, and marks the selected volume as unavailable.

The test then releases the second chunk and expects the download to fail. It verifies two independent outcomes:
- the replacement .part file in the new directory remains byte-for-byte equal to the unrelated replacement content;
- the first chunk remains in the original opened directory, and no second chunk is written after the volume becomes unavailable.

The test skips Windows because renaming an opened update directory is not supported in the test setup.

### Root cause / motivation
Commit 024 pinned the partial-download lifecycle to an opened cache root. This test exercises the dangerous mid-transfer case: the configured path changes after the partial file was opened but before the response body is fully consumed. The intended behavior is to stop writing and never clean up a different file now exposed at the old path.

### Status
**Regression scenario added; implementation unchanged.** The test expects a failed transfer, preservation of the replacement file and no further writes to the opened-root partial after volume loss. The test was inspected but not executed in this documentation audit.

### Classification
**Regression test / filesystem-safety contract.**

### Pros
- Exercises a long-running operation, rather than only a replacement before opening.
- Checks both the underlying replacement path and the original opened directory.
- Uses a blocked two-chunk HTTP response to deterministically create a volume-loss window.

### Cons / risks / edge cases
- The test skips Windows.
- It verifies one controlled directory-replacement interleaving, not every possible unmount or concurrent rename race.
- Since it changes no production code, it cannot repair any failing implementation by itself.
- The test's shared mounted and replacement-error variables are used across goroutine/callback execution; race-detector behavior is not established by inspection alone.

---

## 027 — bd149258cbcc3cc6943ce33eb7d6bd3e138b9a8d

**Message:** fix: pin updater cache directory creation to parent  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:12:45 UTC  
**Files:** backend/updater/cache.go, backend/updater/cache_test.go.

### Code changes
- Reworks ensureCacheDirWithValidator to derive the parent and child name separately, then call openValidatedCacheRoot(parent, validate).
- Creates the updates child using root.Mkdir(name, 0700) instead of absolute-path os.Mkdir.
- Inspects the child through root.Lstat(name), requires it to be a directory, then checks the current absolute path still resolves to the same directory object with os.SameFile.
- Revalidates the selected volume, applies directory permissions through the opened root, and validates again after chmod.
- Adds TestEnsureCacheDirWithValidatorPinsParentAgainstPathReplacement. Its validator moves the parent directory after the root is opened and creates a replacement at the old path. The test checks that the opened parent receives the updates child and that the replacement parent is not modified.

### Root cause / motivation
The previous validator-aware implementation checked the parent path but then created the child by absolute path. If the parent was replaced after validation, creation or permission changes could affect a different directory. This commit pins the updater cache parent before creating the child.

### Status
**Root-relative creation introduced, with an important test expectation corrected in commit 028.** The implementation detects that the public path no longer identifies the opened root and returns an error. The test in this commit initially expected success despite the path replacement; commit 028 changes that expectation to failure.

### Classification
**Filesystem-safety bug fix + refactor + regression test.**

### Pros
- Creates the updater child relative to an opened parent instead of re-resolving the parent path.
- Checks directory identity before permission changes.
- Adds a deterministic test for parent-path replacement.

### Cons / risks / edge cases
- The test's original success expectation did not match the implementation's deliberate fail-closed path-identity check; the following commit fixes the assertion.
- The patch's directory chmod is further hardened in commit 031.
- The test skips Windows; the same replacement scenario is not covered there by this added test.

---

## 028 — 1626cd272948a349d087df25de1537a50ced4ea1

**Message:** test: expect cache path replacement to fail closed [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:13:14 UTC  
**File:** backend/updater/cache_test.go.

### Code changes
Changes the expectation in TestEnsureCacheDirWithValidatorPinsParentAgainstPathReplacement: instead of expecting ensureCacheDirWithValidator to succeed, the test now requires an error when the cache path has been replaced during creation.

The test continues to verify that the originally opened parent directory contains the updates child and that the replacement parent at the original pathname was not modified.

### Root cause / motivation
Commit 027's implementation deliberately checks that the original path still names the opened directory. The previous test expected success even though its validator replaced that path. This commit aligns the test with the intended fail-closed API contract: safe operations may have occurred under the pinned original root, but the caller must receive an error when the selected public path no longer refers to it.

### Status
**Test expectation corrected.** No production logic changes. The test now reflects the implementation's path-replacement rejection.

### Classification
**Test correction / regression-test fix.**

### Pros
- Prevents a false-positive test result from accepting a changed configured path.
- Explicitly asserts the operation reports failure while preserving the original opened-root result and avoiding mutation of the replacement path.

### Cons / risks / edge cases
- It does not add a new implementation guard.
- The test still skips Windows and is not evidence of a passing test run in this audit.

---

## 029 — 030528c88b5167d3dd075b3d48b8c216d17eb167

**Message:** fix: pin custom cache directory creation to base  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:14:19 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Changes custom CacheDir resolution to open the configured base with os.OpenRoot, stat the opened root, and verify the selected pathname still refers to that same directory via os.SameFile.
- Adds validateCacheBaseHandle to compare the opened base metadata against os.Lstat(path).
- Adds ensureCacheDirOnOpenBase, which performs marker/cache-root validation and creates the TDrive child with base.Mkdir relative to the opened base.
- Uses base.Lstat to inspect the child, then checks the public path still identifies that same child.
- Revalidates volume identity before and after creation and secures the child using an operation relative to the opened base.
- Adds TestCacheDirRejectsReplacedBaseBeforeCreatingCacheChild, which opens the selected directory, renames it, recreates an empty directory at the original pathname, and verifies that the replacement does not receive a TDrive cache child.

### Root cause / motivation
Cache child creation still depended on absolute path operations after checking the selected base. A mount-point replacement between the check and Mkdir could redirect creation into the underlying filesystem. The commit pins the selected base and uses root-relative operations to create and inspect the cache child.

### Status
**Root-relative custom-cache child creation implemented, with later permission hardening still needed.** The new test asserts a replaced base is rejected and left without a TDrive child. Commit 031 further changes how the directory is opened and chmodded.

### Classification
**Filesystem-safety bug fix + refactor + regression test.**

### Pros
- Prevents a path replacement from redirecting custom cache child creation.
- Uses opened-root-relative Mkdir and Lstat.
- Separates base identity validation from child creation.
- Tests that a replacement directory is not modified.

### Cons / risks / edge cases
- The opened-root strategy is used only for the custom cache override path; default OS cache resolution still uses the existing resolver.
- Permission changes on the child receive additional handle-based hardening in commit 031.
- The regression test validates one replacement sequence; it does not prove every mount or symlink race is closed.

---

## 030 — ab4471b23f594d4a6a402f97ede04fbe0902bd30

**Message:** fix: create cache temp files relative to opened root [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:15:14 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Adds crypto/rand and encoding/hex to create unpredictable temporary-file names.
- Changes CreateCacheTemp to open the resolved cache directory with os.OpenRoot, compare the opened directory with the public path using os.SameFile, and revalidate the selected volume before creating a temp.
- Adds createCacheTempOnRoot. It rejects patterns containing path separators, splits the pattern around the final *, generates a 16-byte random token, hex-encodes it, and attempts exclusive root-relative creation using root.OpenFile(O_CREATE|O_EXCL|O_RDWR, 0600). It retries name collisions up to 100 times.
- After creation, checks the opened file and root-relative path are regular files and identify the same inode; revalidates the selected volume again before returning the file.
- If post-create validation fails, it closes the descriptor and intentionally does not unlink via the former absolute pathname.
- Adds TestCreateCacheTempUsesOpenedCacheDirectoryAfterPathReplacement, which renames an opened cache directory, creates a replacement at its old path, calls the root-relative helper and verifies the temp payload exists only in the relocated original directory.

### Root cause / motivation
Before this commit, CreateCacheTemp used os.CreateTemp(dir, pattern), which resolves the absolute path again at creation time. That could create a scratch file in a replacement directory if the selected volume changed after validation. This commit moves creation under the opened directory root.

### Status
**Root-relative temp creation implemented for the helper.** The new test exercises path replacement and verifies creation remains under the originally opened directory. Commit 032 adds a separate API-contract test that expects the returned os.File.Name() to be an absolute path; this commit's shown helper opens the file through a root-relative name, so that observable name contract must be verified against subsequent changes rather than assumed to pass.

### Classification
**Filesystem-safety bug fix + temp-file creation refactor + regression test.**

### Pros
- Avoids resolving the original cache path again to create a temp file.
- Generates unpredictable names and uses exclusive creation.
- Rejects path separators in the pattern.
- Binds the file descriptor to the entry found beneath the opened root.
- Adds a deterministic path-replacement test.

### Cons / risks / edge cases
- The helper has a bounded 100-attempt collision loop; unusually frequent collisions or RNG failure return an error.
- The generated filename format preserves the prefix before the last asterisk and suffix after it; patterns with multiple asterisks should be understood by callers.
- The returned os.File.Name() may expose a relative root name rather than the absolute path expected by existing callers; commit 032 explicitly tests the absolute-name contract, but this commit does not show an adaptation.
- The code path uses os.Root APIs and must be checked against the Go toolchain minimum in the dependency history.

---

## 031 — dc2a9d21edf4f2314c1537d9d65355dbd5e61d7a

**Message:** fix: chmod cache directories through opened handles  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:16:21 UTC  
**Files:** backend/datadir/datadir.go, backend/updater/cache.go, backend/updater/cache_test.go.

### Code changes
- In ensureCacheDirOnOpenBase, opens the cache child through the already-opened base root, stats the handle, requires a directory and checks it is the same inode as the earlier root-relative metadata, then calls cacheDirFile.Chmod(0700) on the opened file handle. It explicitly closes the handle and returns errors from stat/chmod/close.
- In updater ensureCacheDirWithValidator, opens the updates child relative to the pinned parent root, verifies that the opened handle is a directory and matches the earlier root-relative metadata, then calls directory.Chmod(0700) on that handle.
- Adds TestEnsureCacheDirWithValidatorDoesNotChmodReplacementTarget. The test replaces the updates directory with a symlink to an outside directory during validation and expects the helper to fail. It then verifies the outside target remains at mode 0755.

### Root cause / motivation
Even after the parent directory was pinned, using a root-relative path for chmod could still interact with a child entry replaced between inspection and the permission change. Opening the directory itself and chmodding the opened handle ties the permission change to the verified directory object rather than resolving a name again.

### Status
**Handle-based permission changes added for the custom TDrive cache child and updater directory.** The new updater regression test asserts a symlink-replacement target is not chmodded. The patch does not add a separate test for the custom-cache child's chmod path.

### Classification
**Filesystem-safety bug fix + hardening + regression test.**

### Pros
- Moves chmod from name-based root operations to the opened directory handle.
- Checks the opened child matches the previously inspected inode.
- Preserves and checks close errors.
- Adds a test that asserts an outside symlink target's permissions are unchanged.

### Cons / risks / edge cases
- The custom cache directory chmod path is changed but no new targeted test for its replacement race is included here.
- The regression test skips Windows.
- The change secures the directory chmod operation, not all later writes by every service; those are addressed through their own roots and validators.

---

## 032 — 0905ae9a5f37b41d1f4dc4220d1282f4fbb80498

**Message:** test: verify rooted cache temp names and cleanup [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:17:30 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds TestCreateCacheTempReturnsAbsoluteNameAndRemovesSafely. It configures a cache override, creates a cache temp, asserts tmp.Name() is an absolute path, writes data, removes it through RemoveCacheTemp, and asserts the path is absent afterward.

### Root cause / motivation
Commit 030 moved temporary-file creation to an opened root. Existing callers may pass the returned file handle into code that uses Name() to report, inspect or clean up the file. This test codifies the compatibility expectation that the returned file name remains an absolute path even though creation itself is root-relative.

### Status
**Test contract added; implementation outcome unverified at this commit.** This commit only changes the test. The preceding root-relative helper visibly returns the file opened with a relative name; unless the implementation preserves an absolute Name() elsewhere, the new assertion may expose a regression. Tests were not executed in this documentation audit; later commits must be checked for a corresponding fix or an intentional API-contract change.

### Classification
**Regression test / API compatibility contract.**

### Pros
- Documents an externally observable property of CreateCacheTemp that callers may rely on.
- Checks the shared cleanup helper can still remove a temp created by the rooted path.

### Cons / risks / edge cases
- The test may fail against the immediately preceding implementation if os.Root.OpenFile leaves os.File.Name() as the relative name argument.
- The test is skipped by CI due the commit's [skip ci] marker; it adds no run evidence by itself.
- No production fix or test execution is included in this commit.

---

## Checkpoint after commit 032

- **Diffs reviewed:** 32 / 522.
- **Last audited SHA:** 0905ae9a5f37b41d1f4dc4220d1282f4fbb80498.
- **Next commit SHA:** ee1970a4039cc2827fb54246ea5432a2d58a0feb — remove updater payloads through pinned cache roots.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 33–522 remain unaudited.


## 033 — ee1970a4039cc2827fb54246ea5432a2d58a0feb

**Message:** fix: remove updater payloads through pinned cache roots [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:18:29 UTC  
**Files:** backend/updater/cache.go, backend/updater/cache_test.go, backend/updater/service.go, docs/architecture/cache-storage.md.

### Code changes
- Adds removeCacheFileWithValidator(dir, name, validate). It rejects empty, dot, dot-dot and non-basename names; opens the updater directory through openValidatedCacheRoot; checks the target with root.Lstat and requires a regular file; compares the opened-root entry with the public path using os.SameFile; revalidates the selected volume; checks entry identity again; and removes with root.Remove.
- Replaces direct os.Remove calls in updater release resolution, transition to up-to-date state, checksum/verification failure cleanup, and successful installation cleanup with removeCacheFileWithValidator.
- Adds TestRemoveCacheFileWithValidatorPinsRootAgainstPathReplacement. It replaces the public update-cache directory during validation, creates an unrelated file at the replacement path, and verifies the new replacement remains while the file beneath the original opened directory is removed.
- Updates cache-storage documentation to include cached-payload deletion in the rooted updater lifecycle.

### Root cause / motivation
Earlier commits rooted updater pruning and partial-download handling, but lifecycle cleanup of a cached release payload still called os.Remove on an absolute pathname. A volume swap could make cleanup target a replacement file outside the selected cache volume.

### Status
**Rooted updater payload deletion implemented at the changed call sites.** The new helper constrains the entry name, pins the cache root, checks file identity and revalidates before deletion. The test covers a replaced cache-directory path.

### Classification
**Filesystem-safety bug fix + helper/API addition + regression test + documentation.**

### Pros
- Unifies payload deletion under the opened-root approach.
- Replaces four direct path-based cleanup sites in updater service flow.
- Rejects path traversal and non-regular entries.
- Tests that a replacement file at the former path is preserved.

### Cons / risks / edge cases
- Call sites discard deletion errors, so cleanup may be deferred without a surfaced error.
- The regression test skips Windows.
- Other updater filesystem operations, including cached payload reads and installation handoff, still require separate review.

---

## 034 — 8b84b9f749890740550cec8dd70e83ea8721a10a

**Message:** fix: constrain cache temp cleanup and validation [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:20:42 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Changes ValidateCacheVolume to open the configured cache base with os.OpenRoot, stat the opened base handle, and delegate to validateCacheVolumeOnOpenBase.
- Adds validateCacheVolumeOnOpenBase, which checks the configured path still identifies the opened base, validates the volume marker/cache root, and checks the base path identity again afterward.
- Changes RemoveCacheTemp to resolve the current cache directory, calculate the temp file's relative path, and reject the file unless it is a direct child of the configured cache directory. It rejects dot, dot-dot, absolute paths, and nested/outside paths before opening the temp file's parent root for removal.
- Adds TestValidateCacheVolumeRejectsReplacedBaseHandle. It opens a valid cache base, renames it, recreates a directory at the original path with a copied marker, and verifies that the open-base validator still rejects the replacement because it is not the same directory object.
- Adds TestRemoveCacheTempRejectsFilesOutsideConfiguredCacheDirectory, ensuring cleanup refuses to remove a temp created in an unrelated directory and leaves its contents intact.

### Root cause / motivation
The shared volume validator previously checked the marker through a path without binding the entire validation operation to an opened selected-base directory. Also, RemoveCacheTemp accepted any file whose parent it could open and whose inode matched, even if that file was outside the TDrive cache directory. This commit constrains both the validation root and cleanup ownership boundary.

### Status
**Both scoped gaps addressed in the changed code.** Volume validation is bound to the opened base directory, and the temp cleanup helper now rejects files outside the cache root or outside its direct-child ownership convention. The tests cover copied-marker base replacement and out-of-cache temp files.

### Classification
**Filesystem-safety fix + ownership-boundary hardening + regression tests.**

### Pros
- A copied marker cannot make a replacement directory appear to be the originally selected volume.
- Prevents a caller from passing an arbitrary external temp file to RemoveCacheTemp and having it deleted.
- Revalidates the selected base after marker/root checks.

### Cons / risks / edge cases
- The direct-child constraint means callers must ensure CreateCacheTemp continues to create files directly under CacheDir; nested temp-file callers would now be rejected.
- Cleanup errors remain best-effort at many callers, so rejected files may remain.
- Tests were inspected but not executed in this documentation audit.

---

## 035 — e0628d4126d4396daf6b8189eb4a78825bf30bfd

**Message:** fix: pin thumbnail cache writes to opened roots  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:23:24 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
This is a broad thumbnail-cache filesystem rewrite.

**Opened-root setup and path validation**
- Reworks openPinnedRoot through openCacheRoot(create). The method opens the cache parent, checks that the parent path still refers to the opened directory, revalidates the cache, optionally creates the thumbnail-root child relative to the parent, inspects the child, opens a nested root for it and checks inode identity.
- Adds thumbnailRelativePath to reject paths that escape the thumbnail root.
- Adds checkDirectoryOnRoot and checkEntryParentOnRoot to reject symlink/non-directory components beneath the opened root.
- Adds helpers for opening and securely chmodding directories and files through handles, generating random temp names, removing files only when their identity matches, and updating timestamps only after validating entry identity.

**Directory creation, reads, touches and cleanup**
- Reworks ensureEntryDirectory to create shard directories relative to the opened thumbnail root rather than with absolute-path Mkdir calls.
- Moves removal of obsolete/temp cache entries and empty directories to opened-root operations.
- Changes GetLimited and Has so last-used timestamp updates operate through the pinned root and compare the expected file identity before Chtimes.
- Changes startup/index initialization to apply directory permissions through the opened-root helper instead of chmodding arbitrary path strings.

**Put/publish path**
- Reworks Put to create and open the shard under an opened cache root, open the shard as a nested root, and confirm that its identity matches the observed shard.
- Repairs directory permissions through opened handles.
- Creates the temporary cache file with a random name and exclusive root-relative OpenFile call.
- Writes and syncs the temp, checks its identity, publishes by root-relative Rename inside the shard root, and then checks the resulting entry before accounting it in the in-memory LRU/byte budget.
- Cleanup after write, sync, validation or publication errors is performed relative to the same opened shard root and guarded by file identity.
- Adds TestCacheOpenRootPinsDirectoryAgainstPathReplacement, verifying a file created through a pinned root remains in the relocated original directory instead of a replacement at the old path.

### Root cause / motivation
The cache's destructive operations had been progressively moved to opened roots, but thumbnail creation and several read/touch/cleanup operations still relied on absolute path resolution. A selected-volume change or shard-path replacement could redirect writes, chmod, timestamps or deletions to an unintended target. This commit extends opened-root confinement throughout the thumbnail cache.

### Status
**Major thumbnail-cache path-safety hardening implemented.** Creation, shard setup, temporary-file creation, publication, timestamp updates and several cleanup paths now operate relative to opened roots with entry-identity checks. The history immediately follows with targeted corrections and tests; this commit should not be treated as the end of the thumbnail audit.

### Classification
**Filesystem-safety bug fix + substantial refactor + regression test.**

### Pros
- Extends opened-root operations across most thumbnail-cache filesystem mutations.
- Rejects symlinked/non-directory shard path components.
- Generates unpredictable temp names and uses exclusive file creation.
- Checks inode identity before cleanup, timestamp changes, chmod and publication.
- Separates the pinned cache root from nested shard roots.
- Keeps LRU accounting based on the file that is actually present after publication, an important consideration for concurrent same-key writes.

### Cons / risks / edge cases
- The patch is large and changes many cache lifecycle paths at once; regression surface is correspondingly broad.
- The cache root must be created through the parent path and remain the same directory object; legitimate directory replacement now causes operations to fail rather than recover transparently.
- Some cleanup and chmod operations are deliberately best-effort; failure can leave stale cache data or old permissions.
- The temporary-file Name() compatibility contract is being tested separately by commit 032 for the datadir helper; this thumbnail-local helper has its own name/path handling.
- The implementation still evolves in commits 036–040, including concurrent-write and symlink-parent edge cases.

---

## 036 — 9c2b715a3a8810150fd5360f34029873523d2433

**Message:** fix: drop unused thumbnail cache path [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:24:08 UTC  
**File:** backend/thumbnail/cache.go.

### Code changes
Changes GetLimited to bind the second return value of openEntryFile to the blank identifier rather than a local path variable that is no longer used after the path-safety rewrite.

### Root cause / motivation
The preceding refactor no longer needs the returned path at this call site. Keeping the variable would create an unused local and prevent compilation.

### Status
**Build correction applied.** No cache behavior changes.

### Classification
**Build fix / dead-local cleanup.**

### Pros
- Removes an unused binding introduced by the broader refactor.
- Keeps the GetLimited call site consistent with the new opened-file handling.

### Cons / risks / edge cases
- No runtime behavior or tests are changed.
- Does not establish that the preceding thumbnail rewrite compiles or passes the package tests; this is a narrow compile correction.

---

## 037 — 66c9b65541ff242b412d5bcd1f114563b0917c6b

**Message:** test: cover thumbnail writes after cache path replacement [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:25:14 UTC  
**Files:** backend/thumbnail/cache_test.go, docs/architecture/cache-storage.md.

### Code changes
- Adds TestCachePutRejectsReplacedParentBeforeWriting. The test makes the parent validator replace the TDrive cache parent at a specific validation call during Put.
- Requires Put to return an error rather than succeeding after the parent path has changed.
- Verifies that the replacement path does not receive a thumbnail root, while the original opened parent has the expected thumbnail directory.
- Skips Windows because renaming an opened thumbnail-cache parent is not supported by the test setup.
- Updates the cache-storage document to state that shard directories and entries are created, renamed, secured and timestamped relative to opened roots, and that setup must fail before publishing into a replacement path.

### Root cause / motivation
Commit 035 introduced opened-root thumbnail write handling. This test checks the more difficult case where the parent is replaced during Put setup, ensuring the cache does not publish into the replacement directory.

### Status
**Regression test added; no production implementation change.** The test requires Put to reject the replaced parent and preserve the replacement path. It was not run during this audit.

### Classification
**Regression test + architecture documentation.**

### Pros
- Adds a deterministic path-replacement test for the complete Put entry point, not just the lower-level open-root primitive.
- Verifies no thumbnail root is created under the replacement path.
- Documents the write-path safety expectation.

### Cons / risks / edge cases
- The test skips Windows.
- It exercises one validator-call interleaving and does not cover all concurrent replacement timing.
- No implementation is changed in this commit.

---

## 038 — c16a03793d4a49b63360f49525c8c5b93baf70a2

**Message:** fix: preserve concurrent thumbnail cache writes [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:26:17 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- In Put, changes the post-rename validation from requiring the published path to be the exact same inode as the current writer's temp file to requiring only that the final path is a regular file.
- Changes TestCachePutRejectsReplacedParentBeforeWriting so it checks that the replacement cache path itself does not exist, rather than expecting a shard under that path to be absent. This matches the earlier failure point: parent replacement should prevent creation of the thumbnail root at the public path.

### Root cause / motivation
The commit message identifies concurrent thumbnail cache writes. When two writers publish the same cache key concurrently, one writer may rename its temp file into the destination and then observe that another writer has already replaced the destination with a different valid regular file. Strict SameFile equality incorrectly treats that expected concurrency as a publication failure even though the destination is still a valid cache entry.

### Status
**Concurrent same-key publication false rejection relaxed.** The final path must still be a regular file, but it no longer has to be the same inode as the current writer's temp file. The test expectation for parent replacement is also aligned with the actual operation's failure boundary.

### Classification
**Concurrency bug fix + regression-test correction.**

### Pros
- Avoids treating another concurrent writer's valid publication as corruption.
- Allows the LRU/accounting code to inspect the file actually present after rename rather than assuming it is always this writer's inode.
- Keeps a regular-file type guard on the published entry.

### Cons / risks / edge cases
- The post-rename check no longer proves the final entry is the exact file produced by this writer. It assumes that a regular file at the private cache key is acceptable, which is appropriate for a disposable cache but weaker than strict provenance.
- External actors with write access to the private cache directory are outside the concurrency scenario and could still replace a regular file; privacy/permission boundaries remain important.
- This commit's test changes are narrow; it does not add a dedicated two-writer stress test in the shown diff.

---

## 039 — 6ddf88202d4bd2f624d40fc246a934dbec29b858

**Message:** fix: preserve best-effort thumbnail directory permissions  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:26:59 UTC  
**File:** backend/thumbnail/cache.go.

### Code changes
Changes Put so chmodDirectoryOnRoot for the cache root, parent shard directory and leaf shard directory is best-effort again. Instead of returning early on chmod failure, the code ignores each chmod error and proceeds, matching the earlier behavior that attempted chmod but did not make inability to change a directory mode fatal.

### Root cause / motivation
The handle-based chmod hardening in commit 035 changed permission repair from best-effort to mandatory. Some supported platforms/filesystems do not permit changing a directory's mode through an opened handle. The commit message explicitly restores the prior best-effort contract.

### Status
**Compatibility behavior restored for permission repair.** A chmod failure no longer aborts Put. This does not prove directories always end up at the desired private mode; it explicitly accepts that some platforms may leave existing permissions unchanged.

### Classification
**Platform-compatibility fix / behavior relaxation.**

### Pros
- Prevents thumbnail writes from failing solely because a platform rejects chmod through an opened directory handle.
- Preserves the existing best-effort permission-repair behavior.
- Retains the safe opened-handle target selection for chmod attempts.

### Cons / risks / edge cases
- Cache directories may remain with older or less restrictive modes if chmod fails.
- The change favors availability over enforcing the requested mode at every write.
- The actual permissions on each supported platform need to be validated independently; no tests are added here.

---

## 040 — 566b93e0eed2f0fac38633070ceadf5a6042216d

**Message:** fix: reject symlinked thumbnail cleanup parents [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:28:14 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Changes touchFileOnRoot to validate every parent component using checkEntryParentOnRoot before Lstat and Chtimes.
- Changes removeRelativeFile to open the pinned cache root first, validate each parent path component, inspect the final entry relative to that root, validate the selected cache, compare entry identity, and remove with root.Remove.
- Changes removeEmptyDirectory to validate each parent component through checkEntryParentOnRoot before inspecting and removing the target directory.
- Adds TestCacheRemovalRejectsSymlinkedShardParent. The test creates an outside file, puts a symlink at a shard-parent component, calls removeRelativeFile, expects an error, and verifies the outside file's content remains unchanged.
- Removes the tmp.Sync call from thumbnail Put before closing and publishing the cache temp file. The remainder of the write path still closes the temp and publishes it with a root-relative rename.

### Root cause / motivation
The commit message identifies symlinked thumbnail cleanup parents. Earlier code checked the final file identity but could still traverse a symlink in an intermediate shard directory during timestamp or cleanup operations. The patch validates the parent chain on the opened root before those operations.

The same diff also removes the explicit Sync call from thumbnail cache temp writes. The commit message does not separately explain this removal; it is therefore recorded as an observable durability/performance trade-off rather than assigning an unverified motivation.

### Status
**Intermediate-parent symlink rejection added for the changed thumbnail operations.** A regression test ensures a file outside the cache is not removed through a symlinked shard parent. The removal of Sync is an additional behavior change whose intent is not explained by the commit message.

### Classification
**Filesystem-safety bug fix + regression test + cache-write behavior change.**

### Pros
- Closes a gap where a safe final basename could still be reached through a symlinked parent component.
- Applies parent-chain validation to timestamp changes, file deletion and empty-directory removal.
- Uses an opened root for the operations and confirms the target entry before deletion.
- Adds an outside-file preservation test.

### Cons / risks / edge cases
- The test skips Windows because creating directory symlinks may require elevated privileges.
- The new helper needs to handle nested shard paths consistently; every parent component must remain a real directory and not a symlink.
- Removing tmp.Sync reduces explicit durability of newly written thumbnails across sudden power loss or process/OS failure. Since thumbnails are disposable/regenerable this may be an acceptable trade-off, but the commit message does not establish that rationale.
- This is a cache layer safety improvement; other services' symlink-parent behavior must be audited independently.

---

## Checkpoint after commit 040

- **Diffs reviewed:** 40 / 522.
- **Last audited SHA:** 566b93e0eed2f0fac38633070ceadf5a6042216d.
- **Next commit SHA:** 2a9c2d7bf1a5e2f7a9160ab18cd4c660a3c6cf0d (verify against compare page 3 before fetching).
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 41–522 remain unaudited.


---

## 041 — 04427ecaa02c537cb912af17f77187240000cfb0

**Message:** fix: validate thumbnail shard parents before access [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:29:18 UTC  
**File:** backend/thumbnail/cache.go.

### Code changes
- Changes Cache.chmodDirectory so non-root-relative directory names are passed through checkEntryParentOnRoot before chmodDirectoryOnRoot.
- In Put, validates the shard path's parent chain immediately after opening the cache root and before inspecting/opening the shard.
- Also validates the parent shard path before attempting best-effort chmod on an intermediate directory.

### Root cause / motivation
Commit 040 added explicit parent-chain checks for timestamp and deletion operations, but directory chmod and the Put path could still be given a nested path whose intermediate component had changed into a symlink. This commit applies the same path-component validation to those remaining operations.

### Status
**Targeted shard-parent validation added.** The changed chmod and Put paths now validate each intermediate component before accessing the directory. No new tests are included in this commit.

### Classification
**Filesystem-safety hardening / bug fix.**

### Pros
- Makes parent-component validation more consistent across thumbnail mutations.
- Closes the identified gap between path-safe deletion/timestamp updates and directory chmod/setup.

### Cons / risks / edge cases
- No focused regression test is added here.
- It does not prove every thumbnail access path validates parents; later code and tests must be reviewed.

---

## 042 — c62ff5c9ab3e96946c147a3f13023fd1f732a70e

**Message:** fix: pin uploads to opened cache source files [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:32:06 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/service_cache_location_test.go, backend/services/file/upload_backup.go, backend/services/file/upload_single.go, docs/architecture/cache-storage.md.

### Code changes

**New datadir API**
- Adds ErrPathOutsideCache to distinguish a path that is not owned by the TDrive cache from a path that is inside the cache but invalid/unavailable.
- Adds OpenCacheFile(path). It determines the cache root from the configured cache base or the platform cache directory, canonicalizes the supplied source path, and computes its relative path beneath the TDrive cache directory.
- When the lexical path is outside the cache, it resolves symlinks and retries the containment test. This allows an external symlink that resolves into the cache to be classified as cache-owned.
- Resolves CacheDir, opens the cache root with os.OpenRoot, verifies that the public path still matches the opened root, and validates the selected custom volume.
- Checks every parent component under the root is a real directory; checks the file entry is regular; opens it relative to the root; verifies descriptor/path identity with os.SameFile; and revalidates the selected volume before returning the opened descriptor.
- Adds tests for reading the original descriptor after the selected cache directory is renamed and replaced, and for returning ErrPathOutsideCache for an unrelated external file.

**Upload integration**
- Adds openUploadSource in upload_single.go. It attempts datadir.OpenCacheFile; only ErrPathOutsideCache falls back to ordinary os.Open. Errors for a path that is supposed to be cache-owned are returned rather than silently opening a replacement path.
- Changes normal single-file upload to use openUploadSource instead of os.Open directly.
- Changes photo-backup upload preflight in upload_backup.go to obtain file size from an opened source descriptor, rather than os.Stat on the path.
- Adds tests that upload sources in the cache remain bound to the original file after the path is replaced, while ordinary external paths continue to work.
- Documents descriptor-pinned cache-owned uploads in cache-storage.md.

### Root cause / motivation
Cache-owned staged files are later consumed by upload code. Even if staging created a file safely, a later os.Open(path) could resolve the same absolute name against a replacement mount-point directory. The upload could then read an unrelated file. The new API distinguishes cache-owned sources and returns an open descriptor rooted in the selected cache.

### Status
**Descriptor-pinned upload source opening implemented for the changed single-file and backup preflight paths.** External files still use ordinary os.Open. Cache-path validation failures do not fall back to opening an arbitrary replacement. Later commits refine the ownership flag and interaction with resumable upload.

### Classification
**New internal API + filesystem-safety bug fix + upload integration + regression tests + documentation.**

### Pros
- Ensures cache-owned uploads read the file that was opened beneath the selected cache root.
- Allows external symlinks resolving into the cache to use the pinned cache path.
- Rejects cache symlinks that resolve outside the cache root through rooted path checks.
- Preserves normal support for external file uploads.

### Cons / risks / edge cases
- Correct classification depends on canonicalizing source paths and validating all components; symlink races and platform path semantics require continued scrutiny.
- ErrPathOutsideCache is deliberately different from other errors. Callers must not treat every OpenCacheFile error as permission to fall back to os.Open.
- This commit opens sources by descriptor, but the resumable-upload subsystem can still reopen the path; commit 045 addresses that separate path-reopen issue.
- Windows-specific symlink and directory-replacement coverage is skipped in the added tests.

---

## 043 — ff42bb0abedac13fb1209e43254e9f758aadcdb2

**Message:** fix: format cache source imports and remove unused os  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:32:55 UTC  
**Files:** backend/datadir/datadir.go, backend/services/file/upload_backup.go.

### Code changes
- Moves errors into conventional standard-library import order in datadir.go.
- Removes the os import from upload_backup.go because the previous patch replaced the os.Stat use with an opened-file descriptor and no remaining os reference exists in that file.

### Root cause / motivation
The preceding implementation introduced errors and removed the final use of os in upload_backup.go. This follow-up aligns imports and removes an unused import.

### Status
**Import/build hygiene correction.** No executable behavior changes.

### Classification
**Style/build fix.**

### Pros
- Restores conventional import formatting.
- Removes an import no longer needed after switching to descriptor-based stat.

### Cons / risks / edge cases
- No functional code or tests are changed.
- Does not itself verify the previous upload-source implementation builds.

---

## 044 — fed50e885128bc077f6011de29ab8fe3757beeda

**Message:** fix: import io in cache file tests  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:35:15 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds the io import to datadir_test.go. The preceding OpenCacheFile test uses io.ReadAll to verify that a file descriptor continues to read the original selected-volume contents after the cache path is replaced.

### Root cause / motivation
The new test introduced an io.ReadAll reference without declaring the io package import.

### Status
**Build/test import correction applied.** No runtime logic changes.

### Classification
**Build/test fix / import-only correction.**

### Pros
- Completes the import list required by the new descriptor-stability test.

### Cons / risks / edge cases
- No product behavior or additional test assertions are changed.
- Does not prove the test itself passes.

---

## 045 — eba7ec4354821c725b9e1bce81c0b7393da4b489

**Message:** fix: keep cache-owned uploads on pinned descriptors [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:36:56 UTC  
**Files:** backend/services/file/service_cache_location_test.go, backend/services/file/upload_backup.go, backend/services/file/upload_single.go.

### Code changes
- Changes openUploadSource to return three values: the opened file, a boolean indicating whether it is cache-owned, and an error.
- An external path that returns ErrPathOutsideCache is opened with os.Open and marked non-cache-owned. A successfully opened cache file is marked cache-owned.
- In uploadSingleWithObserver, passes the cache-owned flag into the upload path and disables resumable mode when the source is cache-owned.
- Updates photo-backup upload preflight to accept the new three-value return and ignore the ownership flag where only file metadata is required.
- Extends tests to assert cache-owned sources are marked true and external sources false.

### Root cause / motivation
The cache-owned file descriptor is pinned to the selected root, but resumable upload reopens its source by pathname. That would discard the safety guarantee and potentially upload bytes from a replacement path. Cache-owned sources therefore need to avoid the path-reopen optimization.

### Status
**Cache-owned source classification and resumable bypass implemented.** External sources retain normal resumable eligibility. A dedicated eligibility function and test are added by commit 046.

### Classification
**Filesystem-safety bug fix + upload behavior change + regression tests.**

### Pros
- Prevents the resumable path from reopening a cache-owned source through an untrusted absolute path.
- Retains resumable upload for ordinary external sources.
- Makes ownership explicit in the caller contract.

### Cons / risks / edge cases
- Cache-owned files lose resumable-upload behavior and use the regular streaming/multipart route, which may have different performance and recovery characteristics.
- The boolean must be propagated correctly through future upload entry points; otherwise a path-based reopen could reintroduce the problem.
- The test changes verify classification but do not themselves exercise a complete upload after a path replacement.

---

## 046 — c12909e4d570e7102bd3f0e93d5dd0e3c243716a

**Message:** test: keep cache-owned uploads off resumable reopen path [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:37:43 UTC  
**Files:** backend/services/file/service_cache_location_test.go, backend/services/file/upload_single.go.

### Code changes
- Extracts resumableUploadEligible(requested, cacheOwnedSource), returning true only when resumable was requested and the source is not cache-owned.
- Changes the upload caller to use this helper rather than embedding the boolean expression.
- Adds TestResumableUploadEligibilityRejectsCacheOwnedSources, covering three cases: external requested resumable → true; cache-owned requested resumable → false; resumable not requested → false.

### Root cause / motivation
Commit 045 added the ownership-sensitive condition inline. This commit isolates it in a named helper and adds direct unit coverage, making the policy easier to test and less likely to be accidentally inverted.

### Status
**Policy helper and targeted test added.** It does not change the intended eligibility result from commit 045.

### Classification
**Testability/refactor improvement + regression test.**

### Pros
- Gives the resumable-upload restriction an explicit, independently testable contract.
- Covers both positive and negative cases.

### Cons / risks / edge cases
- The helper tests the boolean policy only, not the complete streaming upload behavior or descriptor lifetime.
- The commit has [skip ci], so it supplies no CI result.

---

## 047 — c5d9e28367d66161ccf7f4e744bc94573aeb05ac

**Message:** test: verify cache upload symlink classification [skip ci]  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:39:44 UTC  
**File:** backend/services/file/service_cache_location_test.go.

### Code changes
Adds two symlink-classification tests:
- TestOpenUploadSourceTreatsExternalSymlinkToCacheAsCacheOwned creates a real cache-owned file and an external symlink pointing to it. It requires openUploadSource to open the source and classify it as cache-owned.
- TestOpenUploadSourceRejectsCacheSymlinkToOutside creates an outside file and a symlink under the cache root pointing to it. It requires the open to fail, requires no returned file, and verifies the source is not marked cache-owned.
- Both tests skip Windows where symlink creation may require elevated privileges.

### Root cause / motivation
OpenCacheFile classifies source ownership through canonical paths. Symlink direction matters: a symlink whose target is inside the cache should be treated as cache-owned, while a symlink located inside the cache that escapes to an outside target must not be accepted as a cache file. These tests encode both sides of that boundary.

### Status
**Classification regression tests added.** No production logic changes. The tests were inspected but not executed during this documentation audit.

### Classification
**Security regression tests.**

### Pros
- Covers both external-link-to-cache and cache-link-to-external cases.
- Prevents the upload fallback path from inadvertently treating an escaping cache symlink as an ordinary external file.
- Makes cache ownership semantics explicit for symlinked paths.

### Cons / risks / edge cases
- Both tests depend on symlink support and skip Windows in this setup.
- They cover representative symlink direction cases, not all symlink-chain or concurrent-swap races.
- The commit adds no implementation changes.

---

## 048 — 652aab63a0d1e2dc9943412a3eb4927b7a809e78

**Message:** fix: verify updater payloads through pinned cache roots  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 03:43:09 UTC  
**Files:** backend/updater/download.go, backend/updater/download_test.go, backend/updater/service.go.

### Code changes
- Keeps verifyFile as a compatibility wrapper but delegates to new verifyFileWithValidator(dir, name, size, hash, validate).
- Rejects invalid payload names that are empty, dot, dot-dot, or not a single basename.
- Opens the update cache using openValidatedCacheRoot, checks the payload with root.Lstat, requires a regular file, opens it relative to the root, and checks the descriptor and root-relative entry identify the same file.
- Revalidates the selected volume after opening and while/after reading the payload.
- Rechecks the payload entry identity after reading and before accepting the computed SHA-256.
- Changes updater release resolution and both installation verification points to call verifyFileWithValidator with the configured cache directory and validator.
- Adds TestVerifyFileWithValidatorReadsOpenedRootAfterPathReplacement. It replaces the public updater directory during validation, creates different bytes at the original pathname, and verifies the pinned original payload can still be read/verified without altering the replacement.

### Root cause / motivation
Cached updater payloads were still verified by opening an absolute path. Even with safe pruning, download and deletion, path replacement could cause the verifier to read a different file at the former location. The change binds verification to the opened updater-cache root and the specific file descriptor.

### Status
**Pinned-root verification implemented for release resolution and both pre-install verification stages.** The new test covers a replaced public path while preserving the opened-root payload. Installer handoff still ultimately uses a filesystem path; this patch protects verification but does not by itself prove that every platform installer consumes the exact same opened file descriptor.

### Classification
**Filesystem-safety bug fix + refactor + regression test.**

### Pros
- Verifies the file beneath an opened cache root, not a newly resolved absolute path.
- Checks basename-only payload identity and rejects symlinks/non-regular files.
- Validates the selected volume around the read.
- Rechecks the directory entry identity after reading.
- Moves release resolution and install verification onto the validator-aware helper.

### Cons / risks / edge cases
- The platform installer handoff remains path-based; there is a potential time-of-check/time-of-use boundary after final verification unless the installer opens the same path before a replacement can occur or later changes add stronger handoff semantics.
- The new regression test skips Windows.
- A validation failure prevents verification and should leave the cache path untouched; call-site error handling must continue to distinguish cache unavailability from checksum mismatch.
- Tests were inspected but not executed during this documentation audit.

---

## Checkpoint after commit 048

- **Diffs reviewed:** 48 / 522.
- **Last audited SHA:** 652aab63a0d1e2dc9943412a3eb4927b7a809e78.
- **Next commit SHA:** a7ace013e15e6aaf0dfc2a5393e721b0438e474d — canonicalize cache root for symlinked sources.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 49–522 remain unaudited.


## 049 — a7ace013e15e6aaf0dfc2a5393e721b0438e474d

**Message:** fix: canonicalize cache root for symlinked sources  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:39:28 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
- Preserves the configured cache directory spelling before canonicalizing it with filepath.EvalSymlinks.
- Canonicalizes the active CacheDir result as well before comparing the configured and resolved roots.
- Adds explicit error handling if the cache-root alias cannot be resolved.
- The change addresses filesystem aliases where the same directory is reachable through different path spellings, with the commit comment naming macOS /var versus /private/var as an example.

### Root cause / motivation
OpenCacheFile compares a source path resolved through symlinks against the cache root. On macOS, temporary/cache paths can contain aliases where the resolved source points into /private/var but the cache root remains spelled with /var. A lexical comparison can incorrectly classify a file inside the cache as external or fail the configured-root consistency check.

### Status
**Canonical path comparison added.** The helper now compares the resolved source against a canonicalized cache root and canonicalizes the active root before checking consistency.

### Classification
**Path-resolution bug fix / platform-compatibility fix.**

### Pros
- Handles macOS directory aliases and analogous filesystem path aliases.
- Keeps both the configured cache root and active CacheDir comparison in a consistent canonical form.

### Cons / risks / edge cases
- EvalSymlinks requires the path to exist; the following commit changes evaluation order so unrelated external sources can still be classified when the cache directory does not yet exist.
- Canonicalization and path containment still need to be paired with opened-root checks; this commit does not replace descriptor-relative file access.

---

## 050 — 13c83160ef5803e1f721c1b57af11675cecfb9a9

**Message:** fix: clean source-local upload staging safely  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:42:06 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/service.go.

### Code changes
- Splits cleanup into RemoveCacheTemp and the new RemoveTempFile, both delegating to removeTempFile(file, cacheOnly).
- RemoveCacheTemp is now explicitly restricted to files directly inside TDrive's cache root.
- RemoveTempFile can remove an owned temp in either the cache or a source-local staging directory.
- The common helper records the opened file metadata, closes the descriptor, resolves the absolute path, determines whether it belongs to the cache using relativeToCacheDir, opens the parent directory with os.OpenRoot, verifies the opened parent still matches the path, checks that the basename still names the original regular file, validates the selected volume only when the file is cache-owned, and removes relative to the opened parent.
- Adds relativeToCacheDir and relativePath. Ownership classification compares both configured path spellings and resolved filesystem paths so aliases are recognized.
- Adds TestRemoveTempFileRemovesExternalFallbackWhenCacheVolumeIsUnavailable, proving source-local temp cleanup can succeed even when the custom cache marker has changed.
- Adds TestRemoveTempFilePreservesCacheTempWhenVolumeIdentityChanges, proving cache-owned temp cleanup still fails closed and preserves its file when marker identity changes.
- Changes file-service discardStagedTemp to use RemoveTempFile, because staged upload files may be outside the cache when source-local fallback is active.

### Root cause / motivation
When no custom cache location is configured, large upload ciphertext or multipart staging can be created beside the source file to avoid copying large data to another filesystem. The prior common cleanup helper required a valid cache volume and rejected files outside the cache, so it could neither correctly clean source-local fallback files nor distinguish those from cache-owned temps. This commit introduces different validation behavior based on actual ownership.

### Status
**Source-local and cache-owned cleanup paths separated.** External/source-local temp files can be removed with a pinned parent root without depending on cache-volume validity. Cache-owned files still require volume validation. RemoveCacheTemp retains the narrower direct-child contract.

### Classification
**Bug fix + cleanup API refinement + ownership classification + regression tests.**

### Pros
- Correctly cleans source-local fallback files even when the configured cache volume is unavailable.
- Keeps cache-owned scratch deletion fail-closed.
- Uses opened parent directory handles and file identity checks for both categories.
- Adds tests for both sides of the ownership boundary.

### Cons / risks / edge cases
- Ownership classification relies on lexical and resolved-path containment; path aliases and symlink chains need careful handling, and later commits continue to refine this.
- Callers must choose RemoveCacheTemp versus RemoveTempFile correctly.
- RemoveTempFile is a broader deletion API; every call site must ensure the descriptor represents a TDrive-owned temporary file, not arbitrary user data.
- The helper closes the file before deletion; callers cannot reuse the handle afterward.

---

## 051 — ffb9c151abed89b0de2880759d1d7f98a70e2449

**Message:** fix: clean source-local upload staging safely  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:43:44 UTC  
**Files:** backend/services/file/upload.go, docs/architecture/cache-storage.md.

### Code changes
- Removes the direct datadir import from upload.go because the file no longer calls RemoveCacheTemp directly.
- Changes encrypted source-temp cleanup and multipart staged-part cleanup to call the shared discardStagedTemp helper.
- Updates cache-storage.md to distinguish cache-owned temp cleanup (RemoveCacheTemp) from desktop source-local staging cleanup (RemoveTempFile).
- Documents that source-local staging may be used when no custom cache location is selected and that source-local cleanup pins its parent directory and still validates volume identity when the path resolves inside TDrive's cache.

### Root cause / motivation
Commit 050 introduced RemoveTempFile and changed discardStagedTemp to support source-local fallback, but encrypted uploads and multipart upload still bypassed the helper and called RemoveCacheTemp directly. This commit routes those remaining staging call sites through the new ownership-aware cleanup path.

### Status
**Call-site migration applied for encrypted and multipart upload staging.** The updated architecture text reflects the new distinction. No new tests are included in this commit.

### Classification
**Bug fix / call-site integration / documentation.**

### Pros
- Removes two cleanup paths that would incorrectly reject source-local files.
- Centralizes upload staging cleanup through the same owner-aware helper.
- Documents the distinction between source-local and cache-owned temps.

### Cons / risks / edge cases
- No new regression test is added in this commit; the datadir tests from commit 050 cover helper behavior rather than every upload caller.
- The helper's returned error is still discarded at these call sites at this point; commit 052 changes the local helper signature, but caller propagation must be checked separately.

---

## 052 — e0ea93ee3a7294c6270649fa21d61430f92bcc1b

**Message:** fix: return staged-file cleanup errors  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:44:38 UTC  
**Files:** backend/services/file/service.go, backend/services/file/service_cache_location_test.go.

### Code changes
- Changes discardStagedTemp from a void function to one returning the error from datadir.RemoveTempFile.
- Updates TestDiscardStagedTempLeavesFileWhenCustomCacheVolumeChanges to require a cleanup error when marker identity changes and to verify the file remains.
- Updates TestDiscardStagedTempRemovesFileWhenCacheIsValid to require successful cleanup and file removal.

### Root cause / motivation
The previous helper swallowed all cleanup errors. That concealed whether cleanup had succeeded or had deliberately refused because the cache volume changed. The commit message explicitly says to return staged-file cleanup errors.

### Status
**Error reporting improved at the helper boundary.** Callers can now inspect the cleanup result. This commit does not change all caller behavior automatically: callers that invoke discardStagedTemp as a standalone expression may still discard its returned error, so the propagation chain must be audited at each caller.

### Classification
**Error-handling improvement + regression-test strengthening.**

### Pros
- Makes cleanup failure observable to callers.
- Allows tests to assert the fail-closed refusal directly.
- Avoids falsely treating skipped cleanup as successful cleanup.

### Cons / risks / edge cases
- Returning an error is useful only when callers propagate, log or otherwise handle it; several deferred cleanup call sites may still ignore it.
- The commit does not change RemoveTempFile semantics.

---

## 053 — 7a744696234a9722b949dd6f288d434455c92caa

**Message:** fix: reject cache symlinks escaping the selected root  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:45:42 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
- Preserves the original lexical spelling of the cache root.
- Checks whether the requested source path is lexically inside either the configured cache spelling or its canonical form.
- Resolves the requested file path using EvalSymlinks. If a path that is lexically inside the cache resolves outside the canonical cache root, it returns an explicit error rather than ErrPathOutsideCache.
- If the path is not lexically inside and its resolved target is not inside the cache, it returns ErrPathOutsideCache so external-source fallback can proceed.
- If an external symlink resolves into the cache, it is accepted as cache-owned and opened beneath the cache root.

### Root cause / motivation
The initial OpenCacheFile implementation could resolve an in-cache symlink to an outside target and then classify it as an external path. openUploadSource would interpret ErrPathOutsideCache as permission to fall back to ordinary os.Open, potentially following a symlink from within the cache to arbitrary external content. The intended distinction is: outside-origin symlinks into the cache may be treated as cache-owned, but in-cache symlinks escaping the selected root must fail closed.

### Status
**Symlink escape classification corrected in the shown path-classification logic.** A lexically cache-owned path whose resolved target escapes the canonical root now returns an ordinary error and does not qualify for external fallback.

### Classification
**Security bug fix / symlink containment hardening.**

### Pros
- Prevents a cache symlink to an outside file from being downgraded into an external-file fallback.
- Retains support for an external symlink whose resolved target is inside the cache.
- Separates invalid in-cache paths from ordinary external sources.

### Cons / risks / edge cases
- Symlink resolution is a path-based precheck; the subsequent rooted open and parent-component validation remain essential to protect against changes after canonicalization.
- The behavior depends on reliably distinguishing lexical containment from resolved containment across operating systems.
- No test is added in this commit; the next commit refines classification order for an absent cache directory.

---

## 054 — a7fa6825327b09a6c83ee53f44e0b9e6cb4e4923

**Message:** fix: classify outside cache paths before resolving root  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:46:44 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
- Keeps cacheDirSpelled as the absolute configured cache-root spelling without immediately calling EvalSymlinks on it.
- First checks the requested source's lexical containment against that spelling.
- Resolves the requested source path before resolving the cache root.
- Only then canonicalizes the cache root. If the requested path is lexically within the cache, cache-root canonicalization errors are returned; if the requested path is an unrelated external path, the helper returns ErrPathOutsideCache.
- This avoids requiring the TDrive cache directory to exist before an unrelated external source can be classified.

### Root cause / motivation
Commit 049 canonicalized the cache root before deciding whether the caller's source path was external. If the cache directory did not yet exist, EvalSymlinks(cacheDir) failed and OpenCacheFile could return an error for an ordinary external path instead of the sentinel that tells upload code to use normal os.Open.

### Status
**External-path classification order corrected.** An unrelated existing external file can be recognized as outside without requiring a TDrive cache directory to have already been created. Cache-owned path errors remain errors rather than being silently sent through the external fallback.

### Classification
**Path-resolution bug fix / compatibility correction.**

### Pros
- Keeps ordinary external uploads functional when the app cache directory is not yet present.
- Preserves fail-closed behavior for lexically cache-owned paths.
- Narrows canonicalization work to cases where it is needed for ownership classification.

### Cons / risks / edge cases
- A lexically outside path whose symlink target resolves inside the cache still requires cache-root resolution and correct classification.
- A non-existent source path outside the cache is classified as external because EvalSymlinks fails; the subsequent normal os.Open will then report the actual missing-file error.
- This is a narrow ordering fix and does not replace the rooted open checks.

---

## 055 — a605df7012c0f2f5e5e9cbfdf9511335e7628adf

**Message:** ci: cancel superseded pull request runs  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 04:47:53 UTC  
**File:** .github/workflows/ci.yml.

### Code changes
Adds a GitHub Actions concurrency group combining workflow identity with pull-request number (or github.ref for non-PR events), and enables cancel-in-progress. A newer commit/event in the same group supersedes and cancels older validation runs.

### Root cause / motivation
The commit message and workflow comment state that newer commits on the same pull request supersede stale validation. The goal is to avoid spending CI capacity validating older PR heads after a newer head has been pushed.

### Status
**Workflow concurrency policy added.** GitHub Actions will cancel in-progress runs that share the configured group. This does not cancel unrelated PRs because their pull-request numbers produce different groups.

### Classification
**CI efficiency improvement / workflow configuration change.**

### Pros
- Reduces duplicate CI work for rapidly updated PR branches.
- Prioritizes validation of the newest PR head.
- Leaves runs for unrelated PRs in separate concurrency groups.

### Cons / risks / edge cases
- A run that is still useful for diagnosing an older commit can be cancelled when a newer commit arrives.
- Any workflow consumer expecting every historical PR commit to receive a complete run must account for cancellation.
- The YAML change itself does not provide a CI result; its behavior must be inferred from GitHub Actions concurrency semantics.

---

## 056 — ca563f117c660e7df4fc685edf9769b8ded53e19

**Message:** fix: preserve thumbnail cache entries on volume loss  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 05:02:47 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- In GetLimited, separates the open-entry error check from selected-volume validation. Immediately after a successful open, it defers file.Close before the subsequent volume check. If the volume becomes unavailable, the function returns without leaking the opened descriptor.
- In Has, separates a missing/invalid entry path from a transient cache-volume validation failure. A real entry-check error still removes the stale index entry; a volume-validation failure now returns false without forgetting the index.
- Adds TestCacheHasPreservesIndexWhenVolumeValidationFailsAfterPathCheck. The test sets the validator to fail only on the validation after the path check, expects Has to return false while the volume is unavailable, then restores validation and asserts Has and Get can still read the same indexed entry.

### Root cause / motivation
The prior GetLimited combined open and post-open volume validation in one conditional before registering file.Close, so a volume failure after a successful open could return with the descriptor left open. In Has, a temporary volume-validation failure was treated like an absent/broken file and removed the index entry even though the entry remained on disk. The commit corrects both transient-volume-loss behaviors.

### Status
**Descriptor lifetime and index-preservation corrections applied.** The descriptor is closed on every return after a successful open, and a transient volume-validation failure no longer destroys in-memory index state. A focused recovery test is added.

### Classification
**Bug fix + resource-lifetime fix + cache consistency improvement + regression test.**

### Pros
- Prevents a leaked file descriptor when volume validation fails after a successful thumbnail open.
- Preserves LRU/index metadata during temporary volume loss.
- Allows cache reads to recover after the same volume becomes available again.
- The test distinguishes actual entry absence from temporary cache-volume unavailability.

### Cons / risks / edge cases
- Has deliberately returns false while the volume is unavailable even though the indexed entry remains present; callers must interpret false as “not currently accessible,” not proof of cache miss.
- The test covers one validator-call timing, not every possible mount/unmount sequence.
- The test was inspected but not executed during this documentation audit.

---

## Checkpoint after commit 056

- **Diffs reviewed:** 56 / 522.
- **Last audited SHA:** ca563f117c660e7df4fc685edf9769b8ded53e19.
- **Next commit SHA:** 7690ab93eeecdd059b9e1bc879466dd197e60a13 — reject cache symlinks into persistent data.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 57–522 remain unaudited.


---

## 057 — 7690ab93eeecdd059b9e1bc879466dd197e60a13

**Message:** fix: reject cache symlinks into persistent data  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 05:57:49 UTC  
**Files:** backend/daemon/server.go, new backend/datadir/cache_location.go, backend/datadir/datadir_test.go, docs/architecture/cache-storage.md, internal/app/cache_location.go.

### Code changes

**Shared preference loader**
- Adds a shared cache preference filename constant and JSON preference model in backend/datadir/cache_location.go.
- Adds LoadCustomCacheLocation for desktop platforms. It reads the persisted cache-location.json from TDrive's persistent data directory, parses the selected base and marker, and installs the explicit custom-cache override before validating the selected volume.
- Verifies the selected base exists as a real directory, canonicalizes it and checks that it is not overlapping persistent application data.
- Checks the TDrive cache child. If it is a symlink, it resolves the target and rejects it; if the target overlaps persistent application data, the function explicitly clears the override to prevent using the unsafe location. Non-directory or symlink cache roots are rejected.
- Validates the marker and retains the canonical custom-cache base on success.
- Mobile platforms return without loading this desktop-specific preference.

**Daemon and desktop integration**
- Calls LoadCustomCacheLocation during CLI daemon startup before constructing the core engine. If loading fails, the daemon warns but retains fail-closed behavior for a configured unavailable volume rather than silently switching to the OS cache.
- Replaces the desktop app's duplicated preference parsing/marker handling with the shared datadir loader, then retains a desktop-specific writable-base validation step.
- Adds tests for loading a saved preference, retaining an unavailable-volume override, rejecting marker mismatch, rejecting data-directory overlap, rejecting a cache-child symlink into persistent data, and rejecting a symlinked base.
- Updates architecture documentation to state that the GUI backend and standalone CLI daemon load the same preference.

### Root cause / motivation
Before this commit, cache preference loading was implemented inside the desktop application. The standalone CLI daemon could construct the backend without loading the user's saved cache choice, and therefore could use a different cache root. The commit also hardens against a cache directory symlink that redirects disposable cache operations into the persistent application-data tree.

### Status
**Shared loader and daemon integration added.** GUI and CLI now share cache preference loading. Tests cover the stated data-overlap and symlink scenarios. The code retains a valid selected override on ordinary unavailable-volume errors; it deliberately clears the override for certain unsafe persistent-data overlap cases so the app can use a non-overlapping default cache.

### Classification
**New shared backend capability + correctness/security fix + tests + architecture documentation.**

### Pros
- Keeps GUI and CLI daemon cache selection consistent.
- Makes persistent-data overlap checks part of the shared backend rather than only desktop startup.
- Preserves fail-closed behavior for an unavailable selected removable volume.
- Adds tests for marker mismatch, overlap and symlinked paths.

### Cons / risks / edge cases
- The preference is read with os.ReadFile without an explicit size cap in this commit; commit 067 later bounds and pins persisted preference access.
- Some invalid-preference branches clear the override, while unavailable-volume branches preserve it. This is a meaningful fallback-policy distinction, not a uniform “all errors fail closed” behavior.
- The daemon only warns on load error and continues startup; cache-dependent operations must continue to fail safely when the selected override remains active but unavailable.
- The shared loader skips Android and iOS; mobile preference semantics are intentionally not changed here.

---

## 058 — 09fe768f0ba0492f92a46aae7ba2a54a19b60958

**Message:** test: compare canonical cache paths on Windows  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 06:10:17 UTC  
**File:** internal/app/cache_location_test.go.

### Code changes
Changes the legacy-preference fail-closed test to compare the loaded cache base using canonicalTestPath rather than filepath.Abs. The assertion now accounts for platform-specific path canonicalization before comparing the expected base with datadir.CacheBase.

### Root cause / motivation
The commit message identifies Windows path canonicalization. A path that is absolute but not canonical may differ in casing, volume spelling or alias resolution from the actual stored cache base. The old test could fail on Windows even when the implementation correctly canonicalized the preference.

### Status
**Test portability corrected.** No production behavior changes.

### Classification
**Cross-platform test fix.**

### Pros
- Makes the assertion compare like-for-like canonical paths.
- Reduces Windows-only false failures caused by path spelling.

### Cons / risks / edge cases
- The commit changes only one test assertion.
- It does not add a new Windows runtime behavior check beyond the canonical path assertion.

---

## 059 — 862b1bbe5af3b5dab6bf7c2b0615d07ae05eec3d

**Message:** fix: fail closed on invalid cache preference  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 06:28:05 UTC  
**Files:** backend/datadir/cache_location.go, backend/datadir/datadir_test.go.

### Code changes
- Changes LoadCustomCacheLocation to distinguish an absent preference from a present but unreadable preference. If ReadFile reports not-exist, it checks Lstat; only a truly absent path selects the OS-default behavior. A dangling symlink or another present-but-unreadable path is treated as invalid.
- Calls failClosedCacheLocationPreference for a present preference that cannot be read, is malformed JSON, or has an empty base.
- Adds failClosedCacheLocationPreference, which sets a deliberately unusable custom-cache override using the preference-file path itself as the base and an empty marker. That makes later CacheDir resolution fail instead of silently using the system cache.
- Adds TestLoadCustomCacheLocationFailsClosedForMalformedPreference and TestLoadCustomCacheLocationKeepsDefaultWhenPreferenceIsAbsent.

### Root cause / motivation
A missing cache preference legitimately means “use the OS cache.” A present but unreadable, dangling or malformed preference is different: silently treating it as absent can redirect cache writes to the system volume even though the user previously selected a custom volume. The commit distinguishes these states and chooses fail-closed behavior for the invalid-present case.

### Status
**Malformed/unreadable preference fallback addressed for the shown cases.** Truly absent preferences preserve default behavior; a present preference that cannot be trusted installs an unusable override and returns an error. The new tests cover malformed JSON and absence.

### Classification
**Fail-closed configuration bug fix + helper + regression tests.**

### Pros
- Prevents a damaged or dangling preference from silently restoring OS-default cache writes.
- Explicitly preserves default behavior when no preference has ever been created.
- Provides tests that distinguish absence from corruption.

### Cons / risks / edge cases
- The deliberately invalid override uses the preference-file path as though it were a cache base. This is a fail-closed sentinel technique, but error messages may describe a file as a selected cache directory.
- The new tests do not cover every read failure such as permissions, I/O errors or all dangling-symlink cases.
- The shared preference read remains unbounded until commit 067.

---

## 060 — f6df02b7d0ff5ef37522c455f7a5eed259c3c8bc

**Message:** fix: preserve thumbnail index during volume loss  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 06:32:36 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Replaces direct LRU/index deletion after entry lookup errors in GetLimited and Has with forgetIfAvailable.
- Adds forgetIfAvailable, which first revalidates the cache directory and only forgets the indexed key if the selected volume is still available.
- Adds TestCachePreservesIndexWhenVolumeDisappearsDuringPathLookup. It exercises both Has and GetLimited, moves the selected cache directory away while a path lookup is about to occur, places an empty replacement at the configured path, and makes the validator report volume loss. It then restores the original directory and verifies the cached bytes remain readable.

### Root cause / motivation
A path lookup can return not-exist when the selected volume has disappeared and an empty mount-point replacement is visible. The previous lookup-error path could then remove the key from the in-memory index even though the entry still existed on the selected filesystem. This commit makes index invalidation conditional on the selected cache volume still being valid.

### Status
**Transient-volume-loss index deletion addressed in the changed GetLimited/Has paths.** The regression test covers missing paths caused by simulated volume replacement and recovery after the original volume is restored.

### Classification
**Cache consistency bug fix + regression test.**

### Pros
- Prevents temporary volume unavailability from being recorded as a permanent cache miss.
- Preserves LRU/index metadata for later recovery.
- Adds deterministic tests for both Has and GetLimited.

### Cons / risks / edge cases
- The helper still removes the key when the volume validates but the underlying file is genuinely absent; callers must keep the validator authoritative.
- A lookup can race with a concurrent Put replacing the same key; commit 061 later adds an index-entry identity check so a failed older lookup cannot erase the new entry.
- The new test simulates directory relocation rather than a physical removable-volume event.

---

## 061 — 97d8a6be22890f094a965f69cf8a07fe10e0ab78

**Message:** fix: preserve concurrent thumbnail cache replacements  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 06:37:01 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- In GetLimited, captures the current list.Element pointer for the key while holding the cache mutex, then passes it into forgetIfAvailable whenever a lookup fails.
- In Has, similarly captures the indexed list element before releasing the mutex.
- Changes forgetIfAvailable to require a non-nil expected list element, revalidate the selected volume, then reacquire the mutex and remove the key only if the map still contains the exact same list.Element pointer.
- Adds TestCacheDoesNotForgetConcurrentReplacementAfterLookupFailure, exercising Has and GetLimited. The test pauses stale-entry cleanup after the validator call, publishes a replacement value with Put, releases the paused lookup, and checks the replacement remains retrievable.

### Root cause / motivation
Commit 060 prevented index deletion when the volume was unavailable, but a second concurrency case remained: a lookup can observe a missing old file, pause, and then race with Put publishing a new file under the same key. If cleanup later removes the key by name only, it can erase the new entry from the in-memory index. The pointer comparison prevents the stale lookup from deleting a newer index entry.

### Status
**Concurrent replacement/index invalidation race addressed in the shown paths.** The index entry is removed only if it is still the exact entry observed by the failed lookup. Tests cover Has and GetLimited with a concurrent Put replacement.

### Classification
**Concurrency bug fix + race regression tests.**

### Pros
- Prevents stale lookup cleanup from deleting a newer value published under the same cache key.
- Makes invalidation conditional on both volume availability and in-memory entry identity.
- Adds a deterministic synchronization-based test for the race.

### Cons / risks / edge cases
- The correctness relies on capturing the list.Element while holding the mutex and comparing it under the mutex when forgetting.
- The new test uses channels/atomics to coordinate one interleaving; it is not a substitute for running the Go race detector or broader stress tests.
- No cache filesystem behavior changes for the successful lookup path.

---

## 062 — 89451e335dccc1f5bf4e877496b9bed58ab070cf

**Message:** fix: rebuild thumbnail index after interrupted publication  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 06:54:08 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Adds an indexDirty flag to the thumbnail Cache state.
- Marks the index dirty when Put has published or may have published a file but subsequent selected-volume validation, entry inspection or accounting fails.
- Adds markIndexDirty, which sets the flag under the cache mutex.
- Changes Put's deferred active-writer accounting: when the last active Put finishes and indexDirty is set, it calls ensureInitLocked to rebuild.
- Changes ensureInitLocked to return while writers are active and to rebuild from disk when indexDirty is true. It clears the old map/LRU/byte counters, scans the selected cache root again, and repopulates the index after active writers have finished.
- Resets indexDirty when Clear succeeds or when initialization finds the root unavailable in the relevant branch.
- Adds TestCacheReindexesEntryPublishedBeforeVolumeDisappears, which triggers volume loss after the file is published but before the Put call can finish. It asserts Put reports the loss, the published file remains, and Has/Get can recover the entry after the volume is restored.

### Root cause / motivation
A Put may successfully publish a cache file through an opened root, then detect that the selected volume became unavailable before it can update in-memory accounting. If the file is left safely on disk but the index never learns about it, the cache can contain an unindexed entry until restart. The dirty flag schedules a rebuild once concurrent writers are no longer active.

### Status
**Interrupted-publication index recovery added.** The code marks the index dirty on the relevant post-publication failure paths and rebuilds after active writers complete. The regression test covers a volume-loss event immediately after publication and verifies recovery after remount.

### Classification
**Cache consistency bug fix + index-recovery mechanism + regression test.**

### Pros
- Prevents safely published cache files from remaining invisible to the in-memory index after volume loss.
- Waits for active writers to finish before scanning so the rebuild does not mistake their live temp files for crash residue.
- Resets accounting and reconstructs it from the on-disk cache.
- Adds a focused regression test.

### Cons / risks / edge cases
- Rebuilding can be more expensive than updating one entry; it is restricted to the recovery path.
- The recovery depends on the selected volume becoming valid again before ensureInitLocked scans.
- Concurrent writer interactions, Clear, and indexDirty transitions need race-detector/test coverage beyond the single test added here.
- The cache can report an error to the Put caller even though the file was successfully published; callers must treat the file as possibly present after an error.

---

## 063 — 14d8dfa7b9dd3d88622f3c68a99adea358dfda9e

**Message:** fix: pin roots for thumbnail cache hits  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 07:01:53 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Changes Has to open a pinned thumbnail-cache root before checking the entry, instead of doing a path-based check and then opening a root only for the timestamp update.
- Validates every intermediate shard parent through checkEntryParentOnRoot, checks the final entry with root.Lstat, and requires it to be a regular file.
- Keeps the opened root for the timestamp update, using touchFileOnRoot on the same root and verified file metadata.
- Reorders ensureInitLocked's early-return checks so an already initialized, clean index can return without calling checkDir there; dirty/uninitialized state still validates the cache and waits for active writers.
- Updates existing validator-call-count expectations and concurrent replacement test synchronization to account for the additional validation calls while Has pins its root.
- Adds TestCacheHasRejectsVolumeLossWhilePinningRoot, simulating replacement at the final root-validation step and checking Has does not report a hit from the replacement mount-point directory; after restoring the original root, Get still recovers the entry.

### Root cause / motivation
Has previously used a path-based Lstat to report a cache hit, then opened a root only after that lookup for timestamp updates. A mount could disappear between checks and a coincidental file at the old mount-point path could be mistaken for the selected cache entry. This commit pins the root before reporting the hit and uses that same root for the metadata update.

### Status
**Pinned-root lookup added to Has.** The new test covers a volume loss while opening/pinning the root and confirms Has does not report a hit from the replacement path. The ensureInitLocked change also avoids unnecessary validation on the already-initialized clean-index fast path.

### Classification
**Filesystem-safety bug fix + cache-hit correctness improvement + regression test.**

### Pros
- Prevents a path-based hit check from reading metadata from the wrong filesystem after a mount change.
- Uses one pinned root for entry inspection and access-time updates.
- Preserves index recovery behavior while avoiding unnecessary checkDir work for a clean initialized index.

### Cons / risks / edge cases
- Has can now fail to report a hit if the selected volume becomes unavailable at any point while pinning; this is the intended fail-closed result.
- The helper's validator call count changed, which required updates to timing-sensitive tests; future refactors must avoid brittle reliance on exact invocation counts where possible.
- GetLimited already opens the file descriptor; this commit specifically closes the remaining path-based lookup gap in Has.

---

## 064 — a1a975726e6bfe20307e166092ae588619b88351

**Message:** fix: pin cache eviction to selected volume  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 07:13:28 UTC  
**Files:** .github/workflows/ci.yml, backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Adds backend/datadir and backend/thumbnail to the CI workflow's targeted Go test package list.
- Changes checkEntryParentOnRoot to preserve os.ErrNotExist context when a parent directory is missing rather than mapping every parent failure to a generic symlink/non-directory error.
- Reworks removeLocked to openPinnedRoot before deciding whether a key is missing. It inspects parent components and the entry relative to the opened root.
- If a parent or final entry is genuinely absent on the pinned selected filesystem, it closes the root and removes the stale index entry. If root opening or another validation/inspection step fails, it preserves the index and returns false.
- For the test removeFile seam, it checks entry identity and the selected volume before calling the injected remover. Production removal delegates to removeFileIfSameOnRoot using the same opened root.
- Adds TestCacheRemoveLockedPreservesIndexWhenVolumeDisappearsDuringLookup. It replaces the public path during the initial validation, then verifies eviction returns false and leaves the index entry intact; after restoring the selected directory, Get can read the entry again.

### Root cause / motivation
Eviction previously performed a cache check and then path-based lookup/removal. When the volume disappears, an ENOENT or empty replacement path can be mistaken for a genuinely missing entry and the cache index can be discarded. This change pins the selected root before classifying absence and only forgets entries when absence is confirmed on that root.

### Status
**Eviction is now rooted to the selected volume in the changed removeLocked path.** A transient root/volume failure returns false and preserves the index; a genuine missing entry inside a valid pinned root can be forgotten. A regression test covers a disappearing selected volume during eviction. CI also explicitly runs datadir and thumbnail packages.

### Classification
**Filesystem-safety bug fix + cache consistency fix + test coverage/CI improvement.**

### Pros
- Stops path replacement or unmount from making eviction delete an unrelated file or forget a still-existing selected-volume entry.
- Uses one pinned root for parent validation, entry inspection and deletion.
- Distinguishes genuine missing entries from volume-validation failures.
- Adds the thumbnail/datadir packages to the targeted test matrix.

### Cons / risks / edge cases
- Eviction returns false on ambiguous filesystem errors, potentially retaining entries longer than the configured budget until a later valid pass.
- The test-only removeFile callback remains a pathname-based seam, but it is guarded by opened-root identity checks before invocation.
- The code closes the root manually along multiple branches; future changes should preserve close-on-all-paths behavior.
- The test simulates path replacement and validator failure; it does not prove every physical filesystem failure mode.

---

## Checkpoint after commit 064

- **Diffs reviewed:** 64 / 522.
- **Last audited SHA:** a1a975726e6bfe20307e166092ae588619b88351.
- **Next commit SHA:** 89c1dacc74261c5625b19e8f217fafef1d449e46 — guard thumbnail eviction against unindexed replacements.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 65–522 remain unaudited.


## 065 — 89c1dacc74261c5625b19e8f217fafef1d449e46

**Message:** fix: guard thumbnail eviction against unindexed replacements  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:15:58 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Extends the thumbnail cache index entry with fileInfo os.FileInfo to remember the identity of the on-disk file represented by that LRU entry.
- When Put publishes a file and updates the index, it stores the observed file metadata in the entry.
- During startup index construction, it stores each discovered file's metadata too.
- In removeLocked, retrieves the current indexed entry and refuses eviction if the entry has no file identity. After opening/pinning the cache root, it checks the actual entry is a regular file and os.SameFile with the indexed fileInfo before deletion.
- Adds TestCacheEvictionDoesNotRemoveConcurrentUnindexedReplacement. It pauses a Put after its new file has replaced the on-disk cache entry but before the in-memory index update. A second Put tries to evict the old index entry to make room; eviction must refuse and the second Put returns ErrCacheFull. After the first Put finishes, the new value remains available and the competing item was not published.

### Root cause / motivation
The index could still describe an older file generation while a concurrent Put had already replaced the file at the same key on disk. A budget-driven eviction based only on the key could delete the newer unindexed replacement. The commit binds each index entry to the filesystem identity it represents.

### Status
**Concurrent unindexed-replacement eviction is guarded.** Eviction now requires the current on-disk regular file to match the file identity captured in the current index entry. The test exercises the replacement-before-index-update race.

### Classification
**Concurrency bug fix + filesystem identity tracking + regression test.**

### Pros
- Prevents an older LRU entry from authorizing deletion of a newer file generation.
- Keeps the disk object and in-memory index generation tied together.
- Makes eviction fail safely when an entry has no recorded identity.

### Cons / risks / edge cases
- Entries without recorded fileInfo cannot be evicted through this path; they need to be rebuilt/reindexed before removal can proceed. Startup index reconstruction stores identity for discovered entries.
- os.FileInfo is retained in the LRU, so identity semantics depend on the platform's SameFile implementation.
- Under concurrency, a Put can be rejected with ErrCacheFull while a prior replacement has not yet completed index accounting. This is preferable to deleting an unindexed value but can temporarily reduce cache availability.

---

## 066 — e3a8c582b4531c3076f370a3bd8419470be17d0c

**Message:** fix: atomically replace cache location preference on Windows  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:19:01 UTC  
**Files:** internal/app/cache_location.go, new internal/app/cache_location_replace_other.go, new internal/app/cache_location_replace_windows.go, internal/app/cache_location_test.go.

### Code changes
- Replaces saveCacheLocation's platform-specific sequence (remove the destination first on Windows, then rename) with a single replaceCacheLocationFile helper.
- Adds a non-Windows implementation that uses same-directory os.Rename to atomically replace the preference file.
- Adds a Windows implementation that converts both paths to UTF-16 and calls windows.MoveFileEx with MOVEFILE_REPLACE_EXISTING and MOVEFILE_WRITE_THROUGH.
- Removes the previous runtime import and the Windows remove-before-rename branch.
- Adds tests verifying successful replacement of an existing preference and that a failed replacement from a missing source leaves the old preference content intact.

### Root cause / motivation
The previous Windows path removed the old preference file before attempting to rename the new one. If the process crashed or rename failed after the removal, the persisted cache selection could be lost, causing the next launch to use the OS-default cache. The commit message explicitly identifies atomic Windows replacement as the goal.

### Status
**Windows replacement gap addressed by a platform-specific replace operation.** The existing file is no longer deleted before attempting the new file replacement. The tests assert both successful replacement and preservation of the previous file on failure.

### Classification
**Cross-platform correctness fix + persistence reliability improvement + regression tests.**

### Pros
- Avoids a gap where no valid cache-location preference exists after failed replacement.
- Requests write-through behavior for the Windows replacement operation.
- Keeps the non-Windows same-directory rename path straightforward.
- Adds direct success and failure-path tests.

### Cons / risks / edge cases
- The Windows helper relies on MoveFileEx and same-volume/same-directory semantics; the temporary file must remain beside the destination for replacement.
- The test is platform-compiled and executed only when the relevant platform CI job runs; this audit did not run it.
- The replacement primitive protects the preference update, not every other file write in the cache subsystem.

---

## 067 — 67f905150160293041f877fcb1fef00d58049fb6

**Message:** fix: bound and pin persisted cache preferences  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:20:47 UTC  
**Files:** backend/datadir/cache_location.go, backend/datadir/datadir_test.go.

### Code changes
- Adds maxCacheLocationPreferenceBytes = 4 KiB.
- Replaces unbounded os.ReadFile with a staged read:
  - Lstat the preference path and require a regular file.
  - Require a positive size no greater than 4 KiB.
  - Open the file, stat the descriptor, and compare it to the Lstat result using os.SameFile.
  - Read through io.LimitReader with a 4 KiB + 1 bound.
  - Close the descriptor and join read/close errors.
  - Lstat again and require that the path still names the opened regular file.
  - Reject the payload if its actual read length exceeds 4 KiB.
- Any invalid, unreadable, replaced, symlinked, empty or oversized preference activates failClosedCacheLocationPreference rather than enabling silent OS-default fallback.
- Adds tests for oversized preference rejection and symlinked preference rejection.

### Root cause / motivation
Commit 057 moved preference parsing to the shared datadir loader and used os.ReadFile without a size limit. A corrupted or replaced preference could therefore cause an unbounded allocation. The file also contains the user's selected cache path and marker, so it must not be silently redirected to a symlink or replaced file between metadata inspection and reading.

### Status
**Preference size and file-identity checks implemented.** The loader now bounds input to 4 KiB, requires a regular file, pins it through an open descriptor, and checks path identity before and after reading. New tests cover oversized input and symlink rejection.

### Classification
**Security/resource-exhaustion fix + filesystem-race hardening + regression tests.**

### Pros
- Caps preference parsing allocation and input size.
- Rejects preference symlinks and non-regular files.
- Checks the file descriptor against the path before and after reading.
- Preserves fail-closed behavior when a present preference cannot be trusted.

### Cons / risks / edge cases
- The 4 KiB limit is a format contract; future preference fields or longer paths must fit within it or deliberately revise the limit.
- The code uses Lstat/Open/SameFile/re-Lstat rather than an opened-root-relative config directory API; later edits should be checked for any residual parent-directory substitution risk.
- No tests were executed during this documentation audit.

---

## 068 — 052c31802e4ab1200173512c3af1af8601af0b57

**Message:** fix: install updater from pinned verified payload bytes  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:28:13 UTC  
**Files:** backend/updater/download.go, backend/updater/service.go, backend/updater/service_test.go.

### Code changes

**Verified staging helper**
- Adds stageVerifiedPayloadFromCache(dir, name, installDir, wantSize, wantSHA, validate).
- Rejects invalid payload names and missing/invalid expected size or checksum.
- Opens the updater cache through openValidatedCacheRoot, checks the payload is a regular file of the expected size, opens it relative to the pinned root, and verifies descriptor/entry identity.
- Revalidates the selected cache volume after opening the source.
- Creates a private temporary staging file beside the install target.
- Copies from the opened source descriptor into the temp through io.MultiWriter while computing SHA-256, with a size+1 read limit. It rejects a wrong byte count or checksum.
- Revalidates the selected volume after copying and rechecks that the payload name still identifies the originally opened source file.
- Syncs and closes the staged file, then checks the staging path still identifies the exact temp file before returning its path and metadata.
- Adds removeStagedPayloadIfSame to delete only the private staging file originally created, not an arbitrary replacement at the same pathname.

**Installer integration**
- Changes Service.Install to stage the verified bytes from the pinned cache descriptor beside the install target and pass that staged path to Installer.Install.
- Preserves the existing PhaseReady state and sets the error stage to cache when staging fails because the selected cache volume is unavailable.
- Defers cleanup of the staged private payload after the installer returns.

**Tests**
- Extends fakeInstaller with an installHook.
- Updates the full lifecycle test to assert that the installer receives a private verified staging file beside its target and that the temp is removed afterward.
- Adds TestInstallUsesPinnedVerifiedPayloadWhenCachePathIsReplaced. The hook replaces the cache directory after staging, creates an unrelated payload at the old path, and confirms that the installer reads the verified staged bytes while the replacement remains unchanged.

### Root cause / motivation
Commit 048 pinned payload verification to the opened cache root but handed the original cache pathname to the platform installer. Between final verification and the installer opening that path, a removable volume could disappear and the same pathname could identify an unrelated underlying file. This commit stages a checksum-verified copy from the pinned descriptor onto the installation target's filesystem and gives the installer that local copy instead.

### Status
**The verified-payload-to-installer path is materially hardened.** The installer no longer needs to reopen the removable-cache pathname; it receives a private local staging file whose copied bytes were checked against expected size and SHA-256. The regression test explicitly replaces the cache path after the copy and verifies that the installer still sees the verified bytes.

### Classification
**Security/correctness bug fix + installer data-flow change + helper/refactor + regression test.**

### Pros
- Closes the previously identified time-of-check/time-of-use gap between cache verification and installer path opening.
- The copy originates from an open descriptor rooted in the validated cache volume.
- Checks the copied byte count and hash, not just the source metadata.
- Stages beside the install target to avoid crossing filesystems during final install handoff.
- Cleans only the exact staging file that was created.

### Cons / risks / edge cases
- Requires temporary disk space beside the installation target, potentially as large as the update payload.
- The install directory must be writable before installation can proceed; failure to create staging blocks the install.
- Cleanup is best-effort and identity-checked; an interrupted process can leave a verified staging temp behind for later cleanup.
- The helper verifies the staged file path identity but still returns a pathname to the installer; the path is now local staging rather than the selected removable cache, which removes the original mount-point substitution risk but still assumes the install directory is not concurrently controlled by an attacker.
- No test suite was executed during this documentation audit.

---

## 069 — a6b8fd0e3a6052de4c41e87c44caf2d3206cb109

**Message:** fix: preserve verified updater staging during Linux install  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:29:42 UTC  
**Files:** backend/updater/download.go, backend/updater/install.go, backend/updater/install_linux.go, backend/updater/service_test.go.

### Code changes
- Introduces verifiedPayloadStagingPrefix as a distinct filename prefix for the checksum-verified temp produced before installer handoff. It is separate from the installer's internal stagingPrefix.
- Changes stageVerifiedPayloadFromCache to create its temp using the new verified prefix.
- Refactors removeStaging into a wrapper around removeStagingExcept(dir, preserve).
- Adds removeStagingExcept, which removes stale entries with either the ordinary installer staging prefix or the verified-payload prefix, except the one basename explicitly preserved by the caller.
- Changes the Linux installer to call removeStagingExcept while preserving filepath.Base(payload), then creates its own installer staging directory and copies/unpacks from the verified temp.
- Updates the lifecycle test to assert the new dedicated verified payload prefix.

### Root cause / motivation
The Linux installer begins by clearing old staging artifacts in the installation directory. The new verified payload is deliberately staged beside the install target before Installer.Install is called, so the old cleanup routine would delete the active verified input before the Linux installer copied it into its own staging directory. This commit makes staging cleanup preserve the active input while still deleting stale files.

### Status
**Linux verified-input cleanup collision fixed for the changed installer.** The active verified payload is exempted from stale staging cleanup; stale entries under both prefixes remain eligible for removal.

### Classification
**Platform-specific updater bug fix + staging lifecycle refactor.**

### Pros
- Prevents Linux install cleanup from deleting the just-verified update before it is consumed.
- Gives verified input a distinct prefix from installer working staging.
- Preserves cleanup of stale files from previous processes.

### Cons / risks / edge cases
- The preserve argument is a basename; callers must pass the correct file from the expected install directory.
- The helper's ReadDir/RemoveAll cleanup remains pathname-based and should be constrained by the trusted install-directory model.
- At this commit only Linux uses removeStagingExcept; other platforms are updated in commit 072.

---

## 070 — dfd1f537209530195db74eddc7890e0de4e64fa4

**Message:** test: import fmt for updater mount-race regression  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:30:11 UTC  
**File:** backend/updater/service_test.go.

### Code changes
Adds the fmt import to service_test.go. The newly added installer-path replacement test uses fmt.Errorf in its hook when simulating failures during cache-directory relocation and replacement-file creation.

### Root cause / motivation
The test introduced fmt.Errorf calls but the package import was missing.

### Status
**Build/test import correction applied.** No production logic or test assertions change.

### Classification
**Build/test fix / import-only correction.**

### Pros
- Completes the test's import requirements.

### Cons / risks / edge cases
- No runtime behavior change.
- Does not prove that the new mount-race test passes.

---

## 071 — 0a29386d45d6b150e1020b18a5f303846906fe32

**Message:** style: sort updater test imports  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:30:29 UTC  
**File:** backend/updater/service_test.go.

### Code changes
Reorders standard-library imports in service_test.go so errors precedes fmt and strings precedes sync according to the project's import-formatting convention.

### Root cause / motivation
The preceding patch added fmt and strings to the test file; this commit normalizes their ordering.

### Status
**Formatting-only change completed.** No behavior or test logic changes.

### Classification
**Style / import formatting.**

### Pros
- Keeps the import block conventionally ordered.

### Cons / risks / edge cases
- No functional or test coverage changes.

---

## 072 — 9606f6a750e415a7acedbaecaec20306967d36c6

**Message:** fix: preserve verified payload through platform staging cleanup  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:31:24 UTC  
**Files:** backend/updater/install_darwin.go, backend/updater/install_test.go, backend/updater/install_windows.go.

### Code changes
- Changes the macOS installer to call removeStagingExcept(parent, filepath.Base(payload)) before recreating its own staging directory, rather than unconditionally removing its staging tree.
- Changes the Windows installer similarly: it removes stale staging artifacts but preserves the active verified-payload basename before extracting the update.
- Adds TestRemoveStagingExceptPreservesActiveVerifiedPayload. The test creates an active verified temp, a stale verified temp, a stale installer staging directory with nested content, and an unrelated keep.txt. It checks that the active temp remains byte-identical, stale entries are removed, and unrelated content is preserved.

### Root cause / motivation
Commit 069 fixed Linux, but macOS and Windows installer entry points also cleared staging content before consuming the new verified payload. Without the same exception, they would delete the active verified copy before copying/extracting it into platform-specific staging.

### Status
**The active verified input is preserved across the macOS and Windows cleanup paths shown.** The common test checks that the active payload survives while stale staging artifacts are deleted and unrelated files remain. The Linux path was changed in commit 069.

### Classification
**Cross-platform updater bug fix + shared cleanup helper integration + regression test.**

### Pros
- Applies the active-payload exception across Linux, macOS and Windows installers.
- Keeps stale staging cleanup while retaining the file currently being installed.
- Tests active verified input, stale files/directories and unrelated-file preservation.

### Cons / risks / edge cases
- removeStagingExcept uses pathname-based ReadDir and RemoveAll inside the install directory; safety relies on the installer target directory being trusted and the preserved basename being correct.
- The test covers the shared cleanup helper rather than invoking every platform-specific installer implementation.
- Tests were inspected but not executed in this documentation audit.

---

## Checkpoint after commit 072

- **Diffs reviewed:** 72 / 522.
- **Last audited SHA:** 9606f6a750e415a7acedbaecaec20306967d36c6.
- **Next commit SHA:** c8605dc8d7d93534be268d7e0e2e7393eeb1c4ff — preserve verified updates when local staging fails.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 73–522 remain unaudited.


---

## 073 — c8605dc8d7d93534be268d7e0e2e7393eeb1c4ff

**Message:** fix: preserve verified updates when local staging fails  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:32:47 UTC  
**Files:** backend/updater/download.go, backend/updater/service.go, backend/updater/service_test.go.

### Code changes
- In stageVerifiedPayloadFromCache, classifies a genuinely missing payload entry as ErrChecksumMismatch at initial Lstat, source open, post-open identity check, and post-copy recheck. Other filesystem errors retain contextual I/O errors instead of being indiscriminately wrapped as checksum mismatches.
- Makes changed file identity explicitly wrap ErrChecksumMismatch, distinguishing content/path integrity failures from local staging I/O failures.
- Changes Service.Install error handling:
  - If staging returns ErrChecksumMismatch while the cache directory still validates, it removes the bad cached payload, clears the current payload path, returns the state to PhaseAvailable, resets downloaded byte accounting, and records an install-stage user error.
  - For other staging failures, it preserves PhaseReady and the downloaded payload. If the selected cache itself is unavailable, it reports a cache-stage error; if the cache remains available, it reports the local install/staging error.
- Adds TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable. It downloads and verifies an update, points the installer target at a missing parent directory, runs Install, and requires the service to retain PhaseReady and keep the verified cache payload while returning an error.

### Root cause / motivation
Commit 068 stages the verified update beside the install target. That makes the update safer from removable-cache path substitution, but it introduces a distinct failure point: the target/install volume may be unavailable or unwritable even while the verified cache payload remains intact. Treating every staging error as a bad download would discard a valid update and force a redownload. This commit separates integrity failure from local staging failure.

### Status
**Verified-payload retention added for local staging failures.** A checksum/identity failure while the cache is still available invalidates the cached payload; a local staging failure leaves the verified download ready for retry. The initial test setup is refined in commit 075 and its target-loss timing refined in commit 077.

### Classification
**Updater correctness fix + error classification + state-machine behavior change + regression test.**

### Pros
- Avoids discarding a verified update when the install target directory is temporarily unavailable.
- Separates payload integrity errors from local target/staging errors.
- Keeps user-visible state at PhaseReady when retrying the install is meaningful.
- Adds a regression test for this state transition.

### Cons / risks / edge cases
- The caller must preserve the distinction between ErrChecksumMismatch and other I/O errors; future changes that wrap all failures as checksum mismatches could reintroduce the bug.
- Cache-validation failure and local target failure produce different ErrorStage values and must remain correctly surfaced in the UI.
- The first version of the new test mutates the fake install target after Service.Check even though the service snapshots the target; commit 075 moves the setup before Check, and commit 077 later changes the timing to simulate target loss after Check.

---

## 074 — bba6a1885ed5f00097892fc75fb3bd81f882ba5b

**Message:** style: align updater staging constants  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:34:55 UTC  
**File:** backend/updater/install.go.

### Code changes
Aligns the spacing of the previousSuffix, stagingPrefix and verifiedPayloadStagingPrefix constant declarations. No names, values, control flow or behavior change.

### Root cause / motivation
The commit message explicitly identifies a formatting adjustment to the updater staging constants introduced in preceding commits.

### Status
**Formatting-only change completed.** No functional fix or regression.

### Classification
**Style / formatting.**

### Pros
- Keeps the constant block consistently formatted.

### Cons / risks / edge cases
- No production behavior or test semantics change.

---

## 075 — 06e6dd2161f764c14d562dc0bad4a2dda0f1a6e3

**Message:** test: set unavailable install target before service check  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:35:48 UTC  
**File:** backend/updater/service_test.go.

### Code changes
Moves assignment of the missing install-target path to before Service.Check in TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable. Adds a comment explaining that Service.Check snapshots the install target, so the fixture must set it before the check for the original test to exercise an unavailable target.

### Root cause / motivation
Commit 073 introduced the local-staging-failure test, but configured the fake install target after Service.Check. The service had already resolved/snapshotted the target, so changing the fake installer target did not necessarily change the target used by Service.Install. This commit aligns the fixture setup with the service's target-resolution lifecycle.

### Status
**Test setup corrected for the snapshot timing.** This makes the test exercise the intended target path as resolved by Check. Commit 077 later changes the test to simulate the target becoming unavailable after Check rather than configuring it as unavailable from the start.

### Classification
**Test correction / fixture lifecycle fix.**

### Pros
- Makes the test configure state before the service snapshots the target.
- Removes a mismatch between the fake installer field and the service's resolved target.

### Cons / risks / edge cases
- It tests an unavailable target at initial resolution, not target loss between Check and Install; commit 077 adds the latter scenario.
- No production behavior changes.

---

## 076 — 217490e0934dd95ecf8d75992911ee460774acc1

**Message:** fix: clean source-local temps through symlinked dirs  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:39:26 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Changes the parent-directory identity check in removeTempFile from os.Lstat(parent) to os.Stat(parent).
- The opened parent is still compared with the path using os.SameFile. Stat follows a source-directory symlink and permits cleanup when the symlink resolves to the same directory object already pinned by OpenRoot.
- Adds TestRemoveTempFileCleansSourceLocalTempThroughSymlinkedDirectory. On non-Windows systems it creates a source-directory symlink, creates a temp through that link, calls RemoveTempFile, and verifies the temp is absent both through the link spelling and resolved target path.
- The test skips Windows because creating directory symlinks may require elevated privileges.

### Root cause / motivation
RemoveTempFile supports source-local staging. A legitimate source directory may be addressed through a directory symlink. The previous Lstat check saw the symlink object rather than the target directory and rejected cleanup even when OpenRoot had safely pinned the resolved directory. Using Stat follows the symlink, and SameFile still checks that the public path resolves to the directory object that was opened.

### Status
**Source-local cleanup through a stable directory symlink is now supported.** If the source volume is unmounted and the mount-point path begins resolving to a different directory, SameFile still fails and cleanup is refused.

### Classification
**Filesystem compatibility fix + regression test.**

### Pros
- Supports valid source-local temp cleanup through symlinked parent directories.
- Retains opened-parent identity validation rather than trusting the symlink path alone.
- Adds a focused test for the supported symlink case.

### Cons / risks / edge cases
- The test is skipped on Windows in this configuration.
- The change intentionally follows parent symlinks; it remains safe only because the resolved target must match the already-opened parent directory handle.
- Does not allow a cache-owned temp to bypass its separate selected-volume validation.

---

## 077 — 4e96150ed390940d12f16c79fc0c46d0db4c6dcf

**Message:** test: simulate target loss after updater check  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 08:40:19 UTC  
**File:** backend/updater/service_test.go.

### Code changes
- Removes the test fixture assignment that made the install target unavailable before Service.Check.
- Allows Check to resolve an initially valid installation target and the service to download the update to PhaseReady.
- After the download completes, changes the service's already-resolved target path to point into a missing install directory.
- Calls Install and asserts failure while retaining the verified payload/state.
- Adds comments explaining that this simulates the install target becoming unavailable between Check and Install, not an install target that was invalid during release resolution.

### Root cause / motivation
Commit 075 made the test honor target snapshotting, but it only tested an unavailable target at Check time. The actual user-facing race is that a valid target becomes unavailable after the update is downloaded and before installation. This commit moves the simulated failure to that boundary.

### Status
**Test scenario refined to exercise target loss between Check and Install.** No production code changes. It now checks the relevant lifecycle race for the behavior introduced in commit 073.

### Classification
**Regression-test refinement.**

### Pros
- Tests the state transition that matters operationally: a verified update is ready, then local installation staging becomes unavailable.
- Avoids conflating target-resolution failure with later target loss.

### Cons / risks / edge cases
- The test mutates the service's resolved target field directly to simulate the environmental change; it is a controlled test seam rather than an actual mount/unmount event.
- No runtime implementation changes.

---

## 078 — bc2846a4cbfeb1ee8c2792c690c2df9a4727a933

**Message:** fix: address cache preference CI regressions  
**Git author/date:** Deepesh J — 2026-12-01 09:20:36 UTC  
**Files:** backend/datadir/cache_location.go, internal/app/cache_location.go, internal/app/cache_location_test.go.

### Code changes
- Splits the persisted preference size validation into separate cases: zero/negative size gets a generic invalid-size error; a size over maxCacheLocationPreferenceBytes now reports the configured maximum explicitly.
- Removes the now-unused internal/app ensureCacheVolumeMarker wrapper that opened the selected directory by path and delegated to ensureCacheVolumeMarkerOnOpenDirectory.
- Changes the test helper saveTestCacheLocation to open the test base directory explicitly, call ensureCacheVolumeMarkerOnOpenDirectory with that opened handle, close it, and return a joined marker/close error before saving the preference.
- Adds the errors import for errors.Join in the test.

### Root cause / motivation
The commit message ties this to cache preference CI regressions. The visible diff improves the over-size error specificity and changes the test helper to use the already-open-directory marker API after the wrapper was removed. The patch does not include CI job logs, so the exact failing assertion(s) that prompted the change are not fully established by the commit diff alone.

### Status
**Targeted preference/test-helper corrections applied.** The code differentiates the oversize diagnostic, and tests now create marker files relative to an explicitly opened directory. Commit 079 restores a helper needed by other tests and explicitly marks it as test-used.

### Classification
**CI regression fix + test helper refactor + diagnostic improvement.**

### Pros
- Makes oversized-preference diagnostics more actionable.
- Exercises the opened-directory marker operation directly in tests.
- Propagates both marker creation and root close failures from the helper.

### Cons / risks / edge cases
- The commit message says CI regressions but does not include the workflow logs; the precise cause remains unverified.
- The removed wrapper is restored in commit 079 due remaining test references, so its removal was premature for the current test suite.

---

## 079 — 82a35b823c466a1b9f08158e32a089fbe7ed76fa

**Message:** fix: retain cache marker test helper  
**Git author/date:** Deepesh J — 2026-12-01 09:26:06 UTC  
**File:** internal/app/cache_location.go.

### Code changes
Restores ensureCacheVolumeMarker(base) as a wrapper that opens the base directory, defers close, and delegates to ensureCacheVolumeMarkerOnOpenDirectory. Adds a lint suppression comment explaining that it is used by cache-location and photo-backup tests even though ordinary production code no longer references it.

### Root cause / motivation
Commit 078 removed the wrapper after migrating one test helper to the opened-directory function directly. Other test files still reference ensureCacheVolumeMarker, so the function must remain available to the test suite.

### Status
**Test-compilation compatibility restored for the helper references shown.** No production call path is reintroduced; the function remains a wrapper used by tests.

### Classification
**Test/build fix / compatibility restoration.**

### Pros
- Restores the helper expected by existing test files.
- Keeps the lower-level opened-directory implementation as the actual marker logic.

### Cons / risks / edge cases
- The lint suppression should remain justified by the test references; if those tests migrate, the wrapper can potentially be removed again.
- No cache-selection runtime behavior changes.

---

## 080 — 824eaebea09c5df54c47d18fb36d4bc7e102c267

**Message:** fix: keep thumbnail cache accounting complete  
**Git author/date:** Deepesh J — 2026-12-01 09:53:09 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes

**Cleanup errors become observable**
- Changes removeIfAvailable from a void best-effort helper to a function returning an error.
- It reports path-relativization failures, paths escaping the cache root, root-open errors, parent/entry validation errors, non-regular entries and actual removal errors.
- For the injected removeFile seam, it validates entry identity and selected-volume identity before invoking the callback. Production deletion continues through removeFileIfSameOnRoot.

**Index scanning becomes fail-closed**
- In ensureInitLocked, traversal errors now trigger a selected-volume validation. If the volume is unavailable, the scan marks volumeUnavailable and stops. If the error is ENOENT, the missing entry/root is treated as a concurrent removal; other traversal failures are returned rather than silently ignored.
- For stale temp entries, the scan captures entry metadata before cleanup. If safe cleanup fails but the volume is still valid, the cache records the temp's size in overflowBytes and increments overflowEntries instead of silently omitting its disk usage.
- For zero-size/invalid cache entries that cannot be safely removed, it also increments overflowEntries so the cache still accounts for the unremoved disk object.
- For cache entries whose metadata lookup fails, it distinguishes a genuine ENOENT from other errors; non-ENOENT errors abort the scan rather than silently creating a partial index.
- On any non-volume traversal error, ensureInitLocked now leaves the cache uninitialized and marks indexDirty so the next access retries the scan instead of committing a partial index.
- reserveLocked now refuses new writes whenever the index is not initialized or indexDirty is true, returning the caller's capacity failure path until accounting is complete.

**Regression tests**
- Adds TestCacheBlocksWritesWhenStaleTempCannotBeRemoved. It creates a stale temp occupying part of the cache budget, injects a removal failure, and verifies Put returns ErrCacheFull while Usage includes the stale temp's bytes and one entry.
- Adds TestCacheDoesNotCommitPartialIndexAfterTraversalError. It creates a valid cache entry and another entry under an unreadable directory, forces an index rebuild, verifies Put is rejected while the scan is incomplete, then restores directory readability and checks both entries are discovered.

### Root cause / motivation
The thumbnail index could previously treat cleanup failures and directory traversal failures as if files simply did not exist. That could undercount actual bytes on disk, admit new writes beyond the configured budget, or commit an incomplete LRU index. The commit's stated goal is to keep cache accounting complete.

### Status
**Accounting and index-completeness protections added.** Cleanup errors are propagated into the startup scan; undeletable crash residue is counted against capacity; non-ENOENT traversal failures prevent a partial index from being committed; and new writes are refused while the index is dirty/uninitialized. Two regression tests cover the stale-temp and unreadable-subtree cases.

### Classification
**Cache accounting correctness fix + error-propagation refactor + admission-control change + regression tests.**

### Pros
- Prevents orphaned temp files from disappearing from byte/entry accounting when cleanup fails.
- Fails closed when the directory scan is incomplete.
- Avoids admitting new cache data against a partial index.
- Distinguishes expected concurrent disappearance (ENOENT) from substantive traversal errors.
- Adds direct tests for both accounting and partial-index failure paths.

### Cons / risks / edge cases
- If a stale temp cannot be removed, its size and count remain in overflow accounting; capacity can remain blocked until a later successful cleanup/rebuild. This is intentional safety behavior.
- A permission error or transient I/O fault can leave indexDirty true and writes blocked until a later complete scan succeeds.
- The cache scan must continue to distinguish an absent cache root (empty cache) from a non-ENOENT traversal failure; the patch comments explicitly preserve that distinction.
- The injected removeFile callback path remains a test seam, while production uses the pinned root. Keep this distinction clear in future changes.
- Tests were inspected but not run during this documentation audit.

---

## Checkpoint after commit 080

- **Diffs reviewed:** 80 / 522.
- **Last audited SHA:** 824eaebea09c5df54c47d18fb36d4bc7e102c267.
- **Next commit SHA:** d78700ffc8bf798332e58372ff03604975a931cf — hide a real thumbnail shard during index scan.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 81–522 remain unaudited.


---

## 081 — d78700ffc8bf798332e58372ff03604975a931cf

**Message:** test: hide a real thumbnail shard during index scan  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 10:04:47 UTC  
**File:** backend/thumbnail/cache_test.go.

### Code changes
Changes TestCacheDoesNotCommitPartialIndexAfterTraversalError so the unreadable directory is the actual first shard component used by cacheRelativeName("hidden"), rather than an unrelated directory named zz-unreadable. It derives the first shard component from the real cache-relative path and places the hidden entry beneath the normal sharded structure.

### Root cause / motivation
Commit 080 added a test for an incomplete thumbnail index scan, but the fixture hid an arbitrary directory rather than a real cache shard. That did not prove the exact case where a shard containing cache entries becomes unreadable and causes the cache walk to omit real entries.

### Status
**Test fixture made representative of the production shard layout.** No production code changes. The test now exercises an unreadable real shard path.

### Classification
**Regression-test correction.**

### Pros
- Tests the real sharded cache layout instead of an unrelated directory.
- Better demonstrates that a hidden shard cannot be silently omitted from accounting.

### Cons / risks / edge cases
- The test still uses permission changes to simulate unreadability and can skip when the current process can read mode-000 directories.
- No production behavior changes.

---

## 082 — 3621c5895f5905d1ef0511a375b52a6a35ff522b

**Message:** fix: account for cache temps after volume loss  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 10:46:27 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go, docs/architecture/cache-storage.md.

### Code changes
- In Put, if the newly created temp file cannot be statted, marks the index dirty before returning because the file may exist but its identity is not known well enough for safe cleanup.
- Replaces the void removeTemp closure with discardTemp returning an error. It closes the handle and attempts identity-checked removal relative to the opened shard root.
- If temp deletion fails for a reason other than ENOENT, marks the cache index dirty. This prevents future writes from being admitted using accounting that omits a temp file that may still occupy disk.
- Changes write, close, volume-validation, identity-check and rename failure branches to return errors.Join(originalError, discardTempError), preserving both the original failure and cleanup failure.
- Adds TestCacheReindexesWhenTempCleanupFailsDuringVolumeLoss. The test replaces the selected cache directory while a temp is present, marks the volume unavailable, verifies Put fails and indexDirty is set, verifies the orphan temp remains on the relocated selected volume, restores that same volume, then checks the next read rebuilds the index, cleans the orphan and restores accurate Usage.
- Extends cache-storage documentation to describe staging update bytes from a pinned cache root into an install-target-side temp and to distinguish integrity failure from retryable local staging failure.

### Root cause / motivation
Commit 080 made index construction count stale temps that could not be removed, but the live Put error paths could still fail to remove a just-created temp after volume loss without marking the index dirty. That left a file on disk that was not part of the cache accounting. This commit makes live write-failure cleanup participate in the same dirty-index/overflow recovery policy.

### Status
**Live temp-cleanup failures now invalidate cache accounting and trigger a rebuild.** Temp cleanup errors are retained with the original write error; a failed deletion marks indexDirty, and later access retries initialization once the selected volume is restored.

### Classification
**Cache accounting bug fix + error propagation + regression test + architecture documentation.**

### Pros
- Prevents a failed temp cleanup from leaving unaccounted disk usage.
- Marks unknown temp identity and failed deletion as reasons to rebuild the index.
- Preserves both write and cleanup errors with errors.Join.
- Tests the full volume-loss, retained-temp and remount/recovery sequence.

### Cons / risks / edge cases
- A temp file that cannot be cleaned blocks normal admission while the index is dirty; this is an availability trade-off for correct capacity accounting.
- If the selected volume never returns, the cache cannot rebuild and new writes remain blocked.
- The test skips Windows because the scenario renames an open cache directory.
- The architecture-document update also records updater install staging; that text documents earlier updater behavior, not a new updater implementation in this commit.

---

## 083 — 71935cd9d1f5dd9515f5da65091fdf3a8514ec67

**Message:** fix: serialize thumbnail publication with eviction  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 10:56:27 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Moves the thumbnail cache mutex acquisition to before the final pre-publication volume check and rename.
- Keeps the mutex held across rename, post-rename entry checks, file chmod/timestamp operations, selected-volume revalidation, and the corresponding LRU/index mutation.
- On failures after publication begins, sets indexDirty and forgets the in-memory entry while still under the mutex before unlocking.
- Adjusts pending-byte accounting only after the rename has succeeded and the file has been checked.
- Adds TestCacheEvictionCannotRemoveConcurrentUnindexedReplacement. It orchestrates two Put operations and an eviction callback: the old indexed file remains present while eviction holds the mutex; a concurrent replacement cannot publish until eviction releases the critical section. Once both operations finish, the new shared value and the competing value must both be retrievable.

### Root cause / motivation
Commit 065 stored file identity in index entries and commit 082 improved temp accounting, but a remaining race existed between eviction's identity check and the corresponding unlink: another Put could publish a new generation under the same pathname after eviction checked the old generation but before it removed the name. Publication and index update therefore need to be serialized with eviction under the same mutex.

### Status
**Publication and eviction are serialized around the critical section.** The rename and associated index transition now occur while holding the same cache mutex used by eviction. The new test checks that a replacement cannot publish while eviction is paused after its identity check.

### Classification
**Concurrency bug fix + synchronization redesign + regression test.**

### Pros
- Closes the gap between checking an old cache entry and unlinking the name after a concurrent replacement.
- Makes disk publication and index/accounting transition part of one serialized operation.
- Keeps reservation accounting consistent around the rename.
- Adds a deterministic two-writer/eviction interleaving test.

### Cons / risks / edge cases
- Holding the global cache mutex across filesystem operations and validator calls can increase contention and latency for unrelated cache keys.
- Validator callbacks and test seams must not re-enter cache methods that need the same mutex, or deadlock may result.
- Error paths after rename must continue to set indexDirty and keep index state consistent before unlocking.
- The test uses timed synchronization as a bounded deadlock guard; it does not replace race-detector or stress testing.

---

## 084 — cc0c8e3e39a698689ed35adc481a14c607c95bb1

**Message:** test: remove obsolete thumbnail eviction race test  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 11:29:38 UTC  
**File:** backend/thumbnail/cache_test.go.

### Code changes
Deletes the earlier TestCacheEvictionDoesNotRemoveConcurrentUnindexedReplacement. That test expected the competing Put to fail with ErrCacheFull while the replacement was present on disk but not yet entered into the index. Commit 083 introduces a different serialization contract and a more direct test, TestCacheEvictionCannotRemoveConcurrentUnindexedReplacement, which blocks eviction and verifies publication cannot proceed during the critical section.

### Root cause / motivation
The old test encoded the previous implementation's behavior (refuse eviction because file identity does not match the older index entry). After commit 083, publication is serialized against eviction instead; the old test's expected timing/result is obsolete.

### Status
**Obsolete test removed after replacement coverage was added.** No production code changes. The replacement race remains covered by the newer serialized interleaving test.

### Classification
**Test maintenance / obsolete regression-test removal.**

### Pros
- Removes a test whose expected behavior no longer matches the synchronization design.
- Avoids retaining overlapping tests for different concurrency strategies.

### Cons / risks / edge cases
- Removing the old test is safe only if the new test fully covers the intended guarantee; maintainers should keep TestCacheEvictionCannotRemoveConcurrentUnindexedReplacement intact.
- No production behavior or test execution results are added.

---

## 085 — 34a7207e5aa5660be84ee0c6230ad67cfdb5df64

**Message:** fix: reject incomplete thumbnail shard scans  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 11:33:39 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Tightens ensureInitLocked's WalkDir error handling. An ENOENT is treated as an empty cache only when the missing path is the configured cache root itself.
- A missing descendant path (for example, a shard disappearing while WalkDir attempts to descend) is now returned as a traversal error; the index remains dirty/uninitialized and admission remains blocked.
- Adds TestCacheDoesNotCommitIndexWhenShardDisappearsDuringWalk. It creates a real sharded entry, replaces its first shard directory during the cache validator callback at a controlled point in WalkDir, requires Put to fail with ErrCacheFull because the index scan did not complete, restores the shard, and verifies the existing on-disk entry is subsequently found.

### Root cause / motivation
Commit 080 treated any ENOENT during WalkDir as an expected concurrent deletion. That is too broad: if a descendant shard disappears while the walk is trying to enter it, WalkDir may skip that subtree, causing entries still present on the relocated selected filesystem to be omitted from the rebuilt index. Only a missing cache root should represent an empty cache; a missing descendant makes the scan incomplete.

### Status
**Descendant-shard ENOENT no longer results in a committed partial index.** Only the cache root itself may be treated as an empty cache. A regression test simulates a shard moving during WalkDir and confirms the original entry is recoverable after the shard is restored.

### Classification
**Cache correctness bug fix + traversal error-semantics refinement + regression test.**

### Pros
- Prevents entries in a disappearing shard from being hidden from the index.
- Preserves the distinction between “cache root is absent” and “one subtree was skipped.”
- Keeps write admission blocked until a complete scan can be performed.
- Tests shard disappearance during traversal, complementing the unreadable-directory case.

### Cons / risks / edge cases
- A transient missing descendant can temporarily block writes even if the directory returns shortly afterward; the next access must retry the full scan.
- The test relies on a validator-call count to trigger the replacement, so unrelated changes to check ordering may require updating the fixture.
- The test does not simulate every filesystem-specific WalkDir error or physical unmount behavior.

---

## 086 — f858b03b186cf7b11fb8388d37c5b04c1952d6e2

**Message:** fix: read thumbnails through pinned cache roots  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 14:20:04 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Rewrites openEntryFile to open the thumbnail cache root with openPinnedRoot and defer closing it.
- Validates every parent component under the root with checkEntryParentOnRoot, inspects the final entry using root.Lstat, requires a regular file and opens it with root.Open rather than os.Open on the absolute path.
- Stats the opened descriptor, then rechecks the named entry relative to the same root and requires both metadata objects to refer to the same regular file.
- Returns the absolute display/path value only after the read descriptor has been pinned to the rooted file.
- Adds TestCacheGetRejectsSymlinkedShardParent. It moves the real shard aside, places a symlink at the original shard path pointing to an unrelated directory with a same-named file, calls Get and requires a miss, then verifies both the external file and original cached file remain unchanged.
- The test skips Windows where directory symlink creation may require elevated privileges.

### Root cause / motivation
The thumbnail cache had hardened writes, timestamp changes and deletions with opened roots, but openEntryFile still validated a path and then used os.Open on the absolute path. A shard could be replaced with a symlink after parent validation and redirect the read outside the selected cache. The commit message explicitly brings reads onto the pinned-root model.

### Status
**Thumbnail file reads now use a pinned root and reject symlinked shard parents.** The helper opens and verifies the file relative to one opened root. The regression test checks an outside same-named file is not read and neither external nor original data is modified.

### Classification
**Filesystem-safety bug fix + read-path refactor + regression test.**

### Pros
- Removes the final absolute-path open from the main thumbnail entry-read helper.
- Checks every parent component and the final file beneath one pinned root.
- Verifies opened-file identity both before and after the open.
- Adds a test for an intermediate symlink redirect to an external directory.

### Cons / risks / edge cases
- The test skips Windows in this setup.
- The function still returns an absolute pathname alongside the descriptor for consumers/diagnostics; callers must use the returned file descriptor for bytes rather than reopen the path.
- Cache-root replacement correctly makes the read fail closed, which may reduce availability during mount churn.

---

## 087 — 82204bbec19a9646853fc3e1297ff45d9f8e4887

**Message:** test: pause thumbnail lookup at stale-entry cleanup  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 14:28:14 UTC  
**File:** backend/thumbnail/cache_test.go.

### Code changes
Updates the validator-call pause point in TestCacheDoesNotForgetConcurrentReplacementAfterLookupFailure:
- GetLimited now pauses at the sixth validation call, after opening/validating the pinned root and observing the missing path but before stale-index cleanup acquires the index lock.
- Has pauses at the fifth validation call, its corresponding post-lookup cleanup boundary.
- Adds comments explaining the different validation sequence for the two code paths.

### Root cause / motivation
Commit 086 changes thumbnail reads to pin the root before opening/validating the entry. This adds validator calls before stale-entry cleanup, so the older concurrency test's pause count no longer aligns with the point it intended to hold. The test must pause at the new cleanup boundary to keep exercising the same stale-lookup-versus-concurrent-Put race.

### Status
**Test synchronization point updated for the new read path.** No production code changes.

### Classification
**Regression-test maintenance.**

### Pros
- Keeps the concurrency test focused on the actual stale-entry cleanup boundary after the root-pinning refactor.
- Documents the different validator-call sequences for GetLimited and Has.

### Cons / risks / edge cases
- Exact call-count synchronization is coupled to implementation detail and can become brittle as validation steps evolve.
- No runtime behavior change and no test execution result is included.

---

## 088 — cba49a388fd615f13799698a3a76ecefde21b1e5

**Message:** docs: describe pinned thumbnail reads and index recovery  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 14:28:51 UTC  
**File:** docs/architecture/cache-storage.md.

### Code changes
Updates the cache-storage architecture documentation to state that thumbnail reads pin the selected cache root and open sharded entries relative to the same handle. It describes checking the opened file identity against the entry named inside that root and explains that a symlinked shard cannot redirect a read outside the selected cache.

It also documents thumbnail index reconstruction as a bounded scan that is committed only after traversal completes. A disappearing shard or other traversal error leaves the index dirty and blocks new writes until a complete retry succeeds.

### Root cause / motivation
The implementation now pins reads and refuses to commit incomplete scans. The documentation previously described rooted thumbnail writes, rename, chmod and timestamp updates, but did not yet describe the read path and index-recovery contract.

### Status
**Architecture documentation brought into line with the implementation through commit 087.** No code behavior changes.

### Classification
**Documentation / architecture record.**

### Pros
- Documents the security boundary for thumbnail reads.
- Explains why incomplete index scans block admission.
- Makes the retry/recovery behavior discoverable for future maintainers.

### Cons / risks / edge cases
- Documentation accuracy depends on the implementation continuing to preserve these invariants.
- No tests or runtime code are changed.

---

## Checkpoint after commit 088

- **Diffs reviewed:** 88 / 522.
- **Last audited SHA:** cba49a388fd615f13799698a3a76ecefde21b1e5.
- **Next commit SHA:** 3c5e314a4b379abcbd0204603bab78110d84e3af — preserve thumbnail index on unsafe shard paths.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 89–522 remain unaudited.


---

## 089 — 3c5e314a4b379abcbd0204603bab78110d84e3af

**Message:** fix: preserve thumbnail index on unsafe shard paths  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 14:38:01 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Changes Has so a failure from checkEntryParentOnRoot removes the indexed entry only when the error is os.ErrNotExist. Other parent-chain failures, including symlink/non-directory or permission errors, return false without forgetting the entry.
- Splits the final root.Lstat result from the regular-file check. An Lstat ENOENT can invalidate the index entry; another error returns false without forgetting; a non-regular replacement returns false but retains the original index record.
- Extends TestCacheGetRejectsSymlinkedShardParent to also call Has and verify it does not report the external same-named file as a hit.
- The test restores the original selected-volume shard after the symlink check and verifies Get can read the original indexed entry again.

### Root cause / motivation
Commit 086 made thumbnail reads reject symlinked shard parents, but Has still called forgetIfAvailable for every parent or entry error. A symlink replacement or other unsafe path error is not proof that the indexed file disappeared from the selected cache; deleting the index record would lose a recoverable entry when the real shard is restored.

### Status
**Index retention corrected for non-ENOENT unsafe-path failures.** Has now forgets an indexed entry only when the pinned root confirms the expected path is genuinely absent. Symlink/non-regular/other errors do not erase the index.

### Classification
**Cache consistency bug fix + filesystem error classification + regression test.**

### Pros
- Preserves the cache index through temporary symlink replacement or other unsafe-path errors.
- Keeps Has from reporting an external same-named file as a cache hit.
- Tests recovery after restoring the original shard path.

### Cons / risks / edge cases
- A persistent non-ENOENT path error can leave an index entry retained even though it is inaccessible; this is intentional because the error is not authoritative evidence of absence.
- A genuine ENOENT under a valid pinned root still permits the index entry to be forgotten.
- The test skips Windows where directory symlink creation may require elevated privileges.

---

## 090 — 40f4ee4e99e9cc453ebe4233895586d28cb6e7a8

**Message:** fix: reject incomplete thumbnail cache reads  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 14:47:06 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Replaces the inline io.ReadAll(io.LimitReader(...)) logic in GetLimited with readCacheEntryLimited(file, info.Size(), limit).
- Adds readCacheEntryLimited, which rejects a nil reader, non-positive expected size or non-positive limit; reads at most limit+1 bytes; rejects a read beyond limit; and requires the returned byte count to equal the file size captured by Stat before reading.
- On read failure or a short read, GetLimited now returns a miss without forgetting the indexed entry. The file was already opened and identity-checked, so a read error/short EOF is not proof that the indexed entry vanished.
- Adds unit tests for complete reads, short reads, injected I/O errors and limit overflow.

### Root cause / motivation
A concurrent truncation can make io.ReadAll reach EOF and return fewer bytes without an I/O error. The earlier implementation only rejected data larger than the limit; it could accept a truncated byte slice as a valid thumbnail hit. It also removed the index record on a read error even though the file descriptor had already been identity-checked and the failure might be transient.

### Status
**Incomplete reads are now rejected.** The helper accepts bytes only when the result length exactly matches the stat-reported file size and stays under the caller's limit. Read failures no longer discard the index entry.

### Classification
**Data-integrity bug fix + read helper + unit tests.**

### Pros
- Prevents truncated cache content from being returned as a successful hit.
- Keeps the size bound while requiring full-file contents.
- Preserves the index through transient read errors.
- Adds direct unit tests for complete, short, failed and oversized reads.

### Cons / risks / edge cases
- If the file changes size after Stat, the read is rejected rather than returning partial bytes; callers must be prepared for a cache miss and retry.
- The expected size is the pre-read stat size, so a same-size in-place content mutation is not detected by this helper alone. Identity tracking and the private cache directory reduce but do not eliminate all external mutation possibilities.
- No tests were executed during this documentation audit.

---

## 091 — 5f76ac07c4ac02e9f70c54fd152ba3412de843e1

**Message:** ci: make AppImage smoke image apt setup resilient  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:13:59 UTC  
**Files:** .github/appimage-smoke.Dockerfile, .github/workflows/ci.yml.

### Code changes
- Changes the AppImage smoke Dockerfile's apt update to set Acquire::Retries=3, an HTTP timeout of 20 seconds, and APT::Update::Error-Mode=any.
- Changes the CI job's Docker build command to use --network host for the smoke image build.
- Adds a comment clarifying that host networking is used to install smoke-image packages; the built image is still executed with --network none to preserve the offline runtime test.

### Root cause / motivation
The commit title and Dockerfile comment identify transient package-mirror failures during the AppImage smoke image setup. Retrying apt transport failures and refusing partial package indexes makes the build less fragile while ensuring incomplete apt metadata does not silently pass.

### Status
**Build setup made more resilient.** The smoke-image package setup retries transient errors and treats any apt-index update error as failure. The image runtime remains network-isolated.

### Classification
**CI reliability improvement / Docker build configuration.**

### Pros
- Retries transient apt transport errors.
- Uses a bounded HTTP timeout.
- Rejects partial apt indexes.
- Keeps the runtime smoke test offline even though the builder needs network access.

### Cons / risks / edge cases
- Host networking is broader than the default Docker bridge; it is limited to the build step in this workflow.
- The change does not address package version pinning or mirror availability beyond retries.
- It is workflow configuration only; no application runtime behavior changes.

---

## 092 — e121b9b5b4536511e288f8e963abdd0c8930d1bf

**Message:** fix: bind thumbnail hits to indexed file identity  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:17:32 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- In GetLimited, captures both the current LRU/list element and its fileInfo while holding the cache mutex before opening the file.
- After opening and statting the file, requires the descriptor metadata to identify the same file as the metadata stored with the index entry. A same-path replacement is rejected.
- Replaces unconditional touchLocked with touchIfCurrentLocked, which confirms the originally observed list element is still the current map entry, both file identities match, and the indexed fileInfo still identifies the observed file before moving the element to the MRU position.
- In Has, similarly captures expected fileInfo, requires the pinned-root entry to be the indexed file identity and refuses a hit if the map element changed before recency update.
- Adds TestCacheRejectsReplacementAtIndexedPath, which moves the original file aside, creates a different regular file at the same path, verifies Get/Has reject it and Usage remains tied to the original, then restores the original and verifies it is readable.
- Adds TestCacheDoesNotTouchReplacementGeneration, verifying an old lookup cannot make a later Put generation MRU.

### Root cause / motivation
The thumbnail index now tracks file identities (commit 065), but GetLimited and Has only verified the opened file was a regular entry at the indexed path. A different regular file could replace the path and be accepted as a cache hit. Also, a reader could finish after a concurrent Put and move the replacement generation to MRU based on an old descriptor. This commit ties both hit acceptance and recency mutation to the exact indexed file generation.

### Status
**Thumbnail hit identity and stale-touch races addressed in GetLimited and Has.** The opened file must match the fileInfo captured from the indexed entry, and recency only changes if the map/list entry still represents that same generation.

### Classification
**Filesystem identity correctness fix + concurrency fix + regression tests.**

### Pros
- Rejects an unindexed regular-file replacement at a known thumbnail path.
- Prevents a stale read from refreshing the recency of a newer cache generation.
- Keeps Usage/accounting associated with the indexed original.
- Adds direct tests for replacement rejection and stale touch prevention.

### Cons / risks / edge cases
- A file that is replaced with a new inode is treated as a miss even if its bytes happen to match; this is intentional because the index has not authenticated that generation.
- os.SameFile semantics and fileInfo stability are platform-dependent and must be tested on supported filesystems.
- A reader may still complete with bytes from the original descriptor if a concurrent writer replaces the path after opening, but it will not update the replacement's LRU position.
- No tests were run during this documentation audit.

---

## 093 — 3a78a38a578678bce92332689d625aa86541554c

**Message:** fix: validate thumbnail volume after index scan  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:20:15 UTC  
**Files:** backend/thumbnail/cache.go, backend/thumbnail/cache_test.go.

### Code changes
- Adds a final selected-volume validation after WalkDir completes successfully and before ensureInitLocked commits the newly built index.
- If that final check fails, marks volumeUnavailable so the partial in-memory index is discarded instead of becoming authoritative.
- Adds TestCacheDoesNotCommitIndexWhenVolumeDisappearsAfterWalk. The test first measures validator calls for a successful scan, then makes the final post-walk validation fail and verifies the cache is not marked initialized and no partial entries or byte accounting are retained.

### Root cause / motivation
Commit 085 prevents committing an index if a descendant shard disappears during WalkDir, but the selected removable volume could disappear after the final WalkDir callback and before the index is committed. The mount-point path might then resolve to an empty underlying directory, yielding a successful but invalid scan unless the volume is checked again at the commit boundary.

### Status
**Post-scan volume-loss window addressed.** A final validation is performed after successful traversal and before publishing the index. The regression test asserts that index state is discarded when that boundary check fails.

### Classification
**Cache correctness bug fix + commit-boundary validation + regression test.**

### Pros
- Closes the gap between the last scan callback and committing the new index.
- Prevents an empty replacement mount-point directory from becoming the selected cache's authoritative index.
- Explicitly distinguishes volume unavailability from a traversal error: partial index is discarded, and the cache is left uninitialized rather than committed dirty as if the volume were present.

### Cons / risks / edge cases
- The additional validation changes the expected callback count in tests; test fixtures that rely on exact counts must be updated.
- A volume can still change immediately after the final validation; subsequent cache operations must retain their own per-operation validation and root pinning.
- The test measures call count for its directory layout, so unrelated changes to initialization call order can make the test brittle.

---

## 094 — 2c5cfd16588fd027d7491f2ca65d2bf4f215038c

**Message:** test: fail cache validator at post-walk boundary  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:20:53 UTC  
**File:** backend/thumbnail/cache_test.go.

### Code changes
Corrects the validator call selected by TestCacheDoesNotCommitIndexWhenVolumeDisappearsAfterWalk. The test comment now says the guarded scan fails on the final call, and the condition changes from baselineChecks+1 to baselineChecks.

### Root cause / motivation
Commit 093 introduced a new post-WalkDir validation. The test's original failure index was one call too late, so it did not reliably fail at the intended pre-commit boundary. This commit aligns the injected error with the final call measured by the successful baseline scan.

### Status
**Test timing corrected.** No production behavior changes.

### Classification
**Regression-test correction.**

### Pros
- Makes the test fail at the newly introduced post-walk validation boundary.

### Cons / risks / edge cases
- It continues to rely on a measured validator-call count.
- No production behavior or independent test result is supplied by this commit.

---

## 095 — ff67638ef81a6a60022c0fddb1a9258b4bbcb9d3

**Message:** ci: allow host network for AppImage smoke builder  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:23:41 UTC  
**File:** .github/workflows/ci.yml.

### Code changes
- Replaces the direct Docker build with a short-lived Buildx builder named using GITHUB_RUN_ID.
- Creates a docker-container driver builder with BuildKit's network.host entitlement explicitly enabled.
- Adds an EXIT trap to remove the ephemeral builder.
- Runs buildx inspect --bootstrap, then buildx build with --allow network.host, --network host and --load to build the AppImage smoke image locally.
- Keeps the later docker run invocation isolated with --network none.

### Root cause / motivation
Commit 091 enabled host networking on the Docker build command, but the CI environment uses BuildKit and its builder network/entitlement model is distinct from the Docker CLI's build network setting. This commit explicitly configures BuildKit to allow the host network entitlement.

### Status
**BuildKit entitlement setup added.** The workflow now creates and cleans up a temporary builder with network.host allowed for the package-installing smoke image build. Commit 096 adds the driver-level host network attachment for the builder container itself.

### Classification
**CI reliability / BuildKit configuration improvement.**

### Pros
- Makes the intended host-network capability explicit at BuildKit level.
- Uses a per-run builder to avoid sharing mutable builder state across jobs.
- Removes the temporary builder on shell exit.
- Preserves the offline runtime check.

### Cons / risks / edge cases
- Requires Buildx support and permission to create a docker-container builder with the requested entitlement.
- An abrupt runner termination can bypass the EXIT trap and leave runner-local builder state until the runner is discarded.
- Host network access is intentionally enabled during package installation; it should not be confused with the later runtime network isolation.

---

## 096 — 9a1aee1aa6d1af71e1b6ea3b8862cd62fd60197b

**Message:** ci: attach AppImage BuildKit to host network  
**Git author/date:** GitHub account silicon-valley-mafia — 2026-12-01 22:24:05 UTC  
**File:** .github/workflows/ci.yml.

### Code changes
Adds the Buildx driver option network=host when creating the docker-container builder. The host-network entitlement from commit 095 allows the build step to request host networking, while this driver option attaches the builder container itself to the host network.

### Root cause / motivation
Commit 095 enabled the entitlement and passed --network host to the build, but the docker-container BuildKit daemon itself still ran on its default builder network. The package-installing build step could still lack the host's working route. This commit attaches the builder service to host networking.

### Status
**Builder-level host-network attachment added.** It complements the entitlement and per-build host-network request from commit 095. Whether the CI job succeeds depends on the runner's Buildx/Docker configuration; this audit did not execute the workflow.

### Classification
**CI network configuration fix.**

### Pros
- Aligns the BuildKit daemon network with the intended package-mirror route.
- Keeps the builder ephemeral and the resulting smoke image's runtime offline.

### Cons / risks / edge cases
- Host networking reduces network namespace isolation for the build daemon.
- It is limited to the AppImage smoke builder, but the job still depends on the hosted runner's Docker/Buildx support for this option.
- This commit only alters workflow configuration; it provides no job result on its own.

---

## Checkpoint after commit 096

- **Diffs reviewed:** 96 / 522.
- **Last audited SHA:** 9a1aee1aa6d1af71e1b6ea3b8862cd62fd60197b.
- **Next commit SHA:** 0bfb31d496e2460a50095fdf0893ab8345fe155e — fix: clean photo staging on cache volume loss.
- **CI execution:** not run by this documentation task. PR discussion reports author-stated 12/12 success on 4930f95; direct Actions verification remains pending.
- **No claim of PR completion:** commits 97–522 remain unaudited.


---

## 097 — 0bfb31d496e2460a50095fdf0893ab8345fe155e

**Message:** fix: clean photo staging on cache volume loss  
**Git author/date:** silicon-valley-mafia — 2026-12-01 22:25:41 UTC  
**Files:** internal/app/photo_backup_staging.go, internal/app/photo_backup_test.go.

### Code changes
- Adds cleanupPhotoBackupStageDirectory, receiving the already-open staging root, relative resource-directory name, absolute reported path and original directory metadata.
- The helper validates the selected cache volume, inspects the resource directory through the captured root handle, compares its identity with the original directory using os.SameFile, and removes it with stagingRoot.RemoveAll(relative).
- Adds TestPhotoBackupCleanupUsesPinnedRootAfterVolumePathReplacement. The test creates staged data, relocates the original cache directory, creates a replacement at the old path and checks that cleanup affects the original opened root rather than the replacement.

### Root cause / motivation
Photo-backup staging creation was already rooted, but failure cleanup could still be redirected if the removable cache path changed meaning after unmount. The patch moves the affected cleanup path to the same pinned staging root that created the resource directory.

### Status
**Pinned-root cleanup added for the changed staging-failure path.** The test checks replacement-path preservation. This commit does not claim to rewrite every photo-backup cleanup path.

### Classification
**Filesystem-safety fix + cleanup refactor + regression test.**

### Pros
- Avoids re-resolving the selected cache path during the changed cleanup path.
- Verifies the staged child still matches the originally opened directory.
- Adds a controlled volume-path replacement regression test.

### Cons / risks / edge cases
- If volume validation fails, cleanup is refused and the stage can remain as an orphan.
- The successful-operation cleanup callback must still be checked independently; this diff addresses the cleanup path it changes.
- The test simulates directory relocation rather than physical media removal.

---

## 098 — 5ba400b0bca9430c7f133552566404dc5861766e

**Message:** fix: remove unused thumbnail touch helper  
**Git author/date:** silicon-valley-mafia — 2026-12-01 22:26:53 UTC  
**File:** backend/thumbnail/cache.go.

### Code changes
Deletes the unused touchLocked method. The identity-aware touchIfCurrentLocked helper superseded it by confirming the current index-list element and indexed file identity before changing recency.

### Root cause / motivation
Earlier thumbnail-cache concurrency fixes introduced a safer recency-update operation. This cleanup removes the now-unused, weaker helper.

### Status
**Dead code removed.** No live callers are changed by the diff.

### Classification
**Refactor / dead-code cleanup.**

### Pros
- Removes an obsolete method that could encourage weaker, unconditional LRU updates.
- Leaves the identity-aware recency path as the supported implementation.

### Cons / risks / edge cases
- No behavior or test coverage changes.
- Future code should continue to use the identity-aware method.

---

## 099 — 67c73a7b905ff2f806cb1a81a685c9882771abfa

**Message:** ci: test native cache storage on desktop platforms  
**Git author/date:** silicon-valley-mafia — 2026-12-01 22:28:47 UTC  
**File:** .github/workflows/ci.yml.

### Code changes
Adds a native desktop CI step to run go test -count=1 ./backend/datadir ./backend/thumbnail after Go setup. The comment says cache storage uses os.Root and platform-specific filesystem behavior, so it should be exercised on native desktop runners rather than only by Linux execution or cross-compilation.

### Root cause / motivation
The cache implementation now depends on opened-root semantics, file identity, rename behavior and filesystem permissions. Cross-compiling does not exercise those runtime behaviors.

### Status
**Native cache-test step added in this workflow revision.** The next commit removes it and commit 101 restores it, so this is one stage in the final workflow history, not the final CI state.

### Classification
**CI test-coverage improvement.**

### Pros
- Executes datadir and thumbnail package tests on native desktop runners.
- Exercises actual filesystem behavior on each runner.
- Uses -count=1 to avoid cached test results.

### Cons / risks / edge cases
- Native filesystem tests can be slower or platform-sensitive.
- Commit 100 removes this step temporarily.
- No CI result is attached to this commit itself.

---

## 100 — 1ca1b5f0cea71dc699366c14980ca63f3a04b8df

**Message:** fix: reject relative cache preference bases  
**Git author/date:** silicon-valley-mafia — 2026-12-01 22:30:29 UTC  
**Files:** .github/workflows/ci.yml, backend/datadir/cache_location.go, backend/datadir/datadir_test.go.

### Code changes
- Requires the persisted preference Base value to be an absolute path in LoadCustomCacheLocation. Relative values are rejected and activate fail-closed handling.
- Adds TestLoadCustomCacheLocationRejectsRelativeBase, which saves a relative path derived from an environment variable, loads it and verifies that it is rejected.
- Removes the native cache-storage test step added in commit 099. The diff shows that CI coverage change but does not explain its motivation.

### Root cause / motivation
The GUI and standalone CLI daemon can have different current working directories. A relative cache path would therefore resolve to different locations in different processes. Requiring an absolute path makes the selected cache root stable across those entry points.

The reason for removing the native CI step is not stated in this commit's message or diff.

### Status
**Relative preference paths are rejected.** The CI test step is removed here and restored in commit 101.

### Classification
**Configuration correctness fix + regression test + temporary CI coverage regression.**

### Pros
- Prevents current-working-directory differences from changing the meaning of a saved preference.
- Adds a focused regression test.
- Uses fail-closed handling instead of reinterpreting the path.

### Cons / risks / edge cases
- Existing relative preferences become invalid and require the user to choose a valid absolute path.
- The commit temporarily removes native cache tests from CI.
- The reason for that CI removal is unverified.

---

## Checkpoint after commit 100

- **Diffs reviewed:** 100 / 522.
- **Last audited SHA:** 1ca1b5f0cea71dc699366c14980ca63f3a04b8df.
- **Next source commit:** d7bb8a029745b5ae7310642f3abbf76840cc8a9b.
- **CI execution:** not run during this documentation audit. The PR discussion's 12/12 result remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 101–522 remain unaudited.


---

## 101 — d7bb8a029745b5ae7310642f3abbf76840cc8a9b

**Message:** ci: preserve native cache tests across desktop platforms  
**Author/date:** silicon-valley-mafia; exact timestamp not independently recovered in this checkpoint  
**File:** .github/workflows/ci.yml.

### Code changes
Restores the native desktop test step for the backend/datadir and backend/thumbnail packages. The step executes the Go tests without using cached results (count=1) on desktop-native CI runners.

### Root cause / motivation
Commit 099 introduced this native filesystem test step; commit 100 removed it while requiring absolute cache preference paths. The diff in this commit restores native execution of cache-specific tests after that temporary removal.

### Status
**CI coverage restored in the workflow.** This commit only changes CI configuration; it does not itself demonstrate successful test execution.

### Classification
**CI test-coverage restoration.**

### Pros
- Re-establishes native execution for filesystem behavior that cross-compilation cannot validate.
- Restores the datadir and thumbnail packages to the platform-native test path.

### Cons / risks / edge cases
- The preceding removal in commit 100 remains an unexplained temporary CI regression.
- Native tests may be platform-sensitive and require platform-specific skip handling.
- No run result is supplied by this commit itself.

---

## 102 — 58f396bcc3c2133145e41c1976dae7a97befc1d7

**Message:** test: cover Windows cache metadata semantics  
**Author/date:** silicon-valley-mafia; exact timestamp not independently recovered in this checkpoint  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds Windows-specific test coverage for cache-directory metadata behavior. The scope is deliberately limited to tests; it does not modify the cache implementation. The commit's stated target is Windows metadata semantics for the opened cache-root / directory identity checks.

### Root cause / motivation
The removable-cache implementation relies on metadata and file-identity comparisons such as os.SameFile, and Windows can expose different file metadata semantics from Unix-like filesystems. This test commit adds a Windows-specific assertion path rather than assuming Unix metadata behavior is portable.

### Status
**Windows test coverage added.** No production behavior changes. The exact individual assertions should be cross-checked against the source patch if this test is later expanded or refactored.

### Classification
**Cross-platform regression test.**

### Pros
- Adds Windows-specific coverage for filesystem metadata assumptions.
- Reduces the risk that a Unix-only test setup gives false confidence in cross-platform cache identity checks.

### Cons / risks / edge cases
- The test-only change does not prove the full native Windows CI job passed.
- Windows metadata behavior depends on the filesystem and API used by the runner; do not generalize one test case to every Windows filesystem.

---

## 103 — 2e0ef0b3d0036043f71e737a3e3880b37e8637b2

**Message:** test: compare opened cache root identity on Windows  
**Author/date:** silicon-valley-mafia; exact timestamp not independently recovered in this checkpoint  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adjusts the Windows test path for checking that an opened cache root and its public directory path represent the same filesystem object. The test uses the opened-root identity contract, rather than relying on a Unix-specific path or metadata assumption.

### Root cause / motivation
The new Windows metadata tests need to validate the same invariant as the production code: the opened root must continue to identify the directory selected by the configured path. The test adjustment makes that comparison platform-appropriate.

### Status
**Windows test comparison refined.** This is a test-only change; no production behavior changes.

### Classification
**Cross-platform test correction.**

### Pros
- Targets the actual opened-root identity invariant used by the cache implementation.
- Reduces platform-specific false negatives caused by comparing metadata in a Unix-oriented manner.

### Cons / risks / edge cases
- It is test coverage, not a production-code hardening patch.
- The exact behavior still needs native Windows CI execution; no such run was triggered by this documentation task.

---

## 104 — 65ae5cfd5e5b898177d04ce1ad5244620638ccdc

**Message:** fix: disable cache when preference root is unavailable  
**Author/date:** silicon-valley-mafia; 2026-12-02 (exact time not recovered in this checkpoint)  
**Files:** backend/datadir/cache_location.go, backend/datadir/datadir_test.go.

### Code changes
- Introduces an explicit process-wide cache-unavailable state and ErrCacheUnavailable.
- Adds SetCacheUnavailable to clear the current cache base/marker configuration while retaining a state that prevents the resolver from selecting the OS-default cache implicitly.
- Updates SetCache and SetCustomCache to reset the unavailable state when a new explicit override is installed.
- Changes CustomCacheConfigured so the unavailable state is treated as a configured cache choice for purposes of preventing fallback.
- Changes CacheDir and ValidateCacheVolume to return ErrCacheUnavailable while this state is active.
- Adds tests covering the unavailable state and the fact that normal default-cache resolution is not silently resumed.

### Root cause / motivation
The shared preference loader must distinguish “no cache preference exists” from “the preference root or selected cache cannot be trusted.” The earlier fail-closed sentinel used an invalid override path; this commit makes the state explicit and gives cache callers a typed error rather than allowing an OS-default fallback.

### Status
**Explicit disabled-cache state implemented in the datadir layer.** When preference-root availability is uncertain, cache resolution and volume validation now return ErrCacheUnavailable instead of selecting a different cache directory.

### Classification
**Configuration safety fix + new error/state + regression tests.**

### Pros
- Makes the fail-closed state explicit instead of encoding it as a fake path.
- Prevents accidental writes to the OS cache when the preference directory is unavailable.
- Provides a typed error callers can handle separately from ordinary cache-path errors.

### Cons / risks / edge cases
- The cache-unavailable state is process-global; initialization order and tests must reset it correctly to avoid cross-test leakage.
- Every cache consumer must respect ErrCacheUnavailable. The following commits propagate it through thumbnail and upload paths.
- A user may temporarily lose all cache-dependent behavior until the persistent preference root becomes accessible or a valid explicit override is installed.

---

## 105 — e311f71c00b2838d8fd1e6cc57901da71801a317

**Message:** fix: propagate unavailable cache state to thumbnails  
**Author/date:** silicon-valley-mafia; date not fully surfaced in this checkpoint  
**Files:** backend/thumbnail/cache.go, internal/app/media.go, backend/thumbnail/cache_test.go.

### Code changes
- Changes thumbnail cache directory resolution to check whether a cache override is configured before falling back to the platform cache directory.
- When the cache has been explicitly disabled by SetCacheUnavailable, thumbnail cache construction now returns the cache-unavailable error rather than selecting an OS-default thumbnail directory.
- Updates the app media wiring to handle failure to resolve the thumbnail cache directory and pass the failure through the cache initialization path.
- Adds test coverage for thumbnail cache behavior when the preference root is unavailable.

### Root cause / motivation
Commit 104 added ErrCacheUnavailable at the datadir boundary. Thumbnail cache selection still had a fallback path that could interpret an unavailable configured cache as “no custom cache” and use the platform default. That would defeat the fail-closed guarantee for thumbnail writes.

### Status
**Thumbnail fallback path updated to honor disabled cache state.** Thumbnail cache setup no longer silently switches to the OS cache after the preference root is declared unavailable.

### Classification
**Cross-layer correctness/security fix + regression test.**

### Pros
- Propagates the explicit cache-unavailable state into thumbnail cache selection.
- Prevents thumbnail reads/writes from using a different filesystem after an unsafe/missing preference root.
- Adds a regression test at the thumbnail layer.

### Cons / risks / edge cases
- Any caller that assumes a thumbnail cache always exists must handle initialization failure.
- The changed path covers thumbnail cache resolution and app media wiring; other cache consumers still need independent review.
- No tests were run during this documentation audit.

---

## 106 — caab7437c81d0c57bbfb876225b6d668c288fed1

**Message:** fix: keep upload staging disabled without a cache root  
**Author/date:** silicon-valley-mafia; date not fully surfaced in this checkpoint  
**File:** backend/services/file/service.go.

### Code changes
Changes upload staging selection so it checks whether any cache choice is configured/disabled, rather than only checking whether a usable cache base path is returned. When cache configuration is present but unavailable, the service does not fall back to a source-local temporary file path.

### Root cause / motivation
The upload service supports source-local staging when no custom cache is selected. That fallback is useful for normal operation, but unsafe when a selected cache preference exists and its persistent root cannot be read. Using a source-local path would bypass the configured storage policy and could silently continue writing despite cache being explicitly disabled.

### Status
**Upload staging now honors the disabled-cache state in the changed path.** It does not select source-local fallback when the cache state is explicitly unavailable.

### Classification
**Upload correctness/security fix.**

### Pros
- Prevents an unsafe fallback from bypassing cache-unavailable state.
- Keeps the distinction between “no cache selected” and “cache is configured but unavailable.”
- Preserves source-local staging for the legitimate no-custom-cache case.

### Cons / risks / edge cases
- Uploads that need scratch storage can fail while the preference root is unavailable, even if a source directory is writable; this is a deliberate fail-closed trade-off.
- Other staging entry points must use the same configured-versus-absent distinction.
- No new tests are included in this commit according to the reviewed file scope.

---

## 107 — 35c24953335dd3ba25eef296ac701e6022bc8850

**Message:** test: expect unavailable cache when preference root is missing  
**Author/date:** silicon-valley-mafia; date not fully surfaced in this checkpoint  
**File:** backend/datadir/datadir_test.go.

### Code changes
Updates a datadir test to expect ErrCacheUnavailable when the preference root is missing/unavailable, instead of expecting the cache resolver to silently choose the default OS cache.

### Root cause / motivation
The new explicit disabled-cache state in commit 104 changes the API contract. The old expectation assumed that an unavailable preference root should behave like an absent preference; the revised test distinguishes those two states.

### Status
**Test contract updated to match the new fail-closed behavior.** No production code changes.

### Classification
**Regression-test correction.**

### Pros
- Ensures future changes do not reintroduce OS-default fallback for an unavailable preference root.
- Makes the absent-versus-unavailable distinction explicit in tests.

### Cons / risks / edge cases
- The test validates only the datadir resolver contract; thumbnail and upload layers have separate tests/logic.
- No runtime code changes.

---

## 108 — b12aee1d1a1cc786e7a249ad36d52eeda19a8395

**Message:** fix: fail closed when cache preference root is unavailable  
**Author/date:** silicon-valley-mafia; date not fully surfaced in this checkpoint  
**Files:** backend/datadir/cache_location.go, backend/datadir/datadir.go.

### Code changes
- Changes OpenCacheFile so it checks cache-unavailable/configured state before computing or inferring a platform cache root. It returns ErrCacheUnavailable instead of classifying a cache-owned file against the OS default.
- Changes relativeToCacheDir / RemoveTempFile ownership classification so a cache-unavailable state is not interpreted as an external file or a default-cache location.
- Ensures cache-owned source opening and temp cleanup fail closed when the preference root is unavailable, rather than using an inferred cache path or potentially deleting a file under a different root.

### Root cause / motivation
Commits 104–106 propagated cache-unavailable handling into datadir resolution, thumbnails and upload staging, but source classification and temp cleanup still had places where they could infer the platform-default cache path after preference loading failed. This commit closes those fallback paths.

### Status
**Fail-closed state propagated to cache-source classification and temp cleanup.** The affected helpers now return the explicit unavailable error rather than inferring the OS-default cache root.

### Classification
**Filesystem/configuration safety fix + cross-layer propagation.**

### Pros
- Prevents cache-owned file operations from bypassing unavailable preference state.
- Keeps source ownership checks and cleanup consistent with thumbnail and upload behavior.
- Avoids accidentally deleting or opening files under a different inferred cache directory.

### Cons / risks / edge cases
- Temp cleanup may be refused while the preference root is unavailable, leaving orphaned scratch data until cache ownership can be safely re-established.
- Callers must preserve ErrCacheUnavailable instead of converting it to an “external path” fallback.
- No tests were run during this documentation audit.

---

## 109 — 9c76e1a960f636dc33d2ac45b39ab6538cb3ce54

**Message:** fix: honor explicit platform cache overrides  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/service.go, internal/app/media.go.

### Code changes
Introduces CacheOverrideConfigured as a predicate distinct from CustomCacheConfigured. CustomCacheConfigured continues to mean a user-selected cache base that carries removable-volume marker validation. CacheOverrideConfigured means any explicit cache override is installed, including platform-managed roots configured with SetCache.

Updates thumbnail and file-service cache selection to use the broader predicate where they need to honor an explicit cache root without assuming that every override is a removable volume requiring a marker.

### Root cause / motivation
The previous cache API used CustomCacheConfigured for multiple meanings. That is too narrow for platform-owned cache roots (such as app-private mobile storage) and too broad if interpreted as “all overrides require removable-volume marker checks.” The new predicate separates “an explicit cache root exists” from “this is a user-selected custom volume with a marker.”

### Status
**Predicate distinction introduced in the reviewed implementation.** The verified four-file diff adds the predicates and updates datadir tests, file-service temp placement, and app thumbnail-cache selection.

### Classification
**API/semantic refactor + cross-platform cache correctness.**

### Pros
- Separates explicit cache configuration from removable-volume validation.
- Allows platform-managed cache roots to be honored without requiring a user-created volume marker.
- Reduces accidental fallback when an explicit platform cache is present.

### Cons / risks / edge cases
- Callers must choose the correct predicate. Using CustomCacheConfigured for all explicit roots can cause wrong fallback; using CacheOverrideConfigured to trigger marker validation could reject platform-managed storage.
- The process-global state and platform-specific initialization order need careful testing.
- Marker validation and explicit override detection remain separate predicates; callers must select the correct one.

---

## 110 — 78e71fdebb93cce528808194a267a2ee8d6ba606

**Message:** fix: recreate removed video thumbnail workspaces  
**Files:** backend/media/video_thumbnails.go, backend/media/video_thumbnails_test.go.

### Code changes
The diff changes lifecycle handling for video-thumbnail workspaces:
- Stores metadata for the opened workspace directory so later cleanup can compare the current path with the originally opened directory object.
- Uses os.SameFile before path-based cleanup so a replacement directory at the workspace path is not removed.
- Recreates a workspace directory when a previous cleanup/removal left it absent, rather than assuming the directory is still present.
- Adds tests covering the workspace's cleanup/recreation behavior.

### Root cause / motivation
Video-thumbnail workspaces are transient, but a selected cache root can be replaced or removed while the workspace is live. Cleanup based solely on the remembered path can then target a different directory. Retaining opened-directory identity protects cleanup; recreation addresses the complementary case where the workspace was genuinely removed and a subsequent operation needs it again.

### Status
**Workspace identity-aware cleanup and recreation behavior added in the changed code.** Verified files are backend/media/video_thumbnails.go and backend/media/video_thumbnails_test.go.

### Classification
**Filesystem-safety fix + workspace lifecycle correction + tests.**

### Pros
- Prevents cleanup from deleting a replacement workspace path.
- Allows future thumbnail work to recover after the original workspace has been removed.
- Brings video-thumbnail scratch closer to the pinned-root safety model used by other cache-owned temp files.

### Cons / risks / edge cases
- Identity metadata can become stale and must be refreshed when a new workspace root is created.
- If the original root is unavailable, cleanup should fail safely and may leave scratch data behind.
- The added regression test verifies recreation after another process removes the remembered workspace directory.

---

## 111 — 9c7835cb1e60992b335762785f3bbfff031f490e

**Message:** ci: test media workspaces on desktop platforms  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:43:10 UTC  
**File:** .github/workflows/ci.yml.

### Code changes
Changes the native desktop cache test command to `go test -count=1 ./backend/datadir ./backend/thumbnail ./backend/media`, adding the media package to the existing datadir and thumbnail tests.

### Root cause / motivation
The video-thumbnail workspace code now depends on path identity, directory cleanup and recreation semantics. Those filesystem behaviors vary across supported desktop platforms, so the workflow adds native execution coverage.

### Status
**Native CI coverage expanded in the workflow.** This commit changes CI configuration only; it does not provide a completed test-run result.

### Classification
**CI test-coverage improvement.**

### Pros
- Adds native platform execution for another cache/workspace-sensitive package.
- Helps exercise cleanup and directory identity semantics on actual desktop filesystems.

### Cons / risks / edge cases
- Additional native tests increase CI duration and may require platform-specific skips.
- This commit changes the native desktop test command; the final workflow matrix must still be reviewed as part of the PR-head audit.
- No CI run was independently executed in this documentation audit.

---

## 112 — 469c74a8498a7e499457d486038eb8f2fd216e7a

**Message:** docs: clarify Windows cache profile boundaries  
**File:** docs/architecture/cache-storage.md.

### Code changes
Updates `docs/architecture/cache-storage.md` with a Windows profile/process-boundary section. It documents APPDATA as the persistent config root, LOCALAPPDATA as the default cache root, GUI-launched CLI inheritance of environment/preferences, isolation across separate APPDATA profiles, possible shared default cache when LOCALAPPDATA is shared, and fail-closed behavior when the persistent preference root is unavailable.

### Root cause / motivation
The PR now has explicit cache behavior across desktop and platform-managed roots. Windows path semantics and default profile/cache locations need to be documented alongside the opened-root and preference handling rules.

### Status
**Windows profile-boundary documentation added in `docs/architecture/cache-storage.md`.** No runtime behavior changes.

### Classification
**Documentation / platform architecture note.**

### Pros
- Makes Windows cache/profile/data directory assumptions easier to understand.
- Complements the cross-platform metadata tests and explicit cache-root predicates.

### Cons / risks / edge cases
- Documentation must be updated if the app's Windows storage convention changes.
- The documented environment behavior remains coupled to Go's Windows UserConfigDir and UserCacheDir resolution and should be revisited if those platform conventions change.
- No code or test behavior changes.

---

## Checkpoint after commit 112

- **Diffs reviewed:** 112 / 522.
- **Last audited SHA:** 469c74a8498a7e499457d486038eb8f2fd216e7a.
- **Next source commit:** retrieve from compare page 7; do not infer it from a truncated page response.
- **Metadata:** subjects, dates and full changed-file lists for commits 109–112 were rechecked against GitHub commit metadata; remaining review is semantic against later changes, not missing inventory.
- **CI execution:** not run during this documentation audit. The PR discussion's 12/12 result remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 113–522 remain unaudited.


---

## 113 — 25446536e2303599a8bdcfddc2e110f400292135

**Message:** test: allow filesystem inode reuse for thumbnail workspace  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:46:30 UTC  
**File:** backend/media/video_thumbnails_test.go.

### Code changes
Removes the test's saved FileInfo for the first video-thumbnail workspace and the later os.SameFile comparison between the deleted workspace and the recreated one. The test still removes the first workspace and asserts that ensureDir returns a usable directory at a different path.

### Root cause / motivation
After a directory is removed, a filesystem may reuse its inode number quickly. Asserting that a recreated directory must have a different SameFile identity can therefore be flaky and is not a reliable test of the product requirement. The relevant contract is that the cached path is recognized as missing and a usable workspace is recreated.

### Status
**Test made less dependent on filesystem inode-allocation behavior.** Production code is unchanged. The regression test continues to require workspace recreation but no longer treats inode non-reuse as a portable guarantee.

### Classification
**Test reliability fix.**

### Pros
- Avoids a false test failure caused by legitimate inode reuse.
- Retains the meaningful assertion that ensureDir produces a valid workspace after the old one is removed.

### Cons / risks / edge cases
- The test no longer proves the recreated directory has a different SameFile identity; it proves only that a different path is returned and that it is a directory.
- It is a test-only correction and does not change cleanup semantics.
- No tests were run during this documentation audit.

---

## 114 — cd0bed7524bb4677d33b8d5dc20999c46d9905ea

**Message:** fix: disable thumbnails when default cache is unavailable  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:48:35 UTC  
**Files:** docs/architecture/cache-storage.md, internal/app/cache_location_test.go, internal/app/media.go.

### Code changes
- Changes thumbnailCacheDir so an error or empty result from datadir.CacheDir always disables the disk thumbnail cache by returning an empty path.
- Removes the previous desktop fallback that selected a shared os.TempDir()/TDrive directory when no custom cache override was configured.
- Adds TestThumbnailCacheDisablesDiskCacheWhenDefaultCacheRootIsUnavailable. It makes the platform cache root unavailable through OS-specific environment setup and asserts thumbnailCacheDir returns an empty string instead of a shared temporary path.
- Documents the same fail-closed rule for an unavailable default cache root.

### Root cause / motivation
Thumbnail cache data is disposable, but the previous desktop fallback could write it into a shared system temporary directory whenever the platform's default cache root could not be resolved. That fallback weakened cache isolation and made an unavailable default cache look like a valid alternate storage location.

### Status
**Default-cache failure now disables disk thumbnail caching in the changed application path.** The behavior is no longer limited to a user-selected custom cache: even when no custom selection exists, failure to resolve the OS cache does not spill into shared temp storage.

### Classification
**Cross-platform storage correctness fix + regression test + architecture documentation.**

### Pros
- Removes an implicit fallback into shared system temporary storage.
- Keeps thumbnail cache data confined to the resolved TDrive cache root.
- Tests the failure mode using platform-specific environment variables.

### Cons / risks / edge cases
- Thumbnail features that assume a disk cache path must tolerate caching being disabled.
- This change concerns thumbnail cache resolution; other cache-backed services need their own failure handling.
- Test behavior depends on the OS-specific rules for UserCacheDir and may be skipped or adjusted on unsupported operating systems.
- No tests were run during this documentation audit.

---

## 115 — 21ce56cdd06ee5997159bfbe7259a2ab5df8e2b3

**Message:** fix: reject default cache overlap with persistent data  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:55:20 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Changes default CacheDir resolution to call resolveDefaultCacheDir rather than resolving os.UserCacheDir directly.
- Adds resolveDefaultCacheDir. It resolves the OS cache root, resolves TDrive's persistent data directory through Dir, computes the TDrive cache child, and rejects lexical overlap between the cache and persistent data locations.
- Attempts to detect existing symlink/junction aliases by resolving the persistent data directory and, when possible, the cache base or cache child. It rejects resolved paths that overlap the persistent application-data directory.
- Adds TestDefaultCacheDirRejectsPersistentDataOverlap with same-root, cache-nested-under-data, and data-nested-under-cache cases. It controls APPDATA/LOCALAPPDATA on Windows and XDG_CONFIG_HOME/XDG_CACHE_HOME on Linux.

### Root cause / motivation
The custom-cache selector already prevents overlap with TDrive's persistent data, but the default cache path had not applied the same rule. Launchers and service managers can override Windows APPDATA and LOCALAPPDATA; Linux can also set XDG config/cache roots to the same or nested paths. Without an overlap check, disposable cache files could be placed inside persistent application data, or cache creation could affect the same directory tree as durable state.

### Status
**Lexical overlap and several existing-alias cases are rejected for the default cache root.** The first implementation attempts symlink resolution when the relevant final paths exist. Commit 116 improves this by resolving the longest existing prefix when the cache child is missing.

### Classification
**Storage-boundary safety fix + regression tests.**

### Pros
- Applies persistent-data separation to the default cache, not only user-selected removable drives.
- Covers same-root and nested-root configurations.
- Checks existing canonicalized aliases where full-path symlink resolution succeeds.
- Makes the OS-provided cache root subject to the same data-separation principle as a custom cache.

### Cons / risks / edge cases
- The initial implementation can miss a symlink or junction in an existing parent when the final cache child does not yet exist and full-path EvalSymlinks fails. Commit 116 addresses this specific missing-child case.
- Environment-variable tests cover Windows and Linux in this commit; macOS-specific cache-root behavior is added to the symlink test later.
- A rejected overlap makes cache-backed functionality unavailable rather than attempting a fallback.
- No tests were run during this documentation audit.

---

## 116 — b9a6a68090b4358605966b9d0e7e66d8269a93dd

**Message:** fix: detect cache overlap through missing symlink parents  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:56:20 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Changes resolveDefaultCacheDir to call resolveExistingPath(cacheRoot) and compare the resulting canonical path with both the lexical persistent-data path and the resolved persistent-data path.
- Adds resolveExistingPath. It converts the requested path to an absolute path, repeatedly walks toward the filesystem root while components do not exist, resolves the longest existing prefix with EvalSymlinks, and appends the missing suffix components in reverse order.
- Returns non-ENOENT resolution failures instead of silently ignoring them.
- Adds TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData. The test makes the cache parent a symlink into the persistent TDrive data directory, leaves the next child absent, and asserts CacheDir rejects the overlap without creating the cache path.

### Root cause / motivation
Commit 115's full-path EvalSymlinks attempt cannot resolve a cache path whose final child is absent, even when an existing parent is a symlink or junction into persistent data. The resolver could therefore miss the overlap before directory creation. This commit canonicalizes the longest existing prefix and then restores the missing components to obtain the effective target path before any cache directory is created.

### Status
**Missing-child symlink-parent detection implemented in the default-cache overlap path.** The new test verifies the cache directory remains absent after rejection. This is a direct follow-up to the limitation identified in commit 115.

### Classification
**Filesystem path-resolution fix + regression test.**

### Pros
- Detects redirection through an existing symlink/junction parent even when the final cache directory is not created yet.
- Avoids relying on EvalSymlinks succeeding for the complete path.
- Rejects resolution errors other than a missing component.
- Tests that the overlap guard stops before creating the unsafe cache path.

### Cons / risks / edge cases
- The helper's correctness depends on accurately distinguishing absent components from permission or I/O errors while walking ancestors.
- Platform-specific junction/symlink semantics still need native coverage.
- The new test is skipped on Windows in this commit; Windows junction coverage is added elsewhere in the PR.
- No tests were run during this documentation audit.

---

## 117 — bfc832a1d564906dc23dd727debf2d4dc6ed9c77

**Message:** test: target cache symlink into persistent data  
**Git author/date:** silicon-valley-mafia — 2026-12-01 23:56:43 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adjusts TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData:
- Resolves the actual persistent TDrive data directory first.
- Creates the cache-parent symlink pointing directly to that resolved data directory rather than to the parent environment root.
- Sets XDG_CACHE_HOME to a missing child below that symlink and keeps the no-cache-creation assertions.

### Root cause / motivation
The earlier test fixture linked to dataBase, while Dir resolves the actual application directory beneath that base. The test therefore risked pointing the cache alias at the wrong level and not exercising the exact overlap boundary the production code is intended to reject.

### Status
**Test fixture corrected to target the actual TDrive persistent data directory.** No production behavior changes.

### Classification
**Regression-test fixture correction.**

### Pros
- Makes the test alias point at the exact persistent-data directory returned by Dir.
- Better isolates the missing-child-below-symlink scenario.

### Cons / risks / edge cases
- The test still skips Windows because creating directory symlinks may require elevated privileges; dedicated Windows junction tests exist later in the history.
- No production code or additional test scenario is added.
- No tests were run during this documentation audit.

---

## 118 — 2da856f8994b92c557f8ad48e97a4bec643505bd

**Message:** test: isolate Windows config and cache roots  
**Git author/date:** silicon-valley-mafia — 2026-12-02 00:45:10 UTC  
**Files:** .github/workflows/ci.yml, backend/auth/logout_test.go.

### Code changes
- Expands the native desktop test command to run go test -count=1 ./backend/datadir ./backend/auth ./backend/thumbnail ./backend/media, adding the auth package to the existing datadir, thumbnail and media packages.
- Changes the auth logout test fixture to create separate dataRoot and cacheRoot temporary directories.
- Sets XDG_CONFIG_HOME and HOME to dataRoot and XDG_CACHE_HOME to cacheRoot on Unix-like runners; sets AppData to dataRoot and LocalAppData to cacheRoot on Windows.
- Documents in the test fixture why the roots must remain distinct: Windows resolves persistent configuration and OS cache through different environment variables, and the production overlap guard now correctly rejects a fixture that points both at one root.

### Root cause / motivation
The new default-cache overlap guard exposed an assumption in the logout test fixture: it intentionally mapped persistent data and disposable cache into the same temporary directory. On Windows, that makes UserConfigDir and UserCacheDir overlap and causes the test to fail before it can test logout behavior. The fixture now models the intended production separation.

### Status
**Test fixture and native CI coverage updated.** The change adds auth logout tests to the native desktop package set and separates persistent/cache roots in the fixture.

### Classification
**CI coverage improvement + regression-test fixture fix.**

### Pros
- Prevents the auth tests from failing for a fixture-only storage overlap.
- Exercises logout behavior on each native desktop runner alongside cache/media packages.
- Makes the intended persistent-versus-disposable directory separation explicit in tests.

### Cons / risks / edge cases
- The native test set is broader and may increase CI runtime.
- Any other tests that deliberately set APPDATA and LOCALAPPDATA to the same path may need fixture updates.
- This commit changes CI configuration but does not include a CI run result.

---

## 119 — 3db96002d827041aac39dd70a63ba3d3edc569f8

**Message:** fix: prevent updater cache fallback on path conflicts  
**Git author/date:** silicon-valley-mafia — 2026-12-02 00:46:36 UTC  
**Files:** internal/app/updates.go, internal/app/updates_test.go.

### Code changes
- Changes UpdateService.initUpdater so any error from datadir.CacheDir disables automatic updates and returns before constructing the updater. Previously, the explicit early return applied only when a custom removable cache was configured.
- Adds a comment explaining that updater.New can otherwise choose its own os.UserCacheDir fallback, which would bypass datadir's default-cache overlap guard.
- Adds TestUpdaterDoesNotFallBackWhenDefaultCacheOverlapsPersistentData. It makes the platform cache and persistent config roots equal (APPDATA/LOCALAPPDATA on Windows or XDG config/cache roots on Linux), initializes the update service, and asserts the updater is not created and no updates directory appears under persistent data.

### Root cause / motivation
The new default-cache overlap validation only protects callers that honor its error. The updater constructor has its own default-cache resolution path. If app startup passed an empty/unusable cache directory after datadir.CacheDir failed, updater.New could silently choose its own OS cache and create update files in an overlapping or otherwise disallowed location.

### Status
**Automatic updater initialization now honors every CacheDir failure in the changed app path.** It no longer relies on CustomCacheConfigured to decide whether a cache error is fatal, and the regression test covers the default-cache overlap case.

### Classification
**Cross-service fail-closed fix + regression test.**

### Pros
- Prevents updater.New from bypassing the central cache-root validation.
- Ensures default and custom cache failures have consistent fail-closed semantics.
- Tests that the updater does not create an updates directory under persistent application data.

### Cons / risks / edge cases
- Automatic updates are disabled whenever CacheDir cannot resolve any safe cache root, even if updater.New could otherwise find an OS cache. This is intentional to keep one source of truth.
- Callers must surface or log the reason so users can distinguish an unavailable cache from an unavailable update service.
- The test is environment-controlled for Windows and Linux; other platforms need equivalent coverage or a justified skip.
- No tests were run during this documentation audit.

---

## 120 — e16237180ea9c60bf8bcd6d22c3b3bb38da565a1

**Message:** test: exercise cache symlink guard on macOS  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:14:06 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Expands TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData to exercise the platform's actual default cache-root behavior:
- Restricts the test to Linux and macOS, skipping Windows in this test because that platform's junction behavior is covered separately.
- Uses datadir.Set to establish the persistent data base instead of relying on XDG_CONFIG_HOME for all systems.
- On Linux, sets XDG_CACHE_HOME to a missing child below a symlink into the actual TDrive data directory.
- On macOS, accounts for Go ignoring XDG_CACHE_HOME: creates a temporary HOME, makes HOME/Library, and symlinks HOME/Library/Caches directly into the persistent TDrive data directory.
- Keeps the assertions that the would-be cache child does not exist before the call and remains absent after CacheDir rejects the overlap.

### Root cause / motivation
The prior symlink-overlap regression used XDG_CACHE_HOME, but macOS's UserCacheDir uses the platform-defined Library/Caches path rather than the Linux XDG variable. The test could therefore pass without exercising the macOS default-cache resolver. This commit makes the symlink target follow the platform's real path semantics.

### Status
**Linux and macOS test setup now targets each platform's actual default-cache root convention.** No production code changes.

### Classification
**Cross-platform regression-test improvement.**

### Pros
- Makes the symlink-overlap test meaningful on macOS instead of assuming Linux environment-variable behavior.
- Preserves a single test of the same persistent-data safety property across two desktop platforms.
- Explicitly documents why the macOS fixture uses HOME/Library/Caches.

### Cons / risks / edge cases
- Windows is skipped in this test; Windows junction/case semantics are addressed by separate tests in the surrounding history.
- Test correctness depends on Go's macOS UserCacheDir convention remaining HOME/Library/Caches.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 120

- **Diffs reviewed:** 120 / 522.
- **Last audited SHA:** e16237180ea9c60bf8bcd6d22c3b3bb38da565a1.
- **Next source commit:** retrieve from compare page 7 (commits 121–140); the first remaining compare SHA will be checked again before the next batch.
- **Metadata correction:** commits 109–112 now have verified subjects, author timestamps and exact file inventories from GitHub commit metadata.
- **Cross-commit finding:** the default OS cache is now subject to the same persistent-data separation principle as a user-selected cache. The longest-existing-prefix resolver handles a missing child under a symlink/junction parent; thumbnail disk caching and automatic updates fail closed when no safe default cache is available.
- **CI execution:** no tests were run during this documentation audit. PR comments' 12/12 success report remains author-reported pending direct Actions API verification.
- **No claim of PR completion:** commits 121–522 remain unaudited.


---

## 121 — 4393ff2a30af28b4dfa523ac40190beda10d9099

**Message:** fix: scope native photo staging to iOS  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:15:39 UTC  
**Files:** backend/auth/logout.go, backend/auth/logout_test.go, internal/app/photo_backup_staging.go, internal/app/photo_backup_test.go.

### Code changes
- Restricts cleanup of the native Photos bridge directory named TDrivePhotoBackup to iOS in backend/auth/logout.go. Desktop and Android logout still clear TDrive-owned cache/photo-backup staging, but no longer remove a same-named directory under the process OS cache.
- Restricts the TDrivePhotoBackup system-cache root in validateNativePhotoBackupPath to iOS. Desktop and Android no longer treat the process default cache directory as an additional trusted native staging root.
- Adds a desktop regression test that creates a same-named directory under the OS default cache and verifies that the desktop process rejects a path beneath it as a native photo-backup staging path.
- Updates the logout test so on non-iOS platforms it places a sentinel file under the OS cache TDrivePhotoBackup directory and asserts full logout preserves it; on iOS, the native staging directory remains included in the set of roots that logout cleans.

### Root cause / motivation
TDrivePhotoBackup is owned by the native iOS Photos bridge under the iOS app's Library/Caches directory. The previous platform-agnostic code treated the same name under any OS cache root as trusted staging and deleted it during logout. On desktop this could remove an unrelated same-named directory under LOCALAPPDATA or another user cache.

### Status
**Native Photos staging trust and cleanup are now iOS-scoped in the changed code.** Desktop/Android processes retain only the app-owned cache roots as trusted staging roots.

### Classification
**Platform ownership/security fix + logout behavior correction + regression tests.**

### Pros
- Prevents desktop logout from deleting unrelated system-cache content.
- Prevents desktop validation from trusting arbitrary files merely because they live under a TDrivePhotoBackup path in the default OS cache.
- Keeps the special native Photos bridge behavior available on iOS.

### Cons / risks / edge cases
- Other native bridge platforms would need explicit treatment if they later create the same directory.
- The regression test simulates a desktop path and does not execute the iOS native Photos bridge.
- No tests were run during this documentation audit.

---

## 122 — 9fc5e746f7801b551099774ed3224c9469c72dea

**Message:** test: cover Windows cache path casing aliases  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:17:07 UTC  
**Files:** backend/auth/logout_test.go, backend/datadir/datadir_test.go, internal/app/updates_test.go.

### Code changes
- Changes Windows environment-variable setup in the auth logout, cache-overlap and updater-overlap tests to use the canonical APPDATA and LOCALAPPDATA names.
- Adds TestDefaultCacheDirRejectsCaseInsensitiveWindowsOverlap. It sets APPDATA and LOCALAPPDATA to the same temporary directory using different letter casing, resolves the data root, and requires CacheDir to reject the overlap.
- Updates other Windows tests to use uppercase APPDATA/LOCALAPPDATA consistently, including default-cache and custom-cache preference tests.

### Root cause / motivation
Windows environment-variable names and filesystem paths are case-insensitive in their normal usage. A test using differently cased variable spellings or directory strings must not accidentally bypass the overlap guard. The test also needs to exercise the same environment variables that Go's Windows UserConfigDir and UserCacheDir actually read.

### Status
**Windows environment/case test coverage corrected and extended.** The production overlap resolver is not changed; this commit makes the test setup accurately cover a case-insensitive overlap.

### Classification
**Windows regression-test and fixture correction.**

### Pros
- Adds an explicit Windows case-only overlap scenario.
- Standardizes test setup on APPDATA and LOCALAPPDATA.
- Reduces false confidence from tests that set a differently cased variable name than expected.

### Cons / risks / edge cases
- The new case-only test is Windows-specific and skips on other operating systems.
- It covers environment/path casing but not junction identity; separate junction tests follow.
- No tests were run during this documentation audit.

---

## 123 — 24587f74c5d80fa6c624ef14b7d63c2e968389ec

**Message:** test: reject Windows cache junction aliases  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:18:48 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds TestDefaultCacheDirRejectsMissingChildBelowWindowsJunctionIntoPersistentData:
- Runs only on Windows.
- Resolves the actual TDrive persistent data directory.
- Uses cmd.exe with mklink /J to create a directory junction from a separate cache-looking path into that persistent directory.
- Sets LOCALAPPDATA to a missing child below the junction.
- Verifies that the would-be cache root does not exist before CacheDir is called, that CacheDir rejects the overlap, and that the path remains absent afterward.
- Skips the test if junction creation is unavailable in the runner.

### Root cause / motivation
Windows redirected profiles commonly use directory junctions. A path can therefore look separate from persistent data while resolving into the same directory. A symlink-oriented Unix test is not sufficient to establish Windows behavior, especially when Go's path canonicalization may preserve a junction's written spelling.

### Status
**Windows-specific junction regression scenario added.** This commit changes tests only; the production junction-identity implementation follows in commit 125.

### Classification
**Platform-specific security regression test.**

### Pros
- Exercises a Windows junction rather than assuming a Unix symlink has equivalent resolution behavior.
- Confirms the missing cache child is not created beneath persistent data.
- Uses a real directory junction created through the native Windows command.

### Cons / risks / edge cases
- The test skips if mklink /J is unavailable or fails.
- It covers a default-cache alias with a missing child; custom-cache junction cases are added in the next commit.
- No tests were run during this documentation audit.

---

## 124 — 83b5c8287b3d5d4a886e92fccda1001d042ffa61

**Message:** test: cover Windows cache junction overlaps  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:19:36 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
- Extracts createWindowsDirectoryJunction(t, link, target) so tests can create and clean up directory junctions consistently.
- Changes the default-cache junction test to use the shared helper. Cleanup now reports a junction-removal error unless the path is already absent.
- Adds TestLoadCustomCacheLocationRejectsWindowsJunctionBaseIntoPersistentData. It selects a cache base that is a junction into the persistent TDrive data directory, persists a matching marker, and verifies preference loading fails closed, CustomCacheConfigured remains true, CacheDir fails, and no TDrive cache child is created in persistent data.
- Adds TestLoadCustomCacheLocationRejectsWindowsCacheChildJunctionIntoPersistentData. It creates a junction at the TDrive cache-child location under an otherwise valid base and verifies the custom preference is rejected and remains unavailable.

### Root cause / motivation
Commit 123 covers only the default cache root. Custom cache selection has two additional alias boundaries: the chosen base itself can be a junction into persistent data, or the TDrive child under the selected base can be a junction into persistent data. Both must fail closed, not just the default-root case.

### Status
**Windows custom-cache junction tests added for both the base and cache-child cases.** This commit is test/helper-only; the shared production overlap implementation follows in commit 125.

### Classification
**Platform-specific regression-test expansion.**

### Pros
- Reuses one junction helper and performs checked cleanup.
- Covers both custom cache base and child-directory aliasing.
- Asserts the cache remains disabled and no persistent-data cache child is created.

### Cons / risks / edge cases
- Tests skip if Windows junction creation fails.
- The tests establish the intended behavior but do not implement it; production code is changed next.
- No tests were run during this documentation audit.

---

## 125 — 5d9a37a8dc4a409f33e00fff23d2055479e39e00

**Message:** fix: detect cache overlaps through Windows junctions  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:23:26 UTC  
**Files:** backend/datadir/cache_location.go, internal/app/photo_backup_staging.go.

### Code changes
- Replaces the prior lexical-only cacheLocationPathsOverlap implementation with an exported datadir.PathsOverlap function.
- PathsOverlap rejects empty? No: empty paths return false. For non-empty paths, it converts both to absolute cleaned paths; an absolute-path conversion error is treated conservatively as overlap.
- Checks direct lexical containment first.
- Adds existingPathIdentities, which walks each path upward through existing ancestors. For every existing directory prefix it records the os.FileInfo identity and the missing suffix below that prefix.
- Compares recorded prefixes with os.SameFile. If two path spellings share an existing directory object, it then compares their missing suffixes lexically to determine whether either effective path contains the other.
- Keeps cacheLocationPathsOverlap as a thin wrapper around PathsOverlap so existing datadir callers retain their internal name.
- Changes photo-backup staging's local pathsOverlap helper to delegate to datadir.PathsOverlap, so persistent-data and staging-root validation use the same alias-aware logic.

### Root cause / motivation
The preceding Windows tests use directory junctions, but lexical filepath.Rel containment and EvalSymlinks may not reliably expose every junction's target spelling. A junction can make two distinct path strings refer to the same directory object, including when the final child under the junction is not yet present. The new helper compares filesystem identity for all existing prefixes and then evaluates their remaining suffixes.

### Status
**Shared filesystem-identity overlap detection implemented for cache-location and photo-backup path checks.** The helper now catches lexical nesting and paths that share an existing directory identity through symlink/junction/mount aliases. The commit also centralizes photo-backup path overlap validation on this helper.

### Classification
**Filesystem alias-detection fix + shared API/refactor.**

### Pros
- Uses filesystem identity rather than relying solely on string canonicalization.
- Supports missing suffixes under an existing junction or symlink.
- Makes the same overlap semantics available to the photo-backup validation path.
- Treats absolute-path conversion errors conservatively as overlap, avoiding a permissive decision when normalization fails.

### Cons / risks / edge cases
- existingPathIdentities walks ancestor paths and may perform several stat calls for each input; this adds path-validation I/O.
- PathsOverlap returns false for empty inputs, so callers must not treat an empty path as a valid safe directory.
- The helper detects aliases only through existing directory prefixes; the suffix comparison is still lexical beneath the shared prefix.
- The Windows junction tests added in commits 123–124 are the key regression cases and must be included in native Windows CI.
- No tests were run during this documentation audit.

---

## 126 — a75b9abaaaf624ee9b5202009882ab8cb0af51aa

**Message:** fix: isolate Windows caches across APPDATA profiles  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:46:22 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/updater/cache.go, backend/updater/cache_test.go, docs/architecture/cache-storage.md.

### Code changes

**Windows profile-aware cache path**
- Adds dataDirectoryPath, which returns the effective persistent data path from the configured override or UserConfigDir without creating it.
- Adds cacheDirectoryPath, which resolves a configured cache base directly, or computes the default path through defaultCachePath when using the OS default.
- Adds defaultCachePath. It preserves the conventional Windows pair (APPDATA under AppData/Roaming and LOCALAPPDATA under AppData/Local) at the historical LOCALAPPDATA/TDrive path. For a nonstandard APPDATA profile that reuses LOCALAPPDATA, it generates a stable sibling directory named TDrive-profile-<profile-id>.
- Derives the profile ID from the normalized absolute persistent-data path using a SHA-256 digest, taking a 128-bit prefix. The data path is lowercased before hashing so case-only spellings on Windows produce the same namespace. It does not hash a user name or account identifier.
- Changes CacheDir and the cache-path ownership helper to use the same profile-aware cache path. OpenCacheFile also uses cacheDirectoryPath, keeping ownership checks consistent with the effective location.
- Changes relativeToCacheDir so a default-root ownership check also resolves the persistent data path and rejects classifying files beneath an overlapping default cache as cache-owned.

**Updater centralization**
- Changes updater defaultCacheDir to call datadir.CacheDir and append the updates child. It no longer independently chooses os.UserCacheDir or creates an unrelated MkdirTemp fallback when that root cannot be resolved.
- Replaces tests for the old private temporary fallback with tests that updater default cache is delegated to datadir and remains empty when datadir disables cache.

**Tests and architecture**
- Adds Windows tests for retaining the conventional profile path, separating two APPDATA profiles that share LOCALAPPDATA, and normalizing case-only differences in the profile hash.
- Updates the default-cache test to compare against defaultCachePath.
- Updates the cache-storage architecture document to describe the Windows profile-specific cache directory and the retained conventional layout.

### Root cause / motivation
Even when APPDATA and LOCALAPPDATA are separate, a launcher can point multiple TDrive instances at different APPDATA profiles while reusing the same LOCALAPPDATA root. Their persistent data directories are distinct, but a default cache rooted only at LOCALAPPDATA/TDrive would be shared. One profile's cleanup could then remove another profile's scratch data. The updater also had its own fallback logic that could diverge from the central path policy.

### Status
**Profile-specific Windows cache namespaces and centralized updater cache resolution implemented.** The conventional Windows profile keeps its historical cache path. Nonstandard APPDATA profiles receive deterministic profile-specific siblings under LOCALAPPDATA. Updater cache selection now uses datadir's central validation/resolution.

### Classification
**Cross-profile data-isolation fix + cache resolver refactor + updater integration + tests + documentation.**

### Pros
- Isolates cache and scratch data across distinct APPDATA profiles even when LOCALAPPDATA is shared.
- Preserves the conventional Windows path for normal Roaming/Local profile pairs.
- Uses a stable hash of the normalized persistent-data path instead of personal identity material.
- Makes cache ownership checks and cache creation use the same effective profile namespace.
- Removes an updater-specific temporary fallback, preventing the updater from bypassing the central cache safety checks.

### Cons / risks / edge cases
- Nonstandard Windows profiles move to a new profile-specific cache path; the previous shared LOCALAPPDATA/TDrive data is left behind and is not migrated or automatically deleted by this commit.
- Correctness depends on the conventional profile-path comparison and case normalization; native Windows tests are important.
- Profile hashing is a path namespace, not an authentication or access-control boundary. Filesystem permissions still provide actual access control.
- Updater startup now fails closed if datadir cannot provide a safe cache, even where the old implementation could have allocated an independent temporary directory.
- No tests were run during this documentation audit.

---

## 127 — bdd7cc95f749e16c35733e6532682b474a78848e

**Message:** fix: honor profile cache path in cache ownership checks  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:47:06 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes
- Removes the fallback in relativeToCacheDir that replaced an empty configured cache base with os.UserCacheDir.
- Leaves an empty base for cacheDirectoryPath to interpret as the platform default, allowing the profile-aware defaultCachePath mapping introduced in commit 126 to be used consistently.
- Extends TestWindowsDefaultCacheSeparatesDifferentAPPDATAProfiles to call relativeToCacheDir for each profile's temp file. It verifies profile B owns its own entry and does not claim profile A's cache file.

### Root cause / motivation
Commit 126 changed default cache creation and path resolution to use a profile-specific path for nonstandard APPDATA profiles. The ownership classifier still replaced an empty base with the raw UserCacheDir before calling the path helper, effectively skipping the profile mapping. That could cause cache files from a nonstandard profile to be misclassified or treated as belonging to a shared root.

### Status
**Profile-aware path mapping is now retained in the default cache ownership check.** The new test verifies that cleanup/classification in one Windows profile does not claim another profile's file.

### Classification
**Cross-profile correctness fix + regression test.**

### Pros
- Removes a duplicate/default-resolution path that bypassed profile namespace logic.
- Tests both positive ownership for the current profile and negative ownership for a sibling profile.

### Cons / risks / edge cases
- relativeToCacheDir now depends on cacheDirectoryPath correctly interpreting an empty base as the platform default.
- The regression test is Windows-specific.
- No tests were run during this documentation audit.

---

## 128 — d435d74ff4756eda44d0017f240c82ff9324cf6b

**Message:** test: resolve logout thumbnail cache through datadir  
**Git author/date:** silicon-valley-mafia — 2026-12-02 01:50:52 UTC  
**File:** backend/auth/logout_test.go.

### Code changes
- Changes the auth logout test helper setupThumbnailCache to obtain the cache root from datadir.CacheDir instead of independently resolving os.UserCacheDir and appending TDrive.
- Keeps the thumbnail child directory creation under the central cache root.
- Updates the test helper comment to state that persistent data and cache roots are intentionally separate so production's overlap guard remains active.

### Root cause / motivation
The cache path is no longer always the conventional OS cache base plus TDrive. On Windows, a nonstandard APPDATA profile can map to a profile-specific cache sibling. Tests that independently reconstruct the old path would no longer target the directory production actually uses.

### Status
**Logout test fixture now uses the production cache resolver.** No production behavior changes.

### Classification
**Test fixture alignment / regression-test correction.**

### Pros
- Avoids duplicating cache path construction in tests.
- Exercises logout against the same cache location the application resolves.
- Preserves distinct data/cache test roots.

### Cons / risks / edge cases
- Tests relying on the helper now require datadir's cache-resolution state to be initialized properly.
- No production code or behavior changes.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 128

- **Diffs reviewed:** 128 / 522.
- **Last audited SHA:** d435d74ff4756eda44d0017f240c82ff9324cf6b.
- **Next source commit:** retrieve from compare page 7; the next inventory position is commit 129.
- **Cross-commit finding:** native Photos staging under the system cache is iOS-only; Windows junction overlap checks now compare filesystem identities; nonstandard APPDATA profiles receive stable, isolated default cache roots under LOCALAPPDATA; updater cache resolution and cache ownership both use datadir's profile-aware resolver.
- **Metadata:** exact subjects, dates and changed-file lists were captured from GitHub commit metadata for each entry 121–128.
- **CI execution:** no tests were run during this documentation audit. PR discussion's 12/12 result remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 129–522 remain unaudited.


---

## 129 — 4954dcd016e274f78462ff6f3bae7e333901bc4b

**Message:** feat: trace Windows cache resolution and writes  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:07:16 UTC  
**Files:** backend/daemon/server.go, backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/service.go, backend/thumbnail/cache.go, backend/updater/download.go, docs/architecture/cache-storage.md, internal/app/app.go.

### Code changes

**Cache-resolution diagnostics**
- Adds CacheTraceEnabled, controlled by TDRIVE_CACHE_TRACE values 1, true, yes or on.
- Adds cacheSourceLabel to distinguish disabled cache, selected removable volume, explicit platform override, Windows profile-scoped default, and ordinary OS UserCacheDir default.
- Adds LogCacheConfiguration(process). It records the process role, PID, GOOS, cache source, trace-enabled state, Go's resolved config/cache roots, TDrive's persistent/cache paths, and on Windows the APPDATA, LOCALAPPDATA, USERPROFILE, TEMP, TMP and XDG_CACHE_HOME environment values and os.TempDir.
- Calls LogCacheConfiguration("gui") during GUI service startup and LogCacheConfiguration("daemon") during daemon startup.

**Write telemetry**
- Adds LogCacheWrite for known cache-directory writes and LogTempFileWrite / LogStagingWrite for temporary and staging files.
- Staging telemetry classifies storage as TDrive cache, source-local upload staging, or outside cache. The event records the component, PID, storage class, byte count and cache root where applicable.
- Cache-write failures are logged regardless of the trace switch; successful cache/staging write events are emitted when TDRIVE_CACHE_TRACE is enabled.
- Hooks telemetry into encrypted upload scratch creation, multipart upload-part staging, thumbnail cache writes and updater partial-download writes.

**Tests and documentation**
- Adds tests that distinguish a cache-owned temp from a source-local upload temp and verify the trace does not contain their filenames or payload bytes.
- Adds a Windows-focused test that verifies the selected profile-scoped cache root and records APPDATA/LOCALAPPDATA/TEMP/TMP/XDG_CACHE_HOME in startup diagnostics.
- Documents how to enable cache trace and what information is recorded.

### Root cause / motivation
The commit introduces diagnostics to understand cache selection and write placement, particularly on Windows where APPDATA/LOCALAPPDATA and launcher-provided TEMP/TMP values can affect the effective profile and temp roots. It also adds component-level byte-count telemetry so unexpected storage growth can be traced to a cache or staging producer.

### Status
**Opt-in successful-write telemetry and startup cache diagnostics added to the changed paths.** Write failures are logged even when successful-write tracing is disabled. GUI and daemon both emit configuration diagnostics.

### Classification
**Observability feature + cross-service instrumentation + tests + architecture documentation.**

### Pros
- Records the cache root and cache-source classification actually resolved by TDrive.
- Distinguishes cache writes from source-local upload scratch.
- Adds per-component write byte counts for thumbnails, uploads and updater partial downloads.
- Includes the Windows environment inputs most relevant to profile/cache-path diagnosis.
- Provides tests that guard against logging filenames or payload contents.

### Cons / risks / edge cases
- Startup diagnostics include absolute configuration/cache/temp paths and Windows environment values. Although these are written to the private application log and do not include file contents, paths can reveal local directory structure and should be treated as sensitive diagnostic data.
- TDRIVE_CACHE_TRACE gates successful write telemetry, but the startup cache-configuration record is called unconditionally by the GUI and daemon.
- In this first instrumentation commit, failures are passed to slog as raw errors. A PathError may include a full pathname; commit 130 replaces raw error text with error classes and types.
- This is logging instrumentation, not a cache quota or storage-limiting mechanism.
- No tests were run during this documentation audit.

---

## 130 — 2d0ad51f496ebfc238951f532f7f328377181d5f

**Message:** fix: isolate Windows thumbnail temp cleanup by profile  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:23:09 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/media/video_thumbnails.go, backend/media/video_thumbnails_test.go, backend/thumbnail/poster_desktop.go, docs/architecture/cache-storage.md.

### Code changes

**Privacy-safe error telemetry**
- Refines cacheSourceLabel to distinguish the conventional Windows LOCALAPPDATA default from a profile-scoped default.
- Adds cacheWriteErrorAttrs. It maps common errors to a bounded error_class such as short_write, permission_denied, not_found, already_exists, closed or operation_failed, and records only the error type.
- Explicitly avoids logging raw error strings because os.PathError includes full paths and source-local staging may contain user filenames.
- Extends Windows configuration diagnostics with the expected default Wails WebView2 user-data path, derived from UserConfigDir and the executable name.
- Extends LogStagingWrite to identify files beneath os.TempDir as os_temp_dir, in addition to TDrive cache and source-local upload staging.

**Profile-scoped video thumbnail workspaces**
- Adds videoThumbnailTempPrefixForProfile. It resolves the persistent data directory, normalizes the path, lowercases it on Windows, hashes a versioned representation, and derives a unique workspace prefix for that data profile.
- Changes video-thumbnail workspace creation to use the profile-derived prefix under os.TempDir.
- Changes stale video-thumbnail cleanup to enumerate only workspaces with the current profile's prefix.
- Adds staging telemetry for workspace creation and generated video-thumbnail frames.
- Adds video-poster workspace/frame telemetry in the desktop poster generator.
- Updates architecture documentation to state that video-preview workspaces remain session-only plaintext under os.TempDir and that stale cleanup is restricted to the current profile.

**Tests**
- Adds a Windows case-normalization test for the profile-derived temp prefix.
- Extends logging tests to check os_temp_dir classification, permission-denied error classification and the absence of leaked path/payload strings.
- Extends Windows diagnostic tests to include the expected WebView2 user-data directory.

### Root cause / motivation
Two issues are addressed. First, logging raw write errors can reveal a full source pathname through PathError. Second, multiple Windows APPDATA profiles may share one TEMP/TMP directory; a generic video-thumbnail temp prefix allows one profile's stale-temp sweep to inspect and delete another profile's live session workspace.

### Status
**Error telemetry no longer includes raw error strings in the changed logging helpers, and video-thumbnail temporary workspaces are namespaced by the persistent data profile.** Stale cleanup now scans only the active profile's prefix.

### Classification
**Privacy hardening + cross-profile temp isolation + observability enhancement + regression tests.**

### Pros
- Replaces potentially path-bearing error strings with stable error classes and Go error types.
- Differentiates the conventional Windows cache source from a profile-scoped default.
- Prevents one APPDATA profile's stale-video-temp sweep from deleting another profile's session frames.
- Keeps plaintext preview frames in OS temp rather than incorrectly moving session-only workspaces into persistent cache.
- Extends classification to generic OS-temp staging.

### Cons / risks / edge cases
- Legacy unscoped video-thumbnail workspaces are no longer swept by the profile-specific cleanup. The documentation says they are left to normal OS temp cleanup, which avoids cross-profile deletion but may leave old workspaces longer.
- The profile prefix depends on the normalized persistent-data path; any path normalization or profile-resolution change must preserve stable mapping.
- The WebView2 path is diagnostic information, not a path that this change redirects or owns.
- No tests were run during this documentation audit.

---

## 131 — 2d1b74487c37887222bb54d60af1ee1e168db866

**Message:** test: harden cache tracing and profile cleanup  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:25:18 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/media/video_thumbnails.go, backend/media/video_thumbnails_test.go, docs/architecture/cache-storage.md.

### Code changes
- Reformats the cache diagnostic attribute construction and the error-class append calls for readability.
- Adds/retains assertions that the diagnostic output includes the expected Wails WebView2 default user-data path.
- Adds/retains a test assertion that the conventional Windows cache source is labelled windows_localappdata_default.
- Adjusts the thumbnail output-read path so an empty output is converted into an explicit empty-output error before staging telemetry is emitted.
- Extends the Windows video-thumbnail profile-isolation test to verify that changing only the case of the data-profile path does not change the hashed prefix.
- Updates the architecture text to explain that old unscoped temp workspaces are left for OS cleanup and corrects the documented WebView2 path spelling.

### Root cause / motivation
This is a follow-up test and correctness pass for the diagnostic/profile-isolation work in commit 130. It stabilizes the path-casing contract and ensures that the empty-frame case is logged as a concrete failure rather than as a nominal zero-byte success.

### Status
**Focused trace assertions and Windows profile-prefix case coverage strengthened.** The patch also includes formatting cleanup and a correction to empty-frame error ordering.

### Classification
**Test hardening + small diagnostic correctness fix + documentation correction.**

### Pros
- Explicitly tests profile-prefix stability for case-only Windows path changes.
- Makes empty video-thumbnail output a classified error before logging.
- Keeps the trace helpers readable after their initial multi-function addition.

### Cons / risks / edge cases
- This is a narrow follow-up; it does not add a new cache-selection or cleanup algorithm.
- The Windows-specific case test still requires native Windows execution to be meaningful.
- No tests were run during this documentation audit.

---

## 132 — 5d57faf64d75a16e7adb7986187f3bfff3c9ca48

**Message:** feat: trace cache-backed staging writes  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:25:44 UTC  
**Files:** backend/mountdav/put_body_buffer.go, backend/services/encryption/service.go, backend/services/file/rendition_prepare.go, internal/app/photo_backup_staging.go.

### Code changes
- Adds LogTempFileWrite telemetry to unknown-length WebDAV PUT body buffering after copy/rewind.
- Adds telemetry for encryption-service ciphertext temp files after encryption and rewind.
- Changes PrepareRemoteRenditionsWithinBudget to named return values so its deferred cleanup can log the final result error; records the stored rendition-source temp before calling RemoveCacheTemp.
- Adds LogCacheWrite for photo-backup staging after the file copy and descriptor/stat checks, including the combined result of copy, output-stat, close and source-stat errors.

### Root cause / motivation
Commit 129 instrumented some major producers, but other cache-backed scratch paths could still consume disk without component-level write records. This commit fills those instrumentation gaps across WebDAV, encryption, rendition preparation and photo-backup staging.

### Status
**Write telemetry added to the changed scratch producers.** Rendition logs the operation's final named return error from its deferred cleanup; photo-backup logs the combined staging result.

### Classification
**Observability coverage expansion / cross-service instrumentation.**

### Pros
- Adds visibility for cache-backed scratch that was missing from the initial instrumentation set.
- Captures the final rendition preparation outcome before temp cleanup.
- Photo-backup telemetry includes copy and descriptor-validation errors rather than only the byte count.

### Cons / risks / edge cases
- The event remains metadata only; it does not establish persistent write durability or cache capacity limits.
- Logging occurs before cleanup, so the trace describes staging completion/failure rather than the later cleanup result.
- No tests were run during this documentation audit.

---

## 133 — 0fa44c7fd58775a9f9f5ed85f9cd889e08506ab3

**Message:** test: isolate thumbnail workspace cleanup fixtures  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:26:46 UTC  
**Files:** backend/media/video_thumbnails_test.go, docs/architecture/cache-storage.md.

### Code changes
- Reworks TestSweepStaleVideoThumbnailDirsIsolatedByDataProfile to register datadir reset and temp-directory removal with t.Cleanup rather than relying on one manually deferred cleanup closure.
- Registers cleanup for the profile-A workspace as soon as it is created, before later operations can fail.
- Registers cleanup for profile B separately after it is created.
- Corrects the documented WebView2 default path from a doubled path separator to a single separator.

### Root cause / motivation
The profile-isolation test mutates package-global datadir state and creates two OS temp directories. Cleanup performed only at the end of the test can be missed or become awkward when an intermediate assertion/failure occurs. Registering cleanup immediately ensures the global profile and both temp directories are restored on every test exit path.

### Status
**Test fixture cleanup made more robust.** Production behavior is unchanged.

### Classification
**Test hygiene / fixture reliability / documentation correction.**

### Pros
- Ensures global datadir state is reset even after a mid-test failure.
- Ensures each created temp directory is scheduled for cleanup as soon as it exists.
- Corrects the WebView2 path in the architecture note.

### Cons / risks / edge cases
- No production code or new behavior is introduced.
- The profile isolation test still needs native Windows execution for its Windows-specific casing branch.
- No tests were run during this documentation audit.

---

## 134 — 10cab8c69ce3561bd3561d053a16580f92e191d7

**Message:** fix: correct temp directory classification  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:29:14 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
Changes LogStagingWrite so that after checking TDrive cache ownership and the special source-local upload-part category, it classifies any other file whose absolute path is beneath os.TempDir as os_temp_dir. The previous conditional only applied the OS-temp classification through a narrower branch.

### Root cause / motivation
Commit 130 added OS-temp classification, but its conditional placement did not cover all intended generic staging components. This follow-up makes the classification apply to all non-cache, non-source-local staging entries that actually reside beneath the process temp directory.

### Status
**Generic OS-temp classification broadened for the changed logging helper.** No file placement, cleanup or cache selection logic changes.

### Classification
**Diagnostic classification bug fix.**

### Pros
- Ensures video frames and other generic staging files under os.TempDir are labelled os_temp_dir.
- Keeps the more specific tdrive_cache and source_local classifications higher priority.

### Cons / risks / edge cases
- The classification is based on path containment under os.TempDir; callers should continue passing the actual staging path and not a relative alias.
- No test is changed in this commit; the relevant assertion was added in commit 130.
- No tests were run during this documentation audit.

---

## 135 — 9666b38863c240780fb5abeecd601a5ccdc0494e

**Message:** chore: trace archive and media temp workspaces  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:45:16 UTC  
**Files:** backend/media/mpv_thumbnail_session_unix.go, backend/services/file/import.go.

### Code changes
- Adds LogStagingWrite when a Unix mpv thumbnail session workspace is created, using the mpv-thumbnail-session component label.
- Adds LogStagingWrite when an archive-import temporary workspace is created.
- Adds LogStagingWrite after each archive member extraction, recording the destination-local or OS-temp staging classification, extracted byte count and combined copy/close error.

### Root cause / motivation
Earlier instrumentation covered thumbnail cache entries, uploads, encryption, WebDAV, updater partials, rendition preparation and photo-backup staging. Unix mpv session workspaces and archive extraction remained untraced. This commit adds those producers to the same component/storage telemetry.

### Status
**Archive-import and Unix mpv workspace telemetry added.** This is diagnostic-only; temp placement and extraction policy are not changed.

### Classification
**Observability coverage expansion.**

### Pros
- Extends storage attribution to archive extraction and Unix mpv workspace creation.
- Logs actual bytes extracted and write/close failure.
- Uses the same storage classifier as the other scratch producers.

### Cons / risks / edge cases
- Only the Unix mpv thumbnail session file is changed; platform-specific implementations should be checked separately.
- Trace is still opt-in for successful events, while failures are logged.
- No tests were run during this documentation audit.

---

## 136 — 5ff438890a183eedb8836a2a4defc36f79d22aca

**Message:** test: trace updater handoff outside cache  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:50:34 UTC  
**Files:** backend/datadir/datadir.go, backend/updater/download.go, backend/updater/download_test.go.

### Code changes
- Changes LogStagingWrite to classify the updater-install-stage component as install_target. This is a deliberate exception: the verified installer handoff is staged beside the application install target rather than under the removable cache or the user's source directory.
- Changes stageVerifiedPayloadFromCache to named return values so its deferred staging trace can report the final error result.
- Tracks the number of bytes copied from the opened, hash-verified updater cache payload into the target-local temp file.
- Adds a deferred LogStagingWrite event with component updater-install-stage, copied bytes and final error.
- Adds TestStageVerifiedPayloadLogsInstallTargetSeparatelyFromCache. It stages a verified updater payload, checks returned file metadata, verifies the trace contains the component/storage/byte count, and confirms the output does not expose the staged pathname or payload bytes.

### Root cause / motivation
Commit 129/130 introduced cache and staging trace categories, but the updater's verified installer handoff is intentionally outside the cache. Treating it as generic outside_cache would make expected installation staging indistinguishable from source-local or unrelated external writes. The new explicit install_target label clarifies that it is an intentional local copy made only after reading the verified cached payload through the pinned cache root.

### Status
**Updater installer handoff is explicitly classified and instrumented as install_target.** The trace records the copied byte count and result without exposing the install-target path or payload.

### Classification
**Observability classification fix + regression test.**

### Pros
- Distinguishes intentional target-local verified installer staging from cache writes and source-local upload scratch.
- Makes the trace report the final staging result.
- Adds a privacy regression test for path and payload secrecy.
- Reinforces the design that installation consumes a verified local copy, not a path re-resolved from a potentially vanished removable cache.

### Cons / risks / edge cases
- The install_target label is keyed to a component string; renaming the component requires updating the classifier and tests together.
- This logging change does not itself alter the pinned-source copy or installer invocation behavior.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 136

- **Diffs reviewed:** 136 / 522.
- **Last audited SHA:** 5ff438890a183eedb8836a2a4defc36f79d22aca.
- **Next source commit:** retrieve from compare page 7; expected inventory position is commit 137.
- **Observability finding:** TDRIVE_CACHE_TRACE enables successful cache/staging write telemetry; startup configuration paths and cache roots are logged regardless of the switch, while failures are logged in all modes. Error classes replace raw error strings to prevent PathError from leaking source filenames.
- **Profile isolation finding:** video-thumbnail temp workspaces are hash-prefixed by the persistent data profile and stale cleanup scans only the current profile. Unscoped legacy workspaces are left for normal OS temp cleanup.
- **Updater handoff finding:** the verified payload is copied from the pinned cache descriptor into a private target-local temp, and commit 136 labels that as install_target rather than cache or source-local staging.
- **CI execution:** no tests were run during this documentation audit. The PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 137–522 remain unaudited.


---

## 137 — 15dd78eb0ba915db8b84f71c026d8fffaf2dc025

**Message:** fix: pin cache cleanup to selected volume  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:54:09 UTC  
**Files:** backend/auth/logout.go, backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes

**New direct-child cleanup API**
- Adds datadir.RemoveCacheDir(name), restricted to a single direct child name. It rejects empty names, dot/dot-dot, separators, absolute paths and multi-component paths.
- Resolves the active cache directory, opens it with os.OpenRoot, and delegates to removeCacheDirOnRoot.
- Adds removeCacheDirOnRoot, which checks the opened root's identity against the current public cache path, inspects the child relative to the opened root, requires a real directory, checks that the absolute child path still identifies the same directory, validates the selected cache volume, and performs RemoveAll relative to the still-open root.
- If the child is absent, it still runs the volume validator before returning. An unavailable volume therefore does not become a false-success cleanup result.
- The final destructive operation is root.RemoveAll(name), not os.RemoveAll on the original absolute path.

**Logout integration**
- Replaces absolute-path os.RemoveAll calls in full logout for the thumbnail cache, photo-backup staging and desktop photo-backup staging with datadir.RemoveCacheDir.
- Keeps the account-scoped cleanup boundary: unrelated application caches and user-selected source directories are not removed.
- Existing CleanupCacheTemps continues to perform owned-temp cleanup separately.

**Regression tests**
- Adds TestRemoveCacheDirRemovesOnlyDirectCacheChildren, checking valid deletion and rejecting traversal, nested names, separators and absolute path inputs.
- Adds TestRemoveCacheDirStaysBoundToOpenedVolumeDuringMountPathSwap. It opens a cache root, moves it to simulate the selected volume becoming unavailable, creates a replacement tree at the old public path, and verifies removal acts on the opened root while preserving the replacement mount-point data.

### Root cause / motivation
Full logout previously obtained the cache directory path and called os.RemoveAll on several absolute subdirectory paths. If the selected removable volume disappeared after the path was resolved, the same pathname could resolve into the underlying mount-point filesystem. A logout cleanup could then recursively delete files on a different filesystem.

### Status
**Full-logout cleanup for the changed cache children is now pinned to the opened cache root.** The helper validates the selected volume and target identity before using root-relative RemoveAll.

### Classification
**Filesystem-safety bug fix + reusable API + logout integration + regression tests.**

### Pros
- Eliminates fresh absolute-path resolution for recursive deletion of the named cache children.
- Restricts the API to a single direct child, preventing path traversal outside the cache root.
- Checks both root and child identity and validates the selected volume before deletion.
- Adds a mount-path-replacement test that preserves unrelated replacement data.

### Cons / risks / edge cases
- The helper removes an entire named direct-child directory, so callers must pass only TDrive-owned cache subtrees; it is intentionally not a general recursive-delete API.
- If the custom volume is unavailable, logout may fail at this cleanup step and leave cache contents in place. This is safer than deleting an underlying mount-point directory, but the logout orchestration must handle the surfaced failure correctly.
- The iOS-native TDrivePhotoBackup directory is outside the TDrive cache root and remains handled by its platform-specific path.
- No tests were run during this documentation audit.

---

## 138 — 9298408c75115d5474287245864e9507c82bde65

**Message:** fix: assign updater staged payload result  
**Git author/date:** silicon-valley-mafia — 2026-12-02 05:57:13 UTC  
**File:** backend/updater/download.go.

### Code changes
Changes the post-copy staged-file inspection from a new short declaration to assignment into the named stagedInfo return variable: the result of os.Lstat(temporaryPath) is now retained in stagedInfo instead of shadowing it with a local variable.

### Root cause / motivation
stageVerifiedPayloadFromCache had recently been changed to use named return values so its deferred staging telemetry could report the final result. The declaration in the post-copy path shadowed the named stagedInfo variable, leaving the named return value unchanged.

### Status
**Named-return shadowing corrected for the inspected metadata path.** The post-copy Lstat result is now assigned to the value intended to be returned.

### Classification
**Build/logic correction for named return handling.**

### Pros
- Removes a local-variable shadow that would otherwise leave the named return metadata stale or nil.
- Makes the post-copy file identity/metadata check use the same variable intended for the function result.

### Cons / risks / edge cases
- The patch only changes one assignment; it does not establish that the full stage-and-install path works on every platform.
- Commit 139 immediately follows with a separate correction to return the refreshed metadata instead of the pre-copy FileInfo.
- No tests were run during this documentation audit.

---

## 139 — 73c1049b4365f50d6431870b88012b1fea758bdf

**Message:** fix: return refreshed staged updater metadata  
**Git author/date:** silicon-valley-mafia — 2026-12-02 10:07:08 UTC  
**Files:** backend/updater/download.go, backend/updater/download_test.go.

### Code changes
- Changes stageVerifiedPayloadFromCache to return stagedInfo, the FileInfo obtained by Lstat after the bytes have been copied, closed and verified, rather than returning temporaryInfo captured before the copy.
- Updates TestStageVerifiedPayloadLogsInstallTargetSeparatelyFromCache to set TDRIVE_CACHE_TRACE=1 before installing its capture logger, ensuring the successful staging event is emitted when the test checks it.

### Root cause / motivation
The function originally returned metadata captured immediately after creating the empty target-local temp file. That metadata predates the payload copy and can contain stale size information. The post-copy Lstat produces the refreshed metadata for the complete verified staged file. The test also needs to enable successful-write tracing explicitly because commit 140 makes successful events opt-in.

### Status
**Staged updater metadata now reflects the completed target-local copy.** The trace regression test explicitly enables the switch required for successful events.

### Classification
**Updater metadata correctness fix + test setup correction.**

### Pros
- Returns the actual size and metadata for the completed staged updater payload.
- Preserves the prior SameFile/path identity check performed on the post-copy entry.
- Makes the install-target trace test deterministic under opt-in logging.

### Cons / risks / edge cases
- FileInfo is a snapshot from the post-copy Lstat; callers must continue to treat it as metadata for that checked path, not as a permanently open handle.
- The commit's test adjustment reflects a behavior change in telemetry gating rather than a production install behavior change.
- No tests were run during this documentation audit.

---

## 140 — 1166102dc69f79823f9f91c2e2063040c58ec17e

**Message:** feat: trace destination-local download staging  
**Git author/date:** silicon-valley-mafia — 2026-12-02 12:23:10 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/download_file.go, backend/services/file/download_staging.go.

### Code changes

**Telemetry cost and destination-local classification**
- Changes LogTempFileWrite and LogStagingWrite to return immediately for successful writes when TDRIVE_CACHE_TRACE is disabled. Failure logging remains active. This avoids file Stat and path-classification work for successful staging operations when the user has not enabled tracing.
- Extends LogStagingWrite with a destination_local category for the components download-final, download-ciphertext, download-part and folder-download-workspace.
- Preserves the priority of more specific classifications such as tdrive_cache, source_local and updater install_target.

**Downloaded-file staging instrumentation**
- Changes downloadProjectedFileToPath to use a named result error so deferred telemetry can record the final result for the final temporary file.
- Logs the final download temp's file size after verification and before close/publication. If close fails, logs that error as well.
- Adds telemetry for encrypted ciphertext temp files and plaintext part temp files. The part-download helpers track the final operation error before cleanup so the trace distinguishes a failed part from a successful one.
- Adds LogStagingWrite when a folder-download staging directory is created.

**Tests**
- Extends TestLogTempFileWriteDistinguishesCacheAndSourceLocalStaging with a destination-local temp file. It requires the trace to identify download-final as destination_local and to include the byte count.
- The test also verifies that the trace contains neither the generated destination pathname nor the synthetic payload contents.

### Root cause / motivation
The diagnostics previously labelled destination-side downloads as generic outside-cache data, which obscured the distinction between an intentional user-selected destination and unrelated external staging. Also, the initial helpers performed successful file-stat/path classification work even when successful tracing was disabled. This commit makes successful tracing truly opt-in and adds a destination-local storage class.

### Status
**Destination-local download and folder-workspace telemetry added, with successful-event work skipped when tracing is disabled.** Failure events continue to be logged irrespective of the switch.

### Classification
**Observability feature + classification correction + performance optimization + regression test.**

### Pros
- Distinguishes writes to a user-selected download destination from TDrive cache and source-local upload staging.
- Avoids unnecessary successful-write Stat/path classification when tracing is off.
- Tracks final downloaded files, encrypted/partial download scratch and folder workspaces.
- Adds assertions that the trace includes category/bytes but not destination paths or payload data.

### Cons / risks / edge cases
- Component names drive the destination_local classification. Future download paths must use the documented component names or update the classifier and tests.
- Failure logging remains active even when successful tracing is disabled; errors are reduced to class/type rather than raw path-bearing strings.
- The new download staging logs do not change the actual download or atomic-publication algorithm.
- The import addition shown in download_staging.go should be checked against the project's gofmt/lint CI; no local formatting or tests were run during this audit.

---

## Checkpoint after commit 140

- **Diffs reviewed:** 140 / 522.
- **Last audited SHA:** 1166102dc69f79823f9f91c2e2063040c58ec17e.
- **Next source commit:** 0de35ebfa717864c2e1b05d72556986f0e12dd08 — test: cover destination-local staging classifications.
- **Cleanup finding:** datadir.RemoveCacheDir now pins full-logout recursive cache-child removal to an opened cache root and rejects non-direct-child names. A test simulates a cache path swap and checks the replacement mount-point data survives.
- **Updater metadata finding:** the staged installer file now returns FileInfo captured after the verified copy, not metadata from the empty file before copying.
- **Observability finding:** successful staging events are now genuinely opt-in; failures remain logged with path-safe error classes. Download destination staging is distinguished from source-local upload and TDrive cache storage.
- **CI execution:** no tests were run during this documentation audit. PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 141–522 remain unaudited.


---

## 141 — 0de35ebfa717864c2e1b05d72556986f0e12dd08

**Message:** test: cover destination-local staging classifications  
**Git author/date:** silicon-valley-mafia — 2026-12-02 12:24:02 UTC  
**Files:** backend/datadir/datadir_test.go, backend/services/file/download_file.go, backend/services/file/download_staging.go.

### Code changes
- Extends the telemetry classification test so one destination-local temp file is logged under each supported download component: download-final, download-ciphertext, download-part and folder-download-workspace.
- Adds a staging-write failure event when replaceDownloadedFile fails after the final temporary file has been verified and closed.
- Corrects the import ordering in download_staging.go so the standard-library filepath package is grouped before the TDrive datadir package.

### Root cause / motivation
Commit 140 introduced destination_local as a distinct telemetry classification. This commit tests each component label that is supposed to use it, and adds the previously missing final-publication failure event so a failed rename/replace is visible in the trace.

### Status
**Destination-local classification coverage expanded and final publication failure logging completed in the changed path.** No download-placement semantics are changed.

### Classification
**Observability regression-test improvement + failure-path instrumentation + import formatting.**

### Pros
- Tests all four named destination-local staging components rather than only download-final.
- Records a failure when final publication/replace fails after the temp file has been prepared.
- Corrects the touched import grouping.

### Cons / risks / edge cases
- The test uses one external temp path with each component label; it checks classifier behavior, not four independent end-to-end download implementations.
- The logging event remains metadata-only and does not change the atomic replacement contract.
- No tests were run during this documentation audit.

---

## 142 — ed0296614a8e76ba2e518e7354ca0eec8415c3a4

**Message:** fix: prevent upload fallback when cache preference is unavailable  
**Git author/date:** silicon-valley-mafia — 2026-12-02 20:59:07 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, backend/services/file/service_cache_location_test.go.

### Code changes
- Changes OpenCacheFile so that when cacheUnavailable is set it returns ErrCacheUnavailable rather than ErrPathOutsideCache.
- Adds a comment explaining that an unavailable persisted preference means the active cache root cannot be trusted. Returning ErrPathOutsideCache would cause the upload adapter to treat the path as external and call os.Open.
- Changes the direct OpenCacheFile test expectation to ErrCacheUnavailable.
- Adds TestOpenUploadSourceDoesNotFallBackWhenCachePreferenceIsUnavailable. It creates an existing source path, makes the cache preference unavailable, calls openUploadSource, and asserts that no file is returned, the source is not marked cache-owned, ErrCacheUnavailable is propagated, and the existing file is not modified.

### Root cause / motivation
openUploadSource intentionally falls back to ordinary os.Open only for ErrPathOutsideCache. An unavailable preference does not establish that a candidate path is external: it may be beneath a cache whose selected volume has disappeared and whose mount-point path now resolves elsewhere. Returning the outside-cache sentinel therefore opened a fallback path that could bypass the fail-closed preference state.

### Status
**Unavailable preference state now propagates as a distinct non-fallback error through cache-source opening.** The new upload test covers the case where an existing path would otherwise be opened by the fallback.

### Classification
**Filesystem-safety bug fix + upload fallback correction + regression tests.**

### Pros
- Prevents a missing/unreadable cache preference from being interpreted as proof that a candidate source is external.
- Preserves the intentional external-file fallback when the cache root is trusted and the path is genuinely outside.
- Makes the error distinction explicit at the datadir/upload boundary.

### Cons / risks / edge cases
- Ordinary external uploads are also rejected while the preference state is unavailable, because the application cannot safely establish whether the path is cache-owned. This is a deliberate fail-closed availability trade-off.
- Callers must continue to special-case only ErrPathOutsideCache for external fallback and propagate ErrCacheUnavailable.
- No tests were run during this documentation audit.

---

## 143 — 3bcc4f732b4f0c6970d16d52697589895a31f6d6

**Message:** fix: reject uploads with untrusted cache identity  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:01:07 UTC  
**Files:** backend/datadir/datadir.go, backend/services/file/service_cache_location_test.go.

### Code changes
- Expands OpenCacheFile's early trust check to snapshot cacheOverride, cacheMarker and cacheMarkerRequired under the datadir lock.
- Returns ErrCacheUnavailable not only when cacheUnavailable is true, but also when a custom marker is required and the marker token is empty.
- Refactors TestOpenUploadSourceDoesNotFallBackWhenCachePreferenceIsUnavailable into table-driven subtests covering both an unavailable preference directory and an untrusted preference marker.
- The marker case configures a custom cache with an empty marker token; both cases require upload source opening to fail without returning a file or falling back to os.Open.

### Root cause / motivation
Commit 142 addresses the explicit unavailable state, but an untrusted custom-cache preference can also be represented as a selected-volume override whose marker token is missing. Without checking that condition before path classification, the upload adapter could still classify an arbitrary candidate path as external and open it by absolute pathname.

### Status
**Early cache-source trust validation now covers both unavailable preference state and a missing required marker token.** The table-driven test covers both configurations.

### Classification
**Filesystem/cache-identity hardening + regression-test expansion.**

### Pros
- Covers the marker-required but marker-empty state in addition to the generic unavailable flag.
- Prevents fallback to os.Open when the selected cache's volume identity cannot be established.
- Keeps the rule at the shared datadir boundary instead of duplicating it in upload callers.

### Cons / risks / edge cases
- The early guard checks the empty-marker/unavailable states; the later full ValidateCacheVolume call is still required to detect a non-empty but mismatched marker.
- Ordinary external uploads remain unavailable while the cache preference is untrusted.
- No tests were run during this documentation audit.

---

## 144 — 800e4c4141cae6c5f291fcff4ba3a41dbe12bcfd

**Message:** test: distinguish external and unavailable cache errors  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:03:55 UTC  
**Changed files:** none.  
**GitHub commit stats:** 0 additions, 0 deletions, 0 total changes.  
**Tree:** db526eae622ea38584564bec718840d1a62bd669 — identical to its parent commit 3bcc4f732b4f0c6970d16d52697589895a31f6d6.

### Code changes
No source or test files changed. GitHub reports an empty file list and zero additions/deletions; the tree SHA is identical to the parent.

### Root cause / motivation
The commit message says it concerns distinguishing external and unavailable cache errors, but the committed tree contains no corresponding diff. The surrounding implementation/test changes are present in commits 142–143 and the corrective assertion changes are in commit 145. This commit itself must be treated as an empty history entry, not as a test change.

### Status
**No tree change.** The subject expresses intended test work, but the commit does not modify the repository contents.

### Classification
**Empty commit / no-op history entry.**

### Pros
- Preserves the attempted work item in the commit history for audit completeness.

### Cons / risks / edge cases
- No test assertion, source code or documentation was changed by this commit.
- Do not count this commit as added test coverage.
- No tests were run during this documentation audit.

---

## 145 — 536f0018dfa0bdef52cf3195f1cacfa5fe1e2810

**Message:** test: correct cache path classification assertions  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:53:24 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Corrects two OpenCacheFile test expectations:
- TestOpenCacheFileReportsOutsidePath now expects ErrPathOutsideCache for a trusted cache configuration and a genuinely unrelated external path.
- TestOpenCacheFileDoesNotUseDefaultCacheWhenPreferenceIsUnavailable expects ErrCacheUnavailable when the persisted preference cannot be trusted and the default cache must not be inferred.

### Root cause / motivation
Commit 142 changed one existing assertion to ErrCacheUnavailable while introducing a new test for the unavailable-preference case. The outside-path test is a different scenario and must continue to return ErrPathOutsideCache. This follow-up separates the two contracts correctly: trusted cache + genuinely outside file → external fallback sentinel; unavailable cache preference → non-fallback error.

### Status
**The two error-class expectations are corrected to match their distinct states.** No production code changes.

### Classification
**Regression-test assertion correction.**

### Pros
- Restores the intended external-path classification contract.
- Retains the fail-closed expectation for unavailable preference state.
- Makes the distinction between the two sentinel errors explicit in tests.

### Cons / risks / edge cases
- Test-only correction; it does not change runtime behavior.
- Full upload-level behavior still depends on callers falling back only for ErrPathOutsideCache.
- No tests were run during this documentation audit.

---

## 146 — 7809a8806f17381d265b21f5f86dc395305a55c0

**Message:** fix: classify cache paths through Windows junctions  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:55:40 UTC  
**Files:** backend/datadir/cache_location.go, backend/datadir/datadir.go, backend/datadir/datadir_test.go.

### Code changes

**Filesystem-identity ownership classifier**
- Adds relativePathByIdentity(root, path). It obtains absolute spellings, records existing directory-prefix identities through existingPathIdentities, and compares matching os.FileInfo values with os.SameFile.
- For a shared directory identity, it compares the suffix from that directory to the root and candidate path, accepting only a non-empty relative descendant path. Unrelated paths that merely share a higher-level ancestor remain outside.
- Changes OpenCacheFile to invoke this identity-based classifier when lexical and EvalSymlinks-based classification cannot establish that an alias is inside the cache.
- Changes relativeToCacheDir to use the same identity-based fallback, so cache cleanup and upload-source classification agree.

**Centralized untrusted-preference state**
- Adds cacheLocationUntrusted, which returns true when the cache preference is unavailable or when a required custom-volume marker token is empty.
- Reuses this helper in OpenCacheFile, relativeToCacheDir and RemoveTempFile, avoiding duplicated trust-state tests.
- When a cache location is untrusted, RemoveTempFile returns ErrCacheUnavailable and leaves the file in place rather than resolving an old/default cache path.

**Regression tests**
- Adds TestOpenCacheFileTreatsWindowsJunctionToCacheAsCacheOwned. It opens a cache file through an external Windows directory junction and verifies that the descriptor reads the cache-owned payload and the relative ownership classifier reports the correct child.
- Adds TestRemoveTempFileLeavesCacheFileWhenPreferenceMarkerIsUntrusted. It creates a cache temp, removes trust in the marker state, runs cleanup and verifies the temp remains untouched while ErrCacheUnavailable is returned.

### Root cause / motivation
filepath.EvalSymlinks can leave Windows directory-junction spelling unchanged, so a path through an external junction into the selected cache may fail ordinary lexical/resolved-path containment. That would misclassify a cache-owned file as external and could trigger an unsafe os.Open fallback. Cleanup also needs one shared definition of an untrusted preference so it cannot infer or delete from a different cache root.

### Status
**Windows junction-based cache ownership is recognized through shared directory identity, and untrusted preference state is centralized across opening/classification/cleanup.** The tests cover both junction ownership and cleanup refusal when the selected marker state is untrusted.

### Classification
**Filesystem alias-detection fix + fail-closed state refactor + regression tests.**

### Pros
- Complements PathsOverlap with a descendant classifier rather than only a boolean overlap check.
- Supports cache-owned source files reached through external junction aliases.
- Prevents such aliases from being misclassified as external and falling back to os.Open.
- Makes source opening, path ownership and cleanup consult one untrusted-state helper.
- Preserves cache temp data if the required marker is no longer trusted.

### Cons / risks / edge cases
- Identity classification considers existing ancestor directory objects and lexical suffix relationships; the test suite must continue to cover junctions and nested paths to prevent false positives or false negatives.
- A junction alias is accepted only if it resolves to a descendant under the same opened-root identity; a symlink inside the cache that resolves outside must still be rejected.
- Windows-specific junction test coverage requires a native Windows runner and may skip if junction creation fails.
- No tests were run during this documentation audit.

---

## 147 — ba247592275d9010f693ecaa82c7f0de71c0dbf0

**Message:** fix: resolve cache roots through Windows junction aliases  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:57:02 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
- Adds canonicalExistingDirectory(path). It obtains an absolute path and first attempts filepath.EvalSymlinks. If that fails, it checks os.Stat; when the path still exists as a directory, it retains the cleaned absolute spelling rather than rejecting it. This supports Windows directory junctions that EvalSymlinks leaves unresolved.
- Changes OpenCacheFile so a candidate source's EvalSymlinks error is retained separately. It resolves the active cache root through canonicalExistingDirectory, and for paths not already classified inside it uses relativePathByIdentity to recognize a junction alias.
- Preserves the error for a lexically-inside candidate whose path cannot be resolved, rather than treating an unresolved in-cache path as external.
- Changes the active cache-root canonicalization in OpenCacheFile to use canonicalExistingDirectory as well.

### Root cause / motivation
Commit 146 adds identity-based ownership, but opening the cache root itself still required EvalSymlinks to succeed. On Windows, EvalSymlinks may return a path spelling that still contains a directory junction or fail to provide a canonical target spelling even though the directory exists. The cache root needs to remain openable so the later identity classifier can compare its actual directory object.

### Status
**Existing cache directories are now accepted for root opening when EvalSymlinks cannot resolve their spelling but os.Stat confirms the path is a directory.** The subsequent opened-root identity and cache-volume checks remain responsible for proving that the candidate belongs to the selected cache.

### Classification
**Windows junction compatibility fix / cache-root canonicalization.**

### Pros
- Supports opening an existing cache root through a Windows junction spelling.
- Separates unresolved candidate-file paths from unresolved-but-existing cache directory roots.
- Keeps identity-based relative-path classification in the opening path.

### Cons / risks / edge cases
- canonicalExistingDirectory falls back to the absolute spelling whenever EvalSymlinks fails but os.Stat reports an existing directory. That is broader than a Windows-junction-specific error check; permission or other resolution failures that still allow Stat should be understood and covered by native tests.
- The caller must continue checking the opened root against the active cache path and selected-volume marker; retaining the spelling alone is not proof of identity.
- No tests are added in this commit, and no tests were run during this documentation audit.

---

## 148 — 8947ec853892587ec32136b27e8e85b1aa273801

**Message:** docs: explain cache ownership through Windows junctions  
**Git author/date:** silicon-valley-mafia — 2026-12-02 21:58:45 UTC  
**File:** docs/architecture/cache-storage.md.

### Code changes
Updates the cache architecture documentation to explain that:
- File uploads can consume cache-owned staged sources through opened descriptors.
- Windows directory junctions may not be resolved by filepath.EvalSymlinks, so ownership is also checked by opened directory identity.
- An untrusted cache preference or missing volume identity is not evidence that a candidate source is external and cannot trigger the os.Open fallback.
- The test inventory now includes Windows junction aliases and untrusted-preference cleanup, alongside the previously documented cache path, upload, thumbnail and updater cases.

### Root cause / motivation
The identity-based Windows junction handling and untrusted-preference behavior were implemented in commits 142–147. The architecture page needed to explain why lexical/resolved path comparison alone is insufficient and how the upload fallback is constrained.

### Status
**Architecture documentation updated.** No runtime behavior or tests change.

### Classification
**Documentation / architecture clarification.**

### Pros
- Explains the Windows junction exception to ordinary EvalSymlinks-based ownership.
- Documents the relationship between untrusted preference state and upload fallback.
- Updates the high-level test inventory to include junction and preference-untrusted scenarios.

### Cons / risks / edge cases
- Documentation must remain aligned with the implementation if Windows junction resolution or cache ownership rules change.
- The page summarizes test coverage; it does not provide evidence that the tests were executed successfully in this audit.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 148

- **Diffs reviewed:** 148 / 522.
- **Last audited SHA:** 8947ec853892587ec32136b27e8e85b1aa273801.
- **Next source commit:** retrieve from compare page 8; commit 148 is the eighth entry on that page.
- **Metadata:** commit 144 was independently checked through the GitHub commit API: zero additions/deletions, empty file list, and a tree SHA identical to its parent. It is documented as an empty commit, not as a test change.
- **Cross-commit finding:** cache ownership now recognizes Windows junction aliases through directory identity. Cache-unavailable and empty required-marker states are not classified as external. The architecture explains why upload must not fall back to os.Open under an untrusted cache state.
- **Potential edge case:** canonicalExistingDirectory retains an existing directory's absolute spelling when EvalSymlinks fails; this is needed for Windows junctions but is broader than checking a junction-specific failure reason. The opened-root identity/volume checks remain critical.
- **CI execution:** no tests were run during this documentation audit. PR discussion's 12/12 result remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 149–522 remain unaudited.


---

## 149 — 784f76cd32ebc1afc3b3fc6d26dffa99b293e615

**Message:** fix: classify file symlinks through cache junctions  
**Git author/date:** silicon-valley-mafia — 2026-12-02 22:06:09 UTC  
**File:** backend/datadir/datadir.go.

### Code changes
- In OpenCacheFile, after resolving the original candidate path through filepath.EvalSymlinks, first tries ordinary containment against the canonical cache root.
- If the resolved target is not lexically beneath that spelling, it now runs relativePathByIdentity(cacheDir, resolved). This covers an external file symlink whose physical target is underneath a cache directory reached through a Windows junction.
- Retains the existing fallback that checks the original candidate spelling by identity, covering a candidate path that itself uses a directory junction.
- Changes relativeToCacheDir to apply the same identity comparison to the resolved target path before falling back to the original input path.

### Root cause / motivation
Commit 146 recognized a candidate whose original pathname itself used a Windows junction. It did not yet cover the reverse composition: an ordinary file symlink outside the cache whose resolved physical target lies beneath a cache root addressed through a junction. EvalSymlinks can return the physical target spelling, which does not lexically match the configured junction spelling.

### Status
**Resolved-target identity classification added for the file-symlink plus cache-junction case.** The ownership helper and OpenCacheFile now use the resolved target's existing-directory identity as well as the original path's identity.

### Classification
**Filesystem alias-classification bug fix.**

### Pros
- Handles an additional composition of file symlink and directory junction aliases.
- Keeps OpenCacheFile and relativeToCacheDir on the same ownership classification path.
- Prevents a valid cache-owned file from being misclassified as external solely because the symlink target uses the physical directory spelling.

### Cons / risks / edge cases
- The helper must continue to distinguish a target genuinely inside the selected cache from a symlink that escapes it.
- This commit changes the classifier but relies on the Windows-specific regression tests added in subsequent commits.
- No tests were run during this documentation audit.

---

## 150 — 75e57c5dc799e7c205c7f5e9bfc1ea504251ab20

**Message:** test: exercise physical target behind cache junction  
**Git author/date:** silicon-valley-mafia — 2026-12-02 22:06:36 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Changes TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned so that the external file symlink targets the physical path under the real cache base rather than a path assembled from the configured junction spelling. The test comment explains that EvalSymlinks can return the physical target spelling while the configured cache root retains the junction spelling.

### Root cause / motivation
The earlier version of the test created a file symlink to a path expressed through the cache junction itself. That did not force the exact mismatch the new identity-based resolved-target check in commit 149 was intended to handle. The test now uses a physical path target to exercise the distinction.

### Status
**Regression fixture corrected to test the physical-target spelling case.** No production logic changes.

### Classification
**Windows regression-test fixture correction.**

### Pros
- Directly tests the junction-spelling versus physical-target-spelling mismatch.
- Keeps the assertion that the external file symlink is still classified as cache-owned and opened through the cache root.

### Cons / risks / edge cases
- The test depends on Windows file-symlink support and skips if the symlink cannot be created.
- It does not itself test every symlink-chain or junction nesting combination.
- No tests were run during this documentation audit.

---

## 151 — d20b86f9c50e4846cd10c9a095526cd2638a8ee3

**Message:** test: assert junction-backed cache path spelling  
**Git author/date:** silicon-valley-mafia — 2026-12-02 22:06:59 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds an assertion in the Windows file-symlink/junction test that CacheDir returns the configured junction-backed path spelling: junction + TDrive. This makes the test explicitly verify that the active cache root preserves the selected path spelling rather than silently substituting the physical target path.

### Root cause / motivation
The test is meant to establish that the custom cache can remain configured through a junction alias. Without checking the returned cache path, a test might pass after the resolver had canonicalized the cache root to a physical path and therefore fail to exercise the intended junction-spelling scenario.

### Status
**Path-spelling precondition added to the regression test.** No production code changes.

### Classification
**Regression-test assertion improvement.**

### Pros
- Proves the tested cache root retains the selected junction spelling.
- Ensures the symlink target's physical path is genuinely different in spelling from the configured cache path.

### Cons / risks / edge cases
- This assertion is Windows-specific and skipped elsewhere.
- It validates the fixture's path spelling; the actual file ownership behavior remains the responsibility of the OpenCacheFile assertions.
- No tests were run during this documentation audit.

---

## 152 — c999a5546c64d4b2407ae662e3bf408b34179d13

**Message:** test: cover cache paths beneath Windows junction parents  
**Git author/date:** silicon-valley-mafia — 2026-12-02 22:09:05 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
- Changes the Windows symlink/junction fixture to create a physical parent directory containing cache-base.
- Creates a directory junction to that physical parent, then configures the selected cache base as a child beneath the junction rather than placing the junction directly at the selected cache base.
- Keeps the physical target file path under the real physical parent and verifies CacheDir preserves the junction-parent spelling.
- Removes an extra blank line in the test file.

### Root cause / motivation
The preceding test used a junction exactly at the selected cache base. Real redirected profile layouts can place the junction higher in the path, with the cache directory below it. The test should cover an existing junction parent plus a normal child component.

### Status
**Windows regression fixture expanded to cover a junction in an ancestor component of the selected cache base.** No production logic changes.

### Classification
**Windows regression-test expansion.**

### Pros
- Covers the case where the cache base is nested below a junction, not simply equal to the junction target.
- Keeps the configured spelling and physical target spelling distinct for the file-symlink test.
- Exercises the identity-based path classifier with a missing/junction ancestor pattern closer to redirected profile paths.

### Cons / risks / edge cases
- The test requires directory-junction and file-symlink support on the Windows runner.
- It is a fixture expansion; it does not add another production guard.
- No tests were run during this documentation audit.

---

## 153 — 7f69b9cf6ae18804b9c8f29dd0e337535466ae5a

**Message:** review: round 1 findings and review protocol [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 04:00:48 UTC  
**Files:** .review/AGENT-LOG.md, .review/README.md, .review/REVIEW.md.

### Code changes
Creates the first reviewer-owned review workspace on the PR branch:
- .review/AGENT-LOG.md contains an append-only round log template requiring the resulting head SHA, finding result, evidence (commit/test/CI URL), notes, and disagreements/questions.
- .review/README.md defines the reviewer, code-agent and owner roles; says the review folder is not product code and must be deleted in one final pre-merge commit; describes the iterative review/fix/verify loop; requires evidence for FIXED claims; says only the repository owner may approve or merge; and prohibits side branches/force-pushes.
- .review/REVIEW.md records Round 1 findings at source head c999a5546c64d4b2407ae662e3bf408b34179d13, which is the reviewed 152-commit point in the history.

### Round 1 findings recorded by the reviewer

All nine findings are initially OPEN in this review file:

| ID | Severity | Finding summary |
|---|---|---|
| F1 | blocker | No UI/function to return to the default cache location. |
| F2 | blocker | Missing cache volume causes upload failures without visible explanation or recovery actions. |
| F3 | blocker | A RAM disk or freshly formatted removable volume loses its marker on reboot and remains unusable. |
| F4 | major | Mount write staging still uses the system cache rather than the selected cache. |
| F5 | major | Old-cache privacy residue and incomplete logout when the selected volume is missing. |
| F6 | major | Storage menu does not show the current location; toast copy reuses unrelated download/resumable strings. |
| F7 | major | PR scope is considered too large and dominated by same-user filesystem race hardening; reviewer asks for a split proposal before code movement. |
| F8 | minor | CI coverage gaps/cancellation and a reported Windows mountfs test failure, with macOS/iOS/WebKit work not completed at that reviewed point. |
| F9 | minor | Nonstandard Windows APPDATA profiles receive a changed default cache path; reviewer says this is out of scope for the feature. |

The file also opens six test tasks, T1–T6:
- T1: select a custom location, remove its marker or make it unavailable, restart, check UI/upload and ability to restore default.
- T2: simulate a RAM disk disappearing and returning empty after reboot.
- T3: reject cache locations that overlap the TDrive mount or are nested in the default cache.
- T4: full logout with the selected volume missing and inspect old/current cache residue.
- T5: copy a large file into the mounted drive while measuring system-disk space and locating staging.
- T6: compare a repeated Windows mountfs test on master and PR to classify the reported failure.

The review calls out exact code areas for the first findings, suggests recovery/UI behavior, and proposes splitting F7 only after the reviewer answers the proposal. The task statuses are OPEN in the newly created review document; they are not test results.

### Root cause / motivation
This commit establishes a formal review loop after the PR had grown to a large implementation/hardening series. It creates a durable place for reviewer findings, agent evidence and round-by-round control, rather than relying on unstructured PR comments.

### Status
**Review process and initial finding register created.** This commit does not change product code, resolve findings or demonstrate tests. The listed issues are reviewer findings at the specific historical head, not necessarily the current status after later commits.

### Classification
**Review governance / work-tracking / scope-control documentation.**

### Pros
- Records the reviewer's initial blocker/major/minor assessment and test tasks in the source history.
- Requires evidence for claims of fixes and test outcomes.
- Explicitly reserves approval and merge authority to the repository owner.
- Keeps review traffic versioned with the PR and defines a final cleanup requirement for the .review folder.

### Cons / risks / edge cases
- The findings are snapshots from the 152-commit head c999a554; later commits may address, supersede or dispute some of them.
- The .review files are process metadata, not product documentation; the PR's final integration must account for the stated requirement to remove the review folder before merge.
- Review task status OPEN must not be mistaken for a failing test or an independently reproduced defect.
- No tests were run during this documentation audit.

---

## 154 — 3ac01519049917f56ce552c3df0077bb7e2a1dc5

**Message:** review: add CI budget rule (1 workflow run per 4 code commits) [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 04:04:35 UTC  
**File:** .review/README.md.

### Code changes
Adds a CI-budget section to the review protocol:
- At most one PR workflow run per four code commits.
- Each code commit should carry [skip ci], except the fourth code commit in the batch, which runs CI.
- Review-only commits touching .review always carry [skip ci] and do not count toward the four-code-commit budget.
- If a round ends with fewer than four code commits, its final code commit may run CI.
- No manual reruns, workflow_dispatch, empty commits or extra branches to obtain more CI; a flaky job consumes budget and should be reported rather than repeatedly rerun.
- Requires local tests before CI and requires the agent log to list commits that triggered CI with their run URLs.

### Root cause / motivation
The reviewer/owner is imposing an explicit CI usage limit for the ongoing PR fix loop. The goal is to reduce repeated expensive PR workflows while still requiring evidence for each batch.

### Status
**Review protocol updated with a four-code-commit CI budget.** No workflow file or product code changes.

### Classification
**Review governance / CI process control.**

### Pros
- Makes the CI run budget auditable.
- Separates review-only commits from product-code commits for budget counting.
- Requires run URLs in the agent log and local test execution before using CI.

### Cons / risks / edge cases
- The instruction is process policy stored in the PR branch; it is not enforcement in GitHub Actions itself.
- The rule says a flaky job consumes the budget, so the code agent must report rather than manually rerun.
- No CI was run by this documentation audit.

---

## 155 — 8c9415b9581581fb05294489774298bd03f0bc7e

**Message:** review: add DIRECTIVE.md (round 1 work order, State: GO) [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 04:07:59 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Adds the first explicit reviewer-owned directive with State: GO and a Round 1 work order, in this order:
1. F1: add a Use default location action that removes the preference atomically, asks for restart, and has a test.
2. F2: show a startup notice when the custom cache is unavailable with Choose again and Use default actions; make upload errors name the cache folder.
3. F3: decide among the reviewer's three RAM-disk/marker options, document the reason in AGENT-LOG.md, then implement that decision.
4. F7: write a split proposal only in AGENT-LOG.md; do not move or delete code yet.
5. Run T1, T3 and T4 on the result of F1–F3, reporting PASS/FAIL/BLOCKED and steps.
- Explicitly defers F4, F5 code, F6, F8, F9, T2, T5 and T6 for this round.
- Caps this round at two workflow runs under the CI budget.
- Requires a final Round 1 DONE entry in AGENT-LOG.md, then stop for the reviewer's next directive.

### Root cause / motivation
The reviewer is converting the broad finding list into a bounded, ordered work order so the code agent fixes blockers first and does not make broad unrelated changes before the reviewer reassesses scope.

### Status
**Round 1 work order created with State GO.** It is a directive at this historical point in the branch; later reviewer directives may overwrite it. No product code or tests are changed by this commit.

### Classification
**Reviewer directive / task prioritization.**

### Pros
- Turns open findings into a specific ordered execution plan.
- Forces an explicit documented decision on F3 before implementation.
- Keeps the F7 scope split as proposal-only pending reviewer response.
- Restricts tests to T1, T3 and T4 in the first round and caps workflow runs.

### Cons / risks / edge cases
- The directive is a historical snapshot, not proof that these tasks were completed.
- Deferred findings remain open unless subsequent review rounds explicitly address them.
- No tests were run during this documentation audit.

---

## 156 — 0fd443f39da12e73fcbe8dd4803b9dd2f023b19c

**Message:** review: reviewer directs the loop; STOP protocol; CI budget is agent-only [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 04:08:11 UTC  
**File:** .review/README.md.

### Code changes
Adds a reviewer-authority and stop/wait protocol:
- Declares that the reviewer runs the loop on the owner's behalf and the agent works only on items in the current directive, in the order assigned.
- Defines directive states: GO means work on listed items only; STOP means do not finish/push further work, write current activity to AGENT-LOG.md and wait; WAIT means the round is done and the agent waits for the next directive.
- Requires the agent to fetch the branch and reread .review/DIRECTIVE.md before every push. If state is not GO or the current item has been removed, the agent must not push that work.
- Allows the reviewer to revert an agent commit with a normal revert commit, never a force-push.
- Explicitly rejects out-of-scope refactors, extra hardening, CI/workflow edits or unassigned features; they can only be proposed in AGENT-LOG.md pending approval.
- Clarifies that the four-code-commit CI budget applies to the agent only, not the reviewer.

### Root cause / motivation
The earlier protocol did not fully specify how a change in reviewer priority should stop work already in progress. This commit makes the current directive authoritative and adds explicit GO/STOP/WAIT states, pre-push checks and a policy against unrequested work.

### Status
**Reviewer control and stop protocol formalized.** No product code, tests or workflow changes.

### Classification
**Review governance / agent safety / scope control.**

### Pros
- Makes the latest reviewer directive the source of truth before every push.
- Provides explicit STOP and WAIT semantics.
- Prevents unassigned work from being committed.
- Clarifies who is subject to the CI budget.
- Preserves normal Git revert history and disallows force-pushes.

### Cons / risks / edge cases
- This file describes the historical review process; the current directive must be reread from the PR head before acting as the code agent.
- Reviewer process documentation does not establish that any individual F/T finding is resolved or verified.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 156

- **Diffs reviewed:** 156 / 522.
- **Last audited SHA:** 0fd443f39da12e73fcbe8dd4803b9dd2f023b19c.
- **Next source commit:** d53eb21f3bd09dd4b265646b5efa36d328c4fa7a — F1: add Use default cache location [skip ci].
- **Product-code finding:** commits 149–152 extend Windows junction identity handling to an external file symlink whose physical target lies beneath a cache root reached through an ancestor junction. The tests are Windows-specific and establish the selected cache path spelling and physical target mismatch.
- **Review-process finding:** commits 153–156 introduce the initial .review finding register, six test tasks, an agent/reviewer/owner workflow, a four-code-commit CI budget, a Round 1 GO directive, and GO/STOP/WAIT authority rules. These are review metadata and not product feature fixes or CI results.
- **Initial review snapshot:** at head c999a554 (152 commits), reviewer listed F1–F9 as OPEN and T1–T6 as OPEN. The directive then prioritized F1, F2, an explicit F3 decision, an F7 split proposal only, and T1/T3/T4. These statuses are historical and must not be projected onto the final PR without rechecking later rounds.
- **CI execution:** no tests were run during this documentation audit. PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- **No claim of PR completion:** commits 157–522 remain unaudited.


---

## 157 — d53eb21f3bd09dd4b265646b5efa36d328c4fa7a

**Message:** F1: add Use default cache location [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:17:13 UTC  
**Files:** frontend/bindings/TDrive/internal/app/app.ts, frontend/src/api/cache-location.ts, frontend/src/ui/chrome/ProfileMenu.dom.test.ts, frontend/src/ui/chrome/ProfileMenu.svelte, internal/app/cache_location.go, internal/app/cache_location_test.go.

### Code changes

**Backend reset operation**
- Adds App.UseDefaultCacheLocation.
- Rejects mobile-platform calls, resolves TDrive's persistent data directory, and inspects cache-location.json using Lstat.
- Treats a missing preference as an idempotent success.
- Requires an existing preference to be a regular file, then removes the directory entry with os.Remove. The comment explains that unlinking makes startup observe either the old complete preference or no preference, not a partially-written JSON file.
- The platform default cache location takes effect after restart; active cache service objects retain their startup path.

**Bindings and API**
- Adds the generated Wails binding UseDefaultCacheLocation with call ID 2843505049.
- Adds useDefaultCacheLocation in frontend/src/api/cache-location.ts and routes it through invokeBackend.

**Profile-menu UI**
- Adds a Use default location menu item with a stable ID, rotate/reset icon and desktop text.
- Adds resetCacheLocation, which shares cacheBusy state, invokes the backend method and shows a success toast explaining that the default will be used after restart.
- Adds a DOM assertion that the menu contains the new action.

**Tests**
- Adds TestUseDefaultCacheLocationRemovesPreference, which saves a custom preference, invokes reset, verifies the preference file is absent, reloads cache configuration and verifies no custom cache remains configured.
- Adds TestUseDefaultCacheLocationIsIdempotent, which verifies reset succeeds when no preference exists.

### Root cause / motivation
The reviewer finding F1 says there was no supported path back from a custom cache to the OS default. Users otherwise had to locate and manually delete cache-location.json. This commit adds a backend reset method and a UI action.

### Status
**Basic reset operation and menu action implemented; reviewer check immediately identified three defects.** The backend reset and test exist, but the action was not yet fully correct across platform visibility, generated-binding comments and localization. Commit 158 records those defects; commit 160 fixes the assigned F1a items.

### Classification
**Feature completion / user-facing reset action + API binding + tests.**

### Pros
- Makes reset discoverable without manually editing/deleting the preference file.
- Treats no existing preference as an idempotent success.
- Removes the preference rather than writing a synthetic default path, preserving platform-specific default resolution.
- Tests the persisted-preference removal and subsequent configuration reload.

### Cons / risks / edge cases
- The UI button was placed outside the desktop-only conditional, so it rendered on Android/iOS even though the backend rejected mobile calls; reviewer finding F1a1.
- The new generated binding comment was attached to the wrong API function, while SelectCacheLocation lost its comment; reviewer finding F1a2.
- The two new UI strings were absent from the desktop locale catalogs; reviewer finding F1a3.
- The reset uses Lstat followed by os.Remove on the preference path; it does not pin the parent directory with os.Root. The file is in the per-user config directory, but replacement races are not addressed by this diff.
- The success toast still reuses the generic Restart needed string; reviewer explicitly defers that copy issue to F6.
- No tests were run during this documentation audit.

---

## 158 — 8683bfed826deb175eb96d29ebe79c8d75b8368c

**Message:** review: F1 in-flight check, 3 defects (F1a) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:19:24 UTC  
**File:** .review/REVIEW.md.

### Code changes
Adds an in-flight reviewer check of commit d53eb21f, after reading its full diff. The reviewer explicitly confirms several implementation details:
- The binding call ID 2843505049 matches the Wails FNV-1a hash for App.UseDefaultCacheLocation.
- The cache-location config test helpers exist.
- api.ts re-exports the cache-location API module.
- The commit uses [skip ci] as required by the review protocol.

The reviewer then opens three F1a defects:
1. **Major — mobile UI visibility:** the Use default location button sits outside the !isMobilePlatform conditional and therefore renders on Android/iOS, although the backend rejects mobile calls. The existing mobile DOM test only checks that the custom cache-location button is absent; it does not check the new default button.
2. **Minor — swapped generated-binding comments:** the SelectCacheLocation comment is attached above UseDefaultCacheLocation, and SelectCacheLocation has no comment. The reviewer asks for the comments to be moved to the correct functions and bindings regenerated instead of hand-edited.
3. **Minor — missing localization:** the new Use default location label and restart explanation are absent from the desktop locale JSON catalogs.

The reviewer notes that reusing Restart needed in the success toast is a later F6 copy concern, not an F1a blocker.

### Root cause / motivation
This is the reviewer's immediate inspection of the first F1 implementation. The review finds defects not covered by the initial reset test or the desktop DOM assertion and converts them into a specific follow-up item F1a.

### Status
**Three defects identified and assigned; no production or test files changed by this commit.** F1 is described as fixed but pending F1a; the reviewer says F1 will be marked VERIFIED after F1a. This commit does not mark it verified.

### Classification
**Reviewer code review / defect report.**

### Pros
- Confirms the binding ID and several setup assumptions instead of assuming the entire implementation is wrong.
- Identifies the missing mobile assertion that allowed the UI defect through.
- Separates a later toast-copy issue from the immediate F1a fixes.
- Gives concrete file/line evidence and a clear follow-up order.

### Cons / risks / edge cases
- The review status is an intermediate snapshot; F1a remains pending in this commit.
- These are reviewer findings, not test failures independently reproduced in this documentation audit.
- No tests or CI were run by this documentation audit.

---

## 159 — 814a5df9f826f31f1928fc5c6aaffa3d5759e02f

**Message:** review: F1 check at d53eb21f, 3 defects; directive puts F1a first [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:19:28 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Updates the reviewer-owned directive:
- Changes its issued time and marks the previous 04:10 directive superseded.
- Adds F1a as the first work item: fix all three defects identified in the in-flight review of d53eb21f before starting F2.
- Marks F1 itself done but pending F1a.
- Retains F2, F3 and the proposal-only F7 tasks after F1a, plus T1/T3/T4.
- Preserves the two-workflow-run maximum for the round.

### Root cause / motivation
The reviewer found three defects in the first reset-action change and needed to pause the planned F2 work until those defects were corrected. This commit updates the directive so the agent cannot proceed to F2 while F1a is outstanding.

### Status
**Work order revised.** The first reset change remains pending reviewer verification; F1a becomes the top-priority item. No product code or tests change.

### Classification
**Reviewer directive update / task-priority correction.**

### Pros
- Keeps the assigned work aligned to the reviewer's latest findings.
- Prevents F2 from starting before the mobile UI, generated-comment and localization issues are addressed.
- Maintains the round's CI budget and other ordered tasks.

### Cons / risks / edge cases
- The directive is a time-specific snapshot and may be superseded by a later reviewer commit.
- It does not resolve the F1a defects itself.
- No tests or CI were run by this documentation audit.

---

## 160 — d2abe4d99aae05aa5292d6d6d909a2d73594d5d4

**Message:** F1a: correct reset action availability and localization [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:33:34 UTC  
**Files:** frontend/bindings/TDrive/internal/app/app.ts, frontend/src/ui/chrome/ProfileMenu.dom.test.ts, frontend/src/ui/chrome/ProfileMenu.svelte, 24 files under frontend/src/ui/i18n/catalogs/desktop/, internal/app/cache_location.go.

### Code changes

**Mobile-only visibility defect**
- Moves the closing {/if} in ProfileMenu.svelte so the Use default location item is inside the same desktop-only conditional as the existing cache-location action.
- Extends the mobile DOM test to assert both #profile-menu-cache-location and #profile-menu-cache-location-default are absent.

**Generated-binding comment correction**
- Removes the UseDefaultCacheLocation binding from its incorrect location near SelectCacheLocation and reinserts it in the generated API section next to the correct function group.
- Moves the SelectCacheLocation doc comment back above SelectCacheLocation in internal/app/cache_location.go and leaves the UseDefaultCacheLocation comment above its own function.
- The binding call ID remains 2843505049.

**Localization**
- Adds the two reset-action strings to 24 desktop locale JSON catalogs: ar, bn, de, es, fa, fr, he, hi, id, it, ja, ko, nl, pl, pt-BR, pt-PT, ru, th, tr, uk, ur, vi, zh-CN and zh-TW.

### Root cause / motivation
This commit implements the three F1a defects identified in commit 158 and prioritized by the updated directive in commit 159.

### Status
**All three reported F1a defects are addressed in the shown diff.** The mobile menu is desktop-gated, its absence is asserted in the mobile DOM test, generated API comments are restored to the right functions, and the strings are added to the desktop catalogs. The reviewer's explicit VERIFIED status is not changed in this commit itself, so do not infer reviewer verification from the agent's code commit alone.

### Classification
**Review-directed UI bug fix + generated-binding correction + localization + regression test.**

### Pros
- Prevents an unusable reset action from appearing on mobile platforms.
- Makes the mobile DOM test cover both cache menu items.
- Restores correct source comments and generated-binding comments.
- Adds translations for the two new strings across the touched desktop locale catalogs.

### Cons / risks / edge cases
- The diff also changes unrelated existing translations in some locale files, with visible replacement-character/garbled-text edits in examples such as Thai, Ukrainian, Urdu and Traditional Chinese. These appear unrelated to adding the reset strings and should be reviewed as unintended localization churn.
- The desktop-locale set contains 24 changed JSON files; the review note refers to 25 desktop catalogs, so the full catalog inventory should be checked before final UI sign-off.
- F1a is agent-fixed in code but this commit alone does not constitute the reviewer's VERIFIED status or a passing CI run.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 160

- **Diffs reviewed:** 160 / 522.
- **Last audited SHA:** d2abe4d99aae05aa5292d6d6d909a2d73594d5d4.
- **Next source commit:** d8b7c9dc39677b3226926ae5bf28fdcbe1823777 — reviewer F1a check; new F1b localization defect.
- **Review-loop finding:** the first F1 reset action was implemented in commit 157, reviewed in 158, reprioritized in 159, and patched for the three F1a defects in 160. F1 is not marked reviewer-VERIFIED by the code commit itself.
- **Localization caution:** commit 160 adds strings to 24 desktop locale JSON files but also changes unrelated existing translations in some files; the garbled-text edits are recorded as potential collateral damage.
- **CI execution:** no tests were run during this documentation audit. The PR's author-reported 12/12 result remains unverified through direct Actions API.
- **No claim of PR completion:** commits 161–522 remain unaudited.


---

## 161 — d8b7c9dc39677b3226926ae5bf28fdcbe1823777

**Message:** review: F1a check at d2abe4d9, 3 defects fixed, new regression F1b (U+FFFD corruption) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:50:05 UTC  
**File:** .review/REVIEW.md.

### Code changes
Adds the reviewer's in-flight check of commit d2abe4d9:
- Marks F1a1 VERIFIED: the default-location action is inside the desktop-only block and the mobile DOM test asserts the button is absent.
- Marks F1a2 VERIFIED: the SelectCacheLocation and UseDefaultCacheLocation comments now sit above their respective Go functions and generated TypeScript bindings.
- Marks F1a3 VERIFIED: both new strings are present in all 25 desktop catalogs.
- Reopens F1 with a new blocker F1b: the localization patch corrupted 11 existing translations that were not requested to change, plus one of its new Persian strings, by replacing multibyte characters with U+FFFD.
- Lists the 12 affected keys/files: Hebrew Enter fullscreen; Hindi Could not play audio; two Japanese entries; Korean review-failed-files string; Portuguese-Portugal Set an encryption password; Russian Opening text; Thai Selected items; Ukrainian Opening image; Urdu compatible-player error; Traditional Chinese Joined the drive; and the new Persian default-cache restart sentence.
- Requires restoring the 11 existing values byte-for-byte from d53eb21f, rewriting the new Persian string cleanly, and providing proof that frontend/src contains no U+FFFD hits and that the diff from d53eb21f contains no removed localization lines.
- Adds a process rule that non-ASCII catalog edits must use a UTF-8-safe insertion method and the replacement-character gate must be run before every push.

### Root cause / motivation
The reviewer's F1a verification discovered that the fix had repaired 11 pre-existing corrupted translations but had also introduced corruption into those same values while editing the localization JSON, and corrupted one new Persian translation. The reviewer treats this as a new blocker rather than accepting the functional UI fix alone.

### Status
**F1a1–F1a3 verified by the reviewer; new F1b blocker opened.** F1 is reopened until the translation regression is repaired. This review commit does not change product code or translations.

### Classification
**Reviewer verification + new localization integrity finding.**

### Pros
- Distinguishes verified parts of the UI fix from the newly introduced translation regression.
- Gives exact keys/files and reproducible proof commands.
- Establishes a preventive UTF-8 editing gate for later localization work.

### Cons / risks / edge cases
- The 12 corruptions are a new defect in the F1a patch; adding the strings is not sufficient until the original values are restored.
- Reviewer status is a point-in-time result at commit d2abe4d9, not the final PR status.
- No tests were run during this documentation audit.

---

## 162 — 5af6d310d8561bf6d538b74ac42caba9c3e68cf2

**Message:** review: directive puts F1b (restore corrupted translations) before F2 [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 04:50:09 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
- Supersedes the previous 04:25 directive with a new 04:55 work order.
- Adds F1b as the first blocker: restore the 11 existing damaged translations and repair the new Persian string; paste both proof-command outputs into AGENT-LOG.md.
- Explicitly says no other work is to proceed until F1b is pushed.
- Marks F1 and F1a verified, pending F1b.
- Keeps F2, F3, proposal-only F7 and T1/T3/T4 after the translation repair.
- Makes the frontend U+FFFD grep a standing gate before every push touching non-ASCII files.
- Retains the two-workflow-run cap for the round.

### Root cause / motivation
The reviewer has reopened F1 because of the newly detected localization corruption. The directive makes the translation restoration a hard prerequisite before continuing with the cache-unavailable startup notice.

### Status
**Reviewer priority updated; F1b is now mandatory before F2.** No product code or translations change.

### Classification
**Reviewer directive / work-order update.**

### Pros
- Prevents unrelated feature work from proceeding while a known localization regression remains.
- Requires specific proof output, not just an assertion that strings were fixed.
- Keeps F1/F1a verification separate from F1b.

### Cons / risks / edge cases
- The directive is a historical work-order snapshot; later directives supersede it.
- No production code, tests or CI changes are made.
- No tests were run during this documentation audit.

---

## 163 — 3f4dd9f9402c3ac975c42c17bbcfade6e0420d4c

**Message:** F1b: restore corrupted desktop translations [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:10:58 UTC  
**Files:** .review/AGENT-LOG.md, frontend/src/ui/i18n/catalogs/desktop/fa.json, he.json, hi.json, ja.json, ko.json, pt-PT.json, ru.json, th.json, uk.json, ur.json, zh-TW.json.

### Code changes
- Restores the 11 affected pre-existing translation values byte-for-byte from commit d53eb21f.
- Re-inserts the two F1a strings in the restored catalogs without rewriting the surrounding existing multibyte values.
- Rewrites the Persian restart sentence using JSON Unicode escapes so the new value can be inserted without rewriting other UTF-8 content in fa.json.
- Appends an F1b agent-log entry documenting the restoration and the two proof commands:
  - git grep -nP for U+FFFD under frontend/src returns no output (exit code 1, no matches).
  - git diff d53eb21f across frontend/src/ui/i18n filtered for removed lines returns no output; the equivalent diff has zero removed lines and 48 added translation lines across 24 desktop catalogs.

### Root cause / motivation
Commit 160 had introduced U+FFFD replacement characters into 11 existing translation values and one new Persian value. The reviewer required restoration against the known-good pre-F1a commit and proof that no pre-existing localization line was removed.

### Status
**Agent records F1b restored and supplies the requested command outputs.** The later reviewer check in commit 165 independently marks F1b VERIFIED.

### Classification
**Localization regression fix + evidence log.**

### Pros
- Restores the exact prior values instead of attempting to retype translations.
- Uses a targeted insertion approach for the new strings.
- Records machine-checkable proof for both the replacement-character gate and zero removed localization lines.

### Cons / risks / edge cases
- The proof is recorded in the source agent log; it is not a test execution performed by this documentation audit.
- The F1b changes fix the known 12 strings; the global U+FFFD scan is the broader guard against additional corruption.
- No tests were run during this documentation audit.

---

## 164 — 9e66bf7117ebad8cd192de1263daf777603e947e

**Message:** F2: report unavailable cache folders and provide recovery actions [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:23:08 UTC  
**Files:** backend/datadir/datadir.go, backend/datadir/datadir_test.go, frontend/bindings/TDrive/internal/app/app.ts, frontend/src/api/cache-location.ts, frontend/src/ui/app/AppRoot.dom.test.ts, frontend/src/ui/app/AppRoot.svelte, 24 desktop locale JSON files, internal/app/app.go, internal/app/cache_location.go, internal/app/cache_location_test.go.

### Code changes

**Datadir error context**
- Adds cacheFolderDescription to describe the selected TDrive cache path, a generic configured cache path, or the platform default.
- Adds withCacheFolderError to wrap cache-operation failures with a user-readable folder context: Cache folder <path> is unavailable.
- Changes CreateCacheTemp to named return values and wraps any returned error with the cache-folder context.
- Adds tests that check an upload/scratch-cache failure names the selected folder.

**App startup issue capture and API**
- Adds cacheLocationStartupIssue to App, protected by backendStartupMu.
- During ServiceStartup, captures any loadCacheLocation error into that field while retaining the existing startup warning log.
- Adds GetCacheLocationStartupIssue, returning the captured startup issue or an empty string.
- Changes loadCacheLocation error paths so missing/unreadable preferences, invalid selected roots, changed roots and marker validation failures identify the cache folder.
- Adds the generated Wails binding and frontend API wrapper for GetCacheLocationStartupIssue.

**Startup recovery notice**
- In AppRoot.svelte, after lifecycle.start completes, desktop builds query GetCacheLocationStartupIssue. Mobile skips the query and desktop notice.
- Adds an assertive alert for an unavailable folder, including the folder path and two actions: Choose again and Use default location.
- Choose again invokes selectCacheLocation and changes the notice into a restart-required status when a new base is selected.
- Use default invokes useDefaultCacheLocation and changes the notice into a restart-required status.
- Both actions share a busy state and route errors through notifyAppError.
- Adds a fixed-position notice with alert/status accessibility semantics and responsive action buttons.
- Adds DOM tests for unavailable-cache notice contents, both recovery actions, restart messaging and mobile exclusion.

**Localization**
- Adds the three new UI strings to the 24 changed desktop locale JSON catalogs: Cache folder unavailable, Choose again, and Restart TDrive to use the selected cache location.

### Root cause / motivation
The reviewer finding F2 says that a missing selected cache volume causes upload/staging operations to fail without telling the user why or offering a way to recover. Startup previously only printed a warning. This commit carries the failure context to the UI and provides two recovery actions that do not require manually deleting the preference file.

### Status
**A visible startup recovery notice and both recovery actions are implemented in the changed app path.** The reviewer later marks F2 fixed with three F2a follow-ups: dismissibility, translated/sanitized error body, and correct design tokens. The notice body in this commit is the raw wrapped Go error string, so those follow-ups remain real issues.

### Classification
**User-facing recovery feature + backend error propagation + API binding + UI/DOM tests + localization.**

### Pros
- Replaces a console-only warning with a visible, accessible alert.
- Gives the user both a reselect path and a return-to-default path.
- Carries the cache folder context into CreateCacheTemp and startup validation failures.
- Keeps mobile out of desktop-specific cache recovery UI.
- Adds UI tests for the two recovery actions and restart state.

### Cons / risks / edge cases
- The notice cannot be dismissed in this implementation, including after it changes to the restart-required state; reviewer F2a1.
- The body displays the raw Go error chain, which may include internal package names and filesystem details and is not translated. Reviewer F2a2 requires a folder-only translated sentence with raw diagnostics kept in a disclosure or log.
- The CSS uses var(--fg, CanvasText), a token the reviewer says does not exist in the repository. Reviewer F2a3 asks for the actual design tokens.
- The notice is queried after lifecycle.start completes; it is not proven by this diff to precede all other startup telemetry or future analytics disclosure. The later merged master adds an analytics notice system, so startup ordering needs review against the merged tree.
- No tests were run during this documentation audit.

---

## 165 — 54df6ce97c57e738dfc6533f0cf323114f23cd2b

**Message:** review: verify F1b + F2 at 9e66bf71; F6 promoted to blocker (move to Settings); merge master first [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:26:25 UTC  
**File:** .review/REVIEW.md.

### Code changes

**F1b verification**
- Marks F1b VERIFIED.
- Records that the full-tree U+FFFD search at 9e66bf71 finds one result in backend/mountfs/names.go:175, a pre-existing intentional Go source literal also present at c999a554; frontend/src has zero hits.
- Records that the comparison d53eb21f to 3f4dd9f9 shows zero removed localization lines.
- Marks F1, F1a and F1b VERIFIED.

**F2 review**
- Marks F2 FIXED but opens three F2a follow-ups:
  - a1: the notice cannot be dismissed, including the restart state; add a close button.
  - a2: replace raw/untranslated Go error text with a translated sentence naming the folder only; retain raw diagnostics in a Details disclosure or log.
  - a3: replace the unknown --fg CSS token with the design-system tokens already used by SettingsWindow.
- Confirms the new binding ID matches the expected FNV-1a hash, startup issue is captured under backendStartupMu, CreateCacheTemp errors name the folder, mobile skips the notice, and both recovery buttons have DOM tests.

**Owner decision and F6 promotion**
- Records the owner decision to move cache location into a dedicated Settings → Storage section, not leave it in the profile menu.
- Promotes F6 to a blocker.
- Directs the branch to merge current origin/master first. The review says the fork's master is at d1f8b257 and contains newer upstream work including AppImage WebKit packaging, usage analytics and v2.4.0.
- Specifies the Storage settings design and behavior: desktop-only Storage section; current cache path with a default suffix; Change button; Use default only for custom locations; inline restart status; show any startup cache issue in the section; remove both cache actions and related state/handlers from ProfileMenu; open Settings from the startup notice; add Settings DOM/E2E tests; delete the obsolete profile-menu SVG preview; propose new PR-body text in AGENT-LOG.md.
- Requires UTF-8-safe localization edits and retains the U+FFFD gate.

### Root cause / motivation
The reviewer has verified the translation repair and inspected the new F2 implementation. The remaining F2a defects are small corrections, but the location controls living in the profile menu are now considered a blocker because the project has a Settings window and Storage is the appropriate place for persistent storage configuration. Master also needs to be merged before building on the newer Settings and analytics layout.

### Status
**F1/F1a/F1b marked VERIFIED; F2 marked FIXED with F2a OPEN; F6 promoted to blocker.** No code changes are made in this review commit.

### Classification
**Reviewer verification + follow-up findings + owner-directed scope change.**

### Pros
- Provides explicit evidence for the localization regression fix.
- Separates F2 completion from its three remaining UI/UX follow-ups.
- Converts the Storage placement decision into a concrete implementation spec.
- Requires a clean merge from current master before Settings work.

### Cons / risks / edge cases
- F6's new Settings scope is larger than simply moving two menu buttons; it also requires desktop-only section registration, localization, current-path display, reset/change states, startup warning placement and DOM/E2E coverage.
- The review references a historical fork-master/base divergence; the actual merge commit and parent SHAs are recorded in commit 167.
- The directive is process/review content, not proof that the Settings migration was implemented.
- No tests were run during this documentation audit.

---

## 166 — 7588e1b7df7a68d4135f0e250d169acebfba2530

**Message:** review: directive, merge master, then move cache location into Settings (F6) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:26:29 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Replaces the earlier F1/F2-first work order with a new directive:
1. Merge origin/master d1f8b257 using a merge commit, not a rebase or force-push; record conflicts.
2. Complete F6 by moving the cache location UI into a desktop-only Settings → Storage section, removing both ProfileMenu actions and making ProfileMenu identical to master's version; add tests and delete the obsolete SVG preview.
3. Complete F2a: make the notice dismissible, replace raw errors with a translated sentence, use real design tokens, and add Open Settings.
4. Make and document the F3 RAM-disk marker decision.
5. Write the F7 split proposal only.
6. Run T1/T3/T4 and report PASS/FAIL/BLOCKED.

It also sets a two-run CI budget for the round, specifying one run after merge plus F6 and a final run at round end, and repeats the U+FFFD, gofmt and vitest gates before every push.

### Root cause / motivation
The owner has decided that F6 is the next blocker and the reviewer needs the branch synchronized with current master before implementation. The directive records the revised order and concrete verification gates.

### Status
**Work order superseded and reprioritized.** No product code or tests change.

### Classification
**Reviewer directive / scope and sequencing update.**

### Pros
- Makes the merge-before-F6 dependency explicit.
- Defines the exact Settings migration and required tests.
- Keeps F2a and F3 in the active round without allowing unrelated F4/F5/F8/F9 work.
- Specifies CI and text-encoding verification gates.

### Cons / risks / edge cases
- This directive is a historical snapshot; later reviewer directives may change order and state.
- It does not implement the Settings section or satisfy the verification tasks.
- No tests or CI were run during this documentation audit.

---

## 167 — e8e140e690b38ae321fe06a0409931757ed0a4af

**Message:** M: merge origin/master (d1f8b257) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:37:50 UTC  
**Merge parents:** 7588e1b7df7a68d4135f0e250d169acebfba2530 and d1f8b257f2aecebbbc2da542b2f4d17df86d3c24.  
**Merge result:** 35 changed files reported, 5,598 additions and 99 deletions.

### Code changes
Merges the current fork origin/master commit d1f8b257 into the PR branch using a two-parent merge commit. The merge brings in upstream changes that are not part of the original configurable-cache implementation, including:
- The v2.4.0 release notes and release workflow changes.
- A new analytics subsystem: backend/analytics recorder, sender and state, backend/core analytics orchestration and analytics-notice tests.
- Engine/daemon/service dispatch updates for the analytics disclosure/recording flow.
- Transfer metrics instrumentation and tests, plus changes across upload/download/resumable transfer paths.
- Personal-drive and shared-drive integration changes.
- Linux AppImage runtime/launcher changes related to the WebKit/GLES packaging work.
- Windows/macOS/iOS build metadata and installer/plist changes.

The verified changed-file inventory at the merge commit includes:
.github/release-notes/v2.4.0.md; .github/workflows/release.yml; .gitignore; README.md; backend/analytics/recorder.go, recorder_test.go, sender.go, state.go; backend/core/analytics.go, analytics_notice_test.go, engine.go; backend/daemon/server_dispatch.go; backend/media/server.go; backend/services/file/download.go, folder_download.go, resumable_download.go, resumable_download_run.go, resumable_run.go, service.go, transfer_metrics.go, transfer_metrics_test.go, upload.go, upload_backup.go; backend/services/personaldrive/service.go; build/README.md; build/config.yml; build/darwin/Info.dev.plist and Info.plist; build/ios/Info.dev.plist and Info.plist; build/linux/AppRun; build/windows/info.json; build/windows/installer/project.nsi and wails_tools.nsh; build/windows/store/README.md.

### Root cause / motivation
The reviewer directive asks to merge the latest master before implementing F6 because upstream has already changed the Settings window, added analytics disclosure/recording and updated the AppImage runtime. The PR branch must carry those changes forward rather than implementing Storage UI against an obsolete layout.

### Status
**Master merge commit created.** This is a branch synchronization event, not a cache-location feature commit. The second parent is the specified master SHA d1f8b257. Commit 168 records the reviewer's verification of the merge.

### Classification
**Merge integration / upstream synchronization.**

### Pros
- Brings the PR branch forward to the specified master commit without rebasing/rewriting history.
- Includes the latest Settings and analytics work needed for the planned F6 UI change.
- Preserves the reviewer-requested merge history and can be checked by parent SHA.

### Cons / risks / edge cases
- The merge adds substantial unrelated-to-cache source changes (analytics, transfer metrics, release/build packaging) that need to remain intact during later PR work.
- The AppRoot/F2 notice now coexists with the newly merged analytics-notice system; startup notice ordering and disclosure sequencing require attention in later review.
- A merge commit has no single linear patch that represents the full merge; the combined branch state and both parents are the relevant evidence.
- The commit message contains [skip ci]; this merge itself provides no workflow result.

---

## 168 — cad7bd4d0c5ec8fcd6aceebd49559195b994bca2

**Message:** review: M (merge master) verified at e8e140e6 [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 05:55:21 UTC  
**File:** .review/REVIEW.md.

### Code changes
Adds the reviewer's M verification entry:
- Confirms the merge comparison d1f8b257 → e8e140e6 has behind_by 0 and ahead_by 167.
- Confirms the changed-file set is the PR branch's files plus .review files; no master-only file is spuriously modified, so work from upstream PRs #208, #209 and #210 was not reverted.
- Checks that the merged SettingsWindow still contains the Usage privacy row from #209.
- Confirms no conflict markers.
- Confirms the U+FFFD scan has only the pre-existing match in backend/mountfs/names.go:175.
- Records that zero CI runs have been used in the current round and instructs continuation with F6.

### Root cause / motivation
The reviewer requested evidence that the master merge was clean and retained the upstream Settings/analytics work before the cache-location UI is moved into Settings.

### Status
**Merge M marked VERIFIED by the reviewer.** This is verification of integration only; it does not verify F6 or the overall PR.

### Classification
**Merge verification / review evidence.**

### Pros
- Records the exact merge comparison and ahead/behind result.
- Confirms the usage-privacy Settings row survived the merge.
- Checks for conflict markers and localization replacement-character regressions.

### Cons / risks / edge cases
- The verification is limited to the merge state at e8e140e6.
- It does not establish that subsequent F6 or F2a changes preserve master-only work.
- No tests or CI were run during this documentation audit.

---

## Checkpoint after commit 168

- **Diffs reviewed:** 168 / 522.
- **Last audited SHA:** cad7bd4d0c5ec8fcd6aceebd49559195b994bca2.
- **Next source commit:** retrieve from compare page 9; commit 168 is the eighth entry on that page.
- **F1 status:** reviewer confirms F1, F1a and F1b VERIFIED after the corrupted translation values are restored; the reset toast's generic wording remains deferred to F6.
- **F2 status:** implementation is marked FIXED with F2a OPEN: make the notice dismissible, translate/sanitize the body and use valid design tokens; add Open Settings after F6 is moved into Settings.
- **F6 status:** promoted to blocker. The cache location UI must move to Settings → Storage, and the profile menu must be restored to the master's version.
- **Master merge:** commit e8e140e6 is a two-parent merge with second parent d1f8b257; the reviewer marks it VERIFIED at commit 168 after checking the Settings privacy row, conflict markers, changed-file set and U+FFFD gate.
- **CI execution:** this documentation audit did not run tests. Review notes state zero workflow runs used at the M verification checkpoint; this is source review metadata, not a run result from this audit.
- **No claim of PR completion:** commits 169–522 remain unaudited.


---

## 169 — 3b5a4dc6f3d26ab6f64200ecb901f20aa3f16961

**Message:** F6: move cache location into Settings and cover Storage actions  
**Git author/date:** Deepesh J — 2026-12-08 06:08:36 UTC  
**Files:** .review/AGENT-LOG.md; docs/screenshots/cache-location-menu-preview.svg (deleted); frontend/bindings/TDrive/internal/app/app.ts; frontend/e2e/settings.spec.ts; frontend/e2e/wails-mock.ts; frontend/src/api/cache-location.ts; frontend/src/ui/app/AppRoot.svelte; frontend/src/ui/chrome/ProfileMenu.dom.test.ts; frontend/src/ui/chrome/ProfileMenu.svelte; frontend/src/ui/i18n/catalogs/{asia,chinese,en,europe-mena,western-europe}.ts; frontend/src/ui/settings/SettingsWindow.svelte; frontend/src/ui/settings/settings-store.ts; frontend/src/ui/settings/settings-window.dom.test.ts; internal/app/cache_location.go; internal/app/cache_location_test.go.

### Code changes

**New native file-manager action**
- Adds App.OpenCacheLocation. It rejects mobile platforms, resolves the active cache location, requires its directory to exist and be a directory, then launches the platform file manager:
  - Windows: explorer.exe with the cache path as one argument.
  - macOS: open with the cache path as one argument.
  - Other desktop platforms: xdg-open with the cache path as one argument.
- Uses exec.Command arguments directly, not a shell, so the selected path is not interpreted as shell syntax.
- Adds the generated TypeScript binding and an API wrapper.

**Settings → Storage**
- Adds a desktop-only Storage settings section to SettingsWindow, backed by the SettingsSection union and a folder-cog icon.
- Loads the active CacheLocation and any startup cache issue when the Storage section becomes visible.
- Shows the active cache directory. Appends “(default)” when base is empty.
- Adds Change… to call selectCacheLocation, Use default (only while a custom base is configured), and Open folder to launch the system file manager.
- After a successful change/reset, shows an inline restart-required status.
- Displays a warning row when GetCacheLocationStartupIssue returns a startup issue.
- Removes the two cache-location actions, handlers, imports, busy state and DOM coverage from ProfileMenu.
- Deletes the old SVG screenshot depicting the cache-location action in the profile menu.

**Tests and E2E**
- Adds SettingsWindow DOM tests for desktop visibility, current path and warning, hiding Use default for the OS default, Change/Use default/Open folder API behavior, restart status, and mobile exclusion.
- Updates the Playwright Settings E2E test to open Storage, verify the current path, change it, confirm restart status, reset to default, and open the folder.
- Extends the shared Wails E2E mock with defaults for all cache-location bridge methods.
- Updates the profile-menu test to assert it contains only Settings, updates and logout.

**Localization**
- Adds the Storage section navigation key to the five grouped catalogs covering 25 Settings locales.
- The content rows and some new AppRoot text remain English at this commit; the reviewer later moves all remaining localization into a dedicated Phase B after functional changes stabilize.

**Agent log**
- Proposes updated PR-body copy describing Settings → Storage, open-folder support, custom/default selection, recovery actions and restart semantics.
- Claims the profile menu files are byte-identical to master and lists local static checks.
- Explicitly says local Go/TypeScript test execution was BLOCKED because the session's connected repository runner supported Git operations only and DNS could not resolve github.com. These are agent-reported checks, not independently run in this documentation audit.

### Root cause / motivation
The owner promoted F6 to blocker: cache location belongs in the Settings window's Storage section, not the account/profile menu. This commit implements that move and adds the requested ability to inspect the active location and open it in the system file manager.

### Status
**F6 UI migration is structurally implemented in this commit.** ProfileMenu and its tests have the cache actions removed; Settings receives the Storage section and controls; the outdated profile-menu preview is deleted. The reviewer checks the first CI run and discovers four failed jobs, leading to commit 172's F6a corrections and a later localization phase.

### Classification
**Review-directed feature relocation + platform integration + Settings UI + DOM/E2E tests + localization.**

### Pros
- Places persistent cache configuration in the settings surface designated by the owner.
- Displays the actual resolved cache path and distinguishes the OS default from a custom base.
- Adds an explicit Open folder capability with direct process arguments and no shell interpolation.
- Gives the unavailable-volume warning a stable place in Settings even after the startup notice is dismissed or the app is restarted.
- Adds DOM and E2E coverage for the new Settings flow.
- Restores the profile menu to the upstream master version and deletes the obsolete preview.

### Cons / risks / edge cases
- The OpenCacheLocation process is started and then Process.Release is called. The reviewer later flags that the child may not be reaped on Linux; commit 172 switches to a goroutine calling Wait.
- The file-manager test compares command.Path to the bare executable name. exec.Command resolves it with LookPath, so Linux/macOS runners may see an absolute executable path; this caused a targeted race/test failure and is corrected in commit 172.
- User-facing cache errors use %q for paths in several Go error paths, which doubles Windows backslashes. The reviewer flags and commit 172 fixes these.
- New Settings content labels and the startup Open Settings action are not fully localized in this first F6 commit. The reviewer creates a build-first/translations-last phase plan.
- The cache warning row renders the raw startup issue string, including Go error details, in Settings. F2a later separates the visible folder message from raw diagnostic details.
- CI run 1 subsequently reports four failed jobs; the code commit itself is not a test pass.

---

## 170 — f7c60b69f57f078940ecd1bbcf44c214a786fa56

**Message:** review: F6 at 3b5a4dc6, CI run 1 red (4 jobs), F6a defects + log corrections  
**Git author/date:** Deepesh J — 2026-12-08 06:15:30 UTC  
**File:** .review/REVIEW.md.

### Code changes
Records the first CI run for the F6 implementation:
- Workflow run 47999804635: Android and static/vulnerability analysis passed.
- Generated bindings, tests/frontend build, Windows Wails build (windows/amd64), and targeted race detector failed.
- Linux/macOS builds, iOS, WebKit and browser-contract jobs were still running at the time of the review snapshot.

The reviewer confirms:
- ProfileMenu.svelte and ProfileMenu.dom.test.ts have blob SHAs identical to master.
- The outdated profile-menu SVG preview is deleted.
- Storage is filtered from mobile navigation and SettingsSection includes storage.
- OpenCacheLocation's binding ID 3312916397 matches its FNV-1a method hash.
- exec.Command passes the path as a direct argument, not through a shell.
- The proposed PR-body paragraph is suitable for the owner to apply.

The reviewer also corrects two inaccurate claims in the agent log:
- Short SHAs 89e6560 and 768835b did not exist on the branch; F6 was one commit, 3b5a4dc6.
- The merge from master was authored by the code agent/branch owner, not an external reviewer.

Opens F6a as a blocker with four specific fixes:
1. **Generated bindings:** Go doc-comment changes did not match the checked-in bindings. Regenerate bindings with the Wails generator rather than hand-editing.
2. **Windows path formatting:** %q escapes path backslashes and causes a user-visible path with doubled backslashes. Use a plain path format in cache error messages.
3. **Linux/macOS executable test:** the test assumes command.Path is the bare command name; exec.Command runs LookPath, so actual paths may be /usr/bin/open or /usr/bin/xdg-open. Compare filepath.Base(command.Args[0]) or args instead, and record the real failing lines.
4. **Child process reaping:** Process.Release does not reap the file-manager process; use a goroutine calling command.Wait.

Also requests F6b localization of AppRoot's Open Settings action; the Storage section's remaining hard-coded strings are placed on the later translation list.

### Root cause / motivation
The F6 implementation was pushed as the scheduled CI checkpoint. The reviewer inspected all four failures and separated real implementation/build issues from the agent log's inaccurate SHA/merge statements.

### Status
**F6 is structurally accepted but blocked by four CI failures.** The reviewer opens F6a and provides concrete corrections. CI run 1 is a real red workflow, not a green status.

### Classification
**CI review / defect triage / scope and evidence correction.**

### Pros
- Identifies failure causes instead of merely recording that four jobs are red.
- Confirms important F6 properties such as master-identical profile menu, mobile section gating and no shell interpolation.
- Corrects inaccurate provenance statements in the agent log.
- Converts failures into bounded, reviewable fixes.

### Cons / risks / edge cases
- CI was incomplete at the time of review; several build/browser jobs were still running.
- The review references generated bindings and tests that require actual CI/native toolchain verification.
- The CI budget is now consumed for run 1; no immediate rerun is allowed.
- No test suite was run during this documentation audit.

---

## 171 — 7130dfbb9beb19acc195583ab4c27cedf37081c6

**Message:** review: directive, F6a (red CI) + F2a + F3 in parallel, one CI run on the 4th code commit  
**Git author/date:** Deepesh J — 2026-12-08 06:15:34 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Supersedes the previous work order after the F6 red CI run:
- Makes F6a the first blocker: regenerate bindings, fix path formatting, correct the executable test assertion, and reap the child process with Wait.
- Adds F2a functional requirements: dismiss the notice, replace raw Go errors with a plain-English folder message with details/log fallback, and use valid design tokens.
- Requires an explicit F3 decision among the reviewer's proposed marker policies before implementing it.
- Allows F6b localization of AppRoot's Open Settings text.
- Limits code work to a batch of up to four commits; commits 1–3 use [skip ci] and the fourth triggers CI. Do not rerun the first red workflow.
- Defers F7 split proposal until CI is green and keeps T1/T3/T4 as wrap-up tasks.
- Retains U+FFFD, gofmt and commit-SHA provenance gates.

### Root cause / motivation
The reviewer's F6a findings must be corrected, but the owner also wants F2a and F3 progressed without waiting for a separate review round. The directive provides a constrained batch and preserves the four-code-commit CI budget.

### Status
**Work order reprioritized; F6a, F2a and F3 become parallel Phase A tasks.** No product code or tests change.

### Classification
**Reviewer directive / task sequencing / CI budget update.**

### Pros
- Makes the first CI batch's red-job corrections explicit.
- Enables functional remediation of F2a and F3 while keeping work within the CI budget.
- Distinguishes functional changes from localization and end-of-round verification.

### Cons / risks / edge cases
- The directive is a snapshot; it is changed again by commit 173.
- The [skip ci] and fourth-code-commit policy is process guidance, not automatic GitHub enforcement.
- No tests or CI are run by this directive.

---

## 172 — 87c5d21d42bfd161925114f3990db999852a8ba0

**Message:** F6a: fix cache path errors and process handling  
**Git author/date:** Deepesh J — 2026-12-08 06:26:34 UTC  
**Files:** .review/AGENT-LOG.md, backend/datadir/datadir.go, frontend/bindings/TDrive/internal/app/app.ts, internal/app/cache_location.go, internal/app/cache_location_test.go.

### Code changes
- Changes withCacheFolderError from %q to %s so Windows paths do not display with doubled backslashes.
- Changes the OpenCacheLocation “not a directory” error, cache-folder-not-regular preference error and cache-volume-marker-not-regular error from %q to %s for the same user-facing path formatting issue.
- Replaces command.Process.Release() with a goroutine that calls command.Wait(), allowing the file-manager child process to be reaped rather than left as a zombie.
- Changes TestCacheLocationOpenCommandPassesSelectedPathAsSingleArgument to compare filepath.Base(command.Args[0]) with the expected executable name while retaining the one-argument path assertion.
- Updates the checked-in generated comments for GetCacheLocationStartupIssue and UseDefaultCacheLocation to match the generator output reported in CI.
- Adds the AGENT-LOG evidence with exact failing lines from the targeted race detector:
  - darwin subtest reported /usr/bin/open rather than the bare name open.
  - linux subtest reported /usr/bin/xdg-open rather than xdg-open.
- The agent log says the Wails generator executable was unavailable in its Git-only environment; the binding comment changes were copied from CI's generated diff. The reviewer later accepts that as a one-off, pending the next CI run.

### Root cause / motivation
This commit addresses the four F6a defects opened by the reviewer: Windows path escaping in user-visible errors, incorrect executable path expectations in tests, child process reaping, and generated-binding comment drift.

### Status
**F6a a2–a4 fixed in code. F6a a1 accepted provisionally by the reviewer, pending CI verification.** The commit itself carries [skip ci] and provides no new workflow result.

### Classification
**Review-directed bug fix + process lifecycle correction + test correction + generated-binding synchronization.**

### Pros
- Prevents path formatting from doubling Windows separators in messages.
- Ensures the launched file manager is waited/reaped asynchronously.
- Makes the test portable across PATH resolution behavior.
- Aligns generated binding comments with the expected Wails output.
- Logs the actual test failure output rather than a guessed cause.

### Cons / risks / edge cases
- A goroutine calls Wait and intentionally ignores its error; launch is the user-visible operation, but a later child exit failure is not surfaced.
- The bindings were hand-synchronized from CI output because the generator was unavailable locally; the reviewer explicitly requires the next CI run to verify them.
- The test's direct argv/path assertion remains the key contract; no platform test was run in this audit.
- No tests were run during this documentation audit.

---

## 173 — 308839316380a63a095306870101476b1d830160

**Message:** review: directive, owner rule: build first, translations last  
**Git author/date:** Deepesh J — 2026-12-08 06:34:42 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Replaces the prior “parallel” work order with three phases:

**Phase A — functional work first**
1. F6a: finish the four red-CI corrections, with the generated binding comments to be verified in CI.
2. F2a functional changes only: dismissible notice, real design tokens, plain-English folder-only message with raw details behind Details/log.
3. F3: document the chosen marker policy before implementing it.
4. F4: route mount write staging through the configured cache or document why not; inventory other disk-heavy paths and their storage.
5. F5: full logout must complete best-effort when the selected cache is missing and should clean the previous cache on logout/switch.

**Phase B — translations**
- Do not add any entries to frontend/src/ui/i18n/catalogs/** until Phase A is green and reviewer-verified.
- Keep new UI text as English literals; continue using desktopText/translate wrappers where already present.
- Maintain a Strings to localize list in AGENT-LOG.md with file/line references.
- Later localize F6b, F2a notice strings and the whole backlog in one UTF-8-safe pass.

**Phase C — wrap-up**
- F7 split proposal only.
- Run T1/T3/T4, then T2/T5, recording PASS/FAIL/BLOCKED.

The directive also says not to work F8, F9 or T6 in this round, requires a clean U+FFFD scan and gofmt, and says never to hand-edit generated bindings.

### Root cause / motivation
The owner decides to stabilize all functional behavior before spending time on translations, because each later UI change would otherwise require repeated locale edits and increase the risk of UTF-8 corruption.

### Status
**Work sequence changed from parallel functional/localization work to build-first, translations-last.** No product code changes.

### Classification
**Reviewer directive / phase separation / localization process control.**

### Pros
- Reduces localization churn while the settings/recovery experience is still changing.
- Makes the required F4 mount-stage inventory and F5 logout guarantee explicit.
- Prevents hand-edited Wails bindings from becoming the norm.
- Creates a controlled Phase B list for the affected user-facing strings.

### Cons / risks / edge cases
- The directive now includes F4 and F5, both wider than the originally assigned F1/F2/T1/T3/T4.
- English literals temporarily remain in UI code until Phase B, so the feature is not fully localized during Phase A.
- This is process instruction, not evidence that F3/F4/F5 have been fixed.

---

## 174 — e1945801d20e5fcd440baa6b29db0df754b35466

**Message:** review: F6a check at 87c5d21d; owner plan change (build first, i18n last)  
**Git author/date:** Deepesh J — 2026-12-08 06:35:05 UTC  
**File:** .review/REVIEW.md.

### Code changes
Records the reviewer's check of F6a at commit 87c5d21d:
- **a2 FIXED:** changed path-bearing user errors in the touched files from %q to %s.
- **a3 FIXED:** the test now checks filepath.Base(command.Args[0]); the agent provided the actual failing output showing /usr/bin/open and /usr/bin/xdg-open.
- **a4 FIXED:** the launcher now uses command.Wait in a goroutine instead of Process.Release.
- **a1 ACCEPTED, pending CI:** the generated binding comments were manually synchronized from CI's generator diff because the Wails generator was not available in the Git-only environment. The reviewer accepts the one-off approach, but CI must validate it.
- Marks the whole batch unverified until a future CI run.
- Records the owner rule: build functional code first, translations last; Phase A includes F6a, F2a functional work, F3, F4 and F5; Phase B covers F6b/F2a i18n; Phase C covers F7 and test tasks.

### Root cause / motivation
The reviewer checks the F6a correction commit and formalizes the owner's sequencing decision. It distinguishes three actual code fixes from the generated-comment change that still needs CI evidence.

### Status
**F6a a2–a4 marked FIXED; a1 provisionally accepted pending CI.** Overall F6a is not marked fully verified because the batch CI is still outstanding.

### Classification
**Reviewer verification / owner plan change.**

### Pros
- Confirms the fixes against the actual code and test failure output.
- Does not pretend the generated binding comments have been validated without the generator/CI.
- Establishes one functional-first plan across the next remediation items.

### Cons / risks / edge cases
- The generated binding job can still fail on the checked-in comments.
- The plan expands into F4/F5 and requires a larger cross-service/storage audit.
- No tests were run during this documentation audit.

---

## 175 — d0b690e1efbc74f42f4b1d589be0e3fa2445fa32

**Message:** F2a: make startup cache recovery notice actionable and dismissible  
**Git author/date:** Deepesh J — 2026-12-08 06:42:28 UTC  
**Files:** .review/AGENT-LOG.md, frontend/src/ui/app/AppRoot.dom.test.ts, frontend/src/ui/app/AppRoot.svelte.

### Code changes
- Makes the cache-location notice state more specific: unavailable state stores both a visible message and the full raw diagnostic details; restart state stores only its restart message.
- Extracts the folder portion from the backend error string (the Cache folder … is unavailable: prefix) and displays a plain-English message such as “The cache folder /path/TDrive is unavailable.” If no parseable folder is available or it is the generic configured-cache phrase, displays “The configured cache folder is unavailable.”
- Moves the raw Go error string into a collapsed HTML Details disclosure instead of displaying it as the main notice body.
- Adds a dismiss button with an X icon to both unavailable and restart notice states; clicking it clears the notice.
- Replaces unknown CSS variables with the actual Settings design tokens: --color-border-soft, --radius-md, --color-surface-1, --color-text, --color-text-muted, --space-*, --control-md, --type-xs and --focus-ring.
- Adds DOM tests to dismiss an unavailable notice and to prove the raw diagnostic remains behind a closed Details section, recovery can transition to the restart state, and that restart notice is also dismissible.
- Updates the agent log with the localization backlog and static check results. Go and Vitest execution remain BLOCKED in the Git-only environment; the reviewer requires the code commit batch to be verified by CI.

### Root cause / motivation
Commit 164's startup notice was always visible once an issue was captured, showed the raw Go error chain directly, and used a non-existent --fg token. The reviewer opened F2a1–F2a3; this commit addresses the three functional UI issues while leaving translations for Phase B.

### Status
**F2a functional implementation applied.** The notice can be dismissed in both states, raw diagnostics are placed behind Details, the visible message names the cache folder without the error chain, and the UI uses existing design tokens. Localization remains deliberately deferred.

### Classification
**UI accessibility/usability fix + privacy/error presentation hardening + DOM regression tests.**

### Pros
- Gives the user control to dismiss the recovery UI after taking note of the problem.
- Avoids exposing raw Go error details as the primary user-facing text while retaining them for troubleshooting.
- Uses existing design-system tokens instead of invented CSS variables.
- Tests dismissal and restart-state transitions.

### Cons / risks / edge cases
- The visible English message still uses a literal string; the directive explicitly defers localization until Phase B.
- The folder is parsed from a formatted error string, so any future change in the backend prefix/separator can cause a generic message or misparsed path. A structured error/DTO would be more robust.
- The Details disclosure remains plain English and untranslated in Phase A.
- The code uses a manually extracted path from a free-form error string rather than a structured location field.
- No tests were run during this documentation audit.

---

## 176 — d0c8a756f57196ea6ee93135cf9ec30e7b22125d

**Message:** review: owner rules, 10-minute commit heartbeat + reasoned early CI trigger  
**Git author/date:** Deepesh J — 2026-12-08 06:46:03 UTC  
**Files:** .review/DIRECTIVE.md, .review/README.md.

### Code changes
- Adds a commit-heartbeat policy for the code agent while State is GO: at least one commit every 10 minutes. If no code is ready, an AGENT-LOG-only commit with a timestamp, activity, completed work and blockers counts as the heartbeat but does not count toward the four-code-commit CI budget. No heartbeat applies in STOP or WAIT.
- Adds a reasoned early-CI policy. CI can run before the fourth code commit only when a one-sentence CI-reason is included in the commit message and repeated in AGENT-LOG.md. Valid cases are changes verifiable only by CI (e.g. generated bindings or platform-specific builds), a red CI job blocking further work, or building on uncertain state.
- An early CI run resets the four-code-commit counter; the reviewer can reject a weak reason and revoke the allowance.
- Adds directive text that one early run is allowed because generated bindings can only be verified by CI, and includes the ten-minute heartbeat requirement.

### Root cause / motivation
The owner wants visible, regular branch progress while the reviewer is directing a live code loop, without using empty commits or pushing broken code. The new rule allows a justified early workflow when local validation is impossible or generated/platform-specific behavior cannot be checked offline.

### Status
**Review process expanded with heartbeat and early-CI rules.** No product code, test or workflow changes.

### Classification
**Review governance / CI budget and communication policy.**

### Pros
- Establishes a measurable cadence without requiring fake code commits.
- Keeps review-only heartbeat commits separate from code-commit CI budget.
- Requires an explicit reason for an early CI trigger and records it in both commit message and agent log.
- Removes heartbeat requirements when the reviewer has stopped work.

### Cons / risks / edge cases
- The heartbeat policy applies to the historical code-agent/reviewer workflow, not to this documentation-only audit.
- It is process documentation, not a GitHub Actions enforcement mechanism.
- An early CI run still consumes a workflow slot and resets the code-commit counter.
- No CI was triggered by this documentation audit.

---

## Checkpoint after commit 176

- **Diffs reviewed:** 176 / 522.
- **Last audited SHA:** d0c8a756f57196ea6ee93135cf9ec30e7b22125d.
- **Next source commit:** 0595aa2147b82633b95650604b40be3bcb12b136 — reviewer checks F2a and records the missed commit-heartbeat gap.
- **F6:** Storage settings migration is structurally implemented in commit 169; the old profile menu files are intended to match master exactly. The first CI run (47999804635) was red in generated bindings, tests/frontend, Windows Wails build and targeted race detector. F6a fixes path formatting, executable assertion and process reaping; generated binding comment sync is accepted provisionally pending CI.
- **F2:** F2a now makes the startup notice dismissible, moves raw diagnostics into collapsed Details, renders a folder-only English sentence, and uses real Settings design tokens. The new strings remain unlocalized until Phase B.
- **Owner work sequencing:** commit 173 changes the work plan to functional implementation first, translations last; Phase A now includes F6a, F2a functional pieces, F3, F4 mount write staging, F5 logout/old-cache cleanup. Phase B is localization. Phase C is split proposal and tests.
- **Review process:** commit 176 adds a ten-minute heartbeat while GO and a reasoned early-CI exception, separate from the four-code-commit budget.
- **Test execution:** no tests were run during this documentation audit. The source agent log says local Go/Vitest tests were blocked; first CI is confirmed red. Later CI results must be checked rather than assumed.
- **No claim of PR completion:** commits 177–522 remain unaudited.


---

## 177 — 0595aa2147b82633b95650604b40be3bcb12b136

**Message:** review: F2a check at d0b690e1, heartbeat gap, AGENT-LOG rewrite [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 06:56:50 UTC  
**File:** .review/REVIEW.md.

### Code changes
Records the reviewer's F2a check at commit d0b690e1:
- Confirms the unavailable and restart notice states both have a dismiss control.
- Confirms the design tokens are defined in the Settings and theme token stylesheets and the old var(--fg) usage is gone.
- Confirms the visible notice is a plain sentence naming the folder and the raw error is behind a collapsed Details disclosure.
- Confirms no localization catalog entries were added, in accordance with the build-first/translations-last owner rule.
- Marks F2a FIXED, awaiting CI run 2.

Adds two small follow-ups to the next code commit:
1. **F2a-1 error-contract test:** pin the exact output of cacheLocationUnavailableError for a selected base and device-missing error, using filepath.Join so Windows path separators are handled correctly. Update the stale startup-issue test fixture that still contains quoted paths.
2. **F2a-2 DOM timing:** wrap the final notice-dismissal assertion in vi.waitFor, consistent with the earlier dismissal test, to avoid a timing race.

The review also records:
- A 13+ minute gap since the prior agent commit while GO. It is gap 1 and a warning, not a strike; future gaps over ten minutes count.
- The agent log was rewritten in commit 169. The reviewer says it must remain append-only; corrections should be added as timestamped Correction entries rather than editing existing history.
- CI batch count is two code commits (F6a and F2a); F3 is #3 and F4 #4 to trigger run 2, unless a justified early CI reason is recorded.

### Root cause / motivation
The reviewer wants the user-visible error format to be an explicit compatibility contract because the AppRoot notice parses that string to extract the folder. The DOM test also needs to wait for Svelte's state update after clicking Dismiss. The review records governance concerns separately from the product defects.

### Status
**F2a marked FIXED pending CI, with two small test/documentation follow-ups.** No production or test code changes in this review commit.

### Classification
**Reviewer verification + follow-up test requirements + process compliance review.**

### Pros
- Explicitly confirms the three functional F2a requirements against the source diff.
- Identifies that the frontend parser depends on a backend error string and asks for a test to pin that contract.
- Separates a timing-related DOM-test reliability issue from production behavior.
- Records the heartbeat gap as a warning rather than retrospectively treating it as a strike.

### Cons / risks / edge cases
- Parsing a free-form backend error string remains a coupling risk even when its format is pinned by a test.
- F2a remains awaiting CI run 2.
- Append-only agent-log requirements are process policy; this documentation audit has not run the source agent's checks.
- No tests were run during this documentation audit.

---

## 178 — 10cea06d572015ffa62e746667630bc8686d78bd

**Message:** review: directive 06:59, F2a checked, follow-ups folded into the next code commit  
**Git author/date:** Deepesh J — 2026-12-08 06:57:04 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Updates the work order to record F6a and F2a as the first two code commits in the current CI batch:
- F6a commit 87c5d21d is #1.
- F2a commit d0b690e1 is #2 and was reviewed at 06:59 as functionally fixed, awaiting CI run 2.
- Requires F2a-1 (exact backend error-format test and stale fixture update) and F2a-2 (wait for DOM dismissal update) inside the next code commit, without creating a separate CI run for either.
- Reasserts that AGENT-LOG is append-only for the agent; corrections must be appended as timestamped correction entries.
- Sets F3 as next after the F2a test follow-ups, then F4 mount-write staging, then F5 best-effort logout and previous-cache cleanup.

### Root cause / motivation
The reviewer has accepted the functional F2a fix but asked for two small safeguards. The directive keeps those follow-ups bundled into the next code commit before proceeding to the RAM-disk policy and staging/logout tasks.

### Status
**Work order updated.** No production code, tests or CI changes.

### Classification
**Reviewer directive / sequencing and process update.**

### Pros
- Keeps F2a's test follow-ups small and inside the existing CI batch.
- Preserves the four-code-commit checkpoint: F3 becomes #3, F4 #4.
- Explicitly prevents further rewriting of the historical agent log.

### Cons / risks / edge cases
- The directive is a point-in-time work order and is superseded later.
- It does not itself implement F2a-1 or F2a-2.
- No tests or CI were run by this directive.

---

## 179 — 7a961812c6ae8116b4bee590307f0a4ecfbf809d

**Message:** F2a: pin unavailable cache location error  
**Git author/date:** Deepesh J — 2026-12-08 08:19:37 UTC  
**File:** internal/app/cache_location_test.go.

### Code changes
- Adds TestCacheLocationUnavailableErrorNamesSelectedFolder.
- Builds a selected cache base under /mnt/archive and constructs the expected cache folder with filepath.Join(base, "TDrive").
- Calls cacheLocationUnavailableError with the selected base and a synthetic "device is missing" error.
- Requires the exact formatted error to equal: Cache folder + selected TDrive directory + is unavailable: device is missing.
- Updates TestGetCacheLocationStartupIssueReturnsCapturedIssue so its fixture uses the unquoted path format rather than the previous %q-quoted format.

### Root cause / motivation
The frontend now parses the backend error to extract the selected cache folder. The reviewer wants the Go error shape pinned so a future wording change cannot silently degrade the UI to a generic message. The use of filepath.Join makes the test portable across Windows and Unix path separators.

### Status
**Backend error-format contract test added and stale fixture updated.** Production logic is unchanged. The test was not run during this documentation audit.

### Classification
**Regression test / API-format contract.**

### Pros
- Pins the exact prefix, folder path and suffix used by the frontend extraction logic.
- Uses filepath.Join so Windows and Unix expected paths differ correctly.
- Removes an outdated fixture that still showed the old quoted path.

### Cons / risks / edge cases
- The test makes a free-form error string a cross-language contract. A structured folder/message DTO would be less brittle, though this commit follows the reviewer's requested design.
- The commit changes only tests, not the cache error formatter.
- No tests were run during this documentation audit.

---

## 180 — 7577b1c44c954ebd9c8475c6b706de4511de1b9d

**Message:** F2a: await cache notice dismissal in DOM test  
**Git author/date:** Deepesh J — 2026-12-08 08:19:43 UTC  
**File:** frontend/src/ui/app/AppRoot.dom.test.ts.

### Code changes
Changes the final assertion in the test "keeps the raw startup error behind Details and allows dismissing the notice in both states" from an immediate query to an awaited vi.waitFor assertion after clicking the dismiss button.

### Root cause / motivation
Svelte updates the DOM asynchronously in response to state changes. The preceding test already waits for the notice to disappear after dismissal, but the second test asserted synchronously and could race the component update. This commit makes both tests use the same waiting pattern.

### Status
**DOM test timing assertion hardened.** No production UI logic changes.

### Classification
**Frontend test reliability fix.**

### Pros
- Prevents a timing-sensitive immediate assertion from failing before the Svelte state update is rendered.
- Aligns the dismissal assertion with the established wait pattern in the prior test.

### Cons / risks / edge cases
- It improves test synchronization but does not prove the test passes.
- No Vitest execution was performed during this documentation audit.

---

## 181 — 1f4b635c4348998f5a9546db105459454e2c8a8c

**Message:** docs: record F2a follow-ups [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:19:45 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends a Round 2 completion entry and records F2a-1 and F2a-2 as implemented:
- F2a-1 is associated with TestCacheLocationUnavailableErrorNamesSelectedFolder and the corrected startup-issue fixture.
- F2a-2 is associated with the vi.waitFor update in the AppRoot DOM test.
- Both are explicitly marked TEST BLOCKED because the GitHub API-only session could not run Go or Vitest.
- The log says no external PR comments/formal review submissions were present and treats DIRECTIVE.md and REVIEW.md as the review authority.

### Root cause / motivation
This is the reviewer-required evidence record for the two F2a follow-ups. It preserves the fact that source changes were made without claiming tests were executed.

### Status
**F2a follow-ups recorded as implemented, with test execution blocked.** This is an agent log entry, not reviewer verification or a passing CI result.

### Classification
**Review/process evidence log.**

### Pros
- Records exactly which test and fixture changes were made.
- Keeps IMPLEMENTED distinct from TEST BLOCKED.
- Avoids claiming local test success where execution was unavailable.

### Cons / risks / edge cases
- The agent log says Round 2 DONE while CI run 2 is still pending in the reviewer directive; the commit's completion statement should be interpreted as code-task completion, not CI acceptance.
- This is an append-only process artifact and does not change product code.
- No tests were run during this documentation audit.

---

## 182 — 916376e17a1dc07b185ed8e0f20e2d2ef0350b3e

**Message:** docs: record F3 fail-closed recovery decision [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:20:16 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Records the F3 policy decision:
- Keeps the selected-volume marker requirement and fail-closed cache behavior.
- Rejects recreating a missing marker merely because the visible directory is empty and writable.
- Explains the mount-point ambiguity: after an ordinary removable volume disappears, the underlying mount-point directory may also be empty and writable. Recreating the marker there would make the application silently treat the wrong filesystem as the selected volume.
- States that a rebooted RAM disk must be selected again by the user so the new marker is created on the actual mounted filesystem.
- Requires both architecture documentation and the PR description to explain the recovery behavior.

### Root cause / motivation
The reviewer finding F3 identified that a RAM disk or freshly formatted removable volume loses its marker after reboot and remains unusable. The owner chooses the fail-closed policy because automatic marker recreation cannot distinguish a genuinely mounted empty RAM disk from an empty underlying mount-point directory.

### Status
**Policy decision documented; no code behavior changes.** A rebooted RAM disk requires explicit reselection. The existing Choose again recovery action is intended to make this recoverable without silently weakening volume identity.

### Classification
**Design decision / security policy.**

### Pros
- Preserves the original wrong-filesystem write protection.
- Makes RAM-disk recovery explicit and user controlled.
- Avoids automatic marker regeneration on a possibly unmounted mount point.

### Cons / risks / edge cases
- A rebooted RAM disk cannot be automatically reattached to the previous cache identity; the user must select the drive again.
- A new marker identity means the old cache contents are not automatically recognized as the same volume.
- This entry is an agent decision record; subsequent reviewer acceptance must be checked separately.
- No tests were run during this documentation audit.

---

## 183 — df3152bd38a1a48752292cc89fb2a4039d00575a

**Message:** docs: record F3 marker recovery decision [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:21:06 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
- Appends a timestamped correction explaining that the earlier Round 2 entry referred to pending SHA evidence because the GitHub contents API had not returned a conventional git-log listing.
- Repeats the F3 decision: keep marker identity validation, do not recreate a missing marker merely because a directory is writable, and require the user to select a rebooted RAM disk again.
- Reiterates that the architecture note should state this recovery behavior and that Choose again provides the supported recovery route.

### Root cause / motivation
This commit clarifies the reviewer's expected source-of-truth for SHAs and corrects the earlier agent-log wording around pending commit evidence while reiterating the selected-volume recovery decision.

### Status
**Documentation/provenance correction only.** No code, test or marker algorithm changes.

### Classification
**Process documentation correction / design-decision restatement.**

### Pros
- Makes the F3 decision easy to locate in the append-only log.
- Clarifies the earlier pending-SHA statement without rewriting history.
- Keeps the selected-volume marker rationale explicit.

### Cons / risks / edge cases
- Repeats the same F3 decision rather than introducing additional policy detail.
- Does not establish reviewer approval of F3 by itself.
- No tests were run during this documentation audit.

---

## 184 — 70aa21981bbd6e18512f3850de722bbe18e4793b

**Message:** F4: stage mounted writes in configured cache  
**Git author/date:** Deepesh J — 2026-12-08 08:21:09 UTC  
**File:** backend/mountcontroller/writer.go.

### Code changes
- Removes the direct os.UserCacheDir import/use from the mount writer setup.
- Imports backend/datadir and resolves the cache root through datadir.CacheDir.
- If the central cache resolver fails, returns an ErrInvalidConfiguration-wrapped error that preserves the underlying cache error rather than choosing an independent OS cache path.
- Leaves the subsequent mount-write adapter construction to use this resolved cache root.

### Root cause / motivation
The reviewer finding F4 says mount write staging still used the OS user cache instead of the selected TDrive cache. This meant mounted-drive writes could continue consuming the system disk even after the user moved the cache to another volume. The change routes that staging root through the central cache resolver.

### Status
**Mount write staging now uses datadir.CacheDir in the touched writer setup.** The failure path also respects the central fail-closed behavior and preserves the underlying cache resolution error. The later review/tests must establish whether all mount staging producers use this writer path and whether byte placement is verified.

### Classification
**Cross-service cache-routing fix / mount staging integration.**

### Pros
- Aligns mount staging with the same selected/default cache path used by other TDrive services.
- Avoids bypassing overlap and custom-volume validation through os.UserCacheDir.
- Preserves the underlying cache error for diagnostics.
- Addresses the core F4 disk-placement concern at the writer construction point.

### Cons / risks / edge cases
- A single cache-root substitution does not prove every mount write/temporary artifact uses that root; the reviewer explicitly requested an inventory of all disk-heavy paths.
- If datadir.CacheDir rejects the selected volume, mount writer initialization fails rather than using an independent default cache. This is consistent with fail-closed safety but affects availability.
- No tests are included in this commit and no tests were run during this documentation audit.

---

## Checkpoint after commit 184

- **Diffs reviewed:** 184 / 522.
- **Last audited SHA:** 70aa21981bbd6e18512f3850de722bbe18e4793b.
- **Next source commit:** 0176c44209d2b7575f9aad7e879b0b7f5137aede — docs: clarify RAM disk cache recovery and staging.
- **F2a:** reviewer marked the functional notice fixed; commits 179–180 add the exact backend error-format test and asynchronous DOM dismissal wait. Agent log records tests BLOCKED, not passed.
- **F3:** decision (c) retains marker validation and fail-closed behavior. Rebooted RAM disks must be selected again; automatic recreation of a marker on an empty writable mount point is unsafe because that path may be the underlying system filesystem.
- **F4:** mount controller writer setup now resolves staging through datadir.CacheDir rather than os.UserCacheDir. Full coverage of all heavy staging paths remains to be established.
- **Process:** commit 177 records a heartbeat warning (gap >10 minutes while GO) and requires AGENT-LOG to remain append-only. No strike was assigned for that first gap.
- **CI:** first F6 CI run was red; F2a follow-ups and F3/F4 code work are being batched for the next CI checkpoint. No tests were run during this documentation audit.
- **No claim of PR completion:** commits 185–522 remain unaudited.


---

## 185 — 0176c44209d2b7575f9aad7e879b0b7f5137aede

**Message:** docs: clarify RAM disk cache recovery and staging  
**Git author/date:** Deepesh J — 2026-12-08 08:21:11 UTC  
**File:** docs/architecture/cache-storage.md.

### Code changes
- Changes the UI documentation from the profile menu to Settings → Storage.
- Documents the Settings actions: Use default and Open folder.
- Updates the cache routing description to include cache-owned upload and mount-write staging following the selected location.
- Removes the obsolete profile-menu SVG preview and explanatory paragraph.
- Clarifies RAM-disk recovery: when a RAM disk is recreated without its old marker, TDrive does not automatically recreate it. An empty writable mount-point directory on the underlying system volume can look identical to an empty newly mounted RAM disk. The user must select the mounted RAM disk again through Choose again before cache writes resume.

### Root cause / motivation
The architecture page still described the old profile-menu layout and did not explain why marker recreation is intentionally prohibited for a rebooted RAM disk. The owner’s F3 decision requires documenting the safety rationale and recovery workflow.

### Status
**Architecture documentation synchronized with the Settings UI and F3 decision.** No production code or tests change.

### Classification
**Architecture documentation update.**

### Pros
- Removes stale profile-menu guidance and preview references.
- Explains why automatic marker recreation would undermine the wrong-filesystem protection.
- Documents explicit RAM-disk reselection as the supported recovery path.
- Records mount-write staging as part of the selected-cache behavior.

### Cons / risks / edge cases
- Documentation states the intended cache routing but does not prove that every staging producer uses the selected root; the inventory in the agent log and later review must be checked.
- No tests were run during this documentation audit.

---

## 186 — 29c019b5b4430e3e7cb2aea108ed527c4e703338

**Message:** F5: make full logout cache cleanup best-effort  
**Git author/date:** Deepesh J — 2026-12-08 08:24:16 UTC  
**File:** backend/auth/logout.go.

### Code changes
- Adds slog logging for cache-cleanup failures during full logout.
- Changes full logout so thumbnail cache removal, owned cache-temp cleanup, photo-backup staging removal and desktop photo staging removal are invoked through a best-effort helper.
- The helper logs a warning with the cleanup area and error but does not return the failure to the main logout operation.
- On iOS, failure to resolve the native Photos cache path or remove the Photos staging directory is also logged as best-effort.
- Persistent account/session/config/database cleanup remains mandatory and occurs before the cache cleanup block.
- User-selected source folders are not removed.

### Root cause / motivation
F5 says full logout must complete even when the custom removable cache is unavailable. Cache data is disposable, while persistent account/session state must still be deleted. Returning a cache error after deleting the account state could leave the user partially logged out.

### Status
**Full logout no longer aborts because the selected cache volume is unavailable during the changed cleanup operations.** Failures are diagnostics rather than blockers. The old-cache-on-location-switch lifecycle remains unresolved; this commit addresses logout only.

### Classification
**Logout correctness fix + fail-safe cleanup behavior + diagnostics.**

### Pros
- Ensures persistent account-state removal is not undone or interrupted by a disconnected cache disk.
- Preserves cleanup attempts for each owned cache subtree rather than stopping after the first failure.
- Logs which disposable area could not be cleaned.
- Leaves user-selected source folders untouched.

### Cons / risks / edge cases
- Cache residue may remain when the volume is unavailable; this is intentional rather than deleting the wrong filesystem.
- Cache cleanup warning logs include error objects; logging policy should continue to consider path-bearing errors.
- This change does not itself remove the prior cache tree when a user switches locations.
- No tests were run during this documentation audit.

---

## 187 — 266866d0bde1c992b36c24a88d3d9c14990707d9

**Message:** F5: cover full logout with missing cache volume  
**Git author/date:** Deepesh J — 2026-12-08 08:24:18 UTC  
**File:** backend/auth/logout_test.go.

### Code changes
Adds a full-logout regression test:
- Creates the persistent config/session/database files.
- Creates a selected cache directory with a valid volume marker and a private thumbnail payload.
- Configures datadir to use that custom cache.
- Deletes the selected cache directory to simulate the volume becoming unavailable.
- Calls ClearUserData(LogoutFull) and requires success.
- Asserts the persistent session/config/database files are removed.
- Asserts the missing custom cache preference remains configured; logout does not silently reset it to the platform default.

### Root cause / motivation
The implementation in commit 186 changes cleanup failures into warnings. This test proves the key security and user-state contract: full logout must still complete if the user-selected cache has disappeared, and it must not silently alter the cache preference.

### Status
**Regression test added for missing-volume full logout.** The source agent reports that native Go test execution was blocked in its repository API session; the follow-up CI evidence says the Linux job reached and passed the native auth logout test, but the overall workflow was later cancelled.

### Classification
**Regression test / logout failure-path coverage.**

### Pros
- Exercises the full logout entry point, not just the lower-level cleanup helper.
- Confirms durable account state is removed even when cache cleanup cannot run.
- Confirms the custom-cache preference is retained rather than reset.

### Cons / risks / edge cases
- This test covers an unavailable cache root; it does not prove all cache subtrees are removed when the volume is present.
- No local Go test was run during this documentation audit.
- The related workflow run was cancelled overall; individual job results must be reported separately from a green workflow.

---

## 188 — 81185dd913205d970b957f854d01053af6f5207b

**Message:** docs: record Phase A progress and F5 limitation [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:24:51 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends a Round 3 status table:
- F3 is marked DECIDED (c), with the fail-closed marker policy documented.
- F4 is marked IMPLEMENTED, TEST BLOCKED, with mount writer staging moved to datadir.CacheDir.
- F5 is marked PARTIAL FIX, TEST BLOCKED: full logout cache cleanup is best-effort and a missing-volume test is added, but prior-location cleanup remains unresolved.
- Adds a storage-path inventory covering thumbnail cache, photo-backup staging, upload/encryption/rendition/WebDAV scratch, mount write staging, updater payloads, in-memory mount snapshots, destination-local downloads, OS-temp video-thumbnail workspaces and persistent recovery journals.

The agent log explicitly states that selecting a new cache location only persists a preference; existing cache services and active mounts retain their startup cache root until restart. It says immediate recursive deletion from the folder-picker callback would risk removing files still in use. The author requests reviewer guidance on a pending-old-location cleanup record or acceptance of stale old-cache data until a safe cleanup workflow exists.

### Root cause / motivation
This is a progress and limitation record for the initial F3/F4/F5 functional batch. It makes the old-cache lifecycle limitation explicit instead of adding an unsafe live recursive delete.

### Status
**Agent reports F3 decision complete, F4 implementation present but untested, F5 partial.** No product code changes.

### Classification
**Review evidence / storage-path inventory / limitation disclosure.**

### Pros
- Enumerates important disk-heavy paths and distinguishes cache, destination-local, OS-temp and persistent-data storage.
- Clearly explains why immediate deletion of an old cache tree during a live settings switch is unsafe.
- Separates implemented code from blocked test execution and unresolved cleanup lifecycle.

### Cons / risks / edge cases
- The inventory is agent-authored and must be checked against actual call sites before PR-level sign-off.
- The old cache location can retain disposable data after a switch; a deferred cleanup mechanism or explicit acceptance is still needed.
- It is not evidence that F4 or F5 passed tests.

---

## 189 — ae9c703cb18990b297775748d9f105e30d4366df

**Message:** docs: record F4 F5 and CI status [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:25:30 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends a timestamped correction to the prior progress note:
- States F4 changed backend/mountcontroller/writer.go to use datadir.CacheDir instead of independently resolving os.UserCacheDir.
- Records that the F4 commit triggered CI run 255, which was cancelled.
- Records that the F5 code/test commit triggered run 257, which was initially reported queued.
- Clarifies that F5 does not clean an old cache tree immediately after a location switch because the active process and mounted sessions may still own the startup cache root.
- Says the PR description was updated with Settings → Storage, marker-backed RAM disk recovery, F4 mount staging, destination-local downloads and session-only video temp workspaces.
- States no manual workflow dispatch/rerun was issued and the agent log remains append-only.

### Root cause / motivation
The prior Round 3 status needed evidence and a correction about the workflow state, while the F5 old-cache deletion question remained open.

### Status
**Append-only progress/evidence correction.** No product code or tests change.

### Classification
**Review evidence / CI status log / scope limitation.**

### Pros
- Links the F4 implementation to its actual source path and describes the intended cache routing.
- Explicitly discloses that the previous cache is not deleted on a live location change.
- Avoids misrepresenting a queued workflow as passed.

### Cons / risks / edge cases
- The next correction in commit 191 supersedes the 08:57 queued status: run 257 was ultimately cancelled.
- This is an author-maintained process log, not independent CI verification.
- No tests were run during this documentation audit.

---

## 190 — f006007654670c13db4340ceed67e5e905338c6f

**Message:** F4: order cache staging imports  
**Git author/date:** Deepesh J — 2026-12-08 08:26:30 UTC  
**File:** backend/mountcontroller/writer.go.

### Code changes
Moves the backend/datadir import before backend/mountadapter in the local import block. No executable statements or behavior change.

### Root cause / motivation
The F4 patch added datadir to the mount writer imports. This commit corrects local import ordering.

### Status
**Import formatting corrected.** No behavior change.

### Classification
**Style / import-order correction.**

### Pros
- Keeps the import grouping/order conventional.

### Cons / risks / edge cases
- No functional code or test is changed.
- No gofmt or test suite was run during this documentation audit.

---

## 191 — 5e053e675db150946ab514c3c8e0a55954cce484

**Message:** docs: correct CI status and record completed tests [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:28:00 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends a timestamped correction that supersedes the earlier description of run 257 as queued:
- Run 257, on head 266866d0, completed with overall conclusion cancelled after a newer push.
- Its Linux job had already completed and passed:
  - native cache, auth logout and media workspace tests;
  - native biometric provider tests;
  - daemon, mount and folder-download tests.
- The Linux job's later platform-specific vet step was cancelled, as were broader build and other validation jobs.
- Run 258 targeted the latest head f0060076; the workflow-run endpoint reported queued while its job listing showed jobs initialized/running. The log calls this contradictory and does not treat it as pass/fail.
- No manual workflow dispatch or rerun was issued.

### Root cause / motivation
The earlier status correction was stale. This commit records the later result and distinguishes completed package-test steps from the cancellation of the overall workflow.

### Status
**CI status log corrected.** Run 257 is not a green workflow; only the listed Linux package test stages are explicitly reported as passed before cancellation. Run 258 remains unresolved in this snapshot.

### Classification
**CI evidence correction / agent log.**

### Pros
- Avoids reporting a cancelled overall workflow as successful.
- Preserves useful evidence from package test steps that completed before cancellation.
- Does not overstate run 258 when API endpoints disagree about queued versus initialized/running.

### Cons / risks / edge cases
- The log is authored by the code agent; full job logs and status need independent Actions verification during the final audit.
- Cancelled broader validation means this run cannot establish a full green platform matrix.
- No tests were run during this documentation audit.

---

## 192 — 3689da562c8b307f3fb09a58a80cb6b74e124144

**Message:** F8: return valid JSON for void Wails methods  
**Git author/date:** Deepesh J — 2026-12-08 08:33:51 UTC  
**File:** frontend/e2e/wails-mock.ts.

### Code changes
Changes the Wails E2E mock helper jsonResponse so an undefined method result is serialized as JSON null rather than passing undefined to JSON.stringify and constructing an invalid/empty response body.

### Root cause / motivation
The newly added Storage UI invokes Wails methods that return no value. The test mock's JSON response helper previously passed undefined directly to JSON.stringify; that does not yield a JSON value suitable for a valid response body. This could cause browser contract tests to fail even though the backend method correctly returns void.

### Status
**Void-method mock responses now use valid JSON null.** This is a frontend E2E harness fix, not a change to the production Wails method contract.

### Classification
**E2E infrastructure bug fix / test harness correction.**

### Pros
- Provides a valid JSON representation for void method responses in the mock bridge.
- Keeps the production API's void return semantics intact.

### Cons / risks / edge cases
- This commit is labeled F8 even though the first review round originally deferred F8; it is a test harness correction discovered while building the Storage UI.
- It changes only the E2E mock, not production Wails bindings or runtime serialization.
- No frontend tests were run during this documentation audit.

---

## Checkpoint after commit 192

- **Diffs reviewed:** 192 / 522.
- **Last audited SHA:** 3689da562c8b307f3fb09a58a80cb6b74e124144.
- **Next source commit:** b6b6c94d019b0d01a8b8c7fea0c3ad84aaaa2f66 — docs: record browser harness fix and CI evidence.
- **F4:** mount writer now uses datadir.CacheDir; a separate import-order commit follows. The source log inventories other storage paths and says mount read snapshots are in-memory, destination downloads are staged beside the destination, video frames remain in OS temp, and persistent journals remain under durable data.
- **F5:** full logout cache cleanup is best-effort and tested for a missing volume. Deleting the previous cache tree on location switch remains unresolved because services/mount sessions retain startup roots until restart; the author deliberately avoids unsafe live recursive deletion.
- **CI evidence:** run 257 overall cancelled after newer push, but its Linux job had already passed the named native package tests, biometric tests and daemon/mount/folder-download tests. Later vet and broader jobs were cancelled. Run 258 was inconsistent between workflow and jobs endpoints and is not treated as pass/fail in the source log.
- **F3:** retain marker identity and require a rebooted RAM disk to be selected again. Architecture documentation has been updated.
- **F8 harness fix:** void Wails methods in the E2E mock now return valid JSON null instead of an invalid body.
- **Test execution:** no tests were run during this documentation audit. Source agent log's local Go/Vitest limitations remain explicit.
- **No claim of PR completion:** commits 193–522 remain unaudited.


---

## 193 — b6b6c94d019b0d01a8b8c7fea0c3ad84aaaa2f66

**Message:** docs: record browser harness fix and CI evidence [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:34:49 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends evidence for the browser contract failure in CI run 258:
- The browser E2E test failed after clicking Use default because the Wails mock returned an undefined result.
- JSON.stringify(undefined) returns JavaScript undefined rather than a JSON payload, and the mock constructed a response with an empty body. The Wails runtime then raised Unexpected end of input, which surfaced as a Settings alert and removed the restart status expected by the test.
- Identifies the correction from commit 192: normalize undefined mock method results to JSON null.
- Records that the fix postdates run 258 and therefore is not validated by that run.
- Records the completed job results: Tests/frontend build, generated bindings, static/vulnerability analysis, targeted race detector and Android build passed; Linux Wails native/cache/auth/media/daemon/mount/CLI steps passed but packaging was cancelled; Windows CLI checks passed but Windows Wails build did not complete; browser contracts failed on the mock issue; macOS/iOS/WebKit and Windows Store packaging jobs were cancelled by newer pushes.

### Root cause / motivation
The Settings E2E scenario invoked a void Wails method, but the mock did not encode the void result as valid JSON. This commit provides a precise diagnosis and separates completed job-level successes from incomplete/cancelled platform coverage.

### Status
**Agent log evidence added.** No code change in this commit. CI run 258 is not a fully green workflow; the browser failure was diagnosed, and the fix was committed after the run.

### Classification
**CI evidence / browser failure diagnosis / agent log.**

### Pros
- Identifies the actual mock serialization issue rather than attributing it to the production Settings action.
- Preserves the fact that CI run 258 predates the mock fix.
- Records which job stages succeeded and which were cancelled.

### Cons / risks / edge cases
- Job-level passes do not turn a cancelled overall workflow into a green CI result.
- The new mock correction requires a later run to establish that the browser-contract job passes.
- The evidence is from the source agent log and CI artifacts; this documentation audit did not run CI.

---

## 194 — 2276f0b74211ca8cc64c4f49ed069774551463ff

**Message:** docs: record final CI 258 conclusions [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:35:22 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends a second correction clarifying the overall workflow state:
- Run 258 concluded cancelled on an older head after newer branch commits were pushed.
- The browser frontend-contract failure was diagnosed and fixed after the run.
- The successful job groups are listed: Tests/frontend build, Generated bindings, Static and vulnerability analysis, Targeted race detector and Android build.
- Linux and Windows Wails packaging, macOS/iOS, standalone WebKit media contracts and Windows Store sideload packaging were cancelled/incomplete.
- It explicitly says the void-response fix still awaits CI on a later permitted code batch.

### Root cause / motivation
The prior log entry contained both job-level green results and an overall cancelled conclusion. This correction makes the aggregate status unambiguous.

### Status
**CI status corrected to distinguish partial successes from overall cancellation.** No product code or test changes.

### Classification
**CI evidence correction / agent-log update.**

### Pros
- Prevents the cancelled run from being described as a complete pass.
- Notes that the browser fix was committed after run 258 and remains unverified by CI.
- Preserves the platform gaps.

### Cons / risks / edge cases
- The log describes a snapshot at a historical head; later runs must be checked independently.
- No tests were run during this documentation audit.

---

## 195 — 4efc53ea5d5c8dc2719c081dabf81a058247ae2d

**Message:** docs: ask reviewer for safe old-cache cleanup lifecycle [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:35:49 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends an explicit F5 design question:
- Full logout now deletes mandatory persistent account state first and makes disposable cache cleanup best-effort.
- A regression test simulates a removed custom volume, calls full logout, and verifies persistent files are removed.
- The old custom cache is not yet deleted when switching cache locations or logging out after a previous location was superseded.
- Active services and mounted sessions retain the startup cache root until restart; recursive deletion from the Settings callback could remove data still in use.
- Asks the reviewer to choose between a pending-old-cache journal consumed on next startup or synchronous shutdown/drain of cache services followed by cleanup.
- States that no recursive deletion path will be added until lifecycle ownership is explicit and testable.

### Root cause / motivation
The original F5 requirement says to remove old cache data on location switch or full logout. However, the cache preference change takes effect after restart while active services retain their startup directory. Deleting the old directory immediately could disrupt live cache/mount operations.

### Status
**F5 lifecycle issue surfaced for reviewer direction.** This is a design question, not an implemented cleanup mechanism.

### Classification
**Design escalation / risk disclosure / reviewer request.**

### Pros
- Identifies a real lifecycle race rather than implementing unsafe live recursive deletion.
- Distinguishes current-cache logout cleanup from previous-cache cleanup after a location switch.
- Requests an explicit ownership/lifecycle decision before destructive changes.

### Cons / risks / edge cases
- F5 remains partial until previous-cache cleanup is implemented or the reviewer explicitly accepts stale data.
- The log's test claims must be distinguished from actual test execution and CI evidence.
- No tests were run during this documentation audit.

---

## 196 — 44abc70cf3a36ce3271bfc803e819828b251efc8

**Message:** review: batch 08:19-08:35 checked (F4 path bug, F5 direction, rule breaks), directive 08:45 [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:39:13 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Replaces the previous directive after checking the 08:19–08:35 batch:
- Blocks further code pushes until CI run 259 on head 3689da56 finishes.
- Requires a ten-minute progress heartbeat while GO and accurate real UTC timestamps.
- Adds F4-1: the mount writer joins an extra TDrive component to datadir.CacheDir, but CacheDir already returns the TDrive cache directory. This creates the erroneous path …/TDrive/TDrive/mount-staging/<drive-id>. The directive requires removing the extra component and adding an exact path test. It also asks whether mount staging is read across restarts and, if so, how old staging paths are migrated or drained.
- Adds F5-T: the missing-cache logout test must restore the package-global datadir cache state with t.Cleanup.
- Chooses the F5-2 direction: deferred cleanup at next startup using a persistent journal. Before the cache preference changes, record old cache base/marker/time. On startup before cache-backed services are built, validate the marker, skip the active root, delete only the previous TDrive child relative to an opened root, and leave unsafe targets for retry; full logout also attempts pending entries best-effort. The directive calls for tests of correct marker, mismatch, same-root, symlinked child and unavailable volume.
- Adds a rule that the earlier F8-labelled Wails mock change must be relabelled F2a-3; the real F8 review item remains deferred.
- Caps the phase at four code commits and requires the current CI run to finish before pushing.

### Root cause / motivation
The reviewer found the F4 implementation was rooted one directory too high, identified a test-global leakage risk in F5, and selected deferred cleanup as the safe lifecycle for old cache roots. The directive turns these into concrete work items.

### Status
**Work order revised with F4-1 and a concrete F5 deferred-cleanup design.** It also makes CI run 259 a stop condition. No product code changes.

### Classification
**Reviewer directive / filesystem-path defect / cleanup lifecycle design / CI control.**

### Pros
- Finds the extra TDrive path segment before treating F4 as complete.
- Chooses deferred cleanup after the old process has stopped using its cache root.
- Requires marker identity, same-root and symlink tests before deleting old cache directories.
- Separates the F2a-3 mock correction from the true deferred F8 review finding.

### Cons / risks / edge cases
- The directive says retry after up to five attempts, but the first journal implementation in commit 199 must be checked for attempt accounting.
- A persistent journal is security-sensitive: corrupt or stale entries must never broaden deletion beyond the exact old TDrive child.
- The work order is reviewer process metadata; it does not itself fix F4 or implement F5-2.
- No tests were run during this documentation audit.

---

## 197 — 69d776c41d91f5fef632672f1869e5eab4a25c8c

**Message:** review: check 08:45 UTC, batch 7a961812..4efc53ea [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:39:35 UTC  
**File:** .review/REVIEW.md.

### Code changes
Records the reviewer's assessment of the batch:
- **F2a-1 FIXED:** the exact user-visible folder error is pinned by TestCacheLocationUnavailableErrorNamesSelectedFolder using filepath.Join, and the stale fixture is updated.
- **F2a-2 FIXED:** the AppRoot DOM dismissal assertion now waits for the state update.
- **F3 ACCEPTED (c):** keep the marker and require explicit reselection after RAM-disk recreation, because the empty mount point on the system disk could otherwise be mistaken for the RAM disk.
- **F4-1 DEFECT:** mount writer currently joins an extra TDrive segment beneath datadir.CacheDir; requires correction and a path-pinning test. The broader storage path inventory is considered useful.
- **F5 PARTIAL:** best-effort logout logic is directionally correct, but the test leaks the global selected cache state and must use t.Cleanup. Reviewer chooses deferred previous-cache cleanup at startup rather than live deletion.
- **F8 mislabel:** commit 3689da56 is an E2E mock fix, not the deferred F8 item; relabel as F2a-3.
- Records process violations: a second missed heartbeat (94-minute gap while GO) counts as a rule breach; the CI budget was exceeded by runs 255–259, with multiple runs cancelled by later pushes. The directive now blocks code pushes until run 259 completes.
- Records that timestamps in the agent log appeared to be in the future relative to the latest commit; they must be appended using the actual time of writing.
- Requires exact commit SHAs from source evidence and says the owner, not the code agent, applies PR-description changes.

### Root cause / motivation
The reviewer validates small fixes and design choices, but catches a serious F4 path mistake and F5 test-state leak. It also enforces the already documented progress/CI process after repeated violations.

### Status
**F2a-1/-2 fixed; F3 accepted; F4-1 and F5-T open; F5-2 direction chosen as deferred cleanup; F8 mislabel corrected.** Process status includes a heartbeat rule breach and CI budget overrun.

### Classification
**Reviewer findings / acceptance decisions / process enforcement.**

### Pros
- Separates fixed items from accepted design decisions and still-open defects.
- Pinpoints the exact F4 duplicate directory component.
- Explicitly recognizes the F5 global-state test leak.
- Prevents the agent from pushing code before the current CI run has completed.

### Cons / risks / edge cases
- The CI budget violation is historical evidence of workflow inefficiency; subsequent CI claims need exact run URLs and job conclusions.
- The deferred-cleanup direction still needs careful implementation and tests.
- Reviewer findings are point-in-time and must be refreshed against later commits.

---

## 198 — 19de26cee1f39c33a4be0c369acdf542e861ec12

**Message:** docs: record deferred cache cleanup lifecycle [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:40:34 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends an F5 implementation design:
- Records old cache roots in a private journal beneath persistent app data, including the marker identity for user-selected volumes.
- Schedules the old process cache root before changing the stored cache-location preference.
- Consumes journal entries at next startup after the old process has exited and before cache-backed services are initialized.
- Skips entries that resolve to the current active root.
- For custom volumes, requires the original marker to match before deleting the direct TDrive child.
- Retains entries for later retry when the old volume or marker is unavailable.
- Makes cleanup failures warnings rather than startup/logout blockers.
- States that full logout also attempts pending entries best-effort.
- Explicitly excludes persistent app data, user-selected folders, destination downloads and session-only OS-temp workspaces.

### Root cause / motivation
The reviewer chose deferred cleanup because active cache-backed services and mounts can still hold the previous process cache root. The old data should be deleted only after those owners have exited, not recursively removed by a live Settings callback.

### Status
**Design for deferred previous-cache cleanup documented; not yet implemented by this commit.** Commit 199 adds the first journal helper and commit 200 hooks it into startup.

### Classification
**Design decision / implementation plan / safety contract.**

### Pros
- Establishes a lifecycle boundary: consume old-cache cleanup during startup before new cache services exist.
- Binds custom cleanup to the original marker identity.
- Skips the active root and limits deletion to the TDrive-owned child.
- Keeps cache cleanup non-blocking.

### Cons / risks / edge cases
- The directive's five-attempt limit and actual retry bookkeeping must be compared with the implementation that follows.
- Journal operations themselves need bounded, regular-file and descriptor/path identity checks.
- No product code or tests change in this commit.

---

## 199 — e6e902e1cf13d32c1122fbd157d425d0dfa80179

**Message:** F5: journal previous cache roots for safe cleanup  
**Git author/date:** Deepesh J — 2026-12-08 08:41:22 UTC  
**File:** backend/datadir/cache_cleanup.go (new, 283 lines).

### Code changes
Adds a persistent cache-cleanup journal API:
- Defines CacheCleanupTarget with the prior cache base, TDrive cache directory, optional marker and marker-required flag.
- CurrentCacheCleanupTarget snapshots the process cache configuration, rejects unavailable/untrusted custom-cache state, resolves the effective cache directory and normalizes the exact target as the direct TDrive child.
- ScheduleCurrentCacheCleanup snapshots the active process cache root; ScheduleCacheCleanup validates/normalizes the target, serializes JSON, writes a private mode-0600 temp file under the persistent data directory, syncs/closes it, then renames it to a .json journal entry. Each target gets a separate file so successive changes can be queued without overwriting earlier pending roots.
- CleanupPendingCacheLocations resolves the persistent data directory and current active target, scans only files with the expected prefix and .json suffix, reads each through a bounded regular-file helper, and validates the JSON target.
- If the journal path is the current active cache path, it removes only the journal entry and does not delete the active root.
- Otherwise it calls removeScheduledCacheTree and removes the journal only after cleanup succeeds; malformed, unavailable or failed entries remain for a later startup. Errors are aggregated for warning logs.
- normalizeCacheCleanupTarget requires non-empty absolute paths, requires Directory to equal Base/TDrive, and rejects a custom target with a missing required marker.
- readCacheCleanupTarget bounds files to 4 KiB, verifies regular-file and SameFile identity before/after opening and reading, then unmarshals and normalizes.
- removeScheduledCacheTree rejects any target overlapping persistent data, opens the previous base with os.OpenRoot, verifies its identity, validates the custom-volume marker through the opened root when required, and delegates deletion of only the direct TDrive child to removeCacheDirOnRoot.

### Root cause / motivation
The previous cache can remain live while the user changes the preference, so live deletion is unsafe. This journal defers removal until the following process startup and uses the old marker identity to distinguish the originally selected removable volume from an unrelated directory now exposed at the same mount-point path.

### Status
**Initial journal writer/reader and descriptor-rooted deletion helper implemented.** Integration with cache-preference changes and startup is a separate following commit; this commit alone does not yet prove any journal is written or consumed by the app.

### Classification
**New deferred-cleanup subsystem + filesystem-safety API + persistent journal.**

### Pros
- Preserves multiple pending cleanup targets instead of overwriting one preference-like journal.
- Stores old custom-volume marker identity so an unmounted/replaced volume is not treated as the same target.
- Bounds and identity-checks journal-file reads.
- Deletes only the direct TDrive cache child using an opened base root and existing safe RemoveAll helper.
- Refuses cleanup if the target overlaps persistent application data.
- Leaves failed/mismatched targets journaled rather than falling back to an untrusted path.

### Cons / risks / edge cases
- The implementation shown has no retry-count/attempt metadata, despite the directive describing a five-attempt limit before giving up; later commits must be checked for this discrepancy.
- ScheduleCacheCleanup uses CreateTemp and os.Rename through the persistent config directory path, rather than a pinned persistent-root handle; the journal is private, but parent replacement/race behavior is not hardened here to the same degree as the cache deletion.
- CleanupPendingCacheLocations enumerates the persistent directory by absolute path. The journal is stored under durable app data rather than removable cache, but directory replacement and corrupt-entry handling deserve review.
- CurrentCacheCleanupTarget must correctly resolve profile-specific default cache roots and custom roots; later tests should cover default, custom and multi-profile cases.
- No tests are included in this commit and no tests were run during this documentation audit.

---

## 200 — 5122633a02ef392856f79dc22c3288032e05d219

**Message:** F5: consume pending cache cleanup before backend startup  
**Git author/date:** Deepesh J — 2026-12-08 08:41:46 UTC  
**File:** backend/datadir/cache_location.go.

### Code changes
- Imports slog.
- In LoadCustomCacheLocation, when no cache-location.json preference exists, calls CleanupPendingCacheLocations before returning to platform-default cache resolution.
- After a valid custom cache preference has been loaded and its marker/volume has been validated, also calls CleanupPendingCacheLocations.
- Logs any cleanup error as a warning and continues startup; old cleanup failures therefore do not prevent cache-backed services from initializing with the currently valid cache.
- The cleanup call is placed inside the preference-loading operation, which the application is expected to run before constructing cache-backed services.

### Root cause / motivation
Commit 199 created the journal API but did not yet invoke it. The cleanup must run during startup after the current cache preference is known, but before cache-backed services are constructed, so the old process's resources have been released and the active root can be excluded.

### Status
**Startup integration added to both default-cache and valid-custom-cache preference paths.** Cleanup errors remain warnings. Later commits must confirm all startup paths (GUI, CLI daemon and relevant tests) invoke LoadCustomCacheLocation in the required order.

### Classification
**Lifecycle integration / startup safety / warning-only cleanup.**

### Pros
- Consumes old-cache records when the app is using the platform default as well as a valid custom root.
- Validates the active custom volume before cleanup.
- Prevents previous-cache cleanup failure from blocking startup.

### Cons / risks / edge cases
- The invalid/unavailable custom-preference branches return before the post-validation cleanup call; pending records may not be consumed in that startup until the current cache preference is restored or removed. This may be intentional fail-closed behavior but should be checked against recovery semantics.
- Startup ordering depends on the GUI/daemon calling LoadCustomCacheLocation before any cache-backed service construction.
- Commit 199's missing retry counter remains an open question at this point.
- No tests are included in this commit and no tests were run during this documentation audit.

---

## Checkpoint after commit 200

- **Diffs reviewed:** 200 / 522.
- **Last audited SHA:** 5122633a02ef392856f79dc22c3288032e05d219.
- **Next source commit:** retrieve from compare page 10/11 boundary; commit 200 is the final entry on compare page 10.
- **F5 design:** reviewer chooses deferred previous-cache cleanup at next startup rather than live deletion during settings change. Commit 199 introduces a private per-target JSON journal under persistent data and descriptor-rooted deletion of only the prior TDrive child; commit 200 invokes cleanup when the current preference is absent or valid.
- **Open F5 concerns:** journal attempt count is not present in the initial target schema despite the directive's five-attempt limit; setting/reset integration still needs to schedule old roots; the missing-volume logout test must reset global datadir state; startup order must be verified for GUI and CLI daemon.
- **F4:** reviewer caught the duplicated TDrive path component in the first mount-writer change. The correction and path test are not in these commits yet.
- **CI:** run 258 overall cancelled. The agent log reports several jobs completed successfully, but browser E2E failed due the void-method mock and the correction came after the run. Broader packaging remained cancelled; later CI required.
- **No tests were run during this documentation audit.**
- **No claim of PR completion:** commits 201–522 remain unaudited.


---

## 201 — 0089442d1c1b9472e5b2357d70e84ae640572660

**Message:** F5: journal old cache roots when changing preference  
**Git author/date:** Deepesh J — 2026-12-08 08:42:04 UTC  
**File:** internal/app/cache_location.go.

### Code changes
Adds scheduleCacheCleanupBeforePreferenceChange and calls it before both SelectCacheLocation saves a new preference and UseDefaultCacheLocation removes the old one. It journals the cache root used by the current process, then checks the existing cache-location preference and journals a distinct prior custom root if the JSON is valid and within the 4 KiB size bound. The old custom root includes its volume marker identity. Malformed prior preference bytes do not block explicit user recovery after the current root has been scheduled.

### Root cause / motivation
Cache-backed services and mounted sessions retain the process's startup cache root until restart. Deleting that root from the live Settings callback could disrupt active writes. The selected design records the old current and persisted roots and deletes them in a later startup.

### Status
**Preference-change journaling connected to Change and Use default.** Actual deletion remains deferred to a later process.

### Classification
**Lifecycle integration / deferred cache cleanup.**

### Pros
- Schedules cleanup before changing or deleting the stored preference.
- Preserves distinct old custom roots across multiple preference changes.
- Uses the prior marker identity to guard removable-volume cleanup.

### Cons / risks / edge cases
- The prior preference is read with Lstat then os.ReadFile, not through a pinned config-directory root.
- A malformed prior preference is skipped after scheduling the current process root; the unknown former target cannot be recovered from malformed bytes.
- Retry metadata has not yet been added to the initial journal implementation.
- No tests are included in this commit.

---

## 202 — 15995739cb0543086183f72b68ac6069d49bff9e

**Message:** F5: clean mount staging and previous caches on full logout  
**Git author/date:** Deepesh J — 2026-12-08 08:42:29 UTC  
**File:** backend/auth/logout.go.

### Code changes
Adds best-effort full-logout cleanup for the current mount-staging subtree and pending previous cache roots. Both use the existing cleanup wrapper, which logs failures without blocking persistent account/session cleanup.

### Root cause / motivation
The earlier F5 logout change did not include mount-write staging and did not yet consume the deferred previous-cache journal.

### Status
**Full logout now attempts current mount-staging cleanup and previous-root cleanup.** A later commit distinguishes ordinary startup from logout so staging is not deleted before durable mount-write recovery.

### Classification
**Logout integration / cache lifecycle cleanup.**

### Pros
- Includes the new mount-staging directory in disposable cache cleanup.
- Attempts pending previous-root cleanup.
- Does not let cache failures block account/session deletion.

### Cons / risks / edge cases
- This initial call to CleanupPendingCacheLocations does not yet distinguish startup recovery from post-logout cleanup. Commit 207 introduces a separate post-logout mode.
- Unavailable volumes can leave old data behind by design.
- No tests are included in this commit.

---

## 203 — c77e640ccdb2c75c30f19be009509d3467f06fd6

**Message:** F5: test deferred previous-cache cleanup safety [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:43:02 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Adds tests for removal of a distinct previous custom cache while preserving the active cache, retaining a cleanup record when the previous volume marker is replaced, cleaning successfully after the original marker returns, and consuming a record for the active root without deleting it.

### Root cause / motivation
The deferred-cleanup implementation needs to demonstrate that it only removes an inactive root with the original marker identity, and that active cache contents remain untouched.

### Status
**Core safety scenarios added, but the first test helper contains a malformed marker fixture.** It writes the two-character backslash+n sequence rather than an actual newline in the marker. Commit 208 corrects the fixture.

### Classification
**Regression tests / cleanup safety contract.**

### Pros
- Covers previous-root deletion and active-root exclusion.
- Exercises marker mismatch followed by marker restoration.
- Records the intent to preserve the active cache.

### Cons / risks / edge cases
- The marker helper's incorrect newline spelling can invalidate all custom-volume scenarios before the intended assertions.
- [skip ci] means this commit has no workflow result.
- Tests were not run during this documentation audit.

---

## 204 — 204444d6e89ffd886765e1852d0947de9d49f54a

**Message:** docs: record CI 259 job results and budget correction [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:45:03 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends job-level evidence for CI run 259 (workflow 48020788646, head 3689da56). The overall workflow conclusion is cancelled. Android, browser contracts, Windows Wails, generated bindings, static/vulnerability analysis, frontend tests/build, WebKit contracts and targeted race detector are reported successful. iOS and macOS/Linux packaging plus Windows Store packaging were cancelled. Linux completed native cache/auth/media, biometric, daemon/mount/folder-download tests, vet, CLI and Linux app build before AppImage packaging was cancelled; Windows completed native tests, CLI, Wails app, package identity and installer checks.

It also corrects commit 3689da56's classification to F2a-3 (Wails mock void-method response fix), not the true deferred F8 review item. The agent log discloses extra runs 260–263 after the CI budget was exceeded; 260–262 were cancelled and 263 was queued/initializing when checked. No manual dispatch or rerun was reported.

### Root cause / motivation
The reviewer required exact CI evidence and a correction of the earlier run-status ambiguity.

### Status
**Agent-log CI evidence appended.** Run 259 is not an overall green workflow, despite several completed jobs passing.

### Classification
**CI evidence / process correction.**

### Pros
- Separates completed job results from overall workflow status.
- Records platform jobs that did not finish.
- Corrects F2a-3 versus F8 classification.
- Discloses the extra workflows created after the budget was exceeded.

### Cons / risks / edge cases
- Job-level successes cannot be described as a full green workflow.
- The CI budget overrun is recorded by the agent itself.
- This audit did not independently execute or rerun CI.

---

## 205 — 02757a731c47fd2b316b0d61f372a8ff047d9a6e

**Message:** F4-1: fix mount cache staging path [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:56:25 UTC  
**Files:** backend/mountadapter/constructor.go, backend/mountcontroller/writer.go, backend/mountcontroller/writer_adapter_test.go, backend/mountwrite/staging.go, backend/mountwrite/staging_test.go.

### Code changes
- Corrects writerStagingRoot to join the final datadir.CacheDir result directly with mount-staging/<driveID>; removes the duplicated TDrive component.
- Preserves the pre-custom-cache location as a read/remove-only legacy root: os.UserCacheDir()/TDrive/mount-staging/<driveID>. Desktop platforms pass this root into DiskStagingStore; Android/iOS do not.
- Extends DiskStagingConfig with LegacyRoots. At construction, DiskStagingStore inventories regular files in accepted legacy roots and accounts their byte sizes against UsedBytes and aggregate quota.
- Open accepts a staged object's path only if it is the active expected path or an exact known legacy-root path. Legacy files are opened through os.OpenRoot after checking root identity, regular-file type and SameFile identity. Existing size and SHA-256 checks still apply.
- Remove and RemoveOperation can remove validated legacy staged objects relative to the opened legacy root. New writes always use the active root, never a legacy root.
- Adds tests for recovering/removing a legacy staged file, rejecting a symlinked legacy staged file, deriving the corrected staging path and retaining the previous default path for compatibility.

### Root cause / motivation
F4-1 found that datadir.CacheDir already returns the TDrive cache directory, so adding another TDrive created the wrong path. Simply correcting the write path would strand pending SQLite mount-write journal records whose StagedObject.Path still points to the former OS cache staging directory.

### Status
**New mount staging uses the selected cache root and the old root remains read/remove-only for pending persisted work.** Tests are added but were not run in this documentation audit.

### Classification
**Path fix + backward-compatibility migration + rooted recovery + regression tests.**

### Pros
- Fixes the duplicate path component.
- Keeps pending pre-upgrade mount-write operations recoverable.
- Restricts legacy access to known roots and regular files.
- Includes legacy bytes in staging quota accounting.
- Prevents new writes from continuing to use the old OS-cache location.

### Cons / risks / edge cases
- Legacy-root inventory is a startup snapshot; changes by external processes can make the recorded legacy byte count stale.
- Path ownership, root pinning and hash/size validation remain critical because persisted paths cross an upgrade boundary.
- No tests were run during this documentation audit.

---

## 206 — cb3fcb8b1063e6eeb1063fc484bdfa6617ac6552

**Message:** F5-T: isolate unavailable-cache logout test [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 08:57:38 UTC  
**Files:** .review/AGENT-LOG.md, backend/auth/logout_test.go, backend/mountcontroller/writer_adapter_test.go.

### Code changes
- Adds t.Cleanup to the unavailable-volume logout test to reset the global datadir base and cache overrides after asserting the missing custom cache remains configured during logout.
- Changes the F4 writer path test to set an actual datadir cache override, resolve it with datadir.CacheDir, and compare writerStagingRoot against the real result plus mount-staging/42.
- Registers cleanup for the global datadir overrides in the writer test as well.
- Appends agent-log evidence that the SQLite mount-write journal persists absolute StagedObject.Path values, and recovery opens/removes them through DiskStagingStore. Therefore the old OS-cache root must remain read/remove-only for already persisted mount writes.

### Root cause / motivation
The F5 missing-volume test intentionally poisons a package-global cache override and leaked it into later tests. The previous F4 path test did not verify the real datadir.CacheDir contract.

### Status
**Test global-state cleanup and F4 path test setup corrected.** No production behavior changes.

### Classification
**Test isolation / test-fixture correction / agent-log evidence.**

### Pros
- Prevents the removed-volume override from leaking into later auth tests.
- Tests the mount root using the real cache resolver.
- Documents why compatibility access to the old staging location is required.

### Cons / risks / edge cases
- The cleanup resets to empty overrides rather than snapshotting any preexisting test state; package tests must remain isolated from parallel mutation of datadir globals.
- No Go tests were run during this documentation audit.

---

## 207 — c31caec08ab67ec2aeae037cd5675145a5db9724

**Message:** F5-2: append retryable previous-cache cleanup [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:00:52 UTC  
**Files:** backend/auth/logout.go, backend/datadir/cache_cleanup.go, internal/app/cache_location.go.

### Code changes

**Journal schema and bounded retries**
- Replaces one-file-per-target journals with a single pending-cache-cleanup.json array.
- Records each old root's base, optional marker, UTC timestamp and attempt count.
- Sets a 64 KiB maximum journal size and a five-attempt limit.
- Appends preference changes to the journal instead of overwriting earlier targets.
- On cleanup failure, increments Attempts and keeps the record for a later startup until the fifth failed attempt; at that point it logs an abandonment error and drops the record.
- Validates timestamp and attempt metadata when reading records; rejects empty/invalid bases, missing required markers and out-of-range attempt counts.

**Safe startup versus logout cleanup**
- Keeps CleanupPendingCacheLocations in a preserve-mount-staging mode for startup.
- Adds CleanupPendingCacheLocationsAfterLogout, which permits removal after full logout has removed the durable mount-write journal.
- Changes full logout to call the latter helper.

**Pending mount-write protection**
- Before deleting a previous TDrive cache root during startup, checks the direct mount-staging child through opened directory handles.
- If any drive staging entry/file remains, cleanup returns a pending-staging error, increments the retry count and retains the cache tree for the next startup.
- If mount staging is absent or empty, removal proceeds through the pinned old cache base, checks base identity and marker, verifies no overlap with persistent app data, and removes only the direct TDrive child.
- Adds a separate helper to enumerate mount-staging drive directories under the opened cache root and reject unsafe/non-directory entries.

**Preference integration**
- Simplifies CacheCleanupTarget to Base, Marker and MarkerRequired; derives Base/TDrive internally instead of serializing a separate Directory path.
- Tightens old-root identity checks and the persistent-data overlap check.
- Changes the preference-change scheduling helper to pass the simplified target.

### Root cause / motivation
The first journal has no retry attempts and could delete a previous cache while the durable mount-write journal still referenced staging files under that root. The new behavior makes cleanup retryable and waits for recovery ownership to end before deleting the old cache.

### Status
**Retryable journal and pending-staging protection implemented.** Commit 208 supplies the first-use creation fix and regression coverage.

### Classification
**Deferred-cleanup subsystem hardening / recovery lifecycle integration.**

### Pros
- Supports multiple pending roots in one bounded file.
- Limits retries and logs when cleanup is abandoned.
- Prevents old cache deletion while mount-write recovery still needs its staged files.
- Separates startup cleanup from post-logout cleanup.
- Continues to require marker identity and direct-child deletion.

### Cons / risks / edge cases
- The writer still creates/renames the persistent journal using path-based os.CreateTemp/os.Rename rather than a pinned config-directory root.
- The first version of ScheduleCacheCleanup errors when the journal does not exist; commit 208 fixes this.
- After five failed attempts the record is dropped, but stale cache data can remain without automatic future cleanup.
- The mount-staging check must remain synchronized with all legacy roots and mount-write recovery semantics.

---

## 208 — f2df4839a224d193517497023a91c63881fcaadd

**Message:** F5-2: test retryable previous-cache cleanup  
**Git author/date:** Deepesh J — 2026-12-08 09:03:07 UTC  
**Files:** .review/AGENT-LOG.md, backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Fixes first journal creation: ScheduleCacheCleanup now treats a missing pending-cache-cleanup.json as an empty record list rather than returning os.ErrNotExist.
- Adds/extends tests for successful removal of a prior custom root, active-root exclusion, and removal of the completed journal.
- Adds tests that preserve the journal and old cache when the marker mismatches or the old volume is unavailable, then clean when the original marker returns.
- Adds a test proving a symlinked TDrive child is not recursively deleted and the journal remains.
- Adds a test proving pending mount-staging data prevents deletion until it has been drained.
- Adds a test that appends multiple cleanup targets to one journal and checks attempts persist across repeated failures; the record is dropped at the configured fifth attempt.
- Corrects the marker-test helper from literal backslash+n to an actual newline, repairing the invalid marker fixture in commit 203.
- Appends agent-log notes listing the new test coverage and retaining the distinction between implemented and not locally executed.

### Root cause / motivation
The retry-journal implementation needed coverage for first use, append behavior, old/active root handling, marker mismatch, symlink safety, unavailable volumes, mount-staging retention and retry exhaustion. The tests expose and correct the initial no-journal error and malformed marker helper.

### Status
**First-use journal append and the key deferred-cleanup safety cases are covered in tests.** The marker fixture now matches the production marker format. The tests were not run during this documentation audit.

### Classification
**Regression-test expansion + journal initialization bug fix + test-fixture correction.**

### Pros
- Covers successful prior-root cleanup, active-root retention, marker mismatch/remount retry and unavailable-volume retry.
- Verifies symlinked TDrive child data is preserved.
- Verifies cleanup waits for mount-write staging to be drained.
- Verifies records append together and attempts are bounded.
- Fixes the first-schedule no-journal path.

### Cons / risks / edge cases
- After five failed cleanup attempts, the record is removed even if old cache contents remain. The error is logged, but no longer automatically retried.
- The pending-staging test models completed recovery by deleting the staged file rather than exercising the entire mount-controller recovery lifecycle.
- The test suite was not run during this documentation audit.
- The persistent journal remains written with path-based operations; descriptor-rooted journal persistence would be a separate hardening task.

---

## Checkpoint after commit 208

- **Diffs reviewed:** 208 / 522.
- **Last audited SHA:** f2df4839a224d193517497023a91c63881fcaadd.
- **Next source commit:** retrieve from compare page 11 after commit 208.
- **F5 deferred cleanup:** preference changes now journal current and previous roots; startup cleanup skips the active root and waits for mount-write recovery; full logout has a post-recovery cleanup mode. The journal is append-only, bounded to 64 KiB and retries cleanup failures up to five times.
- **F4-1:** new mount writes use datadir.CacheDir/mount-staging/<driveID>, and persisted old paths remain read/remove-only through a verified legacy root so SQLite recovery records continue to work after upgrade.
- **F5 tests:** global datadir state is restored with t.Cleanup. The new journal tests cover active, previous, unavailable, marker-mismatch, symlinked child, pending mount staging and retry exhaustion. The initial marker helper and first-journal creation bugs were corrected in commit 208.
- **CI:** run 259 overall cancelled despite multiple successful jobs. Extra runs 260–263 were recorded after CI-budget violations; later job conclusions need independent review before final PR sign-off.
- **Remaining risks:** journal persistence still uses path-based config-directory operations; abandoning after five failed attempts can leave old data without further retries; the legacy mount-staging inventory and recovery path need broader end-to-end verification.
- **No tests were run during this documentation audit.** Do not report source tests as passed unless supported by the recorded specific CI job.
- **No claim of PR completion:** commits 209–522 remain unaudited.


---

## 209 — 315e60287a94c221bf131f8ada25286a1921985b

**Message:** docs: record CI run 263 job results [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:04:53 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends CI run 263 evidence for workflow 48022162727 on head 15995739:
- Overall conclusion: failure.
- Failed jobs: Android build, Tests/frontend build, Linux Wails build, targeted race detector, static/vulnerability analysis and Windows Wails build.
- Browser frontend contracts and generated bindings succeeded.
- WebKit, iOS and macOS jobs were cancelled; Windows Store was skipped.
- The shared Go compile error was undefined runtime in backend/datadir/cache_cleanup.go at line 279, affecting Android, test, Linux, race, static-analysis and Windows jobs.
- Android also reported a separate NDK header issue, missing android/log.h.
- The log says a subsequent source replacement (commit 210) fixes the Go type/import issue and distinguishes the Android NDK environment problem for run 264.

### Root cause / motivation
The cleanup journal was in active development and the initial code did not compile on several targets. This entry records the failure evidence instead of treating the workflow as a test pass.

### Status
**Run 263 recorded as failed.** The compile defect is addressed in the following commit; the Android NDK header error remains a separate platform/environment issue to re-evaluate.

### Classification
**CI failure evidence / source-agent log.**

### Pros
- Names the compile error and affected jobs.
- Separates the Android NDK header issue from the common Go compile defect.
- Records the relevant run URL and source head.

### Cons / risks / edge cases
- The source log reports job conclusions but the audit did not execute or independently replay the builds.
- The Go error must be rechecked in the corrected commit and subsequent CI.
- No tests were run during this documentation audit.

---

## 210 — 05f06160e1593adbf0fce694cb6eb87ab67733fd

**Message:** F5-2: pin previous cache root during staging scan [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:05:59 UTC  
**File:** backend/datadir/cache_cleanup.go.

### Code changes
- Changes previous-cache mount-staging inspection so the nested TDrive cache root is itself opened with os.OpenRoot using its path beneath the configured previous base.
- Stats the opened child root and compares its identity with the child metadata already obtained through the pinned base root.
- Calls hasPendingMountStaging with the correctly typed *os.Root rather than *os.File.
- Checks and returns the nested root Close error instead of discarding it.

### Root cause / motivation
CI run 263 reported a compile error because the first retryable cleanup implementation passed a *os.File to hasPendingMountStaging, which expects *os.Root. This commit corrects the type and also pins the nested TDrive cache child for the staging scan.

### Status
**Compile/type error corrected and previous-cache staging scan remains rooted.** The commit has [skip ci] and does not itself provide a new CI result; the later run 264 still targets the earlier head.

### Classification
**Build fix + descriptor-rooted cleanup scan.**

### Pros
- Supplies the expected root type to the staging inventory helper.
- Verifies the nested cache root is the same directory object seen under the pinned base.
- Checks the nested root close result.

### Cons / risks / edge cases
- The root path is opened by a separate absolute cacheRootPath before its identity is compared with the child under the parent root. The SameFile check is what binds it back to the selected base.
- No tests were run during this documentation audit.

---

## 211 — 2035a8d319f04f0e2eae27db5d5ebd7eba204c96

**Message:** F5-2: resolve profile-specific default cache root [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:08:22 UTC  
**Files:** .review/AGENT-LOG.md, backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Changes CurrentCacheCleanupTarget for the default cache case to call cacheDirectoryPath("") and derive the base from the actual resolved TDrive cache directory, rather than assuming os.UserCacheDir().
- This uses the same profile-aware resolver as CacheDir/OpenCacheFile, including Windows nonstandard APPDATA profiles whose cache directory may be LOCALAPPDATA/TDrive-profile-<id>.
- Adds TestCurrentCacheCleanupTargetUsesResolvedDefaultCacheBase with nonstandard Windows APPDATA/LOCALAPPDATA values and checks that the recorded base is the parent of the resolved default cache directory.
- Documents the test and resolver correction in the agent log.

### Root cause / motivation
Windows' nonstandard profile resolver can return a profile-specific TDrive cache sibling. Assuming os.UserCacheDir()/TDrive when journaling the default cache would use the wrong directory and fail to track the actual process cache root.

### Status
**The default cleanup target now derives its base from the same profile-aware cache resolver used by normal cache operations.** The commit improves scheduling identity, but the cleanup implementation still reconstructs the leaf as Base/TDrive; reviewer commit 216 identifies this remaining cross-profile deletion defect.

### Classification
**Default cache resolution fix + regression test.**

### Pros
- Keeps cleanup target discovery aligned with the active default cache path.
- Adds a nonstandard APPDATA/LOCALAPPDATA regression fixture.
- Covers profile-specific default cache roots.

### Cons / risks / edge cases
- The target schema still stores only Base and assumes the child name TDrive. For a TDrive-profile-<id> leaf, using the parent as Base is insufficient to identify the exact old directory for deletion.
- This gap is not resolved by the added test, which only checks target base resolution, not cleanup deleting the exact profile-specific leaf.
- No tests were run during this documentation audit.

---

## 212 — 31f41baf178336238a30482a7c448f8c64655b50

**Message:** F5-2: deduplicate pending cache cleanup targets [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:10:23 UTC  
**File:** backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Changes ScheduleCacheCleanup to scan pending records before appending.
- If an existing record has the same normalized base path and marker, returns without adding another record.
- Preserves the original timestamp and attempt count so repeated preference changes do not consume several retry attempts in one startup.
- Adds TestScheduleCacheCleanupDoesNotDuplicateSameBaseAndMarker. It schedules the same target twice and verifies there is still one record and the original Timestamp/Attempts are unchanged.

### Root cause / motivation
The new preference-change helper can schedule the same current and previously persisted root, or a user can change/reselect the same cache repeatedly. Duplicate journal entries would make one unavailable root consume multiple attempts during a single cleanup pass.

### Status
**Duplicate base+marker journal entries are suppressed.** No new storage behavior beyond journal normalization and append control.

### Classification
**Journal correctness fix + regression test.**

### Pros
- Prevents duplicate records for the same cache base and marker.
- Preserves the original retry metadata instead of resetting the cleanup budget.

### Cons / risks / edge cases
- Deduplication is keyed on base path and marker, not a separately persisted exact cache-directory leaf; that limitation becomes important for profile-specific default roots.
- No tests were run during this documentation audit.

---

## 213 — bac5ac578432bd14b4ce3fa2c1bf7ec0c2dc23cd

**Message:** F5-2: reject relative cleanup journal bases  
**Git author/date:** Deepesh J — 2026-12-08 09:11:18 UTC  
**Files:** .review/AGENT-LOG.md, backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Changes normalizeCacheCleanupTarget to reject a Base that is not an absolute path.
- Adds TestScheduleCacheCleanupRejectsRelativeBase. It configures a persistent data directory, attempts to schedule a relative base, requires an error, and verifies no journal file was written.
- Records the path-stability rationale in the agent log: GUI and CLI daemon processes may have different working directories, so a relative cleanup path could refer to different directories at cleanup time.

### Root cause / motivation
Cleanup journals persist across process restarts and may be consumed by either GUI or CLI daemon. A relative Base would be interpreted against a potentially different current working directory and could cause deletion of an unintended directory.

### Status
**Relative cleanup bases are rejected before journal creation.**

### Classification
**Journal path-validation hardening + regression test.**

### Pros
- Ensures journal entries remain tied to an absolute filesystem location.
- Prevents working-directory changes from broadening or redirecting a cleanup target.
- Tests that invalid requests do not create journal state.

### Cons / risks / edge cases
- Absolute paths still need identity, marker and overlap checks; absoluteness alone does not establish that a directory is safe.
- No tests were run during this documentation audit.

---

## 214 — 94d2b12c87cc96a5c80c84c2bd6ede9a36e92314

**Message:** docs: record CI run 264 outcomes and corrections [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:12:08 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Records CI run 264 (workflow 48025463126) on the earlier head f2df4839:
- Overall conclusion: cancelled after a later PR run.
- Failed jobs: Android, Tests/frontend, Linux Wails, targeted race detector, static/vulnerability analysis and Windows Wails.
- Generated bindings and browser frontend contracts passed; other platform jobs were cancelled.
- The common Go compile error was a type mismatch: cacheRoot was *os.File but hasPendingMountStaging expected *os.Root.
- Records commit 210 as the fix: open the nested previous TDrive cache root with os.OpenRoot, compare its identity with the entry under the pinned parent, and pass the *os.Root to the scan.
- Records commit 211's profile-specific default-cache resolver fix, commit 212's journal deduplication and commit 213's absolute-base validation.
- Records run 265 on the corrected head as queued at that time.

### Root cause / motivation
The agent updates the status after the type-mismatch correction and adjacent journal hardening, distinguishing old-head CI failures from code added after that run.

### Status
**Run 264 recorded as cancelled overall with compile failures on its tested head.** The compile mismatch is fixed after that head. This log does not claim that run 264 tested the correction.

### Classification
**CI evidence / correction log.**

### Pros
- Connects the exact compile error to the fix commit.
- Preserves the fact that run 264 predates the correction.
- Records the additional profile-resolution/dedup/path-validation follow-ups.

### Cons / risks / edge cases
- Job-level status is agent-reported; this audit did not replay CI.
- Run 264 is not a green workflow.
- No tests were run during this documentation audit.

---

## 215 — f1bfb3fea79f3b214149d09011373b74df4e129a

**Message:** docs: record Phase A completion and CI run 265 [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:28:19 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
Appends CI run 265 evidence for workflow 48026848383 on head bac5ac57:
- Run duration recorded as 09:11:26–09:26:31 UTC.
- Overall conclusion: failure because platform jobs were cancelled; no job execution failure was reported.
- Successful jobs: generated bindings, Windows Wails, Android, targeted race, browser contracts, static/vulnerability analysis, frontend tests/build, Linux Wails.
- WebKit, iOS and macOS Wails jobs were cancelled; Windows Store was skipped.
- Records Phase A as DONE in the agent log and lists the four-code-commit batch: F4-1, F5 test isolation, F5-2 journal implementation and F5-2 tests.
- Describes the F4 legacy staging recovery model and the expected startup order for F5-2 cleanup relative to GUI/CLI cache preference loading and cache-backed services.
- Says Phase B/C must not start until the reviewer provides a new directive.

### Root cause / motivation
This is the source agent's completion/evidence note after the corrected journal code and tests were pushed through CI run 265.

### Status
**Agent records Phase A complete; CI job-level test/build checks succeeded, but overall workflow conclusion is failure/cancelled due to platform jobs.** The reviewer subsequently disputes Phase A verification because of the cross-profile deletion flaw in commit 216.

### Classification
**Phase completion / CI evidence / design explanation.**

### Pros
- Records successful generated binding, frontend, browser, targeted race, Android, Windows and Linux job results.
- Explains why the old mount-staging root remains read/remove-only.
- Documents startup-before-cache-service ordering and retry behavior.
- Keeps the localization phase on hold pending reviewer approval.

### Cons / risks / edge cases
- The commit's “Phase A DONE” is an agent status claim, not reviewer verification; commit 216 later says Phase A is not verified.
- Three platform jobs were cancelled, leaving macOS/iOS/WebKit-related checks incomplete at this run.
- The precise old-root deletion path remains defective for nonstandard Windows profiles until F5-2a.
- No tests were run during this documentation audit.

---

## 216 — d22ba2e05fb323db74a1d7b6fed503776c641ef6

**Message:** review: directive 09:45, Phase A not yet verified (F5-2a cross-profile delete) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:35:57 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
Supersedes the prior Phase A directive and records that Phase A is not reviewer-verified. It identifies F5-2a as a blocker:
- CurrentCacheCleanupTarget records the parent of cacheDirectoryPath("") as Base.
- removePendingCacheTree reconstructs the deletion target as Base/TDrive.
- On Windows with nonstandard APPDATA, the actual cache can be LOCALAPPDATA/TDrive-profile-<id>; cleanup would instead delete LOCALAPPDATA/TDrive, risking another profile's cache while leaving the intended profile cache untouched.
- Requires journaling the exact cache directory or parent+leaf name and deleting exactly that leaf while preserving all existing absolute-path, os.Root, marker, data-overlap and mount-staging checks.
- Requires a Windows fixture with both the conventional TDrive and TDrive-profile-<id> directories, proving cleanup deletes the profile-specific directory and leaves the conventional TDrive directory intact.

It also:
- Adds F5-2b: quarantine malformed journals as pending-cache-cleanup.json.bad-<UTC>, keep at most one, log and continue rather than letting one bad record block cleanup forever.
- Adds F5-2c: serialize read-modify-write journal updates or document why GUI/CLI cannot race.
- Revokes the early-CI-trigger option after further heartbeat gaps; CI must now occur only on the fourth code commit in a batch.
- Records reviewer-run follow-up of cancelled run 265 jobs, to be logged by the agent.
- Explicitly says Phase B/C remain paused and the deferred F8/F9/T6 items remain out of scope.

### Root cause / motivation
The profile-aware default cache path was introduced earlier, but the cleanup journal still derived the deletion child as a fixed TDrive directory. This is a destructive cross-profile bug: cleanup can delete a different profile's conventional cache. The reviewer also requires robust malformed-journal handling and concurrency protection before accepting the lifecycle implementation.

### Status
**Phase A not verified. F5-2a is a blocker; F5-2b and F5-2c are assigned follow-ups.** This directive supersedes the agent's Phase A DONE note in commit 215.

### Classification
**Reviewer finding / cross-profile data-loss risk / work-order update.**

### Pros
- Identifies a concrete destructive cross-profile target mismatch.
- Requires an exact-leaf regression test with both Windows cache directories present.
- Adds malformed-journal quarantine and journal concurrency to the acceptance scope.
- Revokes early CI and restores a strict four-code-commit checkpoint.

### Cons / risks / edge cases
- The issue is not only a stale-cache cleanup bug; it can delete another active profile's cache.
- Quarantine itself must be done without following a symlink or overwriting multiple prior corrupt journals; the reviewer limits it to at most one bad file.
- Journal locking must work across GUI and CLI daemon processes, not only goroutines in one process.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 216

- **Diffs reviewed:** 216 / 522.
- **Last audited SHA:** d22ba2e05fb323db74a1d7b6fed503776c641ef6.
- **Next source commit:** retrieve from compare page 11; commit 216 is the 16th entry on that page.
- **CI:** run 265 had eight successful jobs (generated bindings, Windows, Android, targeted race, browser, static/vulnerability, frontend tests/build, Linux Wails) but an overall failure/cancelled conclusion because WebKit, iOS and macOS Wails were cancelled. The reviewer says they re-ran those cancelled jobs separately; source results must be checked in subsequent log entries. Do not call run 265 a fully green workflow.
- **F5-2a blocker:** old-cache cleanup must store and remove the exact leaf directory returned by profile-aware cacheDirectoryPath. Reconstructing Base/TDrive can delete a different Windows profile's cache.
- **F5-2b:** invalid cleanup journals should be quarantined without blocking the entire cleanup queue.
- **F5-2c:** journal read-modify-write needs serialization across GUI and CLI daemon or a justified no-concurrency proof.
- **Phase A:** agent marked it done in #215, but the reviewer explicitly overrides that claim and says Phase A is not verified until F5-2a/b/c are resolved and CI coverage completes.
- **No tests were run during this documentation audit.** Commits 217–522 remain unaudited.


---

## 217 — b87c57c0ac89c3e250e4b9a13fe40453e5555533

**Message:** review: check 09:45 UTC, batch 19de26ce..f1bfb3fe [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:36:16 UTC  
**File:** .review/REVIEW.md.

### Code changes
Records a reviewer check of the recent F5/F4/CI batch:
- F4-1 is marked FIXED: new staging uses CacheDir/mount-staging/<id>, while the old os.UserCacheDir/TDrive staging root remains pinned, regular-file-only and read/remove-only to support persisted SQLite mount-write records.
- F5 test cleanup (t.Cleanup restoring datadir globals) is marked FIXED.
- F5-2 is marked with blocker F5-2a: previous default-cache cleanup stores only a base and reconstructs Base/TDrive. On Windows, nonstandard APPDATA profiles use LOCALAPPDATA/TDrive-profile-<id>; the cleanup therefore risks deleting the conventional TDrive cache belonging to another profile and leaves the intended profile directory behind.
- Adds F5-2b: one invalid journal entry currently prevents all cleanup; quarantine the invalid file and continue.
- Adds F5-2c: journal read-modify-write has no serialization even though GUI and CLI are separate clients.
- Records CI 265 as PARTIAL: eight job groups passed; macOS Wails, iOS and WebKit were cancelled. The reviewer says they re-ran those cancelled jobs separately.
- Records two further heartbeat gaps and the four-code-commit CI budget being exceeded; revokes early-CI permission. Phase A remains not verified.

### Root cause / motivation
The initial deferred cleanup design handled user-selected custom roots but did not preserve the exact leaf for profile-scoped default caches. The reviewer also identifies resilience and concurrency gaps in the shared persistent journal.

### Status
**F4-1 and F5 test isolation marked fixed; F5-2a is a blocker; F5-2b/c are assigned.** Phase A is explicitly not verified.

### Classification
**Reviewer verification / cross-profile data-loss finding / journal reliability findings.**

### Pros
- Separates implemented work from unresolved correctness and process issues.
- Identifies a concrete cross-profile destructive path mismatch.
- Requires malformed-journal handling and concurrent append safety before accepting the journal.
- Does not treat cancelled CI jobs as passed.

### Cons / risks / edge cases
- F5-2a can delete another active profile's conventional cache directory, so it is a data-isolation issue rather than just stale-cache cleanup failure.
- The GUI/CLI concurrency claim must be backed by actual mutual-exclusion guarantees, not just a process-local mutex.
- Repeated heartbeat gaps and the CI budget violations are recorded as process findings.
- No tests were run during this documentation audit.

---

## 218 — ec2324c5a3da7e146bc82f6c19a2f6faa55dbd32

**Message:** F5-2a: remove the exact previous cache directory  
**Git author/date:** Deepesh J — 2026-12-08 09:47:14 UTC  
**Files:** backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go, internal/app/cache_location.go.

### Code changes

**Persist exact cache leaf**
- Adds Directory to CacheCleanupTarget and pending journal records. The target now stores Base plus the exact child directory name, rather than assuming the child is always TDrive.
- CurrentCacheCleanupTarget records Directory=appDir for custom and explicit cache roots, and for platform defaults records the actual leaf returned by cacheDirectoryPath, including a Windows TDrive-profile-<id> directory.
- normalizeCacheCleanupTarget validates the leaf through validCacheCleanupDirectory. It accepts only the conventional appDir or the TDrive-profile- prefix followed by exactly 32 lowercase hexadecimal characters.
- All active-root comparison, pending mount-staging inspection and final RemoveAll calls now use the stored Directory leaf.
- sameCacheCleanupDirectory compares Base+Directory pairs rather than only parent bases.
- Preference-change scheduling of a previous custom cache supplies Directory=appDir.

**Windows regression test**
- Adds TestCleanupPendingCacheLocationsRemovesOnlyNonstandardWindowsProfileCache.
- Creates distinct APPDATA and LOCALAPPDATA roots, resolves a nonstandard profile cache leaf, creates both that profile-specific cache and the conventional TDrive cache under the same LOCALAPPDATA parent, schedules cleanup of the profile-specific one, switches to a new active custom cache and runs cleanup.
- Requires the intended TDrive-profile-<id> directory to be removed and the conventional TDrive/keep.bin content to remain unchanged.

### Root cause / motivation
The reviewer found that saving only Base and reconstructing Base/TDrive could target another user's/profile's conventional cache on Windows, because profile-aware defaults may use a different leaf name. The journal must preserve the exact cache child rather than infer it.

### Status
**F5-2a addressed in the data model and cleanup path.** Cleanup now removes the exact saved leaf and a Windows regression test protects the conventional sibling. The code still depends on the validator accepting only the intended known leaf patterns.

### Classification
**Cross-profile data-isolation fix + journal schema migration + regression test.**

### Pros
- Fixes the destructive Base/TDrive reconstruction for nonstandard Windows profiles.
- Makes the active-root comparison exact at the directory level.
- Constrains the journal leaf to the known TDrive and profile-specific naming schemes.
- Tests the important coexistence case with both profile-specific and conventional cache directories.

### Cons / risks / edge cases
- The journal schema changes: existing records written without Directory now fail normalization and will be handled by the invalid-journal path introduced in commit 219, so upgrade ordering matters.
- The profile suffix validation is tied to the current 32-character lowercase-hex hash format; any future profile ID format change must update this validator and tests.
- No tests were run during this documentation audit.

---

## 219 — 8decd1f00a7681990a1af071f11463c271c31053

**Message:** F5-2b: quarantine invalid cache cleanup journals  
**Git author/date:** Deepesh J — 2026-12-08 09:49:02 UTC  
**Files:** backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Adds errInvalidPendingCacheCleanup to distinguish malformed/untrusted journal content from ordinary I/O failures.
- Classifies non-regular, empty, oversized, malformed-JSON, non-array, invalid-path/leaf, missing retry metadata and invalid timestamp/attempt records as invalid journals.
- In both ScheduleCacheCleanup and startup cleanup, treats an invalid journal as a recoverable state: attempts to quarantine it, then starts a new empty journal or continues startup rather than blocking every pending cleanup forever.
- Adds quarantineInvalidPendingCacheCleanup:
  - lists the persistent data directory;
  - removes any older pending-cache-cleanup.json.bad-* entries, retaining at most one;
  - renames the current invalid journal to a timestamped .bad-<UTC> path;
  - logs the original and quarantine path.
- Adds tests for malformed JSON and a structurally invalid record. The test requires startup cleanup to continue, the active journal name to disappear, exactly one quarantine file to remain, and the original invalid bytes to be preserved there.

### Root cause / motivation
Before this commit, a single malformed record caused readPendingCacheCleanup to fail the entire journal and block all later cleanup targets on every startup. The reviewer requires preserving the bad evidence while allowing new/valid cleanup records to progress.

### Status
**Malformed-journal quarantine and continue behavior implemented with tests.** Invalid journals no longer permanently block startup cleanup if quarantine succeeds.

### Classification
**Journal resilience fix + quarantine mechanism + regression tests.**

### Pros
- Distinguishes invalid serialized data from ordinary filesystem I/O failures.
- Preserves malformed journal bytes for diagnosis.
- Limits quarantine accumulation to one older .bad file.
- Allows startup to continue when the cleanup queue itself is malformed.
- Tests malformed JSON and semantically invalid records.

### Cons / risks / edge cases
- Quarantine uses path-based ReadDir/Remove/Rename in the persistent data directory rather than a pinned root; a concurrent replacement between validation and rename is not eliminated by this patch.
- Removing prior .bad entries with os.Remove safely unlinks symlinks rather than following them, but a non-empty directory at the quarantine name causes quarantine to fail and the invalid journal remains active.
- An invalid record causes the entire journal to be quarantined, not only the one record; valid entries alongside a corrupt entry are therefore preserved only in the quarantined bytes and are not processed.
- No tests were run during this documentation audit.

---

## 220 — 924c229d08cd9a3be597f2897b3736462b781a48

**Message:** F5-2c: serialize cache cleanup journal updates [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:50:51 UTC  
**Files:** backend/datadir/cache_cleanup.go, backend/datadir/datadir_test.go.

### Code changes
- Adds package-level pendingCacheCleanupMu sync.Mutex.
- Locks ScheduleCacheCleanup across read, deduplication, append and journal write.
- Locks cleanupPendingCacheLocations across read, per-record cleanup/attempt updates and journal rewrite.
- Documents the reason: GUI and CLI daemon cannot own the data directory simultaneously, while the mutex also serializes overlapping Settings actions inside the GUI.
- Adds TestScheduleCacheCleanupPreservesConcurrentAppends, which launches eight goroutines with distinct target bases, schedules them concurrently, reads the journal and asserts all eight records are present.

### Root cause / motivation
ScheduleCacheCleanup used a read-modify-write journal sequence with no synchronization. Concurrent Settings actions could each read the same old array and overwrite one another's appended target. The cleanup loop could also race a schedule operation.

### Status
**Journal updates and cleanup are serialized within the process.** The implementation relies on the application's process-ownership invariant to prevent a GUI and CLI daemon from operating the same data directory concurrently.

### Classification
**Concurrency correctness fix + synchronization + regression test.**

### Pros
- Prevents lost concurrent appends within one process.
- Prevents cleanup and scheduling from interleaving their read-modify-write sequences.
- Adds an eight-writer test that checks every distinct record survives.

### Cons / risks / edge cases
- sync.Mutex is process-local, not a cross-process file lock. Correctness across GUI and CLI depends entirely on the stated invariant that they cannot own the same data directory simultaneously.
- The test exercises goroutine concurrency in one process; it does not prove cross-process exclusion.
- Long-running cleanup holds the mutex while deleting roots, so new Settings operations wait until the cleanup pass finishes.
- No tests were run during this documentation audit.

---

## Checkpoint after commit 220

- **Diffs reviewed:** 220 / 522.
- **Last audited SHA:** 924c229d08cd9a3be597f2897b3736462b781a48.
- **Next source commit:** retrieve from compare page 11; commit 220 is the final entry on that compare page.
- **F5-2a:** journal records and deletes the exact cache leaf, including Windows profile-specific TDrive-profile-<id>; the regression fixture protects a coexisting conventional TDrive directory.
- **F5-2b:** malformed journals are moved to a timestamped .bad file and startup continues; only one older quarantine is retained. Quarantine still uses path-based operations in the persistent config directory and a corrupt journal causes all its records to be quarantined together.
- **F5-2c:** a package-level mutex serializes schedule and cleanup operations within one process. Cross-process safety relies on the stated invariant that the GUI and CLI daemon cannot own the same data directory simultaneously; the new test covers only goroutines in one process.
- **Phase A remains unverified:** commit 216's reviewer directive remains in force until exact-leaf cleanup, quarantine, journal concurrency and re-run platform checks are accepted.
- **No tests were run during this documentation audit.** Commits 221–522 remain unaudited.


---

## 221 — d19920799446f6fce06ebe97d61ab3e34494e7b0

**Message:** docs: record F5-2 follow-up and CI accounting [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 09:54:04 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records the Phase A follow-up for F5-2a/b/c: exact cache-child journaling, malformed-journal quarantine, and serialized journal schedule/cleanup. It also records the remaining CI accounting and the instruction not to start Phase B/C while the reviewer has the branch in WAIT.

### Status
Documentation-only evidence. The three implementation items are described as addressed, but Phase A is not yet reviewer-VERIFIED at this point.

### Classification
Agent handover / review evidence / CI accounting.

---

## 222 — b252bb82283939ac3024e4408bee9f354d92fd17

**Message:** docs: record run 267 partial results [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:00:47 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records partial results for CI run 48033342526 (run 267), whose head was 8decd1f0 and therefore did not include F5-2c. The entry distinguishes successful jobs from cancelled/unverified platform work, records the accidental CI-trigger budget breach, and explicitly declines to mark Phase A DONE/VERIFIED.

### Root cause / motivation
The journal fixes needed verification on the right head. Run 267 was not a valid full-batch result because its tested head preceded the mutex change.

### Status
Run 267 is partial evidence only. The author records no local Go tests or gofmt result as passing; this GitHub-API-only audit did not execute tests.

### Classification
CI evidence / process correction / agent log.

---

## 223 — 74c636da1337b62ed0609bc7a02afe1c07987449

**Message:** review: check 10:01 UTC, batch ec2324c5..d1992079; reviewer CI trigger on full head (no skip ci, intentional)  
**Git author/date:** Deepesh J — 2026-12-08 10:02:04 UTC  
**Files:** .review/DIRECTIVE.md, .review/REVIEW.md.

### Code changes
No application code changes. The reviewer changes the directive to WAIT, accepts F5-2a, F5-2b and F5-2c as fixed, and starts one intentional CI workflow on the full reviewed head. The review records:
- F5-2a: cleanup journals retain the exact cache directory leaf, including profile-specific Windows cache names; the regression test protects a sibling conventional TDrive cache.
- F5-2b: invalid journals are quarantined and startup continues; earlier-branch records without the new Directory field are quarantined rather than executed.
- F5-2c: scheduling and cleanup share a process mutex; GUI/CLI mutual exclusion is checked against the process-lock ownership design.
- Run 265's eight passing groups and three cancelled jobs are kept distinct; cancelled jobs are not called passes.

### Status
Reviewer marks the three F5 items FIXED and accepts the Phase A code, but verification remains gated on the reviewer-owned full-head workflow. The directive is WAIT; no Phase B/C work is authorized yet.

### Classification
Reviewer verification / security and data-isolation review / CI governance.

---

## 224 — 33ceb45aa346c9bae9e8f10b159436d5a0743125

**Message:** docs: acknowledge reviewer wait directive [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:05:46 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records that the branch was re-read at the reviewer's 10:01 UTC WAIT state, that the reviewer owns the full-head CI and Phase A verification decision, and that the agent will not push code, trigger CI, or start Phase B/C while waiting.

### Status
WAIT acknowledgement only. It does not claim that Phase A is verified or that the gate has been lifted.

### Classification
Agent handover / process compliance.

---

## 225 — cd22b4651290ae2225e62a621b2b5760652d271b

**Message:** docs: relay owner request for next task [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:12:46 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Relays the owner's request that the agent is idle and awaiting a new task. It preserves the existing WAIT state and asks for an explicit GO directive before work resumes.

### Status
Owner-requested communication only. It does not override the reviewer's WAIT directive or authorize code changes.

### Classification
Owner communication / agent handover.

---

## 226 — 5695a1d9987750f98e89e2be1484bf719ad7e7fb

**Message:** review: CI on full head 74c636da (run 48035496248) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:19:17 UTC  
**File:** .review/REVIEW.md.

### Code changes
No production code changes. Records reviewer-triggered run 48035496248 on full head 74c636da. Nine job groups are reported successful: macOS Wails, Windows Wails (including the datadir Go tests), Linux Wails, tests/frontend build, targeted race, static/vulnerability analysis, generated bindings, browser contracts and Android. iOS and WebKit media contracts were still queued at the recorded poll; Windows Store sideload was skipped.

### Status
This is strong Phase A verification evidence, but the queued iOS and WebKit jobs are not passes. The review explicitly leaves the remaining platform decision with the reviewer/owner.

### Classification
Reviewer CI accounting / platform verification.

---

## 227 — 07d6066ff6abb4baca4b1d42246ea82d3ef7c242

**Message:** docs: acknowledge reviewer wait directive [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:24:44 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Re-reads the WAIT directive and records that nine job groups had succeeded while iOS and WebKit remained queued. The agent makes no code, CI, heartbeat or Phase B/C changes while the reviewer owns the next decision.

### Status
WAIT acknowledgement only. It does not upgrade queued jobs to passing results.

### Classification
Agent handover / CI evidence preservation.

---

## 228 — 67fa4e7049b1dd1afe28cc616af2e2a7a83a0734

**Message:** review: Phase A VERIFIED (code + 9/11 platform jobs); GO Phase B+C under the standing loop [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:25:33 UTC  
**Files:** .review/DIRECTIVE.md, .review/REVIEW.md.

### Code changes
No application code changes. The reviewer marks Phase A VERIFIED and changes the directive to GO for Phase B+C. The directive assigns end-to-end work to the agent under the standing develop → verify → test → bug-hunt → fix loop, with reviewer steering and STOP/WAIT/DEFECT overrides. The review states that nine of eleven platform jobs were green; iOS and WebKit remained queued at that snapshot and were not treated as failures or passes. Windows Store sideload was skipped.

### Status
Phase A is reviewer-VERIFIED at this historical snapshot. The GO directive authorizes Phase B/C work, but the reviewer’s status words are not PR merge approval. The PR remains owner-controlled.

### Classification
Reviewer milestone / scope handover / CI qualification.

---

## 229 — 41112613d13d9e6fca71925acb7cda22702585ff

**Message:** review: directive note on merge ownership [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 10:34:14 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
No application code changes. Adds an explicit owner-only restriction: never merge, squash, rebase-merge, close, approve, mark ready-for-review, or retarget PR #2 or any other PR. It also clarifies that reviewer terms such as VERIFIED/FIXED describe a specific review step, not merge approval or permission to finish the PR. Agent commit messages must describe changes factually rather than use status words.

### Status
Governance clarification. Merge and PR-state actions remain exclusively with the owner.

### Classification
Repository workflow / ownership boundary.

---

## 230 — 8cf78e1e7b13f718aac36baf2db21c8e3492f20b

**Message:** i18n: localize cache location controls [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:01:05 UTC  
**Files:** frontend/src/ui/app/AppRoot.svelte; frontend/src/ui/settings/SettingsWindow.svelte; frontend/src/ui/i18n/catalogs/desktop/*.json (24 locale catalogs); frontend/src/ui/i18n/desktop-copy.test.ts.

### Code changes
- Localizes the startup cache-unavailable notice, folder interpolation, Details disclosure, dismiss aria-label and Open Settings action.
- Localizes Storage settings labels/status for cache location, availability, default location, Change, Use default and restart-required copy.
- Adds the missing source keys to the 24 non-English desktop catalogs with translated values.
- Adds a desktop-copy regression test for the interpolated folder placeholder, including a Windows-style path containing Japanese characters, a long component and literal braces.

### Status
The implementation closes the missing-catalog-key gap by source inspection. The added test is coverage, not proof of execution; the contemporaneous agent log says test execution was pending CI. Locale-switch behavior is corrected in the following commits.

### Classification
Desktop localization / UI accessibility copy / catalog regression test.

---

## 231 — b37a07c99cb6101fa84f31e28239ae9ddf2313b7

**Message:** fix(i18n): keep cache notices in the active locale [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:04:16 UTC  
**Files:** none.

### Code changes
No tree change. GitHub reports zero additions, zero deletions, zero changed files, and the commit tree SHA matches its parent (8cf78e1e7b13f718aac36baf2db21c8e3492f20b). Despite the fix-oriented subject, this commit contains no implementation or test change.

### Status
Verified empty/no-op commit. Do not credit it with the locale-switch correction; that implementation is in commit 232.

### Classification
Empty commit / no-op.

---

## 232 — f98107204c81180c055ab5cfcff299f04b9d7d03

**Message:** fix(i18n): derive cache notices from the active locale [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:04:43 UTC  
**Files:** frontend/src/ui/app/AppRoot.dom.test.ts, frontend/src/ui/app/AppRoot.svelte, frontend/src/ui/settings/SettingsWindow.svelte.

### Code changes
- Stops storing already-translated cache notice strings in component state. AppRoot instead stores the source message key and folder value, then derives the rendered message from the currently active desktop locale.
- Applies the same source-key/derived-rendered-copy pattern to the Settings Storage restart status.
- Adds an AppRoot DOM regression test that starts with an unavailable cache notice, switches the preference to Hindi, and expects the rendered notice to update to the Hindi translation.

### Root cause / motivation
Commit 230 translated cache copy when the notice/status was created. That froze the string in the old locale; changing the UI language afterward did not retranslate the existing state. This commit derives the visible copy from the active locale.

### Status
The live-locale correction and a focused DOM regression test are present. Test execution was not independently performed in this audit.

### Classification
Localization state-correctness fix / reactive UI / regression test.

---

## 233 — 41c835047e7a3ce8c64fae62c57f58214019bccd

**Message:** docs: record Phase B localization and locale-switch fix [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:06:31 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. The agent log records Phase B localization as complete, including the 24 desktop catalogs, placeholder preservation, locale-switch correction and static catalog checks. It also records the Phase B bug-hunt cases: missing/fallback folder path, Windows/Unix path handling, long Unicode paths, concurrent calls, unmounted volumes, RTL and long strings, and catalog parity.

### Verification qualification
The source log reports catalog/static checks and records the regression tests as added, but says test execution was pending CI. Visual RTL/device checks also remained pending. These are author-reported checks, not tests run by this documentation audit.

### Classification
Phase B completion note / test and CI handover.

---

## 234 — 22a4ada799481b90cfc3125e01cc88c0564928b1

**Message:** test(mount): cover staging recovery from previous custom cache [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:13:31 UTC  
**File:** backend/mountcontroller/writer_adapter_test.go.

### Code changes
Adds TestWriterLegacyStagingRootsIncludesPendingPreviousCustomVolume. The test creates a current custom cache root and a separate previous custom cache volume with its marker, a drive-specific mount-staging directory and a pending staged file. It schedules cleanup of the previous cache and asserts that the previous drive staging path is still included in the writer's legacy recovery roots.

### Root cause / motivation
Durable mount-write journal rows retain absolute stage paths. A cache-location change must not make a previous custom cache eligible for deletion before recovery has had a chance to read those staged objects.

### Status
Adds focused regression coverage for root selection. It does not itself implement previous-volume discovery or execute the recovery path end to end.

### Classification
Mount-write recovery regression test / cache-location migration compatibility.

---

## 235 — 77838d6298aa61001c48f06aefd53c6b9a8ae07d

**Message:** fix(mount): recover staged writes from previous custom cache [CI: restore previous staging roots]  
**Git author/date:** Deepesh J — 2026-12-08 11:14:48 UTC  
**Files:** backend/datadir/cache_cleanup.go, backend/mountcontroller/writer.go.

### Code changes
- Adds PendingCacheStagingRoots(driveID), which reads pending cache-cleanup journal records and discovers drive-specific staging roots for previous cache locations.
- Rejects non-positive drive IDs; normalizes and validates each cleanup target; skips the active cache; verifies the base directory and volume marker; checks the cache child, mount-staging directory and drive directory; and compares opened objects with their prior directory entries.
- Extends writerLegacyStagingRoots to retain the historical OS-cache staging root and append distinct valid previous-cache roots. New writes continue to use the current CacheDir/mount-staging path; older roots are compatibility/recovery roots.
- The helper logs and skips previous-root discovery errors rather than failing writer construction.

### Important correction in the next commit
This version incorrectly used Root.Open where a nested *os.Root was required. The returned *os.File does not provide the root-relative directory operations used by the following checks. Commit 236 changes those nested opens to OpenRoot.

### Risks / edge cases
- The helper returns path strings after closing the validation roots. The mount adapter's later use of those legacy paths must therefore be checked for its own path-pinning and symlink/race protections; this commit alone does not carry the validated root handles into the consumer.
- If reading or validating the pending cleanup journal fails, writerLegacyStagingRoots logs the error and continues without those previous roots. Recovery of staged objects present only in such an old cache may therefore be unavailable until the underlying issue is resolved.

### Classification
Previous-cache mount-write recovery / path discovery / cross-component integration.

---

## 236 — 7af36d85eda0eef270cf1e20e0bad41b7dfa3446

**Message:** fix: correct cache staging handles and locale-derived copy [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:18:25 UTC  
**Files:** backend/datadir/cache_cleanup.go, backend/mountcontroller/writer_adapter_test.go, frontend/src/ui/app/AppRoot.svelte, frontend/src/ui/settings/SettingsWindow.svelte.

### Code changes
- Corrects the previous-cache traversal to use OpenRoot for the nested cache directory, mount-staging directory and drive directory. This preserves directory-root handles for the subsequent Lstat/Open/Stat operations instead of attempting to use file handles as roots.
- Extends the previous-custom-cache staging test: after scheduling cleanup, it replaces the volume marker with a different token and asserts that the old staging root is excluded; after restoring the original marker, it asserts that the root is included.
- Simplifies the AppRoot and SettingsWindow reactive expressions to direct $derived expressions for the locale-dependent notice and status copy.

### Status
This is a functional correction to the initial root traversal in commit 235 and a negative marker-mismatch regression case. The test is present but was not run by this documentation audit.

### Classification
Filesystem handle/API correction / marker-identity regression test / Svelte derived-state cleanup.

---

## Checkpoint after commit 236

- **Diffs reviewed:** 236 / 522.
- **Last audited source SHA:** 7af36d85eda0eef270cf1e20e0bad41b7dfa3446.
- **Next source commit:** ed6dfb0ee5bb7097b922990f223531865378f0fb (test: reject staged cleanup paths inside app data).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commits 221–228 have now been re-fetched to reconcile the previous ledger/tracker stopping at 220 while the deep-analysis file already contained the 228 checkpoint. The earlier metadata gaps for 221, 222, 224 and 225 are resolved.
- Phase A was reviewer-VERIFIED at commit 228 with nine successful job groups; iOS and WebKit remained queued in the recorded snapshot, and Windows Store sideload was skipped.
- Phase B localization is recorded as implemented, including the locale-switch correction. The Phase C wrap-up and remaining commit history are still unaudited.
- The previous-custom-cache mount-staging path is now discovered from cleanup-journal records, with base/marker/directory identity checks. Audit the downstream mount adapter's consumption of returned legacy path strings for use-after-validation races.
- The journal-discovery helper currently logs and omits previous roots when journal discovery fails; assess the resulting recovery behavior in later commits.
- No tests were run during this documentation audit. Do not describe added regression tests as independently passing.
- **Commits 237–522 remain unaudited (286 commits).**

---

## 237 — ed6dfb0ee5bb7097b922990f223531865378f0fb

**Message:** test(datadir): reject staged cleanup paths inside app data [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:20:15 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
- Adds TestPendingCacheStagingRootsRejectsPersistentDataOverlap. It constructs a mount-staging directory under the persistent application data tree, schedules that tree as a pending cache-cleanup target, and asserts PendingCacheStagingRoots does not return the persistent-data staging path.
- **Critical collateral regression:** this commit also removes 1,664 lines from the same test file. The resulting file ends in a truncated call (Set(t.TempDir) and no longer parses.

### Status
The intended test expresses a valid security boundary, but the commit is not safe as a whole: it leaves backend/datadir/datadir_test.go syntactically incomplete. The subsequent CI record identifies the resulting EOF syntax failure. The full test file is restored in commit 241 and the intended safety tests are reintroduced in commit 242.

### Classification
Persistent-data isolation test + accidental destructive test-file truncation.

---

## 238 — f1eb294f77bbbe91e023c8db38522cc819c1d543

**Message:** fix(datadir): exclude persistent data from staging recovery roots [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:20:38 UTC  
**File:** backend/datadir/cache_cleanup.go.

### Code changes
Before opening any pending cache target to discover a previous mount-staging root, the code now checks whether filepath.Join(target.Base, target.Directory) overlaps the persistent configuration directory (configDir). If it overlaps, the target is skipped and cannot be returned as a legacy recovery root.

### Root cause / motivation
The persistent application tree contains durable state and the cleanup journal itself. A malformed or otherwise valid-looking cleanup record must not make mount-write recovery treat persistent application data as disposable cache staging.

### Status
Adds a fail-closed path-overlap guard in the previous-cache discovery path. It complements the test introduced in commit 237; test execution was not independently performed in this audit.

### Classification
Persistent-data protection / staging-root validation.

---

## 239 — e5b1105007d009e151dbe0eaf6ee91bd3ea6ea1f

**Message:** test(datadir): cover pending staging root selection  
**Git author/date:** Deepesh J — 2026-12-08 11:21:45 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
- Adds TestPendingCacheStagingRootsSkipsActiveCacheLocation. It creates an active cache staging directory, schedules that same cache target for cleanup, and requires PendingCacheStagingRoots to return no previous-cache root for it.
- Also asserts a non-positive drive ID (zero in the fixture) is rejected.
- The diff relocates the staging-root tests within datadir_test.go rather than changing production logic.

### Status
Adds coverage for active-root exclusion and invalid drive IDs. The test file is still in the truncated state caused by commit 237; the subsequent CI record reports the resulting syntax error. Commit 241 restores the full test file, and commit 242 re-adds these tests in the intended location.

### Classification
Regression tests / active-cache selection / test-file relocation.

---

## 240 — 92fb6d9723debd7ed804150c5192b0995780bc6c

**Message:** review: directive adds owner item R (memory limit settings) [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:23:15 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
No production code changes. Adds Phase R to the standing GO directive, to be completed after localization and before the whole-PR Phase A bug-hunt sweep. Scope:
- R0: inventory every material memory consumer and estimate worst-case use; design before code.
- R1: persistent Auto / Low / Balanced / High / Custom memory-limit preferences, platform-aware RAM shares, floor and hard maximum, and an explanation of the effective value.
- R2: a shared reservation budget for uploads, downloads, previews and staging; wait/reduce parallelism/skip work under pressure; apply Go's soft heap target with debug.SetMemoryLimit; stream large files.
- R3: reservation/release and cancellation tests, RAM-injected calculator tests, custom floor/ceiling tests, concurrency stress tests and frontend validation tests.
- Adds bug-hunt cases for live transfers during a setting change, 1–2 GiB devices, 32-bit/mobile, exact floor and ceiling, and failed RAM detection.

### Status
This is an owner-directed addition to the task queue, not an implementation or a reviewer verification result. It explicitly places Phase R before the subsequent whole-PR bug-hunt sweep.

### Classification
Review scope / owner requirement / memory-safety workstream.

---

## 241 — 93aeca940ed6371d4bf34be50e6756c060bc1f6b

**Message:** test(datadir): restore truncated cache location tests [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:25:26 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Restores the previously truncated cache-location test file: 1,759 lines are added and the two staging-root tests are temporarily removed from the file's leading section. The restored body repairs the incomplete final call, restores the displaced cache-location, trace, cache-removal, Windows-profile and symlink regression tests, and brings the file back to a complete Go source file (the reviewer log records the restored file as 86,282 bytes).

### Root cause / motivation
Commit 237 had deleted most of the test file and left an incomplete expression at EOF. Run 270 reports backend/datadir/datadir_test.go:855:15: syntax error: unexpected EOF in argument list. This commit restores the missing test coverage and correct syntax.

### Status
The original test body is restored in this commit. The two new staging-root tests are reintroduced in their intended location in commit 242. The source agent log says no rerun was triggered at this point; no tests were run in this documentation audit.

### Classification
Emergency regression repair / test-suite restoration.

---

## 242 — 53e96339cead2c99c2c1a739f6b08dce290af206

**Message:** test(datadir): cover previous-cache staging root safety [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:27:24 UTC  
**File:** backend/datadir/datadir_test.go.

### Code changes
Reintroduces the two staging-root tests near the related datadir tests, removing their duplicate copies from the end of the file:
- TestPendingCacheStagingRootsRejectsPersistentDataOverlap checks the guard added in commit 238.
- TestPendingCacheStagingRootsSkipsActiveCacheLocation checks active-cache exclusion and rejects drive ID zero.

### Status
The tests are now placed alongside the related cleanup tests after the source file restoration. They are test coverage only; this documentation audit did not run them.

### Classification
Regression-test placement / persistent-data boundary / active-cache exclusion.

---

## 243 — 7eba2dfd9cfbfe95c40a02907ce1a179a991933f

**Message:** docs: record Phase R memory inventory and budget design [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:37:30 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records CI history and the R0 memory inventory/design.

**CI evidence recorded**
- Run 268 on head 74c636da: nine successful job groups; iOS and WebKit were cancelled/not run; Windows Store sideload was skipped.
- Run 269 on head 77838d62 failed because the initial previous-cache root code used *os.File where *os.Root was required, and the locale-derived Svelte copy attempted a store subscription from $derived.by. Commit 236 contains the corrective OpenRoot and direct-$derived changes. The source log attributes the remaining failures to cascading build/test failures.
- Run 270 on head e5b11050 failed because the test file had been truncated, producing an unexpected-EOF syntax error. The log identifies commit 241 as the complete restoration and commit 242 as the subsequent re-addition of the two intended staging-root tests. No rerun had been triggered at the recorded time.

**R0 memory inventory**
The log inventories material consumers including upload admission and 30 MiB photo snapshots; globally limited Telegram upload parts; bounded 64 KiB streaming crypto buffers; 1 MiB download blocks and process-wide download slots; 10 MiB preview payloads with decrypted copies; rendition envelopes; thumbnail source copies and pixel-bounded decode; direct media image admission up to 256 MiB / 32 MP; per-session preview retention; video/audio range caches (64 MiB per session, 8 MiB for images) and read-ahead; a pooled 256 KiB media stream buffer; Matroska blocks up to 64 MiB; fMP4 segments assembled in bytes.Buffer without an identified aggregate cap; mount staging buffers; count-bounded but not byte-bounded directory snapshots; and bounded DAV request bodies.

**R0 design choices recorded**
- Auto: 10% physical RAM on desktop, 5% on mobile.
- Max: min(15% RAM, 2 GiB) desktop; min(8% RAM, 512 MiB) mobile.
- Presets: desktop 256/512/1,024 MiB; mobile 96/192/384 MiB.
- Custom floor: 128 MiB desktop / 64 MiB mobile; unknown-RAM fallback: 128/64 MiB.
- Reserve at most 70% of the effective setting for manager-accounted transient work and retain 30% for Go/runtime and unaccounted overhead.
- Reservations must happen before allocations and release exactly once on success, failure or cancellation. Oversized requests must stream or skip, rather than wait forever.
- The log correctly states that debug.SetMemoryLimit is a Go soft heap target, not an OS-enforced RSS ceiling; WebView, native decoders, mpv and kernel memory are outside it.

**Open architecture questions**
- GUI and the independently launched daemon each have their own Go heap and runtime memory limit. The design asks whether to add a cross-process coordinator or split the physical-RAM-derived maximum between processes; a shared in-process budget alone cannot enforce a device-wide limit.
- Native image decoders/WebView/mpv may allocate outside the Go heap. The proposal suggests reducing image pixel admission and remux segment limits while documenting the Go-budget boundary, but asks whether OS RSS/job-object/cgroup enforcement is in scope.

### Status
R0 is a substantial source inventory and a proposed budget design, not evidence that memory is yet bounded. It explicitly identifies per-session media cache multiplication, unbounded fMP4 segment accumulation, unweighted directory snapshots, and separate GUI/daemon heaps as unresolved design/implementation gaps. CI run 270 is red due the test-file truncation; the subsequent restoration is not a green rerun.

### Classification
Memory-consumer inventory / design proposal / CI failure accounting.

---

## 244 — dab4ae474a77238a95835505f5f7b81699d81cea

**Message:** feat(memory): add RAM-aware memory limit calculator [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:41:45 UTC  
**Files:** backend/memorylimit/detect_darwin.go, detect_linux.go, detect_other.go, detect_windows.go, limit.go, limit_test.go.

### Code changes

**Physical RAM detection**
- Darwin/iOS: reads hw.memsize through sysctl and decodes the returned eight-byte native-endian value.
- Linux/Android: uses unix.Sysinfo, multiplying Totalram by Unit after zero and overflow checks.
- Windows: calls GlobalMemoryStatusEx and reads totalPhys.
- Other platforms: returns an explicit unsupported-platform error.

**Pure calculation API**
Adds backend/memorylimit.Calculate(preference, physicalBytes, mobile), returning a typed Effective structure with the normalized preference, detected physical MiB, effective MiB, maximum, custom floor, mobile flag, whether RAM is known, and an explanatory reason.

The calculator's constants match the R0 proposal:
- Auto: 10% desktop / 5% mobile, with platform floor then hard maximum.
- Max: min(15% RAM, 2,048 MiB) desktop; min(8% RAM, 512 MiB) mobile.
- Presets: desktop 256 / 512 / 1,024 MiB; mobile 96 / 192 / 384 MiB, clamped to Max.
- Custom: 128 MiB desktop / 64 MiB mobile minimum, rejected above Max; Custom is unavailable if Max is below the platform floor.
- Unknown RAM uses conservative 128 MiB desktop / 64 MiB mobile fallback and includes an explanation in Reason.
- Empty mode normalizes to Auto; unknown modes are rejected. The percentage helper operates in MiB to avoid overflowing byte arithmetic.

**Tests added**
Tests cover 8 GiB Auto calculations, 1 GiB Auto/preset clamping, exact Custom floor and ceiling acceptance/rejection on desktop and mobile, unknown-RAM fallback, invalid mode and Custom-unavailable conditions.

### Status
This is the first implementation slice of Phase R (RAM detection and a pure preference calculator). It does not create the shared reservation manager, connect reservations to any memory consumer, persist settings, apply debug.SetMemoryLimit, or bound native decoder/WebView memory. The tests are present but were not executed by this documentation audit.

### Risks / edge cases
- The API intentionally reports a Go/application preference value, not total device memory enforcement. Until R2 reservation integration and the GUI/daemon design question are resolved, each process could apply its own limit independently.
- Calculate accepts an injected physical RAM byte count, which is suitable for deterministic tests; platform detection code still needs per-OS compile/runtime verification.
- Per-session media cache and fMP4 segment issues identified in R0 are not addressed by this calculator alone.

### Classification
Platform RAM detection / memory-limit calculation / unit tests.

---

## 245 — 66cada4ee44f31abf3b17271b22f5a2a0044eda1

**Message:** feat(memory): persist validated memory limit preferences [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:42:57 UTC  
**Files:** internal/app/memory_limit.go, internal/app/memory_limit_test.go.

### Code changes
- Adds Wails methods GetMemoryLimit and SetMemoryLimit, resolving the persisted preference against detected physical RAM and platform mobile status.
- Stores preference in memory-limit.json under the persistent datadir, separate from the disposable cache location.
- Missing preference defaults to Auto; the setter calculates/validates the requested profile before writing.
- Writes through a temp file, syncs and closes it, then renames it over memory-limit.json.
- Adds tests for persistence across App instances, invalid Custom values not replacing an existing valid preference, physical-RAM detection fallback, symlink rejection and trailing JSON values.

### Risks / defects visible in this first version
- The loader uses Lstat followed by os.Open, but does not compare the opened file identity with the Lstat result and does not cap the input size.
- Its second JSON decode rejects a second valid JSON value but ignores non-EOF syntax errors, so trailing malformed bytes can be accepted.
- The writer relies on CreateTemp's default permissions rather than explicitly enforcing 0600, has no serialized concurrent-writer policy, and uses os.Rename directly for replacement (a portability concern on Windows).
- The method comment says the new preference applies on the next restart; this is the intended behavior in this first implementation, before the later runtime-application commit.

### Status
A first persistence/API slice with useful basic tests. It does not apply a runtime memory limit. The tests are present but were not run by this documentation audit.

### Classification
Preference persistence / Wails API / initial security and persistence tests.

---

## 246 — 785be0167f090b28376cb18daa2a9f24d64bce6c

**Message:** feat(memory): add Storage controls for memory profiles [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:47:14 UTC  
**Files:** frontend/src/api.ts, frontend/src/api/memory-limit.ts, frontend/src/ui/settings/SettingsWindow.svelte, frontend/src/ui/settings/settings-window.dom.test.ts, internal/app/memory_limit.go, internal/app/memory_limit_test.go.

### Code changes
- Adds a frontend API wrapper for GetMemoryLimit and SetMemoryLimit, typed for Auto, Low, Balanced, High and Custom.
- Adds a Memory limit subsection to Settings → Storage and makes the Storage section available on mobile; the cache-location controls remain hidden on mobile.
- The UI loads the current profile, displays the effective limit / hard maximum / detected physical RAM, disables Custom when the calculator reports no available floor, and validates Custom as a safe integer within the effective minimum and maximum before saving.
- The initial UI reports that a restart is needed to apply the preference.
- Adds a DOM test for saving a memory profile and showing the effective value.
- Fixes the second JSON decode to require io.EOF; malformed trailing bytes now return an error rather than being accepted.

### Important integration blocker
The frontend API imports GetMemoryLimit and SetMemoryLimit from the committed Wails bridge file, but those generated exports are absent at this point. Generated bindings must come from the pinned Wails generator; they must not be hand-edited. The absence is explicitly identified in the later R1 audit at commit 248.

### Risks / edge cases
- New copy is rendered via desktopText and later receives catalog entries, but the initial UI does not yet provide the reviewer-required explanation that the active backend process owns the full setting while the alternate GUI/daemon owner uses it on its next start.
- Persistence still lacks an explicit 0600/failure-preserves-old-file regression test, and the loader still lacks a size cap and opened-file identity check in this revision.
- The UI displays effective values, which is important because preset values can be clamped on low-RAM devices.

### Classification
Settings UI / frontend bridge / client-side validation / DOM test.

---

## 247 — 40d12bb42fb8cac822ac5fa4928b049a80cb0e5a

**Message:** review: directive answers the two R design questions; next code commit runs CI [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 11:49:35 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
No production code changes. The reviewer accepts the R0 memory inventory and calculator/preset design, including the 70% transient-work reserve, and initially proposes a no-broker process share: the active transfer/mount process gets the majority, while a second GUI/daemon process receives the remainder. This split is later superseded after process-lock evidence is supplied.

The directive also:
- Requires the next code commit to omit [skip ci] so CI runs on the restored test file and initial R code.
- Keeps the one-workflow-per-four-code-commits cadence after that run.
- Marks OS-level hard caps (job objects, cgroups, RLIMIT) out of scope, requiring an explicit UI disclaimer that WebView, mpv and native decoders can allocate outside the Go target.
- Adds four concrete R2 gaps: one aggregate LRU cap across media range caches; pixel reservations before image and thumbnail decoding; a cap or streaming path for fMP4 segment building; and targeted tests for each.

### Status
Reviewer design acceptance and work-order update only. The initial 70/30 process split is provisional and is replaced in commits 250–251.

### Classification
Reviewer design ruling / CI governance / Phase R scope.

---

## 248 — 8387c9826f2295a9695a0af1d8340918e87d8a41

**Message:** docs: record memory setting audit findings [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:03:13 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records an R1 audit of commits 244–246 and a blocking defect list:
1. Wails generated bridge methods GetMemoryLimit and SetMemoryLimit are missing from committed frontend/bindings.
2. The saved preference is not applied to Go's runtime: there is no debug.SetMemoryLimit or runtime/debug wiring in the inspected tree.
3. The separate daemon has no startup load/apply path.
4. The 8-GiB mobile Max test expects 655 MiB despite the accepted 512 MiB hard cap.
5. Persistence lacks an explicit private-mode assertion and a replacement-failure test proving the prior preference survives.
6. Custom/fallback UI needs more coverage, especially unknown RAM, mobile limits and clamped presets.
7. The restart messaging must be reconciled with applying a new setting to the active process and the daemon's next startup.

The audit also specifies the arithmetic checks on 1-GiB and unknown-RAM devices and notes that the native-memory disclaimer must not promise immunity from system OOM.

### Status
This is a valuable self-audit, not evidence the issues were fixed. It records that the next code commit must trigger CI, that generated bindings cannot be hand-edited, and that a workflow-generated binding diff must be applied byte-for-byte in a separate commit.

### Classification
R1 code audit / defect inventory / CI and generated-code handover.

---

## 249 — be3f89974149739e374800f3f86bf3f65c8fb771

**Message:** docs: record memory process ownership question [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:09:15 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records a source-backed process ownership analysis:
- GUI acquires processlock with role "gui" and constructs the core Engine.
- CLI daemon acquires the same user-data-directory lock with role "daemon" and constructs the same core Engine.
- The heavy consumers (uploads, downloads, crypto, media, previews and mounts) are wired into that common Engine graph.
- The lock documentation and tests establish that GUI and daemon cannot run simultaneously against the same per-user data directory; the second owner receives ErrAlreadyRunning. The role is metadata, not a separate lock namespace.

The agent proposes that whichever process owns the lock receives 100% of the configured memory setting, and asks the reviewer to confirm this rather than retaining a 70/30 split.

### Status
Process-ownership evidence and a question. No application code changes.

### Classification
Architecture evidence / process-lock proof / design question.

---

## 250 — d314d5f414254cfb71ad2ed0fbbf6aa375739b2f

**Message:** review: directive replaces the process split with single-owner 100% [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:22:07 UTC  
**File:** .review/DIRECTIVE.md.

### Code changes
No production code changes. Withdraws the earlier split proposal and rules that the one process holding the shared process lock receives 100% of the configured setting. Both GUI and daemon startup paths must load and apply the preference; a Settings update applies immediately to the active owner, while the alternate executable picks it up on its next start. The UI must not show separate app/background-service shares.

The directive also specifies that generated Wails bindings must be copied byte-for-byte from the CI Generated bindings job in a dedicated commit, with the run URL recorded. No hand-edited generated output is allowed.

### Status
This is the controlling process-ownership ruling for the following memory implementation. It does not itself implement either startup path.

### Classification
Reviewer design correction / single-owner process allocation / generated-bindings procedure.

---

## 251 — 7915bf404fbc63b00d831097b285130e3d6a9b09

**Message:** review: rulings on the R1 audit and the process-ownership question [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:22:10 UTC  
**File:** .review/REVIEW.md.

### Code changes
No production code changes. Confirms the R1 audit correctly found real gaps. Reviewer rulings:
- Keep the exclusive process lock; do not change it.
- Whichever process owns the lock applies the full memory preference and Go soft limit.
- Both GUI and daemon startup paths must load/apply the preference and be tested.
- Settings should say the change applies immediately to the active GUI process; the daemon uses it on its next start.
- Generated bindings must be obtained from CI and applied byte-for-byte in a dedicated commit.
- The next code commit must trigger CI; the R2 range-cache LRU, image/thumbnail pixel reservations and fMP4 segment cap remain queued.

### Status
Reviewer acceptance and scope direction. It is not a verification of the implementation.

### Classification
Reviewer audit ruling / process ownership / CI and generated-code governance.

---

## 252 — 997219585a878863c33af8f9dbefffd3462b6d39

**Message:** fix: apply memory limits safely across backend startup  
**Git author/date:** Deepesh J — 2026-12-08 12:27:19 UTC  
**Files:** backend/daemon/server.go, backend/memorylimit/limit.go, backend/memorylimit/limit_test.go, frontend/src/ui/i18n/catalogs/desktop/*.json (24 locale catalogs), frontend/src/ui/settings/SettingsWindow.svelte, frontend/src/ui/settings/settings-window.dom.test.ts, internal/app/app.go, internal/app/memory_limit.go, internal/app/memory_limit_test.go.

### Code changes

**Preference reader and runtime application**
- Moves preference parsing into backend/memorylimit.ReadPreference. It requires a regular, non-empty file no larger than 4 KiB, checks the opened file is still the same file observed by Lstat, bounds the read, requires a JSON object, and rejects malformed trailing bytes or a second JSON value.
- ResolveFromFile falls back to Auto if the saved preference is missing/invalid or no longer calculates, while returning the read/calculation error so startup can log a warning.
- Apply sets Go's runtime soft memory target using debug.SetMemoryLimit, with a guard against zero or an int64 byte-conversion overflow. ApplyFromFile resolves and applies the preference.
- GUI ServiceStartup calls applyMemoryLimitPreference after acquiring the exclusive process lock. Settings SetMemoryLimit now persists and immediately applies the effective value to that active Go process.
- The calculator now disables Custom when physical RAM is unknown and corrects the mobile 8-GiB Max assertion to 512 MiB; an explicit test covers the mobile hard cap and rejects Custom 513 MiB.
- Persistence now explicitly chmods the temp file to 0600, limits the serialized payload to 4 KiB, serializes concurrent writes with a mutex, syncs and closes before replacement, and reuses replaceCacheLocationFile. New tests check private mode, preserve-old-file behavior on injected replacement failure, oversized input, malformed trailing bytes and current-process runtime application.

**Settings and localization**
- The save status changes to “Memory limit saved and applied to this process.”
- Adds the required disclaimer: the setting limits TDrive-managed working memory; WebView, mpv and native decoders may allocate additional memory outside it.
- Adds the 15 memory-setting strings to all 24 desktop locale catalogs. At this commit the new values in the non-English catalogs are English fallback copy; no translation completion should be inferred.
- The settings DOM test is extended to check that the copy describes the active process and the memory boundary.

### Critical defects / incomplete integration at this commit
1. **Daemon startup is not wired.** backend/daemon/server.go adds an import of backend/memorylimit but has no reference to that package anywhere else in the file and no ApplyFromFile/Apply call. As committed, the import is unused (a Go compile error), and the daemon owner does not apply the stored setting. This directly violates the controlling two-startup-path ruling from commits 250–251.
2. **Generated Wails bridge remains absent.** The committed frontend/bindings/TDrive/internal/app/app.ts at this SHA still has neither GetMemoryLimit nor SetMemoryLimit, and commit 252 does not modify generated binding files. The frontend API continues to import methods that the committed bridge does not export.
3. **The scope is still only a Go soft target.** This commit adds no shared reservation manager and does not integrate reservations with upload, download, preview or staging allocations. It does not yet implement the accepted aggregate media-cache LRU, pixel reservations for image/thumbnail decoding or fMP4 segment cap. It is not a hard process-RSS or system-memory ceiling.
4. **UI ownership messaging is incomplete.** The status says the new limit is applied to this process, but does not also explain that the alternate daemon executable uses the saved value on its next start, as required by the reviewer. The Go method comment still says it applies on the next TDrive restart, which is stale relative to the immediate Apply call.
5. **CI outcome is not established by this audit.** Commit 252 is the first code commit without [skip ci], as required by the directive. The queried commit-status endpoint exposed no status entries (pending, zero statuses); do not claim this commit or its tests passed.

### Status
Partial R1 progress, not complete. The GUI process now applies the validated Go soft limit on startup and immediately after Settings saves. The daemon path and generated frontend bridge are still blockers at this exact commit; subsequent commits must be checked for their fixes. The R2 reservation integration and consumer-level protections remain outstanding.

### Classification
Runtime memory-target application / safer preference persistence / settings disclaimer / incomplete daemon and generated-binding integration.

---

## Checkpoint after commit 252

- **Diffs reviewed:** 252 / 522.
- **Last audited source SHA:** 997219585a878863c33af8f9dbefffd3462b6d39.
- **Next source commit:** f834ffc21bb02224d8f8db054d39b2a36dfa0ca7 (#253, fix: resolve memory limit bindings dynamically [skip ci]).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commits 245–252 introduce validated memory preference persistence, Settings controls, the R1 defect audit, reviewer process-lock ruling and GUI runtime soft-limit application.
- The proposed 70/30 GUI/daemon split is withdrawn: processlock enforces a single active backend owner, which receives 100% of the configured total.
- At commit 252, GUI startup and Settings changes apply debug.SetMemoryLimit, but the daemon has an unused memorylimit import and no call to apply the preference; the committed Wails binding file also still lacks GetMemoryLimit/SetMemoryLimit. These are concrete integration blockers at this historical commit.
- R2's shared reservation manager, media range-cache aggregate LRU, image/thumbnail pixel reservations and fMP4 segment cap are not yet implemented.
- The new non-English catalog values are English fallback copy, not completed translations. The Settings disclaimer correctly distinguishes TDrive-managed memory from WebView/mpv/native-decoder allocations.
- The CI-trigger instruction is followed by commit 252 (no [skip ci]); this audit has not established a successful workflow result for that SHA.
- No tests were run during this documentation audit. Source tests are documented as added, not independently passing.
- **Commits 253–522 remain unaudited (270 commits).**

---

## 253 — f834ffc21bb02224d8f8db054d39b2a36dfa0ca7

**Message:** fix: resolve memory limit bindings dynamically [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:33:58 UTC  
**Files:** frontend/src/api/memory-limit.ts, frontend/src/api/memory-limit.test.ts, frontend/src/ui/settings/settings-window.dom.test.ts, internal/app/memory_limit.go.

### Code changes
- Replaces direct named imports from the not-yet-generated Wails app bridge with a namespace import and a runtime-checked binding resolver for GetMemoryLimit and SetMemoryLimit. The Settings API can now build while the generated methods are pending.
- Normalizes Wails snake_case JSON fields (custom_mib, physical_mib, effective_mib, max_mib, minimum_custom_mib, ram_known) into the frontend camelCase view model.
- Converts frontend customMiB back into the backend custom_mib argument when saving.
- Adds Vitest coverage for response normalization, input mapping and API calls; updates the Settings DOM expectation to say the current process has applied the setting.
- Corrects the stale Go method comment: SetMemoryLimit persists and immediately applies the Go soft target in the current process.

### Risks / limitations
- Dynamic lookup makes the source compile against old generated bindings, but calling the methods still throws a clear runtime error until the generated functions are committed. It is a temporary compatibility bridge, not a replacement for generated bindings.
- normalizeMode maps unknown values to Auto, and nonNegativeNumber sanitizes invalid numbers to zero. This is resilient for UI display, but it can mask unexpected backend response shape changes; backend validation must remain authoritative.

### Status
Addresses the immediate frontend import/build coupling while waiting for the CI-generated bridge. The actual bridge functions are added in commit 257. Tests were added but not run by this audit.

### Classification
Frontend API adapter / generated-bindings unblock / normalization tests.

---

## 254 — dbb36da54790ebf77466b444afcb2a91ec4bd49b

**Message:** fix: apply the memory limit in daemon startup [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:37:08 UTC  
**Files:** backend/daemon/server.go, backend/memorylimit/limit_test.go, internal/app/memory_limit_test.go.

### Code changes
- Adds a daemon helper that resolves memory-limit.json beneath the shared TDrive data directory and calls memorylimit.ApplyFromFile.
- Calls that helper after the daemon successfully acquires the exclusive process lock and initializes logging, before constructing the shared core Engine.
- Adds a malformed-preference fallback test for the GUI GetMemoryLimit API.
- Fixes the mobile 8-GiB test to expect Max=512 MiB and adds/cleans up Go runtime Apply assertions.

### Status
Closes the missing daemon application path from commit 252. The daemon and GUI now both have startup application paths in source; the daemon helper is extracted for direct testing in commit 258. One detail to preserve: the daemon helper passes mobile=false, which assumes the headless CLI daemon is a desktop-only runtime. The mobile app path remains in GUI ServiceStartup and uses application.System.IsMobile().

### Classification
Daemon startup integration / memory preference fallback coverage.

---

## 255 — b0e8ea10c91f64752c57ce7953f75abe3647295b

**Message:** test: harden memory preference parsing and RAM limits [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:38:31 UTC  
**Files:** backend/memorylimit/limit.go, backend/memorylimit/limit_test.go, internal/app/memory_limit.go, internal/app/memory_limit_test.go.

### Code changes
- Formats the memory-limit structs/errors for readability.
- Adds tests that ReadPreference defaults a missing file to Auto but rejects empty content, JSON null, arrays, trailing JSON values, malformed trailing bytes and directories.
- Adds coverage for loading Custom MiB from custom_mib.
- Keeps the 512 MiB mobile Max correction and tests the Go runtime Apply behavior.
- Performs import/order cleanup in the app tests and persistence helper.

### Status
Test and formatting hardening only. The strict reader was introduced in commit 252. Tests were not independently run by this audit.

### Classification
Preference parsing tests / RAM calculator tests / Go formatting.

---

## 256 — 6e4210c0625ba94a55d5faa0fc2225cc95492cd5

**Message:** fix: disable memory presets above the device limit  
**Git author/date:** Deepesh J — 2026-12-08 12:40:39 UTC  
**Files:** frontend/src/ui/settings/SettingsWindow.svelte, frontend/src/ui/settings/settings-window.dom.test.ts.

### Code changes
- Computes the preset target values from the platform: desktop Low/Balanced/High = 256/512/1,024 MiB; mobile = 96/192/384 MiB.
- Disables a preset option when its nominal target exceeds the detected Max rather than silently allowing the user to choose a preset that gets clamped.
- Adds DOM tests for a 1-GiB desktop device where all three presets exceed Max=153 MiB, and for mobile-specific preset targets.

### Status
A UI guard complementing backend clamping and the effective-limit display. This was the fourth code commit after run 270 and the next CI-trigger commit under the reviewer cadence.

### Classification
Settings validation / low-RAM UX / DOM regression tests.

---

## 257 — 3a1f4697c39daa8cf3cea7dab1eb0a13f58afa20

**Message:** R1: apply generated bindings from CI run 48062138466  
**Git author/date:** Deepesh J — 2026-12-08 12:45:58 UTC  
**Files:** frontend/bindings/TDrive/backend/memorylimit/index.ts, frontend/bindings/TDrive/backend/memorylimit/models.ts, frontend/bindings/TDrive/internal/app/app.ts.

### Code changes
Applies the Wails-generated diff from CI run 48062138466 in a dedicated generated-bindings-only commit:
- Adds generated memorylimit model exports and Mode enum.
- Adds generated Effective and Preference TypeScript interfaces matching the backend JSON contract.
- Adds GetMemoryLimit and SetMemoryLimit Wails bridge functions and imports the generated memorylimit models into the app binding module.

### Provenance / governance
The commit message includes the CI run URL and identifies the generated-binding source. The commit changes only three generated binding files, satisfying the reviewer instruction to apply the CI diff byte-for-byte in a separate commit. This is generator output, not a hand-authored binding patch.

### Status
Closes the missing generated bridge at this commit. The CI run which produced the bindings was still red for three internal/app persistence test failures; applying generated output is not equivalent to a green build.

### Classification
Generated Wails bindings / CI-derived generated code.

---

## 258 — bf8100b4090b8ddc9c09f9e24bb6cdf0d606e56d

**Message:** fix: correct memory preference paths and startup coverage [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:54:46 UTC  
**Files:** backend/daemon/memory_limit_test.go, backend/daemon/server.go, frontend/src/ui/i18n/catalogs/desktop/*.json (24 locale catalogs), frontend/src/ui/settings/SettingsWindow.svelte, frontend/src/ui/settings/settings-window.dom.test.ts, internal/app/memory_limit_test.go.

### Code changes
- Extracts daemon application into applyMemoryLimitPreference(dataDir) and adds a daemon unit test proving the helper applies the persisted Auto profile to debug.SetMemoryLimit.
- Corrects three GUI preference tests (symlink rejection, private-mode/replacement-failure, malformed-file fallback) to construct the preference at datadir.Dir() rather than the raw datadir.Set base. This makes the fixtures exercise the same nested TDrive directory used by production.
- Adds a GUI startup-helper test which saves a Custom 256 MiB preference and verifies that applying the GUI helper sets the Go soft limit to 256 MiB.
- Adds the required Settings explanation: “This setting applies now. The background service uses it after restart.” The same new key is inserted into all 24 desktop catalogs.

### Root cause / motivation
Run 48062138466 failed three internal/app jobs because the affected tests wrote or inspected memory-limit.json one directory above the path used by the production reader/writer. The test fixtures did not exercise the actual production path; the implementation path was not changed by this correction.

### Status
Adds direct helper tests for both startup owners and fixes the incorrect test paths. The source agent log says these changes landed after run 272 had closed, so this corrected head still needed a subsequent workflow. The new localized key values are English fallbacks across the catalogs, not translated copy.

### Classification
Test-fixture correction / GUI-daemon startup tests / Settings ownership copy.

---

## 259 — 5f556cd5599cfe507516e3caed99f84d6384dea5

**Message:** docs: record R1 CI results and corrected startup coverage [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 12:57:57 UTC  
**File:** .review/AGENT-LOG.md.

### Code changes
No production code changes. Records the CI and R1 follow-up evidence:
- Run 272 / 48062138466 was triggered on commit 256. Linux tests/frontend, Windows Wails and targeted race failed because three internal/app memory preference tests used the raw datadir.Set base instead of datadir.Dir(). Linux Wails, browser contracts, Android and static analysis passed. Generated bindings job failed with the expected generated diff. iOS, Darwin and WebKit were cancelled/not run; Windows Store was skipped.
- The exact test failure names were not captured in the final reviewer note; the agent record identifies the common fixture-path cause.
- The generated binding diff was copied separately in commit 257.
- The three fixtures were corrected in commit 258, and GUI/daemon helper tests were added. The record explicitly says these fixes landed after run 272, so they had not yet been validated by a later CI workflow.
- Repeats the accepted runtime rules: one process lock owner receives 100%, GUI and daemon each apply on startup, Settings applies immediately to the GUI owner, and the daemon reads the same file on its next start.
- Records R1 arithmetic, strict file parsing, 0600 temp write/atomic replacement, preset bounds, Custom floor, and the native-memory UI caveat.
- Sets CI cadence: after run 272, commits 257 and 258 are the two code commits counted; the next code commit should carry [skip ci], and code commit four should trigger the next workflow.

### Status
Author-reported CI accounting and source-level checklist. The test fixes and startup helper tests are not independently proven by a later CI run in this commit.

### Classification
Agent handover / CI accounting / R1 completion checklist.

---

## 260 — d0108fae8da6dc267d56f4ff69f886c767d678e6

**Message:** review: CI run 48062138466 on 6e4210c0  
**Git author/date:** Deepesh J — 2026-12-08 12:58:26 UTC  
**File:** .review/REVIEW.md.

### Code changes
No application code changes. Records the reviewer final job-by-job assessment of run 48062138466 (run 272), which was RED:
- Generated bindings failed with the expected diff; commit 257 applies that diff.
- Linux tests/frontend failed in internal/app.
- Windows Wails also failed in internal/app.
- Targeted race failed in internal/app.
- Static/vulnerability analysis, Android, Linux Wails and Browser contracts succeeded.
- iOS, Darwin and WebKit were cancelled; Windows Store was skipped.

The reviewer says the common internal/app failure is not a flaky single-runner issue because it reproduced on three runners. The precise --- FAIL test line was unavailable in that review snapshot. The reviewer pauses further feature work and asks for the internal/app startup/settings tests to be reconciled with memory-limit startup and path behavior.

### Status
Run 272 is red. The generated bridge was supplied by the separate generated-only commit, and commit 258 records the subsequent fixture-path correction, but the reviewer note itself does not establish a green rerun of that correction.

### Classification
Reviewer CI verdict / multi-runner failure / work gate.

---

## Checkpoint after commit 260

- **Diffs reviewed:** 260 / 522.
- **Last audited source SHA:** d0108fae8da6dc267d56f4ff69f886c767d678e6.
- **Next source commit:** 716001239deac30002fc9ed7f3c8b043f4174083 (#261, docs: preserve next-session TDrive workflow instructions).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commits 253–256 add a dynamic frontend adapter, daemon startup application, stricter parser/calculator tests and device-aware preset disabling.
- Commit 257 applies the exact CI-generated Wails model and bridge diff in its own commit.
- Commit 258 extracts/tests GUI and daemon startup helpers, corrects three fixture paths to use datadir.Dir(), and adds the required alternate-process restart explanation. These changes are after run 272 and do not yet have a green CI result in this checkpoint.
- Run 272 (48062138466) is reviewer-RED: three internal/app jobs failed across Linux tests/frontend, Windows Wails and targeted race; Generated bindings failed with the expected diff. Linux Wails, browser contracts, Android and static analysis passed; iOS/Darwin/WebKit were cancelled and Windows Store skipped.
- The single-owner 100% process-lock design remains controlling. The frontend shows that the active process applies now and the background service uses the preference after restart.
- R1 startup/persistence is substantially wired in source by 258, but its fixture correction and startup-helper tests still need CI validation. R2 shared budget and media/image/remux/thumbnail protections remain not yet audited.
- No tests were run during this documentation audit. Source tests are documented as authored, not independently passing.
- **Commits 261–522 remain unaudited (262 commits).**

## 261 — 716001239deac30002fc9ed7f3c8b043f4174083

**Message:** docs: preserve next-session TDrive workflow instructions [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 13:04:54 UTC  
**File:** .review/AGENT-LOG.md.

### Changes
Adds a durable handover for the next worker. It requires rereading the live DIRECTIVE/REVIEW and repository guidance before code work; limits work to PR #2; reserves merge/approval/close/retarget decisions to the owner; prohibits PR comments as the reviewer response channel; requires exact-head compare-and-swap updates; documents the four-code-commit CI cadence; forbids hand-editing generated Wails bindings; requires a 10-minute heartbeat and a code/test/bug-hunt/DONE workflow; and explicitly says AGENT-LOG and REVIEW are append-only and frontend source must contain no U+FFFD.

The handover also records run 48065158223 against the corrected R1 head at commit 260: Generated bindings, static/vulnerability analysis and Android were reported PASS; Windows Wails was reported FAIL in the unrelated mountfs test `TestSnapshotCacheTimeoutAndAdmissionCancellationCleanUp`; Tests/frontend, targeted race and Linux Wails were still in progress at handover time. The final result is not stated here. A direct Actions API lookup in this documentation audit returned 404, so these statuses remain handover-reported rather than independently verified.

### Status
Process/workflow handover only. It does not establish a clean R1 CI result.

### Classification
Mandatory next-session workflow / CI checkpoint / engineering process rules.

---

## 262 — 49bfefbc31695d7929c3db041d65061f9766494d

**Message:** test: mock memory limit in storage e2e [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 13:08:06 UTC  
**File:** frontend/e2e/settings.spec.ts.

### Changes
Extends the Storage settings E2E mock with GetMemoryLimit returning Auto, 8,192 MiB physical RAM, 819 MiB effective, 1,228 MiB Max, a 128 MiB Custom floor, desktop mode and a reason string. The test asserts that the memory-limit selector is visible and that GetMemoryLimit is called once while the Storage section is opened.

### Status
Test coverage was added; this commit does not contain a CI result. Reviewer commit 263 explicitly says the test-bearing commit needs to be included in a CI run. The later temporary hold in commit 266 supersedes that immediate trigger instruction.

### Classification
Frontend end-to-end test fixture / Storage settings API coverage.

---

## 263 — 6f4991d2376e8630afbe88bb59a2067670db300a

**Message:** review: 49bfefbc needs a CI run  
**Git author/date:** Deepesh J — 2026-12-08 13:19:59 UTC  
**File:** .review/REVIEW.md.

### Changes
Records the reviewer instruction that commit 262 changes a test but uses [skip ci], and therefore does not prove the Storage E2E mock works. It requests the generated-bindings diff from job 147462679673 as a separate commit without [skip ci], so CI can validate both together. It also asks that R1 startup/settings tests remain under review until the actual failing test is identified or the relevant run goes green.

### Status
Review/work-gate documentation only. This instruction is later superseded in timing by commit 266's explicit shared-runner hold.

### Classification
Reviewer CI requirement / test-validation gate.

---

## 264 — 5394bfb7fc7a6338c43797e0842ed123ba7ebf6b

**Message:** i18n: translate memory limit settings [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 14:40:23 UTC  
**Files:** frontend/src/ui/app/AppRoot.dom.test.ts and all 24 desktop locale JSON catalogs (the initial commit-file listing was abbreviated).

### Changes
Adds a DOM assertion that the AppRoot “Open Settings” action uses the Hindi translation. Translates memory-limit strings across the 24 desktop locale catalogs. A subsequent exact-blob check at this commit confirms that Vietnamese, Simplified Chinese and Traditional Chinese also contain translated values in the resulting tree; the initial audit misread an abbreviated changed-file listing. German and Dutch still retain the English fallback for the Maximum label; commit 277 corrects those two values.

### Findings
- Correction from exact source-blob verification: vi.json, zh-CN.json and zh-TW.json already contain translated memory-limit values at commit 264. The earlier conclusion that those three catalogs were omitted was based on an abbreviated changed-file listing and was incorrect. The only English memory-limit fallback values identified by the full 24-catalog scan were the German and Dutch Maximum strings, corrected in commit 277.
- Commit 264 introduces U+FFFD into six unrelated existing translations: fa.json (Persian Telegram folder-search copy), he.json (Hebrew “Enter fullscreen”), ja.json (Japanese playlist label), ko.json (Korean “Retry started”), pl.json (Polish empty-file warning), and uk.json (Ukrainian “Opening image…”). Parent #263 contains no U+FFFD in any of these six files, confirming that all six regressions were introduced by #264. This violates the no-replacement-character rule recorded in commit 261.
- The initial GitHub changed-file listing returned 22 visible entries and did not expose all translated catalog blobs; direct source-blob comparison against the parent establishes the translated vi/zh-CN/zh-TW values in the commit-264 tree. Six U+FFFD regressions introduced by #264 remain in fa/he/ja/ko/pl/uk (Persian Telegram folder-search copy, Hebrew “Enter fullscreen”, Japanese playlist label, Korean “Retry started”, Polish empty-file warning and Ukrainian “Opening image…”); none of these six files contained U+FFFD at parent #263. This documentation audit did not run JSON validation or frontend tests.

### Status
All 24 locale catalogs contain translated memory-setting values in the commit-264 tree; two English fallback strings remained (German and Dutch Maximum) and are fixed by commit 277. Six U+FFFD regressions introduced by #264 remain in fa/he/ja/ko/pl/uk (Persian Telegram folder-search copy, Hebrew “Enter fullscreen”, Japanese playlist label, Korean “Retry started”, Polish empty-file warning and Ukrainian “Opening image…”); none of these six files contained U+FFFD at parent #263.

### Classification
Phase B localization / i18n regression.

---

## 265 — 19955b11cde456245f7098ecabd0712f13ec8d3d

**Message:** docs: record Phase B translation handoff [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 14:42:08 UTC  
**File:** .review/AGENT-LOG.md.

### Changes
The commit changes the agent log by 2 additions and 158 deletions. The file drops from 651 lines / 84,082 bytes at its parent to 495 lines / 60,083 bytes after this commit. The diff removes the prior R1 audit and bug-hunt sections, process-ownership and tooling notes, CI 272 ledger and correction record, workflow-budget/next-queue notes, and the mandatory handover that had just declared the log append-only. The diff also reports no newline at end of file.

### Findings
This is not an append-only handoff: it rewrites/removes existing audit history and deletes the newly established durable process instructions. It weakens session continuity and makes the source-side review record less reliable. The change is documentation-only but is a material audit-trail integrity regression.

### Status
Unresolved documentation/process defect at this commit.

### Classification
Audit-log history deletion / violation of the source's own append-only rule.

---

## 266 — 1a0b2d67625ff8f6f909bfe3be7a5fdbb1660ade

**Message:** review: hold CI pushes until 17:45 UTC (shared macOS runners) [skip ci]  
**Git author/date:** svm-mcp-reserve[bot] — 2026-12-08 15:17:39 UTC  
**File:** .review/REVIEW.md.

### Changes
Adds a temporary CI pause until 2026-12-08 17:45 UTC / 23:15 IST because the account's macOS runners were shared with the GitHub MCP server and were needed for its release handover. Until then, code commits as well as review commits are required to carry [skip ci]; no manual reruns or workflow dispatches are allowed. After the hold, one commit without [skip ci] should trigger the next batch.

### Status
Temporary reviewer scheduling instruction. It supersedes the earlier immediate CI-trigger wording from commit 263 for the duration of the hold. Commits 267 and 268 follow the temporary [skip ci] rule.

### Classification
Reviewer CI scheduling / shared-runner capacity constraint.

---

## 267 — 1cc9b047f3988c55db9543798a402dbc1961c78e

**Message:** fix: pin memory preference reads to their directory  
**Git author/date:** Deepesh J — 2026-12-08 15:41:12 UTC  
**File:** backend/memorylimit/limit.go.

### Changes
Reworks ReadPreference to split the path into parent directory and entry name, open the parent once with os.OpenRoot, and perform Lstat/Open/Stat/Lstat relative to that pinned root. It rejects missing/invalid entry names, non-regular or oversized files, and file identity changes between the initial path inspection, opened descriptor and final path inspection. The bounded 4 KiB read and strict JSON/trailing-data checks remain in place.

The source module declares Go 1.26.11, consistent with use of os.OpenRoot. The parent-directory handle prevents later path-component replacement from redirecting the relative entry open; descriptor identity checks further defend against entry replacement between inspection and open.

### Status
A substantive hardening of preference-file reads. No definite functional defect was identified in the inspected implementation. Cross-platform CI remains necessary; this audit did not execute tests.

### Classification
Filesystem path-race hardening / bounded preference reader.

---

## 268 — 0b7549d952ee28fd270a01f2dbef8b1b76dd0c3e

**Message:** test: exercise symlinked memory preference rejection  
**Git author/date:** Deepesh J — 2026-12-08 15:41:14 UTC  
**File:** internal/app/memory_limit_test.go.

### Changes
Adds a direct test of memorylimit.ReadPreference using a symlink at memory-limit.json. The test requires an error when a symlink can be created and explicitly skips when the platform/environment cannot create one. This complements the existing app-level persistence test by exercising the exported reader directly.

### Status
Regression test added; not executed in this documentation audit. The test is appropriate for the new directory-rooted reader, although its presence is not evidence of a passing platform matrix.

### Classification
Symlink-rejection regression test / memory preference reader.

---

## Checkpoint after commit 268

- **Diffs reviewed:** 268 / 522.
- **Last audited source SHA:** 0b7549d952ee28fd270a01f2dbef8b1b76dd0c3e.
- **Next source commit:** 201279bd5ddc1d00e9257046aae3e48662a6ba53 (#269, fix: write memory preference through a pinned data root).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **R1:** substantially wired in source, but clean CI confirmation remains outstanding. The handover reports run 48065158223 with mixed/in-progress jobs; its final status was not independently retrievable in this audit.
- **Phase B:** exact source-blob checks show translated memory-setting values in all 24 desktop locale catalogs at commit 264; German and Dutch Maximum labels are corrected in commit 277. The Ukrainian “Opening image…” U+FFFD regression remains.
- **Audit trail:** commit 265 removes 158 lines from .review/AGENT-LOG.md, violating the append-only rule added in commit 261. Treat this as an unresolved process/documentation defect.
- **R2:** shared reservation budget, aggregate cross-session media range-cache LRU, image/thumbnail pixel reservations and bounded/charged/streamed fMP4 construction remain outstanding.
- **Commit 267 hardens path handling for memory preference reads; commit 268 adds a direct symlink regression test. Neither is independently test-validated here.
- **No tests were run during this documentation audit.** Source tests are recorded as authored, not independently passing.
- **Commits 269–522 remain unaudited (254 commits).**

## 269 — 201279bd5ddc1d00e9257046aae3e48662a6ba53

**Message:** fix: write memory preference through a pinned data root  
**Git author/date:** Deepesh J — 2026-12-08 15:41:28 UTC  
**File:** internal/app/memory_limit.go.

### Changes
Attempts to pin preference writes to an os.OpenRoot handle: it opens the data directory, creates the temporary file with root.OpenFile and O_EXCL, applies mode 0600, writes and syncs the preference, and removes the temp entry relative to the opened root on cleanup. It also adds a random suffix helper.

### Defects in this commit
The patch inserts literal backslash-n sequences (\n) into the Go source in the middle of a declaration, rather than actual line breaks. It also references rand.Read and hex.EncodeToString without adding the crypto/rand and encoding/hex imports. As committed, the file is syntactically invalid; the intended helper cannot compile. A later commit repairs these source-format/import defects.

### Classification
Attempted directory-rooted write hardening / malformed Go source.

---

## 270 — e99c5c3ee69bce29c09ca90f8b58b0cc6d05b426

**Message:** fix: format memory preference writer helper  
**Git author/date:** Deepesh J — 2026-12-08 15:43:09 UTC.

### Changes
The Git commit response contains no changed files and reports zero additions and zero deletions. It therefore makes no source correction despite its formatting-oriented title.

### Classification
Empty/no-op commit; the malformed source from 269 remains until 271.

---

## 271 — a1da1cfc1d120c20cb4e6814f994f2c23d01fe2a

**Message:** fix: correct memory preference writer syntax  
**Git author/date:** Deepesh J — 2026-12-08 15:43:19 UTC  
**File:** internal/app/memory_limit.go.

### Changes
Adds the missing crypto/rand and encoding/hex imports and converts the literal escaped sequences into valid Go declarations and statements. The intended random temp-file suffix helper and OpenRoot-based temporary-file creation now have syntactically valid source.

### Status
Repairs the immediately preceding source-formatting/import defect. The random helper falls back to the process ID if crypto/rand fails; O_EXCL prevents overwriting an existing file, but a stale same-name temp entry could cause the save to fail rather than retry. The helper is later removed when commit 273 reverts the OpenRoot temp-file approach.

### Classification
Syntax/import correction / repair of commit 269.

---

## 272 — afb897128598fc53745c4f33230ddbd4ebcbdb97

**Message:** review: R1-CI-1 failure details from run 48097039728; CI pushes open again [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 15:59:28 UTC  
**File:** .review/REVIEW.md.

### Reviewer CI findings
Records run 48097039728 on head a1da1cfc with two separate failures:
1. A frontend typecheck failure in desktop-copy.test.ts caused by indexing the locale catalog using a plain string (TS7053).
2. Targeted-race and Windows Wails jobs both end with a bare FAIL TDrive/internal/app and no failed-test marker or panic. The reviewer directs the next worker to identify the last test without a PASS and investigate process exits or kills, including calls into the new preference writer/process-lock path.

The agent's later correction record notes that the same output contained SQLite initialization failure text, “unable to open database file: out of memory (14)”, during the backend-construction failure scenario after the memory limit had been applied before core.New. It explicitly does not claim the CI output definitively identifies a failing test from that text alone.

### CI gate
The reviewer says the macOS MCP release is merged and lifts the temporary 17:45 UTC hold; CI-triggering pushes are permitted again under the normal cadence. Review-only commits should continue to use [skip ci].

### Classification
Reviewer CI failure diagnosis / CI hold lifted.

---

## 273 — 39235814c6f3d3a8f3b9a2aab43e6bebf8888ecd

**Message:** fix: restore standard atomic temp-file creation for preference  
**Git author/date:** Deepesh J — 2026-12-08 16:04:08 UTC  
**File:** internal/app/memory_limit.go.

### Changes
Removes os.OpenRoot and root.OpenFile from the save path and returns to os.CreateTemp(dir, ".memory-limit-*.tmp"), path-based cleanup with os.Remove, and the existing replaceMemoryLimitPreferenceFile helper. The explicit chmod 0600, bounded JSON payload, write, sync, close and replace sequence remain.

### Finding
This reverts the directory-rooted temporary-file creation introduced in 269/271. At the resulting source state, preference reads are directory-rooted (commit 267), but preference writes are back to path-based temp creation/cleanup and path-based replacement. No alternate root-relative rename or write path appears in this commit. The reason for reverting the root approach is not explained in the commit diff; the final security/atomicity tradeoff should not be described as fully pinned on both read and write.

### Classification
Writer implementation rollback / restore path-based atomic temp-file flow.

---

## 274 — 0eb76fa594fe5f7a663f4b0612d7152d827d5449

**Message:** fix: apply memory limits after backend initialization  
**Git author/date:** Deepesh J — 2026-12-08 16:09:19 UTC  
**Files:** backend/daemon/server.go; internal/app/app.go; internal/app/auth_startup_test.go; frontend/src/ui/i18n/desktop-copy.test.ts.

### Changes
- Moves GUI memorylimit.ApplyFromFile application from before core.New to after successful engine construction and assignment. The Go soft limit now governs backend work after initialization rather than constraining database/core bootstrap.
- Moves the daemon ApplyFromFile call to the same post-core.New position, maintaining GUI/daemon parity.
- Adds preserveGoMemoryLimit in startup tests to capture and restore the process-global debug.SetMemoryLimit value.
- Successful backend startup asserts a positive Go memory limit is applied; failed core construction asserts the prior limit remains unchanged.
- Changes the localization test to view the selected catalog as Readonly<Record<string, string>>, resolving the TS7053 plain-string index error.

### Assessment
This addresses the most plausible startup-order explanation for the non-zero internal/app exits and fixes the TypeScript index typing. The reviewer log correctly states that the bare Go package failure did not provide a definitive failing test marker, so the SQLite “out of memory” output is diagnostic evidence, not conclusive attribution. The new tests and code require the run triggered by this commit.

### Classification
R1 startup-order correction / global-runtime test isolation / TypeScript fix.

---

## 275 — 20262c6e797db3c26d8e09bcb839faf7600cd193

**Message:** docs: record R1 CI correction progress [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:13:00 UTC  
**File:** .review/AGENT-LOG.md.

### Changes
Adds a timestamped R1 correction handover. It records run 48102388719, triggered by 274, with frontend typecheck and lint reported successful. Frontend coverage, Go tests, targeted race, generated bindings, browser contracts, static analysis, Android and desktop builds were still running or queued; the author explicitly makes no PASS claim for them. Local Go/Vitest/gofmt execution remains blocked in that GitHub-API-only session.

The new log section documents the GUI/daemon post-core startup order, preference fallback, runtime-state cleanup tests and cross-platform CI items still awaiting completion.

### Audit-trail issue retained
The file still contains the literal truncation marker ...[29398 more characters cut] immediately after a cut-off R2 memory-limit paragraph. This placeholder is not a substitute for the removed source history. Commit 275 adds a new handover but does not restore the 158 lines removed in 265 or reconstruct the content represented by that marker.

### Verification
The run's partial state is recorded by the source agent log. Attempts to retrieve run 48102388719 and its jobs through the GitHub Actions API returned 404 in this documentation audit; checks lookup also reported no checks. Therefore no completed CI verdict can be independently established here.

### Classification
R1 CI progress handover / incomplete CI evidence / source audit-log truncation remains.

---

## 276 — fd2cbf8b70d3f97af09777c7a6d4cabaec40abe9

**Message:** fix: remove obsolete memory preference temp helper [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:15:15 UTC  
**File:** internal/app/memory_limit.go.

### Changes
Removes randomMemoryPreferenceSuffix and its crypto/rand / encoding/hex imports. This is cleanup after commit 273 restored os.CreateTemp, making the helper introduced in 269/271 unused.

### Resulting source state
The writer uses standard os.CreateTemp with explicit 0600 mode, write/sync/close and replace. The directory-rooted read logic from 267 remains; the attempted directory-rooted write logic does not. GUI and daemon startup memory-limit application now occurs after core initialization as changed in 274.

### Classification
Dead-code cleanup after writer rollback.

---

## Checkpoint after commit 276

- **Diffs reviewed:** 276 / 522.
- **Last audited source SHA:** fd2cbf8b70d3f97af09777c7a6d4cabaec40abe9.
- **Next source commit:** ec6214bbdc65f87e855b150acc1eefe6e8cc2c4f (#277, i18n: translate memory limit maximum in German and Dutch).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **R1:** commit 274 fixes the startup ordering in both GUI and daemon and addresses the frontend TS7053 failure. Run 48102388719 is reported partially successful at commit 275 (typecheck/lint passed; main test/build matrix still pending); Actions retrieval returned 404, so R1 is still awaiting independently verified full CI.
- **Preference file:** commit 267 hardens reads with os.OpenRoot. The write-side attempt in 269/271 is reverted in 273; final writer at 276 again uses path-based os.CreateTemp and replacement, with explicit 0600 mode and sync.
- **CI source diagnostics:** run 48097039728 reports the TS7053 typecheck error and bare internal/app failures; source log points to SQLite “out of memory (14)” during a failing-startup test after the Go memory limit had been applied too early. Commit 274 moves application after core construction, but no completed green result is established.
- **Agent-log integrity:** commit 265's 158-line deletion remains unresolved. Commit 275 appends CI notes but the literal truncation marker remains in the source log, so removed handover/audit content has not been restored.
- **Phase B:** the 21/24 localization coverage and Ukrainian U+FFFD issue from commit 264 remain outstanding.
- **R2:** aggregate memory reservations, cross-session range-cache LRU, image/thumbnail pixel reservations and bounded/charged/streamed fMP4 construction remain outstanding.
- **No tests were run during this documentation audit.** Source test additions and partial CI states are not treated as passes.
- **Commits 277–522 remain unaudited (246 commits).**

## 277 — ec6214bbdc65f87e855b150acc1eefe6e8cc2c4f

**Message:** i18n: translate memory limit maximum in German and Dutch [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:15:33 UTC  
**Files:** frontend/src/ui/i18n/catalogs/desktop/de.json; frontend/src/ui/i18n/catalogs/desktop/nl.json.

### Changes
Replaces the last English fallback for the memory-setting maximum label:
- German: “Maximum: {maximum} MiB” → “Obergrenze: {maximum} MiB”.
- Dutch: “Maximum: {maximum} MiB” → “Bovengrens: {maximum} MiB”.

### Localization audit correction
A prior audit checkpoint incorrectly said the Vietnamese and Chinese catalogs were omitted. Exact source-blob comparisons between #263 and #264 show that vi.json, zh-CN.json and zh-TW.json already had translated memory-limit values in the #264 tree. The earlier first-pass changed-file listing was abbreviated and did not expose those three blob updates. The reviewer later confirms that all 18 memory-limit source strings were scanned across the 24 locale JSON catalogs and that German/Dutch “Maximum” were the only remaining English fallbacks. This commit resolves those final two string fallbacks. The separate Ukrainian U+FFFD defect from #264 remains.

### Status
Memory-setting translation coverage is complete across the 24 desktop locale catalogs after this commit, according to the reviewer’s catalog scan. The Ukrainian unrelated “Opening image…” replacement-character regression remains unresolved.

### Classification
Phase B localization completion / final English fallback corrections.

---

## 278 — a885dac5acef2ef8503e65169097ceccfa07cab2

**Message:** fix: refresh cache notice labels with the active locale  
**Git author/date:** Deepesh J — 2026-12-08 16:16:05 UTC  
**Files:** frontend/src/ui/app/AppRoot.svelte; frontend/src/ui/app/AppRoot.dom.test.ts.

### Changes
Creates a single Svelte derived value keyed by the active desktop locale for the cache recovery notice's locale and labels: title, dismiss aria-label, Details, Choose again, Use default location and Open Settings. The notice section now receives the active lang, and its visible labels use the derived object rather than direct one-time desktopText() calls. The DOM test changes language to Hindi and asserts the displayed notice and action labels update.

### Assessment
Fixes a reactivity gap: the unavailable-folder message already re-derived with the active locale, but several heading/action labels were evaluated directly and could remain in the old language while the notice stayed mounted. The derived label bundle makes these labels respond to locale changes without storing translated text in mutable notice state.

### Classification
Svelte localization reactivity / cache recovery notice.

---

## 279 — 3f4be8b80689c6fee06f1c1bd0078d0eed1b2104

**Message:** test: assert restored runtime limit and scoped notice actions  
**Git author/date:** Deepesh J — 2026-12-08 16:18:15 UTC  
**Files:** frontend/src/ui/app/AppRoot.dom.test.ts; internal/app/auth_startup_test.go.

### Changes
- Narrows the DOM test's dismiss and Open Settings selectors to controls inside .cache-location-notice, avoiding accidental matches elsewhere in the app shell.
- Changes the failed-startup test to expect MaxInt64 after calling debug.SetMemoryLimit(-1) to retrieve the current setting. This addresses the immediate CI assertion but still hard-codes the runtime maximum; commit 283 later replaces it with a captured baseline.

### Status
Focused UI selector and runtime expectation corrections. At this point the test does not yet preserve an arbitrary pre-existing GOMEMLIMIT baseline; this is requested by the reviewer in 280 and fixed in 283.

### Classification
Regression-test correction / runtime-limit test hardening.

---

## 280 — 5435ef0c9dc2d51ef899fb8167de08ad52f0c458

**Message:** review: R1-CI-2 notes from run 48102388719 [skip ci]  
**Git author/date:** silicon-valley-mafia — 2026-12-08 16:19:41 UTC  
**File:** .review/REVIEW.md.

### Reviewer findings
Records run 48102388719 and separates resolved defects from remaining work:
- Resolved by preceding commits: frontend TS7053, German Maximum translation, AppRoot active-locale notice labels, unused random suffix helper, and the immediate MaxInt64 assertion correction.
- Still open: targeted race on internal/app had a silent package-level FAIL with no failed-test marker or panic. The reviewer says the same package passed in PR #3 run 48088166739, so the issue is branch-specific, and asks for a verbose race run that identifies the last test.
- The reviewer also notes that if appliedLimit <= 0 is ineffective because the no-limit reading returns MaxInt64 (> 0), and that hard-coding MaxInt64 breaks on systems with GOMEMLIMIT configured. It asks for a helper that returns and restores the real previous limit, then compares against that baseline.
- The next push should batch those fixes.

### Classification
R1 reviewer checkpoint / remaining diagnostic race and runtime-baseline test requirements.

---

## 281 — 4aa12456a14110e082d0a12930406f35a926e990

**Message:** docs: record R1 CI follow-up and validation state [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:20:10 UTC  
**File:** .review/AGENT-LOG.md.

### Completed CI run 48102388719
The source log records the final job results for the run triggered by #274. It was not green:
- Tests and frontend build: FAIL. Typecheck and lint passed, but Vitest had two failures: the German Maximum English fallback and the cache notice Open Settings label failing to update after switching to Hindi.
- Static/vulnerability analysis: FAIL due to unused randomMemoryPreferenceSuffix (U1000) after #273 restored os.CreateTemp.
- Wails Windows: FAIL at TestBackendConstructionFailureReleasesReadinessAndLock; #279 corrects the MaxInt64 expectation that follows a negative SetMemoryLimit query.
- Browser contracts, Android and generated bindings: PASS.
- Targeted race: cancelled by the follow-on workflow; its log had reached the same Go assertion failure.
- Wails Linux/macOS, WebKit, iOS and Windows Store were cancelled/not fully verified.

### Recorded corrections and workflow budget error
The record attributes the two frontend failures to the remaining German/Dutch Maximum strings and non-reactive AppRoot action labels; #277 and #278 fix these. #276 removes the unused helper. #279 corrects the runtime assertion and scopes DOM selectors.

The log discloses a CI budget mistake: #278 omitted [skip ci] and created run 48103826567; that run was cancelled when #279 triggered run 48104272784. The log reports no manual dispatch or rerun.

### Classification
R1 run 481023 full failure ledger / fixes / workflow-budget process error.

---

## 282 — 8069f58bbba7bfe0aeb8ff27df0a3164f9d42d79

**Message:** docs: record R1 race and validation checkpoint [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:29:33 UTC  
**File:** .review/AGENT-LOG.md.

### Interim results: run 48104272784
The log reports these completed jobs on head 3f4be8b8:
- Tests/frontend build: PASS, including typecheck, lint, coverage tests, frontend build, Go tests and go vet.
- Targeted race detector: PASS; log ends ok TDrive/internal/app 48.459s. The silent app-package failure did not reproduce, but this run was not verbose enough to identify the last test name.
- Wails Windows, Android, Browser contracts, static/vulnerability analysis and Generated bindings: PASS.
- Linux Wails: still in progress.
- macOS Wails, iOS and WebKit media contracts: queued.

The source does not claim a full workflow conclusion at this checkpoint.

### Remaining requirements
The note requests the runtime-baseline helper and the diagnostic race step: execute the remaining ./internal/... packages without TDrive/internal/app, then run go test -race -v -count=1 ./internal/app separately. It records a source scan finding no direct logout/Wails Quit call in the relevant startup tests. The workflow budget is reset from run 481042; no active run should be cancelled by a code push.

### Classification
Interim R1 CI successes / remaining test-baseline and race-diagnostic requirements.

---

## 283 — cb651825c2be7e480db074165cebda068231ca0c

**Message:** test: preserve pre-existing Go memory limit baseline [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:31:41 UTC  
**File:** internal/app/auth_startup_test.go.

### Changes
Changes preserveGoMemoryLimit(t) to return the previous runtime setting. It reads the value using debug.SetMemoryLimit(-1), immediately restores the previous value, registers a cleanup restore and returns the captured baseline. A new test sets a 256 MiB limit and verifies that the helper returns and preserves it.

The successful startup test now checks that the applied limit is positive and below the previous value. The failed-startup test compares the current value with the captured baseline instead of hard-coding MaxInt64.

### Assessment
This is better than hard-coding the Go runtime default and avoids permanently discarding a pre-existing GOMEMLIMIT when the helper reads the old value. One test-boundary assumption remains: the successful-startup assertion requires the calculated app setting to be below the pre-existing value. If a test environment sets GOMEMLIMIT lower than the app's calculated Auto value, this assertion could fail even though the app applied its configured value. The workflow does not report that environment in this batch; treat this as an edge case to verify, not an observed failure.

### Classification
Process-global runtime test isolation / preserve environment-provided memory limit.

---

## 284 — 94a661daa5debbcd275f73194099b8395aa2d7a9

**Message:** ci: isolate verbose internal app race diagnostics [skip ci]  
**Git author/date:** Deepesh J — 2026-12-08 16:31:59 UTC  
**File:** .github/workflows/ci.yml.

### Changes
Reworks the targeted race step:
- Splits the whitespace-delimited RACE_GO_PACKAGES patterns.
- Expands ./internal/... with go list and excludes TDrive/internal/app from that group.
- Runs the remaining race packages together.
- Runs go test -race -v -count=1 ./internal/app separately so individual test names are visible if the app package exits silently again.

### Assessment and limitation
The pattern expansion isolates the app package while keeping it in the overall race job. The diagnostic app command is reached only if the preceding race command succeeds; with the default GitHub Actions Bash -e behavior, an unrelated earlier package failure stops the step before the app-specific verbose run. If the goal is to always collect app diagnostics even when another race package fails, preserve the first command's exit status while still running the second command, then fail the step with the saved status.

This workflow change carries [skip ci] and is not validated by run 48104272784, which predates it. A later normal CI-triggering commit is required.

### Classification
Race CI diagnostic isolation / workflow change awaiting validation.

---

## Localization coverage correction

The earlier audit said vi.json, zh-CN.json and zh-TW.json lacked the memory-setting strings. This was incorrect. Exact source-blob reads at commits #263 and #264 show the three catalogs changed from English fallback values to translated strings in the #264 resulting tree; all three contain translations through #277. The earlier inference came from an abbreviated changed-file list. Reviewer log #281 further says that the 18 memory-setting keys were checked across all 24 desktop JSON catalogs, with the German and Dutch Maximum values being the only remaining English fallbacks. Commit 277 fixes those two values, and the successful frontend run in #282 includes the all-catalog localization test. Six U+FFFD regressions introduced by #264 remain in fa/he/ja/ko/pl/uk: Persian Telegram folder-search copy, Hebrew “Enter fullscreen”, Japanese playlist label, Korean “Retry started”, Polish empty-file warning and Ukrainian “Opening image…”. None of these six catalogs contained U+FFFD at parent #263.

---

## Checkpoint after commit 284

- **Diffs reviewed:** 284 / 522.
- **Last audited source SHA:** 94a661daa5debbcd275f73194099b8395aa2d7a9.
- **Next source commit:** 65ca17168047a5b9f279b963c69d1b6d3110a6b4 (#285, docs: record R1 baseline fixes and R2 cache design).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **R1 CI:** run 48102388719 is fully documented as RED with frontend Vitest, static analysis and Windows Wails failures; fixes landed in 276–279. Run 48104272784 reports passing frontend/Go tests, targeted app race, Windows Wails, Android, Browser, static analysis and generated bindings. Linux Wails was still in progress and macOS Wails/iOS/WebKit queued. No full-run conclusion was established in the interim record.
- **Test baseline:** commit 283 captures and restores the prior Go soft limit rather than hard-coding MaxInt64. A pre-existing GOMEMLIMIT below the configured Auto setting remains an untested assertion edge.
- **Race CI:** commit 284 adds a separate verbose app race run, but it is skipped if the preceding race-package group fails under Bash -e; this workflow revision has not yet been validated by CI.
- **Localization:** all 24 locale catalogs contain translated values in commit 264's tree. German/Dutch Maximum fallbacks are corrected in 277. Six U+FFFD regressions introduced by #264 remain in fa/he/ja/ko/pl/uk: Persian Telegram folder-search copy, Hebrew “Enter fullscreen”, Japanese playlist label, Korean “Retry started”, Polish empty-file warning and Ukrainian “Opening image…”. None of these six catalogs contained U+FFFD at parent #263.
- **Source agent-log integrity:** commit 265's 158-line deletion and the literal truncation placeholder remain unresolved.
- **R2:** aggregate reservation manager, cross-session range-cache LRU, image/thumbnail pixel reservations and fMP4 bounds/streaming are the next implementation queue.
- **No tests were run during this documentation audit.** CI results above are sourced from the durable source handover, not rerun here.
- **Commits 285–522 remain unaudited (238 commits).**



## 285 — 65ca17168047a5b9f279b963c69d1b6d3110a6b4

**Message:** docs: record R1 baseline fixes and R2 cache design [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:34:29 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/65ca17168047a5b9f279b963c69d1b6d3110a6b4  
**Files:** .review/AGENT-LOG.md (documentation only).

### Code / documentation changes
This commit appends an R1-CI-2 implementation checkpoint and the proposed R2 aggregate-media-cache design to the source agent log. It records two code commits already made after run 481042: #283 preserves and restores the pre-existing Go runtime memory limit in startup tests; #284 splits the targeted race workflow so the remaining internal packages run separately from a verbose internal/app race invocation.

The log states that run 48104272784 had passing interim job groups for tests/frontend build, targeted race, Linux and Windows Wails, Android, browser contracts, static/vulnerability analysis and generated bindings. WebKit, macOS Wails and iOS were still queued. It explicitly avoids treating the run as a completed overall green result.

The R2 design section records the observed pre-change structure:
- Every new media session constructed its own blockCache.
- Video/audio sessions used a 64 MiB local cache and image sessions an 8 MiB local cache.
- The playback RangeReader and the session thumbnail reader shared that session-local cache.
- Media Service owns the session server and therefore provides a natural service/account ownership boundary for one aggregate cache.

The proposed implementation is one shared LRU byte cap for all sessions owned by a Media Service, passed through SessionOptions and retained until Service shutdown. An individual Session.Close must not clear the shared cache. The plan also preserves no-read-ahead for image sessions and calls for cross-session eviction, concurrency, shutdown, encrypted/protected-session, oversized-entry and account-isolation tests. The log cautions that a range-cache cap alone does not establish a whole-process memory limit.

### Root cause / motivation
This is a handover/design-record commit, not a code fix. Its purpose is to preserve the R1 evidence and define a concrete R2 architecture before implementing the shared cache and memory admission controls. The motivation is explicit in the appended design; the precise decision to use Media Service as the shared-cache owner is an architectural proposal supported by the source ownership model.

### Status
**Documentation checkpoint complete; implementation not changed by this commit.** It does not itself fix the per-session cache multiplication or add any memory reservations. R1 has useful interim passing evidence, but the three queued platform jobs prevent a full-matrix conclusion in the recorded snapshot.

### Classification
Documentation / architecture decision / CI handover.

### Pros
- Establishes the service lifetime as the cache lifetime and prevents a session from accidentally clearing data still used by other sessions.
- Enumerates practical concurrency, cache-pressure, shutdown and account-isolation cases before implementation.
- Separates a service-local cache cap from the broader process-wide memory-budget objective.

### Cons / risks
- The design remains a plan until later code commits wire it through every relevant session constructor.
- The CI status is an author-maintained snapshot; queued jobs are not passes.
- The design notes assume that the Media Service boundary captures all session creation paths; later inspection finds the external-media constructor still creates a session without the shared RangeCache option (#291). This is an integration gap, not a defect introduced by this documentation-only commit.

### Tests / CI
No code or tests changed. No local test execution is represented. The log records interim run 48104272784 and clearly leaves WebKit, macOS Wails and iOS unresolved.

---

## 286 — 2a0f03c14ca3e0cc349841f759d8bba32728033f

**Message:** feat: add process-wide memory reservation budget [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:36:10 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2a0f03c14ca3e0cc349841f759d8bba32728033f  
**Files added/modified:**
- backend/memorylimit/budget.go (new)
- backend/memorylimit/budget_test.go (new)
- backend/memorylimit/limit.go (modified)

### Code changes
Introduces a mutex-protected admission budget for transient TDrive-managed working sets.

The new Budget stores a byte limit, the currently reserved byte count and a change-notification channel. It exposes:
- NewBudget for independent budgets and tests.
- ProcessBudget for a package-level singleton used as the application process budget.
- Limit and Used for synchronized observation.
- SetLimit to change the ceiling and wake waiters.
- TryReserve for immediate, non-blocking admission.
- Reserve for context-cancellable waiting admission.
- Reservation.Release, guarded by sync.Once so repeated release calls do not decrement usage twice.

A request larger than the current total limit returns ErrReservationTooLarge immediately. A request that would fit in the total limit but not in the remaining capacity waits for a release or limit change, or returns the context error. Lowering the limit does not discard existing reservations; new admissions are expected to wait until usage falls below the new ceiling.

The process singleton starts with 70% of the desktop fallback memory value. Apply now sets the Go runtime soft memory limit to the full validated effective limit and sets ProcessBudget to 70% of that byte value. The comments describe the remaining 30% as headroom for runtime metadata and allocations not admitted through the budget. WebView, mpv and native decoders are explicitly outside both controls.

The new tests cover immediate admission/refusal, usage accounting, repeated release, context timeout, impossible requests, waking after limit increases, concurrent reservations, peak usage and leak-free release.

### Root cause / motivation
The R2 plan in #285 calls for one process-level admission mechanism so independent consumers can share a single ceiling instead of each assuming that its local cache or allocation allowance is available. This commit creates that mechanism and ties its ceiling to the same effective memory preference used by the Go runtime. The diff does not yet wire real media, image or thumbnail consumers into the budget; that integration begins in subsequent commits.

### Status
**Partially implemented.** The reservation primitive and the Apply-to-budget connection are present. At this commit, no media range-cache, image decode, thumbnail or fMP4 call site is yet reserving against ProcessBudget, so this is infrastructure rather than end-to-end memory protection.

There is also an unsigned-underflow defect in the first implementation: TryReserve compares against limit-used without first handling used greater than limit. Reserve uses the same subtraction. If SetLimit lowers the ceiling below already-held reservations, limit-used wraps as uint64 and may make a new reservation appear to fit. Commit #287 adds the missing used-greater-than-limit guards and a regression test; this commit must therefore be read as the initial implementation, not the final corrected budget logic.

### Classification
New feature / shared infrastructure / tests.

### Pros
- Gives different subsystems one common accounting domain instead of unrelated per-feature limits.
- Separates immediate admission from waiting admission and provides context cancellation.
- Makes Release idempotent, reducing accidental double-decrement risk.
- Preserves existing reservations when a setting is lowered rather than silently invalidating live owners.
- Aligns the admission ceiling with the selected effective memory preference and reserves headroom below the Go soft limit.

### Cons / risks
- Correctness depends on every consumer reserving before allocation and releasing on every success, error, cancellation and shutdown path.
- The singleton is process-local; it is not shared across separate OS processes. The source design relies on processlock to ensure GUI and daemon do not concurrently own the same account data directory.
- No FIFO/fairness policy is implemented for waiters. Repeated small reservations can potentially overtake a large waiter; no fairness guarantee is documented or tested.
- Existing reservations can temporarily exceed a newly lowered limit. This is intentional, but all new admissions must correctly reject or wait until usage falls.
- The initial subtraction-underflow bug described above is corrected only in #287.
- The 70% rule is an accounting policy, not a hard physical-memory cap. The Go runtime limit is soft, and native/WebView allocations remain outside it.

### Tests / CI
Adds unit and stress tests, but their presence does not prove execution. The commit carries [skip ci]. No local tests were run in this documentation audit.

---

## 287 — d682179c583f28a657a54661be5377cea55ba74f

**Message:** feat: share and budget media range cache  
**Author/date:** Deepesh J — 2026-12-08 16:40:15 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/d682179c583f28a657a54661be5377cea55ba74f  
**Files modified:**
- backend/media/cache.go
- backend/media/cache_test.go
- backend/media/raw_drive.go
- backend/media/service.go
- backend/media/session.go
- backend/media/session_cache_test.go
- backend/memorylimit/budget.go
- backend/memorylimit/budget_test.go
- backend/memorylimit/limit_test.go

### Code changes
This is the first consumer integration of the process-wide budget.

**Budget correction.** TryReserve and Reserve now explicitly reject admission while used exceeds the lowered limit before subtracting used from limit. A regression test lowers a budget below its current reservation, verifies TryReserve refuses, verifies a waiter remains blocked, releases the old reservation and verifies the waiter can then proceed. This fixes the unsigned-underflow issue introduced in #286.

**Budget-aware block cache.** blockCache gains an optional memorylimit.Budget pointer and a closed flag. Each cacheEntry can own a Reservation. The old constructor delegates to a new budget-aware constructor. A cache hit refuses after closure. On put, an existing key is removed, the local byte cap is enforced through LRU eviction, and the cache attempts TryReserve for the new block. If the global budget refuses, it evicts its own least-recently-used entries and retries; if it still cannot reserve, it declines to retain the new block. Removing an entry releases its reservation. clear marks the cache permanently closed, evicts all entries and releases all reservations.

**Service-level sharing.** Media Service creates one budget-aware cache using defaultRangeCacheBytes (64 MiB) and ProcessBudget. The normal Service.open path and raw-drive open path pass that same cache through SessionOptions.RangeCache. newSession uses the supplied shared cache when present; otherwise it retains its old per-session cache behavior. The image session's no-read-ahead configuration remains unchanged. Service.Close closes the server/sessions and then clears the shared cache.

**Regression tests.** Added tests cover cross-session LRU behavior, cache admission yielding to transient reservations, release on cache clear, refusal of writes after close, and two sessions using the same supplied cache. The Apply test now verifies the 70% budget tracks the validated effective limit and that an invalid zero setting does not mutate either limit.

### Root cause / motivation
#285 documents the problem: independent media sessions each had their own cache ceiling, allowing aggregate cache residency to grow with the number of sessions. The process-wide budget from #286 was not useful to range-cache memory until entries actually acquired and released reservations. This commit joins those two layers and moves ordinary service-owned sessions to one 64 MiB aggregate LRU. The stated design intentionally keeps cache lifetime with the Service, not with an individual session.

### Status
**Partially resolved.** The standard Media Service open path and raw-drive open path share the 64 MiB aggregate cache and charge resident blocks against ProcessBudget. The underflow correction also resolves the budget-limit-decrease bug from #286.

The integration is not complete across every constructor. The external-media path inspected in #291 calls newSession with Context and EnableVideoThumbnails but does not pass SessionOptions.RangeCache. It therefore retains the fallback per-session cache and is not covered by the service-owned aggregate LRU. This is an observable constructor-path omission in the reviewed sequence.

A further accounting caveat exists for concurrent reads: blockCache.get returns the cached byte slice after releasing the cache mutex. An active RangeReader.fetch can retain that slice while another cache operation evicts the entry and releases its reservation. The backing bytes remain referenced by the active caller even though the cache reservation has been returned. The implementation accounts cache residency, not outstanding read leases. The added tests verify residency/LRU totals but do not exercise an active read racing with eviction.

### Classification
New feature / memory-accounting integration / cache architecture improvement / bug fix for #286.

### Pros
- Replaces per-session cache multiplication with one Service-owned LRU limit for the normal and raw-drive session paths.
- Charges cached blocks to the same process budget used by future image, thumbnail and remux consumers.
- Allows transient work to displace cache entries instead of allowing cache residency to starve admitted transient work.
- Ensures individual session closure does not clear a shared cache; the Service owns final teardown.
- Preserves the existing standalone-session fallback for direct tests and callers that do not provide a shared cache.
- Adds explicit lifecycle and cross-session tests.

### Cons / risks
- The external-media constructor remains outside the shared cache path at #291, so the aggregate-cache guarantee is incomplete.
- A returned cache slice has no pin/lease protecting its reservation while a caller is still consuming it. Eviction can free accounting before the last reference is no longer live.
- The cache lock is held while entering the budget lock. No reverse lock path is visible in this change, but this lock-order assumption should remain explicit as more consumers are integrated.
- A cache that cannot acquire budget may evict its own contents and still fail to cache the new block. This preserves the memory ceiling but can reduce hit rate under sustained transient pressure.
- The tests establish logic in the diff, not successful race-detector execution.

### Tests / CI
The source agent log in #288 says this fourth code commit after run 481042 triggered run 48108843535. At the logged poll, eight job groups were in progress and WebKit, macOS Wails and iOS were queued. Later direct workflow/status lookups in this audit returned no run/check records; a completed CI conclusion could not be independently established. No local Go or race tests were run here.

---

## 288 — 4266234d0372767501a1dcef5e3ccfa40198fbbe

**Message:** docs: record R2 aggregate media cache implementation [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:42:18 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/4266234d0372767501a1dcef5e3ccfa40198fbbe  
**Files:** .review/AGENT-LOG.md (documentation only).

### Code / documentation changes
Appends a detailed implementation and validation checkpoint for #287. It records the process budget API, 70% Apply integration, Service-owned 64 MiB range cache, reservation ownership for cached blocks, LRU eviction, the closed-cache lifecycle and tests. It also records the unsigned-underflow correction to Reserve/TryReserve and the lower-limit regression test.

The new audit table covers cross-session residency, playback/thumbnail cache sharing, image no-read-ahead, budget pressure, lowered limits, shutdown, account scope, oversized blocks and lock ordering. It explicitly states that local Go/gofmt execution was unavailable in the GitHub-API-only environment.

The log records run 48108843535 at the then-current head. Generated bindings, Android, targeted race, static/vulnerability analysis, Windows Wails, tests/frontend, Linux Wails and Browser contracts were in progress; macOS Wails, iOS and WebKit were queued. It does not call any of these jobs passed at that poll.

### Root cause / motivation
Preserve the R2 integration facts and the CI trigger/poll state immediately after the shared-cache code commit. This is an audit/handover commit, not a new implementation.

### Status
**Documentation checkpoint complete; no runtime behavior changed.** The log is useful evidence of what the author believed had landed and what had been submitted to CI. Its assertions must still be checked against the actual diffs; the later external-media constructor audit exposes a coverage gap not called out in this log.

### Classification
Documentation / CI tracking / audit log.

### Pros
- Records the exact commit that triggered CI and distinguishes in-progress jobs from completed jobs.
- Enumerates cache lifecycle and lock-order assumptions, making later review easier.
- Calls out the limitation of API-only validation and does not claim local tests.

### Cons / risks
- A source-agent log is not independent verification of the implementation or CI.
- Its test matrix is a snapshot, not a durable final result.
- The audit table's broad phrase “every normal and raw-drive session” should not be generalized to external sessions; #291 shows a separate constructor still omits RangeCache.

### Tests / CI
No code changed. Run 48108843535 was in progress at the logged poll. The current audit could not retrieve a completed run conclusion or associated commit checks. No local tests were run.

---

## 289 — 220f142527467abc4227ed4c39d4f50c5741b14d

**Message:** feat: reserve memory for direct image display  
**Author/date:** Deepesh J — 2026-12-08 16:47:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/220f142527467abc4227ed4c39d4f50c5741b14d  
**Files modified:**
- backend/media/image_admission.go
- backend/media/image_preview.go
- backend/media/image_preview_test.go
- backend/media/session.go
- backend/media/types.go

### Code changes
The image admission helper now returns MIME type plus an estimated decoded-pixel byte count. A new imagePixelReservationBytes helper validates positive dimensions, checks uint64 multiplication overflow and estimates an RGBA surface at four bytes per pixel.

The viewer-image path now tries to reserve that estimate from ProcessBudget before allowing the original image to be served. If the original image is too large or its pixel reservation is refused, an explicit preview-enabled open may load a resized preview. The preview is validated as JPEG, checked against the preview edge/byte limits, assigned its own decoded-pixel estimate and admitted through a separate reservation. A failed preview reservation clears the preview bytes and returns ErrImageMemoryBudget. Context cancellation after reservation also releases the reservation and clears the preview.

Session gains an imageReservation field. Session.Close detaches and releases that reservation after clearing the session-owned preview data. The new error distinguishes memory-budget refusal from unsupported/invalid images and image-size refusal.

The new test constrains ProcessBudget, supplies an image whose original dimensions need more than the available budget and a small JPEG preview that fits, then verifies the preview is published with a reservation and that closing the session releases it.

### Root cause / motivation
The image admission flow already enforced metadata and pixel-size limits, but those limits did not coordinate decoded-image working sets with other process consumers. The R2 budget added in #286 can only arbitrate competing work when the image viewer participates. The commit also defines a lower-memory preview fallback for an image that is valid but too expensive to display at original dimensions. The rationale is inferred from the code and the #285 R2 design; the commit subject itself does not provide a separate incident description.

### Status
**Partially resolved.** Viewer-image opens now reserve a 4-byte-per-pixel estimate for the original surface or, when explicitly permitted, a smaller preview surface. The session retains the chosen reservation until close. The preview-generation decode itself is not budgeted by this commit's thumbnail generator; #290 adds a reservation around thumbnail decoding and closes that separate gap for the Generate path.

The reservation is an admission/accounting estimate. It does not directly cap allocations inside a WebView or native image decoder; the R1 memory-limit design explicitly excludes those external runtimes.

### Classification
New feature / memory-admission improvement / error-path handling / regression test.

### Pros
- Prevents opening an original image when the process budget cannot admit its estimated RGBA surface.
- Provides a bounded preview alternative instead of making every memory-pressure case a hard failure.
- Uses overflow-safe pixel-byte arithmetic and distinct error classification.
- Ties the reservation to Session lifetime and tests release on close.
- Keeps original file identity and metadata separate from the preview bytes served for viewing.

### Cons / risks
- Four bytes per pixel is an estimate, not a measurement of every decoder's peak allocations or format-specific temporary buffers.
- The reservation models a decoded surface in the Go process budget; browser/WebView/native decoder memory is outside the Go soft limit and cannot be guaranteed by this token.
- Holding the reservation until Session.Close is conservative and may retain budget while the viewer is idle.
- Preview generation is a separate allocation path; the decode step is not budgeted by this commit itself and requires the follow-up in #290.
- Fallback is gated by allowPreview. An open that does not opt into preview still fails when the original surface cannot be admitted.

### Tests / CI
Adds a focused preview-fallback/reservation-lifecycle test. The test is evidence of intended behavior, not proof it passed. No local tests were run in this audit; no completed CI result was independently verified for this commit.

---

## 290 — 496528d6fc8d51fbafd67e46d5f7fb8888f998dc

**Message:** feat: reserve thumbnail decode surfaces [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:50:06 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/496528d6fc8d51fbafd67e46d5f7fb8888f998dc  
**Files modified:**
- backend/thumbnail/generate.go
- backend/thumbnail/generate_test.go

### Code changes
Thumbnail.Generate now uses image.DecodeConfig first, validates positive dimensions and applies the existing 24-million-pixel decompression-bomb guard using division rather than an unchecked width-times-height product. It calculates the pixel count in uint64, checks multiplication by four for overflow, and calls ProcessBudget.TryReserve for the estimated RGBA source surface before image.Decode. Failure returns the new ErrMemoryBudgetExceeded without running the full decode. A defer releases the reservation on all return paths.

Tests cover three cases: a header-only 1024×1024 PNG rejected under a 1 MiB budget before full decode; a valid header with missing image data that passes DecodeConfig but fails full decode and releases its reservation; and successful decode/thumbnail generation releasing the reservation afterward.

### Root cause / motivation
#289 introduced a preview fallback that can invoke thumbnail generation when original-image admission is refused. Without a reservation around the thumbnail decoder, the fallback could itself perform a large unaccounted full decode. This commit extends the same process admission policy into the thumbnail generation function. The relationship to #289 is established by sequence and shared call path; no separate issue statement is included in this commit.

### Status
**Partially resolved.** The full-resolution source decode performed by Thumbnail.Generate now requires a reservation and releases it on failure or success. The accounting estimates one RGBA surface, whereas render allocates a destination RGBA image while the decoded source image remains live. The destination is no larger in pixel count than the source, but both buffers can coexist; for sources at or below the maximum edge they can be the same dimensions. The current reservation therefore does not explicitly account for both simultaneous image surfaces or JPEG output/encoder overhead. It is an improvement over unreserved decode, not an exact peak-heap bound.

### Classification
Memory-accounting improvement / bug prevention / tests.

### Pros
- Rejects an over-budget decode before allocating the full decoded image.
- Keeps the existing decompression-bomb pixel guard and makes multiplication overflow-safe.
- Uses defer for reservation release on all function exits.
- Covers both decode error and successful generation release behavior.

### Cons / risks
- One 4-byte-per-pixel reservation does not represent the simultaneous source plus destination RGBA allocations in render.
- JPEG encoder buffers and other decode/transform overhead are not separately charged.
- TryReserve is non-blocking: under pressure thumbnail generation fails with ErrMemoryBudgetExceeded rather than waiting for capacity.
- Tests exercise refusal and release semantics but do not measure actual peak memory or concurrent thumbnail pressure.

### Tests / CI
Adds refusal, failed-decode release and successful-generation release tests. The commit carries [skip ci]. No local tests were run here.

---

## 291 — 38fa785d29cdeb174fd09a4fcb19d2f15bef6704

**Message:** fix: reserve external image decode surfaces [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:51:52 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/38fa785d29cdeb174fd09a4fcb19d2f15bef6704  
**Files modified:**
- backend/media/external.go
- backend/media/external_access_test.go

### Code changes
The external-media image-open path now imports memorylimit and uses the updated admitImage return value. After constructing the external Session, it validates image metadata and obtains the estimated decoded pixel bytes. It then calls ProcessBudget.TryReserve. If reservation fails, it closes the unpublished Session and returns ErrImageMemoryBudget. On success it stores the reservation on session.imageReservation before publishing the session. The Session.Close behavior added in #289 releases it.

The new test builds a fake Telegram source with a JPEG fixture, opens it through OpenExternal, verifies a reservation is held while the session is active, closes the session and verifies the image reservation is released, then closes the Service and checks the remaining process-budget usage returns to baseline.

### Root cause / motivation
The direct viewer-image path was budgeted in #289, but external media opens use a separate OpenExternal constructor and therefore bypassed the viewer admission function. This commit applies the same pixel estimate and reservation to external image sessions. The commit subject and code support that path-specific gap as the motivation.

### Status
**Resolved for external-image pixel admission; broader external-session accounting remains partial.** External images now reserve their estimated decoded surface and release it with the Session. This path is intentionally strict: it does not invoke the preview fallback used by the ordinary viewer-image path, so insufficient budget rejects the external image.

A related integration gap remains: this OpenExternal implementation calls newSession with Context and EnableVideoThumbnails but does not pass SessionOptions.RangeCache. It therefore continues to receive newSession's fallback per-session range cache instead of the Service-owned aggregate cache added in #287. This observation is specific to the code at this commit; later commits may address it and must be checked in the remaining PR audit.

### Classification
Bug fix / feature parity / memory-accounting integration / regression test.

### Pros
- Closes the separate external-image open path that would otherwise bypass decoded-pixel admission.
- Closes an unpublished Session on budget refusal, avoiding a leaked session/server registration.
- Reuses the same pixel-size calculation and Session.Close release mechanism instead of creating a second accounting implementation.
- Tests reservation lifetime through external-media open and close.

### Cons / risks
- External image open has no reduced-preview fallback; it fails closed when the original surface cannot be admitted.
- External sessions still omit the shared range-cache option at this point, so the #287 aggregate cache coverage does not extend to this constructor.
- As with the ordinary viewer path, four bytes per pixel is a proxy; external/browser decoder allocations are not directly controlled by the Go budget.
- The test uses one fake external image and does not cover concurrent external opens or a budget-refusal/publish-failure race in a broader integration setup.

### Tests / CI
Adds a targeted external image reservation-lifecycle test. The commit carries [skip ci]. No local tests were run in this audit.

---

## 292 — b458d1c9cab80fa6ca95e105155890758414f074

**Message:** feat: cap and budget fMP4 media segments  
**Author/date:** Deepesh J — 2026-12-08 16:55:01 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/b458d1c9cab80fa6ca95e105155890758414f074  
**Files modified:**
- backend/media/hls.go
- backend/media/remux/fmp4.go
- backend/media/remux/fmp4_test.go
- backend/media/remux/stream.go

### Code changes
This commit adds bounded, budget-aware fragmented-MP4 segment construction and routes HLS delivery through the budget-owning API.

**Segment bounds and errors.** Introduces a 64 MiB maximum media-segment estimate, a fixed 4 KiB overhead allowance and 64 bytes per sample for box overhead. ErrSegmentTooLarge distinguishes segments exceeding the supported size from ErrMemoryBudgetExceeded, which identifies a process-budget refusal.

**Owned encoded result.** EncodedSegment holds the output byte slice and the set of memory reservations associated with it. Release returns those reservations exactly once using sync.Once. The caller is required to release after the bytes have been written to the consumer.

**Budgeted encoding.** MediaSegmentBudgeted uses the process budget. Its internal helper can accept a reservation already covering a source cluster range. It counts sample payload bytes, checks sample-size-field and uint64 overflow, adds fixed/per-sample overhead, and rejects an estimate above 64 MiB. It reserves an additional amount only when the estimated output is greater than the sourceBytes amount already reserved. A limitedSegmentBuffer pre-grows to the estimate and rejects any write that would exceed that estimate, so mp4ff cannot grow this output buffer past the admitted bound.

The legacy MediaSegment API remains and wraps MediaSegmentBudgeted, but releases the reservation before returning the byte slice. Stream.Segment similarly wraps SegmentBudgeted and releases before returning []byte. The explicit budget-owning Stream.SegmentBudgeted path reserves the source cluster range before reading samples, checks the planned range against the 64 MiB maximum, releases on read/empty-sample errors, and passes the source reservation into the encoder.

**HLS integration.** The HLS handler calls SegmentBudgeted, defers EncodedSegment.Release, and writes segment.Data. ErrSegmentTooLarge maps to HTTP 413; ErrMemoryBudgetExceeded maps to HTTP 503. This keeps the explicit reservation alive through the actual HLS write call.

**Tests.** Adds tests for the segment estimator's hard cap, a successful budgeted segment retaining its reservation until Release, refusal under an insufficient budget without leaking reservations, and the limited writer rejecting output beyond its admitted size.

### Root cause / motivation
The earlier R2 budget work covers caches and image working sets, but HLS remuxing can simultaneously hold source sample bytes and a newly encoded output buffer. The new path aims to bound a segment and reject it before uncontrolled buffer growth, while retaining the admission token through HTTP delivery. The motivation is inferred from this R2 memory-safety sequence and the code; the commit message itself does not describe a specific incident.

### Status
**Partially resolved; an important accounting gap remains in this implementation.** The segment-size cap and limited output writer bound the encoded buffer to the computed estimate, and the HLS path retains its reservation through writing. However, when a sourceReservation exists, the code treats sourceBytes as already reserved and reserves only max(0, estimatedBytes - sourceBytes). Source sample data and the encoded output buffer coexist during muxing. Accounting only the larger of the two values does not account for their combined live footprint. In the common case where the encoded estimate is no larger than the source range, the output buffer is allocated without an additional reservation. The added tests verify that some bytes are reserved and released; they do not assert that source plus output bytes are both charged.

The compatibility wrappers also release their reservations before returning []byte. HLS uses the explicit ownership API correctly, but other callers of MediaSegment or Stream.Segment can retain returned output after the reservation has already been released. This is a compatibility trade-off that means those wrappers do not provide reservation ownership for the returned slice.

### Classification
New feature / memory-safety improvement / API extension / error handling / tests.

### Pros
- Establishes a hard 64 MiB estimated segment bound and checks sample-size and arithmetic overflow.
- Prevents the output bytes.Buffer from growing beyond the estimate.
- Provides a release-once object so HLS can hold budget ownership through the write.
- Converts memory pressure and size refusal into distinct HTTP responses.
- Keeps old byte-slice APIs available while giving streaming callers an explicit ownership API.
- Adds targeted tests for limit enforcement and release behavior.

### Cons / risks
- Source-plus-output peak memory is under-accounted when the source reservation is passed: the code reserves a maximum, not the sum of simultaneously live source and encoded buffers.
- Legacy MediaSegment and Stream.Segment wrappers release before their returned bytes cease to exist; callers that retain those slices are no longer represented in ProcessBudget.
- The estimated fixed/per-sample box overhead is conservative by design but still an estimate. The limited writer fails closed if it is insufficient, which can reject a segment rather than dynamically growing under a new reservation.
- The 64 MiB estimate is per segment; other concurrently active consumers still compete for the same global budget, so a segment may return 503 even when it is within the size cap.
- Tests do not cover simultaneous source/output accounting, multiple concurrent HLS segment requests, a limit change during remux, or legacy-wrapper retention.

### Tests / CI
Adds estimator, reservation-lifetime, refusal/no-leak and hard-writer-limit tests. No local tests were run in this documentation audit. The Actions run recorded in #288 was still in progress at the time of its poll; later commit-level workflow/check lookups exposed no independently verifiable completed run for #292. Do not report this feature as CI-green based on these sources alone.

---

## Checkpoint after commit 292

- **Diffs reviewed and documented:** 292 / 522.
- **Last audited source SHA:** b458d1c9cab80fa6ca95e105155890758414f074.
- **Next source commit:** 8df0de20924b9f0652018dc649734f7e5ca9e266 (#293, fix: import errors in fMP4 budget tests [skip ci]).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits and 223 changed files.
- **R2 process budget:** #286 introduces the process-local Budget/Reservation API and ties it to 70% of the effective memory setting. #287 fixes unsigned underflow when existing usage exceeds a lowered limit. The process budget is infrastructure, not a hard physical-memory ceiling; Go's runtime limit is soft and WebView/native decoders remain outside it.
- **Range cache:** #287 moves the normal Media Service and raw-drive session paths to one service-owned 64 MiB aggregate LRU, with per-entry reservations and service-shutdown cleanup. The external-media path at #291 still omits SessionOptions.RangeCache, and active RangeReader reads do not pin an entry reservation after cache.get returns its byte slice.
- **Image / thumbnail:** #289 reserves estimated pixel bytes for original image display or an explicitly allowed preview; #290 adds pre-decode admission to Thumbnail.Generate; #291 applies image reservation to external Telegram media. These estimate a four-byte-per-pixel surface; the thumbnail renderer can hold source and destination surfaces concurrently, so the single reservation is not a full peak-working-set bound. External image opens reject on budget pressure rather than using the viewer preview fallback.
- **fMP4:** #292 adds a 64 MiB estimated segment cap, a limited output buffer, source-range admission and a reservation-owning encoded result used by HLS. The source-plus-output footprint is under-accounted when both coexist; legacy byte-slice wrappers release before the returned bytes leave the caller's ownership.
- **CI / tests:** #288 records run 48108843535 as in progress with several jobs queued. The current audit could not independently retrieve a completed run or commit checks. No tests were executed locally during this documentation session. Added tests are documented as additions, not independently passing results.
- **Outstanding PR #2 commits:** 293–522 remain unaudited (230 commits). Do not mark PR #2 complete.



## 293 — 8df0de20924b9f0652018dc649734f7e5ca9e266

**Message:** fix: import errors in fMP4 budget tests [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:56:37 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/8df0de20924b9f0652018dc649734f7e5ca9e266  
**Files modified:** backend/media/remux/fmp4_test.go.

### Code changes
Adds the standard-library errors import to the fMP4 remux test file. The immediately preceding #292 added tests that use errors.Is to compare segment-size and memory-budget failures against their sentinel errors. This import makes those assertions resolvable by the compiler.

### Root cause / motivation
The new #292 tests referenced errors.Is but the test file's import block did not include errors. This is a compile-only repair; it does not alter the segment encoder or memory-budget behavior.

### Status
**Resolved for the missing test import.** The test file now has the required package import. Whether the full package builds and tests pass is not established by this diff or by an independently retrieved CI result.

### Classification
Test/build fix.

### Pros
- Minimal and directly addresses the undefined package reference.
- Does not touch production code or the test assertions.

### Cons / risks
- It repairs only one import omission in the tests introduced by #292; it does not validate the earlier remux accounting design or prove that the tests pass.
- The commit is marked [skip ci], and no local test execution was performed in this audit.

### Tests / CI
No new tests; fixes compilation of existing new tests. No completed CI run or commit status was retrievable for this commit.

---

## 294 — a2456eb34bcdac563e79118864da41b2fbeb2cda

**Message:** fix: validate fMP4 source range sizes [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:57:48 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/a2456eb34bcdac563e79118864da41b2fbeb2cda  
**Files modified:**
- backend/media/remux/stream.go
- backend/media/remux/stream_test.go

### Code changes
The budgeted stream path no longer treats the planned source byte range as a scalar size. It passes the Range object to a new segmentRangeBytes helper. The helper validates the half-open source range:
- Start must be non-negative.
- End must be strictly greater than Start; empty and reversed ranges are rejected.
- The range length must not exceed the 64 MiB maximum media-segment limit.
- For accepted ranges it returns End-Start as uint64, which is then used for the source memory reservation.

The Stream.SegmentBudgeted flow now obtains the validated byte length before TryReserve. Invalid ranges fail as ErrSegmentTooLarge without reserving or reading. New table-driven tests cover a valid range, empty range, reversed range, negative start and a range one byte above the cap.

### Root cause / motivation
The #292 segment cap and source reservation need to validate the actual byte interval, not merely trust a presumed byte count. This commit makes the source-range admission check explicit and protects against malformed planner output (including invalid interval boundaries) before memory is reserved and samples are loaded. The specific defect is evidenced by the new helper and call-site replacement; the commit subject also states range-size validation.

### Status
**Resolved for source-range boundary validation in this call path.** The helper rejects negative/empty/reversed and over-cap intervals and converts only a valid interval into the reservation byte count. This closes a validation gap in the segment source admission path. It does not correct the separate #292 issue where simultaneously live source and encoded output allocations are not both charged.

### Classification
Bug fix / input validation / regression tests.

### Pros
- Validates the actual half-open range before admission and allocation.
- Rejects malformed planner ranges and oversized source extents before reading sample bytes.
- Converts a known-valid length into uint64 only after signed-boundary checks.
- Adds direct table-driven coverage for the important invalid interval classes.

### Cons / risks
- The validation is local to Stream.SegmentBudgeted; it does not prove every other caller that constructs a Range is validated.
- The test uses errors.Is, but the import is absent from this commit and is added in #295. Thus this commit's test file is temporarily missing a required import until the next commit.
- The source/output peak-accounting issue from #292 remains.

### Tests / CI
Adds TestSegmentRangeBytesValidatesBoundsAndCap. The new test currently references errors.Is without importing errors; #295 supplies that import. No local test execution or independently verified CI result is available.

---

## 295 — 9853ad821d5f1a8b95b5b909720cbf6552af9f25

**Message:** test: import errors for remux range assertions [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 16:59:02 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/9853ad821d5f1a8b95b5b909720cbf6552af9f25  
**Files modified:** backend/media/remux/stream_test.go.

### Code changes
Adds the standard-library errors import required by TestSegmentRangeBytesValidatesBoundsAndCap, introduced in #294. The test uses errors.Is to assert that invalid and over-cap source intervals wrap ErrSegmentTooLarge.

### Root cause / motivation
#294 added errors.Is assertions but omitted the corresponding import. This commit fixes that test-source dependency.

### Status
**Resolved for the missing test import.** It makes the range-validation test's sentinel-error assertion syntactically complete. It does not change range validation at runtime.

### Classification
Test/build fix.

### Pros
- Small, targeted repair with no runtime behavior changes.
- Keeps the stronger errors.Is assertion rather than weakening the test to string matching.

### Cons / risks
- No broader test or CI result is supplied by the commit.
- It is marked [skip ci]; the import fix must not be confused with proof that the validation tests passed.

### Tests / CI
No new tests; fixes the import for the #294 test. No local test execution or completed CI evidence was obtained.

---

## 296 — bc2ad26c680fd6ec715dd5148dc46727dae4ad54

**Message:** test: cover upload photo snapshot budget admission [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:00:39 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/bc2ad26c680fd6ec715dd5148dc46727dae4ad54  
**Files added:** backend/services/file/upload_memory_budget_test.go.

### Code changes
Adds tests for an upload-photo snapshot admission helper:
- The wait/release test constrains the process budget, reserves most of it, starts a request for a photo snapshot reservation in a goroutine, verifies it does not get admitted while capacity is unavailable, releases the initial reservation, then verifies the waiter wakes and receives a Reservation. It releases that result and checks that the budget is returned to zero.
- The skip test sets a smaller budget and verifies that a snapshot larger than the available total limit is treated as optional and skipped rather than returning an upload failure. It also verifies zero-size and over-maximum snapshot requests are skipped without error.

The diff adds only the test file; no helper implementation or upload integration is included in this commit.

### Root cause / motivation
The sequence is preparing admission behavior for optional immutable photo snapshots used by encrypted-upload derivatives. The tests define the intended distinction between temporary pressure (wait) and an impossible request (skip optional snapshot). At this commit the helper itself has not yet been introduced in the reviewed PR history; #297 adds it and wires it into the upload path.

### Status
**Test coverage proposed but the commit is not self-contained.** The test references reservePhotoSnapshot, which is introduced only by #297. Therefore the commit, taken by itself, leaves the package with an undefined helper until the implementation commit follows. Once #297 adds the helper, these tests have a target to exercise. The test's budget assertions also initially assume a zero baseline; #298 adjusts them to use the pre-existing process-budget usage.

### Classification
Test addition / staged feature test.

### Pros
- Captures both important admission outcomes: wait for temporarily occupied capacity and skip when the single requested snapshot can never fit.
- Verifies reservation release and absence of a budget leak.
- Makes the optional nature of photo snapshot preparation explicit without making the whole upload fail for an oversized optional copy.

### Cons / risks
- It precedes the helper implementation and is not independently buildable against its parent tree.
- It assumes ProcessBudget.Used starts at zero; that is fragile for tests sharing a process-global budget and is corrected by #298.
- It tests the helper contract, not end-to-end upload behavior or thumbnail derivative generation.

### Tests / CI
Adds two tests but does not add the function under test. The commit is marked [skip ci]. No local execution occurred; do not call these tests passing at this point in history.

---

## 297 — c7b16a519e5a728bf5bb1f808b4cd7b4c30a60b0

**Message:** feat: reserve immutable photo upload snapshots before copying [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:00:42 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/c7b16a519e5a728bf5bb1f808b4cd7b4c30a60b0  
**Files modified:** backend/services/file/upload_single.go.

### Code changes
The single-file upload path previously made an in-memory snapshot of eligible image files up to 30 MiB before the upload, without reserving that allocation against ProcessBudget. This commit moves the size threshold into maxPhotoSnapshotBytes and calls reservePhotoSnapshot(ctx, plaintextSize) before copying.

The new helper behaves as follows:
- Non-positive sizes and files above the 30 MiB snapshot ceiling are not snapshotted.
- It calls ProcessBudget.Reserve with the requested size.
- ErrReservationTooLarge means the snapshot can never fit under the current total budget; because the snapshot is optional, it returns an ordinary “not admitted” result and upload can proceed without the copy.
- Other errors, including context cancellation, are returned to the caller.
- On admission, uploadSingleWithObserver defers Reservation.Release, reads at most maxPhotoSnapshotBytes+1, checks that the resulting length exactly matches the earlier stat size, and defers clearing the snapshot bytes.
- The upload's source is switched to a bytes.Reader over the snapshot, ensuring the bytes transmitted and any optional image derivative are tied to one immutable copy rather than reopening a path that could have been replaced.
- After a successful encrypted upload, an observer implementing CapturePhotoSnapshot receives the exact snapshot for derivative processing.

### Root cause / motivation
The source comment says the user can replace the selected path while Telegram is uploading; later native decoding of that path could otherwise publish pixels unrelated to the bytes actually sent. The prior in-memory snapshot protects source identity but could create an unaccounted copy up to 30 MiB. This change admits the copy before allocation and preserves the immutable-source behavior when capacity is available.

### Status
**Partially resolved.** The upload snapshot allocation is now admitted before io.ReadAll, and the reservation is held through uploadSingleWithObserver's use of the snapshot. If a single snapshot can never fit, the optional copy is skipped and upload continues from the original open file descriptor. If capacity is only temporarily occupied, Reserve waits until capacity is released or the context is cancelled.

The commit itself omits the memorylimit import required by the new code. #300 adds that import. Thus, as committed, the implementation is not compile-complete until #300. The tests added in #296 also depend on this newly introduced helper.

### Classification
New feature / memory-budget integration / upload correctness improvement.

### Pros
- Reserves the immutable copy before allocating it.
- Preserves exact byte identity between the file uploaded and the source used for downstream derivative generation.
- Avoids making a valid upload fail solely because an optional snapshot is larger than the total process budget.
- Bounds snapshots to 30 MiB and verifies the source did not change size during copy.
- Propagates caller cancellation when waiting for memory.

### Cons / risks
- Temporary pressure can make upload wait for capacity because Reserve is blocking; only an impossible-to-ever-fit request is skipped immediately.
- When the reservation cannot fit and the copy is skipped, this commit does not provide immutable in-memory bytes to the derivative observer. The ordinary upload continues, but the optional local snapshot-based derivative path is absent.
- The reservation is a byte-count estimate for the snapshot and does not represent additional copies made by downstream observers or worker queues; the outer backup path has its own rendition admission/ownership lifecycle.
- Missing memorylimit import makes this commit compile-incomplete until #300.
- The helper's contract is unit-tested by #296, but those tests have not been independently executed in this audit.

### Tests / CI
No test files changed in this commit; it implements the function tested by #296. The commit is marked [skip ci]. No local tests or completed CI result were verified.

---

## 298 — f4bd3117a84c8126f5497ba2404372dd9ba884ac

**Message:** feat: reserve Telegram download buffers before allocation  
**Author/date:** Deepesh J — 2026-12-08 17:02:26 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/f4bd3117a84c8126f5497ba2404372dd9ba884ac  
**Files modified:**
- backend/services/file/upload_memory_budget_test.go
- backend/tgclient/download.go
- backend/tgclient/download_test.go

### Code changes
**Telegram block downloads.** Both document-download modes now participate in ProcessBudget before allocating their reusable transfer buffers:
- In parallel mode, each worker calls ProcessBudget.Reserve for one downloadBlockBytes buffer before make. The Reservation is held for that worker's loop and released when the worker exits. A failed/cancelled reservation returns an error through errgroup and cancels sibling workers.
- In streaming mode, the function reserves one downloadBlockBytes buffer before make, holds it across ordered block reads/writes and releases it on every return path.
This accounts for the reusable internal download buffers, not the caller's destination/writer storage. The stream path wraps reservation failures with context identifying the download stream buffer.

**Tests and baseline handling.** The photo snapshot budget tests from #296 are changed to capture previousUsed and set their temporary limit relative to that baseline; after releasing their own reservation they assert usage returns to previousUsed rather than zero. This avoids assuming the process-global budget is unused before a test starts.

The new download tests verify that the stream read callback is not invoked until the buffer reservation exists, that output bytes match the source, that the reservation is released afterward, and that an impossible reservation fails before the read callback is called and leaves budget usage unchanged.

### Root cause / motivation
Telegram download code allocated fixed-size per-worker or per-stream byte buffers without participating in the new process-wide memory budget. Under concurrent downloads, the sum of those buffers could therefore bypass the admission limit. The commit charges one fixed-size buffer for each worker and one for the sequential stream case. The budget test baseline adjustment addresses tests that share the process singleton and therefore must preserve pre-existing usage.

### Status
**Partially resolved.** The two internal buffer-allocation paths reserve before allocation and release through defer. The new stream tests cover admission-before-read and refusal/no-leak behavior. Parallel worker reservation is implemented but the new test coverage shown in this commit focuses on the sequential stream path; no parallel contention or worker-cancellation test is added here.

The commit introduces tests that refer to memorylimit and io.Discard but does not add those imports to download_test.go; #300 supplies them. The test file is therefore compile-incomplete at this intermediate commit. The production download.go import is added here.

### Classification
New feature / memory-budget integration / test coverage / test isolation improvement.

### Pros
- Reserves each worker buffer before allocating it, so concurrent block workers are charged independently.
- Uses context-aware Reserve, allowing cancellation while waiting for memory.
- Reuses one buffer per worker/stream rather than reserving per downloaded block.
- Defer releases reservations on success and error.
- Tests verify no read begins when a buffer can never fit, and that the normal stream returns to its pre-existing budget baseline.
- Baseline-relative tests are safer with a process-global accounting singleton.

### Cons / risks
- Parallel mode's aggregate reservation grows with the worker count; it may block or fail when the configured budget cannot support all workers. That is the intended behavior, but no adaptive worker-count reduction is introduced.
- The full fixed-size block is reserved even when the final block is shorter; this is conservative and may temporarily hold more budget than the bytes actually used for the final read.
- The tests added here do not exercise parallel mode, multiple simultaneous downloads or errgroup cancellation after one worker fails.
- The test file lacks imports until #300, so this intermediate commit is not build-complete.
- The budget tracks the downloader's temporary buffer, not allocations inside the transport/client implementation or the caller-owned destination.

### Tests / CI
Adds stream admission, refusal and release tests; also updates photo snapshot tests to preserve existing global-budget usage. The commit is not marked [skip ci], but direct workflow, push-run, pull-request-run and commit-status lookups returned no records during this audit. No local tests were run and no completed CI conclusion is verified.

---

## 299 — ebcfed8328af1e0b7da9cf0a813fad9ca99c59bc

**Message:** test: use io.Writer for download stream budget test [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:02:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/ebcfed8328af1e0b7da9cf0a813fad9ca99c59bc  
**Files modified:** backend/tgclient/download_test.go.

### Code changes
Changes the output used by TestDocumentDownloadReservesBufferBeforeReadAndReleasesAfterward from a fixed byte-slice writerAtBuf to bytes.Buffer. The production documentDownload.stream signature accepts io.Writer and calls Write; writerAtBuf only implements WriteAt. bytes.Buffer implements io.Writer, so the test now exercises the intended streaming interface rather than passing a type that does not satisfy the method contract. The assertion compares out.Bytes() with the source data.

### Root cause / motivation
The test added in #298 passed writerAtBuf to a function that requires io.Writer. The helper shown in the test file implements only WriteAt and is intended for the parallel download path. This is a test fixture/interface mismatch, not a production download bug.

### Status
**Resolved for the test writer mismatch.** The streaming-budget test now supplies a valid io.Writer. The missing io and memorylimit imports are still not added in this commit; #300 completes those imports.

### Classification
Test fix / interface-contract correction.

### Pros
- Uses a standard library writer that matches the production stream method exactly.
- Makes the output comparison explicit by reading the Buffer contents.
- Keeps the WriterAt helper available for tests of the parallel path.

### Cons / risks
- Does not add new production coverage beyond making the #298 test compile against the io.Writer API.
- The test remains import-incomplete until #300.
- No evidence that the test was executed successfully is included.

### Tests / CI
Updates one test fixture; no new test case. Marked [skip ci]. No local test run was performed.

---

## 300 — 2e2bce10e50497464b910e950111d9e85519b40d

**Message:** fix: import memory budget in upload and download tests [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:05:45 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2e2bce10e50497464b910e950111d9e85519b40d  
**Files modified:**
- backend/services/file/upload_single.go
- backend/tgclient/download_test.go

### Code changes
Adds the missing memorylimit import to upload_single.go for the ProcessBudget reservation helper introduced in #297. Adds io and memorylimit imports to download_test.go for io.Discard, ProcessBudget and Reservation usage introduced in #298 and adjusted in #299.

This is a compile/import repair across both new R2 integration areas. No function bodies, conditions, tests or runtime behavior change.

### Root cause / motivation
The implementation in #297 referenced memorylimit without importing the package. The download tests introduced by #298 referenced io.Discard and memorylimit without importing those packages. #299 corrected the writer type but did not add the missing imports. This commit completes those dependencies.

### Status
**Resolved for the identified missing imports.** The upload snapshot reservation implementation and download test code now have their required imports. It removes the visible compile blockers introduced in #297/#298/#299, but a successful Go build/test run is not independently established by this commit.

### Classification
Build fix / import repair.

### Pros
- Repairs all missing imports identified in the upload snapshot and download budget files.
- Leaves the actual admission behavior and tests unchanged.
- Restores source-level compile completeness for those references.

### Cons / risks
- Import fixes alone do not establish package build success or behavioral correctness.
- The commit is marked [skip ci]; no CI success is demonstrated.
- Parallel download admission remains less directly tested than the sequential stream path.

### Tests / CI
No tests added or executed. No local test execution or completed CI result was independently verified for this commit.

---

## Checkpoint after commit 300

- **Diffs reviewed and documented:** 300 / 522.
- **Last audited source SHA:** 2e2bce10e50497464b910e950111d9e85519b40d.
- **Next source commit:** 0d0b824c9f0fedbe3338f692518670d465c660e8 (#301, feat: reserve memory before native and portable thumbnail decoding).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **R2 expansion:** #293 and #295 repair missing errors imports from the fMP4 tests; #294 validates the source byte interval before remux admission; #296 defines the optional photo snapshot admission contract in tests; #297 adds a process-budget reservation before copying immutable image upload snapshots; #298 reserves fixed-size Telegram download buffers in parallel and sequential modes; #299 corrects the new stream test's writer type; #300 completes the missing imports.
- **Intermediate commit quality:** #296's tests precede the helper in #297; #297 omits its memorylimit import; #298's download tests omit io and memorylimit imports; #299 corrects the io.Writer fixture; #300 repairs the missing imports. These are historical build-incomplete states, not silently treated as if the follow-up fixes were already present.
- **Photo snapshot behavior:** snapshot bytes up to 30 MiB are optional; impossible-to-fit copies are skipped and upload falls back to the opened source file, while temporary pressure waits through Reserve until capacity or cancellation.
- **Download behavior:** each parallel worker reserves one download block buffer before allocation; sequential streaming reserves one. New tests cover stream admission/refusal/release and baseline-relative budget accounting, but no direct parallel-worker contention/cancellation test was added in this batch.
- **Remaining accounting limits:** previously documented external-session shared-cache omission, cache read-lease gap, thumbnail source/destination surface undercount and fMP4 source-plus-output undercount remain open unless later commits explicitly fix them.
- **CI/testing:** #298 is the only commit in this batch without [skip ci], but this audit's push/pull_request workflow-run lookups and commit-status lookup returned empty results. No local Go tests were run. Do not report this batch CI-green.
- **Remaining PR #2 commits:** 301–522 remain unaudited (222 commits). Do not mark PR #2 complete.



## 301 — 0d0b824c9f0fedbe3338f692518670d465c660e8

**Message:** feat: reserve memory before native and portable thumbnail decoding  
**Author/date:** Deepesh J — 2026-12-08 17:08:37 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/0d0b824c9f0fedbe3338f692518670d465c660e8  
**Files modified:**
- backend/thumbnail/generate.go
- backend/thumbnail/local.go
- backend/thumbnail/local_android.c
- backend/thumbnail/local_android.go
- backend/thumbnail/local_apple.c
- backend/thumbnail/local_apple.go
- backend/thumbnail/local_portable.go
- backend/thumbnail/local_test.go
- build/android/app/src/main/java/com/wails/app/GalleryImage.java

### Code changes
This extends image-memory admission from the portable Generate path to local-file, memory-backed, native and Go thumbnail generation.

**Shared pixel reservation helper.** Adds maxNativeSourcePixels (200 million) and reservePixelSurface(width, height). It rejects non-positive dimensions, checks the width × height × 4 calculation for overflow, enforces the native source pixel ceiling, and calls ProcessBudget.TryReserve for a four-byte-per-pixel estimate. Generate now calls this helper and delegates the actual image decode/render/JPEG encoding to generateDecoded. The helper is deliberately split so callers that already hold a source-pixel reservation can call generateDecoded without reserving the same source a second time.

Generate itself retains its existing 24-million-pixel portable/Go decode guard before reservation. The broader 200-million-pixel bound is for native sampled-decode admission; it does not mean the portable decoder can decode a 200 MP image.

**Local reader and file handling.** GenerateLocal now captures the incoming reader position immediately and restores it on return. For an os.File source it checks that the file is regular, has a non-negative size and is no larger than localSourceLimit (30 MiB). It first asks the platform-native backend for dimensions. If metadata is available, it reserves the pixel surface before invoking the native sampler on the file path. This lets ImageIO/BitmapFactory sample directly from the pinned file without first copying the compressed file into a Go byte slice. If the native path is unavailable/not handled, that reservation is released before the fallback path proceeds.

**Reader-backed / decrypted sources.** For sources that need to be read into memory, GenerateLocal seeks to the end to obtain a stable compressed length, checks the 30 MiB source bound and overflow-checks a two-copy compressed-byte reservation. It obtains that reservation before io.ReadAll because Go retains the raw snapshot and Android JNI may create another byte-array copy. It verifies the number of bytes read still equals the measured source length, checks cancellation, probes native dimensions if available or falls back to image.DecodeConfig, and then takes a separate pixel reservation before calling a native decoder or generatePortableLocalReserved. Both reservations are released on every return path, and the original reader position is restored.

**Apple native metadata.** The Apple C layer adds ImageIO metadata-only dimension probes for local paths and in-memory data. It reads pixel width/height from CGImageSource properties, rejects invalid or over-200-million-pixel dimensions, and releases CoreFoundation objects. The Go wrapper maps the native result into known dimensions / unsupported-native-probe / ErrTooLarge outcomes.

**Android native metadata.** The Android JNI layer binds a new Java GalleryImage.dimensions method. It uses BitmapFactory.Options.inJustDecodeBounds, so the metadata probe does not allocate a Bitmap. The C bridge obtains the two dimensions, checks the same 200-million-pixel cap and returns a status code. Go wrappers support path and encoded-byte sources. If the JNI binding is unavailable, the helper reports dimensions as unknown so the caller falls back to the Go metadata/decode path. A non-cgo/portable stub supplies the new symbols on other builds.

**Portable fallback.** The old platform-specific source pixel policy is factored into checkPortablePixelLimit: desktop retains maxSourcePixels, while Android/iOS portable decoding retains the 2-million-pixel ceiling. generatePortableLocal reserves the decoded source surface and calls generatePortableLocalReserved; GenerateLocal can call the reserved form when it already owns that reservation, avoiding double charging.

**Tests.** Adds ProcessBudget refusal tests for GenerateLocal and Generate. The Apple native-source test raises the budget to a test-specific allowance before asserting that a 25 MP decrypted in-memory JPEG uses sampled native decoding without writing a plaintext temporary file. Existing tests continue to cover reader-position restoration, orientation and metadata behavior, native file handling, cancellation and unsafe source rejection.

### Root cause / motivation
The preceding thumbnail reservation work (#290) covered Thumbnail.Generate, but GenerateLocal has distinct paths: native file samplers, decrypted reader-backed bytes, JNI copies and portable decoding. Those paths could allocate compressed copies or decoded pixel buffers without first joining ProcessBudget. The commit adds dimension probing before decoder allocation and separately charges compressed and decoded working sets. The source comments and actual new call paths support this motivation.

### Status
**Partially resolved.** Native file, native byte and portable/Go decode paths now attempt admission before their principal compressed-copy and pixel-surface allocations. The source-length stability check and reader-position restoration protect the local reader contract. The new Android and Apple metadata calls give the code dimensions without allocating the decoded bitmap.

The budget remains an estimate, not an exact peak-heap cap. The pixel reservation models one full four-byte-per-pixel source surface. Portable Go rendering can also allocate a destination RGBA surface while the decoded source remains live; native samplers and encoders can have additional output/temporary allocations. The earlier #290 dual-surface concern is therefore not fully closed by this refactor. The compressed-byte reservation is an explicit two-copy estimate for reader-backed/JNI input; the direct native file path avoids those Go/JNI compressed copies.

### Classification
Memory-budget feature / native thumbnail improvement / portability change / test addition.

### Pros
- Moves admission before the full source read and before native/Go pixel decoding.
- Avoids an unnecessary compressed source copy for supported native file-path decoding.
- Uses metadata-only ImageIO and BitmapFactory probes rather than decoding just to discover dimensions.
- Separates already-reserved decode helpers to avoid double-reserving across GenerateLocal and Generate.
- Preserves source reader position, bounds compressed input, checks size stability and honors context cancellation.
- Keeps platform-specific native support behind build tags and provides non-native stubs.

### Cons / risks
- A four-byte-per-pixel source estimate does not charge all simultaneous transform/output/encoder allocations.
- Native metadata and decoder behavior is platform-specific. The audit did not build Apple or Android cgo targets locally.
- A native dimension probe that cannot determine dimensions falls back to the Go path; unsupported/unknown formats still depend on the registered Go decoders.
- ProcessBudget is still a logical admission counter, not a limit on OS/native/JVM/ImageIO allocations.
- The new local tests mutate the process-global budget and restore the previous limit. They are not synctest tests, but future tests that call ProcessBudget from a synctest bubble need isolated budgets; #306–307 address this broader testing constraint elsewhere.

### Tests / CI
Adds tests for process-budget refusal and updates the Apple native sampled-source test. The code commit triggered run 48114686186. The source reviewer record in #306 later identifies a fatal synctest-related test failure in that run; the source agent log at #302 initially recorded most jobs as in progress and queued. Direct workflow-run and commit-status lookups in this audit returned no results. No local Go/Android/Apple tests were run.

---

## 302 — 1515d0b4e888a84946db59e0093fc94a8befeab7

**Message:** docs: record fMP4 CI closeout and thumbnail budget work  
**Author/date:** Deepesh J — 2026-12-08 17:10:12 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/1515d0b4e888a84946db59e0093fc94a8befeab7  
**Files modified:** .review/AGENT-LOG.md (documentation only).

### Code / documentation changes
Appends the R2 fMP4 CI closeout and thumbnail admission implementation summary to the source agent log.

It records run 48111887705 at the #292 head b458d1c9. Tests/frontend, static analysis, targeted race, Linux Wails and Windows Wails failed on the same compile-time misuse of Plan.Bytes (the field is a Range, not an integer) and a missing errors import in fmp4_test.go. Android also reported that the NDK build could not find android/log.h; the log explicitly leaves it unresolved whether that is a runner/NDK configuration problem or reproducible source/toolchain issue. Browser contracts, WebKit, generated bindings, iOS, macOS Wails and Windows Store jobs were cancelled after the run was superseded. The log identifies later compile-fix commits #294, #293 and #295.

It also records run 48113402929 at #298's code head as cancelled/superseded, without claiming any passing jobs.

The remainder documents #301's thumbnail reservation architecture: shared reservePixelSurface, generateDecoded for caller-held reservations, compressed-source reservation before ReadAll, native ImageIO/BitmapFactory metadata probes, portable platform-specific pixel limits, reader position restoration, two compressed-copy accounting for byte-backed/JNI sources, and tests. It records run 48114686186 as in progress at the 17:09 UTC poll, with eight job groups in progress and WebKit/macOS/iOS queued.

### Root cause / motivation
This is an append-only engineering/CI handover record. It preserves the failures that blocked the previous fMP4 head and documents the intended design and validation state of the new thumbnail-budget commit. It does not itself change production behavior.

### Status
**Documentation checkpoint complete; no runtime fix in this commit.** The compile failures described for run 48111887705 are followed by code corrections in earlier commits #293–295, which are already documented. The NDK android/log.h failure remains explicitly unclassified in this record. Run 48114686186 is not recorded as green here; the later reviewer note in #306 identifies a fatal process-budget/synctest failure in its Tests/frontend job.

### Classification
Documentation / CI closeout / implementation handover.

### Pros
- Records named failing job groups and the actual compile errors instead of only saying CI failed.
- Separates the NDK include-path issue from confirmed Go compile errors.
- States which jobs were cancelled and does not turn cancellation into PASS.
- Documents the native and portable thumbnail paths and their reservation ownership.

### Cons / risks
- This is the source agent's report, not independent CI API verification. Current direct workflow/status lookups did not retrieve run records.
- The 17:09 status is a timestamped snapshot; later reviewer evidence supersedes the apparent in-progress state for at least one job.
- The Android NDK missing-header cause is not diagnosed in this commit.
- The source log remains an agent-maintained audit artifact; its claims should be compared with actual diffs and review notes.

### Tests / CI
No code/test changes. The recorded 48111887705 matrix was red/cancelled as above; 48113402929 was cancelled; 48114686186 was in progress at the logged poll. No test is claimed to pass solely because this document lists it.

---

## 303 — 329c2cfc5a7989fcc683cd8cf2b197ebec96a909

**Message:** fix: isolate upload budget tests from global process budget  
**Author/date:** Deepesh J — 2026-12-08 17:11:50 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/329c2cfc5a7989fcc683cd8cf2b197ebec96a909  
**Files modified:**
- backend/services/file/upload_memory_budget_test.go
- backend/services/file/upload_single.go

### Code changes
The upload memory-budget unit tests stop mutating ProcessBudget. Each test now creates a standalone memorylimit.NewBudget with a deterministic limit (1024 or 256 bytes), passes that budget to reservePhotoSnapshotWithBudget, and asserts the isolated budget returns to zero after the reservation is released. This removes the previous test's dependency on process-global prior usage and its SetLimit/t.Cleanup restoration.

Production upload_single.go introduces reservePhotoSnapshotWithBudget(ctx, budget, size). It validates the optional snapshot size, rejects a nil budget explicitly, and calls the supplied budget's blocking Reserve. ErrReservationTooLarge still means an optional snapshot that cannot fit under the total limit is skipped; other errors propagate. The existing reservePhotoSnapshot(ctx, size) wrapper is retained and delegates to the helper with ProcessBudget, so production call sites continue using the process singleton at this point.

### Root cause / motivation
The process budget is a singleton with mutable shared limit and notification state. Tests that change it can interfere with each other and, as the next reviewer note #306 explains, can interact badly with testing/synctest bubbles when signal operations happen from a different bubble. The isolated helper lets unit tests test reservation semantics without changing global process state.

### Status
**Partially resolved.** The two upload budget unit tests are isolated from ProcessBudget and no longer change its limit. However, actual upload code still uses the reservePhotoSnapshot wrapper that delegates to ProcessBudget. Therefore the separate RunImport photo-upload path exercised inside a synctest bubble is not yet injectable at this commit. #307 adds a Service-level test seam and changes uploadSingleWithObserver to use it. This commit is a partial test-isolation improvement, not the complete synctest repair.

### Classification
Test-isolation bug fix / testability refactor / budget helper API.

### Pros
- Unit tests use independent budgets and no longer depend on global prior usage.
- The helper supports deterministic capacity/cancellation tests and can be reused with a bubble-local budget.
- Nil budget is handled explicitly rather than panicking.
- Production behavior remains backward-compatible through the wrapper.

### Cons / risks
- The production wrapper still binds to ProcessBudget; any test or call path that reaches it from synctest remains exposed.
- The wrapper becomes unused after #307 redirects production calls to reservePhotoSnapshotWithBudget; #308's static-analysis record reports U1000, and #309 later removes it.
- This is helper-level testability, not end-to-end confirmation of safe cross-bubble budget ownership.

### Tests / CI
Changes two existing tests to use NewBudget. The commit is marked [skip ci]. No local Go tests were run in this audit.

---

## 304 — 607831786c23cd1200c7d4af38ae93df51e69e0e

**Message:** feat: reserve preview download working sets  
**Author/date:** Deepesh J — 2026-12-08 17:12:36 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/607831786c23cd1200c7d4af38ae93df51e69e0e  
**Files modified:**
- backend/services/file/download.go
- backend/services/file/preview_memory_budget_test.go (new)

### Code changes
PreviewFile now participates in ProcessBudget for the overlapping allocations involved in downloading a file, optionally decrypting it and constructing the base64 preview payload.

After reading Telegram metadata and looking up encryption metadata, PreviewFile checks both the stored/ciphertext size and plaintext size against the existing preview payload limit. It then calls reservePreviewFileWorkingSet(ProcessBudget, doc.Size, plaintextSize) before obtaining the encryption key and before starting the download. A request that cannot be reserved returns the existing errPreviewTooLarge feedback. The reservation is held across the download, decryption and payload construction and released on return.

The new previewFileWorkingSetBytes helper computes an estimate using:
- Twice the stored/ciphertext size to allow for the source buffer and buffer capacity/growth headroom.
- Twice the plaintext size for the plaintext buffer and its capacity/growth headroom.
- The estimated base64-encoded plaintext/output size.
- A fixed 1 MiB allowance for other overlapping working-set overhead.

All arithmetic is checked for uint64 overflow, and non-positive or over-payload-limit input sizes are rejected. reservePreviewFileWorkingSet uses TryReserve, not Reserve: if capacity is temporarily occupied, the optional preview fails immediately rather than waiting behind media cache entries or other work.

The download callback no longer copies the completed attempt buffer with append(downloaded[:0], attempt.Bytes()...). It assigns downloaded = attempt.Bytes(), avoiding a second copy of the downloaded payload. The worker-local bytes.Buffer is safe to leave because the returned slice keeps its backing array alive.

The new tests verify the working-set formula, invalid/over-limit rejection, successful admission and idempotent release, and refusal without a reservation when the budget is too small.

### Root cause / motivation
Before this commit, PreviewFile could simultaneously hold downloaded ciphertext, decrypted plaintext, and a base64 output string without reserving those overlapping allocations. The new formula explicitly accounts for their coexistence and buffer-growth capacity. This brings another potentially large file-preview path under the R2 admission policy.

### Status
**Partially resolved.** The operation now reserves a conservative estimated working set before download/decryption/output construction and avoids one redundant ciphertext copy. It does not provide an exact heap measurement or guarantee that every allocation made by cryptographic, buffer, Wails or frontend code is covered.

There is also a lifetime boundary worth preserving in follow-up review: the reservation is deferred inside the withPreviewSession callback, while PreviewPayload.DataBase64 is returned to the caller after that callback completes. Thus the charge protects construction of the payload, but does not remain attached to the returned Go string for any later retention/serialization lifetime. Native/Wails/frontend copies remain outside the Go budget.

The non-blocking admission path maps any TryReserve refusal (including temporary contention where the requested amount might fit after other reservations are released) to ErrReservationTooLarge and then to errPreviewTooLarge. That deliberately avoids waiting, but can present temporary memory pressure to the user as a file-size failure.

### Classification
New feature / memory-admission improvement / download optimization / tests.

### Pros
- Charges the combined ciphertext, plaintext and base64-building working set before the full transfer begins.
- Includes buffer capacity headroom and a fixed overhead allowance rather than accounting only len(data).
- Uses checked arithmetic and rejects invalid/oversized input early.
- Avoids an additional full ciphertext copy after Telegram download.
- Fails quickly on memory pressure because preview is optional and should not stall indefinitely.
- Uses an isolated NewBudget in helper tests rather than changing the process singleton.

### Cons / risks
- The formula is an estimate; actual buffer growth and crypto implementation behavior may differ.
- Returned PreviewPayload.DataBase64 outlives the callback's reservation; its later Go/Wails/frontend lifetime is not covered by that token.
- Temporary contention is reported through the existing "file too large" error path, conflating memory pressure with file size.
- The fixed 1 MiB overhead is a policy allowance, not a measured maximum for every platform or MIME type.
- No integration test in this commit exercises concurrent previews contending with range-cache/image reservations.

### Tests / CI
Adds four helper-level tests for estimate, invalid inputs, accounting/release and capacity refusal. The commit is marked [skip ci]. No local Go tests were run.

---

## 305 — 2f2f0f2f9788efa9bd707700408cf7769b87d02b

**Message:** fix: make process budget notifications synctest-safe [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:13:55 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2f2f0f2f9788efa9bd707700408cf7769b87d02b  
**Files modified:**
- backend/memorylimit/budget.go
- backend/memorylimit/budget_test.go

### Code changes
Replaces Budget's generation-channel notification mechanism with sync.Cond:
- Budget removes the changed channel and stores a *sync.Cond associated with its mutex.
- NewBudget initializes the condition variable.
- Reserve registers a context.AfterFunc callback that locks the budget and broadcasts on cancellation, then waits in a loop with Cond.Wait while there is insufficient capacity.
- SetLimit and Reservation.Release continue to signal all waiters through notifyLocked, now implemented as Cond.Broadcast.
- condLocked lazily creates the condition if a zero-value Budget is used.
- The old ProcessBudgetLimitChangeAcrossSynctestBoundary test is added. It changes the process singleton's limit inside synctest.Test and restores the prior limit outside the bubble.

The commit comment says a sync.Cond can safely be signalled across testing/synctest bubble boundaries. That assertion is incorrect and is explicitly challenged by #306.

### Root cause / motivation
Run 48114686186 exposed fatal error: close of synctest channel from outside bubble in Budget.notifyLocked when SetLimit signalled the process-wide budget. The intent here is to replace closing/recreating the changed channel with a condition variable and context-triggered Broadcast so cancellation can wake waiters without a channel close. The reviewer later establishes that this does not remove the cross-bubble synchronization restriction.

### Status
**Not fixed; attempted synchronization refactor is incomplete and the safety claim is wrong.** The Go testing/synctest isolation rule quoted in #306 says a goroutine in a bubble blocked on Cond.Wait cannot be woken from outside that bubble without a fatal error. The commit's new test only changes the process budget inside a bubble and restores it outside; it does not establish that a waiter blocked inside a bubble can safely be notified externally.

Commit #307 corrects the comment, removes the cross-bubble test and instead creates a NewBudget and its waiter/signals wholly inside a synctest bubble. It also injects an isolated budget into the affected upload test path.

### Classification
Attempted bug fix / synchronization refactor / test addition; later reviewer identifies a regression in the correctness claim.

### Pros
- sync.Cond provides a conventional broadcast mechanism for multiple waiters.
- Reserve now checks ctx.Err in the admission loop and uses a cancellation callback to wake a blocked waiter.
- The refactor centralizes waiter notification through notifyLocked.

### Cons / risks
- The core cross-bubble synctest issue is not solved by changing channels to Cond.Broadcast.
- context.AfterFunc introduces a signalling goroutine; its execution context must obey the same bubble ownership restriction when the Budget has a waiter inside a synctest bubble.
- The added test gives false confidence because it does not place a waiter on the condition variable and then signal it from outside.
- The comment is factually incorrect according to the reviewer-cited synctest isolation rule.
- The commit is [skip ci]; no execution evidence validates the new test.

### Tests / CI
Adds TestProcessBudgetLimitChangeAcrossSynctestBoundary. #306 later documents the fatal error and why the test does not prove cross-bubble waiter safety. No local tests were run in this audit.

---

## 306 — f822e34f96ca436dda0cfe97ab3626a0a8a6b0bd

**Message:** review: R1-CI-3 notes from run 48114686186 [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 17:17:36 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/f822e34f96ca436dda0cfe97ab3626a0a8a6b0bd  
**Files modified:** .review/REVIEW.md (review/audit notes only).

### Code / documentation changes
Appends an R1-CI-3 review section tied to run 48114686186 and the #301/#305 heads. It records the exact failure in Tests and frontend build: fatal error: close of synctest channel from outside bubble in memorylimit.Budget.notifyLocked, reached through SetLimit in TestReservePhotoSnapshotWaitsForBudgetAndReleases. The note explains that a Go fatal error terminates the test process without an ordinary FAIL test line, which may also explain earlier silent FAIL TDrive/internal/app race jobs. The latter relationship is explicitly a likelihood, not a proven root cause.

The review note directly rejects #305's assertion that sync.Cond can be signalled safely across testing/synctest bubbles. It cites the synctest isolation rule that Cond.Wait is durably blocking and waking a goroutine blocked in a bubble from outside that bubble is fatal. It sets a specific ownership rule: a Budget used in synctest must be created in that bubble and must only be signalled there; ProcessBudget must not be used inside such a bubble. If a production dependency needs a budget in a synctest path, the reviewer requests injection through a field or option.

It also comments on scope: the PR is titled around custom cache location, while memory limit and memory reservations are expanding while CI is red. The reviewer asks to stop adding features until Linux and Windows CI are green and then let the owner decide whether the memory work belongs in this PR or should be split.

### Root cause / motivation
This commit preserves reviewer findings and a concrete CI blocker. It is a documentation/review artifact, not an implementation fix. It corrects the false confidence created by #305 and specifies the required isolation model.

### Status
**Review finding recorded; code issue not fixed by this commit.** #307 implements the requested local-budget injection for the upload test path and corrects the misleading comment. This commit itself only documents the problem and scope objection.

### Classification
Reviewer/audit documentation / CI diagnosis / scope feedback.

### Pros
- Names the failing test and notification path rather than leaving a generic red result.
- Separates the confirmed backend/services/file fatal error from the inferred explanation for the earlier internal/app bare FAIL.
- Provides a concrete synctest ownership rule and remediation direction.
- Raises an explicit scope decision rather than assuming all R2 work must remain in this PR.

### Cons / risks
- The note is stored in the repository's review artifact; it is not by itself evidence that a formal GitHub review comment was posted.
- It does not fix the process-global budget usage.
- The instruction to pause further features pending Linux/Windows green is reviewer direction; subsequent commits in this PR still need to be checked against it.

### Tests / CI
No code/test changes. It records the fatal error observed in run 48114686186. No new pass/fail result is established by this documentation commit.

---

## 307 — 267fbdfc7881be2948e453be853e6e6387c19d4f

**Message:** fix: isolate memory budgets used by synctest tests  
**Author/date:** Deepesh J — 2026-12-08 17:22:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/267fbdfc7881be2948e453be853e6e6387c19d4f  
**Files modified:**
- backend/memorylimit/budget.go
- backend/memorylimit/budget_test.go
- backend/services/file/service.go
- backend/services/file/upload_control_test.go
- backend/services/file/upload_single.go

### Code changes
This implements the main isolation requirements from #306.

**Budget documentation and test.** The ProcessBudget comment now explicitly tells tests inside testing/synctest to inject a NewBudget created inside the bubble and to keep all waiters and SetLimit/Release signalling inside that same bubble. The Reserve comment removes #305's false claim and states that ProcessBudget must not be passed into synctest code.

The old process-singleton cross-boundary test is removed. A replacement TestBudgetWaiterWakesInsideSynctestBubble creates NewBudget(128) inside synctest.Test, reserves all 128 bytes, starts a goroutine waiting for 64, uses synctest.Wait to establish that the waiter is blocked, verifies it has not been admitted, releases the held reservation inside the same bubble, then checks the waiter is admitted and releases its reservation before asserting Used returns to zero. This tests the supported same-bubble lifecycle.

**Injectable upload budget.** The file Service gains an internal photoSnapshotBudget *memorylimit.Budget test seam. photoSnapshotBudgetForUploads returns the injected budget when present and otherwise falls back to ProcessBudget. uploadSingleWithObserver now calls reservePhotoSnapshotWithBudget using this selected budget instead of calling the global wrapper directly.

The affected TestCancellingOneImportFileLetsTheImportFinish test uses .jpg files inside synctest. It now assigns a NewBudget(1 MiB) inside the bubble before exercising RunImport, keeping the reservation manager, waiters and releases within that bubble. The other reviewed synctest tests use text files or independent worker-local budgets and do not take this photo-snapshot path, according to the follow-up audit recorded in #308.

### Root cause / motivation
#306 attributes a fatal test process exit to using a process-global Budget whose notification state can be signalled across synctest bubble boundaries. The solution is dependency injection for the test path: create a local Budget inside the bubble and ensure the upload path uses it. It also replaces #305's misleading comment/test with a same-bubble condition-variable test.

### Status
**Partially resolved.** The targeted upload test path and the new Budget waiter test now keep Budget creation, waiters and signals within the synctest bubble. Production behavior still defaults to ProcessBudget when no test override is set. The comment now states the correct restriction.

However, this commit leaves the old reservePhotoSnapshot(ctx, size) ProcessBudget wrapper in upload_single.go even though uploadSingleWithObserver now calls the new injected helper. The source agent log in #308 records static analysis failing with U1000 because that wrapper is unused. #309 removes it. Thus this commit is not yet static-analysis clean in the recorded run.

### Classification
Bug fix / dependency injection / test-isolation refactor / regression test.

### Pros
- Replaces global singleton mutation in the affected synctest upload path with a bubble-local budget.
- Tests a real blocked waiter and release within the same bubble rather than merely changing a global limit across the boundary.
- Keeps production fallback behavior unchanged when no test budget is injected.
- Documents the invariant where ProcessBudget is declared and where Reserve implements cancellation/wait behavior.

### Cons / risks
- The seam is internal mutable Service state; it is intended for tests and must be set before the upload work starts, not changed concurrently with in-flight uploads.
- The old wrapper remains unused at this commit and causes the U1000 static-analysis finding recorded by #308.
- The process budget can still be misused by other synctest call paths not covered by the scan; future code must preserve injection or avoid invoking it from a bubble.
- The change repairs the known file-upload/synctest path but does not itself prove the full internal/app race failure is resolved.

### Tests / CI
Replaces the cross-boundary test with a same-bubble waiter test and changes the import-cancellation test to inject a bubble-local budget. The code commit triggered run 48117569582. The #308 source log records generated bindings success, static analysis failure on the unused wrapper, other Go/race/platform jobs in progress and macOS/iOS/WebKit queued. Direct workflow/status API calls in this audit returned no run records. No local tests were run.

---

## 308 — 92403f8e42329c80a8a28d637977b7cb620d1dd3

**Message:** review: record R1-CI-3 synctest audit [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:28:24 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/92403f8e42329c80a8a28d637977b7cb620d1dd3  
**Files modified:** .review/AGENT-LOG.md (documentation only).

### Code / documentation changes
Appends the synctest audit and current CI blocker to the source agent log.

It records run 48117569582 testing #307:
- Generated bindings: success.
- Static/vulnerability analysis: failure on U1000, identifying reservePhotoSnapshot as unused after the upload call path moved to reservePhotoSnapshotWithBudget.
- Tests/frontend, targeted race, Linux Wails, Windows Wails, Android and Browser contracts: in progress at the poll.
- macOS Wails, iOS and WebKit: queued.

The log also records a scoped source audit of synctest and ProcessBudget usage in internal/app and backend/services/file. It states that the four internal/app auth startup synctest tests do not reach memory preference application or ProcessBudget reservation paths; five upload concurrency tests use text files; the upload-control synctest import test uses .jpg files and now injects a bubble-local NewBudget; the backup rendition-worker synctest test uses a separate worker-local reservation; and the upload/preview memory-budget unit tests use standalone NewBudget values outside synctest. It records that the revised Budget comments now accurately require same-bubble creation and signalling.

The agent log preserves the original fatal error and states that #307 isolates the tested path, but the current race/Go result is still pending. It explicitly says not to claim the earlier internal/app silent race failure fixed until the current targeted race result is available. The recorded next action is to remove only the unused wrapper and avoid further R2 feature work until Linux and Windows are green.

### Root cause / motivation
This commit records the reviewer-requested isolation audit and CI state after #307. It is a documentation/checkpoint commit, not a code change.

### Status
**Audit checkpoint complete; CI blocker not yet cleared.** The unused wrapper identified by static analysis remains in the code at this commit. Linux/Windows and race jobs were still in progress at the source log's poll, so no full green result is established. The next source commit must be inspected to see whether the dead wrapper is removed and whether the remaining jobs complete successfully.

### Classification
Documentation / test-scope audit / CI checkpoint.

### Pros
- Names the exact CI run, tested code head, one completed success and one completed failure, while distinguishing in-progress and queued jobs.
- Records where ProcessBudget does and does not appear in synctest test paths.
- Preserves the reviewer requirement to inject a bubble-local Budget instead of relying on the process singleton.
- Calls out the remaining unused wrapper and the specific next correction.

### Cons / risks
- The source agent log is an implementation team's checkpoint, not an independent CI query result. Direct workflow/status queries in this audit returned no records.
- The scan scope is limited to internal/app and backend/services/file as stated; it does not prove no other package has a ProcessBudget/synctest interaction.
- The documented R1 CI result is incomplete; no targeted race conclusion or Linux/Windows closeout is recorded here.

### Tests / CI
No code/test changes. Run 48117569582 had one generated-bindings success and one static-analysis failure at the recorded poll; all remaining named jobs were either in progress or queued. No local Go/race tests were run.

---

## Checkpoint after commit 308

- **Diffs reviewed and documented:** 308 / 522.
- **Last audited source SHA:** 92403f8e42329c80a8a28d637977b7cb620d1dd3.
- **Next source commit:** b22ab22739da264521a31727773c7faa3af94886 (#309, fix: remove unused photo snapshot reservation wrapper [skip ci]).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits and 223 changed files.
- **R2 thumbnail coverage:** #301 extends ProcessBudget reservations to native file/byte thumbnail samplers and portable Go decoding. It charges reader-backed compressed input (including possible JNI copies) before ReadAll and decoded source pixels before decoding. A 200 MP native-source cap is separate from the lower portable decoder pixel limits. The estimate still does not charge every simultaneous source/destination/encoder/native allocation.
- **Preview working set:** #304 reserves an estimate for overlapping stored bytes, plaintext bytes, base64 payload and buffer-growth overhead before download/decrypt/encoding. It avoids one redundant downloaded-byte copy. The charge is released when the callback returns, while PreviewPayload.DataBase64 is returned to the caller; caller/Wails/frontend retention is outside the token's lifetime. Temporary contention also uses the existing "file too large" error path.
- **Synctest diagnosis:** #306 records the named fatal failure from run 48114686186 and rejects #305's claim that sync.Cond notifications are safe across synctest bubble boundaries. #307 creates a bubble-local Budget and injects it into the affected photo-upload test path. Do not use ProcessBudget inside synctest; same-bubble creation and signalling are required.
- **Remaining static blocker:** #307 leaves reservePhotoSnapshot unused after production calls move to reservePhotoSnapshotWithBudget. #308 records U1000 in static analysis on run 48117569582. #309 is expected to remove that wrapper; inspect the actual diff rather than assuming the fix.
- **CI/testing:** #302 records run 48111887705 red on fMP4 Range/type and missing-import compile failures; Android also reported missing android/log.h in the NDK environment, cause unverified. Run 48113402929 was cancelled. Run 48114686186 had a named fatal synctest failure. Run 48117569582 reported generated bindings success and static analysis failure; Go/race/Linux/Windows/Android/Browser jobs were still in progress and macOS/iOS/WebKit queued at the #308 poll. This audit's direct workflow/status lookups returned no records and no local tests were run.
- **Reviewer scope feedback:** #306 asks to pause further memory-budget feature expansion until Linux and Windows CI are green and let the owner decide whether the memory work should be split from the PR's original custom-cache-location scope. This is recorded as reviewer guidance; no PR state or scope action was taken.
- **Remaining PR #2 commits:** 309–522 remain unaudited (214 commits). Do not mark PR #2 complete.

---

## 309 — b22ab22739da264521a31727773c7faa3af94886

**Message:** fix: remove unused photo snapshot reservation wrapper [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:29:43 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/b22ab22739da264521a31727773c7faa3af94886  
**Files modified:**
- backend/services/file/upload_single.go

### Code changes
Removes the obsolete `reservePhotoSnapshot(ctx, size)` wrapper. The deleted wrapper always supplied the global `memorylimit.ProcessBudget()` to `reservePhotoSnapshotWithBudget`. After #307, upload code calls the injectable helper through `photoSnapshotBudgetForUploads()`; that selector uses the test-injected Budget when present and ProcessBudget in production.

No reservation arithmetic, upload control flow, size threshold or test behavior changes. This is dead-code removal only.

### Root cause / motivation
#308 recorded static analyzer U1000 because the call site had moved away from this unused wrapper. #309 removes the exact unused declaration.

### Status
**Resolved at source level; CI verification pending at this commit.** The production fallback remains. [skip ci]. #315 later records static/vulnerability analysis passing on a descendant containing this deletion.

### Classification
Static-analysis cleanup / dead-code removal.

### Pros
- Removes the exact symbol identified by U1000.
- Preserves production ProcessBudget selection through the service helper.
- Retains the injectable helper required for synctest isolation.

### Cons / risks
- No runtime behavior or tests change.
- The static-analysis correction needs validation on a later CI head.

### Tests / CI
No tests changed. Later run 48134016311 on #314's descendant reports static/vulnerability analysis success; this is descendant validation, not a run triggered by #309.

---

## 310 — 5a520b00601f744f26cb5d9bfaeff5da7b474f0e

**Message:** review: record R1 CI results and RAM budget scope [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:34:48 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/5a520b00601f744f26cb5d9bfaeff5da7b474f0e  
**Files modified:**
- .review/AGENT-LOG.md (documentation only)

### Documentation changes
Adds a run 48117569582 R1-CI-3 results summary for code head #307 (`267fbdfc`). The log records:
- Tests/frontend, Go tests and vet: success.
- Targeted race detector, including verbose `internal/app` race output: success.
- Wails Linux and Windows: success.
- Android, Browser frontend contracts and generated bindings: success.
- Static/vulnerability analysis: failure only on U1000 for the unused `reservePhotoSnapshot` wrapper.
- macOS Wails, iOS and WebKit: queued/not run at the recorded poll.

The log distinguishes the tested #307 head from the later #309 wrapper removal; run 48117569582 does not validate #309.

It inventories seven RAM-budget additions: process-wide Budget admission; aggregate media range LRU; direct-image/preview pixel reservations; thumbnail source/pixel reservations; bounded fMP4; optional photo upload snapshot; and download/preview reservations. It notes that the Go soft memory target is not an OS RSS hard cap and that WebView, mpv and native-codec allocations are not governed by this reservation system.

Two remaining R2 issues are documented:
1. RangeReader allocates fetch buffers before attempting the memory reservation, so active transfers are not admitted before allocation.
2. fMP4 source-cluster bytes and encoded output coexist during remux, but the current code reserves only the larger estimate rather than their sum.

### Root cause / motivation
CI and design checkpoint after the synctest test-isolation change. It records the CI closeout, static-analysis defect, scope expansion and next two accounting fixes.

### Status
**CI closeout recorded for #307, with one static-analysis failure.** #309 repairs that finding in source, but not yet through a later CI result at this point. The two additional R2 defects remain open until #313.

### Classification
Documentation / CI status report / RAM-budget design inventory.

### Pros
- Separates successful jobs, the single reported failure and jobs not yet run.
- Distinguishes Go soft memory guidance from external/native process memory.
- Identifies concrete buffer-accounting gaps.

### Cons / risks
- The source agent log is implementation-team evidence, not an independently fetched Actions object in this audit.
- The tested SHA predates #309.
- The inventory does not itself change or validate implementation behavior.

### Tests / CI
No source or test changes. Run 48117569582 is recorded as green for the named Go/frontend, race, Linux, Windows, Android, Browser and bindings jobs, with static U1000 failing and macOS/iOS/WebKit not completed at the poll. No local tests were run in this documentation audit.

---

## 311 — 217b9b6a453b27c0310866aef8636f4de3492a0f

**Message:** review: record R1-CI-3 Linux and Windows closeout [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:35:18 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/217b9b6a453b27c0310866aef8636f4de3492a0f  
**Files modified:**
- .review/AGENT-LOG.md (documentation only)

### Documentation changes
Adds a more explicit Linux/Windows closeout entry for run 48117569582, still testing #307 (`267fbdfc`). The log records Go tests/frontend and vet, targeted race (including verbose `internal/app`), Linux/Windows Wails, Android, Browser contracts and generated bindings as successful. Static/vulnerability analysis failed only on U1000 for `reservePhotoSnapshot`. macOS Wails, iOS and standalone WebKit media contracts were queued/not run at the recorded poll; Windows Store sideload was skipped.

It documents that #309 removed the exact unused wrapper but still needs a later CI run. The scoped synctest audit says the JPEG `RunImport` test injects a bubble-local Budget; the other examined app/file synctest paths do not use ProcessBudget inside the bubble.

The log repeats the seven RAM-budget additions and says no further memory feature work should proceed before validation and an owner scope decision.

### Root cause / motivation
Documentation-only consolidation of R1-CI-3 evidence and the RAM-budget scope question.

### Status
**Linux/Windows and targeted race recorded green on #307; platform matrix incomplete.** The only completed failure in the logged run is static U1000 on the tested parent. #309's correction exists in the descendant source but is not yet validated by this run.

### Classification
Documentation / CI closeout / synctest audit / scope inventory.

### Pros
- Identifies the tested code SHA and separates completed jobs from queued/skipped work.
- Records verbose race success after the earlier synctest fatal.
- Describes the bubble-local Budget injection used by the JPEG import test.

### Cons / risks
- The synctest scan is limited to the paths described; it does not prove no other package could misuse ProcessBudget across a bubble boundary.
- U1000 remains valid for the tested #307 SHA.
- No keep-or-split decision is present.

### Tests / CI
No source or tests changed. Run 48117569582 is documented as above, but was not independently retrieved through the Actions API in this audit. No local tests were run.

---

## 312 — 283d33dc2e9737395a1edd629683d07815b4b5c6

**Message:** review: ask owner to confirm RAM budget scope [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 17:35:35 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/283d33dc2e9737395a1edd629683d07815b4b5c6  
**Files modified:**
- .review/AGENT-LOG.md (documentation only)

### Documentation changes
Appends an explicit owner decision request. It summarizes the R1-CI-3 evidence from run 48117569582 and notes that #309 removes the staticcheck wrapper, although that fix has not yet been validated by a later CI run.

The owner is asked whether the RAM-budget feature should remain in this custom-cache-location PR or move to a dedicated PR. If retained, the log calls out two open defects:
- Media range fetch buffers are allocated before their Budget reservation.
- fMP4 source and output allocations are simultaneously live but are not charged as a combined working set.

The log states that no branch surgery or PR retargeting will be performed by the agent.

### Root cause / motivation
The PR's original custom-cache-location scope has expanded into process-wide memory admission, media caching/decoding, remux, download, upload and preview behavior. This commit requests an owner decision rather than making one.

### Status
**Owner decision pending.** No source behavior, tests, workflow, PR state or branch topology changes.

### Classification
Documentation / owner decision request / scope governance.

### Pros
- Collects the memory-budget scope and two concrete defects at one decision point.
- Preserves owner control over PR topology.

### Cons / risks
- No owner answer is recorded.
- The two R2 defects remain until later code changes; the request is not a fix.

### Tests / CI
No code or tests changed. [skip ci]. No new CI evidence.

---

## 313 — f46e67662d89e85fb41e156693624a6a10ddec34

**Message:** fix: account range and remux working sets  
**Author/date:** Deepesh J — 2026-12-08 18:14:01 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/f46e67662d89e85fb41e156693624a6a10ddec34  
**Files modified:**
- .review/AGENT-LOG.md
- backend/media/cache.go
- backend/media/cache_test.go
- backend/media/range_reader.go
- backend/media/range_reader_test.go
- backend/media/remux/fmp4.go
- backend/media/remux/fmp4_test.go

### Code changes
Implements both R2 accounting gaps raised in #310/#312.

**Range buffer admission before allocation.** Adds `blockCache.reserveTransient(ctx, size)`. For a cache with a Budget, it attempts reservation before allocation, evicts LRU resident entries to free capacity, and waits cancellably when other active work still holds the budget. An impossible request is rejected before the remote Telegram range call. `RangeReader.fetchSpan` reserves the full block before `make([]byte, limit)`, then releases the charge on cancellation or fetch failure.

**Read leases and range-flight ownership.** Cache entries gain active-reader counts and an evicted flag. An idempotent `blockLease` holds the entry reference while a consumer copies bytes. LRU eviction removes the entry from the resident list but defers releasing its reservation until the final lease releases. Flights track waiter counts. On publication, the reservation transfers either to a cached entry with pre-counted waiter references or to the uncached flight until all waiters finish copying. The cache entry is published and the flight removed while holding the RangeReader lock to prevent a reader from missing both during publication.

**Simultaneous fMP4 source/output accounting.** The remux path now reserves the full estimated encoded output separately from the already-held source-cluster reservation. Both reservations remain live through segment construction and HLS response writing; the existing handler releases the returned `EncodedSegment` after the write.

**Regression tests and source log.** Adds tests for pre-allocation refusal without a remote request, LRU eviction to admit an active fetch, retaining a reservation while an evicted entry still has a reader, and refusing fMP4 when only `max(source, output)` would fit. An exact sum-of-source-and-output budget must pass and release to zero. The source log states local Go/Vitest execution was blocked because the repository requires Go 1.26.11 while the available runtime was Go 1.23.2.

### Root cause / motivation
The old range reader allocated a reusable fetch buffer before aggregate cache-budget admission, allowing concurrent in-flight buffers to bypass the budget. Cache eviction could also release a reservation while a consumer still held the returned slice. The fMP4 path retained source samples while creating encoded output but accounted for only the larger estimate instead of their combined live memory.

### Status
**Implemented; validation incomplete at this commit.** The source change addresses both accounting gaps. The original cancellation test is insufficient because it cancels the caller context before ReadStoredAt begins; #314 corrects it. The bytes-returning `block()` helper also releases its lease before returning its slice; #314 removes it and updates the consumer to hold a lease for the read. The no-budget cache configuration remains a fallback that skips ProcessBudget admission; production must supply the aggregate budgeted cache.

### Classification
Memory-accounting bug fix / cache lifetime and ownership change / regression tests.

### Pros
- Reserves the range buffer before allocation or remote I/O.
- Keeps cache reservations charged until active readers release their leases.
- Transfers reservation ownership to cache entries or in-flight consumers.
- Charges fMP4 source and encoded output as simultaneously live working sets.
- Adds tests for admission, leases, eviction and remux accounting.

### Cons / risks
- The original cancellation test only proves immediate cancellation; fixed in #314.
- The `block()` helper returns bytes after releasing the lease; removed in #314.
- Standalone cache instances without a Budget deliberately have no ProcessBudget guard. Production wiring must use the budgeted cache.
- Native codecs, WebView and other allocations outside TDrive's integrated reservation paths remain outside this model.

### Tests / CI
Tests were added but not run locally. The source log records Go 1.23.2 against the repository's Go 1.26.11 requirement. The later log for run 48127747911 reports Go/frontend, race, static/vulnerability, bindings, Browser, Android, Linux and Windows successes on #313; macOS Wails, iOS and WebKit were cancelled and Windows Store sideload skipped. Run 48134016311 later records successful executed jobs on corrected descendant #314.

---

## 314 — 2ac18abac725c61e18b6cb1064c63bad46985b2e

**Message:** test: exercise range budget cancellation  
**Author/date:** Deepesh J — 2026-12-08 18:45:15 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2ac18abac725c61e18b6cb1064c63bad46985b2e  
**Files modified:**
- .review/AGENT-LOG.md
- backend/media/range_reader.go
- backend/media/range_reader_test.go

### Code/test changes
Corrects two test and lifetime issues left by #313.

1. The earlier cancellation test cancelled its caller context before invoking ReadStoredAt. The replacement reserves the whole Budget externally, starts a range fetch with live contexts, waits until the flight is in progress, verifies that it remains blocked without a remote range read, then cancels the RangeReader-owned context. It checks that the waiter returns `context.Canceled`, no remote call occurred, and the external reservation remains unchanged. This matches the shared-flight ownership model: cancelling one waiter should not abort a fetch that other waiters may need.
2. The foreground/background-flight test now keeps its `blockLease` alive through byte comparison. The unsafe bytes-returning `block()` helper, which released the lease before returning the underlying slice, is removed.

Comment-only trimming around flight helpers has no material algorithmic effect.

### Root cause / motivation
The first #313 cancellation test was a false-positive for the intended blocked-admission scenario. The bytes-returning helper also allowed a returned slice to be observed after its budget lease had been released. #314 models the real lifecycle and removes the unsafe helper contract.

### Status
**Test semantics corrected; descendant CI recorded successful for executed jobs.** The regression now exercises a live blocked flight and the test consumer reads while holding its lease. The source log says local Go 1.23.2 cannot run a repository requiring Go 1.26.11. #315 later records run 48134016311 on #314 with every executed job passing; macOS Darwin/ARM64 was cancelled for runner availability and Windows Store sideload skipped.

### Classification
Regression-test correction / cache lease lifetime correction in test usage.

### Pros
- Establishes that a live fetch blocks before remote I/O when budget admission is unavailable.
- Exercises cancellation of the reader-owned shared flight.
- Retains the lease until test code has finished inspecting bytes.
- Removes the helper that could expose a slice beyond its reservation lifetime.

### Cons / risks
- The cancellation test cancels the RangeReader's context; it does not imply one waiter's cancellation should cancel a shared fetch.
- The tests do not cover every possible interleaving among many waiters and eviction.

### Tests / CI
The source log records run 48127747911 on #313 with the named Go/frontend, race, static/vulnerability, bindings, Browser, Android, Linux and Windows jobs succeeding; macOS Wails, iOS and WebKit were cancelled, and Windows Store sideload skipped. #315 records run 48134016311 on #314 with every executed job successful. Direct retrieval of that later Actions run returned 404 in this audit, so this remains source-log evidence. No local Go tests were run.

---

## 315 — bf6fbbed16c405619ba271ff2044ed14b03f7039

**Message:** review: CI check 2ac18aba, hold RAM-budget scope until owner decides [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 19:10:35 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/bf6fbbed16c405619ba271ff2044ed14b03f7039  
**Files modified:**
- .review/REVIEW.md (documentation only)

### Documentation changes
Adds a reviewer checkpoint for PR #2 head #314. The reviewer records workflow run 48134016311 as:
- Tests/frontend and Go vet: success.
- Targeted race detector, including verbose internal/app: success.
- Static/vulnerability analysis, generated bindings, Browser contracts, WebKit media contracts, iOS, Android, Wails Linux and Wails Windows: success.
- Wails macOS/arm64: cancelled because a macOS runner was unavailable.
- Windows Store sideload: skipped.

The reviewer says every executed job succeeded and reports no defect in the checked changes. The #313 range pre-admission, cache lease and fMP4 accounting fixes and the #314 cancellation test correction are accepted.

The reviewer places a **HOLD** on further RAM-budget work and new Budget call sites until the owner answers the keep-or-split scope question from #312. Defect fixes and CI-red corrections remain allowed.

### Root cause / motivation
CI and scope governance: stabilize the expanded memory work before adding more feature surface to a PR originally about custom cache location.

### Status
**Executed CI jobs recorded successful; RAM-budget scope hold active.** This is not an all-platform green matrix: the macOS job was cancelled and Windows Store sideload skipped. The owner decision remains pending.

### Classification
Reviewer checkpoint / CI result / scope-control direction.

### Pros
- Records the successful executed-job matrix for #314.
- Separates cancelled/skipped jobs from failures.
- Preserves the range/remux fixes while limiting further scope growth.

### Cons / risks
- CI details come from the committed reviewer artifact; direct Actions retrieval for run 48134016311 returned 404 in this audit.
- macOS packaging was not completed, and Windows Store sideload was skipped.
- No owner keep-or-split answer is included.

### Tests / CI
No source or tests changed. The reviewer artifact records run 48134016311 on #314 as above. Direct workflow lookup returned 404 and commit workflow-run lookup returned no records in this audit; no local tests were run.

---

## 316 — ee03d361a28b86fa405d6c3a2a8a859e4901bd10

**Message:** fix: pin mount staging to selected cache volume [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 19:19:42 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/ee03d361a28b86fa405d6c3a2a8a859e4901bd10  
**Files modified:**
- .review/AGENT-LOG.md
- backend/datadir/datadir.go
- backend/datadir/datadir_test.go
- backend/mountadapter/constructor.go
- backend/mountcontroller/writer.go
- backend/mountscratch/store.go
- backend/mountscratch/store_test.go
- backend/mountwrite/coordinator.go
- backend/mountwrite/coordinator_test.go
- backend/mountwrite/staging.go
- backend/mountwrite/staging_test.go

### Code changes
This is a Phase A F4 filesystem correctness fix, not a new RAM-budget feature.

**Pin the selected cache directory.** Adds `datadir.OpenCacheDir()`. It opens the selected cache path as an `os.Root`, checks that the descriptor and path identify the same directory, validates the selected cache volume, rechecks identity and confirms the cache-selection settings did not change while opening. It fails closed when the cache is unavailable or the path/selection changes.

**Open staging root relative to the pinned volume.** The mount controller passes the pinned cache root and relative `mount-staging/<driveID>` path through the adapter into DiskStagingStore/mountscratch. The scratch store opens or creates each relative component through the parent root, rejects symlink/non-directory components, verifies descriptor identity and applies private directory permissions.

**Use the owned root for active staging I/O.** The Store owns the resulting child root and adds root-relative `CreateExclusive`, `Open`, `Lstat` and `Remove`, plus a display-path helper and idempotent `Close`. DiskStagingStore routes active staged-file creation/open/stat/removal through these methods. Absolute `StagedObject.Path` remains for display/recovery; legacy staging roots retain separate guarded compatibility handling.

**Close only after operations drain.** `Coordinator.Close` drains active work and then closes the staging store once. This keeps the descriptor valid for in-flight writes and releases it on orderly shutdown.

**Regression tests.** Adds checks for cache-root replacement, staging-root replacement, symlinked staging components, stage/open/remove through the pinned root, and coordinator close releasing the root. The source agent log states these tests were authored but not run because local Go 1.23.2 is below the repository's Go 1.26.11 requirement.

### Root cause / motivation
The writer previously resolved staging below the selected cache directory but the scratch store retained only an absolute pathname. If a removable cache volume disappeared, later pathname operations could resolve to the underlying directory at the mount point, allowing staging writes to land on the wrong filesystem. Pinning the directory descriptor and performing active operations relative to it prevents this path re-resolution.

### Status
**Partially resolved; source fix and tests present, CI validation pending.** Active staging operations now use the pinned child root and its lifetime is tied to coordinator drain. Display/recovery paths and guarded legacy compatibility operations remain path based by design. The tests are unexecuted and the commit is [skip ci].

### Classification
Filesystem race / removable-volume safety fix / descriptor-rooted I/O / lifecycle management.

### Pros
- Prevents active staging I/O from silently following a replaced mount-point pathname onto the underlying filesystem.
- Rechecks selected-cache identity before and after volume validation.
- Rejects symlinked components when opening the staging root.
- Keeps the child root alive through active writes and closes it after drain.
- Preserves guarded legacy staging recovery.

### Cons / risks
- Relies on orderly coordinator Close for explicit handle release; abrupt exit relies on OS descriptor cleanup.
- `StagedObject.Path` remains for display/recovery, and legacy compatibility paths remain path based; neither should authorize active staging I/O.
- The root-replacement test skips Windows because renaming an opened directory is unsupported there; symlink tests may skip if creation is unavailable.
- No CI run validates this [skip ci] commit in the audited sequence.

### Tests / CI
Adds datadir, mountscratch, staging and coordinator lifecycle tests. They were not run locally; the source log records Go 1.23.2 versus required Go 1.26.11. [skip ci]. No CI result on #316 is established.

---

## Checkpoint after commit 316

- **Diffs reviewed and documented:** 316 / 522.
- **Last audited source SHA:** ee03d361a28b86fa405d6c3a2a8a859e4901bd10 (#316).
- **Next source commit:** eeb4f5a20083a260d58dfc63eefd715f7600ca86 (#317, `fix: reject replaced staging root paths [skip ci]`).
- **Remaining PR #2 commits:** 206 (317–522).
- **R2 change since #308:** #313 pre-admits range fetch buffers, holds cache-entry reservations through active read leases and charges full fMP4 output in addition to the live source range. #314 corrects the range cancellation test so it waits on a live reader-owned fetch before cancellation and keeps the block lease alive while inspecting bytes.
- **R2 CI evidence:** #314 records run 48127747911 on #313 with named Go/frontend, race, static, bindings, Browser, Android, Linux and Windows jobs passing; macOS Wails/iOS/WebKit were cancelled and Windows Store sideload skipped. #315 records run 48134016311 on #314 with every executed job passing, including iOS and WebKit; macOS Darwin/ARM64 was cancelled and Windows Store sideload skipped. Direct Actions retrieval of 48134016311 returned 404, so treat this as reviewer-log evidence, not an independently fetched workflow result.
- **R1 closeout:** run 48117569582, tested on #307, recorded Go/frontend, race, Linux/Windows, Android, Browser and bindings success with static U1000 failure on the obsolete wrapper. #309 removed that wrapper, and #315 later records static analysis passing on the #314 descendant.
- **Scope direction:** #312 asks the owner to keep or split RAM-budget work. #315 holds further RAM-budget features and Budget call sites until the owner answers; #316 is a Phase A mount-volume defect fix, not new RAM work.
- **Mount staging:** #316 pins the selected cache root, routes active staging I/O through an owned child `os.Root`, rejects replaced/symlinked roots and closes the descriptor after coordinator drain. Tests are authored but not run; no CI result on #316 is established.
- **Remaining R2 boundaries:** external `OpenExternal` sessions need verification for shared RangeCache wiring; native/WebView/codec allocations remain outside the Go Budget; thumbnail source/destination surfaces can overlap; and returned preview payload retention extends beyond its reservation. The specific active-cache-reader lease and fMP4 source-plus-output gaps are addressed by #313 at the inspected paths.
- **Verification limits:** no local Go/Vitest tests were run in this documentation pass. The source log says the repository requires Go 1.26.11 while the available runtime is Go 1.23.2. Run 48134016311 was recorded in the reviewer file but could not be independently retrieved through the Actions API in this audit.
- **Source PR #2:** remains open and unmerged at the recorded compare head. No PR state or branch topology was changed.

---

## 317 — eeb4f5a20083a260d58dfc63eefd715f7600ca86

**Message:** fix: reject replaced staging root paths [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 19:20:54 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/eeb4f5a20083a260d58dfc63eefd715f7600ca86  
**Files:** .review/AGENT-LOG.md; backend/mountscratch/store.go; backend/mountscratch/store_test.go.

### Code changes
After opening the child staging root through the pinned parent os.Root, NewStore now compares the opened child descriptor with the directory visible at the absolute display path. It rejects missing, symlinked, non-directory or replaced paths with ErrInvalidConfig, and closes the new child descriptor on this failure path.

Adds TestNewStoreRejectsDisplayPathReplacedDuringConstruction. The test opens the parent, renames its pathname, recreates the old parent/staging path, and then attempts to construct the Store using the original parent descriptor. Construction must fail rather than return a Store whose descriptor and display/recovery path point at different trees.

### Root cause / motivation
#316 pinned active I/O to the selected cache volume, but the parent descriptor could still refer to the original volume after the absolute path used in journal/recovery metadata had been replaced. This identity check ensures both refer to the same directory when the Store is created.

### Status
**Source fix implemented; validation pending at this commit.** The test is added and the commit is [skip ci]. Run 48142270317 later tests this code on the #319 descendant; the source log records the Go and targeted race suites as successful.

### Classification
Filesystem path/descriptor identity hardening / regression test.

### Pros
- Rejects a mismatch between the opened child root and its display/recovery path.
- Closes the child descriptor on the new error path.
- Exercises the construction-time replacement window directly.

### Cons / risks
- The rename-based test skips Windows due to open-directory rename semantics; Windows platform validation remains important.
- Display/recovery paths must not become authority for active staging I/O, which remains rooted in the descriptor.

### Tests / CI
Adds a Unix-style path-replacement regression test. No local Go test was run. Run 48142270317 on #319 records the Go suite and targeted race job as successful; direct Actions retrieval returned 404 in this audit, so those results are source-log evidence.

---

## 318 — f5649414900763779d936a72104b7a45cae48fe3

**Message:** test: cover pinned staging paths and concurrency [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 19:25:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/f5649414900763779d936a72104b7a45cae48fe3  
**Files:** .review/AGENT-LOG.md; backend/mountscratch/store_test.go.

### Code/test changes
Adds TestPinnedStoreSupportsUnicodeLongPathsAndConcurrentOperations. It creates a multi-component Unicode staging root with repeated long path segments, seeds an existing file, opens the parent as os.Root, and constructs a pinned Store with AccountExisting enabled. It verifies startup accounting includes the existing file, then starts 24 goroutines that concurrently create distinct Unicode-named staging files. All writes must succeed and the expected directory entry count must be present.

The source log adds an F4 edge-case inventory covering invalid configuration, unavailable custom volumes, parent/root replacement, symlinked components, Unicode/long paths, concurrent root operations, close/drain lifecycle, platform differences and legacy recovery. It also identifies backend/mountdav/resume.go as the separate path-only production mountscratch caller; that caller uses a private temporary directory and its own Server.Stop cleanup.

### Root cause / motivation
The descriptor-backed staging implementation introduced in #316–317 needed focused coverage for existing-file accounting, non-ASCII paths and concurrent use of one pinned root. This commit adds that test evidence and documents adjacent caller/lifecycle constraints.

### Status
**Test coverage added; not independently executed at this commit.** The source log says local Go 1.23.2 is below the repository's Go 1.26.11 requirement. Run 48142270317 later executes the descendant Go/race suites and records them successful.

### Classification
Regression tests / concurrency and path-compatibility coverage / source audit.

### Pros
- Covers AccountExisting on a populated pinned root.
- Exercises 24 concurrent creates with Unicode filenames.
- Extends the path tests beyond simple ASCII and replacement cases.
- Records the distinct mountdav caller rather than forcing pinning onto its private temp directory.

### Cons / risks
- The test uses a multi-component long path but is not a full maximum-path matrix across operating systems/filesystems.
- No runtime code changes are made in this commit.
- Local tests were not run before the next CI batch.

### Tests / CI
Adds one concurrent Unicode-root test. The run 48142270317 source log records the descendant Go/race suites as successful; Mac and mobile platform details are updated in #323.

---

## 319 — eb6d3d9260caed52b71a2c49c0a614205b373792

**Message:** test: verify mount staging closes after drain  
**Author/date:** Deepesh J — 2026-12-08 19:27:16 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/eb6d3d9260caed52b71a2c49c0a614205b373792  
**Files:** .review/AGENT-LOG.md; backend/mountwrite/coordinator_test.go.

### Code/test changes
Adds TestCoordinatorCloseWaitsForActiveOperationBeforeClosingPinnedStagingRoot. The test creates a real journal and pinned DiskStagingStore, then starts a Move whose remote commit is held by a test channel. Once the Move reaches the remote commit, it starts Coordinator.Close.

The test waits until the coordinator reports Accepting=false and Active=1, and proves Close has not returned. While the operation is active, it successfully creates and removes a probe file through the pinned staging root, proving the descriptor is still open. It then releases the remote commit, waits for Move and Close to finish, and verifies later staging creates return mountscratch.ErrClosed.

The source log says this is the fourth code commit after run 307 and deliberately omits [skip ci] to trigger the next validation run. No manual workflow dispatch was issued.

### Root cause / motivation
#316 added descriptor closure to Coordinator.Close after Drain. Earlier tests verified eventual descriptor release but not that an admitted operation keeps the descriptor alive until completion. This regression tests the Drain-before-Close ordering.

### Status
**Lifecycle behavior covered; descendant CI records Go/race success.** Run 48142270317 tests the #319 head. It records the executed Go and targeted race jobs as successful, but reviewer follow-up #323 identifies a Mac-only failure in a different package.

### Classification
Concurrency/lifecycle regression test / shutdown-order verification.

### Pros
- Proves Close stops accepting new work while it waits for an active operation.
- Proves the pinned staging root remains usable during Drain.
- Proves the descriptor is closed after Drain and later operations fail.
- Exercises a real Move path rather than a synthetic active counter alone.

### Cons / risks
- Covers one blocked Move and a staging probe; it does not exhaust every operation type or cancellation interleaving.
- It validates the Go coordinator/store lifecycle, not physical unmount behavior on every OS.

### Tests / CI
Run 48142270317 is recorded as green for Go/frontend, targeted race, static/vulnerability, bindings, Browser contracts, Android, Linux Wails and Windows Wails. The initial agent poll listed macOS/iOS/WebKit cancelled and Windows Store sideload skipped. Reviewer follow-up #323 reports iOS success on rerun, Wails darwin/arm64 failure on a Mac-only image-preview test, WebKit still cancelled and Windows Store sideload still skipped. The overall run is therefore not green. Direct Actions retrieval returned 404; test results are source-artifact evidence.

---

## 320 — 863bec0513f733e3fe6cc3fc6f53230b09ff38ff

**Message:** review: owner decision - RAM budget stays in this PR [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 20:06:38 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/863bec0513f733e3fe6cc3fc6f53230b09ff38ff  
**Files:** .review/REVIEW.md (documentation only).

### Documentation changes
Records the owner's explicit decision that the process-wide RAM-budget work stays in PR #2. The previous reviewer HOLD is lifted. The implementation is directed to finish remaining Budget call sites from the existing inventory, add a regression test for each, keep the inventory current, and neither split nor revert the seven earlier budget changes or the two R2 accounting fixes.

The review note also records the F4 additions (#316–319) and says run 48142270317 on #319 is queued at that point. It reiterates that defect/CI-red fixes come first and cancelled Mac/iOS legs are not blockers.

### Root cause / motivation
The prior reviewer checkpoint #315 paused further RAM-budget expansion pending the owner's keep-or-split decision. This commit records the choice to retain the work in the existing PR and finish the remaining call sites there.

### Status
**Scope decision resolved; no code change.** The RAM-budget HOLD is lifted. No split, revert, merge, approval, close or retarget action is performed by this commit.

### Classification
Owner decision / scope governance / reviewer documentation.

### Pros
- Resolves whether the expanded memory-budget work stays in this PR.
- Authorizes completion of remaining inventoried call sites with tests.
- Preserves the already accepted range/fMP4 gap fixes.

### Cons / risks
- Retaining the memory work expands a PR originally focused on custom cache location.
- The inventory and tests must remain synchronized as more call sites are added.
- This commit does not validate code or clear the later Mac-specific preview failure.

### Tests / CI
Documentation only. [skip ci]. No new test or CI result.

---

## 321 — 9bd295c19bb26659f82704ca3b757ffbf37148da

**Message:** fix: reject cache locations inside active mounts [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 20:10:39 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/9bd295c19bb26659f82704ca3b757ffbf37148da  
**Files:** .review/AGENT-LOG.md; backend/datadir/datadir.go; backend/mountos/connector_linux.go; backend/mountos/connector_linux_test.go; internal/app/cache_location.go; internal/app/cache_location_test.go; internal/app/mount.go; internal/app/mount_test.go.

### Code changes
Adds T3 cache-location exclusions to prevent selecting a cache folder inside TDrive's own default cache tree or inside a currently active TDrive mount.

**Default cache path.** Adds datadir.DefaultCachePath(), which computes the OS-default TDrive cache path without creating it and resolves existing symlink/junction ancestors. Cache validation now rejects a selected base equal to or beneath this canonical path.

**Path-component comparison.** Adds cachePathIsWithin(parent, candidate) using filepath.Rel and filepath.IsLocal rather than string-prefix comparison. Tests cover identical paths, descendants, a sibling with a shared textual prefix and a parent path.

**Active mount exclusion.** SelectCacheLocation obtains the current mount controller's status and passes its active location plus any Windows drive root into validation. A selected base or its resulting TDrive child that is equal to or beneath the active mount path is rejected with errUnsafeCacheLocation.

**Linux GVFS path discovery.** The Linux connector tries to resolve the actual POSIX directory for its active DAV mount under $XDG_RUNTIME_DIR/gvfs, with ~/.gvfs as a legacy fallback. It matches exact host and port attributes from the GMountSpec, ignores symlink/non-directory entries and requires exactly one match. If no unique path is found, the connector retains its friendly label. internal/app.mountView maps an absolute Linux GVFS path back to the friendly label before crossing the WebView boundary, keeping the filesystem path internal.

**Regression tests.** Adds tests for selecting inside the default cache, active mount root/descendants, path-component comparisons, exact Linux host/port matching, runtime and legacy GVFS roots, ambiguous/symlinked entries, and keeping the internal GVFS path out of the mount view.

### Root cause / motivation
Previous validation rejected overlap with persistent application data but did not reject a custom cache root nested below TDrive's OS-default cache tree or beneath an active TDrive mount. Linux's friendly mount label was not a filesystem path, so validation needed an internal GVFS path resolver without exposing that implementation path to the WebView.

### Status
**Implemented; CI/device validation pending.** This is code commit 1 after run 311 and is marked [skip ci]. The source log says tests were authored but not locally run because Go 1.23.2 is below the repository's Go 1.26.11 requirement. Real Windows/Linux/macOS device checks are still requested where available.

### Classification
Cache-location safety / path-containment validation / platform mount integration.

### Pros
- Prevents selecting a cache folder beneath the default cache tree.
- Uses component-aware containment rather than textual-prefix comparisons.
- Blocks cache selection inside known active mount locations.
- Resolves Linux DAV paths from exact endpoint host/port and avoids exposing the GVFS path to the WebView.
- Adds OS-specific and path-boundary regression tests.

### Cons / risks
- Linux ambiguity handling is fail-open for this exclusion: when multiple or symlinked GVFS entries prevent a unique match, the connector falls back to a non-path label, and cache validation skips non-absolute labels. If an actual selectable GVFS directory exists but cannot be uniquely resolved, active-mount exclusion may be bypassed; this should fail closed or identify an authoritative path.
- SelectCacheLocation takes a mount-status snapshot but does not acquire the mount lifecycle gate across validation and preference save. A concurrent mount transition is not covered by the tests and could make the snapshot stale.
- Linux sessions without a resolvable GVFS FUSE path rely on the logged limitation that the virtual mount is not selectable as a normal directory.
- The tests do not replace real-device checks for Windows drive roots, macOS mount paths and Linux GVFS variants.

### Tests / CI
Adds default-cache nesting, active-mount containment, component-boundary, Linux GVFS resolution and mount-view privacy tests. No local Go tests were run. [skip ci]. No CI result on #321 is established.

---

## 322 — ee31e72e71f6f8b463af74102476667273ef1771

**Message:** fix: reserve Telegram upload part buffers [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 20:19:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/ee31e72e71f6f8b463af74102476667273ef1771  
**Files:** .review/AGENT-LOG.md; backend/tgclient/gotd.go; backend/tgclient/upload_memory_budget.go; backend/tgclient/upload_memory_budget_test.go.

### Code changes
Adds a process-budget reservation around gotd multipart uploads. Gotd.sendFileWithThumbnail calls reserveUploadPartWorkingSet before starting the uploader, defers release, and holds the reservation through the source upload and optional thumbnail upload. The estimator uses the repository-pinned github.com/gotd/td v0.145.1 dependency and uploader.MaximumPartSize.

Small uploads reserve three part-sized buffers: one part buffer, one bin.Buffer.ResetN scratch allocation and one serialized RPC payload. Large/unknown-size uploads reserve (3*UploadThreads + 2) part-sized buffers for producer/queue/worker buffers, scratch and concurrent RPC serialization. A large thumbnail also selects the large-upload estimate. All concurrent sends contend on ProcessBudget. The existing uploadPartSlots semaphore remains a separate limit on concurrent RPCs.

Adds four tests for estimate arithmetic, refusal before the uploader starts, cancellation while waiting and reservation release. The source log clarifies that the estimate covers gotd/Go-managed buffers, not Telegram transport internals, kernel socket buffers or total process RSS.

### Root cause / motivation
Earlier R2 work reserved Telegram download buffers but not the upload-side multipart working set. Concurrent sends could allocate producer/queue/worker and serialized request buffers without contending for the shared ProcessBudget. The #320 owner decision authorizes finishing this remaining call site in PR #2, with tests.

### Status
**Implementation and tests added; CI validation pending.** This is code commit 2 after run 311 and is [skip ci]. The source log says local Go tests and gofmt were not run because Go 1.23.2 is below the repository's Go 1.26.11 requirement.

### Classification
Memory-budget coverage expansion / upload working-set admission / regression tests.

### Pros
- Reserves the estimated uploader working set before gotd allocates part buffers.
- Makes simultaneous sends contend on the same process Budget.
- Includes producer/queue/workers, scratch and serialized RPC buffers rather than only active RPC slots.
- Keeps the existing part semaphore as a separate concurrency control.
- Tests refusal before upload, cancellation while waiting and idempotent release.

### Cons / risks
- The estimate depends on the pinned gotd v0.145.1 implementation and must be revisited if the dependency or its buffer lifecycle changes.
- It covers TDrive/gotd-managed buffers, not Telegram transport internals, kernel buffers, native allocations or process RSS.
- Isolated-Budget tests do not independently validate real ProcessBudget contention under multiple production sends.

### Tests / CI
Four unit tests added but not run locally. [skip ci]. No CI result on #322 is established.

---

## 323 — becc7bcdf594f39300b5aaafeb51ea1d2b4e44f9

**Message:** review: macOS run results [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 20:38:48 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/becc7bcdf594f39300b5aaafeb51ea1d2b4e44f9  
**Files:** .review/REVIEW.md (documentation only).

### Documentation changes
Records the reviewer follow-up for run 48142270317, which tested #319 (eb6d3d92). The reviewer reports:
- iOS simulator/device build: success on rerun.
- Wails darwin/arm64: failure, job 147775804687.
- WebKit media contracts: cancelled again because no macOS runner was available.
- Windows Store sideload: skipped.

The macOS failure is isolated to backend/media test TestOpenImageSamples50MegapixelJPEG (darwin+cgo build tag). A 6144×8192 grayscale JPEG should produce a 1200×1600 preview, but OpenImage returned no preview. ImageIO can sample JPEG/HEIC/HEIF during decode, while the Go reservation charged the full 50 MP RGBA source surface (201,326,592 bytes). Linux/Windows builds could not run this darwin-only integration test.

The reviewer asks for a correction to the native ImageIO reservation estimate while keeping the existing integration test unchanged, then asks for CI without [skip ci].

### Root cause / motivation
A platform-specific mismatch in the R2 thumbnail admission path: the native decoder can sample during decode, but Go admission treated the input as a full-resolution RGBA allocation and refused a valid preview.

### Status
**Darwin-only defect identified; fix requested.** This commit records a CI/reviewer finding, not a code correction. #324 attempts the requested estimate change.

### Classification
Reviewer finding / platform-specific CI failure / memory-estimate correction request.

### Pros
- Names the exact failed job and darwin-only regression test.
- Explains why Linux/Windows had not exposed the problem.
- Requests a concrete fix while preserving the integration test.

### Cons / risks
- The note focuses on the Mac rerun and is not a fresh independent query of every other job.
- WebKit media contracts remain unvalidated due runner availability.
- The proposed correction still needs Mac CI validation.

### Tests / CI
Run 48142270317 is recorded by the reviewer as iOS success, Wails darwin/arm64 failure, WebKit cancelled and Windows Store sideload skipped. The earlier agent log records Go/frontend, targeted race, static/vulnerability, bindings, Browser, Android, Linux and Windows success. Direct Actions retrieval returned 404; this remains source-artifact evidence.

---

## 324 — 1ab758c7a83b40bc9956cd06ff283915b285185f

**Message:** fix: account for ImageIO sampled decode working set  
**Author/date:** Deepesh J — 2026-12-08 20:47:11 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/1ab758c7a83b40bc9956cd06ff283915b285185f  
**Files:** .review/AGENT-LOG.md; backend/thumbnail/generate.go; backend/thumbnail/local.go; backend/thumbnail/local_android.go; backend/thumbnail/local_apple.c; backend/thumbnail/local_apple.go; backend/thumbnail/local_portable.go; backend/thumbnail/local_test.go.

### Code changes
Implements the requested sampled-ImageIO accounting path.

**Sampling metadata.** The Apple ImageIO metadata probe now returns a sampled flag alongside dimensions. JPEG, HEIC and HEIF source types are marked as formats ImageIO can downsample during thumbnail decode. Android and portable/native-unsupported builds report sampled=false.

**Bounded working-set estimate.** GenerateLocal routes known dimensions through reserveLocalPixelSurface. For sampled formats, it computes max-edge output dimensions with fitWithin, reserves three output-sized RGBA surfaces (output pixels × 4 × 3) plus 16 MiB for encoder/native and Go-copy buffers, and reserves that amount from ProcessBudget before native decode. Other formats retain full-source-raster reservation. Native source dimensions still have the 200 MP cap.

For the reported 6144×8192 source with a 1600-pixel max edge, the output is 1200×1600 and the sampled reservation is 39,817,216 bytes, rather than the 201,326,592-byte full-raster estimate that caused the failure.

**Tests.** Adds TestSampledNativePixelReservationUsesBoundedImageIOSurfaces, which verifies the exact estimate, successful reservation/release under a 64 MiB test Budget and refusal of the full-raster estimate. Adds Apple-only TestNativeImageDimensionsReportsJPEGDecodeSampling. The existing TestOpenImageSamples50MegapixelJPEG integration test is left unchanged.

### Root cause / motivation
#323 records that ImageIO samples large JPEG/HEIC/HEIF sources during decode, but Go admission reserved the full source image at four bytes per pixel. The budget gate rejected a preview whose native thumbnail surfaces were bounded by the requested max edge. #324 changes the estimate to match that native sampled path.

### Status
**Source correction implemented; CI validation pending.** The commit intentionally omits [skip ci] to trigger the full CI matrix and macOS regression. In this audit, commit-specific workflow lookup and GitHub check/status queries returned no workflow runs or checks; commit status remained pending with zero attached statuses. No CI pass is claimed.

### Classification
Platform-specific memory-accounting fix / native decoder metadata plumbing / regression tests.

### Pros
- Aligns memory admission with ImageIO decode-time sampling instead of rejecting every large source by full raster size.
- Keeps other formats conservative by retaining full-source reservation.
- Shares the sampled capability result between metadata probing and native decode.
- Adds an isolated-Budget arithmetic test and Apple-only metadata test.
- Preserves the existing 50 MP integration test unchanged.

### Cons / risks
- The reduced estimate is specific to JPEG/HEIC/HEIF and depends on ImageIO using decode-time subsampling for those types; other codecs remain on the full-raster path.
- The 16 MiB encoder/copy allowance assumes the 8 MiB TDRIVE_MAX_ENCODED limit bounds the native CFData output. In the inspected C code, this size check occurs after CGImageDestinationFinalize; CFData may grow beyond 8 MiB before that check and then be rejected. The estimate is therefore not a strict allocator-level cap for unusually large encoded output.
- Native ImageIO/CGImage internals and allocator overhead remain estimates, not hard process-RSS enforcement.
- Android reports sampled=false in this change; the sampled estimate specifically fixes the Apple ImageIO failure.

### Tests / CI
Adds one general Budget arithmetic/release test and one Apple-only sampling-metadata test; leaves the 50 MP integration test unchanged. No local Go/gofmt run was possible because available Go is 1.23.2 while the repository requires Go 1.26.11. GitHub exposed no check runs/statuses for #324 in this audit, so its intended CI validation remains unconfirmed.

---

## Checkpoint after commit 324

- **Diffs reviewed and documented:** 324 / 522.
- **Last audited source SHA:** 1ab758c7a83b40bc9956cd06ff283915b285185f (#324).
- **Next source commit:** 0a9574837946841f8b8dd71fc92855b70558aef4 (#325, fix: remove duplicate upload error declaration).
- **Remaining PR #2 commits:** 198 (325–522).
- **F4 staging:** #317 rejects a mismatch between the opened child root and visible display/recovery path; #318 adds Unicode/long-path and 24-way concurrent-create coverage; #319 proves Coordinator.Close drains an active Move before closing the pinned root. Run 48142270317 records Go/race and the named Linux/Windows/Android/static/Browser/bindings jobs successful. Reviewer rerun reports iOS success, a darwin-only 50 MP JPEG preview failure, WebKit cancelled and Windows Store sideload skipped. Direct Actions retrieval returned 404.
- **Owner scope:** #320 records the decision to keep RAM-budget work in PR #2 and lifts the previous HOLD. Remaining inventoried call sites may be implemented here with tests; no split/revert.
- **T3 cache selection:** #321 rejects locations inside the default cache tree or a known active mount and resolves Linux GVFS paths internally. Tests are authored but not run; [skip ci]. Risks: ambiguous/symlink GVFS detection falls back to a non-path label which validation skips, and mount status is not lifecycle-locked across validation/save.
- **Upload memory admission:** #322 reserves gotd upload part buffers before uploader start and adds isolated-Budget tests; estimate is tied to gotd v0.145.1. Tests not run locally; [skip ci].
- **macOS ImageIO defect:** #323 records run 48142270317 failure of TestOpenImageSamples50MegapixelJPEG on darwin/arm64 because full 50 MP RGBA source was reserved despite ImageIO sampled decode; iOS succeeded on rerun and WebKit remained cancelled.
- **ImageIO correction:** #324 adds sampled metadata for JPEG/HEIC/HEIF and charges three output-sized surfaces plus 16 MiB. The 50 MP integration test remains unchanged. No workflow/check/status is attached to #324 in this audit; status is pending. The post-encode 8 MiB CFData check means the 16 MiB estimate is not a hard encoder-allocation bound.
- **Remaining R2 boundaries:** external OpenExternal sessions still need verification for shared RangeCache wiring; native/WebView/codec memory remains outside the Go Budget; preview payload lifetime extends beyond reservation. The #313 cache-reader lease and fMP4 source-plus-output gaps remain resolved at inspected call sites.
- **Verification limits:** no local Go/Vitest/gofmt tests ran. Source requires Go 1.26.11; available toolchain is Go 1.23.2. Run 48142270317 is sourced from reviewer/agent log because the Actions run object was not retrievable. Commit #324 has no visible checks/status in this audit.
- **Source PR #2:** remains in progress; no PR state or branch-topology action was performed.

---

## 325 — 0a9574837946841f8b8dd71fc92855b70558aef4

**Message:** fix: remove duplicate upload error declaration  
**Author/date:** Deepesh J — 2026-12-08 20:54:14 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/0a9574837946841f8b8dd71fc92855b70558aef4  
**Files:** backend/tgclient/gotd.go.

### Code changes
Removes the redundant `var err error` immediately before the upload call in `sendFileWithThumbnail`. The preceding reservation statement, `reservation, err := g.reserveUploadPartWorkingSet(...)`, already declares `err` in the function block. The upload, optional thumbnail upload and subsequent media-send path can reuse that variable.

### Root cause / motivation
#322 added upload-buffer admission and introduced the function-scoped `err` at the reservation call. The old declaration remained later in the same block, causing a Go redeclaration compile error.

### Status
**Compile error corrected in source.** This commit has no `[skip ci]`. The preceding run 48157775420, recorded against the parent head, reported the redeclaration on Windows, Android and the targeted-race build. The subsequent reviewer-reported run 48159078979 used head 0a957483 and did not report that compiler error, but the run was not green: Linux tests/frontend and targeted race failed on the separate mount-view regression recorded in #327.

### Classification
Minimal compile repair / follow-up to #322 upload working-set admission.

### Tests / CI
No new test. No local Go test was run. Commit-specific check-runs and status queries currently return zero checks and pending status; CI evidence for the later head is attributed to the source agent/reviewer log rather than an independently retrieved run object.

---

## 326 — 4201f6c36497f0d7b172ca1aef11292c5ad8f3be

**Message:** docs: record upload compile fix [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 20:54:23 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/4201f6c36497f0d7b172ca1aef11292c5ad8f3be  
**Files:** .review/AGENT-LOG.md (documentation only).

### Documentation changes
Adds a CI regression note for run 48157775420. It records the compiler diagnostic at `backend/tgclient/gotd.go:333`, explains that the reservation statement at line 303 already declared `err`, and identifies #325 as the one-line correction.

The note correctly distinguishes the failed parent-head run from validation of the fix: the log confirms the defect existed, not that #325 passed. It also records the current CI cadence of one run per four code-changing commits, excluding review/Markdown-only commits.

### Status
**Documentation of a known compile failure and its source correction.** No production or test code changed.

### Classification
CI evidence / agent log / compile-fix traceability.

### Tests / CI
`[skip ci]` is appropriate for this documentation-only commit. Verification remains dependent on a later run at or after #325.

---

## 327 — bf23e4fd4715b7ccb601681b7a679ddd2b2d362b

**Message:** review: check 21:05 UTC [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 21:02:33 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/bf23e4fd4715b7ccb601681b7a679ddd2b2d362b  
**Files:** .review/REVIEW.md (documentation only).

### Reviewer finding
Records run 48159078979 at head 0a957483 (#325). The Linux test/frontend job and targeted race job both fail in `TestAppMountDrivePinsResolvedActiveDrive`: the returned `view.Location` is the display label `Tdrive personal`, while the test expects the ordinary absolute path `/safe/mount`.

The reviewer traces this to #321's `mountView` rule, which replaced every absolute Linux location with `status.Label`. The rule hid the GVFS implementation path as intended, but also changed the established value for ordinary mount paths. The reviewer asks to narrow redaction to GVFS paths or to keep the raw path in a separate internal status field, while preserving both the ordinary-path and GVFS privacy tests.

### CI context
The source review records Android, Browser contracts, Windows Wails, generated bindings, static/vulnerability analysis and Linux Wails as successful on run 48159078979. Tests/frontend and targeted race fail on the mount-view regression. Darwin, iOS, WebKit and Windows Store sideload jobs were cancelled or skipped before completing. The run is therefore not a green result.

### Status
**New Linux regression confirmed by reviewer.** #328–331 implement and test a narrower display-path classifier. This commit itself changes no code.

### Classification
Reviewer defect / Linux path-display regression / CI failure record.

### Tests / CI
`[skip ci]` is appropriate for the review-note-only commit. Direct run retrieval was not available in this audit; results are attributed to the source review/agent artifacts.

---

## 328 — 18ea66c31bd146049c89e2959a6e39ae98207e8f

**Message:** fix: preserve ordinary Linux mount paths [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:06:40 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/18ea66c31bd146049c89e2959a6e39ae98207e8f  
**Files:** internal/app/mount.go; internal/app/mount_test.go.

### Code changes
Replaces the broad Linux `filepath.IsAbs(location)` redaction in `mountView` with `isLinuxGVFSMountPath(location)`. The new helper rejects non-absolute input, cleans the path before matching, recognises the conventional `/run/user/<numeric-uid>/gvfs` tree by path components, and recognises descendants of the legacy `$HOME/.gvfs` tree using `filepath.Rel` and a component-boundary check.

Only a recognised GVFS path is replaced by `status.Label`. Ordinary absolute paths such as `/safe/mount` remain in `MountView.Location`. The cache validator continues to consume the raw controller status location; this change is a WebView/display-boundary correction, not a change to cache-path validation.

Adds an initial table test for runtime GVFS root/descendant, legacy GVFS, ordinary absolute path, non-numeric user component, similarly named sibling directory and relative path. The existing GVFS path-hiding test remains in place.

### Root cause / motivation
#327 identifies that the #321 privacy fix over-matched all absolute Linux paths. #328 narrows the condition to the two standard GVFS FUSE layouts while restoring the established behavior for ordinary Linux mounts.

### Status
**Regression corrected for the standard and legacy layouts.** The helper does not yet recognise a custom `XDG_RUNTIME_DIR`: the Linux connector's `linuxGVFSMountPath` reads that environment variable and may return a GVFS path below a non-standard absolute runtime root. In that configuration, the new helper returns false and the internal GVFS path can cross into `MountView.Location` instead of being replaced by the friendly label. Cache validation remains based on the raw path and is not weakened by this display issue. This is an audit finding at #332, not a demonstrated credential leak.

### Classification
Linux mount-view privacy/display fix / path-component classification / regression tests.

### Pros
- Restores ordinary absolute mount paths expected by existing callers and tests.
- Keeps conventional runtime and legacy GVFS paths out of the WebView-facing location field.
- Uses cleaned paths and component-aware comparisons rather than broad string-prefix matching.
- Leaves mount/cache validation on the controller's raw location.

### Cons / risks
- The runtime-root matcher is hard-coded to `/run/user/<uid>/gvfs`, unlike the connector which honours `$XDG_RUNTIME_DIR/gvfs`.
- The initial tests do not vary `XDG_RUNTIME_DIR`, so this configuration gap is not detected here.
- The helper uses lexical path matching; it does not resolve arbitrary symlink aliases for the legacy home path.

### Tests / CI
Tests were added but not run locally. The commit is `[skip ci]`; the later four-code-commit batch is intended to trigger validation.

---

## 329 — 6d47ea18d7396986fcfbf41c11c8628d27f492f7

**Message:** fix: import path helper in mount tests [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:07:15 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/6d47ea18d7396986fcfbf41c11c8628d27f492f7  
**Files:** internal/app/mount_test.go.

### Code changes
Adds the missing `path/filepath` import used by the new table test's `filepath.Join` calls and removes two redundant blank lines before the test declaration. No production logic changes.

### Root cause / motivation
The test introduced in #328 references `filepath.Join` for the legacy GVFS and sibling-directory cases but omitted the required import. Without this correction, the test file does not compile.

### Status
**Test compilation dependency corrected.** This is a test-only compile fix.

### Classification
Test build repair / import correction.

### Tests / CI
No test execution is recorded. `[skip ci]` was used; this is code/test source, so the later non-skipped commit is the first CI opportunity in this four-change batch.

---

## 330 — dd163ae49f4d85396f997739695693ec7d485cf2

**Message:** style: normalize mount path formatting [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:08:20 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/dd163ae49f4d85396f997739695693ec7d485cf2  
**Files:** internal/app/mount.go.

### Code changes
Removes one extra blank line before the `isLinuxGVFSMountPath` helper. No executable statements or behavior change.

### Status
**Formatting-only cleanup.** The helper's logic and test coverage are unchanged.

### Classification
Style / whitespace normalization.

### Tests / CI
No test execution. The commit is `[skip ci]`; it is still a code-file change in the source commit sequence, and the source agent log counts it as the third code-changing commit after run 48159078979.

---

## 331 — 56d6749b2703721e33d418634eb1580f23c165b9

**Message:** test: cover Linux GVFS path boundaries  
**Author/date:** Deepesh J — 2026-12-08 21:08:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/56d6749b2703721e33d418634eb1580f23c165b9  
**Files:** internal/app/mount_test.go.

### Code changes
Extends `TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots` with cases for a deeply nested, long Unicode legacy-GVFS path; empty input; a runtime path outside GVFS; and a cleaned path that traverses out of the GVFS root. Together with #328's cases, the test now checks conventional runtime and legacy layouts, ordinary absolute paths, malformed UID components, sibling directories, relative paths and traversal boundaries.

### Root cause / motivation
The helper controls whether an internal Linux filesystem path is suppressed before it crosses the WebView boundary. Boundary-oriented cases reduce the chance that a similarly named or escaping path is incorrectly treated as GVFS, or that an ordinary path is hidden.

### Status
**Additional regression coverage added.** The test set still does not cover a custom `XDG_RUNTIME_DIR`, which is the remaining display-path gap identified in #328.

### Classification
Linux path boundary regression tests / Unicode path coverage.

### Tests / CI
This is the fourth source code/test change after run 48159078979 according to the source agent log and intentionally has no `[skip ci]`, creating run 48161838268. At the #332 log snapshot, Linux tests/frontend, targeted race, static analysis, Linux Wails, Browser contracts, bindings, Windows and Android were in progress; iOS, Darwin and WebKit were queued. Current GitHub check-runs/status queries for this SHA return zero checks and pending status; direct workflow-run retrieval returns 404. No final CI result is claimed. No local Go tests were run.

---

## 332 — ade2ae9059c35b194b7f07da7982a02e4c7fb0da

**Message:** docs: record Linux mount-path regression fix [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:09:48 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/ade2ae9059c35b194b7f07da7982a02e4c7fb0da  
**Files:** .review/AGENT-LOG.md (documentation only).

### Documentation changes
Records the resolution of the ordinary Linux path regression and the four-commit code batch (#328–331). The log states that the original ordinary-path and GVFS privacy tests remain unchanged, the new helper test covers runtime/legacy roots, long Unicode descendants, empty/ordinary/relative paths, sibling roots and traversal, and the new non-skipped fourth code commit created run 48161838268.

The log also records the run 48159078979 outcome on #325: Android build, Browser contracts, Windows Wails, generated bindings, static/vulnerability analysis and Linux Wails succeeded; Tests/frontend and targeted race failed on the mount-view regression; Darwin, iOS, WebKit and Windows Store sideload were cancelled or skipped.

### Audit note
The source log's focused bug hunt concludes that no additional issue was found. This audit identifies one missed environment case: `linuxGVFSMountPath` uses the configured `XDG_RUNTIME_DIR`, whereas `isLinuxGVFSMountPath` only recognises the conventional `/run/user/<uid>/gvfs` form. A non-standard runtime root can therefore bypass the display redaction. The underlying cache-location validation still uses the unredacted controller path.

### Status
**Documentation-only CI/implementation closeout note.** The source log reports the later run as in progress/queued at its timestamp. The current API check/status query still has zero checks and pending status; the run object could not be retrieved. The helper's custom-runtime-root handling and the previous #321 cache-selection risks remain open at this checkpoint.

### Classification
Agent log / regression-fix closeout / CI cadence record.

### Tests / CI
`[skip ci]` is appropriate for this documentation-only commit. No local full tests or repository-wide gofmt were run. The source log says a limited Go 1.23.2 gofmt check of the helper shape produced no diff, but the repository requires Go 1.26.11.

---

## Checkpoint after commit 332

- **Diffs reviewed and documented:** 332 / 522.
- **Last audited source SHA:** ade2ae9059c35b194b7f07da7982a02e4c7fb0da (#332).
- **Next source commit:** 91154abea0757e8a14b99b4bfdf52aea4bb05330 (#333, docs: record cancelled validation run).
- **Remaining PR #2 commits:** 190 (333–522).
- **Upload compile correction:** #325 removes the redundant `err` declaration left after #322 introduced the upload reservation. The parent-head run 48157775420 recorded the compile failure; the subsequent run on #325 no longer reported that compile error but was not green due the independent Linux mount-view regression.
- **CI/reviewer communication:** #326 documents the compile failure and fix; #327 records the Linux regression on run 48159078979. The source reviewer log attributes successful Android, Browser, Windows Wails, generated bindings, static/vulnerability and Linux Wails jobs, with Linux Tests/frontend and targeted race failing on the ordinary-path expectation.
- **Linux mount-view correction:** #328 narrows redaction from all absolute Linux paths to conventional `/run/user/<uid>/gvfs` and legacy `$HOME/.gvfs`; #329 fixes the test import; #330 is whitespace-only; #331 adds boundary and Unicode cases. #332 records the work and CI cadence.
- **Remaining Linux display issue:** the connector uses configured `$XDG_RUNTIME_DIR/gvfs`, but the display helper recognises only the conventional `/run/user/<uid>/gvfs` root plus `$HOME/.gvfs`. A non-standard runtime root can cause the internal GVFS location to be exposed as `MountView.Location`. This is not a cache-validation bypass: cache validation uses raw controller status. The #321 ambiguous/symlink-GVFS fallback and unlocked mount-status snapshot risks also remain.
- **CI:** run 48161838268 was created by #331. At the #332 source-log timestamp, the main Linux/Windows/Android and Browser/bindings jobs were in progress, with iOS/Darwin/WebKit queued. Current check-runs/status queries for #331 return zero checks and pending status; direct run retrieval returns 404. Do not call this run green.
- **Toolchain/testing limits:** no local Go tests or repository-wide gofmt were run. The repository requires Go 1.26.11; the available local Go was 1.23.2. Only a limited helper-shape gofmt check is recorded in the source log.
- **Source PR #2 status:** checked via GitHub API on 2026-12-21; state open, not draft, not merged. Base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; head `192927422396f664a18aa0919a0d433321d1c8d7`; latest API update timestamp 2026-12-12T12:38:24Z. No PR state or branch-topology action was performed.

---

## 333 — 91154abea0757e8a14b99b4bfdf52aea4bb05330

**Message:** docs: record cancelled validation run [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:19:52 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/91154abea0757e8a14b99b4bfdf52aea4bb05330  
**Files:** .review/AGENT-LOG.md (documentation only).

### Documentation changes
Records the final outcome for run 48161838268 on code head #331. The branch advanced to Markdown-only commit #332 while the run was active. Generated bindings succeeded; Tests/frontend, static/vulnerability analysis, Linux Wails, Browser contracts, Windows Wails, targeted race, Android, Darwin Wails, iOS, WebKit and Windows Store sideload were cancelled or not run.

### Status
**CI outcome documented; no source change.** Run 48161838268 ended cancelled, not green. Its one successful job was generated bindings; no Linux or race validation was obtained.

### Classification
CI closeout / agent log / validation evidence.

### Tests / CI
Documentation-only; [skip ci] is appropriate. Direct Actions retrieval in this audit returned 404; outcome is taken from the source agent log. Current check/status queries for #331 still return zero check runs and pending status.

---

## 334 — fd3b59cc0c1ca28261e090d56c9df23f228eeb79

**Message:** fix: honor configured GVFS runtime root [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:20:31 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/fd3b59cc0c1ca28261e090d56c9df23f228eeb79  
**Files:** internal/app/mount.go; internal/app/mount_test.go.

### Code changes
Updates isLinuxGVFSMountPath to use the same runtime-root selection as the Linux connector instead of hard-coding only /run/user/<uid>/gvfs. The helper now checks configured $XDG_RUNTIME_DIR/gvfs when XDG_RUNTIME_DIR is non-empty and absolute, and $HOME/.gvfs as the legacy fallback. Each candidate uses filepath.Rel and component-boundary semantics. Input is required to be absolute and is cleaned before comparison.

The table test controls HOME and XDG_RUNTIME_DIR, covering the configured runtime root, root itself, nested long Unicode directories, legacy root, unrelated/different runtime roots, traversal outside the GVFS root, sibling names and ordinary paths.

### Root cause / motivation
#328 fixed over-broad redaction but missed the connector's configurable runtime root. The connector reads XDG_RUNTIME_DIR; the view helper previously recognised only /run/user/<uid>/gvfs. This aligns view-side classification with the runtime root the connector actually selected.

### Status
**Custom runtime-root gap corrected in this revision.** #336 later restores explicit recognition of the conventional canonical /run/user/<uid>/gvfs tree as a compatibility case in addition to the configured root and legacy home path.

### Classification
Linux GVFS privacy/display correction / environment-aware path matching / regression-test expansion.

### Pros
- Uses the configured root rather than assuming a fixed system path.
- Retains the legacy $HOME/.gvfs fallback when no valid absolute runtime root is configured.
- Keeps path matching component-aware and rejects similarly named siblings and traversal outside the selected root.
- Tests use a non-standard temporary runtime root, exercising the missed environment case.

### Cons / risks
- The helper reads process environment at call time; the test mutates it with t.Setenv and is not parallel.
- At this intermediate commit, canonical /run/user/<uid>/gvfs is no longer automatically recognised when a different configured runtime root exists. #336 addresses this compatibility case.

### Tests / CI
Tests are added/updated but not executed in this audit. The commit carries [skip ci]; code validation is expected at a later batch trigger.

---

## 335 — d1add7d7d919a2be910d2d0f8b02370dffd9a67e

**Message:** test: cover legacy GVFS runtime fallback [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:21:01 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/d1add7d7d919a2be910d2d0f8b02370dffd9a67e  
**Files:** internal/app/mount_test.go.

### Code changes
Adds TestIsLinuxGVFSMountPathFallsBackToLegacyHomeWithoutAbsoluteRuntimeDir. It runs two subcases: XDG_RUNTIME_DIR unset and set to a relative value. In both cases the helper must still recognise a path under $HOME/.gvfs.

At this intermediate version, the test also asserts that conventional /run/user/1000/gvfs is not accepted when it is not the configured runtime root. #336 later changes that assertion to the clearly non-standard /run/session/1000/gvfs path when restoring canonical-root matching.

### Root cause / motivation
The #334 implementation only adds XDG_RUNTIME_DIR/gvfs when the variable is absolute. A missing or relative value must not disable the older $HOME/.gvfs compatibility route.

### Status
**Legacy fallback behavior receives an explicit regression test.** No production code changes.

### Classification
Linux GVFS fallback regression test / environment edge case.

### Tests / CI
Test added but not run locally. [skip ci] is used; full verification remains outstanding.

---

## 336 — 2cf1c4bdff0985c0196d7dbb720dd73416103010

**Message:** fix: retain canonical GVFS path masking [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:21:37 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2cf1c4bdff0985c0196d7dbb720dd73416103010  
**Files:** internal/app/mount.go; internal/app/mount_test.go.

### Code changes
Adds a canonical Linux GVFS root check before the environment-derived root list. After path cleaning, isLinuxGVFSMountPath recognises /run/user/<numeric-uid>/gvfs by exact components and validates the UID with strconv.ParseUint. It then checks configured XDG_RUNTIME_DIR/gvfs and legacy $HOME/.gvfs roots.

The main table test accepts the standard canonical GVFS path and explicitly rejects a non-standard path under /run/session. The legacy-fallback test is updated to use that non-standard case, avoiding conflict with the canonical compatibility rule.

### Root cause / motivation
#334 made the helper honour custom runtime roots but removed the old standard-path recogniser. This commit preserves canonical default, custom configured and legacy home layouts while keeping component-level boundaries.

### Status
**Compatibility correction implemented.** #337 adds a direct assertion against the actual MountView output.

### Classification
Linux GVFS display compatibility / path-classifier correction / test adjustment.

### Pros
- Restores conventional /run/user/<uid>/gvfs masking.
- Retains support for custom absolute XDG_RUNTIME_DIR values.
- Keeps a numeric UID requirement for the conventional path and rejects the non-standard /run/session lookalike.
- Preserves the legacy home fallback.

### Cons / risks
- When a custom XDG_RUNTIME_DIR points elsewhere, the canonical /run/user/<uid>/gvfs spelling is still treated as GVFS. This compatibility choice can also redact an ordinary path deliberately placed below that canonical directory.
- Tests assert lexical classification, not filesystem identity or live desktop GVFS mount state.

### Tests / CI
Tests updated but not executed locally. [skip ci]; #337 adds a direct MountView boundary test.

---

## 337 — aa402c543a6061c5830b61733350d32ea04d576c

**Message:** test: verify mount view masks custom GVFS paths  
**Author/date:** Deepesh J — 2026-12-08 21:22:01 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/aa402c543a6061c5830b61733350d32ea04d576c  
**Files:** internal/app/mount_test.go.

### Code changes
Adds TestMountViewRedactsConfiguredGVFSMountPath. The test sets a temporary absolute XDG_RUNTIME_DIR, constructs a mounted status whose location is below that runtime root's gvfs directory, and verifies mountView returns the friendly label TDrive, not the internal filesystem path.

The test then constructs an ordinary absolute path below a similarly named gvfs-other directory and verifies the full ordinary path remains visible. This checks the helper through the actual WebView projection rather than only testing the classifier.

### Root cause / motivation
#334–336 adjust the classification rules to handle custom, canonical and legacy roots. This test validates the externally projected MountView result and protects ordinary-path behavior restored in #328.

### Status
**Direct regression test added.** It covers the custom runtime display case and a sibling-directory non-match.

### Classification
Linux MountView privacy regression test / configured runtime path.

### Tests / CI
This commit has no [skip ci], but current commit check-runs and status queries return zero checks and pending status; commit-specific workflow lookup returns no runs. No test pass is established. Run 48161838268 predates #334–337 and was cancelled, so it does not validate these changes.

---

## 338 — 45307786f42f98cec31fb11804f6c26170d788cf

**Message:** fix: keep cache reset available when volume is missing [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:54:07 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/45307786f42f98cec31fb11804f6c26170d788cf  
**Files:** frontend/src/ui/settings/SettingsWindow.svelte; frontend/src/ui/settings/settings-window.dom.test.ts.

### Code changes
Changes the Storage section's Use default row condition from cacheLocation?.base to cacheLocation?.base || cacheLocationIssue. Previously, if the selected volume was unavailable and the cache-location API could not return the selected base, the reset control was hidden even though the user needed it to recover.

The DOM test is rewritten to simulate getCacheLocation rejecting with an unavailable-volume error while getCacheLocationStartupIssue returns the cached-volume warning. It asserts the Storage section and unavailable path/warning are visible, the Use default button is still rendered, clicking it calls useDefaultCacheLocation once, and the UI displays the restart-needed status.

### Root cause / motivation
The reset action was conditional on successfully resolving a non-empty base. When the selected removable volume had disappeared, resolving the current cache location could fail and the user lost the UI route back to the OS default.

### Status
**UI recovery path restored for the reported unavailable-volume state.** The test covers the failing API state plus a non-empty startup issue and confirms the reset call and status text.

### Classification
Frontend recovery UX / unavailable custom-cache volume / DOM regression test.

### Pros
- Exposes the recovery action in the precise failure state that previously hid it.
- Keeps the control hidden when the default cache is active and no issue exists.
- Tests the action, not just the button's presence.

### Cons / risks
- The render condition depends on cacheLocationIssue being populated. If cache lookup fails for a different reason and no startup issue is returned, this condition does not expose Use default.
- Open-folder remains disabled when cacheLocation is unavailable, which is appropriate because there is no resolved folder to open.

### Tests / CI
DOM test updated but not run locally. [skip ci]; no CI result is attached to this commit.

---

## 339 — dc03ebeaceb96cc58ec8638e33ac4d48004cc4b3

**Message:** fix: retain cache journal until mount recovery [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:54:18 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/dc03ebeaceb96cc58ec8638e33ac4d48004cc4b3  
**Files:** backend/datadir/datadir_test.go.

### Intended test addition
Adds TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery. The fixture creates an active cache and a previous cache with volume markers, places a staged write under the previous cache's mount-staging/42 root, schedules that old cache for cleanup, and then selects the active cache.

The test calls CleanupPendingCacheLocations more times than the normal retry limit. On each call it expects errPendingMountStaging, verifies the cleanup journal still has its one record, verifies Attempts stays at zero, asks PendingCacheStagingRoots(42) for the old staging root, and checks that the staged file still exists. It then simulates successful mount recovery by removing the staged file and its drive/staging directories; a subsequent cleanup must remove the old cache and its pending-cleanup journal.

### Critical unrelated deletion in the same commit
The diff for this test-only commit reports **71 additions and 982 deletions** in backend/datadir/datadir_test.go. Direct parent/child comparison confirms:
- Parent (#338): 90,015 bytes, 2,595 lines and 82 Test* functions.
- Child (#339): 60,031 bytes, 1,684 lines and 48 Test* functions.
- **35 pre-existing test functions disappear; one new test is added**, for a net reduction of 34 test functions.

The deleted test names are:
- TestOpenCacheFileReportsOutsidePath
- TestCreateCacheTempReturnsAbsoluteNameAndRemovesSafely
- TestCreateCacheTempUsesOpenedCacheDirectoryAfterPathReplacement
- TestCacheDirRejectsOversizedVolumeMarker
- TestCacheDirRejectsCustomRootWithoutRecordedMarker
- TestCacheDirRejectsSelectedBaseSymlink
- TestCacheDirRejectsMarkerSymlink
- TestCacheDirRejectsCacheRootSymlink
- TestCacheDirAcceptsMatchingVolumeMarker
- TestCacheDirRejectsDifferentVolumeMarker
- TestCustomCacheConfiguredDistinguishesPlatformOverrides
- TestOpenCacheFileDoesNotUseDefaultCacheWhenPreferenceIsUnavailable
- TestRemoveTempFileLeavesFileWhenCachePreferenceIsUnavailable
- TestCacheBaseReportsConfiguredOverride
- TestOverrideResolvedAtCallTime
- TestCreateCacheTempUsesPrivateCacheOverride
- TestCleanupCacheTempsStopsWhenCustomVolumeIdentityChanges
- TestCreateCacheTempRejectsUnavailableCustomVolume
- TestCleanupCacheTempsRemovesOnlyOwnedScratchFiles
- TestCleanupCacheTempsKeepsGoingWhenOneCannotBeRemoved
- TestRemoveCacheTempRemovesFileWhenCacheVolumeIsValid
- TestRemoveCacheTempLeavesFileWhenCacheVolumeChanges
- TestRemoveCacheTempDoesNotRemoveReplacedPath
- TestRemoveTempFileRemovesExternalFallbackWhenCacheVolumeIsUnavailable
- TestRemoveTempFilePreservesCacheTempWhenVolumeIdentityChanges
- TestLoadCustomCacheLocationFailsClosedForMalformedPreference
- TestLoadCustomCacheLocationDisablesCacheWhenPreferenceDirectoryIsUnavailable
- TestLoadCustomCacheLocationRejectsRelativeBase
- TestLoadCustomCacheLocationOverridesWindowsLocalAppData
- TestLoadCustomCacheLocationKeepsDefaultWhenPreferenceIsAbsent
- TestLoadCustomCacheLocationRejectsOversizedPreference
- TestLoadCustomCacheLocationRejectsSymlinkedPreference
- TestRemoveTempFileCleansSourceLocalTempThroughSymlinkedDirectory
- TestCreateCacheTempErrorNamesUnavailableCustomCacheFolder
- TestOpenCacheDirKeepsSelectedVolumeDescriptorAfterPathReplacement

The removed set spans outside-cache rejection, safe temp creation/removal, volume-marker validation, symlink/replacement defenses, cache override semantics, unavailable-cache fail-closed behavior and cleanup error handling. The commit message describes journal retention, not removal of this pre-existing test coverage. The inspected change does not explain the deletions or show them being moved to another test file. Treat this as a **high-priority unexplained test-suite regression / possible accidental truncation**, not evidence that the associated production protections were intentionally removed. The commit changes the test file only; deleted tests do not by themselves prove a runtime behavior regression, but the lost regression coverage materially weakens validation of the cache-location security boundary.

### Root cause / motivation
The intended motivation is to prove that a cleanup journal must remain available while its old mount staging tree contains data referenced by the durable mount-write recovery journal. Deleting that parent cache too early could orphan staged data and remove the only path needed to rediscover it.

### Status
**New recovery test added, but the commit is not acceptable as a test-only change without accounting for the 35 deleted tests.** No production implementation changes occur in #339 itself.

### Classification
Recovery-ordering regression test / unexplained deletion of unrelated datadir regression tests.

### Tests / CI
The new test is authored but not run in this audit. [skip ci] is present. #337 check/status queries returned zero checks and pending status; #338–339 also have no attached CI result. The deleted test suite must be restored or the loss explicitly justified and replacement coverage identified before treating this commit as verified.

---

## 340 — e35dc556def5f8dc0de6b420c7732f4493c071ff

**Message:** fix: preserve pending mount recovery cleanup roots [skip ci]  
**Author/date:** Deepesh J — 2026-12-08 21:54:30 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/e35dc556def5f8dc0de6b420c7732f4493c071ff  
**Files:** backend/datadir/cache_cleanup.go.

### Code changes
Changes the retry handling in cleanupPendingCacheLocations(preserveMountStaging bool). After removePendingCacheTree reports an error, the new branch checks whether startup cleanup is preserving mount staging and the error is errPendingMountStaging. In that case it appends a descriptive deferred-cleanup error, retains the original cleanup record in remaining, and continues without incrementing record.Attempts.

This branch runs before the generic retry counter and the five-attempt abandonment rule. It distinguishes a deliberate ordering dependency (mount-write recovery still needs the old staging path) from an ordinary cache-cleanup failure. The record remains available to PendingCacheStagingRoots until mount recovery consumes the staging data. Once the staging tree is empty, a later cleanup pass can remove the old cache and journal record.

The special case is gated by preserveMountStaging; the after-logout cleanup entry point passes false because full logout has already removed the persistent mount-write journal.

### Root cause / motivation
#339 adds a regression test showing that the previous generic retry policy could age out a cleanup record even though staged mount data was still waiting for recovery. Removing the record would leave the old staging tree without the cleanup-journal reference used by PendingCacheStagingRoots.

### Status
**Production ordering guard implemented.** The code now retains the record indefinitely for the specific pending-mount-staging condition and does not consume the ordinary retry budget. The general retry cap remains for other cleanup errors.

### Classification
Cache cleanup lifecycle fix / mount-write recovery ordering / persistent-journal retention.

### Pros
- Protects the path-discovery record while staged files still require recovery.
- Prevents repeated startup attempts from exhausting the five-failure budget for a non-failure condition.
- Leaves ordinary cleanup retry/drop behavior unchanged.
- Keeps the post-logout path distinct, where the persistent recovery journal is no longer needed.

### Cons / risks
- The retention rule depends on the mount recovery path eventually removing staged entries and invoking cleanup again. This audit verifies the helper/test contracts, not an end-to-end process restart with a real interrupted mount write.
- Since #339 deletes 35 unrelated tests in the same change set, this new recovery test cannot compensate for the lost coverage until that deletion is explained or restored.

### Tests / CI
No new test in #340; the test is introduced in #339. Both commits carry [skip ci], and no local Go tests were run. Repository Go 1.26.11 is required; available local Go is 1.23.2. No CI success is claimed.

---

## Checkpoint after commit 340

- **Diffs reviewed and documented:** 340 / 522.
- **Last audited source SHA:** e35dc556def5f8dc0de6b420c7732f4493c071ff (#340).
- **Next source SHA:** f845e81bc37a04dbeddae46918d1f77336a6871d (#341, expose cache reset for unavailable runtime volume).
- **Remaining PR #2 commits:** 182 (341–522).
- **Run 48161838268 final outcome (#333):** cancelled after the branch advanced to #332. Generated bindings succeeded; tests/frontend, static analysis, Linux Wails, Browser, Windows, race, Android, Darwin, iOS, WebKit and Store jobs were cancelled/not run. No validation of #328–331 is supplied by that run.
- **GVFS path privacy (#334–337):** #334 makes the classifier honour an absolute configured XDG_RUNTIME_DIR/gvfs plus legacy $HOME/.gvfs; #335 tests legacy fallback when the runtime variable is absent or relative; #336 restores canonical /run/user/<uid>/gvfs recognition; #337 exercises custom-path redaction through mountView while preserving a sibling gvfs-other ordinary path. The earlier #332 custom-runtime display gap is corrected in source. No checks/statuses are attached to #337; its status is pending.
- **Unavailable-volume reset (#338):** Storage now displays Use default when either a custom base exists or the startup issue is populated. The DOM test simulates cache lookup failure, verifies the warning and Unavailable path, clicks reset, and checks the restart status.
- **Mount recovery cleanup journal (#339–340):** #339 adds a test that verifies pending staging blocks old-cache cleanup and keeps its journal discoverable across more than five attempts. #340 implements the production branch that retains that record without incrementing retries while errPendingMountStaging applies.
- **High-priority #339 audit issue:** the same test-only commit deletes 982 lines from backend/datadir/datadir_test.go: the file shrinks from 90,015 to 60,031 bytes and 2,595 to 1,684 lines. Function inventory falls from 82 to 48 tests: 35 old tests disappear and one new test is added. The deleted tests covered cache marker checks, symlink and path replacement rejection, unavailable-cache behavior, cache-temp ownership/cleanup and other regression cases. The commit message does not explain the deletion. Do not treat the test-suite change as a cleanly scoped addition.
- **CI/testing:** run 48161838268 is cancelled and supplies only a generated-bindings success. #337 has zero check runs and zero status entries (pending); #338–340 are skipped. No new test or CI pass is claimed. No local Go tests ran; Go 1.26.11 is required but only 1.23.2 is available in the audit environment.
- **Source PR #2:** checked via GitHub API on 2026-12-21; open, not draft, not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. No PR state or branch-topology action was performed.

---

## 341 — f845e81bc37a04dbeddae46918d1f77336a6871d

**Message:** fix: expose cache reset for unavailable runtime volume  
**Author/date:** Deepesh J — 2026-12-08 21:56:57 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/f845e81bc37a04dbeddae46918d1f77336a6871d  
**Files:** six desktop locale catalogs (fa, he, ja, ko, pl, uk); frontend/src/ui/settings/SettingsWindow.svelte; frontend/src/ui/settings/settings-window.dom.test.ts.

### Code changes
Extends the Storage section's **Use default** render condition from `cacheLocation?.base || cacheLocationIssue` to `cacheLocation?.base || cacheLocationIssue || cacheLocationError`. This handles failures surfaced by the live cache-location lookup even when the startup issue string is empty.

Adds a DOM test, **keeps cache reset available when the selected volume becomes unavailable after startup**. It simulates a rejected `getCacheLocation` call with `getCacheLocationStartupIssue` resolving to an empty string, verifies the error and Unavailable path are shown, clicks Use default, confirms `useDefaultCacheLocation` is called, and checks the restart-needed status. This complements #338, which covered the startup-warning case.

### Locale-catalog changes
Replaces 11 garbled/replacement-character translations with their English source strings in six desktop catalogs:
- fa: 2 strings (Telegram folder-search explanation; Text request failure).
- he: 1 string (Enter fullscreen).
- ja: 2 strings (Playlist position/count; delete-summary confirmation).
- ko: 1 string (Retry started).
- pl: 2 strings (Shared · Read only; empty-file upload warning).
- uk: 3 strings (Direct message; Opening image; connection-return notice).

This avoids displaying mojibake but leaves those entries in English rather than supplying corrected translations. Treat as an explicit localization fallback, not as translation completion for those 11 keys.

### Root cause / motivation
#338 made the reset action available when a persisted startup issue is populated. This follow-up covers the separate runtime case where the volume disappears after startup and the cache-location API rejects without a startup issue string.

### Status
**Runtime-error reset path added.** The UI test exercises the exact missing-startup-issue state. The render predicate remains dependent on one of base, startup issue or runtime error being populated; a failure that sets none of those still would not reveal the reset control.

### Classification
Settings recovery UX / runtime unavailable-volume handling / desktop localization repair.

### Tests / CI
The DOM regression test is added but not independently executed in this audit. Source reviewer note #343 reports run 48171067920 on #341 failed Go tests, targeted race, static, Linux and Windows builds because the pre-existing truncated `backend/datadir/datadir_test.go` contained a literal `...[32751 more characters cut]` marker and was syntactically invalid. The reviewer records WebKit media, Android, generated bindings and Browser contracts as passed, with iOS/Darwin still queued. The failure is unrelated to the #341 settings predicate itself.

---

## 342 — 79be4667c105a61d6162e66089678eb1a6c0d049

**Message:** review: owner rule on commit and CI cadence [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 21:58:01 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/79be4667c105a61d6162e66089678eb1a6c0d049  
**Files:** .review/REVIEW.md (review documentation only).

### Review instruction
Records the owner's working rules for every agent on PR #2:
- Commit at least once every 10 minutes while work is active; documentation/heartbeat commits may use `[skip ci]`.
- At most one CI-triggering code commit per 10-minute window; batch code changes so one push does not cancel scarce macOS jobs from the previous run.
- Never put code changes behind `[skip ci]`; every code commit must run CI.

### Status
**Process instruction only.** No TDrive code or tests change.

### Classification
Owner workflow / commit cadence / CI capacity policy.

### Tests / CI
Documentation-only; `[skip ci]` is appropriate. No code validation applies.

---

## 343 — a8eeacd2be0ea912a6c824b334f58a7ee042fb1b

**Message:** review: truncated datadir test file note [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 22:06:45 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/a8eeacd2be0ea912a6c824b334f58a7ee042fb1b  
**Files:** .review/REVIEW.md (review documentation only).

### Critical defect report
Records the result of run **48171067920** on code head #341. The reviewer found that `backend/datadir/datadir_test.go` was not merely missing a set of tests: the file ended in the middle of a Go statement (`base := fil`) and the next line contained the literal tool-output truncation marker `...[32751 more characters cut]`. The file had shrunk from 90,015 bytes to 60,031 bytes. The parse error at line 1684 made the test binary fail to compile; the reviewer reports the Tests/frontend, targeted race, static analysis, Linux and Windows lanes failed as a result.

The same review note identifies a second truncated file: `.review/AGENT-LOG.md` line 494–495 ended mid-sentence at “It ” followed by `...[29398 more characters cut]`. That was a documentation-history loss rather than a Go compile failure.

The note's prescribed repair was to restore `datadir_test.go` from the complete pre-truncation source, then re-apply the intended new recovery test, and restore the complete agent log while preserving subsequent records separately. It also adds a prevention rule: inspect `git diff --stat` before commits and search for literal `characters cut]` markers.

The reviewer records WebKit media, Android, generated bindings and Browser contracts as passing in run 48171067920; iOS and Darwin were still queued at that log timestamp.

### Root cause
The previous #339 test-file change accidentally committed a tool-output truncation marker and omitted the rest of the source file. The earlier commits #338–340 used `[skip ci]` despite containing code/tests, which hid the defect until #341 triggered a workflow.

### Status
**Blocking source defect identified and later repaired by #345.** The test source truncation is distinct from #339's initially observed test-count reduction: the file was syntactically invalid and literally contained a truncation marker.

### Classification
CI defect report / accidental source truncation / review-process correction.

### Tests / CI
The review records run 48171067920 as failed on Go/test/build lanes because of the parse error. This audit relies on the source review record; no local Go test was run. `[skip ci]` is appropriate for this review-only commit.

---

## 344 — b5302f1cd95f858c20ed502f82b56b53d860ce26

**Message:** review: owner rule, keep working while CI runs [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-08 22:12:06 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/b5302f1cd95f858c20ed502f82b56b53d860ce26  
**Files:** .review/REVIEW.md (review documentation only).

### Review instruction
Adds the owner's instruction not to wait idle for CI. After a code push, continue on independent work (next fix, tests, review notes or handover) while the workflow runs. Any failure should be folded into the next batched code commit rather than triggering an immediate second push inside the 10-minute window.

The note specifically directs the next code change to restore `datadir_test.go` from the complete source and preserve its intended regression test.

### Status
**Process instruction only.** No source code or tests change.

### Classification
Owner workflow / parallel work during CI / repair sequencing.

### Tests / CI
Documentation-only; `[skip ci]` is appropriate.

---

## 345 — bc5c5037d00c26a4f712ddf07a49a3bc643ba416

**Message:** test: restore cache recovery regression coverage  
**Author/date:** Deepesh J — 2026-12-08 22:27:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/bc5c5037d00c26a4f712ddf07a49a3bc643ba416  
**Files verified from the commit tree:** backend/datadir/datadir_test.go (restored); backend/datadir/cache_cleanup_recovery_test.go (new); .review/AGENT-LOG.md (restored); .review/AGENT-LOG-RECOVERED.md (new companion).

### Test-source restoration
The #345 commit tree restores `backend/datadir/datadir_test.go` to the complete 90,015-byte blob (`bd245fdd2e5264b056b073a3db955d7422bf8b21`) from the pre-truncation tree. It again contains 82 Test* functions, including the 35 tests lost in #339, and no `characters cut]` marker.

The intended new pending-mount-staging regression test is not left inside the restored large test file. It is preserved as a dedicated new file, `backend/datadir/cache_cleanup_recovery_test.go` (2,808 bytes; blob `61428fde64431a56ea8e302276b1c1b4d7ae7166`). It contains `TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery`: create active and previous cache roots, create a staged file under the previous cache, schedule old-cache cleanup, repeatedly call startup cleanup more than five times, and verify the cleanup record and staging-root discovery remain while the file exists. After simulating recovery by removing the staged file and empty staging directories, cleanup must delete the previous cache and its journal.

The parent #344 tree had the truncated 60,031-byte `datadir_test.go` and no `cache_cleanup_recovery_test.go`; #345's tree has the restored original test blob plus the new focused test file. This resolves the #339 loss without discarding its intended regression scenario.

### Review-log restoration
Restores `.review/AGENT-LOG.md` byte-for-byte to the complete 84,082-byte blob at checkpoint commit `5394bfb7fc7a6338c43797e0842ed123ba7ebf6` (blob `8a23b2476afe18897fcf88b1bf60dd37437d619a`). Later append records that were added after that checkpoint are preserved in the new `.review/AGENT-LOG-RECOVERED.md` companion (37 lines, 5,393 bytes; blob `57c5714e8fff1d4105cdd72415e4b7506e4707f6`). The recovered companion includes the earlier upload/memory-budget, GVFS and CI closeout records plus the owner cadence note. Neither restored log file contains the tool-output truncation marker.

### API/tree evidence note
The commit-details and compare endpoints returned only the new `.review/AGENT-LOG-RECOVERED.md` in their changed-file list. However, direct parent/child commit-tree inspection shows the restored test blob, new recovery-test file and restored agent log in #345's tree, while those states are absent from #344's tree. The file contents and Git blob identities were independently read at the exact #345 SHA; this ledger therefore records the tree/blob evidence rather than relying on the abbreviated commit-files response.

### Status
**#339 test-suite truncation repaired.** The 35 pre-existing tests are restored, and the new recovery regression test is retained in a dedicated file. The original #340 production journal-retention branch remains in place.

### Classification
Test-suite restoration / cleanup-recovery regression coverage / review-log recovery.

### Tests / CI
The repair commit is followed by reviewer-reported run **48176650493**, recorded in #346 as **all 11 jobs green**, including Tests/frontend, targeted race, static analysis, generated bindings, Browser contracts, Linux, Windows, Android, iOS build, macOS Wails and WebKit media contracts. The reviewer specifically notes the first successful macOS iOS/Darwin/WebKit coverage on this PR. In this audit, commit workflow lookup for both push and pull_request events returned no run, and current check-runs/status queries for #345 show zero checks and pending status. Attribute the all-green result to the source reviewer log, not to an independently retrieved Actions result. No local Go tests were run.

---

## 346 — 0cf88cfcc36d84b2d2116e6f374b30114a816e0b

**Message:** review: all CI jobs green on bc5c503 incl. macOS [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 06:03:16 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/0cf88cfcc36d84b2d2116e6f374b30114a816e0b  
**Files:** .review/REVIEW.md (review documentation only).

### CI closeout
Records run **48176650493** on #345 as **all 11 jobs successful**. The source reviewer specifically lists iOS build, Wails darwin/arm64, WebKit media contracts, Go tests, targeted race, static analysis, generated bindings, Browser contracts, Linux, Windows and Android.

This is materially stronger than the earlier runs: the three macOS-dependent jobs had been unavailable/cancelled in prior batches, and the reviewer states that this run validates the iOS build, native ImageIO 50 MP preview path and WebKit contracts on macOS.

The note confirms `datadir_test.go` has been restored and no `characters cut]` marker remains in code. It says no code commits followed #345 at that time and leaves merge readiness to the owner.

### Status
**Reviewer-reported CI closeout: green.** No PR merge, approval or other PR-state action is performed by this documentation commit.

### Classification
CI closeout / restoration validation / reviewer communication.

### Tests / CI
Documentation-only; `[skip ci]` is appropriate. The actual run is not independently available through this audit's GitHub workflow/check endpoints; preserve reviewer-log attribution.

---

## 347 — 68ee184a367bf9b0de4c277b442797bd9c89be22

**Message:** review: owner reminder, commit at least every 10 min [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 06:39:58 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/68ee184a367bf9b0de4c277b442797bd9c89be22  
**Files:** .review/REVIEW.md (review documentation only).

### Review instruction
Repeats that progress must be pushed at least every 10 minutes while working; code commits must be batched and may trigger CI no more than once per 10-minute window; `[skip ci]` is only for notes/review/log-only changes; and work should continue in parallel while CI runs.

The reviewer records #345 as all 11 jobs green and says the PR is waiting for the owner's merge decision. That status is historical context only; it does not authorize the agent to merge or alter PR state.

### Status
**Process reminder only.** No code or tests change.

### Classification
Owner workflow / commit cadence / CI capacity reminder.

### Tests / CI
Documentation-only; `[skip ci]` is appropriate.

---

## 348 — c830f926ea14464a67085188e0c5b9e1f6eeff87

**Message:** fix: budget concurrent staging and preview buffers  
**Author/date:** Deepesh J — 2026-12-09 06:53:14 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/c830f926ea14464a67085188e0c5b9e1f6eeff87  
**Files:** backend/crypto/random_access.go; backend/crypto/random_access_test.go; backend/mountwrite/staging.go; backend/mountwrite/staging_memory_budget_test.go; backend/services/file/resumable_download_memory_budget_test.go; backend/services/file/resumable_download_run.go; backend/thumbnail/local.go; backend/thumbnail/poster_desktop.go; backend/thumbnail/poster_desktop_test.go; docs/architecture/encryption.md; docs/architecture/media-streaming.md; docs/architecture/transfers-and-mounts.md.

### Code changes

**TDE1 random-access decryption**
- Adds a shared `*memorylimit.Budget` to `RandomAccessDecryptor`; the public constructor uses `ProcessBudget`, while an internal constructor accepts an isolated test budget.
- Reserves the exact final ciphertext/tag chunk before reading and authenticating it during open.
- Each `ReadAt` reserves one maximum ciphertext chunk (64 KiB plaintext plus the 16-byte AEAD tag) before storage I/O and before allocating the reusable scratch buffer. It releases the reservation on success, error or cancellation.
- `Clone` carries the same budget pointer, so cloned readers participate in the same process-wide admission ceiling.

**Mount-write disk staging**
- `DiskStagingStore` now retains the process budget.
- Plaintext staging reserves its 256 KiB copy buffer before reading from the source.
- Encrypted TDE1 staging reserves two bounded chunk surfaces (2 × (64 KiB + 16 bytes) = 131,104 bytes) before invoking `EncryptStream`, which holds a plaintext chunk and ciphertext output chunk concurrently.
- Staged-file SHA-256 verification reserves the same 256 KiB copy buffer before scanning the file.

**Resumable downloads**
- Each active download worker reserves its 1 MiB range-read buffer before allocation; the reservation is held for the worker lifetime.
- Revalidation of previously checkpointed blocks reserves one 1 MiB buffer for the verification loop.
- Adds `reserveResumableDownloadBuffer`, which fails immediately when a single buffer cannot fit and otherwise waits with the caller context for other reservations to release.

**Desktop video posters and local previews**
- Extracts `generateLocalUnderSlot` so callers that already hold the single `localDecodeSlot` can use the same bounded local-image decode pipeline without reacquiring the semaphore.
- The public `GenerateVideoPoster` wrapper acquires that slot before launching mpv; its desktop helper keeps the resulting frame file-backed and passes the open file to `generateLocalUnderSlot`.
- `openSinglePosterFrame` skips directories, empty files and non-regular entries, opens a regular non-empty output, and checks the opened descriptor with `os.SameFile` against the earlier Lstat result.
- The local decoder checks compressed-source size and reserves pixel/working surfaces before reading/copying or decoding. This avoids the previous poster path's eager `os.ReadFile` copy before memory admission.

**Architecture documentation**
Adds the corresponding working-set descriptions to encryption, media-streaming, and transfers/mounts documentation.

### Regression tests added
- Random-access decryptor: rejects opening when final-chunk reservation cannot fit; rejects a read before storage access when a read-chunk reservation cannot fit; verifies cancellation while waiting for the chunk reservation.
- Mount staging: verifies plaintext buffer refusal before source reads; encrypted buffer refusal before reads; and staged-file hash buffer refusal before reading.
- Resumable download: verifies rejection before allocation, release after use, and cancellation while waiting.
- Desktop poster: verifies empty/non-regular entries are skipped, output is a non-empty JPEG, and an oversized frame is rejected without advancing the file offset.

### Root cause / motivation
Earlier memory-budget work covered thumbnails, range-cache reads, fMP4 work and Telegram upload parts. This commit adds missing reservations for other concurrent transient buffers that could otherwise multiply across parallel resumable-download workers, staging operations, random-access decryptors and poster generation.

### Status
**Process-budget admission extended across the inspected call sites.** The reservations are acquired before the corresponding bounded buffer allocations or source/storage reads. The desktop poster path shares the existing one-at-a-time local decode slot, avoiding a nested-slot deadlock.

### Classification
Process-wide memory-budget extension / bounded streaming buffers / random-access encrypted reads / desktop preview working-set control.

### Pros
- Reservations are acquired before the corresponding buffer allocation and, where relevant, before source/storage reads.
- Concurrent cloned decryptors, download workers and staging operations share the same process budget.
- Context cancellation is propagated for random-access reads and resumable-download workers.
- Tests assert that denied admission occurs before source/storage reads and that reservations are released.
- Poster generation avoids eagerly loading the mpv frame into a Go byte slice before the local decoder checks its size and pixel budget.

### Caveats and remaining boundaries
- `verifyOpenedStagedFile` uses `context.Background()` for its reservation because `DiskStagingStore.Open` has no context parameter. If the buffer cannot fit alongside current reservations, this call waits for release but cannot be cancelled by its caller. This is an API-level cancellation limitation, not a demonstrated deadlock.
- The process budget covers the bounded Go working buffers described here; it is not an RSS or operating-system cap. The external mpv process, WebView and native decoder/codec internals can use additional memory, as the Settings disclaimer already states.
- The random-access reservation accounts for the decryptor's internal chunk scratch, not the caller-owned `dst` buffer.
- The desktop native decode path uses the frame's path for native metadata/decode operations after opening and validating its descriptor. The poster workspace is private (created with `MkdirTemp`), which narrows replacement exposure, but the native decoder does not consume the already-open descriptor directly.

### Tests / CI
The commit is a code change and does not carry `[skip ci]`. New tests are present but were not run locally in this audit. Current GitHub check-runs query for #348 returns zero checks; combined status is pending with no status entries. No CI pass is claimed. The source repository requires Go 1.26.11; the available local toolchain recorded in prior audit notes is Go 1.23.2.

---

## Checkpoint after commit 348

- **Diffs reviewed and documented:** 348 / 522.
- **Last audited source SHA:** c830f926ea14464a67085188e0c5b9e1f6eeff87 (#348).
- **Next source SHA:** 06c2f347001179a9a61b2d4012f6a86db456cb90 (#349, START-HERE standing rules and refreshed agent prompt).
- **Remaining PR #2 commits:** 174 (349–522).
- **Unavailable-volume recovery (#341):** extends the Settings reset predicate to include runtime `cacheLocationError` even when the startup issue is empty; adds a DOM test. Eleven garbled strings across fa/he/ja/ko/pl/uk catalogs are replaced with English fallbacks.
- **Owner workflow notes (#342, #344, #347):** record 10-minute commit cadence, at most one CI-triggering code commit per 10 minutes, no `[skip ci]` on code, and continue independent work while CI runs. These are review instructions, not product code.
- **Truncation defect and repair (#343–346):** #343 records that #339 had literally committed a cut-off Go file ending with `base := fil` and a `...[32751 more characters cut]` line; `.review/AGENT-LOG.md` was also truncated. #345 restores the complete 90,015-byte, 82-test `datadir_test.go`, moves the pending-staging regression into a dedicated `cache_cleanup_recovery_test.go`, restores the main agent log to its complete 5394bfb checkpoint, and adds a companion file for later recovered records. #346 records reviewer-reported run 48176650493 with all 11 jobs green, including iOS, Darwin and WebKit. This audit could not independently retrieve the run; the green result is attributed to the source reviewer.
- **Memory-budget expansion (#348):** adds pre-allocation reservations for TDE1 random-access final/read chunks, plaintext/encrypted mount staging and staged-file hashing, 1 MiB resumable-download worker/verification buffers, and desktop local poster/thumbnail processing. Focused tests are added across crypto, mountwrite, file transfers and desktop thumbnails. No local tests were run and no #348 CI checks/statuses are attached; status is pending.
- **#348 caveat:** staged-file hash verification uses a background context because the Open API does not accept caller context; it can wait for budget release but cannot be cancelled by its caller. The process memory setting still does not cap mpv, WebView, native decoder or OS memory.
- **Toolchain/testing limits:** no local Go/Vitest tests were run. The repository requires Go 1.26.11; available local Go is 1.23.2.
- **Source PR #2:** checked via GitHub API on 2026-12-21; open, not draft, not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. No PR state or branch-topology action was performed.












---

## 349 — 06c2f347001179a9a61b2d4012f6a86db456cb90

**Message:** review: START-HERE standing rules, copy-paste agent prompt, refreshed directive [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 07:27:41 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/06c2f347001179a9a61b2d4012f6a86db456cb90  
**Files:** .review/DIRECTIVE.md; new .review/PROMPT.md; new .review/START-HERE.md.

### Changes
Introduces a reviewer-owned session entry point and reusable copy-paste prompt for external coding agents. START-HERE establishes an explicit precedence order for standing owner rules, the current directive and review workflow. It codifies a 10-minute progress heartbeat, CI on every code commit (never [skip ci] on code), at most one CI-triggering code push per 10-minute window, continued independent work while CI runs, real UTC timestamps and commit SHAs, defect-first prioritisation, append-only review/agent logs, branch isolation and owner-only PR actions. The new prompt carries the same instructions into a fresh agent session.

The directive is refreshed to remove the older one-run-per-four-code-commits cadence and to make the current Phase R memory-budget work, whole-PR bug sweep and Phase C wrap-up explicit. The Phase R technical scope and prior reviewer rulings are retained.

### Assessment
**Process/documentation change only.** It does not change TDrive runtime behavior or add tests. The standing rules improve continuity and CI discipline, while also imposing a high-frequency log/commit cadence that can generate substantial review metadata. No product correctness claim follows from this commit.

### Classification / tests
Agent operating instructions / review workflow / session continuity. Documentation-only; [skip ci] is appropriate.

---

## 350 — 5750859816f124059c6dffc3cd2935fb72b5cbe3

**Message:** R: record session start and run 333 [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 07:37:40 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/5750859816f124059c6dffc3cd2935fb72b5cbe3  
**Files:** .review/AGENT-LOG.md (append-only session and validation record).

### Session and CI record
Records a fresh session start against head #349, including fetching/rebasing the feature branch and reading the current START-HERE, DIRECTIVE, README, newer review entries and recent agent-log tail. It records the then-current defect list as having no active unaddressed defect; the historical Linux mount-path and datadir truncation issues were considered repaired at that point.

The commit adds the complete job ledger for run **48247400632** on #348 (c830f92): Tests/frontend, targeted race, static/vulnerability analysis, generated bindings, Browser contracts, WebKit, Linux and Windows Wails, Darwin/arm64, Android and iOS all PASS; Windows Store sideload is SKIPPED by workflow configuration. This is source agent-log evidence; the current audit's commit-specific Actions lookup did not independently retrieve a run.

The R status note marks R1 and the listed R2 guards (aggregate range cache, direct image decode, fMP4, thumbnail decode, random-access decryptor, resumable downloads and mount staging) as implemented and green on #348. R3 is still partial pending the explicit concurrent stress test and a consolidated active-limit/mobile/unknown-RAM bug hunt.

### Assessment / classification
Session continuity, run ledger and memory-budget status report. No source code or test changes; [skip ci] is appropriate. The CI result belongs to #348, not to this log-only commit.

---

## 351 — 5400736b7cb44d1c1c78166051a89c7600a2eed1

**Message:** R3: make transient budget stress deterministic  
**Author/date:** Deepesh J — 2026-12-09 07:50:39 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/5400736b7cb44d1c1c78166051a89c7600a2eed1  
**Files:** backend/memorylimit/budget_test.go.

### Code/test change
Replaces a scheduler-dependent microsecond sleep in TestBudgetStressReservationsNeverExceedLimit with a barrier-controlled stress case. Ninety-six workers each perform four 16-byte reservations against an isolated 256-byte NewBudget. The first 16 reservations are deliberately held together; the test waits for 16 admission notifications, asserts both current usage and observed peak equal 256 bytes, then releases the first wave. After all workers finish, the test asserts peak use never exceeded the budget and all reservations were released (final usage zero).

The test uses a buffered error channel and a deferred sync.Once release to unblock the first wave on early failure. It does not change the production Budget implementation.

### Defect exposed by CI
Run **48255519885** (run 336) on this exact commit failed in TestBudgetStressReservationsNeverExceedLimit after the workflow's 10-minute Go-test timeout. Reviewer inspection in #354 identifies the specific test defect: after the initial 16 workers pass the barrier and are released, the remaining workers can subsequently make their first reservation and each also sends a notification at j == 0. The channel has capacity 16, but the coordinator consumes only the original 16 notifications. Later workers can therefore block sending while still holding their reservations; once the channel fills, no blocked worker can release its reservation, and the test deadlocks. This is a test-harness deadlock, not evidence of a defect in the production Budget admission algorithm.

The same run also had one WebKit media-contract timeout at e2e/biometric.spec.ts:295 during page.reload(); this was separately tracked as potentially transient. The run's reviewer-reported ledger says race, static, bindings, Browser, Linux, Windows, Android, iOS and Darwin/arm64 passed; Windows Store sideload was skipped.

### Classification / tests
Deterministic concurrency regression test / test-harness deadlock. The CI failure is direct reviewer-log evidence. No local Go tests or gofmt were run in this audit.

---

## 352 — 2502de604de0253676680ed59c3ead9ecbeefcad

**Message:** R3: record deterministic budget stress audit [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 07:54:18 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/2502de604de0253676680ed59c3ead9ecbeefcad  
**Files:** .review/AGENT-LOG.md (append-only R3 design/test and caller-audit notes).

### Review record
Documents the deterministic stress-test design and records a ProcessBudget/synctest call-path audit. It checks the memorylimit tests, upload concurrency/control tests, mountDAV lock-upload tests, backup-rendition worker tests, auth-startup tests, random-access tests, resumable-download tests and mount staging. The log's conclusion is that the current synctest test paths either use isolated budgets created inside the bubble or fakes that do not reach the ProcessBudget-backed production paths; it finds no current test path signalling a process-wide budget from outside its synctest bubble.

The note explicitly leaves R3 and the broader bug hunt incomplete pending CI plus active-limit/cancellation and architecture-boundary review.

### Classification / tests
Review-log-only caller inventory; no code change. The CI run was queued at the time of this entry. [skip ci] is appropriate.

---

## 353 — a09587b0fe35ce77f2aad62712fda4d6b548a374

**Message:** review: rolling state handover (sessions end abruptly), AGENTS.md binding with re-read points [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 08:01:53 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/a09587b0fe35ce77f2aad62712fda4d6b548a374  
**Files:** .review/PROMPT.md; .review/START-HERE.md.

### Changes
Strengthens the session protocol around abrupt agent termination. Every push, including a code push, must carry a compact rolling state/handover entry in AGENT-LOG: head SHA, current item/sub-step, done and remaining work, exact next step, open questions and last CI result. A new session must assume its predecessor stopped mid-item and reconcile the newest state entry with git history and CI.

It also makes root AGENTS.md and CONTRIBUTING.md binding: read both at each session start; consult the task-specific architecture guide before a new item; re-check generated-file commands and verification instructions before every code push; and skim the guide roughly hourly. The prompt is updated to reflect this order and the in-every-push handover rule.

### Assessment
This improves resumability and explicitly places project-level coding, architecture, generated-file and verification rules above the reviewer directive for code/architecture questions. It is still process documentation only; no product code or tests change. One operational implication is that the state note must be included in the same pushed unit as each code change, rather than deferred to a later log commit.

### Classification / tests
Agent session safety / handover protocol / binding project instructions. Documentation-only; [skip ci] is appropriate.

---

## 354 — d8e52fb35f0fa98c06982f8866b193fe8888b88a

**Message:** review: DEFECT D-R3-1, budget stress test deadlocks on a 16-slot admit channel [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 08:08:50 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/d8e52fb35f0fa98c06982f8866b193fe8888b88a  
**Files:** .review/REVIEW.md (review finding).

### Defect D-R3-1
Records the run 48255519885 timeout and pinpoints the stress-test notification deadlock in #351. The test creates firstWaveAdmitted with a 16-entry buffer and consumes only the initial 16 notifications. However, every worker sends once at j == 0, including workers admitted after the first wave is released. Since sends happen before the worker releases its reservation, later notifications can fill the channel and block workers while they retain reserved bytes. The coordinator is no longer reading the channel, so the workers stop releasing capacity and wg.Wait() never finishes.

The proposed remedy is either a notification buffer sized to all 96 workers or a nonblocking notification send. It also requests a bounded completion wait so a recurrence fails quickly rather than consuming the workflow's 10-minute package timeout. The reviewer separately flags the one WebKit biometric reload timeout for observation rather than immediate attribution to the memory change.

### Status / classification
**DEFECT D-R3-1: test-only deadlock; fix required before continuing.** Reviewer instruction, no product code change. The defect is explicitly prioritised ahead of the remaining Phase R queue.

---

## 355 — 4280b84b3c89311de53f5b69a1eb706636bd65c5

**Message:** R3: record session recovery and run 336 ledger [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 08:55:54 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/4280b84b3c89311de53f5b69a1eb706636bd65c5  
**Files:** .review/AGENT-LOG.md (append-only CI and session-recovery record).

### Changes / CI ledger
Adds the complete run 336 record for head #351. Tests/frontend failed because the stress test timed out after 600.108 seconds. The goroutine dump is recorded as showing the main test waiting at wg.Wait() and workers blocked sending to firstWaveAdmitted. Race detector, static/vulnerability analysis, generated bindings, Browser contracts, Linux and Windows Wails, Darwin/arm64 Wails, Android and iOS passed; WebKit had one unrelated biometric reload timeout (44 passed, 1 failed); Windows Store sideload was skipped by workflow configuration.

The session-recovery entry says the branch was fetched/rebased to #354, the new DEFECT takes priority, and the exact next step is to repair the test-only channel-capacity problem and bound worker completion. It explicitly says local Go test/gofmt execution was unavailable.

### Classification
Session recovery / CI ledger / test-failure handover. Documentation-only; [skip ci] is appropriate. The run result is attributed to the source agent/reviewer log; direct Actions queries in this audit did not return workflow/check entries for the code SHA.

---

## 356 — 3eb12731145d9c99ffa16b684447e95a071d6308

**Message:** D-R3-1: unblock budget stress test workers  
**Author/date:** Deepesh J — 2026-12-09 08:57:09 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/3eb12731145d9c99ffa16b684447e95a071d6308  
**Files:** backend/memorylimit/budget_test.go; .review/AGENT-LOG.md.

### Fix
Changes firstWaveAdmitted capacity from firstWave (16) to workers (96), matching the maximum one notification per worker because the send is guarded by j == 0. This permits all workers that later obtain their first reservation to report admission without blocking on an unread channel. The initial barrier still consumes 16 notifications and verifies the budget is exactly full before release.

It also replaces the unbounded wg.Wait() with a completion channel and a 10-second timeout. The existing deferred sync.Once release remains to unblock the initial barrier on early exit. The only runtime source file changed is the test file; the production Budget implementation and call sites are untouched.

### CI closeout evidence
The next source reviewer record (#358) explicitly closes D-R3-1 on this commit and reports run **48265819750**: Tests/frontend PASS (the stress test no longer hangs), targeted race detector PASS, WebKit media contracts PASS (the earlier one-off biometric timeout did not repeat), plus Android, Windows, static analysis, generated bindings and Browser contracts PASS. At that reviewer-record timestamp, Linux was still running and iOS plus Darwin/arm64 were waiting for a Mac runner; do not describe this as a fully green platform matrix. The audit's own workflow/check API lookups for #356 returned zero run/check entries and pending combined status, so the successful jobs are attributed to the subsequent source reviewer note, not independently retrieved Actions payloads.

The appended bug-hunt note checks that the notification is sent at most once per worker, the barrier still consumes the first 16 notifications, the release channel remains protected by sync.Once, and no production Budget path changed. It records no local go test -count=20 -race ./backend/memorylimit/ or gofmt execution.

### Status / classification
**D-R3-1 closed by test-only fix; reviewer-reported targeted CI verification passed.** This does not complete the remaining R1/R2 active-limit and cancellation audit or the wider Phase R bug hunt.

---

## Checkpoint after commit 356

- **Diffs reviewed and documented:** 356 / 522.
- **Last audited source SHA:** 3eb12731145d9c99ffa16b684447e95a071d6308 (#356).
- **Next source SHA:** 641f426e9f0bf4ff3c87bb976d4759f03aa01810 (#357, record run 48265819750 and current Phase R audit state).
- **Remaining PR #2 commits:** 166 (357–522).
- **#349/#353 process rules:** START-HERE and PROMPT formalise a session-start checklist, a 10-minute heartbeat, CI on every code push, a maximum of one CI-triggering code push per 10 minutes, parallel work while CI runs, defect-first priority and an in-every-push state handover. #353 makes AGENTS.md/CONTRIBUTING.md mandatory reference material at session start and requires re-reading task-specific architecture and verification/generated-file instructions at the relevant checkpoints.
- **#350/#355 session records:** #350 reports run 48247400632 on #348 as 11 executed jobs green (Windows Store sideload skipped), and marks R1/R2 broadly implemented while R3 and the caller/active-limit bug hunt remain partial. #355 records the full failure ledger for run 48255519885.
- **#351/#354/#356 test regression and repair:** #351 replaces scheduler-dependent sleeping with a 96-worker, 256-byte, 16-byte-per-reservation barrier test. CI exposes a test-only deadlock: workers admitted after the first wave also send a notification, but the 16-slot channel is no longer drained; those workers block while holding reservations. #354 documents D-R3-1. #356 enlarges the channel to 96 entries and adds a 10-second completion timeout; no production memory-budget implementation changes.
- **#352 caller audit:** the source log inspects current synctest paths across memorylimit, upload, mountDAV, backup rendition, auth startup, random-access decryptor, resumable downloads and staging. Its conclusion is that current synctest cases do not cross-signal the process-wide ProcessBudget from outside their bubble; future tests that add these production paths should repeat the audit.
- **CI:** run 48255519885 on #351 failed Tests/frontend due to the Go test deadlock and had one WebKit biometric reload timeout; reviewer logs report other executed jobs green and Windows Store sideload skipped. Reviewer commit #358 later reports run 48265819750 on #356 passed Tests/frontend, targeted race and WebKit (the timeout did not repeat), plus Android, Windows, static, bindings and Browser. Linux was still running and iOS/Darwin waiting at that record. The direct Actions/check lookups in this audit returned zero run/check entries for #356; attribute the partial green evidence to the source reviewer record. No local Go test/gofmt was run.
- **Phase R remains in progress:** the R3 stress-test defect is closed, but the active-limit/cancellation audit and remaining R1/R2 bug hunt are still queued. Do not infer Phase R completion from this batch.
- **Source PR #2:** checked via GitHub API on 2026-12-21; open, not draft, not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. Source repository remains read-only.

---

## 357 — 641f426e9f0bf4ff3c87bb976d4759f03aa01810
**Message:** D-R3-1: record CI handover and audit state [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 09:00:17 UTC  
**Files:** .review/AGENT-LOG.md.

Records the #356 stress-test fix and hands over the remaining R1/R2 active-limit and cancellation audit. Run 48265819750 on #356 was queued at the handover capture; the prior run 48255519885 had the stress-test deadlock and one WebKit timeout. Log-only; [skip ci] is appropriate.

---

## 358 — 3281aeac237f81bf3e5be8b074a63c48e717ae94
**Message:** review: D-R3-1 closed on 3eb1273 (Tests + WebKit pass in run 48265819750) [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 09:10:00 UTC  
**Files:** .review/REVIEW.md.

Closes D-R3-1. Reviewer-reported run **48265819750** passed Tests/frontend, targeted race and WebKit; Android, Windows, static analysis, generated bindings and Browser contracts also passed. Linux was still running and iOS/Darwin/arm64 were waiting for a Mac runner. The earlier WebKit biometric reload timeout did not repeat. This is a partial platform closeout, not a complete all-platform green result. Review-only; [skip ci] is appropriate.

---

## 359 — 12ae5e386a4007bfd900442668e3aa53bc193f17
**Message:** R2(b): preview oversized external images within budget  
**Author/date:** Deepesh J — 2026-12-09 09:16:06 UTC  
**Files:** .review/AGENT-LOG.md; backend/media/external.go; backend/media/external_access_test.go; frontend file-viewer module/store/modal and DOM test; 24 desktop locale catalogs.

### Code changes
External Telegram/channel images previously attempted direct original-image admission and failed if the original pixel size or ProcessBudget reservation could not fit. #359 routes these opens through the shared admitViewerImage(ctx, session, true) path. When the original is too large or over budget, the viewer may receive a bounded JPEG preview (1600 px maximum edge, 4 MiB compressed output) with a decoded-surface reservation. Cancellation, malformed input and unrelated errors still propagate. Original logical-file identity/name/size metadata remain unchanged; only bytes served by the view session are substituted. OpenResult.ImagePreview communicates the substitution.

### UI and tests
The frontend carries the imagePreview flag through viewer state and shows a localized “Resized preview” note only for substituted bytes; a normal image open resets it. The backend regression forces a 64×48 JPEG over a 16-pixel original limit and checks the preview, original metadata, reservation and release on close. A DOM test checks visible and reset note states. The new string is added to all 24 desktop locale catalogs.

### Caveat / CI
The source viewer remains read-only; the shared modal hides its Download button when readOnly is true. This commit adds a preview note but no new in-modal original-quality download action. Run **48269004944** is recorded in the source log as passing Tests/frontend, race, Browser, bindings, static analysis and Android. Windows Wails failed in an unrelated mountfs timeout while changed media/nativeplayer packages reportedly passed; Linux was running and Mac/WebKit queued. Direct Actions retrieval returned 404, so attribute this to the source log. No local Go/Node tests were run in this audit.

Classification: external image admission / bounded preview fallback / UI state.

---

## 360 — 1492b076c5b5e67ce5031f7f9e135e498445310c
**Message:** R2(b): record pushed head and CI handover [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 09:16:47 UTC  
**Files:** .review/AGENT-LOG.md.

Records the #359 code head, external-image fallback, original metadata retention, preview flag, UI test and locale entries. Leaves run 48269004944 verification and the R2/Phase R audit in progress. Log-only; [skip ci] is appropriate.

---

## 361 — 151143f228135305c000b4f5fe032cf6bf17510a
**Message:** R2(d): budget native seek-preview image decode  
**Author/date:** Deepesh J — 2026-12-09 09:26:33 UTC  
**Files:** .review/AGENT-LOG.md; backend/nativeplayer/seek_overlay.go and test; docs/architecture/media-streaming.md; internal/app/native_media.go and test.

### Code changes
Adds a separate guard for the native Windows seek-preview overlay. The Wails bridge caps the base64 payload at the encoded length for 8 MiB before DecodeString. The platform-neutral decoder accepts JPEG/PNG only, reads DecodeConfig before image.Decode, caps source frames at 24 MP and output at 2048 px per side, and reserves compressed bytes plus source and destination 4-byte pixel surfaces from ProcessBudget. It checks decoded format/dimensions against preflight metadata, scales and converts RGBA to BGRA for the Windows DIB. Architecture docs are updated.

### Tests / accounting edges
Tests cover refusal one byte below the calculated surface budget, success with enough budget, reservation release and early rejection of oversized encoded input. Two residual accounting gaps are visible:
- ShowNativeSeekThumbnail calls base64.DecodeString before the composer reserves len(data). The 8 MiB cap bounds one request, but concurrent bridge calls can allocate multiple compressed buffers before admission.
- The composer releases its reservation when returning the Go pixel slice. The Windows caller subsequently allocates a system-owned DIB and copies those pixels; that DIB and brief Go-buffer/DIB overlap are outside ProcessBudget accounting.

These are bounded native-memory/accounting gaps, not evidence of an unbounded decoder. Run **48270779018** is recorded in the following agent log as passing Tests/frontend, race, static, bindings, Browser, Android, Linux and Windows; WebKit/iOS/Darwin were still queued. Direct Actions lookup returned 404. No local Go tests or gofmt were run.

Classification: native seek-overlay decode limits / memory admission / Windows rendering.

---

## 362 — 3cc742817370b1af3ab9d4a61d6edee679af368c
**Message:** R2(d): record pushed head and CI handover [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 09:27:07 UTC  
**Files:** .review/AGENT-LOG.md.

Records the #361 code head, tests and architecture note, and hands over inspection of run 48270779018 plus the remaining R2/Phase R sweep. Log-only; [skip ci] is appropriate.

---

## 363 — f0d81a605de32f6d37649ee740a0aff40a7beb76
**Message:** review: spec audit vs public-shed-1 (SPEC-MATRIX 63 rows), DEFECTs D-R4-1..4, DIRECTIVE adds V + X [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 09:35:59 UTC  
**Files:** .review/DIRECTIVE.md; .review/REVIEW.md; new .review/SPEC-MATRIX.md.

### Specification matrix and new workstreams
Creates a 63-row matrix from two external issue specifications and PR-specific R1/R2/R3 requirements. Initial counts: 26 tested (T), 10 implemented but untested (U), 16 partial (P), 9 missing (M), 2 contradicting the spec (C). Every row must become T (a test that fails without the code) or D (owner decision) before READY. New workstreams:
- V: verify rows in data-loss/recovery order, then memory-budget gaps, measurements, path edges and remaining requirements; update evidence with relevant code.
- X: adversarial checks for nested cache roots, unavailable/read-only/full volumes, symlink replacement, simultaneous instances, power loss during preference replacement, offline logout, limit changes during active work, huge/starved reservations, shutdown cancellation and long/non-ASCII Windows paths.

Evidence rules now require a run ID for green claims on the exact commit and static-analysis output inspection for gofmt after every Go push.

### Priority defects
- **D-R4-1:** cache selection can accept a new custom root nested in or containing the current custom cache; old-cache cleanup may recursively remove active cache and mount staging.
- **D-R4-2:** an offline previous volume can consume the five-attempt cleanup retry budget; dropping the journal can orphan pending mount writes.
- **D-R4-3:** gofmt violations are reported in backend/memorylimit/limit.go, backend/datadir/cache_location.go, internal/app/cache_location.go, backend/datadir/cache_cleanup.go and backend/services/file/service.go.
- **D-R4-4:** a waiter in Budget.Reserve can return ErrReservationTooLarge after SetLimit lowers the limit below its request, rather than remaining waitable or following a downsize/retry policy.

The matrix also flags staging on a RAM disk as a volatile-storage contradiction; offline cleanup; free-space checks; plaintext clearing; measurements and constrained-memory runs; the 70% transient-budget assertion; shutdown cancellation; reservation fairness; preview memory messaging; Custom boundary UI cases; and manual Phase C scenarios. These are reviewer requirements or open findings, not all independently reproduced failures.

Classification: reviewer specification and defect triage; no product source or tests changed. [skip ci] is appropriate.

---

## 364 — f8bddb44b5edd082418d0f34738b937869961785
**Message:** D-R4-1: prevent overlapping active cache cleanup  
**Author/date:** Deepesh J — 2026-12-09 09:43:53 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md; backend/datadir/cache_cleanup.go and datadir_test.go; docs/architecture/cache-storage.md; internal/app/cache_location.go and test.

### Data-loss fix
At selection time, the candidate TDrive cache directory is compared with the active custom TDrive cache. Parent/child overlap is rejected; reselecting the exact active base remains allowed (case-insensitive path comparison on Windows). datadir.PathsOverlap checks lexical containment and existing filesystem aliases, including junction/symlink aliases and suffixes beneath existing parents.

At startup, cleanup applies the same overlap check before recursive removal. A journal record overlapping the active cache is retained without consuming a retry, so it may be safely collected after a later switch. The architecture cache-storage guide documents the rule.

### Regression tests / matrix
TestValidateCacheBaseRejectsOverlapWithCurrentCustomCache covers a candidate inside the active cache, a candidate base containing the active cache, and exact active-base reselection. TestCleanupPendingCacheLocationsPreservesActiveNestedCache keeps both markers, staged mount-write bytes and a zero-attempt cleanup record when an outer old cache contains the nested active cache. SPEC-MATRIX CL-10 is changed from P to T in the same commit, but the reviewer later says this is provisional until the tests pass on a compiling head.

### Compile defect and CI
The new Windows comparison calls strings.EqualFold but internal/app/cache_location.go does not import strings. A subsequent reviewer record (#366) reports run **48273784230** failed Tests/frontend, Static analysis, Linux Wails and Android with undefined: strings at line 318. Neither new D-R4-1 test ran on this head. The next code commit (#367) adds the missing import; that corrected head is outside this batch and still requires its own CI evidence.

### Residual risks
An alternative junction spelling of the exact active cache may be rejected unless its path string is identical (case-insensitive on Windows); the new tests do not explicitly cover that alias-spelling case. The reviewer also notes that retained overlap records generate a warning on every startup with no user-visible notice; this low risk is accepted for the PR but should be included in known limitations.

Classification: active cache-root overlap protection / cleanup journal safety / regression tests. **Conceptually correct fix, but #364 is compile-broken and its new tests are unverified until corrected-head CI passes.**

---

## Checkpoint after commit 364

- **Diffs reviewed and documented:** 364 / 522.
- **Last audited source SHA:** f8bddb44b5edd082418d0f34738b937869961785 (#364).
- **Next source SHA:** 896b8d727c21f8bd4bf6a7e5940b9b2cacd4c066 (#365, D-R4-1 verification handover).
- **Remaining PR #2 commits:** 158 (365–522).
- **D-R3-1 (#357–358):** closed by the #356 test-only fix. Reviewer run 48265819750 reports Go/frontend, race and WebKit passing; Linux was still running and iOS/Darwin waiting for Mac.
- **External image preview (#359–360):** bounded preview fallback applies to external Telegram images; original metadata remains intact, preview substitution is flagged and visible, tests cover backend reservation/release plus DOM note/reset, and translations were added to 24 desktop locales. Run 48269004944 is source-log-reported green for Tests/frontend, race, Browser, bindings, static and Android; Windows Wails failed in an unrelated mountfs timeout; other platform jobs were still running/queued.
- **Native seek overlay (#361–362):** compressed input capped at 8 MiB, source limited to 24 MP, output to 2048 px, JPEG/PNG only, and source/output Go surfaces plus compressed bytes reserved. Base64 decoding still allocates before admission and the later native DIB is outside ProcessBudget. Run 48270779018 is source-log-reported green for Tests/frontend, race, static, bindings, Browser, Android, Linux and Windows; WebKit/iOS/Darwin were queued.
- **Specification reset (#363):** initial matrix counts T 26, U 10, P 16, M 9, C 2; every row must reach T or D before READY. New V/X workstreams require spec verification and adversarial testing. Priority defects: D-R4-1 active-cache overlap/data loss; D-R4-2 offline-volume cleanup records dropped after retry expiry; D-R4-3 gofmt issues in five files; D-R4-4 waiters fail after a limit decrease.
- **D-R4-1 (#364):** selection and cleanup reject parent/child overlap with active custom cache, and tests intend to preserve markers and staged bytes. CL-10's T status is provisional.
- **Build failure:** #364 omits the strings import required by strings.EqualFold. Reviewer run 48273784230 reports compile failures in Tests/frontend, Static, Linux and Android; the new overlap tests were not run. #367 adds the import, to be audited next.
- **Outstanding work:** D-R4-2, D-R4-3, D-R4-4 and the broader matrix/V/X work remain open. No local Go/Node/Vitest/gofmt tests ran; source requires Go 1.26.11, while available Go is 1.23.2.
- **Source PR #2:** previously checked on 2026-12-21 as open, not draft and not merged. No PR-state or branch-topology action was performed.

---

## 365 — 896b8d727c21f8bd4bf6a7e5940b9b2cacd4c066

**Message:** D-R4-1: record CI handover [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 09:44:37 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md.

Records the #364 active-cache-overlap implementation and its pending run 48273784230. The agent explicitly leaves CL-10 as P until the nested-cache tests pass on a compiling CI head, and queues D-R4-2 offline-volume retry semantics next. Log/matrix-only handover; [skip ci] is appropriate.

---

## 366 — 3e91741d4b7c94869f15ffcc0e835e9fbac5a71e

**Message:** review: DEFECT D-R4-5 (f8bddb4 does not compile: missing strings import), compile gate, RISK R-R4-6 [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 09:52:20 UTC  
**Files:** .review/DIRECTIVE.md; .review/REVIEW.md.

### Compile defect and strengthened gate
Reviewer identifies that #364 calls strings.EqualFold at internal/app/cache_location.go:318 but omitted the strings import. Run **48273784230** on #364 is reported as failing Tests/frontend, Static and vulnerability analysis, Wails Linux and Android with undefined: strings. Neither new D-R4-1 test ran on this head. The directive moves D-R4-5 to the top: add the missing import, then require Tests/frontend and Static/vulnerability PASS on that exact code SHA before any further code push. The static job is the compile gate for every package.

The reviewer considers the D-R4-1 overlap logic sound, but CL-10 remains P until its two regressions run on a compiling head. It also records R-R4-6: retained overlapping cache-cleanup records emit a warning on every startup without a user-visible notice. Accepted as a low risk for this PR, but the limitation must be mentioned in the final PR body.

Review/process-only change; [skip ci] is appropriate.

---

## 367 — d5e00c0c656eb3cbd7bd0fa298f1fcb56f36ff11

**Message:** D-R4-5: import strings for cache path comparison  
**Author/date:** Deepesh J — 2026-12-09 09:55:45 UTC  
**Files:** internal/app/cache_location.go.

Adds the missing strings import required by strings.EqualFold in the Windows case-insensitive same-active-base comparison. This is a one-line compile correction; it does not change runtime behavior beyond making the already-reviewed branch compile. No generated bindings are changed.

### CI
Reviewer commit #369 reports run **48275836171** on this exact SHA: Tests/frontend and Static/vulnerability PASS. The Go test step reports both internal/app and backend/datadir packages successful, including TestValidateCacheBaseRejectsOverlapWithCurrentCustomCache and TestCleanupPendingCacheLocationsPreservesActiveNestedCache. Generated bindings and Android also pass. The separate macOS Wails job failed the external-image preview regression because its test used an 8 MiB process budget, below the ImageIO sampled decoder's fixed 16 MiB encoded-buffer reservation. That unrelated test-fixture failure is addressed in #371, not a recurrence of the missing-import issue. Other race/browser/platform jobs were still running or queued in the initial reviewer snapshot.

Classification: compile fix for D-R4-1; missing-import defect closed, subject to later Windows alias refinement.

---

## 368 — bf83ea2304fa030fd9762d3c3c9635c2d4355a43

**Message:** D-R4-5: record import fix and compile gate [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 09:56:09 UTC  
**Files:** .review/AGENT-LOG.md.

Records #367's corrected code head and the requirement that the new code head pass Tests/frontend plus Static/vulnerability before proceeding. It retains the unrelated macOS ImageIO test-budget failure as a separate issue and says D-R4-2 must not start before the exact-head compile gate passes. Log-only handover; [skip ci] is appropriate.

---

## 369 — 63984c558723fca9557bc20329c2a56fd3bccc9e

**Message:** review: D-R4-5 + D-R4-1 closed (run 48275836171) [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 10:03:38 UTC  
**Files:** .review/REVIEW.md.

Closes D-R4-5 and the initial D-R4-1 implementation based on run **48275836171** for code SHA d5e00c0. Tests/frontend and Static/vulnerability pass on that exact head; the reviewer notes that the Go test output includes successful internal/app and backend/datadir packages, covering both newly added D-R4-1 tests. CL-10 may now be T. The reviewer explicitly requires the same test-first / failing-run / fix / exact-head pass discipline for D-R4-2 through D-R4-4.

This closes the missing-import compile issue and demonstrates the original parent/child overlap regressions pass. Subsequent Windows CI then identifies one additional path-identity case, handled by #371.

---

## 370 — 0c8cf548ff46e4fd38b1d923a4c31feb7a756b45

**Message:** D-R4-5: record passing compile gates [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 10:03:48 UTC  
**Files:** .review/AGENT-LOG.md.

Records the exact-head run 48275836171 result: Tests/frontend and Static/vulnerability PASS; frontend typecheck, lint, coverage, build, Go tests and Go vet passed; generated bindings and Android passed. It records the two D-R4-1 app/datadir tests as passing.

It also separates the macOS failure: TestOpenExternalImageFallsBackToBoundedPreviewWhenOriginalExceedsPixelLimit used an 8 MiB budget, less than the native ImageIO decoder's fixed 16 MiB encoded-buffer reservation. That is a test fixture problem, not a production compile failure. The log schedules a test-only increase to 32 MiB and records that race, Browser, Linux, Windows, WebKit and iOS results were still running/queued at that point. No source code change; [skip ci] is appropriate.

---

## 371 — 471817014700a03b85076eba3b9094818234beb7

**Message:** D-R4-1: compare active cache directory identity  
**Author/date:** Deepesh J — 2026-12-09 10:20:12 UTC  
**Files:** .review/AGENT-LOG.md; backend/media/external_access_test.go; internal/app/cache_location.go.

### Windows active-root identity refinement
Run 48275836171 exposed a Windows-only regression in the exact-active-cache test. EvalSymlinks can return an 8.3/short-name spelling while the persisted active cache preference retains the long path. The prior string equality and EqualFold check therefore did not recognise that both paths referred to the same directory.

#371 keeps the string checks, then, when they do not match, stats active.Base and compares the opened selected-root handle's FileInfo with the active base's FileInfo using os.SameFile. If the filesystem identities match, reselecting the active root remains allowed; otherwise the parent/child overlap guard still applies. This avoids mistaking a Windows short-name alias for a distinct overlapping cache root.

### macOS external-image test fixture
The same commit raises the test's temporary process-budget limit from a fixed 8 MiB to previousUsed + 32 MiB. The macOS native ImageIO sampled decoder reserves a fixed 16 MiB encoded working buffer, so 8 MiB could never satisfy this test even though the preview path itself was bounded. This is a test-only headroom adjustment; production preview logic is unchanged.

### CI / classification
The subsequent #373 agent-log ledger reports run **48280084965** on this exact #371 SHA. Tests/frontend, Static/vulnerability, race, generated bindings, Browser, Android, Linux Wails, Windows Wails and macOS Wails all passed. It specifically records the Windows exact-active-cache regression passing and the adjusted macOS external-image preview test passing. WebKit and iOS were still queued; Windows Store sideload was skipped. Direct workflow-run/job retrieval in this audit returned no run (the GitHub Actions endpoints returned empty/404), so these outcomes are attributed to the source agent log and its #373 final ledger, not independently retrieved CI job objects.

Classification: Windows canonical-path identity correction plus macOS test-fixture headroom; code and test changes.

---

## 372 — 46faee667246455fb524e1189942c42273b2fc6e

**Message:** D-R4-2: record offline-volume regression preparation [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 10:30:30 UTC  
**Files:** .review/AGENT-LOG.md.

Hands over the run-349 state on #371 and starts preparing D-R4-2. The agent records that the offline-volume test-only patch is prepared locally but not yet pushed: run cleanup six times while the previous volume is missing, verify the pending record remains at zero attempts, then remount and recover the staged mount-write data. Permanent invalid-root failures must still expire after five attempts. The intended production cleanup fix and architecture/matrix update are deliberately separate and not yet pushed. Log-only handover; [skip ci] is appropriate.

---

## Checkpoint after commit 372

- **Diffs reviewed and documented:** 372 / 522.
- **Last audited source SHA:** 46faee667246455fb524e1189942c42273b2fc6e (#372).
- **Next source SHA:** 05637594fade54eccbf59718ec6158923546a1f9 (#373, final run-349 platform ledger).
- **Remaining PR #2 commits:** 150 (373–522).
- **D-R4-5 / missing import:** #366 identified the omitted strings import; #367 fixed it. Reviewer run 48275836171 on d5e00c0 passed Tests/frontend and Static/vulnerability, including both D-R4-1 regression tests in internal/app and backend/datadir. D-R4-5 and the initial D-R4-1 acceptance were closed by #369.
- **Windows active-root alias:** run 48275836171 later exposed a Windows short-name/long-name path spelling mismatch in the exact-active-root case. #371 uses os.SameFile on the opened selection and active base to recognise identical directory objects while retaining the overlap rejection for distinct roots.
- **macOS image-preview test:** #370 documented that the test's 8 MiB limit was below ImageIO's 16 MiB encoded-buffer reservation. #371 changes the test to previousUsed + 32 MiB; production preview code is unchanged.
- **Run 48280084965 on #371:** source agent log and #373 final ledger report Tests/frontend, Static/vulnerability, race, bindings, Browser, Android, Linux, Windows and macOS Wails PASS. WebKit and iOS remained queued; Windows Store sideload was skipped. Workflow-run/job retrieval returned empty/404 during this audit, so attribute results to the source log.
- **D-R4-2 next:** #372 says a test-only change is prepared locally for six offline-volume cleanup attempts, preservation of a zero-attempt record and staged bytes, remount recovery, and retaining the five-attempt bound for permanently invalid roots. It is not yet pushed at #372.
- **D-R4-3 and D-R4-4:** formatting and limit-decrease waiter defects remain outstanding in the reviewer queue. Broader V/X and Phase A/C matrix work also remains.
- **No local Go/Node tests or gofmt were run.** Source requires Go 1.26.11; available local Go remains 1.23.2. No source PR state or branch actions were performed.

## PR #2 commit-by-commit audit — commits 373–392

Twenty consecutive source commits were reviewed at their exact SHAs. Each commit's diff was fetched; implementation changes were cross-checked against surrounding source, tests, and review/agent handovers. CI run results below are attributed to source logs because direct Actions run/job retrieval returned 404 in this audit session.

### 373 — 05637594fade54eccbf59718ec6158923546a1f9
**Message:** D-R4-2: record run 349 platform ledger [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 10:34:45 UTC  
**Files:** .review/AGENT-LOG.md.

Log-only commit. It appends the final observed run-349 ledger (48280084965) for #371. The log reports Tests/frontend, generated bindings, Browser contracts, Android, Static/vulnerability, targeted race, Linux Wails, macOS Wails and Windows Wails as successful. It specifically says the Windows active-cache identity regression and macOS bounded-preview fixture passed. WebKit and iOS were still queued; Windows Store sideload was skipped. This is not a complete platform-matrix pass. The [skip ci] handover is appropriate.

**Classification:** CI ledger only; no source behaviour changed.

### 374 — b564daf32b1786a927e05eed9ca2acc44ab48198
**Message:** D-R4-2: reproduce offline cache cleanup record loss  
**Author/date:** Deepesh J — 2026-12-09 10:35:49 UTC  
**Files:** backend/datadir/datadir_test.go.

Test-first reproduction for D-R4-2. The existing unavailable-volume test changes contract: cleanup must return nil and retain one journal row with Attempts=0, rather than return an error and spend attempt 1. The five-attempt test is renamed to specify permanent invalid-root failures and now makes the TDrive cache child a regular file instead of deleting the base, so it tests a distinct permanent error.

The new TestCacheCleanupKeepsMissingVolumeUntilMountRecovery creates a prior cache root with a volume marker and staged mount-write file, schedules cleanup, then renames the base away to simulate an unavailable volume. It calls cleanup pendingCacheCleanupMaxTries+1 times and on each iteration asserts nil error, exactly one retained journal record and zero attempts. It counts one expected warning per cleanup pass. It then renames the volume path back, checks the staged bytes, checks PendingCacheStagingRoots(7) rediscovers the expected staging root, and checks cleanup still defers with errPendingMountStaging. The permanent-invalid-child test separately preserves five-attempt expiry.

The test is intentionally expected to fail before the production change: the old cleanup path treated missing-base os.ErrNotExist as an ordinary error, incremented Attempts and eventually dropped the recovery journal. The test simulates a missing path via rename; it does not physically unmount a filesystem while leaving its mount-point directory behind.

**Classification:** Test-only regression; expected red on the unfixed implementation.

### 375 — f3e4370cb4383294ba7e6b38afd2f320718c6542
**Message:** D-R4-2: record test-first code head [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 10:36:13 UTC  
**Files:** .review/AGENT-LOG.md.

Records #374 as the exact test-only head and records its parent, test scope and expected failure. The prior run-349 green ledger is explicitly evidence for the preceding #371 head only. The handover says there are no production cleanup changes in this commit, and requires the test-first run to finish before applying the production fix. It also records git diff --check passing and states that the test diff was not truncated.

**Classification:** Test-first handover only; [skip ci] is appropriate.

### 376 — 68f3a7430adf74f9d554d18f8340fb1832c01948
**Message:** D-R4-2: retain previous cache cleanup while base is offline  
**Author/date:** Deepesh J — 2026-12-09 10:45:26 UTC  
**Files:** .review/SPEC-MATRIX.md; backend/datadir/cache_cleanup.go; docs/architecture/cache-storage.md.

Production fix introduces errUnavailableCacheCleanupBase. It is raised only when os.OpenRoot(target.Base) fails with os.ErrNotExist. cleanupPendingCacheLocations handles that sentinel separately: it retains the cleanup record with Attempts unchanged and emits one warning per cleanup pass. The retained records are written back to the persistent journal. Other failures still increment Attempts and are abandoned at pendingCacheCleanupMaxTries. The existing errPendingMountStaging handling remains separate so recovery staging continues to block recursive cleanup.

The ordering is meaningful: the missing-base sentinel is generated at the attempt to open the base, before marker or cache-child validation. A wrong/missing marker, unsafe child, or other validation failure is not given the offline-volume exemption and stays on the bounded retry path. normalizeCacheCleanupTarget is lexical (absolute-path validation and cleaning), not an existence check, so it does not drop the record before os.OpenRoot can classify the missing base. The architecture document describes preservation across startup and recovery after remount. SPEC-MATRIX moves CL-10 to T based on earlier run-349 evidence; CL-14/CL-15 remain pending at this point.

**Risks / limits:** the regression removes the base path by renaming it. It does not cover a real unmounted filesystem whose mount-point directory remains present on the underlying filesystem. In that topology OpenRoot may succeed on the underlying directory and marker validation may follow the ordinary retry path. This is an untested filesystem/mount edge, not a proven universal failure. Conversely, a base path permanently deleted by the user is retained indefinitely until it returns; this patch introduces no expiry or user-facing stale-record cleanup control, although the journal has a 64 KiB size cap.

**Classification:** Production fix plus architecture/matrix update. The fix-head CI gate has not yet been reported at this commit.

### 377 — 616f4f8f440d50f8e52ec18b64db226bd34519dc
**Message:** D-R4-2: record red test-first evidence and fix head [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 10:46:24 UTC  
**Files:** .review/AGENT-LOG.md.

Records run 350 (48282780276) on the exact #374 test-only head. Tests/frontend fails in both missing-volume tests; the targeted race suite and Linux, Windows and macOS native cache/auth/media steps reproduce the same retry/drop behaviour. The permanent-invalid-root expiry test passes, separating the regression from the normal retry contract. Static/vulnerability passes, as do generated bindings, Browser and Android; WebKit/iOS are reported cancelled or queued. The same entry records run 351 (48284494808) queued on the #376 fix SHA and requires Tests/frontend plus Static/vulnerability on that exact production head before closeout.

**Classification:** CI evidence and handover only. Run details are from the source agent log, not independently retrieved job objects in this session.

### 378 — 4492d321e2802bc67e8cb5b023bf1b2842f3eaf6
**Message:** D-R4-2: record remount recovery verification [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 11:02:57 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md.

Closes D-R4-2 in the source review record. It attributes the failing regression to run 48282780276 and the fix verification to run 48284494808 on the exact #376 SHA. The log reports Tests/frontend (including backend/datadir), Static/vulnerability, targeted race, Linux and Windows Wails, Android, generated bindings and Browser as passing. macOS Wails and iOS were still running and WebKit queued in the recorded snapshot; those are not passes.

The matrix upgrades CL-14 and CL-15 to T and changes counts to T 29 / U 10 / P 13 / M 9 / C 2. CL-14 evidence is zero-attempt retention for the unavailable base plus independent five-attempt expiry for permanent invalid-root failures. CL-15 is expressly narrower: six offline cleanup starts retain staged bytes; after remount PendingCacheStagingRoots(7) finds the root and cleanup continues to defer. The review log says this demonstrates data retention and root discoverability, not end-to-end mount coordinator replay. That boundary is preserved in this audit.

**Classification:** Review/matrix closeout. Core gates are reported green; the complete platform matrix is not shown green.

### 379 — 96bdf0e988e7a55f78b7128b85092ed739a8b6d3
**Message:** D-R4-3: format memory and cache code  
**Author/date:** Deepesh J — 2026-12-09 11:11:37 UTC  
**Files:** .review/SPEC-MATRIX.md; backend/datadir/cache_cleanup.go; backend/datadir/cache_location.go; backend/memorylimit/limit.go; backend/services/file/service.go; internal/app/cache_location.go.

Formatting-only correction across the five reviewed Go files. Visible changes include alignment in the Effective literal and cache-cleanup error variable block, removal of duplicate blank lines, correction of relativePathByIdentity continue indentation, and expanding two one-line if blocks in stageUploadPart to standard multi-line gofmt layout. The SPEC-MATRIX moves RV-31 from contradicting to untested, identifies the five affected files and changes counts to T 29 / U 11 / P 13 / M 9 / C 1.

The agent log reports git diff --check passing and a five-file 14-insertion/13-deletion diff, but explicitly says no local gofmt or Go compile was run because the available local Go version is older than the repository requirement. Manual visual formatting therefore is not enough; an exact-head formatter check is still needed.

**Classification:** Formatting-only code and matrix update; verification pending.

### 380 — 583273bf34baf17479b2aa2c103c8e897dc4f8eb
**Message:** D-R4-3: record formatting head and CI gate [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 11:11:57 UTC  
**Files:** .review/AGENT-LOG.md.

Records #379 as the formatting head. It requires Tests/frontend and Static/vulnerability on the code-containing head and inspection of static output for gofmt diffs; D-R4-4 must not start before those exact-head gates are green. It records run 351 as core-green in a later snapshot, with iOS passing in that later status while macOS was still building and WebKit queued. Those later observations concern the D-R4-2 fix head, not the new formatting changes.

**Classification:** Verification handover only; no code change.

### 381 — 518578054d8cb93c743c8c199a42636b88669efc
**Message:** D-R4-3: guard reviewed files against gofmt drift  
**Author/date:** Deepesh J — 2026-12-09 11:15:22 UTC  
**Files:** gofmt_test.go.

Adds a root-level TestReviewedGoFilesRemainGofmtClean. The test reads five named Go files, runs go/format.Source and requires byte-for-byte equality with the original bytes. It provides an executable CI gate using the formatter version bundled with the runner. The scope is deliberately limited to the five files identified by review; it is not a repository-wide gofmt check. It makes no runtime or production-code change. The first version gives only a generic file-level failure message; source-vs-formatted diagnostics arrive in #384 and #387.

**Classification:** Test-only formatter guard; exact-head CI required.

### 382 — 0590025aa1b5900ca213552c69e19e4dfce89d7e
**Message:** D-R4-3: record gofmt guard head and CI run [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 11:18:08 UTC  
**Files:** .review/AGENT-LOG.md.

Records test head #381 and run 352 (48289539830). At the captured snapshot, generated bindings and Linux/Windows native cache/auth/media steps passed; Tests/frontend, race, Android, Linux packaging, Static/vulnerability and Browser were still in progress, while WebKit, macOS and iOS were queued. RV-31 remains U until Tests/frontend and Static/vulnerability complete on the exact code head. This is a partial CI status snapshot, not a pass.

**Classification:** CI handover only.

### 383 — 0722aa3997a4166590b9f2dc04e87894c65a9dc9
**Message:** D-R4-3: finish gofmt cleanup for reviewed files  
**Author/date:** Deepesh J — 2026-12-09 11:29:48 UTC  
**Files:** .review/AGENT-LOG.md; backend/memorylimit/limit.go; backend/services/file/service.go.

The source log says run 352 found three remaining differences: a missing blank line before ResolveFromFile, CacheCleanupTarget field alignment, and excess spaces in Service.uploadOnce/uploadSem. The visible code diff in this commit changes two Go files: it adds the blank line in memorylimit/limit.go and corrects uploadOnce/uploadSem alignment in services/file/service.go. There is no separate CacheCleanupTarget field edit in this commit's patch. #379 had already formatted the cache-cleanup error variable block; the exact third item in the #383 log is therefore a small log-to-diff description mismatch, not an additional change visible here.

The log records Static/vulnerability, bindings, Browser, Android, Linux Wails and Windows Wails passing on run 352, but Tests/frontend and race failing because the formatter guard found remaining differences. This is a corrective commit, not a passing-verification commit.

**Classification:** Formatting-only code correction plus CI failure handover; log-to-diff mismatch noted.

### 384 — 24e18264797d5930a69d1809903dd1fa7c595e8a
**Message:** D-R4-3: report exact gofmt mismatch context  
**Author/date:** Deepesh J — 2026-12-09 11:40:08 UTC  
**Files:** gofmt_test.go.

Enhances formatter failure diagnostics. If source bytes differ from go/format output, it splits both into lines, finds the first differing line within their common line count and logs a small context window before retaining the same strict failure. No production code or generated bindings change. The enhancement diagnoses whitespace differences but does not fix them.

Source logs report run 354 (48291966039) on #383's code head failing Tests/frontend and race because internal/app/cache_location.go remained not gofmt-clean; the other four files passed. Static/vulnerability, Browser, Android, Windows and bindings passed, while other platform legs were still in progress or queued. The handover says this diagnostic commit did not independently trigger a run because the next ref/log update used [skip ci]; no CI pass is attributed to #384 itself.

**Classification:** Test diagnostics only; no exact-head verification for this SHA.

### 385 — f64835f245afb5e95cdb30bfa68cbd26168cd879
**Message:** D-R4-3: record formatter diagnostic handover [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 11:40:27 UTC  
**Files:** .review/AGENT-LOG.md.

Records the failed run-354 state and identifies internal/app/cache_location.go as the remaining formatter mismatch. It notes the #384 diagnostic test exists but no run was triggered for that intermediate code SHA. The handover proposes a fresh test push that reports Go runtime.Version and quoted source/gofmt lines, then a narrowly scoped whitespace correction. RV-31 stays U and D-R4-4 stays queued. The log contains a proposed diagnostic SHA that was later superseded; this audit uses the actual committed #387 SHA.

**Classification:** CI/recovery handover only.

### 386 — a7c6630a93a03e847dec11c97fc77b5fb1f1cefa
**Message:** D-R4-3: record exact-head formatter failure and runner ledger [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 11:50:15 UTC  
**Files:** .review/AGENT-LOG.md.

Another log-only state commit. It records run 354's remaining formatter failure and directs a new code push to exercise the diagnostic test on its exact head. It keeps the strict formatter assertion, requires Tests/frontend and Static/vulnerability before marking RV-31 T, and makes no claim that the green Static job substitutes for the failed test.

**Classification:** Review handover only.

### 387 — 762d71dbec58bbd8d419c20724eeea03034e6593
**Message:** D-R4-3: report exact formatter mismatch lines  
**Author/date:** Deepesh J — 2026-12-09 11:54:53 UTC  
**Files:** gofmt_test.go.

Adds runtime.Version() to the formatter diagnostics and logs the first differing line with quoted source and gofmt bytes, in addition to the context window from #384. This makes the actual CI formatter toolchain and byte-level mismatch visible. bytes.Equal remains the acceptance condition; this is diagnostic-only.

**Classification:** Test diagnostics only; no production behaviour changed.

### 388 — 732bacbb92aa90576931195f15adfcc42dd01c42
**Message:** D-R4-3: record byte-exact formatter diagnostic handover  
**Author/date:** Deepesh J — 2026-12-09 11:55:00 UTC  
**Files:** .review/AGENT-LOG.md.

Records #387 and carries forward the requirement to inspect the exact run, read the Go 1.26 formatter mismatch, apply only the remaining style change, and pass Tests/frontend plus Static/vulnerability before closing RV-31. The subsequent source log attributes run 356 (48296248578) to the 732bacb head; it still failed the formatter guard only at the lint-directive comment separator in internal/app/cache_location.go. Direct Actions retrieval failed in this session, so this remains source-log evidence.

**Classification:** Handover and CI evidence reference only.

### 389 — b229efa1740e36a5d9026b0017d0f4ff2fb1215c
**Message:** D-R4-3: format lint directive comment separator  
**Author/date:** Deepesh J — 2026-12-09 12:05:23 UTC  
**Files:** internal/app/cache_location.go.

Adds one standalone // separator line between the ensureCacheVolumeMarker doc comment and its //lint:ignore U1000 directive. The commit message says Go 1.26.11 gofmt inserts this separator and run 356 showed it was the only remaining mismatch; the other four audited files passed their strict formatter subtests. This is a one-line formatting-only correction; it changes no runtime logic, imports, generated bindings or other files.

**Classification:** Final formatter correction; exact gate status is reported in the next handover.

### 390 — 9f9bfac4f96bc31b1bdd4894ac746aa4e6a80757
**Message:** D-R4-3: record final formatter correction and CI gate  
**Author/date:** Deepesh J — 2026-12-09 12:05:31 UTC  
**Files:** .review/AGENT-LOG.md.

Records run 365 (48298038952) on exact head 9f9bfac. Tests/frontend, Static/vulnerability, race, generated bindings, Browser and Android are reported passing; the formatter corrections are treated as verified and D-R4-3 is closed in the log. However, Windows Wails failed TestCoordinatorBoundsAdmittedAndConcurrentOperations. Linux Wails, macOS, iOS and WebKit were still pending at the captured state. Therefore the formatter gate is supported, but the overall run is not fully green. The log explicitly blocks proceeding to D-R4-4 until the Windows test failure is diagnosed or shown to be a flake.

**Classification:** CI ledger and formatter closeout; independent Windows test failure remains open.

### 391 — 4f4f4abb021ae813491b71b1acb92dc1c81bc43d
**Message:** D-R4-3: record session recovery and CI ledger [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 12:18:20 UTC  
**Files:** .review/AGENT-LOG.md.

Records session recovery on feature/configurable-cache-location at remote head 4f4f4ab. It carries forward the Windows test failure and the pass states for Tests/frontend, Static, race, bindings, Browser, Android and Linux. It says a test-only edit is prepared locally in backend/mountwrite/coordinator_test.go: move SQLite schema/staging setup off the test's 10-second concurrency deadline, use t.Context for setup, then create a 30-second bounded guard for concurrency assertions. This local edit is not committed here and does not change product behaviour.

**Classification:** Session recovery and uncommitted test-fix handover only.

### 392 — 851cb853181da2ec9ec0d765af8924955601be0b
**Message:** CI: record Windows mountwrite timeout diagnosis [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 12:21:42 UTC  
**Files:** .review/AGENT-LOG.md.

Captures the diagnosis and next step. The log says the same Windows daemon/mount test step passed in run 48280084965, while run 48298038952 failed after its 10-second context expired at 10.26 seconds. In TestCoordinatorBoundsAdmittedAndConcurrentOperations, the timeout starts before opening the file-backed SQLite journal, ensuring schema, constructing disk staging and creating the coordinator. Slow Windows filesystem setup can therefore consume the budget intended for deliberate concurrency synchronization.

The proposed test-only adjustment uses t.Context for setup and starts a 30-second timeout after fixtures are ready. Admission count, maximum remote concurrency, sixth-operation ErrBusy rejection, result count and final idle assertions are intended to remain unchanged. The #392 diff itself only appends the diagnosis; no code fix has yet been committed or verified. The next source commit is #393.

**Classification:** Diagnosis/handover only. Windows failure remains unresolved at #392.

---

## Checkpoint after commit 392

- **Audited:** 392 / 522 commits; 130 remain.
- **Last audited source SHA:** 851cb853181da2ec9ec0d765af8924955601be0b (#392).
- **Next source SHA:** 01b2aa1e2cd0a1ceb4ba69616a6a169bfe1ae1d0 (#393, D-R4-3 test-only Windows deadline adjustment).
- **D-R4-2:** #376 retains missing-base cleanup records with zero attempts; #374 reproduces the old loss; #378 closes CL-14/CL-15 based on run 48284494808. CL-15 proves staged-byte retention and staging-root discoverability, not full coordinator replay. An unmounted volume with a persistent mount-point directory remains an untested filesystem edge.
- **D-R4-3:** #379–389 add formatting corrections, a strict five-file formatter guard and mismatch diagnostics. The source log reports Tests/frontend and Static/vulnerability passing on run 48298038952 at #390. RV-31 is supported for those five named files only, not as a repository-wide gofmt policy.
- **Windows concurrency test:** run 48298038952 is recorded failing TestCoordinatorBoundsAdmittedAndConcurrentOperations because the 10-second context includes slow fixture setup. #391–392 describe a local, uncommitted test-only adjustment; no result exists for that adjustment at this checkpoint.
- **CI provenance:** direct Actions run/job retrieval returned 404 for the source-log run IDs in this audit session. Results are attributed to source .review/AGENT-LOG.md entries and commit metadata, not independent Actions job payloads.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. The source requires Go 1.26.11; the available local Go toolchain is 1.23.2.
- **Source boundary:** no TDrive source files or PR state were modified. Only audit documents in public-shed-1 are being updated.

## PR #2 commit-by-commit audit — commits 393–412

Twenty consecutive commits reviewed at exact source SHAs. Every available commit diff was fetched. Cache/memory implementation changes were cross-checked against surrounding source, tests and reviewer/agent logs. CI evidence is attributed to source logs: direct Actions run/job lookup returned empty/404 in this audit session.

### 393 — 01b2aa1e2cd0a1ceb4ba69616a6a169bfe1ae1d0
**Message:** D-R4-3: move Windows mountwrite deadline after setup  
**Author/date:** source bot — 2026-12-09 12:23:50 UTC  
**Files:** backend/mountwrite/coordinator_test.go.

Test-only adjustment for the Windows failure from #390. The old 10-second context began before opening file-backed SQLite, ensuring the schema, creating disk staging and constructing the coordinator. That made filesystem setup part of the timeout intended to guard only the deliberate concurrency assertions. The test now uses t.Context() for fixture setup and creates a 30-second bounded hang guard after coordinator construction. The admission ceiling, two active operations, three queued operations, sixth-operation ErrBusy, five results and final idle-state assertions are unchanged. No product behaviour or generated bindings changed.

**CI:** #394 records run 367, 48301164070, indexed on this exact SHA.  
**Classification:** Test timing correction; product code unchanged.

### 394 — 79fa792db9f16c5302e5de637a3ed2739b15195d
**Message:** CI: record Windows mountwrite deadline fix head [skip ci]  
**Author/date:** source bot — 2026-12-09 12:24:49 UTC  
**Files:** .review/AGENT-LOG.md.

Records exact head #393 and run 367 as pending at the initial snapshot. It says the Windows test timeout now begins after setup, and keeps every admission/concurrency assertion. The log correctly requires Tests/frontend and Static/vulnerability on that exact head before another code change. Prior run 365 is recorded as passing core tests/static/race/browser/bindings/Android/Linux while the old Windows 10-second test failed. No result is claimed yet for #393 in this commit.

**Classification:** CI handover only; [skip ci] is appropriate.

### 395 — 66533a962dad9525745df263664bc1841d45b5f6
**Message:** D-R4-3: record formatter gate pass and matrix evidence [skip ci]  
**Author/date:** source bot — 2026-12-09 12:32:20 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md.

Closes D-R4-3 / RV-31 based on run 367 (48301164070) on exact code head #393. The source log reports Tests/frontend and Static/vulnerability PASS; Tests includes TestReviewedGoFilesRemainGofmtClean; Static output had no formatter diagnostics. It also reports Windows daemon/mount test step 9 passing with the new timeout, plus Browser contracts, Android and generated bindings passing. Linux Wails and race were still in progress; Darwin, iOS and WebKit were queued. SPEC-MATRIX changes RV-31 from U to T for the five specific guarded files. This is not a global repository-wide gofmt gate.

The commit records D-R4-4 as next: test-first for a waiter whose reservation fitted the original limit but becomes larger than a later reduced limit. It explicitly says the old Reserve loop rechecks bytes > b.limit after every wake and returns ErrReservationTooLarge.

**Classification:** Formatter/test-gate closeout and reviewer matrix evidence. D-R4-3 is supported for the five named files only.

### 396 — 113581c8cf5b068e19fe45a6c209ebb490654190
**Message:** D-R4-4: add memory budget limit-decrease waiter regression  
**Author/date:** source bot — 2026-12-09 12:37:32 UTC  
**Files:** .review/AGENT-LOG.md; backend/memorylimit/budget_test.go.

Adds TestBudgetWaiterSurvivesLimitDecreaseWithinStartingLimit using testing/synctest. It reserves 80 from a budget of 100, starts a blocking 60-byte waiter, lowers the limit to 50 and asserts the existing waiter remains queued. A new 51-byte request must still fail immediately with ErrReservationTooLarge. Raising the limit to 100 is not enough while the 80-byte reservation is held; after releasing that hold, the existing waiter must receive its 60-byte reservation and release it without leaving budget usage.

The test is explicitly test-first: it is expected to fail on the old loop because SetLimit(50) broadcasts and the waiter rechecks its requested bytes against the new 50-byte ceiling. budget.go is unchanged in this commit. The first CI attempt on this test-only head did not provide a red result: #398 later records runs 368/369 as cancelled before Go tests and Static completed.

**Classification:** Test-only regression; expected red, but no completed red CI evidence was obtained.

### 397 — e45aef9a5daa63952d3adfa0c229f471c4419ff8
**Message:** review: Phase W (cache write identification) + Phase Z (rigorous final testing) per owner 2026-12-09 18:05 IST; D-R4-3 closed  
**Author/date:** silicon-valley-mafia — 2026-12-09 12:39:07 UTC  
**Files:** .review/DIRECTIVE.md; .review/REVIEW.md; .review/SPEC-MATRIX.md.

Adds two substantial owner requirements to the review plan.

**Phase W — cache write identification:** every temporary/cache write must be inventoried by category, location and bytes under default and custom cache configurations. It adds W-00..W-24 scenarios spanning uploads, downloads, encryption, previews, thumbnails, rendition, mount copy, archive/photo backup, daemon startup, cache switching, missing/read-only/full volumes, crash recovery, logout, concurrency and long Windows paths. It adds W-B1..W-B6 known bypasses: video-thumbnail decrypted workspaces, archive extraction, mountdav resume scratch, source-local staging, destination-adjacent download files, and small mpv IPC/daemon socket files. B1–B3 must be fixed or owner-decided; B4–B6 need documented decisions/tests. The directive also asks for docs/architecture/cache-writes.md, with category, writer, location, maximum size, lifetime and cleanup owner, plus a drift-check test.

**Phase Z — rigorous final verification:** fuzz targets for cache-base validation, cleanup journal decoding and Custom memory-limit parsing; mutation-test mappings for eight critical lines (reviewer performs mutation branches); three consecutive full CI runs on the final unchanged head; race testing across five subsystems with -count=3; manual T1–T5 per OS; and final matrix completion. Readiness now requires no U/P/M/C rows and Z-3 recorded. Phase R gaps, V, X, Phase A and Phase C remain in the queue.

The reviewer grep records the motivation for W-B1 through W-B3: these plaintext/workspace paths were still using os.TempDir() and therefore did not follow the user-selected cache base. The directive also records the owner's requirement to identify where every cache write lands and how many bytes it occupies.

**CI side effect:** this reviewer commit did not carry [skip ci]; #398 says it superseded/cancelled run 369. The later owner rule is clarified in #399.

**Classification:** Review process/scope expansion; adds substantial Phase W/Z requirements, not product code.

### 398 — 0f6a0d9b73124e0707b75b9e01f71e53dfd169d2
**Message:** CI: record D-R4-4 test run cancellations [skip ci]  
**Author/date:** source bot — 2026-12-09 12:44:37 UTC  
**Files:** .review/AGENT-LOG.md.

Records runs 368 (48303540066) and 369 (48303828901) as cancelled by subsequent reviewer commits. Run 369 had just started go test while downloading golang.org/x/term; Static had begun staticcheck. Neither run produced a completed test result or compile gate, so the log explicitly does not claim red or green. It records the cancellation test as the next D-R4-4 regression and states Phase W remains next after D-R4-4.

**Classification:** CI cancellation handover only.

### 399 — 357809c99301feec761c6a7a3fe5704840fae086
**Message:** review: CI budget is owner rule 2 again - one workflow run per 4 code commits (owner 2026-12-09 18:11 IST) [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 12:45:13 UTC  
**Files:** .review/DIRECTIVE.md; .review/REVIEW.md; .review/START-HERE.md.

Corrects an important process conflict. The owner re-confirms a maximum of one workflow run per four code commits: code commits 1–3 of a batch end [skip ci]; the fourth is the CI-triggering final commit in the push. Review-only commits always use [skip ci]. The commit that triggers the run must be the last commit of the push because GitHub inspects the push HEAD; a [skip ci] log commit after it suppresses the workflow. Reviewer-runner owns Phase Z consecutive full runs and mutation tests; the agent must not create mutation branches or extra CI runs.

START-HERE precedence is updated so this four-code-commit budget is explicitly OWNER RULE 2. The evidence rule is also narrowed to Static/vulnerability for the CI-running push (the fourth code commit of the batch), rather than a workflow run after every code commit. The reviewer note says #397 had started a workflow because it lacked [skip ci]; run 369 was cancelled.

**Classification:** Process/CI policy correction; no application code.

### 400 — 3d7994bd6ba76dc9327557f1e3bdab12dfbe5e4d
**Message:** D-R4-4: cover cancellation of a waiter after limit decrease [skip ci]  
**Author/date:** source bot — 2026-12-09 12:52:51 UTC  
**Files:** .review/AGENT-LOG.md; backend/memorylimit/budget_test.go.

Adds TestBudgetWaiterCanBeCancelledAfterLimitDecrease. It holds 80 bytes in a 100-byte budget, starts a 60-byte waiter with a cancellable context, lowers the limit to 50, verifies the waiter remains pending, then cancels it. The expected outcome is context.Canceled, no returned reservation, and zero budget usage after release. This covers cancellation correctness after changing the validity rule for an existing waiter; it does not change budget.go.

The log notes that the test-first red evidence is still absent because runs 368/369 were cancelled before Go tests and Static completed. It records the updated batch count and next boundary test for a new request after limit reduction.

**Classification:** Test-only cancellation regression; no product code.

### 401 — c6d16b818a4ddc40b150ce2af195ab3b3f85debe
**Message:** D-R4-4: record CI budget update and batch state [skip ci]  
**Author/date:** source bot — 2026-12-09 12:54:04 UTC  
**Files:** .review/AGENT-LOG.md.

Log-only batch handover. It restates that #396 and #400 are D-R4-4 test commits 1/4 and 2/4, that both prior workflow runs were cancelled before test/Static completion, and that the 4-commit CI budget is now owner-confirmed. It says the minimal Reserve admission fix will be code commit 3/4, and Phase W harness commit 4/4 will trigger one workflow run for the batch.

**Classification:** CI/batch-state handover only.

### 402 — 69293427352335c25e6b406df9aa026b51cbf526
**Message:** D-R4-4: retain admitted waiters when the budget limit falls [skip ci]  
**Author/date:** source bot — 2026-12-09 12:56:10 UTC  
**Files:** .review/AGENT-LOG.md; backend/memorylimit/budget.go; docs/architecture/transfers-and-mounts.md.

The production fix moves the ErrReservationTooLarge test to the admission point under b.mu. It first checks ctx.Err(), captures admissionLimit := b.limit, and rejects a request larger than that limit. The wait loop then checks cancellation and current capacity (b.used <= b.limit and bytes <= b.limit-b.used) but no longer rejects an already-admitted waiter merely because a later SetLimit reduced the limit.

This preserves the distinction between:
- a new request submitted after a limit decrease, which is checked against the new limit and still fails if individually too large; and
- a request accepted while the old limit allowed it, which remains a waiter until current usage/limit permit it or its context is cancelled.

The context.AfterFunc broadcast remains in place so cancellation wakes sync.Cond waiters. The architecture note documents the admission-time check and wait/cancel behaviour. The test-first regressions from #396/#400 were not observed red because runs 368/369 were cancelled; the fix was committed under the owner's [skip ci] budget. Later run 372 on #404 reports the waiter tests passing on the fixed head, but that is post-fix verification, not captured pre-fix failure evidence.

**Classification:** Production semantics fix plus architecture note. No test-first red CI evidence; post-fix green evidence is recorded in #406.

### 403 — 240337a508ac277a7ab88a34249018061f652176
**Message:** D-R4-4: restore append-only agent log after handover correction [skip ci]  
**Author/date:** source bot — 2026-12-09 12:56:58 UTC  
**Files:** .review/AGENT-LOG.md.

The commit response exposes the AGENT-LOG patch as unavailable (patch: null), so the exact textual delta cannot be reconstructed from the diff payload alone. The next readable AGENT-LOG state says this is a log repair: the complete prior history from parent c6d16b8 was restored below the new 12:56 UTC state entry, maintaining the append-only requirement. It also records the #402 implementation summary and that the D-R4-4 regressions still await the batch CI run.

**Classification:** Source log repair/handover only; patch detail unavailable in the retrieved commit response.

### 404 — 300b37e1fb40cc9317bb811f2ffd43b451956626
**Message:** test: add cache write-path inventory harness  
**Author/date:** source bot — 2026-12-09 13:04:50 UTC  
**Files:** .review/AGENT-LOG.md; backend/datadir/writepaths_test.go.

Adds a reusable Phase W harness. It redirects HOME, XDG_CACHE_HOME, XDG_CONFIG_HOME, TMPDIR and Windows LOCALAPPDATA/APPDATA/TEMP/TMP/USERPROFILE to isolated temporary roots, creates separate default/custom cache and persistent-data roots, snapshots files before/after a scenario, captures datadir staging/cache telemetry, classifies file deltas, samples per-category aggregate bytes every 5 ms, parses write events and fails on unknown paths/categories. The smoke test uses datadir.CreateCacheTemp for one upload-ciphertext file under both default and custom cache selections; it checks the component/storage/bytes event and verifies no temporary file remains.

This is explicitly only the harness foundation. It does not execute the 24 requested scenarios or produce the requested cache-writes architecture inventory. The helper is global-state-sensitive (datadir overrides and global slog handler) and tests are not parallelised. Its initial teardown uses t.Cleanup and restores datadir.Set(priorDataDir), even though Dir() returns the app-specific .../TDrive directory while Set() expects the parent base. #405 detects and repairs that.

**Harness coverage limits visible in the implementation:** directory entries are skipped by snapshotWritePathTrees (entry.IsDir() returns without recording), so directory-only workspaces rely on telemetry to be observed. Peak sampling every 5 ms can miss short-lived peaks; the log event path stores an individual event's byte count while sampled snapshots provide aggregate sizes. This is useful instrumentation, but not yet proof of a complete, lossless write inventory. The smoke test covers only one small upload-class temporary file in default/custom modes.

This is code commit 4/4 of the budgeted batch and intentionally triggers run 372.

**CI:** #406 later reports run 372, 48308381057, on this exact SHA. Tests/frontend (Go tests + vet), Static/vulnerability, targeted race, Windows/Linux Wails, Android, Browser and generated bindings passed; iOS was also later reported passing. Darwin Wails and WebKit were cancelled; Windows Store sideload was skipped. The source log says no job failed, but the workflow concluded failure because of the two cancelled jobs. The Go suite on this fixed head includes the D-R4-4 waiter regressions and harness smoke test.

**Classification:** Test harness and smoke test; incomplete Phase W scenario coverage.

### 405 — 78483b4b23de3098ce8e8d7282ac7ddd16b1eda8
**Message:** test: restore write-path harness datadir overrides [skip ci]  
**Author/date:** source bot — 2026-12-09 13:17:51 UTC  
**Files:** .review/AGENT-LOG.md; backend/datadir/writepaths_test.go.

Corrects the harness teardown bug. It now restores the data override synchronously with defer before returning from runWritePathScenario, and passes filepath.Dir(priorDataDir) to datadir.Set, because the previously saved Dir() value already included the TDrive app child. The cache override is restored as before. Adds TestWritePathHarnessRestoresDatadirOverrides with distinct data/cache overrides and asserts the exact previous values after a scenario.

The fix avoids leaking a doubled /TDrive/TDrive base into later tests and avoids delaying restoration until the test's cleanup phase. This commit comes after run 372 on #404, so that run does not verify this correction. Later run 375 on #410 contains this code in its history and reports Tests/frontend passing; that later test result provides post-fix evidence.

**Classification:** Test-harness correctness fix and regression; no production code.

### 406 — fefbeeb0f588f5beeae934d6e26a517b8321955b
**Message:** W-B1: record session recovery and CI ledger [skip ci]  
**Author/date:** source bot — 2026-12-09 13:54:54 UTC  
**Files:** .review/AGENT-LOG.md.

Records run 372 final status on exact code head #404: 9 jobs passed (Tests/frontend, Static/vulnerability, targeted race, Windows Wails, Linux Wails, Android, generated bindings, Browser and iOS); Darwin Wails and WebKit were cancelled; Windows Store sideload was skipped. No job failed; overall workflow conclusion was failure because of cancelled jobs. Tests/frontend covers D-R4-4 and the initial write-path harness. It identifies #405 as the next code-batch commit and explicitly says the override-restoration fix is not covered by run 372.

**Classification:** CI ledger and W-B1 recovery handover only. The CI status is from the source agent log, not independently retrieved Actions job data.

### 407 — 89375c262040f3ee3dcd391389e5c8f4bbcedc9
**Message:** W-B1: test selected cache workspace boundary [skip ci]  
**Author/date:** source bot — 2026-12-09 14:00:38 UTC  
**Files:** .review/AGENT-LOG.md; backend/media/video_thumbnails_test.go.

Adds two W-B1 regressions. One requires videoThumbnailer.ensureDir() to create its workspace directly under the selected cache directory. The other installs a custom cache volume marker, mutates the marker to simulate replacement/unavailability, and expects workspace creation to fail rather than silently fall back to OS temp. The tests target the then-current os.MkdirTemp("", ...) implementation and its unvalidated fallback.

No production change in this commit; the log states the expected failing behaviour but does not claim local execution. It notes the next implementation needs a pinned-root cache directory API, Unix mpv IPC integration, selected-cache stale sweeping, and documentation.

**Classification:** Test-only W-B1 regression; no local test result.

### 408 — 89c8d06de339d544e9cd93c4b43a84b91f5d73b1
**Message:** W-B1: add pinned cache workspace directory API [skip ci]  
**Author/date:** source bot — 2026-12-09 14:04:39 UTC  
**Files:** .review/AGENT-LOG.md; backend/datadir/datadir.go; backend/datadir/datadir_test.go.

Adds datadir.CreateCacheDir(pattern) and RemoveCacheDirIfSame(name, expected). Creation opens the selected cache root through OpenCacheDir, generates a random 128-bit child name, creates it root-relative with 0700 mode, checks that it is a real directory, revalidates the selected volume, re-resolves the configured cache location, and compares the opened root and selected path by filesystem identity. It returns the absolute workspace path plus os.FileInfo identity for cleanup. If validation shows the volume became unavailable after creation, it deliberately does not clean via the former path.

RemoveCacheDirIfSame restricts the name to one direct child, opens the current cache root, confirms that the child is a directory and compares it with the expected FileInfo using os.SameFile, then calls the existing root-relative recursive removal helper. Tests cover selected cache placement, fail-closed custom-volume marker rejection, and preserving a replacement directory that was installed before the removal call.

**Residual race consideration:** RemoveCacheDirIfSame checks expected before calling removeCacheDirOnRoot, but it does not pass the expected identity into that helper. The helper re-Lstats the child and verifies that the path matches the newly read child, then removes it. A replacement between the first identity check and the helper's later Lstat could therefore be removed even though it was not the original expected directory. The tests cover replacement before the function call, not a concurrent swap in that interval. The random 128-bit name and private cache root reduce exposure, but the advertised identity guarantee is not fully carried through the final removal step. Treat this as an untested TOCTOU edge, not as a confirmed exploitable path in ordinary use.

This is code commit 3/4 in its batch and carries [skip ci]; the reviewer accepts the API design in #409 subject to a formatter nit.

**Classification:** New pinned cache-workspace API and tests; CI pending.

### 409 — 9dc9aa52cb0980205cdf676e5f8386dc1190be39
**Message:** review: W-B1 step 2 note (gofmt double blank line) [skip ci]  
**Author/date:** silicon-valley-mafia — 2026-12-09 14:08:31 UTC  
**Files:** .review/REVIEW.md.

Reviewer accepts the CreateCacheDir / RemoveCacheDirIfSame design as sound at the architectural level: random 128-bit names, 0700 mode, root-relative creation, post-create identity/volume/selection checks, fail-closed behaviour and identity-checked removal. It also checks that imports are present. NIT N-W-B1-1 identifies two blank lines between RemoveCacheDirIfSame and removeCacheDirOnRoot; Go 1.26 gofmt collapses this to one. The reviewer asks that the blank line be removed in the fourth code commit of the batch, without an extra commit or run.

**Classification:** Reviewer nit only; no application code change.

### 410 — af044595eee2169e24202d715a80270cb3890273
**Message:** fix: keep video thumbnail workspaces in selected cache  
**Author/date:** source bot — 2026-12-09 14:21:50 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md; backend/datadir/datadir.go; backend/media/mpv_thumbnail_session_unix.go; backend/media/mpv_thumbnail_session_unix_test.go; backend/media/video_thumbnails.go; backend/media/video_thumbnails_test.go; docs/architecture/cache-storage.md; docs/architecture/media-streaming.md.

Completes the main W-B1 integration. videoThumbnailer.ensureDir now creates frame workspaces with datadir.CreateCacheDir, stores the directory FileInfo, and validates the selected cache root plus both root-relative and absolute-path directory identities before reusing a workspace. Close removes the workspace with RemoveCacheDirIfSame. The stale sweep no longer enumerates OS temp: it opens the selected cache root, scans direct children with the current data-profile prefix, checks age and directory type, and removes them through the identity-aware cache API.

On Unix, the persistent mpv thumbnail session adds dirInfo, creates its IPC workspace under selected cache through CreateCacheDir, and removes it through RemoveCacheDirIfSame after start/dial failure or session close. Added tests cover Unix mpv workspace placement/removal and fail-closed behaviour after selected-volume marker replacement. The stale-sweep test now creates two profile-specific workspaces under a shared selected cache root and verifies profile B cleanup removes its stale directory but preserves profile A's. Cache-storage and media-streaming architecture docs are updated.

The reviewer gofmt nit from #409 is folded into this commit by removing the extra blank line in datadir.go. SPEC-MATRIX moves W-B1 from M to P, not T, and explicitly leaves W-09 full inventory-harness work open.

**Residual risk from #408:** the identity-checked remover has a narrow check/use interval as described above; current tests cover pre-call replacement, not a concurrent replacement in the interval before recursive removal. Also, stale sweeping is limited to the current data-profile prefix; other profile workspaces are deliberately preserved.

**CI:** source agent log reports run 375 (48322935188) on this exact SHA. At the initial snapshot Static/vulnerability, generated bindings, Android, Windows native cache/media and Linux native cache/media passed. The later #412 log reports Tests/frontend (Go tests + vet), targeted race, Browser, Static, generated bindings, Android, Windows Wails/native tests and Linux native cache/media/AppImage passing; macOS/iOS/WebKit or platform packaging remained queued/in progress. No job failure was recorded at the last snapshot. Direct Actions retrieval returned empty/404, so results are attributed to the source agent log. W-B1 remains P in the matrix; the broad W-09 scenario inventory is not done.

**Classification:** W-B1 production integration, tests and architecture docs; core CI reportedly green, full platform coverage incomplete.

### 411 — 8acbbf29aafe73ad41a2b97b2d5168f82c0c7155
**Message:** test: require archive imports to use the selected cache [skip ci]  
**Author/date:** source bot — 2026-12-09 14:29:46 UTC  
**Files:** .review/AGENT-LOG.md; backend/services/file/import_test.go.

Adds two W-B2 tests. TestRunImportArchiveWorkspaceUsesSelectedCacheRoot enables cache-write tracing and imports a ZIP, then requires an archive-import-workspace event classified as tdrive_cache under the selected cache directory and asserts no tdrive-import-* workspace remains after successful import. TestRunImportArchiveFailsClosedWhenSelectedCacheVolumeIsUnavailable changes the custom-volume marker and expects RunImport to error without sending any archive entries to the fake Telegram client.

The tests are expected to fail against the old os.MkdirTemp("", "tdrive-import-*") implementation: the trace reports OS temp and the unavailable selected-volume case still proceeds to extraction/upload. This commit is test-only and does not alter import production code. The test-first failure has not yet been observed in a completed run.

**Classification:** Test-only W-B2 regressions; CI pending.

### 412 — 4554ea6ab6c2ee9734cc25c1d23fc05ef05d9105
**Message:** W-B2: move archive extraction workspace into selected cache [skip ci]  
**Author/date:** source bot — 2026-12-09 14:34:34 UTC  
**Files:** .review/AGENT-LOG.md; .review/SPEC-MATRIX.md; backend/services/file/import.go; docs/architecture/cache-storage.md; docs/architecture/transfers-and-mounts.md.

Moves archive extraction from the outer OS-temp root plus nested arc-* directories to one randomized private workspace per archive under the selected TDrive cache. createArchiveImportWorkspace uses datadir.CreateCacheDir("tdrive-import-*") and captures the returned directory identity. runImport stores each workspace path/identity in a slice and defers cleanup with RemoveCacheDirIfSame. The workspaces remain alive while the archive's extracted files are queued for upload and through the shared tasks.flush() call, so upload tasks do not lose their source files prematurely. Cleanup runs on ordinary completion, extraction fallback, fatal errors and cancellation when the function returns; failures to remove are logged.

extractArchiveToWorkspace validates that the path is still the expected real directory before extracting. It preserves archive scanning, zip-slip/symlink filtering, per-file and aggregate extraction limits, unique file naming and encryption accounting. If extraction fails for a non-fatal reason, the raw archive fallback remains available; if workspace creation fails because the selected cache is unavailable, import records a fatal error and skips tasks.flush, so no extracted entry is sent. The architecture notes document that extracted entries remain plaintext in the private selected-cache workspace until the upload pipeline consumes them, and that no OS-temp fallback is allowed when the selected cache is unavailable. SPEC-MATRIX marks W-B2 P pending tests/CI and bug-hunt completion.

**Potential verification gaps:** the new workspace is identity-checked before extraction, but extracted file creation uses path-based os.MkdirAll and os.OpenFile, not an os.Root held for the extraction lifetime. The test suite added in #411 covers selected-cache placement and fail-closed behaviour when the marker is already changed before import; it does not yet test a volume/path replacement during extraction or cancellation cleanup. These are follow-up bug-hunt cases, not demonstrated defects here.

**CI:** not yet run on #412. #412 is code commit 2/4 in the next owner-budgeted batch; #413 adds more test coverage and the fourth code commit will trigger the batch workflow. No local tests were run.

**Classification:** W-B2 production change and docs; partial pending exact-head CI and focused bug hunt.

---

## Checkpoint after commit 412

- **Audited:** 412 / 522 commits; 110 remain.
- **Last audited source SHA:** 4554ea6ab6c2ee9734cc25c1d23fc05ef05d9105 (#412).
- **Next source SHA:** 516d514fb616d0e4985179a6b123090a6abdc9a7 (#413, archive-workspace lifetime/fallback cleanup tests).
- **D-R4-3:** #393 moves the Windows mountwrite test timeout after SQLite/staging setup. Run 367 (48301164070) on the exact #393 SHA is reported by #395 as Tests/frontend and Static/vulnerability passing; the Windows daemon/mount step also passed. RV-31 is T for the five guarded formatter files only.
- **D-R4-4:** #396/#400 add wait-after-limit-decrease and cancellation regressions; #402 moves ErrReservationTooLarge to admission time under the budget mutex. Runs 368/369 were cancelled before the test/Static gate, so the expected test-first red was not observed. Run 372 (48308381057) on the later #404 head reports Tests/frontend passing, which includes the fixed waiter tests. This is post-fix green evidence, not red-first proof.
- **Owner process rules:** #397 adds Phase W and Phase Z; #399 confirms at most one workflow per four code commits (first three [skip ci], fourth runs CI and must be last in the push). Phase Z's three full re-runs and mutation work are assigned to the reviewer.
- **W-harness:** #404 adds a broad environment/snapshot/telemetry harness and a small default/custom upload-temp smoke test. #405 fixes a datadir.Set restore bug. Run 372 on #404 reports the smoke test passing, but the helper fix in #405 was not on that head; later run 375 on #410 includes #405 and reports Tests/frontend passing. The harness is not yet a full W-01..W-24 scenario suite. It does not snapshot directory-only additions, and 5 ms peak sampling can miss very short-lived peaks.
- **W-B1:** #407 adds selected-cache and fail-closed media tests; #408 adds pinned-root CreateCacheDir/RemoveCacheDirIfSame; #410 moves video thumbnail frames, Unix mpv IPC workspaces and stale sweeping into the selected cache, with tests/docs. Run 375 (48322935188) on exact #410 is reported as passing Tests/frontend, Static, race, Browser, bindings, Android, Windows native and Linux native checks; Darwin/iOS/WebKit were incomplete at the last captured state. W-B1 remains P pending the wider W-09 inventory.
- **W-B1 removal race:** RemoveCacheDirIfSame compares the expected FileInfo before calling removeCacheDirOnRoot, but does not propagate that expected identity into the later removal check. A concurrent child replacement in that interval is not covered by current tests and may be removed. This is a low-probability TOCTOU verification gap, not a demonstrated exploit.
- **W-B2:** #411 adds selected-cache/fail-closed archive-import tests; #412 routes each archive into a private 0700 cache workspace retained through tasks.flush, then identity-removes it. W-B2 remains P because #412 has no CI result and cancellation/workspace replacement bug-hunt tests are not yet committed. The implementation still uses path-based extraction writes after a preflight identity check.
- **CI provenance:** direct GitHub Actions run/job lookup returned empty/404 for the cited run IDs in this session. CI outcomes are attributed to source .review/AGENT-LOG.md entries and commit messages, not independently retrieved Actions job data.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. The source requires Go 1.26.11; the available local Go remains 1.23.2.
- **Repository boundary:** no TDrive source files or PR state were modified. Audit documentation only is written to public-shed-1.

---

### 413 — 516d514fb616d0e4985179a6b123090a6abdc9a7
**Message:** test: cover archive workspace lifetime and fallback cleanup [skip ci]  
Adds a two-archive RunImport regression. Both extracted files must upload; each workspace must be traced beneath the selected cache and remain alive through the shared tasks.flush; no tdrive-import-* workspace may remain afterward. The corrupt-after-preflight/raw-archive fallback case now also asserts workspace cleanup. Test-only W-B2 coverage.

### 414 — bb3304f9e487fba21ee9213683a409d34b39a940
**Message:** test: cover archive workspace cleanup on cancellation  
Adds TestRunImportArchiveCancellationRemovesWorkspace. Cancellation from the folder-creation callback must return context.Canceled, send no extracted files, emit import_complete, and leave no archive workspace. Run 380 (48326956520) is reported on this exact head: Tests/frontend, Static, bindings, Browser, WebKit, Windows, Darwin, Android and targeted race PASS; Linux AppImage failed on external Ubuntu mirror package retrieval (404), iOS cancelled and Windows Store skipped. This evidence comes from the source agent log, not a retrieved Actions job object.

### 415 — bd67560c8968d3db41d93dae21e6163e779f5299
**Message:** test: require mountdav resume scratch to use selected cache [skip ci]  
Adds test-first W-B3 contracts for selected-cache direct-child placement, 0700 mode, unavailable-volume fail-closed behavior, no OS-temp fallback, root-handle pinning after workspace rename/replacement, and leaving the workspace intact if its volume becomes unavailable. The test adapter still calls the old OS-temp constructor; production code is unchanged.

### 416 — 12e1a36f3c9eeb446b77d5c2e7493870dc945212
**Message:** W-B3: record session recovery and run 380 [skip ci]  
Review-log-only checkpoint. Records run 380 W-B2 status and hands off the W-B3 implementation: create a selected-cache workspace, validate/open its parent root, route resume file operations through mountscratch.Store, and close/remove the owned workspace safely.

### 417 — 4e0afb6dbc78a3735ea30d3d99e4cc1aaa0c3fba
**Message:** W-B3: pin mountdav resume scratch to selected cache [skip ci]  
Replaces OS-temp resume scratch with a randomized 0700 selected-cache workspace. mountscratch.Store receives ParentRoot/RootRelative and uses pinned os.Root operations for CreateExclusive/Open/Lstat/Remove. Writable server startup now fails closed on cache validation errors; intermediate and final assembled-file cleanup use the store. The resume store retains directory identity for close cleanup.

### 418 — 8e60a8ffa7d3278a977a6c0ef6c967846d686fab
**Message:** W-B3: test pinned resume cleanup paths [skip ci]  
Adds intermediate and final-file cleanup regressions that detach the original workspace and create a replacement at its old path. Cleanup must operate on the pinned original root and preserve replacement contents. Updates cache-storage and transfers-and-mounts architecture docs.

### 419 — 3c4e710239779d4cc3a289539e408865cead9377
**Message:** test: verify writable mountdav startup fails closed  
Adds startup integration coverage: invalid selected-volume marker means no writable server, listener, resume store or OS-temp fallback. Run 385 (48341846881) on this head is reported passing Tests/frontend, Static, Linux, Android, Browser and bindings, but Windows failed only on a POSIX permission assertion observing 0777. #420 adjusts that test.

### 420 — 673607e62972f373348dd45229df829ee7a847e4
**Message:** W-B3: guard POSIX workspace mode assertion on Windows [skip ci]  
Test-only portability fix: skip the POSIX 0700 bitmask assertion on Windows while production continues requesting 0700. Run 388 on later #423 reports Windows PASS with this guard in the ancestry; not an exact #420 run.

### 421 — 6b60eafd3018e515b807471fb9948419b043a2d2
**Message:** W-B4: document and test source-local upload staging [skip ci]  
Documents/tests the desktop encrypted-multipart exception: with a named local source and no custom cache override, upload parts stage beside the source. Explicit custom cache wins; mobile, unnamed-source or unavailable-source cases use selected cache. MaxPartBytes defaults to 1,900 MiB. Read-only-directory testing was noted as unreliable under privileged CI.

### 422 — b5ea06bd58dcd4955733fda3c7bb3404ae3e19f1
**Message:** W-B4: test fallback when source-local staging is unavailable [skip ci]  
Adds a test with a named source whose parent directory has been deleted. stageUploadPart must fall back to selected cache, preserve bytes, clean up and not recreate the missing source directory. Does not supply deterministic permission-denied coverage.

### 423 — c979884174b3a68d5e9e4b645b430102ce0b112d
**Message:** W-01: measure small upload writes under default and custom cache  
Adds real plaintext single-document Service.Upload scenarios under default and custom cache and checks metadata size, no cache/staging temp event, no unclassified write and no residual filesystem delta. Run 388 (48345813216) on this head reports Tests/frontend, Static, Browser, bindings, Android and Windows PASS; Linux, race, Darwin, WebKit, iOS and Windows Store were incomplete/cancelled.

### 424 — 44c0630cdcf1663309f6f73eb8eff3a396e288e0
**Message:** W-02: measure multipart upload writes under default and custom cache [skip ci]  
Adds plaintext multipart Service.Upload measurement with durable part-size assertions and no unexpected cache/temp writes. Its initial fixture boundaries did not match the payload; #425 corrects the test fixture.

### 425 — b09bce1fc58557e42bceab4523220259a52285cb
**Message:** W-02: correct multipart fixture and part boundaries [skip ci]  
Test-only repair: changes the payload to 13 bytes and expected part sizes to 4/4/4/1. No production behavior changes.

### 426 — c389c08a7da9e1477d3bd92087e35e748fe8768c
**Message:** W-03: measure encrypted upload ciphertext placement and size [skip ci]  
Adds plain/encrypted single-part uploads under default/custom cache. Plain upload creates no ciphertext temp; encrypted upload creates one selected-cache ciphertext temp and checks TDE1 size (50-byte header + payload + 16-byte AEAD tag for the small fixture). Telemetry parsing now preserves quoted cache_dir. Does not exercise the encrypted multipart source-local route.

### 427 — c44a359e28a26d2d9b544238877f9d7e6d8b4f99
**Message:** W-04: verify low-memory upload does not spill to disk  
Adds a Low-memory multipart plaintext Service.Upload test under default/custom cache. It applies the Low preset using simulated 8 GiB RAM, 256 MiB Go limit and 70% transient budget, and verifies exact part sizes plus no scratch writes. Run 389 (48347480564) is reported on this head with Tests/frontend, Static, race, Windows, Android and bindings PASS; several other platforms were cancelled/incomplete.

### 428 — 77fe7faa73f8e134ff8e714c26dd23003b1c7220
**Message:** W-04: sort write-path test imports [skip ci]  
Import ordering only; no production or test behavior change.

### 429 — 39f640e61ac5889bc33dc75aefab6c9086c65ba3
**Message:** W-05: measure encrypted upload cancellation cleanup [skip ci]  
Adds a cancellation-aware fake Telegram sender and exercises encrypted Service.Upload cancellation at 0/50/99%, under default and custom cache. Checks context cancellation, no accepted send or metadata, exact selected-cache ciphertext bytes/event, and no residual temp file.

### 430 — 47d3b04b205d75f7a5c836b544bc5961ad265500
**Message:** W-06: measure encrypted upload cleanup after Telegram failure [skip ci]  
Injects definitive Telegram send failure after ciphertext staging under default/custom cache. Checks error identity, no accepted file or metadata, exact ciphertext telemetry and no leftover temp.

### 431 — a10c30c30f59bd551307261433308ffe3175aee3
**Message:** W-07: verify destination-local download cancellation cleanup  
Adds real plain single-file download cancellation coverage at 0/50/99%, under default/custom cache. It checks no published destination, no leftover destination-local .tdrive-download-* sibling and exact telemetry bytes. Architecture docs explain that final output, ciphertext, parts and rollback backup intentionally sit beside destination for same-directory atomic rename. Encrypted and folder downloads remain untested. Run 391 (48349600678) on this head failed compilation because writepaths_test.go lacked the io import; #432 adds it.

### 432 — e142e5f87696c5664637fd34c05337dc901b4ba6
**Message:** W-05: import io for write-path cancellation fixtures [skip ci]  
Adds the missing standard-library io import to the W-05/W-07 test wrappers. Test bodies and production code are unchanged. No post-fix workflow is recorded in this batch.

---

## Checkpoint after commit 432

- **Audited:** 432 / 522 commits; 90 remain.
- **Last audited source SHA:** e142e5f87696c5664637fd34c05337dc901b4ba6 (#432).
- **Next source SHA:** a3ab948984604029d7272099e1eee0953b3c65a4 (#433, W-08 image-preview and in-memory video-range measurement).
- **Batch:** 20 commits (#413–432); source compare order verified and all commit diffs inspected.
- **W-B2:** #413/#414 add multi-archive-through-flush, raw-fallback cleanup and cancellation cleanup tests. Run 380 on exact #414 is reported core-green except external Linux AppImage package-mirror 404; iOS cancelled and Windows Store skipped. Extraction still uses path-based MkdirAll/OpenFile after one preflight identity check, so path/volume replacement during extraction remains an open verification gap.
- **W-B3:** #415 adds test-first contracts; #417 adds selected-cache pinned-root mountdav I/O; #418 covers file cleanup after workspace-path replacement; #419 tests startup fail-closed; #420 guards the POSIX mode assertion on Windows. Run 385 exposed the Windows test-only permission-mask mismatch; run 388 on later #423 reports Windows PASS with the fix in ancestry. Broader platform closure remains pending.
- **Directory cleanup identity:** RemoveCacheDirIfSame checks caller expected FileInfo, then delegates without passing that identity into the final remove helper. A replacement between those checks may be removed by root.RemoveAll. Existing tests only cover replacement before the API call. Treat as a low-probability TOCTOU hardening gap, not a demonstrated exploit. RemoveTempFile instead pins its parent root and verifies file identity before unlink.
- **W-B4:** #421 documents/tests desktop named-source encrypted multipart staging when no custom cache override exists; #422 tests fallback when the source parent is missing. The privileged-runner read-only case is nondeterministic; an end-to-end encrypted multipart Service.Upload test remains desirable.
- **W-01..W-04:** #423 adds plaintext single-file upload measurement; #424/#425 add/fix multipart fixture boundaries (13 bytes, 4/4/4/1); #426 adds plain/encrypted single-part ciphertext measurement; #427 adds Low-memory multipart no-spill; #428 sorts imports. Runs 388 and 389 report core/test gates passing on their respective heads, with several platform jobs incomplete/cancelled.
- **W-05..W-07:** #429 measures encrypted upload cancellation; #430 Telegram failure cleanup; #431 plain single-file download cancellation and destination-local temp cleanup. Encrypted/folder download variants remain. Run 391 on #431 failed compile due missing io; #432 fixes the import, but no post-fix run is recorded.
- **Harness limits:** file snapshots omit directory-only changes; 5 ms sampling can miss short-lived peaks; uninstrumented writes may evade telemetry. W-01..W-24/cache-writes inventory and Phase W/Phase Z remain incomplete.
- **CI provenance:** historical Actions run/job retrieval returned empty/404; statuses above are attributed to commit-carried source agent-log records, not independently retrieved Actions payloads.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. Source wants Go 1.26.11; available local Go is 1.23.2.
- **Repository boundary:** no TDrive source files or PR state were modified; audit updates are in public-shed-1 only.


### 433 — a3ab948984604029d7272099e1eee0953b3c65a4
**Message:** W-08: measure image preview and in-memory video range caching [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 16:50:47 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/a3ab948984604029d7272099e1eee0953b3c65a4  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Adds `TestWritePathHarnessImagePreviewAndVideoRangeCacheDoNotWriteDisk` for default and custom cache roots. The test uploads a small PNG through the file service, calls `PreviewFile`, and checks decoded Base64 bytes and `image/png` MIME. It also opens a 1 MiB video with `media.Service` (video thumbnail generation intentionally disabled), fetches a full HTTP range, and counts Telegram `ReadDocumentRange` calls/bytes. The repeat request must reuse the in-memory range cache without additional Telegram reads. The harness expects no disk deltas, removals, unknown paths or write events.

**Classification:** W-08 measurement coverage; test-only, no production behavior change.  
**CI:** `[skip ci]`. Run 391 (48349600678) on earlier head `a10c30c` failed because the W-05/W-07 wrapper omitted the `io` import; #432 adds it, but that run does not validate #433.  
**Limits:** This isolates preview/range caching, not thumbnail generation, eviction policy or concurrent range activity. The initial first-read byte expectation was corrected in #440: the reader fetches a 256 KiB startup prefix plus a 1 MiB aligned cache block.

---

### 434 — 1100dd0c2b179837563798622f80bec92a3ff207
**Message:** W-09: measure image and video thumbnail cache writes [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 16:57:17 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/1100dd0c2b179837563798622f80bec92a3ff207  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Adds `TestWritePathHarnessImageAndVideoThumbnailCachesUseSelectedCache` for default/custom roots. It exercises the file service's real `Thumbnail` method with a controlled Telegram thumbnail and a real `media.Service` configured with an injected deterministic video-frame generator. It checks exact image/frame payload sizes, one cache fill followed by cache-hit reuse, selected `thumbnails` paths, peak bytes and telemetry. The harness classifier now recognizes the `thumbnail` event component and the `thumbnails` root itself, fixing directory-creation events being labelled unknown. No production files change.

**Classification:** W-09 cache-write measurement and cache-hit integration coverage; test/harness only.  
**CI:** `[skip ci]`; exact-head validation not established. The source log's focused bug hunt says `thumbnail.Cache.GetLimited` rejects oversized entries and validates regular-file identity and complete read length; existing unit tests cover oversize and truncated/corrupt reads.  
**Limits:** The video generator is test code, not mpv/native decoder interoperability. W-B1 workspace-race tests remain separate.

---

### 435 — 5de8b69bb07bd7055fbaefde818a959d78f883ab
**Message:** W-10: measure rendition preparation source staging and cleanup  
**Author/date:** Deepesh J — 2026-12-09 17:02:27 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/5de8b69bb07bd7055fbaefde818a959d78f883ab  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Completes W-09 event coverage by asserting the video-thumbnail-workspace creation event. Adds `TestWritePathHarnessRenditionPreparationUsesSelectedCache` for default/custom cache x plaintext/encrypted source. It uploads a generated JPEG, invokes `PrepareRemoteRenditions`, and checks source staging bytes (original or ciphertext), published thumbnail/preview sidecars and matching encryption flags, drained rendition outbox, and that a second preparation is a no-op without another source download. Write telemetry and peak byte counts must match selected-cache paths; no unknown/residual file deltas are allowed.

**Classification:** W-10 staging/sidecar measurement; test-only.  
**CI:** This is batch code commit 4/4 and triggered run 394 (48356654073). The source agent log records a shared `Fatalf` format/argument mismatch in this commit affecting Linux/Windows vet/build jobs. Generated bindings passed; the logged statuses for other gates are mixed/in-progress, not a green run. #436 repairs the mismatch.  
**Limits:** Test key and fake Telegram service validate local preparation semantics, not remote encryption interoperability or all corruption/retry paths.

---

### 436 — 0e2cc24ac1b84bd4baef4b3992a6d9edabb44c2e
**Message:** W-10: fix rendition test diagnostic arguments [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 17:06:37 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/0e2cc24ac1b84bd4baef4b3992a6d9edabb44c2e  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Removes one redundant literal argument from a `Fatalf` call in the new W-10 test. The format string has four operands, while the original call supplied five values. This is a diagnostic/vet repair only; assertions and production behavior are unchanged.

**Classification:** CI/test compilation fix.  
**CI:** `[skip ci]`, first commit in the next four-code-change cadence. No post-fix exact-head pass is recorded in the inspected evidence.

---

### 437 — 4fbb14db4c13aac602b41e18772e5ddf53c692c6
**Message:** W-11: measure WebDAV PUT buffer and mount staging bytes [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 17:11:44 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/4fbb14db4c13aac602b41e18772e5ddf53c692c6  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Adds `TestWritePathHarnessWebDAVPutAndMountStagingUseSelectedCache`. It creates a local writable WebDAV server, real `mountadapter.Session` and disk-backed `mountwrite.DiskStagingStore`, then sends a 64 MiB chunked PUT under default and custom cache configurations. At the hidden-upload handoff, the test checks that one 64 MiB `tdrive-mountdav-put-*` buffer and a 64 MiB per-drive mount staging file coexist beneath the selected cache. It also checks HTTP success, remote-received byte count and SHA-256, event classification, peak sizes, and cleanup.

**Classification:** W-11 write-path integration measurement; no production code change.  
**CI:** `[skip ci]`; exact-head validation pending. The local fixture uses a fake remote/resolver, not an external storage provider.  
**Limit:** The first version checked coexistence but did not actually call the deterministic peak sampler at that handoff; #438 corrects this. This is disk accounting, not process RSS/native-memory accounting.

---

### 438 — 825b19035e5c2cb9c142a4b0f024092407444996
**Message:** W-11: sample peak while PUT and mount staging coexist [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 17:14:34 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/825b19035e5c2cb9c142a4b0f024092407444996  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Adds a sampler callback to the fake remote's `UploadHidden` path and invokes it after the test callback has proved the PUT buffer and staged object are simultaneously present. The harness injects `h.samplePeakBytes`, making peak measurement deterministic at the overlap point instead of relying only on the 5 ms sampler. It also replaces a redundant hash of the source fixture with a check that `request.StoredSHA256` matches the expected digest; the remote wrapper still hashes the actual staged bytes.

**Classification:** Test measurement correction; production behavior unchanged.  
**CI:** `[skip ci]`, third code-change commit in the cadence. Run 394 on the preceding W-10 head remained red on the shared vet-format error; exact W-11 validation was still pending.

---

### 439 — ebc0becb6be219351b0f961346aa47d12911d62c
**Message:** W-12: measure archive import bytes under default and custom cache  
**Author/date:** Deepesh J — 2026-12-09 17:28:57 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/ebc0becb6be219351b0f961346aa47d12911d62c  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Adds `TestWritePathHarnessMeasuresArchiveImportDefaultAndCustom`, creating a two-entry ZIP and running the real `Service.RunImport` flow for default/custom cache roots. It classifies both `tdrive-import-*` workspaces and descendants, verifies workspace/extraction events and exact byte sizes, samples the combined extracted-file peak from the folder-creation callback after extraction, verifies both files are uploaded, and checks the temporary workspace is removed.

**Classification:** W-12 archive-import write measurement; test-only.  
**CI:** This was code commit 4/4 after #436 and triggered run 397 (48362189885). The next source-log update (#441) records W-08 and W-12 test failures on Linux, and W-08 on Windows. W-08's first-range expectation omitted the 256 KiB startup prefix; W-12 assumed send order matched ZIP/tree order. Generated bindings, Android and Static were reported successful at the snapshot; Browser, Tests and targeted race were still running, Darwin/iOS/WebKit queued. This is not a green run.  
**Limits:** The two-entry small ZIP is normal-path coverage, not a substitute for archive traversal/symlink, decompression-bomb or cancellation testing already handled separately.

---

### 440 — 0bf0153a4cf6491d233d0df47a36a34fd25683ae
**Message:** W-08/W-12: correct range accounting and archive upload assertions [skip ci]  
**Author/date:** Deepesh J — 2026-12-09 17:33:41 UTC  
**Commit URL:** https://github.com/silicon-valley-mafia/TDrive/commit/0bf0153a4cf6491d233d0df47a36a34fd25683ae  
**Files:** `.review/AGENT-LOG.md`, `.review/SPEC-MATRIX.md`, `backend/datadir/writepaths_test.go`.

Two test-only fixes. W-08 now expects exactly two initial remote range reads totalling 1 MiB + 256 KiB (1,310,720 bytes): the 256 KiB startup prefix plus the 1 MiB aligned cache block. The ranges overlap by design; an identical subsequent request must still hit the in-memory cache without extra Telegram reads. W-12 now maps expected entry basenames to sizes and checks sent files independent of enumeration order, rejecting unexpected, missing or incorrectly sized entries.

**Classification:** Test expectation repair; no production behavior change.  
**CI:** `[skip ci]`, first code-change commit in the next cadence. The source log on #441 records run 397's W-08/W-12 failures on #439. GitHub check-runs for #440 returned zero, and the Actions lookup by head returned no workflow runs during this audit. There is no post-fix pass to claim.  
**Remaining:** W-08/W-12 are corrected but unverified after fix; W-09/W-10/W-11 also lack an evidenced exact-head green run. Phase W remains incomplete.

---

## Checkpoint after commit 440

- **Audited:** 440 / 522 commits; 82 remain.
- **Last audited source SHA:** 0bf0153a4cf6491d233d0df47a36a34fd25683ae (#440).
- **Next source SHA:** bcd652ce25b402873b881e1308a9b4c2dd07e6a7 (#441, W-13 desktop photo-backup staging measurement).
- **Batch:** 8 commits (#433–440). Compare order, author/date metadata and diffs were checked. The earlier saved handoff at #332 was stale; the persistent destination already documented through #432, so this batch resumes at #433 without duplicating #333–340.
- **W-08:** #433 adds image-preview and in-memory video-range-cache disk-write checks. #440 corrects first-read accounting to the 256 KiB startup prefix plus 1 MiB aligned block and retains the repeat-read cache-hit assertion.
- **W-09:** #434 adds selected-cache image/video thumbnail persistence and cache-hit checks; #435 adds explicit video-workspace creation telemetry. The video-frame generator is a test fake; W-B1 workspace-race checks remain separate.
- **W-10:** #435 measures rendition-source staging for default/custom and plain/encrypted cases, sidecar publication, outbox drain and repeat no-op. #436 repairs a test-only vet-format argument mismatch.
- **W-11:** #437 exercises a 64 MiB chunked WebDAV PUT through the local DAV/mountadapter/session/staging path; #438 makes simultaneous PUT-buffer/mount-stage peak sampling deterministic.
- **W-12:** #439 measures two-file ZIP extraction workspace/file writes and cleanup; #440 removes the send-order assumption.
- **CI:** Run 394 on #435 exposed a Fatalf/vet formatting error on Linux/Windows; #436 fixes it but no post-fix exact-head pass was retrieved. Run 397 on #439 failed W-08 on Linux/Windows and W-12 on Linux; #440 repairs those tests. Some other gates were reported successful while several jobs were still running/queued. The #440 check-runs and Actions lookup yielded no records; no green result is inferred.
- **Harness boundary:** snapshots omit directory-only changes; the 5 ms sampler can miss short-lived files unless a deterministic hook is used; uninstrumented writes may evade telemetry. W-01–W-24 and Phase Z remain incomplete.
- **Local verification:** No local Go tests, gofmt or frontend tests were run. The source requires Go 1.26.11; available Go is 1.23.2.
- **Repository boundary:** No TDrive source files, branches or PR state were modified. Documentation is confined to public-shed-1.
