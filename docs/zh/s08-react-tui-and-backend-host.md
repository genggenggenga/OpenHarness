# s08 · React TUI and Backend Host / React TUI 与 Backend Host

[目录](./README.md) | [上一章](./s07-permissions-and-sandbox.md) | [下一章](./s09-tasks-and-background-workers.md)

> OpenHarness 的终端界面并不是“Python 顺手画几行字符”。  
> 它把 Python runtime 和 React/Ink 前端拆成两个进程，再用一条结构化协议把它们接起来。

<p align="center">
  <img src="../../assets/landing.png" alt="OpenHarness React TUI and Backend Host" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 的默认交互界面为什么不是直接在 Python 里渲染？
- `run_repl(...)`、`run_backend_host(...)`、`launch_react_tui(...)` 分别负责什么？
- React/Ink 前端和 Python backend 之间是怎么通信的？
- `FrontendRequest` 与 `BackendEvent` 为什么是这一层的关键契约？
- permission modal、edit approval、question prompt 为什么能出现在前端，但语义仍然属于 backend/runtime？
- task worker、backend-only mode、默认 REPL 三种运行方式有什么关系？

---

## 问题：为什么 agent runtime 做到这里还不够

到上一章为止，我们已经知道 OpenHarness 有：

- runtime assembly；
- query loop；
- prompt/context/memory；
- tools / commands / hooks / plugins；
- permissions / sandbox。

如果系统只打算做一个“脚本式 CLI”，这些能力已经够了。  
但 OpenHarness 明显想要的是更强的终端交互体验：

- 流式显示 assistant 文本；
- 在工具执行时显示状态；
- 弹出 permission / question / edit approval 交互；
- 展示 task、MCP、bridge session 等状态面板；
- 在不破坏 runtime 主逻辑的前提下复用同一套 backend 给不同入口。

这就带来一个新的架构问题：

```text
runtime 很复杂
+ UI 交互也很复杂
= 是否应该混在同一个进程里直接写死？
```

OpenHarness 的答案是否定的。

---

## 先建立直觉：这不是“一个 CLI”，而是“前后端分离的终端应用”

先看最重要的关系：

```text
用户打开 oh
  ↓
run_repl(...)
  ↓
launch_react_tui(...)
  ↓
React/Ink frontend 进程启动
  ↓
frontend 再拉起 python -m openharness --backend-only
  ↓
React frontend 通过 stdin/stdout 与 Python backend 通信
  ↓
backend 驱动真正的 runtime / QueryEngine / tools
```

所以默认的 OpenHarness 终端体验，本质上不是：

```text
一个 Python 进程既跑 runtime 又负责终端渲染
```

而是：

```text
Python backend 负责语义与执行
React/Ink frontend 负责交互与渲染
```

这就是本章的核心。

---

## 解决方案：把 UI 层拆成“Python backend host + React/Ink frontend”

OpenHarness 在 `src/openharness/ui/` 这一层把终端应用拆成了三部分：

| 组件 | 主要职责 | 关键文件 |
| --- | --- | --- |
| 入口调度层 | 决定走默认 REPL、backend-only、task worker、print mode | `src/openharness/ui/app.py` |
| Python backend host | 构建 runtime、处理用户请求、输出结构化事件 | `src/openharness/ui/backend_host.py` |
| React/Ink frontend | 渲染终端 UI、收集输入、显示 modal 和状态 | `frontend/terminal/src/index.tsx` |

中间靠一条结构化协议粘合：

- 前端发 `FrontendRequest`
- 后端发 `BackendEvent`

这些类型定义在：

- `src/openharness/ui/protocol.py`

所以 OpenHarness 的 UI 分层可以先压缩成：

```text
App entrypoints
  ↓
React launcher
  ↓
Python backend host  ←→  React/Ink frontend
  ↓
RuntimeBundle / QueryEngine / tools / permissions
```

---

