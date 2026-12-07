# Installation Guide / 安装与校验指南

> **Maintenance Notice (`2026-12-07`):** `v2.1.0-beta.1` installer downloads are temporarily paused during `v2.1.0-beta.2` independent release verification. Check [Releases](https://github.com/qy70/qy-workspace/releases) for availability.

## 1. Supported System & Honest Physical Verification Scope
- **Architecture:** Apple Silicon (`arm64`) only (Intel Macs, Windows, and Linux are unsupported).
- **Binary Build Target:** `WorkbenchApp` compiled with `LC_BUILD_VERSION minos 13.0`; bundled CPython `3.11.18` & Cython `.so` modules compiled with `minos 13.0` / `11.0`.
- **Physically Verified OS:** Physically tested so far **only on `macOS 26.6` (`arm64`)**. **`macOS 13.0–15.x` and independent external Macs remain physically untested.**

## 2. Download & Verify SHA-256 Checksum (When `v2.1.0-beta.2` Gate Opens)
Download only from official [GitHub Releases](https://github.com/qy70/qy-workspace/releases) and verify before mounting:
```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

## 3. Install & First Launch (Ad-Hoc Signed Beta)
> **Transparency Note:** Public beta builds are signed locally with an ad-hoc signature (`codesign --sign -`, `Signature=adhoc`) and are **not** Apple-notarized.

1. Drag **QY Workspace.app** into `/Applications/` (or any local folder — supports spaces and non-ASCII/Chinese directory names).
2. On first launch, when macOS Gatekeeper warns *"cannot be opened because the developer cannot be verified"*:
   - Click **Done** (or **Cancel**).
   - Open **System Settings → Privacy & Security** (`系统设置 → 隐私与安全性`), scroll to Security, and click **Open Anyway** (`仍要打开`).
   - Confirm **Open** (do **not** use `sudo` or disable Gatekeeper globally).
3. Inside the mounted `.dmg` root and `QY Workspace.app/Contents/Resources/LICENSES/`, verify bundled `LICENSE.md`, `THIRD_PARTY_NOTICES.md`, and upstream open-source `LICENSES/*.txt`.

## 4. Data Directory & Upgrades
- **Default writable data directory:** `~/Library/Application Support/QY Workspace/`
- Replacing `.app` refreshes the unified `bin/qy-hub` CLI entrypoint on launch without overwriting existing user configs, `workbench.db`, or registered projects.
