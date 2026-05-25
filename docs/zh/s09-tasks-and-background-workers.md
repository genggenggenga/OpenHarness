# s09 · Tasks and Background Workers / Tasks 与后台 Worker

[目录](./README.md) | [上一章](./s08-react-tui-and-backend-host.md) | [下一章](./s10-cron-and-scheduled-execution.md)

> OpenHarness 不只是“当前回合里调用一个工具”。  
> 当工作需要跨回合、异步、长时间运行时，它会把执行托管给 task manager，再用后台 worker 和任务工具把结果带回主会话。

<p align="center">
  <img src="../../assets/scene-agentloop.png" alt="OpenHarness Tasks and Background Workers" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 的 task system 到底在解决什么问题？
- `BackgroundTaskManager` 如何启动、跟踪、停止和重启后台任务？
- `TaskRecord` 为什么是这一层的核心数据模型？
- `local_bash`、`local_agent`、`remote_agent`、`in_process_teammate` 这些 task type 分别意味着什么？
- task tools 和 `agent` tool 是怎样接到同一套 task infrastructure 上的？
- `run_task_worker(...)` 为什么是后台 agent subprocess 的关键入口？
- coordinator mode 为什么还要专门 drain async agent tasks？

---

## 问题：为什么 agent 不能只靠“当前回合里同步执行工具”

到第八章为止，我们已经知道 OpenHarness 很擅长做这种事情：

- 当前 assistant 回合里调用一个工具；
- 立即得到结果；
- 再继续下一轮推理。

但真实工程里还有另一类工作根本不适合这么做：

- 长时间运行的 shell 命令；
- 需要异步完成的子 agent；
- 后台 worker 持续产生日志；
- 先启动、稍后再读取输出或继续发送 follow-up 的任务。

如果仍然把这类工作塞进“当前回合同步工具调用”，问题会立刻出现：

- 主会话会被长任务阻塞；
- 输出会不断挤占上下文；
- 子 agent 无法在主会话外持续运行；
- 任务完成后也缺少统一的状态和结果入口。

所以 OpenHarness 需要另一层基础设施：

```text
不是“执行一次工具”
而是“托管一个后台任务”
```

这就是 tasks subsystem 的意义。

---

## 先建立直觉：tool 是“动作”，task 是“被托管的运行单元”

先给出一个最关键的区分：

| 概念 | 核心问题 | 生命周期 |
| --- | --- | --- |
| Tool | 现在要执行什么动作？ | 通常是一轮内的即时动作 |
| Task | 这个后台工作如何被托管、跟踪和继续？ | 可跨回合、可异步、可稍后再读 |

换句话说：

```text
tool 像一次函数调用
task 像一个被系统管理的作业
```

### 一个典型例子

假设 assistant 想启动一个后台 agent：

1. `agent` tool 不会把整个子 agent 执行过程内联到当前回合；
2. 它会生成一个 `task_id`；
3. 后台 task manager 跟踪这个 subprocess；
4. 之后再通过 `task_output`、`task_stop`、`send_message` 等入口继续交互。

所以 task system 本质上是把“异步执行单元”从一次即时工具调用中拆出来，交给 runtime 托管。

---

## 解决方案：用 `BackgroundTaskManager` 托管后台 shell 和 agent subprocess

OpenHarness 这条链可以先压缩成这样：

```text
assistant / command / backend 想启动后台任务
  ↓
BackgroundTaskManager.create_shell_task(...) / create_agent_task(...)
  ↓
生成 TaskRecord
  ↓
启动 subprocess
  ↓
stdout/stderr 写入 output_file
  ↓
manager 持续跟踪 status / return_code / metadata
  ↓
TaskOutput / TaskStop / SendMessage / UI snapshots 读取和操作任务
```

这说明 task system 的核心不是某一个工具，而是：

- 一个运行时任务托管器；
- 一套稳定的数据模型；
- 一组围绕这个模型读写的工具和 UI 接口。

---

## `TaskRecord`：为什么它是这一章最重要的数据模型

