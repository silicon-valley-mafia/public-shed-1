# [Feature] Import files and videos directly from pasted URLs

## Summary

Allow a user to add a remote file to TDrive by providing its URL, rather than downloading it manually first and then uploading it.

The initial community example was a direct MP4 URL hosted on `video.twimg.com`:

`https://video.twimg.com/amplify_video/2124577617148030976/vid/avc1/720x898/TAYkfCibgRm7FmDJ.mp4`

The linked proposal describes a phased roadmap, but it was explicitly described as a rough plan that needs a full revision before implementation.

## Proposed scope

### Phase 1 — direct downloadable media/files
- Accept a direct HTTP(S) media or file URL as an upload/import source.
- Download it to TDrive using the normal transfer queue, with progress, cancellation, retry, and useful errors.
- Preserve a sensible filename and extension using response headers and URL metadata.
- Stream large downloads to bounded staging rather than buffering the entire file in memory.
- Validate redirects, destination URLs, and response sizes; do not allow access to localhost, private-network, or other unsafe destinations.

### Later phase — extractor-backed sources
- Evaluate YouTube and other supported media URLs through a tool such as `yt-dlp`.
- Keep extractor-backed imports separate from ordinary direct-file downloads.
- Respect source-site terms, copyright, authentication, and access restrictions.

## Acceptance criteria
- A direct MP4 URL can be added to the upload queue and appears in the selected TDrive destination.
- Import progress, cancellation, retry, and failure states are visible.
- The original URL and resulting filename are handled safely.
- The revised design documents which URL types and hosts are supported.

## Context
Community discussion: November 24, 2026.

Rough proposal: https://github.com/silicon-valley-mafia/public-shed/tree/main/jeetrex17/TDrive/Issues/Proposals/URL-Import

The proposal should be reviewed and revised before implementation; this issue does not assume that every source type belongs in the first release.
