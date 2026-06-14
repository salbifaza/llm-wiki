---
title: "NVIDIA DGX Spark — Official Playbook for Hermes Agent with Local Models"
type: summary
tags: [nvidia, dgx-spark, ollama, local-inference, playbook, telegram, security]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://build.nvidia.com/spark/hermes-agent"
confidence: high
---

# NVIDIA DGX Spark — Official Playbook for Hermes Agent with Local Models

## Key Points

- **Official NVIDIA playbook published** at `https://build.nvidia.com/spark/hermes-agent`, walking through running Hermes Agent on DGX Spark hardware backed by a local model.
- **Positioned as a recommended tool** for NVIDIA's local-inference platform; Hermes is now listed alongside NemoClaw, Isaac Sim, and vLLM in NVIDIA's DGX Spark playbook library.
- **Target hardware: NVIDIA DGX Spark** — GB10 Grace Blackwell SoC, 128 GB unified memory, up to 1 PFLOPS, small always-on desktop form factor, Linux.
- **Reference model: `qwen3.6:27b`** served by [[entities/ollama]] on loopback, fits in 128 GB and is a good speed/quality balance for the workstation class.
- **5-step deployment flow** (canonical DGX Spark pattern):
  1. Install [[entities/ollama]] on the host.
  2. Pull the model (`ollama pull qwen3.6:27b`).
  3. Install Hermes Agent and point it at the local Ollama endpoint.
  4. Configure a Telegram bot with a single allowed chat ID for remote access.
  5. Run Hermes and the bot as supervised background services.
- **Use cases called out in the playbook:**
  - Personal AI assistant, always on, no per-token cost.
  - Multi-step automation — recurring tasks, code review, data pulls.
  - Cron-scheduled checks — nightly reports, repository scans, alert digests.
- **Security guidance (explicit in the playbook):**
  - Bind [[entities/ollama]] to `127.0.0.1` only; never expose the model endpoint to the LAN.
  - Restrict the Telegram bot to one allowed chat ID; ignore messages from anyone else.
  - Run all services as supervised system processes (systemd-style) so a reboot recovers the stack.
- **Rollback procedure documented** — stop the services, remove the systemd unit, uninstall Hermes, `ollama rm` the model. Lets the workstation be returned to a clean state.
- **Risk assessment: Medium** — local-inference deployments are powerful but have a security footprint (local endpoint, messaging bot) that needs care.
- **Enterprise credibility signal** — this follows NVIDIA/skills becoming a default trusted tap in the Skills Hub (v0.16+), and is consistent with a broader pattern of NVIDIA officially endorsing Hermes for local AI workloads.

## Relevant Concepts

- [[concepts/hermes-local-inference-deployment]] — the architectural pattern the playbook instantiates (local model, loopback bind, supervised services, restricted messaging)
- [[entities/nvidia]] — the platform partner who published the playbook and curates the trusted Skills Hub tap
- [[entities/nvidia-dgx-spark]] — the hardware the playbook is written for
- [[entities/ollama]] — the local model runtime the playbook's example deployment uses

## Source Metadata

- **Type:** Official vendor playbook (NVIDIA build.nvidia.com)
- **Author:** NVIDIA
- **URL:** https://build.nvidia.com/spark/hermes-agent
- **Date observed:** 2026-06-14
- **Score:** 87/100 (novelty 23 · confidence 20 · scope 16 · version_relevance 15 · clarity_gain 13)
- **Linked Kanban tasks:** t_74a90f8e, t_2683c37a, t_fa0b430d, t_f952abe0, t_5672ee68
