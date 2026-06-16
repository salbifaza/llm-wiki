---
title: "Hermes Agent v0.16.0 — The Surface Release"
type: summary
tags: [release, v16, surface-release, changelog, japanese, discrepancy, post-v0160]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
  - "https://github.com/NousResearch/hermes-agent/commit/bff78a3"
confidence: high
---

## Key Points

- **Tag**: v2026.6.5, released 2026-06-05 by Nous Research. Tagged "The Surface Release".
- **Scale**: 874 commits, 542 merged PRs, 1,962 files changed, 399 issues closed, 170 community contributors.
- **[[entities/hermes-desktop-app]]** — native Electron app for macOS/Linux/Windows. One-click install, in-app self-update, drag-and-drop files, Cmd+K command palette, status-bar [[concepts/hermes-model-catalog|fuzzy model picker]], YOLO toggle, multi-profile concurrent sessions, [[concepts/hermes-i18n]] (Simplified Chinese). The desktop app is the headline feature of the v0.16.0 release and is what the release is named after.
- **[[entities/hermes-dashboard]]** — browser-based admin panel. MCP catalog with enable/disable, Channels page (Telegram/Discord/Slack), System page with check-before-update and Debug Share, pluggable OIDC auth, refresh token rotation, `hermes dashboard register` for self-hosted OAuth, remote bind support for desktop WebSocket origins.
- **[[entities/hermes-remote-gateway]]** — connect to remote [[entities/hermes-agent]] instances over secure WebSocket. OAuth or username/password auth, per-profile remote hosts, concurrent multi-profile sessions, cross-profile `@session` links, WS ticket re-mint on reconnect. The gateway is also the entry point for the **22 messaging-platform integrations** the desktop app exposes (LINE, Slack, Microsoft Teams, Telegram, Discord, WhatsApp, Signal, email).
- **[[concepts/hermes-quick-setup]]** — first-run `hermes portal` wizard with Quick Setup (sign in with Nous Portal, pick a model, start chatting) and Full Setup paths. Cancellable install, live API-key validation. The recommended path per the Japanese beginner's guide ([[summaries/note-bonheur-hermes-desktop-japanese-guide]]) is: pick a free model first, choose the local runtime, leave agent detail settings at their defaults, and defer messaging-platform and tools setup to later.
- **[[concepts/hermes-model-catalog|fuzzy model picker]]** — inline fuzzy-search model selection across Desktop, WebUI, TUI, CLI. Multi-endpoint providers grouped under one row, hourly catalog refresh (was daily), mid-session model switch persisted to database, always shows Nous Tool Gateway backends. Nous Portal aggregation exposes 300+ models through a single sign-in (community-reported).
- **Leaner default skills ([[concepts/hermes-skills-system]])** — removed redundant/dead skills (spotify → plugin, linear → MCP install), bundled → optional for niche sets (Baoyu, dspy, subagent-driven-development, minecraft-modpack-server, pokemon-player, hermes-s6-container-supervision), consolidated webhook-subscriptions + native-mcp into the main hermes-agent skill, `environments:` relevance gate (kanban, docker, s6), `NVIDIA/skills` added as a default trusted tap (alongside OpenAI, Anthropic, HuggingFace), curator pruning enabled with usage tracking.
- **Skill Bundles** (v0.15+): skills are managed and distributed as bundles — packaging units that group related skills (e.g. "経理業務向けスキルパック" — bookkeeping pack, "営業レポート自動化パック" — sales-report automation pack) with progressive disclosure for token efficiency. Community-reported.
- **[[concepts/hermes-undo-command]]** — `/undo [N]` reverts the last N user turns, prefills the last message for editing + resending, soft-deletes the turns in between. Full parity across CLI, TUI, and all messaging platforms. Closes #21910.
- **Security**: CVE-2026-48710 (Starlette BadHost) — pinned patched Starlette >=1.0.1. SSRF hardening. Credential stripping in logs.
- **Performance**: compact `read_file` for token-efficient file reads; session optimization for long contexts. Community sources also report a **4,500× speedup** in session search (the figure is attributed to an "official announcement" in a Japanese beginner's guide, but the v0.16.0 release notes do not call out a session-search optimization with that specific multiplier; treat as community-reported until corroborated).
- **New models**: `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, `gemini-3.5-flash`.
- **Multi-agent / kanban improvements**: cross-profile `@session` links, concurrent multi-profile sessions, improved claim semantics. The same Kanban state machine (`To Do → In Progress → Done`) and zombie-detection that powers the multi-profile workflow is also surfaced to end users through the desktop app's sub-agent delegation: crashed sub-agents have their tasks auto-reassigned, non-responsive sub-agents ("ゾンビ" in the Japanese community term) are excluded from the active set.
- **API changes**: progressive tool disclosure for MCP and plugin tools; delegation `max_spawn_depth` uncapped (floor 1, no ceiling); supermemory session-level ingest.
- **Community recognition**: 170 contributors, including first-time contributors from the broader open-source AI tooling community.
- **Post-release model addition (0.16.0-post)**: After the v2026.6.5 tag, `glm-5.2` ([[entities/zhipu-ai]] / Z.AI) was added in commit bff78a3 with a **verified 1,048,576 token (1M) context window** (needle-in-a-haystack retrieval at 789K prompt tokens, zero errors on `api.z.ai/api/coding/paas/v4`). The addition used the **longest-key-first substring matching** pattern in `agent/model_metadata.py` to ensure older GLM variants (GLM-5, GLM-5.1, GLM-5v-turbo) continued to resolve to the generic 202,752-token fallback. This is the canonical example of post-v0.16.0 model extensibility. See [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] for full details.

### Discrepancy: desktop launch version

A Japanese beginner's guide ([[summaries/note-bonheur-hermes-desktop-japanese-guide]], bonheur, note.com, June 2026) reports the desktop app as launching with **v0.15.2** on 2026-06-02. The official v0.16.0 release notes (tagged 2026-06-05) are the canonical record of the desktop-app launch as part of "The Surface Release". The v0.15.2 label in the community source is most likely a writer error or a misreading of a pre-release tag. The wiki treats v0.16.0 as authoritative; the v0.15.2 reference in the Japanese source is recorded here as a **medium-confidence discrepancy** and is not propagated to the [[entities/hermes-desktop-app]] entity page.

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
- [[entities/zhipu-ai]] — the Chinese AI company behind the GLM model family; their GLM-5.2 was added post-release via the `zai` provider plugin (commit bff78a3).

## Cross-References

- [[syntheses/hermes-interfaces-comparison]] — comparison of all four Hermes interfaces as of v0.16.0
- [[syntheses/hermes-release-v0160-highlights]] — cross-cutting analysis of v0.16.0 themes and breaking changes
- [[summaries/note-bonheur-hermes-desktop-japanese-guide]] — first Japanese-language beginner's guide; corroborates desktop-app features and the sub-agent / Kanban / zombie-detection pattern; flags the v0.15.2 vs v0.16.0 version-label discrepancy.
- [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] — post-release source summary for the GLM-5.2 addition and its verified 1M context window (commit bff78a3, 0.16.0-post).

## Source Metadata

- **Type**: Release notes (GitHub release).
- **Author**: Nous Research (@teknium1, verified SSH-signed tag).
- **Date**: 2026-06-05.
- **Tag**: v2026.6.5.
- **URL**: https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5
- **Post-release additions**: Commit bff78a3 (2026-06-13, GLM-5.2 with verified 1M context window) — added after the v0.16.0 tag. Documented in [[summaries/glm-5-2-model-support-with-verified-1m-context-window]].
- **Discrepancy source**: Japanese beginner's guide, https://note.com/unique_shrew8980/n/nd6bcdf001c6a (bonheur, 2026-06) — claims v0.15.2 / 2026-06-02 for the desktop app launch. Recorded here as a community-side medium-confidence discrepancy. The wiki's authoritative version is v0.16.0 / 2026-06-05 from the official release notes.
