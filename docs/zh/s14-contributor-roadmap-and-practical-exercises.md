# s14 · Contributor Roadmap and Practical Exercises / Contributor 路线图与实战练习

[目录](./README.md) | [上一章](./s13-tests-scripts-and-how-to-learn-the-repo.md) | [回到目录](./README.md)

> 到这一章，你的目标已经不再只是“看懂仓库”。  
> 你应该开始建立一种更接近维护者的工作方式：先定位改动属于哪一层，再找到最小验证路径，最后用 tests、scripts、docs 和 changelog 把一次改动完整收口。

<p align="center">
  <img src="../../assets/architecture-comic.png" alt="OpenHarness architecture comic" width="760">
</p>

---

## 本章要回答的问题

- 当我准备改 OpenHarness 时，第一步应该先判断什么？
- 修改 CLI、runtime、tools、UI、tasks、swarm、ohmo 时，分别应该先看哪些文件？
- `CONTRIBUTING.md`、`CLAUDE.md`、`CHANGELOG.md` 在 contributor workflow 里各自扮演什么角色？
- 怎样为一次改动选择“最小但足够”的验证路径？
- 如果我想练习这个仓库，哪些题目最适合从读代码过渡到真的动手修改？
- 怎样避免一上来就在错误的层上改代码，导致改动范围失控？

---

## 问题：为什么“已经会读源码”还不等于“已经会改这个仓库”

前面 14 章里，你已经建立了很多关键认知：

- 知道 `oh` 从哪里启动；
- 知道 runtime 在哪里组装；
- 知道 QueryEngine、tool loop、permissions、tasks、swarm、ohmo 各自负责什么；
- 知道 tests 和 scripts 是怎样作为行为地图工作的。

但真正开始提 PR 时，会出现另一个层面的难题：

```text
不是“这个系统怎么运行”
而是“这次改动应该落在哪一层，并且要如何验证”
```

这两件事看起来接近，其实差很多。

### 一个很典型的 contributor 新手问题

比如你想改一个看起来很小的行为：

- `--help` 输出里要多一段说明；
- print mode 要多传一个参数；
- 某个 tool 在 UI 里显示方式不对；
- swarm teammate 默认 backend 选择需要调整；
- ohmo 初始化后应该多创建一个 workspace 文件。

如果没有 contributor 视角，你很容易：

- 直接从最显眼的文件开始改；
- 但没先判断这属于 CLI、shared runtime、UI protocol 还是 app-layer 语义；
- 最后改动范围越滚越大；
- 测试也不知道该跑哪一层。

所以这一章的目标是把前面的“理解系统”推进到：

```text
理解如何安全、准确地改这个系统
```

---

## 先建立直觉：一次高质量改动，通常都要先回答这三个问题

先给出一个非常实用的 contributor 心智模型：

```text
第一问：这次改动属于哪一层？
第二问：这一层的正式契约写在哪里？
第三问：最小但足够的验证路径是什么？
```

把它展开就是：

| 问题 | 你在找什么 | 常见落点 |
| --- | --- | --- |
| 属于哪一层 | 改动应放 shared runtime、frontend、ohmo 还是 docs/tests | `src/openharness/*` / `frontend/terminal/*` / `ohmo/*` |
| 契约写在哪里 | 作者真正保证什么行为 | `tests/*`、`README*`、`CONTRIBUTING.md`、`CLAUDE.md` |
| 怎么验证 | 最小相关测试、脚本、手动 run path | `pytest` 子集、`scripts/*`、frontend typecheck |

### 为什么一定要先做这三步

因为 OpenHarness 是平台型仓库。  
平台型仓库最容易出现的一种问题是：

```text
问题发生在 A 层
修复却写在 B 层
短期看起来能 work
长期会让系统边界越来越糊
```

比如：

- 本应改 shared runtime，却在 `ohmo/*` 里打补丁；
- 本应改 backend host，却在 frontend 上加额外状态绕过去；
- 本应改 tool/runtime 接缝，却只改某个测试的期望值；
- 本应更新 README/CHANGELOG，却只改了实现。

Contributor 路线图的核心，就是帮你尽量避免这种“层级错位”的改动。

---

## 解决方案：先用“改动类型 → 入口文件 → 契约测试 → 验证命令”四联表定位工作

下面这张表可以把前面 14 章的内容，压缩成一个非常好用的 contributor 工具。

