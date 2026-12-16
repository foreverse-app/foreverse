# SillyTavern Compatibility Matrix

> **Last verified:** `2026-12-16` · **Platforms:** Android (`v1.1.5`) & iOS (App Store)
>
> Foreverse is an independent native mobile app compatible with SillyTavern data formats. It is not affiliated with or endorsed by the SillyTavern project. This matrix documents what works today, what is partial, and what is not yet supported — honestly, item by item.

---

## Format & Feature Matrix

| Category | Item | Status | Verification Notes |
| :--- | :--- | :---: | :--- |
| **Character Cards** | PNG `tEXt` / `iTXt` / `zTXt` (`chara` & `ccv3`) | **Works** | Follows SillyTavern read order: `ccv3` takes priority over `chara` when both chunks exist |
| **Character Cards** | `chara_card` v1 (flat legacy JSON) | **Works** | Automatically promoted to v2 structure on import |
| **Character Cards** | `chara_card` v2 JSON & PNG | **Works** | Full core fields, `alternate_greetings`, `character_book`, `tags`, `extensions` |
| **Character Cards** | `chara_card` v3 JSON, PNG & `.charx` ZIP | **Works** | Parses `card.json` and embedded `.charx` assets |
| **Character Cards** | Community URL Import (Chub, JanitorAI, etc.) | **Works** | Paste card URL directly on mobile; free browser converter also available at [foreverse.app/labs/janitor-card-convert](https://foreverse.app/labs/janitor-card-convert) |
| **Worldbooks / Lorebooks** | Embedded `character_book` & standalone World Info JSON | **Works** | Supports constant (blue-light), selective/keyword (green-light), secondary keys, scan depth, recursion & token budget |
| **Worldbooks / Lorebooks** | Character Card V3 Lorebook Decorators (`@@...`) | **Works** | Parsed and respected in prompt assembly |
| **Worldbooks / Lorebooks** | Vectorized Lorebook Retrieval | **Not yet** | Standard keyword/recursion/decorator trigger engine is used for lorebooks |
| **Scripting & Formatting** | SillyTavern Regex Script Sets | **Works** | Import, reorder, toggle & test regex pipelines |
| **Scripting & Formatting** | Quick Reply v2 Sets | **Works** | Import and trigger quick replies in chat |
| **Scripting & Formatting** | STscript | **Partial** | Supports the core mobile-relevant STscript subset; desktop-only DOM/extension commands are ignored |
| **Prompting** | SillyTavern Prompt Presets JSON | **Works** | Imports sampler parameters and prompt blocks; actual parameter handling depends on the target LLM provider |
| **Prompting** | User Personas | **Works** | Multiple personas, per-character binding |
| **Prompting** | Exact Vendor-Native Tokenizers | **Partial** | Uses calibrated family token estimates (CJK & Latin ratios) rather than bundling every vendor tokenizer binary |
| **Chat Modes** | Multi-Character Group Chat JSON | **Works** | Supports multi-card rooms, activation strategies & director controls |
| **Chat Modes** | Swipes, Branching & Rewind | **Works** | Regenerate swipes, edit any message, rewind/branch history |
| **Chat Modes** | Automatic Context Compaction & Long-Term Memory | **Works** | Built-in Plugin Center memory compression + optional vector/RAG memory |
| **Appearance** | Card Beautify / Theme Skins | **Works** | Theme & beautify skin support; free browser designer at [foreverse.app/labs/tavern-theme-designer](https://foreverse.app/labs/tavern-theme-designer) |
| **Extensions** | Arbitrary Third-Party SillyTavern JS Browser Extensions | **Not yet** | Native mobile client (Kotlin/Swift), not a browser wrapper around ST's frontend JS runtime |
| **Export & Portability** | Export Cards & Worldbooks | **Works** | Standard PNG/JSON export anytime; full local ZIP backup available in Pro |

---

## Moving from Desktop SillyTavern or Termux (20-Minute Migration Checklist)

1. **Test your cards first (optional, browser-local)**: Drop your PNG/JSON/`.charx` files into [foreverse.app/labs/card-checkup](https://foreverse.app/labs/card-checkup) or run `character-card-tools checkup` locally to verify spec version, dead lorebook entries, and macros.
2. **Export your assets from SillyTavern**:
   - Character cards as **PNG** or **JSON** (`.charx` also supported)
   - Standalone Worldbooks / World Info as **JSON**
   - Prompt Presets, Regex scripts, and Quick Reply sets as **JSON**
   - Note down your **User Persona** text and **API Keys / custom endpoint URLs**
3. **Import into Foreverse**:
   - Transfer files to your phone (or via Wi-Fi Transfer / WebDAV / iCloud Files)
   - Import cards in **Characters → Import**, worldbooks & presets in **Settings / Roleplay Settings**
   - Configure your provider key under **AI Models & Services** (60+ built-in presets or custom OpenAI/Anthropic-compatible endpoint)
4. **Verify lorebook triggers**: Full migration walkthrough at [foreverse.app/docs/guide-roleplay/migrate-from-sillytavern](https://foreverse.app/docs/guide-roleplay/migrate-from-sillytavern).

Found a card, worldbook, regex script, or preset that doesn't import as expected? Please [file a Compatibility Report](https://github.com/foreverse-app/foreverse/issues/new?template=compatibility_report.yml) (redact any private API keys before attaching sample JSON).
