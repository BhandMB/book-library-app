# Book Library App Cache Invalidation and Stale Data Policy

## Purpose

Define how the client handles cached book details and catalog results after mutations or external updates. This policy is a design reference, not a statement of current cache behavior.

## Data classification

Separate relatively stable reference data from mutable book details, availability, user-specific lists, and authentication-dependent responses. Do not cache private responses in shared or persistent storage without an explicit security review.

## Invalidation rules

- After create or edit, invalidate affected detail and list queries.
- After delete, remove the detail entry and refresh lists and counts.
- After category or author changes, invalidate all affected filter results.
- After sign-out, clear user-specific cached data.
- Respect server cache headers and ETags where supported.

## Stale response protection

Associate requests with the current query state. Ignore responses that arrive after the user has changed filters or navigated away. Avoid allowing a slower, older request to replace a newer result.

## Failure behavior

When refresh fails, distinguish cached data from confirmed current data. Provide a retry action and a clear stale/offline indicator where appropriate. Do not silently display stale availability as current.

## Verification scenarios

- Edit a book and return to a previously cached list.
- Delete a book while its detail page is cached.
- Change filters quickly and return responses out of order.
- Sign out and sign in as another user on the same device.
- Simulate offline mode followed by reconnection.

## Acceptance criteria

Cache keys include all relevant query and user scope, invalidation is documented per mutation, and tests cover stale response races and cross-session data isolation.
