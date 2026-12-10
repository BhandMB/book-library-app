# Book app API compatibility and deprecated-field migration

## Compatibility policy
Document minimum supported API versions and how the client behaves when optional fields are absent, new enum values appear, or the server returns an unknown response property. Avoid assuming server and mobile/web clients deploy simultaneously.

## Deprecation lifecycle
Mark deprecated fields clearly, add replacement fields compatibly, measure remaining client usage where telemetry permits, and remove only after the announced support window. Do not log payloads containing personal data merely to measure compatibility.

## Verification
Run contract tests against old and new response fixtures, missing fields, unknown enum values, and server rollback. Confirm the client degrades safely rather than crashing or displaying incorrect private data.

---

_Documentation note created 2026-12-10. This is review guidance and does not claim every control is already implemented._