## `run_repl(...)`：默认交互入口其实是一个分流器

`src/openharness/ui/app.py:40` 的 `run_repl(...)` 是默认交互模式入口。  
它不是直接启动 QueryEngine，而是先判断当前应该走哪条 UI 路径。

关键分支大致是：

```python
async def run_repl(..., backend_only: bool = False, ...) -> None:
    if backend_only:
        await run_backend_host(...)
        return

    exit_code = await launch_react_tui(...)
    if exit_code != 0:
        raise SystemExit(exit_code)
```

这说明：

- 默认 `oh` 进入的是 React TUI；
- `--backend-only` 则直接进入 Python backend host；
- `run_repl(...)` 本身更像“入口调度器”，不是最终 UI 实现。

### 为什么这一点重要

它意味着：

- OpenHarness CLI 并没有把某一种 UI 写死到 engine 上；
- 同一个 runtime 可以被不同 UI 入口复用；
- frontend/backend 的边界是在 `run_repl(...)` 之前就明确建立的。

---

## `run_task_worker(...)`：为什么还需要一个“不走 React TUI”的入口

`src/openharness/ui/app.py:92` 的 `run_task_worker(...)` 是另一个很关键的入口。  
它的定位不是给人交互，而是给后台 agent worker / teammate subprocess 用。

### 它解决什么问题

某些场景下，OpenHarness 需要启动一个 headless agent worker：

- 没有控制 TTY；
- 不需要 React UI；
- 只需要从 stdin 读一条输入，跑一轮 runtime，再结束。

所以它显式绕开了 React/Ink 路径。

### 关键行为

它会：

1. `build_runtime(...)`
2. `start_runtime(bundle)`
3. 从 stdin 读一条输入
4. 用 `handle_line(...)` 处理
5. 一次处理完后退出
6. `close_runtime(bundle)`

而且它还会把 coordinator/teammate 发来的 JSON payload 归一化：

```python
def _decode_task_worker_line(raw: str) -> str:
    ...
    if isinstance(payload, dict):
        text = payload.get("text")
```

这说明 task worker mode 不是“精简 REPL”，而是专门针对后台任务场景的执行入口。

### 测试如何验证这点

`tests/test_ui/test_react_launcher.py:87` 之后有两组很典型的测试：

- `test_run_task_worker_reads_one_shot_json_line`
- `test_run_task_worker_decodes_multiline_json_payload`

它们说明后台 worker 接收的 stdin 不一定是纯文本，也可能是 coordinator/teammate 传来的 JSON message。

---

## `run_print_mode(...)`：另一种“不需要 TUI”的输出路径

`src/openharness/ui/app.py:177` 的 `run_print_mode(...)` 是非交互模式。  
它适合：

- 一次性 prompt；
- 脚本调用；
- `-p` / dry-run 类场景；
- 文本或 JSON 流输出。

### 它和默认 REPL 的区别

默认 REPL 是：

- 长会话；
- 前后端分离；
- 面向人类终端交互。

print mode 则是：

- 单次提交；
- 不走 React TUI；
- 直接把 `StreamEvent` 转成 stdout/stderr。

所以 `ui/app.py` 其实在定义三种完全不同的交互模型：

| 模式 | 面向对象 | 是否用 React TUI |
| --- | --- | --- |
| `run_repl(...)` | 人类交互式终端 | 是（默认） |
| `run_task_worker(...)` | 后台 worker / teammate | 否 |
| `run_print_mode(...)` | 脚本 / 单次执行 | 否 |

这也解释了为什么 UI 不能简单理解成“一个终端外壳”。

---

## `launch_react_tui(...)`：真正把前端和后端串起来的启动器

如果 `run_repl(...)` 选择默认 UI 路径，就会进入：

- `src/openharness/ui/react_launcher.py:116`

这个函数的核心职责不是运行 runtime，而是：

> 启动 React 前端，并把“它应该如何启动 Python backend”这件事一起交给前端。

