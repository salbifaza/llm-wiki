---
title: "Hermes Agent"
type: entity
tags: [agent, open-weights, multi-agent, skills, plugin, official, foundational, docker]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent"
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f"
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://github.com/NousResearch/hermes-agent/pull/46487"
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: high
---

# Hermes Agent

## Overview

**Hermes Agent** is the open-source (MIT-licensed) AI agent framework from **Nous Research**, hosted at `github.com/NousResearch/hermes-agent`. It is a self-improving, multi-agent-capable, provider-agnostic agent runtime with first-class support for skills, MCP (Model Context Protocol) integrations, pluggable context engines, and a multi-agent kanban workflow. The project launched **February 25, 2026**; by **June 10, 2026**, it had reached **188,781 GitHub stars** and was designated by **Dealroom** as the fastest-growing open-source agent framework of 2026. The project's headline 2026 milestone release is **v0.16.0 "Surface Release"** (June 5, 2026), which shipped the Hermes Desktop native app and the v0.16.0 plugin extension points (context engine slot, etc.).

## Characteristics

- **Vendor:** Nous Research.
- **Repository:** `github.com/NousResearch/hermes-agent`.
- **License:** MIT (free and open-source).
- **Launch date:** February 25, 2026.
- **Headline metric (June 10, 2026):** 188,781 GitHub stars (+23,000 in ~2 weeks).
- **External recognition:** Dealroom — fastest-growing open-source agent framework of 2026.
- **Provider/model posture:** provider-agnostic. The agent works with OpenAI, Anthropic, HuggingFace, NVIDIA, Nous Portal, OpenRouter, Ollama, vLLM, and other inference backends.
- **Self-improvement:** the agent has a built-in **evaluation layer** that runs after every task, extracts reusable patterns, and stores them as Markdown skills. The self-evolution repository `hermes-agent-self-evolution` formalizes this loop with DSPy + GEPA. TokenMix's April 2026 benchmarks cited by Ewan Mak's Medium article show ~40% reductions in tokens and wall-clock time on similar future tasks for agents carrying 20+ self-created skills (medium confidence; cross-domain generalization is unsolved).
- **Plugin architecture (v0.16.0):** three main extension surfaces — the **context engine plugin slot** (used by [[entities/hermes-lcm]]), the **MCP integration** for external tools, and the **Skills system** (90,881 skills in the [[entities/skills-hub]] by June 10, 2026).
- **Multi-agent workflow:** built-in kanban-based multi-agent orchestration. The framework's own maintenance workflow (scout, judge, researcher, ingestor, linter, git-helper profiles coordinating on a shared SQLite kanban board) is the canonical example, captured in the `tonbi-hermes-llm-wiki-multiagent-workflow` raw source.
- **Interfaces:** cross-platform CLI, native Hermes Desktop (macOS/Windows/Linux, Electron + React + Python backend), TUI, and a Web Dashboard / admin panel. The Desktop app was the headline surface for v0.15.2 (June 2, 2026); the Web Dashboard gained full admin-panel capabilities in v0.16.0.
- **Distribution:** the agent itself is free. Costs come from LLM inference; users can bring their own API keys from 20+ supported providers, or subscribe to **Nous Portal** (launched April 27, 2026; $0.10/month free tier, $20/month Plus plan).
- **Migration story:** the `hermes claw migrate` command imports configurations, memory, skills, API keys, and messaging-platform settings from OpenClaw installations (`~/.openclaw`).
- **Security posture:** zero disclosed agent-specific CVEs as of April 2026; built-in prompt-injection scanning and credential filtering by default.

## How to Use

The setup flow has multiple entry points; cross-check against the official docs at `hermes-agent.nousresearch.com` for the current command syntax. The general pattern is:

### Quickest start (v0.16.0+)

1. Install the agent: `pip install hermes-agent` (or follow the Desktop installer path on macOS/Windows).
2. Run `hermes portal` to sign in with Nous Portal, pick a model, and start chatting. This is the **Quick Setup** path designed to get a brand-new user to a first message without reading docs.
3. Optionally connect a paid model via API key (OpenAI, Anthropic, OpenRouter, etc.).

### Full setup (power user)

1. Install the agent.
2. Run `hermes init` to walk through the full setup wizard: provider selection, model selection, skills bundle selection, MCP server configuration, channel configuration (Telegram/Discord/Slack/etc.), profile creation.
3. Configure a project workspace; the agent will create a `config.yaml` and an initial skill set.

### Multi-agent kanban workflow

1. Create profiles for each agent role (scout, judge, researcher, ingestor, linter, etc.) in `~/.hermes/profiles/`.
2. Initialize a kanban board (`hermes kanban init`).
3. Use the Web Dashboard or TUI to dispatch tasks to profiles; agents coordinate via the shared board and human gates.

