# Session Expiry and Unsaved Form Recovery

## Purpose

Define user-facing behaviour when an authenticated session expires during a form workflow. Detect authorization expiry distinctly from network failures, preserve non-sensitive draft fields where safe, and never persist passwords or tokens in local draft storage. Explain that the user must sign in again before retrying a protected action. Avoid automatically replaying non-idempotent mutations after reauthentication. Test expiry during editing, expiry during submission, refresh, multiple tabs, and explicit logout. Confirm the authentication architecture and data sensitivity before choosing a persistence mechanism.

## Review guidance

Treat this document as engineering guidance until the repository implementation has been inspected and the requirements have been accepted. Record unresolved assumptions, assign an owner for policy decisions, and convert the applicable scenarios into automated tests before claiming the behaviour is implemented.
