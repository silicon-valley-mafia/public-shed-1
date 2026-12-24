# Project tracker — TDrive PR documentation

## Objective

Document every commit in fork PRs #1–#19 with a deep analysis per PR and detailed commit-by-commit records. PR #9 uses an incremental ledger linked to PR #8 for the shared ancestor history.

## Historical checkpoint — 2026-12-21 (before PR #9)

- Destination: `silicon-valley-mafia/public-shed-1`, branch `main`, under `silicon-valley-mafia/TDrive/PRs/`.
- Source: `silicon-valley-mafia/TDrive`, branch `master`; source remains read-only for this documentation task.
- Completed audits: PR #1 (35/35), PR #2 (522/522), PR #3 (423/423), and PR #6 (7/7).
- In progress: PR #4. The destination commit ledger now contains 1,078 contiguous, uniquely SHA-labelled numbered records (#1–#1078), ending at the live PR head `aa116db5aac68eb72e04f0a2c99f4c89200811dd`. This checkpoint extends the previous #898 checkpoint through #1078, including parallel parent branches. The compare inventory still reports 1,079; one compare-list SHA is unmatched to the numbered ledger, so no #1079 record is invented until it is identified.
- Live PR #4 metadata at this checkpoint: base `master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; head `integration/pr2-pr3` at `aa116db5aac68eb72e04f0a2c99f4c89200811dd`; 1,079 commits, 663 changed files, +90,198/−2,458; open, unmerged, not draft and marked mergeable. The exact base-to-head compare returned `ahead_by=1079`, `total_commits=1079`, and the expected merge base. The numbered ledger has 1,078 entries; one SHA-level mismatch remains under reconciliation.
- PR #4 deep analysis remains an interim architecture/status summary. Commit-level records run through #1078, which is the current head SHA. The compare count is 1,079; one compare SHA remains unmatched to the numbered ledger. Earlier ledger entries were not all independently re-audited in this session.
- CI limitation: historical Actions statuses in the source history are attributed to AGENT-LOG/REVIEW snapshots unless independently retrieved terminally. This documentation pass did not independently verify terminal all-platform results for the #721–#1078 URL-import, Archive, Copy to, encryption, mount and Storage changes. Many commits are `[skip ci]` or empty CI triggers; neither is evidence of a pass. No local Go, frontend, race, build or Wails-generation tests were run in this documentation pass.
- Outstanding after PR #4: PR #5 and PR #7–#18. PR #5 is a closed, unmerged, draft scratch timing baseline for PR #3; it must not be treated as an integration PR.
- PR #3's later completion entry and its 423-heading ledger supersede the stale earlier checkpoint below. Its final audit count is 423/423, not 112/423.
- Inventory discipline: verify pagination count, exact PR base ancestry, and current head for each PR. Re-run the compare if a PR head changes; do not treat PR body claims or CI handover notes as independently observed results.

## Completed PRs

### PR #1
- Source: https://github.com/silicon-valley-mafia/TDrive/pull/1
- State closed, merged=false; temporary mirror of upstream #201, explicit never-merge instruction.
- 35/35 commits diff-audited; head `727859742a5fb217bc80ed8018e73d85521413ee`.
- Summary `PR-01/analysis/DEEP-ANALYSIS.md`; destination commit `a7066d548d02938b65d4ce9f22fc374a5bef054f`.
- Commit log `PR-01/commits/COMMITS.md`; destination commit `9b3ed58fcd622c0b2ea0caa6ef98718cbd87ef8e`.

### PR #6
- Source: https://github.com/silicon-valley-mafia/TDrive/pull/6
- State open, merged=false; head `f326ed332eb84fd7de4fc7455a11306ffc729b96`.
- 7/7 commits diff-audited; metadata count matched endpoint inventory. CI run `48970023631` confirmed completed/success.
- Summary `PR-06/analysis/DEEP-ANALYSIS.md`; destination commit `826609e53ef67970fe99aa75914fc6ca58c66ee6`.
- Commit log `PR-06/commits/COMMITS.md`; destination commit `9473db2f82824cbabe51395f8542520fcf3efbe0`.

## Inventory and cross-PR relationships

| PR | Head | GitHub compare total commits | Audit status |
|---:|---|---:|---|
| #1 | `727859742a5fb217bc80ed8018e73d85521413ee` | 35 | Complete |
| #2 | `192927422396f664a18aa0919a0d433321d1c8d7` | 522 | 522/522 diff-audited; complete |
| #3 | `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a` | 423 | 423/423 diff-audited; complete |
| #4 | `f5be48ef62bdcb4ee7858ca54431c932405bbdd0` | 1090 | 1,090/1,090 compare SHAs documented (1,089 numbered + 1 supplemental source-position #698 record); latest CI aggregate failed with WebKit/iOS/macOS cancelled and Windows Store skipped |
| #5 | `44fd5662d66da797778df3a58a6f1a14f37856a1` | 423 | 423/423 documented; closed, unmerged scratch timing baseline for #3 |
| #6 | `f326ed332eb84fd7de4fc7455a11306ffc729b96` | 7 | Complete |
| #7 | `e996883b3bc883ed0d43fb16c09762ab19704d5b` | 953 | 953/953 compare SHAs documented (952 numbered + 1 supplemental source-position #698 record); CI-only mirror |
| #8 | `9952dce3f8a3bd1f5d1a43540ac4068ec33ee07f` | 956 | 956/956 compare SHAs documented (955 numbered + 1 supplemental source-position #698 record); CI-only settings polish |
| #9 | `b9d4558c4c1b6d01638bd611456678748a78037b` | 984 | 28 incremental commits documented; 984/984 cumulative SHA coverage; CI/artifact unverified; do not merge |
| #10 | `6aeea5a3209a571ff5cca5c38dae6ea8cab191cf` | 986 | 3 incremental commits documented; 986/986 cumulative SHA coverage; CI/artifact unverified; do not merge |
| #11 | `5ab2662eb4eb5c6da78c4ce83b9f194ea3777c06` | 1027 | 42 incremental commits documented; 1,027/1,027 cumulative SHA coverage; CI/artifact unverified; do not merge |
| #12 | `91289dc9c28bfe187a4e9eb3853122d368eb6a2e` | 1029 | 3 incremental commits documented; 1,029/1,029 cumulative SHA coverage; screenshot predates inset fix; CI/artifact unverified; do not merge |
| #13 | `95d6ecf5357d470ea7dd9bf6fdabac5838447794` | 1074 | 46 incremental commits documented; 1,074/1,074 cumulative SHA coverage; CI mixed (WebKit failure; run cancelled); do not merge |
| #14 | `f89ace616c49c9fbc02d4aa95fcd1ea9971369d2` | 1072 | 3 incremental commits documented; 1,072/1,072 cumulative SHA coverage; CI failed Windows dependency verification; do not merge |
| #15 | `08abcf76b1a582d35a4cc48b484856b5ab6d4a9d` | 1073 | 3 incremental commits documented; 1,073/1,073 cumulative SHA coverage; 24 desktop locales updated; CI cancelled after Linux AppImage smoke auth failure; do not merge |
| #16 | `0242914400ed5a1b7fcefba01fdf6045995e5dc6` | 1073 | 2 incremental commits documented; 1,073/1,073 cumulative SHA coverage; CI failed Linux AppImage smoke BuildKit pull; do not merge |
| #17 | `47ed560a8bf01ae2cfdd6ddc445c94b84bc83267` | 1077 | 5 incremental commits documented; 1,077/1,077 cumulative SHA coverage; workflow marked failure but all completed checks passed; do not merge |
| #18 | `05b5435378ec766fadf4dbeae2aba6f14f27396f` | 1075 | 2 incremental commits documented; 1,075/1,075 cumulative SHA coverage; #1074 exact PR17 tree replay; #1075 pending-create/hard-delete/Android fixes; run-level CI failure unexplained; do not merge |

| #19 | `fffaf4b61478811222048ba5cf700e3bfdf779bf` | 3 | 3/3 commits diff-audited; public Google Drive compatibility added in #3; latest exact-head CI failed in govulncheck, with macOS/iOS cancelled and Windows Store skipped; closed, draft, unmerged, do not merge |

## Important integration guidance

- PR #2 and #3 descriptions say PR #4 combines them. Merge either #4 alone or #2 and #3, not all three.
- PR #6 can be merged independently in any order.
- PR #5 is a scratch timing baseline for PR #3; it says it should be closed and its branch deleted.
- PR #7 says tests passed and `integration/pr2-pr3` was fast-forwarded to its head.
- PRs #8–#18 are described as CI-only/scratch stages and generally explicitly say not to merge; document the purpose without confusing staging with integration.

## Handover procedure

At session end, update completed totals, last audited SHA, next SHA, gaps and destination commit IDs; refresh README and this tracker; update durable memory. At session start, reread both and verify destination branch head. Never call a PR complete until every compare commit and diff is documented.

## PR #2 detailed-audit checkpoint — after commit 016

- Audited commit count: 16 / 522.
- Last audited SHA: 9959e85aa2b5d1275f164c26dcdebbdaad9111d7.
- Next commit: 9c9b2297e457fe2387b664391777aa59d8e76410 (verify photo-backup staging after writes).
- Commit docs now cover the propagation of safe temp cleanup to WebDAV, upload, rendition and encryption paths; descriptor-rooted deletion for temp cleanup and startup cleanup; opened-root updater pruning and stop-on-volume-loss; and photo-backup staging rooted directory operations.
- The new root-relative helpers reduce pathname re-resolution risks but must not be treated as proof that all later code paths are hardened; keep auditing follow-up diffs and regression tests.
- CI comments still provide author-reported 12/12 success on 4930f95; direct Actions verification remains outstanding. No tests run in this documentation session.


## PR #2 detailed-audit checkpoint — after commit 024

- Audited commit count: 24 / 522.
- Last audited source SHA: c718b5335d9c36b68f58ad2d8a781e90e220ed42.
- Next source commit SHA from compare inventory: 798c3f8d2c4f7bb4b6af7e2d119e336f47ad5fd6.
- Newly documented sequence includes post-write file identity validation and cleanup idempotency for photo-backup staging; opened-root thumbnail eviction/crash-temp cleanup/Clear and its path-replacement regression tests; and opened-root updater partial-download creation, cleanup and final publication.
- Commit-level details, exact hashes and dates are in PR-02/commits/COMMITS.md. Deep analysis now includes the cross-commit patterns through commit 024.
- Author-reported PR CI success on 4930f95 remains unverified through direct Actions API. No tests were run during this audit.
- Commits 25–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 032

- Audited commit count: 32 / 522.
- Last audited source SHA: 0905ae9a5f37b41d1f4dc4220d1282f4fbb80498.
- Next source commit: ee1970a4039cc2827fb54246ea5432a2d58a0feb.
- Commits 25–32 cover the rooted updater download import and replacement-path test, updater directory creation through pinned parents, custom cache child creation through an opened base, root-relative random temp creation, handle-based directory chmod, and an absolute Name() compatibility test.
- A potential contract issue is recorded at commit 032: the new test expects an absolute os.File.Name(), but commit 030 visibly changes creation to root.OpenFile with a basename and contains no shown conversion. Later implementation commits must establish whether this is fixed or intentionally changed.
- The earlier next-commit typo has been corrected to the actual compare-inventory SHA.
- CI author-claims and lack of test execution are unchanged. Commits 33–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 040

- Audited commit count: 40 / 522.
- Last audited source SHA: 566b93e0eed2f0fac38633070ceadf5a6042216d.
- Next SHA must be verified against compare page 3; do not rely on the provisional value in the commit log.
- Commits 33–40 document opened-root updater payload deletion; opened-base volume validation and direct-child temp ownership; the broad thumbnail-cache opened-root refactor; a compile fix; Put path-replacement coverage; a concurrent same-key publication correction; best-effort directory chmod restoration; and symlinked thumbnail-parent rejection.
- Commit 040 also removes explicit thumbnail temp-file Sync. Its motivation is not stated in the commit message; durability/performance impact is called out, not inferred.
- No tests were run in this documentation audit. PR comment CI report remains author-provided and not independently verified by Actions.
- Commits 41–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 048

- Audited commit count: 48 / 522.
- Last audited source SHA: 652aab63a0d1e2dc9943412a3eb4927b7a809e78.
- Next source commit from compare page 3: a7ace013e15e6aaf0dfc2a5393e721b0438e474d.
- Commits 41–48 cover thumbnail parent-chain validation; datadir.OpenCacheFile and cache-owned upload descriptors; import-only repairs; explicit source ownership tracking; disabling path-reopening resumable uploads for cache-owned sources; symlink-direction tests; and updater payload verification through pinned roots.
- The installer still ultimately receives a path after verification in the code reviewed so far. Keep the installer handoff race as an open audit question until later commits resolve or explicitly accept it.
- No tests were run in this audit. Author-reported PR CI remains unverified through the Actions API.
- Commits 49–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 056

- Audited commit count: 56 / 522.
- Last audited source SHA: ca563f117c660e7df4fc685edf9769b8ded53e19.
- Next source commit from compare page 3: 7690ab93eeecdd059b9e1bc879466dd197e60a13.
- Commits 49–56 cover canonicalized cache-root comparisons for path aliases; ownership-aware cleanup for source-local fallback temps; migration of encrypted and multipart cleanup call sites; returning cleanup errors; cache symlink escape rejection; external-path classification order; CI cancellation of superseded PR runs; and thumbnail descriptor closure/index preservation on transient volume loss.
- Owner-aware cleanup semantics are now distinct: RemoveCacheTemp is cache-only/direct-child; RemoveTempFile can remove external source-local scratch and only requires selected-volume validation when the file is cache-owned. Follow later call sites to see whether returned cleanup errors are handled or intentionally ignored.
- No tests were run in this audit. The author-reported PR CI remains unverified through the Actions API.
- Commits 57–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 064

- Audited commit count: 64 / 522.
- Last audited source SHA: a1a975726e6bfe20307e166092ae588619b88351.
- Next source commit from compare page 4: 89c1dacc74261c5625b19e8f217fafef1d449e46.
- Commits 57–64 cover shared persisted cache preference loading for the GUI and CLI daemon; canonical path assertion correction on Windows; fail-closed handling for invalid preferences; thumbnail index preservation through transient volume loss; concurrent replacement-safe index invalidation; indexDirty rebuild after interrupted publication; pinned-root Has checks; and selected-volume-pinned thumbnail eviction. CI's targeted backend package list gains datadir and thumbnail.
- Shared loader preference reads are still unbounded at commit 057; commit 067 later addresses size and safe preference-file access. Keep that follow-up linked when auditing.
- No tests were run in this documentation audit. The PR comment's 12/12 CI statement remains author-reported and Actions verification is pending.
- Commits 65–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 072

- Audited commit count: 72 / 522.
- Last audited source SHA: 9606f6a750e415a7acedbaecaec20306967d36c6.
- Next source commit from compare page 4: c8605dc8d7d93534be268d7e0e2e7393eeb1c4ff.
- Commits 65–72 cover inode identity in thumbnail LRU entries to block eviction of unindexed replacements; atomic cache preference replacement on Windows; bounded (4 KiB) and identity-pinned persisted preference reads; copying checksum-verified update bytes from a pinned cache descriptor into a private temp beside the install target; and preserving this active verified staging temp during Linux, macOS and Windows installer staging cleanup.
- The commit 048 concern about path-based installer handoff is addressed by commit 068: installer receives a local verified copy sourced from the pinned descriptor, rather than the removable cache path.
- The earlier Windows preference remove-before-rename risk from the initial cache feature is addressed by commit 066.
- No tests were run during this documentation audit. PR comments' 12/12 result remains author-reported; Actions API verification pending.
- Commits 73–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 080

- Audited commit count: 80 / 522.
- Last audited source SHA: 824eaebea09c5df54c47d18fb36d4bc7e102c267.
- Next source commit from compare page 5: d78700ffc8bf798332e58372ff03604975a931cf.
- Commits 73–80 cover retaining verified downloads when local staging fails; formatting; test fixture correction for service target snapshot; source-local temp cleanup through symlinked directories with opened-directory identity checks; a target-loss-after-Check regression test; cache-preference CI/test-helper corrections; and complete thumbnail accounting when stale temps cannot be removed or directory traversal is incomplete.
- Commit 080 changes thumbnail admission policy: if the cache cannot build a complete index, writes are rejected rather than risk exceeding the configured budget. Stale files that cannot be cleaned are counted as overflow.
- The 1–72 commit documentation was restored from earlier verified Git blobs and validated as 72 sequential unique entries before this append. The current commit log now contains entries 001–080.
- No tests were run during this documentation audit. Author-reported PR CI remains pending independent Actions verification.
- Commits 81–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 088

- Audited commit count: 88 / 522.
- Last audited source SHA: cba49a388fd615f13799698a3a76ecefde21b1e5.
- Next source commit from compare page 5: 3c5e314a4b379abcbd0204603bab78110d84e3af.
- Commits 81–88 cover a real-shard unreadable-scan fixture; marking thumbnail indexes dirty when temp cleanup fails after volume loss; serializing thumbnail publication and eviction under one mutex; removing the now-obsolete earlier eviction-race test; rejecting descendant-shard ENOENT as an incomplete scan; opening thumbnail reads relative to pinned cache roots; updating stale-lookup test timing; and documenting read/index-recovery invariants.
- The global cache mutex now covers filesystem work in the thumbnail publication critical section. This closes the checked-old-entry/unlink-after-replacement race but increases contention and requires care that validators/test hooks do not re-enter cache methods.
- The cache scan now treats only a missing cache root as an empty cache; missing descendants leave the index dirty and write admission blocked.
- No tests were run during this documentation audit. Author-reported PR CI remains pending independent Actions verification.
- Commits 89–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 096

- Audited commit count: 96 / 522.
- Last audited source SHA: 9a1aee1aa6d1af71e1b6ea3b8862cd62fd60197b.
- Next source commit from compare page 5: 0bfb31d496e2460a50095fdf0893ab8345fe155e.
- Commits 89–96 cover retaining thumbnail indexes after unsafe shard errors, rejecting incomplete file reads, making apt setup resilient, binding thumbnail hits and LRU touch to the indexed inode/generation, validating the cache volume after index traversal, correcting the post-walk test injection point, and configuring AppImage Buildx host networking while retaining network-isolated runtime testing.
- The AppImage builder uses temporary host networking to install packages; do not describe the final smoke runtime as network-enabled. It still runs with --network none.
- No tests were run during this documentation audit. Author-reported PR CI remains pending independent Actions verification.
- Commits 97–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 112

