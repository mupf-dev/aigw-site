title: The admin UI
summary: Screenshots of the SymphonAI admin UI – overview, model groups and routing, keys, log explorer, guardrail profiles, YAML import, audit log, command palette, agent runs and approvals, and configuration in the UI.
wide: ja
de: oberflaeche
---
::: html
<p class="shot-intro">The admin UI is a Svelte 5 application embedded in the binary and served by the control plane (default port 4001, path <code>/admin/</code>). It uses only the public admin API – everything shown here also works via the API or as YAML. The screenshots come from the real UI; organizations, teams, keys and figures are fictitious sample or test data.</p>
:::

> **Pre-release – the UI may change.** The screenshots show the state of development in November 2026; agent runs and approvals in December 2026 (release v0.2.1); configuration in the UI shows release v0.3.0. The UI is currently in German.

## Overview {#uebersicht}

Requests, tokens, cost, p95 latency, error rate and cache hits for the selected period, with a time series, top model groups, provider traffic share and health, and the latest errors.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/uebersicht-dunkel.webp" width="1200" height="1307">
    <img src="../assets/img/ui/uebersicht-hell.webp" width="1200" height="1307" loading="lazy" decoding="async" alt="Overview of the fictitious organization Acme GmbH with 24-hour key figures, a request time series, a table of top model groups with requests, tokens, cost and p95 latency, traffic shares of Azure OpenAI, OpenAI, Anthropic, vLLM, AWS Bedrock, Mistral and Vertex AI, and a list of recent errors.">
  </picture>
  <figcaption>Overview – follows the system light/dark setting, just like this site.</figcaption>
</figure>
:::

## Model groups and routing {#routing}

A model group is the public model name for clients. Behind it are deployments with priority, weight and capacity; fallback chain, retries and circuit breaker are configurable per group.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/modellgruppe-dunkel.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Detail page of the model group gpt-4o in dark mode: weighted strategy, fallback chain to claude-sonnet on rate limit or unavailability, retry and circuit breaker settings, two deployments – Azure OpenAI with priority 0 and OpenAI with priority 1.">
  <figcaption>Model group with two deployments: reserved capacity first, fallback to another model.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/routing-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Edit model group dialog with routing strategy, aliases, capabilities chat, embeddings, images, transcription and speech, fallback chain and a form for retries with attempts, backoff and time budget.">
  <figcaption>Routing settings as a form or JSON – validated by the same parser as the data plane.</figcaption>
</figure>
</div>
:::

## Keys {#keys}

Virtual API keys for applications, with team, allowed models, budget, rate limits, expiry and status. The plaintext is shown only once, on creation.

::: html
<figure class="shot">
  <img src="../assets/img/ui/keys-hell.webp" width="1200" height="1268" loading="lazy" decoding="async" alt="List of 14 virtual keys of the fictitious Acme GmbH, such as ci-evals, contract-review and support-bot-prod, each with team, allowed models, monthly budget, RPM and TPM limits, expiry date, last use and status active, expired or revoked.">
  <figcaption>Keys with budgets and limits per application.</figcaption>
</figure>
:::

## Budgets in the UI {#budgets}

Budgets for organizations, teams, users, keys and deployments can be fully managed in the UI: amount, period (day, week, month or total), any number of warning thresholds in percent, hard limit or warning only, and enforcement – **strict** reserves the estimated cost before each call, **soft** only checks the spend so far. Saving keeps all other fields intact. The "Limits & Budgets" page shows the spend of every level in the current period; "Edit" opens the object's form directly. A user budget applies across all of the user's keys; the user form also manages model access, teams and limits, and the user panel shows the current spend. If you prefer YAML or GitOps, write the same fields to `spec.budget`.

::: html
<figure class="shot">
  <img src="../assets/img/ui/budget-formular-hell.webp" width="1200" height="833" loading="lazy" decoding="async" alt="Dialog for editing the organization acme of the fictional Acme GmbH with the budget section: budget enabled, amount 5000 per calendar month, warning thresholds 50, 80 and 95 percent, hard limit on and enforcement strict (recommended) instead of soft, each with a short explanation. The UI labels are German.">
  <figcaption>Budget form: amount, period, warning thresholds, hard limit and enforcement.</figcaption>
</figure>
:::

::: html
<figure class="shot">
  <img src="../assets/img/ui/budgets-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="The Limits &amp; Budgets page with the budget list: organization acme, teams platform and support and several keys, each row with period, spend, amount and percentage as a coloured bar and an Edit button; filters at the top for all, organizations, teams, keys and deployments. The UI labels are German.">
  <figcaption>Limits &amp; Budgets: spend at every level, Edit per row.</figcaption>
</figure>
:::

## Log explorer {#logs}

