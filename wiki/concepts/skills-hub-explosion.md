---
title: "Skills Hub Explosion — From 310 to 90,881 Skills"
type: concept
tags: [skills, growth, registry, ecosystem, milestones, curation]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f"
confidence: high
---

# Skills Hub Explosion — From 310 to 90,881 Skills

## Definition

The **Skills Hub explosion** is the roughly 290x growth of the official
[[entities/skills-hub]] between late May 2026 and June 10, 2026: from
~310 listed skills to **90,881 skills across 12 upstream registries** in
approximately two weeks. The phenomenon is the headline community-output
metric of the [[concepts/hermes-ecosystem-growth|mid-2026 ecosystem
growth]] story, and the clearest signal that the [[entities/hermes-agent]]
project is transitioning from a popular open-source repo to a platform
with its own marketplace economy. The explosion is enabled by the
[[concepts/plugin-architecture]]'s low friction for community contribution
and is sustained by an in-Hermes **Curator** that grades, prunes, and
consolidates the catalog so 90,881 listings remain navigable.

## How It Works

The explosion is not a single event. It is the compounded output of
several overlapping mechanisms, none of which is unique to Hermes on its
own but whose combination at this scale and velocity is.

**1. Registry federation.** The Hub is not a single database; it is a
federation of 12 upstream registries, each publishing skills that satisfy
the Hermes skill manifest. The federation model means growth in any
upstream registry is automatically picked up by the Hub's twice-daily
auto-refresh — the Hub itself does not have to onboard new skills
manually.

**2. Trusted-tap allowlist.** Skills from a small set of default trusted
registries (as of v0.16.0: **OpenAI**, **Anthropic**, **HuggingFace**,
and **NVIDIA/skills**) are auto-included in the Hub without manual
review. This fast-tracks content from the largest first-party vendors
and removes a major moderation bottleneck.

**3. In-Hermes Curator.** The Curator is the in-Hermes process that
grades, prunes, and consolidates the Hub catalog. v0.16.0 extended the
Curator's reach to built-in skills (the release's "leaner default
skills" framing is the visible result). Without the Curator, 90,881
listings would degrade into noise; with it, the catalog remains the
load-bearing infrastructure for the [[concepts/hermes-skills-system]]
as a whole.

**4. Self-evolution contribution.** `hermes-agent-self-evolution` (DSPy +
GEPA) lets the agent author its own skills from session history. The
Medium article cites TokenMix benchmarks showing that an agent carrying
20+ self-created skills achieves roughly 40% reductions in tokens and
wall-clock time on similar future tasks. The speedup is domain-specific;
cross-domain transfer remains an open problem.

**5. Lower barrier to community contribution.** v0.15.2 (June 2, 2026)
shipped [[entities/hermes-desktop]], turning the "configure CLI, paste
API keys" on-ramp into a "download, click, chat" on-ramp. A larger and
less-technical user base produces more skills, more quickly, at a lower
quality floor (the Curator absorbs the worst of that).

## Key Parameters

- **Hub size at the snapshot date** — 90,881 skills across 12 upstream
  registries, dated 2026-06-10. The number is the **registry total**,
  not "unique skills the Curator has actively blessed."
- **Growth ratio** — ~290x in ~2 weeks (from ~310 in late May 2026).
  Treat the ratio as directional, not as an annualised rate; the
  growth is not yet in steady state.
- **Registry count** — 12 federated upstream registries. Adding a
  registry is a one-time config change; the Hub auto-syncs thereafter.
- **Refresh cadence** — twice daily (every ~12 hours). Affects how
  quickly new skills appear and how quickly bad skills disappear.
- **Trusted-tap composition** — OpenAI, Anthropic, HuggingFace, and
  NVIDIA/skills as of v0.16.0. A new trusted tap is a meaningful vote of
  confidence in that upstream's curation.
- **Curator grading criteria** — internal to Hermes. Externally, the
  proxy is the rate at which skills appear and disappear from the Hub.
