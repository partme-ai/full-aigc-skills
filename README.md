<div align="center">

# Full AIGC Skills

**100+ 个 Agent Skills。14 个技能包。一个统一生态。**

*图像 · 视频 · 音频 · 音乐 · 文本 · 多模态 — 生产级品质，独立安装的 AIGC 技能。*

[![Stars](https://img.shields.io/github/stars/partme-ai/full-aigc-skills?style=social)](https://github.com/partme-ai/full-aigc-skills)
[![License](https://img.shields.io/badge/License-Apache%202.0-green)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-purple)](https://agentskills.io)

[English](./README.en.md)

[简介](#简介) ·
[安装](#安装) ·
[技能目录](#技能目录) ·
[社区资源](#社区资源) ·
[架构](#架构) ·
[贡献](#贡献指南)

</div>

---

## 简介

**Full AIGC Skills** 是面向 AI 生成内容 (AIGC) 的 Agent Skills 导航站 — 涵盖图像生成、视频创作、音频合成、音乐制作、文本生成和多模态工作流。所有技能遵循 [Agent Skills 规范](https://agentskills.io/)，可独立安装。

本仓库原为国内 AIGC 平台技能的 monorepo。2026 年 6 月，我们将所有技能拆分为 [full-aigc-skills](https://github.com/full-aigc-skills) GitHub 组织下的 **13 个独立包**。本仓库现为目录、导航站和社区资源中心。

> **迁移完成（2026 年 6 月）**：全部 116 个技能已迁移到 [full-aigc-skills](https://github.com/full-aigc-skills) / [partme-ai](https://github.com/partme-ai) 组织下的独立仓库。本仓库现在是目录和导航站。

### 覆盖领域

| 领域 | 问题 | 解决方案 |
|------|------|----------|
| **图像生成** | 文生图、图像编辑、风格迁移 | 每个平台配备专属提示词 + CLI 技能 |
| **视频创作** | 文生视频、图生视频、视频编辑 | 提示词工程 + API 集成技能 |
| **音频/音乐** | TTS、音乐生成、音效合成 | 多模态工具集 + 音乐制作技能 |
| **文本生成** | LLM 写作、翻译、摘要 | 平台特定文本生成技能 |
| **多模态融合** | 跨模态任务、多模态对话 | OCR、VLM、Embedding、多模态工具集技能 |

---

## 生态

<!-- ecosystem-navigation:start -->

| 方向 | 适用任务 | 目录与安装 | 组织 |
| --- | --- | --- | --- |
| Full Stack Skills | 软件开发、架构设计、测试与运维 | [PartMe.AI / full-stack-skills](https://github.com/partme-ai/full-stack-skills) | [full-stack-skills](https://github.com/full-stack-skills) |
| Full AIGC Skills | 图像、视频、音频等内容创作 | [PartMe.AI / full-aigc-skills](https://github.com/partme-ai/full-aigc-skills) | [full-aigc-skills](https://github.com/full-aigc-skills) |
| Full Stack Plugins | 研发与运维的工具集成和工作流 | [PartMe.AI / full-stack-plugins](https://github.com/partme-ai/full-stack-plugins) | [full-stack-plugins](https://github.com/full-stack-plugins) |
| Full AIGC Plugins | 内容制作的工具集成和生成工作流 | [PartMe.AI / full-aigc-plugins](https://github.com/partme-ai/full-aigc-plugins) | [full-aigc-plugins](https://github.com/full-aigc-plugins) |

<!-- ecosystem-navigation:end -->

### 相关资源

| 资源 | 链接 |
|------|------|
| **Agent Skills 规范** | [agentskills.io](https://agentskills.io) |
| **Skills CLI** | [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) |
| **PartMe.AI** | [github.com/partme-ai](https://github.com/partme-ai) |

---

## 安装

一条命令安装任意技能包：

```bash
npx skills add full-aigc-skills/dreamina-skills  # 即梦 图像&视频&3D (36 个技能)
npx skills add full-aigc-skills/zhipu-skills     # 智谱 文本/图像/视频/音频 (8 个技能)
npx skills add full-aigc-skills/coze-skills      # 扣子 ASR/TTS/图像/搜索 (6 个技能)
```

或安装包中的特定技能：

```bash
npx skills add full-aigc-skills/dreamina-skills --skill jimeng-prompt-text2image
```

---

## 技能目录

| 平台 | 包 | ⭐ Stars | 技能数 | 安装 |
|------|---|:------:|:------:|------|
| 🌟 **Baoyu 精选** | [baoyu-skills](https://github.com/JimLiu/baoyu-skills) | 21.4k | 21 | `npx skills add JimLiu/baoyu-skills` |
| 🎨 **即梦 (Jimeng)** | [dreamina-skills](https://github.com/full-aigc-skills/dreamina-skills) | — | 36 | `npx skills add full-aigc-skills/dreamina-skills` |
| 🎬 **Blender 制作** | [blender-skills](https://github.com/full-aigc-skills/blender-skills) | — | 23 | `npx skills add full-aigc-skills/blender-skills` |
| 🧠 **智谱 (Zhipu)** | [zhipu-skills](https://github.com/full-aigc-skills/zhipu-skills) | — | 8 | `npx skills add full-aigc-skills/zhipu-skills` |
| 🤖 **扣子 (Coze)** | [coze-skills](https://github.com/full-aigc-skills/coze-skills) | — | 6 | `npx skills add full-aigc-skills/coze-skills` |
| 🎞️ **视频工厂** | [video-factory-skills](https://github.com/full-aigc-skills/video-factory-skills) | — | 5 | `npx skills add full-aigc-skills/video-factory-skills` |
| 🖼️ **图片工厂** | [image-factory-skills](https://github.com/full-aigc-skills/image-factory-skills) | — | 4 | `npx skills add full-aigc-skills/image-factory-skills` |
| 🎬 **Maya 制作** | [maya-skills](https://github.com/full-aigc-skills/maya-skills) | — | 4 | `npx skills add full-aigc-skills/maya-skills` |
| 🎵 **MiniMax** | [minimax-skills](https://github.com/full-aigc-skills/minimax-skills) | — | 3 | `npx skills add full-aigc-skills/minimax-skills` |
| 🎬 **可灵 (Kling)** | [kling-skills](https://github.com/full-aigc-skills/kling-skills) | — | 2 | `npx skills add full-aigc-skills/kling-skills` |
| 📽️ **ReelBench** | [reelbench-skills](https://github.com/full-aigc-skills/reelbench-skills) | — | 2 | `npx skills add full-aigc-skills/reelbench-skills` |
| 🐦 **小云雀 (Pippit)** | [pippit-skills](https://github.com/full-aigc-skills/pippit-skills) | — | 1 | `npx skills add full-aigc-skills/pippit-skills` |
| 📷 **证件照 (ID Photo)** | [id-photo-skills](https://github.com/full-aigc-skills/id-photo-skills) | — | 1 | `npx skills add full-aigc-skills/id-photo-skills` |
| 📄 **PrintCraft（预发布）** | [printcraft-skills](https://github.com/full-aigc-skills/printcraft-skills) | — | 6 | `npx skills add full-aigc-skills/printcraft-skills` |
| **总计** | | | **122** | |

---

## 社区资源

除了我们自己的技能包，我们还追踪 AIGC 生态中最优质的社区资源。

### 🌟 Awesome 资源列表

| 资源 | Stars | 焦点 |
|------|:-----:|------|
| [awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) | 27k+ | 生成式 AI 研究、教程、Notebook |
| [awesome-generative-ai](https://github.com/steven2358/awesome-generative-ai) | 12k+ | 现代生成式 AI 项目和服务 |
| [awesome-generative-ai](https://github.com/filipecalegario/awesome-generative-ai) | 3k+ | 工具、模型、参考资源 |
| [Awesome-AIGC-Tutorials](https://github.com/luban-agi/Awesome-AIGC-Tutorials) | 4.5k+ | LLM 和 AI 绘画教程 |
| [ai-collection](https://github.com/ai-collection/ai-collection) | 8.9k+ | 生成式 AI 应用集合 |
| [awesome-generative-ai-apps](https://github.com/Anil-matcha/awesome-generative-ai-apps) | 379 | 50+ 开源生成式 AI 应用（图像、视频、试穿） |
| [awesome-skills](https://github.com/vivy-yi/awesome-skills) | 1 | 230+ AI Agent Skills 精选列表 |
| [Awesome-AIGC](https://github.com/wshzd/Awesome-AIGC) | 867 | AIGC 资料汇总（中文） |

### 🖼️ 图像生成

| 资源 | Stars | 焦点 |
|------|:-----:|------|
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 80k+ | 节点式 Stable Diffusion GUI |
| [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 150k+ | SD Web UI |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | 43k+ | 最简操作的图像生成 |
| [Midjourney](https://www.midjourney.com) | — | Discord/Web AI 图像生成 |
| [FLUX](https://github.com/black-forest-labs/flux) | 20k+ | FLUX 图像生成模型 |
| [IC-Light](https://github.com/lllyasviel/IC-Light) | 6k+ | 图像重光照 |

### 🎬 视频生成

| 资源 | Stars | 焦点 |
|------|:-----:|------|
| [CogVideo](https://github.com/THUDM/CogVideo) | 7k+ | 文生视频（智谱） |
| [AnimateDiff](https://github.com/guoyww/AnimateDiff) | 10k+ | 动画化你的个性化文生图模型 |
| [SVD](https://github.com/Stability-AI/generative-models) | 25k+ | Stable Video Diffusion |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | 24k+ | 开源视频生成 |
| [Kling](https://kling.kuaishou.com) | — | 可灵 AI 视频生成 |
| [Jimeng](https://jimeng.jianying.com) | — | 即梦 AI 内容生成 |

### 🎵 音频与音乐

| 资源 | Stars | 焦点 |
|------|:-----:|------|
| [Bark](https://github.com/suno-ai/bark) | 36k+ | Suno 文生音频 |
| [XTTS](https://github.com/coqui-ai/TTS) | 36k+ | 语音合成 + 声音克隆 |
| [MusicGen](https://github.com/facebookresearch/audiocraft) | 23k+ | Meta 音乐生成 |
| [RVC](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion) | 25k+ | 声音转换 |
| [Whisper](https://github.com/openai/whisper) | 75k+ | 语音识别 |
| [So-VITS-SVC](https://github.com/svc-develop-team/so-vits-svc) | 25k+ | 歌声转换 |

### 🧩 多模态与平台

| 资源 | Stars | 焦点 |
|------|:-----:|------|
| [MiniMax](https://www.minimaxi.com) | — | 多模态 AI 平台 |
| [Coze](https://www.coze.cn) | — | 智能体构建平台（扣子） |
| [Pippit](https://pippit.com) | — | AI 内容创作平台（小云雀） |
| [Suno](https://suno.com) | — | AI 音乐生成 |
| [Udio](https://www.udio.com) | — | AI 音乐生成 |
| [Runway](https://runwayml.com) | — | AI 视频和图像生成 |
| [Luma AI](https://lumalabs.ai) | — | AI 视频和 3D 生成 |
| [HuggingFace](https://huggingface.co) | — | AI 模型中心 |

### 📚 Agent Skills 生态

| 资源 | 焦点 |
|------|------|
| [Agent Skills Specification](https://agentskills.io) | AI Agent Skills 开放规范 |
| [Skills CLI](https://github.com/vercel-labs/skills) | 通用 Agent Skills 安装 CLI |
| [full-stack-skills](https://github.com/partme-ai/full-stack-skills) | 690+ 全栈开发技能（51 包） |
| [full-statck-skills](https://github.com/full-statck-skills) | 42+ 技能包组织 |
| [baoyu-skills](https://github.com/JimLiu/baoyu-skills) | Baoyu 精选 AI Agent Skills |
| [Giky API · B2B 讲解镜头规划](https://github.com/shisan12323/giky-api-visual-planner/tree/7e894edac96bd933d539e4aea6cf74e843b023b6/skills/giky-b2b-explainer-motion) | 从业务流程文字简报规划短镜头，核对视频参数并先做费用估算。公开目录免 Giky API Key，生成另需账号和预付余额。 |

> 💡 **贡献**：发现了优秀的 AIGC 技能或资源？请看[贡献指南](#贡献指南)。

---

## 架构

### 技能工作原理

每个技能遵循 [Agent Skills 规范](https://agentskills.io)：

```
<package>/
├── skills/
│   ├── <skill-name>/
│   │   ├── SKILL.md          # 必需 — AI 智能体按需加载
│   │   ├── examples/         # 可选 — 使用示例
│   │   ├── references/       # 可选 — 详细参考文档
│   │   └── scripts/          # 可选 — 可执行脚本
│   └── ...
├── .claude-plugin/           # 插件元数据
└── README.md
```

### 按需加载

技能使用**渐进式披露**：
1. **启动时**：仅加载技能名称和描述（最小上下文）
2. **按需**：当智能体识别到相关任务时加载完整的 `SKILL.md`
3. **深入**：仅在明确需要时读取参考文件

---

## 贡献指南

欢迎贡献！有两种方式：

### 添加新技能包

1. 在 [full-aigc-skills](https://github.com/full-aigc-skills) 组织下创建新仓库
2. 按照 [Agent Skills 规范](https://agentskills.io) 构建
3. 提交 PR 更新本 README 中的包链接

### 添加社区资源

1. Fork 本仓库
2. 在[社区资源](#社区资源)部分添加你的资源
3. 提交 PR

创建技能时请遵循 [Agent Skills 规范](https://agentskills.io/)。

---

## 许可证

Apache 2.0 — 详见 [LICENSE](LICENSE)。

---

<div align="center">

**如果这个项目对你有帮助，请给我们一个 ⭐️**

Made with ❤️ by PartMe.AI Team

</div>

> PrintCraft 当前为 v0.1.0-dev.6 受控测试预发布，固定 macOS arm64 原生运行时；新增 macOS arm64 显式 Tesseract 简繁中文 OCR，原生仍仅英语，PDF 字序与长句搜索有限制；五平台直接原生验收已有独立证据，手机真机仍未验收。详见其发行说明。
