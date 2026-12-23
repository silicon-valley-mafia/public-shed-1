# Source 07 — Telegram account-wide rate-limit handling

**Disposition: DRAFT_ISSUE (provisional; narrow implementation scope required).**  
**Confidence: Medium-high for the observed code gap; medium for cross-instance coverage.**  
**Upstream snapshot:** `jeetrex17/TDrive:master` at `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24` (2026-12-06 commit; rechecked 2026-12-23).

## Summary

The community proposal concerns high-file-count batches (example: approximately 10,000 small files / 1.8 GB), repeated Telegram FLOOD_WAIT responses, and the requirement to treat Telegram's limit as account-wide. Do not turn the discussion's unverified bot-flag/ban-risk claims into product facts. Do not add account rotation, multi-account uploads, or a purportedly safe 9,999-item threshold.

## What mainline already implements

1. `backend/tgclient/write_coordinator.go` defines a shared cooldown for one `Gotd` client. It records the latest/longest server-directed FLOOD_WAIT deadline and makes subsequent message writes and upload-part writes wait for it. Message writes are serialized; multipart upload parts remain concurrent.
2. `backend/tgclient/gotd.go` constructs one coordinator in each `NewGotd` instance. It routes message sends, upload parts, final media publication and message deletion through the coordinator. The coordinator is therefore shared across those write classes for that Gotd instance, not proven to be a durable/global account registry.
3. `backend/tgclient/floodwait_retry.go` honours server-requested durations with bounded write retry defaults (2 retries, per-wait max 30 seconds, total wait max 60 seconds); active upload policies wait through repeated server waits until cancellation. Transient transport retries have independent budgets/backoff.
4. `backend/tgclient/write_coordinator_test.go` covers longest-wait propagation across concurrent upload-part and message classes, message serialization/rechecking after queueing, and cancellation.
5. Read-side paths are separate: `backend/sync/sync.go` uses its own bounded FLOOD_WAIT retry loop (up to 5 waits) and independent transient-transport policy. More importantly, it executes `wait = min(wait, maxFloodWaitSleep)` where `maxFloodWaitSleep` is 60 seconds, then retries. This truncates a server-requested wait longer than 60 seconds and can retry before Telegram's requested deadline. Backfill, media/range reads and other services also have their own retry boundaries. The inspected paths do not demonstrate that a read-side FLOOD_WAIT updates the write coordinator's shared cooldown.
6. The current coordinator is attached to a `Gotd` instance. `backend/core/engine.go` constructs a `tgclient.NewGotd` for an engine. No test found in the inspected coordinator suite proving shared state between two Gotd instances, process restarts, or distinct TDrive instances authenticated as the same Telegram account.
7. `backend/services/file/import.go` contains a local `maxImportItems = 10_000` import-plan cap (files and folders). This is an application selection/processing limit, not evidence of Telegram's remote request-rate threshold and not a safe-batch guarantee.

## Existing overlap / exclusions

- Issue #73, concurrent large-file upload failures, is CLOSED; PR #75 is the reliability/concurrency follow-up. It is not evidence that account-wide cooldown coordination across every RPC class and client instance is complete.
- PR #156, “Recover drives after Telegram connection failures”, is merged and concerns history-read recovery with bounded backoff and independent rate-limit budgets. It does not prove read-side waits feed a shared account cooldown.
- PR #219 is open and includes read retries for macOS mount scenarios; it is not a general account-wide rate-limit coordinator.
- The 10,000-item import cap is separate from Telegram FLOOD_WAIT. Do not duplicate the cap or claim that a lower batch size guarantees safety.
- Multi-account rotation and multiple-account upload as a way to evade Telegram limits are explicitly out of scope and were declined in the community discussion. Source 08 separately audits Windows multi-instance isolation; do not pre-empt its findings here.
- The community asked whether Telegram Premium changes relevant limits, but the discussion contains no answer. Do not claim Premium removes limits.

## Candidate issue body — not published upstream

### Title
Coordinate Telegram FLOOD_WAIT backpressure across account operations

