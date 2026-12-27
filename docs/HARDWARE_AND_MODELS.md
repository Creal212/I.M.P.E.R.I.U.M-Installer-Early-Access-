# Hardware and Agent 589 local models

The **0.2.45** installer (~33 MB) contains zero bundled model weights; all four Agent 589 local models are optional in-app downloads in **Settings → Agent 589 → Local AI**. No large portable archive is implied.

Choose **Download & Start** on any tier. On first launch, Imperium automatically fetches the verified **llama.cpp Vulkan GPU engine** (~35 MB for NVIDIA, AMD, and Intel Arc) when a compatible GPU is detected, or falls back automatically to the verified CPU engine (with repacked AVX2/AVX-512 quantization kernels and physical-core thread sizing). On 0.2.42+, starting a model also automatically upgrades older CPU-only setups onto Vulkan when a compatible GPU is available, and 0.2.43 adds VRAM-aware GPU admission, post-stop GPU cache invalidation, and cancellable startup. The installer embeds the Microsoft Edge WebView2 bootstrapper if that runtime is missing. Local inference runs offline once model weights and engine files are downloaded.

| Tier | Selected model | Quantization | Download size | AI memory budget | Context window | Role |
| --- | --- | --- | --- | --- | --- | --- |
| **Agent 589 Mini** | Qwen3.5 4B | Q4_K_M | 2.6 GiB | 6 GiB | 32K (`q8_0` KV) | Fast edits, chat, and low-memory laptops |
| **Agent 589** | Qwen3.5 9B | Q4_K_M | 5.3 GiB | 10 GiB | 32K (`q8_0` KV) | Everyday Workspace coding, tool calls, and patches |
| **Agent 589 Pro** | GPT-OSS 20B | MXFP4 | 11.3 GiB | 16 GiB | 64K (`q8_0` KV) | Deeper architectural reasoning, refactors, and Blueprint |
| **Agent 589 Max** | Qwen3-Coder 30B-A3B Instruct | Q4_K_M (3B active MoE) | 17.3 GiB | 24 GiB | 64K (`q8_0` KV) | Full-repository coding agent tasks |

These are **memory budgets available to AI** after Windows and open applications, plus at least **2 GiB of reserved Windows headroom**. Every tier uses `q8_0` KV-cache quantization for 32K to 64K token context windows and 4K to 8K token output ceilings. **Settings → Agent 589 → Local AI** checks live free RAM and GPU support on your PC and displays a hardware-fit badge on each card before downloading. An allowance estimate is not a performance guarantee.

Only **one app-managed local Agent 589 model runs at a time** so background weights never exhaust system RAM. Starting another tier cleanly stops the active model first, downloading a different tier does not interrupt the running model, and pressing **Stop** unloads the model completely from memory. Connected cloud subscriptions (Codex, Google Gemini CLI / Antigravity), cloud APIs (Claude, OpenAI, Grok, Perplexity Sonar, OpenRouter), and external local servers (Ollama, LM Studio, custom OpenAI-compatible endpoints) are managed separately and require minimal local RAM.

Older retained releases (0.2.15 through 0.2.39) and the legacy 0.2.15 Mini ZIP used earlier Granite/Qwen2.5/Devstral Lite and Core labels; those names are retired in the 0.2.40+ Vulkan lineup.

These local models provide text and code assistance. Image, audio, and video generation require compatible cloud models/providers in Studio (Chat) and enabled host tools. Skills do not add a missing engine or grant access outside the Clone. Review and test all generated code; runtime readiness is not a coding-quality certificate.

## Recorded local offline benchmark (reproducible)

The reproducible 100% offline harness (`apps/desktop/scripts/benchmark-agent589.mjs`) tests locally installed Agent 589 GGUF models against synthetic temporary Clone tasks (structured JSON tool call, targeted bug-fix code patch, and context-grounded Q&A) with zero network access or real project reads. Below is a verified run on the installed **CPU fallback engine** (`llama-b10809-cpu-x64`, 8 threads, 4096 context) on an AMD Ryzen 7 9850X3D (46.8 GiB RAM, Windows 11 x64):

| Tier & model | Engine tested | Cold start | Avg TTFT | Prompt eval | Generation | Tasks passed |
| --- | --- | --- | --- | --- | --- | --- |
| **Agent 589 Mini** (Qwen3.5 4B Q4_K_M, 2.55 GiB) | CPU fallback (`llama-b10809-cpu-x64`) | 2.52 s | 1.51 s | 111.35 tok/s | 15.84 tok/s | 3 / 3 (JSON tool call, bug-fix patch, grounded Q&A) |

Vulkan GPU throughput on discrete NVIDIA, AMD, and Intel Arc GPUs is significantly higher than CPU fallback; multi-GPU Vulkan benchmarks across all four tiers and external cloud provider accounts remain to be published as additional hardware runs are recorded.

[Downloads](DOWNLOADS.md) · [Exact 0.2.45 release limitations](RELEASE_0_2_45_STATUS.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)
