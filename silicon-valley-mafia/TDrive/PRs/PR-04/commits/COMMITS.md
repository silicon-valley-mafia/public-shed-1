# PR #4 — commit-by-commit documentation

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/4
- **Audit status:** Not started.
- **Commit inventory:** Pending retrieval from the GitHub compare endpoint; no count is assumed here.

## Audit policy
Every commit in the verified compare series will receive an individual record with its full SHA, subject, author/date when available, source link, files changed, behavior-level code changes, motivation/root cause (distinguishing stated from inferred), fixed/partially fixed/unfixed/unverified status, classification, pros/cons, test and CI evidence, and relationship to later commits. Missing or truncated evidence will be stated explicitly.

## Commit records

No commit has been documented yet. The section will be populated only after the source commit inventory and actual diffs are retrieved.


## Commit #1 — add a desktop-configurable cache location

- **SHA:** [a846deba3f0c63e66b4426dbe7f6a2744cf7fba7](https://github.com/silicon-valley-mafia/TDrive/commit/a846deba3f0c63e66b4426dbe7f6a2744cf7fba7)
- **Message/date:** feat: add desktop configurable cache location — Deepesh J, 2026-12-01 01:23:45 UTC.
- **Files:** 29 files; 3,273 additions and 113 deletions. Main areas: datadir, file staging, thumbnail cache, updater, App cache-location API, Wails bindings, profile menu, Settings E2E/DOM tests, localization, architecture docs and screenshot.
- **Code changes:** Adds a native desktop directory picker under the profile menu, GetCacheLocation/SelectCacheLocation Wails methods, a CacheLocation DTO and frontend API wrapper. The chosen canonical base and a random filesystem identity marker are stored separately from durable application data in a private cache-location.json preference. The marker lives at the selected filesystem root, outside the TDrive cache child, so an unmounted removable volume cannot be mistaken for the empty directory left at its mount point. The selected directory is opened and compared with its pathname using SameFile checks while validating, probing writability and creating/verifying the marker. The selected cache child must be a real directory, not a symlink, and must not overlap persistent TDrive data. The marker is written as a private regular file and must match on subsequent cache operations.
- **Integration:** datadir gains SetCustomCache, CacheBase, ValidateCacheVolume and custom-root-aware CacheDir/CreateCacheTemp/CleanupCacheTemps. CacheDir uses a single-level Mkdir and repeated validation around creation/chmod. File upload staging prefers the explicit custom cache rather than source-local temp storage. Thumbnail cache operations receive a directory validator and reject symlinked entry/shard paths. Updater cache creation, pruning, downloads and installation gain cache-volume validation; if the custom volume is unavailable, cleanup is skipped and updater actions fail closed. Core startup warns and skips cache cleanup for an unavailable custom volume rather than treating it as a fatal backend startup error. Existing cache contents are left in their prior location and regenerate as needed.
- **Root cause / motivation:** Give desktop users control over where disposable cache data is stored, including external/removable storage, without moving SQLite/session/encryption/journal state or writing into the underlying mount-point filesystem after an unmount.
- **Status:** **Initial feature implementation.** The loader is wired from the App startup path before cache-backed services are initialized. Later commits tighten marker read bounds and extend safe temporary-file cleanup across services.
- **Classification:** User-facing settings; filesystem identity; cache path validation; thumbnail/updater integration; generated bindings; E2E and localization.
- **Pros:** Fail-closed volume identity is stronger than checking that a path merely exists; path handles and SameFile checks reduce unmount/symlink replacement races; persistent data remains separate; cache failure does not prevent non-cache application operations; cache consumers share the same validator contract.
- **Cons / risks:** On Windows, replacing the small preference file removes the old file before rename, so that preference update is explicitly not atomic on that platform. Existing cache data is not migrated. The marker reader is unbounded in this first version; #5 later imposes a 1 KiB bound and rechecks file identity around reads. Pathname-based checks still require repeated validation to narrow races; later cleanup work adds inode identity checks before unlinking scratch paths.
- **Tests / validation:** Adds broad datadir tests for read-only marker validation, missing/mismatched markers, symlinked roots/marker/cache child, private directory modes, mount identity changes and temp creation/cleanup; thumbnail tests for symlink and validator failure; updater cache/download tests for unavailable volumes, symlinks and stop-writing behavior; ProfileMenu DOM/E2E coverage and a CI screenshot artifact step. The check-runs query returned zero runs for this exact SHA; no passing CI result is claimed.
- **Follow-up:** #2 adjusts mount-point test semantics and E2E selectors; #5 bounds marker reads; #7–#10 standardize safe temp-file cleanup and add replaced-path regression coverage.

## Commit #2 — address configurable-cache-location integration/test findings

- **SHA:** [27ccaf60446699705075ab26c15f1dc2e9dbfa88](https://github.com/silicon-valley-mafia/TDrive/commit/27ccaf60446699705075ab26c15f1dc2e9dbfa88)
- **Message/date:** fix: address configurable cache location CI findings — Deepesh J, 2026-12-01 01:57:58 UTC.
- **Files:** frontend/e2e/settings-helpers.ts; internal/app/cache_location.go and cache_location_test.go; internal/app/updates_test.go; 26 additions and 16 deletions.
- **Code changes:** Changes the Settings E2E helper to use the stable profile-menu ID instead of a translated accessible name. In cache-base validation, uses a separately named probeHandle/openErr for the existing TDrive child directory, then stats and closes that handle. Updates the unmarked-mount-point test to compare the selected mount-point directory with the retained cache base using os.SameFile rather than requiring identical path strings. Updates the updater test to configure a marker-backed custom cache (SetCustomCache) rather than a plain platform cache override.
- **Root cause / motivation:** Correct assumptions uncovered while validating the new feature: paths may be canonicalized, UI labels are localized, and an unavailable selected removable volume must be modeled as a marker-required custom cache rather than a generic SetCache override.
- **Status:** **Integration/test correction.** Does not add a new user-facing cache workflow.
- **Classification:** E2E stability; filesystem identity assertion; cache validation tests.
- **Pros/cons:** Makes tests reflect inode identity rather than string equality and keeps selectors stable after locale changes. The probe-handle rename is small; it also makes ownership/closure of the opened probe directory explicit.
- **Tests / validation:** Updates existing tests only. No check run or passing CI result was returned for this exact SHA.
- **Follow-up:** #3 fixes a test compile issue; #4 further removes translated Settings navigation names from the E2E helper.

## Commit #3 — restore the cache-location test binding declaration

- **SHA:** [dc4af0a6afc28dcc1bcec1169928de99fd54f672](https://github.com/silicon-valley-mafia/TDrive/commit/dc4af0a6afc28dcc1bcec1169928de99fd54f672)
- **Message/date:** fix: restore cache location test binding — Deepesh J, 2026-12-01 02:05:50 UTC.
- **Files:** internal/app/cache_location_test.go; one-line change.
- **Code changes:** Changes the reassignment of directory, err from directory, err = datadir.CacheDir() to a short declaration, directory, err := datadir.CacheDir(), in the test scope where directory had not been declared.
- **Root cause / motivation:** The preceding test edit used assignment where a new local variable was needed, preventing the test file from compiling.
- **Status:** **Test compile fix.** No production behavior changes.
- **Classification:** Go test compilation correction.
- **Pros/cons:** Minimal and restores the intended assertion flow. It does not increase behavioral coverage.
- **Tests / validation:** No new tests; no check run or exact-head pass was returned.
- **Follow-up:** #4 stabilizes the E2E navigation selectors independently of locale.

## Commit #4 — use stable Settings selectors after locale changes

- **SHA:** [87ea1123c039b96b9ad047884537f8006b069e13](https://github.com/silicon-valley-mafia/TDrive/commit/87ea1123c039b96b9ad047884537f8006b069e13)
- **Message/date:** test: use stable settings selectors after locale changes — Deepesh J, 2026-12-01 02:07:15 UTC.
- **Files:** frontend/e2e/settings-helpers.ts; 5 additions and 4 deletions.
- **Code changes:** Locates the Settings dialog by the stable settings-modal ID rather than the translated accessible name; maps the Photo backup label to the backup section ID and selects sections through their settings-nav IDs instead of localized button names.
- **Root cause / motivation:** The E2E helper must work after the workspace language has changed; translated text is not a stable automation selector.
- **Status:** **Test-harness correction only.**
- **Classification:** Playwright selector stability; localization-safe test automation.
- **Pros/cons:** Decouples test navigation from locale and display copy. Section-name-to-ID mapping still needs updating if new sections or ID conventions are introduced.
- **Tests / validation:** Changes the shared E2E helper; no new scenario and no check run/pass was returned for this SHA.
- **Follow-up:** Continue cache volume identity hardening with bounded marker reads in #5.

## Commit #5 — bound cache-volume marker reads and pin marker identity

- **SHA:** [226f08f4db7c0ea02959f9fe4c00d7b5bbcbdf2c](https://github.com/silicon-valley-mafia/TDrive/commit/226f08f4db7c0ea02959f9fe4c00d7b5bbcbdf2c)
- **Message/date:** fix: bound cache volume marker reads — Deepesh J, 2026-12-01 02:28:00 UTC.
- **Files:** backend/datadir/datadir.go and tests; internal/app/cache_location.go and tests; 122 additions and 11 deletions.
- **Code changes:** Defines CacheVolumeMarkerMaxBytes = 1024 and a shared ReadCacheVolumeMarker helper. It reads at most limit+1 bytes, rejects nil readers, read errors, oversize contents and empty markers. The saved marker string is also length-checked before use. Runtime volume validation now opens the marker, stats the opened file, requires a regular file and SameFile equality with the earlier Lstat, reads through the bounded helper, closes it, re-Lstats the path and verifies the inode is unchanged before comparing contents. Startup loading and the existing-marker path used when selecting a cache root use the same bounded reader and identity checks.
- **Root cause / motivation:** The initial marker implementation used os.ReadFile/io.ReadAll without a size ceiling. A corrupted or replaced marker could cause unbounded allocation during startup or repeated cache operations; path replacement during a marker read also needed a pinned-file check.
- **Status:** **Production hardening and regression tests added.**
- **Classification:** Bounded file input; filesystem race resistance; cache-volume identity.
- **Pros:** One reusable 1 KiB bound applies to startup, selection and runtime validation; regular-file/SameFile checks prevent accepting a symlink or swapped marker; a mismatched/oversized marker keeps the cache unavailable.
- **Cons / risks:** A fixed 1 KiB maximum is far above generated marker size but is now part of the marker-format contract. All marker-consuming code must continue to use the shared helper rather than reintroducing unbounded reads.
- **Tests / validation:** Adds datadir coverage for oversized runtime markers and App startup rejection of oversized saved markers; existing matching/mismatch/symlink cases continue to exercise the helper paths. No check run or exact-head pass was returned.
- **Follow-up:** #6 is import formatting only; #7 begins safe cleanup of staged upload files when cache volume identity changes.

## Commit #6 — format cache-location test imports

- **SHA:** [faebb02a76fdf8c206b085a713972d94caf9189f](https://github.com/silicon-valley-mafia/TDrive/commit/faebb02a76fdf8c206b085a713972d94caf9189f)
- **Message/date:** style: format cache location test imports — Deepesh J, 2026-12-01 02:29:46 UTC.
- **Files:** internal/app/cache_location_test.go; one addition and one deletion.
- **Code changes:** Reorders the strings import into gofmt's standard lexical grouping/order.
- **Root cause / motivation:** Keep test imports formatted consistently after #5.
- **Status:** **Formatting only.**
- **Classification:** Go style/formatting.
- **Pros/cons:** No behavior change; reduces formatting noise in later edits.
- **Tests / validation:** No tests changed; no CI result claimed.
- **Follow-up:** #7 modifies upload-temp cleanup behavior.

## Commit #7 — preserve mount-point files during upload-temp cleanup

- **SHA:** [6085763c28ac03245e737edcce2d661b84bca886](https://github.com/silicon-valley-mafia/TDrive/commit/6085763c28ac03245e737edcce2d661b84bca886)
- **Message/date:** fix: preserve mount-point files during upload cleanup — Deepesh J, 2026-12-01 02:37:55 UTC.
- **Files:** backend/services/file/service.go and new service_cache_location_test.go; 68 additions and 6 deletions.
- **Code changes:** Replaces repeated Close()+os.Remove(temp.Name()) cleanup in ciphertext and multipart staging failure paths with discardStagedTemp. The helper stats the open file, closes it, validates the selected cache volume, Lstats the path, requires a regular file and SameFile equality with the descriptor, then removes it. If the selected filesystem disappears or the pathname now points to a different inode beneath the mount point, it leaves the pathname untouched. Adds tests showing a cache-temp file survives when the marker changes and is removed normally when the cache remains valid.
- **Root cause / motivation:** A removable cache volume can disappear while a temp file is open; the same pathname may then refer to an unrelated file on the underlying mount-point filesystem. Blind os.Remove(temp.Name()) could delete that unrelated file.
- **Status:** **Production cleanup hardening for file-service staging.** #8 later moves the shared operation into datadir.
- **Classification:** Filesystem race/TOCTOU mitigation; upload-temp lifecycle.
- **Pros/cons:** Uses inode identity and volume validation before unlinking and reuses one helper for multiple file-service failure paths. The helper is local to the file service and returns no error, so its caller cannot distinguish “successfully removed” from “left behind for safety”; this is superseded by #8's error-returning shared API.
- **Tests / validation:** Adds tests for both changed-volume preservation and normal cleanup. No check run or exact-head pass was returned.
- **Follow-up:** #8 centralizes the same policy for encryption and file staging; #9 applies it to WebDAV, rendition and upload cleanup call sites.

## Commit #8 — centralize safe cache-temp removal

- **SHA:** [b5d2abf4a18ef42d40feff79ffad7e965372a2fc](https://github.com/silicon-valley-mafia/TDrive/commit/b5d2abf4a18ef42d40feff79ffad7e965372a2fc)
- **Message/date:** fix: centralize safe cache temp cleanup — Deepesh J, 2026-12-01 02:39:43 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/encryption/service.go; backend/services/file/service.go; 88 additions and 18 deletions.
- **Code changes:** Adds datadir.RemoveCacheTemp(file) returning an error. It handles nil, stats the open descriptor, closes it, validates the selected cache volume, Lstats the path, requires a regular file and SameFile equality with the opened file, then removes it. Missing paths are already-cleaned success; volume/path identity failures return an error and leave the path untouched. Replaces the file service's local discardStagedTemp implementation with the shared helper and switches encryption temp failure/seek cleanup to the same function.
- **Root cause / motivation:** The #7 safety rule was needed outside the file service as well, and duplicating a filesystem-sensitive unlink protocol risks inconsistent cleanup behavior.
- **Status:** **Shared production helper added and initial callers migrated.**
- **Classification:** Shared filesystem lifecycle API; temp cleanup; mount-removal race safety.
- **Pros/cons:** Establishes one implementation for inode-pinned unlink, propagates errors to callers that choose to handle them, and prevents deleting unrelated replacement paths after unmount/replacement. Several existing call sites intentionally ignore the cleanup error, so retained temp files may require startup orphan cleanup.
- **Tests / validation:** Adds tests for ordinary deletion and preservation when the selected marker changes. No CI run/pass was returned for this SHA.
- **Follow-up:** #9 migrates WebDAV/rendition/upload cleanup sites; #10 adds explicit replaced-path protection.

## Commit #9 — use the shared cache-temp cleanup across services

- **SHA:** [b35ab1821d8f6c972764efa7d230947bd56ba652](https://github.com/silicon-valley-mafia/TDrive/commit/b35ab1821d8f6c972764efa7d230947bd56ba652)
- **Message/date:** fix: guard cache scratch cleanup across services — Deepesh J, 2026-12-01 02:41:13 UTC.
- **Files:** backend/mountdav/put_body_buffer.go, backend/services/file/rendition_prepare.go and backend/services/file/upload.go; 6 additions and 17 deletions.
- **Code changes:** Uses datadir.RemoveCacheTemp instead of local Close()+os.Remove logic for unknown-length WebDAV PUT body buffers, rendition preparation scratch, encrypted upload temp files and multipart part staging cleanup.
- **Root cause / motivation:** Extend the #8 inode-pinned, volume-validated cleanup contract to every inspected service that owns cache scratch files.
- **Status:** **Caller migration; production behavior is now consistently routed through the shared helper.**
- **Classification:** Cross-service cleanup refactor; cache-volume safety.
- **Pros/cons:** Removes duplicate unlink code and makes cleanup semantics uniform across WebDAV, rendition and upload flows. Cleanup errors are ignored at several deferred/error paths, so safe retention can leave files until startup cleanup rather than surfacing a user-visible failure.
- **Tests / validation:** No new test files in this commit; the helper's tests are from #8 and additional replacement-path coverage follows in #10. No CI pass claimed.
- **Follow-up:** #10 tests the path-replacement attack directly and documents which services use the helper.

## Commit #10 — test that cleanup does not unlink a replacement file

- **SHA:** [41b6077b3b12453bd1a57845fafbceb8f7d4cf01](https://github.com/silicon-valley-mafia/TDrive/commit/41b6077b3b12453bd1a57845fafbceb8f7d4cf01)
- **Message/date:** test: protect replaced cache temp paths — Deepesh J, 2026-12-01 02:50:55 UTC.
- **Files:** backend/datadir/datadir_test.go and docs/architecture/cache-storage.md; 45 additions.
- **Code changes:** Adds TestRemoveCacheTempDoesNotRemoveReplacedPath. The test creates an open cache temp, removes its pathname, writes an unrelated replacement file at the same path, then verifies RemoveCacheTemp returns an error and leaves the replacement contents intact. It is skipped on Windows because the test's open-file replacement operation is not supported there. Architecture docs state that encrypted uploads, multipart staging, rendition preparation and unknown-length WebDAV PUT all use RemoveCacheTemp and that abandoned owned temps can be retried by startup cleanup.
- **Root cause / motivation:** Verify the essential SameFile guard against a pathname replacement, not only against a changed mount marker.
- **Status:** **Regression test/documentation only; production helper unchanged.**
- **Classification:** Adversarial filesystem test; architecture documentation.
- **Pros/cons:** Demonstrates that a stale descriptor cannot authorize deletion of a different inode at the same pathname. The exact replacement test is platform-limited and skipped on Windows; separate Windows behavior still needs CI/platform evidence.
- **Tests / validation:** Adds one non-Windows regression test; no check run or exact-head result was returned for this SHA.
- **Follow-up:** Continue with #11; keep distinguishing helper implementation, migrated callers and the tests that prove each property.
