# Version history

Dates reproduce recorded release notes, not inferred public upload dates. Only attached official release assets are app packages.

## Latest published installer: 0.2.45

[0.2.45: Offline IDE editor depth, OS-sandboxed Claude and Grok CLIs, Minisign updater verification, and CI/CD QA](releases/v0.2.45.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_45_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Adds 100% offline IDE editor depth (`Ctrl+H` Find & Replace, `Ctrl+Shift+O` local Symbol Outline, `F12` Go to Definition, Hover signatures, `Ctrl+G` Go to Line, clickable Problems markers), real Windows OS-level Clone containment (`cli_sandbox.rs`) re-enabling Claude Code and Grok Build subscription CLIs alongside direct API keys, offline Ed25519 Minisign `.sig` and `latest.json` updater verification, automated Windows Release CI/CD pre-wired for Azure Trusted Signing and clean-runner QA, a reproducible offline Agent 589 benchmark suite (`benchmark-agent589.mjs`), high-contrast Book Cream blocked `.env` row styling, and the permanent Axiom Labs Discord community link (`https://discord.gg/nKqzD9DTUJ`).

## Previous published installer: 0.2.44

[0.2.44: Market-readiness release: CVE upgrades, Agent 589 Clone tools, IDE diffs and shortcuts, NSIS upgrade polish](releases/v0.2.44.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_44_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Completes a full market-readiness sweep across the desktop app, Rust workspace, NSIS installer, and website/billing stack: upgrades shipped Rust and SQLite dependencies to resolve upstream CVEs, restores full tier-gated Clone coding tools to Agent 589 local models with DPAPI-sealed verified package stamps, fixes native context compaction and `vulkan-pending` GPU VRAM admission, adds core IDE keyboard shortcuts (`Ctrl+P`, `Ctrl+Shift+F`, `Ctrl+B`, `Ctrl+\``, `Ctrl+Tab`), color-highlighted unified diffs, batch Keep all / Revert all controls, unsaved-changes protection on project switch and window close, high-contrast `book-cream` fixes, fresh-install `FirstProviderGuide` navigation fixes, CDN-cached update discovery via `www.imperium589.world/api/catalog` with GitHub fallback and startup staging cleanup, NSIS upgrade defaults (`Do not uninstall`, `allowDowngrades: false`, `QuietUninstallString`, synchronized commercial EULA and legal policies), hardware trial stability without `BIOSVersion`, and clean production `dist/` bundles.

## Previous published installer: 0.2.43

[0.2.43: Platform-wide security hardening, agent reliability, Vulkan VRAM admission, and updater polish](releases/v0.2.43.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_43_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Completes a two-pass full-platform security, reliability, and UX hardening sweep: adds host-authorized secondary window creation with split capabilities, removes dead `queue_apply` and client-minted capability overrides, hardens Clone command and Test in Main isolation while preserving host toolchain caches, fixes Windows verbatim path dispatch for npm subscription CLIs (`gemini.cmd`, `grok.cmd`, `claude.cmd`), fixes Perplexity and custom API-key auth plus LM Studio VLM discovery, adds Vulkan VRAM-aware admission with post-stop GPU cache invalidation and cancellable startup, adds Codex 401 OAuth auto-refresh, hardens patch validation and pure-Rust patching, fixes interactive PTY prompts and Windows case-only renames, and upgrades the in-app updater with private staging, exclusive read-only handle locking across verification and launch, and a 10-second passive exit wait.

## Previous published installer: 0.2.42

[0.2.42: Google sign-in window, Vulkan GPU auto-upgrade, and UI polish](releases/v0.2.42.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_42_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Adds a visible Google sign-in window, no-browser code mode, and account switcher for Google Gemini CLI and Google Antigravity (`agy`), fixes Workspace Gemini CLI detection with single-flight cached probing and profile deduplication, automatically upgrades Agent 589 local models onto the Vulkan GPU engine on Start (with faster repacked CPU fallback kernels), moves the background progress indicator into the top title bar, improves alert contrast across light and dark themes, and removes artificial em-dashes and en-dashes across the desktop app.

## Previous published installer: 0.2.41

[0.2.41: One-click Download & update installer flow](releases/v0.2.41.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_41_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Adds a primary **Download & update** option in **Settings → Application → About us & updates** alongside **Download verified installer** that saves the verified installer directly into the user's `Downloads` folder (without clobbering existing files), launches the passive NSIS updating installer, closes IMPERIUM cleanly with a 3-second graceful exit wait in setup, and automatically relaunches the updated app.

## Previous published installer: 0.2.40

[0.2.40: Agent 589 Vulkan models, multi-provider parity, Clone builder tools and Main test runner](releases/v0.2.40.md) · **Published unsigned early-access installer** · [Verification](docs/RELEASE_0_2_40_STATUS.md) · [Downloads](docs/DOWNLOADS.md)

Overhauls the four optional Agent 589 local AI tiers (`Agent 589 Mini`, `Agent 589`, `Agent 589 Pro`, `Agent 589 Max`) with automatic Vulkan GPU acceleration and CPU fallback plus 32K to 64K `q8_0` contexts, adds Google Gemini CLI sign-in (`gemini` and `agy`) and built-in Perplexity API support, brings multi-provider and grouped Open Source Models selection to Studio, upgrades Clone agent editing and confined command tooling with pure-Rust patch fallbacks, and adds a human-only Zero-Trust **Test in Main** runner with host-side `.env` secret scrubbing.

## Prepared installer: 0.2.39

[0.2.39: Deactivated-key popup, period-end cancellation and same-plan reactivation](releases/v0.2.39.md) · **Prepared unsigned early-access installer** · [Verification](docs/RELEASE_0_2_39_STATUS.md)

Automatically deactivates keys when a canceled billing period ends and pops up a dedicated **License key deactivated** dialog to re-verify a reactivated key (reactivated strictly on its original plan and monthly/yearly cycle via the buyer management portal) or enter a new valid license key.

## Prepared installer: 0.2.38

[0.2.38: 3-day hardware-locked free trial and inline activation](releases/v0.2.38.md) · **Prepared unsigned early-access installer** · [Verification](docs/RELEASE_0_2_38_STATUS.md)

New PCs open immediately with a one-time 3-day (72-hour) hardware-locked free trial verified online against www.imperium589.world, then lock and require an activation email address and license key. Settings → Application → About us & updates displays trial status with inline key activation.

## Prepared installer: 0.2.37

[0.2.37: Activation email, key binding and 7-day transfer lock](releases/v0.2.37.md) · **Prepared unsigned early-access installer** · [Verification](docs/RELEASE_0_2_37_STATUS.md)

Requires both an activation email address and license key on first launch, binds each key to its first-linked email and one active PC, and supports in-app PC unlinking with a 7-day cooldown after moving to a new computer.

## Previous published installer: 0.2.36

[0.2.36: Keys activate on the Imperium site and stay on this PC](releases/v0.2.36.md) · **Published unsigned early-access installer** · [Downloads](docs/DOWNLOADS.md)

License keys are activated with the Imperium website. A saved key is kept through updates; keys used on another PC or from refunded or disputed purchases do not open the app.

## Previous published installer: 0.2.35

[0.2.35: This PC license key in Application settings](releases/v0.2.35.md) · **Published unsigned early-access installer** · [Downloads](docs/DOWNLOADS.md)

Application settings shows the license key stored for this PC. An update does not create a key.

## Previous published installer: 0.2.34

[0.2.34: License required before the app will run](releases/v0.2.34.md) · **Published unsigned early-access installer** · [Downloads](docs/DOWNLOADS.md)

The installed app asks for a purchased license key before any work starts. The key is bound to that PC. Version 0.2.33 remains the previous installer and does not include this gate.

## Previous published installer: 0.2.33

[0.2.33: Protected Windows credentials and dependency security fixes](releases/v0.2.33.md) · **Published unsigned early-access installer** · [Downloads](docs/DOWNLOADS.md)

Windows user-bound DPAPI key protection, atomic fail-closed provider storage and security dependency updates. Existing workflow controls, themes and verified manual updates remain. See the scoped verification and migration limits.

## Historical installers

[Earlier installer downloads and exact checksums](docs/INSTALLER_ARCHIVE.md) stay separate from the latest release. Original packages, notes and verification limits are preserved.

| Version | Recorded date | Focus | State |
| --- | --- | --- | --- |
| [0.2.45](releases/v0.2.45.md) | 2026-12-27 | Offline IDE editor depth, OS-sandboxed Claude and Grok CLIs, Minisign updater verification, and CI/CD QA | Latest installer |
| [0.2.44](releases/v0.2.44.md) | 2026-12-26 | Market-readiness release: CVE upgrades, Agent 589 Clone tools, IDE diffs and shortcuts, NSIS upgrade polish | Historical installer |
| [0.2.43](releases/v0.2.43.md) | 2026-12-26 | Platform-wide security hardening, agent reliability, Vulkan VRAM admission, and updater polish | Historical installer |
| [0.2.42](releases/v0.2.42.md) | 2026-12-04 | Google sign-in window, Vulkan GPU auto-upgrade, and UI polish | Historical installer |
| [0.2.41](releases/v0.2.41.md) | 2026-12-04 | One-click Download and update installer flow | Historical installer |
| [0.2.40](releases/v0.2.40.md) | 2026-12-04 | Agent 589 Vulkan models, multi-provider parity, Clone builder tools and Main test runner | Historical installer |
| [0.2.36](releases/v0.2.36.md) | 2026-11-23 | Keys activate on the Imperium site and stay on this PC | Historical installer |
| [0.2.35](releases/v0.2.35.md) | 2026-11-21 | This PC license key in Application settings | Historical installer |
| [0.2.34](releases/v0.2.34.md) | 2026-11-21 | License required before the app will run | Historical installer |
| [0.2.33](releases/v0.2.33.md) | 2026-10-17 | Windows credential protection and security dependencies | Historical installer |
| [0.2.32](releases/v0.2.32.md) | 2026-10-06 | A calmer settings notebook and one home for Agent 589 | Historical installer |
| [0.2.31](releases/v0.2.31.md) | 2026-10-06 | Working release discovery and verified manual updates | Historical installer |
| [0.2.30](releases/v0.2.30.md) | 2026-10-06 | The engineer's notebook | Historical installer |
| [0.2.29](releases/v0.2.29.md) | 2026-10-05 | Axiom branding and offline publisher policies | Historical installer |
| [0.2.28](releases/v0.2.28.md) | 2026-09-28 | Keep control of an active task | Historical installer |
| [0.2.27](releases/v0.2.27.md) | 2026-09-28 | Workspace recovery and clearer local checks | Historical installer |
| [0.2.26](releases/v0.2.26.md) | 2026-09-27 | Room to build, connected media and a grounded guide | Historical installer |
| [0.2.25](releases/v0.2.25.md) | 2026-09-27 | The Atelier and Agent 589 update | Historical installer |
| [0.2.24](releases/v0.2.24.md) | 2026-09-24 | Agent activity scrolling | Historical installer |
| [0.2.23](releases/v0.2.23.md) | 2026-09-24 | Free-form clone Keep/Revert demos | Historical installer |
| [0.2.22](releases/v0.2.22.md) | 2026-09-24 | Clone is the agent playground | Historical installer |
| [0.2.21](releases/v0.2.21.md) | 2026-09-24 | Clone write lease and Console auto-scroll | Historical installer |
| [0.2.20](releases/v0.2.20.md) | 2026-09-24 | Clone edit reactivation fix | Historical installer |
| [0.2.19](releases/v0.2.19.md) | 2026-09-24 | Lighter installer and provider reliability | Historical installer |
| [0.2.18](releases/v0.2.18.md) | 2026-09-24 | Guided builds and native setup | Historical installer |
| [0.2.17](releases/v0.2.17.md) | 2026-09-23 | Obsidian and Parchment | Historical installer |
| [0.2.15](releases/v0.2.15.md) | 2026-09-13 | First-use guidance and account setup | Historical installer and separate Mini preview ZIP |

The separate [0.2.15-axiom.1 legacy Mini branded refresh](releases/v0.2.15-axiom.1.md) has its own unsigned prerelease, exact archive identity and scoped [verification](docs/RELEASE_0_2_15_AXIOM_1_STATUS.md). It retains the original Data/model/runtime/setup and launcher, and does not replace the current installer or claim new model-quality/startup qualification.

The **0.2.15 Mini preconfigured preview** is an old app build, not a current portable edition. It retains its original archive identity and untested launcher/startup/relocation limits. See [Downloads](docs/DOWNLOADS.md#mini-preconfigured-preview).

## Unpublished work

These retained implementation milestones have notes but no published installer in this repository. A historical note is not a download.

| Version | Recorded date | Focus |
| --- | --- | --- |
| [0.2.16](releases/v0.2.16.md) | 2026-09-20 | Prompt reliability and policies; source-only checkpoint |
| [0.2.14](releases/v0.2.14.md) | 2026-09-13 | Planning replies and Mini limits |
| [0.2.13](releases/v0.2.13.md) | 2026-09-13 | Model-sized conversation history |
| [0.2.12](releases/v0.2.12.md) | 2026-09-13 | Identity and runtime prerequisites |
| [0.2.11](releases/v0.2.11.md) | 2026-09-13 | Blueprint and safe failure details |
| [0.2.10](releases/v0.2.10.md) | 2026-09-13 | Native Workspace context |
| [0.2.9](releases/v0.2.9.md) | 2026-09-13 | CPU Mini and durable activity |
| [0.2.8](releases/v0.2.8.md) | 2026-09-13 | Artifact integrity and recovery |
| [0.2.7](releases/v0.2.7.md) | 2026-09-11 | Persistent setup and provider login |
| [0.2.6](releases/v0.2.6.md) | 2026-09-10 | Automatic artifacts and skill input |
| [0.2.5](releases/v0.2.5.md) | 2026-09-10 | Evidence-based security checks |
| [0.2.4](releases/v0.2.4.md) | 2026-09-10 | Replayable guides and planning history |
| [0.2.3](releases/v0.2.3.md) | 2026-09-10 | Main path compatibility |
| [0.2.2](releases/v0.2.2.md) | 2026-09-10 | Skills, context and settings |
| [0.2.1](releases/v0.2.1.md) | 2026-09-10 | Guided native setup |
| [0.2.0](releases/v0.2.0.md) | 2026-09-10 | Project lifecycle, native setup and previews |
| [0.1.0](releases/v0.1.0.md) | 2026-08-21 | Desktop foundation |

[Release provenance](docs/RELEASE_PROVENANCE.md) explains note hashes and the difference between implementation records and verified packages.
