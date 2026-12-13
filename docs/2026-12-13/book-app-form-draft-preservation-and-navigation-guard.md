# Book app form draft preservation and navigation guard

**Date:** 2026-12-13  
**Document type:** Engineering design and review note

## Objective

Specify when unsaved form data should be preserved, discarded, or confirmed before navigation. Cover browser refresh, route changes, successful submission, account switching, and sensitive-field exclusions. Include tests to prevent stale drafts appearing for another user.

## Review checklist

- [ ] Confirm the proposal against the current repository structure and implemented behavior.
- [ ] Identify security, privacy, data-integrity, and operational failure modes.
- [ ] Define automated tests for normal, boundary, failure, and unauthorized cases.
- [ ] Document observability and recovery expectations where relevant.
- [ ] Update implementation status only after code and tests provide evidence.

## Scope note

This document is design guidance. It does not claim that the described capability is already implemented, tested, or deployed.
