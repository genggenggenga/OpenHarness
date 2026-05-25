# OpenHarness 中文学习文档 / OpenHarness Docs in Chinese

> 面向源码阅读者、贡献者与系统设计学习者的章节化学习文档。  
> 这不是 README 的重复翻译，而是一套按章节组织的“学仓库”教程。

<p align="center">
  <img src="../../assets/logo.png" alt="OpenHarness" width="64">
  &nbsp;&nbsp;
  <img src="../../assets/ohmo.png" alt="ohmo" width="64">
</p>

---

## 这套文档适合谁

如果你希望回答下面这些问题，这套文档就是为你准备的：

- `oh` 从哪里启动，真正的 runtime 又在哪里装配？
- `QueryEngine` 和 `run_query(...)` 分别负责什么？
- tool、command、skill、hook、plugin 到底怎么区分？
- OpenHarness 如何处理 prompt、context、memory、permissions、tasks 和 swarm？
- `ohmo` 为什么不是一套独立重写的系统？
- 如果我要修改某类功能，应该先读哪些文件、跑哪些测试？

这套文档假设你愿意：

- 阅读 Python 与少量 TypeScript/React 代码；
- 接受“先建立主链路，再扩展子系统”的学习方式；
- 把测试和脚本当成理解设计意图的重要入口。

---

## 你会看到怎样的文档风格

这套文档刻意采用“**章节化、教程化、可导航**”的组织方式：

- 每章是一个**独立 Markdown 文件**；
- 每章都有统一结构：问题、解决方案、工作原理、关键文件、练习；
- 每章都有**上一章 / 目录 / 下一章**导航；
- 除了文字，还会大量使用：
  - 现有仓库图片与 GIF
  - ASCII 图
  - 表格
  - 小段代码片段
  - 调用链 / 状态流讲解

因此，这套文档更像一门“OpenHarness 源码导读课程”，而不是传统 API 手册。

---

## 推荐阅读路径

### 路径 A：30 分钟快速建立全局图景

1. [s00：如何阅读这套文档](./s00-overview-and-reading-map.md)
2. [s01：OpenHarness 是什么](./s01-what-is-openharness.md)
3. [s02：CLI 启动与 runtime 装配](./s02-cli-startup-and-runtime-assembly.md)
4. [s03：Agent Loop 与 QueryEngine](./s03-agent-loop-and-query-engine.md)

适合：第一次接触仓库，想快速建立主干心智模型。

### 路径 B：准备动手贡献代码

1. [s02：CLI 启动与 runtime 装配](./s02-cli-startup-and-runtime-assembly.md)
2. [s03：Agent Loop 与 QueryEngine](./s03-agent-loop-and-query-engine.md)
3. [s05：Tools 与 Tool Registry](./s05-tools-and-tool-registry.md)
4. [s06：Commands、Skills、Hooks、Plugins](./s06-commands-skills-hooks-and-plugins.md)
5. [s07：Permissions 与 Sandbox](./s07-permissions-and-sandbox.md)
6. [s13：Tests、Scripts 与学习路径](./s13-tests-scripts-and-how-to-learn-the-repo.md)
7. [s14：Contributor 路线与练习](./s14-contributor-roadmap-and-practical-exercises.md)

适合：已经准备开始提 PR 或定位 bug。

### 路径 C：想搞清多 Agent、后台任务和调度

1. [s09：Tasks 与后台 Worker](./s09-tasks-and-background-workers.md)
2. [s10：Cron 与定时执行](./s10-cron-and-scheduled-execution.md)
3. [s11：Swarm、多子代理与团队协作](./s11-swarm-subagents-and-teamwork.md)
4. [s12：ohmo：构建在 OpenHarness 之上的个人代理应用](./s12-ohmo-as-an-app-on-top.md)

适合：对“agent 不只是一轮问答”这件事感兴趣。

---

## All Chapters / 全章节总览

