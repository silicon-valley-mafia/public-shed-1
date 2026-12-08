# [Feature] Introduce an optional Advanced Settings page

## Summary

Add a conventional Settings page with an optional **Advanced** section, while keeping the default experience simple for users who do not need technical controls.

The community discussion identified that configuration is currently spread across profile-menu actions (for example, encryption password and theme), and requested a discoverable place for additional desktop preferences.

## Initial scope
- Provide a clear Settings entry point and organize existing preferences rather than duplicating them.
- Add an autostart-at-login preference for supported desktop platforms.
- Provide a place for advanced controls such as upload concurrency and transfer budgets, which should be tracked and implemented in their own focused work items.
- Link to the configurable cache-storage work already tracked upstream in #206 rather than creating a second cache-location implementation.
- Preserve simple defaults; advanced controls should be optional and explain their effect.

## Acceptance criteria
- Users can discover and reach the Settings page without relying on undocumented profile-menu behaviour.
- Existing settings continue to work and have a clear home.
- Platform-specific options are shown only where supported.
- Settings persist safely and have sensible defaults.

## Upstream context
- https://github.com/jeetrex17/TDrive/issues/155 covered an automatic-retry preference and is closed; this issue is about a broader, optional settings surface.
- https://github.com/jeetrex17/TDrive/issues/206 tracks configurable cache and temporary storage.

 
## Second-pass clarification: distinguish the Settings page from advanced preferences

At the time of the conversation, the user said there was no conventional Settings page and asked for one. The user then clarified that the existing profile-avatar dropdown only exposed selected controls such as encryption password/change-password and themes, and that a discoverable Settings page was still wanted.

The maintainer objected that technical controls could make the product complicated for ordinary users and said there were no plans to add them. The user's compromise was an **optional Advanced configuration area**, not forcing technical controls into the default experience.

The specific requests were:
- Start TDrive automatically with the operating system (autostart).
- Configure daily and monthly data-usage limits.
- Configure cache storage locations (already covered by #206 and PR #2; do not duplicate).
- Configure the maximum number of parallel uploads (parallel uploads already exist; #06 is only about setting their cap).

Current-source recheck shows a Settings window and a Settings entry in the account menu now exist in the repository (for example, `frontend/src/ui/settings/SettingsWindow.svelte` and the settings end-to-end test). Therefore, do **not** file a second issue to create another Settings shell. The remaining scope is the requested optional preferences and an appropriate information architecture.

Keep the maintainer's simplicity concern as a design constraint: sensible defaults, no compulsory configuration, short explanations, and advanced controls separated from normal file operations. The user explicitly explained why data limits matter: a large photo backup should pause at the configured daily allowance and resume on the next day.
