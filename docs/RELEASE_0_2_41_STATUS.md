# 0.2.41 release verification

Recorded **2026-12-04**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.41_x64-setup.exe` |
| Bytes | 34,661,081 |
| SHA-256 | `e0972622dae13ebbd9e9eef5c0761a1a5ce3ffdef5979b6f835531fb688fda18` |
| App version | 0.2.41 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, and post-build `release:verify` and `guard-distribution` verified all 138 UI asset hashes and 17 bundled resource hashes. Version 0.2.41 adds a one-click **Download & update** action in **Settings → Application → About us & updates** (`Version & updates`) alongside **Download verified installer**, downloading straight to the user's `Downloads` folder without clobbering existing files, re-verifying SHA-256 and byte count under `NoReparseRoot`, stopping owned background runtimes, launching the passive NSIS updating installer (`/P /UPDATE /R`) directly with a 3-second graceful exit wait loop in `ImperiumRequireAppClosed`, closing IMPERIUM cleanly, and reopening the updated app automatically. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.41.md)
