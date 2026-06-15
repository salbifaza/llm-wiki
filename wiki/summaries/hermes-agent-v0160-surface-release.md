---
title: "Hermes Agent v0.16.0 — The Surface Release"
type: summary
tags: [release, v16, surface-release, changelog]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Key Points

- **Tag**: v2026.6.5, released 2026-06-05 by Nous Research. Tagged "The Surface Release".
- **Scale**: 874 commits, 542 merged PRs, 1,962 files changed, 399 issues closed, 170 community contributors.
- **[[entities/hermes-desktop-app]]** — native Electron app for macOS/Linux/Windows. One-click install, in-app self-update, drag-and-drop files, Cmd+K command palette, status-bar [[concepts/hermes-model-catalog|fuzzy model picker]], YOLO toggle, multi-profile concurrent sessions, [[concepts/hermes-i18n]] (Simplified Chinese).
- **[[entities/hermes-dashboard]]** — browser-based admin panel. MCP catalog with enable/disable, Channels page (Telegram/Discord/Slack), System page with check-before-update and Debug Share, pluggable OIDC auth, refresh token rotation, `hermes dashboard register` for self-hosted OAuth, remote bind support for desktop WebSocket origins.
- **[[entities/hermes-remote-gateway]]** — connect to remote [[entities/hermes-agent]] instances over secure WebSocket. OAuth or username/password auth, per-profile remote hosts, concurrent multi-profile sessions, cross-profile `@session` links, WS ticket re-mint on reconnect.
- **[[concepts/hermes-quick-setup]]** — first-run `hermes portal` wizard with Quick Setup (sign in with Nous Portal, pick a model, start chatting) and Full Setup paths. Cancellable install, live API-key validation.
- **[[concepts/hermes-model-catalog|fuzzy model picker]]** — inline fuzzy-search model selection across Desktop, WebUI, TUI, CLI. Multi-endpoint providers grouped under one row, hourly catalog refresh (was daily), mid-session model switch persisted to database, always shows Nous Tool Gateway backends.
- **Leaner default skills ([[concepts/hermes-skills-system]])** — removed redundant/dead skills (spotify → plugin, linear → MCP install), bundled → optional for niche sets (Baoyu, dspy, subagent-driven-development, minecraft-modpack-server, pokemon-player, hermes-s6-container-supervision), consolidated webhook-subscriptions + native-mcp into the main hermes-agent skill, `environments:` relevance gate (kanban, docker, s6), `NVIDIA/skills` added as a default trusted tap (alongside OpenAI, Anthropic, HuggingFace), curator pruning enabled with usage tracking.
- **[[concepts/hermes-undo-command]]** — `/undo [N]` reverts the last N user turns, prefills the last message for editing + resending, soft-deletes the turns in between. Full parity across CLI, TUI, and all messaging platforms. Closes #21910.
- **Security**: CVE-2026-48710 (Starlette BadHost) — pinned patched Starlette >=1.0.1. SSRF hardening. Credential stripping in logs.
- **Performance**: compact `read_file` for token-efficient file reads; session optimization for long contexts.
- **New models**: `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, `gemini-3.5-flash`.
- **Multi-agent / kanban improvements**: cross-profile `@session` links, concurrent multi-profile sessions, improved claim semantics.
- **API changes**: progressive tool disclosure for MCP and plugin tools; delegation `max_spawn_depth` uncapped (floor 1, no ceiling); supermemory session-level ingest.
- **Community recognition**: 170 contributors, including first-time contributors from the broader open-source AI tooling community.

## Relevant Concepts

- [[concepts/hermes-model-catalog|fuzzy model picker]]
- [[concepts/hermes-skills-system]]
- [[concepts/hermes-undo-command]]
- [[concepts/hermes-i18n]]
- [[concepts/hermes-agent-loop]]
- [[concepts/hermes-multi-agent-workflow]]
- [[concepts/hermes-model-catalog]]
- [[concepts/hermes-quick-setup]]

## Relevant Entities

- [[entities/hermes-agent]]
- [[entities/hermes-desktop-app]]
- [[entities/hermes-dashboard]]
- [[entities/hermes-remote-gateway]]

## Cross-References

- [[syntheses/hermes-interfaces-comparison]] — comparison of all four Hermes interfaces as of v0.16.0
- [[syntheses/hermes-release-v0160-highlights]] — cross-cutting analysis of v0.16.0 themes and breaking changes

## Source Metadata

- **Type**: Release notes (GitHub release).
- **Author**: Nous Research (@teknium1, verified SSH-signed tag).
- **Date**: 2026-06-05.
- **Tag**: v2026.6.5.
- **URL**: https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5
