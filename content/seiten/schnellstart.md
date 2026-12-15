title: Schnellstart
summary: SymphonAI aus dem Release installieren (Binary, Container-Image, Helm) oder mit Docker aus den Quellen starten, die Admin-UI öffnen, einen Anbieter anbinden und den ersten Request senden – dazu Docker Compose mit Postgres und Redis, Kubernetes und Betrieb ohne Container.
toc: ja
---
> **Release v0.14.0** (2026-12-15) ist die aktuelle Version: Budgets je Nutzer, LiteLLM-kompatible Admin-API und weitere Anbieter für KI-Desktops
> (Vorgänger: v0.14.0 mit Hinweisen an die Anwendung und Anbieter-APIs Dezember 2026, v0.12.0 mit Tools der MCP-Server im Inventar und automatischen Läufen, v0.11.0 mit Post-Quanten-TLS und OpenTelemetry nach GenAI-Standard, v0.10.0 mit MCP-Anmeldung für Agenten (Entra Agent ID), v0.9.0 mit MCP-Verbindungen je Nutzer per OAuth, v0.8.0 mit MCP-Anmeldung per Entra On-Behalf-Of, v0.7.0 mit MCP-Upstream-Anmeldung mit Profilen, v0.6.0 mit MCP-Freigaben global und je Organisation, v0.5.0 mit Budgets in der Admin-UI, v0.4.0 mit dem neuen Produktnamen SymphonAI, v0.3.0 mit der Konfiguration in der Admin-UI, v0.2.1 mit der Lauf-Kontrolle
> für Agenten, v0.1.0 vom 2026-11-25). Bis 1.0 können sich
> Konfiguration, Manifest-Format und Admin-API inkompatibel ändern – das
> [Changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) nennt solche Änderungen.

## Installation aus dem Release {#release}

