# [Feature] Add an in-app Android updater using GitHub Releases

## Summary

Provide an update-checking and installation flow inside the Android app, without requiring users to rely exclusively on Google Play or F-Droid.

The community discussion specifically requested an inbuilt updater that checks GitHub releases, downloads the appropriate release artifact, and hands it to Android's package installer.

## Expected behaviour
- Provide a visible **Check for updates** action and optionally a user-configurable automatic check.
- Query the official TDrive release source and select the correct Android artifact for the installed app/device.
- Show the current version, available version, release notes, download progress, and errors.
- Verify the downloaded artifact using a trusted signature/checksum scheme before offering installation.
- Use Android's supported package-install flow and clearly explain any OS permission the user must grant.
- Handle cancellation, interrupted downloads, invalid artifacts, unsupported devices, and downgrade prevention.

## Constraints
- Do not silently bypass Android's package-install security model.
- Do not make F-Droid a prerequisite; the requested path is an in-app updater backed by official GitHub releases.
- Keep the Android update path separate from the existing desktop updater.

## Context
Raised in the November 24, 2026 community discussion. The maintainer initially said Android updates were not possible without Play Store; the discussion pointed to other open-source apps that use GitHub release checks and the Android installer.
