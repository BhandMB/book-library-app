# Book app deep-link validation and authenticated navigation

## Route contract
Allowlist supported deep-link schemes, hosts, and route patterns. Validate identifiers and reject malformed or unexpected destinations. Never accept arbitrary redirect URLs from untrusted parameters.

## Authentication behavior
For protected destinations, preserve only a validated internal route while authentication completes. After sign-in, re-check authorization before loading the target resource. If access is denied or the resource is missing, show a safe destination without exposing private metadata.

## Verification
Test malformed links, encoded traversal strings, external redirect attempts, expired sessions, unauthorized resource IDs, and repeated link activation. Confirm navigation state is cleared appropriately on sign-out.

---

_Documentation note created 2026-12-09. This is review guidance and does not claim every control is already implemented._
