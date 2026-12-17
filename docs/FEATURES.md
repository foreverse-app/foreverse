# Foreverse Complete Feature Catalog (9 Modules · Updated for `1.1.x`)

> Synchronized with Android **`v1.1.5`** & iOS **`v1.1.7`** (`2026-12`), Foreverse's [feature index](https://foreverse.app/docs/feature-index), and [24 step-by-step task guides](https://foreverse.app/docs). Last verified: `2026-12-17`.

---

## 1. Reader, Interactive Fiction & Themes (`reader`)
- **Format & Fast Import**: Local TXT & EPUB import (single/batch, fast large-TXT handling), UTF-8 / GBK / GB18030 / UTF-16 auto-encoding detection, smart Chinese & English chapter detection (including plain-text dividers and Jinjiang `☆` chapter titles), manual chapter split, cover customization, WebDAV / Nutstore sync, and local Wi-Fi transfer.
- **Reading Comfort & Reeden RED04 Themes**:
  - **10+ Page-Turn Effects**: realistic curl, slide, scroll, cover, instant, fade, wipe, circular reveal, parallax, and more with live preview before applying.
  - **Full Reeden RED04 Theme Package Import**: app backgrounds, nine-slice cards, dock icons, cover galleries, splash art, and per-book reading typography profiles (carried into listening mode too).
  - Custom fonts/size/line spacing/margins, day/night/sepia/eye-care palettes, 30+ seasonal & editorial themes, highlights & notes, full-text search, and accurate actually-read chapter tracking.
