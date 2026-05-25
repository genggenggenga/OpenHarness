# s03 · Agent Loop and Query Engine / Agent Loop 与 QueryEngine

[目录](./README.md) | [上一章](./s02-cli-startup-and-runtime-assembly.md) | [下一章](./s04-prompt-context-and-memory.md)

> `build_runtime()` 负责把系统装起来，`QueryEngine` 与 `run_query(...)` 负责让它真正跑起来。  
> 如果 `ui/runtime.py` 是“总装厂”，那 `engine/query_engine.py` 与 `engine/query.py` 就是“发动机舱”。

<p align="center">
  <img src="../../assets/scene-agentloop.png" alt="OpenHarness Agent Loop" width="760">
</p>

---

## 本章要回答的问题

- `QueryEngine` 与 `run_query(...)` 分别负责什么？
- 为什么 OpenHarness 要把“会话控制层”和“底层执行循环”拆开？
- 一次用户输入如何变成多轮 tool-aware 执行？
- `AssistantTextDelta`、`ToolExecutionStarted`、`ToolExecutionCompleted` 这些事件有什么意义？
- 多个 tool call 是如何执行的？
- `continue_pending(...)` 为什么存在？
- compaction、permission、hook、tool result 又是怎样被串进主循环的？

---

## 问题：为什么不能只看一个 `run_query()` 就结束

很多人学 agent 系统时会下意识地去找一个“总循环函数”，然后试图用它解释一切。

在 OpenHarness 里，这样做只会得到一半答案。

因为这里其实有两层：

1. `src/openharness/engine/query_engine.py`：**会话控制层**
2. `src/openharness/engine/query.py`：**底层 tool-aware 执行循环**

如果只看 `run_query(...)`，你会知道模型如何出字、何时调用工具、何时继续下一轮；但你不容易理解：

- 历史消息保存在哪里；
- system prompt 是谁持有的；
- session memory 何时准备与落盘；
- 为什么某些会话能在工具中断后继续；
- 为什么 runtime 可以 refresh model / prompt / permission checker 而不重建整套 UI。

所以这一章最重要的直觉是：

```text
QueryEngine = 会话级控制器
run_query(...) = 一次提交内的执行引擎
```

---

## 先建立直觉：一次输入并不是“一问一答”，而是一段循环

先看主链路：

```text
用户输入一行 prompt
  ↓
QueryEngine.submit_message(...)
  ↓
构造 QueryContext
  ↓
run_query(...)
  ↓
调用模型流式生成
  ├─ 只产出文本 → 结束
  └─ 产出 tool_use → 执行工具 → 把 tool_result 回灌给模型 → 下一轮
  ↓
直到 assistant 不再请求工具
```

这和传统聊天程序的根本区别在于：

- 普通聊天：一次请求通常只对应一次模型回答；
- agent loop：一次用户输入可能对应**多轮 assistant/tool/assistant/tool** 往返。

你可以把它想成：

```text
用户只按一次回车
系统内部可能已经跑了 N 个小回合
```

这也是为什么 OpenHarness 需要一个专门的执行循环，而不是在 UI 里随手写个 `await model.generate()`。

---

## 解决方案：把“会话状态”与“单次执行循环”分层

### 1. `QueryEngine` 持有会话级状态

`src/openharness/engine/query_engine.py:21` 定义了 `QueryEngine`。  
它的职责可以概括为：

- 保存 `_messages` 会话历史；
- 保存当前 `model`、`system_prompt`、`tool_metadata`；
- 保存 `permission_checker`、`tool_registry`、`api_client`；
- 维护 usage / cost tracker；
- 在每次用户提交前后处理 session memory、durable memory、autodream；
- 把一次用户输入翻译成 `run_query(...)` 所需的 `QueryContext`。

换句话说，`QueryEngine` 关心的是：

> “这场会话现在处于什么状态，下一次 turn 应该拿什么上下文去跑。”

### 2. `run_query(...)` 专注于一次 agentic turn 链

`src/openharness/engine/query.py:633` 的 `run_query(...)` 则更像一个纯执行器。  
它不负责 CLI，不负责 UI 装配，也不负责长期配置；它主要负责：

