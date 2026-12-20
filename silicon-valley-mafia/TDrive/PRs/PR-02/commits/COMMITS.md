{
 "path": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md",
 "ref": "(default branch)",
 "size": 40436,
 "sha256": "a109a0b2db1188c15ad9fce528511ddd0feec6d7bb24f912bf22612090cb46ed",
 "git_blob_sha": "6b0c71a4694853489bc0113e9a75ebf9b9c2afe5",
 "github_blob_sha": "6b0c71a4694853489bc0113e9a75ebf9b9c2afe5",
 "matches_github": true,
 "mime": "text/markdown",
 "is_text": true,
 "over_1mib": false,
 "slice": {
  "offset": 0,
  "length": 40436,
  "sha256": "a109a0b2db1188c15ad9fce528511ddd0feec6d7bb24f912bf22612090cb46ed"
 },
 "content_note": "slice is 40436 bytes, over max_inline_bytes 30000; read it in slices: run the read_calls in order (or resources/read on resource_links[0].uri)",
 "resource_links": [
  {
   "uri": "github://silicon-valley-mafia/public-shed-1/silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md?offset=0&length=40436",
   "name": "COMMITS.md",
   "mimeType": "text/markdown",
   "description": "silicon-valley-mafia/TDrive/PRs/PR-02/commits/COMMITS.md bytes 0-40435 of 40436",
   "size": 40436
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
    "length": 10436
   }
  }
 ],
 "read_calls_next_offset": null
}

---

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
