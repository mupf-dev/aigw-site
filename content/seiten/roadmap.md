title: Status & Roadmap
summary: Wo SymphonAI Anfang Dezember 2026 steht – Release v0.4.0 mit neuem Produktnamen, v0.3.0 mit der Konfiguration in der Oberfläche, davor v0.2.1 mit Phase 16 „Lauf-Kontrolle“ für Agenten, was umgesetzt ist und welche Themen als Nächstes anstehen.
toc: ja
---
## Stand Anfang Dezember 2026 {#stand}

SymphonAI ist seit November 2026 öffentlich; am 2026-11-25 ist mit **v0.1.0** das erste Release
erschienen, am 2026-12-08 folgten **v0.2.1** und **v0.3.0**. Der geplante Funktionsumfang der ersten Version ist **umgesetzt und getestet**: Datenebene mit OpenAI- und Anthropic-Eingang, alle genannten
Anbieter, Routing und Resilienz, Mandanten, Limits und Budgets, Plugin-Kette mit Guardrails,
Antwort-Cache, MCP-Gateway, Admin-API und Admin-UI, GitOps, Beobachtung, SQLite und Postgres,
Container-Image. Seitdem sind unter anderem WASM-Plugins mit Signaturen, Tool-Inventar und
Tool-Richtlinien, weitere Guardrails (`prompt-leak`, `link-guard`, `language`, `schema-guard`,
unsichtbare Zeichen), Guardrail-Profile, Microsoft Entra ID an vielen Stellen,
Workload-/Agent-Identitäten (Microsoft Entra Agent ID), die Kostenanalyse mit Budget-Prognose und
Chargeback-Export, Budgets je Deployment mit Account-Rotation, Sigstore-Signaturen und
Vier-Augen-Freigabe für WASM-Module, das Container-Image für arm64, das Helm-Chart und die
Release-Lieferung mit Attestierungen hinzugekommen. Mit v0.2.1 ist Phase 16
„Lauf-Kontrolle“ für Agenten erschienen ([siehe unten](#phase-16)), mit v0.3.0 ist alles
Wesentliche in der Admin-UI konfigurierbar ([siehe unten](#release)). Das vollständige
[Changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) steht im Repository.

> **Release v0.15.0 veröffentlicht (2026-12-18):** Kosten und Nutzung je Nutzer (Kostenanalyse,
> Prognose, Chargeback-Export, Log-Explorer), Nutzer-Detailseite, Nutzerbudgets in der Admin-UI,
> wirksamer Nutzer bei delegierten Anmeldungen. Das Update braucht eine kurze Unterbrechung
> (Migration 0029) – [Release v0.15.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.15.0).

> **Release v0.14.0 veröffentlicht (2026-12-15):** Budgets, Limits und Modellfreigabe je Nutzer,
> abschaltbare LiteLLM-kompatible Admin-API für Keys, Nutzer und Teams, Claude über Vertex AI,
> Modell-Fähigkeiten für Gemini, Reasoning für Claude auf Bedrock –
> [Release v0.14.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.14.0).

> **Release v0.13.0 veröffentlicht (2026-12-14):** Hinweise an die Anwendung (`x-aigw-notice`),
> Anbieter-APIs Dezember 2026 (Claude-/Gemini-Modellregeln, Bedrock JSON-Schema, Gemini `store: false`,
> `count_tokens`, Abkündigungs-Header, Preise), Modell-Fähigkeiten, Kosten-Header und Tags –
> [Release v0.13.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.13.0).

> **Release v0.12.0 veröffentlicht (2026-12-14):** Tools der MCP-Server automatisch im
> Tool-Inventar, Freigeben/Sperren wirkt auf `/mcp`, automatische Läufe je Session (`runs.auto`),
> Tools und Läufe live in der Admin-UI – [Release v0.12.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.12.0).

> **Release v0.11.0 veröffentlicht (2026-12-10):** Post-Quanten-sicheres TLS (X25519MLKEM768,
> ein- und ausgehend, wählbar per YAML/Umgebung/UI), OpenTelemetry nach GenAI- und
> MCP-Semantic-Conventions mit OTLP-Metriken und Inhalten nur per Opt-in, MCP-Startwerte in der
> Admin-UI – [Release v0.11.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.11.0).

> **Release v0.10.0 veröffentlicht (2026-12-10):** MCP-Anmeldung für Agenten mit Microsoft Entra
> Agent ID (eigene Identität oder im Auftrag eines Nutzers, Ebene `agent`, Attribution), Stufe 5 –
> die flexible Upstream-Anmeldung ist damit vollständig. [Release v0.10.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.10.0).

> **Release v0.9.0 veröffentlicht (2026-12-09):** MCP-Verbindungen je Nutzer per OAuth
> (Authorization Code + PKCE, Self-Service „Meine Verbindungen“, verschlüsselter Token-Speicher)
> und eigene Tokens, Stufe 4 – [Release v0.9.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.9.0).

> **Release v0.8.0 veröffentlicht (2026-12-09):** MCP-Anmeldung je Nutzer per Microsoft Entra
> On-Behalf-Of (Token-Tausch statt Weiterreichen, Sessions je Nutzer), Stufe 3 –
> [Release v0.8.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.8.0).

> **Release v0.6.0 veröffentlicht (2026-12-09):** MCP-Freigaben global und je Organisation
> (`allow`/`limit`), Stufe 1 der flexiblen Upstream-Anmeldung –
> [Release v0.6.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.6.0).

> **Release v0.5.0 veröffentlicht (2026-12-09):** Budgets für Organisationen, Teams, Keys und
> Deployments vollständig in der Admin-UI –
> [Release v0.5.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.5.0).

> **Release v0.4.0 veröffentlicht (2026-12-09):** neuer Produktname SymphonAI (früher ai-gw), technische
> Namen wie Binary `aigw`, `AIGW_*`, Image und Helm-Chart bleiben unverändert –
> [Release v0.4.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.4.0).

> **Release v0.3.0 veröffentlicht (2026-12-08).** Alles Wesentliche ist jetzt in der Admin-UI
> konfigurierbar – Tool-Richtlinien mit Bedingungen, Laufzeit-Einstellungen, Egress-Regeln,
> Webhooks und die Startkonfiguration –, Configuration as Code bleibt führend. Wie bisher als
> Binaries für linux amd64 und arm64, als Multi-Arch-Container-Image und mit Helm-Chart, alle
> Artefakte mit Prüfsummen, SBOM und Sigstore-Attestierungen:
> [Release v0.3.0 auf GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.3.0) ·
> [Installation](schnellstart.html#release). Bis 1.0 können sich Konfiguration, Manifest-Format
> (`aigw/v1alpha1`) und Admin-API zwischen Minor-Versionen inkompatibel ändern.

## Umgesetzt {#umgesetzt}

| Bereich | Stand |
|---|---|
| Endpunkte | Chat Completions, Messages, Responses, Embeddings, Bilder, Audio, Models; Streaming mit Backpressure |
| Anbieter | OpenAI, Azure OpenAI, Claude in Azure AI Foundry, Anthropic, AWS Bedrock, Gemini, Vertex AI, Mistral, Ollama, vLLM, OpenAI-kompatibel |
| Routing | Modellgruppen, fünf Strategien (darunter `budget-balanced`), Prioritäten, Retries, Fallbacks, Circuit Breaker, Health Checks |
| Zugriff | Organisationen, Teams, Nutzer, virtuelle Keys, Workload-/Agent-Identitäten (JWT, Entra Agent ID) |
| Limits und Kosten | Anfrage-, Token- und Parallelitäts-Limits, Budgets, Budgets je Deployment mit Account-Rotation, Preise mit Vorschlägen, drei Zähler-Backends, Kostenanalyse mit Prognose und Chargeback-Export |
| Guardrails | `pii`, `prompt-filter`, `prompt-leak`, `link-guard`, `language`, `schema-guard`, `content-safety`, Profile |
| Erweiterung | Plugin-Kette, Webhooks, WASM-Plugins in der Sandbox mit Ed25519- oder Sigstore-Signaturen und Vier-Augen-Freigabe |
| Tools und MCP | MCP-Gateway mit Freigaben, Tool-Inventar, Tool-Richtlinien; seit v0.2.1: eingebauter Server `aigw` mit `web_fetch`, Einstufung der Werkzeuge, Tool-Richtlinien mit Bedingungen auch auf `/mcp`, Guardrails und Plugins auf Tool-Argumenten und -Ergebnissen |
| Agenten-Egress | seit v0.2.1: Egress-Proxy (`CONNECT` ohne TLS-Aufbruch, Domainlisten je Team/Key, SNI-Abgleich, SSRF-Schutz), Rollen `llm`/`mcp`/`egress` für getrennten Betrieb, Laufkennung mit Not-Aus und Laufzustand, Freigabe schreibender Aufrufe, Zeitleiste je Lauf, Rezept für Claude Code |
| Cache | exakt (RAM, Redis) und semantisch (HNSW, pgvector, Redis Search) |
| Konfiguration | seit v0.3.0: Laufzeit-Einstellungen, Egress-Regeln und Webhooks als Ressourcen, Startkonfiguration mit Herkunft je Wert und Overrides für den nächsten Start, alles in der Admin-UI und per GitOps; Vorrang für Configuration as Code |
| Betrieb | Admin-UI, Admin-API (OpenAPI), OIDC und Rollen, GitOps, Audit-Log mit Hash-Kette, Prometheus, OpenTelemetry, Compose, Kubernetes, Helm-Chart |
| Leistung | Lastmessungen und Vergleich mit LiteLLM unter gleichen Bedingungen ([Messwerte](doku/leistung.html)) |

## Release v0.3.0 {#release}

Release v0.3.0 (2026-12-08) macht alles Wesentliche in der Admin-UI konfigurierbar, ohne
Configuration as Code aufzugeben:

- **Lauf-Kontrolle in der UI:** Formulare für Tool-Richtlinien mit Bedingungen (`when`:
  Laufzustand, Laufkennung, Einstufung) und Geltungsbereich (`appliesTo`), Guardrails und Plugins
  für Tool-Aufrufe über `/mcp`, `requireRun` an MCP-Freigaben; Admins stellen Laufkennungen
  direkt auf der Seite „Läufe“ aus.
- **Neue Ressourcen:** `GatewaySettings` (Seite „Einstellungen“, wirksamer Wert und Herkunft je
  Feld, ohne Neustart auf allen Instanzen), `EgressPolicy` (Seite „Egress“, Allow-/Denylisten je
  Ebene) und `Webhook` (Seite „Webhooks“, Ereignisauswahl, Signatur-Secret, Testversand).
- **Startkonfiguration in der UI:** wirksame Startwerte mit Herkunft, Geheimnisse redigiert;
  neustartpflichtige Werte als Override für den nächsten Start mit Diff und YAML-Schnipsel; per
  YAML oder Umgebung gesetzte Werte erscheinen als „durch Deployment festgelegt“.
- **Configuration as Code bleibt führend:** Vorrang für Startwerte Standard < UI-Override <
  YAML < Umgebung; Ressourcen per GitOps-Manifest, Nur-YAML-Modus; Beispiel
  `config/examples/runtime-settings/`.
- **Behoben:** SQLite wartet bei gleichzeitigen Schreibvorgängen auf die Schreibsperre
  (`BEGIN IMMEDIATE`) statt sporadisch mit „database is locked“ abzubrechen; das Bearbeiten
  einer Tool-Richtlinie bzw. MCP-Freigabe verliert `when`/`appliesTo`/`requireRun` nicht mehr.
- **Entwicklung:** Die CI läuft jetzt als Forgejo-Actions-Workflow.
- **Lieferung** wie bisher: Binaries `ai-gw-0.3.0-linux-amd64.tar.gz` und `…-linux-arm64.tar.gz`
  (glibc ≥ 2.34), Multi-Arch-Container-Image mit den Tags `0.3.0`, `0.3` und `latest`,
  Helm-Chart `deploy/helm/ai-gw`, dazu `SHA256SUMS`, SBOM und Sigstore-Attestierungen.

Download und Notizen: [Release v0.3.0 auf GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.3.0).

### Release v0.2.1 {#release-0-2-1}

Release v0.2.1 (2026-12-08) brachte Phase 16 „Lauf-Kontrolle“ für Agenten:

- **Laufkennung und Not-Aus:** jeder Agentenlauf mit eigenem Run-Token, Sperre einzeln oder als
  Not-Aus je Key/Team, wirksam auf allen Instanzen; CLI `aigw run-token`.
- **Einstufung und Laufzustand:** Werkzeuge nach Herkunft und Wirkung eingestuft; Läufe, die
  fremde oder vertrauliche Inhalte gelesen haben, werden markiert (Taint) und unterliegen
  strengeren Regeln.
- **Freigaben:** schreibende Aufrufe nur nach Freigabe, gebunden an den Hash der Parameter, mit
  Vier-Augen-Prinzip; Agenten warten mit dem Werkzeug `aigw__approval_status` auf die Entscheidung.
- **Traceability:** Zeitleiste je Lauf mit Export und einem OTel-Trace je Lauf.
- **Guardrails auf `/mcp`:** Prüfung von Tool-Argumenten und -Ergebnissen mit Guardrails und
  Plugins, Erkennung eingeschleuster Anweisungen.
- **Werkzeuge und Betrieb:** eingebautes `web_fetch`, Rollen `llm`/`mcp`/`egress`, Egress-Proxy,
  Rezept für Claude Code.
- **Sicherheit:** wasmtime 50.0.4, serde_json 1.0.157.

Download und Notizen: [Release v0.2.1 auf GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.2.1).

Das Release [v0.1.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.1.0) (2026-11-25) war die erste
veröffentlichte Version: Binaries, Container-Image und Helm-Chart mit Prüfsummen, SBOM und
Attestierungen, Tokenizer-Tabellen per `aigw tokenizer fetch`, Code unter FSL-1.1-ALv2,
Plugin-Schnittstelle (WIT) unter Apache-2.0, Dokumentation unter CC BY 4.0.

## Phase 16: Lauf-Kontrolle {#phase-16}

Ziel der Phase: Agenten (etwa Claude Code in einer Sandbox) so anbinden, dass jeder
Lauf erkennbar, begrenzbar und nachvollziehbar ist. Das Gateway wird zum Tool-Gateway und
„Pförtner“ – für Modelle, Werkzeuge und jeden weiteren ausgehenden Verkehr.

| Baustein | Stand |
|---|---|
| Egress-Proxy für Paketquellen, git und Downloads – Allowlist je Team/Key, SNI-Abgleich, SSRF-Schutz, Proxy-Anmeldung mit API-Key oder JWT, Limits, Metriken | **veröffentlicht** (v0.2.1) |
| Eingebauter MCP-Server `aigw` mit `web_fetch` | **veröffentlicht** (v0.2.1) |
| Rollen `server.roles` für getrennten Betrieb von LLM- und Tool-Gateway | **veröffentlicht** (v0.2.1) |
| Laufkennung je Agentenlauf mit kurzlebigem Run-Token, Sperre einzeln und Not-Aus je Key/Team, CLI `aigw run-token` | **veröffentlicht** (v0.2.1) |
| Einstufung der Werkzeuge (Herkunft der Inhalte, Wirkung nach außen) | **veröffentlicht** (v0.2.1) |
| Laufzustand – fremde oder vertrauliche Inhalte gelesen – mit Regeln, Profil `strict`, Abflusssperre für vertrauliche Läufe, Ablehnungen als Sicherheitsereignis | **veröffentlicht** (v0.2.1) |
| Freigabe schreibender Aufrufe, gebunden an einen Hash der Parameter (RFC 8785, SHA-256), Vier-Augen-Prinzip, genau einmal ausgeführt | **veröffentlicht** (v0.2.1) |
| Werkzeug `aigw__approval_status`: Agent fragt den Stand seiner Freigabe ab und wartet bis zu 60 s auf die Entscheidung (Long-Poll, über Instanzen per Postgres `NOTIFY`) | **veröffentlicht** (v0.2.1) |
| Traceability-Zeitleiste je Lauf mit Export (JSON/NDJSON) und einem OTel-Trace je Lauf | **veröffentlicht** (v0.2.1) |
| Admin-UI: Seiten „Läufe“ (mit Not-Aus) und „Freigaben“, Einstufung im MCP-Server-Formular | **veröffentlicht** (v0.2.1) |
| Prüfung von Tool-Argumenten und -Ergebnissen mit Guardrails und Plugins (auch WASM), PII-Maskierung vertraulicher Ergebnisse, Erkennung eingeschleuster Anweisungen als Signal | **veröffentlicht** (v0.2.1) |
| Anbindung von Claude Code: Rezept, Beispielkonfiguration, Ende-zu-Ende-Test mit dem echten Binary | **veröffentlicht** (v0.2.1) |

Damit ist die Phase vollständig umgesetzt und mit v0.2.1 veröffentlicht. Die Bausteine beschreibt
[Agenten kontrolliert anbinden](funktionen.html#agenten) und [Freigaben](funktionen.html#freigaben), die Einrichtung
[Mit Claude Code nutzen](schnellstart.html#claude-code). Im Egress-Proxy ersetzt die Laufkennung den API-Key in der
Proxy-URL; so hängt auch der übrige ausgehende Verkehr am Laufzustand.

## Als Nächstes {#naechstes}

- **MCP-Anmeldung abrunden:** Abnahme gegen echte Tenants und Anbieter, eingebautes Werkzeug für
  die eigenen Verbindungen, Verbinden direkt im Client (URL-Elicitation, MCP-Protokoll 2026-07-28).
- **Post-Quanten-Signaturen (ML-DSA)**, sobald WebPKI, Identitätsanbieter und Sigstore sie anbieten.

## Danach {#danach}

Themen, die in den Konzepten als offen oder „später“ markiert sind – ohne feste Reihenfolge:

- **MCP-Server für die Administration**, erzeugt aus der OpenAPI-Spezifikation, damit Admin-API,
  UI und MCP gleichwertig sind.
- **MCP-Gateway:** Sessions über mehrere Instanzen, Wiederaufnahme von SSE-Strömen, Freigaben auf
  Ressourcen- und Prompt-Ebene.
- **WASM-Plugins:** Sigstore-Prüfung auch für Rekor v2 und RFC-3161-Zeitstempel (TSA), weitere
  Host-Funktionen, asynchrone Ausführung.
- **Budgets:** ein gemeinsames Budget je Anbieter-Account über mehrere Deployments hinweg (heute
  hängt das Budget am einzelnen Deployment).
- **Sicherheitsrichtlinie** und vertraulicher Meldeweg direkt im Repository.
- **Leistung:** schnellerer Stream-Pfad (weniger kleine Allokationen je Chunk), gebündelte
  Zähler-Aufrufe für Redis, Request-Log-Writer auf eigenem Kern.
- **Logs:** optionales Backend für sehr große Log-Mengen.
- **Einbindung in Plattformen:** SymphonAI ist API-first, ein Binary und deklarativ konfigurierbar,
  damit Plattformen es einbinden können – etwa [BYOC (Build Your Own Cloud)](https://mupf-dev.github.io/cloud-project-site/),
  dessen Dienstkatalog ein AI-Gateway vorsieht.

Wünsche und Prioritäten aus der Praxis sind willkommen: [Mitmachen](mitmachen.html).