- 根据 `QueryContext` 调用模型；
- 流式产出 text delta / status / error / tool execution 事件；
- 识别 assistant 消息中的 `tool_use`；
- 执行工具并生成 `tool_result`；
- 把结果补回消息列表后继续下一轮；
- 直到 assistant 不再请求工具为止。

所以两者的关系更准确地说是：

```text
QueryEngine 持有“会话”
run_query(...) 消耗“上下文 + 消息”来完成一段执行
```

---

## 工作原理：`QueryEngine` 到底包了什么

### `QueryEngine` 的初始化参数，几乎就是 runtime 的执行面

看 `src/openharness/engine/query_engine.py:24` 开始的构造函数，你会发现它接收的对象非常“runtime 化”：

- `api_client`
- `tool_registry`
- `permission_checker`
- `cwd`
- `model`
- `system_prompt`
- `max_tokens`
- `context_window_tokens`
- `auto_compact_threshold_tokens`
- `max_turns`
- `permission_prompt`
- `ask_user_prompt`
- `hook_executor`
- `tool_metadata`
- `settings`

这再次说明：`QueryEngine` 不是一个轻量 wrapper，而是 runtime 进入执行阶段后的核心控制器。

### 它真正持有的几个关键状态

#### 1. `_messages`

`src/openharness/engine/query_engine.py:59` 里，`self._messages` 保存完整会话历史。  
这意味着会话历史不是 UI 私有的，而是 engine 自己持有。

#### 2. `_tool_metadata`

`src/openharness/engine/query_engine.py:57` 里，tool metadata 是一个很关键但容易被忽略的状态桶。  
它会跨 turn 保存一些 carry-over 信息，例如：

- session id
- async agent 相关状态
- read file 状态
- task focus state
- memory extract 状态
- autodream context

这让 OpenHarness 的执行循环不是“每轮都完全失忆”。

#### 3. `_cost_tracker`

`src/openharness/engine/query_engine.py:60` 里维护 cost/usage 聚合，便于整个会话级别统计资源消耗。

---

## `submit_message(...)`：一次新用户输入如何启动

`src/openharness/engine/query_engine.py:227` 的 `submit_message(...)` 是最值得细看的入口之一。

它的主流程大概可以概括为：

```text
prompt → ConversationMessage
  ↓
remember_user_goal(...)
  ↓
_prepare_session_memory()
  ↓
sanitize_conversation_messages(...)
  ↓
append user message
  ↓
执行 USER_PROMPT_SUBMIT hook
  ↓
组装 QueryContext
  ↓
run_query(context, query_messages)
  ↓
在 finally 中更新 session memory / durable memory / autodream
```

### 这里最重要的 5 个观察

#### 观察 1：用户输入先变成标准消息对象

无论传入的是字符串还是 `ConversationMessage`，都会统一成消息模型。  
这保证后面的循环只处理一种消息结构。

#### 观察 2：会记录“当前用户目标”

`remember_user_goal(...)` 会把本轮用户目标写入 tool metadata。  
这意味着 system 并不是只记住“消息文本”，还会额外维护一份压缩过的任务焦点。

#### 观察 3：恢复历史前会先做清洗

`sanitize_conversation_messages(...)` 用于清理历史消息中的坏尾巴。  
尤其是那种“assistant 发出了 `tool_use`，但 session 中断导致没有对应 `tool_result`”的情况。  
如果不处理，某些 provider 会在恢复会话时直接拒绝请求。

#### 观察 4：hook 是提交前就能拦截的

`HookEvent.USER_PROMPT_SUBMIT` 会在真正进入模型前触发。  
所以 hooks 不只是包裹工具执行，它也能介入用户输入生命周期。

#### 观察 5：turn 结束后还有收尾工作

`finally` 里会做三件事：

- `_update_session_memory()`
- `_extract_durable_memories()`
- `_schedule_auto_dream()`

这说明一次 turn 的结束并不是“模型说完就结束”，而是还有会话沉淀与长期记忆处理。

