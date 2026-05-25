# s07 · Permissions and Sandbox / Permissions 与 Sandbox

[目录](./README.md) | [上一章](./s06-commands-skills-hooks-and-plugins.md) | [下一章](./s08-react-tui-and-backend-host.md)

> OpenHarness 不只是在“能执行动作”的意义上做 agent。  
> 它同样把“哪些动作可以执行、在哪个边界里执行、何时必须先问用户”做成了 runtime 的正式子系统。

<p align="center">
  <img src="../../assets/scene-governance.png" alt="OpenHarness Permissions and Sandbox" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 的 permission system 到底在限制什么？
- `PermissionChecker` 如何结合 tool 名称、读写属性、路径和命令做判断？
- `default`、`plan`、`full_auto` 三种模式分别意味着什么？
- sensitive path protection 为什么是“内建且不可覆盖”的？
- sandbox 和 permission 有什么区别，为什么两者都需要？
- Docker sandbox、`srt` sandbox runtime、path validator 分别在什么层发挥作用？

---

## 问题：为什么“让模型能调用工具”还远远不够

前两章我们已经看到：

- tool 让模型能做事；
- command / skill / hook / plugin 让 runtime 有了更多控制面和扩展面。

但如果只有这些能力，没有治理边界，系统就会立刻暴露出几个风险：

- 模型可能在默认情况下直接执行会修改工作树的命令；
- 读文件工具可能被引导去访问敏感凭证路径；
- 写文件工具可能越过项目目录，改到用户机器的其它地方；
- shell 命令可能在本机进程空间里拥有过大的权限和网络能力。

所以一个真正的 harness 必须同时回答两件事：

```text
能不能执行这次动作？        → permission
就算执行，也被限制在哪？    → sandbox
```

这两者非常接近，但不是一回事。

---

## 先建立直觉：permission 是“决策层”，sandbox 是“执行边界层”

先给出一个最重要的区分：

| 子系统 | 核心问题 | 作用时机 |
| --- | --- | --- |
| Permission | 这次调用能不能被允许？ | 执行前决策 |
| Sandbox | 就算允许，它被限制在什么环境里跑？ | 执行时隔离 |

换句话说：

```text
PermissionChecker 像门卫
Sandbox 像围栏和隔离房间
```

### 一个很典型的例子

假设 assistant 想调用 `edit_file`：

1. `PermissionChecker` 先判断：
   - 这是 mutating tool 还是只读 tool？
   - 当前模式是不是 plan mode？
   - 是否需要先向用户确认？

2. 如果 permission 通过，真正执行时还会继续受到 sandbox 约束：
   - 这个路径是否在允许的项目边界内？
   - 如果是 shell 命令，是否在受限运行环境中执行？
   - 网络或额外挂载是否被限制？

这就是“双层防线”的意义。

---

## 解决方案：把治理拆成“判定 + 约束”两层

OpenHarness 的治理主链，可以先压缩成下面这样：

```text
assistant 发出 tool_use
  ↓
_execute_tool_call(...)
  ↓
PermissionChecker.evaluate(...)
  ├─ 拒绝
  ├─ 允许
  └─ 要求确认
  ↓
若允许执行
  ↓
具体 tool.execute(...)
  ↓
文件工具再做 sandbox path 校验
  ↓
shell 工具 / 子进程可进一步走 sandbox backend
```

这条链说明：

- permission 是 query loop 的正式阶段；
- sandbox 不是一个外围可选脚本，而是工具执行路径中的环境边界。

---

## `PermissionChecker`：动作执行前的判定引擎

### 入口在哪里

`src/openharness/permissions/checker.py:57` 定义了 `PermissionChecker`。  
最关键的方法是：

```python
PermissionChecker.evaluate(
    tool_name,
    is_read_only=...,
    file_path=...,
    command=...,
)
```

它返回 `PermissionDecision`：

- `allowed`
- `requires_confirmation`
- `reason`

这说明 permission 系统不是简单布尔开关，而是一个三态判断器：

```text
直接允许
直接拒绝
需要用户确认后再决定
```

### 为什么输入不只有 tool name

`PermissionChecker.evaluate(...)` 接收的不只是 `tool_name`，还包括：

- `is_read_only`
- `file_path`
- `command`

这很关键，因为很多风险判断并不是“这个工具本身危险”，而是：

- 它是不是在当前调用里会写入；
- 它是不是在碰敏感路径；
- 它执行的命令文本是不是命中危险模式。

