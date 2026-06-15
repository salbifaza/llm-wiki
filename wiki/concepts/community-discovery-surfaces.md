---
title: "Community Discovery Surfaces for Hermes"
type: concept
tags: [discovery, awesome-lists, community, atlas, marketplace, lobehub, reddit, curation]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: high
---

# Community Discovery Surfaces for Hermes

## Definition

The **community discovery surfaces** are the independent
community-maintained indexes and recurring threads that emerged in
mid-2026 to help users navigate the [[concepts/hermes-ecosystem|Hermes
ecosystem]] without browsing the [[entities/skills-hub]]'s 12-registry
federation directly. There are four surfaces, each answering a slightly
different discovery question:

- **[[entities/awesome-hermes-agent]] curated awesome lists** — skills, plugins, MCP integrations, and community products, in editorial form.
- **[[entities/hermes-atlas]] community atlas** — capability-area map of the ecosystem.
- **[[entities/lobehub-trending-marketplace]]** — daily-updated trending feed over the [[entities/skills-hub]].
- **r/hermesagent Friday check-in thread** (recurring weekly) — community-built projects and use cases, in conversational form.

The first three solve the same upstream problem: the
[[concepts/skills-hub-explosion|310 → 90,881 skills explosion]] made the
Hub's catalog too large to browse by hand, so the community built
navigational layers on top. The fourth surface solves a different
problem: the **90,881 skills have *users***, and those users want to
share what they have built, what works, and what does not. The Friday
check-in thread is the first structured channel for that sharing. The
surfaces are complementary rather than competing — they overlap in scope
but diverge in curation model, update cadence, and what they index.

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

