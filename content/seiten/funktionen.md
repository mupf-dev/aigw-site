title: Funktionen
summary: Was SymphonAI heute kann – Endpunkte und Anbieter, Routing, Mandanten und Kostenanalyse, Guardrails, Cache, MCP-Gateway, Egress-Proxy und Lauf-Kontrolle für Agenten, Agent-Identitäten, Beobachtung, GitOps und Betrieb.
toc: ja
---
SymphonAI ist ein eigenständiges AI-Gateway nach dem Vorbild bekannter Produkte wie LiteLLM, Kong AI
Gateway und Azure AI Gateway (API Management). Der Schwerpunkt liegt auf einem schlanken,
schnellen heißen Pfad und einer modernen Web-Administration. Alles läuft in **einem Binary**:
Datenebene (Standard-Port 4000) und Steuerebene mit Admin-API, Admin-UI und Metriken (Standard-Port 4001),
optional ein Egress-Proxy für Agenten (Standard-Port 4003).

## Endpunkte und Formate {#endpunkte}

| Endpunkt | Zweck |
|---|---|
| `POST /v1/chat/completions` | OpenAI-kompatibler Chat, mit SSE-Streaming, Tools und Vision |
| `POST /v1/messages`, `/v1/messages/count_tokens` | Anthropic-Messages-API, Token-Zählung (Schätzung) |
| `POST /v1/responses` | OpenAI Responses (zustandslos) |
| `POST /v1/embeddings` | Embeddings |
| `POST /v1/images/generations`, `/v1/audio/*` | Bilder, Transkription, Übersetzung, Sprachausgabe |
| `GET /v1/models`, `GET /model_group/info` | für den Key freigegebene Modellgruppen mit Fähigkeiten (Reasoning-Stufen, Vision, Kontextgröße) |
| `/mcp`, `/mcp/{server}` | MCP-Gateway (Streamable HTTP), inklusive eingebautem Server `aigw` |
| `GET /healthz`, `GET /readyz` | Liveness und Readiness (auch Zustand „degraded“), zusätzlich `/health/liveliness` und `/health/readiness` |

Jede Anfrage wird in eine gemeinsame Zwischendarstellung übersetzt und von dort in das Format
des Anbieters – Tools und Function Calling, Bilder, Streaming-Ereignisse und Usage eingeschlossen.
Ein OpenAI-Client kann so ein Claude-Modell nutzen und umgekehrt; Fehler kommen im Format des
Eingangs zurück. Modellregeln passen Anfragen an die Eigenheiten neuer Claude- und Gemini-Modelle an
(Sampling, Thinking, Tool-Wahl). Jede Änderung, die das Gateway an einer Anfrage vornimmt – verworfene
Parameter, entfernte oder ausgeblendete Tools, maskierte Inhalte –, erfährt die Anwendung im Header
`x-aigw-notice` (bei MCP zusätzlich in `_meta`). Vollständige Antworten tragen ihre Kosten im Header
`x-aigw-cost`; Anfragen an abgekündigte Modelle oder Endpunkte bekommen `Deprecation`/`Sunset`.

## Anbieter {#anbieter}

OpenAI, Azure OpenAI (API-Key oder Microsoft Entra ID mit Client-Secret, Zertifikat, Workload
Identity oder Managed Identity, auch für Sovereign Clouds), Claude in Azure AI Foundry, Anthropic,
AWS Bedrock (SigV4 oder API-Key), Google Gemini API und Vertex AI (Service-Account), Mistral,
Ollama, vLLM, generische OpenAI-kompatible Endpunkte und ein eingebauter Mock-Anbieter für Tests.
Eine Anbieter-Übersicht in der UI zeigt je Anbieter und Endpunkt Anmeldeart, Deployments und
Zustand (Circuit Breaker, Health Checks); die Übersichtsseite zeigt zusätzlich den Verkehrsanteil.

## Routing und Resilienz {#routing}

- **Modellgruppen** mit öffentlichem Namen und Aliasen (z. B. `gpt-4o`, `openai/gpt-4o`) und
  beliebig vielen **Deployments** dahinter: Anbieter, Endpunkt, Anbieter-Modell, Zugangsdaten,
  Gewicht, Priorität, eigene Kapazität in RPM und TPM.
- **Strategien:** gewichtet, geringste Latenz, geringste Last, geringste Kosten und
  `budget-balanced` (gleichmäßige Verteilung nach Budgetverbrauch, siehe unten).
