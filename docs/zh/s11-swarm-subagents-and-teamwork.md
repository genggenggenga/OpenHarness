# s11 · Swarm, Subagents, and Teamwork / Swarm、多子代理与团队协作

[目录](./README.md) | [上一章](./s10-cron-and-scheduled-execution.md) | [下一章](./s12-ohmo-as-an-app-on-top.md)

> OpenHarness 不只会“再开一个后台 agent”。  
> 当系统需要多个 agent 彼此分工、互相通信、共享团队状态时，它会进入 swarm / teamwork 这一层：既要解决“谁来干活”，也要解决“这些 agent 如何作为一个团队被组织起来”。

<p align="center">
  <img src="../../assets/scene-swarm.png" alt="OpenHarness Swarm and Teamwork" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 里的 swarm 到底在解决什么问题？
- `agent` tool 启动的 subagent，和 swarm teammate 是什么关系？
- 为什么说 teammate backend 是“执行后端”，而 team lifecycle 是“团队数据面”？
- `subprocess`、`in_process`、`tmux`、`iterm2` 这些 backend type 各自意味着什么？
- 团队成员、团队文件、mailbox、worktree 是怎么拼起来的？
- `BackendRegistry` 为什么要做 auto-detection，而不是把 backend 写死？
- swarm 这一层与上一章的 tasks system 是怎样接上的？

---

## 问题：为什么“能 spawn 一个 agent”还不等于“能做多 agent 协作”

到上一章为止，我们已经知道 OpenHarness 能做很多异步事情：

- 启动后台 agent task；
- 为它分配 `task_id`；
- 稍后读取输出；
- 在任务完成时发回通知。

但如果你要做的不是“再开一个后台 worker”，而是：

- 开三个不同角色的 agent；
- 让它们属于同一个 team；
- 让 leader 能向某个 teammate 发消息；
- 让 teammate 保持自己的身份、权限模式、颜色、工作目录；
- 必要时在独立 worktree 或独立 pane 里工作；
- 最后把整个 team 生命周期一起收尾；

那么 task system 本身就不够了。

它解决的是：

```text
一个后台执行单元如何被托管？
```

而 swarm / teamwork 还要再解决：

```text
多个执行单元如何组成一个团队，并在团队语义下协作？
```

这就是本章要补上的层。

---

## 先建立直觉：subagent 是“单个代理实例”，swarm 是“团队运行模型”

先把两个很容易混淆的概念分开：

| 概念 | 核心问题 | 关注点 |
| --- | --- | --- |
| Subagent | 再启动一个 agent 去干某件事 | 单个代理实例 |
| Swarm / Teamwork | 多个 agent 如何协作、分工、通信、管理生命周期 | 团队级运行模型 |

换句话说：

```text
subagent 像一个新同事
swarm 像整个项目组
```

### 一个典型例子

假设 leader 想把一项工作拆成：

- researcher：搜信息
- reviewer：给变更把关
- tester：跑验证

如果只是上一章的 task 思路，你最多能做到：

- 启动三个后台 task。

但 swarm 还要再补上：

- 这三个人属于同一个 team；
- 每个人有独立身份（`agent_id` / `name` / `color` / `mode`）；
- leader 能继续向某个 teammate 发消息；
- 团队状态能持久化到磁盘；
- 团队目录、mailbox、worktree、pane 等资源能一起清理。

所以 swarm 不等于“启动多个 task”，而是：

> 在 task 之上再加一层团队协作语义。

---

## 解决方案：把 teamwork 拆成“团队数据面 + 执行后端 + 消息通道”三层

先把 OpenHarness 这一层压缩成一张图：

```text
leader / agent tool / coordinator
  ↓
构造 TeammateSpawnConfig
  ↓
BackendRegistry 选择执行 backend
  ├─ subprocess
  ├─ in_process
  ├─ tmux（pane backend）
  └─ iterm2（pane backend）
  ↓
team_lifecycle.py 维护 TeamFile / TeamMember / AllowedPath
  ↓
mailbox.py 负责 leader ↔ teammate 消息投递
  ↓
必要时 worktree.py 提供文件系统隔离
  ↓
任务结束后 cleanup_team_directories(...) / cleanup_session_teams(...)
```

这张图里已经能看出三层分工：

