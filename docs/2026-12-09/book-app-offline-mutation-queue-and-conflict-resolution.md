# Book app offline mutation queue and conflict resolution

## Queue contract
If offline writes are supported, persist a minimal operation record with account scope, operation ID, creation time, and retry state. Do not queue actions that cannot be safely replayed. Expire or discard private queued operations on sign-out according to the account-isolation policy.

## Conflict handling
Use server versions or ETags where available. When the server has changed since the client edit, present a conflict state rather than silently overwriting either version. Define retry limits and backoff for transient failures.

## Tests
Cover duplicate replay, account switching, expired sessions, app restart, server-side deletion, version conflicts, and network loss during synchronization. Confirm a stale queue cannot apply to another user's account.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
