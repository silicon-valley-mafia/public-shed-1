# Source 09 — Windows shared-drive streaming QA matrix

**Disposition: NEEDS_CLARIFICATION (real Windows test results required).**  
**Confidence: High that the code has a defined Windows path and shared-drive browser contracts; low on actual codec/Windows runtime compatibility because no Windows playback run was performed.**  
**Upstream snapshot:** `jeetrex17/TDrive:master`, HEAD `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`.

## What is implemented

- The media architecture distinguishes extension/container admission from codec support. Recognized containers include MP4/M4V/MOV/QT, WebM/MKV/MK3D, TS/M2TS/MTS/MPEG/MPG, AVI/FLV/WMV/OGV.
- Windows desktop uses the same initial HTML/native routing as macOS, but native mpv has a different embedded layout because HTML cannot reliably paint over its child window.
- The video controller prefers HTML for MP4/M4V/MOV/WebM/OGV unless native playback is remembered; other recognized containers route to native mpv. HTML decode/source-not-supported errors may promote to mpv. Network/aborted errors do not trigger native promotion.
- The Windows path uses the direct tokenized byte URL; HLS remux is offered for iOS and selected Android cases, not as the Windows default.
- Container recognition is not a codec guarantee. The remuxer copies H.264/AVC and H.265/HEVC video plus AAC, AC-3, E-AC-3, FLAC and ALAC audio. MP3, DTS, TrueHD, Opus and Vorbis are not carried by that remux path; other video codecs are not carried. Native mpv/WebView support depends on the actual installed runtime/decoder.

## Existing coverage and overlap

- `frontend/e2e/video.spec.ts` contains a browser test for a forwarded video in a shared drive with no filesystem entry, and a retry path when native attachment fails. These tests use a browser fixture and mocked Wails calls; they do not prove a real Windows WebView2 or mpv playback path.
- `backend/media/server_test.go` tests tokenized HTTP range responses, 206/Content-Range, open-ended and suffix ranges, invalid 416 responses, and multipart ranges.
- `backend/media/range_reader_window_test.go` tests read-ahead windows, seek cancellation of stale reads, retention of useful prefetch and foreground promotion.
- The media architecture document explicitly describes Windows' native embedded layout and the separation between container and codec support.
- Issue #193 remains OPEN and is the broad Google Drive-style virtual-drive/streaming proposal. Issue #70 is CLOSED as completed for the earlier virtual-drive implementation. PR #196 is CLOSED and UNMERGED (documentation only). PR #217 is CLOSED and UNMERGED; its branch description is not proof of current-mainline behaviour. Do not duplicate #193 or treat closed/unmerged PR branches as shipped.
- Latest stable release lookup returned v2.4.0 (published 2026-12-06). Its release notes do not establish a Windows shared-drive codec matrix or real Windows validation.

## Proposed Windows QA matrix — NOT RUN

The table is a test plan, not a claim that any codec is supported. Fill exact Windows build, WebView2 runtime, mpv version, GPU/driver and fixture hash when a Windows tester runs it.

| Case | Container / representative codec | Expected route to verify | Shared drive | Personal drive | Start / seek / repeat / recovery |
|---|---|---|---|---|---|
| W01 | MP4, H.264 + AAC | HTML/WebView2 direct byte URL; native fallback only on supported decode error | NOT RUN | NOT RUN | NOT RUN |
| W02 | MP4, HEVC + AAC | HTML/WebView2 decoder availability; fallback behaviour | NOT RUN | NOT RUN | NOT RUN |
| W03 | MOV, H.264 + AAC | HTML/WebView2 direct byte URL | NOT RUN | NOT RUN | NOT RUN |
| W04 | WebM, VP9 + Opus | HTML/WebView2 direct byte URL; actual codec support must be observed | NOT RUN | NOT RUN | NOT RUN |
| W05 | MKV, H.264 + AAC | Native mpv route; seek through byte ranges | NOT RUN | NOT RUN | NOT RUN |
| W06 | MKV, HEVC + AC-3 | Native mpv route; track selection if multiple tracks | NOT RUN | NOT RUN | NOT RUN |
| W07 | MKV, VP9 + Opus | Native mpv route; do not infer remux support | NOT RUN | NOT RUN | NOT RUN |
| W08 | MPEG-TS, H.264 + AAC | Native mpv route | NOT RUN | NOT RUN | NOT RUN |
| W09 | M2TS, H.264 + AC-3 | Native mpv route | NOT RUN | NOT RUN | NOT RUN |
| W10 | AVI, MPEG-4 Part 2 + MP3 | Native mpv route | NOT RUN | NOT RUN | NOT RUN |
| W11 | WMV, VC-1 + WMA | Native mpv route; decoder availability to be observed | NOT RUN | NOT RUN | NOT RUN |
| W12 | MKV, DTS or TrueHD audio | Native mpv route; verify track availability, not HLS remux | NOT RUN | NOT RUN | NOT RUN |

### Required execution protocol

For each fixture and each Windows build tested:

1. Record OS edition/build, WebView2 runtime version, TDrive version/commit, mpv build/version, GPU and driver, file size/duration, container/codec profile, audio/subtitle tracks, and SHA-256 of the test fixture.
2. Test both a personal-drive file and a shared-drive file. For shared drives, include a forwarded attachment with no projected filesystem entry and verify the exact source message/channel remains scoped.
3. Record player path (HTML/WebView2 or embedded native mpv), open latency, first-frame result, buffering, byte-range request status, seeks at 0%, 25%, 50%, 90% and near EOF, pause/resume, repeated play, track selection, close/reopen and cancellation.
4. Interrupt the network during an uncached range, restore connectivity and record whether playback recovers without stale data, duplicate requests or a stuck player.
5. Repeat with a large file and a long-duration/metadata-heavy file. Record actual bytes fetched before first frame and after seeks; do not infer streaming from the fact that a local URL opened.
6. Capture logs with credentials, session tokens and media capability URLs redacted. Record reproducible failures with exact fixture hash and timestamps; then map each failure to a focused regression test or an existing issue.
7. Run the matrix on at least one current Windows 11 build. Add Windows 10 only if that OS remains in the project's supported matrix. Do not mark the entire Windows path verified from one sample.

## Why no new upstream issue is drafted

No specific failing container, codec, Windows build, or reproducible error was supplied. Current mainline already has shared-drive media sessions, range transport, Windows native routing and browser-level shared-drive regression tests. Issue #193 is the broader streaming/virtual-drive umbrella. This item is a request for missing real-world Windows QA evidence, not a demonstrated implementation defect.

**Clarification required:** a Windows tester must run the matrix (or provide exact failure logs/fixture details). Until then, mark Windows shared-drive streaming as partially implemented but not comprehensively verified. No claim of Windows codec compatibility is made.

**No upstream issue, comment, PR, branch, commit or code was created or modified. This file is a QA plan/disposition only.**  
**Prepared by ChatGPT (OpenAI).**
