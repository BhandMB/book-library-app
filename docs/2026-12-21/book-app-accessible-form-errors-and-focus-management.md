# Accessible form errors and focus management

> Status: documentation guidance. This file describes review criteria or proposed behavior; it does not, by itself, prove that the described functionality is implemented.

## Purpose

Set out frontend expectations for field-level errors, error summaries, labels, keyboard navigation, focus placement after failed submission, and screen-reader announcements. Include manual acceptance checks for create and edit forms. This is an accessibility checklist, not a statement that every item is implemented.

## Review checklist

- Confirm the current application behavior and repository evidence before treating any recommendation as implemented.
- Define the responsible role and required authorization for each sensitive action.
- Validate normal, boundary, invalid, and failure scenarios.
- Preserve useful audit context without exposing credentials or unnecessary personal data.
- Record unresolved assumptions and follow-up work explicitly.

## Verification notes

- Review the relevant source code, configuration, and tests before making implementation claims.
- Add or update automated tests when the guidance is adopted.
- Keep this document aligned with the actual API and user interface as they evolve.
