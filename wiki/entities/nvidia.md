---
title: "NVIDIA"
type: entity
tags: [nvidia, hardware, gpu, platform-partner, skills-hub]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://build.nvidia.com/spark/hermes-agent"
  - "https://github.com/NousResearch/hermes-agent/releases/tag/v2026.6.5"
confidence: high
---

# NVIDIA

## Overview

NVIDIA is a hardware and AI-platform company that has become a strategic platform partner for Hermes Agent. In v0.16.0, NVIDIA/skills was added as a default trusted tap in the Hermes Skills Hub (alongside OpenAI, Anthropic, and HuggingFace), and NVIDIA has since published an official DGX Spark playbook for running Hermes Agent locally on its flagship small-form-factor AI workstation. Hermes is now listed alongside NemoClaw, Isaac Sim, and vLLM in NVIDIA's DGX Spark playbook library — a meaningful enterprise-credibility signal for production local-inference deployments of Hermes.

## Characteristics

- **Trusted Skills Hub tap (v0.16+):** `nvidia/skills` is a default trusted source for installing skills, joining OpenAI, Anthropic, and HuggingFace.
- **Official DGX Spark playbook author:** published a step-by-step deployment guide for Hermes Agent at `build.nvidia.com/spark/hermes-agent`.
- **Playbook library inclusion:** Hermes is grouped with NemoClaw, Isaac Sim, and vLLM as a recommended tool for DGX Spark customers.
- **Local-inference positioning:** the playbook frames Hermes as a recommended agentic layer for running models on local NVIDIA hardware, complementing the cloud-hosted NIM and Nemotron stacks.
- **Enterprise credibility signal:** official endorsement is meaningful for buyers evaluating Hermes for on-prem / air-gapped deployments.

## How to Use

- **Install skills from NVIDIA tap:** `hermes skills install nvidia/<skill-name>` — the `nvidia/skills` repository is a trusted source by default, no `--trust` flag required.
- **Reference the playbook for DGX Spark deployment:** visit `https://build.nvidia.com/spark/hermes-agent` for the official 5-step setup (Ollama install → model pull → Hermes install → Telegram bot → CLI management).
- **Pair with NVIDIA hardware:** see [[entities/nvidia-dgx-spark]] for the recommended local-inference workstation.
- **Pair with NVIDIA runtimes:** the playbook uses [[entities/ollama]] as the local model server; vLLM is also referenced as an alternative in NVIDIA's broader playbook library.

## Related Entities

- [[entities/nvidia-dgx-spark]] — the hardware platform the playbook targets
- [[entities/ollama]] — the local model runtime used in the playbook's example deployment
- [[concepts/hermes-local-inference-deployment]] — the architectural pattern NVIDIA's playbook instantiates
- [[summaries/hermes-nvidia-dgx-spark-playbook]] — summary of the official playbook
