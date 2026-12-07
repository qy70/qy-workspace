# Third-Party Notices / 第三方许可与依赖声明

**QY Workspace (`v2.1.0-beta.1`)** is designed with **zero third-party PyPI runtime libraries** and **zero external web CDN dependencies** in its application UI.

The only third-party open-source software bundled inside `QY-Workspace-2.1.0-beta.1-arm64.dmg` is the embedded standalone Python runtime required so clean Macs do not need Xcode Command Line Tools or system Python modifications:

## 1. Bundled Runtime Components

| Component | Version / Release | Source | License | Purpose |
| --- | --- | --- | --- | --- |
| **CPython** | `3.11.18` | https://www.python.org/ | Python Software Foundation License v2 (`PSF-2.0`) | Isolated Python 3.11 interpreter inside `QY Workspace.app/Contents/Resources/python/` |
| **python-build-standalone** | Release `20261201` (`aarch64-apple-darwin-install_only`) | https://github.com/astral-sh/python-build-standalone | MPL-2.0 / Apache-2.0 / MIT (build scripts & linked libs) | Portable Apple Silicon relocatable Python build (`SHA256` verified against upstream `SHA256SUMS`) |

### Upstream Embedded Libraries in `python-build-standalone` (`cpython-3.11.18+20261201`)
Per Astral's standalone CPython distribution, dynamically linked dependencies inside `Contents/Resources/python/lib/` include OpenSSL, SQLite, zlib, XZ Utils, bzip2, libffi, ncurses, readline, and Tcl/Tk, each governed by their respective permissive / open-source licenses published with the `20261201` upstream release:
- Upstream license index & full texts: https://github.com/astral-sh/python-build-standalone/releases/tag/20261201
- Upstream SHA-256 checksum verified during build:
  `653584400c79b3c1049634c07c37cf84c4068667aa9557f3e9cf3c045cd19bce  cpython-3.11.18+20261201-aarch64-apple-darwin-install_only.tar.gz`

## 2. Host Native System Frameworks (Not Redistributed)
- **Apple Cocoa & WebKit** (`macOS 13.0+` system frameworks, linked dynamically at runtime by `WorkbenchApp`)
- **macOS Seatbelt (`sandbox-exec`)** (built-in OS utility invoked for background task isolation)

## 3. Intentionally Excluded Optional Components
- **`xhs-note-compliance`**: An optional domain-specific lexicon Skill used internally during early development (MIT-licensed, `Copyright (c) 2026 gududefengzhong`) is **intentionally excluded** from the `v2.1.0-beta.1` Public Beta installer. The Public Beta ships only clean generic starter roles (`midplatform-director`, `cn-trend-researcher`, `retro-archivist`).

## 4. Web UI & Brand Assets
- All HTML/CSS/JavaScript served from `Contents/Resources/runtime/02_工作台工程/web/` is self-contained with zero third-party CDNs or analytics trackers.
- Brand icon (`brand-icon.png`) and visual architecture assets are original project assets (`Copyright © 2026 QY Workspace`).
