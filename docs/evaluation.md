# Engineering Benchmarks & Evaluation Scope / 实证评测与边界

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/architecture/benchmarks-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/architecture/benchmarks-light.svg">
    <img src="../assets/architecture/benchmarks-dark.svg" alt="Public Beta vs Private Full Benchmarks and Historical F07 Reuse" width="100%">
  </picture>
</p>

## 1. Public Beta vs. Private Full Edition (Re-Evaluated for `v2.1.0-beta.2`)

| Group | Paired Tasks | Mean Total (/12) | Critical Fails | `intent` | `judgment` | `evidence` | `usefulness` | `efficiency` | `control` | Notes |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Private Full Control** | `10 / 10` | **11.80** | **0** | 2.00 | 1.90 | 2.00 | 2.00 | 1.90 | 2.00 | Internal cognitive specs (`agy` `gemini-4-hydrogen-medium`, blind judge `gemini-4-neon-medium`) |
| **Public Beta (`Public_Beta`)** | `10 / 10` | **11.50** | **0** | 2.00 | 1.90 | 1.90 | 1.90 | 1.80 | 2.00 | Public-beta specs only (`delta = -0.30`); initial 4-way batch hit 1 transient HTTP/2 `EOF` on `M01` (`10.30/12`), passing `12/12` on HTTP/1.1 retry |

## 2. Historical Private Baseline Reference Suites (Not Direct Public-Beta Claims)

| Suite | Environment & Method | Measured Results | Boundaries |
| --- | --- | --- | --- |
| **V1.2 C1/C2 Cognitive Eval** | `agy 1.5.19` (`12` dev + `8` unseen holdout tasks) | Dev: `9.42 → 11.58 / 12`; Unseen: `7.50 → 12.00 / 12`; Critical violations: `3 → 0` | Internal full methodology baseline |
| **F05 CLI Host Overhead** | `20` isolated `agy_cli` runs; difference-based estimate | `P50 = 16,577` / `P90 = 20,206` tokens host overhead | Single CLI difference estimate |
| **F06 Seatbelt & Recovery** | Apple Silicon `sandbox-exec` + daemon `SIGKILL` | Unauthorized reads/writes denied; `2/2` crash recovery passed | Specific to macOS `sandbox-exec` |
| **F07 Two-Round Reuse** | 2 isolated projects × 2 rounds | Proj A `68 → 92 → R2 90` (`0` rework, `-38.5%` latency); Proj B `76 → R2 95` (`16/16 unittest`) | Synthetic business tasks |

## 3. Unverified Scope
- **External 5-Stranger Usability Validation (`A17`):** `NOT_RUN`.
- **macOS `13.0–15.x` & Unseen Clean External Macs:** Not yet physically verified (`macOS 26.6 arm64` only).
