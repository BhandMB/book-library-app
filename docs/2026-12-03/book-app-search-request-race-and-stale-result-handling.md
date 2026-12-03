# Book app search request races and stale result handling

## Problem
Fast typing can issue overlapping searches. A slower response for an earlier query may arrive after a newer response and overwrite the correct results.

## Recommended approach
Debounce user input where appropriate and associate each request with a monotonically increasing request key or cancellation signal. Before applying a response, verify it still corresponds to the current query and active screen state. Cancellation is an optimization; response identity checks remain necessary.

## State model
Track query text, loading state, results, error, and the query key represented by visible results. Decide whether old results remain visible while a new query loads, and label that behavior consistently.

## Edge cases
Handle clearing the query, navigating away during a request, rapid filter changes, network retry, and component unmount. A failed latest request must not cause an older successful response to appear as if it matched the current query.

## Acceptance checks
- Query java followed quickly by spring never ends with java results displayed as spring.
- Clearing search prevents a late response from restoring old results.
- A stale error does not replace the current query's successful state.
- Loading indicators reflect the active request only.
- Repeated requests do not create duplicate list entries.

## Observability
Log request duration and outcome without recording unnecessary raw search text.
