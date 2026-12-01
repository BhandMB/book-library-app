# Book App Form Draft Recovery and Navigation Guard

## Purpose

Prevent accidental loss of user-entered book details when navigation, refresh, or a transient API failure interrupts editing.

## Draft lifecycle

Define when a draft is created, updated, restored, submitted, and cleared. Associate drafts with the correct user and resource. Do not persist sensitive fields unnecessarily.

## Navigation guard

Warn before leaving a form with unsaved changes. Avoid blocking navigation after a successful save or when the form has returned to its initial state. Ensure browser back/forward behavior remains understandable.

## Recovery behavior

Restore a draft only when it matches the expected user, resource, and schema version. Show when data was last saved locally and allow the user to discard it. Handle malformed or expired drafts safely.

## Submission behavior

Prevent duplicate submissions while a request is in flight. On network failure, preserve the draft and explain whether the server outcome is known or uncertain. Use idempotency support for mutations where available.

## Verification scenarios

- Navigate away with changed fields.
- Refresh during editing and restore a valid draft.
- Sign out and sign in as another user.
- Simulate timeout after server commit.
- Successfully save and confirm stale draft is cleared.
- Load an obsolete draft schema and verify safe recovery.

## Acceptance criteria

Draft scope, persistence, expiry, navigation, and uncertain submission behavior are documented and covered by UI tests.
