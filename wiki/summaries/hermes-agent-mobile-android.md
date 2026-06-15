---
title: "Summary — Hermes Agent Mobile (Fully Local Android App)"
type: summary
tags: [reddit, android, mobile, community, pre-release]
created: 2026-06-14
updated: 2026-06-14
sources: ["https://www.reddit.com/r/hermesagent/comments/1u3iscw/hermes_agent_mobile_fully_local_android_app", "https://play.google.com/store/apps/details?id=hermes.agent.mobile"]
confidence: medium
---

## Key Points

- A community developer (Reddit user u/dorugamer) is building a native Android app that runs the **full Hermes Agent stack on-device** — Python runtime, tools, and session store are all embedded in a Linux rootfs that ships inside the APK.
- The user interface is a **WebView-based chat surface**, which keeps the front-end small and lets the developer iterate quickly.
- The app supports **two execution modes** in the same UI:
  - *Local on-device inference* — a quantized 2B/4B class model runs entirely on the phone.
  - *Remote connection* — the app acts as a client to an existing Hermes server (laptop, homelab, hosted box).
- The developer notes that **2B and 4B parameter models can run on powerful Android phones**. Older or low-end devices should default to remote mode.
- The app is distributed as a **pre-release build on the Google Play Store** (`hermes.agent.mobile`). It is a third-party project, not an official Nous Research product.
- The release is a **new deployment surface for Hermes Agent** — previously the agent was a server/desktop tool; this is the first packaged mobile client that does not require Termux, proot, or a manual Linux setup.
- **Confidence: medium.** Pre-release, single-developer, no public source repository linked from the announcement. Capability claims are the developer's own report until corroborated.

## Relevant Concepts

- [[concepts/mobile-agent-deployment]] — the deployment pattern (embedded rootfs, WebView UI, dual local/remote mode) that the app is the first concrete instance of.
- [[concepts/hermes-agent-loop]] — the underlying agent loop the app packages; the mobile deploy is a packaging of the same loop the desktop and server clients expose.
- [[concepts/hermes-skills-system]] — relevant because the embedded rootfs is what determines which skills are usable offline; skills that need network or heavy native deps may not be available in local mode.
- [[concepts/hermes-multi-agent-workflow]] — the broader orchestration pattern the mobile app can plug into as one of several agents.

## Source Metadata

- **Source 1: Reddit post.**
  - URL: `https://www.reddit.com/r/hermesagent/comments/1u3iscw/hermes_agent_mobile_fully_local_android_app`
  - Subreddit: `r/hermesagent`
  - Author: u/dorugamer
  - Type: community announcement
- **Source 2: Google Play Store listing.**
  - URL: `https://play.google.com/store/apps/details?id=hermes.agent.mobile`
  - Package id: `hermes.agent.mobile`
  - Distribution: pre-release / early-access
- **Date first seen by KB:** 2026-06-14
- **Item file:** `/opt/data/.hermes/profiles/kb-orchestrator/vault/items/hermes-agent-mobile-android.md`
- **Score at intake:** 83/100 (novelty 24 · confidence 14 · scope 18 · version 15 · clarity 12)
