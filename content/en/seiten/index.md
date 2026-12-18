title: Home
summary: SymphonAI – source-available, self-hosted AI gateway in Rust. One OpenAI- and Anthropic-compatible endpoint in front of many AI providers, with routing, multi-tenancy, budgets, guardrails, MCP gateway and admin UI in a single binary.
hero: ja
de: index
---
::: html
<section class="hero" aria-labelledby="hero-titel">
  <div class="wrap hero-grid">
    <div>
      <p class="eyebrow">Source available · Rust · FSL-1.1 · Release v0.15.0</p>
      <h1 id="hero-titel">One endpoint.<br><span class="hl">Every model.</span></h1>
      <p class="lead"><strong>SymphonAI</strong> (formerly ai-gw) is a self-hosted AI gateway: applications and agents speak an OpenAI- or Anthropic-compatible API, and SymphonAI routes the requests to OpenAI, Azure OpenAI, Anthropic, AWS Bedrock, Gemini, Mistral, Ollama, vLLM and more – with keys per team, limits, budgets, guardrails and a complete request log. Gateway, admin API and admin UI ship as one binary.</p>
      <div class="buttons">
        <a class="btn primary" href="quickstart.html">Quickstart</a>
        <a class="btn" href="features.html">What SymphonAI does</a>
        <a class="btn" href="https://github.com/mupf-dev/ai-gw" rel="noopener">Source code</a>
      </div>
      <ol class="flow" aria-label="Path of a request in brief">
        <li><b>Request</b></li><li>check key</li><li>limits</li><li>guardrails</li><li>routing</li><li><b>provider</b></li>
      </ol>
    </div>
    <div class="hero-art">
      <svg class="art" viewBox="0 0 520 400" role="img" aria-labelledby="art-t art-d">
        <title id="art-t">Applications talk to many AI providers through SymphonAI</title>
        <desc id="art-d">On the left a chat application, an AI agent and an MCP client. They connect to the SymphonAI gateway in the middle, which runs authentication, limits and budgets, guardrails, cache, routing and logging in turn. On the right the gateway connects to OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Vertex AI and local models via Ollama or vLLM.</desc>
        <circle class="ring" cx="255" cy="200" r="118" style="transform-origin: 255px 200px"/>
        <!-- Clients -->
        <rect class="dev" x="8" y="80" width="124" height="52" rx="6"/><text class="t-strong" x="20" y="102">Chat app</text><text x="20" y="120">OpenAI SDK</text>
        <rect class="dev" x="8" y="174" width="124" height="52" rx="6"/><text class="t-strong" x="20" y="196">AI agent</text><text x="20" y="214">key or agent ID</text>
        <rect class="dev" x="8" y="268" width="124" height="52" rx="6"/><text class="t-strong" x="20" y="290">MCP client</text><text x="20" y="308">IDE · /mcp</text>
        <path class="wire" d="M132 106 C156 106 156 150 180 150"/><path class="wire" d="M132 200 H180"/><path class="wire" d="M132 294 C156 294 156 250 180 250"/>
        <path class="pulse" d="M132 106 C156 106 156 150 180 150"/><path class="pulse p2" d="M132 200 H180"/><path class="pulse p3" d="M132 294 C156 294 156 250 180 250"/>
        <!-- Gateway -->
        <g class="float">
          <rect class="cloud" x="180" y="62" width="150" height="276" rx="10"/>
          <text class="t-strong" x="255" y="86" text-anchor="middle">SymphonAI</text>
          <rect class="dev-2" x="192" y="98" width="126" height="30" rx="4"/><text x="255" y="117" text-anchor="middle">Auth · Key · JWT</text>
          <rect class="dev-2" x="192" y="136" width="126" height="30" rx="4"/><text x="255" y="155" text-anchor="middle">Limits · Budgets</text>
          <rect class="dev-2" x="192" y="174" width="126" height="30" rx="4"/><text x="255" y="193" text-anchor="middle">Guardrails</text>
          <rect class="dev-2" x="192" y="212" width="126" height="30" rx="4"/><text x="255" y="231" text-anchor="middle">Cache</text>
          <rect class="dev-2" x="192" y="250" width="126" height="30" rx="4"/><text x="255" y="269" text-anchor="middle">Routing · Fallback</text>
          <rect class="dev-2" x="192" y="288" width="126" height="30" rx="4"/><text x="255" y="307" text-anchor="middle">Log · metrics</text>
        </g>
        <!-- Anbieter -->
        <path class="wire" d="M330 200 C356 200 354 74 380 74"/><path class="wire" d="M330 200 C356 200 354 124 380 124"/><path class="wire" d="M330 200 C356 200 354 174 380 174"/>
        <path class="wire" d="M330 200 C356 200 354 224 380 224"/><path class="wire" d="M330 200 C356 200 354 274 380 274"/><path class="wire" d="M330 200 C356 200 354 324 380 324"/>
        <path class="pulse" d="M330 200 C356 200 354 74 380 74"/><path class="pulse p2" d="M330 200 C356 200 354 174 380 174"/><path class="pulse p3" d="M330 200 C356 200 354 274 380 274"/><path class="pulse p4" d="M330 200 C356 200 354 324 380 324"/>
        <rect class="dev" x="380" y="56" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="79">OpenAI</text><circle class="led" cx="500" cy="74" r="3.5"/>
        <rect class="dev" x="380" y="106" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="129">Anthropic</text><circle class="led l2" cx="500" cy="124" r="3.5"/>
        <rect class="dev" x="380" y="156" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="179">Azure OpenAI</text><circle class="led l3" cx="500" cy="174" r="3.5"/>
        <rect class="dev" x="380" y="206" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="229">AWS Bedrock</text><circle class="led l4" cx="500" cy="224" r="3.5"/>
        <rect class="dev" x="380" y="256" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="279">Vertex · Gemini</text><circle class="led" cx="500" cy="274" r="3.5"/>
        <rect class="dev" x="380" y="306" width="132" height="36" rx="5"/><text class="t-strong" x="392" y="329">Ollama · vLLM</text><circle class="led l2" cx="500" cy="324" r="3.5"/>
        <text x="446" y="366" text-anchor="middle">and more</text>
      </svg>
    </div>
  </div>