- **Prioritätsgruppen:** etwa reservierte Kapazität (PTU) vor nutzungsbasierter Abrechnung.
- **Retries** nur vor dem ersten Byte an den Client, mit exponentiellem Backoff und Beachtung von
  `Retry-After`; **Fallback-Ketten** über Modellgruppen hinweg, wahlweise nur für bestimmte
  Fehlerklassen; **Circuit Breaker** je Deployment, Health Checks und getrennte Timeouts für
  Verbindungsaufbau, erstes Byte, Pausen zwischen Chunks und Gesamtzeit.

## Mandanten, Limits und Kosten {#mandanten}

- Organisationen, Teams und Nutzer; **virtuelle API-Keys** mit Modellfreigaben, Ablauf, Rotation,
  Sperre und Widerruf. Keys werden nur als Hash gespeichert, der Klartext erscheint genau einmal.
- **Limits** für Anfragen, Tokens und gleichzeitige Anfragen je Key, Team, Organisation und
  Modellgruppe – in gleitenden Fenstern oder Kalenderzeiträumen, mit `429`, `Retry-After` und
  `x-ratelimit-*`-Headern. Zähler lokal, abgeglichen über Postgres oder exakt über Redis.
- **Kosten und Budgets:** Preistabelle je Modell und Zeitraum (mit Preisvorschlägen),
  Kostenrechnung je Anfrage, Budgets strikt mit Reservierung oder weich, Warnungen per Webhook.
- **Kostenanalyse (FinOps):** eigene Seite „Kosten“ in der Admin-UI mit Verlauf je Team,
  Organisation, Modellgruppe, Deployment, Anbieter oder Key, Vergleich mit der Vorperiode, Kosten
  je Anfrage und je 1000 Tokens, Aufschlüsselung nach Eingabe, Cache und Ausgabe, Ersparnis durch
  Caching, Plugin-Kosten, Budget-Prognose bis zum Periodenende und Chargeback-Export als CSV oder
  JSON (mit Kostenstelle) – auch über die Admin-API.
- **Budget je Deployment und Account-Rotation:** Jedes Deployment kann ein eigenes Budget
  tragen (Betrag, Zeitraum oder Gesamtguthaben, Warn- und Umschaltgrenze in Prozent, strikt mit
  Reservierung der geschätzten Kosten oder weich). So lassen sich mehrere Anbieter-Accounts, etwa
  mit Prepaid-Guthaben, hinter einer Modellgruppe bündeln: Ist ein Account erschöpft, überspringt
  das Routing ihn ohne Fehler für den Client – **nacheinander** über Prioritäten oder
  **gleichmäßig verteilt** mit der Strategie `budget-balanced`. Meldet der Anbieter selbst ein
  leeres Guthaben oder ein erreichtes Ausgabenlimit, wechselt SymphonAI ebenfalls sofort zum nächsten
  Account. Erst wenn alle erschöpft sind, antwortet SymphonAI mit `429 deployment_budget_exhausted`.
  Nachladen heißt: Betrag erhöhen, wirksam per Hot Reload. Verbrauch und Prognose stehen in der
  Admin-UI und der Admin-API, dazu Webhook-Ereignisse (`budget.warning`, `budget.exhausted`)
  und Metriken je Deployment.
- **Budgets in der UI:** Budgets von Organisation, Team, Key und Deployment mit allen Feldern
  (Betrag, Zeitraum, Warnschwellen, harte Grenze, strict/soft, Umschaltgrenze) im Formular des
  Objekts bearbeiten; „Limits & Budgets“ zeigt den Verbrauch aller Ebenen mit „Bearbeiten“ je
  Zeile. Gleiche Felder per YAML/GitOps; die Admin-API prüft beide Wege gleich.
- **Team-Grenzen:** Team-Admins verwalten Keys und Budgets im Rahmen ihres Teams.
- **Budgets je Nutzer (seit v0.14.0):** Budget, Limits und Modellfreigabe gelten für alle Keys
  eines Nutzers. Eine abschaltbare LiteLLM-kompatible Admin-API (`/key/*`, `/user/*`, `/team/*`)
  erlaubt Werkzeugen, die bisher LiteLLM verwalten, den Umstieg ohne eigene Anpassung. In der
  Admin-UI pflegt das Nutzerformular Modelle, Teams, Limits und Budget; „Limits & Budgets“ zeigt
  den Verbrauch je Nutzer.
- **Kosten und Nutzung je Nutzer:** Kostenanalyse, Prognose, Chargeback-Export und Log-Explorer
  schlüsseln nach Nutzer auf, jeder Nutzer hat eine eigene Detailseite. Meldet sich eine Anwendung
  mit einem delegierten Token im Namen eines Nutzers an (etwa ein Hub oder Agent mit geteiltem
  Key), zählen Budget, Limits und Kosten für diesen Nutzer.