也就是说，OpenHarness 判断的是：

> 这一次具体调用的风险，而不是抽象工具类别本身。

---

## Sensitive path protection：为什么某些路径永远拒绝

`src/openharness/permissions/checker.py:18` 开始定义了 `SENSITIVE_PATH_PATTERNS`，包括：

- `~/.ssh/*`
- `~/.aws/credentials`
- `~/.config/gcloud/*`
- `~/.azure/*`
- `~/.gnupg/*`
- `~/.docker/config.json`
- `~/.kube/config`
- `~/.openharness/credentials.json`
- `~/.openharness/copilot_auth.json`

### 为什么这一层非常重要

源码注释已经说得很明确：

> 这些高价值凭证路径的保护不受 permission mode 或用户配置覆盖。

这意味着即使你切到 `full_auto`，即使某些用户规则允许更激进的执行，这一层 built-in protection 仍然存在。

### 这是为了防什么

它的主要目标是：

- LLM 自发误操作；
- prompt injection 驱动的越权读取；
- 利用读文件 / grep / glob 之类工具去窃取本机凭证。

所以这里不是“用户体验限制”，而是防御式设计。

---

## 显式 allow/deny：用户配置如何参与 permission 决策

在 sensitive path 之外，`PermissionChecker` 还会按顺序检查：

### 1. 工具 deny list

如果 `tool_name` 在 `denied_tools` 里，直接拒绝。

### 2. 工具 allow list

如果 `tool_name` 在 `allowed_tools` 里，直接允许。

### 3. 路径级规则

如果存在 `path_rules`，会把 `file_path` 和 rule pattern 做 glob 匹配：

- 命中 deny rule → 拒绝
- allow rule 则构成白名单风格的放行信息

### 4. command deny patterns

如果工具输入里带 `command`，还会检查它是否命中 `denied_commands` 模式。

这一层的意义是：

```text
系统内建一层硬保护
+ 用户/项目可配置的一层策略保护
```

所以 OpenHarness 的 permission 不是死的，也不是完全放开的。

---

## 三种 permission mode：default、plan、full_auto

`src/openharness/permissions/modes.py:8` 定义了三种模式：

- `DEFAULT`
- `PLAN`
- `FULL_AUTO`

这三种模式是理解 OpenHarness 交互风格的关键。

### 1. `default`

这是最常规的模式。

其语义大致是：

- 只读工具默认允许；
- mutating tools 不直接跑；
- 需要用户确认后才能执行；
- 同时会给出 reason，告诉你为什么要确认。

在 `src/openharness/permissions/checker.py:143` 之后可以看到，默认模式下对 mutating tools 会返回：

- `allowed=False`
- `requires_confirmation=True`

所以 default mode 的关键不是“阻止一切写操作”，而是：

> 让写操作必须显式经过用户确认。

### 2. `plan`

这是更严格的模式。

`src/openharness/permissions/checker.py:136` 之后会明确：

- 只读工具仍然允许；
- mutating tools 直接被 block；
- reason 会说明：plan mode blocks mutating tools until user exits plan mode。

这和 default mode 的区别在于：

- default：写操作可以确认后执行；
- plan：写操作根本不应该发生。

所以 plan mode 不只是“更谨慎一点”，而是把当前阶段明确定位为：

```text
探索 / 理解 / 设计阶段
而不是实施阶段
```

### 3. `full_auto`

这是最宽松的模式。

`src/openharness/permissions/checker.py:128` 附近可以看到：

- 只要没命中显式 deny、敏感路径保护等硬限制；
- 系统就会放行工具调用。

但要特别注意：

> full_auto 也不是完全无边界。

因为 sensitive path protection 仍然先于 mode 生效。

---

## 只读工具为什么几乎总是被特殊对待

`PermissionChecker` 有一个非常重要的判断：

```text
if is_read_only:
    return allowed
```

这背后其实体现了 OpenHarness 对 agent 交互的一种整体哲学：

- 探索和理解是 agent 正常工作的前提；
- 阻止所有读取会让 agent 基本失能；
- 真正需要更强控制的，是会改动环境的操作。

所以你会看到：

- `read_file`
- `glob`
- `grep`
- `skill`
- 各类状态查询工具

通常比写文件、跑 shell、建任务、改配置更容易默认通过。

这就是为什么上一章里 `BaseTool.is_read_only(...)` 那个看似简单的方法，其实是 governance 的关键输入。

---

## permission 判断在 query loop 的什么位置发生

