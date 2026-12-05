# Offline, error, and retry state design

## State model
Represent loading, success, empty, offline, recoverable error, and terminal error distinctly. Preserve the last confirmed data when a refresh fails, while clearly marking it as stale.

## Retry policy
Retry safe reads with bounded backoff and cancellation when the user navigates away. Do not automatically retry writes unless they are protected by an idempotency key and the outcome is known to be safe.

## User feedback
Explain whether the action was completed, failed, or has an unknown outcome. Provide a manual retry action and avoid duplicate-submit behavior while a request is pending.

## Cache boundaries
Do not display one user's private cached data after sign-out or account switch. Clear or partition authenticated caches by user identity.

## Acceptance checks
Simulate airplane mode, intermittent connectivity, timeout after server commit, repeated taps, and recovery after reconnect. Confirm accessible status announcements.