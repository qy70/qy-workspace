# Third-Party Open-Source Notices / 第三方开源组件声明

**QY Workspace (`v2.1.0-beta.2`)** application logic uses **zero third-party PyPI runtime dependencies** and **zero external web CDNs**.

To run cleanly on macOS systems without requiring Xcode Command Line Tools or a pre-installed Python runtime, `QY Workspace.app/Contents/Resources/python/` embeds an unmodified CPython runtime derived from `astral-sh/python-build-standalone` (with unused `pip`, `setuptools`, and `Tcl/Tk` distributions intentionally pruned in `beta.2` to minimize binary footprint and redistribution complexity).

All required license texts listed below are included directly inside **both**:
1. The mounted `.dmg` root: `LICENSE.md`, `THIRD_PARTY_NOTICES.md`, and `LICENSES/*.txt`
2. Inside the application bundle: `QY Workspace.app/Contents/Resources/LICENSES/`

---

## 1. Bundled Components Included in `v2.1.0-beta.2`

| Component | Exact Observed Version | Upstream Source / Origin | License | Full License File in `LICENSES/` |
| --- | --- | --- | --- | --- |
| **CPython** | `3.11.18` (Clang 23.1.3) | https://www.python.org/ | Python Software Foundation License v2 (`PSF-2.0`) | [PSF-2.0.txt](LICENSES/PSF-2.0.txt) (also at `python/lib/python3.11/LICENSE.txt`) |
| **python-build-standalone** | `20261201` (`aarch64-apple-darwin-install_only`) | https://github.com/astral-sh/python-build-standalone | Mozilla Public License 2.0 (`MPL-2.0`) | [MPL-2.0.txt](LICENSES/MPL-2.0.txt) |
| **OpenSSL** (statically linked in `libpython3.11`) | `3.5.10` (`1 Dec 2026`) | https://www.openssl.org/ | Apache License 2.0 (`Apache-2.0`) | [Apache-2.0.txt](LICENSES/Apache-2.0.txt) |
| **SQLite** (statically linked in `libpython3.11`) | `3.54.1` | https://www.sqlite.org/ | Public Domain / SQLite Blessing | [SQLite-Public-Domain.txt](LICENSES/SQLite-Public-Domain.txt) |
| **Expat XML Parser** (statically linked) | `2.11.0` | https://libexpat.github.io/ | MIT License (`MIT`) | [MIT.txt](LICENSES/MIT.txt) |
| **bzip2 / libbzip2** (statically linked) | `1.0.8` | https://sourceware.org/bzip2/ | bzip2 License (`bzip2-1.0.6`) | [bzip2-1.0.6.txt](LICENSES/bzip2-1.0.6.txt) |
| **XZ Utils / liblzma** (statically linked) | Upstream `python-build-standalone 20261201` | https://tukaani.org/xz/ | 0BSD / Public Domain | [XZ-0BSD-Public-Domain.txt](LICENSES/XZ-0BSD-Public-Domain.txt) |
| **libffi** (statically linked) | Upstream `python-build-standalone 20261201` | https://sourceware.org/libffi/ | MIT License (`MIT`) | [MIT.txt](LICENSES/MIT.txt) |
| **mpdecimal** (statically linked) | Upstream `python-build-standalone 20261201` | https://www.bytereef.org/mpdecimal/ | BSD 2-Clause License (`BSD-2-Clause`) | [BSD-2-Clause.txt](LICENSES/BSD-2-Clause.txt) |
| **libb2 (BLAKE2)** (statically linked) | Upstream `python-build-standalone 20261201` | https://blake2.net/ | CC0-1.0 / Public Domain | (Public domain dedication) |

---

## 2. Dynamic Links to macOS System Libraries (Not Redistributed)
Verified via `otool -L` on `python3.11` and `libpython3.11.dylib`:
- `/System/Library/Frameworks/CoreFoundation.framework`
- `/System/Library/Frameworks/SystemConfiguration.framework`
- `/usr/lib/libSystem.B.dylib`
- `/usr/lib/libz.1.dylib`
- `/usr/lib/libncurses.5.4.dylib` & `/usr/lib/libpanel.5.4.dylib`
- `/usr/lib/libedit.3.dylib`

---

## 3. Intentionally Pruned / Excluded Components
- **`pip` (`26.3`), `setuptools` (`84.2.1`), `Tcl/Tk` (`libtcl9.0`, `libtcl9tk9.0`, `_tkinter`, `idlelib`, `turtledemo`)**: Unused at runtime by QY Workspace and intentionally removed from the `v2.1.0-beta.2` standalone runtime bundle.
- **`xhs-note-compliance`**: Intentionally excluded from all public beta distributions.

---

## 4. Source Code Availability Notice (MPL-2.0)
The `python-build-standalone` build scripts distributed under `MPL-2.0` are unmodified upstream scripts available at https://github.com/astral-sh/python-build-standalone.
