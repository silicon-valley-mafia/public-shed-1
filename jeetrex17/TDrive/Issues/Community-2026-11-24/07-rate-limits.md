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
