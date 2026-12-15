title: Quickstart
summary: Install SymphonAI from the release (binary, container image, Helm) or start it with Docker from source, open the admin UI, connect a provider and send the first request – plus Docker Compose with Postgres and Redis, Kubernetes and running without containers.
toc: ja
de: schnellstart
---
> **Release v0.14.0** (2026-12-15) is the current version: per-user budgets, a LiteLLM-compatible admin API and more providers for AI desktops
> (previous: v0.14.0 with notices to the application and provider APIs December 2026, v0.12.0 with tools of MCP servers in the inventory and automatic runs, v0.11.0 with post-quantum TLS and GenAI-native OpenTelemetry, v0.10.0 with MCP authentication for agents (Entra Agent ID), v0.9.0 with MCP connections per user via OAuth, v0.8.0 with MCP authentication via Entra on-behalf-of, v0.7.0 with MCP upstream authentication with profiles, v0.6.0 with MCP grants globally and per organization, v0.5.0 with budgets in the admin UI, v0.4.0 with the new product name SymphonAI, v0.3.0 with configuration in the admin UI, v0.2.1 with run control for
> agents, v0.1.0 of 2026-11-25). Until 1.0, configuration,
> manifest format and admin API may change incompatibly – the
> [changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) lists such changes.

## Installing from the release {#release}

