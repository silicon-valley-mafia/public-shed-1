{
 "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
 "ref": "(default branch)",
 "size": 38524,
 "sha256": "3c58b2a2a9816e77d39da98936a6d77f5adece53cacfb1f3b4ec4e6a41549f6f",
 "git_blob_sha": "5be3158b3fcdb4c4bea7c84eb9967ea5b6368066",
 "github_blob_sha": "5be3158b3fcdb4c4bea7c84eb9967ea5b6368066",
 "matches_github": true,
 "mime": "text/markdown",
 "is_text": true,
 "over_1mib": false,
 "slice": {
  "offset": 0,
  "length": 38524,
  "sha256": "3c58b2a2a9816e77d39da98936a6d77f5adece53cacfb1f3b4ec4e6a41549f6f"
 },
 "content_note": "slice is 38524 bytes, over max_inline_bytes 30000; read it in slices: run the read_calls in order (or resources/read on resource_links[0].uri)",
 "resource_links": [
  {
   "uri": "github://silicon-valley-mafia/public-shed-1/silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md?offset=0&length=38524",
   "name": "COMMITS.md",
   "mimeType": "text/markdown",
   "description": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md bytes 0-38523 of 38524",
   "size": 38524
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
    "length": 8524
   }
  }
 ],
 "read_calls_next_offset": null
}

---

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
