# Source 10 — WinUI 3 community implementation evaluation

**Prepared by ChatGPT (OpenAI).**

## Primary disposition: NEEDS_CLARIFICATION

**Confidence:** High that the integration decision is blocked; no candidate implementation was identified.

### Original proposal

The community discussion reports that a contributor built a native WinUI 3 version of TDrive and asked whether it could be included in the official Windows release. The source collection explicitly contains no repository URL, branch, commit, licence, author identity or implementation details. It also says the GPUI experiment is separate and untested; it must not be conflated with the WinUI 3 proposal or with the user's fork PR #2 (cache-location work).

### Current upstream snapshot

- Repository: `jeetrex17/TDrive`.
- Default branch: `master` (resolved live from repository metadata).
- Current HEAD: `228e94842dc49b5754381ebd92a13f5a315a3d48`, commit dated 2026-12-23 16:44:58 UTC.
- Latest stable release: `v2.4.0`, published 2026-12-06 15:45:57 UTC. The latest mainline commit is after the release; no WinUI 3 work is identified by the inspected release metadata.
- Mainline latest commit is PR #222, adding Linux arm64 CLI packaging and updating Go dependencies. It does not identify a Windows frontend replacement.

### Existing Windows/frontend architecture evidence

- `AGENTS.md` describes the Wails GUI and CLI daemon as sharing a Go backend, with a Svelte frontend and existing TypeScript controllers.
- `frontend/package.json` declares Svelte 5, Svelte/Vite tooling, TypeScript, Vitest and Playwright; Wails runtime is `@wailsio/runtime 3.0.0-beta.22`.
- `docs/architecture/README.md` explicitly routes frontend work to the incremental Svelte UI foundation and describes the architecture docs as implemented-system notes, not a roadmap.
- `CONTRIBUTING.md` requires substantial architecture changes to be discussed before implementation, review of related issues/work, focused changes, and platform-preserving tests.
- `TESTING.md` requires tests to reject plausible incorrect behavior and native/platform-dependent claims to be validated at the appropriate integration layer. A successful generic build loop is not a substitute for Windows runtime, accessibility, packaging and security review.
- Current README still documents the Windows installer and portable ZIP distribution, the shared Go backend, and manual release distribution. It does not document a second WinUI frontend.

### Issue/PR overlap search

GitHub issue and PR searches scoped to `jeetrex17/TDrive` for WinUI, GPUI and native Windows UI terms returned no matching issues or pull requests in the connected search result. This is a targeted search, not proof that every historical discussion/comment has been exhaustively searched. The community README separately warns not to conflate fork PR #2 with the WinUI 3 offer.

### Evaluation result

No adopt/adapt/defer decision about the *implementation* can be made because the candidate itself is unidentified. A source repository URL and exact branch/commit are mandatory to inspect:

1. Licence and redistribution rights.
2. Author/maintainer and project maintenance status.
3. Feature parity with current Wails desktop UI.
4. Reuse of the existing Go backend, authentication/session, transfer, cache, streaming and updater boundaries.
5. Accessibility, keyboard navigation, high-DPI, localization and Windows-version support.
6. Installer/portable packaging, signing, update delivery and security posture.
7. Ongoing dual-frontend maintenance and CI/test burden.

### Safe interim recommendation

**Defer integration pending identification and review.** Keep the existing Wails/Svelte frontend as the supported Windows UI. Do not create a second frontend, merge generated UI code, or infer that the separate GPUI experiment is a candidate. If the author supplies the exact repository and commit, perform a read-only code/licence/architecture/test review and record a new decision.

### Exact blocker and next action

The proposal has no source URL or commit. Request/locate the contributor's original link from the community discussion or maintainer, then inspect that exact immutable commit. Until then, do not draft an implementation issue: the current evidence supports a clarification request, not a product defect.

**Prepared by ChatGPT (OpenAI).**