## Guardrails und Plugins {#guardrails}

Eine **Plugin-Kette** läuft je Anfrage, Antwort und Stream-Chunk und wird auf den Ebenen global,
Organisation, Team, Key und Modellgruppe gebunden – mit Vererbung, Reihenfolge, Sperre gegen
Überschreiben und festgelegtem Verhalten im Fehlerfall. Eingebaut sind unter anderem `pii`,
`prompt-filter`, `prompt-leak`, `content-safety`, `link-guard`, `language`, `schema-guard`
(prüft strukturierte Ausgaben gegen ihr JSON-Schema), `header`, `request-transform`, `webhook`
und `cache`. Eigene Logik lässt sich als signiertes
[WASM-Plugin](doku/wasm-plugins.html) in einer Sandbox ausführen – signiert mit eigenem
Ed25519-Schlüssel oder schlüssellos über **Sigstore** (geprüft offline gegen eine erlaubte
Identität, etwa den Release-Workflow eines Repositorys). Auf Wunsch gilt eine
**Vier-Augen-Freigabe**: Ein hochgeladenes Modul wird erst wirksam, wenn ein zweiter globaler
Admin es freigibt.

Drei **Guardrail-Profile** (Basis, Streng, Offen) dienen als Startpunkt und zeigen vor dem
Anwenden einen Diff. Details: [Guardrails & Sicherheit](sicherheit.html).

## Antwort-Cache {#cache}

- **Exakt:** Schlüssel über Modellgruppe und normalisierte Anfrage, im Speicher (LRU mit
  Größengrenze) oder zusätzlich in Redis; gestreamte Antworten werden als Stream wiedergegeben.
- **Semantisch:** Embedding der letzten Nutzernachricht, System-Prompt als harter Filter; als
  Index ein eigener HNSW-Index im Speicher, pgvector oder Redis Search.
- Immer getrennt je Team (oder enger), nie mandantenübergreifend. Der Header
  `x-aigw-cache` zeigt Treffer oder Fehlschlag.

## MCP-Gateway und Tools {#mcp}

SymphonAI ist MCP-Server für Clients und MCP-Client für angebundene MCP-Server. Clients sehen über
einen Endpunkt alle für ihren Key freigegebenen Tools, Prompts und Ressourcen; Freigaben gelten
**global, je Organisation, Team und Key** bis auf Tool-Ebene. Erteilende Freigaben der Ebenen
werden vereinigt, **Obergrenzen** (`mode: limit`) begrenzen eine Ebene samt allem darunter, und
Ausschlüsse gewinnen immer. „Wirksam für …“ zeigt je Key und Tool, welche Freigabe erteilt,
begrenzt oder ausschließt. Beim Upstream meldet sich SymphonAI mit einer **eigenen Identität**
an – eingehende Tokens reicht es nie durch: **Anmeldeprofile** am MCP-Server (geteiltes Secret,
OAuth 2.0 Client Credentials mit Discovery, Microsoft Entra ID mit Secret, Zertifikat oder
föderierter Managed Identity, Managed bzw. Workload Identity des Gateways) und **Bindungen** je
Organisation, Team oder Key legen fest, welches Profil gilt. Tokens werden je Anfrage gesetzt,
vor Ablauf erneuert und nach einer Ablehnung einmal neu geholt; Tokens der Gateway-Identität
gibt es nur für ausdrücklich freigegebene Ziele. Für Daten **im Namen des Nutzers** (etwa
Microsoft 365) tauscht SymphonAI das Entra-Token des Nutzers per **On-Behalf-Of** gegen ein Token
für den Upstream – mit Verbindungen und Sessions je Nutzer, Weitergabe von Claims-Challenges
(MFA, Conditional Access) an den Client und ohne stillen Rückfall auf eine geteilte Identität. Für
Dienste wie GitHub oder Atlassian **verbindet sich jede Person einmal selbst** (OAuth mit PKCE im
Browser) oder hinterlegt ihr **eigenes Token**: Die Tokens liegen verschlüsselt im Gateway, werden
automatisch erneuert und lassen sich jederzeit trennen; fehlt die Verbindung, erhält der Client
einen Verbinden-Link statt eines stillen Fehlschlags.

