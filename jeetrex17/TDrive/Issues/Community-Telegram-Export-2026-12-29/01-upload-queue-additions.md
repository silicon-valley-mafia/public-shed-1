# Feature request: Add files to an upload queue while uploads are already running

## Summary

Allow users to add another file selection or upload batch while existing uploads are in progress, without waiting for the current batch to finish.

## Community report

On November 21, 2026, Blu asked for the ability to add new uploads while other uploads were already in progress. The maintainer acknowledged the suggestion and said it would be added.

Source: Telegram export, lines 231–237 (November 21, 10:23–10:24).

## Expected behaviour

- Users can select and enqueue additional files while one or more uploads are active.
- Adding a new batch does not cancel, restart, reorder, or corrupt already-running transfers.
- The new batch retains its selected destination and upload options.
- Queue state and progress remain visible and recoverable after navigation or application restart.
- The UI clearly distinguishes queued, active, paused, failed, and completed items.
- Duplicate-file handling continues to follow the existing upload decision flow.

## Relationship to existing work

This is distinct from [#190 — Upload queues should not require manual drive switching](https://github.com/jeetrex17/TDrive/issues/190). Issue #190 concerns automatically advancing queues associated with different shared drives; this request concerns adding more work to a queue while uploads are already running.

## Acceptance criteria

1. A user can add a second batch while the first batch is actively uploading.
2. The first batch continues without interruption.
3. The second batch appears in the queue and starts according to the scheduler's concurrency policy.
4. No upload is duplicated or silently dropped.
5. Queue behaviour is consistent across the desktop UI and any shared upload engine used by the CLI.

## Filing status

**Archive draft — no matching upstream issue identified in the checks performed on December 29, 2026.**