`src/openharness/tasks/types.py:14` 定义了 `TaskRecord`：

```python
@dataclass
class TaskRecord:
    id: str
    type: TaskType
    status: TaskStatus
    description: str
    cwd: str
    output_file: Path
    command: str | None = None
    prompt: str | None = None
    created_at: float = 0.0
    started_at: float | None = None
    ended_at: float | None = None
    return_code: int | None = None
    metadata: dict[str, str] = field(default_factory=dict)
    env: dict[str, str] | None = None
    argv: list[str] | None = None
```

### 为什么这很关键

这说明 task system 不是“只有一个 task id”。  
每个后台任务都有一份完整的运行时记录：

- 它是什么类型；
- 在哪个目录运行；
- 输出落到了哪个文件；
- 什么时候开始、结束；
- 退出码是多少；
- 是否带自定义 metadata；
- 是 shell 命令还是 argv 直启。

所以 task record 其实就是后台任务的“控制面快照”。

### `TaskType` 和 `TaskStatus`

同文件还定义了：

```python
TaskType = Literal[
    "local_bash",
    "local_agent",
    "remote_agent",
    "in_process_teammate",
    "dream",
]

TaskStatus = Literal["pending", "running", "completed", "failed", "killed"]
```

这意味着 tasks subsystem 从一开始就不是只面向一种后台工作，而是统一管理多种模式。

---

## `BackgroundTaskManager`：后台任务真正由谁管理

`src/openharness/tasks/manager.py:49` 定义了 `BackgroundTaskManager`。  
如果用一句话概括它：

> 它是 OpenHarness 所有后台 subprocess task 的统一托管器。

从构造函数就能看出它维护了哪些核心状态：

- `_tasks`：`task_id -> TaskRecord`
- `_processes`：`task_id -> subprocess`
- `_waiters`：后台 wait/watch 协程
- `_output_locks`
- `_input_locks`
- `_generations`
- `_completion_listeners`

这说明它不是单纯的“启动命令工具”，而是一整套后台任务运行时。

---

## `create_shell_task(...)`：最基础的后台任务入口

`src/openharness/tasks/manager.py:61` 的 `create_shell_task(...)` 是最基础的启动接口。  
它支持两种模式：

- `command`: 走 shell-evaluated string
- `argv`: 直接 `create_subprocess_exec(*argv)`

### 为什么 `argv` 路径很重要

源码注释已经讲得非常清楚：

- 在 Windows / Git Bash 场景里，带 Windows 路径的可执行文件通过 shell 包装很容易出 quoting/exec 问题；
- 直接走 `argv` 能绕过整类平台兼容问题。

也就是说，这不是“提供两种写法”的小便利，而是一个很实用的跨平台修复点。

### 启动时会做什么

这个方法会：

1. 生成 `task_id`
2. 创建 `output_file`
3. 构造 `TaskRecord`
4. 初始化 output/input locks
5. 调用 `_start_process(task_id)`

所以从任务被创建那一刻开始，它就已经进入 manager 的托管体系，而不是一个游离的 subprocess。

---

## `create_agent_task(...)`：为什么 local agent 本质上也是 task

`src/openharness/tasks/manager.py:114` 的 `create_agent_task(...)` 是另一个关键入口。  
它的定位不是“另一套独立 agent runtime”，而是：

> 把 local agent 也当作一种后台 task 来启动和跟踪。

### 它做了什么

如果调用方没有显式提供 `command` 或 `argv`，它会构造一个默认启动路径：

```python
argv = ["python", "-m", "openharness", "--api-key", effective_api_key]
```

必要时再追加：

- `--model`

然后它内部仍然是调用：

- `create_shell_task(...)`

接着把 `prompt` 写入 task stdin：

- `await self.write_to_task(record.id, prompt)`

### 这说明什么

这说明 local agent 并不是 tasks 之外的平行系统。  
它只是：

```text
一个会接收 prompt 的后台 task
```

这也是为什么 `agent` tool 最终能和 task tools 共用同一套基础设施。

---

## `_start_process(...)`：后台进程真正在哪里被拉起

