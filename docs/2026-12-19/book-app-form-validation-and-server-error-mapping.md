# Form Validation and Server Error Mapping

## Purpose

Define how client-side form validation complements, but never replaces, server-side validation. Map stable API error codes to field-level or form-level messages and provide a safe fallback for unknown errors. Preserve user input after recoverable failures without storing credentials or sensitive fields unnecessarily. Avoid duplicate submissions while a mutation is pending. Test malformed input, server validation errors, network timeouts, unknown error codes, and keyboard accessibility of error summaries.

## Implementation note

This document is engineering guidance, not evidence that the described behaviour is already implemented. Inspect the current code and data model, confirm product and policy assumptions, and add automated acceptance tests before marking the requirement complete.
