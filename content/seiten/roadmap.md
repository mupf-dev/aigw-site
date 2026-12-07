title: Status & Roadmap
summary: Wo ai-gw Anfang Dezember 2026 steht – Release v0.2.1 mit Phase 16 „Lauf-Kontrolle“ für Agenten, was umgesetzt ist und welche Themen als Nächstes anstehen.
toc: ja
---
## Stand Anfang Dezember 2026 {#stand}

ai-gw ist seit November 2026 öffentlich; am 2026-11-25 ist mit **v0.1.0** das erste Release
erschienen, am 2026-12-08 folgte **v0.2.1**. Der geplante Funktionsumfang der ersten Version ist **umgesetzt und getestet**: Datenebene mit OpenAI- und Anthropic-Eingang, alle genannten
Anbieter, Routing und Resilienz, Mandanten, Limits und Budgets, Plugin-Kette mit Guardrails,
Antwort-Cache, MCP-Gateway, Admin-API und Admin-UI, GitOps, Beobachtung, SQLite und Postgres,
Container-Image. Seitdem sind unter anderem WASM-Plugins mit Signaturen, Tool-Inventar und
Tool-Richtlinien, weitere Guardrails (`prompt-leak`, `link-guard`, `language`, `schema-guard`,
unsichtbare Zeichen), Guardrail-Profile, Microsoft Entra ID an vielen Stellen,
Workload-/Agent-Identitäten (Microsoft Entra Agent ID), die Kostenanalyse mit Budget-Prognose und
Chargeback-Export, Budgets je Deployment mit Account-Rotation, Sigstore-Signaturen und
Vier-Augen-Freigabe für WASM-Module, das Container-Image für arm64, das Helm-Chart und die
Release-Lieferung mit Attestierungen hinzugekommen. Mit v0.2.1 ist Phase 16
„Lauf-Kontrolle“ für Agenten erschienen ([siehe unten](#phase-16)). Das vollständige
[Changelog](https://github.com/mupf-dev/ai-gw/blob/main/CHANGELOG.md) steht im Repository.

> **Release v0.2.1 veröffentlicht (2026-12-08).** Die Version bringt die Lauf-Kontrolle für
> Agenten (Laufkennung mit Not-Aus, Einstufung, Freigaben mit Vier-Augen-Prinzip, Traceability,
> Guardrails auf `/mcp`, Egress-Proxy) – als Binaries für linux amd64 und arm64, als
> Multi-Arch-Container-Image und mit Helm-Chart, alle Artefakte mit Prüfsummen, SBOM und
> Sigstore-Attestierungen:
> [Release v0.2.1 auf GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.2.1) ·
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
| Betrieb | Admin-UI, Admin-API (OpenAPI), OIDC und Rollen, GitOps, Audit-Log mit Hash-Kette, Prometheus, OpenTelemetry, Compose, Kubernetes, Helm-Chart |
| Leistung | Lastmessungen und Vergleich mit LiteLLM unter gleichen Bedingungen ([Messwerte](doku/leistung.html)) |

## Release v0.2.1 {#release}

Release v0.2.1 (2026-12-08) bringt Phase 16 „Lauf-Kontrolle“ für Agenten:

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
- **Lieferung** wie bisher: Binaries `ai-gw-0.2.1-linux-amd64.tar.gz` und `…-linux-arm64.tar.gz`
  (glibc ≥ 2.34), Multi-Arch-Container-Image mit den Tags `0.2.1`, `0.2` und `latest`,
  Helm-Chart `deploy/helm/ai-gw`, dazu `SHA256SUMS`, SBOM und Sigstore-Attestierungen.

Download und Notizen: [Release v0.2.1 auf GitHub](https://github.com/mupf-dev/ai-gw/releases/tag/v0.2.1).

Das vorherige Release [v0.1.0](https://github.com/mupf-dev/ai-gw/releases/tag/v0.1.0) (2026-11-25) war die erste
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

## Danach {#danach}

Themen, die in den Konzepten als offen oder „später“ markiert sind – ohne feste Reihenfolge:

- **MCP-Server für die Administration**, erzeugt aus der OpenAPI-Spezifikation, damit Admin-API,
  UI und MCP gleichwertig sind.
- **MCP-Gateway:** Sessions über mehrere Instanzen, Wiederaufnahme von SSE-Strömen, OAuth zum
  Upstream, Freigaben auf Ressourcen- und Prompt-Ebene.
- **WASM-Plugins:** Sigstore-Prüfung auch für Rekor v2 und RFC-3161-Zeitstempel (TSA), weitere
  Host-Funktionen, asynchrone Ausführung.
- **Budgets:** ein gemeinsames Budget je Anbieter-Account über mehrere Deployments hinweg (heute
  hängt das Budget am einzelnen Deployment).
- **Sicherheitsrichtlinie** und vertraulicher Meldeweg direkt im Repository.
- **Leistung:** schnellerer Stream-Pfad (weniger kleine Allokationen je Chunk), gebündelte
  Zähler-Aufrufe für Redis, Request-Log-Writer auf eigenem Kern.
- **Logs:** optionales Backend für sehr große Log-Mengen.
- **Einbindung in Plattformen:** ai-gw ist API-first, ein Binary und deklarativ konfigurierbar,
  damit Plattformen es einbinden können – etwa [BYOC (Build Your Own Cloud)](https://mupf-dev.github.io/cloud-project-site/),
  dessen Dienstkatalog ein AI-Gateway vorsieht.

Wünsche und Prioritäten aus der Praxis sind willkommen: [Mitmachen](mitmachen.html).
