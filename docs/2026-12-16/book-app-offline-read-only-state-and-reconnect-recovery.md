# Offline Read-Only State and Reconnect Recovery

## Goal
Keep useful catalogue information available during network interruptions without presenting stale data as current or accepting unsafe offline mutations.

## Offline behavior
Clearly indicate when data is cached and when it was last refreshed. Permit read-only browsing only for data already stored locally and appropriate for the signed-in user. Do not cache credentials or sensitive circulation details unnecessarily.

## Reconnection
On reconnect, refresh authoritative catalogue and account state. Do not automatically replay checkout, return, reservation, or renewal actions unless the API has a deliberate idempotent offline-command design.

## Conflict handling
If cached data differs from server state, prefer the server and explain the updated availability. Clear user-specific cached data on logout or account switch.

## Acceptance criteria
- Offline mode is visibly identified.
- Mutating actions are safely unavailable when disconnected.
- Reconnection refreshes stale data.
- Logout removes protected cached content.
- Last-updated timestamps are clear and timezone-safe.