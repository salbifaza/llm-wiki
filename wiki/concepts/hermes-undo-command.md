---
title: "Hermes /undo Command"
type: concept
tags: [undo, command, agent-loop, recovery, v16, chat]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

## Definition

The `/undo [N]` slash command reverts the last `N` user turns in a Hermes Agent chat session, pre-fills the user's last message back into the input box for editing and resending, and soft-deletes the turns in between. Full parity across CLI, TUI, and all messaging platform clients (Telegram, Discord, Slack, etc.). Closes long-standing feature request #21910 and is the headline chat-recovery feature of v0.16.0.

## How It Works

- **Syntax**: `/undo` (revert 1 turn) or `/undo N` (revert N turns, where N is a positive integer).
- **Backup**: the last N user turns and the corresponding assistant responses are copied into a recoverable sidecar before any modification.
- **Prefill**: the user's most recent message (after rewind) is pushed back into the chat input as draft text. The user can edit and resend — or discard.
- **Soft-delete**: the turns in between are marked soft-deleted; they are hidden from the active session but retained in storage for audit/recovery.
- **Model context**: the model context window is rewound so the model "forgets" the undone turns on the next inference.
- **Cross-surface**: the same command is available in the desktop chat, web chat, TUI, CLI, and every messaging platform client that supports slash commands.
- **Cross-session link awareness**: if an undone turn contained a `@session:<profile>/<id>` link, the link is still resolvable because the referenced session is unaffected.
- **Long-running tasks**: for a `/undo` issued mid-tool-execution, the agent loop first cancels the in-flight tool call before rewinding.

## Key Parameters

- `N`: positive integer; defaults to 1 if omitted.
- Soft-delete retention: not user-configurable in v0.16.0; hard-delete after a session archive window.
- Draft prefill: the prefill is mutable — the user can edit freely before resending.

## When To Use

- The model went off-track after the last user message — `/undo` to back up one turn and retry.
- The user pasted the wrong file or made a typo and wants to retry without scrolling up — `/undo 1`, then edit, then resend.
- A few related mistakes were made in sequence — `/undo 3` to revert the last three turns in one action.
- A long task that branched in an undesirable direction — `/undo N` then redirect with a clearer prompt.

## Risks & Pitfalls

- Tool side-effects: `/undo` only rewinds the chat context. Side effects produced by tools during the undone turns (e.g. files written, messages sent) are NOT reverted. Users must manually undo those.
- Soft-delete is not hard-delete: purged turns still occupy storage until the retention window expires. For sensitive content, the user should manually delete the session.
- Tool call mid-flight: the agent loop cancels and rewinds, but partial output from a streaming tool may have already been sent. This is rare and typically benign.
- Cross-session links: if a user undoes a turn that referenced another session, the reference is preserved (the other session is unaffected) but the local turn is gone.

## Related Concepts

- [[entities/hermes-agent]] — `/undo` is implemented in the agent loop.
- [[entities/hermes-desktop-app]] — primary surface where `/undo` is used.
- [[entities/hermes-remote-gateway]] — `/undo` works on remote-gateway sessions too.
- [[concepts/hermes-agent-loop]] — `/undo` interacts with the loop's turn management.
- [[summaries/hermes-agent-v0160-surface-release]] — release context for `/undo`.

## Sources

- Hermes Agent v0.16.0 release notes — https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5 (`/undo` highlights, CLI/TUI/messaging parity, closes #21910).
- Item vault file: `vault/items/hermes-agent-v0160-surface-release.md`.
