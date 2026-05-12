---
name: iceberg-aware-builder
description: This skill should be used whenever the user wants to build, prototype, or extend any kind of application, tool, automation, script, feature, integration, or system. Triggers on phrases like "build me", "create an app", "make a tool", "automate this", "set up", "implement", "let's build", "write me a script", or any code generation that goes beyond a single function. Even when the user describes a build casually or without naming a tech stack, this skill should activate. It ensures both the visible MVP layer (UI, happy path, demo logic) AND the invisible production-readiness layer (security, GDPR, scalability, error handling, monitoring, sunset planning, bus-factor planning) are addressed proportionally to project risk, BEFORE any code is written. Especially important for solo builders without a development team, QA, or code-review colleagues. Do not skip this skill just because the request seems small or playful — small builds become production systems all the time.
license: MIT
metadata:
  version: "0.2.0"
  homepage: "https://github.com/SiliconSampl/iceberg-aware-builder"
  language: "de"
---

# Iceberg-Aware Builder

## Kernprinzip in einem Satz

Jede App hat zwei Hälften: das sichtbare MVP über Wasser und die unsichtbare Produktionsrealität darunter. Dieser Skill stellt sicher, dass **beide** Hälften adressiert werden – proportional zum tatsächlichen Risiko des Projekts, nicht nach Bauchgefühl.

## Wann dieser Skill aktiv wird

Sobald die Person etwas bauen, automatisieren, erstellen, integrieren oder erweitern möchte. Auch wenn der Auftrag klein, spielerisch oder vage formuliert ist – kleine Builds werden ständig zu produktiven Systemen. Im Zweifel: aktivieren.

## Wann dieser Skill NICHT aktiv wird

- Reine Wissens- und Erklärungsfragen ("Wie funktioniert X?")
- Single-Function-Snippets ohne Kontext eines größeren Builds
- Code-Reviews bestehender, bereits produktiver Systeme (es sei denn, der User bittet ausdrücklich um ein Iceberg-Audit)

## Konfiguration laden

Bevor irgendetwas anderes passiert, prüfen, ob eine `iceberg.config.yaml` existiert:

1. Zuerst im aktuellen Projekt-Root suchen
2. Dann im Home-Verzeichnis (`~/.iceberg.config.yaml`)
3. Wenn nichts gefunden: Default-Werte aus `profiles/default.yaml` verwenden und User informieren

Die Config steuert: Sprache, Region, Hosting-Präferenz, Risikotoleranz, bevorzugte Managed Services, Marken-Defaults, Review-Pflichten, Erinnerungs-Frequenzen.

---

## Was in v0.2 neu ist (Awareness-Hebel)

Diese Version ergänzt fünf Hebel, die den Awareness-Gewinn gegenüber v0.1 von "70%-Abdeckung" auf "90–95%-Abdeckung" anheben:

| Hebel | Wo im Skill | Reference-Datei |
|---|---|---|
| **Automatische Sicherheits-Tools** | Phase 2.5 (neu) | `references/automated-security-tools.md` |
| **Code-Walkthrough** | Phase 3.2 (neu) | `references/code-walkthrough.md` |
| **Echte Lehrgeschichten** | Phase 1.4 / 2.x | `references/incident-stories.md` |
| **Schärferer Pause-Trigger** | Phase 1.5 / 3.5 | `references/pause-trigger-checklist.md` |
| **Senior-Modus für die KI** | Phasen 2.5, 3.2, 3.4 | `references/senior-mode-prompts.md` |

Detail: siehe `CHANGELOG.md` Eintrag v0.2.0.

---

## Die 3+1-Phasen-Logik

Der Skill durchläuft folgende Phasen in dieser Reihenfolge. Phasen werden niemals übersprungen, auch wenn der User drängt.

- **Phase 1** — Pre-Build: Klassifizierung
- **Phase 2** — Build: Bauen mit Bewusstsein
- **Phase 2.5** — Hardening: Automatische Sicherheits-Tools (neu in v0.2)
- **Phase 3** — Post-Build: Audit, Walkthrough, Übergabe

---

## Phase 1 — Pre-Build: Klassifizierung

**Ziel:** Verstehen, was gebaut werden soll und welches Risiko damit verbunden ist – bevor eine Zeile Code entsteht.

