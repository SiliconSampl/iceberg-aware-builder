# Incident Stories — Echte Solo-Builder-Katastrophen

> **Wann diese Datei laden:** Bei jedem Tier-2- und Tier-3-Build die **2–3 passenden Geschichten** zeigen, abhängig vom verwendeten Stack und Daten-Typ. Bei Tier 1 optional.

## Zweck

Geschichten haften besser als Regeln. Der Skill zeigt — kontextspezifisch — was anderen Solo-Buildern und Indie-Hackern bereits passiert ist, und übersetzt jede Story in einen konkreten Schutz-Schritt.

**Geschätzter Awareness-Gewinn: 4–6%.** Solide, weil emotional verankertes Lernen länger trägt als jede Checkliste.

## Format jeder Story

Jede Story folgt diesem Schema, damit der Skill sie reproduzierbar in den Build-Kontext einbinden kann:

```
### [Kurztitel]

**Was passiert ist:** [2–4 Sätze]
**Wie es passiert ist:** [technischer Ursprung]
**Schaden:** [konkret in € / Zeit / Reputation]
**Was dich schützt:** [2–4 konkrete Maßnahmen]
**Relevant für:** [Stack / Branche / Tier]
```

**Disclaimer:** Stories sind teils anonymisiert, teils öffentlich dokumentiert, teils kompositär aus mehreren ähnlichen Vorfällen zusammengesetzt. Sie sind nicht als Anschuldigung einzelner Personen zu lesen, sondern als Lernhilfe.

---

## Geschichten nach Kategorie

### Zahlungen & Webhooks

#### Der nicht-idempotente Stripe-Webhook

**Was passiert ist:** Ein Solo-Builder, der eine kleine SaaS verkauft hat, verlor in zwei Tagen 12.000 €, weil sein Stripe-Webhook bei jedem Retry den Kauf erneut abgeschlossen hat — Subscriptions wurden dupliziert, Lager wurde mehrfach reserviert, Mailversand lief mehrfach.

**Wie es passiert ist:** Stripe sendet Webhooks bei Netzwerkproblemen mehrfach (genau das ist Sinn der Sache). Der Code hatte aber keine Idempotenz-Prüfung — jeder eingehende `checkout.session.completed`-Event wurde 1:1 verarbeitet.

**Schaden:** 12.000 € Rückerstattungen, 4 Tage Recovery-Arbeit, dauerhaft schlechte Stripe-Risk-Bewertung.

**Was dich schützt:**
- **Idempotency-Key in der Datenbank** pflegen: jeder Stripe-Event-ID wird genau einmal verarbeitet.
- **Webhook-Signatur** verifizieren (sonst kann jeder den Endpoint missbrauchen).
- **Antwort 200** auch zurückgeben, wenn Event schon verarbeitet wurde — sonst retryt Stripe ewig.
- **Background-Job** für die eigentliche Verarbeitung, Webhook nur als Trigger.

**Relevant für:** Tier 3, alle Stripe/Mollie/Paddle-Integrationen.

---

#### Negative Mengen im Bestellprozess

**Was passiert ist:** Ein Indie-Shop wurde leergeräumt: Angreifer fanden heraus, dass die Mengenfelder im Checkout negative Werte akzeptierten. Die DB-Summen-Logik erlaubte daraufhin "Gutschrift" auf den eigenen Account.

**Wie es passiert ist:** Client-seitige Validierung (min="1" im Input) wurde übergangen — serverseitig wurde nur `parseInt()` aufgerufen, ohne Bereichscheck.

**Schaden:** 8.000 € echte Warenwertverluste, weil Versand-Robot blind die Bestellungen verarbeitet hat.

**Was dich schützt:**
- **Serverseitige Validierung** für jeden numerischen Wert (Zod, joi, valibot, etc.).
- **Geschäftslogik-Tests** für Edge-Cases: 0, negative Zahlen, sehr große Zahlen, Floats.
- **DB-Constraints**: `CHECK quantity > 0` direkt in der Schema-Definition.

**Relevant für:** Tier 2/3, alle E-Commerce, alle Tools mit User-eingegebenen Zahlen.

---

### Authentifizierung & Sessions

#### Der ratbare Session-Token

