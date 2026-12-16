<div align="center">
  <img src="assets/app-icon.png" alt="Foreverse 新梦图标" width="108" height="108" />

  <h1>Foreverse · 新梦</h1>

  <p>
    <strong>安卓 &amp; iOS 原生 AI 小说阅读续写器 · 手机酒馆（SillyTavern 兼容）客户端 · 长期记忆 AI 伴侣</strong>
  </p>

  <p>
    导入本地 TXT / EPUB 小说无损多分支 AI 续写 · 免 Termux 免服务器直导酒馆角色卡（v1–v3）、世界书、预设、正则与群聊 · 自带 API Key（BYOK，内置 60+ 供应商零加价）· 无月费订阅
  </p>

  <p>
    <a href="README.md">English</a> ·
    <a href="README_CN.md"><strong>简体中文</strong></a> ·
    <a href="docs/FEATURES.md">9 大模块完整功能清单</a> ·
    <a href="docs/SILLYTAVERN-COMPATIBILITY.md">SillyTavern 兼容矩阵</a>
  </p>

  <p>
    <a href="https://foreverse.cn/download"><img src="https://img.shields.io/badge/官网安卓直装-APK%20v1.1.5-2563EB?style=for-the-badge&logo=android&logoColor=white" alt="大陆官网安卓 APK 下载" /></a>
    <a href="https://play.google.com/store/apps/details?id=app.foreverse.android"><img src="https://img.shields.io/badge/Google%20Play-Android-34A853?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play 下载" /></a>
    <a href="https://apps.apple.com/app/id6791037004"><img src="https://img.shields.io/badge/App%20Store-海外区%20iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="App Store 下载" /></a>
  </p>

  <p>
    <a href="https://foreverse.cn"><img src="https://img.shields.io/badge/中文官网-foreverse.cn-1E293B?style=flat-square" alt="中文官网" /></a>
    <a href="https://foreverse.cn/zh/labs"><img src="https://img.shields.io/badge/免费网页工具-70%2B%20本地零上传-0F766E?style=flat-square" alt="免费网页小工具" /></a>
    <a href="https://foreverse.cn/zh/research/fiction-bench"><img src="https://img.shields.io/badge/开源评测-小说续写榜-7C3AED?style=flat-square" alt="小说续写评测" /></a>
    <a href="https://foreverse.cn/zh/docs"><img src="https://img.shields.io/badge/使用教程-24篇指南%20%26%20268项功能-475569?style=flat-square" alt="使用教程" /></a>
    <a href="https://x.com/foreversesup"><img src="https://img.shields.io/badge/X-@foreversesup-000000?style=flat-square&logo=x&logoColor=white" alt="X 官方号" /></a>
  </p>
</div>

---

