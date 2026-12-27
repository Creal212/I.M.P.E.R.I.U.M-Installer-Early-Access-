<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/axiom-dark.png"><img src="assets/axiom-light.png" width="84" height="84" alt="Axiom mark"></picture></p>

<h1 align="center">I.M.P.E.R.I.U.M</h1>

<p align="center">Your ideas. Your models. Your final say.</p>

<p align="center"><a href="https://www.imperium589.world/">Explore the website</a> · <a href="https://manage.imperium589.world/">Manage keys &amp; subscriptions</a> · <a href="https://discord.gg/nKqzD9DTUJ">Axiom Labs Discord</a> · <a href="https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/issues">Issues &amp; feedback</a></p>

**100% offline-first desktop IDE. Plan in Blueprint. Build in an isolated Clone. Review every diff before patching Main.**

## Latest installer: 0.2.45

[What changed](releases/v0.2.45.md) · [Setup and checksum](docs/DOWNLOADS.md) · [Release v0.2.45](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/tag/v0.2.45)

**New here?** Download the compact (~33 MB) Windows x64 installer free from [imperium589.world](https://www.imperium589.world/#downloads) or the official GitHub Release (`v0.2.45`). Every new PC starts with a one-time **3-day (72-hour) hardware-locked free trial** inside the app with no credit card required upfront. Subscribe anytime on Individual ($29/mo or $290/yr) or Team (5 to 25 seats from $115/mo or $1,150/yr) and manage keys, seats, and invoices via email verification on [manage.imperium589.world](https://manage.imperium589.world/). Earlier installers remain recorded in the [Historical installers archive](docs/INSTALLER_ARCHIVE.md) and the [complete changelog](CHANGELOG.md).

[**Join the Axiom Labs Discord**](https://discord.gg/nKqzD9DTUJ), [**report bugs or share feedback on GitHub Issues**](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/issues), or email [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com) for product support.

**Early access:** 0.2.45 is unsigned and ships as an early-access Windows x64 build. Its [versioned release](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/tag/v0.2.45) carries the exact installer and SHA-256 checksum. Read the [scoped verification and limitations](docs/RELEASE_0_2_45_STATUS.md). The separate legacy Mini branded refresh is version 0.2.15-axiom.1; the original 0.2.15 preview remains unchanged. GitHub's repository/source archives are not the application.

### Offline IDE editor depth, OS-sandboxed Claude & Grok CLIs, and Minisign verification (0.2.45)

- **100% offline IDE editor depth:** Adds in-file **Find & Replace (`Ctrl+H`)**, local **Symbol Outline (`Ctrl+Shift+O`)** across TypeScript, JavaScript, Rust, Python, CSS, JSON, and Markdown, offline **Go to Definition (`F12`)** and **Hover signatures** across open Clone files, **Go to Line (`Ctrl+G`)**, clickable Problems markers, and high-contrast Book Cream blocked `.env` row styling.
- **OS-sandboxed Claude Code & Grok Build CLIs:** Implements Windows Job Object (`KILL_ON_JOB_CLOSE` + 128 active-process cap), scrubbed environment, strict Clone-only boundary checks, and post-turn audits (`cli_sandbox.rs`), re-enabling both subscription CLIs safely alongside direct API keys.
- **Release trust & benchmarks:** Adds offline Ed25519 Minisign `.sig` and Tauri v2 `latest.json` updater verification, automated Windows Release CI/CD pre-wired for Azure Trusted Signing and clean-runner smoke testing, a reproducible offline Agent 589 local benchmark suite (`benchmark-agent589.mjs`), and the permanent Axiom Labs Discord community link.

## Inside I.M.P.E.R.I.U.M

| Workspace IDE (Clone Only) | Vault Gate (File Approvals) |
| :---: | :---: |
| ![Workspace IDE](assets/screenshots/workspace-ide.png) | ![Vault Gate File Approvals](assets/screenshots/vault-gate.png) |
| **Local Patch Review (Unified Diffs)** | **Studio & Blueprint (Chat & Planning)** |
| ![Unified Diffs Patch Review](assets/screenshots/unified-diffs.png) | ![Studio Chat and Blueprint](assets/screenshots/studio-chat.png) |

### One-click Download & update (0.2.41+)

Open **Settings → Application → About us & updates → Version & updates**, click **Check now**, and choose **Download & update** (alongside **Download verified installer** for manual saving). On 0.2.43+, Imperium stages the SHA-256-verified installer privately under `%LOCALAPPDATA%\IMPERIUM\updates\` with an exclusive read-only handle lock across verification and launch, stops owned background runtimes and terminals, launches the passive updating installer with a 10-second graceful exit wait, closes cleanly, and reopens updated while preserving your activation email, license key, projects, and downloaded models.

### Four-tier Agent 589 local Vulkan lineup

All four optional Agent 589 local models are uninstalled by default in **Settings → Agent 589 → Local AI** so the installer stays compact (~33 MB): **Agent 589 Mini** (Qwen3.5 4B, 6 GiB AI budget, 32K context), **Agent 589** (Qwen3.5 9B, 10 GiB, 32K), **Agent 589 Pro** (GPT-OSS 20B, 16 GiB, 64K), and **Agent 589 Max** (Qwen3-Coder 30B-A3B, 24 GiB, 64K). Every tier uses `q8_0` KV-cache quantization, automatic Vulkan GPU acceleration with CPU fallback, and strict one-active-model lifecycle control. Local inference runs offline once prepared. See [Hardware and models](docs/HARDWARE_AND_MODELS.md).

### Protected Windows credentials & Clone isolation

Saved provider keys use a Windows-user-protected DPAPI master key with atomic fail-closed storage. Agents create, edit, move, and delete files or run allowlisted dev commands inside an isolated **Clone** while your live `.env` secrets and **Main** folder stay untouched until you review unified diffs (with pure-Rust Git-optional diffing and rollback snapshots). When you need to verify live APIs or databases, trigger human-only **Test in Main** from the Preview panel while Rust scrubs raw, URL-encoded, and base64 `.env` values from UI logs.

## Three places to work

I.M.P.E.R.I.U.M is a 100% offline-first desktop IDE. Imported cloud agents are isolated strictly to these three surfaces and confined to the active Clone (never Main, never `.env` secrets, and never external folders); changes reach Main strictly via reviewed patches.

| Environment | Purpose |
| --- | --- |
| **Workspace** | Read, edit, run allowlisted commands, and inspect image or video project inputs inside an isolated active Clone (redirecting image and video generation to Studio); review unified diffs, run human-only Test in Main, and apply patches to Main. |
| **Studio** | Supports both current-project context chats and standalone personal chats, PDF/image analysis, and image or video generation with capable connected models across local Agent 589 tiers, cloud accounts, APIs, and grouped Open Source Models without altering Main. |
| **Blueprint** | Develop a project-scoped plan with requirements and steps that hands off cleanly to Workspace while keeping planning history separate from Studio. |

Use local Agent 589 Vulkan models or connect Codex, Google Gemini CLI (`gemini` / `agy`), Claude, OpenAI, Grok, Perplexity Sonar, OpenRouter, Ollama, LM Studio, or custom OpenAI-compatible endpoints. Model capability and billing depend on your selected provider account. [Explore the platform](docs/PLATFORM.md).

## From idea to reviewed change

1. **Install and start your 3-day trial.** Download 0.2.45, open Imperium, and link a license key anytime in Settings.
2. **Import or create a project.** Vault Gate detects `.env` files and credentials so secrets stay out of the Clone.
3. **Choose a local or cloud model.** Start an optional Agent 589 Vulkan tier or connect your cloud subscription or API key.
4. **Build in the Clone and inspect diffs.** Plan in Blueprint or build in Workspace, review unified patches, and optionally run Test in Main.
5. **Apply to Main when ready.** Retain apply history and conflict-checked rollback snapshots.

## Editions and availability

| Package | Status |
| --- | --- |
| **0.2.45 Windows x64 installer** | Published unsigned early-access build. Includes 3-day hardware-locked free trial, offline IDE Find & Replace / Symbol Outline / Go to Definition, OS-sandboxed Claude Code & Grok Build CLIs, offline Minisign updater verification, and Agent 589 Vulkan Clone tools. [Notes](releases/v0.2.45.md) |
| **Historical 0.2.44, 0.2.43, 0.2.42, 0.2.41, 0.2.40, and earlier installers** | Recorded in [Historical installers](docs/INSTALLER_ARCHIVE.md) with original checksums and verification records. |
| **Legacy Mini 0.2.15-axiom.1 branded refresh** | [Separate unsigned manual preview](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15-axiom.1/IMPERIUM-0.2.15-axiom.1-Mini-preconfigured-preview-win-x64.zip). Retains the legacy model/runtime/setup bytes; app/model startup, clean-device behavior, and relocation remain untested. [Evidence](docs/RELEASE_0_2_15_AXIOM_1_STATUS.md) |
| **Historical 0.2.15 Mini preconfigured preview ZIP** | [Original 0.2.15 preview](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/releases/download/v0.2.15/IMPERIUM-0.2.15-Mini-preconfigured-preview-win-x64.zip). Older app build; launcher, first-run, model startup, and relocation remain **untested**. [Requirements](docs/DOWNLOADS.md#mini-preconfigured-preview) |
| **Agent 589 portable** | Planned; no qualified package or download. |
| **Agent 589 Max portable** | Planned; no qualified package or download. |

## Useful features, with clear limits

Project-specific inspection, Vault Gate exclusions, saved states, reviewed patches, rollback history, skills/tool preferences, and retained task reports support supervised work. **Shadow Verify (Experimental)** can preview supported projects using disclosed temporary substitutes.

A scan pass describes its inspected scope, not a guarantee of safety. AI can produce incorrect code. Review important outputs and keep independent backups. Runtime readiness is not a coding-quality certificate.

Published by **Axiom Risk Group LLC**, based in Minnesota. Contact [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com).

## Support & feedback

Join the [Axiom Labs Discord](https://discord.gg/nKqzD9DTUJ), open an issue on [GitHub Issues](https://github.com/Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-/issues), or email [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com) to suggest improvements and share bug reports. Include your app version, what you expected, and a small, redacted example when asking for help.

Keep passwords, API keys, device codes, private project files, and unredacted logs out of public issues. Report security vulnerabilities through our [private security reporting route](docs/SECURITY.md), rather than posting exploitable details publicly. See [Support](docs/SUPPORT.md) for details.

[Version history](CHANGELOG.md) · [Privacy](docs/PRIVACY.md) · [Use guidance](docs/TERMS_OF_USE.md) · [Software license](docs/EULA.md) · [Third-party notices](docs/THIRD_PARTY_NOTICES.md) · [Security reports](docs/SECURITY.md) · [Release provenance](docs/RELEASE_PROVENANCE.md)
