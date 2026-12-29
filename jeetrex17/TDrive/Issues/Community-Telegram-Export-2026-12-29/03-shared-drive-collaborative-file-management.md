# Feature request: Allow shared-drive members to organize files uploaded by other members

## Summary

Make shared drives useful for collaboration by defining whether members can move and organize files contributed by other members, rather than restricting those operations to the original uploader.

## Community report

On December 27, 2026, the maintainer reported that they tried to move and organize files uploaded by other users in a shared drive but could not. They described this as a collaboration problem for use cases such as family document drives and group-curated databases.

The maintainer explicitly raised the permission-design question: should every shared-drive member be able to change and move items, or only the user who uploaded each item? The maintainer then leaned toward allowing all members.

Source: Telegram export, lines 671–681 (December 27, 17:03–17:49).

## Expected behaviour

Define and implement a consistent shared-drive permission model for file-management operations, including:

- Move files and folders.
- Rename items.
- Organize contributed files into folders.
- Apply the same policy to files created by other members.
- Handle deletion/trash and restoration according to the chosen permission model.

## Decisions required

The maintainer's last stated preference in the conversation was to allow all members. Before implementation, confirm whether this means:

1. All members may rename and move every item, with delete/restore permissions treated separately; or
2. All members receive the same full management permissions as the drive owner.

The UI should make the effective permissions understandable. Operations should fail safely when a member's Telegram or TDrive role does not authorize the requested change.

## Important distinction

On October 9, 2026, the maintainer clarified that shared drives were read-only when mounted. That statement is about the mounted-drive path. This December 27 request concerns collaboration and file organization in the shared-drive experience; do not silently assume that enabling in-app organization also makes mounted shared drives writable.

Shared-drive encryption is already tracked separately in [#189](https://github.com/jeetrex17/TDrive/issues/189).

## Acceptance criteria

1. The permission model is documented and consistent across all shared-drive members.
2. A permitted member can move/organize another member's file.
3. Unauthorized operations are rejected with a clear explanation.
4. Rename, move, trash, restore, and conflict handling follow the documented role policy.
5. Audit/history metadata preserves who performed each operation.

## Filing status

**Archive draft — no matching upstream issue identified in the checks performed on December 29, 2026.**