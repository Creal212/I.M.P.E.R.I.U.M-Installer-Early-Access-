# 0.2.39 release verification

Recorded **2026-12-03**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Prepared for direct delivery from `www.imperium589.world` and pending public GitHub Release asset upload.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.39_x64-setup.exe` |
| Bytes | 34,510,812 |
| SHA-256 | `9edb3fe8be13d5426a5d4dba7a81d0696492be5c2ac8bcf1fcfe5d1d696b3673` |
| App version | 0.2.39 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled. New Windows PCs open immediately with a one-time 3-day (72-hour) hardware-locked free trial verified online at `https://www.imperium589.world/api/licenses/trial`. Subscriptions that cancel renewal remain active through the end of their paid billing period, then deactivate automatically; when a stored key deactivates, Imperium opens a dedicated **License key deactivated** popup dialog offering both a 1-click **Check reactivated key** button (after reactivating on the original plan and monthly/yearly billing cycle via the invoice or license email management link) and an inline form to activate a new valid license key. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.39.md)
