# Source 02 - Android in-app updater

**Disposition: DRAFT_ISSUE**

## Source request

Add an Android-native update discovery and installation path backed by official GitHub Releases. The desired flow is an in-app update check, selection of the correct APK, integrity/authenticity verification, download progress/cancellation, and handoff to Android's supported package installer with explicit user consent.

Source: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/02-android-updater.md (blob 5568b160522ced01702bbe5297584d2055b6ef34).

## Current upstream evidence

- Repository: jeetrex17/TDrive; dynamically resolved default branch: `master`.
- Current code-search snapshot used for source matches: commit `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.
- Latest stable release independently surfaced: `v2.4.0`, published 2026-12-06. Current README still describes Android updates as manual APK download/install over the existing signed build.
- `internal/app/updates.go`: `UpdateService.initUpdater` explicitly returns without constructing the updater when `application.System.IsMobile()` is true. Its comment says mobile stores own the mobile update path. All exposed update operations then return a disabled state on mobile.
- `docs/architecture/desktop-updates.md`: explicitly scopes the described checksum-manifest updater to desktop and states that mobile stores own the mobile update path. Its platform payload table covers macOS, Windows and Linux, not Android.
- `.github/workflows/release.yml`: Android APK build/signing and certificate verification exist. The release workflow also generates and signs a checksum manifest used by the updater. These are release-pipeline trust artifacts, not evidence of an Android in-app update client.
- `internal/app/run.go` configures Android Wails runtime options but does not wire a mobile updater there.
- Code search for Android PackageInstaller / APK install handling did not surface an Android installation implementation. This is a search result, not proof that no implementation exists anywhere; the explicit mobile disablement and current README are the stronger evidence.

## Existing issue / PR overlap

- Repository issue search for Android updater terms returned no matching Android-updater issue. The search result set included unrelated #216 and existing #140; neither covers this request.
- The current desktop updater is not a duplicate implementation: it is explicitly disabled on mobile.
- No matching PR was found in the recent PR listing used for this pass. PR-history coverage is not exhaustive across all historical closed PRs; recheck before publication.

## Release inclusion

- v2.4.0 README documents manual Android APK installation, not in-app discovery/download/install.
- Android release signing and checksum-manifest signing are present in the release workflow. They provide useful prerequisites for a trusted client but do not fulfil the requested user flow.

## Draft issue

### Title
Add an in-app Android updater using signed GitHub releases

### Body
Android users currently need to find and download a newer APK from GitHub Releases manually, then invoke Android's package installer themselves. The desktop updater does not cover this path: the mobile app deliberately leaves the desktop updater service disabled.

Add an Android-specific update flow that checks the official TDrive release source, selects the compatible Android APK, verifies the signed release manifest and APK identity, and hands the APK to Android's supported package installer. Installation must remain user-consented and must preserve the existing application signing identity.

Acceptance criteria:
- Provide an explicit Check for updates action and show current/latest version and release notes.
- Select only the supported Android package/ABI and reject incompatible or downgrade payloads.
- Authenticate the release checksum manifest using the embedded trusted signing keys before trusting an APK digest; verify the downloaded APK digest and package metadata before installation.
- Verify signer-certificate continuity against the installed release identity. Do not rely on a checksum alone as a substitute for APK signer continuity.
- Use Android's package installer and its normal user-consent / unknown-app-source permission flow. Never attempt silent installation or ask users to weaken Android security.
- Show download progress, cancellation, network/signature/package errors and a safe retry path.
- Handle interrupted downloads, insufficient storage, unsupported Android versions/devices and release assets without an Android APK.
- Keep the Android update implementation separate from desktop binary replacement and desktop rollback logic.
- Document whether F-Droid distribution is supported as a separate channel; it must not be required for GitHub-release updating.

## Residual questions

- Define the minimum supported Android API and package-installer behavior from the project's actual supported-device matrix; do not infer an Android version from the unconfirmed “Android 17?” community remark.
- Confirm whether any F-Droid metadata/build workflow exists before describing distribution support.
- Determine how the app obtains the expected signer certificate for already-installed builds and handles key rotation safely.
- Inspect the full historical PR search and Android-specific tests before publication.

## Confidence

**HIGH** that the requested in-app Android updater is not implemented by the desktop updater: the current app service explicitly disables it on mobile and the README documents manual APK updates. **MEDIUM** that no existing issue/PR tracks it, because this invocation's issue/PR search coverage was not exhaustive.

Upstream remains strictly READ-ONLY. No upstream issue, comment, PR, branch, commit or code was created or modified.

**Prepared by ChatGPT (OpenAI).**


## Historical updater work rechecked on 2026-12-23

The all-state PR search surfaced **PR #78, "add in-app updater from github releases"**, merged into `master`. Its PR body and diff describe a desktop updater for macOS, Windows and Linux (account-menu Software Update view, desktop package replacement and restart/rollback). This is relevant historical overlap, but it does **not** establish Android updater implementation.

Current `docs/architecture/desktop-updates.md` explicitly states that mobile stores own the mobile update path. It documents desktop payloads and desktop installation contracts; Android is not among its supported update payload platforms. Current `internal/app/updates.go` must still be inspected alongside the current Android native/runtime code to confirm the mobile disablement and absence of a separate implementation before final disposition.

- PR #78: https://github.com/jeetrex17/TDrive/pull/78 (merged).
- PR #203 is the merged desktop localization change related to issue #169; it is not an updater change.
- Current repository search found 17 open issues and 35 closed issues in the returned issue result set; the open issue set contains no Android updater ticket. The closed PR search includes PR #78; historical PR coverage should be treated as bounded by the connector's returned result cap.

**Effect on disposition:** retain DRAFT_ISSUE as a provisional Android-specific proposal, not a duplicate of PR #78. The distinction is platform-specific: PR #78 delivered the desktop update path; Android still requires a native package installation path with Android consent and signer continuity. Recheck for any mobile-specific follow-up issue/PR before final publication.
