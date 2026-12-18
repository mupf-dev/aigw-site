title: Features
summary: What SymphonAI does today – endpoints and providers, routing, tenants and cost analysis, guardrails, cache, MCP gateway, egress proxy and run control for agents, agent identities, observability, GitOps and operations.
toc: ja
de: funktionen
---
SymphonAI is an independent AI gateway modeled on well-known products such as LiteLLM, Kong AI
Gateway and Azure AI Gateway (API Management). The focus is a lean, fast hot path and a modern
web administration. Everything runs in **one binary**: the data plane (default port 4000) and the
control plane with admin API, admin UI and metrics (default port 4001), optionally an egress proxy
for agents (default port 4003).

## Endpoints and formats {#endpunkte}

| Endpoint | Purpose |
|---|---|
| `POST /v1/chat/completions` | OpenAI-compatible chat, with SSE streaming, tools and vision |
| `POST /v1/messages`, `/v1/messages/count_tokens` | Anthropic Messages API, token counting (estimate) |
| `POST /v1/responses` | OpenAI Responses (stateless) |
| `POST /v1/embeddings` | embeddings |
| `POST /v1/images/generations`, `/v1/audio/*` | images, transcription, translation, speech |
| `GET /v1/models`, `GET /model_group/info` | model groups the key may use, with capabilities (reasoning levels, vision, context size) |
| `/mcp`, `/mcp/{server}` | MCP gateway (Streamable HTTP), including the built-in `aigw` server |
| `GET /healthz`, `GET /readyz` | liveness and readiness (including a “degraded” state), plus `/health/liveliness` and `/health/readiness` |

Every request is translated into a shared intermediate representation and from there into the
provider's format – including tools and function calling, images, streaming events and usage. An
OpenAI client can therefore use a Claude model and vice versa; errors come back in the format of
the incoming request. Model rules adapt requests to the specifics of new Claude and Gemini models
(sampling, thinking, tool choice). Whenever the gateway changes a request – dropped parameters,
removed or hidden tools, masked content – the application learns about it in the `x-aigw-notice`
header (for MCP also in `_meta`). Complete responses carry their cost in the `x-aigw-cost` header;
requests to deprecated models or endpoints get `Deprecation`/`Sunset`.

## Providers {#anbieter}

OpenAI, Azure OpenAI (API key or Microsoft Entra ID with client secret, certificate, workload
identity or managed identity, including sovereign clouds), Claude in Azure AI Foundry, Anthropic,
AWS Bedrock (SigV4 or API key), Google Gemini API and Vertex AI (service account), Mistral,
Ollama, vLLM, generic OpenAI-compatible endpoints and a built-in mock provider for tests. A
provider overview in the UI shows the authentication method, deployments and health (circuit
breakers, health checks) per provider and endpoint; the overview page also shows the traffic share.

## Routing and resilience {#routing}

- **Model groups** with a public name and aliases (e.g. `gpt-4o`, `openai/gpt-4o`) and any number
  of **deployments** behind them: provider, endpoint, provider model, credentials, weight,
  priority, own capacity in RPM and TPM.
- **Strategies:** weighted, least latency, least busy, lowest cost and `budget-balanced`
  (even distribution by budget consumption, see below).
- **Priority groups:** for example reserved capacity (PTU) before pay-as-you-go.
- **Retries** only before the first byte reaches the client, with exponential backoff and respect
  for `Retry-After`; **fallback chains** across model groups, optionally only for certain error
  classes; **circuit breakers** per deployment, health checks and separate timeouts for connect,
  first byte, gaps between chunks and total time.

## Tenants, limits and costs {#mandanten}

- Organizations, teams and users; **virtual API keys** with model access, expiry, rotation,
  suspension and revocation. Keys are stored only as hashes; the plaintext is shown exactly once.
- **Limits** for requests, tokens and concurrent requests per key, team, organization and model
  group – in sliding windows or calendar periods, with `429`, `Retry-After` and `x-ratelimit-*`
  headers. Counters are local, synchronized via Postgres or exact via Redis.
- **Costs and budgets:** price table per model and period (with price suggestions), cost per
  request, strict budgets with reservation or soft budgets, alerts via webhook.
