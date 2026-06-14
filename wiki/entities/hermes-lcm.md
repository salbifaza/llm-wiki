---
title: "hermes-lcm"
type: entity
tags: [tools, plugin, community, context-engine, lcm, dag]
created: 2026-06-14
updated: 2026-06-14
sources: ["https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026", "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"]
confidence: medium
---

# hermes-lcm

## Overview

hermes-lcm is a community-published context engine plugin for Hermes Agent, released in June 2026 by GitHub user **stephenschoettler**. It replaces Hermes's default lossy summarization strategy with a **DAG-based lossless context engine** that preserves every message, tool call, and tool result; the engine prunes *graph traversal*, not the underlying data. hermes-lcm is the first major community plugin to consume the **context engine plugin slot** introduced in Hermes v0.16, demonstrating that Hermes internals can be extended without forking the core agent loop.

## Characteristics

- **Lossless by design.** The default Hermes context engine summarizes or evicts older turns and intermediate tool results to fit the model window. hermes-lcm keeps the full conversation DAG intact and prunes only the *view* the model sees.
- **DAG-based context model.** Each turn (user message, assistant message, tool call, tool result) is a node; edges encode parent/child and tool invocation relationships. Retrieval is a graph traversal that the engine can shrink under a budget without destroying the data behind the pruned view.
- **Plugin-slot consumer.** Registers as a context engine through the v0.16 plugin slot — the same slot the default summarization engine uses. No core fork required.
- **Long-running-agent friendly.** Because no intermediate tool result is discarded, an agent can re-derive prior state from the DAG, which is critical for cron jobs, infrastructure operators, and research assistants that run across many turns.

## How to Use

At the time of writing, the canonical reference is the v2026.6.5 Hermes release notes and the community coverage in *The Agent Report*. Installation and configuration steps are not yet captured in the wiki — see [[concepts/context-engine-plugin-slot]] for the slot registration pattern and follow the upstream `hermes-lcm` README for current install commands.

## Related Entities

- [[entities/hermes-agent]] *(planned — main project)*
- [[concepts/context-engine-plugin-slot]] — the v0.16 extension point hermes-lcm plugs into
- [[concepts/plugin-architecture]] *(planned — broader Hermes plugin model)*
