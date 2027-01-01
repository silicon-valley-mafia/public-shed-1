# Source traceability — community proposals 01–18

**Prepared by ChatGPT (OpenAI).**

Source root: `jeetrex17/TDrive/Issues/Community-2026-11-24/` in `silicon-valley-mafia/public-shed-1`.

| Source ID | Source file | Outcome file | Current state |
|---|---|---|---|
| 01 | 01-url-import.md | 01-url-import.md | ALREADY_TRACKED direct file import; extractor residual NEEDS_CLARIFICATION |
| 02 | 02-android-updater.md | 02-android-updater.md | ALREADY_TRACKED — open upstream PR #232; not merged/shipped |
| 03 | 03-portable-mode.md | 03-portable-mode.md | DRAFT_ISSUE, provisional |
| 04 | 04-advanced-settings.md | 04-advanced-settings.md | DRAFT_ISSUE |
| 05 | 05-transfer-budgets.md | 05-transfer-budgets.md | DRAFT_ISSUE |
| 06 | 06-upload-concurrency.md | 06-configurable-upload-concurrency.md | DRAFT_ISSUE |
| 07 | 07-rate-limits.md | 07-rate-limits.md | DRAFT_ISSUE |
| 08 | 08-multiple-instances.md | 08-multiple-instances.md | ALREADY_IMPLEMENTED |
| 09 | 09-windows-streaming-qa.md | 09-windows-streaming-qa.md | NEEDS_CLARIFICATION |
| 10 | 10-winui3-evaluation.md | 10-winui3-evaluation.md | NEEDS_CLARIFICATION |
| 11 | 11-iconography.md | 11-iconography.md | NEEDS_CLARIFICATION |
| 12 | 12-i18n-contextual-translations.md | 12-contextual-translations.md | DRAFT_ISSUE |
| 13 | 13-i18n-shifted-fa-ur.md | 13-i18n-shifted-fa-ur.md | NEEDS_CLARIFICATION |
| 14 | 14-i18n-placeholders-plurals.md | 14-i18n-placeholders-plurals.md | DRAFT_ISSUE — boundary-test coverage only |
| 15 | 15-i18n-brand-names.md | 15-i18n-brand-names.md | DRAFT_ISSUE |
| 16 | 16-i18n-coverage-rtl.md | 16-i18n-coverage-rtl.md | DRAFT_ISSUE |
| 17 | 17-english-byte-formatting.md | 17-english-byte-formatting.md | ALREADY_IMPLEMENTED |
| 18 | 18-bounded-memory-encryption.md | 18-bounded-memory-encryption.md | ALREADY_TRACKED |

All 18 source rows have one evidence-backed primary disposition; source 01 retains its explicitly split direct-file/extractor scope. This is the authoritative outcome map. The detailed evidence ledger below provides supporting code, test, release and issue/PR references.

**Prepared by ChatGPT (OpenAI).**


## Detailed evidence and issue/PR overlap ledger

The following entries provide supporting evidence for the authoritative source map above; they do not create additional primary outcomes.

| 06 | `Community-2026-11-24/06-upload-concurrency.md` (blob `a67dfcf14b8a06a2f39ef5e6602aebdc0b9c2133`) | `backend/services/file/service.go`; `upload_control.go`; `upload_concurrency_test.go`; `SettingsWindow.svelte`; `settings-store.ts`; issue #73; PRs #75/#113/#137/#163; v2.4.0 | DRAFT_ISSUE | Existing bounded shared semaphore; no user-facing persisted setting found |

| 07 | `Community-2026-11-24/07-rate-limits.md` (blob `a9420647ad9fd32cc9dbaec998c948b8316943b4`) | `backend/tgclient/write_coordinator.go`; `gotd.go`; `floodwait_retry.go`; `sync/sync.go`; `backfill/backfill.go`; issue #73; PRs #75/#156/#219; `services/file/import.go` | DRAFT_ISSUE | Per-Gotd write cooldown exists; read-side retry paths remain separate; account-wide multi-instance boundary not proven. |

