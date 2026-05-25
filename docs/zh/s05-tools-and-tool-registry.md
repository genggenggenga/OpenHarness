# s05 · Tools and Tool Registry / Tools 与 Tool Registry

[目录](./README.md) | [上一章](./s04-prompt-context-and-memory.md) | [下一章](./s06-commands-skills-hooks-and-plugins.md)

> 对 OpenHarness 来说，tool 不是“顺手加的插件接口”，而是模型把意图变成动作的正式执行面。  
> `BaseTool` 定义动作契约，`ToolRegistry` 决定哪些动作对模型可见，`run_query(...)` 则把这些动作嵌回 agent loop。

<p align="center">
  <img src="../../assets/scene-toolkit.png" alt="OpenHarness Tools and Registry" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 里的 tool 到底是什么，和普通 Python 函数有什么区别？
- `BaseTool`、`ToolExecutionContext`、`ToolResult` 分别承担什么职责？
- `ToolRegistry` 为什么是工具面的核心索引？
- `create_default_tool_registry(...)` 是如何把内置工具和 MCP 工具装进 runtime 的？
- tool schema、permission、hook、artifact offload 为什么都围绕工具执行展开？
- 为什么说“能不能调用某个工具”是 runtime 装配问题，而不是模型记忆问题？

---

## 问题：为什么 agent 不能只靠“会写代码”就工作

在上一章里我们已经看到，OpenHarness 会把 prompt、memory、`CLAUDE.md` 和 skills 装进模型上下文。  
但即使模型“知道很多事”，如果它没有动作能力，它仍然只能停留在文本层。

例如下面这些事情，单靠自然语言回答是做不出来的：

- 读取仓库里的某个文件；
- 运行 shell 命令检查 git 状态；
- 编辑本地代码；
- 调度后台任务；
- 启动 subagent；
- 读取 MCP server 暴露的外部能力。

所以 agent harness 不只是要解决“模型知道什么”，还要解决：

```text
模型想做一件事
  ↓
如何把它翻译成一个可验证、可授权、可执行的动作
  ↓
如何把动作结果重新送回模型继续推理
```

这正是 tool 子系统存在的原因。

---

## 先建立直觉：tool 是模型的“动作接口”，不是普通 helper

OpenHarness 中的 tool 可以先粗略理解成：

> 一类被 runtime 注册、被模型显式调用、带输入 schema 和执行边界的能力单元。

它和普通函数的区别，不在于“能不能执行逻辑”，而在于它多了三层 agent runtime 语义：

1. **对模型可见**：要能转成 API schema；
2. **对 runtime 可治理**：要能经过 permission / hook / sandbox；
3. **对 loop 可衔接**：结果要能包装成 `tool_result` 回灌到下一轮。

所以你不能把 tool 想成：

```text
某个 utils.py 里的函数
```

更准确的理解应该是：

```text
一个被模型调用的、受运行时治理的动作节点
```

---

## 解决方案：用统一抽象把“动作能力”接进 agent loop

OpenHarness 里，工具面可以先压缩成下面这条主链：

```text
BaseTool
  ↓ 定义单个工具的契约
ToolRegistry
  ↓ 汇总当前 runtime 可用工具
create_default_tool_registry(...)
  ↓ 注册内置工具 + MCP 工具
QueryEngine / QueryContext
  ↓ 把 registry 传给 run_query(...)
_execute_tool_call(...)
  ↓ schema 校验 / permission / hook / execute
ToolResultBlock
  ↓ 作为 tool_result 回灌模型
下一轮 assistant 继续推理
```

如果你记住这条链，后面无论是读 BashTool、ReadFileTool，还是 MCP tool adapter，都不会迷路。

---

## 工作原理：先看工具抽象层长什么样

### 1. `ToolExecutionContext`：共享执行上下文

`src/openharness/tools/base.py:17` 定义了 `ToolExecutionContext`：

- `cwd`：当前执行工作目录；
- `metadata`：跨工具调用携带的上下文信息；
- `hook_executor`：工具生命周期事件可复用的 hook 执行器。

这说明 tool 执行不是孤立的函数调用，而是运行在一个有上下文的 runtime 环境里。

你可以把它理解成：

