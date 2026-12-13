<div align="center">
  <img src="assets/banner.jpg" alt="Telchine Rig — Mousai Atelier 09" width="100%">
</div>

<h1 align="center">Telchine Rig · DCC Production Supervisor</h1>

<p align="center"><b>Get the order right before the topology gets expensive.</b></p>

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-telchine--rig-0D1117?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="OLITHM" src="https://img.shields.io/badge/OLITHM-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-Mousai%20Atelier-8B5CF6?style=flat-square">
  <img alt="AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-3DA639?style=flat-square">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">Part of <b>Mousai Atelier</b> — ten standalone Agent Skills. Built by <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig">OLITHM</a>.</p>

---

## OlithmRouter · Unified LLM API Gateway

<div align="center">
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/router-banner-dark.png">
      <img src="assets/router-banner-light.png" alt="OlithmRouter — unified LLM API gateway: one key for GPT, Claude, and Gemini" width="100%">
    </picture>
  </a>
</div>

Every skill in this series is built and maintained by OLITHM, and agents need a dependable model endpoint to run on. [**OlithmRouter**](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) is our own **unified LLM API gateway**: **one API key, one Base URL**. A single domain speaks the **OpenAI, Anthropic, and Gemini** protocols natively and serves GPT, Claude, Gemini, Grok, DeepSeek, GLM, Kimi, and more. Codex, Claude Code, Gemini CLI, and OpenCode connect by changing one line of Base URL. Stable groups hold a 99%+ availability rate, failover happens only when an upstream really errors, models are never silently downgraded, and usage is metered and itemised.

<p>
  <a href="https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="Website" src="https://img.shields.io/badge/website-olithm.com-4F9DFF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://olithm.com/models?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="Model catalog" src="https://img.shields.io/badge/models-live%20pricing-2EA043?style=flat-square"></a>
  <a href="https://olithm.com/docs?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig"><img alt="API docs" src="https://img.shields.io/badge/API%20docs-quick%20start-0A84FF?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/OLAPIConnect"><img alt="One-click Windows client" src="https://img.shields.io/badge/Windows%20client-one--click%20setup-0078D4?style=flat-square&logo=windows&logoColor=white"></a>
</p>

---

## What it is

Telchine Rig is a standalone Agent Skill for 3D production supervision across Blender, Maya, and ZBrush. It routes each stage to the right tool and method, with required inputs, outputs, stage checks, and handoff records.

- Task routing across modeling, sculpting, retopology, UV, baking, materials, rigging, skinning, animation, lighting, rendering, export, and 3D printing.
- Delivery specs first: engine, scale, polygon budget, texture set, skeleton, and deadline.
- Stage checklists for silhouette, topology, UV, baking, deformation, animation, render, export, and print, each with evidence.
- Handoff and QA: naming, versions, formats, turntable or playblast, script probes, and a stop rule for repeated failures.
- A probe-before-script rule so automation is tested on one object before it touches the scene.

## Who it is for

**Good fit:** Independent 3D artists, small game teams, and artists or technical artists who need to hand assets between Blender, Maya, and ZBrush.

**Not a fit:** Concept art or world-building with no DCC handoff, actual software operation, cloud rendering, or license purchasing.

## What you get

- A one-sentence task definition naming the DCC, stage, and output.
- A spec table with scale, poly count, textures, and deadline.
- A route with inputs, outputs, and risks.
- A stage-by-stage check record with evidence.
- An asset manifest that lets the next artist reproduce the result.

## Install in 30 seconds

Each project is one self-contained folder. Copy it into your agent's skills directory and keep the folder name as the skill name.

```bash
git clone https://github.com/dirty1234dirty-dev/telchine-rig.git

<!-- community-badges:start -->
<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/dirty1234dirty-dev/telchine-rig?style=flat-square"></a>
  <a href="CONTRIBUTING.md"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-8B5CF6?style=flat-square"></a>
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/discussions"><img alt="Discussions" src="https://img.shields.io/badge/discussions-open-4F9DFF?style=flat-square&logo=github"></a>
  <a href="https://www.olithm.com/me"><img alt="Sponsor OLITHM" src="https://img.shields.io/badge/sponsor-OLITHM-8B5CF6?style=flat-square"></a>
</p>
<!-- community-badges:end -->

# Claude Code
mkdir -p "$HOME/.claude/skills"
cp -R telchine-rig ~/.claude/skills/telchine-rig

# Codex
mkdir -p ~/.codex/skills
cp -R telchine-rig ~/.codex/skills/telchine-rig

# OpenCode (project-local)
mkdir -p .opencode/skills
cp -R telchine-rig .opencode/skills/telchine-rig
```