`src/openharness/tasks/manager.py:290` 的 `_start_process(...)` 是 subprocess 真正被启动的地方。

它的核心逻辑是：

- 如果 task 有 `argv` → `asyncio.create_subprocess_exec(...)`
- 否则用 `create_shell_subprocess(...)`
- 把 process 塞进 `_processes`
- 启动一个 `_watch_process(...)` 协程

### 这里为什么还有 `generation`

你会看到它维护：

- `_generations[task_id]`

这是为了配合“任务重启”场景。  
如果一个 agent task 被 restart，旧的 watcher 完成时不能错误地覆盖新一代进程状态。

这是一种非常典型的后台 job runtime 技术细节：

```text
同一个 task_id 可能对应多代 subprocess
```

所以 generation 不是多余 bookkeeping，而是状态正确性的关键。

---

## `_watch_process(...)`：任务状态是怎样收尾的

`src/openharness/tasks/manager.py:249` 的 `_watch_process(...)` 负责在 subprocess 生命周期结束后做收尾。

它会：

1. 启动 `_copy_output(...)`
2. `await process.wait()`
3. 等 reader 完成
4. 关闭 stdin
5. 检查 generation 是否仍匹配
6. 更新：
   - `return_code`
   - `status`
   - `ended_at`
7. 通知 completion listeners
8. 从 `_processes` / `_waiters` 中移除

### 状态如何被决定

如果任务不是手动 killed：

- `return_code == 0` → `completed`
- 否则 → `failed`

如果是 `stop_task(...)` 结束的，则状态会先被标成：

- `killed`

所以 task 的 terminal status 不是靠猜，而是有明确的收尾逻辑。

---

## `_copy_output(...)`：为什么任务输出统一落到文件

`src/openharness/tasks/manager.py:273` 的 `_copy_output(...)` 会持续读取 subprocess 的 stdout，并追加到 `task.output_file`。

### 这一步的意义非常大

因为它让后台任务输出具备了几个重要特性：

- 不会无限挤进主会话上下文；
- 可以稍后再读；
- 可以被 UI、task tool、coordinator notification 复用；
- stdout/stderr 合并后更容易做“任务日志”视角的消费。

所以任务输出在 OpenHarness 中更像：

```text
artifact-like log file
而不是即时回灌给主模型的 tool output
```

这也是 task 和普通即时工具调用最大的差别之一。

---

## `write_to_task(...)`：为什么后台 agent 还能被继续对话

`src/openharness/tasks/manager.py:215` 的 `write_to_task(...)` 很关键。  
它说明 task system 不只是“启动后等结束”，还支持继续给任务发输入。

这条路径会：

1. 用 `_encode_task_worker_payload(data)` 序列化输入；
2. 获取可写 process；
3. 往 stdin 写入；
4. 必要时在写入失败后重启 agent task；
5. 再重试写入。

### 为什么这里要包 JSON line

`_encode_task_worker_payload(...)` 的注释已经说明了原因：

- worker 端是基于 `readline()` 协议读输入；
- 如果 prompt 自身有换行，就不能直接裸写；
- 所以会包装成：

```json
{"text": "..."}
```

这一步非常关键，因为它实际上定义了：

```text
task worker stdin 不是随意文本流
而是一种 line-framed protocol
```

### 测试如何验证

`tests/test_tasks/test_manager.py:185` 之后专门测了：

- multiline text 会被包装成 JSON
- 已经结构化的消息会被原样保留

这让后台 worker 既能吃普通 prompt，也能吃 coordinator/teammate 发来的结构化 follow-up。

---

## agent task 为什么会自动重启

`src/openharness/tasks/manager.py:346` 的 `_restart_agent_task(...)` 描述了一个非常有意思、也非常实用的机制。

场景是：

- 某个 `local_agent` / `remote_agent` / `in_process_teammate` task 已经退出；
- 但系统又要对它写 follow-up；
- manager 会重新启动它，并追加一条 restart notice。

它会更新：

