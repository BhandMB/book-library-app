# Catalog Empty, Error, and Loading State Consistency

## Purpose
Set clear UI expectations for catalog data states. This is frontend QA guidance, not proof that all states are implemented.

## State distinctions
- Loading: request is in progress.
- Empty: request succeeded and no matching records exist.
- Error: request failed and results are not known.
- Populated: records are available to display.

Do not display an empty-state message for a network failure.

## Interaction
Preserve the search query and filters when retrying. Avoid duplicate requests from repeated clicks. Announce meaningful status changes accessibly and provide a clear retry action for recoverable errors.

## QA
Test initial load, empty search results, server failure, offline transition, retry success, slow response, and rapid filter changes. Ensure stale responses do not replace results for a newer query.