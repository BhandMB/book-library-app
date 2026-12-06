# Search request race and stale response handling

## Problem
Rapid search input can produce responses out of order, allowing an older result to overwrite the latest query.

## Strategy
Debounce user input where appropriate, cancel superseded requests, and associate each request with a monotonically increasing query generation. Render a response only if it belongs to the current generation and active screen.

## UX states
Distinguish initial loading, refreshing, no results, offline, and recoverable failure. Preserve the last confirmed result only when its query is clearly identified as stale.

## Resource handling
Cancel work when the component or route is disposed. Avoid retry loops and prevent duplicate requests caused by repeated state transitions.

## Tests
Simulate delayed responses arriving in reverse order, rapid typing, clearing the query, route navigation, and network failure.