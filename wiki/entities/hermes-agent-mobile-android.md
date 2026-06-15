---
title: "Hermes Agent Mobile Android (Community App by u/dorugamer)"
type: entity
tags: [android, mobile, community, app, local-inference, pre-release, emerging]
created: 2026-06-14
updated: 2026-06-14
sources: ["https://www.reddit.com/r/hermesagent/comments/1u3iscw/hermes_agent_mobile_fully_local_android_app", "https://play.google.com/store/apps/details?id=hermes.agent.mobile"]
confidence: medium
---

## Overview

**Hermes Agent Mobile** is a community-developed native Android application that runs the full Hermes Agent stack on-device. The project is led by Reddit user u/dorugamer and is currently distributed as a pre-release build on the Google Play Store. It is a third-party effort, not an official Nous Research product.

The app's purpose is to make the Hermes agent usable from a phone — anywhere, without depending on a remote host. It ships the full agent (Python runtime, tools, session store) embedded in a Linux rootfs, with a WebView-based user interface. It also supports a hybrid mode that connects to an existing Hermes server when on-device inference is not desired or not possible.

## Characteristics

- **Native Android package.** Distributed via the Google Play Store (pre-release / early-access track) under the package id `hermes.agent.mobile`. Real APK install on stock Android, not a wrapper around a Termux install.
- **Full Hermes stack on-device.** Bundles the Python runtime, Hermes tool layer, and session store inside a Linux rootfs that the app runs in-process. The user does not need to install Termux, proot, or any companion tool.
- **WebView UI.** A web-rendered chat surface (no native UI toolkit), which keeps the front-end small and lets the developer iterate on the chat experience quickly.
- **Dual execution modes.**
  - *Local on-device mode* — inference runs entirely on the phone. The developer notes that 2B and 4B parameter models can run on powerful Android hardware.
  - *Remote mode* — the mobile app acts as a client to an existing Hermes server (laptop, homelab, hosted instance), reusing the same agent surface.
- **Always-on agent.** Because the agent is on the phone, it can be invoked from notifications, automations, or context-aware triggers without a server round-trip.
- **Pre-release status.** The Play Store listing is an early-access / pre-release build. Expect rough edges, breaking changes, and limited model compatibility.

## How to Use

Pre-release, so treat the install as experimental.

1. **Install.** Open the Google Play Store listing at `https://play.google.com/store/apps/details?id=hermes.agent.mobile` and join the early-access program. Install the APK on a recent Android phone (the developer flags 2B/4B inference as workable on "powerful" devices; do not expect usable speeds on low-end hardware).
2. **Pick a mode on first run.** Choose between *Local on-device* (downloads a model to run on the phone's CPU/GPU) or *Remote* (paste the URL and credentials of an existing Hermes server). Remote mode is the safer starting point if you already have a Hermes install elsewhere.
3. **Start a session.** Chat is exposed through the WebView UI; the local session store survives app restarts. Commands and tool calls behave the same as a desktop Hermes session.
4. **Switch modes later.** Both modes share the same session/UI surface, so you can move a conversation from local to remote (or back) without losing context.

## Related Entities

- [[entities/hermes-agent]] — the underlying agent this app packages for Android.
- [[concepts/mobile-agent-deployment]] — the deployment pattern (embedded Linux rootfs, dual local/remote mode) that this app is the first concrete instance of.
- [[summaries/hermes-agent-mobile-android]] — the Reddit announcement and Play Store listing this entity is sourced from.

## Source Metadata

- **Type:** community project (third-party Android app, not an official Nous release)
- **Developer:** u/dorugamer on Reddit
- **Distribution:** Google Play Store pre-release (`hermes.agent.mobile`)
- **First seen by KB:** 2026-06-14
- **Confidence:** medium — pre-release build, single developer, no public source repository linked from the announcement. Treat capability claims as the developer's own report until corroborated.
