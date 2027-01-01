# [Perf] Bounded-memory encryption, staging and SSD write amplification

**Prepared by ChatGPT (OpenAI).**

## Original report

Community source 18 reports roughly 100 GB/day of SSD writes while using TDrive and asks to reduce temporary-file write amplification without moving unbounded data into RAM. It proposes measuring reads/encryption/staging/upload bytes, using streaming where retry semantics permit, and integrating with the existing cache/storage work rather than adding a second path setting.

Source: [18-bounded-memory-encryption.md](../Community-2026-11-24/18-bounded-memory-encryption.md), blob `77ade3a6fe8f0f53f55cefb07c70770139518f38`.

## Current upstream state

- Repository: `jeetrex17/TDrive`, branch `master`.
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48` (2026-12-23 16:44:58 UTC).
- Latest stable release: v2.4.0, published 2026-12-06.
- Upstream issue [#206 — configurable cache/storage location](https://github.com/jeetrex17/TDrive/issues/206) remains **OPEN** (updated 2026-12-23).
- Upstream PR [#217](https://github.com/jeetrex17/TDrive/pull/217), opened from the cache-storage work, was **CLOSED without merge** on 2026-12-17.
- In the user's separate repository `silicon-valley-mafia/TDrive`, PR [#2](https://github.com/silicon-valley-mafia/TDrive/pull/2) (cache path / large temporary-files folder) and PR [#4](https://github.com/silicon-valley-mafia/TDrive/pull/4) (combined cache, temp, write-path and bounded-memory work) remain **OPEN**. PR #4 head at inspection: `f5be48ef62bdcb4ee7858ca54431c932405bbdd0`. These are not upstream-merged changes.

## Current upstream encryption and upload path

### TDE1 encryption is already bounded-memory

`backend/crypto/stream.go`, blob `ec17605c1a927fb00139d7be0656d7439a3f9292`, documents:
- 50-byte TDE1 header (magic, flags, 64 KiB chunk size, random salt, random nonce prefix, plaintext size).
- Per-chunk AEAD with a 16-byte tag.
- `EncryptStream` uses one `chunkSizePlain` (64 KiB) buffer; its documented memory footprint is approximately 64 KiB regardless of file size.
- The implementation does not read a whole large file into a `bytes.Buffer`.

`backend/crypto/stream_test.go`, blob `5786315cb776f9356acc8ef952902510c29d10ed`, covers round-trip, wrong key, tampered chunk, truncation, large-file streaming, counter overflow, invalid key and short writes. It does not itself provide an OS-level peak-memory benchmark, but the fixed-size buffer is explicit in code.

### Single-part encrypted upload

`backend/services/file/service.go`, blob `b5daf9981f221002cc0cfafe62aac981409abf36`, `writeCiphertextTemp` creates `tdrive-upload-*` through `datadir.CreateCacheTemp`, streams TDE1 ciphertext into it, seeks back to offset zero, and supplies the seekable file to the upload retry path. This is a full ciphertext temp write, not an unbounded memory buffer.

### Multipart encrypted upload

`backend/services/file/upload.go`, blob `6d54773a938039722a07217d1431ab76661ce12b`:
- Starts `EncryptStream` in a goroutine and connects it to the part loop through `io.Pipe`.
- For each encrypted part, calls `stageUploadPart` and uploads from the resulting seekable temp file.
- The part temp is needed by the current retry path: `retryVisibleSend` rewinds a seekable reader before retrying, while the encryption pipe itself is not seekable.
- `uploadSourceTempDir(plainFile)` supplies the source directory. `createTempWithFallback` prefers that source-local directory on desktop, then falls back to `datadir.CreateCacheTemp`. Therefore encrypted multipart staging can write to the source volume (which may be the SSD) even though encryption itself is streamed.
- The retry/cancellation path deletes staged parts and cleans up already-sent orphan parts when required.

The Telegram API accepts reader-like upload input; the explicit seekability requirement comes from TDrive's retry/idempotency wrapper and current per-part staging design. Do not state that Telegram itself universally requires a full seekable ciphertext file.

### Resumability and mount writes

- `upload.go` enters the resumable journal only when `resumable && !wantEncrypted`; encrypted uploads are not durably resumable across restart in current upstream. They have in-call retries and multipart cleanup semantics. Do not imply encrypted resume is already supported.
- `backend/mountwrite/staging.go`, blob `1d95597972e5080760bbd98e336f4908d2a8e790`, uses a disk-backed, quota-bounded stage with hashing, length validation and recovery. This is recovery-critical state; it must not be silently moved into volatile RAM.
- `backend/mountwrite/staging_test.go`, blob `179b58142ec8d3432282c7160f7fe8a36c6bc717`, covers quota, cancellation, length mismatch, startup accounting, cleanup and recovery.

## Existing cache-storage work in the user's fork

PR #4 already contains substantial work relevant to this proposal:

- `backend/datadir/staging.go`, blob `bebb692ea533718bf61e723e7279e6b831666368`, adds an optional large-temporary-files folder (`TDrive-temp`) separate from the normal cache, with validation, overlap checks, restart activation and safe cleanup.
- `CreateCacheTemp` first tries `createStagingTemp`; when no staging folder is configured/usable it falls back to the selected cache directory.
- `backend/datadir/datadir.go`, blob `40a862036d55e0a06fd0332e02ec2727c05e53c5`, adds `LogTempFileWrite` / `LogStagingWrite`; `TDRIVE_CACHE_TRACE=1` logs component, logical bytes and storage classification without exposing source file names.
- `backend/services/file/service.go`, blob `ec6a6286785a12797651b84db8e523c7a51c97c3`, logs `upload-ciphertext` and `upload-part` temp writes.
- `backend/datadir/writepaths_test.go`, blob `f8d3e7371962d4cd8f26309467a59fc340f18591`, has a write-path harness that snapshots default/custom cache, source-local, persistent-data and OS-temp roots, captures component/storage events and peak live bytes. It includes tests for default/custom cache temps, plain multipart (no staging), encrypted multipart source-local vs custom-cache staging, encrypted/plain upload, low-memory upload, cancellation, Telegram failure, crash-restart cleanup, WebDAV/mount staging and concurrent uploads.
- `backend/datadir/cache_rigor_test.go`, blob `f649125e139912f1db2a029240e420a14e721966`, tests staging-folder cleanup and unavailable-volume fallback.
- `backend/services/file/upload_retry_test.go`, blob `5acb0b75e8564f234b85fa35718091d2d4abab61`, covers transient encrypted multipart retries, idempotent accepted receipts, cancellation/unknown outcomes and cleanup.
- The PR #4 branch also contains the shared bounded-memory budget work for caches/decoding; this is separate from the fixed 64 KiB TDE1 stream buffer.

### Important integration gap in the open fork PR

In PR #4's `backend/services/file/service.go`, `createTempWithFallback` checks `datadir.CacheOverrideConfigured()`. If a custom cache override is set, upload-part staging goes through `CreateCacheTemp` (and therefore can use the large-temporary-files folder). If no custom cache override is set, it prefers the source directory. The test `TestWritePathHarnessEncryptedMultipartSourceLocalStagingAndCacheOverride` explicitly verifies this source-local default and the custom-cache override.

Consequently, configuring only the separate large-temporary-files folder may not redirect encrypted multipart part staging away from the source volume. This should be clarified or covered by a staging-only test in PR #4; do not add another cache-path setting. If the intended UX is that the large-temp folder alone receives every large upload scratch file, `createTempWithFallback` needs to consider the active `StagingDir` before source-local fallback.

The write-path harness measures TDrive-managed logical temp-file bytes and storage roots. It is not a hardware/OS physical-write counter and does not prove the user's reported 100 GB/day. It also does not yet provide a complete byte ledger for source reads, CPU encryption work, Telegram network bytes and OS-level write amplification.

## Disposition

**ALREADY_TRACKED — do not create a duplicate upstream issue or second cache-path setting.**

Upstream issue #206 already tracks configurable cache/storage location. The user's fork PRs #2/#4 are the active implementation path for cache override, large temporary files, write-path telemetry and bounded memory. Upstream PR #217 was closed unmerged, so these changes are not in upstream master yet.

The remaining action belongs in the existing PR #4 work: decide whether large-temp-only configuration should also receive encrypted multipart part files; add a test for that mode; and keep the source-local default behavior explicit if intentional. Before claiming a 100 GB/day reduction, use the component/storage trace and compare with OS-level disk-write telemetry on the user's machine.

## Guardrails for the existing work

- Keep TDE1 encryption/decryption streaming and bounded; never allocate a whole-file in-memory buffer.
- Preserve per-part retry/idempotency and cleanup; if a seekable ciphertext representation remains necessary, place it in the selected cache/staging directory.
- Do not move journals, mount-write recovery state or manifests into volatile RAM.
- Do not claim encrypted uploads are resumable across restart; current resumable journal excludes encrypted uploads.
- Test single-part and multipart encrypted uploads, retry after partial reads/accepted receipts, cancellation, ENOSPC, cleanup after restart, mount-write durability, and encryption/decryption compatibility.
- Measure component bytes and storage location; distinguish logical staged bytes from actual physical SSD writes.

No upstream issue/PR/comment or source code was created or modified. No local Go tests or physical-disk benchmark was run.


## Related upstream PR #220 — direct-link import staging

PR [#220 — Import files from direct download links](https://github.com/jeetrex17/TDrive/pull/220) is OPEN at head `fffaf4b61478811222048ba5cf700e3bfdf779bf` (updated 2026-12-23 12:36:56 UTC). It downloads direct HTTP(S)/Google Drive file links into the existing upload staging folder, then passes the staged file to the normal upload pipeline; completed copies are removed after send, cancellation removes partial copies, and startup cleanup removes leftovers on desktop. Its description explicitly acknowledges that this flow doubles disk use and waiting compared with an already-local source file. It has no related upstream issue.

This is an additional staging path to include in write-path diagnostics, not a reason to create a second cache setting or duplicate upload pipeline. When #206/cache-storage work is integrated, verify that the direct-import download temp and subsequent encrypted upload temp/parts all honor the selected cache/large-temp policy. The fork PR #4 write-path harness should include direct-import download bytes plus subsequent upload staging, and should distinguish those logical writes from physical OS/SSD writes. PR #220 is not merged and is not part of current upstream master.


## Mainline revalidation — 2 January 2027 04:36 IST

- Current upstream master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3; latest stable v2.4.0 (2026-12-06).
- PR #223 (merged 2026-12-27) and #228 (merged 2026-12-30) changed upload transport/concurrency, source verification and progress reporting. PR #231 (merged 2027-01-01) added parallel resumable download block reads and per-job checkpoints. These changes improve scheduling/retry/throughput but do not establish a new user-configurable cache/temp root or prove reduced physical SSD writes.
- Upstream issue #206 remains OPEN. PR #217 remains CLOSED without merge. PR #220 remains OPEN and still adds a direct-link download stage before the normal upload pipeline; that extra staging path remains relevant to write-path diagnostics.
- The 64 KiB TDE1 streaming buffer and seekable ciphertext/part staging distinction remain the evidence-backed baseline. No OS-level write benchmark was run, and the reported ~100 GB/day physical SSD write figure remains unverified.
- Disposition remains **ALREADY_TRACKED** by #206 and the user's separate fork PR #2/#4. Do not create a duplicate cache setting or claim PR #223/#228/#231 resolves the storage/write-amplification question.
- Sources: https://github.com/jeetrex17/TDrive/pull/223 ; https://github.com/jeetrex17/TDrive/pull/228 ; https://github.com/jeetrex17/TDrive/pull/231 ; https://github.com/jeetrex17/TDrive/pull/220 ; https://github.com/jeetrex17/TDrive/issues/206 . Prepared by ChatGPT (OpenAI).
