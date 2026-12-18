title: Die Oberfläche
summary: Aufnahmen der Admin-UI von SymphonAI – Übersicht, Modellgruppen und Routing, Keys, Log-Explorer, Guardrail-Profile, YAML-Import, Audit-Log, Befehlspalette, Agenten-Läufe und Freigaben sowie Konfiguration in der Oberfläche.
wide: ja
---
::: html
<p class="shot-intro">Die Admin-UI ist eine Svelte-5-Anwendung, die fest in das Binary eingebettet ist und von der Steuerebene (Standard-Port 4001, Pfad <code>/admin/</code>) ausgeliefert wird. Sie nutzt ausschließlich die öffentliche Admin-API – alles, was hier zu sehen ist, geht auch per API oder als YAML. Die Aufnahmen stammen aus der echten Oberfläche; Organisationen, Teams, Keys und Zahlen sind fiktive Beispiel- oder Testdaten.</p>
:::

> **Vorabversion – die Oberfläche kann sich ändern.** Die Aufnahmen zeigen den Entwicklungsstand vom November 2026, Agenten-Läufe und Freigaben den vom Dezember 2026 (Release v0.2.1), die Konfiguration in der Oberfläche den von Release v0.3.0. Die Oberfläche ist derzeit deutschsprachig.

## Übersicht {#uebersicht}

Requests, Tokens, Kosten, p95-Latenz, Fehlerquote und Cache-Treffer im gewählten Zeitraum, darunter Verlauf, Top-Modellgruppen, Verkehrsanteil und Zustand der Anbieter sowie die letzten Fehler.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/uebersicht-dunkel.webp" width="1200" height="1307">
    <img src="assets/img/ui/uebersicht-hell.webp" width="1200" height="1307" loading="lazy" decoding="async" alt="Übersicht der fiktiven Organisation Acme GmbH mit Kennzahlen für 24 Stunden, Verlaufsdiagramm der Requests, Tabelle der Top-Modellgruppen mit Requests, Tokens, Kosten und p95-Latenz, Verkehrsanteilen von Azure OpenAI, OpenAI, Anthropic, vLLM, AWS Bedrock, Mistral und Vertex AI sowie einer Liste der letzten Fehler.">
  </picture>
  <figcaption>Übersicht – folgt hell/dunkel der Systemeinstellung, genau wie diese Seite.</figcaption>
</figure>
:::

## Modellgruppen und Routing {#routing}

Eine Modellgruppe ist der öffentliche Modellname für die Clients. Dahinter stehen Deployments mit Priorität, Gewicht und Kapazität; Fallback-Kette, Wiederholungen und Circuit Breaker sind je Gruppe einstellbar.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/modellgruppe-dunkel.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Detailseite der Modellgruppe gpt-4o im dunklen Modus: Strategie gewichtet, Fallback-Kette zu claude-sonnet bei Ratenlimit oder Nichtverfügbarkeit, Einstellungen für Wiederholungen und Circuit Breaker, zwei Deployments – Azure OpenAI mit Priorität 0 und OpenAI mit Priorität 1.">
  <figcaption>Modellgruppe mit zwei Deployments: reservierte Kapazität zuerst, Fallback auf ein anderes Modell.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/routing-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog „Modellgruppe bearbeiten“ mit Routing-Strategie, Aliassen, Fähigkeiten Chat, Embeddings, Bilder, Transkription und Sprachausgabe, Fallback-Kette sowie Formular für Wiederholungen mit Versuchen, Backoff und Zeitbudget.">
  <figcaption>Routing-Einstellungen als Formular oder JSON – geprüft vom selben Parser wie die Datenebene.</figcaption>
</figure>
</div>
:::

## Keys {#keys}

Virtuelle API-Keys für Anwendungen, mit Team, freigegebenen Modellen, Budget, Ratenlimits, Ablauf und Status. Der Klartext wird nur beim Anlegen einmal angezeigt.