- **Cost analysis (FinOps):** a dedicated “Costs” page in the admin UI with trends per team,
  organization, model group, deployment, provider or key, comparison with the previous period,
  cost per request and per 1,000 tokens, a breakdown into input, cache and output, savings from
  caching, plugin costs, a budget forecast to the end of the period and a chargeback export as CSV
  or JSON (with cost center) – also via the admin API.
- **Budget per deployment and account rotation:** every deployment can carry its own budget
  (amount, period or total balance, warning and switch thresholds in percent, strict with
  reservation of the estimated costs or soft). This lets you bundle several provider accounts,
  for example with prepaid credit, behind one model group: once an account is exhausted, routing
  skips it without an error for the client – **one after another** via priorities or **evenly
  distributed** with the `budget-balanced` strategy. If the provider itself reports an empty
  balance or a reached spend limit, SymphonAI also switches to the next account immediately. Only when
  all are exhausted does SymphonAI answer with `429 deployment_budget_exhausted`. Topping up means
  raising the amount, effective via hot reload. Consumption and forecast are shown in the admin UI
  and the admin API, plus webhook events (`budget.warning`, `budget.exhausted`) and metrics per
  deployment.
- **Budgets in the UI:** edit organization, team, key and deployment budgets with every field
  (amount, period, warning thresholds, hard limit, strict/soft, switch threshold) in the object's
  form; "Limits & Budgets" shows the spend of every level with Edit per row. The same fields work
  via YAML/GitOps; the Admin API validates both paths alike.
- **Team boundaries:** team admins manage keys and budgets within their team's limits.
- **Per-user budgets (since v0.14.0):** budget, limits and model access apply across all keys
  of a user. An optional LiteLLM-compatible admin API (`/key/*`, `/user/*`, `/team/*`) lets tools
  that manage LiteLLM today switch over without changes. In the admin UI the user form manages
  models, teams, limits and budget; "Limits & Budgets" shows the spend per user.
- **Cost and usage per user:** cost analysis, forecasts, chargeback export and the request log
  break down by user, and every user has a detail page. When an application signs in with a
  delegated token on behalf of a user (for example a hub or agent with a shared key), budget,
  limits and cost count for that user.

## Guardrails and plugins {#guardrails}

