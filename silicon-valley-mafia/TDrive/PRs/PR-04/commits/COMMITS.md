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


## Commit #31 — change cache-directory permissions through opened handles

- **SHA:** [dc2a9d21edf4f2314c1537d9d65355dbd5e61d7a](https://github.com/silicon-valley-mafia/TDrive/commit/dc2a9d21edf4f2314c1537d9d65355dbd5e61d7a)
- **Message/date:** fix: chmod cache directories through opened handles — Deepesh J, 2026-12-01 03:16:21 UTC.
- **Files:** backend/datadir/datadir.go; backend/updater/cache.go and cache_test.go; 69 additions and 2 deletions.
- **Code changes:** In datadir.ensureCacheDirOnOpenBase, after creating/verifying the TDrive cache child, opens the child relative to the selected base root, stats the opened handle and verifies it is the same directory previously observed before calling File.Chmod(0700). The updater ensureCacheDirWithValidator follows the same pattern for its updates child: Root.Open, Stat/SameFile, handle Chmod(0700), close, then revalidate the selected volume. Adds TestEnsureCacheDirWithValidatorDoesNotChmodReplacementTarget, which swaps the updates path for a symlink to an outside directory during validation and verifies its 0755 mode remains unchanged.
- **Root cause/motivation:** #27/#29 moved child creation to opened roots, but still used Root.Chmod(name) directly after checking a path. A swapped directory/symlink target needed an opened child descriptor and SameFile verification before changing permissions.
- **Status:** **Filesystem permission hardening plus updater regression test.**
- **Classification:** Directory permission safety; opened-handle chmod; symlink substitution defense.
- **Pros/cons:** Ensures chmod applies to the same inode that was checked as a directory, rather than an entry subsequently replaced at the same name. Requires careful close/error handling for the opened descriptor; Windows and other platform permission semantics remain CI-dependent.
- **Tests/validation:** Adds a replacement-symlink chmod test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #32 documents the CreateCacheTemp API contract; #33 pins updater payload deletion to opened roots.

## Commit #32 — test the absolute temp name and safe cleanup contract

- **SHA:** [0905ae9a5f37b41d1f4dc4220d1282f4fbb80498](https://github.com/silicon-valley-mafia/TDrive/commit/0905ae9a5f37b41d1f4dc4220d1282f4fbb80498)
- **Message/date:** test: verify rooted cache temp names and cleanup [skip ci] — Deepesh J, 2026-12-01 03:17:30 UTC.
- **Files:** backend/datadir/datadir_test.go; 25 additions.
- **Code changes/tests:** Adds TestCreateCacheTempReturnsAbsoluteNameAndRemovesSafely. With a selected cache directory, it creates a temp through CreateCacheTemp, asserts os.File.Name remains an absolute path for existing callers, writes a payload, calls RemoveCacheTemp and verifies the pathname no longer exists.
- **Root cause/motivation:** #30 replaced os.CreateTemp with root-relative creation, so the externally visible `*os.File` contract needed a regression proving callers still receive a usable absolute Name while deletion follows the safer root-relative implementation.
- **Status:** **Test-only compatibility coverage.**
- **Classification:** Temp-file API contract; cleanup lifecycle regression.
- **Pros/cons:** Tests the compatibility contract relied on by callers that inspect `tmp.Name()`, alongside the new safe removal path. It exercises a valid-volume path, not a replacement race (covered by #30).
- **Tests/validation:** One Go test added; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #33 applies root-relative deletion to updater release payloads beyond the `.part` file.

## Commit #33 — remove updater payloads through validated cache roots

- **SHA:** [ee1970a4039cc2827fb54246ea5432a2d58a0feb](https://github.com/silicon-valley-mafia/TDrive/commit/ee1970a4039cc2827fb54246ea5432a2d58a0feb)
- **Message/date:** fix: remove updater payloads through pinned cache roots [skip ci] — Deepesh J, 2026-12-01 03:18:29 UTC.
- **Files:** backend/updater/cache.go and cache_test.go; backend/updater/service.go; docs/architecture/cache-storage.md; 100 additions and 13 deletions.
- **Code changes:** Adds removeCacheFileWithValidator(dir, name, validate): rejects empty/dot/path-containing names, opens a validated cache root, checks the selected entry is a regular file, confirms the absolute path still identifies the same inode, revalidates volume identity, rechecks the root-relative entry and removes it via Root.Remove. Migrates updater release-resolution cleanup, transition to up-to-date, failed verification/checksum cleanup and post-install payload deletion away from os.Remove(payload). Adds TestRemoveCacheFileWithValidatorPinsRootAgainstPathReplacement, simulating the updater directory being renamed and replaced while a same-name unrelated payload is written at the original path; the helper removes only from the originally opened root. Architecture docs add cached-payload deletion to the root-relative cleanup contract.
- **Root cause/motivation:** #24 hardened `.part` lifecycle and final publication, but completed updater payloads were still deleted by absolute path in service.go after validation.
- **Status:** **Updater payload deletion hardening and adversarial test.**
- **Classification:** Updater cache cleanup; root-relative deletion; service integration.
- **Pros/cons:** Brings payload deletion into the same cache-root identity model as partial downloads and pruning. Helper accepts a basename only and requires a regular file; callers intentionally ignore some cleanup errors, so stale payloads may remain for later pruning.
- **Tests/validation:** Adds a path-replacement test, skipped on Windows due opened-directory rename constraints. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #34 tightens the cache-temp deletion API to reject files outside the configured cache directory and pins volume validation to the opened base.

## Commit #34 — constrain cache-temp cleanup to the configured cache root

- **SHA:** [8b84b9f749890740550cec8dd70e83ea8721a10a](https://github.com/silicon-valley-mafia/TDrive/commit/8b84b9f749890740550cec8dd70e83ea8721a10a)
- **Message/date:** fix: constrain cache temp cleanup and validation [skip ci] — Deepesh J, 2026-12-01 03:20:42 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 87 additions and 1 deletion.
- **Code changes:** ValidateCacheVolume now opens the selected custom base as an os.Root, captures its FileInfo and delegates to validateCacheVolumeOnOpenBase, which checks the pathname still refers to the opened base before and after marker/root validation. RemoveCacheTemp now resolves CacheDir and requires the temp file's path to be a direct child of that configured cache directory (not an arbitrary file elsewhere or nested path) before opening the parent root and attempting safe removal. Adds tests for validation through a replaced base even if the replacement copies the same marker, and for refusing to delete a temp file created outside the configured cache directory.
- **Root cause/motivation:** A valid volume marker by itself is insufficient if a different directory is swapped into the selected base path and given a copied marker; likewise, a generic `*os.File` passed to RemoveCacheTemp must not authorize deletion outside TDrive's configured scratch root.
- **Status:** **API scope and base-identity hardening.**
- **Classification:** Cache-volume validation; cleanup path confinement; same-file base identity.
- **Pros/cons:** Closes two important gaps: validates the opened base itself, not just marker contents, and confines cleanup to one direct cache child. This makes RemoveCacheTemp unsuitable for callers whose scratch file is nested or intentionally source-local; the caller migration should keep using the helper only for its documented cache-temp files.
- **Tests/validation:** Adds TestValidateCacheVolumeRejectsReplacedBaseHandle and TestRemoveCacheTempRejectsFilesOutsideConfiguredCacheDirectory. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #35 ports thumbnail writes and directory creation onto opened roots; #40 later strengthens cleanup-parent validation against symlinks.

## Commit #35 — pin thumbnail cache creation, writes and metadata updates to opened roots

- **SHA:** [e0628d4126d4396daf6b8189eb4a78825bf30bfd](https://github.com/silicon-valley-mafia/TDrive/commit/e0628d4126d4396daf6b8189eb4a78825bf30bfd)
- **Message/date:** fix: pin thumbnail cache writes to opened roots — Deepesh J, 2026-12-01 03:23:24 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 385 additions and 71 deletions.
- **Code changes:** Refactors cache-root acquisition into openCacheRoot(create). It opens the cache parent, validates that parent with SameFile, optionally creates the thumbnail child relative to that parent, Lstats and opens the child relative to the parent, and verifies the child descriptor and path identify the same directory. Adds root-relative helpers for relative-path confinement, shard checks, directory/file chmod, random temp creation, cleanup, timestamp changes and cache-file publication. ensureEntryDirectory now creates each shard with Root.Mkdir and rejects symlink/non-directory components. Put opens the shard root, verifies identity, creates a private random temp with Root.OpenFile, writes and Syncs it, checks its inode before rename, atomically renames it within the opened shard, checks the published entry identity, applies mode/time via descriptor-relative helpers, then updates the LRU/byte accounting under the mutex. Get/Has timestamp refreshes use root-relative Chtimes. Directory mode repair now routes through opened directory handles rather than absolute os.Chmod. It also replaces the previous best-effort absolute-path startup directory chmod logic with rooted chmod helpers.
- **Root cause/motivation:** #20 pinned destructive thumbnail operations, but shard creation, temp creation, rename/publication, chmod and timestamp updates still resolved paths outside an opened root. A replaced cache parent or shard path could redirect cache writes/metadata changes.
- **Status:** **Large production thumbnail-cache write-path hardening.** #36–#40 refine compile details, tests, concurrent same-key writes, best-effort chmod and symlinked parent checks.
- **Classification:** Thumbnail cache create/write/rename; LRU and budget accounting; descriptor-relative filesystem security.
- **Pros/cons:** Extends the opened-root model to the full thumbnail write lifecycle and keeps temporary bytes reserved in the LRU budget while being written. It adds substantial helper complexity. At this revision, the post-rename SameFile comparison can reject a valid concurrent same-key Put if another writer replaces the just-published entry before the first writer checks it; #38 relaxes this to allow another regular thumbnail to have won the same-name race. Several metadata operations are best-effort by design.
- **Tests/validation:** Adds TestCacheOpenRootPinsDirectoryAgainstPathReplacement. The test renames the opened cache directory, creates a replacement at the old path, then writes through the opened root and asserts the replacement gets no file. Windows skip for directory rename. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #36 removes an unused local path result; #37 adds a Put-level replaced-parent test; #38 handles concurrent same-key writers; #39 restores best-effort chmod behavior.

## Commit #36 — drop an unused thumbnail-cache path variable

- **SHA:** [9c2b715a3a8810150fd5360f34029873523d2433](https://github.com/silicon-valley-mafia/TDrive/commit/9c2b715a3a8810150fd5360f34029873523d2433)
- **Message/date:** fix: drop unused thumbnail cache path [skip ci] — Deepesh J, 2026-12-01 03:24:08 UTC.
- **Files:** backend/thumbnail/cache.go; one addition and one deletion.
- **Code changes:** In GetLimited, changes the second result from openEntryFile(name) to `_` because the path string is no longer used; the descriptor is the object actually read.
- **Root cause/motivation:** The rooted cache refactor made the returned absolute path unnecessary in this call site.
- **Status:** **Dead-variable cleanup only.** No runtime behavior change.
- **Classification:** Go cleanup; unused return value.
- **Pros/cons:** Removes a misleading unused path binding. No downside beyond a one-line diff.
- **Tests/validation:** No test change; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #37 adds the Put-specific cache-parent replacement test.

## Commit #37 — test thumbnail Put after cache-parent replacement

- **SHA:** [66c9b65541ff242b412d5bcd1f114563b0917c6b](https://github.com/silicon-valley-mafia/TDrive/commit/66c9b65541ff242b412d5bcd1f114563b0917c6b)
- **Message/date:** test: cover thumbnail writes after cache path replacement [skip ci] — Deepesh J, 2026-12-01 03:25:14 UTC.
- **Files:** backend/thumbnail/cache_test.go and docs/architecture/cache-storage.md; 39 additions.
- **Code changes/tests:** Adds TestCachePutRejectsReplacedParentBeforeWriting. During cache validation, the test renames the TDrive cache parent and replaces the original path with a new directory. Put must return an error, the replacement must not receive the expected hash shard, and the original opened parent must contain the thumbnail cache root. Docs now state that shard directories and entries are created, renamed, secured and timestamped through opened roots.
- **Root cause/motivation:** #35's open-root primitive was directly tested, but the high-level Put path also needed a regression showing it does not write under a replacement parent.
- **Status:** **Adversarial test and documentation update.**
- **Classification:** Thumbnail write path; parent replacement; regression.
- **Pros/cons:** Exercises the public cache write path rather than an isolated helper. The test skips Windows due opened-parent rename support and initially asserted only that a shard was absent; #38 strengthens that oracle to verify the replacement cache root itself was not created.
- **Tests/validation:** Adds one Go test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #38 relaxes the post-rename identity check for legitimate concurrent same-key writes and adjusts the replacement-path test.

## Commit #38 — preserve concurrent thumbnail writes to the same key

- **SHA:** [c16a03793d4a49b63360f49525c8c5b93baf70a2](https://github.com/silicon-valley-mafia/TDrive/commit/c16a03793d4a49b63360f49525c8c5b93baf70a2)
- **Message/date:** fix: preserve concurrent thumbnail cache writes [skip ci] — Deepesh J, 2026-12-01 03:26:17 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; four additions and four deletions.
- **Code changes:** After Put atomically renames its temp file to the key-derived filename, it no longer requires that the new name still identify that particular caller's temp inode; it requires only that the published entry is a regular file. This handles a concurrent Put for the same key replacing the entry between rename and Lstat. The test for #37 is also tightened to assert the replacement thumbnail directory itself does not exist.
- **Root cause/motivation:** Two concurrent writes to the same thumbnail key each use a private temp. One can atomically replace the other's publication before that first caller performs its post-rename check. Strict SameFile with the first temp descriptor incorrectly reports a failure even though the key now has a valid regular thumbnail.
- **Status:** **Concurrency behavior correction.**
- **Classification:** Thumbnail cache concurrency; same-key atomic publication.
- **Pros/cons:** Allows concurrent Put calls for the same key to complete when a regular file is present at the key path, while budget accounting later stats the file actually on disk. The post-rename check is weaker than SameFile and could accept another regular file substituted by a same-user process within the opened cache directory; the security boundary is path confinement/regular-file checking, not proof that this particular writer won.
- **Tests/validation:** Adjusts the replacement-parent test assertion; no new dedicated concurrent-writer test in this commit. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #39 restores prior best-effort behavior for permission repair on platforms that do not permit chmod through opened directory handles.

## Commit #39 — keep thumbnail directory permission repair best-effort

- **SHA:** [6ddf88202d4bd2f624d40fc246a934dbec29b858](https://github.com/silicon-valley-mafia/TDrive/commit/6ddf88202d4bd2f624d40fc246a934dbec29b858)
- **Message/date:** fix: preserve best-effort thumbnail directory permissions — Deepesh J, 2026-12-01 03:26:59 UTC.
- **Files:** backend/thumbnail/cache.go; 5 additions and 9 deletions.
- **Code changes:** Changes the three directory chmod operations in Put (cache root, parent shard and entry shard) from fatal-return handling to ignored errors. The new comments explain that this retains the previous best-effort permission behavior on platforms that do not permit changing a directory mode through an open handle.
- **Root cause/motivation:** #35 had turned directory mode repair into a hard prerequisite; opened-handle chmod may fail on some platforms even when cache writes remain safe and usable.
- **Status:** **Cross-platform behavior compatibility adjustment.**
- **Classification:** Thumbnail cache permissions; platform compatibility; best-effort metadata.
- **Pros/cons:** Avoids making optional permission repair block thumbnail writes, matching the prior cache semantics. A permission-tightening failure is now silently ignored, so the code cannot guarantee 0700 on every platform/filesystem; cache contents still depend on directory creation mode and filesystem behavior.
- **Tests/validation:** No new test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #40 strengthens symlink-parent rejection in cleanup and removes an explicit temp-file Sync call.

## Commit #40 — reject symlinked shard parents during thumbnail cleanup

- **SHA:** [566b93e0eed2f0fac38633070ceadf5a6042216d](https://github.com/silicon-valley-mafia/TDrive/commit/566b93e0eed2f0fac38633070ceadf5a6042216d)
- **Message/date:** fix: reject symlinked thumbnail cleanup parents [skip ci] — Deepesh J, 2026-12-01 03:28:14 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 60 additions and 20 deletions.
- **Code changes:** removeRelativeFile now opens the pinned cache root first and uses checkEntryParentOnRoot to walk every parent shard component through Root.Lstat, rejecting a symlink or non-directory before any removal. It then checks the file's inode relative to that same root, revalidates and calls Root.Remove. removeEmptyDirectory and touchFileOnRoot likewise validate parent components through the opened root before changing or removing a path. Adds TestCacheRemovalRejectsSymlinkedShardParent, which creates an outside directory/file, symlinks a shard parent to it and proves cleanup rejects the path without removing the outside file. The commit also removes tmp.Sync() from Put before close/rename.
- **Root cause/motivation:** Although #35 pinned the cache root, an intermediate shard path could itself be a symlink and redirect relative traversal outside the intended cache subtree. All parent components must be checked within the opened root, not only the final entry. The sync removal is an additional change not called out by the commit subject.
- **Status:** **Production path-validation hardening plus an adverse symlink test.**
- **Classification:** Symlink traversal defense; thumbnail cleanup; cache write durability/performance.
- **Pros/cons:** Makes cleanup and timestamp paths reject symlinked shard parents. The new test is skipped on Windows and also skips if symlink creation is unavailable. Removing tmp.Sync reduces write durability across sudden power loss/crash; since this is a disposable thumbnail cache, that may be an acceptable performance trade-off, but it is a behavioral change that should be intentional/documented rather than hidden in a symlink-hardening commit.
- **Tests/validation:** Adds TestCacheRemovalRejectsSymlinkedShardParent; exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue with #41; audit other thumbnail operations for parent-component checks and determine whether the dropped Sync is an approved cache durability trade-off.


## Commit #41 — validate thumbnail shard parents before chmod/access

- **SHA:** [04427ecaa02c537cb912af17f77187240000cfb0](https://github.com/silicon-valley-mafia/TDrive/commit/04427ecaa02c537cb912af17f77187240000cfb0)
- **Message/date:** fix: validate thumbnail shard parents before access [skip ci] — Deepesh J, 2026-12-01 03:29:18 UTC.
- **Files:** backend/thumbnail/cache.go; 15 additions.
- **Code changes:** Adds checkEntryParentOnRoot to chmodDirectory before operating on any non-root path. Put also runs this helper on the target relative shard and on its parent directory before inspecting or chmodding those paths through the opened root.
- **Root cause/motivation:** #40 constrained deletion and timestamp updates to verified path components, but chmodDirectory/Put still accepted relative shard names that had not been fully checked for symlinked intermediate parents.
- **Status:** **Additional thumbnail path-validation hardening.**
- **Classification:** Symlink traversal defense; directory permission updates; thumbnail shard setup.
- **Pros/cons:** Makes the opened-root parent walk a prerequisite for directory mode changes and Put's entry-root setup. Adds repeated path validation, which is deliberate defense-in-depth but increases filesystem calls.
- **Tests/validation:** No new test file in this commit; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #42 applies the opened-root descriptor model to upload sources stored in TDrive's cache.

## Commit #42 — open cache-owned upload sources through a pinned cache root

- **SHA:** [c62ff5c9ab3e96946c147a3f13023fd1f732a70e](https://github.com/silicon-valley-mafia/TDrive/commit/c62ff5c9ab3e96946c147a3f13023fd1f732a70e)
- **Message/date:** fix: pin uploads to opened cache source files [skip ci] — Deepesh J, 2026-12-01 03:32:06 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/upload_single.go, upload_backup.go and new service_cache_location_test.go; docs/architecture/cache-storage.md; 275 additions and 2 deletions.
- **Code changes:** Adds datadir.OpenCacheFile(path). It resolves the configured TDrive cache directory, determines whether the supplied path is under that root (also attempting resolved-symlink comparison when the lexical path lies outside), obtains CacheDir, opens it with os.OpenRoot, verifies the root identity, validates the selected volume, walks each parent component with Root.Lstat (rejecting symlinks/non-directories), requires the final entry to be a regular file, opens via Root.Open, checks descriptor/path SameFile identity and revalidates the volume. ErrPathOutsideCache identifies an ordinary external source. Adds openUploadSource in the file service: cache-owned paths use OpenCacheFile; outside paths fall back to os.Open. uploadSingle and encrypted backup size preparation use that helper.
- **Root cause/motivation:** Photo-backup and other cache-owned staged sources could be unmounted/replaced after the uploader opened them by absolute path. A later open could read an unrelated replacement file at the old pathname.
- **Status:** **Production source-open hardening and tests added.** #45 adds ownership metadata so the resumable path cannot discard the pinned descriptor.
- **Classification:** Upload source identity; cross-package cache API; filesystem descriptor pinning; external-source compatibility.
- **Pros/cons:** Opens bytes from the selected cache volume and retains the descriptor across path replacement; keeps ordinary external files working through the old open path. The ownership detector must handle lexical/canonical path aliases correctly; #49 fixes the macOS /var versus /private/var spelling case. A cache symlink to an external file is rejected rather than treated as a legitimate external source.
- **Tests/validation:** Adds cache-file descriptor replacement and external-path fallback tests, plus service-level upload-source tests for pinned cache files and ordinary external files. These path replacement tests skip Windows. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #43 cleans imports; #45 carries the cache-owned classification through upload selection so resumable upload cannot reopen by path.

## Commit #43 — format cache-source imports and remove an unused import

- **SHA:** [ff42bb0abedac13fb1209e43254e9f758aadcdb2](https://github.com/silicon-valley-mafia/TDrive/commit/ff42bb0abedac13fb1209e43254e9f758aadcdb2)
- **Message/date:** fix: format cache source imports and remove unused os — Deepesh J, 2026-12-01 03:32:55 UTC.
- **Files:** backend/datadir/datadir.go and backend/services/file/upload_backup.go; one import reorder and one import deletion.
- **Code changes:** Reorders datadir's errors import into gofmt's standard order and removes the now-unused os import from upload_backup.go after the source stat path moved to openUploadSource.
- **Root cause/motivation:** Import cleanup after #42 introduced the new cache-owned upload source helper.
- **Status:** **Formatting/unused-import cleanup only.** No behavior change.
- **Classification:** Go style and build hygiene.
- **Pros/cons:** Removes an obsolete dependency and keeps import groups formatted. No functional downside.
- **Tests/validation:** No test change; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #44 fixes the missing io import in the new datadir tests.

## Commit #44 — add the missing io import to cache-file tests

- **SHA:** [fed50e885128bc077f6011de29ab8fe3757beeda](https://github.com/silicon-valley-mafia/TDrive/commit/fed50e885128bc077f6011de29ab8fe3757beeda)
- **Message/date:** fix: import io in cache file tests — Deepesh J, 2026-12-01 03:35:15 UTC.
- **Files:** backend/datadir/datadir_test.go; one import addition.
- **Code changes:** Adds io to the test file's imports for the new io.ReadAll assertions introduced with OpenCacheFile.
- **Root cause/motivation:** The #42 test code referenced io.ReadAll but did not import io.
- **Status:** **Test compile correction only.**
- **Classification:** Go test import/build fix.
- **Pros/cons:** Minimal compile fix; no runtime change.
- **Tests/validation:** No new test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #45 carries source ownership through the uploader and disables path-reopening resumable mode for cache-owned sources.

## Commit #45 — keep cache-owned uploads on pinned descriptors

- **SHA:** [eba7ec4354821c725b9e1bce81c0b7393da4b489](https://github.com/silicon-valley-mafia/TDrive/commit/eba7ec4354821c725b9e1bce81c0b7393da4b489)
- **Message/date:** fix: keep cache-owned uploads on pinned descriptors [skip ci] — Deepesh J, 2026-12-01 03:36:56 UTC.
- **Files:** backend/services/file/upload_single.go, upload_backup.go and service_cache_location_test.go; 20 additions and 8 deletions.
- **Code changes:** Changes openUploadSource to return `(file, cacheOwned, error)`. External files are still opened by os.Open and return cacheOwned=false; successful datadir.OpenCacheFile returns cacheOwned=true. Adds resumableUploadEligible(requested, cacheOwnedSource), and uploadSingleWithObserver now disables resumable mode for cache-owned sources because the resumable path reopens its input by pathname. The ordinary streaming multipart path continues using the already-open descriptor. Encrypted backup's size probe ignores the ownership bool because it only stats/closes its descriptor.
- **Root cause/motivation:** Pinning the initial open is insufficient if the selected resumable uploader later reopens by the original path. A cache unmount/path swap between those opens could change the bytes being uploaded.
- **Status:** **Production upload ownership fix; eligibility tests follow in #46.**
- **Classification:** Upload source lifetime; resumable-vs-streaming path selection.
- **Pros/cons:** Ensures cache-owned bytes remain bound to the initial descriptor throughout the upload and preserves resumability for external sources. Cache-owned sources lose resumable retry behavior and instead use the ordinary multipart stream, which can affect performance/restart semantics for large staged files.
- **Tests/validation:** Updates cache-owned/external tests to assert the boolean. No dedicated eligibility test yet; #46 adds it. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #46 isolates the resumable eligibility rule in a named helper and tests both source classes.

## Commit #46 — test resumable-upload eligibility for cache-owned sources

- **SHA:** [c12909e4d570e7102bd3f0e93d5dd0e3c243716a](https://github.com/silicon-valley-mafia/TDrive/commit/c12909e4d570e7102bd3f0e93d5dd0e3c243716a)
- **Message/date:** test: keep cache-owned uploads off resumable reopen path [skip ci] — Deepesh J, 2026-12-01 03:37:43 UTC.
- **Files:** backend/services/file/upload_single.go and service_cache_location_test.go; 19 additions and 1 deletion.
- **Code changes:** Extracts resumableUploadEligible(requested, cacheOwnedSource) to a named helper returning requested && !cacheOwnedSource. Adds TestResumableUploadEligibilityRejectsCacheOwnedSources verifying external sources retain resumable behavior, cache-owned sources do not, and a non-resumable caller stays non-resumable.
- **Root cause/motivation:** Make the descriptor-vs-path upload decision independently testable rather than leaving it as an inline boolean expression at the call site.
- **Status:** **Test and small helper refactor.**
- **Classification:** Upload-mode selection; unit test.
- **Pros/cons:** Gives an explicit regression for the crucial no-reopen rule. The test isolates the boolean and does not exercise the entire upload pipeline or a live path replacement during a resumable attempt.
- **Tests/validation:** Adds TestResumableUploadEligibilityRejectsCacheOwnedSources; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #47 verifies how symlink aliases are classified as cache-owned versus external.

## Commit #47 — test cache upload symlink ownership classification

- **SHA:** [c5d9e28367d66161ccf7f4e744bc94573aeb05ac](https://github.com/silicon-valley-mafia/TDrive/commit/c5d9e28367d66161ccf7f4e744bc94573aeb05ac)
- **Message/date:** test: verify cache upload symlink classification [skip ci] — Deepesh J, 2026-12-01 03:39:44 UTC.
- **Files:** backend/services/file/service_cache_location_test.go; 78 additions.
- **Code changes/tests:** Adds TestOpenUploadSourceTreatsExternalSymlinkToCacheAsCacheOwned and TestOpenUploadSourceRejectsCacheSymlinkToOutside. A symlink outside the cache pointing into a cache-owned photo-backup staged file must be resolved/classified as cache-owned and return a pinned descriptor. Conversely a symlink entry under the cache that points outside must be rejected, not followed as a normal external upload path. Both tests skip Windows or skip if symlinks cannot be created.
- **Root cause/motivation:** openUploadSource selects between strict cache-root open and ordinary os.Open based on path ownership; symlink aliases must not bypass that ownership check or turn an untrusted cache entry into an external path.
- **Status:** **Test-only symlink classification coverage.**
- **Classification:** Upload source ownership; symlink boundary; regression tests.
- **Pros/cons:** Covers both directions of the symlink alias policy. Tests are platform-dependent and may skip in environments without symlink privileges.
- **Tests/validation:** Adds two Go tests; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #48 moves updater verification of cached release payloads to opened cache roots as well.

## Commit #48 — verify updater payloads through pinned cache roots

- **SHA:** [652aab63a0d1e2dc9943412a3eb4927b7a809e78](https://github.com/silicon-valley-mafia/TDrive/commit/652aab63a0d1e2dc9943412a3eb4927b7a809e78)
- **Message/date:** fix: verify updater payloads through pinned cache roots — Deepesh J, 2026-12-01 03:43:09 UTC.
- **Files:** backend/updater/download.go and download_test.go; backend/updater/service.go; 84 additions and 12 deletions.
- **Code changes:** Adds verifyFileWithValidator(dir, name, size, hash, validate). It rejects non-basename names, opens a validated cache root, requires a regular entry, opens it relative to the root and verifies the path/descriptor identities. It checks the selected volume after opening and again after streaming the file through the hasher, then re-Lstats the name and confirms it still identifies the opened file. Cached-release reuse, first Install verification and the final pre-installer verification call this helper with the service's cache validator. Test TestVerifyFileWithValidatorReadsOpenedRootAfterPathReplacement relocates the opened updater directory during validation, creates a replacement file at the old path, and ensures the pinned original payload still verifies.
- **Root cause/motivation:** Updater partial creation, publication and cleanup had been pinned, but reuse/install verification still used os.Lstat/os.Open on the absolute payload path. A path swap could make the updater verify different bytes than the cached payload that was previously resolved.
- **Status:** **Production verification hardening with service integration.**
- **Classification:** Updater payload integrity; descriptor-pinned verification; pre-install validation.
- **Pros/cons:** Binds hash/size verification to one opened file under the selected root and checks volume identity during the read. The public path-based verifyFile wrapper remains for callers/tests without a custom cache validator; the service paths now use the root-aware version. Exact live platform behavior still depends on the validator implementation and CI.
- **Tests/validation:** Adds TestVerifyFileWithValidatorReadsOpenedRootAfterPathReplacement, skipped on Windows due the opened-directory rename requirement. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #49 canonicalizes the cache root to support symlink aliases such as macOS /var and /private/var.

## Commit #49 — canonicalize cache root when classifying symlinked source paths

- **SHA:** [a7ace013e15e6aaf0dfc2a5393e721b0438e474d](https://github.com/silicon-valley-mafia/TDrive/commit/a7ace013e15e6aaf0dfc2a5393e721b0438e474d)
- **Message/date:** fix: canonicalize cache root for symlinked sources — Deepesh J, 2026-12-01 04:39:28 UTC.
- **Files:** backend/datadir/datadir.go; 11 additions.
- **Code changes:** OpenCacheFile now calls filepath.EvalSymlinks on both the computed cache directory and the active CacheDir result before comparing roots and resolving a symlinked source path. The comment specifically cites macOS temporary/cache paths addressed through /var that resolve to /private/var.
- **Root cause/motivation:** Lexically different but filesystem-equivalent paths could cause a source symlink into the cache to be classified as outside the cache, or cause the active root comparison to fail on macOS aliases.
- **Status:** **Path canonicalization compatibility fix.**
- **Classification:** Cross-platform path identity; symlink ownership detection.
- **Pros/cons:** Normalizes filesystem aliases before the ownership decision and active-cache consistency check. EvalSymlinks requires the cache root to exist and be resolvable; failures are returned rather than treated as ordinary external sources.
- **Tests/validation:** No test file changed in this commit; #47 supplies symlink ownership cases but this exact macOS alias is not added here. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #50 extends safe cleanup to temporary files staged outside the configured cache directory.

## Commit #50 — safely clean both cache-owned and source-local upload staging files

- **SHA:** [13c83160ef5803e1f721c1b57af11675cecfb9a9](https://github.com/silicon-valley-mafia/TDrive/commit/13c83160ef5803e1f721c1b57af11675cecfb9a9)
- **Message/date:** fix: clean source-local upload staging safely — Deepesh J, 2026-12-01 04:42:06 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/service.go; 149 additions and 24 deletions.
- **Code changes:** Generalizes cleanup into RemoveTempFile and an internal removeTempFile(file, cacheOnly). RemoveCacheTemp remains a cache-only wrapper requiring the file to be a direct child of TDrive's cache directory. RemoveTempFile supports either cache-owned files or source-local fallback staging: it captures the descriptor identity, closes it, resolves an absolute path, classifies cache ownership lexically or through EvalSymlinks, opens the parent directory with os.OpenRoot, checks parent SameFile and file SameFile, validates the custom cache volume only for cache-owned files, then removes relative to the pinned parent. Adds relativeToCacheDir/relativePath helpers. File-service discardStagedTemp changes to RemoveTempFile so temporary staging created in a source-local fallback directory can be cleaned even when the selected cache volume is unavailable.
- **Root cause/motivation:** #34 correctly restricted RemoveCacheTemp to a file directly under the configured cache directory, but the file service can fall back to source-local temp storage. Calling the cache-only cleanup helper on that external fallback would leave the scratch file behind; cleanup should still be safe without depending on the unavailable cache volume.
- **Status:** **Production API/lifecycle correction and cleanup tests.**
- **Classification:** Temporary-file ownership; source-local fallback; descriptor-relative deletion; mount-safety.
- **Pros/cons:** Separates strict cache temp cleanup from general owned temp cleanup while retaining SameFile checks and parent-root pinning. Cache-owned files still require volume validation; external fallback files can be removed when the cache is unavailable. Ownership is based on canonical path containment, so its symlink/alias logic must stay consistent with OpenCacheFile.
- **Tests/validation:** Adds TestRemoveTempFileRemovesExternalFallbackWhenCacheVolumeIsUnavailable and TestRemoveTempFilePreservesCacheTempWhenVolumeIdentityChanges. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #51; inspect whether source-local temp ownership and cleanup semantics are consistently applied to all fallback staging callers.


## Commit #51 — route upload ciphertext and multipart cleanup through source-aware staging cleanup

- **SHA:** [ffb9c151abed89b0de2880759d1d7f98a70e2449](https://github.com/silicon-valley-mafia/TDrive/commit/ffb9c151abed89b0de2880759d1d7f98a70e2449)
- **Message/date:** fix: clean source-local upload staging safely — Deepesh J, 2026-12-01 04:43:44 UTC.
- **Files:** backend/services/file/upload.go and docs/architecture/cache-storage.md; 18 additions and 12 deletions.
- **Code changes:** Replaces direct calls to datadir.RemoveCacheTemp for encrypted-upload ciphertext and multipart part staging with the file service's discardStagedTemp wrapper (which now delegates to RemoveTempFile). Removes the direct datadir import from upload.go. Architecture docs distinguish cache-owned scratch cleaned through RemoveCacheTemp from desktop source-local staging cleaned through RemoveTempFile, with the latter validating the custom cache volume only when the source path resolves inside TDrive's cache.
- **Root cause/motivation:** #50 broadened safe cleanup to source-local fallback files, but these upload call sites still used the cache-only helper and could leave staged ciphertext/parts behind when the temp was created beside the source.
- **Status:** **Caller migration and architecture correction.**
- **Classification:** Upload staging lifecycle; cache/source-local cleanup routing.
- **Pros/cons:** Aligns cleanup with the actual temp-file origin and keeps external fallback cleanup independent of a missing cache volume. Callers continue to ignore many deferred cleanup errors, so an unsafe-to-remove file can remain for manual or later cleanup.
- **Tests/validation:** No new test in this commit; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #52 makes discardStagedTemp return the underlying cleanup error instead of swallowing it.

## Commit #52 — return staged-temp cleanup errors to callers/tests

- **SHA:** [e0ea93ee3a7294c6270649fa21d61430f92bcc1b](https://github.com/silicon-valley-mafia/TDrive/commit/e0ea93ee3a7294c6270649fa21d61430f92bcc1b)
- **Message/date:** fix: return staged-file cleanup errors — Deepesh J, 2026-12-01 04:44:38 UTC.
- **Files:** backend/services/file/service.go and service_cache_location_test.go; 8 additions and 4 deletions.
- **Code changes:** Changes discardStagedTemp from a void helper that discarded RemoveTempFile's error into an error-returning wrapper. Updates the changed-volume test to require an error and the valid-volume test to require nil.
- **Root cause/motivation:** The cleanup wrapper hid whether a scratch file was safely removed or intentionally left in place because the volume/path identity check failed.
- **Status:** **Error-propagation and test assertion improvement.** Existing deferred callers may still explicitly ignore the returned error.
- **Classification:** Cleanup API contract; error visibility; regression tests.
- **Pros/cons:** Tests and any caller that chooses to inspect the result can distinguish safe deletion from fail-closed retention. It does not automatically make every deferred cleanup failure visible to the user or logs.
- **Tests/validation:** Strengthens TestDiscardStagedTempLeavesFileWhenCustomCacheVolumeChanges and TestDiscardStagedTempRemovesFileWhenCacheIsValid. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #53 tightens cache-symlink classification so a symlink inside the cache cannot escape to an external source.

## Commit #53 — reject cache-owned source paths whose symlink resolves outside the cache

- **SHA:** [7a744696234a9722b949dd6f288d434455c92caa](https://github.com/silicon-valley-mafia/TDrive/commit/7a744696234a9722b949dd6f288d434455c92caa)
- **Message/date:** fix: reject cache symlinks escaping the selected root — Deepesh J, 2026-12-01 04:45:42 UTC.
- **Files:** backend/datadir/datadir.go; 17 additions and 11 deletions.
- **Code changes:** OpenCacheFile now records the spelled cache-root path and whether the supplied absolute path is lexically beneath it. It resolves the source path through EvalSymlinks and computes whether the resolved target remains inside the canonical cache root. If the original path was lexically inside the cache but resolves outside, it returns an explicit error instead of ErrPathOutsideCache. A symlink outside that points into the cache can still be treated as cache-owned after its target resolves inside.
- **Root cause/motivation:** The earlier ownership classifier used resolved containment to support external symlinks into the cache, but could misclassify an in-cache symlink to an external file as an ordinary outside source, allowing openUploadSource to fall back to unrestricted os.Open.
- **Status:** **Symlink escape classification fix.**
- **Classification:** Cache ownership; symlink boundary; upload-source policy.
- **Pros/cons:** Separates an external alias into the cache (acceptable cache-owned source) from a symlink stored under the cache that escapes outside (rejected). A path that cannot be resolved while lexically inside the cache fails rather than falling back. The next commit changes evaluation order so truly external paths do not depend on the cache root existing.
- **Tests/validation:** No test change in this commit; #47 already covers both symlink directions. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #54 fixes path classification order when the cache root has not been created.

## Commit #54 — classify external upload paths before resolving the cache root

- **SHA:** [a7fa6825327b09a6c83ee53f44e0b9e6cb4e4923](https://github.com/silicon-valley-mafia/TDrive/commit/a7fa6825327b09a6c83ee53f44e0b9e6cb4e4923)
- **Message/date:** fix: classify outside cache paths before resolving root — Deepesh J, 2026-12-01 04:46:44 UTC.
- **Files:** backend/datadir/datadir.go; 11 additions and 12 deletions.
- **Code changes:** OpenCacheFile first computes lexical containment against the configured cache directory spelling, then resolves the supplied source path. Only after the source exists and resolves does it canonicalize the cache root and compare resolved containment. If the requested path is external and the cache root has not been created, it returns ErrPathOutsideCache rather than failing to resolve the cache root. If the input was lexically inside the cache but the cache root/source cannot be resolved, it returns the real error instead of treating it as external.
- **Root cause/motivation:** #53 canonicalized the cache root before knowing whether the caller's file belonged to it. A normal external file could therefore fail to open simply because the optional TDrive cache directory did not yet exist.
- **Status:** **Path classification order correction.**
- **Classification:** External-source fallback; path canonicalization; cache ownership.
- **Pros/cons:** Keeps ordinary external uploads usable before cache initialization without weakening rejection of an in-cache symlink escape. The behavior relies on distinguishing lexical containment from resolved target containment; those branches are security-sensitive and should remain covered by tests.
- **Tests/validation:** No test file changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #55 adds workflow concurrency cancellation; #56 preserves thumbnail index state through transient volume loss.

## Commit #55 — cancel superseded CI runs for the same pull request

- **SHA:** [a605df7012c0f2f5e5e9cbfdf9511335e7628adf](https://github.com/silicon-valley-mafia/TDrive/commit/a605df7012c0f2f5e5e9cbfdf9511335e7628adf)
- **Message/date:** ci: cancel superseded pull request runs — Deepesh J, 2026-12-01 04:47:53 UTC.
- **Files:** .github/workflows/ci.yml; five additions.
- **Code changes:** Adds GitHub Actions concurrency configuration with group `${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}` and `cancel-in-progress: true`, grouping runs by workflow plus PR number for PR events or ref for other events.
- **Root cause/motivation:** Avoid spending CI capacity on older validation runs after a newer commit has superseded them.
- **Status:** **CI workflow behavior change.**
- **Classification:** GitHub Actions concurrency; validation resource control.
- **Pros/cons:** Limits duplicate concurrent runs for the same PR/ref and keeps resources focused on the newest head. It intentionally cancels in-flight validation when a newer run in the same group starts; a cancelled run is not evidence of pass/fail, and jobs that need immutable historical evidence must be associated with a retained exact-head run.
- **Tests/validation:** Workflow configuration only; exact-SHA check-runs query returned zero runs for this commit. No workflow execution is claimed.
- **Follow-up:** #56 changes thumbnail LRU index handling when cache volume validation fails transiently.

## Commit #56 — preserve thumbnail cache descriptors/index across transient volume loss

- **SHA:** [ca563f117c660e7df4fc685edf9769b8ded53e19](https://github.com/silicon-valley-mafia/TDrive/commit/ca563f117c660e7df4fc685edf9769b8ded53e19)
- **Message/date:** fix: preserve thumbnail cache entries on volume loss — Deepesh J, 2026-12-01 05:02:47 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 54 additions and 2 deletions.
- **Code changes:** In GetLimited, separates openEntryFile error handling from the subsequent cache-volume validation and registers `defer file.Close()` immediately after a successful open. This ensures an opened descriptor is closed even if the selected volume disappears during the next validation. In Has, separates path-check errors (which can mean the entry is missing/stale and can justify forgetting it) from a subsequent validator failure, which is treated as transient and must not remove the LRU/index record. Adds TestCacheHasPreservesIndexWhenVolumeValidationFailsAfterPathCheck, which injects a one-time validation failure after the path lookup, then verifies Has/Get recover the same cached entry when validation is restored.
- **Root cause/motivation:** A combined `err != nil || checkDir() != nil` branch in Has treated a transient volume-validation failure like a missing file and evicted a valid cache index record. GetLimited also could return on validation failure before deferring file close, potentially leaving an open handle pinning a file on Windows.
- **Status:** **Cache read/index lifecycle fix with regression test.**
- **Classification:** Thumbnail cache volume-loss recovery; descriptor ownership; LRU/index integrity.
- **Pros/cons:** Preserves cache metadata on transient volume loss and fixes descriptor close ownership. The distinction depends on the ordering of separate checks; a volume can still change between a successful check and the later index mutation, which #60 further addresses for lookup failures.
- **Tests/validation:** Adds TestCacheHasPreservesIndexWhenVolumeValidationFailsAfterPathCheck. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #57 rejects custom cache roots that overlap or resolve into persistent application data and moves preference loading into shared datadir code.

## Commit #57 — share cache-preference loading with the CLI daemon and reject persistent-data overlap

- **SHA:** [7690ab93eeecdd059b9e1bc879466dd197e60a13](https://github.com/silicon-valley-mafia/TDrive/commit/7690ab93eeecdd059b9e1bc879466dd197e60a13)
- **Message/date:** fix: reject cache symlinks into persistent data — Deepesh J, 2026-12-01 05:57:49 UTC.
- **Files:** backend/daemon/server.go; new backend/datadir/cache_location.go; backend/datadir/datadir_test.go; docs/architecture/cache-storage.md; internal/app/cache_location.go; 309 additions and 83 deletions.
- **Code changes:** Moves persisted cache-location preference loading from internal/app into shared datadir.LoadCustomCacheLocation, exporting CacheLocationConfigName. The loader reads cache-location.json from TDrive's persistent data directory, parses base and marker, sets the explicit cache override before probing the selected volume (so an unavailable selected volume remains fail-closed), validates the base directory/marker, canonicalizes paths, rejects cache/persistent-data overlap in either direction, rejects symlinked cache bases and TDrive cache-child symlinks that resolve into persistent data, then validates the selected volume. The GUI loader delegates to this shared function and still performs its desktop writability probe. backend/daemon/server.go invokes LoadCustomCacheLocation before core.New, so the CLI daemon uses the same saved cache preference instead of silently using its default cache.
- **Root cause/motivation:** The GUI and CLI daemon are separate backend processes; loading the custom cache preference only in the GUI meant CLI upload/staging could use another volume. In addition, a selected base or cache-child symlink must not route disposable cache writes into persistent SQLite/session/encryption data.
- **Status:** **Shared GUI/daemon preference loading and persistent-data overlap protection added.**
- **Classification:** Startup preference loading; CLI/GUI integration; cache-root symlink policy; durable data separation.
- **Pros/cons:** Gives both desktop backend owners a single loader and prevents cache roots/children from overlapping persistent application data, including through symlinks. The loader uses os.ReadFile without an explicit payload size bound in this revision; malformed JSON handling is improved in #59, but a very large preference file can still cause unbounded read allocation unless a later change adds a bound. Some unsafe overlap branches intentionally clear the custom override, while unavailable/mismatched volume branches keep it explicit and fail closed; these recovery choices should remain deliberate.
- **Tests/validation:** Adds six datadir tests: apply a saved base; keep an unavailable override fail-closed; reject marker mismatch without fallback; reject persistent-data overlap; reject a cache-child symlink into persistent data; reject a symlinked base. Architecture docs updated. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #58 makes a canonical path expectation portable on Windows; #59 handles malformed/unreadable/dangling preference files fail-closed; #60 preserves thumbnail index entries when the cache volume is lost during path lookup.

## Commit #58 — compare canonical cache paths in the Windows test

- **SHA:** [09fe768f0ba0492f92a46aae7ba2a54a19b60958](https://github.com/silicon-valley-mafia/TDrive/commit/09fe768f0ba0492f92a46aae7ba2a54a19b60958)
- **Message/date:** test: compare canonical cache paths on Windows — Deepesh J, 2026-12-01 06:10:17 UTC.
- **Files:** internal/app/cache_location_test.go; two additions and four deletions.
- **Code changes:** In TestLoadCacheLocationWithLegacyPreferenceFailsClosed, compares datadir.CacheBase against canonicalTestPath(t, base) instead of filepath.Abs(base), matching the path normalization the loader performs.
- **Root cause/motivation:** The test assumed an absolute lexical path would equal the canonical path returned after resolving platform-specific aliases.
- **Status:** **Test portability correction only.**
- **Classification:** Cross-platform test path normalization.
- **Pros/cons:** Aligns the expectation with canonicalization and avoids false negatives on platforms that expose path aliases. It does not alter loader behavior.
- **Tests/validation:** One test assertion updated; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #59 makes invalid preference-file state explicitly fail closed.

## Commit #59 — fail closed when a cache preference file exists but is invalid

- **SHA:** [862b1bbe5af3b5dab6bf7c2b0615d07ae05eec3d](https://github.com/silicon-valley-mafia/TDrive/commit/862b1bbe5af3b5dab6bf7c2b0615d07ae05eec3d)
- **Message/date:** fix: fail closed on invalid cache preference — Deepesh J, 2026-12-01 06:28:05 UTC.
- **Files:** backend/datadir/cache_location.go and datadir_test.go; 59 additions and 3 deletions.
- **Code changes:** Introduces failClosedCacheLocationPreference(configPath), which installs an unusable explicit cache override rooted at the preference-file path. LoadCustomCacheLocation distinguishes a truly absent preference (Lstat also says not-exist, so no override/default cache is selected) from a dangling symlink or unreadable/malformed file (preference exists but cannot be trusted). Read errors, JSON parse errors, empty base and base-resolution errors all install the fail-closed override before returning an error. Adds tests for malformed preference forcing the unusable override and for an absent preference preserving normal default behavior.
- **Root cause/motivation:** Before this change, a malformed/unreadable cache-location.json could return an error before any custom override was installed, leaving the app able to fall back to the OS cache and conceal the invalid saved preference state.
- **Status:** **Preference corruption/failure now blocks fallback.**
- **Classification:** Startup fail-closed behavior; persisted settings error handling.
- **Pros/cons:** Distinguishes no saved preference from a present-but-invalid preference and ensures the latter cannot silently route cache writes to another volume. It intentionally leaves an invalid custom override active; the UI must provide a way to reselect/reset the location. The preference read remains unbounded in this commit, so size limiting is still an open review item.
- **Tests/validation:** Adds TestLoadCustomCacheLocationFailsClosedForMalformedPreference and TestLoadCustomCacheLocationKeepsDefaultWhenPreferenceIsAbsent. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #60 extends fail-closed recovery semantics to thumbnail LRU index records when filesystem lookup fails because the selected volume disappeared.

## Commit #60 — preserve thumbnail LRU index entries when volume validation fails during lookup

- **SHA:** [f6df02b7d0ff5ef37522c455f7a5eed259c3c8bc](https://github.com/silicon-valley-mafia/TDrive/commit/f6df02b7d0ff5ef37522c455f7a5eed259c3c8bc)
- **Message/date:** fix: preserve thumbnail index during volume loss — Deepesh J, 2026-12-01 06:32:36 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 85 additions and 12 deletions.
- **Code changes:** Replaces unconditional forgetLocked calls in GetLimited/Has error handling with forgetIfAvailable. The helper calls c.checkDir before acquiring the mutex and removing the index entry, so a path lookup failure caused by a transient unavailable volume should not make the cache forget a valid entry. Adds TestCachePreservesIndexWhenVolumeDisappearsDuringPathLookup for both Has and GetLimited: validation triggers a directory rename/replacement just before path lookup, the path lookup fails, a subsequent validation reports the volume unavailable, then the selected directory is restored and the same indexed entry must still be readable.
- **Root cause/motivation:** #56 stopped treating an explicit post-path-check validator failure as a missing file, but the filesystem lookup itself could fail during an unmount/replacement before the caller's next volume check. The old code immediately forgot the index record on that lookup error.
- **Status:** **Index-preservation recovery fix with adversarial test.**
- **Classification:** Thumbnail cache LRU/index integrity; removable-volume recovery.
- **Pros/cons:** Allows cache reads to resume after the same selected volume returns, instead of losing index state on transient path errors. The checkDir call is not atomic with the subsequent mutex/index update, so a volume change in the narrow interval after validation and before forgetLocked may still race; later locking/validator design should be assessed before treating this as a fully atomic guard.
- **Tests/validation:** Adds TestCachePreservesIndexWhenVolumeDisappearsDuringPathLookup with Has and GetLimited subtests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #61; review preference read bounds, cache-root validity and thumbnail-index state transitions against the later consolidated implementation.


## Commit #61 — preserve concurrent thumbnail replacements during stale-index cleanup

- **SHA:** [97d8a6be22890f094a965f69cf8a07fe10e0ab78](https://github.com/silicon-valley-mafia/TDrive/commit/97d8a6be22890f094a965f69cf8a07fe10e0ab78)
- **Message/date:** fix: preserve concurrent thumbnail cache replacements — Deepesh J, 2026-12-01 06:37:01 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 85 additions and 7 deletions.
- **Code changes:** GetLimited and Has now capture the current LRU list element pointer for the key before dropping the cache mutex and pass it to forgetIfAvailable. That helper revalidates the volume, takes the mutex and only removes the entry if the map still points to the exact same list element captured before the filesystem lookup. It does not forget an entry added by a concurrent Put while the earlier lookup was blocked/failing.
- **Root cause/motivation:** #60 protected index records from transient volume errors, but a stale Has/Get lookup could race with a Put that publishes a replacement under the same key. After the lookup resumes, unconditional forgetLocked(name) could delete the new generation's index record.
- **Status:** **Concurrent cache-index generation guard added.**
- **Classification:** LRU index concurrency; stale lookup cleanup; generation identity.
- **Pros/cons:** Uses list-element identity as a generation token without adding a separate version counter, and keeps all index mutation serialized by the existing mutex. A nil expected pointer cannot authorize a forget. This protects replacement entries but does not itself prove that the underlying file path still matches that generation; #65 adds per-entry file identity for eviction.
- **Tests/validation:** Adds TestCacheDoesNotForgetConcurrentReplacementAfterLookupFailure for both Has and GetLimited. It pauses cleanup, publishes a new Put, resumes stale cleanup and checks replacement bytes remain readable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #62 marks the LRU index dirty and rebuilds after a published write cannot be accounted for because the selected volume disappeared.

## Commit #62 — rebuild the thumbnail index after a published write is interrupted

- **SHA:** [89451e335dccc1f5bf4e877496b9bed58ab070cf](https://github.com/silicon-valley-mafia/TDrive/commit/89451e335dccc1f5bf4e877496b9bed58ab070cf)
- **Message/date:** fix: rebuild thumbnail index after interrupted publication — Deepesh J, 2026-12-01 06:54:08 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 75 additions and 1 deletion.
- **Code changes:** Adds indexDirty to Cache. Put marks the index dirty when the file has been renamed/published but later validation or stat/accounting fails, including volume loss after publication. ensureInitLocked now rebuilds the map/LRU/used/overflow totals from disk when indexDirty is true and active writer count reaches zero, preventing a scan from treating another writer's live temporary file as crash residue. Put's deferred cleanup triggers that rebuild when it releases the last active writer. Clear resets the dirty flag.
- **Root cause/motivation:** A volume could disappear after the thumbnail was successfully renamed into place but before the new entry was inserted into the in-memory index. The file would remain on disk, while the in-memory LRU no longer knew about it and could not recover it after remount.
- **Status:** **Recoverable index rebuild introduced.**
- **Classification:** Thumbnail LRU rebuild; interrupted publication recovery; concurrent writer coordination.
- **Pros/cons:** Reconstructs accounting and discoverability from the on-disk cache after writers finish. The dirty state is a single bool, so all failed-publication paths must set it whenever the physical tree may no longer match the index; missing one such path can still leave stale accounting.
- **Tests/validation:** Adds TestCacheReindexesEntryPublishedBeforeVolumeDisappears. The test injects volume loss after the destination exists, requires Put to report failure while retaining the physical entry, restores the volume and checks Has/Get re-index it. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #63 pins the Has/read-hit path to the opened cache root instead of resolving the path before/after validation.

## Commit #63 — pin thumbnail cache hits to the selected cache root

- **SHA:** [14d8dfa7b9dd3d88622f3c68a99adea358dfda9e](https://github.com/silicon-valley-mafia/TDrive/commit/14d8dfa7b9dd3d88622f3c68a99adea358dfda9e)
- **Message/date:** fix: pin roots for thumbnail cache hits — Deepesh J, 2026-12-01 07:01:53 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 83 additions and 23 deletions.
- **Code changes:** Has now calls openPinnedRoot first, walks the relative entry's parent components with checkEntryParentOnRoot, and Lstats the entry relative to the pinned root. It no longer uses the absolute path-based checkEntryFile/os.Lstat path to determine a cache hit. The opened root is retained through timestamp update via touchFileOnRoot. ensureInitLocked also reorders its short-circuit checks so an already initialized, clean index can return without first checking the path-based cache root; dirty/active cases still validate before rebuilding.
- **Root cause/motivation:** A path-based Lstat during Has could resolve to a coincidental file in the ordinary mount-point directory after the removable selected volume disappeared, incorrectly reporting a cache hit from a different filesystem.
- **Status:** **Thumbnail cache-hit path now uses a pinned root.**
- **Classification:** Cache read path; volume identity; root-relative lookup.
- **Pros/cons:** Reports hits only against the opened cache root and keeps the same handle for recency timestamp updates. If the root cannot be opened/validated, Has returns false without automatically forgetting the entry. The change adds filesystem calls and root-handle lifetime to the hot lookup path.
- **Tests/validation:** Adds TestCacheHasRejectsVolumeLossWhilePinningRoot; updates validation-call counts in the prior volume-loss and concurrent replacement tests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #64 pins destructive LRU eviction to the selected root and adds cache packages to targeted CI coverage.

## Commit #64 — pin LRU eviction to the selected cache volume

- **SHA:** [a1a975726e6bfe20307e166092ae588619b88351](https://github.com/silicon-valley-mafia/TDrive/commit/a1a975726e6bfe20307e166092ae588619b88351)
- **Message/date:** fix: pin cache eviction to selected volume — Deepesh J, 2026-12-01 07:13:28 UTC.
- **Files:** .github/workflows/ci.yml; backend/thumbnail/cache.go and cache_test.go; 103 additions and 5 deletions.
- **Code changes:** removeLocked now pins the selected root before classifying a missing entry, verifies parent components and the entry relative to that root, and forgets an entry only when the file is absent from the selected root. If root validation fails, it returns false and preserves the index. The removeFile test seam still performs the root/identity validation first; production deletion uses removeFileIfSameOnRoot. Parent and grandparent shard cleanup remains root-relative. The CI targeted Go test package list adds ./backend/datadir and ./backend/thumbnail.
- **Root cause/motivation:** LRU eviction had the same mount-point ambiguity as Has/Get: an absolute-path ENOENT after unmount could be mistaken for a genuinely missing cache entry and purge the index; absolute cleanup could also resolve against the replacement mount point.
- **Status:** **Eviction and targeted test coverage hardened.**
- **Classification:** Thumbnail LRU deletion; mount identity; CI package coverage.
- **Pros/cons:** Eviction stays bound to the selected root and preserves the LRU record when that root cannot be validated. The code still depends on `removeFile` remaining test-only; production should not inject an absolute-path deleter. Missing intermediate parent is distinguished as a genuine absent entry only after the root has been pinned.
- **Tests/validation:** Adds TestCacheRemoveLockedPreservesIndexWhenVolumeDisappearsDuringLookup, which moves the selected directory during eviction and confirms the index can recover after remount. CI workflow change adds targeted datadir/thumbnail packages. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #65 stores file identity in LRU entries so eviction cannot delete a newer unindexed replacement using stale metadata.

## Commit #65 — prevent LRU eviction from deleting a newer unindexed replacement

- **SHA:** [89c1dacc74261c5625b19e8f217fafef1d449e46](https://github.com/silicon-valley-mafia/TDrive/commit/89c1dacc74261c5625b19e8f217fafef1d449e46)
- **Message/date:** fix: guard thumbnail eviction against unindexed replacements — Deepesh J, 2026-12-01 08:15:58 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 79 additions and 7 deletions.
- **Code changes:** Adds fileInfo os.FileInfo to each in-memory LRU entry. Put stores the identity of the published file when it adds the entry to the index; ensureInitLocked stores each scanned file's identity. removeLocked now captures the indexed entry and refuses eviction if fileInfo is nil or the opened-root file is not SameFile as the identity recorded in that LRU generation. A concurrent newer Put can therefore not be removed by an eviction request based on older file metadata.
- **Root cause/motivation:** #61 protected the map/list element pointer from stale lookups; #64 rooted eviction, but a concurrent Put can replace the on-disk file before it updates the LRU metadata. Without recording the inode associated with the indexed generation, eviction might delete the replacement using stale size/identity data.
- **Status:** **Per-entry file identity added to the LRU and checked before eviction.**
- **Classification:** Thumbnail cache generation identity; concurrent Put/LRU eviction safety.
- **Pros/cons:** Connects the in-memory entry to the physical file generation it represents and prevents an older index record from authorizing deletion of a later file. Entries created by older code or incomplete scans with nil fileInfo are conservatively non-evictable until the index is rebuilt; this can retain stale entries temporarily.
- **Tests/validation:** Adds TestCacheEvictionDoesNotRemoveConcurrentUnindexedReplacement. It races a new Put's rename against a second Put that would need eviction, then verifies the second operation cannot evict the unindexed replacement. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #66 implements atomic cross-platform replacement of cache-location.json, fixing the earlier Windows delete-before-rename gap.

## Commit #66 — atomically replace the cache-location preference on Windows

- **SHA:** [e3a8c582b4531c3076f370a3bd8419470be17d0c](https://github.com/silicon-valley-mafia/TDrive/commit/e3a8c582b4531c3076f370a3bd8419470be17d0c)
- **Message/date:** fix: atomically replace cache location preference on Windows — Deepesh J, 2026-12-01 08:19:01 UTC.
- **Files:** internal/app/cache_location.go; new cache_location_replace_other.go and cache_location_replace_windows.go; cache_location_test.go; 89 additions and 11 deletions.
- **Code changes:** Removes the Windows-specific `os.Remove(configPath)` before `os.Rename`. Introduces replaceCacheLocationFile: non-Windows builds use same-directory os.Rename; Windows uses windows.MoveFileEx with MOVEFILE_REPLACE_EXISTING|MOVEFILE_WRITE_THROUGH, with UTF-16 path conversion. saveCacheLocation delegates to that helper and deletes only its temp file on failure. Adds TestReplaceCacheLocationFileReplacesExistingPreference and TestReplaceCacheLocationFileFailurePreservesExistingPreference.
- **Root cause/motivation:** The original Windows path removed the old preference before rename; a failed move/crash could lose the selected cache location and cause the next launch to use the OS-default cache.
- **Status:** **Atomic preference replacement implemented for Windows and other platforms.**
- **Classification:** Cross-platform preference persistence; atomic file replacement.
- **Pros/cons:** Preserves the previous valid preference if replacement fails and requests write-through semantics on Windows. `MOVEFILE_WRITE_THROUGH` asks the OS not to return until the move is flushed, but does not by itself prove the containing directory metadata is durably committed on every filesystem/controller.
- **Tests/validation:** Adds two replacement tests covering overwrite and failed-source preservation. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #67 hardens preference reads with a 4 KiB bound and descriptor identity checks.

## Commit #67 — bound and pin the persisted cache-location preference

- **SHA:** [67f905150160293041f877fcb1fef00d58049fb6](https://github.com/silicon-valley-mafia/TDrive/commit/67f905150160293041f877fcb1fef00d58049fb6)
- **Message/date:** fix: bound and pin persisted cache preferences — Deepesh J, 2026-12-01 08:20:47 UTC.
- **Files:** backend/datadir/cache_location.go and datadir_test.go; 121 additions and 8 deletions.
- **Code changes:** Defines maxCacheLocationPreferenceBytes = 4 KiB. LoadCustomCacheLocation first Lstats the preference and requires a regular file with size in 1..4096 bytes. It opens the file, stats the descriptor and verifies SameFile with the earlier Lstat, reads through io.LimitReader(limit+1), closes, then re-Lstats the path and verifies the same inode is still present before checking the length and parsing JSON. Every invalid/mismatched/symlinked/oversized preference path leaves a fail-closed cache override in place. Adds tests for oversized preference and a symlinked preference file.
- **Root cause/motivation:** #57/#59 used os.ReadFile on persisted settings without a size bound or file identity check. The cache preference is small JSON and should not allow unbounded allocation or a replacement/symlink between inspection and read.
- **Status:** **Preference input now bounded and descriptor-pinned.**
- **Classification:** Bounded startup input; symlink/race prevention; persisted settings validation.
- **Pros/cons:** Caps memory and checks regular-file/inode identity before/after the read; malformed input preserves fail-closed behavior. It uses Lstat+Open+post-Lstat rather than Root-relative traversal of the preference's parent directory, so a replacement of the containing directory itself is a distinct race not directly addressed in this patch.
- **Tests/validation:** Adds TestLoadCustomCacheLocationRejectsOversizedPreference and TestLoadCustomCacheLocationRejectsSymlinkedPreference; Windows symlink test skip. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #68 changes updater Install to copy verified bytes from the pinned cache source into a private local staging file before invoking the platform installer.

## Commit #68 — install updater from pinned, verified payload bytes

- **SHA:** [052c31802e4ab1200173512c3af1af8601af0b57](https://github.com/silicon-valley-mafia/TDrive/commit/052c31802e4ab1200173512c3af1af8601af0b57)
- **Message/date:** fix: install updater from pinned verified payload bytes — Deepesh J, 2026-12-01 08:28:13 UTC.
- **Files:** backend/updater/download.go, service.go and service_test.go; 224 additions and 41 deletions.
- **Code changes:** Adds stageVerifiedPayloadFromCache. It validates the basename, expected size and checksum; opens the updater cache via openValidatedCacheRoot; Lstats/opens the payload relative to that root and verifies SameFile; revalidates selected-volume identity; creates a private temporary file beside the install target; copies at most expected size+1 while hashing; validates the checksum and source identity again; Syncs/closes the staged file and checks the staged path is still the same regular file. The installer now receives this private staged path, not the cache payload path, and a defer removes it only if the pathname still points to the inode originally created. The previous multiple path-based re-verification steps are replaced with one pinned-copy handover.
- **Root cause/motivation:** Even after root-relative updater payload verification (#48), the platform installer still received the original removable-cache pathname. If the cache volume disappeared after verification but before the installer opened that path, the installer could read an unrelated file at the old mount-point pathname.
- **Status:** **Updater install now consumes a private copy of verified bytes from a pinned source descriptor.**
- **Classification:** Update integrity; verified payload handoff; mount/unmount race defense.
- **Pros/cons:** Hashes the exact bytes copied to the install-side staging file, validates source identity/volume during copy and ensures the installer does not reopen the cache path. Staging is on the install target's filesystem to avoid cross-volume rename issues. The cleanup helper uses Lstat/SameFile then os.Remove; the path could theoretically be replaced between these calls, so parent-root-relative deletion would be a stronger cleanup primitive. The platform installer still must correctly consume the local staging file.
- **Tests/validation:** Adds TestInstallUsesPinnedVerifiedPayloadWhenCachePathIsReplaced. The fake installer replaces the cache mount path after bytes are staged, creates an unrelated file at the old cache pathname, and verifies the installer receives the original verified payload while the unrelated replacement remains untouched. Full lifecycle test now expects a private file beside the install target and checks it is removed. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #69 preserves the active verified staging file from Linux install's stale-staging cleanup, which otherwise would delete it before copying to final staging.

## Commit #69 — preserve the active verified updater staging file during Linux installation

- **SHA:** [a6b8fd0e3a6052de4c41e87c44caf2d3206cb109](https://github.com/silicon-valley-mafia/TDrive/commit/a6b8fd0e3a6052de4c41e87c44caf2d3206cb109)
- **Message/date:** fix: preserve verified updater staging during Linux install — Deepesh J, 2026-12-01 08:29:42 UTC.
- **Files:** backend/updater/download.go, install.go, install_linux.go and service_test.go; 16 additions and 7 deletions.
- **Code changes:** Adds a distinct verifiedPayloadStagingPrefix `.tdrive-verified-update-`. stageVerifiedPayloadFromCache creates files under this prefix instead of using the generic `.tdrive-update-` staging prefix. Introduces removeStagingExcept(dir, preserve), which removes stale files beginning with either prefix but skips the named active file. removeStaging delegates with an empty preserve name. Linux Installer.Install calls removeStagingExcept(dir, filepath.Base(payload)) before creating its own install staging copy, so it no longer deletes the verified file passed by Service.Install. Updates the lifecycle test to check the new prefix.
- **Root cause/motivation:** Linux installer previously calls removeStaging at the beginning of Install. After #68 moved the service's verified payload into a file beside the target, that new file matched the same generic staging prefix and was deleted by Linux cleanup before the installer could copy/use it.
- **Status:** **Linux updater staging lifecycle correction.**
- **Classification:** Updater install staging; cleanup ownership; cross-layer handoff.
- **Pros/cons:** Gives the service-to-installer handoff a separate name class and lets Linux stale cleanup preserve the one active verified payload while removing old crash residue. Cleanup still enumerates/removes staging entries by absolute path using os.ReadDir/os.RemoveAll; it is separate from the verified cache-root source, but replacement races within the install directory should be considered if that directory is not fully trusted.
- **Tests/validation:** Updates TestFullLifecycle's staging-prefix expectation. No new dedicated test for preserving the current file in removeStagingExcept; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #70 adds a missing fmt import for the updater mount-race regression test.

## Commit #70 — import fmt for the updater mount-race regression test

- **SHA:** [dfd1f537209530195db74eddc7890e0de4e64fa4](https://github.com/silicon-valley-mafia/TDrive/commit/dfd1f537209530195db74eddc7890e0de4e64fa4)
- **Message/date:** test: import fmt for updater mount-race regression — Deepesh J, 2026-12-01 08:30:11 UTC.
- **Files:** backend/updater/service_test.go; one import addition.
- **Code changes:** Adds fmt to the service test imports for the path-replacement error messages in TestInstallUsesPinnedVerifiedPayloadWhenCachePathIsReplaced.
- **Root cause/motivation:** The new regression test added in #68 uses fmt.Errorf but omitted fmt from its imports.
- **Status:** **Test compile correction only.**
- **Classification:** Go test import/build fix.
- **Pros/cons:** Minimal repair restores test compilation; no production behavior changes.
- **Tests/validation:** No tests changed in this commit beyond making the earlier test compile. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #71; keep the distinction between implementation changes, adversarial tests and build corrections in subsequent records.


## Commit #71 — sort updater test imports

- **SHA:** [0a29386d45d6b150e1020b18a5f303846906fe32](https://github.com/silicon-valley-mafia/TDrive/commit/0a29386d45d6b150e1020b18a5f303846906fe32)
- **Message/date:** style: sort updater test imports — Deepesh J, 2026-12-01 08:30:29 UTC.
- **Files:** backend/updater/service_test.go; two additions and two deletions.
- **Code changes:** Reorders fmt/errors and strings/sync imports to the expected gofmt grouping/order after the updater staging tests added fmt/strings.
- **Root cause/motivation:** Keep the updater test imports formatted consistently after the preceding test additions.
- **Status:** **Formatting only.** No behavior or test coverage change.
- **Classification:** Go style/formatting.
- **Pros/cons:** Removes import-order noise; no functional trade-off.
- **Tests/validation:** No test change. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #72 extends the active verified-payload preservation rule to macOS and Windows installers.

## Commit #72 — preserve active verified staging through Darwin and Windows cleanup

- **SHA:** [9606f6a750e415a7acedbaecaec20306967d36c6](https://github.com/silicon-valley-mafia/TDrive/commit/9606f6a750e415a7acedbaecaec20306967d36c6)
- **Message/date:** fix: preserve verified payload through platform staging cleanup — Deepesh J, 2026-12-01 08:31:24 UTC.
- **Files:** backend/updater/install_darwin.go, install_windows.go and install_test.go; 35 additions and 4 deletions.
- **Code changes:** DarwinInstaller.Install and WindowsInstaller.Install replace the initial RemoveAll(stagingDir) calls with removeStagingExcept(parent, filepath.Base(payload)), preserving the active verified-payload file produced by #68 while removing stale updater staging entries. Adds TestRemoveStagingExceptPreservesActiveVerifiedPayload, creating an active verified file, stale verified file, stale installer directory and unrelated file; it requires the active file and unrelated file to survive while both stale staging entries are removed.
- **Root cause/motivation:** #69 fixed Linux, but Darwin and Windows still ran RemoveAll on the generic staging directory, which could remove the active private verified payload before the platform installer consumed it.
- **Status:** **Cross-platform installer cleanup correction.**
- **Classification:** Updater staging lifecycle; platform installer integration; stale-file cleanup.
- **Pros/cons:** Uses a shared preserve-one-file helper across Linux, Darwin and Windows and tests that stale prefixed entries are removed while unrelated names survive. removeStagingExcept still uses path-based ReadDir/RemoveAll in the install directory; that directory is distinct from the removable cache source, but a path-replacement race within the install target directory is a separate concern.
- **Tests/validation:** Adds TestRemoveStagingExceptPreservesActiveVerifiedPayload. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #73 distinguishes cache-payload corruption from local install-side staging failure, preserving valid downloads for retry.

## Commit #73 — retain verified updater downloads when local install staging fails

- **SHA:** [c8605dc8d7d93534be268d7e0e2e7393eeb1c4ff](https://github.com/silicon-valley-mafia/TDrive/commit/c8605dc8d7d93534be268d7e0e2e7393eeb1c4ff)
- **Message/date:** fix: preserve verified updates when local staging fails — Deepesh J, 2026-12-01 08:32:47 UTC.
- **Files:** backend/updater/download.go, service.go and service_test.go; 73 additions and 27 deletions.
- **Code changes:** stageVerifiedPayloadFromCache now normalizes source-entry disappearance or replacement while opening/copying to ErrChecksumMismatch, while preserving other filesystem/staging errors as distinct. In Service.Install, an ErrChecksumMismatch is treated as a corrupt/missing cached download only when the cache validator still says the selected cache is available: then the cached payload is removed and state returns to Available for redownload. If the cache volume is unavailable, or the failure is local staging (e.g. missing install target directory), the service keeps PhaseReady and the verified cache payload so the user can retry later. Adds TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable.
- **Root cause/motivation:** #68 introduced a new copy from removable cache to local install-side staging. A failure to create that local staging file is not evidence that the already-downloaded cached payload is corrupt; the prior flow could discard a valid download and force another download.
- **Status:** **Failure taxonomy and retry-preservation fix.**
- **Classification:** Updater state machine; checksum failure versus local staging error; retry semantics.
- **Pros/cons:** Avoids deleting good cache bytes for an unrelated local disk/permission failure and only discards a payload when its source volume is still valid but the payload itself is inconsistent. Source disappearance is normalized to checksum mismatch; cache validation must remain authoritative so volume loss is not confused with payload corruption.
- **Tests/validation:** Adds TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #74 aligns updater staging constant formatting; #75–#77 refine the test to simulate target loss at the correct state-machine boundary.

## Commit #74 — align updater staging constant formatting

- **SHA:** [bba6a1885ed5f00097892fc75fb3bd81f882ba5b](https://github.com/silicon-valley-mafia/TDrive/commit/bba6a1885ed5f00097892fc75fb3bd81f882ba5b)
- **Message/date:** style: align updater staging constants — Deepesh J, 2026-12-01 08:34:55 UTC.
- **Files:** backend/updater/install.go; two additions and two deletions.
- **Code changes:** Adjusts alignment of the previousSuffix, stagingPrefix and verifiedPayloadStagingPrefix declarations in the const block.
- **Root cause/motivation:** Keep the expanded constants block gofmt-aligned after #69 introduced a new staging prefix.
- **Status:** **Formatting only.**
- **Classification:** Go style/formatting.
- **Pros/cons:** No runtime behavior or tests change.
- **Tests/validation:** No tests changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #75 begins adjusting the local staging failure test's target setup.

## Commit #75 — configure the missing install target before updater resolution

- **SHA:** [06e6dd2161f764c14d562dc0bad4a2dda0f1a6e3](https://github.com/silicon-valley-mafia/TDrive/commit/06e6dd2161f764c14d562dc0bad4a2dda0f1a6e3)
- **Message/date:** test: set unavailable install target before service check — Deepesh J, 2026-12-01 08:35:48 UTC.
- **Files:** backend/updater/service_test.go; two additions and one deletion.
- **Code changes:** Moves the unavailable target path assignment in TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable to before Service.Check, because Check snapshots the install target; removes the later assignment to the fake installer's target.
- **Root cause/motivation:** The first version of the test changed the fake installer's target after the service had already resolved/captured its target, so the test's missing-directory setup was not applied to the service state being exercised.
- **Status:** **Test setup correction.**
- **Classification:** Updater test fixture lifecycle.
- **Pros/cons:** Aligns fake and service target configuration at initialization. It still tests an unavailable target from before resolution; #77 later changes the scenario to target loss after Check, which is the actual race between target discovery and Install.
- **Tests/validation:** Updates one test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #76 fixes source-local temp cleanup through symlinked directories; #77 refines the updater target-loss test timing.

## Commit #76 — permit safe source-local temp cleanup through a directory symlink

- **SHA:** [217490e0934dd95ecf8d75992911ee460774acc1](https://github.com/silicon-valley-mafia/TDrive/commit/217490e0934dd95ecf8d75992911ee460774acc1)
- **Message/date:** fix: clean source-local temps through symlinked dirs — Deepesh J, 2026-12-01 08:39:26 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 36 additions and 1 deletion.
- **Code changes:** In removeTempFile, changes the parent-path identity check from os.Lstat(parent) to os.Stat(parent), which follows a legitimate source-directory symlink before SameFile comparison with the opened os.Root parent. The opened parent descriptor remains the object used for relative deletion. Adds TestRemoveTempFileCleansSourceLocalTempThroughSymlinkedDirectory, skipped on Windows or where symlinks are unavailable.
- **Root cause/motivation:** Source-local staging may be created under a symlinked directory (for example a user-selected source tree alias). Lstat sees the symlink itself and rejects cleanup even though os.OpenRoot pinned the resolved target directory; that leaves a valid owned temp file behind.
- **Status:** **Source-local cleanup compatibility correction.**
- **Classification:** Symlink-aware cleanup; descriptor identity; temp lifecycle.
- **Pros/cons:** Allows a legitimate symlinked parent while still checking that the pathname resolves to the same opened directory object. It intentionally follows the parent symlink for identity, but does not authorize unlinking a file whose own identity no longer matches.
- **Tests/validation:** Adds TestRemoveTempFileCleansSourceLocalTempThroughSymlinkedDirectory; platform/symlink-dependent skip. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #77 changes the updater test to simulate an install target disappearing after it has already been resolved.

## Commit #77 — simulate install-target loss after Check has resolved the target

- **SHA:** [4e96150ed390940d12f16c79fc0c46d0db4c6dcf](https://github.com/silicon-valley-mafia/TDrive/commit/4e96150ed390940d12f16c79fc0c46d0db4c6dcf)
- **Message/date:** test: simulate target loss after updater check — Deepesh J, 2026-12-01 08:40:19 UTC.
- **Files:** backend/updater/service_test.go; six additions and four deletions.
- **Code changes:** Removes the #75 pre-Check fake installer target override. After Check and download reach PhaseReady, the test now changes `service.target.Path` to a missing install directory, simulating the target disappearing between Check and Install rather than advertising an unusable target during release resolution.
- **Root cause/motivation:** #75 made the test's target unavailable from the beginning; the intended regression is a new local staging error after a previously valid update target was resolved and the payload downloaded.
- **Status:** **Test scenario correction.**
- **Classification:** Updater state-machine regression; target availability race.
- **Pros/cons:** Places the failure at the actual boundary being tested and verifies the already-downloaded payload is retained for retry. It mutates the service's resolved target directly rather than exercising a real filesystem/OS target replacement event.
- **Tests/validation:** Updates TestInstallKeepsReadyPayloadWhenLocalStagingDirectoryIsUnavailable; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #78 addresses cache preference CI findings and removes an unused helper; #79 restores that helper because tests still use it.

## Commit #78 — separate empty and oversized cache preference errors and remove an unused marker wrapper

- **SHA:** [bc2846a4cbfeb1ee8c2792c690c2df9a4727a933](https://github.com/silicon-valley-mafia/TDrive/commit/bc2846a4cbfeb1ee8c2792c690c2df9a4727a933)
- **Message/date:** fix: address cache preference CI regressions — Deepesh J, 2026-12-01 09:20:36 UTC.
- **Files:** backend/datadir/cache_location.go; internal/app/cache_location.go; internal/app/cache_location_test.go; 12 additions and 11 deletions.
- **Code changes:** Splits the preference-size check into separate branches: non-positive size returns an invalid-size error; over-4-KiB size returns a specific exceeds-limit error. Removes the unexported `ensureCacheVolumeMarker(base)` wrapper from internal/app and updates its test helper to open the selected base directory, call ensureCacheVolumeMarkerOnOpenDirectory against that descriptor, close it and join errors.
- **Root cause/motivation:** CI findings required clearer size-error behavior and exposed the marker wrapper as unused in production after marker creation had been moved to the opened-directory helper.
- **Status:** **Error-message refinement and unused-helper cleanup.**
- **Classification:** Preference validation; test helper migration; lint/build hygiene.
- **Pros/cons:** Keeps a distinct oversized-preference error and removes an unnecessary absolute-path marker wrapper. However, the test-only wrapper still had consumers in photo-backup tests, which is why #79 restores it with an explicit lint annotation.
- **Tests/validation:** Updates the existing cache-location marker test helper; no new tests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #79 restores the helper with an explicit explanation that tests still exercise it.

## Commit #79 — retain the marker helper for tests and document its test-only use

- **SHA:** [82a35b823c466a1b9f08158e32a089fbe7ed76fa](https://github.com/silicon-valley-mafia/TDrive/commit/82a35b823c466a1b9f08158e32a089fbe7ed76fa)
- **Message/date:** fix: retain cache marker test helper — Deepesh J, 2026-12-01 09:26:06 UTC.
- **Files:** internal/app/cache_location.go; ten additions.
- **Code changes:** Restores ensureCacheVolumeMarker(base), which opens the base directory and delegates to ensureCacheVolumeMarkerOnOpenDirectory, and adds `//lint:ignore U1000 Used by cache_location_test.go and photo_backup_test.go.`
- **Root cause/motivation:** #78 removed the wrapper as unused production code, but test packages still call it to prepare marker-backed cache fixtures.
- **Status:** **Test helper compatibility restoration.** No production caller is reintroduced.
- **Classification:** Test fixture API; lint annotation.
- **Pros/cons:** Preserves the test utility while retaining descriptor-relative marker creation; the explicit lint suppression explains why it is unreferenced from non-test production code.
- **Tests/validation:** No test-file changes; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #80 fixes thumbnail cache accounting when startup scans encounter undeletable stale temp files or traversal errors.

## Commit #80 — keep thumbnail cache byte/entry accounting fail-closed on incomplete scans

- **SHA:** [824eaebea09c5df54c47d18fb36d4bc7e102c267](https://github.com/silicon-valley-mafia/TDrive/commit/824eaebea09c5df54c47d18fb36d4bc7e102c267)
- **Message/date:** fix: keep thumbnail cache accounting complete — Deepesh J, 2026-12-01 09:53:09 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 158 additions and 15 deletions.
- **Code changes:** Changes removeIfAvailable to return an error rather than silently ignore an unsafe or failed removal. During ensureInitLocked's WalkDir scan, traversal errors are no longer treated as empty directories by default: after checking cache-volume availability, genuine concurrent ENOENT can be skipped, but other errors abort the scan. When a crash-temp file cannot be removed, the scan stats it and charges its size/entry to overflow accounting so new writes cannot overcommit capacity. For zero-byte entries whose removal fails, it increments overflowEntries. If any unrecoverable traversal error occurs, inited remains false and indexDirty is set; reserveLocked refuses admission while the index is incomplete. Adds tests for an undeletable stale temp consuming capacity and for a mode-000 unreadable shard preventing a partial index from being committed.
- **Root cause/motivation:** Earlier cleanup/scan code ignored errors and could rebuild an incomplete LRU, omit stale files that still occupied disk, and then admit new writes based on undercounted bytes or entries. A failed deletion or partial directory traversal must not be interpreted as successful cleanup/complete cache inventory.
- **Status:** **Thumbnail capacity accounting and startup index scan made fail-closed.**
- **Classification:** Cache quota/index integrity; startup traversal errors; stale-temp accounting.
- **Pros/cons:** Prevents writing against an incomplete inventory and charges failed-to-delete temp residue against cache quota. If a persistent non-volume traversal error remains, the cache stays uninitialized and new writes are blocked until a later scan succeeds—safe but unavailable. The scanner still uses filepath.WalkDir over the cache path and validates the volume repeatedly rather than holding one opened root for the entire scan; later root-pinning and scan changes should be assessed for remaining TOCTOU exposure.
- **Tests/validation:** Adds TestCacheBlocksWritesWhenStaleTempCannotBeRemoved and TestCacheDoesNotCommitPartialIndexAfterTraversalError (the latter skips Windows due directory permission semantics). Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue with #81; trace how incomplete scans, stale-temp accounting, root pinning and active writer state interact in later thumbnail-cache changes.


## Commit #81 — place the incomplete-scan test under a real thumbnail shard

- **SHA:** [d78700ffc8bf798332e58372ff03604975a931cf](https://github.com/silicon-valley-mafia/TDrive/commit/d78700ffc8bf798332e58372ff03604975a931cf)
- **Message/date:** test: hide a real thumbnail shard during index scan — Deepesh J, 2026-12-01 10:04:47 UTC.
- **Files:** backend/thumbnail/cache_test.go; five additions and three deletions.
- **Code changes:** Adjusts TestCacheDoesNotCommitPartialIndexAfterTraversalError so its unreadable directory is the first actual hash-shard component of a thumbnail key, rather than an arbitrary `zz-unreadable` directory that the scanner might never need to traverse as a shard containing an indexed thumbnail.
- **Root cause/motivation:** The #80 test was meant to prove that a real cache shard cannot be read during index rebuild, but its prior synthetic directory did not model the exact shard hierarchy used by cache entries.
- **Status:** **Test fixture correction only.**
- **Classification:** Thumbnail index scan regression; test realism.
- **Pros/cons:** Makes the failure exercise an actual first-level shard and its hidden descendant. It still relies on Unix directory mode semantics and skips where the test process can read a mode-000 directory.
- **Tests/validation:** Updates TestCacheDoesNotCommitPartialIndexAfterTraversalError; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #82 marks the LRU index dirty when a temporary file cannot be removed during a Put failure/volume-loss path.

## Commit #82 — mark thumbnail index dirty when failed temp cleanup leaves bytes behind

- **SHA:** [3621c5895f5905d1ef0511a375b52a6a35ff522b](https://github.com/silicon-valley-mafia/TDrive/commit/3621c5895f5905d1ef0511a375b52a6a35ff522b)
- **Message/date:** fix: account for cache temps after volume loss — Deepesh J, 2026-12-01 10:46:27 UTC.
- **Files:** backend/thumbnail/cache.go, cache_test.go, docs/architecture/cache-storage.md; 160 additions and 19 deletions.
- **Code changes:** Put now marks indexDirty if it successfully creates a temp but cannot Stat it, or if any later failure path cannot safely remove the temp using removeFileIfSameOnRoot. A new discardTemp closure closes the descriptor, attempts inode-pinned deletion and marks the index dirty if bytes may remain. Write, close, validation, identity-check and rename failures return errors.Join(primary, cleanup error) so both the operation failure and cleanup failure remain observable. Adds TestCacheReindexesWhenTempCleanupFailsDuringVolumeLoss: it removes the selected volume after a temp exists, requires Put to fail and leave one temp on the original volume, then simulates remount and verifies the next index rebuild deletes the orphan and retains only the valid indexed entry. Architecture docs now describe verified updater handoff from pinned cache payload to an install-side temporary file.
- **Root cause/motivation:** #80 accounted for undeletable stale temps discovered during startup scans, but Put's own failure paths could leave a temp behind after an unmount/path replacement without telling the in-memory index it was dirty.
- **Status:** **Put cleanup failures now trigger index rebuild and quota re-accounting.**
- **Classification:** Thumbnail temp-file lifecycle; volume-loss recovery; cache capacity correctness.
- **Pros/cons:** Propagates cleanup errors and ensures retained scratch files become visible to the next full scan before new writes are admitted. Cleanup is still best-effort on the immediate failure path; the correctness mechanism is deferred re-index/overflow accounting after the volume becomes available again.
- **Tests/validation:** Adds TestCacheReindexesWhenTempCleanupFailsDuringVolumeLoss, skipped on Windows due opened-directory rename constraints. Docs updated. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #83 serializes Put's final publication with LRU eviction so a rename cannot race a deletion based on the previous file generation.

## Commit #83 — serialize thumbnail file publication with LRU eviction

- **SHA:** [71935cd9d1f5dd9515f5da65091fdf3a8514ec67](https://github.com/silicon-valley-mafia/TDrive/commit/71935cd9d1f5dd9515f5da65091fdf3a8514ec67)
- **Message/date:** fix: serialize thumbnail publication with eviction — Deepesh J, 2026-12-01 10:56:27 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 140 additions and 11 deletions.
- **Code changes:** Put now acquires c.mu before the final cache-volume validation and root-relative rename, then holds it through post-rename identity/volume checks, file metadata updates, pending-byte reservation conversion, previous-entry removal and new LRU insertion/accounting. On post-rename failures it sets indexDirty, forgets the key's prior index entry and unlocks before returning. This makes the file publication and its corresponding index transition one serialized section relative to eviction. Adds TestCacheEvictionCannotRemoveConcurrentUnindexedReplacement, which pauses an eviction after it has inspected the old generation, starts a replacement Put and verifies it cannot publish until eviction releases the mutex; both the replacement key and competing key must then be present.
- **Root cause/motivation:** #65 compared fileInfo to protect an unindexed replacement, but the underlying race remained: removeLocked could validate the old file, then a concurrent Put could rename a new generation over it before the eviction's unlink. The file-identity check and rename need serialization with the same cache mutex used by eviction.
- **Status:** **Publication and LRU eviction now serialized at the critical rename/accounting point.**
- **Classification:** Thumbnail cache concurrency; atomic publication/index update; eviction synchronization.
- **Pros/cons:** Closes the window between inspecting a file generation and deleting it by moving the publication transition under the LRU mutex. The lock is held across filesystem validation, rename, stat and metadata operations, increasing mutex hold time and potentially serializing slow I/O/volume checks with cache reads/eviction; keep those operations bounded and ensure no callback re-enters the cache mutex.
- **Tests/validation:** Adds TestCacheEvictionCannotRemoveConcurrentUnindexedReplacement with coordinated concurrent Put/evict synchronization. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #84 removes the now-obsolete earlier race test superseded by this stronger synchronization scenario.

## Commit #84 — remove the obsolete thumbnail replacement race test

- **SHA:** [cc0c8e3e39a698689ed35adc481a14c607c95bb1](https://github.com/silicon-valley-mafia/TDrive/commit/cc0c8e3e39a698689ed35adc481a14c607c95bb1)
- **Message/date:** test: remove obsolete thumbnail eviction race test — Deepesh J, 2026-12-01 11:29:38 UTC.
- **Files:** backend/thumbnail/cache_test.go; 61 deletions.
- **Code changes:** Removes TestCacheEvictionDoesNotRemoveConcurrentUnindexedReplacement, the earlier timing-based test introduced in #65. The newer #83 test coordinates eviction and replacement at the exact critical section and directly asserts the rename cannot occur while eviction holds c.mu.
- **Root cause/motivation:** The old test depended on a validator hook observing the newer bytes after replacement, and tested a race that is now controlled more directly by the mutex serialization regression.
- **Status:** **Test-suite cleanup only.**
- **Classification:** Obsolete concurrency test removal.
- **Pros/cons:** Removes a less deterministic/less directly targeted test in favor of the stronger #83 regression. The remaining suite should still retain broad independent coverage of stale lookup, file identity and volume-loss behaviors.
- **Tests/validation:** Deletes one test function; no product changes. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #85 ensures a missing descendant shard during a cache index WalkDir is treated as an incomplete scan, not as an empty cache.

## Commit #85 — reject incomplete thumbnail shard scans after a descendant disappears

- **SHA:** [34a7207e5aa5660be84ee0c6230ad67cfdb5df64](https://github.com/silicon-valley-mafia/TDrive/commit/34a7207e5aa5660be84ee0c6230ad67cfdb5df64)
- **Message/date:** fix: reject incomplete thumbnail shard scans — Deepesh J, 2026-12-01 11:33:39 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 50 additions and 4 deletions.
- **Code changes:** ensureInitLocked now treats ENOENT from WalkDir as an empty cache only when the missing path is exactly the cache root. If a descendant shard disappears while walking, the scan returns an error, leaves the index dirty/uninitialized and blocks new writes until a complete retry. Adds TestCacheDoesNotCommitIndexWhenShardDisappearsDuringWalk, which relocates a real first-level shard during WalkDir and verifies Put is rejected until the shard is restored and the index can be rebuilt to find the hidden entry.
- **Root cause/motivation:** #80 allowed every ENOENT traversal error to be skipped, but WalkDir can receive ENOENT for a descendant directory after it was enumerated and before it was descended. Treating that as harmless would silently omit still-existing entries from a partial index.
- **Status:** **Incomplete descendant traversal now keeps index dirty and capacity closed.**
- **Classification:** Thumbnail index scan integrity; concurrent directory disappearance; quota correctness.
- **Pros/cons:** Distinguishes a missing cache root (legitimate empty cache) from a missing shard within an existing root (incomplete inventory). The test uses a validation-call counter to trigger a deterministic rename at a specific traversal step, so the counter sequence itself is coupled to implementation order and may need adjustment if the scan changes.
- **Tests/validation:** Adds TestCacheDoesNotCommitIndexWhenShardDisappearsDuringWalk. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #86 replaces the remaining path-based thumbnail read with an opened-root read to reject symlinked shard parents.

## Commit #86 — open thumbnail entries relative to the pinned cache root

- **SHA:** [f858b03b186cf7b11fb8388d37c5b04c1952d6e2](https://github.com/silicon-valley-mafia/TDrive/commit/f858b03b186cf7b11fb8388d37c5b04c1952d6e2)
- **Message/date:** fix: read thumbnails through pinned cache roots — Deepesh J, 2026-12-01 14:20:04 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 71 additions and 8 deletions.
- **Code changes:** openEntryFile no longer calls checkEntryFile then os.Open on an absolute path. It opens the cache root with openPinnedRoot, walks/validates the relative entry's parent components through checkEntryParentOnRoot, Lstats the entry relative to the root, requires a regular file and opens it with Root.Open. It compares the original path entry, opened descriptor and re-Lstat entry using SameFile. The returned absolute path remains only as metadata; the bytes are read from the pinned descriptor. Adds TestCacheGetRejectsSymlinkedShardParent: creates a legitimate cached entry, relocates its shard and installs a symlink at the original shard path to an external directory containing a same-named file; Get must refuse the lookup and leave both the external file and original selected-cache file unchanged.
- **Root cause/motivation:** Even though Has and cache mutation paths were pinned, Get/GetLimited still used an absolute os.Open after path validation. A shard could be replaced by a symlink between parent check and open, redirecting the read outside the selected cache.
- **Status:** **Thumbnail reads now use the selected root handle.**
- **Classification:** Cache read path; symlink traversal; descriptor pinning.
- **Pros/cons:** Opens each entry relative to the pinned root and checks the final file identity after open, closing the remaining parent-symlink redirection path. It returns an absolute path string alongside the descriptor for callers that still need metadata; that path must not be reused to read bytes.
- **Tests/validation:** Adds TestCacheGetRejectsSymlinkedShardParent; Windows and symlink-creation limitations cause skip. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #87 adjusts the stale-entry cleanup test's validation counter because Get now performs more root/volume checks before reporting ENOENT.

## Commit #87 — update the stale-entry race test for the pinned read path

- **SHA:** [82204bbec19a9646853fc3e1297ff45d9f8e4887](https://github.com/silicon-valley-mafia/TDrive/commit/82204bbec19a9646853fc3e1297ff45d9f8e4887)
- **Message/date:** test: pause thumbnail lookup at stale-entry cleanup — Deepesh J, 2026-12-01 14:28:14 UTC.
- **Files:** backend/thumbnail/cache_test.go; five additions and one deletion.
- **Code changes:** Updates TestCacheDoesNotForgetConcurrentReplacementAfterLookupFailure to pause GetLimited at its sixth validator check instead of the third, and documents that GetLimited now opens/validates a pinned root (three checks) before observing ENOENT, then forgetIfAvailable performs the sixth check just before acquiring the index lock. Has continues pausing at its fifth check.
- **Root cause/motivation:** #86 adds extra cache-root validation to the read path, so the old test's validator counter no longer blocked at the stale-entry cleanup point.
- **Status:** **Test synchronization adjustment only.**
- **Classification:** Concurrency regression test maintenance.
- **Pros/cons:** Keeps the same intended concurrency assertion at the new implementation boundary. Reliance on exact validator-call counts is brittle if later refactors alter validation frequency; a dedicated synchronization hook would be more robust.
- **Tests/validation:** Updates the existing Has/GetLimited concurrent replacement test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #88 documents pinned thumbnail reads and full index-rebuild behavior.

## Commit #88 — document pinned thumbnail reads and incomplete-index recovery

- **SHA:** [cba49a388fd615f13799698a3a76ecefde21b1e5](https://github.com/silicon-valley-mafia/TDrive/commit/cba49a388fd615f13799698a3a76ecefde21b1e5)
- **Message/date:** docs: describe pinned thumbnail reads and index recovery — Deepesh J, 2026-12-01 14:28:51 UTC.
- **Files:** docs/architecture/cache-storage.md; 12 additions and 2 deletions.
- **Code changes:** Documents that thumbnail reads open entries relative to a pinned cache root and compare opened identity with the still-named entry; a replaced shard symlink cannot redirect reads outside the selected cache. Also documents that the thumbnail index rebuild is committed only after a complete bounded scan; a disappearing shard or traversal error keeps it dirty and blocks writes until a complete retry.
- **Root cause/motivation:** Bring architecture docs up to date with #85 incomplete-scan behavior and #86 pinned-read behavior.
- **Status:** **Documentation only.**
- **Classification:** Cache architecture documentation.
- **Pros/cons:** Clarifies the security and availability contract for cache reads and LRU index recovery. The text describes intended behavior but is not an independent validation result.
- **Tests/validation:** No product tests changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #89 refines Has so an unsafe shard path does not evict the still-existing index record.

## Commit #89 — preserve thumbnail index entries on symlink/non-regular shard paths

- **SHA:** [3c5e314a4b379abcbd0204603bab78110d84e3af](https://github.com/silicon-valley-mafia/TDrive/commit/3c5e314a4b379abcbd0204603bab78110d84e3af)
- **Message/date:** fix: preserve thumbnail index on unsafe shard paths — Deepesh J, 2026-12-01 14:38:01 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 28 additions and 3 deletions.
- **Code changes:** Has now calls forgetIfAvailable only when checkEntryParentOnRoot or root.Lstat reports ENOENT. Other errors, including symlinked/non-directory parent failures and non-regular final entries, return a miss but preserve the LRU entry. The shard-symlink test now also calls Has and requires false, then restores the original shard and verifies Get returns the original data from the preserved index.
- **Root cause/motivation:** A symlinked or non-regular replacement at a shard path is not proof that the indexed selected-volume file no longer exists. Forgetting the key would lose the still-existing original entry if the legitimate shard is restored.
- **Status:** **Index recovery behavior corrected for unsafe-but-not-missing paths.**
- **Classification:** Thumbnail index integrity; symlink replacement; stale-entry policy.
- **Pros/cons:** Distinguishes genuine absence (ENOENT) from unsafe path conditions and preserves the index for remount/path restoration. It may keep an entry indexed while a malicious or damaged shard path remains present, so callers see a miss until the path is repaired; this is safer than forgetting a valid selected-volume entry.
- **Tests/validation:** Extends TestCacheGetRejectsSymlinkedShardParent to assert Has miss and successful recovery after restoring the real shard. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #90 makes GetLimited reject short/incomplete reads rather than returning truncated bytes as a valid hit.

## Commit #90 — reject incomplete thumbnail-cache reads

- **SHA:** [40f4ee4e99e9cc453ebe4233895586d28cb6e7a8](https://github.com/silicon-valley-mafia/TDrive/commit/40f4ee4e99e9cc453ebe4233895586d28cb6e7a8)
- **Message/date:** fix: reject incomplete thumbnail cache reads — Deepesh J, 2026-12-01 14:47:06 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 48 additions and 5 deletions.
- **Code changes:** Adds readCacheEntryLimited(reader, expectedSize, limit). It rejects nil/invalid bounds, read errors, contents over limit and any successful EOF read whose byte length differs from the stat-reported file size. GetLimited passes the opened descriptor and `info.Size()` to this helper. A read failure/short read no longer calls forgetIfAvailable because the descriptor was successfully opened and identity-checked; transient I/O or concurrent truncation is not evidence that the indexed file disappeared.
- **Root cause/motivation:** io.ReadAll on a limited reader can return a shorter byte slice with nil error when a file is concurrently truncated and EOF is reached. The prior GetLimited could therefore report a truncated thumbnail as a successful cache hit.
- **Status:** **Cache read integrity tightened; partial values are rejected.**
- **Classification:** Bounded file read; thumbnail data integrity; transient I/O recovery.
- **Pros/cons:** Requires the actual bytes read to exactly match the stat-reported size and preserves index state for retry after read errors. The size is captured before reading; a same-size concurrent rewrite after open remains tied to the opened inode, but content can still be modified in place by another writer unless writer/reader coordination prevents it.
- **Tests/validation:** Adds TestReadCacheEntryLimitedRequiresCompleteContents for full read, short read, reader error and limit overflow. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue with #91; trace later changes to thumbnail read/write synchronization and filesystem-root lifetime.


## Commit #91 — make the AppImage smoke-image package-index setup resilient

- **SHA:** [5f76ac07c4ac02e9f70c54fd152ba3412de843e1](https://github.com/silicon-valley-mafia/TDrive/commit/5f76ac07c4ac02e9f70c54fd152ba3412de843e1)
- **Message/date:** ci: make AppImage smoke image apt setup resilient — Deepesh J, 2026-12-01 22:13:59 UTC.
- **Files:** .github/appimage-smoke.Dockerfile and .github/workflows/ci.yml; 6 additions and 2 deletions.
- **Code changes:** The smoke Dockerfile now runs apt-get update with three retries, a 20-second HTTP timeout and APT::Update::Error-Mode=any before installing dependencies. The CI build step adds a comment explaining that package installation needs the runner's network route while the resulting smoke image is executed later with --network none.
- **Root cause/motivation:** The AppImage smoke-image Docker build could fail on transient Ubuntu mirror errors or incomplete package indexes; retries should address transient errors but must not continue using partial indexes.
- **Status:** **CI environment reliability change.**
- **Classification:** AppImage Docker build; apt mirror resilience; offline runtime-test separation.
- **Pros/cons:** Retries transient network failures but preserves fail-fast behavior on incomplete indexes, and keeps the runtime smoke test offline. Package installation still depends on access to the runner's network route; #95/#96 configure that route through BuildKit explicitly.
- **Tests/validation:** Dockerfile/workflow only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #95 adds a BuildKit host-network entitlement; #96 connects the BuildKit daemon container to the host network.

## Commit #92 — bind thumbnail cache hits and LRU touches to the indexed file generation

- **SHA:** [e121b9b5b4536511e288f8e963abdd0c8930d1bf](https://github.com/silicon-valley-mafia/TDrive/commit/e121b9b5b4536511e288f8e963abdd0c8930d1bf)
- **Message/date:** fix: bind thumbnail hits to indexed file identity — Deepesh J, 2026-12-01 22:17:32 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 107 additions and 7 deletions.
- **Code changes:** GetLimited captures both the expected LRU list element and its stored fileInfo before releasing the mutex. After opening the pinned file, it verifies the descriptor is the same inode recorded by the index; a regular replacement at the same shard path is not a hit. Has performs the same indexed-file identity comparison. Adds touchIfCurrentLocked(name, expectedElement, expectedInfo, observedInfo, now), which only updates recency if both the map element and file inode still match the generation captured at lookup. This prevents a slow reader of an old file descriptor from making a newer Put generation MRU.
- **Root cause/motivation:** Earlier changes pinned the path to a selected root and protected list-element replacement, but a different regular file could still be substituted at the indexed path. A read could return that replacement or an old descriptor and then touch the currently indexed generation incorrectly.
- **Status:** **Cache-hit acceptance and recency are now bound to the indexed inode generation.**
- **Classification:** Thumbnail cache read integrity; per-entry identity; LRU recency concurrency.
- **Pros/cons:** Distinguishes a real indexed cache hit from a same-name replacement and prevents stale lookups from altering the new generation's recency. The file identity is a FileInfo/os.SameFile token; same-inode in-place modification is still a different issue from inode replacement and needs writer coordination.
- **Tests/validation:** Adds TestCacheRejectsReplacementAtIndexedPath and TestCacheDoesNotTouchReplacementGeneration. The first moves the original aside, installs a different regular file at the indexed path, requires Get/Has miss and unchanged usage, then restores the original and recovers the hit. The second checks stale element/FileInfo cannot update LRU order. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #93 revalidates the selected volume after WalkDir and immediately before the index scan is committed.

## Commit #93 — validate the selected thumbnail volume after the index scan

- **SHA:** [3a78a38a578678bce92332689d625aa86541554c](https://github.com/silicon-valley-mafia/TDrive/commit/3a78a38a578678bce92332689d625aa86541554c)
- **Message/date:** fix: validate thumbnail volume after index scan — Deepesh J, 2026-12-01 22:20:15 UTC.
- **Files:** backend/thumbnail/cache.go and cache_test.go; 52 additions.
- **Code changes:** After WalkDir completes successfully and before ensureInitLocked commits the rebuilt index, calls c.checkDir again. If the selected volume is no longer valid at this commit boundary, it marks volumeUnavailable, discards the partially built maps/LRU/accounting and leaves initialization incomplete. Adds TestCacheDoesNotCommitIndexWhenVolumeDisappearsAfterWalk, which measures the deterministic validation call count, then makes the final post-walk validation fail and asserts the cache remains uninitialized with no committed entries or used-byte count.
- **Root cause/motivation:** Even if every WalkDir callback validated the selected volume, the removable disk could disappear after the last callback but before the scan publishes its in-memory index. An empty underlying mount-point directory must not be committed as the selected cache's complete index.
- **Status:** **Post-scan commit-boundary validation added.**
- **Classification:** Cache volume identity; index scan commit boundary; transient unmount race.
- **Pros/cons:** Closes a gap between the last per-entry validation and index publication. The test is coupled to the number/order of validator calls, which changes when the scan implementation changes; a targeted hook at the post-walk boundary would be less brittle.
- **Tests/validation:** Adds TestCacheDoesNotCommitIndexWhenVolumeDisappearsAfterWalk. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #94 corrects the test's injected failure position to the final validation call.

## Commit #94 — fail the index-scan test at the post-WalkDir validation boundary

- **SHA:** [2c5cfd16588fd027d7491f2ca65d2bf4f215038c](https://github.com/silicon-valley-mafia/TDrive/commit/2c5cfd16588fd027d7491f2ca65d2bf4f215038c)
- **Message/date:** test: fail cache validator at post-walk boundary — Deepesh J, 2026-12-01 22:20:53 UTC.
- **Files:** backend/thumbnail/cache_test.go; two additions and two deletions.
- **Code changes:** Changes TestCacheDoesNotCommitIndexWhenVolumeDisappearsAfterWalk to fail the validator when checks equals baselineChecks rather than baselineChecks+1, and updates its comment to say the guarded scan fails on the final call.
- **Root cause/motivation:** #93's test intended to make the new final post-walk validation fail, but the +1 target did not correspond to that last call in the measured sequence.
- **Status:** **Test trigger correction only.**
- **Classification:** Regression test timing/validator-count correction.
- **Pros/cons:** Aligns the failure with the exact boundary under test. It retains the brittle call-count dependency noted in #93.
- **Tests/validation:** Adjusts one test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #95 configures a BuildKit host-network entitlement for the AppImage smoke build.

## Commit #95 — allow host networking for the AppImage BuildKit build

- **SHA:** [ff67638ef81a6a60022c0fddb1a9258b4bbcb9d3](https://github.com/silicon-valley-mafia/TDrive/commit/ff67638ef81a6a60022c0fddb1a9258b4bbcb9d3)
- **Message/date:** ci: allow host network for AppImage smoke builder — Deepesh J, 2026-12-01 22:23:41 UTC.
- **Files:** .github/workflows/ci.yml; 13 additions and 3 deletions.
- **Code changes:** Replaces docker build with a dedicated `docker buildx` builder named using GITHUB_RUN_ID, permits the `network.host` entitlement via buildkitd flags, installs an EXIT trap to remove the builder, bootstraps BuildKit, and calls `docker buildx build --allow network.host --network host --load`. The Docker image itself is still run with `--network none` for the offline AppImage smoke test.
- **Root cause/motivation:** Docker's ordinary build network setting does not necessarily give the BuildKit container daemon the host route required for apt package installation in the smoke image.
- **Status:** **CI container-network configuration changed.**
- **Classification:** BuildKit builder lifecycle; CI network entitlement.
- **Pros/cons:** Separates build-time package installation networking from the image's offline runtime test, uses a per-run builder name and removes it on shell exit. The workflow grants `network.host` to this specific build; the daemon's network mode is refined in #96.
- **Tests/validation:** Workflow only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #96 sets the BuildKit container's driver network to host so the entitlement has an actual route.

## Commit #96 — connect the AppImage BuildKit daemon container to the host network

- **SHA:** [9a1aee1aa6d1af71e1b6ea3b8862cd62fd60197b](https://github.com/silicon-valley-mafia/TDrive/commit/9a1aee1aa6d1af71e1b6ea3b8862cd62fd60197b)
- **Message/date:** ci: attach AppImage BuildKit to host network — Deepesh J, 2026-12-01 22:24:05 UTC.
- **Files:** .github/workflows/ci.yml; one addition.
- **Code changes:** Adds `--driver-opt network=host` to docker buildx create for the short-lived docker-container builder.
- **Root cause/motivation:** #95 grants the host-network entitlement to the build, but the BuildKit daemon container also needs to run with the host network to reach the mirror in the intended environment.
- **Status:** **CI infrastructure follow-up.**
- **Classification:** BuildKit container networking.
- **Pros/cons:** Aligns the builder daemon's network with the requested build entitlement. It broadens build-time network access for that temporary CI container; the resulting image still runs network-isolated.
- **Tests/validation:** Workflow only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #97 makes photo-backup staging cleanup remove partially-created resource directories if cache-volume validation fails mid-stage.

## Commit #97 — clean photo-backup staging directories on cache-volume loss

- **SHA:** [0bfb31d496e2460a50095fdf0893ab8345fe155e](https://github.com/silicon-valley-mafia/TDrive/commit/0bfb31d496e2460a50095fdf0893ab8345fe155e)
- **Message/date:** fix: clean photo staging on cache volume loss — Deepesh J, 2026-12-01 22:28:31 UTC.
- **Files:** internal/app/photo_backup_staging.go and photo_backup_test.go; 96 additions and 19 deletions.
- **Code changes:** Adds stagePhotoBackupFileWithValidator to inject selected-cache validation. The public stagePhotoBackupFile delegates with datadir.ValidateCacheVolume when a custom cache is configured. After creating the per-resource directory through the pinned root, it captures the created directory FileInfo. A cleanupPinned closure Lstats that name relative to the still-open root and calls Root.RemoveAll only if the entry is still the same directory inode. Every pre-write, post-open, per-write, post-copy, source-identity and over-size failure path after directory creation now calls cleanupPinned, rather than re-resolving cleanup through a pathname that may point at the mount-point replacement. Adds TestStagePhotoBackupFileCleansStagingDirectoryOnVolumeLoss for failures at two validation positions.
- **Root cause/motivation:** #16/#17 pinned staging creation but later error paths used the ordinary path cleanup helper, which can refuse cleanup after volume identity changes; a newly-created resource directory could remain on the selected root after an early failure.
- **Status:** **Photo-backup error-path cleanup now targets the exact created staging directory through the opened root.**
- **Classification:** Photo-backup temp lifecycle; volume-loss cleanup; directory inode identity.
- **Pros/cons:** Cleans only the same directory inode created by this invocation and avoids resolving the stale mount path after unmount. Cleanup errors remain ignored by the callback; if the opened-root RemoveAll fails, retained data may remain for later cleanup. The successful returned cleanup callback still uses removePhotoBackupCachePath, so success-path cleanup follows the separate validator/ownership path.
- **Tests/validation:** Adds TestStagePhotoBackupFileCleansStagingDirectoryOnVolumeLoss with two injected validation failure points. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #98 removes the obsolete touchLocked helper now superseded by generation-aware touchIfCurrentLocked.

## Commit #98 — remove the obsolete unconditional LRU touch helper

- **SHA:** [5ba400b0bca9430c7f133552566404dc5861766e](https://github.com/silicon-valley-mafia/TDrive/commit/5ba400b0bca9430c7f133552566404dc5861766e)
- **Message/date:** chore: remove obsolete thumbnail cache touch helper — Deepesh J, 2026-12-01 22:29:22 UTC.
- **Files:** backend/thumbnail/cache.go; 11 deletions.
- **Code changes:** Removes touchLocked(name, now), the old unconditional LRU recency updater. Reads now use touchIfCurrentLocked, which requires the captured list element and FileInfo to still identify the indexed file generation.
- **Root cause/motivation:** After #92, the prior helper had no valid call sites and could encourage future code to update recency without proving generation identity.
- **Status:** **Dead-code removal.**
- **Classification:** Thumbnail cache cleanup; concurrency invariant enforcement.
- **Pros/cons:** Removes an unsafe/obsolete API that could bypass the generation-aware check. No runtime change for existing callers.
- **Tests/validation:** No tests changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #99 adds cache storage tests to each native desktop runner; #100 later removes this new step without an explanation in its diff.

## Commit #99 — run datadir and thumbnail tests on all native desktop CI runners

- **SHA:** [67c73a7b905ff2f806cb1a81a685c9882771abfa](https://github.com/silicon-valley-mafia/TDrive/commit/67c73a7b905ff2f806cb1a81a685c9882771abfa)
- **Message/date:** ci: run cache storage tests across desktop OSes — Deepesh J, 2026-12-01 23:07:42 UTC.
- **Files:** .github/workflows/ci.yml; five additions.
- **Code changes:** Adds a step to the Wails build matrix (Linux, Windows and macOS runners) that runs `go test -count=1 ./backend/datadir ./backend/thumbnail`, with a comment that os.Root and platform-specific filesystem semantics justify native execution rather than relying only on Linux/cross-compilation.
- **Root cause/motivation:** The cache implementation depends on platform-specific opened-root, rename, symlink and filesystem behavior, so the cache package tests should run on each desktop runner.
- **Status:** **CI coverage expansion.**
- **Classification:** Native cross-platform Go test coverage.
- **Pros/cons:** Would exercise datadir and thumbnail behavior on Linux, Windows and macOS natively as part of each Wails build. It adds work to each matrix job and may reveal platform-specific skips/failures that Linux-only tests miss.
- **Tests/validation:** Adds the native test step but has no workflow result attached to this commit. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #100 removes this entire step while adding relative cache-preference rejection; the diff does not explain the rollback, so the coverage loss remains an open CI-review question.

## Commit #100 — reject relative cache-location preference paths and remove the native cache-test matrix step

- **SHA:** [1ca1b5f0cea71dc699366c14980ca63f3a04b8df](https://github.com/silicon-valley-mafia/TDrive/commit/1ca1b5f0cea71dc699366c14980ca63f3a04b8df)
- **Message/date:** fix: reject relative cache location preferences — Deepesh J, 2026-12-01 23:09:35 UTC.
- **Files:** .github/workflows/ci.yml and backend/datadir/cache_location.go/datadir_test.go; 47 additions and 5 deletions overall.
- **Code changes:** LoadCustomCacheLocation now requires saved.Base to satisfy filepath.IsAbs before converting/canonicalizing it. A relative preference fails closed by installing the unusable cache override at the preference-file path and returns an explicit error, rather than resolving the relative path against the GUI or CLI process working directory. Adds TestLoadCustomCacheLocationRejectsRelativeBase, creating a relative test directory, persisting it, and checking that the loader returns the absolute-path error, keeps the fail-closed override, does not enable a cache root and does not create a cache child under that relative directory. The workflow patch simultaneously removes the `go test -count=1 ./backend/datadir ./backend/thumbnail` step added in #99 from the Linux/Windows/macOS Wails build matrix.
- **Root cause/motivation:** GUI and CLI daemon can have different working directories; a relative saved cache path could therefore resolve to different volumes depending on which process loads it. The UI is expected to persist a canonical absolute path. The CI test-step deletion has no explanation in this commit subject/body/diff beyond being bundled with the cache preference fix.
- **Status:** **Relative cache preferences now fail closed. CI coverage is reduced relative to #99.**
- **Classification:** Startup preference validation; path determinism; CI coverage rollback.
- **Pros/cons:** Prevents process-working-directory ambiguity and keeps the invalid preference from silently selecting another cache. However, it removes the cross-platform native cache-storage test step that had just been added; without a stated rationale or equivalent job elsewhere, Windows/macOS execution of datadir and thumbnail tests is no longer guaranteed by this Wails matrix change. The workflow and product behavior changes are logically separate and bundled in one commit.
- **Tests/validation:** Adds TestLoadCustomCacheLocationRejectsRelativeBase. Exact-SHA check-runs query returned zero runs. CI rollback should be confirmed against the rest of the workflow before assuming no other native cache-test job exists.
- **Follow-up:** Continue with #101; maintain absolute-path-only cache preference semantics and resolve whether native datadir/thumbnail tests still run on all desktop OSes after the #99/#100 workflow changes.


## Commit #101 — restore native cache tests across desktop platforms

- **SHA:** [d7bb8a029745b5ae7310642f3abbf76840cc8a9b](https://github.com/silicon-valley-mafia/TDrive/commit/d7bb8a029745b5ae7310642f3abbf76840cc8a9b)
- **Message/date:** ci: preserve native cache tests across desktop platforms — Deepesh J, 2026-12-01 23:10:01 UTC.
- **Files:** .github/workflows/ci.yml; five additions.
- **Code changes:** Re-adds the `go test -count=1 ./backend/datadir ./backend/thumbnail` step to the Linux/Windows/macOS Wails build matrix, with the same explanatory note that cache storage uses os.Root and platform-specific filesystem behavior.
- **Root cause/motivation:** #100 removed the native cache test step that #99 had just introduced. This commit restores it so the custom-cache and thumbnail filesystem tests continue to execute on the native desktop runners.
- **Status:** **CI coverage restored after an unexplained rollback.**
- **Classification:** CI matrix coverage; filesystem portability tests.
- **Pros/cons:** Restores intended native OS coverage for datadir and thumbnail tests. The reason #100 removed the step is still not recorded, so the #99/#100 rollback should remain in the audit history.
- **Tests/validation:** Workflow configuration only; exact-SHA check-runs query returned zero runs. The step's presence does not establish that it subsequently passed.
- **Follow-up:** #102 adds/adjusts Windows cache path and permission expectations so the native test step can run on Windows.

## Commit #102 — add Windows cache-location coverage and accommodate filesystem semantics

- **SHA:** [58f396bcc3c2133145e41c1976dae7a97befc1d7](https://github.com/silicon-valley-mafia/TDrive/commit/58f396bcc3c2133145e41c1976dae7a97befc1d7)
- **Message/date:** test: cover Windows cache paths and filesystem semantics — Deepesh J, 2026-12-01 23:17:23 UTC.
- **Files:** backend/datadir/datadir_test.go and backend/thumbnail/cache_test.go; 47 additions and 2 deletions.
- **Code changes:** Adds TestLoadCustomCacheLocationOverridesWindowsLocalAppData, which sets AppData, LocalAppData and a selected cache base separately. It requires persistent TDrive configuration to remain under roaming AppData, cache data to use the selected volume's TDrive child, and the LocalAppData default cache not to be created. Marks the directory-rename/cache-root replacement tests as Windows skips because Windows does not permit renaming an opened directory handle. Thumbnail private directory/file permission assertions are skipped on Windows, where Unix permission bits do not provide the same semantics.
- **Root cause/motivation:** Native Windows cache tests were being enabled by #101, but some existing path-replacement tests rely on renaming open directory handles and some permission-mode assertions are not portable to Windows.
- **Status:** **Windows-specific path behavior covered; platform-specific unsupported assertions skipped.**
- **Classification:** Windows filesystem tests; path semantics; permission portability.
- **Pros/cons:** Explicitly checks that selected cache storage overrides LOCALAPPDATA while durable configuration remains in APPDATA. Skips tests whose underlying operations are unsupported rather than presenting them as passes; Windows therefore still lacks those exact opened-directory rename/Unix-mode assertions.
- **Tests/validation:** Adds TestLoadCustomCacheLocationOverridesWindowsLocalAppData and adjusts Windows skips/permission checks. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #103 compares path identity using SameFile rather than string equality, which is needed for canonicalized Windows paths.

## Commit #103 — compare selected Windows cache paths by filesystem identity

- **SHA:** [2e0ef0b3d0036043f71e737a3e3880b37e8637b2](https://github.com/silicon-valley-mafia/TDrive/commit/2e0ef0b3d0036043f71e737a3e3880b37e8637b2)
- **Message/date:** test: compare Windows cache path identity — Deepesh J, 2026-12-01 23:21:19 UTC.
- **Files:** backend/datadir/datadir_test.go; 11 additions and 2 deletions.
- **Code changes:** Replaces the Windows LocalAppData test's exact string comparison of CacheDir and selectedCache/TDrive with os.Stat on each path followed by os.SameFile.
- **Root cause/motivation:** Windows can return canonicalized or differently spelled but filesystem-equivalent paths; comparing path strings can reject the correct selected cache directory.
- **Status:** **Test portability correction only.**
- **Classification:** Windows path identity; test normalization.
- **Pros/cons:** Tests the filesystem object rather than a particular path spelling. It assumes both paths exist and are stat-able, which the fixture establishes.
- **Tests/validation:** Adjusts TestLoadCustomCacheLocationOverridesWindowsLocalAppData; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #104 adds a distinct disabled state when the persistent cache preference root itself cannot be resolved.

## Commit #104 — disable cache access when the persistent preference root is unavailable

- **SHA:** [65ae5cfd5e5b898177d04ce1ad5244620638ccdc](https://github.com/silicon-valley-mafia/TDrive/commit/65ae5cfd5e5b898177d04ce1ad5244620638ccdc)
- **Message/date:** fix: disable cache when preference root is unavailable — Deepesh J, 2026-12-01 23:29:03 UTC.
- **Files:** backend/datadir/cache_location.go, datadir.go and datadir_test.go; 75 additions and 9 deletions.
- **Code changes:** Introduces ErrCacheUnavailable and a `cacheUnavailable` state in datadir. SetCacheUnavailable clears the resolved override/marker but sets a flag that makes CustomCacheConfigured true and causes CacheDir/ValidateCacheVolume to return ErrCacheUnavailable rather than use os.UserCacheDir. LoadCustomCacheLocation now calls SetCacheUnavailable if the persistent preference directory cannot be resolved, if persistent application-data path resolution fails, or if the selected cache path overlaps or resolves through a symlink into persistent data. The new test makes the persistent config root a file, then verifies the loader disables cache operations and does not create the default OS cache directory.
- **Root cause/motivation:** Clearing the override with SetCache("") made an unsafe/unreadable cache preference indistinguishable from “no custom cache selected,” allowing the GUI or CLI daemon to silently fall back to the default cache volume even though a different location might have been selected previously.
- **Status:** **Explicit fail-closed disabled state introduced.** #105–#108 propagate it through app and file operations.
- **Classification:** Cache preference failure state; startup safety; default-volume fallback prevention.
- **Pros/cons:** Distinguishes normal default-cache use from “cache is disabled because preference cannot be trusted.” Cache-dependent work now fails instead of writing somewhere else. `CacheBase()` is empty in both default-cache and disabled states, so callers must consult CustomCacheConfigured or the later CacheOverrideConfigured helper to distinguish those states.
- **Tests/validation:** Adds TestLoadCustomCacheLocationDisablesCacheWhenPreferenceDirectoryIsUnavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #105 makes the GUI thumbnail-cache path honor the disabled state; #106 prevents upload staging from falling back to source-local temp storage.

## Commit #105 — keep thumbnail cache disabled after unsafe cache-preference errors

- **SHA:** [e311f71c00b2838d8fd1e6cc57901da71801a317](https://github.com/silicon-valley-mafia/TDrive/commit/e311f71c00b2838d8fd1e6cc57901da71801a317)
- **Message/date:** fix: keep thumbnail cache disabled on preference errors — Deepesh J, 2026-12-01 23:29:27 UTC.
- **Files:** internal/app/cache_location.go, cache_location_test.go and media.go; 11 additions and 2 deletions.
- **Code changes:** On errUnsafeCacheLocation, loadCacheLocation now calls datadir.SetCacheUnavailable rather than SetCache(""). thumbnailCacheDir uses CustomCacheConfigured to decide whether a CacheDir failure should fall back to a temp directory; the disabled state now counts as a configured/fail-closed preference and returns no thumbnail cache path. Adds TestThumbnailCacheDoesNotFallbackWhenPreferenceDirectoryIsUnavailable.
- **Root cause/motivation:** #104 adds the disabled state in datadir, but the GUI App loader and thumbnail-cache path still cleared the cache override or fell back to temp storage when an unsafe persisted selection was detected.
- **Status:** **GUI and thumbnail consumer now respect disabled cache state.**
- **Classification:** App startup preference handling; thumbnail cache fallback prevention.
- **Pros/cons:** Avoids writing thumbnail data into an alternate temporary or OS-default location while the saved preference cannot be trusted. It relies on CustomCacheConfigured now meaning both marker-backed custom selection and fail-closed disabled; #109 later introduces CacheOverrideConfigured for explicit platform-owned overrides as a separate concept.
- **Tests/validation:** Adds TestThumbnailCacheDoesNotFallbackWhenPreferenceDirectoryIsUnavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #106 changes file staging to use cache whenever any explicit override/disabled state is active.

## Commit #106 — keep upload staging fail-closed when cache preference cannot be resolved

- **SHA:** [caab7437c81d0c57bbfb876225b6d668c288fed1](https://github.com/silicon-valley-mafia/TDrive/commit/caab7437c81d0c57bbfb876225b6d668c288fed1)
- **Message/date:** fix: keep upload staging fail-closed without cache preference — Deepesh J, 2026-12-01 23:29:52 UTC.
- **Files:** backend/services/file/service.go, service_cache_location_test.go and docs/architecture/cache-storage.md; 25 additions and 1 deletion.
- **Code changes:** createTempWithFallback now checks CustomCacheConfigured instead of CacheBase()!=empty. A fail-closed disabled state therefore routes cache-owned staging through CreateCacheTemp (which returns ErrCacheUnavailable) instead of silently creating an upload temp beside the source. Adds TestCreateTempWithFallbackDoesNotUseSourceWhenCachePreferenceIsUnavailable. Docs state that a missing/unreadable persistent preference disables cache-dependent uploads and automatic updates until the preference can be read again.
- **Root cause/motivation:** After #104, CacheBase is deliberately empty while disabled. The old `CacheBase() != ""` test therefore treated disabled as ordinary default/absent selection and allowed a source-local fallback that bypassed the user's unresolved custom-cache choice.
- **Status:** **Upload temp creation no longer bypasses unavailable cache preferences.**
- **Classification:** Upload staging policy; preference failure propagation; docs.
- **Pros/cons:** Keeps cache-backed upload staging disabled instead of using an unrequested source-local volume. External sources can still be opened through the ordinary source path, but staging cannot proceed if cache preference is disabled.
- **Tests/validation:** Adds TestCreateTempWithFallbackDoesNotUseSourceWhenCachePreferenceIsUnavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #107 updates preference tests to assert that overlap/symlink hazards leave the disabled flag active.

## Commit #107 — assert unsafe cache preferences remain explicitly disabled

- **SHA:** [35c24953335dd3ba25eef296ac701e6022bc8850](https://github.com/silicon-valley-mafia/TDrive/commit/35c24953335dd3ba25eef296ac701e6022bc8850)
- **Message/date:** test: assert unsafe cache preferences stay disabled — Deepesh J, 2026-12-01 23:31:27 UTC.
- **Files:** backend/datadir/datadir_test.go and internal/app/cache_location_test.go; 20 additions and 8 deletions.
- **Code changes:** Updates the persistent-data overlap and cache-child-symlink-into-persistent-data tests. Instead of expecting CustomCacheConfigured false after rejection, they now require it true, CacheBase empty and CacheDir returning ErrCacheUnavailable in both shared datadir and GUI App tests.
- **Root cause/motivation:** #104/#105 changed the semantics of unsafe preference rejection from clearing the override to an explicit disabled state; the prior tests still encoded the unsafe fallback behavior.
- **Status:** **Test expectation correction for fail-closed semantics.**
- **Classification:** Regression-test update; cache preference safety.
- **Pros/cons:** Ensures invalid overlap/symlink settings cannot be mistaken for an absent preference. No product implementation change.
- **Tests/validation:** Updates TestLoadCustomCacheLocationRejectsPersistentDataOverlap, TestLoadCustomCacheLocationRejectsCacheSymlinkIntoPersistentData and matching App tests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #108 propagates the disabled state into cache-owned open and temp-removal APIs.

## Commit #108 — do not resolve the default cache when the preference is unavailable

- **SHA:** [b12aee1d1a1cc786e7a249ad36d52eeda19a8395](https://github.com/silicon-valley-mafia/TDrive/commit/b12aee1d1a1cc786e7a249ad36d52eeda19a8395)
- **Message/date:** fix: stop resolving default cache when preference is unavailable — Deepesh J, 2026-12-01 23:33:45 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 78 additions and 2 deletions.
- **Code changes:** OpenCacheFile now checks cacheUnavailable before reading CacheBase/os.UserCacheDir; when disabled it returns ErrPathOutsideCache so a caller may still classify/open a genuinely external source without resolving a default cache. relativeToCacheDir returns “not owned” while cache root is unknown. RemoveTempFile closes the descriptor but refuses to resolve/unlink its pathname while cacheUnavailable is true, returning ErrCacheUnavailable and leaving the temp untouched because its ownership cannot safely be classified. Adds tests that OpenCacheFile does not open a file under the OS default cache while disabled and RemoveTempFile leaves an owned temp in place if the cache preference cannot be resolved.
- **Root cause/motivation:** #104–#106 disabled CacheDir, but cache-owned open/cleanup helpers could still call CacheBase and resolve os.UserCacheDir, accidentally opening or unlinking files using a default volume after the selected cache preference became unknown.
- **Status:** **Cache ownership and cleanup now fail closed when the preference root is unavailable.**
- **Classification:** Cache source ownership; safe cleanup; fallback prevention.
- **Pros/cons:** Prevents unverified default-root access. It deliberately leaves temp files when ownership cannot be determined; this avoids deleting the wrong file but can leave disk residue requiring recovery after the preference becomes available again.
- **Tests/validation:** Adds TestOpenCacheFileDoesNotUseDefaultCacheWhenPreferenceIsUnavailable and TestRemoveTempFileLeavesFileWhenCachePreferenceIsUnavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #109 separates marker-backed custom-cache validation from any explicit cache override, including platform-owned SetCache roots.

## Commit #109 — distinguish explicit cache overrides from removable-volume selections

- **SHA:** [9c76e1a960f636dc33d2ac45b39ab6538cb3ce54](https://github.com/silicon-valley-mafia/TDrive/commit/9c76e1a960f636dc33d2ac45b39ab6538cb3ce54)
- **Message/date:** fix: honor explicit platform cache overrides — Deepesh J, 2026-12-01 23:35:31 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/service.go; internal/app/media.go; 25 additions and 9 deletions.
- **Code changes:** Adds CacheOverrideConfigured, true when a cache override is set or cache access is deliberately disabled, and false only when the OS default is active. CustomCacheConfigured retains the narrower meaning: marker-backed custom-volume validation or disabled state. Updates createTempWithFallback and thumbnailCacheDir to use CacheOverrideConfigured so an explicit platform-owned SetCache (for example mobile app-private cache) is honored, while marker-backed selections and fail-closed state remain protected. Tests distinguish default cache, platform SetCache override, marker-backed custom cache and disabled cache.
- **Root cause/motivation:** After #104/#106, CustomCacheConfigured had grown to signal removable-volume validation and disabled preference, but it remained false for platform-owned SetCache overrides. The upload temp and thumbnail path fallback logic therefore treated explicit platform cache roots as if the OS default were active.
- **Status:** **Cache state predicates clarified and consumers corrected.**
- **Classification:** Cache configuration API; platform compatibility; fail-closed state separation.
- **Pros/cons:** Separates “requires removable-volume marker validation” from “any explicit override is active.” Prevents Android/iOS or other platform cache overrides from being bypassed by source-local or temporary fallback logic. Callers must choose the correct predicate: CustomCacheConfigured for marker validation, CacheOverrideConfigured for selecting an explicit root.
- **Tests/validation:** Extends TestCustomCacheConfiguredDistinguishesPlatformOverrides across default, platform override, custom marker and disabled states. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #110 repairs video-thumbnail workspace lifetime when another process removes its temp directory.

## Commit #110 — recreate a removed video-thumbnail workspace and guard cleanup by directory identity

- **SHA:** [78e71fdebb93cce528808194a267a2ee8d6ba606](https://github.com/silicon-valley-mafia/TDrive/commit/78e71fdebb93cce528808194a267a2ee8d6ba606)
- **Message/date:** fix: recreate removed video thumbnail workspaces — Deepesh J, 2026-12-01 23:37:49 UTC.
- **Files:** backend/media/video_thumbnails.go and video_thumbnails_test.go; 85 additions and 20 deletions.
- **Code changes:** Stores dirInfo with the video-thumbnail temp workspace. ensureDir loops: if a cached path exists, Lstats it and returns only if it is still a directory and SameFile with the stored identity; otherwise clears the stale path/info under the mutex and retries creation. Newly-created temp directories are immediately Lstatted, require a real directory and store that identity when installed as the current workspace. If another goroutine already installed a workspace, the redundant newly-created one is deleted through removeVideoThumbnailDirIfSame. Close captures path+identity, clears state and calls the same helper, which only RemoveAlls if the path still identifies the expected directory inode. Adds TestVideoThumbnailerRecreatesWorkspaceRemovedByAnotherProcess.
- **Root cause/motivation:** Another process or cleanup path can remove the video-thumbnail temp directory while the thumbnailer still holds its path string. The previous ensureDir returned that stale pathname indefinitely, and Close could later delete an unrelated replacement directory at the same path.
- **Status:** **Workspace self-recovery and inode-checked cleanup added.**
- **Classification:** Video thumbnail workspace lifecycle; temp directory identity; external cleanup recovery.
- **Pros/cons:** Detects stale paths and recreates the workspace, and prevents Close from intentionally deleting a different directory generation. The helper still performs Lstat/SameFile then path-based RemoveAll, leaving a possible replacement window between the check and deletion; an opened-root relative RemoveAll would close that final race. It also relies on identity checks while the workspace path is shared between producer/Close goroutines, so the stored path/FileInfo must be captured consistently.
- **Tests/validation:** Adds TestVideoThumbnailerRecreatesWorkspaceRemovedByAnotherProcess. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue with #111; recheck cacheUnavailable and explicit override semantics across CLI, media, file staging and platform-owned cache initializers.


## Commit #111 — include media workspace tests in the native desktop CI matrix

- **SHA:** [9c7835cb1e60992b335762785f3bbfff031f490e](https://github.com/silicon-valley-mafia/TDrive/commit/9c7835cb1e60992b335762785f3bbfff031f490e)
- **Message/date:** ci: test media workspaces on desktop platforms — Deepesh J, 2026-12-01 23:43:10 UTC.
- **Files:** .github/workflows/ci.yml; two additions and two deletions.
- **Code changes:** Extends the native Wails build-matrix Go test step from ./backend/datadir and ./backend/thumbnail to include ./backend/media. The job runs on Linux, Windows and macOS, so video-thumbnail workspace lifecycle tests are also exercised natively.
- **Root cause/motivation:** #110 introduced cross-process removal/recreation behavior for video-thumbnail temp workspaces, whose filesystem semantics are platform-dependent like the custom cache.
- **Status:** **CI package coverage expansion.**
- **Classification:** Native Go tests; cross-platform media workspace lifecycle.
- **Pros/cons:** Expands native coverage to the package containing the new workspace identity/recreation code. Increases per-platform Wails job duration; Windows platform skips still need to be interpreted as skipped cases, not proof of those exact operations.
- **Tests/validation:** Adds ./backend/media to the CI command; no workflow outcome returned for this exact SHA (zero check runs).
- **Follow-up:** #112 documents Windows profile/environment boundaries after cache selection was separated from persistent config.

## Commit #112 — document Windows persistent-profile and cache-root boundaries

- **SHA:** [469c74a8498a7e499457d486038eb8f2fd216e7a](https://github.com/silicon-valley-mafia/TDrive/commit/469c74a8498a7e499457d486038eb8f2fd216e7a)
- **Message/date:** docs: clarify Windows cache profile boundaries — Deepesh J, 2026-12-01 23:43:57 UTC.
- **Files:** docs/architecture/cache-storage.md; 25 additions.
- **Code changes:** Adds a Windows profile/process-boundary section. `%APPDATA%` supplies persistent TDrive configuration and therefore the cache-location preference; `%LOCALAPPDATA%` supplies Go's default cache. The GUI-launched daemon inherits the GUI environment and loads the same preference. A separately launched process with a different APPDATA gets a different TDrive config/profile; without a preference it uses the default LOCALAPPDATA cache. If both profiles share LOCALAPPDATA, they may still share disposable cache files even though persistent data and process-lock paths differ. Launchers that require isolation should separate both roots. The text reiterates that an unreadable persistent preference disables cache-dependent operations rather than silently falling back.
- **Root cause/motivation:** The newly shared GUI/CLI preference loader exposes the distinction between Windows config and cache environment roots; a multi-profile or service launcher could otherwise assume APPDATA also controls cache location.
- **Status:** **Architecture documentation only.**
- **Classification:** Windows environment/profile semantics; cache storage documentation.
- **Pros/cons:** Clarifies that parent environment is inherited at process launch and a child process cannot change its parent's environment. Calls out the subtle case where separate persistent profiles still share LOCALAPPDATA cache storage. Does not implement profile isolation automatically.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #113 makes the video-thumbnail workspace replacement test portable to filesystems that reuse an inode after deletion.

## Commit #113 — stop requiring a newly recreated thumbnail workspace to have a different inode

- **SHA:** [25446536e2303599a8bdcfddc2e110f400292135](https://github.com/silicon-valley-mafia/TDrive/commit/25446536e2303599a8bdcfddc2e110f400292135)
- **Message/date:** test: allow filesystem inode reuse for thumbnail workspace — Deepesh J, 2026-12-01 23:46:30 UTC.
- **Files:** backend/media/video_thumbnails_test.go; seven deletions.
- **Code changes:** Removes the test's initial os.Lstat/FileInfo capture and the final os.SameFile assertion after the workspace is removed and recreated. The test still requires ensureDir to return a different path and confirms that the replacement path exists as a directory.
- **Root cause/motivation:** A filesystem may legally reuse an inode number immediately after the old directory is deleted; requiring SameFile to be false can therefore make the recreation test flaky or invalid on filesystems with inode reuse.
- **Status:** **Test oracle portability correction.** Production workspace identity logic is unchanged.
- **Classification:** Filesystem test portability; inode reuse.
- **Pros/cons:** Removes an invalid assumption about inode allocation. It no longer independently asserts that the new directory has a different inode; instead the test validates path recreation and the production code's Lstat/expected identity checks.
- **Tests/validation:** Updates TestVideoThumbnailerRecreatesWorkspaceRemovedByAnotherProcess; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #114 disables disk thumbnail caching when even the OS-default cache root cannot be resolved.

## Commit #114 — disable disk thumbnails when the default cache root is unavailable

- **SHA:** [cd0bed7524bb4677d33b8d5dc20999c46d9905ea](https://github.com/silicon-valley-mafia/TDrive/commit/cd0bed7524bb4677d33b8d5dc20999c46d9905ea)
- **Message/date:** fix: disable thumbnails when default cache is unavailable — Deepesh J, 2026-12-01 23:48:35 UTC.
- **Files:** internal/app/media.go, cache_location_test.go and docs/architecture/cache-storage.md; 27 additions and 7 deletions.
- **Code changes:** thumbnailCacheDir no longer falls back to a shared `os.TempDir()/TDrive` path when datadir.CacheDir returns an error or empty path. It now returns an empty path for all such errors, keeping the disposable disk thumbnail cache disabled whether the selected removable cache or the OS-default cache cannot be resolved. Adds TestThumbnailCacheDisablesDiskCacheWhenDefaultCacheRootIsUnavailable for Windows LocalAppData, Linux XDG_CACHE_HOME and macOS HOME cases; docs clarify the no-temp-spill rule.
- **Root cause/motivation:** The previous fallback to a shared system temp directory could place thumbnail data on a different volume when the OS cache root itself was unavailable, contrary to the fail-closed policy already established for explicit custom-cache selections.
- **Status:** **Disk thumbnail cache now disables instead of spilling to shared temp.**
- **Classification:** Thumbnail cache fallback policy; default cache availability; docs/tests.
- **Pros/cons:** Prevents unexpected writes to a shared temp volume and makes failure behavior consistent. It trades cache hit availability for storage-location certainty; callers must tolerate no disk cache path and use non-disk/disabled behavior.
- **Tests/validation:** Adds TestThumbnailCacheDisablesDiskCacheWhenDefaultCacheRootIsUnavailable, with OS-specific environment setup; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #115 applies persistent-data overlap checks to the OS-default cache path, not only an explicitly selected cache.

## Commit #115 — reject an OS-default cache directory that overlaps persistent TDrive data

- **SHA:** [21ce56cdd06ee5997159bfbe7259a2ab5df8e2b3](https://github.com/silicon-valley-mafia/TDrive/commit/21ce56cdd06ee5997159bfbe7259a2ab5df8e2b3)
- **Message/date:** fix: reject default cache overlap with persistent data — Deepesh J, 2026-12-01 23:55:20 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 101 additions and 1 deletion.
- **Code changes:** CacheDir now calls resolveDefaultCacheDir when no explicit override exists. The helper obtains os.UserCacheDir and the persistent datadir, rejects lexical overlap between the default TDrive cache child and persistent data, resolves the persistent root, and resolves existing cache-base/cache-child symlink aliases before allowing cache creation. The test covers same root, cache nested inside persistent data and persistent data nested inside cache, using Windows APPDATA/LOCALAPPDATA and Linux XDG_CONFIG_HOME/XDG_CACHE_HOME.
- **Root cause/motivation:** #57/#104 protect an explicit custom cache from overlapping persistent data, but the OS-default cache could also overlap when a launcher or service manager set Windows APPDATA and LOCALAPPDATA to the same/nested paths or Linux XDG roots to overlapping directories.
- **Status:** **Default cache now subject to persistent-data separation checks.**
- **Classification:** Default cache path validation; durable-vs-disposable data separation.
- **Pros/cons:** Applies the same separation principle to the default cache instead of assuming OS-provided roots are always independent. At this revision, EvalSymlinks is attempted on the cache base and child only if they already exist; a missing final cache child beneath an existing symlink/junction may evade the check. #116 handles existing symlinked prefixes even when descendants are missing.
- **Tests/validation:** Adds TestDefaultCacheDirRejectsPersistentDataOverlap with same/nested cases on Windows and Linux. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #116 resolves the longest existing prefix so missing child components below a symlink/junction are still checked.

## Commit #116 — detect default-cache overlap through a symlinked parent with missing descendants

- **SHA:** [b9a6a68090b4358605966b9d0e7e66d8269a93dd](https://github.com/silicon-valley-mafia/TDrive/commit/b9a6a68090b4358605966b9d0e7e66d8269a93dd)
- **Message/date:** fix: detect cache overlap through missing symlink parents — Deepesh J, 2026-12-01 23:56:20 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 69 additions and 16 deletions.
- **Code changes:** Adds resolveExistingPath(path): makes the path absolute, then repeatedly calls EvalSymlinks while walking to the longest existing ancestor. Missing path components are collected and appended to the resolved ancestor in reverse order. resolveDefaultCacheDir uses this for the TDrive default cache child and rejects lexical/canonical overlap with persistent data before any directory creation. Adds TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData, which places XDG_CACHE_HOME under a symlink into the persistent data tree while the final cache path does not yet exist; CacheDir must reject it and never create the missing child.
- **Root cause/motivation:** #115 could canonicalize a complete cache root only when it existed. A symlinked/junction parent into persistent data followed by a not-yet-created child caused EvalSymlinks on the full cache path to fail with ENOENT and the overlap might not be detected before MkdirAll.
- **Status:** **Default cache overlap detection now handles missing descendant components.**
- **Classification:** Symlink/junction canonicalization; path-prefix resolution; persistent-data protection.
- **Pros/cons:** Resolves the longest existing prefix and reattaches missing suffixes, catching a symlinked parent even when the eventual child is absent. It treats errors other than ENOENT as fatal rather than bypassing the check; broken symlink and platform-specific junction semantics should remain covered independently.
- **Tests/validation:** Adds TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData; Windows skip because symlink creation may require elevated privileges. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #117 corrects the test target to point its cache symlink at the actual persistent TDrive data directory, not merely the parent base.

## Commit #117 — target the actual persistent data directory in the symlink-overlap test

- **SHA:** [bfc832a1d564906dc23dd727debf2d4dc6ed9c77](https://github.com/silicon-valley-mafia/TDrive/commit/bfc832a1d564906dc23dd727debf2d4dc6ed9c77)
- **Message/date:** test: target cache symlink into persistent data — Deepesh J, 2026-12-01 23:56:43 UTC.
- **Files:** backend/datadir/datadir_test.go; five additions and six deletions.
- **Code changes:** Changes the symlink fixture in TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData to set XDG_CONFIG_HOME first, resolve `dataDir := Dir()`, and make the cache-parent symlink point to that actual persistent TDrive directory. Previously it pointed at the XDG config base parent, which was not the exact target the new overlap check was intended to protect.
- **Root cause/motivation:** The #116 test fixture's symlink target was one directory level above the actual persistent TDrive data root, weakening the specificity of the regression.
- **Status:** **Test fixture precision correction only.**
- **Classification:** Symlink overlap test setup.
- **Pros/cons:** Ensures the symlink resolves directly into the persistent application-data directory under test. No product behavior changes.
- **Tests/validation:** Updates the existing symlink-overlap test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #118 separates Windows auth-test config and cache roots and adds auth logout tests to the native desktop matrix.

## Commit #118 — isolate Windows auth config/cache test roots and run auth tests natively

- **SHA:** [2da856f8994b92c557f8ad48e97a4bec643505bd](https://github.com/silicon-valley-mafia/TDrive/commit/2da856f8994b92c557f8ad48e97a4bec643505bd)
- **Message/date:** test: isolate Windows config and cache roots — Deepesh J, 2026-12-02 00:45:10 UTC.
- **Files:** .github/workflows/ci.yml and backend/auth/logout_test.go; 13 additions and 11 deletions.
- **Code changes:** Extends the native cache/media test step to run ./backend/auth as well, renaming it “Run native cache, auth logout, and media workspace tests.” In setupConfigDir for auth logout tests, creates separate dataRoot and cacheRoot temp dirs and sets XDG_CONFIG_HOME/HOME/APPDATA to dataRoot and XDG_CACHE_HOME/LOCALAPPDATA to cacheRoot. This avoids triggering the new default-cache-vs-persistent-data overlap guard on Windows, where UserConfigDir resolves from APPDATA and UserCacheDir resolves from LOCALAPPDATA.
- **Root cause/motivation:** The older auth tests set config and cache environment roots to the same temp directory, which was previously tolerated but is now correctly rejected as a durable-data/cache overlap by #115.
- **Status:** **Test fixture correction and native auth coverage expansion.**
- **Classification:** Test environment isolation; native cross-platform Go coverage.
- **Pros/cons:** Reflects the production distinction between durable config and disposable cache and prevents Windows auth tests from failing setup for the newly enforced safety policy. The broader auth test suite is added to each native Wails runner, increasing CI workload.
- **Tests/validation:** Updates setupConfigDir and expands the native matrix command to include ./backend/auth. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #119 prevents updater initialization from using its own fallback cache when datadir rejects the OS-default cache due to overlap.

## Commit #119 — disable updater fallback when the default cache path conflicts with persistent data

- **SHA:** [3db96002d827041aac39dd70a63ba3d3edc569f8](https://github.com/silicon-valley-mafia/TDrive/commit/3db96002d827041aac39dd70a63ba3d3edc569f8)
- **Message/date:** fix: prevent updater cache fallback on path conflicts — Deepesh J, 2026-12-02 00:46:36 UTC.
- **Files:** internal/app/updates.go and updates_test.go; 44 additions and 4 deletions.
- **Code changes:** UpdateService.initUpdater now returns without constructing updater.New on any datadir.CacheDir error, not only when CustomCacheConfigured is true. This ensures updater.New cannot independently resolve os.UserCacheDir after datadir has rejected the OS-default cache as unavailable/overlapping persistent data. Adds TestUpdaterDoesNotFallBackWhenDefaultCacheOverlapsPersistentData with Windows and Linux environment setup, requiring updater service to remain nil and no `updates` directory to be created under persistent data.
- **Root cause/motivation:** #115 makes datadir.CacheDir the policy authority for default cache separation, but initUpdater still allowed updater.New to pick its own OS cache when the datadir lookup failed and no custom marker-backed override was configured.
- **Status:** **Updater no longer bypasses datadir default-cache validation.**
- **Classification:** Updater startup; cache fallback prevention; data separation.
- **Pros/cons:** Makes updater cache ownership consistent with the rest of the app and avoids writes under persistent data when OS config/cache roots overlap. Automatic updates are unavailable until CacheDir succeeds, which is the intended fail-closed result.
- **Tests/validation:** Adds TestUpdaterDoesNotFallBackWhenDefaultCacheOverlapsPersistentData; skips unsupported OS environment setups. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #120 adapts the symlink-overlap regression to macOS's actual UserCacheDir location rather than relying on XDG_CACHE_HOME.

## Commit #120 — exercise the default-cache symlink guard using macOS Library/Caches

- **SHA:** [e16237180ea9c60bf8bcd6d22c3b3bb38da565a1](https://github.com/silicon-valley-mafia/TDrive/commit/e16237180ea9c60bf8bcd6d22c3b3bb38da565a1)
- **Message/date:** test: exercise cache symlink guard on macOS — Deepesh J, 2026-12-02 01:14:06 UTC.
- **Files:** backend/datadir/datadir_test.go; 28 additions and 6 deletions.
- **Code changes:** TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData now limits environment-controlled roots to Linux and macOS. It sets the persistent data base through datadir.Set. On macOS it sets HOME, creates Library and makes `Library/Caches` a symlink into the resolved TDrive persistent data directory, matching Go's actual UserCacheDir behavior. On Linux it retains the XDG_CACHE_HOME symlink case.
- **Root cause/motivation:** macOS ignores XDG_CACHE_HOME for Go's UserCacheDir and uses `$HOME/Library/Caches`; the previous symlink test therefore did not exercise the real default-cache path on Darwin.
- **Status:** **Platform test fidelity correction.**
- **Classification:** macOS filesystem semantics; symlink-overlap regression test.
- **Pros/cons:** Exercises the actual macOS default cache path, not a Linux-specific environment variable that macOS ignores. Tests remain dependent on local symlink privileges and skip where symlink creation is unavailable; they do not prove every APFS/volume configuration.
- **Tests/validation:** Updates TestDefaultCacheDirRejectsMissingChildBelowSymlinkIntoPersistentData. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #121; verify default-cache and custom-cache overlap guards remain aligned across Windows, Linux and macOS.


## Commit #121 — scope native photo-backup staging trust to iOS

- **SHA:** [4393ff2a30af28b4dfa523ac40190beda10d9099](https://github.com/silicon-valley-mafia/TDrive/commit/4393ff2a30af28b4dfa523ac40190beda10d9099)
- **Message/date:** fix: scope native photo staging to iOS — Deepesh J, 2026-12-02 01:15:39 UTC.
- **Files:** backend/auth/logout.go, backend/auth/logout_test.go, internal/app/photo_backup_staging.go and photo_backup_test.go; 84 additions and 9 deletions.
- **Code changes:** The native `TDrivePhotoBackup` staging directory under the OS cache is now considered owned by the native photo-backup bridge only on iOS. `validateNativePhotoBackupPath` still recognizes TDrive's configured cache/photo-backup-stage path generally, but allows the separate OS-cache native location only when runtime.GOOS is iOS. Desktop/non-iOS logout no longer treats a same-named directory under UserCacheDir as native iOS-owned data. Adds tests that a desktop cache directory with the same native name is rejected, and full logout preserves an unrelated system-cache directory on desktop.
- **Root cause/motivation:** The path had been trusted as though all platforms hosted the native iOS Photos bridge. On desktop, an arbitrary directory with that name under the default cache root could be treated as TDrive-owned and deleted during logout.
- **Status:** **Platform-specific ownership validation tightened.**
- **Classification:** Photo-backup staging ownership; logout cleanup; platform boundary.
- **Pros/cons:** Prevents desktop logout from deleting a directory it does not own while preserving the iOS native path. The trust exception is now explicitly tied to runtime.GOOS; any future platform hosting the same native bridge must add a conscious rule and tests.
- **Tests/validation:** Adds TestValidateNativePhotoBackupPathDoesNotTrustDesktopCacheDirectory and expands logout regression coverage. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #122–#125 add Windows case/junction alias coverage to the persistent-data/cache separation guard.

## Commit #122 — test Windows cache path aliases with native environment-variable casing

- **SHA:** [9fc5e746f7801b551099774ed3224c9469c72dea](https://github.com/silicon-valley-mafia/TDrive/commit/9fc5e746f7801b551099774ed3224c9469c72dea)
- **Message/date:** test: cover Windows cache path casing aliases — Deepesh J, 2026-12-02 01:17:07 UTC.
- **Files:** backend/auth/logout_test.go, backend/datadir/datadir_test.go and internal/app/updates_test.go; 32 additions and 13 deletions.
- **Code changes:** Changes Windows test environment setup to use uppercase APPDATA and LOCALAPPDATA keys, matching Windows environment-variable names. Adds TestDefaultCacheDirRejectsCaseInsensitiveWindowsOverlap, setting persistent/cache roots with path spellings that differ by case and requiring the default-cache overlap guard to reject them.
- **Root cause/motivation:** Windows paths and environment variable names are case-insensitive; tests using noncanonical mixed-case variable names or string-based path comparisons could fail to exercise the real Windows resolver behavior.
- **Status:** **Test coverage/fixture correction.** No production change.
- **Classification:** Windows path casing; overlap regression test; fixture portability.
- **Pros/cons:** Makes Windows tests use the actual environment variable spelling and explicitly exercises case-insensitive path overlap. Native Windows execution is still required; the exact-SHA workflow query found no run.
- **Tests/validation:** Adds the case-insensitive overlap test and updates auth/updater fixtures. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #123–#125 cover reparse-point/junction aliases, which are distinct from path casing.

## Commit #123 — test default-cache overlap through a Windows directory junction

- **SHA:** [24587f74c5d80fa6c624ef14b7d63c2e968389ec](https://github.com/silicon-valley-mafia/TDrive/commit/24587f74c5d80fa6c624ef14b7d63c2e968389ec)
- **Message/date:** test: reject Windows cache junction aliases — Deepesh J, 2026-12-02 01:18:48 UTC.
- **Files:** backend/datadir/datadir_test.go; 36 additions.
- **Code changes/tests:** Adds Windows-only TestDefaultCacheDirRejectsMissingChildBelowWindowsJunctionIntoPersistentData. Creates a persistent data directory, makes the default cache path parent a directory junction using `cmd.exe /c mklink /J`, leaves the eventual TDrive cache child missing, and requires CacheDir to reject the overlap without creating that child. Skips where the OS or test environment cannot create junctions.
- **Root cause/motivation:** #116 covers symlinked ancestors on Unix-like systems, but Windows directory junctions/reparse points can produce the same persistent-data overlap even when the final cache child does not exist.
- **Status:** **Windows-specific regression test only.**
- **Classification:** NTFS junction/reparse-point path alias; cache overlap test.
- **Pros/cons:** Tests an actual Windows directory junction rather than only case-insensitive string paths. It is explicitly platform- and privilege-dependent; a skipped test is not evidence that Windows junction behavior passed.
- **Tests/validation:** Adds one Windows-only test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #124 adds custom-cache base and cache-child junction cases.

## Commit #124 — test custom-cache overlap through Windows junctions

- **SHA:** [83b5c8287b3d5d4a886e92fccda1001d042ffa61](https://github.com/silicon-valley-mafia/TDrive/commit/83b5c8287b3d5d4a886e92fccda1001d042ffa61)
- **Message/date:** test: cover Windows cache junction overlaps — Deepesh J, 2026-12-02 01:19:36 UTC.
- **Files:** backend/datadir/datadir_test.go; 76 additions and 6 deletions.
- **Code changes/tests:** Adds a reusable Windows directory-junction fixture and two cases: the selected custom cache base itself is a junction into persistent TDrive data; and the custom cache's TDrive child is a junction into the persistent directory. Both tests require LoadCustomCacheLocation to leave the cache in the explicit disabled state (CustomCacheConfigured true, CacheDir error) and to avoid creating a cache child under persistent data.
- **Root cause/motivation:** Default-cache junction testing alone did not prove the marker-backed custom-cache loader rejects the same aliases in both its base and child paths.
- **Status:** **Additional Windows junction regression coverage.**
- **Classification:** Custom cache validation; Windows junction/reparse-point tests.
- **Pros/cons:** Exercises both directions of custom-cache junction overlap and confirms fail-closed behavior. Tests rely on Windows mklink privileges and skip where junction creation is unavailable.
- **Tests/validation:** Adds two Windows-specific junction tests plus helper. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #125 centralizes and generalizes overlap detection for both symlink and junction aliases.

## Commit #125 — detect cache/persistent-data overlap through Windows junctions and missing path components

- **SHA:** [5d9a37a8dc4a409f33e00fff23d2055479e39e00](https://github.com/silicon-valley-mafia/TDrive/commit/5d9a37a8dc4a409f33e00fff23d2055479e39e00)
- **Message/date:** fix: detect cache overlaps through Windows junctions — Deepesh J, 2026-12-02 01:23:26 UTC.
- **Files:** backend/datadir/cache_location.go and internal/app/photo_backup_staging.go; 93 additions and 12 deletions.
- **Code changes:** Adds exported datadir.PathsOverlap(a,b). It first checks lexical containment in both directions via filepath.Rel and absolute-path checks, then resolves each path's existing ancestors (including junctions) with os.Stat, records their FileInfo identities and missing suffix components, and compares ancestor identities plus suffix overlap. This detects that two different spelled paths share the same directory object even when the final cache child does not yet exist. cacheLocationPathsOverlap delegates to this shared helper. The photo-backup path overlap function is removed and callers use datadir.PathsOverlap instead.
- **Root cause/motivation:** The previous logic duplicated lexical/canonical symlink handling and did not robustly identify Windows directory junction aliases with missing descendants. The same overlap concept was also implemented separately in photo backup, risking policy drift.
- **Status:** **Shared overlap predicate introduced for datadir and photo-backup validation.**
- **Classification:** Path identity; symlink/junction overlap; shared security utility.
- **Pros/cons:** Centralizes lexical overlap and filesystem-identity matching so default/custom cache roots and photo-backup destinations use one policy. It performs ancestor Stat traversal and records identities for each existing prefix; errors other than expected missing components should remain fail-closed. Any future change to symlink/junction semantics should update this shared helper and its platform tests rather than create a second implementation.
- **Tests/validation:** The change relies on #116 and #123/#124's symlink/junction cases; no new tests are added in the two changed files. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #126 isolates default Windows caches by APPDATA profile when multiple persistent profiles share LOCALAPPDATA; #127 ensures cache ownership classification uses the same profile-scoped resolver.

## Commit #126 — isolate Windows default caches across nonstandard APPDATA profiles

- **SHA:** [a75b9abaaaf624ee9b5202009882ab8cb0af51aa](https://github.com/silicon-valley-mafia/TDrive/commit/a75b9abaaaf624ee9b5202009882ab8cb0af51aa)
- **Message/date:** fix: isolate Windows caches across APPDATA profiles — Deepesh J, 2026-12-02 01:46:22 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; backend/updater/cache.go and cache_test.go; docs/architecture/cache-storage.md; 282 additions and 111 deletions.
- **Code changes:** Adds `dataDirectoryPath`, `cacheDirectoryPath` and `defaultCachePath`. On non-Windows, the default remains the ordinary `UserCacheDir()/TDrive`. On Windows the conventional pair (`APPDATA` at the profile's `AppData/Roaming` and `LOCALAPPDATA` at sibling `AppData/Local`) keeps the historic `LOCALAPPDATA/TDrive` path. If APPDATA resolves to a nonstandard profile while LOCALAPPDATA is reused, the effective persistent-data path is lowercased/normalized, hashed with SHA-256 under a versioned domain separator, and the default cache is placed in a deterministic sibling `TDrive-profile-<128-bit hex>` subdirectory under LOCALAPPDATA. If the conventional cache root itself overlaps persistent data, the helper retains that path so the existing overlap guard rejects it rather than masking the bad environment by moving cache elsewhere. `CacheDir`, `OpenCacheFile`, default-cache resolution and cache ownership use the new helpers. Updater `defaultCacheDir` now delegates to `datadir.CacheDir()/updates` and removes its independent UserCacheDir/MkdirTemp fallback.
- **Root cause/motivation:** On Windows, separate TDrive processes may be launched with different APPDATA persistent profiles but the same LOCALAPPDATA cache root. They previously shared `LOCALAPPDATA/TDrive` and could clear or prune each other's cache files during cleanup/update.
- **Status:** **Windows default-cache profile isolation implemented; updater uses central datadir policy.**
- **Classification:** Windows profile namespace; cache ownership; updater cache unification; deterministic path hash.
- **Pros/cons:** Preserves historic paths for the conventional profile while isolating unusual APPDATA profiles sharing LOCALAPPDATA, without hashing usernames or other account material. The normalized lowercase path is intentional for Windows case-insensitive identity. The new namespace depends on a stable APPDATA data path; profile relocation changes the cache location and leaves the former disposable directory behind for later cleanup. Hash prefix is 128 bits, which is ample for directory namespace separation. Updater no longer invents a separate temporary cache when datadir cannot resolve a valid cache.
- **Tests/validation:** Adds Windows-only tests for conventional-path stability, different APPDATA profile isolation (including proof that profile B cleanup does not remove profile A's temp), and case-insensitive hash stability. Reworks updater tests to assert central datadir resolver behavior and fail-closed cache unavailable state. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #127 corrects relativeToCacheDir to use the profile-scoped result, otherwise cache-owned sources can be misclassified when APPDATA is nonstandard.

## Commit #127 — use the profile-scoped cache path for cache ownership checks

- **SHA:** [bdd7cc95f749e16c35733e6532682b474a78848e](https://github.com/silicon-valley-mafia/TDrive/commit/bdd7cc95f749e16c35733e6532682b474a78848e)
- **Message/date:** fix: honor profile cache path in cache ownership checks — Deepesh J, 2026-12-02 01:47:06 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 6 additions and 7 deletions.
- **Code changes:** Removes the manual `base = os.UserCacheDir()` step from relativeToCacheDir when no explicit cache override exists. It now keeps base empty and passes it to cacheDirectoryPath, which applies the same Windows APPDATA profile hash selection used by CacheDir. Extends the Windows profile isolation test: a profile B temp must be owned by profile B's computed cache directory, while profile A's temp must not be claimed by profile B.
- **Root cause/motivation:** #126 introduced profile-specific default roots in cacheDirectoryPath, but relativeToCacheDir expanded the empty base to UserCacheDir first, making the path look explicitly configured and bypassing defaultCachePath's profile namespace. Cache creation and ownership checks could therefore disagree.
- **Status:** **Ownership classification now matches actual profile-scoped cache creation.**
- **Classification:** Cache source ownership; Windows profile isolation consistency.
- **Pros/cons:** Removes a duplicate resolver path and ensures cleanup/ownership sees the same profile cache that CacheDir created. Any cache consumer that manually reconstructs UserCacheDir/TDrive instead of using datadir.cacheDirectoryPath/CacheDir could still diverge.
- **Tests/validation:** Adds ownership assertions for profile A and B temps to TestWindowsDefaultCacheSeparatesDifferentAPPDATAProfiles. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #128 updates auth logout test setup to use datadir.CacheDir, not a reconstructed UserCacheDir path.

## Commit #128 — resolve the logout-test thumbnail cache through datadir

- **SHA:** [d435d74ff4756eda44d0017f240c82ff9324cf6b](https://github.com/silicon-valley-mafia/TDrive/commit/d435d74ff4756eda44d0017f240c82ff9324cf6b)
- **Message/date:** test: resolve logout thumbnail cache through datadir — Deepesh J, 2026-12-02 01:50:52 UTC.
- **Files:** backend/auth/logout_test.go; 7 additions and 5 deletions.
- **Code changes:** setupThumbnailCache now obtains the thumbnail cache root via datadir.CacheDir and appends `thumbnails`, instead of independently joining os.UserCacheDir/TDrive/thumbnails. The shared logout test setup already gives persistent data and cache separate roots so the default overlap policy remains active.
- **Root cause/motivation:** #126 changed Windows default-cache placement for nonstandard APPDATA profiles; the auth logout test hard-coded the old path and would seed/delete a directory that no longer represented the active thumbnail cache.
- **Status:** **Test helper path correction.** No production behavior changed.
- **Classification:** Auth logout test fixture; central cache path resolution.
- **Pros/cons:** Keeps test fixture and cleanup assertions aligned with the production resolver on all supported platforms. No functional downside.
- **Tests/validation:** Updates setupThumbnailCache; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #129 adds private cache-resolution and staging-write diagnostics so Windows profile/copy issues can be distinguished in logs.

## Commit #129 — add cache-resolution and cache-write diagnostics

- **SHA:** [4954dcd016e274f78462ff6f3bae7e333901bc4b](https://github.com/silicon-valley-mafia/TDrive/commit/4954dcd016e274f78462ff6f3bae7e333901bc4b)
- **Message/date:** feat: trace Windows cache resolution and writes — Deepesh J, 2026-12-02 05:07:16 UTC.
- **Files:** backend/daemon/server.go, backend/datadir/datadir.go and tests, backend/services/file/service.go, backend/thumbnail/cache.go, backend/updater/download.go, docs/architecture/cache-storage.md, internal/app/app.go; 234 additions and 26 deletions.
- **Code changes:** Adds TDRIVE_CACHE_TRACE (1/true/yes/on) to enable success-path write telemetry. Adds LogCacheConfiguration(process), invoked by both GUI app startup and CLI daemon startup, reporting process role/PID, OS, cache source, config/cache directories and (on Windows) APPDATA, LOCALAPPDATA, USERPROFILE, TEMP, TMP and XDG_CACHE_HOME. Adds LogCacheWrite for thumbnail cache writes (always logs errors; successful writes only when trace enabled) and LogTempFileWrite/LogStagingWrite to classify writes as TDrive cache, source-local upload fallback or outside cache, reporting component, byte count and cache root without logging file content or source filenames. File-service ciphertext/multipart staging, thumbnail Put and updater partial download paths are instrumented. Architecture docs describe the diagnostics and TDRIVE_CACHE_TRACE setting.
- **Root cause/motivation:** Multiple Windows profiles can share LOCALAPPDATA/TEMP while using different persistent APPDATA roots; when an upload or updater operation writes to the wrong location or fails, the app previously lacked enough private diagnostics to distinguish cache root, process role, source class and byte count.
- **Status:** **Opt-in success tracing and unconditional failure/configuration diagnostics added.**
- **Classification:** Diagnostics/observability; cache source classification; GUI/CLI startup.
- **Pros/cons:** Uses high-level component/storage labels and byte counts rather than logging filenames or file contents; cache write errors are always logged and successful write records require an explicit trace flag. However, LogCacheConfiguration is invoked at every GUI/daemon startup and records full environment/config/cache paths in the private `tdrive-dev.log` even when TDRIVE_CACHE_TRACE is off. Those paths can expose usernames or profile directory layout to anyone with access to that log, so the log's private permissions/retention matter. The first version also logs raw error values in failed write records; PathError can include a full source-local pathname, and #130 changes that to classified error metadata.
- **Tests/validation:** Adds TestLogTempFileWriteDistinguishesCacheAndSourceLocalStaging and Windows-only TestLogCacheConfigurationReportsWindowsEnvironment; call sites added for GUI/daemon startup, file encryption/multipart staging, thumbnail Put and updater download. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #130 sanitizes error logging, categorizes OS temp output, profile-isolates video thumbnail temp directories and logs the Wails WebView2 default profile path separately.

## Commit #130 — isolate video-thumbnail temp cleanup by Windows profile and avoid path leakage in trace errors

- **SHA:** [2d0ad51f496ebfc238951f532f7f328377181d5f](https://github.com/silicon-valley-mafia/TDrive/commit/2d0ad51f496ebfc238951f532f7f328377181d5f)
- **Message/date:** fix: isolate Windows thumbnail temp cleanup by profile — Deepesh J, 2026-12-02 05:23:09 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/media/video_thumbnails.go and tests; backend/thumbnail/poster_desktop.go; docs/architecture/cache-storage.md; 187 additions and 14 deletions.
- **Code changes:** Adds cacheWriteErrorAttrs, which maps common errors to stable classes (short_write, permission_denied, not_found, already_exists, closed, or operation_failed) and records only the error type, never the raw error string. This avoids logging os.PathError values containing private source paths. LogStagingWrite now also classifies generic `os.TempDir` children as `os_temp_dir`, and tests verify a source filename/path and payload are absent from the log. Windows cache source labels distinguish normal LOCALAPPDATA default from hashed profile-scoped default. Startup logging adds the expected Wails WebView2 user-data default under `%APPDATA%/[BinaryName.exe]`. Video-thumbnail workspace names now include a deterministic SHA-256-derived profile prefix from the normalized persistent data directory (case-folded on Windows), then a random suffix. `sweepStaleVideoThumbnailDirs` only scans/removes directories with the current profile's prefix, so one APPDATA profile cannot clean another profile's live/stale session frames when both share TEMP. Video thumbnail frame/workspace and desktop video-poster workspace/frame writes are traced as OS temp staging, not as persistent cache.
- **Root cause/motivation:** #129's raw write error value could stringify a PathError with an absolute source filename, violating the documented no-filenames logging policy. Separately, video thumbnail temp workspaces used a common prefix in shared Windows TEMP; stale cleanup in one profile could remove another profile's temp workspace. Wails also owns a separate WebView2 data profile not moved by TDrive's cache location setting.
- **Status:** **Trace error redaction and per-profile session-temp cleanup added.**
- **Classification:** Diagnostics privacy; Windows profile isolation; media temp lifecycle; Wails WebView profile documentation.
- **Pros/cons:** Error telemetry remains classifiable without including raw error strings or path names. Per-profile prefix means cleanup in one profile no longer matches another profile's workspace. However, startup diagnostics still write full environment/config/cache paths and the expected WebView2 profile location to the private log, so access control/retention remain relevant. Profile prefix is a truncated 64-bit digest; collision is improbable but not mathematically impossible. Temp frame generation and cleanup still use os.TempDir and path-based operations, which is appropriate for session-only plaintext scratch but a separate lifecycle/race boundary from the opened-root cache files.
- **Tests/validation:** Adds TestSweepStaleVideoThumbnailDirsIsolatedByDataProfile and extends logging tests to verify `error_class=permission_denied`, `storage=os_temp_dir` and absence of source filename/payload text; exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #131; audit whether all temp producers/consumers use the profile-specific prefix and sanitized logging consistently, and verify no other cleanup path still sweeps the shared legacy prefix.


## Commit #131 — harden cache trace classification and profile-specific thumbnail cleanup tests

- **SHA:** [2d1b74487c37887222bb54d60af1ee1e168db866](https://github.com/silicon-valley-mafia/TDrive/commit/2d1b74487c37887222bb54d60af1ee1e168db866)
- **Message/date:** test: harden cache tracing and profile cleanup — Deepesh J, 2026-12-02 05:25:18 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; backend/media/video_thumbnails.go and video_thumbnails_test.go; docs/architecture/cache-storage.md; 50 additions and 20 deletions.
- **Code changes:** Expands and formats LogCacheConfiguration/LogCacheWrite attributes, including the expected Wails WebView2 default user-data path. In videoThumbnailer.generate, turns a successful zero-byte ReadFile into an explicit `empty output` error before logging; previously the logger could record it as a successful zero-byte staging write before the later failure branch. The profile-isolation test now checks on Windows that uppercasing the data-profile path does not change the derived temp prefix. Documentation clarifies that unscoped directories from older builds are left for OS temp cleanup rather than swept across profiles.
- **Root cause/motivation:** Strengthen profile hash behavior on case-insensitive Windows and ensure an empty thumbnail frame is logged as a failed write rather than a successful staging operation.
- **Status:** **Test/diagnostic correctness refinement.**
- **Classification:** Cache trace formatting; empty output handling; Windows path normalization; stale temp cleanup documentation.
- **Pros/cons:** Aligns the telemetry with the actual failure and verifies profile-prefix stability when Windows paths differ only by case. Old unscoped temp directories are deliberately not swept by the new per-profile cleanup, leaving their removal to normal OS temp cleanup.
- **Tests/validation:** Extends TestSweepStaleVideoThumbnailDirsIsolatedByDataProfile with Windows case-variant prefix assertion; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #132 adds staging-write telemetry to WebDAV, encryption, rendition and photo-backup operations.

## Commit #132 — trace WebDAV, encryption, rendition and photo-backup staging writes

- **SHA:** [5d57faf64d75a16e7adb7986187f3bfff3c9ca48](https://github.com/silicon-valley-mafia/TDrive/commit/5d57faf64d75a16e7adb7986187f3bfff3c9ca48)
- **Message/date:** feat: trace cache-backed staging writes — Deepesh J, 2026-12-02 05:25:44 UTC.
- **Files:** backend/mountdav/put_body_buffer.go; backend/services/encryption/service.go; backend/services/file/rendition_prepare.go; internal/app/photo_backup_staging.go; 17 additions and 11 deletions.
- **Code changes:** Calls LogTempFileWrite after buffering an unknown-length WebDAV PUT body and rewinding its temp; after encrypting/rewinding ciphertext staging; and from the rendition preparation defer before removing its private source temp. Photo-backup staging now calculates a joined stage error from copy/stat/close/source-stat outcomes and calls LogCacheWrite with component and copied-byte count. Named return values allow the deferred rendition trace to see the final resultErr.
- **Root cause/motivation:** #129 added shared cache/staging telemetry and instrumented selected upload/thumbnail/updater paths, but these other cache-backed write paths were still invisible when diagnosing a failed or misrouted staging operation.
- **Status:** **Additional staging diagnostics wired to existing helpers.**
- **Classification:** Observability; WebDAV staging; encryption temp; rendition temp; photo-backup cache staging.
- **Pros/cons:** Centralizes classification through the datadir logger instead of emitting ad-hoc path-bearing logs; successful writes depend on TDRIVE_CACHE_TRACE while failures remain logged. The deferred rendition helper logs the error result but cleanup still ignores RemoveCacheTemp's own error, so a retained temp due to volume loss may not be separately surfaced.
- **Tests/validation:** No new test files in this commit; tracing is exercised in existing datadir/photo-backup tests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #133 makes profile-isolation test cleanup reliable across both profiles; #134 corrects the OS temp classification code.

## Commit #133 — isolate video-thumbnail test fixture cleanup and fix the WebView path example

- **SHA:** [0fa44c7fd58775a9f9f5ed85f9cd889e08506ab3](https://github.com/silicon-valley-mafia/TDrive/commit/0fa44c7fd58775a9f9f5ed85f9cd889e08506ab3)
- **Message/date:** test: isolate thumbnail workspace cleanup fixtures — Deepesh J, 2026-12-02 05:26:46 UTC.
- **Files:** backend/media/video_thumbnails_test.go and docs/architecture/cache-storage.md; 4 additions and 7 deletions.
- **Code changes:** Converts manual/defer cleanup in TestSweepStaleVideoThumbnailDirsIsolatedByDataProfile to separate t.Cleanup callbacks for datadir.Set reset, profile A workspace and profile B workspace, so all paths are cleaned even when a later fixture step fails. Corrects the Windows WebView2 default path example escaping in the architecture doc from a doubled backslash to a normal path separator.
- **Root cause/motivation:** The profile-isolation test was setting global datadir state for two profiles and only restored/cleaned it in a final defer; fixture failures before that defer setup could leave global state or temp directories behind. The architecture path example also contained an extra escaped slash.
- **Status:** **Test fixture cleanup and documentation correction.**
- **Classification:** Test isolation; shared global cleanup; docs.
- **Pros/cons:** Uses t.Cleanup so every registered resource is released when a test exits; Go executes cleanup in reverse registration order, which keeps profile state available until directory cleanup is complete. No product code changes.
- **Tests/validation:** Updates TestSweepStaleVideoThumbnailDirsIsolatedByDataProfile; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #134 fixes the temp-root classification expression in LogStagingWrite.

## Commit #134 — correct OS temp-directory classification in staging diagnostics

- **SHA:** [10cab8c69ce3561bd3561d053a16580f92e191d7](https://github.com/silicon-valley-mafia/TDrive/commit/10cab8c69ce3561bd3561d053a16580f92e191d7)
- **Message/date:** fix: correct temp directory classification — Deepesh J, 2026-12-02 05:29:14 UTC.
- **Files:** backend/datadir/datadir.go; two additions and two deletions.
- **Code changes:** Replaces an invalid conditional that attempted to receive two return values from os.TempDir with a normal else branch and `filepath.Abs(os.TempDir())`, then checks whether a non-cache staging path is under the OS temp root and labels it `os_temp_dir`.
- **Root cause/motivation:** os.TempDir returns a single string, not `(path,error)`. The previous code did not compile and therefore did not classify generic temp paths correctly.
- **Status:** **Compile correction and classification fix.**
- **Classification:** Go compile fix; staging-storage telemetry.
- **Pros/cons:** Restores valid Go syntax and makes the remaining non-cache staging path classification use the OS temp directory. `os.TempDir` itself does not return an error; filepath.Abs can still fail and in that case the storage label remains the default `outside_cache`.
- **Tests/validation:** No new test in this commit; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #135 instruments archive import and MPV thumbnail workspaces.

## Commit #135 — trace archive extraction and MPV thumbnail workspaces

- **SHA:** [9666b38863c240780fb5abeecd601a5ccdc0494e](https://github.com/silicon-valley-mafia/TDrive/commit/9666b38863c240780fb5abeecd601a5ccdc0494e)
- **Message/date:** chore: trace archive and media temp workspaces — Deepesh J, 2026-12-02 05:45:16 UTC.
- **Files:** backend/media/mpv_thumbnail_session_unix.go and backend/services/file/import.go; 6 additions.
- **Code changes:** Logs MPV thumbnail session directory creation using LogStagingWrite with component `mpv-thumbnail-session`. Logs archive import workspace creation with component `archive-import-workspace`; after copying each archive entry to its actual destination path it logs component `archive-import-extraction`, written byte count and joined copy/close error.
- **Root cause/motivation:** Cache/staging telemetry from #129–#132 did not cover MPV session workspaces or archive extraction, both of which write temporary data outside the persistent cache and can consume disk space.
- **Status:** **Additional media/archive staging observability.**
- **Classification:** MPV temp workspace; archive extraction; byte/error telemetry.
- **Pros/cons:** Reuses the shared privacy-preserving logger instead of logging archive entry names or source paths. The extraction logger runs after each output file closes and reports bytes/error class, but no test is added in this commit to assert that nested archive entries are all correctly classified.
- **Tests/validation:** No new test files; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #136 instruments the updater's verified copy beside the install target.

## Commit #136 — trace the updater's verified install-target handoff

- **SHA:** [5ff438890a183eedb8836a2a4defc36f79d22aca](https://github.com/silicon-valley-mafia/TDrive/commit/5ff438890a183eedb8836a2a4defc36f79d22aca)
- **Message/date:** test: trace updater handoff outside cache — Deepesh J, 2026-12-02 05:50:34 UTC.
- **Files:** backend/datadir/datadir.go; backend/updater/download.go and download_test.go; 56 additions and 3 deletions.
- **Code changes:** LogStagingWrite special-cases component `updater-install-stage` as `install_target`, because the updater deliberately stages verified bytes next to the application binary, not inside the cache. stageVerifiedPayloadFromCache now has named return values, tracks copied bytes and defers LogStagingWrite for the temporary file with final resultErr. Adds TestStageVerifiedPayloadLogsInstallTargetSeparatelyFromCache to require the install-target storage label and byte count and ensure the log contains neither staged path nor payload. In this commit the new test does not yet turn on TDRIVE_CACHE_TRACE, which suppresses successful-write log entries; #139 enables the trace in the test.
- **Root cause/motivation:** After #68, the updater stages a verified cache payload to an install-target-local file. Treating this as outside_cache or default OS temp would obscure the intended storage handoff; it should be identified as a separate install_target class.
- **Status:** **Updater handoff telemetry added; success-path test setup is incomplete until #139.**
- **Classification:** Updater verified staging; storage telemetry; privacy regression test.
- **Pros/cons:** Makes the non-cache destination explicit without revealing the destination path or payload bytes. Success logging is opt-in, so tests that assert success logs must enable the flag; failure logging is unconditional.
- **Tests/validation:** Adds TestStageVerifiedPayloadLogsInstallTargetSeparatelyFromCache; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #137 replaces logout's absolute-path directory removal with pinned cache-root deletion; #139 enables tracing in the updater handoff test and returns final staged metadata.

## Commit #137 — pin logout cache-directory cleanup to the selected volume

- **SHA:** [15dd78eb0ba915db8b84f71c026d8fffaf2dc025](https://github.com/silicon-valley-mafia/TDrive/commit/15dd78eb0ba915db8b84f71c026d8fffaf2dc025)
- **Message/date:** fix: pin cache cleanup to selected volume — Deepesh J, 2026-12-02 05:54:09 UTC.
- **Files:** backend/auth/logout.go; backend/datadir/datadir.go and tests; 152 additions and 7 deletions.
- **Code changes:** Adds datadir.RemoveCacheDir(name). It validates the name as one direct path component, opens the configured cache directory with os.OpenRoot, verifies that opened root still matches the named cache path, checks the child directory is a real directory and still the same inode through Lstat, validates the selected volume, then calls Root.RemoveAll(name) relative to the opened root. LogoutFull replaces absolute os.RemoveAll on thumbnails, photo-backup-stage and photo-backup-desktop with RemoveCacheDir. Adds tests for direct-child name validation and for a simulated volume replacement at the old cache path: the original directory on the opened volume is deleted while a replacement directory/file at the former mount path remains intact.
- **Root cause/motivation:** Auth logout still removed cache children with absolute-path RemoveAll. If a removable cache volume disappeared after resolution, those calls could follow the mount-point pathname onto the underlying filesystem and delete unrelated files.
- **Status:** **Logout cleanup now uses pinned cache-root deletion.**
- **Classification:** Full logout cleanup; root-relative recursive deletion; removable-volume race safety.
- **Pros/cons:** Restricts cleanup to a direct cache child and performs RemoveAll relative to a pinned root after identity/volume checks. This also removes the old requirement that CacheDir be resolved externally by the auth package. Root.RemoveAll remains recursive but is confined to the opened root and a validated child directory.
- **Tests/validation:** Adds TestRemoveCacheDirRemovesOnlyDirectCacheChildren and TestRemoveCacheDirStaysBoundToOpenedVolumeDuringMountPathSwap; Windows skip for opened-directory rename. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #138 repairs a Go redeclaration in updater staging metadata inspection.

## Commit #138 — fix staged updater metadata variable redeclaration

- **SHA:** [9298408c75115d5474287245864e9507c82bde65](https://github.com/silicon-valley-mafia/TDrive/commit/9298408c75115d5474287245864e9507c82bde65)
- **Message/date:** fix: assign updater staged payload result — Deepesh J, 2026-12-02 05:57:13 UTC.
- **Files:** backend/updater/download.go; one addition and one deletion.
- **Code changes:** Changes `stagedInfo, err := os.Lstat(temporaryPath)` to assignment `stagedInfo, err = os.Lstat(temporaryPath)`, reusing the named return variable and existing err in stageVerifiedPayloadFromCache.
- **Root cause/motivation:** #136 changed the function to named return values; the short declaration had no new variable and was invalid Go.
- **Status:** **Compile correction only.** No runtime semantics intended.
- **Classification:** Go compile/build fix.
- **Pros/cons:** Minimal compile repair; establishes that the #136 implementation did not compile until this follow-up.
- **Tests/validation:** No test changes; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #139 returns the re-statted final metadata rather than the earlier pre-copy metadata, and makes the tracing test opt in.

## Commit #139 — return final staged updater metadata and enable success tracing in the test

- **SHA:** [73c1049b4365f50d6431870b88012b1fea758bdf](https://github.com/silicon-valley-mafia/TDrive/commit/73c1049b4365f50d6431870b88012b1fea758bdf)
- **Message/date:** fix: return refreshed staged updater metadata — Deepesh J, 2026-12-02 10:07:08 UTC.
- **Files:** backend/updater/download.go and download_test.go; one addition and one deletion.
- **Code changes:** stageVerifiedPayloadFromCache now returns stagedInfo (the Lstat result after the copy/close and final pathname SameFile validation), not temporaryInfo captured when the empty staging file was first created. TestStageVerifiedPayloadLogsInstallTargetSeparatelyFromCache now sets TDRIVE_CACHE_TRACE=1 so the expected success-path LogStagingWrite entry is emitted.
- **Root cause/motivation:** The service needs to retain metadata for the final fully written staging file, not the zero-length or pre-copy metadata captured when the temp was opened. The new test from #136 also assumed success logs were unconditional, despite the trace flag intentionally gating success telemetry.
- **Status:** **Updater staging result correctness and test setup corrected.**
- **Classification:** File identity/metadata; test logging configuration.
- **Pros/cons:** Ensures the returned FileInfo represents the actual completed staged payload and makes the privacy/opt-in telemetry test deterministic. It does not change the installer input bytes or checksum procedure.
- **Tests/validation:** Updates the updater handoff trace test; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #140 classifies downloaded output staged in the destination directory separately from cache and source-local temp files.

## Commit #140 — trace destination-local file download staging

- **SHA:** [1166102dc69f79823f9f91c2e2063040c58ec17e](https://github.com/silicon-valley-mafia/TDrive/commit/1166102dc69f79823f9f91c2e2063040c58ec17e)
- **Message/date:** feat: trace destination-local download staging — Deepesh J, 2026-12-02 12:23:10 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/download_file.go and download_staging.go; 54 additions and 5 deletions.
- **Code changes:** LogStagingWrite now recognizes `download-final`, `download-ciphertext`, `download-part` and `folder-download-workspace` as `destination_local`, distinct from cache-backed `tdrive_cache`, source-local `source_local`, OS temporary workspace and updater `install_target`. Successful staging logs return early unless TDRIVE_CACHE_TRACE is enabled; failures remain logged. downloadProjectedFileToPath tracks a named resultErr and logs the final assembled temp, encrypted ciphertext staging and per-part temps. It logs byte count after output-size verification, and emits another failure trace on close error. Folder download staging logs workspace creation. Adds a datadir test creating a file in the destination directory and asserting the `destination_local` label/byte count appear without the filename or payload content.
- **Root cause/motivation:** Previous tracing mostly categorized cache and OS-temp writes; downloaded files are assembled in a temp beside the destination before atomic replacement, which is a separate storage path with its own capacity/permission failure mode.
- **Status:** **Destination-local transfer staging telemetry added.**
- **Classification:** Download transfer staging; storage diagnostics; privacy-preserving telemetry.
- **Pros/cons:** Distinguishes destination-volume pressure from cache/source/OS temp pressure and avoids exposing names/contents. The classification is component-name based; new destination-local download paths must use one of the recognized component labels to be reported correctly. In `downloadProjectedFileToPath`, the success log is emitted before Close; close errors are logged separately, but a later final-rename failure occurs after success logging and is not itself passed to LogStagingWrite by this patch.
- **Tests/validation:** Extends TestLogTempFileWriteDistinguishesCacheAndSourceLocalStaging with a destination-local download sample and absence-of-path/content assertions. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue at #141; verify later staging instrumentation covers every destination-local download and folder path, and keep success logging opt-in with sanitized error metadata.


## Commit #141 — test destination-local staging classification on every download output path

- **SHA:** [0de35ebfa717864c2e1b05d72556986f0e12dd08](https://github.com/silicon-valley-mafia/TDrive/commit/0de35ebfa717864c2e1b05d72556986f0e12dd08)
- **Message/date:** test: cover destination-local staging classifications — Deepesh J, 2026-12-02 12:24:02 UTC.
- **Files:** backend/datadir/datadir_test.go, backend/services/file/download_file.go and download_staging.go; 10 changes overall.
- **Code changes:** Extends the logger test to call LogTempFileWrite for all four destination-local component labels: download-final, download-ciphertext, download-part and folder-download-workspace. In downloadProjectedFileToPath, adds LogStagingWrite on the final temporary file when replaceDownloadedFile fails, so a failure during the final publish/rename is reported instead of only reporting the earlier successful write. Reorders the filepath import into gofmt order.
- **Root cause/motivation:** #140 emitted a success log before the final destination replacement; when replaceDownloadedFile failed, the staging operation failed as a whole but the logger had only reported the successfully-written temp bytes.
- **Status:** **Destination-local error telemetry completed for final replacement failure.**
- **Classification:** Logging regression test; download-stage failure telemetry; Go formatting.
- **Pros/cons:** Covers the four intended destination-local output stages and reports a failed final replacement separately from temp creation. The log still describes the staged temp path/class and error class rather than recording the target filename or payload.
- **Tests/validation:** Extends TestLogTempFileWriteDistinguishesCacheAndSourceLocalStaging; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #142 changes OpenCacheFile to distinguish an untrusted cache state from an ordinary external source; #143 broadens that to a missing/untrusted volume marker.

## Commit #142 — prevent upload fallback when cache preference resolution failed

- **SHA:** [ed0296614a8e76ba2e518e7354ca0eec8415c3a4](https://github.com/silicon-valley-mafia/TDrive/commit/ed0296614a8e76ba2e518e7354ca0eec8415c3a4)
- **Message/date:** fix: prevent upload fallback when cache preference is unavailable — Deepesh J, 2026-12-02 20:59:07 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; backend/services/file/service_cache_location_test.go; 37 additions and 5 deletions.
- **Code changes:** When datadir is in cacheUnavailable state, OpenCacheFile now returns ErrCacheUnavailable instead of ErrPathOutsideCache. The distinction matters because openUploadSource falls back to ordinary os.Open only for ErrPathOutsideCache; it must not treat an unknown/untrusted cache root as proof that the source is an external file. Adds TestOpenUploadSourceDoesNotFallBackWhenCachePreferenceIsUnavailable: with an existing file and SetCacheUnavailable, openUploadSource must return no descriptor and the unavailable error, not open the file through the normal external-source path.
- **Root cause/motivation:** The prior unavailable branch returned ErrPathOutsideCache, which was also the intentional signal for a valid external source outside the cache. The upload layer interpreted it as permission to fall back to os.Open, potentially reading through the underlying filesystem at a vanished cache mount point.
- **Status:** **Fail-closed cache ownership error is now distinct from ordinary external path.**
- **Classification:** Upload source ownership; cache preference failure propagation; error taxonomy.
- **Pros/cons:** Prevents upload fallback when the preference is unavailable. The diff also changes TestOpenCacheFileReportsOutsidePath to expect ErrCacheUnavailable, which conflates a normal external path with an unavailable preference; #145 restores the distinction.
- **Tests/validation:** Adds TestOpenUploadSourceDoesNotFallBackWhenCachePreferenceIsUnavailable; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #143 applies the same fail-closed behavior when the selected cache preference exists but its marker is missing/untrusted; #145 corrects the external-path assertion.

## Commit #143 — reject cache-owned upload fallback when the marker identity is untrusted

- **SHA:** [3bcc4f732b4f0c6970d16d52697589895a31f6d6](https://github.com/silicon-valley-mafia/TDrive/commit/3bcc4f732b4f0c6970d16d52697589895a31f6d6)
- **Message/date:** fix: reject uploads with untrusted cache identity — Deepesh J, 2026-12-02 21:01:07 UTC.
- **Files:** backend/datadir/datadir.go and backend/services/file/service_cache_location_test.go; 70 changes.
- **Code changes:** Adds `cacheLocationUntrusted()`, which returns true when cacheUnavailable is set or a marker-backed custom cache is configured but cacheMarker is empty. OpenCacheFile now returns ErrCacheUnavailable in either case, so an existing external-looking path cannot be used as an unrestricted upload fallback while selected-volume identity is untrusted. relativeToCacheDir returns no ownership classification in that state. RemoveTempFile closes the descriptor but leaves the temp untouched and returns ErrCacheUnavailable if the cache location is untrusted, because it cannot safely decide whether the path is cache-owned or source-local. Reworks the openUploadSource regression into table cases for an unavailable preference directory and an untrusted custom marker.
- **Root cause/motivation:** #142 protected the explicit cacheUnavailable state, but SetCustomCache with a missing/untrusted marker could still proceed down a path that classified a source as external, despite the selected cache volume identity not being established.
- **Status:** **Fail-closed semantics extended to an untrusted marker-backed cache.**
- **Classification:** Cache marker state; source ownership; safe cleanup; error classification.
- **Pros/cons:** Unifies “preference cannot be trusted” states and prevents both reading a stale mount path and deleting a temp whose ownership cannot be determined. It intentionally leaves such temps in place until the cache preference can be resolved, trading possible orphan files for avoiding deletion on an unverified volume.
- **Tests/validation:** Adds table-driven TestOpenUploadSourceDoesNotFallBackWhenCachePreferenceIsUntrusted with unavailable and missing-marker variants. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #144 is an empty commit with a test-related subject; #145 contains the actual assertion correction distinguishing external-path errors from unavailable-cache errors.

## Commit #144 — empty commit labelled as an external/unavailable cache error test change

- **SHA:** [800e4c4141cae6c5f291fcff4ba3a41dbe12bcfd](https://github.com/silicon-valley-mafia/TDrive/commit/800e4c4141cae6c5f291fcff4ba3a41dbe12bcfd)
- **Message/date:** test: distinguish external and unavailable cache errors — Deepesh J, 2026-12-02 21:03:55 UTC.
- **Files/code:** No changed files, no insertions or deletions; GitHub commit details report an empty `stats` object and no file patches.
- **Root cause/motivation:** The subject suggests the intention was to distinguish ordinary external source errors from the fail-closed unavailable-cache error, but the commit itself contains no diff from which to verify implementation or test changes.
- **Status:** **Empty commit; no repository content change.**
- **Classification:** Empty/history-only commit.
- **Pros/cons:** It records a point in the branch history but adds no source or test coverage. The intended distinction is implemented/clarified in #145 rather than evidenced by this commit.
- **Tests/validation:** No files or tests changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #145 restores the exact `ErrPathOutsideCache` expectation for ordinary external paths while retaining `ErrCacheUnavailable` for an unavailable preference.

## Commit #145 — correct the external-versus-unavailable cache error assertions

- **SHA:** [536f0018dfa0bdef52cf3195f1cacfa5fe1e2810](https://github.com/silicon-valley-mafia/TDrive/commit/536f0018dfa0bdef52cf3195f1cacfa5fe1e2810)
- **Message/date:** test: correct cache path classification assertions — Deepesh J, 2026-12-02 21:53:24 UTC.
- **Files:** backend/datadir/datadir_test.go; four additions and four deletions.
- **Code changes:** Restores TestOpenCacheFileReportsOutsidePath to expect ErrPathOutsideCache for a normal source outside the configured cache; keeps TestOpenCacheFileDoesNotUseDefaultCacheWhenPreferenceIsUnavailable expecting ErrCacheUnavailable when the preference root is untrusted.
- **Root cause/motivation:** #142 changed the wrong assertion while introducing ErrCacheUnavailable. An ordinary external path with a valid cache configuration must remain distinguishable from a missing/untrusted cache preference.
- **Status:** **Test assertion correction only.** Production error behavior from #142/#143 remains.
- **Classification:** Error taxonomy regression test; external-source vs fail-closed state.
- **Pros/cons:** Restores the intended two-outcome contract and guards the external upload fallback from being enabled by an unavailable cache state. Does not add new behavioral tests beyond correcting the expectations.
- **Tests/validation:** Updates the two datadir assertions; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #146 adds directory-identity classification for Windows junction paths, since EvalSymlinks does not resolve all NTFS reparse-point forms.

## Commit #146 — classify cache-owned files through Windows directory junction aliases

- **SHA:** [7809a8806f17381d265b21f5f86dc395305a55c0](https://github.com/silicon-valley-mafia/TDrive/commit/7809a8806f17381d265b21f5f86dc395305a55c0)
- **Message/date:** fix: classify cache paths through Windows junctions — Deepesh J, 2026-12-02 21:55:40 UTC.
- **Files:** backend/datadir/cache_location.go; datadir.go and datadir_test.go; 127 additions and 10 deletions.
- **Code changes:** Adds relativePathByIdentity(root,path), which makes paths absolute, obtains existingPathIdentities for both and compares each existing ancestor with os.SameFile. When the shared ancestor identity is found, it compares the missing suffix components with filepath.Rel and accepts only a descendant relative to the cache root. OpenCacheFile uses this when normal lexical/EvalSymlinks containment fails, so a path through a Windows directory junction can still be treated as cache-owned. relativeToCacheDir uses the same identity fallback. Adds cacheLocationUntrusted to centralize the unavailable or marker-missing state check, and tests a junction alias into the cache as well as retaining a cache temp when the preference marker becomes untrusted.
- **Root cause/motivation:** filepath.EvalSymlinks does not resolve all Windows directory junction/reparse point aliases, so the cache ownership classifier could mistake a file under the selected cache for an ordinary external source, enabling os.Open fallback or unsafe cleanup.
- **Status:** **Cache ownership classification extended through junction identity.**
- **Classification:** Windows filesystem identity; cache source ownership; cleanup safety.
- **Pros/cons:** Uses directory identity and relative suffix rather than depending entirely on path spelling/canonicalization; untrusted marker state has one reusable predicate. The identity algorithm walks existing path prefixes and assumes matching ancestor identity plus descendant suffix is enough to establish containment; unrelated paths sharing only a common parent are rejected by the suffix relationship. It may require more metadata lookups than simple lexical containment.
- **Tests/validation:** Adds Windows-only TestOpenCacheFileTreatsWindowsJunctionToCacheAsCacheOwned and TestRemoveTempFileLeavesCacheFileWhenPreferenceMarkerIsUntrusted. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #147 makes the root canonicalizer tolerate a Windows junction when EvalSymlinks does not return a resolved path.

## Commit #147 — canonicalize cache roots when Windows junctions are not resolved by EvalSymlinks

- **SHA:** [ba247592275d9010f693ecaa82c7f0de71c0dbf0](https://github.com/silicon-valley-mafia/TDrive/commit/ba247592275d9010f693ecaa82c7f0de71c0dbf0)
- **Message/date:** fix: resolve cache roots through Windows junction aliases — Deepesh J, 2026-12-02 21:57:02 UTC.
- **Files:** backend/datadir/datadir.go; 44 additions and 11 deletions.
- **Code changes:** Adds canonicalExistingDirectory(path): gets an absolute path, tries filepath.EvalSymlinks, and if that fails, calls os.Stat and returns the cleaned absolute path only if it is still an existing directory. OpenCacheFile uses it for the cache root and active CacheDir. If the requested file itself resolves, it tries resolved containment then relativePathByIdentity on the resolved target; otherwise it uses identity containment on the original path. This lets an existing Windows junction remain in its original spelling while identity-based relative logic proves the target is within the cache.
- **Root cause/motivation:** #146 compares directory identities for junctions but `OpenCacheFile` still failed earlier when `filepath.EvalSymlinks(cacheDirSpelled)` could not produce a canonical path for a junction-backed cache root.
- **Status:** **Cache-root resolver made tolerant of Windows junction aliases.**
- **Classification:** Windows junction support; cache path canonicalization; identity fallback.
- **Pros/cons:** Preserves the original junction spelling when EvalSymlinks fails but Stat proves the directory exists, allowing `os.Root` to open that path and SameFile checks to bind it. The fallback accepts any EvalSymlinks error if Stat sees a directory, not only a known junction condition; this can mask the original canonicalization error, although the later open/identity/volume validation still applies.
- **Tests/validation:** No new test in this commit; #146's Windows junction test exercises the behavior. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #148 extends the identity logic to an external file symlink whose resolved target is behind a cache-root junction.

## Commit #148 — classify file symlinks whose physical target is behind a cache junction

- **SHA:** [8947ec853892587ec32136b27e8e85b1aa273801](https://github.com/silicon-valley-mafia/TDrive/commit/8947ec853892587ec32136b27e8e85b1aa273801)
- **Message/date:** docs: explain cache ownership through Windows junctions — Deepesh J, 2026-12-02 21:58:45 UTC.
- **Files/code:** docs/architecture/cache-storage.md only; 12 additions and 5 deletions.
- **Code changes:** Documents that cache-owned upload sources opened through a junction alias are identified by opened directory identity because EvalSymlinks does not resolve Windows junctions. It reiterates that an untrusted preference/missing volume identity is not proof that a source is external; upload code must not fall back to os.Open through a stale mount-point path. Updates test inventory with Windows junction aliases and fail-closed cleanup tests.
- **Root cause/motivation:** Explain the new shared identity fallback and its relationship to the no-fallback source classification after #146/#147.
- **Status:** **Documentation only.**
- **Classification:** Cache storage architecture docs; Windows junction ownership.
- **Pros/cons:** Explains a non-obvious Windows path policy. It is descriptive and does not itself add coverage for file symlinks into a junction-backed cache; #149 adds that case.
- **Tests/validation:** No code/test changes; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #149 resolves the external file-symlink-to-junction-backed-cache classification gap.

## Commit #149 — resolve external file symlinks through Windows junction-backed cache roots

- **SHA:** [784f76cd32ebc1afc3b3fc6d26dffa99b293e615](https://github.com/silicon-valley-mafia/TDrive/commit/784f76cd32ebc1afc3b3fc6d26dffa99b293e615)
- **Message/date:** fix: classify file symlinks through cache junctions — Deepesh J, 2026-12-02 22:06:09 UTC.
- **Files:** backend/datadir/datadir.go and datadir_test.go; 55 additions and 2 deletions.
- **Code changes:** When the supplied source path resolves through EvalSymlinks but the resolved target is not lexically inside cacheDir, OpenCacheFile now also calls relativePathByIdentity(cacheDir, resolved). This handles an external file symlink whose physical target is below a cache root reached through a Windows junction. relativeToCacheDir similarly checks the resolvedPath by directory identity before checking the original spelled path. Adds Windows-only TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned, creating a cache-base junction, a file under the physical base, and an external symlink to that physical target; OpenCacheFile and relativeToCacheDir must still classify it as cache-owned.
- **Root cause/motivation:** #146 handled the original source path containing a junction, but an external file symlink can resolve to the physical target path behind that junction; ordinary `relativePath` still failed because the cache root spelling remained the junction alias.
- **Status:** **Symlink target ownership now resolved through the junction identity path.**
- **Classification:** Windows symlink/junction intersection; cache source ownership.
- **Pros/cons:** Covers both the original path and resolved symlink target, reducing false external classification. The expanded existingPathIdentities comparisons should be kept constrained to descendant suffixes so the same physical parent alone does not grant ownership.
- **Tests/validation:** Adds TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned; test is Windows-only and skips if file symlink privilege is unavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #150 changes that test to use the physical target spelling explicitly, ensuring it actually exercises the identity fallback rather than a spelling that canonicalization could normalize.

## Commit #150 — exercise the physical target behind a cache-base junction

- **SHA:** [75e57c5dc799e7c205c7f5e9bfc1ea504251ab20](https://github.com/silicon-valley-mafia/TDrive/commit/75e57c5dc799e7c205c7f5e9bfc1ea504251ab20)
- **Message/date:** test: exercise physical target behind cache junction — Deepesh J, 2026-12-02 22:06:36 UTC.
- **Files:** backend/datadir/datadir_test.go; four additions and one deletion.
- **Code changes:** In TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned, changes the file symlink's target from the cacheDir path (which itself contains the junction spelling) to the physical `base/appDir` target. The configured cache root remains the junction spelling. This forces EvalSymlinks to return the physical base path and makes relativePathByIdentity, not string/normalized-path comparison, prove the file belongs to the cache.
- **Root cause/motivation:** The earlier test linked to a path that preserved the junction alias and could be accepted through ordinary resolved-path comparison, so it did not reliably cover the identity fallback introduced in #149.
- **Status:** **Test fixture correction only.**
- **Classification:** Windows junction/symlink regression test strengthening.
- **Pros/cons:** Tests the intended branch of the ownership classifier more directly. It remains Windows-only and requires junction creation and file symlink privileges.
- **Tests/validation:** Adjusts TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned; exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue with #151; verify Windows junction identity logic remains compatible with symlinked source cleanup, cache path canonicalization and native CI test coverage.


## Commit #151 — assert the cache root retains the requested junction spelling

- **SHA:** [d20b86f9c50e4846cd10c9a095526cd2638a8ee3](https://github.com/silicon-valley-mafia/TDrive/commit/d20b86f9c50e4846cd10c9a095526cd2638a8ee3)
- **Message/date:** test: assert junction-backed cache path spelling — Deepesh J, 2026-12-02 22:06:59 UTC.
- **Files:** backend/datadir/datadir_test.go; 3 additions.
- **Code changes:** In the Windows test for a file symlink targeting a cache behind a directory junction, asserts that CacheDir returns the expected junction-backed spelling (`junctionBase/appDir`) instead of allowing a canonicalized/physical spelling to pass unnoticed.
- **Root cause/motivation:** #149/#150 intend to exercise the case where the configured cache root retains a junction alias while a source symlink resolves to the physical target. Without an explicit assertion, the test could pass after path normalization and fail to exercise the intended identity-based fallback.
- **Status:** **Test oracle strengthened only.**
- **Classification:** Windows path identity; junction regression fixture.
- **Pros/cons:** Ensures the fixture actually retains the alias spelling required for the tested path-identity branch. It is Windows-specific and does not add another independent runtime behavior test.
- **Tests/validation:** Extends TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #152 extends this scenario from a junction at the cache base itself to a junction in an ancestor of the cache base.

## Commit #152 — cover cache roots beneath a Windows junction parent

- **SHA:** [c999a5546c64d4b2407ae662e3bf408b34179d13](https://github.com/silicon-valley-mafia/TDrive/commit/c999a5546c64d4b2407ae662e3bf408b34179d13)
- **Message/date:** test: cover cache paths beneath Windows junction parents — Deepesh J, 2026-12-02 22:09:05 UTC.
- **Files:** backend/datadir/datadir_test.go; 10 additions and 6 deletions.
- **Code changes:** Reworks the Windows fixture to create a physical parent containing `cache-base`, then creates a directory junction to that parent and configures the selected cache as `junctionParent/cache-base`. It checks CacheDir preserves the expected nested junction spelling and leaves the file-symlink target pointing at the physical target beneath the actual cache base. The test then verifies OpenCacheFile and relativeToCacheDir still classify the symlink as cache-owned.
- **Root cause/motivation:** The preceding test placed the junction directly at the selected cache base. That did not cover a junction in an ancestor component with the selected cache root below it—a distinct Windows path shape.
- **Status:** **Windows junction regression coverage expanded.**
- **Classification:** NTFS reparse-point ancestor; cache ownership; symlink/junction combination.
- **Pros/cons:** Exercises nested cache-root resolution through a junction parent and preserves the alias spelling as part of the test contract. It requires Windows directory-junction and file-symlink capabilities; skipped cases must not be counted as verified.
- **Tests/validation:** Updates TestOpenCacheFileTreatsWindowsFileSymlinkToJunctionBackedCacheAsCacheOwned; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #153 creates the reviewer/agent round protocol and records the initial findings, test tasks and merge boundaries.

## Commit #153 — add the Round 1 reviewer/agent protocol and initial findings

- **SHA:** [7f69b9cf6ae18804b9c8f29dd0e337535466ae5a](https://github.com/silicon-valley-mafia/TDrive/commit/7f69b9cf6ae18804b9c8f29dd0e337535466ae5a)
- **Message/date:** review: round 1 findings and review protocol [skip ci] — Deepesh J, 2026-12-08 04:00:48 UTC.
- **Files:** `.review/AGENT-LOG.md`, `.review/README.md`, `.review/REVIEW.md`; 151 additions. No product code.
- **Code changes:** Adds a structured append-only agent log, reviewer/agent responsibilities, an iterative develop/verify/debug/review loop, one commit per finding, evidence requirements for FIXED claims, explicit PASS/FAIL/BLOCKED reporting for test tasks, and a requirement to remove `.review/` before merge. It states that only the repository owner approves/merges and that the reviewer stops at `READY FOR OWNER DECISION`. REVIEW.md records the first review of head `c999a554` and findings F1–F9: no way back to default cache; unavailable-volume UX/upload failures; RAM-disk marker behavior; mount-write staging still on system disk; old-cache/logout cleanup; settings placement/copy; oversized PR scope; missing/failed CI evidence; and Windows default-cache path changes. It adds test tasks T1–T6 covering custom-cache restart/marker loss, RAM-disk simulation, selecting the TDrive mount/default cache as the cache root, logout with missing volume, mounted-drive disk usage and a Windows mountfs timeout test against master and PR head.
- **Root cause/motivation:** Move review feedback and evidence into a durable, auditable branch-local process rather than scattered comments, and require explicit proof before findings are called fixed.
- **Status:** **Review/process documentation only.** The docs self-identify the review loop as “PR #2”; the important content is the reviewer/agent protocol and F1–F9/T1–T6 inventory. No feature finding is verified by this commit.
- **Classification:** Review governance; findings register; test plan; owner-only merge boundary.
- **Pros/cons:** Establishes status vocabulary (OPEN, FIXED, VERIFIED, WONTFIX, REOPENED), append-only communication and concrete reproducibility requirements. The initial review itself classifies CI failures/queued jobs at the then-reviewed head; those historical observations must not be presented as current CI state.
- **Tests/validation:** Documentation only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #154 formalizes the CI workflow budget; #155 issues the first GO work order. Review tasks F2–F9 and T1–T6 remain open unless later review evidence explicitly changes them.

## Commit #154 — establish the one-workflow-per-four-code-commits CI budget

- **SHA:** [3ac01519049917f56ce552c3df0077bb7e2a1dc5](https://github.com/silicon-valley-mafia/TDrive/commit/3ac01519049917f56ce552c3df0077bb7e2a1dc5)
- **Message/date:** review: add CI budget rule (1 workflow run per 4 code commits) [skip ci] — Deepesh J, 2026-12-08 04:04:35 UTC.
- **Files:** `.review/README.md`; 8 additions.
- **Code changes:** Adds a CI budget: at most one PR workflow run per four code commits; first three code commits use `[skip ci]` and the fourth triggers CI. Review-only `.review/*` commits always use `[skip ci]` and do not count. A round ending with fewer than four code commits may trigger CI on its last code commit. No manual reruns, `workflow_dispatch`, empty commits or extra branches to obtain more CI. Local tests are expected before CI; each round's agent log should list the triggering commits and run URLs.
- **Root cause/motivation:** Constrain CI consumption and avoid wasting runs on every intermediate patch while retaining one exact-head validation run per batch/round.
- **Status:** **Review-process policy only.**
- **Classification:** CI governance; workflow budget.
- **Pros/cons:** Makes CI cadence explicit and auditable and treats flaky jobs as budget-consuming evidence rather than an invitation to rerun. It requires disciplined commit counting and accurate agent-log run URLs; the rule is later clarified as applying to the agent, not the reviewer.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #156 clarifies reviewer authority, STOP/WAIT directives and the agent-only scope of the budget.

## Commit #155 — issue the Round 1 GO directive and ordered work list

- **SHA:** [8c9415b9581581fb05294489774298bd03f0bc7e](https://github.com/silicon-valley-mafia/TDrive/commit/8c9415b9581581fb05294489774298bd03f0bc7e)
- **Message/date:** review: add DIRECTIVE.md (round 1 work order, State: GO) [skip ci] — Deepesh J, 2026-12-08 04:07:59 UTC.
- **Files:** `.review/DIRECTIVE.md`; 15 additions.
- **Code changes:** Adds a reviewer-owned directive with State: GO and orders the agent to implement F1 (Use default location), F2 (visible startup notice with Choose again/Use default and clearer upload errors), decide F3's RAM-disk policy and record the decision, write an F7 split proposal only, then execute T1/T3/T4. It explicitly says not to perform F4, F5 implementation, F6, F8, F9, T2, T5 or T6 in this round, caps the round at two workflow runs, and requires a final `Round 1: DONE` log entry before stopping for the next reviewer directive.
- **Root cause/motivation:** Convert the initial findings into a bounded, ordered assignment and avoid unapproved scope expansion.
- **Status:** **Reviewer workflow directive only; State: GO.**
- **Classification:** Work-order governance; scope control; round-level CI limit.
- **Pros/cons:** Separates currently authorized tasks from explicitly deferred work and permits only an F7 proposal, not code splitting. The round-specific two-run cap is stricter/more specific than the general one-run-per-four-code-commits policy.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #156 gives the reviewer authority to overwrite the directive and defines GO/STOP/WAIT semantics before the implementation begins.

## Commit #156 — define reviewer authority and GO/STOP/WAIT behavior

- **SHA:** [0fd443f39da12e73fcbe8dd4803b9dd2f023b19c](https://github.com/silicon-valley-mafia/TDrive/commit/0fd443f39da12e73fcbe8dd4803b9dd2f023b19c)
- **Message/date:** review: reviewer directs the loop; STOP protocol; CI budget is agent-only [skip ci] — Deepesh J, 2026-12-08 04:08:11 UTC.
- **Files:** `.review/README.md`; 13 additions and 2 deletions.
- **Code changes:** States that the reviewer runs the loop on the owner's behalf and the agent must work only on the current directive. `.review/DIRECTIVE.md` is the authoritative current instruction: GO means do listed work only; STOP means finish/push nothing further, record current work and wait; WAIT means the round is done and the agent waits for a new directive. Before every push, the agent must fetch and reread the directive. The reviewer can revert agent commits using a normal revert, and reverted work is not redone unless reassigned. Unrequested refactors, hardening, CI or new features are out of scope. It clarifies that the CI budget applies to the agent only, not the reviewer.
- **Root cause/motivation:** Prevent stale instructions, work continuing after a STOP, and unauthorized scope changes while both reviewer and agent write to the same PR branch.
- **Status:** **Review governance update only.**
- **Classification:** Agent authority; stop protocol; scope control; CI budget interpretation.
- **Pros/cons:** Makes the current directive a single source of truth and defines a safe stop/revert protocol. It also explicitly permits reviewer commits to update review state without consuming the agent's four-code-commit budget.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #157 implements F1. Before any later push, the then-current directive must be checked; this ledger documents history and does not authorize new work outside the directive.

## Commit #157 — add a Use default cache location action

- **SHA:** [d53eb21f3bd09dd4b265646b5efa36d328c4fa7a](https://github.com/silicon-valley-mafia/TDrive/commit/d53eb21f3bd09dd4b265646b5efa36d328c4fa7a)
- **Message/date:** F1: add Use default cache location [skip ci] — Deepesh J, 2026-12-08 04:17:13 UTC.
- **Files:** generated Wails app bindings, frontend cache-location API, ProfileMenu.svelte/DOM test, internal/app/cache_location.go and tests; 111 additions and 1 deletion.
- **Code changes:** Adds App.UseDefaultCacheLocation. It rejects mobile platforms, resolves the persistent preference directory, treats an absent cache-location.json as already reset, requires an existing preference to be a regular file, then calls os.Remove on the preference entry. Removing the directory entry is atomic with respect to startup readers: they see the old complete preference or no preference. The new default takes effect after restart because cache consumers capture their root during startup. Adds generated Wails binding ID 2843505049 and frontend `useDefaultCacheLocation()` wrapper. ProfileMenu gains a “Use default location” action, shares the existing cacheBusy guard, and shows a success toast explaining that restart is required. Tests cover successful preference removal followed by fresh-start default loading and idempotent reset with no existing preference.
- **Root cause/motivation:** F1 from the reviewer noted there was no supported way to return to the platform cache after selecting a custom location; users otherwise had to find and manually delete cache-location.json.
- **Status:** **F1 initial implementation; reviewer found three defects in #158.** Backend reset logic and persistence tests were added, but the UI incorrectly rendered the action on mobile and localization/comments were incomplete.
- **Classification:** Cache preference reset; backend API; frontend menu; generated binding; tests.
- **Pros/cons:** Gives users a supported reset path and makes repeated reset safe; restart semantics are explicit. `os.Remove` unlinks the preference name atomically, but the code Lstats the full path and later removes by absolute path rather than opening the preference parent with os.Root; a parent-directory replacement race is not specifically addressed. The toast uses the generic “Restart needed” copy, which reviewer explicitly deferred to F6. The initial action sits outside the desktop-only UI condition, causing mobile to display an action the backend rejects.
- **Tests/validation:** Adds TestUseDefaultCacheLocationRemovesPreference and TestUseDefaultCacheLocationIsIdempotent plus a basic desktop menu DOM assertion. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #158 records F1a: desktop-only UI, correct generated-binding/doc comments, and localization. F2 and later review tasks remain separately assigned.

## Commit #158 — reviewer identifies three defects in the initial F1 implementation

- **SHA:** [8683bfed826deb175eb96d29ebe79c8d75b8368c](https://github.com/silicon-valley-mafia/TDrive/commit/8683bfed826deb175eb96d29ebe79c8d75b8368c)
- **Message/date:** review: F1 in-flight check, 3 defects (F1a) [skip ci] — Deepesh J, 2026-12-08 04:19:24 UTC.
- **Files:** `.review/REVIEW.md`; 21 additions.
- **Code changes/findings:** Reviewer reads full diff of #157 and accepts the Wails binding ID, existing test helpers, API re-export and `[skip ci]` usage. It records three F1a defects: (a1) Use default location is outside the `!isMobilePlatform()` block, so Android/iOS render an action the backend rejects; mobile DOM test checks only the Change location item and misses the reset action; (a2) SelectCacheLocation's Go comment is above UseDefaultCacheLocation and the generated binding comment is similarly attached to the wrong function, while SelectCacheLocation has no comment; (a3) both new user-facing strings are absent from the 25 desktop locale catalogs. It explicitly defers the generic “Restart needed” toast reuse to F6.
- **Root cause/motivation:** Independent reviewer re-read of the F1 diff before accepting the “fixed” claim.
- **Status:** **Review finding; F1 remains pending F1a.** This commit changes no product files.
- **Classification:** Reviewer verification; UI platform gating; generated binding docs; localization completeness.
- **Pros/cons:** Catches a functional mobile regression and missing localized copy before the feature is accepted. The review correctly separates the toast-copy concern into F6 rather than broadening the current repair.
- **Tests/validation:** Evidence is the review's source inspection of #157. Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #159 updates the directive so F1a must be fixed before any F2 work.

## Commit #159 — prioritize the three F1a corrections before F2

- **SHA:** [814a5df9f826f31f1928fc5c6aaffa3d5759e02f](https://github.com/silicon-valley-mafia/TDrive/commit/814a5df9f826f31f1928fc5c6aaffa3d5759e02f)
- **Message/date:** review: F1 check at d53eb21f, 3 defects; directive puts F1a first [skip ci] — Deepesh J, 2026-12-08 04:19:28 UTC.
- **Files:** `.review/DIRECTIVE.md`; 3 additions and 2 deletions.
- **Code changes:** Updates the directive issue timestamp, supersedes the earlier F1 assignment with F1a (fix all three reviewer findings in #157), marks F1 done but pending F1a, and explicitly places F1a before F2.
- **Root cause/motivation:** Ensure the agent repairs reviewed defects before moving to the next feature finding.
- **Status:** **Directive-only priority update. State remains GO.**
- **Classification:** Reviewer work-order update.
- **Pros/cons:** Prevents proceeding to F2 with a known mobile action/localization/docs defect unresolved. No product code changes.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #160 implements the three F1a corrections; any later work remains subject to the current reviewer directive.

## Commit #160 — correct reset-action gating, generated-binding docs and desktop translations

- **SHA:** [d2abe4d99aae05aa5292d6d6d909a2d73594d5d4](https://github.com/silicon-valley-mafia/TDrive/commit/d2abe4d99aae05aa5292d6d6d909a2d73594d5d4)
- **Message/date:** F1a: correct reset action availability and localization [skip ci] — Deepesh J, 2026-12-08 04:33:34 UTC.
- **Files:** generated Wails binding; ProfileMenu.svelte and DOM test; internal/app/cache_location.go; 25 desktop locale catalogs; 73 additions and 24 deletions across 28 files.
- **Code changes:** Moves the “Use default location” button inside the same `!isMobilePlatform()` block as “Cache location”, so neither desktop cache-management action renders on Android/iOS. Extends the mobile DOM test to assert both IDs are absent. Moves the SelectCacheLocation Go doc comment back above SelectCacheLocation and positions the UseDefaultCacheLocation binding/documentation at its corresponding declaration. Adds translations for “Use default location” and “The default cache location will be used after TDrive restarts.” in the desktop locale catalogs.
- **Root cause/motivation:** Implements all three F1a findings from #158 and the directive in #159.
- **Status:** **The three functional F1a findings are addressed in the diff, but the localization batch contains a separate text-corruption regression.** The exact-SHA workflow query returned zero runs, so no generated-binding verification or test pass is claimed.
- **Classification:** Desktop-only UI; mobile DOM regression; generated Wails API documentation; localization.
- **Pros:** Prevents mobile users seeing an unsupported action, restores correct API documentation ownership and adds the two strings to the desktop catalogs. The mobile DOM regression now explicitly checks the reset action.
- **Cons / findings:** The diff contains Unicode replacement characters (`�`) in 12 translation values across 11 desktop locale files: fa, he, hi, ja (two values), ko, pt-PT, ru, th, uk, ur and zh-TW. Some are pre-existing unrelated strings altered in the same files while adding the new translations (e.g. the Thai “Selected items”, Ukrainian “Opening image…”, Urdu compatible-player message and Traditional Chinese “Joined the drive.”). These are visible translation corruption and should be restored before treating localization as complete. In addition, the reviewer asked that generated bindings be regenerated; the commit moves the binding declaration/comment in the checked-in generated file but provides no evidence of a generator invocation or generated-bindings check.
- **Tests/validation:** Extends the mobile ProfileMenu DOM test; the backend reset tests originated in #157. Exact-SHA check-runs query returned zero runs. Source diff inspection found the replacement-character entries listed above.
- **Follow-up:** Fix the 12 corrupted translation values in the 11 affected catalogs and verify generated bindings with the project generator/CI. F1a is not considered fully verified until reviewer evidence confirms these changes; do not mark F1 or the wider PR ready based solely on this implementation commit.


## Commit #161 — verify F1a and reopen F1 for translation corruption (F1b)

- **SHA:** [d8b7c9dc39677b3226926ae5bf28fdcbe1823777](https://github.com/silicon-valley-mafia/TDrive/commit/d8b7c9dc39677b3226926ae5bf28fdcbe1823777)
- **Message/date:** review: F1a check at d2abe4d9, 3 defects fixed, new regression F1b (U+FFFD corruption) [skip ci] — Deepesh J, 2026-12-08 04:50:05 UTC.
- **Files:** `.review/REVIEW.md`; 34 additions.
- **Code changes/findings:** Reviewer marks all three F1a fixes in #160 verified: reset action is now inside the desktop-only guard and the mobile DOM test checks its absence; Go and TypeScript binding comments are attached to the correct functions; both UI strings exist in all 25 desktop catalogs. It then opens F1b: 12 U+FFFD occurrences across 11 locale files, including 11 pre-existing strings corrupted and one new Persian string. Lists the exact locale/key inventory and requires restoring the 11 existing values byte-for-byte from #157, re-writing the Persian string safely, and proving (a) no U+FFFD under frontend/src and (b) no removed lines in the i18n diff against #157.
- **Root cause/motivation:** The F1a localization edit modified whole multilingual files using a method that damaged multi-byte UTF-8 content. The reviewer requires a UTF-8-safe line insertion workflow and a pre-push U+FFFD gate.
- **Status:** **Review finding; F1/F1a accepted but F1 reopened until F1b is fixed.**
- **Classification:** Reviewer verification; localization corruption; UTF-8 integrity gate.
- **Pros/cons:** Identifies silent corruption beyond the newly added strings and specifies byte-preserving restoration and reproducible proof. It correctly treats this as a blocker even though the JSON files remain parseable.
- **Tests/validation:** The commit records source-diff inspection, not an executed test run. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #162 makes F1b the only permitted next task; #163 restores the affected translation values and provides the requested command output.

## Commit #162 — make translation restoration the only permitted next task

- **SHA:** [5af6d310d8561bf6d538b74ac42caba9c3e68cf2](https://github.com/silicon-valley-mafia/TDrive/commit/5af6d310d8561bf6d538b74ac42caba9c3e68cf2)
- **Message/date:** review: directive puts F1b (restore corrupted translations) before F2 [skip ci] — Deepesh J, 2026-12-08 04:50:09 UTC.
- **Files:** `.review/DIRECTIVE.md`; 4 additions and 3 deletions.
- **Code changes:** Supersedes the prior F1a-first directive with F1b as the sole immediate task: restore 11 existing translation values and the new Persian value, attach both proof-command outputs to AGENT-LOG.md, and do no other work until pushed. Marks F1/F1a verified pending F1b; leaves F2, F3, F7 proposal and T1/T3/T4 for the subsequent sequence. Requires `git grep -nP '\\x{FFFD}' -- frontend/src` to return no hits before every push touching non-ASCII files.
- **Root cause/motivation:** Stop further feature work until the multi-byte translation corruption introduced in #160 is corrected and proven absent.
- **Status:** **Reviewer directive only; State remains GO but scope is restricted to F1b.**
- **Classification:** Work-order priority; localization safety gate.
- **Pros/cons:** Establishes a clear quality gate for future locale changes and prevents F2 work from obscuring the regression. No product code changes.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #163 restores the damaged strings and records both requested proofs.

## Commit #163 — restore corrupted desktop translations with UTF-8-safe additions

- **SHA:** [3f4dd9f9402c3ac975c42c17bbcfade6e0420d4c](https://github.com/silicon-valley-mafia/TDrive/commit/3f4dd9f9402c3ac975c42c17bbcfade6e0420d4c)
- **Message/date:** F1b: restore corrupted desktop translations [skip ci] — Deepesh J, 2026-12-08 05:10:58 UTC.
- **Files:** `.review/AGENT-LOG.md` and 11 desktop locale catalogs; 53 additions and 33 deletions.
- **Code changes:** Restores the 11 pre-existing corrupted translation values from #157 and reinserts the two F1a additions in those restored catalogs. Rewrites the Persian default-cache sentence using JSON Unicode escapes so no existing multi-byte Persian file content needs to be rewritten. AGENT-LOG includes the command `git grep -nP '\\x{FFFD}' -- frontend/src` with no output/exit code 1 and a comparison filter against #157 with no removed i18n lines.
- **Root cause/motivation:** Apply the reviewer-mandated F1b restoration without reserializing entire locale files and corrupting other multilingual strings.
- **Status:** **Agent claims F1b fixed; reviewer later verifies it in #165.**
- **Classification:** Translation restoration; UTF-8-safe source edit; evidence log.
- **Pros/cons:** The restoration is limited to the exact corrupted values while preserving all original translations; the Persian new strings are encoded with JSON escapes to avoid byte damage. The agent log gives reproducible proof commands rather than a general assertion.
- **Tests/validation:** Reported proof 1: no U+FFFD under frontend/src. Reported proof 2: zero removed lines in the i18n diff against #157. These are agent-recorded outputs; the reviewer confirms the result in #165. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #165 marks F1/F1a/F1b VERIFIED and accepts F2 with three follow-ups; #164 has already introduced F2 in the chronological branch history.

## Commit #164 — add unavailable-cache startup notice, recovery actions and cache-folder upload errors

- **SHA:** [9e66bf7117ebad8cd192de1263daf777603e947e](https://github.com/silicon-valley-mafia/TDrive/commit/9e66bf7117ebad8cd192de1263daf777603e947e)
- **Message/date:** F2: report unavailable cache folders and provide recovery actions [skip ci] — Deepesh J, 2026-12-08 05:23:08 UTC.
- **Files:** backend datadir and tests; Wails binding/API; AppRoot.svelte and DOM tests; 25 desktop locale catalogs; 368 additions and 8 deletions.
- **Code changes:** Adds `cacheFolderDescription` and `withCacheFolderError`; `CreateCacheTemp` now wraps failures with the selected/default cache-folder description so upload/temp errors identify the unavailable folder. Exposes `GetCacheLocationStartupIssue` through a Wails binding and frontend API. AppRoot waits for lifecycle startup, then on desktop queries the captured startup cache issue and displays an accessible alert when a selected cache volume could not be loaded. The notice offers Choose again and Use default location. Choosing a new folder or deleting the custom preference replaces the notice with a restart-required status. Errors in either action route through the existing app notification system. On mobile the query/notice is skipped. Adds tests for unavailable-volume notice, both recovery buttons, mobile omission and error messages naming the selected folder; adds three localized strings to the desktop catalogs.
- **Root cause/motivation:** F2 from the reviewer found that an unavailable cache volume caused encrypted uploads, file upload staging and WebDAV PUT buffers to fail without a visible explanation or in-app recovery path; startup only printed the load error.
- **Status:** **F2 initial implementation; reviewer accepts core behavior but opens F2a follow-ups in #165.**
- **Classification:** Startup error UX; cache recovery; API/bindings; upload error propagation; desktop localization.
- **Pros/cons:** Surfaces the selected folder problem and gives the user two recovery paths without manually deleting cache-location.json. It keeps mobile out of unsupported desktop-cache controls. The initial notice cannot be dismissed, including after it transitions to the restart status; its body renders the raw untranslated Go error chain (including implementation details/path text); and its CSS uses `--fg`, `--border` and `--bg-panel` variables not present in the shared design token set. These are the three reviewer F2a findings. The folder error formatter uses `%q`, which later causes escaped backslashes in Windows paths as exposed by #170's F6a review.
- **Tests/validation:** Adds TestCreateCacheTempErrorNamesUnavailableCustomCacheFolder plus AppRoot DOM cases for recovery actions and mobile behavior. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #165 records F2 as fixed with F2a a1–a3 (dismiss button, translated/sanitized message, actual design tokens); F6 placement is separately promoted to blocker and prioritized next.

## Commit #165 — verify F1b/F2, assign F2a follow-ups and promote Settings placement to blocker

- **SHA:** [54df6ce97c57e738dfc6533f0cf323114f23cd2b](https://github.com/silicon-valley-mafia/TDrive/commit/54df6ce97c57e738dfc6533f0cf323114f23cd2b)
- **Message/date:** review: verify F1b + F2 at 9e66bf71; F6 promoted to blocker (move to Settings); merge master first [skip ci] — Deepesh J, 2026-12-08 05:26:25 UTC.
- **Files:** `.review/REVIEW.md`; 53 additions.
- **Code changes/findings:** Reviewer verifies F1b: whole-tree U+FFFD search has one hit in `backend/mountfs/names.go:175`, already present at the earlier head and intentional; frontend/src has none; compare #157...#163 shows zero removed locale lines. F1, F1a and F1b are marked VERIFIED. F2 is marked FIXED after checking the startup issue binding, locked startup error capture, cache-folder upload errors, mobile skip and both recovery buttons. F2a records three remaining issues: (a1) notice cannot be dismissed, including restart state; (a2) body shows raw untranslated Go error chain rather than a translated sentence with only the folder name; (a3) CSS uses nonexistent `--fg`, `--border`, `--bg-panel` rather than `--color-text`, `--color-border-soft`, `--color-surface-1`. The owner decision makes F6 a blocker: move the cache UI from ProfileMenu to a desktop-only Storage section in Settings, include current path/Change/Use default/Open folder, show restart status inline, show startup warning there, add Open Settings to the startup notice, remove profile-menu controls and stale SVG, add Settings DOM/E2E tests, and keep ProfileMenu byte-identical to master. The reviewer first requires merging current master commit d1f8b257 via a merge commit (no rebase/force-push).
- **Root cause/motivation:** Close F1, identify UX/accessibility polish for F2, and incorporate the owner's decision that cache management belongs in the Storage section rather than the profile menu.
- **Status:** **F1/F1a/F1b VERIFIED; F2 FIXED with F2a follow-ups; F6 promoted to blocker.**
- **Classification:** Reviewer verification; UX follow-ups; owner-directed product architecture change; merge-master requirement.
- **Pros/cons:** Provides explicit acceptance criteria and avoids expanding the startup notice's raw diagnostics into user-facing copy. It clearly separates the next blocker from lower-priority F2a and F3/F7/test tasks.
- **Tests/validation:** Review-level source inspection and command-output verification; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #166 updates the directive to merge master first, then move all cache-location UI into Settings; #167 merges master, #168 verifies it, and #169 implements F6.

## Commit #166 — issue the revised work order: merge master, then F6, F2a and remaining tasks

- **SHA:** [7588e1b7df7a68d4135f0e250d169acebfba2530](https://github.com/silicon-valley-mafia/TDrive/commit/7588e1b7df7a68d4135f0e250d169acebfba2530)
- **Message/date:** review: directive, merge master, then move cache location into Settings (F6) [skip ci] — Deepesh J, 2026-12-08 05:26:29 UTC.
- **Files:** `.review/DIRECTIVE.md`; 18 additions and 11 deletions.
- **Code changes:** Marks F1/F1a/F1b verified and F2 done pending F2a. Orders M (merge origin/master d1f8b257 with merge commit only), F6 (desktop Storage section and remove ProfileMenu controls), F2a, F3 decision/implementation, F7 proposal only, then T1/T3/T4. Defines one CI run after M+F6 on the fourth code commit or final F6 commit, whichever comes first, and one at the end of the round. Adds standing gates: empty U+FFFD grep, gofmt on changed Go files and vitest on changed frontend files. Explicitly leaves F4/F5 code/F8/F9/T2/T5/T6 out of scope.
- **Root cause/motivation:** Align agent work to the owner's F6 placement decision and preserve remaining round CI budget.
- **Status:** **Reviewer directive update only; State GO.**
- **Classification:** Scope/priority control; merge policy; CI run schedule; quality gates.
- **Pros/cons:** Gives a strict sequence and pre-push validation gates; disallows rebase/force-push and limits the round to two remaining CI runs. It intentionally defers F2a polish until after the Settings move, when the notice UI is being reshaped.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #167 performs the required master merge; #168 records reviewer verification.

## Commit #167 — merge master commit d1f8b257 into the feature branch

- **SHA:** [e8e140e690b38ae321fe06a0409931757ed0a4af](https://github.com/silicon-valley-mafia/TDrive/commit/e8e140e690b38ae321fe06a0409931757ed0a4af)
- **Message/date:** M: merge origin/master (d1f8b257) [skip ci] — Deepesh J, 2026-12-08 05:37:50 UTC.
- **Files:** Merge commit; 5,598 additions and 99 deletions in the merge diff. Major incoming areas include v2.4.0 release notes/build metadata, release workflow and packaging, README usage-privacy documentation, backend analytics recorder/sender/state and tests, app analytics notice, transfer metrics for upload/download/resumable paths and related service tests.
- **Code changes:** Merges the current master head `d1f8b257` into the work branch with a normal two-parent merge commit, bringing in the current 2.4.0 release line and its usage-statistics/analytics implementation plus packaging and build updates. This is upstream integration, not a standalone cache-location feature patch.
- **Root cause/motivation:** The owner/reviewer required the latest master changes—especially the SettingsWindow Usage privacy changes and release/MPV fixes—to be present before relocating cache controls into Settings.
- **Status:** **Master merge completed; reviewer verification follows in #168.**
- **Classification:** Merge commit; upstream integration; release/analytics/transfer-metrics baseline.
- **Pros/cons:** Avoids rebasing and keeps the feature branch based on the required current master ancestry. The merge brings substantial unrelated product surface (usage analytics, privacy notice, transfer metrics and v2.4.0 packaging) into the PR history; those changes should be attributed to master rather than credited to the cache-location implementation.
- **Tests/validation:** Commit message carries `[skip ci]` per the directive. Exact-SHA check-runs query returned zero runs. Reviewer later confirms compare `d1f8b257...e8e140e6` is behind_by 0 / ahead_by 167, no master-only files were reverted, the Usage privacy Settings row remains, no conflict markers exist, and U+FFFD remains only in the pre-existing intentional mountfs source entry.
- **Follow-up:** #168 records that verification; #169 then implements the F6 Settings move on top of this merge.

## Commit #168 — verify the master merge and retain the Settings privacy row

- **SHA:** [cad7bd4d0c5ec8fcd6aceebd49559195b994bca2](https://github.com/silicon-valley-mafia/TDrive/commit/cad7bd4d0c5ec8fcd6aceebd49559195b994bca2)
- **Message/date:** review: M (merge master) verified at e8e140e6 [skip ci] — Deepesh J, 2026-12-08 05:55:21 UTC.
- **Files:** `.review/REVIEW.md`; 9 additions.
- **Code changes/findings:** Reviewer marks M VERIFIED after comparing `d1f8b257...e8e140e6`: behind_by 0 and ahead_by 167. The changed-file set contains this PR's files plus `.review/*`; no master-only file was unintentionally reverted. The Usage privacy row added by master remains in SettingsWindow. No conflict markers exist. The U+FFFD search finds only the pre-existing `backend/mountfs/names.go:175` entry.
- **Root cause/motivation:** Record independent review of the required master merge before F6 code changes.
- **Status:** **Merge verified by reviewer.**
- **Classification:** Merge review; ancestry verification; conflict/revert check.
- **Pros/cons:** Provides evidence that master is fully merged and its Settings changes were retained. It is review-only and consumes no agent CI budget.
- **Tests/validation:** Reviewer-reported compare counts, file-set inspection, conflict-marker scan and U+FFFD scan; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #169 implements the Storage Settings UI against the verified SettingsWindow baseline.

## Commit #169 — move cache-location controls from ProfileMenu to desktop Settings → Storage

- **SHA:** [3b5a4dc6f3d26ab6f64200ecb901f20aa3f16961](https://github.com/silicon-valley-mafia/TDrive/commit/3b5a4dc6f3d26ab6f64200ecb901f20aa3f16961)
- **Message/date:** F6: move cache location into Settings and cover Storage actions — Deepesh J, 2026-12-08 06:08:36 UTC.
- **Files:** SettingsWindow/settings store/DOM tests; AppRoot; backend OpenCacheLocation API/tests/binding; i18n section-label catalogs; E2E settings spec/mocks; ProfileMenu and tests removed; outdated SVG preview deleted; review log. 391 additions and 242 deletions.
- **Code changes:** Adds a desktop-only `storage` SettingsSection with FolderCog icon, label catalog entries and Settings navigation. The Storage panel shows the current `getCacheLocation().directory` with a `(default)` suffix when base is empty; supports Change, conditional Use default, Open folder and inline restart status; displays startup cache-location issue as a warning. `OpenCacheLocation` validates the directory, then invokes Explorer/open/xdg-open with the selected path as a single argument (no shell interpolation). AppRoot's startup notice gains an Open Settings button targeting `storage`. Removes both cache controls, handlers, imports, cacheBusy state and DOM/E2E assertions from ProfileMenu; deletes the obsolete profile-menu screenshot SVG. Adds Settings DOM/E2E coverage for Storage navigation, path/warning display, conditional reset row and Change/Use default/Open folder calls. Reviewer later confirms ProfileMenu.svelte and its DOM test blobs match master byte-for-byte.
- **Root cause/motivation:** Owner decision in #165 required all cache-location configuration to live under Settings → Storage, not in the account/profile menu, and required a real folder-open action.
- **Status:** **F6 initial implementation; reviewer records one red CI run and opens F6a/F6b in #170.**
- **Classification:** Settings IA/UI; desktop-only controls; OS file-manager bridge; E2E and DOM tests; profile-menu cleanup.
- **Pros:** Aligns the feature with the application's Settings architecture; keeps unsupported controls off mobile; exposes the actual selected/default path; adds Open folder; removes obsolete menu/screenshot surface; uses direct process arguments to avoid shell injection.
- **Cons / risks:** `OpenCacheLocation` calls `command.Start()` followed by `command.Process.Release()`; this does not reap the child process and can leave a zombie on Linux. The command test compares `command.Path` to the bare executable name, but `exec.Command` resolves it through LookPath (e.g. `/usr/bin/xdg-open`), so the Linux/darwin subtests can fail on Linux. `withCacheFolderError` formats the folder with `%q`, escaping Windows backslashes in user-visible errors; `OpenCacheLocation` also uses `%q` for its non-directory message. The AppRoot Open Settings button is hard-coded English rather than using desktopText/catalogs. The Storage panel body is hard-coded English like other embedded Settings panels; reviewer allows that for now but explicitly requires Open Settings itself to be localized. The startup warning still cannot be dismissed, renders raw untranslated Go error text and uses nonexistent CSS tokens; these F2a defects remain to be fixed. The Settings copy also retains the generic status text where the F6 spec called for a dedicated inline message; the actual body is English, consistent with current embedded panels.
- **Tests/validation:** Adds/updates Settings DOM and E2E cases; includes TestCacheLocationOpenCommandPassesSelectedPathAsSingleArgument. Reviewer records workflow run [47999804635](https://github.com/silicon-valley-mafia/TDrive/actions/runs/47999804635) as the first CI run of the round: Android and Static/vulnerability analysis passed; Generated bindings, Tests/frontend build, Wails Windows/amd64 and targeted race detector failed; Linux/macOS builds, iOS, WebKit and Browser contracts were still running at review time. The current audit connector's exact-SHA check-runs query returned zero and its direct run lookup returned 404, so the above matrix is specifically attributed to the branch's reviewer record, not independently retrieved run details. Local Go/Vitest execution was recorded as BLOCKED in the agent log due DNS/clone access.
- **Follow-up:** #170 records four F6a blocker fixes: regenerate Wails bindings; stop `%q` path escaping; fix the command.Path test expectation; wait/reap the file-manager child. F6b asks to localize Open Settings. The same review corrects inaccurate agent-log references to two SHAs that are not on the branch and corrects the claim that an external reviewer made the master merge.

## Commit #170 — reviewer records F6 CI failures and assigns F6a/F6b corrections

- **SHA:** [f7c60b69f57f078940ecd1bbcf44c214a786fa56](https://github.com/silicon-valley-mafia/TDrive/commit/f7c60b69f57f078940ecd1bbcf44c214a786fa56)
- **Message/date:** review: F6 at 3b5a4dc6, CI run 1 red (4 jobs), F6a defects + log corrections [skip ci] — Deepesh J, 2026-12-08 06:15:30 UTC.
- **Files:** `.review/REVIEW.md`; 37 additions.
- **Code changes/findings:** Reviewer records workflow run 47999804635 as run 1 of the round budget. Android and static/vulnerability analysis passed; Generated bindings, Tests/frontend build, Wails build (Windows/amd64), and targeted race detector failed; Linux/macOS builds, iOS, WebKit and Browser contracts were still in progress at review time. It confirms ProfileMenu.svelte/DOM test match master, SVG deleted, Storage hidden on mobile, OpenCacheLocation binding ID hash and direct-argument process call. It corrects two AGENT-LOG inaccuracies: SHAs `89e6560` and `768835b` do not exist on this branch (F6 was one commit, #169), and the master merge was not authored by an external reviewer—Deepesh authored #167. It requires all future SHAs in the agent log to be accompanied by `git log --oneline` evidence. F6a blocker list: (a1) regenerate bindings using `wails3 generate bindings -clean=true -ts -i`, do not hand-edit; (a2) replace `%q` when formatting user-visible Windows paths in `withCacheFolderError` and OpenCacheLocation; (a3) change the test to assert `filepath.Base(command.Args[0])` or the argument instead of `command.Path`, then capture actual Linux internal/app test output; (a4) reap the file-manager child with `command.Wait()` in a goroutine instead of Process.Release. F6b asks to localize the AppRoot Open Settings action; the other embedded Storage panel body may remain English for now, and the Open folder row may remain as designed. Local Go/Vitest tests are documented as BLOCKED because DNS prevented cloning/running the repository locally.
- **Root cause/motivation:** Independent review of the new Settings implementation plus the scheduled CI run exposed a mix of generated-code drift, Windows path formatting, test portability and child-process lifecycle defects.
- **Status:** **F6 remains a blocker until F6a/F6b are addressed and verified.**
- **Classification:** Reviewer CI report; generated bindings; Windows path UX; portable Go tests; subprocess lifecycle; localization; audit-log accuracy.
- **Pros/cons:** Turns the red CI jobs into actionable defects and records which parts of F6 were correctly implemented. The current GitHub connector did not return check-runs for the exact F6 SHA and a direct API lookup for run 47999804635 returned 404; therefore its detailed run matrix is retained as reviewer-recorded evidence, not independently re-fetched in this audit.
- **Tests/validation:** Reviewer source inspection plus recorded run 47999804635; exact-SHA check-runs query returned zero and direct run endpoint was unavailable. Local Go/Vitest status was BLOCKED per the agent log, not PASS.
- **Follow-up:** Continue at #171 with the current reviewer directive and resolve F6a/F6b plus F2a in the assigned order. The review specifies a single batch of up to four code commits, with only the fourth triggering the next CI run; do not re-run or trigger CI outside that budget.


## Commit #171 — authorize parallel F6a/F2a/F3 work and define the next CI batch

- **SHA:** [7130dfbb9beb19acc195583ab4c27cedf37081c6](https://github.com/silicon-valley-mafia/TDrive/commit/7130dfbb9beb19acc195583ab4c27cedf37081c6)
- **Message/date:** review: directive, F6a (red CI) + F2a + F3 in parallel, one CI run on the 4th code commit [skip ci] — Deepesh J, 2026-12-08 06:15:34 UTC.
- **Files:** `.review/DIRECTIVE.md`; 22 additions and 15 deletions.
- **Code changes:** Confirms F1/F1a/F1b/M verified and F6 structurally moved to Settings but blocked by red CI. Authorizes F6a fixes (regenerate Wails bindings, path-formatting fix, command test fix, child-process Wait), F6b Open Settings localization, F2a dismissible/translated/design-token changes, and F3 decision+implementation in parallel while prior CI completes. The batch should run only once per four code commits; first three `[skip ci]`, fourth triggers. F7 proposal and T1/T3/T4 are deferred until CI is green.
- **Root cause/motivation:** Convert the F6 review into a constrained recovery batch, preserving the CI budget while allowing independent functional fixes to proceed.
- **Status:** **Reviewer directive update; State GO.**
- **Classification:** Work-order governance; CI cadence; parallel task authorization.
- **Pros/cons:** Explicitly lists the four F6a defects and F2a/F3 scope and preserves a single CI run for a four-code-commit batch. The directive still says bindings must be regenerated, not hand-edited, and keeps F7/testing behind green CI.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #172 fixes the path formatting, command test, child wait and generated-comment mismatch; #173 subsequently changes the owner plan to build functional work first and localize only after Phase A is verified.

## Commit #172 — fix Windows path formatting, command test and file-manager process reaping

- **SHA:** [87c5d21d42bfd161925114f3990db999852a8ba0](https://github.com/silicon-valley-mafia/TDrive/commit/87c5d21d42bfd161925114f3990db999852a8ba0)
- **Message/date:** F6a: fix cache path errors and process handling [skip ci] — Deepesh J, 2026-12-08 06:26:34 UTC.
- **Files:** `.review/AGENT-LOG.md`; backend/datadir/datadir.go; generated Wails bindings; internal/app/cache_location.go and tests; 31 additions and 13 deletions.
- **Code changes:** Replaces `%q` with `%s` in user-visible cache folder/path errors, including withCacheFolderError, OpenCacheLocation's non-directory error, cacheLocationUnavailableError, preference-file regular-file error and cache-marker regular-file error. Changes TestCacheLocationOpenCommandPassesSelectedPathAsSingleArgument to check `filepath.Base(command.Args[0])` instead of command.Path, while retaining the one-argument selected-directory assertion. Replaces `command.Process.Release()` with a goroutine calling `command.Wait()` so the spawned file-manager process is reaped. Updates the two checked-in generated binding comments for GetCacheLocationStartupIssue and UseDefaultCacheLocation to match the expected generator output.
- **Root cause/motivation:** F6's first CI run exposed escaped Windows path rendering, Linux command lookup path differences, an unreaped child process and generated binding comment drift.
- **Status:** **F6a implementation changes made; reviewer accepts a2/a3/a4 and accepts the binding text update pending CI.**
- **Classification:** Windows error formatting; cross-platform command test; subprocess lifecycle; generated binding consistency; audit log.
- **Pros/cons:** Displays selected paths without Go-quoted escape sequences, makes the command test portable across LookPath resolution and reaps the file manager. The bindings were hand-copied to match the CI generator diff because the Wails generator was unavailable in the Git-only session; no local generation is claimed, and the Generated bindings job remains the arbiter. The Wait goroutine intentionally ignores the child exit status, because opening a file manager is fire-and-forget; errors starting/releasing the process are still returned synchronously.
- **Tests/validation:** Agent log records the actual Windows test failure and Linux failures for `/usr/bin/open` and `/usr/bin/xdg-open`; the updated Go test now checks basename. Local Go/TS tests remained BLOCKED by DNS/repository clone access. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #174 confirms three F6a corrections and leaves bindings pending CI; #173 revises the sequence so functional work is completed before localization.

## Commit #173 — establish Phase A functional work before Phase B translations

- **SHA:** [308839316380a63a095306870101476b1d830160](https://github.com/silicon-valley-mafia/TDrive/commit/308839316380a63a095306870101476b1d830160)
- **Message/date:** review: directive, owner rule: build first, translations last [skip ci] — Deepesh J, 2026-12-08 06:34:42 UTC.
- **Files:** `.review/DIRECTIVE.md`; 27 additions and 19 deletions.
- **Code changes:** Records the owner's new sequence: Phase A must stabilize functional code before any locale catalog edits. Until Phase B, no strings may be added to `frontend/src/ui/i18n/catalogs/**`; English literals are permitted while preserving existing desktopText/translate wrappers. Every new/changed user-facing string must be listed in AGENT-LOG under `Strings to localize`. Phase A includes finishing F6a, functional F2a (dismissal, design tokens, clear folder message), F3 decision+code, F4 route mount write staging to the selected cache or document why not and inventory other disk-heavy paths, and F5 best-effort logout with unavailable cache plus cleanup of previous cache roots. CI is one run per four code commits. Phase B localizes F6b, F2a notice text and the string inventory after Phase A is green/verified. Phase C handles F7 proposal and T1/T3/T4/T2/T5.
- **Root cause/motivation:** Avoid repeated UTF-8 corruption from editing locale files during active functional/debugging changes and make all localization a single later pass.
- **Status:** **Owner workflow/phase directive only; State GO.**
- **Classification:** Release workflow; localization sequencing; expanded functional scope.
- **Pros/cons:** Reduces repeated touching of non-ASCII catalogs and creates a complete string inventory for a later localization pass. It expands the authorized Phase A scope to F4 and F5 implementation, which had previously been deferred, so code work must still stay within this updated directive and CI budget.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #174 records reviewer acceptance of F6a and repeats the Phase A/Phase B split; #175 implements the functional F2a notice fixes without catalog changes.

## Commit #174 — review F6a fixes and accept bindings pending the next CI run

- **SHA:** [e1945801d20e5fcd440baa6b29db0df754b35466](https://github.com/silicon-valley-mafia/TDrive/commit/e1945801d20e5fcd440baa6b29db0df754b35466)
- **Message/date:** review: F6a check at 87c5d21d; owner plan change (build first, i18n last) [skip ci] — Deepesh J, 2026-12-08 06:35:05 UTC.
- **Files:** `.review/REVIEW.md`; 16 additions.
- **Code changes/findings:** Reviewer marks F6a a2 fixed because touched path messages no longer use `%q`; a3 fixed because the test uses `filepath.Base(command.Args[0])` and the recorded `/usr/bin/open`/`/usr/bin/xdg-open` failures confirm the diagnosis; a4 fixed because Process.Release is replaced by Wait in a goroutine. a1 is accepted pending CI: the agent hand-copied the binding comments from generator output because Wails is unavailable in the Git-only environment; CI's Generated bindings job must decide. The owner plan is reiterated: Phase A functional work first, Phase B translations only after Phase A is green and verified.
- **Root cause/motivation:** Independently verify #172 and explicitly distinguish the fixes supported by source inspection from generated-binding validity that needs CI.
- **Status:** **Three F6a defects fixed; generated binding consistency pending CI.**
- **Classification:** Reviewer verification; generator/CI dependency; work-plan update.
- **Pros/cons:** Records the exact failure output and avoids falsely claiming the binding generator ran locally. Keeps non-ASCII edits deferred until the later translation phase.
- **Tests/validation:** Review inspection and copied failure output; no exact-SHA check-runs returned.
- **Follow-up:** #175 addresses the functional F2a items without touching catalogs; #177 later adds a missing Go error-contract test and flaky DOM wait.

## Commit #175 — make the startup cache notice dismissible and diagnostic without exposing raw errors by default

- **SHA:** [d0b690e1efbc74f42f4b1d589be0e3fa2445fa32](https://github.com/silicon-valley-mafia/TDrive/commit/d0b690e1efbc74f42f4b1d589be0e3fa2445fa32)
- **Message/date:** F2a: make startup cache notice actionable and dismissible [skip ci] — Deepesh J, 2026-12-08 06:45:40 UTC.
- **Files:** `.review/AGENT-LOG.md`, frontend/src/ui/app/AppRoot.svelte and AppRoot.dom.test.ts; 130 additions and 30 deletions.
- **Code changes:** Converts the unavailable-cache notice state into an explicit variant carrying a human-readable message and raw-details string. Parses the backend message prefix to extract the folder; defaults to “The configured cache folder is unavailable.” when the folder is unspecified, or shows “The cache folder {folder} is unavailable.” when known. Adds a close/dismiss control that removes both unavailable and restart status notices. Moves the raw Go error chain into a collapsed HTML Details disclosure. Replaces the invalid --fg/--border/--bg-panel fallbacks with actual design tokens for border/surface/text/radius/spacing/type/control/focus. Adds DOM coverage for dismissing the unavailable state, keeping raw details collapsed and dismissing the restart state. No locale catalogs are changed; all new/changed text is inventoried for Phase B.
- **Root cause/motivation:** Addresses F2a findings from #165: notice had no dismissal, showed raw untranslated implementation error text and used design variables absent from the shared style system.
- **Status:** **Reviewer later marks the functional F2a core FIXED, with a contract test and one async DOM wait still requested in #177.**
- **Classification:** Startup recovery UX; disclosure/accessibility; design-system token alignment; DOM tests.
- **Pros/cons:** Users see a concise folder-specific message; diagnostics remain available on demand; notice can be dismissed in either state; styling aligns with the established theme tokens. The UI parses a formatted Go error string (`Cache folder <path> is unavailable: <cause>`) to recover the path, creating a coupling to exact backend wording. The reviewer therefore requires a Go contract test in #177. The new asynchronous dismissal DOM assertion lacks vi.waitFor until #180. Localization is intentionally deferred per #173.
- **Tests/validation:** Adds DOM tests for dismissing unavailable state, checking the raw error is inside collapsed Details, transitioning by Choose again, and dismissing restart state. Agent log reports git diff --check clean, U+FFFD grep empty and `var(--fg` absent; Go/Vitest remain BLOCKED locally. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #177 asks for a Go contract test pinning the error message and `vi.waitFor` around the final assertion; #178 folds both into the next code commit; #179/#180 implement those test changes.

## Commit #176 — add a ten-minute agent heartbeat and reasoned early-CI rule

- **SHA:** [d0c8a756f57196ea6ee93135cf9ec30e7b22125d](https://github.com/silicon-valley-mafia/TDrive/commit/d0c8a756f57196ea6ee93135cf9ec30e7b22125d)
- **Message/date:** review: owner rules, 10-minute commit heartbeat + reasoned early CI trigger [skip ci] — Deepesh J, 2026-12-08 06:46:03 UTC.
- **Files:** `.review/DIRECTIVE.md` and `.review/README.md`; 14 additions.
- **Code changes:** Adds an agent-only heartbeat: while State GO, at least one commit every ten minutes. If no code is ready, an AGENT-LOG-only `[skip ci]` progress commit records current work, completed work and blockers; no heartbeat is required under STOP/WAIT. Adds an early-CI exception before the fourth code commit only when the commit message body carries `CI-reason:` and the same reason is repeated in AGENT-LOG. Valid reasons include code verifiable only by CI (bindings/platform-specific), a red job blocking work, or building on uncertain code; early runs reset the four-commit counter and can be rejected by the reviewer. The directive says F6a completion qualifies because bindings require CI verification.
- **Root cause/motivation:** Keep the reviewer/owner informed during long GO periods while preserving a bounded CI budget and making early CI requests auditable.
- **Status:** **Process/governance update only.**
- **Classification:** Agent progress heartbeat; CI budget exception; reviewer enforcement.
- **Pros/cons:** Adds a liveness signal without forcing half-broken code commits and defines a narrow reasoned CI exception. It increases process overhead and requires accurate timestamps/logs; an early run without the literal CI-reason body line is not compliant.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #177 records the first 13-minute heartbeat gap as a warning and checks AGENT-LOG append-only compliance.

## Commit #177 — verify F2a, request two test follow-ups and record process warnings

- **SHA:** [0595aa2147b82633b95650604b40be3bcb12b136](https://github.com/silicon-valley-mafia/TDrive/commit/0595aa2147b82633b95650604b40be3bcb12b136)
- **Message/date:** review: F2a check at d0b690e1, heartbeat gap, AGENT-LOG rewrite [skip ci] — Deepesh J, 2026-12-08 06:56:50 UTC.
- **Files:** `.review/REVIEW.md`; 43 additions.
- **Code changes/findings:** Reviewer marks functional F2a in #175 fixed: notice dismissible in both states, actual theme tokens used, human-readable folder sentence shown, raw error kept behind collapsed Details, and no locale catalog touched. Requests F2a-1: add a Go test pinning `cacheLocationUnavailableError("/mnt/archive", errors.New("device is missing"))` to the exact unquoted path sentence, and update the stale fixture in cache_location_test.go that still contains quoted `%q` format. Requests F2a-2: add `await vi.waitFor` to the final cache-notice dismissal assertion to avoid consuming CI on timing flakiness. Optional shadow token improvement is low priority. Process: records a first heartbeat gap of 13+ minutes after #175 as a warning (rule was newly added); identifies that #175 rewrote earlier AGENT-LOG sections instead of appending a correction. The reviewer does not revert it but says all future corrections must be appended as `### Correction <UTC>`. Batch count: #172 is code commit 1, #175 commit 2; next F3 is #3 and F4 #4 triggers the next CI run, or reasoned early trigger after F3.
- **Root cause/motivation:** Verify F2a and harden the error-string contract and async DOM-test determinism, while enforcing the new process rules.
- **Status:** **F2a functional changes fixed pending two tests; process warning recorded, not a strike for the first heartbeat gap.**
- **Classification:** Review verification; Go error-format contract; frontend async-test determinism; append-only/heartbeat compliance.
- **Pros/cons:** Keeps functional UI fixes separate from the exact-message contract and test timing requests. Highlights that F2a's UI parses backend error wording; the Go test protects this contract. The agent log was corrected in place rather than appended, violating the append-only rule; the reviewer says not to repeat the behavior.
- **Tests/validation:** Source review only; no CI run result attached to this review commit. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #178 adds F2a-1/F2a-2 to the next code commit and reiterates append-only; #179/#180 implement them. Note the later gap from the 06:57 GO directive (#178) to 08:19 code commits (#179/#180) exceeds the ten-minute heartbeat period; no heartbeat commit appears in this intervening history.

## Commit #178 — update the GO directive with two F2a test follow-ups and append-only rule

- **SHA:** [10cea06d572015ffa62e746667630bc8686d78bd](https://github.com/silicon-valley-mafia/TDrive/commit/10cea06d572015ffa62e746667630bc8686d78bd)
- **Message/date:** review: directive 06:59, F2a checked, follow-ups folded into the next code commit [skip ci] — Deepesh J, 2026-12-08 06:57:04 UTC.
- **Files:** `.review/DIRECTIVE.md`; 4 additions and 4 deletions.
- **Code changes:** Marks F6a/F2a implementation items done/checked pending CI; adds F2a-1 Go error-output contract test and stale fixture update, F2a-2 asynchronous vi.waitFor around the DOM dismissal assertion, and restates that corrections to AGENT-LOG must be appended, never edited in place. Next order: F2a test follow-ups in one code commit, F3 decision/code, F4 mount staging, F5 best-effort logout/previous cache cleanup. It preserves Phase B translation work until Phase A is green and reviewer-verified.
- **Root cause/motivation:** Incorporate the review's two remaining F2a requests into the next code commit without using additional dedicated CI runs.
- **Status:** **Reviewer directive only; State GO.**
- **Classification:** Work-order update; testing requirements; append-only compliance.
- **Pros/cons:** Avoids spending CI on test-only follow-ups and sets the next functional priorities. The heartbeat remains active while State GO; the later 06:57→08:19 gap is not explained by this directive.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #179 adds the Go helper contract test and fixes the old fixture; #180 makes the final DOM assertion wait.

## Commit #179 — pin the unavailable-cache error text in a platform-aware Go test

- **SHA:** [7a961812c6ae8116b4bee590307f0a4ecfbf809d](https://github.com/silicon-valley-mafia/TDrive/commit/7a961812c6ae8116b4bee590307f0a4ecfbf809d)
- **Message/date:** F2a: pin unavailable cache location error — Deepesh J, 2026-12-08 08:19:37 UTC.
- **Files:** internal/app/cache_location_test.go; 10 additions and 1 deletion.
- **Code changes:** Adds TestCacheLocationUnavailableErrorNamesSelectedFolder. It calls cacheLocationUnavailableError with base `/mnt/archive` and error `device is missing`, then asserts the exact output `Cache folder <filepath.Join(base, "TDrive")> is unavailable: device is missing`, constructing the expected path with filepath.Join so separators follow the host OS. Updates TestGetCacheLocationStartupIssueReturnsCapturedIssue fixture from the old quoted `%q` format to the unquoted `%s` format.
- **Root cause/motivation:** F2a UI parses the prefix/suffix of the cache error to extract a folder. The reviewer requires a backend contract test to prevent harmless wording/quoting edits from silently breaking that UI.
- **Status:** **F2a-1 Go contract regression added; awaiting test execution/CI.**
- **Classification:** Go unit test; error-format contract; cross-platform path expectation.
- **Pros/cons:** Locks down the exact user-visible string and uses filepath.Join so the same test describes native path separators. The test only pins one representative path/error and does not test the generic `the configured cache folder` branch or paths containing the phrase ` is unavailable:`.
- **Tests/validation:** Adds TestCacheLocationUnavailableErrorNamesSelectedFolder and updates the stale fixture; exact-SHA check-runs and workflow-run queries returned no results. The commit message omits `[skip ci]` even though it is code commit 3 of the current batch (#172, #175, #179) and contains no `CI-reason:` body. Under #176's policy, an early run at commit 3 would require that explicit reason; actual CI consumption could not be retrieved.
- **Follow-up:** #180 adds the missing asynchronous wait to the final DOM removal assertion; as code commit 4 it is the expected scheduled CI trigger for the batch.

## Commit #180 — wait for Svelte DOM teardown in the notice-dismissal test

- **SHA:** [7577b1c44c954ebd9c8475c6b706de4511de1b9d](https://github.com/silicon-valley-mafia/TDrive/commit/7577b1c44c954ebd9c8475c6b706de4511de1b9d)
- **Message/date:** F2a: await cache notice dismissal in DOM test — Deepesh J, 2026-12-08 08:19:43 UTC.
- **Files:** frontend/src/ui/app/AppRoot.dom.test.ts; one addition and one deletion.
- **Code changes:** Wraps the final assertion after clicking the notice dismiss button in `await vi.waitFor(() => expect(...).toBeNull())`, matching the wait pattern already used in the earlier dismissal test.
- **Root cause/motivation:** The Svelte state update/unmount may not be reflected synchronously in the test DOM immediately after click; a direct assertion could flake in CI.
- **Status:** **F2a-2 async test-stability correction.**
- **Classification:** Frontend DOM test; async rendering synchronization.
- **Pros/cons:** Waits for the actual DOM teardown rather than relying on synchronous rendering timing. It does not change application behavior.
- **Tests/validation:** One test assertion updated. As code commit 4 after #172 and #175, this is the scheduled CI-trigger commit. Exact-SHA check-runs and workflow-run queries returned no results, so the actual run result/budget consumption is unknown.
- **Follow-up:** Continue at #181; recheck current DIRECTIVE.md before any further work and do not assume Phase A or F2a is VERIFIED until the scheduled CI result and reviewer response are recorded.


## Commit #181 — close the F2a round and record test-execution limits

- **SHA:** [1f4b635c4348998f5a9546db105459454e2c8a8c](https://github.com/silicon-valley-mafia/TDrive/commit/1f4b635c4348998f5a9546db105459454e2c8a8c)
- **Message/date:** docs: record F2a follow-ups [skip ci] — Deepesh J, 2026-12-08 08:19:45 UTC.
- **Files:** `.review/AGENT-LOG.md`; 12 additions.
- **Code changes:** Adds the Round 2 completion record: F2a-1 (Go cache-folder error contract test and stale fixture correction) and F2a-2 (wait for the DOM notice dismissal) are marked implemented, but Go/Vitest execution remains blocked in the GitHub API-only session. It states no external PR comments/formal review submissions were present and that `.review/DIRECTIVE.md` / `.review/REVIEW.md` are the active review record.
- **Root cause/motivation:** Close the small F2a test follow-ups assigned in #178 and preserve the reason no local execution proof is available.
- **Status:** **Round 2 agent-log record only; the test code exists but is not locally executed.**
- **Classification:** Review evidence; test-execution status; round bookkeeping.
- **Pros/cons:** Explicitly distinguishes implementation from test execution and avoids claiming a pass. The “Head after this round” field remains a placeholder pending the relevant commit response, so the entry is not a complete git-log-based handover by itself.
- **Tests/validation:** Reports Go/Vitest blocked; exact-SHA check-runs and PR workflow-run queries returned zero results.
- **Follow-up:** #182 records the F3 marker policy decision; #184 implements F4 and #186–#187 implement/test the F5 logout change.

## Commit #182 — decide to retain marker validation for RAM-disk cache recovery

- **SHA:** [916376e17a1dc07b185ed8e0f20e2d2ef0350b3e](https://github.com/silicon-valley-mafia/TDrive/commit/916376e17a1dc07b185ed8e0f20e2d2ef0350b3e)
- **Message/date:** docs: record F3 fail-closed recovery decision [skip ci] — Deepesh J, 2026-12-08 08:20:16 UTC.
- **Files:** `.review/AGENT-LOG.md`; 7 additions.
- **Code changes:** Records F3 decision **(c)**: keep the selected-volume marker and fail-closed behavior. A missing marker cannot be automatically recreated simply because a directory is empty and writable: after an ordinary mount disappears, the underlying mount-point directory can itself be empty and writable. Recreating the marker could therefore authorize writes to the system disk instead of the re-mounted device. A recreated RAM disk must be selected again via Choose again, which writes a new marker on the active mounted filesystem.
- **Root cause/motivation:** Address the reviewer’s RAM-disk-after-reboot concern without weakening the protection against unmounted mount-point writes.
- **Status:** **Policy decision recorded; no product code change.**
- **Classification:** Recovery policy; cache-volume identity; fail-closed behavior.
- **Pros/cons:** Preserves the fail-closed safety guarantee and gives users an explicit recovery route. It means RAM-disk contents are disposable and the user must reselect after the RAM disk is recreated; the PR/architecture description must set that expectation clearly.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #183 clarifies the decision in the log; #185 documents it in cache-storage architecture docs.

## Commit #183 — clarify and correct the F3 marker recovery decision in the agent log

- **SHA:** [df3152bd38a1a48752292cc89fb2a4039d00575a](https://github.com/silicon-valley-mafia/TDrive/commit/df3152bd38a1a48752292cc89fb2a4039d00575a)
- **Message/date:** docs: record F3 marker recovery decision [skip ci] — Deepesh J, 2026-12-08 08:21:06 UTC.
- **Files:** `.review/AGENT-LOG.md`; 9 additions.
- **Code changes:** Adds a timestamped correction that repeats F3 decision (c), explaining the empty/writable mount-point ambiguity and requiring the user to select the mounted RAM disk again before cache writes resume. It also clarifies that the contents API did not provide local `git log` output for the earlier F2a commits; the agent-log text should point to the actual commit history instead of implying those contents writes produced a locally captured log.
- **Root cause/motivation:** Correct an ambiguous/incomplete earlier log record and state the same F3 policy explicitly in a corrected section.
- **Status:** **Review-log correction only.**
- **Classification:** Audit-log correction; cache recovery policy.
- **Pros/cons:** Makes the selected decision and rationale explicit. It repeats the decision already introduced in #182, so the log now contains duplicated statements rather than one concise canonical decision; the added correction also acknowledges the limits of the earlier SHA evidence.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #185 moves the F3 decision and F4 storage behavior into the architecture documentation.

## Commit #184 — route mounted-drive write staging through the selected cache directory

- **SHA:** [70aa21981bbd6e18512f3850de722bbe18e4793b](https://github.com/silicon-valley-mafia/TDrive/commit/70aa21981bbd6e18512f3850de722bbe18e4793b)
- **Message/date:** F4: stage mounted writes in configured cache — Deepesh J, 2026-12-08 08:21:09 UTC.
- **Files:** `backend/mountcontroller/writer.go`; 3 additions and 3 deletions.
- **Code changes:** Replaces `os.UserCacheDir()` as the mount writer's `StagingRoot` with `datadir.CacheDir()`. On failure, the returned configuration error now wraps both `ErrInvalidConfiguration` and the underlying cache-resolution error (`%w` for each), rather than returning only a generic “writable cache directory is unavailable”. Removes the `os` import and adds `backend/datadir`.
- **Root cause/motivation:** Reviewer F4 identified that large writes through the mounted drive were still staged on the system disk using an independently resolved OS cache path, so selecting a second drive for TDrive's cache did not move this high-volume staging workload.
- **Status:** **F4 source change implemented; execution/build evidence unavailable in the current audit.**
- **Classification:** Mount write staging; selected cache routing; error propagation.
- **Pros/cons:** Aligns mount write staging with the same configured cache policy used by uploads, thumbnails and updater data, and preserves the underlying error for diagnosis. If the selected volume is unavailable, mounting/writes now fail through the centralized cache path rather than silently staging elsewhere; this is consistent with the fail-closed policy but must be surfaced clearly to users.
- **Tests/validation:** No test file changed in this commit. Exact-SHA check-runs query returned zero runs. The agent’s later #189 correction reports that this commit triggered a CI run described as run 255 and that it was cancelled; this is agent-reported evidence, not independently retrieved by the current GitHub workflow API query.
- **Follow-up:** #185 documents the new mount staging path; #188 inventories the remaining disk-heavy paths and records F4 as implemented/test blocked.

## Commit #185 — update cache-storage documentation for Settings, RAM disks and mount staging

- **SHA:** [0176c44209d2b7575f9aad7e879b0b7f5137aede](https://github.com/silicon-valley-mafia/TDrive/commit/0176c44209d2b7575f9aad7e879b0b7f5137aede)
- **Message/date:** docs: clarify RAM disk cache recovery and staging — Deepesh J, 2026-12-08 08:21:11 UTC.
- **Files:** `docs/architecture/cache-storage.md`; 17 additions and 15 deletions.
- **Code changes:** Moves the feature description from ProfileMenu to Settings → Storage; explains that GUI and standalone CLI use the same cache preference; states upload and mount-write staging follow the selected volume; notes that existing cache files are not migrated and remain at the old location; describes Use default and Open folder. Removes the now-deleted profile-menu SVG preview and accompanying text. Rewrites the RAM disk note to explain that TDrive deliberately does not recreate a missing marker: an empty, writable mount-point folder beneath the system volume can look the same as a newly recreated empty RAM disk, so the user must reselect the mounted RAM disk using Choose again.
- **Root cause/motivation:** Bring the architecture guide and PR-facing feature description into alignment with F3 decision (c), the F4 mount writer change and F6's move to Settings.
- **Status:** **Documentation only; aligns stated behavior with current implementation.**
- **Classification:** Cache storage architecture; RAM-disk recovery; storage-path inventory; UI documentation.
- **Pros/cons:** Makes the marker recovery trade-off explicit and removes obsolete account-menu placement details. It also explicitly says old cache data is not migrated/deleted, which leaves a privacy/cleanup concern for later F5 work.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #188 records the full F4 disk-path inventory and clarifies F5's remaining prior-cache cleanup limitation.

## Commit #186 — make full-logout cleanup of disposable cache data best-effort

- **SHA:** [29c019b5b4430e3e7cb2aea108ed527c4e703338](https://github.com/silicon-valley-mafia/TDrive/commit/29c019b5b4430e3e7cb2aea108ed527c4e703338)
- **Message/date:** F5: make full logout cache cleanup best-effort — Deepesh J, 2026-12-08 08:24:16 UTC.
- **Files:** `backend/auth/logout.go`; 17 additions and 19 deletions.
- **Code changes:** Adds a local `cleanup(label, err)` helper in LogoutFull that emits `slog.Warn` for cache cleanup errors instead of returning early. Thumbnail cache removal, temporary cache cleanup, photo-backup staging cleanup and desktop photo staging cleanup all become best-effort. On iOS, failure to resolve the native OS cache directory or remove `TDrivePhotoBackup` is also logged rather than aborting logout. The persistent account/session/config cleanup still runs first and remains required; user-selected source folders are not removed.
- **Root cause/motivation:** Reviewer F5 identified that when the selected removable cache volume disappears, full logout could delete persistent account state and then return on the first cache-cleanup error, leaving the user half logged out. Cache data is disposable, so its cleanup must not block the security-sensitive logout completion.
- **Status:** **Best-effort cache cleanup implemented; prior-location cache cleanup on switching is not implemented by this commit.**
- **Classification:** Logout lifecycle; disposable cache cleanup; failure tolerance.
- **Pros/cons:** Lets full logout complete even with an unavailable selected cache and continues attempting other independent cleanup operations after one failure. Cache residue can remain when the volume is missing; warning logs are the only indication. The logger records the underlying `error` object, which may include a path; this is a diagnostic privacy consideration under the project’s broader path-redaction policy, although this commit does not change the trace logger.
- **Tests/validation:** No test file changed in this commit; #187 adds the missing-volume regression. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #187 verifies persistent state is removed while an unavailable custom cache preference remains active; #188 records that old cache data after a location switch remains unresolved.

## Commit #187 — test full logout when the selected custom cache volume is missing

- **SHA:** [266866d0bde1c992b36c24a88d3d9c14990707d9](https://github.com/silicon-valley-mafia/TDrive/commit/266866d0bde1c992b36c24a88d3d9c14990707d9)
- **Message/date:** F5: cover full logout with missing cache volume — Deepesh J, 2026-12-08 08:24:18 UTC.
- **Files:** `backend/auth/logout_test.go`; 30 additions.
- **Code changes/tests:** Adds a test case that creates persistent session/config/db files, creates a selected custom cache with a valid marker and private thumbnail, sets it as the custom cache, removes the selected-volume directory entirely, then calls `ClearUserData(LogoutFull)`. It requires the call to succeed, all persistent account-state files to be gone, and `datadir.CustomCacheConfigured()` to remain true (logout must not silently reset the missing selected cache preference).
- **Root cause/motivation:** Verify the #186 best-effort semantics and ensure logout does not turn an unavailable custom cache into a default-cache fallback/reset.
- **Status:** **Regression test added; local execution/CI result not established.**
- **Classification:** Logout missing-volume regression; fail-closed cache state.
- **Pros/cons:** Protects against partial logout and unintended preference reset. The test checks persistent file removal and preference state; it does not assert warning-log content or inspect exactly which stale cache files remain on the removed volume/mount-point fallback.
- **Tests/validation:** Adds one subtest to TestClearUserData. Exact-SHA check-runs query returned zero runs. The agent’s #189 log says its CI trigger was queued as run 257 at the time of that log; current workflow-run lookup returned none, so the queued status is not independently confirmed.
- **Follow-up:** #188 documents F5 as only a partial fix and leaves safe deletion of the previous cache location as an open reviewer decision.

## Commit #188 — record Phase A status, disk-path inventory and the unresolved old-cache cleanup decision

- **SHA:** [81185dd913205d970b957f854d01053af6f5207b](https://github.com/silicon-valley-mafia/TDrive/commit/81185dd913205d970b957f854d01053af6f5207b)
- **Message/date:** docs: record Phase A progress and F5 limitation [skip ci] — Deepesh J, 2026-12-08 08:24:51 UTC.
- **Files:** `.review/AGENT-LOG.md`; 33 additions.
- **Code changes:** Adds a Round 3 completion record. F3 decision (c) recorded; F4 marked implemented/test blocked; F5 marked partial fix/test blocked. Inventories storage paths: thumbnails, photo-backup stage, app-owned upload/encryption/rendition/WebDAV scratch, mount staging under configured cache, updater payloads, in-memory mount read/directory snapshots, destination-local downloads/folder staging, session-only video thumbnail workspaces in os.TempDir, and durable journals in persistent app data. Explains that Settings only persists the new cache preference: existing cache consumers and mounted sessions keep the startup cache root until process restart. It avoids deleting the previous TDrive cache tree immediately because open cache roots/mount writers may still own it; it asks reviewer whether to add a pending-old-location cleanup record consumed after services stop or accept old cache data until a safe later workflow. Records Go/Vitest/Wails generator not run and tests blocked in the GitHub API-only session.
- **Root cause/motivation:** Provide implementation status and storage-routing transparency after F3/F4/F5 work without claiming unrun tests or performing unsafe old-cache deletion.
- **Status:** **Phase A agent log; F4 implemented but unverified, F5 partial, old-cache cleanup remains open.**
- **Classification:** Round handover; storage architecture inventory; unresolved lifecycle/privacy issue; test limitations.
- **Pros/cons:** Clearly distinguishes cache, destination-local and session-only temporary paths, and explains why immediate deletion of the previous cache root is unsafe while the old process still owns it. The proposed pending-old-location cleanup record is not implemented; a safe post-shutdown/startup design remains to be decided.
- **Tests/validation:** Explicitly says Go test, race, Vitest, Wails generator not run; gofmt not run. Do not treat added tests as passes.
- **Follow-up:** #189 corrects CI details and documents the PR description change; #191 onward should capture the reviewer’s response and subsequent Phase A/CI outcomes.

## Commit #189 — correct the Phase A log with CI and PR-description status

- **SHA:** [ae9c703cb18990b297775748d9f105e30d4366df](https://github.com/silicon-valley-mafia/TDrive/commit/ae9c703cb18990b297775748d9f105e30d4366df)
- **Message/date:** docs: record F4 F5 and CI status [skip ci] — Deepesh J, 2026-12-08 08:25:30 UTC.
- **Files:** `.review/AGENT-LOG.md`; 8 additions.
- **Code changes:** Adds a timestamped correction: the F4 mount-writer code change is in `backend/mountcontroller/writer.go`; the agent reports its CI trigger as run 255 and cancelled. The F5 test commit #187 is reported as triggering run 257, queued when checked. It reiterates no old-cache tree deletion occurs on a location switch because an active process/mount may still hold the startup root; it states the PR description was updated with Settings → Storage, marker-backed RAM disk recovery, mount write staging, destination-local downloads and session-only video temp workspaces. It says no manual dispatch/rerun was issued and `.review` remains append-only.
- **Root cause/motivation:** Correct the prior round handover with the latest workflow/PR-body observations and explicitly disclose that F5 does not solve previous-cache cleanup on selection change.
- **Status:** **Review-log correction only; F5 remains partial.**
- **Classification:** CI reporting; PR description change log; old-cache cleanup limitation.
- **Pros/cons:** Clearly says run 255 was cancelled and run 257 was queued according to the agent’s observation, with no manual reruns. The current GitHub workflow API returned no run objects for commits #184/#187, so those statuses remain agent-reported, not independently verifiable in this audit. The log is appended under a Correction heading, consistent with the append-only rule.
- **Tests/validation:** No source tests; exact-SHA check-runs query returned zero.
- **Follow-up:** #190 performs a gofmt-style import ordering correction in the mount writer; continue reviewing F5 old-cache cleanup design and the next workflow result.

## Commit #190 — order the mount-writer imports

- **SHA:** [f006007654670c13db4340ceed67e5e905338c6f](https://github.com/silicon-valley-mafia/TDrive/commit/f006007654670c13db4340ceed67e5e905338c6f)
- **Message/date:** F4: order cache staging imports — Deepesh J, 2026-12-08 08:26:30 UTC.
- **Files:** `backend/mountcontroller/writer.go`; one addition and one deletion.
- **Code changes:** Moves the `TDrive/backend/datadir` import before `TDrive/backend/mountadapter`, preserving gofmt's standard lexical ordering after the new dependency was added in #184.
- **Root cause/motivation:** Format the imports introduced by the F4 cache staging change.
- **Status:** **Formatting only; no runtime behavior change.**
- **Classification:** Go import ordering/build hygiene.
- **Pros/cons:** Removes avoidable formatting drift; no functional trade-off.
- **Tests/validation:** No test change. Exact-SHA check-runs query returned zero runs. The agent log attributes run 255 to #184 and run 257 to #187; neither is independently retrievable from the current workflow API connection.
- **Follow-up:** Continue with #191; inspect reviewer response to Phase A and the queued/cancelled CI outcomes before marking F4/F5 verified.


## Commit #191 — correct the F5 CI status after run 257 completed

- **SHA:** [5e053e675db150946ab514c3c8e0a55954cce484](https://github.com/silicon-valley-mafia/TDrive/commit/5e053e675db150946ab514c3c8e0a55954cce484)
- **Message/date:** docs: correct CI status and record completed tests [skip ci] — Deepesh J, 2026-12-08 08:28:00 UTC.
- **Files:** .review/AGENT-LOG.md; 8 additions.
- **Code changes:** Adds a correction that updates the earlier description of run 257 from queued to completed/cancelled after a newer push. The agent log states that before cancellation, the Linux Wails job completed native cache/auth/media tests, native biometric tests and daemon/mount/folder-download tests successfully; later platform-specific vet and wider build/validation jobs were cancelled. It also reports run 258 targeting head f0060076 as queued while its job listing showed jobs initialized/running, and explicitly refuses to treat that conflicting state as a pass/failure.
- **Root cause/motivation:** Correct the stale queued status recorded after #187 and distinguish useful native test steps that completed from the overall cancelled workflow.
- **Status:** **Review log only; run 257 is agent-reported cancelled with some successful Linux steps.**
- **Classification:** CI status correction; evidence attribution; platform coverage.
- **Pros/cons:** Preserves partial successful test evidence without misrepresenting a cancelled overall workflow as green. Workflow API queries for this commit and the earlier code SHAs returned no run objects in the current audit, so the detailed job sequence is not independently retrievable here.
- **Tests/validation:** Reports three successful Linux test groups before cancellation. Exact-SHA check-runs and PR workflow-run queries returned zero entries.
- **Follow-up:** #193 records the browser contract failure in run 258 and a Wails mock fix; #194 gives the final run-258 matrix and says it was overall cancelled.

## Commit #192 — normalize void Wails mock results to valid JSON null

- **SHA:** [3689da562c8b307f3fb09a58a80cb6b74e124144](https://github.com/silicon-valley-mafia/TDrive/commit/3689da562c8b307f3fb09a58a80cb6b74e124144)
- **Message/date:** F8: return valid JSON for void Wails methods — Deepesh J, 2026-12-08 08:33:51 UTC.
- **Files:** frontend/e2e/wails-mock.ts; one addition and one deletion.
- **Code changes:** Changes the E2E mock's jsonResponse helper to serialize an undefined response body as JSON null: JSON.stringify(body === undefined ? null : body). Previously JSON.stringify(undefined) returned JavaScript undefined, and passing that to new Response produced an empty response body rather than valid JSON.
- **Root cause/motivation:** Run 258's browser artifact showed the Settings Storage journey failing after Use default. The Wails mock marked the void UseDefaultCacheLocation bridge as fulfilled but returned an empty response, so the runtime's JSON parser raised Unexpected end of input; the UI then showed an alert and removed the expected status row.
- **Status:** **Browser-test harness defect corrected; the fix was committed after run 258 and still needs a later CI verification.**
- **Classification:** E2E transport mock; void method serialization; browser contract stability.
- **Pros/cons:** Gives void bridge methods a valid JSON response (null) while preserving ordinary JSON serialization for methods that return values. It fixes the test harness rather than changing product UI code. Commit subject labels it F8, but the reviewer later says this is not review finding F8; it should be tracked as F2a-3.
- **Tests/validation:** No new test file changed; the existing Settings E2E journey is the affected consumer. The agent log attributes the failure to the run-258 browser artifact and notes this commit post-dates that run. Exact-SHA check-runs query returned zero.
- **Follow-up:** #193 documents the root cause and run-258 matrix; #196 instructs that this be relabelled F2a-3 rather than treated as the separate deferred F8 review item.

## Commit #193 — record the run-258 browser failure and clarify what the mock fix does

- **SHA:** [b6b6c94d019b0d01a8b8c7fea0c3ad84aaaa2f66](https://github.com/silicon-valley-mafia/TDrive/commit/b6b6c94d019b0d01a8b8c7fea0c3ad84aaaa2f66)
- **Message/date:** docs: record browser harness fix and CI evidence [skip ci] — Deepesh J, 2026-12-08 08:34:49 UTC.
- **Files:** .review/AGENT-LOG.md; 6 additions.
- **Code changes:** Adds a correction identifying the failing browser test as the Settings E2E path after clicking Use default. The mock serialized undefined as an empty body; the Wails runtime reported Unexpected end of input, which surfaced as a Settings alert and caused the expected inline restart status element to disappear. It notes that resetCacheLocation() itself is correct and the component DOM test covers the equivalent sequence. It points to #192's normalization to JSON null and says CI run 258 cannot validate a fix committed after that run. The log lists successful Tests/frontend build, Generated bindings, Static/vulnerability analysis, Targeted race detector and Android checks; Linux Wails app/CLI/offline smoke mostly passed before AppImage cancellation; Windows CLI checks passed before Windows Wails app cancellation; browser frontend contracts failed; macOS/iOS/WebKit jobs were cancelled by concurrency.
- **Root cause/motivation:** Give the reviewer a precise account of the one browser contract failure and distinguish it from product logic or the earlier F6a failures.
- **Status:** **Evidence/log update only; the browser mock fix remains unverified by CI.**
- **Classification:** CI artifact diagnosis; browser test harness; status/evidence record.
- **Pros/cons:** Links the failure to an invalid mock response rather than guessing at the Settings component. It also preserves the successes of individual jobs without pretending the whole workflow passed. These details are recorded in the branch log; current workflow-run API queries for exact commits returned no objects.
- **Tests/validation:** Agent-reported run 258 evidence: browser contract failed on e2e/settings.spec.ts after Use default; the other listed jobs had the reported success/cancelled states. No test execution is claimed for #192 itself.
- **Follow-up:** #194 summarizes the final run-258 outcome; #196 formally relabels the mock issue F2a-3 and gives the next work order.

## Commit #194 — record the final run-258 matrix and its cancelled overall conclusion

- **SHA:** [2276f0b74211ca8cc64c4f49ed069774551463ff](https://github.com/silicon-valley-mafia/TDrive/commit/2276f0b74211ca8cc64c4f49ed069774551463ff)
- **Message/date:** docs: record final CI 258 conclusions [skip ci] — Deepesh J, 2026-12-08 08:35:22 UTC.
- **Files:** .review/AGENT-LOG.md; 4 additions.
- **Code changes:** Appends the final state summary for run 258: successful Tests/frontend build, Generated bindings, Static/vulnerability analysis, Targeted race detector and Android build; Browser frontend contracts failed (explained by #192 after the run); Linux and Windows Wails packaging, macOS/iOS packaging, standalone WebKit contracts and Windows Store package were cancelled. It says the overall workflow was cancelled on an older head due to subsequent branch commits/concurrency, and therefore platform coverage is incomplete. It records the then-current head as the follow-up AGENT-LOG-only commit and says no manual dispatch/rerun was issued.
- **Root cause/motivation:** Make the validation boundary unambiguous: selected checks passed, the browser check failed, and the overall run did not complete green.
- **Status:** **Evidence-only correction; run 258 overall cancelled, not green.**
- **Classification:** CI matrix summary; cancelled-run attribution; coverage status.
- **Pros/cons:** Prevents a handful of successful jobs from being promoted into a claim that the whole PR is validated. The summary compresses some Linux/Windows package details that #193 listed more granularly; preserve #193's job detail when explaining the exact partial successes.
- **Tests/validation:** Reviewer/agent log states the above matrix; no independent check-run data returned for this SHA in the current API connection.
- **Follow-up:** #195 asks the reviewer to choose the safe lifecycle for deleting superseded cache roots; #196 makes a specific deferred-startup-journal design the next required work.

## Commit #195 — request reviewer direction on cleanup of a superseded cache root

- **SHA:** [4efc53ea5d5c8dc2719c081dabf81a058247ae2d](https://github.com/silicon-valley-mafia/TDrive/commit/4efc53ea5d5c8dc2719c081dabf81a058247ae2d)
- **Message/date:** docs: ask reviewer for safe old-cache cleanup lifecycle [skip ci] — Deepesh J, 2026-12-08 08:35:49 UTC.
- **Files:** .review/AGENT-LOG.md; 6 additions.
- **Code changes:** Adds an explicit F5 question: current logout behavior is best-effort and the missing-volume test removes persistent account files, but the application does not yet delete the previous custom cache after a settings-location change. Because cache-backed services and mounted sessions hold the startup cache root, recursive deletion from the settings callback is unsafe. It asks whether to persist a pending-old-cache cleanup record and consume it only after services are stopped on next startup, or synchronously drain/shutdown cache services and delete both the process-start and configured cache roots during logout. The agent says it will not add recursive deletion until ownership/lifecycle is explicit and testable.
- **Root cause/motivation:** F5 was only partially implemented; a missing-volume-safe logout did not solve old-cache residue after switching locations.
- **Status:** **Open design question in the log; no code change.**
- **Classification:** Lifecycle design; privacy/cache residue; reviewer decision request.
- **Pros/cons:** Correctly avoids deleting a cache tree while open roots or active mount writers might still use it. Leaves the privacy residue issue unresolved until the reviewer picks a safe drain/deferred cleanup path.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #196's directive chooses deferred startup cleanup and sets precise journal, marker, root confinement and test requirements.


## Commit #196 — direct the F4 path fix, F5 test hygiene and deferred previous-cache cleanup design

- **SHA:** [44abc70cf3a36ce3271bfc803e819828b251efc8](https://github.com/silicon-valley-mafia/TDrive/commit/44abc70cf3a36ce3271bfc803e819828b251efc8)
- **Message/date:** review: batch 08:19-08:35 checked (F4 path bug, F5 direction, rule breaks), directive 08:45 [skip ci] — Deepesh J, 2026-12-08 08:39:13 UTC.
- **Files:** .review/DIRECTIVE.md; 24 additions and 36 deletions.
- **Code changes:** Replaces the broad previous directive with an ordered next batch. F4-1: writer.go joins "TDrive" onto datadir.CacheDir(), but CacheDir already returns the TDrive child, so staging is incorrectly rooted at .../TDrive/TDrive/mount-staging/<drive-id>; remove the extra component, add a test asserting filepath.Join(datadir.CacheDir(), "mount-staging", id), and decide whether mount staging must be found after restarts/upgrades. F5-T: reset datadir.SetCustomCache in the missing-volume logout test with t.Cleanup so later tests do not inherit an unavailable global cache. F5-2: implement deferred cleanup journaling at location change; persist old base, marker and timestamp in the persistent data directory; append multiple pending locations; consume before cache services start; skip the active root; for custom roots require marker identity; keep and retry failures for later starts but give up/log after five attempts; remove only the direct TDrive child via an opened os.Root; never follow symlinks or delete other user files; make failures best-effort; full logout also attempts pending entries. F8 label: #192 is not the separate review finding F8, relabel it F2a-3. The directive also requires waiting for CI run 259 on head 3689da56 before further code. It requires 10-minute heartbeat entries and exact timestamp accuracy.
- **Root cause/motivation:** Reviewer found F4's path duplication, test global-state leakage, and unresolved old-cache cleanup. It selects deferred startup cleanup to avoid racing active services and clarifies process evidence/CI budget violations.
- **Status:** **Reviewer work order only; F4-1, F5-T and F5-2 are assigned but not yet completed by this commit.**
- **Classification:** Reviewer findings; mount staging path; test isolation; deferred cache deletion; CI/process governance.
- **Pros/cons:** Sets explicit safety guarantees and test requirements for removing an old cache tree only after the process that used it has exited. The five-attempt cap and timestamp requirements are specific acceptance criteria; the later code in #199 does not yet implement these fields/limits. The directive also documents broader process failures: second long heartbeat gap, multiple CI runs (#255–#259) despite the four-commit budget, future/misdated AGENT-LOG timestamps, incomplete SHA evidence and an agent-written PR description that should instead have been proposed to the owner.
- **Tests/validation:** Review-only; exact-SHA check-runs query returned zero. Reviewer records run 259 as the next required CI result, not as a pass.
- **Follow-up:** #197 records the findings and process status; #198 documents the deferred-cleanup decision; #199 adds journal primitives; #200 starts consuming journal files during cache-preference load.

## Commit #197 — reviewer checks the batch and records F4/F5 blockers and process violations

- **SHA:** [69d776c41d91f5fef632672f1869e5eab4a25c8c](https://github.com/silicon-valley-mafia/TDrive/commit/69d776c41d91f5fef632672f1869e5eab4a25c8c)
- **Message/date:** review: check 08:45 UTC, batch 7a961812..4efc53ea [skip ci] — Deepesh J, 2026-12-08 08:39:35 UTC.
- **Files:** .review/REVIEW.md; 22 additions.
- **Code changes/findings:** Reviewer confirms F2a-1 (exact cache error contract test and stale fixture) and F2a-2 (vi.waitFor) fixed; accepts F3 decision (c) and documentation; confirms F4 path defect: writer.go passes CacheDir (already the TDrive child) into writerStagingRoot, which adds another TDrive component. F5 remains partial: best-effort full logout is the right direction, but test global state needs cleanup; F5-2 direction is deferred previous-cache cleanup at startup. #192's void Wails mock correction is accepted but mislabelled as F8; it is F2a-3. It records a second heartbeat gap (no agent commit between 06:45:40 and 08:19:37 UTC, with GO still active), and calls it a rule break. It says the batch triggered five runs 255–259, four cancelled by following pushes, exceeding the one-run-per-four-code-commit policy. It also flags future/misdated agent-log times (Round 3 done at 08:50 and corrections 08:57, 09:05, 09:18, 09:22 despite a last code commit at 08:35), missing exact SHAs in the log, and a claim the agent updated the PR description despite the owner-only PR-body rule. The next directive says no code push until run 259 on head #192 completes.
- **Root cause/motivation:** Independent review of the full batch, with attention to product path correctness, test contamination, cache lifecycle and CI/process discipline.
- **Status:** **F2a-1/2 accepted; F3 accepted; F4 defect OPEN; F5 partial with test hygiene/open old-cache cleanup; F2a-3 accepted but mislabelled; CI run 259 pending at review time.**
- **Classification:** Review verification; path correctness; lifecycle; test isolation; CI governance; evidence quality.
- **Pros/cons:** Catches a real nested-directory bug before it is treated as an F4 pass and provides a precise deferred-cleanup design. Process findings are serious: repeated unbudgeted workflow triggers and a 94-minute heartbeat gap undermine validation efficiency and reviewer visibility.
- **Tests/validation:** Review-only; detailed run history and CI-counts are reviewer-recorded. Current exact-SHA check-runs/workflow API returned zero for #191–#200, so the five workflow-run statuses cannot be independently verified in this audit.
- **Follow-up:** #198 records the deferred cleanup implementation decision; #199 adds the journal API; #200 invokes the startup consumer. F4-1 and F5-T still remain for subsequent code commits.

## Commit #198 — document the deferred old-cache cleanup design

- **SHA:** [19de26cee1f39c33a4be0c369acdf542e861ec12](https://github.com/silicon-valley-mafia/TDrive/commit/19de26cee1f39c33a4be0c369acdf542e861ec12)
- **Message/date:** docs: record deferred cache cleanup lifecycle [skip ci] — Deepesh J, 2026-12-08 08:40:34 UTC.
- **Files:** .review/AGENT-LOG.md; 13 additions.
- **Code changes:** Records a deferred-cleanup implementation plan: persist previous cache target(s) with base, TDrive child path, and marker for custom roots in a private journal under persistent app data; consume during startup before cache-backed services are created; skip/delete entries matching the current active root; require matching volume marker for old custom roots; delete only the direct TDrive child using a pinned root; failures warn and retain records; full logout should also attempt pending entries. It explicitly rejects recursive deletion from the live Settings callback because active cache services and mounted sessions can hold the startup root.
- **Root cause/motivation:** Choose the safer lifecycle requested by reviewer #196 instead of trying to remove cache trees while the running process still owns them.
- **Status:** **Design/log decision only; code has not yet been connected to selection/reset or logout.**
- **Classification:** Deferred cache architecture; lifecycle decision; safety requirements.
- **Pros/cons:** Avoids removing active cache files and gives a post-restart cleanup boundary. The eventual implementation must keep marker validation, identity checks, retries, current-root exclusion and full-logout behavior consistent with this design.
- **Tests/validation:** Documentation-only; exact-SHA check-runs query returned zero.
- **Follow-up:** #199 adds a cleanup-target journal writer/reader/removal helper; #200 calls the pending-cleanup consumer during shared cache preference load.

## Commit #199 — add pending cache-cleanup journal primitives and pinned old-root deletion

- **SHA:** [e6e902e1cf13d32c1122fbd157d425d0dfa80179](https://github.com/silicon-valley-mafia/TDrive/commit/e6e902e1cf13d32c1122fbd157d425d0dfa80179)
- **Message/date:** F5: journal previous cache roots for safe cleanup — Deepesh J, 2026-12-08 08:41:22 UTC.
- **Files:** New backend/datadir/cache_cleanup.go; 283 additions.
- **Code changes:** Adds CacheCleanupTarget with Base, Directory, Marker and MarkerRequired fields; CurrentCacheCleanupTarget snapshots the process cache root without creating it; ScheduleCurrentCacheCleanup and ScheduleCacheCleanup serialize one target per uniquely-named .tdrive-cache-cleanup-*.json record in persistent data, chmod 0600, write, fsync, close and rename .tmp to .json. CleanupPendingCacheLocations reads those records, compares a target against the active root, removes matching-active records as no-ops, and otherwise calls removeScheduledCacheTree; successful cleanup removes the record, while errors retain it for a later startup. Journal reads require a bounded regular file (4 KiB), pin file identity before/after read, parse JSON and normalize the base/directory so Directory must be the direct TDrive child. removeScheduledCacheTree rejects overlap with persistent application data, opens the old base with os.OpenRoot, verifies the named base still identifies the opened root, validates the marker when required, and delegates direct-child recursive removal to removeCacheDirOnRoot (root-relative, non-symlink cleanup).
- **Root cause/motivation:** Implement the deferred previous-cache cleanup lifecycle chosen in #196/#198 so old disposable cache data can be deleted after the process that used it has exited, while not trusting an empty mount point as the old custom volume.
- **Status:** **Journal/read/remove primitives added, but integration is incomplete at this commit.** The diff adds only the new source file; it contains no call from SelectCacheLocation or UseDefaultCacheLocation to ScheduleCurrentCacheCleanup, and no full-logout call to consume pending entries. #200 adds only the startup consumer call. Thus pending records are not yet created by user selection/reset in #199–#200.
- **Classification:** Deferred cache lifecycle; durable journal; marker-validated volume deletion; opened-root filesystem operation.
- **Pros:** Each cleanup target is recorded separately rather than overwritten; private file mode, bounded reads and descriptor identity checks protect the journal; cleanup deletes only the direct TDrive child using an opened root; persistent-data overlap is refused; failures retain journal records instead of falling back to another volume.
- **Cons / risks:** The target schema has no timestamp or attempt counter, and CleanupPendingCacheLocations has no five-attempt cap despite the reviewer directive; a mismatched/unavailable marker therefore leaves the record for retry indefinitely. sameCacheCleanupPath compares cleaned path strings (case-insensitive only on Windows), not physical directory identity, so symlink/junction aliases to the same active cache root may not be recognized as a same-root no-op. CleanupPendingCacheLocations also uses path-based os.ReadDir and os.Remove(journalPath) for journal enumeration/record deletion; the journal file itself is identity-checked when read, but the parent directory is not pinned as an os.Root for the whole lifecycle. No test file is added here, so path alias, marker mismatch, current-root skip and replacement cleanup behavior are not yet covered by tests.
- **Tests/validation:** No tests added in this commit. Exact-SHA check-runs query returned zero.
- **Follow-up:** #200 wires CleanupPendingCacheLocations into startup when the preference is absent or accepted. Later commits still need to schedule old roots before changing the saved preference, add F5-T test cleanup, full-logout pending journal handling, timestamp/attempt handling, and required cleanup tests.

## Commit #200 — consume pending old-cache cleanup records during shared preference loading

- **SHA:** [5122633a02ef392856f79dc22c3288032e05d219](https://github.com/silicon-valley-mafia/TDrive/commit/5122633a02ef392856f79dc22c3288032e05d219)
- **Message/date:** F5: consume pending cache cleanup before backend startup — Deepesh J, 2026-12-08 08:41:46 UTC.
- **Files:** backend/datadir/cache_location.go; 7 additions.
- **Code changes:** Imports slog. In LoadCustomCacheLocation, if the persisted cache-location preference is absent, calls CleanupPendingCacheLocations() before returning to the OS-default cache behavior. If a custom preference exists and is successfully loaded, overlap-checked and volume-validated, calls the same consumer before returning success. Errors are logged as datadir: previous cache cleanup deferred and do not fail backend startup. Invalid/unreadable preferences, missing/unavailable custom bases and other early-return validation failures still return before the cleanup consumer is called.
- **Root cause/motivation:** Make the journal from #199 execute during shared GUI/CLI startup, before cache-backed services are constructed, so old roots can be removed after the previous process has exited.
- **Status:** **Startup consumption wired; scheduling and full lifecycle integration remain incomplete.** The new call only consumes records that already exist. #199 has not yet wired ScheduleCurrentCacheCleanup into SelectCacheLocation/UseDefaultCacheLocation, nor has this patch added pending-record cleanup to full logout.
- **Classification:** Startup lifecycle; best-effort deferred cleanup; GUI/CLI shared preference loader.
- **Pros/cons:** Runs cleanup before cache-backed service construction and warns rather than blocking startup when an old volume is absent/replaced. It deliberately skips cleanup when current preference loading fails, preserving the fail-closed current cache state. However, there is not yet a complete producer path for the journal, no retry-count/age limit, no full-logout integration, and no new tests proving the consumer order or deletion safety.
- **Tests/validation:** No test file changed. Exact-SHA check-runs query returned zero runs. Agent/reviewer records from this period identify CI runs 255–259, including cancelled/superseded runs and run 259 pending at the time of #196; current API retrieval for exact SHAs #191–#200 returns no workflow run objects.
- **Follow-up:** Continue at #201; first fix F4-1's doubled TDrive staging path and F5-T test global-state cleanup, then wire scheduling into cache location change/reset, add tests for journal persistence/marker identity/current-root skip/symlink rejection, and implement retry/attempt and full-logout behavior before calling F5 complete.


## Commit #201 — schedule the active and previously saved cache roots before changing the preference

- **SHA:** [0089442d1c1b9472e5b2357d70e84ae640572660](https://github.com/silicon-valley-mafia/TDrive/commit/0089442d1c1b9472e5b2357d70e84ae640572660)
- **Message/date:** F5: journal old cache roots when changing preference — Deepesh J, 2026-12-08 08:42:04 UTC.
- **Files:** internal/app/cache_location.go; 59 additions.
- **Code changes:** Adds scheduleCacheCleanupBeforePreferenceChange. It first snapshots the current process cache through datadir.CurrentCacheCleanupTarget and schedules it unless the cache is explicitly unavailable; then it inspects cache-location.json, and if it is a regular bounded file containing a valid prior custom base/marker, schedules that prior target too. UseDefaultCacheLocation calls this helper before unlinking the preference; SelectCacheLocation calls it after the user chooses a new folder but before saving the new preference. This is the first producer-side connection to the cleanup journal.
- **Root cause/motivation:** #199 added journal primitives and #200 added a startup consumer, but preference changes were not yet writing any pending cleanup records. Without scheduling before preference mutation, the old cache location could not be recovered for later deletion.
- **Status:** **Scheduling wired into both desktop preference-change actions; verification and test coverage still needed.**
- **Classification:** Cache preference lifecycle; deferred cleanup scheduling; settings API integration.
- **Pros/cons:** Journals the process-start root before changing persistent selection, so an old live cache is not deleted while active. It also records a distinct previously persisted custom root to cover a preference already changed in a prior run. However, the helper does not compare/deduplicate the current target and saved target before scheduling; in the normal case they may be the same root and produce duplicate journal entries. It reads the saved preference with os.ReadFile after Lstat/size checks rather than reusing the descriptor-pinned loader, leaving a replacement race between inspection and read. No test is added for journaling before Use default/Change or rollback when saving the new preference fails.
- **Tests/validation:** No tests changed; exact-SHA check-runs query returned zero. The reviewer’s journal integration tests follow in #203/#208.
- **Follow-up:** #202 adds previous-root cleanup to full logout; #207 later changes the journal to a single timestamped retryable array and fixes the OS-default target model.

## Commit #202 — remove mount staging and pending old-cache roots during full logout

- **SHA:** [15995739cb0543086183f72b68ac6069d49bff9e](https://github.com/silicon-valley-mafia/TDrive/commit/15995739cb0543086183f72b68ac6069d49bff9e)
- **Message/date:** F5: clean mount staging and previous caches on full logout — Deepesh J, 2026-12-08 08:42:29 UTC.
- **Files:** backend/auth/logout.go; 4 additions.
- **Code changes:** Extends LogoutFull's best-effort cleanup to remove the current cache's direct mount-staging child via datadir.RemoveCacheDir("mount-staging"), and calls datadir.CleanupPendingCacheLocations() after persistent account state and other current cache scratch have been removed. Cleanup errors remain diagnostic-only through the existing cleanup helper.
- **Root cause/motivation:** Full logout should not leave mount-write staging files or previously scheduled cache roots after the account's persistent state has been deleted.
- **Status:** **Logout cleanup expanded; the later #207 change refines pending-root cleanup so it does not preserve mount staging after the persistent write journal has been removed.**
- **Classification:** Full logout; mount staging cleanup; deferred previous-cache cleanup.
- **Pros/cons:** Covers another cache-owned subtree and starts consuming previous-root journal entries on logout without making cleanup failure block logout. At this point it calls the startup-mode CleanupPendingCacheLocations, which preserves roots with pending mount staging; #207 changes the call to CleanupPendingCacheLocationsAfterLogout after the database/journal has been removed.
- **Tests/validation:** No test file changed in this commit; the missing-volume logout regression was added in #187. Exact-SHA check-runs query returned zero.

## Commit #203 — add initial tests for deferred previous-cache cleanup safety

- **SHA:** [c77e640ccdb2c75c30f19be009509d3467f06fd6](https://github.com/silicon-valley-mafia/TDrive/commit/c77e640ccdb2c75c30f19be009509d3467f06fd6)
- **Message/date:** F5: test deferred previous-cache cleanup safety [skip ci] — Deepesh J, 2026-12-08 08:43:02 UTC.
- **Files:** backend/datadir/datadir_test.go; 118 additions.
- **Code changes/tests:** Adds coverage for removing a previous custom cache root while preserving the currently active root; retaining a cleanup record when the marker at the previous base no longer matches and cleaning it after the original marker is restored; and skipping deletion when the scheduled root is also the active root. Adds a helper to write marker files for tests.
- **Root cause/motivation:** Exercise the journal primitives introduced in #199 and startup/logout consumption wired by #200.
- **Status:** **Initial adversarial tests added; #208 later expands the suite and fixes the marker fixture's newline encoding.**
- **Classification:** Deferred cleanup regression tests; marker validation; active-root protection.
- **Pros/cons:** Covers the basic success path, stale/replaced volume marker and active-root no-op. This first version does not yet test symlinked TDrive children, unavailable-volume retention, pending mount staging, append semantics or five-attempt abandonment; those are added in #208. Its marker fixture writes a literal backslash-n rather than an actual newline, which #208 corrects. No tests were executed by this audit.
- **Tests/validation:** Adds three cleanup tests and a marker helper. Exact-SHA check-runs query returned zero runs.

## Commit #204 — record CI run 259 results and disclose the CI budget overrun

- **SHA:** [204444d6e89ffd886765e1852d0947de9d49f54a](https://github.com/silicon-valley-mafia/TDrive/commit/204444d6e89ffd886765e1852d0947de9d49f54a)
- **Message/date:** docs: record CI 259 job results and budget correction [skip ci] — Deepesh J, 2026-12-08 08:45:03 UTC.
- **Files:** .review/AGENT-LOG.md; 34 additions.
- **Code changes:** Records run 259 on head 3689da56 with overall conclusion cancelled. The log reports success for Android, Browser frontend contracts, Windows Wails, Generated bindings, Static/vulnerability analysis, Tests/frontend build, WebKit media contracts and Targeted race detector; iOS and macOS Wails were cancelled; Linux Wails was cancelled; Windows Store package was cancelled. The Linux Wails steps before cancellation included native cache/auth/media tests, biometric tests, daemon/mount/download tests, platform vet, CLI build and offline JSON smoke. Windows Wails reportedly completed native tests, daemon/mount/download, CLI package/smoke, Wails app build, package identity checks and installer. It then discloses four further workflow runs 260–263 after commits were pushed without the required skip markers: 260, 261 and 262 cancelled; 263 queued at time checked on head 15995739. No manual reruns/dispatches were issued.
- **Root cause/motivation:** Provide job-level results for the run the reviewer required before further code, and disclose the earlier CI budget violations rather than hiding superseded runs.
- **Status:** **CI evidence log only; run 259 overall cancelled, not green.**
- **Classification:** CI job matrix; workflow budget disclosure; validation evidence.
- **Pros/cons:** Differentiates successful jobs from the cancelled whole workflow and acknowledges wasted runs 260–263. All statuses here are taken from the checked-in agent log; the current GitHub API connection returns no check-runs/workflow-run objects for these SHAs and cannot independently retrieve the run URLs.
- **Tests/validation:** Agent-reported run URL: https://github.com/silicon-valley-mafia/TDrive/actions/runs/48020788646. Exact-SHA check-runs query returned zero. The record says no manual dispatch/rerun occurred.
- **Follow-up:** #205 fixes the real F4 path duplication and adds legacy mount-staging recovery; #209 later records CI run 263's compile failure and Android NDK issue.

## Commit #205 — correct mount staging path and preserve recovery of pre-upgrade staged writes

- **SHA:** [02757a731c47fd2b316b0d61f372a8ff047d9a6e](https://github.com/silicon-valley-mafia/TDrive/commit/02757a731c47fd2b316b0d61f372a8ff047d9a6e)
- **Message/date:** F4-1: fix mount cache staging path [skip ci] — Deepesh J, 2026-12-08 08:56:25 UTC.
- **Files:** backend/mountadapter/constructor.go; backend/mountcontroller/writer.go and writer_adapter_test.go; backend/mountwrite/staging.go and staging_test.go; 425 additions and 28 deletions.
- **Code changes:** Fixes writerStagingRoot to return cacheRoot/mount-staging/<driveID>; datadir.CacheDir() already returns the final TDrive cache directory, so the earlier root duplicated the TDrive component. Adds LegacyStagingRoots to mountadapter.Config and passes those roots into DiskStagingConfig. The desktop writer supplies a compatibility root at the old os.UserCacheDir()/TDrive/mount-staging/<driveID> path; new writes always use the configured cache, while recovery/open/remove can still read or remove staged files recorded at the legacy path. Legacy files are scanned through an opened root, restricted to regular files, counted into staging UsedBytes and included in aggregate quota reservation. Open accepts an old persisted StagedObject.Path only when it exactly matches a known legacy-root/key path; the file is opened through os.Root, verified as a regular file with SameFile identity, and checked against stored size/hash. Remove and RemoveOperation use a pinned legacy root and root-relative Remove for those old entries. Legacy root support is disabled on Android/iOS. Adds tests for the corrected new path, expected old default path, recovering/removing a legacy staged object and rejecting a symlinked legacy stage file.
- **Root cause/motivation:** Reviewer #197 found that #184 appended TDrive twice. Simply removing that path component would have broken upgrade recovery: the mount-write SQLite journal persists absolute StagedObject.Path values, so interrupted writes created before this change still point into the old system-cache staging tree.
- **Status:** **F4-1 path fixed and backward recovery path added; exact CI verification pending.**
- **Classification:** Mount-write staging; path correction; upgrade compatibility; descriptor-pinned recovery; disk quota.
- **Pros:** New staging is placed under the selected TDrive cache; pending pre-upgrade writes remain discoverable and recoverable; legacy roots are read/remove-only; file identity and SHA checks prevent serving an unexpected legacy file; bytes in the legacy root count against aggregate staging quota.
- **Cons / risks:** Legacy-root discovery uses the old OS cache location and path-string matching; it is intentionally limited to the historical layout but does not resolve symlink aliases. Legacy root inspection obtains directory entries through a pinned handle, then collects entry metadata after the root scan closes; the read path itself reopens by a pinned root and verifies inode. Only one legacy OS-default root is supplied per desktop process. New tests are added but not executed locally here.
- **Tests/validation:** Adds TestWriterStagingRootUsesCacheDirectoryWithoutExtraTDrive, TestWriterLegacyStagingRootPreservesPreviousDefaultLocation, TestDiskStagingStoreRecoversAndRemovesLegacyStagedFiles and TestDiskStagingStoreRejectsSymlinkedLegacyStageFile (the latter skips Windows or unavailable symlink support). Exact-SHA check-runs query returned zero. Agent log later attributes CI run 263 failure to a compile error in the earlier cleanup implementation, not this corrected F4 path.



## Commit #206 — isolate the missing-volume logout test and document upgrade recovery for mount staging

- **SHA:** [cb3fcb8b1063e6eeb1063fc484bdfa6617ac6552](https://github.com/silicon-valley-mafia/TDrive/commit/cb3fcb8b1063e6eeb1063fc484bdfa6617)
- **Message/date:** F5-T: isolate unavailable-cache logout test [skip ci] — Deepesh J, 2026-12-08 08:57:38 UTC.
- **Files:** .review/AGENT-LOG.md; backend/auth/logout_test.go; backend/mountcontroller/writer_adapter_test.go; 30 additions and 2 deletions.
- **Code changes:** Adds t.Cleanup to the full-logout missing-volume subtest to reset datadir's global data/cache overrides after asserting that the removed custom cache remains configured during logout. Updates the F4 writer staging-root test to create a real datadir cache override, call datadir.CacheDir and assert the generated mount-staging path against that actual final cache root. The appended agent-log note explains that mount-write staging is read across restarts because the SQLite mount-write journal persists StagedObject.Path; engine recovery later opens and removes the persisted staged object. It records that legacy staging paths must therefore be read/remove-only supported after upgrade.
- **Root cause/motivation:** The F5 missing-volume test left global datadir state poisoned for later tests, and F4 path coverage needed to use the actual contract of datadir.CacheDir rather than a fabricated cache string.
- **Status:** **F5-T test isolation added; F4 path regression now uses the production cache resolver.**
- **Classification:** Go test isolation; shared global state; mount staging path contract; upgrade recovery documentation.
- **Pros/cons:** Prevents the intentionally unavailable custom-cache override from contaminating later tests. The agent log records the mount staging SQLite recovery dependency, explaining why legacy staged files cannot simply be deleted during upgrade.
- **Tests/validation:** Adds cleanup to TestClearUserData's missing-volume subtest and changes TestWriterStagingRootUsesCacheDirectoryWithoutExtraTDrive. No local execution claimed; exact-SHA check-runs query returned zero.

## Commit #207 — replace per-file cleanup records with a timestamped retryable journal and preserve pending mount writes

- **SHA:** [c31caec08ab67ec2aeae037cd5675145a5db9724](https://github.com/silicon-valley-mafia/TDrive/commit/c31caec08ab67ec2aeae037cd5675145a5db9724)
- **Message/date:** F5-2: append retryable previous-cache cleanup [skip ci] — Deepesh J, 2026-12-08 09:00:52 UTC.
- **Files:** backend/auth/logout.go; backend/datadir/cache_cleanup.go; 293 additions and 132 deletions.
- **Code changes:** Consolidates the individual journal files from #199 into one bounded pending-cache-cleanup.json array (up to 64 KiB). Each record now stores the old base, optional volume marker, UTC timestamp and attempt count; maximum cleanup attempts is five. ScheduleCacheCleanup reads the existing record array and appends a new record; CleanupPendingCacheLocations handles startup cleanup while preserving pending mount staging, and a new CleanupPendingCacheLocationsAfterLogout mode allows cleanup after the persistent mount-write database has been removed. On an ordinary startup cleanup failure, the record's attempt count increments; it is kept for another startup until the fifth failure, when an error is logged and the record is abandoned. For custom locations the old volume marker must still match. Before deleting a prior TDrive tree at startup, the cleaner opens the old base with os.Root and checks whether mount-staging contains any pending entries; if so, it defers deletion so the SQLite mount-write recovery path can still open the absolute staged paths. Full logout switches to the post-logout cleanup mode after persistent state removal.
- **Root cause/motivation:** The #199 primitive did not yet have the requested age/attempt policy or account for mount-write recovery data. A prior cache root may still contain a file referenced by a durable SQLite journal; deleting it before mount-write recovery would orphan an interrupted write.
- **Status:** **Deferred cleanup lifecycle substantially implemented; #208 fixes the first-use journal creation bug and adds the principal safety tests.**
- **Classification:** Cache cleanup journal; retry/abandon policy; mount-write recovery preservation; full-logout integration.
- **Pros:** Appends multiple roots rather than overwriting one; timestamps and retries failed cleanup; keeps the active root; requires the old marker for custom volumes; pins the old base and direct TDrive child; preserves mount staging while persistent recovery records may still reference it; allows full logout to remove pending previous roots after persistent journals are gone.
- **Cons / risks:** This revision adds time and runtime imports and uses a single JSON file, but ScheduleCacheCleanup returns an error when the journal file does not exist because readPendingCacheCleanup reports os.ErrNotExist and the missing-file case is not yet treated as an empty list; #208 fixes this. The OS-default target resolver was also simplified to os.UserCacheDir when no cache override exists; that may not match the profile-hashed Windows default introduced for nonstandard APPDATA profiles, which uses a TDrive-profile child beneath the OS cache root. This needs to be checked against the exact active-root resolver before treating default-cache cleanup as safe for those profiles. The active-root comparison remains normalized path-string comparison (case-insensitive on Windows), not physical identity across symlink/junction aliases.
- **Tests/validation:** No new test file in this commit; #208 supplies journal append, marker mismatch, unavailable volume, symlink child, pending mount staging and retry-limit tests. Exact-SHA check-runs query returned zero.
- **Follow-up:** #208 handles an absent journal as an empty list, fixes the test marker newline and expands safety tests; #209 records run 263's earlier compile failure; #210 pins the child cache root used during the pending-mount-staging scan.

## Commit #208 — fix first journal creation and test retry, symlink and pending-staging behavior

- **SHA:** [f2df4839a224d193517497023a91c63881fcaadd](https://github.com/silicon-valley-mafia/TDrive/commit/f2df4839a224d193517497023a91c63881fcaadd)
- **Message/date:** F5-2: test retryable previous-cache cleanup — Deepesh J, 2026-12-08 09:03:07 UTC.
- **Files:** .review/AGENT-LOG.md; backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 176 additions and 13 deletions.
- **Code changes:** Fixes ScheduleCacheCleanup so a missing pending-cache-cleanup.json is treated as an empty record list, allowing the first cache-location change to schedule cleanup instead of failing. Expands tests to cover removal of a previous custom cache while preserving the active cache, same-base skip and journal consumption, keeping a record when the old marker mismatches and succeeding when the original marker returns, refusing a symlinked TDrive child without touching its external target, keeping a record for an unavailable old volume, deferring cleanup while mount-staging contains a pending file, resuming after that staged file is drained, appending multiple records, and abandoning/removing a record after five failed attempts. The marker test helper is corrected from a literal backslash-n to an actual newline. The agent log records the implementation decision and the reason mount staging blocks old-cache deletion until recovery.
- **Root cause/motivation:** #207 could not create the journal when there was no journal file yet; its new retry/marker/mount-write behavior also needed regression coverage.
- **Status:** **The initial journal creation defect is fixed and the required test scenarios are added; execution still depends on CI.**
- **Classification:** Journal persistence; cache volume recovery; symlink defense; mount-write recovery; retry-limit tests.
- **Pros/cons:** Covers the main failure branches, including preservation of old mount-write stages and exact marker identity. The symlink test is platform-dependent; the test suite still needs a native pass on all supported desktop platforms. The retry test verifies the five-attempt cap but does not establish that abandoned cache data is later discovered/cleaned by another mechanism.
- **Tests/validation:** Adds/expands tests including TestCleanupPendingCacheLocationsRemovesPreviousCustomRoot, TestCleanupPendingCacheLocationsRetainsMarkerMismatchAndRetries, TestCleanupPendingCacheLocationsSkipsSameBase, TestCleanupPendingCacheLocationsNeverFollowsSymlinkedTDriveChild, TestCleanupPendingCacheLocationsRetainsUnavailableVolume, TestCleanupPendingCacheLocationsDefersWhileMountStagingHasPendingFiles and TestScheduleCacheCleanupAppendsRecordsAndDropsAfterFiveFailures. Exact-SHA check-runs query returned zero.

## Commit #209 — record CI run 263's compile and Android environment failures

- **SHA:** [315e60287a94c221bf131f8ada25286a1921985b](https://github.com/silicon-valley-mafia/TDrive/commit/315e60287a94c221bf131f8ada25286a1921985b)
- **Message/date:** docs: record CI run 263 job results [skip ci] — Deepesh J, 2026-12-08 09:04:53 UTC.
- **Files:** .review/AGENT-LOG.md; 22 additions.
- **Code changes:** Records run 263 on head 15995739 with overall failure. The agent log lists failures for Android, Tests/frontend build, Linux Wails, targeted race detector, Static/vulnerability analysis and Windows Wails; Browser contracts and Generated bindings succeeded; WebKit/iOS/Darwin were cancelled; Windows Store was skipped. It attributes a common Go compile failure to backend/datadir/cache_cleanup.go using runtime without importing runtime, and notes a separate Android NDK error, gcc_android.c missing android/log.h. The log says the runtime import was added by the subsequent F5-2 implementation batch and the NDK issue must be distinguished from any later source errors.
- **Root cause/motivation:** Explain why the earlier journal version could not compile across multiple Go targets and separate it from the Android toolchain/header issue.
- **Status:** **CI report only; run 263 failed on an earlier head.**
- **Classification:** CI failure analysis; Go compile error; Android NDK environment failure.
- **Pros/cons:** Identifies one source compile defect repeated across multiple jobs and distinguishes the independent Android header/toolchain failure. It prevents attributing every failure to the new cache cleanup code.
- **Tests/validation:** Agent-reported run URL: https://github.com/silicon-valley-mafia/TDrive/actions/runs/48022162727. The recorded compiler message is backend/datadir/cache_cleanup.go:279:5: undefined: runtime; Android separately reports missing android/log.h. The current GitHub API returned zero check-runs for this exact SHA and a direct lookup of run 48022162727 returned 404, so the detailed matrix is attributed to the checked-in agent log, not independently retrieved by this audit.
- **Follow-up:** #210 tightens the root handle used while checking whether previous mount staging still contains recovery-critical files.

## Commit #210 — pin the previous TDrive cache directory while checking for pending mount staging

- **SHA:** [05f06160e1593adbf0fce694cb6eb87ab67733fd](https://github.com/silicon-valley-mafia/TDrive/commit/05f06160e1593adbf0fce694cb6eb87ab67733fd)
- **Message/date:** F5-2: pin previous cache root during staging scan [skip ci] — Deepesh J, 2026-12-08 09:05:59 UTC.
- **Files:** backend/datadir/cache_cleanup.go; 7 additions and 3 deletions.
- **Code changes:** In removePendingCacheTree, after inspecting the TDrive child relative to the opened previous-base root, opens the child directory itself as an os.Root using its absolute cacheRootPath. It stats the new root handle with Stat(".") and requires SameFile equality with the child identity from the parent root's Lstat before passing that pinned root into hasPendingMountStaging. It propagates both scan errors and child-root Close errors before deciding whether the old cache can be removed.
- **Root cause/motivation:** Make the directory used for the pending mount-staging traversal an explicit opened root, rather than relying on a file handle returned by root.Open, so descendant lookup stays confined to the same verified TDrive directory while cache cleanup is deciding whether deletion is safe.
- **Status:** **Opened-root pinning refinement for the previous-cache staging scan.**
- **Classification:** Filesystem identity; mount-write recovery safety; old-cache deletion traversal.
- **Pros/cons:** Pins the exact TDrive child directory and rejects a replacement between the parent-root Lstat and child-root open; it also propagates close errors. The child root is opened by path string and then checked against the parent-root entry; a changed/replaced path is rejected by SameFile, as intended.
- **Tests/validation:** No test file changed in this commit; the pending mount staging and symlink-child regressions were added in #208. Exact-SHA check-runs query returned zero.
- **Follow-up:** Continue at #211; verify the latest journal implementation against the current reviewer directive, especially profile-hashed OS-default base resolution, duplicate target scheduling, full-logout ordering and native CI evidence.



## Commit #211 — resolve the actual profile-specific OS-default cache root for cleanup

- **SHA:** [2035a8d319f04f0e2eae27db5d5ebd7eba204c96](https://github.com/silicon-valley-mafia/TDrive/commit/2035a8d319f04f0e2eae27db5d5ebd7eba204c96)
- **Message/date:** F5-2: resolve profile-specific default cache root [skip ci] — Deepesh J, 2026-12-08 09:08:22 UTC.
- **Files:** .review/AGENT-LOG.md; backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 44 additions and 3 deletions.
- **Code changes:** CurrentCacheCleanupTarget no longer assumes the default cache root is os.UserCacheDir(). It calls cacheDirectoryPath("") to resolve the actual effective default TDrive cache directory, then uses its parent as the cleanup base. This respects defaultCachePath's Windows profile-specific path logic when APPDATA is nonstandard but LOCALAPPDATA is shared. Adds TestCurrentCacheCleanupTargetUsesResolvedDefaultCacheBase, setting nonstandard APPDATA/LOCALAPPDATA and verifying the cleanup base matches the parent of the exact resolved default cache path.
- **Root cause/motivation:** #207's refactored cleanup target used os.UserCacheDir directly. On Windows with a nonstandard APPDATA profile, the active default is a hashed TDrive-profile directory beneath LOCALAPPDATA; cleanup could otherwise target LOCALAPPDATA/TDrive, another profile's cache.
- **Status:** **Default cleanup base resolution corrected; exact cleanup leaf is handled separately in #218.**
- **Classification:** Windows profile isolation; cleanup target resolution; default-cache path consistency.
- **Pros/cons:** Reuses the same resolver that cache creation and ownership classification use, preventing a separate cleanup path from deleting a different profile's cache. At this stage the target still stores only a base and the removal logic assumes the child name is appDir; therefore the hashed leaf is not yet preserved. #218 adds the exact child directory.
- **Tests/validation:** Adds TestCurrentCacheCleanupTargetUsesResolvedDefaultCacheBase. Exact-SHA check-runs query returned zero runs.

## Commit #212 — deduplicate pending cleanup records by base and marker

- **SHA:** [31f41baf178336238a30482a7c448f8c64655b50](https://github.com/silicon-valley-mafia/TDrive/commit/31f41baf178336238a30482a7c448f8c64655b50)
- **Message/date:** F5-2: deduplicate pending cache cleanup targets [skip ci] — Deepesh J, 2026-12-08 09:10:23 UTC.
- **Files:** backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 32 additions.
- **Code changes:** ScheduleCacheCleanup scans the existing pending records before appending. If a record has the same normalized base path and marker, it returns success without adding another record, preserving the original timestamp and attempt count. Adds TestScheduleCacheCleanupDoesNotDuplicateSameBaseAndMarker, scheduling the same target twice and verifying the journal remains one record with unchanged retry metadata.
- **Root cause/motivation:** Preference changes can schedule both the process-start root and a previously persisted root, and repeated changes can schedule the same root more than once. Duplicate records could otherwise consume multiple attempts in one startup or produce repeated cleanup work.
- **Status:** **Duplicate record suppression added.**
- **Classification:** Cleanup journal integrity; idempotent scheduling.
- **Pros/cons:** Makes scheduling idempotent for identical base+marker pairs and avoids spending retry budget more than once for the same location. The comparison still relies on normalized path strings (case-insensitive on Windows), not filesystem identity, so two aliases to the same physical directory may still create duplicate records; #218 updates the comparison to include the exact child directory but does not change it to SameFile identity.
- **Tests/validation:** Adds TestScheduleCacheCleanupDoesNotDuplicateSameBaseAndMarker. Exact-SHA check-runs query returned zero runs.

## Commit #213 — reject relative paths in pending cache-cleanup records

- **SHA:** [bac5ac578432bd14b4ce3fa2c1bf7ec0c2dc23cd](https://github.com/silicon-valley-mafia/TDrive/commit/bac5ac578432bd14b4ce3fa2c1bf7ec0c2dc23cd)
- **Message/date:** F5-2: reject relative cleanup journal bases — Deepesh J, 2026-12-08 09:11:18 UTC.
- **Files:** .review/AGENT-LOG.md; backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 18 additions.
- **Code changes:** normalizeCacheCleanupTarget now requires filepath.IsAbs(target.Base) before storing or resolving a cleanup target. Adds TestScheduleCacheCleanupRejectsRelativeBase, supplying a relative base and checking that the request fails and does not create pending-cache-cleanup.json. The agent log records why this is required for the GUI and CLI daemon: a relative path can resolve differently depending on their working directories.
- **Root cause/motivation:** A relative cleanup path could cause a later startup process to delete a different directory than the one the original process intended to clean.
- **Status:** **Absolute-path validation added to the journal API.**
- **Classification:** Persistent journal input validation; process working-directory independence.
- **Pros/cons:** Prevents a cleanup record from depending on the future process's working directory. It aligns the cleanup journal with the persisted cache preference's absolute-path requirement.
- **Tests/validation:** Adds TestScheduleCacheCleanupRejectsRelativeBase. Exact-SHA check-runs query returned zero runs.

## Commit #214 — record run 264's compile failure and the follow-up correction

- **SHA:** [94d2b12c87cc96a5c80c84c2bd6ede9a36e92314](https://github.com/silicon-valley-mafia/TDrive/commit/94d2b12c87cc96a5c80c84c2bd6ede9a36e92314)
- **Message/date:** docs: record CI run 264 outcomes and corrections [skip ci] — Deepesh J, 2026-12-08 09:12:08 UTC.
- **Files:** .review/AGENT-LOG.md; 29 additions.
- **Code changes:** Records run 264 on head f2df4839, overall cancelled by a subsequent PR run. The agent log lists Android, Tests/frontend, Linux Wails, targeted race, Static/vulnerability analysis and Windows Wails as failed; Generated bindings and Browser frontend contracts succeeded; WebKit, Darwin and iOS were cancelled; Windows Store was cancelled. The completed build jobs all failed with the same compile error: cache_cleanup.go passed a *os.File returned by root.Open to hasPendingMountStaging, which now expected *os.Root. It records #210 as the correction: open the child cache directory itself with os.OpenRoot, verify its identity against the parent-root entry and pass that *os.Root to the scanner. It also records the later #211–#213 fixes and run 265 queued on head #213.
- **Root cause/motivation:** Preserve exact evidence for the compile failure that blocked the cleanup batch and identify the specific type mismatch.
- **Status:** **CI evidence only; run 264 failed/cancelled on the earlier head, and the source correction was already committed in #210.**
- **Classification:** CI failure analysis; Go API type correction; run status record.
- **Pros/cons:** Distinguishes the source compile failure from platform jobs cancelled by concurrency and provides the precise correction. The run details are agent-log evidence; the current audit's exact-SHA check-runs queries return no checks and the direct run API lookup is unavailable.
- **Tests/validation:** Agent-reported run URL: https://github.com/silicon-valley-mafia/TDrive/actions/runs/48025463126. Compiler error: cache_cleanup.go:361:50, *os.File cannot be used as *os.Root. Exact-SHA check-runs query returned zero.

## Commit #215 — record Phase A status and the run-265 job matrix

- **SHA:** [f1bfb3fea79f3b214149d09011373b74df4e129a](https://github.com/silicon-valley-mafia/TDrive/commit/f1bfb3fea79f3b214149d09011373b74df4e129a)
- **Message/date:** docs: record Phase A completion and CI run 265 [skip ci] — Deepesh J, 2026-12-08 09:28:19 UTC.
- **Files:** .review/AGENT-LOG.md; 31 additions.
- **Code changes:** Records run 265 on head bac5ac57, started 09:11:26 and completed 09:26:31 UTC. The agent log says Generated bindings, Windows Wails, Android, targeted race, Browser, Static/vulnerability analysis, Tests/frontend build and Linux Wails succeeded; WebKit, iOS and Darwin Wails were cancelled; Windows Store was skipped. It records Phase A as done and reiterates the F4-1 compatibility path, F5-2 marker-checked startup cleanup, mount-staging preservation during recovery and full-logout consumption.
- **Root cause/motivation:** Record the result of the four-code-commit batch and provide a handover before the reviewer independently checks Phase A.
- **Status:** **Agent marks Phase A done; reviewer does not accept it as verified in #216.**
- **Classification:** CI evidence; Phase A handover; implementation status.
- **Pros/cons:** Distinguishes eight reportedly successful jobs from three cancelled platform jobs and the skipped Windows Store package. It does not claim the cancelled jobs passed. The next reviewer directive explicitly says Phase A is not yet verified, so this agent completion marker must not be interpreted as acceptance.
- **Tests/validation:** Agent-reported run URL: https://github.com/silicon-valley-mafia/TDrive/actions/runs/48026848383. Eight jobs succeeded, three cancelled, one skipped; no failing job was reported. Exact-SHA check-runs query returned zero. The current audit cannot independently retrieve the workflow run.



## Commit #216 — reopen Phase A for exact Windows profile-cache deletion and journal robustness

- **SHA:** [d22ba2e05fb323db74a1d7b6fed503776c641ef6](https://github.com/silicon-valley-mafia/TDrive/commit/d22ba2e05fb323db74a1d7b6fed503776c641ef6)
- **Message/date:** review: directive 09:45, Phase A not yet verified (F5-2a cross-profile delete) [skip ci] — Deepesh J, 2026-12-08 09:35:57 UTC.
- **Files:** .review/DIRECTIVE.md; 18 additions and 18 deletions.
- **Code changes/findings:** The reviewer states Phase A is not verified. F5-2a: CurrentCacheCleanupTarget records the OS default as Base=filepath.Dir(cacheDirectoryPath("")), but removePendingCacheTree deletes filepath.Join(Base, appDir). Under nonstandard Windows APPDATA, the actual default is LOCALAPPDATA/TDrive-profile-<id>; cleanup would instead delete LOCALAPPDATA/TDrive (another profile's cache) and leave the actual old profile cache. The fix is to persist the exact child name/path and delete only that leaf, preserving all existing checks. Test fixture must create both TDrive and TDrive-profile-<id>, then prove only the profile directory is removed. F5-2b: one invalid record currently poisons the whole journal on every startup; quarantine malformed/invalid journal files as pending-cache-cleanup.json.bad-<UTC>, retaining at most one. F5-2c: the scheduler has a read-modify-write race if GUI and CLI can both write; use a data-directory lock or document why concurrent processes cannot coexist. The reviewer says they reran cancelled run-265 macOS Wails, iOS and WebKit jobs at 09:36 UTC and says the agent must record later results but must not dispatch/rerun anything. The early-CI exception is revoked; only every fourth code commit may trigger CI.
- **Root cause/motivation:** Source inspection found an unsafe Windows cross-profile deletion target and reliability gaps in journal parsing/concurrent writes.
- **Status:** **Phase A re-opened; F5-2a, F5-2b and F5-2c are new reviewer blockers.**
- **Classification:** Reviewer directive; cross-profile cleanup safety; journal corruption recovery; concurrency; CI governance.
- **Pros/cons:** Defines a precise Windows regression and robust invalid-journal/concurrency requirements. It also removes the early-CI exception after two more heartbeat gaps; all future CI should be fourth code commit only.
- **Tests/validation:** Review-only. The reviewer reports rerunning the three cancelled run-265 jobs at 09:36 UTC; this audit's exact-SHA check-runs query returned zero and cannot independently verify those reruns.
- **Follow-up:** #217 explains the finding and Phase A status; #218 implements exact directory-leaf cleanup; #219 quarantine; #220 process-local serialization.

## Commit #217 — independently verify Phase A and record the F5-2a/b/c blockers

- **SHA:** [b87c57c0ac89c3e250e4b9a13fe40453e5555533](https://github.com/silicon-valley-mafia/TDrive/commit/b87c57c0ac89c3e250e4b9a13fe40453e5555533)
- **Message/date:** review: check 09:45 UTC, batch 19de26ce..f1bfb3fe [skip ci] — Deepesh J, 2026-12-08 09:36:16 UTC.
- **Files:** .review/REVIEW.md; 23 additions.
- **Code changes/findings:** Reviewer marks F2a-3 relabelled, F4-1 fixed (selected-cache mount staging plus legacy read/remove compatibility), F5-T fixed. F5-2a is opened because a nonstandard Windows APPDATA profile default cleanup target contains a hashed TDrive-profile child but the remover always appDir/TDrive, so it can delete another profile's cache. F5-2b asks for quarantine of malformed/invalid journal files; F5-2c asks for serialization of the journal read-modify-write. It records run 265 as eight jobs green on head #213 (tests, race, static, bindings, browser, Linux, Windows, Android) with Mac Wails/iOS/WebKit cancelled; reviewer says it reran those cancelled jobs at 09:36. It also records CI budget violations (#255–#265), heartbeat gaps and other process issues, and explicitly says Phase A is not VERIFIED until F5-2a is fixed and the platform reruns are green.
- **Root cause/motivation:** Independent review of the whole Phase A batch discovered the profile-specific deletion bug missed by the agent's Phase A completion log.
- **Status:** **F4/F5-T accepted; Phase A still open due F5-2a/b/c and platform verification.**
- **Classification:** Reviewer verification; cross-profile data deletion; journal resilience and concurrency; process/CI review.
- **Pros/cons:** Correctly prevents a false Phase A completion claim and prioritizes the actual cross-profile privacy risk. Exact run results are reviewer-recorded evidence; the present GitHub API did not return exact-SHA checks.
- **Tests/validation:** Review-only; the run-265 successes/reruns are attributed to .review/REVIEW.md. Exact-SHA check-runs query returned zero.

## Commit #218 — persist and delete the exact cache child, including Windows profile-hashed defaults

- **SHA:** [ec2324c5a3da7e146bc82f6c19a2f6faa55dbd32](https://github.com/silicon-valley-mafia/TDrive/commit/ec2324c5a3da7e146bc82f6c19a2f6faa55dbd32)
- **Message/date:** F5-2a: remove the exact previous cache directory — Deepesh J, 2026-12-08 09:47:14 UTC.
- **Files:** backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; internal/app/cache_location.go; 96 additions and 20 deletions.
- **Code changes:** Extends CacheCleanupTarget and pendingCacheCleanupRecord with Directory, so a target records both the base opened as root and the exact direct cache child name. Custom caches use appDir; default cache target obtains the effective full directory through cacheDirectoryPath("") and stores filepath.Base(directory), preserving names such as TDrive-profile-<id>. Removal uses Join(Base,Directory), and root-relative Lstat/Open/RemoveAll and pending-staging inspection all use the stored directory child. validCacheCleanupDirectory accepts only TDrive or TDrive-profile- followed by exactly 32 lowercase hex characters. sameCacheCleanupDirectory compares the full Base+Directory target for dedup and active-root skip. All existing cleanup tests are updated to supply Directory. Adds Windows-only TestCleanupPendingCacheLocationsRemovesOnlyNonstandardWindowsProfileCache: creates both LOCALAPPDATA/TDrive and LOCALAPPDATA/TDrive-profile-<id>, schedules the actual profile target and proves only that hashed profile directory is deleted.
- **Root cause/motivation:** #216/#217 demonstrated that deleting Join(Base,appDir) is wrong when the effective Windows default leaf is profile-hashed.
- **Status:** **F5-2a fix and targeted Windows regression added; test execution/CI verification pending.**
- **Classification:** Windows profile isolation; deferred cache cleanup target schema; exact-child deletion.
- **Pros/cons:** Removes the cross-profile deletion target ambiguity and constrains the removable child name to known TDrive cache namespaces. It keeps the existing opened-root/marker/data-overlap protections. The active-root comparison still relies on normalized path strings rather than SameFile, so filesystem aliases to the same directory may not be recognized as the same target.
- **Tests/validation:** Adds TestCleanupPendingCacheLocationsRemovesOnlyNonstandardWindowsProfileCache and extends TestCurrentCacheCleanupTargetUsesResolvedDefaultCacheBase to assert the exact directory leaf. Windows test is OS-specific; exact-SHA check-runs query returned zero.

## Commit #219 — quarantine invalid cleanup journals and allow startup to continue

- **SHA:** [8decd1f00a7681990a1af071f11463c271c31053](https://github.com/silicon-valley-mafia/TDrive/commit/8decd1f00a7681990a1af071f11463c271c31053)
- **Message/date:** F5-2b: quarantine invalid cache cleanup journals — Deepesh J, 2026-12-08 09:49:02 UTC.
- **Files:** backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 90 additions and 9 deletions.
- **Code changes:** Adds errInvalidPendingCacheCleanup and classifies non-regular/empty/oversize journal files, payloads exceeding limit, malformed JSON, non-array JSON, invalid target records and bad retry metadata as invalid journals. During startup cleanup, an invalid journal is renamed to pending-cache-cleanup.json.bad-<UTC timestamp>, a warning is logged and startup continues even if quarantine itself fails. Scheduling also quarantines an invalid prior journal before creating a new record. quarantineInvalidPendingCacheCleanup keeps at most one .bad file by removing previous quarantines before renaming the active file. Adds TestCleanupPendingCacheLocationsQuarantinesInvalidJournalAndContinues for malformed JSON and structurally invalid records, checking the active journal disappears, exactly one quarantine remains and the original bytes are preserved.
- **Root cause/motivation:** Before this change, one malformed record caused readPendingCacheCleanup to fail every startup, preventing the entire pending cleanup list from being consumed indefinitely.
- **Status:** **Invalid-journal quarantine implemented with startup continuation and tests.**
- **Classification:** Persistent journal corruption recovery; best-effort startup.
- **Pros/cons:** A corrupt journal no longer blocks startup forever and its original bytes are retained for diagnosis. Only one quarantined file is kept, so later corruption replaces older evidence. Quarantine uses path-based ReadDir/Remove/Rename rather than an os.Root-pinned parent directory; the active journal itself is checked for regular-file identity when read, but the directory entry operations are not pinned to one opened parent.
- **Tests/validation:** Adds TestCleanupPendingCacheLocationsQuarantinesInvalidJournalAndContinues with malformed JSON and invalid record cases. Exact-SHA check-runs query returned zero.

## Commit #220 — serialize pending cache-cleanup journal reads and writes

- **SHA:** [924c229d08cd9a3be597f2897b3736462b781a48](https://github.com/silicon-valley-mafia/TDrive/commit/924c229d08cd9a3be597f2897b3736462b781a48)
- **Message/date:** F5-2c: serialize cache cleanup journal updates [skip ci] — Deepesh J, 2026-12-08 09:50:51 UTC.
- **Files:** backend/datadir/cache_cleanup.go; backend/datadir/datadir_test.go; 57 additions.
- **Code changes:** Adds package-level pendingCacheCleanupMu and locks ScheduleCacheCleanup across the read/dedup/append/write sequence. cleanupPendingCacheLocations takes the same mutex while it reads, evaluates, rewrites or removes the pending journal. The comment says GUI and CLI daemon cannot own the data directory simultaneously; the mutex additionally serializes multiple Settings actions within one GUI process. Adds TestScheduleCacheCleanupPreservesConcurrentAppends, launching eight goroutines that schedule distinct targets and then asserting that all eight records remain in the journal.
- **Root cause/motivation:** Two in-process goroutines could race through journal read-modify-write and overwrite a concurrent append; reviewer also explicitly asked whether GUI and CLI can simultaneously write to a shared persistent directory.
- **Status:** **In-process journal synchronization and concurrency test added; the cross-process exclusivity assumption remains a documented dependency.**
- **Classification:** Journal concurrency; data-dir ownership; concurrent scheduling.
- **Pros/cons:** Prevents lost concurrent appends within a process and serializes cleanup consumption against scheduling. The sync.Mutex is process-local; it does not provide cross-process exclusion. The comment states GUI and CLI daemon cannot own the data directory simultaneously, but that invariant must remain true for users who launch a standalone daemon while the GUI is running. If concurrent processes can share the same APPDATA/config root, an OS-level file lock or shared data-dir lock is still needed.
- **Tests/validation:** Adds TestScheduleCacheCleanupPreservesConcurrentAppends with eight writers. Exact-SHA check-runs query returned zero.



## Commit #221 — document the F5-2 cleanup-journal follow-up and CI accounting

- **SHA:** [d19920799446f6fce06ebe97d61ab3e34494e7b0](https://github.com/silicon-valley-mafia/TDrive/commit/d19920799446f6fce06ebe97d61ab3e34494e7b0)
- **Message/date:** docs: record F5-2 follow-up and CI accounting [skip ci] — Deepesh J, 2026-12-08 09:54:04 UTC.
- **Files:** .review/AGENT-LOG.md; 32 additions.
- **Code changes:** Records the three F5-2 cleanup-journal changes: exact cache child directory persisted in the target/journal (F5-2a); invalid/corrupt journals quarantined so startup can continue (F5-2b); and process-local mutex serialization of schedule/consume read-modify-write (F5-2c). It explains the GUI/daemon process lock as the reason the mutex need not be cross-process, and records tests for the profile-specific Windows cache directory, invalid-journal quarantine and eight concurrent appends. It also documents the accidental CI triggers on the first two code commits (runs 266/267) and distinguishes completed jobs from pending/cancelled ones.
- **Root cause/motivation:** Maintain a factual reviewer/agent record for a batch that fixed a cross-profile cache deletion risk, journal corruption recovery and concurrent appends, while disclosing CI-budget mistakes instead of treating partial runs as proof.
- **Status:** **Review log only.** It explicitly says Phase A is not yet VERIFIED/DONE because run 267 is incomplete, F5-2c is not on that run's head, and macOS/iOS/WebKit remain unverified.
- **Classification:** Review evidence; journal reliability; CI budget accounting; cross-process ownership rationale.
- **Pros/cons:** Gives traceable implementation/test references and is explicit about process violations and pending jobs. The process-lock proof depends on GUI and CLI continuing to share the same per-profile data directory and retain their exclusive process lock for their full lifetime.
- **Tests/validation:** [skip ci], no product tests changed. Run/job states are attributed to the AGENT-LOG, not independently reproduced here. The log reports run 265 attempt 2 cancelled; run 266 cancelled before successful jobs; run 267 partial (generated bindings green, remaining work queued/in progress at that checkpoint).
- **Follow-up:** #222 records a more detailed run-267 job snapshot; #223 changes the directive to WAIT and triggers a reviewer-owned run on the full head.

## Commit #222 — record the partial run-267 job matrix and retain WAIT conditions

- **SHA:** [b252bb82283939ac3024e4408bee9f354d92fd17](https://github.com/silicon-valley-mafia/TDrive/commit/b252bb82283939ac3024e4408bee9f354d92fd17)
- **Message/date:** docs: record run 267 partial results [skip ci] — Deepesh J, 2026-12-08 10:00:47 UTC.
- **Files:** .review/AGENT-LOG.md; 31 additions.
- **Code changes:** Adds a timestamped checkpoint confirming the directive remained GO at the preceding head, and records run 48033342526 (head 8decd1f0, containing F5-2a and F5-2b but not F5-2c) with exact job outcomes at 10:00 UTC: generated bindings, Android, static/vulnerability, tests/frontend build, race, browser, Windows Wails and Linux Wails succeeded; iOS remained in progress; macOS Wails and WebKit remained queued. It notes there were no visible failures but the run was still queued/incomplete and cannot validate F5-2c.
- **Root cause/motivation:** Avoid reporting queued jobs as passing and make the CI evidence precise about the commit head it actually covers.
- **Status:** **Progress-log only; Phase A remains unverified.**
- **Classification:** CI job-state accounting; reviewer/agent protocol.
- **Pros/cons:** Correctly separates a successful subset from an incomplete overall run and states which code commits the run excludes. The run snapshot is time-specific and must not be reused as the final-head result.
- **Tests/validation:** [skip ci], no product changes. All run outcomes are copied from the source AGENT-LOG; no new workflow is triggered by this commit.
- **Follow-up:** #223 moves the directive to WAIT and uses a reviewer-triggered full-head workflow to include F5-2c.

## Commit #223 — set reviewer WAIT state and intentionally trigger full-head CI

- **SHA:** [74c636da1337b62ed0609bc7a02afe1c07987449](https://github.com/silicon-valley-mafia/TDrive/commit/74c636da1337b62ed0609bc7a02afe1c07987449)
- **Message/date:** review: check 10:01 UTC, batch ec2324c5..d1992079; reviewer CI trigger on full head (no skip ci, intentional) — Deepesh J, 2026-12-08 10:02:04 UTC.
- **Files:** .review/DIRECTIVE.md and .review/REVIEW.md; 34 additions and 17 deletions.
- **Code changes:** Reviewer changes State from GO to WAIT and declares F5-2a, F5-2b and F5-2c FIXED/code accepted. Directs the agent to push nothing while WAIT. The reviewer deliberately omits [skip ci] from this reviewer-owned commit to launch one workflow on the full head, superseding the incomplete run 267; the directive explicitly says the agent must not copy this behavior. Review.md records the evidence for the exact-child cleanup, malformed-journal quarantine and in-process scheduling mutex, and states that the GUI and CLI daemon are mutually exclusive through processlock.
- **Root cause/motivation:** Run 267 did not contain F5-2c and platform work was pending. A final reviewer-controlled run on the complete batch was needed before marking Phase A verified.
- **Status:** **Reviewer WAIT + exact-head CI trigger.** The reviewer accepted the code but did not yet claim the phase verified in this commit.
- **Classification:** Review disposition; CI control; STOP/WAIT governance; F5-2 acceptance evidence.
- **Pros/cons:** Keeps the implementation agent from advancing while verification is pending, and creates one exact-head run containing all three F5-2 fixes. The commit's own review note corrects the prior timeline: a later header/text says “10:40 UTC” for a reviewer rerun, but the actual rerun action was at 10:19 UTC; #228 records that correction.
- **Tests/validation:** No product tests changed. The source REVIEW.md records the reviewer-triggered run 48035496248 on full head 74c636da. The commit intentionally triggers the workflow as reviewer action, not as an agent CI-budget violation.
- **Follow-up:** #224 acknowledges WAIT; #226 records run 48035496248; #228 records the 9/11 job verification and changes the directive back to GO.

## Commit #224 — acknowledge reviewer WAIT without changing code

- **SHA:** [33ceb45aa346c9bae9e8f10b159436d5a0743125](https://github.com/silicon-valley-mafia/TDrive/commit/33ceb45aa346c9bae9e8f10b159436d5a0743125)
- **Message/date:** docs: acknowledge reviewer wait directive [skip ci] — Deepesh J, 2026-12-08 10:05:46 UTC.
- **Files:** .review/AGENT-LOG.md; 7 additions.
- **Code changes:** Records that the agent re-read the directive and review file at head 74c636da, acknowledges State WAIT, and will not push code, heartbeat commits, trigger CI, or begin Phase B/C until a later reviewer-owned GO instruction.
- **Root cause/motivation:** Make the work stoppage explicit after the reviewer changed the branch directive.
- **Status:** **Protocol acknowledgement only.**
- **Classification:** Review log; WAIT-state compliance.
- **Pros/cons:** Avoids unauthorized changes while full-head CI is pending. No product functionality is added.
- **Tests/validation:** [skip ci]; no tests changed. No additional CI run.
- **Follow-up:** #225 relays an owner-requested handover; #227 later confirms the prolonged WAIT state.

## Commit #225 — record the owner's request for another task while WAIT remains active

- **SHA:** [cd22b4651290ae2225e62a621b2b5760652d271b](https://github.com/silicon-valley-mafia/TDrive/commit/cd22b4651290ae2225e62a621b2b5760652d271b)
- **Message/date:** docs: relay owner request for next task [skip ci] — Deepesh J, 2026-12-08 10:12:46 UTC.
- **Files:** .review/AGENT-LOG.md; 7 additions.
- **Code changes:** Records the owner's message that the agent is idle and requests a new task, while still acknowledging that Phase A verification and a new reviewer GO directive are required before resuming. The note explicitly says this handover does not lift State WAIT.
- **Root cause/motivation:** Preserve the owner’s request and avoid treating it as implicit permission to start the next phase.
- **Status:** **Communication/log entry only.**
- **Classification:** Owner handover; review-state traceability.
- **Pros/cons:** Prevents ambiguity about whether a general “give me a task” message overrides a reviewer-controlled WAIT directive. Does not advance the implementation.
- **Tests/validation:** [skip ci]; no product tests changed.
- **Follow-up:** #226 records the reviewer-run CI matrix and #228 is the explicit GO authorization.

## Commit #226 — record the reviewer-triggered full-head CI results

- **SHA:** [5695a1d9987750f98e89e2be1484bf719ad7e7fb](https://github.com/silicon-valley-mafia/TDrive/commit/5695a1d9987750f98e89e2be1484bf719ad7e7fb)
- **Message/date:** review: CI on full head 74c636da (run 48035496248) [skip ci] — svm-mcp-reserve[bot], 2026-12-08 10:19:17 UTC.
- **Files:** .review/REVIEW.md; 6 additions.
- **Code changes:** Records that the full-head run was green for macOS Wails (first green macOS Wails run on this PR), Windows Wails (including datadir tests for F5-2a/b/c), Linux Wails, tests/frontend build, race, static/vulnerability analysis, generated bindings, browser contracts and Android. iOS and WebKit media contracts were cancelled/not run for runner availability; Windows Store was skipped. It notes the reviewer restarted the two cancelled jobs at 10:19 UTC and that the agent remained in WAIT.
- **Root cause/motivation:** Capture full-head CI evidence for the three F5-2 changes and clarify the remaining platform gaps.
- **Status:** **Reviewer CI report; Phase A was not yet marked VERIFIED here.** The two final-head gaps were still pending/cancelled at this point.
- **Classification:** Review verification; CI evidence; platform availability.
- **Pros/cons:** Separates code-related pass states from runner-availability cancellations and confirms Windows datadir tests ran. A subsequent correction notes that the earlier wording “10:40 UTC” in the review note was a timestamp error; actual rerun time was 10:19 UTC.
- **Tests/validation:** No code/tests changed. Job states are attributed to reviewer REVIEW.md for run 48035496248; do not call iOS or WebKit green on this head.
- **Follow-up:** #227 acknowledges the continuing WAIT; #228 makes the phase-verification/GO decision while retaining the iOS/WebKit limitation.

## Commit #227 — acknowledge the extended WAIT state and record no development work

- **SHA:** [07d6066ff6abb4baca4b1d42246ea82d3ef7c242](https://github.com/silicon-valley-mafia/TDrive/commit/07d6066ff6abb4baca4b1d42246ea82d3ef7c242)
- **Message/date:** docs: acknowledge reviewer wait directive [skip ci] — Deepesh J, 2026-12-08 15:56:00 UTC.
- **Files:** .review/AGENT-LOG.md; 9 additions.
- **Code changes:** Confirms at 15:56 UTC that the directive is still State WAIT; the agent made no code, heartbeat, Phase B/C or CI changes. Records run 48035496248's state as nine successful jobs, iOS and WebKit queued, Windows Store skipped, and reiterates that the reviewer owns final VERIFIED status.
- **Root cause/motivation:** Keep a long idle interval auditable without treating the absence of failures as permission to proceed.
- **Status:** **WAIT acknowledgement only.**
- **Classification:** Process log; CI status relay; owner/reviewer authority.
- **Pros/cons:** Preserves the distinction between a green subset and incomplete platform coverage. The note depends on run state captured at that timestamp and should not be presented as a later refreshed workflow status.
- **Tests/validation:** [skip ci]; no code/test changes and no workflow trigger.
- **Follow-up:** #228 supplies the only explicit change back to GO and authorizes Phase B/C.

## Commit #228 — mark Phase A VERIFIED and authorize Phase B/C

- **SHA:** [67fa4e7049b1dd1afe28cc616af2e2a7a83a0734](https://github.com/silicon-valley-mafia/TDrive/commit/67fa4e7049b1dd1afe28cc616af2e2a7a83a0734)
- **Message/date:** review: Phase A VERIFIED (code + 9/11 platform jobs); GO Phase B+C under the standing loop [skip ci] — svm-mcp-reserve[bot], 2026-12-08 10:25:33 UTC.
- **Files:** .review/DIRECTIVE.md and .review/REVIEW.md; 41 additions and 13 deletions.
- **Code changes:** Changes State from WAIT to GO; declares Phase A VERIFIED; authorizes the agent to continue through remaining items without waiting for a per-commit review unless STOP/WAIT or a new DEFECT appears. Reasserts the develop→verify→test→bug-hunt→fix loop, demands regression tests and explicit self-review/edge cases for each item, forbids hand-edited Wails bindings and U+FFFD in frontend/src, reinstates one workflow per four code commits, and orders Phase B translations, whole-Phase-A bug sweep and Phase C wrap-up (F7 split proposal, T1–T5, proposed PR-body text and READY FOR REVIEWER marker).
- **Verification basis:** The reviewer marks Phase A verified with 9/11 jobs green: macOS Wails, Windows Wails, Linux Wails, tests/frontend build, race, static/vuln, generated bindings, browser contracts and Android succeeded; Windows Store was skipped. iOS and WebKit remained queued/cancelled on the final head, with iOS previously green on run 267 before F5-2c and WebKit not needed for this backend-only batch. These remaining gaps were accepted as non-blocking at this review step, not silently recorded as passes. #228 also corrects #226's mistaken 10:40 timestamp: the reviewer restart happened at 10:19 UTC.
- **Root cause/motivation:** The owner directed the agent to take end-to-end responsibility for the remaining PR work; the reviewer moves from per-commit implementation review to steering and defect findings.
- **Status:** **Phase A VERIFIED by reviewer; Phase B/C explicitly GO.** This is a phase gate, not PR approval or merge authorization.
- **Classification:** Phase acceptance; reviewer directive; test/bug-hunt standard; next-phase scope.
- **Pros/cons:** Provides a concrete operating procedure and explicit priority queue. It accepts two final-head platform jobs as not blocking, which should remain visible in any later compliance claim.
- **Tests/validation:** Review-only [skip ci]. Nine successful job groups are attributed to REVIEW.md for run 48035496248. iOS/WebKit are not counted as green on that final head.
- **Follow-up:** #229 reinforces owner-only merge/status authority; #230 begins the authorized localization work.

## Commit #229 — restate that only the repository owner controls PR merge/status actions

- **SHA:** [41112613d13d9e6fca71925acb7cda22702585ff](https://github.com/silicon-valley-mafia/TDrive/commit/41112613d13d9e6fca71925acb7cda22702585ff)
- **Message/date:** review: directive note on merge ownership [skip ci] — svm-mcp-reserve[bot], 2026-12-08 10:34:14 UTC.
- **Files:** .review/DIRECTIVE.md; 5 additions.
- **Code changes:** Adds an explicit rule that no agent/reviewer may merge, squash/rebase-merge, close, approve, mark ready for review or retarget PR #2 or any other PR. It clarifies that status words such as VERIFIED/FIXED/accepted describe one review step only and do not mean PR approval; the agent's commit messages should describe changes, with status recorded in AGENT-LOG.
- **Root cause/motivation:** Prevent phase-level reviewer status from being mistaken for merge/approval authority, especially after #228 says Phase A VERIFIED.
- **Status:** **Governance clarification only.**
- **Classification:** Repository ownership; merge governance; status semantics.
- **Pros/cons:** Removes ambiguity about who can perform repository-level PR actions. It is process text rather than an automated permission control; actual owner-only enforcement still depends on repository permissions and contributor discipline.
- **Tests/validation:** Review-only [skip ci]; no product changes and no CI trigger.
- **Follow-up:** #230 executes the first explicitly authorized translation tasks; no PR status/merge action is authorized by this commit.

## Commit #230 — localize cache-location notices and Settings controls across desktop locales

- **SHA:** [8cf78e1e7b13f718aac36baf2db21c8e3492f20b](https://github.com/silicon-valley-mafia/TDrive/commit/8cf78e1e7b13f718aac36baf2db21c8e3492f20b)
- **Message/date:** i18n: localize cache location controls [skip ci] — Deepesh J, 2026-12-08 11:01:05 UTC.
- **Files:** frontend/src/ui/app/AppRoot.svelte; frontend/src/ui/settings/SettingsWindow.svelte; desktop-copy.test.ts; 24 desktop locale catalogs; 294 additions and 40 deletions.
- **Code changes:** Routes the cache-unavailable notice title/message, folder-specific message with `{folder}` interpolation, dismiss aria-label, Details summary and Open Settings button through desktopText. Localizes the Settings Storage row for cache unavailable, cache location, current path fallback, `(default)`, Change…, Use default location / Use default, Open folder and restart confirmation text. Adds 10 new string keys to all 24 desktop catalog files. Adds a desktop-copy test iterating all locale options: it requires a translation outside English, passes a path containing drive syntax, Japanese text, 180 characters and literal `{literal}` braces, and asserts the interpolated folder remains intact without a leftover `{folder}` placeholder.
- **Root cause/motivation:** Phase B/F6b/F2a-i18n from #228: cache-location notice and Storage controls were visible but used hard-coded English; locale completeness and placeholder correctness needed explicit coverage.
- **Status:** **Localization implementation plus catalog interpolation test.** The cache-location feature is now localized in the relevant notice and Storage UI paths.
- **Classification:** Frontend internationalization; accessibility copy; settings UX; localization regression test.
- **Pros:** Covers both notice and Settings controls, including aria-label and the variable cache-folder path. The all-locale test checks that long/non-ASCII paths and literal braces survive placeholder substitution. Locale values are UTF-8-safe; the immediately preceding #163 separately restored the 11 accidental U+FFFD corruptions introduced by #160.
- **Cons / risks:** The test verifies key presence/interpolation, not translation quality or UI fit in every script/direction. The implementation uses desktopText, so future cache-location strings added elsewhere must use the same path rather than bypassing the catalog. The cache-folder value itself is diagnostic filesystem text and remains unlocalized by design.
- **Tests/validation:** Adds one desktop-copy test for every locale; no exact workflow pass is claimed for this [skip ci] commit. #228's 9/11 result relates to Phase A and predates this localization batch.
- **Follow-up:** Continue with commit #231 and inspect the next Phase B/whole-PR bug-hunt instructions; keep F7/T1–T5 wrap-up distinct from implementation and never treat Phase A verification as PR merge approval.


## Commit #231 — empty attempted locale-notice fix

- **SHA:** [b37a07c99cb6101fa84f31e28239ae9ddf2313b7](https://github.com/silicon-valley-mafia/TDrive/commit/b37a07c99cb6101fa84f31e28239ae9ddf2313b7)
- **Message/date:** fix(i18n): keep cache notices in the active locale [skip ci] — Deepesh J, 2026-12-08 11:04:16 UTC.
- **Files/code:** No files changed; Git reports an empty commit/tree-identical change. The message suggests a locale-notice fix, but the actual implementation is in #232.
- **Root cause/motivation:** The source AGENT-LOG in #233 says this was created during a failed first attempt to publish the locale-switch follow-up.
- **Status:** **Empty no-op commit.** No behavior change and no code commit for CI-budget counting.
- **Classification:** Empty commit; publication/retry artifact.
- **Pros/cons:** It is harmless to the source tree but adds history noise and can mislead a reader into assuming the localization issue was fixed here.
- **Tests/validation:** No files/tests changed; no validation evidence. The source log confirms the tree matched its parent.
- **Follow-up:** #232 contains the actual locale-derived notice fix; #233 records the failed first attempt and clarifies that #231 is not a code commit.

## Commit #232 — derive cache notices and restart status from the active locale

- **SHA:** [f98107204c81180c055ab5cfcff299f04b9d7d03](https://github.com/silicon-valley-mafia/TDrive/commit/f98107204c81180c055ab5cfcff299f04b9d7d03)
- **Message/date:** fix(i18n): derive cache notices from the active locale [skip ci] — Deepesh J, 2026-12-08 11:04:43 UTC.
- **Files:** frontend/src/ui/app/AppRoot.svelte, AppRoot.dom.test.ts and SettingsWindow.svelte; 40 additions and 10 deletions.
- **Code changes:** AppRoot now stores the source message key plus the folder separately, then derives display text using the current `$desktopLocale`; an unavailable-cache notice therefore changes language while it remains visible. The folder is interpolated at render time rather than being embedded in a translated string at the time the notice was first created. SettingsWindow similarly stores the untranslated restart-status key and derives `desktopText` from the current locale. Adds a DOM test that displays a missing-cache notice, switches the locale to Hindi and expects the visible notice to update to the translated form with the folder path preserved.
- **Root cause/motivation:** #230 localized the copy, but AppRoot and SettingsWindow stored the translated output as ordinary state. Changing language after notice creation could leave the old language on screen.
- **Status:** **Locale-switch correctness fix with regression test.**
- **Classification:** Reactive localization; Svelte derived state; DOM regression test.
- **Pros/cons:** Keeps the UI synchronized with the live locale and retains the filesystem path as a value rather than treating it as translation markup. The display depends on the desktop locale store being initialized; until then the derived message is intentionally empty. This adds a Svelte reactive dependency that must remain in the component lifecycle.
- **Tests/validation:** Adds `updates the unavailable cache notice when the desktop language changes`; test sets English initially and changes to Hindi while notice is mounted. No exact workflow pass is attributed to this [skip ci] commit.
- **Follow-up:** #233 records the locale-switch bug hunt and test-execution limitation; continue the storage lifecycle work in #234–#239.

## Commit #233 — record Phase B completion and locale-switch bug hunt

- **SHA:** [41c835047e7a3ce8c64fae62c57f58214019bccd](https://github.com/silicon-valley-mafia/TDrive/commit/41c835047e7a3ce8c64fae62c57f58214019bccd)
- **Message/date:** docs: record Phase B localization and locale-switch fix [skip ci] — Deepesh J, 2026-12-08 11:06:31 UTC.
- **Files:** .review/AGENT-LOG.md; 34 additions.
- **Code changes:** Records Phase B localization completion using #230, including 10 new keys in all 24 desktop catalogs, the cache folder interpolation test, static catalog-parity checks and a bug-hunt table for missing paths, long/Unicode values, platform path forms, concurrent reads, unmounted-volume behavior and RTL layouts. It records #232's fix for stale translated state in AppRoot and SettingsWindow, notes the new locale-switch test and explains that no local Vitest execution was available in the GitHub-only workflow. It also identifies #231 as an empty no-change commit from a failed first attempt and excludes it from code-commit counting.
- **Root cause/motivation:** Provide evidence and explicit limitations for the Phase B milestone instead of treating catalog edits alone as proof of UI correctness.
- **Status:** **Review log only.** It records Phase B as DONE in the source log; the tests were added but execution was still pending CI.
- **Classification:** Progress/evidence log; localization bug hunt; CI/test limitation disclosure.
- **Pros/cons:** Documents the scope and checks performed, including long paths and U+FFFD search. Some bug-hunt outcomes are source-inspection/static checks rather than executed browser or visual tests; RTL and long-string layout remains a device/browser visual verification item.
- **Tests/validation:** [skip ci]; no application code changed. The log says catalog JSON was parsed, all ten keys occurred exactly 24 times, git diff --check passed and the U+FFFD grep returned no matches. DOM/Vitest execution was pending CI, not claimed PASS.
- **Follow-up:** #234 starts the previous-cache mount-staging recovery regression; #235 implements the backend path.

## Commit #234 — add a regression for mount-write recovery from a previous custom cache

- **SHA:** [22a4ada799481b90cfc3125e01cc88c0564928b1](https://github.com/silicon-valley-mafia/TDrive/commit/22a4ada799481b90cfc3125e01cc88c0564928b1)
- **Message/date:** test(mount): cover staging recovery from previous custom cache [skip ci] — Deepesh J, 2026-12-08 11:13:31 UTC.
- **Files:** backend/mountcontroller/writer_adapter_test.go; 45 additions.
- **Code changes/tests:** Adds `TestWriterLegacyStagingRootsIncludesPendingPreviousCustomVolume`. It sets a current cache, creates a different previous custom cache with a valid marker and a staged file under `TDrive/mount-staging/42`, schedules that previous cache for deferred cleanup, calls `writerLegacyStagingRoots` for drive 42, and asserts the previous staging path is returned. This verifies the mount writer can discover old stage files referenced by durable mount-write recovery records before cleanup removes the old cache.
- **Root cause/motivation:** Changing cache locations schedules the previous cache for later deletion, but durable mount-write journal rows contain absolute staged-file paths. If the mount writer searches only the current and OS-default staging roots, staged writes from the previous custom cache cannot be recovered.
- **Status:** **Test-first regression.** The implementation follows in #235.
- **Classification:** Mount-write recovery; previous-cache compatibility; Go regression test.
- **Pros/cons:** Covers the cross-component invariant between cache cleanup and mount-write journal recovery. It uses a valid marker and direct cache layout; the subsequent implementation also needs to reject stale/mismatched markers, active roots and persistent-data overlap.
- **Tests/validation:** Adds one Go test; [skip ci], so no execution result is claimed.
- **Follow-up:** #235 adds `PendingCacheStagingRoots` and integrates it with the mount writer; #236 hardens the opened-root types and tests a mismatched marker.

## Commit #235 — recover mount-write staging from pending previous cache roots

- **SHA:** [77838d6298aa61001c48f06aefd53c6b9a8ae07d](https://github.com/silicon-valley-mafia/TDrive/commit/77838d6298aa61001c48f06aefd53c6b9a8ae07d)
- **Message/date:** fix(mount): recover staged writes from previous custom cache [CI: restore previous staging roots] — Deepesh J, 2026-12-08 11:14:48 UTC.
- **Files:** backend/datadir/cache_cleanup.go and backend/mountcontroller/writer.go; 135 additions and 6 deletions.
- **Code changes:** Adds `datadir.PendingCacheStagingRoots(driveID)`. It validates a positive drive ID, locks the pending-cache-cleanup journal, reads scheduled previous cache targets and obtains the current cleanup target. It skips the active root, normalizes/validates each previous target, opens the base root, checks base path identity and marker for custom volumes, then opens the cache child, `mount-staging` directory and drive-specific child with opened-root/file-identity checks. It returns only existing validated staging directories. `writerLegacyStagingRoots` now gathers the OS-default legacy staging root plus these previous pending-cache roots, de-duplicates them and excludes the current writer staging directory.
- **Root cause/motivation:** `mount-write` journal records retain absolute staged-file paths across restarts. Once the user changes cache location, the prior cache must remain searchable until journal recovery consumes those writes; otherwise the deferred cleanup/old-volume removal makes recoverable data unreachable.
- **Status:** **Production recovery path added.** #236 corrects the opened-root handle type and adds marker-mismatch coverage; #238 excludes persistent app data.
- **Classification:** Mount staging recovery; deferred cache cleanup integration; filesystem identity validation.
- **Pros/cons:** Preserves old cache staging as a recovery input without broadly restoring that cache as the active cache. It checks base, marker and directory identities, but the first patch uses `Open` for child directories where the helper requires `OpenRoot`; #236 fixes this type/handle error. The function returns path strings after closing the roots, so downstream readers must still apply their own validation when opening stage files.
- **Tests/validation:** Adds production code and uses an explicit custom CI trigger label rather than `[skip ci]`. No exact check-run result is attributed to this record. #234 is the test-first coverage; #236 adds a mismatched-marker extension.
- **Follow-up:** #236 changes directory handles to `OpenRoot`; #237 introduces a temporary test-file truncation later repaired by #241; #238 rejects persistent-data roots.

## Commit #236 — correct cache staging root handles and derive locale copy reactively

- **SHA:** [7af36d85eda0eef270cf1e20e0bad41b7dfa3446](https://github.com/silicon-valley-mafia/TDrive/commit/7af36d85eda0eef270cf1e20e0bad41b7dfa3446)
- **Message/date:** fix: correct cache staging handles and locale-derived copy [skip ci] — Deepesh J, 2026-12-08 11:18:25 UTC.
- **Files:** backend/datadir/cache_cleanup.go; backend/mountcontroller/writer_adapter_test.go; frontend/src/ui/app/AppRoot.svelte and SettingsWindow.svelte; 26 additions and 16 deletions.
- **Code changes:** Replaces `baseRoot.Open(child)` with `baseRoot.OpenRoot(child)` for the cache child, mount-staging child and drive child so the subsequent `Stat(".")` and root-relative checks operate on `*os.Root` directory handles. Extends the previous-cache staging test: it corrupts the old volume marker, verifies that root is no longer returned, restores the expected marker and then confirms it is found. Simplifies AppRoot and SettingsWindow reactive copy to direct `$derived(...)` expressions rather than `$derived.by(...)` callbacks.
- **Root cause/motivation:** #235's directory helper calls need opened directory roots, not regular file handles; the prior type selection would not support the intended root-relative Lstat/Open operations. The test also needs to prove that a pending journal entry cannot cause staging recovery from a volume whose identity no longer matches.
- **Status:** **Compile/API correction and negative marker test; Svelte reactive expression cleanup.**
- **Classification:** Go opened-root correctness; mount recovery security; frontend reactive localization.
- **Pros/cons:** Uses the intended `os.Root` abstraction at each directory level and prevents stale marker entries from being used for recovery. The returned root paths are still consumed later by path-based code; this API discovers candidate roots rather than returning live root handles.
- **Tests/validation:** Extends the #234 test to prove mismatched marker exclusion and restoration. `[skip ci]`; no passing workflow result claimed.
- **Follow-up:** #237 adds a persistent-data overlap test but accidentally truncates the existing datadir test file; #241 restores it.

## Commit #237 — add a persistent-data overlap test, but accidentally truncate the datadir test file

- **SHA:** [ed6dfb0ee5bb7097b922990f223531865378f0fb](https://github.com/silicon-valley-mafia/TDrive/commit/ed6dfb0ee5bb7097b922990f223531865378f0fb)
- **Message/date:** test(datadir): reject staged cleanup paths inside app data [skip ci] — Deepesh J, 2026-12-08 11:20:15 UTC.
- **Files:** backend/datadir/datadir_test.go only; +30 / −1,664 lines.
- **Code changes:** Adds `TestPendingCacheStagingRootsRejectsPersistentDataOverlap`, constructing a pending cache cleanup target that points to the persistent data directory and asserting `PendingCacheStagingRoots` must not return its staging child. However, the resulting file is unintentionally truncated: the final `TestLoadCustomCacheLocationRejectsPersistentDataOverlap` function stops at the incomplete line `if err := Load`, without its body/closing braces. The commit also deletes approximately 1,664 lines of pre-existing datadir regression tests from the same file; no other file receives those tests in this commit.
- **Root cause/motivation:** Add a test for the new recovery API's persistent-data exclusion, but the patch-generation/edit accidentally replaced most of the test file tail rather than applying only the intended insertion.
- **Status:** **Test-suite-breaking accidental truncation in this revision.** This is not a harmless test move: #237 alone leaves a syntactically incomplete Go test file. #238 and #239 still use the truncated tree; #241 restores the deleted test tail and fixes the incomplete function.
- **Classification:** Test-only patch error; compile blocker; regression-test deletion.
- **Pros/cons:** The intended overlap test is useful, but the change as committed removes broad coverage and makes the datadir test file invalid. The next repair restores the deleted coverage, but the incident means the code/test diff should have been checked for full-file replacement/truncation before commit.
- **Tests/validation:** The new overlap test itself is present, but the Go test file does not parse at this exact SHA. `[skip ci]`; no successful test run is claimed.
- **Follow-up:** #238 adds the production persistent-data overlap guard; #239 adds active-root tests but inherits the truncated test file; #241 restores the file and all displaced tests.

## Commit #238 — exclude persistent application data from previous-cache staging roots

- **SHA:** [f1eb294f77bbbe91e023c8db38522cc819c1d543](https://github.com/silicon-valley-mafia/TDrive/commit/f1eb294f77bbbe91e023c8db38522cc819c1d543)
- **Message/date:** fix(datadir): exclude persistent data from staging recovery roots [skip ci] — Deepesh J, 2026-12-08 11:20:38 UTC.
- **Files:** backend/datadir/cache_cleanup.go; 6 additions.
- **Code changes:** Before opening a previous cache root, joins the target base and child directory and calls `PathsOverlap` against the persistent config directory. If the cleanup target overlaps persistent data, it skips that target and does not return its mount-staging directory as a recovery candidate.
- **Root cause/motivation:** A well-formed cleanup-journal entry might still point into the persistent application data tree; returning its staging path to the mount writer would blur the disposable-cache/persistent-data boundary.
- **Status:** **Production persistent-data exclusion guard.**
- **Classification:** Cache cleanup/recovery path validation; durable-data isolation.
- **Pros/cons:** Reuses the shared overlap logic and fails closed for staging roots under persistent app data. This guard is separate from the earlier `PendingCacheStagingRoots` opened-root and marker checks; both are needed. The test file remains truncated at this point because #238 does not repair #237.
- **Tests/validation:** No test file changed; #237 added the intended overlap test but the file is syntactically incomplete at that commit. `[skip ci]`; no passing test result claimed.
- **Follow-up:** #239 adds tests for active-root exclusion and zero drive ID; #241 repairs the datadir test file.

## Commit #239 — test active-cache exclusion and positive drive-ID validation

- **SHA:** [e5b1105007d009e151dbe0eaf6ee91bd3ea6ea1f](https://github.com/silicon-valley-mafia/TDrive/commit/e5b1105007d009e151dbe0eaf6ee91bd3ea6ea1f)
- **Message/date:** test(datadir): cover pending staging root selection — Deepesh J, 2026-12-08 11:21:45 UTC.
- **Files:** backend/datadir/datadir_test.go; 34 additions and 33 deletions.
- **Code changes/tests:** Adds `TestPendingCacheStagingRootsSkipsActiveCacheLocation`, creating a staging directory beneath the currently active cache, scheduling that same cache as a pending cleanup target and asserting no previous staging root is returned. It also verifies a zero drive ID is rejected. The patch relocates the overlap test from #237 near the top of the file, but it does not restore the rest of the truncated test tail: the file at #239 still ends inside `TestLoadCustomCacheLocationRejectsPersistentDataOverlap`.
- **Root cause/motivation:** Cover the other two key selection boundaries for `PendingCacheStagingRoots`: never return the active cache, and never accept an invalid drive ID.
- **Status:** **Test additions on top of a still-truncated test file.** The new test cases are useful, but the test package remains compile-broken at this exact revision; #241 repairs it.
- **Classification:** Regression tests; active-vs-pending cache selection; invalid argument validation.
- **Pros/cons:** Explicitly protects the active cache from being treated as a previous cleanup root. The diff's small 34/33 shape does not undo the 1,664-line loss from #237; only the next restoration commit does so.
- **Tests/validation:** Adds active-cache and driveID-zero assertions; the overall datadir test file is still syntactically incomplete at this exact SHA. The commit message does not contain `[skip ci]`, but no exact check-run outcome is attributed here.
- **Follow-up:** #241 restores the test file; #240 changes the active work order to add Phase R memory-limit design and implementation.

## Commit #240 — add owner-mandated Phase R memory-limit work to the directive

- **SHA:** [92fb6d9723debd7ed804150c5192b0995780bc6c](https://github.com/silicon-valley-mafia/TDrive/commit/92fb6d9723debd7ed804150c5192b0995780bc6c)
- **Message/date:** review: directive adds owner item R (memory limit settings) [skip ci] — svm-mcp-reserve[bot], 2026-12-08 11:23:15 UTC.
- **Files:** .review/DIRECTIVE.md; 7 additions and 1 deletion.
- **Code changes:** Adds Phase R after Phase B and before the whole-PR Phase A bug-hunt sweep. R0 is design/inventory first: list worst-case memory consumers with file/line evidence, including upload concurrency×part size, download and streaming buffers, random-access decryptor chunking, media preview decoding, mount read-ahead/staging, `io.ReadAll` and `bytes.Buffer` whole-file paths. R1 requires a persisted Memory limit setting with Auto based on physical RAM and platform shares, fixed Low/Balanced/High presets, Custom MB, a minimum floor and hard maximum relative to RAM, plus an explanation of effective allocation. R2 requires an aggregate memory reservation budget shared by uploads, downloads, previews and staging, applying Go's `debug.SetMemoryLimit`, and backpressure/reduce concurrency/skip previews rather than OOM; large files must stream. R3 asks for reserve/release/cancel/error leak tests, injected RAM tests, floor/ceiling validation, overload stress and frontend selector tests. The bug hunt must include limit changes during transfers, low-RAM/mobile/32-bit, exact bounds and RAM detection failures.
- **Root cause/motivation:** The owner adds an explicit memory safety requirement to prevent concurrent TDrive workloads from exhausting RAM and crashing, beyond the original cache-location focus.
- **Status:** **Reviewer/owner scope expansion; no implementation in this commit.** It changes the active queue and adds a new system-wide resource-control requirement.
- **Classification:** Owner directive; process memory budget; resource-governance feature.
- **Pros/cons:** Requires a unified budget across independent memory consumers rather than a UI preference alone. This substantially expands PR scope and touches upload/download/media/mount paths; the key acceptance criterion is that all consumers reserve before allocating and release on every exit path, not just that `debug.SetMemoryLimit` is set.
- **Tests/validation:** Review-only [skip ci]; no product changes. #243 records the design inventory and #244–#246 begin calculator, persistence and UI. No runtime safety budget is implemented yet at this commit.
- **Follow-up:** #241 repairs the datadir test truncation; #243 records R0; #244 implements RAM-aware calculation; #245 preference persistence; #246 Settings UI.


## Commit #241 — restore the truncated datadir test suite

- **SHA:** [93aeca940ed6371d4bf34be50e6756c060bc1f6b](https://github.com/silicon-valley-mafia/TDrive/commit/93aeca940ed6371d4bf34be50e6756c060bc1f6b)
- **Message/date:** test(datadir): restore truncated cache location tests [skip ci] — Deepesh J, 2026-12-08 11:25:26 UTC.
- **Files:** backend/datadir/datadir_test.go only; 1,759 additions and 63 deletions.
- **Code changes:** Restores the test-file tail lost in #237, including the incomplete `TestLoadCustomCacheLocationRejectsPersistentDataOverlap` function, symlink/base/persistent-data tests, cache directory and marker identity tests, Windows APPDATA/LOCALAPPDATA profile tests, cache temp cleanup, upload source identity, cache tracing and other existing regressions. Moves the two previous-cache staging-root tests from the file tail to the top near the new journal tests. The resulting file is again a full test suite rather than a 31 KB truncated fragment.
- **Root cause/motivation:** #237 accidentally committed a 1,664-line deletion and left a Go test function syntactically incomplete; the exact-head run 270 subsequently reported `unexpected EOF` in `backend/datadir/datadir_test.go:855`.
- **Status:** **Repair of the #237 test-suite compile blocker.** It restores the deleted tests and the incomplete tail. This commit does not add product behavior.
- **Classification:** Test-file recovery; compile-blocker repair; regression-suite restoration.
- **Pros/cons:** Restores extensive prior coverage, including Windows-specific path and cache tests. The large +1,759/-63 patch is almost entirely restoration, but it follows a destructive accidental edit that should have been caught by file-size/diff review before #237 was pushed.
- **Tests/validation:** Restores the source tests but is marked `[skip ci]`; no new green workflow is attached. The review log in #243 states run 270 had failed on the truncated file and that this commit repaired the full 86,282-byte test file.
- **Follow-up:** #242 retains explicit tests for previous-root safety; #243 documents run 270 failure and the correction. The directive at #247 still says the next code commit must trigger CI because no post-repair verification run exists.

## Commit #242 — cover previous-cache staging-root overlap and active-root exclusion

- **SHA:** [53e96339cead2c99c2c1a739f6b08dce290af206](https://github.com/silicon-valley-mafia/TDrive/commit/53e96339cead2c99c2c1a739f6b08dce290af206)
- **Message/date:** test(datadir): cover previous-cache staging root safety [skip ci] — Deepesh J, 2026-12-08 11:27:24 UTC.
- **Files:** backend/datadir/datadir_test.go; 62 additions and 63 deletions.
- **Code changes/tests:** Keeps `TestPendingCacheStagingRootsRejectsPersistentDataOverlap` and `TestPendingCacheStagingRootsSkipsActiveCacheLocation` near the beginning of the file. The first ensures a cleanup journal pointing into persistent data never returns that staging path. The second schedules the active cache itself, expects no previous-cache roots, and verifies drive ID zero is rejected. The delete/re-add diff relocates those two tests rather than removing them.
- **Root cause/motivation:** Provide direct tests for the two filters in `PendingCacheStagingRoots`: exclude persistent data and exclude the active cache; only old, marker-valid roots may be returned for mount recovery.
- **Status:** **Test organization and coverage correction.** The complete test file has already been restored by #241.
- **Classification:** Go regression tests; mount staging recovery boundary; active/previous cache distinction.
- **Pros/cons:** Makes the security boundary explicit and covers invalid drive IDs. Tests use a synthetic filesystem layout; Windows and removable-media behavior still depend on the platform CI matrix.
- **Tests/validation:** Two Go tests are retained/relocated; `[skip ci]`, no execution result claimed at this commit.
- **Follow-up:** #243 records the memory inventory and CI chronology; #244 begins the RAM-aware calculator.

## Commit #243 — record Phase R memory-consumer inventory and design assumptions

- **SHA:** [7eba2dfd9cfbfe95c40a02907ce1a179a991933f](https://github.com/silicon-valley-mafia/TDrive/commit/7eba2dfd9cfbfe95c40a02907ce1a179a991933f)
- **Message/date:** docs: record Phase R memory inventory and budget design [skip ci] — Deepesh J, 2026-12-08 11:37:30 UTC.
- **Files:** .review/AGENT-LOG.md; 50 additions.
- **Code changes:** Records the run-268, run-269 and run-270 job matrices and explains the sequence: run 268 was 9 successful groups with iOS/WebKit not completed; run 269 failed due the `os.Root`/`*os.File` mismatch and Svelte `$derived.by` store-subscription issue introduced in #235; #236 fixed those; run 270 then failed on the #237 truncated datadir test file, repaired by #241. Adds a memory-consumer inventory with source references and worst-case estimates. Examples: file-service upload concurrency 3 by default (8 max), immutable photo-upload snapshots up to 30 MiB each (90 MiB default / 240 MiB max before decode/copies); Telegram part uploads up to 8×512 KiB; streaming crypto 64 KiB per active stream; multipart download requests up to 12×1 MiB; preview downloads can buffer up to 10 MiB ciphertext plus 10 MiB plaintext; thumbnail local source copy up to 30 MiB plus up to 24 MP RGBA (~96 MiB); direct media image admission up to 32 MP (~128 MiB RGBA); range caches were noted as 64 MiB per session with no aggregate cap. It also lists mount staging, preview, renditions and whole-file buffering sites, then outlines a shared transient-memory reserve and Go soft-limit plan.
- **Root cause/motivation:** Owner-requested Phase R needs an evidence-based inventory before a memory-limit design is implemented; counting only explicit upload buffers would miss decode surfaces and per-session caches that multiply across sessions.
- **Status:** **Design/inventory only.** No memory budget or runtime guard is implemented in this commit.
- **Classification:** Resource inventory; memory design; CI evidence and known build/test failures.
- **Pros/cons:** Quantifies several major buffers and identifies range-cache multiplication as a material risk. Several estimates are upper bounds rather than measured RSS and do not include all native/WebView/mpv allocations; the UI/runtime must not promise an absolute system OOM guarantee. The process ownership split remained a reviewer question at this point.
- **Tests/validation:** Review log only `[skip ci]`; no application changes. The recorded run states are taken from AGENT-LOG, not independently rerun. It explicitly records run 269 compile failures and run 270 unexpected EOF, and the restoration commits #241/#242; no post-restoration green run is claimed.
- **Follow-up:** #244 adds the platform RAM detector and calculation model; #247 answers the process-share/hard-cap questions; #248 audits missing runtime application and binding generation.

## Commit #244 — add platform physical-RAM detection and a bounded memory-limit calculator

- **SHA:** [dab4ae474a77238a95835505f5f7b81699d81cea](https://github.com/silicon-valley-mafia/TDrive/commit/dab4ae474a77238a95835505f5f7b81699d81cea)
- **Message/date:** feat(memory): add RAM-aware memory limit calculator [skip ci] — Deepesh J, 2026-12-08 11:41:45 UTC.
- **Files:** New backend/memorylimit package, platform RAM detection files and limit tests; 411 additions.
- **Code changes:** Adds `DetectPhysicalRAM` for Linux/Android via `unix.Sysinfo`, Darwin/iOS via `hw.memsize`, and Windows via `GlobalMemoryStatusEx`; unsupported platforms return an error for the caller to handle with a safe fallback. Adds Auto, Low, Balanced, High and Custom modes. Desktop Auto uses 10% physical RAM, mobile Auto 5%; desktop Max is 15% clamped to 2,048 MiB, mobile Max is 8% clamped to 512 MiB. Unknown RAM falls back to 128 MiB desktop / 64 MiB mobile. Custom floor is 128 MiB desktop / 64 MiB mobile and becomes unavailable where Max is below the floor. Presets are 256/512/1,024 MiB desktop and 96/192/384 MiB mobile, each clamped to Max. The calculator returns the effective value, device RAM, Max, Custom floor, platform, detection status and an explanation string.
- **Root cause/motivation:** Convert Phase R's proposed UI choices into a deterministic RAM-aware calculator that can be tested with injected physical-memory values rather than relying on the local test runner's hardware.
- **Status:** **Calculator and hardware detection only.** The package comment explicitly says it does not reserve memory; no consumer is throttled and no Go soft limit is set here.
- **Classification:** Platform resource detection; memory preference calculation; unit tests.
- **Pros/cons:** Separates the math from UI/runtime and makes platform fallback deterministic. The initial 8-GiB mobile test has a concrete mismatch: it expects `MaxMiB = 655` (8% of 8 GiB) even though the implementation also clamps mobile Max to 512 MiB. #248 identifies this expected test failure. Thus the calculator/test pair is not internally consistent at this commit. Presets also only describe a target; they do not enforce concurrent resource allocation.
- **Tests/validation:** Adds tests for desktop/mobile 8-GiB shares, low-RAM Auto/presets, Custom floor/ceiling, unknown RAM fallback and invalid modes. The mobile 8-GiB assertion expects 655 MiB instead of the code's 512-MiB absolute cap. `[skip ci]`; no passing run is attached.
- **Follow-up:** #245 persists the preference; #246 adds the Settings UI; #248 identifies that the bridge is missing and neither process applies the setting at startup.

## Commit #245 — persist validated memory-limit preferences

- **SHA:** [66cada4ee44f31abf3b17271b22f5a2a0044eda1](https://github.com/silicon-valley-mafia/TDrive/commit/66cada4ee44f31abf3b17271b22f5a2a0044eda1)
- **Message/date:** feat(memory): persist validated memory limit preferences [skip ci] — Deepesh J, 2026-12-08 11:42:57 UTC.
- **Files:** internal/app/memory_limit.go and memory_limit_test.go; 217 additions.
- **Code changes:** Adds App `GetMemoryLimit` and `SetMemoryLimit`. Both call the physical RAM detector (falling back to an injected zero-RAM calculation if detection fails); Set validates with `memorylimit.Calculate` before saving. Stores `memory-limit.json` in the persistent datadir. Loader Lstats and requires a regular file, opens and JSON-decodes one preference, and attempts to reject trailing JSON values. Writer creates a temp file in the data directory, encodes, Syncs and closes it, then renames to the preference path; the temp is removed on exit. Tests cover persistence across App instances, invalid Custom not replacing the prior preference, safe fallback on RAM-detection failure, and symlink/trailing-JSON rejection.
- **Root cause/motivation:** Make the calculated memory profile persistent across app launches so Settings can return the same user preference after restart.
- **Status:** **Persistence/API implementation only; not applied to runtime.** It does not set `debug.SetMemoryLimit` or load/apply the preference during GUI or daemon startup.
- **Classification:** Persistent settings; App Wails methods; file safety; Go tests.
- **Pros/cons:** Validates the new preference before replacing the last good value and uses a temp-write/sync/rename pattern. The preference read is not size-bounded and does not pin/compare the opened file to the earlier Lstat, leaving a replacement race and potential unbounded decode. The writer uses CreateTemp defaults but does not explicitly chmod/test the intended private mode or test replace failure preserving the prior file. Concurrent calls are last-writer-wins without an explicit mutex. The second JSON Decode only rejects when it returns nil; malformed non-whitespace trailing bytes return a syntax error and are accepted at this revision, corrected in #246.
- **Tests/validation:** Adds four tests for persistence, invalid-value preservation, RAM fallback and symlink/trailing-JSON behavior. Exact runtime effect remains absent, and no passing workflow is attributed to this `[skip ci]` commit.
- **Follow-up:** #246 wires the UI and fixes malformed trailing JSON detection; #247 clarifies the required CI trigger and process-sharing/hard-cap policy; #248 identifies the missing generated Wails bindings and runtime startup application.

## Commit #246 — add Memory limit controls to Settings → Storage

- **SHA:** [785be0167f090b28376cb18daa2a9f24d64bce6c](https://github.com/silicon-valley-mafia/TDrive/commit/785be0167f090b28376cb18daa2a9f24d64bce6c)
- **Message/date:** feat(memory): add Storage controls for memory profiles [skip ci] — Deepesh J, 2026-12-08 11:47:14 UTC.
- **Files:** frontend/src/api.ts, new api/memory-limit.ts, SettingsWindow.svelte, settings-window.dom.test.ts and internal/app/memory_limit.go / tests; 223 additions and 40 deletions.
- **Code changes:** Exports getMemoryLimit/setMemoryLimit wrappers from the frontend API. Adds Memory profile selector with Auto/Low/Balanced/High/Custom, Custom MiB numeric input constrained by server-provided minimum and Max, effective/Max/physical-RAM display, safe-default notice when RAM detection is unavailable, save/error/status feedback and restart-required copy. Exposes Settings Storage on mobile as well, while keeping desktop-only cache-location controls hidden and not calling cache APIs on mobile. Adds DOM tests for saving Balanced (expecting 512 MiB), restart notice and mobile availability. Fixes memory preference parsing so a second JSON decode must return `io.EOF`; a second JSON value or malformed trailing bytes now fail instead of being ignored.
- **Root cause/motivation:** Complete the user-facing R1 settings control after the calculator and persistence API were introduced.
- **Status:** **Settings UX and one preference-parse correction; significant runtime integration gaps remain.** The UI saves a preference and says restart is required, but the preference still is not wired into `runtime/debug.SetMemoryLimit` or backend startup on either the GUI or `tdrived` process. The generated Wails bridge file has not been regenerated in the source tree at this commit; #248 flags that GetMemoryLimit/SetMemoryLimit are missing from committed generated bindings.
- **Classification:** Settings UI; responsive Storage section; typed API wrappers; DOM tests; JSON parsing correction.
- **Pros/cons:** Exposes the same setting on mobile and desktop while preserving desktop-only cache controls, and validates Custom against effective Min/Max values. However, it can currently persist and display a limit without enforcing it, and the API import is not build-complete until generated Wails bindings are created. The display copy says “how much memory TDrive can use for managed work” before there is a shared budget, so it risks overpromising. The Settings control alone does not enforce reservations or cover native WebView/mpv/decoder allocations.
- **Tests/validation:** Adds DOM coverage for profile saving/effective limit and mobile Storage behavior; adds malformed trailing-bytes test to backend preference loader. Test mocks define API methods, so they do not prove the missing generated production binding. `[skip ci]`; no successful workflow evidence.
- **Follow-up:** #247 revises R1 process split and UI boundary; #248 lists the missing generated bridge, no runtime/debug.SetMemoryLimit application, no daemon startup path, the mobile Max test mismatch and persistence-hardening gaps. #250 questions whether the requested 70/30 split is needed because GUI and daemon are mutually exclusive under processlock.

## Commit #247 — answer Phase R design questions and require CI on the next code commit

- **SHA:** [40d12bb42fb8cac822ac5fa4928b049a80cb0e5a](https://github.com/silicon-valley-mafia/TDrive/commit/40d12bb42fb8cac822ac5fa4928b049a80cb0e5a)
- **Message/date:** review: directive answers the two R design questions; next code commit runs CI [skip ci] — Deepesh J, 2026-12-08 11:49:35 UTC.
- **Files:** .review/DIRECTIVE.md; 20 additions and 1 deletion.
- **Code changes:** Sets an explicit CI correction: the four-code and fifth code commits after run 270 both carried `[skip ci]`; the next code commit must omit it and trigger the first CI after test-file restoration and R work. Answers Q1 with a split memory limit across GUI and `tdrived` if both were active: a single process receives 100%; if both run, each has a share that sums to no more than the device total, with 70% assigned to transfers/mounts and 30% to the other as fallback if code-owner inventory cannot refine it. Settings must show total and per-process shares; tests must cover sum/rounding, single-process case and change propagation. Answers Q2 by keeping OS-level hard caps/job objects/cgroups/RLIMIT out of scope and requiring accurate UI/PR wording that the setting limits TDrive-managed working memory, not total RSS/system OOM. Requires aggregate media range-cache LRU, direct-image pixel reservation with preview fallback, fMP4 segment cap/charge and thumbnail decode reservation, each with tests.
- **Root cause/motivation:** Resolve design questions before Phase R implementation and ensure the long unverified batch runs CI on the next code change.
- **Status:** **Reviewer direction and CI trigger requirement only.** No code. The process split instruction is later questioned by #250 because the current processlock prevents GUI and daemon from running simultaneously for the same data directory.
- **Classification:** Resource-governance design; process-sharing decision; native-memory boundary; CI budget enforcement.
- **Pros/cons:** Defines concrete aggregate protections beyond a soft Go heap target and explicitly disclaims OS-level OOM prevention. The 70/30 fallback may be unnecessary if the process exclusivity invariant is proven and maintained; see #250. It also means a memory limit without a shared in-process budget is not enough to constrain allocations before they occur.
- **Tests/validation:** Review-only `[skip ci]`; no product changes. It states run 270 was red and no CI ran on the restored test file or R code. It requires the next code commit to trigger CI.
- **Follow-up:** #248 audits the initial implementation and identifies blockers; #250 supplies processlock evidence and asks whether 100% single-owner allocation should replace the 70/30 split.

## Commit #248 — record memory-setting audit blockers and the process-ownership question

- **SHA:** [8387c9826f2295a9695a0af1d8340918e87d8a41](https://github.com/silicon-valley-mafia/TDrive/commit/8387c9826f2295a9695a0af1d8340918e87d8a41)
- **Message/date:** docs: record memory setting audit findings [skip ci] — Deepesh J, 2026-12-08 12:03:13 UTC.
- **Files:** .review/AGENT-LOG.md; 22 additions.
- **Code changes:** Records audit of #244–#246 and identifies: generated Wails bridge missing GetMemoryLimit/SetMemoryLimit; no `runtime/debug` import or `debug.SetMemoryLimit` application; neither GUI nor daemon startup loads the preference; GUI and daemon have separate Go heaps and need a process-ownership decision; 8-GiB mobile Max test expects 655 MiB while the 512-MiB absolute mobile cap makes expected 512; preference writer should explicitly enforce/test private permissions and replacement failure; Custom/unknown RAM UI cases need validation; and restart wording must remain accurate unless a safe live IPC update reaches both processes. It records a bug-hunt table for low-RAM, unknown RAM, Windows/macOS path behavior, concurrent settings calls and native decoder memory.
- **Root cause/motivation:** A UI and persisted JSON file do not constitute an operative memory limit; reviewers need a source-level gap list before implementing the actual allocator/runtime guard.
- **Status:** **Audit note only; Phase R remains incomplete.**
- **Classification:** Design review; blocking defect inventory; process ownership and runtime integration.
- **Pros/cons:** Prevents the feature from being represented as effective before startup application and aggregate budgeting exist. It remains a reviewer/agent note and does not itself fix any blocker.
- **Tests/validation:** Review log only `[skip ci]`; no product changes. States no code change or workflow run was made in the audit.
- **Follow-up:** #249 creates a fresh URL-import review directive; #250 documents processlock ownership and asks the reviewer to decide whether a broker/split is needed.

## Commit #249 — establish the next URL-import/browser-drop review loop

- **SHA:** [44b53d768ec4e6c1ce578dc2e2bf544b8534410e](https://github.com/silicon-valley-mafia/TDrive/commit/44b53d768ec4e6c1ce578dc2e2bf544b8534410e)
- **Message/date:** review: set up the review loop for URL import and browser drop [skip ci] — Deepesh J, 2026-12-08 12:05:42 UTC.
- **Files:** Adds .review/AGENT-LOG.md, .review/DIRECTIVE.md and .review/README.md; 117 additions.
- **Code changes:** Creates a new review loop for one direct URL import, browser drag/drop and clipboard-pasted files. Explicitly identifies PR branch `feature/url-import` as based on master `d1f8b257` rather than the older research base `fc01ebf3`. Limits initial scope to research phases 1 (direct HTTP/HTTPS URL), 2 (multiple URLs/queue) and 06 (browser drag-and-drop/paste); explicitly excludes yt-dlp/X/YouTube page resolution, aria2c/resumable, FFmpeg/format picking, cookies/logins and channel monitoring. Gives a phased plan for baseline, design, direct URL flow, multiple URLs, browser drops/paste, translations, whole-feature bug sweep and wrap-up. Defines reviewer-owned GO/STOP/WAIT directive, append-only logs, heartbeat, no status words in commit subjects, and owner-only merge/status governance. The AGENT-LOG skeleton initially starts a new log for the URL-import workstream.
- **Root cause/motivation:** Owner requested a separate URL-import/browser-drop feature and the same evidence-driven implementation/review loop, rather than continuing to treat cache-location and new direct-import work as one unstructured task.
- **Status:** **Review/process setup only.** No product feature code or tests changed in this commit.
- **Classification:** New feature scope; branch review protocol; phased engineering directive; CI budget and merge governance.
- **Pros/cons:** Establishes clear initial scope and protects the original F1 direct-download feature from early platform/media expansion. However, this review control material is introduced inside the PR #4 integration history and its log is again initially labelled for PR #3, so maintainers should distinguish the branch's integration PR from the logical feature workstream. The source repo history later removes `.review/` and the feature scope expands significantly in subsequent commits.
- **Tests/validation:** Review-only `[skip ci]`; no app tests changed.
- **Follow-up:** #250 raises the memory process-ownership question while the new URL-import review loop is active; subsequent commits should be judged against the current directive and later scope changes, not this initial narrow scope alone.

## Commit #250 — question whether a GUI/daemon memory split is necessary under the process lock

- **SHA:** [be3f89974149739e374800f3f86bf3f65c8fb771](https://github.com/silicon-valley-mafia/TDrive/commit/be3f89974149739e374800f3f86bf3f65c8fb771)
- **Message/date:** docs: record memory process ownership question [skip ci] — Deepesh J, 2026-12-08 12:09:15 UTC.
- **Files:** .review/AGENT-LOG.md; 21 additions.
- **Code changes:** Adds process-ownership evidence: GUI App startup acquires `processlock.Acquire("gui")` before constructing the shared core.Engine; CLI daemon startup acquires `processlock.Acquire("daemon")` before constructing that same engine. Both use the same per-user datadir path and `.guard` inode; the second process receives `ErrAlreadyRunning`. CLI operates as a daemon client and does not construct a second engine while GUI is active. Based on that invariant, proposes that the single active backend owner receives 100% of the total memory budget and the inactive owner gets 0%, rather than applying an arbitrary 70/30 split; the 70% transient reserve remains internal to the active process. Asks reviewer Q1 to confirm keeping the existing exclusive-owner contract or explicitly changing processlock to allow concurrent GUI/daemon engines. Reiterates that WebView/mpv/native decoders sit partly outside Go heap budget and UI help must describe TDrive-managed working memory, not total process/system memory.
- **Root cause/motivation:** The #247 reviewer instruction assumes simultaneous GUI and daemon processes are possible, but existing code's exclusive per-user data-dir lock appears to make that state impossible. A fixed 70/30 split would unnecessarily reduce the only active engine's available budget unless the lock contract changes.
- **Status:** **Design question; no runtime memory enforcement.** It recommends 100% to the active single process but awaits reviewer confirmation.
- **Classification:** Process ownership; memory budget allocation; design clarification; daemon/GUI lock invariant.
- **Pros/cons:** Grounds the decision in concrete startup and processlock call sites and avoids inventing a cross-process broker for mutually exclusive engines. The conclusion depends on all GUI and daemon launch paths acquiring the same lock for the full engine lifetime; future multi-instance or distinct data-directory behavior would need a new model.
- **Tests/validation:** Review log only `[skip ci]`; no code/test changes.
- **Follow-up:** Await the reviewer answer to Q1; do not call Phase R complete until generated bindings, preference application in GUI/daemon, aggregate memory reservations, image/thumbnail pixel reservations, range-cache aggregate LRU, fMP4 segment budget and required stress/error/cancel tests are implemented and verified.

## Commit #251 — record the PR #3 URL-import baseline and initial design

- **SHA:** [71303db0f26e0b12b5c9d94f110db36724e0aed7](https://github.com/silicon-valley-mafia/TDrive/commit/71303db0f26e0b12b5c9d94f110db36724e0aed7)
- **Message/date:** Record PR #3 baseline and intake design [skip ci] — Deepesh J, 2026-12-08 12:15:52 UTC.
- **Files:** .review/AGENT-LOG.md; 55 additions.
- **Code changes:** Records feature baseline as feature/url-import at 44b53d768ec4e6c1ce578dc2e2bf544b8534410e, based on master d1f8b257f2aecebbbc2da542b2f4d17df86d3c24. Maps the existing upload service, App bridge, cancellation, native drop, frontend queue, cache staging and resumable-source ownership with source line references. Design proposes direct HTTP(S) GET into app-owned cache staging, then reuse UploadWithFailures and the existing queue; bounded item/file/aggregate/parallelism/disk budgets; public-IP DNS resolution and redirect revalidation; credential stripping; filename sanitation; explicit resolving/downloading/ready/uploading states; cleanup after transfer unless a durable resumable source references the bytes; bounded data URI/File handling; and no unsupported blob URL. Initial scope is one direct URL, with multiple URLs and browser drops later.
- **Root cause/motivation:** Establish an evidence-based entry point for URL import and browser image/video drag-drop without duplicating the upload scheduler or reusing durable resumable storage for transient bytes.
- **Status:** **Baseline/design documentation only.** No product code or tests changed.
- **Classification:** Feature baseline; architecture/intake design; security and lifecycle requirements.
- **Pros/cons:** Reuses existing queue and failure semantics, separates ephemeral URL staging from durable resumable sources, and recognizes native Wails file-drop paths are distinct from HTML5 File/URL payloads. The baseline headings say 13:00 UTC even though the commit was written at 12:15:52 UTC; #254 corrects that. The initial research claim relied on a repository code-search miss, which the reviewer says is not equivalent to reading the proposal.
- **Tests/validation:** Review log only [skip ci]; no code/tests changed.
- **Follow-up:** #252/#253 require direct research-file reading and the browser payload priority; #254 records the research delta; #257 begins U1.

## Commit #252 — add reviewer findings F1–F4 to the URL-import directive

- **SHA:** [f590d4bf826665bdd9a6bb925662a5f9664baadc](https://github.com/silicon-valley-mafia/TDrive/commit/f590d4bf826665bdd9a6bb925662a5f9664baadc)
- **Message/date:** review: directive adds F1-F4 from the 12:17 check [skip ci] — Deepesh J, 2026-12-08 12:18:03 UTC.
- **Files:** .review/DIRECTIVE.md; 7 additions and 1 deletion.
- **Code changes:** Directs the agent to correct the two future timestamps with an append-only correction; determine whether HTML5 drop events reach WebView2, WKWebView and WebKitGTK; read the supplied proposal/security/verification documents rather than rely on code search; and put the work-item ID first in commit subjects. U1 may start while the research is completed.
- **Root cause/motivation:** The initial design was plausible but did not prove research completeness or how browser image/video drops reach the application.
- **Status:** **Reviewer instruction only.** No code/test changes.
- **Classification:** Review findings; acceptance criteria; browser drop delivery research.
- **Pros/cons:** Makes browser payload priorities explicit and identifies missing research. Generic framework documentation cannot guarantee what a specific browser/site/OS will deliver.
- **Tests/validation:** Review-only [skip ci]; no application tests changed.
- **Follow-up:** #253 expands the exact browser-drop contract; #254 records research and source inspection.

## Commit #253 — require URL-based webpage image/video drops

- **SHA:** [33c733765d26842cbd8036c2ca1d11f568ab23c4](https://github.com/silicon-valley-mafia/TDrive/commit/33c733765d26842cbd8036c2ca1d11f568ab23c4)
- **Message/date:** review: notes on the baseline and design (F1-F4) [skip ci] — Deepesh J, 2026-12-08 12:18:07 UTC.
- **Files:** .review/REVIEW.md; 16 additions.
- **Code changes:** Reviewer approves the overall architecture and security bounds but defines payload priority: native OS paths; real DataTransfer.files bytes; text/uri-list, text/x-moz-url or img/video source URL from text/html; bounded data-URL decoding; then visible unsupported feedback for blob-only or empty payloads. Requests Wails beta.22 source line references for WebView2, WKWebView and WebKitGTK DOM drop delivery with EnableFileDrop enabled.
- **Root cause/motivation:** The owner's requirement is to save a webpage image/video when dragged, not merely accept a drag that already contains local bytes.
- **Status:** **Reviewer clarification only.** No implementation.
- **Classification:** Product behavior acceptance; browser drag/drop payload contract.
- **Pros/cons:** Gives a concrete priority order and explicit unsupported fallback. Framework source can show native and DOM listeners are separate, but cannot guarantee that every site/browser produces a particular payload.
- **Tests/validation:** Review-only [skip ci]; no tests changed.
- **Follow-up:** #254 records the proposal research and Wails native-vs-DOM distinction; later U3 work must manually test webpage image/video drops on each desktop webview.

## Commit #254 — correct baseline timestamps and record proposal research/drop-delivery findings

- **SHA:** [7e8f860c8accd287fc2e532e93c206bb39c0ca8c](https://github.com/silicon-valley-mafia/TDrive/commit/7e8f860c8accd287fc2e532e93c206bb39c0ca8c)
- **Message/date:** D: correct baseline notes and record research findings [skip ci] — Deepesh J, 2026-12-08 12:19:52 UTC.
- **Files:** .review/AGENT-LOG.md; 25 additions.
- **Code changes:** Corrects the writing time to 12:15 UTC. Records direct reading of the security/reliability, verification-matrix and browser intake/drop/clipboard proposal documents. Research adds stable intake IDs/review model, cross-origin credential stripping, Content-Length plus actual streamed-byte caps, random app-owned staging, path ownership validation, untrusted filename/MIME, disk-full and unknown Telegram outcome tests. It explicitly defers yt-dlp/platform pages, aria2c/resumable acquisition, FFmpeg and media variants. It rejects external helper processes and background clipboard polling for this first direct-download scope. Records that Wails beta.22 native WindowFilesDropped exposes OS paths separately from HTML5 DOM payloads; WebView2, WKWebView and WebKitGTK are separate implementations. Source inspection suggests EnableFileDrop does not itself swallow non-file DOM drops, but actual payload formats remain browser/site/platform-dependent.
- **Root cause/motivation:** Complete the research and evidence requested by #252/#253 and correct inaccurate time labels before implementation proceeds.
- **Status:** **Research/process documentation only.** No product code changed.
- **Classification:** Requirements traceability; security research; native-vs-DOM drop architecture.
- **Pros/cons:** Aligns implementation with the supplied security/verification proposals and makes browser-drop uncertainty explicit. Framework source inspection does not replace manual OS/browser tests for actual image/video drags.
- **Tests/validation:** Review log only [skip ci]; no product tests changed. Physical drop tests remain future verification.
- **Follow-up:** #255 withdraws the tentative memory split; #257 begins direct URL download; browser drop remains later U3 work.

## Commit #255 — withdraw the 70/30 process split in favor of the exclusive-lock owner

- **SHA:** [d314d5f414254cfb71ad2ed0fbbf6aa375739b2f](https://github.com/silicon-valley-mafia/TDrive/commit/d314d5f414254cfb71ad2ed0fbbf6aa375739b2f)
- **Message/date:** review: directive replaces the process split with single-owner 100% [skip ci] — Deepesh J, 2026-12-08 12:22:07 UTC.
- **Files:** .review/DIRECTIVE.md; 2 additions and 5 deletions.
- **Code changes:** Withdraws the earlier 70/30 GUI/daemon split. States GUI and tdrived do not run at the same time under the per-user processlock; the lock owner gets 100% of the configured memory limit. Both startup paths must load/apply the preference. Settings changes apply immediately to the active GUI process; daemon uses the saved value on its next start.
- **Root cause/motivation:** #250 demonstrates that GUI and daemon share an exclusive per-user data-directory process lock; a fixed 70/30 split would waste memory while the other process is inactive.
- **Status:** **Reviewer design correction.** No implementation in this commit.
- **Classification:** Process ownership; memory budget allocation; directive correction.
- **Pros/cons:** Fits the existing lifecycle and avoids an unnecessary inter-process broker. Correctness depends on every engine owner holding the same lock for its full lifetime.
- **Tests/validation:** Review-only [skip ci]; no code/tests changed.
- **Follow-up:** #256 records the R1 audit and generated-binding procedure; #258 attempts startup integration but misses daemon application.

## Commit #256 — close R1 design questions and require generated-binding evidence

- **SHA:** [7915bf404fbc63b00d831097b285130e3d6a9b09](https://github.com/silicon-valley-mafia/TDrive/commit/7915bf404fbc63b00d831097b285130e3d6a9b09)
- **Message/date:** review: rulings on the R1 audit and the process-ownership question [skip ci] — Deepesh J, 2026-12-08 12:22:10 UTC.
- **Files:** .review/REVIEW.md; 13 additions.
- **Code changes:** Confirms real R1 gaps: no debug.SetMemoryLimit call, no daemon startup path, a 655-vs-512 mobile Max assertion mismatch, no explicit private-mode/replacement-preserves-old preference test, and UI validation gaps. Adopts exclusive-lock ownership: whichever process holds processlock applies 100%; both GUI and daemon startup paths must load/apply it; Settings applies changes to the active GUI process and daemon sees the saved preference next start. Requires the missing Wails binding to be copied byte-for-byte from the Generated bindings CI job into a dedicated generated-only commit.
- **Root cause/motivation:** Resolve process ownership and define an auditable way to regenerate Wails bindings in a Git-only workflow.
- **Status:** **Reviewer ruling only; R1 remains incomplete.**
- **Classification:** R1 review findings; processlock semantics; generated binding contract; CI gate.
- **Pros/cons:** Defines the runtime owner and prevents hand-invented binding files. The generator diff still needs to be produced and applied; this commit does not provide it.
- **Tests/validation:** Review-only [skip ci]; no product changes.
- **Follow-up:** #257 introduces U1; #258 attempts memory runtime integration; later commits must complete daemon startup and generated bindings.

## Commit #257 — add a bounded SSRF-aware direct URL downloader and App upload bridge

- **SHA:** [cfa9e1b2248aa774f24fe33bd8cccf705a634300](https://github.com/silicon-valley-mafia/TDrive/commit/cfa9e1b2248aa774f24fe33bd8cccf705a634300)
- **Message/date:** U1: add secure direct URL acquisition and upload bridge [skip ci] — Deepesh J, 2026-12-08 12:25:14 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/url_download.go and tests; internal/app/app.go; +502/−1.
- **Code changes:** Adds tdrive-url-import- to the owned cache-temp prefix list. Adds URLDownloader with HTTP/HTTPS-only URL parsing, no userinfo, DNS resolution on each dial, rejection of non-public IP answers (loopback/private/link-local/CGNAT/metadata/IPv6 local/mapped), pinned IP dialing, no system proxy, connect/TLS/header/idle/overall timeouts, redirect cap, and cross-origin removal of Authorization/Cookie/Proxy-Authorization. Streams through a fixed 128 KiB buffer into an app-owned cache temp, rejects oversized Content-Length or streamed body, empty response and short advertised body, Syncs output and sanitizes Content-Disposition/URL-path filenames. Adds App.ImportURLToDriveFS: verifies the expected destination remains active, acquires through the existing upload cancellation slot, downloads to cache staging, calls UploadWithFailures, then removes the staged source only after checking whether the uploader retained it for resumable ownership.
- **Root cause/motivation:** Implement the first direct HTTP(S) import without a third-party downloader or second upload scheduler; existing uploader failure/encryption/destination semantics remain authoritative.
- **Status:** **Initial direct URL acquisition/upload bridge.** Single direct URL only; no platform page resolution or browser File payload handling.
- **Classification:** SSRF/network policy; bounded HTTP streaming; filename sanitation; cache staging; App upload/cancellation integration.
- **Pros/cons:** No proxy inheritance, per-dial public-IP validation and redirect checks, credential stripping and strict byte/time limits. Reuses the existing uploader. However, fallback naming initially uses the original URL rather than the final redirect URL; #260 corrects this. Cleanup initially calls absolute os.Remove after upload; that is not as strong as the repo's descriptor-pinned temp cleanup and warrants review if the volume disappears/path is replaced after staging.
- **Tests/validation:** Adds tests for streaming/sanitized filename, header/body caps, unsafe DNS answers, private redirects, cross-origin credential stripping, timeout/cancellation, invalid URLs, filename sanitation and public-IP policy. [skip ci]; no pass claimed.
- **Follow-up:** #259 moves staging into a private per-import directory; #260 fixes redirected-resource filename selection. Multiple URLs/browser drop remain later work.

## Commit #258 — add Go soft-limit application and startup preference resolution, but leave daemon startup incomplete

- **SHA:** [997219585a878863c33af8f9dbefffd3462b6d39](https://github.com/silicon-valley-mafia/TDrive/commit/997219585a878863c33af8f9dbefffd3462b6d39)
- **Message/date:** fix: apply memory limits safely across backend startup — Deepesh J, 2026-12-08 12:27:19 UTC.
- **Files:** backend/daemon/server.go; backend/memorylimit/limit.go and tests; 24 desktop locale JSON catalogs; SettingsWindow and DOM tests; internal/app/app.go and memory_limit.go; +730/−76.
- **Code changes:** Adds memorylimit.Apply using runtime/debug.SetMemoryLimit, a 4 KiB-bounded ReadPreference with Lstat/regular-file and SameFile checks, JSON/trailing-content rejection, Auto fallback on missing/invalid preference, and ApplyFromFile. GUI App startup calls applyMemoryLimitPreference after acquiring processlock; SetMemoryLimit applies the new effective limit immediately to the GUI process. Corrects the mobile 8-GiB Max expectation to 512 MiB and makes Custom unavailable when RAM is unknown. UI status says the setting is saved/applied to this process, disables Custom if RAM is unknown, and explains WebView/mpv/native decoder memory sits partly outside the limit. Adds tests for mobile cap and debug.SetMemoryLimit; adds memory-related strings to the desktop catalogs.
- **Root cause/motivation:** Address the no-Go-soft-limit and unknown-RAM issues from the R1 audit, and make the preference effective for the GUI runtime.
- **Status:** **GUI process application added; daemon integration is incomplete and the daemon package is build-broken at this exact commit.** backend/daemon/server.go imports backend/memorylimit but the Run function does not reference the package; the import is unused. There is no ApplyFromFile call in daemon startup at this head.
- **Classification:** Runtime soft memory limit; preference loading/validation; GUI startup; Settings behavior; localization.
- **Pros/cons:** Adds bounded and same-file preference reads, plus actual Go soft-limit application in the GUI. A Go soft limit is a GC pacing target, not an aggregate allocation reservation system. Direct-image/thumbnail/media-range/fMP4 guards requested by R2 are absent. The unused daemon import blocks compilation; GUI-only application also fails the requirement that whichever process owns processlock must enforce the limit. Several newly added catalog values are English fallback, so translation quality is incomplete.
- **Tests/validation:** Adds TestMobileMaximumIsHardCappedAt512MiB and TestApplySetsValidatedGoSoftMemoryLimit, extends unknown-RAM Custom validation and Settings DOM behavior. No exact-head passing run is attributed.
- **Follow-up:** Fix the daemon import by calling the shared preference application after lock acquisition and test the daemon startup path; implement shared reservations and the R2 guards before treating Phase R as complete.

## Commit #259 — isolate URL acquisition in a private directory and extend startup cleanup

- **SHA:** [999823092abd63a7d596a606816d179a22e206aa](https://github.com/silicon-valley-mafia/TDrive/commit/999823092abd63a7d596a606816d179a22e206aa)
- **Message/date:** U1: correct staged filenames and scratch ownership [skip ci] — Deepesh J, 2026-12-08 12:30:45 UTC.
- **Files:** backend/datadir/datadir.go and tests; backend/services/file/url_download.go and tests; internal/app/app.go; +79/−35.
- **Code changes:** Sets URLDownloadMaxBytes to 2,000,000,000 bytes, adds a test-only dial override while production dialing remains unchanged, and relies on HTTP client's CheckRedirect handler rather than a redundant outer redirect loop. Creates a random per-import directory beneath cache with MkdirTemp, chmods it 0700, creates the sanitized filename exclusively with 0600, streams/syncs and returns the full path. Errors remove the per-import directory. Cache startup cleanup now recognizes owned tdrive-url-import- directories and attempts to remove those as orphaned workspaces. App cleanup removes the staging directory after the uploader no longer retains the source.
- **Root cause/motivation:** Group transient import bytes under an app-owned random directory to avoid filename collision and allow whole-workspace cleanup after crash or cancellation.
- **Status:** **Private-directory staging implemented, but this exact revision has two compile blockers and a cleanup-safety concern.** backend/datadir/datadir.go imports strings twice, a duplicate import. backend/services/file/url_download.go still references the removed current variable in safeURLDownloadFilename, so it is also undefined; #260 fixes that reference but not the duplicate import.
- **Classification:** URL staging ownership; directory cleanup; test dial seam; compile regression.
- **Pros/cons:** Private 0700 workspace, 0600 payload and O_EXCL protect staging names and file bytes. The startup cleanup change enumerates the cache by path and uses os.RemoveAll on a constructed absolute path for URL workspaces, rather than a pinned os.Root removal; this is weaker than the opened-root cleanup discipline earlier introduced for cache operations and merits a path-replacement/unmount review.
- **Tests/validation:** Extends datadir cleanup test for URL workspaces; downloader tests route validated public dials to local listeners while using injected DNS, and test private redirect rejection. [skip ci]; no pass claimed.
- **Follow-up:** #260 changes filename source to response.Request.URL but leaves the duplicate import. Restore compile validity and root-relative removal in later commits.

## Commit #260 — derive the filename from the final redirected URL

- **SHA:** [6ea74d3726400a9ac0e45d2c61c8294f10852004](https://github.com/silicon-valley-mafia/TDrive/commit/6ea74d3726400a9ac0e45d2c61c8294f10852004)
- **Message/date:** U1: correct redirect naming and private staging cleanup [skip ci] — Deepesh J, 2026-12-08 12:33:01 UTC.
- **Files:** backend/services/file/url_download.go; one addition and one deletion.
- **Code changes:** Changes the filename fallback input from the removed current variable (the original URL) to response.Request.URL, the final request URL after automatic redirect handling. Content-Disposition remains preferred.
- **Root cause/motivation:** #259 removed the manual redirect variable but left a stale reference; fallback name/extension should match the downloaded endpoint.
- **Status:** **One-line redirect filename/compile correction.** It fixes the undefined current reference but does not fix #259's duplicate strings import.
- **Classification:** HTTP redirect semantics; filename selection; compile repair.
- **Pros/cons:** Uses the final redirected URL basename. It still relies on safeURLDownloadFilename for path stripping/reserved-name sanitation.
- **Tests/validation:** No new test for redirect without Content-Disposition where the final path basename differs from the original. [skip ci]; no pass claimed.
- **Follow-up:** Fix the remaining duplicate import/build failure; add a redirected-resource filename regression and audit URL workspace cleanup for opened-root safety.


## Commit #261 — make the memory-limit frontend adapter tolerate missing generated Wails functions

- **SHA:** [f834ffc21bb02224d8f8db054d39b2a36dfa0ca7](https://github.com/silicon-valley-mafia/TDrive/commit/f834ffc21bb02224d8f8db054d39b2a36dfa0ca7)
- **Message/date:** fix: resolve memory limit bindings dynamically [skip ci] — Deepesh J, 2026-12-08 12:33:58 UTC.
- **Files:** frontend/src/api/memory-limit.ts, new memory-limit.test.ts, a Settings DOM assertion and internal/app/memory_limit.go comment; +143/−12.
- **Code changes:** Replaces direct named imports of GetMemoryLimit/SetMemoryLimit with a namespace import of the generated App module, a typed Record lookup helper that checks each property exists and throws a clear error if unavailable, and runtime calls through invokeBackend. Adds normalization of Wails snake_case response fields to camelCase view-model fields and conversion of customMiB back to custom_mib on save. Adds tests for normalization, saved-value mapping and loading an Auto preference.
- **Root cause/motivation:** The generated Wails App bindings had not yet been refreshed, so hard named imports prevented the frontend from compiling while the separate generated-bindings step was pending.
- **Status:** **Frontend adapter workaround; it does not create the missing generated functions.** If the App module lacks either function at runtime, the adapter fails with an explicit unavailable-in-this-build error.
- **Classification:** Frontend API boundary; generated binding compatibility; response DTO normalization.
- **Pros/cons:** Lets the source compile without hand-editing generated files and keeps field conversion in one place. It defers failure from compile time to runtime if the generated function is not ultimately added.
- **Tests/validation:** Adds three Vitest cases for response normalization, SetMemoryLimit argument conversion and persisted preference retrieval. [skip ci]; no pass claimed.
- **Follow-up:** #263 applies the preference in daemon startup; #267 commits generated memory-limit bindings. U1's separate ImportURLToDriveFS binding is still missing at #270.

## Commit #262 — add the single-URL review modal and route URL import through Upload Activity

- **SHA:** [6421d7a704a29039a2711ea2e3b3975c2a3a834a](https://github.com/silicon-valley-mafia/TDrive/commit/6421d7a704a29039a2711ea2e3b3975c2a3a834a)
- **Message/date:** U1: wire direct URL import into upload activity [skip ci] — Deepesh J, 2026-12-08 12:36:52 UTC.
- **Files:** frontend/src/api/files.ts; new modules/modals/url-import.ts; transfers.ts; AppShell.svelte; FeatureLayer.svelte; UploadMenu.svelte; new UrlImportModal.svelte and url-import-modal-store.ts; +224/−3.
- **Code changes:** Adds a promise-based modal controller with Cancel/Confirm; a single-line HTTP/HTTPS URL textarea with credential rejection and SSRF/private-network guidance; adds an Upload menu action and FeatureLayer modal wiring; and calls ImportURLToDriveFS through the upload API wrapper. It creates one upload Activity and one transfer-bell row, runs acquisition/upload through the existing queue, updates filename/size on success and reuses cancellation/failure handling.
- **Root cause/motivation:** Complete U1's user-facing entry point while preserving the same destination capture and queue ordering as ordinary file uploads.
- **Status:** **Initial single-URL frontend integration.** U2 later replaces the single URL field with a multi-line list and review rows.
- **Classification:** Frontend modal/store; upload menu; transfer queue; Activity/progress integration.
- **Pros/cons:** Reuses the upload scheduler and captures/rechecks the target drive/folder around the modal. The modal validates syntax, protocol and credentials; actual public-IP/redirect validation remains backend-side. A compile dependency is missing at this commit: files.ts imports ImportURLToDriveFS from the generated App module, but app.ts at this SHA contains no such export. #267 generates only the memory-limit API, not ImportURLToDriveFS, so the URL binding remains missing at #270. Download byte progress is not shown yet; #268 adds it.
- **Tests/validation:** No dedicated U1 modal/queue DOM test added here. Exact-SHA check-runs query returned zero.
- **Follow-up:** #266 improves error secrecy; #268 adds progress; #269 extends to up to 20 URLs. Ensure the Wails bindings include ImportURLToDriveFS before claiming the frontend path builds.

## Commit #263 — apply the saved Go memory limit in daemon startup

- **SHA:** [dbb36da54790ebf77466b444afcb2a91ec4bd49b](https://github.com/silicon-valley-mafia/TDrive/commit/dbb36da54790ebf77466b444afcb2a91ec4bd49b)
- **Message/date:** fix: apply the memory limit in daemon startup [skip ci] — Deepesh J, 2026-12-08 12:37:08 UTC.
- **Files:** backend/daemon/server.go; +10/−3.
- **Code changes:** After processlock acquisition and application-log initialization, resolves datadir.Dir(), constructs the shared memory-limit preference path and calls memorylimit.ApplyFromFile before creating the core engine. Logs the effective limit reason or a warning if the preference cannot be applied. Adds filepath.Join.
- **Root cause/motivation:** #258 applied the Go soft limit only in the GUI; the reviewer required whichever mutually exclusive backend owns the per-user process lock to enforce the setting.
- **Status:** **Daemon startup application added.** #270 later factors the logic into a named helper and adds a daemon-level unit test.
- **Classification:** Runtime memory policy; daemon startup; processlock ownership.
- **Pros/cons:** Applies the same saved preference before core engine allocations. It depends on datadir.Dir resolving the same persistent data root as the GUI and does not implement Phase R2 aggregate allocation reservations.
- **Tests/validation:** No tests in this commit; #270 adds TestApplyMemoryLimitPreferenceUsesSharedPersistedAutoSetting. [skip ci]; no workflow pass claimed.
- **Follow-up:** #264 hardens parser/overflow tests; #267 supplies generated bindings; #270 adds daemon helper coverage and fixes preference test paths.

## Commit #264 — harden memory preference parsing and extreme-RAM calculations

- **SHA:** [b0e8ea10c91f64752c57ce7953f75abe3647295b](https://github.com/silicon-valley-mafia/TDrive/commit/b0e8ea10c91f64752c57ce7953f75abe3647295b)
- **Message/date:** test: harden memory preference parsing and RAM limits [skip ci] — Deepesh J, 2026-12-08 12:38:31 UTC.
- **Files:** backend/memorylimit/limit.go and limit_test.go; internal/app/memory_limit.go and tests; +82/−15.
- **Code changes:** Adds tests that ReadPreference defaults to Auto when the file is absent and rejects empty content, null, arrays, a second JSON value, malformed trailing bytes and a directory at the preference path. Adds a Custom 256 MiB round-trip and an overflow test with physical RAM at max uint64, expecting the desktop Max and Auto values to saturate at the absolute cap. Also cleans struct/constant formatting and import groups.
- **Root cause/motivation:** Verify malformed input rejection and arithmetic saturation rather than relying on nominal hardware sizes and the first JSON decode alone.
- **Status:** **Parser/calculator regression coverage and formatting.** No user-facing behavior change intended.
- **Classification:** Settings input validation; overflow safety; unit tests.
- **Pros/cons:** Covers malformed trailing data and extreme RAM arithmetic. The tests do not independently prove race-free preference replacement or concurrent SetMemoryLimit behavior.
- **Tests/validation:** Adds three named memorylimit tests and strengthens existing tests; [skip ci], no workflow pass claimed.
- **Follow-up:** #265 prevents selecting presets larger than device Max.

## Commit #265 — disable memory presets that exceed the device Max

- **SHA:** [6e4210c0625ba94a55d5faa0fc2225cc95492cd5](https://github.com/silicon-valley-mafia/TDrive/commit/6e4210c0625ba94a55d5faa0fc2225cc95492cd5)
- **Message/date:** fix: disable memory presets above the device limit — Deepesh J, 2026-12-08 12:40:39 UTC.
- **Files:** SettingsWindow.svelte and settings-window.dom.test.ts; +63/−5.
- **Code changes:** Adds a derived memoryPresetEnabled object based on platform-specific Low/Balanced/High target sizes and the calculator's MaxMiB. Disables any preset whose target exceeds Max, while retaining Auto and enabling Custom only when the server reports a valid Custom floor. Adds DOM tests for a low-RAM desktop (1 GiB physical RAM, Max 153 MiB, all fixed presets disabled) and an 8-GiB mobile profile (Max 512 MiB, all three mobile presets allowed).
- **Root cause/motivation:** A preference selector should not offer options that the backend calculator will reject for the current device.
- **Status:** **Settings validation fix.**
- **Classification:** UI constraint; device-specific preset availability; DOM tests.
- **Pros/cons:** Aligns UI availability with the server Max. Preset constants now exist in both frontend and backend; a future size change must update both or expose available profiles from the backend.
- **Tests/validation:** Adds two DOM tests; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #266 removes raw URL error details and corrects the byte-cap test.

## Commit #266 — suppress raw HTTP error details and correct the URL byte-cap test

- **SHA:** [2089a8da8d988f8430fda9081936fea8ab548bd3](https://github.com/silicon-valley-mafia/TDrive/commit/2089a8da8d988f8430fda9081936fea8ab548bd3)
- **Message/date:** U1: redact URL failure details and tighten acquisition tests [skip ci] — Deepesh J, 2026-12-08 12:42:17 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and tests; frontend/src/modules/transfers.ts; internal/app/app.go; +19/−9.
- **Code changes:** Removes wrapped net/http Do errors and body-read errors from public error strings, replacing them with generic messages that do not echo full URL paths/query values or response error text. Corrects TestURLDownloaderMaxBytesDefaultsToTelegramUploadCap to assert URLDownloadMaxBytes rather than the larger generic Telegram file cap. Fixes the URL display-name control-character regex escape and reorders App imports. The source AGENT-LOG records that an earlier privacy/progress note was written before the corresponding blob changes existed.
- **Root cause/motivation:** Standard-library transport errors can include requested URLs, including signed query strings. Returning or logging them verbatim risks exposing credentials/tokens in Activity/console output; the U1 cap test also expected the wrong ceiling.
- **Status:** **Partial privacy hardening and test correction.** The App's NotSentFailures values still contain raw URLs in several branches at this commit; #268 replaces those with URL basenames and adds progress.
- **Classification:** Error redaction; URL acquisition test correctness; source log correction.
- **Pros/cons:** Removes transport/body details that could leak signed query values and corrects the max-byte assertion. Does not yet sanitize every failure's Name or add a regression proving signed URLs are absent from the final UploadResult.
- **Tests/validation:** Updates the max-byte test; no new signed-query redaction test. [skip ci]; no passing CI claimed.
- **Follow-up:** #267 applies generated memory bindings; #268 completes basename-only failure names and download progress.

## Commit #267 — apply generated Wails bindings for the memory-limit API

- **SHA:** [3a1f4697c39daa8cf3cea7dab1eb0a13f58afa20](https://github.com/silicon-valley-mafia/TDrive/commit/3a1f4697c39daa8cf3cea7dab1eb0a13f58afa20)
- **Message/date:** R1: apply generated bindings from CI run 48062138466 [skip ci] — Deepesh J, 2026-12-08 12:45:58 UTC.
- **Files:** frontend/bindings/TDrive/backend/memorylimit/index.ts and models.ts; frontend/bindings/TDrive/internal/app/app.ts; +62.
- **Code changes:** Copies generated Mode, Preference and Effective models into the Wails backend/memorylimit package bindings and adds generated GetMemoryLimit/SetMemoryLimit App functions with call IDs 638071014 and 2475059586. The App binding imports the memorylimit model module and adds generated comments matching the Go methods.
- **Root cause/motivation:** #261 uses dynamic binding lookup while waiting for official generated output. This commit adds the CI-generated memory functions to source for typed frontend calls.
- **Status:** **Memory API binding sync only.** It does not generate the separate ImportURLToDriveFS method introduced by #257 and referenced by #262.
- **Classification:** Wails generated code; API DTO synchronization.
- **Pros/cons:** Removes the memory-limit-specific generated binding gap and preserves the generator's model/call-ID output. It is a dedicated generated-only diff, but the URL import method remains absent from app.ts at #267 and #270, so the named frontend import remains unresolved.
- **Tests/validation:** Commit message attributes the generated output to CI run 48062138466. The exact-SHA check-runs query for this bindings-only commit itself returned zero; this does not independently prove that run 48062138466 was green or that the diff covers all App methods.
- **Follow-up:** Add/commit generated ImportURLToDriveFS binding separately, or keep frontend access dynamic until the official method is generated. #268 adds URL progress and sanitized failure names.

## Commit #268 — redact URL failure names and report download-byte progress

- **SHA:** [78374650f38c3dbd39d2627847036fc8792a044e](https://github.com/silicon-valley-mafia/TDrive/commit/78374650f38c3dbd39d2627847036fc8792a044e)
- **Message/date:** U1: redact URL errors and report download progress [skip ci] — Deepesh J, 2026-12-08 12:46:42 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/api/runtime.ts; frontend/src/modules/transfers.ts; internal/app/app.go; +37/−7.
- **Code changes:** Adds urlFailureName to convert a submitted URL to a bounded sanitized basename/hostname, stripping path separators and controls; all ImportURLToDriveFS NotSentFailures branches now use that name rather than raw URL. App passes a progress callback to URLDownloader and emits url_import_progress with received/total bytes. Frontend registers the event for the active URL upload, bounds percentage to 0–99 during acquisition, updates Activity as Downloading and unsubscribes in finally. Replaces console.error of the thrown URL error with a user-facing notification after error humanization. Also corrects the URL display-name regex escape.
- **Root cause/motivation:** Prevent signed query strings or detailed transport errors from leaking through upload failure records and provide visible progress during a long direct download.
- **Status:** **U1 privacy/progress follow-up.** The source AGENT-LOG states #266 did not yet contain the previously drafted basename/progress changes; they are committed here.
- **Classification:** Error redaction; download progress event; transfer Activity integration.
- **Pros/cons:** Keeps full URLs out of failure names, makes progress visible and clears the listener after each transfer. Backend errors are intentionally generic; progress is byte-count only and reports zero percentage when Content-Length is unknown.
- **Tests/validation:** No dedicated progress listener lifecycle test and no signed-URL failure-record regression added. Source log says U1 remains unverified pending tests/build/bug hunt; [skip ci], no exact workflow pass claimed.
- **Follow-up:** #269 adds a bounded 20-item parser/review/queue; ensure batch aggregation preserves per-item outcomes and cancellation.

## Commit #269 — add bounded multi-URL review and sequential queued uploads

- **SHA:** [28852bd65fd4ebc1c3dfe0ec05fca351708649b7](https://github.com/silicon-valley-mafia/TDrive/commit/28852bd65fd4ebc1c3dfe0ec05fca351708649b7)
- **Message/date:** U2: add multi-URL review and queued uploads [skip ci] — Deepesh J, 2026-12-08 12:54:09 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/modals/url-import.ts; transfers.ts; new url-import-model.ts and tests; UrlImportModal.svelte; +244/−67.
- **Code changes:** Adds MAX_URL_IMPORT_ITEMS=20; a URL-list parser that accepts one URL per line, validates HTTP/HTTPS/no credentials, removes fragments for normalized deduplication, tracks invalid lines/duplicate count/limit overflow, and creates item IDs/display names. Changes the modal to a multi-line field, shows invalid/duplicate/too-many messages, renders review rows, supports remove and queues accepted URLs. Reworks uploadURLBatch to process URLs sequentially through the existing uploader, emits per-item progress, tracks done/failed/canceled rows and marks remaining rows canceled after user cancellation.
- **Root cause/motivation:** Extend U1 from one URL to a bounded multi-URL review, deduplicate list entries and use one queue activity rather than unbounded concurrent transfers.
- **Status:** **Multi-URL model/modal/queue implementation; exact commit has frontend compile and UI-copy defects.** transfers.ts contains two exported importURLForCurrentFolder implementations: the new multi-item function and the old single-item function left beneath it. This duplicate implementation declaration is a frontend compile blocker. The failure-summary message calls desktopText with a normal quoted string containing interpolation placeholders, so the placeholders are not evaluated and would appear literally/be treated as an unmatched translation key. UrlImportModal also imports MAX_URL_IMPORT_ITEMS but does not use it. removeItem reconstructs the textarea from parsed valid entries only, dropping invalid and over-limit raw lines when a user removes one visible row.
- **Classification:** Multi-URL parser; deduplication; review UI; sequential transfer scheduler; cancellation/progress aggregation.
- **Pros/cons:** Bounded at 20 and sequential so acquisition does not multiply staging concurrency. Per-row results and cancellation are carried in one Activity. The duplicate function declaration is a hard build defect; the failure summary is a visible UX defect. The parser keeps first 20 unique valid URLs if over limit; removing a visible row can discard hidden excess lines because the textarea is rebuilt from only parsed items. Invalid lines are skipped rather than individually displayed.
- **Tests/validation:** Adds five model tests for valid line parsing, protocol/credentials, fragment dedupe, 20-item cap and basename privacy. No tests for orchestration, cancellation during item N, per-row progress, partial failures or Activity state. [skip ci]; no exact CI pass claimed.
- **Follow-up:** #270 fixes memory preference test paths/startup coverage but does not touch the duplicate transfer function, literal failure-summary message or missing generated ImportURLToDriveFS binding. Later changes must correct those before U2 is build/test-complete.

## Commit #270 — correct memory preference test paths and add daemon startup coverage

- **SHA:** [bf8100b4090b8ddc9c09f9e24bb6cdf0d606e56d](https://github.com/silicon-valley-mafia/TDrive/commit/bf8100b4090b8ddc9c09f9e24bb6cdf0d606e56d)
- **Message/date:** fix: correct memory preference paths and startup coverage [skip ci] — Deepesh J, 2026-12-08 12:54:46 UTC.
- **Files:** backend/daemon/memory_limit_test.go; backend/daemon/server.go; internal/app/memory_limit_test.go; 24 desktop locale catalogs; SettingsWindow and DOM tests; +135/−29.
- **Code changes:** Extracts applyMemoryLimitPreference(dataDir) in daemon/server.go and uses it in Run after processlock acquisition; adds TestApplyMemoryLimitPreferenceUsesSharedPersistedAutoSetting verifying a positive Auto target is applied through debug.SetMemoryLimit. Fixes App memory preference tests to read/write beneath datadir.Dir() (the actual TDrive child) rather than the parent directory passed to datadir.Set; adds a GUI startup test for a saved Custom 256 MiB setting. Adds the explanatory Storage copy, "This setting applies now. The background service uses it after restart," to all 24 desktop catalogs and tests that wording.
- **Root cause/motivation:** Earlier memory preference tests wrote files at the override parent, while production resolves persistent data beneath a TDrive subdirectory; daemon startup also needed a named, independently testable helper.
- **Status:** **Memory preference path and daemon startup coverage correction.** Daemon now applies the same saved preference under the exclusive processlock model. No URL import code changes.
- **Classification:** Daemon runtime integration; test-path correctness; startup regression; localization copy.
- **Pros/cons:** Tests the actual persistence path and confirms the daemon process applies the saved Go soft-limit target. The UI copy distinguishes active GUI from daemon next-start behavior. Locale additions are English fallback in the inspected diff, not localized translations. The Go soft limit remains only a runtime GC target; it does not enforce Phase R2 aggregate allocation reservations or cover native WebView/mpv decoder memory.
- **Tests/validation:** Adds a daemon unit test and GUI startup test; updates preference-path tests and a Settings DOM test. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Continue U2/E2E/localization and generated API integration. At #270, the duplicate strings import introduced in #259 remains in datadir.go; app.ts still lacks ImportURLToDriveFS; transfers.ts still has duplicate importURLForCurrentFolder definitions and the literal failure-summary message. These remain unresolved at this point in the history.


## Commit #271 — remove the obsolete single-URL importer after U2

- **SHA:** [19e9cb7232d65e80be59db0f59ccbb8c25c903eb](https://github.com/silicon-valley-mafia/TDrive/commit/19e9cb7232d65e80be59db0f59ccbb8c25c903eb)
- **Message/date:** U2: remove the obsolete single-URL importer [skip ci] — Deepesh J, 2026-12-08 12:57:12 UTC.
- **Files:** frontend/src/modules/transfers.ts and .review/AGENT-LOG.md; 7 additions and 33 deletions.
- **Code changes:** Deletes the earlier single-URL importURLForCurrentFolder implementation and the now-unused safeURLDisplayName helper, leaving the multi-item importer from #269 as the only export. The appended log states that the duplicate implementation collided with the new declaration and retained stale modal/controller/upload signatures.
- **Root cause/motivation:** #269 changed the modal result and uploadURLBatch contract to URLImportItem[], but left the old single-URL implementation below the new function.
- **Status:** **Fixes the duplicate exported function compile blocker introduced in #269.**
- **Classification:** Frontend compile correction; stale path removal; review log.
- **Pros/cons:** Leaves one entry point and removes dead name handling. It does not fix the literal failure-summary interpolation or the unused MAX_URL_IMPORT_ITEMS import; those remain at this revision unless later addressed.
- **Tests/validation:** No new tests; parser coverage is from #269. The source log says no local frontend test/typecheck was run and CI is still pending. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #272–#273 record Phase R CI outcomes; #275 is the next U1 code-triggered CI batch.

## Commit #272 — record R1 CI failures and corrected startup-test coverage

- **SHA:** [5f556cd5599cfe507516e3caed99f84d6384dea5](https://github.com/silicon-valley-mafia/TDrive/commit/5f556cd5599cfe507516e3caed99f84d6384dea5)
- **Message/date:** docs: record R1 CI results and corrected startup coverage [skip ci] — Deepesh J, 2026-12-08 12:57:57 UTC.
- **Files:** .review/AGENT-LOG.md; 73 additions.
- **Code changes:** Adds a detailed record of commits #258–#270 and R1 run outcomes. It states run 48062138466 was triggered by #265 and the Generated bindings job printed the GetMemoryLimit/SetMemoryLimit diff; the tests/frontend, race and Windows Wails jobs failed on three internal/app fixture failures, while static/vulnerability, Android, Linux Wails and browser contracts passed. iOS, Darwin and WebKit were cancelled/not run; Windows Store was skipped. It explains that the three tests wrote/read memory-limit.json under datadir.Set's raw parent, whereas production resolves datadir.Dir() beneath the TDrive child. The test paths are corrected in #270, and GUI/daemon startup application tests are added there.
- **Root cause/motivation:** Preserve exact-head test evidence and distinguish a production path issue from test fixtures that targeted the wrong data-directory level.
- **Status:** **Review/evidence log only.** It records the post-#270 corrections but explicitly says those corrections have not yet been validated by CI.
- **Classification:** CI evidence; test-fixture diagnosis; R1 handover.
- **Pros/cons:** Provides actionable failure cause and distinguishes passed, failed, cancelled and skipped jobs. The run result is historical and applies to its tested head, not the corrected #270 tree.
- **Tests/validation:** Review-only [skip ci]; no new product tests. Job states are attributed to AGENT-LOG, not an independent rerun in this audit.
- **Follow-up:** #273 is the reviewer assessment of the same run; #274 turns to U1 and states the direct URL code batch has not yet been run through CI.

## Commit #273 — reviewer records the red R1 run and blocks Phase A acceptance

- **SHA:** [d0108fae8da6dc267d56f4ff69f886c767d678e6](https://github.com/silicon-valley-mafia/TDrive/commit/d0108fae8da6dc267d56f4ff69f886c767d678e6)
- **Message/date:** review: CI run 48062138466 on 6e4210c0 — Deepesh J, 2026-12-08 12:58:26 UTC.
- **Files:** .review/REVIEW.md; 19 additions.
- **Code changes:** Reviewer records run 48062138466 on head 6e4210c0 as red. Generated bindings failed with the expected GetMemoryLimit/SetMemoryLimit diff; tests/frontend and Windows Wails failed in internal/app; targeted race also failed there. Static analysis, Android, Linux Wails and browser contracts passed; iOS, Darwin and WebKit were cancelled after failures. Reviewer labels the three internal/app failures blocking (not flaky), asks for exact failing test logs, and prohibits new feature work until the app tests are repaired and the generated binding diff is committed separately.
- **Root cause/motivation:** Do not treat partial green jobs or a generated diff as proof that the memory implementation is sound when multiple platforms fail the app package.
- **Status:** **Reviewer finding; R1 remains unverified at this head.**
- **Classification:** CI disposition; blocking app tests; generated binding gate; scope stop.
- **Pros/cons:** Correctly treats a red multi-platform app test as blocking. The reviewer notes its tools could not yet extract the exact failing test names, so the diagnosis is initially bounded to the common app package.
- **Tests/validation:** Reviewer attributes the job states to run 48062138466; no tests changed.
- **Follow-up:** #274 notes U1's code also had no CI run at that point; #276 preserves the required next-session workflow; later run 48065363282 exercises U1 and reports its own separate failures.

## Commit #274 — reviewer notes that the initial U1 code batch has not run CI

- **SHA:** [bb50423a6ddd1e00668e127830149cb272fd5197](https://github.com/silicon-valley-mafia/TDrive/commit/bb50423a6ddd1e00668e127830149cb272fd5197)
- **Message/date:** review: U1 commits have not run CI yet — Deepesh J, 2026-12-08 12:58:41 UTC.
- **Files:** .review/REVIEW.md; 10 additions.
- **Code changes:** Lists U1 code commits #257–#262 and observes that each carries [skip ci]. Orders the next push to omit [skip ci], trigger CI, and allow the Generated bindings job to print the ImportURLToDriveFS binding diff. Reiterates that the binding output must be copied byte-for-byte in a separate generated-only commit naming the CI job ID; then fix and rerun under the owner's CI budget before expanding to U2.
- **Root cause/motivation:** The direct URL feature had been implemented through multiple code commits without executing the required build/test matrix.
- **Status:** **Reviewer process warning only.** No product code changed.
- **Classification:** CI budget; missing verification; generated Wails bindings.
- **Pros/cons:** Prevents the implementation agent from mistaking source inspection for compilation. The directive expects the generated method to be surfaced by CI, but the first frontend build may itself fail before Wails generation unless the missing symbol is resolved dynamically; #279 addresses that bootstrap.
- **Tests/validation:** Review-only; no app tests or workflow trigger.
- **Follow-up:** #275 is the U1 code commit that launches run 48065363282; #278 documents its failures; #279 prepares the next code fix/binding bootstrap.

## Commit #275 — harden URL downloading, sniff HTML responses and expand staging/redirect tests

- **SHA:** [89e2ae542cb9d7449a26a1ce4ce01bc766d7e54f](https://github.com/silicon-valley-mafia/TDrive/commit/89e2ae542cb9d7449a26a1ce4ce01bc766d7e54f)
- **Message/date:** U1: harden direct URL acquisition and staging tests — Deepesh J, 2026-12-08 12:59:42 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and tests; internal/app/app.go and url_import_test.go; +413/−94.
- **Code changes:** Introduces a URLIPResolver interface for deterministic timeout/public-address tests. Maps redirect overflow to ErrURLDownloadTooManyRedirects, centralizes cross-authority stripping of Authorization/Cookie/Proxy-Authorization/Referer, bounds DNS lookup by ConnectTimeout and maps resolver/dial deadline to ErrURLDownloadTimeout. Reads a 512-byte response prefix under the idle timeout before creating staging; rejects empty responses and HTML/XHTML landing pages by MIME type or detected body signature unless the suggested filename is explicitly .html/.htm; then streams the prefix plus remaining body under the existing byte cap. Tightens Windows reserved-name stem sanitation by trimming trailing dots/spaces before reserved-device comparison. App URL failure names are normalized through filepath.Base and UTF-8-safe 160-byte truncation; progress events are throttled to at most one per 200 ms except final completion. If the staged-source ownership check errors, it now logs a warning and leaves the workspace rather than blindly deleting a possible resumable source.
- **Root cause/motivation:** Close gaps found during the first U1 review/test run: test endpoints without filename paths failed before reaching intended size/timeout assertions; HTML viewer/error pages could be accepted as files; DNS lookups were not bounded by the connect timeout; Referer was not stripped on cross-authority redirects; and failure names needed Unicode-safe bounds.
- **Status:** **Significant U1 hardening and regression tests added.** The exact commit triggered reviewer/owner workflow run 48065363282 according to the source AGENT-LOG, but that run was red (see #278).
- **Classification:** SSRF/network policy; redirect privacy; HTML response sniffing; staging permissions and cleanup; progress throttling; Windows filename sanitation.
- **Pros/cons:** Rejects common HTML viewer/landing responses before staging, bounds DNS resolution, strips Referer along with other credentials across authorities, and tests the 0700/0600 workspace. Keeping staged data when ownership cannot be checked is fail-safe against deleting a retained source, but it may leave orphaned data. The HTML exception allows a deliberately named .html/.htm download. The resolver interface and local test dial seam are necessary to test public-IP policy without permitting production loopback destinations.
- **Tests/validation:** Adds tests for capped redirects, cross-authority credential stripping, HTML landing page rejection, streamed/header byte cap with cleanup, DNS timeout and Windows permission-bit skips; corrects timeout/size test URLs to carry filenames. Run 48065363282 did not pass: Generated bindings, frontend build/contracts, Android, race/static and Linux/macOS/Windows Wails jobs failed, with the missing ImportURLToDriveFS export and test fixture issues described in #278. iOS was still queued at the timestamp; Windows Store skipped.
- **Follow-up:** #279 changes the frontend binding bootstrap and repairs several test assumptions; #280 reiterates that a generated-only binding diff and CI validation remain required.

## Commit #276 — preserve a mandatory next-session workflow handover

- **SHA:** [716001239deac30002fc9ed7f3c8b043f4174083](https://github.com/silicon-valley-mafia/TDrive/commit/716001239deac30002fc9ed7f3c8b043f4174083)
- **Message/date:** docs: preserve next-session TDrive workflow instructions [skip ci] — Deepesh J, 2026-12-08 13:04:54 UTC.
- **Files:** .review/AGENT-LOG.md; 34 additions.
- **Code changes:** Adds durable instructions to re-read current DIRECTIVE/REVIEW/AGENT-LOG and repository AGENTS/CONTRIBUTING/TESTING before work; owner alone merges; reviewer communication only through Markdown commits; use live branch SHA and compare-and-swap; CI budget one run per four code commits; never hand-edit Wails bindings; 10-minute heartbeat; every code item requires source verification, regression tests and bug hunt. Records R1 run 48065158223 as Generated bindings/static/Android passed, Windows Wails failed in an unrelated mountfs cancellation timing test, and other jobs were in progress at the handover. Defines remaining Phase B translation, R2 memory reservation work and R3 stress tests/native-memory caveat.
- **Root cause/motivation:** Preserve work conventions and project-specific handoff details across sessions as explicitly requested by the owner.
- **Status:** **Process/handover documentation only.** No product code.
- **Classification:** Session continuity; review protocol; CI budget; remaining resource-governance scope.
- **Pros/cons:** Makes process constraints explicit and preserves exact next-session handover. The note says “Work on PR #2 only” while this history is the PR #4 integration branch and the AGENT-LOG itself refers to PR #3 URL import; that stale task label should not override the live repository/PR directive. Its CI status is a timestamped snapshot, not a final result for later heads.
- **Tests/validation:** Review-only [skip ci]; no app changes. All workflow outcomes are attributed to the source log.
- **Follow-up:** #277 fixes the Storage E2E mock for new memory API calls; #278 records the U1 run; #279 prepares a bootstrap/build correction.

## Commit #277 — mock the new memory API in the Storage Settings E2E

- **SHA:** [49bfefbc31695d7929c3db041d65061f9766494d](https://github.com/silicon-valley-mafia/TDrive/commit/49bfefbc31695d7929c3db041d65061f9766494d)
- **Message/date:** test: mock memory limit in storage e2e [skip ci] — Deepesh J, 2026-12-08 13:08:06 UTC.
- **Files:** frontend/e2e/settings.spec.ts; 12 additions.
- **Code changes:** Adds GetMemoryLimit to the Wails boot mock with Auto preference, 8 GiB physical RAM, 819 MiB effective and 1,228 MiB Max, then asserts the memory profile selector appears in Settings → Storage and that GetMemoryLimit is called exactly once.
- **Root cause/motivation:** The Storage Settings E2E began mounting the memory-limit controls but the Wails mock did not implement their new backend call.
- **Status:** **E2E mock/test coverage correction.**
- **Classification:** Playwright test harness; Settings runtime API mock.
- **Pros/cons:** Allows the E2E to exercise the memory selector rather than fail from an unconfigured Wails method. It is only a mock and does not prove production generated bindings or runtime memory application. The commit has [skip ci], so this new test is not validated by itself.
- **Tests/validation:** Adds visibility and call-count assertions; exact-SHA check-runs query returned zero.
- **Follow-up:** #278 records the red U1 run; #280 says this commit still needs to be included in a CI-triggering push.

## Commit #278 — record the red U1 workflow and its blocking failure matrix

- **SHA:** [bb639d0f6f6a25c361e53f1977aecbe1dbc88288](https://github.com/silicon-valley-mafia/TDrive/commit/bb639d0f6f6a25c361e53f1977aecbe1dbc88288)
- **Message/date:** U1: record CI run 48065363282 results [skip ci] — Deepesh J, 2026-12-08 13:14:11 UTC.
- **Files:** .review/AGENT-LOG.md; 27 additions.
- **Code changes:** Records run 48065363282 on #275 with outcomes: Generated bindings failed during frontend build because ImportURLToDriveFS was missing from committed app.ts; browser frontend contracts, Android, WebKit, targeted race and static/vulnerability jobs failed on that build error; Linux/Darwin/Windows Wails builds failed Go tests because streamed-size and timeout test URLs lacked filename paths; Windows also failed private file-mode expectations (reported mode 777 versus expected 0700). Tests/frontend failed typecheck due missing generated URL export and two boolean|null values where boolean was required at transfers.ts lines 738 and 741. iOS was queued/not started at the captured time; Windows Store skipped. The Wails generator step was skipped because the frontend build failed earlier, so no URL binding diff was produced.
- **Root cause/motivation:** Preserve the exact failed test matrix and explain why the first U1 integration batch did not reach a reliable Go/Frontend validation stage.
- **Status:** **CI evidence log only.** Run 48065363282 is red; it does not validate any later fixes.
- **Classification:** CI diagnostics; generated binding bootstrap; test fixture portability; TypeScript nullability.
- **Pros/cons:** Makes common failures and job-level states explicit, distinguishes queued iOS from completed jobs, and records that generated bindings were never emitted. It depends on the recorded timestamp and should not be generalized to a later head.
- **Tests/validation:** Review log only [skip ci]; no product changes. The run summary is from AGENT-LOG, not an independently re-run test in this audit.
- **Follow-up:** #279 addresses missing-export build bootstrap, boolean|null preferences, Windows mode assertion and URL test path assumptions; #280 insists on running CI again after generated bindings are supplied.

## Commit #279 — bootstrap the missing Wails URL method and fix URL downloader test portability

- **SHA:** [fc3262738479ca33ef821ae3cba5ee38f55c34bd](https://github.com/silicon-valley-mafia/TDrive/commit/fc3262738479ca33ef821ae3cba5ee38f55c34bd)
- **Message/date:** U1: fix URL downloader tests and binding bootstrap — Deepesh J, 2026-12-08 13:16:03 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and tests; frontend/src/api/files.ts; frontend/src/modules/transfers.ts; +53/−8.
- **Code changes:** Replaces the static named ImportURLToDriveFS binding import with a namespace import and Reflect.get lookup so the first embedded frontend build can complete before the Wails generator adds the method; the helper uses a typed URLImportBinding signature. Defaults optional personal-drive encryption preference with false when it is null, fixing two boolean|null type errors. Makes 0700/0600 permission assertions conditional on non-Windows, adds /large.bin and /slow.bin to test URLs so the byte-cap/timeout test reaches body handling after filename validation, bounds DNS resolution with ConnectTimeout and maps context deadline errors to ErrURLDownloadTimeout, and adds TestURLDownloaderTimeoutsDNSResolution.
- **Root cause/motivation:** Address the failures in run 48065363282: missing generated export prevented the Wails generator stage, optional encryption store could be null, and test URLs without names returned before the intended size/timeout code.
- **Status:** **Build/test bootstrap and test corrections.** The generated URL App method is still not committed; Reflect.get only lets the initial frontend bundle proceed. The generator must still create and a following commit must include ImportURLToDriveFS.
- **Classification:** Generated binding bootstrap; TypeScript nullability; DNS timeout behavior; test portability.
- **Pros/cons:** Allows the pipeline to reach Wails binding generation and fixes test setup/Windows permission assumptions. The runtime binding lookup still resolves to undefined if a user reaches ImportURLToDriveFS before the official generated method is present. The change deliberately postpones failure from build time until generator/runtime unless that generated diff is added.
- **Tests/validation:** Adds one DNS timeout test and updates size/timeout and mode assertions; no exact check-runs result returned for #279. The next CI run must verify that frontend build now reaches generator, and that Go tests pass on Windows/Linux/Darwin.
- **Follow-up:** #280 requests a no-skip CI trigger with the byte-for-byte generated binding diff; continue to check the remaining datadir duplicate strings import from #259, which is outside these #279 paths.

## Commit #280 — reviewer requires CI for the Storage E2E mock and the generated binding diff

- **SHA:** [6f4991d2376e8630afbe88bb59a2067670db300a](https://github.com/silicon-valley-mafia/TDrive/commit/6f4991d2376e8630afbe88bb59a2067670db300a)
- **Message/date:** review: 49bfefbc needs a CI run — Deepesh J, 2026-12-08 13:19:59 UTC.
- **Files:** .review/REVIEW.md; 4 additions.
- **Code changes:** Reviewer notes that #277 changes a Go/Wails Storage E2E mock but carries [skip ci], so its new test is not verified. Directs the next push to include the generated binding diff byte-for-byte from job 147462679673 and omit [skip ci], allowing CI to test both the mock and generated binding in the same run. Continues to require exact job/run evidence in the review log.
- **Root cause/motivation:** Avoid declaring the Storage E2E or generated API complete without a test run on a head that contains both the mock and generated binding files.
- **Status:** **Reviewer instruction only.** No product code/test change.
- **Classification:** CI process; generated binding gate; evidence requirement.
- **Pros/cons:** Makes the missing validation explicit and preserves the rule against hand-editing generated bindings. It still requires the implementation agent to apply the exact CI-generated diff, rather than guessing call IDs or DTO shapes.
- **Tests/validation:** Review-only; no CI run triggered by this commit.
- **Follow-up:** Next code push must add the binding diff and trigger CI; exact current head result is required before calling the R1/U1 foundation verified.


## Commit #281 — align idle-timeout and cancellation tests with filename validation

- **SHA:** [2f0a3a1fcbef4a4ee837a3563b43e60ff4a44a07](https://github.com/silicon-valley-mafia/TDrive/commit/2f0a3a1fcbef4a4ee837a3563b43e60ff4a44a07)
- **Message/date:** U1: align URL acquisition tests with filename validation — Deepesh J, 2026-12-08 13:23:54 UTC.
- **Files:** backend/services/file/url_download_test.go and .review/AGENT-LOG.md; 18 additions and 2 deletions.
- **Code changes:** Changes the idle-timeout and already-cancelled-context test URLs to include /slow.bin. The downloader requires a safe filename from Content-Disposition or the URL path before reading the body, so a host-only URL returned “file name could not be determined” before reaching the timeout/cancellation behavior the tests intended to exercise. The log also records the exact U1 run-48065363282 failures and notes iOS was still queued at that point.
- **Root cause/motivation:** Test URLs without a path basename were failing at the filename-validation gate, masking the timeout/cancellation branch and producing misleading test failures.
- **Status:** **Test fixture correction and CI diagnosis.** No production download behavior changes.
- **Classification:** Go test fixture; timeout/cancellation path coverage; CI evidence.
- **Pros/cons:** Makes the tests reach the intended body timeout/cancel code. It does not alter production filename validation, and it does not establish that the U1 package passes.
- **Tests/validation:** Changes two test URLs. The source log updates run 48065363282: generated bindings/frontend build failures were due the missing URL export; Go package failures included host-only size/timeout URLs and Windows Unix-mode expectations. These are recorded from AGENT-LOG; no new check run is attached to #281.
- **Follow-up:** #282 supplies the generated ImportURLToDriveFS method; #283 relocates it to the generator-required position; #285 records the next U1 workflow result.

## Commit #282 — add the generated ImportURLToDriveFS Wails export

- **SHA:** [5556ec3fac9c4e6b831104888d045046353ecf0e](https://github.com/silicon-valley-mafia/TDrive/commit/5556ec3fac9c4e6b831104888d045046353ecf0e)
- **Message/date:** U1: apply generated binding from job 147489057599 — Deepesh J, 2026-12-08 13:28:31 UTC.
- **Files:** frontend/bindings/TDrive/internal/app/app.ts and .review/AGENT-LOG.md; 17 additions.
- **Code changes:** Adds generated ImportURLToDriveFS(rawURL, parentID, encrypt, expectedChannelID), returning a cancellable UploadResult promise and bound to method ID 1051156902. The log attributes the one-file diff to Wails Generated bindings job 147489057599 and records that no other generated files changed in that job.
- **Root cause/motivation:** #262 imported the URL method from the generated App module, but the generated app.ts did not yet export it. #279's namespace/Reflect lookup allowed the initial frontend build to reach the Wails generator; this commit applies the emitted method.
- **Status:** **Generated binding added, but its placement is not yet generator-canonical.** #283 moves the same export to the position emitted by the generator.
- **Classification:** Wails generated code; App method export; frontend/backend API contract.
- **Pros/cons:** Closes the missing URL-import export and avoids inventing a call ID or signature manually. At this commit the function is inserted just before UploadToDriveFS, which the subsequent generated-bindings job reports as the wrong order.
- **Tests/validation:** Generated-only App binding plus review-log evidence. The log says frontend build/typecheck passed before the binding-generation stage on #281, but this commit's exact-SHA check-runs query was not recorded as a pass.
- **Follow-up:** #283 relocates the binding immediately after ImportPathsWithRetryForDrive, as required by Wails beta.22; #286–#290 record subsequent generator/test verification.

## Commit #283 — relocate ImportURLToDriveFS to the exact generated binding position

- **SHA:** [18fa4ceacbd743f371693f1409473b43e5e017eb](https://github.com/silicon-valley-mafia/TDrive/commit/18fa4ceacbd743f371693f1409473b43e5e017eb)
- **Message/date:** U1: relocate generated binding from job 147492012090 — Deepesh J, 2026-12-08 13:32:10 UTC.
- **Files:** frontend/bindings/TDrive/internal/app/app.ts and .review/AGENT-LOG.md; 14 additions and 9 deletions.
- **Code changes:** Moves the generated ImportURLToDriveFS function, documentation, signature and method ID 1051156902 from below UnmountDrive/above UploadToDriveFS to immediately after ImportPathsWithRetryForDrive. No runtime behavior changes.
- **Root cause/motivation:** The Generated bindings job for run 48070568217 emitted a placement-only diff, requiring the method to appear directly after ImportPathsWithRetryForDrive.
- **Status:** **Generated binding order correction.** The follow-up run #280 subsequently reports the bindings freshness job passed with no diff.
- **Classification:** Wails generated-code synchronization; ordering correction.
- **Pros/cons:** Makes source app.ts match the pinned generator's deterministic ordering rather than treating a semantically equivalent manual placement as acceptable. The change is confined to the generated file.
- **Tests/validation:** Source AGENT-LOG attributes the position correction to job 147492012090; run 48071231822 on this head reports Generated bindings passed. That run is recorded in #286; exact-SHA check-runs for #283 were not separately recorded.
- **Follow-up:** #285 records the earlier red U1 run; #286 records run 48071231822 and the remaining lint failure; #287 removes the unused import.

## Commit #284 — record U3 browser-drop requirements and native WebView delivery research

- **SHA:** [6febc2ad54ca505c7894790af4412426147595cc](https://github.com/silicon-valley-mafia/TDrive/commit/6febc2ad54ca505c7894790af4412426147595cc)
- **Message/date:** U3: document research delta and platform drop delivery [skip ci] — Deepesh J, 2026-12-08 13:36:04 UTC.
- **Files:** .review/AGENT-LOG.md; 20 additions.
- **Code changes:** Records direct reading of the proposal's security/reliability, verification-matrix and browser intake/drop/clipboard documents. Summarizes U1 coverage (HTTP(S)-only, userinfo rejection, public-IP resolution/pinned dial, redirect revalidation and cross-origin sensitive-header stripping, byte cap, timeouts, filename sanitation, private staging, cancellation, HTML landing-page rejection and use of the existing uploader). States phase-one deferrals: yt-dlp/platform resolution, aria2c, FFmpeg, media variants, HTTP Range resume, validators/206 checks and restart journal. Records missing U3 payloads: DataTransfer.files, clipboardData.items, URL-only webpage drags and data URI. Sets the intended priority: native OS paths; real File bytes; text/uri-list, text/x-moz-url or img/video URL from text/html; bounded data URI decoded in Go; finally visible unsupported feedback for blob-only/no-payload. Proposes 32 MiB cap for data URI payloads.
- **Native delivery findings:** Wails beta.22 WebView2 global drop listeners return early for drags without Files, suggesting non-file DOM drops are not consumed by Wails; WKWebView uses a native overlay that accepts only NSFilenamesPboardType, leaving URL-only webpage drag delivery uncertain; GTK3 WebKitGTK intercepts text/uri-list as a native file drop and may consume HTTP(S) URI lists before DOM sees them.
- **Root cause/motivation:** Preserve the direct research evidence needed for the later browser-file/URL-drop phase and expose native-platform interception risks before implementing U3.
- **Status:** **Research and review documentation only.** No product code or tests changed.
- **Classification:** Requirements traceability; browser/webview behavior research; U3 acceptance contract.
- **Pros/cons:** Provides a platform-specific payload priority and identifies the two unresolved native interception cases. Wails source inspection alone does not prove real-world drag payloads from every browser/site; explicit WebView2, WKWebView and GTK3 manual tests remain required.
- **Tests/validation:** Review-only [skip ci]; no product tests changed. No real OS/browser drag tests are reported as executed.
- **Follow-up:** Later U3 work must preserve native file upload, add bounded File/data-URI staging, process URL-only webpage image/video payloads through the same SSRF-safe backend, and provide unsupported feedback for blob-only cases.

## Commit #285 — record the red U1 workflow 48070568217

- **SHA:** [2314c78cc3c50294609129b5504cd1548194272d](https://github.com/silicon-valley-mafia/TDrive/commit/2314c78cc3c50294609129b5504cd1548194272d)
- **Message/date:** U1: record CI run 48070568217 results [skip ci] — Deepesh J, 2026-12-08 13:40:27 UTC.
- **Files:** .review/AGENT-LOG.md; 20 additions.
- **Code changes:** Adds the exact run-48070568217 job matrix for #282. It records Browser frontend, Linux Wails/AppImage, static/vulnerability, Android, targeted race and Windows Wails as passing; Tests/frontend failed at lint on the unused MAX_URL_IMPORT_ITEMS import; Generated bindings failed with a placement-only diff for ImportURLToDriveFS; WebKit media, Darwin Wails and iOS were queued/not started.
- **Root cause/motivation:** Capture the result of the first workflow after the binding bootstrap, and distinguish product/test failures from generated ordering and not-yet-started platforms.
- **Status:** **Review/evidence log only; this run is not green.** The generated-binding diff is applied in #283 and the lint import is removed in #287.
- **Classification:** CI evidence; generated-binding position; lint diagnostic.
- **Pros/cons:** Reports each job class separately and does not count queued platform jobs as passes. It is a timestamped snapshot, not an outcome for later commits.
- **Tests/validation:** Source AGENT-LOG attributes these results to run 48070568217; no product tests changed. Do not describe this run as all-green.
- **Follow-up:** #286 records the next run after relocation; #287 removes the unused import identified here.

## Commit #286 — record run 48071231822 after generated binding relocation

- **SHA:** [692e540c2c44113ff5b1ccc64bfa9254261b03e0](https://github.com/silicon-valley-mafia/TDrive/commit/692e540c2c44113ff5b1ccc64bfa9254261b03e0)
- **Message/date:** U1: record CI run 48071231822 results [skip ci] — Deepesh J, 2026-12-08 13:43:04 UTC.
- **Files:** .review/AGENT-LOG.md; 20 additions.
- **Code changes:** Records run 48071231822 on #283. Generated bindings freshness passed with no diff; Browser contracts, static/vulnerability, Android, race, Linux Wails and Windows Wails passed. Tests/frontend reached and passed typecheck but failed lint because UrlImportModal.svelte imported MAX_URL_IMPORT_ITEMS without using it. Darwin Wails, iOS and WebKit were still queued/not started.
- **Root cause/motivation:** Verify the exact generator position after #283 and identify the remaining single frontend lint issue before continuing.
- **Status:** **Review/evidence log only; the run is red due to lint.** The generated binding discrepancy is cleared, but frontend coverage/build and main Go test/vet steps were skipped because lint stopped the job.
- **Classification:** CI evidence; lint diagnostic; generated-binding status.
- **Pros/cons:** Confirms the method is now in generator-canonical order and pinpoints a trivial lint failure. It does not establish the full frontend/test suite or the queued macOS/iOS/WebKit jobs.
- **Tests/validation:** Outcomes attributed to the source AGENT-LOG for run 48071231822; no product changes.
- **Follow-up:** #287 removes the unused constant import; #290 records the next workflow after mock fixes.

## Commit #287 — remove the unused URL-item limit import

- **SHA:** [e5d7cf71040bda7abd0c63f6aa289f170552a1a5](https://github.com/silicon-valley-mafia/TDrive/commit/e5d7cf71040bda7abd0c63f6aa289f170552a1a5)
- **Message/date:** U1: remove unused URL limit import [skip ci] — Deepesh J, 2026-12-08 13:45:18 UTC.
- **Files:** frontend/src/ui/modals/UrlImportModal.svelte and .review/AGENT-LOG.md; 7 additions and 1 deletion.
- **Code changes:** Removes MAX_URL_IMPORT_ITEMS from the UrlImportModal import; the UI already renders and gates on parsed.exceededLimit produced by parseURLImportList, so it did not need the constant directly. The log records this as the sole started-job failure from run 48071231822.
- **Root cause/motivation:** Satisfy the unused-import lint failure reported in #286 without changing list cap behavior.
- **Status:** **One-line lint correction.** No functional behavior change.
- **Classification:** Frontend lint; unused import cleanup.
- **Pros/cons:** Removes dead import and leaves the actual 20-item cap owned by the parser. The fix itself was not included in the preceding run, so a later workflow is needed to verify lint and full frontend tests.
- **Tests/validation:** No new test. #286 records the lint finding; no post-fix green run is claimed here.
- **Follow-up:** #288 records the next active workflow; #289 adds missing mock exports discovered by that run.

## Commit #288 — record the Vitest mock-export failure in run 48073624908

- **SHA:** [a7a332642aeccbad9bc8550f55c8679b1eb39ad6](https://github.com/silicon-valley-mafia/TDrive/commit/a7a332642aeccbad9bc8550f55c8679b1eb39ad6)
- **Message/date:** U1: record active CI progress [skip ci] — Deepesh J, 2026-12-08 13:56:58 UTC.
- **Files:** .review/AGENT-LOG.md; 6 additions.
- **Code changes:** Records the progress snapshot for run 48073624908: Generated bindings, Browser contracts, race, static/vulnerability, Android and Windows Wails/installer passed; Linux Wails had built and was still in AppImage smoke testing; Darwin Wails, iOS and WebKit were queued. Tests/frontend had passed typecheck and lint but failed Vitest coverage because eight test mock factories did not expose the new ImportURLToDriveFS App binding. The log states 2,297 tests passed and 48 failed before assertions due to Vitest's strict mock-export check.
- **Root cause/motivation:** Identify that the production binding has been added but older test module mocks still mirror the old generated App export set.
- **Status:** **CI progress/evidence log only; Vitest job still fails.** It is not a product implementation change.
- **Classification:** Vitest mock contract; CI status accounting.
- **Pros/cons:** Separates the new test harness issue from URL importer runtime behavior. The 13:56 entry is a snapshot; later status can differ as queued jobs complete.
- **Tests/validation:** Job outcomes are attributed to AGENT-LOG for run 48073624908. No code/tests changed by this log commit.
- **Follow-up:** #289 adds ImportURLToDriveFS no-op stubs to the eight affected mocks; #290 records the next full test run.

## Commit #289 — add ImportURLToDriveFS to eight Vitest Wails mock factories

- **SHA:** [e74c613fe13cca1ea650956ca5a8b2d1df2073fd](https://github.com/silicon-valley-mafia/TDrive/commit/e74c613fe13cca1ea650956ca5a8b2d1df2073fd)
- **Message/date:** U1: add URL import export to Vitest binding mocks — Deepesh J, 2026-12-08 13:59:40 UTC.
- **Files:** Eight frontend test files; 18 additions and 1 deletion.
- **Code changes:** Adds a no-op ImportURLToDriveFS: vi.fn() export to the mocked App binding in api.media.test.ts, transfers.android-folder.dom.test.ts, transfers.dom.test.ts, modals/delete.dom.test.ts, main.dom.test.ts, transfers.download-destination.dom.test.ts, transfers.download.dom.test.ts and updates.dom.test.ts. No production module implementation changes.
- **Root cause/motivation:** Vitest mock factories are explicit module surfaces; once transfers.ts imports the generated ImportURLToDriveFS symbol, any test that imports that module with a partial App mock must include the export or Vitest fails before running the test body.
- **Status:** **Test-harness compatibility fix.** Adds only no-op bindings; none of these eight test paths is intended to invoke URL import.
- **Classification:** Vitest mock completeness; generated App API compatibility.
- **Pros/cons:** Removes the strict missing-export failure without changing logic under test in those suites. A no-op stub is valid only while those tests do not exercise URL import; an actual URL-import behavior test needs a meaningful resolved/rejected mock.
- **Tests/validation:** Eight mock factories updated; the source log attributes the failure to run 48073624908 and says the stubs were checked in all eight blobs. The test suite had not yet been rerun at the time of the commit.
- **Follow-up:** #290 records run 48076234809 after the mock update; overall workflow remains failed only because macOS and iOS jobs were cancelled, while nine executed groups passed.

## Commit #290 — record run 48076234809 after the Vitest mock update

- **SHA:** [6fc494c9827371a23a869508f80f81ce76e526aa](https://github.com/silicon-valley-mafia/TDrive/commit/6fc494c9827371a23a869508f80f81ce76e526aa)
- **Message/date:** U1: record run 48076234809 results [skip ci] — Deepesh J, 2026-12-08 14:33:36 UTC.
- **Files:** .review/AGENT-LOG.md; 24 additions.
- **Code changes:** Adds the timestamp correction for the baseline/design headings (actual writing time 12:15:52 UTC, not 13:00 UTC) and records run 48076234809 on #289. Generated bindings, WebKit media contracts, static/vulnerability analysis, Tests/frontend and coverage, Browser contracts, targeted race detector, Windows Wails, Linux Wails/AppImage and Android all passed. Darwin Wails and iOS were cancelled; Windows Store was skipped. GitHub reported overall workflow failure because of those cancelled platform jobs; the nine executed job groups passed.
- **Root cause/motivation:** Preserve the next U1 verification result after the eight mock exports were added, and correct the earlier timestamp annotation without rewriting append-only history.
- **Status:** **CI evidence log only.** U1's exercised build/test path is green on the run's head, but the workflow conclusion is still failure due to cancelled Darwin/iOS jobs; no macOS/iOS result is claimed.
- **Classification:** CI evidence; test-suite validation; append-only audit correction.
- **Pros/cons:** Distinguishes completed green jobs from cancelled/skipped platform jobs and avoids calling a cancelled matrix fully green. The result belongs to #289's head and is not evidence for later commits.
- **Tests/validation:** Source AGENT-LOG attributes these results to run 48076234809. No product code/tests changed.
- **Follow-up:** Continue with #291 onward; retain the U1 platform limitation in the broader PR review and keep U3 manual drag/paste acceptance separate from direct URL import.


## Commit #291 — reviewer confirms the U1 workflow result and retains macOS/iOS follow-up

- **SHA:** [59b57170b12900e73e6705487cfa696bfb874620](https://github.com/silicon-valley-mafia/TDrive/commit/59b57170b12900e73e6705487cfa696bfb874620)
- **Message/date:** review: U1 CI check at e74c613f — Deepesh J, 2026-12-08 14:34:10 UTC.
- **Files:** .review/REVIEW.md; 7 additions.
- **Code changes:** Records the outcome of run 48076234809 on commit e74c613. Says tests/frontend build, generated bindings, static/vulnerability analysis, race detector, browser and WebKit contracts, Linux/Windows/Android builds all passed. Explicitly records Darwin Wails and iOS as cancelled, with no logs, because GitHub macOS runners were queueing for more than 20 minutes. Directs that those two jobs need real results before U1 is called fully done.
- **Root cause/motivation:** Distinguish a green executed subset from the overall workflow and preserve the remaining platform-verification gap.
- **Status:** **Reviewer evidence/condition only.** U1's executed code/test lanes were green, but Darwin and iOS were still unverified.
- **Classification:** Reviewer CI disposition; platform verification; acceptance criteria.
- **Pros/cons:** Does not misrepresent cancelled jobs as passes and gives the missing platform work an explicit follow-up. The reviewer’s suggestion to rerun only those jobs is a historical instruction; later #300 imposes a temporary hold on CI pushes due shared macOS runner capacity.
- **Tests/validation:** Review-only [skip ci]. Run 48076234809 is the evidence source; no test changes in this commit.
- **Follow-up:** #292 fixes cancellation result classification; #300 later pauses new CI-triggering pushes until 17:45 UTC on the review date.

## Commit #292 — normalize cancelled URL acquisitions without changing ambiguous upload outcomes

- **SHA:** [3b48b866eec7eed84233893633cc649a7cce7732](https://github.com/silicon-valley-mafia/TDrive/commit/3b48b866eec7eed84233893633cc649a7cce7732)
- **Message/date:** U1: normalize canceled URL import outcomes — Deepesh J, 2026-12-08 14:34:57 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.ts; new url-import-outcomes.ts and tests; 62 additions and 2 deletions.
- **Code changes:** Adds normalizeURLImportFailures(failures, operationCanceled). When the enclosing URL acquisition operation is cancelled, only a generic not_sent failure is converted to code canceled and retryable=false. outcome_unknown and other upload-stage results remain unchanged. uploadURLBatch calls this helper when the App operation result is not OK and derives its batch cancelled state from the operation error.
- **Root cause/motivation:** Cancelling during URL acquisition produces an operation-level canceled error, while the backend's generic pre-send failure classifier labels the same not-yet-uploaded item as not_sent/retryable. Activity then displayed it as failed and included it in the failure count rather than as cancelled.
- **Status:** **Cancellation outcome classification correction.** This is intentionally narrower than per-item cancellation itself, which is found to be broken in #293.
- **Classification:** Frontend transfer result normalization; retry affordance correctness; unit tests.
- **Pros/cons:** Corrects only the known-not-sent cancellation case and preserves outcome_unknown, which must not be blindly resent because Telegram may have accepted the request. Does not yet stop one selected URL independently from the rest of the list.
- **Tests/validation:** Adds three tests: acquisition cancelled becomes canceled/non-retryable; outcome_unknown remains unchanged; ordinary not_sent remains retryable when the operation was not cancelled. The source log says this commit is the CI-triggering verification point; no local Go/Wails test run is claimed.
- **Follow-up:** #293 traces the missing per-item cancellation behavior; #297 implements active/queued cancellation and event-ID isolation.

## Commit #293 — record the per-item URL cancellation defect

- **SHA:** [0b78849bef118fb5c7f8178af886f8e6a68523e2](https://github.com/silicon-valley-mafia/TDrive/commit/0b78849bef118fb5c7f8178af886f8e6a68523e2)
- **Message/date:** U1: record per-item URL cancellation finding [skip ci] — Deepesh J, 2026-12-08 14:40:07 UTC.
- **Files:** .review/AGENT-LOG.md; 8 additions.
- **Code changes:** Documents that ActivityDetails exposes Cancel for active and queued file rows, but cancelActivityFile sent ordinary files to cancelSingleUpload(file.index). That calls App.CancelUploadByID, which delegates only to the upload service's CancelUpload(uploadID); URL acquisition instead runs under the App-wide uploadTransfer context, cancelled through App.CancelUpload. Each sequential ImportURLToDriveFS call invokes UploadWithFailures with the default idOffset zero, so each URL emits upload ID zero regardless of its Activity index. A queued row could be marked canceled in the UI but still be fetched/uploaded; active cancellation could miss the current URL fetch; later upload events could update the first Activity row.
- **Root cause/motivation:** U2 reused the general Activity file row controls, but URL imports have a distinct acquisition context and each one-source upload restarts its internal upload ID at zero. The generic single-file cancellation/event mapping therefore cannot target URL rows correctly.
- **Status:** **Defect investigation only.** No product code changes. The fix is specified in #296 and implemented in #297.
- **Classification:** Cancellation lifecycle defect; Activity identity bug; upload event correlation.
- **Pros/cons:** Identifies both the acquisition-vs-upload cancellation mismatch and the event-ID reuse issue. It distinguishes per-item Cancel from direction-wide Cancel, so the repair can stop one URL while allowing the rest of the batch to continue.
- **Tests/validation:** Review log only [skip ci]; no application tests changed. Follow-up explicitly requires regression coverage for queued cancel, active download cancel, URL item N event ID zero and whole-batch cancel.
- **Follow-up:** #296 expands the exact cancellation/result edge cases; #297 adds a dedicated active URL batch context and five DOM regressions.

## Commit #294 — translate the memory-limit Settings copy across desktop locales

- **SHA:** [5394bfb7fc7a6338c43797e0842ed123ba7ebf6b](https://github.com/silicon-valley-mafia/TDrive/commit/5394bfb7fc7a6338c43797e0842ed123ba7ebf6b)
- **Message/date:** i18n: translate memory limit settings [skip ci] — Deepesh J, 2026-12-08 14:40:23 UTC.
- **Files:** frontend/src/ui/i18n/catalogs/desktop locale JSON files; desktop-copy.test.ts; AppRoot.dom.test.ts; 480 additions and 437 deletions.
- **Code changes:** Replaces the English fallbacks for 18 memory-limit UI keys across the 24 desktop locale catalogs with localized values, including the memory profile, Auto/Low/Balanced/High/Custom labels, effective/maximum/physical RAM values, custom range guidance, safe fallback and restart/background-service status. Extends AppRoot's Hindi-localization DOM test to verify the Open Settings action uses the Hindi catalog label. Adds a catalog-wide desktop-copy test that requires a non-English translation for each new source key and tries to compare placeholder names between English and translated strings.
- **Root cause/motivation:** #258/#270 inserted the memory-specific copy as English fallback in every desktop catalog. Phase B requires those memory settings to be localized rather than merely present as English text in locale files.
- **Status:** **Localization implementation across desktop catalogs; placeholder regression test has a defect.**
- **Classification:** Internationalization; desktop Settings copy; localized AppRoot action; catalog regression test.
- **Pros/cons:** Supplies translations for the new settings in the existing 24 locale catalogs and adds an all-locale completeness check. However, the placeholder-extraction regex in desktop-copy.test.ts is over-escaped: it searches for a backslash immediately before each brace, rather than matching ordinary placeholders such as {minimum} or {effective}. Consequently both source and translated messages can produce an empty placeholder list, so the assertion does not prove that placeholder names are preserved. It should use a regex that matches literal braces directly and include an explicit regression with different/missing placeholder names.
- **Tests/validation:** Adds one all-locale translation/placeholder test and extends the Hindi AppRoot notice/action test. The test's translation-presence checks remain useful, but its placeholder equality portion is ineffective as written. [skip ci]; no exact workflow result claimed here.
- **Follow-up:** #295 records the Phase B handoff but deletes a substantial portion of the existing AGENT-LOG; retain the findings in the external audit record. #296–#297 address per-item URL cancellation.

## Commit #295 — record Phase B translation handoff while deleting prior append-only review history

- **SHA:** [19955b11cde456245f7098ecabd0712f13ec8d3d](https://github.com/silicon-valley-mafia/TDrive/commit/19955b11cde456245f7098ecabd0712f13ec8d3d)
- **Message/date:** docs: record Phase B translation handoff [skip ci] — Deepesh J, 2026-12-08 14:42:08 UTC.
- **Files:** .review/AGENT-LOG.md only; 2 additions and 158 deletions.
- **Code changes:** Rewrites the tail of AGENT-LOG.md to a compact Phase B translation handoff. The diff removes 158 existing lines, including the detailed R2 architecture questions, R1 defect inventory, process-ownership reasoning, CI budget/checkpoint, next-session handover, earlier CI run details and the then-current queue. Only a minimal two-line replacement is added at the end.
- **Root cause/motivation:** Create a shorter handoff after Phase B translation work, presumably to reduce stale or duplicated session context.
- **Status:** **Documentation rewrite with a process-protocol violation and loss of review evidence.** Earlier review protocol commits require AGENT-LOG and REVIEW to be append-only. This commit rewrites/removes prior material rather than appending a new checkpoint. The destination ledger retains many of the removed findings, but the source branch's append-only history file no longer does.
- **Classification:** Review log maintenance; evidence retention; append-only protocol compliance.
- **Pros/cons:** A shorter handoff can reduce navigation overhead, but deleting prior review evidence contradicts the branch's own append-only rule and removes context needed to understand Phase R scope, CI history and previous decisions. A better approach would be to append the handoff or move superseded detail into a separate archived file without rewriting the original log.
- **Tests/validation:** Documentation only [skip ci]; no application tests changed. No test result is associated with this commit.
- **Follow-up:** Preserve the deleted R1/R2 decisions in the external audit records; do not assume a later AGENT-LOG contains the removed details. #296 continues the URL cancellation review; #300 imposes a temporary CI hold.

## Commit #296 — expand the per-item cancellation and event-identity requirements

- **SHA:** [e5060f0152b531126dc1d9ac76723ee3c54dfaef](https://github.com/silicon-valley-mafia/TDrive/commit/e5060f0152b531126dc1d9ac76723ee3c54dfaef)
- **Message/date:** U1: detail per-item URL cancellation paths [skip ci] — Deepesh J, 2026-12-08 14:45:56 UTC.
- **Files:** .review/AGENT-LOG.md; 10 additions.
- **Code changes:** Records the detailed source path for upload event IDs: the service assigns uploadID as idOffset + i and one-source ImportURLToDriveFS calls use idOffset zero; normal upload_start/progress/complete/accepted/error handlers therefore map every URL's upload ID zero to Activity file index zero unless a dedicated URL batch handler intercepts the event. Notes that App.CancelUpload cancels the app-wide uploadTransfer context, whereas CancelUploadByID/Service.CancelUpload only cancels an upload service ID and cannot interrupt the URL fetch stage. It also identifies that UploadWithFailures may return Result.OK=true and still include a Failures entry with code canceled, because canceled errors are deliberately excluded from the operation's fatal failure state.
- **Root cause/motivation:** Expand #293 from the user-visible defect into concrete backend/frontend contracts so the repair covers fetch-stage cancellation, upload-stage cancellation and result envelopes.
- **Status:** **Review/design record only.** No product source or tests changed.
- **Classification:** Cancellation design; upload ID/event ownership; structured result semantics.
- **Pros/cons:** Prevents a simplistic fix that only calls the service cancel API or only handles non-OK envelopes. Requires URL-specific Activity state and cancellation context because normal upload IDs are not unique across sequential URL calls.
- **Tests/validation:** Review log only [skip ci]; no code changes. It specifies five regressions: cancel queued URL without calling backend, cancel active URL during download and continue with next, cancel during upload with OK envelope, global Cancel stops remainder, later URL upload events update the current row rather than the first.
- **Follow-up:** #297 implements the URL-specific run state and adds those five DOM tests; #298/#299 record their CI run.

## Commit #297 — implement per-item URL cancellation and isolate upload events to the current URL row

- **SHA:** [6e752b2f7f56599b9b2ddfc149aae301aa25d958](https://github.com/silicon-valley-mafia/TDrive/commit/6e752b2f7f56599b9b2ddfc149aae301aa25d958)
- **Message/date:** U1: fix per-item URL import cancellation — Deepesh J, 2026-12-08 14:58:30 UTC.
- **Files:** frontend/src/modules/transfers.ts; frontend/src/modules/transfers.dom.test.ts; .review/AGENT-LOG.md; +159 additions and 1 deletion.
- **Code changes:** Adds a dedicated activeURLImportRun record with the batch items, active index, a set of individually cancelled indices and a batch-level cancel function/state. cancelActivityFile now treats URL batch rows specially: queued URL items are marked in the cancelled-index set and skipped by the sequential runner without calling the backend; the active item invokes App.CancelUpload to abort the current fetch/upload request; the next URL continues unless the whole direction is being cancelled. The URL loop records the active index before each ImportURLToDriveFS request, checks the cancelled set before starting, normalizes structured failures on both OK and non-OK results, and clears the active run in finally. Upload event handlers detect activeURLImportRun and apply upload_start/progress/complete/accepted events to the current URL Activity row instead of mapping the per-call upload ID zero to Activity file index zero. Upload error events are ignored in this URL-specific handler because the returned structured result carries the correct item index and failure code.
- **Root cause/motivation:** Fix #293's queued/active cancellation and repeated upload ID zero defects while preserving direction-wide Cancel and the distinction between acquisition cancellation and ambiguous Telegram upload outcomes.
- **Status:** **Production cancellation/event-correlation fix with five focused DOM regressions.**
- **Classification:** URL transfer state machine; per-item cancellation; activity event correlation; cancellation lifecycle tests.
- **Pros/cons:** Separates one-item cancellation from batch cancellation, skips queued items without unnecessary fetches, uses the App-level cancel path for the active URL and lets the next URL continue. It also handles the important OK-result-envelope plus canceled failure case. Event routing is now intentionally URL-specific while a URL run is active; generic upload_failed events are not separately attributed because the URL result is authoritative. The batch's summary notification still uses literal dollar-brace placeholders inside a normal string; #299 calls this out as an unresolved UX bug. The new run state is module-level and must always be cleared on teardown/error, which the finally block handles for the normal function exit path.
- **Tests/validation:** Adds five tests: queued URL cancellation while previous URL runs; cancel active URL download and proceed to next; canceled upload failure with an OK envelope; direction-wide cancellation stops remaining URLs; upload progress ID zero maps to the current URL instead of the first Activity row. Run 48088166739 is recorded in #298/#299: eight completed job groups passed, Darwin/iOS/WebKit were cancelled, Windows Store skipped; workflow overall failed due cancellations, not those executed tests.
- **Follow-up:** #298/#299 record CI and additional bug-hunt findings; #299 identifies missing 1 GiB free-space headroom, aggregate U2 byte caps and literal failure summary. #300 temporarily holds further CI pushes.

## Commit #298 — record the interim run-48088166739 matrix and browser-drop research

- **SHA:** [a1c7c0fcd0aec444bde52a846dd93b1752fe9bb4](https://github.com/silicon-valley-mafia/TDrive/commit/a1c7c0fcd0aec444bde52a846dd93b1752fe9bb4)
- **Message/date:** U1: record CI 285 and browser drop research [skip ci] — Deepesh J, 2026-12-08 15:11:01 UTC.
- **Files:** .review/AGENT-LOG.md; 48 additions.
- **Code changes:** Records an interim snapshot for run 48088166739 on #297: Generated bindings, Tests/frontend build/test, Browser contracts, static/vulnerability, targeted race, Android, Linux Wails/AppImage and Windows Wails/installer had passed. Darwin Wails, iOS and WebKit were still queued. Also adds a detailed Wails beta.22 source-inspection note: WebView2 enables native and HTML5 drag together and the shared runtime only handles Files payloads; WKWebView's native overlay accepts NSFilenamesPboardType and leaves URL-only drag delivery unproven; GTK3 WebKitGTK treats text/uri-list as native drag and may consume HTTP(S) URI list before DOM sees it. Lists manual WebView2/WKWebView/WebKitGTK tests still required.
- **Root cause/motivation:** Preserve current CI state for the cancellation fix and add the native drop research requested for U3.
- **Status:** **Progress/evidence log only.** This is an interim 15:11 UTC snapshot; #299 corrects the final count and statuses after the workflow completed.
- **Classification:** CI evidence; browser/webview research; U3 test plan.
- **Pros/cons:** Captures relevant source-level native/DOM distinctions. It must not be used as the final job matrix; the interim report says seven completed groups while #299 corrects the final completed pass count to eight.
- **Tests/validation:** Review log only [skip ci]; outcomes are attributed to the source AGENT-LOG. No actual manual drag test is claimed.
- **Follow-up:** #299 corrects the CI count and adds U1 bug-hunt gaps; #300 holds CI-triggering pushes temporarily.

## Commit #299 — correct the CI count and record remaining U1 intake-budget and UX defects

- **SHA:** [a3ea238141d5ac5a7d5d5c02ee0446f234a618dc](https://github.com/silicon-valley-mafia/TDrive/commit/a3ea238141d5ac5a7d5d5c02ee0446f234a618dc)
- **Message/date:** U1: record CI 285 and remaining bug-hunt findings [skip ci] — Deepesh J, 2026-12-08 15:16:45 UTC.
- **Files:** .review/AGENT-LOG.md; 36 additions.
- **Code changes:** Records the final state of run 48088166739 on #297: eight completed job groups passed (Generated bindings; Tests/frontend including typecheck/lint/Vitest/build and Go tests/vet; Browser contracts; static/vulnerability; race; Android; Linux Wails/AppImage; Windows Wails/installer). Darwin, iOS and WebKit were cancelled; Windows Store was skipped. Corrects #298's earlier interim count of seven passes to eight. Adds three U1 findings: the downloader enforces a 2 GB per-file cap but does not preserve the required 1 GiB free-cache reserve; the U2 8 GiB aggregate intake budget is not implemented (the runner is serial, so concurrency is conservative, but cumulative bytes are not tracked); and there is no regression proving a first URL failure does not block the second URL. Identifies the failure toast bug: the string contains dollar-brace placeholders inside a normal single-quoted string, so the variables are shown literally instead of being interpolated. Requires named desktopText placeholders and a regression that expects a one-of-two message.
- **Root cause/motivation:** Close the loop on the cancellation run's final result and retain the remaining correctness/resource findings discovered during the U1 bug hunt.
- **Status:** **Review/evidence and bug-hunt log only.** No product code changes. Executed U1 tests passed on this head; three desktop platform jobs remain unverified and overall workflow conclusion is failure due cancellation.
- **Classification:** CI evidence correction; storage reserve; aggregate batch quota; partial-failure UX; missing regression coverage.
- **Pros/cons:** Corrects the interim run count and does not call cancelled platforms green. It identifies a meaningful storage safety gap: a URL under the per-file cap may still fill the cache and violate the earlier 1 GiB reserve. U2 aggregation is still unimplemented; one-at-a-time downloading reduces concurrent pressure but does not cap total accepted bytes. The literal summary string is visible to end users and should be fixed with a focused test.
- **Tests/validation:** Review log only [skip ci]. Results are attributed to AGENT-LOG for run 48088166739. No manual WebView drag tests, no cache-reserve/aggregate-cap tests and no partial-failure continuation test had been run at this point.
- **Follow-up:** #300 temporarily holds CI-triggering pushes until 17:45 UTC to reduce pressure on shared macOS runners. After the hold, fix the failure-summary interpolation, free-space reserve and aggregate U2 cap, and retain explicit Darwin/iOS/WebKit verification gaps.

## Commit #300 — pause CI-triggering pushes until shared macOS runner capacity recovers

- **SHA:** [25fc17437ef90d755e525b3401e3034517f536b2](https://github.com/silicon-valley-mafia/TDrive/commit/25fc17437ef90d755e525b3401e3034517f536b2)
- **Message/date:** review: F7 hold CI pushes until 17:45 UTC (shared macOS runners) [skip ci] — svm-mcp-reserve[bot], 2026-12-08 15:17:38 UTC.
- **Files:** .review/REVIEW.md; one addition.
- **Code changes:** Adds F7: hold CI-triggering pushes until 2026-12-08 17:45 UTC (23:15 IST) because the account's macOS runners are shared with the github-mcp server and the service has a scheduled release before its 17:34 UTC handover. During the hold, continue work but make all commits (including code) with [skip ci]; do not rerun jobs or use workflow dispatch. After 17:45 UTC, push one commit without [skip ci] so the next batch runs once and also settles the cancelled F6 jobs.
- **Root cause/motivation:** Avoid worsening constrained shared macOS runner availability while the connected GitHub MCP service is deploying a release.
- **Status:** **Reviewer CI scheduling directive only.** No source/product code or tests changed. This was a historical time window on 2026-12-08, not a current restriction in this audit session.
- **Classification:** CI resource coordination; reviewer directive; temporary workflow pause.
- **Pros/cons:** Prevents unnecessary competition for shared macOS capacity and preserves the one-run batch rule. It delays fresh cross-platform evidence until the stated release window passes; the hold does not make any pending job green.
- **Tests/validation:** Review-only [skip ci]; no workflow run triggered.
- **Follow-up:** On the review date, resume with one deliberate CI-triggering batch after 17:45 UTC; record exact Darwin/iOS/WebKit outcomes. Continue the broader URL-import audit without treating cancelled jobs as passes.


## Commit #301 — restate the reviewer hold on CI-triggering pushes

- **SHA:** [1a0b2d67625ff8f6f909bfe3be7a5fdbb1660ade](https://github.com/silicon-valley-mafia/TDrive/commit/1a0b2d67625ff8f6f909bfe3be7a5fdbb1660ade)
- **Message/date:** review: hold CI pushes until 17:45 UTC (shared macOS runners) [skip ci] — svm-mcp-reserve[bot], 2026-12-08 15:17:39 UTC.
- **Files:** .review/REVIEW.md; 3 additions.
- **Code changes:** Repeats the temporary reviewer hold until 2026-12-08 17:45 UTC (23:15 IST), stating that the account's macOS runners are shared with the github-mcp server's release/handover. During the hold, all commits including code must carry [skip ci]; no reruns or workflow_dispatch; after 17:45 UTC, one deliberately unsuppressed commit should trigger the next batch and settle the cancelled platform jobs.
- **Root cause/motivation:** Ensure the CI hold is visible in the review file and not only in the preceding handover note.
- **Status:** **Reviewer scheduling directive only.** No product change. This is a historical hold from 2026-12-08, not an active restriction for this audit session.
- **Classification:** CI resource coordination; temporary reviewer instruction.
- **Pros/cons:** Prevents unnecessary load on shared macOS runners while the MCP service release is pending. It repeats #300's hold and must not be misread as a new independent CI result.
- **Tests/validation:** Review-only [skip ci]; no workflow triggered.
- **Follow-up:** #302/#303 implement cache headroom and partial-failure feedback under the hold; no unsuppressed CI push is authorized until the historical 17:45 UTC boundary.

## Commit #302 — preserve 1 GiB cache headroom and report partial multi-URL failures

- **SHA:** [2a352974503d5cbb161a25667d8f1cb1c9b3d966](https://github.com/silicon-valley-mafia/TDrive/commit/2a352974503d5cbb161a25667d8f1cb1c9b3d966)
- **Message/date:** U1: preserve cache headroom and report partial imports [skip ci] — Deepesh J, 2026-12-08 15:25:05 UTC.
- **Files:** backend/services/file/url_download.go; new url_download_space_unix.go and url_download_space_windows.go plus unsupported-platform fallback; downloader tests; frontend transfers DOM tests and transfers.ts; internal/app operation error mapping; .review/AGENT-LOG.md; +258/−2.
- **Code changes:** Adds a 1 GiB minimum free-space reserve. Unix-like platforms use unix.Statfs and Windows uses GetDiskFreeSpaceEx; unsupported platforms fail closed. Before staging, the downloader queries available space, rejects a known Content-Length that would consume the reserve, and limits the effective stream budget to free space above the reserve. A failed preflight creates no stage directory; a streaming headroom failure removes partial staging through deferred cleanup. Adds ErrURLDownloadInsufficientStorage and maps it through the App error-code translator to the stable insufficient_storage code. Also fixes the U2 partial-failure toast to use named {failed}/{total} placeholders and adds a DOM test proving that when the first URL fails, the second is still imported and the user sees “1 of 2 URLs could not be imported.”
- **Root cause/motivation:** #299 identified that a 2 GB per-file cap alone could consume nearly all remaining cache space, breaking the earlier 1 GiB reserve invariant. It also identified a literal, non-interpolated partial-failure summary and missing test coverage for continuing after one URL fails.
- **Status:** **Cache headroom and partial-failure UI implemented, but the initial streaming budget uses one free-space snapshot.** #303 adds a recheck before every write to narrow the race where another process consumes space during a long download.
- **Classification:** Disk-space policy; platform filesystem API; streaming cap; stable operation error; partial multi-URL result UX.
- **Pros/cons:** Rejects a known oversized-for-current-headroom response before staging, caps unknown-length bodies, cleans failed partial stages and restores proper count interpolation. A single initial statfs result is not a durable reservation; another writer can consume space while the download runs. #303 addresses this by rechecking immediately before each bounded write, though that remains a check-then-write window rather than an atomic reservation shared with all other cache writers.
- **Tests/validation:** Adds tests for known-size preflight rejection, unknown-length cap and allowed download; extends the transfer DOM test for partial failure and visible counts; adds operation-code mapping. These tests were explicitly recorded as not yet run due the reviewer F7 CI hold. No passing workflow claimed for #302.
- **Follow-up:** #303 rechecks available space before each write and tests a mid-stream free-space change/statfs failure; later work still needs to decide whether all cache consumers share a true reservation, not just URL imports.

## Commit #303 — recheck free cache space before every streamed URL write

- **SHA:** [220758b2acf434f33385149d205c6ba579a2c842](https://github.com/silicon-valley-mafia/TDrive/commit/220758b2acf434f33385149d205c6ba579a2c842)
- **Message/date:** U1: recheck cache headroom while streaming [skip ci] — Deepesh J, 2026-12-08 15:34:42 UTC.
- **Files:** backend/services/file/url_download.go; url_download_space_unix.go; url_download_test.go; .review/AGENT-LOG.md; +81/−13.
- **Code changes:** Removes the one-time effectiveMaxBytes calculation as the sole stream limit. Before each bounded 128 KiB body write, calls availableFreeSpace again and requires that the current write fits in the available capacity above the 1 GiB reserve. If statfs fails mid-stream, the downloader returns a wrapped headroom-check error and deferred cleanup removes the partial stage. Unix statfs now rejects non-positive block sizes before converting to unsigned. The unknown-length stream test changes its fake free-space values over successive calls to simulate another process consuming capacity, and a new test covers statfs failure after some bytes have already been staged.
- **Root cause/motivation:** #302's initial statfs snapshot could become stale if another process wrote to the same volume during the URL download. The downloader needed to re-evaluate free capacity while streaming.
- **Status:** **Streaming headroom race mitigation plus regression coverage.**
- **Classification:** Disk-space revalidation; stream backpressure; cleanup on mid-stream failure.
- **Pros/cons:** Prevents the downloader from knowingly writing a chunk that would breach the reserved free-space floor according to the latest query, and cleans staged data when revalidation itself fails. A concurrent writer can still consume bytes after the statfs query and before the write; this is best-effort per-write guarding, not a globally atomic reservation protocol across all cache consumers.
- **Tests/validation:** Strengthens TestURLDownloaderCapsUnknownLengthToPreserveCacheHeadroom with sequential fake-free-space values and adds TestURLDownloaderCleansPartialStageWhenFreeSpaceCheckFailsDuringStream. The source log says local Go tests were not run because Go 1.23.2 was available while the repo required Go 1.26.11 and toolchain/module downloads were unavailable. [skip ci] during reviewer hold; no CI result claimed.
- **Follow-up:** Reassess the free-space guarantee against all other cache writers; retain the 1 GiB reserve in later acquisition paths and aggregate prefetch logic.

## Commit #304 — pin memory-preference reads to an opened data-directory root

- **SHA:** [1cc9b047f3988c55db9543798a402dbc1961c78e](https://github.com/silicon-valley-mafia/TDrive/commit/1cc9b047f3988c55db9543798a402dbc1961c78e)
- **Message/date:** fix: pin memory preference reads to their directory — Deepesh J, 2026-12-08 15:41:12 UTC.
- **Files:** backend/memorylimit/limit.go; +28/−6.
- **Code changes:** ReadPreference now splits the preference path into directory and basename, opens the containing directory with os.OpenRoot, and does Lstat/Open relative to that root. It checks the original entry and opened file are regular and SameFile-identical, then re-Lstats the name and verifies it still identifies the opened descriptor before reading the bounded 4 KiB payload. The directory root is closed on return.
- **Root cause/motivation:** The preference loader already bounded file size and rejected symlinks, but absolute-path Lstat followed by os.Open allowed a pathname replacement between the two operations.
- **Status:** **Production read-path race hardening.**
- **Classification:** Preference file security; descriptor-relative access; TOCTOU mitigation.
- **Pros/cons:** Pins the parent directory and verifies the exact file inode before consuming its bytes, narrowing symlink/path replacement races. It applies to the read side; writer replacement remains a separate path and is addressed in #306. A concurrent replacement after the final Lstat cannot redirect the already-open descriptor being read.
- **Tests/validation:** No new test in this commit; #305 adds an explicit symlink regression. [skip ci]; no workflow pass claimed.
- **Follow-up:** #305 tests symlink rejection; #306 moves the writer's temporary creation and cleanup to the opened datadir root.

## Commit #305 — add a direct symlink-rejection test for memory preferences

- **SHA:** [0b7549d952ee28fd270a01f2dbef8b1b76dd0c3e](https://github.com/silicon-valley-mafia/TDrive/commit/0b7549d952ee28fd270a01f2dbef8b1b76dd0c3e)
- **Message/date:** test: exercise symlinked memory preference rejection — Deepesh J, 2026-12-08 15:41:14 UTC.
- **Files:** internal/app/memory_limit_test.go; 16 additions.
- **Code changes:** Adds TestReadPreferenceRejectsSymlinkedPreference. It writes a valid target JSON file, creates memory-limit.json as a symlink to it and expects memorylimit.ReadPreference to return an error. The test skips if symlink creation is unavailable.
- **Root cause/motivation:** Verify #304's opened-root/Lstat/SameFile checks reject a symlink at the preference name rather than simply following it to a valid JSON target.
- **Status:** **Test-only security regression coverage.**
- **Classification:** Symlink rejection; memory preference input validation.
- **Pros/cons:** Provides a direct negative test for the file-type policy. It does not exercise a concurrent swap between Lstat/Open; the implementation's same-file checks are the protection for that separate race.
- **Tests/validation:** Adds one Go test, with environment-dependent skip if symlinks cannot be created. [skip ci]; no exact workflow pass claimed.
- **Follow-up:** #306 hardens temporary preference writes and cleanup with an opened data root.

## Commit #306 — create memory preference temp files relative to the opened data root

- **SHA:** [201279bd5ddc1d00e9257046aae3e48662a6ba53](https://github.com/silicon-valley-mafia/TDrive/commit/201279bd5ddc1d00e9257046aae3e48662a6ba53)
- **Message/date:** fix: write memory preference through a pinned data root — Deepesh J, 2026-12-08 15:41:28 UTC.
- **Files:** internal/app/memory_limit.go; +11/−5.
- **Code changes:** Opens the resolved persistent data directory with os.OpenRoot, creates a uniquely named private temp via Root.OpenFile with O_CREATE|O_EXCL and mode 0600, writes/syncs/closes it, and removes it relative to the opened root on error. Replaces the earlier os.CreateTemp path-based creation with an 8-byte crypto/rand hex suffix (process ID fallback if secure randomness fails). However, this patch accidentally inserts literal backslash-n text into the Go source declaration instead of actual newlines, corrupting the const/helper area; #307 is an empty commit and #308 repairs the syntax.
- **Root cause/motivation:** Extend the #304 descriptor-relative read hardening to preference writes, keeping temp creation and cleanup confined to the data directory opened before the operation.
- **Status:** **Intended writer hardening is not buildable at this exact commit due malformed source text.** Also, the final replacement still calls replaceMemoryLimitPreferenceFile with absolute source/destination paths rather than Root.Rename, so the publication operation itself is not yet fully pinned to the opened directory.
- **Classification:** Preference writer; temp-file creation; filesystem TOCTOU protection; intermediate compile failure.
- **Pros/cons:** Uses exclusive private temp creation and root-relative cleanup. The malformed literal newline text makes the file syntactically invalid. Even after #308 fixes that, the absolute-path replace helper leaves a remaining path-replacement window during final publication; a fully rooted replacement should be assessed.
- **Tests/validation:** No new tests. [skip ci] due the reviewer hold; no local Go build claimed.
- **Follow-up:** #307 does not change the tree; #308 repairs the literal escape syntax and adds imports. Review the final rename implementation separately rather than considering the temp-create change complete.

## Commit #307 — empty attempted formatting fix for the memory preference writer

- **SHA:** [e99c5c3ee69bce29c09ca90f8b58b0cc6d05b426](https://github.com/silicon-valley-mafia/TDrive/commit/e99c5c3ee69bce29c09ca90f8b58b0cc6d05b426)
- **Message/date:** fix: format memory preference writer helper — Deepesh J, 2026-12-08 15:43:09 UTC.
- **Files:** No files changed; empty commit (no diff).
- **Code changes:** None. Despite the message, the tree is identical to #306; the malformed literal backslash-n source remains.
- **Root cause/motivation:** An attempted formatting/syntax correction did not produce a source diff.
- **Status:** **Empty no-op; #306's compile problem remains unfixed.**
- **Classification:** Empty commit; failed fix attempt.
- **Pros/cons:** No source regression added, but the commit subject overstates what happened and can mislead reviewers into thinking the helper was formatted/fixed.
- **Tests/validation:** No changes or test run.
- **Follow-up:** #308 is the actual syntax repair.

## Commit #308 — repair the memory preference writer syntax

- **SHA:** [a1da1cfc1d120c20cb4e6814f994f2c23d01fe2a](https://github.com/silicon-valley-mafia/TDrive/commit/a1da1cfc1d120c20cb4e6814f994f2c23d01fe2a)
- **Message/date:** fix: correct memory preference writer syntax — Deepesh J, 2026-12-08 15:43:19 UTC.
- **Files:** internal/app/memory_limit.go; 11 additions and 1 deletion.
- **Code changes:** Replaces the malformed literal escape sequence embedded in the memoryLimitPreferenceFilename declaration with real source newlines, correctly declares randomMemoryPreferenceSuffix, and adds crypto/rand plus encoding/hex imports. The helper returns eight cryptographically random bytes as hex, falling back to the process ID if crypto/rand fails.
- **Root cause/motivation:** Repair the syntax corruption introduced by #306; #307's empty commit had not changed the source.
- **Status:** **Compile/syntax repair.** The pinned-root temp creation logic from #306 is now represented as actual Go code.
- **Classification:** Go syntax/import repair; writer helper restoration.
- **Pros/cons:** Restores valid declarations and a collision-resistant random suffix in the normal case. If crypto/rand fails, the PID fallback is predictable and could collide with a stale temp from the same process ID; O_EXCL prevents overwrite, but the writer then returns an error rather than retrying another suffix. The final replace helper still receives absolute paths rather than using Root.Rename, so the write/publish sequence is not fully root-relative.
- **Tests/validation:** No test added; no CI run during the reviewer hold. The exact build outcome on this commit is not available from the commit itself.
- **Follow-up:** #309/#310 address transfer lifecycle during Logout/ServiceShutdown. Revisit final memory preference publication under an opened root if the path-swap threat is intended to be covered end-to-end.

## Commit #309 — stop and drain transfers before logout or backend shutdown

- **SHA:** [c964aaa54dc93ef45e4dd639f090293a4729dea3](https://github.com/silicon-valley-mafia/TDrive/commit/c964aaa54dc93ef45e4dd639f090293a4729dea3)
- **Message/date:** U1: drain transfers before logout [skip ci] — Deepesh J, 2026-12-08 15:52:51 UTC.
- **Files:** .review/AGENT-LOG.md; internal/app/app.go; logout.go; new/updated transfer_state.go and tests; +214/−12.
- **Code changes:** Adds a 55-second bounded transferShutdownTimeout and a stopping gate in transferState. Active upload/download generations are retained in a run set, each with a done channel and idempotent finish closure. stopAndWait closes admission, cancels every active and superseded generation, then waits until all finish callbacks complete. New ordinary transfer starts during the gate get an already-canceled context; exclusive starts return errTransferStopping. Logout calls stopAndWait before closing backup/copy operations or running cache cleanup; if later local cleanup fails it reopens admission. ServiceShutdown performs a bounded drain before tearing down engine/services. Upload/import entry points now check ctx.Err before staging/starting work. Adds tests for all-generation cancellation/drain and timeout reopening.
- **Root cause/motivation:** Full logout calls CleanupCacheTemps, which can remove tdrive-url-import staging workspaces, but previously did not stop/wait for App-level transfers. A URL download/upload could continue using a staged source while logout removed the folder. Similarly, ServiceShutdown could close the engine while transfer cleanup still used it. A superseded transfer generation can still be unwinding after the active slot has been replaced, so waiting only on the current active slot is insufficient.
- **Status:** **Transfer lifecycle gate and bounded drain implemented.** #310 fixes concurrent drain ownership when ServiceShutdown overlaps a Logout.
- **Classification:** Logout safety; backend shutdown ordering; transfer admission gate; goroutine/cleanup lifecycle.
- **Pros/cons:** Waits for every tracked generation, not just the current upload/download slot, and prevents new work from starting while logout owns the gate. If the drain times out, admission reopens and logout fails rather than deleting cache files under an active transfer. The 55-second timeout is a policy choice; cleanup exceeding that duration produces a safe refusal but may make logout inconvenient. Correctness depends on every transfer path calling its finish closure and every entry point honoring the transfer gate/context.
- **Tests/validation:** Adds TestStopAndWaitCancelsAndDrainsEveryTransferGeneration, including a superseded upload, and TestStopAndWaitTimeoutReopensAdmission; adds cancellation-context checks before ordinary upload/import work. The source log says local Go tests were not run because the available toolchain was Go 1.23.2 while the project required Go 1.26.11 and downloads were unavailable. [skip ci] under the reviewer F7 hold.
- **Follow-up:** #310 makes a concurrent ServiceShutdown join an existing Logout drain instead of returning immediately.

## Commit #310 — make ServiceShutdown join an existing transfer drain

- **SHA:** [64e1831d78d8a8c02c1ced4250211af306fa56c1](https://github.com/silicon-valley-mafia/TDrive/commit/64e1831d78d8a8c02c1ced4250211af306fa56c1)
- **Message/date:** U1: join an existing transfer drain [skip ci] — Deepesh J, 2026-12-08 15:57:03 UTC.
- **Files:** .review/AGENT-LOG.md; internal/app/transfer_state.go and transfer_state_test.go; +124/−29.
- **Code changes:** Changes stopAndWait so a second caller observing the stopping gate snapshots/cancels the tracked runs and waits for their completion rather than returning errTransferStopping immediately. After the wait it checks whether the original drain still owns the gate with no active runs; in that case the joining caller returns the sentinel without acquiring/releasing the first caller's gate. If the first drain timed out and reopened admission while the second caller was waiting, the second caller loops, acquires the gate and drains any later transfer generations. Adds waitForTransferRuns as the shared wait helper. Extends the gate test to ensure resumeUpload is blocked during logout and adds TestStopAndWaitJoinsAnExistingDrain to prove a concurrent shutdown waits while the upload is active.
- **Root cause/motivation:** #309 made ServiceShutdown ignore errTransferStopping when Logout already owns the gate, but the immediate return could allow engine teardown before active transfers had completed their cleanup. The second caller must at least join the active transfer drain.
- **Status:** **Concurrent drain join fix with regression test.**
- **Classification:** Shutdown/logout concurrency; multi-caller gate ownership; transfer cleanup ordering.
- **Pros/cons:** Prevents a second shutdown path from returning before active transfer generations are finished, and avoids releasing a gate owned by the first caller. The sentinel still tells the second caller the other path owns the gate; ServiceShutdown's policy for continuing engine teardown after this sentinel should remain aligned with the intended logout cleanup sequence.
- **Tests/validation:** Adds TestStopAndWaitJoinsAnExistingDrain and extends TestStopAndWaitCancelsAndDrainsEveryTransferGeneration to include resumable upload admission. The source log says local Go tests could not run because only Go 1.23.2 was available for a Go 1.26.11 project. [skip ci]; no CI run was triggered during the reviewer hold.
- **Follow-up:** Continue with #311; keep the required post-hold CI run separate from the source-level claims and verify logout/service shutdown sequencing on the completed branch.


## Commit #311 — record R1-CI-1 failures and lift the temporary CI hold

- **SHA:** [afb897128598fc53745c4f33230ddbd4ebcbdb97](https://github.com/silicon-valley-mafia/TDrive/commit/afb897128598fc53745c4f33230ddbd4ebcbdb97)
- **Message/date:** review: R1-CI-1 failure details from run 48097039728; CI pushes open again [skip ci] — silicon-valley-mafia, 2026-12-08 15:59:28 UTC.
- **Files:** .review/REVIEW.md; 12 additions and 2 deletions.
- **Code changes:** Removes the earlier 17:45 UTC CI hold and records the reported failures from run 48097039728 on head a1da1cfc. The reviewer describes three failing jobs but two underlying issues: Tests/frontend build stops at TypeScript TS7053 in desktop-copy.test.ts because a plain string indexes a locale catalog; targeted race and Windows Wails each end with a bare package FAIL after TestUploadResultTracksFailedSelectionIndexes completes, with no Go test failure or panic printed. The review hypothesizes a process exit or kill from code called by internal/app tests and requests the last test names/JSON test output to identify the path. It then lifts the shared macOS-runner hold at 16:05 UTC because the github-mcp release has landed, restoring normal CI policy: code commits trigger CI, review-only commits skip.
- **Root cause/motivation:** Replace the temporary shared-runner hold with an explicit diagnosis and allow the next deliberate CI run to validate the accumulated fixes.
- **Status:** **Reviewer evidence and hold-lift instruction.** The recorded run is red; the two package failures are not yet explained by a named failing test.
- **Classification:** CI failure diagnosis; memory preference regression; shared-runner scheduling.
- **Pros/cons:** Distinguishes the TS type error from the unexplained bare Go test process exits, rather than mislabelling either as a test assertion. The suggested diagnosis is a hypothesis, not proof of which call causes process exit. Removing the hold restores normal validation capacity but does not make the previous run pass.
- **Tests/validation:** Review-only [skip ci]. Run 48097039728 outcomes are taken from REVIEW.md; a direct Actions lookup was unavailable during this audit, so the matrix is not independently reproduced here.
- **Follow-up:** #312 records the formal F7 hold-lift status; #313/#314 adjust memory preference writing and when the global Go heap target is applied.

## Commit #312 — formally mark the F7 shared-runner hold as lifted

- **SHA:** [72b07a033a94930a451d8166da0b3d63c25aeaed](https://github.com/silicon-valley-mafia/TDrive/commit/72b07a033a94930a451d8166da0b3d63c25aeaed)
- **Message/date:** review: F7 hold lifted [skip ci] — silicon-valley-mafia, 2026-12-08 16:00:16 UTC.
- **Files:** .review/REVIEW.md; one line added and one removed.
- **Code changes:** Replaces the historical “hold until 17:45 UTC” directive with “hold lifted 16:10 UTC”; says the github-mcp release has merged and the next held batch (U1 cache headroom and transfer drain) may be pushed as one unsuppressed CI-triggering commit. Thereafter code commits follow the normal CI cadence and review-only commits carry [skip ci].
- **Root cause/motivation:** Make the F7 scheduling state unambiguous after the reviewer’s release condition was met.
- **Status:** **Process state only.** No code or tests changed.
- **Classification:** CI scheduling; reviewer directive lifecycle.
- **Pros/cons:** Avoids contributors continuing to skip CI after the hold expired. The timestamp differs slightly from #311's note that the hold was lifted at 16:05 UTC; #312 sets 16:10 UTC as the formal directive state.
- **Tests/validation:** Review-only [skip ci]; no workflow run triggered.
- **Follow-up:** #313 reverts the intermediate memory preference writer approach; #314 changes the timing of runtime memory-limit application.

## Commit #313 — restore os.CreateTemp for the memory preference writer

- **SHA:** [39235814c6f3d3a8f3b9a2aab43e6bebf8888ecd](https://github.com/silicon-valley-mafia/TDrive/commit/39235814c6f3d3a8f3b9a2aab43e6bebf8888ecd)
- **Message/date:** fix: restore standard atomic temp-file creation for preference — Deepesh J, 2026-12-08 16:04:08 UTC.
- **Files:** internal/app/memory_limit.go; four additions and ten deletions.
- **Code changes:** Reverts the #306/#308 pinned-root random suffix temp creation to the standard os.CreateTemp(dir, ".memory-limit-*.tmp") pattern, uses file.Name as the staged path, and restores absolute os.Remove cleanup. The existing writer still chmods 0600, writes, Syncs, closes, then calls replaceMemoryLimitPreferenceFile to atomically replace the target on supported platform paths.
- **Root cause/motivation:** #306/#308 introduced an unnecessarily complex random-name helper and an intermediate syntax break. The standard library's CreateTemp already provides random exclusive names and handles collision retry; the reviewer/agent chooses to restore that simpler API.
- **Status:** **Preference writer implementation simplification.** It removes the helper added in #306/#308 but also backs away from descriptor-relative temporary-file creation/cleanup.
- **Classification:** Preference persistence; temp-file lifecycle; maintainability vs path-race trade-off.
- **Pros/cons:** Removes custom crypto/rand/PID fallback and reduces writer complexity while retaining the private 0600 mode and sync/replace flow. It restores absolute path cleanup and temp creation, so the #304 read-side pinning is stronger than the write-side directory handling; whether this is acceptable depends on the data-directory replacement threat model. The final replace helper remains an absolute-path operation.
- **Tests/validation:** No test changes. The previous root-pinned writer path from #306 had malformed source until #308; this commit deliberately restores the standard CreateTemp flow. No exact passing workflow is attributed to #313.
- **Follow-up:** #314 adjusts runtime memory-limit timing; #317 removes the now-obsolete randomMemoryPreferenceSuffix helper imports/function.

## Commit #314 — apply the Go memory soft limit after core initialization

- **SHA:** [0eb76fa594fe5f7a663f4b0612d7152d827d5449](https://github.com/silicon-valley-mafia/TDrive/commit/0eb76fa594fe5f7a663f4b0612d7152d827d5449)
- **Message/date:** fix: apply memory limits after backend initialization — Deepesh J, 2026-12-08 16:09:19 UTC.
- **Files:** backend/daemon/server.go; frontend/src/ui/i18n/desktop-copy.test.ts; internal/app/app.go; internal/app/auth_startup_test.go; +36/−13.
- **Code changes:** Moves daemon ApplyFromFile out of the pre-engine startup section and into the point after the core engine has been created and assigned. Moves GUI applyMemoryLimitPreference similarly from after processlock acquisition to after core engine construction and Client setup. The code comments explain that database/core service initialization needs normal bootstrap headroom and that the saved preference should govern the running backend after readiness. Adds preserveGoMemoryLimit(t) in auth_startup_test.go, saving the process's prior debug.SetMemoryLimit(-1) value and restoring it with t.Cleanup. Adds assertions that successful backend startup sets a positive Go soft limit and failed engine construction leaves the default unlimited limit unchanged. It also fixes the locale placeholder test's TS7053 indexing error by assigning the locale table to a Readonly<Record<string,string>> view before indexing by a string.
- **Root cause/motivation:** Applying an aggressive heap limit before DB/core initialization can constrain bootstrap work and made it difficult to distinguish failed startup from a configured runtime. Tests also mutate a process-global Go runtime setting and must restore it between cases. The review run #311 additionally identified the locale test's strict-indexing type error.
- **Status:** **Startup timing correction, test isolation and TypeScript compile correction.**
- **Classification:** Go runtime policy; startup lifecycle; process-global test isolation; locale-test type safety.
- **Pros/cons:** Applies the preference only once the active backend is ready, and ensures tests do not leak a modified memory limit into later package tests. There is a trade-off: startup allocations occur before the configured limit takes effect, so the preference does not govern engine/bootstrap allocations. The setting is a Go soft heap target, not a process RSS cap or the still-unimplemented shared transient reservation budget.
- **Tests/validation:** Extends backend startup tests for positive limit after successful core initialization and unchanged limit after failed construction. The desktop-copy test's indexing is now explicitly typed. No result for this exact SHA is claimed from the commit; #316 records the batch CI state.
- **Follow-up:** #315 adds detached URL-run fencing and typed HTTP error codes; #316 records CI correction; #320 strengthens the startup/locale DOM assertions.

## Commit #315 — fence URL transfers detached by dashboard teardown and classify HTTP errors

- **SHA:** [a7eab7ed8187833df182ce49b4576d6f1a6f8508](https://github.com/silicon-valley-mafia/TDrive/commit/a7eab7ed8187833df182ce49b4576d6f1a6f8508)
- **Message/date:** U1: fence detached imports and classify download errors — Deepesh J, 2026-12-08 16:11:47 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and tests; frontend/src/modules/transfers.ts and transfers DOM tests; internal/app/app.go; internal/app/operation.go and tests; +137/−7.
- **Code changes:** Adds a stable ErrURLDownloadNotFound for HTTP 404/410 and maps HTTP 413 to ErrURLDownloadTooLarge. Maps URL timeout, blocked-address, not-found and too-large sentinels into stable operation codes deadline_exceeded, permission_denied, not_found and file_too_large. Filename sanitation now recognizes Windows superscript reserved device aliases COM¹/COM²/COM³ and LPT¹/LPT²/LPT³ in addition to ordinary numbered aliases. In transfers.ts, an active URL batch stores a transferId and cancelRequested state; dashboard teardown increments the generation, requests CancelUpload once for a detached active URL run, prevents recovery/new work from entering while that run is still unwinding, and on completion clears the stale aggregate direction/activity and wakes the newly created queue. Adds a DOM regression: teardown while an URL-import App promise is pending, confirm cancel, confirm recovery/direct work is fenced, then resolve the old call and verify a new URL item starts and its transfer state is released.
- **Root cause/motivation:** Leaving the dashboard unsubscribes transfer surfaces, but an active URL import promise and its upload-ID-zero events could continue in the background. That detached run could leave aggregate Activity state stuck, race a new dashboard queue, or let recovery work start while the old transfer still owns the backend upload slot. Separately, HTTP 404/410 were being mapped to generic operation_failed rather than not_found; Windows' documented superscript COM/LPT aliases were not being rejected.
- **Status:** **Transfer teardown fencing and typed URL error classification added.**
- **Classification:** Frontend transfer lifecycle; stale-generation isolation; HTTP operation taxonomy; Windows filename policy.
- **Pros/cons:** Cancels a detached URL run once and holds new recovery/queue admission until the old bridge promise settles, avoiding stale event attribution. Stable error codes improve UI handling and tests. The transfer gate depends on the old URL promise eventually settling; backend HTTP timeouts provide a bound, but a stalled App bridge could still hold new uploads until cancellation returns. The superscript alias table is based on Windows filename semantics and must remain aligned with any shared reserved-name helper.
- **Tests/validation:** Adds TestURLDownloaderMapsMissingHTTPResourcesToNotFound for 404 and 410, TestURLDownloaderMapsHTTP413ToTooLarge, TestSafeURLDownloadFilenamePrefixesWindowsSuperscriptDeviceNames, operation-code tests and a transfers DOM test for teardown/reattachment. The source AGENT-LOG says Go/Vitest were not run locally because no TDrive checkout/deps and the available Go 1.23.2 was below required 1.26.11. The commit carried [skip ci] during the reviewer F7 hold, so no CI pass is claimed.
- **Follow-up:** #316 records the CI state and corrected test failures; #317 removes unused custom temp-name helper; #319 refreshes all cache-notice labels when active locale changes.

## Commit #316 — record CI correction progress for the memory and URL lifecycle batch

- **SHA:** [20262c6e797db3c26d8e09bcb839faf7600cd193](https://github.com/silicon-valley-mafia/TDrive/commit/20262c6e797db3c26d8e09bcb839faf7600cd193)
- **Message/date:** docs: record R1 CI correction progress [skip ci] — Deepesh J, 2026-12-08 16:13:00 UTC.
- **Files:** .review/AGENT-LOG.md; 13 additions.
- **Code changes:** Records the reported failures from run 48097039728 and correction in #314: TypeScript locale indexing is fixed; the previous bare FAIL on race and Windows Wails was investigated by moving the global memory limit application until after engine construction and restoring the runtime limit in tests. Also states #313 restored os.CreateTemp in memory preference writer after the #306/#308 helper and records that #315 adds U1 URL error classification / detached import fencing.
- **Root cause/motivation:** Update the append-only agent log with what changed after a red CI run and avoid treating the first fixes as validated until the new workflow executes.
- **Status:** **Evidence/progress log only.** It contains no product source change.
- **Classification:** CI diagnosis; review checkpoint; implementation handover.
- **Pros/cons:** Links a global runtime-state test issue to the unexplained package-exit symptoms and records the fix. It is still based on source/reviewer analysis rather than a completed green run for the post-fix head.
- **Tests/validation:** Review log only [skip ci]. No passing job result is claimed for #313–#315 by this note.
- **Follow-up:** #317 removes the obsolete custom temp helper imports; #318 adds the missing German/Dutch translations; #320 improves notice scoping/runtime restoration assertions.

## Commit #317 — remove obsolete custom random temp-name helper

- **SHA:** [fd2cbf8b70d3f97af09777c7a6d4cabaec40abe9](https://github.com/silicon-valley-mafia/TDrive/commit/fd2cbf8b70d3f97af09777c7a6d4cabaec40abe9)
- **Message/date:** fix: remove obsolete memory preference temp helper [skip ci] — Deepesh J, 2026-12-08 16:15:15 UTC.
- **Files:** internal/app/memory_limit.go; 10 deletions.
- **Code changes:** Deletes randomMemoryPreferenceSuffix and removes crypto/rand/encoding/hex imports, now unused after #313 restored os.CreateTemp.
- **Root cause/motivation:** Remove dead code left behind by the pinned-root temp creation implementation that was reverted.
- **Status:** **Dead-code/import cleanup only.**
- **Classification:** Go cleanup; unused helper.
- **Pros/cons:** Removes the obsolete custom random suffix implementation and leaves standard library temp naming. No behavioral downside after the revert.
- **Tests/validation:** No tests changed; [skip ci] and no exact CI result attached.
- **Follow-up:** #318 translates the memory Max label into German and Dutch.

## Commit #318 — translate the memory Max label into German and Dutch

- **SHA:** [ec6214bbdc65f87e855b150acc1eefe6e8cc2c4f](https://github.com/silicon-valley-mafia/TDrive/commit/ec6214bbdc65f87e855b150acc1eefe6e8cc2c4f)
- **Message/date:** i18n: translate memory limit maximum in German and Dutch [skip ci] — Deepesh J, 2026-12-08 16:15:33 UTC.
- **Files:** frontend/src/ui/i18n/catalogs/desktop/de.json and nl.json; one replacement each.
- **Code changes:** Replaces the untranslated English “Maximum” value with German “Obergrenze” and Dutch “Bovengrens” while retaining the {maximum} placeholder and MiB unit.
- **Root cause/motivation:** The memory limit Settings labels were otherwise translated in those catalogs, but the Max label still used the English fallback.
- **Status:** **Two catalog-string corrections only.**
- **Classification:** Internationalization; translation completeness.
- **Pros/cons:** Completes the specific German and Dutch label without changing placeholders or UI behavior. No translation-quality review is recorded beyond the string edit.
- **Tests/validation:** No test change; [skip ci] and no workflow result claimed.
- **Follow-up:** #319 refreshes all cache-notice action labels when the active locale changes.

## Commit #319 — derive all cache-location notice labels from the active locale

- **SHA:** [a885dac5acef2ef8503e65169097ceccfa07cab2](https://github.com/silicon-valley-mafia/TDrive/commit/a885dac5acef2ef8503e65169097ceccfa07cab2)
- **Message/date:** fix: refresh cache notice labels with the active locale — Deepesh J, 2026-12-08 16:16:05 UTC.
- **Files:** frontend/src/ui/app/AppRoot.svelte and AppRoot.dom.test.ts; +36/−10.
- **Code changes:** Adds a derived cacheLocationNoticeLabels object keyed off $desktopLocale and routes notice title, dismiss aria-label, Details summary, Choose again, Use default location and Open Settings through those derived labels. Adds lang to the notice container using the active locale. Extends the existing Hindi locale-switch DOM test to verify each visible label and dismiss accessible name updates when the locale changes, rather than only checking the Open Settings button.
- **Root cause/motivation:** #232 had already made the notice body react to a locale change, but the actions/accessibility labels were still translated once and stored as static component text; after changing locale, body and controls could display different languages.
- **Status:** **Reactive locale consistency fix with expanded DOM test.**
- **Classification:** Svelte reactive localization; accessibility labels; DOM regression coverage.
- **Pros/cons:** Keeps all notice copy and action labels in the same active locale and adds the lang attribute for assistive technologies. Derived labels must be refreshed whenever new notice actions or accessible names are added.
- **Tests/validation:** Extends the Hindi locale-switch DOM test to check title, details, choose-again, use-default, Open Settings and dismiss label. [skip ci]; no exact post-fix CI result claimed.
- **Follow-up:** #320 scopes the notice-action selectors to the notice itself and corrects the runtime memory-limit restoration expectation in startup tests.

## Commit #320 — scope cache-notice action assertions and correct the restored Go runtime limit expectation

- **SHA:** [3f4be8b80689c6fee06f1c1bd0078d0eed1b2104](https://github.com/silicon-valley-mafia/TDrive/commit/3f4be8b80689c6fee06f1c1bd0078d0eed1b2104)
- **Message/date:** test: assert restored runtime limit and scoped notice actions — Deepesh J, 2026-12-08 16:18:15 UTC.
- **Files:** frontend/src/ui/app/AppRoot.dom.test.ts and internal/app/auth_startup_test.go; +5/−3.
- **Code changes:** Changes the Hindi cache-notice DOM test to first locate .cache-location-notice, then find its dismiss button and Open Settings action within that notice, avoiding accidental matches against unrelated page buttons. Corrects TestBackendConstructionFailureReleasesReadinessAndLock to expect debug.SetMemoryLimit(-1) to return the previous configured/unlimited value math.MaxInt64, rather than -1. The call sets the runtime limit to -1 (unlimited) and returns the prior limit; the test now asserts the restored process-global setting had not been changed by a failed backend startup.
- **Root cause/motivation:** The broader AppRoot component may contain other buttons with aria-label attributes; the previous selector was not scoped to the notice. The Go test misunderstood debug.SetMemoryLimit return semantics and expected the input argument rather than the old value.
- **Status:** **Test expectation/scope correction only.** Production memory-limit and locale behavior unchanged.
- **Classification:** DOM selector precision; Go runtime-global test assertion.
- **Pros/cons:** Makes both regressions assert the intended element/state. The debug.SetMemoryLimit assertion explicitly documents the API's previous-value return behavior, and the DOM test no longer risks unrelated controls satisfying the locator.
- **Tests/validation:** Updates one DOM test and one Go assertion. No run is associated with this commit; it was committed after the reviewer hold was lifted.
- **Follow-up:** Continue at #321; verify later CI results include the #314 global-memory-limit test restoration and the #315 dashboard teardown/detached import regression.



## Commit #321 — record R1-CI-2 findings from run 48102388719

- **SHA:** [5435ef0c9dc2d51ef899fb8167de08ad52f0c458](https://github.com/silicon-valley-mafia/TDrive/commit/5435ef0c9dc2d51ef899fb8167de08ad52f0c458)
- **Message/date:** review: R1-CI-2 notes from run 48102388719 [skip ci] — silicon-valley-mafia, 2026-12-08 16:19:41 UTC.
- **Files:** .review/REVIEW.md; 14 additions.
- **Code changes:** Reviewer records three remaining issues after run 48102388719. First, internal/app still exits with a bare package FAIL in the race job, with no named failing test, panic or failure output; the reviewer points out the same package passed under the targeted race job in PR #3 run 48088166739, so the cause is specific to this branch. Potential causes include tests that call Wails Quit or a process-fatal path in a goroutine. Second, auth_startup_test checks appliedLimit <= 0, which is ineffective because an unlimited Go memory target is MaxInt64 and positive; it should compare against the pre-test value. Third, another assertion hard-codes MaxInt64, which is invalid when CI/user environment has GOMEMLIMIT configured. The reviewer requests a diagnostic verbose race run of internal/app and says the next CI-triggering push should contain the corrections.
- **Root cause/motivation:** A silent race-test binary exit remained unexplained, and two memory-limit assertions did not correctly compare against the process's prior runtime state.
- **Status:** **Reviewer findings only.** No product code or tests changed in this commit.
- **Classification:** R1 test correctness; race diagnostics; runtime-global state preservation.
- **Pros/cons:** Correctly rejects a positive-only assertion and a hard-coded system default, and asks for a named failing test before speculating about the process exit. The potential Wails Quit/log.Fatal path is only a hypothesis; the review notes the source scan found no definitive cause.
- **Tests/validation:** Review-only [skip ci]. Run 48102388719 is the evidence source; its package job outcomes are described in #323 and #326. No local race run is claimed.
- **Follow-up:** #328 captures/restores the original Go memory limit; #329 isolates internal/app race tests in a separate verbose job so any repeat exit prints the test name and terminal output.

## Commit #322 — append direct proposal research findings and document the filename-policy deviation

- **SHA:** [4e9b7e3addf5d9ce10e98ac478b12868447472b4](https://github.com/silicon-valley-mafia/TDrive/commit/4e9b7e3addf5d9ce10e98ac478b12868447472b4)
- **Message/date:** D: record URL import research delta [skip ci] — Deepesh J, 2026-12-08 16:20:03 UTC.
- **Files:** .review/AGENT-LOG.md; 23 additions.
- **Code changes:** Corrects baseline/design timestamps append-only and records direct reading of the supplied security/reliability, verification-matrix and browser intake/drop/clipboard files. Reiterates U1 HTTP(S)-only behavior, userinfo rejection, resolved-IP/redirect validation, request/body timeouts, streamed-byte caps, private randomized cache staging, remote-name sanitation, logout transfer draining and no retry of unknown Telegram outcomes. It records an explicit design deviation: the proposal prefers app-generated opaque storage basenames with the remote name retained as display metadata, but U1 currently uses the sanitized remote filename as the physical staged basename because the existing uploader derives the Telegram filename from the local path. A strict opaque basename requires a separate trusted display-name parameter through UploadWithFailures. Also records the 20-item selection limit, 2 GB per-file cap, 1 GiB free-space reserve, sequential URL acquisition and missing aggregate U2 byte budget. Repeats the U3 payload priority and desktop WebView manual-test requirements.
- **Root cause/motivation:** Bring the implementation assessment into line with the actual supplied proposal and expose where implementation semantics diverge from the written target.
- **Status:** **Research/traceability log only.** No product code changed.
- **Classification:** Requirements traceability; filename/storage design deviation; resource-budget review; U3 research.
- **Pros/cons:** The explicit storage-name deviation avoids accidentally changing the uploaded filename while trying to make the staging filename opaque. It documents an interface constraint: the current uploader couples physical path basename and uploaded display name. It does not resolve that coupling.
- **Tests/validation:** Review log only [skip ci]; no application tests changed.
- **Follow-up:** A future API extension should pass trusted display metadata separately from the staging path before switching to opaque generated temp basenames. U2 also needs an aggregate byte quota, not just a per-file limit and sequential execution.

## Commit #323 — record R1 CI run 48102388719 and its follow-up

- **SHA:** [4aa12456a14110e082d0a12930406f35a926e990](https://github.com/silicon-valley-mafia/TDrive/commit/4aa12456a14110e082d0a12930406f35a926e990)
- **Message/date:** docs: record R1 CI follow-up and validation state [skip ci] — Deepesh J, 2026-12-08 16:20:10 UTC.
- **Files:** .review/AGENT-LOG.md; 46 additions.
- **Code changes:** Records the completion snapshot for run 48102388719 on head 0eb76fa. Tests/frontend failed two Vitest cases: German Memory Maximum still used the English fallback, and the AppRoot Hindi notice's Open Settings action did not reflect the selected locale. Static/vulnerability analysis failed U1000 for the unused randomMemoryPreferenceSuffix helper after the writer reverted to os.CreateTemp. Windows Wails failed TestBackendConstructionFailureReleasesReadinessAndLock; targeted race reached the same assertion before cancellation. Browser contracts, Android and generated bindings passed. The run was cancelled after later commits superseded the head; Linux, macOS, WebKit and iOS did not all complete.
- **Corrections described:** #317 removes the dead random helper; #318 translates German/Dutch memory maximum; #319 derives all notice labels from active locale; #320 scopes notice DOM selectors and changes the Go assertion to compare against a captured previous runtime limit. The log explains the debug.SetMemoryLimit API: negative input sets unlimited, while the function returns the prior limit.
- **Root cause/motivation:** Preserve run-48102388719 diagnostics and distinguish a real test assertion error from an application startup regression.
- **Status:** **Review/evidence log only.** The cited run was cancelled after supersession and is not an all-green final validation.
- **Classification:** CI follow-up; R1 test diagnosis; localization and lint cleanup handover.
- **Pros/cons:** Captures concrete failing tests and maps each to a targeted fix. It explicitly says no full run conclusion can be drawn from the cancelled workflow.
- **Tests/validation:** Review log only [skip ci]; job states are attributed to the source AGENT-LOG. The correction batch was validated only by the subsequent run 48104272784 snapshot in #326.
- **Follow-up:** #326 records the successful completed jobs on the next head; #328 makes the Go runtime setting preservation helper correct for pre-existing GOMEMLIMIT.

## Commit #324 — document Linux GTK3 interception of HTTP(S) URI-list drags

- **SHA:** [234885bbaa322cb4956c121a3d13c6561109a493](https://github.com/silicon-valley-mafia/TDrive/commit/234885bbaa322cb4956c121a3d13c6561109a493)
- **Message/date:** U3: document GTK3 URI-list interception [skip ci] — Deepesh J, 2026-12-08 16:27:12 UTC.
- **Files:** .review/AGENT-LOG.md; 11 additions.
- **Code changes:** Records a further source-level finding in Wails beta.22 GTK3: native GTK drag classification treats text/uri-list as a file drag; its drop callback requests that target, converts filesystem file:// URIs to local paths, then calls gtk_drag_finish(success) even if no local path was extracted. The alternate disable-DND handler also claims and completes URI-list drops. Toggling TDrive's SetFileDropEnabled(false) only stops the App from forwarding WindowFilesDropped paths after the native event and cannot undo GTK's earlier drag-target interception. A browser webpage drag containing HTTPS-only URI-list may therefore be consumed before the WebKit DOM drop handler receives it. A payload that also advertises text/html might be distinguishable, but depends on browser/GTK target types.
- **Root cause/motivation:** Determine whether a product-level file-drop toggle can bypass the native GTK3 interception discovered in earlier U3 source inspection.
- **Status:** **Research finding; Linux URL-only webpage drag remains a blocker/unresolved acceptance item.** A reviewer decision is needed on a scoped Wails beta.22 patch/fork versus an explicit paste/link fallback.
- **Classification:** Native GTK drag/drop interception; platform architecture; U3 requirement decision.
- **Pros/cons:** Shows why TDrive's app-level event forwarding cannot make GTK deliver a drop that native GTK already consumed. It distinguishes native file-manager drops from URL/HTML browser drops. It remains source inspection and requires an actual WebKitGTK/browser test before declaring exact payload behavior.
- **Tests/validation:** Review log only [skip ci]; no manual native Linux drop is claimed.
- **Follow-up:** Preserve ordinary file:// native path delivery while enabling HTTP(S)/HTML URL-only payloads if the reviewer authorizes a focused Wails fork/patch. Otherwise state the Linux URL-only limitation clearly.

## Commit #325 — record interim U1 run 48102973808 job progress

- **SHA:** [636e22ea524e127075eb9a371d3e898186299797](https://github.com/silicon-valley-mafia/TDrive/commit/636e22ea524e127075eb9a371d3e898186299797)
- **Message/date:** U1: record CI run 292 progress [skip ci] — Deepesh J, 2026-12-08 16:28:15 UTC.
- **Files:** .review/AGENT-LOG.md; 18 additions.
- **Code changes:** Records the interim job-state snapshot for run 48102973808 on the URL transfer-cancellation changes. Targeted race, browser frontend contracts, static/vulnerability analysis, generated bindings, Windows Wails, WebKit media contracts, Tests/frontend and Android were complete and successful. Linux Wails was still in progress; iOS was in progress; macOS Wails was queued. It explicitly says the run was not complete, so U1 remained open and no queued platform job is counted as a pass.
- **Root cause/motivation:** Preserve a timestamped job snapshot while remaining platform builds were still running.
- **Status:** **Interim CI log only.** The final state is not given by this commit.
- **Classification:** CI status evidence; platform validation tracking.
- **Pros/cons:** Distinguishes completed from in-progress/queued jobs. The count of seven passes in this snapshot is interim; #326 records a later, different run and should not be combined with it.
- **Tests/validation:** Review log only [skip ci]; statuses are from AGENT-LOG, not a new workflow run.
- **Follow-up:** #326 records run 48104272784 for the R1 correction head; #327 adds U2 progress-accounting findings.

## Commit #326 — record R1-CI-2 validation progress and remaining runtime-limit test requirements

- **SHA:** [8069f58bbba7bfe0aeb8ff27df0a3164f9d42d79](https://github.com/silicon-valley-mafia/TDrive/commit/8069f58bbba7bfe0aeb8ff27df0a3164f9d42d79)
- **Message/date:** docs: record R1 race and validation checkpoint [skip ci] — Deepesh J, 2026-12-08 16:29:33 UTC.
- **Files:** .review/AGENT-LOG.md; 28 additions.
- **Code changes:** Records interim run 48104272784 on head 3f4be8b. Tests/frontend including typecheck, lint, coverage, frontend build, Go tests and go vet passed. Targeted race passed and ended with the package result ok TDrive/internal/app 48.459s; Windows Wails, Android, browser contracts, static/vulnerability and generated bindings passed. Linux was still running; macOS Wails, iOS and WebKit were queued. It explicitly avoids a full-workflow conclusion. The reviewer asks for the memory-limit test helper to return the pre-existing GOMEMLIMIT, restore it immediately after observing it, and compare applied limits with that captured baseline rather than hard-coded MaxInt64. It also asks for internal/app race coverage to run separately with -v so any silent exit reports the last test.
- **Root cause/motivation:** Provide a validation snapshot after #314/#320 and improve the test harness to respect pre-existing runtime configuration and make any future silent race failure diagnosable.
- **Status:** **Progress log only.** The executed test/frontend/race/Windows groups are green on this snapshot; macOS/Linux/iOS/WebKit full matrix is incomplete.
- **Classification:** CI evidence; Go runtime test cleanup; race-test diagnostics.
- **Pros/cons:** Records a successful internal/app race result and makes clear it was not verbose enough to identify a final test if it were to recur. The test improvements requested in this log are implemented in #328/#329.
- **Tests/validation:** Review log only [skip ci]; job outcomes from AGENT-LOG. No local go test -race run claimed.
- **Follow-up:** #328 improves memory-limit baseline preservation; #329 separates internal/app race tests in verbose output.

## Commit #327 — identify U2 batch progress accounting and aggregate intake quota gaps

- **SHA:** [e43b0d97b81fe34fc09ec125c4f3a09c9db7b0f3](https://github.com/silicon-valley-mafia/TDrive/commit/e43b0d97b81fe34fc09ec125c4f3a09c9db7b0f3)
- **Message/date:** U2: record batch progress accounting findings [skip ci] — Deepesh J, 2026-12-08 16:31:25 UTC.
- **Files:** .review/AGENT-LOG.md; 16 additions.
- **Code changes:** Static review finds transfers.ts sends bytes = completed count + failure count and total = item count after URLs settle, but the notification system interprets them as byte quantities and monotonically accumulates them. During per-file progress the same aggregate transfer ID receives only the current file's received/total, not cumulative completed-plus-current bytes. The transfer renderer separately supports itemsDone/itemsTotal, but the URL batch runner never supplies those fields. An immediate 404 can display “1 B of 2 B”, and later progress can reset or understate cumulative bytes.
- **Root cause/motivation:** U2 uses one aggregate Activity row for sequential URL acquisitions but feeds a file count into byte fields and fails to preserve cumulative bytes across item boundaries.
- **Status:** **Bug-hunt finding only.** No product code or tests changed.
- **Classification:** Transfer Activity progress semantics; aggregate byte/file counters; U2 regression specification.
- **Pros/cons:** Gives concrete source references and the expected fix: cumulative completed bytes plus current received bytes; omit total unless a true batch byte total is known; provide itemsDone/itemsTotal for file count. Also notes U2 has no backend-enforced cumulative 8 GiB batch quota; serial downloads and 1 GiB reserve reduce simultaneous pressure but do not equal an aggregate limit.
- **Tests/validation:** Review log only [skip ci]. Calls for tests covering failure before progress and two differently sized sequential files. No test execution claimed.
- **Follow-up:** #330 adds paused-queue admission and queue-full findings; U2 needs coordinated progress, quota and backpressure corrections.

## Commit #328 — preserve an existing GOMEMLIMIT around startup tests

- **SHA:** [cb651825c2be7e480db074165cebda068231ca0c](https://github.com/silicon-valley-mafia/TDrive/commit/cb651825c2be7e480db074165cebda068231ca0c)
- **Message/date:** test: preserve pre-existing Go memory limit baseline [skip ci] — Deepesh J, 2026-12-08 16:31:41 UTC.
- **Files:** internal/app/auth_startup_test.go; 29 additions and 7 deletions.
- **Code changes:** Changes preserveGoMemoryLimit(t) to return the pre-existing Go memory limit. It reads it by calling debug.SetMemoryLimit(-1), immediately restores that value so an externally configured GOMEMLIMIT is not discarded, registers t.Cleanup restoration and returns the captured baseline. Adds TestPreserveGoMemoryLimitReturnsAndRestoresPreviousValue with an injected 256 MiB runtime limit. Successful backend startup now asserts the applied limit is positive and less than the captured baseline; failed backend construction asserts the runtime limit is unchanged from that exact baseline rather than hard-coded MaxInt64.
- **Root cause/motivation:** #321 identified a positive-only assertion that could never detect unlimited MaxInt64 and a hard-coded default that failed if CI/user environment set GOMEMLIMIT. The Go API returns the previous value, and a negative argument sets the target to unlimited; the helper must restore that previous value immediately.
- **Status:** **Test-harness correction.** Production memory-limit application is unchanged.
- **Classification:** Go runtime global-state test isolation; environment-aware assertions.
- **Pros/cons:** Preserves externally configured heap ceilings across tests and compares startup behavior against the actual baseline. The helper temporarily sets unlimited before restoring; it does so synchronously and restores on the same goroutine, but tests still need to avoid concurrent mutation of the process-wide memory target.
- **Tests/validation:** Adds TestPreserveGoMemoryLimitReturnsAndRestoresPreviousValue and updates successful/failed startup tests. [skip ci]; no workflow result claimed at this commit.
- **Follow-up:** #329 separates internal/app race diagnostics; next R1 CI should include these baseline tests.

## Commit #329 — isolate verbose internal/app race diagnostics in CI

- **SHA:** [94a661daa5debbcd275f73194099b8395aa2d7a9](https://github.com/silicon-valley-mafia/TDrive/commit/94a661daa5debbcd275f73194099b8395aa2d7a9)
- **Message/date:** ci: isolate verbose internal app race diagnostics [skip ci] — Deepesh J, 2026-12-08 16:31:59 UTC.
- **Files:** .github/workflows/ci.yml; 21 additions and 1 deletion.
- **Code changes:** Replaces one targeted race command over RACE_GO_PACKAGES with shell expansion. It parses configured patterns, expands ./internal/... via go list while excluding TDrive/internal/app, runs the rest of the targeted race packages normally, then runs go test -race -v -count=1 ./internal/app separately. This isolates app-package output so a future silent exit prints individual test names and terminal output.
- **Root cause/motivation:** #321/#326 identify a historical bare FAIL in the app race job with no failed assertion/panic and request one verbose run of internal/app while retaining race coverage for the other packages.
- **Status:** **CI diagnostic workflow change.** No product code change.
- **Classification:** GitHub Actions test strategy; race diagnostics; package isolation.
- **Pros/cons:** Preserves race coverage for the remaining packages and makes internal/app failures easier to locate. It assumes the shell runner supports arrays and process substitution, and the go list expansion excludes the exact internal/app package from the wildcard to avoid running it twice.
- **Tests/validation:** Workflow configuration only [skip ci]; no new race result attached to this commit.
- **Follow-up:** Verify the next CI-triggering run includes both non-app race packages and the verbose internal/app command.

## Commit #330 — identify paused-queue admission and queue-full error handling defects in U2

- **SHA:** [98fec6a0b6464cc145b25c860c463131e2e19705](https://github.com/silicon-valley-mafia/TDrive/commit/98fec6a0b6464cc145b25c860c463131e2e19705)
- **Message/date:** U2: record queue admission and backpressure findings [skip ci] — Deepesh J, 2026-12-08 16:33:04 UTC.
- **Files:** .review/AGENT-LOG.md; 16 additions.
- **Code changes:** Finds that the shared upload queue's canRun predicate does not include uploadsPaused. setUploadsPaused toggles the store after calling backend PauseUploads, but URL acquisition runs before UploadWithFailures enters the service pause gate. A URL batch queued while uploads are paused can therefore start downloading and stage bytes even though upload sending is paused. Also finds upload-queue.ts throws synchronously when ten batches are waiting, while enqueueUpload calls void queue.add without try/catch and withUploadSelection has only finally; the URL modal path can consequently raise an unhandled rejection and leave the user without an actionable queue-full notification or Activity state.
- **Root cause/motivation:** U2 reuses the normal upload queue but URL acquisition happens outside the backend upload service's pausable turn. It also assumes a rejected queue.add will surface to UI although the enqueue call is fire-and-forget.
- **Status:** **Bug-hunt findings only.** No product code changes.
- **Classification:** Queue admission/backpressure; paused-state semantics; error handling; U2 UX.
- **Pros/cons:** Supplies precise source locations and regression plan. Paused admission should hold a not-yet-started URL batch until resume, without restarting an already active acquisition; queue-full must be caught and shown without a ghost Activity. The missing aggregate 8 GiB backend quota remains a separate issue.
- **Tests/validation:** Review log only [skip ci]. Specifies tests for paused enqueue, active-item behavior during pause, eleventh-batch failure, no unhandled rejection, no ghost Activity and a clear notice. No test run claimed.
- **Follow-up:** U2 correction should cover aggregate progress, paused admission, queue-full behavior and cumulative byte budget before being considered robust.


## Commit #331 — qualify the URL-import pause finding as a product-contract question

- **SHA:** [629866da75eb6267d8a465ef5284be8e942277f8](https://github.com/silicon-valley-mafia/TDrive/commit/629866da75eb6267d8a465ef5284be8e942277f8)
- **Message/date:** U2: qualify upload pause boundary finding [skip ci] — Deepesh J, 2026-12-08 16:34:08 UTC.
- **Files:** .review/AGENT-LOG.md; five additions.
- **Code changes:** Corrects the previous U2 audit statement that a URL import starting acquisition while uploads are paused is necessarily a defect. The backend pause contract explicitly waits before interactive Telegram upload starts through awaitUploadTurn; URL acquisition is a distinct pre-upload stage. The log therefore retains “download while paused, then wait to send” versus “hold the entire URL import” as a behavior question requiring product confirmation, not an automatic code change. Queue-overflow error handling and aggregate progress remain concrete findings.
- **Root cause/motivation:** Avoid broadening Pause Uploads beyond its existing backend contract without confirming intended UX.
- **Status:** **Review qualification only.** No source code changed.
- **Classification:** Product-contract clarification; upload pause semantics; audit correction.
- **Pros/cons:** Prevents an unconfirmed behavioral change and makes the test intent precise. The UI/product owner still needs to choose whether pause gates acquisition or only upload transmission.
- **Tests/validation:** Agent-log-only [skip ci]. Proposes testing both the expected queued URL state and the pause/resume send boundary; no test execution claimed.
- **Follow-up:** Keep the queue-full rejection/unhandled-promise defect separate from the pause contract; do not conflate them.

## Commit #332 — record R1 baseline tests and the R2 aggregate-cache design

- **SHA:** [65ca17168047a5b9f279b963c69d1b6d3110a6b4](https://github.com/silicon-valley-mafia/TDrive/commit/65ca17168047a5b9f279b963c69d1b6d3110a6b4)
- **Message/date:** docs: record R1 baseline fixes and R2 cache design [skip ci] — Deepesh J, 2026-12-08 16:34:29 UTC.
- **Files:** .review/AGENT-LOG.md; 31 additions.
- **Code changes:** Adds a checkpoint documenting earlier R1-CI-2 changes: `preserveGoMemoryLimit(t)` now returns/restores the previous runtime limit, and the race workflow runs non-app internal packages normally plus `go test -race -v -count=1 ./internal/app` once. It records run 48104272784 on head 3f4be8b: tests/frontend, targeted race, Wails Windows, Android, static/vulnerability and generated bindings succeeded; macOS, iOS and WebKit were still queued at that snapshot, so no overall pass was claimed. It also records the R2 design: one Media Service-owned shared block LRU with a 64 MiB aggregate byte cap passed to all sessions (including thumbnail readers), with the process budget accounting for resident blocks. The individual Session.Close must not clear a Service-owned shared cache; Service shutdown owns that lifecycle.
- **Root cause/motivation:** Preserve the R1 baseline and establish a reviewable design before implementing cross-session media cache accounting.
- **Status:** **Documentation/design checkpoint only.**
- **Classification:** Review handover; CI evidence snapshot; memory-budget architecture.
- **Pros/cons:** Identifies the Media Service as the correct aggregate cache owner and explicitly calls for cross-session LRU, Service-only teardown, image no-read-ahead preservation, and budget accounting. The run snapshot is time-specific: three platform jobs were queued, not passed, when this note was authored.
- **Tests/validation:** No product test code changed. Run 48104272784 results are reported by the agent log, not independently retrievable from the current check-runs API; it explicitly leaves macOS/iOS/WebKit unverified at that snapshot. Local race execution was not claimed.
- **Follow-up:** #333 introduces the reservation primitive; #336 integrates the aggregate media cache and records the later CI-triggering batch.

## Commit #333 — add the process-wide transient memory reservation budget

- **SHA:** [2a0f03c14ca3e0cc349841f759d8bba32728033f](https://github.com/silicon-valley-mafia/TDrive/commit/2a0f03c14ca3e0cc349841f759d8bba32728033f)
- **Message/date:** feat: add process-wide memory reservation budget [skip ci] — Deepesh J, 2026-12-08 16:36:10 UTC.
- **Files:** backend/memorylimit/budget.go, budget_test.go and limit.go; 284 additions and 5 deletions.
- **Code changes:** Adds a mutex-protected Budget with a current byte ceiling, used-byte count, change notification channel, TryReserve (nonblocking) and Reserve (context-cancellable wait). Successful reservations return idempotent Reservation handles whose Release decrements usage exactly once and wakes waiters. Requests larger than the current total limit fail with ErrReservationTooLarge. SetLimit wakes waiters; lowering a limit below current usage leaves existing reservations valid and blocks new reservations until enough bytes are released. ProcessBudget exposes a singleton initialized to 70% of the desktop fallback memory, and memorylimit.Apply now updates both Go's runtime soft memory limit and the singleton budget to 70% of the validated effective limit; the remaining 30% is intentionally unreserved headroom for runtime metadata and allocations outside the admission system. Comments state the singleton is process-local and rely on processlock to prevent GUI/CLI daemon owning the same account data directory simultaneously.
- **Root cause/motivation:** A Go runtime soft memory target alone does not provide admission control to individual transient working sets. Concurrent consumers need to reserve their peak working-set estimate before allocating/decoding and release it when finished.
- **Status:** **Core reservation primitive added; consumer integration follows in #336 and #340.**
- **Classification:** Memory budgeting; concurrency; admission control; runtime-limit integration.
- **Pros/cons:** Centralizes a process-wide byte counter; provides wait/cancel/impossible-request semantics; wakes waiters on releases and limit changes; keeps reservations valid when the limit is reduced below current usage. Every successful consumer reservation must be released on all success, error, cancellation and close paths. The API tracks caller-supplied estimates rather than measuring actual allocations, and it cannot cover unmanaged WebView/mpv/native decoder memory. Process-local coordination depends on the separate GUI/daemon processlock invariant.
- **Tests/validation:** Adds tests for immediate admission/refusal, idempotent release, wait/cancellation, impossible requests, limit increase/decrease and a 96-worker stress loop proving recorded peak usage does not exceed the budget. Extends Apply tests to verify 70% mapping and no mutation for an invalid zero limit. Exact-SHA check-runs query returned zero runs; no test pass is claimed.
- **Follow-up:** #336 charges shared media range-cache residency against ProcessBudget; #340 reserves decoded pixel working sets for direct image display and previews.

## Commit #334 — record the interim iOS and macOS result for CI run 48102973808

- **SHA:** [510b83f540f29a5e56caec51464626eec2dd0a14](https://github.com/silicon-valley-mafia/TDrive/commit/510b83f540f29a5e56caec51464626eec2dd0a14)
- **Message/date:** U1: record iOS pass and macOS cancellation [skip ci] — Deepesh J, 2026-12-08 16:37:11 UTC.
- **Files:** .review/AGENT-LOG.md; 18 additions.
- **Code changes:** Records an interim run #292 snapshot: iOS simulator/device archive completed successfully; macOS Wails completed cancelled; Linux Wails remained in progress. Other completed jobs at that snapshot were successful.
- **Root cause/motivation:** Separate a successful iOS result from the macOS cancellation rather than treating the platform matrix as uniformly green.
- **Status:** **CI evidence note only.**
- **Classification:** CI status bookkeeping; platform verification.
- **Pros/cons:** Makes clear that iOS success does not establish macOS Wails success. The snapshot was incomplete and later superseded by #335.
- **Tests/validation:** No product code/test changes. Run 48102973808 is agent-log-reported; this commit does not claim an overall pass.
- **Follow-up:** #335 records the final outcomes for all jobs in run #292; #337 records a reviewer requeue of the cancelled macOS job.

## Commit #335 — record final job outcomes for CI run 48102973808

- **SHA:** [d3fc60224f4ff56225ec3981ce05f2bb1f988c22](https://github.com/silicon-valley-mafia/TDrive/commit/d3fc60224f4ff56225ec3981ce05f2bb1f988c22)
- **Message/date:** U1: record CI run 292 final results [skip ci] — Deepesh J, 2026-12-08 16:39:42 UTC.
- **Files:** .review/AGENT-LOG.md; 20 additions.
- **Code changes:** Records the final job matrix for run 48102973808 on head a7eab7ed8187833df182ce49b4576d6f1a6f8508. Passed: targeted race, browser contracts, static/vulnerability, generated bindings, Wails Windows, WebKit media, tests/frontend build, Wails Linux, Android and iOS. The macOS Wails build was cancelled; Windows Store sideload was skipped by draft-PR conditions. Overall conclusion is failure because the macOS job was cancelled, with no other executed job failure reported.
- **Root cause/motivation:** Close the earlier interim snapshot and accurately state the final per-job results.
- **Status:** **Agent-log CI record only.** U1 is not declared complete because macOS is unverified.
- **Classification:** CI bookkeeping; cross-platform verification.
- **Pros/cons:** Correctly distinguishes passed jobs, cancelled macOS and conditionally skipped Store packaging. The workflow run is historical evidence on a7eab7ed, not validation of subsequent #333/#336/#340 changes.
- **Tests/validation:** Run 48102973808 agent-log report: 10 listed jobs passed, macOS cancelled, Windows Store skipped. Current exact commit check-runs query returned zero runs; the result is not independently re-fetched here.
- **Follow-up:** #337 says the reviewer re-queued only the cancelled macOS job; #338 records the separate R2 integration run 48108843535.

## Commit #336 — share media range blocks across sessions and charge them to the process budget

- **SHA:** [d682179c583f28a657a54661be5377cea55ba74f](https://github.com/silicon-valley-mafia/TDrive/commit/d682179c583f28a657a54661be5377cea55ba74f)
- **Message/date:** feat: share and budget media range cache — Deepesh J, 2026-12-08 16:40:15 UTC.
- **Files:** backend/media/cache.go, cache_test.go, raw_drive.go, service.go, session.go, session_cache_test.go; backend/memorylimit/budget.go, budget_test.go and limit_test.go; 245 additions and 33 deletions.
- **Code changes:** Adds newBudgetedBlockCache(maxBytes, budget), stores a Reservation handle with each resident block, and releases that reservation on LRU eviction, replacement and clear. A cache with a budget attempts TryReserve before retaining a block; if admission fails, it evicts its own LRU and retries, and declines to retain the block if transient reservations still consume the budget. `clear()` closes the cache, evicts all residents/releases reservations and rejects later puts. Media Service now owns one shared 64 MiB range cache backed by ProcessBudget and passes it to both ordinary and raw-drive sessions; all sessions in that Service therefore share one LRU rather than each owning a separate 64/8 MiB instance. Session playback and thumbnail readers still receive the same RangeCache. Standalone sessions without a supplied cache keep their previous private cache limits; image sessions retain zero read-ahead. Service.Close closes the server/sessions and then clears the shared cache.
- **Additional budget fix:** TryReserve and Reserve now explicitly guard `used > limit` before subtracting unsigned values, preventing underflow after a lowered limit leaves existing reservations temporarily above the new ceiling. Adds a test that new requests remain blocked until usage falls below the lowered limit.
- **Root cause/motivation:** Per-session cache caps allowed aggregate resident media blocks to scale with the number of simultaneous sessions and were not accounted for by the process transient-memory budget.
- **Status:** **Aggregate media-cache integration added.**
- **Classification:** Shared media cache; process memory accounting; cross-session LRU; Service-owned lifetime.
- **Pros/cons:** Applies one 64 MiB cap across sessions within a Media Service and charges retained blocks to the global budget. The cache yields residency to admitted transient work instead of exceeding the budget. Reservations depend on explicit release and the Service shutdown order; a forgotten release or a Session.Close clearing the shared cache would corrupt ownership, so the code keeps cache clear at Service level only. Cache `put` holds the cache mutex while attempting budget admission/eviction; the budget has no callbacks into the cache, so no reverse lock path was introduced. The estimate accounts resident byte slices, not Go map/list/object overhead or unmanaged decoders.
- **Tests/validation:** Adds tests for aggregate LRU order across two logical sessions, cache eviction when transient work reserves the remaining budget, reservation release and rejection of puts after clear, and sessions reusing the same supplied cache. Extends budget tests for lowering the limit below current usage and image/runtime Apply tests. Run 48108843535 was recorded in #338 as created on this commit: at the 16:42 UTC snapshot Generated bindings, Android, race, static, Windows, Tests/frontend, Linux and Browser jobs were in progress; macOS, iOS and WebKit queued. The current API could not retrieve that run (404) and exact-SHA check-runs returned zero; no completed pass is claimed.
- **Follow-up:** Verify the full run matrix on an exact later head; #338 documents the design/test review and CI snapshot, and #340 extends pixel reservations to image viewing.

## Commit #337 — reviewer re-queues the cancelled macOS job for U1

- **SHA:** [7e1647cceaf8e690447ee0bf08eec78896a53074](https://github.com/silicon-valley-mafia/TDrive/commit/7e1647cceaf8e690447ee0bf08eec78896a53074)
- **Message/date:** review: F6 note, macOS job re-queued on run 48102973808 [skip ci] — silicon-valley-mafia, 2026-12-08 16:40:10 UTC.
- **Files:** .review/REVIEW.md; one addition.
- **Code changes:** Reviewer records that run 48102973808 passed race, tests, static, bindings, browser contracts, WebKit, Linux, Windows, Android and iOS; only Wails macOS was cancelled. The reviewer re-queued only that job on the same run and says no new commit/push is needed for F6; if the job passes, the platform gate can close.
- **Root cause/motivation:** The macOS runner was queueing/cancelling repeatedly; a cancelled job is not evidence of successful platform support.
- **Status:** **Reviewer action recorded; macOS result remained pending at this commit.**
- **Classification:** Reviewer directive; CI retry/verification; platform gate.
- **Pros/cons:** Avoids an unnecessary code change to settle a platform-only CI result and correctly preserves the distinction between cancellation and pass. The commit does not contain the eventual re-run conclusion.
- **Tests/validation:** Review-only [skip ci]. The note says the reviewer re-queued the failed/cancelled job; no outcome is included here.
- **Follow-up:** Later U1 status must show the actual macOS job conclusion before marking the platform gate complete.

## Commit #338 — record R2 aggregate media-cache implementation and run 48108843535

- **SHA:** [4266234d0372767501a1dcef5e3ccfa40198fbbe](https://github.com/silicon-valley-mafia/TDrive/commit/4266234d0372767501a1dcef5e3ccfa40198fbbe)
- **Message/date:** docs: record R2 aggregate media cache implementation [skip ci] — Deepesh J, 2026-12-08 16:42:18 UTC.
- **Files:** .review/AGENT-LOG.md; 39 additions and one deletion.
- **Code changes:** Appends a detailed handover for #336: one 64 MiB Service-owned range cache across standard/raw-drive sessions; per-block ProcessBudget reservations; LRU release on replacement/eviction/service close; cache declining to retain blocks while transient allocations occupy budget; lower-limit underflow guard; tests for cross-session LRU, transient displacement, service-close release and session reuse. Records the review checklist for same-cache playback/thumbnails, image no-read-ahead, concurrent sessions/close, oversized entries, cross-account service boundaries and lock ordering.
- **CI snapshot:** Reports run 48108843535 created on head d682179c. At the 16:42 UTC poll, Generated bindings, Android, targeted race, static/vulnerability, Windows, Tests/frontend, Linux and Browser contracts were in progress; WebKit, macOS and iOS were queued. No completed failure was reported at that poll, but no job was counted passed until completed. No manual dispatch/rerun was claimed.
- **Root cause/motivation:** Preserve implementation details and the CI-triggering batch's state in the append-only source handover.
- **Status:** **Review/CI log only.** No product source changes.
- **Classification:** Implementation audit; memory accounting test inventory; CI state snapshot.
- **Pros/cons:** Keeps detailed test and lifecycle reasoning available for the next reviewer. The snapshot is only a point-in-time state and cannot substitute for final job outcomes; direct Actions lookup for run 48108843535 returned 404 in this audit.
- **Tests/validation:** No test changes. Current exact-SHA check-runs query for this documentation commit returned zero.
- **Follow-up:** Preserve the final per-job result for run 48108843535 on the tested head; do not infer green from the 16:42 in-progress snapshot.

## Commit #339 — identify Azure WireServer as an additional SSRF-blocked destination

- **SHA:** [cb175db3cf943961001c8db6e179ae29c38bbac1](https://github.com/silicon-valley-mafia/TDrive/commit/cb175db3cf943961001c8db6e179ae29c38bbac1)
- **Message/date:** U1: record Azure WireServer SSRF address [skip ci] — Deepesh J, 2026-12-08 16:45:09 UTC.
- **Files:** .review/AGENT-LOG.md; 13 additions.
- **Code changes:** Records a source-level bug-hunt finding: the URL import policy checks private, link-local, special-purpose and other blocked address ranges, but does not block 168.63.129.16. The log reports that Go's IsGlobalUnicast treats this literal as global unicast and the current prefix list does not contain it. It requires adding 168.63.129.16/32 to the blocked prefix policy, direct-IP tests, and a fake-resolver/dial-time test proving a hostname resolving to this address is rejected before connection. It states this can be reached by a TDrive instance running inside Azure, where the platform virtual IP provides WireServer services.
- **Root cause/motivation:** Cloud platform endpoints may be classified as global-unicast even though they are internal infrastructure/metadata services from the perspective of an application running inside that cloud. A generic RFC/IP classification alone is not sufficient for SSRF policy.
- **Status:** **Security defect finding only.** No product code changed in this commit; the required block/test is follow-up work.
- **Classification:** SSRF policy gap; cloud-platform infrastructure endpoint; security bug-hunt.
- **Pros/cons:** Adds a specific cloud destination missing from the deny policy and proposes both literal-address and DNS/dial-time tests. Blocking this address is appropriate for an SSRF download service running inside Azure, but the deny rule should be documented as an Azure platform-specific exception so it is not misrepresented as an IANA special-purpose range.
- **Tests/validation:** Review log only [skip ci], no tests executed. Microsoft's current documentation identifies 168.63.129.16 as the Azure WireServer/platform virtual IP and lists WireServer alongside IMDS as an Azure VM infrastructure endpoint involved in metadata and credential bootstrapping: [Metadata Security Protocol](https://learn.microsoft.com/en-us/azure/virtual-machines/metadata-security-protocol/overview) and [Azure IP address 168.63.129.16 overview](https://learn.microsoft.com/azure/virtual-network/what-is-ip-address-168-63-129-16). Exact-SHA check-runs query returned zero.
- **Follow-up:** Add the /32 deny, unit policy assertion, and resolver/dial-time regression; verify equivalent protection in every downloader/helper egress path.

## Commit #340 — reserve decoded-pixel memory for direct images and resized previews

- **SHA:** [220f142527467abc4227ed4c39d4f50c5741b14d](https://github.com/silicon-valley-mafia/TDrive/commit/220f142527467abc4227ed4c39d4f50c5741b14d)
- **Message/date:** feat: reserve memory for direct image display — Deepesh J, 2026-12-08 16:47:44 UTC.
- **Files:** backend/media/image_admission.go, image_preview.go, image_preview_test.go, session.go and types.go; 113 additions and 23 deletions.
- **Code changes:** admitImage now returns the estimated decoded-pixel footprint as well as MIME type. `imagePixelReservationBytes` validates positive dimensions and checks uint64 overflow before estimating width×height×4 bytes. For direct display, admitViewerImage tries ProcessBudget.TryReserve for that footprint and stores the Reservation on the Session before publishing the session. If direct display is too large or cannot reserve memory and preview substitution is allowed, it obtains a bounded resized JPEG preview, validates its metadata and decoded footprint, then reserves the preview pixel bytes before publishing. If preview admission fails, the raw preview bytes are cleared. If the request context is cancelled before publication, the reservation is released and preview bytes cleared. Session.Close detaches and releases the image reservation and clears the preview bytes. Adds ErrImageMemoryBudget to distinguish memory pressure from dimension/format invalidity.
- **Root cause/motivation:** The process memory budget and range-cache reservations do not account for the large decoded pixel array required when a direct image is displayed. A dimension-safe image can still exceed remaining transient memory even if it is below the configured maximum pixel count.
- **Status:** **Image-viewer admission accounting added.**
- **Classification:** Decoded image memory estimation; process budget; bounded fallback; session lifecycle.
- **Pros/cons:** Reserves a conservative 4-byte-per-pixel estimate before allowing direct display, and permits a smaller preview to consume a smaller reservation when original display cannot fit. The reservation lifetime is tied to the viewing Session and released on Close. The estimate is an accounting model; it does not guarantee exact native/WebView/decoder memory usage. The raw preview's compressed bytes are bounded by the existing preview maximum but are acquired before the decoded-pixel reservation. All close/cancellation/error paths must preserve the reservation/byte-buffer release order.
- **Tests/validation:** Adds TestDirectImageBudgetPressureFallsBackToReservedPreview. The test lowers the process budget, confirms a 100×100 image (40,000 estimated decoded bytes) falls back to an 8×8 JPEG preview (256 estimated bytes), verifies a session reservation exists, closes the session and service, and checks preview/cache reservations are released. Exact-SHA check-runs query returned zero runs; no CI pass is claimed.
- **Follow-up:** Confirm CI/race behavior for concurrent image opens, preview cancellation and session close; ensure the Azure WireServer U1 finding from #339 is implemented and tested separately.


## Commit #341 — record IPv6 special-purpose SSRF policy gaps

- **SHA:** [c9dd7fc734f1e4bf952efe53153c0f3f478d3a00](https://github.com/silicon-valley-mafia/TDrive/commit/c9dd7fc734f1e4bf952efe53153c0f3f478d3a00)
- **Message/date:** U1: record IPv6 special-purpose SSRF gaps [skip ci] — Deepesh J, 2026-12-08 16:48:40 UTC.
- **Files:** .review/AGENT-LOG.md; 13 additions.
- **Code changes:** Adds a source-level U1 finding comparing publicInternetIP to IANA's IPv6 special-purpose registries and Go's netip classification. The log identifies cases that IsGlobalUnicast may accept despite being non-destination/non-forwardable or reserved: 3fff::/20, 3ffe::/16, 5f00::/16, 100::/64, local-use NAT64 64:ff9b:1::/48, and 6to4 2002::/16. It also distinguishes well-known NAT64 64:ff9b::/96: this prefix is globally reachable, so rejecting it wholesale would break IPv6-only public downloads; instead the embedded IPv4 address should be extracted and checked against the existing IPv4 policy. The log notes that 2001::/23 already covers several other special assignments.
- **Root cause/motivation:** A hand-maintained IPv6 deny list and a generic IsGlobalUnicast test can leave globally classified translation or special-purpose prefixes able to reach non-public destinations.
- **Status:** **Security finding / proposed fix only.** No application source changed.
- **Classification:** SSRF policy review; IPv6 special-purpose and transition-address analysis.
- **Pros/cons:** Identifies both bypasses and a compatibility trap: local-use NAT64 and 6to4 must be blocked, but well-known NAT64 should remain usable only after validating the embedded IPv4 destination. Requires checking behavior under the pinned CI Go version.
- **Tests/validation:** Agent-log-only [skip ci]. Proposes table-driven blocked-address cases, private NAT64 rejection, public NAT64 acceptance and resolver/dial-time checks. No tests run here.
- **Follow-up:** #348 implements the revised IPv4/IPv6 policy and regression matrix.

## Commit #342 — reserve process memory for thumbnail decode surfaces

- **SHA:** [496528d6fc8d51fbafd67e46d5f7fb8888f998dc](https://github.com/silicon-valley-mafia/TDrive/commit/496528d6fc8d51fbafd67e46d5f7fb8888f998dc)
- **Message/date:** feat: reserve thumbnail decode surfaces [skip ci] — Deepesh J, 2026-12-08 16:50:06 UTC.
- **Files:** backend/thumbnail/generate.go and generate_test.go; 68 additions and one deletion.
- **Code changes:** Before full image.Decode, Generate validates positive DecodeConfig dimensions, uses division-based max-pixel checking to avoid multiplication overflow, checks width×height×4 for uint64 overflow, and calls ProcessBudget.TryReserve for the estimated RGBA decode surface. If the reservation cannot be admitted it returns ErrMemoryBudgetExceeded without running the full decode. A successful reservation is released with defer after the decode/resize finishes.
- **Root cause/motivation:** Thumbnail generation may decode a large source image to a full RGBA surface even though the produced thumbnail is small. The image pixel/dimension limit alone does not account for remaining process memory.
- **Status:** **Thumbnail decode admission integrated with ProcessBudget.**
- **Classification:** Image decode memory reservation; thumbnail safety; overflow-resistant size calculation.
- **Pros/cons:** Reserves the estimated RGBA surface before full decode, and releases it on both success and error. The estimate covers the main decoded surface, not every decoder temporary, source byte slice or thumbnail output allocation. Under pressure thumbnail creation now returns an explicit error rather than trying to decode without admission.
- **Tests/validation:** Adds tests for refusing an image whose estimated surface exceeds the budget and for releasing a reservation after decode failure and success. Tests use synthetic PNG headers to ensure refusal happens after DecodeConfig but before full decode. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #343 applies the same surface reservation to external image sessions; #342's reservation is transient to Generate rather than retained for the returned thumbnail bytes.

## Commit #343 — reserve decode surfaces for externally sourced image sessions

- **SHA:** [38fa785d29cdeb174fd09a4fcb19d2f15bef6704](https://github.com/silicon-valley-mafia/TDrive/commit/38fa785d29cdeb174fd09a4fcb19d2f15bef6704)
- **Message/date:** fix: reserve external image decode surfaces [skip ci] — Deepesh J, 2026-12-08 16:51:52 UTC.
- **Files:** backend/media/external.go and external_access_test.go; 60 additions and one deletion.
- **Code changes:** OpenExternal now receives the pixel-byte estimate from admitImage for image media and attempts ProcessBudget.TryReserve before publishing the session. If admission fails it closes the newly created session and returns ErrImageMemoryBudget. On success it stores imageReservation on the Session, sets MIME type and then publishes. If publication fails, session.Close releases the reservation. Non-image external media is unchanged.
- **Root cause/motivation:** #340 reserved decoded image pixels for ordinary image opens, but the external Telegram/image source path bypassed that reservation and could publish a decode-heavy session without budget admission.
- **Status:** **External image admission brought under the same process budget.**
- **Classification:** External media; decoded-pixel reservation; session cleanup.
- **Pros/cons:** Closes the separate external-image path and reuses Session.Close for reservation release on failed admission/publication and normal close. Unlike the ordinary viewer path, this external path does not attempt a resized-preview fallback when the reservation fails; it rejects the open. This may be intentional because the external source has a different trust/provenance contract, but the UX should distinguish memory pressure from content invalidity.
- **Tests/validation:** Adds TestOpenExternalImageHoldsAndReleasesDecodeReservation, verifying the reservation while open, release on CloseSession and final process-budget cleanup when the Service closes. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #344 reserves source and output working memory for fMP4/HLS segment assembly.

## Commit #344 — cap fMP4 segments and add budget-owned streaming segment results

- **SHA:** [b458d1c9cab80fa6ca95e105155890758414f074](https://github.com/silicon-valley-mafia/TDrive/commit/b458d1c9cab80fa6ca95e105155890758414f074)
- **Message/date:** feat: cap and budget fMP4 media segments — Deepesh J, 2026-12-08 16:55:01 UTC.
- **Files:** backend/media/hls.go; backend/media/remux/fmp4.go, fmp4_test.go and stream.go; 245 additions and 9 deletions.
- **Code changes:** Adds a 64 MiB maxMediaSegmentBytes ceiling, fixed/per-sample overhead estimate and ErrSegmentTooLarge/ErrMemoryBudgetExceeded. estimateMediaSegmentBytes sums sample payload bytes with overflow checks, per-sample overhead and fixed box overhead; rejects samples beyond the MP4 32-bit sample-size field and estimated segments above the hard cap. `limitedSegmentBuffer.Write` refuses any write that would exceed the admitted output limit. Adds EncodedSegment with Data and Reservation handles, and a one-shot Release. MediaSegmentBudgeted reserves estimated output bytes; Stream.SegmentBudgeted first validates the source range size, reserves the source cluster before `file.Samples`, then passes the source reservation into the muxer. HLS handler switches to SegmentBudgeted and defers Release until after `writeHLS` has consumed the bytes. HTTP errors map oversized segments to 413 and memory pressure to 503. Historical `MediaSegment`/`Stream.Segment` wrappers still return plain byte slices and defer Release internally.
- **Root cause/motivation:** HLS remuxing can read a large source cluster, build sample structures and allocate a separate encoded output buffer; previously these allocations had no explicit hard ceiling or process-budget reservation.
- **Status:** **Initial bounded/budgeted fMP4 streaming path added.** Range-bound validation and compile follow-ups are #346/#347.
- **Classification:** fMP4 remux; HLS streaming; source/output memory admission; request-level error mapping.
- **Pros/cons:** Hard output cap and pre-read range reservation reduce unbounded remux memory. The production HLS route retains the EncodedSegment reservation through response writing and releases it afterward. Two accounting questions remain: (1) the legacy byte-slice wrappers release the reservation before the returned slice is consumed, so they should not be used as long-lived/streaming production results; (2) mediaSegmentBudgeted adds only `max(estimatedOutputBytes - sourceBytes, 0)` to the retained source reservation, which charges roughly max(source, output), not source+output. The `samples` and output buffer appear to coexist during muxing, so confirm whether source bytes are already accounted elsewhere/shared or whether peak memory is under-reserved. The estimator's conservative box overhead and limited writer protect the encoded buffer but do not replace a measured peak allocation test.
- **Tests/validation:** Adds remux tests for estimator cap/overhead, holding the reservation until explicit Release, refusal when output cannot fit, and writer growth limit. HLS path now defers release to completion of response write. Exact-SHA check-runs query returned zero runs; no test pass claimed.
- **Follow-up:** #345/#347 fix test imports; #346 validates source ranges. Audit every production call site to ensure it uses the budget-owning API and settle the source+output peak accounting question.

## Commit #345 — import errors in the new fMP4 budget tests

- **SHA:** [8df0de20924b9f0652018dc649734f7e5ca9e266](https://github.com/silicon-valley-mafia/TDrive/commit/8df0de20924b9f0652018dc649734f7e5ca9e266)
- **Message/date:** fix: import errors in fMP4 budget tests [skip ci] — Deepesh J, 2026-12-08 16:56:37 UTC.
- **Files:** backend/media/remux/fmp4_test.go; one import addition.
- **Code changes:** Adds the standard-library errors import required by tests that use errors.Is for ErrSegmentTooLarge and ErrMemoryBudgetExceeded.
- **Root cause/motivation:** #344 added new tests referring to errors.Is but omitted the import.
- **Status:** **Test compile correction only.** No production behavior change.
- **Classification:** Go test import/build fix.
- **Pros/cons:** Minimal compile fix; the preceding test patch was not compile-clean until this change.
- **Tests/validation:** No test logic changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #346 replaces loose integer source-range size handling with a validated Range helper.

## Commit #346 — validate fMP4 source range bounds and length before reserving/reading

- **SHA:** [a2456eb34bcdac563e79118864da41b2fbeb2cda](https://github.com/silicon-valley-mafia/TDrive/commit/a2456eb34bcdac563e79118864da41b2fbeb2cda)
- **Message/date:** fix: validate fMP4 source range sizes [skip ci] — Deepesh J, 2026-12-08 16:57:48 UTC.
- **Files:** backend/media/remux/stream.go and stream_test.go; 45 additions and 3 deletions.
- **Code changes:** Replaces direct plan.Bytes checks with segmentRangeBytes(Range). It rejects negative Start, End<=Start, and lengths above maxMediaSegmentBytes, and returns the validated unsigned length used for budget reservation. This ensures invalid or reversed ranges are rejected before the source reservation and read path.
- **Root cause/motivation:** A raw byte-count field loses the range's start/end semantics and can hide empty/reversed/negative source spans; source cluster planning must be validated before it allocates or reserves based on the range.
- **Status:** **Range validation and tests added.**
- **Classification:** fMP4 source-range validation; memory admission boundary.
- **Pros/cons:** Makes the allowed range domain explicit and caps input cluster bytes to the segment maximum. The subtraction is safe because Start is required nonnegative and End strictly greater. The helper's invalid-range condition is reported using ErrSegmentTooLarge, which conflates malformed range metadata with a legitimate over-cap segment; callers may eventually want a distinct invalid-range error.
- **Tests/validation:** Adds TestSegmentRangeBytesValidatesBoundsAndCap for valid, empty, reversed, negative-start and over-cap ranges. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #347 fixes the test import; #348 implements IPv4/IPv6 SSRF policy changes from #339/#341.

## Commit #347 — import errors for fMP4 source-range tests

- **SHA:** [9853ad821d5f1a8b95b5b909720cbf6552af9f25](https://github.com/silicon-valley-mafia/TDrive/commit/9853ad821d5f1a8b95b5b909720cbf6552af9f25)
- **Message/date:** test: import errors for remux range assertions [skip ci] — Deepesh J, 2026-12-08 16:59:02 UTC.
- **Files:** backend/media/remux/stream_test.go; one import addition.
- **Code changes:** Adds the errors import used by TestSegmentRangeBytesValidatesBoundsAndCap to assert errors.Is(err, ErrSegmentTooLarge).
- **Root cause/motivation:** #346 added errors.Is assertions without importing errors.
- **Status:** **Test compile correction only.** No production behavior change.
- **Classification:** Go test import/build fix.
- **Tests/validation:** No test logic changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #348 is the substantive URL-download destination policy correction.

## Commit #348 — harden IPv4/IPv6 destination policy and close Azure/NAT64/transition SSRF gaps

- **SHA:** [75da4a2b82ded682665660d5e797974ec2bf6a1a](https://github.com/silicon-valley-mafia/TDrive/commit/75da4a2b82ded682665660d5e797974ec2bf6a1a)
- **Message/date:** U1: harden IPv4 and IPv6 destination policy — Deepesh J, 2026-12-08 16:59:12 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and url_download_test.go; 114 additions and 11 deletions.
- **Code changes:** Splits destination policy into publicInternetIPv4 and publicInternetIP. IPv6 must now be inside 2000::/3 and pass global-unicast/private/loopback/link-local/multicast/unspecified checks. Explicitly blocks 6to4 2002::/16 and IANA reserved subranges 2d00::/8, 2e00::/7 and 3000::/4, while existing 2001::/23, documentation and other special blocks remain. Well-known NAT64 64:ff9b::/96 is special-cased: its final 32-bit IPv4 address is extracted and passed through publicInternetIPv4. Local-use NAT64 (64:ff9b:1::/48) and all other non-global prefixes are rejected by the IPv6 gate. IPv4 policy adds Azure WireServer 168.63.129.16/32 to the blocked list. Resolver/dial tests now include direct Azure, IPv6 discard-only, 6bone, documentation, SRv6, 6to4 with private embedded address, private NAT64, local-use NAT64, and reserved IPv6 subranges; the dial-time test asserts the override is never called for blocked answers. A new test confirms a public well-known NAT64 destination embedding 8.8.8.8 remains downloadable.
- **Root cause/motivation:** Implements the two SSRF defects raised in #339 and #341: Azure platform WireServer was treated as public and several IPv6 special/transition address encodings could bypass the manual policy or embed a private IPv4 target.
- **Status:** **Production SSRF policy correction plus direct/dial-time regressions.**
- **Classification:** URL downloader SSRF; IPv4/IPv6 classification; NAT64/6to4 policy.
- **Pros/cons:** Closes the Azure literal/DNS, 6to4 embedded-private and well-known NAT64 private-destination bypass paths while retaining standard NAT64 to public IPv4. Explicitly gates native IPv6 to 2000::/3 and handles reserved subranges. The policy is a manually maintained set of address-space rules and should be reviewed as IANA assignments evolve; the test comment/source log says behavior should be checked under the pinned Go toolchain. IPv4-mapped forms are unmapped before classification. The change applies to the primary URL downloader; verify any independent helper/proxy egress validators use the same function/policy.
- **Tests/validation:** Extends TestPublicInternetIPPolicy, TestURLDownloaderRejectsUnsafeDNSAnswersAtDial and adds TestURLDownloaderAllowsPublicWellKnownNAT64Destination. Agent-log says local Go testing was unavailable because the checkout required Go 1.26.11 while local was Go 1.23.2. It says this unsuppressed U1 code commit was intended to trigger the next CI batch; current exact-SHA check-runs query returned zero runs, so no CI pass is claimed.
- **Follow-up:** Confirm the new SSRF suite under the pinned Go toolchain and replicate the destination policy in any helper-tool proxy that does not share URLDownloader's resolver/dial path.

## Commit #349 — add test-first coverage for optional photo snapshot budget admission

- **SHA:** [bc2ad26c680fd6ec715dd5148dc46727dae4ad54](https://github.com/silicon-valley-mafia/TDrive/commit/bc2ad26c680fd6ec715dd5148dc46727dae4ad54)
- **Message/date:** test: cover upload photo snapshot budget admission [skip ci] — Deepesh J, 2026-12-08 17:00:39 UTC.
- **Files:** backend/services/file/upload_memory_budget_test.go; 71 additions.
- **Code changes/tests:** Adds TestReservePhotoSnapshotWaitsForBudgetAndReleases: with a 1 KiB budget and 768 bytes already reserved, a 512-byte photo snapshot must wait; after release it must be admitted and then release to zero. Adds TestReservePhotoSnapshotSkipsWhenItCanNeverFit: an optional snapshot larger than the current total budget, above the hard snapshot cap or zero-sized is skipped without turning the whole upload into an error.
- **Root cause/motivation:** Before changing the photo upload path, test the required semantics: transient budget pressure waits with context cancellation support, while a snapshot that can never fit is optional and should be skipped so the normal upload can proceed.
- **Status:** **Test-first coverage only.** Production integration follows in #350.
- **Classification:** Upload memory admission; backpressure; optional derivative snapshot.
- **Pros/cons:** Tests both blocking/release and non-fatal optional skip paths. The tests manipulate the process singleton's limit, so cleanup restores the prior ceiling; they assume no concurrently running test is mutating the same process-wide budget.
- **Tests/validation:** Adds two Go tests; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #350 adds the reservation before copying immutable photo bytes.

## Commit #350 — reserve process memory before copying immutable photo-upload snapshots

- **SHA:** [c7b16a519e5a728bf5bb1f808b4cd7b4c30a60b0](https://github.com/silicon-valley-mafia/TDrive/commit/c7b16a519e5a728bf5bb1f808b4cd7b4c30a60b0)
- **Message/date:** feat: reserve immutable photo upload snapshots before copying [skip ci] — Deepesh J, 2026-12-08 17:00:42 UTC.
- **Files:** backend/services/file/upload_single.go; 36 additions and 10 deletions.
- **Code changes:** Replaces the unreserved 30 MiB inline photo snapshot copy with reservePhotoSnapshot(ctx, plaintextSize). For supported image names and known plaintext sizes, the helper ignores zero or over-30-MiB candidates, attempts ProcessBudget.Reserve before reading bytes, skips rather than failing the upload if the snapshot could never fit under the current total limit, and propagates context cancellation or other reservation errors. When admitted, the upload defers reservation.Release, reads through a 30 MiB+1 LimitReader, defers clear(snapshot), verifies the copied byte count exactly equals the expected plaintext size (otherwise returns “photo changed while preparing upload”), and uses bytes.NewReader(snapshot) for the immutable downstream source. If the snapshot is skipped, the upload continues using the original plainFile source. The defers clear the snapshot bytes before releasing the reservation.
- **Root cause/motivation:** Photo derivative generation needs an immutable in-memory copy of the source image; concurrent large photo uploads could each allocate up to 30 MiB without participating in the process admission budget.
- **Status:** **Production photo-snapshot admission added.**
- **Classification:** Upload working-set reservation; immutable snapshot lifecycle; cancellation/backpressure.
- **Pros/cons:** Reserves before `io.ReadAll`; avoids making optional derivative snapshots a hard upload prerequisite when a single snapshot cannot fit; waits under temporary contention and respects cancellation; clears copied bytes and releases the reservation on every return. If snapshot admission is declined, native photo derivatives may be unavailable for that upload, while the actual file upload continues. The process budget remains an estimate of working-set bytes; this reservation covers the copied snapshot but not every derivative encoder/decoder buffer.
- **Tests/validation:** The tests added in #349 exercise the helper contract; no tests or CI results are included in this implementation commit. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Confirm a later CI run exercises budget waiting/cancellation, optional snapshot skip and derivative cleanup; audit other photo-derived buffers for matching reservations.


## Commit #351 — reserve Telegram download buffers before allocating them

- **SHA:** [f4bd3117a84c8126f5497ba2404372dd9ba884ac](https://github.com/silicon-valley-mafia/TDrive/commit/f4bd3117a84c8126f5497ba2404372dd9ba884ac)
- **Message/date:** feat: reserve Telegram download buffers before allocation — Deepesh J, 2026-12-08 17:02:26 UTC.
- **Files:** backend/tgclient/download.go and download_test.go; backend/services/file/upload_memory_budget_test.go; 80 additions and 4 deletions.
- **Code changes:** Each worker in documentDownload.parallel now obtains a ProcessBudget reservation for one downloadBlockBytes buffer before make([]byte, downloadBlockBytes); the reservation is released when that worker exits. The sequential stream path reserves one block before allocating its buffer and releases it after the download completes. Tests assert the budget is already charged when the underlying read callback starts, that a too-small budget prevents the read altogether, and that usage returns to baseline after the stream. Also revises the photo snapshot budget tests to account for pre-existing process-budget usage rather than assuming Used()==0.
- **Root cause/motivation:** Telegram document downloads allocate 1 MiB working buffers per parallel worker (or one for the sequential stream) outside the new process-wide admission system. Concurrent downloads could therefore allocate multiple large buffers without reserving them.
- **Status:** **Download buffer admission added.**
- **Classification:** Telegram transfer memory accounting; parallel worker admission; process budget.
- **Pros/cons:** Reserves before allocation, charges each concurrent worker independently and releases on completion/error through defer. Under pressure a download worker waits context-cancellably rather than allocating without admission. This is an estimate of the explicit byte buffer only; transport/library-internal buffering and retained output buffers are not included by this patch.
- **Tests/validation:** Adds TestDocumentDownloadReservesBufferBeforeReadAndReleasesAfterward and TestDocumentDownloadDoesNotAllocateWhenBufferCannotFit. Exact-SHA check-runs query returned zero runs; no CI pass claimed.
- **Follow-up:** #352 corrects the stream test writer type; #353 adds missing imports; #354 extends reservation-before-decode to native and portable thumbnail paths.

## Commit #352 — use an io.Writer in the Telegram stream budget test

- **SHA:** [ebcfed8328af1e0b7da9cf0a813fad9ca99c59bc](https://github.com/silicon-valley-mafia/TDrive/commit/ebcfed8328af1e0b7da9cf0a813fad9ca99c59bc)
- **Message/date:** test: use io.Writer for download stream budget test [skip ci] — Deepesh J, 2026-12-08 17:02:44 UTC.
- **Files:** backend/tgclient/download_test.go; three additions and three deletions.
- **Code changes:** Replaces the byte-slice `writerAtBuf` test helper, which implements WriteAt rather than the `io.Writer` expected by documentDownload.stream, with a bytes.Buffer. Compares out.Bytes() with the source after streaming.
- **Root cause/motivation:** #351's test called the sequential stream method with a writer that did not satisfy its actual `io.Writer` contract.
- **Status:** **Test compile/type correction only.** No production behavior change.
- **Classification:** Go test fixture correction; writer interface.
- **Pros/cons:** Aligns the fixture with the stream API and checks the written bytes through the correct buffer type. The source download behavior is unchanged.
- **Tests/validation:** Modifies the test introduced in #351; exact-SHA check-runs query returned zero runs.
- **Follow-up:** #353 adds missing package imports in this test and the upload implementation.

## Commit #353 — add the missing memory-budget and io imports

- **SHA:** [2e2bce10e50497464b910e950111d9e85519b40d](https://github.com/silicon-valley-mafia/TDrive/commit/2e2bce10e50497464b910e950111d9e85519b40d)
- **Message/date:** fix: import memory budget in upload and download tests [skip ci] — Deepesh J, 2026-12-08 17:05:45 UTC.
- **Files:** backend/services/file/upload_single.go and backend/tgclient/download_test.go; four import additions.
- **Code changes:** Adds backend/memorylimit to upload_single.go for the new snapshot reservation API, and adds io plus backend/memorylimit to download_test.go for the buffer writer and ProcessBudget assertions.
- **Root cause/motivation:** Earlier changes introduced references to those packages without adding imports.
- **Status:** **Compile/import correction only.** No runtime behavior change.
- **Classification:** Go import/build hygiene.
- **Pros/cons:** Minimal build repair; also confirms the earlier snapshot/download test patches were not import-complete until this commit.
- **Tests/validation:** No test logic changed. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #354 is the large native/portable thumbnail decode admission change.

## Commit #354 — reserve memory before native and portable thumbnail decoding

- **SHA:** [0d0b824c9f0fedbe3338f692518670d465c660e8](https://github.com/silicon-valley-mafia/TDrive/commit/0d0b824c9f0fedbe3338f692518670d465c660e8)
- **Message/date:** feat: reserve memory before native and portable thumbnail decoding — Deepesh J, 2026-12-08 17:08:37 UTC.
- **Files:** backend/thumbnail/generate.go, local.go, local_android.c/.go, local_apple.c/.go, local_portable.go, local_test.go and build/android/app/src/main/java/com/wails/app/GalleryImage.java; 362 additions and 38 deletions.
- **Code changes:** Factors the already-reserved Go decode/render path into generateDecoded, with reservePixelSurface(width,height) validating dimensions/overflow and obtaining a four-byte-per-pixel ProcessBudget reservation before full decode. `GenerateLocal` now restores the original seek position, checks regular-file/size limits, and probes native metadata before allocating a bitmap. Apple uses ImageIO metadata properties; Android adds a Java BitmapFactory `inJustDecodeBounds` method exposed through JNI. When native metadata is available, the source pixel surface is reserved before invoking the sampled native decoder. Reader-backed sources reserve two compressed copies before ReadAll (Go snapshot plus possible JNI-owned copy), verify the read length has not changed, probe dimensions (native metadata first, Go DecodeConfig fallback), then reserve the pixel surface before native/portable decode. The portable decoder uses a caller-owned reservation helper to avoid double-reserving. Existing mobile pixel ceilings remain. Native JNI-not-ready/unsupported probes fall back to the Go path; malformed/oversized results remain errors.
- **Root cause/motivation:** Thumbnail generation could allocate either a large native bitmap or a Go RGBA surface after only checking dimensions, without reserving process memory. Reader-backed encrypted sources also copied compressed bytes before admission.
- **Status:** **Cross-platform thumbnail decode admission substantially expanded.**
- **Classification:** Native/portable image decode; Android JNI and Apple ImageIO; compressed-source and pixel-surface memory accounting.
- **Pros/cons:** Reserves pixel memory before native/Go decode and reserves compressed-copy capacity before ReadAll; preserves input seek position and ensures source length consistency; metadata probes avoid allocating full decoded images. Native named-file paths use metadata/decode APIs that receive `file.Name()` rather than the already-open file descriptor, so a pathname replacement between opening/statting the file and native decode could make the decoder inspect bytes other than the pinned source descriptor. This path-reopen consistency risk should be tested or eliminated by using a stable file handle/descriptor path where supported. Estimates cover two compressed copies and one source pixel surface, not every native decoder/transform/output buffer.
- **Tests/validation:** Adds TestGenerateLocalRejectsDecodeWhenPixelBudgetIsUnavailable and TestGenerateReservesPixelSurfaceAndReleasesIt, adjusts the Apple native-memory test to set explicit budget headroom, and keeps platform-specific stubs for builds without native decoders. The agent log in #356 later reports run 48114686186 was created on this SHA and was in progress/queued at its 17:09 snapshot; current check-runs query for this exact SHA returned zero, so no pass is claimed.
- **Follow-up:** Verify native path identity under replacement, JNI/Objective-C lifecycle and budget cleanup under cancellation; use a completed exact-head platform run rather than the #356 in-progress snapshot as CI evidence.

## Commit #355 — record an interim CI 298 job snapshot for the IPv4/IPv6 policy fix

- **SHA:** [9770f5447d08e5f6b0baad12ff87eee442701ee6](https://github.com/silicon-valley-mafia/TDrive/commit/9770f5447d08e5f6b0baad12ff87eee442701ee6)
- **Message/date:** U1: record CI 298 progress [skip ci] — Deepesh J, 2026-12-08 17:08:41 UTC.
- **Files:** .review/AGENT-LOG.md; 18 additions.
- **Code changes:** Records the current job snapshot for run 48112722782, triggered by #348: Android, generated bindings, static/vulnerability, targeted race and tests/frontend were complete and successful; browser contracts, Linux and Windows remained in progress; macOS Wails, WebKit and iOS remained queued. U1 remained open until the full platform matrix, particularly macOS, completed.
- **Root cause/motivation:** Keep CI state current while the SSRF policy correction is under validation.
- **Status:** **Agent-log CI bookkeeping only.**
- **Classification:** CI progress record; platform gate.
- **Pros/cons:** Differentiates successful completed jobs from in-progress and queued jobs. It is a time-specific snapshot; it cannot be treated as final run status.
- **Tests/validation:** No code/tests changed. Run 48112722782 results are reported by this log, not independently retrievable through the current exact-SHA check-runs API; no overall green is claimed.
- **Follow-up:** #356 records the subsequent fMP4/thumbnail run and its separate compile failures/results.

## Commit #356 — record fMP4 CI closeout and thumbnail budget integration

- **SHA:** [1515d0b4e888a84946db59e0093fc94a8befeab7](https://github.com/silicon-valley-mafia/TDrive/commit/1515d0b4e888a84946db59e0093fc94a8befeab7)
- **Message/date:** docs: record fMP4 CI closeout and thumbnail budget work [skip ci] — Deepesh J, 2026-12-08 17:10:12 UTC.
- **Files:** .review/AGENT-LOG.md; 50 additions and one deletion.
- **Code changes:** Adds an agent-log CI report for run 48111887705, whose tested head was the initial fMP4 implementation #344. The Tests/frontend, static/vulnerability, targeted race, Linux and Windows jobs failed on the same compile defects: `Plan.Bytes` was treated as an integer although it is a Range struct, and fmp4_test.go lacked an errors import. Android also reported a missing `android/log.h` header; the log explicitly separates that runner/NDK environment issue from the Go compile failures. Browser/WebKit/bindings/iOS/macOS/Store jobs were cancelled or not run after superseding pushes. The log attributes the code corrections to #345 (test import), #346 (checked segmentRangeBytes(Range)) and #347 (range test import). It also says run 48113402929, triggered by #351, was cancelled/superseded and is not a pass.
- **Additional #354 snapshot:** Records run 48114686186 on #354 at 17:09: tests/frontend, Browser, static/vulnerability, Android, race, Linux, Windows and generated bindings were in progress; WebKit/macOS/iOS were queued. It gives a source review of compressed copies, pixel reservation, reader restoration and native metadata probes, but no completed results.
- **Root cause/motivation:** Preserve actual compile failures, their follow-up corrections and the thumbnail admission work while distinguishing historical run states.
- **Status:** **Agent-log CI and implementation checkpoint only.** No production source change.
- **Classification:** CI diagnosis; cross-platform thumbnail memory review; build-failure handover.
- **Pros/cons:** Prevents the fMP4 compile-failed head from being described as green and differentiates the unrelated Android NDK/header failure. The #354 report remains only an in-progress snapshot; no result for run 48114686186 was completed here.
- **Tests/validation:** Agent-log-reported run 48111887705: Go compile failures on the original fMP4 head; Android additionally lacked android/log.h; other jobs cancelled. Run 48114686186 was in progress/queued at snapshot. Exact-SHA check-runs query returned zero for this documentation SHA.
- **Follow-up:** Verify corrected fMP4 build and full Apple/WebKit native decode matrix on a completed exact head.

## Commit #357 — isolate photo snapshot admission tests from the global process budget

- **SHA:** [329c2cfc5a7989fcc683cd8cf2b197ebec96a909](https://github.com/silicon-valley-mafia/TDrive/commit/329c2cfc5a7989fcc683cd8cf2b197ebec96a909)
- **Message/date:** fix: isolate upload budget tests from global process budget [skip ci] — Deepesh J, 2026-12-08 17:11:50 UTC.
- **Files:** backend/services/file/upload_memory_budget_test.go and upload_single.go; 18 additions and 19 deletions.
- **Code changes:** Adds reservePhotoSnapshotWithBudget(ctx,budget,size), with the production reservePhotoSnapshot wrapper passing ProcessBudget. The two photo snapshot tests now use independent `memorylimit.NewBudget` instances rather than mutate the process singleton's limit/usage. The helper rejects nil budget, keeps zero/over-cap snapshots optional skip, blocks on temporary contention and skips if the size cannot fit even in an empty budget.
- **Root cause/motivation:** Tests that mutate ProcessBudget can interfere with other packages/tests running in parallel or under the same test process; they should use isolated budgets for deterministic admission behavior.
- **Status:** **Test isolation and dependency-injection refactor.**
- **Classification:** Unit-test isolation; memory-budget testability.
- **Pros/cons:** Removes global budget mutation from upload unit tests and keeps production path routed to the singleton through a tiny wrapper. Nil budget is an explicit error. This does not remove the need for integration tests that intentionally verify ProcessBudget wiring.
- **Tests/validation:** Updates the two tests from #349 to use standalone Budget instances. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** #358 admits preview file working-set buffers; #360 changes Budget wait notifications for synctest.

## Commit #358 — reserve overlapping working sets for encrypted file previews

- **SHA:** [607831786c23cd1200c7d4af38ae93df51e69e0e](https://github.com/silicon-valley-mafia/TDrive/commit/607831786c23cd1200c7d4af38ae93df51e69e)
- **Message/date:** feat: reserve preview download working sets [skip ci] — Deepesh J, 2026-12-08 17:12:36 UTC.
- **Files:** backend/services/file/download.go and new preview_memory_budget_test.go; 129 additions and 2 deletions.
- **Code changes:** Before downloading or decrypting a file for PreviewFile, estimates the working set as two stored/ciphertext copies + two plaintext copies + estimated base64 output + 1 MiB overhead, with integer overflow and existing per-payload size checks. Attempts a nonblocking ProcessBudget.TryReserve; an impossible/over-budget preview maps to the existing errPreviewTooLarge user feedback, while unexpected reservation errors propagate. The reservation is held through source download, decryption and payload construction, then released on return. Changes the download success path to use `attempt.Bytes()` directly rather than append-copying the buffer.
- **Root cause/motivation:** Encrypted preview may retain the downloaded ciphertext, decrypted plaintext and base64-encoded output simultaneously; each preview had per-file size caps but no process-level admission across concurrent previews.
- **Status:** **Preview working-set admission added.**
- **Classification:** File preview memory accounting; encrypted payload; base64 output; nonblocking admission.
- **Pros/cons:** Accounts for overlapping buffers and refuses optional preview work under pressure without waiting behind media-cache reservations indefinitely. Uses a conservative capacity multiplier for buffer growth; the exact actual backing capacity depends on buffer implementations. The reservation is released when PreviewFile returns although the returned base64 payload may still be retained/serialized by its caller, so the accounting lifetime may not span all downstream copies/retention; verify the handoff/serialization lifecycle before treating it as complete process memory accounting.
- **Tests/validation:** Adds tests for the working-set equation, invalid/oversized inputs, reservation accounting/release and refusal when capacity is unavailable. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Trace the returned preview payload ownership after PreviewFile returns; ensure buffers retained during bridge/serialization remain accounted or are included in the estimate/lifetime.

## Commit #359 — identify aggregate upload progress stopping during Telegram transmission

- **SHA:** [0f0a75d1ab59e7e89e7d03754ca14e9d4676fb51](https://github.com/silicon-valley-mafia/TDrive/commit/0f0a75d1ab59e7e89e7d03754ca14e9d4676fb51)
- **Message/date:** U2: record aggregate upload progress gap [skip ci] — Deepesh J, 2026-12-08 17:13:11 UTC.
- **Files:** .review/AGENT-LOG.md; 11 additions.
- **Code changes:** Records that transfers.ts subscribes to url_import_progress during uploadURLBatch and updates the aggregate transfer row for acquisition; after a URL's bytes are downloaded, upload_progress is handled for the current Activity file row while activeURLImportRun is set, then returns without updating aggregate progress. Thus the aggregate notification can stay near the end of its acquisition stage while Telegram upload is still transmitting, although the detailed Activity item continues to advance.
- **Root cause/motivation:** The aggregate URL batch progress producer only accounts for the HTTP acquisition stage; Telegram upload progress is sent through a separate event path that currently updates only the active file Activity.
- **Status:** **Bug-hunt finding only.** No frontend code or tests changed.
- **Classification:** UX progress accounting; multi-stage transfer aggregation.
- **Pros/cons:** Identifies a specific event-path discontinuity and proposes monotonic aggregation across acquisition and upload, preserving itemsDone/itemsTotal as separate counters and settlement on cancellation/failure. It remains an implementation request, not evidence that the user-visible progress model has been fixed.
- **Tests/validation:** Agent-log-only [skip ci], no tests executed. Proposed regression: after final url_import_progress, emit partial and 100% upload_progress for active second URL and verify aggregate progress advances before bridge call resolves. Exact-SHA check-runs query returned zero.
- **Follow-up:** U2 frontend correction should incorporate both acquisition and transmission phases without decreasing already-completed progress.

## Commit #360 — replace ProcessBudget change channels with sync.Cond for synctest compatibility

- **SHA:** [2f2f0f2f9788efa9bd707700408cf7769b87d02b](https://github.com/silicon-valley-mafia/TDrive/commit/2f2f0f2f9788efa9bd707700408cf7769b87d02b)
- **Message/date:** fix: make process budget notifications synctest-safe [skip ci] — Deepesh J, 2026-12-08 17:13:55 UTC.
- **Files:** backend/memorylimit/budget.go and budget_test.go; 48 additions and 22 deletions.
- **Code changes:** Replaces the Budget.changed channel-generation pattern with a lazily initialized sync.Cond associated with the budget mutex. Reserve now uses context.AfterFunc to acquire the mutex and Broadcast on cancellation; under the main mutex it checks ctx.Err, tests whether the requested bytes fit, and otherwise waits on the condition. SetLimit and Reservation.Release continue waking waiters through notifyLocked/Broadcast. Adds TestProcessBudgetLimitChangeAcrossSynctestBoundary to modify ProcessBudget inside a testing/synctest bubble and restore it outside, protecting against notification-channel values being created in one bubble and closed from another.
- **Root cause/motivation:** A test using testing/synctest exposed that the old channel-based notification object could be created inside a bubble then be closed by code outside that bubble, violating synctest's isolation requirements.
- **Status:** **Process budget notification primitive refactored.**
- **Classification:** Concurrency primitive; context cancellation; Go synctest compatibility.
- **Pros/cons:** Centralizes wakeups under a mutex/condition variable and broadcasts on release/limit change/cancellation. Reserve holds the budget lock throughout its loop and waits atomically through Cond.Wait; context.AfterFunc must not leak a waiter goroutine and its stop callback is deferred. The process budget tests still need `-race`/synctest CI validation.
- **Tests/validation:** Adds TestProcessBudgetLimitChangeAcrossSynctestBoundary and retains existing admission/cancellation stress tests. Exact-SHA check-runs query returned zero runs.
- **Follow-up:** Confirm Reserve cancellation and SetLimit wake semantics on the pinned Go toolchain under synctest and race CI; continue PR #4 at #361.


## Commit #361 — reviewer corrects the synctest safety claim and narrows R1-CI-3 scope

- **SHA:** [f822e34f96ca436dda0cfe97ab3626a0a8a6b0bd](https://github.com/silicon-valley-mafia/TDrive/commit/f822e34f96ca436dda0cfe97ab3626a0a8a6b0bd)
- **Message/date:** review: R1-CI-3 notes from run 48114686186 [skip ci] — silicon-valley-mafia, 2026-12-08 17:17:36 UTC.
- **Files:** .review/REVIEW.md; 12 additions.
- **Code changes:** Reviewer re-reads run 48114686186 and identifies the fatal test-binary crash `close of synctest channel from outside bubble` in Budget.notifyLocked when an upload memory-budget test mutated ProcessBudget from a test cleanup outside the synctest bubble. The reviewer says #360's comment that sync.Cond is safe across bubble boundaries is incorrect: the Go testing/synctest Isolation docs say waking a goroutine blocked in Cond.Wait from outside its bubble is also fatal. Correct rule: any Budget used inside a synctest bubble, its waiter and all SetLimit/Release signalling must be created and executed inside that same bubble; tests should not use ProcessBudget inside synctest. Calls for a scan of the remaining internal/app and file-service tests. Also records that `reservePhotoSnapshot` is a now-unused wrapper according to staticcheck and that further RAM-budget features should stop pending a green Linux/Windows result and an owner scope decision.
- **Root cause/motivation:** The process-global budget singleton crosses test-bubble boundaries; switching notification primitives does not itself make cross-bubble signalling valid. The earlier fix changed the primitive without fixing ownership/lifetime of the Budget used by tests.
- **Status:** **Reviewer finding / correction; no source code changed.** It supersedes the inaccurate cross-bubble safety wording added in #360.
- **Classification:** Reviewer feedback; Go synctest isolation; CI crash diagnosis; scope control.
- **Pros/cons:** Clearly identifies the actual test isolation invariant and requests dependency injection rather than a new global signalling workaround. It also asks the owner to decide whether the growing memory-management scope belongs in this cache-location PR. No final verification yet; the requested scan and test changes follow in #362.
- **Tests/validation:** Review-only [skip ci]. The note refers to run 48114686186's fatal close-of-channel crash; exact-SHA check-runs query returned zero for this reviewer commit.
- **Follow-up:** #362 injects a bubble-local budget for the photo-upload synctest and changes the dedicated budget test to create/notify only within the bubble; #365 records the follow-up audit and CI findings.

## Commit #362 — isolate memory budgets in synctest tests and inject a test budget into upload Service

- **SHA:** [267fbdfc7881be2948e453be853e6e6387c19d4f](https://github.com/silicon-valley-mafia/TDrive/commit/267fbdfc7881be2948e453be853e6e6387c19d4f)
- **Message/date:** fix: isolate memory budgets used by synctest tests — Deepesh J, 2026-12-08 17:22:44 UTC.
- **Files:** backend/memorylimit/budget.go and budget_test.go; backend/services/file/service.go, upload_control_test.go and upload_single.go; 60 additions and 14 deletions.
- **Code changes:** Corrects ProcessBudget documentation and Reserve comments to state that a Budget used inside synctest must be created in that bubble and signalled only by goroutines in the same bubble. Replaces the prior test that changed ProcessBudget inside the bubble then restored it outside with TestBudgetWaiterWakesInsideSynctestBubble, which creates a new Budget, waiter, release and all signals inside the bubble. Adds a `photoSnapshotBudget` injection field to file Service for test isolation; production leaves it nil, while photoSnapshotBudgetForUploads returns the injected budget or ProcessBudget by default. The upload concurrency synctest that uploads JPGs now injects a NewBudget created inside the bubble.
- **Root cause/motivation:** #361 identified that Cond.Wait, like channel close, cannot safely wake a synctest-bubble goroutine from outside the bubble. The photo upload test path reached the process singleton while test cleanup or other code signalled it from outside.
- **Status:** **Test isolation and dependency-injection correction.** Production still uses the same ProcessBudget by default; only the test seam changes.
- **Classification:** Go synctest isolation; budget injection; unit test determinism.
- **Pros/cons:** Moves budget/waiter/signaller lifetime fully into one bubble and preserves production singleton behavior. The new Service field is a test seam; it should not be used to silently create separate production budgets for individual services, otherwise the process-wide accounting invariant would be broken.
- **Tests/validation:** Adds TestBudgetWaiterWakesInsideSynctestBubble and changes the file upload import test to inject a bubble-local budget. The agent log later records run 48117569582 on this exact SHA with Go/frontend tests and the targeted race suite passing; staticcheck found only an unused wrapper, removed in #366. The exact-SHA check-runs query returned zero; the matrix evidence is taken from #365/#368 agent-log reports, not independently re-fetched here.
- **Follow-up:** #363 logs CI 298 progress; #365 gives the detailed synctest audit; #366 removes the dead wrapper detected by staticcheck.

## Commit #363 — record updated platform progress for CI run 48112722782

- **SHA:** [7b673e34b76790eb8d96128d6acbae0e197b5935](https://github.com/silicon-valley-mafia/TDrive/commit/7b673e34b76790eb8d96128d6acbae0e197b5935)
- **Message/date:** U1: record CI 298 platform progress [skip ci] — Deepesh J, 2026-12-08 17:24:06 UTC.
- **Files:** .review/AGENT-LOG.md; 18 additions.
- **Code changes:** Updates the agent-log snapshot for CI run 48112722782 on the U1 IPv4/IPv6 destination-policy commit. Browser, Android, generated bindings, static/vulnerability, targeted race, Linux and Go/frontend tests were successful at this poll; Windows Wails was also successful. WebKit media contracts were cancelled, macOS Wails remained in progress, and iOS was queued. The log says macOS app build steps and associated tests completed successfully up to that point, but iOS and WebKit were still unresolved.
- **Root cause/motivation:** Refresh the platform status after more of the U1 CI matrix completed.
- **Status:** **Agent-log CI snapshot only.**
- **Classification:** CI result bookkeeping; cross-platform SSRF validation.
- **Pros/cons:** Distinguishes the cancelled WebKit lane from successful jobs and avoids declaring U1 complete while macOS/iOS were unresolved. The snapshot is not the final run conclusion.
- **Tests/validation:** Agent-log report for run 48112722782, tested head 75da4a2b. No source/test changes; current exact-SHA check-runs query for this bookkeeping commit returned zero.
- **Follow-up:** #364 records an additional Windows filename-device alias finding; #367 implements it and starts a new U1 CI batch.

## Commit #364 — identify Windows CONIN$ and CONOUT$ as filename device aliases

- **SHA:** [38375580a2329305a5127057308d4e6099f531c5](https://github.com/silicon-valley-mafia/TDrive/commit/38375580a2329305a5127057308d4e6099f531c5)
- **Message/date:** U1: record Windows console filename aliases [skip ci] — Deepesh J, 2026-12-08 17:25:47 UTC.
- **Files:** .review/AGENT-LOG.md; 11 additions.
- **Code changes:** Adds a source-level filename sanitizer finding: safeURLDownloadFilename already reserves CON/PRN/AUX/NUL, COM/LPT numeric names and superscript variants but not CONIN$ and CONOUT$. Microsoft documentation for RtlIsDosDeviceName_U lists those two console DOS device aliases. A Content-Disposition/URL basename using those names (including extensions) may be interpreted through the device namespace rather than as a normal staged file.
- **Root cause/motivation:** The Windows reserved-name list was incomplete for lower-level DOS console aliases even though common Win32 naming guidance lists the more familiar device stems.
- **Status:** **Reviewer/source audit finding only.** No product code changed in this log-only commit.
- **Classification:** Windows filename safety; DOS device namespace; URL import hardening.
- **Pros/cons:** Supplies a concrete additional alias pair and asks for both bare and extension forms plus an actual exclusive file-create regression on Windows. The source claim depends on Win32 device-name resolution, so the actual staging test is important rather than relying only on a string assertion.
- **Tests/validation:** Agent-log-only [skip ci]. Proposed test verifies safe name and creates the result in a private staging directory; no test run claimed. Exact-SHA check-runs returned zero.
- **Follow-up:** #367 reserves CONIN$/CONOUT$ and adds the test; #370 identifies a separate maximum-extension-length bypass.

## Commit #365 — record synctest audit, CI 48117569582 and RAM-budget scope risks

- **SHA:** [92403f8e42329c80a8a28d637977b7cb620d1dd3](https://github.com/silicon-valley-mafia/TDrive/commit/92403f8e42329c80a8a28d637977b7cb620d1dd3)
- **Message/date:** review: record R1-CI-3 synctest audit [skip ci] — Deepesh J, 2026-12-08 17:28:24 UTC.
- **Files:** .review/AGENT-LOG.md; 28 additions.
- **Code changes:** Records run 48117569582 on head 267fbdfc: Tests/frontend and targeted race (including internal/app) succeeded, Linux/Windows Wails, Android, browser contracts and generated bindings succeeded; static/vulnerability failed only on unused `reservePhotoSnapshot` (U1000). macOS/iOS/WebKit remained queued at the snapshot. The code wrapper removal follows in #366. Logs a targeted synctest scan: internal/app auth readiness tests do not reach ProcessBudget; file upload concurrency tests use text files except one JPG import synctest that now injects a bubble-local NewBudget; backup rendition uses a local worker budget; photo and preview tests use isolated budgets; the new budget synctest test creates budget/waiter/signals within one bubble. It concludes no other ProcessBudget signalling path remains in the inspected synctest tests.
- **Memory-budget scope inventory:** Enumerates process budget, aggregate 64 MiB media LRU, direct image/preview surfaces, native/portable thumbnail decoding, fMP4 segment accounting, photo snapshot, Telegram download buffers and PreviewFile working set; explicitly notes WebView/mpv/native decoders remain outside hard Go accounting. Identifies two new unresolved defects: RangeReader.fetchSpan allocates `make([]byte, limit)` before the cache put attempts a budget reservation, so in-flight media range buffers are not pre-admitted; fMP4 currently accounts max(source, output) while both may coexist, instead of source+output. Requests owner decision whether these memory additions remain in this custom-cache PR or move to a dedicated RAM-budget PR.
- **Root cause/motivation:** Preserve run results, validate the synctest fix against reviewer direction, inventory the expanded memory scope, and surface remaining accounting holes before calling R2 complete.
- **Status:** **Review/CI evidence and bug-hunt log only.** No product code changes.
- **Classification:** CI closeout; synctest audit; memory accounting scope review; owner decision request.
- **Pros/cons:** Provides a useful cross-component inventory and separates Go-managed allocations from external decoder memory. Run 48117569582's staticcheck failure is on the tested head before #366; macOS/iOS/WebKit were not yet run. The two memory-accounting findings remain open.
- **Tests/validation:** Agent-log reports 48117569582: tests/frontend, race, Linux, Windows and Android passed; static failed only unused wrapper; macOS/iOS/WebKit queued. Exact-SHA check-runs for this documentation commit returned zero.
- **Follow-up:** #366 removes the dead wrapper; later R2 work should reserve in-flight RangeReader buffers before make and reserve both source and encoded fMP4 memory while overlapping.

## Commit #366 — remove the now-unused photo snapshot wrapper

- **SHA:** [b22ab22739da264521a31727773c7faa3af94886](https://github.com/silicon-valley-mafia/TDrive/commit/b22ab22739da264521a31727773c7faa3af94886)
- **Message/date:** fix: remove unused photo snapshot reservation wrapper [skip ci] — Deepesh J, 2026-12-08 17:29:43 UTC.
- **Files:** backend/services/file/upload_single.go; eight deletions.
- **Code changes:** Removes `reservePhotoSnapshot(ctx,size)`, the wrapper that always forwarded to ProcessBudget, because production had moved to the Service's `photoSnapshotBudgetForUploads()` and `reservePhotoSnapshotWithBudget` injection path. The production fallback remains ProcessBudget when no explicit test budget is configured.
- **Root cause/motivation:** Run 48117569582 staticcheck flagged the wrapper as unused (U1000) after the synctest test seam moved the production call to the budget-injected method.
- **Status:** **Staticcheck dead-code correction.** No behavior change to the production ProcessBudget fallback.
- **Classification:** Go dead-code removal; testability seam maintenance.
- **Pros/cons:** Removes the exact unused function and keeps the injectable path. It does not itself prove staticcheck passes on this new head; #368/#369 record status on the preceding tested SHA.
- **Tests/validation:** No test code changed; exact-SHA check-runs query returned zero runs.
- **Follow-up:** Trigger/obtain a later exact-head CI run to validate the U1000 correction alongside other platform jobs.

## Commit #367 — reserve CONIN$ and CONOUT$ and test usable staged filenames

- **SHA:** [ada9c924c2d9792b1614d2059838dc23cae6ee29](https://github.com/silicon-valley-mafia/TDrive/commit/ada9c924c2d9792b1614d2059838dc23cae6ee29)
- **Message/date:** U1: reserve Windows console device filenames — Deepesh J, 2026-12-08 17:33:04 UTC.
- **Files:** .review/AGENT-LOG.md, backend/services/file/url_download.go and url_download_test.go; 53 additions.
- **Code changes:** Adds CONIN$ and CONOUT$ to the safeURLDownloadFilename reserved basename switch, so the existing extension-stripping logic also sanitizes `CONIN$.mp4` and `CONOUT$.txt`. Adds TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases for bare and extension forms. The test asserts `_`-prefixed names and attempts to create each sanitized basename with O_CREATE|O_EXCL in a private staging directory. The agent log cites Microsoft RtlIsDosDeviceName_U guidance and notes that Windows CI should exercise actual file creation.
- **Root cause/motivation:** Close the additional Windows DOS console alias gap identified in #364.
- **Status:** **Production filename sanitizer fix plus regression test.**
- **Classification:** Windows filesystem safety; Content-Disposition filename sanitation; adversarial file-create test.
- **Pros/cons:** Extends the shared reserved-name check with two documented console aliases and tests the actual path creation rather than only returned text. The test is most meaningful on Windows; a successful Unix file create cannot alone prove the alias would be accepted or blocked under Win32 semantics.
- **Tests/validation:** Adds TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases with four cases. Agent log says the next unsuppressed U1 code commit was intended to trigger CI for Windows-specific coverage and retry cancelled iOS/WebKit; exact-SHA check-runs query returned zero.
- **Follow-up:** Verify the test on Windows CI; #370 identifies the long-extension byte-cap issue as a separate sanitizer defect.

## Commit #368 — inventory memory-budget coverage and record current CI 48117569582 results

- **SHA:** [5a520b00601f744f26cb5d9bfaeff5da7b474f0e](https://github.com/silicon-valley-mafia/TDrive/commit/5a520b00601f744f26cb5d9bfaeff5da7b474f0e)
- **Message/date:** review: record R1 CI results and RAM budget scope [skip ci] — Deepesh J, 2026-12-08 17:34:48 UTC.
- **Files:** .review/AGENT-LOG.md; 42 additions and one deletion.
- **Code changes:** Appends the completed run 48117569582 per-job report: Tests/frontend, targeted race (including internal/app), Linux, Windows, Android, Browser, Generated bindings succeeded; static/vulnerability failed only because of the now-dead reservePhotoSnapshot U1000 wrapper; macOS/iOS/WebKit were queued/not run at the poll. Records #366 as the exact branch correction, but explicitly notes that no new CI had tested it yet. Adds a seven-item memory budget scope table covering process admission, aggregate 64 MiB range cache, image decode, thumbnail source/pixel memory, fMP4 segments, photo snapshots, Telegram download buffers and preview buffers. Repeats two open findings: RangeReader `fetchSpan` allocates its byte buffer before budget admission at cache insertion; fMP4 source+output coexist but current budget effectively accounts only max(source, output), not sum. Requests owner decision whether the seven memory changes stay here or split to a dedicated PR.
- **Root cause/motivation:** Give the owner a factual cross-component memory protection inventory, distinguish passed jobs from queued/cancelled, and record unresolved process-budget gaps.
- **Status:** **Agent-log audit and CI record only.** No product changes.
- **Classification:** CI result bookkeeping; RAM-budget scope; architecture risk inventory.
- **Pros/cons:** Makes scope expansion and accounting limitations explicit rather than declaring the process budget complete. The CI result is for tested head 267fbdfc, before #366; it does not validate the wrapper removal or #367 filename fix.
- **Tests/validation:** Agent-log report of run 48117569582: Go/frontend tests, race, Linux/Windows/Android, Browser, Generated bindings green; staticcheck failed only U1000; macOS/iOS/WebKit queued. Exact-SHA check-runs for this docs commit returned zero.
- **Follow-up:** Obtain a current-head run for #366/#367; address pre-admission RangeReader buffer and overlapping fMP4 source/output charges if memory features remain in this PR.

## Commit #369 — record Linux/Windows and race closeout for R1-CI-3

- **SHA:** [217b9b6a453b27c0310866aef8636f4de3492a0f](https://github.com/silicon-valley-mafia/TDrive/commit/217b9b6a453b27c0310866aef8636f4de3492a0f)
- **Message/date:** review: record R1-CI-3 Linux and Windows closeout [skip ci] — Deepesh J, 2026-12-08 17:35:18 UTC.
- **Files:** .review/AGENT-LOG.md; 48 additions and one deletion.
- **Code changes:** Adds a second agent-log closeout of run 48117569582, giving explicit successful Go/frontend/Go vet, race (including verbose internal/app), Linux AppImage package/smoke, Windows package/installer, Android, Browser and generated-binding outcomes. Static/vulnerability still failed on the same dead wrapper. macOS Wails, iOS and WebKit were queued/not run. It confirms #366 removes the exact unused wrapper from the current branch but that no new CI has yet verified that code correction. Reiterates that seven process memory-budget additions should be split or retained only by owner decision and that RangeReader buffer admission/fMP4 overlapping source+output are unresolved issues.
- **Root cause/motivation:** Close the Linux/Windows/R1-CI-3 gate with precise job evidence and preserve the remaining static/platform work as open.
- **Status:** **Agent-log closeout only; not a current-head all-green result.**
- **Classification:** CI closeout; platform gate; memory scope handover.
- **Pros/cons:** Correctly treats the first green race `internal/app` run as evidence that the prior silent fatal did not recur, while still distinguishing staticcheck failure on the earlier tested head and queued Apple/WebKit jobs. It does not validate the later Windows alias commit #367.
- **Tests/validation:** Agent-log-reported run 48117569582: Linux/Windows/Android, Go/frontend, Go vet, race, Browser and generated bindings success; static U1000 failure on pre-#366 head; macOS/iOS/WebKit queued. Exact-SHA check-runs for this log commit returned zero.
- **Follow-up:** Keep #366's wrapper deletion and #367's console alias test in the next exact CI head; owner decides memory scope.

## Commit #370 — identify a long-extension bypass in the URL filename byte cap

- **SHA:** [de804b67b30cdb48c99be3eb0e62ee78da010c3b](https://github.com/silicon-valley-mafia/TDrive/commit/de804b67b30cdb48c99be3eb0e62ee78da010c3b)
- **Message/date:** U1: record filename extension length edge [skip ci] — Deepesh J, 2026-12-08 17:35:31 UTC.
- **Files:** .review/AGENT-LOG.md; 11 additions.
- **Code changes:** Records a defect in safeURLDownloadFilename's 180-byte truncation: it computes filepath.Ext and only removes complete UTF-8 runes from the basename while len(base)+len(ext)>180. If the extension alone is more than 180 bytes, the basename becomes empty; DecodeLastRuneInString then returns width zero and the loop ends, returning the oversized extension unchanged. Very long untrusted Content-Disposition filenames can thus bypass the intended component-size cap.
- **Root cause/motivation:** The truncation loop assumes the extension is itself shorter than the total cap, an assumption not enforced for hostile or malformed filename extensions.
- **Status:** **Security/robustness finding only.** No product code changed.
- **Classification:** Filename sanitation; byte-bound bypass; UTF-8 truncation.
- **Pros/cons:** Identifies the exact loop termination condition and proposes a regression using a Unicode extension over 180 bytes. A robust fix must cap the extension too, remove complete UTF-8 runes, and keep the returned component valid UTF-8 rather than merely dropping the basename.
- **Tests/validation:** Agent-log-only [skip ci]. Proposed TestSafeURLDownloadFilenameCapsLongExtensions; source log notes the current code fails it. Exact-SHA check-runs returned zero.
- **Follow-up:** Fix total extension+basename truncation and test an extension alone exceeding 180 bytes plus ordinary multi-dot names and UTF-8 validity.


## Commit #371 — ask the owner whether RAM-budget work remains in the cache-location PR

- **SHA:** [283d33dc2e9737395a1edd629683d07815b4b5c6](https://github.com/silicon-valley-mafia/TDrive/commit/283d33dc2e9737395a1edd629683d07815b4b5c6)
- **Message/date:** review: ask owner to confirm RAM budget scope [skip ci] — Deepesh J, 2026-12-08 17:35:35 UTC.
- **Files:** .review/AGENT-LOG.md; nine additions.
- **Code changes:** Records a direct owner decision request. The R1-CI-3 Go/frontend/race/Linux/Windows/Android/bindings/browser gate was green on run 48117569582 except staticcheck's unused wrapper, removed in #366 but not yet validated. The agent notes R2 has expanded the custom cache-location PR into a process-wide RAM-budget feature spanning media cache, image/thumbnail decode, fMP4, downloads, previews and photo snapshots. It asks whether this scope should stay in the current PR or be moved to a dedicated PR, and notes two remaining defects if retained: range fetch buffers allocated before reservation and source/output fMP4 overlap under-accounted.
- **Root cause/motivation:** The implementation expanded significantly beyond custom cache storage, so the owner must explicitly accept or split the memory-management scope before additional work.
- **Status:** **Owner decision request only.** No product code or PR metadata changed.
- **Classification:** Scope governance; owner acceptance; memory-budget architectural boundary.
- **Pros/cons:** Makes scope and remaining accounting defects visible before further feature work. It does not resolve whether RAM admission belongs here or whether a follow-up PR should own it.
- **Tests/validation:** Agent-log-only [skip ci]. Run 48117569582 is described as passing the specified core Linux/Windows/race jobs apart from an older staticcheck U1000. Exact-SHA check-runs for this commit returned zero.
- **Follow-up:** #377 fixes both outstanding R2 accounting defects. The actual owner scope decision is still not present in this commit.

## Commit #372 — record proposal research and the Wails native drop-delivery boundary

- **SHA:** [8996ac2071f5c4faf72b677603aa27b748e46dc4](https://github.com/silicon-valley-mafia/TDrive/commit/8996ac2071f5c4faf72b677603aa27b748e46dc4)
- **Message/date:** D: record proposal research and Wails drop routing [skip ci] — Deepesh J, 2026-12-08 17:49:32 UTC.
- **Files:** .review/AGENT-LOG.md; 53 additions.
- **Code changes:** Records a read-through of the draft URL-import proposal package in public-shed-1, including master proposal, architecture, workflow, security/reliability, roadmap, decisions, verification matrix, direct-HTTP/multiple-URL/browser-intake phase issues and community notes on budgets/concurrency/bounded-memory encryption. The log says this package remains a draft, and the current U1/U2/Phase-6 review directives take precedence over the older five-phase/future roadmap; aria2c, extraction and FFmpeg are not part of the accepted scope. It identifies the intended Resolve → Acquire → Upload separation, request-indexed partial failures, no blind retry after unknown Telegram outcome, queue source ownership and the risk of persisting signed URLs. It notes a design deviation: the security proposal prefers opaque physical staging names plus display-name metadata, whereas current URL staging uses a sanitized remote basename inside a private per-transfer random directory because the existing path-oriented uploader derives the published name from the staged path. It also audits Wails v3.0.0-beta.22 source for drag-and-drop payload delivery: Windows WebView2 leaves non-Files URL/HTML drops to DOM handlers; macOS WKWebView's native overlay explicitly registers file-name pasteboard types only, so URL/HTML-only behavior remains unproven; Linux WebKitGTK claims text/uri-list as a file drop but converts only file:// URIs, so HTTP(S) webpage-image/video URI drops can be consumed and discarded before WebKit sees them. TDrive's native files_dropped event carries paths, not URL/HTML data.
- **Root cause/motivation:** Reconcile the actual codebase with the proposal's accepted contracts and test whether the Wails native drop layer supports Phase 6 webpage image/video intake on all desktop platforms.
- **Status:** **Research/evidence and open-question record only.** No TDrive or Wails code changed.
- **Classification:** Architecture/spec research; scope reconciliation; cross-platform drag-and-drop compatibility.
- **Pros/cons:** Establishes precise OS-specific limitations instead of assuming the browser DOM receives all external drags. Windows source supports URL/HTML non-file handling; Linux has a concrete URI-list consumption gap; macOS requires manual verification. It also documents deviations from opaque staging names and signed-URL privacy constraints. The package's own roadmap has inconsistent phase counts, so current reviewer directives—not old proposal labels—must remain the authority.
- **Tests/validation:** Source inspection only; no product tests. Exact-SHA check-runs returned zero. The log explicitly requests manual Windows/WebView2, macOS/WKWebView and Linux/WebKitGTK checks for file, URL/HTML, HTTP(S) URI-list and image/video payloads.
- **Follow-up:** Keep Linux HTTP(S) URI-list handling and macOS non-file drag behavior as open platform gates unless a Wails patch/upgrade or TDrive fallback proves the payload is delivered.

## Commit #373 — enforce the 180-byte filename cap even when the extension alone is oversized

- **SHA:** [742abaee4c3b9d7ca3ed5aab5ddb6822d11ba095](https://github.com/silicon-valley-mafia/TDrive/commit/742abaee4c3b9d7ca3ed5aab5ddb6822d11ba095)
- **Message/date:** U1: enforce URL filename byte limit — Deepesh J, 2026-12-08 17:54:50 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and url_download_test.go; 51 additions and 3 deletions.
- **Code changes:** Changes safeURLDownloadFilename truncation so it first removes complete UTF-8 runes from the basename while the combined basename+extension exceeds 180 bytes; if the basename is empty and the extension alone remains too long, it then removes complete UTF-8 runes from the extension. Adds TestSafeURLDownloadFilenameCapsLongExtensions with a Unicode extension whose byte length alone exceeds the cap, asserting output <=180 bytes and valid UTF-8. The agent log also records final outcomes for run 48119658891: browser and Android passed, generated bindings passed; static/race/Go tests/Linux/Windows failed due syntax in the console alias test; macOS and WebKit cancelled, iOS success.
- **Root cause/motivation:** #370 identified that the former loop only trimmed the base. If filepath.Ext(name) itself exceeded 180 bytes, the base became empty and the decoder loop exited with the oversized extension unchanged.
- **Status:** **Filename byte-cap fix plus regression test.** The same commit's CI log shows the broader branch still had an unrelated Go test-fixture parser error.
- **Classification:** Filename sanitation; UTF-8-safe byte bound; untrusted Content-Disposition hardening.
- **Pros/cons:** Enforces a total component cap even for pathological extensions and keeps UTF-8 valid by deleting whole runes. It does not preserve the complete original extension when the extension alone exceeds the cap; this is unavoidable under the 180-byte component limit and the file remains safely bounded.
- **Tests/validation:** Adds TestSafeURLDownloadFilenameCapsLongExtensions. Agent-log-reported run 48119658891 was failure overall due the malformed console-alias test literal, not the long-extension change. Exact-SHA check-runs for this commit returned zero.
- **Follow-up:** #376 fixes the malformed alias-test literal; #379 records the next exact test gate result.

## Commit #374 — record an unbounded URL-input length finding

- **SHA:** [4ca537ee484410828b703cb16f9a03b2df1d912a](https://github.com/silicon-valley-mafia/TDrive/commit/4ca537ee484410828b703cb16f9a03b2df1d912a)
- **Message/date:** U1: record URL input length boundary [skip ci] — Deepesh J, 2026-12-08 18:04:49 UTC.
- **Files:** .review/AGENT-LOG.md; 23 additions.
- **Code changes:** Logs that backend URLDownloader accepts a raw URL string and passes it to url.Parse without a raw input byte limit, while frontend url-import-model splits and retains all invalid textarea lines without a total textarea or per-line URL cap. The valid unique URL list has a 20-item cap, but that does not constrain one huge URL or a huge paste dominated by invalid lines. Proposes an 8 KiB backend URL limit checked before trim/parse, a matching frontend per-line limit and aggregate paste bound (roughly 20×8 KiB plus bounded newline overhead), summarized errors instead of retaining arbitrary invalid strings, and Go/Vitest regressions. It also records a then-current CI #303 snapshot on #373 with parser error from the console alias fixture; several completed jobs failed, some platform jobs remained queued.
- **Root cause/motivation:** Bounds on response bytes, valid URL count and disk usage do not limit URL text parsing or retention of invalid pasted text in the renderer.
- **Status:** **U1 finding only.** No URLDownloader/frontend code changed.
- **Classification:** Input validation; resource-exhaustion boundary; frontend invalid-input retention.
- **Pros/cons:** Identifies both backend and frontend allocation surfaces. The proposed exact 8 KiB/aggregate limit is a recommendation, not an accepted or implemented requirement yet; ensure signed CDN URLs remain supported within the chosen cap and reject before copying/retaining the large raw input.
- **Tests/validation:** Agent-log-only [skip ci]. Proposes TestURLDownloaderRejectsOversizedURLInput and Vitest per-line/aggregate paste cases. Exact-SHA check-runs returned zero.
- **Follow-up:** Owner/reviewer should decide the cap; implement before treating URL text input as bounded.

## Commit #375 — reviewer blocks further U1 changes on a malformed filename test fixture

- **SHA:** [d680d75084dcd554073445b82dc9c4b50a785d06](https://github.com/silicon-valley-mafia/TDrive/commit/d680d75084dcd554073445b82dc9c4b50a785d06)
- **Message/date:** review: F8 test file compile error [skip ci] — silicon-valley-mafia, 2026-12-08 18:08:26 UTC.
- **Files:** .review/REVIEW.md; eight additions.
- **Code changes:** Reviewer identifies that TestSafeURLDownloadFilenamePrefixesWindowsConsoleAliases uses a Go double-quoted fmt.Sprintf string containing four backslashes before each quote. In Go, the first two backslashes form one literal backslash and the following escaped quote terminates the string, leaving an invalid remainder and causing a parser error. The correction must use the same one-backslash escaped quotes as the nearby valid filename fixture or use a raw string. Reviewer requests one small code commit with CI enabled, then wait for the run; no other U1 implementation work until the test/build result is green.
- **Root cause/motivation:** The previously added Windows alias regression test did not parse as Go source and repeatedly caused Go tests, race, static analysis and native Linux/Windows builds to fail before test execution.
- **Status:** **Reviewer build-blocker finding.** No code changed.
- **Classification:** Test fixture syntax; build-blocking defect; reviewer gate.
- **Pros/cons:** Isolates the actual parser failure and avoids chasing secondary staticcheck U1000 messages caused by an unparsed package. The directive constrains follow-up work to the syntax correction only until CI is green.
- **Tests/validation:** Review-only [skip ci]. It references runs 48119658891 and 48123966530 failing at url_download_test.go:426; current exact-SHA check-runs returned zero.
- **Follow-up:** #376 fixes the literal; #378–#380 record the subsequent CI result and final cancelled/queued platform states.

## Commit #376 — fix the Windows console alias test string literal

- **SHA:** [281face36d9df89649678b1901d9a5d95a35bff5](https://github.com/silicon-valley-mafia/TDrive/commit/281face36d9df89649678b1901d9a5d95a35bff5)
- **Message/date:** U1: fix Windows console alias test literal — Deepesh J, 2026-12-08 18:10:13 UTC.
- **Files:** .review/AGENT-LOG.md and backend/services/file/url_download_test.go; one test line changed plus five log lines.
- **Code changes:** Replaces the four-backslash malformed fmt.Sprintf format string with the exact valid Go double-quoted string literal used by the adjacent superscript-device test: `attachment; filename=\"%s\"`. The agent log says the next run should be the single validation batch for this compile fix and no further U1 implementation should be added before the result.
- **Root cause/motivation:** Implement the exact reviewer-requested syntax fix from #375.
- **Status:** **Build-blocking test syntax correction.** No product behavior change.
- **Classification:** Go test compile correction; Windows filename test.
- **Pros/cons:** Minimal and directly addresses the parser error. It restores compilation but does not by itself prove the new CONIN$/CONOUT$ behavior on Windows; the platform test must still run.
- **Tests/validation:** One-line fixture correction. Agent log says CI #304 was triggered; #378–#380 record outcomes. Exact-SHA check-runs returned zero.
- **Follow-up:** Read the final CI matrix and distinguish succeeded jobs from macOS/iOS cancellations and WebKit queued state.

## Commit #377 — reserve media range buffers before allocation and account source plus encoded fMP4 output

- **SHA:** [f46e67662d89e85fb41e156693624a6a10ddec34](https://github.com/silicon-valley-mafia/TDrive/commit/f46e67662d89e85fb41e156693624a6a10ddec34)
- **Message/date:** fix: account range and remux working sets — Deepesh J, 2026-12-08 18:14:01 UTC.
- **Files:** .review/AGENT-LOG.md; backend/media/cache.go, range_reader.go, range_reader_test.go, remux/fmp4.go and fmp4_test.go; 482 additions and 55 deletions.
- **Code changes — pre-admission fetch buffers:** `blockCache.reserveTransient(ctx,size)` tries ProcessBudget.TryReserve before a range buffer is allocated, evicts LRU cache entries first, then waits cancellably for other transient reservations if eviction cannot free enough space. `RangeReader.fetchSpan` reserves the full range buffer before `make([]byte,limit)` and releases on cancellation/error. An impossible/oversized fetch is rejected before `ReadDocumentRange`.
- **Code changes — leased cache entries:** Adds `blockLease` and reader counts to cache entries. RangeReader readers use acquire, copy from the lease and release; cache eviction/clear marks an entry evicted but keeps its reservation until its last active reader has finished. Flight waiters are counted under RangeReader.mu; when a flight is published its cache entry is pre-pinned for waiters, or the flight keeps the data/reservation alive until all waiters copy if the block cannot be retained. Cancelled waiters drop their reference. The cache-miss/flight-removal race is closed by checking cache/flight under the same RangeReader lock. This avoids releasing a reservation while a caller still reads the underlying byte slice.
- **Code changes — fMP4 peak accounting:** Replaces the earlier incremental-difference reservation with a separate TryReserve for the entire estimated encoded output while the source cluster reservation remains live. EncodedSegment owns both reservations; HLS still defers Release until after writeHLS returns. The updated test rejects a budget that could fit max(source,output) but not their sum, then verifies exact-sum admission and complete release.
- **Root cause/motivation:** #365 found two incomplete budget edges: RangeReader allocated per-flight buffers before charging the process budget, and fMP4 accounted approximately max(source,output) even though source samples and encoded output coexist during muxing.
- **Status:** **Both identified R2 working-set gaps addressed in production code and regression tests.**
- **Classification:** Process memory admission; cache/flight lifetime; read leases; fMP4 peak allocation accounting.
- **Pros/cons:** Moves reservation before source allocation/network read, evicts retained cache entries to make room, supports cancellable wait under transient pressure, keeps cached entry charges until readers release, and separately charges simultaneous source and output fMP4 working sets. The cache read lease and flight waiter bookkeeping substantially increase concurrency complexity: correctness depends on increment/decrement symmetry across cache hits, failed flights, cancellation, publication, eviction, clear and multiple waiters. The new tests cover rejection-before-fetch, LRU eviction for a new buffer, cancellation while waiting and delayed release after an active reader. Further stress/race testing remains important.
- **Tests/validation:** Adds TestRangeReaderReservesBlockBeforeFetching, TestRangeReaderEvictsCachedBlockBeforeReservingFetch, TestRangeReaderCancellationWhileWaitingForBudgetDoesNotFetch, TestBudgetedBlockCacheKeepsReservationUntilReaderReleasesEvictedEntry and TestMediaSegmentBudgetedCountsSourceAndOutputWorkingSetsTogether. Agent log reports CI #304 only for the filename literal fix, not for this #377 memory code. Exact-SHA check-runs for #377 returned zero; no CI pass claimed.
- **Follow-up:** Ensure the next scheduled CI includes race coverage for multiple waiters, cancellation, cache eviction/clear and Service close; keep source+output reservation lifetime alive through actual HLS response completion.

## Commit #378 — record progress for CI run 48127010449 after the filename test correction

- **SHA:** [8988ff7bea67b4d6640ed69e07de15c220a01fc8](https://github.com/silicon-valley-mafia/TDrive/commit/8988ff7bea67b4d6640ed69e07de15c220a01fc8)
- **Message/date:** U1: record CI 304 progress [skip ci] — Deepesh J, 2026-12-08 18:26:32 UTC.
- **Files:** .review/AGENT-LOG.md; 18 additions.
- **Code changes:** Records interim job state for run 48127010449 on #376: static/vulnerability, browser contracts, tests/frontend, Android, Windows, race and generated bindings completed successfully; Linux Wails was still in progress; macOS, iOS and WebKit remained queued at that poll.
- **Root cause/motivation:** Track whether the corrected Go test file restores build/test execution after two previous parser failures.
- **Status:** **Agent-log progress snapshot only.**
- **Classification:** CI bookkeeping; compile-fix validation.
- **Pros/cons:** Shows the core compile/test lanes succeeding while correctly keeping the remaining platform jobs queued/in progress. A progress snapshot cannot be used as final CI conclusion.
- **Tests/validation:** Run 48127010449 agent-log snapshot. Exact-SHA check-runs returned zero.
- **Follow-up:** #379 gives final test-gate accounting; #380 corrects final macOS/iOS status to cancelled rather than queued.

## Commit #379 — record final CI #304 test gate results after the filename compile fix

- **SHA:** [485e37d2536e70d8903d195e76d07f688341ea41](https://github.com/silicon-valley-mafia/TDrive/commit/485e37d2536e70d8903d195e76d07f688341ea41)
- **Message/date:** U1: record CI 304 test gate results [skip ci] — Deepesh J, 2026-12-08 18:28:54 UTC.
- **Files:** .review/AGENT-LOG.md; 23 additions.
- **Code changes:** Records the completed job snapshot for run 48127010449 on #376. Tests/frontend (Go tests/vet, frontend typecheck/lint/coverage/build), static/vulnerability, targeted race, generated bindings, browser contracts, Android, Linux Wails/AppImage and Windows Wails/installer passed. macOS Wails and iOS were cancelled; WebKit remained queued; Windows Store sideload was skipped by draft-PR conditions. It asks whether iOS cancellation should be rerun on the same workflow or remain an unresolved platform gate.
- **Root cause/motivation:** Close out the Go parser fix and differentiate executed green jobs from cancellations and unexecuted WebKit.
- **Status:** **CI closeout for the test-fixture compile failure; platform gate still unresolved.**
- **Classification:** CI test gate; platform job status; reviewer question.
- **Pros/cons:** Records that the malformed source no longer blocks all jobs and the tests/frontend, race, static and major native lanes passed. MacOS/iOS cancellations are not passes, and WebKit was not executed; the later #380 correction confirms final statuses more precisely.
- **Tests/validation:** Run 48127010449 agent-log report. Exact-SHA check-runs returned zero; the evidence is source-log reported and tied to #376's tested head.
- **Follow-up:** #380 corrects the final queued-vs-cancelled status. A later run is still needed for current #377 memory changes and unresolved native platform gates.

## Commit #380 — correct final CI #304 macOS/iOS/WebKit job states

- **SHA:** [ab9177700e01b7d1c28104f6b4966d6fe6726310](https://github.com/silicon-valley-mafia/TDrive/commit/ab9177700e01b7d1c28104f6b4966d6fe6726310)
- **Message/date:** U1: correct CI 304 platform job states [skip ci] — Deepesh J, 2026-12-08 18:30:12 UTC.
- **Files:** .review/AGENT-LOG.md; 26 additions.
- **Code changes:** Corrects the earlier #379 snapshot: final run 48127010449 states macOS Wails build was **cancelled**, iOS build was **cancelled**, WebKit media contracts remained **queued**, Linux Wails/AppImage passed, and the other executed jobs passed. Windows Store sideload was skipped. It asks the reviewer to rerun macOS/iOS or accept them as unresolved platform gates; it explicitly does not count either cancellation as a pass.
- **Root cause/motivation:** The earlier report used a pre-completion snapshot and inaccurately described macOS/iOS as queued. This log captures the final job state.
- **Status:** **CI bookkeeping correction only.** No product code changed.
- **Classification:** CI result correction; platform verification status.
- **Pros/cons:** Fixes the distinction between cancelled and queued: macOS/iOS had started and were cancelled; WebKit had not run. It avoids overstating platform readiness. No rerun result appears in this commit.
- **Tests/validation:** Agent-log report for run 48127010449 on #376: Go/frontend tests, vet, race, static, bindings, browser, Android, Linux and Windows passed; macOS/iOS cancelled; WebKit queued; Store skipped. Exact-SHA check-runs returned zero.
- **Follow-up:** Obtain reviewer decision/requeue for macOS and iOS; run WebKit; and obtain a later exact-head CI run for #377's range/fMP4 memory ownership changes.


## Commit #381 — bound URL-import input size in backend and frontend

- **SHA:** [2442fc367d8671dae2edb80e7be7f7bdf67ce170](https://github.com/silicon-valley-mafia/TDrive/commit/2442fc367d8671dae2edb80e7be7f7bdf67ce170)
- **Message/date:** U1: bound URL input size — Deepesh J, 2026-12-08 18:36:47 UTC.
- **Files:** .review/AGENT-LOG.md; backend/services/file/url_download.go and tests; frontend URL-import model, parser tests and UrlImportModal.svelte; 127 additions and 8 deletions.
- **Code changes:** Adds an 8 KiB UTF-8 byte cap to the backend raw URL string, checked before trim/parse or network activity. The frontend exports `MAX_URL_IMPORT_URL_BYTES = 8 << 10` and an aggregate text bound of `20 * (8 KiB + newline)`. A byte-count helper handles ASCII, two-byte code points, three-byte code points and surrogate pairs without allocating an encoded copy. The parser rejects aggregate overflow before parsing; scans newline positions rather than calling split() to avoid an unbounded intermediate array; checks each line before URL parsing; skips overlong lines while retaining valid siblings; and caps stored invalid diagnostics at 20. The modal blocks submit on aggregate overflow and displays warnings for overlong lines/invalid URLs.
- **Root cause/motivation:** The Wails backend accepted arbitrarily large raw strings before parsing, while frontend paste handling split and retained the entire input and all invalid raw lines before enforcing the 20-item import limit. This left an avoidable memory/CPU amplification boundary ahead of otherwise bounded URL processing.
- **Status:** **Input-boundary hardening implemented; verification pending at this commit.** The agent log says tests were not yet run and the next unsuppressed PR CI was the verification gate.
- **Classification:** Input size limit; parser memory bound; frontend/backend contract; denial-of-service reduction.
- **Pros/cons:** Enforces consistent per-URL and aggregate limits at both trust boundaries and bounds retained diagnostics. Oversized individual lines are skipped rather than invalidating otherwise valid siblings. The frontend uses a hand-written UTF-8 byte counter; it must correctly handle malformed UTF-16/lone surrogates in JS inputs, and its byte semantics should stay aligned with Go's UTF-8 `len(string)` behavior. The two new modal strings require localization.
- **Tests/validation:** Adds `TestURLDownloaderRejectsOversizedURLInput`, plus Vitest cases for exact 8 KiB acceptance/rejection, aggregate overflow and newline-heavy invalid input retaining no more than 20 diagnostic messages. Run 48132353506 (#306) is logged in #384 on this exact code head: tests/frontend, generated bindings, targeted race, static/vulnerability, browser contracts, Linux, Windows and Android passed; macOS, iOS and WebKit were queued at that snapshot. No exact-SHA check-runs were returned in this audit; CI conclusions are attributed to the source agent log.
- **Follow-up:** #384 records the core CI snapshot; confirm all platform jobs separately. Localize “The pasted URL list exceeds the text limit” and “Each URL must be 8 KiB or smaller. Oversized lines will be skipped.”

## Commit #382 — test cancellation while a shared range fetch is genuinely blocked on budget admission

- **SHA:** [2ac18abac725c61e18b6cb1064c63bad46985b2e](https://github.com/silicon-valley-mafia/TDrive/commit/2ac18abac725c61e18b6cb1064c63bad46985b2e)
- **Message/date:** test: exercise range budget cancellation — Deepesh J, 2026-12-08 18:45:15 UTC.
- **Files:** .review/AGENT-LOG.md; backend/media/range_reader.go and range_reader_test.go; 57 additions and 27 deletions.
- **Code changes:** Removes the convenience `block()` helper that returned the underlying byte slice after immediately releasing its `blockLease`. The foreground/background flight test now receives the lease, checks the bytes while the lease is still held, and releases it after comparison. The range-budget cancellation test now holds the entire aggregate budget with an external reservation, creates a RangeReader with a cancellable reader-level context, starts a live `ReadStoredAt` in a goroutine, waits until `PeakInFlight` proves a fetch flight has started, verifies the read stays blocked and issues no remote range requests while budget admission is unavailable, then cancels the reader context and requires `context.Canceled` without a remote fetch or reservation leak.
- **Root cause/motivation:** The earlier cancellation test cancelled the caller context before calling `ReadStoredAt`; it only tested immediate pre-cancellation, not cancellation of an in-flight fetch waiting for memory admission. The byte-returning helper also released the lease before the caller finished using/observing the shared-flight data, weakening the intended ownership guarantee.
- **Status:** **Test and lease-API cleanup.** The test now exercises the actual blocked-flight cancellation lifecycle; the lease must remain live during use.
- **Classification:** Memory reservation cancellation; shared range-flight lifetime; reference/lease ownership; race regression.
- **Pros/cons:** Tests the real wait-then-cancel sequence and proves no network call occurs before admission. The test uses a bounded wait/timeout and synchronizes on `PeakInFlight`, which is more meaningful than pre-cancelling. Removing the convenience helper makes call sites spell out lease handling; this reduces the chance of returning an unreserved slice but increases explicit ownership work.
- **Tests/validation:** Updates `TestRangeReaderForegroundJoinsBackgroundFlightOnTheWire` to retain `*blockLease` through byte comparison and strengthens `TestRangeReaderCancellationWhileWaitingForBudgetDoesNotFetch`. Reviewer commit #386 reports run 48134016311 on this exact head: tests/frontend, targeted race (including verbose internal/app), static/vulnerability, generated bindings, browser contracts, WebKit, iOS, Android, Linux and Windows passed; only macOS Wails was cancelled, and Windows Store sideload was skipped. Overall run conclusion was failure solely because the Mac job was cancelled. This is reviewer-log evidence; exact-SHA check-runs returned zero in this audit.
- **Follow-up:** Keep lease ownership explicit in all RangeReader callers; a returned `blockLease` must remain held until the last consumer finishes reading the referenced bytes.

## Commit #383 — record PR-base inventory and actual URL-import implementation/design

- **SHA:** [b2b742cd85f026bfd794145bbaa3693071571112](https://github.com/silicon-valley-mafia/TDrive/commit/b2b742cd85f026bfd794145bbaa3693071571112)
- **Message/date:** D: record branch baseline and URL import design [skip ci] — Deepesh J, 2026-12-08 18:53:50 UTC.
- **Files:** .review/AGENT-LOG.md; 66 additions.
- **Code changes:** Adds a source inventory against the actual PR base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` and product head `2442fc367d8671dae2edb80e7be7f7bdf67ce170`, then records the current URL-import wiring and intended U3 browser-drop expansion. It distinguishes changed files from unchanged primitives: the existing file uploader, failure classifier and upload queue were not rewritten; the new URL downloader, parser, modal and Wails bridge call through App.ImportURLToDriveFS into the existing UploadWithFailures pipeline. The log maps user menu/modal, native `files_dropped` path intake, parser, app orchestration, datadir cache staging, URL downloader, upload bridge and Telegram uploader. It records current controls (20 URL items, 8 KiB per URL, aggregate paste limit, 2 GB per file, 1 GiB free-space headroom, connection/header/idle/overall timeouts, redirect revalidation, SSRF rules and filename policy), sequential one-at-a-time URL acquisition, and the existing session queue's one active plus ten waiting batch behavior.
- **Design findings:** Current Wails native drop path delivers local paths only and routes them through existing file upload; the frontend did not yet consume DataTransfer.files bytes, text/uri-list, text/x-moz-url or HTML image/video source URLs. The log records Wails platform observations: Windows non-Files payloads can reach DOM but TDrive had no consumer; Linux WebKitGTK claims URI-list support but only translates file:// URLs to paths, silently consuming HTTP(S) URI drags; URL/HTML-only macOS WKWebView behavior was unproven. Proposed U3 ordering is OS paths, real browser Files, URL-list/Mozilla/HTML source URLs, bounded data URI media, then clear unsupported feedback. A chunked 128 KiB File/Blob bridge and backend-owned private staging are proposed, not implemented here. The source note also records that URL size cap and resumable eligibility mean current URL imports do not enter the existing resumable uploader; no backend aggregate 8 GiB URL-batch quota existed at this point; and transfer UI lacked an explicit resolving/ready-to-upload state.
- **Root cause/motivation:** Preserve a verifiable PR-base comparison and map the actual implementation before expanding to browser-native drops, rather than assuming the initial proposal still matches the branch.
- **Status:** **Design/baseline documentation only.** No product source or tests changed.
- **Classification:** Architecture inventory; PR scope baseline; U3 platform/drop design; security/limit handover.
- **Pros/cons:** Correctly distinguishes existing uploader/queue behavior from new URL acquisition and calls out platform-specific gaps instead of claiming webpage image/video drag works everywhere. It is a snapshot at #381 product head and becomes stale as the subsequent commits add queue/progress and mount-staging changes. The Wails/WebKit platform statements are the agent's source research and need platform/manual verification rather than being treated as end-user-tested behavior.
- **Tests/validation:** Review-log-only [skip ci]. It records design/test locations and states no tests were run by this commit. Exact-SHA check-runs returned zero.
- **Follow-up:** Use the documented baseline when evaluating later U2/U3 work; revisit localization, native drag delivery, data-URI/File transfer, explicit states and backend aggregate byte quotas as separate acceptance requirements.

## Commit #384 — record CI run 48132353506 for URL input bounds

- **SHA:** [c83a08b52cc0088827fab020352dfdc5162e2580](https://github.com/silicon-valley-mafia/TDrive/commit/c83a08b52cc0088827fab020352dfdc5162e2580)
- **Message/date:** D: record CI 306 results [skip ci] — Deepesh J, 2026-12-08 18:55:53 UTC.
- **Files:** .review/AGENT-LOG.md; 22 additions.
- **Code changes:** Adds final job-state bookkeeping for run 48132353506 on code head `2442fc367d8671dae2edb80e7be7f7bdf67ce170` (#381). It records Tests and frontend build (Go tests/vet and frontend checks/build), generated bindings, targeted race, static/vulnerability analysis, browser contracts, Linux Wails, Windows Wails and Android as passed. macOS Wails, iOS simulator/device build and WebKit media contracts were still queued at the time of the note and are explicitly not counted as passes. No executed job was reported failed and no manual dispatch/rerun was performed.
- **Root cause/motivation:** Record actual validation outcomes for the URL text boundary change while distinguishing incomplete platform lanes.
- **Status:** **CI bookkeeping only.** No product code changed.
- **Classification:** CI evidence; platform verification state.
- **Pros/cons:** Documents the successful core/test/build matrix without claiming all platforms passed. It is tied to #381, not later #382–#390 commits, and queued jobs are unresolved rather than green.
- **Tests/validation:** Agent-log-reported run 48132353506; exact-SHA check-runs query returned zero in this audit. No manual rerun was recorded.
- **Follow-up:** Obtain platform job conclusions separately if the PR's acceptance criteria require macOS/iOS/WebKit coverage.

## Commit #385 — report cumulative URL-batch progress across acquisition and Telegram upload

- **SHA:** [70aa401533331b80fd0b3d0983788fc0ef9777db](https://github.com/silicon-valley-mafia/TDrive/commit/70aa401533331b80fd0b3d0983788fc0ef9777db)
- **Message/date:** U2: report cumulative URL batch progress — Deepesh J, 2026-12-08 19:00:17 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/modules/transfers.ts and transfers.dom.test.ts; 162 additions and 20 deletions.
- **Code changes:** Extends ActiveURLImportRun with `itemsDone`, `itemsTotal`, cumulative completed bytes, active-item bytes and per-item progress. Adds a single aggregate updater that publishes the settled item count and active fractional progress, reports cumulative bytes, and deliberately omits `total` because a reliable batch-wide byte total is not known at intake. For each URL, acquisition occupies the first 50% of the item's progress; Telegram upload occupies the second 50%. URL download events update the active acquisition bytes/progress; upload_start establishes the second-stage boundary, upload_progress advances through the second half, and completion/failure/cancellation settles each item once. The aggregate row is advanced during Telegram upload as well as during acquisition. It removes the previous incorrect use of `done + failures` as bytes and the use of the current URL's total as the whole batch total.
- **Root cause/motivation:** The aggregate progress row mixed file counts into the byte field, used a per-file byte total as a batch total, and stopped advancing during the Telegram send stage after acquisition completed.
- **Status:** **Progress accounting implementation and regression coverage added; initial CI revealed one incorrect test expectation.**
- **Classification:** Multi-stage transfer progress; cumulative byte telemetry; per-item and aggregate Activity state.
- **Pros/cons:** Keeps item count and bytes semantically distinct, makes aggregate progress monotonic over acquisition and upload, and avoids inventing a batch `total`. Since `total` is absent, the UI must use item-count detail rather than show a misleading byte-total pair. The 50/50 stage allocation is a progress convention, not a representation of actual byte proportions between downloading and uploading; it is intended to keep user-visible progress moving across two sequential stages.
- **Tests/validation:** Adds DOM regressions for immediate failure before byte events and for cumulative bytes/progress advancing during the second file's Telegram upload. Run 48136980777 (#307) on this head is reported in #389: Tests/frontend failed one assertion at transfers.dom.test.ts:1501 because the test expected the aggregate Activity to be `done` even though URL one correctly failed and URL two succeeded; 2,452 tests passed and one failed. Typecheck/lint passed; later test/build/Go steps in that job did not complete. Generated bindings, race, static/vulnerability, browser, Linux, Windows and Android passed; macOS, iOS and WebKit were queued. The incorrect expectation was corrected in #387. Exact-SHA check-runs returned zero in this audit; CI details are attributed to #389's agent log.
- **Follow-up:** #387 fixes the per-item/aggregate terminal-state assertions; #389 records the failing run and corrects the test oracle. Localize the added queue/progress notice strings.

## Commit #386 — reviewer holds further memory-budget scope pending owner keep/split decision

- **SHA:** [bf6fbbed16c405619ba271ff2044ed14b03f7039](https://github.com/silicon-valley-mafia/TDrive/commit/bf6fbbed16c405619ba271ff2044ed14b03f7039)
- **Message/date:** review: CI check 2ac18aba, hold RAM-budget scope until owner decides [skip ci] — silicon-valley-mafia, 2026-12-08 19:10:35 UTC.
- **Files:** .review/REVIEW.md; 7 additions.
- **Code changes:** Records reviewer status for run 48134016311 on #382: every executed job succeeded, including iOS and WebKit media contracts; only Wails macOS/arm64 was cancelled, and Windows Store sideload was skipped. Confirms the two R2 gap fixes—range-reader pre-admission and fMP4 source-plus-output accounting—remain in the branch and should not be reverted. Places a hold on further RAM-budget scope and new budget call sites until the owner decides whether the growing memory-limit/budget feature belongs in this custom-cache-location PR or should be split out. Defect fixes and CI-red fixes remain permitted.
- **Root cause/motivation:** The PR had expanded from custom cache location into a wider process memory-management effort while CI was still red/incomplete; reviewer requires an explicit owner scope decision before adding more memory consumers.
- **Status:** **Reviewer scope hold.** This is not a code fix and does not mark the already-integrated work removed or accepted.
- **Classification:** Reviewer direction; scope control; CI result; product/PR ownership gate.
- **Pros/cons:** Prevents additional unreviewed memory-budget scope creep and preserves the already-submitted fixes. The PR still contains the existing memory budget implementation; only further expansion is held. The owner decision is not included in this commit.
- **Tests/validation:** Review-only [skip ci]. Run 48134016311 is reviewer-reported on #382: all executed jobs, including iOS/WebKit, passed; macOS was cancelled; Windows Store skipped. Exact-SHA check-runs returned zero in this audit.
- **Follow-up:** Do not add further budget reservations/call sites unless owner explicitly chooses keep/split; continue unrelated defect fixes and CI corrections.

## Commit #387 — correct URL-batch test to assert partial failure state

- **SHA:** [01e8d9fdec6fa213090c9f0f3abbb4bda544e202](https://github.com/silicon-valley-mafia/TDrive/commit/01e8d9fdec6fa213090c9f0f3abbb4bda544e202)
- **Message/date:** U2: assert per-item result after partial failure [skip ci] — Deepesh J, 2026-12-08 19:12:24 UTC.
- **Files:** frontend/src/modules/transfers.dom.test.ts; 9 additions and 1 deletion.
- **Code changes:** Replaces the incorrect expectation that the aggregate Activity becomes `done` after the second URL succeeds. The test now waits for the second file's status to become done, asserts the first file is failed and the second done, asserts the aggregate Activity is failed because at least one item failed, and checks the aggregate progress reaches 100% with `itemsDone: 2` and `itemsTotal: 2`.
- **Root cause/motivation:** In #385's partial-failure scenario, URL one failed and URL two succeeded. The batch's terminal status should reflect the failed item even though all items are settled; the previous test incorrectly expected success based only on the second row.
- **Status:** **Test oracle correction only.** Production progress/Activity logic unchanged.
- **Classification:** DOM regression test; partial batch failure semantics.
- **Pros/cons:** Aligns aggregate terminal state with per-item outcomes and separately verifies progress completion. It does not change the production behavior that run #307 observed.
- **Tests/validation:** Corrects one DOM assertion set; no exact-SHA check runs returned. The next CI batch is required to prove it passes.
- **Follow-up:** #389 documents the reason for the original failure and the subsequent queue-full handling.

## Commit #388 — handle full URL-import waiting queue with a typed error and user warning

- **SHA:** [5b200c7da1ecddd0eacdd415e9054da2149cd198](https://github.com/silicon-valley-mafia/TDrive/commit/5b200c7da1ecddd0eacdd415e9054da2149cd198)
- **Message/date:** U2: handle full waiting URL queue [skip ci] — Deepesh J, 2026-12-08 19:16:00 UTC.
- **Files:** frontend/src/modules/transfers.dom.test.ts, transfers.ts, upload-queue.test.ts and upload-queue.ts; 66 additions and 5 deletions.
- **Code changes:** Exports `UploadQueueFullError` from upload-queue.ts and throws this typed error when the queue already has ten waiting batches. URL import submission wraps enqueueUpload in a try/catch: the expected capacity error shows a warning (“Upload queue is full” / “Finish or remove a waiting batch before adding another.”), stale submissions to a replaced destination are ignored, and unexpected errors are displayed as an error notice. The queue checks capacity before adding a row to the Activity store, so the overflow rejection does not add a phantom row or call the backend.
- **Root cause/motivation:** The queue throws synchronously at its 10-waiting-batch boundary, but URL-import submission previously invoked enqueueUpload without catching the throw, creating an unhandled rejection/no actionable UI feedback when the queue filled.
- **Status:** **Queue-full handling and regression tests added.**
- **Classification:** Queue admission/backpressure; typed error; user notification; DOM regression.
- **Pros/cons:** Converts a synchronous capacity rejection into a deliberate warning, keeps accepted waiting rows intact, and prevents overflow from generating an extra Activity/backend call. The UI's user-facing strings require localization. Generic queue-session-ended and unexpected failures now use a separate error-notice path.
- **Tests/validation:** Updates upload-queue unit tests to assert UploadQueueFullError and no overflow Activity. Adds a mounted DOM test with one active batch plus ten waiting batches, then a twelfth submission; it expects the warning, unchanged 11 Activity rows and no second backend request until the active batch is released, after which all accepted batches finish. Exact-SHA check-runs returned zero; this test-only/product patch is still unverified by a run in the queried data.
- **Follow-up:** #389 records queue handling and the earlier #307 failure; add translations for the warning title/body.

## Commit #389 — record CI #307 failure and U2 queue/progress handover

- **SHA:** [1eab75a2bec6a2b61327d57d28e0c158d019fc91](https://github.com/silicon-valley-mafia/TDrive/commit/1eab75a2bec6a2b61327d57d28e0c158d019fc91)
- **Message/date:** D: record CI 307 and U2 queue handling [skip ci] — Deepesh J, 2026-12-08 19:18:38 UTC.
- **Files:** .review/AGENT-LOG.md; 32 additions.
- **Code changes:** Records the final state of run 48136980777 (#307) on #385: Tests/frontend failed one assertion where the test expected the aggregate to finish `done` after URL one failed and URL two succeeded; observed `failed` is intended. Reported 2,452 passing and 1 failing test; typecheck/lint passed, but the downstream test/build/Go steps did not complete in that job. Generated bindings, targeted race, static/vulnerability, browser contracts, Linux, Windows and Android passed; macOS, iOS and WebKit were queued. Notes #387 corrects the test-only expectation; does not claim it has run green. Also records #388's typed queue-full exception, the warning behavior and the test plan, plus two new localization strings.
- **Root cause/motivation:** Preserve the actual CI failure cause and follow-up fix while documenting the independent queue-full defect and its handling.
- **Status:** **Agent-log CI and implementation handover only.** No product source changes in this commit.
- **Classification:** CI evidence; partial-batch status; queue backpressure; localization handover.
- **Pros/cons:** Distinguishes one test-oracle failure from the other passed jobs and correctly treats queued platform jobs as unresolved. Its job statuses are source-log reported; exact commit check-runs are not available through the query used in this audit.
- **Tests/validation:** Agent log reports run 48136980777 on #385, 2,452 pass / 1 failure; no exact-SHA check-runs returned. #387 and #388 remain unverified in this record.
- **Follow-up:** Validate #387's corrected assertion and #388's queue-full DOM test in a subsequent four-code-commit CI run; localize the two warning strings.

## Commit #390 — pin active mount-write staging to the selected cache volume

- **SHA:** [ee03d361a28b86fa405d6c3a2a8a859e4901bd10](https://github.com/silicon-valley-mafia/TDrive/commit/ee03d361a28b86fa405d6c3a2a8a859e4901bd10)
- **Message/date:** fix: pin mount staging to selected cache volume [skip ci] — Deepesh J, 2026-12-08 19:19:42 UTC.
- **Files:** .review/AGENT-LOG.md; backend/datadir/datadir.go and tests; mountadapter constructor; mountcontroller writer; mountscratch/store.go and tests; mountwrite coordinator/staging code and tests; 629 additions and 18 deletions.
- **Code changes:** Adds `datadir.OpenCacheDir()`, which refuses an unavailable selection, resolves CacheDir, opens it as `*os.Root`, verifies the descriptor and current pathname identify the same real directory, validates the selected custom volume, then rechecks the path identity and that the selected cache preference has not changed during the operation. `engineWriterBuilder.Build` obtains this pinned cache root and passes it as a parent handle plus relative `mount-staging/<driveID>` path through mountadapter into the mountwrite coordinator/staging store. The builder closes its borrowed parent handle after adapter construction; the staging store opens and owns its own pinned child root.
- **mountscratch changes:** Config accepts `ParentRoot` and `RootRelative`. NewStore's pinned mode creates/traverses components relative to the supplied root, rejects empty/dot/dotdot/absolute paths and symlink/non-directory components, opens each component with OpenRoot, verifies SameFile against the relative entry and applies private directory permissions through the opened handle. The final `*os.Root` is retained. New FilePath returns a display/recovery pathname only; CreateExclusive, Open, Lstat and Remove use the pinned root, not that absolute path. Store.Close releases the root descriptor safely and rootMu coordinates individual I/O operations against close. Startup quota scan reads directory entries relative to the root.
- **mountwrite integration:** DiskStagingConfig forwards the parent handle/relative root, DiskStagingStore exposes Close and uses scratch.FilePath only for the staged object's absolute recovery/display path. Active file create/open/stat/removal now route through scratch root-relative operations. Coordinator.Close first drains active operations and then closes a closeable staging store exactly once, so the pinned directory stays alive throughout accepted writes and releases on orderly shutdown. Legacy staging roots retain their pre-existing guarded recovery path.
- **Root cause/motivation:** The writer previously retained only the absolute staging path. If a removable custom cache volume was unmounted after writer construction, subsequent path-based CreateExclusive/Open/Lstat/Remove could resolve at the same mount-point path on the underlying filesystem and write/delete unrelated files there.
- **Status:** **Large production filesystem-race hardening for active mount-write staging.** The source log explicitly marks Phase A F4 as in progress; this commit does not prove the entire Phase A acceptance matrix or PR readiness.
- **Classification:** Removable-volume safety; descriptor-relative I/O; staging root lifecycle; coordinator drain/close; symlink/path replacement defense.
- **Pros/cons:** Binds active mount staging to the selected cache directory inode across unmount/path replacement and rejects symlinked root components. Keeps absolute file paths only for durable journal/recovery compatibility while avoiding them for active I/O. It adds substantial lifetime/concurrency complexity: all active operations must be drained before Close, errors from Close must be retained/reported, and any caller bypassing Coordinator.Close could attempt I/O after the root closes. The replacement-root tests skip Windows because renaming an opened directory is unsupported in this test setup; Windows still needs native behavior/CI evidence.
- **Tests/validation:** Adds tests for cache-root/staging-root replacement, symlinked root components, root-relative create/open/lstat/remove and closed-store rejection, plus coordinator close draining/releasing the pinned root. Source agent log says local execution was blocked: repository requires Go 1.26.11 while the available local Go was 1.23.2; it does not claim local test success. Exact-SHA check-runs returned zero. The run 48134016311 recorded in the same log was on the earlier #382 head, not this #390 code. Its completed jobs passed, but macOS was cancelled; that run is not validation of #390.
- **Follow-up:** Run the full Go/race and native platform matrix on a head containing #390. Verify every writer construction/teardown path reaches coordinator Drain/Close; inspect any error path where adapter construction or unmount may retain/close roots. Ensure Windows behavior is validated without relying on POSIX rename tests.


## Commit #391 — reject a replaced staging display path during pinned-store construction

- **SHA:** [eeb4f5a20083a260d58dfc63eefd715f7600ca86](https://github.com/silicon-valley-mafia/TDrive/commit/eeb4f5a20083a260d58dfc63eefd715f7600ca86)
- **Message/date:** fix: reject replaced staging root paths [skip ci] — Deepesh J, 2026-12-08 19:20:54 UTC.
- **Files:** .review/AGENT-LOG.md; backend/mountscratch/store.go and store_test.go; 51 additions.
- **Code changes:** In the ParentRoot/RootRelative path of NewStore, after openOrCreateRoot returns its child descriptor, the code stats the opened root and Lstats the caller-visible absolute staging path. It requires the path to be a real directory (not symlink) and SameFile with the opened root. If stat/path lookup fails or identity differs, it closes the root handle and refuses construction with ErrInvalidConfig or a wrapped OS error. Adds TestNewStoreRejectsDisplayPathReplacedDuringConstruction: opens the parent, moves the parent directory aside, creates a replacement directory at the original absolute path, then verifies NewStore rejects the mismatch instead of returning a store whose recovery/display path names a different directory from its active pinned root.
- **Root cause/motivation:** #390 pinned active file I/O to the opened cache/staging root, but the absolute Root path is still persisted in the mount-write journal and exposed as a recovery/display path. If that path was replaced between opening the parent and child, the store could perform active I/O safely on the old inode while recording a path that later resolves to an unrelated directory.
- **Status:** **Path identity correction for pinned-store construction.**
- **Classification:** Filesystem race; opened-root/display-path consistency; durable recovery path integrity.
- **Pros/cons:** Adds the missing second identity check and closes the root on rejection. It intentionally fails construction even though the active descriptor might still be safe, because the absolute journal/recovery path would be ambiguous. The replacement test skips Windows because renaming an opened directory is not supported in the test setup.
- **Tests/validation:** Adds TestNewStoreRejectsDisplayPathReplacedDuringConstruction. The agent log says the F4 regression tests were still pending the next CI batch; no local Go execution is claimed. Exact-SHA check-runs returned zero.
- **Follow-up:** #394 adds broader long-path/concurrency and pinned-root test inventory; #395 verifies the close lifecycle while an operation remains active.

## Commit #392 — enforce an 8 GiB backend-owned cumulative URL batch download budget

- **SHA:** [8a9f1f5b763c5adfe70f331ca37193e161bd1f1f](https://github.com/silicon-valley-mafia/TDrive/commit/8a9f1f5b763c5adfe70f331ca37193e161bd1f1f)
- **Message/date:** U2: enforce cumulative URL batch byte budget — Deepesh J, 2026-12-08 19:23:44 UTC.
- **Files:** backend/services/file/url_download.go and tests; frontend/src/api/files.ts, transfers.ts and DOM tests; internal/app/app.go; new internal/app/url_import_budget.go and tests; 293 additions and 9 deletions.
- **Code changes:** Adds an App-owned URL import budget with an 8 GiB cumulative acquisition ceiling. BeginURLImportBatch creates a cryptographically random 128-bit token (32 hex characters), rejects a second concurrently active batch and resets the count for a new token. EndURLImportBatch releases the active token. A 24-hour idle expiry allows a later batch to replace an abandoned token if the frontend fails to call End. ImportURLToDriveFS now requires this opaque token, acquires the active batch lease and returns the remaining quota plus a per-chunk ConsumeBytes callback. The budget mutex is held from acquisition through the URL download and Telegram upload; the callback charges each actual stream chunk before it is written to staging. The URLDownloader gains MaxBytes and ConsumeBytes hooks; a batch that has less quota remaining than the ordinary 2 GB per-file cap uses that lower remaining amount as its per-request maximum, and any exceeded remainder maps to the explicit 8 GiB batch-limit error. Partial staging is removed by the downloader when the callback rejects a chunk.
- **Frontend lifecycle:** Adds BeginURLImportBatch/EndURLImportBatch Wails wrappers and passes the token with each ImportURLToDriveFS call. uploadURLBatch begins one batch token around its sequential items and ends it in its finalization path. The backend, not the renderer, owns the cumulative byte counter, so the quota cannot be bypassed by spoofed or absent progress events.
- **Root cause/motivation:** Before this change, the URL importer limited each resource individually and processed items sequentially but had no backend-enforced aggregate acquisition ceiling for the entire 20-item batch. Per-file caps do not bound total staged bytes across one batch.
- **Status:** **Backend aggregate quota implemented, with follow-up lifecycle and test corrections in #393–#398.**
- **Classification:** Resource quota; server-side accounting; opaque capability token; download admission; Wails API extension.
- **Pros/cons:** Charges actual bytes before writing, enforces a cumulative 8 GiB ceiling independently of renderer state, and maps remaining quota into a smaller per-file limit. The mutex is intentionally held through both download and Telegram send, serializing access and preventing Begin/End or another bridge call from racing the remaining-byte calculation; this also means the global App batch token is a single-active-batch resource. If the frontend fails to end a token, the 24-hour expiry is the recovery path. Every downloaded byte remains charged even when a later upload fails, which matches cumulative network intake rather than “currently retained cache” accounting. No rollback of acquired bytes is intended.
- **Tests/validation:** Adds URL downloader coverage proving the ConsumeBytes callback is invoked before staging writes and rejects at a test quota without leftover files; adds batch-budget tests for cumulative use, 7 GiB then 1 GiB remaining, over-limit rejection, token overlap and idle expiry. Exact-SHA check-runs returned zero. Run 48141561129 (#308) is reported in #399 on this head: Tests/frontend failed because generated bindings and all test mocks had not been updated; generated bindings job failed for the same mismatch; browser contracts, Linux, Windows, Android and static/vulnerability passed; race was still in progress at the snapshot; macOS, iOS and standalone WebKit were queued. This run did not verify the new Go budget tests because the main job stopped at frontend coverage.
- **Follow-up:** #393 fixes token release before queue wake; #396 syncs generated bindings; #397–#398 update all test mock factories and expectations; #399 records the CI failures and scope/budget accounting.

## Commit #393 — release URL-batch quota before waking the next queued batch

- **SHA:** [56db9ae56007f265e5ca7ba7b1ada224249df4df](https://github.com/silicon-valley-mafia/TDrive/commit/56db9ae56007f265e5ca7ba7b1ada224249df4)
- **Message/date:** U2: release URL batch lease before waking queue — Deepesh J, 2026-12-08 19:25:06 UTC.
- **Files:** backend/services/file/url_download.go; frontend/src/api/files.ts, transfers.ts and DOM tests; 12 additions and 6 deletions.
- **Code changes:** Moves the ConsumeBytes field comment to the field itself, and changes the TypeScript Wails binding types for BeginURLImportBatch and EndURLImportBatch to reuse generated wrapper return types. In uploadURLBatch's finally path, it no longer wakes sessionUploadQueue immediately when clearing the active run. Instead it records whether a wake is needed, awaits EndURLImportBatch to release the backend single-active-batch token, and only then wakes the queue. The dashboard-teardown test is changed to model two independent batches/tokens and asserts the first End call occurs before the second Begin call.
- **Root cause/motivation:** The queue was being woken while the backend batch token was still active. The next queued URL batch could therefore call BeginURLImportBatch and receive errURLImportBatchActive even though the previous batch's UI activity had already been cleared.
- **Status:** **Batch-lease/queue ordering correction.**
- **Classification:** Queue scheduling; backend resource-lease lifecycle; API type alignment; race/ordering test.
- **Pros/cons:** Makes the next queue task runnable only after the single-active-batch capability is released and checks the ordering explicitly. EndURLImportBatch is awaited during finalization, so a slow/failed release can delay queue wake; the code catches and notifies on release error before continuing to wake. The test initially retained one-batch expectations and required #398's correction when the second queued batch was properly modelled.
- **Tests/validation:** Updates the transfer DOM test to expect two Begin/End tokens and check ordering, but its intermediate assertions are corrected again in #398. Run 48141833731 (#309) is reported in #399 on this head: Tests/frontend failed because multiple test mocks lacked Begin/End exports and the teardown test still expected one lease; generated bindings failed because they had not yet been synchronized; race, browser, Linux, Windows, Android and static passed; macOS, iOS and WebKit were queued. Exact-SHA check-runs returned zero.
- **Follow-up:** #398 adjusts the dashboard teardown expectation to two tokens; #399 records the failures and the corrective binding/mock commits.

## Commit #394 — add adversarial tests for pinned mount-staging paths, Unicode paths and concurrency

- **SHA:** [f5649414900763779d936a72104b7a45cae48fe3](https://github.com/silicon-valley-mafia/TDrive/commit/f5649414900763779d936a72104b7a45cae48fe3)
- **Message/date:** test: cover pinned staging paths and concurrency [skip ci] — Deepesh J, 2026-12-08 19:25:44 UTC.
- **Files:** .review/AGENT-LOG.md and backend/mountscratch/store_test.go; 96 additions.
- **Code changes/tests:** Adds TestPinnedStoreSupportsUnicodeLongPathsAndConcurrentOperations. It constructs a multicomponent staging root containing Unicode directory names, seeds an existing file and opens a pinned Store with AccountExisting enabled. It checks startup quota accounting, then launches 24 concurrent exclusive file creates with Unicode filenames and verifies the final directory contains the seeded file plus all 24 new files. The agent log adds a broad F4 source-review matrix: invalid config, missing/unmounted volume, replacement after open, child-root replacement during construction, symlink component, Unicode/long paths, concurrency, close/unmount ordering, Windows vs Unix behavior, legacy root recovery, other mountscratch constructor, cache-switch/logout interactions and the no-RAM-budget-scope rule. It also records that only mountwrite/staging.go and mountdav/resume.go instantiate mountscratch in production; mountdav retains a path-only private temp root and is not forced into the new custom-cache pinning path.
- **Root cause/motivation:** The #390/#391 root-pinning implementation adds new handle lifetime, concurrency and path-shape behavior that should be checked independently of the primary rename race test.
- **Status:** **Test-only and review-inventory extension.** F4 tests are authored but still pending CI in this log entry.
- **Classification:** Filesystem regression; Unicode/long-path compatibility; concurrent descriptor operations; implementation review matrix.
- **Pros/cons:** Exercises concurrent operations and non-ASCII path components against an opened root and verifies existing-file accounting. The primary replacement tests continue to skip Windows; Windows compile/runtime behavior therefore remains a CI/device question. The log states local Go 1.23.2 cannot run the repository's Go 1.26.11 test suite.
- **Tests/validation:** Adds TestPinnedStoreSupportsUnicodeLongPathsAndConcurrentOperations. Test is authored only; no local or CI pass is claimed in this commit. Exact-SHA check-runs returned zero.
- **Follow-up:** #395 tests coordinator Close waiting for active operations before closing the pinned staging descriptor; the next budgeted CI head should include the full F4 adversarial suite.

## Commit #395 — verify coordinator Close drains active writes before closing pinned staging

- **SHA:** [eb6d3d9260caed52b71a2c49c0a614205b373792](https://github.com/silicon-valley-mafia/TDrive/commit/eb6d3d9260caed52b71a2c49c0a614205b373792)
- **Message/date:** test: verify mount staging closes after drain — Deepesh J, 2026-12-08 19:27:16 UTC.
- **Files:** .review/AGENT-LOG.md and backend/mountwrite/coordinator_test.go; 134 additions.
- **Code changes/tests:** Adds TestCoordinatorCloseWaitsForActiveOperationBeforeClosingPinnedStagingRoot. It creates a real SQLite journal and pinned DiskStagingStore, starts a Move whose remote commit blocks on a channel, then begins Coordinator.Close. The test waits until the coordinator has stopped accepting new work while one operation remains active, verifies Close has not returned, and performs a create/remove probe through the staging root to prove the descriptor remains usable while the admitted mutation is still active. It then releases the remote commit, requires Move and Close both to complete, and verifies a subsequent staging create returns mountscratch.ErrClosed. The test includes a bounded context and cleanup that releases the blocked operation and closes the coordinator.
- **Root cause/motivation:** #390 added a pinned descriptor that must remain open through all in-flight staging, rollback and recovery operations. Closing it before Drain completes would turn orderly teardown into a mid-operation failure; never closing it would leak the selected cache root descriptor.
- **Status:** **Lifecycle regression test added; this is the fourth code commit in the F4 batch and the commit message intentionally omits [skip ci] to trigger CI.**
- **Classification:** Coordinator drain semantics; pinned-root lifetime; shutdown concurrency.
- **Pros/cons:** Tests the important overlap between an active remote mutation and Close rather than only checking a simple close call. It verifies both continued access during drain and rejection after close. It relies on the fake remote's commit barrier and bounded timeouts; platform rename tests remain separate.
- **Tests/validation:** Adds TestCoordinatorCloseWaitsForActiveOperationBeforeClosingPinnedStagingRoot. The agent log says this commit was intended as the fourth code commit after run #307 and to trigger the next CI validation; no exact-SHA check-runs were returned in this audit. No test pass is claimed.
- **Follow-up:** Inspect the next workflow's Go/race and native platform results for the combined #390–#395 F4 changes, especially Windows where rename-based tests are skipped.

## Commit #396 — sync generated Wails bindings for URL-batch methods

- **SHA:** [56660ab3efdd8a93675a2e85daf5f107c2dc2e40](https://github.com/silicon-valley-mafia/TDrive/commit/56660ab3efdd8a93675a2e85daf5f107c2dc2e40)
- **Message/date:** U2: sync generated bindings from CI job 147745271445 [skip ci] — Deepesh J, 2026-12-08 19:27:53 UTC.
- **Files:** frontend/bindings/TDrive/internal/app/app.ts; 17 additions and 2 deletions.
- **Code changes:** Adds generated BeginURLImportBatch and EndURLImportBatch exports with Wails call IDs 3982248209 and 933438785. Updates ImportURLToDriveFS's generated signature to take the fifth batchID parameter and forwards it to call ID 1051156902. Adds the generated method comments from the backend methods.
- **Root cause/motivation:** CI #308/#309 generated-bindings jobs failed because the backend API signature had changed but the checked-in Wails TypeScript binding had not yet been synchronized.
- **Status:** **Generated binding update.** The commit message says the definitions were copied from CI job 147745271445; no local generator execution is claimed.
- **Classification:** Wails generated API; frontend/backend signature synchronization.
- **Pros/cons:** Brings the checked-in TypeScript surface in line with the Go bridge and gives the new methods the IDs from the CI-generated output. The generated-binding job must still pass on a later exact head; manually copying the artifact does not substitute for that verification.
- **Tests/validation:** No tests changed. The source log identifies job 147745271445 as the generated artifact source; #399 reports the earlier generated-binding job failed on missing exports. Exact-SHA check-runs returned zero.
- **Follow-up:** #397–#398 add the new exports to test mocks throughout the frontend; a subsequent CI run must verify generated bindings remain in sync.

## Commit #397 — add URL-batch Wails methods to additional frontend test mocks

- **SHA:** [ed10ece1d299542e042282440401fc2c7b74429c](https://github.com/silicon-valley-mafia/TDrive/commit/ed10ece1d299542e042282440401fc2c7b74429c)
- **Message/date:** U2: add URL lease exports to API test mocks [skip ci] — Deepesh J, 2026-12-08 19:34:21 UTC.
- **Files:** frontend/src/api.media.test.ts, main.dom.test.ts, modules/delete.dom.test.ts and transfers.android-folder.dom.test.ts; 8 additions.
- **Code changes:** Adds BeginURLImportBatch and EndURLImportBatch mock exports to the hoisted Wails binding factories used by media API, main entry, delete modal and Android folder transfer tests.
- **Root cause/motivation:** #392 expanded the frontend bridge surface with two mandatory batch-lease methods. Test modules that mock the entire generated App binding must expose these methods even when the scenario under test does not invoke URL import, otherwise module initialization/type access can fail.
- **Status:** **Test-mock compatibility fix only.** No production behavior changes.
- **Classification:** Frontend test harness; generated-binding mock completeness.
- **Pros/cons:** Repairs four mock factories without changing the URL-import logic. Additional binding mocks elsewhere still needed the same update; #398 handles the remaining identified files.
- **Tests/validation:** No test case added and no exact-SHA workflow result returned. [skip ci] as a test-harness-only commit.
- **Follow-up:** #398 updates the remaining download/update mocks and corrects the two-batch lease expectation in the dashboard teardown test.

## Commit #398 — complete URL-batch mock coverage and correct two-batch lease assertions

- **SHA:** [cf082379d272a404da41497500336932036b9e35](https://github.com/silicon-valley-mafia/TDrive/commit/cf082379d272a404da41497500336932036b9e35)
- **Message/date:** U2: cover URL leases in remaining frontend mocks [skip ci] — Deepesh J, 2026-12-08 19:34:57 UTC.
- **Files:** frontend/src/modules/transfers.dom.test.ts, transfers.download-destination.dom.test.ts, transfers.download.dom.test.ts and updates.dom.test.ts; 8 additions and 2 deletions.
- **Code changes:** Adds BeginURLImportBatch and EndURLImportBatch to the remaining download-destination, download, and update test mock factories. Updates the dashboard teardown test to expect two Begin calls and two End calls because two accepted URL batches run sequentially and each obtains/releases its own token. It also checks that the first End is ordered before the second Begin, ensuring queue wake does not race the backend active-token state.
- **Root cause/motivation:** The generated binding API expanded in #392, and #393 correctly changed each queued batch to get its own lease. Existing mocks and a test still encoded the old one-batch assumption, causing the #309 frontend coverage failures.
- **Status:** **Test-mock and expectation correction.** No production logic changed.
- **Classification:** Frontend integration-test compatibility; queue/lease sequencing assertion.
- **Pros/cons:** Completes identified mock exports and now tests the required begin/end ordering across sequential queued batches. The patch shows duplicated Begin/End count assertions in the dashboard test after the replacements; harmless but redundant test assertions that could be simplified.
- **Tests/validation:** Updates the teardown test and three mock factories; no test execution claimed. Exact-SHA check-runs returned zero.
- **Follow-up:** A later CI run must prove the generated bindings and all frontend mock factories are now complete; #399 records the previous failures and cadence deviation.

## Commit #399 — record CI #308/#309 failures, generated-binding sync and budget-cadence deviation

- **SHA:** [57edbd7aaf362acb6f96d49e8bc9e4434f8d5255](https://github.com/silicon-valley-mafia/TDrive/commit/57edbd7aaf362acb6f96d49e8bc9e4434f8d5255)
- **Message/date:** D: record CI 308/309 and U2 mock corrections [skip ci] — Deepesh J, 2026-12-08 19:36:38 UTC.
- **Files:** .review/AGENT-LOG.md; 53 additions.
- **Code changes:** Documents run 48141561129 (#308) on #392: Tests/frontend failed because generated bindings and Vitest mock factories had not been updated; Generated bindings also failed for missing BeginURLImportBatch/EndURLImportBatch and the fifth ImportURLToDriveFS parameter. Browser contracts, Linux, Windows, Android and static/vulnerability passed; targeted race was still in progress; standalone WebKit, macOS and iOS were queued. Documents run 48141833731 (#309) on #393: Tests/frontend failed in coverage across eight files, due seven incomplete App-binding mocks and the teardown test expecting one lease although the second queued batch correctly began another; Generated bindings failed for the same not-yet-synced declarations. Race, browser, Linux, Windows, Android and static passed; macOS, iOS and standalone WebKit were queued. It records #396 as the binding artifact sync from job 147745271445 and #397/#398 as mock/test corrections, explicitly without claiming those fixes had passed.
- **CI-budget accounting:** The agent log says the four code changes it counted after run #307 were #387, #388, #392 and #393; #392 unexpectedly triggered #308 because it lacked the required [skip ci] marker, and #393 also triggered #309 as the next code commit. The log acknowledges this produced two workflows in the intended four-code-commit interval and says no manual rerun/dispatch was performed. It records #396–#398 as three subsequent [skip ci] code/test commits and says the next fourth code commit is the next budgeted CI checkpoint, subject to the active directive. The #390–#395 F4 work was tracked in a separate batch/handover section in this history; do not infer a single globally reconciled run counter from this note alone.
- **Root cause/motivation:** Preserve the two frontend/binding failures, corrective steps and the unexpected workflow-trigger accounting for review.
- **Status:** **Agent-log evidence and execution-process correction only.** No product code changed.
- **Classification:** CI report; generated binding issue; frontend test mocks; CI budget/process compliance.
- **Pros/cons:** Explains why both runs failed and does not misstate queued platform jobs as passed. It clearly admits the `[skip ci]` budget mistake. The mock fixes and bindings remain pending validation at this point in history.
- **Tests/validation:** Agent-log-reported runs #308/#309 as above; exact-SHA check-runs returned zero in this audit. The note says no manual dispatch or rerun. The next exact-head workflow is needed to validate #396–#398.
- **Follow-up:** Verify binding generation and frontend coverage on a later run; reconcile CI budget using actual code commits and workflow head SHAs, rather than relying on the agent's informal stream-specific count.

## Commit #400 — record updated U2 security/design assessment and pinned Wails beta.22 drop-delivery research

- **SHA:** [04d61526eb9fe4d58f6bc53a8cbda383c28819d3](https://github.com/silicon-valley-mafia/TDrive/commit/04d61526eb9fe4d58f6bc53a8cbda383c28819d3)
- **Message/date:** D: record U2 research delta and Wails drop delivery [skip ci] — Deepesh J, 2026-12-08 19:43:41 UTC.
- **Files:** .review/AGENT-LOG.md; 23 additions.
- **Code changes:** Re-reads the security/reliability and verification proposals and the browser file-intake/drag-drop/clipboard issue, then records the current implementation at head 57edbd7. Confirms U2 now has a backend-enforced 8 GiB cumulative acquisition budget, per-file 2 GB cap and 1 GiB free-space headroom, 20 URL item limit, single active queue worker plus ten waiting batches, typed queue-full warning, per-item partial-failure reporting and nonretryable outcome_unknown for ambiguous send outcomes. It records non-2xx and HTML/XHTML response rejection, MIME sniffing and content checks. It explicitly identifies the remaining physical-filename deviation: the sanitized remote filename remains the on-disk staging basename because Telegram upload code derives the uploaded filename from filepath.Base; converting to opaque physical names requires a separate trusted display-name parameter.
- **Wails drag/drop research:** On the pinned Wails v3.0.0-beta.22 tag, TDrive's Linux CI builds with GTK3. The Wails GTK3 native hook treats any text/uri-list as a file drag, claims the drop and forwards only entries that g_filename_from_uri can turn into local paths; an HTTPS URI list can be consumed before WebKit DOM listeners see it. The GTK4 alternative uses GDK_TYPE_FILE_LIST and is also a native file-path API, not a general URL/HTML payload adapter. Windows WebView2 AllowExternalDrop controls external and internal HTML5 drag/drop together; the Wails file-drop hook handles filesystem objects/paths, while arbitrary URL/HTML payload delivery to the DOM remains a manual question. macOS beta.22 overlays WKWebView with a native drag helper registered for NSFilenamesPboardType only; this code proves Finder filename drops but not webpage URL/HTML delivery to DOM. The agent log asks the reviewer whether a narrowly scoped GTK3 native URI forwarding patch/fork is in scope; it explicitly does not create a Wails fork or claim cross-platform web URL drops.
- **Root cause/motivation:** U2 implementation has changed since the earlier branch inventory, and U3's browser payload acceptance depends on what the pinned Wails native platform hooks actually deliver. This update replaces broad assumptions with source findings tied to the exact dependency tag and CI GTK3 build.
- **Status:** **Research/architecture log only.** No product code or tests changed; Linux browser URI-list and Windows/macOS DOM delivery remain unresolved questions.
- **Classification:** Security/architecture delta; U2 resource guarantees; Wails platform drag/drop research; scope decision request.
- **Pros/cons:** Accurately separates the new backend quota from still-unimplemented U3 File/Blob, HTML/URI and clipboard intake. Provides concrete source locations and test matrix for Windows Chrome/Firefox, macOS Safari/Chrome and Linux GTK3. Platform source code is not the same as manual end-to-end browser validation. It correctly marks remote physical filename vs metadata as a design deviation rather than claiming full proposal compliance.
- **Tests/validation:** Documentation only [skip ci]. No execution or platform manual test claimed. Exact-SHA check-runs returned zero.
- **Follow-up:** Obtain reviewer/owner decision on whether a narrow Wails GTK3 URI-list forwarding change is in scope; run manual OS browser tests before declaring webpage URL/image/video drag cross-platform; decide whether to add a trusted display-name metadata channel before changing physical staging names.

## Commit #401 — separate generated URL staging filenames from Telegram display names

- **SHA:** [9ec5fb9830e6f9d3da392e1a2fa3c9950662dd28](https://github.com/silicon-valley-mafia/TDrive/commit/9ec5fb9830e6f9d3da392e1a2fa3c9950662dd28)
- **Message/date:** U2: separate URL staging names from upload display names — Deepesh J, 2026-12-08 19:48:58 UTC.
- **Files:** backend/services/file/upload.go, upload_failures.go, upload_failures_test.go, upload_single.go, url_download.go, url_download_test.go; internal/app/app.go; 106 additions and 14 deletions.
- **Code changes:** The HTTP URL downloader stops using the sanitized remote filename as its staging path basename. It creates a private payload-* file using os.CreateTemp, applies mode 0600 and returns its generated path while retaining the sanitized remote filename separately in URLDownloadResult.Name. The file-service upload options gain fileNames; upload validates that a supplied name count matches the path count. displayNameForUpload resolves the explicit name or falls back to filepath.Base(path). Failure observers, warning messages, upload failure classification and projection now use the display name. uploadSingleWithObserverNamed accepts a distinct outgoing filename and passes it as Telegram upload metadata; the old upload method delegates with an empty override to preserve all existing callers. Adds UploadWithFailuresNamed, which validates path/name cardinality, sanitizes each remote display name with safeURLImportDisplayName, rejects empty/invalid names, and enters the existing upload/failure pipeline. App.ImportURLToDriveFS passes the downloader's Name separately when uploading.
- **Root cause/motivation:** The original U2 implementation used the sanitized remote name as the physical staged basename because the existing uploader derived Telegram's outgoing filename from filepath.Base(filePath). This violated the intended separation between an application-generated private scratch filename and untrusted remote display metadata.
- **Status:** **Design deviation corrected in the URL-import path.** Legacy path uploads keep their previous basename-derived behavior.
- **Classification:** Staging-name privacy; untrusted filename handling; uploader API extension; projection and failure metadata.
- **Pros/cons:** The random payload-* physical name no longer leaks or depends on the remote name, while Telegram metadata, projection, thumbnails and failure records can retain the sanitized display name. The new named API must maintain a strict one-to-one mapping between paths and names; it explicitly checks this before upload. The ordinary uploader remains backward-compatible through the wrapper.
- **Tests/validation:** Adds TestURLDownloaderStreamsAndSanitizesFilename assertion that staged basename is payload-* and differs from display name. Adds TestUploadWithFailuresNamedKeepsDisplayNameSeparateFromStagingPath and TestUploadWithFailuresNamedReportsTheDisplayNameOnFailure. At this point the new fmt.Errorf use in upload_failures.go is missing its import and is fixed in #402. Exact-SHA check-runs returned zero. CI #310 was later recorded in #403 on this code head and had Go compile failures from that missing import.
- **Follow-up:** #402 fixes the missing fmt import; #403 records immutable CI #310 results. Keep the display-name parameter through every future upload path that consumes private URL/data-URI staging paths.

## Commit #402 — import fmt for named-upload validation errors

- **SHA:** [6a7aeba83f65b408bdd9c06776089b9a4f9a2845](https://github.com/silicon-valley-mafia/TDrive/commit/6a7aeba83f65b408bdd9c06776089b9a4f9a2845)
- **Message/date:** U2: import fmt for named upload validation [skip ci] — Deepesh J, 2026-12-08 19:51:29 UTC.
- **Files:** backend/services/file/upload_failures.go; one import addition.
- **Code changes:** Adds the missing fmt import required by UploadWithFailuresNamed in #401, where a display-name validation failure is formatted with fmt.Errorf.
- **Root cause/motivation:** The named-upload API implementation introduced a compile-time dependency without declaring the package import.
- **Status:** **Compile correction only.** No behavior change.
- **Classification:** Go import/build fix.
- **Pros/cons:** Minimal repair restores the import declaration; it confirms #401's initial code head was not compile-clean. No functional downside.
- **Tests/validation:** No tests changed. Exact-SHA check-runs returned zero; the correction was after the immutable head tested in CI #310, so it does not retroactively repair that run.
- **Follow-up:** A later scheduled CI batch must compile and exercise the named-upload path; #403 records the prior missing-fmt failure.

## Commit #403 — record generated-staging-name design and the in-progress CI #310 snapshot

- **SHA:** [ffd18449e6e811127e84fe5d11e7154bfb4a65cd](https://github.com/silicon-valley-mafia/TDrive/commit/ffd18449e6e811127e84fe5d11e7154bfb4a65cd)
- **Message/date:** D: record generated staging name and CI 310 [skip ci] — Deepesh J, 2026-12-08 19:53:19 UTC.
- **Files:** .review/AGENT-LOG.md; 16 additions.
- **Code changes:** Documents that #401 resolves the previous staging/display-name deviation: URL downloads use a generated payload-* scratch basename and pass the sanitized name independently through UploadWithFailuresNamed and uploadSingleWithObserverNamed, preserving Telegram metadata, projection, thumbnails, failure records and Activity display. It also records CI run 48146528652 (#310) on exact code head 9ec5fb9830e6f9d3da392e1a2fa3c9950662dd28.
- **CI snapshot:** Generated bindings passed. Linux, Windows and Android Go-library build jobs failed on one compiler error: backend/services/file/upload_failures.go:60:11: undefined: fmt. Tests/frontend had passed typecheck/lint and several platform helper checks but was still in frontend coverage; targeted race, static/vulnerability and browser jobs were in progress. macOS Wails, iOS and standalone WebKit were queued, not run. The commit records #402 as the fmt import correction, but that later code commit cannot change the already checked-out #310 SHA.
- **Root cause/motivation:** Preserve the named-staging architecture change and the concrete first CI failure before the code correction is lost in later history.
- **Status:** **Agent-log and CI progress record only.** #310 was not complete at the time of this note; no overall pass was claimed.
- **Classification:** Design handover; CI failure diagnosis; immutable-head validation.
- **Pros/cons:** Clearly identifies one shared compile blocker and distinguishes passed, failed, in-progress and queued jobs. This is a point-in-time snapshot; it does not give final outcomes for every job, and the next run must validate #402 and subsequent work.
- **Tests/validation:** Agent-log-reported run 48146528652, with the statuses above. Current exact-SHA check-runs query returned zero. No manual run or local test result is claimed.
- **Follow-up:** Include the fmt fix in the next scheduled code-validation head; retain generated staging path/display name separation in downstream U3 code.

## Commit #404 — classify browser-native drop payloads

- **SHA:** [35c340e22ea1bf2701e0beadb19a3187af6613e7](https://github.com/silicon-valley-mafia/TDrive/commit/35c340e22ea1bf2701e0beadb19a3187af6613e7)
- **Message/date:** U3: classify browser drop payloads [skip ci] — Deepesh J, 2026-12-08 19:57:53 UTC.
- **Files:** new frontend/src/modules/drop-payload.ts and drop-payload.test.ts; 196 additions.
- **Code changes:** Introduces a typed readDropPayload classifier with outcomes for files, urls, data-uri and unsupported. It prefers actual DataTransfer.files entries over text metadata; reads multiple text/uri-list lines while skipping comments; supports Firefox's text/x-moz-url first line; parses HTML with DOMParser and extracts src from img, video and video source; and uses plain text as the final URL/data-URI candidate. URL candidates must parse as HTTP or HTTPS, have a hostname and contain no userinfo/credentials. Duplicate URL strings are removed. blob: is classified as unsupported because an opaque browser blob URL cannot be fetched by the Go backend. Only data:image/* and data:video/* candidates are accepted for the data-URI outcome; other schemes/media types, relative HTML sources and malformed values are rejected. safeGetData catches payload-access exceptions.
- **Root cause/motivation:** U3 needs to distinguish native File objects, URL-list drags, Firefox's browser-specific format, HTML media drags, plain-text URLs/data URIs and opaque blob URLs instead of treating every external browser drag as a filesystem-file drag.
- **Status:** **Classifier and unit tests added; integration follows in #405/#406.** Although files is a recognized outcome, this commit alone does not upload or stage File objects.
- **Classification:** Browser drag/drop and clipboard payload parsing; input classification; untrusted URL/media filtering.
- **Pros/cons:** Gives the UI a deterministic typed result and prefers actual file bytes over a text representation when both exist. It rejects credentials and non-HTTP schemes before handing URL items to the normal backend policy. However, this initial classifier materializes DataTransfer.files, splits URI lists and runs DOMParser over HTML without its own raw-payload bound; backend URL/data-URI limits do not by themselves bound this renderer-side parsing cost. It also does not implement the File/Blob-to-Go bridge or make blob URLs fetchable.
- **Tests/validation:** Adds tests for actual file precedence, multiple URI-list entries/comments, Firefox drags, HTML image/video sources, data image/video, unsupported data types, credentials/non-HTTP/relative sources, blob-only and empty/unusable payloads. No exact-SHA check-runs returned.
- **Follow-up:** #405 connects URL/HTML results to the existing import queue; #406 implements bounded data-URI staging. Browser File payload transfer remains a separate missing integration item.

## Commit #405 — route browser URL drops and HTML media sources through the existing import queue

- **SHA:** [7e5990314f64120c2425a5f2f0c61fbf340fa048](https://github.com/silicon-valley-mafia/TDrive/commit/7e5990314f64120c2425a5f2f0c61fbf340fa048)
- **Message/date:** U3: route browser URL drops through import queue [skip ci] — Deepesh J, 2026-12-08 20:00:10 UTC.
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts, drop-overlay.ts and transfers.ts; 185 additions and 25 deletions.
- **Code changes:** Expands actionable drag types to include Files, text/uri-list, text/x-moz-url and text/html. The global drop and paste listeners pass DataTransfer/clipboardData through readDropPayload; processing is limited to active-channel, non-virtual-view drops whose target is within #file-list and not inside input/textarea/select/contenteditable="true". URL payloads call importURLsForCurrentFolder, which parses them with the existing 20-item/8 KiB URL-list model and queues them through the same UploadQueue, Activity, destination capture, encryption choice and 8 GiB batch lease as modal-based URL imports. Unsupported blob-only drops produce an actionable warning. At this commit, image/video data URIs are also recognized but still prompt the user to save them first. The existing modal path is refactored to share enqueueURLImportItems.
- **Root cause/motivation:** Browser link and HTML media drops were not connected to the frontend URL-import model; the visual drop overlay previously only displayed/hid a surface and did not consume actual browser payloads.
- **Status:** **URL/HTML drop and clipboard routing added.** File-object staging and data-URI staging are not yet integrated in this commit.
- **Classification:** DOM drop/paste intake; URL import queue integration; destination and Activity lifecycle.
- **Pros/cons:** Reuses the normal URL-import queue and destination fencing instead of introducing a second Telegram upload path. It scopes drops to the file list and avoids stealing ordinary paste in editable form controls. The contenteditable predicate at this revision checks only [contenteditable="true"]; empty/inherited contenteditable cases are not covered here. More importantly, the handler has no files outcome branch: the classifier may return files, but browser-supplied DataTransfer File/clipboard File objects are not imported by #405. Native OS file paths remain on Wails' separate path-only event route. Linux GTK3 and macOS/Windows WebView payload-delivery caveats from #400 remain unresolved.
- **Tests/validation:** Adds DOM tests for URL-list drops accepted only over the file list, URI-list overlay, HTML img/video paste and blob-only warning. No exact-SHA check-runs returned; test files are source evidence, not a reported pass.
- **Follow-up:** #406 handles bounded data URIs; a real File/Blob staging bridge is still needed for browser-originated files. Keep platform manual testing and the Linux GTK3 URI-list issue separate from parser-unit coverage.

## Commit #406 — decode bounded image/video data URIs into private staged files

- **SHA:** [6ad5e07970a4c91bd8ae17a22d96d217a3c59954](https://github.com/silicon-valley-mafia/TDrive/commit/6ad5e07970a4c91bd8ae17a22d96d217a3c59954)
- **Message/date:** U3: decode bounded image and video data URI drops — Deepesh J, 2026-12-08 20:06:37 UTC.
- **Files:** new backend/services/file/data_url_download.go and data_url_download_test.go; frontend/src/modules/drop-overlay.dom.test.ts and drop-overlay.ts; frontend/src/modules/transfers.ts; internal/app/app.go; 475 additions and 11 deletions.
- **Code changes:** Adds URLDataURIMaxBytes = 32 MiB, invalid/oversize errors and a streaming percentDataURIReader that incrementally decodes percent escapes without allocating the full decoded payload. dataURIReader parses the media type, allows only image/video, uses strict Base64 decoding (standard padded or raw unpadded form), rejects whitespace in Base64 and prechecks encoded/percent payload lengths. DownloadDataURI applies the normal overall timeout, creates a private tdrive-url-import-* directory (0700) and random payload-* file (0600), then reads a bounded buffer at a time. Before each write it checks the 32 MiB decoded limit, remaining per-file maximum, free-space reserve and the owning batch ConsumeBytes callback; only then does it write and advance progress. It syncs/closes on success, returns generated path, decoded size, media type and generated display name Dropped image.<ext> or Dropped video.<ext>, and removes the entire partial stage directory on any error.
- **Frontend/App integration:** The drop overlay now sends data-URI outcomes to importDataURLForCurrentFolder instead of showing the save-first warning. The transfer module captures the current destination, derives a generic image/video display name, and enqueues a one-item URL-import batch. App.ImportURLToDriveFS dispatches data URIs to DownloadDataURI and ordinary URLs to the HTTP downloader; the same backend 8 GiB batch token and ConsumeBytes callback therefore accounts for decoded data-URI bytes as well.
- **Root cause/motivation:** U3's accepted payload set includes small image/video data URIs. Forwarding the whole base64 payload as a file upload or decoding it eagerly in the renderer would create large duplicate buffers and bypass the backend's byte accounting.
- **Status:** **Backend streaming data-URI staging and frontend dispatch added.** Raw input length/header hardening is refined in #409/#410.
- **Classification:** Data URI parser/decoder; bounded streaming; disk staging; URL-batch accounting; frontend drop/paste integration.
- **Pros/cons:** Decoded bytes are streamed into private storage and charged before each write; malformed/oversized inputs and quota exhaustion remove partial stages. The 32 MiB limit applies to decoded bytes; the raw encoded payload can be roughly three times larger plus header, and this commit does not yet cap the entire raw string before strings.Cut/media-header parsing. #409 adds a whole-input ceiling and #410 caps the header. MIME type is renderer-supplied metadata and should remain a hint; content sniffing/actual format validation is a separate concern. The UI currently assigns a generic media name rather than deriving a trusted original filename from a data URI.
- **Tests/validation:** Adds TestURLDownloaderStagesDataImageWithGeneratedNameAndBatchAccounting, percent-encoded video decoding, invalid/oversized input and cleanup on batch quota rejection. DOM tests confirm image and video data URIs route from drop and paste to the data importer. No exact-SHA check-runs returned.
- **Follow-up:** #409 bounds raw data URI input and fixes test syntax/overlay behavior; #410 bounds the data-URI header, handles unsupported payload warnings and accepts browser drops before drop dispatch. File objects remain separate.

## Commit #407 — owner confirms RAM-budget scope remains in this PR and lifts the hold

- **SHA:** [863bec0513f733e3fe6cc3fc6f53230b09ff38ff](https://github.com/silicon-valley-mafia/TDrive/commit/863bec0513f733e3fe6cc3fc6f53230b09ff38ff)
- **Message/date:** review: owner decision - RAM budget stays in this PR [skip ci] — silicon-valley-mafia, 2026-12-08 20:06:38 UTC.
- **Files:** .review/REVIEW.md; 7 additions.
- **Code changes:** Records the owner's explicit decision that the process-wide RAM-budget work stays in this PR, should not be split out and should not be reverted. Lifts the earlier reviewer HOLD on further memory-budget work and new budget call sites. Requests that any remaining call sites from the existing memory-budget inventory be completed here, each with a regression test; asks that the inventory remain current for the eventual PR description. It also notes the F4 mount-staging work (#390/#391/#394/#395) and reports run 48142270317 queued at the time of the decision.
- **Root cause/motivation:** The reviewer had paused additional memory-budget work pending an owner keep/split choice because the feature scope had grown beyond cache-location handling.
- **Status:** **Owner scope decision recorded; RAM-budget hold lifted.** This is an authorization/process commit, not an implementation or verification result.
- **Classification:** Owner decision; scope acceptance; reviewer directive.
- **Pros/cons:** Removes ambiguity over whether to split the seven RAM-budget changes and two R2 gap fixes, and permits finishing the inventory's remaining budget consumers. The decision explicitly increases the PR's breadth; every further consumer still needs a corresponding test and CI evidence. The queued CI state cited here is not a pass.
- **Tests/validation:** Review-only [skip ci]. No tests changed. Exact-SHA check-runs returned zero.
- **Follow-up:** Complete the remaining process-budget call sites with regression tests and retain the memory-budget inventory; keep cancellation/queued platform jobs distinct from passes.

## Commit #408 — reject custom cache roots that overlap the default cache tree or an active TDrive mount

- **SHA:** [9bd295c19bb26659f82704ca3b757ffbf37148da](https://github.com/silicon-valley-mafia/TDrive/commit/9bd295c19bb26659f82704ca3b757ffbf37148da)
- **Message/date:** fix: reject cache locations inside active mounts [skip ci] — Deepesh J, 2026-12-08 20:10:39 UTC.
- **Files:** .review/AGENT-LOG.md; backend/datadir/datadir.go; backend/mountos/connector_linux.go and tests; internal/app/cache_location.go and tests; internal/app/mount.go and tests; 346 additions and 3 deletions.
- **Code changes:** Adds datadir.DefaultCachePath() to resolve the OS-default TDrive cache path without creating it, using existing-prefix canonicalization so symlink/junction ancestors are resolved. Cache selection obtains current mount-controller status and supplies mounted location(s) plus the Windows drive root to validateCacheBaseOnOpenDirectory. That validator checks selected path identity with its open directory handle, rejects persistent-data overlap as before, rejects a selected base beneath the canonical default TDrive cache path, and rejects a selected base/cache child that lies beneath a known active mount path. cachePathIsWithin uses filepath.Rel plus filepath.IsLocal for component-aware equality/descendant comparisons instead of raw string-prefix tests.
- **Linux GVFS support:** The Linux connector now attempts to resolve the active DAV mount's local GVFS FUSE directory by matching host and port fields in a dav: mount-spec under XDG_RUNTIME_DIR/gvfs, with ~/.gvfs as legacy fallback. It returns a path only when exactly one non-symlink directory matches; ambiguous or symlinked matches are ignored. If no local GVFS path is exposed, the safe user-facing mount label remains. The raw absolute GVFS path remains internal to mount-controller status for cache-location validation; mountView maps absolute Linux locations back to the existing friendly label so the implementation path is not exposed in the WebView.
- **Root cause/motivation:** Existing cache validation rejected overlap with persistent application data but could still allow a user to select a nested part of TDrive's default cache tree or a directory inside the active mounted TDrive filesystem, creating recursive/cache-on-mounted-drive or overlapping cache behavior.
- **Status:** **Cache selection policy expanded to cover default-cache nesting and known active mounts.**
- **Classification:** Filesystem containment; mount/cache separation; cross-platform mount discovery; UI path privacy.
- **Pros/cons:** Uses path-component containment, canonicalized default paths and active mount information rather than string-prefix heuristics. Linux's GVFS discovery intentionally fails closed by returning no path for ambiguous/symlinked candidates, but that means an active mount with ambiguous GVFS entries or no exposed FUSE path cannot be ruled out by this check. The current overlap conditions appear one-directional: they reject when the mount path is the parent of the selected base/cache child, but do not explicitly reject the inverse case where the selected cache directory would itself be a parent containing an active mount. Similarly, the default-cache test checks that the selected base is beneath the default cache path, but does not explicitly test selecting the default cache's parent, which could make the new TDrive child equal to the default cache directory. Add symmetric-overlap cases before treating this validation as complete. Mount status is a snapshot, so mount changes concurrent with the settings operation should also be considered.
- **Tests/validation:** Adds TestValidateCacheBaseRejectsDirectoryInsideDefaultCacheDirectory, TestValidateCacheBaseRejectsActiveTDriveMountRootAndDescendants, and component-boundary tests; Linux mount tests cover exact host/port, runtime GVFS, legacy .gvfs, ambiguity and symlink rejection; TestMountViewKeepsLinuxGVFSPathInternal protects user-facing path privacy. Exact-SHA check-runs returned zero. No test/CI pass claimed.
- **Follow-up:** Add inverse/parent-overlap tests for selected cache vs active mount and default cache; validate on Windows/macOS/Linux and test concurrent mount changes. Check behavior when Linux GVFS does not expose a local filesystem path.

## Commit #409 — bound raw data-URI input and correct parser/drag overlay tests

- **SHA:** [9343d04104f3c77fd7f95b19cf7b51abf24882be](https://github.com/silicon-valley-mafia/TDrive/commit/9343d04104f3c77fd7f95b19cf7b51abf24882be)
- **Message/date:** U3: fix data URI and drag test checks [skip ci] — Deepesh J, 2026-12-08 20:10:45 UTC.
- **Files:** backend/services/file/data_url_download.go and data_url_download_test.go; frontend/src/modules/drop-overlay.dom.test.ts, drop-overlay.ts and drop-payload.test.ts; 27 additions and 10 deletions.
- **Code changes:** Adds an early whole-string bound in dataURIReader: raw input longer than 32 MiB * 3 + 512 bytes is rejected as too large before media-type or payload parsing. Corrects test fixture arithmetic by explicitly parenthesizing the shifted free-space allowance, fixes three malformed toEqual parentheses in drop-payload tests, and adds a DOM test that an actionable text/plain data URI over the file list activates the overlay. isSupportedDrag now treats text/plain as supported only when the target is the file list and readDropPayload finds an actionable payload, rather than activating the overlay for arbitrary plain-text content.
- **Root cause/motivation:** The first data-URI implementation bounded decoded bytes and encoded payload but did not cap the entire raw input before parsing; the frontend classifier needed a visible overlay for plain-text data URIs but should not intercept ordinary plain-text drags elsewhere. A few newly added test fixtures also had precedence/syntax errors.
- **Status:** **Input-boundary and test/overlay correction.** #410 further caps the MIME header and fixes case-insensitive prefix checks.
- **Classification:** Parser resource bound; frontend drag affordance; test syntax correction.
- **Pros/cons:** Prevents an arbitrarily long data URI from reaching the parser and makes the overlay respond only to actionable text/plain payloads on the file list. The raw size allowance is three times the decoded limit plus 512 bytes, appropriate for worst-case percent encoding and header but still intentionally admits a sizable input string; the decoder itself continues streaming to disk. text/plain parsing still occurs on dragover to determine whether a payload is actionable, so the bounded raw-string policy should also be considered at the renderer boundary.
- **Tests/validation:** Corrects free-space expressions and drop payload assertions; adds a dragover/overlay DOM test for an image data URI. No exact-SHA check-runs returned.
- **Follow-up:** #410 restricts data-URI header length to 512 bytes, handles unsupported payloads explicitly and accepts dragover before drop.

## Commit #410 — accept actionable browser drops and tighten data-URI prefix/header parsing

- **SHA:** [a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5](https://github.com/silicon-valley-mafia/TDrive/commit/a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5)
- **Message/date:** U3: accept browser drops and bound data URI parsing [skip ci] — Deepesh J, 2026-12-08 20:16:12 UTC.
- **Files:** backend/services/file/data_url_download.go; frontend/src/modules/drop-overlay.dom.test.ts and drop-overlay.ts; internal/app/app.go; 34 additions and 10 deletions.
- **Code changes:** dataURIReader now checks the data: scheme with a case-insensitive prefix comparison without allocating a lower-cased copy of the whole raw input; it rejects empty/missing-comma headers and any MIME header longer than 512 bytes before calling mime.ParseMediaType. App.ImportURLToDriveFS detects data URIs using a bounded prefix check and strings.EqualFold, and urlFailureName uses the same approach for generic Dropped image/video diagnostics instead of strings.ToLower on the entire string. In the frontend, onDragOver now calls preventDefault for non-native-file payloads targeted at the file list so the browser will continue delivering the corresponding drop event; native File drops remain with Wails' existing path-only flow. Unsupported URI-list/payload drops are now prevented and show a clear warning: blob URLs instruct the user to save the file first; other unsupported payloads explain that direct HTTP(S) links or image/video items are accepted. Tests assert plain-text data URI dragover is accepted, FTP URI drops are blocked with a warning, and overlay/drop behavior remains intentional.
- **Root cause/motivation:** Data-URI parsing needed a strict header bound and case-insensitive scheme recognition without duplicating a potentially large input string. Browser drag-and-drop also requires preventDefault during dragover for the browser to dispatch drop; unsupported payloads previously had less complete feedback.
- **Status:** **Browser URL/data-URI drop path integrated and input parsing hardened.** This is not yet a complete U3 File/Blob intake implementation.
- **Classification:** Browser drag/drop lifecycle; parser bounds; scheme normalization; unsupported-input UX.
- **Pros/cons:** Bounds the raw data-URI string and header, avoids a full-string lower-case allocation, and ensures a supported drag can reach the drop handler. It still does not add a File/Blob-to-Go transfer branch: readDropPayload may return kind files, but handleDropPayload handles URL, data-uri and unsupported outcomes only. Browser-originated DataTransfer.files and clipboard files therefore remain unimported by this patch series; native OS file paths continue through Wails. It also prevents dragover only for non-native payloads, preserving the existing native file-drop path.
- **Tests/validation:** Updates DOM tests to assert dragover is default-prevented for data URIs and that FTP/unsupported drops produce warnings. No exact-SHA check-runs returned; no CI pass is claimed.
- **Follow-up:** Implement the browser File/Blob staging bridge and clipboard-file support; add symmetric path-overlap validation tests from #408; verify Wails GTK3/WebKitGTK URI-list delivery and Windows/macOS browser payload delivery manually.


## Commit #411 — reserve Telegram multipart upload buffers before gotd allocates them

- **SHA:** [ee31e72e71f6f8b463af74102476667273ef1771](https://github.com/silicon-valley-mafia/TDrive/commit/ee31e72e71f6f8b463af74102476667273ef1771)
- **Message/date:** fix: reserve Telegram upload part buffers [skip ci] — Deepesh J, 2026-12-08 20:19:44 UTC.
- **Files:** .review/AGENT-LOG.md; backend/tgclient/gotd.go; new backend/tgclient/upload_memory_budget.go and upload_memory_budget_test.go; 194 additions.
- **Code changes:** Adds uploadPartWorkingSetBytes to estimate the peak part-buffer working set of the pinned gotd uploader and request encoder. Small uploads reserve three MaximumPartSize buffers: one uploader part buffer, ResetN scratch and one serialized RPC payload. Large or unknown-size uploads, or a thumbnail larger than gotd's small-upload threshold, reserve 3*UploadThreads+2 part buffers to account for a producer, queue, workers, scratch and concurrent RPC payloads. With UploadThreads=8 and MaximumPartSize=512 KiB, the documented conservative large-upload reservation is 26*512 KiB = 13 MiB; small uploads reserve 1.5 MiB. Gotd gains a test seam uploadPartBudget, with production falling back to memorylimit.ProcessBudget. sendFileWithThumbnail calls reserveUploadPartWorkingSet before starting the uploader and defers Release until the document and optional thumbnail send paths finish.
- **Root cause/motivation:** The process-wide budget covered media caches, decoded pixels and thumbnail work, but gotd's part producer/queue/worker buffers could still multiply with concurrent Telegram sends without admission control. Waiting for budget only after the uploader began allocating could retain part buffers while blocked.
- **Status:** **Upload-side budget admission implemented with isolated-budget tests.** It is an estimate of gotd-owned working memory, not a hard process RSS limit.
- **Classification:** Memory admission; Telegram multipart upload; concurrency; buffer working-set accounting.
- **Pros/cons:** Reserves the estimated peak before upload allocation and holds it through optional thumbnail send, avoiding incremental waits while already holding part buffers. Concurrent sends contend on the shared process budget; the separate uploadPartSlots semaphore still limits simultaneous part RPCs and is not a substitute. The estimate covers TDrive/gotd part buffers, scratch and serialized request payloads, not kernel sockets, transport internals, allocator overhead or all unrelated process memory.
- **Tests/validation:** Adds TestUploadPartWorkingSetBytesAccountsForGotdBuffers, TestSendFileRejectsBeforeUploaderWhenPartWorkingSetCannotFit, TestSendFileWaitsForPartWorkingSetAndCancelsWithoutLeak and TestReserveUploadPartWorkingSetReleasesAfterUse. Tests use a dedicated Budget injected through Gotd.uploadPartBudget, not ProcessBudget. Source log says local tests were not run because installed Go was 1.23.2 while the repository requires Go 1.26.11; [skip ci] under the logged cadence. Exact-SHA check-runs returned zero.
- **Follow-up:** Verify the estimate against the pinned gotd implementation after dependency upgrades and preserve reservation through all retry/thumbnail/error paths.

## Commit #412 — record CI #311 failures and remaining U3 drop-delivery constraints

- **SHA:** [1ef159888c36c11d9c423907814d017816befd09](https://github.com/silicon-valley-mafia/TDrive/commit/1ef159888c36c11d9c423907814d017816befd09)
- **Message/date:** D: record CI 311 and U3 follow-ups [skip ci] — Deepesh J, 2026-12-08 20:21:14 UTC.
- **Files:** .review/AGENT-LOG.md; 64 additions.
- **Code changes:** Appends the final recorded CI #311 report and re-states open browser payload/platform requirements. Run 48149952237 tested code head 6ad5e07970a4c91e6d? The source agent log identifies the immutable head as 6ad5e07970a4c91e6d; the PR compare inventory gives #406 SHA 6ad5e07970a4c91bd8ae17a22d96d217a3c59954, which is the authoritative commit SHA for #406.
- **CI report:** The log states the run conclusion was cancelled. Tests/frontend failed at TypeScript/Vitest parsing because drop-payload.test.ts had three missing closing parentheses; downstream Go test/build steps did not run. Targeted race, Linux/Windows Wails and Android Go-library builds, and static/vulnerability analysis failed on unused imports in the new data-URI downloader. Generated bindings passed. Browser frontend contracts, WebKit, iOS, macOS and Windows Store packaging were cancelled, with no results.
- **Follow-up corrections:** The source log attributes correction of the test syntax, unused imports, free-space arithmetic and text/plain overlay detection to #409; #410 adds browser dragover preventDefault, unsupported-payload warning and stricter data-URI prefix/header parsing. Both are follow-ups after the immutable #311 checkout and do not retroactively change its result.
- **Root cause/motivation:** Preserve exact failure causes and avoid claiming parser tests passed when the frontend job stopped at parsing.
- **Status:** **Agent-log CI and platform research only.** No product source change.
- **Classification:** CI diagnosis; browser drop requirements; platform-specific Wails behavior.
- **Pros/cons:** Distinguishes generated-binding pass from compile/test failures and records cancelled jobs as unverified. The log re-emphasizes that Wails GTK3 on TDrive's Linux CI consumes HTTPS text/uri-list before WebKit, while Windows WebView2 and macOS WKWebView payload delivery require real browser tests. It also identifies an unresolved scope question about a narrow GTK3 Wails patch/fork; no such fork is authorized here.
- **Tests/validation:** Agent-log report for run 48149952237; this audit's exact-SHA check-runs query returned zero for #412.
- **Follow-up:** Validate #409/#410 in a later exact-head run; perform the prescribed Windows/macOS/Linux GTK3 browser drop matrix; keep the GTK3 native forwarding question reviewer/owner controlled.

## Commit #413 — add a backend-owned private staging bridge for browser File bytes

- **SHA:** [d81d57b5a4f58aa82c6a33431e751fcfe7273faa](https://github.com/silicon-valley-mafia/TDrive/commit/d81d57b5a4f58aa82c6a33431e751fcfe7273faa)
- **Message/date:** U3: stage browser File bytes in private cache [skip ci] — Deepesh J, 2026-12-08 20:22:26 UTC.
- **Files:** backend/services/file/url_download.go; internal/app/app.go; new internal/app/browser_file_import.go and browser_file_import_test.go; URL budget and app tests; 560 additions and 2 deletions.
- **Code changes:** Exposes SafeURLImportDisplayName and CheckURLImportStagingSpace from the file service. Adds an App-owned browserFileImportStore with cryptographically random 16-byte tokens and per-stage locking. Begin validates the expected channel, positive file size up to the existing 2 GB per-file limit, active batch token, cache free-space headroom and cancellation context. It sanitizes the browser filename, creates a private tdrive-url-import-* directory (0700) and random payload-* file (0600), and registers the open file descriptor in a token map. Write requires the exact next byte offset, strictly decodes Base64, limits decoded chunk size to 128 KiB, rejects writes beyond declared size, checks free space and charges the URL batch budget before writing. takeComplete requires exactly the declared byte count, syncs and closes the stage, and removes it from the token map. Abort, abortBatch and context cancellation close and remove incomplete stages. ImportBrowserFileToDriveFS checks token/batch/destination identity and current active channel, then uploads through UploadWithFailuresNamed using the safe display name. After the upload it calls StagedSourceReferenced to determine whether durable resumable-source ownership was transferred; it removes the temporary stage only when the service no longer references it.
- **Root cause/motivation:** The classifier could recognize browser DataTransfer.files, but there was no safe bridge to transfer actual bytes to Go. Sending a whole File as one Wails payload would create large duplicate memory buffers and bypass the backend cumulative URL-batch quota unless every chunk was charged before staging.
- **Status:** **Backend bridge/staging implementation and Go store tests added; frontend integration follows in #418.**
- **Classification:** Browser File intake; chunked IPC; backend-owned scratch; 8 GiB quota integration; lifecycle and cancellation.
- **Pros/cons:** Uses an opaque capability token, sequential offsets, strict Base64, bounded 128 KiB decoded chunks, declared size and backend-owned quota/free-space checks. The frontend never chooses the physical staging path. The store holds an open file until complete and uses a transfer context to clean interrupted staging. However, staging creation/permission changes and cleanup are path-based os.MkdirTemp/os.Chmod/os.CreateTemp/os.RemoveAll under the selected cache path; unlike mountscratch from #390, this bridge does not pin the cache directory with datadir.OpenCacheDir/os.Root. A removable-cache unmount or path replacement between CacheDir lookup and stage creation/removal could therefore resolve against the underlying mount point. This is a cross-cutting cache-safety gap. Source tests do not demonstrate runtime Wails binding availability; check that after frontend integration.
- **Tests/validation:** Adds TestBrowserFileImportStoreStagesOrderedChunksAndCleans, TestBrowserFileImportStoreRejectsBadChunksAndCleansOnAbort and TestBrowserFileImportStoreRejectsIncompleteFile, plus App/batch quota tests for stage lifecycle. Exact-SHA check-runs returned zero; [skip ci] in the source commit.
- **Follow-up:** #418 wires renderer chunking and browser File classification; use pinned-root staging rather than absolute path operations to preserve removable-volume identity. Verify resumable source ownership and batch cancellation in later CI.

## Commit #414 — record reviewer-run iOS success and macOS ImageIO preview failure

- **SHA:** [becc7bcdf594f39300b5aaafeb51ea1d2b4e44f9](https://github.com/silicon-valley-mafia/TDrive/commit/becc7bcdf594f39300b5aaafeb51ea1d2b4e44f9)
- **Message/date:** review: macOS run results [skip ci] — silicon-valley-mafia, 2026-12-08 20:38:48 UTC.
- **Files:** .review/REVIEW.md; reviewer CI record only.
- **Code changes:** Records that the reviewer re-ran platform jobs from CI run 48142270317 on head eb6d3d9260caed52b71a2c49c0a614205b373792 (#395). iOS simulator/device build passed; Wails darwin/arm64 failed in job 147775804687; WebKit media contracts were cancelled because no Mac runner was available.
- **New defect:** The Darwin-only backend/media TestOpenImageSamples50MegapixelJPEG failed. On a 6144×8192 grayscale JPEG, OpenImage returned no error but ImagePreview=false and no result, although expected behavior is a 1200×1600 preview. The reviewer traced the likely cause to memory-limit admission reserving the full 50 MP RGBA source even though ImageIO is configured to decode-time sample the image.
- **Root cause/motivation:** Linux and Windows do not execute the Darwin+cgo ImageIO path, so non-Apple green jobs could not reveal this native-image budget regression.
- **Status:** **Reviewer-reported CI defect; implementation not changed in this commit.**
- **Classification:** Native macOS image pipeline; cross-platform memory-budget regression; review finding.
- **Pros/cons:** Preserves platform distinctions: iOS passed, macOS failed, WebKit cancelled. The proposed correction must account for actual ImageIO sampled surfaces and encoder/copy buffers rather than simply dropping image admission.
- **Tests/validation:** Reviewer report for 48142270317 on head eb6d3d9… (#395), not #414 or later #415. Exact-SHA check-runs for #414 returned zero.
- **Follow-up:** #415 changes ImageIO's sampled working-set estimate; that fix still needs a macOS CI result on a head containing it.

## Commit #415 — account for bounded ImageIO decode-time sampling instead of the full 50 MP raster

- **SHA:** [1ab758c7a83b40bc9956cd06ff283915b285185f](https://github.com/silicon-valley-mafia/TDrive/commit/1ab758c7a83b40bc9956cd06ff283915b285185f)
- **Message/date:** fix: account for ImageIO sampled decode working set — Deepesh J, 2026-12-08 20:47:11 UTC.
- **Files:** .review/AGENT-LOG.md; backend/thumbnail/generate.go, local.go, local_android.go, local_apple.c, local_apple.go, local_portable.go and local_test.go; 158 additions and 40 deletions.
- **Code changes:** Apple ImageIO metadata probing now returns an additional sampled flag. The C source classifies JPEG, HEIC and HEIF as ImageIO decode-time sampling formats and passes that fact through path-based and bytes-based dimension probes. Go's native Apple dimension functions now return width, height, known, sampled and error. Android and portable builds retain sampled=false, because their native metadata path does not claim the same ImageIO behavior. GenerateLocal chooses reserveLocalPixelSurface: non-sampled sources retain full width×height×4 admission; sampled sources reserve the bounded thumbnail working set based on fitWithin(maxEdge), three RGBA-sized sampled surfaces, plus 16 MiB for encoder/output and Go/native copy. For the 6144×8192 grayscale JPEG at a 1600-pixel edge, this is 3×1200×1600×4 + 16 MiB, roughly 39.8 MiB, instead of the 201,326,592-byte full raster. reservePixelSurfaceWithBudget is extracted so tests can use an isolated Budget.
- **Root cause/motivation:** Darwin ImageIO samples large JPEG/HEIC/HEIF during decoding, but memory admission reserved the un-sampled 50 MP RGBA source footprint. That denied a preview whose native decoder constructs bounded sampled output surfaces.
- **Status:** **Native sampled-image budget correction implemented; macOS execution still pending.**
- **Classification:** ImageIO decode-time sampling; memory admission; native/portable platform contract.
- **Pros/cons:** Matches reservation to the sampled output path and retains full-raster admission for codecs that may expand the full source before downsampling. The three-surface and 16 MiB estimates are an engineering model rather than direct measurement of ImageIO internals; they need macOS regression and stress confirmation. Android/portable deliberately do not claim sampled behavior.
- **Tests/validation:** Adds TestSampledNativePixelReservationUsesBoundedImageIOSurfaces and Darwin/iOS-only TestNativeImageDimensionsReportsJPEGDecodeSampling; the existing TestOpenImageSamples50MegapixelJPEG remains unchanged. Agent log says run 48142270317 on #395 failed the original macOS test; this commit intentionally triggers new CI validation. Local Go execution is blocked by Go 1.23.2 vs required 1.26.11. Exact-SHA check-runs returned zero.
- **Follow-up:** Verify the 50 MP regression on macOS with a workflow containing #415; verify iOS/native and portable fallback admission too. #417 records a separate gotd compile correction.

## Commit #416 — remove the duplicate local err declaration in gotd upload

- **SHA:** [0a9574837946841f8b8dd71fc92855b70558aef4](https://github.com/silicon-valley-mafia/TDrive/commit/0a9574837946841f8b8dd71fc92855b70558aef4)
- **Message/date:** fix: remove duplicate upload error declaration — Deepesh J, 2026-12-08 20:54:14 UTC.
- **Files:** backend/tgclient/gotd.go; one deletion.
- **Code changes:** Removes a redundant var err immediately before the gotd upload branch, because #411's earlier reservation, err short declaration already declared err in the same function scope. Both the known-size uploader branch and the stream uploader branch reuse that variable.
- **Root cause/motivation:** Adding upload-memory reservation introduced an err declaration earlier in sendFileWithThumbnail; the pre-existing later declaration became a same-scope redeclaration and caused compilation failure.
- **Status:** **Compile-only correction.** No intended runtime behavior change.
- **Classification:** Go compile fix; follow-up to memory-budget integration.
- **Pros/cons:** Minimal correction keeps one shared error variable. It fixes a compile issue in the new upload reservation path, while #415's macOS ImageIO change is independent.
- **Tests/validation:** No tests changed. Source reviewer log says run 48157775420 targeted the parent #415 code and found the duplicate err declaration in gotd.go, with Windows, Android and targeted race compile jobs failing. This commit fixes the compile issue but does not retroactively change that immutable checkout. Exact-SHA check-runs returned zero.
- **Follow-up:** Include #416 in the next scheduled full build/race matrix; verify #415's Darwin-only 50 MP regression separately.

## Commit #417 — record the upload compile correction and blocked local test environment

- **SHA:** [4201f6c36497f0d7b172ca1aef11292c5ad8f3be](https://github.com/silicon-valley-mafia/TDrive/commit/4201f6c36497f0d7b172ca1aef11292c5ad8f3be)
- **Message/date:** docs: record upload compile fix [skip ci] — Deepesh J, 2026-12-08 20:54:23 UTC.
- **Files:** .review/AGENT-LOG.md; 10 additions.
- **Code changes:** Adds a report that run 48157775420 exposed a duplicate err declaration in backend/tgclient/gotd.go after the upload-part reservation was introduced; the reported compile failure appeared in Windows, Android and targeted race. It identifies #416 as removal of the redundant declaration and notes local Go 1.23.2 cannot run the repository's Go 1.26.11 test suite. The entry says no local Go or gofmt pass is claimed.
- **Root cause/motivation:** Preserve the build failure/correction as a source log rather than leaving the compile defect implicit in the commit sequence.
- **Status:** **Documentation/CI handover only.** Does not itself validate #416.
- **Classification:** CI build diagnosis; toolchain limitation; test handover.
- **Pros/cons:** Correctly attributes the failure to the previous source head and avoids claiming local verification. The short report does not include a complete final per-job matrix.
- **Tests/validation:** Agent-log report for run 48157775420 on #415's pre-#416 head; exact-SHA check-runs for #417 returned zero. No local tests executed.
- **Follow-up:** Verify the next workflow after #416; preserve the Mac ImageIO result as an independent gate.

## Commit #418 — wire chunked browser File and data-URI imports into the upload queue

- **SHA:** [31373e8adbf3e5e35f6452cc8516f00535790540](https://github.com/silicon-valley-mafia/TDrive/commit/31373e8adbf3e5e35f6452cc8516f00535790540)
- **Message/date:** U3: wire chunked browser file intake — Deepesh J, 2026-12-08 20:56:32 UTC.
- **Files:** .review/AGENT-LOG.md; frontend/src/api/files.ts; new frontend/src/modules/browser-file-import.ts and tests; drop overlay/native-file-drop-state modules and tests; transfers.ts and DOM tests; internal/app/app.go, browser_file_import.go and tests; URL batch budget tests; 840 additions and 38 deletions.
- **Code changes:** Adds a renderer bridge module that reads real File objects with file.slice(...).arrayBuffer() in 128 KiB chunks, Base64 encodes each bounded chunk, sends an opaque stage token, contiguous offset and chunk to Go, verifies the returned offset and reports per-item progress. The same module validates bounded image/video data URIs (32 MiB decoded cap, 512-byte header, strict Base64 alphabet/padding and percent escapes) and streams them in chunks through the same backend stage API. The renderer batch path queues browser files and data URIs as BrowserImportItems inside the existing URL batch token/activity/progress queue; per-file and aggregate terminal states follow the common upload path.
- **Drop integration:** readDropPayload files are now actionable. DOM drop and clipboard File payloads are stopped/prevented only on the file-list target. For pointer-based native OS file drags, the renderer waits up to 250 ms and checks a one-shot native-drop correlation record (timestamp, clientX/Y; within 1 second and 24 pixels) before importing browser File bytes, so Wails' path-only native event can win and avoid duplicate upload. Clipboard File paste imports immediately without the delay. A timed-out or unmatched browser File drop uses the chunk bridge. A timer is cleared when the overlay deactivates.
- **Backend changes:** BeginBrowserFileImport takes a dataURI flag so only data URIs are subject to the dedicated 32 MiB browser-data cap, while ordinary File payloads retain the 2 GB per-file cap. Stage creation remains private and token-owned; context cancellation starts an abort goroutine. The existing batch byte quota is reserved/charged before each chunk write. ImportBrowserFileToDriveFS uploads with UploadWithFailuresNamed and preserves the safe browser filename and selected destination.
- **Root cause/motivation:** #404 could recognize browser File payloads and #405 routed URL/HTML only. #413 supplied backend staging but no frontend consumer. This commit wires actual browser bytes into the same queue and Telegram uploader without sending one giant File/blob payload or asking the renderer to choose a local path.
- **Status:** **Browser File and data-URI front-to-back flow implemented, but runtime binding and filesystem lifetime need follow-up verification.**
- **Classification:** Browser-native File intake; chunked IPC; drag/paste; native-vs-browser duplicate suppression; transfer queue/activity integration.
- **Pros/cons:** Keeps chunks bounded and backend byte quota authoritative; verifies offset progression; uses opaque stage tokens and destination/batch checks; preserves normal uploader/Activity/failure semantics. Native/browser correlation is heuristic (250 ms wait, 24-pixel tolerance, one-second event age) and can misclassify/duplicate under event-order/coordinate differences on some webviews; needs real-platform tests. More critically, stage creation/cleanup continues to resolve absolute cache paths using os.MkdirTemp/os.CreateTemp/os.RemoveAll rather than holding an opened cache-root os.Root as mount staging does in #390. A removable-cache unmount or path replacement could therefore redirect creation/removal to the underlying mount point. The stage also retains the entire 32 MiB data-URI string in renderer memory while streaming, avoiding a second whole decoded buffer but not the original source string.
- **Generated binding gap:** frontend/src/api/files.ts resolves BeginBrowserFileImport, WriteBrowserFileImportChunk, ImportBrowserFileToDriveFS and AbortBrowserFileImport through Reflect.get on the generated app binding namespace. At this commit, frontend/bindings/TDrive/internal/app/app.ts is not changed and its checked-in exports do not contain those four methods. Reflect.get avoids a TypeScript export error but does not create Wails runtime call wrappers; until the generated binding file is regenerated and committed, the four bridge calls resolve to missing/undefined entries and cannot work at runtime. Treat this as a blocking integration issue until the generated output contains all four methods and CI confirms the bindings job.
- **Tests/validation:** Adds browser-file-import tests for 128 KiB boundaries, exact offsets, data URI and abort-on-staging-error; Go store tests cover ordered chunks, strict Base64, quota/free-space charging, incomplete files and cancellation; DOM tests cover File drop/paste and Wails native-file correlation. Source log says #418 was the fourth code commit after run #311 within the U3 cadence and no test pass was claimed yet; Go 1.23.2 vs required 1.26.11 blocked local execution. Exact-SHA check-runs returned zero. The generated app.ts file was read at #418 and lacked exports for the four bridge methods.
- **Follow-up:** Regenerate/commit Wails bindings for all four browser import methods; use datadir.OpenCacheDir/os.Root for browser stage creation and cleanup to preserve cache-volume identity; exercise native/browser correlation on Windows, macOS and Linux GTK3/WebKitGTK; run full race/frontend tests on the exact integrated head.

## Commit #419 — report Linux mount-path regression from the earlier GVFS UI masking

- **SHA:** [bf23e4fd4715b7ccb601681b7a679ddd2b2d362b](https://github.com/silicon-valley-mafia/TDrive/commit/bf23e4fd4715b7ccb601681b7a679ddd2b2d362b)
- **Message/date:** review: check 21:05 UTC [skip ci] — silicon-valley-mafia, 2026-12-08 21:02:33 UTC.
- **Files:** .review/REVIEW.md; reviewer findings/status only.
- **Code changes:** Records run 48159078979 on head 0a9574837946841f8b8dd71fc92855b70558aef4 (#416). Linux Tests and frontend build and Targeted race detector jobs failed the same internal/app assertion: TestAppMountDrivePinsResolvedActiveDrive expected MountView.Location /safe/mount but got Tdrive personal. The reviewer attributes the regression to #408's Linux mountView conversion, which replaced every absolute path with the display label rather than masking only real GVFS filesystem paths. The reviewer asks to keep both the ordinary absolute-path test and the GVFS privacy test unchanged, and to narrow masking to /run/user/<uid>/gvfs or add a separate internal-only GVFS path field.
- **Additional platform note:** The #415 ImageIO sampled working-set fix had not yet been proven on macOS at this checkpoint; macOS jobs for the current run were queued. The earlier macOS 50 MP failure came from parent #395; reviewer re-run 48142270317 had iOS pass, macOS fail and WebKit cancelled.
- **Root cause/motivation:** #408 changed a public mount-view location field for a cache-validation/privacy concern but failed to preserve ordinary absolute mount paths on Linux.
- **Status:** **Reviewer-reported Linux regression.** No code change.
- **Classification:** Cross-platform UI regression; mount-path privacy; CI diagnosis.
- **Pros/cons:** Gives a concrete failing assertion and narrow fix. The fix must hide only internal GVFS implementation paths while preserving normal user-visible filesystem paths.
- **Tests/validation:** Agent review report for run 48159078979 on head #416, not the #419 SHA. That run had Linux test and race failures; macOS was queued. Exact-SHA check-runs for #419 returned zero.
- **Follow-up:** #420 narrows the Linux path filter; validate ordinary absolute path and GVFS cases in a later Linux/race CI run.

## Commit #420 — preserve ordinary absolute Linux mount paths and mask only GVFS paths

- **SHA:** [18ea66c31bd146049c89e2959a6e39ae98207e8f](https://github.com/silicon-valley-mafia/TDrive/commit/18ea66c31bd146049c89e2959a6e39ae98207e8f)
- **Message/date:** fix: preserve ordinary Linux mount paths [skip ci] — Deepesh J, 2026-12-08 21:06:40 UTC.
- **Files:** internal/app/mount.go and mount_test.go; 64 additions and 1 deletion.
- **Code changes:** Changes mountView to replace a Linux absolute location with the friendly status label only when isLinuxGVFSMountPath recognizes it as a GVFS implementation path. The helper accepts the exact /run/user/<numeric uid>/gvfs root or descendants and the legacy ~/.gvfs root or descendants, using component-aware filepath.Rel checks. It rejects ordinary absolute paths such as /safe/mount, relative paths, malformed UID paths, /gvfs-other siblings and ~/.gvfs-other. Adds TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots with accepted/rejected path variants; existing normal absolute-path and GVFS privacy tests remain.
- **Root cause/motivation:** #408's broad “any absolute Linux path” redaction broke ordinary mount path display and failed TestAppMountDrivePinsResolvedActiveDrive.
- **Status:** **Targeted regression correction.** It narrows presentation-layer path masking only.
- **Classification:** Linux mount UI; privacy boundary; path-component classification; regression test.
- **Pros/cons:** Hides the internal GVFS mount path needed for backend cache-overlap checks while restoring ordinary absolute Linux mount paths. The helper recognizes path forms, not whether a directory currently exists or is actually a live GVFS mount; it relies on the connector's source of location. It handles runtime GVFS and legacy .gvfs forms and rejects similar sibling prefixes.
- **Tests/validation:** Adds TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots and retains ordinary path regression coverage. [skip ci]; no exact-SHA check-runs returned. A later exact-head Linux/race job is required to establish the regression is fixed.
- **Follow-up:** Validate #420 together with #418 in Linux tests and race; still require generated Wails bridge bindings and opened-root browser staging before declaring U3 intake complete.

## Commit #421 — reviewer identifies browser-file binding, data-URI error and HTML fallback defects

- **SHA:** [49af9b97b14a969fbee404a23667d94cdf2c7e64](https://github.com/silicon-valley-mafia/TDrive/commit/49af9b97b14a969fbee404a23667d94cdf2c7e64)
- **Message/date:** review: check 21:10 UTC [skip ci] — silicon-valley-mafia, 2026-12-08 21:07:09 UTC.
- **Files:** .review/REVIEW.md; reviewer findings only.
- **Code changes:** Records the reviewer’s result from run 48159580871 on #418 head 31373e8adbf3e5e35f6452cc8516f00535790540. Static/vulnerability analysis and Android passed; the reviewer cancelled the remaining run to prioritize another PR's Mac runner. Identifies three defects: (1) generated bindings and frontend mocks lack AbortBrowserFileImport, BeginBrowserFileImport, ImportBrowserFileToDriveFS and WriteBrowserFileImportChunk; this produced a generated-bindings failure and 53 frontend failures; (2) the malformed-base64 data-URI test receives a raw base64 decode error instead of ErrURLDataURIInvalid, failing Linux and Windows builds/tests; (3) the HTML media source classifier returns unsupported instead of extracting two img/video src URLs in the non-DOM fallback.
- **Root cause/motivation:** #418 used Reflect.get to avoid a compile-time generated-binding export dependency, but the runtime wrappers and vi.mock factories had not actually been generated/updated. The decoder leaked a low-level parser error instead of its public sentinel, and the regex fallback was incorrectly escaped.
- **Status:** **Reviewer defect report; no product code changed.**
- **Classification:** Wails binding integration; Go error contract; browser HTML parsing regression; CI diagnosis.
- **Pros/cons:** Gives concrete failing job families and three independent repair targets. The reviewer correctly avoids treating cancelled jobs as platform passes. The binding correction needs both generated exports and all test mocks, not only a renderer type cast.
- **Tests/validation:** Source reviewer report for run 48159580871 on #418, not #421. Static/vulnerability and Android passed; run cancelled before remaining results. The exact-SHA check-runs query returned zero.
- **Follow-up:** #426 regenerates the bindings, updates mocks, normalizes the base64 error and adds bounded HTML fallback parsing; #428 corrects the fallback regex escaping.

## Commit #422 — import filepath in GVFS mount path tests

- **SHA:** [6d47ea18d7396986fcfbf41c11c8628d27f492f7](https://github.com/silicon-valley-mafia/TDrive/commit/6d47ea18d7396986fcfbf41c11c8628d27f492f7)
- **Message/date:** fix: import path helper in mount tests [skip ci] — Deepesh J, 2026-12-08 21:07:15 UTC.
- **Files:** internal/app/mount_test.go; one import addition and two blank-line deletions.
- **Code changes:** Adds path/filepath for the new GVFS path-boundary tests and removes excess blank lines before TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots.
- **Root cause/motivation:** #420's newly added test uses filepath.Join/Rel semantics but had not imported filepath.
- **Status:** **Test compile correction and formatting.**
- **Classification:** Go test import/build fix.
- **Pros/cons:** Minimal correction, no production behavior change. Confirms #420's initial test file would not compile until this import was added.
- **Tests/validation:** No new test. Exact-SHA check-runs returned zero.
- **Follow-up:** #423 formats the production helper; #424 expands path boundary coverage.

## Commit #423 — normalize Linux GVFS helper formatting

- **SHA:** [dd163ae49f4d85396f997739695693ec7d485cf2](https://github.com/silicon-valley-mafia/TDrive/commit/dd163ae49f4d85396f997739695693ec7d485cf2)
- **Message/date:** style: normalize mount path formatting [skip ci] — Deepesh J, 2026-12-08 21:08:20 UTC.
- **Files:** internal/app/mount.go; one blank-line deletion.
- **Code changes:** Removes one excess blank line before isLinuxGVFSMountPath.
- **Root cause/motivation:** Normalize layout around the helper introduced in #420.
- **Status:** **Style-only.**
- **Classification:** Go formatting cleanup.
- **Pros/cons:** No behavior change; reduces diff noise. No downside.
- **Tests/validation:** No test change. Exact-SHA check-runs returned zero.
- **Follow-up:** #424 adds extra path-boundary and Unicode cases.

## Commit #424 — extend GVFS path boundary and Unicode test cases

- **SHA:** [56d6749b2703721e33d418634eb1580f23c165b9](https://github.com/silicon-valley-mafia/TDrive/commit/56d6749b2703721e33d418634eb1580f23c165b9)
- **Message/date:** test: cover Linux GVFS path boundaries — Deepesh J, 2026-12-08 21:08:44 UTC.
- **Files:** internal/app/mount_test.go; four additions.
- **Code changes/tests:** Extends TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots with a long nested Unicode path under legacy ~/.gvfs, empty path, ordinary path under /run/user but outside gvfs, and normalized traversal using gvfs/../other. The test asserts the nested Unicode path remains a valid GVFS descendant and all the outside/empty cases remain unmasked.
- **Root cause/motivation:** The display filter must be component-aware across Unicode/long path components and must not mistake other runtime directories or a cleaned traversal outside GVFS as part of the GVFS mount.
- **Status:** **Regression-test extension only.**
- **Classification:** Path containment; Unicode/long path; negative boundary tests.
- **Pros/cons:** Adds coverage for empty, outside, traversal and Unicode paths. This is still a helper-level test; it does not require an actual mounted GVFS daemon or test the Linux connector's mount-spec discovery.
- **Tests/validation:** Extends the table-driven GVFS path test. Run 48161838268 (#318) is recorded later in #425 on this exact head: generated bindings succeeded; all other jobs were cancelled/not run when the branch advanced. It does not validate these new tests.
- **Follow-up:** Preserve ordinary absolute path and GVFS-specific UI tests; validate the helper in a later Linux test/race run.

## Commit #425 — record Linux GVFS path regression correction and cancelled run 318

- **SHA:** [ade2ae9059c35b194b7f07da7982a02e4c7fb0da](https://github.com/silicon-valley-mafia/TDrive/commit/ade2ae9059c35b194b7f07da7982a02e4c7fb0da)
- **Message/date:** docs: record Linux mount-path regression fix [skip ci] — Deepesh J, 2026-12-08 21:09:48 UTC.
- **Files:** .review/AGENT-LOG.md; 13 additions.
- **Code changes:** Marks the Linux GVFS mount-path display fix as done after #420/#422–#424. Records that the cache validator continues to use raw controller.Status().Location, while mountView masks only runtime GVFS or legacy ~/.gvfs paths. Summarizes the test matrix for ordinary paths, GVFS roots/descendants, long Unicode paths, non-numeric runtime locations, sibling directories, relative paths and traversal outside the GVFS root. It also records local Go execution was blocked because the available version is 1.23.2 while the repository requires Go 1.26.11.
- **CI state:** Run 48161838268 (#318) on head 56d6749b2703721e33d418634eb1580f23c165b9 ended cancelled after the branch advanced to this Markdown-only log commit. Generated bindings passed; Tests/frontend, static/vulnerability, Linux Wails, browser contracts, Windows Wails, targeted race and Android were cancelled; Darwin, iOS and WebKit were queued and not run. No test verification of the GVFS helper is claimed.
- **Root cause/motivation:** Preserve the exact fix scope and distinguish the earlier Linux/race regression from the later cancelled validation attempt.
- **Status:** **Agent-log handover only.** It records completion of a code correction, not a CI-verified pass.
- **Classification:** CI bookkeeping; Linux display privacy; path validation; toolchain limitation.
- **Pros/cons:** Correctly records the exact helper/test scope and refuses to overstate the cancelled workflow. The helper-level Linux tests still need an executed run.
- **Tests/validation:** Source agent-log report for run 48161838268 on #424; only generated bindings succeeded. Exact-SHA check-runs for #425 returned zero.
- **Follow-up:** Include the GVFS boundary tests in a completed Linux/race run; do not count run 318 as green.

## Commit #426 — repair browser import bindings, Base64 error classification and bounded HTML media extraction

- **SHA:** [e74e0c09d7c85bf1f4205ccc517df46d484b7bb7](https://github.com/silicon-valley-mafia/TDrive/commit/e74e0c09d7c85bf1f4205ccc517df46d484b7bb7)
- **Message/date:** U3: repair browser import and drop handling — Deepesh J, 2026-12-08 21:19:50 UTC.
- **Files:** backend/services/file/data_url_download.go; frontend/bindings/TDrive/internal/app/app.ts; frontend/src/api.media.test.ts, main.dom.test.ts, delete.dom.test.ts, transfers.android-folder.dom.test.ts, transfers.dom.test.ts, transfers.download-destination.dom.test.ts, transfers.download.dom.test.ts and updates.dom.test.ts; frontend/src/modules/drop-payload.ts and drop-payload.test.ts; 114 additions and 5 deletions.
- **Code changes:** Adds the four missing generated Wails app exports for AbortBrowserFileImport, BeginBrowserFileImport, ImportBrowserFileToDriveFS and WriteBrowserFileImportChunk, with the binding call IDs from the generated API: 1987763953, 4100068756, 743951975 and 1479333715. Updates the identified frontend vi.mock factories so app-module mocks expose the four new functions. In DownloadDataURI, malformed Base64 decode failures are wrapped with ErrURLDataURIInvalid while preserving the underlying text in the error; errors.Is now matches the public sentinel rather than leaking only a low-level base64 error.
- **HTML fallback:** Adds a 64 KiB raw HTML bound and a maximum of 20 extracted media sources. DOMParser-based parsing slices to 20 results and accepts source values only if non-empty and no longer than 8 KiB. A non-DOM fallback attempts to extract quoted/unquoted src attributes from img/video/source markup and accepts source children only when inside a video element. The initial fallback regex in this commit is over-escaped (literal backslash sequences instead of regex word boundaries/whitespace), so it does not correctly match normal HTML; #428 corrects those patterns.
- **Root cause/motivation:** #421 found the browser-file bridge had backend methods but no generated Wails wrappers or mock exports, malformed Base64 errors violated the expected sentinel, and the no-DOM HTML extraction fallback did not extract valid media sources.
- **Status:** **Three reviewer findings addressed in code, with the HTML fallback still defective until #428.** This code commit carries no [skip ci], so it is the next intended CI trigger after the four-commit sequence recorded in the source log.
- **Classification:** Generated Wails API; frontend mock compatibility; data-URI error contract; bounded HTML parser; U3 browser intake.
- **Pros/cons:** Restores actual Wails method wrappers and mock surface, gives Base64 errors a consistent errors.Is contract, and bounds DOM/fallback parsing to 64 KiB/20 sources/8 KiB per URL. The generated method IDs must be checked against the matching backend method hash and regenerated binding job; manually committed generated output alone is not verification. The fallback parser is a narrow tag/attribute scanner rather than a full HTML parser, and it needs the #428 regex correction plus edge-case coverage.
- **Tests/validation:** Adds tests for bounded quoted/unquoted HTML media src extraction and ignored oversized HTML. Updates all listed mocks. The CI findings in #421 came from run 48159580871 on #418, not this commit; no exact-SHA check-runs returned for #426. No pass is claimed.
- **Follow-up:** #428 fixes the over-escaped fallback patterns; run generated bindings, full frontend tests and Go race/build against a head containing #426/#428.

## Commit #427 — record cancelled run 318 and leave Phase B localization closed

- **SHA:** [91154abea0757e8a14b99b4bfdf52aea4bb05330](https://github.com/silicon-valley-mafia/TDrive/commit/91154abea0757e8a14b99b4bfdf52aea4bb05330)
- **Message/date:** docs: record cancelled validation run [skip ci] — Deepesh J, 2026-12-08 21:19:52 UTC.
- **Files:** .review/AGENT-LOG.md; 8 additions.
- **Code changes:** Appends the final outcome for run 48161838268 (#318) on head 56d6749b2703721e33d418634eb1580f23c165b9: generated bindings succeeded; Tests/frontend, static/vulnerability, Linux Wails, browser contracts, Windows Wails, targeted race and Android were cancelled; Darwin Wails, iOS and WebKit were queued/not run. The workflow ended cancelled after the branch advanced to a Markdown-only log commit. It explicitly states the run provides no test verification for the Linux GVFS display-path fix and does not claim a manual dispatch/rerun. It also notes earlier queued platform work was not passed and Phase B localization was already marked done.
- **Root cause/motivation:** Close the CI snapshot for run 318 without pretending that the successful generated-binding job validates the code/tests.
- **Status:** **CI bookkeeping only.** No product code change.
- **Classification:** CI state; platform verification gap; review handover.
- **Pros/cons:** Accurate about cancelled vs passed/queued. The run tested #424, not #427 and not #426.
- **Tests/validation:** Agent-log report for run 48161838268, tested head #424; exact-SHA check-runs for #427 returned zero.
- **Follow-up:** New code fixes #426/#428 need their own exact-head validation; run 318 is not green evidence.

## Commit #428 — correct escaped regex patterns in the no-DOM HTML media fallback

- **SHA:** [bb18e902795f077482e41e1ff4691ae6b9e8e809](https://github.com/silicon-valley-mafia/TDrive/commit/bb18e902795f077482e41e1ff4691ae6b9e8e809)
- **Message/date:** U3: correct media drop fallback patterns — Deepesh J, 2026-12-08 21:20:27 UTC.
- **Files:** frontend/src/modules/drop-payload.ts; two additions and two deletions.
- **Code changes:** Corrects the no-DOM HTML regexes added in #426 from patterns that matched literal backslashes (over-escaped \\b, \\/video and \\s) to actual JavaScript regex word/whitespace boundaries. The tag pattern now recognizes img/video/source tags and closing video tags, and the attribute pattern recognizes quoted or unquoted src values without accepting whitespace or markup delimiters in an unquoted value.
- **Root cause/motivation:** #426's fallback string had double-escaped regex boundaries, so normal HTML src attributes were not detected in runtimes without DOMParser; the new test would fail on its intended input.
- **Status:** **Regex correctness fix.** The bounded DOMParser path remains unchanged.
- **Classification:** HTML parsing fallback; regex escape correction; U3 media drop.
- **Pros/cons:** Restores extraction in non-DOM runtimes while preserving the 64 KiB HTML cap, 20-source cap and 8 KiB value cap. It remains a constrained regex-based tag/attribute scanner, not a full HTML parser; quoted attributes containing unusual embedded characters and malformed tag structures still need tests.
- **Tests/validation:** The tests introduced in #426 cover quoted and unquoted media src plus HTML beyond the raw bound. This commit changes only the regex and adds no separate test. Exact-SHA check-runs returned zero; no test pass is claimed.
- **Follow-up:** Run frontend Vitest/typecheck and browser contracts on an exact head with #426/#428; ensure browser behavior is consistent where DOMParser exists and where it does not.

## Commit #429 — honor the configured XDG_RUNTIME_DIR when masking GVFS paths

- **SHA:** [fd3b59cc0c1ca28261e090d56c9df23f228eeb79](https://github.com/silicon-valley-mafia/TDrive/commit/fd3b59cc0c1ca28261e090d56c9df23f228eeb79)
- **Message/date:** fix: honor configured GVFS runtime root [skip ci] — Deepesh J, 2026-12-08 21:20:31 UTC.
- **Files:** internal/app/mount.go and mount_test.go; 31 additions and 22 deletions.
- **Code changes:** Replaces the hard-coded Linux /run/user/<numeric uid>/gvfs recognition with roots derived from the actual configured XDG_RUNTIME_DIR. The helper now builds XDG_RUNTIME_DIR/gvfs only when the environment value is non-empty and absolute, then adds HOME/.gvfs as legacy fallback. It classifies a path as GVFS only if filepath.Rel places it at the selected root or a component-bounded descendant. The code no longer assumes the runtime UID is numeric or that XDG_RUNTIME_DIR must be under /run/user. Tests now set XDG_RUNTIME_DIR to a temp path and cover the configured root, descendants, long Unicode nested paths, different runtime root, sibling gvfs-other, outside runtime path, ordinary path and traversal.
- **Root cause/motivation:** Linux desktop sessions can set XDG_RUNTIME_DIR to a nonstandard absolute location. #420's /run/user/<uid>/gvfs-only rule would fail to recognize a legitimate GVFS mount in those sessions and expose the raw implementation path in MountView.
- **Status:** **Runtime-root compatibility correction.** The old hard-coded numeric UID restriction is removed; legacy HOME/.gvfs remains recognized.
- **Classification:** Linux environment/path configuration; mount UI privacy; cross-session compatibility.
- **Pros/cons:** Uses the same configured runtime root concept as the Linux connector instead of assuming /run/user. It rejects relative XDG_RUNTIME_DIR values and continues with the legacy home fallback. The helper only recognizes path structure and trusts XDG_RUNTIME_DIR/HOME; it does not independently verify that the root is a real GVFS FUSE mount, so correctness depends on the connector returning the internal path only for a resolved GVFS mount.
- **Tests/validation:** Rewrites TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots to inject XDG_RUNTIME_DIR and cover the custom root plus fallback path. [skip ci]; exact-SHA check-runs returned zero.
- **Follow-up:** #430 verifies that legacy HOME/.gvfs remains recognized when XDG_RUNTIME_DIR is unset or relative.

## Commit #430 — test legacy GVFS fallback when XDG_RUNTIME_DIR is unavailable

- **SHA:** [d1add7d7d919a2be910d2d0f8b02370dffd9a67e](https://github.com/silicon-valley-mafia/TDrive/commit/d1add7d7d919a2be910d2d0f8b02370dffd9a67e)
- **Message/date:** test: cover legacy GVFS runtime fallback [skip ci] — Deepesh J, 2026-12-08 21:21:01 UTC.
- **Files:** internal/app/mount_test.go; 26 additions.
- **Code changes/tests:** Adds TestIsLinuxGVFSMountPathFallsBackToLegacyHomeWithoutAbsoluteRuntimeDir. It tests XDG_RUNTIME_DIR unset and set to a relative path, while HOME points at a temporary directory containing the legacy .gvfs mount path. It requires the legacy path to be recognized in both cases and explicitly rejects a standard-looking /run/user/1000/gvfs path when that directory is not the configured runtime root.
- **Root cause/motivation:** #429 makes XDG_RUNTIME_DIR authoritative when it is absolute; the legacy home fallback must remain functional when the environment variable is absent or invalid.
- **Status:** **Test-only compatibility coverage.**
- **Classification:** Linux environment fallback; mount path test.
- **Pros/cons:** Verifies the intended fallback and prevents regression to globally recognizing a hard-coded /run/user/1000 path. It tests string/path classification with a controlled environment rather than a live GVFS mount.
- **Tests/validation:** Adds a table with unset and relative XDG_RUNTIME_DIR. Exact-SHA check-runs returned zero; no CI pass is claimed.
- **Follow-up:** Verify configured and legacy GVFS behavior in an executed Linux test/race run, alongside the browser import fixes from #426/#428.

## Commit #431 — record browser-import CI repairs and the corrected-head queue state

- **SHA:** [3dad38775954dbf803af32c86c1331c0a314b0fc](https://github.com/silicon-valley-mafia/TDrive/commit/3dad38775954dbf803af32c86c1331c0a314b0fc)
- **Message/date:** U3: record browser import CI repairs [skip ci] — Deepesh J, 2026-12-08 21:21:02 UTC.
- **Files:** .review/AGENT-LOG.md; 8 additions.
- **Code changes:** Appends a summary of the three reviewer defects from run 48159580871 on #418: missing generated bindings/mocks for four browser-file methods, malformed Base64 error not matching ErrURLDataURIInvalid, and broken non-DOM HTML media extraction. It identifies #426 as the repair for bindings, mock exports, the sentinel error and bounded HTML fallback; it identifies #428 as the correction to the over-escaped regex. The log says the generated method IDs came from the CI generator diff and the updated mocks cover eight App-binding mock factories.
- **CI state:** Reports run 48164098987 was created on corrected HTML-fallback head bb18e902. At the time of this note all 11 jobs were queued; no result existed yet. Also records the prior run 48159580871 had typecheck/lint success, frontend coverage failure due missing methods and HTML extraction, Linux/Windows failures on malformed_base64, Android/static success and other platform jobs cancelled or race cancelled.
- **Root cause/motivation:** Preserve the reviewer’s triage and the state of the new exact-head validation after #426/#428.
- **Status:** **Agent-log handover only.** No product source change.
- **Classification:** CI status; generated binding repair; Go error contract; HTML parsing.
- **Pros/cons:** Clearly attributes the earlier failures to the exact #418 head and records the follow-up fixes without claiming they passed. The corrected-head run was merely queued when this record was written.
- **Tests/validation:** Agent-log report only; exact-SHA check-runs for #431 returned zero.
- **Follow-up:** Record final outcomes for 48164098987 when known; validate the #426/#428 corrections in the completed workflow.

## Commit #432 — record corrected HTML fallback and queued CI state

- **SHA:** [dc87ea8d0ffc4baab66f1e9d146177e16aa31e21](https://github.com/silicon-valley-mafia/TDrive/commit/dc87ea8d0ffc4baab66f1e9d146177e16aa31e21)
- **Message/date:** U3: record corrected drop fallback and CI state [skip ci] — Deepesh J, 2026-12-08 21:21:20 UTC.
- **Files:** .review/AGENT-LOG.md; 6 additions.
- **Code changes:** Records that the HTML fallback at branch head bb18e902 uses single-escaped JavaScript regex boundaries, 64 KiB HTML bound and 8 KiB source-value bound, and that extraction is restricted to image/video media elements. Updates the CI snapshot: run 48164098987 had generated-bindings job 147824155393 started, while all other jobs remained queued at this poll.
- **Root cause/motivation:** Capture a refreshed status snapshot after #428's regex correction and while the CI queue was waiting for scarce runners.
- **Status:** **Documentation-only status update.**
- **Classification:** CI handover; HTML media parser verification.
- **Pros/cons:** Makes explicit that source inspection confirmed the intended regex and limits. It does not establish that the tests passed or that the generated bindings job completed.
- **Tests/validation:** No product tests changed. Agent-log snapshot for run 48164098987; exact-SHA check-runs returned zero.
- **Follow-up:** Wait for a completed exact-head job matrix before calling the fixes verified.

## Commit #433 — retain canonical system GVFS path recognition alongside configured XDG roots

- **SHA:** [2cf1c4bdff0985c0196d7dbb720dd73416103010](https://github.com/silicon-valley-mafia/TDrive/commit/2cf1c4bdff0985c0196d7dbb720dd73416103010)
- **Message/date:** fix: retain canonical GVFS path masking [skip ci] — Deepesh J, 2026-12-08 21:21:37 UTC.
- **Files:** internal/app/mount.go and mount_test.go; 11 additions and 3 deletions.
- **Code changes:** Keeps the custom XDG_RUNTIME_DIR/gvfs root added in #429 but restores recognition of canonical /run/user/<numeric uid>/gvfs paths even when XDG_RUNTIME_DIR is configured to another absolute location. It splits the cleaned path into components, requires run/user, a numeric UID parseable as uint32 and gvfs in the expected component, then falls back to configured XDG_RUNTIME_DIR and legacy HOME/.gvfs roots. Tests change the standard-looking /run/user/1000 path from rejected to accepted and add a negative /run/session/1000 path.
- **Root cause/motivation:** The configured runtime root is authoritative for custom desktops, but some source/controller locations may still arrive in the standard canonical /run/user/<uid>/gvfs form and must not leak through MountView.
- **Status:** **Additional GVFS path-compatibility correction.**
- **Classification:** Linux runtime path matching; privacy filter; environment compatibility.
- **Pros/cons:** Supports both canonical system layout and customized XDG_RUNTIME_DIR, with numeric UID and component-boundary checks. It introduces two runtime-root classes that must stay consistent with the Linux connector's path discovery; future connector changes should update this predicate too. It still recognizes by path shape rather than querying mount identity.
- **Tests/validation:** Updates TestIsLinuxGVFSMountPathMatchesOnlyGVFSRoots to cover the standard canonical root and a false nonstandard path; exact-SHA check-runs returned zero.
- **Follow-up:** #434 tests that mountView actually redacts a custom XDG runtime path while leaving a similar sibling directory visible.

## Commit #434 — test that MountView redacts a custom GVFS path but preserves ordinary paths

- **SHA:** [aa402c543a6061c5830b61733350d32ea04d576c](https://github.com/silicon-valley-mafia/TDrive/commit/aa402c543a6061c5830b61733350d32ea04d576c)
- **Message/date:** test: verify mount view masks custom GVFS paths — Deepesh J, 2026-12-08 21:22:01 UTC.
- **Files:** internal/app/mount_test.go; 29 additions.
- **Code changes/tests:** Adds TestMountViewRedactsConfiguredGVFSMountPath. With an injected absolute XDG_RUNTIME_DIR, a mounted status whose Location is that runtime's gvfs/dav path must produce the friendly label TDrive in MountView. A sibling path under gvfs-other must remain the ordinary absolute path. This verifies the full presentation transformation rather than only the helper predicate.
- **Root cause/motivation:** #429/#433 changed which paths are classified as internal GVFS paths; a direct MountView-level regression was needed to prove the raw implementation path is hidden while ordinary/similar paths remain visible.
- **Status:** **Test-only UI/privacy coverage.**
- **Classification:** Mount presentation; path privacy; regression test.
- **Pros/cons:** Tests both redaction and non-redaction with a custom runtime root. It does not exercise a real GVFS FUSE mount or a concurrent mount-path change.
- **Tests/validation:** Adds TestMountViewRedactsConfiguredGVFSMountPath; exact-SHA check-runs returned zero.
- **Follow-up:** Validate the helper and MountView tests on Linux in a completed CI/race job; preserve existing ordinary absolute-path behavior.

## Commit #435 — remove displaced Wails method comments from generated bindings

- **SHA:** [fb10da75617504e3cc60e198d60a64748e13e0e4](https://github.com/silicon-valley-mafia/TDrive/commit/fb10da75617504e3cc60e198d60a64748e13e0e4)
- **Message/date:** U3: restore generated binding comment placement — Deepesh J, 2026-12-08 21:24:44 UTC.
- **Files:** frontend/bindings/TDrive/internal/app/app.ts; 9 deletions.
- **Code changes:** Removes the BeginURLImportBatch documentation comment that had been left directly above BeginBrowserFileImport, and removes the ImportPaths documentation block that had been displaced above ImportBrowserFileToDriveFS. The new browser methods remain present; this change only removes the misleading comment blocks, with #437 restoring them immediately above their correct method declarations.
- **Root cause/motivation:** The #426 generated binding insertions placed four new browser methods between existing methods without moving the existing comments. The generated binding check consequently saw a comment placement diff even though method signatures and call IDs themselves matched.
- **Status:** **Generated-binding comment-layout correction, not yet fully synchronized.**
- **Classification:** Wails generated artefact; method documentation alignment.
- **Pros/cons:** Removes incorrect documentation from the new method declarations. As an intermediate state, it leaves BeginURLImportBatch and ImportPaths without their documentation until #437 re-adds the comments in the correct locations.
- **Tests/validation:** The source log says run 48164098987's Generated bindings job failed on the two displaced comments; this commit removes those blocks. Exact-SHA check-runs returned zero.
- **Follow-up:** #436 records the generator output and next run; #437 restores the comments in the correct positions and adds browser-upload tests.

## Commit #436 — record generated-binding comment correction and in-progress CI state

- **SHA:** [9565ed288029c50e64c1606d17f0afe6b8bf53d9](https://github.com/silicon-valley-mafia/TDrive/commit/9565ed288029c50e64c1606d17f0afe6b8bf53d9)
- **Message/date:** U3: record generated binding correction [skip ci] — Deepesh J, 2026-12-08 21:26:12 UTC.
- **Files:** .review/AGENT-LOG.md; 8 additions.
- **Code changes:** Records that generated-bindings job in run 48164098987 failed only because the BeginURLImportBatch and ImportPaths method comments were displaced. It says the four browser method IDs/signatures matched the generator output and that #435 removed the misplaced blocks. A targeted Node regex smoke test against the HTML image+video sample returned the two expected URLs; the log explicitly says this is not a substitute for Vitest/CI. It also records run 48164919360 was created on #435 head fb10da75; at 21:26:02 the Linux Wails job was in progress and the other ten jobs were queued.
- **Root cause/motivation:** Preserve the generated binding failure and correction, along with exact CI queue state, before the next code push.
- **Status:** **Agent-log status update only.**
- **Classification:** CI handover; generated binding artefact; parser smoke test.
- **Pros/cons:** Distinguishes a targeted Node smoke test from the full frontend suite and accurately reports queued jobs. It does not show that either generated bindings or the rest of the build completed green.
- **Tests/validation:** Agent-log report for run 48164919360, tested #435; exact-SHA check-runs returned zero for #436.
- **Follow-up:** Restore the two method comments after the generated wrapper declarations and verify a completed run on the corrected head.

## Commit #437 — restore generated method comments and test browser File/data-URI Activity behavior

- **SHA:** [f6d23f56abc091aa9fb077b148eaa96fe61bc8d1](https://github.com/silicon-valley-mafia/TDrive/commit/f6d23f56abc091aa9fb077b148eaa96fe61bc8d1)
- **Message/date:** U3: restore binding docs and test browser uploads — Deepesh J, 2026-12-08 21:31:19 UTC.
- **Files:** frontend/bindings/TDrive/internal/app/app.ts; frontend/src/modules/transfers.dom.test.ts; 127 additions and 1 deletion.
- **Code changes:** Restores the BeginURLImportBatch doc comment immediately before BeginURLImportBatch and the ImportPaths doc block immediately before ImportPaths in the generated Wails binding file. Adds transfer-level mocks and five DOM tests: successful File drop uses the shared upload queue and Activity row; valid pasted image data URI uses bounded browser staging; unsupported data URI is rejected before Activity creation; empty/over-20/oversized browser drops are skipped without beginning a batch; staging failure reports a failed browser import and still releases the batch token.
- **Root cause/motivation:** #435 removed comments that the Wails generator expects, while #418's chunk staging lacked end-to-end transfer-level tests proving File/data-URI items reach the common queue and Activity pipeline.
- **Status:** **Generated comment alignment restored and transfer integration tests added.**
- **Classification:** Wails generated binding alignment; frontend transfer/activity; browser-file and data-URI integration tests.
- **Pros/cons:** Restores the exact generated method-doc placement and exercises queue token begin/end and Activity outcome across success, rejection and stage failure. The added DOM tests mock the lower-level bridge functions; they do not themselves exercise real Wails method dispatch or actual chunk transfers end-to-end. Generated binding runtime correctness still requires the generated-bindings CI job.
- **Tests/validation:** Adds five tests in transfers.dom.test.ts. Agent log records run 48164919360 on #435: Generated bindings failed on displaced comments; Tests/frontend failed only the global branch-coverage threshold (79.78%; 2,481 tests across 246 files passed, no assertion failures); Linux/Windows Wails, browser, race, Android and static jobs were in progress, with iOS/macOS/WebKit queued. A new run 48166167090 was created on #437 head and was queued at the source-log snapshot. Exact-SHA check-runs returned zero.
- **Follow-up:** #438 records both run states; #439 identifies a Windows-only mode-bit assertion failure in the new Go stage test and #440 fixes it. Re-run the whole Go/frontend/bindings matrix on an exact head containing #437.

## Commit #438 — record the combined binding/test repair and CI state

- **SHA:** [b5b0e47fa4031b3719b48a2f06c5a79c862657f1](https://github.com/silicon-valley-mafia/TDrive/commit/b5b0e47fa4031b3719b48a2f06c5a79c862657f1)
- **Message/date:** U3: record combined repair and CI state [skip ci] — Deepesh J, 2026-12-08 21:31:54 UTC.
- **Files:** .review/AGENT-LOG.md; 7 additions.
- **Code changes:** Records #437's restoration of generated binding comments and five new browser transfer/Activity tests. It closes the earlier binding comment mismatch as a source correction but notes the generated job outcome on the new head is pending.
- **CI report:** Run 48164919360 on #435 head fb10da75 had Generated bindings fail because the two comments were displaced; Tests/frontend failed only global branch coverage at 79.78%, although 2,481 tests in 246 files passed with no assertion failures; Linux/Windows Wails, browser, race, Android and static jobs were still in progress; iOS/macOS/WebKit were queued. New run 48166167090 was created on #437 head and was queued at 21:31:43.
- **Root cause/motivation:** Preserve the generated-binding and coverage-threshold failures, plus the corrected head used for the next run.
- **Status:** **Agent-log CI handover only.**
- **Classification:** CI evidence; generated artefact; branch coverage; browser transfer integration.
- **Pros/cons:** Separates a branch coverage threshold failure from assertion failures and documents that all 2,481 tests passed in that checkout. It does not claim the binding check or platform matrix passed on #437.
- **Tests/validation:** Source-log report for 48164919360/#435 and initial state of 48166167090/#437; exact-SHA check-runs returned zero.
- **Follow-up:** #439 records Windows CI failure for #437; #440 changes the test's platform-specific directory-mode expectation and early cleanup.

## Commit #439 — record Windows staging-test failure in CI 48166167090

- **SHA:** [ce93d93c65f0ceb18c36e85667c3288a4600b2b0](https://github.com/silicon-valley-mafia/TDrive/commit/ce93d93c65f0ceb18c36e85667c3288a4600b2b0)
- **Message/date:** U3: record Windows staging test failure [skip ci] — Deepesh J, 2026-12-08 21:43:59 UTC.
- **Files:** .review/AGENT-LOG.md; 9 additions.
- **Code changes:** Records run 48166167090 on head f6d23f56abc091aa9fb077b148eaa96fe61bc8d1. Tests/frontend, browser frontend contracts, generated bindings, targeted race, static/vulnerability, Android and Linux Wails passed. Wails Windows/amd64 failed in internal/app tests because TestBrowserFileImportStoreStagesOrderedChunksAndCleans compared FileMode.Perm with POSIX 0700, while Windows reports 0777. A later TempDir cleanup warning was collateral because the test aborted while its stage file remained open before takeComplete/cleanup. The log notes existing datadir tests already account for inherited Windows per-user ACLs instead of POSIX mode bits.
- **Root cause/motivation:** The new browser staging test assumed POSIX permission-mode semantics on Windows and lacked a deferred cleanup guard before early fatal assertions.
- **Status:** **Test portability finding only; no code changed.**
- **Classification:** Windows-only test failure; filesystem permission abstraction; staging-test cleanup.
- **Pros/cons:** Distinguishes a test expectation failure from an observed production-path defect and identifies the incomplete cleanup triggered by FailNow. The Windows staging root still relies on inherited per-user ACLs, so privacy is governed by parent-directory ACL and runtime platform security rather than os.FileMode.Perm.
- **Tests/validation:** Agent-log report for run 48166167090 on #437: core executed jobs listed above passed; Windows failed the permission assertion; macOS, iOS and standalone WebKit were queued. This is not validation of #440. Exact-SHA check-runs returned zero.
- **Follow-up:** #440 skips the POSIX mode assertion on Windows and defers store.abort immediately after stage creation; run the Windows test again.

## Commit #440 — make browser staging test portable on Windows and guarantee early cleanup

- **SHA:** [084eb7c4cfba9982130f23bb0e776454a469ca3f](https://github.com/silicon-valley-mafia/TDrive/commit/084eb7c4cfba9982130f23bb0e776454a469ca3f)
- **Message/date:** U3: make staging test portable on Windows — Deepesh J, 2026-12-08 21:44:14 UTC.
- **Files:** internal/app/browser_file_import_test.go; 5 additions and 1 deletion.
- **Code changes:** Adds runtime to the test imports and immediately defers store.abort(token) after successful BeginBrowserFileImportStore creation. The test still checks the staging directory mode is 0700 on non-Windows platforms, but skips this os.FileMode.Perm assertion on Windows because Windows ACLs do not expose POSIX mode bits and privacy is inherited from the per-user cache directory ACL.
- **Root cause/motivation:** Run 48166167090 showed the Windows test observed 0777 instead of 0700. Its fatal assertion occurred before the normal completion path, so the open temp file also caused a collateral cleanup warning.
- **Status:** **Test-only cross-platform correction and failure-path cleanup.** No production staging behavior changed.
- **Classification:** Windows test portability; staging cleanup.
- **Pros/cons:** Aligns the test with existing datadir Windows permission semantics and ensures early test failures still abort/close/remove the stage. This does not establish that the actual Windows directory ACL is correctly private; it relies on the selected per-user cache root ACL as the platform guarantee.
- **Tests/validation:** Updates TestBrowserFileImportStoreStagesOrderedChunksAndCleans; no new separate test. Exact-SHA check-runs returned zero. A subsequent Windows Wails test job is still needed to verify the correction.
- **Follow-up:** Run Windows Wails and targeted race tests on an exact head containing #440; retain the distinction between a POSIX mode check and Windows ACL assurance.

## Commit #441 — record final CI results for browser staging portability and update U3 research gaps

- **SHA:** [4873a21d9b27ec4a03bb85e6d352e66b73d983c4](https://github.com/silicon-valley-mafia/TDrive/commit/4873a21d9b27ec4a03bb85e6d352e66b73d983c4)
- **Message/date:** U3: record final CI matrix and research delta [skip ci] — Deepesh J, 2026-12-08 21:49:59 UTC.
- **Files:** .review/AGENT-LOG.md; 22 additions.
- **Code changes:** Adds the final matrix for run 48166167090, tested on immutable code head f6d23f56abc091aa9fb077b148eaa96fe61bc8d1 (#437). Tests/frontend, Browser frontend contracts, Generated bindings, Targeted race, Static/vulnerability, Android and Linux Wails passed. Windows Wails failed because the browser staging test asserted POSIX 0700 permission bits on Windows, where FileMode.Perm returned 0777. macOS Wails, iOS and standalone WebKit were cancelled; Windows Store sideload was also cancelled/not run. The record also captures the updated U3 browser payload priority and outstanding platform research.
- **Research delta:** The proposal names DataTransfer.items in addition to DataTransfer.files. At this code head, the classifier still used DataTransfer.files and the string formats from getData, but had no fallback to file-kind DataTransfer.items when files was empty. The log proposes a bounded fallback with a regression test. It also reiterates that Wails beta.22 source does not prove actual delivery of browser-originated URL/HTML payloads on every platform: Linux GTK3 may consume HTTPS URI-list drops, macOS WKWebView overlay handling is filename-specific, and Windows WebView2 DOM delivery needs manual confirmation.
- **Root cause/motivation:** Preserve exact CI outcomes and update the implementation-versus-proposal gap inventory after browser File staging landed.
- **Status:** **CI and research log only.** It reports that #440 was the next code correction; it does not claim #440 or the whole platform matrix passed.
- **Classification:** CI evidence; browser payload coverage; platform/manual verification planning.
- **Pros/cons:** Separates successful core jobs from a Windows test failure and cancelled platform jobs. It identifies the DataTransfer.items gap rather than assuming Files and items are interchangeable. Browser delivery claims remain source research until manually verified on each webview.
- **Tests/validation:** Agent-log evidence for run 48166167090 on #437; exact-SHA check-runs query returned zero for #441.
- **Follow-up:** #448 implements bounded DataTransfer.items fallback and multi-drop arbitration. Preserve a manual OS/browser validation matrix for Linux GTK3, macOS WKWebView and Windows WebView2.

## Commit #442 — keep cache reset accessible when the selected cache volume is unavailable

- **SHA:** [45307786f42f98cec31fb11804f6c26170d788cf](https://github.com/silicon-valley-mafia/TDrive/commit/45307786f42f98cec31fb11804f6c26170d788cf)
- **Message/date:** fix: keep cache reset available when volume is missing [skip ci] — Deepesh J, 2026-12-08 21:54:07 UTC.
- **Files:** frontend/src/ui/settings/SettingsWindow.svelte and settings-window.dom.test.ts; 10 additions and 9 deletions.
- **Code changes:** The “Use default location” row previously rendered only when cacheLocation.base existed. When the configured removable volume was unavailable, getCacheLocation rejected and the base was absent, so the user could see an error but could not reset the unusable custom cache preference. The condition now also renders when cacheLocationIssue is present. The DOM test models a rejected cache-location request and a startup issue, checks Storage shows the unavailable path/warning, clicks the reset button, and waits for useDefaultCacheLocation plus the restart-required status.
- **Root cause/motivation:** A fail-closed cache preference is the correct backend behavior when its removable volume disappears, but the UI must still expose a recovery action that lets the user choose the OS default again.
- **Status:** **Settings recovery affordance and DOM regression added.**
- **Classification:** Cache preference recovery; unavailable-volume UI; frontend regression test.
- **Pros/cons:** Prevents the user becoming stuck in an unavailable-cache state. At this revision the condition keys off cacheLocationIssue; #445 extends it to runtime cacheLocationError so the action remains available even when a volume becomes unavailable after startup.
- **Tests/validation:** Renames/updates the Settings DOM test to assert reset remains clickable and calls useDefaultCacheLocation. Exact-SHA check-runs returned zero.
- **Follow-up:** #445 includes cacheLocationError in the render condition and adds the after-startup failure scenario.

## Commit #443 — retain cache-cleanup journal until mount-write recovery completes, while removing a large set of existing datadir tests

- **SHA:** [dc03ebeaceb96cc58ec8638e33ac4d48004cc4b3](https://github.com/silicon-valley-mafia/TDrive/commit/dc03ebeaceb96cc58ec8638e33ac4d48004cc4b3)
- **Message/date:** fix: retain cache journal until mount recovery [skip ci] — Deepesh J, 2026-12-08 21:54:18 UTC.
- **Files:** backend/datadir/datadir_test.go; 71 additions and 982 deletions.
- **Code changes:** Adds TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery. It creates an active custom cache and a previous custom cache containing mount-staging/42/pending.stage, schedules cleanup of the previous root, and selects the active root. It calls CleanupPendingCacheLocations for more than the configured retry limit plus extra attempts, requiring errPendingMountStaging each time, the cleanup journal record to remain, Attempts to remain zero, PendingCacheStagingRoots to continue returning the old root, and the staged file to remain. It then simulates recovery by removing the staged file and empty drive/staging directories, runs cleanup again, and asserts the prior TDrive cache child and journal are removed.
- **Root cause/motivation:** Previous cache cleanup is ordered after durable mount-write recovery. If the old cache contains paths referenced by the persistent mount-write journal, deleting the cache or exhausting retry attempts before recovery would orphan staged writes and make recovery impossible. This is a dependency deferral, not a failed cleanup attempt.
- **Status:** **Adds the mount-recovery ordering regression, but also causes an apparent major regression in test coverage.** The cleanup behavior itself is further corrected in #444.
- **Classification:** Deferred cache cleanup; mount-write recovery ordering; datadir regression coverage.
- **Pros/cons:** The new test protects the important invariant that pending mount staging must keep its cleanup record and retry count unchanged until recovery consumes the files. However, the same diff deletes 982 lines from the existing datadir_test.go. A direct comparison of #442 (parent) and #443 found the file shrank from 2,596 lines/82 test functions to 1,684 lines/48 test functions: **35 existing test functions were removed and only one new test was added** (net 34 fewer). The removed tests were not moved to another file in this commit; backend/datadir still contains only datadir_test.go as its test file. Removed coverage includes OpenCacheFile outside-path classification; CreateCacheTemp absolute-name, cleanup and opened-root replacement cases; oversized/missing/matching/mismatching marker and symlink checks; cache override behavior; unavailable-cache fail-closed behavior; cleanup of owned scratch files; changed-volume and replaced-path preservation; malformed/oversized/symlinked/relative cache preference handling; source-local temp cleanup through symlinked directories; and OpenCacheDir path-replacement validation. This is a significant apparent reduction in regression protection for the custom-cache filesystem/security work. No rationale in the visible diff explains why those tests were deleted.
- **Tests/validation:** Adds TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery. The test repeats cleanup attempts beyond the retry limit and ensures the journal remains while a staging file exists, then proves cleanup succeeds after simulated recovery. Exact-SHA check-runs returned zero.
- **Follow-up:** Restore or deliberately relocate the 35 deleted tests, with all test functions accounted for; do not treat this as routine test-file compaction. #444 fixes retry accounting for mount-recovery deferrals, but it does not address the removed cache/path regression suite.

## Commit #444 — do not spend cleanup retries while mount-write recovery still needs the old staging root

- **SHA:** [e35dc556def5f8dc0de6b420c7732f4493c071ff](https://github.com/silicon-valley-mafia/TDrive/commit/e35dc556def5f8dc0de6b420c7732f4493c071ff)
- **Message/date:** fix: preserve pending mount recovery cleanup roots [skip ci] — Deepesh J, 2026-12-08 21:54:30 UTC.
- **Files:** backend/datadir/cache_cleanup.go; 8 additions.
- **Code changes:** In cleanupPendingCacheLocations, when preserveMountStaging is true and removePendingCacheTree returns errPendingMountStaging, the code now appends the original journal record to remaining and continues without incrementing Attempts. The error is reported as “defer previous cache cleanup … until mount-write recovery” instead of consuming one of the five failure attempts. Other cleanup errors retain their prior retry-count behavior.
- **Root cause/motivation:** A previous cleanup target containing durable mount-write staging is intentionally retained until the mount journal recovery consumes those files. Counting each startup as a failed cleanup could exhaust the five-attempt cap and discard the record even though the application was correctly waiting for a prerequisite.
- **Status:** **Production cleanup-journal retry semantics correction.**
- **Classification:** Cache cleanup state machine; mount recovery ordering; retry accounting.
- **Pros/cons:** Distinguishes an expected recovery dependency from a failed filesystem cleanup and preserves the journal indefinitely while pending staged data exists. Other errors remain bounded by the retry cap. The #443 regression test exercises repeated deferral, but #443 also deleted 35 pre-existing datadir tests; this commit does not restore that coverage.
- **Tests/validation:** No new test in this commit; relies on TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery from #443. Exact-SHA check-runs returned zero.
- **Follow-up:** Keep journal retention and staging-root availability covered across startup and logout cleanup modes; restore the removed datadir regression tests independently.

## Commit #445 — keep cache reset available after a runtime volume failure and repair corrupted translation strings

- **SHA:** [f845e81bc37a04dbeddae46918d1f77336a6871d](https://github.com/silicon-valley-mafia/TDrive/commit/f845e81bc37a04dbeddae46918d1f77336a6871d)
- **Message/date:** fix: expose cache reset for unavailable runtime volume — Deepesh J, 2026-12-08 21:56:57 UTC.
- **Files:** desktop catalogs fa/he/ja/ko/pl/uk; frontend/src/ui/settings/SettingsWindow.svelte; settings-window.dom.test.ts; 29 additions and 12 deletions.
- **Code changes:** Extends the Settings row condition from cacheLocation.base or cacheLocationIssue to also include cacheLocationError. This makes “Use default location” visible not only for a startup issue but also when the selected cache volume becomes unavailable after the application has already started. Adds a DOM regression where the startup issue is empty but getCacheLocation rejects at runtime; the Storage view still shows Unavailable, reset remains visible and clicking it calls useDefaultCacheLocation and reaches restart-required state.
- **Localization changes:** Replaces 11 corrupted values containing U+FFFD replacement characters with their English source strings across six catalogs: fa (2), he (1), ja (2), ko (1), pl (2), uk (3). This removes mojibake and restores readable text, but leaves those 11 keys untranslated in their respective locales until proper translations are supplied.
- **Root cause/motivation:** The previous condition did not expose reset for a failure delivered through cacheLocationError after startup. Separately, a small set of translations had invalid replacement characters and were unusable.
- **Status:** **Settings runtime-recovery fix plus translation corruption cleanup.** Translation work is a fallback-to-English repair, not completed localization.
- **Classification:** Cache preference UX; runtime error recovery; locale catalog data quality.
- **Pros/cons:** Keeps users able to return to the OS default even when the selected volume fails later. Removing U+FFFD makes text readable but switches these strings to English for users of six locales; native translations should be restored.
- **Tests/validation:** Adds Test/DOM scenario “keeps cache reset available when the selected volume becomes unavailable after startup”. Exact-SHA check-runs returned zero.
- **Follow-up:** Restore translations for the 11 affected values; include both startup issue and runtime error cases in Settings validation.

## Commit #446 — owner mandates a 10-minute commit and CI cadence

- **SHA:** [4d9f6402367d74e0ba4f8bd07cb7936b4ba6dfc5](https://github.com/silicon-valley-mafia/TDrive/commit/4d9f6402367d74e0ba4f8bd07cb7936b4ba6dfc5)
- **Message/date:** review: owner rule on commit and CI cadence [skip ci] — silicon-valley-mafia, 2026-12-08 21:57:14 UTC.
- **Files:** .review/REVIEW.md; 9 additions.
- **Code changes:** Appends the owner rule: commit at least once every ten minutes while working; allow [skip ci] for note/log-only commits; at most one CI-triggering code commit per ten minutes; batch code changes instead of back-to-back code pushes; every code-changing commit must run CI and must not be hidden under [skip ci].
- **Root cause/motivation:** Rapid code pushes were creating repeated 11-job workflows, competing for scarce macOS runners and cancelling or superseding validation before useful platform jobs completed.
- **Status:** **Owner process rule recorded.**
- **Classification:** Repository workflow governance; CI resource/cadence control.
- **Pros/cons:** Provides a clear limit on code-triggered workflows and requires every code commit to have CI. The rule’s ten-minute commit heartbeat and ten-minute CI trigger limit are separate constraints: a docs/log commit can satisfy the heartbeat without triggering CI. Its intent is to reduce redundant macOS runner consumption.
- **Tests/validation:** Review-only [skip ci]; no product tests changed. Exact-SHA check-runs returned zero.
- **Follow-up:** Follow the owner's rule on subsequent commits; do not mark code validated merely because a workflow was queued.

## Commit #447 — duplicate owner cadence rule in the reviewer handover

- **SHA:** [79be4667c105a61d6162e66089678eb1a6c0d049](https://github.com/silicon-valley-mafia/TDrive/commit/79be4667c105a61d6162e66089678eb1a6c0d049)
- **Message/date:** review: owner rule on commit and CI cadence [skip ci] — silicon-valley-mafia, 2026-12-08 21:58:01 UTC.
- **Files:** .review/REVIEW.md; 9 additions.
- **Code changes:** Adds the same ten-minute heartbeat and at-most-one CI-triggering code commit per ten-minute window to a second place in REVIEW.md. It reiterates that every code commit must run CI and [skip ci] is reserved for .review/documentation-only work. This copy adds an operational clarification: each push queues the full 11-job workflow and a new push cancels the in-progress run, including Mac jobs that had waited a long time.
- **Root cause/motivation:** Make the owner rule visible alongside the active reviewer checklist and emphasize that rapid pushes destroy scarce platform validation.
- **Status:** **Reviewer policy duplication only.**
- **Classification:** CI governance; review handover; process reminder.
- **Pros/cons:** Repeats the rule in a location likely to be read during checks. However, the two adjacent policy notes conflict on cancellation semantics: #446 says the branch does not cancel older runs automatically, while #447 says a new push cancels an in-progress run. This inconsistency should be resolved against actual Actions concurrency configuration and behavior rather than relying on either text alone.
- **Tests/validation:** Review-only [skip ci]. Exact-SHA check-runs returned zero.
- **Follow-up:** Consolidate the duplicated rule into one canonical owner policy and clarify whether newer pushes cancel prior jobs or simply compete for runner slots.

## Commit #448 — preserve independent browser drops during native arbitration and read DataTransfer.items when files is empty

- **SHA:** [ae1dd3399e86efab55b7a51383de5ca22427207b](https://github.com/silicon-valley-mafia/TDrive/commit/ae1dd3399e86efab55b7a51383de5ca22427207b)
- **Message/date:** U3: preserve browser drops across native arbitration — Deepesh J, 2026-12-08 22:00:13 UTC.
- **Files:** frontend/src/modules/drop-overlay.dom.test.ts, drop-overlay.ts, drop-payload.test.ts, drop-payload.ts, native-file-drop-state.test.ts, native-file-drop-state.ts and transfers.dom.test.ts; 236 additions and 44 deletions.
- **Code changes:** Extends the drop payload classifier to read file-kind DataTransfer.items when DataTransfer.files is empty. filesFromList and filesFromItems each retain at most 21 File objects (20 accepted plus one sentinel for the over-limit warning); file items are read with getAsFile, with null/throwing/unavailable entries ignored so URL text formats can still be processed. Files list remains the first priority, then file-kind items, then URI/Mozilla/HTML/plain-text candidates.
- **Native/browser arbitration:** Replaces a single lastNativeFileDrop record with a bounded queue of up to 20 native drop notifications. Notifications expire after one second and match by coordinate tolerance 24 pixels; a matching record is removed independently, so close together/out-of-order callbacks do not overwrite one another. A failed coordinate match discards the oldest notification, maintaining the previous one-shot suppression behavior without letting a stale notice suppress an unrelated later browser drop. Drop overlay now holds one 250 ms fallback timeout per browser File drop in a Set, not a single timer that was cleared by the next drop; all pending timers are cleared on overlay teardown.
- **Destination capture:** Introduces captureBrowserFileImport, which captures drive ID, folder ID, virtual-view state and upload destination immediately when the browser drop arrives. The delayed fallback closure validates these values when it fires. If the user navigates/changes drive/view during the native-event grace period, the file is rejected with a warning instead of being redirected to the new folder. Browser byte drops enqueue directly to the existing serialized upload queue rather than using the single-selection picker guard, so two rapid drops are not rejected by the modal/selection lock.
- **Root cause/motivation:** #418 had a global timer, a single native notification record, no DataTransfer.items fallback, and captured the destination only after the delay. Multiple rapid browser drops could replace each other's timers or be lost, native callbacks arriving out of order could overwrite one another, and a delayed drop could end up in a newly selected folder.
- **Status:** **Browser File drop arbitration and concurrency corrections implemented with regression tests.**
- **Classification:** DOM drag/drop; DataTransfer interoperability; asynchronous event arbitration; destination fencing; multi-drop concurrency.
- **Pros/cons:** Handles WebViews that expose items but not files, bounds item retention, keeps multiple browser fallbacks alive, matches multiple native events independently and prevents folder retargeting. The native/browser arbitration remains heuristic: it still depends on a 250 ms grace period, one-second native record age and 24-pixel coordinate proximity, so manual browser/OS testing remains necessary. Dropping unmatched native records after failed coordinate matching avoids stale suppression but could fail to correlate if webview event coordinates diverge.
- **Tests/validation:** Adds DataTransfer.items-only and unavailable/throwing item cases; multiple native notifications matched out of order; two browser file drops with independent fallback timers; two captured drops queued sequentially; and delayed destination change rejected. Run 48171508574 is reported in #450 on this exact head: the Tests/frontend job failed at lint before Vitest/Go tests, because timer was declared with let then assigned once (prefer-const). Typecheck/Svelte diagnostics passed; other jobs were in progress/queued at the source snapshot. Exact-SHA check-runs returned zero.
- **Follow-up:** #449 documents the race fix and localized string; #450 records/fixes lint. Validate rapid multi-drop and native/browser arbitration on Windows WebView2, macOS WKWebView and Linux GTK3/WebKitGTK.

## Commit #449 — record browser-drop race corrections and the in-progress CI #319 snapshot

- **SHA:** [8a6778fdd223c68c9e9ba5e9481780756584a909](https://github.com/silicon-valley-mafia/TDrive/commit/8a6778fdd223c68c9e9ba5e9481780756584a909)
- **Message/date:** U3: log browser drop race fixes [skip ci] — Deepesh J, 2026-12-08 22:01:11 UTC.
- **Files:** .review/AGENT-LOG.md; 16 additions.
- **Code changes:** Appends the implementation/hunt summary for #448: DataTransfer.items fallback with max 21 File objects, up to 20 native file-drop correlation records, independent 250 ms browser fallback timers, exact drop-time destination capture and refusal to retarget a stale drop after folder/drive/view change. Adds the new warning string to the localization list. The record includes regression test inventory and a bug-hunt checklist for null/throwing items, more than 20 files, out-of-order native events, unmatched coordinates, rapid browser drops, overlay teardown and navigation before fallback.
- **CI state:** Records the final matrix for run 48168568254 on #440: Tests/frontend, browser contracts, generated bindings, race, static/vulnerability, Android, Linux and Windows passed; macOS, iOS and WebKit cancelled; Windows Store skipped/cancelled. It records corrected-head run 48171508574 for #448 as in progress: Tests/frontend, browser, generated bindings, race, static, Android, Linux and Windows in progress; macOS/iOS/WebKit queued at the poll. This is not a completed result for #448.
- **Root cause/motivation:** Preserve the browser File concurrency corrections, their test matrix and the actual workflow states without claiming unfinished jobs.
- **Status:** **Agent-log and CI handover only.**
- **Classification:** Browser drop concurrency; regression plan; CI status; localization follow-up.
- **Pros/cons:** Captures the intended multi-drop invariants and distinguishes the earlier #440 green core jobs from cancelled Mac/iOS/WebKit. The pending #448 workflow had no completed matrix at this commit.
- **Tests/validation:** Agent-log report for run 48168568254 on #440 and interim 48171508574 on #448; exact-SHA check-runs returned zero.
- **Follow-up:** #450 documents the lint failure in #448's run. Localize the new destination-changed warning and complete manual browser/platform tests.

## Commit #450 — record the frontend lint failure on browser-drop concurrency changes

- **SHA:** [e5afbb58d4403a4b5450e9da779444440a107ed5](https://github.com/silicon-valley-mafia/TDrive/commit/e5afbb58d4403a4b5450e9da779444440a107ed5)
- **Message/date:** U3: record frontend lint failure [skip ci] — Deepesh J, 2026-12-08 22:03:02 UTC.
- **Files:** .review/AGENT-LOG.md; 7 additions.
- **Code changes:** Records that run 48171508574, job 147850416061, failed in Tests and frontend build at npm run lint before Vitest and Go test/vet. TypeScript and Svelte diagnostics had passed with zero errors/warnings. The sole reported lint error is drop-overlay.ts line 72:13: timer is declared with let and assigned once, so ESLint prefer-const requires const timer = setTimeout(...), with browserFileDropTimers.add(timer) remaining afterward. The rest of that workflow was still active/queued: Browser contracts, generated bindings, race, static/vulnerability, Android, Linux and Windows in progress; macOS, iOS and WebKit queued.
- **Root cause/motivation:** The per-drop timer-set rewrite in #448 uses a variable only once; the let declaration is unnecessary and blocks the full test stage under the lint gate.
- **Status:** **CI failure report only.** No source correction in this commit.
- **Classification:** Frontend lint failure; CI stage ordering; review handover.
- **Pros/cons:** Pinpoints one mechanical lint correction and confirms no test assertion failure had yet been observed because lint stopped the stage. It is an incomplete run snapshot, not a final matrix.
- **Tests/validation:** Source agent-log evidence for run 48171508574 on #448; exact-SHA check-runs returned zero.
- **Follow-up:** Change timer to const in the next allowed code commit under the owner cadence rule, then rerun frontend lint/tests and review the remaining workflow matrix.

## Commit #451 — record stale native-drop marker finding

- **SHA:** [184359145b0994e471dd8cedc5a717f9fa382762](https://github.com/silicon-valley-mafia/TDrive/commit/184359145b0994e471dd8cedc5a717f9fa382762)
- **Message/date:** U3: record native drop marker finding [skip ci] — Deepesh J, 2026-12-08 22:06:21 UTC.
- **Files:** .review/AGENT-LOG.md; 9 additions.
- **Changes:** The agent log finds that activateFileDropEvents recorded a native drop marker before elementFromPoint had confirmed the drop was inside #file-list. A native drop over the sidebar could leave a marker and suppress a later browser File fallback at nearby coordinates. It proposes recording only after the import-surface hit test and adds a planned regression test. It also notes the prefer-const correction for #450's lint issue.
- **Motivation/status:** Bug-hunt preparation only; no product code changed. An unrelated native drop must not leave a suppression marker.
- **Classification/risks:** Native/browser drop arbitration; stale marker suppression. The finding is precise but not implemented here.
- **Tests/validation:** Proposes a test that sends a native drop to #sidebar and requires no consumable marker. Exact-SHA check-runs returned zero.
- **Follow-up:** #453 moves marker recording after the target test and adds a bounded delayed fallback timer set.

## Commit #452 — identify committed truncation of datadir tests and the agent log

- **SHA:** [a8eeacd2be0ea912a6c824b334f58a7ee042fb1b](https://github.com/silicon-valley-mafia/TDrive/commit/a8eeacd2be0ea912a6c824b334f58a7ee042fb1b)
- **Message/date:** review: truncated datadir test file note [skip ci] — silicon-valley-mafia, 2026-12-08 22:06:45 UTC.
- **Files:** .review/REVIEW.md; 10 additions.
- **Finding:** Reviewer identifies #443 (dc03ebe) as a blocking truncation. backend/datadir/datadir_test.go fell from 90,015 to 60,031 bytes and ends mid-statement at line 1683 (“base := fil”), with the literal marker “...[32751 more characters cut]” at line 1684. It also says .review/AGENT-LOG.md line 494-495 was truncated, with “...[29398 more characters cut]”.
- **Independent verification:** I read the historical #443 blob and confirmed the partial source statement and literal marker. Scanning the full #443 agent log also found its truncation marker. The previous parent-to-child diff shows 35 test functions removed from datadir_test.go (82 before, 48 after including the newly added recovery test). They were not moved to another file; backend/datadir has only datadir_test.go as its test file.
- **Removed coverage includes:** OpenCacheFile outside-path classification; CreateCacheTemp absolute-name, safe-cleanup and opened-root replacement tests; marker size/missing/mismatch and symlink validation; cache override semantics; unavailable-cache fail-closed cases; cache-temp cleanup/ownership and replacement races; malformed/oversized/symlinked/relative preference handling; source-local temp cleanup via symlinked directories; and OpenCacheDir replacement protection.
- **Root cause/status:** A truncated tool/read result appears to have been copied into tracked source and review documentation. This is a blocking parser/build defect and major regression-test loss; this commit reports it but does not repair either file.
- **Required action in reviewer note:** Restore complete files from a known-good revision, reapply only intended changes, remove all truncation markers, inspect diff stats, and do not hand-reconstruct missing tests. Preserve later legitimate tests when restoring.
- **CI evidence:** Reviewer cites run 48171067920 on #445: WebKit media contracts, Android, generated bindings and browser contracts passed; iOS and Darwin were queued. The truncated datadir source would fail Go tests/build/race/static when those stages execute. Exact-SHA check-runs returned zero for #452.
- **Follow-up:** Restore datadir_test.go and AGENT-LOG.md, account for all 35 removed tests, scan for “characters cut]”, and require Go/race/Linux/Windows CI.

## Commit #453 — bound delayed browser File fallbacks and register native markers only for accepted drops

- **SHA:** [00cd938a8c48cfde17d6e3461448a5870f14f3db](https://github.com/silicon-valley-mafia/TDrive/commit/00cd938a8c48cfde17d6e3461448a5870f14f3db)
- **Message/date:** U3: bound delayed browser drop fallbacks — Deepesh J, 2026-12-08 22:10:25 UTC.
- **Files:** drop-overlay.dom.test.ts, drop-overlay.ts, transfers.dom.test.ts and transfers.ts; 53 additions and 5 deletions.
- **Changes:** Fixes the prefer-const lint issue. Adds MAX_PENDING_BROWSER_FILE_DROP_TIMERS = 10; an eleventh pending browser File fallback is rejected with a warning instead of retaining another File reference and timer. Adds a DOM test for ten accepted drops and the overflow warning. Moves noteNativeFileDrop after elementFromPoint verifies the target is #file-list, preventing unrelated sidebar drops from leaving suppression markers; adds a corresponding test.
- **Motivation/status:** Production drop-arbitration and resource-bound correction with regression tests.
- **Risks:** Bounds pending browser fallback closures; native marker queue has its own count and TTL limits. Platform delivery remains a manual verification requirement.
- **Tests/validation:** Run 48173466630 tested this exact head. Agent log says frontend had 2,493 passes and one failure: the timer-cap test saw 11 captures because the CI DOM runtime lacked a global DragEvent and the fallback Event had no coordinates, causing the handler to take its immediate path. Typecheck/lint passed. Browser/race/bindings/static/Android/Linux passed, Windows was in progress, macOS/iOS/WebKit queued. Exact-SHA check-runs returned zero.
- **Follow-up:** #458 removes the dependency on instanceof DragEvent by using structural event type/coordinates and adds further plain-text feedback tests.

## Commit #454 — record bounded fallback correction and CI queue state

- **SHA:** [413d13ecc715e7991569bdeba59f077ff28805fa](https://github.com/silicon-valley-mafia/TDrive/commit/413d13ecc715e7991569bdeba59f077ff28805fa)
- **Message/date:** U3: record bounded drop fallback correction [skip ci] — Deepesh J, 2026-12-08 22:10:49 UTC.
- **Files:** .review/AGENT-LOG.md; 14 additions.
- **Changes:** Records #453's timer const, ten-pending-timer bound, overflow warning, native-marker target check and regression tests. Adds the overflow warning string to the localization backlog.
- **CI state:** Run 48173466630 was created on #453 and was queued at the time of the note; no pass was claimed.
- **Status/classification:** Agent-log handover only; CI and localization bookkeeping.
- **Follow-up:** Record the completed job matrix separately and preserve the timer-cap failure's tested-head attribution.

## Commit #455 — owner says to continue working while CI runs

- **SHA:** [8676b70a038d1fad61d45132674d1c184ee1ee17](https://github.com/silicon-valley-mafia/TDrive/commit/8676b70a038d1fad61d45132674d1c184ee1ee17)
- **Message/date:** review: owner rule, keep working while CI runs [skip ci] — silicon-valley-mafia, 2026-12-08 22:11:28 UTC.
- **Files:** .review/REVIEW.md; 8 additions.
- **Changes:** Owner instructs agents not to wait idle for CI. After a batched code push, continue with the next fix, tests, docs, review notes or source reading and commit progress at least every ten minutes. The next CI-triggering code push must still respect the ten-minute minimum interval; every code commit must run CI.
- **Status/classification:** Process directive only; no product code changed.
- **Pros/cons:** Reduces idle time while retaining the cadence limit. It requires progress commits and CI-triggering code commits to remain distinct.
- **Tests/validation:** Review-only [skip ci]; exact-SHA check-runs returned zero.
- **Follow-up:** Continue source review/test preparation while CI runs, but do not push code again before the next allowed window.

## Commit #456 — repeat the owner instruction and prioritize datadir restoration

- **SHA:** [b5302f1cd95f858c20ed502f82b56b53d860ce26](https://github.com/silicon-valley-mafia/TDrive/commit/b5302f1cd95f858c20ed502f82b56b53d860ce26)
- **Message/date:** review: owner rule, keep working while CI runs [skip ci] — silicon-valley-mafia, 2026-12-08 22:12:06 UTC.
- **Files:** .review/REVIEW.md; 8 additions.
- **Changes:** Repeats #455's instruction to continue during CI while maintaining the ten-minute heartbeat and minimum interval between CI-triggering pushes. Adds the explicit immediate priority to restore the truncated datadir_test.go before unrelated feature work.
- **Status/classification:** Owner/reviewer process directive; no product code changed.
- **Pros/cons:** Makes source restoration an explicit priority. The instruction does not itself restore the file.
- **Tests/validation:** Review-only [skip ci]; exact-SHA check-runs returned zero.
- **Follow-up:** Verify subsequent commits restore the complete file and remove the truncation marker; ensure the 35 removed tests return.

## Commit #457 — record the DOM event identity failure and additional plain-text drag requirements

- **SHA:** [760c4e7f034787bafb224ffe31c62da7bfe9b909](https://github.com/silicon-valley-mafia/TDrive/commit/760c4e7f034787bafb224ffe31c62da7bfe9b909)
- **Message/date:** U3: record timer test and plain-text feedback findings [skip ci] — Deepesh J, 2026-12-08 22:17:14 UTC.
- **Files:** .review/AGENT-LOG.md; 11 additions.
- **Changes:** Records run 48173466630: typecheck/lint passed, but timer-cap test saw 11 captures instead of ten; 2,493 tests passed. CI DOM had no global DragEvent, so fileDrag created plain Event objects without clientX/clientY. Production routing relied on instanceof DragEvent and bypassed the timer branch. Proposed fix is structural detection with event.type === drop and finite coordinates; the fallback test event should supply coordinates.
- **Additional finding:** isSupportedDrag rejected unsupported text/plain on dragover. A browser may therefore suppress the drop event and make the “Save the file first” warning unreachable for blob-only plain text. Accept text/plain on the non-editable file list and let the payload classifier decide supported vs unsupported; keep editable controls untouched.
- **Prepared test plan:** Plain HTTP(S) text URL trimming; 21-item sentinel for FileList and items; blob-only and ordinary text feedback; textarea paste unaffected; native marker TTL and 20-record cap. These were not yet committed here.
- **Startup cleanup note:** The agent log states core.New invokes datadir.CleanupCacheTemps before engine construction and tdrive-url-import- is an owned-temp prefix; startup removes orphan URL-import scratch directories while preserving unrelated cache entries.
- **Status/classification:** Review/implementation preparation only; DOM cross-realm compatibility, unsupported drag feedback and resource bounds.
- **Tests/validation:** Run 48173466630 on #453 reported 2,493 pass/1 fail; browser/race/bindings/static/Android/Linux passed; Windows in progress and Mac/iOS/WebKit queued. Exact-SHA check-runs returned zero.
- **Follow-up:** #458 implements structural event detection and plain-text feedback; test queue TTL/cap and mixed DataTransfer items.

## Commit #458 — harden browser drop feedback, structural event routing and native notification matching

- **SHA:** [18570db9a81e9367ca346ab480985847b473d495](https://github.com/silicon-valley-mafia/TDrive/commit/18570db9a81e9367ca346ab480985847b473d495)
- **Message/date:** U3: harden browser drop feedback and native matching — Deepesh J, 2026-12-08 22:20:50 UTC.
- **Files:** drop-overlay.dom.test.ts, drop-overlay.ts, drop-payload.test.ts, native-file-drop-state.test.ts and native-file-drop-state.ts; 92 additions and 11 deletions.
- **Changes:** Accepts any text/plain drag on the non-editable file-list during dragover, allowing eventual drop delivery even if the content is unsupported; the classifier then chooses import versus warning. Editable controls remain excluded. The handler no longer relies on instanceof DragEvent; it uses event.type === drop plus finite structural clientX/clientY. The test helper supplies coordinates to fallback plain Event objects.
- **Payload bounds:** Adds tests for plain-text HTTP(S) extraction and at most 21 retained FileList/items entries (20 plus sentinel).
- **Native matching:** On coordinate mismatch, consumeNativeFileDropMatch now leaves unmatched native notifications in the queue instead of discarding the oldest. They expire through existing TTL, avoiding an early browser fallback consuming a later drop's native marker.
- **Root cause/status:** Fixes #453's test environment event-identity mismatch and #457's unsupported text/plain dragover issue, plus the native marker ordering race. Production and test changes.
- **Risks:** Queue remains capped at 20 and expires after one second; real Wails platform delivery remains to be tested manually.
- **Tests/validation:** Run 48175388970 on #458 failed Tests/frontend typecheck before lint/Vitest because drop-payload.test.ts line 57 missed a closing parenthesis. Generated bindings passed; race/browser/Android/static/Linux/Windows were in progress; macOS/iOS/WebKit queued. Exact-SHA check-runs returned zero.
- **Follow-up:** #459/#460 record the missing parenthesis and prepared 21-entry loop-index/TTL tests. Require a successful frontend run after correction.

## Commit #459 — record browser-drop CI #321 typecheck failure and remaining test plan

- **SHA:** [d937d233cc6f53d05787f7b61cf415d60c53b600](https://github.com/silicon-valley-mafia/TDrive/commit/d937d233cc6f53d05787f7b61cf415d60c53b600)
- **Message/date:** U3: log drop event and correlation hardening [skip ci] — Deepesh J, 2026-12-08 22:21:28 UTC.
- **Files:** .review/AGENT-LOG.md; 15 additions.
- **Changes:** Records run 48175388970 and the exact compiler error: drop-payload.test.ts line 57, TS1005 “)” expected. The plain-text HTTP URL test closed transfer/readDropPayload but omitted the final expect parenthesis, stopping frontend typecheck before lint/Vitest. Generated bindings passed; race/browser/Android/static/Linux/Windows were in progress; macOS/iOS/WebKit queued.
- **Prepared corrections:** Add the missing parenthesis; bound the loop index for FileList/items to the 21-entry sentinel even when early items are strings; add a test with 21 string-kind items before a File; test native marker TTL and 20-record cap. The log says these were not yet on the branch.
- **Status/classification:** CI/test syntax diagnosis and preparation only; TypeScript compile failure and DataTransfer resource bound.
- **Pros/cons:** Exact cause, no false claim of tests running. Fix and added bounds still require a code commit and CI.
- **Tests/validation:** Agent log for run 48175388970 on #458; exact-SHA check-runs returned zero.
- **Follow-up:** Commit the syntax/loop-bound/test correction with CI and complete native queue TTL/cap tests.

## Commit #460 — record classifier test syntax failure and pending correction

- **SHA:** [b0be39abf513f229d294f628b584fc86dc8960e4](https://github.com/silicon-valley-mafia/TDrive/commit/b0be39abf513f229d294f628b584fc86dc8960e4)
- **Message/date:** U3: log classifier test syntax failure [skip ci] — Deepesh J, 2026-12-08 22:23:51 UTC.
- **Files:** .review/AGENT-LOG.md; 10 additions.
- **Changes:** Reiterates that run 48175388970 failed Tests/frontend at typecheck before lint or Vitest because the new plain-text URL assertion omitted a closing parenthesis. Notes that the correction is prepared but not committed. Also records planned 21-entry loop-index bounds for FileList/items and native correlation TTL/20-entry cap tests.
- **CI snapshot:** Generated bindings passed; Tests/frontend failed typecheck; race, browser, Android, static/vulnerability, Linux and Windows were in progress; macOS, iOS and WebKit queued. No later outcome is claimed.
- **Status/classification:** Agent-log only; pending test correction and resource-bound follow-up.
- **Pros/cons:** Clearly states no frontend assertion tests ran in that job. Prepared fixes are not present in this commit; code head remains #458.
- **Tests/validation:** Agent-log report for run 48175388970 on #458; exact-SHA check-runs returned zero.
- **Follow-up:** Inspect subsequent commits for the syntax correction, explicit loop-index cap and native queue TTL/size tests, then require a completed frontend/race/platform matrix.

## Commit #461 — restore the truncated datadir regression suite and preserve recovered review-log records

- **SHA:** [bc5c5037d00c26a4f712ddf07a49a3bc643ba416](https://github.com/silicon-valley-mafia/TDrive/commit/bc5c5037d00c26a4f712ddf07a49a3bc643)
- **Message/date:** test: restore cache recovery regression coverage — Deepesh J, 2026-12-08 22:27:44 UTC.
- **Files:** backend/datadir/datadir_test.go; new .review/AGENT-LOG-RECOVERED.md; 1,290 additions and 610 deletions.
- **Changes:** Restores backend/datadir/datadir_test.go from a complete snapshot and re-applies the intended cache-recovery test coverage. Independent inspection shows the file is back to 90,015 bytes/2,596 lines with 82 Test functions and no “characters cut]” marker, versus #443's 60,031 bytes/1,684 lines with 48 tests and a literal truncation marker. This restores the 35 removed test functions and retains the mount-staging cleanup/recovery regression.
- **Recovered log:** Adds .review/AGENT-LOG-RECOVERED.md to preserve post-checkpoint records lost from truncated .review/AGENT-LOG.md. It contains upload memory admission, ImageIO preview fixes, Linux GVFS path regression/fix, CI 318 and owner cadence material. The recovered content is in a companion file rather than merged into the main log.
- **Root cause/motivation:** #443 accidentally committed partial tool-output text into tracked source and review-log content. #452 required restoration from a known-good file and reapplication of the intended recovery test, not manual reconstruction.
- **Status:** **Datadir test source restored; recovered log material preserved separately.**
- **Classification:** Source corruption recovery; test coverage restoration; review-log recovery.
- **Pros/cons:** Restores all 35 deleted datadir tests and removes the source truncation marker. The main AGENT-LOG remains split: reviewers must read AGENT-LOG-RECOVERED.md as well. The large restoration should be compared with the intended #442 state to ensure no legitimate later test additions were lost.
- **Tests/validation:** Reviewer log reports run 48176650493 on exact head bc5c5037: **all 11 jobs passed**, including iOS, Wails macOS/arm64 and WebKit media contracts, plus Tests/frontend, race, static, bindings, browser, Linux, Windows and Android. This is source reviewer evidence; exact-SHA check-runs returned zero in this audit.
- **Follow-up:** Keep the recovered log companion indexed; retain all 82 tests and ensure later file reads do not write partial response text into repository files.

## Commit #462 — reviewer notes unresolved drop-payload test syntax failure

- **SHA:** [7ac95500d632e87c475ff4947fc1fda1d9d3e896](https://github.com/silicon-valley-mafia/TDrive/commit/7ac95500d632e87c475ff4947fc1fda1d9d3e896)
- **Message/date:** review: drop-payload test syntax note [skip ci] — silicon-valley-mafia, 2026-12-09 01:03:34 UTC.
- **Files:** .review/REVIEW.md; 7 additions.
- **Changes:** Reviewer reiterates that run 48175388970 on #458 failed Tests/frontend typecheck at drop-payload.test.ts line 57: the new plain-text URL test closed transfer/readDropPayload but omitted the closing parenthesis for expect. Requests one-character correction.
- **Root cause/status:** A syntax error prevented typecheck, lint and Vitest from running on #458. Reviewer finding only; no code change here.
- **Classification:** Frontend typecheck blocker; reviewer follow-up.
- **Pros/cons:** Gives a precise source location and minimal fix. The finding belongs to the tested #458 head and does not itself validate a later correction.
- **Tests/validation:** Reviewer report for run 48175388970 on #458: race, static, bindings, browser contracts, Linux and Android green; frontend typecheck failed; remaining platform jobs were incomplete/queued in the note. Exact-SHA check-runs returned zero.
- **Follow-up:** #464 adds the missing parenthesis, explicit DataTransfer loop-index bounds and native marker expiry/cap tests.

## Commit #463 — reviewer reports all CI jobs green after datadir restoration

- **SHA:** [0cf88cfcc36d84b2d2116e6f374b30114a816e0b](https://github.com/silicon-valley-mafia/TDrive/commit/0cf88cfcc36d84b2d2116e6f374b30114a816e0b)
- **Message/date:** review: all CI jobs green on bc5c503 incl. macOS [skip ci] — silicon-valley-mafia, 2026-12-09 06:03:16 UTC.
- **Files:** .review/REVIEW.md; 6 additions.
- **Changes:** Records completed run 48176650493 on head bc5c5037 (#461), with all 11 jobs green. The reviewer highlights iOS, Wails macOS/arm64 (including the native ImageIO 50 MP preview path) and WebKit media contracts as green for the first time on this PR. Tests, race, static analysis, generated bindings, browser contracts, Linux, Windows and Android also passed. datadir_test.go was restored and had no truncation marker.
- **Root cause/motivation:** Close the previous platform verification gap and confirm the source restoration compiles/tests.
- **Status:** **Reviewer-reported full CI pass on exact #461 head.** It does not validate later #464–#470 changes.
- **Classification:** CI evidence; platform completion; source restoration verification.
- **Pros/cons:** Strong all-platform evidence, including previously failing Mac decode and cancelled WebKit/iOS jobs. Owner retains the merge decision; review status is not merge readiness.
- **Tests/validation:** Reviewer report for run 48176650493 on bc5c5037, all 11 jobs passed. Exact-SHA check-runs for this documentation commit returned zero.
- **Follow-up:** Treat #461 as a validated restoration checkpoint; later code changes need their own exact-head validation.

## Commit #464 — fix drop-payload test syntax and bound DataTransfer scans/native marker lifecycle

- **SHA:** [92f70603ee96b1debb9eb286558036ff18988370](https://github.com/silicon-valley-mafia/TDrive/commit/92f70603ee96b1debb9eb286558036ff18988370)
- **Message/date:** U3: bound transfer scans and native marker lifecycle — Deepesh J, 2026-12-09 06:13:06 UTC.
- **Files:** frontend/src/modules/drop-payload.test.ts, drop-payload.ts, native-file-drop-state.test.ts and native-file-drop-state.ts; 43 additions and 4 deletions.
- **Changes:** Fixes the missing closing parenthesis in the plain-text HTTP URL assertion. filesFromList and filesFromItems now bound the loop index itself to MAX_BROWSER_DROP_FILES as well as the number of extracted files, so a DataTransfer with arbitrarily many string items before a File cannot cause an unbounded scan. Adds a test with 21 string-kind items followed by a File and expects the bounded prefix to be scanned with URI-list fallback. Adds native marker expiry coverage after the one-second correlation window and a queue cap test proving the pending native marker queue retains only 20 entries.
- **Root cause/motivation:** #458 had a syntax error in its new classifier test and had only bounded successful File extraction count, not the number of DataTransfer entries inspected. String-only items could cause unbounded scanning. Native marker TTL/cap lacked direct tests.
- **Status:** **Frontend test syntax fix and bounded-scan/native-marker tests added.**
- **Classification:** TypeScript typecheck repair; input scan bound; native event lifecycle; regression tests.
- **Pros/cons:** Bounds work over DataTransfer entries, not only File objects extracted. The loop intentionally stops after 21 inspected items; later File objects beyond the scan window are ignored by design.
- **Tests/validation:** Adds the string-prefix bound test, native one-second expiry test and 20-entry marker queue test. Exact-SHA check-runs returned zero. Run 48242007818 later tested this head and found a new typecheck issue in drop-overlay.ts for clientX/clientY on a ClipboardEvent | DragEvent union.
- **Follow-up:** #466 documents the type issue; #469 narrows coordinates with explicit property guards.

## Commit #465 — record bounded payload/native marker repairs and initial CI state

- **SHA:** [d115b6d0ee931f71db980d37460bdf97d0e9de72](https://github.com/silicon-valley-mafia/TDrive/commit/d115b6d0ee931f71db980d37460bdf97d0e9de72)
- **Message/date:** U3: record bounded payload and native marker repairs [skip ci] — Deepesh J, 2026-12-09 06:14:11 UTC.
- **Files:** .review/AGENT-LOG.md; 12 additions.
- **Changes:** Records #464's syntax fix, 21-entry scan-index cap for FileList/items, a test for string-only entries before a later File, and native marker one-second expiry and 20-entry cap tests. The log says owner state was GO and U3 remained authorized.
- **CI snapshot:** Run 48242007818 on exact head 92f70603 was queued/in progress at the first poll. Linux had reached daemon/mount/folder-download tests, Windows had started native media contracts, and other jobs were setting up. No result was claimed at this point. A standalone strict TypeScript snippet tested the corrected narrowing/bounded scan concept but was not a full repository check.
- **Root cause/motivation:** Preserve implementation scope and exact workflow target after the fixes.
- **Status/classification:** Agent-log handover only; CI checkpoint and DataTransfer bounds.
- **Pros/cons:** Distinguishes a standalone compiler check from full project tests and avoids claiming queued jobs passed. It also clarifies a prior PR#3 run does not validate this PR.
- **Tests/validation:** Source-log snapshot for 48242007818 on #464; exact-SHA check-runs for #465 returned zero.
- **Follow-up:** Correct the event-coordinate union type issue found by the reviewer and await final #464 workflow results.
