# Feature request: Temporarily play at 2× speed while pressing and holding

## Summary

Add a press-and-hold gesture to temporarily increase playback speed to 2×, returning to the previous speed when the user releases the control.

## Community report

On November 21, 2026, Saiful Islam Saim requested “press and hold in the player for 2x speed.”

Source: Telegram export, lines 249–252 (November 21, 21:47).

## Expected behaviour

- Pressing and holding the designated player area/control temporarily switches playback to 2×.
- Releasing the control restores the speed that was active before the gesture.
- The gesture must not overwrite the user's remembered playback-speed preference.
- Provide an accessible, discoverable equivalent for devices or input methods that do not support press-and-hold.
- Avoid conflicts with seeking, scrubbing, pause/play, touch selection, or operating-system accessibility gestures.

## Acceptance criteria

1. Temporary 2× playback starts only while the gesture is held.
2. Playback returns to the previous rate on release, cancellation, focus loss, or interruption.
3. The persistent playback-speed preference remains unchanged.
4. The gesture works reliably on supported touch and pointer devices.

## Related request

Remembering a user's normal playback speed is tracked separately in [05-player-remember-playback-speed.md](05-player-remember-playback-speed.md).

## Filing status

**Archive draft — no matching upstream issue identified in the checks performed on December 29, 2026.**