::: html
<figure class="shot">
  <img src="assets/img/ui/keys-hell.webp" width="1200" height="1268" loading="lazy" decoding="async" alt="Liste von 14 virtuellen Keys der fiktiven Acme GmbH, etwa ci-evals, contract-review und support-bot-prod, jeweils mit Team, freigegebenen Modellen, Monatsbudget, RPM- und TPM-Limits, Ablaufdatum, letzter Nutzung und Status aktiv, abgelaufen oder widerrufen.">
  <figcaption>Keys mit Budgets und Limits je Anwendung.</figcaption>
</figure>
:::

## Budgets in der UI {#budgets}

Budgets für Organisationen, Teams, Nutzer, Keys und Deployments lassen sich vollständig in der Oberfläche pflegen: Betrag, Zeitraum (Tag, Woche, Monat oder gesamt), beliebige Warnschwellen in Prozent, harte Grenze oder nur Warnung und die Durchsetzung – **strict** reserviert die geschätzten Kosten vor jedem Aufruf, **soft** prüft nur den bisherigen Verbrauch. Beim Speichern bleiben alle übrigen Felder erhalten. Die Seite „Limits & Budgets“ zeigt den Verbrauch aller Ebenen im laufenden Zeitraum; „Bearbeiten“ führt direkt zum Formular des Objekts. Ein Nutzerbudget gilt über alle Keys des Nutzers; das Nutzerformular pflegt dazu Modellfreigabe, Teams und Limits, das Nutzerpanel zeigt den laufenden Verbrauch. Wer Budgets lieber als YAML oder per GitOps pflegt, schreibt dieselben Felder in `spec.budget`.

::: html
<figure class="shot">
  <img src="assets/img/ui/budget-formular-hell.webp" width="1200" height="833" loading="lazy" decoding="async" alt="Dialog „Organisation acme bearbeiten“ der fiktiven Acme GmbH mit dem Abschnitt Budget: Budget festgelegt, Betrag 5000 je Kalendermonat, Warnschwellen 50, 80 und 95 Prozent, harte Grenze eingeschaltet und Durchsetzung strict (empfohlen) statt soft, jeweils mit kurzer Erklärung.">
  <figcaption>Budget-Formular: Betrag, Zeitraum, Warnschwellen, harte Grenze und Durchsetzung.</figcaption>
</figure>
:::

::: html
<figure class="shot">
  <img src="assets/img/ui/budgets-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „Limits & Budgets“ mit der Budgetliste: Organisation acme, Teams platform und support sowie mehrere Keys, je Zeile Zeitraum, Verbrauch, Betrag und Prozent mit farbigem Balken und der Schaltfläche „Bearbeiten“; oben die Filter Alle, Organisationen, Teams, Keys und Deployments.">
  <figcaption>Limits &amp; Budgets: Verbrauch aller Ebenen, „Bearbeiten“ je Zeile.</figcaption>
</figure>
:::

## Log-Explorer {#logs}

Alle Requests über das Gateway – mit Modell, Anbieter, Key, Tokens, Kosten, Latenz, Cache-Treffern und Fallback-Versuchen. Inhalte werden nur gespeichert, wenn es konfiguriert ist, und dann maskiert.

::: html
<figure class="shot">
  <img src="assets/img/ui/logs-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Log-Explorer mit Live-Ansicht: Kennzahlen zu Requests, Fehlerquote, p95-Latenz und Kosten, darunter eine Tabelle mit Zeit, Status, Modell und Anbieter, Key, Tokens, Kosten, Latenz und Cache-Status je Anfrage.">
  <figcaption>Log-Explorer mit Filtern nach Status, Modell und Cache.</figcaption>
</figure>
:::

## Guardrail-Profile {#guardrails}

Profile bündeln empfohlene Guardrail-Einstellungen. Vor dem Anwenden auf eine Organisation, ein Team, einen Key oder eine Modellgruppe zeigt die UI, welche Plugin-Bindungen entstehen oder sich ändern.