### 关键流程

可以压缩成：

```text
找到 frontend/terminal 目录
  ↓
必要时安装 node_modules
  ↓
构造 backend command
  ↓
把 frontend config 放进环境变量 OPENHARNESS_FRONTEND_CONFIG
  ↓
启动 tsx src/index.tsx
```

### `build_backend_command(...)`

`src/openharness/ui/react_launcher.py:81` 的 `build_backend_command(...)` 会组装一条命令：

```python
command = [sys.executable, "-m", "openharness", "--backend-only"]
```

然后根据参数继续附加：

- `--cwd`
- `--model`
- `--max-turns`
- `--effort`
- `--base-url`
- `--system-prompt`
- `--api-key`
- `--api-format`
- `--permission-mode`

这意味着 React frontend 并不直接 import Python runtime；  
它拿到的是“如何启动 backend host 的命令”。

### 为什么这很重要

这是一种很典型的进程边界设计：

```text
frontend 不直接嵌入 backend 对象
而是通过 subprocess + 协议对接
```

这样做的好处包括：

- 前端和后端实现语言可以不同；
- backend 保持纯 Python runtime 语义；
- frontend 崩了不一定拖垮 backend 逻辑设计；
- 测试和打包边界更清晰。

---

## `OPENHARNESS_FRONTEND_CONFIG`：为什么不用 CLI 参数直接塞给前端

`src/openharness/ui/react_launcher.py:149` 之后会把前端配置序列化到环境变量：

```python
env["OPENHARNESS_FRONTEND_CONFIG"] = json.dumps(
    {
        "backend_command": build_backend_command(...),
        "initial_prompt": prompt,
        "theme": _resolve_theme(),
    }
)
```

而 `frontend/terminal/src/index.tsx:40` 会直接读：

```ts
const config = JSON.parse(process.env.OPENHARNESS_FRONTEND_CONFIG ?? '{}') as FrontendConfig;
```

### 这说明什么

React frontend 的启动输入不是一串随意环境假设，而是一个显式配置对象。  
它至少包含：

- backend command
- initial prompt
- theme

这让 frontend 启动变得更像一个应用 bootstrapping 过程，而不是“猜当前 shell 状态”。

---

## `frontend/terminal/src/index.tsx`：前端入口真正关心什么

很多人会直觉以为前端入口最重要的是“怎么 render App”。  
但读 `frontend/terminal/src/index.tsx` 会发现，它有大量代码在处理终端环境本身。

### 入口很短，但边界感很强

核心行其实只有：

```ts
render(<App config={config} />, {stdin: stdinStream});
```

但为了让这句成立，前面做了很多终端兼容工作。

### 1. 防止 EIO / EAGAIN 把前端打崩

入口文件一开始就处理：

- `process.stdin.on('error', ...)`
- `process.on('uncaughtException', ...)`
- 包装 `process.stdin.setRawMode(...)`

特别处理：

- `EIO`
- `EAGAIN`

源码注释明确说明这些问题会出现在：

- SSH
- tmux
- Docker
- WSL / Windows 的一些 process-spawning 链路

这说明 React/Ink 前端不是“理想环境玩具”，而是专门为真实终端环境做了防御性处理。

### 2. 丢失 TTY 时尝试直接打开 `/dev/tty`

当 `process.stdin.isTTY` 为假时，代码会尝试：

```ts
ttyFd = fs.openSync('/dev/tty', 'r');
const ttyStream = new tty.ReadStream(ttyFd);
```

为什么要这么做？

因为 Ink 的 `useInput` 需要 raw-mode TTY。  
如果 npm/tsx/node 的启动链把 stdin 弄丢了，前端虽然活着，但交互会失效。

所以这里不是“输入来源切换”的小技巧，而是在保障：

```text
React/Ink 前端真的还能拿到一个可交互的终端
```

### 3. 退出时恢复光标

