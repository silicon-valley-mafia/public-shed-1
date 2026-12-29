# Feature: Add daily and monthly transfer budgets with automatic queue pausing

## Summary

Allow users with limited or metered internet plans to configure daily and/or monthly TDrive transfer budgets. When a budget is reached, queued transfers should pause and resume when the next budget period begins.

## User scenario

A user queues a large photo backup but has a daily data allowance. Rather than estimate the upload size and manually stop the queue, TDrive should pause automatically when the configured budget is exhausted and continue on the next day.

## Expected behaviour

- Configure daily and monthly transfer budgets with clear units and reset periods.
- Track actual bytes transferred by TDrive; define whether uploads and downloads are counted together or separately.
- Pause queued work when the applicable budget is exhausted.
- Resume automatically at the next reset boundary, while allowing an explicit override or cancellation.
- Persist usage totals and paused queue state safely across application restarts.
- Display usage, remaining allowance, and next reset time.
- Explain that TDrive's accounting is not the same as carrier/OS network metering.

## Decisions required

- Whether budgets count uploads, downloads, or both.
- How retries and failed/partial transfers count bytes actually transmitted.
- Which timezone defines daily/monthly boundaries and how timezone changes are handled.
- Whether already-running transfers finish or stop at the next safe boundary; avoid corrupting partial uploads.
- Whether the limit is strict or permits an in-flight overrun that is clearly documented.
- How temporary overrides are presented and logged.

## Acceptance criteria

1. Queued transfers pause when the configured budget is exhausted.
2. Restarting TDrive does not reset usage or unexpectedly resume paused queues.
3. Usage, remaining allowance, and reset time are visible.
4. Daily and monthly limits can be enabled independently.
5. Editing the system clock or switching drives does not reset the accounting period.

## Provenance

Merged from the November 24, 2026 community backlog (originally `05-transfer-budgets.md`).