- Audited commit count: 112 / 522.
- Last audited source SHA: 469c74a8498a7e499457d486038eb8f2fd216e7a.
- Next source commit: retrieve from compare page 7; do not infer from an incomplete page response.
- Commits 101–112 cover restoring native cache tests; Windows metadata and opened-root identity tests; explicit ErrCacheUnavailable state; propagation of unavailable-cache semantics through thumbnails, uploads, cache-source classification and temp cleanup; distinction between any explicit override and a custom marker-validated removable volume; video-thumbnail workspace cleanup/recreation; native CI coverage; and Windows path architecture documentation.
- Exact subject/file metadata for commits 109–112 remains flagged in COMMITS.md for re-verification before final PR sign-off.
- The unavailable-cache state is deliberately different from an absent preference: absent preference may use platform default; an unavailable/unsafe preference must not fall back.
- No tests were run during this documentation audit. Author-reported 12/12 PR CI remains unverified through Actions.
- Commits 113–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 120

- Audited commit count: 120 / 522.
- Last audited source SHA: e16237180ea9c60bf8bcd6d22c3b3bb38da565a1.
- Next source commit from compare page 7: 4393ff2a30af28b4dfa523ac40190beda10d9099 (fix: scope native photo staging to iOS).
- The source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 113–120 cover a filesystem-inode-reuse test correction; disabling thumbnail disk caching when the default cache root is unavailable; default-cache/persistent-data overlap rejection; canonicalizing a longest existing path prefix for missing-child symlink aliases; correction of the symlink test target; native auth logout fixture/CI updates; updater fail-closed behavior on default-cache conflicts; and macOS-specific cache-path symlink test setup.
- Metadata for commits 109–112 was rechecked and corrected in COMMITS.md. Exact subjects and file paths are now recorded.
- Deep analysis was extended with the default-cache boundary and missing-child symlink findings.
- No tests were run during this documentation audit. The PR discussion's 12/12 green claim remains author-reported pending direct Actions verification.
- Commits 121–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 128

- Audited commit count: 128 / 522.
- Last audited source SHA: d435d74ff4756eda44d0017f240c82ff9324cf6b.
- Next source commit from compare page 7: 4954dcd016e274f78462ff6f3bae7e333901bc4b (feat: trace Windows cache resolution and writes).
- The source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 121–128 cover iOS-only native Photos staging ownership; Windows environment-variable casing and default/custom cache junction tests; a shared os.SameFile-based PathsOverlap helper reused by photo-backup validation; profile-specific default Windows cache paths for nonstandard APPDATA profiles; profile-aware cache ownership classification; and use of datadir.CacheDir in auth logout test setup.
- The conventional Windows APPDATA/LOCALAPPDATA layout keeps the historic LOCALAPPDATA/TDrive cache path. Nonstandard APPDATA profiles get a hashed profile-specific sibling under LOCALAPPDATA; the old shared directory is not migrated/deleted by this change.
- Deep analysis now records both the Windows junction alias-detection mechanism and profile cache isolation.
- No tests were run during this documentation audit. PR comment CI's 12/12 success report remains author-reported pending direct Actions verification.
- Commits 129–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 140

- Audited commit count: 140 / 522.
- Last audited source SHA: 1166102dc69f79823f9f91c2e2063040c58ec17e.
- Next source commit: 0de35ebfa717864c2e1b05d72556986f0e12dd08 (test: cover destination-local staging classifications).
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 129–140 document cache root/environment tracing, write-component byte telemetry, privacy-safe error classes, profile-hashed video temp workspaces, WebDAV/encryption/rendition/photo-backup/archive/mpv staging instrumentation, pinned-root logout cleanup, updater staged-file metadata corrections, and destination-local download telemetry.
- The destination-local category now distinguishes downloads staged beside the user's chosen destination from cache writes, source-local upload staging, OS-temp workspaces and installer-target handoff.
- Deep analysis was extended through commit 140. The commit log checkpoint records the exact next SHA.
- No tests were run during this documentation audit. PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- Commits 141–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 148

- Audited commit count: 148 / 522.
- Last audited source SHA: 8947ec853892587ec32136b27e8e85b1aa273801.
- Next source commit from compare page 8: 784f76cd32ebc1afc3b3fc6d26dffa99b293e615 (fix: classify file symlinks through cache junctions).
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 141–148 cover destination-local telemetry classification tests and publication failure logging; distinct ErrPathOutsideCache versus ErrCacheUnavailable upload semantics; untrusted-marker fail-closed behavior; an independently verified empty commit 144; corrected error-class assertions; Windows junction-aware cache ownership classification; cache-root canonicalization fallback for junction spelling; and architecture documentation.
- Empty commit 144 has zero file changes and the same tree SHA as its parent. It is logged as a no-op commit, not test coverage.
- Deep analysis now records the upload fallback distinction and the potential breadth of canonicalExistingDirectory's EvalSymlinks fallback.
- No tests were run during this documentation audit. PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- Commits 149–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 156

- Audited commit count: 156 / 522.
- Last audited source SHA: 0fd443f39da12e73fcbe8dd4803b9dd2f023b19c.
- Next source commit: d53eb21f3bd09dd4b265646b5efa36d328c4fa7a (F1: add Use default cache location).
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 149–152 extend Windows junction identity classification to file-symlink targets and test the physical path under a junction ancestor.
- Commits 153–156 introduce reviewer-owned process documents: Round 1 review findings F1–F9, test tasks T1–T6, the four-code-commit CI budget, an ordered GO directive, and GO/STOP/WAIT authority rules.
- The Round 1 review is a historical snapshot at commit c999a554 (152 commits): all F1–F9 and T1–T6 were OPEN at that moment. Do not infer final status from those initial labels; follow the later agent logs, review rounds and CI evidence.
- The commit log documents commit 144 as a verified empty commit with the same tree as its parent.
- Deep analysis now distinguishes implementation changes from review governance and records the historical initial review state.
- No tests were run during this documentation audit. PR discussion's 12/12 success report remains author-reported pending direct Actions verification.
- Commits 157–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 160

- Audited commit count: 160 / 522.
- Last audited source SHA: d2abe4d99aae05aa5292d6d6d909a2d73594d5d4.
- Next source commit from compare page 9: d8b7c9dc39677b3226926ae5bf28fdcbe1823777 (reviewer F1a check; new F1b localization defect).
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 157–160 implement the Use default cache location action, document three reviewer-found defects, reprioritize F1a ahead of F2, and fix desktop-only visibility, generated binding comments and locale strings.
- The F1a patch also modifies unrelated existing strings in some locale catalogs with apparent garbled/replacement-character text. The next review commit identifies this as F1b; restoration is still pending at this checkpoint.
- F1 is not yet marked reviewer-VERIFIED based solely on the code commit. The next review round must be read for reviewer status and F1b restoration.
- No tests were run during this documentation audit. The PR's author-reported 12/12 result remains unverified via direct Actions API.
- Commits 161–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 184

- Audited commit count: 184 / 522.
- Last audited source SHA: 70aa21981bbd6e18512f3850de722bbe18e4793b.
- Next source commit: 0176c44209d2b7575f9aad7e879b0b7f5137aede (docs: clarify RAM disk cache recovery and staging).
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 177–184 record the reviewer check of F2a and two follow-ups; the updated directive; the exact cache-folder error-format test; a Svelte DOM wait fix; agent-log completion and F3 fail-closed policy decisions; and F4 mount-writer staging through datadir.CacheDir.
- F3 decision: retain marker validation; do not recreate a missing marker on an empty writable path. A rebooted RAM disk must be selected again to establish a marker on the actual mounted filesystem.
- F4: mount writer now uses the central cache resolver rather than os.UserCacheDir. A complete inventory of all disk-heavy paths remains to be checked.
- F2a follow-ups were recorded as implemented but test execution blocked in the agent log; no local tests were run in this documentation audit.
- First F6 CI run 47999804635 remains red on four jobs; F6a corrections have not yet been validated by a later CI result at this checkpoint.
- Commits 185–522 remain unaudited; do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 208

- Audited commit count: 208 / 522.
- Last audited source SHA: f2df4839a224d193517497023a91c63881fcaadd.
- Next source commit: 315e60287a94c221bf131f8ada25286a1921985b (docs: record CI run 263 job results).
- Compare page 11 verified the next contiguous sequence: commits 209–220 begin with CI run 263 evidence, then tighten previous-cache cleanup root pinning, profile-specific root resolution, deduplication and journal-base validation.
- Source PR remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 201–208 schedule current/prior cache roots before preference changes, add logout cleanup, correct the F4 mount-staging path and retain read/remove-only legacy staging for persisted mount-write records, isolate global test state, redesign cleanup as one bounded retry journal, and add tests for marker mismatch, same/active root, symlink child, unavailable volume, pending mount staging and five-attempt exhaustion.
- The initial marker-test helper was incorrect in commit 203 and is corrected in commit 208. The first journal append bug (missing journal treated as error) is also fixed in commit 208.
- F5 journal limitations at this checkpoint: file updates still use pathname-based config-dir operations; records are dropped after five failures even if old data remains; exact legacy staging recovery needs further end-to-end verification.
- CI 259 was cancelled overall despite several successful jobs. Runs 260–263 were recorded as cancelled/queued after CI budget violations. Source agent reports native Go tests blocked locally; this audit did not run tests.
- Commits 209–522 remain unaudited. Do not mark PR #2 complete.


## PR #2 detailed-audit checkpoint — after commit 216

- Audited commit count: 216 / 522.
- Last audited source SHA: d22ba2e05fb323db74a1d7b6fed503776c641ef6.
- Next source commit: b87c57c0ac89c3e250e4b9a13fe40453e5555533 (reviewer check of the F5/F4/CI batch).
- Source PR remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 209–213 record the run 263 compile failure and fixes: pin the old cache root as an os.Root, derive default cleanup roots from the profile-aware resolver, deduplicate journal records and reject relative bases.
- Commit 214 records run 264 as cancelled overall with compile failures on its older head; commit 215 records eight successful run 265 jobs but cancelled macOS/iOS/WebKit jobs. Do not call either aggregate workflow fully green.
- Commit 216 identifies F5-2a: cleanup must preserve the exact profile-specific cache directory leaf. Reconstructing Base/TDrive can delete another Windows profile's cache. F5-2b malformed-journal quarantine and F5-2c cross-process journal serialization are also assigned.
- Agent's Phase A DONE note in commit 215 is explicitly superseded by reviewer commit 216: Phase A is not verified until these F5-2a/b/c issues and required platform checks are resolved.
- Deep analysis records the cross-profile deletion risk and CI evidence distinctions.
- No tests were run during this documentation audit. Commits 217–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 220

- Audited commit count: 220 / 522.
- Last audited source SHA: 924c229d08cd9a3be597f2897b3736462b781a48.
- Next source commit: d19920799446f6fce06ebe97d61ab3e34494e7b0 (docs: record F5-2 follow-up and CI accounting).
- Source PR remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 217–220 record the reviewer blocker and implementation of exact-leaf deletion for profile-specific Windows cache roots; malformed journal quarantine; and in-process serialization of journal schedule/cleanup.
- F5-2a: cleanup now stores Base and exact Directory leaf, accepts only TDrive or TDrive-profile-<32 lowercase hex>, and tests that removing one profile cache preserves a sibling conventional TDrive cache.
- F5-2b: malformed journals are moved to a timestamped .bad quarantine file and startup continues; only one prior bad file is retained. Quarantine still uses path-based operations in persistent data and quarantines the whole journal.
- F5-2c: a package-level mutex protects read-modify-write across goroutines within one process; cross-process safety relies on the application invariant that GUI and CLI daemon cannot own the same data directory simultaneously.
- The reviewer’s F5-2a/b/c findings are not marked verified merely because the agent commits landed; further review and CI evidence are required.
- No tests were run during this documentation audit. Commits 221–522 remain unaudited.


## PR #2 detailed-audit checkpoint — after commit 228

- Audited commit count: 228 / 522.
- Last audited source SHA: 67fa4e7049b1dd1afe28cc616af2e2a7a83a0734.
- Next source SHA: retrieve compare page 12, commit index 8 (the ninth entry in that page); do not infer it from a partial result.
- Source PR remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; compare inventory remains 522 commits.
- Commits 221–228 conclude the F5 journal review loop: exact profile-specific cache leaf, malformed-journal quarantine, in-process journal serialization, reviewer check, WAIT/GO handover, CI evidence and Phase A verification.
- Commit 228 records Phase A VERIFIED after nine successful job groups; iOS and WebKit were still queued in that snapshot. Do not mark those jobs passed.
- The exact subjects and changed-file metadata for review/log-only commits 221, 222, 224 and 225 remain explicitly flagged for re-fetch before final PR sign-off.
- F5-2c uses a process-local mutex and relies on GUI/CLI single-owner semantics; this is not a cross-process file lock.
- No tests were run during this documentation audit. Commits 229–522 remain unaudited.

## PR #2 detailed-audit checkpoint — after commit 236

