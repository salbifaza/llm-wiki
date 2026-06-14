---
title: "Hermes Multi-Agent Workflow Overview (Tonbi's AI Garage)"
type: summary
tags: [multi-agent, kanban, workflow, tonbi, video, overview]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "raw/tonbi-hermes-llm-wiki-multiagent-workflow.md"
confidence: high
---

## Key Points

- **Source**: Tonbi's AI Garage — YouTube video (2026-06-08) on the Hermes Multi-Agent LLM Wiki Maintenance Workflow.
- **The why**: an LLM-maintained wiki is a long-range project. A single agent prompt per session cannot sustain coverage of a fast-moving codebase like [[entities/hermes-agent]]. The video motivates a multi-agent pipeline that ingests sources, scores them, drafts proposals, gates on human approval, writes pages, and lints the result.
- **The agent fleet** (specialized profiles coordinating via a shared Kanban board):
  - **scout** — discovers new sources (releases, blog posts, transcripts).
  - **judge / triage** — applies the scoring rubric.
  - **researcher** — verifies in-repo coverage, drafts page plans.
  - **orchestrator** — routes items down ingest_new / ingest_update / human_conflict / shelve lanes.
  - **ingestor** — writes the approved pages following the KB schema.
  - **linter** — health-checks the KB.
  - **git-helper** — wraps git operations to keep ingest branches isolated.
- **Scoring rubric**: items are scored on novelty, source confidence, scope, version relevance, and clarity gain. The sum drives the route.
- **Human gates**: any item that would change existing pages or trigger a conflict requires a human reply (approve / shelve / modify) before the next stage fires. This is the safety boundary.
- **Demo walkthrough**: the video demos a real run — from scout discovering a release, through judge scoring it, through the orchestrator routing to `ingest_new`, through the researcher producing a page plan, through the orchestrator sending a proposal to the human, through the human approving, through the ingestor writing 16 pages, through the linter checking the result.
- **Open-model swaps**: the demo uses open-weights models (Grok, Nemotron, MiniMax M3) instead of frontier closed models, demonstrating that the workflow is provider-agnostic.
- **Live run results**: the run produces 16 wiki pages for the Hermes Agent v0.16.0 release in a single coordinated session.
- **Takeaway**: the multi-agent pattern is a general approach for any long-lived, source-heavy, human-supervised knowledge base. The pattern transfers to other projects.

## Relevant Concepts

- [[concepts/hermes-multi-agent-workflow]] — the canonical writeup of the pattern.
- [[concepts/hermes-agent-loop]] — the per-agent execution loop.
- [[concepts/hermes-skills-system]] — skills are how the agents are configured.
- [[entities/hermes-agent]] — the platform that hosts the workflow.
- [[summaries/hermes-agent-v0160-surface-release]] — the demo run that produced 16 pages.

## Source Metadata

- **Type**: YouTube video transcript.
- **Channel**: Tonbi's AI Garage.
- **Date**: 2026-06-08.
- **Raw source**: `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md`.
- **Topic**: Hermes Multi-Agent LLM Wiki Maintenance Workflow — agent fleet, scoring rubric, demo walkthrough, open-model swaps.