For other clients that support Agent Skills, copy the same folder into that client's skills directory; use the client's official documentation for the exact path. Open a new session after installing.

## Quick start

Ask naturally. These prompts are intended to route here:

- Model a hard-surface mech in Blender. Set proportions and bevel strategy first, then retopology and normal-map baking.
- Rig and skin this Maya character for a game skeleton. Give me the skeleton spec and deformation test list first.
- Check this ZBrush model's topology and UVs, and list blocking issues in fix order.

The skill refuses to start production before the delivery spec is known. It also distinguishes a tool check from a full-scene operation, and an export from an export that actually opens on the target.

## Demo

<p align="center">
  <a href="assets/demo.mp4"><img src="assets/demo.webp" alt="Telchine Rig · DCC Production Supervisor 15-second autoplay demo" width="100%"></a>
</p>

<sub>The 960×540, 20 fps WebP loops automatically. Click it to open the MP4 with audio (1280×720).</sub>

## How auto-trigger works

The agent reads only `name` and `description` from `SKILL.md` to decide whether to load this skill. The description packs four things into one line: the capability, English intent phrases, bilingual trigger words, and boundaries. That is why you can describe the task instead of calling a command.

The skill is selected when your request matches that intent. If it does not trigger, name it once explicitly, for example: “Use the Telchine Rig skill to ...”. Then confirm that the installed folder is named `telchine-rig`.

## Workflow

| Stage | Output | Done when |
|---|---|---|
| 1. Identify DCC and stage | One-sentence task definition | Tool, stage, and output are explicit |
| 2. Confirm delivery specs | Spec table | Scale, poly count, textures, deadline all have values |
| 3. Choose a route | Method and reason | Inputs, outputs, and risks are covered |
| 4. Probe first | Small-sample result | Script and tool verified on one object |
| 5. Produce | Stage output | Blockout and proportions hold |
| 6. Stage acceptance | Check record | Every item has a result and evidence |
| 7. Render / export QA | Images and export report | Target opens it; scale is correct |
| 8. Hand off | Manifest | The next person can reproduce it |

## Quality gates

- No production before the delivery spec is confirmed.
- A version is saved before any destructive operation.
- An export is not called successful until it opens on the target.
- A check that was not run is not written as passed.

## Common failure modes

- Sculpting detail before proportions are settled.
- Baking before topology and UVs are planned.
- Rigging without deformation tests, then handing it to animation.
- Exporting without checking axis, scale, or target-engine import.

## Repository layout

```text
telchine-rig/
├── SKILL.md                        # Auto-trigger entry and core workflow
├── README.md                     # This page (English)
├── README.zh-TW.md               # Traditional Chinese guide
├── README.zh-CN.md               # Simplified Chinese guide
├── LICENSE                         # AGPL-3.0
├── assets/
│   ├── banner.jpg                  # 1600×500 series banner
│   ├── demo.png                    # 1792×1024 key visual
│   ├── demo.mp4                    # 15-second, 720p demo (with audio)
│   └── demo.webp                    # 15-second autoplay WebP (20 fps)
├── references/
│   ├── dcc-router.md               # Stage matrix, tool choice, inputs and outputs
│   ├── production-checklists.md    # Topology, UV, baking, deformation, render, print
│   └── handoff-and-qa.md           # Naming, formats, review, script probes
└── examples/
    ├── prompts.md                  # Six prompts that route here
    └── asset-handoff.md            # Copyable asset handoff sheet
```

## Independence

This repository is one self-contained folder. It does not require another Mousai Atelier project or a paid service. When DCC access is unavailable it degrades to plans, checklists, and script drafts.

## Customization

You can change:

- Edit DCC names and stage trigger words in `description`.
- Set project thresholds for poly count, texel density, and wall thickness.
- Change naming rules, version suffixes, and manifest fields.
- Adjust checklist priority and blocking conditions.

Keep these invariants:

- Keep the rule that production waits for delivery specs.
- Keep versioning before destructive operations.
- Keep the rule that export success requires opening on the target.
- Keep the rule that unrun checks are not reported as passed.

## Mousai Atelier

Mousai Atelier is a set of ten independent, auto-triggering Agent Skills. Each folder installs and ships on its own; use only the ones you need.