A **plugin chain** runs per request, response and stream chunk and is bound at the global,
organization, team, key and model-group level – with inheritance, ordering, locking against
overrides and a defined failure behavior. Built-ins include `pii`, `prompt-filter`,
`prompt-leak`, `content-safety`, `link-guard`, `language`, `schema-guard` (validates structured
output against its JSON schema), `header`, `request-transform`, `webhook` and `cache`. Custom logic can run as a signed [WASM plugin](docs/wasm-plugins.html) in a
sandbox – signed with your own Ed25519 key or keyless via **Sigstore** (verified offline against
an allowed identity, such as a repository's release workflow). Optionally a **four-eyes
approval** applies: an uploaded module only takes effect once a second global admin approves it.

Three **guardrail profiles** (basic, strict, open) serve as a starting point and show a diff
before they are applied. Details: [Guardrails & security](security.html).

## Response cache {#cache}

- **Exact:** key over model group and normalized request, in memory (LRU with a size limit) or
  additionally in Redis; streamed responses are replayed as a stream.
- **Semantic:** embedding of the last user message, the system prompt as a hard filter; the index
  is a built-in in-memory HNSW index, pgvector or Redis Search.
- Always partitioned per team (or narrower), never across tenants. The `x-aigw-cache` header shows
  hit or miss.

## MCP gateway and tools {#mcp}

SymphonAI is an MCP server for clients and an MCP client for connected MCP servers. Through one
endpoint, clients see all tools, prompts and resources granted to their key; grants apply
**globally, per organization, team and key** down to individual tools. Granting entries of the
levels are combined, **ceilings** (`mode: limit`) cap a level and everything below it, and
exclusions always win. “Effective for …” shows per key and tool which grant allows, caps or
excludes it. Towards the upstream, SymphonAI signs in with **its own identity** and never passes
incoming tokens through: **sign-in profiles** on the MCP server (shared secret, OAuth 2.0 client
credentials with discovery, Microsoft Entra ID with secret, certificate or federated managed
identity, managed or workload identity of the gateway) and **bindings** per organization, team
or key decide which profile applies. Tokens are set per request, renewed before they expire and
fetched once more after a rejection; tokens of the gateway identity are only issued for
explicitly allowed targets. For data **on behalf of the user** (for example Microsoft 365),
SymphonAI exchanges the user's Entra token via **On-Behalf-Of** for an upstream token – with
connections and sessions per user, claims challenges (MFA, conditional access) passed on to the
client and no silent fallback to a shared identity. For services such as GitHub or
Atlassian **each person connects once** (OAuth with PKCE in the browser) or stores **their own
token**: tokens are kept encrypted in the gateway, renewed automatically and can be disconnected at
any time; without a connection the client receives a connect link instead of failing silently.

**Agents with Microsoft Entra Agent ID:** When an agent signs in with the token of its agent
identity, grants and bindings also apply **per agent** – an agent grant narrows the key for exactly
this agent, an agent binding selects its sign-in profile. With the method `entra-agent-id`,
SymphonAI acts as the **agent host**: it holds the credential of the agent identity blueprint
(ideally as a managed identity) and obtains a token **as the agent** from the upstream's identity
provider – autonomously with the agent's own app permissions, or on behalf of the user the agent
works for. This is only possible for blueprints and agents the operator enables in the startup
configuration; incoming tokens are never passed through. The request log, traces and the timeline
of a run show which agent called and as whom the gateway acted. “Effective for …” can be evaluated
for a key and an agent.

In addition, SymphonAI keeps an **inventory of all tools** – the tools
applications send in their requests and, since v0.12.0, the tools MCP servers behind `/mcp` offer.
New tools appear live in the admin UI and can be allowed or blocked with one click; blocked MCP
tools are then missing from `tools/list`. The inventory detects changed descriptions and enforces **tool
policies**. More: [MCP gateway](docs/mcp-gateway.html),
[Tool inventory and tool policies](docs/tool-policies.html).

## Connecting agents under control {#agenten}

Coding and research agents need more than a model: they read web pages, download packages and
call tools. SymphonAI becomes their **only way out** – the agent's sandbox is firewalled so that it
can reach only the LLM gateway, the tool gateway and the egress proxy. These building blocks are
available since release v0.2.1:

- **Egress proxy** (`egress:` section, off by default): a forward proxy on its own port (default
  `:4003`) for HTTP `CONNECT` – **without breaking TLS**; only target, SNI, time and byte counts
  are visible – and for plain HTTP. Authentication via `Proxy-Authorization` with an API key or
  access token (JWT), otherwise `407`. Domain allow and deny lists (glob) globally, per team and
  per key, a port allow list; **default: everything denied, exclusion wins**. Matching the SNI in
  the TLS ClientHello against the `CONNECT` target prevents host spoofing; SSRF protection blocks
  private, local and metadata addresses. Limits for tunnels per key, idle time and maximum
  duration, one log line per connection, `aigw_egress_*` metrics and graceful shutdown. Claude
  Code, npm, pip, git, curl and docker use it via `HTTPS_PROXY`.
- **Built-in MCP server `aigw` with `web_fetch`:** agents read web pages only through the
  gateway – HTTP(S) `GET` with time and size limits, every redirect SSRF-checked individually,
  domain lists, a content-type filter, HTML converted to readable text; no cookies and no headers
  from the agent. The server is an ordinary MCP resource with grants, limits, log and metrics like
  any connected server. The tool is off by default and is enabled only in the startup
  configuration; its results count as content from an untrusted source.
- **Instance roles** (`server.roles: [llm, mcp, egress]`, default all): the same binary runs as
  LLM gateway, tool gateway or both. For agent environments, running the tool gateway as a
  **separate instance** with its own database, master key and keys is recommended – a breach in
  one component then does not open both lines of defense. The role is shown in `/readyz` and in
  the `aigw_server_role` metric.

On top of this sits **run control** – also since v0.2.1. It decides on every
tool call deterministically based on metadata (tool, classification, run state), never on
content:

- **Automatic runs per session (since v0.12.0):** even without a run ID, the gateway creates an
  observed run for every MCP session or conversation, with a timeline of tool calls, LLM requests
  and denials, live in the admin UI (`runs.auto`, can be turned off).
- **Run ID per agent run:** `POST /v1/runs` issues a short-lived, signed run ID (agent, principal,
  trigger such as a ticket or mail, validity). The agent sends it in the `x-aigw-run` header to
  `/mcp` and the LLM endpoints, and as the password to the egress proxy; every instance verifies
  it without a database lookup. A run can be **revoked individually**, and a **kill switch**
  revokes all runs of a key or team – effective on all instances within one to two seconds, after
  which the run gets neither tools nor models. The run ID appears in the request log, the log
  explorer and OpenTelemetry. `aigw run-token` returns it as a header object for Claude Code's
  `headersHelper` and keeps it stable for the whole run.
- **Tool classification** on the `McpServer`, per tool pattern: origin of content
  (`source: untrusted | internal | sensitive`) and effect (`effect: read | write | egress`).
  Without it, the conservative default is `untrusted` + `write`. The tool inventory shows the
  effective classification.
- **Run state with set-only flags:** calling an untrusted tool marks the run as “untrusted content
  read” (`tainted`) – already before execution –, a confidential result marks it as “confidential
  content read” (`sensitive`) before the agent sees it. Runs with an untrusted trigger start out
  `tainted`. Flags cannot be reset; if the state cannot be stored, the call is denied.
- **Rules:** tool policies now also apply to `/mcp` and support conditions (`when`: run state,
  classification, run ID required) and a scope (`appliesTo`: `llm`, `mcp`). The profile
  `runs.profile: strict` enables built-in rules: untrusted content read + writing tool ⇒ approval
  required; confidential content read + external effect ⇒ blocked. The egress proxy and
  `web_fetch` follow the same run state and, in confidential runs, reach only targets on their
  allow list. The default profile `compat` leaves existing setups unchanged.
- **Denials as security events:** log entry, the `aigw_run_policy_denials_total` metric and the
  `run.policy_denied` webhook – with tool, rule, classification and state, never with arguments.
  Each run gets an **append-only sequence of events** (issuance, state changes, tool calls,
  denials, connections through the egress proxy, approvals) – metadata only, no content; a
  database trigger prevents later changes or deletion.
- **Approval of writing calls, bound to the parameters:** when a rule requires an approval, a
  human decides on exactly this call with exactly these arguments; afterwards the identical call
  executes **exactly once**. The agent can wait up to 60 seconds for the decision with the
  `aigw__approval_status` tool. Flow and rules: [Approvals](#freigaben).
- **Traceability per run:** a **timeline** links everything that belongs to a run via its run
  ID – run events, LLM calls with model, tokens, costs and guardrail hits, tool calls with
  classification, decision and duration, approvals and egress connections. Runs can be searched
  by trigger (for example all runs for a ticket), agent, period and denials; the timeline can be
  exported as JSON or NDJSON for a SIEM, and every export is audited. In OpenTelemetry each run
  forms **one trace** with trace ID = run ID – across all instances, without coordination.
- **Checking tool arguments and results:** the existing guardrails and plugins – WASM plugins
  included – also check tool calls on `/mcp` via a binding per server and tool pattern:
  arguments before the call, results before they are delivered to the agent. A rejection comes
  back as a tool result the model can read. Results from confidential sources
  (`source: sensitive`) are additionally **PII-masked** – by default in the `strict` profile.
  **Detection of injected instructions** acts only as a signal: it marks the run `tainted` and
  reports the hit as a run event, metric and webhook; optionally it withholds the result. It can
  never loosen a decision.
- **Admin UI:** the **“Runs”** page lists runs with search, state and flags, with revocation per
  run and a kill switch per key or team; the run detail shows the timeline with export. The
  **“Approvals”** page lists open requests with readable arguments, hash and expiry and takes
  approval or rejection with a comment. Tool classification can be maintained in the MCP server
  form.

For **Claude Code** there is a ready-made recipe with example configuration and an end-to-end
test with the real binary: [Using with Claude Code](quickstart.html#claude-code).

**Limits:** content checks are heuristics – rephrased attacks evade them; the protection comes
from the rules on metadata. `resources/read`, `prompts/get` and images or audio in tool results
are not checked. Claude Code's built-in tools (files, shell, web search) do not go through MCP;
without a network block that only allows LLM gateway, tool gateway and egress proxy, an agent can
still reach the internet directly via the shell. Claude Code's sandbox applies to Bash only.

### Approvals {#freigaben}

An approval is required by the tool policy `require-approval` or – in the `strict` profile – by
the built-in rule “untrusted content read + writing tool”. The flow:

1. **Request:** the agent calls the tool, SymphonAI holds the call and creates a request – with run,
   agent, principal, trigger, tool, classification, rule and the arguments in canonical form
   (JSON Canonicalization Scheme, RFC 8785) plus their SHA-256 hash. The agent receives
   “approval pending” with the request ID as the tool result. If it repeats the call unchanged,
   no second request is created – not even across several instances.
2. **Notification without arguments:** the webhooks `approval.requested` and
   `approval.decided` – for example to connect a chat or ticket system – carry only the tool,
   the hash and a link into the admin UI. Only people signed in there who may read the request
   in their scope see the arguments.
3. **Decision:** on the “Approvals” page (or via the admin API) a human approves or rejects the
   request with a comment. The decision is recorded in the audit log and as an event in the
   run's timeline; the agent also sees a rejection and its comment.
4. **Execution exactly once:** when the agent then repeats the **identical** call, SymphonAI
   executes it exactly once – with exactly the arguments the human saw. Changed arguments give a
   different hash and therefore a new request; so does another identical call after execution.

Instead of retrying blindly, the agent uses the built-in tool **`aigw__approval_status`** to
check its request and, if it wants, **waits up to 60 seconds** for the decision (long poll,
`waitSecs`). The tool answers as soon as a decision is made and says whether to repeat the call
now or not; it never returns arguments or personal data. Across several instances Postgres
`NOTIFY` wakes the waiting calls; otherwise the tool polls once per second. It only sees
requests of its own run (without a run ID: of its own key), is itself classified read-only and
never triggers an approval; waiting calls are limited per instance and per key. A revocation or
kill switch ends the wait immediately.

**Who may decide:** whoever may manage keys in the request's scope (admin, org admin of the
organization, team admin of the team). Following the **four-eyes principle**, neither the run's
principal nor the key owner – compared by user name, ID and e-mail; admin API keys count as the
person who created them. The UI shows in advance whether you may decide; the server checks
anyway.

**Expiry and revocation:** open requests, and approved ones not yet executed, expire after 24
hours (configurable from one minute to seven days, never longer than the run). Revoked or
expired runs never execute.

**Limits:** waiting for the decision is now built in with `aigw__approval_status`; an approval is
single-stage, though – one person decides. Multi-stage approvals (two people in sequence) are
not implemented yet. Arguments in the webhook are deliberately not available.

## Agent and workload identities {#identitaeten}

Besides API keys, SymphonAI accepts signed access tokens (JWT) from trusted issuers – above all from
**Microsoft Entra Agent ID**, but also from other OAuth 2.0 issuers. A token acts exactly like
the key its identity is mapped to. More: [Workload and agent identities](docs/workload-identities.html).

## Observability {#beobachtung}

- **Request log** with model, deployment, tokens, cost, latency, cache status and fallback
  attempts; content only if configured, and then masked. Per-minute rollups for the dashboards,
  retention periods for raw data.
- **Prometheus** at `/metrics`, **OpenTelemetry** traces, metrics and logs (OTLP/HTTP) following
  the GenAI and MCP semantic conventions: model, provider, request parameters, token usage including
  cache and reasoning tokens, finish reasons, time to first token, and server and client spans for
  every MCP tool call. Trace context (`traceparent`/`tracestate`) flows through to providers and MCP
  servers; export also as JSON Lines and webhook.
- **Content in telemetry only on opt-in** (`off`/`masked`/`full`), PII-masked if you choose and
  never beyond your organisation's payload policy.
- **Tags** from `metadata.tags` are stored in the request log and can be filtered and analysed by cost.
- **Audit log** of every admin change with before/after and a hash chain, verifiable via API and
  UI.

## Administration and GitOps {#administration}

- **Admin API** with an OpenAPI specification, ETag/If-Match, cursor pagination and RFC 9457
  errors; the UI's types are generated from it.
- **Admin UI** (Svelte 5, embedded): resource editors, analytics, log explorer, playground,
  command palette, YAML import/export, settings with the origin of each value. See [The admin UI](admin-ui.html).
- **Sign-in** via OIDC (generic or Microsoft Entra ID), roles `admin`, `org-admin`,
  `team-admin`, `viewer`, `auditor`, `gitops`; admin API keys for automation, a one-time
  bootstrap token for the initial setup.
- **GitOps:** `aigw config export | diff | apply | validate`, dry run and prune, a “YAML only”
  mode. Secrets appear in YAML only as references to environment variables or files.

### Configuration: admin UI and configuration as code {#konfiguration}

Since v0.3.0, everything essential can be set in the admin UI – without configuration as code
losing its role. Both ways lead to the same resources and the same validation.

- **Runtime settings** (resource `GatewaySettings`): run control profile, approval validity,
  retention, protection of `/mcp`, built-in `web_fetch`, traces per run. Effective without a
  restart on all instances; the UI shows the effective value and its origin for each field, and
  an empty field falls back to the startup value.
- **Egress rules** (`EgressPolicy`): additional allow/deny lists per level (global,
  organization, team, key), denials win. **Webhooks** (`Webhook`): event selection, signing
  secret as a reference, active/inactive, test delivery.
- **Tool policies** with conditions (run state, run ID, classification) and scope, guardrails
  for tool calls via `/mcp`, `requireRun` on MCP grants; admins can issue run IDs directly.
- **Startup configuration:** the effective startup values with their origin, secrets redacted.
  Values that need a restart can be changed as an override for the next start – with a diff
  “current ↔ next start” and export as a YAML snippet for the deployment.
- **Precedence:** for startup values, default < UI override < YAML file < environment variable
  `AIGW_…`; values set by the deployment are locked in the UI as “fixed by deployment”. Runtime
  resources override the startup values and, like all other resources, are managed as GitOps
  manifests and audited.
- **YAML-only mode:** `gitops.read_only_admin: true` makes the UI and admin API read-only,
  `admin.ui_startup_overrides: false` locks only the startup overrides.

## Operations {#betrieb}

- **Post-quantum TLS:** hybrid X25519MLKEM768 key exchange by default (ML-KEM-768 per FIPS 203
  combined with X25519, RFC 10024) to model providers, MCP servers, webhooks and identity providers
  and on the optional TLS listener – traffic recorded today stays protected against future quantum
  computers. Choose hybrid-preferred, hybrid-only or classic via YAML, environment or admin UI;
  metrics and the admin UI show the share of post-quantum connections.
- **Storage:** SQLite by default, Postgres for multiple instances (changes via LISTEN/NOTIFY), an
  encrypted snapshot cache for starting without a database.
- **Container image** distroless, non-root, with a read-only file system and health check, for
  amd64 and arm64; Docker Compose examples with Postgres, Redis and an OpenTelemetry collector, a
  Kubernetes baseline, a Helm chart, an operations handbook and validated example configurations.
- **Releases** with binaries for linux amd64 and arm64, a multi-arch image, `SHA256SUMS`, an SBOM
  and attestations signed via Sigstore (verifiable with `gh attestation verify`), see
  [Quickstart](quickstart.html#release).
- **Tokenizer:** OpenAI's tiktoken rank tables are not embedded; `aigw tokenizer fetch` downloads
  them and checks their SHA-256 sums (also as an init container in the Helm chart); without them a
  heuristic estimates.
- **Tools:** `aigw keygen`, `aigw config check`, `aigw config rekey` (master key rotation),
  `aigw audit verify`, `aigw healthcheck`, `aigw tokenizer fetch|verify`.

Get started: [Quickstart](quickstart.html) · Background: [Architecture](architecture.html).