```text
ToolExecutionContext
= 当前工作目录
+ runtime 传下来的辅助元数据
+ hook 接线能力
```

这让工具不需要自己重新发现“我在哪个目录”“有哪些共享状态”“如何触发 hook”。

### 2. `ToolResult`：统一结果格式

`src/openharness/tools/base.py:26` 定义 `ToolResult`：

- `output`：返回给模型看的文本；
- `is_error`：是否作为错误结果处理；
- `metadata`：附加结果元信息。

这一步很关键，因为不同工具内部可以做完全不同的事：

- BashTool 执行 shell；
- FileReadTool 读取文件；
- AgentTool 派生 worker；
- McpToolAdapter 调远程 MCP server。

但最终它们都必须回到统一结果壳子里，才能被 query loop 正常处理。

### 3. `BaseTool`：单个工具的最小契约

`src/openharness/tools/base.py:35` 的 `BaseTool` 是整个工具系统最关键的抽象之一。

它要求每个工具至少提供：

- `name`
- `description`
- `input_model`
- `execute(...)`

其中最核心的方法是：

```python
async def execute(self, arguments: BaseModel, context: ToolExecutionContext) -> ToolResult
```

这个签名非常重要，因为它把工具统一成了：

```text
结构化输入
  + 执行上下文
  → 标准化结果
```

除此之外，`BaseTool` 还提供两个很重要的默认接口：

#### `is_read_only(...)`

默认返回 `False`，表示工具调用可能带来写入或副作用。  
像 `FileReadTool` 这样的只读工具会覆写它并返回 `True`。

这不是一个小优化，而是 permission 系统判断的重要输入。

#### `to_api_schema(...)`

它会把工具转成模型 API 需要的 schema：

```text
name
+ description
+ input_schema
```

也就是说，tool 不是只给 Python runtime 看的；它还必须被投影成模型能理解的“可调用接口描述”。

---

## `ToolRegistry`：为什么它是整个工具面的索引中心

`src/openharness/tools/base.py:60` 的 `ToolRegistry` 很简单，但地位非常关键。

它主要做四件事：

- `register(tool)`：注册工具实例；
- `get(name)`：按名称查工具；
- `list_tools()`：列出所有工具；
- `to_api_schema()`：把全部工具导出为模型可见 schema 列表。

看起来它只是个字典封装，但它实际上承担了两层关键职责：

### 职责 1：runtime 内部查找

当 `run_query(...)` 在 assistant 输出里看到 `tool_use` 时，并不会写 if/else 判断：

```text
如果叫 bash 就跑 BashTool
如果叫 read_file 就跑 FileReadTool
```

它真正做的是：

```text
tool_registry.get(tool_name)
```

所以 tool execution 的分发中心不是 query loop 自己，而是 registry。

### 职责 2：对模型暴露可用能力面

模型能调用哪些工具，并不是靠“它猜出来”，而是 runtime 会把 registry 导出的 schema 一起传给 provider API。

也就是说：

```text
registry 里有什么
≈ 当前 runtime 真正对模型开放了什么
```

因此当你发现模型“为什么不能调用某个工具”时，优先排查的通常不是模型能力，而是：

- 工具有没有被注册；
- schema 有没有进入当前请求；
- runtime 当前模式是否限制了它。

---

## `create_default_tool_registry(...)`：默认工具面是怎么装出来的

`src/openharness/tools/__init__.py:48` 的 `create_default_tool_registry(...)` 是内置工具注册入口。

它做的事情可以概括成：

```text
创建空 ToolRegistry
  ↓
注册内置工具实例
  ↓
如果 MCP manager 存在
    ├─ 注册 MCP 资源工具
    └─ 把 MCP server 提供的工具包装成 McpToolAdapter 后注册
  ↓
返回完整 registry
```

### 1. 内置工具不是硬编码在 query loop 里

在 `src/openharness/tools/__init__.py:51` 开始的元组里，runtime 会注册大量内置工具，例如：

- `BashTool()`
- `AskUserQuestionTool()`
- `FileReadTool()`
- `FileWriteTool()`
- `FileEditTool()`
- `NotebookEditTool()`
- `LspTool()`
- `GlobTool()` / `GrepTool()`
- `WebFetchTool()` / `WebSearchTool()`
- `EnterPlanModeTool()` / `ExitPlanModeTool()`
- `Task*` 系列工具
- `AgentTool()` / `SendMessageTool()`
- `TeamCreateTool()` / `TeamDeleteTool()`

