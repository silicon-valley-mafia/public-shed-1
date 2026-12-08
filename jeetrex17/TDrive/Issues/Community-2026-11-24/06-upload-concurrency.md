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