| 层 | 主要文件 | 职责 |
| --- | --- | --- |
| 团队数据面 | `src/openharness/swarm/team_lifecycle.py` | 团队文件、成员、允许路径、清理、持久化 |
| 执行后端面 | `src/openharness/swarm/registry.py`、`subprocess_backend.py`、`in_process.py` | 决定 agent 实际怎么跑 |
| 消息与协作面 | `src/openharness/swarm/mailbox.py` | leader 与 teammate 的消息投递 |

也就是说，swarm 不是一个单文件特性，而是一整套多 agent runtime surface。

---

## `BackendType`：为什么先从类型定义看起最省脑力

`src/openharness/swarm/types.py` 一开始就定义了这组后端类型：

```python
BackendType = Literal["subprocess", "in_process", "tmux", "iterm2"]
```

这非常关键，因为它直接告诉你：

OpenHarness 在 teammate execution 这件事上，并不预设只有一种运行方式。

### 这些类型分别意味着什么

| backend | 含义 | 典型特点 |
| --- | --- | --- |
| `subprocess` | 每个 teammate 是独立子进程 | 最稳定、跨平台、天然接到 tasks system |
| `in_process` | 每个 teammate 是当前进程里的 asyncio task | 更轻量，但需要上下文隔离 |
| `tmux` | teammate 运行在独立 tmux pane | 强可视化、偏终端协作 |
| `iterm2` | teammate 运行在 iTerm2 pane | Mac 原生 pane 体验 |

### 为什么这是一个重要的架构信号

这说明 OpenHarness 的 swarm 不是“某种具体 UI 技巧”，而是：

```text
team semantics
+ pluggable execution backends
```

也就是：

- 团队模型相对稳定；
- 真正怎么运行 teammate，则允许按环境切换。

---

## `TeammateSpawnConfig`：swarm 启动参数为什么比普通 task 更丰富

`src/openharness/swarm/types.py:257` 的 `TeammateSpawnConfig` 是多 agent 启动时的核心配置模型。  
它包含的不只是 prompt 和 cwd，而是：

- `name`
- `team`
- `prompt`
- `cwd`
- `parent_session_id`
- `model`
- `command`
- `system_prompt`
- `system_prompt_mode`
- `color`
- `permissions`
- `plan_mode_required`
- `allow_permission_prompts`
- `worktree_path`
- `session_id`
- `subscriptions`
- `task_type`

### 这说明什么

这说明 teammate spawn 不是“再起一个最小 worker”那么简单。  
它还要把下面这些协作维度一起打包：

- 这个 agent 属于哪个 team；
- 继承什么模型与系统提示；
- 颜色和身份如何显示；
- 是否需要 plan mode；
- 是否运行在 worktree 里；
- 后续订阅哪些主题；
- 在任务系统里记成什么 `task_type`。

也就是说，`TeammateSpawnConfig` 实际上是：

```text
agent execution config
+ team identity config
+ collaboration policy config
```

---

## `BackendRegistry`：为什么 swarm backend 不能写死

`src/openharness/swarm/registry.py` 的 `BackendRegistry` 是这一层的中枢。  
如果用一句话概括：

> 它负责把 backend type 名称映射成真正的执行器，并在必要时自动探测“当前最合适的 teammate backend”。

### 默认注册了什么

`_register_defaults()` 里会注册：

- `subprocess`
- `in_process`

测试 `tests/test_swarm/test_registry.py:16` 之后也明确验证了：

- `available_backends()` 至少包含 `subprocess` 和 `in_process`；
- `get_executor("subprocess")` 与 `get_executor("in_process")` 能取回对应执行器；
- `reset()` 会清空缓存并重新注册默认 backend。

### `detect_backend()` 在做什么

`detect_backend()` 的逻辑很直白：

1. 如果之前已经触发过 in-process fallback，就优先返回 `in_process`；
2. 如果当前就在 tmux 会话里，且 tmux backend 已注册，则返回 `tmux`；
3. 否则默认回到 `subprocess`。

也就是说它不是盲目追求“最炫的 backend”，而是在做一个很工程化的选择：

```text
优先选择当前环境真正稳定可用的后端
```

测试 `tests/test_swarm/test_registry.py:47` 之后也验证了：

