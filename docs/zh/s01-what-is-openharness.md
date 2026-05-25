# s01 · What is OpenHarness / OpenHarness 到底是什么

[目录](./README.md) | [上一章](./s00-overview-and-reading-map.md) | [下一章](./s02-cli-startup-and-runtime-assembly.md)

> 模型只提供“智能”，Harness 才提供“手、眼、记忆和边界”。  
> 如果你不先理解 OpenHarness 想解决什么问题，后面的 runtime、tools、permissions 和 multi-agent 设计都会显得碎片化。

<p align="center">
  <img src="../../assets/harness-equation.png" alt="Harness Equation" width="720">
</p>

---

## 本章要回答的问题

- 什么是 Agent Harness？
- OpenHarness 为什么不是“又一个聊天 CLI”？
- `oh`、`openharness`、`openh`、`ohmo` 分别是什么关系？
- 这个仓库为什么更像平台型仓库而不是单应用仓库？
- 哪些顶层目录最能体现它的架构分层？

---

## 问题：为什么要有一个“Harness”

在很多“AI 编程助手”的讨论里，人们容易把全部能力都归因于模型本身。但实际上，真正让系统能够成为“agent”的，往往不是模型，而是围绕模型的基础设施。

`README.md` 给出的核心定位非常直接：OpenHarness 提供轻量、可扩展、可检查的 agent 基础设施，包括：

- tool-use
- skills
- memory
- multi-agent coordination
- permissions / hooks
- session resume
- UI / TUI

也就是说，OpenHarness 不是在追求“再包一层模型 API”，而是在实现一整套**让模型可以持续、可控、可观察地工作**的运行环境。

### 一句话理解 Harness

```text
LLM 负责“想做什么”
Harness 负责“怎样安全、可控、可扩展地把它做出来”
```

这句话非常重要。它能帮你理解后面几乎所有模块的存在理由：

- 为什么需要 tools：让模型获得动作能力；
- 为什么需要 prompt/context/memory：让模型获得持续上下文；
- 为什么需要 permissions 和 sandbox：给动作设边界；
- 为什么需要 tasks / cron / swarm：让工作不被限制在一轮即时对话里；
- 为什么需要 hooks / plugins / skills：让系统能被外部约束和扩展。

---

## 解决方案：OpenHarness 把“Agent Harness”做成了可复用平台

从 `pyproject.toml` 可以看到，这个仓库暴露了多个入口：

- `openharness = "openharness.cli:app"`
- `oh = "openharness.cli:app"`
- `openh = "openharness.cli:app"`
- `ohmo = "ohmo.cli:app"`

这其实已经说明了一件关键的架构事实：

- `oh` / `openh` / `openharness` 是同一个共享 CLI runtime 的不同命令名；
- `ohmo` 是在同一能力基础上构建出来的另一个上层应用。

所以它不是“一个命令很多参数”的简单仓库，而是：

```text
共享 runtime（OpenHarness）
  ├── 主 CLI 应用：oh
  ├── React/Ink 终端前端
  ├── 多种 provider / auth / MCP / tools / memory / permissions 能力
  └── 上层应用：ohmo
```

---

## 工作原理：从顶层文件看平台结构

### 1. README 告诉你项目对外承诺什么

`README.md` 最重要的不是使用命令本身，而是它对项目形态的描述：

- OpenHarness 是 open-source agent harness
- 支持 tools、skills、memory、governance、swarm
- `ohmo` 是 built on top of OpenHarness 的 personal agent

这意味着仓库对外的承诺不是“我们能聊天”，而是“我们提供 agent 基础设施”。

### 2. CLAUDE.md 告诉你维护者应该从哪里读

`CLAUDE.md` 是理解仓库结构的高价值入口，因为它几乎就是一份人工写好的“源码导图”。

它明确指出：

- `src/openharness/cli.py` 是 CLI 入口；
- `src/openharness/ui/runtime.py` 是 runtime composition point；
- `src/openharness/engine/query_engine.py` 和 `src/openharness/engine/query.py` 是 agent loop 核心；
- commands、tools、prompt assembly 是三个不同系统；
- UI 采用 Python backend + React/Ink frontend 分层；
- `ohmo/` 是建立在共享 runtime 上的第二应用。

对于“学仓库”来说，这比随机点目录高效得多。

### 3. 顶层目录直接暴露了平台型特征

```text
OpenHarness/
├── src/openharness/      # 共享 runtime 主体
├── frontend/terminal/    # React/Ink 前端
├── ohmo/                 # 上层应用
├── tests/                # 子系统行为地图
├── scripts/              # 可运行工作流样例
├── docs/                 # 补充文档
└── assets/               # 视觉资源
```