| # | Skill | What it delivers |
|---|---|---|
| 01 | [Aeolus Reel](https://github.com/dirty1234dirty-dev/aeolus-reel) | Shot tables, style locks, video prompts, edit QA |
| 02 | [Ares Tileforge](https://github.com/dirty1234dirty-dev/ares-tileforge) | 2D playable slice, sprites, level pacing, balance |
| 03 | [Clio Codex](https://github.com/dirty1234dirty-dev/clio-codex) | Literature review, reading cards, drafts, review replies |
| 04 | [Theia Figure](https://github.com/dirty1234dirty-dev/theia-figure) | Figure contracts, journal-style figures, editable PPTX |
| 05 | [Calliope Press](https://github.com/dirty1234dirty-dev/calliope-press) | Topics, research, long-form drafts, de-AI editing |
| 06 | [Daedalus Deck](https://github.com/dirty1234dirty-dev/daedalus-deck) | Posters, infographics, decks, logos, article layout |
| 07 | [Pygmalion Brush](https://github.com/dirty1234dirty-dev/pygmalion-brush) | Character sheets, style distillation, batch QC |
| 08 | [Hephaestus Patch](https://github.com/dirty1234dirty-dev/hephaestus-patch) | Change plans, merge triage, diagrams, PR summaries |
| 09 | [**Telchine Rig** (this project)](https://github.com/dirty1234dirty-dev/telchine-rig) | Blender / Maya / ZBrush routes, checklists, handoff |
| 10 | [Metis Foundry](https://github.com/dirty1234dirty-dev/metis-foundry) | SKILL.md, triggers, routing tests, evaluation, maintenance |

<!-- community:start -->
## Contributors and community

<p align="center">
  <a href="https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=dirty1234dirty-dev/telchine-rig&max=100&columns=14" alt="Telchine Rig contributors" />
  </a>
</p>

[Full contributor list](https://github.com/dirty1234dirty-dev/telchine-rig/graphs/contributors) · [Series contributors wall](https://github.com/dirty1234dirty-dev/dirty1234dirty-dev/blob/main/CONTRIBUTORS.md)

This skill is polished by its community: trigger bug reports, extra examples, and documentation fixes all make it more reliable.

- [Contributing](CONTRIBUTING.md): bug reports, documentation fixes, examples, and pull requests
- [Code of Conduct](CODE_OF_CONDUCT.md): keep discussions professional and welcoming
- [Security policy](SECURITY.md): report vulnerabilities privately, never in a public issue
- [Support and sponsorship](SUPPORT.md): get help, discuss partnerships, sponsor the project
- [Discussions](https://github.com/dirty1234dirty-dev/telchine-rig/discussions): ask questions, share usage, vote on the roadmap

If this project saves you time, star it, share it with someone who needs it, or support maintenance through [Buy Me a Coffee](https://buymeacoffee.com/dirty1234dj) or [olithm.com/me](https://www.olithm.com/me) (credit top-ups are usable through the OlithmRouter relay and count as sponsorship).
<!-- community:end -->

## License

AGPL-3.0. See [LICENSE](LICENSE). You may use, modify, and redistribute this skill under the GNU Affero General Public License v3.0; if you make a modified version available over a network, you must offer its corresponding source.

## Made by OLITHM

[OLITHM](https://olithm.com/?utm_source=github&utm_medium=repo&utm_campaign=telchine-rig) builds agent skills, LLM tooling, and cross-platform software. Visit [olithm.com](https://olithm.com/) for products, services, and support.

If this skill saves you time, star the repository or share it with someone who needs it.

---

## Star history

<p align="center">
  <a href="https://star-history.com/#dirty1234dirty-dev/telchine-rig&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=dirty1234dirty-dev/telchine-rig&type=Date&theme=dark">
      <img src="https://api.star-history.com/svg?repos=dirty1234dirty-dev/telchine-rig&type=Date" alt="Star history of telchine-rig" width="600">
    </picture>
  </a>
</p>

<details>
<summary>🔎 關鍵詞 / Keywords：3D 製作督導 Agent Skill · Blender · Maya · ZBrush（點開展開）</summary>

**繁中**：3D 製作督導、DCC Agent Skill、Blender 建模、Maya 綁定、ZBrush 雕刻、拓撲、UV、烘焙、材質、骨骼蒙皮、燈光渲染、幾何節點、3D 列印、硬表面

**English**: blender agent skill · maya rigging skill · zbrush sculpting · retopology · uv baking · texturing · lighting and rendering · geometry nodes · 3d print prep · hard surface · dcc production

</details>
