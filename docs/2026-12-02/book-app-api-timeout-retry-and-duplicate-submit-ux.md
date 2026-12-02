# Book App API Timeout, Retry, and Duplicate Submit UX

## Purpose

Give users clear feedback when a request is slow or its outcome is uncertain.

## Request states

Represent idle, submitting, succeeded, failed, and outcome-unknown states distinctly. A timeout does not prove the server failed to process the operation.

## Retry policy

Retry safe reads with bounded backoff and jitter. For mutations, use an idempotency key when supported and reuse the same key for a retry of the same logical action. Never create a new key for an uncertain retry.

## User experience

Prevent accidental repeated clicks while submission is active. If the outcome is unknown, explain that the user should check the resulting resource or safely retry according to the API contract. Preserve form data after recoverable errors.

## Verification scenarios

Simulate a response timeout before commit and after commit, double-click submit, and reconnect after offline mode. Confirm exactly one logical mutation occurs.

## Acceptance criteria

UI states, retry eligibility, idempotency behavior, and user messaging are documented and tested.
