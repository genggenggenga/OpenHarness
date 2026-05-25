# s04 · Prompt, Context, and Memory / Prompt、Context 与 Memory

[目录](./README.md) | [上一章](./s03-agent-loop-and-query-engine.md) | [下一章](./s05-tools-and-tool-registry.md)

> OpenHarness 不是把一段固定 system prompt 丢给模型就完事。  
> 它会在每次 runtime 构建时，把环境、技能、项目说明、局部规则、issue/PR 上下文以及 memory 一层层拼进最终 prompt。

<p align="center">
  <img src="../../assets/scene-context.png" alt="OpenHarness Context and Memory" width="760">
</p>

---

## 本章要回答的问题

- OpenHarness 的 system prompt 是怎样拼出来的？
- `build_system_prompt(...)` 与 `build_runtime_system_prompt(...)` 有什么分工？
- `CLAUDE.md`、local rules、skills section、delegation section 分别在什么层注入？
- project memory 与 relevant memories 有什么区别？
- memory 为什么不是一个“外挂知识库”，而是 prompt 的组成部分？
- 为什么说模型行为很多时候不是“改了一段 prompt”，而是“改了 prompt 装配管线”？

---

## 问题：为什么模型“知道什么”不能只用一句 prompt 解释

当你看到 OpenHarness 在某个仓库里表现出这些能力时：

- 知道当前工作目录和 git 状态；
- 知道这个仓库的 `CLAUDE.md` 约束；
- 知道有哪些 skills 可以调用；
- 知道什么时候可以用 subagent；
- 记得项目 memory 和与当前请求相关的 memory；
- 有时还能“看到” issue、PR comments、repo context；

你如果只用“因为 system prompt 写得好”来解释，是不够的。

更准确地说，OpenHarness 做的是：

```text
base prompt
  + environment
  + reasoning settings
  + skills
  + delegation rules
  + CLAUDE.md
  + local rules
  + issue / PR / repo context
  + project memory
  + relevant memories
= 最终 runtime system prompt
```

所以这一章真正要理解的不是“prompt 文案”，而是：

> prompt 是如何被装配成 runtime 上下文系统的。

---

## 先建立直觉：prompt 不是一段字符串，而是一条装配链

先看最关键的链路：

```text
build_system_prompt(...)
  ↓
提供基础 system prompt + Environment
  ↓
build_runtime_system_prompt(...)
  ↓
继续叠加 skills / delegation / CLAUDE.md / local rules / memory
  ↓
得到最终 runtime system prompt
  ↓
build_runtime(...)
  ↓
把它注入 QueryEngine
  ↓
run_query(...)
  ↓
模型每一轮都在这个上下文之下工作
```

这条链路说明两件事：

1. prompt 不是 UI 临时拼的一段文本；
2. prompt 的来源并不单一，而是多个上下文系统的汇总结果。

因此，后面如果你发现“模型为什么会这样做”，你通常不能只去改一个 prompt 文件，而要先判断：

- 这是 base prompt 问题？
- `CLAUDE.md` 注入问题？
- memory 召回问题？
- skills section 缺失？
- local rules 干扰？

---

## 解决方案：分成“基础 prompt 层”和“runtime 叠加层”

### 1. `build_system_prompt(...)` 负责基础 prompt + 环境信息

`src/openharness/prompts/system_prompt.py:88` 的 `build_system_prompt(...)` 是较低层的 prompt builder。  
它主要做两件事：

- 决定 base system prompt 文案；
- 注入当前环境信息。

#### base prompt 从哪里来

`src/openharness/prompts/system_prompt.py:11` 的 `_BASE_SYSTEM_PROMPT` 提供一大段内置系统指令，包括：

- 助手身份；
- 如何使用工具；
- 执行动作时的谨慎边界；
- 编码风格与任务执行要求；
- 文本输出风格。

如果调用时传了 `custom_prompt`，则会直接替换这段默认 base prompt。

#### 环境信息怎么进来

`build_system_prompt(...)` 还会调用 `_format_environment_section(...)`，把 `EnvironmentInfo` 注入进去，例如：

- OS / shell
- cwd
- 日期
- Python 版本
- git repo / branch

也就是说，最基础的 system prompt 里就已经不只是“规则”，还包含“运行环境事实”。

### 2. `build_runtime_system_prompt(...)` 负责叠加项目级上下文

真正决定 OpenHarness 在当前仓库里“知道什么”的，是 `src/openharness/prompts/context.py:79` 的 `build_runtime_system_prompt(...)`。

它在基础 prompt 之上继续追加更高层的 runtime context。  
这就是 prompt assembly 的核心。

---

