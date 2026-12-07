# Installation Guide / 安装与校验指南

## 1. Supported System & Architecture
- **Operating System:** macOS 13.0 (Ventura) or later
- **Architecture:** Apple Silicon (`arm64` — M1 / M2 / M3 / M4 series) only
- **Unsupported in `v2.1.0-beta.1`:** Intel Macs (`x86_64`), Windows, and Linux are not supported in this release.

## 2. Download & Verify SHA-256 Checksum
Always download directly from official GitHub Releases:
- **Release page:** https://github.com/qy70/qy-workspace/releases/tag/v2.1.0-beta.1
- **Installer asset:** `QY-Workspace-2.1.0-beta.1-arm64.dmg`
- **Checksum file:** `SHA256SUMS.txt`

Before mounting the disk image, verify integrity in Terminal:
```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```
Confirm the output reads:
```text
QY-Workspace-2.1.0-beta.1-arm64.dmg: OK
```

## 3. Install to `/Applications/`
1. Double-click `QY-Workspace-2.1.0-beta.1-arm64.dmg`.
2. Drag **QY Workspace.app** onto the **Applications** shortcut inside the disk image window.
3. Eject the mounted DMG before launching from `/Applications/`.

## 4. First Launch & Gatekeeper Notice (Ad-Hoc Signed Public Beta)
> **Important transparency note:** `v2.1.0-beta.1` uses local macOS ad-hoc signing (`codesign --sign -`) and is **not** signed or notarized with a paid Apple Developer ID certificate.

When launching **QY Workspace** for the first time, macOS Gatekeeper may display *"QY Workspace cannot be opened because the developer cannot be verified"*:
1. Click **Done** (or **Cancel**) on the Gatekeeper alert.
2. Open **System Settings → Privacy & Security** (`系统设置 → 隐私与安全性`).
3. Scroll down to the **Security** section, locate the notice for **QY Workspace**, and click **Open Anyway** (`仍要打开`).
4. Authenticate if macOS prompts for your local user password, then click **Open**.

Subsequent launches open directly. **Never disable Gatekeeper globally or use `sudo` workarounds.**

## 5. Local Data Storage, Upgrades & Uninstallation
- **Application bundle:** `/Applications/QY Workspace.app` (contains the isolated Python `3.11.18` runtime and compiled engine binaries; no external Xcode CLT required)
- **User workspace & state directory:** `~/Library/Application Support/QY Workspace/`
  - Initial generic starter configuration, starter prompts/pipelines, and empty task ledger are seeded here on first launch.
- **Upgrading:** Replacing `/Applications/QY Workspace.app` with a newer release preserves your existing `~/Library/Application Support/QY Workspace/` database, config, and projects (startup seeding skips overwriting existing `config.json` / `workbench.db`).
- **Uninstalling:** Move `/Applications/QY Workspace.app` to Trash. Your personal project folders and `~/Library/Application Support/QY Workspace/` stay intact unless you explicitly decide to remove them after backing up.