- 不在 tmux 里时，默认会落到 `subprocess`；
- 检测结果会被缓存；
- `reset()` 之后可以重新探测。

### `detect_pane_backend()` 又在解决什么

这一层更偏“可视化 swarm 体验”。  
它的优先级大致是：

1. 如果当前就在 tmux 里，直接用 tmux；
2. 如果在 iTerm2 里并且有 `it2` CLI，就用 iTerm2；
3. 如果在 iTerm2 里但没有 `it2` CLI，而 tmux 可用，则回退到 tmux；
4. 如果既没有 iTerm2 可控能力，也没有 tmux，则报错并给出安装指导。

这说明 OpenHarness 的团队协作不是写死在某个 terminal 环境里的。  
它真正追求的是：

- 能用原生 pane 就用原生 pane；
- 不行就回退；
- 再不行就给出 setup 提示。

---

## `SubprocessBackend`：为什么它是 swarm 最稳的默认后端

`src/openharness/swarm/subprocess_backend.py` 的 `SubprocessBackend` 负责把 teammate 作为独立子进程拉起。

### 核心链路

```text
spawn(config)
  ↓
build_inherited_cli_flags(...)
  ↓
get_teammate_command()
  ↓
create_agent_task(...)
  ↓
记录 agent_id -> task_id
```

关键实现点在于：

- `agent_id = f"{config.name}@{config.team}"`
- 默认不是传 shell `command`，而是传 `argv`
- 最终通过 `BackgroundTaskManager.create_agent_task(...)` 托管

### 为什么默认优先走 `argv`

`tests/test_swarm/test_subprocess_backend.py:99` 之后专门测了一个非常具体的回归场景：

- Windows 路径的 Python 解释器如果被 shell 包一层，在 Git Bash 等环境里很容易 exec 失败；
- 所以 teammate spawn 必须优先走 `argv`，而不是 shell-evaluated `command`。

源码中的关键逻辑是：

```python
if command is None:
    extra_env = build_inherited_env_vars()
    teammate_cmd = get_teammate_command()
    if ...python...:
        argv = [teammate_cmd, "-m", "openharness", "--task-worker"] + flags
    else:
        argv = [teammate_cmd, "--task-worker"] + flags
```

### 这带来的意义

它说明 `SubprocessBackend` 并不是“把 prompt 丢给 shell”这么随意。  
它在认真处理：

- 跨平台 exec 稳定性；
- Python 解释器路径保真；
- CLI flags 继承；
- 任务系统接入。

### 它和 tasks system 的关系

这一点必须和上一章连起来看：

```text
swarm 提供 teammate 语义
subprocess backend 提供 spawn 适配
BackgroundTaskManager 提供进程托管
```

所以 subprocess teammate 的本质仍然是 task。  
只是它多了一个团队身份层。

### `send_message(...)` 在做什么

`SubprocessBackend.send_message(...)` 并不是直接调某个内存对象，
而是：

- 找到 `agent_id` 对应的 `task_id`
- 把结构化 payload 序列化成 JSON
- `manager.write_to_task(task_id, json.dumps(payload))`

这说明 subprocess teammate 后续收消息，底层仍然走的是：

```text
task stdin protocol
```

而不是另一套私有通道。

---

## `build_inherited_cli_flags(...)` 与 `build_inherited_env_vars()`：为什么 teammate 要继承 leader 的运行语义

`src/openharness/swarm/spawn_utils.py` 很值得单独看。  
它负责把 leader 当前会话中的关键运行条件传给新 teammate。

### `build_inherited_cli_flags(...)`

它会按情况转发：

- `--model`
- `--system-prompt` / `--append-system-prompt`
- `--settings`
- `--plugin-dir`
- `--teammate-mode`
- 特定 permission mode 相关 flag

这说明 teammate 不是凭空起一个“默认 OpenHarness”，而是尽量继承 leader 的会话语义。

### `build_inherited_env_vars()`

它会构造：

- `OPENHARNESS_AGENT_TEAMS=1`
- `CLAUDE_CODE_COORDINATOR_MODE=0`
- 以及一批 provider / proxy / CA / config 相关环境变量

为什么重要？

因为有些 teammate 可能跑在 tmux 新 shell、子进程、甚至不同环境入口里。  
如果不显式传这些变量，很容易出现：

