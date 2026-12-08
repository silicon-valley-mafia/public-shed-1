# [Performance] Encrypt and upload large files with bounded-memory staging to reduce SSD writes

## Summary

Investigate and reduce the local disk write amplification caused by encrypting and uploading very large files.

In the November 24, 2026 discussion, the user asked whether encryption could happen “in RAM” because encrypting and pushing a 100 GB file appeared to cause approximately 100 GB of SSD writes. The user’s goal is to avoid writing a full-size intermediate encrypted copy to the system SSD merely to upload it.

Treat the reported 100 GB of writes as the user's observed concern, not as a measured invariant. First instrument the current pipeline to establish which stages write how many bytes and where.

## Expected investigation and design

- Trace the full path from source-file read through encryption, multipart/chunk staging, Telegram upload, retries and cleanup.
- Measure physical/logical bytes written by each stage and identify any full-size intermediate copy.
- Prefer a streaming encryption-to-upload pipeline when the Telegram transport and current upload contract permit it.
- Use bounded buffers and bounded concurrency. Never read an entire 100 GB file into RAM.
- If Telegram upload, retry or resume semantics require seekable staged ciphertext, evaluate a configurable cache location or memory-backed filesystem as a bounded option; do not silently consume unbounded system memory.
- Distinguish disposable ciphertext staging from durable manifests, journals, recovery state and source files. Never move recovery-critical state into volatile memory.
- Preserve the existing TDE1 encrypted-file format and its chunk authentication, nonce/counter rules, size validation and backward compatibility unless a separately reviewed format migration is proposed.
- Preserve stable send identifiers, manifest commit semantics, cancellation, retry, resumability and uncertain Telegram-send handling.
- Clear sensitive buffers on release where practical, while documenting that zeroing is best-effort and that the OS may page memory to disk.
- Integrate with the cache-storage work in #206 / PR #2 rather than creating a second cache-path setting.

## Acceptance criteria

- A benchmark/diagnostic report shows bytes read, encrypted, staged, uploaded and written to each local storage location for representative large files.
- The chosen path avoids an unnecessary full-size intermediate disk write where technically possible, or documents why staging is required.
- Peak memory usage remains bounded independently of total file size.
- Large-file upload, retry, cancellation, restart recovery and encryption/decryption compatibility tests pass.
- A mounted RAM disk or custom cache path can be used where staging remains required; system-cache fallback must be explicit and observable.
- No claim is made that process RAM guarantees zero physical SSD writes, because OS paging and platform behaviour are outside the application's complete control.

## Related work

- #206 — configurable cache and temporary storage.
- [PR #2](https://github.com/silicon-valley-mafia/TDrive/pull/2) — configurable desktop cache location.
- [Encryption architecture](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/encryption.md) — TDE1 format and chunked authenticated reads.
- [Transfers and mounted writes](https://github.com/jeetrex17/TDrive/blob/master/docs/architecture/transfers-and-mounts.md) — upload/retry lifecycle contracts.

## Context

The maintainer answered that in-memory encryption was possible. This draft turns that response into a bounded, measurable engineering requirement without assuming that buffering a complete 100 GB file in RAM is a viable implementation.

 
## Additional measurement and format constraints

The user described the workload as encrypting a roughly **100 GB** file and then uploading it, with a concern that this resulted in about **100 GB of SSD writes**. The transcript does not include a measured trace, so the first task is to instrument the pipeline and validate whether that exact write volume is attributable to TDrive.

The current encryption architecture uses TDE1 chunked authenticated encryption and a random-access reader. A replacement upload path must not weaken chunk authentication, final-chunk verification, exact stored-size validation or format compatibility. Preserve the established encryption format unless a separate migration is designed and approved.

The current agent guide also treats local journals, staged sources and recovery state as potentially durable user data. Do not put those into volatile RAM or delete them as “cache”. A source-file snapshot, manifest or resume token may be needed to preserve consistency when the source changes during upload.

Test under constrained-memory conditions and on Windows, since that was the user's concrete SSD-write concern. Report peak resident memory and per-path disk writes. OS paging can still write memory pages to disk; the requirement is to avoid unnecessary application-managed full-file staging, not to claim absolute zero SSD writes.
