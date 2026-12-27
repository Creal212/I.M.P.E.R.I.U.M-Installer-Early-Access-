# 0.2.45 release verification

Recorded **2026-12-27**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.45_x64-setup.exe` |
| Bytes | 35,118,287 |
| SHA-256 | `95bbb4810462a90acec8a69b096d26fb98282b6e92a90a04e8b23657b96c9e0b` |
| App version | 0.2.45 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, post-build `release:verify` verified all 136 UI asset hashes and 16 bundled resource hashes, and `verify-clean-install.ps1 -DryRun` verified PE metadata (`0.2.45`, `Axiom Risk Group LLC`) and SHA-256 integrity. Version 0.2.45 adds 100% offline IDE editor depth (`Ctrl+H` Find & Replace, `Ctrl+Shift+O` Symbol Outline across TS/JS/Rust/Python/CSS/JSON/Markdown, offline `F12` Go to Definition & Hover signatures, `Ctrl+G` Go to Line, clickable Problems markers), real Windows OS-level Clone containment (`cli_sandbox.rs`: Job Object `KILL_ON_JOB_CLOSE` + 128 process limit, scrubbed env, strict Clone-only path verification, post-turn boundary audit) re-enabling Claude Code and Grok Build subscription CLIs alongside direct API keys, offline Ed25519 Minisign `.sig` and Tauri v2 `latest.json` updater verification (aligned with `createUpdaterArtifacts`), an automated GitHub Actions Windows Release CI/CD workflow pre-wired for Azure Trusted Signing and Minisign signing plus clean-runner smoke testing, a reproducible offline Agent 589 benchmark suite (`benchmark-agent589.mjs`, recording 3/3 tasks passed on Agent 589 Mini CPU fallback), high-contrast Book Cream blocked `.env` row styling, and the permanent Axiom Labs Discord community link (`https://discord.gg/nKqzD9DTUJ`). The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.45.md)
