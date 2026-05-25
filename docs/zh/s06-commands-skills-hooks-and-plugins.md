# s06 · Commands, Skills, Hooks, and Plugins / Commands、Skills、Hooks 与 Plugins

[目录](./README.md) | [上一章](./s05-tools-and-tool-registry.md) | [下一章](./s07-permissions-and-sandbox.md)

> OpenHarness 不只有一条“模型调用工具”的控制面。  
> slash command、skill、hook、plugin 分别服务于不同入口：用户显式控制、模型加载能力、生命周期拦截、以及运行时扩展。

<p align="center">
  <img src="../../assets/scene-governance.png" alt="OpenHarness Commands Skills Hooks and Plugins" width="760">
</p>

---

## 本章要回答的问题

- slash command、tool、skill、hook、plugin 分别是什么，边界在哪里？
- `CommandRegistry` 为什么属于“用户控制面”，而不是模型工具面？
- skill 为什么既能被 `/skill-name` 触发，也能通过 `skill` tool 被模型加载？
- hook 为什么不等于 plugin，plugin 为什么又能贡献 hook？
- plugin 到底能扩展哪些面：commands、skills、agents、tools、hooks、MCP？
- 为什么说这些系统看起来相近，但在执行链上处于完全不同的位置？

---

## 问题：为什么 agent harness 不能只有 tools

上一章我们已经建立了一个很强的直觉：

```text
tool = 模型的动作接口
```

但如果整个 OpenHarness 只有 tools，这个系统就会立刻遇到几个问题：

- 用户如何显式控制会话，而不经过模型自己决定？
- 模型如何按需加载一段较长的方法论说明，而不把所有技能全文塞进 prompt？
- runtime 如何在 session start、tool use、session end 这些生命周期节点插入校验逻辑？
- 第三方扩展如何不直接修改核心仓库，就向系统注入新能力？

也就是说，tools 解决的是：

```text
模型要“做事”时怎么办
```

但系统还需要另外三类能力：

```text
用户要显式发指令怎么办       → commands
模型要按需拿方法说明怎么办     → skills
runtime 要被扩展或被拦截怎么办 → hooks / plugins
```

这就是本章要补上的边界层。

---

## 先建立直觉：四类机制分别站在不同入口上

先不要急着钻源码，先建立一个全局图：

```text
用户输入 `/something`
  ↓
CommandRegistry 解析 slash command

模型需要某种方法论
  ↓
skill tool / skill slash command 加载 skill 内容

runtime 到达某个生命周期事件
  ↓
HookExecutor 执行匹配 hook

仓库或用户想扩展系统
  ↓
plugin 提供 commands / skills / hooks / tools / agents / MCP
```

所以这四类机制虽然都在“扩展能力”，但扩展的入口完全不同：

| 机制 | 主要触发者 | 主要作用 |
| --- | --- | --- |
| Command | 用户 | 显式控制会话或 runtime |
| Skill | 模型或用户 | 注入一段可复用的方法/说明 |
| Hook | runtime 生命周期 | 拦截、校验、通知 |
| Plugin | 扩展作者 / 仓库配置 | 向系统注入新 commands / skills / hooks / tools 等 |

如果把它们混成一类，你后面读代码会非常容易迷路。

---

## 解决方案：把“控制面”“方法面”“拦截面”“扩展面”拆开

OpenHarness 的一个重要设计就是：

> 不把所有扩展都塞成同一种接口，而是按触发方式拆成多个系统。

它们大致可以这样理解：

### 1. Commands：用户控制面

- 由用户手动输入 `/help`、`/memory`、`/skills`、`/provider` 等触发；
- 直接由 command handler 处理；
- 返回 `CommandResult`，决定是否退出、清屏、刷新 runtime、继续 pending turn 等。

### 2. Skills：可复用的方法说明面

- 可以由模型通过 `skill` tool 加载；
- 也可以由用户直接 `/skill-name` 调用；
- 本质上是一段结构化 markdown 内容，不是直接执行代码。

