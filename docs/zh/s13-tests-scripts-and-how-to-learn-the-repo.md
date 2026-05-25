# s13 · Tests, Scripts, and How to Learn the Repo / Tests、脚本与如何继续学这个仓库

[目录](./README.md) | [上一章](./s12-ohmo-as-an-app-on-top.md) | [下一章](./s14-contributor-roadmap-and-practical-exercises.md)

> 真正帮助你掌握 OpenHarness 的，不只有源码本身。  
> `tests/` 告诉你作者认为什么行为必须成立，`scripts/` 告诉你这个仓库希望怎样被真实运行，而它们合起来，就是最实用的“继续学仓库”路线图。

<p align="center">
  <img src="../../assets/cli-typing.gif" alt="OpenHarness CLI demo" width="760">
</p>

---

## 本章要回答的问题

- 为什么说 `tests/` 是理解 OpenHarness 设计意图的捷径？
- `scripts/` 和 `tests/` 在这个仓库里分别扮演什么角色？
- 如果我想理解某个子系统，应该先看哪类测试？
- `e2e_smoke.py`、`local_system_scenarios.py`、`test_cli_flags.py` 分别在验证什么？
- `README.md`、`CONTRIBUTING.md`、`docs/SHOWCASE.md` 怎样帮助你从“看代码”过渡到“会用仓库”？
- 如果我要继续深入 OpenHarness，下一步最有效的学习顺序是什么？

---

## 问题：为什么只靠读源码很容易“知道文件很多，但不知道作者在保证什么”

到前面几章为止，我们已经按主链路读过了：

- CLI 启动；
- runtime 装配；
- QueryEngine 与 query loop；
- prompt/context/memory；
- tools / commands / skills / hooks / plugins；
- permissions / sandbox；
- React TUI；
- tasks / cron / swarm / ohmo。

如果这时候你直接继续在 `src/openharness/` 里随机读文件，很容易遇到一个新问题：

```text
我大概知道系统有哪些部件
但我不知道作者最在意哪些行为边界
```

而工程仓库里最能回答这个问题的，往往不是再多看几个实现文件，而是：

- `tests/`
- `scripts/`
- `README*`
- `CONTRIBUTING.md`
- `docs/SHOWCASE.md`

因为这些地方分别在回答：

- 什么行为必须成立；
- 什么路径应该真实可运行；
- 仓库对外怎么介绍自己；
- 贡献者应该如何验证改动；
- 哪些 workflow 是作者认为值得展示的。

---

## 先建立直觉：tests 是“行为规格书”，scripts 是“可运行场景库”

先给出这章最重要的区分：

| 位置 | 核心问题 | 你能学到什么 |
| --- | --- | --- |
| `tests/` | 系统保证什么行为成立？ | 边界、契约、回归点 |
| `scripts/` | 系统怎样被真实跑起来？ | 用法、集成路径、E2E 习惯 |
| `README*` / `CONTRIBUTING.md` / `SHOWCASE.md` | 仓库怎样向用户和贡献者解释自己？ | 官方叙事、支持面、验证方式 |

换句话说：

```text
tests 更像规格
scripts 更像演示和冒烟场景
repo docs 更像官方导航
```

### 为什么这点特别重要

因为 OpenHarness 不是一个只有几个纯函数的库。  
它是一个：

- 有 CLI；
- 有 React TUI；
- 有模型调用；
- 有工具系统；
- 有长期状态；
- 有多 agent；
- 有 ohmo 上层应用；
- 还有打包、安装、兼容 provider 等外围面。

这种仓库如果只看实现，非常容易陷入：

- 知道“它能做很多事”；
- 但不知道“哪些是核心契约，哪些只是实现细节”。

测试和脚本恰好把这层边界钉得更清楚。

---

## 解决方案：把学习路线切成“源码主链 + 行为验证 + 可运行案例”三层

这章建议你建立一个更稳的学习方法：

```text
第一层：源码主链
  cli → runtime → engine → tools → permissions → tasks → swarm → ohmo

第二层：行为验证
  对应子系统去读 tests，确认作者真正保证什么

第三层：可运行案例
  去看 scripts / README / SHOWCASE，理解系统在真实场景中怎么被使用
```

这三层合起来，才是最接近真实工程阅读的方法。

### 一个非常实用的读法

假设你现在想学 “后台 agent + subagent” 这一块：

1. 先读 `src/openharness/tasks/*` 和 `src/openharness/swarm/*`
2. 再读：
   - `tests/test_tasks/test_manager.py`
   - `tests/test_tools/test_task_tools.py`
   - `tests/test_swarm/*`
