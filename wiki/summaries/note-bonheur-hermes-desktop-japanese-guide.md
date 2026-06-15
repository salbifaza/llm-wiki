---
title: "Source Summary — Hermes Agent Desktop App Complete Guide (bonheur, note.com, June 2026, Japanese)"
type: summary
tags: [summary, source-summary, desktop, japanese, i18n, beginner-guide, community, pricing, scheduler, sub-agents, skills]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://note.com/unique_shrew8980/n/nd6bcdf001c6a"
confidence: medium
---

# Source Summary — Hermes Agent Desktop App Complete Guide (bonheur, note.com, June 2026, Japanese)

## Key Points

- This is the **first Japanese-language beginner's guide** to the [[entities/hermes-desktop-app]] published on note.com by user `bonheur` (ボヌール). The article is dated to early June 2026 and positions itself as a 2026-06 時点 (as of June 2026) complete guide for non-technical Japanese readers.
- The article's framing claim is that the desktop app removes the only real barrier that kept non-engineers out of [[entities/hermes-agent]]: the requirement to use a terminal. With the desktop app, "インストールからセットアップまで、コマンドを一行も打たずに済む" (you can go from install to setup without typing a single command).
- The article's **version number is flagged as a discrepancy**: it claims the desktop app launched with **v0.15.2** on 2026-06-02, but the official v0.16.0 release notes (tagged 2026-06-05) are the canonical source for the desktop app's launch. The community guide is recorded at **medium confidence** rather than low because the desktop-app facts it describes (installer, wizard, model picker, skill system) are independently corroborated by the v0.16.0 release notes — only the version label is contested.
- **Pricing in JPY** (a new data point not in the official release notes): the article breaks down total cost-of-ownership in yen for Japanese readers.
  - Hermes Agent core: **$0** (MIT-licensed, free and open-source).
  - Local model (Ollama, Hermes 3 405B free tier, etc.): **$0** plus electricity (claimed <¥500/month for a home PC).
  - Paid models (Claude, GPT-4o, etc.): provider list price.
  - Hosting on a home PC: electricity only.
  - Hosting on a VPS: ¥1,000–3,000/month.
  - Hosting on Railway / Render: $5–10/month.
  - Indicative total monthly cost: <¥1,000 (free models only), ¥3,000–8,000 (individual heavy use), ¥5,000–15,000 (5–10 person team).
  - **Nous Portal subscription** is described as 4-tiered: **Free / Plus / Super / Ultra** (credit allowance and model-access range scale up by tier; full tier table is on the official site, not reproduced in the article).
- **First-run wizard detail** (operational step-by-step, useful for the [[concepts/hermes-quick-setup]] page):
  1. Select an AI model — the article explicitly recommends starting with a **free model**.
  2. Select a runtime environment — recommends starting with **local**.
  3. Agent detail settings — defaults are fine.
  4. Connect messaging platforms — deferrable.
  5. Enable tools (web search, image generation, etc.) — deferrable.
  The article is explicit that steps 4 and 5 are "後から変更・追加可能" (changeable/addable later), which is the same deferrable-post-install pattern documented in the v0.16.0 release notes.
