# Feature: Add a genuinely portable desktop mode

## Summary

Add an opt-in portable desktop mode where all TDrive-owned application state can be stored in a folder beside the executable, allowing the complete folder to be moved to another location or PC.

## Original request

The November 24 backlog described a “plug and play” version. The repeated discussion clarified that storing only cache beside the executable is insufficient: the user asked for all application-owned files to remain inside the portable folder rather than being split between the user's Local and Roaming profile directories.

## Expected behaviour

- Offer an explicit portable-mode marker or launch option; preserve installed-mode defaults.
- Inventory configuration, profile metadata, logs, cache, upload/download staging, updater payloads, Telegram session material, encryption configuration, and all other app-owned files.
- Resolve portable paths relative to the portable directory.
- Do not silently fall back to Local/Roaming or OS-bound credential storage when portable mode is selected.
- Protect Telegram sessions, encryption keys, and other secrets using an appropriate protected/encrypted portable store.
- Detect unwritable directories and removable-drive scenarios and explain the limitation.
- Document backup, migration, and safe-ejection behaviour.

## Acceptance criteria

1. Copying the portable folder to another writable location or PC preserves the portable profile and allows launch.
2. Portable mode does not unexpectedly write essential state into the original user's Local/Roaming profile.
3. Installed-mode users are unaffected.
4. Sensitive data remains appropriately protected.
5. The application clearly reports when the portable directory cannot be used.

## Scope note

A question about TeraBox integration appeared in the same discussion, but no confirmation connected it to portable mode. TeraBox is not included in this request.

## Provenance

Merged from the November 24, 2026 community backlog (originally `03-portable-mode.md`).