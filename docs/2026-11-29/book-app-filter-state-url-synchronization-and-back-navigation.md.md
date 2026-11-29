# Filter state URL synchronization and back navigation

## Expected behavior
Search, sort, and filter state should be shareable and restored by browser navigation without creating confusing history entries.

## Rules
- Serialize only supported, non-sensitive filter values.
- Parse and validate URL parameters before using them.
- Define which user actions create history entries and which replace the current entry.
- Restore the previous result state when navigating back/forward.
- Handle malformed, obsolete, and repeated parameters safely.
- Keep URL state and visible controls synchronized.

## Tests
Apply multiple filters, refresh, copy/share URL, navigate back/forward, clear filters, and open malformed parameters. Verify requests use the same normalized state shown in the UI.
