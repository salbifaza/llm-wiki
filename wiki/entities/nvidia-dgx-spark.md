---
title: "NVIDIA DGX Spark"
type: entity
tags: [nvidia, dgx-spark, hardware, gb10, grace-blackwell, local-inference, workstation]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://build.nvidia.com/spark/hermes-agent"
confidence: high
---

# NVIDIA DGX Spark

## Overview

NVIDIA DGX Spark is a compact desktop AI workstation based on the GB10 Grace Blackwell SoC, designed to bring data-center-class local inference into a small, always-on form factor. NVIDIA published an official DGX Spark playbook for Hermes Agent that walks through installing Hermes, Ollama, a local model (example: `qwen3.6:27b`), a Telegram bot interface, and CLI management on the device. The playbook positions DGX Spark as a turnkey local-inference server for personal-assistant and multi-step-automation workloads running on Hermes.

## Characteristics

- **SoC:** GB10 Grace Blackwell — combines Grace CPU and Blackwell GPU on a single package.
- **Memory:** 128 GB unified CPU+GPU memory, sufficient to run models up to ~200 B parameters (with quantization) locally.
- **Compute:** up to 1 PFLOPS of AI performance (NVIDIA-class FP4 / FP8 territory, exact spec per NVIDIA datasheet).
- **Form factor:** small desktop, always-on design — runs Linux out of the box, no data-center rack required.
- **OS:** Linux (Ubuntu-based) with standard NVIDIA driver + CUDA stack.
- **Use-case framing in the playbook:** local inference server for Hermes Agent, with examples covering personal-assistant chat, multi-step automation, and cron-scheduled checks.
- **Security posture in the playbook:** Ollama binds to localhost only; Telegram bot restricted to a single allowed chat ID; all services managed as background system processes.

## How to Use

The DGX Spark playbook for Hermes Agent is a 5-step flow:

1. Install [[entities/ollama]] on the DGX Spark host.
2. Pull a model — the playbook example uses `qwen3.6:27b` (fits comfortably in 128 GB).
3. Install Hermes Agent and point it at the local Ollama endpoint (`http://127.0.0.1:11434` by default).
4. Configure a Telegram bot (single allowed chat ID) for remote messaging access.
5. Manage all services as background system processes (systemd-style supervision) and roll back via the playbook's documented uninstall procedure.

For the underlying architecture and security considerations, see [[concepts/hermes-local-inference-deployment]].

## Related Entities

- [[entities/nvidia]] — platform partner who published the playbook
- [[entities/ollama]] — the local model runtime used in the playbook's deployment
- [[concepts/hermes-local-inference-deployment]] — the broader pattern of running Hermes on dedicated local hardware
- [[summaries/hermes-nvidia-dgx-spark-playbook]] — the official playbook itself
