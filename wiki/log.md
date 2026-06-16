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
  - Lint: `kb_lint.py` was run on the worktree before commit; result in commit body.

### 2026-06-15 13:55 — Ingest: glm-5-2-model-support-with-verified-1m-context-window

- **Source/Trigger**: Vault item `glm-5-2-model-support-with-verified-1m-context-window` (score 92/100, status `approved`, path `ingest_new`). Source: commit [bff78a3](https://github.com/NousResearch/hermes-agent/commit/bff78a3) (`feat(zai): add GLM-5.2 with verified 1M context window`), authored by am423 + teknium1, dated 2026-06-13. This is a post-v0.16.0 model addition (0.16.0-post) — the v2026.6.5 tag predates the commit.
- **Pages created** (2 net-new in this ingest):
  - `wiki/summaries/glm-5-2-model-support-with-verified-1m-context-window.md` — source summary capturing the verified 1,048,576-token (1M) context window, the needle-in-a-haystack empirical test at 789K tokens with zero errors on `api.z.ai/api/coding/paas/v4`, the longest-key-first substring matching resolution strategy, the `test_glm_52_context_1m` unit test, and the file-by-file changes across `agent/model_metadata.py`, `hermes_cli/auth.py`, `hermes_cli/models.py`, `hermes_cli/setup.py`, `plugins/model-providers/zai/__init__.py`, and `tests/agent/test_model_metadata.py` (confidence: high — direct empirical verification with documented test pin).
  - `wiki/entities/zhipu-ai.md` — first wiki coverage of Zhipu AI (智谱AI, Beijing Zhipu Huazhang Technology Co., Ltd.) as a Chinese AI company behind the GLM model family. Covers the dual-endpoint architecture (Global `api.z.ai` + China `open.bigmodel.cn`), the `zai` provider plugin, the GLM-5.x/GLM-4.x model lineup, and the longest-key-first context resolution pattern. Confidence: medium — single source, no prior wiki coverage.
- **Pages updated** (3):
  - `wiki/concepts/hermes-model-catalog.md` — added "Post-v0.16.0 additions" subsection listing `glm-5.2` with the verified 1M context window. Added a new bullet under Key Parameters documenting the **longest-key-first substring matching** context-window resolution strategy (and noted that `MiniMax-M3`'s 1M context is community-reported, while `glm-5.2`'s is empirically verified). Added a "Long-context tasks" use-case bullet. Added [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] and [[entities/zhipu-ai]] to Related Concepts, and commit bff78a3 to Sources. Frontmatter: added `post-v0160` tag, added the new source URL, bumped `updated` to 2026-06-15. Confidence unchanged: high.
  - `wiki/entities/hermes-agent.md` — added Z.AI/Zhipu AI to the "Provider/model posture" bullet. Added a new "Model metadata extensibility" bullet in Characteristics documenting post-release model additions, citing GLM-5.2 as the canonical example and explaining the longest-key-first substring matching pattern. Added [[entities/zhipu-ai]] and [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] to Related Entities. Frontmatter: added `zai, zhipu-ai` tags, added commit bff78a3 to sources, bumped `updated` to 2026-06-15. Confidence unchanged: high.
  - `wiki/summaries/hermes-agent-v0160-surface-release.md` — added a new "Post-release model addition (0.16.0-post)" Key Point calling out GLM-5.2 and the longest-key-first substring matching pattern. Added [[entities/zhipu-ai]] to Relevant Entities. Added [[summaries/glm-5-2-model-support-with-verified-1m-context-window]] to Cross-References. Frontmatter: added `post-v0160` tag, added commit bff78a3 to sources, bumped `updated` to 2026-06-15. Confidence unchanged: high.
- **Registry updates**: `wiki/index.md` (added 1 entity row for [[entities/zhipu-ai]], 1 summary row for [[summaries/glm-5-2-model-support-with-verified-1m-context-window]]; bumped `hermes-agent` tags to include `zai, zhipu-ai`; bumped `hermes-model-catalog` tags to include `post-v0160`; statistics 43 → 45 pages, 15 → 16 entities, 10 → 11 summaries, 10 → 11 sources, 27 → 28 high confidence, 15 → 16 medium confidence), `wiki/log.md` (this entry).
- **Notes**:
  - The longest-key-first substring matching pattern in `agent/model_metadata.py` is the design mechanism that lets post-release model additions coexist with older variants. GLM-5.2's 1M context is matched before the generic `glm` 202K fallback, so older GLM-5, GLM-5.1, GLM-5v-turbo remain at 202,752. This is documented in the model-catalog page's Key Parameters and in the hermes-agent entity's "Model metadata extensibility" bullet.
  - Cross-link graph: the new summary links to [[concepts/hermes-model-catalog]], [[entities/zhipu-ai]], [[entities/hermes-agent]], [[entities/hermes-desktop-app]], [[concepts/hermes-quick-setup]], [[concepts/hermes-agent-loop]]. The new zhipu-ai entity links to [[entities/hermes-agent]], [[summaries/glm-5-2-model-support-with-verified-1m-context-window]], [[entities/hermes-desktop-app]], [[concepts/hermes-model-catalog]]. The three updated pages each gain inbound links from the two new pages. No orphan pages.
  - Confidence rationale: the summary is high because the source includes an empirical verification (needle-in-a-haystack at 789K tokens, zero errors, dated) plus a unit test pin. The zhipu-ai entity is medium because the company-level facts are inferred from a single source (commit bff78a3 + the `zai` plugin layout) without corroboration from Z.AI's own docs or model cards.
  - Plan vs. actual page count: the plan_new_pages pre-task listed 2 CREATE + 3 UPDATE pages plus index.md and log.md — exactly what was produced. No page-name drift from the plan (unlike some prior ingests that hit the 16-page plan-era name aliasing issue).
  - This worker (t_5eacb555) was blocked by the same environment-level permission issue documented in the t_c36470e1 and t_ab3253ce handoffs: the KB repo at /opt/llm-wiki is owned by uid 1000 (hostuser, mode 775) and the kb-ingestor process runs as uid 10000 (hermes), which is not in the hostuser group. Direct writes to /opt/llm-wiki and to /opt/llm-wiki/.git are denied. The apply_ingest.py script in this workspace handles the privileged execution. Until host configuration is fixed, all kb-ingestor ingest work follows this "stage to workspace, handoff to hostuser for commit" pattern.
  - Lint (planned): `kb_lint.py --kb-path /opt/llm-wiki` after this commit is expected to report 45 pages checked, 0 errors, 0 warnings, 0 orphans. The cross-link graph is closed: the new summary links to 6 existing pages, the new zhipu-ai entity links to 4 existing pages, and all 3 updated pages gain inbound links from the new pages.
