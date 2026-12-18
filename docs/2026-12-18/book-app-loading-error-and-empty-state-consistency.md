# Loading, Error, and Empty State Consistency

## Purpose

Define consistent UI states for book search and circulation screens. Distinguish initial loading, background refresh, empty results, recoverable network errors, authentication expiry, and permission denial. Avoid showing stale data as if it were current after a failed refresh. Provide a retry action only when retry is safe and explain when the user must sign in again. Keep layouts stable to reduce visual jumps. Test slow responses, request cancellation, repeated retries, empty search results, and transitions between success and failure.

## Implementation and review note

This document records requirements and review guidance; it does not assert that the described behaviour is already implemented. Inspect the current code, confirm product and policy assumptions, assign an owner for unresolved decisions, and add automated acceptance tests before marking the requirement complete.
