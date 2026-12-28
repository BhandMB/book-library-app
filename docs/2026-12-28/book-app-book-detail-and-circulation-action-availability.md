# Book Detail and Circulation Action Availability

## Purpose
Describe how a book detail view should communicate available actions. This is UX guidance, not confirmation that the app implements all listed states.

## Detail content
Show title, author, and relevant catalog metadata with clear loading and unavailable states. Keep copy-level availability distinct from title-level information.

## Action rules
Borrow, renew, reserve, and return controls should reflect the latest server-authoritative eligibility and item state. Frontend visibility is a convenience, not an authorization boundary. Explain why an action is unavailable without exposing internal policy notes.

## Stale data
Before a consequential action, refresh or validate the current state. On conflict, show the updated availability and allow a safe retry only after reconciliation.

## Accessibility and tests
Use descriptive action labels, keyboard support, and accessible status messages. Test unavailable copies, expired membership, active reservations, stale detail data, and failed action requests.