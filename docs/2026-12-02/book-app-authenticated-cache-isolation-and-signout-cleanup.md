# Book App Authenticated Cache Isolation and Sign-Out Cleanup

## Purpose

Prevent user-specific book data from appearing after account switching or sign-out.

## Cache scope

Include authenticated user identity and relevant authorization scope in private cache keys. Do not reuse private responses across users or store them in a shared cache without explicit controls.

## Sign-out sequence

Clear access and refresh credentials, user-specific query caches, persisted drafts, and private downloaded data according to policy. Cancel in-flight requests where possible and ignore late responses from the previous session.

## Account switching

On a new login, initialize a fresh user scope before loading private data. Ensure stale responses cannot repopulate the prior user's cache after cleanup.

## Verification scenarios

Sign out while requests are pending, sign in as a second user, navigate browser history, and restore the application after a restart. Confirm no prior account data is visible.

## Acceptance criteria

Cache partitioning, cleanup scope, and late-response handling are documented and tested for account switching and session expiry.