Jeder Release auf der [Release-Seite](https://github.com/mupf-dev/ai-gw/releases/tag/v0.14.0)
liefert fertige Binaries, ein Container-Image und das Helm-Chart im Quellstand des Tags. Alle
Artefakte sind über Sigstore attestiert (SLSA-Build-Provenance und SBOM).

| Artefakt | Inhalt |
|---|---|
| `ai-gw-0.14.0-linux-amd64.tar.gz`, `ai-gw-0.14.0-linux-arm64.tar.gz` | Binary `aigw` mit eingebetteter Admin-UI (glibc ≥ 2.34: Debian 12+, Ubuntu 22.04+, RHEL/Alma/Rocky 9+), Beispielkonfiguration `config/aigw.example.yaml`, Lizenz, Lizenzübersicht, Changelog |
| Container-Image | Multi-Arch (amd64 + arm64), distroless, nicht-root; Tags `0.14.0`, `0.14` und `latest` |
| `SHA256SUMS` | Prüfsummen der Archive und des SBOM |
| `ai-gw-0.14.0.cdx.json` | SBOM (CycloneDX) |
| `ai-gw-0.14.0.provenance.sigstore.json` | SLSA-Build-Provenance der Archive (Sigstore-Bundle) |

**Binary** (linux amd64 oder arm64):

```sh
V=0.14.0; A=amd64                                          # oder arm64
curl -fLO https://github.com/mupf-dev/ai-gw/releases/download/v$V/ai-gw-$V-linux-$A.tar.gz
curl -fLO https://github.com/mupf-dev/ai-gw/releases/download/v$V/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing && tar -xzf ai-gw-$V-linux-$A.tar.gz
./ai-gw-$V-linux-$A/aigw keygen --out master-key
AIGW_MASTER_KEY="$(cat master-key)" ./ai-gw-$V-linux-$A/aigw serve \
  -c ai-gw-$V-linux-$A/config/aigw.example.yaml           # SQLite ./aigw.db, :4000/:4001
```

Die Herkunft lässt sich zusätzlich mit `gh attestation verify` (GitHub CLI) prüfen – für die
Archive wie für das Image. Die vollständigen Befehle mit Repository-Angabe stehen in den
Notizen auf der Release-Seite und im README; sie bestätigen, dass ein Artefakt aus dem
Release-Workflow des Repositorys stammt.

**Container-Image:** Name und Tags stehen auf der Release-Seite und im README. Gestartet wird es
wie in [Abschnitt 1](#starten), nur mit dem Release-Image statt des selbst gebauten
`ai-gw:dev`.

**Helm** (Kubernetes ≥ 1.29): Das Chart liegt im Repository unter `deploy/helm/ai-gw` und wird
aus dem Quellstand des Tags installiert. Es legt keine Secrets an; der Master-Key (erzeugt mit
`aigw keygen --out master-key`) kommt aus einem vorhandenen Secret:

```sh
git clone --branch v0.14.0 https://github.com/mupf-dev/ai-gw.git && cd ai-gw
kubectl create namespace aigw
kubectl -n aigw create secret generic aigw-master-key --from-file=master-key=./master-key
helm install ai-gw ./deploy/helm/ai-gw -n aigw --set masterKey.existingSecret=aigw-master-key
```

> **Tokenizer-Tabellen.** Binary und Image enthalten die tiktoken-Rangtabellen von OpenAI
> nicht. `aigw tokenizer fetch` lädt sie einmalig und prüft ihre SHA-256-Summen (im Container:
> `tokenizer fetch` mit dem Daten-Volume, im Helm-Chart per Wert `tokenizer.fetch.enabled` als
> Init-Container). Ohne Tabellen schätzt SymphonAI die Tokens für GPT-Modelle per Heuristik.

## 1. Aus den Quellen bauen und starten {#starten}

```sh
git clone https://github.com/mupf-dev/ai-gw.git && cd ai-gw
docker build -t ai-gw:dev .                              # Image bauen (BuildKit)
docker run --rm ai-gw:dev keygen > aigw-master-key       # Master-Key erzeugen
docker volume create aigw-data
docker run -d --name aigw --read-only --cap-drop ALL --security-opt no-new-privileges \
  -p 127.0.0.1:4000:4000 -p 127.0.0.1:4001:4001 \
  -e AIGW_MASTER_KEY="$(cat aigw-master-key)" \
  -e AIGW_SECRET_OPENAI_API_KEY="sk-…" \
  -v aigw-data:/data ai-gw:dev
docker logs aigw 2>&1 | grep Bootstrap-Token             # einmaliges Admin-Token
```

Wer das Release-Image nutzt, überspringt `git clone` und `docker build` und setzt dessen Namen
statt `ai-gw:dev` ein. Das Image ist distroless, läuft ohne Root mit schreibgeschütztem
Dateisystem und bringt einen Healthcheck mit; es lässt sich für amd64 und arm64 bauen. Der Master-Key verschlüsselt alle
gespeicherten Zugangsdaten – getrennt von Datenbank-Backups aufbewahren. Statt der
Umgebungsvariablen ist eine Datei als Docker- oder Kubernetes-Secret besser
(`AIGW_SECRETS__MASTER_KEY_FILE`).

Port 4000 ist die **Datenebene** für Anwendungen, Port 4001 die **Steuerebene** mit Admin-UI,
Admin-API und Metriken. Beide hier nur an `127.0.0.1` gebunden.

## 2. Admin-UI öffnen {#admin-ui}

`http://localhost:4001/admin/` mit dem Bootstrap-Token öffnen. Das Token erlischt automatisch,
sobald sich ein globaler Admin per OIDC angemeldet hat oder ein Admin-API-Key mit Rolle `admin`
existiert. In der UI nacheinander anlegen:

1. eine **Organisation** (und bei Bedarf Teams),
2. **Zugangsdaten** für einen Anbieter – im Beispiel ein Verweis auf die Umgebungsvariable
   `AIGW_SECRET_OPENAI_API_KEY`, nie der Klartext im Manifest,
3. eine **Modellgruppe** mit einem **Deployment**,
4. einen **API-Key** für die Anwendung.

## 3. Oder alles als YAML {#yaml}

Dieselben Ressourcen lassen sich als Manifeste anwenden – in der UI unter „YAML-Import/-Export“,
per Admin-API oder mit `aigw config apply`. Das Beispiel `config/examples/minimal/resources.yaml`
aus dem Repository:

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

Weitere Beispiele im Repository unter `config/examples/`: Anbieter, Teams und Budgets,
Guardrails, Cache, MCP, GitOps und ein Aufbau mit Postgres und Redis.

> **Automatische Deployments:** Alles, was die Admin-UI einstellt, lässt sich auch als Code
> festlegen – Startwerte in `aigw.yaml` oder als Umgebungsvariable `AIGW_<ABSCHNITT>__<FELD>`,
> Ressourcen (auch `GatewaySettings`, `EgressPolicy` und `Webhook`) als Manifeste per
> `aigw config apply` oder `config:apply` aus der CI. Per YAML oder Umgebung gesetzte Startwerte
> haben Vorrang vor Änderungen in der UI und erscheinen dort als „durch Deployment festgelegt“;
> mit `gitops.read_only_admin: true` ist die UI nur noch lesend. Beispiel:
> `config/examples/runtime-settings/`.

## 4. Erster Request {#request}

Einen API-Key in der UI anlegen (der Klartext erscheint nur einmal) und mit jedem
OpenAI-kompatiblen Client verwenden:

```sh
curl -s localhost:4000/v1/chat/completions -H "authorization: Bearer sk-aigw-…" \
  -H 'content-type: application/json' \
  -d '{"model":"gpt-4o-mini","messages":[{"role":"user","content":"Hallo"}]}'
```

In SDKs genügt es, die Basis-URL auf `http://localhost:4000/v1` und den Key auf den
virtuellen Key zu setzen. Anthropic-Clients nutzen `POST /v1/messages` mit dem Key im Header
`x-api-key`. Die Anfrage erscheint sofort im Log-Explorer – mit Tokens, Kosten und Latenz.

## Docker Compose mit Postgres und Redis {#compose}

Für mehrere Instanzen oder größere Last liegt unter `deploy/compose/` ein Aufbau mit Postgres 17,
Redis 7 und optional einem OpenTelemetry-Collector bereit:

```sh
cd deploy/compose
cp env.example .env && $EDITOR .env                      # POSTGRES_PASSWORD setzen
mkdir -p secrets
docker run --rm ai-gw:dev keygen > secrets/aigw-master-key
sudo chown 65532:65532 secrets/aigw-master-key && sudo chmod 0400 secrets/aigw-master-key
docker compose up -d
docker compose ps                                        # aigw: healthy
```

## Kubernetes {#kubernetes}

`deploy/kubernetes/` enthält ein kustomize-Grundgerüst: ConfigMap mit der Startkonfiguration,
Deployment mit zwei Replikaten (nicht-root, schreibgeschütztes Dateisystem), Services für Daten-
und Steuerebene, Probes auf `/healthz` und `/readyz` sowie ein PodDisruptionBudget. Den Master-Key
als Secret einbinden, die Steuerebene nur intern veröffentlichen.

Bequemer ist das **Helm-Chart** `deploy/helm/ai-gw` (siehe [oben](#release)): Werte für Image,
Startkonfiguration, vorhandene Secrets für Master-Key und Datenbank-URL, Persistenz für SQLite,
optional Ingress und ServiceMonitor. Mit SQLite läuft genau eine Instanz; für mehrere Replikate
Postgres und Redis verwenden.

## Ohne Container {#binary}

SymphonAI ist ein einzelnes Binary – fertig für linux amd64 und arm64 aus dem
[Release](#release) oder selbst gebaut mit der Rust-Toolchain aus dem Repository (die
Admin-UI vorher mit pnpm); danach genügen `aigw keygen`, `aigw config check` und `aigw serve`,
gern als systemd-Dienst mit großzügigem Limit für Dateideskriptoren.

## Mit Claude Code nutzen {#claude-code}

Seit v0.2.1 lässt sich Claude Code vollständig über SymphonAI betreiben:
SymphonAI als **LLM-Gateway**, eine getrennte **Tool-Gateway-Instanz** für MCP mit Laufkennung,
Freigaben und Not-Aus, der **Egress-Proxy** für Paketquellen und git – und eine Firewall, die nur
diese drei Ziele zulässt. Fertige Beispiele: `managed-mcp.json` mit `headersHelper`, der über
`aigw run-token` Key und Laufkennung liefert, `managed-settings.json` und die
Gateway-Konfiguration. Ein Ende-zu-Ende-Test spielt den Ablauf mit dem echten Binary durch: Lauf
starten, fremde Inhalte lesen, Freigabe, einmalige Ausführung, Abflusssperre, Not-Aus,
vollständige Zeitleiste.

Grenze: Die eingebauten Werkzeuge von Claude Code laufen nicht über MCP, deshalb ist die
Netzsperre Pflicht; die Sandbox von Claude Code gilt nur für Bash. Anleitung:
[Rezept Claude Code](https://github.com/mupf-dev/ai-gw/blob/main/docs/betrieb/rezept-claude-code.md),
Beispiele in [config/examples/claude-code](https://github.com/mupf-dev/ai-gw/tree/main/config/examples/claude-code).

## Nächste Schritte {#weiter}

- **Anmeldung per OIDC** (Microsoft Entra ID, Keycloak oder ein anderer IdP) einrichten und
  Rollen an IdP-Gruppen binden.
- **Guardrail-Profil** „Basis“ global oder je Team anwenden: [Guardrails & Sicherheit](sicherheit.html).
- **Limits und Budgets** je Team setzen, Preise prüfen.
- **Monitoring** über `/metrics` und OpenTelemetry anbinden.
- **Härtung** nach [Betrieb und Härtung](doku/betrieb.html).
