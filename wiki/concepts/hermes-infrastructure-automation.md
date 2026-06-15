---
title: "Hermes Infrastructure Automation"
type: concept
tags: [infrastructure-automation, rag, document-management, mcp, discovery, emerging]
created: 2026-06-15
updated: 2026-06-15
sources:
  - "https://www.reddit.com/r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/"
confidence: medium
---

## Definition

**Hermes infrastructure automation** is the pattern of using Hermes Agent to discover, catalogue, and operationalize a personal or small-team infrastructure — APIs, services, document stores, and the relationships between them — without writing bespoke integration code for each service. In the June 13, 2026 community thread, two users (the top-voted comment by `nycsavage` and a corroborating comment by `prene1`) reported building infrastructure-mapping projects: Hermes auto-discovered the APIs in their environment, wired the results into a RAG pipeline for context retrieval, and integrated with Paperless-ngx-style document management so that scanned and digital documents live alongside the API inventory. The pattern is a worked example of Hermes as a **discovery + RAG + document-management glue layer** over a heterogeneous infrastructure.

## How It Works

The pattern has five layers:

1. **API discovery.** Hermes (or a Hermes-driven skill) walks the user's network or cloud account, identifies reachable services, and pulls the OpenAPI / Swagger / equivalent schema for each. Discovery is the load-bearing step; without an accurate API inventory, the rest of the pipeline runs on stale assumptions.
2. **API catalogue.** The discovered services are persisted as a structured catalogue — service name, base URL, authentication model, key endpoints, and rate limits. The catalogue is the "source of truth" that the rest of the system reads from.
3. **RAG over the catalogue and the documents.** The catalogue plus the document corpus is indexed into a vector store. When a user asks Hermes a question ("which of my services handles billing?" or "where is the contract for vendor X?"), the agent retrieves the relevant entries from the index and uses them as context for the answer.
4. **Document management via Paperless-ngx.** Paperless-ngx (an open-source document management system with OCR, tagging, and full-text search) is the canonical document store in the June 13 examples. Ingested paper documents, scanned receipts, vendor contracts, and similar artifacts land in Paperless-ngx; Hermes reads from and writes to it through an MCP server.
5. **Operational layer.** Beyond discovery and retrieval, the agent uses the catalogue and documents to *act* — provisioning, rotating credentials, drafting change tickets, etc. — under the same human-in-the-loop control plane as the rest of the Hermes skill surface.

The net effect is that the user has a **conversational interface to their infrastructure** — they ask "what runs on host X" or "show me the latest contract for Y" in chat, and Hermes answers from the catalogue + RAG index, with the audit trail written back to Paperless-ngx.

## Key Parameters

- **Discovery scope.** Network scan (nmap-style), cloud-account read (AWS / GCP / Azure IAM-scoped), Kubernetes API walk, or a static config file. Each scope has different blast radius; cloud-account reads are usually the right starting point.
- **Catalogue schema.** Service name, base URL, auth model, key endpoints, rate limits, owner, on-call contact, dependencies. More fields = more useful RAG answers, but more fields to keep current.
- **RAG backend.** Choice of vector store (Chroma, Qdrant, Weaviate, pgvector) and embedding model. Local inference hosts typically pair a small embedding model (e.g. `nomic-embed-text`) with a local vector store; cloud deployments can use OpenAI embeddings.
- **Document store.** Paperless-ngx is the June 13 example; alternatives include Mayan EDMS, Docspell, or a plain S3 bucket + index. The choice is driven by OCR quality, tagging workflow, and whether the user already runs a homelab.
- **Context window sizing.** This is the pinch point: a full infrastructure catalogue plus the document corpus for a homelab can easily exceed an 8 GB class model's context window. The user in the June 13 thread flagged this explicitly — see the [[concepts/hermes-local-inference-deployment]] page's updated "context limit pitfall" section.
- **Refresh cadence.** Catalogue entries go stale. A daily or weekly re-discovery cron is the usual answer; the RAG index is then re-built on the refreshed catalogue.

## When To Use

- **Use this pattern when** you have a non-trivial personal or team infrastructure (10+ services, multiple document sources) and you want a single chat surface to query it. The pattern pays off as the catalogue grows; below ~5 services, a static `README.md` is simpler.
- **Especially suited to** homelab operators and small-team platform engineers who already have Paperless-ngx (or a similar system) and want to make the corpus queryable.
- **Pair with [[concepts/hermes-local-inference-deployment]]** when the user wants to keep the catalogue, RAG index, and document store on their own hardware. The two patterns share the same deployment topology (local Ollama, single workstation, vault-managed secrets) and the same pitfalls.
- **Skip the pattern when** the infrastructure is small enough to track by hand, when the document corpus is empty (no value in RAG over nothing), or when the user does not control the discovery scope (corporate environments where scanning the network is not allowed).

## Risks & Pitfalls

- **Context window limits.** A full catalogue + RAG context for a homelab can exceed the context window of an 8 GB class local model. Either use a larger model, prune the catalogue, or rely on a hosted model for the heaviest retrieval tasks. The June 13 thread surfaced this as a real, current limitation; see the local-inference page for the workaround.
- **Stale catalogues.** A catalogue that is rebuilt weekly will still drift on the order of days. A "last verified" timestamp on each entry, surfaced in the RAG response, is the minimum hygiene.
- **Discovery scope creep.** A network scan that hits production hosts can trigger alerts or, worse, take services down. Always scope discovery to a read-only IAM role or a non-production subnet.
- **Authentication sprawl.** Each discovered service has its own auth model. Storing all of those credentials in one place is convenient and dangerous; use Hermes's vault-backed secret store and rotate on the same schedule as the rest of your infra.
- **Document PII.** Paperless-ngx typically holds contracts, IDs, medical records, and tax forms. Treat the document store as sensitive data; encrypt at rest, restrict network access, and audit who has read access. The same advice applies to the RAG index, which may persist excerpts in plaintext.
- **Two-user corroboration is the only evidence.** The June 13 example is two Reddit comments. The pattern is documented here as a *reference architecture* — implementations will vary, and the canonical source is still the original thread.

## Related Concepts

- [[concepts/hermes-local-inference-deployment]] — the deployment topology most infrastructure-automation users end up on; the page's context-limit pitfall is most acutely felt here.
- [[concepts/hermes-agent-loop]] — the loop that drives the discovery, retrieval, and write-back steps.
- [[concepts/hermes-skills-system]] — the substrate for the per-service skills (Paperless-ngx MCP server, cloud-IAM skill, vector-store skill, etc.).
- [[concepts/hermes-trading-automation]] — the sibling pattern from the same thread; trading automation is infrastructure automation scoped to a single financial API.
- [[concepts/community-discovery-surfaces]] — the discovery surface that surfaced this use case.
- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures all four use cases from the same thread.
- [[concepts/hermes-non-developer-devops]] — the pattern from the same thread for non-developer users; infrastructure automation is the same workflow at a higher level of formality.

## Sources

- [[summaries/weekly-community-use-cases-june13]] — the source summary that captures the four use cases from the June 13, 2026 community thread; the infrastructure-automation section is the primary source for this page.
- *r/hermesagent Friday check-in thread* (June 13, 2026) — `r/hermesagent/comments/1u3r0o3/what_have_you_done_with_hermes_agent_this_week/`. The canonical primary source for the infrastructure-automation pattern (two corroborating reports — top-voted comment by `nycsavage` and a follow-up by `prene1` — describing API discovery + RAG + Paperless-ngx document management).