- **Self-evolution eligibility** — built-in skills are protected from
  self-modification by default; optional and user-authored skills can
  be self-modified.

## When To Use

Reach for this concept when:

- Evaluating whether to invest in the Hermes ecosystem as a
  contributor, integrator, or customer. The 290x growth signal is the
  strongest public argument for Hermes as a leading open-source agent
  framework in 2026.
- Writing or reviewing a competitive comparison between Hermes and other
  agent frameworks. The Skills Hub size and growth rate are the most
  defensible single metrics for "ecosystem reach."
- Planning a product launch on top of Hermes — knowing that the
  discoverability surface area grew this fast tells you which surfaces
  to target for distribution.
- Explaining *why* the curator and the trusted-tap allowlist are load-
  bearing rather than nice-to-have. Without them, 90,881 listings is a
  liability, not an asset.

It is **not** the right lens for:

- Day-to-day development on a specific skill — use
  [[concepts/hermes-skills-system]] or the [[entities/skills-hub]] page.
- Comparing the Desktop, TUI, or Web Dashboard UIs — those are covered
  by the interfaces-comparison synthesis.
- Reasoning about a specific community discovery surface — see
  [[concepts/community-discovery-surfaces]].

## Risks & Pitfalls

- **Snapshot dates are a moving target.** The headline number
  (90,881 skills) is accurate as of 2026-06-10. By the time you read
  this, the figure will be different. Dated citations matter; re-verify
  before quoting.
- **The 90,881 count includes spam, forks, and stubs.** Treat the
  number as a denominator for adoption, not a measure of quality. The
  Curator mitigates this but does not eliminate it.
- **Growth ratio is not an annualised rate.** 290x in two weeks is
  not a steady-state. The next two weeks may see the Hub grow by
  20%, or plateau, or shrink if upstream registries are pruned.
- **Curator is load-bearing.** Disabling or bypassing the Curator
  would degrade retrieval quality fast. Treat the Curator's work as
  essential, not optional.
- **Trusted-tap status is a fast-track, not a security verdict.**
  Skills from a trusted registry are pre-cleared for inclusion; they
  are not audited at the level a security team would expect. Treat
  trusted-tap status as a curation speedup, not a security guarantee.
- **Self-evolution speedup is domain-specific.** A skill that
  summarises GitHub PRs does not transfer to planning database
  migrations. The 40% efficiency claim is within-domain.

## Related Concepts

- [[concepts/hermes-ecosystem-growth]] — the wider growth dynamics
  the explosion is part of.
- [[concepts/hermes-skills-system]] — what a skill is, the lifecycle,
  the Curator, the trusted-tap model.
- [[concepts/plugin-architecture]] — the v0.16.0 extension points
  that made the explosion possible.
- [[concepts/community-discovery-surfaces]] — the three community
  discovery layers (awesome lists, Atlas, LobeHub) that emerged to
  navigate the 90K+ skills.
- [[entities/skills-hub]] — the registry whose size is the headline
  metric.
- [[entities/hermes-agent]] — the project whose growth the explosion
  tracks.

## Sources

- [[summaries/the-agent-report-188k-stars-90k-skills]] — the primary
  source summary for the 310 → 90,881 phenomenon and the wider
  ecosystem context.
- [[summaries/medium-tentenco-hermes-desktop-overview]] — the
  Medium / Ewan Mak source summary for the closed learning loop, the
  OpenClaw migration path, and the Desktop UX context.
- *The Agent Report* — "Hermes Agent: 188K GitHub Stars & 90K+ Skills
  Hub" (June 10, 2026). Primary source for the 310 → 90,881 figure,
  the 12-registry federation, the trusted-tap allowlist, the Curator,
  the twice-daily refresh cadence, and the broader ecosystem context.
- Ewan Mak, Medium — "Hermes Agent Desktop App: Everything You Need
  to Know" (June 6, 2026). Corroborates the 90K+ skill figure and
  adds the self-evolution / 40%-efficiency-benchmark context.