这说明 OpenHarness 的工具面不是几个文件 I/O 能力，而是一整套围绕 agent 工作流构建的动作层。

### 2. runtime 组装时就决定了工具集合

这一步和 `s02` 的 runtime 装配要连起来看。

`build_runtime()` 不只是创建 `QueryEngine`；它还会先构造好 `ToolRegistry`，再把它注入 engine。  
所以工具集合的形成是 runtime assembly 阶段的事情，而不是模型运行中临时决定的。

这意味着如果未来你要：

- 新增一个内置工具；
- 屏蔽某个工具；
- 给不同模式暴露不同工具面；

你应该优先看 runtime / registry 装配链，而不是去改 `run_query(...)` 的主循环。

---

## MCP 工具为什么能像本地工具一样工作

OpenHarness 不只支持内置工具，还能把 MCP server 暴露的能力接到同一套工具面上。

### `McpToolAdapter` 的作用

`src/openharness/tools/mcp_tool.py:14` 的 `McpToolAdapter` 做的事可以概括成：

- 接收一个 `McpToolInfo`；
- 为它生成 OpenHarness 风格的 `name` 与 `description`；
- 根据 JSON schema 动态生成 `input_model`；
- 在 `execute(...)` 里转而调用 `mcp_manager.call_tool(...)`。

也就是说，MCP tool 在进入 OpenHarness 后，不再是“另一套独立协议”，而是被适配成普通 `BaseTool`。

### 为什么这很重要

这让 query loop 完全不需要区分：

```text
这是本地 Python 工具
还是来自外部 MCP server 的工具
```

对 loop 来说，两者最终都只是：

- 有名字；
- 有输入 schema；
- 能执行；
- 返回 `ToolResult`。

这种设计的价值非常大，因为它把扩展机制统一进了同一执行面。

### 名字为什么像 `mcp__server__tool`

`src/openharness/tools/mcp_tool.py:21` 附近会把 server 名和 tool 名做 sanitize，然后组合成：

```text
mcp__<server_segment>__<tool_segment>
```

这样做有两个好处：

1. 避免和本地内置工具重名；
2. 从名字上就能看出工具来源。

所以你在 tool surface 里看到 `mcp__...` 前缀时，本质上是在看“被适配成普通工具的 MCP 能力”。

---

## 看两个具体例子：只读工具和副作用工具长什么样

### 例子 1：`FileReadTool`

`src/openharness/tools/file_read_tool.py:20` 的 `FileReadTool` 很适合作为“只读工具”样板。

它的特点包括：

- `name = "read_file"`
- `input_model` 用 Pydantic 声明 `path` / `offset` / `limit`
- 覆写 `is_read_only(...)` 返回 `True`
- `execute(...)` 中处理路径解析、sandbox 校验、二进制文件检查、按行加编号输出

这个例子体现了 tool 抽象的几个关键点：

#### 结构化输入

读取文件不是传一串随意文本，而是明确的字段：

- 路径
- 起始行
- 返回行数

#### 只读语义显式声明

因为 `is_read_only(...)` 返回 `True`，permission checker 可以更放心地默认放行一部分读取场景。

#### 输出不是裸 bytes

最终返回给模型的是带行号的文本，而不是底层字节流。  
这说明 tool 的职责不只是“做事”，还包括“把结果整理成模型可消费的格式”。

### 例子 2：`BashTool`

`src/openharness/tools/bash_tool.py:27` 的 `BashTool` 则是“可能带副作用工具”的代表。

它体现了另一类更重的运行时责任：

- 接收 `command`、`cwd`、`timeout_seconds`
- 在执行前做 interactive scaffold 检查
- 通过 subprocess 运行 shell 命令
- 处理 timeout、取消、中断、输出截断
- 返回 `returncode` 等 metadata

它默认没有把自己标成 read-only，因为 shell 命令天然可能改动本地环境。

这说明 tool abstraction 并不是只服务简单 I/O；它也能包住高副作用操作，只是这些操作会在后续被 permission / sandbox / hook 更严格地治理。