- `metadata["restart_count"]`
- `metadata["status_note"] = "Task restarted; prior interactive context was not preserved."`

并在 log 文件里写入：

```text
[OpenHarness] Agent task restarted; prior interactive context was not preserved.
```

### 这个机制的意义

它承认了一个很现实的事实：

- subprocess worker 不是永恒常驻；
- follow-up 到来时，它可能已经结束；
- 与其报错，不如尽量恢复一个可继续写入的执行单元；
- 但也要明确告诉系统：之前的交互上下文并没有被保留下来。

这是一种很实在的工程取舍。

`tests/test_tasks/test_manager.py:68` 之后也验证了这条重启路径。

---

## task tools：为什么 tasks 也有一套围绕记录模型的工具面

OpenHarness 并没有把 task system 隐藏成 backend-only 内部实现。  
它同时暴露了一组 task tools，让模型或上层 runtime 能正式操作任务。

主要包括：

- `task_create`
- `task_list`
- `task_output`
- `task_stop`
- `task_update`

这些文件分别在：

- `src/openharness/tools/task_create_tool.py`
- `src/openharness/tools/task_list_tool.py`
- `src/openharness/tools/task_output_tool.py`
- `src/openharness/tools/task_stop_tool.py`
- `src/openharness/tools/task_update_tool.py`

---

## `task_create`：从工具面创建后台任务

`src/openharness/tools/task_create_tool.py:23` 定义了 `TaskCreateTool`。  
它支持两种主要类型：

- `local_bash`
- `local_agent`

行为非常直接：

- `local_bash` → `manager.create_shell_task(...)`
- `local_agent` → `manager.create_agent_task(...)`

这说明 tool 层并不自己实现后台执行；  
它只是把用户/模型意图翻译成 manager 调用。

也就是说：

```text
task tool 是 control surface
manager 才是 execution runtime
```

---

## `task_output` / `task_list` / `task_stop` / `task_update`

这一组工具共同构成了 task system 的日常操作面。

### `task_output`

`src/openharness/tools/task_output_tool.py:18`：

- 只读工具；
- 通过 `read_task_output(task_id, max_bytes=...)` 读取日志尾部。

这说明任务输出不是“订阅式流媒体”接口，而是一个可按需读取的日志尾部视图。

### `task_list`

`src/openharness/tools/task_list_tool.py:17`：

- 只读工具；
- 可以按 `status` 过滤；
- 返回 `task.id task.type task.status task.description` 列表。

### `task_stop`

`src/openharness/tools/task_stop_tool.py:17`：

- 调用 `manager.stop_task(...)`；
- 把运行中的后台任务终止掉。

### `task_update`

`src/openharness/tools/task_update_tool.py:20`：

- 不是改执行逻辑；
- 而是更新 coordination metadata：
  - `description`
  - `progress`
  - `status_note`

这说明 task system 除了管理运行状态，还支持一层“面向 UI/协作的任务说明信息”。

---

## `agent` tool：为什么它最终也依赖 task manager

`src/openharness/tools/agent_tool.py:38` 的 `AgentTool` 非常值得和 task system 放在一起看。

它的关键设计在于：

> `agent` tool 并不是直接开一个内存内 worker，而是优先走 subprocess backend，让子 agent 成为 task-manager 可跟踪的任务。

源码里写得很明确：

```python
# Use subprocess backend so spawned agents are registered in
# BackgroundTaskManager and are pollable by the task tools.
```

### 这条链路是什么

```text
AgentTool.execute(...)
  ↓
get_backend_registry().get_executor("subprocess")
  ↓
SubprocessBackend.spawn(...)
  ↓
BackgroundTaskManager.create_agent_task(...)
  ↓
返回 task_id
```

所以 agent tool 的“后台 agent”能力，本质上是建立在 task manager 之上的。

### 为什么这很重要

因为如果 agent 不是 task-manager 托管的，就会出现很多问题：

- `task_output` 看不到它；
- `task_stop` 停不掉它；
- UI task panel 不知道它存在；
- completion listener 无法统一触发。