| 改动类型 | 第一入口 | 第二入口 | 优先看的测试 | 最小验证 |
| --- | --- | --- | --- | --- |
| CLI flag / 子命令 / setup flow | `src/openharness/cli.py` | `src/openharness/ui/app.py` | `tests/test_commands/test_cli.py` | `uv run pytest tests/test_commands/test_cli.py -q` |
| runtime 装配 / profile / prompt 注入 | `src/openharness/ui/runtime.py` | `src/openharness/prompts/context.py` | `tests/test_ui/*` / `tests/test_prompts/*` | 相关 pytest 子集 |
| query loop / tool continuation | `src/openharness/engine/query_engine.py` | `src/openharness/engine/query.py` | `tests/test_engine/*` | 相关 pytest 子集 |
| built-in tools / tool registry | `src/openharness/tools/__init__.py` | `src/openharness/tools/*` | `tests/test_tools/*` | 相关 pytest 子集 |
| slash commands / commands registry | `src/openharness/commands/registry.py` | `src/openharness/commands/*` | `tests/test_commands/*` | 相关 pytest 子集 |
| permissions / sandbox | `src/openharness/permissions/*` | `src/openharness/sandbox/*` | `tests/test_permissions/*` / `tests/test_sandbox/*` | 相关 pytest 子集 |
| React TUI / backend host protocol | `src/openharness/ui/backend_host.py` | `frontend/terminal/src/index.tsx` | `tests/test_ui/test_react_backend.py` / `tests/test_ui/test_react_launcher.py` | pytest + `cd frontend/terminal && npx tsc --noEmit` |
| tasks / task worker | `src/openharness/tasks/manager.py` | `src/openharness/ui/app.py` | `tests/test_tasks/test_manager.py` / `tests/test_tools/test_task_tools.py` | 相关 pytest 子集 |
| cron / scheduler | `src/openharness/services/cron.py` | `src/openharness/services/cron_scheduler.py` | `tests/test_services/test_cron.py` / `tests/test_services/test_cron_scheduler.py` | 相关 pytest 子集 |
| swarm / teammates / worktree | `src/openharness/swarm/*` | `src/openharness/tools/agent_tool.py` | `tests/test_swarm/*` | 相关 pytest 子集 |
| ohmo app-layer 语义 | `ohmo/cli.py` / `ohmo/runtime.py` | `ohmo/prompts.py` / `ohmo/workspace.py` | `tests/test_ohmo/*` | 相关 pytest 子集 |
| 对外文档与承诺 | `README.md` / `README.zh-CN.md` / `CONTRIBUTING.md` | `CHANGELOG.md` / `docs/SHOWCASE.md` | 文档自检 | 文档同步检查 |

这张表的意义，不只是“给你几个文件名”，而是让你每次都按同一个框架思考：

```text
改哪里
→ 为什么是这里
→ 哪些测试最能代表这一层契约
→ 我至少要跑什么
```

---

## `CONTRIBUTING.md`：为什么它像“贡献者完成定义”

如果只用一句话概括 `CONTRIBUTING.md`，它更像：

```text
一次改动怎样才算完成
```

而不是“如何 clone 仓库”的普通说明。

### 它明确了哪些 contributor baseline

首先是开发环境：

```bash
uv sync --extra dev
```

如果涉及 React 终端前端，还要：

```bash
cd frontend/terminal
npm ci
cd ../..
```

然后是本地 checks：

```bash
uv run ruff check src tests scripts
uv run pytest -q
cd frontend/terminal && npx tsc --noEmit
```

### 这些命令为什么比看上去更重要

它们不是单纯的“跑一下 CI 同款命令”，而是在告诉你：

- `src`、`tests`、`scripts` 都属于正式代码面；
- React TUI 虽然在单独目录里，但也是正式 CI gate；
- contributor 不只是改功能，还要能证明改动没有破坏主要表面。

### PR expectation 真正强调的是什么

`CONTRIBUTING.md` 还明确要求：

- PR 要说明问题、改动和验证方式；
- 行为变化要补 tests；
- 改了 CLI/workflow/compatibility claim，要改 docs；
- user-visible change 要在 `CHANGELOG.md` 的 `Unreleased` 下补一条。

这其实就是维护者视角的“完成定义”：

```text
代码改了
+ 验证过了
+ 文档同步了
+ 变更对外可解释
= 一次完整改动
```

---

## `CLAUDE.md`：为什么它像 contributor 的仓库导航面板

