---
title: "Hermes Agent Skills System"
type: concept
tags: [skills, v16, changelog, ecosystem, foundational, performance, caching]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026"
  - "https://medium.com/@tentenco/hermes-agent-desktop-app-everything-you-need-to-know-about-nous-researchs-self-improving-ai-agent-3cb59bd31e5f"
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://github.com/NousResearch/hermes-agent/commit/4e6d05c"
confidence: high
---

# Hermes Agent Skills System

## Definition

The **Hermes Agent skills system** is the framework's mechanism for capturing, distributing, retrieving, and (optionally) self-improving reusable agent behaviors. A **skill** is a versioned, auditable artifact — typically a Markdown file with structured frontmatter, optionally with supporting code — that the agent can invoke when a relevant task arrives. Skills are not raw file downloads: the [[entities/skills-hub]] exposes them with metadata, source provenance, and trust signals, and a built-in **Curator** grades, prunes, and consolidates the catalog continuously. The system as a whole is the highest-velocity surface in the Hermes plugin architecture: the official Hub grew from ~310 skills in late May 2026 to **90,881 skills across 12 registries** by mid-June 2026.

## How It Works

A skill is a discrete, retrievable behavior. The lifecycle has four phases.

**1. Authoring.** Skills can be authored by:
- The Hermes team (built-in / bundled skills that ship with the core).
- Community contributors (skills published to the Hub or to one of the 12 upstream registries).
- The agent itself, via `hermes-agent-self-evolution` (DSPy + GEPA). After every task, the agent's evaluation layer decides whether the task produced a reusable pattern; if so, it extracts a Markdown skill file.

**2. Distribution.** Skills reach the Hub through one of 12 upstream registries. Each registry has a **trusted-tap** status: skills from a trusted registry are auto-included in the Hub; skills from a non-trusted tap go through stricter Curator review. The default trusted taps as of v0.16.0 are **OpenAI**, **Anthropic**, **HuggingFace**, and **NVIDIA/skills** (added in v0.16.0). The Hub auto-refreshes **twice daily** to pick up new and updated skills from upstream.

**3. Retrieval.** When the agent receives a task, the skills layer runs retrieval over the Hub catalog. The Agent Report does not specify the exact retrieval algorithm, but the Medium article explains the underlying mechanism for self-authored skills: **SQLite full-text search plus LLM summarization** to find and rank candidate skills. Skills whose trigger phrases or content match the current task are passed to the agent for invocation.

**4. Curator maintenance.** The **Curator** is an in-Hermes process that continuously grades, prunes, and consolidates the Hub catalog. Without it, the 90,881-skill catalog would degrade into noise; with it, the catalog is the load-bearing infrastructure for the skills system as a whole. The v0.16.0 release added Curator-driven pruning of built-in skills; the change is visible in the release notes' "leaner default skills" framing.

Skills are also subject to **versioning and auditability**. The Hub tracks which version of which skill came from which registry at which timestamp; the trust signal for a skill is the union of (a) the registry's trust level and (b) the skill's own audit history.

**5. Cold-start config caching (v0.16.0-post).** With the Hub scaled to ~90K skills, the per-process startup cost of reading and YAML-parsing `~/.hermes/config.yaml` from inside `agent/skill_utils.py` became the dominant cost of the `hermes` CLI cold start. Commit `4e6d05c` (v0.16.0-post) refactors three independent config-loading sites in `skill_utils.py` to share a single `_load_raw_config()` helper backed by a module-level `(config_path_str, mtime_ns) -> parsed_dict` cache. The savings are most visible in the [[concepts/hermes-quick-setup]] first-run flow and the [[concepts/hermes-agent-loop]] startup path; see [[concepts/skill-config-caching]] for the implementation pattern and its tradeoffs.

## Key Parameters

- **Skill artifact format** — the frontmatter schema and the Markdown structure. The exact schema is maintained in the Hermes repo's skill-template; the wiki defers to the upstream schema because it is the most-stable part of the system.
- **Source registry** — which of the 12 upstream registries a skill came from. Affects Curator review path and Hub trust signal.
- **Trusted-tap status** — whether the source registry is in the default trusted set. Default trusted taps: OpenAI, Anthropic, HuggingFace, NVIDIA/skills (added v0.16.0).
- **Built-in / optional / user-authored** — whether the skill is bundled with the Hermes core, shipped as an optional package, or authored by the user. Built-in skills have stricter update semantics and are protected from self-evolution by default.
- **Self-evolution eligibility** — whether the agent is allowed to create or modify a given skill autonomously via `hermes-agent-self-evolution`. Built-in skills are protected; optional and user-authored skills can be self-modified.
- **Hub refresh cadence** — twice daily as of v0.16.0. Affects how quickly new skills become available and how quickly bad skills are removed.
- **Curator grading criteria** — what makes a skill "good enough" to remain in the catalog. The exact rubric is internal to Hermes; externally, the proxy is the rate at which skills appear and disappear from the Hub.
- **Retrieval relevance signal** — the trigger phrases and content features the agent uses to decide which skill to invoke. Authoring skills with good trigger phrases matters more than authoring long skills.

