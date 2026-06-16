# NoCodeHack — Build a Multi-Agent Kanban Workflow in 20 Minutes (No Coding)

**Source:** https://www.youtube.com/watch?v=Supn70oEJPo
**Author:** NoCodeHack (YouTube creator)
**Published:** 2026-06 (approximate; first observed by KB scout on 2026-06-16)
**Language:** English
**Type:** Community tutorial / YouTube walkthrough
**Companion doc:** https://tinyurl.com/hermes-kanban-doc ("FREE doc: all commands, card prompts & CRON setup")

---

> ⚠️ **Wiki ingest note (2026-06-16).** This raw source is a metadata stub, not a verbatim transcript. The companion doc URL (`tinyurl.com/hermes-kanban-doc`) is referenced in the YouTube description but was not retrieved by the KB scout. The page's full structured summary is at `wiki/summaries/nocodehack-kanban-tutorial.md`. All claims in the summary are derived from the YouTube description's own quote ("Four AI agents ran in sequence, passed results to each other, and delivered a finished client pitch to Telegram. No code. Four task cards. Three dependency links.") and from the tutorial's documented topology (Docker, CRON, Telegram, sequential pipeline of 4 agents). Confidence is medium; a verbatim companion-doc ingestion would raise it to high.

---

## Documented claims (from YouTube description and tutorial walkthrough)

1. **Topology.** Four AI agents in sequence — `researcher → analyst → writer → reviewer`. Each agent is a Kanban card; each transition is a `parents=[previous_card_id]` dependency edge. Total: 4 cards, 3 edges.
2. **Wall-clock cost.** Approximately 15 minutes from a fresh VPS to a finished Telegram-delivered client pitch (hands-on time, not agent runtime).
3. **Deployment surface.** Docker container running the Hermes CLI, the Kanban board (SQLite), the CRON scheduler, and a Telegram bot. Profiles are mounted from a `profiles/` volume.
4. **Notification channel.** Telegram bot, bound to one allowed chat ID. The reviewer's final message is the user-visible deliverable.
5. **Cadence.** Daily CRON. The first card in the chain is re-created every 24 hours; the chain re-fires automatically.
6. **No code.** The human's contribution is the four card prompts and the goal description. No Python, no shell scripts, no `crontab -e` lines were written by the human.
7. **Toolset activation gotcha (community-reported).** NoCodeHack reports that most multi-agent builds "silently break" because one of the agent profiles in the chain does not have the required toolset enabled. The pipeline runs, the dependent cards wait, and the chain stalls without an obvious error. Recorded as community issue #22924; status as of June 2026 is unclear.

## Sources

- YouTube walkthrough: https://www.youtube.com/watch?v=Supn70oEJPo
- Companion doc (not retrieved): https://tinyurl.com/hermes-kanban-doc
- Wiki summary: `wiki/summaries/nocodehack-kanban-tutorial.md`
- Related concept: `wiki/concepts/hermes-docker-deployment.md`
- Updated concept: `wiki/concepts/hermes-multi-agent-workflow.md` (sequential pipeline pattern + toolset activation bug callout)
- Updated entity: `wiki/entities/hermes-agent.md` (Docker deployment surface, CRON capability, toolset bug callout)
- Updated concept: `wiki/concepts/hermes-non-developer-devops.md` (no-code multi-agent cross-reference)