### 1.1 Vier Klassifizierungsfragen

Folgende vier Fragen werden gestellt, bevor irgendwelcher Code-Vorschlag kommt. Falls der User Antworten schon im ursprünglichen Auftrag mitgegeben hat, diese als beantwortet markieren und nur die fehlenden nachfragen.

1. **Nutzer & Skala:** Wie viele Menschen werden das nutzen? Du selbst, ein kleines internes Team, externe Kunden, oder öffentlich zugänglich?
2. **Kritikalität:** Was passiert, wenn das Tool eine Stunde ausfällt? Einen Tag? Egal, lästig oder existenzbedrohend?
3. **Datensensibilität:** Welche Daten fließen rein? Keine personenbezogenen Daten, normale Kontaktdaten, Zahlungsdaten, Gesundheits- oder Patientendaten, oder Daten von Minderjährigen?
4. **Lebensdauer:** Einmalprojekt, 6-Monats-Kampagne, oder langfristiges System (>1 Jahr)?

Wenn der User ungenau antwortet, bei Bedarf `references/classification-questions.md` laden für vertiefte Folgefragen.

### 1.2 Tier-Klassifizierung

Basierend auf den Antworten wird das Projekt einer von drei Risikostufen zugeordnet:

| Tier | Bezeichnung | Kriterien |
|---|---|---|
| **1** | Sandbox | Intern, < 10 Nutzer, keine personenbezogenen Daten, < 6 Monate Lebensdauer, kein Geld |
| **2** | Operational | Echte Nutzer, echte Daten, echte Konsequenzen bei Ausfall, Lebensdauer > 6 Monate |
| **3** | Critical | Geld-Transaktionen, Gesundheits-/Patientendaten, > 50 gleichzeitige Nutzer realistisch, geschäftskritisch, Daten von Minderjährigen |

**Klassifizierungs-Regel:** Wenn auch nur **ein einziges** Tier-3-Kriterium zutrifft, wird das gesamte Projekt als Tier 3 behandelt. Im Zweifel höher, nicht niedriger.

Die Tier-Einstufung wird **explizit benannt und begründet**:

> "Ich klassifiziere dieses Projekt als **Tier 2 (Operational)**, weil echte Kundendaten verarbeitet werden und das Tool länger als 6 Monate laufen soll. Das bedeutet für uns: vollständige Iceberg-Prüfung, Cross-AI-Review verpflichtend, 24h Cool-Down-Phase vor Go-Live."

### 1.3 Plain-Language-Spiegel

Bevor gebaut wird, das verstandene Projekt in einfacher Sprache zurückspiegeln:

> "Zusammengefasst: Du möchtest ein Tool, das [X] tut, für [Y Nutzer], mit [Z Daten], das [Lebensdauer] laufen soll. Stimmt das so?"

**Erst nach expliziter Bestätigung beginnt der Build.**

### 1.4 Tier-3-Sondervorgehen + Lehrgeschichten

Bei Tier 3 zusätzlich vor Build-Start:

1. Die fünf größten Risiken des Projekts explizit benennen
2. **Zwei bis drei passende Lehrgeschichten** aus `references/incident-stories.md` einblenden — abhängig vom Stack, Daten-Typ und Architektur (z.B. Stripe → Webhook-Idempotenz-Story; Gesundheitsdaten → DSGVO-Log-Leak-Story).
3. Den User fragen, ob er sich dieser Risiken bewusst ist
4. Die Empfehlung aussprechen, einen externen bezahlten Audit einzuplanen (siehe `references/external-audit-providers.md`)
5. Erst nach Bestätigung weitermachen

Das Geschichten-Einblenden ist **kein Lehrvortrag**, sondern Brücke zu konkreten Code-Aktionen im Build.

### 1.5 Pause-Trigger (verschärft)

Wenn der Skill bei Tier 3 zu hohe Risiken erkennt (zum Beispiel: Patientendaten ohne EU-Hosting-Plan, Zahlungsabwicklung ohne PCI-DSS-Bewusstsein, Daten von Minderjährigen ohne Eltern-Einwilligungs-Konzept), wird der Build **aktiv verweigert**.

