# Hermes Multi-Agent LLM Wiki Maintenance Workflow

**Source:** https://www.youtube.com/watch?v=hbKvO5MWq08&t=605s  
**Channel:** Tonbi's AI Garage  
**Published:** 2026-06-08  
**Duration:** 35:44  
**Category:** Science & Technology

---

## Description

A fleet of agents that keeps an LLM knowledge base current and clean — scout, judge, research, ingest, lint, commit — built live from the open-source Hermes Multi-Agent Workflow template.

Follow-up to the multi-agent Kanban workflow video. Use case: automatically maintaining a Karpathy-style LLM wiki / knowledge base. Built live from the Hermes Multi-Agent Workflow template, showing exactly what changes from a clone.

**Resources:**
- Hermes Multi-Agent Workflow template: https://github.com/tonbistudio/hermes-multi-agent-workflow
- Tonbi Studio LLM Wiki template: https://github.com/tonbistudio/llm-wiki

---

## Timestamps

- 0:00 — Recap + a more general workflow: maintaining an LLM wiki
- 1:48 — Why a knowledge base, and why it's painful to maintain
- 4:15 — The workflow: scouts, researchers, ingestor, linter
- 7:53 — Scoring rubric, new/update/conflict routing, human gates
- 9:25 — Demo: building from the template in Claude Code
- 15:45 — Swapping in open models (Grok, Nemotron, MiniMax M3)
- 18:08 — Handing the runbook to Hermes to build the profiles
- 21:52 — Live run: scout sweep, researchers fan out, dedup
- 30:19 — Ingest, concurrent-write pause, lint, and commit

---

## Key Concepts

### Why an LLM Wiki

- Maintains a knowledge base for long-range projects instead of re-deriving context every session
- More accurate answers, no hallucination, no stale info
- Especially useful for fast-moving projects like Hermes agent (updates nearly daily)
- Structure: `raw/` folder (official docs, changelogs, GitHub, community resources) + organized `wiki/` pages

### Agent Fleet

| Agent | Role | Model Used |
|-------|------|-----------|
| KB Scout | Watches for new Hermes releases, transcripts, docs | Grok (X search access) |
| Orchestrator | Judges finds, scores rubric, routes tasks | GPT-5.5 |
| Researcher (x2, parallel) | Verifies info in repo + finds affected wiki pages | NVIDIA Nemotron 3 Ultra (free, via OpenRouter) |
| Ingestor | Writes wiki pages — summaries, concepts, entities | MiniMax M3 (via OpenRouter) |
| Linter | Validates format, links, freshness; removes obsolete info | NVIDIA Nemotron 3 Ultra (free, via OpenRouter) |

### Pipeline Flow

```
Scout → Orchestrator (score rubric) → [Researcher A: verify repo] + [Researcher B: find affected pages] (parallel)
→ Orchestrator (route: new/update/conflict) → Human Gate (Telegram) → Ingestor → Linter → Git Commit → Human Gate (merge to main)
```

### Scoring Rubric (must clear 65 to ingest)

- **Novelty** — already covered? score low
- **Source confidence** — sketchy source? score low
- **Scope** — not directly relevant to target topic? score low
- **Thick version relevance** — version specificity
- **Clarity gain** — does it improve understanding?

### Routing Logic

- **New page** — nothing covered yet, write fresh
- **Update** — page exists, add/refine info
- **Conflict** — new info contradicts existing page → mandatory human adjudication

### Human Gates

1. **Gate 1 (Telegram):** Approve ingest proposal before writing — just type "approve"
2. **Gate 2 (Telegram):** Approve any prune (deleting knowledge) — human must decide
3. **Conflict route:** Human adjudicates contradictions between new info and existing pages

### Safety Model

- Branch-per-ingest git repo — fully reversible
- Raw sources never touched
- Deterministic linter (Python script derived from `CLAUDE.md` spec)
- Thin git helper (`kb_git.py`) — deterministic commit stage, agent never free-handles git on real repo
- Concurrent write protection — ingestor pauses if another ingestor is writing to a shared page

---

## What Changes from Template Clone

**No edits needed:**
- Engine CLI
- Proposal actions
- Hermes KB repo structure

**New/modified files:**
- `triage.yml` — swap in KB domain: judging sources, worth-ingesting rubric, research lanes, route map
- `kb_lint.py` — verification linter (deterministic Python, derived from CLAUDE.md spec)
- `kb_git.py` — thin git helper for deterministic commits
- 4 skill files — one per worker agent (scout, researcher, ingestor, linter) with clear role instructions

**Key insight:** One `CLAUDE.md` / agents file does triple duty:
1. Ingestor writes pages to its spec
2. Linter validates against its spec
3. Defines the workflow being automated

