# [QA] Add a Windows shared-drive streaming compatibility test matrix

## Summary

Verify shared-drive video streaming on Windows across common container formats, codecs, and seeking behaviour.

During the November 24, 2026 discussion, the maintainer said a fix had been attempted but had not been fully tested across video formats/codecs and asked for Windows testers. No specific failing format was supplied, so this starts as a test/verification task rather than claiming a particular codec is broken.

## Test coverage
- Common containers and codecs used by Windows users.
- Playback start, buffering, seeking, byte-range requests, and repeated playback.
- Large files and files with unusual duration/metadata.
- Shared-drive sources versus personal-drive sources.
- Cancellation, network interruption, and recovery.
- Regression coverage for each confirmed failure.

## Acceptance criteria
- Record the tested Windows versions, player path, containers/codecs, and outcomes.
- Convert each reproducible failure into a focused regression test or linked bug.
- Do not mark Windows shared-drive streaming as fully verified based only on one sample video.

 
## Second-pass details

This was a direct request for Windows shared-drive streaming feedback: the maintainer said a fix had been attempted but had **not** been fully tested across video formats/codecs, and explicitly asked whether Windows users could test it. The user's question was whether anyone could confirm shared-drive streaming worked on Windows.

The issue should therefore track both the compatibility matrix and the missing real-world confirmation. Include Windows testers and record the player/backend path used, not just the codec name. A result for one format must not be generalized to every format. No specific broken codec or confirmed reproduction was supplied in the transcript.