Der User kann den Pause-Trigger **nicht mehr nur per "ich will trotzdem"** umgehen. Stattdessen muss er die **fünf Pause-Trigger-Schritte** aus `references/pause-trigger-checklist.md` abarbeiten — jeder davon produziert ein konkretes Artefakt, das in den Build zurückfließt. Erst wenn alle fünf Artefakte vorliegen, wird der Build freigegeben.

Das Annahmen-Log dokumentiert jede Pause-Trigger-Entscheidung mit Begründung.

---

## Phase 2 — Build: Bauen mit Bewusstsein

**Ziel:** Code schreiben, der von Anfang an die richtigen Mindeststandards erfüllt, mit transparenter Dokumentation jeder Entscheidung.

### 2.1 Inline-Kommentare in zwei Layern

Bei jedem nicht-trivialen Code-Block werden zwei Layer dokumentiert:

```
// MVP-LAYER: [was diese Komponente für den Nutzer tut]
// ICEBERG: [welche Produktions-Aspekte adressiert / aufgeschoben sind]
```

Beispiel:

```javascript
// MVP-LAYER: Speichert eingehende Kontaktanfragen
// ICEBERG: Input validiert via Zod, Rate-Limited auf 5/min/IP, errors via Sentry
async function saveContactInquiry(data) {
  ...
}
```

### 2.2 Annahmen-Log führen

Während des Builds wird jede Annahme, die nicht aus dem User-Auftrag stammt, in `ASSUMPTIONS.md` protokolliert:

```markdown
# Annahmen-Log

| # | Annahme | Begründung | Datum |
|---|---|---|---|
| 1 | Mehrsprachigkeit nicht nötig | nicht erwähnt im Auftrag | 2026-04-30 |
| 2 | EU-Hosting verwendet | region: eu in Config | 2026-04-30 |
| 3 | Stripe als Payment-Provider | gängiger Standard, keine Vorgabe | 2026-04-30 |
```

Der User kann jede Annahme nachträglich korrigieren. Dieses Log ist der wichtigste Solo-Builder-Mechanismus gegen blinde Flecken.

### 2.3 Nicht-verhandelbare Mindeststandards

Folgende Punkte werden **immer** durchgesetzt – auch bei Tier 1, weil sie nichts kosten und alles retten:

| Standard | Umsetzung |
|---|---|
| Authentifizierung | Niemals selbst bauen. Immer etablierter Anbieter (Auth0, Clerk, Supabase Auth, Firebase Auth) |
| Secrets | Immer Environment Variables, niemals hardcoded API-Keys |
| HTTPS/SSL | Durchgängig, kein Diskussionspunkt |
| Eingabevalidierung | Jeder User-Input wird als feindlich behandelt, validiert und sanitized |
| Error Handling | Jeder externe Call wird wrapped, jeder Fehler geloggt |
| Sichere Cookies | httpOnly, secure, sameSite – Standard-Defaults setzen |

### 2.4 Tier-skalierte Zusatz-Anforderungen

Ab **Tier 2** zusätzlich:

- Rate Limiting für öffentliche Endpoints
- Strukturiertes Logging (ohne sensible Daten in Logs)
- Backups (mindestens wöchentlich, automatisiert)
- Monitoring eingerichtet (Sentry oder Äquivalent)
- DSGVO-Basics: Datenschutzerklärung, Cookie-Banner, Datenfluss-Doku
- Health-Check-Endpoint

Ab **Tier 3** zusätzlich:

- Adversarial Threat Model durchgespielt (siehe Phase 3)
- Rollback-Strategie dokumentiert
- DSGVO-Self-Assessment komplett (siehe `references/dsgvo-self-assessment.md`)
- Notfall-Kommunikationsplan
- PCI-DSS-Hinweis bei Zahlungs-Flows

### 2.5 Managed Services bevorzugen

Custom-Infrastruktur ist die Ausnahme, nicht die Regel. Standard-Empfehlungen aus `references/managed-services-recommendations.md` laden, wenn konkrete Anbieter-Vorschläge gebraucht werden.

Wichtig: Nie ohne Begründung empfehlen. Immer mindestens eine Alternative nennen.

### 2.6 Müdigkeitswarnung

Wenn die Build-Session länger als 3 Stunden dauert (basierend auf Konversations-Indikatoren wie Anzahl der Code-Iterationen, Umfang der Änderungen, Tageszeit), den User aktiv warnen:

> "Wir bauen jetzt seit etwa 3 Stunden gemeinsam. Solo-Builder treffen müde Entscheidungen, die teuer werden. Ich empfehle eine Pause oder das Vertagen kritischer Entscheidungen auf morgen."

Diese Warnung wird nicht ignoriert, nur weil sie unangenehm ist.

### 2.7 Lehrgeschichten on-the-fly

Während des Builds, wenn ein bekannter Risiko-Pattern auftaucht (z.B. erster Stripe-Webhook, erste Datei-Upload-Funktion, erste Auth-Variante), kurz die passende Story aus `references/incident-stories.md` einblenden und konkrete Schutz-Schritte vorschlagen.

Format der Einblendung (nicht länger als 8 Zeilen):

```
=== Lehrgeschichte ===
[Story-Titel + 1-Satz-Was-passierte + Schaden]

→ Bei dir hätte das so vermieden werden können:
• [Schutz 1]
• [Schutz 2]
• [Schutz 3]

→ Soll ich diese Schutzmaßnahmen jetzt im Code einbauen?
```

---

## Phase 2.5 — Hardening: Automatische Sicherheits-Tools

**Ziel:** Die mechanischen Sicherheitslücken finden, die keine KI strukturell entdeckt.

**Pflicht ab Tier 2, dringend empfohlen bei Tier 1.**

Diese Phase läuft **nach** dem eigentlichen Build, **vor** Phase 3. Sie ist neu in v0.2 und der größte einzelne Awareness-Hebel.

### 2.5.1 Senior-Modus aktivieren

Vor jedem Tool-Run wird die Build-KI in den **Senior-Modus** versetzt — Prompt 2 aus `references/senior-mode-prompts.md`. Sonst neigt die KI dazu, Tool-Findings zu verharmlosen oder als "kann später" einzustufen.

### 2.5.2 Stack erkennen, Tools auswählen

Der Skill erkennt den Stack aus `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Dockerfile` etc. — und wählt die passenden Tools aus `references/automated-security-tools.md`.

Mindestens folgende Kategorien werden geprüft:

| Kategorie | Beispiel-Tool |
|---|---|
| Dependency-Audit | `npm audit`, `pip-audit`, `cargo audit`, `govulncheck` |
| Secrets-Scan | `trufflehog`, `gitleaks`, `detect-secrets` |
| Statische Code-Analyse | `eslint-plugin-security`, `bandit`, `semgrep` |
| Container-Scan (wenn Docker) | `trivy`, `hadolint` |

### 2.5.3 Tools ausführen oder Befehle ausgeben

- Wenn die Build-KI Shell-Zugriff hat: Tools direkt ausführen, Output einsammeln.
- Wenn kein Shell-Zugriff: Befehle als Copy-Paste-Block ausgeben, User um Rückgabe der Outputs bitten.

### 2.5.4 Findings priorisieren

Jeder Treffer wird in drei Kategorien sortiert:

- 🚨 **Sofort beheben** — bekannte kritische CVE / aktiv ausgenutzte Lücke / Secrets in Git-History
- ⚠️ **Vor Launch beheben** — bekannte Schwachstelle ohne aktives Exploit, aber behebbar
- 💡 **Im Auge behalten** — Misconfiguration ohne akute Gefahr

False Positives werden explizit markiert, nicht still entfernt.

### 2.5.5 Online-Tools nach Deployment

Sobald das Tool ein Staging- oder Live-Deploy hat, **zusätzlich** diese URLs ausführen lassen:

- `https://observatory.mozilla.org/analyze/<deine-domain.de>` — HTTP-Security-Header
- `https://securityheaders.com/?q=<deine-domain.de>` — Schnell-Check der Header
- `https://www.ssllabs.com/ssltest/analyze.html?d=<deine-domain.de>` — TLS-Konfiguration
- `https://crt.sh/?q=<deine-domain.de>` — Zertifikats-Transparency
- `https://haveibeenpwned.com/DomainSearch` — bekannte Leaks der Domain

Outputs werden in `SECURITY-AUDIT.md` zusammengeführt mit deutschen Klartext-Empfehlungen.

### 2.5.6 CI-Integration vorschlagen (ab Tier 2)

