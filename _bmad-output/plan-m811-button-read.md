---
title: 'Read M811 PRO button matrix'
type: bugfix
ticket: ''
created: '2026-12-04'
status: built
baseline_revision: '3341c07af239bf18bf1a795f83413ebc033742d9'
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

**Problem:** The M811 PRO button matrix is replaced with defaults, obscuring saved bindings.

**Approach:** Read and validate the actual M811 PRO matrix and preserve local profiles on failures. Do not access hardware or change existing user configuration during development. Preserve other models' behavior.

</frozen-after-approval>

## Implementation Notes

One-shot: validate the M811 settings and matrix reports, preserve all local profiles and macros, and expose the device snapshot through the existing dump. The cable command remains unverified on hardware. Six sino protocol tests passed; hardware and saved configurations were not accessed.

## Plan Change Log

## Review Triage Log

- Patched: avoid five redundant reads and reject truncated or mismatched settings blocks.
- Patched: preserve every local profile because the device cannot identify the local profile corresponding to its live state.
- Limitation: the UI shows local profiles; the hardware snapshot is available in the device dump, without a comparison indicator.

## Verification

Run focused protocol and profile tests without hardware and inspect the changes.
