# Getting started

## Install and start your 3-day free trial

Read [Downloads](DOWNLOADS.md) for the exact **0.2.45** version, SHA-256 checksum, and signing status. A repository archive is not the app. The installer (~33 MB) targets Windows x64; suitable Windows/WebView2 support, storage, and model hardware are needed.

Every new Windows PC starts automatically with a one-time **3-day (72-hour) hardware-locked free trial** inside the app with no credit card required upfront. Subscribe anytime on [imperium589.world/#downloads](https://www.imperium589.world/#downloads) (Individual or Team) and enter your activation email and license key in **Settings → Application → About us & updates** (or at the activation prompt once the trial ends). Manage keys, seats, and invoices anytime via 6-digit email verification on [manage.imperium589.world](https://manage.imperium589.world/).

## Choose a local or cloud model

- **Local Agent 589 Vulkan models:** Open **Settings → Agent 589 → Local AI** to view live hardware-fit badges for **Agent 589 Mini** (6 GiB), **Agent 589** (10 GiB), **Agent 589 Pro** (16 GiB), and **Agent 589 Max** (24 GiB). Click **Download & Start** on any fitting tier. On first launch, Imperium automatically fetches the verified Vulkan GPU engine (~35 MB for NVIDIA, AMD, and Intel Arc) or falls back to the verified CPU engine. Only one local model runs at a time; pressing **Stop** unloads it completely. See [Hardware and models](HARDWARE_AND_MODELS.md).
- **Cloud accounts, APIs, and external local servers:** Open **Settings → Connections → Providers** to sign in with Codex or Google Gemini CLI / Antigravity (`Sign in with Google (window)` or `No browser on this PC` code mode), add API keys for Claude, OpenAI, Grok, Perplexity Sonar, or OpenRouter, or connect Ollama, LM Studio, or a custom OpenAI-compatible local endpoint. Keep account codes and keys private.

## Import or create a project

1. Import an existing folder/ZIP you are authorized to use, or create a new project.
2. Review Vault Gate findings and exclusions. Sensitive `.env` files and credentials stay out of the Clone by default while normal source files and assets come through cleanly.
3. Let Imperium prepare the isolated **Clone** while your **Main** folder stays untouched. If import fails, follow its recovery message; do not delete Main.
4. Open **Workspace** and confirm the active project, provider, and model.

Describe the outcome you want in everyday language. Workspace agents receive full Clone editing and allowlisted terminal tools automatically on current builds.

## Review, test in Main, and apply

Inspect unified diffs in **Change Review** (works even in folders without Git). When you need to verify an agent's work against live APIs or databases, run human-only **Test in Main** from the Preview panel while Rust scrubs raw, URL-encoded, and base64 `.env` secret values before logs reach the UI.

Applying a reviewed patch to Main is always an explicit human step. Applied history and rollback snapshots are separate from Clone states; inspect the conflict preview before rolling back and keep independent backups.

## Studio, Blueprint, and updates

- **Workspace** is confined strictly to the active Clone (never Main, never `.env` secrets, and never external folders) and can receive and inspect attached images or videos as inputs, redirecting image and video generation to Studio.
- **Studio** supports both current-project context chats and standalone personal chats, PDF/image analysis, and image or video generation with capable connected models across local Agent 589 tiers, cloud providers, and grouped Open Source Models without modifying your Main repository.
- **Blueprint** develops project-scoped requirements and architecture plans before handing off to Workspace.
- **One-click updates:** Open **Settings → Application → About us & updates**, click **Check now**, and select **Download & update** (stages the SHA-256-verified installer privately under `%LOCALAPPDATA%\IMPERIUM\updates\` with a 10-second graceful exit wait, or choose **Download verified installer** to save manually).

Need help? Join the [Axiom Labs Discord](https://discord.gg/nKqzD9DTUJ), see [Support](SUPPORT.md), or email [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com).
