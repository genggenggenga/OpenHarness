# s10 · Cron and Scheduled Execution / Cron 与定时执行

[目录](./README.md) | [上一章](./s09-tasks-and-background-workers.md) | [下一章](./s11-swarm-subagents-and-teamwork.md)

> OpenHarness 不只会在“现在”做事。  
> 当你需要系统在未来某个时间、按固定节奏反复执行任务时，它会把这件事交给 cron registry 和 scheduler daemon。

<p align="center">
  <img src="../../assets/scene-governance.png" alt="OpenHarness Cron and Scheduled Execution" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 的 cron system 到底在解决什么问题？
- cron job 是如何被保存、校验、启停和更新的？
- `cron.py` 与 `cron_scheduler.py` 分别负责什么？
- scheduler daemon 是怎么判断“哪些 job 到点了”的？
- cron job 执行完之后，历史、状态、通知是如何记录的？
- `cron_create` tool 与 `oh cron ...` CLI 子命令分别属于哪一层？
- 为什么说 scheduled execution 是 runtime 之外的长期执行面？

---

## 问题：为什么后台任务系统还不够

上一章我们已经看到，OpenHarness 有了一套 task infrastructure：

- 可以启动后台 task；
- 可以异步读取输出；
- 可以给后台 worker 发 follow-up；
- 可以在 UI 里展示任务状态。

但 task system 解决的是：

```text
任务一旦被创建，如何被托管和跟踪？
```

它并没有解决另一个问题：

```text
这个任务应该在什么时候自动开始？
```

真实工程里，这类需求非常常见：

- 每 5 分钟检查一次状态；
- 每天早上 9 点跑一次例行任务；
- 每个工作日固定触发一次 agent turn；
- 长时间运行的自动巡检或消息推送。

所以 OpenHarness 还需要另一层：

- 保存调度计划；
- 周期性检查哪些任务到点；
- 自动执行它们；
- 持久记录执行历史。

这就是 cron subsystem 的职责。

---

## 先建立直觉：task 是“作业实例”，cron 是“作业时间表”

先把上一章和这一章连起来理解：

| 子系统 | 核心问题 | 关注点 |
| --- | --- | --- |
| Tasks | 一个后台作业如何运行、跟踪、读输出？ | 运行态 |
| Cron | 一个作业应该何时自动触发？ | 调度态 |

换句话说：

```text
task 像正在跑的作业
cron 像作业的日历和闹钟
```

### 一个典型例子

假设你想让系统“每个工作日 9 点自动执行一次检查”：

1. 你先创建一个 cron job，写明：
   - schedule
   - command 或 message
   - timezone
2. scheduler daemon 周期性检查 registry；
3. 到点时执行这条 job；
4. 执行结果被写入 history；
5. job 的 `last_run`、`last_status`、`next_run` 被更新。

所以 cron 不等于 task。  
cron system 做的是：

> 决定什么时候触发一个未来的执行。

---

## 解决方案：把 scheduled execution 拆成“registry + scheduler daemon”两层

OpenHarness 的 cron architecture 可以先压缩成：

```text
用户 / tool 创建 cron job
  ↓
cron.py 保存到本地 registry
  ↓
scheduler daemon 周期读取 registry
  ↓
_jobs_due(...) 找出到点 job
  ↓
execute_job(...) 执行命令
  ↓
mark_job_run(...) 更新 last_run / last_status / next_run
  ↓
append_history(...) 追加执行历史
```

这条链已经说明了两层责任分工：

| 层 | 文件 | 职责 |
| --- | --- | --- |
| Registry helpers | `src/openharness/services/cron.py` | 保存 job、校验 schedule/timezone、维护 next_run |
| Scheduler runtime | `src/openharness/services/cron_scheduler.py` | 周期扫描、执行 due jobs、维护 history / pid / logs |

所以 cron system 不是一个“定时器函数”，而是一套完整的本地调度子系统。

---

## `cron.py`：调度注册表层到底负责什么