如果这是一个“纯单应用 CLI 仓库”，你通常不会看到这么明确的多层结构。

---

## 用图理解：OpenHarness 的层次感

<p align="center">
  <img src="../../assets/architecture-comic.png" alt="Architecture Comic" width="760">
</p>

你可以把 OpenHarness 理解成四层：

| 层 | 作用 | 代表位置 |
| --- | --- | --- |
| 产品入口层 | 用户看到的命令与界面 | `cli.py`、React TUI、`ohmo/cli.py` |
| runtime 装配层 | 把 settings、provider、tools、hooks、prompt、engine 串起来 | `src/openharness/ui/runtime.py` |
| 执行循环层 | 真正的 agent loop、tool execution、continuation | `src/openharness/engine/` |
| 支撑子系统层 | prompts、memory、permissions、sandbox、tasks、swarm、MCP | 多个子目录 |

这个分层非常重要。它意味着你以后改功能时，不能只问“我要改哪个目录”，还要问：

- 这是入口层问题？
- 装配问题？
- loop 问题？
- 子系统边界问题？

---

## `oh` 和 `ohmo`：最容易误解的一组关系

### 误解版本

很多人第一次看仓库，会以为：

- `oh` 是一个项目；
- `ohmo` 是另一个项目；
- 两者只是恰好放在同一 repo。

### 更准确的理解

更准确的理解是：

- OpenHarness 是共享 runtime 平台；
- `oh` 是它的主 CLI 入口；
- `ohmo` 是在其上做了 workspace / prompt / session / gateway 定制的上层应用。

换句话说，`ohmo` 更像一个 **case study**：它展示了“如何基于共享 runtime 构建另一个产品形态”。

这也是为什么后面当你读到 `ohmo/runtime.py` 时，会发现它并没有重写一整套 engine 和 loop，而是在复用已有能力。

---

## 关键文件速览

| 文件 | 作用 | 为什么重要 |
| --- | --- | --- |
| `README.md` | 项目总介绍 | 定义项目对外承诺与 feature surface |
| `README.zh-CN.md` | 中文用户入口 | 适合理解中文语境下的功能描述 |
| `CLAUDE.md` | 架构导图 | 指出最关键入口和子系统边界 |
| `pyproject.toml` | package 与脚本入口 | 明确 `oh` / `openharness` / `ohmo` 的关系 |
| `ohmo/` | 上层应用 | 展示共享 runtime 如何被复用 |

---

## 相对上一章新增了什么

上一章 `s00` 重点回答“**该怎么读这个仓库**”。  
这一章开始回答“**这个仓库本质上是什么**”。

从现在开始，你应该能把 OpenHarness 看成：

- 不是一个单纯聊天 CLI；
- 不是一堆工具的杂糅；
- 而是一套围绕 agent 行为构建的运行时平台。

这层认识非常关键，因为下一章要开始进入真正的“系统总装厂”——`build_runtime()`。

---

## 常见误解

### 误解 1：OpenHarness 的核心就是模型接入

不对。模型接入只是其中一环。  
真正让它像一个 agent harness 的，是 tool-use、context/memory、permissions、tasks、swarm 等系统级能力。

### 误解 2：`ohmo` 只是另一个壳

也不准确。`ohmo` 是对共享 runtime 的一次“产品化复用”，因此非常值得当作架构案例学习。

### 误解 3：学这个仓库只要读 `src/openharness` 即可

不够。  
你至少还要结合：

- `frontend/terminal/`
- `ohmo/`
- `tests/`
- `scripts/`
- `assets/`

才能真正看到完整产品与工程结构。

---

## 试一试

### 练习 1：用你自己的话定义“Agent Harness”

不要照抄 README。尝试用一句中文说明：

- 模型做什么；
- Harness 做什么；
- OpenHarness 在这个分工里处于什么位置。

### 练习 2：回答 `oh` 与 `ohmo` 的关系

请尝试用两种视角回答：

1. 从 CLI 使用者视角；
2. 从仓库维护者视角。

### 练习 3：画一张你的仓库层次图

只用 4 层，不求细节，但要画出：

- 入口层
- runtime 装配层
- 执行循环层
- 子系统层

如果你能画出来，说明全局认知已经建立成功。

---

[目录](./README.md) | [上一章](./s00-overview-and-reading-map.md) | [下一章](./s02-cli-startup-and-runtime-assembly.md)
