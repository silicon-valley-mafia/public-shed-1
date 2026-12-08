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