</section>

<div class="wrap stats-band">
  <ul class="stats" aria-label="Key figures">
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="13" r="8"/><path d="M12 9v4l2.5 2.5M9 2h6"/></svg></span><div><b>≈ 0.3 ms</b><span>overhead per request (median, measured in a container)</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M4 20V14M9.3 20V10M14.6 20V7M20 20V3"/></svg></span><div><b>&gt; 16,000 req/s</b><span>JSON requests on two CPU cores, error-free up to 500 connections</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="4" y="6" width="16" height="12" rx="1"/><path d="M8 6V3M12 6V3M16 6V3M8 21v-3M12 21v-3M16 21v-3"/></svg></span><div><b>≈ 35 MiB</b><span>memory when idle, starts in under a second</span></div></li>
    <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3l8 4.5v9L12 21l-8-4.5v-9z"/><path d="M12 12l8-4.5M12 12v9M12 12L4 7.5"/></svg></span><div><b>1 binary</b><span>gateway, admin API and admin UI; SQLite or Postgres</span></div></li>
  </ul>
</div>

<section class="section" aria-labelledby="funktionen-kurz">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Features</p>
      <h2 id="funktionen-kurz">Everything that belongs between application and model.</h2>
      <p>Using AI models across several teams calls for key management, cost control, resilience, protection against data leakage and traceability. SymphonAI brings this together in one place – in your own network and under your own control.</p>
    </div>
    <ul class="features">
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M8 8l-4 4 4 4M16 8l4 4-4 4M14 5l-4 14"/></svg></span><h3>One format, many providers</h3><p>OpenAI- and Anthropic-compatible endpoints for chat, responses, embeddings, images and audio. Translation through a shared intermediate representation – including tools, vision and streaming.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="6" cy="6" r="2"/><circle cx="6" cy="18" r="2"/><circle cx="18" cy="12" r="2"/><path d="M8 6h3a3 3 0 0 1 3 3v0a3 3 0 0 0 2 2.8M8 18h3a3 3 0 0 0 3-3v0a3 3 0 0 1 2-2.8"/></svg></span><h3>Routing and resilience</h3><p>Model groups with aliases, weighted distribution, least latency or least busy, priorities (e.g. reserved capacity first), retries, fallback chains and circuit breakers.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="9" cy="8" r="3"/><path d="M3 20c0-3.3 2.7-6 6-6s6 2.7 6 6M16 4a3 3 0 0 1 0 6M18 14c2 .7 3 2.8 3 6"/></svg></span><h3>Tenants, limits, costs</h3><p>Organizations, teams and virtual API keys with model access, request and token limits and budgets with alert thresholds. Cost analysis per team, model, provider and key with budget forecasts and chargeback export.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6z"/><path d="M9 12l2 2 4-4"/></svg></span><h3>Guardrails</h3><p>PII detection and masking, prompt-injection heuristics, word and regex rules, canary tokens against system-prompt leaks, link protection, language filters, schema validation of structured output and external content safety.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="8.5" y="14" width="7" height="7" rx="1"/><path d="M6.5 10v2h11v-2M12 12v2"/></svg></span><h3>MCP gateway and tool policies</h3><p>MCP servers behind one endpoint, grants per team and key down to individual tools, an inventory of all tools that applications send along, and policies against risky tools.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="1"/><path d="M8 11V7a4 4 0 0 1 8 0v4M12 15v2"/></svg></span><h3>Agent identities</h3><p>AI agents sign in with signed access tokens, for example from Microsoft Entra Agent ID – no gateway key to distribute. The same rules apply as for the mapped key.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><ellipse cx="12" cy="6" rx="7" ry="3"/><path d="M5 6v12c0 1.7 3.1 3 7 3s7-1.3 7-3V6M5 12c0 1.7 3.1 3 7 3s7-1.3 7-3"/></svg></span><h3>Response cache</h3><p>Exact cache in memory or Redis, semantic cache with a built-in HNSW index, pgvector or Redis Search – always partitioned per team.</p></li>
      <li><span class="ico" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M3 12h4l3-8 4 16 3-8h4"/></svg></span><h3>Observability and GitOps</h3><p>Request log with costs, Prometheus metrics, OpenTelemetry traces, an audit log with hash chain and declarative YAML configuration with diff and dry run.</p></li>
    </ul>
    <p class="note">In detail: <a href="features.html">Features</a> · <a href="security.html">Guardrails &amp; security</a> · <a href="docs/index.html">Documentation</a>.</p>
  </div>
