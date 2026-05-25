# OpenHarness Learning Guide / OpenHarness 学习指南

> This file is now a compact entry page. The full chapter-based learning docs live under `docs/zh/`.  
> 这个文件现在是一个精简导航页；完整的章节化学习文档已经迁移到 `docs/zh/`。

---

## Where to read / 正式阅读入口

- Full Chinese docs index / 中文总入口：[`docs/zh/README.md`](./docs/zh/README.md)
- Start from chapter 0 / 从第 0 章开始：[`docs/zh/s00-overview-and-reading-map.md`](./docs/zh/s00-overview-and-reading-map.md)
- Contributor-focused final chapter / 面向贡献者的最终章：[`docs/zh/s14-contributor-roadmap-and-practical-exercises.md`](./docs/zh/s14-contributor-roadmap-and-practical-exercises.md)

---

## What changed / 现在的文档结构

The original long-form guide has been split into a dedicated multi-file documentation set modeled as a chapter sequence.

原先这个单文件长文档，已经拆分成一套独立的多文件章节文档，按学习顺序组织。

Current canonical structure:

```text
docs/zh/
├── README.md
├── s00-overview-and-reading-map.md
├── s01-what-is-openharness.md
├── s02-cli-startup-and-runtime-assembly.md
├── s03-agent-loop-and-query-engine.md
├── s04-prompt-context-and-memory.md
├── s05-tools-and-tool-registry.md
├── s06-commands-skills-hooks-and-plugins.md
├── s07-permissions-and-sandbox.md
├── s08-react-tui-and-backend-host.md
├── s09-tasks-and-background-workers.md
├── s10-cron-and-scheduled-execution.md
├── s11-swarm-subagents-and-teamwork.md
├── s12-ohmo-as-an-app-on-top.md
├── s13-tests-scripts-and-how-to-learn-the-repo.md
└── s14-contributor-roadmap-and-practical-exercises.md
```

---

## Recommended paths / 推荐阅读路径

### Quick repo tour / 快速建立全局图景

1. [`docs/zh/s00-overview-and-reading-map.md`](./docs/zh/s00-overview-and-reading-map.md)
2. [`docs/zh/s01-what-is-openharness.md`](./docs/zh/s01-what-is-openharness.md)
3. [`docs/zh/s02-cli-startup-and-runtime-assembly.md`](./docs/zh/s02-cli-startup-and-runtime-assembly.md)
4. [`docs/zh/s03-agent-loop-and-query-engine.md`](./docs/zh/s03-agent-loop-and-query-engine.md)

### Runtime and architecture deep dive / runtime 与架构主线

1. [`docs/zh/s02-cli-startup-and-runtime-assembly.md`](./docs/zh/s02-cli-startup-and-runtime-assembly.md)
2. [`docs/zh/s03-agent-loop-and-query-engine.md`](./docs/zh/s03-agent-loop-and-query-engine.md)
3. [`docs/zh/s04-prompt-context-and-memory.md`](./docs/zh/s04-prompt-context-and-memory.md)
4. [`docs/zh/s05-tools-and-tool-registry.md`](./docs/zh/s05-tools-and-tool-registry.md)
5. [`docs/zh/s07-permissions-and-sandbox.md`](./docs/zh/s07-permissions-and-sandbox.md)

### Contributor path / Contributor 学习路径

1. [`docs/zh/s05-tools-and-tool-registry.md`](./docs/zh/s05-tools-and-tool-registry.md)
2. [`docs/zh/s06-commands-skills-hooks-and-plugins.md`](./docs/zh/s06-commands-skills-hooks-and-plugins.md)
3. [`docs/zh/s08-react-tui-and-backend-host.md`](./docs/zh/s08-react-tui-and-backend-host.md)
4. [`docs/zh/s13-tests-scripts-and-how-to-learn-the-repo.md`](./docs/zh/s13-tests-scripts-and-how-to-learn-the-repo.md)
5. [`docs/zh/s14-contributor-roadmap-and-practical-exercises.md`](./docs/zh/s14-contributor-roadmap-and-practical-exercises.md)

---

## Why this change matters / 为什么要这样改

The chapter-based docs are easier to maintain than a single growing guide:

- each subsystem gets its own detailed page;
- navigation is explicit via previous/next/index links;
- diagrams, tables, and exercises can stay focused per chapter;
- future updates are less likely to drift or conflict.

拆成章节后，更适合长期维护：

- 每个子系统有自己的详细页面；
- 可以通过上一章 / 下一章 / 目录形成稳定导航；
- 图表、练习和代码片段能围绕单一主题展开；
- 后续更新时也更不容易重复和漂移。

---

## If you only open one file / 如果你只打开一个文件

Open this one:

```text
docs/zh/README.md
```

它现在是整套 OpenHarness 中文教学文档的正式入口。