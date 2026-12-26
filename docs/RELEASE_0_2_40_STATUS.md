# 0.2.40 release verification

Recorded **2026-12-04**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.40_x64-setup.exe` |
| Bytes | 34,694,483 |
| SHA-256 | `4a5d37d4fd0ecc47d3736dbc739b1636d91aacdbf09c14d2ec68cdb86aba0d23` |
| App version | 0.2.40 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, and post-build `release:verify` and `guard-distribution` verified all 136 UI asset hashes and 17 bundled resource hashes. Version 0.2.40 ships the four-tier Agent 589 local AI lineup (`Mini`, `Agent 589`, `Pro`, `Max`) with automatic Vulkan GPU acceleration and CPU fallback plus 32K to 64K `q8_0` KV-cache contexts, Google Gemini CLI subscription sign-in (`gemini` and `agy`), built-in Perplexity Sonar API support, Studio multi-provider picker parity with grouped Open Source Models, Cursor-grade Clone agent editing and confined command tooling, pure-Rust git-optional patch generation and application, a human-only Zero-Trust **Test in Main (Real APIs & .env)** runner with host-side secret scrubbing, and improved Vault Gate import and scanner precision. New Windows PCs continue to open with the one-time 3-day (72-hour) hardware-locked free trial verified online at `https://www.imperium589.world/api/licenses/trial`. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.40.md)