---

## `continue_pending(...)`：为什么会有“继续上一轮”

`src/openharness/engine/query_engine.py:280` 的 `continue_pending(...)` 很能体现 OpenHarness 的 agent 视角。

它处理的不是“新的一轮用户输入”，而是：

> 当前消息历史最后停在 `tool_result`，但 assistant 还没来得及做后续总结，这时继续把循环跑完。

### 配套判断：`has_pending_continuation()`

`src/openharness/engine/query_engine.py:212` 会检查：

- 最后一条消息是不是 `user`；
- 里面有没有 `ToolResultBlock`；
- 在它之前最近的 assistant 消息里是否存在 `tool_use`。

如果这些条件满足，就说明：

```text
工具结果已经回来了
但 assistant 的后续回答还没完成
```

这在以下场景尤其重要：

- 中断恢复；
- 后台 worker 延续；
- UI 重连；
- 某些工具调用后需要继续跑完模型总结。

所以 `continue_pending(...)` 的存在并不是“锦上添花”，而是让 agent loop 能从中间状态恢复的关键能力。

---

## `run_query(...)`：真正的 agent loop 在哪里发生

### 核心位置

- `src/openharness/engine/query.py:137`：`QueryContext`
- `src/openharness/engine/query.py:633`：`run_query(...)`
- `src/openharness/engine/query.py:887`：`_execute_tool_call(...)`

如果要用一句话概括 `run_query(...)`：

> 它把“模型流式输出、工具执行、结果回灌、下一轮继续”这条链重复到 assistant 停止请求工具为止。

### 一眼看懂主循环

`src/openharness/engine/query.py:699` 开始的主循环，本质上就是：

```text
turn_count += 1
  ↓
必要时 compact
  ↓
必要时把图片预处理成文本
  ↓
stream_message(...)
  ↓
产出 text delta / retry status / final assistant message
  ↓
如果没有 tool_use → STOP → return
  ↓
如果有 tool_use → 执行工具
  ↓
把 tool_result 作为 user message 追加
  ↓
进入下一轮
```

你会发现它并不复杂，但它把多个关键边界都串起来了：

- provider streaming
- memory compaction
- multimodal fallback
- hook
- permission
- tools
- continuation

---

## 事件流：为什么 engine 要产出一串 `StreamEvent`

OpenHarness 不让 `run_query(...)` 直接返回一个大字符串，而是持续 yield 事件。  
这些事件定义在 `src/openharness/engine/stream_events.py`。

### 关键事件类型

| 事件 | 含义 | 典型用途 |
| --- | --- | --- |
| `AssistantTextDelta` | assistant 增量文本 | UI 实时渲染打字效果 |
| `AssistantTurnComplete` | assistant 一轮完成 | 把完整消息写入历史 |
| `ToolExecutionStarted` | 将要执行工具 | UI 显示“正在调用 Bash / Read ...” |
| `ToolExecutionCompleted` | 工具执行完成 | UI 展示工具输出/结果 |
| `StatusEvent` | 临时系统状态 | 重试、压缩、图片预处理提示 |
| `ErrorEvent` | 可展示错误 | 网络错误、API 错误等 |
| `CompactProgressEvent` | 压缩阶段进度 | 结构化反馈 compaction 流程 |

这套事件模型的好处非常大：

1. **前后端解耦**：backend 只产出结构化事件，UI 自己决定怎么显示；
2. **可流式体验**：用户不会等到全部完成才看到结果；
3. **工具可见性**：工具什么时候开始、什么时候结束都是一等事件；
4. **更容易做 backend-only / worker / TUI 复用**。

这就是为什么 OpenHarness 的执行层更像“事件驱动 runtime”，而不是“函数返回字符串”。

---

## assistant 消息为什么重要：文本块和工具块并存

在 `src/openharness/engine/messages.py` 里，`ConversationMessage` 的 `content` 是 block 列表，而不是单一字符串。  
常见块类型包括：

- `TextBlock`
- `ImageBlock`
- `ToolUseBlock`
- `ToolResultBlock`

