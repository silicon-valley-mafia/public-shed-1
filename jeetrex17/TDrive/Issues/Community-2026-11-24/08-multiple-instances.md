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