### 3. Hooks：生命周期拦截面

- 在 session start / end、tool use 前后、compact 前后等时机触发；
- 可以执行 shell、HTTP、prompt-based validation，甚至 agent-like 校验；
- 结果可能只是记录信息，也可能阻断后续动作。

### 4. Plugins：统一扩展打包面

- 从磁盘发现并加载；
- 可以一次性贡献 skills、commands、agents、tools、hooks、MCP servers；
- 让扩展不必直接改核心仓库。

这种拆分看起来增加了概念数量，但实际上大幅降低了系统混乱度。

---

## Commands：用户显式控制会话的入口

### `CommandRegistry` 做什么

`src/openharness/commands/registry.py:165` 定义了 `CommandRegistry`。  
它主要负责：

- `register(...)`：注册 slash command；
- `lookup(raw_input)`：把 `/command args` 解析成 handler + args；
- `help_text()`：生成命令帮助；
- `list_commands()`：列出已注册命令。

这说明 slash command 的核心不是“某些特殊 prompt 文案”，而是一个真正独立的分发器。

### `SlashCommand` 和 `CommandResult`

这一文件里另外两个关键数据结构是：

- `SlashCommand`：命令定义，包含 `name`、`description`、`handler`、aliases 等；
- `CommandResult`：命令执行结果，包含：
  - `message`
  - `should_exit`
  - `clear_screen`
  - `replay_messages`
  - `continue_pending`
  - `refresh_runtime`
  - `submit_prompt`
  - `submit_model`

这很重要，因为它说明 command handler 不只是“返回一段字符串”，而是能直接改变 session 控制流。

### 为什么 commands 不是 tools

这点一定要分清：

```text
/tool 是模型调用的动作
/command 是用户显式输入的控制指令
```

例如：

- `/help`、`/summary`、`/compact`、`/model`、`/provider` 更像对当前会话的管理；
- 它们不是由模型在 assistant message 里发出 `tool_use` 来触发；
- 它们是在用户输入被送入 QueryEngine 之前就被处理的另一条路径。

所以当一个行为是“用户输入 `/xxx` 之后发生的”，你应该先去看 command registry，而不是 tool registry。

---

## `create_default_command_registry(...)`：slash command 面是怎么组装的

`src/openharness/commands/registry.py:445` 的 `create_default_command_registry(...)` 是内置命令的装配入口。

这个函数会注册大量默认命令，例如：

- `/help`
- `/clear`
- `/status`
- `/context`
- `/summary`
- `/compact`
- `/memory`
- `/session`
- `/skills`
- `/plugin`
- `/permissions`
- `/plan`
- `/model`
- `/provider`
- `/theme`
- `/doctor`

这些命令共同构成了“用户控制面”。

### 命令为什么能刷新 runtime

有些命令并不只是打印状态，而是会真正影响运行状态，例如：

- `/permissions`
- `/plan`
- `/provider`
- `/model`
- `/effort`
- `/passes`

这类命令的 handler 往往会：

- 修改 settings；
- 更新 engine 内部状态；
- 必要时返回 `refresh_runtime=True`；
- 重新构建 prompt 或 permission checker。

所以 command 系统并不是“外围 UI 小菜单”，而是 runtime 的显式控制界面。

---

## Skills：不是代码执行，而是“按需加载的方法说明”

很多人第一次接触 skill，会误以为：

```text
skill = 比 tool 更高级的可执行插件
```

这并不准确。

在 OpenHarness 里，skill 的核心更像：

> 一段可复用的 markdown 指南，供模型或用户在特定任务中按需加载。

### `SkillRegistry`

`src/openharness/skills/registry.py:8` 定义了 `SkillRegistry`。  
它做的事情很简单：

- `register(skill)`：按名称、command_name、display_name、aliases 建索引；
- `get(name)`：按名字取 skill；
- `list_skills()`：返回去重后的技能列表。