### Problem

TDrive already honours server-provided FLOOD_WAIT durations in several transfer paths, and its write coordinator shares the longest observed cooldown across message writes and upload-part writes for a single `Gotd` client. However, the current implementation has separate retry boundaries for read-side operations (including history sync, backfill and media/range reads). The sync retry path caps each observed server wait at 60 seconds and then retries, which can retry early when Telegram requested a longer pause. The shared write cooldown is owned by one `Gotd` instance. The inspected code and tests do not establish one account-scoped cooldown shared across all relevant RPC classes or multiple client instances using the same Telegram account.

Because Telegram's applicable limits are account-wide, treating independently observed waits as isolated per operation/client can allow other TDrive work for that account to continue during a server-directed cooldown. The high-count/small-file case also demonstrates why item count and total bytes must be measured separately.

### Expected behaviour

- Honour every server-provided FLOOD_WAIT duration in full; do not truncate a wait to a local maximum and retry before the server's deadline. If a local policy cannot wait that long, surface the error/paused state without retrying early.
- Maintain one account-scoped rate-limit/backpressure state for the authenticated Telegram identity within the supported TDrive runtime.
- Propagate every server-provided FLOOD_WAIT observation from read and write RPC paths to that shared state; subsequent eligible requests must respect the longest active server-directed deadline.
- Preserve operation-specific retry budgets and idempotency boundaries. A shared cooldown must not cause unsafe retries of writes with uncertain outcomes.
- Keep multipart upload-part concurrency where the protocol and existing implementation require it; a cooldown gates starts after a wait, it must not serialize all parts by default.
- Keep waits cancellable and preserve the full server-requested duration; never shorten a server wait to a local arbitrary cap and then retry early.
- Expose a clear rate-limited/paused state and next retry estimate to users for large batches; do not promise a batch size is ban-proof.
- Distinguish the local 10,000 file/folder import cap from Telegram's remote rate limit.
- Define the supported coordination boundary for multiple `Gotd` instances and multiple processes. If the app intentionally guarantees one engine per local data root, document that boundary; do not claim cross-device coordination.
- Do not implement account rotation, multi-account uploads or any workaround intended to evade Telegram's account-wide controls.
- Investigate Telegram Premium's effect only from reliable current evidence; otherwise state that it remains unknown.

### Tests

- Inject FLOOD_WAIT durations below, at and above 60 seconds into sync and other read paths; assert no request is retried before the exact server-requested deadline.
- Inject FLOOD_WAIT from read, write, upload-part, publication, deletion, sync and media/range paths; verify all relevant operations share the same account cooldown.
- Verify longest concurrent server wait wins and later observations extend, never shorten, the deadline.
- Verify cancellation interrupts waits without losing the stored deadline.
- Verify stable send IDs, uncertain publication outcomes, upload-part buffers and resume checkpoints remain intact.
- Verify two clients for the same test account share state where supported; two different accounts remain isolated.
- Verify restart/process coordination only if the product explicitly supports it; otherwise document the boundary and test the single-engine guarantee.
- Test many small files and large-byte files as separate workload dimensions without a magic safe-count assertion.

## Remaining checks before publication

- Inspect the complete PR #75 diff/review and all comments for any shared-coordinator coverage not visible in the current file search.
- Inspect every Telegram RPC path and constructor to enumerate which operations are currently routed through the coordinator and which use separate policies.
- Complete source 08's process-lock/multi-instance audit before making claims about multiple local instances.
- Verify whether Telegram Premium changes these limits from authoritative Telegram documentation; if unavailable, retain “unknown”.
- Recheck issue/PR search immediately before any eventual upstream publication.

**Additional verified defect:** `backend/sync/sync.go` caps each server wait with `min(wait, 60s)` before retrying. This is not merely a coordination gap; it can retry earlier than the server-requested deadline. The proposed issue explicitly requires full-duration waits.

**No upstream issue, comment, PR, branch, commit or code was created or modified. This file is a review draft only.**  
**Prepared by ChatGPT (OpenAI).**