这意味着 assistant 的一条消息并不只是“自然语言”。它还可能包含：

```text
先输出一些解释文本
再在同一条消息里发出一个或多个 tool_use
```

因此 agent loop 的停机条件不能只是“assistant 说完了”，而要看：

- 这条 assistant message 里有没有 `tool_uses`；
- 如果有，就必须执行这些工具并继续下一轮。

这也是 `final_message.tool_uses` 在 `run_query(...)` 中如此关键的原因。

---

## 流式调用模型：text delta、retry、complete

在 `src/openharness/engine/query.py:727` 之后，`run_query(...)` 会调用：

- `context.api_client.stream_message(...)`

并处理三类关键 provider 事件：

### 1. `ApiTextDeltaEvent`

对应模型流式输出的一段文本。  
engine 会把它转换成 `AssistantTextDelta`，立即往外 yield。

### 2. `ApiRetryEvent`

表示请求失败但即将重试。  
engine 不把它吞掉，而是转换成 `StatusEvent` 通知 UI。

### 3. `ApiMessageCompleteEvent`

表示本轮 assistant message 已完整生成。  
这时 engine 才拿到最终 `ConversationMessage` 和 usage 数据。

这个设计很像：

```text
provider 事件流
  ↓ 翻译
engine 统一事件流
  ↓
UI / backend host / worker 消费
```

因此，不同模型 provider 的细节不会直接污染 UI 层。

---

## compaction：为什么 query loop 里会夹着“压缩历史”

`run_query(...)` 在每轮开始前都会检查 auto-compaction。  
相关逻辑在 `src/openharness/engine/query.py:659` 附近。

### 先做什么

每轮开始前都会走：

- `_stream_compaction(trigger="auto")`

如果 prompt 已经接近上下文上限，会先尝试压缩旧历史。

### 如果已经超长到 provider 报错

当 provider 明确返回“prompt too long”类错误时，engine 还会触发：

- reactive compaction

并通过 `StatusEvent` 告诉前端：

- 正在做 prompt compaction
- 是自动还是被动触发

### 为什么这很重要

因为这意味着“上下文长度管理”不是外围脚本，而是 agent loop 内建的一部分。  
它不是用户手动 `/compact` 时才生效，而是正常执行路径上的一等机制。

---

## 图片预处理：为什么 query loop 还关心 multimodal

`src/openharness/engine/query.py:563` 的 `_preprocess_images_in_messages(...)` 体现了另一个很平台化的设计：

- 如果当前模型支持多模态，直接传 `ImageBlock`；
- 如果当前模型不支持，但配置了 vision tool，则先把图片转换成文字描述；
- 然后再继续普通文本 loop。

这说明 query loop 的职责不是“机械转发消息”，而是：

> 确保不同 provider / model 能在统一消息模型下完成一次可执行的 turn。

也就是说，agent loop 会主动做输入适配，而不是把所有差异都甩给上层。

---

## 何时结束：`assistant` 不再请求工具时才停

`src/openharness/engine/query.py:808` 的判断非常关键：

- 如果 `final_message.tool_uses` 为空，执行 `HookEvent.STOP` 并返回；
- 否则继续工具阶段。

这意味着“assistant turn 完成”与“用户这次请求完成”不是一个概念。

```text
AssistantTurnComplete != 整个请求结束
只有 tool_uses 为空时，当前请求才真正结束
```

这个区分是理解 agentic system 的核心。

---

## 工具执行：单工具顺序跑，多工具并发跑

### 单工具场景

在 `src/openharness/engine/query.py:821` 之后：

- 先 yield `ToolExecutionStarted`
- 执行 `_execute_tool_call(...)`
- 再 yield `ToolExecutionCompleted`
- 生成一个 `ToolResultBlock`

### 多工具场景

在 `src/openharness/engine/query.py:841` 之后：

- 先为每个工具都发出 `ToolExecutionStarted`
- 然后用 `asyncio.gather(...)` 并发执行
- 即使某个工具失败，也不会取消其它工具
- 所有结果回来后统一发 `ToolExecutionCompleted`

