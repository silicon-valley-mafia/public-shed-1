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

 
## Platform-specific findings and release-channel requirements

A current-source recheck found that Android's documented update path is still manual: users download a newer APK from GitHub and install it over the existing release. The README says official release updates use the same signing certificate. This is the gap this issue addresses; the desktop updater must not be mistaken for Android support.

- Add an in-app update discovery path for Android; it should not require users to find an APK manually.
- Verify that an offered APK is signed by the expected official signing identity before invoking installation. Preserve Android's package-signature continuity so an update can be installed over the existing app.
- Use Android's supported package installer and its user-consent/unknown-app-source permissions. Do not attempt a silent install or advise disabling platform protections.
- Keep release selection and installation platform-specific; do not reuse desktop payload selection.
- The user asked whether F-Droid and an in-app updater could coexist. Treat F-Droid as a separate distribution-channel evaluation, including its terms/metadata/build requirements; it is optional and must not be a prerequisite for the GitHub-based in-app updater.
- The discussion's “Android 17?” was an unconfirmed guess about a pictured device/build. Do not use Android 17 as a confirmed minimum or test baseline.

Reference: https://github.com/jeetrex17/TDrive (current README documents manual APK updates).