如果 `CONTRIBUTING.md` 更偏“完成定义”，那 `CLAUDE.md` 更偏：

```text
遇到某类问题时，先去哪里看
```

### 它最有价值的地方

它不是把所有细节展开讲，而是给你非常高价值的入口判断：

- 主 CLI 在 `src/openharness/cli.py`
- runtime 组装中心在 `src/openharness/ui/runtime.py`
- 主循环分成 `query_engine.py` 和 `query.py`
- commands、tools、prompt assembly 是三套系统
- UI 是 Python backend + React/Ink frontend 分层
- `ohmo/` 是 built on shared runtime 的上层 app

### 为什么 contributor 特别需要这类导航

因为当你接到一个问题时，第一反应常常不是“怎么修”，而是：

```text
这个问题应该先在哪个系统里定位？
```

`CLAUDE.md` 恰好在回答这个问题。

例如它明确说：

- 如果改动影响 model turns / tool execution / permission checks / continuation behavior，先看 `query_engine.py`、`query.py`、`ui/runtime.py`
- 如果行为是 `/command` 触发的，先去 command registry
- 如果行为是 tool call 暴露的，先看 `src/openharness/tools`
- 如果是“模型为什么知道这些规则”，先看 `prompts/context.py`

这会直接减少很多 contributor 常见误判。

---

## `CHANGELOG.md`：为什么它不是发布后才补写的流水账

很多仓库里，changelog 很容易变成最后想起来才去补的文件。  
但在 OpenHarness 这种不断扩展 CLI、runtime surface 和 ohmo app 的仓库里，`CHANGELOG.md` 的价值更大。

### 它在 contributor workflow 里的作用

它迫使你回答一个问题：

```text
这次改动，对用户来说到底发生了什么变化？
```

这和代码层面的“我改了哪些文件”不是同一个问题。

### 从当前 `Unreleased` 就能看出它的写法偏好

现在的条目写法非常偏“用户影响 + 关键技术点”，例如：

- React TUI diff preview 的新增能力；
- `gpt-5.5 xhigh` 这类 provider / effort 修复；
- Telegram `reply_to_message` 缺省值修复；
- ohmo personal memory 与 project memory 的隔离；
- Windows subprocess spawn 的 shell-bypass 修复；
- TUI spinner / permission modal / markdown table 等交互修复。

### 这说明什么

说明 changelog 在这个仓库里更像：

```text
面向用户的变更解释层
```

所以 contributor 写 changelog 时，不应该只是写：

- “改了 A 文件”
- “重构了 B 函数”

而应该写：

- 用户现在能做什么；
- 之前哪里坏了，现在如何恢复；
- 哪个产品面受到影响。

---

## 从几个代表性测试里看 contributor 应该怎么“顺着契约改”

这一节不再只是讲测试本身，而是讲：

```text
当你准备真的改代码时
这些测试分别怎样帮助你决定改动入口和验证路径
```

---

## `tests/test_commands/test_cli.py`：CLI 改动为什么几乎都应该先看这里

这组测试非常适合当作 CLI contributor 的第一站。

### 它覆盖了哪些 contributor 常见场景

- `test_cli_help()`：帮助你判断对外帮助文案和 flag surface 是否变化
- `test_setup_flow_selects_profile_and_model(...)`：帮助你理解 `setup` 真正保证的交互结果
- `test_dangerously_skip_permissions_passes_full_auto_to_run_repl(...)`：帮助你判断某个 CLI flag 是否只是在解析层，还是影响 runtime 行为
- `test_task_worker_flag_routes_to_run_task_worker(...)`：帮助你看清不同运行模式的分流
- `test_dry_run_uses_preview_builder_and_skips_repl(...)`：帮助你理解 dry-run 是独立产品面，而不只是普通 run 的一个小分支
- autopilot 相关测试：帮助你看到 CLI 不只是 `oh` 聊天入口，还承担 automation control plane

### 一个很适合 contributor 的读法

比如最基础的帮助页测试：

```python
result = runner.invoke(
    app,
    ["--help"],
    env={"NO_COLOR": "1", "COLUMNS": "160"},
)
plain_output = re.sub(r"\x1b\[[0-9;]*m", "", result.output)
assert result.exit_code == 0
assert "Oh my Harness!" in plain_output
assert "setup" in plain_output
assert "--dry-run" in plain_output
```

这段测试在 contributor 视角里意味着：

