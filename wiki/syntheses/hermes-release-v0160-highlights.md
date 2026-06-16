---
title: "Hermes Release v0.16.0 Highlights"
type: synthesis
tags: [release, highlights, v16, surface-release, themes, docker]
created: 2026-06-14
updated: 2026-06-15
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
  - "https://github.com/NousResearch/hermes-agent/pull/46487"
confidence: high
---

## Comparison

A cross-cutting analysis of the v0.16.0 release themes, organized by impact area:

| Theme | Headline changes | Significance |
|---|---|---|
| **Surface expansion** | [[entities/hermes-desktop-app]], [[entities/hermes-dashboard]], [[entities/hermes-remote-gateway]] | Brings Hermes to non-CLI users; multi-machine, multi-profile workflows become first-class. |
| **Onboarding & accessibility** | [[concepts/hermes-quick-setup]], [[concepts/hermes-i18n]] Simplified Chinese, [[concepts/hermes-model-catalog|fuzzy model picker]] everywhere | Lower bar to first message; new markets (Chinese users) become addressable. |
| **Chat UX improvements** | [[concepts/hermes-undo-command]], status-bar model picker, drag-and-drop, YOLO toggle, Cmd+K palette, session hygiene | The day-to-day chat experience is materially better. |
| **Skills system overhaul** | Leaner default skills ([[concepts/hermes-skills-system]]), `environments:` gate, NVIDIA/skills tap, curator pruning, bundled → optional | The default install is sharper; curation workflow is now first-class. |
| **Multi-agent & kanban** | Cross-profile `@session` links, concurrent multi-profile sessions, delegation `max_spawn_depth` uncapped | The multi-agent workflow ([[concepts/hermes-multi-agent-workflow]]) becomes more capable and more parallel. |
| **Performance & reliability** | Hourly catalog refresh, compact `read_file`, session optimization for long contexts, progressive tool disclosure, supermemory session-level ingest | Faster, cheaper, more scalable sessions. |
| **Security & stability** | CVE-2026-48710 (Starlette BadHost) pinned, SSRF hardening, credential stripping in logs, OAuth refresh token rotation, WebSocket ticket re-mint, Dashboard Docker regression fix (PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487)) | Production-readiness posture is raised; Docker named-profile deployments no longer hit an empty dashboard on reroute. |
| **Model catalog expansion** | New models: `deepseek-v4-flash`, `MiniMax-M3` (1M context), `qwen3.7-plus`, `gemini-3.5-flash`; multi-endpoint provider grouping | More model choice; longer-context sessions possible (1M). |
| **Breaking changes** | Spotify skill → plugin, Linear skill → MCP install, `webhook-subscriptions` + `native-mcp` consolidated into `hermes-agent`, removed empty category markers, removed `kanban-codex-lane` skill | Migration required for users on removed skills. |

## Analysis

v0.16.0 is the largest non-breaking release in Hermes Agent's history. The release is intentionally named "The Surface Release" — every major change is a new or improved surface. Three threads run through the release:

1. **From CLI-only to multi-surface**. The headline ([[entities/hermes-desktop-app]], [[entities/hermes-dashboard]]) plus the ([[entities/hermes-remote-gateway]]) means Hermes is no longer a terminal-only tool. This is a strategic bet that the user base wants a GUI.

2. **Curation over breadth**. The [[concepts/hermes-skills-system]] overhaul (leaner default, bundled → optional, `environments:` gate, NVIDIA/skills tap, curator pruning) reflects a maturity inflection: rather than adding more skills, the project is improving the *signal-to-noise* of the existing set. Curator pruning with usage tracking is a long-term operational lever.

3. **Multi-agent as a first-class pattern**. Cross-profile `@session` links, concurrent multi-profile sessions, and uncapped delegation depth all push the [[concepts/hermes-multi-agent-workflow]] from a clever pattern into a supported use case. The Tonbi's AI Garage demo (see [[summaries/hermes-multi-agent-workflow-overview]]) is the proof point: 16 wiki pages produced by a coordinated agent fleet.

**Breaking changes to watch for**: the Spotify skill → plugin migration, the Linear skill → MCP install migration, and the consolidation of webhook-subscriptions + native-mcp into the main hermes-agent skill. Existing users on these skills need to migrate.

**Production-readiness**: the security work (CVE patch, SSRF hardening, credential stripping, OAuth refresh rotation, WebSocket ticket re-mint) plus the post-release Dashboard Docker regression fix (PR [#46487](https://github.com/NousResearch/hermes-agent/pull/46487), see [[entities/hermes-dashboard]] > Risks & Pitfalls) is significant and signals a project that is now ready to be deployed against sensitive data, including in the published Docker image (`HERMES_HOME=/opt/data`).

**What's missing**: still no built-in Traditional Chinese, Japanese, or any other locale — only English and Simplified Chinese. No community-translation mechanism. No public roadmap for the next release.

## Recommendations

- **Upgrading from v0.15.x**:
  - If you use the Spotify or Linear skills, migrate to the plugin (Spotify) or `hermes mcp install linear` (Linear) before upgrading.
  - If you depended on the removed `webhook-subscriptions` or `native-mcp` skills, they are now part of the main `hermes-agent` skill.
  - Pin Starlette >=1.0.1 (the CVE-2026-48710 patch).
  - Audit your installed skills — many niche skills are now optional and must be explicitly installed.
- **New deployments**:
  - Start with the [[entities/hermes-desktop-app]] for end-users.
  - Use the [[entities/hermes-dashboard]] for admin work.
  - Wire up the [[entities/hermes-remote-gateway]] if you have multiple machines.
  - Run the [[concepts/hermes-quick-setup]] wizard for the first user.
- **Multi-agent projects**:
  - Adopt the [[concepts/hermes-multi-agent-workflow]] pattern with a shared Kanban board.
  - Use cross-profile `@session` links for inter-agent communication.
  - Cap delegation `max_spawn_depth` per profile (the v0.16.0 default is uncapped) to control cost.
- **Curators**:
  - Review usage stats before pruning built-in skills.
  - Update the `skills.sh.json` sidecar with real category labels.
  - Document the deprecation notice before removing any built-in skill.

## Pages Compared

- [[entities/hermes-agent]] — the platform.
- [[entities/hermes-desktop-app]] — headline new surface.
- [[entities/hermes-dashboard]] — web admin.
- [[entities/hermes-remote-gateway]] — multi-machine glue.
- [[concepts/hermes-model-catalog|fuzzy model picker]] — cross-surface picker.
- [[concepts/hermes-skills-system]] — overhauled skills system.
- [[concepts/hermes-undo-command]] — chat recovery.
- [[concepts/hermes-i18n]] — Simplified Chinese.
- [[concepts/hermes-quick-setup]] — onboarding.
- [[concepts/hermes-agent-loop]] — the loop.
- [[concepts/hermes-multi-agent-workflow]] — the multi-agent pattern.
- [[concepts/hermes-model-catalog]] — model discovery.
- [[summaries/hermes-agent-v0160-surface-release]] — release summary.
- [[summaries/hermes-multi-agent-workflow-overview]] — workflow demo.