**4. r/hermesagent Friday check-in thread (recurring weekly).** A
weekly AutoModerator-posted megathread on
`r/hermesagent` (flair: "Use Case — How I use Hermes, workflows, daily
routines") that prompts community members to share what they have built
or done with Hermes in the previous week. A new thread drops every
Friday at 6 AM ET. The thread is **not an index of skills or
integrations** — it is an index of *user-built projects and use cases*.
The June 13, 2026 edition
(`/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`)
collected 95 comments and surfaced four representative use cases that
the wiki documents as concept pages:
[[concepts/hermes-trading-automation]],
[[concepts/hermes-infrastructure-automation]],
[[concepts/hermes-non-developer-devops]], and
[[concepts/hermes-vibe-coding-projects]]. The full source transcription
lives at [[summaries/weekly-community-use-cases-june13]].

The four surfaces are not the only discovery paths. The official
[[entities/skills-hub]] itself has a search and browse UI, and the
Hub's own catalog page is the first stop for many users. The community
surfaces are best understood as **alternatives to the Hub's native
discovery**, not as replacements for it.

## Key Parameters

- **Surface count** — four named community surfaces met the
  recognisable-surface threshold by June 2026: two awesome-list
  projects, Hermes Atlas, LobeHub, and the recurring Reddit Friday
  check-in thread. The Reddit thread is the only one that surfaces
  *projects* and *use cases* rather than skills/integrations; the other
  three are skill indexes.
- **Update cadence** — awesome lists: sporadic, on PR cadence. Hermes
  Atlas: live GitHub data + AI search index. LobeHub: daily. Reddit
  Friday thread: weekly, on a Friday 6 AM ET cadence.
- **Scope of entries** — awesome lists cover skills, plugins, MCP
  integrations, profiles, community products, and tutorials. Hermes
  Atlas covers skills and community products organised by capability
  area. LobeHub covers skills only, with a trending-first ranking.
  The Reddit Friday thread covers user-built projects and workflows;
  comments are free-form, range from single-line to multi-paragraph,
  and are organised by `top` / `new` / `controversial` rather than by
  category.
- **Curation model** — awesome lists: editorial PR review by list
  maintainers. Hermes Atlas: hand-curated by the Atlas maintainers,
  with an inclusion-is-a-quality-signal dynamic. LobeHub: aggregative
  — any skill satisfying the manifest can be indexed; removal requires
  contacting the marketplace operator. Reddit Friday thread:
  open-submission, no curation; moderation is by the subreddit's
  AutoModerator and human moderators, but the content of individual
  comments is unverified.
- **Installation path** — none of the three skill-indexing surfaces
  re-hosts skill content. They are indexes; clicking through routes
  the user to the [[entities/skills-hub]] or upstream registry for
  installation via the standard `hermes skill install <name>` path.
  The Reddit Friday thread does not route to an installation path; it
  routes to *inspiration* and *patterns* the reader can reproduce.
- **Trust signal** — presence on an awesome list or in the Atlas is
  itself a quality signal, but the strongest trust signal is the
  upstream [[entities/skills-hub]] trusted-tap status (OpenAI,
  Anthropic, HuggingFace, NVIDIA/skills as of v0.16.0). For the
  Reddit Friday thread, the trust signal is the commenter's prior
  subreddit history; treat single-author claims as anecdotal.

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
- **Read the r/hermesagent Friday check-in thread** when you want to
  see what *people* are doing with Hermes — finished projects, work in
  progress, experiments, cron jobs, automations, and the occasional
  "something cool it did" story. Best for inspiration, for learning
  patterns, and for finding the kinds of problems other community
  members are solving. Use `top` to see the highest-engagement
  examples; use `new` to see fresh ideas before they accumulate votes.
- **Go to the [[entities/skills-hub]]** when you know the specific
  skill name, or when you need the most authoritative metadata (Hub
  exposes the full skill frontmatter and audit history).

In practice the surfaces are used in combination rather than as
alternatives. A typical flow is: discover a skill on the awesome list →
check whether it is trending on LobeHub → install it from the Hub after
reading the upstream source. For *use cases* (rather than skills), the
analogue flow is: read the Friday check-in thread to find a pattern
that matches your need → follow the linked project or comment thread →
build a similar setup with Hermes as the glue layer.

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
  four surfaces serve.
- [[concepts/skills-hub-explosion]] — the 310 → 90,881 phenomenon
  that motivated the three skill-indexing surfaces in the first place.
- [[concepts/hermes-skills-system]] — the skills system the surfaces
  index.
- [[concepts/plugin-architecture]] — the extension-point model that
  gives the surfaces something to index.
- [[entities/awesome-hermes-agent]] — the editorial curation surface.
- [[entities/hermes-atlas]] — the capability-area atlas surface.
- [[entities/lobehub-trending-marketplace]] — the trending feed
  surface.
- [[entities/skills-hub]] — the canonical registry the three
  skill-indexing surfaces meta-layer over.
- [[concepts/hermes-trading-automation]] — a community-built use case
  surfaced by the Reddit Friday check-in thread (June 13, 2026).
- [[concepts/hermes-infrastructure-automation]] — a community-built
  use case surfaced by the same thread.
- [[concepts/hermes-non-developer-devops]] — a community-built use
  case surfaced by the same thread.
- [[concepts/hermes-vibe-coding-projects]] — a community-built use
  case surfaced by the same thread.
- [[summaries/weekly-community-use-cases-june13]] — the source
  summary that captures the four use cases from the June 13, 2026
  Friday check-in thread.

## Sources

- [[summaries/the-agent-report-188k-stars-90k-skills]] — the primary
  source summary that names the three community-maintained skill
  discovery surfaces alongside the official [[entities/skills-hub]]
  and characterises each one's update cadence, scope, and curation
  model.
- [[summaries/weekly-community-use-cases-june13]] — the source
  summary that names the Reddit Friday check-in thread as a fourth
  community discovery surface and captures the four use cases
  documented from the June 13, 2026 edition.
- *The Agent Report* — "Hermes Agent: 188K GitHub Stars & 90K+ Skills
  Hub" (June 10, 2026). The primary source naming the three
  community-maintained skill discovery surfaces alongside the
  official [[entities/skills-hub]] and characterising each one's
  update cadence, scope, and curation model.
- *r/hermesagent Friday check-in thread* (June 13, 2026) —
  `r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`.
  The primary source for the fourth community discovery surface and
  the four use cases captured in the sibling concept pages.
