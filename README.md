<div align="center">
  <img src="assets/app-icon.png" alt="Foreverse App Icon" width="108" height="108" />

  <h1>Foreverse · 新梦</h1>

  <p>
    <strong>Native AI Novel Reader, SillyTavern-Compatible Mobile Roleplay Client &amp; AI Companion for Android and iOS</strong>
  </p>

  <p>
    Read &amp; fork any TXT/EPUB novel without overwriting the original · Import SillyTavern character cards (v1–v3), lorebooks, regex &amp; presets with zero Termux or server setup · Bring Your Own API Key (60+ providers, zero markup) · No monthly subscription
  </p>

  <p>
    <a href="README.md"><strong>English</strong></a> ·
    <a href="README_CN.md">简体中文</a> ·
    <a href="docs/FEATURES.md">Full Feature Catalog (9 Modules)</a> ·
    <a href="docs/SILLYTAVERN-COMPATIBILITY.md">SillyTavern Compatibility Matrix</a>
  </p>

  <p>
    <a href="https://apps.apple.com/app/id6791037004"><img src="https://img.shields.io/badge/App%20Store-iPhone%20%26%20iPad-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download on the App Store" /></a>
    <a href="https://play.google.com/store/apps/details?id=app.foreverse.android"><img src="https://img.shields.io/badge/Google%20Play-Android-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Get it on Google Play" /></a>
    <a href="https://foreverse.app/download-app"><img src="https://img.shields.io/badge/Android%20APK-v1.1.5%20Direct-2563EB?style=for-the-badge&logo=android&logoColor=white" alt="Official Android APK" /></a>
  </p>

  <p>
    <a href="https://foreverse.app"><img src="https://img.shields.io/badge/Website-foreverse.app-1E293B?style=flat-square" alt="Website" /></a>
    <a href="https://foreverse.app/labs"><img src="https://img.shields.io/badge/Free%20Web%20Tools-80%2B%20Local%20Tools-0F766E?style=flat-square" alt="Free Browser Tools" /></a>
    <a href="https://foreverse.app/research/fiction-bench"><img src="https://img.shields.io/badge/Research-Fiction%20Bench-7C3AED?style=flat-square" alt="Fiction Bench" /></a>
    <a href="https://foreverse.app/docs"><img src="https://img.shields.io/badge/Docs-24%20Guides%20%26%20268%20Features-475569?style=flat-square" alt="Documentation" /></a>
    <a href="https://x.com/foreversesup"><img src="https://img.shields.io/badge/X-@foreversesup-000000?style=flat-square&logo=x&logoColor=white" alt="X @foreversesup" /></a>
  </p>
</div>

---

