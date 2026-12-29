# Feature request: Cache media from Other Sources for offline viewing

## Summary

Allow selected media accessed through TDrive's Other Sources area to be cached locally so users can play it when they are offline.

## Community report

On November 21, 2026, Saiful Islam Saim requested: “Cache other sources media for offline viewing.”

Source: Telegram export, lines 249–252 (November 21, 21:47).

## Expected behaviour

- Let users explicitly cache eligible media from Other Sources for offline use.
- Show cache/download progress, local availability, and storage usage.
- Let users remove cached items without deleting the original Telegram media.
- Make offline availability clear in the UI.
- Preserve source attribution and the original media reference.
- Define how cache expiration, source deletion, revoked access, and membership loss are represented.
- Reuse the cache-location and cache-limit controls already proposed in [upstream issue #206](https://github.com/jeetrex17/TDrive/issues/206), rather than creating a second cache subsystem.

## Access and privacy requirements

- Caching must respect the user's access to the source and applicable platform restrictions.
- Do not imply that caching grants permanent access to media after source access is revoked.
- Keep cached copies inside the configured cache policy and provide an explicit cleanup mechanism.

## Acceptance criteria

1. A user can mark an eligible source item for offline availability.
2. The UI accurately distinguishes remote-only and locally cached items.
3. Cached files remain playable without a network connection.
4. Cache cleanup does not delete the source item.
5. Storage usage is visible and respects configured limits.

## Related work

This is distinct from [#213 — Create shortcuts to restricted media in MyDrive](https://github.com/jeetrex17/TDrive/issues/213). A shortcut is a reference to remote media; this request is for an actual local cached copy for offline viewing.

## Filing status

**Archive draft — no matching upstream issue identified in the checks performed on December 29, 2026.**