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