3. 最后看：
   - `scripts/test_harness_features.py`
   - `scripts/e2e_smoke.py`

这样你会同时得到：

- 代码结构；
- 作者的行为预期；
- 真实跑起来时的使用方式。

---

## `tests/`：为什么它是 OpenHarness 的“行为地图”

先看目录直觉：

```text
tests/
├── test_api/
├── test_commands/
├── test_config/
├── test_coordinator/
├── test_engine/
├── test_hooks/
├── test_mcp/
├── test_memory/
├── test_ohmo/
├── test_permissions/
├── test_plugins/
├── test_prompts/
├── test_sandbox/
├── test_services/
├── test_skills/
├── test_swarm/
├── test_tasks/
├── test_tools/
└── test_ui/
```

这不是随便按技术名堆出来的目录。  
它非常接近我们前面章节讲过的系统分层。

### 这意味着什么

这意味着你几乎可以把 `tests/` 当成一张“子系统索引图”：

| 目录 | 对应的系统层 |
| --- | --- |
| `test_engine/` | QueryEngine 与底层 loop |
| `test_tools/` | tool surface 和 tool/runtime 接缝 |
| `test_ui/` | React backend host、launcher、协议层 |
| `test_tasks/` | 后台任务和 worker protocol |
| `test_services/` | cron / scheduler 等服务层 |
| `test_swarm/` | 多 agent / team / backend / mailbox / worktree |
| `test_ohmo/` | app-layer 语义：workspace / gateway / persona |
| `test_permissions/` + `test_sandbox/` | 治理边界 |
| `test_plugins/` + `test_skills/` + `test_hooks/` | 扩展生态 |

所以，`tests/` 在这个仓库里不是“写完功能后补几条单测”，而更像：

```text
作者对系统契约的分层表达
```

---

## 一个小但关键的细节：`tests/conftest.py` 在告诉你什么

`tests/conftest.py:10` 里有一个很小但很说明问题的 fixture：

```python
@pytest_asyncio.fixture(autouse=True)
async def _reset_background_task_manager():
    yield
    await shutdown_task_manager()
```

### 这段代码为什么值得注意

它说明作者已经默认：

- 测试之间会共享某些后台 runtime 状态；
- task manager 这类全局/单例式运行时设施，如果不在测试后清理，会相互污染。

这其实从侧面反映了 OpenHarness 的一个架构特征：

```text
它不是纯函数式库
而是带长期运行态和后台组件的应用型 runtime
```

所以连测试基础设施都必须处理生命周期收尾。

---

## `tests/test_tools/test_task_tools.py`：为什么它是“工具面如何接到后台任务系统”的规格书

这组测试特别适合拿来理解一个关键接缝：

- tool 表面上是模型调用入口；
- 但真正的异步执行其实落到 task manager。

### 这组测试在验证什么

比如 `tests/test_tools/test_task_tools.py:32` 开始的：

- `test_task_create_and_output_tool(...)`
- `test_task_update_tool_updates_metadata(...)`

会验证：

- `TaskCreateTool` 确实能创建后台任务；
- `TaskOutputTool` 能读到输出；
- `TaskUpdateTool` 改的是 coordination metadata，而不是执行逻辑本身。

### 更关键的是 subagent 回归测试

`tests/test_tools/test_task_tools.py:103` 的测试名字就非常直接：

- `test_agent_tool_uses_subprocess_backend_and_task_is_pollable(...)`

它验证的是：

```text
AgentTool 必须使用 subprocess backend
这样 spawned agent 才会注册到 BackgroundTaskManager
随后 task tools 才能轮询和读取它
```

测试里还有一段很关键的断言：

```python
assert "backend=subprocess" in result.output
assert "in_process_" not in result.output
```

这说明作者不仅关心“能 spawn agent”，更关心：

- spawn 之后能不能被 task tools 看见；
- UI / task_output / task_stop 这些外围能力能不能继续工作。

### 为什么这对学习很有帮助

因为如果你只看 `AgentTool` 实现，很容易觉得“只是换个 backend”。  
但测试明确告诉你：

```text
backend 的选择会影响整个后台任务控制面是否成立
```

这就是典型的“测试比实现更快揭示设计重点”。

---

## `tests/test_ui/test_react_backend.py`：为什么它是理解前后端协议边界的捷径

前面第八章讲过，React TUI 不是直接操作 runtime 对象，而是通过 backend host 协议通信。