- `--help` 不是随便输出点信息；
- 项目品牌文案、核心命令和关键 flag 都属于稳定表面；
- 如果你要新增/删除/重命名 flag，应该先想清楚 help surface 是否也要同步改。

### 对 CLI 改动最重要的 contributor 提醒

如果一个改动最后会影响：

- `oh --help`
- `setup` / `provider` / `autopilot` 等子命令
- `--dry-run` / `--print` / `--task-worker` 等模式选择

那你几乎都应该先从这组测试反推契约，再决定改 `cli.py` 的哪一层。

---

## `tests/test_ui/test_react_launcher.py`：为什么它是 UI 改动里最容易被低估的一组测试

很多人一提到 UI，就会先去看 React 组件。  
但这组测试提醒你：OpenHarness 的终端 UI 很多关键行为，其实在 launcher / backend command / worker path 这一侧。

### 它在 contributor 视角里特别重要的几个点

#### 1. `build_backend_command(...)` 是 UI 启动契约的一部分

测试直接写出了期望：

```python
command = build_backend_command(
    cwd="/tmp/demo",
    model="kimi-k2.5",
    base_url="https://api.moonshot.cn/anthropic",
    system_prompt="system",
    api_key="secret",
)
assert command[:3] == [command[0], "-m", "openharness"]
assert "--backend-only" in command
assert "--cwd" in command
assert "--model" in command
assert "--base-url" in command
assert "--system-prompt" in command
assert "--api-key" in command
```

这说明 UI launcher 改动并不只是“能不能启动前端”，而是：

- backend command 是否包含正确的 runtime 语义；
- 哪些 CLI 参数会被桥接到 frontend/backend 边界。

#### 2. `run_repl(...)`、`run_print_mode(...)`、`run_task_worker(...)` 是三条不同运行路径

测试里分别验证了：

- 默认 `run_repl(...)` 走 React launcher；
- `run_print_mode(...)` 会把 `cwd` 等 runtime 参数传下去；
- `run_task_worker(...)` 会读取 stdin 中的一次性 JSON line payload。

这对 contributor 非常关键，因为它能帮你避免把三条运行路径误当成同一种模式。

#### 3. coordinator / async agent drain 也是 print mode 合同的一部分

后半段测试还验证了 print mode 在 coordinator mode 下会等待 async agent completion，并把输出格式化成 `<task-notification>` user message。

这说明 UI / runtime 边界并不只是视觉呈现，还包括：

- 子任务完成通知；
- snapshot 保存；
- escaped output 注入。

所以当你改 print mode 或 coordinator 时，别只盯着“最终打印了什么”，还要看这些后台约束有没有保持。

---

## `tests/test_tasks/test_manager.py`：为什么它是最适合做 contributor 实战练习的文件之一

这组测试非常适合拿来练 contributor 基本功，因为它覆盖了很多“改一点点就可能破坏大行为”的地方。

### 它覆盖的 contributor 关键主题

- shell task 能否创建并收集输出
- agent task 能否接收 prompt
- multiline prompt 是否被正确 framing
- 已停止的 agent task 是否会自动 restart
- `env` 是否正确传给 subprocess
- `argv` 路径是否真的 bypass shell
- completion listener 是否在 terminal state 触发

### 两段特别适合做练习的代码

#### 练习点 1：理解 `argv` direct exec 为什么重要

```python
task = await manager.create_shell_task(
    argv=[sys.executable, "-c", "print('argv-route-ok')"],
    description="argv direct exec",
    cwd=tmp_path,
)
```

这个测试背后的真实工程背景是：

- shell path 在某些平台上会有 quoting / path translation 问题；
- `argv` 直启是明确的跨平台修复点；
- 所以 contributor 如果改动 spawn 行为，必须小心不要把它重新退化回 shell-evaluated path。

#### 练习点 2：理解 worker payload framing 为什么不能随便改

```python
payload = _encode_task_worker_payload("alpha\nbeta\n")
assert json.loads(payload.decode("utf-8")) == {"text": "alpha\nbeta"}
```

这段测试告诉你：

- worker stdin 不是任意文本流；
- multiline 文本必须 framing 成 JSON line；
- 如果你改 framing 规则，`run_task_worker(...)`、coordinator follow-up、swarm teammate message path 都可能一起受影响。

### contributor 应该从这组测试学到什么

```text
task manager 的很多看似“内部小实现”
其实都连着更大范围的 runtime 行为
```

---