---

## tool 是怎样被真正执行的：从 `tool_use` 到 `tool_result`

这一段要和上一章 `s03` 连起来看。

`src/openharness/engine/query.py:887` 的 `_execute_tool_call(...)`，是单次工具执行真正发生的地方。

它的核心链路大致如下：

```text
收到 tool_name + tool_input
  ↓
执行 PRE_TOOL_USE hook
  ↓
从 ToolRegistry 查到具体工具
  ↓
用 input_model 做 schema 校验
  ↓
抽取 file_path / command 做 permission check
  ↓
必要时向用户请求授权
  ↓
tool.execute(parsed_input, ToolExecutionContext(...))
  ↓
必要时把大输出下沉为 artifact
  ↓
记录 carry-over metadata
  ↓
执行 POST_TOOL_USE hook
  ↓
返回 ToolResultBlock
```

### 1. Registry 查找把抽象落到具体实现

真正的执行入口不是某个工具自己跳出来跑，而是：

```text
tool = context.tool_registry.get(tool_name)
```

如果找不到，就会直接返回 `Unknown tool` 错误结果。  
所以 registry 是运行时分发的真实枢纽。

### 2. Pydantic schema 是工具边界的一部分

`src/openharness/engine/query.py:916` 之后会调用：

```text
tool.input_model.model_validate(tool_input)
```

这说明模型并不能随便拼一个 JSON 就越过边界。  
它必须先通过工具声明的输入模型验证，才能进入真正执行阶段。

### 3. permission check 依赖工具语义

在 `src/openharness/engine/query.py:933` 附近，permission checker 会收到：

- `tool_name`
- `is_read_only`
- `file_path`
- `command`

这也是为什么 `BaseTool.is_read_only(...)` 看似简单却非常重要。  
它会直接影响 runtime 对一次调用的危险度判断。

### 4. 工具输出不一定全部塞回上下文

`src/openharness/engine/query.py:985` 之后会做 `_offload_tool_output_if_needed(...)`。  
如果输出过长，系统不会把全部结果都塞回模型上下文，而是：

- 内联保留预览；
- 全量输出写到 artifact 文件；
- 在 metadata 里记录关联信息。

这说明 tool execution 同时还承担着上下文预算治理。

---

## 为什么说 tool 不是“会执行”就够了

如果你只看 `BaseTool.execute(...)`，很容易以为工具系统只是“把函数包了一层”。  
但实际上，OpenHarness 的工具能力是五层边界叠在一起的：

### 第 1 层：Schema 边界

输入必须通过 `input_model` 校验。

### 第 2 层：Permission 边界

运行前要根据读写性质、路径、命令等信息判定是否允许。

### 第 3 层：Hook 边界

`PRE_TOOL_USE` 与 `POST_TOOL_USE` 把工具执行变成可拦截生命周期。

### 第 4 层：Artifact 边界

过长输出不会无上限塞回模型上下文。

### 第 5 层：Carry-over 边界

工具执行会更新后续 turn 可能使用的 metadata，而不只是吐一段文本就结束。

所以 tool 在 OpenHarness 里不是一个“函数封装器”，而是一个被 runtime 治理的动作节点。

---

## 工具面和上一章 prompt/context 的关系

上一章讲的是：模型“知道什么”来自 prompt assembly。  
这一章讲的是：模型“能做什么”来自 tool surface。

两者可以这样对照理解：

| 维度 | 回答的问题 | 主要实现位置 |
| --- | --- | --- |
| Prompt / Context | 模型看到了什么 | `src/openharness/prompts/*` |
| Tools | 模型能调用什么动作 | `src/openharness/tools/*` |
| Query Loop | 模型如何把动作串进一轮执行 | `src/openharness/engine/query.py` |

因此，一个 agent 行为问题通常要分三类排查：

- 模型不知道该做什么 → 看 prompt/context；
- 模型知道该做什么但没有可用动作 → 看 tool registry；
- 模型发出了动作但执行异常 → 看 query loop / permission / tool 实现。

这也是为什么 OpenHarness 的架构要把 prompt、tools、query loop 拆成独立子系统。

---

## 用一张图串起来：工具系统在整条主链中的位置