这一点必须和 `s03`、`s05` 连起来看。

`src/openharness/engine/query.py:887` 的 `_execute_tool_call(...)` 中，执行顺序大致是：

```text
PRE_TOOL_USE hook
  ↓
ToolRegistry 查工具
  ↓
input_model 校验
  ↓
抽取 file_path / command
  ↓
PermissionChecker.evaluate(...)
  ↓
必要时调用 permission_prompt
  ↓
tool.execute(...)
```

这意味着 permission 处在两个很关键的位置之间：

- 先于真正的工具执行；
- 晚于 schema 校验和 tool 查找。

换句话说，OpenHarness 先确保“这确实是一个合法的工具调用”，再判断“它能不能跑”。

---

## `permission_prompt`：为什么用户确认不是 UI 自己决定的

在 `src/openharness/engine/query.py:939` 之后你能看到：

- 如果 decision 不允许，但 `requires_confirmation=True`；
- 且 `permission_prompt` 存在；
- engine 会调用这个 prompt 回调向用户请求确认。

这和之前 `ask_user_prompt` 的设计很像：

> 交互显示属于 UI，但“何时必须征求确认”属于 engine 语义。

所以 permission prompt 不是 UI 自己随便加个弹窗，而是 runtime 在严格时机下触发的正式步骤。

---

## shell 命令为什么还会带额外提示

`src/openharness/permissions/checker.py:172` 之后有 `_bash_permission_hint(...)`。  
它会对安装、scaffold 一类命令追加额外提示，比如：

- `npm install`
- `pnpm install`
- `pip install`
- `create-next-app`
- `npm init`

这说明 permission 系统不仅在决定 allow/deny，还在尽量把“为什么要谨慎”解释给用户。

这一步的价值在于：

- 减少用户觉得系统“莫名其妙拦我”；
- 明确告诉用户这类命令属于改变 workspace 的操作；
- 把治理逻辑和用户沟通结合起来。

---

## Sandbox：为什么 permission 通过后还需要第二层边界

到这里你已经知道 permission 是“能不能执行”。  
但即使 permission 放行，我们仍然要回答另一个问题：

```text
这次执行是在多大范围内生效？
```

这就是 sandbox 的职责。

### sandbox 不等于 permission

举个例子：

- permission 可以允许一次 `write_file`；
- 但 sandbox 仍然可以阻止它写到项目目录之外。

再比如：

- permission 可以允许执行某个 bash 命令；
- 但 sandbox 可以让它在受限环境中运行，禁掉网络或限制挂载。

所以 sandbox 是环境隔离，不是交互许可。

---

## `validate_sandbox_path(...)`：文件边界的最小核心

`src/openharness/sandbox/path_validator.py:8` 的 `validate_sandbox_path(...)` 很值得注意。

它的逻辑很直接：

1. 先看目标路径是否位于 `cwd` 下；
2. 如果不在，再检查是否落入额外允许路径；
3. 否则返回拒绝和原因。

这意味着文件工具的基本隔离边界是：

```text
默认只能操作当前项目目录
除非 settings 明确允许额外路径
```

### 这层是怎么被文件工具使用的

你在这些工具里都能看到同样的模式：

- `src/openharness/tools/file_read_tool.py:38`
- `src/openharness/tools/file_write_tool.py:35`
- `src/openharness/tools/file_edit_tool.py:36`

它们都会先检查：

- 是否有 active docker sandbox；
- 若有，则调用 `validate_sandbox_path(...)`；
- 若路径越界，直接返回 `Sandbox: ...` 错误。

这说明 sandbox 边界不是一个抽象概念，而是真的嵌在文件工具执行前。

---

## `srt` sandbox runtime：命令包装型沙箱

`src/openharness/sandbox/adapter.py` 描述了另一类 sandbox：围绕 `srt` CLI 的 runtime sandbox。

### 它解决什么问题

与文件工具的路径边界不同，这一层更偏向：

- 给子进程附加受限网络策略；
- 附加受限文件系统 allow/deny 规则；
- 在支持的平台上把命令包进 sandbox runtime CLI 里执行。

### 核心流程

`wrap_command_for_sandbox(...)` 会：

- 根据 settings 构建 sandbox runtime 配置；
- 检查当前平台与 `srt` 可用性；
- 把原始 argv 包装成：
  - `srt --settings <tmpfile> -c <escaped-command>`

这说明 sandbox runtime 不是改写业务逻辑，而是对“子进程执行命令”做一层外包裹。

