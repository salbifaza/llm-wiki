---
title: "Community Discovery Surfaces for Hermes"
type: concept
tags: [discovery, awesome-lists, community, atlas, marketplace, lobehub, curation]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
confidence: high
---

# Community Discovery Surfaces for Hermes

## Definition

The **community discovery surfaces** are the three independent
community-maintained indexes that emerged in mid-2026 to help users
navigate the [[concepts/hermes-ecosystem|Hermes ecosystem]] without
browsing the [[entities/skills-hub]]'s 12-registry federation directly.
They are the [[entities/awesome-hermes-agent]] curated awesome lists,
the [[entities/hermes-atlas]] community atlas, and the
[[entities/lobehub-trending-marketplace]]. Each surface has a different
presentation model (editorial categories, capability-area map, trending
feed) but all three solve the same upstream problem: the
[[concepts/skills-hub-explosion|310 → 90,881 skills explosion]] made the
Hub's catalog too large to browse by hand, so the community built
navigational layers on top. The surfaces are complementary rather than
competing — they overlap in scope but diverge in curation model and
update cadence.

## How It Works

Each surface is a different answer to the question "given 90,881
skills, how do I find the one I need?" The three answers are:

**1. Awesome lists (`SamurAIGPT/awesome-hermes-agent`,
`0xNyk/awesome-hermes-agent`).** A free-form, community-curated
Markdown list of skills, plugins, MCP integrations, profiles, and
community products built on top of [[entities/hermes-agent]]. Following
the long-running `sindresorhus/awesome` convention, entries are added
by community PR and gated by list maintainers against quality,
maintenance, and naming-convention criteria. The format is familiar to
anyone who has used `awesome-python` or `awesome-rust`, which lowers
the on-ramp for new contributors.

**2. Hermes Atlas (`ksimback/hermes-ecosystem`, served at
`hermesatlas.com`).** A community-maintained atlas — a map of the
[[concepts/hermes-ecosystem]] organised by capability area (messaging,
browser automation, memory backends, etc.) rather than as a flat list
or a chronological feed. Each capability area maps to a set of related
skills and integrations, and each entry links back to the upstream
registry that publishes it. The Atlas also indexes community products
beyond skills — e.g. [[entities/hermes-desktop]] appears as a
discoverable entry. The Atlas uses live GitHub data and an AI-powered
search to keep itself current.

**3. LobeHub trending skills marketplace
(`lobehub.com/skills/aradotso-trending-skills-awesome-hermes-agent`).**
A daily-updated, community-maintained trending feed of Hermes skills
maintained under the `aradotso-trending-skills-awesome-hermes-agent`
namespace on LobeHub. Each listing surfaces trigger phrases and usage
examples so users know how to invoke the skill in conversation; ranking
is by recent activity (the exact signal is not publicly specified).
The marketplace is a **meta-layer over the official
[[entities/skills-hub]]**, not a registry in its own right — clicking
through a listing routes the user to the Hub entry or the upstream
registry for installation.

The three surfaces are not the only discovery paths. The official
[[entities/skills-hub]] itself has a search and browse UI, and the
Hub's own catalog page is the first stop for many users. The community
surfaces are best understood as **alternatives to the Hub's native
discovery**, not as replacements for it.

## Key Parameters

- **Surface count** — three named community projects met the
  recognisable-surface threshold by June 2026 (two awesome-list
  projects + Hermes Atlas). LobeHub is the fourth, with a different
  presentation model.
- **Update cadence** — awesome lists: sporadic, on PR cadence. Hermes
  Atlas: live GitHub data + AI search index. LobeHub: daily.
- **Scope of entries** — awesome lists cover skills, plugins, MCP
  integrations, profiles, community products, and tutorials. Hermes
  Atlas covers skills and community products organised by capability
  area. LobeHub covers skills only, with a trending-first ranking.
- **Curation model** — awesome lists: editorial PR review by list
  maintainers. Hermes Atlas: hand-curated by the Atlas maintainers,
  with an inclusion-is-a-quality-signal dynamic. LobeHub: aggregative
  — any skill satisfying the manifest can be indexed; removal requires
  contacting the marketplace operator.
