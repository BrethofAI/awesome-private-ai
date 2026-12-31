# awesome-private-ai

> AI tools that treat your data as yours. **Privacy by architecture, not by policy page.**

Maintained by [Brethof AI](https://brethof.ai). Companion to
[awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai) and
[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt).

## Why this list exists — and how it differs from awesome-local-ai

> **`local` ≠ `private`.** A local tool that phones home isn't private.
> A self-hosted cloud service that you control on your hardware *is*.

[awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai) is
strict about *where the math runs*. This list is broader: tools that
protect data sovereignty by **architecture** — local, self-hosted,
cryptographically isolated, or contractually no-retention with audit
trail. A privacy-respecting cloud service belongs here. A local tool
that exfiltrates telemetry doesn't.

Privacy is not yes-or-no, so every tool here sits on one rung of a
ladder, and the list is ordered by it:

1. **On your device** — nothing leaves the machine.
2. **On your server** — you host the whole stack; the vendor never sees
   your data.
3. **Can't see, provably** — hosted, but cryptography keeps the operator
   out (hardware enclaves you can verify, end-to-end encryption).
4. **Sees it to process it, keeps none of it** — the service must read
   your data to work, and is built and bound not to keep it or train on
   it. To be listed at this level a tool must show all three:
   (a) a written no-retention / no-training commitment in its terms, not
   just a marketing page; (b) whatever it stores is on your machine or
   encrypted under a key only you hold; (c) a data flow you can check —
   a source-available client or a documented architecture.

**Sees it and keeps it** is the rung we don't list. A local tool that
sends your data home doesn't make level 1 either.

Each entry also says what still leaves the machine — telemetry defaults,
update checks, optional cloud features — and how to turn it off.

We keep only the best of each kind; the rest is in
[The Global Almanac](https://theglobalalmanac.com/).

We list both **architectures** and **vendors / tools** that implement
them. Be skeptical of any vendor's claim — verify against their own
terms of service and source when in doubt.

<!-- github-only -->
## Legend

- 🏠 on-device · 🏗️ self-hosted · ☁️ hosted (with privacy claims)
- 🔓 open source · 🔒 closed source
- 📜 audited · ❓ unaudited
- 🆓 free · 💰 paid · 🆓💰 mixed
- 🇪🇺 EU-hosted (often relevant for GDPR-sensitive workloads)
- 🆕 new — listed in the last 60 days
<!-- /github-only -->

<!-- LIST:START -->
## Contents

- [Level 1 — On Your Device](#level-1-—-on-your-device) (9)
- [Level 2 — On Your Server](#level-2-—-on-your-server) (9)
- [Level 3 — Can't See, Provably](#level-3-—-can't-see-provably) (5)
- [Level 4 — Processes, Never Stores](#level-4-—-processes-never-stores) (2)
- [Open-Weights Models You Can Audit](#open-weights-models-you-can-audit) (9)
- [Privacy Auditing Tools](#privacy-auditing-tools) (8)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Level 1 — On Your Device

Nothing leaves the machine — the strongest guarantee there is. The full catalog of local tools lives in [awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai); these are the ones whose privacy story we checked.

- **[Brethof Voice Pro](https://brethof.ai/voice/)** — 🏠 🔒 💰  
  Voice-to-text, translation and subtitles that never leave your machine: audio, transcripts, translations and personal training data stay local. 30 transcription languages (+22 Chinese dialects), offline translation across 38, SRT/VTT subtitles, a voice keyboard, an MCP server for agents. The network sees a licence key and a version string at launch, and nothing once the update check is off and the models are on disk. *Disclosure: maintained by us.*
- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 🆕 🏠 🔓 🆓  
  Image, video and audio generation on your own graphics card. GPL-3.0. Its optional partner nodes call hosted models, so leave those out to keep everything on the machine.
- **[Handy](https://github.com/cjpais/Handy)** — 🆕 🏠 🔓 🆓  
  Press a shortcut, speak, and the text appears in any app. Transcription works completely offline. MIT.
- **[Jan](https://jan.ai)** — 🏠 🔓 🆓  
  Open-source (Apache-2.0) desktop chat that works fully offline; conversations and logs stay on your computer unless you choose a remote API. It checks jan.ai/GitHub for updates; usage analytics are opt-in at first launch.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — 🏠 🔓 🆓  
  The C/C++ inference engine most local tools build on, with an OpenAI-compatible server (`llama serve` / llama-server) and a built-in web UI. MIT, no account, no telemetry; the network is touched only when you pull models from Hugging Face (`-hf`, or a download you start in the web UI), connect an MCP server you added, use the installer, or turn on an option that is off by default: the web UI's "Use the Hugging Face Hub API" (model details and avatars from huggingface.co) or "Enable Discover Models" (also the llama.app catalog), or the experimental `--connect` remote access (v0.8.0), which announces the server on public WebTorrent trackers and uses Google STUN servers to open a peer-to-peer tunnel.  
  <sub>★ 141k · v1.2.0 (2026-12-16)</sub>
- **[LM Studio](https://lmstudio.ai)** — 🏠 🔒 🆓  
  Desktop app for running local models (plus the newer Bionic agent app); chats and documents stay on your machine when you use local models, no account needed. Closed source (CLI, SDKs and MLX engine are MIT). It still sends update checks and model searches to LM Studio, and sells optional paid cloud models (Bionic+/Pro) — the free tier is local.
- **[Ollama](https://ollama.com)** — 🏠 🔓 🆓  
  Local LLM runtime, MIT, no account needed for local models. Its cloud features (cloud models, web search) are on by default — for local-only, set OLLAMA_NO_CLOUD=1 or "disable_ollama_cloud": true in ~/.ollama/server.json. The macOS/Windows app auto-downloads updates.
- **[PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai)** — 🆕 🏠 🔓 🆓 iOS Android  
  Runs language models on your phone, with no account. MIT. Chats leave the phone only through features you switch on, such as web search or a remote server; the app still contacts the network for model downloads and device rules.
- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** — 🏠 🔓 🆓  
  Whisper speech recognition fully offline on-device, including phones. MIT.  
  <sub>★ 56.5k · v1.9.6 (2026-11-23)</sub>

## Level 2 — On Your Server

You run the whole stack on hardware you control, so the vendor never sees your data. Watch the defaults: several phone home for telemetry until you switch it off, and each entry says how.

- **[Anything LLM](https://anythingllm.com)** — 🏠 🏗️ 🔓 🆓  
  Self-hosted workspace with built-in RAG over your documents, MIT. Anonymous telemetry (PostHog) is ON by default — turn it off with DISABLE_TELEMETRY=true or under Privacy in the app.
- **[Immich](https://immich.app/)** — 🏗️ 🔓 🆓  
  Self-hosted photo and video library; face recognition, CLIP search and OCR run in your own machine-learning container. Leaves the server by default: a new-version check, map tiles from tiles.immich.cloud, and a one-time ML model download from Hugging Face — all can be switched off in the config. AGPL-3.0.
- **[LibreChat](https://github.com/LibreChat-AI/LibreChat)** — 🏗️ 🔓 🆓  
  Multi-model chat platform (MIT), owned by ClickHouse since Nov 2025. No vendor telemetry; logs stay on your server unless you point OpenTelemetry/Langfuse somewhere.  
  <sub>★ 48.7k · last push 2026-12-28</sub>
- **[LocalAI](https://localai.io)** — 🏠 🏗️ 🔓 🆓  
  OpenAI- and Anthropic-compatible server for text, voice, image, video and agents (MIT). No telemetry; only model/backend downloads from its gallery leave the box.
- **[Open Notebook](https://github.com/lfnovo/open-notebook)** — 🏗️ 🔓 🆓  
  Self-hosted, open-source alternative to NotebookLM (MIT), with your own model backends and no cloud dependency.  
  <sub>★ 43.3k · v1.16.0 (2026-11-29)</sub>
- **[Open WebUI](https://openwebui.com)** — 🏗️ 🆓  
  Self-hosted chat UI for local + remote LLMs; pair it with Ollama or any OpenAI-compatible backend. Source-available since v0.6.6 (Apr 2025): BSD-3 plus a branding clause (over 50 users in 30 days may not remove the branding without permission); its docs say it is not OSI open source. Telemetry off in the official image, but it checks GitHub for updates by default — ENABLE_VERSION_UPDATE_CHECK=false or OFFLINE_MODE=true. Core is free; Terminals needs an enterprise licence.
- **[RAGFlow](https://github.com/infiniflow/ragflow)** — 🏗️ 🔓 🆓  
  Self-hosted RAG engine with agents (Apache-2.0); you host the whole stack in Docker and can pair it with local models.  
  <sub>★ 96k · v1.1.0 (2026-12-07)</sub>
- **[SearXNG](https://github.com/searxng/searxng)** — 🆕 🏗️ 🔓 🆓  
  Self-hosted metasearch that neither tracks nor profiles its users; the usual web search for a private AI setup. The search engines it asks still see the query, coming from your server. AGPL-3.0.
- **[vLLM](https://docs.vllm.ai)** — 🏗️ 🔓 🆓  
  High-throughput LLM serving you run yourself — no per-token middleman. Sends anonymous usage stats (hardware, model architecture, config) by default; opt out with VLLM_NO_USAGE_STATS=1 or DO_NOT_TRACK=1.

## Level 3 — Can't See, Provably

Hosted, but the operator is locked out by cryptography, not by promise: end-to-end encryption, or a hardware enclave whose running code your client verifies before it sends anything.

- **[Confer](https://confer.to/)** — ☁️ 🆓 💰  
  AI chat from Signal's founder: history encrypted with passkey-derived keys that never leave your device; prompts are encrypted from your device into a confidential VM whose attestation the client checks against a public transparency log first; reproducible builds. Leaves the machine: product analytics to Confer's own API (pageviews, login events, timezone, user ID), and connectors (Gmail, Calendar) call Google from the client. Server source published without a licence. Free tier 20 messages a day; membership $34.99/month.
- **[Ente Photos](https://ente.com)** — ☁️ 🏗️ 🏠 🔓 📜 🇪🇺 🆓 💰  
  End-to-end encrypted photo storage whose AI search (faces, scenes) runs on your device; the server only ever holds ciphertext and can be self-hosted. AGPL-3.0.
- **[Maple (OpenSecret)](https://github.com/MaplePrivacyLabs/Maple)** — ☁️ 🔓 🆓 💰  
  Private AI chat: messages encrypted on device, decrypted only inside attested AWS Nitro Enclaves; the client checks signed measurements first. From there, inference goes only to GPU-TEE providers whose attestation the enclave checks first: Tinfoil and Continuum (Edgeless Systems' Privatemode). Leaves the enclaves: web search (on by default, toggle in the chat box) sends the model's search queries and opened URLs to Kagi; the desktop app checks for updates at launch and hourly (updates.trymaple.ai, GitHub fallback; can be turned off in settings). Hosted, needs an account.  
  <sub>★ 165 · v3.4.14 (2026-12-22)</sub>
- **[Privatemode](https://www.privatemode.ai/)** — ☁️ 🔓 🆓 💰 🇪🇺  
  Confidential-computing AI API and chat from Edgeless Systems (Germany) on AMD SEV-SNP / Intel TDX / NVIDIA H100-B200 confidential computing; the client-side proxy or SDK verifies remote attestation before any prompt is sent. Prompts are not stored or trained on; the web app keeps history in the browser. Leaves the machine: IP, timestamps, API key and token usage (up to 90 days; per-key usage kept for billing). Proxy and chat client MIT, core source-available for audit. EU-hosted.
- **[Tinfoil](https://tinfoil.sh)** — ☁️ 🔓 💰  
  Confidential-computing inference for open models: the client verifies the enclave's attestation against open-source code in transparency logs, then encrypts end-to-end to it — isolated from the host operator. Hosted.

## Level 4 — Processes, Never Stores

These services have to read your data to do their job. What earns a place here is what happens next: a written no-retention, no-training commitment; nothing stored except on your machine or under a key only you hold; and a data flow you can check.

- **[Brethof Brain](https://brethof.ai/brain/)** — ☁️ 🆓 💰  
  Memory for AI agents that processes your conversations and stores none of them on our side: our hub reads each exchange to curate it and keeps none of it. The memory itself lives on your machine (local edition), or encrypted in Germany under a passphrase only you hold (hosted) — ciphertext to everyone, us included, while locked. Processing runs on secure compute in Zurich; the model provider is bound by contract not to log, retain or train. The client is source-available: read every line and see what leaves. Disclosure: maintained by us.
- **[Lumo (Proton)](https://lumo.proton.me)** — ☁️ 🔓 🇪🇺 🆓 💰  
  Proton's AI assistant: its Terms bar using your chats to improve the service and say content is zero-access encrypted once processed; saved chats live on your device and sync with zero-access encryption. Runs on Proton-controlled servers in the EU; the apps are open source (the backend is not). Optional web search sends a simplified query to partner APIs. Guest use needs no account.

## Open-Weights Models You Can Audit

Closed weights = closed privacy story. Public weights let you read what the model is, run it offline, and verify there's no hidden phone-home in the inference path.

- **[DeepSeek V4.1](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)**  
  Open weights under MIT (V4.1-Flash, September 2026), text and images with a context of up to 1M tokens. Run the weights on your own server; deepseek.com is the hosted service.
- **[Gemma 4](https://deepmind.google/models/gemma/)**  
  Google's open-weights family; Gemma 4 (April 2026; 12B added June 2026) is Apache-2.0 and not gated.
- **[GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)**  
  Z.AI's open-weights flagship (December 2026). MIT-style licence with one condition: model-as-a-service businesses with over $1B yearly revenue must pass a Z.AI security review. The smaller GLM-5.3-Flash is plain MIT.
- **[Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)**  
  Moonshot AI's open-weights model (November 2026), 2.8T parameters, so it needs a server. Modified MIT: model-as-a-service businesses above $20M yearly revenue need a separate agreement, and products over 100M monthly users or $20M monthly revenue must display "Kimi K3.1-Pro". Internal use is exempt.
- **[Mistral Large 4](https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B)**  
  Mistral's open-weights flagship (September 2026), 1T parameters, so it needs a server. Free for your own use; offering it to others as a model service needs a commercial licence from Mistral. For plain Apache-2.0, take the older Mistral Small 4.
- **[Muse Glimmer (Meta)](https://huggingface.co/meta-models/Muse-Glimmer-30B)**  
  Meta's current open-weights line (30B, August 2026), Apache-2.0 and not gated — unlike Llama 4, whose custom licence needs manual download approval.
- **[Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)**  
  Multilingual ASR model (0.6B / 1.7B, open weights). Powers transcription in Brethof Voice Pro.  
  <sub>★ 4.1k · last push 2026-06-26</sub>
- **[Qwen4](https://huggingface.co/Qwen/Qwen4-35B-A3B)**  
  Alibaba's current open-weights generation (December 2026). Qwen4-35B-A3B is Apache-2.0, takes text and images, and has a 1M-token context; small enough for a good home graphics card. The older Qwen3.8-27B is Apache-2.0 too.
- **[Whisper](https://github.com/openai/whisper)**  
  OpenAI's open-weights speech recognition, MIT. No model newer than large-v3-turbo (October 2024), but the repo is maintained.  
  <sub>★ 116.3k · v20250625 (2025-06-26)</sub>

## Privacy Auditing Tools

Verify the claims of vendors you have to use.

- **[Exodus Privacy](https://exodus-privacy.eu.org)** — 🔓 🆓 🇪🇺  
  Static analysis of Android apps' tracker libraries.
- **[Little Snitch](https://www.obdev.at/products/littlesnitch/)** — 🔒 💰 🆓 🍎 🐧  
  The de-facto standard for spotting what an app sends home. macOS, and since 2026 a Linux edition (eBPF component and web UI GPL-2.0, daemon free but proprietary).
- **[LuLu](https://objective-see.org/products/lulu.html)** — 🆕 🔓 🆓 🍎  
  Free, open-source macOS firewall that asks before an unknown program connects out. GPL-3.0.
- **[mitmproxy](https://mitmproxy.org)** — 🔓 🆓  
  Intercept-and-inspect HTTP/S traffic. See what an "offline" tool actually sends home.
- **[OpenSnitch](https://github.com/evilsocket/opensnitch)** — 🔓 🆓 🐧  
  Application-level firewall for Linux. Confirm a desktop AI tool isn't talking to anyone.  
  <sub>★ 14.5k · v1.8.0 (2025-12-15)</sub>
- **[Pi-hole](https://github.com/pi-hole/pi-hole)** — 🆕 🏗️ 🔓 🆓 🐧  
  Blocks trackers for the whole network and logs every DNS lookup, so you can see which domains an AI app asks for.
- **[Portmaster](https://safing.io/)** — 🔓 🆓 💰 🐧  
  Application firewall that shows and blocks every connection per app — see what your AI tools contact. Windows and Linux. Leaves the machine: signed updates and blocklist/GeoIP data download automatically, and DNS goes to Cloudflare over DoT by default (configurable). Network history and the SPN relay are paid. GPL-3.0.
- **[Wireshark](https://www.wireshark.org)** — 🔓 🆓  
  Packet capture and analysis. Last-resort proof of what crosses the network.

<!-- LIST:END -->

## Related work

- **[awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai)** — Stricter "100% on-device" filter.
- **[awesome-llms-txt](https://github.com/BrethofAI/awesome-llms-txt)** — Tool discovery for AI agents.
- **[awesome-linux-for-ai](https://github.com/BrethofAI/awesome-linux-for-ai)** — Linux distros for the self-hosted privacy-respecting AI stack.
- **[awesome-mcp-servers](https://github.com/BrethofAI/awesome-mcp-servers)** — MCP servers; the permission-tag column there matches the privacy filter here.

## Contributing

A tool is here because we would tell a friend to look at it, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it a must-see. Say which level of the ladder it
reaches and link the evidence: repository, terms, whitepaper. Mistakes and dead links are welcome as issues too.
Entries live as one YAML file each under `entries/`; this README is
generated from them.

**You made the tool?** This list is our own choice, so we don't take
submissions from makers here. Your place is with our two sister projects,
which are open to every working product: add it to
[The Global Almanac](https://theglobalalmanac.com/), the catalog, and
launch it on [Debut Week](https://debutweek.com/submit/), where new software
starts every Monday.

## License

[MIT](LICENSE).

---

Maintained by **[Brethof AI](https://brethof.ai)** — AI tools built for
people who take their data seriously.
