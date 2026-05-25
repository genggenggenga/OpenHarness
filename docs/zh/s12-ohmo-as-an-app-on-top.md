# s12 · ohmo as an App on Top / ohmo：构建在 OpenHarness 之上的个人代理应用

[目录](./README.md) | [上一章](./s11-swarm-subagents-and-teamwork.md) | [下一章](./s13-tests-scripts-and-how-to-learn-the-repo.md)

> `ohmo/` 不是另一套分叉实现。  
> 它更像是在共享 OpenHarness runtime 之上，换了一套 persona、workspace、memory、session 和 gateway 语义，从而把通用 harness 变成了一个偏个人代理的完整应用。

<p align="center">
  <img src="../../assets/ohmo.png" alt="ohmo app built on OpenHarness" width="760">
</p>

---

## 本章要回答的问题

- `ohmo/` 到底是什么：fork、plugin，还是 app layer？
- 为什么说 ohmo 复用了 shared runtime，而不是重写了一遍 agent loop？
- `ohmo/cli.py`、`ohmo/runtime.py`、`ohmo/prompts.py` 分别负责什么？
- ohmo 的 workspace 为什么是 `~/.ohmo`，里面都放了什么？
- `soul.md`、`user.md`、`identity.md`、`BOOTSTRAP.md` 在 prompt 里分别扮演什么角色？
- ohmo 为什么还带了 gateway、memory、session storage 这些应用级能力？
- 它和主应用 `oh` 的关系应该怎么理解？

---

## 问题：为什么一个通用 harness 还要再长出一个“个人代理应用”

到前面几章为止，我们已经知道 OpenHarness 很像一个通用 runtime：

- 能跑 agent loop；
- 能调 tools；
- 能做权限与 sandbox；
- 能跑 React TUI；
- 能托管后台任务、定时任务、多 agent 协作。

如果只停在这里，它已经是一个很强的 agent 平台。  
但很多真实需求不是“我要一个通用 harness”，而是：

- 我想要一个长期服务于我自己的 personal agent；
- 它应该有自己的身份与性格；
- 它应该维护自己的私有 workspace；
- 它应该存 personal memory，而不是混到项目 memory 里；
- 它可能还要接 Telegram / Slack / Discord / Feishu 之类消息入口。

所以 OpenHarness 还需要一种更高层的交付方式：

```text
不是只提供 runtime
而是基于 runtime 组装一个面向具体场景的 app
```

`ohmo/` 就是这个方向的答案。

---

## 先建立直觉：OpenHarness 是引擎，ohmo 是基于引擎装出来的整车

最重要的心智模型先立住：

| 层 | 角色 | 解决的问题 |
| --- | --- | --- |
| `src/openharness/*` | 通用 agent runtime | 如何让 agent 跑起来 |
| `ohmo/*` | 面向 personal-agent 场景的应用层 | 如何把 runtime 变成“你的私人代理” |

换句话说：

```text
OpenHarness 像平台/引擎
ohmo 像基于这个平台做出的一个具体产品
```

### 为什么这点特别重要

因为你一旦把 ohmo 误解成“另一个独立仓库塞进来的实现”，后面就会在很多地方看错：

- 你会以为 ohmo 有自己的一套 UI runtime；
- 你会以为 ohmo 有自己的一套 query loop；
- 你会以为 ohmo 的 TUI / backend host / prompt assembly 是全重写的。

实际上更准确的是：

> ohmo 尽量复用 shared OpenHarness runtime，只在应用语义层替换必要部件。

---

## 解决方案：复用 shared runtime，但替换 persona、workspace、memory、session 和 gateway 语义

先把这层关系压缩成一张图：

```text
ohmo CLI / app
  ↓
ohmo/runtime.py
  ↓
复用 openharness.ui.backend_host / build_runtime / handle_line
  ↓
替换为 ohmo 自己的：
  - system prompt
  - workspace
  - memory backend
  - session backend
  - extra skills / plugins roots
  - gateway / personal app context
```

也就是说，ohmo 不是在重造：

- QueryEngine
- tool registry
- React frontend
- backend host
- runtime assembly

而是在已有 runtime 的装配入口上，传入另一套应用级配置。