这组测试就是这层协议边界的规格书。

### 它在验证什么

例如：

- `test_frontend_request_accepts_image_attachments()`
- `test_frontend_request_rejects_non_image_attachments()`
- `test_build_user_message_with_images()`
- `test_read_requests_resolves_permission_response_without_queueing(...)`
- `test_read_requests_resolves_edit_approval_response_without_queueing(...)`

### 这些测试透露了什么设计重点

#### 1. 图片不是“前端私有能力”

从：

```python
FrontendRequest.model_validate(...)
```

到：

```python
_build_user_message_with_images(...)
```

测试清楚地表达了：

- 图片输入先作为协议字段进入 backend；
- 再由 backend host 转成 `ConversationMessage` / `ImageBlock`。

#### 2. permission response 和 edit approval response 不是普通请求

看这类断言：

```python
assert fut.done()
queued = await host._request_queue.get()
assert queued.type == "shutdown"
```

它的意思不是“拿到一个 shutdown 很重要”，而是：

```text
permission_response 会被就地消化
不会像 submit_line 那样排队进入普通请求流
```

这和我们前面讲的 backend host 分层完全一致。

### 为什么建议优先读 UI 测试而不是直接读全部 frontend 代码

因为 UI 这层跨：

- Python backend；
- JSON-lines 协议；
- React/Ink 前端；
- stdin/stdout / TTY 行为。

如果直接从实现入手，很容易在细节里迷路。  
测试则先告诉你：

- 哪些输入合法；
- 哪些消息不该进入普通队列；
- 哪些行为是回归点。

---

## `tests/test_services/test_cron.py`：为什么它是 scheduler 之前必须先读的那一层

这一组测试并不测 daemon 本身，而是先测 registry helpers：

- `validate_cron_expression(...)`
- `validate_timezone(...)`
- `next_run_time(...)`
- `upsert_cron_job(...)`
- `mark_job_run(...)`

### 它在教学上特别有价值的地方

它把 cron system 拆成了两个清楚层次：

| 层 | 你应该先理解什么 |
| --- | --- |
| registry helper | schedule 合法性、job 存储、next_run、last_status |
| scheduler daemon | due-job detection、执行、history、pid |

像 `tests/test_services/test_cron.py:53` 这种测试：

```python
nxt = next_run_time("0 18 * * *", base, tz="Asia/Hong_Kong")
assert nxt == datetime(2026, 1, 1, 10, 0, 0, tzinfo=timezone.utc)
```

就非常适合用来建立核心认知：

```text
cron 表达式可以按本地时区解释
但存储和比较统一回到 UTC
```

如果你直接先读 scheduler loop，反而可能错过这条更本质的规则。

---

## `tests/test_swarm/test_registry.py`：为什么它是学 backend auto-detection 的最短路径

swarm 相关实现分散在很多文件里：

- `registry.py`
- `subprocess_backend.py`
- `in_process.py`
- `team_lifecycle.py`
- `mailbox.py`
- `worktree.py`

如果你只是想先搞清一个问题：

```text
OpenHarness 到底怎么决定 teammate 用哪个 backend？
```

那 `tests/test_swarm/test_registry.py` 非常适合作为第一站。

### 这组测试在验证什么

- 默认会注册 `subprocess` 和 `in_process`
- `detect_backend()` 在不在 tmux 环境下会做不同选择
- detect 结果会缓存
- `reset()` 会清缓存
- `available_backends()` 输出是稳定排序的

例如：

```python
def test_detect_backend_returns_subprocess_when_not_in_tmux(monkeypatch):
    monkeypatch.delenv("TMUX", raising=False)
    registry = BackendRegistry()
    detected = registry.detect_backend()
    assert detected == "subprocess"
```

这类测试的价值在于：

- 它不让你先陷进 spawn 细节；
- 它先把“选择规则”讲清楚。

这对读复杂多后端系统非常重要。

---

## `tests/test_ohmo/test_cli.py`：为什么它比单看 `ohmo/cli.py` 更能看出产品边界

`ohmo/cli.py` 已经能让你看到很多命令和配置流。  
但真正让产品边界清晰起来的，是它的测试。

### 这组测试在验证什么

比如：

- `test_ohmo_help()`
- `test_ohmo_init_and_doctor(...)`
- `test_ohmo_init_existing_workspace_points_to_config(...)`
- `test_ohmo_init_noninteractive_defaults_to_deny_all_remote_access(...)`
- `test_ohmo_init_interactive_allows_blank_allow_from_for_secure_default(...)`
- `test_ohmo_config_interactive_can_restart_gateway(...)`