Every request through the gateway – with model, provider, key, tokens, cost, latency, cache hits and fallback attempts. Content is stored only if configured, and then masked.

::: html
<figure class="shot">
  <img src="../assets/img/ui/logs-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Log explorer in live view: key figures for requests, error rate, p95 latency and cost, with a table of time, status, model and provider, key, tokens, cost, latency and cache status per request.">
  <figcaption>Log explorer with filters for status, model and cache.</figcaption>
</figure>
:::

## Guardrail profiles {#guardrails}

Profiles bundle recommended guardrail settings. Before applying one to an organization, team, key or model group, the UI shows which plugin bindings will be created or changed.

::: html
<figure class="shot">
  <img src="../assets/img/ui/guardrail-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Apply basic profile dialog at team level: the diff shows two new plugin bindings, prompt-filter and pii; in the background the descriptions of the basic, strict and open profiles.">
  <figcaption>Applying the “basic” profile to a team – diff first, then apply.</figcaption>
</figure>
:::

## YAML import and audit {#gitops}

Configuration can be exported as YAML manifests and applied again – first as a dry run with a diff, then in one transaction. Every change lands in the audit log, whose hash chain can be verified in the UI.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/gitops-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="YAML import with manifests for a model group gpt-4o and a team legal; the dry run reports one creation and one change and shows the diff of the aliases and the routing strategy.">
  <figcaption>Dry run with a diff before applying.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/audit-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Audit log with the message that the audit chain is intact with 50 entries verified, filters for object type, action, actor and period, and entries for creating, suspending, unsuspending and revoking API keys.">
  <figcaption>Audit log with verified hash chain (test data).</figcaption>
</figure>
</div>
:::

## Configuration in the UI {#konfiguration}

Since v0.3.0, everything essential can be set in the admin UI. Under **Settings → “Run control & tools”** you find the runtime settings (resource `GatewaySettings`): for each field the effective value and its origin – default, YAML, environment or UI. Changes take effect without a restart on all instances; “Reset” falls back to the startup value.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/einstellungen-dunkel.webp" width="1200" height="917">
    <img src="../assets/img/ui/einstellungen-hell.webp" width="1200" height="917" loading="lazy" decoding="async" alt="Card “Run control & tools” of the fictitious Acme GmbH: profile strict with origin UI instead of the YAML value compat, below approval validity, retention, checks on /mcp and settings of the web_fetch tool, each with value, origin and a change button">
  </picture>
  <figcaption>Runtime settings with effective value and origin per field (sample data).</figcaption>
</figure>
:::

The **“Startup configuration”** card shows the effective startup values with their origin; secrets and credentials in URLs are redacted. Values that need a restart can be changed as an override for the next start – with a “restart required” notice, a diff “current → next start” and a YAML snippet for the deployment. Values set via YAML file or environment variable take precedence and are locked as “fixed by deployment”.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/startkonfiguration-dunkel.webp" width="1200" height="1083">
    <img src="../assets/img/ui/startkonfiguration-hell.webp" width="1200" height="1083" loading="lazy" decoding="async" alt="Card “Startup configuration”: “restart required” notice for egress.ports from 443 to 443 and 8443, groups run control, approval_status tool, egress proxy, event webhooks and OpenTelemetry; runs.max_ttl_secs and runs.sync_interval_ms are fixed by the deployment (YAML or environment variable)">
  </picture>
  <figcaption>Startup configuration: override for the next start, precedence for YAML and environment.</figcaption>
</figure>
:::

The **“Egress”** and **“Webhooks”** pages manage the new resources `EgressPolicy` – additional allow/deny lists of the egress proxy per level, denials win – and `Webhook` with event selection, signing secret as a reference and test delivery. Webhooks from the startup configuration are shown alongside, read-only.

::: html
<div class="shot-grid">
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/egress-dunkel.webp" width="1200" height="750">
    <img src="../assets/img/ui/egress-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="“Egress” page with two rules: global-registries allows pypi.org, files.pythonhosted.org and registry.npmjs.org for all keys, platform-github allows github.com and *.github.com for the team platform and denies gist.github.com">
  </picture>
  <figcaption>Egress rules per level – effective without a restart, in addition to the startup configuration.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/webhook-formular-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog “Webhook ops-approvals” with URL, selected events approval.requested and approval.decided, choice of signing secret, status active, timeout and attempts">
  <figcaption>Webhook with event selection and signing secret.</figcaption>
</figure>
</div>
:::

**Tool policies** have a form for their conditions: run state (tainted, sensitive), run ID, effect and source of the classification, and whether the rule applies to tools in LLM requests or to tool calls via `/mcp`. Editing keeps all fields of the policy.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/tool-richtlinie-dunkel.webp" width="1200" height="833">
    <img src="../assets/img/ui/tool-richtlinie-hell.webp" width="1200" height="833" loading="lazy" decoding="async" alt="Dialog “Edit policy tainted-write-github”: origin github, conditions run tainted yes, effect write and egress, applies to tool calls via /mcp">
  </picture>
  <figcaption>Tool policy: writing GitHub tools in tainted runs only after approval.</figcaption>