这也是 `CLAUDE.md` 里那句架构说明的真实含义：

- `ohmo/` is a separate app built on top of the shared OpenHarness runtime, not a forked implementation.

---

## `ohmo/runtime.py`：为什么它是理解 ohmo 的第一站

如果你只看一个文件来判断 ohmo 是不是“重写了一套系统”，最应该看的是：

- `ohmo/runtime.py`

### 一眼看出的核心事实

这个文件顶部直接 import 了大量 shared runtime 能力：

- `run_backend_host`
- `build_runtime`
- `close_runtime`
- `handle_line`
- `start_runtime`
- `_resolve_npm`
- `_resolve_tsx`
- `get_frontend_dir`

这已经非常说明问题了：

```text
ohmo 没有重写 backend host / runtime / React launcher
而是在直接复用它们
```

### 关键入口有哪些

它主要提供三类运行入口：

- `run_ohmo_backend(...)`
- `launch_ohmo_react_tui(...)`
- `run_ohmo_print_mode(...)`
- 以及辅助的 `build_ohmo_backend_command(...)`

这组命名和 `src/openharness/ui/app.py` / `react_launcher.py` 非常相似，说明：

- 交互模式还是 backend host 模式；
- 还是 React TUI；
- 还是 print mode；
- 只是入口包装成了 ohmo 版。

---

## `run_ohmo_backend(...)`：ohmo 如何把 shared backend host 变成 personal-agent backend

`ohmo/runtime.py:28` 的 `run_ohmo_backend(...)` 很关键。  
它并没有重写一个新的 backend host，而是直接：

```python
return await run_backend_host(
    cwd=cwd_path,
    model=model,
    max_turns=max_turns,
    system_prompt=build_ohmo_system_prompt(...),
    ...
    session_backend=OhmoSessionBackend(workspace_root),
    extra_skill_dirs=extra_skill_dirs,
    extra_plugin_roots=extra_plugin_roots,
    memory_backend=create_memory_command_backend(workspace_root),
    include_project_memory=False,
    autodream_context={...},
)
```

### 这段代码传达了什么

它说明 ohmo 的做法不是“把 backend host 复制一份再改”，而是把差异集中到 runtime 参数里：

- `system_prompt` 换成 ohmo prompt
- `session_backend` 换成 ohmo session backend
- `memory_backend` 换成 ohmo memory backend
- `extra_skill_dirs` / `extra_plugin_roots` 指到 ohmo workspace
- `include_project_memory=False`
- `autodream_context` 也换成 ohmo 语境

所以 ohmo 真正的实现策略是：

```text
shared runtime
+ custom composition inputs
= personal-agent app
```

---

## `build_ohmo_system_prompt(...)`：为什么 ohmo 的差异首先体现在 prompt 组装上

`ohmo/prompts.py:27` 的 `build_ohmo_system_prompt(...)` 是 ohmo 最鲜明的“人格层”入口。

### 它如何组 prompt

它以 shared 的：

- `get_base_system_prompt()`

作为底座，然后按顺序拼：

- `extra_prompt`
- `soul.md`
- `identity.md`
- `user.md`
- `BOOTSTRAP.md`
- ohmo workspace 说明
- ohmo memory
- （可选）project memory

### 这说明什么

这说明 ohmo 不是只换一句 system prompt，而是在构造一种更“持续人格化”的上下文：

| 文件 | 作用 |
| --- | --- |
| `soul.md` | 代理的核心气质、边界与价值观 |
| `identity.md` | 代理是谁、叫什么、什么 vibe |
| `user.md` | 用户画像与偏好 |
| `BOOTSTRAP.md` | 初次建立关系时的引导说明 |
| `memory/` | 长期个人记忆 |

也就是说，ohmo 的 prompt assembly 更像：

```text
base harness prompt
+ personal persona
+ user relationship context
+ personal memory
```

### `include_project_memory=False` 为什么重要

默认情况下，ohmo 很刻意地不把当前项目 memory 自动混进来。  
测试 `tests/test_ohmo/test_prompts.py:40` 之后也明确验证了：

- ohmo 自己的 personal memory 应该进入 runtime prompt；
- 普通项目 memory 不应该泄漏进去。

