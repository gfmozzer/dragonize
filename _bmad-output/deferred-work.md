
- source_plan: `_bmad-output/plan-m811-protecao-botoes.md`
  summary: Support enabling and disabling M811 DPI stages without losing stage identity.
  evidence: BY24G compacts enabled stages; the live response cannot reliably map disabled physical stage positions, so the operation is currently rejected.
- source_plan: `_bmad-output/plan-m811-protecao-botoes.md`
  summary: Support applying complete M811 profiles on X11 without silently ignoring unsupported pointer settings.
  evidence: Per-device scroll speed is unavailable through the current X11 path; whole-profile apply is explicitly rejected and button intent can be recovered.
