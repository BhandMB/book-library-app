# Book app accessibility: keyboard and screen reader review

## Objective
Make core discovery and library workflows usable without a pointer and understandable with assistive technology.

## Review areas
Check semantic headings, landmarks, form labels, button names, focus order, visible focus indicators, dialog focus management, image alternative text, and status announcements for loading or errors.

## Interaction behavior
Every interactive control must be keyboard reachable. Escape should close dismissible dialogs where appropriate, and focus should return to the control that opened the dialog. Do not communicate status through color alone.

## Dynamic content
Announce meaningful search result counts and validation errors without overwhelming users with repeated updates. Ensure loading indicators and empty states have accessible names or text.

## Acceptance checks
- Main book search and borrowing flows work using keyboard only.
- Dialog focus is trapped and restored appropriately.
- Form errors are associated with their fields.
- Images have useful alternative text or are marked decorative.
- Automated checks are supplemented by manual keyboard and screen-reader review.