### 它告诉你什么

#### 1. ohmo 是 app，不是简单 mode

help 输出里必须出现：

- `personal-agent app`
- `config`

这不是文案小事，而是在测试里确认 ohmo 的定位。

#### 2. workspace 和 doctor 是正式产品面

`init` 之后立即跑 `doctor`，并断言：

- `workspace: ok`
- 输出包含 workspace 路径

说明“把 workspace 做实”是产品契约的一部分。

#### 3. gateway 的安全默认值是 deny-all

这一条尤其值得注意。像下面的测试断言：

```python
assert config["channel_configs"]["telegram"]["allow_from"] == []
assert "Remote access denied until allow_from is configured for: telegram" in result.output
```

这清楚表达了：

```text
ohmo 允许你开启远程渠道
但默认边界是拒绝远程访问，直到你显式配置 allow_from
```

如果只看 CLI 实现，你未必会这么快意识到这是一条产品哲学。

---

## `scripts/`：为什么它不是“杂项目录”，而是仓库的可运行案例层

再看 `scripts/` 目录，就会发现它并不是随便塞了几个脚本：

```text
scripts/
├── e2e_smoke.py
├── local_system_scenarios.py
├── test_cli_flags.py
├── test_harness_features.py
├── test_real_skills_plugins.py
├── react_tui_e2e.py
├── test_tui_interactions.py
├── test_docker_sandbox_e2e.py
└── ...
```

这类脚本在 OpenHarness 里主要承担三种角色：

| 角色 | 典型脚本 | 用途 |
| --- | --- | --- |
| 真实 E2E 套件 | `e2e_smoke.py`、`test_harness_features.py` | 跑完整 agent 能力路径 |
| 本地系统集成验证 | `local_system_scenarios.py` | 在不依赖真实模型的情况下验证子系统拼装 |
| CLI / UI / sandbox 专项脚本 | `test_cli_flags.py`、`react_tui_e2e.py`、`test_docker_sandbox_e2e.py` | 对特定产品面做更真实的冒烟 |

所以 `scripts/` 更像：

```text
开发者手里的集成实验台
```

---

## `scripts/e2e_smoke.py`：为什么它像一份“全栈行为场景清单”

这个脚本非常适合拿来理解：

- OpenHarness 并不是只测一个 CLI 命令；
- 它会按场景验证多个系统能否真的拼起来工作。

### 它的结构很说明问题

开头就定义了：

```python
@dataclass(frozen=True)
class Scenario:
    name: str
    prompt: str
    expected_final: str
    required_tools: tuple[str, ...]
    validate: ScenarioValidate
    setup: ScenarioSetup | None = None
    ask_user_answer: str | None = None
```

### 这说明什么

这说明 E2E smoke 并不是“跑一条命令看看 exit code”。  
它把每个场景都建模成：

- 前置 setup；
- prompt；
- 期望命中的工具；
- 最终输出；
- 验证函数。

这是非常 agent-runtime 风格的测试方法。

### 场景覆盖了哪些系统

从 `choices=[...]` 你能直接看到它覆盖的范围：

- `file_io`
- `search_edit`
- `task_flow`
- `skill_flow`
- `mcp_model`
- `mcp_resource`
- `context_flow`
- `agent_flow`
- `remote_agent_flow`
- `plugin_combo`
- `ask_user_flow`
- `task_update_flow`
- `notebook_flow`
- `lsp_flow`
- `cron_flow`
- `worktree_flow`
- `issue_pr_context_flow`
- `mcp_auth_flow`

这相当于直接告诉你：

```text
作者认定这些能力都属于“真实系统表面”的一部分
```

### 为什么这个脚本特别适合“继续学习仓库”

因为它把很多零散子系统重新压回了统一框架：

```text
Scenario setup
  ↓
Runtime settings / tool registry / permission checker / MCP manager
  ↓
QueryEngine.submit_message(prompt)
  ↓
收集 ToolExecutionStarted / ToolExecutionCompleted / AssistantTurnComplete
  ↓
按场景 validate
```

如果你已经看过第 3～12 章，再回来读它，会非常容易把之前分散的知识重新串起来。

---

## `scripts/local_system_scenarios.py`：为什么它是“无真实模型情况下”的系统拼装演示

相对于 `e2e_smoke.py` 偏真实模型调用，`local_system_scenarios.py` 的一个很大特点是：