::: html
<figure class="shot">
  <img src="assets/img/ui/guardrail-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog „Profil Basis anwenden“ auf Ebene Team: der Diff zeigt zwei neue Plugin-Bindungen, prompt-filter und pii, im Hintergrund die Beschreibungen der Profile Basis, Streng und Offen.">
  <figcaption>Profil „Basis“ auf ein Team anwenden – erst Diff, dann Anwenden.</figcaption>
</figure>
:::

## YAML-Import und Audit {#gitops}

Konfiguration lässt sich als YAML-Manifeste exportieren und wieder anwenden – erst als Trockenlauf mit Diff, dann in einer Transaktion. Jede Änderung landet im Audit-Log, dessen Hash-Kette sich in der UI prüfen lässt.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/gitops-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="YAML-Import mit Manifesten für eine Modellgruppe gpt-4o und ein Team legal; der Trockenlauf meldet eine Neuanlage und eine Änderung und zeigt den Diff der Aliasse und der Routing-Strategie.">
  <figcaption>Trockenlauf mit Diff vor dem Anwenden.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/audit-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Audit-Log mit der Meldung „Audit-Kette unversehrt – 50 Einträge geprüft“, Filtern nach Objektart, Aktion, Akteur und Zeitraum sowie Einträgen zum Anlegen, Sperren, Entsperren und Widerrufen von API-Keys.">
  <figcaption>Audit-Log mit geprüfter Hash-Kette (Testdaten).</figcaption>
</figure>
</div>
:::

## Konfiguration in der Oberfläche {#konfiguration}

Seit v0.3.0 lässt sich alles Wesentliche in der Admin-UI einstellen. Unter **Einstellungen → „Lauf-Kontrolle & Werkzeuge“** stehen die Laufzeit-Einstellungen (Ressource `GatewaySettings`): je Feld der wirksame Wert und seine Herkunft – Standard, YAML, Umgebung oder UI. Änderungen wirken ohne Neustart auf allen Instanzen, „Zurücksetzen“ übernimmt wieder den Startwert.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/einstellungen-dunkel.webp" width="1200" height="917">
    <img src="assets/img/ui/einstellungen-hell.webp" width="1200" height="917" loading="lazy" decoding="async" alt="Karte „Lauf-Kontrolle & Werkzeuge“ der fiktiven Acme GmbH: Profil strict mit Herkunft UI statt YAML-Wert compat, darunter Gültigkeit von Freigabeanträgen, Aufbewahrung, Prüfung auf /mcp und Einstellungen des Werkzeugs web_fetch, jeweils mit Wert, Herkunft und Schaltfläche Ändern">
  </picture>
  <figcaption>Laufzeit-Einstellungen mit wirksamem Wert und Herkunft je Feld (Beispieldaten).</figcaption>
</figure>
:::

Die Karte **„Startkonfiguration“** zeigt die wirksamen Startwerte mit Herkunft; Geheimnisse und Zugangsdaten in URLs sind redigiert. Neustartpflichtige Werte lassen sich als Override für den nächsten Start ändern – mit Hinweis „Neustart nötig“, Diff „aktuell → nächster Start“ und YAML-Schnipsel für das Deployment. Per YAML-Datei oder Umgebungsvariable gesetzte Werte haben Vorrang und sind als „durch Deployment festgelegt“ gesperrt.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/startkonfiguration-dunkel.webp" width="1200" height="1083">
    <img src="assets/img/ui/startkonfiguration-hell.webp" width="1200" height="1083" loading="lazy" decoding="async" alt="Karte „Startkonfiguration“: Hinweis „Neustart nötig“ für egress.ports von 443 auf 443 und 8443, Gruppen Lauf-Kontrolle, Werkzeug approval_status, Egress-Proxy, Ereignis-Webhooks und OpenTelemetry; runs.max_ttl_secs und runs.sync_interval_ms sind durch Deployment festgelegt (YAML bzw. Umgebungsvariable)">
  </picture>
  <figcaption>Startkonfiguration: Override für den nächsten Start, Vorrang für YAML und Umgebung.</figcaption>
