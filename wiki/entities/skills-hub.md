---
title: "Hermes Skills Hub"
type: entity
tags: [skills, v16, registry, community, official]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://hermes-agent.nousresearch.com/docs/skills/"
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

# Hermes Skills Hub

## Overview

The **Hermes Skills Hub** is the official, Nous-Research-maintained registry of Hermes Agent skills, served at `hermes-agent.nousresearch.com/docs/skills/`. It is the central catalog where community-authored, team-authored, and self-evolved skills are aggregated, graded, pruned, and exposed for retrieval. As of June 10, 2026, the Hub indexed **90,881 skills across 12 upstream registries**, with new content auto-refreshed **twice daily** and a built-in **Curator** continuously grading, pruning, and consolidating the catalog. The Hub is the highest-velocity surface in the Hermes ecosystem — its size grew from roughly 310 skills in late May to 90,881 by mid-June 2026, a 290x increase in about two weeks.

## Characteristics

- **Operator:** Nous Research, the same team that maintains the core Hermes Agent framework. The Hub is the official discovery surface, not a community fork.
- **URL:** `hermes-agent.nousresearch.com/docs/skills/`
- **Catalog size (June 10, 2026):** 90,881 skills across 12 upstream registries.
- **Refresh cadence:** twice daily (every ~12 hours).
- **Trusted taps (default set, as of v0.16.0):** OpenAI, Anthropic, HuggingFace, and **NVIDIA/skills** (added in v0.16.0). Skills from a trusted tap are auto-included in the Hub; skills from a non-trusted tap go through stricter Curator review.
- **Curator:** an in-Hermes process that grades, prunes, and consolidates the catalog. v0.16.0 extended the Curator's reach to built-in skills (the release's "leaner default skills" framing is the visible result).
- **Skill format:** Markdown file with structured frontmatter; the frontmatter schema is the most-stable part of the system and is maintained in the upstream repo. Skills may also include supporting code.
- **Distribution model:** upstream registries → Hub → agent retrieval. Distribution is bidirectional: skills can be authored and pushed upstream from inside Hermes (via self-evolution).
- **Trust model:** the trust signal for a skill is the union of (a) the source registry's trust level and (b) the skill's own audit history (which version came from which registry at which timestamp).
- **Discoverability:** the Hub itself is one of several discoverability surfaces in the ecosystem; community projects like the [[entities/lobehub-trending-marketplace]] and [[entities/hermes-atlas]] index into it.

## How to Use

The Hub is the source of truth for available skills; the exact steps to install or invoke a skill evolve with the Hub's UI and CLI, so always cross-check against the Hub's current docs. The general patterns are:

### As a skill user

1. Open the Hub at `hermes-agent.nousresearch.com/docs/skills/`.
2. Search or browse for a skill that matches your task. The Hub exposes the skill's frontmatter (name, description, trigger phrases, source registry, trust status) so you can evaluate it before invoking.
3. Pin the skill to your Hermes instance. The Hub's UI exposes a "pin" or "install" action; the CLI exposes a `hermes skills add <name>` equivalent. Confirm the exact command against the current Hub docs.
4. In a conversation, phrase your request using a trigger phrase from the skill's frontmatter. Retrieval is more reliable when you match the trigger phrases the author wrote.

### As a skill author

1. Draft the skill as a Markdown file with the upstream frontmatter schema.
2. Test the skill locally with the agent.
3. Push the skill to one of the 12 upstream registries (a trusted-tap registry is recommended for fastest onboarding; a non-trusted tap will be reviewed by the Curator before Hub inclusion).
4. Wait for the next twice-daily refresh; the skill will appear in the Hub if/when the Curator accepts it.

### As a plugin author integrating with the Hub

- The Hub exposes its catalog as a structured feed; community tools like [[entities/lobehub-trending-marketplace]] index it.
- For deeper integration, treat the Hub's retrieval layer as a black box and rely on the agent to call into it; the Hub is not a public API for direct skill execution by third-party code.

## Related Entities

- [[entities/hermes-agent]] — the project this Hub serves.
- [[entities/lobehub-trending-marketplace]] — a community meta-layer that surfaces trending skills from the Hub with trigger phrases and usage examples.
- [[entities/hermes-atlas]] — a community map of 100+ Hermes tools (including skill authoring tooling) with live GitHub data.
- [[concepts/hermes-skills-system]] — the broader concept page (skill format, lifecycle, Curator, trusted taps, self-evolution).
- [[concepts/plugin-architecture]] — the broader v0.16.0 extension-point model of which the Hub is the largest surface.