`src/openharness/services/cron.py` 是这一层最基础的文件。  
它处理的不是“跑 job”，而是：

- job 如何存储；
- 表达式是否合法；
- 时区是否合法；
- 下次运行时间如何计算；
- 启用/禁用/删除/更新 job 怎么做。

### 最关键的 helper

主要包括：

- `load_cron_jobs()`
- `save_cron_jobs()`
- `validate_cron_expression()`
- `validate_timezone()`
- `next_run_time()`
- `upsert_cron_job()`
- `delete_cron_job()`
- `get_cron_job()`
- `set_job_enabled()`
- `mark_job_run()`

这说明 cron registry 是一等数据面，不是 scheduler 私有状态。

---

## cron registry 是怎么持久化的

`load_cron_jobs()` 与 `save_cron_jobs()` 负责读写一个本地 JSON registry。  
它的关键特征包括：

- 不存在文件时返回空列表；
- JSON 坏掉时也返回空列表，而不是直接崩溃；
- 保存时使用 `atomic_write_text(...)`；
- 变更时使用 `exclusive_file_lock(...)` 保护。

### 为什么这一点重要

cron registry 是长期存在的数据。  
一旦这里不稳定，就会出现：

- job 丢失；
- scheduler 读到一半写坏的文件；
- 多个进程竞争修改配置导致覆盖。

所以这一层虽然简单，但非常偏工程基础设施。

`tests/test_services/test_cron.py:160` 之后还专门覆盖了：

- corrupt JSON 时返回空列表；
- 非 list JSON 时返回空列表。

这说明 registry helper 的容错被明确当成契约的一部分。

---

## `validate_cron_expression(...)` 与 `validate_timezone(...)`

这两个 helper 是 cron registry 的第一道边界。

### `validate_cron_expression(...)`

它基于 `croniter.is_valid(...)`，要求的是标准 5-field cron 表达式，例如：

- `* * * * *`
- `*/5 * * * *`
- `0 9 * * 1-5`

`tests/test_services/test_cron.py:35` 之后验证了：

- 合法表达式会通过；
- `every 5 minutes` 这种自然语言不会通过；
- 4-field 或超范围值也不会通过。

### `validate_timezone(...)`

它要求 timezone 必须是有效的 IANA timezone：

- `Asia/Hong_Kong` 合法
- `Asia/HongKong` 不合法

这说明 OpenHarness 的 cron 时区不是随意字符串，而是正式依赖时区数据库的。

---

## `next_run_time(...)`：为什么返回值总是 UTC

`src/openharness/services/cron.py:59` 的 `next_run_time(...)` 很值得单独强调。  
它的规则是：

- 如果没有 `tz`，直接按 base 时间算下一次；
- 如果有 `tz`，先把 base 转到该时区解释 cron 表达式；
- 最终返回值统一转回 UTC。

### 这背后的意义

这是一个很好的系统设计选择：

```text
表达式可以按本地时区理解
但存储和比较统一回到 UTC
```

这样做的好处是：

- 方便统一比较 `next_run <= now`；
- 避免多时区环境下 scheduler 判断混乱；
- job 本身仍能保留“用哪个时区解释 schedule”的信息。

`tests/test_services/test_cron.py:53` 也验证了这一点。

---

## `upsert_cron_job(...)`：为什么创建和更新走同一个入口

`src/openharness/services/cron.py:73` 的 `upsert_cron_job(...)` 是创建/替换 job 的主要入口。

它会：

1. 默认 `enabled=True`
2. 默认补上 `created_at`
3. 如果 schedule 合法，计算 `next_run`
4. 用 file lock 保护 registry 更新
5. 按 `name` 去重替换
6. 保存并按 name 排序

### 这说明什么

这说明 cron jobs 的主键语义其实就是：

- `name`

同名 job 不会并存，而是被替换。  
所以 `upsert` 这个命名非常准确：

```text
不是 append one more job
而是 insert or replace by name
```

