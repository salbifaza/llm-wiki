---
title: "Hermes Vibe-Coding Projects"
type: concept
tags: [vibe-coding, side-projects, web-app, file-management, creative-coding, emerging]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: medium
---

## Definition

**Hermes vibe-coding projects** are ad-hoc, conversationally-built personal software projects — usually small web apps, CLI tools, or local utilities — created by individuals who do not consider themselves developers, using Hermes Agent as the build partner. The vibe is captured by the term: the user describes what they want in plain language, Hermes proposes an implementation, the user reacts ("make it purple", "add a search box", "now organize by date"), and the project grows through short conversational loops. The canonical example from the June 13, 2026 community thread is a **3D printer file manager** — a web app for organizing, previewing, and tagging STL and 3MF files for a personal 3D printing workflow. The pattern is distinguished from production software development by its small scope, single-user orientation, conversational iteration loop, and the absence of any pre-existing design spec.

## How It Works

The pattern has four characteristic steps:

1. **Goal in plain language.** The user starts with a concrete need, not a spec. "I have hundreds of STL files in a folder and I can't find anything" is the entire brief for the 3D printer file manager. The agent interprets the goal and proposes a minimal first version.
2. **First cut.** Hermes produces a runnable first version — a Flask / FastAPI / Express / single-page-HTML app, depending on the user's stack preference. The first cut is intentionally minimal: enough to confirm the user wants the *shape* of the solution, not the feature set.
3. **Conversational iteration.** The user reacts in chat: "add a tag column," "let me filter by material," "show me a thumbnail of the STL." Each reaction is a small change. The agent applies it, and the cycle continues. The user's vocabulary is product-level, not implementation-level; the agent translates.
4. **Steady state or abandonment.** Vibe-coding projects reach a steady state when the user has what they need for the day. They are abandoned (more often than not) when the next shiny thing appears or when the project outgrows the conversational loop. A successful vibe-coding project graduates into a real project with a real spec; an unsuccessful one lives in a folder for a few weeks and is forgotten.

The defining feature of the pattern is that the **build artefact is a side-effect of the conversation, not a deliverable**. The user is not shipping the 3D printer file manager; they are using it. The same Hermes session that builds the file manager could build a meal planner or a Christmas-list app next week, with no carryover.

## Key Parameters

- **User's stack preference.** The 3D printer file manager is a Python (Flask/FastAPI) or Node (Express) web app with a single-page HTML front-end. Other stack choices are valid; the principle is "the smallest stack the user can run locally."
- **Local vs. hosted.** Vibe-coding projects are almost always local. Hosting is an admission that the project matters; if the project matters, it is no longer vibe coding.
- **Persistence model.** SQLite (single-user, file-on-disk) is the most common. Postgres or Firebase is overkill for the canonical vibe-coding project. The user should not have to run a database to use their own tool.
- **Asset handling.** STL/3MF files for a 3D printer, MP3s for a music organizer, photos for a family album — vibe-coding projects usually have a meaningful asset type that drives the UI choices. The asset type is what makes the project *concrete* rather than abstract.
- **Iteration ceiling.** The conversational loop works well up to a few hundred lines of code and a few dozen features. Beyond that, the user and the agent both lose the thread; the project either graduates to a real codebase or is abandoned.
- **Tagging / metadata.** A surprising number of vibe-coding projects are file managers of some kind. Tagging, search, and a thumbnail/preview are the three features that, if implemented, turn a folder-of-files into a useful tool.

## When To Use

- **Use this pattern when** a user has a personal need that a small web app or CLI would solve, and they want to build it themselves in a few evenings rather than wait for a SaaS to do it for them.
- **Especially suited to** file managers, single-user dashboards, personal automation scripts, and one-off calculators. The pattern works poorly for anything multi-user, anything that needs auth, or anything that touches money.
- **Pair with [[concepts/hermes-quick-setup]]** so the user has a working Hermes install and a model picker. The vibe-coding pattern assumes the user is already in front of a running agent; Quick Setup is the path to that state.
- **Skip the pattern when** the goal is best served by an existing SaaS, when the project genuinely needs a team, or when the user's "few evenings" budget is actually a "few months" project. The vibe-coding pattern is intentionally short-arc.

## Risks & Pitfalls

- **The pattern produces single-user software.** A vibe-coded tool is almost never multi-user-ready. If the user later wants to share it, they will discover the absence of auth, multi-tenancy, and concurrent-edit handling. Treat that discovery as a graduation signal, not a failure.
- **The agent's defaults are not the user's defaults.** A "first cut" that uses Python 3.12, FastAPI, and SQLite may not match the user's local Python version. The agent should ask, or default to the lowest-common-denominator stack.
- **No tests, no docs, no version control.** Vibe-coding projects often live in a single folder with no Git history. A 30-second `git init` at the start is the cheapest insurance against losing the work.
- **Conversation drift.** After many iterations, the user's stated goal ("3D printer file manager") and the actual code ("3D printer file manager + meal planner + family photo album") may diverge. Periodic resets ("let's restart and rebuild only the file manager") are healthier than carrying the drift forward.
- **The "add this feature" loop can run forever.** The agent will keep saying yes. The user has to decide when the project is done. A useful question to ask the agent: "is there a feature I have not asked for that I am obviously missing?" — Hermes is good at flagging these.
- **Confidence is medium (single anecdotal source).** The 3D printer file manager is one user's account of one project. The pattern itself ("vibe coding") is well-documented outside Hermes; this page grounds the Hermes-specific version in the June 13 example.

## Related Concepts

- [[concepts/hermes-agent-loop]] — the loop that drives the conversational iteration cycle.
- [[concepts/hermes-skills-system]] — the substrate for any reusable pieces the user wants to extract from a vibe-coding project into a personal skill library.
- [[concepts/hermes-quick-setup]] — the onboarding path that puts the user in front of a running agent in the first place.
- [[concepts/hermes-non-developer-devops]] — the sibling pattern from the same thread; vibe coding is the application tier, non-developer DevOps is the infrastructure tier, both serving non-developer users.
- [[concepts/hermes-trading-automation]] — the higher-stakes sibling of vibe coding; same conversational build pattern, but the artefact controls real money.

## Sources

- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures the four use cases from the June 13, 2026 community thread; the vibe-coding section is the primary source for this page.
- *r/hermesagent Friday check-in thread* (June 13, 2026) — `r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`. The canonical primary source for the vibe-coding pattern (a single anonymous user's report of a conversationally-iterated 3D printer file manager web app for organizing, previewing, and tagging STL/3MF files).
- [[concepts/community-discovery-surfaces]] — the discovery surface that surfaced this use case.
- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures all four use cases from the same thread.