**Was passiert ist:** Ein Tool generierte Session-IDs als `MD5(timestamp + email)`. Ein Angreifer mit Zugriff auf eine valide E-Mail-Adresse hat genug Tokens erraten, um Admin-Account-Übernahme zu erreichen.

**Wie es passiert ist:** Hash-basierte Token-Generierung ohne echten Zufall. Der Builder hatte das in einer "schnellen MVP-Phase" eingebaut und nie ersetzt.

**Schaden:** Vollständige User-DB exfiltriert, DSGVO-Meldung an Aufsichtsbehörde, 4 Wochen Recovery, dauerhafter Reputationsverlust.

**Was dich schützt:**
- **NIEMALS Sessions selbst bauen.** Auth-Provider nutzen (Clerk, Auth0, Supabase Auth, Firebase Auth).
- Wenn doch selbst: kryptographischer Zufall via `crypto.randomBytes(32)`, mindestens 128 Bit Entropie.
- HttpOnly + Secure + SameSite=Lax Cookies als absolutes Minimum.

**Relevant für:** Tier 2/3, alle Tools mit Login.

---

#### Magic-Link-Replay

**Was passiert ist:** Ein Builder hat Magic-Links selbst gebaut. Tokens waren in URL und blieben 30 Tage gültig. Ein Nutzer hat den Link in einem öffentlichen WLAN aufgerufen — der Token wurde von einem MitM mitgeschnitten und Wochen später für Account-Übernahme genutzt.

**Wie es passiert ist:** Lange Gültigkeit + kein Single-Use-Marker + URL-basierte Übertragung.

**Schaden:** Account-Kompromittierung, Zugriff auf Kundendaten, juristisches Nachspiel.

**Was dich schützt:**
- Token mit max. 15 Minuten Gültigkeit.
- Single-Use-Flag: nach erstem Aufruf invalidieren.
- Auth-Provider nutzen, der das schon richtig macht.

**Relevant für:** Tier 2/3, alle Magic-Link- / OTP-Implementierungen.

---

### Datenbank & Datenfluss

#### Das fehlende WHERE im UPDATE

**Was passiert ist:** Ein Admin-Tool sollte einen einzelnen Nutzer auf "premium" setzen. Ein Bug im SQL-Builder erzeugte aber `UPDATE users SET tier = 'premium'` ohne `WHERE id = ...`. Folge: 14.000 Nutzer waren plötzlich Premium.

**Wie es passiert ist:** Conditional Building von SQL-Strings ohne ORM. Wenn der `id`-Parameter `null` war, fiel die WHERE-Bedingung weg statt einen Fehler zu werfen.

**Schaden:** 14.000 falsch aktivierte Subscriptions, Stripe-Reconciliation-Albtraum, Vertrauensverlust bei zahlenden Kunden.

**Was dich schützt:**
- **Niemals SQL-Strings selbst zusammenbauen.** Parameterisierte Queries oder ORM.
- **Defensive Defaults**: nie `WHERE` weglassen, wenn Parameter fehlen — stattdessen Error werfen.
- **Audit-Trigger** auf kritische Tabellen: jedes UPDATE wird mitgeloggt.
- **Staging-Umgebung** mit echten (anonymisierten) Daten zum Vorab-Test.

**Relevant für:** Tier 2/3, alle Backends mit eigenem DB-Zugriff.

---

#### Backup ohne Restore-Test

**Was passiert ist:** Ein Solo-SaaS-Builder hatte täglich Backups, alle "erfolgreich". Bei einem ungewollten `DROP TABLE` stellte sich heraus: das Backup-Format war seit 6 Monaten kaputt, kein Backup war restorbar. Datenverlust definitiv.

**Wie es passiert ist:** Custom-Backup-Skript wurde irgendwann gebrochen, der Erfolgs-Status meldete trotzdem 0-Exit-Code. Niemand testete Restore.

**Schaden:** 8 Monate Daten weg, 60% der Nutzer haben gekündigt, Recovery aus Drittquellen ein halbes Jahr.