## `tests/test_swarm/test_team_lifecycle.py`：为什么它适合练“持久化协作对象”的修改

这组测试的好处是：

- 它不需要你先完全理解所有 swarm backend 细节；
- 它先把 team 作为一个持久化 CRUD 对象讲清楚。

### 它在验证什么

- `TeamMember` round-trip 序列化
- `TeamFile` save/load
- `create_team(...)`
- `get_team(...)`
- `delete_team(...)`
- `list_teams()` 稳定排序
- `add_member(...)` / `remove_member(...)`

### 为什么适合 contributor 练习

因为很多平台型系统都有这种层：

```text
看起来是业务对象
实质上是 runtime coordination 的持久化控制面
```

Team 在 OpenHarness 里就是这种对象。

你可以从这组测试里训练几件很重要的 contributor 能力：

- 看懂 dataclass / file persistence 的契约边界；
- 分辨“序列化 schema 变化”是不是 user-visible change；
- 练习写 CRUD 级别的回归测试，而不是一上来碰复杂的多 agent runtime。

---

## `tests/test_ohmo/test_loading.py`：为什么它特别适合练“shared runtime vs app layer”的判断题

如果你想练习一个非常 OpenHarness 风格的 contributor 判断题，这组测试很合适。

### 它在验证什么

- shared config skills 与 ohmo private skills 会合并加载
- shared plugins 与 ohmo private plugins 会合并加载
- `run_ohmo_backend(...)` 会把 ohmo workspace 的 private skill/plugin roots 传给 shared backend host
- plugin loader 支持 directory-based skill layout

### 最值得 contributor 反复看的断言

```python
result = asyncio.run(
    run_ohmo_backend(cwd=tmp_path, workspace=workspace, provider_profile="codex")
)
assert captured["extra_skill_dirs"] == (str(get_skills_dir(workspace)),)
assert captured["extra_plugin_roots"] == (str(get_plugins_dir(workspace)),)
```

这段测试在 contributor 视角里的意义是：

- `ohmo` 的差异不是通过 fork shared runtime 达成的；
- 它是通过 composition inputs 注入私有 roots；
- 如果一个改动本应同时影响 `oh` 和 `ohmo`，就应该优先怀疑 shared runtime 是否才是正确位置。

这也是前面所有章节里最值得反复练习的一类判断。

---

## 如何选择“最小但足够”的验证路径

Contributor 最常见的一个实际问题是：

```text
我不可能每次都把全仓所有测试和脚本全跑一遍
那到底该跑哪些？
```

一个很实用的答案是：

### 第 1 层：先跑最相关的单文件或子目录测试

例如：

```bash
uv run pytest tests/test_commands/test_cli.py -q
uv run pytest tests/test_ui/test_react_launcher.py -q
uv run pytest tests/test_tasks/test_manager.py -q
uv run pytest tests/test_swarm/test_team_lifecycle.py -q
uv run pytest tests/test_ohmo/test_loading.py -q
```

这层的目的不是“证明整个仓库没问题”，而是先证明你没把最近的契约打坏。

### 第 2 层：如果影响共享运行路径，再跑更宽一层

例如：

```bash
uv run pytest -k "cli or runtime or react_launcher" -q
uv run pytest -k "task or swarm" -q
```

如果你改的是 shared runtime、tool execution、permission handling、backend host 这种横切层，只跑一个文件往往不够。

### 第 3 层：如果影响 frontend surface，再补 frontend check

```bash
cd frontend/terminal && npx tsc --noEmit
```

尤其是当你：

- 改了 backend host event shape；
- 改了 React TUI 组件 props；
- 改了 launcher / frontend config 注入；

那这个 typecheck 很有必要。

### 第 4 层：最后再看是否需要 repo-level baseline

```bash
uv run ruff check src tests scripts
uv run pytest -q
```

这通常适合：

- 改动范围已经跨多个子系统；
- 你准备收口提交；
- 或者你不完全确定影响边界时。

### 一个简单但很有效的验证原则

```text
先局部证明你修对了
再按风险扩大验证范围
```

而不是一上来就：

- 什么都不跑；
- 或者每次都全仓扫一遍，最后自己也不知道哪一层真正相关。

---

## contributor 常见改动，应该优先怎么想

这一节给你一个更偏“上手时的判断模板”。

### 情况 1：我想改帮助页、flag 或 setup 交互

优先想：