---

## Demo Observations

- **Deduplication works:** Scout found version 15 release; orchestrator checked KB, found it was already manually updated — correctly shelved without human needed
- **Open models held up:** Nemotron 3 Ultra (researcher/linter) and MiniMax M3 (ingestor) — zero errors
- **Concurrent write handled:** Two ingestors tried to write same page; second paused automatically, resumed after first committed
- **Cost:** MiniMax M3 cost $0.95 for the ingest run via OpenRouter

---

## Future Plans (Tonbi)

- Expand scout sources: community resources, X posts, anything new about target topic
- "Cyberbrain" — hosted knowledge base service: free public KBs + custom premium ones, accessible via MCP servers

---

## Transcript

So, I did a video last week showing you how to build a multi-agent framework in Hermes agent using their kanban board. And the example I did for that one was about doing research on pain points for agent users and then either building a tool or creating materials for a video about that topic. So, that's a useful workflow for me, but it might be a little bit specific for people out there. So, I wanted to do another video, kind of a follow-up and another example of a multi-agent workflow. This one, I think, is more generally applicable. It's going to be for maintaining and updating an LLM wiki, also called a knowledge base in the Karpathy style. You can watch some of my videos about that if you want to learn exactly what the structure is. I'm not going to go into that that much, but you can watch those videos. But in this one, I'm going to kind of break down what the structure is, what the design of the workflow is going to be. And then in this one, I'm actually going to show you building from the template. This is my Hermes multi-agent workflow template. It's open sourced on Tonbi Studio GitHub. You can use it yourself. I'm going to show you exactly starting from this template what needs to be changed and exactly how I built this workflow out. So, it's going to be a more hands-on demo so you can kind of see how this can actually be made quite easily by yourself. So, let's get started.

This is the idea, and it's fairly straightforward. I have a lot of these now, these LLM wikis. Here's an example. This is my Hermes agent one, and this is in Obsidian. I've been building a lot of these for kind of long range projects that I have. I found it extremely useful instead of asking my agent to derive all this information every single time I want to work on a certain topic, just to build this one knowledge base once, have it update it from time to time, and it really gives me very detailed answers to questions I have. I've just found it's very much more accurate answers. It's a lot quicker. There's no hallucinating. There's no kind of obsolete information included, especially for something like Hermes Agent that is constantly evolving. Like literally every day, it seems there's an update about it. So something like this, you really need to have the most updated information. And I use this knowledge base for a lot of my videos for the full master class. It's really become essential.

And it's organized. It has raw sources up here. And the raw sources are a lot of it's from the official docs of Hermes agent, from new research but it also includes all the changelogs, all the information from their GitHub and a lot of community resources as well. There's a lot of really good community resources about information about Hermes agent, other plugins, skills, MCP servers, integrations, and it pulls kind of like got answers to very detailed specific questions. And that's all compiled in this raw folder. But then I organized it into a wiki as you would do in a knowledge base. Like if you come down here, the memory system, this is all details on memory systems in Hermes agent. So like this was essential for getting all the little details right when I did my Hermes Asian masterclass video about memory. So this is very useful as a concept.

For now I want to show you how you can use the multi-agent workflow to maintain this because it is difficult to maintain it. You need to constantly update it. You need to constantly lint it to make sure there's no obsolete old information, stale information that's no longer true. You need to kind of prune it down to a manageable size, otherwise it just gets bloated. So to do that manually is a pain in the neck and that's why I think this kind of multi-agent workflow is perfect for that. So here's the idea. The scouts watch for new Hermes releases or transcripts, docs, any kind of new information about Hermes. The orchestrator is going to judge them. Is this new knowledge worth ingesting? The ingestor writes it into the wiki, summaries, concepts, all the links and then human approval once. I still like to have one human gate so I'm not wasting tokens on something obviously wrong. Then after a linter validates and the change is committed. So two things make it work: a shared board and a judgment loop with a human in the gate.

The workflow fleet: knowledge base scout, orchestrator. Orchestrator is the same — it's the same judge and kind of driver, runs the whole pipeline. The scout searches for releases, new transcripts, docs, anything like that. The researcher verifies the new information, finds which pages were affected. Ingestor writes the wiki, summaries, concepts, and entities. And then the linter validates format, links, and freshness.