## 工作原理：`build_runtime_system_prompt(...)` 到底叠了哪些层

下面按源码顺序看它的主要拼装步骤。

### 第 1 层：基础 system prompt / coordinator prompt

`src/openharness/prompts/context.py:89` 附近会先判断是否处于 coordinator mode：

- 如果是 coordinator mode，使用专门的 coordinator system prompt；
- 否则使用 `build_system_prompt(...)` 生成普通运行时基础 prompt。

这说明不同运行角色可以拥有不同的 prompt 起点，而不是所有模式共享完全同一段系统指令。

---

### 第 2 层：Fast mode 与 reasoning settings

在 `src/openharness/prompts/context.py:97` 之后，runtime 会追加：

- `# Session Mode`：说明 fast mode 是否启用；
- `# Reasoning Settings`：写入 `effort` 与 `passes`。

这一步很关键，因为它把“推理深度设置”显式变成模型可见上下文，而不是只存在于某个隐藏配置对象里。

也就是说，模型不是只被告知“你要回答”，还被告知：

```text
这一轮应该快一点还是深一点
应该尽量简洁还是允许更重的探索
```

---

### 第 3 层：Skills section

`src/openharness/prompts/context.py:24` 的 `_build_skills_section(...)` 会：

- 加载 skill registry；
- 过滤掉禁止模型直接调用的 skill；
- 为每个 skill 生成一行说明；
- 形成 `# Available Skills` 区块。

这个 section 通常会告诉模型：

- 哪些 skill 可用；
- 需要通过 `skill` tool 去加载详细说明；
- 用户也可以直接用 `/skill-name` 调用。

这意味着 skill 并不是“模型凭空知道”；  
模型之所以会想到某个 skill，很大一部分原因就是 runtime 在 prompt 里先把 skill surface 告诉了它。

所以如果某个 skill 明明存在，但模型总是不用，你不该只怀疑模型能力，还要检查：

- skill registry 有没有正确加载；
- 这个 skill 是否禁用了 model invocation；
- skills section 是否成功注入 prompt。

---

### 第 4 层：Delegation section

`src/openharness/prompts/context.py:57` 的 `_build_delegation_section()` 会拼出一段简洁但非常关键的 delegation 说明。

这里会明确告诉模型：

- 可以用 `agent` tool 委派后台工作；
- 什么场景适合 subagent；
- 默认调用 pattern 是什么；
- 如何查看 worker、发送 follow-up、读取输出。

这一步非常重要，因为它把“subagent 不是黑科技，而是可操作能力”这件事写进了系统上下文。

换句话说，agent tool 之所以更容易被合理使用，不只是因为代码里注册了它，也因为 prompt 明确教模型：

```text
何时值得委派
怎么委派
委派后怎么看结果
```

---

### 第 5 层：`CLAUDE.md` 与 `.claude/rules/*.md`

`src/openharness/prompts/context.py:121` 会调用：

- `load_claude_md_prompt(cwd)`

而 `src/openharness/prompts/claudemd.py:8` 的实现会从当前目录向上发现这些文件：

- `CLAUDE.md`
- `.claude/CLAUDE.md`
- `.claude/rules/*.md`

然后把它们统一拼成一个 `# Project Instructions` section。

### 这意味着什么

这意味着 OpenHarness 里的 `CLAUDE.md` 不是 CLI 额外魔法，而是通过 prompt assembly 正式注入模型上下文的。

因此当仓库维护者在 `CLAUDE.md` 里写：

- 关键入口文件；
- 验证命令；
- 哪些子系统分别负责什么；
- 贡献时的 repo-specific expectations；

模型就会在每一轮执行里看到这些信息。

所以很多“这个仓库里的 Claude 为什么知道这些特定规则”的答案，其实是：

> 因为 runtime 把 `CLAUDE.md` 发现、截断、拼装后放进了 system prompt。

---

### 第 6 层：Local environment rules

`src/openharness/prompts/context.py:125` 会调用：

- `load_local_rules()`

而 `src/openharness/personalization/rules.py:18` 则会从：

- `~/.openharness/local_rules/rules.md`

读取本地规则。

这和 `CLAUDE.md` 很不一样：

- `CLAUDE.md` 是项目内、可随仓库分发的规则；
- local rules 是当前机器 / 当前用户环境下的私有规则。

这意味着 OpenHarness 的 prompt 装配同时支持两类约束：

```text
项目共享规则
+ 本地个性化规则
```

因此如果你发现“同一个仓库在不同人的机器上行为略有不同”，local rules 也是一个值得排查的来源。

---

### 第 7 层：Issue / PR / Active Repo Context

`src/openharness/prompts/context.py:129` 之后还会尝试读取几类项目上下文文件：