- Audited commit count: 236 / 522.
- Last audited source SHA: 7af36d85eda0eef270cf1e20e0bad41b7dfa3446.
- Next source commit: ed6dfb0ee5bb7097b922990f223531865378f0fb (#237, test: reject staged cleanup paths inside app data).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- The commit ledger now covers 221–236. This repairs the prior ledger/tracker mismatch: the deep-analysis file had already recorded the checkpoint at 228 while COMMITS.md and the tracker stopped at 220. Metadata for commits 221, 222, 224 and 225 was re-fetched and is no longer pending.
- Phase A was reviewer-VERIFIED at commit 228 based on nine successful job groups; iOS and WebKit were still queued and Windows Store sideload was skipped in that snapshot.
- Phase B localization, including the active-locale state correction, is documented through commit 233. Phase C and the remaining 286 commits are unaudited.
- The previous-custom-cache mount staging resolver is introduced in 235 and corrected in 236 to use nested OpenRoot handles. Continue checking downstream adapter consumption of returned legacy path strings and the behavior when the pending cleanup journal cannot be read.
- No tests were run during this documentation audit. Do not report source regression tests as passing on the basis of their presence alone.

## PR #2 detailed-audit checkpoint — after commit 244

- Audited commit count: 244 / 522.
- Last audited source SHA: dab4ae474a77238a95835505f5f7b81699d81cea.
- Next source commit: 66cada4ee44f31abf3b17271b22f5a2a0044eda1 (#245, feat(memory): persist validated memory limit preferences).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- The commit ledger and deep analysis now cover 237–244. The tracker and README totals have been updated to 244/522; 278 PR #2 commits remain.
- Commits 237–242 add the persistent-data overlap guard and recovery-root tests, but include an accidental 1,664-line test-file deletion in 237. Run 270 failed with an unexpected-EOF syntax error. Commit 241 restored the complete file and 242 re-added the intended tests. No green rerun is established in this batch.
- Phase R is added to the reviewer/owner work queue at 240. Commit 243 records the memory inventory and proposed 70% reservation / 30% runtime reserve split, while explicitly raising GUI/daemon process coordination and native decoder memory as open architecture questions.
- Commit 244 adds cross-platform RAM detection and a pure Auto/preset/Custom calculator. The shared reservation manager, persistence, debug.SetMemoryLimit wiring and consumer integration are not implemented yet in this commit.
- No tests were run during this documentation audit. Do not report source regression tests as passing based solely on their presence.

## PR #2 detailed-audit checkpoint — after commit 252

- Audited commit count: 252 / 522.
- Last audited source SHA: 997219585a878863c33af8f9dbefffd3462b6d39.
- Next source commit: f834ffc21bb02224d8f8db054d39b2a36dfa0ca7 (#253, fix: resolve memory limit bindings dynamically).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commits 245–252 document preference persistence, mobile/desktop Storage controls, the R1 audit, source-backed GUI/daemon lock ownership and the first Go runtime application.
- The reviewer withdrew the proposed 70/30 process split because processlock proves the GUI and daemon cannot run concurrently for the same data directory. The active lock owner gets 100% of the configured setting.
- At commit 252, GUI startup and Settings save apply debug.SetMemoryLimit, but backend/daemon/server.go has an unused memorylimit import and no apply call. The frontend generated bindings also still lack GetMemoryLimit/SetMemoryLimit. Treat both as unresolved blockers at this commit.
- The R2 reservation manager and consumer protections (media cache aggregate LRU, image/thumbnail pixel reservations and fMP4 segment cap) remain outstanding. Native decoder/WebView memory is explicitly outside the Go soft limit.
- New non-English desktop-catalog entries are English fallback strings; translation completion is not established.
- Commit 252 is the first non-[skip ci] code commit after the reviewer instruction, but this documentation audit did not obtain a successful Actions result for it.
- No tests were run during this documentation audit. Source tests are recorded as additions, not as independently passing.
- Commits 253–522 remain unaudited (270 commits).

## PR #2 detailed-audit checkpoint — after commit 260

- Audited commit count: 260 / 522.
- Last audited source SHA: d0108fae8da6dc267d56f4ff69f886c767d678e6.
- Next source commit: 716001239deac30002fc9ed7f3c8b043f4174083 (#261, docs: preserve next-session TDrive workflow instructions).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- The commit ledger and deep analysis now cover 253–260; this checkpoint is 260/522, with 262 commits remaining.
- Commit 257 applies the three-file Wails-generated binding diff from CI run 48062138466 in a dedicated bindings-only commit.
- Commit 254 wires daemon startup to ApplyFromFile; commit 258 extracts/tests both GUI and daemon startup helpers and corrects the three GUI persistence test paths to use datadir.Dir().
- Run 272 / 48062138466 is reviewer-RED: three internal/app failures across Linux tests/frontend, Windows Wails and targeted race. Static/vulnerability analysis, Android, Linux Wails and Browser contracts passed; iOS, Darwin and WebKit were cancelled; Windows Store was skipped. The Generated bindings job failed with the expected diff, subsequently applied in commit 257.
- Commit 258's fixture corrections and startup-helper tests landed after run 272; no passing workflow for that corrected head is established in this checkpoint.
- GUI/daemon remain mutually exclusive under processlock; the active owner gets 100% of the total. Settings now says the value applies immediately to the current process and is used by the background service on its next start.
- R1 preference/runtime integration is substantially wired, but clean CI confirmation is outstanding. R2's shared reservation budget, aggregate media range-cache cap/LRU, direct-image and thumbnail pixel reservations, and fMP4 segment cap/streaming remain outstanding.
- Memory-specific keys in the 24 non-English catalogs remain English fallback strings through commit 258; commit 264 and later must be checked for actual translations.
- No tests were run during this documentation audit. Source test additions are recorded but not independently marked passing.
- Commits 261–522 remain unaudited (262 commits).

## PR #2 detailed-audit checkpoint — after commit 268

- Audited commit count: 268 / 522.
- Last audited source SHA: 0b7549d952ee28fd270a01f2dbef8b1b76dd0c3e.
- Next source commit: 201279bd5ddc1d00e9257046aae3e48662a6ba53 (#269, fix: write memory preference through a pinned data root).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commit 261 records the four-code-commit CI cadence, generated-binding rule, read-live-directive requirement and append-only agent-log rule. Its run 48065158223 handover reports a Windows mountfs failure and several other jobs still in progress; direct Actions retrieval returned 404, so no clean R1 result is established.
- Commit 262 adds the GetMemoryLimit mock to the Storage E2E test. Commit 263 calls for CI; commit 266 later places a temporary hold on CI-triggering pushes until 17:45 UTC.
- **Phase B correction:** exact blob checks show all 24 desktop catalogs contain translated memory-setting values at commit 264; the earlier claim that Vietnamese and Chinese catalogs were omitted was incorrect. German and Dutch Maximum labels were the only remaining English fallbacks and are corrected in commit 277. The Ukrainian “Opening image…” U+FFFD regression remains.
- Commit 265 removes 158 lines from .review/AGENT-LOG.md, reducing it from 651 lines to 495 and violating the append-only rule introduced in commit 261.
- Commit 267 pins preference reads to an opened parent directory with os.OpenRoot and identity checks. Commit 268 adds a direct symlink rejection test. These are source-level improvements but were not independently run here.
- R1 remains substantially implemented but awaiting clean CI confirmation. R2 shared reservations, aggregate range-cache LRU, image/thumbnail pixel admission and fMP4 segment bounds/streaming remain outstanding.
- No tests were run during this documentation audit. Source test additions are not independently verified as passing.
- Commits 269–522 remain unaudited (254 commits).

## PR #2 detailed-audit checkpoint — after commit 276

- Audited commit count: 276 / 522.
- Last audited source SHA: fd2cbf8b70d3f97af09777c7a6d4cabaec40abe9.
- Next source commit: ec6214bbdc65f87e855b150acc1eefe6e8cc2c4f (#277, i18n: translate memory limit maximum in German and Dutch).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- Commit 269 attempts OpenRoot-based temp-file creation but introduces literal escaped newlines and missing imports; 270 has no changes; 271 fixes syntax/imports.
- Commit 273 rolls back OpenRoot-based writer creation and returns to os.CreateTemp plus path-based cleanup/replacement. Commit 276 removes the now-unused random suffix helper. Reads remain directory-rooted from 267; writes are not.
- Commit 272 records run 48097039728: frontend TS7053, plus unexplained bare internal/app failure in race and Windows Wails. The source log notes SQLite “out of memory (14)” during a failing startup test after early memory-limit application.
- Commit 274 moves memory-limit application after successful core.New in both GUI and daemon, adds tests to restore process-global runtime state and verifies that failed core startup leaves the old limit intact. It also fixes the TS7053 catalog typing.
- Commit 275 reports run 48102388719: frontend typecheck and lint passed; most other jobs were pending/queued. Actions API retrieval returned 404, so no completed green CI result is established.
- Commit 265's source agent-log deletion remains unresolved; at commit 275/276 the source log still contains the literal ...[29398 more characters cut] marker and missing historical content.
- Phase B memory-setting translations are present in all 24 desktop locale catalogs; commit 277 fixes the German and Dutch Maximum fallbacks. The Ukrainian “Opening image…” U+FFFD regression remains.
- R1 startup ordering has been corrected in source but remains awaiting full independently verified CI. R2 reservations, media LRU, image/thumbnail pixel admission and fMP4 segment caps/streaming remain outstanding.
- No tests were run during this documentation audit. Source test additions and partial CI results are not treated as passing.
- Commits 277–522 remain unaudited (246 commits).

## PR #2 detailed-audit checkpoint — after commit 284

- Audited commit count: 284 / 522.
- Last audited source SHA: 94a661daa5debbcd275f73194099b8395aa2d7a9.
- Next source commit: 65ca17168047a5b9f279b963c69d1b6d3110a6b4 (#285, docs: record R1 baseline fixes and R2 cache design).
- Source PR #2 remains open/unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **Localization correction:** exact source-blob comparisons establish that all 24 desktop locale catalogs contain translated memory-setting values in the commit-264 tree. The earlier 21/24 conclusion came from an abbreviated changed-file listing; vi/zh-CN/zh-TW were not actually missing. German and Dutch Maximum were the only English fallbacks, corrected in 277. Commit 264 introduced U+FFFD into six unrelated existing translations: fa.json (Persian Telegram folder-search copy), he.json (Hebrew “Enter fullscreen”), ja.json (Japanese playlist label), ko.json (Korean “Retry started”), pl.json (Polish empty-file warning), and uk.json (Ukrainian “Opening image…”). Parent #263 contains no U+FFFD in any of these six files, confirming that all six regressions were introduced by #264.
- Commit 278 makes the cache recovery notice labels reactive to the active desktop locale and adds lang metadata. Commit 279 scopes DOM selectors to the notice.
- Run 48102388719 is documented as RED: Vitest failed two locale tests, static analysis failed on an unused helper, and Windows Wails failed at TestBackendConstructionFailureReleasesReadinessAndLock due to a bad expected runtime limit. Browser, Android and generated bindings passed; targeted race and other platform jobs were cancelled/not fully verified. Fixes landed in 276–279.
- Run 48104272784 interim status in 282: frontend/Go tests, targeted app race, Windows Wails, Android, Browser, static/vulnerability analysis and generated bindings passed. Linux Wails was still in progress; macOS Wails, iOS and WebKit queued. No completed full-matrix verdict is recorded.
- Commit 283 changes the runtime-limit test helper to capture/restore the actual prior setting, with a test for a pre-existing 256 MiB GOMEMLIMIT. The successful-startup assertion still assumes the configured Auto value is below the previous value; a lower pre-existing GOMEMLIMIT could make that assertion too strict.
- Commit 284 separates the verbose internal/app race test from the rest of the internal race package set. Under Bash -e, an earlier failure in the other packages will short-circuit the verbose app diagnostic; the workflow revision has not yet been CI-validated because it carries [skip ci].
- Source agent-log integrity remains unresolved: commit 265 deleted 158 lines despite the append-only rule, and the literal truncation placeholder remains.
- R1 has passed its principal frontend/Go/app-race/Windows checks on the interim run 481042 head, but the full platform matrix and post-283/284 changes are not yet verified green.
- R2 begins next: aggregate reservation manager, cross-session range-cache LRU, image/thumbnail pixel reservations and bounded/charged/streamed fMP4 segments.
- No tests were run during this documentation audit. Reported CI results are taken from the source agent/reviewer logs, not rerun here.
- Commits 285–522 remain unaudited (238 commits).



## PR #2 detailed-audit checkpoint — after commit 292

- **Audited commits:** 292 / 522.
- **Last audited source SHA:** b458d1c9cab80fa6ca95e105155890758414f074 (#292).
- **Next source commit:** 8df0de20924b9f0652018dc649734f7e5ca9e266 (#293, fix: import errors for fMP4 budget tests [skip ci]).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory 522 commits and 223 changed files.
- **Destination commits this batch:** commit ledger appended in destination commit d3d41893c246fcfa945ba969fd844723da173da9; PR deep analysis appended in 758b0a7487e877e60fca1551914dfd2e5ca08932; index/tracker corrected in aaf2a62609ac17868c443b5eee7dd04fb80f59dc.
- **R2 progress:** #286 adds the process-local memory reservation budget and links it to 70% of the effective configured limit; #287 corrects unsigned-underflow when lowering the limit and integrates a 64 MiB shared LRU range cache for normal and raw-drive sessions; #289–291 add original/preview/external image and thumbnail pixel admission; #292 introduces a 64 MiB estimated fMP4 segment cap and budget-owning HLS write path.
- **Open implementation findings:** external OpenExternal sessions still omit SessionOptions.RangeCache; cache.get returns a slice without a lease, so eviction can release accounting while a reader still holds the bytes; thumbnail generation reserves one decoded source surface although render creates a concurrent destination surface; fMP4 reserves only the difference between output estimate and source bytes rather than the combined simultaneous source/output footprint; compatibility byte-slice wrappers release reservations before returning retained bytes.
- **CI/testing:** commit #288 records run 48108843535 in progress with macOS Wails, iOS and WebKit queued. This audit could not retrieve a completed workflow or commit-check result. No tests were run locally. Test additions are documented as source changes, not independently passing evidence.
- **Source agent-log issue:** the earlier deletion/truncation problem at commit 265 remains unresolved through this checkpoint.
- **Remaining work:** commits 293–522 remain unaudited (230 commits). Phase C and subsequent R2 review are not complete. Do not mark PR #2 complete.



## PR #2 detailed-audit checkpoint — after commit 300

- **Audited commits:** 300 / 522.
- **Last audited source SHA:** 2e2bce10e50497464b910e950111d9e85519b40d (#300).
- **Next source commit:** 0d0b824c9f0fedbe3338f692518670d465c660e8 (#301, feat: reserve memory before native and portable thumbnail decoding).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits and 223 changed files.
- **Destination commits this round:** #285–292 commit ledger destination commit d3d41893c246fcfa945ba969fd844723da173da9; analysis destination commit 758b0a7487e877e60fca1551914dfd2e5ca08932; index/tracker update aaf2a62609ac17868c443b5eee7dd04fb80f59dc; PR folders 03–05 and 07–18 scaffolded atomically in 4a6e2de9777b0a54eae4593012908ad7d9a195b7; #293–300 commit ledger destination commit b8dea8c6cadfdb6a1e93b174ea578a0ef054e086; PR analysis extended in f3045c36f26ff69dbb5c9830213c850d6916b9e2; index/tracker counters updated in 241c3f65d036f93e23f4607e702c42f54947ae24. This checkpoint append is a separate write.
- **R2 progress:** In addition to the process reservation manager, shared media range cache, image/thumbnail and fMP4 paths, #297 reserves immutable photo upload snapshots before copying and #298 reserves each parallel Telegram download worker buffer or the sequential stream buffer.
- **Newly reviewed fMP4 validation:** #294 validates non-negative, increasing, in-cap source ranges before source reservation and sample reads. #293/#295 supply missing errors imports for tests from #292/#294.
- **New upload/download behavior:** #296 test-first introduces the optional photo snapshot admission contract; #297 implements it with a 30 MiB ceiling and skip-on-impossible-fit behavior; #298 charges download buffers to ProcessBudget and makes upload snapshot tests baseline-relative; #299 corrects the stream test writer interface; #300 adds missing memorylimit/io imports.
- **Intermediate build states:** #296 tests refer to a helper not yet introduced until #297. #297 omitted the memorylimit import. #298's tests omitted io and memorylimit imports, and #299 fixed the test writer type; #300 completes the missing imports. Preserve this history in commit docs.
- **Open implementation findings:** external OpenExternal sessions still omit SessionOptions.RangeCache; cache.get returns a slice without a lease, so eviction can release accounting while a reader still holds bytes; thumbnail generation reserves one decoded source surface while render can create a concurrent destination surface; fMP4 reserves only max(source range, estimated output), not their combined footprint; compatibility byte-slice wrappers release reservations before returning bytes. Parallel download admission is implemented but not directly covered by the new tests in #298.
- **CI/testing:** #298 is the only commit in this batch without [skip ci], but push, pull-request and combined-status lookups returned no results. No Go tests were run locally. Added tests are documented as additions, not independently passing results.
- **Source agent-log issue:** the append-only deletion/truncation problem from commit 265 remains unresolved at this checkpoint.
- **Remaining work:** commits 301–522 remain unaudited (222 commits). PR #2 is not complete.



## PR #2 detailed-audit checkpoint — after commit 308

- **Audited commits:** 308 / 522.
- **Last audited source SHA:** 92403f8e42329c80a8a28d637977b7cb620d1dd3 (#308).
- **Next source commit:** b22ab22739da264521a31727773c7faa3af94886 (#309, fix: remove unused photo snapshot reservation wrapper [skip ci]).
- **Source PR:** #2 remains open and unmerged at head 192927422396f664a18aa0919a0d433321d1c8d7; base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; compare inventory remains 522 commits and 223 changed files.
- **Destination commits this batch:** commit records #301–308 appended in 25b9819164267bc589c42747006fdb03fbe80799; deep analysis extended in 9edb618eb3ff1ec6101c020a3adf2d75f55d9b21; README and tracker counters updated in 25620603d0d8c7095953eaec3e498e7ffc228dd3; this checkpoint append is a separate write.
- **Thumbnail coverage (#301):** GenerateLocal now reserves two compressed source copies for reader-backed/JNI paths before ReadAll and a four-byte-per-pixel surface before native or portable decode. Apple ImageIO and Android BitmapFactory metadata-only probes discover dimensions without allocating a Bitmap; reader position is restored and length stability checked. Native paths have a 200 MP admission ceiling; portable limits remain lower. Remaining caveat: source reservation does not account exactly for concurrent destination/encoder/native allocations.
- **File preview working set (#304):** reserves an estimate for overlapping stored/ciphertext, plaintext, base64 output and capacity overhead before the transfer; avoids a redundant ciphertext copy. Token releases when the callback ends, while PreviewPayload.DataBase64 is returned afterward; later caller/Wails/frontend retention is outside the reservation. Nonblocking refusal also routes temporary contention through the existing "file too large" feedback.
- **Synctest failure and repair:** #306 records a fatal close-of-synctest-channel-from-outside-bubble failure in run 48114686186. #305's change from channel notifications to sync.Cond does not make cross-bubble signalling safe; the reviewer says a budget and every waiter/signaller must remain in the same bubble. #307 removes the false comment, creates a same-bubble waiter test and injects a bubble-local Budget into the affected .jpg RunImport test.
- **Static-analysis blocker:** #307 leaves reservePhotoSnapshot unused when production calls move to reservePhotoSnapshotWithBudget. #308 records U1000 in static analysis on run 48117569582. #309 is expected to remove the wrapper; verify the diff and subsequent CI rather than assuming resolution.
- **CI evidence:** #302 records run 48111887705 red for fMP4 Range/type and missing-import compile errors; Android also reports android/log.h absent from the NDK toolchain, cause unverified. Run 48113402929 was cancelled. Run 48114686186 has a reviewer-recorded fatal synctest failure. Run 48117569582 had generated bindings success and static-analysis failure; Go/race/Linux/Windows/Android/Browser jobs were in progress and macOS/iOS/WebKit queued at the #308 poll. Direct workflow/status lookups for #301/#307 returned no records in this audit. No local Go, race, Apple or Android builds were run.
- **Reviewer scope direction:** #306 requests pausing additional memory-budget features until Linux and Windows CI are green, then letting the PR owner decide whether the memory work should be split from the original custom-cache-location scope. This is documented guidance only; no PR state or scope action was performed.
- **Previously open memory findings:** external OpenExternal sessions still omit SessionOptions.RangeCache; cache.get returns slices without reservation leases; thumbnail source/destination surfaces can coexist under one reservation; fMP4 reserves max(source range, estimated output), not the combined simultaneous footprint; compatibility byte-slice wrappers release before returned data is no longer retained.
- **Remaining work:** commits 325–522 remain unaudited (198 commits). PR #2 is not complete.

## PR #2 detailed-audit checkpoint — after commit 324 (2026-12-21)

- Audited: 324 / 522 commits; 198 remain.
- Last audited source SHA: 1ab758c7a83b40bc9956cd06ff283915b285185f (#324).
- Next source SHA: 0a9574837946841f8b8dd71fc92855b70558aef4 (#325, remove duplicate upload error declaration).
- Destination remains silicon-valley-mafia/public-shed-1, under silicon-valley-mafia/TDrive/PRs/; source TDrive remains read-only.
- #317 adds a constructor identity check between the pinned child root and visible display/recovery path.
- #318 adds Unicode/long-path, startup-accounting and 24-way concurrent create coverage. #319 proves Coordinator.Close drains an active Move before closing the pinned root.
- Run 48142270317 on #319 records Go/race, static, bindings, Browser, Android, Linux and Windows jobs successful. Reviewer rerun records iOS success, macOS darwin/arm64 failure on the 50 MP JPEG preview, WebKit cancelled and Windows Store sideload skipped. Direct Actions retrieval returned 404; preserve source-reviewer evidence attribution.
- #320 records the owner decision: RAM-budget work stays in PR #2; prior HOLD lifted; finish remaining inventoried call sites with tests.
- #321 adds default-cache and active-mount cache-location exclusions with Linux GVFS path discovery. Tests not run; [skip ci]. Risks: ambiguous/symlink GVFS detection falls back to a non-path label which validation skips, and mount status is not lifecycle-locked across validation/save.
- #322 adds gotd upload part-buffer reservation before uploader start with isolated-Budget tests; gotd v0.145.1-specific estimate. Tests not run; [skip ci].
- #323 records the macOS-only TestOpenImageSamples50MegapixelJPEG failure on #319; iOS succeeded on rerun; WebKit cancelled.
- #324 adds ImageIO sampled metadata for JPEG/HEIC/HEIF and reserves three output-sized surfaces plus 16 MiB. The 50 MP integration test remains unchanged. No workflow/check/status is attached to #324 in this audit; status pending. The post-encode 8 MiB CFData check means the 16 MiB estimate is not a hard bound on encoder allocation.
- No local Go/Vitest/gofmt tests ran. Source requires Go 1.26.11; available toolchain is Go 1.23.2.
- PR #2 remains in progress; no PR state or branch-topology actions were performed.


## PR #2 detailed-audit checkpoint — after commit 332 (2026-12-21)

- Audited: 332 / 522 commits; 190 remain.
- Last audited source SHA: `ade2ae9059c35b194b7f07da7982a02e4c7fb0da` (#332).
- Next source SHA: `91154abea0757e8a14b99b4bfdf52aea4bb05330` (#333, record cancelled validation run).
- #325 removes the duplicate `err` declaration in `sendFileWithThumbnail` left after #322 added the upload-memory reservation. Run 48157775420 documented the parent-head compile error; the subsequent #325-head run did not report it but failed separately on the Linux mount-view regression.
- #326 documents the compile failure/fix; #327 records the failing `TestAppMountDrivePinsResolvedActiveDrive` on run 48159078979. The source reviewer log reports Android, Browser, Windows Wails, generated bindings, static/vulnerability analysis and Linux Wails successful; Linux Tests/frontend and targeted race failed.
- #328 narrows Linux mount-view redaction to conventional `/run/user/<uid>/gvfs` and legacy `$HOME/.gvfs`, restoring ordinary absolute paths. #329 adds the missing test import; #330 is whitespace-only; #331 adds boundary/Unicode test cases. #332 records the regression correction and CI cadence.
- **Remaining display/privacy issue:** the Linux connector honours `$XDG_RUNTIME_DIR/gvfs`, but `isLinuxGVFSMountPath` does not inspect the configured runtime root. A non-standard runtime path can be exposed in `MountView.Location`. Cache validation still uses raw controller status, so this is not itself an active-mount cache-exclusion bypass. The two earlier #321 risks (ambiguous/symlink GVFS fallback and mount-status snapshot without lifecycle locking) also remain.
- Run 48161838268 was created by #331. At the #332 source-log timestamp, the main Linux/Windows/Android and Browser/bindings jobs were in progress, with iOS/Darwin/WebKit queued. Current check-runs/status queries for #331 return zero checks and pending status; direct run retrieval returns 404. Do not call this run green.
- No local Go tests or repository-wide gofmt were run. The source requires Go 1.26.11; the available local Go was 1.23.2. Only a limited helper-shape gofmt check is recorded in the source log.
- Current PR API check on 2026-12-21: PR #2 is open, not draft and not merged. Base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; head `192927422396f664a18aa0919a0d433321d1c8d7`. No PR state or branch-topology action was performed.

## PR #2 detailed-audit checkpoint — after commit 340 (2026-12-21)

- Audited: 340 / 522 commits; 182 remain.
- Last audited source SHA: e35dc556def5f8dc0de6b420c7732f4493c071ff (#340).
- Next source SHA: f845e81bc37a04dbeddae46918d1f77336a6871d (#341, expose cache reset for unavailable runtime volume).
- #333 records run 48161838268 as cancelled: generated bindings succeeded, but all tests/frontend, race, static, Linux Wails, Browser, Windows, Android and Mac/iOS/WebKit lanes were cancelled or not run.
- #334 honours configured absolute XDG_RUNTIME_DIR/gvfs in Linux GVFS display redaction and retains legacy $HOME/.gvfs. #335 covers fallback when the runtime variable is unset/relative. #336 restores canonical /run/user/<uid>/gvfs recognition. #337 tests custom-path masking through mountView and ordinary gvfs-other path preservation. No checks/statuses are attached to #337; it remains pending.
- #338 keeps the Settings Use default action visible when the selected cache volume is unavailable and tests the reset click.
- #339 adds a pending-mount-staging cleanup-retention test; #340 keeps the old cache cleanup journal record and avoids incrementing the retry count while mount recovery still needs staging files.
- **High-priority #339 regression:** the same test-only commit removes 982 lines from backend/datadir/datadir_test.go. Parent: 90,015 bytes, 2,595 lines, 82 tests. Child: 60,031 bytes, 1,684 lines, 48 tests. Thirty-five existing tests disappear and one new test is added (net loss 34). Removed coverage includes cache temp operations, marker and symlink validation, selected-volume identity, unavailable-cache handling and cleanup resilience. The commit message does not explain the deletion. Do not treat the test-suite change as a cleanly scoped addition.
- CI: run 48161838268 was cancelled. #337 has zero checks/statuses and pending state; #338–340 are [skip ci]. No new test or CI pass is claimed. No local Go tests ran; Go 1.26.11 is required but only 1.23.2 is available.
- Current PR API check on 2026-12-21: PR #2 remains open, not draft and not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. Source repository remains read-only.

## PR #2 detailed-audit checkpoint — after commit 348 (2026-12-21)

- Audited: 348 / 522 commits; 174 remain.
- Last audited source SHA: c830f926ea14464a67085188e0c5b9e1f6eeff87 (#348).
- Next source SHA: 06c2f347001179a9a61b2d4012f6a86db456cb90 (#349, START-HERE standing rules and refreshed agent prompt).
- #341 extends the Settings Use default predicate to include a runtime cache-location error even when the startup issue is empty, with a DOM test. Eleven malformed strings across fa/he/ja/ko/pl/uk catalogs are replaced by English fallbacks.
- #342, #344 and #347 record owner workflow rules: at least one progress commit every 10 minutes, at most one CI-triggering code commit per 10-minute window, never [skip ci] on code, and continue independent work while CI runs.
- #343 records that #339 had committed a literal truncation marker in backend/datadir/datadir_test.go: the file ended mid-statement and the next line contained the tool-output marker. The .review/AGENT-LOG.md file was also truncated.
- #345 restores datadir_test.go to the original 90,015-byte, 82-test blob, moves TestPendingMountStagingKeepsCacheCleanupRecordUntilRecovery into a new backend/datadir/cache_cleanup_recovery_test.go, restores .review/AGENT-LOG.md byte-for-byte to its complete 5394bfb checkpoint and adds .review/AGENT-LOG-RECOVERED.md for later append records.
- #346 records reviewer-reported run 48176650493 as all 11 jobs green, including iOS, macOS Darwin/ARM64 and WebKit. This audit could not independently retrieve the run; no check-runs/status entries were visible for #345. Attribute green status to the source reviewer log.
- #348 adds process-budget reservations before allocation/read for TDE1 final/read chunks, plaintext/encrypted mount staging, staged-file hash verification, 1 MiB resumable-download worker/verification buffers, and desktop local poster/image decoding. Tests were added across crypto, mountwrite, file transfer and desktop thumbnail packages. Poster decoding shares the one local decode slot. Architecture docs were updated.
- #348 caveat: staged-file hash verification reserves with context.Background because DiskStagingStore.Open has no context parameter; waiters cannot cancel that memory-budget wait. The process limit still does not cover external mpv, WebView, native codec or OS memory. Random-access reservations cover internal chunk scratch, not caller-owned dst.
- CI: run 48171067920 on #341 is reviewer-reported as failing Go/race/static/Linux/Windows due to the truncation; #345 repair is reviewer-reported all-green. #348 has zero check-runs and pending combined status. No local Go/Vitest tests ran; repo requires Go 1.26.11 while available toolchain is 1.23.2.
- Current PR API check on 2026-12-21: PR #2 remains open, not draft and not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. Source repository remains read-only.






## PR #2 detailed-audit checkpoint — after commit 316 (2026-12-20)

- Audited: 316 / 522 commits; 206 remain.
- Last audited source SHA: `ee03d361a28b86fa405d6c3a2a8a859e4901bd10` (#316).
- Next source SHA: `eeb4f5a20083a260d58dfc63eefd715f7600ca86` (#317, reject replaced staging root paths).
- Destination: `silicon-valley-mafia/public-shed-1`, under `silicon-valley-mafia/TDrive/PRs/`; source remains read-only.
- #309 removes the unused photo-snapshot ProcessBudget wrapper that caused U1000 on the #307 tested head.
- #310–312 record the R1 CI closeout, seven-area RAM-budget inventory and explicit owner request to keep or split the memory work.
- #313 pre-admits RangeReader block buffers, holds cache reservations through active read leases/flight waiters, and reserves full fMP4 output in addition to source bytes.
- #314 corrects the cancellation test to wait on a live blocked reader-owned flight and retains the block lease through byte comparison. #315 records run 48134016311 on #314: every executed job succeeded, including tests/frontend, race, static analysis, bindings, Browser, WebKit, iOS, Android, Linux and Windows; macOS Darwin/ARM64 was cancelled and Windows Store sideload skipped. Direct Actions lookup returned 404, so cite this as reviewer-log evidence only.
- #315 imposes a hold on further RAM-budget features/call sites until the owner answers the keep-or-split question.
- #316 pins selected-cache mount staging through `os.Root`, moves active staging I/O to root-relative operations, and closes the descriptor after coordinator drain. Tests are added but not run; the commit has [skip ci].
- R2's identified range pre-admission, active cache reader lease and fMP4 source-plus-output issues are fixed at inspected call sites. Remaining boundaries include external-session shared RangeCache wiring, native/WebView/codec memory, overlapping thumbnail surfaces and preview payload retention after reservation release.
- No local Go/Vitest tests were run. The source log states repository Go 1.26.11 is required while the available runtime was Go 1.23.2.
- PR #2 remains open/unmerged; no PR state or branch-topology actions were performed.


## PR #2 detailed-audit checkpoint — after commit 356 (2026-12-21)

- Audited: 356 / 522 commits; 166 remain.
- Last audited source SHA: 3eb12731145d9c99ffa16b684447e95a071d6308 (#356).
- Next source SHA: 641f426e9f0bf4ff3c87bb976d4759f03aa01810 (#357, record the post-fix CI ledger and Phase R state).
- Destination documentation was written only to silicon-valley-mafia/public-shed-1 under silicon-valley-mafia/TDrive/PRs/. Source TDrive remains read-only.
- #349 adds reviewer-owned START-HERE and PROMPT files and refreshes DIRECTIVE. It replaces the older one-run-per-four-code-commits cadence with CI on every code commit, no [skip ci] on code, at most one code push per 10 minutes, a 10-minute heartbeat and continued independent work while CI runs.
- #353 strengthens abrupt-session recovery: every push carries its own concise AGENT-LOG state entry; AGENTS.md and CONTRIBUTING.md must be read at session start, task-specific architecture guidance before new work, and generated-file/verification instructions before code pushes.
- #350 records run 48247400632 on #348 as all 11 executed jobs green (Windows Store sideload skipped) and reports R1 plus major R2 guard surfaces implemented. R3 and the complete active-limit/edge-case bug hunt were still incomplete.
- #351 adds a deterministic reservation stress test with 96 workers, 16-byte reservations and a 256-byte limit. Run 48255519885 failed Tests/frontend after 600.108 seconds due to a test-only deadlock: later workers send to a 16-slot notification channel after the coordinator has stopped reading it, while still holding reservations.
- #354 records defect D-R3-1. #356 changes channel capacity to 96 and puts worker completion behind a 10-second timeout. Production Budget code is unchanged. #358 subsequently reports run 48265819750 passed Tests/frontend, race and WebKit; Android, Windows, static, bindings and Browser also passed in that reviewer note. Linux was still running and iOS/Darwin were waiting for a Mac runner; this is not a complete platform-matrix green result. The earlier WebKit timeout did not repeat.
- #352 records a scoped synctest caller inventory: currently inspected tests either use bubble-local NewBudget instances or fakes that do not call ProcessBudget. Future tests that add production staging/media/gotd paths should repeat this ownership check.
- CI evidence for #356 is from source reviewer commit #358; direct Actions/check queries in this audit returned zero runs/checks and pending combined status. Run 48255519885 failure details are from source reviewer/agent logs. No local Go tests or gofmt were run; source requires Go 1.26.11 while the available toolchain is 1.23.2.
- Phase R is not complete: D-R3-1 is closed by the test fix, but the active-limit/cancellation audit and broader R1/R2 bug hunt remain outstanding.
- Current PR API check on 2026-12-21: PR #2 remains open, not draft and not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. No PR state or branch-topology actions were performed.

## PR #2 detailed-audit checkpoint — after commit 364 (2026-12-21)

- Audited: 364 / 522 commits; 158 remain.
- Last audited source SHA: f8bddb44b5edd082418d0f34738b937869961785 (#364).
- Next source SHA: 896b8d727c21f8bd4bf6a7e5940b9b2cacd4c066 (#365, D-R4-1 verification handover).
- Destination documentation remains in silicon-valley-mafia/public-shed-1 under silicon-valley-mafia/TDrive/PRs/. Source TDrive remains read-only.
- #357 records the #356 test fix and leaves R1/R2 active-limit and cancellation tracing open. #358 closes D-R3-1 from reviewer-reported run 48265819750: Tests/frontend, race and WebKit PASS; Android, Windows, static, bindings and Browser also PASS. Linux was still running; iOS/Darwin were waiting.
- #359 changes external Telegram image opening to use the shared bounded image-viewer admission path. Oversized/over-budget originals can be represented by a JPEG preview (1600 px max edge, 4 MiB compressed output), with decoded-preview reservation, original source metadata retained, an ImagePreview flag and a visible localized “Resized preview” note. Backend and DOM regressions were added, along with the message in all 24 desktop locales. The viewer remains read-only and its modal Download button remains hidden.
- Run 48269004944 on #359 is source-log-reported green for Tests/frontend, race, Browser, bindings, static analysis and Android. Windows Wails failed in an unrelated mountfs timeout; changed media/nativeplayer packages reportedly passed. Linux was running and Mac/WebKit jobs queued. Direct Actions lookup returned 404.
- #361 limits native seek-overlay frames to JPEG/PNG, 8 MiB compressed payload, 24 MP source and 2048 px output. It preflights with DecodeConfig and reserves source/output Go surfaces plus compressed bytes. New tests cover reservation refusal/success and early encoded-size rejection. Residual accounting: base64.DecodeString allocates before the budget reservation, and the subsequent native DIB allocation/copy is outside ProcessBudget. Run 48270779018 on #361 is source-log-reported green for Tests/frontend, race, static, bindings, Browser, Android, Linux and Windows; WebKit/iOS/Darwin were still queued. Direct Actions lookup returned 404.
- #363 adds a 63-row SPEC-MATRIX with initial counts T 26, U 10, P 16, M 9, C 2; each row must reach T or D before READY. It adds spec-verification V and adversarial bug-hunt X, plus priority defects D-R4-1 (active cache overlap/data loss), D-R4-2 (offline-volume cleanup record loss after retry expiry), D-R4-3 (gofmt violations in five files), and D-R4-4 (waiters fail when SetLimit drops below their requested reservation).
- Additional matrix risks include mount staging on RAM disks (volatile recovery state), missing free-space/large-file measurements, plaintext clearing, 70% transient-budget assertion not verified, preview memory message, shutdown cancellation and reservation fairness, plus manual Phase C cases.
- #364 implements lexical/filesystem-alias overlap checks at cache selection and before cleanup removes a previous cache tree. New tests cover nested/ancestor active-root selection and retention of markers plus staged mount-write bytes. CL-10 is marked T in the matrix but this status is provisional.
- **#364 compile regression:** internal/app/cache_location.go calls strings.EqualFold without importing strings. Reviewer run 48273784230 reports undefined: strings and failures in Tests/frontend, Static analysis, Linux Wails and Android; neither new D-R4-1 test ran. The next code commit (#367) adds the missing import; corrected-head CI must still prove both tests pass. A subsequent reviewer note also asks that the repeated warning/no-UI notice for a retained overlap journal be included in known limitations.
- D-R4-2, D-R4-3 and D-R4-4 remain open. The SPEC-MATRIX remains incomplete; do not mark Phase R or the PR ready based on this checkpoint.
- CI records for #359 and #361 are attributed to source agent logs because run retrieval returned 404. Run 48273784230 failure is documented by the following reviewer entry. No local Go/Node/Vitest/gofmt tests were run; source requires Go 1.26.11 while the available toolchain is Go 1.23.2.
- Current PR API check previously performed on 2026-12-21: PR #2 remains open, not draft and not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. No PR state or branch-topology actions were performed.

## PR #2 detailed-audit checkpoint — after commit 372 (2026-12-21)

- Audited: 372 / 522 commits; 150 remain.
- Last audited source SHA: 46faee667246455fb524e1189942c42273b2fc6e (#372).
- Next source SHA: 05637594fade54eccbf59718ec6158923546a1f9 (#373, final run-349 platform ledger).
- Audit destination: silicon-valley-mafia/public-shed-1 under silicon-valley-mafia/TDrive/PRs/. Source TDrive remains read-only.
- #365 confirms D-R4-1 is still pending compile/test evidence and holds CL-10 at P. #366 identifies the missing strings import, defines D-R4-5 and requires both Tests/frontend and Static/vulnerability to pass on the exact code head before any further code push.
- #367 adds the missing strings import to internal/app/cache_location.go. Reviewer run 48275836171 on exact code SHA d5e00c0 reports Tests/frontend and Static/vulnerability PASS; Go tests included successful internal/app and backend/datadir packages with both D-R4-1 new regression tests.
- #369 closes D-R4-5 and initial D-R4-1 based on that run. #370 records a separate macOS failure in the external image-preview regression: the test budget was hard-coded at 8 MiB, below ImageIO's 16 MiB sampled-decoder encoded-buffer reservation.
- Run 48275836171 also exposes a Windows-only path-identity edge: EvalSymlinks produced a short-name spelling while the stored active cache base retained the long spelling. Equality and EqualFold did not treat the paths as identical.
- #371 fixes the identity case by comparing the already-open selected root's FileInfo with os.Stat(active.Base) using os.SameFile when normalized string comparison fails. Distinct roots remain subject to the parent/child overlap rejection. It also changes the macOS preview test budget to previousUsed + 32 MiB; this is test-only, production image-preview code is unchanged.
- Run 48280084965 on exact #371 SHA is recorded in #372/#373 as Tests/frontend, Static/vulnerability, race, generated bindings, Browser, Android, Linux Wails, Windows Wails and macOS Wails PASS. The Windows active-root case and adjusted macOS external-image preview test pass. WebKit and iOS were still queued; Windows Store sideload was skipped. Direct workflow-run/jobs retrieval in this audit was empty/404, so these results are attributed to the source agent-log ledger, not independently retrieved Actions objects.
- #372 is a handover only. The D-R4-2 test-first patch is described as prepared locally but not pushed: run cleanup six times with the prior cache volume absent, verify zero-attempt journal retention and staged mount data, then remount and recover; separately preserve the existing five-attempt bound for permanently invalid roots. No production offline-volume fix is present at #372.
- D-R4-3 (gofmt violations across five Go files) and D-R4-4 (Budget.Reserve waiter semantics after SetLimit decreases) remain open. The 63-row matrix and V/X adversarial work are still incomplete.
- D-R4-1 status: the original cache-overlap tests passed on #367, and the later Windows same-active-root case passed on #371. CL-10 is supported as T for these tested cases; do not infer all matrix rows or the whole PR are complete.
- CI for #367 and #371 is source reviewer/agent-log evidence because the Actions API did not return run/job payloads in this audit. No local Go/Node/Vitest/gofmt execution was performed. Source requires Go 1.26.11; available local Go remains 1.23.2.
- Source PR #2: previous API check on 2026-12-21 showed open, not draft and not merged. Base d1f8b257f2aecebbbc2da542b2f4d17df86d3c24; head 192927422396f664a18aa0919a0d433321d1c8d7. No source PR or branch-state actions were performed.

## PR #2 detailed-audit checkpoint — after commit 392 (2026-12-21)

- **Audited:** 392 / 522 commits; 130 remain.
- **Last audited source SHA:** 851cb853181da2ec9ec0d765af8924955601be0b (#392).
- **Next source SHA:** 01b2aa1e2cd0a1ceb4ba69616a6a169bfe1ae1d0 (#393, D-R4-3 test-only Windows deadline adjustment).
- **Batch size:** this turn reviewed 20 commits (#373–392), maintaining individual diff review and deeper code/test/context inspection for substantive changes. The next batch target is at least 20 commits.
- **D-R4-2 test-first evidence:** #374 changes the missing-base regression to require nil cleanup error, a persistent zero-attempt journal, and staged-write rediscovery after remount; permanent invalid-root expiry remains independently tested. #377 records run 48282780276 on the exact #374 head: the offline-volume tests fail in Tests/frontend and race, and are reproduced by Linux, Windows and macOS native cache suites; the permanent-invalid-root retry test passes.
- **D-R4-2 production fix:** #376 introduces errUnavailableCacheCleanupBase only for os.OpenRoot(target.Base) returning os.ErrNotExist. Cleanup preserves that record without spending a retry and logs once per pass; marker errors, unsafe children and other failures remain on the bounded five-attempt path. The architecture note documents the recovery rationale.
- **D-R4-2 closeout:** #378 reports run 48284494808 on exact #376 SHA with Tests/frontend/backend/datadir, Static/vulnerability, race, Linux/Windows Wails, Android, generated bindings and Browser PASS. macOS/iOS were still in progress and WebKit queued at snapshot. CL-14 and CL-15 were set T. CL-15 proves staged-byte preservation and staging-root discoverability, not end-to-end mount coordinator replay.
- **D-R4-2 remaining verification edge:** the test simulates an unavailable base by renaming the directory away. A real unmounted volume may leave the mount-point directory visible; OpenRoot could then open the underlying directory and marker validation may consume retries. This mount topology is untested, not a demonstrated universal failure. A permanently deleted base can also remain journaled indefinitely; no stale-record expiry or user-facing cleanup control was added.
- **D-R4-3 formatter work:** #379 corrects whitespace in the five files identified by review; #381 adds TestReviewedGoFilesRemainGofmtClean using go/format.Source and exact byte comparison; #384/#387 improve mismatch diagnostics; #389 fixes the final Go 1.26.11 lint-directive separator. The guard is limited to those five files, not a repository-wide gofmt gate.
- **D-R4-3 CI closeout:** #390's source-log record attributes run 48298038952 to exact head 9f9bfac and reports Tests/frontend, Static/vulnerability, race, generated bindings, Browser and Android PASS, which supports RV-31 for the five named files. The same run failed Windows Wails in TestCoordinatorBoundsAdmittedAndConcurrentOperations; other native platform jobs were still pending at the recorded snapshot.
- **Formatting handover discrepancy:** #383's AGENT-LOG describes three remaining differences including CacheCleanupTarget alignment, but its visible code diff modifies only memorylimit/limit.go and services/file/service.go. The mismatch is retained in the detailed ledger rather than treating the log as proof of a missing patch.
- **Windows concurrency timeout:** #391–392 attribute the Windows failure to a 10-second test context started before file-backed SQLite/schema/staging setup. The proposed test-only correction uses t.Context for setup and starts a 30-second hang guard after fixture construction, keeping concurrency assertions unchanged. At #392 this edit is only described as local/uncommitted; no passing rerun is recorded. D-R4-4 should stay held pending the corrected exact-head CI or a well-supported flake determination.
- **CI provenance:** Actions run/job retrieval returned 404 for the cited source run IDs during this audit. CI states are attributed to source .review/AGENT-LOG.md entries and commit messages, not independently retrieved job payloads.
- **Local verification:** no local Go tests, formatter, frontend or Node tests were run. Source requires Go 1.26.11; the available local Go remains 1.23.2.
- **Repository boundary:** no TDrive source file, branch or PR state was changed. Persistent audit updates are confined to public-shed-1 under TDrive/PRs.

## PR #2 detailed-audit checkpoint — after commit 412 (2026-12-21)

- **Audited:** 412 / 522 commits; 110 remain.
- **Last audited source SHA:** 4554ea6ab6c2ee9734cc25c1d23fc05ef05d9105 (#412).
- **Next source SHA:** 516d514fb616d0e4985179a6b123090a6abdc9a7 (#413, archive workspace lifetime/fallback cleanup tests).
- **Batch:** this turn reviewed 20 commits (#393–412). Continue with at least 20 commits next turn.
- **D-R4-3:** #393 moves the Windows concurrency-test timeout until after SQLite/staging setup. #395 reports run 367 (48301164070) on exact #393: Tests/frontend and Static/vulnerability pass; Windows daemon/mount test step passes. The five-file gofmt guard passed; RV-31 is T only for those five named files.
- **D-R4-4 tests:** #396 adds the waiter-survives-limit-decrease regression; #400 adds cancellation-after-decrease coverage. Runs 368/369 were cancelled before Go tests/Static completed, so there is no recorded test-first red.
- **D-R4-4 fix:** #402 moves ErrReservationTooLarge to admission time under the budget mutex. Existing waiters retain admission validity through a later SetLimit reduction, still wait for current capacity, and remain cancellable. A newly submitted request is checked against the current reduced limit. The source log reports the tests passing post-fix on run 372 (48308381057) at #404, but that does not supply the missing pre-fix red.
- **Owner directives:** #397 expands the queue with Phase W (write-path identification) and Phase Z (rigorous final testing); #399 confirms the owner rule of one CI workflow per four code commits, with code commits 1–3 marked [skip ci] and the fourth code commit as the push HEAD. Phase Z mutation and three-run work belongs to the reviewer runner.
- **W-harness:** #404 adds environment-root isolation, snapshots, file/event classification and sampled category sizes plus a narrow default/custom upload-temp smoke test. #405 fixes restoration of datadir overrides (Dir() includes the app child, while Set() expects its parent). Run 372 on #404 cannot verify #405; run 375 on #410 later includes it and is reported to pass Tests/frontend. The harness still does not run all W-01..W-24 scenarios, skips directory entries in snapshots, and its 5 ms sampling can miss short-lived peaks.
- **W-B1:** #407 adds selected-cache/fail-closed thumbnail workspace tests; #408 adds CreateCacheDir and RemoveCacheDirIfSame; #410 moves video-thumbnail frames and Unix mpv IPC workspaces, and stale sweeping, under the selected cache root. Run 375 (48322935188) on exact #410 is reported passing core tests, Static, race, Browser, bindings, Android, Windows native and Linux native checks; other platform jobs were incomplete. W-B1 remains P pending the wider W-09 inventory.
- **W-B1 API race gap:** RemoveCacheDirIfSame checks the expected FileInfo before delegating to removeCacheDirOnRoot, but does not pass that identity into the final removal helper. A concurrent replacement between the initial check and the helper's later Lstat is not covered by current tests and could be removed. Treat this as an untested TOCTOU edge, not a demonstrated exploit.
- **W-B2:** #411 adds selected-cache and fail-closed archive-import tests; #412 replaces OS-temp extraction with one 0700 per-archive selected-cache workspace retained through tasks.flush, then removed by identity. W-B2 remains P: #412 has no CI result yet, and cancellation, multiple-archive lifetime/fallback cleanup, and workspace/path replacement tests are due in the next commits. Extraction uses path-based MkdirAll/OpenFile after a preflight workspace identity check; a path swap during extraction is not tested.
- **CI provenance:** direct Actions run/job retrieval returned empty/404 for the cited run IDs in this audit. Results are attributed to source .review/AGENT-LOG.md and reviewer records, not independently retrieved job payloads.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. Source requires Go 1.26.11; the available local Go remains 1.23.2.
- **Repository boundary:** no TDrive source files or PR state were modified. Audit documentation only is written to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 432 (2026-12-21)

- **Audited:** 432 / 522 commits; 90 remain.
- **Last audited source SHA:** e142e5f87696c5664637fd34c05337dc901b4ba6 (#432).
- **Next source SHA:** a3ab948984604029d7272099e1eee0953b3c65a4 (#433, W-08 image-preview and in-memory video-range measurement).
- **Batch:** 20 commits (#413–432); compare order verified and all commit diffs inspected.
- **W-B2:** #413/#414 add multi-archive-through-flush, raw-fallback cleanup and cancellation cleanup. Run 380 on exact #414 is reported core-green except external Linux AppImage package-mirror 404; iOS cancelled and Windows Store skipped. Extraction still uses path-based MkdirAll/OpenFile after one preflight identity check, so path/volume replacement during extraction remains open.
- **W-B3:** #415 adds test-first contracts; #417 adds selected-cache pinned-root mountdav I/O; #418 covers file cleanup after workspace-path replacement; #419 tests startup fail-closed; #420 guards the POSIX mode assertion on Windows. Run 385 exposed the Windows test-only permission-mask mismatch; run 388 on later #423 reports Windows PASS with the fix in ancestry. Broad platform closure remains pending.
- **Directory cleanup identity:** RemoveCacheDirIfSame checks caller expected FileInfo, then delegates without passing that identity into the final remove helper. A replacement between those checks may be removed by root.RemoveAll. Existing tests only cover replacement before the API call. Treat as a low-probability TOCTOU hardening gap, not a demonstrated exploit. RemoveTempFile instead pins its parent root and verifies file identity before unlink.
- **W-B4:** #421 documents/tests desktop named-source encrypted multipart staging when no custom cache override exists; #422 tests fallback when the source parent is missing. The privileged-runner read-only case is nondeterministic; an end-to-end encrypted multipart Service.Upload test remains desirable.
- **W-01..W-04:** #423 adds plaintext single-file upload measurement; #424/#425 add/fix multipart fixture boundaries (13 bytes, 4/4/4/1); #426 adds plain/encrypted single-part ciphertext measurement; #427 adds Low-memory multipart no-spill; #428 sorts imports. Runs 388 and 389 report core/test gates passing on their respective heads, with several platform jobs incomplete/cancelled.
- **W-05..W-07:** #429 measures encrypted upload cancellation; #430 Telegram failure cleanup; #431 plain single-file download cancellation and destination-local temp cleanup. Encrypted/folder download variants remain. Run 391 on #431 failed compile due missing io; #432 fixes the import, but no post-fix run is recorded.
- **Harness limits:** file snapshots omit directory-only changes; 5 ms sampling can miss short-lived peaks; uninstrumented writes may evade telemetry. W-01..W-24/cache-writes inventory and Phase W/Phase Z remain incomplete.
- **CI provenance:** historical Actions run/job retrieval returned empty/404; statuses above are attributed to commit-carried source agent-log records, not independently retrieved Actions payloads.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. Source wants Go 1.26.11; available local Go is 1.23.2.
- **Repository boundary:** no TDrive source files or PR state were modified; audit updates are in public-shed-1 only.


## PR #2 detailed-audit checkpoint — after commit 440 (2026-12-21)

- **Audited:** 440 / 522 commits; 82 remain.
- **Last audited source SHA:** 0bf0153a4cf6491d233d0df47a36a34fd25683ae (#440).
- **Next source SHA:** bcd652ce25b402873b881e1308a9b4c2dd07e6a7 (#441, W-13 desktop photo-backup staging measurement).
- **Batch:** 8 commits (#433–440). Commit order, author/date metadata and diffs were checked. The earlier saved handoff at #332 was stale; the persistent destination already documented through #432, so this batch resumes at #433 without duplicating #333–340.
- **W-08:** #433 adds image preview and in-memory video range-cache no-disk-write checks. #440 corrects first-read accounting to 256 KiB startup prefix + 1 MiB aligned block and preserves the repeat-read cache-hit assertion.
- **W-09:** #434 adds selected-cache image/video thumbnail persistence and cache-hit checks; #435 adds explicit video-thumbnail-workspace event coverage. The video frame generator is a test fake, not a real mpv decoder.
- **W-10:** #435 measures rendition source staging for default/custom and plain/encrypted cases, sidecar publication, outbox drain and repeat no-op. #436 fixes a test-only vet formatting mismatch.
- **W-11:** #437 tests a 64 MiB chunked WebDAV PUT and simultaneous 64 MiB mount staging file under the selected cache. #438 adds deterministic peak sampling at the coexistence point and checks the staged digest.
- **W-12:** #439 measures two-file ZIP extraction and workspace cleanup in default/custom cache; #440 makes upload-file validation independent of tree-walk ordering.
- **CI:** Run 394 on #435 exposed the Fatalf/vet mismatch on Linux/Windows; no post-#436 exact-head pass was retrieved. Run 397 on #439 failed W-08 on Linux/Windows and W-12 on Linux; #440 repairs those tests. Other gates were partly reported successful, with several jobs still running/queued. The check-runs and Actions lookup on #440 yielded no records, so these tests remain unverified by a post-fix green run.
- **Harness limitations:** file snapshots omit directory-only changes; the 5 ms polling sampler can miss short-lived writes without a deterministic sample hook; uninstrumented writes may evade telemetry. W-01–W-24 and Phase Z remain incomplete.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. Source requires Go 1.26.11; the available local toolchain is 1.23.2.
- **Repository boundary:** no TDrive source files, branches or PR state were modified. Audit updates are confined to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 448 (2026-12-21)

- **Audited:** 448 / 522 commits; 74 remain.
- **Last audited source SHA:** b0d7d1bf432f990793f53abcd12be2eb6929dba6 (#448).
- **Next source SHA:** ec80d96e84110bf119fee1be52de7d99939ac497 (#449, W-20 restart cleanup removes only owned cache temps).
- **Batch:** 8 commits (#441–448); compare order, author/date metadata and individual diffs inspected.
- **W-13:** #441 adds photo-backup stage tests for default/custom cache. #442 makes the 0600 assertion POSIX-only; #444 moves the fixture source outside TMPDIR so the no-OS-temp check is valid.
- **W-14/W-15/W-16:** #442 tests daemon use of the shared marker-backed preference; #443 adds default-to-custom restart simulation; #445 adds custom-to-default. #444 supplies the missing `bytes` import for W-15. These reset/reload package state in-process rather than launching a second daemon.
- **W-17:** #446 extracts `loadDaemonCacheLocation(warnf)`; daemon startup warns and continues, but the selected cache remains explicit and later cache access fails closed. The test removes the base directory and does not model every physical unmount topology.
- **W-18:** #447 adds non-Windows read-only custom-root coverage and the missing `strings` import. Run 399 (48366084536) reports Windows failures in three W-14/W-15/W-16 assertions because Windows 8.3 TempDir spellings differ from canonical long paths. Tests/frontend, Static, race, Linux, Browser, bindings and Android were reported passing at the reviewer snapshot. A follow-on reviewer check after #448 elevated the related post-restart path-spelling difference to a product-level `CacheDir()` consistency defect; canonical setter and identity fixes occur after this checkpoint.
- **W-19:** #448 injects an ENOSPC sentinel at `WriteCiphertextTemp`, verifies encrypted upload fails before Telegram send, source bytes remain intact and no spill/leftovers are observed. This is a hook simulation, not a physically full filesystem.
- **CI:** Run 398 (48364679105) on #443 failed Tests/frontend, Static, Linux and Windows because W-15 omitted `bytes`; #444 fixes the import. Run 399 (48366084536) on #447 had three Windows path-comparison failures; the reviewer/agent log records the other named core gates as successful at the snapshot. Direct Actions job retrieval returned 404, so statuses are attributed to source reviewer/agent-log records. No exact-head CI run is recorded for #448.
- **Local verification:** no local Go tests, gofmt or frontend tests were run. Source requires Go 1.26.11; available Go is 1.23.2.
- **Repository boundary:** no TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 456 (2026-12-21)

- **Audited:** 456 / 522 commits; 66 remain.
- **Last audited source SHA:** 9baf24f5f130a7bae3d8b394c3525b092ddaa482 (#456).
- **Next source SHA:** 554993ea67c1ea2b839b40a366dd2fddc40ca7e6 (#457, W-18 canonicalize selected cache base paths).
- **Batch:** 8 commits (#449–456); compare order, author/date and diffs inspected.
- **W-20:** #449 adds five owned scratch-temp prefixes, persists the selected custom cache marker/preference, simulates restart and runs the same `CleanupCacheTemps` routine used by `core.New`. The five owned files must be removed while `foreign.keep`, marker and preference survive. The restart is an in-process state reset/reload, not a separate daemon launch.
- **W-18 Windows tests:** #450 records run 399's three Windows path-spelling assertion failures. #451 adds an `os.SameFile` helper but initially gives it the wrong return type; #452 fixes the helper and triggers run 401. #453 changes the W-20 post-restart assertion to directory identity.
- **W-18 product defect:** #454 shows `CacheDir()` itself returns different path strings for the same directory before and after persisted reload (short 8.3 spelling from process-local setter; canonical long spelling after reload). This may affect pending cleanup comparisons and risks misclassifying the active cache as a previous cache. #455 records the new defect and priority. #456 adds a test-first regression requiring exact path spelling stability and safe consumption of a pending cleanup record for the active cache. No product fix is included through #456.
- **CI:** Run 399 (48366084536) on #447 was Windows-red on three 8.3/long-name comparisons, with other major gates reported passing at the reviewer snapshot. Run 401 (48371667802) on #452 reports Tests/frontend, Static, Generated bindings and Android passing; Windows failed the W-20 path-spelling assertion; Linux, Race and Browser were still in progress at the last agent-log poll. Reviewer confirms the daemon tests passed after #452 while the remaining W-20 failure exposed the product inconsistency. #456 is `[skip ci]`; its stronger regression has no exact-head CI validation. Direct Actions job retrieval returned 404, so results are attributed to source review/agent-log records.
- **W-18 status:** open at #456. The next range contains the product-side cache-base canonicalization and path-identity changes.
- **Local verification:** no local Go tests, compile, gofmt or frontend tests were run. Source requires Go 1.26.11; available Go is 1.23.2.
- **Repository boundary:** no TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 464 (2026-12-21)

- **Audited:** 464 / 522 commits; 58 remain.
- **Last audited source SHA:** 68596d306d6f095ea3771686b9e8a46ac89c28e7 (#464).
- **Next source SHA:** 34d08fbaa32943a7449a8cd379d4194c62e7ae0a (#465, W-18 align remaining Windows cache path expectations).
- **Batch:** 8 commits (#457–464); compare order, author/date metadata and individual diffs inspected.
- **W-18 canonicalization:** #457 applies canonicalCacheBase to SetCache/SetCustomCache. The initial resolver follows existing symlinks; #461 corrects this by Lstat-checking the selected base and preserving symlink/non-directory spelling for fail-closed validation. Missing paths still canonicalize their longest existing prefix without creating the leaf.
- **W-18 identity semantics:** #458 adds sameDirectoryPath using cleaned spelling, existing directory identity (os.SameFile) and identical unresolved suffixes. It is used by pending cleanup and OpenCacheFile/CreateCacheDir checks. #459 exports SameCacheDirectoryPath and applies it to video thumbnails, mountdav resume roots and updater cache validation, with alias/missing-suffix regression coverage.
- **Architecture documentation:** #459 updates docs/architecture/cache-storage.md with canonical setter/reload behavior and alias-aware comparison.
- **Reviewer/CI:** #460 records the Windows daemon-test audit. Run 48376410392 on #459 exposed symlink validation regression, cache_location.go gofmt failure and Windows write-path root alias double-counting. #462 records the failures; #463 confirms #461's Lstat-first correction and specifies filepath.Dir(selectedCache) as the harness custom root; #464 corrects path expectations/root registration and removes the formatting defect.
- **CI status:** Source review/agent-log records Linux and Windows Wails, main Tests and Race failing on run 48376410392; Static, Android and generated bindings passing. Browser and queued Darwin/iOS/WebKit outcomes are not conclusive. Direct workflow-run retrieval returned no records in this audit, so status is attributed to source review/agent-log notes. #461 and #464 are [skip ci]; no post-fix exact-head green run is documented.
- **Resolution:** Product implementation is present and the three named CI causes have corresponding corrections, but their effectiveness is unverified. Record as **partially resolved / unverified**, not closed.
- **Local verification:** No local Go tests, compile, gofmt or frontend tests were run.
- **Repository boundary:** No TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 472 (2026-12-21)

- **Audited:** 472 / 522 commits; 50 remain.
- **Last audited source SHA:** 32795222b6b7bfcea47cef16c3c85cdb34b9f80c (#472).
- **Next source SHA:** 1a8cdff9a5656da5f74e16a5affb9587f782e0e8 (#473, review: record remaining Windows path expectation fix).
- **Batch:** 8 commits (#465–472); compare order, author/date metadata and individual diffs inspected.
- **W-18 Windows follow-through:** #465 adjusts datadir expected paths for canonical bases, missing leaves and a junction-backed cache. #466 adds setter regressions for missing-leaf/no-create behavior and preserving final-component symlink spelling so CacheDir fails closed. #467 corrects malformed/relative preference tests to use filepath.Abs because an existing regular preference file keeps its absolute caller spelling. W-18 has implementation and regression coverage, but this range does not establish a final all-platform green run.
- **W-21 logout:** #468 adds full logout tests for five owned temp prefixes and thumbnail/mount/photo staging trees under a marker-backed custom cache, while requiring the volume marker, foreign base/cache files and OS-default cache sentinel to survive.
- **W-22 concurrent upload + preview:** #469 adds three simultaneous encrypted uploads, blocks Telegram sends after selected-cache ciphertext temp creation, runs an image preview during that overlap, and checks aggregate selected-cache peak/event accounting and cleanup. This uses a test fake and changes no production concurrency behavior.
- **W-23 Unicode long Windows path:** #470 adds a Windows-only test with a 12-component Unicode base exceeding 260 runes, persisted preference reload, CacheDir resolution and cache-temp create/remove. It tests the central cache route, not every Windows cache consumer.
- **CI:** Run 48380653732 on #466 had Static, Race, Android and generated bindings passing at the logged poll; Windows failed two fail-closed preference-path expectations later corrected by #467, while Tests/frontend, Linux Wails and Browser were still running and Darwin/iOS/WebKit queued at that snapshot. Run 48386144220 on #470 is recorded by #471 as failing Windows Wails tests in updater and services/file because expected paths used raw short-name t.TempDir strings. The reviewer says earlier datadir_test path failures were gone. #472 fixes the two confirmed expected-path failures using datadir.CacheBase, but is [skip ci]; no post-#472 CI result is recorded. Other platform outcomes for run 48386144220 are not established by the reviewer note.
- **Outstanding audit item:** #471 requests a wider exact-path-comparison sweep across internal/app, updater, photo_backup, services/file import, mountdav, media/video_thumbnails and mountcontroller. #472 changes only the two confirmed Windows failures; the wider sweep is not evidenced as complete.
- **Resolution:** W-18's main canonicalization and fail-closed setter behavior are implemented and covered by tests, but exact-head CI verification and the broader path-comparison sweep remain incomplete. W-21/W-22/W-23 are test coverage only and pending CI.
- **Local verification:** No local Go tests, build, gofmt or frontend tests were run.
- **Repository boundary:** No TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.


## PR #2 detailed-audit checkpoint — after commit 492 (2026-12-21)

- **Audited:** 492 / 522 commits; 30 remain.
- **Last audited source SHA:** ee12a73cbbc6fe6d34a0fd8e7e3f7e95432a78ce (#492).
- **Next source SHA:** 96617a8f8d93af74e9ec6981744944f5031f6936 (#493, W-17 reject replacement cache volume identity at daemon startup).
- **Batch:** 20 commits (#473–492); compare order, author/date metadata and individual diffs inspected.
- **Windows path sweep:** #473 records a broader scan of internal/app, updater, photo-backup, services/file import, mountdav, video-thumbnail and mountcontroller tests; it reports no remaining mixed short/long path expectation. #475 accepts the scan but notes that using CacheBase() alone as expected value can be self-confirming. #476 adds CacheBase()==EvalSymlinks(cacheBase) input-retention assertions in updater and services/file. The downstream Windows tests still need a run that reaches and passes them.
- **D-R4-4:** #474 marks the reservation waiter/limit-decrease behavior DONE with tests for waiter survival, cancellation and reduced-limit blocking. Run 372 is recorded passing Tests/frontend, Static, race, Windows/Linux, Android, bindings, Browser and iOS; Darwin/standalone WebKit canceled and Windows Store skipped.
- **Workspace work:** #474 marks W-B1/B2/B3 T based on runs 375, 380, 385, 388 and 389, with Linux AppImage's external dbus mirror 404 and canceled platform jobs explicitly noted. W-B4 remains P: #477 adds encrypted multipart source-local staging coverage, #478/#479 repair its import/unused-local build failures, but Linux validation for the scenario has not been established.
- **W-07:** #476 adds encrypted download and folder-download cancellation coverage, including key zeroing, no final publication, staging/temp cleanup and destination-local event-byte checks at cancellation points.
- **W-08/W-09:** #480 adds encrypted PreviewFile coverage with in-memory TDE1 fixture/key zeroing and no disk writes. #481 adds failed video-thumbnail partial-frame cleanup and workspace removal tests.
- **W-11:** #482 adds WebDAV remote failure/recovery/discard cleanup coverage. #483 changes the assertion to HTTP 503 for typed ErrWriteUnavailable, matching the handler contract.
- **W-12/W-13:** #485/#486 extend archive import to encrypted/plain and default/custom cache, add a test-only ciphertext writer and deterministic peak accounting, and add photo-backup cancellation during a 1 MiB copy with partial-stage deletion and source preservation.
- **W-14:** #487 tests malformed daemon preference handling as fail-closed: startup warning, no default-cache fallback or temp writes, and unchanged preference/persistent data.
- **W-15/W-16:** #492 routes restart/default-selection tests through loadDaemonCacheLocation, the same helper invoked by daemon.Run, and asserts valid transitions produce no startup warning.
- **CI:** Run 48397290508 on #478 failed Linux/Windows native compilation and Static due unused wantStorage; #479 removes it, but no post-fix result is recorded. Run 48400399597 on #482 showed four harness assertion/parser failures; #483 fixes the event category, workspace-event count, quoted-path parsing and 503 status. Run 48405066064 on #487 then failed only the W-09 unquoted cache_dir parser case on Linux/Windows; #488 fixes it, and #489–491 document reviewer acceptance. At the recorded poll, Tests/frontend, Static, race, Android and Browser were not all final. No complete post-fix all-platform green run is established. W-23 updater/services assertions were not reached in the failing Windows native step, so those tests remain unverified.
- **Resolution:** D-R4-4 is DONE. W-B1–W-B3 are marked T based on prior run evidence. W-B4 remains pending Linux validation. W-07–W-16 test coverage has expanded, but corrected harness behavior and exact-head CI remain incomplete.
- **Local verification:** No local Go tests, build, gofmt or frontend tests were run.
- **Repository boundary:** No TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.

## PR #2 detailed-audit checkpoint — after commit 512 (2026-12-21)

- **Audited:** 512 / 522 commits; 10 remain.
- **Last audited source SHA:** 8da5b0a6b68cea67ca59dcc295d413b5afb0b564 (#512).
- **Next source SHA:** 819f7364c588ec517f3dcbb474275dbd44f7e3b5 (#513, note browser-journey coverage for the Storage panel); #514 is ac4dd3b39e453e1fdb0f333925c2b933943f4caa (live scratch tracking).
- **Batch:** 20 commits (#493–512); compare ordering, author/date metadata and individual diffs inspected.
- **W-17:** #493 tests daemon startup when the selected mount path remains present but its saved volume-identity marker is replaced. The loader must warn/fail closed, reject CacheDir and leave default cache, OS temp, persistent data, preference and replacement marker untouched.
- **W-18:** #494 uses a regular-file sentinel for Windows and a read-only base on POSIX. #495 asserts the Windows load error; #498 fixes its expected wording. This is a Windows non-directory-child test, not ACL read-only verification.
- **W-20:** #496 proves cleanup preserves a foreign directory with an owned-looking tdrive-upload name and its nested file.
- **Reviewer workspace:** #497 deletes .review and its agent/reviewer/spec/session files. #496 is the last source revision where these artifacts are available.
- **Windows cleanup:** #500 adds Windows-only bounded RemoveAll retries (25–800 ms) and changes go.mod to Go 1.26.12. It retries any non-NotExist error on Windows. #499/#501/#503 are no-diff validation markers; their historic workflow outcomes were not retrieved.
- **Path tests:** #502 adds canonical missing-leaf and Windows case-insensitive comparison helpers for 8.3 paths. #504 is formatting-only.
- **#505 scope:** Settings > Storage usage/categories, selective clearing, thumbnail byte/age preferences, soft-logout clearing, scheduled housekeeping, 8 MiB health probe, cache free-space thresholds, thumbnail copy/restart, diagnostics, separate TDrive-temp staging, portable mode and tdrive cache path|usage|clear.
- **#505 caveats:** the original health-probe buffer panics because its repeated source string is shorter than the 1 MiB slice; #507 fixes it. The initial age cleaner does not track active scratch files; #513 begins live-temp tracking. Initial CLI process-lock protection applies only to thumbnail clearing, not temporary/update clearing. Initial GUI update clearing lacks the later updater-state refusal. Portable setup silently abandons portable mode if directory creation fails; later PR notes describe improved read-only diagnostics.
- **UI/tests/docs:** #506 adds DOM coverage for categories, clearing, health, staging/restart, Choose again/copy thumbnails and diagnostics. #507 stabilizes save/test sequencing. #508 regenerates bindings. #509 documents the feature. #510 removes an unused constructor. #511 improves the empty-clear message. #512 adds browser mocks and an E2E path for usage, thumbnail clearing and health.
- **CI:** Owner comment on 2026-12-11 22:21:56 UTC reports #512 Tests/frontend build, Generated bindings, Static/vulnerability analysis, Race detector, Browser frontend contracts, Wails Linux, Wails Windows and Android passed. macOS, iOS and WebKit were queued. Count this as 8/8 jobs that obtained a runner, not a completed all-platform run. Marker SHA results were not independently retrieved.
- **Resolution:** W-17/W-18/W-20 have specific regression coverage. #500 addresses transient Windows cleanup failures. #505 adds the storage feature, but its live-scratch, CLI concurrency and updater-state gaps require later hardening before the housekeeping implementation can be considered complete.
- **Local verification:** No local Go tests, build, gofmt or frontend tests were run. The #512 CI status above is attributed to the owner's PR comment.
- **Repository boundary:** No TDrive source files, branches or PR state were modified. Documentation updates are confined to public-shed-1.

## PR #2 final detailed-audit checkpoint — after commit 522 (2026-12-21)

- **Audited:** 522 / 522 commits; commit-by-commit audit complete.
- **Last source SHA:** 192927422396f664a18aa0919a0d433321d1c8d7 (#522).
- **Compare ordering correction:** The previous #512 checkpoint incorrectly named #514's live-temp SHA as #513. Actual #513 is 819f7364c588ec517f3dcbb474275dbd44f7e3b5 (test-inventory documentation); #514 is ac4dd3b39e453e1fdb0f333925c2b933943f4caa (live-temp registry).
- **Batch:** 10 commits (#513–522), final compare page inspected; commit metadata and diffs checked.
- **#513:** Documentation adds a cache-storage test inventory.
- **#514–516:** Introduces the per-process live scratch registry, wires it to cache/workspace/staging temp creation and removal, includes TDrive-temp in age-based cleanup, and deliberately leaves startup/sign-out crash cleanup unchanged.
- **#517:** CLI clear for temporary/updates/thumbnails now refuses while a TDrive process lock is active. In-app update clear refuses during updater phases Downloading, Ready and Installing.
- **#518:** Adds cache_rigor_test.go for live scratch/workspace behavior, staging cleanup, symlink safety, marker disappearance/replacement, a base replaced by a link, concurrent scratch lifecycle/sweeps, volume selection flips, concurrent preferences, malformed/linked configuration, unsafe staging and live-record pruning.
- **#519–520:** Portable setup now proves both data/cache folders writable with a probe; failures retain profile paths and are surfaced through PortableIssue in CLI and diagnostics. Adds portable-folder tests.
- **#521:** Updates architecture documentation to match the hardened behavior.
- **#522:** Updates Go dependency modules, notably x/net v0.64.0 and x/crypto v0.60.0, plus related x/* dependencies, addressing advisories named in the commit/PR description.
- **Final CI:** Owner comment reports run 48895338455 on #521 fully green 12/12, including macOS, iOS, WebKit and Windows Store. Final PR description reports run 48970070991 on #522 with all listed checks/builds passing, including vulnerability analysis, race, Browser/WebKit and all platform builds. Historical run 48970070991 was not independently retrievable from Actions; report its result as PR-body evidence.
- **Outstanding review findings:**
  1. **Stale cleaner foreign-directory scope:** RemoveStaleCacheFiles classifies a top-level tdrive-* name as temporary and traverses regular descendants. The #496 preservation test exercises CleanupCacheTemps, not this age-based route. An old file inside a foreign directory with an owned-looking file-temp prefix may be removed. Needs a targeted regression and/or stricter workspace ownership validation.
  2. **Live-record cap:** maxLiveCacheEntries=4096 only triggers pruning of missing paths, then always inserts. If all entries are still live, the map grows beyond 4096; current test covers pruning forgotten names, not hard-cap behavior.
  3. **Guard test gap:** #517's CLI process-lock and updater-state checks have no dedicated behavioral tests in the inspected cache-specific test files. Add tests for each CLI clear category and updater Downloading/Ready/Installing/idle cases.
  4. **Test-count reporting:** final cache_rigor_test.go has 14 top-level Test functions (13 from #518 plus the portable test in #520); the PR body says 16 tests. This may count test cases differently, but it is not 16 top-level tests.
- **Local verification:** No local Go tests, go vet, build, gofmt, frontend or race tests were run in this documentation session. The final CI pass is attributed to repository-owner comment and PR-body evidence.
- **PR status:** PR #2 remains open, not draft and not merged at the observed head. Source TDrive was not modified; only public-shed-1 documentation was updated.







## PR #3 detailed-audit checkpoint — after commit #88 (2026-12-21)

- Audited: 88 / 423 commits. Last source SHA: `9343d04104f3c77fd7f95b19cf7b51abf24882be`.
- Next source commit: #89 `a2ce8a9d982cc8fcaf08f20886e384f0ea67c0e5` (U3 browser drop/data URI parsing). 335 commits remain.
- #82 separates generated physical staging basename (`payload-*`) from Telegram display name via `UploadWithFailuresNamed`, fixing the earlier proposal deviation. #83 adds missing `fmt` import after CI #310 found compile failures on the #82 head.
- #85/#86 add browser payload classification and route HTTP(S) URI-list, Firefox URL and HTML image/video source payloads through the existing queue. #87/#88 add streaming image/video data-URI decoding with a 32 MiB decoded ceiling and bounded encoded-string length.
- U3 remains partial: the classifier recognizes `DataTransfer.files`, but this range does not implement upload of those browser File bytes; blob object URLs are reported unsupported. Linux GTK3 native URI-list interception and real Windows/macOS WebView behavior remain unresolved/unverified.
- Validation: CI #310 on #82 failed Linux/Windows/Android compile because `fmt` was not imported; #83 is skip-CI and there is no later green exact-head run by #88. The next run needs to validate the named uploader and the U2/U3 test surfaces. PR #3 remains open, unmerged and audit-in-progress.


## PR #3 detailed-audit checkpoint — after commit #96 (2026-12-21)

- Audited: 96 / 423 commits. Last source SHA: `3dad38775954dbf803af32c86c1331c0a314b0fc`.
- Next source commit: #97 `dc87ea8d0ffc4baab66f1e9d146177e16aa31e21` (U3 corrected-drop-fallback/CI log). 327 commits remain.
- #91 adds backend-owned browser File staging: random token, private 0700 directory, opaque payload file, 0600 mode, strict ordered base64 chunks <=128 KiB, declared-size/offset checks, free-space and 8 GiB budget charging, abort/cancellation cleanup.
- #92 adds frontend File.slice chunk transport and routes browser File[]/clipboard Files through the same queue, batch lease, named uploader and Activity/progress/cancel flow. It also prefers a matching native Wails path-drop event over browser byte fallback (24 px / one-second match after 250 ms grace). Browser File byte intake is therefore implemented in source; the #88 “not implemented” note is historical and superseded by #92.
- #93 found missing generated App exports/mocks, malformed-base64 sentinel classification and broken no-DOM HTML source extraction. #94 adds generator-emitted methods and mock exports, wraps decode errors and adds a bounded (64 KiB markup / 20 sources / 8 KiB src) fallback; #95 fixes the fallback regex escaping.
- CI #48159580871 on #92 reported the binding/mocks, base64-classification and HTML fallback issues (Android/static passed before cancellation). CI #48164098987 was recorded at #96 with all 11 jobs queued for #95; no completed post-fix pass recorded in the source log. A live check-status query for current PR head e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a on 2026-12-21 returned no check runs. PR description claims a later run 48970072721 passed all jobs; not independently confirmed by that check query.
- Current PR #3 metadata: open, unmerged, mergeable, not draft; head e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a.
- Remaining U3 caveats: blob: object URLs unsupported; browser DOM event delivery remains dependent on actual WebView/OS behavior. Linux GTK3 may intercept HTTPS text/uri-list before WebKit receives it. Native-vs-browser dedup relies on event coordinates/time; needs real cross-platform testing. Regex HTML fallback is bounded but not a complete parser.
- Source repo remains read-only. PR #3 remains audit-in-progress.


## PR #3 detailed-audit completion — 423/423 commits (2026-12-21)

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/3
- **Source head:** `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a`; base/master merge-base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- **Commit audit:** 423 of 423 source commits documented. The published ledger has exactly 423 sequential headings (1–423), no missing/duplicate numbers, and 423 unique SHA fields. One commit-number correction was made around #161–#170 after reconciliation against the full branch commit sequence; the duplicate entries were removed.
- **PR metadata:** Open, unmerged, not draft, mergeable/clean; 423 commits, 133 changed files, +24,924/−93. The current-head check query returned `no_checks` / 0 runs. PR-body references to an older green workflow do not validate the final head.
- **Important residual review risks:** scope expanded beyond original F1 to media tools/platform resolvers, archive imports, cloud shares, Telegram source-copy, CLI, playlists, prefetch and review utilities; the branch-local `.review/` directory was deleted before completion. Helper-tool per-process rates do not enforce a strict aggregate cap when concurrency changes; free-space preflight checks individual rows instead of reserving combined concurrent prefetch size; CLI JSON may expose raw signed URLs; retry/pending-queue recovery is in-memory/simplified; native browser/WebView behavior still needs actual platform verification. Full detail is in PR-03/commits/COMMITS.md.
- **Disposition:** Audit complete only. No approval, merge, close, retarget or ready action performed; do not equate 423/423 commit review with PR acceptance.

## Global audit status after PR #3

| PR | Commit audit | Status |
|---|---:|---|
| #1 | 35/35 | Complete |
| #2 | 522/522 | Complete |
| #3 | 423/423 | Complete |
| #4 | — | Pending; next target |
| #5 | — | Pending |
| #6 | 7/7 | Complete |
| #7–#18 | — | Pending |


## Cross-session checkpoint — 2026-12-21, PR #5 complete

This checkpoint supersedes the older global status table above where it conflicts with the later per-PR audit records.

### Verified progress

| PR | Source commit count | Documented | Status |
|---:|---:|---:|---|
| #1 | 35 | 35 | Complete |
| #2 | 522 | 522 | Complete |
| #3 | 423 | 423 | Complete |
| #4 | 1,079 | 1,078 | In progress — one compare SHA remains unmatched |
| #5 | 423 | 423 | Complete — scratch baseline; not a merge candidate |
| #6 | 7 | 7 | Complete |
| #7–#18 | — | — | Pending |

### PR #5 exact-history reconciliation

- Source head: `44fd5662d66da797778df3a58a6f1a14f37856a1`; base: `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- PR #5 is closed, unmerged and draft. Its title/body explicitly mark it `[DO NOT MERGE]` and describe it as a temporary PR #3 timing baseline.
- Compare against PR #3 head `e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a` returned one commit ahead and one behind, with shared merge base `7c34ae191c3bcf945a80a91be1033a966411efe6`. Therefore commits #1–#422 are shared; PR #5's unique #423 replaces PR #3's dependency-security update with a temporary test instrumentation commit.
- Unique commit #423 (`44fd5662...`) adds elapsed-time markers to `frontend/e2e/biometric.spec.ts` and intentionally throws after the assertions to print the timing string. The timing probe is implemented, but it deliberately makes the test fail if fully traversed; no measured timing result or performance diagnosis is in the commit.
- Exact-SHA workflow-run and combined-status queries returned empty results; no CI pass is claimed. PR comments, reviews and review threads were empty at the time checked.
- Target documentation: `PR-05/commits/COMMITS.md` reuses the 422 fully audited common records from PR-03 and substitutes the unique #423 record; `PR-05/analysis/DEEP-ANALYSIS.md` documents its scope, scratch nature, status and risks.

### PR #4 reconciliation remains open

- Source PR #4 is open, unmerged and not draft at head `aa116db5aac68eb72e04f0a2c99f4c89200811dd`, base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- GitHub PR metadata and exact base-to-head compare report 1,079 commits ahead. The target ledger has 1,078 sequential numbered records ending at the live head SHA. The last record's count mismatch is still unresolved.
- The custom branch commit listing returned at most 1,000 records, and the later REST paging route did not provide a usable full list. Do not infer or invent the missing commit. Reconcile against the complete compare/commit graph when a complete source sequence is available.

### Next work

Continue with PR #7 (PR #6 is already complete), unless a complete source commit sequence becomes available to close PR #4's single-SHA reconciliation. Preserve the source repository as read-only and write only to `silicon-valley-mafia/public-shed-1` on `main`. Use `README.md`, this tracker and `METHODOLOGY.md` as the active handoff set.


## Cross-session checkpoint — 2026-12-21, PR #7 partial audit

This checkpoint supersedes the older progress tables above where they conflict with the later per-PR audit records.

### Verified progress

| PR | Source commit count | Detailed records | Status |
|---:|---:|---:|---|
| #1 | 35 | 35 | Complete |
| #2 | 522 | 522 | Complete |
| #3 | 423 | 423 | Complete |
| #4 | 1,079 | 1,078 | In progress — one compare SHA unmatched |
| #5 | 423 | 423 | Complete — closed, unmerged scratch timing baseline |
| #6 | 7 | 7 | Complete |
| #7 | 953 | 952 | In progress — one compare SHA unmatched |
| #8–#18 | — | — | Pending |

### PR #7 findings and lineage

- Source PR #7: `https://github.com/silicon-valley-mafia/TDrive/pull/7`; head `e996883b3bc883ed0d43fb16c09762ab19704d5b`; base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- GitHub metadata reports closed, unmerged and draft; 953 commits, 341 files, +57,059/−1,003. The PR body describes this as a CI-check-only PR, states that tests passed and says `integration/pr2-pr3` was fast-forwarded to `e996883`.
- Exact base-to-head compare reports 953 commits ahead. The current target PR-07 ledger contains 952 detailed numbered records through the head SHA. One compare-listed source commit remains unmatched. Do not mark PR #7 complete or invent a missing record.
- The PR #7 head is an ancestor of later PR #4 head `aa116db5aac68eb72e04f0a2c99f4c89200811dd`: the compare indicates PR #7 is zero commits ahead and 126 commits behind, with `e996883` as merge base. In the shared PR #4 history ledger, this head appears as commit #952. PR #7's later integration history after this point is excluded from its ledger.
- The unique head diff changes the dropped/pasted/typed-link intake behavior: immediate queueing is the default, review-first remains selectable, link-only search Enter imports, unfocused paste is supported only when no modal is active, and preflight results divide into queue/review/skipped outcomes.
- The exact-head Actions query returned no workflow runs; combined status returned no status entries. The PR description's “tests passed” statement is preserved as PR-body evidence only. Comments, reviews and review threads were empty when queried.
- Target files: `PR-07/commits/COMMITS.md` contains 952 detailed records, including the head commit record inherited from the audited integration history; `PR-07/analysis/DEEP-ANALYSIS.md` documents the direct-intake design, impact, risks, validation limits and inventory gap.

### PR #4 remains unresolved

PR #4 still has 1,079 commits reported by source compare and 1,078 numbered records. PR #7 has a 953/952 mismatch at its historical head. These are linked through the same integration ancestry; one source compare SHA is unmatched in the detailed ledger. Continue to reconcile the exact commit graph; do not guess.

### Next work

Continue with PR #8 (PR #6 is already complete). Keep PR #7 marked in progress until its missing compare SHA is identified and documented. Source `silicon-valley-mafia/TDrive` remains read-only; documentation writes remain confined to `silicon-valley-mafia/public-shed-1` on `main`. Use `README.md`, this tracker and `METHODOLOGY.md` as the active handoff set.


## Cross-session checkpoint — 2026-12-21, PR #8 and PR #19 documented

The documentation scope now includes **PRs #1–#19**. This checkpoint supersedes the earlier progress tables and “Next work” notes above where they conflict with the current verified status.

### Verified progress

| PR | Source commit count | Detailed records | Status |
|---:|---:|---:|---|
| #1 | 35 | 35 | Complete |
| #2 | 522 | 522 | Complete |
| #3 | 423 | 423 | Complete |
| #4 | 1,079 | 1,078 | In progress — one compare SHA unmatched |
| #5 | 423 | 423 | Complete — closed, unmerged scratch timing baseline |
| #6 | 7 | 7 | Complete |
| #7 | 953 | 952 | In progress — one compare SHA unmatched |
| #8 | 956 | 955 | In progress — one compare SHA unmatched |
| #9–#18 | — | — | Pending |
| #19 | 2 | 2 | Complete — CI-only PR; workflow failed in govulncheck |

### PR #8 — Settings polish snapshot

- Source PR: `https://github.com/silicon-valley-mafia/TDrive/pull/8`; base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; head `9952dce3f8a3bd1f5d1a43540ac4068ec33ee07f`.
- GitHub metadata reports closed, unmerged and draft; 956 commits, 345 files, +57,274/−1,011. PR description says it was a temporary CI draft for Settings polish and would be closed.
- Exact base-to-head compare: 956 commits ahead. PR #8 is exactly three commits ahead of PR #7 (merge base PR #7 head `e996883b3bc883ed0d43fb16c09762ab19704d5b`). Its incremental delta is the Settings polish commits #953–#955: dedicated Imports section and Settings polish; switch sizing/Storage locale direction/Svelte lint corrections; and RTL-safe row copy plus Settings navigation E2E.
- Target `PR-08/commits/COMMITS.md` contains 955 individual records through the PR #8 head. One compare SHA remains unmatched. `PR-08/analysis/DEEP-ANALYSIS.md` documents the three-commit incremental scope, the inherited-history boundary, UI/RTL risks and CI evidence limits.
- Exact-head Actions/status lookups for the PR #8 head returned no workflow records/statuses. Do not claim a green CI run based only on the PR description or the “CI only” title.

### PR #19 — direct-download-link import CI check

- Source PR: `https://github.com/silicon-valley-mafia/TDrive/pull/19`; base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; head `f9c7b5989d22b615632d12f2865995bd5a182177`.
- GitHub exact compare confirms 2 commits ahead and 0 behind. Metadata reports closed, unmerged and draft; 22 changed files, +1,246/−8. The PR title/body explicitly say `[DO NOT MERGE]` and state it was a CI check for the upstream link-import PR.
- Commit #1 `e7256e9b014e487e9b2a2c4448286fad2d1445e0` adds the “New > Import from link” workflow: whitespace-separated direct HTTP(S) link parsing, sequential backend downloads into resumable upload staging, progress/cancel, per-link errors, existing upload/encryption/retry integration and cleanup. Commit #2 `f9c7b5989d22b615632d12f2865995bd5a182177` corrects generated Wails binding order and exports LinkDownloadFailure/LinkDownloadResult.
- Target files are complete: `PR-19/commits/COMMITS.md` and `PR-19/analysis/DEEP-ANALYSIS.md`. PR #19 has an exact 2/2 commit inventory and is marked documentation-complete; this does not imply acceptance or merge.
- CI run #559 / run ID `50582032886`, head `f9c7b598...`, completed 2026-12-20 04:51:41 UTC with overall **failure**. Browser frontend contracts, targeted race detector, WebKit media contracts, Linux/Windows/macOS Wails builds, generated bindings, tests/frontend build, Android and iOS jobs succeeded; Windows Store sideload was skipped. Static and vulnerability analysis failed: staticcheck succeeded, govulncheck failed with exit code 3.
- The govulncheck log on Go 1.26.11 identifies four reachable standard-library advisories, each listing Go 1.26.12 as fixed: GO-2026-7052, GO-2026-7051, GO-2026-7049 and GO-2026-7037. Example call traces point to existing analytics, updater, application startup and gallery-server paths; do not attribute the findings to the new link-download code based on this run. The scan also reports two imported-package findings and six required-module findings for which the analyzed code did not appear to call the vulnerable paths.
- Code review risks recorded in the deep analysis: the new downloader accepts HTTP(S) and validates scheme/redirect count, but the inspected code has no private/loopback/link-local/metadata IP filter or DNS-rebinding protection; it imposes a per-file 40 GiB limit and a 100-link count limit but no visible aggregate-byte/disk budget; the no-progress watchdog has no overall duration deadline; and HTML refusal is based on Content-Type rather than full content sniffing. These are review observations, not claims of an executed exploit.
- PR #19 issue comments, reviews and review threads were empty when queried.

### Outstanding inventory reconciliations

- PR #4: exact compare 1,079; ledger 1,078.
- PR #7: exact compare 953; ledger 952.
- PR #8: exact compare 956; ledger 955.

These are integration-lineage snapshots with a single compare/list discrepancy per branch. Preserve all three gaps until the exact missing commit SHA(s) are found. Do not infer the missing record from head position or silently copy post-head commits.

### Next work

The sequential documentation pass for PRs #1–#19 is complete. Next, reconcile the inherited unmatched compare SHAs in PRs #4, #7 and #8; preserve the unresolved status if GitHub history cannot identify the missing entries. Continue to preserve source `silicon-valley-mafia/TDrive` as read-only and write only to `silicon-valley-mafia/public-shed-1` on `main`.

## Historical checkpoint — 2026-12-22 (after PR #11)

- PR #11 exact master-to-head compare: 1,027 commits, 525 changed files, +71,472/−2,976. Its ancestry diverges from PR #10: 42 ahead / 1 behind, merge base ec679917604370898f5bdede68823962e3377134 (PR #10 commit #985). PR #10's workflow commit 6aeea5a is not an ancestor; PR #11 adds its own 42 commits (#986–#1027).
- PR #11 incremental documentation is complete 42/42. The shared inherited prefix has 984 documented records for 985 source commits; with PR #11's 42 records cumulative coverage is 1,026/1,027. Preserve the inherited unmatched SHA from PR #8.
- PR #11 is closed, draft, unmerged and explicitly DO NOT MERGE. Its screenshot folder contains 64 PNGs plus INDEX.md; #986 refreshes eight desktop images. The workflow is identical to PR #10's screenshot-only workflow and grants contents: write. Exact-head check runs = 0; queried Actions inventory has no matching run; pr-217-screenshots artifact count = 0. Screenshot files are committed, but Actions execution/artifact publication remain unverified.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3 incremental; PR #19 2/2 (CI failed govulncheck).
- Pending sequential audit: PRs #12–#18. **Next target: PR #12.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #12)

- PR #12 exact master-to-head compare: 1,029 commits, 526 changed files, +71,478/−2,976. It diverges from PR #11: 3 ahead / 1 behind, merge base at PR #11 commit #1026 (`2bb26c6`). PR #11's workflow commit #1027 is not an ancestor; PR #12 adds its own three commits (#1027–#1029).
- PR #12 incremental documentation is complete 3/3. The common prefix has 1,025 documented records for 1,026 source commits; with PR #12's three records cumulative coverage is 1,028/1,029. Preserve the single inherited unmatched SHA from PR #8.
- PR #12 is closed, draft, unmerged and explicitly DO NOT MERGE. Its screenshot directory contains 65 PNGs plus INDEX.md; #1027 adds the Settings > Mount desktop screenshot and refreshes 13 existing PNGs. #1028 fixes the Mount switch-row inset. The #1027 capture predates #1028 and the new screenshot appears to show the old un-inset layout; no later recapture is present.
- PR #12's final workflow is identical to the screenshot-only workflow in PRs #10 and #11 and grants contents: write. Exact-head check runs = 0; queried Actions inventory has no matching run; pr-217-screenshots artifact count = 0. Screenshot files are committed, but Actions execution/artifact publication remain unverified.
- PR #11's own #1027 workflow commit is not in PR #12's ancestry; the PR #12 ledger's #1027 is a different screenshot-refresh SHA. PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3 incremental; PR #11 42/42; PR #19 2/2 (CI failed govulncheck).
- Pending sequential audit: PRs #13–#18. **Next target: PR #13.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #13)

- PR #13 exact master-to-head compare: 1,074 commits, 583 changed files, +76,126/−2,173. It diverges from PR #12: 46 ahead / 1 behind, merge base PR #12 commit #1028 (`78c79f3`). PR #12's alternate screenshot workflow #1029 is not an ancestor; PR #13 contributes its own #1029–#1074 suffix.
- PR #13 incremental documentation is complete 46/46. The inherited common prefix contains 1,027 detailed records for 1,028 source commits; with these 46 additions cumulative coverage is 1,073/1,074. Preserve the inherited unmatched SHA from PR #8.
- PR #13 is closed, draft, unmerged and explicitly DO NOT MERGE. Its #1029 Mount screenshot refresh is after PR #12's inset fix and visibly shows the inset. The PR adds broader retry, upload, cache, Telegram and projection fixes ahead of its Android/phone retry focus.
- Exact-head CI run #542 / ID 49872184639 ended cancelled. Six checks passed (Tests/frontend build, targeted race, static/vulnerability, Android, Windows and generated bindings), Browser frontend contracts failed (218 Chromium passes; WebKit 7 passes/1 navigation click timeout), and five other jobs were cancelled. Failure artifact 17033434569 uploaded. No all-green full-matrix result.
- PR #13 review submissions = 0 and issue comments = 0. Review-thread pagination query returned an error, so complete absence of review threads is not asserted. PR body says worker fixes were checked before transfer to integration; this audit does not verify that transfer.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #19 2/2 (CI failed govulncheck).
- Pending sequential audit: PRs #14–#18. **Next target: PR #14.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #14)

- PR #14 exact master-to-head compare: 1,072 commits, 585 changed files, +76,222/−2,189. Relative to PR #13 it is diverged, 3 ahead / 5 behind, with merge base at PR #13 commit #1069 (`b60dc99`). PR #13 commits #1070–#1074 are not ancestors; PR #14 has its own three-commit suffix #1070–#1072.
- PR #14 incremental documentation is complete 3/3. The 1,069-commit common prefix has 1,068 detailed records; with three PR #14 entries cumulative coverage is 1,071/1,072. Preserve the inherited unmatched SHA from PR #8.
- PR #14 #1070 consolidates/reworks the phone-pick, Android-folder and desktop failed-upload persistence work overlapping PR #13's five non-ancestor commits. #1071 redacts saved failure messages and removes persisted source paths at any logout; #1072 tests those privacy/logout behaviors.
- PR #14 is closed, draft, unmerged and explicitly DO NOT MERGE. Its body says changes are moved to integration after closure; this audit does not independently verify the transfer.
- Exact-head CI run #544 / ID 49882654474 failed overall: seven checks passed, Windows Wails failed during Go module checksum verification against `sum.golang.org` (HTTP/2 `INTERNAL_ERROR`), three jobs were cancelled and Windows Store package was skipped. Linux Wails/AppImage smoke and Android arm64 artifacts were uploaded. Windows Wails install failed before the app build; this is a dependency-verification transport failure, not an observed source compile/test failure.
- PR #14 review submissions = 0 and issue comments = 0. Review-thread pagination query returned an error, so complete absence of review threads is not asserted.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #13 46/46; PR #19 2/2 (CI failed govulncheck).
- Pending sequential audit: PRs #15–#18. **Next target: PR #15.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #15)

- PR #15 exact master-to-head compare: 1,073 commits, 585 changed files, +76,366/−2,189. Relative to PR #14 it is diverged, 3 ahead / 2 behind, with merge base at PR #14 commit #1070 (`8cb9642`). PR #14 commits #1071–#1072 are not ancestors; PR #15 has its own suffix #1071–#1073.
- PR #15 incremental documentation is complete 3/3. The 1,070-commit common prefix has 1,069 detailed records; with three PR #15 entries cumulative coverage is 1,072/1,073. Preserve the inherited unmatched SHA from PR #8.
- PR #15 #1071 replays the saved-report privacy/logout fix and its regression test together. #1072–#1073 add six retry-related UI messages to 24 desktop locale catalogs (ar, bn, de, es, fa, fr, he, hi, id, it, ja, ko, nl, pl, pt-BR, pt-PT, ru, th, tr, uk, ur, vi, zh-CN, zh-TW). All six keys and `{drive}`/`{count}` placeholders were checked across all 24 catalogs.
- PR #15 is closed, draft, unmerged and explicitly DO NOT MERGE. Its body says the CI-only changes are moved to integration after closure; this audit does not independently verify that transfer.
- Exact-head CI run #546 / ID 49892739154 concluded cancelled. Seven checks passed (Tests/frontend build, targeted race, static/vulnerability, browser contracts, generated bindings, Android and Windows Wails); one Linux Wails job failed at AppImage smoke after BuildKit received Docker Hub `unauthorized: incorrect username or password`; four jobs were cancelled (macOS/arm64, iOS, separate WebKit media, Windows Store). Windows and Android artifacts were uploaded; the AppImage smoke artifact was not.
- PR #15 review submissions = 0 and issue comments = 0. Review-thread pagination query returned an error, so complete absence of review threads is not asserted.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #13 46/46; PR #14 3/3; PR #19 2/2.
- Pending sequential audit: PRs #16–#18. **Next target: PR #16.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #16)

- PR #16 exact master-to-head compare: 1,073 commits, 588 changed files, +77,209/−2,210. It diverges from PR #15: 2 ahead / 2 behind, with merge base at PR #15 commit #1071 (`c730da5`, saved-report privacy/logout fix). PR #15's two locale commits #1072–#1073 are not ancestors; PR #16 has its own suffix #1071–#1072.
- PR #16 incremental documentation is complete 2/2. The 1,071-commit common prefix has 1,070 detailed records; with the two PR #16 entries cumulative coverage is 1,072/1,073. Preserve the inherited unmatched SHA from PR #8.
- PR #16 #1071 consolidates six retry strings across all 24 desktop locale catalogs (all keys and `{drive}`/`{count}` placeholders verified; commit says machine-translated and requests native review). #1072 adds fixes for CLI partial JSON imports and destination validation, context-cancelled daemon uploads, URL prefetch refetch accounting, retry pending-URL state, folder/source-copy cancellation and reconciliation, password-reset vault refresh, Telegram message-ID attribution, full-logout WAL/SHM cleanup and cache settings rollback/portable restart state.
- PR #16 is closed, draft, unmerged and explicitly DO NOT MERGE. Its body says the CI-only changes are moved to integration after closure; this audit does not independently verify that transfer.
- Exact-head CI run #548 / ID 49902387269 failed overall: seven checks passed (Tests/frontend build, targeted race, static/vulnerability, browser contracts, generated bindings, Android and Windows Wails); the Linux Wails job failed during AppImage smoke when Docker Hub rejected the BuildKit image pull with `toomanyrequests: too many failed login attempts for username or IP address`; three jobs were cancelled (macOS/arm64, iOS, separate WebKit media), and Windows Store packaging was skipped. Wails app and AppImage generation completed before the smoke failure. Windows and Android artifacts were uploaded; no AppImage smoke artifact was produced.
- PR #16 review submissions = 0 and issue comments = 0. Review-thread retrieval returned no entries but failed its pagination check, so complete absence of review threads is not asserted.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #13 46/46; PR #14 3/3; PR #15 3/3; PR #19 2/2.
- Pending sequential audit: PRs #17–#18. **Next target: PR #17.**
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Historical checkpoint — 2026-12-22 (after PR #17)

- PR #17 exact master-to-head compare: 1,077 commits, 642 changed files, +78,622/−2,390. It diverges from PR #16: 5 ahead / 1 behind, with merge base at PR #16 commit #1071 (`697ba6f`, desktop locale commit). PR #16 #1072 is not an ancestor; PR #17 has its own suffix #1073–#1077.
- PR #17 incremental documentation is complete 5/5. The 1,072-commit common prefix contains 1,071 detailed records; with five PR #17 entries cumulative coverage is 1,076/1,077. Preserve the inherited unmatched SHA from PR #8.
- PR #17 #1073 is an exact replay of PR #16 #1072: same 29 changed paths, resulting blob SHAs and patch content. #1074 adds auth/daemon shutdown, folder-path ambiguity, Matroska SeekHead and mount/WebDAV recovery fixes. #1075 adds projection-cycle termination, login-generation isolation, serialized encryption password creation, trashed-thumbnail caching, deletion reconciliation, MIME-aware initial-scan spool and Telegram media-connection scope fixes. #1076 adds Android lifecycle/backup/download-export, strict iOS bridge origin, Windows installer signing, drive-pinned trash deletion, safe Downloads-only sharing, and frontend move/auth/preview/prefetch/modal/viewer fixes. #1077 adds a thumbnail cache to the corresponding rendition-test fixture.
- PR #17 is closed, draft, unmerged and explicitly DO NOT MERGE. Its body says CI-only changes are moved to integration after closure; this audit does not independently verify that transfer.
- Exact-head Actions run #551 / ID 49917296849 is marked failure at workflow level, but its 12 check-runs show 8 success, 3 cancelled and 1 skipped, with no check-run explicitly failed. The source of this conclusion discrepancy is not shown in the retrieved job records. All completed jobs passed: browser contracts, static/vulnerability analysis, Linux Wails/AppImage smoke, Android, tests/frontend build, generated bindings, Windows Wails/installer and targeted race detector. Cancelled: macOS/arm64, iOS, separate WebKit media; Windows Store package skipped. AppImage smoke artifact 17054324620, Windows artifact 17053783107, Android artifact 17053238281 uploaded.
- PR #17 review submissions = 0 and issue comments = 0. Review-thread retrieval returned no entries but failed its pagination check, so complete absence of review threads is not asserted.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #13 46/46; PR #14 3/3; PR #15 3/3; PR #16 2/2; PR #19 2/2.
- Pending sequential audit: **PR #18**.
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.

## Current checkpoint — 2026-12-22 (after PR #18)

- PR #18 exact master-to-head compare: 1,075 commits, 647 changed files, +79,266/−2,458. It diverges from PR #17: 2 ahead / 4 behind, with merge base PR #17 commit #1073 (`433987b`). PR #18 has its own two-commit suffix #1074–#1075.
- PR #18 incremental documentation is complete 2/2. The 1,073-commit common prefix has 1,072 detailed records; adding two PR #18 entries gives 1,074/1,075 cumulative coverage. Preserve the inherited unmatched SHA from PR #8.
- PR #18 #1074 has the same Git tree SHA as PR #17 HEAD and consolidates PR #17 #1074–#1077 exactly (67-path union, no new tree content). #1075 adds WebDAV pending empty-create visibility and flush-before-MOVE, hard-delete postcommit work outside maintenance timeout after the durable marker, Android folder-picker generation IDs/retired-pick handling, notification action delivery after page load and strict channel E2E mock responses.
- PR #18 is closed, draft, unmerged and explicitly DO NOT MERGE. Its body says the CI-only changes moved to integration after closure; run #554 uses the same exact head SHA on branch `integration/pr2-pr3`, but no master/production merge is established.
- Exact-head scratch run #553 / ID 49926127898 is marked failure: 9 jobs succeeded, 2 were cancelled, 1 skipped; the failed-job log query returned zero failed jobs, so the workflow-level failure cause is unexplained. iOS simulator artifact 17059871307, AppImage 17059407131, Android 17059041538 and Windows 17058623266 uploaded.
- Exact-head integration-branch run #554 / ID 49928170517 concluded cancelled: 8 successful jobs and 4 cancelled (macOS, iOS, Linux Wails and Windows Store). Android artifact 17060120302 and Windows artifact 17059409656 uploaded.
- PR #18 review submissions = 0 and issue comments = 0. Review-thread retrieval returned no entries but failed its pagination check, so complete absence of review threads is not asserted.
- PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #9 is documented 28/28 on its own compare; PR #10 3/3; PR #11 42/42; PR #12 3/3; PR #13 46/46; PR #14 3/3; PR #15 3/3; PR #16 2/2; PR #17 5/5; PR #19 2/2.
- Sequential PR documentation #1–#19 is complete. Next task: reconcile the inherited unmatched compare SHAs in PRs #4, #7 and #8.
- Source silicon-valley-mafia/TDrive remains read-only. Write only to silicon-valley-mafia/public-shed-1 on main.









## Historical checkpoint — 2026-12-21 (after PR #9)

- PR #9 exact base-to-head compare: 984 commits; PR #8 head is merge base; 28 incremental commits (#957–#984) are recorded in `PR-09/commits/COMMITS.md`; analysis is in `PR-09/analysis/DEEP-ANALYSIS.md`.
- PR #8 inherited ledger covers 955/956 source compare commits. PR #9 therefore records 983/984 cumulatively; keep the single inherited unmatched SHA unresolved.
- PR #9 is closed, draft, unmerged and explicitly DO NOT MERGE. Its final workflow replaces normal CI with screenshot-only capture and grants `contents: write`. Exact-head Actions/check-run queries returned zero; current scratch ref returns 404. Screenshot execution/artifact delivery remain unverified.
- PRs #4, #7 and #8 still each have one unmatched compare SHA. PRs #1, #2, #3, #5, #6 and #19 have complete inventories; PR #19's CI failed `govulncheck`.
- Pending sequential audit: PRs #10–#18. **Next target: PR #10.**
- Source `silicon-valley-mafia/TDrive` remains read-only. Write only to `silicon-valley-mafia/public-shed-1` on `main`.

## Historical checkpoint — 2026-12-22 (after PR #10)

- PR #10 exact master-to-head compare: 986 commits, 499 changed files, +68,206/−2,955. All three incremental commits (#984–#986) are documented. PR #10 diverges from PR #9: three commits ahead, one behind, merge base at PR #9 commit #983. PR #9's final CI commit #984 is not an ancestor of PR #10 and is excluded from PR #10's inherited history.
- PR #10's own commit #984 adds 64 PNG screenshots plus `INDEX.md`; #985 fixes folder-copy retry/cancel state and a password-reset mount race; #986 reapplies the screenshot-only CI workflow.
- Inherited coverage: PR #8 contributes 955 documented records for 956 source commits; PR #9 commits #957–#983 contribute 27 shared records. Including PR #10's three commits gives 985/986 cumulative records; preserve the one unmatched inherited SHA.
- PR #10 is closed, draft, unmerged and explicitly DO NOT MERGE. Exact-head check runs = 0; the Actions run inventory has no matching run; `pr-217-screenshots` artifact count = 0; scratch ref lookup = 404. The 64 committed PNGs exist in the source tree, but Actions artifact publication is unverified.
- PR #9 remains documented at 28/28 for its own compare; its final workflow commit is not part of PR #10's history. PRs #4, #7 and #8 each retain one unmatched compare SHA. PR #19 remains complete at 2/2 with CI failed in `govulncheck`.
- Pending sequential audit: PRs #11–#18. **Next target: PR #11.**
- Source `silicon-valley-mafia/TDrive` remains read-only. Write only to `silicon-valley-mafia/public-shed-1` on `main`.

## Current checkpoint — 2026-12-22 (commit SHA reconciliation)

- Source Git compare was performed read-only against PR refs #4, #7 and #8, each from merge base `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`. The 1,079 / 953 / 956 source commit lists were compared by full SHA against their destination ledgers. Each originally had exactly one missing SHA and no extra/stale SHA.
- The shared missing SHA is `df4030a98717dab2179ab53fd41edb91af18723b`, source compare position #698 in all three PRs. It is a child of `9fb06efb13ecc04cc1333b12f950057c33b4cf6b` (legacy ledger #697); the following source commit `d5dd6782de557e45185789ae9e938522fe29294d` (legacy ledger #698) names it as parent. Its subject is “U3: record folder drag marker CI handover [skip ci]”.
- The missing change is limited to `.review/AGENT-LOG.md` (+8/−1): a CI handover snapshot for folder-row drag-marker work. It adds no application code or tests and is marked `[skip ci]`; the log references an earlier SHA, and this supplemental commit is not represented as CI-validated.
- Supplemental, unnumbered records have been inserted at exact source-order position #698 in PR #4, #7 and #8 ledgers. Legacy numbering is retained so downstream links and cross-references remain valid. Compare SHA coverage is now complete: PR #4 1,079/1,079 (1,078 numbered + 1 supplemental); PR #7 953/953 (952 numbered + 1 supplemental); PR #8 956/956 (955 numbered + 1 supplemental).
- Corrected cumulative compare-SHA coverage in commit ledgers and deep analyses: PR #9 984/984; #10 986/986; #11 1,027/1,027; #12 1,029/1,029; #13 1,074/1,074; #14 1,072/1,072; #15 1,073/1,073; #16 1,073/1,073; #17 1,077/1,077; #18 1,075/1,075. PR #19 remains 2/2.
- Diff-analysis entries and CI conclusions were not re-audited or altered by this inventory reconciliation. Completeness of commit SHA coverage is separate from test/CI success; existing failed, cancelled, unverified and do-not-merge statuses remain unchanged.
- Source `silicon-valley-mafia/TDrive` remained read-only. Only `silicon-valley-mafia/public-shed-1` branch `main` was modified.


## Current checkpoint — 2026-12-24 (PR #4 head refresh)

- PR #4 advanced from aa116db5aac68eb72e04f0a2c99f4c89200811dd to f5be48ef62bdcb4ee7858ca54431c932405bbdd0 on branch integration/pr2-pr3, base master at d1f8b257f2aecebbbc2da542b2f4d17df86d3c24.
- The base-to-head compare reports 1,090 commits. The new 11-commit linear suffix is documented as #1079–#1089 in PR-04/commits/COMMITS.md; deep analysis is refreshed in PR-04/analysis/DEEP-ANALYSIS.md.
- Coverage: 1,089 numbered records plus the supplemental source compare-position #698 record for df4030a98717dab2179ab53fd41edb91af18723b, yielding 1,090/1,090 compare SHA coverage. The prior #1078 numbering and legacy references are preserved.
- Current PR metadata at time checked: open, unmerged, not draft, mergeable; 688 changed files, +94,360/−2,622. This is a point-in-time snapshot, not a permanent PR status.
- Exact-head Actions run 51366270480, attempt 2, has aggregate conclusion **failure**. Eight job groups passed (Windows/Linux Wails builds, Android arm64, Go/frontend tests, generated bindings, browser contracts, targeted race detector, static/vulnerability analysis); WebKit, iOS and macOS jobs were cancelled; Windows Store sideload was skipped. Do not mark the workflow fully green.
- Live Google Drive/X/helper-download tests are livenet tagged and were not established as part of the ordinary CI run. PR handover says shared-drive encryption is still not implemented; downloaded helper updates are not managed by the current UI.
- PRs #1–#18 remain at the same live heads/counts in the 2026-12-24 refresh. PR #19 was added as an expanded-scope item after the initial #1–#18 request; its newer 3-commit head is reconciled below.
- Source silicon-valley-mafia/TDrive remains read-only. All documentation writes target silicon-valley-mafia/public-shed-1, branch main.

## Live PR head verification — 2026-12-24

All 18 requested pull requests were queried directly from GitHub on 2026-12-24. Their live head SHAs and commit counts match the destination documentation inventory after the PR #4 refresh. No additional commit suffix was found on any PR beyond the already documented PR #4 commits #1079–#1089.

| PR | Live commits | Live head SHA | State |
|---:|---:|---|---|
| #1 | 35 | 727859742a5fb217bc80ed8018e73d85521413ee | closed, unmerged |
| #2 | 522 | 192927422396f664a18aa0919a0d433321d1c8d7 | open |
| #3 | 423 | e82ffb0f10651d8ce1d8fa85951f70ea6d58e92a | open |
| #4 | 1,090 | f5be48ef62bdcb4ee7858ca54431c932405bbdd0 | open |
| #5 | 423 | 44fd5662d66da797778df3a58a6f1a14f37856a1 | closed, draft, unmerged |
| #6 | 7 | f326ed332eb84fd7de4fc7455a11306ffc729b96 | open |
| #7 | 953 | e996883b3bc883ed0d43fb16c09762ab19704d5b | closed, draft, unmerged |
| #8 | 956 | 9952dce3f8a3bd1f5d1a43540ac4068ec33ee07f | closed, draft, unmerged |
| #9 | 984 | b9d4558c4c1b6d01638bd611456678748a78037b | closed, draft, unmerged |
| #10 | 986 | 6aeea5a3209a571ff5cca5c38dae6ea8cab191cf | closed, draft, unmerged |
| #11 | 1,027 | 5ab2662eb4eb5c6da78c4ce83b9f194ea3777c06 | closed, draft, unmerged |
| #12 | 1,029 | 91289dc9c28bfe187a4e9eb3853122d368eb6a2e | closed, draft, unmerged |
| #13 | 1,074 | 95d6ecf5357d470ea7dd9bf6fdabac5838447794 | closed, draft, unmerged |
| #14 | 1,072 | f89ace616c49c9fbc02d4aa95fcd1ea9971369d2 | closed, draft, unmerged |
| #15 | 1,073 | 08abcf76b1a582d35a4cc48b484856b5ab6d4a9d | closed, draft, unmerged |
| #16 | 1,073 | 0242914400ed5a1b7fcefba01fdf6045995e5dc6 | closed, draft, unmerged |
| #17 | 1,077 | 47ed560a8bf01ae2cfdd6ddc445c94b84bc83267 | closed, draft, unmerged |
| #18 | 1,075 | 05b5435378ec766fadf4dbeae2aba6f14f27396f | closed, draft, unmerged |

This is a live metadata/head comparison, not a new per-commit diff audit of PRs #1–#18. Since each of those PR heads and recorded commit counts matches the destination inventory, the existing SHA-by-SHA compare audits remain applicable. CI state and merge readiness are separate from documentation completeness. PR #19 was checked separately and is updated below.

## PR #19 current-head update — 2026-12-24

- **Source PR:** https://github.com/silicon-valley-mafia/TDrive/pull/19
- **Current state:** closed, draft, unmerged; title and body explicitly identify it as a CI-only check and say DO NOT MERGE. The base is `master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`; the head is `feat/import-from-link` at `fffaf4b61478811222048ba5cf700e3bfdf779bf`.
- **Inventory:** the exact base-to-head compare is 3 ahead / 0 behind, 3 total commits, with the base SHA as merge base. PR metadata reports 24 changed files, +1,589/−8. Commits #1 and #2 remain unchanged; commit #3 (`fffaf4b61478811222048ba5cf700e3bfdf779bf`) is the sole new suffix commit and is documented in `PR-19/commits/COMMITS.md` and `PR-19/analysis/DEEP-ANALYSIS.md`.
- **Commit #3 scope:** recognizes public Google Drive file-share URL forms, rewrites them to the Drive download endpoint, follows one Drive virus-scan confirmation form/link, and adds specific folder/private/quota errors. Five files changed (+350/−7): architecture docs, LinkImportModal subtitle, `link_import.go`, new `link_import_drive.go`, and new `link_import_drive_test.go`.
- **Exact-head CI:** Actions run `51329041986` returned 12 checks: 8 success, 1 failure, 2 cancelled and 1 skipped. Staticcheck passed, but `govulncheck` failed with exit code 3 for GO-2026-7052, GO-2026-7051, GO-2026-7049 and GO-2026-7037 in Go 1.26.11; logs list Go 1.26.12 as fixed. The trace examples point to existing analytics/updater/app-startup/gallery-server paths, not specifically to the new Drive code. macOS and iOS jobs were cancelled; Windows Store sideload was skipped.
- **Review notes:** Drive form/action URLs are constrained to Drive hosts, but the shared HTTP client's later redirect hops still check only scheme and count; no private-address/DNS-rebinding filter or aggregate batch-byte budget is established. The HTML parser is provider-specific and signature-based. These are documented review questions, not fixes claimed by #3.
- **Disposition:** 3/3 source commits are now documented. This confirms documentation coverage only; PR #19 remains closed, draft, unmerged and DO NOT MERGE. No PR state, review, or branch action was performed.



Source silicon-valley-mafia/TDrive remains read-only. The audit and tracker are maintained only in silicon-valley-mafia/public-shed-1 on main.Source silicon-valley-mafia/TDrive remains read-only. The audit and tracker are maintained only in silicon-valley-mafia/public-shed-1 on main.




