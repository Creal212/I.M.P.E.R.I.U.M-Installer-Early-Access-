# Latest installer and verification: 0.2.44

The current installer is **0.2.44**. Download it free from [imperium589.world](https://www.imperium589.world/#downloads) or the official GitHub Release (`v0.2.44`). [Changes](../releases/v0.2.44.md). Every new Windows PC includes a one-time **3-day (72-hour) hardware-locked free trial** inside the app with no credit card required upfront; subscribe anytime on Individual ($29/mo or $290/yr) or Team (5+ seats from $115/mo or $1,150/yr) and manage keys on [manage.imperium589.world](https://manage.imperium589.world/). Earlier installers remain recorded in [Historical installers](INSTALLER_ARCHIVE.md) and are not the current download. Compare a received file with the complete SHA-256 checksum below.

Only attached official release assets are app packages. This release is unsigned early-access Windows x64 software. Repository/source archives are not the application.

All four optional Agent 589 local models (**Agent 589 Mini**, **Agent 589**, **Agent 589 Pro**, and **Agent 589 Max**) are uninstalled by default in **Settings → Agent 589 → Local AI** so the Windows installer stays compact (~33 MB). Choose **Download & Start** on any tier; the first launch automatically downloads the verified **Vulkan GPU engine** (~35 MB for NVIDIA, AMD, and Intel Arc) when a compatible GPU is detected, or falls back automatically to the verified CPU engine (with repacked AVX2/AVX-512 kernels). Starting a model on 0.2.42+ also automatically upgrades older CPU-only installations onto Vulkan when a compatible GPU is found, and 0.2.43 adds VRAM-aware GPU admission and post-stop cache invalidation. WebView2 may need internet if missing; local inference runs offline once model weights and engine files are downloaded.

## Updating an existing installation

On Imperium **0.2.41 and newer**, open **Settings → Application → About us & updates → Version & updates**, click **Check now**, and choose **Download & update** (an optional launch check can also be toggled there). On 0.2.43+, Imperium stages the SHA-256-verified installer privately under `%LOCALAPPDATA%\IMPERIUM\updates\` with an exclusive read-only handle lock across verification and launch, stops owned background runtimes and terminals across open windows, launches the passive updating installer with a 10-second graceful app-exit wait, closes cleanly, and reopens updated while preserving your saved activation email, license key, projects, and downloaded models.

**Download verified installer** remains available alongside **Download & update** if you prefer to save a copy to a folder of your choice and run setup yourself.

Older clients through 0.2.40 can update by downloading and running the 0.2.44 Windows installer directly over the existing installation. Clients through 0.2.30 require one manual installation of 0.2.31 or later to receive the working release checker. A checksum match identifies file bytes; it is not publisher signing.

## Exact installer identity

| Field | Verified value |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.44_x64-setup.exe` |
| Size | 35,084,359 bytes |
| SHA-256 | `aabcc4605654bc10c36ecf0d48d9ba7d5d7d78cfa34fe9d1e62525c62acc9525` |
| App version | 0.2.44 |
| Installer / app Authenticode | NotSigned / NotSigned |

The local 44-stage release regression passed before this package was bundled. Fresh-device installation and real-data upgrade were not run. [Read the scoped evidence](RELEASE_0_2_44_STATUS.md). No new portable version is implied.

Use PowerShell `Get-FileHash -Algorithm SHA256 -LiteralPath "path-to-downloaded-installer.exe"` and compare the complete hash. Save work, keep independent backups, and keep Windows security protections enabled.

## Mini preconfigured preview

[Download the legacy Mini 0.2.15-axiom.1 branded refresh](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15-axiom.1/IMPERIUM-0.2.15-axiom.1-Mini-preconfigured-preview-win-x64.zip) · [Separate verification](RELEASE_0_2_15_AXIOM_1_STATUS.md)

- Filename: `IMPERIUM-0.2.15-axiom.1-Mini-preconfigured-preview-win-x64.zip`
- Size: **1,410,851,054 bytes**
- SHA-256: `A4688A78B43886D51AE07CA476052D05255D39DA57B96912DDE1215423864BF8`
- Checks: all 67 ZIP member hashes, exact package inventory, focused UI/native/integrity regressions and exact public download identity.
- Preserved: all 40 original Data files, model/runtime/setup values, 13 original App resources and VBS launcher.
- **Not tested:** launcher execution, actual app/model startup, clean-device behavior or moving the package.

This separate unsigned manual prerelease is an **Axiom-branded refresh of the legacy 0.2.15 Mini preview**. It preserves that preview's bundled model, runtime and setup behavior; it is not the current 0.2.44 installer or its four-tier Vulkan model catalog. It includes a newly built executable, updated publisher/brand/policy documents and the original README/manifest archived unchanged. No populated user profile or development environment is copied.

The [original 0.2.15 ZIP](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15/IMPERIUM-0.2.15-Mini-preconfigured-preview-win-x64.zip) is unchanged: 1,300,627,851 bytes, SHA-256 `E6273706210C8669E14517F94DCE2271FF05A91B017F8BC60CD87763E0C71566`. Its historical qualifications remain intact.

Extract the complete archive to a new writable folder. Windows x64, **Microsoft Edge WebView2** and Windows Script Host are prerequisites; WebView2 is not bundled in this ZIP. Do not disable Windows security settings if the launcher is restricted. Read the included README and [preview license](PREVIEW_LICENSE.md).

Use `Launch I.M.P.E.R.I.U.M.vbs`, which opens the GUI without a console and sets absolute application/WebView data paths inside that extracted folder. **Do not open the App executable directly:** it bypasses the separate profile. Stop the model and close the app before moving/backing up the folder, and **never upload or redistribute Data after using the app**.

## Credential upgrade note

Imperium protects saved provider-store master keys with current-user Windows DPAPI on first access. Existing credentials remain preserved through upgrades, but versions prior to 0.2.33 cannot read the protected format. Copying the store to another Windows account or machine requires re-entering provider keys.

Need help? Contact [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com).

[Getting started](GETTING_STARTED.md) · [Hardware and models](HARDWARE_AND_MODELS.md)