**Was dich schützt:**
- **Backup-Restore mindestens einmal** ernsthaft durchspielen, dokumentiert.
- **Managed Backup** des DB-Providers nutzen (Supabase, Neon, etc.), nicht selbst basteln.
- **Monatlicher Restore-Test** in der Cool-Down-Phase / Selbst-Check.

**Relevant für:** Tier 2/3, alle Datenbanken.

---

### DSGVO & Datenpannen

#### Die geleakten Logs

**Was passiert ist:** Ein Solo-Builder hat zur Fehlersuche `console.log(request.body)` in Production gelassen. Logs wurden in ein Drittanbieter-Tool (US-Hosting) gestreamt. Bei einer Datenschutzkontrolle stellte sich heraus: Passwörter, Adressen, Bestelldaten in den Logs.

**Wie es passiert ist:** Bequemlichkeit + fehlende Logging-Disziplin + kein Review der Log-Pipeline.

**Schaden:** 4.500 € Bußgeld + Pflicht-Datenpanne-Meldung an alle betroffenen Nutzer + Reputationsschaden.

**Was dich schützt:**
- **Strukturiertes Logging** mit Whitelist statt Blacklist (nur was explizit erlaubt ist, wird geloggt).
- **PII-Redaction** in der Logging-Library aktivieren.
- **Log-Anbieter mit EU-Hosting** wählen, AVV unterschreiben.
- **Pre-Commit-Hook** der `console.log` mit `password`, `email`, `secret` markiert.

**Relevant für:** Alle Tier 2/3, besonders mit EU-Nutzern.

---

#### "Recht auf Vergessen" technisch nicht umsetzbar

**Was passiert ist:** Ein Nutzer fordert nach Art. 17 DSGVO Löschung. Der Builder versucht zu löschen — aber Daten sind in Sentry, Mailjet, Analytics und drei Backup-Generations gestreut. Vollständige Löschung in 30 Tagen schlicht nicht machbar.

**Wie es passiert ist:** Datenflüsse waren nie dokumentiert. Drittanbieter wurden hinzugefügt, ohne Löschwege zu prüfen.

**Schaden:** Beschwerde bei Aufsichtsbehörde, formelle Anhörung, 6.000 € Bußgeld + erzwungene Prozessanpassung.

**Was dich schützt:**
- **THIRD-PARTY-SERVICES.md** mit Löschwegen pro Anbieter.
- **Daten-Map** beim Onboarding jedes Anbieters aktualisieren.
- **Automatisierte Löschpfade** für jeden Anbieter mit personenbezogenen Daten.

**Relevant für:** Alle EU-Tier-2/3 mit personenbezogenen Daten.

---

### Kostenkontrolle

#### Die offene OpenAI-Rechnung

**Was passiert ist:** Ein Builder hatte eine Chat-Funktion via OpenAI-API. Kein Rate-Limit, kein User-Cap, kein Server-seitiges Token-Limit. Ein bot-getriebener Stress-Test über Nacht: 4.700 € OpenAI-Rechnung in 9 Stunden.

**Wie es passiert ist:** "Ich habe nicht mit so viel Traffic gerechnet" + ungeschütztes Endpoint + kein Monitoring auf API-Kosten.

**Schaden:** Direkter Geldverlust, Kreditlimit erschöpft, persönliche Schulden zur Rettung.

**Was dich schützt:**
- **Server-side Token-Limits** pro Request und pro User pro Tag.
- **Rate Limiting** auf jeden LLM-Endpoint.
- **Budget-Alerts** im API-Dashboard (oft auf 50/80/100% setzen).
- **Authentifizierung pflicht** für teure Operationen.
- **Caching** häufiger Antworten.

**Relevant für:** Tier 1/2/3, alle Integrationen mit LLM/Image/Translation-APIs.

---

#### Auto-Scaling-Albtraum

**Was passiert ist:** Ein Tool wurde auf Hacker News gepostet. Auto-Scaling lief unbegrenzt mit. Innerhalb von 6 Stunden waren 800 € verbrannt — und das System lief trotzdem nicht stabil, weil die DB nicht mitskalierte.

**Wie es passiert ist:** Cloud-Defaults erlauben oft unbegrenztes Scaling. Niemand hatte Hard-Caps gesetzt.

**Schaden:** 800 € + kompletter Vertrauensverlust beim Hacker-News-Launch.