</section>

<section class="section alt" aria-labelledby="oberflaeche-kurz">
  <div class="wrap split">
    <div>
      <p class="eyebrow">Admin UI</p>
      <h2 id="oberflaeche-kurz" class="h2-plain">Traffic, cost and health at a glance.</h2>
      <p class="muted-lead">The admin UI is embedded in the binary. It shows requests, tokens, cost, latency, errors and cache hits per team and model, manages models, keys, guardrails and MCP servers, and follows your system's light/dark setting.</p>
      <ul class="checks">
        <li><strong>Log explorer</strong> with fallback attempts, cache hits and cost per request</li>
        <li><strong>Costs</strong> with trends, cost drivers, budget forecasts and chargeback export</li>
        <li><strong>Playground</strong> on behalf of a key – with its limits and guardrails</li>
        <li><strong>Guardrail profiles</strong> (basic, strict, open) with a diff before applying</li>
        <li><strong>YAML import/export</strong> with dry run, OIDC sign-in, roles</li>
      </ul>
      <p class="note">More screenshots: <a href="admin-ui.html">The admin UI</a>.</p>
    </div>
    <figure class="shot">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="../assets/img/ui/uebersicht-dunkel.webp" width="1200" height="1307">
        <img src="../assets/img/ui/uebersicht-hell.webp" width="1200" height="1307" loading="lazy" decoding="async" alt="Admin UI overview for the fictitious organization Acme GmbH: 2.6 million requests, 2.5 billion tokens, cost, p95 latency, 0.8 percent error rate and 26.8 percent cache hit rate in 24 hours, with a time series, top model groups and provider traffic shares below. The UI is in German.">
      </picture>
      <figcaption>Overview – real UI (German), fictitious sample data.</figcaption>
    </figure>
  </div>
