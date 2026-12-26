# 0.2.43 release verification

Recorded **2026-12-26**. The installer was built locally and its byte length and SHA-256 were calculated from that file. Published to both `www.imperium589.world` and the official GitHub Release for `Creal212/I.M.P.E.R.I.U.M-Installer-Early-Access-`.

| Field | Evidence |
| --- | --- |
| Filename | `I.M.P.E.R.I.U.M_0.2.43_x64-setup.exe` |
| Bytes | 34,808,682 |
| SHA-256 | `4e52548d65fcc4dd8fec3a157cde535ce2d45c8bef6d131eafea104e64b0e60a` |
| App version | 0.2.43 |
| Installer / app Authenticode | NotSigned / NotSigned |
| Fresh physical-device installation / real-data upgrade | NOT EVALUATED |

All 44 stages of the local release regression passed before this package was bundled, and post-build `release:verify` verified all 138 UI asset hashes and 17 bundled resource hashes. Version 0.2.43 completes a two-pass full-platform security, reliability, and UX audit across the desktop app, Rust workspace, and licensing stack: adds host-authorized multi-window creation with split window capabilities, removes dead unreviewed `queue_apply` and client-minted capability overrides, hardens Clone command execution and Test in Main env/Job Object isolation while preserving host toolchain caches, fixes Windows verbatim path dispatch for npm subscription CLIs (`gemini.cmd`, `grok.cmd`, `claude.cmd`), fixes Perplexity and custom API-key credential routing and LM Studio VLM model discovery, adds Vulkan VRAM-aware admission with post-stop GPU cache invalidation and cancellable startup, adds automatic Codex 401 token refresh, hardens patch validation (`copy from`/`copy to`, symlink/gitlink modes, CRLF/trailing newlines), fixes interactive PTY prompt delivery and Windows case-only `move_file` renames, and hardens the in-app updater with private staging, exclusive read-only handle locking across SHA-256 verification and spawn, and a 10-second passive exit wait. The Tauri updater signature was not produced because no updater private key was configured; Imperium's update check verifies installers by SHA-256.

[Release notes](../releases/v0.2.43.md)