**Agenten mit Microsoft Entra Agent ID:** Meldet sich ein Agent mit dem Token seiner
Agent-Identität an, gelten Freigaben und Bindungen auch **je Agent** – eine Agent-Freigabe
schränkt den Key für genau diesen Agenten ein, eine Agent-Bindung wählt sein Anmeldeprofil. Mit
dem Verfahren `entra-agent-id` ist SymphonAI **Agent-Host**: Es hält das Credential des Agent
Identity Blueprints (am besten als Managed Identity) und holt beim Upstream ein Token **als
Agent** – autonom mit den App-Rechten des Agenten oder im Auftrag des Nutzers, für den der Agent
handelt. Das ist nur für Blueprints und Agenten möglich, die der Betreiber in der
Startkonfiguration freigibt; eingehende Tokens werden nie weitergereicht. Request-Log, Traces und
die Zeitleiste eines Laufs zeigen, welcher Agent aufgerufen hat und als wer das Gateway gehandelt
hat. „Wirksam für …“ lässt sich für einen Key und einen Agenten auswerten.

Zusätzlich führt SymphonAI ein **Inventar aller Tools** – der Tools, die
Anwendungen in ihren Anfragen mitschicken, und seit v0.12.0 auch der Tools, die MCP-Server hinter
`/mcp` anbieten. Neue Tools erscheinen live in der Admin-UI und lassen sich mit einem Klick freigeben
oder sperren; gesperrte MCP-Tools fehlen dann in `tools/list`. Das Inventar erkennt Änderungen an Beschreibungen und setzt
**Tool-Richtlinien** durch. Mehr: [MCP-Gateway](doku/mcp-gateway.html),
[Tool-Inventar und Tool-Richtlinien](doku/tool-richtlinien.html).

## Agenten kontrolliert anbinden {#agenten}

Coding- und Recherche-Agenten brauchen mehr als ein Modell: Sie lesen Webseiten, laden Pakete
und rufen Werkzeuge auf. SymphonAI wird dafür zum **einzigen Weg nach außen** – die Sandbox des
Agenten darf per Firewall nur noch LLM-Gateway, Tool-Gateway und Egress-Proxy erreichen. Diese
Bausteine gibt es seit Release v0.2.1:

- **Egress-Proxy** (Abschnitt `egress:`, standardmäßig aus): Forward-Proxy auf eigenem Port
  (Standard `:4003`) für HTTP `CONNECT` – **ohne TLS-Aufbruch**, sichtbar sind nur Ziel, SNI,
  Zeit und Bytemengen – und für einfaches HTTP. Anmeldung über `Proxy-Authorization` mit
  API-Key oder Access-Token (JWT), sonst `407`. Domain-Allow- und Denylist (Glob) global, je
  Team und je Key, Port-Allowlist; **Standard: alles verboten, Ausschluss gewinnt**. Der
  Abgleich der SNI im TLS-ClientHello mit dem `CONNECT`-Ziel verhindert Host-Spoofing, der
  SSRF-Schutz sperrt private, lokale und Metadaten-Adressen. Limits für Tunnel je Key,
  Leerlauf und Höchstdauer, eine Log-Zeile je Verbindung, Metriken `aigw_egress_*` und
  geordnetes Herunterfahren. Claude Code, npm, pip, git, curl und docker nutzen ihn über
  `HTTPS_PROXY`.
- **Eingebauter MCP-Server `aigw` mit `web_fetch`:** Agenten lesen Webseiten nur über das
  Gateway – HTTP(S)-`GET` mit Zeit- und Größenlimit, jede Weiterleitung einzeln SSRF-geprüft,
  Domainlisten, Content-Type-Filter, HTML wird zu lesbarem Text; keine Cookies und keine Header
  des Agenten. Der Server ist eine gewöhnliche MCP-Ressource mit Freigaben, Limits, Log und
  Metriken wie jeder angebundene Server. Das Werkzeug ist standardmäßig aus und wird nur in der
  Startkonfiguration eingeschaltet; seine Ergebnisse gelten als Inhalt aus fremder Quelle.
- **Rollen der Instanz** (`server.roles: [llm, mcp, egress]`, Standard alle): Dasselbe Binary
  läuft als LLM-Gateway, als Tool-Gateway oder als beides. Für Agenten-Umgebungen empfiehlt
  sich das Tool-Gateway als **getrennte Instanz** mit eigener Datenbank, eigenem Master-Key und
  eigenen Keys – ein Bruch in einer Komponente öffnet dann nicht beide Schutzlinien. Die Rolle
  steht in `/readyz` und in der Metrik `aigw_server_role`.

Darauf baut die **Lauf-Kontrolle** auf – ebenfalls seit v0.2.1. Sie
entscheidet über jeden Tool-Aufruf deterministisch nach Metadaten (Werkzeug, Einstufung,
Laufzustand), nie nach Inhalten:

- **Automatische Läufe je Session (seit v0.12.0):** Auch ohne Laufkennung legt das Gateway für
  jede MCP-Session bzw. jedes Gespräch einen beobachteten Lauf an, mit Zeitleiste aus
  Tool-Aufrufen, LLM-Anfragen und Ablehnungen, live in der Admin-UI (`runs.auto`, abschaltbar).