这说明 skill 的核心不是执行逻辑，而是一个被统一索引的内容仓库。

### `load_skill_registry(...)`：skill 从哪里来

`src/openharness/skills/loader.py:42` 的 `load_skill_registry(...)` 会加载多层来源：

- bundled skills
- user skills
- extra skill dirs
- project skills
- plugin-contributed skills

而且 project skill 是否允许加载，还受 settings 控制。  
这说明 skill surface 跟 prompt / plugin 一样，也是 runtime 组装出来的，而不是写死的。

### skill 的目录发现逻辑

在 `src/openharness/skills/loader.py` 中，你能看到这些关键点：

- 用户级目录：OpenHarness config 目录和兼容目录；
- 项目级目录：`.openharness/skills`、`.agents/skills`、`.claude/skills` 等；
- 会从 `cwd` 向上发现、按“由浅到深”顺序加载；
- 后加载的更具体目录可以覆盖更宽泛的定义。

这意味着 skill 体系本身就是分层可覆盖的。

---

## skill 为什么既能被 `/xxx` 调用，也能被 `skill` tool 调用

这是 OpenHarness 很容易让人混淆、但其实设计很漂亮的一点。

### 路径 1：模型通过 `skill` tool 加载

`src/openharness/tools/skill_tool.py:17` 定义了 `SkillTool`。

它做的事情是：

- 调 `load_skill_registry(...)`；
- 根据名字取 skill；
- 如果这个 skill 禁止模型调用，则报错；
- 否则返回 skill 的 markdown 内容。

也就是说，模型并不是“执行一个 skill”，而是“把 skill 内容读进当前上下文，再按其中方法工作”。

### 路径 2：用户通过 `/skill-name` 直接调用

`src/openharness/commands/registry.py:398` 的 `lookup_skill_slash_command(...)` 说明了另一条路：

- 用户输入 `/something`；
- command registry 先查普通命令；
- 如果没命中，再尝试把它解析成 user-invocable skill slash command；
- 找到后，构造一个 `SlashCommand`，其 handler 会把 skill 内容转成 `submit_prompt`。

换句话说，用户直接 `/some-skill`，本质上也是把那段 skill 内容当成 prompt 注入会话，只是入口不同。

### 为什么这种双入口有价值

这样设计后，同一份 skill 内容可以同时服务两类场景：

- **模型主动需要方法论时**：用 `skill` tool；
- **用户明确指定工作流时**：直接 `/skill-name`。

所以 skill 的复用性非常高，而不需要为“用户调用”和“模型调用”写两套内容。

---

## Hooks：生命周期上的拦截器，而不是用户入口

如果说 commands 面向用户、skills 面向方法复用，那么 hooks 面向的是另一件事：

> 在 runtime 的关键生命周期节点插入约束、校验或通知。

### `HookEvent`：有哪些可拦截事件

`src/openharness/hooks/events.py:8` 定义了 `HookEvent` 枚举，包含：

- `SESSION_START`
- `SESSION_END`
- `PRE_COMPACT`
- `POST_COMPACT`
- `PRE_TOOL_USE`
- `POST_TOOL_USE`
- `USER_PROMPT_SUBMIT`
- `NOTIFICATION`
- `STOP`
- `SUBAGENT_STOP`

这张表本身就很说明问题：hook 不是业务功能，而是 runtime lifecycle surface。

### `HookExecutor`：真正执行 hook 的地方

`src/openharness/hooks/executor.py:41` 的 `HookExecutor` 是 hook 运行引擎。

它的主方法是：

```python
async def execute(self, event: HookEvent, payload: dict[str, Any]) -> AggregatedHookResult
```

这个方法会：

- 取出当前事件下注册的 hooks；
- 根据 matcher 判断是否命中；
- 分别执行不同类型的 hook；
- 聚合成 `AggregatedHookResult` 返回。

### hook 支持哪些类型