</figure>
:::

## Command palette {#befehlspalette}

Ctrl+K jumps to pages, actions, models or keys – without leaving the keyboard.

::: html
<figure class="shot">
  <img src="../assets/img/ui/befehlspalette-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Open command palette above the overview with a search field for pages, actions, models or keys and a list of pages from overview to logs.">
  <figcaption>Command palette (Ctrl+K).</figcaption>
</figure>
:::

## Agent runs and approvals {#laeufe}

Every agent run with a run ID appears on the **“Runs”** page – with state, flags (“untrusted content read”, “confidential content read”, denials), agent, principal, trigger and key. You can search by trigger (for example all runs for a ticket), agent or period; a single run can be revoked, and the kill switch revokes all runs of a key or team. Since release v0.2.1.

::: html
<figure class="shot">
  <img src="../assets/img/ui/laeufe-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="“Runs” page of the fictitious Acme GmbH with six agent runs: two active claude-code runs for tickets OPS-1241 and OPS-1234, marked tainted with one denial each; an active invoice-checker run triggered by webhook, marked sensitive; a revoked support assistant run from an e-mail, tainted and sensitive with two denials; two expired runs. Each run shows trigger, key, team, number of LLM and tool calls and a revoke action; at the top the kill switch button. The UI is in German.">
  <figcaption>Runs with state and flags, revocation per run and kill switch (sample data).</figcaption>
</figure>
:::

The run detail shows the **timeline**: issuing of the run ID, state changes, LLM calls with model, tokens, costs and guardrail hits, tool calls with classification and duration, connections through the egress proxy, denials and the whole path of an approval – requested, decided, executed exactly once. Each entry links to the log detail or the request; the timeline can be exported as JSON or NDJSON.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/lauf-detail-dunkel.webp" width="1200" height="973">
    <img src="../assets/img/ui/lauf-detail-hell.webp" width="1200" height="973" loading="lazy" decoding="async" alt="Run detail of the claude-code agent for ticket OPS-1234, state active and tainted, with 13 events: run ID issued, state tainted from the trigger, LLM calls to claude-sonnet with tokens, cost and one PII hit, tool calls jira get_issue and github get_file_contents with classification, an allowed egress connection to pypi.org and a denied one to paste.example.net, the denial of github create_pull_request by rule builtin:tainted-write, then approval requested, approved by an administrator with a comment and executed, and finally another LLM call. At the top export as NDJSON or JSON and the revoke button.">
  </picture>
  <figcaption>Timeline of a run: from the ticket through tool calls and egress to the executed approval.</figcaption>
</figure>
:::

The **“Approvals”** page shows open requests with run, agent, principal, trigger, rule, classification, the arguments in canonical form and their SHA-256 hash. Approving or rejecting takes a comment; an approval applies exactly once to exactly these arguments. The run's principal and the key owner cannot decide (four-eyes principle). The agent can wait for the decision with `aigw__approval_status`. More under [Approvals](features.html#freigaben).

::: html
<div class="shot-grid">
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/freigaben-dunkel.webp" width="1200" height="750">
    <img src="../assets/img/ui/freigaben-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="“Approvals” page, “Open” tab with one request for github__create_pull_request, waiting for approval, 24 hours left: run, agent claude-code on behalf of a developer, trigger OPS-1241, key ci-agent in team platform, rule builtin:tainted-write, classification internal and write, SHA-256 hash; on the right the arguments as JSON with repository acme/billing-service, branch, title and draft flag; at the bottom the reject and approve buttons.">
  </picture>
  <figcaption>Open request with readable arguments and hash.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/freigabe-dialog-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="“Approve tool call” dialog for github__create_pull_request with the note that the approval applies exactly once and only to these arguments, the arguments with their SHA-256 and a comment field reading “Diff checked, draft PR only – ok.” in German; the comment goes to the audit log and the approval.decided webhook.">
  <figcaption>Decision with a comment – recorded in the audit log and the timeline.</figcaption>
</figure>
</div>
:::

How trustworthy a tool's content is and what it affects is set in the **MCP server** form: a default for the server and rules per tool pattern. The list shows the classification per server.

::: html
<figure class="shot">
  <img src="../assets/img/ui/mcp-einstufung-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Edit MCP server jira dialog with sign-in via a secret and the section for tool classification (run control): default source untrusted, default effect write, one rule for the patterns get_* and search_* with effect read. In the background the server list with github, jira, erp, crm and the built-in server aigw with their classification.">
  <figcaption>Tool classification per MCP server: source and effect, rules per tool pattern.</figcaption>
