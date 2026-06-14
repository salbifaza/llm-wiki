---
title: "Hermes Agent"
type: entity
tags: [agent, open-weights, multi-agent, skills, plugin, official, foundational]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent"
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f"
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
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

### Community plugin installation

- Skills: install from the [[entities/skills-hub]] via the Hub UI or the `hermes skills` CLI.
- MCP servers: register via the MCP catalog in the Web Dashboard.
- Context engine plugins: install as a Python package and register against the v0.16.0 context engine slot; see [[concepts/context-engine-plugin-slot]] for the slot interface and [[entities/hermes-lcm]] for a working example.

## Related Entities

- [[entities/skills-hub]] — the official skill registry; 90,881 skills as of June 10, 2026.
- [[entities/hermes-lcm]] *(sibling ingest)* — the community plugin that proved the v0.16.0 context engine slot.
- [[entities/hermes-atlas]] — community map of 100+ Hermes-related tools.
- [[entities/lobehub-trending-marketplace]] — community trending-skills meta-layer over the Hub.
- [[concepts/plugin-architecture]] — the v0.16.0 extension-point model.
- [[concepts/hermes-skills-system]] — the skills concept.
- [[concepts/context-engine-plugin-slot]] *(sibling ingest)* — the most prominent new slot.
- [[concepts/hermes-ecosystem-growth]] — the growth dynamics between February and June 2026.
- [[summaries/hermes-ecosystem-188k-stars-90k-skills]] — the source summary that captured the June 2026 state.
