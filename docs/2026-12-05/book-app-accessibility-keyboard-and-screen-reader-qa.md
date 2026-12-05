# Accessibility QA: keyboard and screen readers

## Scope
Review navigation, search, book details, loan forms, dialogs, and status messages.

## Keyboard behavior
All interactive controls must be reachable in logical order. Visible focus indicators are required. Dialogs must trap focus while open, close predictably, and return focus to the invoking control. No keyboard trap may occur outside a modal.

## Semantics
Use native buttons and form labels, meaningful headings, accessible names for icon-only controls, and appropriate table/list semantics. Do not communicate status through color alone.

## Dynamic updates
Announce validation errors and important asynchronous results without moving focus unexpectedly. Associate field errors with their inputs.

## Test record
Run keyboard-only navigation and at least one screen-reader pass on supported browsers. Record browser/OS, assistive technology, steps, expected result, actual result, and severity for each defect.