</figure>
:::

Die Seiten **„Egress“** und **„Webhooks“** verwalten die neuen Ressourcen `EgressPolicy` – zusätzliche Allow-/Denylisten des Egress-Proxys je Ebene, Sperren gewinnen – und `Webhook` mit Ereignisauswahl, Signatur-Secret als Verweis und Testversand. Webhooks aus der Startkonfiguration erscheinen daneben nur lesbar.

::: html
<div class="shot-grid">
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/egress-dunkel.webp" width="1200" height="750">
    <img src="assets/img/ui/egress-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „Egress“ mit zwei Regeln: global-registries erlaubt pypi.org, files.pythonhosted.org und registry.npmjs.org für alle Keys, platform-github erlaubt github.com und *.github.com für das Team platform und sperrt gist.github.com">
  </picture>
  <figcaption>Egress-Regeln je Ebene – wirken ohne Neustart zusätzlich zur Startkonfiguration.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/webhook-formular-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog „Webhook ops-approvals“ mit URL, ausgewählten Ereignissen approval.requested und approval.decided, Auswahl des Signatur-Secrets, Status aktiv, Zeitlimit und Versuchen">
  <figcaption>Webhook mit Ereignisauswahl und Signatur-Secret.</figcaption>
</figure>
</div>
:::

**Tool-Richtlinien** haben ein Formular für ihre Bedingungen: Laufzustand (tainted, sensitive), Laufkennung, Wirkung und Quelle der Einstufung sowie, ob die Regel auf Tools in LLM-Anfragen oder auf Tool-Aufrufe über `/mcp` wirkt. Beim Bearbeiten bleiben alle Felder der Richtlinie erhalten.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/tool-richtlinie-dunkel.webp" width="1200" height="833">
    <img src="assets/img/ui/tool-richtlinie-hell.webp" width="1200" height="833" loading="lazy" decoding="async" alt="Dialog „Richtlinie tainted-write-github bearbeiten“: Herkunft github, Bedingungen Lauf tainted ja, Wirkung schreiben und nach außen senden, wirkt auf Tool-Aufrufe über /mcp">
  </picture>
  <figcaption>Tool-Richtlinie: schreibende GitHub-Tools in tainted Läufen nur nach Freigabe.</figcaption>
</figure>
:::

## Befehlspalette {#befehlspalette}

Mit Strg+K springt man zu Seiten, Aktionen, Modellen oder Keys – ohne die Hand von der Tastatur zu nehmen.

::: html
<figure class="shot">
  <img src="assets/img/ui/befehlspalette-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Geöffnete Befehlspalette über der Übersicht mit Suchfeld „Seite, Aktion, Modell oder Key suchen“ und einer Liste der Seiten von Übersicht bis Logs.">
  <figcaption>Befehlspalette (Strg+K).</figcaption>
</figure>
:::

## Agenten-Läufe und Freigaben {#laeufe}

Jeder Agentenlauf mit Laufkennung erscheint auf der Seite **„Läufe“** – mit Zustand, Flags („fremde Inhalte gelesen“, „vertrauliche Inhalte gelesen“, Ablehnungen), Agent, Auftraggeber, Auslöser und Key. Gesucht wird nach Auslöser (etwa allen Läufen zu einem Ticket), Agent oder Zeitraum; ein Lauf lässt sich einzeln sperren, der Not-Aus sperrt alle Läufe eines Keys oder Teams. Seit Release v0.2.1.

::: html
<figure class="shot">
  <img src="assets/img/ui/laeufe-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „Läufe“ der fiktiven Acme GmbH mit sechs Agentenläufen: zwei aktive Läufe von claude-code zu den Tickets OPS-1241 und OPS-1234, markiert als tainted mit je einer Ablehnung; ein aktiver Lauf invoice-checker per Webhook, markiert als sensitive; ein gesperrter Lauf support-assistent aus einer Mail, tainted und sensitive mit zwei Ablehnungen; zwei abgelaufene Läufe. Je Lauf Auslöser, Key, Team, Zahl der LLM- und Tool-Aufrufe und die Aktion „Sperren“, oben der Knopf „Not-Aus“.">
  <figcaption>Läufe mit Zustand und Flags, Sperren je Lauf und Not-Aus (Beispieldaten).</figcaption>