Every release on the [release page](https://github.com/mupf-dev/ai-gw/releases/tag/v0.14.0)
ships ready-made binaries, a container image and the Helm chart in the source tree of the tag.
All artifacts are attested via Sigstore (SLSA build provenance and SBOM).

| Artifact | Contents |
|---|---|
| `ai-gw-0.14.0-linux-amd64.tar.gz`, `ai-gw-0.14.0-linux-arm64.tar.gz` | binary `aigw` with embedded admin UI (glibc ≥ 2.34: Debian 12+, Ubuntu 22.04+, RHEL/Alma/Rocky 9+), example configuration `config/aigw.example.yaml`, license, third-party license overview, changelog |
| container image | multi-arch (amd64 + arm64), distroless, non-root; tags `0.14.0`, `0.14` and `latest` |
| `SHA256SUMS` | checksums of the archives and the SBOM |
| `ai-gw-0.14.0.cdx.json` | SBOM (CycloneDX) |
| `ai-gw-0.14.0.provenance.sigstore.json` | SLSA build provenance of the archives (Sigstore bundle) |

**Binary** (linux amd64 or arm64):

```sh
V=0.14.0; A=amd64                                          # or arm64
curl -fLO https://github.com/mupf-dev/ai-gw/releases/download/v$V/ai-gw-$V-linux-$A.tar.gz
curl -fLO https://github.com/mupf-dev/ai-gw/releases/download/v$V/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing && tar -xzf ai-gw-$V-linux-$A.tar.gz
./ai-gw-$V-linux-$A/aigw keygen --out master-key
AIGW_MASTER_KEY="$(cat master-key)" ./ai-gw-$V-linux-$A/aigw serve \
  -c ai-gw-$V-linux-$A/config/aigw.example.yaml           # SQLite ./aigw.db, :4000/:4001
```

The origin can additionally be checked with `gh attestation verify` (GitHub CLI) – for the
archives as well as for the image. The complete commands including the repository are in the
notes on the release page and in the README; they confirm that an artifact was built by the
repository's release workflow.

**Container image:** name and tags are listed on the release page and in the README. Start it as
in [section 1](#starten), just with the release image instead of the self-built `ai-gw:dev`.

**Helm** (Kubernetes ≥ 1.29): the chart lives in the repository under `deploy/helm/ai-gw` and is
installed from the source tree of the tag. It creates no secrets; the master key (generated with
`aigw keygen --out master-key`) comes from an existing secret:

```sh
git clone --branch v0.14.0 https://github.com/mupf-dev/ai-gw.git && cd ai-gw
kubectl create namespace aigw
kubectl -n aigw create secret generic aigw-master-key --from-file=master-key=./master-key
helm install ai-gw ./deploy/helm/ai-gw -n aigw --set masterKey.existingSecret=aigw-master-key
```

> **Tokenizer tables.** Binary and image do not contain OpenAI's tiktoken rank tables.
> `aigw tokenizer fetch` downloads them once and checks their SHA-256 sums (in a container:
> `tokenizer fetch` with the data volume; in the Helm chart as an init container via the value
> `tokenizer.fetch.enabled`). Without the tables SymphonAI estimates tokens for GPT models
> heuristically.

## 1. Build from source and start {#starten}

```sh
git clone https://github.com/mupf-dev/ai-gw.git && cd ai-gw
docker build -t ai-gw:dev .                              # build the image (BuildKit)
docker run --rm ai-gw:dev keygen > aigw-master-key       # generate a master key
docker volume create aigw-data
docker run -d --name aigw --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:4000:4000 -p 127.0.0.1:4001:4001 \
  -e AIGW_MASTER_KEY="$(cat aigw-master-key)" \
  -e AIGW_SECRET_OPENAI_API_KEY="sk-…" \
  -v aigw-data:/data ai-gw:dev
docker logs aigw 2>&1 | grep Bootstrap-Token             # one-time admin token
```

With the release image, skip `git clone` and `docker build` and use its name instead of
`ai-gw:dev`. The image is distroless, runs as non-root with a read-only file system and includes a
health check; it can be built for amd64 and arm64. The master key encrypts all stored credentials – keep
it separate from database backups. A file mounted as a Docker or Kubernetes secret is better than
the environment variable (`AIGW_SECRETS__MASTER_KEY_FILE`).

Port 4000 is the **data plane** for applications, port 4001 the **control plane** with admin UI,
admin API and metrics. Both are bound to `127.0.0.1` here.

## 2. Open the admin UI {#admin-ui}

Open `http://localhost:4001/admin/` with the bootstrap token. The token expires automatically as
soon as a global admin has signed in via OIDC or an admin API key with role `admin` exists. In the
UI, create in turn:

1. an **organization** (and teams if needed),
2. **credentials** for a provider – in the example a reference to the environment variable
   `AIGW_SECRET_OPENAI_API_KEY`, never the plaintext in a manifest,
3. a **model group** with a **deployment**,
4. an **API key** for the application.

## 3. Or everything as YAML {#yaml}

The same resources can be applied as manifests – in the UI under “YAML import/export”, via the
admin API or with `aigw config apply`. The example `config/examples/minimal/resources.yaml` from the
repository:

```yaml
apiVersion: aigw/v1alpha1
kind: Organization
metadata: {name: default}
spec:
  displayName: Standard
---
apiVersion: aigw/v1alpha1
kind: ProviderCredential
metadata: {name: openai}
spec:
  provider: openai
  data:
    apiKey:
      valueFrom: {env: AIGW_SECRET_OPENAI_API_KEY}
---
apiVersion: aigw/v1alpha1
kind: ModelGroup
metadata: {name: gpt-4o-mini}
spec: {}
---
apiVersion: aigw/v1alpha1
kind: Deployment
metadata: {name: gpt-4o-mini-openai}
spec:
  modelGroup: gpt-4o-mini
  provider: openai
  providerModel: gpt-4o-mini
  credential: openai
```

```sh
curl -s localhost:4001/admin/api/v1/config:apply -H "authorization: Bearer <bootstrap-token>" \
  -H 'content-type: application/yaml' --data-binary @config/examples/minimal/resources.yaml
```

More examples in the repository under `config/examples/`: providers, teams and budgets,
guardrails, cache, MCP, GitOps and a setup with Postgres and Redis.

> **Automated deployments:** Everything the admin UI configures can also be defined as code –
> startup values in `aigw.yaml` or as the environment variable `AIGW_<SECTION>__<FIELD>`,
> resources (including `GatewaySettings`, `EgressPolicy` and `Webhook`) as manifests via
> `aigw config apply` or `config:apply` from CI. Startup values set via YAML or environment take
> precedence over changes in the UI and appear there as “fixed by deployment”; with
> `gitops.read_only_admin: true` the UI becomes read-only. Example:
> `config/examples/runtime-settings/`.

## 4. First request {#request}

Create an API key in the UI (the plaintext is shown only once) and use it with any
OpenAI-compatible client:

```sh
curl -s localhost:4000/v1/chat/completions -H "authorization: Bearer sk-aigw-…" \
  -H 'content-type: application/json' \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hello"}]}'
```

In SDKs it is enough to set the base URL to `http://localhost:4000/v1` and the key to the virtual
key. Anthropic clients use `POST /v1/messages` with the key in the `x-api-key` header. The request
shows up in the log explorer right away – with tokens, cost and latency.

## Docker Compose with Postgres and Redis {#compose}

For multiple instances or higher load, `deploy/compose/` contains a setup with Postgres 17,
Redis 7 and optionally an OpenTelemetry collector:

```sh
cd deploy/compose
cp env.example .env && $EDITOR .env                      # set POSTGRES_PASSWORD
mkdir -p secrets
docker run --rm ai-gw:dev keygen > secrets/aigw-master-key
sudo chown 65532:65532 secrets/aigw-master-key && sudo chmod 0400 secrets/aigw-master-key
docker compose up -d
docker compose ps                                        # aigw: healthy
```

## Kubernetes {#kubernetes}

`deploy/kubernetes/` contains a kustomize baseline: a ConfigMap with the startup configuration, a
Deployment with two replicas (non-root, read-only file system), services for data and control
plane, probes on `/healthz` and `/readyz` and a PodDisruptionBudget. Mount the master key as a
secret and expose the control plane internally only.

The **Helm chart** `deploy/helm/ai-gw` is more convenient (see [above](#release)): values for
image, startup configuration, existing secrets for master key and database URL, persistence for
SQLite, optionally ingress and ServiceMonitor. With SQLite exactly one instance runs; use Postgres
and Redis for multiple replicas.

## Without containers {#binary}

SymphonAI is a single binary – ready-made for linux amd64 and arm64 from the
[release](#release) or built yourself with the Rust toolchain pinned in the repository (build the
admin UI with pnpm first); after that `aigw keygen`, `aigw config check` and `aigw serve` are all
you need, ideally as a systemd service with a generous file-descriptor limit.

## Using with Claude Code {#claude-code}

Since v0.2.1, Claude Code can run entirely through SymphonAI: SymphonAI as the
**LLM gateway**, a separate **tool gateway instance** for MCP with run ID, approvals and kill
switch, the **egress proxy** for package registries and git – and a firewall that allows only
these three destinations. Ready-made examples: `managed-mcp.json` with a `headersHelper` that
supplies key and run ID via `aigw run-token`, `managed-settings.json` and the gateway
configuration. An end-to-end test plays through the flow with the real binary: start a run, read
untrusted content, approval, single execution, exfiltration block, kill switch, complete timeline.

Limit: Claude Code's built-in tools do not go through MCP, so the network block is mandatory;
Claude Code's sandbox applies to Bash only. Guide:
[Claude Code recipe](https://github.com/mupf-dev/ai-gw/blob/main/docs/betrieb/rezept-claude-code.md)
(German), examples in [config/examples/claude-code](https://github.com/mupf-dev/ai-gw/tree/main/config/examples/claude-code).

## Next steps {#weiter}

- Set up **sign-in via OIDC** (Microsoft Entra ID, Keycloak or another IdP) and bind roles to IdP
  groups.
- Apply the **“basic” guardrail profile** globally or per team: [Guardrails & security](security.html).
- Set **limits and budgets** per team and review prices.
- Connect **monitoring** via `/metrics` and OpenTelemetry.
- **Harden** the setup following [Operations and hardening](docs/operations.html).
