# [Reliability] Verify and improve account-wide rate-limit handling for large small-file batches

## Summary

Review TDrive's bulk-upload behaviour when a user uploads a very large number of small files. The community discussion described a batch of roughly 10,000 files totalling about 1.8 GB and raised concern that repeated Telegram rate-limit responses could make the account appear automated or lead to restrictions.

The exact threshold and ban-risk claims in the discussion are unverified. Do not encode a magic “9,999 is safe” rule.

## Investigation and expected behaviour
- Reproduce or simulate repeated Telegram rate-limit responses during high-file-count uploads.
- Verify that server-provided wait durations are honoured and that retries do not create a request storm.
- Review whether concurrency is reduced or queued work is paused appropriately after rate limiting.
- Preserve upload manifests, stable send identifiers, and uncertain-send handling.
- Make the queue's rate-limited/paused state visible and recoverable.
- Determine whether Telegram Premium changes the applicable limits; document the evidence rather than assuming it removes limits.
- Distinguish file count from total byte size; a small aggregate size does not necessarily mean a low request rate.

## Acceptance criteria
- Repeated rate-limit responses cannot cause tight retry loops.
- Waiting and retry state survive application restarts where required.
- Large small-file batches are tested without relying on an arbitrary item-count threshold.
- Any user-facing warning is factual and does not promise that a particular batch size is ban-proof.

## Context
November 24, 2026 community discussion: the user reported a 10,000-file selection (about 1.8 GB) and was told frequent rate-limit hits could flag an account as a bot. That explanation needs verification.

 
## Second-pass details that must remain explicit

The discussion described a file-selection warning saying selections should stay under **10,000 items**, with generated/cache folders removed or the work split into smaller batches. The user then clarified that the batch consisted of many small/KB-sized files, not just photos or videos, and was approximately **1.8 GB total for 10,000 files**.

The maintainer's explanation was that frequent rate-limit hits could make Telegram flag activity as bot-like. The maintainer separately confirmed that Telegram rate limits are **account-wide**, which is why running several instances of the same account is not a way to obtain independent limits. The user asked whether Telegram Premium is also rate-limited; the transcript does not contain an answer.

Requirements:
- Distinguish the 10,000-item selection warning/cap from Telegram's remote rate limit. Do not present 9,999 as a verified “safe” threshold.
- Test many-small-file batches as well as large-file/large-byte batches; file count/request frequency and aggregate bytes are different dimensions.
- Treat the account-wide nature of limits as an explicit constraint across all TDrive instances and upload workers for that Telegram account.
- Investigate Telegram Premium's actual effect separately and document evidence. Do not claim Premium removes all relevant limits.
- Honour server-provided wait durations, avoid tight retry loops, and expose a recoverable rate-limited state.
- Do not add account rotation or multi-account upload as a rate-limit workaround; the maintainer declined that direction.

The user also asked whether three separate Windows instances using three separate accounts would conflict in cache storage. That is tracked as the isolation investigation in [08-multiple-instances.md](08-multiple-instances.md), not as a proposal to evade account-wide limits.
