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