```python
class FakeApiClient:
    async def stream_message(self, request):
        del request
        raise AssertionError("No model call expected in local system scenarios")
```

### 这意味着什么

这意味着这个脚本的目标不是测模型回答质量，而是验证：

- MCP 管线能否接起来；
- plugin 安装/加载是否工作；
- bridge 路径是否正常；
- command registry 能否真实执行命令；
- 本地系统级集成是否成立。

### 它覆盖的 flow 很有代表性

例如：

- `_run_mcp_flow(...)`
- `_run_plugin_flow(...)`
- `_run_plugin_command_flow(...)`
- `_run_bridge_flow(...)`
- `_run_command_flow(...)`

再加上像下面这样的命令序列：

```python
for raw in [
    "/memory add Notes :: local command note",
    "/output-style set minimal",
    "/vim on",
    "/voice on",
    "/plan on",
    "/effort high",
    "/passes 2",
    "/tasks run printf 'local-command-task'",
    "/init",
]:
```

这其实非常像一个“本地系统自测剧本”。

### 为什么这个脚本对学习特别有帮助

因为它告诉你：

- 哪些子系统可以脱离真实模型单独测；
- command registry、plugin loader、MCP manager 这些层怎样在本地被拼起来；
- 开发者希望用什么方式快速验证一整段系统表面。

---

## `scripts/test_cli_flags.py`：为什么它是理解 CLI 产品面最直接的脚本

这个脚本不像前两个那样覆盖很多系统，而是很聚焦地回答一个问题：

```text
当前 CLI 对外暴露的 flag 和子命令，到底长什么样？
```

### 它在验证什么

比如：

- `test_help_output()`
- `test_print_mode()`
- `test_print_json()`
- `test_subcommand_mcp_list()`
- `test_subcommand_plugin_list()`
- `test_subcommand_auth_status()`

### 特别值得注意的断言

```python
checks = [
    "Oh my Harness!" in output,
    "Session" in output,
    "Model & Effort" in output,
    "Output" in output,
    "Permissions" in output,
    "System & Context" in output,
    "Advanced" in output,
    "--print" in output,
    "--model" in output,
    "--permission-mode" in output,
    "mcp" in output,
    "plugin" in output,
    "auth" in output,
]
```

这说明 help 输出本身就是一个产品契约。  
它不是“显示点东西就行”，而是明确要求：

- flag group 可见；
- 关键子命令存在；
- CLI 对外表面保持稳定。

### 学习角度怎么用它

如果你想快速搞清：

- CLI 现在重点宣传哪些能力；
- print mode / json mode 这些入口是否被官方视为核心；
- 哪些子命令是稳定暴露面的组成部分；

那这个脚本比你自己手动跑 `--help` 更高效，因为它直接告诉你：

```text
哪些输出是被测试锁定的
```

---

## `scripts/test_harness_features.py`：为什么它像“项目卖点”对应的验证清单

这个脚本非常适合和 README 一起看。

### 它在验证哪些大类能力

从函数名就能看到：

- `test_api_retry_config()`
- `test_api_retry_real_call()`
- `test_skills_loaded()`
- `test_skills_in_system_prompt()`
- `test_skill_tool_invocation()`
- `test_parallel_tools_code()`
- `test_path_permissions_deny()`
- `test_command_deny_pattern()`

### 这说明什么

这说明项目作者把下面这些点看作“值得单独强调的 harness feature”：

- API retry
- skills system
- system prompt 注入
- parallel tool execution
- path-level permissions
- denied command patterns

这恰好和 README 里对项目能力的叙事高度对齐。

所以你也可以把这个脚本理解成：

```text
README 里那些卖点，在代码里是怎样被验证的
```

---

## `scripts/test_real_skills_plugins.py`：为什么它能帮你理解“兼容生态”不是口头承诺

OpenHarness 一个很重要的定位，是兼容 Claude-style skills / plugins。

如果你想判断这件事是不是只停留在 README 文案上，这个脚本就是最好的答案。

### 它覆盖的内容

比如：

- 从 `anthropics/skills` 安装真实 skills
- 加载真实 skill registry
- 验证真实 skill 内容质量
- 用 `SkillTool` 加载真实 skill
- 检查真实 plugins 的 manifest / commands / hooks 结构

像这些代码：

```python
SKILLS_REPO = Path("/tmp/anthropic-skills/skills")
PLUGINS_REPO = Path("/tmp/openharness-test-plugins/plugins")
```

和：

```python
expected_any = {"pdf", "xlsx", "pptx", "frontend-design", "claude-api", "canvas-design"}
```