- 这是 CLI surface 变化，还是 runtime 语义变化？
- `tests/test_commands/test_cli.py` 是否已经锁了期望输出？
- README / CONTRIBUTING 里是否也提到了这个入口？

### 情况 2：我想改模型回合、工具执行、continue 行为

优先想：

- 这是 `QueryEngine` 层，还是 `run_query(...)` / `_execute_tool_call(...)` 层？
- 是否会影响 permission、hooks、tool metadata、continuation？
- 是否需要同时看 `ui/runtime.py` 对 engine 的组装？

### 情况 3：我想改 React TUI 的某个交互

优先想：

- 这是真前端渲染问题，还是 backend host protocol 问题？
- `tests/test_ui/test_react_backend.py` / `tests/test_ui/test_react_launcher.py` 哪组更相关？
- 除 pytest 外，是否需要补 `frontend/terminal` 的 typecheck？

### 情况 4：我想改 task / subagent / swarm

优先想：

- 这是 background task runtime，还是 higher-level team/backends 语义？
- 如果改 spawn / restart / payload framing，会不会影响 coordinator、task tools、subprocess backend？
- 相关契约是否在 `tests/test_tasks/*` 和 `tests/test_swarm/*` 里已经锁死？

### 情况 5：我想改 ohmo

优先想：

- 这是 personal-agent app 的特有语义，还是 shared runtime 其实也该改？
- 如果 `oh` 和 `ohmo` 都应该受影响，那改到 `ohmo/*` 里很可能是错层。
- `tests/test_ohmo/*` 是在测 app-layer contract，还是 shared behavior 被重新组合后的表现？

---

## 给新 contributor 的一条实用路线图

如果你现在已经想从“会看”变成“会改”，下面是一条很实用的路线。

### 第一步：从最小只读练习开始

先做这种不改代码的练习：

1. 选一个功能面
2. 画出“入口文件 → 关键实现 → 关键测试 → 最小验证命令”
3. 用一句话解释为什么改动应该落在这一层

这一步会强迫你练层次判断，而不是盲改。

### 第二步：做小而封闭的改动

优先选这些练习类型：

- help / docs / changelog 同步
- CLI small flag behavior
- team lifecycle CRUD 小扩展
- task manager metadata 小修复
- ohmo workspace/template 文案级改动

这些题目的好处是：

- 边界相对清楚；
- 验证路径相对明确；
- 不太容易误伤整条 agent loop。

### 第三步：再进入跨层改动

等你对仓库更熟后，再做下面这类题：

- prompt/context/runtime assembly 调整
- tool registry / permission 边界变化
- backend host / React TUI 协议变化
- task + swarm + coordinator 接缝改动
- shared runtime 与 ohmo app-layer 的同步演进

这类改动对 contributor 的要求更高，因为你需要同时看懂多层契约。

---

## 实战练习：从读到改的 6 个推荐题目

下面这 6 个练习，刻意按“由浅入深”的顺序组织。

---

## 练习 1：给 CLI 帮助页做一次 contributor 级阅读

### 目标

请不要改代码，只做阅读与定位。

### 你要完成什么

回答下面三个问题：

1. `oh --help` 的核心内容由哪些地方共同决定？
2. `tests/test_commands/test_cli.py` 锁住了哪些 help surface？
3. 如果你要新增一个用户可见 flag，除了 `cli.py` 还应考虑更新哪些文档？

### 推荐阅读顺序

1. `src/openharness/cli.py`
2. `tests/test_commands/test_cli.py`
3. `README.md`
4. `CONTRIBUTING.md`

### 这个练习在训练什么

训练你把“帮助页”看成产品契约，而不是 Typer 自动生成的附属文本。

---

## 练习 2：解释为什么 task worker payload 不能随便改

### 目标

从测试和实现出发，解释 worker framing 设计。

### 你要至少覆盖

- `_encode_task_worker_payload(...)`
- `run_task_worker(...)`
- multiline text 为什么必须走 JSON line
- 这会影响哪些上层路径

### 推荐阅读顺序

1. `src/openharness/tasks/manager.py`
2. `src/openharness/ui/app.py`
3. `tests/test_tasks/test_manager.py`
4. `tests/test_ui/test_react_launcher.py`

### 这个练习在训练什么

训练你发现“底层协议细节”背后连着多条运行链，而不是只盯着一个函数。

---

## 练习 3：画出 shared runtime 与 ohmo app-layer 的边界图

### 目标