Once again here's the pipeline. The scout finds the information, intakes from the orchestrator. Orchestrator checks it. Has this already been covered? Is it worth doing? It scores it on a rubric. If it passes the rubric, then we have two researcher agents. One verifies it's in the repo and then finds the affected pages and this happens in parallel. Orchestrator routes it, decides: is this a new page, is this an update, is it some kind of conflict, or do we just shelve it? Then the orchestrator plans the changes — which pages to write or update — human gate here which approves or shelves it, and then it decides is this a new page. This is the ingestor agent — it's going to write a new page or several pages depending in this wiki. So if it needs a new concept page, new entities page, or you can update if a page already exists and you just need to augment it. And then lastly you have this linter. So the linter checks everything — is the format right? Are all the links alive? Are all the sections properly? And is it fresh? The linter happens at the end once the new information is added just to try to make sure that any obsolete information can now be removed. And then lastly the orchestrator commits the changes.

Here's the judging score — judging the source. So it's novelty, source confidence, scope, thick version relevance, and clarity gain. So it has to clear this bar at 65 to actually be added. So if it's not very novel of a concept, if it's already been covered before, this will be low. If it's kind of a sketchy source, this will be low. Scope: if it's not directly relevant to Hermes agent, this will be low and then it'll just be skipped altogether.

Like I said, it decides new page, update, or conflict. New page: nothing has been covered yet. Update: the page exists, just need new info to refine it. And then conflict: new info contradicts the existing page. So this is an important one as well. You have to surface this conflict. The orchestrator decides or actually you decide at the gate — the human decides. There's a second gate later to approve any prunes which means deleting knowledge and you have to make that call yourself because you don't want it deleting important information.

So what changes compared to the previous video — a lot of this doesn't need to be changed at all. This engine CLI, the whole Hermes knowledgebased repo and proposal actions need no edits at all. These are all in the repo itself right now. Like if you look, this is the GitHub and it's open source. Engine CLI, the proposal actions, these all exist as a template. So we don't need to redo them. Just kind of repurpose it.

So what is changed from our clone template: `triage.yml` — this is going to be switching in with the knowledge base domain and this is how it's judged based on sources, the worth-ingesting rubric, two research lanes, and the route map ingest map. The ingest rules are going to be changed because obviously we're talking about a knowledge base instead of the pain point judge.

New files needed:
- `kb_lint.py` — the verification linter (Python script, deterministic, derived from the CLAUDE.md file)
- `kb_git.py` — thin git helper so the commit stage is deterministic, not the agent free-handling git on a real repo
- 4 skills for each sub-agent (scout, researcher, ingestor, linter) — each is their own profile in Hermes agent with clear instructions of what their job is

Key insight: the CLAUDE.md (agents file / system prompt) does triple duty:
1. The ingestor writes pages to its spec
2. The linter validates against its spec
3. It defines the workflow being automated

So this domain needs very little new logic — and the verification linter is deterministic code derived from the CLAUDE.md file.

The one generally interesting part: the conflict route — new info that contradicts an existing page is the case where the human must adjudicate. Detecting it well is the real judgment work. Everything else is deterministic checks that the linter handles.

[Demo section — Claude Code phase]:
- Clone template
- Build kb_lint.py first, test it (found dead links and front matter section problems — expected, confirms linter works)
- git init the copied repo
- Build kb_git.py
- Build out triage.yml and 4 skills with templates and page format specs
- Write runbook for Hermes to do final setup
- Chose models: Grok for scout, Nemotron 3 Ultra (free, OpenRouter) for researcher/linter, MiniMax M3 (OpenRouter) for ingestor, GPT-5.5 as orchestrator

[Hermes setup phase]:
- Hand runbook to Hermes — creates all profiles with model routes
- Add API keys manually (never pass keys in chat)
- Set up Grok OAuth for KB Scout profile

[Live run]:
- Scout sweeps: finds 3 Hermes agent releases (2 patch releases + version 15 velocity release)
- Orchestrator intakes, researchers fan out (Nemotron running via OpenRouter — verified in activity logs)
- Version 15: orchestrator checks KB, finds it was already manually updated → correctly shelved (dedup working)
- Patch releases: classified as updates, orchestrator develops ingest plan
- Ingest proposal sent to Telegram: source, what changed, score 89, affected pages
- Human approves → ingestor (MiniMax M3) writes pages
- Concurrent write: two ingestors tried to work on same page → second auto-paused, resumed after first committed
- Linter validates, orchestrator commits to local git
- Second human gate: approve merge to main → both ingests merged
- Final KB check: new patch notes section visible with specific details about what changed

[Results]:
- Open models (Nemotron 3 Ultra + MiniMax M3) — zero errors, performed well
- Proves workflow is model-agnostic: open/free models held up
- MiniMax M3 cost ~$0.95 via OpenRouter for the ingest run
- Nemotron 3 Ultra was free

Everything runs on branch-per-ingest git repo, so it's fully reversible and raw sources are never touched.