| 08 | Community-2026-11-24/08-multiple-instances.md (blob 4eeedfc7943a67a00627a3486fa13722d2a2eb32) | backend/processlock/lock.go (d48fcb6740bc905939b8bdbd01488011a0997c80); lock_windows.go (66537a8df9e24e0d8965265fc5dbe0f3f44923ca); lock_test.go (36ad78b6d21a288c91d2fe873c0fa862abfcbabe); backend/datadir/datadir.go (70d01f328a0f927bb18219e0cff11923f0b48d27); datadir_test.go (59e19328e721a5708cc6923b80275d8b54ed7397); backend/auth/auth.go (4f149f184888ae13063149488cb35d01ceb582cd); runtime-and-platforms.md (f3833c9601738d5b8fc4e9e250cb7593475f8744) | ALREADY_IMPLEMENTED | One backend per user data directory; Windows exclusive guard lock, separate per-user config/cache roots; no first-class multi-profile mode. |
| 09 | Community-2026-11-24/09-windows-streaming-qa.md (blob 934f06106f48b6f95487c9ec2e06ddc7653d756a) | docs/architecture/media-streaming.md (4fda31746a1e3c259e983d0c1e42a6c82e6a7b94); frontend/src/modules/video/player-adapters.ts (875f040a79b09c3095c9d6b8fb0b2ec69d321dfe); frontend/e2e/video.spec.ts (644c80bd601297ba9020cd34421cf4e6d033edf9); backend/media/server_test.go (f7e74994710cf6f8e26b8ad86b79fa9f1d682755); backend/media/range_reader_window_test.go (e102f796d9fcff298d20662c154c26206f11b82b); backend/media/range_reader.go (7fa92862f663c940d6e02ca47d53ed7193c0bff4); issue #193; issue #70; PR #196; PR #217 | NEEDS_CLARIFICATION | Existing range and shared-drive browser contracts exist, but no real Windows WebView2/mpv codec matrix or reproducible failure. |
| 10 | `Community-2026-11-24/10-winui3-evaluation.md` (blob `6a22fd5a7175940c4de3cb98be0bd0b45f2b5812`) | `AGENTS.md`; `CONTRIBUTING.md`; `TESTING.md`; `docs/architecture/README.md`; `frontend/package.json`; README; main HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48`; targeted issue/PR searches | NEEDS_CLARIFICATION | No candidate source URL/branch/commit; current Wails/Svelte frontend and shared Go backend verified; implementation cannot be reviewed until identified. Latest stable release v2.4.0 predates current HEAD. |
| 12 | `Community-2026-11-24/12-i18n-contextual-translations.md` (blob `a737c19b646231126670cdeadf0e6fb880459bb2`) | PR #203 and review comment #7251657724; issue #169; current `frontend/src/ui/i18n/catalogs/desktop/{de,es,fa,hi,nl,ru,tr,ur,zh-CN,zh-TW}.json`; `frontend/src/ui/i18n/desktop-copy.test.ts` (blob `10a6efc972a5004729cfebb0a0996481e3625aa6`); `frontend/src/ui/i18n/desktop-count-copy.ts`; main HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48`; targeted issue/PR searches | DRAFT_ISSUE | Cited mistranslations corrected in sampled catalogs; tests cover placeholders/brands, selected actions/security copy, plurals and 56 connector cases, but complete semantic assertions and qualified-speaker provenance remain missing. Release v2.4.0 predates current HEAD. |

**Prepared by ChatGPT (OpenAI).**

| 13 | `Community-2026-11-24/13-i18n-shifted-fa-ur.md` (blob `7faab3f7829b01f4cd225d25057dbeb2f96eda80`) | Persian/Urdu desktop catalogs (`fa.json` blob `cf854574605c29e1bbcc77c41e211c71b34ecfa9`; `ur.json` blob `79643448591980d804c5c705f370d640990a681c`); `desktop-copy.test.ts` blob `10a6efc972a5004729cfebb0a0996481e3625aa6`; PR #203/review #7251657724; issue #169; master HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` | NEEDS_CLARIFICATION | Cited samples now map to correct values; structural key/placeholder checks exist, but full semantic catalog audit and qualified-speaker sign-off are not evidenced. |


| 14 | `Community-2026-11-24/14-i18n-placeholders-plurals.md` (blob `1f29036228fc681e249073c842064d7ba9477832`) | `desktop-copy.test.ts` `10a6efc972a5004729cfebb0a0996481e3625aa6`; `desktop-count-copy.ts` `686b694875ed15a9b2d42aac4e3abfca98a22f95`; plural modules; master HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48`; PR #203 merged; v2.4.0 | DRAFT_ISSUE | Runtime behavior and reported examples implemented; issue limited to untested plural/pagination boundaries and exact semantic connector fixtures. See 14-i18n-placeholders-plurals.md |


| 15 | `Community-2026-11-24/15-i18n-brand-names.md` (blob `eedbf458bd0bab4298a81b03c81c53123f2e542b`) | All 24 desktop locale catalogs (see 15-i18n-brand-names.md); `desktop-copy.test.ts` blob `10a6efc972a5004729cfebb0a0996481e3625aa6`; PR #203 merged commit `ae98157108329b9b03a5f8754d3af3b20c21471b`; issue #169 closed; master HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48`; v2.4.0 | DRAFT_ISSUE | All 24 current catalogs preserve canonical translated values; current case-sensitive test skips legacy source key `Could not eject Tdrive`, leaving a narrow regression gap. See 15-i18n-brand-names.md |


