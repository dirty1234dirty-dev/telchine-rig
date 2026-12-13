<p align="center">
  <img src="assets/banner.jpg" alt="Telchine Rig — Mousai Atelier 09" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-telchine--rig-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-60A5FA?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/telchine-rig?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Telchine Rig · DCC 制作督导

> Mousai Atelier（缪思工坊）系列第 09 个项目 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 制作。


在 Blender、Maya、ZBrush 里，把「做一个模型」变成有规格、有检查、可交接的制作流程。Mousai Atelier（缪思工坊）系列项目之一，单独安装即可使用。

## OlithmRouter · 统一 LLM API 中转站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 统一 LLM API 中转站：一个 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 制作与维护；Agent 要稳定跑起来，还需要一个可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 是 OLITHM 自营的 **统一 LLM API 中转站**：**一个 API Key、一个 Base URL**，同一个域名原生支持 **OpenAI、Anthropic、Gemini** 三种协议，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；稳定分组可用率 99%+，上游真出错才自动切换，模型绝不降级，按量计费、逐条可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="官网" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="模型广场" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="API 文档" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客户端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 这是什么

3D 制作最贵的错误通常不是技术不会，而是顺序错了：比例没定就雕细节、拓扑没规划就烘焙、绑定没测试就交动画、导出没确认轴向就进引擎。

Telchine Rig 是一套跨 Blender、Maya、ZBrush 的制作督导：

- **任务路由**：依阶段选 DCC 与方法，列出必要输入、交付输出与专家检查。
- **交付规格**：先确认引擎、尺度、面数、贴图、骨架、期限，再开始做。
- **阶段检查表**：轮廓、拓扑、UV、烘焙、变形、动画、渲染、导出、打印，逐项有证据。
- **交接与 QA**：命名、版本、格式、turntable／playblast、脚本探测与重复失败停止规则。

适合：独立 3D 制作者、小型游戏团队、需要跨软件交接的美术与技术美术。

不适合：只要概念图或世界观设置、没有要进 DCC；也不代替实际软件操作、云端算图或授权采购。

## 安装

把本文件夹拷贝到 Agent 的 skills 目录，并改名为 `telchine-rig`：

```bash
# 取得项目
git clone https://github.com/dirty1234dirty-dev/telchine-rig.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R telchine-rig ~/.claude/skills/telchine-rig

# Codex
mkdir -p ~/.codex/skills
cp -R telchine-rig ~/.codex/skills/telchine-rig

# OpenCode（装在项目内）
mkdir -p .opencode/skills
cp -R telchine-rig .opencode/skills/telchine-rig
```

其他支持 Agent Skills 的客户端（Qoder、Cursor、Gemini CLI 等），放入其 skills 目录即可，路径以官方文档为准。安装后开新会话，直接描述 DCC、阶段与交付目标。

## 快速开始

```text
在 Blender 做硬表面机甲，先定比例与倒角策略，再拓扑与烘焙法线 UV。
```

```text
Maya 角色绑定与蒙皮，输出游戏用骨骼；先给我骨架规格与变形测试清单。
```

```text
帮我检查这个 ZBrush 模型的拓扑和 UV，列出阻断性问题与修正顺序。
```

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Telchine Rig 15 秒自动播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 会自动循环播放；[点击打开有声 MP4](assets/demo.mp4)（1280×720，附原创环境音）。

画面为以生成式工具制作的原创示意，用来说明工作流与交付型态；视频由主视觉的慢速运镜、功能字幕与进度条构成，不是实际软件接口，也不含第三方商标图像或素材。

## 自动触发怎么运作

- description 覆盖三个 DCC 与主要阶段，例如「Blender」「Maya」「ZBrush」「拓扑」「UV」「烘焙」「绑定」「灯光」「3d打印」「硬表面」。
- 提到建模、雕刻、retopology、材质、渲染、几何节点、导出时，会命中本技能。
- 只谈角色故事、概念设计或游戏企划，没有 DCC 制作需求时，不应命中。
- 若团队使用其他 DCC（例如 Houdini、Modo），可在 description 补上名称；工作流的阶段与检查表仍适用。

## 工作流

| 阶段 | 产出 | 完成条件 |
|---|---|---|
| 认清 DCC 与阶段 | 一句话任务定义 | 工具、阶段、产出明确 |
| 确认交付规格 | 规格表 | 尺度、面数、贴图、期限有值 |
| 选路线 | 方法与理由 | 输入、输出、风险齐全 |
| 先探测 | 小样结果 | 脚本与工具在单一对象上验证 |
| 制作 | 阶段成果 | 大形与比例成立 |
| 阶段验收 | 检查纪录 | 每项有结果与证据 |
| 渲染／导出 QA | 图与导出报告 | 目标端可开、比例正确 |
| 交接 | manifest | 接手者可重现 |

## 目录结构

