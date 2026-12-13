<p align="center">
  <img src="assets/banner.jpg" alt="Telchine Rig — Mousai Atelier 09" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-telchine--rig-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-60A5FA?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
</p>

<p align="center"><a href="README.md">English</a> · <b>繁體中文</b> · <a href="README.zh-CN.md">简体中文</a></p>

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/telchine-rig?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Telchine Rig · DCC 製作督導

> Mousai Atelier（繆思工坊）系列第 09 個專案 · 由 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 製作。


在 Blender、Maya、ZBrush 裡，把「做一個模型」變成有規格、有檢查、可交接的製作流程。Mousai Atelier（繆思工坊）系列專案之一，單獨安裝即可使用。

## OlithmRouter · 統一 LLM API 中轉站

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — 統一 LLM API 中轉站：一個 Key 接入 GPT、Claude、Gemini" width="100%">
    </picture>
  </a>
</div>

本系列技能由 OLITHM 製作與維護；Agent 要穩定跑起來，還需要一個可靠的模型入口。[**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 是 OLITHM 自營的 **統一 LLM API 中轉站**：**一個 API Key、一個 Base URL**，同一個域名原生支援 **OpenAI、Anthropic、Gemini** 三種協議，接入 GPT、Claude、Gemini、Grok、DeepSeek、GLM、Kimi 等模型。Codex、Claude Code、Gemini CLI、OpenCode 只改一行 Base URL 即可使用；穩定分組可用率 99%+，上游真出錯才自動切換，模型絕不降級，按量計費、逐條可查。

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="官網" src="https://img.shields.io/badge/%E5%AE%98%E7%B6%B2-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="模型廣場" src="https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B%E5%BB%A3%E5%A0%B4-%E5%8D%B3%E6%99%82%E5%83%B9%E6%A0%BC-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="API 文檔" src="https://img.shields.io/badge/API%20%E6%96%87%E6%AA%94-%E5%BF%AB%E9%80%9F%E9%96%8B%E5%A7%8B-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="Windows 客戶端" src="https://img.shields.io/badge/Windows%20%E5%AE%A2%E6%88%B6%E7%AB%AF-%E4%B8%80%E9%8D%B5%E9%85%8D%E7%BD%AE-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## 這是什麼

3D 製作最貴的錯誤通常不是技術不會，而是順序錯了：比例沒定就雕細節、拓撲沒規劃就烘焙、綁定沒測試就交動畫、匯出沒確認軸向就進引擎。

Telchine Rig 是一套跨 Blender、Maya、ZBrush 的製作督導：

- **任務路由**：依階段選 DCC 與方法，列出必要輸入、交付輸出與專家檢查。
- **交付規格**：先確認引擎、尺度、面數、貼圖、骨架、期限，再開始做。
- **階段檢查表**：輪廓、拓撲、UV、烘焙、變形、動畫、渲染、匯出、列印，逐項有證據。
- **交接與 QA**：命名、版本、格式、turntable／playblast、腳本探測與重複失敗停止規則。

適合：獨立 3D 製作者、小型遊戲團隊、需要跨軟體交接的美術與技術美術。

不適合：只要概念圖或世界觀設定、沒有要進 DCC；也不代替實際軟體操作、雲端算圖或授權採購。

## 安裝

把本資料夾複製到 Agent 的 skills 目錄，並改名為 `telchine-rig`：

```bash
# 取得專案
git clone https://github.com/dirty1234dirty-dev/telchine-rig.git

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R telchine-rig ~/.claude/skills/telchine-rig

# Codex
mkdir -p ~/.codex/skills
cp -R telchine-rig ~/.codex/skills/telchine-rig

# OpenCode（裝在專案內）
mkdir -p .opencode/skills
cp -R telchine-rig .opencode/skills/telchine-rig
```

其他支援 Agent Skills 的客戶端（Qoder、Cursor、Gemini CLI 等），放入其 skills 目錄即可，路徑以官方文件為準。安裝後開新會話，直接描述 DCC、階段與交付目標。

## 快速開始

```text
在 Blender 做硬表面機甲，先定比例與倒角策略，再拓撲與烘焙法線 UV。
```

```text
Maya 角色綁定與蒙皮，輸出遊戲用骨骼；先給我骨架規格與變形測試清單。
```

```text
幫我檢查這個 ZBrush 模型的拓撲和 UV，列出阻斷性問題與修正順序。
```

## 演示

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Telchine Rig 15 秒自動播放演示" width="100%"></a>
</p>

960×540、20 fps 的 WebP 會自動循環播放；[點擊開啟有聲 MP4](assets/demo.mp4)（1280×720，附原創環境音）。

畫面為以生成式工具製作的原創示意，用來說明工作流與交付型態；影片由主視覺的慢速運鏡、功能字幕與進度條構成，不是實際軟體介面，也不含第三方商標圖像或素材。

## 自動觸發怎麼運作

- description 覆蓋三個 DCC 與主要階段，例如「Blender」「Maya」「ZBrush」「拓撲」「UV」「烘焙」「綁定」「燈光」「3d列印」「硬表面」。
- 提到建模、雕刻、retopology、材質、渲染、幾何節點、匯出時，會命中本技能。
- 只談角色故事、概念設計或遊戲企劃，沒有 DCC 製作需求時，不應命中。
- 若團隊使用其他 DCC（例如 Houdini、Modo），可在 description 補上名稱；工作流的階段與檢查表仍適用。

## 工作流

| 階段 | 產出 | 完成條件 |
|---|---|---|
| 認清 DCC 與階段 | 一句話任務定義 | 工具、階段、產出明確 |
| 確認交付規格 | 規格表 | 尺度、面數、貼圖、期限有值 |
| 選路線 | 方法與理由 | 輸入、輸出、風險齊全 |
| 先探測 | 小樣結果 | 腳本與工具在單一物件上驗證 |
| 製作 | 階段成果 | 大形與比例成立 |
| 階段驗收 | 檢查紀錄 | 每項有結果與證據 |
| 渲染／匯出 QA | 圖與匯出報告 | 目標端可開、比例正確 |
| 交接 | manifest | 接手者可重現 |

## 目錄結構

```text
telchine-rig/
├── SKILL.md                        # 自動觸發入口與核心工作流
├── README.md                     # 使用說明
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg              # 1600×500 系列 banner
│   ├── demo.png                    # 1792×1024 主視覺
│   ├── demo.mp4                    # 15 秒、720p 演示影片（有聲）
│   └── demo.webp                    # 15 秒自動播放 WebP（20 fps）
├── references/
│   ├── dcc-router.md               # 階段矩陣、工具選擇、輸入輸出
│   ├── production-checklists.md    # 拓撲、UV、烘焙、變形、渲染、列印檢查
│   └── handoff-and-qa.md           # 命名、格式、review、腳本探測
└── examples/
    ├── prompts.md                  # 六條會路由到本技能的提示詞
    └── asset-handoff.md            # 可複製的資產交接單
```

## 獨立性

本專案可單獨安裝、單獨發布、單獨版號，不依賴系列其他專案，也不引用專案外路徑。沒有 DCC 或腳本執行環境時，仍可產出製作路線、檢查表、腳本草案與交接文件，並明確標示哪些步驟尚未實際執行。範例中的專案、角色與數值皆為虛構。

## 客製化

可以改：

- description 的 DCC 名稱與階段觸發詞。
- 面數、texel density、壁厚等專案門檻。
- 命名規則、版本後綴、manifest 欄位。
- 檢查表的優先級與阻斷條件。

不要破壞：

- 沒確認交付規格就開始製作。
- 破壞性操作前不存版本。
- 未經目標端開啟就宣稱匯出成功。
- 把未執行的檢查寫成通過。

## 系列導覽

十個專案彼此獨立；你現在看的是第 09 個。只安裝這一個也能完整運作。

| # | 專案 | 一句話 |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | 把故事、口播、需求變成有鏡頭語言的動畫與影片提示詞 |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 從遊戲企劃到 2D 可玩原型，管手感、關卡與數值 |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | 學術檢索、精讀、寫作、潤色、審稿回覆的完整流水線 |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | 論文配圖從分析、定風格、出圖到可編輯 PPT |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | 選題、調研、寫稿、去 AI 味、一稿多平台 |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | 海報、信息圖、簡報、Logo、公眾號排版的視覺決策 |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | 角色設定、風格蒸餾、漫畫分頁與批量出圖質檢 |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | 變更計畫、合併衝突、架構圖、HTML 原型與 PR 梳理 |
| 09 | **Telchine Rig**（本專案） | Blender / Maya / ZBrush 的製作路線、檢查表與交接 |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | 打造、驗證、評測、維護你自己的 Agent Skill |

## 由 OLITHM 製作

<p align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img src="https://img.shields.io/badge/OLITHM-olithm.com-60A5FA?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OLITHM 官方網站"></a>
  <a href="https://github.com/dirty1234dirty-dev?tab=repositories"><img src="https://img.shields.io/badge/GitHub-更多專案-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="更多專案"></a>
</p>

Mousai Atelier 是 [OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) 的開源 Agent Skills 系列。若你需要 LLM API 中轉、下載工具、自動化或客製技能，歡迎從官網開始。

<!-- community:start -->
## 貢獻者與社群

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/telchine-rig&max=100&columns=14" alt="Telchine Rig · 3D 製作工坊 貢獻者" />
  </a>
</p>

[完整貢獻名單](https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors) · [系列貢獻牆](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

這個技能由社群一起打磨：回報觸發錯誤、補充範例、修正文件，都會讓它更可靠。

- [參與貢獻](CONTRIBUTING.md)：問題回報、文件修正、範例補充、PR
- [行為準則](CODE_OF_CONDUCT.md)：讓討論保持專業與友善
- [安全性政策](SECURITY.md)：漏洞請私下回報，不要開公開 Issue
- [支援與贊助](SUPPORT.md)：取得協助、企業合作、贊助這個專案
- [Discussions](https://github.com/dirty1234dirty-dev/telchine-rig/discussions)：提問、分享用法、投票選下一批功能

如果這個專案幫你省下時間，歡迎按 Star、分享給需要的人，或透過 [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) 或 [olithm.com/me](https://www.olithm.com/me)（充值額度可同時用於 OlithmRouter 中轉，也視為贊助） 支持後續維護。
<!-- community:end -->

## 授權

本專案以 GNU AGPL-3.0 授權發布。可商用、可修改、可再發布；所有文字、示例與程式均為原創，專案內不含其他專案的程式碼，也不標註來源。若將修改版作為網路服務提供，必須依 AGPL 提供對應原始碼。

## English summary

Telchine Rig is a standalone Agent Skill for 3D production supervision across Blender, Maya, and ZBrush. It routes each stage, from blockout and sculpting to retopology, UV baking, rigging, animation, lighting, export, and 3D printing, to the right tool and method with required inputs, outputs, and expert checks. It enforces delivery specs, stage checklists, versioning before destructive operations, probe-before-script automation, and evidence-based handoff. It runs without other projects in the series and degrades to plans, checklists, and script drafts when DCC access is unavailable.

---

<details>
<summary>🔎 關鍵詞 / Keywords：3D 製作督導 Agent Skill · Blender · Maya · ZBrush（點開展開）</summary>

**繁中**：3D 製作督導、DCC Agent Skill、Blender 建模、Maya 綁定、ZBrush 雕刻、拓撲、UV、烘焙、材質、骨骼蒙皮、燈光渲染、幾何節點、3D 列印、硬表面

**English**: blender agent skill · maya rigging skill · zbrush sculpting · retopology · uv baking · texturing · lighting and rendering · geometry nodes · 3d print prep · hard surface · dcc production

</details>
