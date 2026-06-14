---
title: "Hermes Ecosystem"
type: concept
tags: [skills, multi-agent, community, marketplace, emerging]
created: 2026-06-14
updated: 2026-06-14
sources: ["raw/tonbi-hermes-llm-wiki-multiagent-workflow.md"]
confidence: medium
---

## Definition

The Hermes ecosystem is the community of contributors, skill authors, plugin
maintainers, and platform integrators that has grown around [[entities/hermes-agent]] since
its launch on 2026-02-25. By June 2026 the ecosystem had reached 188,781 GitHub
stars and the [[concepts/skills-hub]] listed 90,881 skills across 12 registries — a
shift from a single open-source project to a community-driven marketplace
with its own discovery surfaces, curation lists, and trusted-tap network.

## How It Works

The ecosystem is not a single product or org. It is a federation of loosely
coupled surfaces that all orbit the core Hermes Agent CLI:

- **Core repo** — [[entities/hermes-agent]] on GitHub. Source of truth for the
  CLI, profile system, MCP integrations, and skills loader.
- **Skills Hub** — See [[concepts/skills-hub]]. A federated registry of skill
  packages, currently 12 upstream registries, with a "trusted tap" allowlist
  for first-party vendors (NVIDIA, OpenAI, Anthropic, HuggingFace).
- **Discovery surfaces** — Community-maintained indexes that help users find
  skills and plugins without browsing every registry:
  [[entities/awesome-hermes-agent]] (curated awesome-list), [[entities/hermes-atlas]]
  (community atlas), and [[entities/lobehub]] (trending marketplace).
- **Plugin architecture** — See [[concepts/plugin-architecture]]. A
  context-engine slot and plugin loader that lets community packages extend
  Hermes without forking the core.

The relationship between these surfaces is one-way: the core repo defines the
plugin contract, registries publish packages that satisfy the contract, and
discovery surfaces aggregate pointers to those packages. There is no central
authority vetting every package — curation happens at the discovery-surface
layer, not the registry layer.

## Key Parameters

- **Stars** — Total GitHub stars on the core repo. As of 2026-06-14: 188,781
  (up 23,000 in ~2 weeks).
- **Skills count** — Total skills listed across all registries in the Skills
  Hub. As of 2026-06-14: 90,881. Grew from ~310 in late May 2026.
- **Registry count** — Number of distinct upstream registries the Skills Hub
  federates. Current: 12.
- **Trusted taps** — First-party sources that bypass community moderation.
  Current: NVIDIA, OpenAI, Anthropic, HuggingFace.
- **Discovery surfaces** — Number of independent community indexes. Current
  count is at least 3 (awesome-list, atlas, marketplace).

## When To Use

Reach for this concept when:

- You need to find an existing skill, plugin, or integration for a
  well-defined problem (e.g. "send a Telegram message" or "summarize a PDF")
  before writing your own.
- You are evaluating whether Hermes is mature enough to rely on for a
  production workflow — ecosystem size is a useful (if noisy) signal.
- You are documenting a new community project and want to position it within
  the wider landscape.
- You are deciding between Hermes and a competing agent framework — ecosystem
  reach is one axis of that comparison.

Do not use this page for runtime configuration — see
[[entities/hermes-agent]] for that.

## Risks & Pitfalls

- **Star counts are not adoption.** The 188K figure reflects GitHub bookmark
  activity, not active users or production deployments.
- **Skills count includes spam.** The 90,881 number is the *registry total*,
  not the count of well-maintained skills. A non-trivial fraction are
  forks, duplicates, or stub packages.
- **Registry federation has no quality floor.** Any package that satisfies
  the skill manifest can be published; moderation happens downstream at
  discovery surfaces and the trusted-tap allowlist, not at publish time.
- **Discovery surfaces duplicate each other.** The same skill often appears
  on awesome-list, atlas, and marketplace with slightly different metadata.
  Treat discovery surfaces as alternative views, not independent sources of
  truth.
- **Ecosystem momentum ≠ framework stability.** Rapid growth (Dealroom's
  "fastest-growing open-source agent framework of 2026") is a directional
  signal, not a quality guarantee.

## Related Concepts

- [[concepts/skills-hub]] — The registry federation layer.
- [[concepts/plugin-architecture]] — The technical contract that lets
  community packages extend Hermes.
- [[entities/hermes-agent]] — The core CLI that anchors the ecosystem.
- [[entities/hermes-desktop]] — A community product that sits on top of
  the core CLI.
- [[entities/hermes-atlas]] — One of the discovery surfaces.

## Sources

- `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` — Tonbi's AI Garage
  transcript (2026-06-08) covering the multi-agent LLM wiki maintenance
  workflow, which exercises the skills marketplace and Skills Hub.
- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026
  ecosystem metrics: 188,781 stars, 90,881 skills, 12 registries, Dealroom
  designation, and the emergence of awesome-hermes-agent, Hermes Atlas, and
  LobeHub discovery surfaces.
