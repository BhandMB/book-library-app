# Reservation Queue and Hold Expiry UX

## Purpose
Explain reservation status and time-sensitive pickup requirements without misleading members.

## Required states
Represent requested, queued, allocated, ready for pickup, fulfilled, cancelled, and expired only when those states exist in the API. Show queue position only when the server provides a current value.

## Hold information
For an allocated copy, display the pickup deadline with an explicit local date and time. Identify the timezone where ambiguity is possible. Do not calculate expiry independently from a device clock.

## Actions
Allow cancellation only when permitted by the API. Disable duplicate actions while a request is pending. After cancellation or expiry, refresh reservation and item availability data.

## Accessibility
Use descriptive status text, not color alone. Announce important status changes to assistive technology and ensure countdown or deadline information is understandable without rapid visual updates.

## Acceptance checks
- The interface never invents a queue position or deadline.
- Expired holds cannot be presented as ready for pickup.
- Error and conflict responses trigger a refresh of authoritative state.