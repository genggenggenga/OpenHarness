# s00 · Overview and Reading Map / 如何阅读这套文档

[目录](./README.md) | [下一章](./s01-what-is-openharness.md)

> 不要把 OpenHarness 当成“很多目录堆在一起”的仓库来读。  
> 把它当成一条从用户输入出发、逐步展开为 runtime、loop、tools、permissions、tasks 和 teams 的执行链来读。

---

## 本章要回答的问题

- 这套文档和 `README.md` 有什么区别？
- 初学者应该按什么顺序阅读源码？
- 为什么不能直接按目录从上到下机械浏览？
- 哪些文件是“高价值入口文件”？
- 不同目标（使用、贡献、改架构）对应的阅读路径有什么不同？

---

## 问题：为什么需要单独的学习文档集

`README.md` 和 `README.zh-CN.md` 的任务是告诉用户：

- 项目是什么；
- 怎么安装；
- 支持哪些 provider；
- 如何运行 `oh` 和 `ohmo`；
- 项目的 feature surface 大概有哪些。

但它们**不负责**系统讲清下面这些问题：

- runtime 的装配点在哪里；
- `QueryEngine` 与 `run_query(...)` 的分工；
- slash command、tool、skill、hook、plugin 的边界；
- 为什么 OpenHarness 要把 UI 做成 Python backend + React/Ink frontend；
- 后台任务、cron、subagent、team 到底如何衔接。

因此，这套文档的目标不是“重新写一个 README”，而是提供一套**源码学习路线图**。

---

## 先建立直觉：不要按目录树读，要按执行链读

很多人第一次学一个复杂仓库时，会自然地这样做：

1. 打开 `src/`；
2. 看到一堆子目录；
3. 从上往下随机点文件；
4. 很快发现信息量很大，但脑中没有主线。

OpenHarness 特别容易出现这种情况，因为它本身就是一个**平台型仓库**：

- 有共享 runtime；
- 有 CLI；
- 有 TUI；
- 有 tools；
- 有 prompt/context/memory；
- 有 tasks、swarm、cron；
- 还有 `ohmo` 这个上层应用。

如果你不先抓住主链路，所有子系统都会显得像“散点知识”。

### 推荐主链路

```text
用户输入
  ↓
CLI 或 React TUI
  ↓
ui/app.py 选择运行模式
  ↓
ui/runtime.py 组装 RuntimeBundle
  ↓
QueryEngine 持有会话状态
  ↓
run_query(...) 执行底层 tool-aware loop
  ↓
需要时调用 tools / commands / hooks / permissions / tasks / swarm
```

你可以把这条链看成全文档的骨架。后面所有章节，其实都只是这条骨架上的不同关节和器官。

---

## 解决方案：先按主链路建立骨架，再用仓库地图和阅读路径补足细节

这一章给出的解决方法其实很简单：

```text
先抓主链路
  ↓
再看仓库地图
  ↓
再按目标选择阅读路径
```

这样做的好处是：

- 你会先知道系统是怎么跑起来的；
- 再知道每个目录为什么存在；
- 最后才进入不同子系统的专项阅读。

这比“逐目录扫文件”更接近真实维护者理解仓库的方式。

---

## OpenHarness 仓库地图：哪些目录是第一层重要概念

```text
src/openharness/
├── cli.py            # 命令行入口
├── ui/               # runtime、backend host、react launcher
├── engine/           # QueryEngine + run_query
├── prompts/          # system prompt/context assembly
├── tools/            # model-callable tools
├── commands/         # slash commands
├── permissions/      # 权限模式与判定
├── sandbox/          # 文件边界和沙箱后端
├── memory/           # durable memory 管理
├── tasks/            # 后台任务与 worker
├── swarm/            # 多 agent / team / mailbox / worktree
└── services/         # cron、session memory、compaction 等服务层逻辑
```

### 这张地图真正想告诉你什么

不是“目录名翻译”。而是这几个判断：

- `ui/` 并不只是“界面”；它其实还是 runtime 的装配中心。
- `engine/` 才是 agent 行为循环真正发生的地方。
- `prompts/` 和 `memory/` 不是外围知识库，而是直接影响模型行为的上下文系统。
- `tools/` 与 `commands/` 分别对应两类完全不同的入口：模型调用 vs 用户输入。
- `tasks/`、`swarm/`、`services/cron*` 共同构成了“超出单轮会话”的工作流能力。

---

## 最小高价值阅读集合

如果你今天只想投入 30–45 分钟，建议精读以下文件：

| 文件 | 角色 | 为什么先读 |
| --- | --- | --- |
| `README.md` | 项目承诺 | 知道仓库对外宣称自己是什么 |
| `CLAUDE.md` | 维护者地图 | 直接告诉你主要入口和子系统 |
| `src/openharness/cli.py` | CLI 入口 | 理解用户命令如何进入系统 |
| `src/openharness/ui/app.py` | 运行模式分发 | 看懂 REPL / backend-only / task worker |
| `src/openharness/ui/runtime.py` | runtime 装配中心 | 看懂 settings、MCP、tools、hooks、engine 如何汇合 |
| `src/openharness/engine/query_engine.py` | 会话控制层 | 理解消息历史、system prompt、session memory |
| `src/openharness/engine/query.py` | 底层 query loop | 真正的 tool-aware agent loop |
| `src/openharness/prompts/context.py` | prompt 叠加层 | 看懂 memory、skills、`CLAUDE.md` 为什么能影响模型 |
| `src/openharness/tools/__init__.py` | 工具总表 | 快速了解产品能力边界 |
| `src/openharness/commands/registry.py` | slash commands 总表 | 快速了解用户显式控制面 |

