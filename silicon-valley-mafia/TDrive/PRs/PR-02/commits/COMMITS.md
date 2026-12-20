{
 "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
 "ref": "(default branch)",
 "size": 42826,
 "sha256": "6618f562e803aca831fbf6ad5c3e1b5fed0b1c73cc242fc3a28d71fe2a5f2d43",
 "git_blob_sha": "eacb4497abd29e53732364bf0232c8d88d191349",
 "github_blob_sha": "eacb4497abd29e53732364bf0232c8d88d191349",
 "matches_github": true,
 "mime": "text/markdown",
 "is_text": true,
 "over_1mib": false,
 "slice": {
  "offset": 0,
  "length": 42826,
  "sha256": "6618f562e803aca831fbf6ad5c3e1b5fed0b1c73cc242fc3a28d71fe2a5f2d43"
 },
 "content_note": "slice is 42826 bytes, over max_inline_bytes 30000; read it in slices: run the read_calls in order (or resources/read on resource_links[0].uri)",
 "resource_links": [
  {
   "uri": "github://silicon-valley-mafia/public-shed-1/silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md?offset=0&length=42826",
   "name": "COMMITS.md",
   "mimeType": "text/markdown",
   "description": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md bytes 0-42825 of 42826",
   "size": 42826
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
    "length": 12826
   }
  }
 ],
 "read_calls_next_offset": null
}

---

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
