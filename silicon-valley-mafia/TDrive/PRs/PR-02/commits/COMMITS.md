{
 "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
 "ref": "(default branch)",
 "size": 43278,
 "sha256": "19ef459fa97afdb4c95a4f131520a099680938ab8c3f667b6b9ea1f01d3745a7",
 "git_blob_sha": "d05541cd1b161f80e50eaa2ee4f1a7dcd41ca8b4",
 "github_blob_sha": "d05541cd1b161f80e50eaa2ee4f1a7dcd41ca8b4",
 "matches_github": true,
 "mime": "text/markdown",
 "is_text": true,
 "over_1mib": false,
 "slice": {
  "offset": 0,
  "length": 43278,
  "sha256": "19ef459fa97afdb4c95a4f131520a099680938ab8c3f667b6b9ea1f01d3745a7"
 },
 "content_note": "slice is 43278 bytes, over max_inline_bytes 30000; read it in slices: run the read_calls in order (or resources/read on resource_links[0].uri)",
 "resource_links": [
  {
   "uri": "github://silicon-valley-mafia/public-shed-1/silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md?offset=0&length=43278",
   "name": "COMMITS.md",
   "mimeType": "text/markdown",
   "description": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md bytes 0-43277 of 43278",
   "size": 43278
  }
 ],
 "read_calls": [
  {
   "tool": "read_file_any_size",
   "arguments": {
    "owner": "silicon-valley-mafia",
    "repo": "public-shed-1",
    "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
    "offset": 0,
    "length": 30000
   }
  },
  {
   "tool": "read_file_any_size",
   "arguments": {
    "owner": "silicon-valley-mafia",
    "repo": "public-shed-1",
    "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
    "offset": 30000,
    "length": 13278
   }
  }
 ],
 "read_calls_next_offset": null
}

---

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
