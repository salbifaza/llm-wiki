---
title: "Hermes LCM Plugin — Lossless Context Management via DAG Engine"
type: summary
tags: [summary, community, context-engine, plugin, v16]
created: 2026-06-14
updated: 2026-06-14
sources: ["https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026", "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"]
confidence: medium
---

# Hermes LCM Plugin — Lossless Context Management via DAG Engine

## Key Points

- **What shipped.** Community member *stephenschoettler* published **hermes-lcm**, a context engine plugin for Hermes Agent, in June 2026.
- **What it replaces.** Hermes's default lossy summarization strategy — which discards intermediate tool results and older messages — is replaced by a **DAG-based context engine**.
- **Lossless property.** Every message, tool call, and tool result is preserved. The engine prunes the *graph traversal* presented to the model, not the underlying data.
- **Architectural significance.** hermes-lcm is the first major community plugin to consume the **context engine plugin slot** introduced in Hermes v0.16, proving that Hermes internals can be extended without forking the core agent loop.
- **Why it matters operationally.** Long-running agents (cron jobs, infrastructure operators, research assistants) benefit the most, because previously discarded tool results can no longer be lost mid-session.

## Relevant Concepts

- [[concepts/context-engine-plugin-slot]] — the v0.16 extension point the plugin registers against
- [[concepts/plugin-architecture]] *(planned)* — broader Hermes plugin model
- [[entities/hermes-lcm]] — the plugin itself

## Source Metadata

- **Type:** community
- **Author / publisher:** stephenschoettler (community); covered by *The Agent Report*
- **Date:** 2026-06
- **Primary URL:** https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026
- **Secondary URL:** https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5