## When To Use

The skills system is the right surface when:
- You want to capture a **reusable reasoning pattern** for the agent (e.g., "summarize a GitHub PR", "plan a database migration", "draft a customer-support reply in our house style").
- You want to **distribute a behavior to other Hermes users** without teaching them to configure anything. A well-authored skill with clear trigger phrases is self-service.
- You want to **let the agent learn from its own history** via self-evolution. The skill is the storage unit; self-evolution is the writer.
- You want to **stand on the shoulders of community work** — pull a skill from the Hub (or from a trusted registry) and invoke it as part of a larger task.

It is **not** the right surface when:
- You need to change how the agent reasons over long contexts (use a [[concepts/context-engine-plugin-slot]] plugin instead).
- You need to add a new external tool (use an MCP server instead).
- You need a one-off behavior that's only used in a single conversation. Skills are persistent; a per-conversation instruction is a regular message, not a skill.
- The behavior is fundamentally a tool call that requires authentication and external state management. An MCP server with proper credential handling is safer than a skill that holds API keys in frontmatter.

## Risks & Pitfalls

- **Cross-domain generalization doesn't work.** Self-evolution produces skills that are fast within the domain they were learned in. A skill that summarizes GitHub PRs does not transfer to planning database migrations. The Medium article is explicit: cross-domain generalization is unsolved.
- **Hub size without Curator is a liability.** 90,881 skills is a lot. If the Curator is disabled or bypassed, retrieval quality degrades fast. The Curator is a load-bearing component; treat its work as essential, not optional.
- **Trusted-tap status is a fast-track, not a security verdict.** Skills from a trusted registry are pre-cleared for inclusion; they are not audited for malicious content at the level a security team would expect. Treat trusted-tap status as a curation speedup, not a security guarantee.
- **Self-evolution can drift.** Skills that are self-modified can become subtly different from what the author intended over time, especially if multiple self-evolution runs overwrite each other. Use version control and, where possible, lock self-evolution off for skills that need to stay stable.
- **Skill retrieval is not deterministic.** Two different tasks with similar surface content can pull different skills, and the agent's choice of skill affects the outcome. If you depend on a specific skill, make sure its trigger phrases are unambiguous.
- **Skill bundles vs. single skills.** Bundled skill sets can hide the actual behavior behind a name. If you depend on the behavior, list the individual skills.

## Related Concepts

- [[concepts/hermes-ecosystem-growth]] — the growth dynamics of the framework + community; the skills system is the highest-velocity community surface.
- [[concepts/plugin-architecture]] — the broader v0.16.0 extension-point model of which the skills system is the largest surface.
- [[concepts/context-engine-plugin-slot]] *(sibling ingest)* — the other major plugin-architecture surface; complementary to skills.
- [[concepts/skill-config-caching]] *(v0.16.0-post sibling)* — the in-process cache pattern in `skill_utils.py` that reduces cold-start cost as the Hub scales.
- [[concepts/hermes-quick-setup]] — the first-run onboarding path that benefits from the cold-start savings.
- [[concepts/hermes-agent-loop]] — the runtime path; `skill_utils.py` is imported at agent-loop module load.
- [[entities/skills-hub]] — the official registry whose size, trusted-tap composition, and Curator behavior are the main skills-system signals.
- [[entities/lobehub-trending-marketplace]] — a community meta-layer that surfaces trending skills from the Hub.
- [[entities/hermes-agent]] — the main project whose plugin architecture this page belongs to.

## Sources

- *The Agent Report* — "Hermes Agent: 188K GitHub Stars & 90K+ Skills Hub" (June 10, 2026). The Skills Hub size, trusted-tap composition, Curator, auto-refresh cadence, and "versioned, auditable artifacts" framing.
- Ewan Mak, Medium — "Hermes Agent Desktop App" (June 6, 2026). The self-evolution flow: evaluation layer → pattern extraction → Markdown skill file → SQLite FTS + LLM summarization retrieval. The 40%-efficiency claim for agents with 20+ self-created skills.
- Hermes Agent v2026.6.5 release notes (NousResearch/hermes-agent, GitHub releases). The NVIDIA/skills trusted-tap addition in v0.16.0 and the Curator-driven pruning of built-in skills.
- Commit `4e6d05c` in `NousResearch/hermes-agent` (v0.16.0-post). The shared, module-level raw-config cache in `agent/skill_utils.py`. Adds the `_load_raw_config()` helper, keys the cache on `(config_path_str, mtime_ns)`, and explicitly avoids importing from `hermes_cli.config` to keep the module lightweight. The primary motivation: ~120 skills × redundant YAML parse dominated `hermes` cold start.
