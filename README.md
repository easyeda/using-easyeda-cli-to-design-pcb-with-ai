<a id="top"></a>

# Using EasyEDA Pro CLI to Design a PCB with AI · 用 AI 调用嘉立创EDA专业版 CLI 设计 PCB

> **Note:** This demo keeps the component and layer counts modest, but it already exercises the full EasyEDA Pro CLI workflow. To build a larger or denser board, simply change the requirements in your prompt — the same workflow scales.
> **说明：** 这个 demo 的元件数量和层数不多，但已经跑通了嘉立创EDA专业版 CLI 的完整流程。想做更大、更密的板子，只需修改提示词里的需求，同一套流程同样适用。

> One prompt, from schematic to manufacturing files. A step-by-step guide for first-time users.
> This demo shows what an AI agent can produce by driving the EasyEDA Pro CLI: a complete PCB engineering workflow, from design to ordering.
>
> 一段提示词，从原理图做到出板文件。写给第一次上手的你。
> 本案例演示展示 AI Agent 调用嘉立创EDA专业版 CLI 能产生的效果：完成从 PCB 工程设计到下单的全流程自动化。

 [English Guide](#english) | [中文指南](#chinese)

---

## Contents · 目录

| # | English | 中文 |
| --- | --- | --- |
| 1 | [What you'll build](#en-overview) | [你将做出什么](#zh-overview) |
| 2 | [What you need](#en-requirements) | [准备工作](#zh-requirements) |
| 3 | [Install EasyEDA Pro](#en-install-easyeda) | [安装嘉立创EDA专业版](#zh-install-easyeda) |
| 4 | [Prepare an AI agent](#en-install-agent) | [准备 AI Agent](#zh-install-agent) |
| 5 | [Run the prompts](#en-run-prompt) | [运行提示词](#zh-run-prompt) |
| 6 | [Verify the result](#en-verify-result) | [验收成果](#zh-verify-result) |
| 7 | [Known issues](#en-known-issues) | [已知问题](#zh-known-issues) |
| 8 | [Troubleshooting](#en-troubleshooting) | [常见问题](#zh-troubleshooting) |
| 9 | [Reference board](#en-reference) | [对照工程](#zh-reference) |
| 10 | [Demo video](#en-demo-video) | [演示视频](#zh-demo-video) |

---

<a id="english"></a>
## English Guide

<a id="en-overview"></a>
### 1. What you'll build

The board is a badge: a 32×8 red LED matrix driven by two HT16K33A controllers, a CH32V203C8T6 MCU, a 6-axis IMU, three buttons, USB-C for power and data, and a 4-layer 96.5 × 49.5 mm PCB. The prompt in section 5 asks an AI agent to build the whole thing through the EasyEDA Pro command-line client (`easyeda-pro`), from schematic to placement, routing, DRC, and exports.

`board/rev3-4layer/` is a reference project produced this way. Your run will not be byte-identical — placement and tracks vary — but the schematic, stack-up, outline, DRC result, and BOM requirements should match.

The image below shows this demo project in EasyEDA Pro's PCB 3D ray-tracing preview:

<img src="images/3d-traytracing-board-overview.jpg" alt="Reference board" width="600">

The images below show the assembled board:

<img src="images/real-board-overview.jpg" alt="Assembled board" width="600">

<img src="images/real-board-overview2.jpg" alt="Assembled board 2" width="600">

Full demo video:

<iframe src="//player.bilibili.com/player.html?isOutside=true&aid=117719986870721&bvid=BV1ihk6zaEys&cid=44121656880&p=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"></iframe>

<a id="en-requirements"></a>
### 2. What you need

**Hardware and account**

- A computer running Windows 10 (build 19041+) / 11, macOS, or Linux. This guide uses Windows 11 as the example.
- At least 8 GB of RAM (16 GB recommended) and a few GB of free disk space.
- Network access to the EasyEDA part library. The agent needs to look up LCSC part numbers.
- An AI agent account and budget. Most capable agents require a paid plan or an API key; the provider bills the usage. **AI-generated projects depend heavily on the model's capability; the strongest models give the best accuracy and results — for example, Claude Opus 5.5, Fable 5.2, GPT 6.2 sol, and similar.**

**Software you will install**

| Software | Why you need it | Where to get it |
| --- | --- | --- |
| EasyEDA Pro desktop client | The editor and the built-in `easyeda-pro` CLI | [easyeda.com/page/download](https://easyeda.com/page/download) |
| AI agent (Claude Code, DeepSeek Harness, WorkBuddy, Codex CLI, ...) | Runs the CLI and edits the project | Install from the vendor's official documentation |

<a id="en-install-easyeda"></a>
### 3. Install EasyEDA Pro

Download and install the EasyEDA Pro **desktop client** (v4.1.70 or newer, CLI built in, half-offline by default, no sign-in required) from <https://easyeda.com/page/download> — only the desktop Pro edition has the CLI.

<a id="en-install-agent"></a>
### 4. Prepare an AI agent

#### 4.1 What kind of agent you need

Any agent that can:

- run shell commands,
- read and write files inside a folder,
- ask you before risky actions.

That is the whole requirement. Well-known examples include Claude Code, Codex, Gemini CLI, Cursor, Cline, and OpenCode internationally, and DeepSeek Harness, WorkBuddy, Zcode, Trae, and Qoder in China. This guide mentions Claude Code only as a concrete example; the EasyEDA steps and the prompt work the same with any of them.

#### 4.2 Install the agent

Install your chosen agent from its **official documentation or official website**. Do not use a random repackaged installer. The general flow is:

1. Install the CLI or desktop app.
2. Sign in with the account required by the vendor, or create an API key.
3. Make sure the agent can run a shell command in the project folder.

#### 4.3 Buy and configure access

Most capable agents are paid. The exact steps depend on the vendor, but the pattern is the same:

1. Create an account with the agent provider or model provider.
2. Buy a subscription or add credits.
3. Create an API key if the tool uses one.
4. Put the key in an environment variable or the tool's own credential store, following its documentation.

> **Never paste a key into the prompt, a project file, this README, or a git commit.** Keep it in an environment variable or the agent's credential store.

> **Cost:** a full board rebuild is a long agent run and consumes a meaningful number of tokens. Watch usage in your provider console. If you are on a tight budget, split the work — schematic first, then PCB — and review before continuing.


<a id="en-run-prompt"></a>
### 5. Run the prompts

1. Create an empty folder with a short ASCII path (no Chinese characters, no spaces). Then start your agent from inside that folder, or open the agent's GUI client and set the working directory to that folder. If it asks whether you trust the folder, choose yes.

2. Send the **pre-flight prompt** below. It makes the agent read the official CLI guide, check the endpoint, and confirm the project name with you.
3. When it asks for the project name, use a short ASCII name such as `prompt-badge`.
4. Send the **design prompt** below.
5. Approve the actions your agent asks about. It will run `easyeda-pro` commands and write files. Read each request before approving; do not use a blanket "skip all permissions" mode on a machine with data you care about.
6. The EasyEDA Pro window can be open or closed while the agent works. After the project is generated, you can let the agent open it with the CLI, or double-click the `.eprj3` file yourself.
7. Do not rename or move the project folder, and do not edit the project files while the agent is working — folder projects are two-way synced with the editor.
8. If the agent asks a question, answer from the requirements in the prompt. If it stops unexpectedly, just tell it to continue.

A typical run goes: check the CLI → create/open the project → draw the schematic → place and route the PCB → clear DRC → export Gerber, BOM, and pick-and-place files.

**Step 1 — Pre-flight prompt**

```text
Please help me complete a design task through the command-line client of EasyEDA Pro (easyeda-pro). Requirements:
1. Strictly follow the steps in https://prodocs.easyeda.com/storage/texts/api/guide/cli-for-ai.md.
2. Before starting, run easyeda-pro doctor to confirm the endpoint connection status, and confirm the project name and other information with me.
3. After key commands, check the ok field in the response and the files on disk.
When finished, report the project directory, exported artifact paths, and session shutdown status.
```

<img src="images/5.1-prompt-en.jpg" alt="5.1-prompt" width="600">

**Step 2 — Design prompt (English)**

```text
Using the easyeda-pro command-line client of EasyEDA Pro, build a "prompt badge" from scratch:
1. 32×8 red LED matrix (0402, 256 LEDs), two HT16K33A drivers, one per half, each on its own I²C bus, pull-ups to 5 V
2. CH32V203C8T6 MCU + 12 MHz crystal; USB-C for power and data, 0.75 A resettable fuse, ME6211 for 3V3
3. LSM6DS3TR-C 6-axis IMU on SPI; RESET, BOOT and MODE buttons; 1×4 SWD header
4. 4-layer board, 96.5 × 49.5 mm: L1 signal / In1 GND / In2 5V / L4 signal
5. Every part with an LCSC part number, in stock for JLCPCB assembly
6. Overall flow: project creation → schematic creation → part selection → schematic layout and wiring → PCB creation → import changes → PCB placement and routing → DRC 0 → export Gerber, BOM and pick-and-place files → PCB ordering
```

<img src="images/5.2-prompt-design-en.jpg" alt="5.2-prompt-design" width="600">



> **Known limitation:** the current CLI does not run SPICE simulation directly. See [Known issues](#en-known-issues).

<a id="en-verify-result"></a>
### 6. Verify the result

Ask the agent to list the generated files, or open the project folder yourself. A folder project looks roughly like this:

```text
prompt-badge/
├── prompt-badge.eprj3
├── sch/
├── pcb/
└── panel/        # optional
```

<img src="images/6-output-en.jpg" alt="6-output" width="600">


Check:

- **DRC 0.** Open the PCB and run Design Rule Check; the report should show zero errors.
- **Stack-up.** L1 signal / In1 GND / In2 5V / L4 signal.
- **Outline.** 96.5 × 49.5 mm (3800 × 1950 mil).
- **BOM.** Every part has an LCSC part number and is in stock for JLCPCB assembly. The reference board has 294 parts; its BOM export lists 295 rows because U6 is a JLC QR-code mark placed on the PCB only.
- **Exports.** Gerber (usually a zip), BOM (CSV/XLSX), and the pick-and-place/coordinate file. Confirm the files exist and are not empty.
- **Schematic.** 256 LEDs, two HT16K33A, CH32V203C8T6, 12 MHz crystal, USB-C, fuse, ME6211, LSM6DS3TR-C, three buttons, and a 1×4 SWD header.
- **Netlist.** Review the netlist manually; AI-generated schematics can contain incorrect connections, and the netlist can differ between runs.

Compare with the reference:

1. In EasyEDA Pro, choose **File → Open** and select `board/rev3-4layer/prompt-badge-4layer.eprj3`.
2. Keep the `sch/`, `pcb/`, and `panel/` folders next to the `.eprj3` file; it is a folder project.
3. Compare the schematic blocks, stack-up, outline, part list, and netlist. Placement, tracks, and BOM may also differ between runs; that is expected.

To order: upload the Gerber zip, BOM, and pick-and-place file to JLCPCB, then confirm that the assembly parts are in stock before paying.

<a id="en-known-issues"></a>
### 7. Known issues

- **AI-generated schematics need manual review.** Check the netlist yourself; the netlist and BOM can differ between runs.
- **The CLI does not run SPICE simulation directly.** The current `easyeda-pro` CLI has no direct SPICE simulation command. Run simulation manually in the editor or with an external tool.
- **EasyEDA Pro does not provide PCB electromagnetic or thermal simulation.** For EM or thermal analysis, export the design and use an external simulator such as KiPI.
- **The simulations in the demo video are not automated CLI runs.** The circuit simulation and PCB simulation shown in the video were performed manually and demonstrate the result with KiPI; they are not produced by the CLI workflow.
- **PCB 3D ray-tracing rendering is manual.** Open it in the EasyEDA Pro GUI; the CLI does not support exporting 3D ray-tracing images.

<a id="en-troubleshooting"></a>
### 8. Troubleshooting

| Symptom | Fix |
| --- | --- |
| `easyeda-pro: command not found` | Use the full path or reopen the terminal; confirm the Pro client is installed. |
| `doctor` says `connected:false` | Open EasyEDA Pro, or run `easyeda-pro open`. |
| The agent cannot find parts | Check the network and the part library. |
| DRC is not zero | Ask the agent to fix the violations and rerun DRC. |
| The AI session is stuck | Send "continue"; if that does not work, close the session and open it again. |
| Paths are garbled or writes fail | Move the project to a short ASCII path without spaces. |

<a id="en-reference"></a>
### 9. Reference board

`board/rev3-4layer/` is the four-layer, order-ready reference result. Every number in this guide comes from that board:

- 294 parts (the BOM export lists 295 rows; the extra row is U6, a JLC QR-code mark placed on the PCB only).
- Stack-up: L1 / In1 GND / In2 5V / L4.
- Outline: 3800 × 1950 mil (96.5 × 49.5 mm).

No two agent runs are identical. Part count, placement, tracks, netlist, and BOM may differ; DRC 0 and an in-stock BOM are the bar.

Photo of the assembled PCB after production:

<!-- Paste the photo here after the board is produced -->

<a id="en-demo-video"></a>
### 10. Demo video

Here is a general workflow for making a product intro video with AI; the example film is *This Board Was Never Touched by a Mouse* (an EasyEDA Pro CLI promo, 144 s, 1920×1080, 30 fps). Hand [video-prompt-en.md](video-prompt-en.md) (English version) to an AI coding assistant that can run shell commands (such as Claude Code), and it will follow the workflow — storyboard, real CLI operations, footage capture, Remotion compositing, music, and rendering — to produce a similar promo. The Chinese version is in [video-prompt.md](video-prompt.md).

- **For humans**: fill in the project parameters in section 1, skim what you need to do in section 2, then send the starter prompt below to the AI.
- **For the AI**: read section 3 (hard rules) first, then execute the stages in section 6. Each stage lists deliverables and acceptance criteria; stop at every "⏸" and wait for user confirmation.

Starter prompt (copy to the AI):

```text
Read video-prompt-en.md in full and produce a promo video following its workflow. The project parameters are in section 1 (already filled in).
Start with the environment check in section 6, stage 0, and report the results plus any questions you have about section 1 before starting. Stop at every "⏸" checkpoint and wait for my confirmation.
```

The AI agent will read this document automatically, install the tools, and start generating.

<!-- Paste the published video iframe here -->

---

<a id="chinese"></a>
## 中文指南

<a id="zh-overview"></a>
### 1. 你将做出什么

这块板是一枚徽章：32×8 红色 LED 点阵由两颗 HT16K33A 驱动，主控 CH32V203C8T6，带六轴 IMU、三个按键、USB-C 供电兼通信，四层板 96.5 × 49.5 mm。第 5 步的提示词会让 AI Agent 通过嘉立创EDA专业版命令行客户端（`lceda-pro`）从原理图一路做到布局布线、DRC 清零和文件导出。

`board/rev3-4layer/` 是用这套流程生成的一份参考工程。你的结果不会和它逐字节相同——器件位置和走线会有差别——但原理图、叠层、外形、DRC 结果和 BOM 要求应当一致。

下图是本案例项目使用嘉立创EDA PCB 3D光追预览的效果： 

<img src="images/3d-traytracing-board-overview.jpg" alt="参考板" width="600">

下图是本项目的实物效果图：

<img src="images/real-board-overview.jpg" alt="实物图" width="600">

<img src="images/real-board-overview2.jpg" alt="实物图2" width="600">

完整演示视频：

<iframe src="//player.bilibili.com/player.html?isOutside=true&aid=117719986870721&bvid=BV1ihk6zaEys&cid=44121656880&p=1" scrolling="no" border="0" frameborder="no" framespacing="0" allowfullscreen="true"></iframe>


<a id="zh-requirements"></a>
### 2. 准备工作

**硬件与账号**

- 一台 Windows 10（19041 及以上）/ 11、macOS 或 Linux 电脑。本文以 Windows 11 为例。
- 内存 8 GB 以上（建议 16 GB），磁盘预留几个 GB。
- 能访问嘉立创器件库的网络。Agent 需要查询立创编号。
- AI Agent 的账号和预算。大多数能力强的 Agent 都需要付费套餐或 API Key，费用由服务商收取。**目前用 AI 生成的工程强依赖与大模型自身能力，最强的大模型生成的准确性和效果最好，比如 Claude Opus 5.5，Fable 5.2，GPT 6.2 sol 等。**

**需要安装的软件**

| 软件 | 用途 | 获取方式 |
| --- | --- | --- |
| 嘉立创EDA专业版客户端 | 编辑器和内置的 `lceda-pro` CLI | [lceda.cn/page/download](https://lceda.cn/page/download) |
| AI Agent（Claude Code、DeepSeek Harness、WorkBuddy、Codex CLI 等） | 执行 CLI、读写工程文件 | 按所选工具的官方文档安装 |

<a id="zh-install-easyeda"></a>
### 3. 安装嘉立创EDA专业版

从 <https://lceda.cn/page/download> 下载并安装嘉立创EDA专业版**桌面客户端**（4.1.70 及以上，CLI 已内置，默认半离线模式，无需登录）——只有专业版桌面客户端才有 CLI。

<a id="zh-install-agent"></a>
### 4. 准备 AI Agent

#### 4.1 需要什么样的 Agent

只要能做三件事：

- 执行命令行；
- 读写文件夹里的文件；
- 执行危险操作前先问你。

就足够了。常见的工具有海外的 Claude Code、Codex、Gemini CLI、Cursor、Cline、OpenCode等，国内的 DeepSeek Harness、WorkBuddy、Zcode、Trae 、Qoder等。本文只是拿 Claude Code 当具体例子，下面的 EDA 步骤和提示词换成任何一款都能用。

#### 4.2 安装 Agent

从所选 Agent 的**官方文档或官网**安装，不要用来路不明的二次打包安装包。大致流程：

1. 安装命令行工具或桌面客户端。
2. 按厂商要求登录账号，或创建 API Key。
3. 确认 Agent 能在工程目录里执行命令行。

#### 4.3 购买并配置访问权限

大多数能力强的 Agent 都是付费的。具体步骤取决于厂商，但流程大同小异：

1. 在 Agent 厂商或模型厂商注册账号。
2. 购买套餐或充值。
3. 如果工具用 API Key，就创建一个。
4. 按它的文档把 Key 放进环境变量或工具自己的凭据存储。

> **不要把 Key 写进提示词、工程文件、本 README 或 git 提交。** 只放在环境变量或 Agent 自己的凭据存储里。

> **费用：** 完整复刻一次是很长的 Agent 任务，会消耗不少 token。留意服务商后台的用量；预算紧张时可以把原理图和 PCB 分两步做，中间检查后再继续。


<a id="zh-run-prompt"></a>
### 5. 运行提示词

1. 手动创建一个纯英文短路径的空目录（不要中文和空格）。进入该目录后启动 Agent，或者打开 Agent 的 GUI 客户端，把工作目录设置到该目录。如果它询问是否信任该目录，选「是」。 
2. 先发送下面的**准备提示词**。它会要求 Agent 阅读官方 CLI 文档、确认端点状态，并和你确认工程名称。
3. 当它问工程名称时，用短的纯英文名，例如 `prompt-badge`。
4. 发送下面的**设计提示词**。
5. Agent 执行命令、写文件前会请求确认，逐条看过后再批准。不要在有重要数据的机器上直接开「跳过所有权限」。
6. Agent 工作期间嘉立创EDA窗口开不开都可以。工程生成后，可以让 AI Agent 用 CLI 打开工程，也可以自己双击 `.eprj3` 文件打开。
7. 不要重命名或移动工程目录，也不要手动改工程文件——文件夹工程和编辑器是双向同步的。
8. Agent 提问时，按提示词里的要求回答。意外停下时，让它继续即可。

一次典型流程：检查 CLI → 新建/打开工程 → 画原理图 → PCB 布局布线 → DRC 清零 → 导出 Gerber、BOM、坐标文件。


**第 1 步：准备提示词**

```text
请协助我通过嘉立创EDA专业版客户端的命令行（lceda-pro）完成设计任务，要求如下：
1.严格遵循https://prodocs.lceda.cn/storage/texts/api/guide/cli-for-ai.md中的步骤执行；
2.动手前先通过lceda-pro doctor确认端点连接状态，并向我确认工程名称等信息;
3.关键命令执行后需检查返回值的ok字段与磁盘产物，
完成后汇报工程目录、导出产物路径与会话关闭情况。
```
<img src="images/5.1-prompt.jpg" alt="5.1-prompt" width="600">


**第 2 步：设计提示词（中文）**

```text
用嘉立创EDA 专业版的命令行 lceda-pro，从零做一块「提示符徽章」：
1. 32×8 红色 LED 点阵（0402，256 颗），两颗 HT16K33A 各管半屏，各走一路 I²C，上拉接 5V
2. 主控 CH32V203C8T6 + 12 MHz 晶振；USB-C 供电兼通信，0.75 A 自恢复保险丝，ME6211 出 3V3
3. LSM6DS3TR-C 六轴 IMU 走 SPI；RESET、BOOT、MODE 三个按键；1×4 SWD 排针
4. 四层板 96.5 × 49.5 mm：L1 信号 / In1 GND / In2 5V / L4 信号
5. 每颗料都要有立创编号，选嘉立创贴片库有货的
6. 大体流程：工程创建 → 原理图创建 →  器件选型 → 原理图布局布线 → PCB创建 → 导入变更 → PCB布局布线 → DRC 清零 → 导出 Gerber、BOM、坐标文件 → PCB下单
```
<img src="images/5.2-prompt-design.jpg" alt="5.2-prompt-design" width="600">

> **已知限制：** 当前 CLI 不支持直接进行 SPICE 仿真，详见[已知问题](#zh-known-issues)。

<a id="zh-verify-result"></a>
### 6. 验收成果

让 Agent 列出生成的文件，或自己打开工程目录。文件夹工程大致是：

```text
prompt-badge/
├── prompt-badge.eprj3
├── sch/
├── pcb/
└── panel/        # 可选
```

<img src="images/6-output.jpg" alt="6-output" width="600">

检查：

- **DRC 0。** 打开 PCB 跑一遍设计规则检查，报告应为 0 个错误。
- **叠层。** L1 信号 / In1 GND / In2 5V / L4 信号。
- **外形。** 96.5 × 49.5 mm（3800 × 1950 mil）。
- **BOM。** 每颗料都有立创编号，并且嘉立创贴片库有货。参考工程是 294 个器件；BOM 导出 295 行，多出来的是只放在 PCB 上的 U6 嘉立创二维码。
- **导出。** Gerber（通常是压缩包）、BOM（CSV/XLSX）和坐标文件都要存在且非空。
- **原理图。** 256 颗 LED、两颗 HT16K33A、CH32V203C8T6、12 MHz 晶振、USB-C、保险丝、ME6211、LSM6DS3TR-C、三个按键、1×4 SWD 排针。
- **网表。** 人工核对网表是否正确；AI 生成的原理图可能有连接错误，每次生成的网表也可能不同。

和参考工程对照：

1. 在嘉立创EDA专业版里选择 **文件 → 打开**，选中 `board/rev3-4layer/prompt-badge-4layer.eprj3`。
2. 把 `sch/`、`pcb/`、`panel/` 和 `.eprj3` 放在一起，它是文件夹工程。
3. 对比原理图模块、叠层、外形、器件表和网表。器件位置、走线和 BOM 也可能有差别，这是正常的。

下单：把 Gerber 压缩包、BOM 和坐标文件上传到嘉立创下单页面，付款前确认贴片器件有货。

<a id="zh-known-issues"></a>
### 7. 已知问题

- **AI 生成的原理图需要人工检查。** 请人工核对网表是否正确；每次生成的网表和 BOM 可能不一样。
- **CLI 目前不支持直接进行 SPICE 仿真。** 当前 `lceda-pro` CLI 没有直接执行 SPICE 仿真的命令。仿真需要在编辑器里手动完成，或配合外部工具。
- **嘉立创EDA目前不支持 PCB 的电磁热仿真。** 需要做电磁或热分析时，请导出设计后使用外部仿真工具，例如 KiPI 等。
- **演示视频里的仿真不是 CLI 自动完成的。** 视频中的电路仿真和 PCB 仿真为手动操作和使用 KiPI 的演示效果，不是 CLI 工作流自动生成的。
- **PCB 3D 光追渲染需要手动打开。** 需要在嘉立创EDA客户端里手动打开 3D 光追预览；CLI 不支持直接输出 3D 光追图片。

<a id="zh-troubleshooting"></a>
### 8. 常见问题

| 现象 | 处理 |
| --- | --- |
| `lceda-pro: command not found` | 用完整路径或重开终端；确认装的是专业版。 |
| `doctor` 返回 `connected:false` | 打开嘉立创EDA，或运行 `lceda-pro open`。 |
| Agent 找不到器件 | 检查网络和器件库。 |
| DRC 不是 0 | 让 Agent 修完违规项再跑 DRC。 |
| AI 会话卡住 | 发送继续，如果不行关闭会话再打开。 |
| 路径乱码或写入失败 | 把工程移到短的纯英文路径，不要有空格。 |

<a id="zh-reference"></a>
### 9. 对照工程

`board/rev3-4layer/` 是四层、可直接下单的参考结果。本文里的数字都取自这块板：

- 294 个器件（BOM 导出 295 行，多的是只放在 PCB 上的 U6 嘉立创二维码）。
- 叠层：L1 / In1 GND / In2 5V / L4。
- 外形：3800 × 1950 mil（96.5 × 49.5 mm）。

Agent 每次的走法不会完全一样，器件数量、位置、走线、网表和 BOM 都可能有差别；以 DRC 清零和 BOM 有货为准。

该 PCB 生产后的实物图：

<!-- 板子生产后，把图片粘贴到这里 -->

<a id="zh-demo-video"></a>
### 10. 演示视频

这里整理了一套用 AI 制作产品介绍视频的通用流程，示例片是《这块板，没有人碰过鼠标》（嘉立创EDA专业版 CLI 宣发片，144 秒，1920×1080，30 fps）。把 [video-prompt.md](video-prompt.md)（中文版）交给一个能跑命令行的 AI 编程助手（如 Claude Code），它会按流程完成分镜、真实 CLI 实操、画面采集、Remotion 合成、配乐和渲染，做出同类的宣传片。英文版见 [video-prompt-en.md](video-prompt-en.md)。

- **给人看**：填好第 1 节的项目参数，看一眼第 2 节要你配合的事，再把下面的「起手提示词」发给 AI。
- **给 AI 看**：第 3 节是硬规则，先读完；然后按第 6 节的阶段执行。每个阶段写了产物和验收标准，遇到「⏸」就停下来等用户确认。

起手提示词（复制给 AI）：

```text
请完整阅读 video-prompt.md，按它的流程给我做一支宣发片。项目参数在第 1 节（我已填好）。
先做第 6 节阶段 0 的环境探测，把结果和你对第 1 节的疑问一起告诉我，再开始。每个「⏸」检查点都停下来等我确认。
```
AI agent会自动读取这个文档，安装工具进行生成。


<!-- 视频发布后，把 iframe 粘贴到这里 -->

---

[↑ Back to top · 回到顶部](#top)
