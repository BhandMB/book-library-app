# Accessible form validation and error focus

## Requirements
Every input has a programmatic label, required-state indication, and clear validation relationship. Errors must be expressed in text and not by color alone.

## Submission behavior
On invalid submission, focus the first invalid field or an accessible error summary with links to affected fields. Preserve valid user input and avoid clearing the form after a server-side validation error.

## Dynamic feedback
Associate inline messages with inputs, announce important updates to assistive technology, and ensure errors are removed or updated when corrected.

## Keyboard behavior
All controls and error-summary links must be keyboard accessible with visible focus. Do not create focus traps outside dialogs.

## Test matrix
Cover keyboard-only use, screen-reader announcements, multiple errors, server validation, repeated submission, and responsive layouts.