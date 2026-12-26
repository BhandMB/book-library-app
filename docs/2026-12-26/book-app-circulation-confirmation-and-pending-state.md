# Circulation Confirmation and Pending States

## Purpose
UX and acceptance guidance, not evidence that these states are implemented.

## Interaction
Show the selected title and action before submission. Confirm consequential actions and explain policy limits. While submitting, prevent duplicate clicks and show progress.

## Outcome handling
Display success only after a confirmed response. On conflict, explain the current state and offer refresh. If a timeout leaves the outcome unknown, re-fetch the resource before inviting a retry.

## Acceptance
Repeated clicks do not duplicate operations. Dialog focus is managed accessibly. Messages distinguish pending, successful, rejected, and unknown outcomes.