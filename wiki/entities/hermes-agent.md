---
title: "Hermes Agent"
type: entity
tags: [agent, core, v16, multi-agent, framework]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Overview

Hermes Agent is a CLI-first AI agent framework from Nous Research. It is provider- and model-agnostic, extensible via a skills system, integrated with the Model Context Protocol (MCP) for tool servers, and supports multi-agent orchestration through a shared Kanban board. As of v0.16.0 it ships with multiple user-facing surfaces: a native desktop Electron app, a browser-based web admin panel, a TUI, and the canonical CLI. The agent's core execution loop ([[concepts/hermes-agent-loop]]) handles context assembly, model invocation, tool execution, and response generation.

## Characteristics

- **Provider/model agnostic**: any OpenAI-compatible or Anthropic-compatible provider; custom providers via plugin.
- **Skill-based extensibility**: skills (instruction + tool bundles) plug into the agent at runtime; see [[concepts/hermes-skills-system]].
- **MCP integration**: Model Context Protocol servers add tools; managed via the [[entities/hermes-dashboard]] MCP catalog.
- **Multi-agent kanban orchestration**: profiles (scout, judge, researcher, ingestor, linter, git-helper) coordinate via a shared board; see [[concepts/hermes-multi-agent-workflow]].
- **Multi-surface**: desktop, web, TUI, CLI, and messaging platforms (Telegram, Discord, Slack, iMessage) all share the same agent loop.
- **Multi-profile**: a single Hermes install can host multiple profiles; sessions are isolated per profile.
- **Cross-platform**: macOS, Linux, Windows (the desktop app provides native installers for all three; CLI runs anywhere Python/Node runs).
- **Memory**: supermemory session-level ingest for cross-session recall.
- **Localization**: English (default) and Simplified Chinese (v0.16.0+); see [[concepts/hermes-i18n]].
- **v0.16.0 highlights** ("The Surface Release"):
  - 874 commits, 542 merged PRs, 1,962 files changed, 399 issues closed, 170 community contributors.
  - [[entities/hermes-desktop-app]] (headline).
  - [[entities/hermes-dashboard]].
  - [[entities/hermes-remote-gateway]].
  - [[concepts/hermes-model-catalog|fuzzy model picker]] everywhere.
  - [[concepts/hermes-undo-command]].
  - [[concepts/hermes-quick-setup]].
  - Leaner default skills ([[concepts/hermes-skills-system]]).
  - Security: CVE-2026-48710 (Starlette BadHost) — pinned patched Starlette >=1.0.1.
  - New models: `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, `gemini-3.5-flash`.

## How to Use

- Install:
  - **Desktop**: download the installer for your platform from the v0.16.0 release page; one-click install.
  - **CLI**: `pip install hermes-agent` (or the platform-specific install command).
  - **Docker**: a Docker image is published for each release; bring up with `docker run -it nousresearch/hermes-agent`.
- First run:
  - Desktop: launch; the [[concepts/hermes-quick-setup]] wizard runs automatically.
  - CLI: `hermes portal` (or `hermes setup` for the full wizard).
- Day-to-day:
  - Chat: `hermes chat`, or the desktop chat window.
  - Run a task: send a message; the agent loop takes over.
  - Switch models: use the [[concepts/hermes-model-catalog|fuzzy model picker]] (`/model` in CLI/TUI; status bar in desktop).
  - Undo: `/undo` or `/undo N`.
- Multi-agent: configure a profile, then set up the [[concepts/hermes-multi-agent-workflow]] board.

## Related Entities

- [[entities/hermes-desktop-app]] — native desktop client.
- [[entities/hermes-dashboard]] — web admin panel.
- [[entities/hermes-remote-gateway]] — remote-instance connectivity.
- [[concepts/hermes-agent-loop]] — the core execution loop.
- [[concepts/hermes-skills-system]] — how the agent is extended.
- [[concepts/hermes-multi-agent-workflow]] — multi-agent pattern.
- [[summaries/hermes-agent-v0160-surface-release]] — v0.16.0 release context.