</section>

<section class="section" aria-labelledby="ablauf">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">How a request flows</p>
      <h2 id="ablauf">Everything from memory – no database on the hot path.</h2>
      <p>Keys, grants, limits and plugin chains live in RAM as an immutable configuration snapshot. Changes take effect on all instances in under a second; if the database fails, the gateway keeps running with the last known state.</p>
    </div>
    <ol class="steps">
      <li><h3>Authenticate</h3><p>API key (stored only as a hash) or an agent's signed token. Result: organization, team, grants and limits.</p></li>
      <li><h3>Check</h3><p>Model access and tool policies are applied, limits and budgets reserved; guardrails inspect and mask the prompt.</p></li>
      <li><h3>Forward</h3><p>Cache hits answer immediately. Otherwise routing picks a deployment, translates to the provider format and streams back chunk by chunk.</p></li>
      <li><h3>Account</h3><p>Usage settles the reservation, costs are recorded, and the log event goes to the batch writer without blocking.</p></li>
    </ol>
    <p class="note">Details: <a href="architecture.html">Architecture</a> · Measurements: <a href="docs/performance.html">Performance and load comparison</a>.</p>
  </div>
</section>

<section class="section alt" aria-labelledby="anbieter">
  <div class="wrap">
    <div class="section-head">
      <p class="eyebrow">Providers</p>
      <h2 id="anbieter">Your credentials, your contracts.</h2>
      <p>SymphonAI calls providers with the operator's stored credentials. Secrets are encrypted (AES-256-GCM) in the database or read from the environment and files.</p>
    </div>
    <div class="svc">
      <div class="table-wrap" tabindex="0" role="region" aria-label="Supported providers"><table>
        <caption class="sr-only">Supported providers and authentication methods</caption>
        <thead><tr><th scope="col">Provider</th><th scope="col">Authentication</th></tr></thead>
        <tbody>
          <tr><td>OpenAI</td><td>API key</td></tr>
          <tr><td>Azure OpenAI, Claude in Azure AI Foundry</td><td>API key or Microsoft Entra ID (client secret, certificate, workload identity, managed identity)</td></tr>
          <tr><td>Anthropic</td><td>API key</td></tr>
          <tr><td>AWS Bedrock</td><td>SigV4 or API key</td></tr>
          <tr><td>Google Gemini API, Vertex AI</td><td>API key or service account</td></tr>
          <tr><td>Mistral</td><td>API key</td></tr>
          <tr><td>Ollama, vLLM, OpenAI-compatible endpoints</td><td>optional API key; private addresses only when explicitly allowed</td></tr>
        </tbody>
      </table></div>
    </div>
  </div>
</section>