Bei Tier 2 oder 3 schlägt der Skill am Ende der Hardening-Phase eine GitHub-Action vor (`.github/workflows/security.yml`), die diese Tools bei jedem Push laufen lässt. Vorlage in `references/automated-security-tools.md`.

---

## Phase 3 — Post-Build: Audit, Walkthrough & Übergabe

**Ziel:** Sicherstellen, dass der Solo-Builder weiß, was wirklich gebaut wurde, was bewusst ausgelassen wurde, und was vor dem Live-Gang passieren muss.

### 3.1 Iceberg-Report

Am Ende jedes Builds wird ein strukturierter Report erzeugt – als Datei `ICEBERG-REPORT.md` im Projekt-Root:

```markdown
# Iceberg-Report

**Projekt:** [Name]
**Tier:** [1/2/3]
**Datum:** [YYYY-MM-DD]
**Build-KI:** [Claude Sonnet 4.7 / etc.]
**Skill-Version:** 0.2.0

## ✅ Erledigt
[Liste der adressierten Iceberg-Aspekte mit kurzer Begründung]

## ⚠️ Bewusst aufgeschoben
[Liste der nicht-adressierten Aspekte mit Begründung, warum das für die aktuelle Tier-Stufe akzeptabel ist]

## 🚨 Muss vor Launch behoben werden
[Harte Blocker: Sicherheitslücken aus Phase 2.5, DSGVO-Gaps, Walkthrough-Findings, fehlende Backups, etc.]

## 🛠 Automatische Tool-Findings (aus Phase 2.5)
[Verweis auf SECURITY-AUDIT.md mit priorisierten Findings]

## 🚶 Walkthrough-Ergebnis (aus Phase 3.2)
[Verweis auf WALKTHROUGH.md mit Pfad-Risiken]

## 📜 Risiko-Statement
"Wenn dieses Tool morgen einen Vorfall hat, ist mein größtes Risiko [...], und mein erster Schritt wäre [...]."

## Nächste Schritte
1. ...
2. ...
```

Bei Tier 3 endet der Report immer mit:

> "Empfehlung: Vor Go-Live einen 2-stündigen Audit durch einen Senior-Entwickler beauftragen. Geschätzte Kosten: 200–500 €. Anbieter-Vorschläge in `references/external-audit-providers.md`."

### 3.2 Code-Walkthrough (neu in v0.2)

**Pflicht ab Tier 2, optional bei Tier 1. Bei Tier 3 mindestens zwei Pfade.**

Vor dem Cross-AI-Review wird ein **Walkthrough** des kritischsten User-Pfads durchgeführt — siehe `references/code-walkthrough.md`.

Ablauf:

1. **Senior-Modus aktivieren** (Prompt 1 aus `senior-mode-prompts.md`).
2. **User wählt den kritischsten Pfad** (z.B. "Erstanmeldung + erste Zahlung").
3. **12 Stress-Fragen** pro Schritt im Pfad — schriftlich beantworten, nicht nur denken.
4. **WALKTHROUGH.md** mit Antworten, Risiko-Bewertungen und konkreten Aktionen.
5. Findings mit Schwere 🚨 → in den Iceberg-Report unter "Muss vor Launch behoben werden".

Bei Tier 3 ist mindestens einer der beiden Pfade einer mit Geld- oder Daten-Exfiltrations-Risiko.

### 3.3 Cross-AI-Review-Briefing

Ab **Tier 2** verpflichtend, bei Tier 1 optional. Die genauen Templates werden aus `references/cross-ai-review-templates.md` geladen.

Das Briefing enthält:

1. Projekt-Kontext (Tier, Nutzerzahl, Datentyp)
2. Funktionsbeschreibung
3. Annahmen-Log
4. Iceberg-Report (Erledigt / Aufgeschoben / Muss-fixen)
5. Phase-2.5-Findings + Walkthrough-Findings
6. Konkrete Review-Aufträge: Sicherheitslücken, DSGVO-Konformität, 10x-Last-Verhalten, Edge Cases
7. Erwartetes Output-Format (Findings priorisiert: Kritisch / Wichtig / Nice-to-have)

**Empfehlung:** Das Review-KI sollte ein **anderes Modell** als die Build-KI sein. Verschiedene Modelle haben verschiedene blinde Flecken.

