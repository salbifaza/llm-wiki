---
title: "Hermes Multi-Agent Workflow"
type: concept
tags: [multi-agent, kanban, workflow, orchestration, scoring-rubric, human-gate]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The Multi-Agent Workflow is the [[entities/hermes-agent]] pattern for coordinating specialized agent profiles (scout, judge, researcher, ingestor, linter, git-helper, and others) via a shared Kanban board to maintain a long-lived knowledge base. v0.16.0 strengthens this with cross-profile `@session` links, concurrent multi-profile sessions, and an explicit human-gate layer between the scoring rubric and any destructive action. The canonical example is the llm-wiki maintenance workflow for the Hermes Agent knowledge base.

## How It Works

- **Agent fleet**: each profile has a focused responsibility:
  - **scout** — discovers new content (releases, blog posts, sources).
  - **judge / triage** — applies the scoring rubric to determine novelty, source confidence, scope, and clarity.
  - **researcher** — verifies in-repo coverage, finds affected pages, drafts proposals.
  - **orchestrator** — routes each item down `ingest_new` / `ingest_update` / `human_conflict` / `shelve` lanes.
  - **ingestor** — writes the approved pages following the KB schema.
  - **linter** — health-checks the KB and reports issues.
  - **git-helper** — wraps git operations to keep ingest branches isolated.
- **Scoring rubric**: items get scores on novelty, source confidence, scope, version relevance, and clarity. The sum determines the route.
- **Shared Kanban board**: a single board (e.g. `llm-wiki`) is the coordination surface. Profiles claim tasks via `kanban_show` / `kanban_claim`. Each task carries a `parent_id` dependency graph.
- **Human gates**: any item that would change existing pages (`ingest_update`) or trigger a conflict (`human_conflict`) requires a human reply (approve / shelve / modify) on the proposal message before the next stage fires.
- **Cross-profile `@session` links**: an agent in one profile can reference a session in another via `@session:<profile>/<id>` — the link resolves at display time.
- **Concurrent work isolation**: each ingest branch (`kb/ingest/<slug>`) is a separate git branch. Profiles check `kb_git.py status` before writing to a shared page and pause if another branch is touching it.
- **Pipeline lifecycle**: `intake → scoring → research → route → prep → proposal (human gate) → fulfill → lint → commit`.

## Key Parameters

- Scoring rubric: novelty (0–25), source confidence (0–20), scope (0–20), version relevance (0–20), clarity gain (0–14). Max 99.
- `kanban.db` location: the per-board SQLite store.
- `kb_git.py status`: shows active ingest branches.
- `kanban_create(parents=[...])`: declares a parent→child dependency.

## When To Use

- Long-running KB / docs / research projects where the source corpus is large and evolving.
- Any workflow that needs a human gate before destructive or rewriting changes.
- Coordinating multiple specialized agents (research, write, review) without a monolithic orchestrator process.
- Projects where auditability (per-task, per-claim) matters.

## Risks & Pitfalls

- Coordination overhead: the board and gates add latency; use only for projects where the cost of bad writes is higher than the cost of the gate.
- Profile sprawl: too many profiles becomes a maintenance burden; start with scout → judge → researcher → ingestor → linter and add only when needed.
- Concurrent write hazards: two profiles editing the same page in parallel. Always check `kb_git.py status` first.
- Scoring drift: rubric weights may need tuning as the corpus evolves; revalidate periodically.

## Related Concepts

- [[concepts/hermes-agent-loop]] — the per-agent loop is the building block.
- [[entities/hermes-agent]] — the platform that hosts the workflow.
- [[summaries/hermes-multi-agent-workflow-overview]] — video walkthrough of the workflow.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for workflow improvements.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (kanban improvements, cross-profile sessions, concurrent multi-profile).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
- Raw transcript: `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` (Tonbi's AI Garage, full workflow walkthrough).
