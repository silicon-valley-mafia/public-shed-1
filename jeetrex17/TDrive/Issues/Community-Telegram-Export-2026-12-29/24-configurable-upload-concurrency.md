# Feature: Make the maximum number of parallel uploads configurable

## Summary

Parallel uploads already exist. Let users configure the maximum number of simultaneous uploads instead of being limited to one fixed behaviour.

## Expected behaviour

- Add a configurable maximum number of simultaneous uploads.
- Provide a safe default and bounded range; reject invalid or excessive values.
- Apply changes predictably to queued work without corrupting in-flight transfers.
- Apply the setting at the shared upload scheduler, including desktop and CLI paths that use the same engine.
- Expose the control in the optional Advanced Settings area.

## Acceptance criteria

1. The configured cap is never exceeded.
2. Changing the limit while uploads are active has documented behaviour.
3. Lowering the cap does not cancel an in-flight Telegram send merely to satisfy the new value.
4. Retry, cancellation, resume, and uncertain-send handling remain safe.
5. Excessive values cannot create unbounded goroutines, handles, buffers, or Telegram request pressure.
6. FloodWait/rate-limit backoff and transfer budgets can lower effective concurrency or pause work without overwriting the user's configured preference.

## Scope boundary

This is a user-configurable cap for the existing parallel-upload scheduler, not a request to add parallel transfer capability. It is also not a multi-account or rate-limit-evasion feature.

## Provenance

Merged from the November 24, 2026 community backlog (originally `06-upload-concurrency.md`).