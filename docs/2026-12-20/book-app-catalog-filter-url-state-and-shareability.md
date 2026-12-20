# Catalog Filter URL State and Shareability

## Purpose

Specify which catalog filters and sort options should be represented in the URL. Parse query parameters defensively, validate allowed values, and provide stable defaults for missing or invalid values. Ensure browser back and forward restore the visible result state. Do not place personal or sensitive data in URLs. Test copied links, invalid query parameters, reset behaviour, pagination changes, and responsive layouts.

## Implementation note

This document records engineering requirements and review guidance; it does not claim that the described behaviour is already implemented. Verify the current repository code and data model, confirm policy assumptions, and add automated acceptance tests before marking the requirement complete.
