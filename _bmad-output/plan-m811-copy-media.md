---
title: 'M811 copy paste and media verification'
type: bugfix
ticket: ''
created: '2026-12-07'
status: built
baseline_revision: '2d76dd73bae5f8bd158fa91786c0c9803592303b'
route: oneshot
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent">

## Intent

Implement M811 PRO copy, paste and media bindings, reject unsupported functions and verify button matrix read-back with explicit errors. Test without accessing the mouse or modifying existing profiles.

</frozen-after-approval>

## Implementation Notes

Implemented M811 copy, paste, seven media functions, preflight validation and 20-slot read-back verification, including selected profile handling. Hardware writes were not performed. Full suite: 93 passed before final narrow changes; four M811 tests passed afterwards.

## Plan Change Log

## Review Triage Log

- Patched: reject unknown raw codes when they differ from the device snapshot.
- Patched: report potential partial writes and unknown state on transfer errors.
- Limitation: receiver read-back may reflect cached state when the mouse sleeps; real media behavior remains unverified.

## Verification

Run focused unit tests and inspect the diff; no device commands.