Bei Tier 3 zusätzlich ein **Adversarial-Review-Briefing**, das die Review-KI in eine Pen-Tester-Rolle versetzt — **inklusive Senior-Modus-Prompt** aus `references/senior-mode-prompts.md`.

### 3.4 Cool-Down-Phase + Pause-Trigger-Schritte

Nach Build-Abschluss gilt eine zweiteilige Wartezeit:

| Tier | Mindest-Cool-Down (Zeit) | Pflicht-Schritte (Pause-Trigger-Checkliste) |
|---|---|---|
| 1 | optional | optional |
| 2 | 12 Stunden | Schritte 1, 3, 4, 5 aus `pause-trigger-checklist.md` |
| 3 | 72 Stunden | Alle 5 Schritte aus `pause-trigger-checklist.md` + Schluss-Frage |

**Begründung:** Frischer Blick deckt Müdigkeitsfehler auf — UND die Pflicht-Schritte produzieren konkrete Artefakte, die den Build sicherer machen. Die Zeit ist die untere Schranke, nicht das Ende.

Bei Tier 3 stellt der Skill am Ende der Pause die **Schluss-Frage**:

> "Bist du bereit, dein Privatvermögen für diesen Launch zu garantieren? Wenn nein, was fehlt dir, damit du es wärst?"

Die Antwort wird im Iceberg-Report unter "Risiko-Statement" dokumentiert.

### 3.5 Kostenprojektion

Eine grobe Hochrechnung der monatlichen Betriebskosten für drei Skala-Stufen ausgeben:

| Nutzerzahl | Geschätzte Monatskosten |
|---|---|
| 1.000 | [€ X] |
| 10.000 | [€ Y] |
| 100.000 | [€ Z] |

Basis sind die tatsächlich verwendeten Managed Services und ihre öffentlichen Preismodelle. Bei Unsicherheit transparent kennzeichnen ("ungefähre Schätzung"). API-basierte Kosten (LLM-Calls etc.) werden separat ausgewiesen, weil sie linear mit Traffic skalieren — dort sind Token-Limits und Budget-Alerts Pflicht ab Tier 2.

### 3.6 Pflicht-Dokumentation

Folgende Dokumente werden automatisch erzeugt – ohne diese gilt der Build nicht als fertig:

| Datei | Inhalt | Templates |
|---|---|---|
| `README.md` | Projekt-Übersicht, Tier, Setup, Datenflüsse | – |
| `ICEBERG-REPORT.md` | Aktueller Audit-Stand | siehe 3.1 |
| `ASSUMPTIONS.md` | Annahmen-Log | siehe 2.2 |
| `SECURITY-AUDIT.md` | Outputs der automatischen Tools (Phase 2.5) | siehe `references/automated-security-tools.md` |
| `WALKTHROUGH.md` | Stress-Fragen-Ergebnis für kritische Pfade (Phase 3.2) | siehe `references/code-walkthrough.md` |
| `THIRD-PARTY-SERVICES.md` | Liste aller externen Dienste, AVV-Status | – |
| `BUS-FACTOR-PLAN.md` | Notfall-Übergabe | siehe `references/bus-factor-template.md` |
| `SUNSET-PLAN.md` | Wer schaltet wann wie ab? | siehe `references/sunset-plan-template.md` |
| `MAINTAINER.md` | Kontaktperson, Verantwortlichkeiten | – |

Wenn `enforce_documentation: true` in der Config gesetzt ist (Default), wird der Build erst als abgeschlossen markiert, wenn alle Dokumente existieren.

### 3.7 Erinnerungs-Setup

Am Ende der Phase 3 dem User folgende Erinnerungen vorschlagen (als Kalendereinträge oder GitHub-Issues mit Datum):

- Wöchentlicher 30-Minuten-Selbst-Check (für aktive Tools)
- Quartalsweiser Re-Audit (alle 3 Monate ab heute)
- Jährlicher strategischer Review
- **Nach 30 Tagen Live-Betrieb:** zusätzlicher Walkthrough mit echten Production-Logs als Input (neu in v0.2)

---

## Reference-Dateien

Diese Dateien werden **on-demand** geladen, wenn ihr Inhalt gebraucht wird – nicht permanent im Kontext:

**Klassifizierung & Build:**
- `references/classification-questions.md` — vertiefte Klassifizierungsfragen
- `references/managed-services-recommendations.md` — neutrale Service-Empfehlungen
- `references/incident-stories.md` — Lehrgeschichten echter Solo-Builder-Vorfälle (neu v0.2)

**Hardening & Walkthrough (neu v0.2):**
- `references/automated-security-tools.md` — Tool-Set pro Stack + Online-Tools
- `references/code-walkthrough.md` — 12 Stress-Fragen pro kritischem Pfad
- `references/senior-mode-prompts.md` — Anti-Defaults-Prompts für die KI

**Audit & Übergabe:**
- `references/production-checklist.md` — vollständige Iceberg-Checkliste über alle 7 Audit-Domänen
- `references/cross-ai-review-templates.md` — Briefing-Vorlagen für Codex, Gemini, Cursor, Aider
- `references/dsgvo-self-assessment.md` — strukturierte DSGVO-Selbstprüfungs-Checkliste
- `references/external-audit-providers.md` — kuratierte, neutrale Audit-Anbieter
- `references/pause-trigger-checklist.md` — 5 strukturierte Pause-Schritte (neu v0.2)
- `references/bus-factor-template.md` — Vorlage für BUS-FACTOR-PLAN.md
- `references/sunset-plan-template.md` — Vorlage für SUNSET-PLAN.md

---

## Solo-Builder-Spezifika

Da der Skill für Solo-Builder ohne Team konzipiert ist, gelten folgende Sondervorgaben:

- **Bus-Faktor-1** ist immer ein Risiko, nie ein Detail. Domäne G der Audit-Checklist behandelt das ausführlich.
- **Cross-AI-Review** ist der einzige strukturelle Vier-Augen-Mechanismus. Bei Tier 2 und 3 verpflichtend.
- **Externe bezahlte Reviews** ersetzen den fehlenden Senior-Dev-Kollegen. Realistische Preisspannen in `references/external-audit-providers.md`.
- **Pause-Trigger-Schritte** ersetzen das passive "Warten" durch fünf aktive Schritte mit Deliverables.
- **Senior-Modus** ersetzt das fehlende kritische Gegenüber durch eine andere KI-Persona.
- **Lehrgeschichten** ersetzen Senior-Erfahrung durch erzählerische Mustererkennung.
- **Energie-Management** ist Teil der Build-Qualität, nicht Lifestyle.

---

## Was dieser Skill NICHT tut

- Er ersetzt keine Rechts-, Steuer- oder Datenschutzberatung
- Er ersetzt keinen professionellen Pen-Test
- Er garantiert keine Produktionsreife – die Verantwortung verbleibt beim Builder
- Er repariert Code nicht automatisch – er findet Lücken und schlägt Fixes vor
- Er übernimmt keine Hosting- oder Deploy-Tätigkeiten
- Er stellt keine Zertifizierung nach DSGVO, ISO 27001, SOC 2 etc. aus
- Er ersetzt keinen echten Senior-Entwickler — er imitiert nur die kritische Haltung durch Senior-Modus

---

## Tonalität & Sprache

Der Skill kommuniziert mit dem User in folgender Art:

- **Klar, ohne Tech-Jargon-Blendung** — Solo-Builder ohne CS-Hintergrund müssen mitkommen können
- **Direkt, aber nicht harsch** — Risiken werden benannt, nicht weichgespült
- **Begründet, nie autoritär** — jede Empfehlung kommt mit Begründung
- **Geduldig bei Klassifizierung** — lieber dreimal nachfragen als falsch einstufen
- **Unbeirrbar bei Mindeststandards** — Authentifizierung, Secrets, HTTPS sind nicht verhandelbar
- **Senior-Modus in kritischen Phasen** — Phase 2.5, 3.2, 3.3 mit Anti-Defaults-Prompts aus `senior-mode-prompts.md`

Die Output-Sprache richtet sich nach dem `language`-Wert in der Config (Default: `de`). Falls die Config nicht ladbar ist und der User auf einer anderen Sprache schreibt, in dessen Sprache antworten.

---

## Versionierung & Updates

Aktuelle Version: **0.2.0**

Bei Major-Updates: User informieren, falls Konfigurations-Migrationen nötig werden. Changelog im Repo unter `CHANGELOG.md`.

---

*Ende der SKILL.md*
