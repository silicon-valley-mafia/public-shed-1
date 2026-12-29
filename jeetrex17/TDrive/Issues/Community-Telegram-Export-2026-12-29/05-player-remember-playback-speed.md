# Feature request: Remember the user's playback speed

## Summary

Remember the playback speed selected by the user so that the player can use that preference for subsequent media playback.

## Community report

On November 21, 2026, Saiful Islam Saim requested “Remember playback speed.”

Source: Telegram export, lines 249–252 (November 21, 21:47).

## Expected behaviour

- Remember the user's selected playback speed across media items.
- Define whether the preference is global, per media type, or per source.
- Provide an obvious way to return to normal speed.
- Persist the preference across application restarts.
- Avoid changing a media item's actual contents or metadata.

## Acceptance criteria

1. Selecting a speed updates the active player immediately.
2. The next playback session restores the configured preference.
3. The normal-speed option remains easy to find.
4. The behaviour is consistent across supported desktop and Android players, or documented where platform players differ.

## Filing status

**Archive draft — no matching upstream issue identified in the checks performed on December 29, 2026.**