| Chapter | Topic | Key Concepts |
| --- | --- | --- |
| s00 | Overview and Reading Map | 学习顺序 / 仓库地图 / 如何阅读源码 |
| s01 | What is OpenHarness | harness / `oh` / `ohmo` / 平台型仓库 |
| s02 | CLI Startup and Runtime Assembly | `cli.py` / `ui/app.py` / `build_runtime()` / lifecycle |
| s03 | Agent Loop and Query Engine | `QueryEngine` / `run_query(...)` / `_execute_tool_call(...)` / continuation |
| s04 | Prompt, Context, and Memory | system prompt / `CLAUDE.md` / relevant memory / session memory |
| s05 | Tools and Tool Registry | `BaseTool` / `ToolRegistry` / built-ins / MCP adapters |
| s06 | Commands, Skills, Hooks, and Plugins | slash command / `skill` tool / hook lifecycle / plugin extension |
| s07 | Permissions and Sandbox | `PermissionChecker` / confirmation / sensitive paths / sandbox boundary |
| s08 | React TUI and Backend Host | React/Ink / backend host / protocol / backend-only mode |
| s09 | Tasks and Background Workers | `BackgroundTaskManager` / shell task / agent task / worker stdin |
| s10 | Cron and Scheduled Execution | scheduler / tick loop / history / pid / notification |
| s11 | Swarm, Subagents, and Teamwork | `agent` tool / team lifecycle / team metadata / worktree-aware collaboration |
| s12 | ohmo as an App on Top | runtime reuse / workspace / custom prompt / personal memory |
| s13 | Tests, Scripts, and Learning by Behavior | test map / scripts map / from behavior back to code |
| s14 | Contributor Roadmap and Exercises | 修改某类功能先看哪里 / 练习 / 本地验证 |

---

## 仓库地图：先看哪几个目录

```text
OpenHarness/
├── README.md / README.zh-CN.md   # 用户视角：项目是什么、怎么安装、怎么运行
├── CLAUDE.md                     # 维护者视角：仓库结构和重要入口
├── src/openharness/              # 共享 runtime 主体
│   ├── cli.py                    # CLI 入口
│   ├── ui/                       # runtime、backend host、react launcher
│   ├── engine/                   # QueryEngine 与底层 query loop
│   ├── prompts/                  # system prompt / context assembly
│   ├── tools/                    # 内置工具与 MCP 适配
│   ├── commands/                 # slash commands
│   ├── permissions/              # 权限判定
│   ├── sandbox/                  # 沙箱边界
│   ├── tasks/                    # 后台任务
│   ├── swarm/                    # multi-agent / team / worktree
│   └── memory/                   # durable memory / MEMORY.md 管理
├── frontend/terminal/            # React/Ink 终端前端
├── ohmo/                         # 复用 OpenHarness runtime 的上层应用
├── tests/                        # 测试：最好的设计意图索引之一
├── scripts/                      # 可运行样例和集成验证脚本
└── assets/                       # 可复用图片/GIF
```

---

## 阅读这套文档时，建议始终记住的主线

```text
用户输入
  ↓
CLI / TUI
  ↓
build_runtime()
  ↓
QueryEngine
  ↓
run_query()
  ↓
需要工具吗？
  ├─ 不需要 → 直接得到最终回答
  └─ 需要    → 权限检查 → Hook → Tool 执行 → ToolResult 回灌 → 下一轮
```

如果你记住了这条主线，后面的大多数子系统都能自然挂到正确位置上。

---

## 先从哪几个文件开始读

如果你今天只想读最少但最关键的一组文件，请按这个顺序：

1. `README.md`
2. `CLAUDE.md`
3. `src/openharness/cli.py`
4. `src/openharness/ui/app.py`
5. `src/openharness/ui/runtime.py`
6. `src/openharness/engine/query_engine.py`
7. `src/openharness/engine/query.py`
8. `src/openharness/prompts/context.py`
9. `src/openharness/tools/__init__.py`
10. `src/openharness/commands/registry.py`

这是因为这 10 个文件能帮你先建立“**怎么跑起来**”和“**运行中有哪些边界**”这两个核心认知。

---

## 下一步

- 如果你是第一次接触本仓库，请从 [s00：如何阅读这套文档](./s00-overview-and-reading-map.md) 开始。
- 如果你已经知道项目大概用途，直接进入 [s01：OpenHarness 是什么](./s01-what-is-openharness.md)。

[开始阅读 s00 →](./s00-overview-and-reading-map.md)
