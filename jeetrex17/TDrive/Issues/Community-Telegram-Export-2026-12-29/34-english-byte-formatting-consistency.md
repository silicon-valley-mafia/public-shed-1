# Bug: Make English byte formatting consistent across file list, Trash, Activity, and storage views

## Summary

Fix inconsistent number grouping for byte values across desktop UI surfaces.

## Review finding from PR #203

The review reported that `formatBytes(x, 'en')` grouped digits in some surfaces but not others. For example, Storage summary and Trash/Activity displayed `1,010 MB`, while the file list displayed `1010 MB` for the same value.

## Expected behaviour

- Use one consistent byte-number formatting policy across all desktop surfaces.
- Decide whether English grouping is intended; either choice is acceptable only when used consistently.
- Verify file list, storage summary, Trash, Activity, upload/download progress, transfer queues, and all other size displays.
- Preserve byte-unit selection and precision.

## Acceptance criteria

1. The same numeric input formats consistently wherever it appears.
2. Tests cover English and at least one locale with different grouping conventions.
3. No unintended changes to byte-unit selection or precision.

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `17-english-byte-formatting.md`).