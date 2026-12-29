# Feature: Import files and media directly from pasted URLs

## Summary

Allow users to add a remote file to TDrive by providing its URL, instead of manually downloading it first and then uploading it.

## Original scope

The November 24 backlog described adding files to the drive by posting links. Its first concrete example was a direct MP4 URL hosted on `video.twimg.com`. The proposed progression was to support ordinary direct file/media URLs first, then evaluate extractor-backed video sites such as YouTube in a later phase.

The earlier proposal was explicitly described as a rough plan that needed a full revision before implementation.

## Expected behaviour

- Support direct HTTP(S) file/media URLs as an import source.
- Add imports to the normal upload queue with destination selection.
- Show download/import progress, cancellation, retry, and clear error states.
- Derive a safe filename from response headers and URL metadata.
- Stream large downloads to bounded staging; do not buffer the entire file in memory.
- Validate redirects, response size, and destination URLs.
- Block localhost, private-network, link-local, and other unsafe destinations to prevent SSRF.
- Keep extractor-backed sources separate from direct downloads; evaluate them in a later phase.

## Design decisions needed

- Decide whether URLs are pasted into a dedicated import dialog, dropped into the workspace, or added through another UI entry point.
- Define supported URL types and size limits.
- Define authentication handling, redirects, and URL-expiry behaviour.
- Consider cross-platform behaviour and the shared transfer queue.

## Acceptance criteria

1. A direct MP4 URL can be added to the queue and imported into the selected destination.
2. Progress, cancellation, retry, and failure states are visible.
3. Large remote files are handled with bounded memory usage.
4. Unsafe destinations and redirect chains are blocked.
5. The supported URL classes and limitations are documented.

## Provenance

Merged from the November 24, 2026 community backlog (originally `01-url-import.md`). The earlier rough URL-import proposal should be reviewed and revised rather than treated as an approved design.