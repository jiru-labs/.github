## Jiru Labs

Local-first tools for people who run AI on their own terms.

Every project here is MIT, and every one we still maintain talks to no server of ours: no backend, no account, no telemetry.

---

### [proofkey](https://github.com/jiru-labs/proofkey)

*TypeScript · MIT*

Grammarly-style checking, rewriting and translation on any website, from Chrome and Edge. It uses your own API key or, with no key, a model on your computer: the one Chrome ships, or one ProofKey runs inside the browser. No backend, no account, no telemetry. Tested with Gemini, xAI, OpenRouter, OpenCode Go, llama.cpp and Ollama.

[More about ProofKey](https://jirulabs.com/en/proofkey/) · [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/loibjoemoahkajjnfioajcibcamhdafc) · [Get it for Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/proofkey/injbhjhfppbonpnnbblclcanmfbjkema) · [Source](https://github.com/jiru-labs/proofkey)

### [llm-usage-overlay](https://github.com/jiru-labs/llm-usage-overlay)

*Rust · Tauri 2 · MIT · Windows*

Know how much AI you’ve used without handing your data to anyone. A small always-on-top Windows overlay with your Claude Pro/Max, ChatGPT Plus/Pro (Codex), OpenCode Go/Zen, Antigravity and Gemini app limits, and your Anthropic, OpenAI and Abliteration AI API spend. It projects where you’ll land at this pace and warns you at 80 and 95 %. You sign in inside the app’s own browser profile: it never reads your cookies or impersonates official clients. No server, no telemetry.

> The installer is not code-signed, so Windows SmartScreen warns the first time (More info → Run anyway). Every release is built by GitHub Actions from the tagged source; check it against SHA256SUMS.txt or the build attestation.

[Download for Windows](https://github.com/jiru-labs/llm-usage-overlay/releases/latest) · [Source](https://github.com/jiru-labs/llm-usage-overlay)

### [trazos](https://github.com/jiru-labs/trazos)

*Python · MIT*

A lifelong archive for someone’s drawings. Photograph their work year by year and trazos turns it into a quiet website: a timeline with the age each piece was made at, tags, favourites and its story. Anonymous and kept away from search engines and AI crawlers by default, no scripts or trackers on the public side, and an admin to edit it from the browser, with no server.

[See the demo](https://jirulabs.com/trazos/) · [Source](https://github.com/jiru-labs/trazos)

### Archived

- [estimo](https://github.com/jiru-labs/estimo) — «¿Es timo?» («Is it a scam?») took a rental listing and the chat with the «landlord» and returned a scam-risk report: a green, amber or red light and the reason for each signal, without calling anyone a scammer.
- [mcp-config-audit](https://github.com/jiru-labs/mcp-config-audit) — Audits MCP configuration files for hardcoded keys, plaintext transports, `curl | sh` launch commands and over-broad permissions.
- [epub2audiobook](https://github.com/jiru-labs/epub2audiobook) — Turns an epub into a chaptered audiobook.

---

### How this is built

- Two-factor authentication is required for every member of the organization.
- ProofKey, llm-usage-overlay and trazos take security reports privately, through GitHub's private vulnerability reporting, not in a public issue.
- ProofKey, llm-usage-overlay and trazos refuse a push that contains a secret (GitHub secret scanning with push protection).

[jirulabs.com](https://jirulabs.com/en/) · [info@jirulabs.com](mailto:info@jirulabs.com)
