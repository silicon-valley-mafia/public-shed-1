# Investigation: Verify isolation and safety of multiple TDrive instances on Windows

## Summary

Determine whether multiple independent TDrive instances can safely run on one Windows machine under different Telegram accounts, or whether the application intentionally supports only one active process.

## Original report

The November 24 community backlog asked whether three separate Windows TDrive instances, using three different Telegram accounts, would collide through shared cache or per-user application paths. This was a question about process and profile isolation, not a request for account rotation or a single-app account switcher.

The maintainer had declined first-class multi-account parallel uploading, citing Telegram abuse concerns and the risk of users losing important files. The maintainer also stated that Telegram rate limits are account-wide; multiple processes using the same account do not create independent rate limits.

## Investigation

- Inspect the process lock and determine whether a second launch is blocked, attaches to the first process, or starts independently.
- Inspect configuration, Telegram session/authentication, cache, temporary upload staging, logs, updater state, and persistent profile paths.
- If concurrent instances are supported, verify strict per-profile/account isolation.
- If concurrent instances are unsupported, make the second launch fail clearly and document the single-instance model.
- Test shutdown, crash recovery, stale lock handling, logout, and one instance exiting while another is active.

## Acceptance criteria

1. Supported multiple-instance behaviour is documented accurately.
2. No concurrent process can silently share credentials or mix account-specific cache/state.
3. Any supported multi-instance mode has explicit isolation and regression tests.
4. The process lock recovers safely after abnormal termination.

## Non-goal

Do not implement account rotation or use multiple accounts to evade Telegram rate limits or enforcement.

## Provenance

Merged from the November 24, 2026 community issue backlog (originally `08-multiple-instances.md`).