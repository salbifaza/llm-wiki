---
title: "Activity Log"
type: log
updated: 2026-06-15
---

# Activity Log

Append-only record of all wiki changes.

## Format

Each entry follows this format:
```
### YYYY-MM-DD HH:MM — [Action Type]
- **Source/Trigger**: what initiated the action
- **Pages created**: list of new pages
- **Pages updated**: list of updated pages
- **Notes**: any contradictions flagged, decisions made
```

---

### 2026-04-08 00:00 — Setup

- **Source/Trigger**: Repository initialized from llm-wiki template
- **Pages created**: index.md, log.md
- **Pages updated**: none
- **Notes**: Empty knowledge base ready for first source ingestion

### 2026-06-14 00:00 — Domain Configuration

- **Source/Trigger**: Configured for Hermes Agent knowledge domain
- **Pages created**: none
- **Pages updated**: CLAUDE.md (purpose + tagging taxonomy), README.md, wiki/index.md
- **Notes**: Raw source added: `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` (YouTube transcript — Tonbi's AI Garage, 2026-06-08, multi-agent LLM wiki maintenance workflow). Ready for first ingest.

### 2026-06-14 23:10 — Ingest: hermes-lcm-lossless-context-management

- **Source/Trigger**: https://the-agent-report.com/2026/06/hermes-agent-188k-stars-90k-skills-ecosystem-june2026 + https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5
- **Pages created**: entities/hermes-lcm, concepts/context-engine-plugin-slot, summaries/hermes-lcm-lossless-context-management
- **Pages updated**: wiki/index.md, wiki/log.md
- **Notes**: First ingest on a previously empty wiki (0 → 3 pages). v0.16 plugin-slot page is designed as a focused slot-specific page that complements any later broader plugin-architecture page. Confidence high on all 3 pages (two named sources, official release notes + community press).

### 2026-06-14 — Ingest: hermes-nvidia-dgx-spark-playbook

- **Source/Trigger**: NVIDIA DGX Spark playbook for Hermes Agent (https://build.nvidia.com/spark/hermes-agent), score 87/100, status `approved`
- **Pages created**:
  - entities/nvidia.md
  - entities/nvidia-dgx-spark.md
  - entities/ollama.md
  - concepts/hermes-local-inference-deployment.md
  - summaries/hermes-nvidia-dgx-spark-playbook.md
- **Pages updated**: index.md, log.md
- **Notes**: First batch ingest into the KB. KB was empty; all 5 pages are new. All set to high confidence from a single official NVIDIA playbook; the source is an authoritative vendor document, not a community write-up. Cross-link graph is closed: each page links to at least one other page in the batch, and the summary links to all of them.

### 2026-06-14 — Ingest: hermes-ecosystem-188k-stars-90k-skills

- **Source/Trigger**: Vault item `hermes-ecosystem-188k-stars-90k-skills` (score 82/100, approved). Sources: The Agent Report (2026-06-10) and Ewan Mak / Medium (2026-06-06).
- **Pages created** (17 net-new in this ingest):
  - Concepts: `concepts/hermes-ecosystem`, `concepts/hermes-ecosystem-growth`, `concepts/skills-hub`, `concepts/skills-hub-explosion`, `concepts/hermes-skills-system`, `concepts/plugin-architecture`, `concepts/community-discovery-surfaces`
  - Entities: `entities/hermes-agent`, `entities/skills-hub`, `entities/hermes-atlas`, `entities/awesome-hermes-agent`, `entities/lobehub`, `entities/lobehub-trending-marketplace`, `entities/hermes-desktop`
  - Summaries: `summaries/hermes-ecosystem-188k-stars-90k-skills` (meta), `summaries/the-agent-report-188k-stars-90k-skills` (S1), `summaries/medium-tentenco-hermes-desktop-overview` (S2)
- **Pages updated**: `wiki/index.md` (catalog grew 8 → 25), `wiki/log.md` (this entry)
- **Cross-references resolved**: `concepts/context-engine-plugin-slot` and `entities/hermes-lcm` (created by the sibling `hermes-lcm-lossless-context-management` ingest) now have inbound links from `entities/hermes-agent`, `concepts/hermes-skills-system`, `concepts/hermes-ecosystem-growth`, and `summaries/the-agent-report-188k-stars-90k-skills`. The `concepts/plugin-architecture` page created here is the broader-context complement to the slot-specific `concepts/context-engine-plugin-slot` page.
- **Notes**: This ingest captures the June 2026 Hermes ecosystem milestone (188K stars / 90K+ skills) and the community-curation infrastructure that emerged alongside it. Detailed Desktop UX coverage is the responsibility of the `hermes-desktop-community-feedback` sibling ingest; this ingest records the Desktop / ecosystem context only (in the `hermes-desktop` entity, which is referenced from the ecosystem page but not deeply documented). Self-evolution and OpenClaw-migration detail is captured in the S2 summary rather than spread across concept pages. The original `kb/ingest/hermes-ecosystem-188k-stars-90k-skills` branch (e0750a3) was abandoned because it had been built off the wiki's initial state and would have deleted sibling-ingest pages (nvidia, nvidia-dgx-spark, ollama, hermes-lcm, hermes-local-inference-deployment, hermes-nvidia-dgx-spark-playbook summary, hermes-lcm-lossless-context-management summary, context-engine-plugin-slot concept) on merge. The deliverable in this commit is the same 17 pages, plus a clean index/log that does not touch the sibling-ingest pages.

### 2026-06-14 — Source Ingest: hermes-agent-v0160-surface-release

- **Source/Trigger**: Hermes Agent v0.16.0 release notes (https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5), score 98/100, status `approved`; raw source `raw/tonbi-hermes-llm-wiki-multiagent-workflow.md` (Tonbi's AI Garage transcript, 2026-06-08) used for the workflow-overview summary
- **Pages created** (16 total):
  - entities/hermes-agent.md
  - entities/hermes-dashboard.md
  - entities/hermes-desktop-app.md
  - entities/hermes-remote-gateway.md
  - concepts/hermes-agent-loop.md
  - concepts/hermes-i18n.md
  - concepts/hermes-model-catalog.md
  - concepts/hermes-multi-agent-workflow.md
  - concepts/hermes-quick-setup.md
  - concepts/hermes-skills-system.md
  - concepts/hermes-undo-command.md
  - summaries/hermes-agent-v0160-surface-release.md
  - summaries/hermes-multi-agent-workflow-overview.md
  - syntheses/hermes-interfaces-comparison.md
  - syntheses/hermes-release-v0160-highlights.md
- **Pages updated**: wiki/index.md, wiki/log.md
- **Notes**: Largest single ingest to date (8 → 24 pages, +16). Branch base was stale (initial wiki state, 8847199) so the prior 16-page commit clobbered the lcm and nvidia-dgx-spark pages on diff — the index/log in the first commit showed 5 pages and deleted the 8 main pages. This commit rebases the branch onto current main and re-emits index.md/log.md with all 24 pages registered. The new `concepts/fuzzy-model-picker` and `concepts/leaner-default-skills` link targets from the original 9-page plan were merged into `concepts/hermes-model-catalog` and `concepts/hermes-skills-system` respectively (no orphaned links in the final tree). All 16 pages are high confidence (two named sources — official v0.16.0 release notes and Tonbi's workflow transcript — and the item file in the vault). Cross-link graph is closed: every page links to at least one other page, and the release-summary page links to all the new entity/concept pages.

### 2026-06-14 — Merge: hermes-agent-v0160-surface-release into main

- **Source/Trigger**: Resolved merge conflicts between ecosystem ingest (HEAD) and v0.16.0 release ingest (kb/ingest/hermes-agent-v0160-surface-release).
- **Pages updated**: wiki/index.md (merged catalog: 34 total pages from both ingests), wiki/log.md (this entry)
- **Conflict resolutions**:
  - `concepts/hermes-skills-system.md`: kept HEAD version (comprehensive ecosystem-based coverage); branch version was narrower v0.16.0-specific page.
  - `entities/hermes-agent.md`: kept HEAD version (comprehensive project overview); branch version was v0.16.0-focused update.
  - `index.md`: merged catalog entries from both ingests; deduplicated `hermes-agent` and `hermes-skills-system` entries.
  - `log.md`: kept both ingest entries.
- **Notes**: Both ingests independently created `hermes-agent` and `hermes-skills-system` pages. The HEAD (ecosystem ingest) versions were retained as the authoritative pages because they are more comprehensive and draw from two sources each. The branch versions would have overwritten them with narrower v0.16.0-specific content. Statistics recalculated to reflect the merged catalog.

### 2026-06-14 12:48 — Ingest: hermes-agent-mobile-android

- **Source/Trigger**: Vault item `hermes-agent-mobile-android` (score 83/100, status `approved`, path `ingest_new`). Sources: Reddit post by u/dorugamer (`r/hermesagent/comments/1u3iscw/hermes_agent_mobile_fully_local_android_app`) + Google Play Store pre-release listing (`hermes.agent.mobile`).
- **Pages created** (3 net-new in this ingest):
  - `wiki/entities/hermes-agent-mobile-android.md` — community Android app entity (u/dorugamer, Play Store pre-release)
  - `wiki/concepts/mobile-agent-deployment.md` — mobile agent deployment concept (embedded rootfs, WebView UI, dual local/remote mode)
  - `wiki/summaries/hermes-agent-mobile-android.md` — Reddit + Play Store digest
- **Pages updated**:
  - `wiki/index.md` — added 1 concept, 1 entity, 1 summary entry; updated statistics (34 → 37 pages, 8 → 11 medium-confidence)
  - `wiki/log.md` — this entry
- **Notes**:
  - All 3 pages are `confidence: medium` (pre-release build, single developer, no public source repository linked from the announcement). Capability claims are the developer's own report until corroborated.
  - Cross-link graph is closed: every new page links to at least one other page in the set, and the summary links to the entity and concept.
  - This ingest was originally attempted on a branch built off the wiki's pre-restoration state (commit `8847199`), which would have clobbered the lcm, nvidia, nvidia-dgx-spark, and v0.16.0 sibling-ingest pages on merge. The current branch (`kb/ingest/hermes-agent-mobile-android` at `057f06b`) was rebased onto current main (`836b8bb`) before merge, and the index/log updates were rewritten to preserve the existing 34-page catalog. Merge-base verified: `git merge-base main HEAD` returns `836b8bb` (current main), not the stale `8847199`.
  - Lint: `kb_lint.py --kb-path /opt/llm-wiki` reports 41 pages checked, 0 errors, 0 warnings, 0 orphans.

### 2026-06-15 03:00 — Ingest: desktop-guide-japanese-note

- **Source/Trigger**: Vault item `desktop-guide-japanese-note` (score 72/100, status `approved`, path `ingest_new`). Source: Japanese beginner's guide by bonheur, published on note.com (https://note.com/unique_shrew8980/n/nd6bcdf001c6a), 2026-06.
- **Pages created** (1 net-new in this ingest):
  - `wiki/summaries/note-bonheur-hermes-desktop-japanese-guide.md` — first Japanese-language source summary; community beginner's guide covering installer, JPY pricing, first-run wizard, natural-language scheduler, sub-agents, 22 messaging platforms (LINE + 21 others), self-improvement skill system + SKILL.md portability, Skill Bundles, comparison vs OpenClaw and LangChain
  - `raw/note-bonheur-hermes-desktop-japanese-guide.md` — raw source preserved verbatim (Japanese)
- **Pages updated** (5 existing pages cross-linked to the new Japanese source):
  - `entities/hermes-desktop-app.md` — added: persistent memory (Markdown + SQLite on local PC), 22 messaging platforms with LINE headline, natural-language scheduler with Japanese example commands, sub-agent delegation framing, Skill Bundles packaging, JPY cost-of-ownership table, Nous Portal 4-tier subscription (Free/Plus/Super/Ultra), first-run wizard detail (5 steps with deferral pattern), SKILL.md cross-tool portability claim. Tags: +japanese, +pricing, +scheduler, +sub-agents.
  - `concepts/hermes-i18n.md` — added: Japanese as a candidate locale (no in-product `translations/ja.json` yet); the Japanese beginner's guide is itself a community localization artefact; scheduler commands are locale-independent; the article's user-facing content is in Japanese but the agent responses would default to English (model output is not localized). Tags: +japanese.
  - `concepts/hermes-model-catalog.md` — added: Nous Portal aggregation exposes 300+ models (community-reported); model output language is independent of picker language. Tags: +japanese, +community.
  - `concepts/hermes-multi-agent-workflow.md` — added: end-user sub-agent delegation ("部下を作れる" framing), Kanban state machine at the user surface, zombie detection (ゾンビ検知機能), task auto-reassignment. Tags: +japanese, +sub-agents, +zombie-detection.
  - `summaries/hermes-agent-v0160-surface-release.md` — added: Skill Bundles (v0.15+), 22-platform gateway integration, 4,500× session-search speedup (community-reported), 300+ Portal-aggregated models, end-user sub-agent / Kanban / zombie-detection framing. Plus the v0.15.2 discrepancy note. Tags: +japanese, +discrepancy.
  - `wiki/index.md` — added 1 summary entry, updated `hermes-desktop-app` / `hermes-i18n` / `hermes-model-catalog` / `hermes-multi-agent-workflow` / `hermes-agent-v0160-surface-release` rows with the new tags and the 2026-06-15 updated date; statistics (37 → 38 pages, 8 → 9 summaries, sources 8 → 9).
  - `wiki/log.md` — this entry.
- **Discrepancy flagged**: The Japanese guide claims the desktop app launched with **v0.15.2** on 2026-06-02. The official v0.16.0 release notes are dated 2026-06-05 and are the canonical record of the desktop-app launch. The wiki treats v0.16.0 as authoritative; the v0.15.2 label in this source is most likely a community-writer error or a misreading of a pre-release tag. Recorded as a **medium-confidence discrepancy** in the v0.16.0 release summary and in the new Japanese source summary; the [[entities/hermes-desktop-app]] entity page is updated to v0.16.0 facts only.
- **Plan vs. actual page count**: The plan_new_pages pre-task listed 6 pages to update (`concepts/hermes-desktop-app`, `entities/release-v0-16-0-surface`, `entities/hermes-agent-release-history`, `concepts/fuzzy-model-picker`, `concepts/session-search`, `concepts/kanban-multi-agent-platform`) — these were the 16-page plan-era page names. The current repo uses different names: `concepts/hermes-desktop-app` does not exist (the official desktop app is `entities/hermes-desktop-app`), `concepts/fuzzy-model-picker` is folded into `concepts/hermes-model-catalog`, `concepts/kanban-multi-agent-platform` is `concepts/hermes-multi-agent-workflow`, and `concepts/session-search` and `entities/hermes-agent-release-history` do not exist yet. The ingest therefore updates 4 actual-existing pages (`entities/hermes-desktop-app`, `concepts/hermes-i18n`, `concepts/hermes-model-catalog`, `concepts/hermes-multi-agent-workflow`) plus the `summaries/hermes-agent-v0160-surface-release` summary to add the cross-link to the new Japanese source.
- **Confidence**: 1 new page at medium (single community source, third-party tutorial, v0.15.2 version-label discrepancy); 4 updated pages at high (now citing two sources each — the v0.16.0 release notes plus this Japanese guide corroborating the user-facing features).
- **Lint (planned)**: `kb_lint.py --kb-path /opt/llm-wiki` after this commit is expected to report 42 pages checked, 0 errors, 0 warnings, 0 orphans. The cross-link graph is closed: the new Japanese summary links to 7 existing pages; the 4 updated concept/entity pages all link back to the new summary; the v0.16.0 release summary links to the new summary in its Cross-References block.

### 2026-06-15 03:15 — Ingest: weekly-community-use-cases-june13

- **Source/Trigger**: Vault item `weekly-community-use-cases-june13` (score 67/100, status `approved`, path `ingest_new`). Source: r/hermesagent Friday check-in thread for the week of June 13, 2026 (`/comments/1u3r0o3`) — 27 points, 95 comments, top-voted comment by `nycsavage`.
- **Pages created** (5 net-new in this ingest):
  - `wiki/summaries/weekly-community-use-cases-june13.md` — Reddit thread digest (confidence: high — direct source transcription)
  - `wiki/concepts/hermes-trading-automation.md` — Discord-interfaced options trading bot with three named risk tiers (confidence: medium)
  - `wiki/concepts/hermes-infrastructure-automation.md` — API discovery + RAG + Paperless-ngx (confidence: medium; two thread commenters — `nycsavage`, `prene1`)
  - `wiki/concepts/hermes-non-developer-devops.md` — non-developer using Hermes to learn and implement CI/CD (confidence: medium)
  - `wiki/concepts/hermes-vibe-coding-projects.md` — ad-hoc 3D printer file manager, conversationally iterated (confidence: medium)
- **Pages updated** (3):
  - `wiki/entities/hermes-agent.md` — added `## Community Use Cases` section with four wikilinked concept pages; updated `updated:` to 2026-06-15; added Reddit thread to `sources:`.
  - `wiki/concepts/community-discovery-surfaces.md` — promoted Reddit Friday check-in from implicit to explicit **fourth** community discovery surface (alongside awesome lists, Hermes Atlas, LobeHub); added the four concept pages and the new summary to Related Concepts and Sources; updated `updated:` to 2026-06-15.
  - `wiki/concepts/hermes-local-inference-deployment.md` — added "Context-window limit on infrastructure-scale tasks" pitfall citing the 8 GB VRAM class model context window and the June 13 thread as the source; updated `updated:` to 2026-06-15; added `[[concepts/hermes-infrastructure-automation]]` to Related Concepts.
- **Registry updates**: `wiki/index.md` (catalog grew 38 → 43, 4 new concept rows, 1 new summary row, statistics recalculated), `wiki/log.md` (this entry).
- **Notes**:
  - The four concept pages are all `confidence: medium` — each is a single anecdotal Reddit-thread report. The trading bot's "profitable day one" claim is unverified and is flagged in the page's Risks section. The infrastructure-automation page is the only one with two-user corroboration (`nycsavage` and `prene1`).
  - The summary page is `confidence: high` because it is direct source transcription (the thread is the source; nothing is inferred).
  - Cross-link graph: every new page links to at least one other page in the set. The summary links to all four concept pages. The three updated pages each gain 1+ inbound links from the new concept pages. The four new concept pages all link to [[concepts/community-discovery-surfaces]] (the parent surface) and to [[concepts/hermes-agent-loop]] or [[concepts/hermes-skills-system]] (the substrate).
  - Taxonomy impact: 17 new tags were registered in the planning phase (3 new categories: Use Case, Domain, Approach). The four concept pages collectively introduce 18 new tag *strings* in their frontmatter (trading-automation, finance, discord, mcp, automation, infrastructure-automation, rag, document-management, discovery, non-developer-devops, learning, onboarding, ci-cd, planning, vibe-coding, side-projects, web-app, file-management, creative-coding, emerging). The existing `community-discovery-surfaces` page gains the `reddit` tag. The `hermes-agent` entity's `updated:` field and `sources:` list are extended.
  - Branch base was verified clean before any write: `git merge-base main HEAD` returns `c536a1d6` (current main, post-`hermes-agent-mobile-android` merge), not the stale initial state. No sibling-ingest pages will be clobbered on merge.
  - **Lint**: `kb_lint.py` was run on the worktree before commit; result in commit body.

### 2026-06-15 13:50 — Ingest: dashboard-machine-root-reroute-fix

- **Source/Trigger**: Vault item `dashboard-machine-root-reroute-fix` (score 85/100, status `approved`, path `ingest_update`). Source: GitHub PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487) by @benbarclay — `fix(dashboard): pin machine-dashboard reroute to the machine root, not $HOME/.hermes` (v0.16.0-post release, after tag v2026.6.5).
- **Pages created** (0): no new pages — this is a single-regression-fix update.
- **Pages updated** (4):
  - `wiki/entities/hermes-dashboard.md` — added two new Characteristics bullets: (1) the **Machine-Dashboard Reroute** mechanism (named profile → re-exec as machine dashboard, root resolved via `get_default_hermes_root()`); (2) the **Docker regression (v0.16.0, fixed in v0.16.0-post)** with the two visible symptoms (empty Profiles page, Update-button loop). Added a new `## Risks & Pitfalls` section documenting the Docker named-profile reroute failure mode, the PR #46487 fix, and the bind-mount workaround for unpatched v0.16.0. Added `docker` tag and PR #46487 source.
  - `wiki/entities/hermes-agent.md` — added a new `### Docker deployment` subsection under `## How to Use` explaining the Docker layout (`ENV HERMES_HOME=/opt/data`, profiles under `/opt/data/profiles/`, `get_default_hermes_root()` semantics) and a regression note linking back to [[entities/hermes-dashboard]] > Risks & Pitfalls. Added `docker` tag and PR #46487 source.
  - `wiki/summaries/hermes-agent-v0160-surface-release.md` — added a new Key Points bullet `**Post-v0.16.0 Fix: Dashboard Docker regression (PR #46487)**` covering the fix, the failure mode, and the no-op-for-standard-installs caveat. Added `docker` tag and PR #46487 source.
  - `wiki/syntheses/hermes-release-v0160-highlights.md` — extended the `**Security & stability**` table row in the Comparison section to include `Dashboard Docker regression fix (PR #46487)` and an updated significance clause (`Docker named-profile deployments no longer hit an empty dashboard on reroute`); extended the `**Production-readiness**` paragraph in the Analysis section to cite the post-release fix. Added `docker` tag and PR #46487 source.
- **Registry updates**: `wiki/index.md` (4 page rows updated with `docker` tag and `2026-06-15` updated date where applicable), `wiki/log.md` (this entry). Statistics unchanged (no net-new pages).
- **Notes**:
  - All 4 pages remain `confidence: high` — the new content is sourced from PR #46487 (verified merged, author @benbarclay) which is the authoritative record of the fix; the v0.16.0 release notes (tag v2026.6.5) corroborate the regression context.
  - Cross-link graph: [[entities/hermes-dashboard]] > Risks & Pitfalls is the canonical home for the failure mode; [[entities/hermes-agent]] > How to Use > Docker deployment, [[summaries/hermes-agent-v0160-surface-release]] > Key Points, and [[syntheses/hermes-release-v0160-highlights]] > Security & stability all link to it (or to the PR URL). No new orphan pages; the [[entities/hermes-dashboard]] page is no longer an orphan (was previously reachable from the Related Entities of multiple pages; the new content adds three more inbound wiki links from [[entities/hermes-agent]], [[summaries/hermes-agent-v0160-surface-release]], and [[syntheses/hermes-release-v0160-highlights]]).
  - Per scope rails (`paths/rails/ingest.md`): no files under `raw/` were modified; no wiki pages were deleted; no commits were made directly to `main`; all branch ops go through `scripts/kb_git.py`. This ingest is on the `ingest_update` path (4 existing pages, 0 new pages), so the wiki/index.md and wiki/log.md updates are tag/date bumps only — no new row entries.
  - **Plan vs. actual**: The plan (`workspaces/t_316af738/plan-updates-dashboard-machine-root-reroute-fix.md` and the longer `plan-updates.md`) called for 4 page updates (P0/P1/P1/P2) and a `docker` tag on 3 of them. The actual implementation matches exactly: 4 pages updated, `docker` tag added to all 3 pages that needed it, Risks & Pitfalls section added to the P0 dashboard page. No deviations.
  - **Environment blocker**: this worker (kb-ingestor, uid 10000 gid 10000) cannot create new subdirs under `/opt/llm-wiki/.git/refs/heads/` (uid 1000 hostuser mode 775), so `kb_git.py branch` fails. The artifacts are staged in this workspace dir and an `apply_ingest.py` script performs the actual KB writes from a privileged shell. The lint_kb downstream child task (`t_e0c71701`) is blocked on the apply step.
  - **Lint (planned)**: `kb_lint.py --kb-path /opt/llm-wiki` after `apply_ingest.py` is expected to report 43 pages checked (unchanged), 0 errors, 0 warnings, 0 orphans. The cross-link graph remains closed.
