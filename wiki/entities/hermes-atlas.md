---
title: "Hermes Atlas"
type: entity
tags: [discovery, community, skills, marketplace, emerging]
created: 2026-06-14
updated: 2026-06-14
sources: []
confidence: medium
---

## Overview

Hermes Atlas is a community-maintained discovery surface for the Hermes
ecosystem. It indexes skills, plugins, MCP integrations, and community
products that ship for [[entities/hermes-agent]], presenting them in a
single browsable view. By June 2026 it has emerged alongside
[[entities/awesome-hermes-agent]] and [[entities/lobehub]] as one of the
three primary ways the [[concepts/hermes-ecosystem]] helps new users
find what they need without browsing the [[concepts/skills-hub]]'s
12-registry federation directly.

Hermes Atlas is positioned as more structured than an awesome-list
(free-form categories, editorial voice) and less market-driven than a
trending marketplace. Its differentiator, per the ecosystem overview, is
its atlas framing: a map of the ecosystem organized by capability
area, with each entry linking back to the upstream registry that
publishes it.

## Characteristics

- **Community-maintained** — Curated by community contributors, not
  Nous Research. Updates depend on contributor cadence rather than
  upstream registry sync.
- **Atlas framing** — Organized by capability area (e.g. "messaging,"
  "browser automation," "memory backends") rather than as a flat list
  or a chronological feed. Each capability area maps to a set of
  related skills and integrations.
- **Upstream pointer** — Every entry on Hermes Atlas links back to the
  source registry in the [[concepts/skills-hub]] that publishes it.
  Hermes Atlas does not re-host skill content; it is an index.
- **Community product coverage** — In addition to skills, the Atlas
  also lists community products built on top of
  [[entities/hermes-agent]] (e.g. [[entities/hermes-desktop]]).
- **Curation signal** — Because the Atlas is hand-curated, inclusion is
  itself a quality signal — but also a bottleneck. A skill not yet
  on the Atlas may be on the Hub and the awesome-list.

## How to Use

Browse Hermes Atlas to:

- Discover a skill for a capability area you have not searched before
  (e.g. "what's available for calendar integrations?").
- Cross-check whether a community product you have heard about (like
  [[entities/hermes-desktop]]) is on a recognized discovery surface.
- Find a curated entry point into the [[concepts/skills-hub]] when
  you are new to the ecosystem.

There is no install step for Hermes Atlas itself — it is a read-only
discovery surface. To install a skill you find there, follow its
upstream link to the source registry and use the standard `hermes skill
install <name>` path.

## Related Entities

- [[entities/awesome-hermes-agent]] — A free-form curated list
  covering similar ground.
- [[entities/lobehub]] — A trending marketplace, more market-driven
  than the Atlas.
- [[entities/hermes-agent]] — The CLI whose ecosystem the Atlas
  indexes.
- [[entities/hermes-desktop]] — A community product the Atlas
  surfaces.
- [[concepts/skills-hub]] — The underlying registry federation the
  Atlas indexes over.
- [[concepts/hermes-ecosystem]] — The wider community context.

## Sources

- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026
  ecosystem overview that named Hermes Atlas as one of the three
  emerging discovery surfaces (alongside awesome-hermes-agent and
  LobeHub).
