# s02 · CLI Startup and Runtime Assembly / CLI 启动与运行时装配

[目录](./README.md) | [上一章](./s01-what-is-openharness.md) | [下一章](./s03-agent-loop-and-query-engine.md)

> 如果你只能精读一个实现文件，请优先读 `src/openharness/ui/runtime.py`。  
> 它是 OpenHarness 的“系统总装厂”：settings、provider、MCP、tools、hooks、prompt、engine 都在这里汇合。

<p align="center">
  <img src="../../assets/landing.png" alt="OpenHarness Landing" width="760">
</p>

---

## 本章要回答的问题

- `oh` 命令真正从哪里开始？
- CLI 选择了哪种运行模式？
- `run_repl(...)`、`run_task_worker(...)`、backend-only 分别是什么？
- `build_runtime()` 到底装配了哪些对象？
- `RuntimeBundle` 为什么是理解整个仓库的关键？
- session start / session end 又是怎样处理的？

---

## 问题：为什么 runtime 装配是第一个必须啃下来的地方

一个复杂 agent 系统的很多行为都不是“写在一个业务函数里”的，而是来自一系列对象的组合：

- 当前 settings 是什么；
- 使用哪个 provider / model；
- tools 有哪些；
- 有没有 plugin 额外注册工具；
- MCP server 是否连接成功；
- system prompt 最终长什么样；
- QueryEngine 用什么参数初始化；
- session 是否要恢复；
- sandbox 是否开启。

如果你不先理解这些能力是在哪里被装配起来的，后面读到任何子系统时都会不知道“它到底什么时候生效”。

---

## 先建立直觉：入口不止一个，运行模式也不止一种

先看最关键的调用链：

```text
python -m openharness / oh
  ↓
src/openharness/cli.py
  ↓
根据参数选择模式
  ├─ run_repl(...)           # 默认交互模式
  ├─ run_print_mode(...)     # 非交互一次性输出
  └─ run_task_worker(...)    # 后台 agent worker
```

这里有两个容易忽略的事实：

1. OpenHarness 不是只有“终端交互聊天”一种运行模式；
2. 后台 worker 模式在架构上是正式存在的，而不是临时绕出来的子流程。

---

## 解决方案：把 mode selection 与 runtime assembly 分层处理

### 1. `cli.py` 负责入口与模式选择

`src/openharness/cli.py` 是主 CLI 入口。  
它的职责不是直接执行业务逻辑，而是：

- 解析命令行参数；
- 区分是交互模式还是 print mode；
- 判断是否进入 backend-only 或 task-worker 场景；
- 把参数传给 UI/runtime 层。

这是一种很健康的边界：CLI 层负责“**用户想怎么进入系统**”，而不是“**系统内部如何工作**”。

### 2. `ui/app.py` 负责把 mode 翻译成运行方式

`src/openharness/ui/app.py` 里最重要的两个函数是：

- `run_repl(...)`
- `run_task_worker(...)`

它们承担的是“运行模式分发器”的职责。

#### `run_repl(...)`

`run_repl(...)` 不是简单的 REPL shell。它会根据条件走两条路：

- `backend_only=True` 时，进入结构化 backend host；
- 否则，启动默认的 React TUI。

#### `run_task_worker(...)`

这个函数非常关键，因为它说明 OpenHarness 把后台 agent worker 当作正式运行模式：

- 不走 React TUI；
- 采用 headless 方式；
- 使用 stdin 驱动输入；
- 适合被 task manager 或 swarm backend 启动。

这对理解后面的 tasks / subagents 非常重要。

---

## 工作原理：`build_runtime()` 如何把系统装起来

### 核心调用链

```text
cli.py
  ↓
ui/app.py
  ↓
build_runtime(...)
  ↓
RuntimeBundle
  ↓
start_runtime(...)
  ↓
handle_line(...)
  ↓
close_runtime(...)
```

### `build_runtime()` 的地位

`src/openharness/ui/runtime.py:246` 定义了 `build_runtime(...)`。  
如果要用一句话概括它：

> `build_runtime(...)` 负责把“当前这次会话需要的全部关键对象”装配成一个可运行的 runtime bundle。

### 这个函数装配了什么

根据 `src/openharness/ui/runtime.py` 的实现，你可以把它的工作拆成几步：

#### 第一步：解析 settings 和 CLI overrides

- 从磁盘加载 settings
- 合并本次 CLI 传入的 override
- 确定 cwd
- 规范化 extra skill dirs / plugin roots

这一步的意义是：让“当前会话的有效配置”变成一个清晰对象，而不是分散在 environment、config file、CLI flag 三处各自生效。

#### 第二步：加载 plugins

`build_runtime()` 会先加载当前工作树可见的 plugins。  
这很重要，因为 plugin 不只是“后面可选地使用”，而是可能直接参与 tool 和 command 的注册。

#### 第三步：解析 API client

如果调用者没有直接传入 `api_client`，runtime 会根据 settings 自动选择对应的 client，例如：

- Anthropic client
- OpenAI-compatible client
- Codex client
- Copilot client

也就是说，provider / model / auth 不是 CLI 每次手写 if/else 的杂乱逻辑，而是在 runtime 装配期统一解决。

#### 第四步：连接 MCP manager

`McpClientManager` 会按配置尝试连接 MCP servers。  
这意味着 MCP 不是“用到时再临时发现”，而是运行时对象的一部分。

#### 第五步：创建 ToolRegistry，并注册 plugin tools

runtime 会先调用 `create_default_tool_registry(...)` 注册内置 tools，然后再把 plugin 提供的 tools 追加进去。

这一步非常关键，它告诉你：**OpenHarness 的工具面是运行时组装出来的，而不是硬编码为固定列表。**