> **仓库说明**：本仓库是 **Foreverse（新梦）** 的官方产品主页、版本发布日志、SillyTavern 兼容状态矩阵、中文/英文文档导航与公开问题反馈中心。客户端主程序闭源；我们配套的角色卡创作技能包、角色卡/世界书诊断工具库、小说续写提示词包、中文去 AI 味规则集、评测数据与行业清单均在 [`foreverse-app`](https://github.com/foreverse-app) 和 [`foreverseapp`](https://github.com/foreverseapp) 下开源。
>
> *免责声明：Foreverse 是独立开发的原生移动应用，兼容 SillyTavern（酒馆）数据格式（`chara_card` v1–v3、世界书、正则、预设、快速回复），与 SillyTavern 官方项目无隶属或背书关系。*

---

## 核心界面一览

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/feature-branching.jpg" alt="多分支 AI 小说续写" width="210" /><br />
      <sub><strong>多分支 AI 续写</strong><br />任意段落生成剧情选项并分叉，绝不覆盖原文</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/feature-book-cast.jpg" alt="书内防剧透角色聊" width="210" /><br />
      <sub><strong>防剧透书内角色聊</strong><br />角色记忆严格停在你当前读到的章节进度</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/feature-tavern-cards.jpg" alt="一键导入酒馆角色卡" width="210" /><br />
      <sub><strong>原生手机酒馆</strong><br />一键导 PNG / JSON / .charx 角色卡、世界书与正则</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/ui-vn-theater.jpg" alt="VN 视觉小说剧场模式" width="210" /><br />
      <sub><strong>VN 剧场模式</strong><br />小说与角色聊天一键切全屏立绘视觉小说演出</sub>
    </td>
  </tr>
</table>

---

## 为什么做 Foreverse（新梦）？

手机上想玩 AI 小说续写或者 SillyTavern（酒馆），过去基本只有两条拧巴的路：要么折腾 Termux / Node.js / 云服务器（锁屏容易掉线、iPhone 原生跑不了），要么进封闭的托管聊天 App（角色带不走、按月扣订阅、模型加价高）。

**Foreverse 把「AI 分支小说阅读器」和「原生手机酒馆 + 长期 AI 伴侣」放进同一个本地优先的原生 App 里：**

1. **导入你自己的书，让故事无限分叉**：TXT / EPUB 一键导书，读到任意一段都能续写、扩写、改写、出剧情选项、切视觉小说（VN）演出、自动画漫画连载、逐段配图/配视频、TTS 听书，还能随时把书里的人物叫出来防剧透聊天。
2. **手机直接开酒馆，免 Termux 免部署**：原生导入 `chara_card` v1–v3 角色卡（PNG / JSON / `.charx`）、世界书、预设、正则、快速回复、美化皮肤和群聊；支持自带 60+ 家 API Key（DeepSeek / Kimi / 智谱 GLM / 通义千问 / OpenRouter / Claude / Gemini / OpenAI / 中转站等），Key 加密存在本机，请求直连供应商零加价。

---

## 全功能清单（9 大模块 · 268 项文档化功能）

完整逐项功能拆解见 **[docs/FEATURES.md](docs/FEATURES.md)**，也可直接在线搜索 **[268 项功能索引](https://foreverse.cn/zh/docs/feature-index)**。

### 1. AI 小说阅读与多分支续写
- **导书与专业阅读器**：支持本地 **TXT / EPUB** 单本或批量导入（自动识别 UTF-8 / GBK / UTF-16 编码与中英文章节）、坚果云 / WebDAV 网盘导书、局域网 **Wi-Fi 传书**；支持 5 种翻页方式、字号行距与字体自定义、夜间/护眼主题、划线笔记、全文搜索。
- **无损多分支 AI 续写**：选中任意段落即可 **续写、改写、扩写、生成剧情选项卡**；每选一个走向就长出一条独立分支，原书正文永远完整保留，随时切换分支、对照原文或撤销回滚。
- **书内任意位置 AI 改写**：支持在书内任意章节位置发起改写任务，全程留痕、一键撤销。
- **VN 剧场模式（视觉小说演出）**：把正在读的小说一键切换为带立绘、对话窗、打字机节奏和选项分支的视觉小说演出，进出共享同一阅读进度。
- **漫画连载与逐段配图/配视频**：读完一章自动把章节画成连载条漫；也支持选中任意段落实时生成插画或短视频。
- **TTS 听书与角色配音**：整本按章朗读，支持多档语速与角色音色区分。
- **防剧透书内角色聊**：读到第 3 章喜欢上某个角色，一键建档开聊——TA 只知道你已经读过的情节，绝不提前剧透。

### 2. 原生手机酒馆（SillyTavern 兼容角色扮演）
- **免 Termux / 免 Node.js / 免电脑**：安卓与 iPhone 装上即用，直接读取本地文件。
- **全格式角色卡导入与制作**：支持 **PNG（`tEXt`/`iTXt`/`zTXt`，按酒馆顺序优先读 `ccv3`）、JSON、`.charx` 压缩包**（v1 / v2 / v3），支持直接粘贴 **Chub / JanitorAI 等社区链接导卡**；内置完整卡编辑器、AI 辅助建卡，以及从小说人物一键转角色卡。
- **世界书（Lorebook）深度兼容**：支持随卡世界书与独立世界书 JSON，兼容 **V3 装饰器（decorators）**、绿灯（关键词触发）/ 蓝灯（常驻）、次要关键词、递归触发、扫描深度与 token 预算控制。
- **预设、正则、快速回复与美化皮肤**：导入酒馆 Prompt 预设、正则脚本管线、Quick Reply v2、STscript 子集、用户人设（Persona）、单角色世界覆盖设置，以及整套文化母题角色卡美化皮肤。
- **多角色群聊**：多张角色卡同场互动，支持多种激活策略与导演控制。
- **多种聊法随心切**：
  - **沉浸扮演模式** 与 **线上聊模式**（像微信/IM 那样自然分条发气泡）
  - **聊天剧场模式**：把角色聊天一键切全屏立绘、一句一句推进的 galgame 演出
  - **整段直出开关**：支持关闭流式逐字输出，整段一次显示
- **实用聊天增强**：多版本重生成（swipe）、历史任意楼层回溯/分叉、传图对话（视觉理解）、语音输入、按消息 TTS 朗读、消息翻译，以及 **「画下这一刻」（时刻卡）**——选中最近几条高光对话直接画成插图收藏。

### 3. 酒馆插件中心（10 个可独立开关的增强插件）
- **长记忆与上下文自动压缩**：聊太长不再忘设定、也不易触发上下文超限 `400` 报错；
- 另含 **剧情选项、状态追踪、回复灵感** 等常用扮演增强插件，按需一键开关。

### 4. 长期记忆 AI 伴侣
- **专属伴侣模式**：从零养成或把任意角色卡一键设为伴侣，拥有长期记忆、性格与扮演风格预设、独立资料档案、好感度/状态报告，以及自定义头像、聊天气泡与皮肤装扮。
- **主动消息与实时语音通话**：离开 App 后 TA 也会结合时间与记忆主动发消息找你，还能直接打语音电话。
- **照片动态、自拍与跳舞视频**：支持要自拍、拍合照、看 TA 的照片动态，以及生成角色跳舞短视频。
- **偷看 TA 的手机**：进入伴侣的虚拟手机，翻看 TA 的日记、日程表与相册。
- **TA 的世界与朋友们**：伴侣拥有后台持续自转的个人世界与树洞/论坛动态，你还可以自定义添加 NPC 朋友进群插话。
- **互动道具与礼物商城**：支持发红包、转账、发位置、送礼物，以及在礼物商城里互送互动道具。

### 5. App 内智能体（Agent）、自定义助手与 MCP
- **悬浮球与 Agent 工作台**：首页、阅读页、酒馆页随时唤起，让 AI 助手帮你读写小说、建角色卡、改世界书/预设/正则、批量配图画漫画、从网盘导书。
- **三档审批模式 + 版本历史一键回滚**：支持「只读 / 每次确认 / 自动执行」三档审批，写文件或花钱前透明展示动作，不满意随时在版本历史里一键回滚。
- **后台与云端离场长任务**：确认后可切出 App 继续跑，配账户级月度额度上限控制。
- **自定义助手、技能与 MCP**：支持创建自定义助手、管理技能授权、接入外部 **MCP 服务器** 与插件市场工具。

### 6. 自带 API Key（BYOK · 60+ 供应商）与无订阅定价
- **内置 60+ 模型供应商预设**：DeepSeek、Kimi、智谱 GLM、通义千问 Qwen、MiniMax、OpenRouter、OpenAI、Anthropic Claude、Google Gemini、xAI Grok、硅基流动等，同时支持任意自定义 OpenAI / Anthropic 兼容中转站与本地部署接口。
- **Key 本地加密、请求直连零加价**：你的 Key 只存在自己手机里，对话和续写直连供应商；支持文本/图片/语音/视频按模态分别设默认模型、前缀缓存优化、向量记忆，并提供完整的 **API 请求记录与报错排查日志**。
- **无按月自动续费订阅**（完整说明见 [foreverse.cn/zh/pricing](https://foreverse.cn/zh/pricing)）：

| 方案 | 费用 | 包含内容 |
| :--- | :--- | :--- |
| **免费版（BYOK 自带 Key）** | **¥0 / 月** | 完整支持 60+ 供应商自带 Key（零加价），免费库上限 **3 本书 + 3 张角色卡 + 3 个伴侣**，支持免费恢复备份 |
| **官方积分包（可选）** | **¥19 / $2.99 起（永不过期）** | 不想自己折腾 Key 时直接用官方多模型渠道；**首次登录送 5,000 积分** |
| **Pro 终身版（一次性买断）** | **¥144 / $19.99 一次** | 解除本地书架/角色卡/伴侣数量上限 + 解锁一键 **整库 ZIP 本地备份**（换机搬家无忧） |

### 7. 书架管理、画廊、搬家与社区广场
- **统一「世界」书架 & AI 画廊**：小说、角色卡、伴侣、世界书、互动作品统一管理；所有生成插图、伴侣照片、时刻卡自动归档到统一画廊。
- **整库备份与跨设备搬家**：随时导出标准 PNG/JSON 角色卡和世界书，Pro 支持一键整库 ZIP 备份，任何设备免费一键恢复。
- **社区广场与口令分享**：逛社区角色卡、预设、小说和主题皮肤一键导入，也支持发卡分享与创作分成。

---

## 70+ 免费浏览器小工具（`foreverse.cn/zh/labs` · 本地零上传）

以下全部工具 **免登录、免费、在浏览器本地运行，不上传你的卡或小说文件**：

- **角色卡工具链**：[角色卡工作台 (CCv3 编辑器)](https://foreverse.cn/zh/labs/card-studio) · [角色卡体检器](https://foreverse.cn/zh/labs/card-checkup) · [双语角色卡翻译器](https://foreverse.cn/zh/labs/card-translator) · [v1/v2/v3 格式转换](https://foreverse.cn/zh/labs/card-convert) · [JanitorAI 卡转换](https://foreverse.cn/zh/labs/janitor-card-convert) · [角色卡对比器](https://foreverse.cn/zh/labs/card-diff) · [角色卡瘦身](https://foreverse.cn/zh/labs/card-slimmer) · [发布前 20 项质检清单](https://foreverse.cn/zh/labs/card-release-checklist)
- **世界书、预设、正则与前端卡**：[独立世界书编辑器](https://foreverse.cn/zh/labs/lorebook-editor) · [世界书绿灯/蓝灯触发测试](https://foreverse.cn/zh/labs/lore-trigger) · [世界书体检医生](https://foreverse.cn/zh/labs/lorebook-doctor) · [小说按章拆书转世界书](https://foreverse.cn/zh/labs/novel-to-lorebook) · [预设查看器](https://foreverse.cn/zh/labs/preset-viewer) · [酒馆配置对比合并](https://foreverse.cn/zh/labs/tavern-config-diff) · [正则调试器](https://foreverse.cn/zh/labs/regex-tester) · [MVU / Zod / EJS 变量卡校验器](https://foreverse.cn/zh/labs/mvu-validator) · [状态栏 / 小手机可视化生成器](https://foreverse.cn/zh/labs/status-bar-maker) · [酒馆主题配色设计器](https://foreverse.cn/zh/labs/tavern-theme-designer)
- **小说、EPUB 与去 AI 味**：[TXT 书籍体检器](https://foreverse.cn/zh/labs/book-checkup) · [TXT 转 EPUB](https://foreverse.cn/zh/labs/epub-maker) · [EPUB 换封面](https://foreverse.cn/zh/labs/epub-cover-changer) · [中文 AI 味检测器](https://foreverse.cn/zh/labs/ai-flavor) · [复读检测医生](https://foreverse.cn/zh/labs/repetition-doctor) · [抢话/代写检测器](https://foreverse.cn/zh/labs/impersonation-checker) · [剧情分支地图](https://foreverse.cn/zh/labs/branching-story-map)
- **BYOK 算账与接口排查**：[BYOK 账单计算器](https://foreverse.cn/zh/labs/cost-calc) · [缓存省钱计算器](https://foreverse.cn/zh/labs/cache-calc) · [API Key 连通性测试](https://foreverse.cn/zh/labs/api-key-tester) · [大模型实时价格表](https://foreverse.cn/zh/labs/price-table) · [Token 计数器](https://foreverse.cn/zh/labs/token-counter)

---

## 下载与校验

- **大陆安卓官网直装 APK**：[foreverse.cn/download](https://foreverse.cn/download)（当前版本 **`v1.1.5`**，132 MB）
  - 官方包 SHA-256 校验码：`f9e001e73b1e933cc7adcfb4348b5774328833c6e6fb03f11afc305f3be8b7ad`
- **Google Play（安卓国际版）**：[Google Play 商店页](https://play.google.com/store/apps/details?id=app.foreverse.android)
- **App Store（iPhone / iPad，海外部分地区）**：[App Store 商店页](https://apps.apple.com/app/id6791037004)
- *提示：官网 APK 版与 Google Play 版数据目录互相隔离，不能直接覆盖安装；切换渠道前请先导出备份。*

---

## 坦诚说明：哪些人可能不适合 Foreverse？

- **想要 PC / Mac 桌面端**：目前只做了 Android 和 iOS 原生端，还没有电脑桌面端。
- **强依赖 SillyTavern 第三方桌面 JS 扩展插件**：手机原生端无法直接运行酒馆网页版里的任意自定义 JS 扩展，重度扩展玩家建议继续用电脑酒馆或 Termux/Wivern 完整壳。
- **要求客户端本身必须开源**：本 App 客户端闭源（只开源了技能包、角色卡诊断工具库、提示词、规则与评测数据）；若只要纯开源客户端可参考 ChatterUI、LettuceAI 或原版 SillyTavern。

---

## 高频问题（FAQ）

### 手机上不想装 Termux，安卓和 iPhone 能直接玩酒馆角色卡吗？
可以。Foreverse 是原生安卓和 iOS 客户端，直接导入 PNG / JSON / `.charx` 格式的 `chara_card` v1–v3 角色卡、世界书、预设、正则与群聊，不需要折腾 Termux、Node.js 或自建服务器。详见 [手机酒馆说明页](https://foreverse.cn/zh/sillytavern-android) 与 [酒馆整站搬家指南](https://foreverse.cn/zh/docs/guide-roleplay/migrate-from-sillytavern)。

### 用自己的 DeepSeek / OpenRouter 等 API Key 会收中转费吗？
不会。BYOK 模式下你的 API Key 加密存在手机本地，请求直连你配置的服务商，Foreverse 不加价、不收月费。

### 续写本地小说会把原来的 TXT / EPUB 改乱吗？
不会。所有 AI 续写和剧情分支都单独保存在追加式分支记录里，原书正文一字不动，随时可以切回原文、切到别的分支或一键撤销。

---

## 我们的开源生态仓库

| 仓库 | 说明 | 协议 |
| :--- | :--- | :---: |
| [`foreverse-app/character-card-skills`](https://github.com/foreverse-app/character-card-skills) | 角色卡创作 Agent 技能包 + 15 张原创角色卡 + 校准过的 AI 味检测器（适配 Claude Code / Cursor / Codex / Gemini CLI） | MIT |
| [`foreverse-app/character-card-tools`](https://github.com/foreverse-app/character-card-tools) | 零依赖 TypeScript / Node CLI 角色卡工具库：CCv1–v3 体检、版本转换、字段/世界书 Diff、世界书触发与正则模拟 | MIT |
| [`foreverse-app/awesome-sillytavern-mobile`](https://github.com/foreverse-app/awesome-sillytavern-mobile) | 手机玩酒馆（SillyTavern）全路线中立索引：Termux、安卓打包壳、远程部署与各原生兼容 App | CC0-1.0 |
| [`foreverseapp/awesome-ai-fiction`](https://github.com/foreverseapp/awesome-ai-fiction) | 中英双语 AI 小说续写、角色扮演、伴侣、TTS 与本地优先工具精选清单 | CC0-1.0 |
| [`foreverseapp/webnovel-continuation-bench`](https://github.com/foreverseapp/webnovel-continuation-bench) | 多模型长篇小说续写评测方法论、三大失效模式与公开数据集 | MIT |
| [`foreverseapp/fiction-continuation-prompts`](https://github.com/foreverseapp/fiction-continuation-prompts) | 162 套实测小说续写、剧情选项与画面提示词模板 | MIT |
| [`foreverseapp/zh-ai-flavor-rules`](https://github.com/foreverseapp/zh-ai-flavor-rules) | 中文 AI 味检测规则集与零依赖参考实现 | MIT |

---

## 反馈与联系

- **提 Bug / 角色卡或世界书兼容问题**：[新建 Issue](https://github.com/foreverse-app/foreverse/issues/new/choose)
- **功能许愿与玩家讨论**：[GitHub Discussions](https://github.com/foreverse-app/foreverse/discussions)
- **官网与教程**：[foreverse.cn](https://foreverse.cn) · [foreverse.app](https://foreverse.app)
- **官方 X**：[@foreversesup](https://x.com/foreversesup) · **支持邮箱**：`support@foreverse.app`