都在表明：

```text
作者真的把外部真实 skill/plugin 生态当成兼容目标来测
```

### 为什么这对学习仓库很重要

因为它能帮你把“扩展生态”从抽象概念变成具体判断：

- skill loader 兼容的具体形态是什么；
- plugin loader 对哪些 manifest 结构有预期；
- 哪些官方/外部资产是真正在测试里被拿来跑的。

---

## `README.md` / `README.zh-CN.md`：为什么它们不是学习文档，但仍然必须反复对照

前面在 `s00` 里提过：README 不是源码导读手册。  
但这不代表它们对学习没用。

### 它们最重要的作用

它们是仓库对外的“官方叙事层”，告诉你：

- 项目如何定义自己；
- 对外强调哪些 feature；
- 公开承诺支持哪些 provider / workflow / app surface；
- 哪些命令、模式和安装方式属于稳定入口。

例如 README 里非常明确地强调：

- `oh` 与 `ohmo`
- React/Ink TUI
- skills / plugins / memory / multi-agent
- `oh --dry-run`
- provider compatibility
- `ohmo` 的 workspace 与 gateway

### 为什么你做贡献时必须对照 README

因为 README 相当于：

```text
用户对这个仓库的第一印象和功能承诺
```

如果你改了：

- CLI flag；
- provider workflow；
- ohmo 配置流程；
- 安装/运行方式；
- 兼容性声明；

那 README 往往也需要一起更新。

这也是 `CLAUDE.md` 和 `CONTRIBUTING.md` 都反复强调的事情。

---

## `CONTRIBUTING.md`：为什么它是“贡献者工作流”的最短说明书

如果 README 更偏“用户视角”，那 `CONTRIBUTING.md` 就更偏“贡献者视角”。

### 它明确了什么

- 开发环境怎么装：
  - `uv sync --extra dev`
- React TUI 开发额外要做什么：
  - `cd frontend/terminal && npm ci`
- 本地 checks 是什么：
  - `uv run ruff check src tests scripts`
  - `uv run pytest -q`
  - `cd frontend/terminal && npx tsc --noEmit`
- PR 应该包含什么：
  - 问题
  - 改动
  - 验证方法
- 用户可见改动还要更新：
  - `CHANGELOG.md`

### 为什么这对学习仓库也有帮助

因为 contributor 文档在告诉你：

```text
维护者认为“什么才算完成一次改动”
```

这比单纯理解代码更进一步。  
它帮你建立的是工程节奏感：

- 改代码之后跑哪些检查；
- 哪些目录被视为 CI gate；
- 什么改动需要同步文档；
- 怎样的验证才算完整。

---

## `docs/SHOWCASE.md`：为什么它是“这个仓库值得怎样被用”的简明答案

`docs/SHOWCASE.md` 在教学上经常被低估。  
它不是架构文档，也不是测试，但它非常适合回答：

```text
OpenHarness 在真实使用上最值得展示的 workflow 到底有哪些？
```

### 它列出的典型场景

- repository-aware coding assistant
- headless automation for scripts and CI
- skill and plugin playground
- multi-agent and background task experiments
- provider compatibility testbed
- documentation-first onboarding

### 这对学习的意义

它能帮你把前面几章抽象的子系统，重新映射回更实际的使用方式：

| 场景 | 你应该联想到的子系统 |
| --- | --- |
| coding assistant | runtime + tools + permissions |
| headless automation | print mode + output format |
| skill/plugin playground | skill loader + plugin loader + MCP |
| multi-agent experiments | tasks + swarm |
| provider testbed | config + auth + API client |
| docs onboarding | README + CONTRIBUTING + docs/zh |

这使得 SHOWCASE 成为了一个很好的“从系统结构回到用户 workflow”的桥。

---

## `pyproject.toml`：为什么它也是学习仓库的重要入口

很多人不会把 `pyproject.toml` 当成学习文档的一部分。  
但对 OpenHarness 这种 CLI + app + frontend 混合仓库来说，它其实非常关键。

### 它明确了哪些基础事实

#### 1. 对外暴露的脚本入口

```toml
[project.scripts]
openharness = "openharness.cli:app"
oh = "openharness.cli:app"
openh = "openharness.cli:app"
ohmo = "ohmo.cli:app"
```

这一下就能帮你确认：

- `oh`、`openharness`、`openh` 指向的是同一条主 CLI；
- `ohmo` 是并列打包的 app 入口，不是隐藏脚本。

#### 2. runtime 依赖面

依赖里能直接看到：