</figure>
:::

Das Lauf-Detail zeigt die **Zeitleiste**: Ausstellung der Laufkennung, Zustandswechsel, LLM-Aufrufe mit Modell, Tokens, Kosten und Guardrail-Treffern, Tool-Aufrufe mit Einstufung und Dauer, Verbindungen über den Egress-Proxy, Ablehnungen und den ganzen Weg einer Freigabe – beantragt, entschieden, genau einmal ausgeführt. Jeder Eintrag führt zum Log-Detail bzw. zum Antrag; die Zeitleiste lässt sich als JSON oder NDJSON exportieren.

::: html
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/lauf-detail-dunkel.webp" width="1200" height="973">
    <img src="assets/img/ui/lauf-detail-hell.webp" width="1200" height="973" loading="lazy" decoding="async" alt="Lauf-Detail des Agenten claude-code zum Ticket OPS-1234, Zustand aktiv und tainted, mit 13 Ereignissen: Laufkennung ausgestellt, Zustand tainted durch den Auslöser, LLM-Aufrufe an claude-sonnet mit Tokens, Kosten und einem PII-Treffer, Tool-Aufrufe jira get_issue und github get_file_contents mit Einstufung, eine erlaubte Egress-Verbindung zu pypi.org und eine abgelehnte zu paste.example.net, die Ablehnung von github create_pull_request mit Regel builtin:tainted-write, danach Freigabe beantragt, freigegeben von einer Administratorin mit Kommentar und ausgeführt, zum Schluss ein weiterer LLM-Aufruf. Oben Export als NDJSON oder JSON und der Knopf „Sperren“.">
  </picture>
  <figcaption>Zeitleiste eines Laufs: vom Ticket über Tool-Aufrufe und Egress bis zur ausgeführten Freigabe.</figcaption>
</figure>
:::

