# [Feature] Add an opt-in portable mode for desktop installations

## Summary

Add a genuinely portable desktop mode in which TDrive can keep its application data in a folder beside the executable, so the complete portable folder can be moved to another directory or another PC.

The reported current behaviour stores TDrive data under the user's Local and Roaming application-data locations, which means moving only the executable folder does not move the complete installation state.

## Expected behaviour
- Offer an explicit portable-mode marker or launch option; preserve the existing installed-mode defaults.
- Define which data is portable: configuration, profile metadata, logs, cache, and other application-owned files.
- Keep persistent secrets, Telegram session material, encryption keys, and recovery-critical data protected with appropriate filesystem permissions and encryption.
- Resolve paths relative to the portable directory without silently falling back to Local/Roaming when the portable directory is unavailable or unwritable.
- Detect removable-drive and cross-PC scenarios and report missing permissions or storage clearly.
- Document backup, migration, and safe-ejection behaviour.

## Acceptance criteria
- A user can copy the portable folder to another writable location and launch TDrive with its portable profile.
- A portable install does not unexpectedly write application state into the original user's Local/Roaming profile.
- Installed-mode users are unaffected.
- Sensitive data is not made less secure merely to achieve portability.

## Context
Requested in the November 24, 2026 community discussion as a “plug and play” folder that can be moved between PCs. The follow-up question about integrating TeraBox was not resolved and is not assumed to be part of this feature.