- **Laufkennung je Agentenlauf:** `POST /v1/runs` stellt eine kurzlebige, signierte Kennung aus
  (Agent, Auftraggeber, Auslöser wie Ticket oder Mail, Gültigkeit). Der Agent sendet sie im
  Header `x-aigw-run` an `/mcp` und die LLM-Endpunkte sowie als Passwort an den Egress-Proxy;
  jede Instanz prüft sie ohne Datenbankzugriff. Ein Lauf lässt sich **einzeln sperren**, ein
  **Not-Aus** sperrt alle Läufe eines Keys oder Teams – wirksam auf allen Instanzen binnen ein bis
  zwei Sekunden, danach bekommt der Lauf weder Werkzeuge noch Modelle. Die Lauf-ID steht im
  Request-Log, im Log-Explorer und in OpenTelemetry. `aigw run-token` liefert die Kennung als
  Header-Objekt für den `headersHelper` von Claude Code und hält sie über den Lauf hinweg stabil.
- **Einstufung der Werkzeuge** am `McpServer`, je Tool-Muster: Herkunft der Inhalte
  (`source: untrusted | internal | sensitive`) und Wirkung (`effect: read | write | egress`).
  Ohne Angabe gilt konservativ `untrusted` + `write`. Das Tool-Inventar zeigt die wirksame
  Einstufung.
- **Laufzustand mit nur setzbaren Flags:** Ein Aufruf eines fremden Werkzeugs markiert den Lauf
  als „fremde Inhalte gelesen“ (`tainted`) – schon vor der Ausführung –, ein vertrauliches
  Ergebnis als „vertrauliche Inhalte gelesen“ (`sensitive`), bevor der Agent es sieht. Läufe
  mit nicht vertrauenswürdigem Auslöser starten bereits `tainted`. Zurücksetzen ist nicht
  möglich; kann der Zustand nicht gespeichert werden, wird abgelehnt.
- **Regeln:** Tool-Richtlinien gelten jetzt auch für `/mcp` und kennen Bedingungen (`when`:
  Laufzustand, Einstufung, Pflicht zur Laufkennung) sowie einen Geltungsbereich (`appliesTo`:
  `llm`, `mcp`). Das Profil `runs.profile: strict` schaltet eingebaute Regeln ein: fremde
  Inhalte gelesen + schreibendes Werkzeug ⇒ Freigabe erforderlich; vertrauliche Inhalte gelesen
  + Wirkung nach außen ⇒ gesperrt. Egress-Proxy und `web_fetch` hängen am selben Laufzustand
  und erreichen in vertraulichen Läufen nur noch Ziele aus ihrer Allowlist. Das Standardprofil
  `compat` lässt bestehende Setups unverändert.
- **Ablehnungen als Sicherheitsereignis:** Log-Eintrag, Metrik
  `aigw_run_policy_denials_total` und Webhook `run.policy_denied` – mit Werkzeug, Regel,
  Einstufung und Zustand, nie mit Argumenten. Je Lauf entsteht eine **append-only Folge von
  Ereignissen** (Ausstellung, Zustandswechsel, Tool-Aufrufe, Ablehnungen, Verbindungen über den
  Egress-Proxy, Freigaben) – nur Metadaten, keine Inhalte; ein Datenbank-Trigger verhindert
  nachträgliches Ändern oder Löschen.