- **Installation path** — none of the three surfaces re-hosts skill
  content. They are indexes; clicking through routes the user to the
  [[entities/skills-hub]] or upstream registry for installation via
  the standard `hermes skill install <name>` path.
- **Trust signal** — presence on an awesome list or in the Atlas is
  itself a quality signal, but the strongest trust signal is the
  upstream [[entities/skills-hub]] trusted-tap status (OpenAI,
  Anthropic, HuggingFace, NVIDIA/skills as of v0.16.0).

## When To Use

- **Browse the awesome list** when you are looking for a skill or
  integration in a familiar editorial format and want the breadth of
  skills + plugins + tutorials + community products in one place. Best
  for a first reconnaissance pass.
- **Use Hermes Atlas** when you know the *capability area* you need
  (e.g. "calendar integrations", "browser automation") but not the
  specific skill. Best for capability-driven search.
- **Use LobeHub** when you want to see what is **trending** — recent
  installs, recent activity, recent community signal. Best for
  "what's hot this week" and for finding skills with good trigger
  phrases and usage examples.
- **Go to the [[entities/skills-hub]]** when you know the specific
  skill name, or when you need the most authoritative metadata (Hub
  exposes the full skill frontmatter and audit history).

In practice the three surfaces are used in combination rather than as
alternatives. A typical flow is: discover a skill on the awesome list →
check whether it is trending on LobeHub → install it from the Hub after
reading the upstream source.

## Risks & Pitfalls

- **Fragmentation.** The same skill often appears on all three
  surfaces with slightly different metadata. Treat them as alternative
  views, not independent sources of truth. When in doubt, defer to the
  [[entities/skills-hub]] for authoritative metadata.
- **Stale lists.** Awesome lists are updated on PR cadence; a list
  that was comprehensive in March may be stale by June. Cross-check
  against the Hub for the most up-to-date skill existence.
- **Trending ≠ quality.** A skill can trend on LobeHub because of
  marketing effort, not because it works well. Read the source before
  installing.
- **Inclusion-as-bottleneck.** Because Atlas and the awesome list are
  hand-curated, a skill not yet on those surfaces may still be on the
  Hub. Do not use the surfaces' silence as a negative signal.
- **Counts are not auditable.** LobeHub's install counts and Atlas
  traffic rankings are self-reported; they are community signals, not
  verified metrics.
- **Removal is slow.** A skill that becomes abandoned or broken will
  continue to appear on the surfaces until the operators remove it.
  Cross-check against the upstream [[entities/skills-hub]] audit
  history before relying on a skill.
- **Discovery surfaces can hide signal-to-noise problems in the Hub.**
  If the surfaces point to a skill, the user is more likely to
  install it without reading the source — this is a feature for
  adoption but a risk for security.

## Related Concepts

- [[concepts/hermes-ecosystem]] — the wider community context the
  three surfaces serve.
- [[concepts/skills-hub-explosion]] — the 310 → 90,881 phenomenon
  that motivated the three surfaces in the first place.
- [[concepts/hermes-skills-system]] — the skills system the surfaces
  index.
- [[concepts/plugin-architecture]] — the extension-point model that
  gives the surfaces something to index.
- [[entities/awesome-hermes-agent]] — the editorial curation surface.
- [[entities/hermes-atlas]] — the capability-area atlas surface.
- [[entities/lobehub-trending-marketplace]] — the trending feed
  surface.
- [[entities/skills-hub]] — the canonical registry the three surfaces
  meta-layer over.

## Sources

- [[summaries/the-agent-report-188k-stars-90k-skills]] — the primary
  source summary that names the three community-maintained discovery
  surfaces alongside the official [[entities/skills-hub]] and
  characterises each one's update cadence, scope, and curation
  model.
- *The Agent Report* — "Hermes Agent: 188K GitHub Stars & 90K+ Skills
  Hub" (June 10, 2026). The primary source naming the three
  community-maintained discovery surfaces alongside the official
  [[entities/skills-hub]] and characterising each one's update
  cadence, scope, and curation model.