#### 第六步：构造 AppState

AppState 保存 UI 和 runtime 都关心的动态状态，例如：

- model
- permission mode
- theme
- cwd
- provider
- auth status
- fast mode
- effort / passes
- MCP 连接数量

所以它不是“界面状态”那么简单，而是会话可视化状态的一种统一投影。

#### 第七步：构造 HookExecutor

runtime 会基于当前 settings + plugins 的 hook registry 构造 `HookExecutor`。  
这让后面的 session start / tool execution / session end 都能被统一拦截。

#### 第八步：构造最终 system prompt

`build_runtime_system_prompt(...)` 会把：

- base system prompt
- reasoning settings
- skills section
- delegation section
- `CLAUDE.md`
- local rules
- issue / PR / repo context
- project memory
- relevant memories

全部叠加成最终的 system prompt。

这一步让 prompt/context/memory 变成 runtime 的一等组成部分。

#### 第九步：创建 `QueryEngine`

最后，runtime 用上面准备好的所有对象来初始化 `QueryEngine`：

- api client
- tool registry
- permission checker
- cwd
- model
- system prompt
- max tokens
- compact / context window settings
- hook executor
- tool metadata
- settings

也就是说，`QueryEngine` 并不是凭空创建的，而是 runtime 装配链的结果。

#### 第十步：必要时启动 Docker sandbox / 恢复 session

如果 sandbox 配置启用，runtime 会启动 Docker sandbox；如果传入了 restore messages，则会恢复对话历史。

这再次说明：runtime 并不是“每次从零开始的一次调用”，它天生就支持**恢复与延续**。

---

## `RuntimeBundle`：为什么它值得你特别关注

在 `src/openharness/ui/runtime.py` 顶部，`RuntimeBundle` 是一个 dataclass。  
它把一场交互会话需要的关键对象集中收拢起来，例如：

- `api_client`
- `cwd`
- `mcp_manager`
- `tool_registry`
- `app_state`
- `hook_executor`
- `engine`
- `commands`
- `session_id`
- `session_backend`

### 为什么它重要

因为它代表了 OpenHarness 的一个重要设计取向：

- 不把会话关键对象散落在不可见的全局状态里；
- 而是显式地构造成一个 bundle，在 runtime 生命周期里传递和使用。

这让下面这些事情变得更容易：

- 测试
- session 恢复
- backend host 集成
- task worker 模式复用
- app state 同步
- runtime refresh

---

## Session lifecycle：start / handle / close

### `start_runtime(...)`

它负责触发 session start hooks。  
也就是说，OpenHarness 把“会话开始”建模为一个明确的生命周期事件。

### `handle_line(...)`

虽然本章不展开所有细节，但你可以先记住：

- 它负责处理一行用户输入；
- 它会区分 slash command 与普通 prompt；
- 在真正提交给 engine 前，还可能刷新 system prompt 和 app state。

### `close_runtime(...)`

关闭时，runtime 会：

- 停止 sandbox
- 进行个性化 / 本地规则提取的 best-effort 更新
- 关闭 MCP manager
- 触发 session end hooks

这说明 session end 并不是“进程结束了就算完事”，而是一个有清理和收尾责任的阶段。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/cli.py` | CLI 入口 | 用户如何进入系统？ |
| `src/openharness/ui/app.py` | 运行模式分发 | REPL / backend-only / task-worker 如何区分？ |
| `src/openharness/ui/runtime.py` | runtime 装配中心 | settings、tools、hooks、prompt、engine 如何汇合？ |
| `src/openharness/tools/__init__.py` | 工具注册中心 | runtime 最终暴露了哪些工具？ |
| `src/openharness/prompts/context.py` | prompt 拼装层 | 为什么模型会“知道”项目上下文？ |

---

## 相对上一章新增了什么

上一章 `s01` 主要回答“OpenHarness 是什么”。  
这一章开始回答“它是**怎么被装起来**的”。

也就是说，你现在的理解已经从项目定位进入了**执行主线**：

- 有入口；
- 有模式分发；
- 有 runtime 装配中心；
- 有 lifecycle。

下一章就会进入真正的 agent loop：这些被装起来的对象，是如何协作完成一次 tool-aware 执行的。

---

## 常见误解

### 误解 1：CLI 就是系统核心

CLI 只是入口。  
真正的系统总装厂在 `ui/runtime.py`。

### 误解 2：TUI 和 backend 是同一层代码

不是。  
React TUI、backend host、task worker 都是不同模式下对共享 runtime 的使用方式。

### 误解 3：`build_runtime()` 只是初始化配置

远不止如此。  
它实际装配了 provider、MCP、tools、hooks、prompt、engine、session 恢复、sandbox 等一整套运行对象。

---

## 试一试

### 练习 1：从 `oh` 跟踪到 `build_runtime()`

请自己画出一条 5–8 步的调用链，至少包含：

- `cli.py`
- `ui/app.py`
- `ui/runtime.py`

### 练习 2：列出 `build_runtime()` 初始化的 8 个对象

不要求一字不差，但要尽量覆盖不同层次，例如：

- settings
- mcp manager
- tool registry
- app state
- hook executor
- system prompt
- query engine
- sandbox

### 练习 3：思考一个问题

为什么 OpenHarness 不直接把 `QueryEngine` 暴露给 CLI，而要先经过 `build_runtime()` 这层装配？

如果你能回答这个问题，就说明你已经理解了“平台型 runtime”和“单函数调用”之间的区别。

---

[目录](./README.md) | [上一章](./s01-what-is-openharness.md) | [下一章](./s03-agent-loop-and-query-engine.md)
