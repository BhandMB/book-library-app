# Book app session expiry and private cache isolation

Define handling for expired credentials, refresh failure, revoked sessions, and offline startup. Failed refresh must reach a clear signed-out state rather than an infinite retry loop. Partition private cached data by account and clear it on sign-out, account switch, or authorization failure.

Test expiry on a detail screen, refresh rejection, sign-out during an in-flight request, account switching, offline restart, and back-navigation after logout. Ensure stale responses cannot repopulate private state after session termination.

---

_Documentation note created 2026-12-08. This is review guidance, not a claim that every control is already implemented._