- provider 丢失；
- 代理设置丢失；
- 自定义 CA 丢失；
- 配置目录不可见；
- worker 错误地再次进入 coordinator mode。

测试 `tests/test_swarm/test_subprocess_backend.py:194` 之后也专门验证了：

- 这些 env 应该通过 `env=` 传递；
- 不应该偷偷塞进 argv 里当普通参数；
- 如果调用方自己显式传了 `config.command`，则要尊重调用方，不再擅自注入 env。

这是一种很典型的工程约束：

```text
系统帮你继承上下文
但不能覆盖调用者的明确意图
```

---

## `InProcessBackend`：为什么它更轻，却更依赖上下文隔离

`src/openharness/swarm/in_process.py` 定义了另一种 teammate execution 方式：

- 不起新进程；
- 直接在当前 Python 进程里起 `asyncio.Task`。

### 它的核心优势

如果用一句话概括：

> 它更轻量，但要自己解决“多个 agent 共享同一进程时如何隔离上下文”。

### 最关键的设计：`ContextVar`

文件一开始就讲得很明确：

- 每个 teammate 运行在独立 asyncio task 中；
- 通过 `contextvars` 保存自己的 `TeammateContext`；
- 这样不同 agent 不需要靠显式参数层层传递自己的身份。

关键类型包括：

- `TeammateAbortController`
- `TeammateContext`
- `get_teammate_context()`
- `set_teammate_context(...)`
- `start_in_process_teammate(...)`
- `InProcessBackend`

### `TeammateAbortController` 在解决什么

它不是简单 cancel token，而是双信号：

- graceful cancel：尽量正常收尾；
- force cancel：必要时直接强停 task。

这说明 in-process teammate 不是 fire-and-forget 的小 coroutine，
而是被当成正式 agent 生命周期来治理。

### `start_in_process_teammate(...)` 的主路径

它会：

1. 创建 `TeammateContext`
2. 绑定到当前 async context
3. 创建 mailbox
4. 驱动 query loop 或 stub loop
5. 在循环间隔里 drain mailbox
6. 把新消息注入为新的 user turn
7. 结束时给 leader 写一条 idle notification

可以压缩成：

```text
spawn
  ↓
绑定 TeammateContext
  ↓
运行 query loop
  ↓
轮询 mailbox
  ↓
注入消息 / 响应取消
  ↓
写 idle notification
```

### 测试如何帮助理解这一层

`tests/test_swarm/test_in_process.py` 重点验证了：

- `spawn(...)` 会返回 `in_process_*` 风格的 task_id；
- 重复 spawn 同一 agent_id 会失败；
- `shutdown(...)` 支持 graceful 与 force 两条路径；
- `send_message(...)` 会写入 mailbox；
- `active_agents()` 与 `shutdown_all()` 能反映当前活跃 teammate。

这说明 in-process backend 的重点不是“更快”，而是：

```text
在不启子进程的情况下，仍然保有清晰的 teammate lifecycle
```

---

## `TeamFile` / `TeamMember` / `AllowedPath`：为什么 team lifecycle 是独立数据面

`src/openharness/swarm/team_lifecycle.py` 是这一章最核心的文件之一。  
它一上来就说明了：

```text
Teams are stored as JSON files on disk:
    ~/.openharness/teams/<name>/team.json
```

这句话非常关键。  
它意味着 team state 不是 coordinator 进程里的临时内存对象，而是：

```text
可持久化、可恢复、可跨组件读取的团队配置文件
```

### `TeamMember`

`TeamMember` 里记录的不只是 agent_id，还包括：

- `agent_id`
- `name`
- `backend_type`
- `joined_at`
- `agent_type`
- `model`
- `prompt`
- `color`
- `plan_mode_required`
- `session_id`
- `subscriptions`
- `is_active`
- `mode`
- `tmux_pane_id`
- `cwd`
- `worktree_path`
- `permissions`
- `status`

这说明 team member 不是一个极简“agent 名单项”，而是：

```text
一个 teammate 的运行时名片
```

### `TeamFile`

`TeamFile` 则更像整支团队的总配置：

- `name`
- `description`
- `created_at`
- `lead_agent_id`
- `lead_session_id`
- `hidden_pane_ids`
- `members`
- `team_allowed_paths`
- `allowed_paths`
- `metadata`