从 `HookExecutor` 的分派逻辑可以看出，hook 至少支持：

- `command` hook：执行 shell 命令；
- `http` hook：POST 到某个 HTTP endpoint；
- `prompt` hook：调用模型做 prompt-based validation；
- `agent` hook：更强一点的 prompt/agent 风格检查。

这说明 hook 不是一个单一脚本回调，而是一套可配置的拦截执行框架。

### `AggregatedHookResult` 为什么重要

`src/openharness/hooks/types.py:22` 定义的 `AggregatedHookResult` 提供：

- `blocked`
- `reason`

这意味着 hook 执行的结果并不只是“跑完了没有”，而是会被上层逻辑拿来决定：

```text
后续动作是否还能继续
```

例如 pre-tool-use hook 完全可以在工具真正执行前就阻断这次调用。

---

## hooks 是如何接进 runtime 的

`src/openharness/ui/runtime.py:329` 之后会构造 `HookExecutor`，并把它注入到：

- `QueryEngine`
- `ToolExecutionContext`
- runtime start / close lifecycle

### 在 session 生命周期中的位置

`src/openharness/ui/runtime.py:446` 之后你可以看到：

- `start_runtime(...)` 触发 `HookEvent.SESSION_START`
- `close_runtime(...)` 触发 `HookEvent.SESSION_END`

### 在 tool execution 中的位置

上一章我们已经看到，`src/openharness/engine/query.py:893` 开始的 `_execute_tool_call(...)` 会：

- 先执行 `PRE_TOOL_USE`
- 再做 tool 查找、schema 校验、permission 判断和 execute
- 最后执行 `POST_TOOL_USE`

### 在用户输入提交中的位置

在 `QueryEngine.submit_message(...)` 那条链里，还会有 `USER_PROMPT_SUBMIT` 之类的 hook 机会。

所以 hook 的本质不是给用户“手动触发”，而是把 runtime 内部若干关键边界变成可配置插槽。

---

## Plugins：统一的扩展打包格式

到这里，你大概已经能看出：

- commands 是用户入口；
- skills 是方法说明；
- hooks 是生命周期拦截。

那 plugin 又是什么？

最准确的理解是：

> plugin 不是与 commands / skills / hooks 并列的另一种能力，而是把这些能力打包交付的扩展容器。

### `LoadedPlugin` 说明了 plugin 能贡献什么

`src/openharness/plugins/types.py:39` 的 `LoadedPlugin` 非常关键。  
它表明一个 plugin 可能同时包含：

- `skills`
- `commands`
- `agents`
- `tools`
- `hooks`
- `mcp_servers`

这说明 plugin 是“扩展包”，不是“单个功能点”。

### `load_plugins(...)`：plugin 从哪里发现

`src/openharness/plugins/loader.py:107` 的 `load_plugins(...)` 会：

- 从用户级 plugins 目录发现插件；
- 在设置允许时，从项目级 `.openharness/plugins` 目录发现插件；
- 结合额外 roots 做扩展；
- 针对每个路径调用 `load_plugin(...)`。

而且项目本地 plugin 默认并不总是启用，这一点很重要，它体现了安全边界意识。

### `load_plugin(...)`：一个插件能同时装很多面

在 `src/openharness/plugins/loader.py:126` 之后可以看到，单个 plugin 在加载时会分别处理：

- manifest
- skills
- commands
- agents
- tools
- hooks
- MCP 配置

也就是说，plugin loader 的角色不是“运行一个插件脚本”，而是把插件拆解为多个子产物，再注入系统不同位置。

---

## plugin 产物最终如何进入 runtime

这一步要和 `s02` 的 runtime assembly 连起来看。

### tools 进入 ToolRegistry

在 `src/openharness/ui/runtime.py:300` 附近，plugin 提供的 tools 会被注册进 `tool_registry`。

### commands 进入 CommandRegistry

在 `src/openharness/ui/runtime.py:425` 之后，创建 command registry 时会把：

