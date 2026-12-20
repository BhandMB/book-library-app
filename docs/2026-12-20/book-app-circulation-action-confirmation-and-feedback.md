# Circulation Action Confirmation and Feedback

## Purpose

Define clear confirmation and feedback for checkout, return, and reservation actions. Disable duplicate submission while a request is pending and distinguish success, validation failure, permission denial, and uncertain network outcome. Do not automatically repeat a non-idempotent action after a timeout unless the API supports safe idempotency. Keep focus and screen-reader announcements usable after state changes. Test repeated clicks, slow responses, stale item status, and recoverable errors.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
