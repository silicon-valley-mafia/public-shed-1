# Reliability: Verify account-wide Telegram rate-limit handling for bulk small-file uploads

## Summary

Review TDrive's bulk-upload behaviour when a user uploads a very large number of small files. The November discussion described roughly 10,000 files totalling about 1.8 GB and raised concern that repeated rate-limit responses might make the account appear automated or lead to restrictions.

The exact threshold and account-ban risk claims in the discussion were not verified. Do not encode a magic “9,999 is safe” rule.

## Investigation

- Reproduce or simulate repeated Telegram rate-limit responses during high-file-count uploads.
- Verify server-provided wait durations are honoured and retries do not create a request storm.
- Review whether concurrency is reduced or queued work is paused appropriately after rate limiting.
- Preserve upload manifests, stable send identifiers, and uncertain-send handling.
- Make rate-limited/paused queue state visible and recoverable.
- Verify whether Telegram Premium changes applicable limits; document evidence rather than assuming it removes limits.
- Distinguish file count from total byte size.
- Verify whether running multiple instances of the same account shares account-wide rate limits.

## Acceptance criteria

1. Repeated rate-limit responses cannot cause tight retry loops.
2. Waiting/retry state survives restarts where required.
3. Large small-file batches are tested without arbitrary item-count assumptions.
4. User-facing warnings do not promise that a batch size is ban-proof.
5. Account-wide limits are respected regardless of process count.

## Provenance

Merged from the November 24, 2026 community backlog (originally `07-rate-limits.md`). The related selection-size item is tracked upstream as [#202](https://github.com/jeetrex17/TDrive/issues/202).