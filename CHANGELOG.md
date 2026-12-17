# Changelog / 更新记录

All notable public repository milestones are documented here with explicit separation between internal R&D dates and public GitHub releases.

## `[Public Beta] v2.2.0-beta.1` — 2026-12-17

[Download the arm64 DMG and SHA256SUMS.txt](https://github.com/qy70/qy-workspace/releases/tag/v2.2.0-beta.1) · [Back up before upgrading / 升级前备份](docs/installation.md#upgrade)

- **Installer** `QY-Workspace-2.2.0-beta.1-arm64.dmg` (27,598,822 bytes, SHA-256 `812b55a1b790d3df35689cfadcac95544b30a22eceb5b84fb12aa655808cc48a`).
- **Home and projects** share the same pending items, including reviews, handoffs, permissions and exceptions. Each item opens its next action.
- **Delivery Center** checks final approval, revision and file digests together. A changed or missing file sends the batch back for review. External sharing requires a separate decision.
- **Workflows** prefer `general_delivery` for new projects when available. Existing projects retain their workflow. Trial runs and dispatch share the same rules for manual checkpoints.
- **Chat** shows preference counts, the requested model and the model reported by the connected tool when available. Refresh the Codex model list from the local client. Enter sends, Shift + Enter inserts a line, and ⌘K opens search.
- **Recovery** separates read-only diagnostics from resuming tasks. Restore checks report file integrity and isolated startup separately.

首页和项目页统一待办，交付中心会核对终审轮次与整批文件。新项目优先采用可用的通用交付流程。主对话可查本轮偏好用量与模型回执，支持刷新 Codex 型号和键盘搜索。深度自检与任务恢复分开执行。

## `[Public Beta] v2.1.0-beta.2` — 2026-12-07T09:20:00Z
- **Installer:** `QY-Workspace-2.1.0-beta.2-arm64.dmg` (`26,388,060` bytes, SHA-256 `a4f1bfca907c7d283ea294a8809a49608ad9f94134f21482c2ed3aec00ea428d`).
- **Dual Cognitive Isolation:** Replaced internal cognitive masters and 17 private R&D skills with newly authored, public-risk-acceptable Public Beta specs (`master_core_compact.md`, `console_system.md`, `midplatform_gemini.md`, empty `user_preferences.md`, and 6 lightweight `public_guides`). Verified `11.50 / 12` vs `11.80 / 12` Private control across 10 blind-scored tasks (`0` critical fails).
- **Workflow & Starter Certification Fixes:** Fixed `general_delivery.json` (`role` vs runtime `agent` separation, `approval_kind: "final_delivery"`, terminal `retro_archive` stage), and bundled real-model-examined & trial-certified portable `_exams/` evidence for all 3 starter roles.
- **Standalone Unified CLI Callback (`qy-hub`):** Generated per-launch executable `$APP_DIR/bin/qy-hub` using `shlex.quote` for spaces and Chinese paths, eliminating `/usr/bin/python3` and missing `hub.py` errors in sandboxed stage handoffs.
- **License & Footprint Hygiene:** Pruned unused `pip`, `setuptools`, and `Tcl/Tk` from bundled CPython (`3.11.18`), and bundled `LICENSE.md`, `THIRD_PARTY_NOTICES.md`, and full upstream `LICENSES/` in both the `.dmg` root and `.app/Contents/Resources/LICENSES/`.

## `[Superseded / Removed] v2.1.0-beta.1` — 2026-12-07T07:15:45Z
- Initial public pre-release on `qy70/qy-workspace` built from frozen internal baseline `b811c9598aabf5b3`.
- Installers removed and superseded by `v2.1.0-beta.2` following the R8/R9 starter-asset isolation and packaging remediation (repository & release history preserved).