解释一个问题：为什么某些改动应该放 shared runtime，而不是只改 `ohmo/*`？

### 你要至少包含

- `run_ohmo_backend(...)`
- `build_ohmo_system_prompt(...)`
- `extra_skill_dirs`
- `extra_plugin_roots`
- `tests/test_ohmo/test_loading.py` 里的关键断言

### 推荐阅读顺序

1. `ohmo/runtime.py`
2. `ohmo/prompts.py`
3. `tests/test_ohmo/test_loading.py`
4. `src/openharness/ui/runtime.py`

### 这个练习在训练什么

训练你做最重要的一类 contributor 判断：

```text
这是共享平台问题，还是上层应用组合问题？
```

---

## 练习 4：为 team lifecycle 设计一个小改动方案

### 目标

假设你要给 `TeamMember` 或 `TeamFile` 增加一个小字段，请先不要写实现，只写方案。

### 你要说明

- 字段应该定义在哪个 dataclass 上
- 序列化/反序列化哪里需要同步
- 哪些 CRUD 测试要更新
- 这个变化是否可能是 user-visible change

### 推荐阅读顺序

1. `src/openharness/swarm/team_lifecycle.py`
2. `tests/test_swarm/test_team_lifecycle.py`
3. `CHANGELOG.md`

### 这个练习在训练什么

训练你在“持久化 schema 变化”时，同时考虑实现、测试和对外影响。

---

## 练习 5：为一次 UI 改动设计验证矩阵

### 目标

假设你要改 permission modal 或 backend-host event 行为。

### 请列出

- 你首先会判断这是 frontend 还是 backend host 问题
- 你会优先读哪两个测试文件
- 你准备跑哪条 pytest 命令
- 为什么还要跑 `cd frontend/terminal && npx tsc --noEmit`

### 推荐阅读顺序

1. `src/openharness/ui/backend_host.py`
2. `src/openharness/ui/react_launcher.py`
3. `frontend/terminal/src/index.tsx`
4. `tests/test_ui/test_react_backend.py`
5. `tests/test_ui/test_react_launcher.py`

### 这个练习在训练什么

训练你把 UI 改动分解成：

- protocol contract
- launcher path
- frontend rendering
- validation matrix

而不是把所有 UI 问题都塞给 React 层。

---

## 练习 6：为一个 user-visible 改动写 changelog 文案

### 目标

从实现视角切换到用户视角。

### 做法

任选下面一种假想改动：

- 新增一个 CLI flag
- 修复 print mode 的某个输出问题
- 修复 ohmo gateway 的一个默认行为
- 修复 task manager 的一个跨平台问题

然后写一条放进 `CHANGELOG.md` 的 `Unreleased` 文案，要求：

- 面向用户描述影响；
- 不是只写文件名或函数名；
- 能让不看 diff 的人也知道发生了什么。

### 这个练习在训练什么

训练你把“代码改动”翻译成“产品变化”。

这对高质量 PR 非常关键。

---

## 为什么说 contributor roadmap 的核心不是“更多命令”，而是“更好的定位与收口”

到这里，这一章最重要的结论应该已经很清楚：

很多人以为 contributor 能力主要是：

- 会跑命令；
- 会改代码；
- 会补测试。

这些当然重要。  
但在 OpenHarness 这种多层平台仓库里，更关键的是：

```text
能不能快速判断改动属于哪一层
能不能找到那一层真正的契约
能不能用最小但足够的验证路径收口
```

这三件事，决定了你是：

- 在系统边界上做精确修改；

还是：

- 在一个大仓库里到处试错。

---

## 关键文件速览

| 文件 | 角色 | contributor 最该关注什么 |
| --- | --- | --- |
| `CONTRIBUTING.md` | 贡献流程与检查 | 一次改动怎样才算完成，哪些验证是 baseline？ |
| `CLAUDE.md` | 维护者导航页 | 某类问题先看哪层、哪组核心文件？ |
| `CHANGELOG.md` | 面向用户的变更解释 | 哪些改动需要对外说明，应该怎么写影响？ |
| `src/openharness/cli.py` | CLI 控制面 | help、setup、mode routing、autopilot 命令如何组织？ |
| `tests/test_commands/test_cli.py` | CLI 契约测试 | 帮助页、setup、dry-run、task-worker、autopilot surface 锁了什么？ |
| `src/openharness/ui/react_launcher.py` | frontend/backend 启动桥 | backend command 如何组装，哪些 flag 被桥接？ |
| `tests/test_ui/test_react_launcher.py` | launcher / worker / print mode 测试 | 三种运行路径与 coordinator drain 如何验证？ |
| `src/openharness/tasks/manager.py` | 后台任务 runtime | spawn、restart、payload framing、listener 哪些边界最容易误伤？ |
| `tests/test_tasks/test_manager.py` | task manager 契约测试 | env、argv、restart、worker payload、completion listener 如何验证？ |
| `src/openharness/swarm/team_lifecycle.py` | team 持久化控制面 | CRUD、schema、member metadata 如何管理？ |
| `tests/test_swarm/test_team_lifecycle.py` | team lifecycle 测试 | team CRUD 的最小可靠回归面是什么？ |
| `tests/test_ohmo/test_loading.py` | ohmo loading / composition 测试 | shared runtime 与 ohmo private roots 的边界如何验证？ |

