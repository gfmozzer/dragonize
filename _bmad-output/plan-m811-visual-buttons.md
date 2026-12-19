---
title: 'M811 visual button selection'
type: feature
ticket: ''
created: '2026-12-07'
status: built
baseline_revision: '1e8eada9ca1d414a5f2e2c7cb4806ef264dd766b'
route: full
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

**Problem:** The M811's numeric list makes its physical buttons, including the two above the side grid, difficult to identify and configure.

**Approach:** Provide top and side illustrations with clickable physical controls, connected to the existing assignment menu and the selected local profile. The user can select multiple assignments and apply them together using the existing save/apply flow.

**Success signal:** In an offline test, clicking a clearly identifiable button on each view opens the corresponding assignment menu, and editing one button preserves the other bindings.

## Boundaries & Constraints

**Always:** Preserve existing local profiles and mouse settings during development; include the two configurable upper side buttons and all eight numbered side keys; distinguish local edits from the last device snapshot; retain the existing warning for unsupported actions and at least one primary click.

**Never:** Write to the mouse, modify user profile files, claim unconfirmed control positions are verified, or change other models' interface. Do not silently reinterpret existing saved Forward/Back functions.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected behavior | Error handling |
|---|---|---|---|
| Side grid | Click a numbered side key | The matching existing slot's menu opens | Out-of-view or unmapped controls do not act |
| Upper side buttons | Click front or rear upper button | Opens its corresponding configurable slot, not a fixed browser action | Existing profile remains unchanged until edited |
| Top controls | Click a known top button | Opens the corresponding assignment menu | Unverified controls are labeled and kept non-destructive until confirmed |
| Unsupported action | Choose an unimplemented assignment | Existing preflight detects it before applying | Display error identifying the slot |
| Device offline | Open editor with saved local profiles | Both views remain usable offline | No fabricated device state is shown |
| Save | Edit multiple buttons | Existing save/apply flow handles the selected profile together | Failure retains local data and reports verification errors |

</frozen-after-approval>

## Code Map

- `src/ui.rs` — `draw_general`, `button_menu`, `MenuOwner::Button`, `set_func`, scrolling and `ui::tests::H`; reuse current menu and safety checks.
- `src/models_data.rs` — M811 exposes 16 slots without physical image coordinates; generated file, avoid manual edits.
- `src/sino.rs` — the M811 codec maps `11 08` to Forward and `11 10` to Back; passive observation shows the rear upper physical control produces `08` (Back), while the front control produces `10` (Forward). Preserve existing profiles until compatibility is designed.
- `assets/vendor/mice/m811-rgb-pro-m811w.png` — existing M811 asset is a decorative frame, not usable top or side views.
- `assets/strings/*/general.ini` — localized labels for physical views and button descriptions.

## Tasks & Acceptance

**Execution:**
- [x] `src/ui.rs` and visual assets — provide recognizable, accessible top/side views, physical hotspots, focus/hover feedback and localized names; use actual side-number positions and identify the two upper side buttons independently.
- [x] `src/ui.rs` — connect each hotspot to the existing selected-profile assignment menu, preserve scroll/list access and M811 snapshot comparison.
- [x] `src/sino.rs`, `src/model.rs`, `src/ui.rs` — resolve the M811 Forward/Back codec reversal without silently changing the meaning of stored profiles; report any ambiguity and test compatibility before enabling writes.
- [x] `src/ui.rs`, `src/sino.rs` tests — cover hotspot coordinates and slot mapping, menu assignment, selected profile, legacy profiles, unsupported actions, offline rendering and unaffected other models.
- [x] `assets/strings/*/general.ini` — add labels in each supported language.

**Acceptance Criteria:**
- WHEN a user clicks an enabled physical button on either view, the corresponding button menu opens and applies edits to the currently selected local profile.
- WHEN a user opens either view offline or with an unreadable device, the existing profiles remain intact and no reading is presented as current.
- WHEN a user saves, existing validation and read-back behavior remain in force and errors do not claim success.
- WHEN a user opens an existing profile with Forward/Back assignments, its meaning is not silently changed.
- WHEN development and verification run, no mouse write or modification to existing profiles occurs.

## Implementation Notes

Side grid mapping confirmed through prior user-controlled hardware observations: physical keys 1–8 correspond to slots 9–16. Slots 11, 12, 14 and 16 were set and keys 3, 4, 6 and 8 checked physically; hidraw confirmed 6 and 8. Keys 1/2 produced Delete/Enter and keys 5/7 produced Forward/Back, consistent with the previously read slots 9/10/13/15. No further hardware access is needed for this mapping.

## Plan Change Log

## Review Triage Log

- **medium, patched:** Keyboard activation opened a menu that could not be operated with keys, and its first mouse click only armed it. The menu now handles keyboard selection and accepts an immediate mouse click; focused UI tests cover both paths.
- **medium, patched:** The legacy-assignment warning replaced the snapshot status. Both are now displayed independently, alongside the hovered device detail; a focused UI test verifies their coexistence.

## Design Notes

The recorded side controls are configurable, not permanently tied to their current defaults. On the tested cable, the upper front button emitted `0x10` and the upper rear button emitted `0x08`; observed device slots 5 and 4 respectively held `11 10` and `11 08`. Their physical mapping is evidence for the diagram, not permission to change assignments. Keep historical profile assignments intact and flag ambiguous legacy Forward/Back values for explicit reassignment; do not auto-migrate or write them. With the mouse front at the left, the side grid has two rows of four: upper row 2, 4, 6, 8 and lower row 1, 3, 5, 7 from front to back, as confirmed by the user. The user supplied a photograph showing both main buttons, scroll wheel, two center buttons, a rocker-like pair alongside the side grid, and the eight numbered side keys. Use it as a geometry reference, not as a distributable asset unless licensing is clear. The project has no usable top/side asset, so use original schematic drawings or appropriately licensed images, and validate placement before presenting as exact.

## Verification

Run focused UI and protocol unit tests and the full offline suite; render both views using synthetic device data. Test on copied profiles only. Physical mapping and writes require separate user-controlled validation.

New ForwardV2/BackV2 profile tokens distinguish corrected assignments from ambiguous historical values; older Dragonize builds do not recognize those tokens. Avoid saving these profiles with an older installation after using the new format. Existing files were not modified during development.
