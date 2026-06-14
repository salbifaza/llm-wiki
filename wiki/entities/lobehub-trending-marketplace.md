---
title: "LobeHub Hermes Trending Skills Marketplace"
type: entity
tags: [community, marketplace, skills, discovery, emerging]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
confidence: medium
---

# LobeHub Hermes Trending Skills Marketplace

## Overview

The **LobeHub Hermes Trending Skills Marketplace** is a community-maintained, daily-updated trending feed of Hermes Agent skills, served at `lobehub.com/skills/aradotso-trending-skills-awesome-hermes-agent`. It is a **meta-layer over the official [[entities/skills-hub]]**: where the Hub is the canonical, Curator-maintained catalog of 90,881+ skills across 12 registries, LobeHub's marketplace surfaces a daily-updated ranking of the skills that are gaining attention, along with their trigger phrases and usage examples. The marketplace is one of the recognisable community discoverability surfaces that have emerged in the Hermes ecosystem in mid-2026, alongside the official Hub, [[entities/hermes-atlas]] (tool maps), and the awesome-list projects.

## Characteristics

- **URL:** `lobehub.com/skills/aradotso-trending-skills-awesome-hermes-agent`
- **Operator:** community (maintained under the `aradotso-trending-skills-awesome-hermes-agent` namespace on LobeHub). It is a third-party project; treat it as a community signal, not an official Hermes product.
- **Scope:** surfaces **trending skills** from the Hermes ecosystem — i.e., a dynamic subset of the official [[entities/skills-hub]] catalog, plus (likely) skills from upstream registries that haven't yet been Hub-indexed.
- **Update cadence:** daily, per the Agent Report. The marketplace is a trending feed, not a static list.
- **Surface features:**
  - Trigger phrases for each skill (so users know how to invoke them in conversation).
  - Usage examples for each skill.
  - Ranking by recent activity, downloads, or community engagement (the exact signal isn't specified in the source article).
- **Relationship to other surfaces:**
  - **Built on top of** the official [[entities/skills-hub]] — the marketplace is a discovery layer, not a registry.
  - **Distinct from** the awesome-list projects (`SamurAIGPT/awesome-hermes-agent`, `0xNyk/awesome-hermes-agent`), which are human-curated Markdown lists of skills, plugins, tools, and integrations.
  - **Distinct from** [[entities/hermes-atlas]], which maps **tools** (full projects) rather than skills.
  - **Distinct from** the Hub's own discovery UI, which is catalog-oriented; LobeHub is trend-oriented.

## How to Use

The exact UI evolves with the project, so always cross-check against the live URL. The general pattern is:

1. Open `lobehub.com/skills/aradotso-trending-skills-awesome-hermes-agent` in a browser.
2. Browse the trending feed — skills are ranked by recent activity.
3. For each skill, read the trigger phrases and usage examples to understand when and how to invoke it.
4. Click through to the skill's canonical source (likely the Hub entry or the upstream registry) to install it. The marketplace is a discovery layer; installation happens via the Hub or the upstream registry.

For contributors:
- LobeHub's marketplace is community-maintained; the exact contribution mechanism is not specified in the source article. Cross-check the live site for current instructions.
- The marketplace aggregates from public data, so contributions are usually about adding skills to upstream registries and letting LobeHub's indexer pick them up.

## Related Entities

- [[entities/skills-hub]] — the canonical registry LobeHub indexes; the marketplace is a meta-layer over it.
- [[entities/hermes-atlas]] — complementary discoverability surface (maps tools, not skills).
- [[entities/hermes-agent]] — the project whose skills the marketplace surfaces.
- [[concepts/hermes-skills-system]] — the broader skills-system concept.
- [[concepts/hermes-ecosystem-growth]] — LobeHub is one of the recognisable community discoverability surfaces in the mid-2026 growth story.
