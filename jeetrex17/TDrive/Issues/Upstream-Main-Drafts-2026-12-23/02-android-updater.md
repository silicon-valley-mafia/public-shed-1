# Source 02 — Android in-app updater

**Prepared by ChatGPT (OpenAI).**  
**Disposition: ALREADY_TRACKED — open upstream PR #232.**  
**Confidence: High that the core proposal is actively tracked; not yet implemented on mainline or included in a stable release.**

## Source request

Add an Android-native update discovery and installation path backed by official GitHub Releases, with compatible APK selection, integrity/authenticity verification, progress/cancellation and explicit user-consented handoff to Android's package installer.

Source: https://github.com/silicon-valley-mafia/public-shed-1/blob/main/jeetrex17/TDrive/Issues/Community-2026-11-24/02-android-updater.md (blob 5568b160522ced01702bbe5297584d2055b6ef34).

## Current upstream snapshot

- Repository: jeetrex17/TDrive; default branch master.
- Current master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3, committed 2027-01-01 19:46:20 UTC.
- Latest stable release: v2.4.0, published 2026-12-06 15:45:57 UTC.
- Current master README still documents manual Android APK updates. The open PR is not in mainline or v2.4.0.

## Existing upstream work — PR #232

- PR: https://github.com/jeetrex17/TDrive/pull/232 — “Add in-app updates for Android”.
- State: OPEN, non-draft, mergeable at inspection; created 2027-01-01 19:56:22 UTC; updated 19:56:54 UTC.
- Head: ee5e6b7e40b0739c980467241c04306ec1399448.
- Base: f19db35b46a069cda3310ab1f42b994e4c393bd3.
- 48 changed files. No issue comments, PR reviews or inline review comments were present at inspection. PR body says Related Issue: None.

### Scope inspected in the PR diff

- Extends exact updater asset selection to Android ARM64 APKs and keeps iOS/other Android architectures unsupported.
- Adds Android-specific update state, preferences and Account → About update UI; daily checks, manual checks, optional automatic download and Wi-Fi-only behavior are described.
- Adds native PackageInstaller handoff. The WebView does not choose the APK path or digest; native code validates the trusted cache location, expected package identity and digest before writing the install session. Android retains its system confirmation and unknown-source permission flow.
- Uses the existing signed release checksum manifest and embedded trusted key path; APK identity and signer continuity are checked in native code.
- Adds cancellation when unmetered Wi-Fi disappears, explicit user-initiated metered download, transfer-busy gating before installation, and separate Android update lifecycle wiring.
- Adds Go and Android tests for exact APK naming, signature/checksum rejection, private cache path, non-stable tags, native installer handoff and Wi-Fi loss/cancellation. No tests were run by this audit.

The PR description says automatic downloads are off by default and unmetered Wi-Fi is used unless the user disables Wi-Fi-only. It requires a one-time manual install of a newer signed APK to upgrade older versions that lack the updater control.

## Residual questions / review points

- F-Droid distribution is not addressed by the PR; keep it a separate optional channel question, not a blocker to the GitHub-release flow.
- The PR is not merged. Do not describe its code as shipped or claim the feature is present in current master.
- Review Android native installer behavior on supported devices and release-signing configuration through maintainer CI/review. The PR contains tests, but this audit did not run Android device tests or CI.
- Confirm the minimum supported Android API and permission flow against the project's actual device matrix; do not infer a minimum from the unconfirmed “Android 17?” community remark.

## Disposition rationale

The proposal is no longer an untracked candidate issue: open upstream PR #232 directly implements the requested Android in-app GitHub updater and covers the central trust, consent, platform separation and cancellation requirements. Reclassify from DRAFT_ISSUE to **ALREADY_TRACKED**. Do not publish the old duplicate issue body while PR #232 remains open. Revisit only if the PR closes without merge, is abandoned, or is materially narrowed/reverted.

**Prepared by ChatGPT (OpenAI).**