这里的设计动机非常值得注意：

> 即使一个工具失败，也必须保证每个 `tool_use` 最终都有对应的 `tool_result`，否则下一轮 provider 请求会因为对话结构不完整而被拒绝。

这就是为什么代码里专门强调：不能因为一个工具抛异常就让兄弟工具协程被取消。

---

## `_execute_tool_call(...)`：工具不是直接裸跑的

`src/openharness/engine/query.py:887` 的 `_execute_tool_call(...)` 才是 tool execution 的真正入口。

它的大致顺序是：

```text
PRE_TOOL_USE hook
  ↓
查 ToolRegistry 找到 tool
  ↓
校验输入 schema
  ↓
解析 file_path / command 用于 permission check
  ↓
permission_checker.evaluate(...)
  ↓
必要时调用 permission_prompt
  ↓
tool.execute(...)
  ↓
必要时把超长输出下沉为 artifact 文件
  ↓
记录 carry-over metadata
  ↓
POST_TOOL_USE hook
  ↓
返回 ToolResultBlock
```

### 这里至少有 6 层边界

#### 1. Hook 边界

`PRE_TOOL_USE` / `POST_TOOL_USE` 把工具执行暴露成了完整生命周期事件。

#### 2. Registry 边界

工具不是硬编码 if/else，而是从 `ToolRegistry` 动态查找。

#### 3. Schema 边界

模型给的输入要先过 `input_model.model_validate(...)`。

#### 4. Permission 边界

执行前会根据 `file_path`、`command`、只读属性等信息做权限判断。

#### 5. Artifact 边界

如果工具输出过长，不会把全部内容直接塞回模型上下文，而是：

- 只保留 inline preview
- 把完整输出落到 `tool_artifacts/` 文件

#### 6. Carry-over 边界

执行后的结果会更新 tool metadata，例如：

- 最近读过哪些文件；
- 最近调用过哪些 skill；
- 最近 async agent 做了什么；
- 当前焦点是什么。

这让“工具调用”不只是一次 I/O，而是会改变后续回合上下文状态的事件。

---

## permission 与 ask-user：为什么它们是在 engine 里接线

你可能会问：权限弹窗、用户追问，不应该是 UI 的事吗？

OpenHarness 的答案是：**交互界面属于 UI，但交互语义属于 engine。**

在 `QueryContext` 里会注入：

- `permission_prompt`
- `ask_user_prompt`

这样好处是：

- engine 知道什么时候必须先征得用户同意；
- tool 执行上下文里也能拿到 ask-user 能力；
- 不同 UI 实现只要提供 prompt 回调即可复用同一套 loop。

所以 UI 不是在“决定逻辑”，而是在“实现交互接口”。

---

## `sanitize_conversation_messages(...)`：恢复会话时为什么要先洗一遍

这段逻辑在 `src/openharness/engine/messages.py:119`。  
它主要处理两类历史问题：

1. 空的 assistant message；
2. 断在半路的 tool 对话尾巴。

例如：

```text
assistant(tool_use)
  ↓
进程中断
  ↓
没有 user(tool_result)
```

如果不清洗，恢复时 provider 会看到一条不合法的消息序列，下一次请求可能直接报错。

因此恢复会话不是“把旧 JSON 原样喂回去”，而是要先规范化成 provider-safe 序列。

这也说明 OpenHarness 的 session resume 不是附属特性，而是 engine 级设计的一部分。

---

## `max_turns`：为什么要限制一次输入内部跑多少轮

`run_query(...)` 外层是一个带 `turn_count` 的 while 循环。  
当达到上限后，会抛出 `MaxTurnsExceeded`。

这背后的意义非常现实：

- 防止 agent 卡在无限工具循环里；
- 防止一个 prompt 吞掉过多预算；
- 给 UI / runtime 一个明确的上界预期。

所以 `max_turns` 不是性能优化小参数，而是 agent harness 的治理边界之一。

---

## 用一张图串起来：一次完整 turn 内部发生了什么