它还自带：

- `to_dict()` / `from_dict(...)`
- `save(path)` / `load(path)`

### `AllowedPath`

`AllowedPath` 用来表达：

- 哪个路径可以被 team members 直接编辑；
- 对应什么 tool；
- 是谁加的；
- 何时加的。

所以 team lifecycle 不只是“记下有哪些 teammate”，它还承担了：

- 团队级编辑边界；
- pane 可见性；
- leader/member 关系；
- 恢复和清理所需的元数据。

---

## `TeamLifecycleManager`：为什么团队 CRUD 要落到磁盘而不是只存在内存里

`TeamLifecycleManager` 的职责很清楚：

- `create_team(...)`
- `delete_team(...)`
- `get_team(...)`
- `list_teams()`
- `add_member(...)`
- `remove_member(...)`
- 以及 mode / active 状态相关代理方法

### 这说明什么

这说明 swarm team 在 OpenHarness 里是正式资源，不是 leader 临时维护的一组 Python list。

### 一个重要对比：`TeamRegistry` 仍然存在

`src/openharness/coordinator/coordinator_mode.py` 里还有一个老的、轻量的 `TeamRegistry`：

- `create_team(...)`
- `delete_team(...)`
- `add_agent(...)`
- `send_message(...)`
- `list_teams()`

文件顶部还明确写了：

- `TeamRegistry (kept for backward compatibility)`

### 这背后的意义

这说明 OpenHarness 的团队能力经历过一个演化：

```text
先有 coordinator 里的轻量内存 team registry
再有 swarm/team_lifecycle 里的持久化 team data plane
```

也因此你在理解新架构时，应该把真正的长期团队状态优先看作：

- `TeamFile`
- `TeamLifecycleManager`

而不是只盯着老的内存 registry。

### 测试如何验证这点

`tests/test_swarm/test_team_lifecycle.py` 重点覆盖了：

- TeamMember round trip
- TeamFile round trip
- `create_team(...)` 会真正落盘
- duplicate team 创建会报错
- `get_team(...)` 缺失时返回 `None`
- `delete_team(...)` 会真正移除目录
- `list_teams()` 会返回排序后的 team 列表
- `add_member(...)` / `remove_member(...)` 会持久化成员变更

所以这组测试其实就是：

```text
persistent team model 的行为规格书
```

---

## `mailbox.py`：leader 和 teammate 为什么用文件邮箱通信

`src/openharness/swarm/mailbox.py` 定义了 swarm 的消息通道。  
它的基本形态是：

```text
~/.openharness/teams/<team>/agents/<agent_id>/inbox/<timestamp>_<message_id>.json
```

### 为什么这个设计很合理

因为在 swarm 里，agent 并不总在同一个进程、同一个 pane、甚至同一种 backend 下运行：

- subprocess teammate 在子进程里；
- in-process teammate 在 asyncio task 里；
- pane backend 还涉及外部终端环境。

这时用一个：

- 简单
- 原子写入
- 后端无关
- 可恢复

的消息媒介就很自然。

### `MailboxMessage`

消息模型包含：

- `id`
- `type`
- `sender`
- `recipient`
- `payload`
- `timestamp`
- `read`

而 `MessageType` 至少包括：

- `user_message`
- `permission_request`
- `permission_response`
- `sandbox_permission_request`
- `sandbox_permission_response`
- `shutdown`
- `idle_notification`

### 这说明什么

这说明 mailbox 不只是聊天信箱。  
它还承担了：

- 普通协作消息；
- 权限请求往返；
- sandbox 权限请求往返；
- shutdown 信号；
- teammate 完工/空闲通知。

也就是说，mailbox 实际上是：

```text
swarm 的控制消息总线
```

### `TeammateMailbox`

`TeammateMailbox` 提供：

- `write(...)`
- `read_all(...)`
- `mark_read(...)`
- `clear()`

实现上使用：

- 单消息单文件
- `.tmp` + `os.replace(...)` 原子写
- `exclusive_file_lock(...)` 防并发写冲突

测试 `tests/test_swarm/test_mailbox.py` 也覆盖了：

- write / read_all
- unread_only 过滤
- 多消息按 timestamp 排序
- `mark_read(...)`
- `clear()`
- user/shutdown/idle helper 构造函数

