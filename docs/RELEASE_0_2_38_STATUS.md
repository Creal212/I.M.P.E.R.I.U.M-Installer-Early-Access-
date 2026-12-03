# 0.2.38 release verification

Recorded **2026-12-03**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Prepared for direct delivery from `www.imperium589.world` and pending public GitHub Release asset upload.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.38_x64-setup.exe` |
| Bytes | 34,559,522 |
| SHA-256 | `44971b48f06d9a8a48b21d6be60e9e0dcebd3e276e5b29ec3517d957efb5e38e` |
| App version | 0.2.38 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled. New Windows PCs without a stored license open immediately with a one-time 3-day (72-hour) hardware-locked free trial verified online at `https://www.imperium589.world/api/licenses/trial` using one-way SHA-256 machine and drive/BIOS hardware digests. Once the 3-day trial ends (on launch or while running), the app locks and prompts for an activation email address and license key at `https://www.imperium589.world/api/licenses/activate`. Settings → Application → About us & updates shows active trial expiration with inline activation, or stored key management and PC unlinking with a 7-day post-transfer cooldown. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.38.md)