- `anthropic`
- `openai`
- `mcp`
- `croniter`
- `slack-sdk`
- `python-telegram-bot`
- `discord.py`
- `lark-oapi`

这实际上从打包层面说明了：

```text
provider / MCP / cron / 多 channel gateway 都是正式产品面
```

#### 3. wheel 强制包含 frontend 源码

```toml
[tool.hatch.build.targets.wheel.force-include]
"frontend/terminal/package.json" = "openharness/_frontend/package.json"
"frontend/terminal/tsconfig.json" = "openharness/_frontend/tsconfig.json"
"frontend/terminal/src" = "openharness/_frontend/src"
```

这说明 React TUI 不是“仓库里顺手带着的 demo”，而是打包工件的一部分。

所以 `pyproject.toml` 对学习的价值在于，它能帮你区分：

- 哪些是正式入口；
- 哪些依赖面是项目公开承诺的一部分；
- 哪些子系统参与了打包分发。

---

## 如果你要继续学仓库，最实用的阅读路径是什么

到这里，可以把“继续深入”压缩成一个非常实用的路径表。

### 路径 1：我想学某个子系统的真实边界

请用下面这个套路：

```text
先读对应章节
  ↓
再读 src/ 对应实现
  ↓
再读 tests/ 对应目录
  ↓
最后找 scripts/ 里的相关 E2E 或冒烟脚本
```

例如：

- 想学 UI：`s08` → `src/openharness/ui/*` → `tests/test_ui/*` → `scripts/react_tui_e2e.py`
- 想学 tasks：`s09` → `src/openharness/tasks/*` → `tests/test_tasks/*` / `tests/test_tools/test_task_tools.py` → `scripts/e2e_smoke.py`
- 想学 ohmo：`s12` → `ohmo/*` → `tests/test_ohmo/*` → README / SHOWCASE 中的 ohmo 段落

### 路径 2：我想从“能跑起来”角度理解仓库

建议顺序：

1. `README.md`
2. `CONTRIBUTING.md`
3. `pyproject.toml`
4. `scripts/test_cli_flags.py`
5. `scripts/local_system_scenarios.py`
6. `scripts/e2e_smoke.py`

这样你会更快理解：

- 有哪些入口；
- 有哪些真实运行方式；
- repo 对自身行为表面的验证重点是什么。

### 路径 3：我想准备开始提 PR

建议顺序：

1. 先复习你要改的子系统章节
2. 读对应 tests
3. 跑最小相关测试
4. 必要时跑相关脚本
5. 对照 `CONTRIBUTING.md` 和 `CLAUDE.md` 检查是否需要更新 README / CHANGELOG / frontend checks

---

## 为什么说“tests + scripts + docs”合起来，才是 OpenHarness 的第二层源码

这章最后给出一个很重要的判断：

很多仓库里，测试、脚本和文档只是附属品。  
但 OpenHarness 这种平台型仓库更接近下面这个结构：

```text
第一层源码：src/ + ohmo/ + frontend/
第二层源码：tests/ + scripts/ + README/CONTRIBUTING/SHOWCASE
```

### 为什么可以这样说

因为第二层实际上在描述：

- 行为应该是什么；
- 真实运行场景是什么；
- 项目怎样向外解释自己；
- 一次改动怎样才算被正确验证。

如果你不读这一层，你当然也能理解实现。  
但你会更难回答：

- 哪些边界是故意设计的；
- 哪些路径是正式支持的；
- 哪些回归最值得担心；
- 作者真正把什么看作“产品契约”。