### 为什么要单独写设置文件

`build_sandbox_runtime_config(...)` 会把 OpenHarness settings 转成 `srt` 需要的 payload，包含：

- network allowed / denied domains
- filesystem allowRead / denyRead / allowWrite / denyWrite

也就是说，OpenHarness 并没有自己重新实现一个进程沙箱，而是把自己的治理配置翻译给底层 sandbox runtime。

---

## Docker sandbox：会话级隔离环境

除了 `srt` 这种命令包装型沙箱，OpenHarness 还支持 Docker backend。

### 入口在哪里

- `src/openharness/sandbox/docker_backend.py`
- `src/openharness/sandbox/session.py`

### `DockerSandboxSession` 做什么

`src/openharness/sandbox/docker_backend.py:61` 的 `DockerSandboxSession` 负责：

- 为一个 OpenHarness session 管理长生命周期容器；
- 在 session start 时启动容器；
- 在 session end 时停止容器；
- 用 `docker exec` 在容器内执行命令。

### 这种模型和 `srt` 的区别

你可以粗略这样理解：

| 方案 | 粒度 | 典型方式 |
| --- | --- | --- |
| `srt` sandbox runtime | 单次子进程包装 | 命令外包一层 `srt -c` |
| Docker sandbox | 整个会话级隔离环境 | 先起容器，再在容器里执行 |

### Docker backend 的关键限制

从 `docker_backend.py` 里能看到一些重要约束：

- 默认 `--network none`，尽量关闭网络；
- 把项目目录 bind-mount 到容器里；
- 可以设置 CPU / memory limit；
- 可以额外挂载额外目录；
- 容器生命周期和 session 绑定。

这说明 Docker backend 更像“给当前 agent session 单独开一个隔离工作舱”。

---

## sandbox 生命周期如何接进 runtime

`src/openharness/ui/runtime.py:411` 之后可以看到：

- 如果配置启用了 Docker sandbox，`build_runtime()` 期间会调用 `start_docker_sandbox(...)`；
- `close_runtime(...)` 时会调用 `stop_docker_sandbox()`。

这说明 sandbox 不是某次工具调用临时创建的，而是可以成为 runtime bundle 生命周期的一部分。

### `session.py` 做了什么

`src/openharness/sandbox/session.py` 里维护了模块级 `_active_session`：

- `start_docker_sandbox(...)`
- `stop_docker_sandbox()`
- `is_docker_sandbox_active()`
- `get_docker_sandbox()`

也就是说，其它工具只需要问一句：

```text
当前有没有 active sandbox？
```

而不需要自己管理容器创建和销毁。

---

## permission 和 sandbox 结合起来看，才是真正的安全边界

现在把两层合在一起看：

### 写文件场景

```text
assistant 想 write_file
  ↓
PermissionChecker 判断：
  - 当前模式是否允许
  - 是否需要确认
  ↓
若允许
  ↓
FileWriteTool.execute(...)
  ↓
若 sandbox active，则 validate_sandbox_path(...)
  ↓
只有路径合规才真正写入
```

### shell 场景

```text
assistant 想 bash
  ↓
PermissionChecker 判断：
  - bash 是否被 deny
  - 命令是否命中 denied_commands
  - 当前模式是否要求确认
  ↓
若允许
  ↓
子进程可能进一步被 srt / Docker sandbox 包裹
  ↓
实际运行在受限环境中
```

所以真正的执行边界不是单点，而是：

```text
permission decision
+ runtime confirmation
+ sandbox path boundary
+ sandbox process isolation
```

---

## 为什么这是 OpenHarness 架构里不可缺的一层

如果没有 permission：

- default mode 下所有写操作都会直接发生；
- 用户很难区分“阅读代码”和“改动环境”两类动作；
- plan mode 也无法真的保证只探索不实施。

如果没有 sandbox：

- 即使 permission 判断正确，执行一旦放行，仍可能越界影响本机环境；
- 文件工具可能读写到项目之外；
- shell 命令可能以过宽松的宿主环境权限运行。

所以这一层不是“锦上添花的安全特性”，而是 harness 能否进入真实工程使用场景的前提。

---

## 用一张图串起来：治理边界在整条执行链中的位置

```text
build_runtime()
  ↓
创建 PermissionChecker
  ↓
按配置决定是否启动 Docker sandbox
  ↓
QueryEngine 持有 permission_checker
  ↓
run_query(...)
  ↓
assistant 发出 tool_use
  ↓
_execute_tool_call(...)
  ↓
PermissionChecker.evaluate(...)
  ├─ deny
  ├─ confirm
  └─ allow
  ↓
具体 tool.execute(...)
  ↓
文件工具 / 子进程再受 sandbox 边界约束
  ↓
ToolResultBlock 回灌模型
```