`tests/test_services/test_cron.py:91` 之后也明确验证了 replace 行为与排序行为。

---

## `mark_job_run(...)`：为什么执行结果不只写 history

有些系统会把执行历史单独记一份就结束。  
但 OpenHarness 还会在 registry 里同步更新 job 自身状态。

`src/openharness/services/cron.py:124` 的 `mark_job_run(...)` 会：

- 写入 `last_run`
- 写入 `last_status`
- 重新计算 `next_run`

### 为什么这一点很重要

因为 scheduler 的运行不是“只看历史日志”，还需要当前 job 自己知道：

- 上一次什么时候跑过；
- 上一次成功还是失败；
- 下一次应该什么时候跑。

所以 registry 里存的是：

```text
job definition
+ 最近运行状态
+ 下一次调度信息
```

而不仅仅是静态配置。

---

## `cron_scheduler.py`：真正的调度器 daemon 在哪里

如果 `cron.py` 是 registry 层，那么：

- `src/openharness/services/cron_scheduler.py`

就是实际运行的调度器。

它负责的事情包括：

- daemon PID 管理；
- scheduler loop；
- due-job detection；
- 单个 job 执行；
- 执行 history；
- daemon start/stop/status；
- 日志文件。

这说明 cron scheduler 不是一个轻量辅助函数，而是一个正式的后台服务进程。

---

## `append_history(...)` / `load_history(...)`：为什么单独保存 JSONL 历史

`cron_scheduler.py` 一开始就定义了一组 history helper：

- `get_history_path()`
- `append_history(entry)`
- `load_history(...)`

这里使用的是：

- `cron_history.jsonl`

### 为什么用 JSONL 很合理

因为 cron 历史是 append-only 的执行日志：

- 一次执行一条记录；
- 之后可能按 job_name 过滤；
- 也可能只读最近 N 条。

JSONL 非常适合这种场景。  
相比每次回写整个 JSON 数组，它更轻、更直观，也更适合不断追加。

`tests/test_services/test_cron_scheduler.py:39` 之后也覆盖了：

- append / load
- filter by name
- limit recent entries

---

## PID file：为什么 scheduler 要像一个真正 daemon 一样工作

`cron_scheduler.py` 还定义了：

- `get_pid_path()`
- `read_pid()`
- `write_pid()`
- `remove_pid()`
- `is_scheduler_running()`
- `stop_scheduler()`

### 这一步的意义

这说明 OpenHarness cron scheduler 不是“每次命令调用顺便扫一遍”，而是：

```text
一个独立常驻的后台进程
```

PID file 让系统可以回答：

- scheduler 现在在不在跑？
- 它的 pid 是多少？
- 停止时应该发信号给谁？
- 如果 pid file stale 了要不要清理？

这正是 daemon 该做的事情。

---

## `_jobs_due(...)`：scheduler 如何判断哪些 job 到点了

`src/openharness/services/cron_scheduler.py:420` 的 `_jobs_due(...)` 是调度器最核心的判断逻辑之一。

它的规则很直接：

1. 只看 `enabled` 的 job
2. schedule 必须合法
3. `next_run` 必须存在且可解析
4. `next_run <= now` 才算 due

### 这说明什么

scheduler 并不是每 tick 重新“猜下一次运行时间”，而是依赖 registry 中已经维护好的 `next_run`。  
这样职责就很清晰：

- registry 层负责维护调度元信息；
- scheduler 层负责检查是否该执行。

`tests/test_services/test_cron_scheduler.py:66` 之后对这些边界都做了覆盖：

- future job 不会被误执行；
- disabled job 不会执行；
- invalid schedule 会被跳过；
- 没有 `next_run` 的 job 会被跳过。

---

## `execute_job(...)`：单个 cron job 到底怎么执行

`src/openharness/services/cron_scheduler.py:312` 的 `execute_job(...)` 是单个 job 真正执行的地方。

如果用一句话概括：

> 它把 cron registry 里的一个 job 定义变成一次真实 shell 执行，并把结果整理成 history entry。