入口还会在 exit / SIGINT / SIGTERM 时调用 `restoreTerminal()`：

```ts
process.stdout.write('\x1B[?25h\n');
```

这类细节很小，但对 CLI 产品体验非常重要。  
它说明前端不是只负责渲染组件，也负责把宿主终端恢复成正常状态。

---

## `protocol.py`：前后端通信真正的契约层

如果说 launcher 建立了两个进程之间的连接，那么：

- `src/openharness/ui/protocol.py`

定义的就是两边真正共享的数据语言。

这里最重要的两个模型是：

- `FrontendRequest`
- `BackendEvent`

你可以把它们理解成：

```text
FrontendRequest = 前端对 backend 发出的动作请求
BackendEvent    = backend 对 frontend 发出的状态/结果事件
```

---

## `FrontendRequest`：前端能要求 backend 做什么

`src/openharness/ui/protocol.py:37` 定义 `FrontendRequest`。  
它的 `type` 是一个受限枚举：

- `submit_line`
- `permission_response`
- `question_response`
- `list_sessions`
- `select_command`
- `apply_select_command`
- `interrupt`
- `shutdown`

### 这说明什么

React frontend 并不是“自由调用 backend 任意函数”。  
它能做的事是被协议约束好的。

例如：

- 用户提交一行输入 → `submit_line`
- 用户在 permission modal 点允许/拒绝 → `permission_response`
- 用户回答问题 → `question_response`
- 用户中断当前请求 → `interrupt`

所以这是一种标准的命令式协议设计，而不是共享内存式集成。

### 图片为什么也走协议

`FrontendRequest` 还定义了：

- `images: list[FrontendImageAttachment]`

而 `FrontendImageAttachment` 会校验：

- `media_type` 必须以 `image/` 开头
- `data` 不能为空

这说明截图/粘贴图片能力不是前端私有行为，而是：

```text
前端把图片打包进协议
backend 再把它转换成 ConversationMessage / ImageBlock
```

`tests/test_ui/test_react_backend.py:79` 之后专门测了：

- 能接受 image attachment
- 会拒绝 `text/plain` 这类假图片

这让多模态输入也被纳入了统一协议边界。

---

## `BackendEvent`：backend 不是返回一个字符串，而是持续推送事件

`src/openharness/ui/protocol.py:90` 的 `BackendEvent` 非常关键。  
它的 `type` 包含：

- `ready`
- `state_snapshot`
- `tasks_snapshot`
- `transcript_item`
- `compact_progress`
- `assistant_delta`
- `assistant_complete`
- `line_complete`
- `tool_started`
- `tool_completed`
- `clear_transcript`
- `modal_request`
- `select_request`
- `todo_update`
- `plan_mode_change`
- `swarm_status`
- `error`
- `shutdown`

### 这背后的设计思想

这和第三章里的 `StreamEvent` 非常相似，但层级不同：

| 层 | 事件模型 | 作用 |
| --- | --- | --- |
| engine 内部 | `StreamEvent` | runtime 内部流式执行事件 |
| UI 协议层 | `BackendEvent` | 发给 React frontend 的渲染/交互事件 |

换句话说：

```text
StreamEvent 不是直接给前端看的
backend host 会把它翻译成 BackendEvent
```

这样做的好处是：

- engine 不需要知道前端 UI 长什么样；
- frontend 不需要理解 provider / query loop 内部细节；
- 中间有一层专门做“运行时事件 → UI 协议事件”的翻译。

---

## `ReactBackendHost`：真正驱动这条协议的人

`src/openharness/ui/backend_host.py:73` 的 `ReactBackendHost` 是本章最核心的类型。  
如果你要用一句话概括它：

> 它是 Python runtime 在 React TUI 世界里的代理宿主。

### 初始化时维护了哪些状态

从构造函数可以看到，它至少维护：

