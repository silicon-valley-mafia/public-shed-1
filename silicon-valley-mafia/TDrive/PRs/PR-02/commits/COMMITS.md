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
