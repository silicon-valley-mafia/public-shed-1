# QA: Verify Windows shared-drive streaming across formats and codecs

## Summary

Verify shared-drive video streaming on Windows across common container formats, codecs, and seeking behaviour.

## Original report

During the November 24 discussion, the maintainer said a fix had been attempted but had not been fully tested across video formats/codecs and asked Windows users to test it. No specific broken format was provided, so this is a compatibility-verification task, not a claim that a particular codec is broken.

The December 27 chat later referenced upstream #212, a Windows .mov preview issue. A supplied 4.7 MB .mov sample had no audio and did not show a black screen in the maintainer's test on Windows 11 Pro 25H2. This single sample does not establish compatibility across codecs or disprove the original Windows 10 report.

## Test coverage

- Common containers and codecs used by Windows users.
- Playback start, buffering, seeking, byte-range requests, and repeated playback.
- Large files and files with unusual duration/metadata.
- Shared-drive sources versus personal-drive sources.
- Cancellation, network interruption, and recovery.
- Record player/backend path and Windows version for every result.

## Acceptance criteria

1. Record tested Windows versions, player path, containers/codecs, and outcomes.
2. Convert each reproducible failure into a focused regression test or linked bug.
3. Do not mark Windows shared-drive streaming fully verified based on one sample video.

## Related issue

[#212 — .mov preview plays audio but video stays black](https://github.com/jeetrex17/TDrive/issues/212).

## Provenance

Merged from the November 24, 2026 community backlog (originally `09-windows-streaming-qa.md`).