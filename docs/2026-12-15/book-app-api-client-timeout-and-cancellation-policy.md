# API Client Timeout and Cancellation Policy

## Objectives
Prevent screens from waiting indefinitely and avoid stale responses overwriting newer user intent.

## Request behavior
Set explicit connection and response timeouts appropriate to each operation. Allow cancellation when a user leaves a screen or changes a search query. Do not retry non-idempotent mutations automatically unless the API supports idempotency keys.

## Search behavior
Debounce rapidly changing query input, cancel superseded requests, and apply only the response associated with the latest query. Preserve the last successful results when a transient request fails, while clearly indicating stale data.

## User feedback
Differentiate timeout, offline, unauthorized, validation, and server errors. Provide a safe retry action where appropriate. Never expose raw stack traces or internal server details.

## Verification
Test slow responses, request cancellation, out-of-order responses, offline transitions, and retry behavior. Confirm loading indicators always resolve to success, empty, or error states.