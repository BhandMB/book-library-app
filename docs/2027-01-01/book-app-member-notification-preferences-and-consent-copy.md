# Member Notification Preferences and Consent Copy

> Proposed design and review guidance. This document is not evidence that the capability is already implemented.

## Purpose

Capture a practical review baseline for library notification settings UX.

## Recommended rules

- Explain each notification category and channel in plain language.
- Reflect saved server preferences after refresh rather than relying only on local state.
- Make opt-in and opt-out controls keyboard accessible and clearly labelled.
- Show a clear save result and preserve selections when a recoverable request fails.

## Review workflow

1. Inspect the current implementation and identify the responsible UI, service, persistence, or device boundary.
2. Specify expected success, failure, retry, and recovery behavior.
3. Check authorization, privacy, and data-integrity requirements before changing state.
4. Add focused tests for important edge cases and update project documentation.
5. Verify the result with reproducible steps and record remaining limitations.

## Acceptance checklist

- [ ] Behavior and state transitions are deterministic.
- [ ] Validation and authorization are applied at the correct boundary.
- [ ] Failures and retries cannot create duplicate or misleading state.
- [ ] Sensitive data is excluded from logs and public examples.
- [ ] Relevant edge cases are covered by automated checks.
- [ ] Documentation reflects verified implementation behavior.

## Verification evidence

When implemented, record relevant test names, representative scenarios, and concise manual verification steps. Until then, treat this document as a proposal and review checklist only.