这说明 mailbox 并不是“临时调试工具”，而是正式协作层。

---

## worktree：为什么多 agent 协作还需要文件系统隔离

`src/openharness/swarm/worktree.py` 处理的是另一个维度：

- 如果多个 agent 要并行改代码，最好不要都在同一个工作树里互相踩。

### `WorktreeManager`

它支持：

- `create_worktree(...)`
- `remove_worktree(...)`
- `list_worktrees()`
- `cleanup_stale(...)`

并定义了：

- `validate_worktree_slug(...)`
- `WorktreeInfo`

### 为什么先做 slug 校验

`validate_worktree_slug(...)` 限制得很严格：

- 最长 64 字符
- 只能包含字母、数字、点、下划线、横杠
- 不允许 `.` / `..`
- 不允许绝对路径

这其实是在防止：

- 路径穿越；
- 非法 branch / 目录名；
- worktree 布局混乱。

测试 `tests/test_swarm/test_worktree.py` 基本就是在验证这一点。

### `create_worktree(...)` 在做什么

大意是：

- 基于 slug 生成平面目录名与 branch 名；
- 如果现成 worktree 已存在且有效，则复用；
- 否则执行 `git worktree add -B ...`；
- 必要时给大目录做 symlink 以避免重复占空间。

### 这说明什么

worktree 不是 swarm 的附属小工具。  
它其实是多 agent 并行写代码时避免冲突的重要隔离面：

```text
team semantics
+ execution backend
+ mailbox
+ filesystem isolation
```

这四者拼起来，才是较完整的 teamwork runtime。

---

## session cleanup：为什么团队退出时不能只删个 JSON 文件

`team_lifecycle.py` 还定义了一组收尾函数：

- `register_team_for_session_cleanup(...)`
- `unregister_team_for_session_cleanup(...)`
- `cleanup_session_teams()`
- `cleanup_team_directories(...)`
- `_kill_orphaned_teammate_panes(...)`
- `_destroy_worktree(...)`

### 这一步特别重要

因为 team 不是纯逻辑对象。  
它可能占着：

- `team.json`
- mailbox 目录
- task 目录
- git worktree
- tmux / iTerm2 pane

如果 leader 非正常退出，只删 team file 是不够的。  
你还会留下：

- 孤儿 pane；
- 孤儿子进程；
- 孤儿 worktree；
- 残留目录。

所以 cleanup 逻辑的目标并不是“把配置删掉”，而是：

```text
把团队相关运行资源也一起回收
```

这说明 OpenHarness 的 swarm 团队是带真实系统资源占用的运行实体。

---

## `agent` tool：为什么它和 swarm 是同一条大链路上的入口

`src/openharness/tools/agent_tool.py` 在这一章也必须重新看。  
因为它并不只是“上一章那个后台 agent 工具”。

### 关键逻辑

它会：

1. 校验 `mode`
2. 如果有 `subagent_type`，查 agent definition
3. 解析 `team` 与 `agent_name`
4. 通过 `get_backend_registry().get_executor("subprocess")` 取执行器
5. 构造 `TeammateSpawnConfig`
6. `await executor.spawn(config)`
7. 必要时把 task_id 记到 team registry
8. 注册 completion listener 发 `SUBAGENT_STOP` hook

### 这说明什么

这说明 `agent` tool 虽然对用户/模型呈现的是“spawn agent”，
但它底层已经走进了 swarm 的几个关键抽象：

- backend registry
- teammate spawn config
- team association
- lifecycle hook

所以比较准确的理解是：

```text
agent tool 是单 agent 入口
swarm 是它所依附的团队执行基础设施
```

---

## 把上一章和这一章连起来：tasks 是底座，swarm 是团队语义层

到这里可以把第九章和这一章明确区分开：

| 子系统 | 核心问题 | 本质角色 |
| --- | --- | --- |
| Tasks | 一个后台运行单元如何被托管？ | 运行底座 |
| Swarm / Teamwork | 多个 agent 如何作为团队协作？ | 协作语义层 |

如果用一句话压缩：

```text
swarm 不是替代 tasks
而是在 tasks 之上再加 team / mailbox / backend / worktree 语义
```

这也是为什么：

