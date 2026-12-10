# Book app data export and account deletion consistency

## Export scope
Document which user-owned data can be exported, its format, and the authorization checks applied. Include only the requesting account's records and avoid exposing internal identifiers or another user's shared/private data. Use short-lived download access and an auditable export request.

## Deletion behavior
Define which records are deleted, anonymized, or retained for legitimate operational or legal reasons. Revoke sessions and clear local caches and queued mutations. Ensure deletion jobs are retryable and report completion accurately without claiming removal from backups unless policy supports it.

## Verification
Test cross-account export attempts, expired links, deletion during active sessions, offline cache cleanup, retries after partial failure, and retention exceptions.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
