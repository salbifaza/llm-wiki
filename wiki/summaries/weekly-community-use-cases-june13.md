---
title: "Summary — Weekly Community Use Cases (June 13, 2026)"
type: summary
tags: [reddit, community, use-cases, trading-automation, infrastructure-automation, non-developer-devops, vibe-coding]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: high
---

## Key Points

- The June 13, 2026 edition of the recurring **r/hermesagent Friday check-in thread** (`/comments/1u3r0o3`) collected 95 comments from community members describing what they had built with Hermes Agent the previous week. The thread is the first structured, multi-use-case community showcase captured by the wiki.
- The thread surfaces **four distinct community use cases from three users** — chosen for the wiki because each represents a domain or pattern that no existing wiki page covers:
  - **Options trading bot** — a Discord-interfaced options trading bot with configurable risk tiers (safe / risky / very risky), claimed profitable in the first day.
  - **Infrastructure mapping + RAG** — auto-discovering APIs across a personal infrastructure, wiring them into a Hermes-driven RAG pipeline, and integrating with Paperless-ngx for document management. Discussed by two users in the thread (top comment by `nycsavage` and a corroborating comment by `prene1`).
  - **CI/CD for non-developers** — a self-described non-developer using Hermes as a planning and learning aid to design and implement a CI/CD pipeline.
  - **Vibe coding: 3D printer file manager** — an ad-hoc, conversational web app for organizing, previewing, and tagging STL/3MF files for a personal 3D printer workflow.
- All four are **single-thread, anecdotal reports** with no published guide, code repository, or follow-up post linked. Confidence is set to `medium` on the four concept pages and `high` on this summary (which is direct source transcription).
- The thread is the fourth discovery surface for the Hermes community, alongside the [[entities/awesome-hermes-agent]] curated lists, [[entities/hermes-atlas]], and [[entities/lobehub-trending-marketplace]]. It is the only one that surfaces **user-built projects and use cases** rather than skills/integrations.
- Pattern across the four use cases: Hermes acts as the **reasoning + glue layer** between (a) a human with a concrete goal and (b) external services (Discord, broker APIs, Paperless-ngx, a 3D printer, a file system) that the human does not want to wire up by hand. The agent loop + skills + MCP integrations are the substrate; the human's value-add is goal selection, not infrastructure plumbing.

## Relevant Concepts

- [[concepts/hermes-trading-automation]] — the options trading bot pattern; Hermes ↔ MCP/tool bridge ↔ broker API ↔ Discord interface, with risk-tiered execution.
- [[concepts/hermes-infrastructure-automation]] — the infrastructure mapping and RAG integration pattern; auto-discovery of APIs, RAG pipeline construction, and document management via Paperless-ngx.
- [[concepts/hermes-non-developer-devops]] — the non-developer + Hermes pattern for learning and implementing DevOps practices (CI/CD pipelines) through conversational planning.
- [[concepts/hermes-vibe-coding-projects]] — the "vibe coding" pattern for rapid, conversational development of ad-hoc personal tools (3D printer file manager as the canonical example).
- [[concepts/community-discovery-surfaces]] — the broader concept of how community members discover and learn from each other's work; this thread is a fourth surface.
- [[concepts/hermes-agent-loop]] — the underlying execution loop that all four use cases build on; the thread is a survey of *what people do with the loop* rather than a survey of the loop itself.
- [[concepts/hermes-skills-system]] — the skills substrate that all four use cases rely on; community-skill sharing is the long-term distribution path for these patterns.
- [[entities/hermes-agent]] — the project whose users are producing these use cases; the agent entity page now lists this thread as a community-source input.

## Source Metadata

- **Source: Reddit r/hermesagent Friday check-in thread (June 13, 2026).**
  - URL: `https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`
  - Subreddit: `r/hermesagent`
  - Thread type: recurring weekly community showcase (AutoModerator-posted, "Use Case — How I use Hermes, workflows, daily routines" flair)
  - Engagement: 27 points, 95 comments
  - Top commenters (by score): `nycsavage` (17 pts, infrastructure mapping + RAG + Paperless-ngx), `Ryankolp` (11 pts, with 12 child comments — extended sub-discussion), `prene1` (7 pts, infrastructure corroboration), `screamingfaces` (6 pts), `Far_Squirrel_6148` (5 pts), `Rx29g` (4 pts), `joshimediasales` (2 pts, 12 child comments).
- **Item file:** `/opt/data/kanban/boards/llm-wiki/workspaces/vault/items/weekly-community-use-cases-june13.md`
- **Score at intake:** 67/100 (novelty 20 · confidence 12 · scope 15 · version 10 · clarity 10)
- **Date first seen by KB:** 2026-06-15
- **Caveat:** the four use cases captured here are all single-user (or two-user for infrastructure) anecdotal reports. The trading bot's "profitable in day one" claim is unverified and is flagged on the trading-automation page. No published guides, code repos, or follow-up posts were linked from the thread.