- subprocess teammate 会落到 `BackgroundTaskManager`
- in-process teammate 要自己补 lifecycle
- team file / mailbox / worktree 又是 tasks 之外的新维度

---

## tests 为什么是理解 swarm 的捷径

这一章的实现分得比前几章更散：

- 有持久化 team file
- 有 backend registry
- 有 subprocess backend
- 有 in-process backend
- 有 mailbox
- 有 worktree
- 还有 coordinator 兼容层

这时测试就特别像行为地图。

### `tests/test_swarm/test_registry.py`

帮助你理解：

- 默认有哪些 backend；
- auto-detect 什么时候回到 `subprocess`；
- detection cache 与 `reset()` 如何工作；
- custom backend 如何注册。

### `tests/test_swarm/test_subprocess_backend.py`

帮助你理解：

- system prompt / append system prompt 怎样传下去；
- teammate spawn 为什么优先走 `argv`；
- Windows 路径为什么不能被 shell mangling；
- env 为什么必须走 `env=`；
- custom `command` override 必须被尊重。

### `tests/test_swarm/test_in_process.py`

帮助你理解：

- in-process teammate 的 spawn / shutdown / active 状态；
- ContextVar 相关默认行为；
- mailbox message 写入；
- shutdown_all 的团队收尾语义。

### `tests/test_swarm/test_team_lifecycle.py`

帮助你理解：

- team file 的持久化契约；
- 成员增删改查；
- list / get / delete 行为；
- duplicate 创建与异常路径。

### `tests/test_swarm/test_mailbox.py`

帮助你理解：

- mailbox 的原子文件消息模型；
- unread/read 语义；
- shutdown / idle / user message helper 的契约。

### `tests/test_swarm/test_worktree.py`

帮助你理解：

- worktree slug 为什么要强校验；
- branch/目录命名规则为什么要稳定。

所以如果你想快速掌握 swarm，最有效的顺序其实是：

```text
types → registry → backend tests → lifecycle tests → mailbox/worktree tests
```

---

## 用一张图串起来：一个 teammate 是如何变成“团队成员”的

```text
leader / agent tool 想启动 teammate
  ↓
构造 TeammateSpawnConfig
  ↓
BackendRegistry 选择 backend
  ↓
subprocess / in_process / pane backend 启动 agent
  ↓
TeamLifecycleManager / TeamFile 记录成员信息
  ↓
TeammateMailbox 提供后续消息往返
  ↓
必要时 WorktreeManager 提供文件系统隔离
  ↓
任务完成或 session 结束时 cleanup_* 收尾
```

如果和前面的章节连起来看，关系就更清楚了：

- `s09` 解决后台任务托管；
- `s10` 解决未来时间自动触发；
- `s11` 解决多个 agent 如何形成一个持久、可通信、可管理的团队。

---

## 为什么 swarm/teamwork 是 OpenHarness 架构里自然的一环

如果 OpenHarness 只有：

- tools
- agent loop
- tasks
- cron

它已经是一个很强的 agent runtime。  
但它仍然主要是：

- 单代理为主；
- 即使能异步，也大多是 leader 视角；
- 缺少正式的团队协作模型。

而 swarm 这一层补上的是：

- 多 agent identity
- 团队级持久化状态
- backend 可切换执行模型
- mailbox 控制消息
- pane / worktree / cleanup 等协作资源管理

所以这一层不是“多开几个 worker 的花活”，而是在把 OpenHarness 从：

```text
单 agent + 后台任务 runtime
```

进一步推向：

