---
title: "Hermes Skills System"
type: concept
tags: [skills, curation, packaging, skills-hub, v16, environments]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The Skills System is the extensibility layer of [[entities/hermes-agent]]: a curated hub of named "skills" (reusable instruction/tool bundles) plus a tap system for pulling skills from trusted upstream sources. v0.16.0 added `NVIDIA/skills` to the default trusted taps, introduced an `environments:` relevance gate that hides context-specific skills from the index when the context does not match, and gave the curator a usage-tracking hook to prune unused built-in skills. Bundled vs optional vs user-created distinctions are now first-class in the picker.

## How It Works

- **Skills hub**: a central catalog of available skills with metadata (name, description, tags, platforms, environments, version).
- **Trusted taps**: external skill sources the user has authorized. Default trusted taps in v0.16.0: OpenAI, Anthropic, HuggingFace, **NVIDIA/skills**.
- **Frontmatter schema** (per skill):
  - `platforms:` — surfaces the skill runs on (desktop, tui, cli, web, messaging)
  - `environments:` — relevance gate; skill only appears in the picker when the running context matches (e.g. `kanban`, `docker`, `s6`)
  - `metadata:` — author, version, repository URL
  - `tags:` — discoverability tags
- **Bundled → Optional**: niche skills no longer ship as default-bundled; they are moved to the optional catalog. Examples: Baoyu set, dspy, subagent-driven-development, minecraft-modpack-server, pokemon-player, hermes-s6-container-supervision.
- **Consolidation**: redundant skills were folded — `webhook-subscriptions` + `native-mcp` merged into the main `hermes-agent` skill.
- **Removal**: dead/duplicate skills dropped entirely (spotify → plugin, linear → `hermes mcp install linear`).
- **`skills.sh.json` sidecar**: real category labels (replacing derived/inferred categories).
- **Curator pruning**: usage is tracked per built-in skill; the curator can safely remove ones with no installs over a window.
- **Skill auto-update**: skills from taps can be auto-updated; built-in skills update on Hermes release.

## Key Parameters

- `environments:` field (per skill): gates picker visibility to specific contexts.
- Default trusted taps: `openai`, `anthropic`, `huggingface`, `nvidia` (added in v0.16.0).
- Curator: a profile that audits skill usage and prunes unused built-ins.
- Install command: `hermes skills install <skill-name>` (for optional skills).

## When To Use

- Default: the leaner set is automatic — no action needed for typical users.
- To install an optional skill: `hermes skills install <name>`.
- As a curator: check usage stats before pruning; review category labels in `skills.sh.json`.
- To add a trusted tap: configure the tap URL via the desktop Skill Manager or `hermes config`.

## Risks & Pitfalls

- Removal breaks dependencies: workflows relying on `spotify` (now a plugin) or `linear` (now MCP-install) need migration steps.
- `environments:` gate can confuse users: a skill visible in a Docker context may not appear in a non-Docker context — disambiguate by `hermes skills list --env <env>`.
- Auto-update churn: tap-sourced skills can update mid-session; pin versions for reproducible workflows.
- Pruning risk: curator pruning can remove a built-in skill that a power user depends on — surface a deprecation notice before removal.

## Related Concepts

- [[concepts/hermes-skills-system|leaner default skills]] — the v0.16.0 curation outcome that shipped from this system.
- [[entities/hermes-agent]] — skills are how Hermes is extended.
- [[entities/hermes-desktop-app]] — Skill Manager UI lives in the desktop app.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for the system changes.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (leaner default skills, NVIDIA/skills tap, environments relevance gate, curator pruning, removed/consolidated/moved skills).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