<section class="section cta" aria-labelledby="start-cta">
  <div class="wrap">
    <div>
      <p class="eyebrow">Try it</p>
      <h2 id="start-cta">Your first request in five minutes.</h2>
      <p>Get the binary or container image from the release (or build it yourself), generate a master key, start – the admin UI walks you through organization, credentials, model group and API key. Or apply everything as YAML.</p>
      <div class="buttons">
        <a class="btn primary" href="quickstart.html">Quickstart</a>
        <a class="btn" href="https://github.com/mupf-dev/ai-gw/releases/tag/v0.15.0" rel="noopener">Release v0.15.0</a>
        <a class="btn" href="https://github.com/mupf-dev/ai-gw" rel="noopener">Repository on GitHub</a>
        <a class="btn" href="contribute.html">Contribute</a>
      </div>
    </div>
    <div class="status">
      <p><span class="tag">Status · December 2026</span></p>
      <p>Release <strong>v0.15.0</strong> was published on 2026-12-18: cost and usage can be analysed per user – in cost analysis, budget forecasts, the chargeback export and the request log –, every user has a detail page, and per-user budgets, limits and models can be managed in the admin UI. When an application signs in with a delegated token on behalf of a user, budget and cost count for that user. Since v0.14.0, budget, limits and model access apply per user across all of their keys. An optional LiteLLM-compatible admin API (<code>/key/*</code>, <code>/user/*</code>, <code>/team/*</code>) lets tools that manage LiteLLM today switch over without changes. Also new: Claude via Vertex AI, derived model capabilities for Gemini and reasoning for Claude on Bedrock. Since v0.13.0 applications learn via the <code>x-aigw-notice</code> header (and in <code>_meta</code> for MCP) when the gateway changes something – removed or hidden tools, dropped parameters, masked content. The provider adapters follow the current APIs: model rules for new Claude and Gemini models, structured output on Bedrock, Gemini without storing requests, <code>/v1/messages/count_tokens</code>, notices about deprecated models and endpoints and current prices. For AI desktops there are model capabilities in <code>/v1/models</code>, cost per response and tags in cost analysis. Since v0.12.0 the gateway shows on its own what applications do: on its own what applications do. Tools of MCP servers automatically appear in the <a href="features.html#agenten">tool inventory</a> and can be allowed or blocked with one click – including for <code>/mcp</code>. Every session creates an observed run with a timeline of tool calls, LLM requests and denials, without any run token (<code>runs.auto</code>, can be turned off). Tools and runs update live in the admin UI. Since v0.11.0 there is post-quantum TLS (X25519MLKEM768) for incoming and outgoing connections and OpenTelemetry following the GenAI and MCP conventions. Since v0.10.0, agents with Microsoft Entra Agent ID call MCP servers with their own identity or on behalf of a user – only for explicitly allowed blueprints, with a dedicated level for grants and credentials and the agent shown in the request log, tracing and run control. This completes flexible MCP upstream authentication. Since v0.9.0, everyone connects to MCP services such as GitHub via OAuth under “My connections” or stores a personal token; credentials are kept encrypted in the gateway, refreshed automatically and can be disconnected at any time. Since v0.8.0, MCP servers can act on behalf of the signed-in user – with Microsoft Entra on-behalf-of, the gateway exchanges the user’s Entra token for its own token for the upstream (e.g. Microsoft Graph) without passing the incoming token on; sessions and connections are separated per user. Since v0.7.0, MCP servers authenticate upstream with authentication profiles – shared secret, OAuth client credentials or managed identity – assignable per organization, team and key. Since v0.6.0, MCP grants also apply globally and to whole organizations, with upper limits and an “effective for …” check. Since v0.5.0, <a href="admin-ui.html">budgets</a> for organizations, teams, keys and deployments are fully configurable in the admin UI, including warning thresholds, hard limit and enforcement. Since v0.4.0, the project is called <strong>SymphonAI</strong> (formerly ai-gw); binary, environment variables, image and Helm chart keep their names, existing installations keep working unchanged. Since v0.3.0, everything essential can be <a href="admin-ui.html#konfiguration">configured in the admin UI</a>: tool policies with conditions, runtime settings with the origin of each value, egress rules, webhooks with test delivery and the startup configuration. Configuration as code stays authoritative: startup values set via YAML or environment variable take precedence, and resources can still be managed as GitOps manifests. Since v0.2.1 there is <a href="features.html#agenten">run control for agents</a>. As before, there are binaries for linux amd64 and arm64, a multi-arch container image and a Helm chart, with checksums, SBOM and Sigstore attestations. Until 1.0, configuration and admin API may change incompatibly.</p>
      <p><a href="roadmap.html">Status &amp; roadmap</a></p>
    </div>
  </div>
</section>
:::