Die Seite **„Freigaben“** zeigt offene Anträge mit Lauf, Agent, Auftraggeber, Auslöser, Regel, Einstufung, den Argumenten in kanonischer Form und ihrem SHA-256-Hash. Freigeben oder Ablehnen geht mit Kommentar; die Freigabe gilt genau einmal für genau diese Argumente. Wer Auftraggeber des Laufs oder Inhaber des Keys ist, kann nicht entscheiden (Vier-Augen-Prinzip). Der Agent kann mit `aigw__approval_status` auf die Entscheidung warten. Mehr unter [Freigaben](funktionen.html#freigaben).

::: html
<div class="shot-grid">
<figure class="shot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/img/ui/freigaben-dunkel.webp" width="1200" height="750">
    <img src="assets/img/ui/freigaben-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „Freigaben“, Reiter „Offen“ mit einem Antrag für github__create_pull_request, wartet auf Freigabe, noch 24 Stunden: Lauf, Agent claude-code im Auftrag eines Entwicklers, Auslöser OPS-1241, Key ci-agent im Team platform, Regel builtin:tainted-write, Einstufung internal und write, SHA-256-Hash; rechts die Argumente als JSON mit Repository acme/billing-service, Branch, Titel und Draft-Status; unten die Knöpfe „Ablehnen“ und „Freigeben“.">
  </picture>
  <figcaption>Offener Antrag mit lesbaren Argumenten und Hash.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/freigabe-dialog-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog „Tool-Aufruf freigeben“ für github__create_pull_request mit dem Hinweis, dass die Freigabe genau einmal und nur für diese Argumente gilt, den Argumenten samt SHA-256 und einem Kommentarfeld mit „Diff geprüft, nur Draft-PR – ok.“; Kommentar geht in Audit-Log und Webhook approval.decided.">
  <figcaption>Entscheidung mit Kommentar – sie landet im Audit-Log und in der Zeitleiste.</figcaption>
</figure>
</div>
:::

Wie vertrauenswürdig die Inhalte eines Werkzeugs sind und was es bewirkt, steht im Formular des **MCP-Servers**: ein Standard für den Server und Regeln je Tool-Muster. Die Liste zeigt die Einstufung je Server.

::: html
<figure class="shot">
  <img src="assets/img/ui/mcp-einstufung-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Dialog „MCP-Server jira bearbeiten“ mit Anmeldung über ein Secret und dem Abschnitt „Einstufung der Tools (Lauf-Kontrolle)“: Standardquelle untrusted, Standardwirkung write, eine Regel für die Muster get_* und search_* mit Wirkung read. Im Hintergrund die Serverliste mit github, jira, erp, crm und dem eingebauten Server aigw samt Einstufung.">
  <figcaption>Einstufung der Werkzeuge je MCP-Server: Quelle und Wirkung, Regeln je Tool-Muster.</figcaption>
</figure>
:::

**MCP-Freigaben** gibt es global, je Organisation, Team und Key. Jede Freigabe erteilt oder setzt eine **Obergrenze**; die Tabelle zeigt Ebene, Ziel und Modus und filtert danach. Der Reiter **Wirksam für …** erklärt für einen Key und beliebige Tools, welche Freigabe erteilt, begrenzt oder ausschließt.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/mcp-freigaben-ebenen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „MCP-Server“, Reiter „Freigaben“: Tabelle mit einer Team-Freigabe (erteilt), einer globalen Freigabe für search_* mit Ausschluss !search_secret* und Laufkennungspflicht sowie einer Obergrenze der Organisation für get_* und search_*; darüber Filter nach Ebene und Modus.">
  <figcaption>Freigaben mit Herkunft: Ebene, Ziel, erteilt oder Obergrenze.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-wirksam-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Wirksam für …“ für einen API-Key: anwendbare Freigaben mit Herkunft und Rolle (erteilt, Obergrenze) und je geprüftem Tool die Entscheidung, etwa create_issue nicht erlaubt, weil es außerhalb der Obergrenze der Organisation liegt.">
  <figcaption>Wirksam für …: Erklärkette je Tool.</figcaption>
</figure>
</div>
:::

**Anmeldung beim Upstream:** Im Formular des MCP-Servers legt der globale Admin **Anmeldeprofile** an – ein Standardprofil und weitere benannte Profile mit Verfahren (geteiltes Secret, OAuth/Entra Client Credentials, Managed Identity), Secret-Auswahl statt Werten und „Zuordenbar an“ für delegierte Bindungen. Der Reiter **Bindungen** ordnet Organisationen, Teams oder Keys ein Profil zu; **Wirksam für …** zeigt, welche Bindung und welches Profil für einen Key gelten.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/mcp-anmeldeprofile-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Formular „MCP-Server registrieren“: Anmeldung per Anmeldeprofil, Standardprofil static mit Secret-Auswahl, darunter weitere Profile – ci (static, zuordenbar an ein Team) und mi (Managed Identity mit Scope und Hinweis auf die Startkonfiguration).">
  <figcaption>Anmeldeprofile am Server: Verfahren, Secret-Verweise, Zuordnung.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-bindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Bindungen“: Tabelle mit einer Bindung, die einem Team das Profil ci des Servers zuordnet.">
  <figcaption>Bindungen: Organisation, Team oder Key → Profil.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-wirksam-anmeldung-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Wirksam für …“ für einen API-Key: Anmeldung über die Team-Bindung mit Profil ci (static), die Bindung ist als gewählt markiert.">
  <figcaption>Wirksam für …: Bindung → Profil → Verfahren.</figcaption>
</figure>
</div>
:::

**Anmeldung je Nutzer (Entra On-Behalf-Of):** Für Microsoft-365-nahe MCP-Server gibt es das Verfahren `entra-obo`. Im Profilformular stehen Aussteller, App-Registrierung des Gateways und delegierte Scopes; das Entra-Token des Nutzers wird getauscht, nie weitergereicht. **Wirksam für …** lässt sich zusätzlich für einen Nutzer auswerten und zeigt die Upstream-Identität je Nutzer.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/mcp-obo-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Formular „MCP-Server registrieren“ mit dem Verfahren entra-obo: Hinweis „je Nutzer, nie weitergereicht“, Aussteller, Anmeldung der Gateway-App bei Entra mit Tenant-ID, Client-ID und Secret, darunter die delegierten Scopes.">
  <figcaption>Profil <code>entra-obo</code>: Gateway-App, Aussteller und delegierte Scopes.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-wirksam-obo-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Wirksam für …“ mit API-Key und Nutzer: Anmeldung über das Standardprofil entra-obo, Kennzeichen „je Nutzer“ und die Upstream-Identität des Nutzers.">
  <figcaption>Wirksam für … mit Nutzer: Upstream-Identität je Nutzer.</figcaption>
</figure>
</div>
:::

**Meine Verbindungen (OAuth bzw. eigenes Token je Nutzer):** Für Dienste mit Daten je Person verbindet sich jede Person selbst – auf der Seite **Meine Verbindungen** per OAuth im Browser oder mit einem eigenen Token. Admins sehen im Reiter **Verbindungen** nur den Zustand und können widerrufen; Tokens sind nie lesbar.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/meine-verbindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Seite „Meine Verbindungen“: Karten je MCP-Server mit Zustand „verbunden“, Anbieter, Berechtigungen und Zeitpunkten sowie den Aktionen „Neu verbinden“, „Token ersetzen“ und „Trennen“.">
  <figcaption>Meine Verbindungen: OAuth im Browser oder eigenes Token.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-verbindungen-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Verbindungen“ der MCP-Server-Seite: Tabelle mit Nutzer, Server und Profil, Verfahren, Zustand, letzter Nutzung und der Aktion „Widerrufen“.">
  <figcaption>Admin-Sicht: Zustand je Nutzer, Widerruf – ohne Tokens.</figcaption>
</figure>
</div>
:::

**Agenten (Microsoft Entra Agent ID):** Im Profilformular des Verfahrens `entra-agent-id` stehen Modus (autonom oder im Auftrag des Nutzers), Aussteller, die erlaubten Agent-Identitäten, der Blueprint mit seiner Anmeldung bei Entra und der Scope; ein Hinweis nennt die Freigabe in der Startkonfiguration. Freigaben und Bindungen gibt es zusätzlich für die Ebene **Agent**, die Agent-Identitäten der Keys stehen zur Auswahl. **Wirksam für …** lässt sich für einen Key und einen Agenten auswerten und zeigt Bindung, Profil, „als Agent …“ und was die Agent-Freigabe einschränkt.

::: html
<div class="shot-grid">
<figure class="shot">
  <img src="assets/img/ui/mcp-agent-profil-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Formular „MCP-Server registrieren“ mit dem Verfahren entra-agent-id: Hinweis zum Agent-Host und zur Freigabe in der Startkonfiguration, Modus, Aussteller, Agent-Identitäten, Anmeldung des Blueprints bei Entra und Scope.">
  <figcaption>Profil <code>entra-agent-id</code>: Modus, Agenten, Blueprint und Scope.</figcaption>
</figure>
<figure class="shot">
  <img src="assets/img/ui/mcp-wirksam-agent-hell.webp" width="1200" height="750" loading="lazy" decoding="async" alt="Reiter „Wirksam für …“ mit API-Key und Agent: Anmeldung über die Bindung der Ebene Agent, Verfahren entra-agent-id, Kennzeichen „als Agent“, Upstream-Identität je Agent und ein Tool, das die Agent-Freigabe einschränkt.">
  <figcaption>Wirksam für … mit Agent: Bindung, „als Agent“ und Einschränkung.</figcaption>
</figure>
</div>
:::