```text
可组织多 agent teamwork 的 runtime
```

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/swarm/types.py` | swarm 类型系统 | backend、spawn config、message、protocol 长什么样？ |
| `src/openharness/swarm/registry.py` | backend 注册与探测 | 当前该用哪个 teammate backend？ |
| `src/openharness/swarm/subprocess_backend.py` | subprocess 执行后端 | teammate 如何被托管为后台 task？ |
| `src/openharness/swarm/in_process.py` | in-process 执行后端 | 不起子进程时，teammate 如何隔离上下文与生命周期？ |
| `src/openharness/swarm/team_lifecycle.py` | 持久化团队数据面 | 团队、成员、allowed paths、cleanup 如何持久化？ |
| `src/openharness/swarm/mailbox.py` | 文件邮箱 | leader 与 teammate 如何交换控制消息？ |
| `src/openharness/swarm/worktree.py` | 文件系统隔离 | 多 agent 并行改代码时如何隔离工作树？ |
| `src/openharness/swarm/spawn_utils.py` | teammate 启动辅助 | leader 的 model/prompt/env 如何被继承？ |
| `src/openharness/tools/agent_tool.py` | 单 agent / subagent 入口 | agent tool 怎样接到 swarm backend 链路？ |
| `src/openharness/coordinator/coordinator_mode.py` | 兼容团队注册表 | 老的 TeamRegistry 与新 team lifecycle 如何并存？ |
| `tests/test_swarm/test_registry.py` | registry 测试 | backend 检测、缓存、注册规则是什么？ |
| `tests/test_swarm/test_subprocess_backend.py` | subprocess backend 测试 | argv/env/command/system prompt 如何传递？ |
| `tests/test_swarm/test_in_process.py` | in-process backend 测试 | spawn/shutdown/context/mailbox 契约是什么？ |
| `tests/test_swarm/test_team_lifecycle.py` | team lifecycle 测试 | team file CRUD 与成员管理怎么验证？ |
| `tests/test_swarm/test_mailbox.py` | mailbox 测试 | 文件消息队列如何验证？ |
| `tests/test_swarm/test_worktree.py` | worktree 测试 | slug 与 worktree helper 的边界是什么？ |

---

## 相对上一章新增了什么

上一章 `s10` 讲的是：

- cron registry
- scheduler daemon
- due job detection
- history / logs
- tool 与 CLI 对 scheduled execution 的控制。

这一章补上的则是另一条更偏多 agent 协作的主线：

- 多个 agent 如何组成 team；
- 团队状态如何持久化；
- teammate 如何通过不同 backend 运行；
- leader 与 teammate 如何发消息；
- worktree / pane / cleanup 如何纳入团队生命周期。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
一个支持交互、后台任务和定时调度的 runtime
```

进一步推进到了：

```text
一个支持多 agent teamwork 的 runtime
```

下一章就会换一个角度：  
既然 shared runtime 已经足够强，那么 `ohmo/` 这个独立 app 又是如何构建在 OpenHarness 之上的？

---

## 常见误解

### 误解 1：swarm 就是多开几个后台 task

不对。  
它还包括 team identity、mailbox、backend 选择、worktree、cleanup 等团队协作语义。

### 误解 2：`agent` tool 和 swarm 没关系

不对。  
`agent` tool 底层已经会构造 `TeammateSpawnConfig` 并通过 backend registry 走 teammate spawn 链路。

### 误解 3：team state 只存在 coordinator 进程内存里

不对。  
新的 team lifecycle 明确把团队状态持久化到了 `~/.openharness/teams/<name>/team.json`。

### 误解 4：subprocess 和 in-process 只是性能差异

不够准确。  
它们的上下文隔离方式、生命周期管理方式、任务接入方式都不同。

### 误解 5：mailbox 只是给 agent 发聊天消息

不对。  
它还承载 permission、sandbox permission、shutdown、idle notification 等控制消息。

---

## 试一试

### 练习 1：区分 task 与 swarm

请分别用一句话解释：

- task system 在回答什么问题；
- swarm / teamwork system 在回答什么问题。

### 练习 2：画出 subprocess teammate 的最小链路

请至少包含以下节点：

- `AgentTool`
- `TeammateSpawnConfig`
- `BackendRegistry`
- `SubprocessBackend.spawn(...)`
- `BackgroundTaskManager.create_agent_task(...)`
- `TeammateMailbox`

### 练习 3：解释为什么 team state 要落盘

请至少从下面三个角度回答：

- leader / teammate 解耦
- session 恢复与 cleanup
- 团队元数据共享

### 练习 4：思考一个排障问题

如果你发现一个 teammate 已经被 spawn 了，但 leader 后续发消息它完全收不到，你会优先检查哪三件事？

提示：可以从下面几个词开始：

- `agent_id`
- `task_id`
- `TeammateMailbox`
- `write_to_task(...)`
- `message_queue`
- `read_all(unread_only=True)`

---

[目录](./README.md) | [上一章](./s10-cron-and-scheduled-execution.md) | [下一章](./s12-ohmo-as-an-app-on-top.md)