```text
submit_message("请帮我分析这个仓库")
  ↓
QueryEngine 追加 user message
  ↓
run_query(...)
  ↓
[Turn 1]
  模型流式输出文本
  ↓
  assistant 发出 tool_use(Read, Bash)
  ↓
  engine 执行工具
  ↓
  生成 tool_result blocks
  ↓
  作为一条 user message 追加回去
  ↓
[Turn 2]
  模型读取 tool_result 后继续分析
  ↓
  若还需工具 → 再走一轮
  若不再需工具 → STOP
  ↓
QueryEngine 在 finally 里更新 session memory / durable memory
```

这张图很重要，因为它说明 OpenHarness 的 turn 结构是：

```text
用户一轮
= 多个内部 agent 子回合
```

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/engine/query_engine.py` | 会话控制层 | 历史消息、system prompt、memory、usage 由谁持有？ |
| `src/openharness/engine/query.py` | 底层 agent loop | 模型、工具、重试、compaction 如何循环？ |
| `src/openharness/engine/messages.py` | 消息模型 | text / image / tool_use / tool_result 如何统一表达？ |
| `src/openharness/engine/stream_events.py` | 事件模型 | 前端为什么能流式感知文本、工具和状态？ |
| `src/openharness/tools/base.py` | 工具抽象层 | tool.execute(...) 的统一接口是什么？ |
| `src/openharness/permissions/checker.py` | 权限判定 | 工具调用为什么不会裸跑？ |

---

## 相对上一章新增了什么

上一章 `s02` 讲的是“系统怎么装起来”。  
这一章开始回答“装起来之后，它怎么真的跑起来”。

也就是说，你现在的心智模型从：

- CLI 入口
- runtime 装配
- lifecycle

进一步推进到了：

- 会话状态在哪里；
- 一次用户输入如何触发多轮内部执行；
- 工具调用如何嵌入模型循环；
- engine 如何通过事件流暴露给 UI。

下一章就会进入另一个关键问题：  
既然模型行为如此依赖上下文，那 system prompt、context、memory 到底是如何拼起来并持续影响 loop 的？

---

## 常见误解

### 误解 1：`QueryEngine` 就是 agent loop 本身

不完全对。  
`QueryEngine` 更像会话控制器；真正的底层执行循环主要在 `run_query(...)`。

### 误解 2：assistant 一次输出就代表整个请求结束

不对。  
只有当 assistant 最终不再发出 `tool_use` 时，这次用户请求才算真正完成。

### 误解 3：工具执行只是模型旁边的辅助逻辑

也不对。  
工具执行是 agent loop 的正式阶段，并且被 hook、permission、schema、artifact、carry-over metadata 全链路包裹。

### 误解 4：事件流只是为了“打字机效果”

过于低估了。  
事件流不仅服务文本流式输出，还承担了工具状态、错误状态、压缩进度、系统通知的统一传递。

### 误解 5：session resume 只是把历史消息重新读回来

不够准确。  
恢复前还要做消息清洗，并在必要时通过 `continue_pending(...)` 把未完成的工具链继续跑完。

---

## 试一试

### 练习 1：画出一次 tool-aware turn 的最小循环

请自己画一条 6–10 步的链路，至少包含：

- `submit_message(...)`
- `run_query(...)`
- assistant message
- `tool_use`
- `tool_result`
- 下一轮 assistant

### 练习 2：回答 `QueryEngine` 与 `run_query(...)` 的分工

请尝试分别用一句话描述：

- 谁负责持有会话状态；
- 谁负责执行单次工具循环。

### 练习 3：思考为什么需要 `StreamEvent`

如果把现在的事件流改成“最后只返回一个完整字符串”，会失去哪些能力？

至少思考以下三个方面：

- UI 体验
- 工具可见性
- backend host / worker 复用

### 练习 4：思考为什么 `tool_result` 被包装成 `user` message

为什么不是把工具结果直接塞回 assistant 自己的消息里？  
这个设计和 provider 对 tool use 协议的要求有什么关系？

---

[目录](./README.md) | [上一章](./s02-cli-startup-and-runtime-assembly.md) | [下一章](./s04-prompt-context-and-memory.md)