- **Freigabe schreibender Aufrufe, gebunden an die Parameter:** Verlangt eine Regel eine
  Freigabe, entscheidet ein Mensch über genau diesen Aufruf mit genau diesen Argumenten; danach
  führt der identische Aufruf **genau einmal** aus. Der Agent kann mit dem Werkzeug
  `aigw__approval_status` bis zu 60 Sekunden auf die Entscheidung warten. Ablauf und Regeln:
  [Freigaben](#freigaben).
- **Traceability je Lauf:** Eine **Zeitleiste** verknüpft über die Lauf-ID alles, was zu einem
  Lauf gehört – Lauf-Ereignisse, LLM-Aufrufe mit Modell, Tokens, Kosten und Guardrail-Treffern,
  Tool-Aufrufe mit Einstufung, Entscheidung und Dauer, Freigaben und Egress-Verbindungen.
  Läufe lassen sich nach Auslöser (etwa allen Läufen zu einem Ticket), Agent, Zeitraum und
  Ablehnungen suchen; die Zeitleiste lässt sich als JSON oder NDJSON für ein SIEM exportieren,
  jeder Export wird auditiert. In OpenTelemetry bildet jeder Lauf **einen Trace** mit
  Trace-ID = Lauf-ID – über alle Instanzen hinweg, ohne Abstimmung.
- **Prüfung von Tool-Argumenten und -Ergebnissen:** Die vorhandenen Guardrails und Plugins –
  auch WASM-Plugins – prüfen per Bindung je Server- und Tool-Muster auch Tool-Aufrufe auf
  `/mcp`: Argumente vor dem Aufruf, Ergebnisse vor der Auslieferung an den Agenten. Eine
  Ablehnung kommt als für das Modell lesbares Tool-Ergebnis zurück. Ergebnisse aus vertraulichen
  Quellen (`source: sensitive`) werden zusätzlich **PII-maskiert** – im Profil `strict`
  standardmäßig. Eine **Erkennung eingeschleuster Anweisungen** wirkt nur als Signal: Sie setzt
  den Lauf auf `tainted` und meldet den Treffer als Lauf-Ereignis, Metrik und Webhook; auf
  Wunsch hält sie das Ergebnis zurück. Lockern kann sie keine Entscheidung.
- **Admin-UI:** Die Seite **„Läufe“** zeigt Läufe mit Suche, Zustand und Flags, mit Sperren je
  Lauf und Not-Aus je Key oder Team; das Lauf-Detail zeigt die Zeitleiste mit Export. Die Seite
  **„Freigaben“** listet offene Anträge mit lesbaren Argumenten, Hash und Ablauf und nimmt
  Freigabe oder Ablehnung mit Kommentar entgegen. Die Einstufung der Werkzeuge lässt sich im
  Formular des MCP-Servers pflegen.

Für **Claude Code** gibt es ein fertiges Rezept mit Beispielkonfiguration und einen
Ende-zu-Ende-Test mit dem echten Binary: [Mit Claude Code nutzen](schnellstart.html#claude-code).

**Grenzen:** Inhaltsprüfungen sind Heuristiken – umformulierte Angriffe entgehen ihnen, die
Schutzwirkung kommt aus den Regeln auf Metadaten. Nicht geprüft werden `resources/read`,
`prompts/get` sowie Bilder und Audio in Tool-Ergebnissen. Die eingebauten Werkzeuge von Claude
Code (Dateien, Shell, Websuche) laufen nicht über MCP; ohne Netzsperre auf LLM-Gateway,
Tool-Gateway und Egress-Proxy erreicht ein Agent per Shell weiter direkt das Internet. Die
Sandbox von Claude Code gilt nur für Bash.

### Freigaben {#freigaben}

Eine Freigabe verlangt die Tool-Richtlinie `require-approval` oder – im Profil `strict` – die
eingebaute Regel „fremde Inhalte gelesen + schreibendes Werkzeug“. Der Ablauf:

1. **Antrag:** Der Agent ruft das Werkzeug auf, SymphonAI hält den Aufruf an und legt einen Antrag
   an – mit Lauf, Agent, Auftraggeber, Auslöser, Werkzeug, Einstufung, Regel und den Argumenten
   in kanonischer Form (JSON Canonicalization Scheme, RFC 8785) samt SHA-256-Hash. Der Agent
   erhält als Tool-Ergebnis „Freigabe ausstehend“ mit der Antragsnummer. Wiederholt er den
   Aufruf unverändert, entsteht kein zweiter Antrag – auch nicht über mehrere Instanzen.
2. **Benachrichtigung ohne Argumente:** Die Webhooks `approval.requested` und
   `approval.decided` – etwa für eine Anbindung an Chat oder Ticketsystem – tragen nur Werkzeug,
   Hash und einen Link in die Admin-UI. Die Argumente sieht nur, wer dort angemeldet ist und
   den Antrag im eigenen Bereich lesen darf.
3. **Entscheidung:** Auf der Seite „Freigaben“ (oder per Admin-API) gibt ein Mensch den Antrag
   mit Kommentar frei oder lehnt ihn ab. Die Entscheidung steht im Audit-Log und als Ereignis
   in der Zeitleiste des Laufs; eine Ablehnung samt Kommentar sieht auch der Agent.
4. **Ausführung genau einmal:** Wiederholt der Agent danach den **identischen** Aufruf, führt
   SymphonAI ihn genau einmal aus – mit genau den Argumenten, die der Mensch gesehen hat. Geänderte
   Argumente ergeben einen anderen Hash und damit einen neuen Antrag; ein weiterer identischer
   Aufruf nach der Ausführung ebenso.

Statt blind zu wiederholen, fragt der Agent mit dem eingebauten Werkzeug
**`aigw__approval_status`** den Stand seines Antrags ab und **wartet auf Wunsch bis zu 60
Sekunden** auf die Entscheidung (Long-Poll, `waitSecs`). Das Werkzeug antwortet sofort, sobald
entschieden ist, und sagt, ob der Aufruf jetzt zu wiederholen ist oder nicht; Argumente und
Personenangaben gibt es nicht heraus. Zwischen mehreren Instanzen weckt Postgres `NOTIFY` die
Wartenden, sonst fragt das Werkzeug im Sekundentakt ab. Es sieht nur Anträge des eigenen Laufs
(ohne Laufkennung: des eigenen Keys), ist selbst nur lesend eingestuft und löst nie eine
Freigabe aus; Wartende sind je Instanz und je Key begrenzt. Eine Sperre oder ein Not-Aus beendet
das Warten sofort.

**Wer entscheiden darf:** wer Keys im Bereich des Antrags verwalten darf (Admin, Org-Admin der
Organisation, Team-Admin des Teams). Nach dem **Vier-Augen-Prinzip** weder der Auftraggeber des
Laufs noch der Inhaber des Keys – verglichen mit Nutzername, Kennung und E-Mail; Admin-API-Keys
zählen als die Person, die sie angelegt hat. Die UI zeigt vorab, ob man entscheiden darf; der
Server prüft trotzdem.

**Verfall und Sperre:** Offene und freigegebene, aber noch nicht ausgeführte Anträge verfallen
nach 24 Stunden (einstellbar von einer Minute bis sieben Tage, nie länger als der Lauf).
Gesperrte oder abgelaufene Läufe führen nie aus.

**Grenzen:** Das Warten auf die Entscheidung ist mit `aigw__approval_status` jetzt eingebaut;
eine Freigabe ist aber einstufig – eine Person entscheidet. Mehrstufige Freigaben (zwei Personen
nacheinander) sind noch nicht umgesetzt. Argumente im Webhook gibt es bewusst nicht.

## Agent- und Workload-Identitäten {#identitaeten}

Neben API-Keys nimmt SymphonAI signierte Access-Tokens (JWT) vertrauenswürdiger Aussteller an –
vor allem aus **Microsoft Entra Agent ID**, aber auch von anderen OAuth-2.0-Ausstellern. Ein
Token wirkt genau wie der Key, dem die Identität zugeordnet ist. Mehr:
[Workload- und Agent-Identitäten](doku/workload-identitaeten.html).

## Beobachtung {#beobachtung}

- **Request-Log** mit Modell, Deployment, Tokens, Kosten, Latenz, Cache-Status und
  Fallback-Versuchen; Inhalte nur, wenn konfiguriert, und dann maskiert. Minuten-Rollups für die
  Dashboards, Aufbewahrungsfristen für Rohdaten.
- **Prometheus** unter `/metrics`, **OpenTelemetry**-Traces, -Metriken und -Logs (OTLP/HTTP) nach
  den GenAI- und MCP-Semantic-Conventions: Modell, Anbieter, Parameter, Token-Verbrauch inklusive
  Cache- und Reasoning-Tokens, Endgründe, Time-to-first-token sowie Server- und Client-Spans für
  jeden MCP-Werkzeugaufruf. Der Trace-Kontext (`traceparent`/`tracestate`) läuft bis zu Anbietern
  und MCP-Servern durch; Export auch als JSON-Lines und Webhook.
- **Inhalte in der Telemetrie nur per Opt-in** (`off`/`masked`/`full`), auf Wunsch PII-maskiert
  und nie über die Payload-Richtlinie der Organisation hinaus.
- **Tags** aus `metadata.tags` landen im Request-Log und lassen sich filtern und nach Kosten auswerten.
- **Audit-Log** jeder Admin-Änderung mit Vorher/Nachher und Hash-Kette, prüfbar per API und UI.

## Administration und GitOps {#administration}

- **Admin-API** mit OpenAPI-Spezifikation, ETag/If-Match, Cursor-Pagination und Fehlern nach
  RFC 9457; die Typen der UI werden daraus erzeugt.
- **Admin-UI** (Svelte 5, eingebettet): Ressourcen-Editoren, Analytics, Log-Explorer, Playground,
  Befehlspalette, YAML-Import/-Export, Einstellungen mit Herkunft je Wert. Ansicht: [Die Oberfläche](oberflaeche.html).
- **Anmeldung** per OIDC (generisch oder Microsoft Entra ID), Rollen `admin`, `org-admin`,
  `team-admin`, `viewer`, `auditor`, `gitops`; Admin-API-Keys für Automatisierung, einmaliges
  Bootstrap-Token für die Erstinstallation.
- **GitOps:** `aigw config export | diff | apply | validate`, Trockenlauf und Prune, Modus „nur
  YAML“. Geheimnisse stehen im YAML nur als Verweis auf Umgebung oder Datei.

### Konfiguration: Oberfläche und Configuration as Code {#konfiguration}

Seit v0.3.0 lässt sich alles Wesentliche in der Admin-UI einstellen – ohne dass Configuration as
Code an Bedeutung verliert. Beide Wege führen zu denselben Ressourcen und derselben Prüfung.

- **Laufzeit-Einstellungen** (Ressource `GatewaySettings`): Profil der Lauf-Kontrolle,
  Gültigkeit von Freigaben, Aufbewahrung, Schutz von `/mcp`, eingebautes `web_fetch`, Traces je
  Lauf. Wirksam ohne Neustart auf allen Instanzen; die UI zeigt je Feld den wirksamen Wert und
  seine Herkunft, ein leeres Feld übernimmt wieder den Startwert.
- **Egress-Regeln** (`EgressPolicy`): zusätzliche Allow-/Denylisten je Ebene (global,
  Organisation, Team, Key), Sperren gewinnen. **Webhooks** (`Webhook`): Ereignisauswahl,
  Signatur-Secret als Verweis, aktiv/inaktiv, Testversand.
- **Tool-Richtlinien** mit Bedingungen (Laufzustand, Laufkennung, Einstufung) und
  Geltungsbereich, Guardrails für Tool-Aufrufe über `/mcp`, `requireRun` an MCP-Freigaben;
  Laufkennungen können Admins direkt ausstellen.
- **Startkonfiguration:** die wirksamen Startwerte mit Herkunft, Geheimnisse redigiert.
  Neustartpflichtige Werte lassen sich als Override für den nächsten Start ändern – mit Diff
  „aktuell ↔ nächster Start“ und Export als YAML-Schnipsel für das Deployment.
- **Vorrang:** Für Startwerte gilt Standard < Override aus der UI < YAML-Datei <
  Umgebungsvariable `AIGW_…`; per Deployment gesetzte Werte sind in der UI als „durch Deployment
  festgelegt“ gesperrt. Laufzeit-Ressourcen überschreiben die Startwerte und werden wie alle
  anderen Ressourcen per GitOps-Manifest verwaltet und auditiert.
- **Nur-YAML-Modus:** `gitops.read_only_admin: true` macht UI und Admin-API lesend,
  `admin.ui_startup_overrides: false` sperrt nur die Overrides der Startwerte.

## Betrieb {#betrieb}

- **Post-Quanten-sicheres TLS:** standardmäßig hybrider Schlüsselaustausch X25519MLKEM768
  (ML-KEM-768 nach FIPS 203 plus X25519, RFC 10024) zu Modellanbietern, MCP-Servern, Webhooks und
  Identitätsanbietern sowie am optionalen TLS-Listener – heute mitgeschnittener Verkehr bleibt auch
  gegen künftige Quantenrechner geschützt. Wählbar per YAML, Umgebung oder Admin-UI: hybrid
  bevorzugt, nur hybrid oder klassisch; Metriken und Admin-UI zeigen den Anteil post-quanten-sicherer
  Verbindungen.
- **Datenhaltung:** SQLite als Standard, Postgres für mehrere Instanzen (Änderungen per
  LISTEN/NOTIFY), verschlüsselter Snapshot-Cache für den Start ohne Datenbank.
- **Container-Image** distroless, ohne Root, mit schreibgeschütztem Dateisystem und Healthcheck,
  für amd64 und arm64; Docker-Compose-Beispiele mit Postgres, Redis und OpenTelemetry-Collector,
  Kubernetes-Grundgerüst, Helm-Chart, Betriebshandbuch und geprüfte Beispielkonfigurationen.
- **Releases** mit Binaries für linux amd64 und arm64, Multi-Arch-Image, `SHA256SUMS`, SBOM
  und über Sigstore signierten Attestierungen (prüfbar mit `gh attestation verify`), siehe
  [Schnellstart](schnellstart.html#release).
- **Tokenizer:** Die tiktoken-Rangtabellen von OpenAI sind nicht eingebettet; `aigw tokenizer
  fetch` lädt sie und prüft ihre SHA-256-Summen (auch als Init-Container im Helm-Chart), ohne
  sie schätzt eine Heuristik.
- **Werkzeuge:** `aigw keygen`, `aigw config check`, `aigw config rekey` (Rotation des
  Master-Keys), `aigw audit verify`, `aigw healthcheck`, `aigw tokenizer fetch|verify`.

Einstieg: [Schnellstart](schnellstart.html) · Hintergründe: [Architektur](architektur.html).
