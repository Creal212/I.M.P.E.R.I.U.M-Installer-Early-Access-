# Privacy notice

Revision: **4 December 2026**

Publisher: **Axiom Risk Group LLC**, based in **Minnesota**
Contact: [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com)

## Scope and versions

This notice covers the I.M.P.E.R.I.U.M desktop application (current release **0.2.42**), this public distribution repository, the [product website](https://www.imperium589.world/), and the buyer-only [Account & Key Management portal](https://manage.imperium589.world/). Features and controls vary by release; current releases include offline policy notices in Settings and under `resources/legal`.

The local project workflow does not require uploading your codebase to Axiom Risk Group LLC. Local Agent 589 models run on your computer. Cloud or API connections send requests to the provider you choose; review the actual endpoint in Providers rather than trusting a display name.

## Local information

Depending on what you use, retained data on your PC includes prompts, attachments, answers, conversations, plans, and summaries; project paths, Clones, generated files, saved states, patch/rollback history, and scan findings; DPAPI-protected provider configuration/authentication state; license activation metadata; preferences, downloaded models, runtimes, skills, and local diagnostics.

Paths and logs can identify people or projects even when credentials are redacted. Not every conversation, export, log, or project file is encrypted. Protect your Windows account, backups, and synchronized folders.

## Trials, licensing, subscriptions, and email delivery

- **3-day free trial and license activation:** On a new Windows PC without a saved license key, the desktop app verifies a one-time 3-day (72-hour) hardware-locked free trial against `www.imperium589.world` using one-way SHA-256 hashes of the Windows machine identifier and local drive/BIOS hardware identifiers (never raw serial numbers or project files). When you activate or unlink a license key, the app sends the activation email, license key, and one-way PC identifier to our license service on `www.imperium589.world`.
- **Stripe billing & Checkout:** Active Individual ($29/mo or $290/yr) and Team (5+ seats from $115/mo or $1,150/yr) subscriptions are processed by **Stripe** (Checkout and Customer Billing Portal). Payment card details are handled directly by Stripe under the [Stripe Privacy Policy](https://stripe.com/privacy).
- **Private Vercel Blob storage:** Our license service stores Stripe subscription and customer references, buyer email, optional Team recipient emails, SHA-256 hashed license keys (never plaintext keys), first-activation emails, one-way PC and hardware hashes, unlink cooldown timestamps, and short-lived 6-digit verification code hashes in private **Vercel Blob** storage.
- **Transactional email via Resend:** License key emails, Team buyer summaries, and 6-digit management verification codes are sent through **Resend** under the [Resend Privacy Policy](https://resend.com/legal/privacy-policy).
- **Management portal session cookie:** Signing in at `manage.imperium589.world` sets a single short-lived `HttpOnly`, `SameSite=Strict`, `Secure` session cookie (`imp_mgr_sess`, 45-minute maximum lifetime, scoped to `/api/licenses/manage`). No advertising tracker or third-party analytics script is included.

## Network recipients

A selected cloud provider (such as Codex, Google Gemini CLI / Antigravity, Claude, OpenAI, Grok, Perplexity Sonar, or OpenRouter) receives your prompt, permitted history, selected attachments, relevant Clone excerpts, and tool results under that provider's terms. Clearing local history does not erase remote copies.

Supported image tools send a non-sensitive visual prompt through your selected account, and xAI video generation polls the selected account's remote job; provider charges or subscription allowances apply. Stop prevents local delivery but may not cancel an accepted remote job. Studio uses its selected connection and enabled tools rather than an unrelated project's offline setting; choose an offline model and disable network tools for local-only Studio work.

Enabled web tools contact target websites or search services. Optional Agent 589 model, Vulkan/CPU engine, WebView2, and in-app update downloads contact their respective hosts (including GitHub Releases for app updates), which receive ordinary connection metadata such as IP address and requested file.

The website and management portal run on **Vercel** ([Vercel Privacy Notice](https://vercel.com/legal/privacy-notice)). Browser preferences (theme, decorative motion, and guide state) stay in browser storage, and the website guide matches questions locally without sending them to an AI model or server. To display current release availability on Downloads and the Release journal, the website calls its own `/api/catalog` and `/api/installer` endpoints, which proxy public GitHub release metadata server-side. Direct links to **GitHub** ([GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)) or the optional **Discord** community ([Discord Privacy Policy](https://discord.com/privacy)) connect your browser directly to those services when clicked; no Discord widget or tracking script is embedded.

## Support, retention, and deletion

Emailing [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com) shares your message and attachments with our support mailbox. Do not send passwords, API keys, device codes, or confidential project files. Report security vulnerabilities privately via [SECURITY.md](SECURITY.md).

Local app data normally lives in your profile's `.aivault` folder or configured data location. Normal upgrades and one-click **Download & update** preserve user data and saved license state; uninstalling does not automatically erase all user projects or `.aivault` records. Subscription and billing records may be retained as needed to operate active licenses, prevent abuse, resolve disputes, or meet legal obligations.

## Choices and rights

Choose providers carefully, limit attachments, review Vault Gate exclusions and Skills permissions, and use offline local models where appropriate. Rights depend on location and applicable law (including Minnesota statutory rights where applicable, see [Minnesota Statutes 325M.13](https://www.revisor.mn.gov/statutes/cite/325M.13)). Contact [axiomrisksupport@gmail.com](mailto:axiomrisksupport@gmail.com) for access, correction, deletion, or privacy appeals, without sending unnecessary sensitive documents. Privacy disclosures reflect actual practices consistent with [FTC guidance](https://www.ftc.gov/policy/advocacy-research/tech-at-ftc/2024/01/ai-companies-uphold-your-privacy-confidentiality-commitments).