- Issue Context
- Pull Request Comments
- Active Repo Context

如果这些文件存在且非空，就会以 markdown code block 的形式追加到 prompt 中。

这一层的意义是：

- 模型不只是知道“仓库是什么”；
- 还可以知道“当前这个工作项正在发生什么”。

所以 OpenHarness 的 context 不是静态 repo knowledge，而是允许把工作中的 issue / PR 现场语境一并带进模型。

---

### 第 8 层：Project memory

当 `settings.memory.enabled` 且 `include_project_memory=True` 时，`build_runtime_system_prompt(...)` 会调用：

- `load_memory_prompt(...)`

这个 project memory section 一般来源于项目 memory 目录中的入口文件，例如 `MEMORY.md` 一类结构。  
它的作用更像：

> 把“这个项目长期值得记住的事实索引”整体暴露给模型。

你可以把它理解成 project-level durable context。

这和单次聊天历史不同，也和 relevant memory 不同：

- 它不是只针对当前问题动态挑选；
- 它更像整套项目 memory 的入口页 / 索引页。

---

### 第 9 层：Relevant memories

如果当前有 `latest_user_prompt`，runtime 还会进一步调用：

- `select_relevant_memories(...)`
- `format_relevant_memories(...)`

也就是说，除了 project memory 的“总索引”之外，系统还会根据当前用户请求做一次相关记忆召回。

#### 相关逻辑在哪里

`src/openharness/memory/relevance.py:44` 的 `select_relevant_memories(...)` 会：

- 根据 query 做 heuristic 检索；
- 过滤已 surfacing 过的内容；
- 返回带 freshness 信息的 `RelevantMemory` 列表。

`format_relevant_memories(...)` 则会把选中的 memory 文件内容展开成 `# Relevant Memories` section 注入 prompt。

#### 这一步非常关键

它说明 memory 在 OpenHarness 里不是一个“外部数据库，模型用到时再查”，而是：

- 在 runtime prompt 构建时就决定好哪些记忆要进入当前上下文；
- 然后模型直接在 prompt 中看到这些记忆内容。

所以 memory 对行为的影响非常直接：  
它不是二次解释层，而是 system context 的组成部分。

---

## project memory 与 relevant memory 的区别

这是最容易混淆的一组概念。

| 概念 | 作用 | 粒度 | 注入方式 |
| --- | --- | --- | --- |
| Project memory | 提供项目长期记忆入口/索引 | 较全局 | 整体 section |
| Relevant memories | 针对当前请求选出的少量记忆 | 较局部 | 动态检索后注入 |

你可以把它们类比成：

```text
Project memory = 目录页 / 总入口
Relevant memories = 针对当前问题抽出的几页重点资料
```

这套双层设计很合理，因为只注入全量 memory 会太重，只注入动态检索又可能缺少整体背景。

---

## memory 文件本身是怎么管理的

`src/openharness/memory/manager.py` 提供了 memory 文件管理能力，例如：

- `list_memory_files(...)`
- `add_memory_entry(...)`
- `remove_memory_entry(...)`

### `add_memory_entry(...)` 做了什么

从 `src/openharness/memory/manager.py:39` 开始可以看出，这个函数不仅仅是“写个 markdown 文件”，它还会：

- 计算 slug；
- 对 memory 目录加锁；
- 检测重复内容签名；
- 生成或复用 memory 文件；
- 更新 metadata（schema version、id、importance、timestamps 等）；
- 写入 `MEMORY.md` 入口索引。

这说明 memory 在 OpenHarness 里不是零散笔记，而是一个有 schema、索引和去重策略的子系统。

所以当 prompt 里注入 memory 时，背后并不是“读一个文件”，而是读一个已经被治理过的 memory corpus。

---

## 为什么说“模型知道什么”很多时候是装配问题，不是 prompt 文案问题

这是本章最想建立的心智模型。

假设你观察到某个问题：

- 模型不知道仓库约束；
- 模型没有调用应该调用的 skill；
- 模型没利用之前记住的项目信息；
- 模型过于泛化，没有看到 issue / PR 现场语境；

这时最容易犯的错误是：

```text
直接去改 base system prompt 文案
```

但在 OpenHarness 里，更常见的真正原因其实是：

- `CLAUDE.md` 没有被发现；
- local rules 加载为空；
- skill registry 没正确装载；
- `latest_user_prompt` 没传到 relevant memory selector；
- memory settings 没开启；
- `include_project_memory` 被关闭；
- 相关 context 文件不存在或为空。

也就是说，很多“prompt 行为问题”本质上是：

> context assembly pipeline 哪一层缺了、坏了、顺序不对了。

