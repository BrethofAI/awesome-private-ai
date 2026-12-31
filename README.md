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
- [Level 2 — On Your Server](#level-2-—-on-your-server) (6)
- [Level 3 — Can't See, Provably](#level-3-—-can't-see-provably) (4)
- [Level 4 — Processes, Never Stores](#level-4-—-processes-never-stores) (2)
- [Open-Weights Models You Can Audit](#open-weights-models-you-can-audit) (5)
- [Privacy Auditing Tools](#privacy-auditing-tools) (8)

<!-- The list below is generated from entries/*.yaml by scripts/gen_awesome_readme.py. Edit the YAML, not this section. -->

## Level 1 — On Your Device

Nothing leaves the machine — the strongest guarantee there is. The full catalog of local tools lives in [awesome-local-ai](https://github.com/BrethofAI/awesome-local-ai); these are the ones whose privacy story we checked.

- **[Brethof Voice Pro](https://brethof.com/voice/)** — 🏠 🔒 💰  
  Live dictation, translation, transcription and subtitles whose audio and text never leave your machine; there is no cloud mode and no telemetry. What does reach the network: sign-in, a licence check (licence, machine identity and a one-way hardware hash), an update check and the model downloads you start. A paid licence works offline for 14 days after its last check.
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

- **[vLLM](https://docs.vllm.ai)** — 🏗️ 🔓 🆓  
  High-throughput LLM serving you run yourself — no per-token middleman. Sends anonymous usage stats (hardware, model architecture, config) by default; opt out with VLLM_NO_USAGE_STATS=1 or DO_NOT_TRACK=1.
- **[Open WebUI](https://openwebui.com)** — 🏗️ 🆓  
  Self-hosted chat UI for local + remote LLMs; pair it with Ollama or any OpenAI-compatible backend. Source-available since v0.6.6 (Apr 2025): BSD-3 plus a branding clause (over 50 users in 30 days may not remove the branding without permission); its docs say it is not OSI open source. Telemetry off in the official image, but it checks GitHub for updates by default — ENABLE_VERSION_UPDATE_CHECK=false or OFFLINE_MODE=true. Core is free; Terminals needs an enterprise licence.
- **[Immich](https://immich.app/)** — 🏗️ 🔓 🆓  
  Self-hosted photo and video library; face recognition, CLIP search and OCR run in your own machine-learning container. Leaves the server by default: a new-version check, map tiles from tiles.immich.cloud, and a one-time ML model download from Hugging Face — all can be switched off in the config. AGPL-3.0.
- **[RAGFlow](https://github.com/infiniflow/ragflow)** — 🏗️ 🔓 🆓  
  Self-hosted RAG engine with agents (Apache-2.0); you host the whole stack in Docker and can pair it with local models.  
  <sub>★ 96k · v1.1.0 (2026-12-07)</sub>
- **[SearXNG](https://github.com/searxng/searxng)** — 🆕 🏗️ 🔓 🆓  
  Self-hosted metasearch that neither tracks nor profiles its users; the usual web search for a private AI setup. The search engines it asks still see the query, coming from your server. AGPL-3.0.
- **[Open Notebook](https://github.com/lfnovo/open-notebook)** — 🏗️ 🔓 🆓  
  Self-hosted, open-source alternative to NotebookLM (MIT), with your own model backends and no cloud dependency.  
  <sub>★ 43.3k · v1.16.0 (2026-11-29)</sub>

## Level 3 — Can't See, Provably

Hosted, but the operator is locked out by cryptography, not by promise: end-to-end encryption, or a hardware enclave whose running code your client verifies before it sends anything.

- **[Tinfoil](https://tinfoil.sh)** — ☁️ 🔓 💰  
  Confidential-computing inference for open models: the client verifies the enclave's attestation against open-source code in transparency logs, then encrypts end-to-end to it — isolated from the host operator. Hosted.
- **[Privatemode](https://www.privatemode.ai/)** — ☁️ 🔓 🆓 💰 🇪🇺  
  Confidential-computing AI API and chat from Edgeless Systems (Germany) on AMD SEV-SNP / Intel TDX / NVIDIA H100-B200 confidential computing; the client-side proxy or SDK verifies remote attestation before any prompt is sent. Prompts are not stored or trained on; the web app keeps history in the browser. Leaves the machine: IP, timestamps, API key and token usage (up to 90 days; per-key usage kept for billing). Proxy and chat client MIT, core source-available for audit. EU-hosted.
- **[Confer](https://confer.to/)** — ☁️ 🆓 💰  
  AI chat from Signal's founder: history encrypted with passkey-derived keys that never leave your device; prompts are encrypted from your device into a confidential VM whose attestation the client checks against a public transparency log first; reproducible builds. Leaves the machine: product analytics to Confer's own API (pageviews, login events, timezone, user ID), and connectors (Gmail, Calendar) call Google from the client. Server source published without a licence. Free tier 20 messages a day; membership $34.99/month.
- **[Apple Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/)** — 🆕 ☁️ 🔒 🆓  
  The best choice for people who already live on Apple devices: your iPhone or Mac checks Apple's servers against a public log before it sends anything, and Apple publishes the server software for researchers. The catch: you can't choose which requests leave the device.

## Level 4 — Processes, Never Stores

These services have to read your data to do their job. What earns a place here is what happens next: a written no-retention, no-training commitment; nothing stored except on your machine or under a key only you hold; and a data flow you can check.

- **[Lumo (Proton)](https://lumo.proton.me)** — ☁️ 🔓 🇪🇺 🆓 💰  
  Proton's AI assistant: its Terms bar using your chats to improve the service and say content is zero-access encrypted once processed; saved chats live on your device and sync with zero-access encryption. Runs on Proton-controlled servers in the EU; the apps are open source (the backend is not). Optional web search sends a simplified query to partner APIs. Guest use needs no account.
- **[Brave Leo](https://brave.com/leo/)** — 🆕 ☁️ 🔓 🆓 💰  
  The AI assistant in the Brave browser: no account needed, conversation history stays on your device, and Brave says prompts and answers are not kept. The best of this kind if you want well-known large models. It rests on Brave's word, not on proof.

## Open-Weights Models You Can Audit

Closed weights = closed privacy story. Public weights let you read what the model is, run it offline, and verify there's no hidden phone-home in the inference path.

- **[Kimi K3.1 Pro](https://huggingface.co/moonshotai/Kimi-K3.1-Pro)**  
  Moonshot AI's open-weights model (November 2026), 2.8T parameters, so it needs a server. Modified MIT: model-as-a-service businesses above $20M yearly revenue need a separate agreement, and products over 100M monthly users or $20M monthly revenue must display "Kimi K3.1-Pro". Internal use is exempt.
- **[DeepSeek V4.1 Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)**  
  The most capability for the money on your own server, under the plain MIT licence (build of 14 December 2026). Text and images. It needs about 512 GB of memory. Run the weights yourself; deepseek.com is the hosted service.
- **[Muse Glimmer 1.5 (Meta)](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**  
  The best open model for a single graphics card: 30B, Apache-2.0, December 2026, and the highest-scoring open model under 40B on the Artificial Analysis index. A 3-bit file fits into 16 GB of graphics memory.
- **[Cohere Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)** — 🆕  
  The most accurate open speech-to-text model for English and European languages: 4.97% word errors on the Open ASR Leaderboard, where Whisper large-v3 makes 8.24%. Apache-2.0.
- **[Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)**  
  Multilingual ASR model (0.6B / 1.7B, open weights). Powers transcription in Brethof Voice Pro.  
  <sub>★ 4.1k · last push 2026-06-26</sub>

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

A tool is here because it is the best of the best at its job, and for no
other reason. We leave out what is merely fine, and we take out what has been
overtaken. Nobody can pay for a place.

**You use something great that is missing?** Open an issue with its link and
tell us what makes it better than the ones here. Say which level of the ladder it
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