### Docker deployment

The published Docker image (`nousresearch/hermes-agent:latest`) sets `ENV HERMES_HOME=/opt/data` in its Dockerfile. The agent's root-resolution logic (`get_default_hermes_root()`) handles both standard and Docker layouts:

- **Standard install** (`HERMES_HOME` unset): resolves to `~/.hermes`.
- **Docker layout** (`HERMES_HOME=/opt/data`): resolves to `/opt/data`, with profiles at `/opt/data/profiles/` and configuration at `/opt/data/config.yaml`.

**Regression note (fixed v0.16.0-post, PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487))**: in v0.16.0, the unified machine-dashboard reroute ([[entities/hermes-dashboard]]) broke Docker named-profile setups by dropping `HERMES_HOME` from the child environment. The fix pins the rerouted child to the correct machine root via `get_default_hermes_root()`. If you deployed with a named profile on Docker during v0.16.0, upgrade to v0.16.0-post to restore correct dashboard behavior. See [[entities/hermes-dashboard]] > Risks & Pitfalls for the symptom details.

### Community plugin installation

- Skills: install from the [[entities/skills-hub]] via the Hub UI or the `hermes skills` CLI.
- MCP servers: register via the MCP catalog in the Web Dashboard.
- Context engine plugins: install as a Python package and register against the v0.16.0 context engine slot; see [[concepts/context-engine-plugin-slot]] for the slot interface and [[entities/hermes-lcm]] for a working example.

## Community Use Cases

The wiki's [[concepts/community-discovery-surfaces]] include the recurring **r/hermesagent Friday check-in thread**, which is the first structured channel for community-built projects. The June 13, 2026 edition (`/comments/1u3r0o3`) collected 95 comments and surfaced four representative use cases that the wiki documents as individual concept pages:

- **[[concepts/hermes-trading-automation]]** — Discord-interfaced options trading bot with three named risk tiers (safe / risky / very risky), with Hermes as the reasoning and execution layer in front of a broker API.
- **[[concepts/hermes-infrastructure-automation]]** — auto-discovered personal infrastructure APIs, RAG pipeline over the catalogue, and Paperless-ngx-backed document management (corroborated by two thread commenters, `nycsavage` and `prene1`).
- **[[concepts/hermes-non-developer-devops]]** — a self-described non-developer using Hermes to plan and implement a CI/CD pipeline, treating the agent as a teacher as well as a builder.
- **[[concepts/hermes-vibe-coding-projects]]** — an ad-hoc, conversationally-iterated 3D printer file manager (organize, preview, tag STL/3MF files), the canonical example of a "vibe coding" side project.

The common pattern across the four: Hermes acts as the **reasoning + glue layer** between a human with a concrete goal and external services (Discord, broker APIs, Paperless-ngx, a 3D printer, a file system) that the human does not want to wire up by hand. The agent loop, the skills system, and the MCP integration surface are the substrate; the human's value-add is goal selection, not infrastructure plumbing. All four use cases are anecdotal (single-thread reports, no published guides or code repos); see [[summaries/weekly-community-use-cases-june13]] for the full source transcription.

## Related Entities
- [[entities/skills-hub]] — the official skill registry; 90,881 skills as of June 10, 2026.
- [[entities/hermes-lcm]] *(sibling ingest)* — the community plugin that proved the v0.16.0 context engine slot.
- [[entities/hermes-atlas]] — community map of 100+ Hermes-related tools.
- [[entities/lobehub-trending-marketplace]] — community trending-skills meta-layer over the Hub.
- [[concepts/plugin-architecture]] — the v0.16.0 extension-point model.
- [[concepts/hermes-skills-system]] — the skills concept.
- [[concepts/context-engine-plugin-slot]] *(sibling ingest)* — the most prominent new slot.
- [[concepts/hermes-ecosystem-growth]] — the growth dynamics between February and June 2026.
- [[concepts/community-discovery-surfaces]] — the three community-maintained indexes (awesome lists, Hermes Atlas, LobeHub marketplace) plus the weekly Reddit thread.
- [[concepts/hermes-trading-automation]] — community use case: Discord-interfaced options trading bot (June 13 thread).
- [[concepts/hermes-infrastructure-automation]] — community use case: API discovery + RAG + Paperless-ngx (June 13 thread).
- [[concepts/hermes-non-developer-devops]] — community use case: non-developer CI/CD with Hermes as teacher (June 13 thread).
- [[concepts/hermes-vibe-coding-projects]] — community use case: 3D printer file manager, vibe-coded (June 13 thread).
- [[summaries/hermes-ecosystem-188k-stars-90k-skills]] — the source summary that captured the June 2026 state.
- [[summaries/weekly-community-use-cases-june13]] — the source summary that captured the four community use cases.
