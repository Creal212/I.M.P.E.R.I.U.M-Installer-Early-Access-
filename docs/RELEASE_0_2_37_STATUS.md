# 0.2.37 release verification

Recorded **2026-12-03**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Prepared for direct delivery from `www.imperium589.world` and pending public GitHub Release asset upload.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.37_x64-setup.exe` |
| Bytes | 34,536,598 |
| SHA-256 | `e2587beb8b1cbbab35a7f0b5c6d13b179b04d74caacb8a7b702f299863cc6f08` |
| App version | 0.2.37 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled. The built app requires both an activation email address and a license key on first launch at `https://www.imperium589.world/api/licenses/activate`, binds each key to its first activation email and one active PC, supports unlinking this PC in Settings with a 7-day transfer cooldown after moving to a new computer, and preserves saved license keys across upgrades. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.37.md)
