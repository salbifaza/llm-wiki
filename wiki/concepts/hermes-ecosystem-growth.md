---
title: "Hermes Agent Ecosystem Growth"
type: concept
tags: [ecosystem, growth, community, skills, v16, changelog, foundational]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f"
confidence: high
---

# Hermes Agent Ecosystem Growth

## Definition

**Hermes Agent ecosystem growth** is the joint expansion of the `NousResearch/hermes-agent` project itself and the third-party community orbiting it (skills, plugins, curated lists, maps, marketplaces, and tooling) between the project's February 25, 2026 launch and the snapshot date of this page (mid-June 2026). The two layers feed each other: framework improvements unlock more community contributions, and a critical mass of community contributions makes the framework more attractive to new users, which in turn drives star velocity and signal events (Dealroom designation, mainstream press coverage). The pattern is characteristic of a project transitioning from "popular open-source repo" to "platform."

## How It Works

Three reinforcing loops drive the observed growth. None of them is a single causal factor; they compose, and the magnitude of any one of them in isolation is much smaller than the sum.

**1. Framework surface loop.** Each major Hermes release lowers the barrier to entry. v0.15.2 (June 2, 2026) shipped **Hermes Desktop** — a native Electron app for macOS/Windows/Linux — turning "configure CLI, paste API keys" into "download, click, chat." v0.16.0 (June 5, 2026, "Surface Release") added a **context engine plugin slot** and other extension points. Lower barrier → more users → more community output.

**2. Community output loop.** A growing user base produces more skills, more third-party plugins, more community guides, and more independent tooling. The community has organized itself into a recognisable **discoverability layer**:
- **Skills Hub** — the official Nous-Research-maintained registry at `hermes-agent.nousresearch.com/docs/skills`. 12 upstream registries, 90,881 skills as of June 10, 2026, auto-refreshed twice daily, curated by an in-Hermes Curator.
- **Awesome lists** — at least two community-maintained `awesome-hermes-agent` lists (`SamurAIGPT/awesome-hermes-agent`, `0xNyk/awesome-hermes-agent`).
- **Community maps** — Hermes Atlas (`hermesatlas.com`, `ksimback/hermes-ecosystem`) indexes 100+ tools with live GitHub data and an AI search.
- **Meta-marketplaces** — LobeHub runs a daily-updated trending skills marketplace that aggregates Hub skills with trigger phrases and usage examples.
- **Independent guides and challenges** — Medium deep-dives, Substack write-ups, the DEV "Hermes Agent Challenge" (14 community projects).

**3. Self-evolution loop.** `hermes-agent-self-evolution` (DSPy + GEPA) lets the agent improve its own skills. The Medium article cites TokenMix benchmarks showing **40% reduction in tokens and wall-clock time** on similar future tasks once an agent has 20+ self-created skills. The loop is: more usage → more self-created skills → faster future task completion → more usage. Caveat: the speedup is domain-specific; skill transfer across domains remains an open problem.

These three loops converge in the **v0.16.0 plugin architecture**: the new context engine slot means third-party work (skills, plugins, alternate context strategies) can ship without forking core. The community plugin [[entities/hermes-lcm]] went from concept to published GitHub repository in **under one week** after the slot shipped. This is the new "speed of community contribution" baseline.

## Key Parameters

- **Star velocity** — the rate at which `NousResearch/hermes-agent` is accumulating GitHub stars. Roughly +23,000 stars in two weeks (mid-May to mid-June 2026); ~46,000/month if linearised, but star velocity for hot open-source projects is bursty.
- **Skills Hub size and refresh rate** — 90,881 skills across 12 upstream registries, twice-daily refresh. The Hub is the most direct measure of community output: how many skills have been authored, indexed, and deemed worth keeping by the Curator.
- **Trusted-tap composition** — which upstream registries the Hub treats as trusted sources. Default trusted taps as of v0.16.0: OpenAI, Anthropic, HuggingFace, **NVIDIA/skills** (added in v0.16.0). A new trusted tap is a meaningful vote of confidence in that upstream's skill curation.
- **Plugin-slot consumers** — how many third-party plugins are actually consuming a given extension point. After one week post-v0.16.0, the context engine slot has at least one major consumer (hermes-lcm); that count is the leading indicator of slot health.
- **Discoverability surface count** — number of independent community projects (awesome lists, maps, marketplaces, dev-challenge sites) that make the ecosystem navigable. Three named community projects (two awesome lists + Hermes Atlas) plus LobeHub's marketplace met the threshold by June 2026.
- **External recognition events** — Dealroom's "fastest-growing open-source agent framework of 2026" designation is the first major industry-data citation. Press coverage on `blog.mean.ceo`, Substack, and DEV is a softer signal but tends to precede further user growth.