- **Branching AI Continuation**:
  - Select any passage to **ask, reword, continue, expand, branch, start a new chapter, illustrate, or generate branching plot choices**.
  - Non-destructive append-only branch storage (original novel text is never overwritten).
  - Visual branch switcher, diff comparison, and one-tap undo/rollback.
  - **In-Book Anywhere AI Rewrite** with task ledger and instant undo ([guide](https://foreverse.app/docs/guide-agent/agent-rewrite-anywhere)).
- **Spoiler-Free In-Book Character Dossiers & Chat**: Inspect progress-locked character profiles built strictly up to your current chapter — one tap to **Make a Card** or **Chat with them** without spoilers.
- **VN Theater & Playable Interactive Fiction**:
  - One-tap **Visual Novel Theater** presentation (sprites, dialogue box, typewriter pacing, choices) sharing your exact reading position.
  - One-tap adaptation of novels or character cards into **playable interactive fiction** with stat sheets, timed choices, chapter select, read-path maps, and ending keepsake cards.
- **Visual Media, Radio Drama & TTS**:
  - **Nearly 60 Art Styles + Self-Hosted ComfyUI**: cover-first style picker with Female/Male previews, scene description drafting (*Help me write*), and upgraded story/character/outfit accuracy.
  - **Automatic Comic Serialization**: turn finished chapters into multi-panel comics and motion-comic videos.
  - **Multi-Character Radio Drama & Fast Chapter-Cached TTS**: narrator/role voice planning, chapter/branch-safe recovery, voice-switch resume, and custom voice cloning ([guide](https://foreverse.app/docs/guide-media/tts-voice-narration)).

## 2. SillyTavern & RisuRealm Roleplay Chat (`st-chat`)
- **Card & World Compatibility**:
  - `chara_card` v1 / v2 / v3 (PNG `tEXt`/`iTXt`/`zTXt` with `ccv3` priority, JSON, `.charx`).
  - **RisuRealm / RisuAI Character Cards**: paste a RisuRealm link to import directly, with RisuAI macros, regex, default variables, background styles, and named portrait/expression image references.
  - Embedded & standalone **Lorebooks** (V3 decorators, constant/keyword entries, secondary keys, recursion, **EJS lorebook templates**, token budgets, and cached vector retrieval).
  - Regex pipelines, Prompt Presets (fast locally indexed picker + *Recently Used*), Quick Reply v2 (nested menus, conditionals, show/hide messages), STscript subset, and Card Beautify / HTML status bar skins.
- **Chat-to-Card Write-Back Export & Inline Card Editing**:
  - Export the current chat's modified lorebook, regex, card edits, and portrait directly back into a standard **Tavern PNG or JSON character card**.
  - Tap the character avatar to view and edit every card section (description, personality, scenario, lorebook, regex, scripts, rendering) inline.
- **Multi-Character Group Chat**: Multiple cards in one room with **Group Director**, auto charter, per-turn speaker direction, and 4 party play modes ([guide](https://foreverse.app/docs/guide-roleplay/set-up-and-run-a-roleplay-group-chat)).
- **Chat Presentation Modes**: Immersive full-portrait RP, IM messenger bubbles, Chat Theater stage, custom chat backgrounds, and non-streaming whole-block output toggle.
- **Session, Media & Turn Controls**: Multi-session saves, in-place regenerate with per-swipe collapsible reasoning, **multiple generated illustrations per message** (horizontal swipe + single-image delete), **Edit & Redraw** with direct art-style / aspect-ratio / model switching, user Personas, image vision input, voice input, per-message TTS, and long-image chat highlight sharing.

## 3. Character Library, Public Sources & Creation (`characters`)
- **Built-In Multi-Source Public Character Card Search**: Search, preview, and import directly inside the app from **Chub, Wyvern, Character Tavern, Pygmalion, and Botbooru** (enabled by default in the official direct APK edition).
- **10,000+ Card Bulk Import**: High-throughput local batch import (folders, SillyTavern backup ZIPs, PNG / JSON / `.charx`) without UI stalls, keeping tags & favorites intact on export.
- **Authoring Tools**: Full native card editor, AI-assisted Card Maker, one-tap card extraction from novel character dossiers, card-beautify cultural skin packs, and character dance video generation.
- **One-Tap Promotion**: Promote any character card into a long-term AI Companion.

## 4. Tavern Plugin Platform 2.0 (`st-plugins`)
- **Custom User Plugins (Local ZIP Sideloading)**: Import user-authored plugin ZIP packages (`manifest.json` + `plugin.js` + optional `ui.html`), run up to **4 concurrent background plugins**, use **Tavern Helper variables**, **EJS lorebook templates**, custom plugin slash commands, and model-callable plugin tools.
- **Editable Built-In Plugin Prompts & Dedicated Models**: Customize prompts for **Reply Ideas, Story Choices, Memory Extraction, and Auto Summary** (with one-tap reset to default), and assign dedicated models independently for Memory Extraction and Auto Summary.
- **Unified Next Suggestions Bar**: Combines Story Choices and Reply Ideas into one streamlined bar — tap to fill the input box, tap the arrow to send immediately, or refresh a new batch.
- **Long-Term Memory, Auto Context Compaction & State Tracking**: Keeps long roleplays coherent and prevents `400` context-window overflows ([guide](https://foreverse.app/docs/guide-roleplay/fix-memory-and-worldbook)).

## 5. Long-Term AI Companion 1.1 & Next-Gen Voice (`companion`)
- **Companion Creation, Memory & My Look**: Persistent editable local memory files, selectable roleplay style presets, affection & milestone archive, custom wallpapers/avatars/bubble themes, and reusable global **"My Look"** persona appearance for couple shots and new chats ([guide](https://foreverse.app/docs/guide-companion/create-companion)).
- **Daily Outfit, Wardrobe & Photo Studio**:
  - **Daily Outfit & Wardrobe**: companions change outfits daily, and selfies automatically reflect that day's outfit.
  - **Line-Art Pose Picker**: choose a photo pose from visual line-art tiles or let your companion pick.
  - **Life Snapshots, Milestone Letters & Day-N Keepsake Cards**: share with stylized templates or stitched long collages.
- **Digital Human Live & Next-Gen Voice Calls**:
  - **Digital Human Live** real-time animated presence with 6 dynamic mood loops (happy, shy, aggrieved, angry, jealous, laughing).
  - **Volcengine Doubao Speech (BYOK)**: TTS 2.0, Voice Cloning 2.0, real-time calls, speech recognition (ASR), and voice design.
  - **Alibaba Bailian Qwen-Audio 3.1 (Flash / Plus)**, **OpenAI & xAI Grok real-time calls**, classic calls with official or BYOK ASR, and **online-updating voice catalogs** without waiting for app updates.
- **Companion Phone & Autonomous World**: Memory-aware Moments replies, world forum/treehole, diary, schedule, 9 relationship mini-games, co-reading, customizable **NPC friends**, and illustrated gift mall.
- **Optional Cloud Companion & Proactive System Calls**: Opt-in **"Cloud Life"** keeps companions active while you're away, and with explicit permission companions can initiate **proactive system incoming calls**.

## 6. Local & Cloud Agent Workspace, Skills & MCP (`agent`)
- **Always-Available Workspace**: Accessible from Home, Reader, and Tavern via the persistent Floating Orb.
- **Sandboxed Multi-Domain Capabilities**: Read/search whole novels, write directly back into existing books or save as new books (with whole-operation undo), author/edit character cards & lorebooks with verification receipts, suggest art styles and paint via upfront **quote confirmation cards** (*Cancel costs nothing*), serialize comics, and adjust plugin settings.
- **Safety, Context & Extensibility**:
  - **3 Approval Modes**: Read-Only, Ask for Confirmation, Automatic ([guide](https://foreverse.app/docs/guide-agent/run-tasks-approve-and-rollback)).
  - **Version History & One-Tap Undo** for edits and syncs.
  - **Context-Usage Ring & Manual Compaction** directly below assistant replies.
  - **MCP (Model Context Protocol) Servers**, **Skill Library** (ZIP / GitHub import & community skill packs), **Subagents**, and **Custom Assistants** ([guide](https://foreverse.app/docs/guide-agent/custom-assistants)).
- **Optional Cloud Agent & Cloud Writer**: Run long Agent sessions or multi-chapter novel continuations in the cloud after leaving the app — receive system push notifications on completion, interject mid-run, and undo any sync cleanly.

## 7. AI Models, 62+ BYOK Providers, ComfyUI & Diagnostics (`ai-models`)
- **62+ Built-In BYOK Providers + Unlimited Custom Endpoints**: DeepSeek, OpenAI, Anthropic Claude, Google Gemini, xAI Grok, OpenRouter, Kimi, Zhipu GLM, Qwen / Alibaba Bailian, Volcengine Doubao Speech, MiniMax, Mistral, Perplexity, SiliconFlow, NovelAI, and any OpenAI/Anthropic-compatible relay or local server ([guide](https://foreverse.app/docs/guide-models/configure-byok-and-fix-errors)).
- **Direct Self-Hosted ComfyUI (No API Key Required)**: Connect your own ComfyUI instance for text-to-image, reference image-to-image, inpainting, and custom JSON workflows.
- **Per-Modality Defaults & Real Model Probes**: Independent default models for text, image, TTS, ASR, live call, and video, plus per-model capability probes with upfront confirmation before billable checks.
- **Optional Official Credits Channel**: Never-expiring pay-as-you-go credits billed by actual usage (5,000 free starter credits on first sign-in); low-balance automatic graceful shortening and credit-breaker protection for background tasks.
- **Diagnostics**: Built-in API Request Inspector (token usage, prefix-cache hit rates, latency, error diagnosis) and usage ledger.

## 8. Unified Worlds Shelf, Asset Gallery & Full Cross-Platform Backup (`shelf-and-import`)
- **Unified Worlds Shelf**: Filter by All / Books / Characters / Companions, plus Play / Finished / Drafts sub-filters, cover editing, pinning, and instant search.
- **Unified AI Media Gallery**: Browse, tag, favorite, and export all generated book illustrations, multi-image chat art, videos, and companion photos.
- **Complete Cross-Platform Whole-Library Backup (Android ↔ iOS)**:
  - Standard single-card / lorebook export is always free.
  - Full workspace ZIP backup (Pro) covers books, cards, lorebooks, avatars & *My Look*, Asset Center favorites & tags, asset packs, custom voices, reading stats, drafts, content-source subscriptions, plugin data, paid unplaced images/videos, and app settings (theme, font size, custom channels, favorite styles).
  - **Safe Additive Restore**: Restores across Android and iOS without duplicating cards or overwriting existing local data; **API keys are never included in backups** ([guide](https://foreverse.app/docs/guide-settings/export-backup-and-move-data)).

## 9. Community Plaza, Art-Style Sharing, Account & 8+ Languages (`community-settings-account`)
- **Community Plaza & Creator Share**: Discover and one-tap import character cards, presets, novels, interactive fiction, skill packs, and **community art styles**; publish your own character cards or art styles to earn **monthly creator credit shares**; invite friends for dual credit rewards and redeem multi-pack bundle codes.
- **8+ UI Languages & Flexible Sign-In**: Full localized UI in **Simplified Chinese, Traditional Chinese, English, Japanese, Korean, German, French, and Spanish**; sign in with **Apple, Google, or Email**, or start with **"Look around first"**; app-wide theme/icon customization, global UI font scale, and in-app updates (direct APK edition).