- `_request_queue`
- `_permission_requests`
- `_edit_approval_requests`
- `_question_requests`
- `_permission_lock`
- `_active_request_task`
- `_last_tool_inputs`
- `_edit_always_approved`

这说明 backend host 不只是“读一行 JSON，回一行 JSON”。  
它还要管理：

- 当前活跃请求；
- 哪些 modal 正在等待回应；
- 最近工具输入，用于 richer event emission；
- busy / interrupt / approval 状态。

---

## `ReactBackendHost.run()`：backend host 的主循环长什么样

`src/openharness/ui/backend_host.py:92` 之后的 `run()`，基本上就是整个后端主循环。

可以压缩成这样：

```text
build_runtime(...)
  ↓
start_runtime(...)
  ↓
emit BackendEvent.ready(...)
  ↓
启动 _read_requests() 后台读取 stdin
  ↓
主循环从 _request_queue 取 FrontendRequest
  ├─ shutdown → 结束
  ├─ interrupt → 取消活跃请求
  ├─ list_sessions → 返回选择数据
  ├─ select_command / apply_select_command → 驱动命令选择流
  └─ submit_line → 进入 _process_line(...)
  ↓
close_runtime(...)
```

### 为什么它不是直接把 stdin/stdout 接到 runtime

因为 runtime 本身只理解：

- prompt
- tool
- stream events
- permission prompt
- ask user prompt

它并不理解：

- modal request id
- frontend selection menu
- transcript item
- UI state snapshot

所以 backend host 的工作就是：

```text
把 runtime 语义翻译成前端能消费的协议
把前端交互翻译回 runtime 能理解的回调
```

---

## `_process_line(...)`：一条用户输入如何走进 runtime

`src/openharness/ui/backend_host.py:250` 的 `_process_line(...)` 很值得细看。

它主要做几件事：

1. 把用户输入和图片转成 `ConversationMessage`
2. 先发一条 `transcript_item(role="user")`
3. 调用 `handle_line(...)`
4. 在 `render_event(...)` 里把 `StreamEvent` 翻译成 `BackendEvent`
5. 结束后发：
   - `state_snapshot`
   - `tasks_snapshot`
   - `line_complete`

### `StreamEvent` 到 `BackendEvent` 的翻译

这里能看到非常明确的映射关系：

- `AssistantTextDelta` → `assistant_delta`
- `CompactProgressEvent` → `compact_progress`
- `AssistantTurnComplete` → `assistant_complete`
- `ToolExecutionStarted` → `tool_started`
- `ToolExecutionCompleted` → `tool_completed`
- `ErrorEvent` → `error` + system transcript
- `StatusEvent` → system transcript

这说明 backend host 不是旁观者，而是 UI 事件翻译器。

### 为什么 `tool_started` / `tool_completed` 这么重要

因为前端不只是要显示 assistant 文本，还要可视化 agent 行为。  
所以 backend host 会把：

- 工具名
- 工具输入
- 工具输出
- 错误状态

都编码成事件。

这和第三章里强调的“工具执行是 agent loop 的正式阶段”完全一致，只不过这里被进一步投影到了 UI 层。

---

## permission modal、question modal、edit approval 为什么还能保持 backend 语义

这一点很关键，也和第三、七章呼应。

你会在 `ReactBackendHost.run()` 的 `build_runtime(...)` 调用里看到：

- `permission_prompt=self._ask_permission`
- `ask_user_prompt=self._ask_question`
- `edit_approval_prompt=self._ask_edit_approval`

这说明：

- 何时需要 permission，不是前端决定；
- 何时需要问问题，不是前端决定；
- 何时需要 edit approval，也不是前端决定。

真正的决定仍然在 engine/runtime。  
前端只是负责把 backend 发来的 modal request 显示出来，并把回答再送回来。

### 这就是“UI 负责显示，engine 负责语义”的又一个例子

和前面章节里提过的原则一致：

```text
交互呈现属于 UI
何时必须交互属于 runtime / engine
```

