title: Status & roadmap
summary: Where ai-gw stands in early December 2026 – release v0.1.0, phase 16 “run control” for agents implemented on the main branch, what is implemented and which topics come next.
toc: ja
de: roadmap
---
## Status in early December 2026 {#stand}

ai-gw has been public since November 2026; the first release, **v0.1.0**, was published on
2026-11-25. The planned feature set of the first version is **implemented and tested**: data plane with OpenAI and Anthropic input, all listed providers,
routing and resilience, tenants, limits and budgets, a plugin chain with guardrails, response
cache, MCP gateway, admin API and admin UI, GitOps, observability, SQLite and Postgres, container
image. Since then, WASM plugins with signatures, tool inventory and tool policies, further
guardrails (`prompt-leak`, `link-guard`, `language`, `schema-guard`, invisible characters),
guardrail profiles, Microsoft Entra ID in many places, workload/agent identities (Microsoft Entra
Agent ID), cost analysis with budget forecasts and chargeback export, budgets per deployment with
account rotation, Sigstore signatures and four-eyes approval for WASM modules, the arm64 container
image, the Helm chart and release delivery with attestations have been added, among others. After the
release, phase 16 “run control” for agents has been implemented on the main branch ([see below](#phase-16)). The full
[changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) is in the repository.

> **Release v0.1.0 published (2026-11-25).** The first version is available as binaries for
> linux amd64 and arm64, as a multi-arch container image and with a Helm chart, all artifacts
> with checksums, SBOM and Sigstore attestations:
> [Release v0.1.0 on GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.1.0) ·
> [installation](quickstart.html#release). Until 1.0, configuration, manifest format
> (`aigw/v1alpha1`) and admin API may change incompatibly between minor versions.

## Implemented {#umgesetzt}

| Area | Status |
|---|---|
| Endpoints | chat completions, messages, responses, embeddings, images, audio, models; streaming with backpressure |
| Providers | OpenAI, Azure OpenAI, Claude in Azure AI Foundry, Anthropic, AWS Bedrock, Gemini, Vertex AI, Mistral, Ollama, vLLM, OpenAI-compatible |
| Routing | model groups, five strategies (including `budget-balanced`), priorities, retries, fallbacks, circuit breakers, health checks |
| Access | organizations, teams, users, virtual keys, workload/agent identities (JWT, Entra Agent ID) |
| Limits and costs | request, token and concurrency limits, budgets, budgets per deployment with account rotation, prices with suggestions, three counter backends, cost analysis with forecasts and chargeback export |
| Guardrails | `pii`, `prompt-filter`, `prompt-leak`, `link-guard`, `language`, `schema-guard`, `content-safety`, profiles |
| Extensibility | plugin chain, webhooks, sandboxed WASM plugins with Ed25519 or Sigstore signatures and four-eyes approval |
| Tools and MCP | MCP gateway with grants, tool inventory, tool policies; on the main branch after v0.1.0: built-in `aigw` server with `web_fetch`, tool classification, tool policies with conditions also on `/mcp`, guardrails and plugins on tool arguments and results |
| Agent egress | on the main branch after v0.1.0: egress proxy (`CONNECT` without breaking TLS, domain lists per team/key, SNI matching, SSRF protection), roles `llm`/`mcp`/`egress` for separate operation, run ID with kill switch and run state, approval of writing calls, timeline per run, recipe for Claude Code |
| Cache | exact (RAM, Redis) and semantic (HNSW, pgvector, Redis Search) |
| Operations | admin UI, admin API (OpenAPI), OIDC and roles, GitOps, audit log with hash chain, Prometheus, OpenTelemetry, Compose, Kubernetes, Helm chart |
| Performance | load measurements and a comparison with LiteLLM under equal conditions ([measurements](docs/performance.html)) |

## Release v0.1.0 {#release}

The release phase is complete:

- **Delivery:** binaries `ai-gw-0.1.0-linux-amd64.tar.gz` and `…-linux-arm64.tar.gz` (glibc ≥
  2.34), a multi-arch container image with the tags `0.1.0`, `0.1` and `latest`, the Helm chart
  `deploy/helm/ai-gw`.
- **Verifiability:** `SHA256SUMS`, SBOM (CycloneDX), SLSA build provenance and SBOM attestation
  via Sigstore, verifiable with `gh attestation verify`; built exclusively by the repository's
  release workflow, archives reproducible.
- **Tokenizer tables:** instead of embedding OpenAI's tiktoken tables, `aigw tokenizer fetch`
  downloads them when needed and checks their SHA-256 sums.
- **License:** code under FSL-1.1-ALv2, plugin interface (WIT) and example plugins under
  Apache-2.0, documentation under CC BY 4.0.

Downloads and notes: [Release v0.1.0 on GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.1.0).

## Phase 16: run control {#phase-16}

Goal of the phase: connect agents (such as Claude Code in a sandbox) so that every run is
identifiable, limitable and traceable. The gateway becomes the tool gateway and “gatekeeper” – for
models, tools and all other outbound traffic.

| Building block | Status |
|---|---|
| Egress proxy for package registries, git and downloads – allow list per team/key, SNI matching, SSRF protection, proxy authentication with API key or JWT, limits, metrics | **implemented** (main branch) |
| Built-in MCP server `aigw` with `web_fetch` | **implemented** (main branch) |
| Roles `server.roles` for running LLM and tool gateway separately | **implemented** (main branch) |
| Run ID per agent run with a short-lived run token, individual revocation and kill switch per key/team, CLI `aigw run-token` | **implemented** (main branch) |
| Classification of tools (origin of content, external effect) | **implemented** (main branch) |
| Run state – untrusted or confidential content read – with rules, `strict` profile, exfiltration block for confidential runs, denials as security events | **implemented** (main branch) |
| Approval of writing calls, bound to a hash of the parameters (RFC 8785, SHA-256), four-eyes principle, executed exactly once | **implemented** (main branch) |
| Tool `aigw__approval_status`: the agent checks its approval and waits up to 60 s for the decision (long poll, across instances via Postgres `NOTIFY`) | **implemented** (main branch) |
| Traceability timeline per run with export (JSON/NDJSON) and one OTel trace per run | **implemented** (main branch) |
| Admin UI: “Runs” (with kill switch) and “Approvals” pages, classification in the MCP server form | **implemented** (main branch) |
| Checking of tool arguments and results with guardrails and plugins (WASM included), PII masking of confidential results, detection of injected instructions as a signal | **implemented** (main branch) |
| Claude Code integration: recipe, example configuration, end-to-end test with the real binary | **implemented** (main branch) |

The phase is thus fully implemented. The building blocks are described under
[Connecting agents under control](features.html#agenten) and [Approvals](features.html#freigaben), the setup under
[Using with Claude Code](quickstart.html#claude-code); they ship with the next release. In the egress proxy, the run ID replaces the API key in the proxy
URL, so the remaining outbound traffic also depends on the run state.

## Afterwards {#danach}

Topics marked as open or “later” in the concept documents – in no fixed order:

- **MCP server for administration**, generated from the OpenAPI specification, so that admin API,
  UI and MCP are on par.
- **MCP gateway:** sessions across multiple instances, resumption of SSE streams, OAuth to the
  upstream, grants at resource and prompt level.
- **WASM plugins:** Sigstore verification for Rekor v2 and RFC 3161 timestamps (TSA) as well,
  more host functions, asynchronous execution.
- **Budgets:** a shared budget per provider account across several deployments (today the budget
  belongs to a single deployment).
- A **security policy** and a confidential reporting channel directly in the repository.
- **Performance:** a faster stream path (fewer small allocations per chunk), batched counter calls
  for Redis, the request-log writer on its own core.
- **Logs:** an optional backend for very large log volumes.
- **Embedding in platforms:** ai-gw is API-first, a single binary and declaratively configured so
  that platforms can embed it – for example [BYOC (Build Your Own Cloud)](https://mupf-dev.github.io/cloud-project-site/en/index.html),
  whose service catalog includes an AI gateway.

Wishes and priorities from practice are welcome: [Contribute](contribute.html).
