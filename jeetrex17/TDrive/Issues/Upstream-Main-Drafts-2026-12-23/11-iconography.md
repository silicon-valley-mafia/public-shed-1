# Source 11 — Experimental UI iconography review

**Prepared by ChatGPT (OpenAI).**

## Original proposal
The community feedback concerns icon quality in an experimental desktop UI. It asks for a consistent icon family, stroke weight, sizing, alignment and semantic mapping, with light/dark theme and Windows scaling checks. The source explicitly says the screenshot/build/branch must be identified before changing icons and warns not to conflate the separate WinUI 3 and untested GPUI work.

## Current mainline evidence
- Upstream repository: `jeetrex17/TDrive`, default branch `master`.
- HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48`, commit 2026-12-23 16:44:58 UTC (PR #222 Linux arm64 CLI packaging).
- Latest stable release: `v2.4.0`, published 2026-12-06 15:45:57 UTC. The release predates current HEAD; no evidence links the icon policy to a post-release change.
- Desktop frontend is Svelte 5/TypeScript under Wails v3; `frontend/package.json` declares `@lucide/svelte` `^1.34.0`.
- `frontend/src/ui/IconButton.svelte` provides a shared icon-button wrapper with fixed 18px glyph box (16px small variant), accessible `aria-label`, focus ring, disabled treatment and mobile hit-area expansion.
- `frontend/src/ui/icon-system.test.ts` enforces Lucide as the icon family across production Svelte/TypeScript sources and restricts raw inline SVG to the four explicitly enumerated skip-10 controls in `ui/video/VideoModal.svelte`.
- Repository asset pack includes desktop/mobile icon illustration sheets, but these are not evidence of the specific experimental screenshot referenced by the complaint.
- Current repository README and architecture index describe the maintained Wails/Svelte frontend; no candidate GPUI build is established as production.

## Issue / PR overlap and source limitation
Targeted current-mainline issue search for “icon” surfaced no dedicated icon-quality issue; the returned issue results were unrelated (including #193). Current PR list shows merged PR #222; no current PR was found that identifies the November experimental screenshot. Search coverage was targeted, not exhaustive over every historical comment/review. The community source itself states that screenshot/build/branch context is missing.

## Release status
The inspected icon wrapper and icon-system test are present on current master. Their inclusion in v2.4.0 was not verified from a release-tag code comparison. Do not claim the current icon policy shipped in v2.4.0.

## Disposition
**NEEDS_CLARIFICATION — high confidence that the specific reported complaint cannot be mapped to a current production screen from available evidence.**

The maintained frontend already has a coherent Lucide-only policy and a regression test that guards against ad hoc raw SVG additions. The evidence does not demonstrate a remaining production icon defect. It also does not establish that the community's experimental UI is the maintained Wails/Svelte frontend.

## Required clarification before implementation
Request the exact screenshot(s), build/commit and branch or repository URL, and identify which screens/icons were considered poor. Then compare those exact glyphs with the maintained UI. If a reproducible production defect is identified, add targeted before/after screenshots and validate light/dark themes, keyboard focus, accessibility labels and common Windows display scaling. Do not make icon changes to an unidentified branch or treat an untested GPUI build as production-ready.

No upstream issue or PR is proposed. Upstream remains strictly read-only.

**Prepared by ChatGPT (OpenAI).**