## When To Use

This concept is the right lens when:
- Evaluating **whether to invest in the Hermes ecosystem** as a contributor, an integrator, or a customer. The star count, Hub size, and plugin-slot health are the three numbers that best predict whether a new piece of community work will be noticed and adopted.
- Writing or reviewing a **competitive comparison** between Hermes and other agent frameworks. The growth-rate framing (Dealroom designation, star velocity) is the strongest public argument for Hermes as a leading open-source agent framework in 2026; the self-evolution / self-improvement framing is the strongest architectural argument.
- Planning a **product launch on top of Hermes** — knowing which discoverability surfaces exist (Hub, awesome lists, Atlas, LobeHub) tells you which to target for distribution.
- Tracking the **trajectory** of the project week to week. Headline numbers are dated; this concept gives you the parameters to refresh.

It is **not** the right lens for:
- Day-to-day development on Hermes itself (use the relevant concept or release page).
- Comparing user experience across UI surfaces (use the interfaces-comparison synthesis).
- Reasoning about specific skills — use the skills-system concept and the Hub entity.

## Risks & Pitfalls

- **Snapshot dates are a moving target.** The headline numbers (188,781 stars; 90,881 skills) are accurate as of the source articles. By the time you read this, the figures will be different. The page is dated and dated citations matter — if you're using these numbers in a deck, re-verify.
- **Star count is a popularity proxy, not a quality signal.** A high star count can include one-star issues, drive-by stargazers, and bot activity. Use stars as a *trajectory* signal, not a verdict.
- **Hub size is a content-volume proxy, not a quality signal.** The Curator mitigates this by pruning and grading, but the 90,881 figure is raw registry count, not "skills the Curator has actively blessed."
- **Growth driver attribution is post-hoc.** The Agent Report names three growth drivers (Surface Release, Self-Evolution, Plugin Architecture). They are a plausible narrative, not a controlled comparison. Other factors (general agent-framework interest, competitor problems, macro tailwinds) likely contribute.
- **The 200K-stars prediction is a single-source projection.** The Agent Report expects 200K within weeks. It may or may not happen; the page notes it as a prediction, not a fact.
- **"Ecosystem" conflates framework and community.** When you say "the Hermes ecosystem," you could mean the codebase, the skills Hub, the third-party UIs, the awesome lists, or all of the above. Be explicit.

## Related Concepts

- [[concepts/hermes-skills-system]] — what a skill is, how the Hub works, and the Curator's role.
- [[concepts/plugin-architecture]] — the v0.16.0 extension points that make third-party contribution cheap.
- [[concepts/context-engine-plugin-slot]] *(sibling ingest)* — the most prominent new slot; the canonical proof-of-slot is [[entities/hermes-lcm]].
- [[summaries/hermes-ecosystem-188k-stars-90k-skills]] — the source summary that introduced the figures and growth-driver framing.
- [[entities/hermes-agent]] — the project this page is about.
- [[entities/skills-hub]] — the official registry whose size and trusted-tap composition are the main community-output metrics.
- [[entities/hermes-atlas]] — community map of 100+ tools.
- [[entities/lobehub-trending-marketplace]] — trending skills meta-layer.

## Sources

- *The Agent Report* — "Hermes Agent: 188K GitHub Stars & 90K+ Skills Hub" (June 10, 2026). Primary source for star count, Hub size, growth-driver framework, and outlook.
- Ewan Mak, Medium — "Hermes Agent Desktop App: Everything You Need to Know" (June 6, 2026). Corroborates star count; adds Desktop, self-evolution, and 40%-efficiency benchmark context.
- TokenMix April 2026 benchmarks (cited by the Medium article; the wiki records the claim at medium confidence pending methodology review).