这说明 ohmo 的记忆边界是有意设计过的：

```text
ohmo = 个人工作空间优先
而不是“当前仓库记忆自动混入”
```

---

## `ohmo/workspace.py`：为什么 personal-agent 需要自己的工作空间根目录

`ohmo/workspace.py` 是这一章另一个必须读的文件。  
它明确把 ohmo 的“长期自我”落在：

- `~/.ohmo`

### workspace 里有什么

它会统一管理这些路径：

- `soul.md`
- `user.md`
- `identity.md`
- `BOOTSTRAP.md`
- `memory/`
- `skills/`
- `plugins/`
- `groups/`
- `sessions/`
- `logs/`
- `attachments/`
- `state.json`
- `gateway.json`

这已经说明 ohmo 不是一个简单 CLI 别名，而是：

```text
一个带长期本地工作空间的数据化应用
```

### `initialize_workspace(...)` 在做什么

它会：

1. 创建 workspace 目录树
2. 在缺失时写入模板文件
3. 初始化 `state.json`
4. 首次写入 `BOOTSTRAP.md`
5. 生成默认 `gateway.json`

而且默认模板内容写得非常“产品化”：

- `SOUL.md` 强调 helpful / trust / privacy / boundaries
- `user.md` 强调 profile、defaults、ongoing context、relationship notes
- `IDENTITY.md` 强调 name / kind / vibe
- `BOOTSTRAP.md` 则引导 first conversation 该如何自然进行

测试 `tests/test_ohmo/test_workspace.py` 也明确验证了：

- workspace 初始化后，这些关键文件都存在；
- `workspace_health(...)` 应该全部为 true；
- 模板文案中带有关键设计语言，例如：
  - `Be genuinely helpful, not performatively helpful.`
  - `Remember that access is intimacy.`
  - `Relationship notes`
  - `Name: ohmo`
  - `first conversation`

这说明 workspace 不是“随便建几个目录”，而是 app identity 的一部分。

---

## `ohmo/cli.py`：为什么它已经明显不像一个“普通 CLI 入口”

`ohmo/cli.py` 是 ohmo 的控制面。  
如果只看开头你就会发现，它除了主入口还挂了很多子命令：

- `memory`
- `soul`
- `user`
- `gateway`
- 以及 `init` / `config` / `doctor`

这说明 ohmo 的 CLI 不只是“启动对话”，还承担：

- 初始化 personal workspace
- 配置 provider 和 channel
- 管理 personal memory
- 查看/编辑 `soul.md` 与 `user.md`
- 管理 gateway 生命周期

也就是说，它已经是个小应用的完整 control plane。

### 主入口的三种运行路径

`main(...)` 最终还是分成这三条：

- `--backend-only` → `run_ohmo_backend(...)`
- `--print/-p` → `run_ohmo_print_mode(...)`
- 默认 → `launch_ohmo_react_tui(...)`

这和主应用 `oh` 的模式分流非常像。  
再次说明：

- 运行时骨架是复用的；
- 应用语义才是变化点。

---

## `build_ohmo_backend_command(...)` 与 `launch_ohmo_react_tui(...)`：为什么 UI 也还是共享那一套

`ohmo/runtime.py:69` 的 `build_ohmo_backend_command(...)` 会组一条：

```python
command = [sys.executable, "-m", "ohmo", "--backend-only"]
```

然后再按需追加：

- `--cwd`
- `--workspace`
- `--model`
- `--max-turns`
- `--profile`

### 这说明什么

React frontend 并不需要一套专门的 ohmo 前端。  
它只需要知道：

- 这次后端命令不再是 `python -m openharness --backend-only`
- 而是 `python -m ohmo --backend-only`

而 `launch_ohmo_react_tui(...)` 也是沿用：

- shared frontend directory
- `OPENHARNESS_FRONTEND_CONFIG`
- `tsx src/index.tsx`

这说明 ohmo 对 UI 的策略是：

```text
复用 OpenHarness 的终端前端
仅替换 backend command 与配置
```

所以从 UI 分层角度看，ohmo 不是另一套 terminal app，而是共享前端上的不同 app backend。

