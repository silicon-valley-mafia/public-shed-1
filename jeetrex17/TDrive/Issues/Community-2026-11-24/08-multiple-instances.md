# [Investigation] Clarify and safely handle multiple concurrent TDrive instances on Windows

## Summary

Determine whether users can run multiple independent TDrive instances on Windows, each logged into a different Telegram account, and document the result.

The November 24, 2026 discussion asked whether three separate instances would conflict through shared cache/configuration paths. The maintainer explicitly said they did not plan to add first-class multi-account support because of Telegram abuse concerns and the risk of users losing important files. This issue does not reopen that rejected product decision.

## Investigation
- Inspect the existing process lock, configuration, Telegram session, cache, temporary-file, and updater paths.
- Determine whether a second GUI process is blocked, shares state, or can accidentally access the first instance's account data.
- If concurrent instances are unsupported, fail clearly and document the limitation.
- If they are supported, require isolated profile/session/cache roots and verify that account/channel scoping is preserved.
- Test simultaneous launches and shutdown/restart behaviour on Windows.

## Acceptance criteria
- The supported behaviour is documented.
- A second process cannot silently corrupt or mix account state.
- Any supported multi-instance mode has explicit isolation and regression tests.

## Non-goal
Do not implement account rotation or use multiple accounts to evade Telegram rate limits.

 
## Exact scenario and implementation boundary

The user's question was whether they could run **three separate Windows TDrive instances using three different Telegram accounts**, and whether they would collide through shared cache storage or other per-user directories. This was a question about process isolation, not a confirmed bug report and not a request to add account switching inside one app.

The maintainer had already declined built-in multi-account parallel uploading, citing reluctance to overuse Telegram and the risk of users losing important files. Do not reopen that product proposal here.

The maintainer also explicitly stated Telegram rate limits are account-wide. Separate processes logged into the same Telegram account do not create independent account limits.

The current architecture guide describes the GUI and CLI daemon as alternative owners guarded by a process lock, not as independent concurrent engines. Inspect the actual lock scope and profile/session/cache path resolution before stating whether multiple GUI instances with separate accounts are supported.

Required verification:
- Attempt concurrent launches on Windows and record whether the second instance is blocked, attaches to the existing instance, or starts independently.
- Verify Telegram session/auth state, cache, temporary upload staging, updater state, logs and persistent configuration are isolated by profile/account if multiple instances are intentionally supported.
- Check crash recovery, stale process locks, logout, drive switching and one instance shutting down while another remains active.
- If unsupported, make the second launch fail clearly and document the supported single-instance behaviour. Never silently share credentials or mix cache entries across accounts.
