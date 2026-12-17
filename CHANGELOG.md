# Changelog

All notable public product releases for **Foreverse (Android & iOS)**, synchronized with in-app release notes.

---

## [1.1.6 – 1.1.7 (iOS)] - 2026-12

- **New First-Launch Welcome**: Sign in with Apple, Google, or email — or tap **Look around first** to explore without an account.
- **Editable Tavern Plugin Prompts**: Customize prompts for **Reply Ideas, Story Choices, Memory Extraction, and Auto Summary** (with one-tap reset to default); Extra Instructions now apply to Reply Ideas too.
- **Unified Next-Step Bar & Per-Plugin Models**: Reply Ideas and Story Choices share one streamlined bar (tap to fill, tap arrow to send immediately, tap refresh for a new batch); Memory Extraction and Auto Summary can each use their own dedicated model; the Agent can adjust plugin center settings for you.
- **1.1.7**: Stability fixes and polish across iOS.

## [1.1.5] - 2026-12-08

- **Multiple Illustrations per Tavern Message**: Generate multiple scene illustrations on a single character-chat message with horizontal swipe, page indicators, and one-tap deletion of the current image in full view.
- **Upgraded Edit & Redraw**: Switch art style, aspect ratio, and image model directly from Edit & Redraw; the prompt box stays focused on the scene description without stacking stale style tags.
- **Sharper Reader & Tavern Scene Art**: Better story framing, character appearance, outfit continuity, and multi-character placement, with richer lighting and composition when no style is selected.
- **Faster Presets & Cached Vector Retrieval**: Local index loading + *Recently Used* group in the preset picker; query embedding caching and hardened local-index concurrency for vector memory and lorebook retrieval.

## [1.1.4] - 2026-12-05

- **Chat-to-Card Write-Back Export**: New *Chat › All tools › Export › Character card* writes the chat's modified lorebook, regex, edits, and portrait directly into a standard Tavern PNG or JSON character card.
- **Inline Card Field Viewer & Editor**: Tap a character's avatar in chat to inspect and edit description, personality, scenario, lorebook, regex, card scripts, and rendering section by section.
- **Export & RisuAI Fixes**: Library exports preserve tags, favorites, lorebook entry names/priorities, and assistant/smart-import edits; RisuAI cards' named image/expression references display properly; faster bookshelf progress updates on large libraries.

## [1.1.3] - 2026-12-04

- **Optional Portrait Fallback**: New *Show portraits when no avatar* switch in Appearance (off by default — avatarless characters show their initial letter); user-picked avatars always display as chosen.
- **Relay & Card Fixes**: Fixed self-hosted relays that concatenate two reply chunks; replacing a RisuAI card with a standard Tavern card cleanly clears prior regex.

## [1.1.2] - 2026-12-03

- **RisuRealm / RisuAI Character Cards**: Paste a RisuRealm link to import directly, with RisuAI macros, regex, default variables, and background styles working natively.
- **In-Place Regenerate & Per-Swipe Reasoning**: Regenerating refreshes replies and reasoning in place (restoring the previous reply if canceled or failed); swiping between replies shows each reply's own reasoning.
- **Official Vision Restore**: Default official model DeepSeek Flash supports image inputs again across Agent and Companion chats.

## [1.1.1] - 2026-12-01

- **Tavern Plugin Platform 2.0**: Support for local ZIP sideloaded user plugins (`manifest.json` + `plugin.js` + optional `ui.html`), up to 4 concurrent background plugins, **Tavern Helper variables**, **EJS lorebook templates**, plugin slash commands, and model-callable plugin tools.
- **Volcengine Doubao Speech & Alibaba Bailian Qwen-Audio 3.1**: Added Doubao Speech (TTS 2.0, Voice Cloning 2.0, live calls, ASR, voice design via BYOK) and Qwen-Audio 3.1 (Flash / Plus); custom speech providers support a default voice; provider voice lists now update online without requiring an app update.
- **Complete Cross-Platform Whole-Library Backup**: Now also backs up avatars & *My Look*, Asset Center favorites/tags, asset packs, custom voices, reading stats, drafts, content-source subscriptions, plugin data, paid unplaced images/videos, and app settings. Additive restore never overwrites existing items, and **API keys are never backed up**.
- **10,000+ Bulk Card Import & Faster Reader/TTS**: Smoothly imports tens of thousands of cards; faster large-TXT import with Jinjiang `☆` chapter title detection; faster audiobook startup with voice-switch resume and duplicate-charge protection; redesigned Character Card Settings & unified Lorebook management; Quick Reply v2 nested menus/conditionals/show-hide script fixes.

## [1.1.0] - 2026-11-23