- **Persistent memory** ([[concepts/hermes-skills-system]]): the article describes memory as "ローカルのMarkdownファイルとSQLiteデータベース" (local Markdown files plus a SQLite database), emphasizing that storage is on the user's own PC rather than in a cloud. It gives the concrete example that "毎月の報告書は箇条書きで、数字はすべて前月比で表記して" (monthly reports in bullet form, with all numbers as month-over-month deltas) is a one-time instruction that the agent then applies to all subsequent reports.
- **Natural-language scheduler** (a feature name not used in the official v0.16.0 release notes): users can describe a schedule in Japanese and the agent handles the cron wiring. Example commands:
  - "毎週月曜の朝7時に今週のニュースをまとめてメールして" (every Monday at 7am, summarize this week's news and email it).
  - "毎朝始業前に今日のスケジュールと優先タスクをLINEに通知して" (every morning before work, send today's schedule and priority tasks to LINE).
  - "月末最終営業日に今月の経費集計を作って経理にメールして" (on the last business day of the month, build this month's expense summary and email it to accounting).
  - "毎日23時に今日の作業ログを要約してNotionに記録して" (every day at 23:00, summarize today's work log and post it to Notion).
- **Sub-agents** ([[concepts/hermes-agent-loop]]): the article describes a "subordinate" model in which a large task is split across multiple sub-agents that run in parallel and merge results. Concrete example: "競合5社の今月の動向を調べて比較レポートにまとめて" (research 5 competitors' activity this month and produce a comparison report) is executed by 5 sub-agents running concurrently and synthesizing the result.
- **300+ models** via Nous Portal: the article claims 300+ AI models are reachable through Nous Portal, naming GPT-4o (OpenAI), Claude (Anthropic), and Gemini (Google) as the headline third-party options, plus Ollama / vLLM for local. This is consistent with [[concepts/hermes-model-catalog]]'s catalog-based model selection.
- **Self-improvement skill system** ([[concepts/hermes-skills-system]]): the article describes the "自己改善ループ" (self-improvement loop) as Hermes's defining feature.
  - Mechanism: after a complex task uses a tool 5+ times, the working procedure is auto-extracted into a `SKILL.md` file.
  - On the next invocation of the same task, the skill is read in and the procedure is replayed.
  - The article emphasizes **SKILL.md portability**: skills written for Claude Code (Anthropic) and Cursor can be used as-is in Hermes. This is a useful community-level cross-tool point that the wiki's hermes-skills-system page does not currently cover.
  - **Curator** (v0.12.0+): skills unused for 30+ days get a `stale` flag; skills unused for 90+ days are classified as `archive` candidates. This corroborates the v0.16.0 release-notes claim that curator pruning is enabled with usage tracking.
- **22 messaging-platform integrations**: the article lists 22 supported platforms. It explicitly highlights **LINE** (the dominant Japanese chat app) as the headline Japan-market integration. Other named platforms: Slack, Microsoft Teams, Telegram, Discord, WhatsApp, Signal, plus email. The setup is a one-time `hermes gateway` configuration. This adds Japan-specific context to the v0.16.0 release-notes coverage of [[entities/hermes-remote-gateway]].
- **v0.15-area features** (the article's claim is that these are part of the v0.15.x series; the wiki treats them as part of the v0.16.0 surface release because that's when they became generally documented in the official release notes):
  - **Kanban system** (v0.13.0+): state machine `To Do → In Progress → Done`; crashed sub-agents have their tasks auto-reassigned to another agent; "ゾンビ検知機能" (zombie detection) automatically excludes non-responsive agents. This is consistent with the [[concepts/hermes-multi-agent-workflow]] page's coverage of the multi-agent Kanban board.
  - **Session-search speedup**: the article claims a 4,500× speedup (figure attributed to an "official announcement") for past-conversation lookup. The wiki does not yet have a dedicated `concepts/session-search` page; this is a candidate for a follow-up ingest that targets session-search internals.
  - **Skill Bundles** (v0.15+): skills are managed and distributed as bundles (e.g. "経理業務向けスキルパック" — bookkeeping skill pack, "営業レポート自動化パック" — sales-report automation pack). Progressive disclosure minimizes token usage. The wiki's hermes-skills-system page should be updated to mention bundles as a packaging unit.
- **Comparison table** (one of the article's most-cited sections): the article compares Hermes Agent against **OpenClaw** and **LangChain**.
  - **OpenClaw** — very easy setup, strong GUI automation, but no self-learning loop. Positioned as "まず動かしたい" (just get it running) for users who don't need a long-term self-improving agent.
  - **LangChain** — a parts library, requires programming. Developer-oriented.
  - **Hermes Agent** — self-learning loop + always-on. Positioned for users who will do the same kind of work every day and want the agent to get better at it.
- **Target user profile** (per the article): daily-repeating-work business users, privacy-conscious users with confidential data (because memory is local), long-term users who value the "育てる" (nurturing) concept, and users who want to mix multiple AI models.
- **First 3 recommended tasks** for new users: (1) "昨日の主要ニュースをまとめて教えて" (summarize yesterday's top news — tests web search), (2) "来週の月曜から金曜、毎日朝8時に今日の天気を教えて" (every weekday morning at 8am, tell me today's weather — tests the scheduler), (3) "私の仕事はマーケティングで、レポートは箇条書きで短くまとめてほしい" (my work is marketing, summarize reports in short bullet form — tests persistent-memory preferences).

## Relevant Concepts

- [[entities/hermes-desktop-app]] — the entity the article is primarily a beginner's guide to.
- [[concepts/hermes-quick-setup]] — the first-run wizard described step-by-step in the article.
- [[concepts/hermes-skills-system]] — the self-improvement loop and SKILL.md portability claim.
- [[concepts/hermes-model-catalog]] — the 300+ model reachability claim.
- [[concepts/hermes-multi-agent-workflow]] — sub-agent delegation and Kanban state machine.
- [[concepts/hermes-i18n]] — Japanese is the second community language after the v0.16.0 Simplified Chinese baseline.
- [[concepts/hermes-agent-loop]] — the per-agent execution loop that powers sub-agent delegation.

## Source Metadata

- **Type:** Community tutorial / beginner's guide.
- **Publication:** note.com (Japanese creator-economy platform).
- **Author:** `bonheur` (@unique_shrew8980), self-described as ボヌール. No official Nous Research affiliation.
- **Date:** Published early June 2026 (article title says 2026年6月最新 = "as of June 2026"). The article references a 2026-06-02 desktop preview release.
- **Primary URL:** https://note.com/unique_shrew8980/n/nd6bcdf001c6a
- **Vault item:** `desktop-guide-japanese-note` (score 72/100, status `approved`, path `ingest_new`).
- **Confidence on Desktop feature descriptions:** medium. The article's features map cleanly onto the v0.16.0 release-notes catalog (installer, wizard, fuzzy picker, skill system, scheduler, sub-agents, gateway), but the article is a single third-party source with no Nous Research review, and the version number (v0.15.2) conflicts with the official v0.16.0 launch date (2026-06-05).
- **Confidence on JPY pricing:** medium. The pricing is consistent with the model-cost / hosting-cost breakdown in the v0.16.0 release notes and the tentenco Medium overview, but specific JPY amounts are the author's own estimates and are sensitive to exchange rates and provider price changes.
- **Confidence on SKILL.md cross-tool portability:** medium. The article asserts SKILL.md works in Claude Code and Cursor as-is; the wiki cannot independently verify this against Nous Research documentation and the claim should be re-checked against upstream source.
- **Scope note:** This summary is the canonical first-pass synthesis for the Japanese-language source. The detailed Desktop-UX coverage that the v0.16.0 surface release and the `hermes-desktop-community-feedback` ingest provide in English is complemented by this source's Japan-specific lens (LINE, JPY pricing, Japanese-language scheduler commands, target-user framing for Japanese business users).
- **Discrepancy flagged:** The article claims **v0.15.2** as the desktop launch version (2026-06-02). The official v0.16.0 release notes are dated 2026-06-05 and are the canonical record of the desktop-app launch. The wiki treats v0.16.0 as authoritative; the v0.15.2 label in this source is most likely a community-writer error or a misreading of a pre-release tag.