如果你把这一张图和前几章拼起来，就会更清楚：

- `s04` 解释模型看到了什么；
- `s05` 解释模型能做什么；
- `s06` 解释用户和扩展如何介入；
- `s07` 则解释这些动作为什么没有失控。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/permissions/checker.py` | 权限判定引擎 | 一次 tool 调用为什么会被允许、拒绝或要求确认？ |
| `src/openharness/permissions/modes.py` | 权限模式枚举 | default / plan / full_auto 分别代表什么？ |
| `src/openharness/sandbox/path_validator.py` | 路径边界检查 | 文件工具怎样保证只在允许目录内操作？ |
| `src/openharness/sandbox/adapter.py` | `srt` 适配层 | 子进程如何被包装进 sandbox runtime？ |
| `src/openharness/sandbox/docker_backend.py` | Docker 隔离后端 | 会话级容器沙箱如何启动和执行命令？ |
| `src/openharness/sandbox/session.py` | sandbox 会话注册表 | active Docker sandbox 如何被全局跟踪？ |
| `src/openharness/tools/file_read_tool.py` | 只读文件工具样板 | sandbox path 校验如何嵌入只读工具？ |
| `src/openharness/tools/file_write_tool.py` | 写文件工具样板 | 写入动作怎样同时受 permission 与 sandbox 约束？ |
| `src/openharness/tools/file_edit_tool.py` | 编辑工具样板 | 字符串替换型编辑怎样接入治理链？ |
| `src/openharness/ui/runtime.py` | runtime 装配入口 | PermissionChecker 与 sandbox 生命周期如何进入 runtime？ |

---

## 相对上一章新增了什么

上一章 `s06` 讲的是：

- commands、skills、hooks、plugins 分别从什么入口作用于系统；
- 扩展面和控制面如何拆分。

这一章则补上了更底层的约束面：

- 工具能不能执行；
- 写操作什么时候必须先问用户；
- 文件和子进程即使执行，也被限制在什么边界；
- 为什么敏感路径保护不能被轻易绕过。

所以到这里，你对 OpenHarness 的理解已经从“会执行的 agent”进一步推进到：

```text
一个受治理、可控、带执行边界的 agent runtime
```

下一章就会转向界面分层：  
既然 Python runtime 里已经有 engine、tools、permissions、hooks，那么 React/Ink 终端前端和 backend host 又是怎么接上这套 runtime 的？

---

## 常见误解

### 误解 1：permission 和 sandbox 是同一件事

不对。  
permission 是执行前的决策，sandbox 是执行时的环境边界。

### 误解 2：full_auto 就意味着完全没有限制

不对。  
内建 sensitive path protection 仍然会生效。

### 误解 3：plan mode 只是“更谨慎的 default mode”

不够准确。  
plan mode 会直接阻断 mutating tools，而不是仅仅改成确认后执行。

### 误解 4：只有 BashTool 才需要治理边界

不对。  
读写文件工具同样需要路径边界与敏感路径保护。

### 误解 5：sandbox 只是部署层附加能力，和 runtime 关系不大

也不对。  
OpenHarness 在 runtime 构建、tool 执行和 session 生命周期里都明确接入了 sandbox。

---

## 试一试

### 练习 1：区分 permission 与 sandbox

请分别用一句话说明：

- permission 在回答什么问题；
- sandbox 在回答什么问题。

### 练习 2：解释三种 permission mode

请尝试分别描述：

- default mode
- plan mode
- full_auto mode

重点说明 mutating tools 在三种模式下的不同命运。

### 练习 3：思考一个排障问题

如果你发现 `write_file` 调用已经拿到用户确认，却仍然返回 `Sandbox: ...` 错误，你会优先检查哪三件事？

提示：可以从下面三个词开始：

- `cwd`
- `validate_sandbox_path(...)`
- extra allowed paths

### 练习 4：思考为什么 sensitive path protection 必须内建

为什么 OpenHarness 不把所有权限规则都留给用户配置，而要把某些凭证路径写成不可覆盖的 hard rule？

---

[目录](./README.md) | [上一章](./s06-commands-skills-hooks-and-plugins.md) | [下一章](./s08-react-tui-and-backend-host.md)
