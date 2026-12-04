# Latest installer and verification — 0.2.41

The current installer is **0.2.41**. It is delivered from [imperium589.world](https://www.imperium589.world/#downloads) and the official GitHub Release (`v0.2.41`). [Changes](../releases/v0.2.41.md). Earlier installers remain recorded and are not the current download. Compare a received file with the complete checksum below.

Only attached official release assets are app packages. This release is unsigned and uses manual installation and updates. Repository/source archives are not the application.

All four native models are optional downloads in **Settings → Agent 589 → Local AI**. Download files, then select Start. This installer bundles no model and does not initiate a new model download; existing model setup and startup preferences remain in effect. The first Start may download the pinned CPU engine. The installer retains only the small licensed Windows dependency and notices. WebView2 may need internet if missing; native inference runs offline after preparation.

## Checking for later releases

The current installer includes **Settings → Application → About us & updates → Version & updates → Check now** and an optional launch check. Turn launch checking off there when desired; manual checks still work. GitHub receives ordinary connection metadata. When a newer stable release is available, review it and use **Download verified installer** to save the exact checked package without replacing existing files. The app does not run setup or close itself. Save work, close IMPERIUM and run the unsigned installer manually.

Older clients through 0.2.30 need one manual bootstrap of 0.2.31 or later. Version 0.2.31 already has the working checker. A website/catalog update does not modify the old compiled checker. A checksum match is not publisher signing.

## Mini preconfigured preview

[Download the legacy Mini 0.2.15-axiom.1 branded refresh](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15-axiom.1/IMPERIUM-0.2.15-axiom.1-Mini-preconfigured-preview-win-x64.zip) · [Separate verification](RELEASE_0_2_15_AXIOM_1_STATUS.md)

- Filename: `IMPERIUM-0.2.15-axiom.1-Mini-preconfigured-preview-win-x64.zip`
- Size: **1,410,851,054 bytes**
- SHA-256: `A4688A78B43886D51AE07CA476052D05255D39DA57B96912DDE1215423864BF8`
- Checks: all 67 ZIP member hashes, exact package inventory, focused UI/native/integrity regressions and exact public download identity.
- Preserved: all 40 original Data files, model/runtime/setup values, 13 original App resources and VBS launcher.
- **Not tested:** launcher execution, actual app/model startup, clean-device behavior or moving the package.

This separate unsigned manual prerelease is an **Axiom-branded refresh of the legacy 0.2.15 Mini preview**. It preserves that preview's bundled model, runtime and setup behavior; it is not the current 0.2.33 installer or its optional model catalog. It includes a newly built executable, updated publisher/brand/policy documents and the original README/manifest archived unchanged. No populated user profile or development environment is copied.

The [original 0.2.15 ZIP](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15/IMPERIUM-0.2.15-Mini-preconfigured-preview-win-x64.zip) is unchanged: 1,300,627,851 bytes, SHA-256 `E6273706210C8669E14517F94DCE2271FF05A91B017F8BC60CD87763E0C71566`. Its historical qualifications remain intact.

Extract the complete archive to a new writable folder. Windows x64, **Microsoft Edge WebView2** and Windows Script Host are prerequisites; WebView2 is not bundled in this ZIP. Do not disable Windows security settings if the launcher is restricted. Read the included README and [preview license](PREVIEW_LICENSE.md).

Use `Launch I.M.P.E.R.I.U.M.vbs`, which is designed to open the GUI without a console and sets absolute application/WebView data paths inside that extracted folder. **Do not open the App executable directly:** it bypasses the separate profile. Then use the in-app Agent 589 Mini setup/start action; the model must actually respond before it is ready. Nothing is pre-running or marked falsely healthy.

Stop the model and close the app before moving/backing up the folder. Main paths and provider/OS credentials are not guaranteed portable. **Never upload or redistribute Data after using the app:** it can contain private conversations, settings or credentials. Retain the untouched official ZIP instead.

## Credential upgrade note

The new app protects saved provider-store master keys with current-user Windows DPAPI on first access. Existing credentials remain unchanged, but earlier app versions cannot read the migrated key format. Copying the store to another account or machine may require re-entering provider keys. Real-data upgrade/downgrade has not been qualified on your device.

## Exact installer identity

| Field | Verified value |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.41_x64-setup.exe` |
| Size | 34,661,081 |
| SHA-256 | `e0972622dae13ebbd9e9eef5c0761a1a5ce3ffdef5979b6f835531fb688fda18` |
| App version | 0.2.41 |
| Installer / app Authenticode | NotSigned / NotSigned |

The local 44-stage release regression passed before this package was bundled. Fresh-device installation and real-data upgrade were not run. [Read the scoped evidence](RELEASE_0_2_41_STATUS.md). No new portable version is implied.

Use PowerShell `Get-FileHash -Algorithm SHA256 -LiteralPath "path-to-downloaded-installer.exe"` and compare the complete hash. Save work, close the app and keep backups. Keep Windows protection enabled. Real-data upgrade and separate-device installation remain unverified here.

[Getting started](GETTING_STARTED.md) · [Hardware](HARDWARE_AND_MODELS.md)