```text
telchine-rig/
├── SKILL.md                        # 自动触发入口与内核工作流
├── README.md                     # 使用说明
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主视觉
│   ├── demo.mp4                    # 15 秒、720p 演示视频（有声）
│   └── demo.webp                    # 15 秒自动播放 WebP（20 fps）
├── references/
│   ├── dcc-router.md               # 阶段矩阵、工具选择、输入输出
│   ├── production-checklists.md    # 拓扑、UV、烘焙、变形、渲染、打印检查
│   └── handoff-and-qa.md           # 命名、格式、review、脚本探测
└── examples/
    ├── prompts.md                  # 六条会路由到本技能的提示词
    └── asset-handoff.md            # 可拷贝的资产交接单
```

## 独立性

本项目可单独安装、单独发布、单独版号，不依赖系列其他项目，也不引用项目外路径。没有 DCC 或脚本运行环境时，仍可产出制作路线、检查表、脚本草案与交接文档，并明确标示哪些步骤尚未实际运行。范例中的项目、角色与数值皆为虚构。

## 客制化

可以改：

- description 的 DCC 名称与阶段触发词。
- 面数、texel density、壁厚等项目门槛。
- 命名规则、版本后缀、manifest 字段。
- 检查表的优先级与阻断条件。

不要破坏：

- 没确认交付规格就开始制作。
- 破坏性操作前不存版本。
- 未经目标端打开就宣称导出成功。
- 把未运行的检查写成通过。

## 系列导览

十个项目彼此独立；你现在看的是第 09 个。只安装这一个也能完整运作。

| # | 项目 | 一句话 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求变成有镜头语言的动画与视频提示词 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 从游戏企划到 2D 可玩原型，管手感、关卡与数值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 学术检索、精读、写作、润色、审稿回复的完整流水线 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 论文配图从分析、定风格、出图到可编辑 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 选题、调研、写稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海报、信息图、演示文稿、Logo、公众号排版的视觉决策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色设置、风格蒸馏、漫画分页与批量出图质检 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 变更计划、合并冲突、架构图、HTML 原型与 PR 梳理 |
| 09 | **Telchine Rig**（本项目） | Blender / Maya / ZBrush 的制作路线、检查表与交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、验证、评测、维护你自己的 Agent Skill |

## 由 OLITHM 制作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img src="https://img.shields.io/badge/OLITHM-olithm.com-60A5FA?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方网站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多项目-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多项目"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 的开源 Agent Skills 系列。若你需要 LLM API 中转、下载工具、自动化或客制技能，欢迎从官网开始。

<!-- community:start -->
## 贡献者与社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/telchine-rig&max=100&columns=14" alt="Telchine Rig · 3D 制作工坊 贡献者" />
  </a>
</p>

[完整贡献名单](https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors) · [系列贡献墙](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

这个技能由社群一起打磨：回报触发错误、补充范例、修正文档，都会让它更可靠。

- [参与贡献](CONTRIBUTING.md)：问题回报、文档修正、范例补充、PR
- [行为准则](CODE_OF_CONDUCT.md)：让讨论保持专业与友善
- [安全性政策](SECURITY.md)：漏洞请私下回报，不要开公开 Issue
- [支持与赞助](SUPPORT.md)：取得协助、企业合作、赞助这个项目
- [Discussions](https://github.com/dirty1234dirty-dev/telchine-rig/discussions)：提问、分享用法、投票选下一批功能

如果这个项目帮你省下时间，欢迎按 Star、分享给需要的人，或通过 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值额度可同时用于 OlithmRouter 中转，也视为赞助） 支持后续维护。
<!-- community:end -->

## 授权

本项目以 GNU AGPL-3.0 授权发布。可商用、可修改、可再发布；所有文本、示例与程序均为原创，项目内不含其他项目的代码，也不标注来源。若将修改版作为网络服务提供，必须依 AGPL 提供对应源码。

## English summary

Telchine Rig is a standalone Agent Skill for 3D production supervision across Blender, Maya, and ZBrush. It routes each stage, from blockout and sculpting to retopology, UV baking, rigging, animation, lighting, export, and 3D printing, to the right tool and method with required inputs, outputs, and expert checks. It enforces delivery specs, stage checklists, versioning before destructive operations, probe-before-script automation, and evidence-based handoff. It runs without other projects in the series and degrades to plans, checklists, and script drafts when DCC access is unavailable.

---

<details>
<summary>🔎 关键词 / Keywords：3D 制作督导 Agent Skill · Blender · Maya · ZBrush（点开展开）</summary>

**繁中**：3D 制作督导、DCC Agent Skill、Blender 建模、Maya 绑定、ZBrush 雕刻、拓扑、UV、烘焙、材质、骨骼蒙皮、灯光渲染、几何节点、3D 打印、硬表面

**English**: blender agent skill · maya rigging skill · zbrush sculpting · retopology · uv baking · texturing · lighting and rendering · geometry nodes · 3d print prep · hard surface · dcc production

</details>
