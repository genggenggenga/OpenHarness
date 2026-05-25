# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Setup and common commands

- Python development uses `uv`; CI runs on Python 3.10 and 3.11.
- Frontend checks use Node 20.

```bash
# Install Python deps
uv sync --extra dev

# Install terminal frontend deps when working on the React/Ink UI
cd frontend/terminal && npm ci

# Install autopilot dashboard deps when working on the dashboard
cd autopilot-dashboard && npm ci
```

## Run the app locally

```bash
# Main CLI
uv run oh
uv run python -m openharness

# One-shot prompt / script mode
uv run oh -p "Explain this codebase"
uv run oh --dry-run -p "Review this repository setup"

# Personal-agent app
uv run ohmo
```

## Checks and tests

```bash
# Python checks used in CI
uv run ruff check src tests scripts
uv run pytest -q

# Run one test file
uv run pytest tests/path/test_file.py -q

# Run one test by node id
uv run pytest tests/path/test_file.py::test_name -q

# Run a subset by pattern
uv run pytest -k "pattern" -q

# Optional type-checking pass (not a required CI gate today)
uv run mypy src/openharness

# Frontend terminal typecheck
cd frontend/terminal && npx tsc --noEmit

# Terminal frontend local entrypoint
cd frontend/terminal && npm start

# Autopilot dashboard
cd autopilot-dashboard && npm run dev
cd autopilot-dashboard && npm run build
```

## Additional repo-specific verification commands

```bash
# Extra E2E / integration scripts referenced by the README
python scripts/test_harness_features.py
python scripts/test_real_skills_plugins.py

# Autopilot workflows mirrored by GitHub Actions
uv run python -m openharness autopilot scan all --cwd "$PWD"
uv run python -m openharness autopilot tick --cwd "$PWD"
uv run python -m openharness autopilot export-dashboard --cwd "$PWD"
```

## Architecture overview

### Core runtime

- `src/openharness/cli.py` is the main CLI entrypoint; the package also exposes `oh`, `openharness`, and `openh` via `pyproject.toml`.
- `src/openharness/ui/runtime.py` is the main runtime composition point. `build_runtime()` resolves settings and profiles, builds the API client, loads plugins/hooks, connects MCP servers, registers tools, assembles the system prompt, and creates the `QueryEngine`.
- The actual agent loop is split across:
  - `src/openharness/engine/query_engine.py`: session/state wrapper around a turn.
  - `src/openharness/engine/query.py`: lower-level streaming/tool-use loop.
- If a change affects model turns, tool execution, permission checks, or continuation behavior, start with those files plus `src/openharness/ui/runtime.py`.

### Commands, tools, and prompt assembly are separate systems

- Slash commands live under `src/openharness/commands`; the registry is in `src/openharness/commands/registry.py`.
- Model-callable tools are registered in `src/openharness/tools/__init__.py` and implemented under `src/openharness/tools`.
- Prompt assembly lives in `src/openharness/prompts/context.py`. This is where the runtime layers the base system prompt, available skills, delegation guidance, `CLAUDE.md`, local rules, issue/PR context, and memory.
- When behavior is triggered by `/command`, start in the command registry. When behavior is exposed as a tool call, start in `src/openharness/tools`. When behavior changes because Claude “knows” or “sees” different instructions/context, start in `src/openharness/prompts/context.py`.

### UI split: Python backend + React/Ink frontend

- The terminal UI is not just Python rendering. `frontend/terminal` is a separate React/Ink app whose entrypoint is `frontend/terminal/src/index.tsx`.
- `src/openharness/ui/backend_host.py` runs the Python backend host and speaks a JSON-lines protocol (`OHJSON:`) over stdio.
- `src/openharness/ui/react_launcher.py` launches the frontend and backend together.
- The frontend source is force-included into the Python wheel from `pyproject.toml`, so packaging changes for the terminal UI often involve both Python and Node files.

### Major subsystems inside `src/openharness`

- `api`: provider clients and auth-backed model access.
- `config`: settings, paths, profile resolution, migrations.
- `permissions` + `sandbox`: approval model and execution boundaries.
- `mcp`: MCP server configuration and client integration.
- `plugins`, `skills`, `hooks`: extension surfaces loaded into runtime.
- `memory` + `services/session_memory`: persistent and per-session memory support.
- `tasks`: background task infrastructure.
- `swarm` and `coordinator`: multi-agent / delegated execution.
- `ui`: backend host, launcher, runtime glue.

### ohmo app

- `ohmo/` is a separate app built on top of the shared OpenHarness runtime, not a forked implementation.
- `ohmo/runtime.py` reuses the shared backend/runtime pieces but swaps in ohmo-specific prompt, workspace, session backend, memory backend, and extra skill/plugin roots.
- If a change should affect both `oh` and `ohmo`, check whether it belongs in shared `src/openharness/*` code rather than under `ohmo/`.

### Autopilot

- Autopilot runtime logic lives in `src/openharness/autopilot`.
- `autopilot-dashboard/` is a separate Vite app; GitHub Actions build it and publish the generated dashboard from `docs/autopilot`.
- The scheduled workflows in `.github/workflows/autopilot-scan.yml` and `autopilot-run-next.yml` are good references for the expected autopilot CLI entrypoints.

## Contributor expectations from repo docs

- CI currently enforces Ruff, pytest, and the frontend TypeScript check in `frontend/terminal`.
- `CONTRIBUTING.md` asks for a short `CHANGELOG.md` entry under `Unreleased` for user-visible changes.
- The README and contributing docs are the source of truth for setup and compatibility claims; keep them in sync when changing CLI flags, workflows, or documented provider behavior.
