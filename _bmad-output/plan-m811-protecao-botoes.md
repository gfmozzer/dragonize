---
title: 'M811 preserve unedited button assignments'
type: bugfix
ticket: ''
created: '2026-12-07'
status: built
baseline_revision: '4ed201ae31f8c3bb6eceb3940cbc75efec3c093c'
route: full
route_source: auto
risk: high
review: quick
review_source: pinned
lenses_ran: [quick]
review_loop_iteration: 0
context: []
---

<frozen-after-approval reason="user explicitly requested implementation">

## Intent

**Problem:** Applying a changed M811 button currently converts the whole selected local profile and may overwrite unrelated live settings and buttons.

**Approach:** Apply only explicitly configured buttons against a fresh device snapshot; retain local profiles and other mouse settings, with read-back verification and clear failure handling. Preserve the existing ability to edit and save the user's local profiles deliberately.

**Success signal:** Offline tests show editing side buttons 6 and 8 changes only slots 14 and 16 in a snapshot even when unrelated local profile entries and hardware differ.

## Boundaries & Constraints

**Always:** Keep each profile's pending edits separate; preserve unchanged on-device matrix bytes and general block; validate only intended writes and keep at least one click in the resulting hardware mapping; retain pending changes after failure; verify the complete matrix and surface errors; preserve existing local profiles and unsupported actions; retain other models' behavior.

**Never:** Access or write the physical mouse or change existing local profiles during development or tests; apply stale or ambiguous legacy values silently; start services or change desktop pointer settings for button-only operations.

## I/O & Edge-Case Matrix

| Scenario | State | Expected behavior | Error handling |
|---|---|---|---|
| Select a function | Same value as local but differs on device | Treat explicit selection as pending and apply that slot | Validate function before write |
| Apply button edits | Multiple edited slots; other local fields differ | Fresh hardware snapshot with only edited slots changed | Verify full matrix; preserve pending edits on failure |
| Switch profile | Pending edits in several local profiles | Apply only selected profile's explicitly edited buttons | Preserve pending edits for others |
| Invalid/legacy selected | Unsupported edited value or no remaining primary click | Write nothing | Clear error and keep pending edits |
| No device or failed read/write | Saved local data exists | Preserve local profiles and device's unmodified settings | Do not claim success; retain pending edits |
| Explicit non-button edit | User changes DPI, polling, or pointer settings | Retain existing supported editing functionality without accidentally applying stale unrelated local values | Separate intent from button edits; report errors |
| Load or restore profile | User deliberately requests a whole profile | Preserve explicit action semantics without silently writing old ambiguous values | Validate intended changes |

</frozen-after-approval>

## Code Map

- `src/ui.rs`: `State`, `set_func`, dialogs, profile selection, Open/Restore, `bottom_action`, `save_all`, `spawn_apply` and completion processing. Track intent before local saving; a function chosen identical to local data can still differ from device. Avoid rewriting unrelated local files.
- `src/device.rs`: `apply_profiles`, `profile_to_device_with`, `write_config`, `live_image`, and `exclusive`; fresh-read merge by explicitly selected slots, keep full-image verification and reset handling; daemon callers need safe explicitly defined behavior.
- `src/sino.rs`: `validate_m811_profile`, encode and `verify_m811_matrix`; validate edited values rather than unrelated ambiguous legacy slots; verify click after merge.
- `src/daemon.rs`: background profile switching must not reintroduce automatic writes of every old local assignment for M811.
- `src/ui.rs` and `src/device.rs` tests: simulate all conditions without hardware and use isolated temporary files only.

## Tasks & Acceptance

**Execution:**
- [x] `src/ui.rs` — track edits independently by profile, preserve intent across saves, failed applies and profile switches, with appropriate Open/Restore behavior and no unrelated local file writes.
- [x] `src/device.rs`, `src/sino.rs`, `src/daemon.rs` — merge explicit changes into a fresh hardware image, constrain validation, preserve other fields and click safety, keep hardware verification and avoid unintended background/pointer updates.
- [x] Tests — cover partial writes, per-profile state, repeated selections, failure/retry, unsupported and ambiguous slots, unrelated configuration preservation and other models.

**Acceptance Criteria:**
- WHEN only buttons are changed, Applying preserves all other hardware matrix bytes and general settings and verifies the resulting matrix.
- WHEN an application or validation fails, pending changes remain retryable and an error is shown.
- WHEN unrelated local files exist, they are not rewritten merely because an M811 button is applied.
- WHEN non-button settings are explicitly edited, those supported changes remain available without applying stale unrelated values.

## Implementation Notes

Button edits are merged with the live matrix; unchanged profiles and macros are not rewritten. The daemon does not automatically apply stored M811 profiles. Complete offline suite: 117 passed. User hardware was not written during development. The normal executable was built locally.

Known limitations: changing the enabled DPI stages is rejected, and editing DPI is rejected if fewer than five hardware stages are reported because compacted indices cannot be mapped safely. Whole-profile application on X11 is rejected because scroll cannot be applied per device; the recovery dialog retains button intent. `--device-apply` explicitly reports that no M811 changes were applied. Hardware behavior of the new normal build has not been tested.

## Plan Change Log

## Review Triage Log

- **high, patched:** A click in an unmapped matrix slot could defeat the physical-click guard; only mapped buttons are now checked.
- **high, patched:** Explicit non-button selections equal to saved values were missed; user intent is tracked independently.
- **high, patched:** Live DPI changes looked like user edits; live updates no longer create or replace pending intent.
- **medium, patched:** An unchanged unknown raw assignment prevented full-profile application; raw bytes matching the live snapshot are preserved.
- **medium, patched:** Other models lost their previous offline Apply status; their prior behavior was restored.
- **high, patched:** Compacted DPI stages caused incorrect read-back comparisons and could lose values; M811 verification uses its wire representation and ambiguous partial edits are rejected before writes.
- **high, patched:** The merged hardware profile could have no enabled DPI stage; this is validated before writing.
- **medium, patched with limitation:** Whole-profile application could silently ignore X11 scrolling; it is rejected with an explicit recovery path instead.
- **medium, patched with limitation:** `--device-apply` could claim success without changes; M811 reports that no changes were applied.
- **high, patched:** Unsupported pending general settings could prevent later button edits; the user can discard those settings while retaining button intent.
- **medium, patched:** BY24G read-back normalization affected unrelated models; normalization is confined to M811.
- **high, patched with limitation:** Local DPI stage identities could be mistaken for compacted hardware indices; unsafe DPI edits are rejected when fewer than five stages are reported.
- **medium, deferred:** Changing enabled DPI stages remains unavailable until physical stage identity can be retained without data loss.
- **medium, deferred:** Whole-profile application on X11 remains unavailable until unsupported per-device scroll settings can be represented or excluded explicitly.

## Design Notes

The M811 exposes one live configuration without reliable local profile identity. A local mismatch alone is not an explicit edit. Keep a per-profile pending intent, not a comparison to the last saved local profile; `save_all` currently updates `saved` before applying. Menu activation, keyboard dialogs, import and restore must have explicit consistent semantics. Read and merge current values before encoding and validate a resulting hardware image so a stale local image cannot remove the last click. The normal app auto-starts a daemon; ensure it cannot silently write stale M811 bindings on profile switch. Keep all existing baseline user files untouched throughout development.

## Verification

Run focused tests plus the full offline Rust suite; inspect the diff; compare hashes of existing profile and macro files before and after. No physical device access.