### 测试如何验证这个回路

`tests/test_ui/test_react_backend.py:163` 之后有两组关键测试：

- `test_read_requests_resolves_permission_response_without_queueing`
- `test_read_requests_resolves_edit_approval_response_without_queueing`

它们说明：

- frontend 的回应会按 `request_id` 回填给正确的 future；
- 这些响应不是普通 submit_line，而是专门走 modal resolution 路径。

这正是 structured protocol 的价值。

---

## `_read_requests()`：为什么 interrupt 和 permission response 不进入普通队列

`src/openharness/ui/backend_host.py:190` 的 `_read_requests()` 负责从 stdin 持续读取前端请求。  
这里有一个很重要的设计：

- 普通请求进入 `_request_queue`
- 某些请求会被“就地消化”

例如：

- `permission_response`
- `question_response`
- `interrupt`

### 为什么要这样做

因为这些不是新的业务动作，而是对当前运行态的即时反馈。

比如：

- permission response 是在回答一个未决 modal；
- interrupt 是在取消当前 active request；
- question response 是在完成 ask-user future。

如果把它们也塞进普通 submit 队列，会把时序关系弄乱。

所以这里体现了一个很清晰的协议分层：

```text
有些消息是“新请求”
有些消息是“对当前请求的控制/回应”
```

`tests/test_ui/test_react_backend.py:227` 的 `test_read_requests_interrupt_cancels_active_request` 就在验证这点。

---

## backend host 为什么还要发 `state_snapshot` 和 `tasks_snapshot`

如果前端只渲染 transcript，其实不用这两类事件。  
但 OpenHarness 前端显然不是普通聊天窗口，它还要显示会话状态。

`BackendEvent.ready(...)` 和后续的：

- `BackendEvent.state_snapshot(...)`
- `BackendEvent.tasks_snapshot(...)`
- `BackendEvent.status_snapshot(...)`

会把这些信息推给前端：

- 当前 model
- cwd
- provider
- auth status
- permission mode
- theme
- fast mode
- effort / passes
- MCP 连接状态
- task 列表
- bridge sessions
- commands

### 这说明什么

这说明 React TUI 前端看到的不只是“对话文本”，而是整个 runtime 当前状态的一个镜像视图。

所以 backend host 的角色比“消息代理”更强，它更像：

```text
runtime state broadcaster
+ transcript event translator
+ modal coordinator
```

---

## 图片输入是怎么从前端一路走到 ConversationMessage 的

这条链很适合帮助你理解“前后端协议”与“engine 消息模型”的接缝。

```text
frontend 粘贴图片
  ↓
FrontendImageAttachment(media_type, data, source_path)
  ↓
FrontendRequest(type="submit_line", images=[...])
  ↓
ReactBackendHost._process_line(...)
  ↓
_build_user_message_with_images(...)
  ↓
ConversationMessage + ImageBlock
  ↓
handle_line(...)
  ↓
QueryEngine / run_query(...)
```

也就是说，前端只负责把图片打包进协议；  
真正把它接到 agent loop 消息模型里的，是 backend host。

这再次说明协议层和 engine 层分工很清楚。

---

## 为什么 `BackendEvent` 和第三章的 `StreamEvent` 不是重复设计

初看你可能会觉得：

```text
engine 已经有 StreamEvent
为什么还要再来一个 BackendEvent？
```

但它们解决的问题不同：

| 类型 | 面向对象 | 典型字段 | 作用 |
| --- | --- | --- | --- |
| `StreamEvent` | engine / runtime | assistant delta、tool started、error | 表达 agent loop 执行过程 |
| `BackendEvent` | React frontend | transcript item、modal、state snapshot | 表达终端 UI 需要渲染的事件 |

`BackendEvent` 比 `StreamEvent` 多出来的那些东西很说明问题：

- `modal_request`
- `select_request`
- `state_snapshot`
- `tasks_snapshot`
- `shutdown`