`tests/test_tools/test_task_tools.py:103` 之后的回归测试正是在验证这一点。

---

## `SubprocessBackend`：swarm / teammate worker 如何接入 tasks

`src/openharness/swarm/subprocess_backend.py:28` 的 `SubprocessBackend` 是连接 swarm 与 tasks 的关键层。

它维护：

- `_agent_tasks: dict[agent_id, task_id]`

### `spawn(...)`

它会：

1. 构造 `agent_id = f"{name}@{team}"`
2. 继承必要 CLI flags / env vars
3. 生成 `--task-worker` 启动命令
4. 调用 `manager.create_agent_task(...)`
5. 记录 `agent_id -> task_id`

所以 subprocess backend 并不是绕开 task manager，而是专门通过它来实现 swarm teammate 的 subprocess 模式。

### `send_message(...)`

后续发消息时，它并不是直接和某个内存对象通信，而是：

- 先查 `_agent_tasks` 找到 `task_id`
- 再 `manager.write_to_task(task_id, json.dumps(payload))`

这说明 teammate message 的真正落点仍然是 task stdin 协议。

所以 swarm subprocess backend 和 task system 的关系可以理解成：

```text
swarm 提供 agent/team 语义
task manager 提供后台进程托管语义
```

---

## `run_task_worker(...)`：后台 subprocess 的另一端到底是谁

如果前面都是“主进程如何启动任务”，那么 `src/openharness/ui/app.py:92` 的 `run_task_worker(...)` 则是在解释：

> 被启动出来的 agent subprocess 自己在干什么。

### 关键定位

它是一个：

- stdin-driven
- headless
- one-shot worker

不会走 React TUI，也不需要控制 TTY。

### 关键流程

```text
build_runtime(...)
  ↓
start_runtime(bundle)
  ↓
从 stdin 读一行
  ↓
_decode_task_worker_line(...)
  ↓
handle_line(...)
  ↓
close_runtime(bundle)
```

这说明 task worker 本质上就是：

```text
一个被 task manager 托管的最小 runtime subprocess
```

### 为什么它和普通 REPL 不同

普通 REPL：

- 面向人类；
- 长会话；
- React TUI 前后端分离。

task worker：

- 面向后台系统；
- 一次读取一条 payload；
- 不需要 TUI；
- 处理完就退出。

所以它并不是另一个“简化终端模式”，而是专门为 background agent execution 设计的 worker protocol endpoint。

---

## UI 为什么能看到 task 列表

第八章我们提到 backend host 会往前端发状态快照。  
到了这一章，你就能看清 task 视图到底从哪里来。

### 协议层

`src/openharness/ui/protocol.py:70` 定义了 `TaskSnapshot`：

- `id`
- `type`
- `status`
- `description`
- `metadata`

它还提供：

- `TaskSnapshot.from_record(record)`

也就是说，UI 并不直接吃 `TaskRecord`，而是吃一个 UI-safe snapshot。

### backend host

`src/openharness/ui/backend_host.py` 会在多个时机发送：

- `BackendEvent.ready(... tasks=get_task_manager().list_tasks() ...)`
- `BackendEvent.tasks_snapshot(...)`

所以前端看到的 task panel，本质上是 task manager 当前状态的协议化投影。

### 这说明什么

说明 task system 不是一个“命令行里偶尔能查一下的后台黑盒”，而是 OpenHarness UI 的正式一部分。

---

## coordinator mode：为什么还要 drain async agent tasks

如果只有 task manager，你已经能：

- 启动后台 agent；
- 查状态；
- 读输出；
- 发 follow-up。

但 coordinator mode 还多一个需求：

> worker 完成后，结果要以 `<task-notification>` 的形式回到 coordinator 主对话里。

这就是 `src/openharness/ui/coordinator_drain.py` 的作用。

### 它做什么

关键函数包括：

- `pending_async_agent_entries(...)`
- `wait_for_completed_async_agent_entries(...)`
- `format_completed_task_notifications(...)`
- `drain_coordinator_async_agents(...)`

### 工作原理