### 基本执行路径

```text
读取 job.name / cwd
  ↓
_command_for_job(job)
  ↓
create_shell_subprocess(...)
  ↓
等待 process.communicate()
  ↓
组装 entry
  ↓
mark_job_run(...)
  ↓
_notify_job_result(...)
  ↓
append_history(entry)
```

### 成功 / 失败 / timeout / error

它会显式区分：

- `success`
- `failed`
- `timeout`
- `error`

其中 timeout 默认是：

- 300 秒

也就是说，cron scheduler 并不是 fire-and-forget，而是会严肃地记录每次执行的终态。

`tests/test_services/test_cron_scheduler.py:112` 之后就覆盖了 success、failure、timeout 这些路径。

---

## `_command_for_job(...)`：cron job 不一定只是 shell command

这是这一层一个很值得注意的设计点。

很多系统里的 cron job 只有一种形式：

- 直接存 shell command

但 OpenHarness 还支持另一种更 agentic 的形式：

- `agent_turn` payload

`_command_for_job(job)` 的逻辑是：

- 如果 job 有 `command`，直接返回它；
- 否则尝试从 `payload` 里构造一条 `ohmo --print ...` 命令。

### 这说明什么

说明 OpenHarness 的 scheduled execution 不只是：

```text
定时跑一个 shell 命令
```

也可以是：

```text
定时触发一个 agent turn
```

这和普通系统 cron 的区别就出来了。  
它不是只在调 shell，而是在调整个 agent application surface。

---

## `_notify_job_result(...)`：为什么 cron 执行后还能发通知

`cron_scheduler.py:249` 的 `_notify_job_result(...)` 说明 cron system 还支持一个 post-run notification 层。

目前明显支持的一类是：

- `feishu_dm`

它会把 job 结果格式化后发送到指定用户。

### 这意味着什么

这意味着 scheduler 不只是：

- 到点运行；
- 记日志。

它还可以进一步承担：

- 结果投递；
- 自动通知；
- 面向外部渠道的 job completion signal。

所以 cron 在 OpenHarness 里更像一个“自动执行 + 结果派送”的小型 automation runtime。

---

## `run_scheduler_loop(...)`：调度器主循环长什么样

`src/openharness/services/cron_scheduler.py:443` 的 `run_scheduler_loop(...)` 是整个 daemon 的主循环。

它的逻辑可以压缩成：

```text
write_pid()
  ↓
while not shutdown:
    now = datetime.now(timezone.utc)
    jobs = load_cron_jobs()
    due = _jobs_due(jobs, now)
    if due:
        asyncio.gather(*(execute_job(job) for job in due))
    if once:
        break
    等待下一个 tick 或 shutdown signal
finally:
    remove_pid()
```

### 这里有几个很重要的观察

#### 1. 它是 tick-based，不是 sleep-until-next-run

常量：

- `TICK_INTERVAL_SECONDS = 30`

说明 scheduler 每 30 秒检查一次 due jobs。  
它没有为每个 job 维护单独定时器，而是用一个稳定 tick 循环读取 registry。

#### 2. due jobs 会并发执行

源码里是：

- `asyncio.gather(*(execute_job(job) for job in due), return_exceptions=True)`

这说明同一个 tick 上到点的多个 job 会并发跑，不是串行排队。

#### 3. 它支持 `once=True`

这对测试特别有用。  
`tests/test_services/test_cron_scheduler.py:149` 之后就利用了 `once=True` 来验证：

- 空 job 场景；
- due job 触发场景；
- signal registration failure 场景。

---

## signal handlers：为什么 scheduler 能被优雅停止

`_install_shutdown_signal_handlers(...)` 会为：

- `SIGTERM`
- `SIGINT`
- 有条件时 `SIGBREAK`

安装 shutdown handler。

它的作用是：

- 收到信号后设置 `shutdown` event；
- 让 loop 在 tick 边界正常退出；
- 最终清理 pid file。