- **Full Visual Redesign**: Refreshed Shelf (*Your Worlds*), Reader, Tavern Chat, Companion, Community, and Settings layouts across Android and iOS.
- **Nearly 60 Art Styles & Style Community**: Cover-based style picker with Female/Male sample toggle; browse, favorite, draw with shared community styles, or publish your own style to earn monthly creator credit shares.
- **My Look & Redesigned Image Panel**: Set your personal appearance once for couple photos and new chats; single-screen style cover, ratio, model, *"What to draw"*, *"Who's in it"*, and *"Help me write"* scene drafting; paid images return to your book even if you leave mid-generation.
- **Companion 1.1 Upgrade**: **Daily Outfit & Wardrobe** (changes outfits daily and carries into selfies), **line-art pose picker**, life snapshots, milestone letters, Day-N keepsake cards, share templates & collages, redesigned Companion profile/*Us* hub, and illustrated gifts.
- **Agent-Assisted Drawing**: Ask the Agent to paint — it suggests fitting art styles and presents a clear confirmation card with style, model, and credit quote before drawing (*Cancel costs nothing*).

## [1.0.68 – 1.0.75] - 2026-10 – 2026-11

- **1.0.75**: Added **Traditional Chinese** UI (expanding to 8+ full UI languages: EN, 简体中文, 繁體中文, JA, KO, DE, FR, ES); paid-but-unfetched image recovery notice without re-charging; improved companion standard-portrait appearance descriptions.
- **1.0.72**: Added **Context-Usage Ring & manual compaction** under Agent replies; Companion Phone (Moments, forum, diary) uses the companion's selected chat model with memory-aware Moments replies.
- **1.0.70 – 1.0.71**: Unified **Next Suggestions** bar in chat; automatic web-shop sign-in for non-Simplified-Chinese locales and direct Pro upgrade in website APK edition; polished EN/DE/FR/ES/JA/KO layouts.
- **1.0.69**: Classic voice calls support official or BYOK speech recognition (ASR); **OpenAI** added to real-time live calls (alongside xAI Grok and other providers); reader selection & chat auto-scroll crash fixes.
- **1.0.68**: **Invite Friends** dual credit rewards and **Character Card Creator Share** monthly credit payouts; community preference onboarding.

## [1.0.67] - 2026-10-18

- **Optional Cloud Continuation**: Run **Cloud Agent**, **Cloud Writer**, and **Cloud Companion** (*Cloud Life*) in the background after leaving the app with push notifications on completion, mid-run interjections, and sync undo; opt-in **proactive system incoming calls** from companions.
- **Self-Hosted ComfyUI Integration**: Connect your own ComfyUI directly with no API key required — supports text-to-image, reference img2img, inpainting, and custom workflows.
- **Agent Write-Back & Reader Polish**: Write Agent output directly into existing books or save as new books (with undo); **10+ reader page-turn effects** (fade, wipe, circular reveal, parallax, etc.) with preview; accurate actually-read chapter marking; customizable Tavern chat backgrounds; cross-platform Android ↔ iOS backup restore without card duplication.

## [1.0.37 – 1.0.42] - 2026-08 – 2026-09

- **1.0.42**: **Built-in 5 Public Character Card Sources** — search, preview, and import in-app from **Chub, Wyvern, Character Tavern, Pygmalion, and Botbooru** (enabled by default in the official direct APK edition).
- **1.0.41**: Per-model live capability probes (text, speech, image, video) with upfront charge confirmation; enhanced **Radio Drama** narrator/role voice planning and chapter/branch-safe recovery; hardened long-book Reader context.
- **1.0.37**: **Full Reeden RED04 Theme Package Import** — app backgrounds, nine-slice cards, dock icons, cover galleries, splash art, and per-book reading typography profiles carried into listening mode.

## [1.0.0 – 1.0.32] - 2026-07 – 2026-08

- Official dual-platform launch on Android (Google Play & Direct Official APK) and iOS (App Store).
- Non-destructive multi-branch AI novel reader, **VN Theater**, one-tap **Book/Card-to-Playable-Fiction adaptation**, automatic comic serialization, and chapter-cached TTS.
- Native SillyTavern mobile client (`chara_card` v1–v3, `.charx`, lorebooks with recursive scan, regex, presets, Quick Reply v2, Group Director & 4 party modes).
- Long-term AI Companion with **Digital Human Live** (6 animated mood loops), proactive messages, real-time voice calls, Companion Phone (9 mini-games, diary, forum, co-reading), and customizable NPC friends.
- Built-in Agent Workspace with 3 approval modes, version history rollback, custom assistants, skills, and **MCP** server support.
- Open-sourced [`character-card-skills`](https://github.com/foreverse-app/character-card-skills), [`character-card-tools`](https://github.com/foreverse-app/character-card-tools), [`awesome-sillytavern-mobile`](https://github.com/foreverse-app/awesome-sillytavern-mobile), [`awesome-ai-fiction`](https://github.com/foreverseapp/awesome-ai-fiction), [`webnovel-continuation-bench`](https://github.com/foreverseapp/webnovel-continuation-bench), [`fiction-continuation-prompts`](https://github.com/foreverseapp/fiction-continuation-prompts), and [`zh-ai-flavor-rules`](https://github.com/foreverseapp/zh-ai-flavor-rules).
