# Authenticated cache isolation and sign-out cleanup

Private data from one account must never appear in another account's session, including after browser back navigation or offline reload.

Partition private caches by stable authenticated user identity or clear them on identity changes. Do not persist access tokens in general-purpose application caches.

On sign-out, stop protected requests, clear in-memory user state, remove user-scoped cached records, revoke the session where supported, and navigate to a public route. Handle partial sign-out failures safely.

Do not render stale data while another account is loading. Ensure pending responses from the previous account cannot repopulate cleared state.

Test sign-out offline, account switch, browser back, reload, delayed response after sign-out, and shared-device behavior.