这说明 scheduler 不是简单粗暴地被 kill 掉，而是尽量保持：

```text
可停止
可清理
可恢复
```

的 daemon 行为。

---

## `start_daemon()` / `stop_scheduler()`：为什么 CLI 能把 scheduler 当成服务管理

`cron_scheduler.py:532` 的 `start_daemon()` 与 `stop_scheduler()` 定义了 scheduler 的服务化控制面。

### `start_daemon()`

它会：

1. 检查当前是否已有 pid
2. `_spawn_scheduler_process()`
3. 等待 pid file 出现
4. 成功则返回 pid
5. 失败则提示去看 log file

### `_spawn_scheduler_process()`

它还区分：

- Windows：`DETACHED_PROCESS` + `CREATE_NEW_PROCESS_GROUP`
- Unix：`start_new_session=True`

这说明 daemon 启动不是“顺手 fork 一个进程”，而是认真处理了跨平台 detached spawn。

`tests/test_services/test_cron_scheduler.py:183` 之后也覆盖了 Windows creationflags 路径。

### `stop_scheduler()`

停止逻辑会：

- 先发 `SIGTERM`
- 等一小段时间
- 必要时再强杀
- 最终清理 pid file

这是一套标准的 daemon stop 流程。

---

## `scheduler_status()`：为什么状态查询不是从运行中的进程 RPC 获取

`scheduler_status()` 的实现很朴素：

- 读 pid file
- 读 jobs
- 数 enabled / total jobs
- 返回 log/history 路径

这说明 status 面不是通过和 daemon 建实时连接获取，而是通过：

- pid file
- registry
- 固定路径

拼出一个足够实用的状态摘要。

这种设计很符合轻量本地 scheduler 的定位：

- 简单；
- 稳定；
- 不引入额外 RPC 通信面。

---

## `cron_create` / `cron_list` / `cron_toggle` / `cron_delete`：tool 层怎么看 cron

除了 CLI 子命令，OpenHarness 还把 cron 暴露成了 built-in tools。

主要文件：

- `src/openharness/tools/cron_create_tool.py`
- `src/openharness/tools/cron_list_tool.py`
- `src/openharness/tools/cron_toggle_tool.py`
- `src/openharness/tools/cron_delete_tool.py`

### 为什么这很重要

这说明 cron 并不只是“人类在命令行里配置的系统功能”，而是：

```text
模型也可以通过正式工具面创建和管理调度任务
```

这跟前面几章的统一设计哲学是一致的：

- 能力不只在 CLI；
- 也要能进入 tool surface。

---

## `CronCreateTool`：为什么工具层支持 command 和 message 两种入口

`src/openharness/tools/cron_create_tool.py:44` 的 `CronCreateTool` 支持：

- `command`
- `message`
- `payload`
- `timezone`
- `cwd`
- `enabled`
- `notify`

### 关键行为

它会：

1. 校验 cron expression
2. 校验 timezone
3. 把 `message` 包装进 `payload`
4. 如果 `notify` 是 Feishu DM，还补上 deliver/channel/to
5. 最终调用 `upsert_cron_job(job)`

这说明 `cron_create` 并不是“直接告诉 scheduler 去做事”，而是：

```text
先构造一个合法 registry job
再让 scheduler 日后去消费它
```

### 工具描述还提醒了一件事

`CronCreateTool.description` 里明确写了：

- `Use 'oh cron start' to run the scheduler daemon.`

这说明：

- 创建 job ≠ scheduler 已经开始运行；
- registry 和 daemon 是两个层次；
- 没有 daemon，job 只是静态配置。

---

## `CronListTool`：为什么它还会显示 scheduler 是否 running

`src/openharness/tools/cron_list_tool.py:17` 的 `CronListTool` 除了列 job 本身，还会先显示：

- `Scheduler: running` / `stopped`

这很重要，因为它告诉用户：

```text
你看到 job 已配置
不代表它一定会自动触发
```

还得看 scheduler daemon 有没有起来。

这也是 cron system 一个很容易被忽略的事实：

