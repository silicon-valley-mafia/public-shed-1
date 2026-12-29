# Feature refinement: Choose local-file retention separately for each upload batch

## Summary

Let users choose whether local source files should be retained or deleted after a particular upload batch completes. The choice should be explicit for each batch, with a warning before deletion.

## Community report

On November 21, 2026, Blu requested a per-upload-batch option to delete local files, while emphasizing that retaining a local copy should remain the user's choice. Blu suggested a warning before confirmation.

Source: Telegram export, lines 239–243 (November 21, 10:23–17:01).

## Expected behaviour

When a user prepares an upload batch, provide a clear choice such as:

- Keep local source files (default).
- Delete successfully uploaded local source files after confirmation.

Before deletion, show a warning that identifies the affected batch and explains that deletion is local and may be irreversible.

## Safety requirements

- Never delete source files before the corresponding remote upload is confirmed complete and verified.
- Never delete failed, cancelled, incomplete, or uncertain uploads.
- Preserve local files required for a resumable upload.
- For a batch containing mixed outcomes, delete only individually successful files that the user explicitly selected for deletion.
- Do not silently apply a previous batch's deletion choice to a new batch.
- Clearly distinguish source files from TDrive's temporary upload/cache files.

## Relationship to existing work

[Issue #158 — automatic deleting local files/folders after upload](https://github.com/jeetrex17/TDrive/issues/158) was closed on October 13, 2026. That issue establishes prior work on post-upload deletion, but its description does not establish that a separate keep/delete choice is available for each batch or that a confirmation warning is shown.

Before filing a new upstream issue, verify the current implementation. If #158 already provides the required per-batch control, close this refinement as covered; otherwise file it as a narrowly scoped follow-up.

## Acceptance criteria

1. The retention choice is visible during batch preparation.
2. Keeping files is the safe default.
3. Deletion requires explicit user intent and clear warning.
4. Failed or uncertain uploads never cause source-file deletion.
5. The user can inspect which local files will be deleted before confirming.

## Filing status

**Archive draft / implementation check required.** Do not create a duplicate of #158 without checking the current release first.