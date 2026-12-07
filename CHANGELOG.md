# Changelog / 更新记录

All notable public repository milestones are documented here with explicit separation between internal R&D dates and public GitHub releases.

## `[Public Beta] v2.1.0-beta.2` — 2026-12-07T09:20:00Z
- **Installer:** `QY-Workspace-2.1.0-beta.2-arm64.dmg` (`26,388,060` bytes, SHA-256 `a4f1bfca907c7d283ea294a8809a49608ad9f94134f21482c2ed3aec00ea428d`).
- **Dual Cognitive Isolation:** Replaced internal cognitive masters and 17 private R&D skills with newly authored, public-risk-acceptable Public Beta specs (`master_core_compact.md`, `console_system.md`, `midplatform_gemini.md`, empty `user_preferences.md`, and 6 lightweight `public_guides`). Verified `11.50 / 12` vs `11.80 / 12` Private control across 10 blind-scored tasks (`0` critical fails).
- **Workflow & Starter Certification Fixes:** Fixed `general_delivery.json` (`role` vs runtime `agent` separation, `approval_kind: "final_delivery"`, terminal `retro_archive` stage), and bundled real-model-examined & trial-certified portable `_exams/` evidence for all 3 starter roles.
- **Standalone Unified CLI Callback (`qy-hub`):** Generated per-launch executable `$APP_DIR/bin/qy-hub` using `shlex.quote` for spaces and Chinese paths, eliminating `/usr/bin/python3` and missing `hub.py` errors in sandboxed stage handoffs.
- **License & Footprint Hygiene:** Pruned unused `pip`, `setuptools`, and `Tcl/Tk` from bundled CPython (`3.11.18`), and bundled `LICENSE.md`, `THIRD_PARTY_NOTICES.md`, and full upstream `LICENSES/` in both the `.dmg` root and `.app/Contents/Resources/LICENSES/`.

## `[Superseded / Removed] v2.1.0-beta.1` — 2026-12-07T07:15:45Z
- Initial public pre-release on `qy70/qy-workspace` built from frozen internal baseline `b811c9598aabf5b3`.
- Installers removed and superseded by `v2.1.0-beta.2` following the R8/R9 starter-asset isolation and packaging remediation (repository & release history preserved).
