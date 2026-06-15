---
title: "Hermes Trading Automation"
type: concept
tags: [trading-automation, finance, discord, mcp, automation, emerging]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: medium
---

## Definition

**Hermes trading automation** is the pattern of using Hermes Agent as the reasoning and execution layer in front of a brokerage or exchange API, with a chat surface (Discord, Telegram, etc.) as the human-facing interface and a configurable risk profile as the policy boundary. In the June 13, 2026 community thread, a user reported building a **Discord-interfaced options trading bot** that exposed three named risk tiers — *safe*, *risky*, and *very risky* — and was claimed to be profitable within the first day of operation. The pattern is a worked example of Hermes sitting between a chat channel and a financial API, with risk-tier metadata acting as the human-controlled governor on what the agent is allowed to execute.

## How It Works

The pattern has four moving parts, connected through Hermes:

1. **Chat interface (Discord, Telegram, or similar).** The user issues trade intents in plain language. The chat surface is the only UI — no bespoke trading dashboard is built.
2. **Hermes agent loop.** The agent interprets the intent, classifies it against the active risk tier, fetches relevant market data, and decides whether (and how) to execute. The classification step is the policy boundary.
3. **MCP / tool bridge to the broker API.** Hermes calls the broker's API through an MCP server or a custom skill. The bridge translates Hermes's tool calls into the broker's authentication, order, and position-management endpoints.
4. **Risk tier as policy.** The three risk tiers (safe / risky / very risky) gate what kinds of orders the agent is allowed to submit. "Safe" would default to cash-secured puts on liquid underlyings; "risky" might allow spreads with defined but larger max-loss; "very risky" might allow undefined-risk positions, leveraged ETFs, or short-dated options. The tier is set per-session or per-user and is the only thing the human has to remember to configure.

Hermes handles the rest: position sizing from the user's account balance, order routing, fill confirmation back to the Discord channel, and a log of the reasoning for each trade. The user gets a chat-based, risk-bounded execution surface without writing a trading platform.

## Key Parameters

- **Risk tier count and definition.** The June 13 example uses three tiers. Two tiers (conservative / aggressive) or four (adding "experimental" or "learning") are equally valid; the important property is that tiers are *named*, *discrete*, and *human-readable*.
- **Broker API surface.** Options vs. equities vs. crypto have very different API surfaces. The Discord-Hermes pattern is broker-agnostic — the broker is a tool, the chat is the interface, Hermes is the policy.
- **Authentication model.** Hermes needs API keys with trade permissions for the broker, and bot tokens for the chat platform. Keys are stored in a vault (Bitwarden / `.env` / Hermes's own secret store) — *never* in the chat surface or in a skill file. See the local-inference page's security note for the analogous pattern.
- **Position-sizing rules.** The tier alone is not enough; the agent also needs to know the account size, the per-trade maximum loss, and the maximum open-position count. These are usually skill-level parameters, not chat-level.
- **Paper trading mode.** A first-class toggle: route the same intents to a paper-trading endpoint instead of a live one. This is the safest way to validate the tier definitions before turning on real money.
- **Reasoning log.** Every trade should be persisted with: the user's prompt, the tier that was active, the agent's reasoning, the order submitted, and the fill (or rejection). This is the audit trail and the basis for later policy refinement.

## When To Use

- **Use this pattern when** you want a conversational surface over a broker API, you trust the chat-channel authentication model (i.e. the chat is yours / private), and you have the discipline to set a risk tier *before* each session rather than overriding it in the moment.
- **Especially suited to** options strategies that require multi-leg construction (defined-risk spreads, iron condors, etc.) — these are tedious to enter by hand and are a natural fit for an agent that can name the strategy and let Hermes build the legs.
- **Skip the pattern when** the chat surface is shared (a server with non-trusted users), when the underlying broker does not support paper trading, or when the user does not have the regulatory standing to execute the strategies the tiers permit. None of these are Hermes-side limitations; they are policy and platform limitations.

## Risks & Pitfalls

- **The "profitable day one" claim in the June 13 thread is unverified.** A single anecdotal report from a single user is not a backtest. The wiki does not endorse the trading strategy; the pattern is what's worth documenting, not the P&L.
- **Tier definitions are a single point of failure.** A bug in the tier classifier that escalates a "safe" intent to a "very risky" execution is a real money bug. Tier classification logic should be unit-tested and version-controlled like any other policy file.
- **Latency matters.** Hermes reasoning over a multi-step plan adds latency versus a click-to-trade. For illiquid options or fast-moving names, the price observed by the agent may not be the price filled. A slippage budget per tier is a sensible parameter.
- **API key exposure.** A Hermes install with trade-permission broker API keys is a high-value target. Follow the same discipline as the local-inference deployment page: keys in a vault, never in a skill file or in chat history, and rotate on a schedule.
- **Regulatory.** Algorithmic / agentic trading is regulated differently in different jurisdictions. Hermes is a tool; the user is responsible for the legal posture of the strategy. The Discord-as-UI pattern is a natural audit trail (every intent is a chat message) but is not a substitute for compliance.
- **No published guide.** The June 13 example is a single Reddit comment. The pattern is documented here as a *reference architecture* — implementations will vary, and the canonical source is still the original thread.

## Related Concepts

- [[concepts/hermes-agent-loop]] — the underlying loop that interprets intents, classifies them, and dispatches to tools.
- [[concepts/hermes-skills-system]] — the substrate for the broker-specific skill; the MCP bridge to the broker is one skill among many.
- [[concepts/hermes-infrastructure-automation]] — the sibling pattern from the same thread, where the external service is a personal infrastructure rather than a broker.
- [[concepts/community-discovery-surfaces]] — the discovery surface that surfaced this use case; the June 13 thread is the first time this pattern was reported in the wiki's tracked sources.
- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures all four use cases from the same thread.
- [[concepts/hermes-non-developer-devops]] — the pattern from the same thread for non-developer users; trading automation is the financial analog.
- [[concepts/hermes-vibe-coding-projects]] — the pattern from the same thread for ad-hoc personal tools; trading automation is the higher-stakes sibling of vibe coding.

## Sources

- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures the four use cases from the June 13, 2026 community thread; the trading-automation section is the primary source for this page.
- *r/hermesagent Friday check-in thread* (June 13, 2026) — `r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`. The canonical primary source for the trading-automation pattern (a single anonymous user's report of a Discord-interfaced options trading bot with three named risk tiers).