- registry 里有 job
- daemon 仍可能是停着的

所以 list tool 不只是“列配置”，还在帮助用户理解运行态。

---

## CLI 子命令：人类操作 cron 的控制面

OpenHarness 还在 `src/openharness/cli.py` 里给 cron 提供了完整的子命令组：

- `oh cron start`
- `oh cron stop`
- `oh cron status`
- `oh cron list`
- `oh cron toggle`
- `oh cron history`
- `oh cron logs`

### 为什么这层不能被 tool 完全替代

因为 scheduler daemon 是一种更“系统运维式”的东西：

- 启动/停止 daemon；
- 查 pid / log file；
- 查看 history；
- 查看最近日志。

这些更适合作为显式 CLI control plane，而不是全都塞进模型自动调用。

所以这里又一次体现了 OpenHarness 的典型分层：

| 层 | 典型入口 | 面向谁 |
| --- | --- | --- |
| Tool | `cron_create` 等 | 模型 / agent loop |
| CLI subcommands | `oh cron ...` | 人类运维 / 显式控制 |

---

## `cron history` 与 `cron logs`：为什么两者都需要

这两个 CLI 子命令看起来接近，但其实不是一回事。

### `cron history`

它读的是：

- `cron_history.jsonl`

里面是结构化执行结果：

- `started_at`
- `status`
- `returncode`
- `stdout`
- `stderr`

### `cron logs`

它读的是：

- `cron_scheduler.log`

里面是 scheduler 自己的 daemon 日志。

### 区别是什么

```text
history = job execution records
logs    = scheduler daemon operational logs
```

一个偏“业务执行结果”，一个偏“服务运行状态”。  
两者缺一不可。

---

## tests 为什么是理解 cron system 的捷径

cron 这章和 tasks 一样，也是典型的“实现分散、但行为契约非常清晰”的子系统。  
测试在这里特别有价值。

### `tests/test_services/test_cron.py`

这组测试主要帮你理解：

- schedule / timezone validation
- `next_run_time()` 规则
- upsert / replace / delete / toggle 行为
- `mark_job_run()` 如何更新 registry 状态
- registry 损坏时的容错逻辑

可以把它看成：

```text
cron registry 层的行为规格书
```

### `tests/test_services/test_cron_scheduler.py`

这组测试主要帮你理解：

- history append/load/filter/limit
- `_jobs_due(...)` 的 due 判定规则
- `execute_job(...)` 的 success/failure/timeout 语义
- `run_scheduler_loop(once=True)` 的测试模式
- daemon startup 的跨平台约束

可以把它看成：

```text
scheduler daemon 层的行为规格书
```

---

## 用一张图串起来：scheduled execution 的完整链路

```text
用户 / tool 创建 cron job
  ↓
upsert_cron_job(...)
  ↓
cron registry 持久化到本地 JSON
  ↓
oh cron start
  ↓
start_daemon() 启动 scheduler 进程
  ↓
run_scheduler_loop()
  ↓
_jobs_due(...) 找到到点 job
  ↓
execute_job(job)
  ↓
mark_job_run(...) 更新 registry 状态
  ↓
append_history(...) 记录执行历史
  ↓
可选 _notify_job_result(...) 派送通知
```

如果你把第九章和这一章放在一起看，关系就很清楚：

- `s09` 解决“后台作业如何运行和跟踪”；
- `s10` 解决“这些作业何时自动发生”。

---

## 为什么 cron system 是 OpenHarness 架构里自然的一环

如果 OpenHarness 只有 query loop、tools 和 tasks，它仍然主要是：

- 交互式；
- 当前会话驱动；
- 由用户或模型当下触发。

而 cron system 让它进一步具备：

- 时间驱动；
- 长周期自动化；
- 持久 scheduler；
- 异步 execution history；
- 可选的自动通知。

所以这层并不是“顺手加一个定时器”，而是在把 OpenHarness 从：

```text
会话内 agent runtime
```

进一步推向：

