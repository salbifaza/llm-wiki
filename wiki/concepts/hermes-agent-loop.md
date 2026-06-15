---
title: "Hermes Agent Loop"
type: concept
tags: [agent-loop, execution, delegation, tools, v16, mcp]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The core execution loop of [[entities/hermes-agent]] — the cycle that takes a user message, routes it through context assembly and tool selection, calls the model, executes any tool calls the model requests, and produces a final response. v0.16.0 added progressive tool disclosure (MCP and plugin tools are summarized unless the model needs them), uncapped the delegation subsystem's `max_spawn_depth` (floor of 1, no ceiling), introduced supermemory session-level ingest, and added several performance improvements (compact `read_file` for token-efficient file reads, session optimization for long contexts).

## How It Works

- **Turn entry**: the user message enters the loop. Context is assembled from system prompt, recent turns, retrieved memory, and any deferred tool summaries.
- **Model call**: the model is invoked with the assembled context. The model may request one or more tool calls.
- **Progressive tool disclosure**: at context-assembly time, MCP and plugin tools are represented as summaries (name + one-line description) unless the model has been observed to need their full schemas. When the model picks a tool, its full schema is included on the next inference. This reduces prompt bloat when many MCP/plugin tools are configured.
- **Tool execution**: requested tool calls are dispatched. Some tools are local (file ops, search), some are MCP-served, some are plugin-served.
- **Response assembly**: tool results are formatted and the model is called again. The loop continues until the model produces a final response (no more tool calls) or hits a stop condition.
- **Session state**: each turn is appended to the session log. The session id, profile, and accumulated context are stored.
- **Delegation**: the loop can spawn subagent tasks via `delegate_task` (sync) or `cronjob` / `kanban_create` (async, durable). v0.16.0 removes the ceiling on `max_spawn_depth` (floor 1) so deeply nested delegation is permitted by default.
- **Supermemory session-level ingest**: at session end (or on demand), the session is ingested into supermemory for cross-session recall.

## Key Parameters

- `max_spawn_depth`: delegation depth limit. v0.16.0: floor 1, no ceiling.
- Stop conditions: configurable max turns, max tool calls, time limit.
- Context window: per-model limit; the loop compacts as needed.
- Progressive disclosure: per-tool flag; tool schemas are summarized unless the model picks them.

## When To Use

- The loop runs automatically on every user message — no manual invocation.
- Subagent delegation: the model can call `delegate_task` for parallel reasoning subtasks.
- Long-running tool calls: the loop streams output; users can interrupt with `/undo` or `/stop`.

## Risks & Pitfalls

- Unbounded delegation: removing the `max_spawn_depth` ceiling enables deeply nested subagents, which can be expensive and hard to debug. Cap with a budget per profile.
- Context bloat: even with progressive disclosure, very long sessions can exceed the model context window. Compact proactively.
- Tool failure cascades: a tool that throws may retry; configure retry limits to avoid loops.
- Supermemory ingest: at session end, the entire session is ingested — sensitive content in the chat may be retained. Mask before sharing.

## Related Concepts

- [[entities/hermes-agent]] — the agent loop is the heart of the agent.
- [[concepts/hermes-skills-system]] — skills are one type of tool.
- [[concepts/hermes-multi-agent-workflow]] — the loop's delegation subsystem powers multi-agent orchestration.
- [[concepts/hermes-undo-command]] — `/undo` rewinds the loop's turn history.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for loop changes.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (progressive tool disclosure, delegation `max_spawn_depth`, supermemory session-level ingest, performance improvements).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
- Raw transcript: `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` (Tonbi's AI Garage, agent fleet architecture).
