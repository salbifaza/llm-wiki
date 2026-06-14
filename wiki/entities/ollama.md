---
title: "Ollama"
type: entity
tags: [ollama, local-inference, llm-runtime, model-server, security]
created: 2026-06-14
updated: 2026-06-14
sources:
  - "https://build.nvidia.com/spark/hermes-agent"
confidence: high
---

# Ollama

## Overview

Ollama is a local model server that exposes an OpenAI-compatible HTTP API for running LLMs on consumer and workstation hardware. It is the local model runtime recommended by NVIDIA's official DGX Spark playbook for Hermes Agent, where it serves as the inference backend that Hermes talks to. In the playbook's example deployment on DGX Spark, Ollama serves `qwen3.6:27b` and is bound to localhost only — a security-first default that keeps the model endpoint off the network.

## Characteristics

- **Local HTTP server:** exposes a chat/completions API on `http://127.0.0.1:11434` by default, OpenAI-API-compatible.
- **Model management:** `ollama pull <model>` fetches and caches model weights locally; `ollama list` shows installed models; `ollama rm` removes them.
- **Wide model coverage:** supports thousands of community models, including the `qwen3.6` family used in the DGX Spark playbook.
- **Quantization-aware:** runs quantized GGUF models, letting large models fit in limited unified memory (e.g. 128 GB on DGX Spark).
- **Localhost-only default:** the server binds to `127.0.0.1` and is not exposed to the network — a deliberate security choice for personal-workstation deployments.
- **Cross-platform:** runs on macOS, Linux, and (with WSL) Windows; Linux is the playbook's target.
- **No external auth in default config:** access control is via network binding, not user accounts. Anything that can reach the socket can talk to the model.

## How to Use

- **Install:** follow the official `ollama.com` install instructions for Linux (the DGX Spark playbook assumes a Linux host).
- **Pull a model:** `ollama pull qwen3.6:27b` (the playbook's example) or any other supported model.
- **Verify it's running:** `curl http://127.0.0.1:11434/api/tags` should return JSON with the pulled models.
- **Point Hermes at it:** configure Hermes's model provider to use the Ollama-compatible endpoint at `http://127.0.0.1:11434/v1` (or the appropriate base URL in your Hermes config).
- **Hardening (playbook recommendation):** leave the bind on `127.0.0.1`; if you must expose it, put it behind a reverse proxy with auth — do not bind directly to `0.0.0.0` on a workstation.
- **Tear down:** `ollama rm <model>` removes a model; stopping the `ollama serve` process shuts the endpoint.

## Related Entities

- [[entities/nvidia-dgx-spark]] — the hardware the playbook deploys Ollama on
- [[entities/nvidia]] — publisher of the playbook that uses Ollama
- [[concepts/hermes-local-inference-deployment]] — the broader pattern of running Hermes against a local Ollama endpoint
- [[summaries/hermes-nvidia-dgx-spark-playbook]] — the playbook that documents this Ollama + Hermes setup