- 所有 enabled plugin 的 `plugin.commands`

传进 `create_default_command_registry(...)`。

### hooks 进入 HookRegistry

`src/openharness/hooks/loader.py:40` 的 `load_hook_registry(...)` 会把 settings hooks 和 plugin hooks 合并到同一个 `HookRegistry`。

### skills 在运行时通过 loader 合并

`load_skill_registry(...)` 也会遍历 enabled plugins，把它们的 skills 注册进 `SkillRegistry`。

### MCP 进入 runtime 连接面

plugin 还能携带 MCP server 配置，这会继续影响工具暴露面与外部能力接入。

所以 plugin 真正做的不是“独立执行一块逻辑”，而是：

```text
把扩展内容分发进 commands / skills / hooks / tools / MCP 等多个子系统
```

---

## Commands、Skills、Hooks、Plugins 之间最容易混淆的边界

这一节非常重要，建议你反复对照。

### 1. Command vs Tool

| 维度 | Command | Tool |
| --- | --- | --- |
| 触发者 | 用户 | 模型 |
| 入口 | `/command` | `tool_use` |
| 典型职责 | 控制会话、配置 runtime | 执行动作、访问外部能力 |
| 返回形式 | `CommandResult` | `ToolResult` / `ToolResultBlock` |

### 2. Skill vs Tool

| 维度 | Skill | Tool |
| --- | --- | --- |
| 本质 | 一段说明/工作流内容 | 一个可执行动作 |
| 常见结果 | 把内容注入上下文 | 产生可观测动作结果 |
| 典型例子 | 调试方法论、工作流程 | 读文件、跑 Bash、启动 agent |

### 3. Hook vs Command

| 维度 | Hook | Command |
| --- | --- | --- |
| 触发方式 | runtime 自动触发 | 用户手动输入 |
| 目的 | 拦截、校验、通知 | 显式控制或查询 |
| 是否属于会话正文 | 否 | 也通常不进入模型正文 |

### 4. Plugin vs Skill/Hook/Command

plugin 不是它们的替代品。  
plugin 更像一个“包裹层”，用来交付：

- 新 command
- 新 skill
- 新 hook
- 新 tool
- 新 agent
- 新 MCP server

也就是说：

```text
plugin = 扩展的容器
skill / command / hook / tool = 被容器交付的具体产物
```

---

## 为什么这些边界会直接影响排障思路

假设你看到一个异常现象，不同系统的排查方向完全不同。

### 现象 1：`/memory` 不工作

优先看：

- `CommandRegistry`
- `/memory` handler
- command dispatch 路径

而不是去看 ToolRegistry。

### 现象 2：模型没有按预期使用某种工作流

优先看：

- skills section 有没有注入 prompt
- `skill` tool 是否可用
- 对应 skill 是否被禁用了 model invocation

### 现象 3：某个工具总是在执行前被拦下

优先看：

- `PRE_TOOL_USE` hooks
- permission checker
- hook matcher / block_on_failure

### 现象 4：某个项目扩展能力只在某台机器生效

优先看：

- plugin 发现目录
- settings 是否允许 project plugins
- plugin 是否 enabled
- 相关 skill/command/tool/hook 是否真的被装进 runtime

这就是为什么理解边界不是概念洁癖，而是实际排障能力。

---

## 用一张图把四者串起来

```text
用户输入 `/doctor`
  ↓
CommandRegistry.lookup(...)
  ↓
command handler
  ↓
CommandResult

模型觉得需要某种方法论
  ↓
SkillTool.execute(...)
  ↓
load_skill_registry(...)
  ↓
把 skill markdown 内容送回模型

runtime 进入 PRE_TOOL_USE
  ↓
HookExecutor.execute(...)
  ↓
AggregatedHookResult(blocked / reason)

plugin 被 load_plugins(...)
  ↓
拆分出 commands / skills / hooks / tools / agents / MCP
  ↓
分别注入各自子系统
```

