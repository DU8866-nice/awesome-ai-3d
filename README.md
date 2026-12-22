<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/items.yaml 后重新生成。 -->

# AI 做 3D · Awesome AI for 3D

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-ai-3d?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-3d) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-ai-3d?style=flat-square)](https://github.com/DU8866-nice/awesome-ai-3d/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> 让 AI 帮你做 3D 的开源工具大全：给 agent 用的建模引擎，Blender、FreeCAD、Unity、Godot 的 MCP 和技能，文字生成 CAD 和 3D 打印，图生 3D 模型，绑骨和动作，评测基准。每个仓库收录前都做过钓鱼检查，星标每周自动更新。

让大模型直接做 3D，是 2026 年底 GitHub 上涨得最快的方向之一。截至 12 月 11 日，12 月 2 日才开源的纯 Rust 建模引擎 [Sculta](https://github.com/wrong-nebula/sculta) 已经有一万七千多星，[text-to-cad](https://github.com/earthtojake/text-to-cad) 有两万八千多星，社区版 [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) 有三万八千多星；Blender 官方也推出了自己的 MCP 服务，就是 Claude 里 Blender 连接器背后的那个。

这些工具大致走两条路：一条让 AI 写代码建模（CadQuery、OpenSCAD、Blender Python），尺寸精确，能改也能加工；另一条用图生 3D 模型直接出网格和贴图，适合游戏道具和角色。这份清单按“你要做什么”分类，每条写清楚它做什么，并标出云服务、新项目和很久没更新的仓库。

收录 69 个项目 · 星标数据更新于 2026-12-21

## 目录

- [按你的目标挑](#pick)
- [关于钓鱼仓库](#safety)
- [图例](#legend)
- [给 agent 用的建模引擎](#cat-agents)（8）
- [Blender × AI](#cat-blender)（11）
- [AI 做 CAD 和产品设计](#cat-cad)（15）
- [AI × 3D 打印](#cat-printing)（4）
- [图生 3D、文生 3D](#cat-generate)（14）
- [游戏引擎 × AI](#cat-engines)（8）
- [绑骨和动作](#cat-animation)（3）
- [基准、数据集和参考](#cat-research)（6）
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="pick"></a>
## 按你的目标挑

| 你想 | 推荐组合 |
|---|---|
| 让 AI 在 Blender 里建模 | [mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)、[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)、[blender-kiln](https://github.com/elithril/blender-kiln) |
| 设计能 3D 打印的零件 | [text-to-cad](https://github.com/earthtojake/text-to-cad)、[SOMA](https://github.com/Kai-Jungsthoefel/SOMA)、[Kiln](https://github.com/codeofaxel/Kiln) |
| 一张图变 3D 模型，在自己电脑上跑 | [modly](https://github.com/lightningpixel/modly)、[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)、[Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) |
| 用 AI 做游戏 | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)、[godot-ai](https://github.com/hi-godot/godot-ai)、[UniRig](https://github.com/VAST-AI-Research/UniRig)、[AssetFurnace](https://github.com/Bingeljell/image-to-3dlab) |
| 给自己的 agent 一个轻量建模引擎 | [sculta](https://github.com/wrong-nebula/sculta)、[SimpleCADAPI](https://github.com/PhySpace/SimpleCADAPI)、[crucible](https://github.com/codepawl/crucible) |
| 研究 AI 怎么建模 | [Text2CAD](https://github.com/SadilKhan/Text2CAD)、[BlenderGym-Open](https://github.com/richard-guyunqi/BlenderGym-Open)、[cad-recode](https://github.com/filaPro/cad-recode) |

<a id="safety"></a>
## 关于钓鱼仓库

Blender 插件和 MCP 是最近钓鱼仓库最爱用的伪装之一。11 月 17 日到 22 日新建的仓库里，星标最多的钓鱼仓库就是一个假的“Blender MCP server”（2,746 星）。12 月 7 日到 10 日又冒出 9 个同一模样的 Blender 插件仓库：账号名都是“单词+年份”，仓库里没有一行源码，README 都在推销一个要去 Releases 下载的插件；其中 5 个在 12 月 10 日同一天创建，到 11 日星标都在 955 到 977 之间。

本清单收录的每个仓库都用 [lurescan](https://github.com/DU8866-nice/lurescan) 扫过（只读文件名、README 和提交记录，不运行任何代码），并确认里面有真实的源码。只给安装包、没有源码的仓库一律不收。你自己下载 Blender 插件或 MCP 之前，可以先跑一遍 `python3 lurescan.py owner/repo`。

<a id="legend"></a>
## 图例

⭐ 星标数 · 🆕 近 60 天新建 · ☁️ 要用云服务，需要账号或 API · 💤 超过一年没有更新 · 📦 仓库已归档。每个分类按星标从高到低排列，星标每周一自动刷新。

<a id="cat-agents"></a>
## 给 agent 用的建模引擎

不用打开 Blender 这类大软件，agent 直接调用命令行、MCP 或 SDK 建模，结果是能改的代码或参数。

- **[sculta](https://github.com/wrong-nebula/sculta)** 🆕 — 纯 Rust 写的无界面 3D 建模引擎，原生版约 1.7 MB、WASM 版约 0.8 MB，提供命令行、WASM 和 MCP 三种用法，可以导出 STEP、3MF、glTF。 <sub>⭐ 34.7k · 更新于 2026-12</sub>
- **[img2threejs](https://github.com/img2threejs/img2threejs)** — 把参考图变成 GLB 模型：默认只用代码写出程序化的 Three.js 模型；接上图生 3D 服务和 Blender 后可以出带贴图的写实模型（这条路线要付费的 Tripo 账号）。 <sub>⭐ 23.5k · 更新于 2026-12</sub>
- **[scenario-labs/skills](https://github.com/scenario-labs/skills)** ☁️ — Scenario 的 agent 技能：通过 Scenario MCP 生成图片、视频、贴图、天空盒和 3D 资产；另有一批技能直接驱动本机的 Blender、Maya、Unreal、Unity、Godot。 <sub>⭐ 5.3k · 更新于 2026-12</sub>
- **[bob](https://github.com/Bndrwe/bob)** 🆕 — 给 agent 用的 3D 建模、灯光和渲染引擎，只有一个约 1 MB、没有依赖的程序：agent 写一段 Bob 脚本，读它返回的检查结果自己修错，最后交出模型、图片或视频；文件也能在 Blender 里打开手改。 <sub>⭐ 2.6k · 更新于 2026-12</sub>
- **[crucible](https://github.com/codepawl/crucible)** — 网页实时 3D 引擎，自带 MCP 服务：agent 负责几何、灯光、检查和导出，设计师掌控构图和材质，适合做体积受限的网页嵌入（原名 67js）。 <sub>⭐ 1.2k · 更新于 2026-12</sub>
- **[Procedura](https://github.com/SpatiaOS/Procedura)** — 把文字或参考图变成能编辑的 3D 模型：一次做一个零件，检查后再改，最后加材质并导出能动的部件；通过 MCP 在 Codex、Claude Code 里用当前会话的模型，不用另配 API key。 <sub>⭐ 512 · 更新于 2026-10</sub>
- **[construct](https://github.com/rtmandreyev/construct)** 🆕 — 让 agent 先把一个物体查清楚：每个零件叫什么、真实尺寸、怎么装配和活动、哪些是量出来的哪些是猜的，写成一份可检查的描述，再确定地生成模型；多个物体可以拼成房间或关卡。 <sub>⭐ 218 · 更新于 2026-12</sub>
- **[SimpleCADAPI](https://github.com/PhySpace/SimpleCADAPI)** — 为 agent 设计的参数化 CAD SDK：基于 OpenCASCADE 的 C++ 内核打包在 pip 里，一条命令装好，改一个参数只重算受影响的部分，自带给 agent 的技能。 <sub>⭐ 212 · 更新于 2026-12</sub>

<a id="cat-blender"></a>
## Blender × AI

让 Claude、Codex 这类助手直接操作你打开的 Blender，或在后台跑 Blender 脚本。这一类钓鱼仓库最多，下载插件前请先看下面的“关于钓鱼仓库”。

- **[Blender Lab MCP Server](https://www.blender.org/lab/mcp-server/)** — Blender 官方（Blender Lab）出的 MCP 服务，也是 Claude 里 Blender 连接器背后的那个；侧重读场景、查文档、调试和写脚本，需要 Blender 5.1 以上。
- **[mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)** — 最早也最流行的社区版 Blender MCP（原名 blender-mcp）：装一个插件，让任意大模型操作正在运行的 Blender。 <sub>⭐ 40.4k · 更新于 2026-12</sub>
- **[arjun988/blender-skills](https://github.com/arjun988/blender-skills)** — 90 多个 Blender 专项技能，给 Cursor、Claude Code、Kiro、Codex 用，通过 Blender MCP 执行。 <sub>⭐ 8.9k · 更新于 2026-12</sub>
- **[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills)** — 28 个在真实 Blender 里测过的技能，覆盖建模、UV、贴图、烘焙、绑骨、动画、布料毛发、渲染和导出；有 MCP 时操作你打开的 Blender，没有时在后台跑。 <sub>⭐ 7k · 更新于 2026-12</sub>
- **[dsh-blender-plugin](https://github.com/sixtysevenlf/dsh-blender-plugin)** — 把 DeepSeek Harness（DSH）接到 Blender：agent 在你看着的 Blender 里检查场景、执行 Python、截视口图并验证结果，没有界面时也能后台跑；有中文文档。 <sub>⭐ 2.6k · 更新于 2026-12</sub>
- **[scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin)** ☁️ — 在 Blender 视口里调用 Scenario 生成图片、视频、3D 和 PBR 材质。 <sub>⭐ 2k · 更新于 2026-12</sub>
- **[blender-anything](https://github.com/TiElixir/blender-anything)** 🆕 — 给编程 agent 一段手机拍的真实场景视频，它算出相机位置、量出尺寸，按真实大小在 Blender 里重建并匹配灯光，还会告诉你哪些是量的、哪些是猜的。 <sub>⭐ 1.7k · 更新于 2026-12</sub>
- **[rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)** 🆕 — Rust 写的 Blender MCP：21 个带类型的工具，一次最多批量执行 200 个，每次改动是一个可撤销的事务，失败自动回滚，还能渲染多角度图让模型自己看结果。 <sub>⭐ 1.7k · 更新于 2026-12</sub>
- **[physika](https://github.com/voyager-so/physika)** 🆕 — 给 agent 用的免费开源物理引擎，先从 Blender 做起：跟 Claude Code 等 agent 描述一个破坏镜头，它在 Blender 里搭场景、烘焙、看帧再修；在 8 个测试场景里烘焙速度是 Blender 自带刚体求解器的 2.4 到 21.9 倍。 <sub>⭐ 595 · 更新于 2026-12</sub>
- **[MifBlender](https://github.com/mifsopo1/MifBlender)** 🆕 — 免费的 Blender MCP 服务和插件，741 个带类型检查的工具，商用也免费、不用注册，全部在本机运行，`uvx` 一条命令装好。 <sub>⭐ 392 · 更新于 2026-12</sub>
- **[blender-kiln](https://github.com/elithril/blender-kiln)** — 建立在 Blender MCP 上的 Claude Code 技能：描述一个物体或给一张照片，按“找参考、建模、清理、用 CC0 扫描贴图、优化、校验、导出”的流程做出干净的模型。 <sub>⭐ 284 · 更新于 2026-11</sub>

<a id="cat-cad"></a>
## AI 做 CAD 和产品设计

要精确尺寸、要能加工的零件，适合让 AI 写参数化代码（CadQuery、build123d、OpenSCAD）或操作 FreeCAD、AutoCAD、Fusion 这类 CAD 软件。

- **[text-to-cad](https://github.com/earthtojake/text-to-cad)** — 让 AI 设计实物产品：一行命令把插件装进你电脑上的各个 agent 应用，agent 把零件或装配体写成 Python 脚本，运行后生成模型。 <sub>⭐ 29.2k · 更新于 2026-12</sub>
- **[cadquery](https://github.com/CadQuery/cadquery)** — 基于 OCCT 内核的 Python 参数化 CAD 库，很多 AI 建 CAD 的工具都让模型写 CadQuery 代码。 <sub>⭐ 6.3k · 更新于 2026-12</sub>
- **[Amagine3D](https://github.com/amagine-ai/Amagine3D)** — 从硬件需求到可编辑的 3D 设计：给出产品描述、参考图和关键尺寸，围绕内部元件设计外壳和装配结构，输出可改的源码，并能导出 STEP、STL、3MF。 <sub>⭐ 5.9k · 更新于 2026-10</sub>
- **[CADAM](https://github.com/Adam-CAD/CADAM)** — 开源的文字生成 CAD 网页应用。 <sub>⭐ 5.5k · 更新于 2026-12</sub>
- **[build123d](https://github.com/build123d/build123d)** — 另一个常用的 Python CAD 编程库，写法比 CadQuery 更接近普通 Python。 <sub>⭐ 4.2k · 更新于 2026-12</sub>
- **[freecad-mcp](https://github.com/neka-nat/freecad-mcp)** — FreeCAD 的 MCP 服务，让助手在 FreeCAD 里建模和读取模型。 <sub>⭐ 3.8k · 更新于 2026-12</sub>
- **[Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD)** — 多 agent 分工的文字生成 CAD 框架（MAC）。 <sub>⭐ 1.1k · 更新于 2026-11</sub>
- **[cad-skill](https://github.com/flowful-ai/cad-skill)** — Claude Code 技能：描述一个实物，Claude 写出 CadQuery 参数化脚本，导出 STL、渲染预览，再和你一起改到满意，主要面向 3D 打印。 <sub>⭐ 809 · 更新于 2026-11</sub>
- **[freecad-ai](https://github.com/ghbalf/freecad-ai)** — FreeCAD 里的 AI 助手工作台：对话生成并执行建模代码，有先审代码再执行的模式和 50 个结构化工具；仍是 alpha 版。 <sub>⭐ 666 · 更新于 2026-12</sub>
- **[Autocad-MCP](https://github.com/U-C4N/Autocad-MCP)** — AutoCAD 的 MCP 服务，240 多个工具，让助手在 AutoCAD 里画图。 <sub>⭐ 663 · 更新于 2026-12</sub>
- **[SOMA](https://github.com/Kai-Jungsthoefel/SOMA)** — 和 AI 一起做参数化建模的桌面应用：agent 写 CadQuery 代码，SOMA 生成模型给你看，你量尺寸、指出问题，agent 再改，每个版本都用 Git 保存。 <sub>⭐ 640 · 更新于 2026-12</sub>
- **[openscad-studio](https://github.com/zacharyfmarion/openscad-studio)** — 带 AI 助手的 OpenSCAD 编辑器，有实时预览和多文件项目；网页版用 WebAssembly 在浏览器里跑，也有 macOS 版。 <sub>⭐ 257 · 更新于 2026-11</sub>
- **[mesh2cad](https://github.com/emirmrkaljevic/mesh2cad)** — 把简单机械零件的 STL、OBJ、PLY 网格转回可编辑的 CAD：输出 STEP 实体和尺寸都是命名参数的 CadQuery、OpenSCAD、FreeCAD 脚本，本地运行，也是 MCP 服务。 <sub>⭐ 197 · 更新于 2026-12</sub>
- **[fusion360-mcp-server](https://github.com/faust-machines/fusion360-mcp-server)** — Autodesk Fusion 360 的 MCP 服务，配一个装在 Fusion 里的插件执行 CAD 操作；仍是 beta。 <sub>⭐ 161 · 更新于 2026-10</sub>
- **[AgentSCAD](https://github.com/Kevoyuan/AgentSCAD)** — 本地优先的 AI CAD 工作区：自然语言变成参数化 OpenSCAD，再用确定性的代码量尺寸、查碰撞和间隙，不靠模型看图自评；有中文文档。 <sub>⭐ 49 · 更新于 2026-12</sub>

<a id="cat-printing"></a>
## AI × 3D 打印

从模型到打印机：检查能不能打、修网格、切片、发送打印任务。

- **[bambu-printer-mcp](https://github.com/DMontgomery40/bambu-printer-mcp)** — 拓竹（Bambu Lab）打印机的 MCP 服务：处理 STL，用 BambuStudio 或 OrcaSlicer 切片，再发送到打印机。 <sub>⭐ 527 · 更新于 2026-12</sub>
- **[Kiln](https://github.com/codeofaxel/Kiln)** — 3D 打印的开源 MCP 服务：agent 设计零件、检查能否打印、切片，再交给你自己的打印机；支持拓竹、Prusa、创想三维等，以及 OctoPrint、Klipper，每个版本都像 Git 一样保留。 <sub>⭐ 314 · 更新于 2026-12</sub>
- **[Meshwright](https://github.com/GeekatplayStudio/Meshwright)** — 3D 打印前的网格分析和修复：告诉你模型哪里有问题、做了什么修复、修完的测量结果，也提供 MCP 服务。 <sub>⭐ 76 · 更新于 2026-12</sub>
- **[topopt](https://github.com/chartergroup/topopt)** 🆕 — 拓扑优化的 MCP 服务：从 STL、草图或文字描述出发，给出装在哪、受力在哪，算出能承受这些载荷的轻量形状并输出可打印的 STL，在本机运行。 <sub>⭐ 34 · 更新于 2026-10</sub>

<a id="cat-generate"></a>
## 图生 3D、文生 3D

输入一张图或一句话，直接生成网格和贴图。适合游戏道具、角色和概念模型，不适合要精确尺寸的零件。

- **[Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2)** 💤 — 腾讯混元 3D 2.0：先生成形状再生成贴图的高精度 3D 资产模型。 <sub>⭐ 16k · 更新于 2025-10</sub>
- **[TRELLIS](https://github.com/microsoft/TRELLIS)** — 微软 TRELLIS：用结构化 3D 隐变量从图或文字生成 3D 资产，可输出网格、高斯和辐射场。 <sub>⭐ 14.6k · 更新于 2026-10</sub>
- **[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)** — TRELLIS 第二代，换成更紧凑的原生结构化隐变量，生成精度更高。 <sub>⭐ 13.9k · 更新于 2026-07</sub>
- **[modly](https://github.com/lightningpixel/modly)** — 本地图生 3D 桌面应用：用开源模型在你自己的显卡上把照片变成 3D 模型，支持 Windows、Linux 和 Apple Silicon Mac。 <sub>⭐ 9.1k · 更新于 2026-12</sub>
- **[TripoSR](https://github.com/VAST-AI-Research/TripoSR)** — VAST 和 Stability AI 的单图快速重建模型，几秒内从一张图出网格。 <sub>⭐ 7.7k · 更新于 2026-06</sub>
- **[Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1)** 💤 — 混元 3D 2.1：从图片生成带 PBR 材质、能直接进生产流程的 3D 资产。 <sub>⭐ 4.8k · 更新于 2025-10</sub>
- **[HunyuanWorld-1.0](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0)** — 混元世界模型：从文字或图片生成可以漫游、可以交互的 3D 场景。 <sub>⭐ 3k · 更新于 2026-04</sub>
- **[TripoSG](https://github.com/VAST-AI-Research/TripoSG)** 💤 — VAST 用大规模整流流模型做的高保真 3D 形状生成。 <sub>⭐ 2k · 更新于 2025-04</sub>
- **[stable-fast-3d](https://github.com/Stability-AI/stable-fast-3d)** 💤 — Stability AI 的单图生成 3D：约半秒输出已展好 UV、带贴图的网格。 <sub>⭐ 2k · 更新于 2025-01</sub>
- **[AssetFurnace](https://github.com/Bingeljell/image-to-3dlab)** — 一句话生成绑好骨、能动的游戏角色，在你自己的 Apple Silicon Mac 或 NVIDIA 电脑上跑，并记录每个资产的许可证；没有好显卡可以用付费云端版，应用本身免费开源。 <sub>⭐ 1.5k · 更新于 2026-12</sub>
- **[Roblox/cube](https://github.com/Roblox/cube)** — Roblox 的 3D 基础模型；2026 年 5 月发布的 CubePart 可以按你定义的零件结构生成和控制每个部件。 <sub>⭐ 1.4k · 更新于 2026-05</sub>
- **[ComfyUI-Trellis2](https://github.com/visualbruno/ComfyUI-Trellis2)** — 在 ComfyUI 里用 TRELLIS.2 的节点。 <sub>⭐ 911 · 更新于 2026-12</sub>
- **[TRELLIS-Studio](https://github.com/yoslo59/TRELLIS-Studio)** 🆕 — 基于 TRELLIS.2 和 UniRig 的本地 3D 资产工作室：生成角色、道具和建筑，调材质、绑骨，再导出到 Blender、Unity、Unreal；有 Windows 安装包。 <sub>⭐ 450 · 更新于 2026-12</sub>
- **[trellis.cpp](https://github.com/pwilkin/trellis.cpp)** — TRELLIS.2 图生 3D 的 C++/GGML 实现，支持 CUDA 和 Vulkan，自带常驻 HTTP 服务。 <sub>⭐ 443 · 更新于 2026-12</sub>
- **[ComfyUI-APIMODELS-3D](https://github.com/apimodels/ComfyUI-APIMODELS-3D)** 🆕 — 零本地显存的 ComfyUI 3D 节点包（MIT 开源，同时也已合入 [ComfyUI-APIMODELS](https://github.com/apimodels/ComfyUI-APIMODELS)）：通过统一 API 调用腾讯混元 3D 3.6 / 3.6 Flash、Tripo H3.5 / H3.1 / P1 / P2 和字节 Seed3D 3.0，支持文生/多视图图生 3D 与 8K PBR，直接导出 GLB/OBJ/FBX/USDZ/3MF/STL 到 `output/3d/`。 <sub>更新于 2026-12</sub>

<a id="cat-engines"></a>
## 游戏引擎 × AI

让助手直接在 Unity、Godot、Unreal 编辑器里搭场景、写脚本、跑测试。

- **[CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)** — Unity 编辑器和 AI 助手之间的 MCP 桥，让模型管理资源、场景和脚本。 <sub>⭐ 16.9k · 更新于 2026-12</sub>
- **[opengame](https://github.com/nexu-io/opengame)** 🆕 — 游戏 agent：让 Claude Code、Codex 或 DeepSeek 驱动 Unity、Unreal 做 3D 游戏和小游戏，带 25 个可玩模板。 <sub>⭐ 7.4k · 更新于 2026-12</sub>
- **[godot-mcp](https://github.com/Coding-Solo/godot-mcp)** — Godot 的 MCP 服务：启动编辑器、运行项目、读取调试输出。 <sub>⭐ 7.2k · 更新于 2026-04</sub>
- **[IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)** — Unity 的 AI 技能、MCP 工具和命令行，覆盖开发和测试的完整循环。 <sub>⭐ 4.9k · 更新于 2026-12</sub>
- **[godot-ai](https://github.com/hi-godot/godot-ai)** — 连接正在运行的 Godot 编辑器，46 个工具、120 多种操作：搭场景、改节点和脚本、接信号、配 UI、材质、动画和粒子；需要 Godot 4.7 以上。 <sub>⭐ 4.2k · 更新于 2026-12</sub>
- **[chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp)** 💤 — 较早的 Unreal Engine MCP，让 Cursor、Claude Desktop 用自然语言操作 Unreal。 <sub>⭐ 2.2k · 更新于 2025-04</sub>
- **[ChiR24/Unreal_mcp](https://github.com/ChiR24/Unreal_mcp)** — 功能更全的 Unreal Engine MCP 服务，一直在更新。 <sub>⭐ 1.1k · 更新于 2026-12</sub>
- **[genex-desktop](https://github.com/genex-games/genex-desktop)** — AI 原生的游戏开发桌面应用：agent 自己配好 Unreal、Unity 或 Godot，做游戏并自己试玩；还很早期，Windows 版是预览。 <sub>⭐ 971 · 更新于 2026-12</sub>

<a id="cat-animation"></a>
## 绑骨和动作

给生成的模型装骨骼，或从视频里提取动作。

- **[UniRig](https://github.com/VAST-AI-Research/UniRig)** — 一个模型给人物、动物、各种形状的模型自动装骨骼（SIGGRAPH 2025）。 <sub>⭐ 2.7k · 更新于 2026-06</sub>
- **[GVHMR](https://github.com/zju3dv/GVHMR)** — 浙大的视频人体动作恢复：从普通视频里还原世界坐标下的人体动作。 <sub>⭐ 2.4k · 更新于 2026-12</sub>
- **[mixamo-llm-mocap](https://github.com/squall01337/mixamo-llm-mocap)** — 把固定机位的视频（实拍或 AI 生成）变成 Mixamo 角色的动画，不用动捕服，支持两个人对打，每一步都能让 agent 脚本化执行。 <sub>⭐ 500 · 更新于 2026-09</sub>

<a id="cat-research"></a>
## 基准、数据集和参考

衡量 AI 建模能力的基准和数据集，以及给 agent 参考的程序化图形资料。

- **[glsl-studies](https://github.com/gokayfem/glsl-studies)** 🆕 — 547 个 WebGL2 程序化图形 GLSL 示例，从编织布料、动物毛发到地形和大气光学，每个都有源码和渲染图，适合给写着色器的 agent 当参考。 <sub>⭐ 2.3k · 更新于 2026-12</sub>
- **[Text2CAD](https://github.com/SadilKhan/Text2CAD)** 💤 — 从文字生成按步骤建模的 CAD 序列，提示词从新手到专家分级（NeurIPS 2024 Spotlight）。 <sub>⭐ 509 · 更新于 2025-05</sub>
- **[cad-recode](https://github.com/filaPro/cad-recode)** 💤 — 从点云反推出 CAD 代码（ICCV 2025）。 <sub>⭐ 291 · 更新于 2025-11</sub>
- **[Text-to-CadQuery](https://github.com/Text-to-CadQuery/Text-to-CadQuery)** — 让大模型直接从文字写出可运行的 CadQuery 程序：约 17.6 万条脚本的数据集、微调模型和 B-rep 校验流程（IEEE T-ASE 2026）。 <sub>⭐ 131 · 更新于 2026-11</sub>
- **[BlenderGym-Open](https://github.com/richard-guyunqi/BlenderGym-Open)** 💤 — BlenderGym：考视觉语言模型系统能不能在 Blender 里完成 3D 图形编辑任务的基准（CVPR 2025 Highlight）。 <sub>⭐ 52 · 更新于 2025-07</sub>
- **[3DCodeBench](https://arxiv.org/abs/2606.01057)** — Google 和南加大的程序化建模基准：考 12 个视觉语言模型把文字和图片变成 Blender 建模代码的能力，附 2.6 万组“提示、代码、3D 物体”数据。

<a id="related"></a>
## 相关合集

- [agmmnn/awesome-blender](https://github.com/agmmnn/awesome-blender) — 最全的 Blender 插件、AI/MCP 工具和教程合集。 <sub>⭐ 8.1k</sub>
- [zhuyansen/awesome-3d-skills](https://github.com/zhuyansen/awesome-3d-skills) — 让 agent 在 Blender、Unity、Godot、Unreal 里工作的 MCP 和技能合集。 <sub>⭐ 47</sub>
- [mlightcad/awesome-cad-agent](https://github.com/mlightcad/awesome-cad-agent) — 开源 CAD MCP、AI agent 和技能合集。 <sub>⭐ 32</sub>
- [mlightcad/awesome-cad](https://github.com/mlightcad/awesome-cad) — 开源 CAD 软件和库的合集。 <sub>⭐ 271</sub>
- [hzxie/Awesome-3D-Scene-Generation](https://github.com/hzxie/Awesome-3D-Scene-Generation) — 3D 场景生成论文合集（IJCV 2026）。 <sub>⭐ 1.1k</sub>
- [DU8866-nice/lurescan](https://github.com/DU8866-nice/lurescan) — 下载前检查一个 GitHub 仓库是不是钓鱼诱饵，本清单收录前用它扫过每个仓库（本清单作者的项目）。 <sub>⭐ 1</sub>

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-ai-3d/issues/new/choose)，或者修改 [`data/items.yaml`](data/items.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

清单内容以 [CC0 1.0](LICENSE) 发布。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-ai-3d&type=Date)](https://star-history.com/#DU8866-nice/awesome-ai-3d&Date)
