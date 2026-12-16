# Foreverse Complete Feature Catalog (9 Modules)

> Snapshot synchronized with Foreverse's [268-feature web index](https://foreverse.app/docs/feature-index) and [24 step-by-step task guides](https://foreverse.app/docs). Last verified: `2026-12-16`.

---

## 1. Reader & Interactive Fiction (`reader`)
- **Format & Import**: Local TXT & EPUB import (single/batch), UTF-8 / GBK / GB18030 / UTF-16 auto-encoding detection, smart Chinese & English chapter detection, manual chapter split, cover customization.
- **Reading Comfort**: 5 page-turn styles (realistic curl, slide, scroll, cover, instant), custom fonts/size/line spacing, day/night/sepia/eye-care reading themes, highlights & notes, full-text search, reading progress sync.
- **Branching AI Continuation**:
  - Select any paragraph to **continue, expand, rewrite, or generate branching plot choices**.
  - Non-destructive append-only branch storage (original text never modified).
  - Visual branch switcher, diff comparison, and undo/rollback.
  - **In-Book Anywhere AI Rewrite** with task ledger and instant undo ([guide](https://foreverse.app/docs/guide-agent/agent-rewrite-anywhere)).
- **VN Theater Mode**: One-tap Visual Novel presentation (sprites, dialogue box, typewriter pacing, choice buttons) sharing the exact reading position.
- **Visual Media & Audio**:
  - **Automatic Comic Serialization**: Turn finished chapters into multi-panel comics automatically.
  - **Per-Paragraph Scene Illustration & Short Video**: Generate art or short video clips anchored to specific story passages.
  - **TTS Narration & Character Voices**: Full-book chapter-by-chapter audio playback with speed & voice controls ([guide](https://foreverse.app/docs/guide-media/tts-voice-narration)).
- **Spoiler-Free In-Book Character Chat**: Pick any character from the current novel — their knowledge stops strictly at your reading checkpoint.

## 2. SillyTavern-Compatible Roleplay Chat (`st-chat`)
- **Card & World Compatibility**: `chara_card` v1 / v2 / v3 (PNG `tEXt`/`iTXt`/`zTXt` with `ccv3` priority, JSON, `.charx`), embedded & standalone Worldbooks/Lorebooks (including V3 decorators), Regex scripts, Prompt Presets, Quick Reply v2, STscript subset, Beautify theme skins.
- **Multi-Character Group Chat**: Multiple cards in one room with activation rules and director controls ([guide](https://foreverse.app/docs/guide-roleplay/set-up-and-run-a-roleplay-group-chat)).
- **Chat Presentation Modes**:
  - **Immersive RP Mode** vs **Online/Messenger (IM) Mode** (multi-bubble chat pacing).
  - **Chat Theater Mode** (full-screen galgame sprite stage, line-by-line progression).
  - **Non-Streaming Whole-Block Output** option.
- **Session & Turn Controls**: Multi-session save slots, swipes/regenerate, edit/delete/rewind/branch from any turn, user Personas, per-world model & prompt overrides, image upload (vision), voice input, per-message TTS, inline translation, and **"Draw This Moment"** scene image cards.

## 3. Character Library & Creation (`characters`)
- **Multi-Source Import**: Local files (PNG / JSON / `.charx`), batch import, and direct community URL import (Chub, JanitorAI, etc.) ([guide](https://foreverse.app/docs/guide-roleplay/find-review-and-import-a-community-character-card)).
- **Authoring Tools**: Full native card editor, AI-assisted Card Maker, one-tap card extraction from novel characters, card-beautify cultural skin packs, and character dance video generation.
- **One-Tap Promotion**: Turn any imported or created character card into a long-term AI Companion.

## 4. Roleplay Plugin Center (`st-plugins` · 10 Toggleable Plugins)
- **Long-Term Memory & Automatic Context Compaction**: Summarizes historical turns to preserve continuity and avoid `400` context overflow errors ([guide](https://foreverse.app/docs/guide-roleplay/fix-memory-and-worldbook)).
- **Plot Options**: Generates branching next-beat suggestions mid-chat.
- **State Tracker**: Tracks scene state, inventory, relationships, or custom status fields.
- **Reply Inspiration**: Offers quick user-side response drafts when stuck.

## 5. Long-Term AI Companion (`companion`)
- **Companion Creation & Style**: Dedicated onboarding, persistent memory, selectable roleplay style presets, affection & status profile, custom skins, chat wallpapers, avatars, and bubble themes ([guide](https://foreverse.app/docs/guide-companion/create-companion)).
- **Active Presence**: **Proactive Messages** (with system notifications), **Voice Calls**, **Photo Updates / Selfies / Couple Photos** ([guide](https://foreverse.app/docs/guide-companion/companion-daily-use)).
- **Peek at Companion's Phone**: Interactive in-character phone with diary entries, daily schedule, and photo album.
- **Companion's Autonomous World**: Background world activity feed, treehole/forum posts, and customizable **NPC Friends** who interact in the world.
- **Interactive Props & Gift Mall**: Gifts, red packets, transfers, location cards, and narrative gift mall.

## 6. Built-In Agent Workspace, Custom Assistants & MCP (`agent`)
- **Always-Available Access**: Home top bar, profile entry, and persistent floating orb across bookshelf, reader, and tavern.
- **Sandboxed Multi-Domain Skills**: Read/write novels, author character cards, edit lorebooks/presets/regex, illustrate books, serialize comics, run chat quality diagnostics, and import from cloud drives.
- **Safety & Control**:
  - **3 Approval Modes**: Read-Only, Ask for Confirmation, Automatic ([guide](https://foreverse.app/docs/guide-agent/run-tasks-approve-and-rollback)).
  - **Version History & One-Tap Rollback** for all asset modifications.
  - **Background & Cloud Tasks**: Offload long tasks with explicit recovery states and monthly budget caps.
- **Extensibility**: Custom Assistants & Skills ([guide](https://foreverse.app/docs/guide-agent/custom-assistants)), **MCP (Model Context Protocol)** server connections, and Plugin Marketplace.

## 7. AI Models, BYOK (60+ Providers) & Diagnostics (`ai-models`)
- **60+ Built-In Providers + Custom Endpoints**: DeepSeek, OpenAI, Anthropic, Google Gemini, xAI Grok, OpenRouter, Kimi, Zhipu GLM, Qwen, MiniMax, Mistral, Perplexity, SiliconFlow, and any OpenAI/Anthropic-compatible proxy or local endpoint ([guide](https://foreverse.app/docs/guide-models/configure-byok-and-fix-errors)).
- **Per-Modality Defaults**: Configure independent default models for text, image, TTS, and video.
- **Official Credits Channel**: Optional login-based pay-as-you-go credits (never expire; 5,000 free credits on first sign-in) for users who don't want to manage keys.
- **Diagnostics & Cost Control**: API Request Inspector, usage & cost ledger, per-provider parameter compatibility controls (e.g. `stream_options`), prompt-cache optimization, and vector/RAG memory.

## 8. Bookshelf, Cloud Import, Gallery & Backup (`shelf-and-import`)
- **Unified Worlds Shelf**: Filter by All / Reading / Novels / Cards / Companions / Lorebooks; multi-select management, pinning, cover editing, and search.
- **Flexible Import**: Local storage, batch import, WebDAV / Nutstore / cloud drives, and local Wi-Fi transfer.
- **Unified AI Gallery**: Browse and save all generated illustrations, scene cards, and companion photos.
- **Backup & Device Migration**: Standard individual card/worldbook export (free), full one-tap ZIP backup (Pro), and free restore from backup ZIP on any device ([guide](https://foreverse.app/docs/guide-settings/export-backup-and-move-data)).

## 9. Community Plaza, Account & Appearance (`community-settings-account`)
- **Community Plaza**: Discover and one-tap import shared character cards, presets, novels, and theme skins; publish & share via codes; creator sharing rewards.
- **App Customization**: App-wide light/dark themes, global UI font scale (independent of reader font size), multi-language UI, email OTP login, Pro / credits / redeem codes, invite rewards, and in-app feedback & update checks.