如果你能把这张图说顺，就说明你已经不会再把这些概念混成一团了。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/commands/registry.py` | slash command 总表与 handler 集合 | 用户输入 `/xxx` 时是谁分发？ |
| `src/openharness/skills/loader.py` | skill 发现与加载 | bundled/user/project/plugin skills 如何合并？ |
| `src/openharness/skills/registry.py` | skill 索引 | skill 如何按名字被取回？ |
| `src/openharness/tools/skill_tool.py` | 模型侧 skill 入口 | 模型如何按需加载 skill 内容？ |
| `src/openharness/hooks/events.py` | hook 事件定义 | 哪些生命周期节点可被拦截？ |
| `src/openharness/hooks/executor.py` | hook 执行引擎 | hook 如何实际运行并可能阻断后续动作？ |
| `src/openharness/hooks/loader.py` | hook 注册表装载 | settings hooks 与 plugin hooks 如何合并？ |
| `src/openharness/plugins/loader.py` | plugin 发现与拆装 | 一个 plugin 如何分发出多类扩展产物？ |
| `src/openharness/plugins/types.py` | plugin 运行时类型 | plugin 到底能贡献哪些能力面？ |
| `src/openharness/ui/runtime.py` | runtime 装配入口 | plugin commands/tools/hooks 最终怎样进入运行时？ |

---

## 相对上一章新增了什么

上一章 `s05` 讲的是：

- 模型能调用哪些动作；
- tool 如何被注册、执行、治理。

这一章新增的是另一组边界：

- 用户怎样显式控制 runtime；
- 模型怎样按需加载方法说明；
- 生命周期怎样被 hook 拦截；
- 扩展怎样被 plugin 打包并注入多个子系统。

也就是说，到这里你已经不只是在理解“agent loop + tools”，而是在理解：

```text
一个可扩展 agent runtime 的控制面是如何分层的
```

下一章就会继续进入治理边界：  
既然 tool、command、hook 都可能触发动作，那 permissions 和 sandbox 又是如何把这些动作限制在安全范围内的？

---

## 常见误解

### 误解 1：slash command 只是 prompt 的快捷方式

不对。  
slash command 有独立的 registry、handler 和 `CommandResult` 控制流。

### 误解 2：skill 是另一种可执行工具

不准确。  
skill 更像一段可复用的方法说明，通常是“被读入上下文”，不是直接执行动作。

### 误解 3：hook 是用户显式调用的扩展

不是。  
hook 是 runtime 生命周期自动触发的拦截点。

### 误解 4：plugin 和 skill / hook / command 是并列关系

不对。  
plugin 更像一个容器，可以同时贡献 skill、hook、command、tool、agent、MCP 等产物。

### 误解 5：这些系统概念很多，但只是组织方式不同

不止是组织方式不同。  
它们在触发者、执行路径、返回结果和排障入口上都不一样。

---

## 试一试

### 练习 1：区分四个概念

请分别用一句话定义：

- command
- skill
- hook
- plugin

要求至少说清“由谁触发”和“主要解决什么问题”。

### 练习 2：画出双入口的 skill 路径

请自己画一条两叉链路，至少包含：

- `/skill-name`
- `skill` tool
- `load_skill_registry(...)`
- 最终 skill 内容进入模型上下文

### 练习 3：思考一个 hook 排障问题

如果某个工具明明注册成功，但每次执行前都被拦下，你会优先检查哪三件事？

提示：可以从下面三个词出发：

- `PRE_TOOL_USE`
- matcher
- blocked

### 练习 4：思考 plugin 的真实价值

为什么 OpenHarness 不让插件只扩展一种东西，而是允许它同时提供 command、skill、tool、hook、agent、MCP？  
这样做对平台复用和产品化有什么好处？

---

[目录](./README.md) | [上一章](./s05-tools-and-tool-registry.md) | [下一章](./s07-permissions-and-sandbox.md)