---

## session backend：为什么 ohmo 要有自己的 session storage

`run_ohmo_backend(...)` 和 CLI resume 逻辑都依赖：

- `OhmoSessionBackend`

这说明 ohmo 不只是 prompt 不同，它还要有自己的 session persistence 语义。

### 为什么需要单独的 session backend

因为 ohmo 的 session 更偏 personal continuity：

- 历史会话应该落到 ohmo 自己的 workspace 下；
- `--resume` / `--continue` 应该只恢复 ohmo session；
- 不应该和普通 OpenHarness session 混用。

这也是 `build_ohmo_system_prompt(...)` 里那句 workspace 提示在强调的事情：

- Resume only within ohmo sessions; do not assume interoperability with plain OpenHarness sessions.

所以 ohmo 的 session backend 其实也是“应用边界”的一部分。

---

## memory backend：为什么 ohmo 的 memory 是“个人记忆”而不是项目记忆

在 `run_ohmo_backend(...)` 里，memory backend 被显式设成：

- `create_memory_command_backend(workspace_root)`

这和普通 OpenHarness 项目 memory 完全不是一回事。

### 这背后的设计选择

ohmo 的目标不是记住“这个仓库怎么写代码”，而更偏向：

- 用户是谁；
- 用户怎么说话；
- 用户有什么长期偏好；
- 有哪些 personal context 应该延续。

`tests/test_ohmo/test_prompts.py:20` 之后也明确验证了：

- ohmo prompt 会吸收 workspace memory；
- memory 文件与内容会显式进入 prompt。

另外 `tests/test_ohmo/test_prompts.py:60` 还验证了 ohmo memory 的 schema 与 soft delete：

- 新 memory 文件应包含 schema 元信息；
- 删除时不是物理消失，而是通过 `disabled: true` 方式软删除；
- 列表接口不会再把它当作 active memory。

这说明 ohmo 的 memory 更像个人知识与关系连续性的正式数据模型，而不是临时 notes。

---

## gateway：为什么一个 personal-agent app 还要带消息网关

这是 ohmo 和纯 CLI runtime 区别最大的一点之一。

`ohmo/cli.py` 里不仅有 main、init、config、doctor，还有：

- `ohmo gateway run`
- `ohmo gateway start`
- `ohmo gateway stop`
- `ohmo gateway restart`
- `ohmo gateway status`

### 这意味着什么

这意味着 ohmo 的定位不只是“本地命令行里的另一个入口”，而是：

```text
一个可能通过外部消息渠道长期接收请求的个人代理应用
```

### 支持哪些交互渠道

从 `_INTERACTIVE_CHANNELS` 可以直接看到：

- `telegram`
- `slack`
- `discord`
- `feishu`

### `init` / `config` 为什么这么长

因为它们不是单纯写一个配置文件，
而是在做“把 personal agent 接到外部世界”的配置向导：

- 选择 provider profile
- 配置 channel token / app_secret / allow_from
- 选择 group policy
- 决定是否发送 progress / tool hints
- 是否允许 remote admin commands

这说明 gateway 不只是“多一个服务端口”，而是 ohmo 产品化的重要组成部分。

### 安全边界也体现在这里

测试 `tests/test_ohmo/test_cli.py` 里有几条很能说明产品思路：

- `--no-interactive` 初始化后，默认 `channel_configs == {}`
- interactive 初始化允许 `allow_from` 为空，作为 deny-all 安全默认值
- 输出会明确提示：
  - `Remote access denied until allow_from is configured for: telegram`

这说明 ohmo gateway 的默认哲学是：

```text
先安全关闭
再由用户显式打开远程访问边界
```

---

## `doctor` / `init` / `config`：为什么 ohmo 很强调“把 workspace 做实”

ohmo 不是只想做一个能跑 prompt 的 app。  
它更想确保：

- workspace 真存在；
- persona 文件真存在；
- provider profile 真能用；
- gateway config 真可检查；
- 用户能一步步把 personal agent 配起来。

### `init`

- 初始化 workspace
- 必要时打开交互式 provider/channel setup wizard

### `config`

