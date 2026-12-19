# PR #6 — Deep analysis and summary

## Identity and lifecycle

- **Title:** Fix two flaky e2e tests and GO-2026-7051/7052
- **Source:** [silicon-valley-mafia/TDrive#6](https://github.com/silicon-valley-mafia/TDrive/pull/6)
- **State:** open, not merged (GitHub metadata at audit time).
- **Head:** `fix/flaky-e2e-tests` — `f326ed332eb84fd7de4fc7455a11306ffc729b96`
- **Base:** `master` — `d1f8b257f2aecebbbc2da542b2f4d17df86d3c24`
- **Created:** 2026-12-12 11:02:54 UTC
- **Commit inventory:** 7 commits; 5 changed files; +36 / -30.
- **CI:** PR description identifies run `48970023631` on head prefix `f326ed3` as passing all jobs. The GitHub connector independently returned run 48970023631, status completed, conclusion success.

## Goal

This PR combines two narrowly scoped reliability/security changes that can merge independently of the larger cache/URL-import work:

1. Stabilize two Playwright E2E tests that were near their 15-second timeout on slower WebKit/Chromium runners.
2. Fix govulncheck findings GO-2026-7051 and GO-2026-7052 by updating Go and `golang.org/x/net`, together with the compatible `golang.org/x` dependency family.

The PR body explicitly states its `go.mod`/`go.sum` change is identical to that present in PRs #2, #3 and #4, so the dependency update must be treated as shared integration material rather than separately merged on top of both alternatives.

## Change analysis

### E2E test stabilization

**Biometric canceled-enrollment test — `frontend/e2e/biometric.spec.ts`.** A cleanup-failure toast remained visible while the test attempted to click Settings in the account menu. CI measurements in the PR body record 5.5 seconds on WebKit and 8.1 seconds on Chromium waiting for the overlay to stop covering the item; total duration reached 12.5–14 seconds against a 15-second limit. The fix selects the already-open menu item with keyboard `press('Enter')`, which does not depend on pointer hit-testing through the toast.

**Path bar shortcut test — `frontend/e2e/path-bar.spec.ts`.** Immediately after a typed-path folder transition, the second Ctrl/Cmd+L press was intermittently dropped. The test now uses bounded `expect().toPass()` behavior: if the field has not opened, it retries within a 5-second outer limit, checking the value with a 1-second timeout. It preserves the expected final path value and Escape behavior.

These are test-side robustness changes. They do not repair keyboard event delivery in the application itself; they change the test to tolerate a dropped initial press. This distinction is important for assessing whether the test could mask an intermittent product defect.

### Temporary diagnostic commits

The branch includes temporary work before the final E2E fix:
- a timer/step instrumentation in the biometric test, intentionally throwing `TEMP-TIMINGS`;
- a separate 15-iteration `zz-path-bar-probe.spec.ts`, intentionally failing with a report on whether the field opens/stays open;
- subsequent revert/deletion commits remove both probes.

Those commits are retained individually in `commits/COMMITS.md`. They should not be described as final product fixes or as tests that remain in the final suite.

### Security/dependency remediation

The last two commits add a temporary CI step to run `go get golang.org/x/net@v0.64.0` and `go mod tidy`, output the resulting dependency diff, then intentionally exit 1; the following final commit removes this probe and commits the module files.

Final dependency changes:
- Go `1.26.11` → `1.26.12`.
- `golang.org/x/net` `v0.60.0` → `v0.64.0`.
- Related updates: `x/crypto` `v0.57.0` → `v0.60.0`; `x/sync` `v0.23.0` → `v0.25.0`; `x/sys` `v0.48.0` → `v0.50.0`; `x/term` `v0.46.0` → `v0.48.0`; `x/text` `v0.42.0` → `v0.44.0`; `x/mod` `v0.41.0` → `v0.42.0`; `x/tools` `v0.49.0` → `v0.52.0`.
- `go.sum` is updated to the exact checksums from module resolution.
- `TESTING.md` Go toolchain note is updated to 1.26.12.
- `.github/workflows/ci.yml` no longer contains the temporary failure/probe step in the final commit.

The final commit message explicitly ties GO-2026-7051 to `net/http` and GO-2026-7052 to `golang.org/x/net`. The PR body says govulncheck started failing on master and open PRs after publication of these advisories.

## Commit-sequence interpretation

- Commits 1–3 are diagnosis/temporary test instrumentation, then cleanup.
- Commit 4 is the lasting Playwright test stability change.
- Commit 5 removes the temporary path-bar stress probe.
- Commit 6 temporarily uses CI to generate the exact dependency changes and deliberately fails the run.
- Commit 7 removes the temporary step and commits the Go/module updates.

The temporary commits are expected history artifacts; they are not regressions in final PR head because their instrumentation and forced-failure step are removed.

## Status and trade-offs

**E2E reliability:** addressed at the test level. The biometric test avoids overlay hit-testing. The path-bar test waits/retries for an expected field state after a transition.

**Security:** dependency/toolchain updates committed. The PR reports run `48970023631` fully successful, and the connector confirms that workflow run finished with success. That supports successful CI for this PR head. This audit did not independently execute govulncheck.

**Potential downside:** the path-bar test's retry can hide a one-off dropped first shortcut press; it asserts eventual correct state, not the deterministic response to one event. A product-level shortcut issue could therefore be less visible to this test after the retry. The biometric keyboard activation is a robust testing approach when a transient overlay affects pointer hit-testing, but it validates keyboard access rather than pointer clickability during that toast state.

**Merge integration:** the dependency change is deliberately identical to PRs #2/#3/#4. PR #2/#3 descriptions state merge either PR #4 alone or #2+#3, not all three; PR #6 can be merged independently in any order.

## Evidence

- [PR #6](https://github.com/silicon-valley-mafia/TDrive/pull/6)
- [Final commit](https://github.com/silicon-valley-mafia/TDrive/commit/f326ed332eb84fd7de4fc7455a11306ffc729b96)
- [Playwright biometric test](https://github.com/silicon-valley-mafia/TDrive/blob/f326ed332eb84fd7de4fc7455a11306ffc729b96/frontend/e2e/biometric.spec.ts)
- [Playwright path-bar test](https://github.com/silicon-valley-mafia/TDrive/blob/f326ed332eb84fd7de4fc7455a11306ffc729b96/frontend/e2e/path-bar.spec.ts)
- [Go module manifest](https://github.com/silicon-valley-mafia/TDrive/blob/f326ed332eb84fd7de4fc7455a11306ffc729b96/go.mod)
- [CI workflow](https://github.com/silicon-valley-mafia/TDrive/blob/f326ed332eb84fd7de4fc7455a11306ffc729b96/.github/workflows/ci.yml)
