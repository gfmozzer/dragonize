---
title: 'M811 profile and lighting status'
type: feature
ticket: ''
created: '2026-12-07'
status: built
baseline_revision: '8ee569ec7d8869f9934d666a4ad7bc87fb8f96e0'
route: oneshot
route_source: auto
risk: medium
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="human-owned intent">

## Intent

Show the M811 device snapshot and its differences from local profiles, and display verified available lighting data read-only. Preserve local profiles, keep unsupported lighting writes disabled, and never change hardware settings during interface development.

</frozen-after-approval>

## Implementation Notes

Implemented localized snapshot comparisons and read-only lighting. Offline suite: 96 passed. Preview rendered offline. On 2026-12-07, the user authorized a wired test of slots 11, 12, 14, and 16. Before: `21 00 20 00`, `21 00 21 00`, `21 00 23 00`, `21 00 25 00`; after: `21 01 06 00`, `21 01 19 00`, `22 40 00 00`, `22 10 00 00`. Two read-backs matched the full 20-slot intended matrix and the general block stayed identical. The user confirmed Copy/Paste worked; Volume Up, Mute and the existing Back button did not. No further hardware writes were performed. Effect code 1, raw parameter 0x12; DPI colors FF0000, 0000FF, 00FFFF, 80FF00, FF9B00. Local profile and macro hashes were unchanged.

## Plan Change Log

## Review Triage Log

Independent inspection found no actionable regression. Lighting and button comparison use a last-read snapshot; hardware media behavior remains unverified despite read-back.

## Verification

Run offline unit tests and check the diff.
