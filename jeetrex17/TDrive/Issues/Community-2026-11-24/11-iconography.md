# [UX] Review and standardize iconography in the experimental desktop UI

## Summary

Review the icon set used by the experimental desktop UI contribution discussed alongside the community PR and Windows UI work. The discussion included direct feedback that the icons looked poor and a warning not to use an untested GPUI version.

The exact screenshot/branch referred to by that feedback should be attached during implementation; do not assume the GPUI prototype and the separate WinUI 3 implementation are the same project.

## Expected work
- Identify the specific icons and screens under review.
- Use a consistent icon family, stroke weight, sizing, alignment, and semantic mapping.
- Avoid placeholder or mismatched icons.
- Verify legibility in light/dark themes and at common Windows scaling factors.
- Keep icon changes consistent with TDrive's existing UI conventions.

## Acceptance criteria
- The reviewed screens use a consistent, recognizable icon system.
- No experimental GPUI build is treated as production-ready solely because it compiles.
- Attach before/after screenshots and identify the UI implementation reviewed.

## Context
Icon-quality feedback was given during the November 24, 2026 discussion.

 
## Feedback provenance and scope control

The icon complaint was made while discussing an experimental desktop UI. The transcript does not include enough of the screenshot or source branch to identify every icon being criticized.

- Request the exact screenshot/build/branch before changing icons.
- Do not infer that the complaint referred to WinUI 3, GPUI, or the cache-location PR unless the contributor confirms it.
- The GPUI version was explicitly described as untested; do not adopt it as a production UI reference.
- The warning about AI-generated “build, verify, fix, repeat” changes is a review-quality warning, not a specific icon bug. Keep implementation review and icon design review as separate checks.
