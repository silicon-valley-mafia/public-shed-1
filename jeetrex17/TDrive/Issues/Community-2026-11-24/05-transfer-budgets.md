# [Feature] Add daily and monthly transfer-data budgets with automatic queue pausing

## Summary

Allow users with limited or metered internet plans to configure daily and/or monthly transfer-data budgets. When a budget is reached, TDrive should pause queued transfers and resume them when the next budget period begins.

## User scenario
A user queues a large photo backup but has a daily data allowance. Instead of manually estimating how much to upload and stopping the queue, TDrive should pause automatically at the configured limit and continue on the next day.

## Expected behaviour
- Configure daily and monthly transfer budgets, with clear units and reset periods.
- Track actual bytes transferred by TDrive; distinguish upload and download accounting if both are supported.
- Pause queued transfers when the relevant budget is exhausted.
- Resume automatically at the next configured reset boundary, while allowing the user to override or cancel the queue.
- Persist usage totals and queue state safely across restarts.
- Explain that this is TDrive transfer accounting, not a replacement for the operating system's or carrier's network-metering figures.

## Acceptance criteria
- A queue pauses when its configured budget is exhausted and does not start further transfers until the next reset or user override.
- Restarting TDrive does not reset the usage counter or unexpectedly resume a paused queue.
- The UI shows usage, remaining allowance, and the next reset time.
- Daily and monthly limits can be enabled independently.

## Context
Requested in the November 24, 2026 community discussion. The concrete use case was a large photo backup that should pause when the user's daily data limit is reached and continue the next day.

 
## Additional accounting and queue semantics

The motivating requirement is a queue-level network budget, not simply a warning or a per-file upload-size limit. The explicit scenario was a large batch of photos: once the daily allowance is reached, the queue pauses and continues the next day.

Before implementation, specify these behaviours rather than silently choosing them:
- Whether the budget counts uploads only, downloads only, or both; show separate counters if they can be configured independently.
- Whether retries and failed/partial transfers count the bytes actually transmitted.
- Which local timezone defines daily/monthly reset boundaries, and how a timezone change or daylight-saving transition is handled.
- Whether the user can temporarily override a paused queue, and how that override is made visible.
- Whether already-running transfers are allowed to finish or must be interrupted at the limit. Avoid corrupting partially uploaded files.
- Whether the limit is a strict cap or a pause-on-next-safe-boundary budget; state any unavoidable in-flight overrun.

A budget must remain active across application restarts and must not be reset by editing the system clock or simply changing the active drive. The UI should distinguish TDrive's measured traffic from carrier/OS metering, which may include protocol overhead and unrelated apps.