而这些问题，恰恰决定了你能不能继续高质量地读、改、扩展这个仓库。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `tests/conftest.py` | 共享测试收尾 | 后台 task manager 为什么要在测试后显式关闭？ |
| `tests/test_tools/test_task_tools.py` | tool ↔ task 接缝测试 | `AgentTool` 和 task tools 如何共享后台任务基础设施？ |
| `tests/test_ui/test_react_backend.py` | backend host 协议测试 | 图片、permission response、interrupt 这些协议边界如何验证？ |
| `tests/test_services/test_cron.py` | cron registry 测试 | schedule / timezone / next_run / CRUD 契约是什么？ |
| `tests/test_swarm/test_registry.py` | swarm backend 选择测试 | teammate backend 如何自动探测和缓存？ |
| `tests/test_ohmo/test_cli.py` | ohmo CLI / gateway 测试 | workspace、config、deny-all remote access 这些产品边界如何保障？ |
| `scripts/e2e_smoke.py` | 真实场景 E2E 套件 | 多个 agent/runtime/tool 场景怎样被统一建模和验证？ |
| `scripts/local_system_scenarios.py` | 本地系统集成脚本 | 在不依赖真实模型时，MCP / plugin / command / bridge 如何被验证？ |
| `scripts/test_cli_flags.py` | CLI 产品面脚本 | `--help`、`-p`、`--output-format json`、子命令等外部表面如何冒烟？ |
| `scripts/test_harness_features.py` | 核心卖点验证脚本 | retry / skills / parallel tools / path permissions 如何被集中验证？ |
| `scripts/test_real_skills_plugins.py` | 兼容生态验证脚本 | 外部真实 skills/plugins 的兼容承诺是否真的可运行？ |
| `README.md` / `README.zh-CN.md` | 官方对外叙事 | 项目如何定义自己、承诺哪些功能面？ |
| `CONTRIBUTING.md` | 贡献者 workflow | 改动后跑什么检查、PR 需要哪些验证？ |
| `docs/SHOWCASE.md` | workflow 展示页 | OpenHarness 值得怎样被真实使用？ |
| `pyproject.toml` | 打包与入口清单 | CLI/app 入口、依赖面、frontend 打包边界是什么？ |

---

## 相对上一章新增了什么

上一章 `s12` 讲的是：

- `ohmo` 如何作为 app layer 复用 shared runtime；
- workspace / prompt / memory / session / gateway 如何组合成个人代理应用。

这一章补上的则是另一种“看仓库”的视角：

- 当你已经理解主链路后，怎样通过 tests 找到行为契约；
- 怎样通过 scripts 找到真实可运行场景；
- 怎样通过 repo docs 找到官方叙事与 contributor workflow；
- 怎样把这些层合并成更高效的学习路径。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
知道系统由哪些子系统组成
```

进一步推进到了：

```text
知道应该用哪些验证面和文档面，继续系统地学和改这个仓库
```

下一章就会正式转到贡献者视角：  
既然你已经能读主链路、读 tests、读 scripts，那如果现在要自己动手改功能、提 PR、选练习题，最实用的路线图应该是什么？

---

## 常见误解

### 误解 1：测试只是验证实现正确，与理解架构关系不大

不对。  
在 OpenHarness 这种多子系统仓库里，测试往往比实现更快暴露“作者真正把什么当成契约”。

### 误解 2：`scripts/` 只是开发者随手写的杂项脚本

不准确。  
这个仓库里的很多脚本其实是在承担 E2E、系统集成和产品表面冒烟的角色。

### 误解 3：README 看一遍就够了，后面学源码不需要再回头

不对。  
当你修改 CLI、workflow、provider、ohmo、安装方式时，README 仍然是判断“对外承诺是否变化”的重要参照。

### 误解 4：只要看 `src/` 就能掌握这个仓库

不够。  
你会知道实现怎么写，但不容易知道哪些边界被正式测试、哪些场景被正式支持。

### 误解 5：tests、scripts、docs 是三块互相独立的信息

不对。  
它们合起来构成了 OpenHarness 的第二层源码：行为规格、运行案例和官方叙事。

---

## 试一试

### 练习 1：挑一个子系统，画出“实现 + 测试 + 脚本”三层地图

任选下面一个主题：

- UI
- tasks
- cron
- swarm
- ohmo

请分别回答：

- 实现主要在哪些目录；
- 最关键的测试文件是哪几个；
- 最相关的脚本或文档入口是什么。

### 练习 2：解释为什么 `tests/test_tools/test_task_tools.py` 对理解 `AgentTool` 特别重要

请至少覆盖：

- subprocess backend
- task_id pollable
- task tools 与 spawned agent 的接缝

### 练习 3：解释 `scripts/e2e_smoke.py` 为什么不像普通 CLI smoke test

请至少从下面三个角度回答：

- `Scenario` 数据模型
- required tools
- validate 函数

### 练习 4：思考一个继续学习仓库的方法题

如果你接下来想修改 React TUI 的一个行为，比如 permission modal 的交互，你会优先按什么顺序阅读？

提示：可以从这些词开始：

- `s08`
- `src/openharness/ui/backend_host.py`
- `tests/test_ui/test_react_backend.py`
- `frontend/terminal/src/index.tsx`
- `scripts/react_tui_e2e.py`

---

[目录](./README.md) | [上一章](./s12-ohmo-as-an-app-on-top.md) | [下一章](./s14-contributor-roadmap-and-practical-exercises.md)
