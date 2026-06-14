---
title: "Skills Hub"
type: concept
tags: [skills, registry, marketplace, plugins, integration]
created: 2026-06-14
updated: 2026-06-14
sources: ["raw/tonbi-hermes-llm-wiki-multiagent-workflow.md"]
confidence: high
---

## Definition

The Skills Hub is the federated registry layer of the Hermes ecosystem. It
indexes, deduplicates, and serves skill packages published across 12 upstream
registries, exposing a single namespace to the Hermes CLI. As of 2026-06-14
it lists 90,881 skills — a roughly 290x increase from ~310 in late May 2026 —
making it the largest single piece of community infrastructure in the
[[concepts/hermes-ecosystem]].

## How It Works

The Skills Hub is not a single database. It is a federation:

1. **Upstream registries** — Independent repos or package indexes that
   publish skills satisfying the Hermes skill manifest. There are currently
   12 federated registries, ranging from first-party vendor indexes
   (NVIDIA, OpenAI, Anthropic, HuggingFace) to community-maintained lists.
2. **Trusted taps** — A small allowlist of first-party sources whose
   contents are surfaced with higher trust. Current trusted taps: NVIDIA,
   OpenAI, Anthropic, HuggingFace. Skills from these sources are not
   community-moderated.
3. **Indexing and dedup** — The Hub periodically pulls from each upstream
   registry, normalises the skill manifest, and deduplicates by skill name
   and content hash. This is why a 90,881 listing is "the registry total,"
   not "90K unique skills."
4. **CLI integration** — The Hermes CLI queries the Hub by name (`hermes
   skill install <name>`), pulls the resolved package, and registers it
   in the user's profile. The CLI treats the Hub as read-only — publishing
   happens upstream at the registries.

## Key Parameters

- **Skill count** — Total skills across all federated registries. 90,881
  (2026-06-14). Up from ~310 in late May 2026.
- **Registry count** — Number of federated upstream registries. Currently
  12.
- **Trusted taps** — Set of first-party sources that bypass community
  moderation. Currently: NVIDIA, OpenAI, Anthropic, HuggingFace.
- **Manifest version** — The skill manifest schema the Hub understands.
  Skills on older manifests are still indexed but may not be installable
  by current CLI versions.
- **Pull interval** — How often the Hub re-syncs from each upstream.
  Per-registry; not publicly documented.

## When To Use

Reach for the Skills Hub when:

- You are about to write a new skill and want to confirm nobody else has
  already published one that does the same thing.
- You want a quick install path for a well-known capability (e.g.
  "summarize a YouTube video") without wiring up a custom plugin.
- You are evaluating vendor integrations — the trusted-tap list is the
  fastest way to confirm whether a major lab has a first-party skill.
- You are curating a community discovery surface (see
  [[entities/awesome-hermes-agent]]) and need to filter the registry by
  quality or maintenance signal.

## Risks & Pitfalls

- **90,881 is the count of listed skills, not maintained skills.** Treat the
  number as a denominator for adoption, not a measure of quality.
- **Trusted-tap skills still go through the same install path** as
  community skills. There is no separate security boundary; the tap is
  a curation signal, not a sandbox.
- **Manifest drift** — A skill published against an older manifest can
  install but fail at runtime if the CLI has moved on. Pin a manifest
  version when authoring for the Hub.
- **No central moderation** — Publishing requires no review. Spam,
  duplicate, and abandoned packages are common. Always read the source.
- **Upstream registries can disappear.** A skill listed today may become
  uninstallable tomorrow if its source registry goes offline. Mirror
  critical skills in your own registry if you depend on them.

## Related Concepts

- [[concepts/hermes-ecosystem]] — The wider community context the Hub
  serves.
- [[concepts/plugin-architecture]] — The technical contract skills must
  satisfy to be installable.
- [[entities/hermes-agent]] — The CLI that consumes Hub listings.
- [[entities/awesome-hermes-agent]] — A community curation surface over
  the Hub.

## Sources

- `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` — Tonbi's AI Garage
  transcript (2026-06-08) describing the LLM wiki maintenance workflow that
  uses Hub-published skills.
- Item `hermes-ecosystem-188k-stars-90k-skills` (vault) — June 2026
  metrics on Skills Hub size, registry count, and trusted-tap list.