---

## 相对上一章新增了什么

上一章 `s13` 讲的是：

- 怎样把 `tests/`、`scripts/`、`README*`、`CONTRIBUTING.md`、`SHOWCASE.md` 当成继续学习仓库的入口；
- tests 是行为规格，scripts 是可运行场景，repo docs 是官方叙事。

这一章则把视角进一步推进到真正的 contributor workflow：

- 当你准备改代码时，应该先判断改动属于哪一层；
- 应该先去哪里读契约；
- 应该怎样选择最小但足够的验证；
- 应该怎样把一次改动在 docs 和 changelog 上一起收口。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
知道怎样系统地学习这个仓库
```

进一步推进到了：

```text
知道怎样以维护者的方式，开始安全地修改这个仓库
```

这也是整套文档的收束点：  
从“看懂系统”走到“准备真正参与系统演进”。

---

## 常见误解

### 误解 1：能找到实现文件，就说明已经找到了正确改动入口

不对。  
实现文件只是“代码在哪里”，不等于“正确层级在哪里”。Contributor 更重要的是先判断这是不是 shared runtime、UI protocol、app-layer 或 docs contract 的问题。

### 误解 2：测试只是最后验证一下，前面先改了再说

不对。  
测试在这个仓库里更像契约地图。很多时候你应该先看测试，再决定改动放哪儿。

### 误解 3：文档更新是可选的，先把代码改对就行

不完全对。  
`README*`、`CONTRIBUTING.md`、`CHANGELOG.md` 都是正式产品面的一部分。改了 CLI、workflow 或 user-visible behavior 时，文档同步是完整改动的一部分。

### 误解 4：只要跑 `pytest -q` 就够了，不需要想验证策略

不对。  
Contributor 更需要知道“为什么跑这些测试”，以及“哪一层风险需要扩大验证范围”。

### 误解 5：ohmo 问题就应该只在 `ohmo/*` 里修

不对。  
如果问题本质上在 shared runtime，单在 `ohmo/*` 打补丁通常会把边界越改越糊。

---

## 试一试

### 练习 1：为一次 CLI 改动画出 contributor 路线图

任选下面一种假想改动：

- `--help` 增加一个新 flag 的说明
- `setup` 增加一个新的 provider profile 选项
- `--dry-run` 多显示一项 readiness 信息

请至少回答：

- 第一入口文件是什么；
- 哪个测试文件最能代表契约；
- 哪些文档可能需要同步；
- 你准备先跑哪条最小验证命令。

### 练习 2：解释为什么 `tests/test_tasks/test_manager.py` 很适合做 contributor 训练

请至少覆盖：

- `argv` bypass shell
- worker payload framing
- restart notice
- completion listener

### 练习 3：为一个 UI 改动设计验证矩阵

假设你要修改 React TUI 中 permission response 的交互，请至少回答：

- 这是 frontend render 问题，还是 backend host protocol 问题？
- 你会先读哪两个测试文件？
- 除 pytest 之外，还要跑什么命令？为什么？

### 练习 4：做一道 shared runtime vs app-layer 判断题

假设你发现 ohmo 没有正确加载 workspace 私有 skill 目录，请至少回答：

- 你会先检查 `ohmo/runtime.py` 的哪个入口？
- `tests/test_ohmo/test_loading.py` 的哪类断言最关键？
- 在什么情况下你会把修复放到 shared runtime，而不是 `ohmo/*`？

---

[目录](./README.md) | [上一章](./s13-tests-scripts-and-how-to-learn-the-repo.md) | [回到目录](./README.md)
