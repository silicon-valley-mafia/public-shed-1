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

 
## Second-pass details and open design decisions

The original request was broader than video-only importing: it asked to add **files** to the drive by posting links. The first concrete sample was this direct MP4 URL:

`https://video.twimg.com/amplify_video/2124577617148030976/vid/avc1/720x898/TAYkfCibgRm7FmDJ.mp4`

The requested progression was:
1. Start with ordinary direct media/file links such as the MP4 above.
2. In later revisions, support downloading complete YouTube videos from their URLs.

The phrase “by just posting links” does not identify the exact entry point. Before implementation, decide whether the user pastes a URL into an import dialog/queue, drops it into the file workspace, or posts it to a Telegram channel monitored by TDrive. Do not assume channel-message parsing is requested without confirming the interaction model.

The proposal at the linked URL was explicitly described as a rough implementation/roadmap understanding and “needs a full revision” before implementation. The design review should therefore re-evaluate architecture, security, supported URL classes, UX and platform scope rather than treating the old roadmap as an approved specification.
