# API timeout, retry, and duplicate-submit UX

## State model
Represent idle, submitting, succeeded, failed, and outcome-unknown states separately. A timeout does not prove that a server-side write failed.

## Write safety
Disable or guard repeated submission while a request is pending. For retryable writes, use an idempotency key supported by the API. If the outcome is unknown, query operation status or safely retry with the same key.

## Read behavior
Use bounded retries for transient safe reads, with backoff and cancellation when the screen changes. Do not retry validation or authorization failures automatically.

## Messaging
Tell users whether the action completed, failed, or needs status confirmation. Preserve form data where safe and avoid implying success before server confirmation.

## Tests
Simulate timeout before request receipt, timeout after commit, repeated taps, offline recovery, and navigation while a request is pending.