可以压缩成：

```text
从 tool_metadata 里找 pending async agent entries
  ↓
轮询 task manager 看哪些 task 已 terminal
  ↓
读这些 task 的 output_file 尾部
  ↓
格式化成 <task-notification>
  ↓
作为 follow-up user message 再提交给 coordinator
```

这说明 coordinator mode 并没有发明第二套后台任务系统；  
它只是把 task manager 的 terminal-task 信息再转译成 coordinator loop 能理解的消息格式。

---

## completion listener：为什么 task system 还能驱动 hook / 上层通知

`BackgroundTaskManager.register_completion_listener(...)` 是另一个经常被低估的点。

它允许别的子系统注册一个 callback，在 task 到达 terminal state 时被触发。

### 一个典型用途

`src/openharness/tools/agent_tool.py:98` 之后就利用了这一点：

- 为 spawned subagent 注册 completion listener；
- task 完成后触发 `HookEvent.SUBAGENT_STOP`；
- 把 `agent_id`、`task_id`、`status`、`return_code` 等信息交给 hook system。

这说明 task system 不只是“后台进程池”，它还是：

```text
异步任务生命周期事件的发射器
```

这对于 hook、notification、UI 更新都非常关键。

---

## tests 为什么是学习 task system 的捷径

这一章涉及：

- subprocess
- stdin/stdout 协议
- task lifecycle
- agent backend
- UI snapshot

单看实现很容易散。  
这时测试就特别适合作为“行为地图”。

### `tests/test_tasks/test_manager.py`

这组测试重点验证：

- shell task 能启动并读到输出；
- agent task 能接收 prompt；
- multiline prompt 会被正确 framing；
- stopped agent task 可以重启；
- `env` 会传给 subprocess；
- `argv` 路径确实绕过 shell；
- completion listener 会被触发。

可以把它理解成：

```text
BackgroundTaskManager 的行为规格书
```

### `tests/test_tools/test_task_tools.py`

这组测试重点验证：

- task tools 能否真正操作 manager；
- `AgentTool` 是否走 subprocess backend；
- spawn 后返回的 `task_id` 是否真的可被 task tools 查询；
- swarm message path 是否也走 subprocess backend。

可以把它理解成：

```text
task tool surface 与 agent/swarm 接缝的规格书
```

---

## 用一张图串起来：后台任务的完整链路

```text
assistant / command / swarm 想启动后台工作
  ↓
TaskCreateTool / AgentTool / SubprocessBackend
  ↓
BackgroundTaskManager.create_shell_task(...) / create_agent_task(...)
  ↓
TaskRecord 建立
  ↓
_start_process(...)
  ↓
subprocess 在后台运行
  ↓
_copy_output(...) 把日志写到 output_file
  ↓
_watch_process(...) 更新 status / return_code
  ↓
TaskOutput / TaskList / UI snapshot / coordinator notification 消费结果
```

如果你把这一张图和前面三章拼起来，会更清楚：

- `s03` 解释同步 agent loop；
- `s08` 解释前后端终端 UI；
- `s09` 则补上“后台异步工作”这一整层。

---

## 为什么 task system 是 OpenHarness 架构里不可缺的一层

如果没有 tasks subsystem：

- 长任务只能阻塞当前回合；
- agent subprocess 没有统一 `task_id`；
- UI 无法显示后台任务状态；
- swarm/coordinator 无法稳定地把 worker 结果带回主对话；
- 任务日志没有统一落盘与读取路径。

所以这层不是“方便的附加功能”，而是让 OpenHarness 能从同步工具调用扩展到：

```text
异步执行
后台 worker
多 agent 协作
可恢复任务输出
```

