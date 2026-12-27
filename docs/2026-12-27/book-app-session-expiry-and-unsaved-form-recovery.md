# Session Expiry and Unsaved Form Recovery

## Purpose
Set user-experience expectations when authentication expires during catalog or circulation work. This is design and QA guidance, not evidence that recovery is implemented.

## Behavior
Detect an expired session through the authoritative API response. Explain that authentication is required again without exposing token details. Preserve non-sensitive form input only when safe and appropriate; never persist passwords or authentication secrets.

## Recovery
After reauthentication, revalidate the resource and permissions before resubmitting. If the prior operation may have succeeded, fetch its current state first to avoid duplicate actions. Clear sensitive transient data on logout or account switch.

## Acceptance
Test expiry during form entry, expiry during submission, failed reauthentication, account switching, and browser refresh. Users should understand whether their work was preserved and whether an operation's outcome is known.