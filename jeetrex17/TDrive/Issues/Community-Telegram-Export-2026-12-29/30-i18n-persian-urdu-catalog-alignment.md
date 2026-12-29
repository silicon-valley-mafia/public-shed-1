# i18n: Repair shifted Persian and Urdu translation catalog entries

## Summary

Audit the Persian (`fa`) and Urdu (`ur`) catalogs for values that appear to be shifted or mapped to the wrong source keys. These are catalog-integrity defects, not merely awkward translations.

## Review findings from PR #203

Examples reported:
- “No joined sources yet...” became text about the trash or video.
- “No groups yet.” and “No folders here. Save here, or make a new one.” appeared to carry neighbouring entries.
- Urdu “Resume” and “Retry now” displayed unrelated sentence-length content.

## Expected work

- Compare every key/value entry in both catalogs against the canonical source catalog.
- Identify offset, missing-key, duplicated-key, and mapping errors.
- Validate interpolation variables and multiline entries after realignment.
- Add structural tests that detect catalog misalignment.

## Acceptance criteria

1. Affected Persian and Urdu entries map to the correct source keys.
2. No neighbouring translation is accidentally reused.
3. Tests catch missing/duplicate keys, placeholder mismatches, and accidental positional shifts.
4. The complete affected catalogs are audited, not only the examples listed here.

## Source

[PR #203 review comment](https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724).

## Provenance

Merged from the November 24, 2026 community backlog (originally `13-i18n-shifted-fa-ur.md`).