- 更新 provider profile 与 gateway channel 配置
- 在 gateway 正在运行时，还会询问是否重启应用配置

### `doctor`

- 检查 workspace 健康状态
- 列出 available profiles
- 输出 workspace、state、gateway config 等路径

这些子命令的存在说明：

```text
ohmo 是一个需要长期维护本地状态的应用
不是一次性脚本
```

---

## 与主应用 `oh` 的关系：哪些改动应该放 shared runtime，哪些应该只改 ohmo

到这里，最重要的架构判断题就出来了：

### 什么时候改 shared `src/openharness/*`

如果一个改动应该同时影响：

- `oh`
- `ohmo`
- 甚至其它基于 OpenHarness 的 app

那它大概率应该放在：

- `src/openharness/*`

典型例子：

- QueryEngine 行为
- tool registry 行为
- permission / sandbox
- backend host 协议
- React frontend
- task / cron / swarm 基础设施

### 什么时候只改 `ohmo/*`

如果一个改动只和 personal-agent 产品语义有关，例如：

- ohmo persona
- workspace 模板
- gateway 配置与渠道策略
- personal memory 语义
- ohmo CLI 子命令

那它更可能属于：

- `ohmo/*`

这也是为什么本章的关键不是“记住 ohmo 目录里每个文件”，而是理解：

```text
哪些是 shared runtime 能力
哪些是 app-layer composition
```

---

## tests 为什么是理解 ohmo 的捷径

因为 ohmo 这一层最容易让人误解成“只是一些包装代码”。  
而测试恰好把产品边界钉得很清楚。

### `tests/test_ohmo/test_prompts.py`

帮助你理解：

- ohmo prompt 应该包含 persona 和 workspace memory；
- project memory 可以被排除；
- ohmo memory 的 schema / soft delete 语义是什么。

### `tests/test_ohmo/test_workspace.py`

帮助你理解：

- workspace 初始化时到底要创建哪些文件；
- 模板文件里哪些文本其实是产品契约的一部分；
- `workspace_health(...)` 要覆盖哪些资产。

### `tests/test_ohmo/test_cli.py`

帮助你理解：

- `ohmo --help` 应该如何暴露 personal-agent app 语义；
- `init` / `doctor` / `config` 的基本流程；
- channel 配置向导的行为；
- gateway restart 的控制面；
- “默认拒绝远程访问”这件事如何被测试保障。

所以这组测试更像：

```text
ohmo app-layer contract 的行为地图
```

---

## 用一张图串起来：ohmo 是如何站在 shared runtime 之上的

```text
用户运行 ohmo
  ↓
ohmo/cli.py
  ├─ init / config / doctor / gateway / memory / soul / user
  └─ 交互入口
       ↓
ohmo/runtime.py
  ↓
复用 openharness backend host / runtime / React TUI / print mode
  ↓
注入 ohmo-specific:
  - build_ohmo_system_prompt(...)
  - OhmoSessionBackend(...)
  - create_memory_command_backend(...)
  - workspace skill/plugin roots
  - gateway / personal workspace context
  ↓
形成 personal-agent app
```

如果和前面的章节连起来看，关系就会非常清楚：

- `s08` 解释 shared React TUI + backend host
- `s09` 解释后台任务
- `s10` 解释定时执行
- `s11` 解释 swarm/teamwork
- `s12` 则解释如何把这一切重新组合成一个更具体的应用。

---

## 为什么说 ohmo 是 OpenHarness 架构里很有代表性的“上层应用”

如果一个 runtime 设计得好，它不只应该服务于一个 CLI。  
它还应该能支持：

- 不同 persona
- 不同 workspace 模型
- 不同 session / memory backend
- 不同产品化控制面
- 不同外部入口

ohmo 就是在证明这件事：

- shared runtime 不是写死给 `oh` 的；
- 它可以被重新装配成 personal-agent app；
- 而且这个 app 还能长出 gateway、workspace bootstrap、persona memory 等更高层能力。

