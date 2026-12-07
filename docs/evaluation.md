# Engineering Benchmarks & Evaluation Scope / 实证评测与边界

Every number published for **QY Workspace** comes directly from recorded internal isolated tests and verification baselines—never extrapolated across unmeasured environments.

## Summary of Recorded Experiments (`v2.1.0-beta.1` / Baseline `b811c9598aabf5b3`)

| Suite | Model / Environment | Design & Sample Size | Key Measured Results | Honest Boundaries |
| --- | --- | --- | --- | --- |
| **C1/C2 Blinded Cognitive Eval** | `agy 1.5.19` (`gemini-4-hydrogen-medium`), blind-scored by `gemini-4-neon-medium` | 12 development tasks + 8 unseen holdout tasks | Dev score: **`9.42 → 11.58 / 12`**, efficiency **`1.08 → 1.92`**; Unseen holdout: **`7.50 → 12.00 / 12`**; Critical cross-repo violations: **`3 → 0`** | Single-CLI internal benchmark on structured engineering/content tasks |
| **F05 Token Host Calibration** | `agy_cli` on macOS Apple Silicon | 20 isolated real task turns | Measured uncontrollable host overhead **`P50 = 16,577` / `P90 = 20,206` tokens** | Led us to calibrate dynamic safety budgets rather than claim rigid global token ceilings |
| **F06 Physical Seatbelt & Crash Recovery** | Apple Silicon macOS host | Kernel `sandbox-exec` + daemon `SIGKILL` recovery + cross-directory backup restore | Unauthorized cross-project read/write blocked (`Operation not permitted`); `2/2` crash recovery passed; backup restore consistency passed | Platform-specific to macOS `sandbox-exec` |
| **F07 Two-Round Reuse Loop** | Isolated multi-stage projects (`overseas_ai_freelance`, `real_sw_delivery`) | 2 projects × 2 rounds; automated script acting on human approval checkpoints | Rework count **`1 → 0`** in Round 2; Latency **`208.38s → 128.09s`** (Project A score `68 → 90`); Project B score **`76 → 95`** with full `unittest` pass | Simulated project prompts & scripted human approval |
| **P01-R3 Frozen Baseline Verification** | Frozen rev `b811c9598aabf5b3` | `18/18` Python suites + `9/9` Playwright UI suites + full E2E real task (`T1207-133930-5b927e76beec`) | Bidirectional dir isolation (`HTTP 400`), real approval SHA-256 binding, and post-approval retro `notes.md` write verified | Pre-packaging source baseline |
| **R03 Compiled DMG Clean-Boot Check** | Packaged `QY-Workspace-2.1.0-beta.1-arm64.dmg` (mounted & copied clean) | Clean `HOME` first boot + HTTP/API & Cython `.so` binary audit | `0` business `.py` source files, `3/3` generic published employees, `/api/doctor` `source_current=true`, bidirectional `HTTP 400` & project `HTTP 201` passed | Clean single-machine loopback check |

## External Human Usability Testing Status (`A17`)
- **Status:** **`NOT_RUN`** prior to `v2.1.0-beta.1` public beta publication.
- **What this means:** Quantitative reliability and isolation metrics above are thoroughly measured, while independent first-impression usability testing with **5 external unfamiliar users (`A17`)** remains uncompleted and will be gathered openly during the Public Beta via [GitHub Discussions](https://github.com/qy70/qy-workspace/discussions) and [Issues](https://github.com/qy70/qy-workspace/issues).