的关键基础设施。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/tasks/types.py` | 任务数据模型 | `TaskRecord`、`TaskType`、`TaskStatus` 如何定义？ |
| `src/openharness/tasks/manager.py` | 后台任务托管器 | subprocess task 如何创建、跟踪、重启、停止？ |
| `src/openharness/tools/task_create_tool.py` | 任务创建工具 | tool 调用怎样启动后台 shell / agent 任务？ |
| `src/openharness/tools/task_output_tool.py` | 输出读取工具 | 任务日志怎样被按需读取？ |
| `src/openharness/tools/task_list_tool.py` | 列表工具 | 当前有哪些后台任务在运行或已完成？ |
| `src/openharness/tools/task_stop_tool.py` | 停止工具 | 后台任务怎样被显式终止？ |
| `src/openharness/tools/task_update_tool.py` | 元信息更新工具 | progress / status_note / description 如何更新？ |
| `src/openharness/tools/agent_tool.py` | 后台 agent 入口 | spawned agent 为什么最终也成为 task-manager 托管任务？ |
| `src/openharness/swarm/subprocess_backend.py` | swarm subprocess 后端 | teammate subprocess 如何复用 task manager？ |
| `src/openharness/ui/app.py` | worker 入口 | `run_task_worker(...)` 如何作为后台 subprocess 的 runtime 入口？ |
| `src/openharness/ui/coordinator_drain.py` | coordinator 异步收尾 | async worker 完成后如何转成 `<task-notification>`？ |
| `tests/test_tasks/test_manager.py` | manager 行为测试 | task lifecycle 和 worker protocol 的关键边界是什么？ |
| `tests/test_tools/test_task_tools.py` | tool 接缝测试 | task tools 与 agent/swarm 后端如何协作？ |

---

## 相对上一章新增了什么

上一章 `s08` 讲的是：

- React/Ink frontend
- Python backend host
- UI 协议层
- 为什么终端应用要前后端分离。

这一章补上的则是：

- 后台运行单元如何被正式托管；
- task manager 如何把 subprocess、日志、状态、follow-up 输入统一起来；
- agent/swarm/coordinator 为什么都要落到这层。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
一个会交互、会调用工具的终端 agent
```

进一步推进到了：

```text
一个同时支持同步回合与异步后台任务的 agent runtime
```

下一章就会继续往“定时与调度”推进：  
既然后台任务已经能被托管，那 cron / scheduled execution 又是怎么把“未来某个时间再做一次事情”接进这套 runtime 的？

---

## 常见误解

### 误解 1：task 就是另一个名字的 tool

不对。  
tool 是动作入口，task 是被 runtime 托管的后台执行单元。

### 误解 2：后台 agent 和普通 task 是两套独立系统

不对。  
`local_agent` / `remote_agent` 最终也通过 `BackgroundTaskManager` 托管。

### 误解 3：任务输出会自动回灌进当前主会话上下文

不对。  
任务输出首先落到 `output_file`，之后再由 task tools、UI 或 coordinator notification 按需消费。

### 误解 4：`run_task_worker(...)` 只是一个隐藏版 REPL

不准确。  
它是专门面向后台 subprocess worker 的 headless、stdin-driven runtime 入口。

### 误解 5：重启 agent task 说明之前上下文会完整保留

不对。  
源码会明确写入 restart notice，并把 `status_note` 设为“prior interactive context was not preserved”。

---

## 试一试

### 练习 1：区分 tool 与 task

请分别用一句话解释：

- tool 在回答什么问题；
- task 在回答什么问题。

### 练习 2：画出后台 agent 的最小链路

请至少包含以下节点：

- `AgentTool`
- `SubprocessBackend`
- `BackgroundTaskManager.create_agent_task(...)`
- `run_task_worker(...)`
- `task_output`

### 练习 3：解释为什么任务输出要落文件

请至少从下面三个角度回答：

- 主会话上下文预算
- 稍后读取
- UI / coordinator 复用

### 练习 4：思考一个排障问题

如果你发现一个后台 agent 确实被 spawn 了，但 `task_output` 总是拿不到它的结果，你会优先检查哪三件事？

提示：可以从这些词开始：

- subprocess backend
- `task_id`
- `output_file`
- `_watch_process(...)`
- terminal status

---

[目录](./README.md) | [上一章](./s08-react-tui-and-backend-host.md) | [下一章](./s10-cron-and-scheduled-execution.md)
