# Borrowing action feedback and retry safety

## Purpose
Review user feedback for borrow and reserve actions. This document proposes UX and API coordination checks.

## Interaction states
Represent idle, submitting, success, validation failure, conflict, and network failure distinctly. Disable duplicate submission while a request is in flight, but do not treat client-side disabling as the only duplicate-prevention mechanism.

## Retry behavior
If the response is uncertain, explain that the outcome needs checking before the user retries. Where supported, use an idempotency key or refresh the loan state to avoid duplicate actions.

## Accessibility
Announce status changes to assistive technology, preserve keyboard focus, and associate validation messages with the relevant control.

## Test scenarios
Test double-clicks, slow responses, expired sessions, already-borrowed items, lost responses, and successful retries after state refresh.

## Acceptance criteria
The UI communicates the final server-confirmed state and never reports success based only on a click.