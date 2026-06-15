---
title: "Hermes Multi-Agent Workflow"
type: concept
tags: [multi-agent, kanban, workflow, orchestration, scoring-rubric, human-gate, japanese, sub-agents, zombie-detection]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
confidence: high
---

## Definition

The Multi-Agent Workflow is the [[entities/hermes-agent]] pattern for coordinating specialized agent profiles (scout, judge, researcher, ingestor, linter, git-helper, and others) via a shared Kanban board to maintain a long-lived knowledge base. v0.16.0 strengthens this with cross-profile `@session` links, concurrent multi-profile sessions, and an explicit human-gate layer between the scoring rubric and any destructive action. The canonical example is the llm-wiki maintenance workflow for the Hermes Agent knowledge base.

The Kanban state machine and sub-agent delegation pattern are also surfaced to end users through [[entities/hermes-desktop-app]]: a user can split a single prompt (e.g. "research 5 competitors and produce a comparison report") into multiple sub-agents that run in parallel and merge results, with the same `To Do → In Progress → Done` state machine and zombie-agent detection that powers the multi-profile Kanban board. A Japanese beginner's guide (bonheur, note.com, June 2026, see [[summaries/note-bonheur-hermes-desktop-japanese-guide]]) describes this user-facing face of the workflow in non-engineer terms.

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
- **End-user sub-agent delegation** (surfaced through the desktop app): the same Kanban state machine and zombie-detection that powers the multi-profile coordination board is also the engine behind "split this task into parallel sub-agents" in a single user-facing session. The end-user mental model is "部下を作れる" (you can create subordinates) — a non-engineer framing of the same [[concepts/hermes-agent-loop|agent loop]] the developer fleet uses.
- **Zombie detection** (a community-coined term for non-responsive agent exclusion): a sub-agent that fails to produce a heartbeat within the platform's deadline is automatically excluded from the active set, and its task is requeued for another agent to pick up. This is what the Japanese beginner's guide calls "ゾンビ検知機能" and what the official release notes call "improved claim semantics".
- **Task auto-reassignment**: crashed sub-agents have their in-flight tasks automatically taken over by another agent. The transition is visible in the Kanban state machine as a `To Do → In Progress` cycle on the same task id with a new owner.

## Key Parameters

- Scoring rubric: novelty (0–25), source confidence (0–20), scope (0–20), version relevance (0–20), clarity gain (0–14). Max 99.
- `kanban.db` location: the per-board SQLite store.
- `kb_git.py status`: shows active ingest branches.
- `kanban_create(parents=[...])`: declares a parent→child dependency.
- Sub-agent timeout: the deadline that triggers zombie detection. Not documented in the v0.16.0 release notes; the Japanese guide describes the behaviour, not the timeout value.
- Sub-agent parallelism cap: the number of sub-agents a single user request can spawn. Not documented.

## When To Use

- Long-running KB / docs / research projects where the source corpus is large and evolving.
- Any workflow that needs a human gate before destructive or rewriting changes.
- Coordinating multiple specialized agents (research, write, review) without a monolithic orchestrator process.
- Projects where auditability (per-task, per-claim) matters.
- **End-user parallel research tasks**: a user request like "research 5 competitors and produce a comparison report" is a good fit because the sub-agents can run in parallel and the result is the kind of synthesis a human would otherwise spend a day on.
- **End-user recurring scheduled tasks**: the natural-language scheduler uses the same loop — a scheduled task is just a user prompt fired on a cron expression, and it can spawn sub-agents the same way an interactive prompt can.

## Risks & Pitfalls

- Coordination overhead: the board and gates add latency; use only for projects where the cost of bad writes is higher than the cost of the gate.
- Profile sprawl: too many profiles becomes a maintenance burden; start with scout → judge → researcher → ingestor → linter and add only when needed.
- Concurrent write hazards: two profiles editing the same page in parallel. Always check `kb_git.py status` first.
- Scoring drift: rubric weights may need tuning as the corpus evolves; revalidate periodically.
- **Sub-agent proliferation at the end-user layer**: a user prompt that asks for "research all 50 of our competitors" will spawn 50 sub-agents and may exceed the platform's parallelism cap or token budget. The user should be guided to chunk such requests.
- **Zombie-detection false positives**: a long-running sub-agent that is making progress but is just slow may be misclassified as a zombie and requeued. The end-user experience is the task suddenly restarting; the user-visible state is a `To Do → In Progress` cycle.

## Related Concepts

- [[concepts/hermes-agent-loop]] — the per-agent loop is the building block.
- [[entities/hermes-agent]] — the platform that hosts the workflow.
- [[summaries/hermes-multi-agent-workflow-overview]] — video walkthrough of the workflow.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for workflow improvements.
- [[summaries/note-bonheur-hermes-desktop-japanese-guide]] — Japanese beginner's source for the end-user face of the multi-agent workflow (sub-agents, Kanban state machine, zombie detection, task auto-reassignment).
- [[entities/hermes-desktop-app]] — surface where the end-user face of the workflow lives.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (kanban improvements, cross-profile sessions, concurrent multi-profile).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
- Raw transcript: `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` (Tonbi's AI Garage, full workflow walkthrough).
- Japanese beginner's guide: https://note.com/unique_shrew8980/n/nd6bcdf001c6a (bonheur, 2026-06) — end-user framing of sub-agents (部下を作れる), Kanban state machine (To Do → In Progress → Done), zombie detection (ゾンビ検知機能), and task auto-reassignment.