> **What this repository is:** This is the official product hub, release notes, compatibility tracker, documentation index, and public issue tracker for **Foreverse** (Android & iOS). The mobile app itself is closed-source; our companion character-card authoring skills, card/lorebook diagnostic CLI & TypeScript libraries, fiction continuation prompts, AI-flavor detection rules, benchmarks, and awesome lists are open-source under [`foreverse-app`](https://github.com/foreverse-app) and [`foreverseapp`](https://github.com/foreverseapp).
>
> *Disclaimer: Foreverse is an independent native application compatible with SillyTavern file formats (`chara_card` v1–v3, World Info / Lorebooks, regex scripts, presets, Quick Reply sets). It is not affiliated with or endorsed by the SillyTavern project.*

---

## Visual Overview

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/feature-branching.jpg" alt="Multi-branch AI novel continuation" width="210" /><br />
      <sub><strong>Branching Story Continuation</strong><br />Fork any paragraph without altering the original book</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/feature-book-cast.jpg" alt="Spoiler-free in-book character chat" width="210" /><br />
      <sub><strong>Spoiler-Free Book Cast Chat</strong><br />Characters only know up to the chapter you have read</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/feature-tavern-cards.jpg" alt="SillyTavern character card import on mobile" width="210" /><br />
      <sub><strong>SillyTavern Cards on Mobile</strong><br />PNG / JSON / .charx · Worldbooks · Regex · Presets</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/ui-vn-theater.jpg" alt="Visual novel theater mode" width="210" /><br />
      <sub><strong>VN Theater Mode</strong><br />Turn novels or roleplay chats into full-screen visual novels</sub>
    </td>
  </tr>
</table>

<details>
<summary><strong>More live app screenshots</strong> (Roleplay chat, branching choice cards, in-book AI scene illustration)</summary>
<br />
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/ui-roleplay-chat.png" alt="Mobile roleplay chat UI" width="220" /><br />
      <sub>Roleplay chat with swipes, actions &amp; slash commands</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ui-choice-cards.png" alt="Plot continuation choice cards" width="220" /><br />
      <sub>AI-generated branching choice cards in the reader</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/ui-scene-illustration.jpg" alt="Per-paragraph AI scene illustration" width="220" /><br />
      <sub>In-book per-paragraph AI scene illustration</sub>
    </td>
  </tr>
</table>
</details>

---

## Why Foreverse?

Most mobile AI apps force a trade-off: either run desktop SillyTavern through Termux/Node.js on your phone (fragile on screen lock and impossible natively on iPhone), or lock your characters inside a closed cloud subscription app with marked-up models and no file export.

**Foreverse combines two full workflows in one local-first native Android & iOS app:**

1. **AI Novel Reader & Interactive Fiction Engine** — Import your own TXT/EPUB novels, fork the plot at any paragraph into non-destructive story branches, switch into Visual Novel Theater mode, auto-generate chapter comics or scene illustrations, listen with TTS, and chat spoiler-free with characters straight out of the book.
2. **SillyTavern-Compatible Mobile Tavern & AI Companion** — Import standard `chara_card` v1–v3 cards (PNG, JSON, `.charx`), worldbooks/lorebooks, regex pipelines, presets, Quick Replies, and group chats natively on Android and iPhone — plus a dedicated long-term AI Companion mode, built-in Agent workspace, and BYOK across 60+ LLM providers.

---

## Complete Feature Overview (9 Modules · 268 Documented Features)

For the full module-by-module breakdown, see **[docs/FEATURES.md](docs/FEATURES.md)** or browse the interactive **[268-feature web index](https://foreverse.app/docs/feature-index)**.

### 1. AI Novel Reader & Branching Continuation
- **Import & Reading Engine**: Import local **TXT & EPUB** files (single or batch, automatic encoding & chapter detection), cloud/WebDAV/Nutstore sync, or local **Wi-Fi transfer**. Full reader customization with 5 page-turn styles, fonts, spacing, day/night/eye-care themes, highlights, notes, and full-text search.
- **Non-Destructive Multi-Branch Continuation**: Select any paragraph to **continue, rewrite, expand, or generate plot choices**. Every chosen path forks into a clean independent branch while the original text stays untouched. Includes a visual branch manager, original-vs-branch diff, and undo/rollback.
- **In-Book Anywhere AI Rewrite**: Rewrite or insert scenes anywhere inside a book with full task ledger and one-tap undo.
- **VN Theater Mode (Visual Novel Stage)**: Switch any novel chapter into a full-screen visual novel presentation (character sprites, dialogue box, typewriter pacing, branching choices) synced to your exact reading position.
- **Automatic Comic Serialization & Scene Media**: Auto-turn finished chapters into multi-panel comics, or generate per-paragraph **AI illustrations and short scene videos** inline while reading.
- **TTS Audiobook & Character Voices**: Chapter-by-chapter text-to-speech playback with adjustable speed and distinct character voices.
- **Spoiler-Free Book Cast Chat**: Tap any character you meet in Chapter 3 and start chatting immediately — their knowledge stops strictly at your current reading progress.

### 2. SillyTavern-Compatible Mobile Roleplay Client
- **No Termux, No PC, No Server**: Native Android and iPhone/iPad implementation that reads SillyTavern files directly on your phone.
- **Character Card Import & Authoring**: Import **PNG (`tEXt`/`iTXt`/`zTXt`, `ccv3` priority), JSON, and `.charx` ZIP** cards (`chara_card` v1 / v2 / v3) from device storage or directly via **community URLs** (Chub, JanitorAI, etc.). Includes a built-in card editor, AI Card Maker, and one-tap card creation from novel characters.
- **Worldbooks / Lorebooks**: Embedded and standalone World Info JSON with **V3 decorators**, green-light (keyword) & blue-light (constant) entries, secondary keys, scan depth, recursion, and token budget control.
- **Presets, Regex, Quick Replies & Beautify Skins**: Import SillyTavern prompt presets, regex script pipelines, Quick Reply v2 sets, STscript subset, user Personas, per-world overrides, and rich cultural/visual card beautify skins.
- **Multi-Character Group Chat**: Run multi-character scenes with configurable activation order and director controls.
- **Flexible Presentation Modes**:
  - **Immersive Roleplay Mode** & **Online/Messenger Chat Mode** (`IM` bubble pacing)
  - **Chat Theater Mode**: Full-screen galgame-style sprite staging line by line
  - **Optional Whole-Block Output**: Toggle streaming off to render full replies at once
- **Rich In-Chat Tools**: Multi-swipe regeneration, message branching & history rollback, image upload (vision), voice input, per-message TTS, inline translation, and **"Draw This Moment"** scene image cards generated from recent turns.

### 3. Roleplay Plugin Center (10 Toggleable Chat Enhancements)
- **Long-Term Memory & Automatic Context Compaction**: Summarizes older conversation turns automatically to prevent character amnesia and `400` context-length errors on long sessions.
- **Plot Options, State Tracker & Reply Inspiration**: Optional per-turn story direction suggestions, structured state tracking, and quick reply drafts.

### 4. Long-Term AI Companion
- **Dedicated Companion Experience**: Create a companion from scratch or promote any character card into a long-term companion with persistent memory, customizable roleplay style presets, custom skins, chat backgrounds, and affection/status profiles.
- **Proactive Messages & Voice Calls**: Companions can message you proactively (with system notifications) and hold real-time voice calls.
- **Photo Feed, Selfies & Character Dance**: Request selfies, couple photos, photo updates, or short character dance videos.
- **Peek at Companion's Phone**: Browse your companion's in-character diary, daily schedule, and photo album.
- **Companion's Autonomous World**: Background world simulation with companion forum/treehole posts and customizable **NPC Friends** who chime in.
- **Interactive Props & Gift Mall**: Send gifts, transfers, red packets, and location cards; browse the narrative gift mall.

### 5. Built-in Agent Workspace, Custom Assistants & MCP
- **Floating Orb & Agent Workspace**: Summon an in-app assistant from the bookshelf, reader, or roleplay chat to read/edit novels, build cards, update worldbooks/presets/regex, generate chapter art/comics, or pull files from cloud drives.
- **Three Approval Modes & Full Auditability**: Choose `Read-Only`, `Ask for Confirmation`, or `Automatic`. Every tool call and file edit is visible, sandboxed to asset directories, and reversible via **Version History & One-Tap Rollback**.
- **Background & Cloud Tasks**: Hand off long-running tasks with explicit recovery states and monthly automation budget caps.
- **Custom Assistants, Skills & MCP**: Create custom assistants, attach modular skills, connect **MCP (Model Context Protocol)** servers, and install extensions from the Plugin Marketplace.

### 6. Bring Your Own Key (BYOK · 60+ Providers) & No-Subscription Pricing
- **60+ Built-In Provider Presets**: DeepSeek, OpenAI, Anthropic Claude, Google Gemini, xAI Grok, OpenRouter, Kimi, Zhipu GLM, Qwen, MiniMax, Mistral, Perplexity, SiliconFlow, and any custom OpenAI-compatible or Anthropic-compatible endpoint (including local/self-hosted servers and relays).
- **Local Encrypted Keys, Zero Markup**: API keys stay encrypted on your device and requests go straight to your chosen provider.
- **Per-Modality Routing & Request Inspector**: Assign separate default models for text, image, TTS, and video; inspect exact payloads, token usage, prefix-cache hit rates, and error diagnostics in the built-in **API Request Inspector**.
- **Transparent, Subscription-Free Pricing** ([foreverse.app/pricing](https://foreverse.app/pricing)):

| Tier | Cost | What's Included |
| :--- | :--- | :--- |
| **Free (BYOK)** | **$0 / month** | Full BYOK across 60+ providers (zero markup), up to **3 local books, 3 character cards, and 3 companions**, free backup restore |
| **Official Credits (Optional)** | **From $2.99** (never expire) | Pay-as-you-go official models with no API key setup; **5,000 free credits** on first sign-in |
| **Pro (One-Time Lifetime)** | **$19.99 once** (no recurring fee) | Removes local library caps + unlocks full one-tap **local ZIP backup** of all books, cards, chats & worlds |

### 7. Bookshelf, Cloud Import, Media Gallery & Portable Backups
- **Unified Worlds Library**: Manage novels, character cards, companions, lorebooks, and interactive works in one filterable shelf with search, pins, and batch actions.
- **Unified AI Media Gallery**: Every generated illustration, companion photo, and scene card stays organized in one gallery.
- **Portable Data & Device Migration**: Export standard PNG/JSON cards and worldbooks anytime, or move your entire phone library with one-tap ZIP backup & free restore.

### 8. Community Plaza & Creator Sharing
- Discover and one-tap import community character cards, presets, novels, and theme skins; share assets via share codes; creator participation rewards.

---

## SillyTavern Compatibility Snapshot

Verified `2026-12-16` — full field-by-field matrix & migration checklist in **[docs/SILLYTAVERN-COMPATIBILITY.md](docs/SILLYTAVERN-COMPATIBILITY.md)**.

| Feature / Format | Status | Notes |
| :--- | :---: | :--- |
| `chara_card` v1 / v2 / v3 (PNG `tEXt`/`iTXt`/`zTXt`, JSON) | **Works** | `ccv3` takes priority over `chara` when both chunks exist |
| `.charx` ZIP character containers | **Works** | Imports `card.json` and embedded assets |
| URL Card Import (Chub, JanitorAI, etc.) | **Works** | Paste card URL directly on mobile |
| Embedded & Standalone Worldbooks / Lorebooks | **Works** | Includes V3 decorators, constant/keyword entries, secondary keys, recursion & budget |
| Regex Script Pipelines | **Works** | Import & manage SillyTavern regex sets |
| Prompt Presets & Sampler Settings | **Works** | Presets import as-is; per-provider parameter compatibility controls included |
| Quick Reply v2 & STscript Subset | **Works** | Core Quick Reply sets and common STscript commands |
| Multi-Character Group Chat JSON | **Works** | Group rosters and activation strategies |
| Card Beautify / Theme Skins | **Works** | Built-in skin system and theme import |
| Automatic Context Compaction / Long-Term Memory | **Works** | Built-in Plugin Center memory & vector/RAG options |
| Exact Per-Model Native Tokenizers | **Partial** | Uses calibrated family token estimates (exact vendor tokenizers vary by model) |
| Vectorized Lorebook Retrieval | **Not yet** | Standard keyword/recursion/decorator trigger engine is used for lorebooks |
| Arbitrary Third-Party SillyTavern JS Browser Extensions | **Not yet** | Native mobile runtime; use desktop ST / Termux / Wivern if you rely on custom JS extensions |

---

## 80+ Free Browser-Local Web Tools (`foreverse.app/labs`)

Every tool below is **free, requires no login, and runs locally in your browser** (files are never uploaded):

| Category | Highlighted Free Tools |
| :--- | :--- |
| **Character Cards** | [Card Studio (CCv3 Editor)](https://foreverse.app/labs/card-studio) · [Card Checkup (Import Audit)](https://foreverse.app/labs/card-checkup) · [Card Translator](https://foreverse.app/labs/card-translator) · [Card Converter (v1/v2/v3)](https://foreverse.app/labs/card-convert) · [JanitorAI Card Converter](https://foreverse.app/labs/janitor-card-convert) · [Card Diff](https://foreverse.app/labs/card-diff) · [Card Slimmer](https://foreverse.app/labs/card-slimmer) · [Card Release Checklist](https://foreverse.app/labs/card-release-checklist) · [PNG Card Tool](https://foreverse.app/labs/png-card-tool) |
| **Lorebooks, Presets & Scripts** | [Lorebook Editor](https://foreverse.app/labs/lorebook-editor) · [Lore Trigger Simulator](https://foreverse.app/labs/lore-trigger) · [Lorebook Doctor](https://foreverse.app/labs/lorebook-doctor) · [Lorebook Merger](https://foreverse.app/labs/lorebook-merger) · [Novel-to-Lorebook Extractor](https://foreverse.app/labs/novel-to-lorebook) · [Preset Viewer](https://foreverse.app/labs/preset-viewer) · [Tavern Config Diff](https://foreverse.app/labs/tavern-config-diff) · [Regex Tester](https://foreverse.app/labs/regex-tester) · [Macro Playground](https://foreverse.app/labs/macro-playground) · [MVU / Zod / EJS Validator](https://foreverse.app/labs/mvu-validator) |
| **Visuals, Themes & Roleplay** | [Status Bar / Mini-Phone Maker](https://foreverse.app/labs/status-bar-maker) · [Tavern Theme Designer](https://foreverse.app/labs/tavern-theme-designer) · [Card Skins](https://foreverse.app/labs/card-skins) · [Greeting Preview](https://foreverse.app/labs/greeting-preview) · [Chat Share Shot](https://foreverse.app/labs/chat-shot) · [Chat Export](https://foreverse.app/labs/chat-export) · [Live2D / VRM Preview](https://foreverse.app/labs/live2d-vrm-preview) · [Expression Pack Builder](https://foreverse.app/labs/expression-pack) |
| **Novels, EPUB & Writing QA** | [Book Checkup (TXT Chapters/Encoding)](https://foreverse.app/labs/book-checkup) · [TXT to EPUB Maker](https://foreverse.app/labs/epub-maker) · [EPUB Cover Changer](https://foreverse.app/labs/epub-cover-changer) · [EPUB Slimmer](https://foreverse.app/labs/epub-slimmer) · [EPUB to Audiobook Calculator](https://foreverse.app/labs/epub-to-audiobook) · [AI Flavor Checkup](https://foreverse.app/labs/ai-flavor) · [Repetition Doctor](https://foreverse.app/labs/repetition-doctor) · [Impersonation Checker](https://foreverse.app/labs/impersonation-checker) · [Branching Story Map](https://foreverse.app/labs/branching-story-map) |
| **BYOK Cost & Models** | [BYOK Cost Calculator](https://foreverse.app/labs/cost-calc) · [Prefix Cache Calculator](https://foreverse.app/labs/cache-calc) · [API Key & Endpoint Tester](https://foreverse.app/labs/api-key-tester) · [LLM Price Table](https://foreverse.app/labs/price-table) · [Context Lens](https://foreverse.app/labs/context-lens) · [Token Counter](https://foreverse.app/labs/token-counter) |

Browse all 80+ tools at **[foreverse.app/labs](https://foreverse.app/labs)** · Prompt packs at **[foreverse.app/prompts](https://foreverse.app/prompts)** · Templates at **[foreverse.app/templates](https://foreverse.app/templates)**

---

## Open Research & Benchmarks

We publish the data behind our own model recommendations and prompt architecture:
- **[Fiction Bench](https://foreverse.app/research/fiction-bench)** — Multi-model long-fiction continuation evaluations (including Gemini 4, GPT-6.3, DeepSeek V4 Pro, Claude Opus, Kimi, GLM, Grok, and Qwen) and the three failure modes of long-form generation.
- **[Prefix Cache Economics](https://foreverse.app/research/cache-economics)** — Measured 91.5% vs 46.5% prompt cache hit-rate gap (2.8× bill difference) on identical multi-turn roleplay sessions.
- **[Character Card Census](https://foreverse.app/research/card-census)** — Empirical structural survey of real-world community character cards.

---

## Download & Verify

- **iPhone & iPad (App Store)**: [apps.apple.com/app/id6791037004](https://apps.apple.com/app/id6791037004) *(available in selected regions outside mainland China)*
- **Android (Google Play)**: [play.google.com/store/apps/details?id=app.foreverse.android](https://play.google.com/store/apps/details?id=app.foreverse.android)
- **Android Direct Official APK**: [foreverse.app/download-app](https://foreverse.app/download-app) (Mainland China mirror: [foreverse.cn/download](https://foreverse.cn/download))
  - Current release: **`v1.1.5`** (`132 MB`)
  - SHA-256 checksum: `f9e001e73b1e933cc7adcfb4348b5774328833c6e6fb03f11afc305f3be8b7ad`
  - *Note: Google Play and direct APK builds use isolated data directories and cannot overwrite each other directly. Export a backup before switching channels.*

---

## Honest Limits (Who Should Pick Something Else)

- **Need a PC / macOS / Linux desktop client?** Foreverse is currently **Android and iOS only**. For desktop, use official [SillyTavern](https://github.com/SillyTavern/SillyTavern), [RisuAI](https://github.com/kwaroran/RisuAI), or a desktop client.
- **Require an open-source mobile app?** Foreverse's main client is closed-source. If open source is a hard requirement, check [ChatterUI](https://github.com/Vali-98/ChatterUI), [LettuceAI](https://github.com/LettuceAI/app), or [Termux + SillyTavern](https://docs.sillytavern.app/installation/android-%28termux%29/).
- **Rely on custom third-party SillyTavern JS extensions?** Native mobile clients cannot run arbitrary browser JS extensions from desktop ST — stick with desktop ST or a Termux/Android full-ST wrapper.
- **Want an unlimited free hosted chat feed without API keys?** Foreverse is designed for readers and roleplayers who bring their own keys (zero markup) or prefer pay-as-you-go official credits with no ads and no monthly lock-in.

---

## Frequently Asked Questions

### Can I run SillyTavern character cards on Android or iPhone without Termux or a PC?
Yes. Foreverse is a native Android and iOS app that imports standard SillyTavern `chara_card` v1–v3 files (PNG, JSON, `.charx`), worldbooks/lorebooks, regex scripts, presets, Quick Replies, and group chats directly on your phone — no Node.js, Termux, or remote server required. See our [SillyTavern Mobile Alternatives Guide](https://foreverse.app/sillytavern-alternatives) and [iPhone Guide](https://foreverse.app/sillytavern-iphone).

### Is Foreverse an official SillyTavern app?
No. SillyTavern does not publish an official mobile app. Foreverse is an independent native app built to read and export SillyTavern-compatible file formats cleanly so your characters and lorebooks stay portable.

### How does BYOK work, and where are my API keys stored?
You paste your own API key from any of 60+ supported providers (DeepSeek, OpenRouter, Anthropic, OpenAI, Gemini, Grok, Kimi, GLM, Qwen, or any custom OpenAI/Anthropic-compatible endpoint). Keys are encrypted locally on your device and sent directly to your provider with zero markup from Foreverse.

### How does AI novel continuation work without ruining my EPUB or TXT book?
When you select a paragraph and ask AI to continue, expand, or generate plot choices, Foreverse writes the continuation into an independent append-only branch. Your original novel text is never overwritten, and you can switch branches, compare against the original, or undo at any time.

---

## Our Open-Source Ecosystem

| Repository | Description | License |
| :--- | :--- | :---: |
| [`foreverse-app/character-card-skills`](https://github.com/foreverse-app/character-card-skills) | Agent skills, 15 original character cards & calibrated AI-flavor detector for Claude Code / Cursor / Codex / Gemini CLI | MIT |
| [`foreverse-app/character-card-tools`](https://github.com/foreverse-app/character-card-tools) | Zero-dependency TypeScript library & CLI for CCv1–v3 checkup, version conversion, card diff & lorebook/regex simulation | MIT |
| [`foreverse-app/awesome-sillytavern-mobile`](https://github.com/foreverse-app/awesome-sillytavern-mobile) | Curated, neutral directory of every way to run or use SillyTavern on Android and iOS | CC0-1.0 |
| [`foreverseapp/awesome-ai-fiction`](https://github.com/foreverseapp/awesome-ai-fiction) | Bilingual curated list of AI fiction continuation, roleplay, companions, TTS & local-first tools | CC0-1.0 |
| [`foreverseapp/webnovel-continuation-bench`](https://github.com/foreverseapp/webnovel-continuation-bench) | Multi-model long-fiction continuation benchmark methodology, failure taxonomy & raw datasets | MIT |
| [`foreverseapp/fiction-continuation-prompts`](https://github.com/foreverseapp/fiction-continuation-prompts) | 162 tested prompt templates for AI fiction continuation, plot options & visual scenes | MIT |
| [`foreverseapp/zh-ai-flavor-rules`](https://github.com/foreverseapp/zh-ai-flavor-rules) | Chinese AI-flavor prose lint ruleset & zero-dependency reference implementation | MIT |

---

## Feedback, Bugs & Contact

- **Report a bug or card/lorebook compatibility issue**: [Open an Issue](https://github.com/foreverse-app/foreverse/issues/new/choose)
- **Feature requests & community discussion**: [GitHub Discussions](https://github.com/foreverse-app/foreverse/discussions)
- **Website & Tutorials**: [foreverse.app](https://foreverse.app) · [foreverse.app/docs](https://foreverse.app/docs)
- **X (Twitter)**: [@foreversesup](https://x.com/foreversesup)
- **Support Email**: `support@foreverse.app`