这些都不是 engine 应该关心的，而是 frontend/backend 边界上的 UI 语义。

所以这不是重复，而是一次非常必要的“协议投影”。

---

## 为什么 `react_launcher.py` 要特别处理 `tsx` 与 TTY

`src/openharness/ui/react_launcher.py:27` 的 `_resolve_tsx(frontend_dir)` 也很值得注意。  
源码注释已经把问题说得很清楚：

- 在 Windows / WSL 上，`npm exec -- tsx` 这条 wrapper 链经常会把 TTY stdin 继承搞坏；
- Ink 的 `useInput` 依赖 raw-mode stdin；
- 所以更好的做法是直接调用本地安装的 `tsx` binary。

函数的优先级是：

1. `frontend_dir/node_modules/.bin/tsx`
2. 全局 `tsx`
3. 最后才退回 `npm exec -- tsx`

这说明启动器的工作不只是“找个命令跑起来”，而是在努力保证：

```text
React TUI 启动后还能保有可靠的终端交互能力
```

这类代码常常是 CLI 产品里最容易被低估、但最体现成熟度的部分。

---

## 测试如何帮助你理解这一层

UI 分层最难的地方在于：代码跨语言、跨进程、跨协议。  
这时测试就变成理解架构的捷径。

### `tests/test_ui/test_react_backend.py`

这组测试帮助你理解：

- protocol 输入是否合法；
- image attachment 如何校验；
- permission mode 是否从入口传到 backend host；
- permission/edit approval/interruption 如何在 host 内部路由。

可以把它看成：

```text
backend protocol contract 的行为规格书
```

### `tests/test_ui/test_react_launcher.py`

这组测试帮助你理解：

- `build_backend_command(...)` 应该包含哪些 flag；
- `run_repl(...)` 默认走 React launcher；
- `run_print_mode(...)` 仍然正确把 cwd 传给 runtime；
- `run_task_worker(...)` 的 stdin 解码行为。

可以把它看成：

```text
UI 入口调度层的行为地图
```

这也是学习大型仓库的一个很实用技巧：

> 当一个子系统跨多个文件和运行态时，测试常常比实现更快暴露“作者认为真正重要的契约”。

---

## 把三种入口、两层协议、一套 runtime 串起来看

现在把这章内容压成一张总图：

```text
CLI / app entry
  ↓
run_repl(...) / run_task_worker(...) / run_print_mode(...)
  ↓
默认交互模式 → launch_react_tui(...)
                    ↓
                 React/Ink frontend
                    ↓ FrontendRequest / BackendEvent
                 ReactBackendHost.run()
                    ↓
                 build_runtime(...)
                    ↓
                 QueryEngine / run_query(...)
                    ↓
                 StreamEvent
                    ↓
                 backend host 翻译成 BackendEvent
                    ↓
                 frontend 渲染 transcript / modal / status
```

如果你把第三章和这一章放在一起看，关系就会特别清楚：

- 第三章解释 runtime 内部 agent loop 怎么跑；
- 这一章解释这个 loop 如何被投影成一个现代终端应用。

---

## 为什么说这是一种“backend host”而不是“前端壳子”

这两个名字听起来很像，但侧重点完全不同。

如果只是“前端壳子”，你会默认：

- 逻辑主要在前端；
- Python 只是个命令执行器；
- UI 负责主要控制流。

但 OpenHarness 其实是相反的：

- Python backend 持有 runtime 真正的执行语义；
- 前端只消费结构化事件并回传用户交互；
- backend host 是主控制面与协议桥。

所以更准确的心智模型应该是：

```text
OpenHarness terminal app
= 一个 Python agent runtime
+ 一个 React/Ink 交互层
+ 一条 JSON-lines 协议桥
```

这也解释了为什么文件名叫：

- `backend_host.py`
- `protocol.py`
- `react_launcher.py`