---

## prompt 装配和上一章的 agent loop 是怎么接上的

把 `s03` 和这一章接起来看，链路就清楚了：

```text
build_runtime_system_prompt(...)
  ↓
得到最终 system prompt
  ↓
QueryEngine 持有 system_prompt
  ↓
run_query(...)
  ↓
api_client.stream_message(...)
  ↓
模型在这份完整上下文之下做每一轮输出与 tool decision
```

所以：

- `s02` 告诉你 runtime 怎么装；
- `s03` 告诉你 engine 怎么跑；
- `s04` 告诉你 engine 运行时“脑中看到的上下文”是怎么来的。

三章合起来，才是完整的主干。

---

## 用图理解：OpenHarness 的上下文不是单层输入

```text
_BASE_SYSTEM_PROMPT
  + Environment
  + Fast Mode / Reasoning Settings
  + Skills Section
  + Delegation Section
  + Project Instructions (CLAUDE.md / rules)
  + Local Environment Rules
  + Issue / PR / Active Repo Context
  + Project Memory
  + Relevant Memories
  ------------------------------------
  = final runtime system prompt
```

你以后看到任何“模型为什么会这样回答”的现象，都可以先把它映射到这张图上。

---

## 关键文件速览

| 文件 | 角色 | 关键问题 |
| --- | --- | --- |
| `src/openharness/prompts/system_prompt.py` | 基础 prompt builder | 默认 system prompt 与环境信息从哪里来？ |
| `src/openharness/prompts/context.py` | runtime prompt assembly | skills、delegation、CLAUDE.md、memory 如何叠加？ |
| `src/openharness/prompts/claudemd.py` | 项目说明发现器 | 哪些 `CLAUDE.md` / `.claude/rules` 会进入 prompt？ |
| `src/openharness/personalization/rules.py` | 本地规则加载 | 用户机器本地规则如何影响模型？ |
| `src/openharness/memory/relevance.py` | 相关记忆召回 | 当前请求相关的 memory 如何被选中？ |
| `src/openharness/memory/manager.py` | memory 管理 | memory 文件如何落盘、去重、建索引？ |

---

## 相对上一章新增了什么

上一章 `s03` 讲的是：

- agent loop 如何运行；
- tool use 如何进入循环；
- engine 如何通过事件流暴露给 UI。

这一章则把另一个关键维度补齐了：

- 模型并不是在“真空”里运行；
- 它每一轮看到的 system context 是 runtime 动态装配出来的；
- memory、skills、`CLAUDE.md`、local rules 都不是外挂，而是 prompt 的正式组成部分。

下一章就会继续沿着这条链往下走：  
既然模型会决定要不要调用工具，那么工具面本身是怎么定义、注册和暴露给模型的？

---

## 常见误解

### 误解 1：OpenHarness 只有一段固定 system prompt

不对。  
最终 prompt 是基础 prompt 与多层 runtime context 叠加后的结果。

### 误解 2：`CLAUDE.md` 只是给人看的文档

不够准确。  
在 OpenHarness 里，它会被发现并拼进 `# Project Instructions` section，直接影响模型行为。

### 误解 3：memory 是模型需要时再查的外部知识库

不完全对。  
很多 memory 会在 runtime prompt 构建时直接注入当前上下文。

### 误解 4：relevant memory 就等于全部 project memory

不对。  
relevant memory 是针对当前 query 动态召回的小集合；project memory 更像长期索引入口。

### 误解 5：模型行为不理想时，直接改 base prompt 就行

常常不是。  
更应该先排查 context assembly pipeline 哪一层没有正确生效。

---

## 试一试

### 练习 1：画出最终 system prompt 的层次图

请自己画一条 6–10 层的叠加链，至少包含：

- base prompt
- environment
- skills
- `CLAUDE.md`
- local rules
- project memory
- relevant memories

### 练习 2：区分 project memory 与 relevant memory

请用你自己的话回答：

- 哪一个更偏“长期全局入口”；
- 哪一个更偏“当前请求的动态召回”。

### 练习 3：思考一个排障问题

如果你发现模型在某个仓库里总是忽略团队约束，你会优先检查哪三件事？

提示：不要只回答“改 prompt”，而要从装配链的角度思考。

### 练习 4：把这一章和上一章连起来

请尝试解释：

- `build_runtime_system_prompt(...)` 产生的结果，是如何一路流进 `run_query(...)` 的？

如果你能说清这条链，就说明你已经开始建立“上下文系统 + 执行循环”一体化的理解。

---

[目录](./README.md) | [上一章](./s03-agent-loop-and-query-engine.md) | [下一章](./s05-tools-and-tool-registry.md)
