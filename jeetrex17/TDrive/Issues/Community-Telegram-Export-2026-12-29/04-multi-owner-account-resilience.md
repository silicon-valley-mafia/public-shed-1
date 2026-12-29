# Feature request: Support multiple owner accounts for storage resilience

## Summary

Explore a multi-owner model so that users can protect access to their stored files if one Telegram owner account becomes unavailable.

## Community report

On November 21, 2026, Saiful Islam Saim suggested “multiple owner to save files from account ban.”

Source: Telegram export, lines 249–252 (November 21, 21:47).

The message is brief and does not define the intended ownership, replication, migration, or recovery model. This document records the request without assuming those details.

## Product questions

- Does “multiple owner” mean multiple Telegram accounts can own separate storage destinations, or that a drive can be associated with more than one owner?
- Should files be replicated, migrated, or simply made discoverable from another authorized account?
- What happens to shared-drive membership and permissions when one owner account is disabled or lost?
- How should encryption keys, metadata, and recovery credentials be handled?
- What user consent is required before data is copied or moved between accounts?

## Safety and platform constraints

This must be designed for account resilience and legitimate recovery, not as a mechanism to bypass Telegram rate limits, account restrictions, or enforcement. Each account must observe the platform's applicable limits and policies. The UI must not imply that distributing traffic across accounts makes a prohibited transfer safe.

## Acceptance criteria

1. The supported ownership and recovery model is explicit.
2. Users can understand which account owns each stored item.
3. A lost or unavailable owner does not silently destroy access to otherwise recoverable data.
4. Cross-account copying or migration requires explicit authorization and preserves integrity.
5. Encryption and access control are preserved.
6. Rate-limit and account restrictions remain enforced per applicable Telegram rules.

## Filing status

**Needs maintainer clarification before an upstream issue is filed.** The community suggestion is valid to record, but its intended semantics are not yet specific enough for an implementation-ready issue.