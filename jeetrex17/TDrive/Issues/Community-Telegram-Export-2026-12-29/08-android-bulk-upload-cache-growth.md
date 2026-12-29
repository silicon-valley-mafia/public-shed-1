# Bug report: Android upload cache grows far beyond the expected limit during bulk uploads

## Summary

Investigate Android TDrive cache growth during large bulk uploads. A community member reported cache usage reaching tens of gigabytes and needing manual cache clearing, despite the maintainer believing that a much smaller limit should apply.

## Community reproduction details

On December 27, 2026, Blu reported using the latest Android build they identified as “2.4.0” while uploading gigabytes of data. The Android app cache reportedly grew to approximately 20 GB, 30 GB, and possibly 40 GB; Blu clearly remembered seeing about 34 GB and was uncertain about whether the maximum was 40 GB. Blu had to open Android App Info → Storage and clear the app cache manually.

The files were described as videos or large binaries, with individual files around 2 GB or hundreds of megabytes. Blu's device had 256 GB total storage, with approximately 60 GB already used, so the behaviour was not caused by the device being nearly full.

The maintainer said a device-dependent cache limit had been implemented, that the observed usage was far too high, and that the maximum should be around 1–2 GB. The maintainer was not certain whether the intended 2 GB cap was actually being enforced and said it would be checked.

Source: Telegram export, lines 615–659 (December 27, 00:00–01:15).

## Expected behaviour

- Android cache usage should remain within the intended bounded limit.
- When the limit is reached, eligible cache entries should be evicted safely or the transfer should apply back-pressure.
- Upload staging data must not be confused with disposable cache if it is required for retry/resume.
- The app should expose enough information to distinguish cache, upload staging, and persistent application data.
- Cleanup must not remove data needed to complete, resume, or verify an upload.
- Cache limits should not grow merely because the device has more free storage.

## Investigation required

1. Confirm the exact Android build/version and device model.
2. Reproduce with a large-file and high-file-count batch.
3. Record cache and app-data usage before, during, and after upload.
4. Identify which cache/staging directories account for the growth.
5. Verify whether the intended 1–2 GB cap is actually applied to the Android upload path.
6. Confirm whether Telegram multipart staging, retries, or concurrent uploads bypass the cache manager.
7. Verify cleanup under interruption, app restart, failed upload, and successful upload conditions.

## Relationship to existing work

[Issue #206 — configurable cache and temporary storage](https://github.com/jeetrex17/TDrive/issues/206) is already open and includes configurable cache limits. This report provides a concrete Android bulk-upload symptom that should be attached to or evaluated against #206 before creating a duplicate issue.

[PR #228](https://github.com/jeetrex17/TDrive/pull/228) changes Telegram upload part sizing, but the conversation does not establish that it fixes Android cache growth. Do not mark this report resolved based on that PR alone.

## Acceptance criteria

1. The reported workload cannot cause disposable cache to grow to tens of gigabytes.
2. The configured/expected cache ceiling is enforced on Android.
3. Resumable upload state is preserved when cache eviction occurs.
4. The user can inspect and clear disposable cache without damaging active transfers.
5. A regression test covers large files and repeated bulk uploads.

## Filing status

**High-priority reproduction evidence for existing issue #206.** Attach this report to #206 or file a focused Android bug only after confirming that #206 does not cover enforcement of the Android upload-cache cap.