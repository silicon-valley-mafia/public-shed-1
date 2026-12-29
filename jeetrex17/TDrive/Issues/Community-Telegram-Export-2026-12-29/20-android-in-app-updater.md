# Feature: Add an in-app Android updater using official GitHub Releases

## Summary

Provide an update-checking and installation flow inside the Android app, without requiring users to find and install every new APK manually.

## Original request

The November 24 backlog recorded a request for TDrive Android to check official GitHub releases, download the appropriate APK, and invoke Android's package installer. Community members also discussed F-Droid, but the in-app GitHub updater was the specific requested path.

## Expected behaviour

- Provide a visible **Check for updates** action and optionally an automatic-check preference.
- Query the official TDrive release source.
- Select the correct Android artifact for the installed app/device.
- Show current version, available version, release notes, download progress, and errors.
- Verify the APK using the expected official signing identity before installation.
- Invoke Android's supported package installer and explain any user-consent/unknown-source permission required.
- Handle cancellation, interrupted downloads, invalid artifacts, unsupported devices, and downgrade prevention.
- Keep Android update selection separate from the desktop updater.

## Constraints

- Do not attempt silent installation or bypass Android's package-install security model.
- F-Droid is optional and must not be a prerequisite for the GitHub-based updater.
- Assess F-Droid as a separate distribution channel with its own metadata, build, and policy requirements.
- The “Android 17” mention in the conversation was an unconfirmed guess; do not treat it as a verified baseline.

## Acceptance criteria

1. Users can check for Android updates from inside TDrive.
2. The correct official APK is selected for the device.
3. Signing identity is verified before invoking installation.
4. The update uses Android's supported consent-based package installer.
5. Interrupted or invalid updates fail safely and explain how to recover.

## Provenance

Merged from the November 24, 2026 community backlog (originally `02-android-updater.md`).