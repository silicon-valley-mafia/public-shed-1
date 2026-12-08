# [Bug] Make English byte formatting consistent across file list, Trash, Activity, and storage views

## Summary

Fix the English number-formatting regression identified during review of PR #203.

The review reported that `formatBytes(x, 'en')` started grouping digits in some surfaces, causing values such as `1,010 MB` to appear in the storage line and Trash/Activity while the file list still displayed `1010 MB`.

## Expected behaviour
- Use one consistent formatting policy for byte values across all desktop surfaces.
- Keep locale-aware grouping intentional and consistent rather than applying it only in some components.
- Verify file list, storage summary, Trash, Activity, upload/download progress, and other byte displays.

## Acceptance criteria
- The same value is formatted consistently wherever it appears.
- Tests cover English and at least one locale with different grouping conventions.
- The fix does not regress byte-unit selection or precision.

## Source
https://github.com/jeetrex17/TDrive/pull/203#issuecomment-7251657724

 
## Regression reproduction and surface list

The review identified a formatting mismatch after PR #203:
- Storage summary and Trash/Activity displayed values such as `1,010 MB`.
- The file list displayed the same byte count as `1010 MB`.
- The suspected path was `formatBytes(x, 'en')` applying digit grouping inconsistently.

Use the exact same numeric input in every surface to reproduce. Verify Storage summary, file list, Trash, Activity, transfer queue/progress and any other size labels. Decide whether English grouping is intended; either choice is acceptable only if it is consistent. Do not change unit selection or precision unintentionally.
