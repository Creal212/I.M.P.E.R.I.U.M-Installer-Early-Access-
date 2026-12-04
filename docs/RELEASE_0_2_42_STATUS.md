# 0.2.42 release verification

Recorded **2026-12-04**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.42_x64-setup.exe` |
| Bytes | 34,664,640 |
| SHA-256 | `ef4606363e01c75ce5729e0c1b378ec840654a03d304670587f2b2c7b04a57e5` |
| App version | 0.2.42 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, and post-build `release:verify` verified all 138 UI asset hashes and 17 bundled resource hashes. Version 0.2.42 adds a visible Google sign-in window, no-browser code mode, and account switcher for Google Gemini CLI and Google Antigravity (`agy`), fixes Workspace Gemini CLI detection with single-flight cached probing and profile deduplication, upgrades Agent 589 local models automatically onto the Vulkan GPU engine on Start (plus repacked AVX2/AVX-512 CPU fallback kernels and physical-core thread sizing), moves the background progress toast to the title bar, improves alert contrast across themes, and removes artificial em-dashes and en-dashes across the desktop app. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.42.md)