而不是简单的 `terminal_ui.py`。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/ui/app.py` | UI 入口分流器 | 默认 REPL、backend-only、task worker、print mode 如何分流？ |
| `src/openharness/ui/react_launcher.py` | React TUI 启动器 | 前端如何被启动，backend command 如何传给前端？ |
| `src/openharness/ui/backend_host.py` | Python backend host | runtime 如何通过协议驱动 React 前端？ |
| `src/openharness/ui/protocol.py` | 协议模型 | `FrontendRequest` 与 `BackendEvent` 具体长什么样？ |
| `frontend/terminal/src/index.tsx` | React/Ink 前端入口 | 前端如何启动、接收配置、处理 TTY 与终端恢复？ |
| `tests/test_ui/test_react_backend.py` | backend host 行为测试 | protocol、permission response、interrupt 等边界如何验证？ |
| `tests/test_ui/test_react_launcher.py` | launcher / app 入口测试 | launcher、print mode、task worker 的约定如何验证？ |

---

## 相对上一章新增了什么

上一章 `s07` 讲的是：

- tool 调用为什么不会失控；
- permission 与 sandbox 如何定义治理边界。

这一章补上的则是另一条重要链路：

- runtime 明明已经能跑，为什么还要拆出 frontend/backend；
- React TUI 到底如何和 Python engine 接线；
- 为什么 modal、状态面板、任务快照等体验可以存在，但 engine 语义仍保持在 backend。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
一个会调用工具的 runtime
```

进一步推进到了：

```text
一个前后端分离、事件驱动、协议化的终端 agent 应用
```

下一章就会继续往“后台执行面”展开：  
既然 UI 层已经能显示 task 和状态，那 OpenHarness 里的 task manager、background worker、任务快照与工具是怎么组织起来的？

---

## 常见误解

### 误解 1：React TUI 只是 Python CLI 上面套了一层皮

不对。  
它通过独立 frontend 进程、backend host 和协议模型与 runtime 对接。

### 误解 2：前端直接操作 QueryEngine

不对。  
前端只发送 `FrontendRequest`，真正接 runtime 的是 `ReactBackendHost`。

### 误解 3：permission modal 是前端自己决定何时弹出的

不对。  
何时需要 permission / question / edit approval 仍由 backend/runtime 决定，前端只负责展示与回传。

### 误解 4：`run_task_worker(...)` 只是另一个名字的 REPL

不对。  
它是面向后台任务和 teammate subprocess 的 headless worker 入口，刻意绕过 React TUI。

### 误解 5：`BackendEvent` 和 `StreamEvent` 是重复的数据结构

也不对。  
前者是 UI 协议事件，后者是 engine 内部执行事件，两者分属不同层。

---

## 试一试

### 练习 1：画出默认 REPL 的前后端链路

请至少包含以下节点：

- `run_repl(...)`
- `launch_react_tui(...)`
- `python -m openharness --backend-only`
- `ReactBackendHost`
- `QueryEngine`
- `BackendEvent`

### 练习 2：区分三种入口模式

请分别用一句话说明：

- `run_repl(...)`
- `run_task_worker(...)`
- `run_print_mode(...)`

重点说明它们是否面向人类交互、是否使用 React TUI。

### 练习 3：解释为什么需要协议层

为什么 OpenHarness 不让 React 前端直接调用 Python runtime 对象，而要专门定义：

- `FrontendRequest`
- `BackendEvent`

请至少从下面三个角度回答：

- 分层
- 复用
- 运行时边界

### 练习 4：思考一个排障问题

如果你发现前端能启动，但终端键盘输入失效，你会优先检查哪三件事？

提示：可以从下面几个词开始：

- `stdin.isTTY`
- `/dev/tty`
- `_resolve_tsx(...)`
- raw mode

---

[目录](./README.md) | [上一章](./s07-permissions-and-sandbox.md) | [下一章](./s09-tasks-and-background-workers.md)
