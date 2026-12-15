# Circulation Status and Action Availability

## Purpose
Keep book-copy status and available user actions consistent across search results, detail pages, and member workflows.

## State presentation
Distinguish available, reserved, checked out, overdue, lost, and unavailable states only when those states are supported by the API contract. Avoid deriving a definitive state from stale cached data.

## Action rules
- Show checkout only when the current member is eligible and the copy is available.
- Show renew only when the loan is active and renewal rules permit it.
- Show return-related actions only to authorized roles.
- Explain why an action is unavailable when the API provides a safe reason.

## Data freshness
After a successful mutation, refresh or invalidate all affected query caches: item detail, search results, member loans, and dashboard counts. During a pending request, prevent accidental duplicate submissions.

## Error handling
Handle conflict responses by refreshing authoritative state and explaining that another action may have changed availability. Do not optimistically display success before the server confirms it.

## Accessibility
Status must be conveyed by text and not color alone. Keep action labels descriptive and keyboard accessible.