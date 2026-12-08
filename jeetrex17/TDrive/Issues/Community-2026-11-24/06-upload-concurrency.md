# [Feature] Make the maximum number of parallel uploads configurable

## Summary

Parallel uploads already exist, but users should be able to choose a maximum concurrency instead of being limited to a single fixed behaviour.

## Expected behaviour
- Add a configurable maximum number of simultaneous uploads.
- Provide a safe default and a bounded range; reject invalid or excessive values.
- Apply changes predictably to queued work without corrupting in-flight transfers.
- Ensure the setting is respected by desktop and CLI paths where they share the upload engine.
- Keep concurrency control separate from any multi-account feature.

## Acceptance criteria
- The configured limit is never exceeded.
- Changing the limit while uploads are active has documented behaviour.
- Retry, cancellation, resume, and uncertain Telegram send outcomes remain safe.
- The setting is discoverable in the optional Advanced Settings area.

## Context
Requested in the November 24, 2026 community discussion as part of optional advanced configurations. The maintainer confirmed that parallel uploads already existed; the request here is for a user-configurable cap.

 
## Additional constraints

This is a setting for the existing parallel-upload implementation, not a request to add parallel transfer capability.

- The configured cap must apply to the shared upload scheduler, not just one UI component. Check desktop and CLI/daemon callers that share the engine.
- Define whether a changed limit applies immediately to new work while existing in-flight transfers finish, or whether the scheduler drains/rebalances first. Do not cancel an in-flight Telegram send merely to meet a newly lowered cap.
- Keep the cap bounded and use a safe default. A very high user-entered value must not create unbounded goroutines, file handles, buffers or Telegram request pressure.
- Coordinate the cap with FloodWait/rate-limit backoff and daily/monthly data budgets. These mechanisms may lower effective concurrency or pause the queue, but must not overwrite the user's configured preference.
- Do not present this as a solution to account-wide Telegram limits or as a justification for multi-account parallel upload.