```text
可长期运行的本地 automation runtime
```

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/services/cron.py` | cron registry helper | job 如何被校验、保存、启停、更新 next_run？ |
| `src/openharness/services/cron_scheduler.py` | scheduler daemon | 哪些 job 到点、如何执行、如何记 history？ |
| `src/openharness/tools/cron_create_tool.py` | cron 创建工具 | tool 层如何创建/替换一个 scheduled job？ |
| `src/openharness/tools/cron_list_tool.py` | cron 列表工具 | scheduler 是否运行、job 状态和 next_run 如何查看？ |
| `src/openharness/tools/cron_toggle_tool.py` | 开关工具 | job 如何启用/禁用？ |
| `src/openharness/tools/cron_delete_tool.py` | 删除工具 | job 如何从 registry 删除？ |
| `src/openharness/cli.py` | CLI 控制面 | `oh cron start/stop/status/list/history/logs` 如何组织？ |
| `tests/test_services/test_cron.py` | registry 测试 | cron expression、timezone、CRUD、toggle、mark_run 如何验证？ |
| `tests/test_services/test_cron_scheduler.py` | scheduler 测试 | due-job detection、job execution、history、daemon 启动如何验证？ |

---

## 相对上一章新增了什么

上一章 `s09` 讲的是：

- background task runtime
- subprocess worker
- task manager
- task output / status / follow-up。

这一章补上的则是：

- 调度信息如何持久化；
- 到点 job 如何被 daemon 自动执行；
- cron history 与 daemon logs 如何形成长期运行记录；
- CLI 与 tool 分别如何控制 scheduled execution。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
一个支持后台任务的 agent runtime
```

进一步推进到了：

```text
一个同时支持交互式执行、后台任务和定时自动化的 runtime
```

下一章就会继续进入另一条更偏“多智能体协作”的主线：  
既然单个后台 agent 已经能被 spawn 和跟踪，那么 swarm、subagent、teamwork 又是如何在这套 runtime 上搭起来的？

---

## 常见误解

### 误解 1：cron job 一创建就会自动执行

不对。  
创建 job 只是写入 registry；scheduler daemon 还需要显式启动。

### 误解 2：cron system 就是给 shell 命令加个时间表

不完全对。  
它还支持 `agent_turn` payload，把定时调度接到 agent application surface。

### 误解 3：`next_run` 直接按 job 的本地时区字符串比较

不对。  
表达式可以按 timezone 解释，但最终 `next_run` 统一转成 UTC 存储和比较。

### 误解 4：history 和 log 是一回事

不对。  
`cron_history.jsonl` 是 job 执行记录，`cron_scheduler.log` 是 daemon 自身日志。

### 误解 5：tool 层和 CLI 层是在重复实现同一件事

不准确。  
tool 层更偏模型/agent 对 job 的管理，CLI 层更偏人类对 daemon 生命周期与运维信息的控制。

---

## 试一试

### 练习 1：区分 task 与 cron

请分别用一句话解释：

- task system 在回答什么问题；
- cron system 在回答什么问题。

### 练习 2：画出一个 due job 的执行链路

请至少包含以下节点：

- `upsert_cron_job(...)`
- `run_scheduler_loop(...)`
- `_jobs_due(...)`
- `execute_job(...)`
- `mark_job_run(...)`
- `append_history(...)`

### 练习 3：解释为什么 `next_run` 要统一成 UTC

请至少从下面三个角度回答：

- 多时区解释
- scheduler 比较逻辑
- 持久化一致性

### 练习 4：思考一个排障问题

如果你发现某个 cron job 明明已经配置好了，但一直没有触发，你会优先检查哪三件事？

提示：可以从下面几个词开始：

- `enabled`
- scheduler daemon
- `next_run`
- `_jobs_due(...)`
- `cron_scheduler.pid`

---

[目录](./README.md) | [上一章](./s09-tasks-and-background-workers.md) | [下一章](./s11-swarm-subagents-and-teamwork.md)