---

## 不同学习目标，对应不同阅读顺序

### 目标 A：我只是想理解“它怎么跑起来”

按这个顺序：

1. `README.md`
2. `CLAUDE.md`
3. `src/openharness/cli.py`
4. `src/openharness/ui/app.py`
5. `src/openharness/ui/runtime.py`
6. `src/openharness/engine/query_engine.py`
7. `src/openharness/engine/query.py`

### 目标 B：我想理解模型为什么会表现成这样

按这个顺序：

1. `src/openharness/prompts/system_prompt.py`
2. `src/openharness/prompts/context.py`
3. `src/openharness/memory/manager.py`
4. `src/openharness/engine/query_engine.py`
5. `src/openharness/engine/query.py`

### 目标 C：我想改工具 / 命令 / 扩展机制

按这个顺序：

1. `src/openharness/tools/base.py`
2. `src/openharness/tools/__init__.py`
3. `src/openharness/commands/registry.py`
4. `src/openharness/skills/loader.py`
5. `src/openharness/hooks/executor.py`

### 目标 D：我想搞清后台任务与 multi-agent

按这个顺序：

1. `src/openharness/tasks/manager.py`
2. `src/openharness/services/cron_scheduler.py`
3. `src/openharness/tools/agent_tool.py`
4. `src/openharness/swarm/team_lifecycle.py`
5. 对应 tests 与 scripts

---

## 本文档集本身的章节依赖关系

```text
s00 先告诉你怎么读
  ↓
s01 先建立 OpenHarness 是什么
  ↓
s02 解释 CLI 如何启动并装配 runtime
  ↓
s03 解释 runtime 如何执行 agent loop
  ↓
s04 / s05 / s06 / s07 解释 loop 依赖的关键边界
     ├─ prompt/context/memory
     ├─ tools
     ├─ commands/skills/hooks/plugins
     └─ permissions/sandbox
  ↓
s08 解释 UI 分层
  ↓
s09 / s10 / s11 解释超出单轮会话的工作流能力
     ├─ tasks
     ├─ cron
     └─ swarm/team/subagent
  ↓
s12 解释 ohmo 如何复用共享 runtime
  ↓
s13 / s14 给出测试地图与 contributor 路线
```

这也是为什么我们没有把文档按目录拆成“engine 篇、ui 篇、tools 篇、prompts 篇”就结束：

- 真正好学的顺序，是**从流程开始**；
- 真正可维护的组织，是**从主线扩展到边界**。

---

## 关键文件速览

| 文件 | 角色 | 为什么在阅读地图里重要 |
| --- | --- | --- |
| `README.md` | 用户入口 | 告诉你项目对外如何定义自己 |
| `CLAUDE.md` | 维护者导航 | 帮你快速定位主入口和子系统 |
| `src/openharness/cli.py` | CLI 入口 | 帮你理解用户命令如何进入系统 |
| `src/openharness/ui/app.py` | 运行模式分发 | 帮你区分 REPL、backend-only、task worker |
| `src/openharness/ui/runtime.py` | runtime 装配中心 | 帮你看清 settings、hooks、tools、engine 如何汇合 |
| `src/openharness/engine/query_engine.py` | 会话控制层 | 帮你理解 session 级状态由谁持有 |
| `src/openharness/engine/query.py` | 底层执行循环 | 帮你理解 tool-aware loop 真正在哪里发生 |
| `src/openharness/prompts/context.py` | prompt 叠加层 | 帮你理解规则、记忆和技能如何进入模型上下文 |
| `src/openharness/tools/__init__.py` | 工具总表 | 帮你快速认识产品能力边界 |
| `src/openharness/commands/registry.py` | 命令总表 | 帮你理解用户显式控制面 |

---

## 常见误解

### 误解 1：先把整个 `src/openharness` 每个目录都扫一遍再说

这样做通常信息太多、主线太弱。  
更有效的方式是：先读入口和主循环，再回头读子系统。

### 误解 2：README 足够解释架构

README 负责项目对外叙述。  
源码学习需要 `CLAUDE.md`、runtime 文件、engine 文件和测试文件共同配合。

### 误解 3：先学所有工具，再学 loop

顺序反了。  
你应该先理解 tool 是在什么循环里被调用、怎样被权限与 hook 包裹，然后再去学每个工具的细节。

---

## 试一试

### 练习 1：画出你自己的最小调用链

只基于下面 4 个文件，写出一版 6–8 步的调用链：

- `src/openharness/cli.py`
- `src/openharness/ui/app.py`
- `src/openharness/ui/runtime.py`
- `src/openharness/engine/query.py`

目标不是精确到每个辅助函数，而是画出“用户输入如何变成一次 tool-aware 执行”的主线。

### 练习 2：找出“装配点”和“执行点”的区别

回答两个问题：

- 哪个文件更像“系统总装厂”？
- 哪个文件更像“真正干活的引擎循环”？

### 练习 3：带着问题进入下一章

在进入下一章之前，尝试先回答：

- OpenHarness 和 `ohmo` 到底是“一个项目里的两个命令”，还是“平台与上层应用”的关系？

下一章会用更大的全局视角回答这个问题。

---

[目录](./README.md) | [下一章](./s01-what-is-openharness.md)
