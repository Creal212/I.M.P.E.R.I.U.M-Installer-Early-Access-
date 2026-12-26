# Known limitations

- AI may misunderstand requests, omit steps, invent facts, produce incorrect code, lose context, or violate requested formatting. A response is not a correctness pass.
- Local model speed and coding quality depend on the selected Agent 589 tier (Mini, Agent 589, Pro, or Max), Vulkan GPU / CPU hardware, and available RAM. Runtime readiness is not a coding-quality certificate.
- Provider login, API access, task execution, and media entitlement differ by provider. Connecting an account does not guarantee image or video generation.
- Security checks and Vault Gate exclusions cover inspected material and recorded rules. Unsupported, missing, or deferred files can limit coverage; automated scanning does not guarantee absence of secrets or vulnerabilities.
- Shadow Verify is experimental; temporary stand-ins do not validate real production services. Human-triggered Test in Main scrubs `.env` secrets from UI logs, but you should still review commands and keep backups.
- Artifacts need actual verified bytes. Unsupported formats or missing engines may prevent delivery.
- Apply and rollback can stop on conflicts, changed folder identity, missing evidence, or overlapping edits. Rollback snapshots are not a replacement for independent backups or Git.
- Only one app-managed local Agent 589 model runs at a time; larger tiers (Pro 16 GiB, Max 24 GiB) require adequate free RAM plus 2 GiB headroom for Windows.
- The **0.2.44** installer is an unsigned early-access Windows x64 build. Fresh-device installation, real-data upgrade qualification, and exhaustive live testing across every third-party provider account are incomplete; read its [exact signing and package status](DOWNLOADS.md) and [0.2.44 evidence](RELEASE_0_2_44_STATUS.md).
- Online verification against `www.imperium589.world` is required to start the one-time 3-day free trial, activate or unlink a license key, and re-verify active subscriptions.
- The legacy 0.2.15 Mini preconfigured preview ZIP is packaging-checked but unlaunched; actual model startup, first-run, and relocation are untested. Agent 589 portable and Agent 589 Max portable editions remain planned without qualified packages.

[Support](SUPPORT.md) · [Release status](RELEASE_STATUS.md)
