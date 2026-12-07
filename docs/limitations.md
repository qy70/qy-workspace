# Current Limitations / 当前已知边界与限制

`v2.1.0-beta.1` is an early **Public Beta**. Please review these verified boundaries before adopting it in daily workflows:

1. **macOS Apple Silicon Only (`macOS 13.0+`, `arm64`)**:
   - Intel Macs (`x86_64`), Windows, and Linux are unsupported in this beta.
2. **Ad-Hoc Signed (Not Apple Notarized)**:
   - Distributed without a paid Apple Developer ID certificate. First launch requires **System Settings → Privacy & Security → Open Anyway** ([docs/installation.md](installation.md)).
3. **Bring Your Own AI Tools & Quotas**:
   - At least one supported CLI tool must be installed & signed in locally for real tasks (`agy`, `codex`, `dsh`). WorkBuddy desktop runs via manual handoff (`L1`), and Claude Code / Kimi / GLM currently surface readiness probing (`L0`) rather than automated Seatbelt worker orchestration.
4. **Generic Starter Pack Scope**:
   - Domain-specific third-party lexicons (such as `xhs-note-compliance`) are intentionally omitted from the public beta installer; only generic collaboration roles (`midplatform-director`, `cn-trend-researcher`, `retro-archivist`) and generic workflows (`new_project`, `general_delivery`) are bundled.
5. **External Stranger Validation (`A17`) Not Yet Completed**:
   - Automated engineering, Seatbelt isolation, and end-to-end checks passed on baseline `b811c9598aabf5b3`, while structured testing with 5 external first-time users remains **`NOT_RUN`** prior to beta launch.
6. **Single-User Local Desktop Focus**:
   - Designed for single-machine local collaboration (`127.0.0.1`), not multi-tenant team servers or concurrent remote access.
