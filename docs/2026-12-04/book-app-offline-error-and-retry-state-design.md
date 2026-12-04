# Book app offline, error, and retry state design

## Purpose
Separate connectivity failures from empty results, authorization errors, and server-side validation failures.

## State model
Represent initial loading, loaded data, empty results, offline/unavailable, request failure, and retrying as distinct UI states. Preserve safe user input during transient failures.

## Retry rules
Retry only operations that are safe to repeat or protected by idempotency. Use bounded backoff and stop retrying when the user navigates away or the request becomes obsolete. Do not automatically retry authentication failures.

## Data freshness
If cached content is shown offline, label it as potentially stale and avoid presenting cached availability or loan status as authoritative. Revalidate sensitive actions when connectivity returns.

## Acceptance checks
- Offline search does not display a misleading empty state.
- Retry does not duplicate a borrow or return operation.
- Stale responses cannot overwrite newer state.
- User-entered search terms survive a recoverable network failure.
- The UI offers a clear next action for each failure category.
