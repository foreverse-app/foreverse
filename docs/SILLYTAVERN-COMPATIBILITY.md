# SillyTavern & RisuAI Compatibility Matrix

> **Last verified:** `2026-12-17` · **Platforms:** Android (`v1.1.5`) & iOS (`v1.1.7`, App Store)
>
> Foreverse is an independent native mobile app compatible with standard SillyTavern and RisuAI file formats. It is not affiliated with or endorsed by those projects. This matrix documents what works today, what is partial, and what stays desktop-only — honestly, item by item.

---

## Format & Feature Matrix

| Category | Item | Status | Verification Notes |
| :--- | :--- | :---: | :--- |
| **Character Cards** | PNG `tEXt` / `iTXt` / `zTXt` (`chara` & `ccv3`) | **Works** | Follows SillyTavern read order: `ccv3` takes priority over `chara` when both chunks exist |
| **Character Cards** | `chara_card` v1 / v2 / v3 (JSON & PNG) | **Works** | Full core fields, `alternate_greetings`, `character_book`, `tags`, `extensions`; v1 auto-promoted |
| **Character Cards** | `.charx` ZIP Character Containers | **Works** | Parses `card.json` and embedded `.charx` image/expression assets |
| **Character Cards** | **RisuRealm / RisuAI Character Cards** | **Works** | Paste a RisuRealm URL directly on mobile; supports RisuAI macros, regex, default variables, background styles & named image/expression references |
| **Character Cards** | **In-App Multi-Source Public Card Search** | **Works** | Built-in **Chub, Wyvern, Character Tavern, Pygmalion, and Botbooru** search/preview/import (enabled by default in the official direct APK edition); free browser converter at [foreverse.app/labs/janitor-card-convert](https://foreverse.app/labs/janitor-card-convert) |
| **Character Cards** | **Chat-to-Card Write-Back Export & Inline Section Edit** | **Works** | Pack a chat's modified lorebook, regex, card edits & portrait straight back into a standard PNG or JSON card; edit every field from character details |
| **Character Cards** | **10,000+ Batch Card Import** | **Works** | Optimized bulk folder & SillyTavern backup ZIP import without UI stalls; preserves tags & favorites on export |
| **Lorebooks** | Embedded `character_book` & Standalone Lorebook JSON | **Works** | Constant (blue-light), selective/keyword (green-light), secondary keys, scan depth, recursion (default on), priority/entry-name preservation & token budget |
| **Lorebooks** | V3 Lorebook Decorators (`@@...`) & **EJS Lorebook Templates** | **Works** | Parsed and evaluated natively during prompt assembly |
| **Lorebooks** | Vector Memory & Lorebook Retrieval | **Works** | Cached query embeddings and concurrent-safe local index alongside keyword/recursion/decorator triggers |
| **Plugins & Scripting** | **Tavern Plugin Platform 2.0 (Local ZIP Plugins)** | **Works** | Sideload user ZIP plugins (`manifest.json` + `plugin.js` + optional `ui.html`); up to 4 concurrent background plugins, Tavern Helper variables, plugin slash commands & model-callable tools |
| **Plugins & Scripting** | **Editable Built-In Plugin Prompts & Dedicated Models** | **Works** | Edit prompts for Reply Ideas, Story Choices, Memory Extraction & Auto Summary; assign independent models for Memory Extraction & Auto Summary; unified Next Suggestions bar |
| **Plugins & Scripting** | SillyTavern Regex Script Sets | **Works** | Import, reorder, toggle & test regex pipelines; RisuAI card regex isolated cleanly on card replacement |
| **Plugins & Scripting** | Quick Reply v2 & STscript Subset | **Works** | Supports nested submenus, conditions, show/hide message scripts; batch-imported auto buttons start switched off by default; unsupported commands warn cleanly instead of half-running |
| **Prompting** | SillyTavern Prompt Presets JSON | **Works** | Fast locally indexed preset picker with *Recently Used* group, per-block editing & per-provider compatibility controls |
| **Prompting** | User Personas | **Works** | Multiple personas, per-character binding & reusable global *My Look* portrait |
| **Prompting** | Exact Vendor-Native Tokenizers | **Partial** | Uses calibrated family token estimates (CJK & Latin ratios); exact counts come from provider usage receipts |
| **Chat Modes** | Multi-Character Group Chat JSON | **Works** | Multi-card rooms, Group Director, activation rules, 4 party play-mode presets & impersonation guard |
| **Chat Modes** | Swipes, In-Place Regenerate & Multi-Image Turns | **Works** | In-place regeneration with per-swipe collapsible reasoning, edit/rewind/branch, multiple illustrations per message & style-switching Edit & Redraw |
| **Chat Modes** | Automatic Context Compaction & Long-Term Memory | **Works** | Built-in Plugin Center memory compression + optional vector/RAG memory |
| **Appearance** | Card Beautify Skins, HTML Status Bars & **Reeden RED04 Themes** | **Works** | Sandboxed HTML card skins + full Reeden RED04 app/reader theme import; free designer at [foreverse.app/labs/tavern-theme-designer](https://foreverse.app/labs/tavern-theme-designer) |
| **Extensions** | Arbitrary Desktop SillyTavern Browser DOM Extensions | **Desktop only** | Native Kotlin/Swift mobile runtime — mobile ZIP plugins + Tavern Helper + EJS work natively; desktop browser DOM extensions remain desktop ST / Termux |
| **Export & Portability** | Standard Card Export & Cross-Platform ZIP Backup | **Works** | Single card/lorebook PNG/JSON export is free (including chat write-back); full Android ↔ iOS library ZIP backup in Pro (API keys never backed up) |

---

## Moving from Desktop SillyTavern, Termux, or RisuAI (Quick Migration Checklist)

1. **Check your cards first (optional, browser-local)**: Drop PNG/JSON/`.charx` files into [foreverse.app/labs/card-checkup](https://foreverse.app/labs/card-checkup) or run `character-card-tools checkup` locally to verify spec version, lorebook entries, and macros.
2. **Export or grab your assets**:
   - Character cards as **PNG**, **JSON**, **`.charx`**, or paste a **RisuRealm** link directly
   - Standalone Lorebooks / World Info, Prompt Presets, Regex scripts, and Quick Reply sets as **JSON**
   - Custom mobile plugins as **ZIP** (`manifest.json` + `plugin.js` + optional `ui.html`)
   - Note down your **User Persona** text and **API Keys / custom endpoint URLs** (or self-hosted **ComfyUI** URL)
3. **Import into Foreverse**:
   - Transfer files to your phone (or via Wi-Fi Transfer / WebDAV / iCloud Files)
   - Import cards in **Characters → Import** (handles 10,000+ batch imports cleanly), or search directly via the 5 built-in public card sources
   - Configure your provider keys under **AI Models & Services** (62+ built-in presets, Volcengine Doubao Speech, Alibaba Bailian Qwen-Audio 3.1, self-hosted ComfyUI, or custom OpenAI/Anthropic-compatible endpoints)
4. **Verify lorebook triggers & plugins**: Full migration walkthrough at [foreverse.app/docs/guide-roleplay/migrate-from-sillytavern](https://foreverse.app/docs/guide-roleplay/migrate-from-sillytavern).

Found a card, RisuRealm link, lorebook, regex script, or preset that doesn't import as expected? Please [file a Compatibility Report](https://github.com/foreverse-app/foreverse/issues/new?template=compatibility_report.yml) (redact any private API keys before attaching sample JSON).
