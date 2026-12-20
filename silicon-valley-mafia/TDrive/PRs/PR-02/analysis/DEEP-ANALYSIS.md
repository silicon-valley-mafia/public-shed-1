# PR #2 — Deep analysis & summary

**Source PR:** [Choose a custom cache location from the profile menu](https://github.com/silicon-valley-mafia/TDrive/pull/2)  
**Source branch:** feature/configurable-cache-location → master  
**Base SHA:**  d1f8b257f2aecebbbc2da542b2f4d17df86d3c24  
**Head SHA:** 192927422396f664a18aa0919a0d433321d1c8d7  
**PR state at audit:** Open, not merged  
**Compare inventory:** 522 commits; 223 changed files; PR metadata reports +31,719 / −878  
**Audit checkpoint:** 268 of 522 commits diff-reviewed and documented. This is a partial audit, not a final PR assessment.

## Executive summary

PR #2 develops a configurable desktop cache-storage system for TDrive. Its product goal is to let users choose where disposable application data is stored instead of forcing all such data onto the operating-system cache volume. The initial implementation adds cache-location selection through the desktop UI, persists the selected path and a volume identity marker, routes cache-backed services to that location, and makes cache operations reject a missing, replaced, or invalid selected volume.

The important design distinction is between **persistent application data** and **disposable cache data**. The PR explicitly keeps the SQLite projection, account/session state, encryption metadata, mount journals, and durable recovery records in the persistent data directory. Cache content can be placed elsewhere and regenerated or evicted. The source PR description also specifies exclusions: download staging remains beside the destination to preserve atomic publication, session-only video-thumbnail workspaces remain under OS temporary storage, and mount-directory snapshots remain bounded in-memory caches.

The feature grows well beyond a simple folder picker. The PR description describes a Storage settings area with cache usage by category, cache limits and age-based eviction, storage diagnostics, a large-temporary-files directory, portable mode, cache CLI commands, and safety guards for active uploads, updates, and running application processes. These are author-described PR requirements and claims; they must be individually confirmed against later commit diffs before the overall feature can be marked complete. The 522-commit history is highly iterative and contains many focused security, correctness, test, documentation, and CI follow-ups.

## Architecture and data flow

### 1. Selection and preference persistence

The initial implementation adds internal/app/cache_location.go. The desktop app opens a native directory picker, validates the chosen directory, prevents overlap with TDrive's persistent data directory, tests writability, creates or validates a private marker file, and persists a JSON preference named cache-location.json in the persistent configuration area.

The selected cache directory is a base directory; TDrive uses a child named TDrive. The preference stores both the base path and marker token. Cache objects capture their directory during startup, so selecting a new path does not migrate cache contents in place: the new path becomes active after restart. Existing cache contents are left in the previous location and can be regenerated.

### 2. Removable-volume identity and fail-closed behavior

A path-exists check is insufficient for removable storage. When a mounted volume disappears, the mount-point directory can remain present on the underlying filesystem. Creating files there would silently redirect cache writes to a different disk.

The implementation therefore uses .tdrive-cache-volume in the selected base directory. A random identity token is recorded in the marker and in the persistent preference. On validation, TDrive checks that the base is a real directory, the marker is a regular file with the expected contents, and the cache child is a real directory rather than a symlink. A missing, changed, or replaced marker causes cache operations to stop rather than silently fall back to the OS cache or recreate an empty mount-point tree.

This is deliberately fail-closed. The benefit is avoiding accidental writes or destructive cleanup on the wrong filesystem. The cost is that cache-dependent behavior can be unavailable while the volume is disconnected; the user must restore or reselect the volume and restart where the active service objects hold startup paths.

### 3. Cache-backed services

The first commit wires the selected path into several services:

- **Thumbnail cache:** adds a validator-aware cache constructor and checks the selected cache directory around scans, reads, writes, eviction and cleanup. It also adds rejection tests for symlinked cache entries.
- **Updater:** adds a cache validator to updater options, validates the update directory before pruning and download operations, creates cache paths without following an already-present symlink, validates the partial download while streaming, and verifies that cached payload paths are regular files.
- **Upload/encryption scratch:** gives an explicit configured cache path precedence over source-local temporary staging. The reason is to make the selected cache location the owner of app-generated temporary files when one is configured.
- **Photo-backup staging:** stages desktop photo-backup resources under the selected cache and validates the selected volume during staging and cleanup.
- **Core startup:** if cleanup of app-owned cache temps fails because a user-selected cache is unavailable, startup logs a warning and continues; without a custom cache selection, the previous error behavior remains.

These integrations must be checked again against the final versions at PR head. The initial implementation uses a mixture of pathname checks and file handles; later commits explicitly harden marker reads, cleanup, directory handling, and operations against volume replacement races.

### 4. UI, bindings, localization and documentation

The initial commit adds an app-facing CacheLocation DTO and bindings for reading the active path and selecting a folder. It adds a profile-menu entry, UI API wrappers, localized labels in the workspace catalogs, and browser/DOM tests. It also adds an SVG feature preview, a cache-storage architecture document, a link from the architecture index, and CI artifact collection for cache-location screenshots.

The initial UI entry is presented through the profile menu. The final PR description refers to a Settings → Storage area. That may reflect evolution later in the 522-commit series; do not assume both descriptions refer to the same final UI arrangement without auditing the intervening commits.

## Product scope claimed by the PR description

The PR body describes the following final intended capabilities:

| Area | Stated behavior | Audit qualification |
|---|---|---|
| Storage UI | Show active path, choose custom folder, restore OS default, open folder, restart into new location | Confirm final UI implementation and bindings in later commits |
| Usage and cleanup | Category usage, free-space warnings, selective cleanup, age thresholds | Confirm accounting definitions and race protections in diffs |
| Thumbnail policy | Configurable size and LRU eviction; stale-thumbnail sweeps | Confirm live-cache/index consistency and limits |
| Live scratch protection | Track active scratch/workspaces so time-based cleanup cannot delete in-use upload data | PR body identifies this as a discovered and fixed bug; audit its introducing and regression-test commits |
| Updater safety | Refuse clearing when update is active/ready/installing | Confirm state gating and tests |
| CLI | tdrive cache path/usage/clear; clear refuses while the GUI/backend process lock is held | Confirm command routing, JSON output, daemon independence, process-lock semantics |
| Large temporary-files folder | Move owned upload/encryption/rendition/mount-write scratch to another disk | Confirm precedence, fallback, ownership and cleanup behavior |
| Portable mode | A TDrive-portable sibling directory selects portable data/cache folders if writable | Confirm both GUI and CLI behavior and read-only-media fallback |
| Sign-out | Full logout must complete with unavailable cache; cleanup is best-effort | Confirm separation of persistent deletion from cache cleanup |
| Security/dependencies | Go and golang.org/x/net upgrades addressing listed advisories | Verify dependency diff and CI/security scan at relevant commits |

The PR body claims Go vet and selected Go tests passed, browser tests passed, and a multi-platform CI run passed. PR comments separately report run 48895338455 on commit 4930f95 as fully green (12/12 jobs). These are repository-authored verification statements. They do not establish that tests were independently run during this documentation audit, and the run/commit relationship should be checked against the Actions API before treating it as independently verified. The PR description also records a CI run on the PR head; the exact workflow run details remain to be confirmed.

## Cross-commit patterns observed in the first eight commits

1. **Fail closed on selected-volume mismatch.** Initial path-based checks are followed by targeted hardening for marker size, cleanup, and file identity.
2. **Separate default/platform cache overrides from user-selected removable volumes.** SetCache and SetCustomCache have different semantics; only the latter carries a volume identity requirement.
3. **Use tests to encode hostile filesystem states.** The early tests simulate missing or changed markers, symlinks, replaced roots, and volume loss rather than testing only successful folder selection.
4. **Keep cache cleanup non-destructive under uncertainty.** The commits increasingly preserve files when the pathname may have switched to a different mount-point filesystem.
5. **Treat accessibility selectors as stable contracts.** Locale-sensitive accessible names are replaced in E2E helpers with stable IDs.
6. **Some commits are deliberately narrow repair commits.** The series includes a compile-scope fix and an import-order-only commit; they are documented individually rather than collapsed into their neighboring implementation changes.

## Trade-offs, risks and design implications

### Benefits

- Users can place disposable data on another disk, including removable storage, rather than unexpectedly filling the system drive.
- Persistent state remains separate from evictable data; changing cache location does not move durable account or recovery state.
- A marker distinguishes the selected filesystem from a leftover mount-point directory.
- The feature is integrated across thumbnails, updater payloads, upload/encryption scratch and photo-backup staging rather than only changing a UI preference.
- Cache access has explicit failure semantics when the selected volume is not available.
- Tests and architecture documentation are introduced alongside the feature.

### Costs and risks

- **Availability trade-off:** a missing selected volume can disable several cache-backed operations and automatic updates. The application may start, but some capabilities are intentionally unavailable until the volume returns.
- **Cleanup trade-off:** when volume identity cannot be established, cleanup must leave files untouched. This is safer than deleting an unrelated file but can leave stale scratch data on the original volume.
- **Restart requirement:** cache objects capture their path at startup, so a path change is not immediately applied across all services.
- **Filesystem race surface:** pathname checks can race with unmounts, symlink swaps, and replacement of a cache entry between validation and access. The first commit has path-based portions; the follow-up history must be read to determine which were replaced with descriptor-rooted operations.
- **Preference-file replacement:** the first implementation documents a Windows-specific remove-then-rename path for replacing the preference file, which is not atomic in the same way as Unix rename. Later commits should be checked for whether that implementation changed.
- **Operational complexity:** UI settings, CLI, GUI startup, daemon startup, portable mode, active scratch tracking, and cleanup all need the same source-of-truth semantics. Divergence between those entry points is a regression risk.

## Current status and unresolved audit questions

- **PR integration status:** Open and not merged at the time of metadata retrieval. Do not describe the feature as merged into master.
- **PR objective:** The initial cache-location feature is present in the first audited commit. The PR-level objective cannot yet be marked fully resolved until the remaining 514 commits have been examined.
- **Known early hardening gaps:** the first commit reads the marker with an unbounded os.ReadFile; a later commit adds a 1 KiB bound. Initial cleanup logic includes pathname-based deletion after validation; later commits introduce centralized cleanup and further rooted-path hardening.
- **Test execution:** This audit retrieved diffs and PR context only. No local Go, frontend, race, or platform test suite was executed here.
- **CI:** PR comments report a 12/12 successful run on 4930f95; this report is preserved as author-provided evidence pending direct Actions verification. Do not generalize it to every historical commit.
- **Remaining work at the initial eight-commit snapshot:** audit commits 9–522; check every diff, all final-state implementations, regression/fix pairs, CI evidence, PR review threads/comments, and the final head.

## Sources inspected

- [PR #2 metadata and description](https://github.com/silicon-valley-mafia/TDrive/pull/2)
- [PR #2 compare range](https://github.com/silicon-valley-mafia/TDrive/compare/master...192927422396f664a18aa0919a0d433321d1c8d7)
- Individual commit diffs linked in ../commits/COMMITS.md
- PR discussion comments, including CI statements on commits 8da5b0a and 4930f95


## Additional findings from commits 9–16

The first 16 commits show the fail-closed cleanup policy propagating from the initial datadir helper to every identified scratch-file owner. The WebDAV body buffer, upload and multipart paths, rendition preparation, and encryption all move to the shared RemoveCacheTemp helper. This broadens consistency but call sites generally discard cleanup errors, so safe refusal can leave temporary files behind.

The next hardening stage is descriptor-rooted filesystem access. Commit 011 changes the temp-file removal helper to open the parent directory and delete relative to it. Commit 012 applies the same pattern to startup orphan cleanup. Commits 013–014 move updater pruning into a pinned root and add explicit stop-on-validator-failure propagation. Commit 016 does the same for photo-backup staging: opens cache and staging roots, creates per-resource directories and files relative to the pinned root, and removes them with root-relative recursive removal.

The sequence demonstrates that checking a marker alone was not considered sufficient. The PR iteratively adds inode comparisons, opened directory roots, revalidation immediately before destructive operations, and tests for path replacement and marker changes. Remaining commits must be read to establish whether this approach is consistently applied and whether later edge cases/regressions were found.


## Additional findings from commits 17–24

The photo-backup sequence moves from root-pinned directory and file creation (commit 016) to verifying the completed staged file after copying (commit 017), with tests for absent-root idempotency and successful cleanup (commits 018–019). This separates three conditions: missing staging state should be harmless during cleanup; successfully staged files must be removed by the callback; and completed output must still match the open file descriptor before being handed onward.

The thumbnail cache then adopts opened-root operations for eviction, crash-temp deletion and whole-cache Clear (commit 020). Its tests simulate a renamed/recreated cache path during orphan removal, Clear and LRU eviction (commit 023). The documentation and import-only repair are separate commits and are not merged into the functional change record.

Updater partial downloads receive a similar treatment in commit 024: the main download path retains an opened cache root across the transfer and uses root-relative creation, stale-part removal, error cleanup and final rename. The follow-up audit must still examine the later updater commits for verification, installation and read paths, and confirm that all call sites use the rooted helper rather than the compatibility wrapper.


## Additional findings from commits 25–32

The updater applies opened-root handling to more than pruning and streaming writes. Commit 027 pins the parent before creating the updates child; commit 028 changes the test to require failure when the configured public path has changed. Commit 029 extends the same approach to creation of TDrive's cache child under the selected base, and commit 030 uses unpredictable root-relative temp names rather than resolving the cache directory again.

Commit 031 tightens a subtle permissions race: chmod is performed on an opened directory handle after checking its inode against the expected entry. This avoids chmodding an outside directory if a child path is replaced by a symlink between validation and the permission change.

Commit 032 codifies that CreateCacheTemp must still return a file handle whose Name() is absolute. The immediately preceding helper uses root.OpenFile with a basename; the visible commit does not change production code. This is a potential compatibility regression until the later implementation is checked or the test contract is shown to pass. The outcome is therefore recorded as unverified rather than assumed fixed.


## Additional findings from commits 33–40

Updater payload deletion now joins pruning and partial-download handling under opened cache roots. The shared deletion helper constrains names to a single basename, checks regular-file type and identity, validates the selected volume, and removes relative to the opened root. The follow-up datadir change similarly pins volume validation to an opened selected-base directory and restricts RemoveCacheTemp to files directly owned by the TDrive cache directory.

The thumbnail cache then receives a major rewrite. The opened-root model now covers root creation, shard creation, temp files, publish/rename, timestamps, chmod attempts, cleanup and path-component validation. Subsequent commits are important corrections rather than cosmetic follow-ups:
- A dropped unused local repairs the immediate build.
- A parent-replacement regression test exercises the public Put operation.
- Concurrent same-key writes no longer require the final path to be the current writer's exact inode; regular-file validation remains. This avoids rejecting a valid entry published by another writer, but weakens producer identity checks.
- Directory chmod returns to best-effort semantics for platform compatibility, so private modes are not guaranteed where chmod fails.
- Intermediate symlinked shard parents are explicitly rejected for timestamp and cleanup operations.

Commit 040 also removes thumbnail temp-file Sync. The diff shows this behavior change, but the commit message does not explain it. Since thumbnail data is disposable, the trade-off may be deliberate, but it is recorded as an unverified rationale and a reduction in explicit write durability.


## Additional findings from commits 41–48

The thumbnail changes now validate intermediate shard components before chmod, opening, timestamp updates and removal. The larger architectural addition is datadir.OpenCacheFile: it distinguishes external files from cache-owned files, opens cache-owned regular files relative to a pinned cache root, checks parent components and file identity, and revalidates the selected volume. This allows upload code to retain a descriptor even if the cache path is replaced later.

The upload integration exposes a second important invariant: a cache-owned source must not enter a resumable-upload path that reopens by absolute pathname. Commits 045–046 propagate an ownership flag and force cache-owned files through the descriptor-retaining streaming path, while external files keep normal resumable eligibility. Commit 047 tests the two symlink directions to prevent an escaping cache symlink from being classified as an ordinary external source.

Updater payload verification receives the same opened-root treatment in commit 048: name confinement, regular-file checks, descriptor/path identity, selected-volume validation around the read, and a final entry recheck. The remaining audit question is the time-of-check/time-of-use gap between final verification and the platform installer opening the payload by path; do not mark installer handoff fully protected until later commits or platform APIs establish that.


## Additional findings from commits 49–56

Path ownership classification has evolved through several refinements. Commit 049 canonicalizes the cache root so symlink aliases such as macOS /var and /private/var compare consistently. Commit 054 then changes evaluation order: first classify the requested source, and only canonicalize the cache root when an existing source path must be compared. This preserves ordinary external uploads even when TDrive's cache directory has not yet been created.

The temp cleanup API now distinguishes cache-owned from source-local fallback files. RemoveTempFile pins the parent directory and checks file identity for both; it requires selected-volume validation only when the path is actually cache-owned. RemoveCacheTemp remains the stricter cache-only direct-child function. The source-local upload paths are migrated to the owner-aware helper. The later error-return change makes failures visible at the helper boundary, though individual deferred call sites still need review for whether they consume the returned error.

The upload ownership rule is now explicit: a cache-owned file is opened beneath a pinned cache root and must not enter resumable upload if that path reopens the source by pathname. An external source can still use the ordinary path/resumable path. Symlink classification is asymmetric by design: external symlink into cache is cache-owned; in-cache symlink escaping cache must fail closed.

The CI workflow adds concurrency cancellation for stale PR runs, trading historical-run completeness for faster feedback on the newest head. Finally, thumbnail Get/Has behavior is corrected for temporary volume loss: open descriptors close on all post-open returns, and a transient validation failure no longer discards an otherwise-existing cache index entry.


## Additional findings from commits 57–64

Cache preference loading is now shared at the datadir layer and is invoked by both desktop startup and the standalone CLI daemon. The preference loader distinguishes absent preferences from invalid-present preferences: an absent file allows the platform default; a malformed, empty or unreadable existing preference installs an unusable override to avoid silent fallback. The cache root is checked against persistent application data, including symlink targets. A cache-child symlink into durable app data is explicitly rejected. The loader's preference read is still unbounded in commit 057 and is addressed later by commit 067.

The thumbnail cache's consistency model is becoming more complete:
- A failed Has/Get lookup may only invalidate the same in-memory list element that it observed; a newer concurrent Put replacement is preserved.
- If a Put published a file but then lost the volume before indexing/accounting, indexDirty schedules a full rebuild after active writers finish.
- Has pins the cache root before checking for a hit, and uses that same root for the entry and timestamp update.
- Eviction pins the root before deciding that an entry is missing. It only forgets a key when absence is confirmed on the selected filesystem, not when a volume/path check fails.

These are not just disk-operation safety changes; they protect LRU metadata and byte accounting across mount interruptions and concurrent writers. Cache availability can temporarily return false while retaining an entry for later recovery, and cache operations may report an error even when a file was already published. Callers must not interpret every failure as proof of non-publication.


## Additional findings from commits 65–72

Thumbnail eviction now checks the identity of the file generation represented by the LRU record. This closes a race where a concurrent Put had replaced the disk entry but had not yet updated the index: an eviction of the older record must not delete the new replacement. Entries without recorded identity fail safe and wait for index reconstruction.

The persisted cache preference is now more robust in two dimensions. Commit 066 replaces the earlier Windows remove-then-rename preference save with a platform-specific atomic replacement helper (MoveFileEx with REPLACE_EXISTING and WRITE_THROUGH on Windows). Commit 067 bounds the JSON preference to 4 KiB and pins the actual file across read using Lstat, descriptor Stat, SameFile, LimitReader and post-read Lstat. This resolves the unbounded read that existed when the shared loader was introduced in commit 057.

The updater installer flow closes the path-reopen race identified at commit 048. Commit 068 copies from a verified file descriptor under an opened cache root into a private temp beside the install target, hashes the copied bytes and then gives the installer that staged path. A cache-directory replacement after staging can no longer redirect the installer to a different payload at the old cache path. The installer temp introduces an additional disk-space/writability requirement next to the target.

The next two commits refine staging lifecycle: commit 069 distinguishes the verified input temp from the installer’s own staging work area and preserves it while stale entries are removed on Linux; commit 072 applies the same exception to macOS and Windows. The common cleanup routine removes stale entries under both staging prefixes but keeps the active verified payload. Commit 070 and 071 are test-import and formatting-only corrections.


## Additional findings from commits 73–80

The updater now makes a meaningful distinction between corrupt downloaded payloads and local install-target failures. A missing or replaced payload is treated as a checksum/integrity failure and can invalidate the bad cache item when the cache remains available; a verified payload is preserved when the local install filesystem cannot accept the verified staging copy. The test evolves from an invalid-target-at-check time to an actual target-loss-between-Check-and-Install scenario.

Source-local cleanup now accepts a symlinked parent directory when the path resolves to the same directory object pinned by OpenRoot. This does not weaken cache-owned cleanup: cache files still require the selected-volume identity and cache ownership checks.

The cache preference CI follow-ups distinguish the oversize error from other invalid-size cases and restore a small test helper that was removed too early while tests still referenced it.

Commit 080 significantly tightens thumbnail-cache accounting and admission control. Cleanup failures are no longer silently swallowed during index construction. Undeletable stale temp files are counted as overflow bytes/entries, and non-ENOENT traversal failures prevent the cache from committing a partial index. While the index is uninitialized or dirty, Put admission is blocked. This is an availability trade-off: a permission or filesystem read error can temporarily block writes, but the cache will not knowingly exceed its budget based on incomplete disk accounting.


## Additional findings from commits 81–88

The index-scan tests are made more representative and comprehensive: the unreadable directory fixture now uses a real cache shard, and the scanner explicitly distinguishes a missing cache root (empty cache) from a missing descendant shard (incomplete index). A descendant ENOENT now leaves the index dirty and blocks admission until a full scan is successful.

The live Put path now marks the index dirty whenever a newly created temp cannot be identified or safely removed. This connects failed write cleanup to the overflow accounting introduced in commit 080, so volume loss cannot leave an unaccounted temp while subsequent cache writes continue.

Commit 083 serializes thumbnail publication and eviction with one cache mutex. It holds the lock across final validation, rename, timestamp/mode work, and index/accounting mutation. This closes the race where an eviction could validate an older generation and unlink the pathname after a concurrent writer had replaced it. The trade-off is more mutex contention because filesystem and validator operations are performed in the critical section. Commit 084 removes the earlier test that encoded the old “refuse eviction while replacement is unindexed” behavior and keeps the new serialization test.

The main thumbnail read helper is then moved to the same opened-root model as mutation paths. It opens the shard entry relative to a pinned root, verifies regular-file and inode identity, and avoids reopening an absolute pathname after parent checks. The test synchronization point for stale-entry invalidation moves to match the new validator-call sequence, and the architecture page documents both rooted reads and complete-scan/index recovery.


## Additional findings from commits 89–96

The thumbnail cache now preserves index records through unsafe path failures: Has forgets an entry only when a pinned root confirms ENOENT. Symlinked parents, permission failures and non-regular replacements return a miss but retain the index so the original shard can be restored and rediscovered.

Read correctness is tightened in two stages. Commit 090 rejects short reads by requiring the byte count to equal the file size observed from the opened descriptor; transient read errors no longer evict the index. Commit 092 then binds both hit acceptance and LRU recency to the exact file identity recorded in the index. A same-path regular-file replacement is rejected, and an old descriptor cannot make a newer generation MRU.

Index construction gains a final volume validation after WalkDir and immediately before committing the in-memory index. This closes the small gap where the selected volume could disappear after the last walk callback but before the index became authoritative. The companion test initially injected the failure one validator call too late and is corrected in commit 094.

The remaining commits in this range adjust the AppImage smoke builder's network setup. Apt metadata update now retries transient errors but rejects partial package indexes. Buildx uses a per-run docker-container builder, allows the host network entitlement, and attaches the builder container to host networking for package installation. The final smoke image is still executed with network disabled. This improves build reliability but reduces network isolation for the temporary builder phase.


## Additional findings from commits 97–100

Photo-backup staging failure cleanup is moved onto the opened staging root, so a removable-volume path replacement does not redirect that cleanup to an underlying mount-point directory. The obsolete thumbnail recency helper is removed after the identity-aware helper superseded it.

The CI workflow briefly gains a native desktop test step for datadir and thumbnail packages, then commit 100 removes it while adding an absolute-path requirement to the persisted cache preference. The CI deletion is unexplained in that commit; commit 101 restores the native test step. The absolute-path rule is a correctness requirement because the GUI and standalone CLI daemon may run with different working directories.


## Additional findings from commits 101–112

The Windows-specific test sequence adds native coverage for metadata and opened-root identity assumptions. It follows the earlier change that requires absolute cache preference paths, and native datadir/thumbnail tests are restored after a one-commit removal.

A more consequential shift occurs in commits 104–108: an unavailable preference root becomes an explicit process state represented by ErrCacheUnavailable. CacheDir and volume validation fail while that state is active; thumbnails, upload staging, cache-source opening and temp cleanup are updated not to fall back to the OS-default cache. This distinction is important:
- An absent preference still means the user has not selected a custom cache, so platform defaults are valid.
- A present but inaccessible/untrusted preference means TDrive cannot safely determine the intended cache root, so silently selecting a different root is prohibited.
- Upload source-local staging is also disabled in the unavailable-cache case; it remains allowed only when no cache override was selected.

Commit 109 introduces a separate predicate for any explicit cache override versus a marker-validated custom removable volume. This keeps platform-managed cache roots (including app-private roots) distinct from user-selected removable drives. Commit 110 extends workspace lifecycle safety to video-thumbnail scratch: opened directory identity is retained, cleanup checks SameFile before removing, and missing workspaces are recreated for subsequent operations. Commit 111 expands native CI coverage to these workspace tests, and commit 112 documents Windows profile/cache/data path conventions.

The exact subjects and complete file inventories for commits 109–112 were not fully surfaced by the connector response at the time of writing and are flagged within their individual entries. Re-fetch this metadata before declaring PR #2's audit complete.


## Additional findings from commits 113–120

This batch extends the persistent-data boundary to the platform default cache. Before commit 115, the overlap guard was primarily attached to custom cache selection. The default resolver now rejects equal, nested, or overlapping cache and persistent roots, including roots configured through Windows APPDATA/LOCALAPPDATA or Linux XDG variables.

Commit 115's first symlink check had a missing-final-component limitation: EvalSymlinks on the full cache path could fail when the cache child did not exist, even though an existing parent redirected into the persistent data tree. Commit 116 adds resolveExistingPath to canonicalize the longest existing prefix and append the missing suffix before checking overlap. Commit 117 corrects the regression-test fixture so its symlink points to the actual TDrive data directory rather than only the environment root. Commit 120 then adapts that test for macOS's HOME/Library/Caches convention instead of relying on XDG_CACHE_HOME.

The application layers now honor the same error consistently. Commit 114 disables disk thumbnail caching when even the default cache root is unavailable, eliminating the shared system-temp fallback. Commit 119 prevents the updater constructor from selecting its own OS-cache fallback after datadir.CacheDir rejects the path. Commit 118 updates the auth test fixture and native CI command to use separate persistent/cache roots and include the auth package.

A test-quality correction appears in commit 113: the video-thumbnail workspace recreation test no longer requires a deleted inode to remain unreused by the filesystem. It still asserts a usable workspace at a new path, but it no longer treats inode-number non-reuse as a portable guarantee.

Overall, the storage invariant has strengthened: cache and persistent application data must be distinct even under default platform paths, environment overrides, and missing children below symlink/junction parents. When a safe cache cannot be resolved, thumbnail caching and automatic updates must disable their disk-backed behavior rather than independently inventing a fallback path.


## Additional findings from commits 121–128

This batch tightens platform ownership boundaries and Windows profile isolation.

First, the native Photos bridge path is now explicitly iOS-only. Desktop and Android no longer trust or delete a TDrivePhotoBackup directory simply because it appears beneath the process's default OS cache. The updated tests place a sentinel in that desktop cache directory and require full logout to preserve it.

Second, the cache overlap guard becomes filesystem-identity aware for Windows junctions. The earlier default-cache overlap logic was not enough to establish that differently spelled paths were distinct on Windows. Commit 125 introduces datadir.PathsOverlap, which checks lexical containment and compares existing ancestor directory identities with os.SameFile, then evaluates missing suffixes beneath shared identities. The photo-backup staging path validator reuses this same helper. Commits 123–124 provide the Windows junction regression cases, including both the default cache and selected custom-cache base/child paths.

Third, Windows default cache paths become profile-aware. The conventional APPDATA/LOCALAPPDATA Roaming/Local pair retains LOCALAPPDATA/TDrive. When APPDATA identifies a nonstandard persistent profile while LOCALAPPDATA is reused, the cache is placed in a stable TDrive-profile namespace under LOCALAPPDATA. A SHA-256-derived 128-bit path identifier is based on the normalized persistent data directory, not on a username or account secret. The old shared TDrive cache directory is not migrated or deleted by this change. Commit 127 then removes an ownership-classification fallback that would have bypassed that profile-aware mapping.

Finally, the updater and tests are brought under the central datadir path contract. The updater no longer has an independent temporary-directory fallback when the central resolver fails, and logout tests use datadir.CacheDir rather than reconstructing the old OS-cache path manually.


## Additional findings from commits 129–136

The PR adds a shared cache/staging observability layer. GUI and daemon startup now record which cache source was selected and the resolved configuration/cache/temp roots. Successful cache and staging writes emit component-level byte counts when TDRIVE_CACHE_TRACE is enabled; failures are always recorded. The first instrumentation version passed raw errors into the logger, but commit 130 replaces error strings with bounded error classes and error types because PathError can contain a full user pathname. This is an important privacy correction: telemetry should be useful for diagnosing write failures without recording filenames or payload content.

The storage classifier distinguishes TDrive's cache, source-local upload fallback, generic OS temp, and the updater's intentional install-target staging. The coverage grows across thumbnails, upload ciphertext/parts, WebDAV buffers, encryption temp files, rendition sources, photo-backup staging, updater partial downloads, archive import/extraction, Unix mpv sessions, video frames and poster generation.

The same sequence narrows stale video-thumbnail cleanup to the active data profile. Workspace names under os.TempDir include a hash of the normalized persistent-data path, lowercased on Windows. A profile's stale sweep now scans only its prefix; legacy unscoped workspaces are deliberately left for ordinary OS temp cleanup to avoid deleting another profile's session frames.

The updater install handoff is explicitly classified as install_target in commit 136. This reinforces the earlier architecture: the application copies and hashes payload bytes from a pinned updater-cache descriptor into a private temp beside the install target, rather than asking the installer to reopen the removable cache pathname. The diagnostic exception is explicit and tested, not an accidental classification as generic outside-cache data.

One operational caution follows from the implementation: startup root/environment diagnostics are emitted even when TDRIVE_CACHE_TRACE is off, whereas successful write events are opt-in and failures are always logged. These records are written to a private application log, but absolute paths and environment values should still be treated as sensitive local diagnostic information.


## Additional findings from commits 137–140

The cleanup API is extended from temp files to named cache-child directories. RemoveCacheDir accepts only a single direct child of the TDrive cache root, verifies root and child identity, checks the selected-volume marker, and performs recursive deletion through the pinned os.Root. Full logout now uses this helper for the thumbnail and photo-backup staging subdirectories rather than calling RemoveAll on freshly assembled absolute paths. A mount-path-swap test checks that an unrelated replacement tree is preserved.

The updater staging helper also receives two narrowly scoped corrections. A short declaration initially shadowed the named stagedInfo return value; the assignment is changed to update the intended value, and the function then returns the refreshed FileInfo obtained after the copy rather than the metadata snapshot taken when the temp file was empty. This matters because the returned metadata should describe the completed, verified install-target copy.

The write telemetry is completed for destination-local downloads. LogStagingWrite now distinguishes destination_local from source_local and TDrive cache. It classifies the final download file, encrypted download scratch, download parts and folder-download workspaces. Successful logging helpers short-circuit before Stat/path classification when tracing is disabled; failed writes are still logged using path-safe error classes. The test asserts the destination-local category and byte count while verifying that filenames and payload contents do not appear in the trace.


## Additional findings from commits 141–148

The upload boundary now has two deliberately different outcomes:
- ErrPathOutsideCache means the cache location is trusted and the requested file is genuinely outside it. The upload adapter may use its ordinary external-file open path.
- ErrCacheUnavailable means the persisted preference or required volume identity cannot be trusted. The upload adapter must not fall back to os.Open, because the candidate path may be a stale mount-point spelling for a cache-owned source.

Commits 142–143 enforce the unavailable/untrusted distinction before path classification. Commit 145 corrects the tests so a genuinely external path under a trusted configuration still returns ErrPathOutsideCache, while a path under an untrusted preference returns ErrCacheUnavailable. This is a fail-closed availability trade-off: ordinary external uploads are also blocked while the cache preference cannot be trusted, but the system avoids silently reopening a potentially unrelated file through a replaced cache path.

Windows junction support is then extended from overlap detection to cache ownership classification. relativePathByIdentity compares existing ancestor directory identities and their suffixes, allowing an external junction alias to a cache file to be recognized as cache-owned. canonicalExistingDirectory permits an existing cache root to remain usable when EvalSymlinks does not resolve its Windows junction spelling, while later opened-root identity and volume checks still enforce the boundary.

Commit 144 is an empty Git commit: GitHub reports zero file changes and the same tree SHA as its parent. It is preserved in the commit record for history completeness, but it contributes no test assertion or code change. Commit 148 adds the architecture explanation for the Windows junction path and the no-fallback behavior.

A remaining implementation-review point is canonicalExistingDirectory's fallback: it retains the absolute directory spelling whenever EvalSymlinks fails but os.Stat succeeds and identifies a directory. This is broader than checking for a junction-specific failure. The path is subsequently checked through opened-root identity and volume validation, but native Windows and failure-mode tests should continue to guard this compatibility branch.


## Additional findings from commits 149–156

The Windows junction work now covers a further path composition: an external file symlink whose resolved physical target is inside a selected cache reached through a junction. Commits 149–152 use identity-based containment on the resolved target and strengthen the Windows fixture so the cache root remains spelled through a junction parent while the file symlink points to the physical directory. These are test and implementation follow-ups to the earlier distinction between lexical containment and real filesystem identity.

The history then adds a reviewer-owned process layer in .review. The initial Round 1 review is explicitly a historical snapshot at source head c999a554 (152 commits). It marks F1–F9 and T1–T6 OPEN and records blocker concerns about default-location reset, user-visible recovery from unavailable cache, and the RAM-disk marker lifecycle. Major concerns include mount write staging location, old-cache/logout behavior, UI placement/copy, and the PR's scope. The review also records CI coverage/cancellation questions and a default-Windows-path change it considers out of scope at that point.

The first directive narrows work to F1, F2, an explicit F3 decision, a proposal-only treatment of F7, and test tasks T1/T3/T4. It defers F4/F5 code, F6/F8/F9 and other test tasks. Subsequent protocol commits establish a reviewer-owned GO/STOP/WAIT directive, require a fresh directive read before each push, disallow unassigned refactors/hardening/CI work, and limit agent-triggered workflows to one per four code commits. These are governance changes, not fixes for the product findings and not evidence that the assigned tests passed.

This distinction is important when interpreting later commits: a review finding marked OPEN at the Round 1 snapshot is not a statement about the final PR head, and an agent-log FIXED claim is not equivalent to reviewer VERIFIED status. Later review rounds and their evidence must be traced independently.


## Additional findings from commits 157–160: default-location reset and review corrections

The reviewer-assigned F1 work adds a UseDefaultCacheLocation backend method that removes cache-location.json, then lets the next startup resolve the platform's default cache root. The method treats an absent preference as a no-op and rejects a non-regular preference entry. The profile menu invokes the action and tells the user that restart is required. The new test checks file removal, reload behavior and idempotence.

The first implementation has three defects confirmed in the in-flight review: the reset button is outside the desktop-only condition and appears on mobile; generated Wails binding comments are attached to the wrong function; and the two new UI strings are missing from desktop localization catalogs. The directive is updated to fix F1a before starting F2. Commit 160 moves the button into the desktop block, extends the mobile DOM test, corrects the source/generated comments and adds translations to 24 desktop locale JSON files.

The F1a localization patch also contains unrelated changes to existing translations. Several diffs visibly contain replacement-character/garbled text in existing strings (including examples in Thai, Ukrainian, Urdu and Traditional Chinese). This is a new defect, not an acceptable side effect of adding the reset strings. The next reviewer checkpoint (commit 161) calls it out as F1b, and the following work order requires restoring the corrupted strings before moving on.

As of commit 160, the implementation has addressed the three F1a code-review findings in the source diff, but the reviewer has not yet recorded F1 VERIFIED. The separate localization regression also remains open until the F1b restoration is reviewed. The success toast's generic Restart needed wording remains deferred to F6 in the initial review.


## Additional findings from commits 169–184

The cache-location UI migration is implemented in a single large F6 commit, not the short placeholder SHAs that the agent log initially cited. The code adds a desktop-only Settings → Storage section with the active cache path, a default marker, Change, conditional Use default, and Open folder actions; changes apply after restart. ProfileMenu is restored to the merged master version and the old profile-menu screenshot is deleted. The Open folder bridge uses direct process arguments on Windows/macOS/Linux rather than a shell.

The first CI run on the F6 head is explicitly red: run 47999804635 passed Android and static/vulnerability analysis, but failed generated bindings, tests/frontend build, the Windows Wails build and targeted race detector. The reviewer found concrete causes. Cache paths were formatted with %q, which doubles Windows backslashes; the process launch used Release rather than Wait; and the executable path test incorrectly assumed exec.Command.Path would be the bare command string after LookPath. These are corrected in F6a. The generated binding comments were copied from CI's generator diff because the Wails generator was unavailable in the Git-only local session, and the reviewer accepted that provisionally pending the next CI run.

The owner then adopts a build-first, translations-last plan. Phase A handles functional changes (F6a/F2a/F3/F4/F5), Phase B performs one UTF-8-safe localization pass, and Phase C addresses the split proposal and tests. The directive specifically forbids adding translation catalog entries during Phase A and requires each new visible string to be recorded for Phase B.

F2a now has a pinned backend error-string contract and a more reliable UI dismissal test. The frontend parses the cache-folder path from the backend's formatted error to generate a readable sentence, while placing the full diagnostic behind a collapsed Details disclosure. The Go test pins the exact wording using filepath.Join; the DOM test awaits Svelte's asynchronous dismissal update. This still couples the frontend to the error string format, so a structured error response would be more robust in a future refactor.

The RAM-disk decision is deliberately fail-closed: a missing marker is not recreated merely because a directory is empty and writable. An unmounted removable volume can leave an empty, writable mount-point directory on the underlying disk; automatic marker recreation there would defeat the marker's purpose. A rebooted RAM disk must therefore be selected again, creating a new marker on the actual mounted filesystem. No marker-policy change is authorized by the recorded decision.

F4 changes mount-controller writer setup to use datadir.CacheDir rather than os.UserCacheDir, so mounted writes follow the same selected/default cache and overlap validation as other services. However, one constructor change does not prove every large or disk-heavy path uses that root; the reviewer explicitly asks for an inventory of remaining storage paths.

The review process also formalizes:
- one commit heartbeat every ten minutes while State is GO, with review-only log commits permitted when no code is ready;
- an early CI run only with a stated CI-reason and a duplicated reason in AGENT-LOG.md;
- append-only agent logging, with corrections appended instead of editing prior history;
- the four-code-commit CI budget, with review-only commits excluded.

The source agent log marks the two F2a test follow-ups as implemented but TEST BLOCKED because Go/Vitest could not be run in its GitHub API-only session. The first F6 CI run remains red at this checkpoint; F6a's generated-binding sync still awaits the next CI result.


## Additional findings from commits 193–208

The deferred-cleanup design moves through several corrections. First, cache-location changes now journal both the cache root used by the current process and a distinct persisted custom root before the preference is changed. Full logout also tries to clear current mount-staging and previous-cache journals, but only best-effort.

The first journal tests in commit 203 contain a malformed marker fixture: the helper writes the literal backslash+n sequence instead of the newline expected by production marker validation. Commit 208 corrects it, and adds coverage for the actual intended lifecycle.

The F4-1 correction is more than a path-string edit. datadir.CacheDir already returns the final TDrive cache directory, so the mount staging path must be CacheDir/mount-staging/<driveID>. But mount-write operations are durable in a SQLite journal with absolute StagedObject.Path values. Changing the write root would otherwise strand pending operations from an older version. The implementation therefore supplies known legacy roots to DiskStagingStore: new writes use only the selected cache, while reads/removals may use a validated, opened legacy root for persisted objects. Legacy files are included in aggregate staging quota accounting. This compatibility layer is important for upgrades where a cache preference is changed while a mount operation remains pending.

The F5 journal is redesigned in commit 207 as one bounded pending-cache-cleanup.json array. Each record stores the old base, marker, timestamp and attempt count. Startup cleanup excludes the active root, validates old custom volume identity, and deletes only the direct TDrive child. If previous mount-staging files remain, cleanup is deferred so durable SQLite recovery can still open them. Full logout uses a separate post-logout cleanup mode after the persistent mount-write journal is removed. Failed cleanup attempts are retained up to five times; after the fifth failure the record is abandoned and a log is emitted, so the old directory can remain permanently until manual cleanup.

Commit 208 fixes the first-journal creation bug (a missing journal must be treated as an empty list) and adds tests for active-root exclusion, marker mismatch/remount recovery, unavailable volumes, symlinked cache child, pending staging preservation, multi-record append and retry exhaustion. The tests were inspected but not executed in this audit.

CI run 259 is reported as overall cancelled, while several completed jobs passed, including generated bindings, frontend tests/build, targeted race, browser contracts, Android and Windows Wails. The Linux Wails job completed native cache/auth/media/daemon/mount/CLI/app checks before AppImage packaging was cancelled. macOS/iOS and Windows Store packaging did not complete. The source agent also disclosed additional cancelled/queued CI runs 260–263 caused by violating the four-code-commit budget; those are process evidence, not product test results.


## Additional findings from commits 209–216

The deferred-cleanup subsystem receives several important hardening changes after its initial implementation. The previous cache's TDrive child is now opened as an os.Root before scanning mount staging, and its identity is compared against the child seen under the pinned base. The default cache cleanup target also uses the profile-aware cacheDirectoryPath resolver rather than assuming os.UserCacheDir/TDrive. This matters on Windows where a nonstandard APPDATA profile can use a distinct TDrive-profile directory below LOCALAPPDATA.

Journal scheduling is now idempotent for the same base+marker pair: duplicate preference changes do not append multiple records or spend multiple retry attempts in one startup. Cleanup journal bases must be absolute, since the GUI and CLI daemon may have different working directories. Tests are added for the profile-aware default root, duplicate suppression and relative-path rejection.

CI run 263 failed on a Go compile error: undefined runtime in cache_cleanup.go; the same run separately reported an Android NDK android/log.h header failure. Run 264 then failed on a *os.File versus *os.Root type mismatch in the mount-staging scan, because it tested the pre-fix head. Commit 210 fixes the type. Run 265 then reported eight successful job groups (generated bindings, Windows Wails, Android, race, browser contracts, static/vulnerability analysis, frontend tests/build, Linux Wails) and cancelled macOS, iOS and WebKit jobs. Its overall result is described as failure/cancelled because those platform jobs did not finish. The source agent called Phase A done, but the next reviewer directive expressly rejects Phase A verification due to a cross-profile cleanup defect.

The most important remaining issue is the journal's target representation. It records only Base and marker, and its removal routine reconstructs the old cache child as Base/TDrive. However, profile-aware Windows defaults may use LOCALAPPDATA/TDrive-profile-<id>. When a nonstandard APPDATA profile is switched or removed, cleanup could therefore remove LOCALAPPDATA/TDrive (another profile's conventional cache) and leave the intended profile-specific directory. The reviewer makes F5-2a a blocker and requires persisting the exact cache-directory leaf, with a regression fixture containing both directories.

The review also adds two robustness requirements before the journal can be accepted:
- F5-2b: a malformed cleanup journal must be quarantined and not block all future cleanup records. Quarantine must be constrained (at most one .bad file) and safe against symlink/path replacement.
- F5-2c: ScheduleCacheCleanup's read-modify-write needs cross-process serialization because GUI and CLI daemon could otherwise overwrite each other's appended records. A process-local mutex alone would not prove safety across both processes.

The agent's Phase A completion entry is therefore historical and superseded. The reviewer directive says Phase A is not verified until the cross-profile target, malformed-journal handling, journal concurrency and required platform checks are resolved. The build-first/translations-last plan and hold on Phase B/C remain in force.


## Additional findings from commits 217–220

The reviewer explicitly rejects the first profile-aware cleanup model as a destructive cross-profile bug. Persisting only Base and reconstructing Base/TDrive is insufficient because Windows nonstandard profiles can resolve their cache directory to LOCALAPPDATA/TDrive-profile-<id>. The cleanup code would otherwise delete the conventional TDrive directory used by another profile. Commit 218 fixes the data model by storing both Base and the exact Directory leaf. Validation accepts only the conventional appDir name or a TDrive-profile- prefix followed by the exact 32-character lowercase hexadecimal identifier. Active-root comparison, mount-staging inspection and deletion all use the stored leaf. A Windows regression test creates both the profile-specific and conventional directories, removes the former and asserts the latter remains intact.

Commit 219 makes malformed cleanup journals recoverable. It classifies malformed JSON, invalid records, non-regular files and invalid metadata as an invalid journal, moves the journal to a timestamped .bad path and lets startup continue with an empty queue. It retains at most one older quarantine file. The implementation uses path-based operations in the persistent config directory, and an invalid journal is quarantined as a whole; valid records beside a corrupt record are preserved as bytes but not processed in that pass. These are important limits to keep visible in the review.

Commit 220 serializes scheduling, cleanup and journal rewrites with a package-level mutex, and adds an eight-writer goroutine test. This proves in-process lost-update protection. It is not a cross-process lock; the implementation relies on the documented application invariant that the GUI and CLI daemon cannot own the same data directory concurrently. The mutex is held while old cache roots are deleted, so Settings scheduling operations wait for a cleanup pass to finish.

The reviewer has not marked Phase A verified at this point. The exact-leaf fix, malformed-journal quarantine and journal synchronization are code changes that still require review and platform CI evidence. The process-level mutual-exclusion assumption must remain true for the journal mutex to be sufficient.


---

## Additional findings from commits 221–236

### Phase A closeout and review governance

Commits 221–228 close the F5 journal review sequence. The source agent log distinguishes implementation from reviewer acceptance: F5-2a stores the exact cache child leaf (important for nonstandard Windows APPDATA profiles), F5-2b quarantines malformed cleanup journals, and F5-2c serializes journal operations with a process-local mutex. The reviewer accepted those three items at commit 223 and triggered a full-head workflow.

The CI snapshot in commit 226 reports nine successful job groups on run 48035496248. iOS and WebKit media contracts were still queued and Windows Store sideload was skipped. Commit 228 nevertheless marks Phase A VERIFIED and issues GO for Phase B+C. This is a reviewer decision at that historical snapshot; it does not mean all 11 platform jobs passed, and it does not authorize merge or other PR-state actions. Commit 229 explicitly reserves merge, close, approval, ready-for-review and retarget operations to the owner.

Commits 221, 222, 224 and 225 are documentation/agent-log updates. Their exact subjects, file paths and dates were re-fetched while reconciling the commit ledger. Commit 231 is a verified empty commit: GitHub reports zero changed files and its tree SHA is identical to its parent. The locale-switch fix should be attributed to commit 232, not 231.

### Phase B localization and reactive state

Commit 230 adds cache-location copy to 24 non-English desktop locale catalogs and localizes the AppRoot startup notice and Storage settings controls. A desktop-copy regression test checks the folder placeholder with a Windows-style path containing Japanese characters, a long component and literal braces.

A state-design defect is exposed immediately: storing the translated string in component state freezes it in whichever locale was active when the notice/status was created. Commit 232 corrects this by storing the source message key and folder value, then deriving the visible string from the active locale in AppRoot and SettingsWindow. Its DOM test switches the locale to Hindi while the notice is present. Commit 233's agent log records Phase B localization as done and reports catalog/static checks; it says test execution remained pending CI, and visual RTL/device checks were still pending. The tests were not run by this documentation audit.

### Recovery of mount-write staging from a previous custom cache

Commit 234 first adds a regression test for a persisted mount-write stage under a previous custom cache volume. The test schedules cleanup of that old cache and requires the drive-specific staging root to remain discoverable by the writer's read/remove-only legacy-root list.

Commit 235 implements this discovery with datadir.PendingCacheStagingRoots(driveID). It reads pending cache-cleanup records, validates the target leaf, base directory and marker, skips the active cache, then checks the cache child, mount-staging directory and drive directory before returning the old staging path. writerLegacyStagingRoots combines those roots with the historical OS-cache staging location while all new writes continue under the active CacheDir.

Commit 235 contains a handle/API mistake: it calls Root.Open for nested directories but then uses root-only operations on the result. Commit 236 corrects the cache child, mount-staging and drive-child opens to OpenRoot. It also extends the test to reject a changed volume marker and accept the original marker after it is restored. This illustrates why the production fix and the follow-up handle correction must be read as one sequence; the initial implementation should not be treated as independently build-verified.

### Remaining questions and risk boundaries

- PendingCacheStagingRoots validates the previous volume through opened roots but returns path strings after those handles are closed. writer.go passes those strings into the mount adapter as LegacyStagingRoots. The downstream adapter's actual open/read/remove behavior must be inspected for path re-resolution, symlink swaps and time-of-check/time-of-use exposure before concluding the legacy recovery path is descriptor-pinned end to end.
- If pending-journal parsing or target validation returns an error, writerLegacyStagingRoots logs a warning and continues without those previous roots. That is fail-soft for writer construction, but it can leave a persisted stage unreachable through the compatibility roots. Later commits should be checked for explicit error propagation or a recovery-state signal.
- The previous-cache root resolver performs checks for base identity, marker identity and directory identity before returning a path. Those checks reduce exposure but do not by themselves prove the path will still name the same directories when the adapter later consumes it.
- Phase A's process-local mutex is still not a cross-process journal lock. Its safety depends on the application process-lock invariant recorded in the review. The five-attempt cleanup limit and path-based persistent-journal quarantine remain design constraints from the earlier F5 analysis.
- Phase B's locale-switch DOM test and catalog test are present in source history, but no test suite was independently executed during this documentation audit.

## PR #2 detailed-audit checkpoint — after commit 236

- Audited commit count: 236 / 522.
- Last audited source SHA: 7af36d85eda0eef270cf1e20e0bad41b7dfa3446.
- Next source commit: ed6dfb0ee5bb7097b922990f223531865378f0fb (test: reject staged cleanup paths inside app data).
- The source PR remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base remains d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits / 223 changed files.
- The commit ledger and tracker gap through 228 has been reconciled: commits 221–228 were re-fetched, and the earlier metadata flags for 221, 222, 224 and 225 are resolved.
- Phase A was reviewer-VERIFIED at commit 228 on the recorded evidence of nine successful job groups; iOS and WebKit were still queued and Windows Store sideload was skipped. Do not overstate the snapshot as 11/11 green.
- Phase B localization and the active-locale reactivity correction are documented through commit 233. Commit 231 is an empty no-op.
- Commits 234–236 add previous-custom-cache staging-root discovery, a marker-mismatch test and the OpenRoot correction. Continue examining how the mount adapter consumes the returned legacy path strings.
- No tests were run during this documentation audit. Regression tests added in source commits are not independently marked passing here.
- Commits 237–522 remain unaudited (286 commits).

---

## Additional findings from commits 237–244

### Previous-cache recovery must never overlap durable application data

Commit 237 adds a negative test for a pending cleanup target whose staging directory is under the persistent application-data tree. However, the commit also deletes 1,664 lines from backend/datadir/datadir_test.go and leaves an incomplete expression at EOF. This is not a harmless test refactor: it makes the Go test package fail to compile. The agent log later records run 270 failing at backend/datadir/datadir_test.go:855:15 with an unexpected EOF.

Commit 238 adds the corresponding production guard: before resolving a pending previous-cache staging path, compare the target cache directory with the persistent configuration directory and skip overlapping paths. Commit 239 adds active-cache exclusion and a zero-drive-ID rejection case, but the test file remains truncated at that point. Commit 241 restores the missing cache-location, trace, cleanup, Windows-profile and symlink tests; the review log records the restored file as 86,282 bytes. Commit 242 then re-adds the two staging-root tests beside the related cleanup tests rather than leaving duplicate copies at the end of the file.

This sequence is a clear process lesson: a narrowly intended test addition can be accompanied by a destructive generated/file-editing failure. The first test commit must be evaluated by its complete diff and CI outcome, not its title. Run 270 is a real compile failure, and the restoration commit is not proof of a green rerun.

### Phase R: memory inventory and design boundaries

Commit 240 adds the owner-directed Phase R requirement: inventory first (R0), calculator and persisted setting (R1), reservation manager and runtime soft limit (R2), then backend/frontend stress and validation tests (R3). It also requires this work before the whole-PR cache/logout/mount-staging bug-hunt sweep.

Commit 243 records a broad R0 inventory. The largest identified multiplication risks are:
- Photo upload snapshots can reach 30 MiB per qualifying upload; at eight concurrent uploads the snapshot term alone can reach about 240 MiB, before decode/encode and concurrent work.
- Direct image preview admission permits up to 256 MiB stored bytes and 32 megapixels; a 32 MP RGBA surface alone is roughly 128 MiB, with native decoder/WebView allocations potentially outside the Go heap.
- Video/audio random-access cache is 64 MiB per session, with 8 MiB read-ahead per session; no aggregate cap across simultaneous sessions was found.
- fMP4 remux builds complete segments in bytes.Buffer without an identified aggregate segment-byte cap.
- Directory snapshot caches are count-bounded (per-mount directory and entry counts) but not weighted by actual bytes.
- Several other consumers are bounded individually—64 KiB crypto chunks, 1 MiB Telegram download blocks with a global slot limit, 10 MiB previews, 4 MiB renditions, 30 MiB thumbnail inputs and 64 MiB Matroska blocks—but overlapping work and retained copies still require admission accounting.

The R0 proposal allocates 70% of the effective value to reservations and leaves 30% for Go/runtime metadata, fragmentation and uncharged work. It correctly distinguishes debug.SetMemoryLimit as a soft Go heap target from an OS process-RSS cap. WebView, mpv, native decoders, kernel cache and other processes cannot be assumed covered.

Two architecture questions remain open at this point:
1. The Wails GUI and tdrived daemon are separate processes with independent Go heaps and runtime limits. A single in-process budget cannot enforce a device-wide total; the log asks whether to add cross-process coordination or split the physical-RAM-derived allowance.
2. Native image decoding, WebView and mpv can allocate outside the Go heap. The proposal suggests reducing admission/pixel/segment limits and documenting the boundary, while asking whether OS-level RSS enforcement is in scope.

### Initial Phase R code: physical RAM detection and calculation only

Commit 244 introduces platform-specific physical RAM detection: sysctl hw.memsize on Darwin/iOS, unix.Sysinfo on Linux/Android, GlobalMemoryStatusEx on Windows and an explicit unsupported-platform error elsewhere. It adds a pure Calculate function that resolves Auto, Low, Balanced, High and Custom choices against detected RAM.

The implemented arithmetic matches the R0 design:
- Desktop Auto 10%, mobile Auto 5%.
- Desktop Max min(15%, 2,048 MiB); mobile Max min(8%, 512 MiB).
- Desktop presets 256/512/1,024 MiB; mobile presets 96/192/384 MiB.
- Custom floors are 128 MiB desktop and 64 MiB mobile; Custom is rejected over Max and unavailable when Max is below the floor.
- Unknown RAM falls back to 128 MiB desktop or 64 MiB mobile and reports that the physical-memory query was unavailable.

Unit tests are added for 8 GiB and 1 GiB calculations, preset clamping, exact custom floor/ceiling boundaries, invalid modes and unknown-RAM fallback. No tests or cross-platform builds were run by this documentation audit.

**Important scope limit:** commit 244 is only a pure calculator and platform detector. It does not persist the preference, apply debug.SetMemoryLimit, reserve/release memory, gate upload/download/preview/staging consumers, cap media cache residency, bound fMP4 segments, or coordinate GUI and daemon processes. The substantial R0 inventory is therefore a map of risks to address, not evidence that the application is protected against memory pressure yet.

### CI and repair chronology for this interval

- Run 268: nine successful groups, with iOS and WebKit cancelled/not run and Windows Store skipped.
- Run 269: failed after commit 235 because nested directory roots were opened as *os.File rather than *os.Root, and the Svelte derived expression attempted an invalid store subscription. Commit 236 addresses both source issues.
- Run 270: failed because commit 237 truncated backend/datadir/datadir_test.go. Commit 241 restored the file and commit 242 reintroduced the intended tests. The source log says no rerun had been triggered at the time of commit 243; do not call this repaired batch CI-green.
- All source tests discussed here were inspected as diffs only; no test command was executed by this audit.

## PR #2 detailed-audit checkpoint — after commit 244

- Audited commit count: 244 / 522.
- Last audited source SHA: dab4ae474a77238a95835505f5f7b81699d81cea.
- Next source commit: 66cada4ee44f31abf3b17271b22f5a2a0044eda1 (feat(memory): persist validated memory limit preferences).
- The source PR remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base remains d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits / 223 changed files.
- Commits 237–242 add the persistent-data overlap guard and staging-root tests, but also contain a test-file truncation regression and its restoration/repositioning sequence. Run 270 records the compile failure; no later green rerun is established by this batch.
- Phase R starts at commit 240. Commit 243 inventories high-memory consumers and records important unresolved boundaries: per-session caches, fMP4 segment assembly, byte-weighted snapshot memory, native decoder memory and separate GUI/daemon heaps.
- Commit 244 adds platform RAM detection and a deterministic Auto/preset/Custom calculator. It does not yet enforce a shared budget or Go runtime limit.
- No tests were run during this documentation audit. Commit-added tests and source-log checks must not be presented as independently passing.
- Commits 245–522 remain unaudited (278 commits).

---

## Additional findings from commits 245–252

### R1 preference persistence and Settings UI

Commit 245 creates the first persistent memory preference in the application data directory. It defaults to Auto and validates the requested profile against the RAM-derived calculator before persisting. Its initial implementation has several hardening gaps: no input-size cap, no opened-file identity check after Lstat, malformed trailing bytes can slip through the second-decode check, permissions are implicit rather than explicit, writers are unsynchronized, and os.Rename replacement has platform-specific concerns.

Commit 246 adds the frontend API wrapper and Storage controls. The UI displays the effective setting, platform maximum and physical RAM; validates Custom values as safe integers within the current minimum/maximum; disables Custom when the calculator reports it unavailable; and exposes the setting on mobile while leaving custom cache controls hidden there. A Settings DOM test is added. However, the Wails-generated app.ts binding still does not export GetMemoryLimit or SetMemoryLimit, so the frontend imports are unresolved at this point. Generated output must be obtained through the pinned generator/CI route rather than hand-edited.

### R1 audit and process-ownership ruling

Commit 248 documents seven blocking audit findings: missing generated bindings; no runtime application; no daemon startup path; the mobile Max assertion incorrectly expecting 655 MiB instead of the accepted 512 MiB; missing explicit private-mode and failed-replacement tests; incomplete low-RAM/unknown-RAM UI coverage; and inconsistent restart/application wording.

Commit 249 investigates the GUI/daemon split against actual code. Both GUI and daemon acquire the same per-user process lock and construct the same core Engine graph. The lock's role string does not create independent ownership namespaces; the second process gets ErrAlreadyRunning. The same transfer, media, preview and mount consumers therefore run under whichever process owns that single lock.

The reviewer initially proposed a 70/30 split in commit 247, then withdrew it at commit 250 after the lock evidence. Commit 251 makes the controlling rule explicit: the active lock owner receives 100% of the configured value; both startup paths must load/apply the preference; a Settings change applies immediately to the GUI owner, while the daemon uses it when it next starts. The UI must distinguish those two cases. The reviewer also requires the next code commit to trigger CI and requires generated bindings to be copied byte-for-byte from the CI diff in a separate commit.

### Commit 252: GUI runtime target applied, but integration still incomplete

Commit 252 substantially hardens the memory preference path:
- ReadPreference rejects non-regular, empty, oversized (>4 KiB), malformed, trailing-data and file-identity-changed inputs.
- The reader checks the opened descriptor against the Lstat result before consuming a bounded read.
- Invalid persisted settings fall back to Auto, but return an error for startup logging.
- Apply uses debug.SetMemoryLimit with guards for zero and byte-conversion overflow.
- GUI ServiceStartup applies the preference after acquiring the process lock; saving in Settings applies it immediately to that active process.
- Preference writes are serialized, explicitly chmodded 0600, bounded to 4 KiB, synced and closed before replacement through the cache-location replacement helper. Tests cover private mode and retaining the old file after an injected replacement failure.
- The mobile 512 MiB Max calculation is fixed and tested. Unknown physical RAM now disables Custom.
- Settings copy includes the required boundary statement: this is a TDrive-managed working-memory limit, not a cap on WebView, mpv or native decoders.

However, two integration defects remain in this exact commit:
1. backend/daemon/server.go adds the memorylimit package import but no use or startup call. The import is unused, which is a Go compile error, and the daemon process does not apply the saved setting. This contradicts the explicit reviewer requirement to apply it from both backend startup paths.
2. frontend/bindings/TDrive/internal/app/app.ts at this SHA still lacks GetMemoryLimit and SetMemoryLimit, and commit 252 does not change that generated file. The frontend wrapper remains unresolved until the generated-bindings handover is completed.

The setting is still only a Go runtime soft heap target. No manager reserves/reclaims memory before uploads, downloads, previews or staging allocations; there is no aggregate media range-cache LRU yet, no pixel reservation before image/thumbnail decoding, and no fMP4 segment cap in this commit. Those are R2 deliverables still to come. The 30% reserve/70% manager plan is a design boundary, not a verified runtime budget.

The app Settings status now says “Memory limit saved and applied to this process”, but the reviewer also required stating that the alternate daemon uses the saved preference on its next start. That second half is not present in the status copy at commit 252. The SetMemoryLimit Go comment still describes restart-only application even though the method now calls Apply immediately, so the comment is stale.

### Localization and CI qualification

Commit 252 inserts the new memory setting strings into the 24 non-English desktop catalogs, but the added values are English fallback copy. Do not report this as completed translation work.

Commit 252 is the first code commit without [skip ci], following the reviewer instruction. The commit-status endpoint at inspection returned pending with zero status entries; this documentation audit did not obtain a successful workflow result for that SHA. The tests added/modified across commits 245–252 were not executed by this audit.

## PR #2 detailed-audit checkpoint — after commit 252

- Audited commit count: 252 / 522.
- Last audited source SHA: 997219585a878863c33af8f9dbefffd3462b6d39.
- Next source commit: f834ffc21bb02224d8f8db054d39b2a36dfa0ca7 (fix: resolve memory limit bindings dynamically).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base remains d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits / 223 changed files.
- R1 now has preference persistence, Settings controls and GUI-side debug.SetMemoryLimit application. The process split was correctly withdrawn because GUI and daemon are mutually exclusive under processlock; the lock owner receives 100%.
- At commit 252, daemon startup still lacks memory-limit application and contains an unused memorylimit import; the generated Wails bindings still lack the two frontend methods. Continue with commits 253–254 to determine how those blockers are corrected.
- The R2 shared reservation budget and consumer controls remain outstanding: aggregate media-cache LRU, image/thumbnail pixel reservations and fMP4 segment cap.
- Non-English memory-setting strings are currently English fallback values, not verified translations.
- No tests were run during this documentation audit. Source test additions are not independently marked passing.
- Commits 253–522 remain unaudited (270 commits).

---

## Additional findings from commits 253–260

### Frontend bridge adaptation and generated binding sequence

Commit 253 changes the frontend adapter to use a namespace import and resolve GetMemoryLimit / SetMemoryLimit by name at call time. This lets the frontend source compile before the generated app bridge has the two methods, while returning a clear runtime error if either generated method is unavailable. It also explicitly maps backend snake_case fields and custom_mib to the frontend camelCase contract. Tests cover normalization and request payload mapping. This is a temporary bridge-unblock strategy, not a reason to leave generated Wails output missing.

Commit 257 later applies the CI-generated output in a separate, three-file-only commit. It adds backend/memorylimit TypeScript exports/models and adds GetMemoryLimit / SetMemoryLimit to the generated internal/app app.ts bridge. Its message identifies run 48062138466 and includes the run URL, following the reviewer requirement for byte-for-byte CI-generated output.

### Both process startup paths and lock ownership

Commit 254 adds the daemon's memory-limit application after processlock acquisition and logging, before engine construction. It uses the same persistent memory-limit.json file as the GUI. This satisfies the source-level requirement that whichever process holds the exclusive data-directory lock applies the full configured value. The helper is extracted and tested in commit 258.

One detail to verify in later platform work: the daemon calls ApplyFromFile with mobile=false, while the GUI passes application.System.IsMobile(). That is likely consistent with a headless desktop CLI daemon, but it is a platform assumption embedded in the call and should remain explicit.

### Preference parser, tests and low-RAM selector

Commit 255 adds parser coverage for missing-file Auto, empty content, JSON null/arrays, extra values, malformed trailing bytes and directory paths, along with deserialization of custom_mib. It also preserves the corrected 512 MiB mobile Max and Go Apply tests.

Commit 256 compares each platform's preset targets to the calculated Max and disables any option that exceeds it. The accompanying DOM tests cover a 1-GiB desktop device where Max is only 153 MiB and exercise mobile preset targets. This prevents presenting a nominal preset as an available choice when the device Max would clamp it.

### CI run 272 and the persistence-fixture failure

Run 48062138466 (run 272), triggered by commit 256, was reviewer-RED:
- Linux tests/frontend, Windows Wails and targeted race each failed in internal/app.
- Generated bindings failed with the expected generated diff; commit 257 applied it.
- Linux Wails, Browser contracts, Android and static/vulnerability analysis passed.
- iOS, Darwin and WebKit were cancelled/not run; Windows Store was skipped.

The agent/reviewer diagnosis is that three internal/app persistence tests wrote or inspected memory-limit.json at the raw datadir.Set base, but production uses datadir.Dir(), which appends the TDrive application directory. The test fixtures therefore were not exercising the same file path as production. The precise failing test names were unavailable in the final reviewer note, but the shared path discrepancy was recorded.

Commit 258 corrects those fixtures to resolve datadir.Dir(), then adds dedicated GUI and daemon helper tests for applying the persisted value to debug.SetMemoryLimit. It also adds the required UI copy that says the setting takes effect immediately in the active process and the background service picks it up on its next start.

These corrections landed after run 272 closed. They are not validated by that red workflow. Commit 259 records that the next scheduled CI run must validate the corrected fixtures and startup helper tests. Commit 260 reiterates that the three-runner internal/app failure is a blocking, reproducible CI failure, not a flaky single-runner issue.

### Localization status

Commit 252 had inserted memory setting strings into the 24 non-English catalogs as English fallbacks. Commit 258 similarly inserts the new alternate-process explanation as English fallback text in all 24 catalogs. The catalogs have keys and fallback values, but translations of this new memory-specific copy are not present in the reviewed diffs. Commit 264 and later must be checked for actual translated values; do not equate catalog-key parity with translation completion.

### R1/R2 boundary after commit 260

At this checkpoint the R1 code path is substantially wired in source:
- persistent, validated preference file;
- strict bounded regular-file parser and safe Auto fallback;
- 0600 temp write, sync and atomic replacement;
- platform RAM calculator and validated profiles;
- GUI/daemon startup calls under the single-owner process lock;
- immediate application in the active process;
- generated Wails bridge;
- Settings effective-value display, preset/Custom guards and non-Go-memory disclaimer.

But run 272 is red, and commit 258's fixture correction plus GUI/daemon helper tests have not yet passed a later workflow in the recorded evidence. Treat R1 as implementation-complete in the source tree but awaiting clean CI confirmation, not as verified.

R2 is still not implemented in commits 253–260: there is no shared reservation budget wired before upload/download/preview/staging allocations; no aggregate cross-session range-cache LRU; no width×height×4 reservation before direct image and thumbnail decode; and no bounded/charged/streamed fMP4 segment construction. The 70% reservation / 30% runtime reserve remains a design target, not a measured invariant. Native decoder, WebView and mpv memory remains explicitly outside debug.SetMemoryLimit.

## PR #2 detailed-audit checkpoint — after commit 260

- Audited commit count: 260 / 522.
- Last audited source SHA: d0108fae8da6dc267d56f4ff69f886c767d678e6.
- Next source commit: 716001239deac30002fc9ed7f3c8b043f4174083 (docs: preserve next-session TDrive workflow instructions).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commits 253–257 close the missing bridge path: dynamic adapter first, daemon startup apply, strict parser/RAM test hardening, device-aware preset disabling and then exact generated Wails bindings in a separate commit.
- Commit 258 fixes three persistence-test path fixtures using datadir.Dir(), adds direct GUI/daemon startup-helper tests and adds the UI statement about immediate active-process application versus daemon next-start behavior.
- Run 272 / 48062138466 is reviewer-RED due to three internal/app failures across Linux, Windows and targeted race. The generated-binding job failed with the expected diff and was followed by commit 257; multiple other platform groups passed, while iOS/Darwin/WebKit were cancelled and Windows Store skipped.
- The fixture corrections in commit 258 came after run 272; no passing workflow for that corrected head is established in this checkpoint.
- R1 is substantially integrated, but clean CI confirmation remains outstanding. R2's reservation manager, aggregate range-cache cap/LRU, image and thumbnail pixel reservations, and fMP4 cap/streaming remain outstanding.
- Memory-specific copy in the 24 non-English desktop catalogs is still English fallback copy through commit 258; later translation commits need review.
- No tests were run during this documentation audit. Tests in source commits are described as added, not independently passed.
- Commits 261–522 remain unaudited (262 commits).

## Commits 261–268: workflow handover, localization and preference-read hardening

### Handover and CI status

Commit 261 adds mandatory next-session instructions: reread the live review directive, preserve owner-only PR decisions, use exact-head compare-and-swap writes, respect the four-code-commit CI cadence, never hand-edit Wails bindings, maintain a 10-minute heartbeat, and keep AGENT-LOG/REVIEW append-only. It also reports corrected-head CI run 48065158223 as mixed at handover time: Generated bindings, static/vulnerability analysis and Android were marked PASS; Windows Wails was marked FAIL in the unrelated mountfs timeout/admission-cancellation test; Tests/frontend, targeted race and Linux Wails were still running. The final result was not captured in that handover. The Actions API lookup for the run returned 404 in this documentation audit, so the partial status remains source-log-reported and not independently verified. R1 must remain **awaiting clean CI confirmation**.

Commit 262 extends the Storage E2E mock with the GetMemoryLimit response and asserts the memory selector appears and the API is called. Commit 263 says this test commit was skipped by CI and requests a run. Commit 266 later imposes a temporary shared-macOS-runner hold until 2026-12-08 17:45 UTC, allowing [skip ci] on code commits during the hold and prohibiting manual reruns/dispatch. That later instruction supersedes the immediate trigger request for the hold window.

### Phase B localization findings

Commit 264 translates the memory-setting UI across all 24 desktop locale catalogs and adds a Hindi AppRoot assertion for “Open Settings”. Correction from exact Git blob verification: vi.json, zh-CN.json and zh-TW.json contain translated values at the commit-264 tree; the first-pass changed-file listing was abbreviated and led to a mistaken omission finding. The only two remaining English memory-setting fallbacks were the German and Dutch “Maximum: {maximum} MiB” values, translated by commit 277.

More importantly, the Ukrainian catalog changes the unrelated “Opening image…” value to `Початкове зоб��аження…`, introducing U+FFFD. This is a concrete source regression and violates commit 261's explicit no-replacement-character instruction. The original localized string is corrupted even though the memory-setting translation itself is the purpose of the commit. A follow-up should restore the existing Ukrainian string, validate JSON and search the entire frontend source for U+FFFD.

### Source audit-log integrity

Commit 265 changes .review/AGENT-LOG.md by 2 additions and 158 deletions. The file goes from 651 lines / 84,082 bytes to 495 lines / 60,083 bytes. The deleted material includes prior R1 audit findings, process ownership/tooling rationale, CI 272's job ledger and fixture correction, the current workflow budget/queue, and the durable handover that expressly required append-only logs. The diff also indicates no newline at EOF.

This is a source-side audit-trail defect, not just harmless cleanup: the prior instructions and technical history were deliberately recorded for continuity, and the next documentation commit removes a large portion of them. Any future handover should restore a durable append-only log or explicitly preserve the removed history elsewhere; do not silently treat the deletion as resolved.

### Memory preference read path

Commit 267 improves ReadPreference by opening the parent directory once with os.OpenRoot and performing the entry Lstat/Open/Stat/Lstat through that root. It keeps the 4 KiB read cap, rejects symlinks/non-regular files and compares file identity before and after opening. The module's go directive is 1.26.11. Commit 268 adds a direct test that the exported ReadPreference API rejects a symlink, skipping only when symlink creation is unavailable.

These changes materially harden the read path against parent-path and entry replacement races. No definite functional defect was found in the inspected code. The test is added but has not been run by this documentation audit; successful Linux/Windows/macOS CI is still the evidence needed.

### State after commit 268

- R1 code path is substantially wired, but the corrected-head CI status is not established as green from accessible evidence.
- Phase B memory-setting values are present in all 24 desktop locale catalogs in the commit-264 tree; commit 277 fixes the only two remaining English fallback values in German and Dutch. The Ukrainian U+FFFD regression remains.
- The source agent log has a confirmed append-only violation at commit 265.
- The preference read path gains directory-rooted hardening and direct symlink test coverage.
- R2 remains outstanding: no aggregate shared memory-reservation manager across uploads/downloads/previews/staging, no cross-session range-cache LRU cap, no pre-decode image/thumbnail pixel reservations, and no bounded/charged/streamed fMP4 segment construction.
- No tests were executed during this documentation audit.

## Commits 269–276: writer rollback, startup-order fix and partial R1 CI

### Preference writer implementation churn

Commit 269 attempts to mirror the directory-rooted read hardening from 267 by opening the preference directory with os.OpenRoot and creating a uniquely named temporary file through root.OpenFile. However, its patch inserts literal backslash-n text into the Go source and references rand/hex without imports. The committed source is therefore syntactically invalid. Commit 270 has zero changed files and does not fix it. Commit 271 adds crypto/rand and encoding/hex imports and converts the escaped sequence to normal Go lines, repairing compilation syntax.

Commit 273 then removes os.OpenRoot/root.OpenFile and restores os.CreateTemp(dir, ...), path-based cleanup and the existing path-based replace helper. Explicit 0600 chmod, write, sync and close handling remain. Commit 276 removes the now-unused random suffix helper and its imports. Consequently, at commit 276 the preference reader is directory-rooted (267), but the preference writer is not: the intended write-side directory pinning from 269/271 was rolled back. The exact reason for the rollback is not present in the diff, so the audit records the implementation state without assuming motive. The standard temp-file flow preserves explicit restrictive permissions and atomic replacement, but it should not be described as having the same parent-directory pinning as the reader.

### R1 CI failure and correction

Commit 272 records run 48097039728 on head a1da1cfc. It names:
- A frontend typecheck failure in desktop-copy.test.ts caused by indexing the locale catalog using a plain string (TS7053).
- Targeted-race and Windows Wails jobs ending in bare FAIL for TDrive/internal/app, without a failed-test marker or panic.

The later agent record notes SQLite initialization text during TestBackendConstructionFailureReleasesReadinessAndLock: “unable to open database file: out of memory (14)”, after the GUI had applied the Go runtime soft limit before core.New. The reviewer explicitly says the bare failure does not identify a conclusive failed test; this SQLite output is a plausible causal clue, not proof by itself.

Commit 274 fixes both issues identified in the run:
- GUI and daemon now apply the persisted memory limit after successful core.New, avoiding the limit constraining database/core bootstrap.
- Startup tests preserve and restore the process-global Go memory limit; they assert successful startup applies a positive limit and failed core construction leaves the prior limit unchanged.
- The frontend catalog test uses Readonly<Record<string, string>> for indexed locale messages, fixing TS7053.

Commit 275 records run 48102388719 after commit 274. Frontend typecheck and lint are reported successful; frontend coverage, Go tests, targeted race, generated bindings, browser contracts, static analysis, Android and desktop builds were still running or queued. Local Go/Vitest/gofmt tests were unavailable. Attempts to retrieve the run and job details through GitHub Actions returned 404 in this audit, and the commit-level check lookup returned no checks. Therefore the source's partial CI status is documented, but a final green CI run is not established. R1 remains **awaiting independently verified full CI**.

### Source agent-log corruption remains unresolved

The append-only breach from commit 265 is not repaired by commit 275. The source .review/AGENT-LOG.md still contains the literal ...[29398 more characters cut] marker after an incomplete memory-limit paragraph. Commit 275 appends a new R1 section but does not restore the deleted historical content. This means the source review log has both a substantial history deletion and a visible truncation placeholder.

### State after commit 276

- The post-core startup-order correction is in place for GUI and daemon, and the frontend TypeScript typing fix is in place.
- The R1 CI run following the correction has only partial results in the durable source log; no completed green result was retrievable.
- Preference reads remain pinned to an opened directory root; write-side pinning was attempted and then rolled back. The final write path retains CreateTemp, explicit 0600, sync and replace.
- All 24 desktop locale catalogs contain translated memory-setting values in the commit-264 tree; German and Dutch Maximum labels are corrected by commit 277. The unrelated Ukrainian U+FFFD remains.
- The source agent log retains the 265 deletion and a literal truncation marker.
- R2 remains outstanding: aggregate reservation manager, cross-session media range-cache LRU cap, direct image/thumbnail pixel reservations, and bounded/charged/streamed fMP4 construction.
- No tests were executed during this documentation audit.

## Commits 277–284: complete memory-setting locale coverage, reactive notice copy and R1 CI hardening

### Phase B localization completion

Commit 277 changes the German and Dutch “Maximum: {maximum} MiB” entries to “Obergrenze” and “Bovengrens”. Reviewer handover #281 states that all 18 memory-setting source strings were checked across all 24 desktop JSON catalogs and those two values were the only remaining English fallbacks.

**Correction to the earlier audit:** the previous 21/24 assessment was wrong. Exact blob reads at commits #263 and #264 show vi.json, zh-CN.json and zh-TW.json changed from English fallback values to translated memory-setting text in the #264 resulting tree. Their updated blobs remain at #277. The earlier conclusion came from an abbreviated changed-file listing, not the actual resulting tree. Commit 277 completes the two actual remaining fallbacks. The unrelated Ukrainian “Opening image…” U+FFFD regression from #264 remains.

The test file inspected at commit 279 contains a 18-key memory-setting localization test across the non-English locale list. The source handover for run 48104272784 reports the frontend coverage tests passed, providing CI evidence that this all-catalog check passed on that tested head.

### Reactive cache notice labels

Commit 278 uses one Svelte derived object that captures the active desktop locale and resolves all cache recovery notice labels together. It also sets the notice section's lang attribute. This fixes labels that previously used direct desktopText() calls and could remain in the old language while the same notice stayed mounted after a locale change.

Commit 279 scopes the test selectors to the notice element itself, avoiding a match against unrelated buttons elsewhere in the application shell. The test checks the title, details, dismiss aria-label and recovery actions after switching to Hindi.

### CI run 48102388719: final results and diagnosis

The durable source handover added in 281 provides the completed result for the run triggered by commit 274. It was **RED**:
- Tests/frontend: typecheck and lint passed, but Vitest failed on the German Maximum fallback and the non-reactive cache notice action.
- Static/vulnerability analysis failed on the now-unused randomMemoryPreferenceSuffix helper (U1000).
- Wails Windows failed at TestBackendConstructionFailureReleasesReadinessAndLock because the test incorrectly expected -1 after calling debug.SetMemoryLimit(-1) to read the previous runtime value.
- Browser contracts, Android and generated bindings passed.
- Targeted race was cancelled during the follow-on workflow; its log had reached the same runtime assertion failure.
- Linux/macOS Wails, WebKit and iOS were cancelled/not fully verified.

Commits 276–279 resolve the listed defects: #276 removes the unused helper, #277 translates the German/Dutch Maximum values, #278 makes notice labels reactive, and #279 adjusts the runtime assertion and DOM selectors. The source log also discloses an excess CI trigger: #278 omitted [skip ci] and started run 48103826567; #279 then started run 48104272784, superseding/cancelling the former.

### Run 48104272784: interim successes

The source handover in commit 282 records these jobs as PASS on head 3f4be8b8:
- Tests and frontend build, including typecheck, lint, coverage tests, frontend build, Go tests and go vet.
- Targeted race detector, whose output ended with ok TDrive/internal/app 48.459s.
- Windows Wails, Android, Browser frontend contracts, static/vulnerability analysis and generated bindings.

Linux Wails was still in progress; macOS Wails, iOS and WebKit media contracts were queued. The handover explicitly does not claim a completed full-workflow conclusion. The silent app-package race failure did not reproduce in this run, but its race job was not verbose enough to identify the last test.

### Runtime-limit test baseline

Commit 283 changes preserveGoMemoryLimit to return the previous Go runtime limit, immediately restore it after reading, register a cleanup restore and expose the captured value to each test. It adds a helper test that sets a 256 MiB baseline and verifies it is preserved. Startup success now checks for a positive applied limit below the captured previous value; startup failure compares against the captured value rather than hard-coded MaxInt64.

This is stronger than the previous test and handles restoration of an environment-provided GOMEMLIMIT. There is still a possible test assumption: the successful-startup assertion requires the app's calculated Auto value to be lower than the pre-existing limit. If a test environment configures GOMEMLIMIT below the app's Auto target, the comparison may fail despite the app applying the configured setting. No such failing environment is reported in this batch; retain this as an unverified boundary case.

### Race workflow diagnostics

Commit 284 changes .github/workflows/ci.yml so the targeted race step expands ./internal/... with go list, excludes TDrive/internal/app from that group, then runs the app package separately with -race -v. This should reveal individual app test names if the silent process exit recurs.

There is a sequencing limitation in the workflow: GitHub's default Bash runner uses errexit (-e), so if the non-app race package command fails, the shell exits before the separate verbose internal/app command. To always obtain app diagnostics even when another package fails, the script would need to capture the first command's exit status, still run the app command, and then return failure. Commit 284 uses [skip ci], so this change is not validated by run 48104272784 and awaits a later CI-triggering commit.

### State after commit 284

- Memory-setting copy is translated across all 24 desktop locale catalogs. Commit 277 fixes the last German and Dutch Maximum fallbacks. Commit 264 introduced U+FFFD into six unrelated existing translations: fa.json (Persian Telegram folder-search copy), he.json (Hebrew “Enter fullscreen”), ja.json (Japanese playlist label), ko.json (Korean “Retry started”), pl.json (Polish empty-file warning), and uk.json (Ukrainian “Opening image…”). Parent #263 contains no U+FFFD in any of these six files, confirming that all six regressions were introduced by #264.
- The cache recovery notice now refreshes its labels when the active desktop locale changes, with DOM coverage.
- Run 48102388719 was red with named frontend/static/Windows failures; the fixes are committed in 276–279.
- Run 48104272784's interim handover reports frontend/Go tests, app race, Windows Wails, Android, Browser, static and bindings successful; Linux Wails was still running and macOS/iOS/WebKit queued. No full-run conclusion is recorded.
- Commit 283 improves test isolation for the process-global Go memory limit; the lower-preexisting-GOMEMLIMIT assertion edge remains untested.
- Commit 284 adds verbose app race diagnostics, but prior package failures can short-circuit that diagnostic and the workflow update is not yet CI-validated.
- The source agent-log deletion from 265 and literal truncation marker remain unresolved.
- R2 starts next: aggregate reservation manager, cross-session media range-cache LRU, image/thumbnail pixel reservations and bounded/charged/streamed fMP4 segments.
- No tests were executed by this documentation audit.



## R2 memory admission and media working-set implementation — commits 285–292

Commits 285–292 move PR #2 from R1 memory-preference/startup work into the first substantive R2 memory-admission implementation. The sequence adds a process-local reservation budget, integrates it with ordinary media range caching, reserves decoded image and thumbnail surfaces, and bounds fragmented-MP4 segment construction. The direction is coherent: introduce one accounting primitive, then make important transient and retained byte consumers participate. The implementation is not yet a complete peak-memory bound; the remaining limitations are enumerated below.

### Architecture and ownership model

**Process budget (#286–287).** The memorylimit.ProcessBudget() singleton is process-local. Apply sets its ceiling to 70% of the configured effective memory limit while the Go runtime soft memory limit receives the full setting. The remaining 30% is described as headroom for runtime metadata and allocations not admitted through the budget. This is an admission policy, not a hard cap on resident memory. The Go soft limit is advisory to the runtime and does not account for WebView, mpv or native decoder memory.

The Budget API has a useful separation of concerns:
- TryReserve offers immediate, non-blocking admission for consumers that can fail, skip or fall back.
- Reserve waits for capacity with context cancellation.
- SetLimit wakes waiters when the memory preference changes.
- A Reservation is released once even when multiple cleanup paths call Release.

The first implementation in #286 has an unsigned-underflow defect if the budget is lowered below existing usage: limit-used wraps. Commit #287 adds an explicit used-greater-than-limit check to both immediate and blocking admission, and a regression test. Existing reservations remain valid after a reduction; new work must wait until usage falls below the new ceiling. GUI and daemon do not share the singleton across processes; the design relies on the existing processlock rule that only one process owns a data directory at a time.

**Range cache (#287–288).** The ordinary Media Service now owns one budget-aware 64 MiB LRU range cache, passed through SessionOptions to regular and raw-drive sessions. Each resident entry holds a reservation; LRU eviction, replacement and service shutdown release it. Cache admission uses TryReserve, evicts its own least-recently-used entries under global pressure, then declines retention if capacity is still unavailable. A cache is marked closed and rejects late writes after Service shutdown. The session's playback and thumbnail range readers continue to share the same cache. Image sessions keep read-ahead disabled. Direct sessions constructed without a Service-provided cache retain the prior per-session fallback.

The service lifetime is an appropriate owner for cross-session cache residency and avoids clearing shared entries when one session closes. The test sequence in #287 exercises cross-session LRU, displacement by transient reservations, release on clear and reuse of a supplied cache by multiple sessions.

**Image and thumbnail surfaces (#289–291).** The viewer image path estimates an RGBA surface at four bytes per pixel, with dimension and integer-overflow checks, then calls TryReserve before publishing the image session. When the original surface cannot be admitted, the normal viewer path may use a bounded JPEG preview if that caller explicitly allows preview. The chosen reservation is stored on the Session and released during Session.Close. The thumbnail generator now DecodeConfig-checks dimensions and the existing 24 MP guard before reserving the estimated source surface and performing full decode. It releases the reservation on success and error. The separate OpenExternal path also reserves external Telegram image surfaces and releases the token with the Session; it rejects on memory pressure rather than using the normal viewer preview fallback.

**fMP4 segments (#292).** The remux path estimates payload plus fixed/per-sample box overhead, caps the estimate at 64 MiB and pre-grows a limited output buffer that refuses writes beyond the estimate. Stream.SegmentBudgeted reserves the source cluster range before sample loading and returns an EncodedSegment whose reservation remains live until Release. The HLS handler uses this API correctly: it defers Release until after writeHLS consumes the bytes. Segment-too-large and insufficient-budget failures are mapped to distinct HTTP 413 and HTTP 503 responses. The older byte-slice APIs remain available for compatibility.

### Overall status after commit 292

**R2 implementation: partially implemented.** There is now a shared process accounting mechanism and concrete integration in several important working-set owners. The change does not establish that every significant allocation is admitted, nor does it bound actual peak heap usage exactly. The following are verified gaps in the reviewed commits, not hypothetical concerns:

1. **External sessions do not join the aggregate range cache.** #287 wires the shared RangeCache into normal and raw-drive newSession calls. The independent OpenExternal constructor in #291 calls newSession without SessionOptions.RangeCache, so those sessions take the fallback per-session cache. This leaves that path outside the 64 MiB service-wide LRU and should be corrected or justified in a later commit.

2. **Range-cache accounting has no read lease.** blockCache.get returns the cached byte slice after releasing the cache mutex. A reader can continue to hold and consume that slice while another operation evicts the entry and releases its Reservation. The bytes remain live through the caller's reference, but the budget records only cache residency. A pin/refcount or copy/ownership strategy is needed if the budget is meant to cover active consumers as well as resident entries.

3. **Thumbnail generation charges one surface despite simultaneous image surfaces.** #290 reserves width × height × 4 for the decoded source. render then creates a destination RGBA buffer while the decoded source remains live. The destination is no larger than the source but can coexist at equal dimensions for small images; JPEG encoder buffers are also uncharged. The reservation is useful admission protection but understates possible peak working memory.

4. **fMP4 source and encoded buffers are not summed.** In #292, when a source reservation is supplied, the encoder reserves only max(estimatedOutput-sourceBytes, 0). Source samples and encoded output coexist during muxing. If the estimate is no greater than the source range, no additional reservation is taken for the output allocation. The code bounds the encoded buffer but does not account for the sum of simultaneously live source and output bytes.

5. **Compatibility wrappers release accounting before returning owned bytes.** MediaSegment and Stream.Segment call their budgeted equivalents, defer Release, and then return a byte slice. The returned bytes remain usable after the reservation has been released. HLS uses the safer explicit SegmentBudgeted ownership API, but other callers of the compatibility wrappers are not charged for the returned slice's lifetime.

Additional policy limitations: TryReserve is non-blocking, so image/thumbnail/remux operations can fail under transient pressure rather than wait. The process budget is process-local, its 70% split is policy rather than measured physical usage, and native/WebView memory is excluded. The cache lock nests into the budget lock; no reverse lock path was found in this batch, but the lock-order assumption should remain documented.

### Verification and CI evidence

The commits add unit tests for budget admission/release/cancellation/limit reduction, cache aggregate LRU and lifecycle, preview fallback, thumbnail reservation cleanup, external image reservation and fMP4 size/refusal/release behavior. These tests demonstrate intended contracts in source; they were not executed by this documentation audit.

Commit #288's source agent log records run 48108843535 after #287. At the recorded poll, eight job groups were still in progress and macOS Wails, iOS and WebKit were queued. Direct workflow-run and commit-status lookups during this audit did not return a verifiable completed result. No completed green CI conclusion is established for #287–#292. Do not treat the presence of tests or the in-progress source-log snapshot as proof that they passed.

### Cross-commit interpretation

- #285 is a documentation/design checkpoint and does not itself implement R2.
- #286 establishes the reservation API but initially contains a limit-decrease underflow defect.
- #287 fixes that defect and connects process accounting to the shared normal/raw-drive cache.
- #288 records the implementation and in-progress CI state, not additional runtime behavior.
- #289 adds direct-viewer image admission and preview fallback.
- #290 adds admission around thumbnail source decoding, with peak-surface undercount still present.
- #291 covers external image decode surfaces but leaves the separate external-session shared-cache wiring omission.
- #292 adds a real segment bound and reservation-owning HLS path, but the combined source/output allocation and compatibility-wrapper lifetime issues remain.

At the end of #292, R2 is substantially underway but not complete. Follow-up commits must be checked for whether they repair these exact gaps, broaden reservation coverage to other consumers, preserve the one-process ownership assumptions, and produce independently verifiable CI results. No source PR status or merge state was changed by this documentation work.



## R2 continuation — fMP4 range validation, upload snapshots and download buffers (commits 293–300)

The next eight commits repair the fMP4 admission boundary and extend the process budget into two high-volume file-transfer paths.

### fMP4 validation and test repair (#293–295)

#293 and #295 add missing standard-library errors imports to the fMP4 and stream test files. These are build/test repairs for errors.Is assertions introduced by #292 and #294; they do not alter runtime behavior.

#294 adds a dedicated segmentRangeBytes validator before Stream.SegmentBudgeted reserves or reads the source cluster. It validates non-negative start, a strictly increasing half-open [Start, End) interval and a 64 MiB maximum length, then returns the interval length as uint64. Its new table test covers valid, empty, reversed, negative-start and over-cap ranges. This closes the source-range-boundary validation gap in this call path. It does not address the separate #292 peak-footprint accounting defect: source and encoded output buffers can still coexist while only the larger amount is charged.

A notable historical detail: #294's new test uses errors.Is without importing errors; #295 supplies the missing import. The validation code itself is not modified by #295.

### Immutable photo upload snapshots (#296–297)

#296 adds tests for the intended reservePhotoSnapshot contract before the helper exists in the PR history. At that point the commit is not self-contained: the new tests refer to an undefined function until #297 adds it. The tests distinguish temporary contention (wait, then admit after Release) from a request that can never fit under the total limit (skip the optional snapshot without failing the upload). They initially assume zero process-budget usage; #298 changes them to preserve a pre-existing budget baseline.

#297 integrates the helper into uploadSingleWithObserver. For image files at or below 30 MiB, the upload path calls ProcessBudget.Reserve before io.ReadAll. If the requested snapshot exceeds the entire budget, the optional copy is skipped and upload continues from the already-open source file. Temporary capacity pressure waits; cancellation and other errors propagate. If admitted, the method keeps the Reservation while using a snapshot-backed bytes.Reader, validates that the number of bytes copied still matches the initial file size, clears the snapshot on exit and uses those immutable bytes for the encrypted upload's optional derivative handoff. This prevents a later path replacement from making a derivative correspond to different pixels than the uploaded body.

#297 itself omits the memorylimit package import needed by the new helper; #300 adds it. Thus #297 is not compile-complete in isolation, just as #296's test-first commit is not self-contained until the helper arrives. The outer backup pipeline also has a separate rendition-worker reservation/ownership mechanism for the retained derivative snapshot; the ProcessBudget reservation in this helper covers the uploadSingle snapshot copy's lifetime.

### Telegram download buffers (#298–300)

#298 adds process-budget admission in both documentDownload modes:
- Parallel mode: each worker reserves one full downloadBlockBytes buffer before allocating it. The worker reuses that buffer for its assigned blocks and releases the reservation when the worker exits. A reservation error returns through errgroup and cancels sibling work.
- Sequential streaming: the method reserves one full block buffer before allocation, keeps the reservation while reading and writing blocks in order, then releases on return.

The test changes also make the photo-snapshot budget tests baseline-relative, which is necessary because ProcessBudget is a process-global singleton and other owners may already hold reservations. New stream tests assert that the read callback sees an active reservation, the bytes are preserved, release returns usage to baseline, and an impossible reservation fails before any read begins.

The new download tests introduced references to io.Discard and memorylimit without the required imports. #299 changes the stream test's output from writerAtBuf (which implements WriterAt, not the stream method's io.Writer contract) to bytes.Buffer. #300 adds the missing io and memorylimit imports to the test file and the missing memorylimit import to upload_single.go. #300 is import-only; it does not change runtime behavior.

### Status and remaining risks after commit 300

**R2: partially implemented, with broader allocation coverage.** The budget now covers the photo upload snapshot, sequential Telegram download buffer, and per-worker buffers in parallel download, in addition to the earlier media cache, image/thumbnail and fMP4 paths.

Verified limitations at this checkpoint:
- The #298 tests directly exercise sequential streaming admission/refusal/release, not concurrent parallel workers, worker-count pressure or errgroup cancellation under memory starvation.
- Parallel download reserves one maximum-sized buffer per worker even for a shorter final block. This is conservative; it may hold more admission capacity than the final read uses, but matches the allocated reusable buffer size.
- When a photo snapshot can never fit, upload continues from the open file without an in-memory immutable derivative snapshot. This is explicitly optional behavior, not an upload failure.
- Reserve can wait under temporary pressure, so the affected upload/download operation can be delayed until capacity is released or its context is cancelled.
- The existing cache lease, external-session shared cache, thumbnail dual-surface and fMP4 source-plus-output accounting gaps from #287/#290/#292 remain open at this point.
- #296–#300 show a short sequence of intermediate build-incomplete commits (test before helper, missing production/test imports, then writer fixture/import repairs). The final state after #300 appears source-level complete for the specific missing references described; it is not a substitute for a verified CI result.

### Verification

#298 is not marked [skip ci], unlike most surrounding commits. Nevertheless, the direct push-run, pull-request-run and combined commit-status queries in this audit returned no records for its SHA. No local Go tests were run. The tests added in #296/#298 and import repairs through #300 are therefore documented as source changes only; a green workflow is not asserted.

At this point, the R2 plan has moved from media-only controls toward upload and download working sets, but still should not be described as a hard process-memory ceiling. Only explicitly integrated TDrive-managed allocations are reserved; untracked native, WebView, transport-internal and other unintegrated allocations remain outside this model.



## Native/portable thumbnail and file-preview memory admission; synctest correction — commits 301–308

This sequence broadens R2 beyond media streaming and transfers. Commit 301 brings native and portable local-thumbnail generation into the budget, #304 accounts for the overlapping buffers in file preview, and #303/#305–307 address a concrete test-process failure caused by mixing a process-global budget with Go testing/synctest bubbles. The sequence also records that the memory-budget work is expanding beyond the PR's original custom-cache-location scope and that Linux/Windows CI should be green before more feature additions.

### Thumbnail working-set architecture (#301–302)

The thumbnail paths now have two distinct admission layers.

**Compressed source bytes.** For an ordinary named file on Apple/Android, a metadata-only native probe can obtain dimensions and send the path directly to ImageIO/BitmapFactory. That avoids copying the compressed original into Go memory. For reader-backed/decrypted sources, GenerateLocal knows the seekable source length, reserves for two compressed copies before ReadAll, verifies that the number of bytes read matches the measured length, and restores the reader's original position on return. The two-copy allowance reflects the raw Go snapshot and a possible JNI-owned copy.

**Decoded pixel surface.** reservePixelSurface estimates one RGBA source surface as width × height × 4, applies a 200-million-pixel native admission ceiling, checks arithmetic overflow and reserves against ProcessBudget before the native sampler or Go decoder starts. Apple uses ImageIO metadata properties; Android uses BitmapFactory.Options.inJustDecodeBounds through a new JNI method. If native dimensions are unavailable, the path falls back to Go DecodeConfig and the portable decoder's platform-specific pixel limit. The portable path retains the 24 MP desktop ceiling and the 2 MP Android/iOS portable ceiling; the larger 200 MP limit is not a portable-Go decode limit.

The refactor also introduces generateDecoded and generatePortableLocalReserved so callers that already own a pixel reservation do not reserve the same source again. Tests cover refusal when the budget cannot admit the decode, reader position restoration and the Apple sampled 25 MP source path.

This improves coverage but does not represent an exact peak-memory cap. The four-byte-per-pixel reservation models the source surface; Go render can hold a destination RGBA image simultaneously, and native decoders/encoders can allocate additional surfaces and implementation-specific working memory. The prior #290 dual-surface undercount therefore remains a broader R2 limitation.

#302 is an append-only implementation/CI report. It records run 48111887705 as red at the #292 head due to the Plan.Bytes Range/type mismatch and missing fMP4 test import; Android also reported a missing NDK android/log.h include whose cause was not identified. It records run 48113402929 as cancelled and run 48114686186 as in progress at its 17:09 UTC poll. The later #306 review note identifies a fatal test failure in the latter run, so the earlier in-progress snapshot must not be interpreted as a green result.

### Upload-budget test isolation and preview working set (#303–304)

#303 starts isolating upload snapshot tests from the process-global budget. The tests now use standalone NewBudget objects and pass them to reservePhotoSnapshotWithBudget. The helper rejects a nil budget and retains the existing optional-snapshot behavior: requests that can never fit return an unadmitted result, while temporary contention waits through Reserve. The production wrapper still selects ProcessBudget at this commit, so this is not yet sufficient for the RunImport photo-upload path running inside synctest; #307 adds an injectable Service seam.

#304 extends ProcessBudget admission to PreviewFile. Before downloading a potentially large stored document, it checks stored/ciphertext and plaintext sizes and estimates the overlapping working set as two stored copies, two plaintext copies, base64 output and a fixed 1 MiB allowance. It uses TryReserve because preview is an optional presentation path and should not block indefinitely behind other reservations. The code also removes one redundant downloaded-byte copy by retaining the attempt buffer's byte slice directly.

The helper tests cover its arithmetic, invalid/oversized sizes, successful reservation/release and refusal when a small independent budget cannot admit the estimate.

There are two useful qualifications:
- The reservation protects preview construction but is released when the withPreviewSession callback returns, while PreviewPayload.DataBase64 is returned afterward. Retention/serialization of the returned string, plus Wails/frontend copies, is outside this reservation lifetime.
- TryReserve false does not distinguish an impossible request from temporary contention. Both are mapped to the existing errPreviewTooLarge path, so temporary budget pressure can be presented as a file-size failure. This is a non-waiting UX trade-off, not proof that the document itself exceeds the preview limit.

### ProcessBudget and testing/synctest diagnosis (#305–307)

Run 48114686186 exposed a fatal error when process-budget notification closed a channel created in a different synctest bubble. #305 attempts to address it by replacing the notification channel with sync.Cond and using context.AfterFunc to broadcast when a waiting context is cancelled. It also adds a test that changes ProcessBudget's limit inside a synctest bubble and restores it outside.

That is not a correct general fix. #306 records the reviewer finding that sync.Cond.Wait is durably blocking and that waking a waiter inside a bubble from outside the bubble is also fatal. The test added by #305 does not actually prove safe cross-bubble waiter signalling. The review's rule is stricter: a Budget used in a synctest bubble must be created there and all of its waiter/signaller operations must remain inside that bubble. ProcessBudget must not be used by code running within such a bubble; inject a local Budget instead.

#307 implements that rule in the affected paths:
- The incorrect cross-bubble claim is removed from the Budget comments.
- The old ProcessBudget boundary test is replaced by TestBudgetWaiterWakesInsideSynctestBubble, which creates the Budget and the waiter inside the bubble and releases the held reservation there.
- File Service receives a test-only photoSnapshotBudget seam; photoSnapshotBudgetForUploads uses the injected Budget when present and otherwise falls back to ProcessBudget.
- uploadSingleWithObserver now calls reservePhotoSnapshotWithBudget through that selector.
- The affected RunImport synctest test, which uploads .jpg files and therefore enters the snapshot branch, injects a NewBudget created inside the bubble.

The implementation is directionally correct for the identified test path, but #307 leaves the old reservePhotoSnapshot wrapper unused. #308 records the static analyzer finding U1000 against that wrapper on run 48117569582; #309 is the next commit and must be checked to confirm removal.

### Reviewer scope and CI status (#306, #308)

The #306 review note also raises a scope question: the PR is about custom cache location, while memory limits and memory-budget reservations have expanded substantially during a red CI period. The reviewer asks to pause additional feature work until Linux and Windows are green, then let the owner decide whether the memory work belongs in this PR or should be split. This is reviewer guidance captured in the repository's review artifact, not a PR state change.

#308 records a source audit of synctest call paths in internal/app and backend/services/file. The source log says the inspected auth-startup tests do not reach ProcessBudget application, upload concurrency synctest tests use text files, the .jpg import test now injects its own budget, backup rendition tests use an independent worker budget, and upload/preview budget unit tests use NewBudget outside synctest. The recorded CI run 48117569582 had generated bindings success and static/vulnerability analysis failure on the unused wrapper; the other named Go/race/platform jobs were still in progress, with macOS/iOS/WebKit queued at the poll.

Direct workflow-run and commit-status queries during this documentation audit returned no records for the #301 and #307 heads. No local Go, race, Apple or Android builds were run. The source agent/reviewer logs are retained as dated evidence, but no complete green CI matrix is established by commits 301–308.

### Combined status after commit 308

**R2 memory coverage: broader, still partial.** Native/portable thumbnails and file previews now reserve additional working sets. The synctest test-path issue has a targeted injection fix. The earlier external-session range-cache omission, cache read-lease gap, thumbnail concurrent surface accounting and fMP4 source-plus-output undercount remain open unless later commits explicitly repair them. Returned preview payload lifetime is another boundary not covered by the new reservation.

**R1 CI: unresolved at this checkpoint.** Run 48117569582 reports a concrete static-analysis failure and has no completed Linux/Windows/race result in the available log. The reviewer has explicitly asked that further feature work stop until those platform jobs are green. The next commits must be audited both for their code effect and whether they close the stated CI blockers; a commit message saying “fix” is not proof.

The next exact source commit is #309, b22ab22739da264521a31727773c7faa3af94886. At the end of #308, 214 PR #2 commits remain unaudited.

---

## Media working-set accounting corrections and selected-cache mount staging — commits 309–316

This batch closes the photo-snapshot static-analysis defect, records the R1 CI closeout and scope question, fixes the two concrete R2 memory-accounting gaps identified by the reviewer, and returns to a Phase A filesystem correctness issue: active mount staging must remain on the selected cache volume even if the mount-point path is replaced.

### Photo-snapshot wrapper and R1 gate (#309–311)

#309 removes only the unused `reservePhotoSnapshot` wrapper. Production uploads still select an injected Budget for tests or ProcessBudget by default through `photoSnapshotBudgetForUploads()`, then call `reservePhotoSnapshotWithBudget`. This is a narrow staticcheck cleanup rather than a runtime behavior change.

#310 and #311 record run 48117569582, whose tested source head was #307, not #309. The log reports Go/frontend tests and vet, the verbose internal/app race job, Linux and Windows Wails, Android, Browser contracts and generated bindings as successful. Static/vulnerability analysis failed only on U1000 for the unused wrapper. macOS Wails, iOS and WebKit were not completed at the logged poll. The staticcheck failure therefore belongs to the tested #307 head. #315 later records static analysis passing on #314's descendant.

#310 inventories the seven areas of RAM-budget work and clarifies the boundary: the Go soft memory limit is not an OS hard RSS cap, while WebView, mpv and native codec allocations are outside the reservation manager. Two specific gaps remain at that point: range-fetch buffers are allocated before admission, and fMP4 source bytes plus encoded output coexist but are charged as only the larger estimate. #312 turns this into an explicit owner decision request to keep or split the RAM-budget work. No owner answer is present in these commits.

### RangeReader pre-admission, leases and fMP4 working set (#313–314)

Before #313, RangeReader created its fetch buffer before attempting aggregate Budget admission. Cache eviction could release a block reservation while a consumer still held the returned slice. In fMP4 remux, source samples remained live while the encoder built the output, so reserving only the larger of source/output estimates undercounted the simultaneous working set.

#313 fixes those defects:
- `blockCache.reserveTransient` admits a fetch buffer before allocation, evicting LRU entries first and then waiting cancellably if other active reservations still occupy capacity. `RangeReader.fetchSpan` reserves before `make`, and releases on cancellation or fetch failure.
- Cache entries count active readers and record eviction state. An idempotent `blockLease` holds a reader reference. Eviction removes the entry from the LRU but defers releasing the Budget charge until the final active lease releases.
- Range flights track waiters and keep the buffer reservation attached either to a cached entry with pre-counted references or to the uncached flight until all joined consumers finish copying. Publishing the cache entry and removing the flight under the reader lock closes the window where a new reader could miss both.
- fMP4 reserves the entire encoded output estimate separately from the source-cluster reservation. Both charges remain live through encoding and HLS response writing, then release through `EncodedSegment.Release`.

Regression tests cover rejection before remote I/O when the buffer cannot fit, LRU eviction to admit a read, reservation lifetime after cache clear while a reader still holds a lease, and fMP4 refusal when the combined source-plus-output footprint exceeds the Budget.

#314 corrects two defects in the #313 test/helper layer. The initial cancellation test cancelled the caller context before ReadStoredAt started, so it did not test a live flight blocked on memory admission. The corrected test holds the entire Budget externally, starts a live reader-owned flight, waits for in-flight activity, verifies no remote read while blocked, then cancels the RangeReader context and asserts cancellation without a reservation leak. This is consistent with shared-flight ownership: cancellation by one waiter should not abort an underlying fetch still needed by other waiters. #314 also removes the bytes-returning `block()` helper, which released its lease before returning the underlying slice; the test now keeps a `blockLease` until byte comparison completes.

The source log for #314 records run 48127747911 on #313: Go/frontend tests, targeted race, static/vulnerability, generated bindings, Browser, Android, Linux and Windows succeeded; macOS Wails, iOS and WebKit were cancelled and Windows Store sideload was skipped. #315 then records run 48134016311 on corrected head #314: all executed jobs succeeded, including iOS and WebKit; macOS Darwin/ARM64 was cancelled for runner availability and Windows Store sideload skipped. Direct retrieval of Actions run 48134016311 returned 404 in this audit, so this is source-reviewer-log evidence rather than an independently fetched run object.

**R2 status after #314:** the exact pre-admission range-buffer, active-reader cache-lease and simultaneous fMP4 source/output gaps are fixed at the inspected call sites and have source-recorded CI coverage. The result is still not a hard cap on total process memory. External-session RangeCache wiring, native/WebView/codec allocations, overlapping thumbnail source/destination surfaces and preview payload retention past reservation release remain distinct boundaries.

### RAM-budget scope hold (#315)

The reviewer accepts the #313–314 corrections and records no defect in the checked changes. It places a **HOLD** on further RAM-budget features or new Budget call sites until the owner answers the keep-or-split request from #312. Only defect fixes and CI-red corrections are permitted meanwhile. The owner decision is not present in this batch. This is review direction; no PR state or branch-topology action was taken.

### Pin selected-cache mount staging (#316)

#316 is a Phase A F4 filesystem correctness change, not a new RAM-budget feature. The writer resolved a staging path below the selected cache directory, but the scratch store retained only the pathname. If a removable volume disappeared, later path-based operations could resolve to the underlying directory at the mount point and write staging data to the wrong filesystem.

The change adds `datadir.OpenCacheDir`: it opens the selected cache directory as an `os.Root`, checks the descriptor against the selected path, validates the cache volume, rechecks path identity, and verifies that cache-selection configuration did not change while the directory was opened. The mount controller passes this parent root and the relative `mount-staging/<driveID>` path through the mount adapter. `mountscratch` creates and opens each relative directory component through the parent root, rejects symlink/non-directory components, checks that each opened descriptor still matches the directory entry and owns the resulting child root.

Active staged-file create/open/stat/remove operations now go through that pinned child root. `StagedObject.Path` remains an absolute display/recovery value, and legacy staging roots retain their separate guarded compatibility path; neither is used as the authority for active staging I/O. Coordinator Close drains admitted operations before closing the staging store once, keeping the descriptor alive throughout active writes.

Tests are added for selected-cache path replacement, staging-root replacement, symlink-component rejection, stage/open/remove against the pinned directory and coordinator close releasing the descriptor. The #316 source log says these tests were not run because local Go 1.23.2 is below the repository's Go 1.26.11 requirement. The commit is [skip ci], so no CI result on #316 is established here.

### Combined assessment after commit 316

**R1:** the reviewer log reports Go/frontend/race, Linux/Windows, Android, Browser and bindings jobs green on #307, with static U1000 failure on the tested parent. #309 removes the wrapper; #315 later records static analysis passing on #314's descendant. On #314, every executed job is recorded as successful, but macOS Darwin/ARM64 was cancelled and Windows Store sideload skipped.

**R2:** pre-admission range allocation, cache reader lease lifetime and fMP4 simultaneous source/output accounting are repaired at the inspected paths. This does not cap unmanaged native/frontend memory or settle the separate OpenExternal shared-cache, dual-thumbnail-surface and preview-payload-retention boundaries.

**F4:** #316 adds selected-volume descriptor pinning, root-relative staging operations and orderly descriptor lifecycle. Its regression tests are present but unexecuted; classify it as source-reviewed and CI-unverified.

**Scope:** the RAM-budget HOLD remains active pending the owner's keep-or-split decision. The #316 change is identified in the source log as a Phase A mount-volume defect fix and adds no RAM-budget call site.

The next exact source commit is #317, eeb4f5a20083a260d58dfc63eefd715f7600ca86. At the end of #316, 206 of 522 PR #2 commits remain unaudited.

---

## Pinned-staging lifecycle closure, cache-location exclusion and remaining RAM call sites — commits 317–324

This batch finishes the F4 descriptor-root lifecycle tests, records the owner's decision to retain RAM-budget work in PR #2, adds T3 cache-location exclusions, adds Telegram upload-side memory admission, and addresses a macOS-only ImageIO preview failure exposed by the first real darwin CI run.

### F4 child-root identity and lifecycle (#317–319)

#317 closes a construction-time split between the pinned staging descriptor and the absolute display/recovery path. After opening the child through the pinned parent root, mountscratch.NewStore compares the opened directory identity with the absolute path using os.SameFile, rejects symlink/non-directory/missing/replaced paths, and closes the handle on failure. This supplements #316's root-relative component checks: active I/O was already descriptor-rooted, but journal/recovery metadata must not name a different directory.

#318 adds a Unicode/multi-component path and concurrency test. It also enables startup AccountExisting against an already populated pinned root, then has 24 goroutines create Unicode-named staging files concurrently. Its source log inventories root replacement, symlinks, long paths, concurrent operations, close lifecycle, legacy recovery and the second production mountscratch caller (backend/mountdav/resume.go), which remains path-based under a private temporary directory with Server.Stop cleanup.

#319 adds the missing lifecycle assertion: an admitted Move is blocked in its remote commit, Coordinator.Close begins and stops accepting new work, but the staging root remains usable while Active is still one. Once the Move completes, Close returns and later staging operations receive mountscratch.ErrClosed. This validates Drain-before-Close rather than merely proving that Close eventually releases the descriptor.

The three F4 code commits are covered by run 48142270317 on #319. The source log records the Go/frontend, targeted race, static/vulnerability, generated bindings, Browser, Android, Linux and Windows jobs as successful. The first agent poll lists iOS, WebKit and macOS cancelled, with Windows Store sideload skipped. Reviewer follow-up #323 reports the iOS build succeeded on rerun, Wails darwin/arm64 failed on a Mac-only image preview test, WebKit remained cancelled, and Windows Store sideload remained skipped. Thus the executed Go/race and named desktop/mobile jobs were successful, but the overall run exposed a real macOS defect. Direct Actions run retrieval returned 404 in this audit; results are attributed to source artifacts.

### Owner scope decision (#320)

#320 records the owner's explicit decision that the RAM-budget feature stays in PR #2. The previous reviewer HOLD is lifted. The implementation is instructed to finish the remaining inventoried call sites with a regression test for each, keep the inventory current, and not split or revert the accepted work. This is a scope decision only; it changes no source code or PR state.

### T3 custom-cache path exclusions (#321)

#321 extends cache-location validation beyond persistent-data overlap. datadir.DefaultCachePath computes the canonical OS-default cache path without creating it. cachePathIsWithin uses filepath.Rel and filepath.IsLocal to detect equal/descendant relationships without false positives from sibling names sharing a string prefix. Cache selection rejects a selected base inside the default cache tree.

When selecting a custom cache while a TDrive mount is active, the app snapshots the controller's current mount location (and Windows drive root) and rejects a selected base or its TDrive child inside that path. Linux's connector resolves the actual GVFS FUSE directory from an exact DAV host/port GMountSpec under $XDG_RUNTIME_DIR/gvfs, with ~/.gvfs as a legacy fallback. The filesystem path remains internal: mountView maps an absolute Linux location back to the friendly label before crossing the WebView boundary.

Tests cover default-cache nesting, active mount root/descendants, component-aware comparison, exact Linux host/port matching, runtime/legacy GVFS paths, ambiguous/symlinked entries and the mount-view privacy boundary. The commit is [skip ci]; the source log says tests are authored but not run locally and calls for real-device checks on Windows, Linux and macOS.

Two residual concerns are visible from the code:
1. If Linux GVFS discovery finds ambiguous or symlinked entries, linuxGVFSMountPath returns an empty string, the connector falls back to a friendly non-path label, and cache validation skips non-absolute labels. When an actual selectable GVFS directory exists but cannot be uniquely resolved, active-mount exclusion can therefore be bypassed; this should fail closed or resolve an authoritative path.
2. SelectCacheLocation takes a controller status snapshot but does not hold the mount lifecycle gate across validation and preference save. A concurrent mount transition is not covered by the new tests and could make the snapshot stale.

These are audit risks, not confirmed exploit demonstrations. Also note the logged limitation: if the Linux GVFS FUSE path is genuinely absent, there is no ordinary POSIX directory for the native folder picker to select, and the friendly label is retained.

### gotd multipart upload working-set admission (#322)

After the owner approves keeping RAM-budget work in this PR, #322 adds an upload-side reservation. sendFileWithThumbnail reserves before starting gotd's uploader and holds the charge through the source and optional thumbnail upload. The estimate is based on the pinned gotd v0.145.1 dependency and the maximum part size: three parts for a small upload (part buffer, ResetN scratch and serialized RPC payload), or (3*UploadThreads + 2) parts for large/unknown-size files or large thumbnails (producer/queue/worker buffers plus scratch and per-RPC serialized payloads). All concurrent sends contend on ProcessBudget. The existing uploadPartSlots semaphore remains a distinct cap on simultaneous RPCs.

Four isolated-Budget tests cover estimate arithmetic, refusal before the uploader starts, cancellation while waiting and idempotent release. The source log says no local tests/gofmt ran because Go 1.23.2 is below the required Go 1.26.11. The commit is [skip ci]. The estimate covers Go/gotd-managed buffers, not Telegram transport internals, kernel buffers or process RSS.

### macOS ImageIO sampled-decode defect and correction (#323–324)

Reviewer note #323 records the first real darwin/arm64 execution of TestOpenImageSamples50MegapixelJPEG. The 6144×8192 grayscale JPEG should produce a 1200×1600 preview, but OpenImage returned no preview because the Go admission gate reserved the full 50 MP RGBA source (201,326,592 bytes). ImageIO can decode-time downsample JPEG/HEIC/HEIF; Linux and Windows builds cannot run this darwin+cgo-specific integration test. Reviewer rerun recorded iOS success, macOS failure on job 147775804687, WebKit cancelled and Windows Store sideload skipped. The source reviewer artifact is the evidence; direct Actions retrieval returned 404.

#324 changes the Apple metadata bridge to return whether a source format supports ImageIO decode-time sampling. JPEG, HEIC and HEIF are marked sampled; Android and portable implementations return false and retain the conservative full-source reservation. For sampled formats, reserveLocalPixelSurface charges three output-sized RGBA surfaces plus 16 MiB of native-encoder/Go-copy working allowance. For 6144×8192 at max edge 1600, that is 39,817,216 bytes. Other formats retain full-source pixel reservation and the 200 MP native source limit.

The code adds an isolated-Budget formula/release test and an Apple-only test for the sampled metadata flag. The existing 50 MP integration test is left unchanged. The commit deliberately triggers CI, but this audit found zero commit-associated workflow runs, zero check runs and zero status entries; GitHub status remained pending. The local Go version also cannot execute the repository's Go 1.26.11 tests.

A remaining estimate limitation is visible in local_apple.c: TDRIVE_MAX_ENCODED is checked only after CGImageDestinationFinalize completes. The mutable CFData may therefore grow beyond 8 MiB before the function rejects the result. The 16 MiB encode/copy allowance assumes a bounded CFData output but does not enforce that upper bound during encoding. Native decoder/allocator internals are estimates, not an RSS hard cap.

### Combined assessment after commit 324

**F4:** root identity, Unicode/concurrent root access and Drain-before-Close behavior are now covered by tests and the #319 Go/race CI record. Windows rename tests skip by design; actual removable-volume/device checks remain important.

**T3:** default-cache and active-mount path exclusions are implemented. Linux GVFS ambiguity/symlink fallback and the unguarded mount-status snapshot are potential fail-open/concurrency gaps to resolve or explicitly accept before treating active-mount exclusion as complete.

**R2:** the owner elected to keep this work in PR #2. #322 adds gotd upload part admission with tests. #324 narrows ImageIO sampled-format reservations to match decode-time thumbnail dimensions, but its Mac CI gate is still pending in the available status data and the output-size check is not an allocation-time hard cap.

**CI:** run 48142270317 on #319 records the named Go/race/Linux/Windows/Android/static/browser/bindings jobs passing; iOS passed on reviewer rerun, the Darwin ImageIO integration failed, WebKit was cancelled and Windows Store sideload skipped. #324's intended validation has no visible run/check attached in this audit.

The next exact source commit is #325, 0a9574837946841f8b8dd71fc92855b70558aef4. At the end of #324, 198 of the 522 PR #2 commits remain unaudited.

### Upload compile correction (#325–326)

#322 introduced `err` with `reservation, err := g.reserveUploadPartWorkingSet(...)` at the start of `sendFileWithThumbnail`, but retained a later `var err error` in the same function block. The resulting redeclaration made the package fail to compile. #325 removes only that redundant declaration; upload admission, reservation lifetime and the upload/thumbnail flow are otherwise unchanged. #326 adds the source CI note explaining the parent-head failure in run 48157775420 (Windows, Android and targeted race). The reviewer log later reports run 48159078979 at #325 without the same compiler error and with Android/Windows/Linux build lanes successful, but that run is not green because Linux tests/frontend and targeted race exposed the independent path-display defect in #327. The commit-specific check/status API currently has zero checks and pending status; no clean CI pass is claimed for the compile fix.

### Linux mount-view regression and correction (#327–332)

#327 records the failure of `TestAppMountDrivePinsResolvedActiveDrive`: the test expected `/safe/mount`, but `mountView` returned the user-facing label. The #321 redaction branch had treated every absolute Linux `Status.Location` as a GVFS implementation path. The fix in #328 adds `isLinuxGVFSMountPath` and changes the redaction predicate to recognise the conventional `/run/user/<uid>/gvfs` component tree or the legacy `$HOME/.gvfs` tree. It cleans absolute paths before checking components and uses `filepath.Rel` for the legacy-root boundary. Ordinary absolute mount paths remain intact. The raw controller status remains available to `SelectCacheLocation`; the change only governs what is copied into `MountView.Location`.

The new helper test initially omitted `path/filepath`; #329 adds that import. #330 removes an extra blank line only. #331 adds long nested Unicode legacy paths, empty input, a runtime path outside GVFS and a normalized traversal-out case. The original ordinary-path and GVFS-redaction tests remain unchanged. #332 records that the four code/test commits (#328–331) constitute the next CI batch and that run 48161838268 was created by the fourth commit.

**Independent edge-case finding at #332:** the Linux connector's `linuxGVFSMountPath` derives its root from `$XDG_RUNTIME_DIR/gvfs` when that environment variable is set, with `$HOME/.gvfs` as its legacy fallback. The new view helper does not read `XDG_RUNTIME_DIR`; it only recognises the conventional `/run/user/<uid>/gvfs` path and `$HOME/.gvfs`. A valid GVFS mount below a custom absolute runtime root therefore fails the predicate and may be exposed in `MountView.Location`. The path includes the GVFS mount-spec directory name and local mount layout; no authentication token exposure is established. The cache-location validator still consumes raw controller status, so this finding does not itself bypass the active-mount cache exclusion. The helper's tests do not exercise a custom runtime root. Treat the display/privacy fix as **partially resolved** until this environment case is handled.

### Combined assessment after commit 332

**Upload/R2:** the duplicate declaration introduced by the #322 reservation integration is removed. The source-reported #325 CI run proceeded past the affected builds, but its Linux test and race lanes failed on an unrelated mount-view expectation. No current commit check-run result establishes a clean validation.

**T3 cache-selection/display:** #328–331 repair the over-broad hiding of ordinary Linux mount paths and add meaningful boundary coverage. The configured-`XDG_RUNTIME_DIR` redaction gap remains, along with the two #321 findings: ambiguous/symlink GVFS discovery can fall back to a non-path label that validation skips, and cache selection snapshots mount status without holding a lifecycle gate through validation/save. These are audit risks, not confirmed exploit reproductions.

**CI:** run 48159078979 on #325 is described by the source reviewer log: Android, Browser contracts, Windows Wails, bindings, static/vulnerability analysis and Linux Wails succeeded; Tests/frontend and targeted race failed; Darwin/iOS/WebKit/Store legs were cancelled or skipped. Run 48161838268 was created on #331; the #332 source log snapshots the main Linux/Windows/Android lanes as in progress and iOS/Darwin/WebKit queued. The current GitHub API returns no check runs/statuses for #331 and pending status; direct retrieval of the run object returns 404. It remains unverified.

The next exact source commit is #333, 91154abea0757e8a14b99b4bfdf52aea4bb05330. At the end of #332, 190 of the 522 PR #2 commits remain unaudited.

### Linux GVFS mount-view compatibility closure (#333–337)

#333 closes the status of run 48161838268, which tested #331: the run ended cancelled after the branch advanced to #332. Generated bindings succeeded; all test, race, static-analysis, Linux Wails, Browser, Windows, Android, Darwin, iOS and WebKit legs were cancelled or not run. Thus the earlier path-display change had no test verification from that run.

#334 corrects the #328 helper's hard-coded runtime root. isLinuxGVFSMountPath now checks configured absolute $XDG_RUNTIME_DIR/gvfs and legacy $HOME/.gvfs using filepath.Rel component boundaries. #335 explicitly covers legacy fallback when XDG_RUNTIME_DIR is unset or relative. #336 restores canonical /run/user/<numeric-uid>/gvfs recognition as an additional compatibility case while retaining the custom root. #337 tests the real mountView projection: a custom GVFS path becomes the friendly label, while an ordinary gvfs-other path remains visible.

The prior #332 custom-runtime display gap is therefore corrected in the inspected source. The classifier is lexical rather than a filesystem-identity check and intentionally recognizes the conventional canonical root even when a custom runtime root is also configured. This can redact a deliberately chosen ordinary path under that canonical directory; the behavior is a narrow display classification, not cache selection logic.

No run is visible for #337 in this audit: commit workflow lookup returns no runs, check-runs are zero and combined status is pending. The #333 run cancellation does not test the code in #334–337.

### Unavailable-volume cache reset (#338)

#338 changes the Settings Storage view so Use default is visible if a saved cache base is present or a startup cache-location issue is present. This handles the case where getCacheLocation rejects because a selected removable volume disappeared and the UI cannot retrieve the base. The updated DOM test simulates that rejected lookup, confirms the issue warning and Unavailable path, clicks Use default, and checks that the API was called and the restart-needed message rendered. The path does not appear when the default cache is active and no issue exists. It still depends on a startup issue being supplied; a generic lookup failure with no issue is not covered.

### Mount-write recovery ordering and cache cleanup journal (#339–340)

#339 adds TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery. It creates an old selected cache with a staged mount write, schedules cleanup after selecting a new active cache, and checks that repeated startup cleanup attempts continue to return errPendingMountStaging while preserving the cleanup journal, keeping Attempts at zero, retaining the old staging root in PendingCacheStagingRoots, and leaving the staged file intact. After a simulated recovery removes the staged file and empty directories, the next cleanup removes the old cache and its journal.

#340 adds the matching production rule to cleanupPendingCacheLocations: when preserveMountStaging is true and removePendingCacheTree returns errPendingMountStaging, preserve the journal record and do not increment the generic retry counter. This avoids dropping the cleanup record after five attempts while the mount-write recovery journal still needs the old staging path. The after-logout path remains distinct because it calls cleanup with preserveMountStaging=false once the durable recovery journal has been removed.

**High-priority test-suite regression in #339:** the same commit that adds the recovery test makes a much larger unexplained deletion from backend/datadir/datadir_test.go. The GitHub diff reports 71 additions and 982 deletions. A direct parent/child comparison shows the file shrinks from 90,015 to 60,031 bytes and from 2,595 to 1,684 lines. Its Test* function inventory falls from 82 to 48: 35 pre-existing tests are absent and one new test is added, for a net loss of 34. The removed tests covered outside-cache path rejection, cache-temp creation/removal, volume-marker validation, symlink and replacement defenses, cache override semantics, unavailable-cache fail-closed behavior and cleanup resilience. The commit message does not discuss these deletions, and the inspected change does not explain or relocate them. This is an unexplained test-file truncation/coverage regression. It does not by itself prove that corresponding production functions were deleted, but it substantially reduces protection against regressions in the custom-cache security boundary. The full removed-function inventory is preserved in the #339 ledger entry.

### Combined assessment after commit 340

**GVFS privacy:** the custom XDG_RUNTIME_DIR gap identified at #332 is corrected through #334–337. Conventional and legacy roots remain recognised, and tests cover custom-root redaction at the MountView boundary. CI verification remains absent.

**User recovery:** #338 fixes the case where the selected cache volume is unavailable and the Settings view hid the reset action. The UI test covers the failed lookup and successful reset request, but has not been executed here.

**Mount staging cleanup:** #339–340 implement the ordering invariant: do not delete an old cache or discard its cleanup-journal record while mount-write staging still needs recovery. The new test exercises repeated deferral and eventual cleanup. However, the unrelated test deletion in #339 is a high-priority blocker for confidence in the change and must be explained or restored.

**CI/toolchain:** run 48161838268 is cancelled and supplies only a generated-bindings success. #337 has no attached checks/status; #338–340 are skipped. No Go or frontend tests were run locally. The source requires Go 1.26.11 while the available toolchain is 1.23.2.

The next exact source commit is #341, f845e81bc37a04dbeddae46918d1f77336a6871d. At the end of #340, 182 of the 522 PR #2 commits remain unaudited.

### Runtime cache-volume reset and locale fallback (#341)

#341 completes the Settings recovery path begun in #338. The **Use default** row is now shown when a selected base exists, a startup cache-location issue exists, or the live cache-location lookup has an error. Its new DOM test covers the runtime-only error case: `getCacheLocation` rejects, `getCacheLocationStartupIssue` resolves empty, and the user can still reset the cache to the OS default. The test checks the error, Unavailable path, reset API call and restart status.

The same commit replaces 11 malformed/replacement-character translations with English fallback strings across fa/he/ja/ko/pl/uk. This removes mojibake but leaves those keys in English rather than supplying corrected translations. The commit does not add a translation-specific test.

### Owner cadence and CI workflow policy (#342, #344, #347)

These review-only commits record three operational constraints: make a progress commit at least every 10 minutes while working; batch code changes so there is at most one CI-triggering push per 10-minute window; and never use `[skip ci]` for code. #344 adds the instruction to keep working on independent tasks while CI is running rather than waiting idle. These are owner workflow rules, not product behavior changes.

### Accidental source truncation, restoration and CI closeout (#343–346)

#343 documents the true #339 failure mode. The test file contained the literal truncation output: line 1683 ended at `base := fil`, and line 1684 contained `...[32751 more characters cut]`. This made the Go test package syntactically invalid; run 48171067920 on #341 is reported to have failed Tests/frontend, targeted race, static analysis, Linux and Windows build lanes at the parse error. The source reviewer also found a second truncation in `.review/AGENT-LOG.md`, whose RAM-budget section stopped mid-sentence and contained `...[29398 more characters cut]`. Earlier [skip ci] code/test commits had prevented this from being discovered by CI.

#345 repairs the damage:
- The large `backend/datadir/datadir_test.go` is restored to the complete 90,015-byte blob (`bd245fdd`), with the prior 82 Test* functions and no truncation marker.
- The intended new recovery regression is moved to a dedicated 2,808-byte file, `backend/datadir/cache_cleanup_recovery_test.go`. It retains `TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery` and verifies that repeated cleanup attempts preserve the journal and old staging root while a staged file exists; after simulated recovery removes the staging file, the old cache and journal can be cleaned.
- `.review/AGENT-LOG.md` is restored byte-for-byte to the complete 84,082-byte checkpoint at `5394bfb7`. Subsequent records are preserved in the new `.review/AGENT-LOG-RECOVERED.md` companion (37 lines), rather than being lost with the old cut-off append.

Parent/child tree inspection confirms that #344 had the truncated test blob and no recovery-test file, while #345 has the original test blob and new focused test file. The commit-details/compare files listing surfaced only the new recovered-log companion, so the restoration conclusion is based on exact tree entries and blob reads at the #345 SHA.

#346 records reviewer-reported run 48176650493 on #345 as **all 11 jobs green**, including Tests/frontend, targeted race, static analysis, generated bindings, Browser contracts, Linux, Windows, Android, iOS, Darwin/arm64 and WebKit. This is the first reviewer-reported complete macOS coverage on this PR. Direct workflow/check API queries in this audit could not retrieve that run (zero check-runs, pending status); treat the green outcome as source-reviewer evidence rather than an independently read Actions result.

### Additional process reminder (#347)

#347 repeats the owner's 10-minute commit cadence, 10-minute interval between CI-triggering code pushes, no `[skip ci]` on code, and instruction to continue parallel work during CI. No product code or test changes.

### Concurrent memory-budget coverage (#348)

#348 broadens the process-wide working-set budget to previously unreserved buffers:

**Random-access TDE1 decryption.** The decryptor retains the shared process budget. Open-time final-chunk authentication reserves the exact ciphertext/tag length before storage access; each `ReadAt` reserves one reusable maximum 64 KiB + 16-byte chunk buffer before storage I/O. Clones share the budget pointer. Added tests cover denied final-chunk reservation, denied read-chunk reservation before storage access, and cancellation while waiting.

**Mount-write staging.** Plaintext staging reserves its 256 KiB copy buffer before reading. Encrypted staging reserves two TDE1 chunk surfaces (131,104 bytes total) before `EncryptStream` reads the source. Staged-file hash verification reserves a 256 KiB buffer before scanning. Three tests verify the plaintext, encrypted and hash paths refuse admission before the relevant read.

**Resumable downloads.** Each worker reserves its 1 MiB range-read buffer before allocation and holds it for that worker's loop. Checkpoint-block revalidation reserves one 1 MiB buffer for its verification pass. Three tests verify refusal before allocation, release after use and cancellation while waiting.

**Desktop posters and local previews.** The public `GenerateVideoPoster` wrapper already holds the single `localDecodeSlot`; the new `generateLocalUnderSlot` helper reuses the local image pipeline without trying to reacquire that semaphore. mpv's poster frame remains on disk and is opened as a regular file with an Lstat/opened-file identity check. The local decoder checks source size and reserves the pixel/working set before it reads/copies or decodes the frame. Tests cover skipping empty/non-regular entries, JPEG output and oversized-frame rejection before reading.

Three architecture documents describe the new reservation boundaries. The tests are present in crypto, mountwrite, resumable-download and desktop-poster packages, but they were not run locally.

**Caveat:** `verifyOpenedStagedFile` reserves with `context.Background()` because `DiskStagingStore.Open` has no context parameter. If the budget is temporarily occupied, this operation waits for release but the caller cannot cancel that wait. This is an API-level cancellation limitation; no deadlock was reproduced. The process budget also remains an admission limit for TDrive-managed buffers, not an OS/RSS hard cap: mpv, WebView and native decoder/codec memory can use additional memory. The random-access reservation covers internal scratch, not the caller-owned destination slice.

### Combined assessment after commit 348

**Cache recovery:** the #339 truncation is repaired by #345. The 35 original regression tests are restored, the mount-staging cleanup test survives separately, and the main/recovered agent-log history is preserved. #346 records an all-green 11-job CI run, including macOS, but that CI result is sourced from reviewer notes because the run is not retrievable through the available Actions endpoints.

**Settings recovery:** #341 now exposes Use default for both startup issues and runtime errors. Eleven malformed locale values fall back to English.

**Memory budget:** #348 closes several concrete unreserved-buffer gaps and adds pre-admission/cancellation tests. The remaining noted boundary is uncancellable waiting in staged-file hash verification because Open has no context; external native/child-process memory remains outside the managed limit.

**CI/testing:** run 48171067920 on #341 failed on the truncated source test file; the file was restored in #345. Reviewer notes report all 11 jobs green on #345. #348 has zero check-runs and pending combined status at this audit; no test pass is claimed for the new memory-budget changes. No local Go/Vitest tests were run. Repository Go 1.26.11 is required; the available local toolchain is 1.23.2.

The next exact source commit is #349, 06c2f347001179a9a61b2d4012f6a86db456cb90. At the end of #348, 174 of the 522 PR #2 commits remain unaudited.







### Agent-session operating rules and rolling handover (#349, #353)

#349 introduces reviewer-owned START-HERE and PROMPT files and refreshes DIRECTIVE. The standing rules replace the older one-CI-run-per-four-code-commits policy: every code commit must trigger CI, code must never carry [skip ci], CI-triggering code pushes are limited to one per 10-minute interval, and independent work should continue while CI runs. START-HERE also makes defect findings highest priority, uses real UTC timestamps and SHAs, prohibits force-push and PR-state operations by the agent, and keeps work on the designated PR #2 branch.

#353 tightens the process for abrupt session termination. Every push must include a short rolling AGENT-LOG state entry; the next session reconstructs what was done from that entry, git history and CI rather than assuming a clean stop. It makes AGENTS.md and CONTRIBUTING.md binding: read them at session start, revisit the task-specific architecture guide before each new item, check generated-file and verification instructions before every code push, and re-read the guide periodically. These are process safeguards, not product behavior or proof that the memory-budget work is complete.

### R1/R2 status report and run 333 (#350)

#350 records run 48247400632 on #348 as 11 executed jobs green, with Windows Store sideload skipped by workflow configuration. It reports R1 and the major R2 surfaces (aggregate range cache, direct image decode, fMP4, thumbnail decode, random-access decryptor, resumable downloads and mount staging) implemented and green on that head. R3 remains partial at this point: the explicit parallel stress test and consolidated active-limit/mobile/unknown-RAM bug hunt are still outstanding. The run ledger is in the source AGENT-LOG; this audit's direct commit-specific Actions lookup did not retrieve the run, so the CI result remains attributed to that log.

### Deterministic reservation stress test and its own deadlock (#351, #354–356)

#351 replaces a scheduler-timing sleep with a deterministic barrier in TestBudgetStressReservationsNeverExceedLimit. It starts 96 workers, each reserving 16 bytes from an isolated 256-byte budget four times. The first 16 reservations are held simultaneously, so the test can assert that current and peak usage equal the full 256-byte limit before releasing the barrier. It then expects every worker to finish, peak usage to stay within the limit and final usage to return to zero.

The first implementation has a test-harness defect, not a demonstrated production-budget defect. Each worker sends one first-reservation notification at j == 0. The coordinator consumes exactly the first 16 notifications before releasing the barrier and never reads the channel again. Once the first wave is released, later workers obtain reservations and send their own first-reservation notifications. Because the channel buffer has only 16 slots, it eventually fills. A blocked sender still holds its 16-byte reservation, so it cannot release capacity; enough blocked senders can prevent the remaining reservations from progressing and leave the WaitGroup blocked indefinitely. Run 48255519885 on #351 reproduced the resulting 600.108-second Go-test timeout. The source reviewer records the goroutine dump at the send and WaitGroup lines.

#354 correctly classifies this as D-R3-1 and puts it ahead of the Phase R queue. #356 fixes the test by sizing the notification channel to all 96 workers (one send per worker at most) and placing the post-release WaitGroup wait behind a 10-second timeout. The coordinator still consumes the initial 16 notices and asserts the exact full-budget state before closing the release channel. The deferred sync.Once release remains in place for early exits. Inspection of the exact #356 test and budget implementation shows that the production Budget code is unchanged; reservations are still admitted under the Budget mutex only when they fit the remaining capacity.

The follow-up reviewer record (#358) closes D-R3-1 and reports run 48265819750 passed Tests/frontend, targeted race and WebKit media contracts; the earlier WebKit biometric reload timeout did not recur. Android, Windows, static, bindings and Browser contracts were also reported passing. Linux was still running and iOS/Darwin/arm64 were waiting for a Mac runner at that record. Direct Actions/check lookups for #356 in this audit returned no run/check entries and pending combined status, so the partial CI success is attributed to #358's reviewer record, not represented as independently fetched Actions evidence. No local Go tests or gofmt were run.

### ProcessBudget synctest caller inventory (#352)

#352 records a focused call-path audit across memorylimit, upload concurrency/control, mountDAV lock-upload fakes, backup rendition, auth startup, random-access decryptor, resumable downloads and mount staging. The source log concludes that current synctest test cases either create isolated NewBudget instances inside the bubble or use fakes that do not enter the production ProcessBudget-backed paths. It found no current case where a synctest bubble calls into the process-wide budget or signals it from an external goroutine. This is a scoped observation about the tests inspected at that point, not a guarantee for future tests; new synctest coverage that exercises staging, media, gotd or other ProcessBudget call sites should repeat the ownership audit.

### Combined assessment after commit 356

**Session/process controls:** #349 and #353 improve session recovery and make project architecture and verification guidance binding. They do not change the runtime memory-control implementation.

**R3 stress test:** #351 supplies the intended deterministic concurrent reservation test but its notification channel deadlocks after the initial wave. #354 identifies the defect, and #356 fixes the capacity and adds a bounded wait. The reviewer later records the specific Go, race and WebKit jobs green on #356. This is a repaired test-harness defect, not a production memory-budget defect evidenced by this batch.

**Phase R status:** #350 reports R1 and the major R2 guard surfaces implemented and green at #348. The explicit R3 stress test is now repaired, and the current synctest caller audit found no process-budget cross-bubble signalling. However, the active-limit/cancellation audit and the broader Phase R bug hunt remain incomplete in the source log. Do not mark Phase R complete based on #349–356.

**CI/testing:** run 48255519885 failed Tests/frontend due to the #351 deadlock and had one WebKit biometric reload timeout; the rest of the completed jobs in the reviewer ledger passed and Windows Store sideload was skipped. Run 48265819750 is reviewer-reported as passing Tests/frontend, race and WebKit after #356, plus several other jobs, but was not a complete platform matrix at the time of the note. The workflow/check API queries in this audit did not independently retrieve the #356 run. No local Go tests or gofmt were run.

The next exact source commit is #357, 641f426e9f0bf4ff3c87bb976d4759f03aa01810. At the end of #356, 166 of the 522 PR #2 commits remain unaudited.


### D-R3-1 verification and next Phase R work (#357–358)

#357 records the repaired stress-test head and leaves active-limit/cancellation tracing as the next item. #358 closes D-R3-1 on reviewer-reported run 48265819750: Tests/frontend, race detection and WebKit passed; Android, Windows, static, bindings and Browser also passed. Linux was still running and iOS/Darwin/arm64 were waiting for a Mac runner. The earlier WebKit biometric reload timeout did not recur. This is targeted CI evidence, not a complete all-platform run.

### External Telegram/channel image preview fallback (#359–360)

The external media path was a distinct caller from the projected-file viewer. Before #359, OpenExternal directly admitted the original image and returned an error if the pixel limit or ProcessBudget reservation could not accept it; it did not try the bounded viewer preview.

#359 routes external images through the shared admitViewerImage(ctx, session, true) helper. That helper keeps an original when its metadata and decoded pixel surface can be admitted. When the original is too large or the memory reservation cannot fit, it can produce a JPEG preview bounded to a 1600-pixel maximum edge and 4 MiB compressed output, reserve the preview's decoded pixel surface, and publish only those preview bytes through the view session. Cancellation, malformed images and errors other than the two explicitly handled admission failures continue to fail the open. The logical file metadata and identity remain original, so the preview substitution does not rewrite the source file. OpenResult.ImagePreview communicates the substitution to the frontend.

The frontend now stores the imagePreview flag with the open session and shows a localized “Resized preview” status note only when the backend actually substituted the bytes. A following ordinary image open resets the flag. The backend test forces the 64×48 JPEG above a 16-pixel original limit and verifies preview bytes, preserved original metadata, a held decoded-surface reservation and release on session close. The DOM test checks the visible note and its reset. The new message is supplied in 24 desktop locale catalogs.

One UX boundary remains: the file-viewer is opened as read-only source media, and the shared modal hides its Download button whenever readOnly is true. This commit communicates that the image is resized, but does not add a new in-modal action to retrieve original-quality bytes. Original source metadata remains available, and other source-level download flows may exist outside this modal; this audit does not assume that the original can be downloaded from the viewer itself.

Run 48269004944 is recorded in the source log as passing Tests/frontend, race, Browser, generated bindings, static analysis and Android. The Windows Wails lane failed in an unrelated mountfs timeout test while the changed media/nativeplayer packages reportedly passed. Linux was still running and WebKit/iOS/Darwin were queued. Direct run retrieval returned 404 in this audit; attribute these results to the source log.

### Native Windows seek-preview image decode budget (#361–362)

#361 adds a separate guard for the native seek overlay, rather than routing it through the normal browser-image admission helper. The Wails bridge rejects base64 strings above the encoded length corresponding to 8 MiB before calling DecodeString. The platform-neutral image path accepts JPEG/PNG only, reads DecodeConfig before image.Decode, caps source dimensions at 24 MP and the output overlay at 2048 px per side, then reserves the compressed bytes plus the source and destination 4-byte pixel surfaces from ProcessBudget. It validates that the full decode agrees with the preflight format and dimensions, scales and converts the output to BGRA for the Windows DIB path. Regression tests cover an exact working-set budget admission boundary and early rejection of an oversized base64 payload. The media-streaming architecture guide records the limits.

There are two remaining accounting boundaries in this particular path:
- The Wails bridge allocates the decoded compressed byte slice through base64.DecodeString before composeSeekThumbnailWithBudget performs TryReserve(len(data)). The 8 MiB cap bounds one request, but concurrent bridge requests may allocate several compressed buffers before admission. For strict reserve-before-allocation accounting, the bridge needs to pre-admit the decoded byte count or pass an already-held reservation into the composer.
- composeSeekThumbnailWithBudget returns the Go pixel buffer and releases its reservation on return. The Windows path then allocates a system-owned DIB and copies those pixels. The DIB and the brief Go-buffer/DIB overlap are outside that ProcessBudget reservation. This is bounded by the overlay dimensions and window-thread flow, but it is still a native-memory boundary rather than a fully charged process-budget allocation.

Run 48270779018 on #361 is recorded in the subsequent agent log as passing Tests/frontend, race, static analysis, bindings, Browser, Android, Linux and Windows. WebKit/iOS/Darwin were still queued at the capture time. The direct Actions API did not return the run; this is source-log evidence, not independently retrieved Actions evidence.

### Reviewer specification matrix and defect-first reset (#363)

#363 materially changes the remaining audit. It introduces a 63-row SPEC-MATRIX from two external issue specifications and PR-specific requirements, with the reviewer's initial counts: 26 tested, 10 implemented but untested, 16 partial, 9 missing and 2 contradictory. The status rule is that each row must become T (a test that fails without the change) or D (owner decision recorded) before READY. The directive adds:
- V, a structured pass through the matrix, prioritising data-loss/recovery requirements, then memory-budget gaps and measurements, then filesystem edge cases and remaining rows.
- X, an adversarial set of cache, storage, memory-concurrency, cancellation and path scenarios.

The reviewer also requires each “green” claim to cite the CI run ID for that exact commit, and asks the agent to inspect static-analysis output for gofmt after every Go push. This invalidates any tendency to carry forward an earlier head's green CI result as proof of a later code head.

Four new defects are made top priority:
1. D-R4-1: a new custom-cache root nested inside or containing the currently active custom cache could allow the old-cache cleanup journal to recursively remove active cache state.
2. D-R4-2: a previous cache volume that is offline can consume the five-attempt cleanup budget and lose its journal entry, leaving mount-staging data orphaned on that volume.
3. D-R4-3: gofmt is reported non-clean in five Go files: memorylimit/limit.go, datadir/cache_location.go, internal/app/cache_location.go, datadir/cache_cleanup.go and services/file/service.go.
4. D-R4-4: a waiter blocked in Budget.Reserve is woken by SetLimit and returns ErrReservationTooLarge if its request now exceeds the lowered limit. The reviewer's expected behavior is not to fail the active waiter merely because the effective limit changed; callers should be able to wait for a viable limit or downsize/retry according to an explicit policy.

The matrix separately records volatile RAM-disk staging as a contradiction to the requirement that recovery-critical state survive power loss; unresolved offline cache cleanup, free-space checks on RAM disks, plaintext clearing, measurements, large-file/constrained-memory runs, custom-limit boundary UI cases, the 70% transient-budget assertion, shutdown cancellation, reservation fairness, the visible preview-memory note, and manual Phase C scenarios. These remain review findings or open rows at this checkpoint, not all independently reproduced failures.

### D-R4-1 cache-root overlap protection (#364)

#364 adds two related protections. At selection time, it compares the candidate TDrive cache directory against the active custom TDrive cache directory and rejects parent/child overlap, while allowing the exact same active base. The comparison uses datadir.PathsOverlap, which first checks lexical containment and then compares existing filesystem directory identities, including junction/symlink aliases and suffixes below the last existing parent. At startup cleanup, the same relationship is checked before recursive removal; an overlapping journal record is retained without incrementing its retry counter so it can be cleaned after a later safe switch.

The new selection test covers a candidate inside the active custom cache, a selected base containing the active custom cache, and selecting the exact active base again. The cleanup test creates an outer previous-cache record and an active nested cache with a staged mount write, then asserts that both volume markers, the staged bytes and the zero-attempt journal record survive cleanup. CL-10 is upgraded from P to T in SPEC-MATRIX in the same commit.

The main algorithm addresses the data-loss scenario correctly at the source level, but this commit is **not build-valid**: it calls strings.EqualFold for Windows path comparison without importing strings. The following reviewer entry identifies undefined: strings at internal/app/cache_location.go:318 in run 48273784230; Tests/frontend, static analysis, Linux Wails and Android fail at compile time, and neither new D-R4-1 test runs on this head. The next code commit in the following batch adds the missing import. Consequently, CL-10's new T status is provisional until the corrected head compiles and both tests pass.

The reviewer also leaves open whether an alternative junction spelling of the exact same active root should be accepted. As written, exact path equality (case-insensitive on Windows) is permitted; an equivalent but differently spelled filesystem alias can take the general overlap rejection path. The tests do not explicitly exercise that junction/symlink spelling. Another low-risk reviewer note says an overlapping record is retained with a warning each startup but no user-visible notice; the reviewer accepts this for the PR and asks for it to be documented in the final PR body.

### Combined assessment after commit 364

**External image display:** #359 closes the external-image caller gap with reserved bounded-preview fallback and explicit UI labelling. The modal remains read-only and does not add an original-download control.

**Native preview memory:** #361 caps source and output pixels and charges Go decode surfaces, but compressed base64 bytes are allocated before ProcessBudget admission, and the subsequent native DIB allocation is outside that accounting.

**Cache data-loss risk:** #364 implements the correct parent/child overlap guard in both cache selection and startup cleanup, with focused regression tests and architecture documentation. However, the exact commit is compile-broken because of a missing strings import. Its tests are not yet evidence until run on the corrected head.

**Spec completion:** #363's matrix says only 26/63 rows initially had tested status; 37 remained U/P/M/C. D-R4-1 is only provisionally changed to T by #364. D-R4-2 offline-volume retention, D-R4-3 formatting, D-R4-4 limit-decrease waiter semantics and the wider V/X work remain open.

**CI/testing:** run 48269004944 on #359 and run 48270779018 on #361 are source-agent-log reports; neither run could be retrieved directly through the Actions API here. The next reviewer entry records run 48273784230 failing on #364 due to undefined strings. No local Go, Node/Vitest or gofmt execution was performed. Source requires Go 1.26.11; the available local toolchain remains 1.23.2.

The next exact source commit is #365, 896b8d727c21f8bd4bf6a7e5940b9b2cacd4c066. At the end of #364, 158 of the 522 PR #2 commits remain unaudited.


### D-R4-1 compile correction and exact-head closeout (#365–370)

#365 records that D-R4-1 is still pending verification on #364 and deliberately keeps CL-10 as P. #366 then identifies why: the overlap guard references strings.EqualFold without importing strings. The reviewer turns this into D-R4-5 and strengthens the evidence gate: after a Go code push, both Tests/frontend and Static/vulnerability analysis must pass on that exact head before more code is pushed. The static job compiles every package; an earlier head's green run is not valid evidence for the new SHA.

#367 adds the missing strings import only. #368 records the required exact-head gate. Reviewer commit #369 closes D-R4-5 and D-R4-1 based on run 48275836171 on d5e00c0. The run's Tests/frontend and Static/vulnerability jobs passed, and the Go test output included both internal/app and backend/datadir packages, containing TestValidateCacheBaseRejectsOverlapWithCurrentCustomCache and TestCleanupPendingCacheLocationsPreservesActiveNestedCache. Thus the original active-cache parent/child logic compiled and its two new regressions passed. CL-10 can advance from P to T for those tested cases.

That initial closeout did not eliminate every platform edge. Run 48275836171 subsequently showed a Windows-only failure in the “same current cache remains selectable” subtest. The path returned by EvalSymlinks used a DOS 8.3 short-name spelling while the saved active cache preference retained the long spelling; string equality and EqualFold could not recognise that the paths were the same directory object. The same run also exposed an unrelated macOS fixture problem: the external-image preview regression set the shared budget to 8 MiB, but the native ImageIO sampled decoder reserves a fixed 16 MiB encoded buffer. These are distinct from the original undefined-strings compile error.

### Windows filesystem identity and macOS fixture correction (#371–372)

#371 makes two small, separate corrections:
- For active-cache equality, after normalized string/case-folded comparisons fail, the code stats active.Base and compares that FileInfo with the already-open selected-root handle's FileInfo using os.SameFile. If they are the same filesystem object, exact active-root reselection is permitted; if they are distinct, the existing parent/child overlap guard still rejects the conflicting target. This handles Windows short-name/long-name spellings without weakening the overlap check for distinct roots.
- The external-image fallback test now sets the process-budget limit to previousUsed + 32 MiB rather than a fixed 8 MiB. This allows the native sampled ImageIO decoder's fixed 16 MiB working reservation plus the preview surface; production preview admission behavior is unchanged.

The following run ledger (#373) reports run **48280084965** on this exact #371 SHA: Tests/frontend, static/vulnerability, targeted race, generated bindings, Browser contracts, Android, Linux Wails, Windows Wails and macOS Wails all passed. It specifically records the exact-active-cache Windows regression passing and the adjusted external-image preview test passing in macOS native cache/auth/media tests. WebKit and iOS were still queued, and Windows Store sideload was skipped. The GitHub workflow-run and jobs API calls in this audit returned empty/404, so those outcomes are attributed to the source agent-log and #373 run ledger, not independently retrieved job objects. Do not call this a complete platform matrix pass.

#372 is a log-only handover. It states that a D-R4-2 test-only patch was prepared but not yet pushed: repeatedly run cleanup while the old volume is unavailable, retain the zero-attempt journal record and mount-staging bytes for six offline starts, recover them after remount, and preserve the existing five-attempt expiry for permanent invalid-root failures. The production cleanup fix and matrix/architecture update are intentionally still separate and unpushed at #372.

### Combined assessment after commit 372

**D-R4-1 / CL-10:** The missing-import compile defect is corrected by #367 and the original parent/child regression tests pass in run 48275836171. A Windows short-name identity issue found in that run is fixed by #371 with os.SameFile. Run 48280084965 then reports the Windows same-active-cache test passing on #371. CL-10's tested status is justified for the covered lexical nesting and exact active-root identity cases; the broader matrix/V/X requirements remain open.

**External image preview test:** The macOS failure on #367's run was caused by an undersized test budget (8 MiB versus the decoder's fixed 16 MiB encoded reservation), not by the preview implementation refusing a valid preview. #371 changes the test allowance to 32 MiB above currently used memory; the #373 ledger reports the macOS regression passing. The earlier code-level observation still applies: the test's increase is test-only.

**D-R4-2:** Not fixed in this batch. #372 only hands over a prepared test-first patch. At this checkpoint, the offline-volume journal-loss defect remains open; no claim that cleanup now retains the record.

**D-R4-3 / D-R4-4:** The five-file gofmt gap and limit-decrease waiter behavior remain in the reviewer queue. They have not been addressed by #365–372.

**CI/testing:** run 48275836171 on #367 is reviewer-reported as passing Tests/frontend and Static/vulnerability and as running the two D-R4-1 tests; its Windows and macOS platform jobs found the follow-on issues described above. Run 48280084965 on #371 is recorded in #372/#373 as passing core tests, static, race and all listed native build jobs except queued WebKit/iOS and skipped Windows Store. Direct Actions retrieval was empty/404 in this audit. No local Go/Node tests or gofmt were run; the source's required Go toolchain remains 1.26.11 versus the available local Go 1.23.2.

The next exact source commit is #373, 05637594fade54eccbf59718ec6158923546a1f9. At the end of #372, 150 of the 522 PR #2 commits remain unaudited.


### D-R4-2 offline cache-volume cleanup preservation (#373–378)

The test-first sequence is well isolated. #374 changes the missing-base contract to preserve one cleanup journal record at zero attempts, then exercises six offline cleanup passes, retained staged bytes, remount rediscovery through PendingCacheStagingRoots, and a subsequent staging deferral. It also changes the retry-expiry fixture so a permanently invalid cache child remains independently subject to the five-attempt bound. #377 records the expected red on the unfixed test head: the two offline tests fail in the main Go test suite and race suite, with Linux, Windows and macOS native cache/media tests reporting the same defect. The permanent-invalid-root expiry test passes, helping distinguish the two conditions.

#376 adds errUnavailableCacheCleanupBase and only wraps os.ErrNotExist from os.OpenRoot(target.Base). cleanupPendingCacheLocations preserves that record without incrementing Attempts and emits one warning per cleanup pass. Marker failures, unsafe children and other errors continue through the normal bounded retry logic. This is materially safer than treating every os.ErrNotExist anywhere below the root as a deferrable offline volume, because an absent marker or missing TDrive child must not be silently exempted. The architecture note explains that persistent mount staging must remain discoverable until the old volume returns.

#378 records run 48284494808 on the exact #376 head. The source agent log reports Tests/frontend including backend/datadir, Static/vulnerability, targeted race, Linux and Windows Wails, Android, generated bindings and Browser passing. macOS and iOS were still running and WebKit queued at the recorded snapshot. The matrix marks CL-14 and CL-15 T, but CL-15 is explicitly a narrow verification: staged bytes survive and the old staging root is discoverable after remount. It is not a full replay through the mount coordinator.

**Residual edge:** the regression simulates a missing volume by renaming the base directory away. An actual unmounted filesystem can leave the mount-point directory visible on the host filesystem. If OpenRoot opens that underlying directory, the failure may happen later during marker validation and would follow the bounded retry branch rather than the offline-base sentinel. This topology was not covered by the test; it should be treated as an open verification gap, not a confirmed universal defect. A permanently deleted path is also retained indefinitely by the new special case unless an operator restores that path or a future cleanup mechanism is added; there is no expiry or user-facing stale-record control in this change.

### D-R4-3 formatting corrections and formatter enforcement (#379–390)

#379 applies manual gofmt-style corrections in the five files named by review: memorylimit/limit.go, datadir/cache_location.go, app/cache_location.go, datadir/cache_cleanup.go and services/file/service.go. It realigns composite-literal and variable-block fields, removes extra blank lines, fixes indentation, and expands compact if statements. No intended runtime semantics or generated bindings change. The agent reports diff-check only; no local gofmt was available because the repository requires Go 1.26.11 and the available local toolchain was 1.23.2.

#381 introduces TestReviewedGoFilesRemainGofmtClean in a root-level gofmt_test.go. It calls go/format.Source for the five named files and requires exact byte equality. It is a useful executable guard against regressions under the CI toolchain, but it is intentionally not a repository-wide formatting policy. The initial formatter test catches additional whitespace differences, and the correction sequence is iterative: #383 adjusts the blank line before ResolveFromFile and service struct alignment; #384/#387 improve the failing output with context, runtime.Version and quoted source-versus-formatted bytes; #389 finally adds the blank comment separator before the lint-ignore directive in app/cache_location.go. #383's handover says it found three formatting discrepancies, including a CacheCleanupTarget field alignment; the actual #383 code patch visibly changes only memorylimit/limit.go and services/file/service.go. This documentation mismatch is noted rather than treating an unshown code change as verified.

The source agent log reports run 48298038952 on exact head 9f9bfac (#390) with Tests/frontend, Static/vulnerability, race, generated bindings, Browser and Android passing, and treats the five-file formatter gate as closed. RV-31 therefore has evidence for those five audited files. This does not prove every Go file in the repository is formatted, and it does not establish a global gofmt gate.

### Windows concurrency test failure after formatter closeout (#390–392)

Run 48298038952 is reported failing the Windows Wails job in TestCoordinatorBoundsAdmittedAndConcurrentOperations. The #391–392 handover identifies that the test creates its 10-second context before opening a file-backed SQLite database, ensuring schema, creating disk staging and constructing the coordinator. On a loaded Windows runner, filesystem/database initialization consumed the bounded context before the concurrency assertions had completed. A previous Windows daemon/mount step reportedly passed in run 48280084965, but that does not on its own prove this later failure was a transient flake.

The proposed remedy is deliberately test-only: use t.Context for fixture setup, then start a 30-second timeout only after fixture construction. The admission count, two-operation concurrency ceiling, sixth-operation ErrBusy rejection, five successful results and final idle-state checks remain. At commit #392 the source contains only the diagnosis and says the edit is local/uncommitted. No corrected test head or passing rerun is available in this batch. Therefore the Windows test failure remains open and the planned D-R4-4 work was correctly held.

### Batch-level verification and confidence

All CI run IDs cited for #373–390 are taken from the source repository's review/agent logs and commit messages. Direct GitHub Actions run/job retrieval returned 404 in this audit session, so these results are not presented as independently inspected job payloads. No local Go tests, gofmt, Node or frontend tests were executed. The source repository was not modified. The next commit in order is #393, SHA 01b2aa1e2cd0a1ceb4ba69616a6a169bfe1ae1d0.


### D-R4-3 exact-head Windows test timeout and formatter closeout (#393–395)

#393 changes only the test harness for TestCoordinatorBoundsAdmittedAndConcurrentOperations. It uses t.Context() for file-backed SQLite and staging setup, then starts a 30-second bounded context immediately before the deliberate concurrency assertions. The admission cap, active concurrency, queue count, rejected sixth operation, result count and final idle-state checks remain unchanged. This isolates slow Windows filesystem setup from the timeout used to detect a hang; it is not a product timeout increase.

#395 attributes run 367 (48301164070) to exact code SHA 01b2aa1. The source agent log reports Tests/frontend and Static/vulnerability passing, the five-file formatter test passing with no Static formatter diagnostics, and the Windows daemon/mount test step passing. Browser, Android and generated bindings are also reported green at the captured state; Linux Wails/race were still in progress and Darwin/iOS/WebKit queued. RV-31 is changed to T for the five named files. This is not evidence of repository-wide gofmt compliance.

### D-R4-4 budget waiters when the limit changes (#396–402)

The initial tests make the admission semantics explicit. A waiter requesting 60 bytes while the limit is 100 and 80 bytes are already held must remain queued after SetLimit(50), while a new 51-byte request submitted after the reduction must fail as too large. When the limit is restored to 100 and the 80-byte hold is released, the old waiter can be admitted and must release its 60-byte reservation without leaking usage. A separate synctest case verifies that a waiter cancelled after the reduction settles with context.Canceled and no reservation.

#402 implements this by capturing admissionLimit := b.limit while holding the budget mutex and checking bytes > admissionLimit once. The wait loop subsequently checks cancellation and current available capacity, but does not reclassify an already-admitted waiter as impossible when the limit changes. Thus new requests are evaluated against the latest limit; existing waiters retain admission eligibility but still cannot acquire bytes until current usage and limit permit it.

There is a process/evidence caveat: test-first runs 368 (48303540066) and 369 (48303828901) were cancelled by reviewer pushes before Go tests and Static/vulnerability completed. The intended pre-fix red was therefore not captured in a completed workflow. Run 372 (48308381057) on the later #404 head is reported passing Tests/frontend, including the waiter regressions, plus Static and race. That is post-fix evidence, but it does not replace the missing test-first red. The code change is technically narrow and directly addresses the Reserve loop defect.

### Owner-directed Phase W / Phase Z expansion (#397–399)

#397 adds Phase W, requiring an evidence-backed inventory of where every temporary/cache write occurs and how many bytes it uses under default and custom cache configurations. The matrix adds W-00..W-24 scenarios and W-B1..W-B6 bypasses. The first three are plaintext/workspace issues: video-thumbnail/Unix mpv workspaces, archive extraction workspaces and mountdav resume scratch were still using OS temp rather than the selected TDrive cache. B4 source-local staging, B5 destination-adjacent download temps and B6 small mpv IPC/daemon socket files are to be documented and tested/allow-listed. The directive asks for docs/architecture/cache-writes.md, listing category, writer, location, maximum size, lifetime and cleanup owner, plus a drift-check test.

The same directive adds Phase Z: fuzz seeds for cache-base validation, cleanup journal and Custom memory preference parsing; mutation-test mappings for eight critical lines; three consecutive full CI runs on the final unchanged head; repeated race testing; manual T1–T5 steps; and final matrix completion. Readiness now requires no U/P/M/C rows and Z-3 recorded. The owner assigns mutation branches and the three Phase Z full runs to the reviewer runner, not the coding agent. Phase W and Z are major scope additions; neither is completed in this batch.

#399 resolves the process ambiguity around CI frequency. The owner rule is one workflow run per four code commits, with the fourth code commit as the last commit in the push. Review-only commits must remain [skip ci]. This is important context for later test/fix commits: missing per-commit CI is not automatically evidence that the author skipped a required run; a batch is intentionally verified together on its fourth code commit.

### D-R4-4 CI cancellations and W-harness foundation (#398–406)

#398 records two cancelled runs before Go tests and Static/vulnerability completed. #400 adds the cancellation regression, and #402 applies the production fix without an observed pre-fix red. #404 then adds the first Phase W harness: environment-root isolation, before/after file snapshots, category attribution, telemetry capture and sampled per-category sizes, plus a small smoke test for one upload-ciphertext cache temp under default and custom cache selection.

The harness is useful infrastructure but is not comprehensive evidence. Its first teardown implementation restored the datadir.Dir() result directly via datadir.Set, although Dir() returns the app-specific TDrive path and Set expects its parent. #405 fixes this synchronously with filepath.Dir(priorDataDir) and adds a test that data and cache overrides are restored exactly. Run 372 on #404 cannot verify #405 because #405 was committed later; the source log later reports run 375 on #410 with Tests/frontend passing, which includes #405.

There are limits to the initial harness measurement model. The tree snapshot skips directory entries, so directory-only workspace creation relies on telemetry to be seen. The periodic size sampler runs every 5 ms and can miss brief peaks. Telemetry event sizes report individual logged writes, whereas sampled snapshots aggregate sizes visible at each sample. The smoke test proves only a narrow create/write/remove path, not all 24 requested scenarios or a completed cache-writes inventory table. The harness is therefore a starting point, not a finished Phase W report.

Run 372 (48308381057) is recorded as having Tests/frontend, Static/vulnerability, targeted race, Windows and Linux Wails, Android, Browser, generated bindings and iOS pass; Darwin Wails and WebKit were cancelled and Windows Store sideload skipped. The source log says no individual job failed, although the workflow conclusion is failure because two jobs were cancelled. Direct Actions retrieval was unavailable, so these are source-agent-log observations.

### W-B1 selected-cache video-thumbnail workspaces (#407–410)

#407 adds test-first requirements: videoThumbnailer.ensureDir must create its workspace directly under the selected cache directory and fail closed when the selected custom-volume marker no longer validates. #408 supplies datadir.CreateCacheDir and RemoveCacheDirIfSame. Creation uses a random 128-bit direct-child name, 0700 permissions, root-relative os.Root operations, and post-create checks of the child, opened root, configured cache path and volume marker. The returned os.FileInfo is the intended cleanup identity. Tests check selected-root placement, fail-closed marker replacement and preservation of a replacement directory installed before cleanup is called.

The reviewer considers this architecture sound but identifies a Go 1.26 gofmt separator nit, fixed in #410. The media integration then moves video frame workspaces and Unix mpv IPC/session directories from os.MkdirTemp to the selected cache root. Session close and start/dial failure paths use the identity-aware remover. Startup stale sweeping now enumerates the selected cache root and only removes stale directories matching the current data-profile prefix. Tests cover placement, marker-change refusal and isolation between two profiles sharing a cache root. Architecture notes are updated.

The source agent log reports run 375 (48322935188) on exact #410 with Tests/frontend, Static/vulnerability, targeted race, Browser, generated bindings, Android, Windows native and Linux native checks passing by the later status entry; platform packaging and Darwin/iOS/WebKit legs were still in progress or queued at the captured point. W-B1 is moved to P, not T, because W-09's broad write-inventory scenario remains incomplete.

**TOCTOU gap in the shared directory API:** RemoveCacheDirIfSame compares the current child with the caller's expected FileInfo, then delegates to removeCacheDirOnRoot. That helper opens/checks the root and takes a fresh Lstat of the child, but it is not given the original expected identity. A concurrent replacement between the initial comparison and the helper's later read can therefore become the object removed. Existing tests replace the directory before calling the API and prove that such a pre-existing replacement is preserved; they do not exercise a concurrent swap in the check/use interval. This is an untested race window, not evidence of an ordinary-use exploit, but the API's name/docstring promises stronger identity continuity than the final call currently enforces.

### W-B2 archive extraction workspace moved under selected cache (#411–412)

#411 adds two test-first checks: successful archive imports must trace an archive-import-workspace under the selected custom cache and leave no tdrive-import-* directory behind; if the selected-volume marker is changed, import must fail before sending any extracted file. The old os.MkdirTemp implementation is expected to fail both conditions. There is no completed pre-fix CI run in this batch.

#412 replaces the old OS-temp parent plus per-archive arc-* child with one datadir.CreateCacheDir workspace per archive. runImport records each path and identity, keeps each workspace alive through its queued file uploads and the common tasks.flush(), then removes it via RemoveCacheDirIfSame on function return. It preserves archive scanning, extraction size limits, zip-slip/symlink filtering, duplicate handling and encryption accounting. On non-fatal extraction errors, the existing raw-archive fallback remains; workspace-creation failure is fatal and prevents the queued upload flush. Cache-storage and transfers-and-mounts architecture notes now describe the private selected-cache workspace, plaintext lifetime and no-OS-temp fallback behaviour.

W-B2 remains P at #412: the code is a [skip ci] commit 2/4 of the current batch, so its CI has not yet run. The next tests are planned to cover workspace lifetime across multiple archives/flush, raw-archive fallback cleanup and cancellation. There is also a path-safety verification gap: extractArchiveToWorkspace validates the workspace identity before extraction, but the extraction callback creates child directories/files with path-based os.MkdirAll and os.OpenFile rather than operations through an os.Root held for the extraction lifetime. The existing tests do not simulate the selected volume or workspace path changing after this preflight check. This is a bug-hunt case to test, not a demonstrated failure. Similarly, cancellation cleanup is intended through the deferred workspace slice but still needs a targeted assertion.

### Batch assessment

D-R4-3 is closed for the five guarded files, and its Windows mountwrite timeout test now has exact-head pass evidence. D-R4-4 has a correct-looking admission-time change and post-fix run evidence, but no completed test-first red due cancelled runs. Phase W has begun with a reusable harness, W-B1 code in partial status, and W-B2 code in partial status. The write-path scenario matrix, full inventory document, Phase Z and broader V/X/A/C work remain outstanding.


## Update after commits 413–432 — Phase W expansion

### W-B2 archive workspaces

#413 adds multiple-archive lifetime assertions: two workspaces must survive through the shared tasks.flush(), both extracted files must upload, and no workspace remains after return. The raw-archive fallback test also asserts workspace cleanup. #414 adds cancellation from the folder-creation callback and checks context.Canceled, no extracted uploads, import_complete and no leftover workspace. Run 380 (48326956520) is reported in the source agent log on exact #414: core Go/frontend tests, Static, bindings, Browser, WebKit, Windows, Darwin, Android and targeted race PASS; Linux AppImage failed only while retrieving Ubuntu mirror packages (404); iOS was cancelled and Windows Store skipped. Direct historical Actions retrieval was unavailable.

The test coverage is materially better than at #412, but does not close the path-swap gap. extractArchiveToWorkspace validates the workspace once with Lstat/SameFile, then the archive callback uses filepath.Join, os.MkdirAll and createUniqueExtractFile on absolute paths. It does not keep an os.Root for the extraction lifetime or perform child operations relative to that root. A workspace or selected-volume replacement after preflight is therefore untested. Treat this as a defense-in-depth/path-safety verification gap, not evidence that ordinary imports escape their workspace.

### W-B3 mountdav resume scratch

#415 adds test-first selected-cache, private-mode, unavailable-volume and pinned-root contracts. #417 implements a private randomized cache workspace and passes ParentRoot/RootRelative to mountscratch.Store; chunk creation/open/Lstat/removal are performed through the pinned os.Root. Writable server startup fails closed when the selected cache is unavailable. #418 tests intermediate/final-file deletion after renaming the original workspace and creating a replacement at the old path. #419 tests writable startup refusal without OS-temp fallback.

Run 385 (48341846881) on #419 is reported passing Tests/frontend, Static, Linux, Android, Browser and bindings; Windows failed only because the test expected POSIX 0700 permission bits and Windows reported 0777. #420 guards that assertion on Windows without changing production mode. Run 388 on later #423 reports Windows passing with the guard in its ancestry. Broader platform completion on an unchanged #420 head was not established.

A shared cleanup API gap remains. RemoveCacheDirIfSame compares the current cache child with the caller's expected FileInfo, then calls removeCacheDirOnRoot. The helper checks the cache root and compares the child it currently sees with the current pathname, but it is not passed the original expected identity. If the original workspace is renamed and a replacement is installed under the same random name between the first comparison and the helper's later lookup, that replacement may be removed by root.RemoveAll. Tests cover a replacement already present before the API call, not a concurrent replacement inside the check/use window. Random names and 0700 permissions reduce exposure; this is a low-probability API-contract/TOCTOU gap, not a demonstrated ordinary-use exploit. Carry expected identity into the final removal check or pin the child directory itself.

Do not conflate this with RemoveTempFile: that routine captures the opened file identity, opens the containing directory via os.OpenRoot, checks parent identity and root-relative child SameFile, validates the cache volume if relevant, and unlinks via the pinned root. mountscratch.Store likewise keeps resume chunk I/O root-relative.

### W-B4 source-local encrypted multipart staging

#421 documents/tests the desktop exception where a named local source and absent custom-cache override cause encrypted upload parts to stage beside the source. An explicit custom cache wins; Android/iOS, unnamed source and unavailable source-directory paths use selected cache. The default part-size ceiling is MaxPartBytes (1,900 MiB). #422 tests fallback after the source directory has been deleted, verifies byte integrity and ensures the source directory is not recreated. A read-only-source test is not deterministic on privileged runners.

upload.go derives a staging directory from the source reader's Name and passes it to stageUploadPart. createTempWithFallback prefers os.CreateTemp in that directory only for desktop/no-override cases. RemoveTempFile then uses parent/file identity checks and pinned-root unlink. A complete encrypted multipart Service.Upload scenario should still assert all real part locations and cleanup after success, failure and cancellation; current W-B4 tests are predominantly helper/configuration level.

### W-harness W-01 through W-07

- W-01 adds real plaintext single-document Service.Upload measurement under default and custom cache, with no scratch-file writes expected.
- W-02 adds real plaintext multipart upload and part-size metadata checks. The original fixture did not match its boundary vector; #425 corrects it to a 13-byte payload split 4/4/4/1.
- W-03 compares plain and encrypted single-part upload. Plain sends no ciphertext temp; encrypted single-part writes one selected-cache ciphertext temp with expected TDE1 bytes (50-byte header + payload + 16-byte AEAD tag for the small fixture). It does not test encrypted multipart source-local staging.
- W-04 applies Low memory limits (simulated 8 GiB RAM, 256 MiB Go memory limit, 70% transient budget) to multipart plaintext Service.Upload and checks that no extra scratch spill occurs.
- W-05 uses a cancellation-aware Telegram fake for encrypted upload at 0/50/99% under default/custom cache, checking ciphertext write bytes/location, cancellation and no leftover file or accepted send.
- W-06 injects a definitive Telegram send failure after ciphertext staging and checks same cleanup invariants.
- W-07 exercises plain single-file download cancellation at 0/50/99%, under default/custom cache, requiring no published destination and removal of destination-local scratch. The docs correctly explain that final output, encrypted ciphertext, multipart pieces and rollback backups remain beside destination for same-directory atomic rename. Encrypted/folder download coverage is still absent.

Run 388 (48345813216) on #423 is reported passing Tests/frontend, Static, Browser, bindings, Android and Windows; Linux/race/Darwin/WebKit/iOS/Windows Store were incomplete/cancelled. Run 389 (48347480564) on #427 is reported passing Tests/frontend, Static, targeted race, Windows, Android and bindings; several other platform jobs were cancelled/incomplete. Run 391 (48349600678) on exact #431 failed compilation across Tests/frontend, Static, race, Linux and Windows because writepaths_test.go lacked the io import. #432 adds the import, but no post-fix CI run is recorded; run 389 predates W-05/W-06/W-07 and does not validate them.

### Measurement and overall status

The harness snapshots files but skips directory entries. Its 5 ms sampler can miss very short-lived files, and telemetry depends on explicit LogStagingWrite/LogTempFileWrite calls. Therefore a no-event/no-delta result is strong for instrumented and observable writes, but does not prove that every uninstrumented short-lived or directory-only write is absent. W-01..W-24, cache-writes inventory and Phase Z remain incomplete.

W-B2 has improved lifecycle tests and reported core CI but remains partial pending root-relative extraction/path-swap coverage and full platform closure. W-B3 has sound pinned-root chunk I/O but retains the shared directory expected-identity race described above. W-B4 is documented and fallback-tested but should receive a full encrypted multipart service test. W-01..W-04 have reported core pass evidence on later heads; W-05..W-07 lack a post-#432 rerun after #431's missing-import failure. Phase W and Phase Z remain incomplete.


## Update after commits 433–440 — Phase W write-path measurement

### W-08: preview and in-memory video range cache
#433 adds default/custom-cache coverage for image `PreviewFile` and a real `media.Service.Open` video-range endpoint. It checks exact PNG response bytes/MIME, a full 1 MiB video range, and no extra Telegram range reads on a repeated identical request. No disk deltas, removals, unknown paths or write events are expected. Thumbnail generation is disabled to isolate range/preview behavior. Run 397 showed the test had undercounted the initial transfer: the reader fetches a 256 KiB startup prefix and a 1 MiB aligned cache block (overlapping reads). #440 updates the expectation; this was a test assertion error, not a demonstrated production bug.

### W-09: image and video thumbnail cache
#434 adds image-thumbnail and video-frame selected-cache measurements, checking persisted payloads, cache hits, telemetry and peak bytes. #435 adds explicit video-thumbnail-workspace creation-event coverage. The video generator is injected deterministic test code, so this establishes service/cache placement and lifecycle accounting, not real mpv/native decoder interoperability. W-B1 workspace identity/race coverage remains separate.

### W-10: rendition preparation
#435 measures `PrepareRemoteRenditions` for plaintext/encrypted uploads under default/custom cache roots. It checks original/ciphertext staging size, published thumbnail/preview renditions and encryption flags, outbox drain, and an idempotent second pass with no second download. #436 repairs a test-only `Fatalf` vet mismatch. The test uses deterministic key injection and a fake Telegram client; it does not establish remote encryption interoperability. No post-fix exact-head green run is evidenced.

### W-11: WebDAV PUT and mount staging coexistence
#437 drives a 64 MiB chunked PUT through a local writable WebDAV server, real `mountadapter.Session` and disk-backed mount staging. At the upload handoff it checks a 64 MiB selected-cache PUT buffer and a 64 MiB per-drive staging file coexist, verifies remote-fake bytes/SHA-256 and cleanup. #438 adds deterministic peak sampling at that coexistence point and verifies the staged request digest. This measures test fixture disk writes, not external provider behavior or process RSS.

### W-12: archive-import workspace
#439 runs a two-entry ZIP through `Service.RunImport`, measuring workspace and extracted-file events/bytes under default/custom roots, the simultaneous extracted-byte peak, uploaded entries and workspace cleanup. #440 corrects the upload assertion to match by basename rather than relying on archive/tree-walk order. The small benign ZIP is not broad adversarial archive-security coverage.

### Batch assessment and outstanding verification
Run 394 (48356654073) on #435 exposed a `Fatalf` vet-format mismatch affecting Linux/Windows; #436 fixes the test call. Run 397 (48362189885) on #439 failed W-08 on Linux/Windows and W-12 on Linux; #440 fixes both assumptions. Source agent-log entries report generated bindings, Android and Static successful at the relevant snapshots, with other jobs still in progress/queued. GitHub check-runs and workflow-run lookups for #440 returned no records, so no post-fix green conclusion is justified.

The write-path harness remains observational rather than a complete filesystem proof: directory-only changes are omitted from snapshots; the 5 ms sampler can miss short-lived files unless a deterministic sample hook captures the coexistence point; and uninstrumented writes may evade event classification. W-01–W-24 and Phase Z remain incomplete. No local Go, frontend or formatter tests were run during this audit.


## Update after commits 441–448 — Phase W cache-path and failure scenarios

### W-13: desktop photo-backup staging
#441 adds a test around the real `stagePhotoBackupFile` helper used by desktop photo-backup upload. For default/custom cache cases it checks per-resource staging under `photo-backup-desktop/resource-*`, payload identity/size, telemetry and cleanup, while proving the selected cache is used instead of OS temp or the unselected default cache. #442 makes the Unix 0600 mode assertion platform-aware. #444 relocates the source fixture outside the test's isolated `TMPDIR`; otherwise the source itself invalidated the “TMPDIR remains empty” assertion. This W-13 scenario tests the staging helper, not the complete backup scanner/network upload lifecycle.

### W-14–W-16: daemon preference and cache transitions
#442 tests that daemon-side cache initialization uses the same marker-backed `cache-location.json` preference as the GUI and that upload temp creation follows that selected root. #443 adds default-to-custom across a restart simulation and verifies the pre-existing default-cache file remains unchanged. #445 adds custom-to-default and checks that new writes use the OS-default root without deleting old custom-cache content. #444 supplies the missing `bytes` import needed by the W-15 fixture.

The “restart” tests clear the process-local datadir override and reload the persisted preference in one test process. They exercise the same selection loader and file APIs, but do not launch a second daemon process. Their original cleaned-string path assertions also proved non-portable on Windows where a temporary directory may use an 8.3 short-name spelling.

### W-17: unavailable custom volume
#446 extracts `loadDaemonCacheLocation(warnf)` from `daemon.Run`, preserving startup warning/log behavior while returning the loader error to tests. The daemon warns and continues startup; the persisted custom path remains an explicit selection, so subsequent cache access fails closed instead of silently using the OS-default location. #446 tests that state after deleting the selected volume: warning text is emitted, `CacheDir` remains unavailable, no default/TMP cache is written, the removed mount path is not recreated and persistent-data entries remain unchanged.

The fixture deletes the selected base directory. It does not reproduce every physical unmount topology where the mount-point directory remains present but the mounted filesystem has disappeared; that remains a boundary for future validation.

### W-18: read-only custom volume
#447 adds a non-Windows 0500-directory scenario. It checks that a readable volume marker and persisted preference do not cause TDrive to create a writable child, fall back to OS cache or write to OS temp. Windows skips because directory mode bits do not enforce read-only permissions there. The commit also adds the missing `strings` import used by the daemon warning assertion.

Run 399 (48366084536) was triggered on #447. The reviewer records three Windows failures in W-14/W-15/W-16: tests compared path strings where the Windows runner's short 8.3 spelling and the app's canonical long spelling referred to the same directory. The major Tests/frontend, Static, race, Linux, Browser, generated-bindings and Android gates were reported successful at the review snapshot; Windows was red and some other platforms were incomplete. A subsequent W-20 restart assertion exposed a deeper product consistency issue: `CacheDir()` could return the caller's short spelling before restart and a canonical long spelling after persisted reload. That later finding led to product canonicalization and identity-aware path-comparison work after #448; it is not a fix contained in this audited range.

### W-19: encrypted upload when custom cache is full
#448 adds `TestWritePathHarnessCustomCacheFullStopsEncryptedUploadWithoutFallback`. It injects an ENOSPC sentinel at the ciphertext temp creation hook after confirming the selected custom cache path. The encrypted upload must fail with the sentinel cause before Telegram accepts any file; source bytes remain intact and the write-path harness must observe no residual temp, default-cache spill, OS-temp spill or completed-write event.

This is useful failure-propagation coverage, but it is not a physical disk-full experiment: the hook returns ENOSPC without exercising a filesystem that becomes full, nor does it test a partial write before ENOSPC. #448 is marked `[skip ci]`; no exact-head run for W-19 is recorded.

### CI and batch assessment
Run 398 (48364679105) on #443 failed Tests/frontend, Static, Linux and Windows because the new W-15 test omitted the standard `bytes` import. #444 adds it. Run 399 (48366084536) on #447 then reports Windows failures in three daemon tests due to short-name/canonical-path string comparisons; the other named core gates passed at the recorded reviewer snapshot. Direct job retrieval returned 404 in this audit, so those results are attributed to the source log/reviewer notes. No exact-head run covers #448.

W-13–W-19 now have authored scenario coverage, but each has meaningful test boundaries: the daemon restart is simulated within one process; unavailable-volume testing removes the mount directory; read-only testing is skipped on Windows; ENOSPC is injected by a hook. The subsequent path-canonicalization defect also requires following the later commits before concluding W-18 is resolved. W-20–W-24 and Phase Z remain to be audited. No local Go, frontend or formatter tests were run.


## Update after commits 449–456 — W-20 restart cleanup and W-18 cache-path identity defect

### W-20: restart cleanup removes only owned cache temps
#449 adds `TestWritePathHarnessCrashRestartCleansOnlyOwnedCacheTemps`. It creates five real temp artifacts with TDrive-owned prefixes (rendition source, upload ciphertext, upload part, encryption ciphertext and WebDAV PUT buffer) under the selected custom cache, writes a marker-backed persisted preference and an unrelated `foreign.keep` file, then resets the package-local selection and reloads the preference. It invokes `datadir.CleanupCacheTemps`, the same cleanup routine used by `core.New`, and asserts all five owned scratch files are removed while the foreign file remains unchanged. The final delta set should contain only the volume marker, preference and foreign file.

This is good ownership-boundary and path-accounting coverage for the cleanup routine. It does not simulate power loss or a separate daemon process: the “restart” is a state reset plus configuration reload inside one process. #453 changes the post-reload selected-cache assertion to compare filesystem identity, because Windows may report 8.3 and long path spellings for the same directory.

### W-18: Windows path aliases and the product defect
Run 399 (48366084536) on #447 exposed three Windows test failures in the daemon cache preference/transition tests. The expected and actual paths used different 8.3 and canonical long-name spellings for the same directory. #450 records the reviewer diagnosis. #451 introduces a helper based on `os.Stat`/`os.SameFile` and applies it to seven assertions; its initial helper has the wrong return type for those boolean call sites. #452 fixes the helper contract and triggers run 401.

Run 401 (48371667802) reports Tests/frontend, Static, Generated bindings and Android passing, but Windows still fails the W-20 post-restart comparison. #453 changes that assertion to `os.SameFile`, which removes the test's dependence on path spelling. The reviewer then inspects the actual values and finds a deeper inconsistency: before reload, `datadir.CacheDir()` after `SetCache(customBase)` returns the caller's short 8.3 spelling; after clearing the process override and loading the saved preference, `CacheDir()` returns the canonical long spelling. Both point to the same directory, but the product does not provide stable path strings across the two selection routes.

The reviewer therefore escalates W-18 from a test portability issue to a product defect. This matters beyond equality assertions: pending-cache cleanup records may store the earlier spelling while active-cache validation uses the later one. A mismatch could make a cleanup routine treat the selected cache as a different, obsolete cache. The requested fix is to canonicalize non-empty process-local setter values consistently with persisted loading, and to audit all cache-root equality/overlap logic using filesystem identity plus relative suffix rather than relying on mixed path strings.

#455 records that priority in the source agent log. #456 adds a test-first regression in the W-20 harness: schedule the active cache for pending cleanup using the original caller spelling, reload the persisted preference, assert exact `CacheDir()` spelling stability, and verify that the cleanup journal entry is consumed without deleting the active cache. #456 itself adds no product fix and is marked `[skip ci]`; it remains unvalidated at this checkpoint.

### CI and verification status
Run 399 (48366084536) on #447 is reported by reviewer notes as Windows-red on three 8.3-vs-long path comparisons; the other major core gates were recorded passing at that snapshot. Run 401 (48371667802) on #452 reports Tests/frontend, Static, Generated bindings and Android passing, Windows failing the W-20 path-spelling assertion, with Linux, Race and Browser still in progress at the last agent-log poll. The reviewer confirms the daemon package assertions passed after #452 but identifies the W-20 assertion as evidence of the product path inconsistency. Direct Actions job retrieval returned 404 during this audit, so statuses are attributed to the source review/agent logs rather than independently fetched job payloads.

W-18 remains unresolved after #456. Product-side canonicalization and identity-aware comparisons begin in #457 and will be assessed separately. No local Go tests, compile, gofmt or frontend tests were run in this session.


## Update after commits 457–464 — W-18 cache-path canonicalization and identity comparisons

The reviewer finding at #454/#455 was a product-level consistency issue, not just a brittle Windows assertion: SetCache could retain a short 8.3 spelling while persisted preference reload returned a canonical long spelling for the same directory. A pending-cleanup record written with the first spelling must still be recognized as the active cache after reload, or cleanup could treat the selected cache as obsolete.

#457 adds canonicalCacheBase to SetCache and SetCustomCache, normalizing non-empty bases to absolute, cleaned paths through resolveExistingPath. It supports missing leaves by resolving the longest existing prefix without creating the leaf. However, that first implementation follows a final-component symlink before CacheDir's fail-closed validation. Reviewer notes report failures in TestCacheDirRejectsSelectedBaseSymlink, TestLoadCustomCacheLocationRejectsSymlinkedPreference and the internal/app symlinked-base test. #461 corrects the order: it Lstats the absolute selected base first, preserves a final-component symlink or non-directory spelling so CacheDir can reject it, and canonicalizes only a real directory or the existing prefix of a missing path. The security correction is plausible from source inspection, but it was committed with [skip ci] and has no later green run in this range.

#458 introduces sameDirectoryPath. It compares cleaned spellings first (case-insensitive on Windows), then compares existing directory prefixes with os.SameFile and requires the remaining unresolved suffixes to match. Thus an alias and its physical directory compare equal, including the same missing suffix, while different missing descendants below the same parent remain unequal. The helper replaces string-only comparisons for pending cache cleanup and the active-cache consistency checks in OpenCacheFile and CreateCacheDir.

#459 exports datadir.SameCacheDirectoryPath and applies it to video-thumbnail workspace validation, both mountdav resume-store root checks, and the desktop updater cache validation. It adds a symlink-alias test with positive cases for an existing alias and matching missing suffix and a negative case for distinct suffixes; symlink creation is skipped where unavailable. The cache-storage architecture document is updated to describe canonical setter/reload behavior and identity-aware comparisons. PathsOverlap remains an overlap test (ancestor/descendant), while sameDirectoryPath is stricter equality; that distinction avoids equating separate children merely because they share an existing parent.

Run 48376410392 was triggered by #459 and is recorded in reviewer commit #462. It identified three independent causes: the #457 symlink-following regression; an extra blank line before existingPathIdentity in cache_location.go that failed gofmt; and Windows write-path root double-counting because the 8.3 customBase and canonical selected-cache paths represented the same tree but were registered as separate roots. The latter doubled observed upload-ciphertext, WebDAV PUT and archive peaks and caused some writes to be misclassified.

#463 confirms #461's Lstat-first rule and clarifies that the harness custom root must be the canonical base, not selectedCache (which is the <base>/TDrive child). Using selectedCache would omit base-level artifacts such as the volume marker and duplicate the selected-cache root. #464 implements this correction: it removes the formatting defect, adds path canonicalization helpers for test expectations, canonicalizes the write-path harness parent, retains the original caller path only for the alias fixture, and registers filepath.Dir(selectedCache) as the custom base.

The run on #459 is not a validation of #461/#464. Source reviewer/agent-log records report Linux and Windows Wails, main Tests and Race failing; Static, Android and generated bindings passing. Browser's final result and Darwin/iOS/WebKit outcomes are not established. Direct workflow-run lookup returned no records in this audit, so these statuses are attributed to the source reviewer/agent log. Since the corrective commits are [skip ci] and no post-#464 green run is recorded, W-18 is **partially resolved but unverified**. No local Go tests, compile, gofmt or frontend tests were run.


## Update after commits 473–492 — Windows path audit, reservation semantics and Phase W expansion

### Windows path expectation sweep and W-23 validation gap

#473 records the wider reviewer-requested sweep after #471. The agent reports that internal/app uses a canonical test-path helper; updater preference checks use filesystem operations rather than mixed raw-base equality; photo-backup and service import tests derive paths from CacheDir; mountdav and video-thumbnail comparisons use the same CacheDir-derived spelling; and mountcontroller records and checks the same absolute/cleaned path. This is the source audit's result; it is not a CI proof for every platform.

#475 accepts that sweep and #472's use of CacheBase(), but identifies a test-quality weakness: an expected path derived solely from the getter could agree with an incorrect default if SetCache ignored its argument. #476 adds an independent assertion in updater and services/file tests that the returned CacheBase equals filepath.EvalSymlinks(cacheBase), then continues to build the child expectation from CacheBase. This ties the selected path back to the input while remaining compatible with Windows 8.3 expansion.

The important status distinction remains: run 48386144220 on #470 had Windows failures in the shared datadir tests, so the downstream updater/services tests were not reached. #472 fixes the earlier failures, #476 strengthens the input assertion, and #473 reports a broader source sweep, but no later Windows run in this 20-commit range confirms the two downstream tests and all swept consumers are green.

### D-R4-4: reservation waiter semantics closed

#474 records D-R4-4 as DONE. Reserve snapshots the admission limit at reservation start. A waiter admitted under the original limit stays queued if SetLimit subsequently reduces the cap; it is not retroactively converted into ErrReservationTooLarge. It can proceed after usage falls or exit on context cancellation. New Reserve calls after the reduction use the lower limit. Regressions cover waiter survival, cancellation and a limit reduction below current usage. Run 372 (48308381057) is logged with Tests/frontend, Static, targeted race, Windows, Linux, Android, generated bindings, Browser and iOS passing; Darwin/standalone WebKit were canceled and Windows Store skipped. RV-18's separate 32-bit issue remains.

### Phase W workspace dispositions

#474 also changes W-B1, W-B2 and W-B3 from pending to T based on prior runs:

- W-B1 thumbnail frame and Unix mpv workspace: run 375 (48322935188) is logged with Tests, Static, race, Linux, Windows, Darwin, Android, Browser and bindings passing. iOS/WebKit were canceled and Windows Store skipped. The separate W-09 write inventory remains distinct.
- W-B2 archive extraction workspace: run 380 (48326956520) passed Tests, Static, race, Windows, Darwin, Android, Browser, WebKit and bindings. Linux AppImage packaging alone hit an external Ubuntu dbus-package mirror 404; iOS was canceled and Windows Store skipped.
- W-B3 mountdav resume workspace: Linux passed in run 385; Windows initially failed only a POSIX 0700-mode assertion, then passed after the platform guard in runs 388/389, with Tests/Static/Windows/Android/Browser/bindings and targeted race passing as recorded.

W-B4 source-local encrypted multipart staging remains P. Existing core and Windows checks passed in runs 388/389, but Linux jobs were canceled before the source-local harness scenario was validated. #477 adds a measured test for three 64 KiB encrypted parts in source-local default mode and custom-cache override mode. It verifies the live staging location while the Telegram send is blocked, exact part bytes, event totals, one-part peak and cleanup. #478 accidentally leaves an unused local that prevents compilation; #479 removes it. No post-fix Linux run is recorded in this range, so W-B4 must remain pending.

### W-07, W-08, W-09 and W-11 write-path coverage

#476 completes the encrypted-file and folder-download cancellation branches of W-07. It tests default/custom cache and 0/50/99-percent cancellation. For encrypted downloads it checks cipher and final temp removal, no final publication, encryption-key zeroing and correct destination-local partial-byte events. Folder cancellation additionally checks that the final directory remains invisible, staging and nested file temps are removed, and both workspace and final-temp events are counted.

#480 extends W-08 so PreviewFile covers both plaintext and encrypted PNG data. The encrypted fixture is generated in memory, the preview must decode to exact PNG bytes/MIME, the supplied key must be zeroed, and the overall preview/video-range scenarios continue to require zero disk writes. The repeated video range must be served from the shared in-memory cache without another Telegram read.

#481 adds a negative-path W-09 test. Its generator writes a partial thumbnail frame then errors; the partial frame must disappear immediately, the workspace stays pinned under the selected cache until Close, Close removes the workspace, no thumbnail is published and the event parser/harness must see exactly the workspace and failed-frame events. The eventual red is in the harness's parsing of structured log fields, not a demonstrated thumbnail product leak.

#482 adds a second WebDAV PUT that fails after stage/buffer creation and exercises remote hidden-upload receipt recovery and discard. It checks buffer/stage cleanup and exactly one recovery/discard. The first expected HTTP 500 is incorrect: the handler contract for ErrWriteUnavailable is HTTP 503 with Retry-After. #483 updates the test expectation to 503; it does not change the handler.

### Run 415: assertion and parser defects

Run 48400399597 on #482 produced four harness failures, recorded in #484: the encrypted download expected component and category to be identical; folder cancellation expected one event despite the separate workspace event; failed-thumbnail parsing folded trailing error attributes into cache_dir; and the WebDAV test expected 500 while the typed unavailable error correctly produced 503. #483 corrects those test contracts, adds QuotedPrefix parsing for quoted path values and updates the matrix. The source agent log characterizes these as harness assertion issues rather than new product cache-routing regressions.

### W-12, W-13 and W-14

#485 expands archive import measurements to plain/encrypted modes and default/custom cache. It matches asynchronous Telegram sends by filename, checks plaintext extraction bytes, TDE1 ciphertext sizes and cache-temp events, and measures both extraction peaks and ciphertext temp peaks. #486 supplies the test-scoped WriteCiphertextTemp required for encrypted RunImport preflight; it creates a datadir temp, encrypts with a cloned key that is cleared, logs the write and cleans on failure.

#486 also adds W-13 cancellation during photo-backup source copying. Cancellation occurs after a first 1 MiB buffer has been written; the partial resource directory must be deleted, the telemetry must show the precise partial bytes in the selected cache, OS temp/default cache must remain untouched, and the original source must remain byte-identical.

#487 adds W-14 malformed persisted cache preference coverage. The daemon loader must warn, retain an explicit fail-closed override, reject CacheDir access, avoid creating/falling back to the OS-default cache, leave isolated OS temp empty and preserve both persistent-data entry names and malformed preference bytes. It also makes encrypted archive temp peak sampling deterministic by serializing the archive upload fixture and sampling while the ciphertext temp exists.

### Run 417: unquoted log-path parser correction

Run 48405066064 on #487 then fails only the W-09 failed-thumbnail test in Linux and Windows native logs, according to #488/#489. Quoted cache_dir values were parsed, but an unquoted path followed by error_class/error_type was retained with the trailing fields as part of the path. #488 fixes the parser by taking the first whitespace-delimited field for unquoted values and retaining QuotedPrefix for quoted values. #490 corrects the review-note timestamp; #491 notes that #488 had already implemented the suggested fix before the reviewer follow-up and accepts the existing default/custom failure scenarios as regression coverage.

At the recorded poll for run 48405066064, auth/thumbnail/media package tests and generated bindings passed; Tests/frontend, Static, race, Android and Browser were still active, while macOS/iOS/WebKit were queued. The Windows job stopped in the shared native step, so W-23 updater and services/file tests were not reached. #488 is marked [skip ci]; no later green run confirms the parser fix in this batch.

### W-15 and W-16: exercise actual daemon loader

#492 changes the simulated default-to-custom restart and custom-to-default tests to call loadDaemonCacheLocation, the exact preference loader invoked by daemon.Run, rather than calling datadir.LoadCustomCacheLocation directly. Both tests now assert that valid custom selection or preference removal produces no startup warning, while retaining old-root preservation and new-root placement checks. This is a test-path fidelity improvement, not a production code change.

### Overall assessment at #492

D-R4-4 is recorded complete. W-B1 through W-B3 have recorded test/CI evidence and are marked T in the spec matrix, with the platform-specific exceptions noted above. W-B4 remains pending Linux validation. W-07 through W-16 have substantially expanded failure-path and measurement tests, but the two recent CI runs were red on test-harness defects that were patched in subsequent [skip ci] commits; neither run establishes all tests green on the corrected head. W-23's downstream Windows updater/service assertions also remain unverified because the shared native step stopped before reaching them. No local Go tests, build, gofmt or frontend tests were run.



## Update after commits 465–472 — W-18 Windows expectation cleanup, W-21 logout, W-22 concurrency and W-23 long paths

### W-18 Windows path expectation follow-through

#465 updates several datadir tests whose expected path strings still used raw t.TempDir spellings after SetCache/SetCustomCache began returning canonical paths. The changes cover an unavailable custom-cache base with a missing leaf, the junction-backed cache path, and the valid volume-marker path. #466 adds direct tests for the setter contract: SetCache must canonicalize the existing parent of a missing leaf without creating it, and both SetCache and SetCustomCache must preserve an existing symlink's spelling so CacheDir fails closed. The symlink test skips on Windows because directory symlink creation may require elevated rights.

#467 corrects two expectations that #465 had canonicalized too aggressively. A malformed or relative preference is an existing regular file passed to the fail-closed setter; canonicalCacheBase intentionally preserves that non-directory's absolute spelling. Those tests now use filepath.Abs(configPath), not canonicalPathWithMissingLeafForTest. This keeps the tests aligned with the intended distinction between real-directory canonicalization, missing-leaf canonicalization and fail-closed preservation of an existing non-directory.

### W-21: full logout ownership boundaries

#468 adds TestClearUserDataFullLogoutCustomCacheKeepsDefaultAndForeignFiles. It places all five recognized temp prefixes and four owned staging trees (thumbnails, mount-staging, photo-backup-stage and photo-backup-desktop) beneath a marker-backed custom cache, then calls ClearUserData(LogoutFull). The assertions require user-scoped persistent records and owned cache entries to be removed, while the selected-volume marker, a foreign file in the custom base, a foreign file inside the TDrive cache child and a sentinel in the OS-default cache remain unchanged.

This is useful boundary coverage for the public full-logout cleanup path. It verifies synthetic files/directories representing the allow-listed owned names; it is not a live interactive logout or a test of every possible nested foreign file topology. The source log states the existing implementation delegates to RemoveCacheDir and CleanupCacheTemps; #468 changes tests and SPEC-MATRIX only.

### W-22: three concurrent encrypted uploads while preview runs

#469 adds TestWritePathHarnessThreeConcurrentUploadsAndPreview and a blocking Telegram fake. Three encrypted uploads are released concurrently with MaxConcurrentUploads set to three. The fake blocks each Telegram send after the ciphertext temp has been created, producing a deterministic overlap point at which the harness samples the custom-cache peak. An image preview then runs through the same service while the three sends remain blocked; the test verifies that the preview returns the expected image/png MIME and exact PNG bytes.

After releasing the sends, the test validates all three encrypted results, exactly three selected-cache upload-ciphertext events, aggregate event bytes and sampled peak bytes against the sum of ciphertext metadata sizes, and absence of leftover/unclassified path deltas. A mutex serializes the test service's SQLite projection callback only; the fake send paths remain concurrent. This is deterministic test-harness coverage with a fake Telegram transport, not a production semaphore change or live-network test.

### W-23: Unicode Windows cache path beyond MAX_PATH

#470 adds a Windows-only regression that creates a 12-component Unicode custom-cache base exceeding 260 runes. The fixture writes a marker and persisted preference, reloads the preference, verifies canonical CacheBase and CacheDir, creates a cache temp below that root, checks the parent with SameCacheDirectoryPath, removes the temp and verifies the marker remains intact. The fixture characters are BMP, so the rune-length check also exceeds 260 UTF-16 code units. Other operating systems skip this platform-specific test.

This verifies the central cache-selection and temp-file lifecycle on a long Unicode path in the Windows test environment. It does not demonstrate that every cache-consuming package or external Windows process handles all extended-length path forms.

### W-23 CI findings and remaining path sweep

Reviewer commit #471 records Windows Wails run 48386144220 (job 148597255709) on #470. It says the prior datadir_test expectation failures are gone, but two further assertions fail because their expected paths were built from raw t.TempDir strings while the product correctly returns the canonical long path: TestDefaultCacheDirUsesCentralCacheResolver in backend/updater/cache_test.go, and TestCreateTempWithFallbackUsesConfiguredCacheRoot in backend/services/file/service_cache_location_test.go.

#472 fixes those two test-only failures by deriving expected directories from datadir.CacheBase, yielding <CacheBase>/TDrive/updates for the updater and <CacheBase>/TDrive for the file service. The commit changes only those two test files.

The #471 reviewer note also asks for a broader sweep of exact path comparisons in internal/app/cache_location_test.go, updater tests, photo-backup tests, services/file import tests, mountdav, media/video_thumbnails and mountcontroller. That list is a reviewer-requested audit scope, not a list of confirmed failures. #472's two-file diff does not establish that the broader sweep is complete. The next audit range should check whether those other expectations compare canonical getter values, filesystem identity, or still reconstruct from an uncanonicalized t.TempDir path.

Run 48386144220 is described in the reviewer note only for the Windows Wails job and the two failures above. No final pass/fail status for other platforms is established by that entry. #472 is [skip ci], so its fixes and the W-21/W-22/W-23 tests have no post-#472 validation run recorded here. No local Go tests, build, gofmt or frontend tests were run.

## Commits 493–512 — cache-volume tests, Windows cleanup retry and storage management

### W-17/W-18/W-20: startup and cleanup safety tests

#493 adds a daemon-startup test for a replacement-volume case: the custom cache mount path still exists, but its saved identity marker has changed. The test calls the same loader used by daemon.Run and requires a warning/fail-closed state, no OS-default or OS-temp writes, no TDrive cache child on the replacement volume, and unchanged preference/data/marker bytes. This demonstrates that path existence alone is not proof that the selected volume is the original one.

#494 expands the selected-cache-unavailable test to Windows. POSIX makes the selected base read-only; Windows uses a regular-file sentinel at the expected TDrive child path because POSIX mode bits do not enforce Windows directory write protection. #495 asserts that the Windows load itself rejects this non-directory child, and #498 corrects the expected error substring to “must be a real directory”. This is not an ACL-based Windows read-only test.

#496 adds a foreign directory whose name resembles an owned tdrive-upload temp and a nested file to the W-20 simulated restart cleanup test. Both must survive cleanup. A prefix-like name therefore cannot authorize recursive deletion of a directory tree.

### Reviewer artifacts and Windows cache cleanup

#497 deletes the .review tree, including agent logs, reviewer findings, spec matrix and session instructions. This is administrative housekeeping, not product behavior. The last available reviewer artifacts are at #496; later commits are assessed from their diffs and PR-level GitHub evidence.

#500 introduces a Windows-only retry wrapper around cache workspace RemoveAll, with delays of 25, 50, 100, 200, 400 and 800 ms. Non-Windows remains a single attempt. The code retries any non-NotExist Windows error rather than only a narrowly classified sharing violation; retries are bounded. The same commit raises the go.mod directive from Go 1.26.11 to 1.26.12. #499, #501 and #503 are validation-marker commits with no changed files; their historic Actions outcomes were not retrievable, so their titles are not treated as proof of a pass.

#502 adds test helpers for canonicalizing missing-leaf paths and comparing Windows paths case-insensitively. This addresses 8.3 short-name versus canonical long-path expectations. #504 is a formatting-only cleanup.

### #505: Settings > Storage and cache-management implementation

#505 is the main feature commit in this range. It adds usage grouped into thumbnails, update downloads, temporary files, photo-backup staging, mount staging and other; clear operations for safe categories; thumbnail byte and age preferences; optional cache clearing on soft logout; periodic maintenance; an 8 MiB health probe; free-space refusal/warnings on cache selection; thumbnail copy-forward and restart; diagnostics; a separate large-temp folder; portable-mode directories; and tdrive cache path|usage|clear CLI commands.

Several filesystem boundaries are deliberate: usage walks a pinned os.Root without following symlinks and caps work at 500,000 entries; stale deletion handles regular files in temporary/update categories and checks volume/file identity; photo-backup and mount staging are not clearable because they may contain data not yet uploaded. Staging selection rejects non-absolute paths, links and overlap with persistent data, then pins/revalidates the base and private TDrive-temp child. If staging is unavailable, temp creation falls back to the selected cache. Thumbnail copying uses pinned roots, regular files, no overwrite and mtime preservation.

The first implementation has follow-up issues and must not be mistaken for the final hardened state:

- **Health probe:** the repeated source string is shorter than the 1 MiB slice, so the original buffer construction panics. #507 replaces it with an explicit 1 MiB allocation.
- **Live scratch:** the first age-based cleaner considers age and file identity, not whether a long-running transfer still uses the file. A later live-temp registry is needed so active scratch files/workspaces survive age cleanup.
- **CLI concurrency:** the #505 process-lock check protects thumbnail clearing, but not temporary/update clearing. Later PR notes say every CLI clear is refused while TDrive is running.
- **Updater lifecycle:** the initial GUI update-clear path lacks the later refusal while an update is downloading, ready to install or installing.
- **Portable-mode errors:** the initial ApplyPortableMode silently abandons portable mode if creating data/cache directories fails. Later PR notes describe explicit read-only portable diagnostics.

The Storage UI shows category usage, low-space status, clear actions only for clearable categories, thumbnail size/age controls, a health check, staging selection/restart and diagnostics-to-clipboard. #506 adds DOM coverage for these interactions. #507 fixes the health-probe panic and makes the DOM test wait for the settings save to finish before testing. #508 regenerates Wails bindings. #509 documents the feature contract; documentation is not independent test evidence. #510 removes an unused thumbnail constructor; #511 improves the zero-removal message. #512 adds browser mocks and an E2E journey for usage, thumbnail clear and health test, while the wider staging/diagnostics flows remain in the DOM suite.

### CI evidence and assessment at #512

The owner comment posted 2026-12-11 22:21:56 UTC reports that the #512 run passed Tests/frontend build, Generated bindings, Static/vulnerability analysis, Race detector, Browser frontend contracts, Wails Linux, Wails Windows and Android. macOS, iOS and WebKit were still waiting for a hosted macOS runner. This supports 8/8 jobs that obtained a runner, not an all-platform 12/12 result. The marker commits #499/#501/#503 had no retrievable per-commit Actions result; a later 12/12 PR run belongs to a later commit, not #512.

### Overall assessment at #512

W-17 has a daemon-startup replacement-volume regression; W-18 exercises POSIX read-only and Windows non-directory-child failure modes; W-20 verifies foreign directories with owned-looking names survive cleanup. #500 adds bounded Windows deletion retries. #505 introduces a substantial storage-management feature, but #507 fixes an immediate health-probe crash and later work is needed for active scratch-file protection, CLI process locking and updater-state checks. The remaining range should inspect those hardening commits and the remaining Phase W/Phase Z work.

No local Go tests, builds, gofmt or frontend tests were run in this audit session.

## Commits 513–522 — live scratch protection, CLI/update guards, portable mode and final dependencies

### #513: test inventory documentation

#513 adds the storage test inventory to docs/architecture/cache-storage.md. It records the backend datadir/thumbnail/app/CLI tests, DOM tests and browser journey, including default Wails mock plans for the new bindings. Documentation only. The earlier checkpoint after #512 misidentified the next SHA: compare order places this docs commit at #513; live-temp code starts at #514.

### #514–516: process-local live-temp registry and lifecycle boundaries

#514 adds backend/datadir/live_temps.go. It tracks cache temp files and workspaces in a process-local map until explicit removal/release. This addresses a concrete failure mode in #505: an encrypted upload can be written once, then read slowly for more than 24 hours without changing mtime, so age alone would incorrectly classify it as stale. #515 hooks registry insertion into CreateCacheTemp, CreateCacheDir and staging-temp creation. The temporary category now sweeps both the selected cache and the configured TDrive-temp staging folder, while live names cause the walker to skip the file/workspace subtree. Removal paths release entries; ReleaseCacheTemp supports callers that move a temp file elsewhere. #516 deliberately reverts the live checks in CleanupCacheTemps/cleanupStagingTemps, leaving startup and sign-out crash cleanup behavior unchanged. The live protection is for age-based scheduled/manual cleanup, not crash recovery.

Two implementation details deserve follow-up scrutiny:
- The registry comment calls 4096 a maximum, but markLiveCacheEntry only prunes missing paths and always inserts the new name afterward. If 4096 or more entries are all still present, pruning removes none and the map continues to grow. The current test verifies pruning forgotten/missing paths, not the all-live-over-cap case. This is a soft cleanup threshold, not a hard memory bound.
- The registry is keyed by basename rather than full path. Created names use random tokens, so collisions across cache/staging roots should be extraordinarily unlikely, but the mapping does not encode path identity. This is not exercised by the tests.

### #517: refuse unsafe concurrent clearing

#517 closes the two missing protection paths from #505. The standalone CLI now checks the process lock before every supported clear (temporary, updates and thumbnails) and returns a conflict while a TDrive backend is active. The in-app updates clear also checks updater state and refuses during Downloading, Ready or Installing. This is the right distinction: an old verified payload may still be waiting for installation, and a CLI process cannot see the app's live scratch registry or updater state.

The implementation is present, but dedicated tests for these exact guard branches were not added in this commit or in the new datadir rigor test file. The inspected cmd/tdrive/cache_test.go tests help, command manifest and invalid arguments; internal/app/cache_maintenance_test.go tests restart, thumbnail copy, formatting and diagnostics. The #518 suite is primarily datadir-level. Final CI indicates the packages pass, but does not by itself prove those guard branches have targeted behavioral regression tests.

### #518: rigorous filesystem/race/leak suite

#518 adds backend/datadir/cache_rigor_test.go. Coverage includes active scratch and workspace retention through backdated sweeps, eventual removal after release, stale cleanup of the separate staging folder, symlink/dangling-link safety, missing/replaced marker fail-closed behavior and recovery, a cache base replaced by a symlink, concurrent create/write/sweep/remove with 16 workers × 40 rounds, concurrent cache-selection flips with 8 workers × 60 rounds, concurrent preference saves, malformed/oversized/linked configuration, unsafe staging folders, vanished staging fallback and pruning of forgotten live names. #520 adds the portable-folder writability case.

The final file contains 14 top-level Go Test functions (13 in #518 plus the portable test in #520); the final PR description says the suite has 16 tests. There are no t.Run subtests in the file, so the two-count difference should be treated as a reporting/counting discrepancy unless the author is counting individual cases from table/loop scenarios rather than test functions.

### #519–520: portable-mode writability and diagnostics

#519 makes portable mode probe both data and cache directories by creating, writing, closing and removing a temporary file before switching the process paths. If either location is not writable or the final component is not a real directory, the app stays on the profile paths and records an explanation. #520 adds coverage for writable, non-directory and read-only cases, then exposes the issue in the CLI path report and storage diagnostics. This corrects #505's silent fallback. The read-only permission case is not exercised on Windows or when tests run as root; the regular-file and successful write-probe paths remain covered.

### #521–522: documentation and security dependencies

#521 aligns docs/architecture/cache-storage.md with the hardened implementation and describes live scratch, temporary-folder cleaning, update-state refusal, portable writability and CLI process locking. It is documentation, not a behavior change. The owner first reports 8/8 jobs that obtained runners passing, then reports run 48895338455 on #521 fully green at 12/12, including macOS/arm64, iOS, WebKit and Windows Store.

#522 updates go.mod/go.sum. x/net moves to v0.64.0, x/crypto to v0.60.0 and related x/sync, x/sys, x/term, x/text, x/mod and x/tools modules are refreshed. The commit title calls out GO-2026-7051 and GO-2026-7052. The final PR description says these versions are the output of go get plus go mod tidy and align with the security updates in PR #6.

### Final verification and overall assessment

The final PR description for head 192927422396f664a18aa0919a0d433321d1c8d7 reports run 48970070991 passing every listed job: tests, generated bindings, static/vulnerability analysis, race detector, Browser and WebKit contracts, plus Windows, Linux, macOS, Android and iOS builds. The historical Actions run object was not independently retrievable through the available Actions lookup, so this final all-green status is attributed to the PR's verification text. The owner separately confirms 12/12 on #521 in issue comments. The PR body also reports go vet and the relevant backend/app/CLI package tests passing; those were not run locally in this audit.

### Final audit findings retained

1. **Potential stale-clear foreign-directory data loss:** #496 verifies that CleanupCacheTemps preserves a foreign directory named like an owned file temp. However, the distinct age-based RemoveStaleCacheFiles walker categorizes any top-level tdrive-* entry as temporary, descends into directories, and removes old regular descendants. A foreign directory named tdrive-upload-foreign-directory with an old nested file can therefore be traversed by the manual/scheduled age cleaner. The rigor suite tests symlinks and genuine tdrive-import crash workspaces but does not appear to test this foreign-directory case through RemoveStaleCacheFiles. This should remain an explicit unresolved safety finding until a regression test or stricter directory-ownership rule is added.
2. **Live-record size is not a hard bound:** maxLiveCacheEntries triggers pruning but does not prevent insertion when all existing paths still exist. If all entries are still live, the map grows beyond 4096; current tests cover pruning forgotten names, not hard-cap behavior.
3. **Guard coverage gap:** the CLI process-lock and app updater-state checks in #517 lack dedicated behavioral tests in the inspected cache-specific test files. A targeted test should prove conflict for an active process lock across all three CLI categories, and rejection of update clear for Downloading, Ready and Installing, plus allowance in idle/terminal phases.
4. **Rigor-suite count discrepancy:** final cache_rigor_test.go has 14 top-level Test functions (13 from #518 plus the portable test in #520); the PR body says 16 tests. This may count test cases differently, but it is not 16 top-level tests.

The implementation substantially closes the active-scratch, CLI concurrency, updater-payload and portable-writability gaps introduced by #505. The three code/test findings above mean the storage subsystem should not be described as having no remaining risks. The PR's final CI is reported green, but CI success does not resolve the uncovered foreign-directory and test-coverage concerns.

No local Go tests, builds, gofmt or frontend tests were run in this audit session.