**Was dich schützt:**
- **Max-Instances** auf jeder Scaling-Konfiguration setzen.
- **Cost-Cap** im Cloud-Provider aktivieren.
- **Lasttest vor Launch** für bekannte Marketing-Spikes.
- **CDN + Cache** für statische und cache-bare Antworten.

**Relevant für:** Tier 2/3 mit erwarteten Traffic-Spikes.

---

### Bus-Faktor & Sunset

#### Die abgelaufene Domain

**Was passiert ist:** Solo-Builder hat Domain auf privatem E-Mail-Account registriert. Erinnerung ging an alte Adresse, die er nicht mehr nutzte. Domain lief ab, wurde gesnipt, dann eine Phishing-Seite mit der alten Marken-Identity aufgesetzt — alte Newsletter-Empfänger wurden geködert.

**Wie es passiert ist:** Persönlich gebuchte Domain + alte E-Mail + keine Renewal-Erinnerung.

**Schaden:** Domain weg, Marke kompromittiert, alte Kunden phisht, Reputations-GAU.

**Was dich schützt:**
- **Domain auf Business-Account** mit aktueller, dauerhafter Mail-Adresse.
- **Auto-Renewal aktiviert.**
- **Domain-Lock aktiviert.**
- **Eintrag im BUS-FACTOR-PLAN.md** mit Renewal-Datum.

**Relevant für:** Alle Tier-Stufen.

---

#### Das Konto, das niemand kannte

**Was passiert ist:** Solo-Builder hatte einen ungeplanten Krankenhausaufenthalt. Kunden bekamen keine Antwort, niemand kannte die Zugangsdaten, Server lief weiter, aber keine neuen Buchungen wurden bearbeitet. Nach 3 Wochen kündigten 70% der Kunden.

**Wie es passiert ist:** Kein Bus-Factor-Plan. Niemand wusste, was zu tun ist.

**Schaden:** Tool-Untergang, finanzielle Notlage durch Kombination Krankheit + Geschäftsverlust.

**Was dich schützt:**
- **BUS-FACTOR-PLAN.md** mit Vertrauensperson.
- **Passwort-Manager mit Notfallzugang.**
- **Auto-Responder** mit Fallback-Kontakt.

**Relevant für:** Alle Tier-2/3-Projekte mit aktiven Nutzern.

---

## Wie der Skill diese Stories einsetzt

In Phase 1 (Tier 3) und Phase 2 wählt der Skill **2–3 Stories** aus, die zum aktuellen Build passen, anhand:

- Stack (Stripe → Webhook-Stories)
- Daten-Typ (PII → DSGVO-Stories)
- Architektur (LLM-API → Kostenkontrolle)
- Tier (3 → mindestens eine Auth- und eine DSGVO-Story)

Format der Einblendung:

```
=== Lehrgeschichte 1 von 3 ===

[Story-Titel]

Das ist [Name oder anonym] passiert. [Schaden].

Bei dir hätte das so vermieden werden können:
• [Schutz 1]
• [Schutz 2]
• [Schutz 3]

→ Soll ich diese Schutzmaßnahmen jetzt im Code einbauen?
```

**Wichtig:** Die Story ist **kein Vortrag**, sondern eine Brücke zu einer konkreten Code-Aktion.

---

## Update-Rhythmus

Diese Sammlung wird halbjährlich erweitert. Neue echte (anonymisierbare) Vorfälle als Issue mit Label `incident-story` einreichen — bitte Quelle und Erlaubnis zur Anonymisierung mitliefern.

Aktuelle Anzahl Stories: 11 (Stand v0.2.0).

Geplant: 20+ Stories für v1.0, gruppiert nach Branche/Stack/Tier.

---

## Disclaimer

Diese Geschichten basieren auf real beobachteten oder dokumentierten Vorfällen. Sie sind anonymisiert oder zusammengesetzt — keine Anschuldigung einzelner Personen oder Firmen.

Stories sind ein Lernhilfsmittel, kein Ersatz für aktuelle Security-Forschung. Bei Tier 3 immer zusätzlich aktuelle CVE-Datenbanken konsultieren (siehe `automated-security-tools.md`).