</figure>
:::

**MCP grants** exist globally, per organization, team and key. Each grant either allows or sets a **ceiling**; the table shows level, target and mode and filters by them. The **Effective for …** tab explains for a key and any tools which grant allows, caps or excludes them.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/mcp-freigaben-ebenen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="MCP servers page, grants tab (German UI): table with a team grant (allowed), a global grant for search_* excluding !search_secret* and requiring a run ID, and an organization ceiling for get_* and search_*; filters by level and mode above.">
  <figcaption>Grants with their origin: level, target, allowed or ceiling.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-wirksam-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Effective for … tab for an API key (German UI): applicable grants with origin and role (allowed, ceiling) and the decision per checked tool, e.g. create_issue not allowed because it lies outside the organization ceiling.">
  <figcaption>Effective for …: explanation per tool.</figcaption>
</figure>
</div>
:::

**Signing in to the upstream:** In the MCP server form, the global admin creates **sign-in profiles** – a default profile and further named profiles with a method (shared secret, OAuth/Entra client credentials, managed identity), secret selection instead of values and “assignable to” for delegated bindings. The **Bindings** tab assigns a profile to organizations, teams or keys; **Effective for …** shows which binding and profile apply to a key.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/mcp-anmeldeprofile-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Register MCP server form (German UI): sign-in by profile, default profile static with secret selection, below further profiles – ci (static, assignable to a team) and mi (managed identity with scope and a note on the startup configuration).">
  <figcaption>Sign-in profiles on the server: method, secret references, assignment.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-bindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Bindings tab (German UI): table with a binding that assigns the server's profile ci to a team.">
  <figcaption>Bindings: organization, team or key → profile.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-wirksam-anmeldung-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Effective for … tab for an API key (German UI): sign-in via the team binding with profile ci (static), the binding is marked as chosen.">
  <figcaption>Effective for …: binding → profile → method.</figcaption>
</figure>
</div>
:::

**Signing in per user (Entra On-Behalf-Of):** For Microsoft 365 related MCP servers there is the method `entra-obo`. The profile form holds the issuer, the gateway's app registration and the delegated scopes; the user's Entra token is exchanged, never passed through. **Effective for …** can additionally be evaluated for a user and shows the per-user upstream identity.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/mcp-obo-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Register MCP server form (German UI) with the method entra-obo: note “per user, never passed through”, issuer, the gateway app's Entra sign-in with tenant ID, client ID and secret, below the delegated scopes.">
  <figcaption>Profile <code>entra-obo</code>: gateway app, issuer and delegated scopes.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-wirksam-obo-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Effective for … tab with API key and user (German UI): sign-in via the default profile entra-obo, marked “per user”, with the user's upstream identity.">
  <figcaption>Effective for … with a user: per-user upstream identity.</figcaption>
</figure>
</div>
:::

**My connections (OAuth or own token per user):** For services holding per-person data, each person connects themselves – on the page **My connections** via OAuth in the browser or with their own token. Admins only see the state in the **Connections** tab and can revoke; tokens are never readable.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/meine-verbindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Page “My connections” (German UI): cards per MCP server with state “connected”, provider, permissions and timestamps, plus the actions reconnect, replace token and disconnect.">
  <figcaption>My connections: OAuth in the browser or own token.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-verbindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Connections tab of the MCP server page (German UI): table with user, server and profile, method, state, last use and the action revoke.">
  <figcaption>Admin view: state per user, revoke – no tokens.</figcaption>
</figure>
</div>
:::

**Agents (Microsoft Entra Agent ID):** The profile form of the method `entra-agent-id` holds the mode (autonomous or on behalf of the user), issuer, the allowed agent identities, the blueprint with its Entra sign-in and the scope; a note points to the enablement in the startup configuration. Grants and bindings are also available for the **agent** level, with the agent identities of the keys offered for selection. **Effective for …** can be evaluated for a key and an agent and shows binding, profile, “as agent …” and what the agent grant narrows.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="../assets/img/ui/mcp-agent-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Register MCP server form (German UI) with the method entra-agent-id: note on the agent host and the enablement in the startup configuration, mode, issuer, agent identities, the blueprint's Entra sign-in and scope.">
  <figcaption>Profile <code>entra-agent-id</code>: mode, agents, blueprint and scope.</figcaption>
</figure>
<figure class="shot">
  <img src="../assets/img/ui/mcp-wirksam-agent-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Effective for … tab with API key and agent (German UI): sign-in via the agent-level binding, method entra-agent-id, marked “as agent”, per-agent upstream identity and a tool narrowed by the agent grant.">
  <figcaption>Effective for … with an agent: binding, “as agent” and narrowing.</figcaption>
</figure>
</div>
:::
