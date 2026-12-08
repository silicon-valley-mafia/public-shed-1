# [i18n] Repair shifted Persian and Urdu translation catalog entries

## Summary

Audit the Persian (`fa`) and Urdu (`ur`) translation catalogs for entries that appear to have shifted or been mapped to the wrong source strings.

The PR #203 review reported examples where:
- “No joined sources yet...” became text about the trash or video.
- “No groups yet.” and “No folders here. Save here, or make a new one.” appeared to carry neighbouring strings.
- Urdu “Resume” and “Retry now” displayed unrelated sentences.

These are catalog-integrity defects, not merely awkward wording.

## Expected work
- Compare every key/value entry in the affected catalogs against the canonical source catalog.
- Identify offset, missing-key, duplicated-key, and ordering/mapping errors.
- Validate interpolation variables and multiline entries after realignment.
- Add a test that detects catalog misalignment.

## Acceptance criteria
- The affected Persian and Urdu entries map to the correct source keys.
- No neighbouring translation is accidentally reused.
- A regression test fails when a catalog's keys or placeholders become misaligned.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724

 
## Additional catalog-integrity detail

This issue concerns key/value alignment, not merely awkward phrasing:
- Persian “No joined sources yet...” was rendered as content about the trash.
- Urdu “No joined sources yet...” was rendered as content about the drive/video.
- “No groups yet.” and “No folders here. Save here, or make a new one.” appeared to carry adjacent entries in the catalogs.
- Urdu “Resume” and “Retry now” were associated with unrelated sentence-length content.

Audit the full Persian and Urdu catalog against the canonical English keys, not only these examples. Add a structural test that catches missing/duplicate keys, placeholder mismatch and accidental positional shifts.
