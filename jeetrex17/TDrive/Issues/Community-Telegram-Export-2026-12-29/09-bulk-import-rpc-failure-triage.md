# Triage report: Bulk import fails for all 46 uploads with a Telegram upload-part RPC error

## Summary

A community member reported that a bulk import of 46 files failed for all 46 items. The available transcript contains only a truncated RPC error, so this is a triage record rather than a complete, implementation-ready bug report.

## Community report

On October 9, 2026, Riccardo reported:

- Import result: 46 failed; 46 uploads failed.
- Error prefix: `tgclient: upload: upload part: send upload part 2 RPC...`

Source: Telegram export, lines 111–117 (October 9, 07:43–10:27).

The transcript does not include the complete error, import source, file sizes, app version, operating system, concurrency settings, or a reproduction.

## Related historical issues

- [#71 — Resumable transfers and network recovery](https://github.com/jeetrex17/TDrive/issues/71) is closed.
- [#73 — Concurrent large-file upload failures](https://github.com/jeetrex17/TDrive/issues/73) is closed.
- [#74 — Large-file uploads fail with “engine forcibly closed: context canceled”](https://github.com/jeetrex17/TDrive/issues/74) is closed.

Those issues concern related Telegram upload/RPC failure classes, but the available information is insufficient to state that this 46-file import failure is the same defect.

## Information needed before filing upstream

- Full untruncated error and application logs.
- TDrive version, platform, and install type.
- Import source and whether files were imported from local disk, URL, archive, or another source.
- Approximate file count, sizes, and file types.
- Whether one file uploads successfully by itself.
- Whether failure occurs with one upload at a time or only with parallel uploads.
- Whether all 46 failures occurred at the same part number or different part numbers.
- Whether retrying after a delay succeeds.

## Acceptance criteria for investigation

1. The failure can be reproduced or the complete failure logs are obtained.
2. The root cause is distinguished from older large-file/concurrency failures.
3. Bulk import reports item-level failure reasons rather than only an aggregate count.
4. Retry behaviour does not create duplicate uploads or discard successful parts.

## Filing status

**Unconfirmed incident — collect complete logs before creating a new upstream issue.**