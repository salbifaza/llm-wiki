---
title: "LobeHub"
type: entity
tags: [marketplace, trending, community, skills, emerging]
created: 2026-06-14
updated: 2026-06-14
sources: []
confidence: medium
---

## Overview

LobeHub is a third-party trending marketplace that surfaces
community-built skills and plugins for [[entities/hermes-agent]]. By
June 2026 it has become one of the three primary discovery surfaces
for the [[concepts/hermes-ecosystem]], alongside
[[entities/awesome-hermes-agent]] (editorial, awesome-list style) and
[[entities/hermes-atlas]] (capability-area atlas style). Its
differentiator is its market framing: a feed-driven view of what is
trending, with install counts, ratings, and recency signals.

LobeHub is a third-party product and is not affiliated with Nous
Research. It indexes skills published to the [[concepts/skills-hub]]
and adds a layer of community signal on top.

## Characteristics

- **Trending-first presentation** — The default view is a feed of
  recently popular skills, ranked by install velocity, ratings, or
  some combination thereof. This contrasts with the editorial
  category layout of [[entities/awesome-hermes-agent]] and the
  capability-area layout of [[entities/hermes-atlas]].
- **Install signal** — Each listing surfaces install count, recent
  installs, and (typically) a star/rating display. These signals are
  aggregate metrics, not quality guarantees.
- **Marketplace framing** — A product/consumer framing rather than
  a documentation framing. Listings often include screenshots,
  pricing notes (when applicable), and "related" recommendations.
- **Third-party** — Operated outside the Hermes project. Inclusion
  is automatic (any skill satisfying the manifest can be indexed);
  removal requires contacting the marketplace operator.
- **Cross-ecosystem coverage** — Although the ecosystem overview
  names LobeHub in the context of Hermes skills, marketplaces of
  this kind typically cover multiple agent frameworks. Treat the
  Hermes-specific subset as the relevant slice.

## How to Use

Browse LobeHub to:

- **Discover** what is currently popular in the [[concepts/skills-hub]]
  without subscribing to the registries yourself.
- **Evaluate** community signal for a skill you are considering —
  install count and recency are weak-but-useful proxies for whether
  the skill actually works.
- **Compare** alternative skills for the same capability, since
  the marketplace layout surfaces them side by side.

To install a skill you find on LobeHub, follow its link to the
[[concepts/skills-hub]] or upstream registry, then use the standard
`hermes skill install <name>` path. LobeHub itself does not provide
an install path that bypasses the Hub.

## Risks

- **Trending ≠ quality.** A skill can trend because of marketing
  effort, not because it works well. Read the source before
  installing.
- **Counts are not auditable.** Install counts are self-reported by
  the marketplace; they are a community signal, not a verified
  number.
- **Removal is slow.** A skill that becomes abandoned or broken
  will continue to show in the marketplace until the operator
  removes it. Cross-check against the awesome list and the Atlas
  for editorial judgment.

## Related Entities

- [[entities/awesome-hermes-agent]] — Editorial curated list.
- [[entities/hermes-atlas]] — Capability-area atlas.
- [[entities/hermes-agent]] — The CLI whose skills the marketplace
  indexes.
- [[concepts/skills-hub]] — The underlying registry federation.
- [[concepts/hermes-ecosystem]] — The wider community context.

## Sources

- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026
  ecosystem overview that named LobeHub as one of the three emerging
  discovery surfaces alongside awesome-hermes-agent and Hermes
  Atlas.
