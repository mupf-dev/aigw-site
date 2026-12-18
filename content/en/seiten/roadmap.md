title: Status & roadmap
summary: Where SymphonAI stands in early December 2026 – release v0.4.0 with the new product name, v0.3.0 with configuration in the admin UI, before that v0.2.1 with phase 16 “run control” for agents, what is implemented and which topics come next.
toc: ja
de: roadmap
---
## Status in early December 2026 {#stand}

SymphonAI has been public since November 2026; the first release, **v0.1.0**, was published on
2026-11-25, followed by **v0.2.1** and **v0.3.0** on 2026-12-08. The planned feature set of the first version is **implemented and tested**: data plane with OpenAI and Anthropic input, all listed providers,
routing and resilience, tenants, limits and budgets, a plugin chain with guardrails, response
cache, MCP gateway, admin API and admin UI, GitOps, observability, SQLite and Postgres, container
image. Since then, WASM plugins with signatures, tool inventory and tool policies, further
guardrails (`prompt-leak`, `link-guard`, `language`, `schema-guard`, invisible characters),
guardrail profiles, Microsoft Entra ID in many places, workload/agent identities (Microsoft Entra
Agent ID), cost analysis with budget forecasts and chargeback export, budgets per deployment with
account rotation, Sigstore signatures and four-eyes approval for WASM modules, the arm64 container
image, the Helm chart and release delivery with attestations have been added, among others. With
v0.2.1, phase 16 “run control” for agents has been released ([see below](#phase-16)); with v0.3.0,
everything essential can be configured in the admin UI ([see below](#release)). The full
[changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) is in the repository.

> **Release v0.15.0 published (2026-12-18):** cost and usage per user (cost analysis, forecasts,
> chargeback export, request log), a user detail page, per-user budgets in the admin UI and the
> effective user for delegated sign-ins. The update needs a short interruption (migration 0029) –
> [Release v0.15.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.15.0).

> **Release v0.14.0 published (2026-12-15):** per-user budgets, limits and model access,
> an optional LiteLLM-compatible admin API for keys, users and teams, Claude via Vertex AI,
> model capabilities for Gemini, reasoning for Claude on Bedrock –
> [Release v0.14.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.14.0).

> **Release v0.13.0 published (2026-12-14):** notices to the application (`x-aigw-notice`),
> provider APIs December 2026 (Claude/Gemini model rules, Bedrock JSON schema, Gemini `store: false`,
> `count_tokens`, deprecation headers, prices), model capabilities, cost headers and tags –
> [Release v0.13.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.13.0).

> **Release v0.12.0 published (2026-12-14):** tools of MCP servers automatically in the
> tool inventory, allow/block applies to `/mcp`, automatic runs per session (`runs.auto`), tools
> and runs live in the admin UI – [Release v0.12.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.12.0).

> **Release v0.11.0 published (2026-12-10):** post-quantum TLS (X25519MLKEM768, incoming and
> outgoing, selectable via YAML/environment/UI), OpenTelemetry following the GenAI and MCP semantic
> conventions with OTLP metrics and content only on opt-in, MCP startup values in the admin UI –
> [Release v0.11.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.11.0).

> **Release v0.10.0 published (2026-12-10):** MCP authentication for agents with Microsoft Entra
> Agent ID (own identity or on behalf of a user, level `agent`, attribution), stage 5 – flexible
> upstream authentication is now complete. [Release v0.10.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.10.0).

> **Release v0.9.0 published (2026-12-09):** MCP connections per user via OAuth
> (authorization code + PKCE, self-service “My connections”, encrypted token store) and personal
> tokens, stage 4 – [Release v0.9.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.9.0).

> **Release v0.8.0 published (2026-12-09):** MCP authentication per user via Microsoft Entra
> on-behalf-of (token exchange instead of pass-through, sessions per user), stage 3 –
> [Release v0.8.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.8.0).

> **Release v0.6.0 published (2026-12-09):** MCP grants globally and per organization
> (`allow`/`limit`), stage 1 of flexible upstream authentication –
> [Release v0.6.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.6.0).

> **Release v0.5.0 published (2026-12-09):** budgets for organizations, teams, keys and
> deployments fully configurable in the admin UI –
> [Release v0.5.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.5.0).

> **Release v0.4.0 published (2026-12-09):** new product name SymphonAI (formerly ai-gw); technical
> names such as the binary `aigw`, `AIGW_*`, image and Helm chart stay unchanged –
> [Release v0.4.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.4.0).

> **Release v0.3.0 published (2026-12-08).** Everything essential can now be configured in the
> admin UI – tool policies with conditions, runtime settings, egress rules, webhooks and the
> startup configuration – while configuration as code stays authoritative. As before as binaries
> for linux amd64 and arm64, as a multi-arch container image and with a Helm chart, all artifacts
> with checksums, SBOM and Sigstore attestations:
> [Release v0.3.0 on GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.3.0) ·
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
| Tools and MCP | MCP gateway with grants, tool inventory, tool policies; since v0.2.1: built-in `aigw` server with `web_fetch`, tool classification, tool policies with conditions also on `/mcp`, guardrails and plugins on tool arguments and results |
| Agent egress | since v0.2.1: egress proxy (`CONNECT` without breaking TLS, domain lists per team/key, SNI matching, SSRF protection), roles `llm`/`mcp`/`egress` for separate operation, run ID with kill switch and run state, approval of writing calls, timeline per run, recipe for Claude Code |
| Cache | exact (RAM, Redis) and semantic (HNSW, pgvector, Redis Search) |
| Configuration | since v0.3.0: runtime settings, egress rules and webhooks as resources, startup configuration with the origin of each value and overrides for the next start, all in the admin UI and via GitOps; configuration as code takes precedence |
| Operations | admin UI, admin API (OpenAPI), OIDC and roles, GitOps, audit log with hash chain, Prometheus, OpenTelemetry, Compose, Kubernetes, Helm chart |
| Performance | load measurements and a comparison with LiteLLM under equal conditions ([measurements](docs/performance.html)) |

## Release v0.3.0 {#release}

Release v0.3.0 (2026-12-08) makes everything essential configurable in the admin UI without
giving up configuration as code:

- **Run control in the UI:** forms for tool policies with conditions (`when`: run state, run ID,
  classification) and scope (`appliesTo`), guardrails and plugins for tool calls via `/mcp`,
  `requireRun` on MCP grants; admins issue run IDs directly on the “Runs” page.
- **New resources:** `GatewaySettings` (“Settings” page, effective value and origin per field,
  without a restart on all instances), `EgressPolicy` (“Egress” page, allow/deny lists per level)
  and `Webhook` (“Webhooks” page, event selection, signing secret, test delivery).
- **Startup configuration in the UI:** effective startup values with their origin, secrets
  redacted; values that need a restart as an override for the next start with a diff and a YAML
  snippet; values set via YAML or environment appear as “fixed by deployment”.
- **Configuration as code stays authoritative:** precedence for startup values default < UI
  override < YAML < environment; resources via GitOps manifest, YAML-only mode; example
  `config/examples/runtime-settings/`.
- **Fixed:** SQLite now waits for the write lock on concurrent writes (`BEGIN IMMEDIATE`) instead
  of sporadically failing with “database is locked”; editing a tool policy or MCP grant no longer
  drops `when`/`appliesTo`/`requireRun`.
- **Development:** CI now runs as a Forgejo Actions workflow.
- **Delivery** as before: binaries `ai-gw-0.3.0-linux-amd64.tar.gz` and `…-linux-arm64.tar.gz`
  (glibc ≥ 2.34), a multi-arch container image with the tags `0.3.0`, `0.3` and `latest`, the
  Helm chart `deploy/helm/ai-gw`, plus `SHA256SUMS`, SBOM and Sigstore attestations.

Downloads and notes: [Release v0.3.0 on GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.3.0).

### Release v0.2.1 {#release-0-2-1}

Release v0.2.1 (2026-12-08) delivered phase 16 “run control” for agents:

- **Run ID and kill switch:** every agent run with its own run token, revocation individually or
  as a kill switch per key/team, effective on all instances; CLI `aigw run-token`.
- **Classification and run state:** tools classified by origin and effect; runs that have read
  untrusted or confidential content are flagged (taint) and fall under stricter rules.
- **Approvals:** writing calls only after approval, bound to the hash of the parameters, with the
  four-eyes principle; agents wait for the decision with the tool `aigw__approval_status`.
- **Traceability:** timeline per run with export and one OTel trace per run.
- **Guardrails on `/mcp`:** checking of tool arguments and results with guardrails and plugins,
  detection of injected instructions.
- **Tools and operations:** built-in `web_fetch`, roles `llm`/`mcp`/`egress`, egress proxy,
  recipe for Claude Code.
- **Security:** wasmtime 50.0.4, serde_json 1.0.157.

Downloads and notes: [Release v0.2.1 on GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.2.1).

Release [v0.1.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.1.0) (2026-11-25) was the first
published version: binaries, container image and Helm chart with checksums, SBOM and
attestations, tokenizer tables via `aigw tokenizer fetch`, code under FSL-1.1-ALv2, plugin
interface (WIT) under Apache-2.0, documentation under CC BY 4.0.

## Phase 16: run control {#phase-16}

Goal of the phase: connect agents (such as Claude Code in a sandbox) so that every run is
identifiable, limitable and traceable. The gateway becomes the tool gateway and “gatekeeper” – for
models, tools and all other outbound traffic.

| Building block | Status |
|---|---|
| Egress proxy for package registries, git and downloads – allow list per team/key, SNI matching, SSRF protection, proxy authentication with API key or JWT, limits, metrics | **released** (v0.2.1) |
| Built-in MCP server `aigw` with `web_fetch` | **released** (v0.2.1) |
| Roles `server.roles` for running LLM and tool gateway separately | **released** (v0.2.1) |
| Run ID per agent run with a short-lived run token, individual revocation and kill switch per key/team, CLI `aigw run-token` | **released** (v0.2.1) |
| Classification of tools (origin of content, external effect) | **released** (v0.2.1) |
| Run state – untrusted or confidential content read – with rules, `strict` profile, exfiltration block for confidential runs, denials as security events | **released** (v0.2.1) |
| Approval of writing calls, bound to a hash of the parameters (RFC 8785, SHA-256), four-eyes principle, executed exactly once | **released** (v0.2.1) |
| Tool `aigw__approval_status`: the agent checks its approval and waits up to 60 s for the decision (long poll, across instances via Postgres `NOTIFY`) | **released** (v0.2.1) |
| Traceability timeline per run with export (JSON/NDJSON) and one OTel trace per run | **released** (v0.2.1) |
| Admin UI: “Runs” (with kill switch) and “Approvals” pages, classification in the MCP server form | **released** (v0.2.1) |
| Checking of tool arguments and results with guardrails and plugins (WASM included), PII masking of confidential results, detection of injected instructions as a signal | **released** (v0.2.1) |
| Claude Code integration: recipe, example configuration, end-to-end test with the real binary | **released** (v0.2.1) |

The phase is thus fully implemented and released with v0.2.1. The building blocks are described under
[Connecting agents under control](features.html#agenten) and [Approvals](features.html#freigaben), the setup under
[Using with Claude Code](quickstart.html#claude-code). In the egress proxy, the run ID replaces the API key in the proxy
URL, so the remaining outbound traffic also depends on the run state.

## Next {#naechstes}

- **Round off MCP authentication:** acceptance against real tenants and providers, a built-in tool
  for your own connections, connecting directly in the client (URL elicitation, MCP protocol
  2026-07-28).
- **Post-quantum signatures (ML-DSA)** as soon as WebPKI, identity providers and Sigstore offer them.

## Afterwards {#danach}

Topics marked as open or “later” in the concept documents – in no fixed order:

- **MCP server for administration**, generated from the OpenAPI specification, so that admin API,
  UI and MCP are on par.
- **MCP gateway:** sessions across multiple instances, resumption of SSE streams, grants at resource and prompt level.
- **WASM plugins:** Sigstore verification for Rekor v2 and RFC 3161 timestamps (TSA) as well,
  more host functions, asynchronous execution.
- **Budgets:** a shared budget per provider account across several deployments (today the budget
  belongs to a single deployment).
- A **security policy** and a confidential reporting channel directly in the repository.
- **Performance:** a faster stream path (fewer small allocations per chunk), batched counter calls
  for Redis, the request-log writer on its own core.
- **Logs:** an optional backend for very large log volumes.
- **Embedding in platforms:** SymphonAI is API-first, a single binary and declaratively configured so
  that platforms can embed it – for example [BYOC (Build Your Own Cloud)](https://mupf-dev.github.io/cloud-project-site/en/index.html),
  whose service catalog includes an AI gateway.

Wishes and priorities from practice are welcome: [Contribute](contribute.html).