| 16 | `Community-2026-11-24/16-i18n-coverage-rtl.md` (blob `4cdf3c3233f3cfa8e905613791cde7858b83b2bb`) | `context-menu.ts` `9fe889d3aec1c926205746f033658c4f8fdcf4d4`; `context-menu.dom.test.ts` `97454a40f1abf7e5e71260c5e0d01f64d3a3581b`; `errors.ts` `d21f966e9b84a3aca070de797b97be488279c3c8`; `errors.test.ts` `b20026b721634b00706a6a0f8f2d083146b9908f`; `AppRoot.svelte` `4abcd1fda7f05dfde8df49dc60f43cde74053333`; `AppRoot.dom.test.ts` `7e5815a78f5989c124d5db39020299dd5b54612e`; `files.css` `a684e549a2dbaaf741d8bb4ab6a80d6d742be9cd`; `ChannelView.svelte` `4e6e2981f479d7588922f33182d56be1db08e2ca`; master HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` | DRAFT_ISSUE | Context/error localization and beta labeling implemented; AppRoot sets locale dir. Physical left/right CSS and absent AppRoot RTL visual/layout tests remain. See 16-i18n-coverage-rtl.md |


| 17 | `Community-2026-11-24/17-english-byte-formatting.md` (blob `77ade3a6fe8f0f53f55cefb07c70770139518f38`) | `utils.ts` `d24b6d01d7c1881c21a25a874b9aad158c1636aa`; `utils.test.ts` `23e35ccb2c068f8c4bbbbf2bc3786312563d7edb`; `row-meta.ts` `8e9753432c36086c269c2d8bd90ba123cf147fb1`; `trash-view.ts` `030d40af73eff174381b3b9c5230dad33af92928`; `transfer-view.ts` `5688e59d8d471eb42d7500fe911c5aba0db18b0e`; `ActivityDetails.svelte` `47d01839447d40d45a8c19be486228653b584b23`; `AppShell.svelte` `d294c5aa490f04e8522c735e9efeecefeb20bdab`; master HEAD `228e94842dc49b5754381ebd92a13f5a315a3d48` | ALREADY_IMPLEMENTED | `formatBytes` uses `useGrouping:false` for locale output; unit test checks exact 1010 MB English output with and without `en`. Named surfaces share helper. Optional non-English/integration coverage remains a non-blocking note. See 17-english-byte-formatting.md |


| 18 | `Community-2026-11-24/18-bounded-memory-encryption.md` (blob `77ade3a6fe8f0f53f55cefb07c70770139518f38`) | Upstream `crypto/stream.go` `ec17605c1a927fb00139d7be0656d7439a3f9292`; `crypto/stream_test.go` `5786315cb776f9356acc8ef952902510c29d10ed`; `services/file/service.go` `b5daf9981f221002cc0cfafe62aac981409abf36`; `services/file/upload.go` `6d54773a938039722a07217d1431ab76661ce12b`; upstream issue #206 OPEN; upstream PR #217 CLOSED unmerged; upstream PR #220 OPEN at head `fffaf4b61478811222048ba5cf700e3bfdf779bf` (direct-link import stages downloads then reuses upload flow); fork PR #2 OPEN and PR #4 OPEN at head `f5be48ef62bdcb4ee7858ca54431c932405bbdd0`; fork `datadir/staging.go` `bebb692ea533718bf61e723e7279e6b831666368`; `datadir/writepaths_test.go` `f8d3e7371962d4cd8f26309467a59fc340f18591` | ALREADY_TRACKED | TDE1 already streams with a 64 KiB buffer; current multipart retry stages seekable parts. Upstream #206 and fork PR #2/#4 already cover cache path, large temp folder and write-path diagnostics. PR #4 follow-up: staging-only setting does not redirect multipart part staging unless cache override is configured. See 18-bounded-memory-encryption.md |


## New follow-up proposal (not part of source IDs 01–18)

| Follow-up ID | Draft file | Current state | Evidence and overlap |
|---|---|---|---|
| 19 | [19-android-cache-management.md](19-android-cache-management.md) | DRAFT_ISSUE (provisional) | Current mainline has a bounded 256 MiB mobile gallery-thumbnail cache, `GetGalleryStorage` and `ClearGalleryCache` APIs; the tested app surface does not expose the corresponding labels/actions. #206 cache-location scope is excluded; #148 is symptom history only; #221 remains a separate open listing bug. |

This follow-up is outside the original 18-source traceability table and does not alter its counts or dispositions. Upstream remains READ-ONLY.


## Current-mainline revalidation — 2 January 2027 04:36 IST

- Upstream master HEAD: f19db35b46a069cda3310ab1f42b994e4c393bd3; stable v2.4.0 remains latest release.
- Source 02 changed from DRAFT_ISSUE to ALREADY_TRACKED because open PR #232 directly covers the Android in-app GitHub updater. Source 06 remains a user-preference-only draft after PRs #223/#228. Source 07 remains a narrowed rate-limit coordination draft after PRs #223/#228/#231. Source 18 remains tracked by #206 and fork PR #2/#4; no physical SSD write benchmark exists.
- The original 18 source map remains exactly 18 rows; source 19 remains a separate follow-up and does not change original counts.
- Prepared by ChatGPT (OpenAI).