所以 ohmo 的存在，本身就是对 OpenHarness 架构可组合性的一次验证。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `ohmo/cli.py` | ohmo 应用控制面 | personal-agent app 的入口、init/config/doctor/gateway 如何组织？ |
| `ohmo/runtime.py` | ohmo runtime 组合层 | shared runtime 如何被包装成 ohmo backend / TUI / print mode？ |
| `ohmo/prompts.py` | ohmo prompt 组装 | soul / identity / user / bootstrap / memory 如何进入系统提示？ |
| `ohmo/workspace.py` | personal workspace 数据面 | `~/.ohmo` 下有哪些目录和模板文件？ |
| `ohmo/session_storage.py` | ohmo session backend | personal session 如何与普通 OpenHarness session 隔离？ |
| `ohmo/memory.py` | ohmo personal memory | 个人记忆如何增删列与装载？ |
| `ohmo/gateway/*` | 外部消息入口 | Telegram / Slack / Discord / Feishu 如何接进 ohmo？ |
| `tests/test_ohmo/test_prompts.py` | prompt 测试 | persona、memory、project memory 边界如何验证？ |
| `tests/test_ohmo/test_workspace.py` | workspace 测试 | 初始化后哪些文件必须存在？ |
| `tests/test_ohmo/test_cli.py` | CLI / gateway 测试 | init/config/doctor/channel setup 的产品契约是什么？ |

---

## 相对上一章新增了什么

上一章 `s11` 讲的是：

- swarm backend
- team lifecycle
- mailbox
- worktree
- 多 agent teamwork。

这一章则换了一个更高层的视角：

- shared runtime 不只给 `oh` 用；
- 它可以被重新组装成一个 personal-agent app；
- 这个 app 可以有自己的 workspace、prompt、memory、session 与 gateway。

也就是说，到这里你对 OpenHarness 的理解已经从：

```text
一个强大的 agent runtime
```

进一步推进到了：

```text
一个可被产品化、可被重组为上层应用的平台型 runtime
```

下一章就会回到“如何学习仓库本身”的视角：  
既然核心子系统都已经过了一遍，那么 tests、scripts、showcase 与 repo 结构又怎样帮助你继续深入这个仓库？

---

## 常见误解

### 误解 1：ohmo 是 OpenHarness 的 fork

不对。  
它是构建在 shared OpenHarness runtime 之上的一个应用层，不是分叉实现。

### 误解 2：ohmo 自己重写了 React TUI 和 backend host

不对。  
它仍然复用 shared frontend 与 backend host，只是换了 backend command 和 runtime 组合参数。

### 误解 3：ohmo 的 prompt 只是多加一句 persona 文案

不对。  
它会系统性地装配 `soul.md`、`identity.md`、`user.md`、`BOOTSTRAP.md` 与 personal memory。

### 误解 4：ohmo 的 workspace 只是配置目录

不准确。  
它是 ohmo 长期 identity、memory、session、gateway 状态的正式数据面。

### 误解 5：gateway 只是附加小功能

不对。  
它说明 ohmo 被设计成可以通过外部消息渠道长期运行的个人代理应用，而不只是本地 CLI。

---

## 试一试

### 练习 1：区分 shared runtime 与 ohmo app layer

请分别用一句话解释：

- `src/openharness/*` 主要在回答什么问题；
- `ohmo/*` 主要在回答什么问题。

### 练习 2：画出 ohmo 的最小运行链路

请至少包含以下节点：

- `ohmo/cli.py`
- `run_ohmo_backend(...)`
- `build_ohmo_system_prompt(...)`
- `OhmoSessionBackend`
- `create_memory_command_backend(...)`
- `run_backend_host(...)`

### 练习 3：解释为什么 ohmo 要有独立 workspace

请至少从下面三个角度回答：

- persona continuity
- personal memory/session isolation
- gateway / app config 持久化

### 练习 4：思考一个排障问题

如果你发现 ohmo 已经能启动，但它总是没有读到 `soul.md` 里的 persona 指令，你会优先检查哪三件事？

提示：可以从下面几个词开始：

- `initialize_workspace(...)`
- `get_soul_path(...)`
- `build_ohmo_system_prompt(...)`
- `workspace`
- `include_project_memory`

---

[目录](./README.md) | [上一章](./s11-swarm-subagents-and-teamwork.md) | [下一章](./s13-tests-scripts-and-how-to-learn-the-repo.md)