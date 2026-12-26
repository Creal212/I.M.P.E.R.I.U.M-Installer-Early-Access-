# 0.2.44 release verification

Recorded **2026-12-26**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.44_x64-setup.exe` |
| Bytes | 35,084,359 |
| SHA-256 | `aabcc4605654bc10c36ecf0d48d9ba7d5d7d78cfa34fe9d1e62525c62acc9525` |
| App version | 0.2.44 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, and post-build `release:verify` verified all 136 UI asset hashes and 16 bundled resource hashes. Version 0.2.44 completes a comprehensive market-readiness sweep across the desktop app, Rust workspace, NSIS installer, and licensing/website stack: upgrades Rust and SQLite dependencies (`rusqlite 0.44` / `libsqlite3-sys 0.41`, `rustls-webpki 0.103.17`, `webpki-roots 1.0.12`, `serde_json 1.0.157`, `url 2.5.9`, `tokio 1.55`, `rustix 1.1.7`, `cookie 0.18.4`), restores full tier-gated Clone coding tools to Agent 589 local models with DPAPI-sealed verified package stamps, fixes native context compaction and `vulkan-pending` GPU VRAM admission, adds core IDE shortcuts (`Ctrl+P`, `Ctrl+Shift+F`, `Ctrl+B`, `Ctrl+~`/`Ctrl+\``, `Ctrl+Tab`), color-highlighted unified diffs, batch Keep all / Revert all controls, unsaved-changes protection on project switch and window close, book-cream high-contrast fixes, fresh-install FirstProviderGuide navigation fix, CDN-cached update discovery via `www.imperium589.world/api/catalog` with GitHub fallback and startup pruning, NSIS upgrade defaults (`Do not uninstall`, `allowDowngrades: false`, `QuietUninstallString`, publisher PE metadata, synchronized commercial EULA and legal policies), hardware trial stability without `BIOSVersion`, and exclusion of dev-only overlay artifacts from production `dist/` bundles. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.44.md)