```text
build_runtime()
  ↓
create_default_tool_registry(...)
  ↓
ToolRegistry 持有全部可用工具
  ↓
QueryEngine 持有 tool_registry
  ↓
run_query(...)
  ↓
assistant 产出 tool_use(name, input)
  ↓
_execute_tool_call(...)
  ↓
具体 BaseTool.execute(...)
  ↓
ToolResultBlock
  ↓
作为 tool_result 回灌模型
  ↓
assistant 继续下一轮
```

如果你能把这张图和 `s02`、`s03`、`s04` 连起来，就已经抓住 OpenHarness 的三条主轴了：

- runtime 如何装；
- prompt 如何影响模型；
- tool 如何把模型意图变成动作。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/tools/base.py` | 工具抽象层 | 一个工具至少要实现什么契约？ |
| `src/openharness/tools/__init__.py` | 默认工具注册 | runtime 默认向模型暴露哪些工具？ |
| `src/openharness/tools/file_read_tool.py` | 只读工具样板 | 结构化读文件是怎么做的？ |
| `src/openharness/tools/bash_tool.py` | 副作用工具样板 | shell 命令执行如何被包进工具抽象？ |
| `src/openharness/tools/mcp_tool.py` | MCP 适配层 | 外部 MCP 工具如何被包装成普通工具？ |
| `src/openharness/engine/query.py` | 工具执行主链 | `tool_use` 是怎样变成 `tool_result` 的？ |

---

## 相对上一章新增了什么

上一章 `s04` 讲的是：

- 模型每轮能看到什么上下文；
- prompt、memory、`CLAUDE.md` 如何影响行为。

这一章则补上了另一半：

- 模型能调用什么动作；
- 工具如何被注册进 runtime；
- tool schema、permission、hook、artifact 如何围绕执行链组织。

也就是说，到这里你已经能同时回答：

```text
模型为什么“知道”
以及
模型为什么“能做”
```

下一章就会继续往边界层展开：  
既然除了 tool 之外还有 slash commands、skills、hooks、plugins，它们分别在什么时候生效、彼此边界又是什么？

---

## 常见误解

### 误解 1：tool 就是普通 Python 函数

不对。  
tool 还必须具备 schema、runtime 可见性、权限治理和 loop 衔接能力。

### 误解 2：模型能不能调用某个工具，只取决于模型聪不聪明

不对。  
更常见的原因是工具是否被注册进当前 `ToolRegistry`，以及 schema 是否被传给 provider。

### 误解 3：MCP 工具是另一套完全独立的执行系统

不准确。  
进入 OpenHarness 后，MCP 工具会被 `McpToolAdapter` 包装成普通 `BaseTool`。

### 误解 4：工具执行只是 query loop 旁边的辅助逻辑

也不对。  
工具执行是 agent loop 的正式阶段，并且被 schema、permission、hook、artifact、metadata 全链路包裹。

### 误解 5：只要工具 `execute(...)` 能跑通，实现就算完整

不够。  
还要考虑只读语义、输入 schema、输出格式、错误表达，以及它如何与 permission 和上下文预算协同。

---

## 试一试

### 练习 1：用你自己的话定义 tool

请不要只说“工具就是给模型调用的函数”。  
尝试补上：

- 它如何对模型可见；
- 它如何受到 runtime 治理；
- 它如何回到 agent loop。

### 练习 2：画出工具调用最小链路

请自己画一条 6–9 步的链路，至少包含：

- `ToolRegistry`
- `tool_use`
- `_execute_tool_call(...)`
- `BaseTool.execute(...)`
- `ToolResultBlock`
- 下一轮 assistant

### 练习 3：区分本地工具与 MCP 工具

请回答：

- 两者在进入 query loop 之前，哪里被统一了？
- 为什么 `McpToolAdapter` 的存在能降低系统复杂度？

### 练习 4：思考一个排障问题

如果你发现模型明明应该能读文件，却始终没有调用 `read_file`，你会优先检查哪三件事？

提示：可以从下面三个维度想：

- prompt 是否引导到正确动作
- registry 是否真的注册了工具
- query / permission 路径是否让它被阻断

---

[目录](./README.md) | [上一章](./s04-prompt-context-and-memory.md) | [下一章](./s06-commands-skills-hooks-and-plugins.md)
