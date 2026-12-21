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


## Commit #11 — pin cache-temp deletion to its opened parent directory

- **SHA:** [92f4897f75306a410427b245caeefe8f688b67db](https://github.com/silicon-valley-mafia/TDrive/commit/92f4897f75306a410427b245caeefe8f688b67db)
- **Message/date:** fix: pin cache temp removal to its parent [skip ci] — Deepesh J, 2026-12-01 02:53:08 UTC.
- **Files:** backend/datadir/datadir.go; 14 additions and 4 deletions.
- **Code changes:** RemoveCacheTemp now opens the temp file's parent with os.OpenRoot, Lstats the basename relative to that root, verifies the entry is a regular file and the same inode as the original descriptor, revalidates the selected cache volume, then calls Root.Remove on the basename. It no longer unlinks through the original absolute path.
- **Root cause / motivation:** Even after the #8 SameFile check, the selected volume could disappear between validation and os.Remove(name), causing the absolute pathname to resolve against the underlying mount-point filesystem. A pinned parent root keeps deletion relative to the directory object opened before the race.
- **Status:** **Production race-hardening refinement.**
- **Classification:** Descriptor-relative filesystem operation; mount/unmount race defense.
- **Pros/cons:** Narrows the pathname redirection window and avoids resolving the deletion path again from the process root. Still relies on validation immediately before the relative unlink; later commits apply the same opened-root approach to directory cleanup and other cache consumers.
- **Tests / validation:** No new test in this commit; #10 already tests replacement of the temp pathname, while #11 changes the deletion mechanism. No check run/pass claimed.
- **Follow-up:** #12 applies opened-root cleanup to startup orphan deletion; #13/#14 apply it to updater pruning.

## Commit #12 — pin startup cache-temp cleanup to its opened root

- **SHA:** [f458bfc7e9d523e5a41dbc2f64943b1d9671f069](https://github.com/silicon-valley-mafia/TDrive/commit/f458bfc7e9d523e5a41dbc2f64943b1d9671f069)
- **Message/date:** fix: pin startup cache cleanup to its root [skip ci] — Deepesh J, 2026-12-01 02:54:20 UTC.
- **Files:** backend/datadir/datadir.go and docs/architecture/cache-storage.md; 47 additions and 9 deletions.
- **Code changes:** CleanupCacheTemps validates the cache, opens its directory with os.OpenRoot, obtains the handle's Stat and compares it with Lstat of the named path using SameFile. It reads entries from a directory handle opened relative to the root. Before each deletion it revalidates volume identity, compares the enumerated entry's Info with Root.Lstat of the current name, and uses Root.Remove. If a directory entry changes or cannot be safely inspected, it is left in place and logged rather than unlinked by path.
- **Root cause / motivation:** Startup orphan cleanup previously enumerated a path and later removed absolute child paths. A mount-point swap or replacement between those operations could direct cleanup to unrelated underlying files.
- **Status:** **Production cleanup hardening.**
- **Classification:** Startup cleanup; opened-root traversal; same-inode deletion.
- **Pros/cons:** Keeps cleanup relative to the opened cache directory and revalidates before each removal; unsafe/ambiguous entries are retained rather than deleted. Retained orphan files may consume space until a later successful cleanup.
- **Tests / validation:** No new test file in this commit. The prior datadir tests cover volume-change preservation and temp identity; no exact-head CI pass is claimed.
- **Follow-up:** #13 moves updater pruning to the same opened-root model; #14 makes volume-loss abort the remaining prune loop.

## Commit #13 — pin updater-cache pruning to its opened root

- **SHA:** [3dbe5e11961236bb3eecef38c22094b22c78cdc5](https://github.com/silicon-valley-mafia/TDrive/commit/3dbe5e11961236bb3eecef38c22094b22c78cdc5)
- **Message/date:** fix: pin updater pruning to its cache root [skip ci] — Deepesh J, 2026-12-01 02:55:35 UTC.
- **Files:** backend/updater/cache.go; 75 additions and 12 deletions.
- **Code changes:** Adds openValidatedCacheRoot, which validates the custom volume, opens the updater cache with os.OpenRoot, compares the opened root and path using SameFile, and validates again. Adds cacheEntries to read the directory through the opened root and removeCacheEntry to compare the enumerated DirEntry identity with Root.Lstat before Root.Remove. Both stale-version pruning and prune-except-current use the root-relative helpers.
- **Root cause / motivation:** Updater cleanup had the same removable-volume race as datadir cleanup: a valid path at the final check could be replaced by the underlying mount point before os.Remove.
- **Status:** **Updater cleanup hardening implemented.**
- **Classification:** Updater cache pruning; descriptor-relative filesystem operations.
- **Pros/cons:** Applies opened-root deletion and SameFile identity checks to both pruning modes. At this revision, removeCacheEntry returns no signal to the caller when validation fails, so the prune loop can continue examining later entries after the volume becomes unavailable; #14 changes the helper contract to stop pruning on that condition.
- **Tests / validation:** No test file changed in this commit. Existing updater validator tests are extended in #14; no passing CI result claimed.
- **Follow-up:** #14 makes volume-loss abort pruning immediately and strengthens the validator-call test.

## Commit #14 — stop updater pruning immediately when cache volume identity changes

- **SHA:** [15017a435c1d69ca1f7751253cf3394026a52552](https://github.com/silicon-valley-mafia/TDrive/commit/15017a435c1d69ca1f7751253cf3394026a52552)
- **Message/date:** fix: stop updater pruning when cache volume changes — Deepesh J, 2026-12-01 02:56:13 UTC.
- **Files:** backend/updater/cache.go; backend/updater/cache_test.go; docs/architecture/cache-storage.md; 19 additions and 14 deletions.
- **Code changes:** Changes removeCacheEntry to return a boolean stop signal. It returns true when the per-entry cache validator fails; both pruning callers stop iterating in that case. Entry stat/path mismatch still skips that individual entry without claiming the whole volume is unavailable. The test now requires the validator to be called a third time and checks that no later entry is deleted after the simulated volume loss. Documentation clarifies that partial updater files are kept when volume identity becomes invalid.
- **Root cause / motivation:** #13 could detect the volume becoming unavailable but did not stop the overall prune loop after a failed validation.
- **Status:** **Behavioral correction plus regression assertion.**
- **Classification:** Updater cleanup abort semantics; race regression.
- **Pros/cons:** Distinguishes a stale/replaced entry from loss of the selected volume and prevents later deletion attempts in the same prune pass. The boolean's meaning is implicit; a named result or sentinel could be clearer if the helper grows more outcomes.
- **Tests / validation:** Strengthens TestPruneCacheRevalidatesBeforeEachDeletion; no exact-head workflow result claimed.
- **Follow-up:** #15 fixes the missing datadir import in an upload caller before photo-backup staging changes.

## Commit #15 — add the datadir import required by upload cleanup

- **SHA:** [1586492491aa8115fe7780e7cf19719fca31513e](https://github.com/silicon-valley-mafia/TDrive/commit/1586492491aa8115fe7780e7cf19719fca31513e)
- **Message/date:** fix: import datadir for upload temp cleanup — Deepesh J, 2026-12-01 02:57:01 UTC.
- **Files:** backend/services/file/upload.go; one import added.
- **Code changes:** Adds the backend/datadir import required by the upload code changed in #9 to call datadir.RemoveCacheTemp.
- **Root cause / motivation:** The shared cleanup migration referenced datadir without importing the package in this source file.
- **Status:** **Compile/build correction.** No runtime behavior change.
- **Classification:** Go import/compilation fix.
- **Pros/cons:** Minimal correction restores the dependency declaration; it also means the preceding call-site migration was not compile-clean until this commit.
- **Tests / validation:** No tests changed; no passing workflow result attached.
- **Follow-up:** #16 applies the opened-root cleanup model to desktop photo-backup staging.

## Commit #16 — pin photo-backup staging and recursive cleanup to opened cache roots

- **SHA:** [9959e85aa2b5d1275f164c26dcdebbdaad9111d7](https://github.com/silicon-valley-mafia/TDrive/commit/9959e85aa2b5d1275f164c26dcdebbdaad9111d7)
- **Message/date:** fix: pin photo backup staging cleanup to cache root [skip ci] — Deepesh J, 2026-12-01 03:00:13 UTC.
- **Files:** internal/app/photo_backup_staging.go; internal/app/photo_backup_test.go; docs/architecture/cache-storage.md; 188 additions and 45 deletions.
- **Code changes:** Adds opened-root helpers for the TDrive cache directory and the photo-backup staging directory. It verifies the opened roots with Lstat/SameFile and validates the custom cache volume before operations. It creates the desktop photo-backup staging root and per-resource directories relative to os.Root handles, using cryptographically random names with up to ten collision attempts and private directory permissions. Staged resource files are opened relative to the pinned root. Recursive cleanup validates that the supplied path is a direct child of the owned staging root, checks directory identity, revalidates volume identity and calls Root.RemoveAll relative to the opened root; whole-root cleanup is similarly relative to the opened cache root.
- **Root cause / motivation:** Photo-backup staging still used path-based MkdirTemp/OpenFile/RemoveAll operations, leaving the same mount disappearance and path-replacement risk that #11–#14 address for other cache consumers.
- **Status:** **Production photo-backup staging/cleanup hardening.**
- **Classification:** Photo-backup scratch lifecycle; secure directory creation; recursive deletion safety.
- **Pros/cons:** Makes creation and recursive cleanup relative to opened directory roots and restricts cleanup to one resource subdirectory. It does not yet verify after writing that the staged destination pathname still refers to the output descriptor, or that the selected volume is valid after the copy finishes; #17 adds those checks.
- **Tests / validation:** Adds TestRemovePhotoBackupCacheRootPreservesDataWhenVolumeUnavailable. No check run/pass claimed.
- **Follow-up:** #17 verifies staged file identity after copying and makes missing-root cleanup idempotent; #18–#19 add cleanup lifecycle tests.

## Commit #17 — verify photo-backup staging after writes and tolerate absent cleanup roots

- **SHA:** [9c9b2297e457fe2387b664391777aa59d8e76410](https://github.com/silicon-valley-mafia/TDrive/commit/9c9b2297e457fe2387b664391777aa59d8e76410)
- **Message/date:** fix: verify photo backup staging after writes [skip ci] — Deepesh J, 2026-12-01 03:00:46 UTC.
- **Files:** internal/app/photo_backup_staging.go; 20 additions and 7 deletions.
- **Code changes:** removePhotoBackupCachePath now treats a missing staging root as an already-cleaned success. During stagePhotoBackupFile, records the output descriptor's Stat before close; after copying it validates the custom cache volume, Lstats the destination and requires a regular file with SameFile equality to the descriptor. On copy/stat/close/volume/path-identity failure it invokes cleanup and returns an error; an output path swapped during staging is not accepted as a completed snapshot.
- **Root cause / motivation:** #16 pinned the directory, but still needed a post-write check to ensure the bytes were actually left at the intended pathname on the selected volume. Missing cleanup roots should also be harmless for retries/cancellation.
- **Status:** **Production correctness/race refinement.**
- **Classification:** Post-write verification; idempotent cleanup; staged-file identity.
- **Pros/cons:** Checks both volume identity and output inode before returning the staged snapshot. Cleanup failure can still leave retained scratch data when the volume is unavailable, which is intentional fail-closed behavior.
- **Tests / validation:** No new test in this commit; #18 adds the absent-root idempotency assertion. No CI result claimed.
- **Follow-up:** #18–#19 exercise cleanup idempotency and staging-directory removal.

## Commit #18 — test idempotent photo-backup cleanup when no staging root exists

- **SHA:** [1160d0650507a63ee956e7b10d5bc8a09dba0597](https://github.com/silicon-valley-mafia/TDrive/commit/1160d0650507a63ee956e7b10d5bc8a09dba0597)
- **Message/date:** test: keep photo backup cleanup idempotent [skip ci] — Deepesh J, 2026-12-01 03:02:37 UTC.
- **Files:** internal/app/photo_backup_test.go; 14 additions.
- **Code changes:** Adds TestRemovePhotoBackupCacheCleanupIsIdempotentWithoutStagingRoot, calling both per-resource and whole-root cleanup for paths that do not exist and requiring nil error.
- **Root cause / motivation:** The #17 change deliberately treats a missing staging root as already cleaned; the new test protects that lifecycle contract.
- **Status:** **Test-only regression coverage.**
- **Classification:** Idempotency; cleanup regression test.
- **Pros/cons:** Makes repeated cancellation/recovery cleanup safe when no staging directory was ever created or it has already been removed. Does not exercise mount swaps or path replacement.
- **Tests / validation:** One Go test added; no check run/pass claimed.
- **Follow-up:** #19 strengthens the staging snapshot test to assert that cleanup actually removes its resource directory.

## Commit #19 — verify photo-backup cleanup removes the resource staging directory

- **SHA:** [6eab7698670c09e0fa3ab15e4963b386e0025350](https://github.com/silicon-valley-mafia/TDrive/commit/6eab7698670c09e0fa3ab15e4963b386e0025350)
- **Message/date:** test: verify photo backup staging cleanup — Deepesh J, 2026-12-01 03:03:33 UTC.
- **Files:** internal/app/photo_backup_test.go; 6 additions and 1 deletion.
- **Code changes:** Changes the stagePhotoBackupFile test to register cleanup with t.Cleanup, capture the resource directory, invoke the cleanup callback explicitly, and assert the directory no longer exists.
- **Root cause / motivation:** The prior test verified that staged bytes were correct but did not assert the lifecycle callback removed the staging directory.
- **Status:** **Test-only coverage improvement.**
- **Classification:** Temp lifecycle regression test.
- **Pros/cons:** Verifies the positive cleanup path as well as the missing-root idempotency path. It still tests the normal valid-volume path rather than a concurrent unmount during cleanup.
- **Tests / validation:** Extends the existing photo-backup staging test; no CI result claimed.
- **Follow-up:** #20 applies opened-root destructive operations to the thumbnail cache.

## Commit #20 — pin thumbnail-cache deletion and clear operations to opened roots

- **SHA:** [707f1d050639dfe98c31205cecce024543e31edb](https://github.com/silicon-valley-mafia/TDrive/commit/707f1d050639dfe98c31205cecce024543e31edb)
- **Message/date:** fix: pin thumbnail cache cleanup to opened roots [skip ci] — Deepesh J, 2026-12-01 03:05:29 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 255 additions and 15 deletions.
- **Code changes:** Adds openPinnedRoot to validate/open the thumbnail cache root, compare its path with the opened directory by SameFile and revalidate the volume. File removals now check the expected entry inode, re-open the pinned cache root and remove relative to it. Empty shard cleanup uses Root.Remove. Cache Clear now opens the parent directory, validates its identity and deletes the thumbnail directory with Root.RemoveAll relative to that parent rather than path-based os.RemoveAll. Startup eviction and ordinary LRU removal use the relative helpers; the removeFile hook is now test-only rather than the production default.
- **Root cause / motivation:** Thumbnail cache cleanup still relied on absolute path deletion even though the cache now supports a removable selected volume. A mount or directory replacement after validation could redirect cleanup to unrelated files.
- **Status:** **Production thumbnail-cache filesystem hardening.**
- **Classification:** LRU eviction safety; cache clear semantics; opened-root traversal; path identity.
- **Pros/cons:** Applies the same opened-root/inode-pinning discipline to file deletion, shard cleanup and full Clear. The added root replacement tests are skipped on Windows because renaming an opened cache directory/parent is not supported by those tests; Windows CI therefore cannot establish those exact race cases.
- **Tests / validation:** Adds TestCacheRemoveIfAvailablePinsRootAgainstPathReplacement and TestCacheClearPinsParentAgainstPathReplacement, both with Windows skips. No exact-head CI pass claimed.
- **Follow-up:** Continue the chronological compare inventory at #21; distinguish implementation commits from later regression tests and platform fixes.


## Commit #21 — add missing thumbnail cleanup imports

- **SHA:** [a7bbad66ed0754b2e2a46e57afcf557fd687a6cc](https://github.com/silicon-valley-mafia/TDrive/commit/a7bbad66ed0754b2e2a46e57afcf557fd687a6cc)
- **Message/date:** fix: add thumbnail cleanup imports [skip ci] — Deepesh J, 2026-12-01 03:05:53 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; two import additions.
- **Code changes:** Adds fmt to cache.go for the new error-wrapping helpers from #20 and runtime to cache_test.go for the platform-specific Windows skips in root-replacement tests.
- **Root cause/motivation:** The previous thumbnail root-pinning implementation referenced fmt and runtime without importing them.
- **Status:** **Compile correction only.** No production behavior change.
- **Classification:** Go import/build fix.
- **Pros/cons:** Minimal correction; confirms the immediately preceding production patch had unresolved imports until this commit.
- **Tests/validation:** No tests or runtime behavior changed. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #22 updates cache-storage architecture docs; #23 adds the missing LRU eviction race test.

## Commit #22 — document opened-root thumbnail cleanup

- **SHA:** [789a46f8dee0ee55b0850781c7b07a1b0d966599](https://github.com/silicon-valley-mafia/TDrive/commit/789a46f8dee0ee55b0850781c7b07a1b0d966599)
- **Message/date:** docs: record rooted thumbnail cache cleanup [skip ci] — Deepesh J, 2026-12-01 03:06:48 UTC.
- **Files:** docs/architecture/cache-storage.md; four additions and one deletion.
- **Code changes:** Expands the thumbnail cache description to state that eviction, crash-temp cleanup and Clear remove entries relative to opened directory roots after path/file identity checks, avoiding late absolute-path resolution against an underlying mount point after unmount.
- **Root cause/motivation:** Bring the architectural description in line with #20's new thumbnail removal and Clear implementation.
- **Status:** **Documentation only.**
- **Classification:** Architecture documentation; cache lifecycle.
- **Pros/cons:** Makes the intended security property explicit. It is descriptive, not verification that every destructive operation is correct or passes CI.
- **Tests/validation:** No code/test changes; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #23 adds a direct race regression for LRU eviction.

## Commit #23 — test thumbnail LRU eviction against cache-root replacement

- **SHA:** [bede60a20e511e0428647d1029ed88f3c78b57a7](https://github.com/silicon-valley-mafia/TDrive/commit/bede60a20e511e0428647d1029ed88f3c78b57a7)
- **Message/date:** test: cover rooted thumbnail LRU eviction — Deepesh J, 2026-12-01 03:07:28 UTC.
- **Files:** backend/thumbnail/cache_test.go; 48 additions.
- **Code changes/tests:** Adds TestCacheEvictionPinsRootAgainstPathReplacement. It creates a thumbnail cache entry, then injects a validator that renames the original cache directory and creates a replacement directory/file at the old path during the eviction sequence. It calls removeLocked and verifies the entry is removed from the originally opened cache root while the replacement file in the new directory remains intact. The test skips Windows because renaming the opened cache directory is not supported by this test setup.
- **Root cause/motivation:** #20 introduced descriptor-relative eviction, but a direct regression was needed to prove LRU eviction cannot delete a same-named file at a replaced cache path.
- **Status:** **Test-only adversarial coverage.** Production implementation unchanged.
- **Classification:** Thumbnail cache; LRU eviction; path-replacement race test.
- **Pros/cons:** Exercises the replacement scenario rather than only checking a normal cache hit/miss. The key race test is skipped on Windows, so Windows-specific behavior is not demonstrated by this test.
- **Tests/validation:** One Go test added; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #24 extends the opened-root approach to updater partial downloads.

## Commit #24 — pin updater partial downloads, cleanup and publication to the cache root

- **SHA:** [c718b5335d9c36b68f58ad2d8a781e90e220ed42](https://github.com/silicon-valley-mafia/TDrive/commit/c718b5335d9c36b68f58ad2d8a781e90e220ed42)
- **Message/date:** fix: pin updater partial downloads to cache root [skip ci] — Deepesh J, 2026-12-01 03:09:45 UTC.
- **Files:** backend/updater/download.go, download_test.go and docs/architecture/cache-storage.md; 154 additions and 31 deletions.
- **Code changes:** Adds openDownloadPartRooted. It opens the updater cache directory via the existing validated-root helper, uses Root.OpenFile to create the `.part` file and verifies the opened file and root-relative path identify the same regular file. The opened os.Root remains alive for the transfer. Stale partials are inspected relative to that root, checked against the same inode and removed with Root.Remove. On download failure, cleanup rechecks volume validity and file identity before deleting. Checksum mismatch no longer unlinks by absolute path. Final publication uses Root.Rename from the partial basename to the destination basename, keeping the rename within the pinned cache root.
- **Root cause/motivation:** Previous updater code still used absolute OpenFile/Remove/Rename on a cache path after validation. If a removable cache volume disappeared or its pathname was replaced during a transfer, creation, cleanup or publication could affect an unrelated path on the underlying filesystem.
- **Status:** **Production updater download hardening.**
- **Classification:** Updater partial-file lifecycle; opened-root I/O; atomic publication; mount replacement safety.
- **Pros/cons:** Keeps partial creation, replacement, error cleanup and final publication relative to one opened cache root and verifies inode identity. The compatibility openDownloadPart wrapper closes the root before returning its descriptor, so callers that need pathname-safe lifecycle must use openDownloadPartRooted; the actual download path does so.
- **Tests/validation:** Adds TestOpenDownloadPartPinsParentAgainstPathReplacement, with a Windows skip, simulating parent rename and replacement while preserving the written data in the originally opened directory. Existing updater tests cover symlinks and cache loss. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #25 fixes a missing filepath import; #26 adds an end-to-end transfer test for replacement after the download has begun.

## Commit #25 — import filepath for rooted updater downloads

- **SHA:** [798c3f8d2c4f7bb4b6af7e2d119e336f47ad5fd6](https://github.com/silicon-valley-mafia/TDrive/commit/798c3f8d2c4f7bb4b6af7e2d119e336f47ad5fd6)
- **Message/date:** fix: import filepath for rooted updater downloads [skip ci] — Deepesh J, 2026-12-01 03:11:10 UTC.
- **Files:** backend/updater/download.go; one import addition.
- **Code changes:** Adds path/filepath for the new rooted partial-download logic, which derives parent and basename from the partial path.
- **Root cause/motivation:** #24 introduced filepath references without adding the package import.
- **Status:** **Compile correction only.** No runtime behavior change.
- **Classification:** Go import/build fix.
- **Pros/cons:** Minimal compile repair; highlights that the initial #24 patch was not compile-clean at this point.
- **Tests/validation:** No test changes; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #26 tests the in-flight download unmount/replacement race.

## Commit #26 — test that updater failure preserves a replacement partial after unmount

- **SHA:** [e234da523ea615e346d0610e6bdca0e850f7398b](https://github.com/silicon-valley-mafia/TDrive/commit/e234da523ea615e346d0610e6bdca0e850f7398b)
- **Message/date:** test: preserve replacement updater partial after unmount [skip ci] — Deepesh J, 2026-12-01 03:11:52 UTC.
- **Files:** backend/updater/download_test.go; 81 additions.
- **Code changes/tests:** Adds TestDownloadFileLeavesReplacementWhenVolumeDisappearsAfterOpen. An httptest server streams a response in chunks. The progress callback renames the opened updater directory, creates a replacement directory and writes an unrelated `.part` file at the original path, then marks the selected volume unavailable. The test requires the download to fail, checks the replacement `.part` remains unchanged, and checks the first chunk exists only in the originally opened directory.
- **Root cause/motivation:** #24's unit test exercised opening a partial file under a replaced parent, but did not prove an active streaming download stops and does not remove the replacement file when the volume disappears mid-transfer.
- **Status:** **Test-only adversarial regression.**
- **Classification:** Updater download; unmount race; replacement-path preservation.
- **Pros/cons:** Tests the real download path, chunked write and error cleanup in one scenario. It skips Windows because the test requires renaming an opened update directory; it does not establish platform parity for Windows.
- **Tests/validation:** One Go test added; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #27 applies opened-root creation to the updater `updates` child directory.

## Commit #27 — pin updater cache-directory creation to its opened parent

- **SHA:** [bd149258cbcc3cc6943ce33eb7d6bd3e138b9a8d](https://github.com/silicon-valley-mafia/TDrive/commit/bd149258cbcc3cc6943ce33eb7d6bd3e138b9a8d)
- **Message/date:** fix: pin updater cache directory creation to parent — Deepesh J, 2026-12-01 03:12:45 UTC.
- **Files:** backend/updater/cache.go and cache_test.go; 51 additions and 15 deletions.
- **Code changes:** ensureCacheDirWithValidator opens the already-created cache parent with openValidatedCacheRoot, creates the `updates` child with Root.Mkdir, validates it via Root.Lstat, compares the path's Lstat with the opened-root entry using SameFile, validates the cache volume and applies permissions with Root.Chmod. It no longer creates/chmods the child through an absolute path.
- **Root cause/motivation:** The updater cache child itself could be redirected if the selected parent was replaced between validation and Mkdir/Chmod.
- **Status:** **Production cache-directory creation hardening**, with the exact test contract refined in #28.
- **Classification:** Updater cache setup; parent-directory pinning; path replacement safety.
- **Pros/cons:** Performs creation and chmod relative to an opened parent. The first regression assertion added here mistakenly expected success after the callback changed the parent pathname; #28 corrects the expected result to fail closed while the original opened parent receives the child.
- **Tests/validation:** Adds TestEnsureCacheDirWithValidatorPinsParentAgainstPathReplacement. Test change is refined in #28. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #28 fixes the test oracle; #29 applies opened-base creation to datadir.CacheDir itself.

## Commit #28 — correct the updater cache replacement test to expect failure

- **SHA:** [1626cd272948a349d087df25de1537a50ced4ea1](https://github.com/silicon-valley-mafia/TDrive/commit/1626cd272948a349d087df25de1537a50ced4ea1)
- **Message/date:** test: expect cache path replacement to fail closed [skip ci] — Deepesh J, 2026-12-01 03:13:14 UTC.
- **Files:** backend/updater/cache_test.go; two additions and two deletions.
- **Code changes:** Changes the TestEnsureCacheDirWithValidatorPinsParentAgainstPathReplacement assertion from expecting nil to expecting a non-nil error when the validator replaces the parent path during creation. It retains the assertion that the `updates` child was created under the original opened parent, not in the new directory now occupying the original pathname.
- **Root cause/motivation:** #27's implementation returns an error when the caller-visible path no longer identifies the opened parent. The test incorrectly expected the operation to report success simply because the relative Mkdir succeeded on the pinned root.
- **Status:** **Test oracle correction only.**
- **Classification:** Regression-test expectation fix; fail-closed semantics.
- **Pros/cons:** Aligns the test with the function's security contract: the operation detects parent replacement and reports failure even though its relative operation remained confined to the original directory. No product code change.
- **Tests/validation:** Updates one test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #29 uses an opened selected-base root for datadir.CacheDir child creation.

## Commit #29 — pin custom cache-directory creation to the selected base root

- **SHA:** [030528c88b5167d3dd075b3d48b8c216d17eb167](https://github.com/silicon-valley-mafia/TDrive/commit/030528c88b5167d3dd075b3d48b8c216d17eb167)
- **Message/date:** fix: pin custom cache directory creation to base — Deepesh J, 2026-12-01 03:14:19 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 88 additions and 15 deletions.
- **Code changes:** CacheDir now opens the selected custom base with os.OpenRoot, captures its Stat identity and checks that the pathname still identifies the same directory. New validateCacheBaseHandle centralizes that SameFile test. ensureCacheDirOnOpenBase performs marker validation, creates the TDrive child with Root.Mkdir, verifies the child with Root.Lstat and pathname SameFile, applies permissions with Root.Chmod and rechecks both base and volume identity. Adds TestCacheDirRejectsReplacedBaseBeforeCreatingCacheChild, which relocates the opened base, installs a replacement at the former path and verifies no TDrive child is created in the replacement.
- **Root cause/motivation:** Even after validation, CacheDir still created/chmodded its child by absolute path; a removable base could be replaced between the check and those operations.
- **Status:** **Production datadir cache creation hardening.**
- **Classification:** Cache root identity; opened-root child creation; filesystem race regression.
- **Pros/cons:** Moves the cache child creation/security operations to the selected base handle. It deliberately returns an error when the pathname changes, even if the opened original directory was operated on safely. The test simulates directory replacement on the host filesystem; platform-specific mount/unmount behavior remains a separate validation question.
- **Tests/validation:** Adds TestCacheDirRejectsReplacedBaseBeforeCreatingCacheChild. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #30 makes CreateCacheTemp create its scratch entry relative to the already-opened cache directory.

## Commit #30 — create cache temp files relative to an opened cache root

- **SHA:** [ab4471b23f594d4a6a402f97ede04fbe0902bd30](https://github.com/silicon-valley-mafia/TDrive/commit/ab4471b23f594d4a6a402f97ede04fbe0902bd30)
- **Message/date:** fix: create cache temp files relative to opened root [skip ci] — Deepesh J, 2026-12-01 03:15:14 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 104 additions and 3 deletions.
- **Code changes:** CreateCacheTemp validates the custom volume, opens the cache directory with os.OpenRoot, compares the opened directory with the pathname using SameFile, revalidates, then creates the temp entry using Root.OpenFile with O_CREATE|O_EXCL|O_RDWR and private mode 0600. It verifies the resulting descriptor and root-relative path refer to the same regular file, revalidates the selected volume and returns the descriptor. New createCacheTempOnRoot validates the pattern against path separators, splits prefix/suffix around the last `*`, generates random 128-bit hex names and tries up to 100 exclusive relative creates. Adds TestCreateCacheTempUsesOpenedCacheDirectoryAfterPathReplacement, which renames the opened cache directory, creates a replacement directory at the former path and proves the temp file appears only under the opened directory.
- **Root cause/motivation:** After #29 secured creation of the TDrive child, CreateCacheTemp still called os.CreateTemp with an absolute path, leaving scratch-file creation vulnerable to a cache-directory pathname replacement between validation and creation.
- **Status:** **Production scratch-file creation hardening with a path-replacement test.**
- **Classification:** Temp-file lifecycle; opened-root file creation; entropy/unique-name generation.
- **Pros/cons:** The temp is created by the opened directory handle, not a newly resolved absolute path; exclusive random names and 0600 mode constrain collision and privacy risks. The custom naming helper must preserve the expected semantics of all existing CreateCacheTemp patterns; it allows a path-free prefix/suffix and uses the last wildcard, so pattern compatibility should be kept covered as callers evolve. The path-replacement test skips Windows because it renames an opened directory.
- **Tests/validation:** Adds TestCreateCacheTempUsesOpenedCacheDirectoryAfterPathReplacement; Windows skip for opened-directory rename. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at commit #31; check later changes for any remaining cache-temp creation or cleanup path that still resolves absolute paths after validation.
