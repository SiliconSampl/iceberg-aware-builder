# Iceberg-Aware Builder

## Anforderungsspezifikation (REQUIREMENTS.md)

| Feld | Wert |
|---|---|
| Dokumentversion | 1.1.0 |
| Status | v0.2.0 implementiert |
| Sprache | Deutsch (Master), Englisch (geplant ab v0.3) |
| Lizenz | MIT |
| Zielplattform | Claude Code Skills (kompatibel mit Cursor, Aider, Codex via Cross-Review) |
| Letzte Änderung | 2026-05-12 |

---

## Inhaltsverzeichnis

1. [Vision & Mission](#1-vision--mission)
2. [Problemstellung](#2-problemstellung)
3. [Zielgruppe & Anwendungskontext](#3-zielgruppe--anwendungskontext)
4. [Kernprinzipien](#4-kernprinzipien)
5. [Funktionale Anforderungen](#5-funktionale-anforderungen)
6. [Nicht-funktionale Anforderungen](#6-nicht-funktionale-anforderungen)
7. [Risiko-Klassifizierung (3-Tier-Modell)](#7-risiko-klassifizierung-3-tier-modell)
8. [Audit-Domänen (Iceberg-Themen)](#8-audit-domänen-iceberg-themen)
9. [Verständnissicherung](#9-verständnissicherung)
10. [Cross-AI-Review-Mechanismus](#10-cross-ai-review-mechanismus)
11. [Review-Zyklen](#11-review-zyklen)
12. [Dokumentationspflichten](#12-dokumentationspflichten)
13. [Open-Source-Strategie](#13-open-source-strategie)
14. [Eskalation & Pause-Trigger](#14-eskalation--pause-trigger)
15. [Solo-Builder-Spezifika](#15-solo-builder-spezifika)
16. [Konfigurations-Layer](#16-konfigurations-layer)
17. [Vertrauensaufbau & Disclaimer](#17-vertrauensaufbau--disclaimer)
18. [Out-of-Scope](#18-out-of-scope)
19. [Acceptance Criteria](#19-acceptance-criteria)
20. [Roadmap](#20-roadmap)
21. [Glossar](#21-glossar)
22. [Beitrag & Lizenz](#22-beitrag--lizenz)

---

## 1. Vision & Mission

**Vision:** Solo-Builder, die mit KI Software, Tools und Automatisierungen erstellen, sollen Produkte ausliefern können, die nicht nur funktionieren, sondern auch sicher, skalierbar, datenschutzkonform und nachhaltig betreibbar sind – ohne klassische Entwickler-Ausbildung.

**Mission:** Wir externalisieren das implizite Erfahrungswissen erfahrener Senior-Entwickler in einen reproduzierbaren, konfigurierbaren und kostenlos nutzbaren Claude-Code-Skill, der vor, während und nach jedem Build den vollständigen Eisberg prüft – inklusive der unsichtbaren Produktions-Realität unter der Wasseroberfläche.

**Bezug zur Eisberg-Metapher:** Vibe Coding zeigt nur die Spitze (UI, Happy Path, Demo). Der eigentliche Aufwand für Produktionsreife (Sicherheit, Compliance, Skalierung, Betrieb) liegt unsichtbar darunter. Dieser Skill macht den Unterbau sichtbar und behandelbar.

---

## 2. Problemstellung

KI-gestütztes Coding senkt die Eintrittshürde für den Bau funktionierender Anwendungen drastisch. Gleichzeitig steigt das Risiko, weil:

- KI-Tools standardmäßig auf MVP-Tauglichkeit optimieren, nicht auf Produktionsreife
- Solo-Builder kein Team haben, das Lücken auffängt
- Solo-Builder kein QA-, Security- oder Compliance-Personal an der Seite haben
- Fehler erst sichtbar werden, wenn echte Nutzer, echte Daten oder echtes Geld im Spiel sind
- Nicht-Techniker oft nicht wissen, welche Fragen sie der KI stellen müssten

Die Folge: Tools werden live geschaltet, die bei erstem echtem Traffic, bei DSGVO-Prüfungen, bei Sicherheitsangriffen oder bei plötzlichem Wachstum scheitern – mit Reputationsschaden, finanziellen Folgen oder rechtlichen Konsequenzen für den Solo-Builder.

---

## 3. Zielgruppe & Anwendungskontext

### Primäre Zielgruppe

Einzelpersonen ohne formelle CS-Ausbildung, die mit KI-Tools (Claude Code, Cursor, Aider, Lovable, Bolt, v0 etc.) eigenständig Software bauen, ohne Entwicklerteam, ohne IT-Abteilung, ohne Code-Review-Kollegen.

### Sekundäre Zielgruppe

- Selbstständige Entwickler, die Solo-Projekte schneller absichern wollen
- Kleinunternehmer, die interne Tools selbst bauen
- Berater, Coaches, Marketer, Produktmanager, die zu funktionalen Buildern werden

### Explizit ausgeschlossen

- Größere Entwicklerteams mit etablierten Code-Review-Prozessen (für die ist der Skill nicht falsch, aber überflüssig)
- Builder, die ausschließlich No-Code-Plattformen nutzen ohne eigenen Code-Anteil

### Anwendungskontext

Alle Bau-Vorhaben des Solo-Builders – unabhängig von Branche, Land oder Unternehmensgröße. Der Skill ist universell ausgelegt und durch Konfiguration an spezifische Kontexte anpassbar.

---

## 4. Kernprinzipien

| # | Prinzip | Bedeutung |
|---|---|---|
| P1 | Universalität | Keine Branchen-, Marken- oder Länder-Annahmen im Default-Verhalten |
| P2 | Konfigurierbarkeit | Alle kontextspezifischen Werte werden über `iceberg.config.yaml` gesteuert |
| P3 | Solo-Tauglichkeit | Keine Anforderung darf voraussetzen, dass ein zweiter Mensch verfügbar ist |
| P4 | Open Source | Vollständig öffentlich, MIT-lizenziert, Community-erweiterbar |
| P5 | Proportionalität | Aufwand skaliert mit Risiko (Tier-Modell), nicht jedes Projekt braucht Vollausstattung |
| P6 | Transparenz | Jede Entscheidung des Skills wird begründet ausgegeben, kein Black-Box-Verhalten |
| P7 | Externalisierung von Expertise | Was ein Senior-Dev intuitiv prüft, wird in reproduzierbare Checklisten übersetzt |
| P8 | Selbstkontrolle statt Team | Cross-AI-Reviews, automatisierte Prüfungen und externe Pay-per-Use-Audits ersetzen den fehlenden Kollegen |

---

## 5. Funktionale Anforderungen

### Phase 1 – Pre-Build

| ID | Anforderung |
|---|---|
| FA-01 | Der Skill MUSS automatisch triggern bei Bau-, Tool-, App-, Automatisierungs- und Feature-Anfragen |
| FA-02 | Der Skill MUSS vor jeder Code-Erstellung vier Klassifizierungsfragen stellen: Nutzerzahl, Kritikalität, Datensensibilität, Lebensdauer |
| FA-03 | Der Skill MUSS das Projekt in eine von drei Risikostufen (Tier 1/2/3) klassifizieren und diese explizit benennen |
| FA-04 | Der Skill MUSS das verstandene Projekt in einfacher Sprache zurückspiegeln und vom Nutzer bestätigen lassen, bevor gebaut wird |
| FA-05 | Der Skill MUSS bei Tier 3 vor Build-Start die fünf größten Risiken explizit benennen und Bestätigung einholen |

### Phase 2 – Build

| ID | Anforderung |
|---|---|
| FA-06 | Der Skill MUSS während des Builds Inline-Kommentare zu MVP-Layer und Iceberg-Layer einfügen |
| FA-07 | Der Skill MUSS alle getroffenen Annahmen in einem Annahmen-Log protokollieren |
| FA-08 | Der Skill MUSS die nicht-verhandelbaren Mindeststandards (siehe Audit-Domäne A) automatisch durchsetzen |
| FA-09 | Der Skill MUSS Managed Services gegenüber Custom-Infrastruktur bevorzugen und dies begründen |
| FA-10 | Der Skill MUSS bei langen Build-Sessions (> 3 Stunden) eine Müdigkeitswarnung ausgeben |

### Phase 3 – Post-Build

| ID | Anforderung |
|---|---|
| FA-11 | Der Skill MUSS einen strukturierten Iceberg-Report mit drei Kategorien produzieren: Erledigt / Bewusst aufgeschoben / Muss vor Launch behoben werden |
| FA-12 | Der Skill MUSS bei Tier 2 und 3 ein standardisiertes Review-Briefing für Cross-AI-Review erzeugen |
| FA-13 | Der Skill MUSS bei Tier 2 und 3 eine 24-Stunden-Cool-Down-Phase vor Go-Live empfehlen |
| FA-14 | Der Skill MUSS bei Tier 3 die Empfehlung zu einem bezahlten externen Code-Audit ausgeben, inkl. Anbieter-Vorschläge und Preisspannen |
| FA-15 | Der Skill MUSS eine Kostenprojektion für 1.000 / 10.000 / 100.000 Nutzer mitliefern |
| FA-16 | Der Skill MUSS einen Sunset-Plan und einen Bus-Faktor-Plan für jedes Projekt erzwingen |
| FA-17 | Der Skill MUSS die Mindest-Dokumentation (siehe Abschnitt 12) automatisch generieren |

### Phase 2.5 – Hardening (neu in v0.2)

| ID | Anforderung |
|---|---|
| FA-20 | Der Skill MUSS nach jedem Tier-2- und Tier-3-Build automatische Sicherheitstools laufen lassen oder Befehle ausgeben (Dependency-Audit, Secrets-Scan, statische Analyse) |
| FA-21 | Der Skill MUSS Tool-Outputs in deutschen Klartext mit drei Prioritäten (🚨 / ⚠️ / 💡) übersetzen und in `SECURITY-AUDIT.md` ablegen |
| FA-22 | Der Skill MUSS bei deployten Tools die Online-Tools (Mozilla Observatory, SSL Labs, securityheaders.com) als Pflicht-Schritt benennen |

### Phase 3.2 – Code-Walkthrough (neu in v0.2)

| ID | Anforderung |
|---|---|
| FA-23 | Der Skill MUSS ab Tier 2 einen schriftlichen Walkthrough des kritischsten User-Pfads erzwingen (12 Stress-Fragen pro Schritt, dokumentiert in `WALKTHROUGH.md`) |
| FA-24 | Bei Tier 3 MUSS der Walkthrough mindestens zwei kritische Pfade abdecken, davon einen mit Geld- oder Daten-Exfiltrations-Risiko |

### Phase 1.4 / 2.7 – Lehrgeschichten (neu in v0.2)

| ID | Anforderung |
|---|---|
| FA-25 | Bei Tier 3 (Phase 1.4) MUSS der Skill zwei bis drei passende Lehrgeschichten aus `references/incident-stories.md` einblenden, basierend auf Stack / Datentyp / Architektur |
| FA-26 | Während Phase 2 SOLL der Skill bei auftauchenden Risiko-Patterns (Webhook, Upload, Auth, LLM-Call) die passende Story als 8-Zeilen-Block einblenden |

### Phase 1.5 / 3.4 – Schärferer Pause-Trigger (neu in v0.2)

| ID | Anforderung |
|---|---|
| FA-27 | Der Pause-Trigger MUSS bei Tier 3 fünf konkrete Schritte mit Artefakten erfordern (statt nur Zeit-Wartezeit) |
| FA-28 | Bei Tier 3 MUSS der Skill am Ende der Pause-Phase die explizite Schluss-Frage stellen: "Bist du bereit, dein Privatvermögen für diesen Launch zu garantieren?" |

### Senior-Modus (neu in v0.2)

| ID | Anforderung |
|---|---|
| FA-29 | Der Skill MUSS in den Phasen 2.5, 3.2 und 3.3 automatisch den Senior-Modus-Prompt aus `references/senior-mode-prompts.md` voranstellen |
| FA-30 | Der Senior-Modus MUSS aktiviert sein, bevor automatische Tool-Outputs interpretiert werden |

### Phase 4 – Betrieb (lebendige Tools)

| ID | Anforderung |
|---|---|
| FA-18 | Der Skill MUSS eine wöchentliche 30-Minuten-Selbst-Check-Erinnerung für aktive Tools vorschlagen |
| FA-19 | Der Skill MUSS quartalsweise eine Re-Audit-Erinnerung auslösen (via GitHub Issue, Kalender-Eintrag oder vergleichbar) |
| FA-31 | Nach 30 Tagen Live-Betrieb SOLL der Skill einen erneuten Walkthrough mit echten Production-Logs als Input vorschlagen |

---

## 6. Nicht-funktionale Anforderungen

| ID | Anforderung | Messgröße |
|---|---|---|
| NFA-01 | Trigger-Genauigkeit | > 95 % bei einem Test-Set von mindestens 20 unterschiedlichen Bau-Anfragen |
| NFA-02 | Klassifizierungs-Konsistenz | Identische Anfrage = identische Tier-Einstufung in 95 % der Fälle |
| NFA-03 | Sprachliche Verständlichkeit | Outputs müssen ohne Tech-Studium verstanden werden, validiert durch Lesetest mit Nicht-Technikern |
| NFA-04 | Ressourcen-Effizienz | Reference-Dateien werden on-demand geladen, nicht permanent im Kontext |
| NFA-05 | Mehrsprachigkeit | Master-Sprache Deutsch, ab v0.2 zusätzlich Englisch, Architektur sprach-erweiterbar |
| NFA-06 | Modularität | Einzelne Reference-Dateien und Branchenprofile austauschbar ohne Eingriff in den Skill-Kern |
| NFA-07 | Reaktionszeit auf Issues | Best-effort-Antwort innerhalb 7 Tagen (im Repo dokumentiert) |
| NFA-08 | Versionierung | Semantic Versioning, Changelog bei jedem Release |
| NFA-09 | Offenheit | Skill und alle Profile vollständig im öffentlichen Repo, keine geheimen Bestandteile |
| NFA-10 | Abhängigkeitsfreiheit | Skill funktioniert ohne kostenpflichtige Drittanbieter-Verträge (Empfehlungen sind freiwillig) |

---

## 7. Risiko-Klassifizierung (3-Tier-Modell)

| Tier | Bezeichnung | Kriterien | Behandlung |
|---|---|---|---|
| 1 | Sandbox | Intern, < 10 Nutzer, keine personenbezogenen Daten, < 6 Monate Lebensdauer, kein Geld | Minimaler Iceberg, schnelle Builds erlaubt, Cross-AI-Review optional |
| 2 | Operational | Echte Nutzer, echte Daten, echte Konsequenzen bei Ausfall, Lebensdauer > 6 Monate | Vollständige Iceberg-Prüfung, Cross-AI-Review verpflichtend, Cool-Down-Phase verpflichtend |
| 3 | Critical | Geld-Transaktionen, Gesundheits-/Patientendaten, > 50 gleichzeitige Nutzer realistisch, geschäftskritisch | Vollständiger Iceberg + Pause-Trigger + Pflicht-Empfehlung externer Audit + verlängerte Cool-Down (mind. 7 Tage) |

**Klassifizierungs-Logik:** Wenn auch nur ein einziges Tier-3-Kriterium zutrifft, wird das gesamte Projekt als Tier 3 behandelt. Im Zweifel höher einstufen, nicht niedriger.

---

## 8. Audit-Domänen (Iceberg-Themen)

Der Skill prüft systematisch in sieben Domänen.

### Domäne A – Sicherheit

- Authentifizierung über etablierte Anbieter (Auth0, Clerk, Supabase Auth, Firebase Auth) – kein Eigenbau
- Secrets-Management über Environment Variables, niemals hardcoded
- Eingabevalidierung für jeden User-Input (jeder Input ist feindlich bis zum Beweis des Gegenteils)
- HTTPS/SSL durchgängig, kein Diskussionspunkt
- Rate Limiting gegen Missbrauch und Bot-Traffic
- Schutz vor SQL-Injection und XSS als Standard-Check
- Sichere Default-Konfigurationen (z. B. Cookies httpOnly, secure, sameSite)

### Domäne B – Datenschutz & Compliance

- DSGVO-Basics: Datenschutzerklärung, Cookie-Banner, Auftragsverarbeitungsverträge mit allen Drittanbietern
- Standardmäßig EU-Hosting bevorzugen (Vercel EU, Hetzner, Supabase EU-Region etc.)
- Datenkategorien-Flagging: bei jedem Datenfluss prüfen, ob besondere Kategorien (Art. 9 DSGVO) berührt sind
- Löschkonzepte: automatische Löschung nach Aufbewahrungsfrist
- Datenflussdokumentation: welche Daten gehen wohin, an welchen Drittanbieter
- DSGVO-Self-Assessment-Checkliste als Pflichtbestandteil bei Tier 2 und 3

### Domäne C – Skalierung & Performance

- Caching-Strategie für teure Operationen
- Datenbank-Indizierung ab Tabellengrößen über 10.000 Einträgen
- Load-Balancing-Notwendigkeit ab > 50 gleichzeitigen Nutzern prüfen
- Asynchrone Verarbeitung (Queues) bei länger laufenden Tasks
- CDN für statische Assets

### Domäne D – Verlässlichkeit & Betrieb

- Backups: automatisiert, getestet, mindestens wöchentlich, Restore mindestens einmal probiert
- Monitoring: Sentry, Logtail oder Äquivalent für Error-Tracking
- Strukturiertes Logging ohne sensible Daten
- Health-Checks
- Rollback-Fähigkeit (Versionierung, rückwärts ausführbare DB-Migrations)

### Domäne E – Code-Qualität

- Tests für kritische User-Pfade
- Fehlerbehandlung: jeder externe Call ist gekapselt
- README mit Setup, Deployment, Troubleshooting
- Versionierung mit Git, Semantic Versioning

### Domäne F – Wirtschaftlichkeit

- Kostenkontrolle: API-Limits gesetzt, keine offenen Kostenfallen
- Skalierungs-Kostenprojektion (siehe FA-15)
- Vendor-Lock-in-Bewertung: wie schwer wäre ein Anbieter-Wechsel?

### Domäne G – Bus-Faktor (Solo-spezifisch)

- Liste aller Single-Points-of-Failure (Konten, API-Keys, Domains, die an einer Person hängen)
- Notfall-Übergabe-Dokument für Vertrauensperson
- Zugangsdaten-Vererbung (z. B. via Passwort-Manager mit Notfallzugang)
- Schriftliche Anleitung zum sauberen Abschalten

---

## 9. Verständnissicherung

Fünf-Stufen-Modell zur Reduktion blinder Flecken:

| Stufe | Mechanismus | Wirkung |
|---|---|---|
| 1 | Pre-Build-Briefing (4 Klassifizierungsfragen) | Eliminiert ungeprüfte Annahmen über Skala und Risiko |
| 2 | Plain-Language-Spiegel | Stellt sicher, dass der Skill den Auftrag richtig verstanden hat |
| 3 | Tier-Visualisierung | Macht das Risikoniveau dem Solo-Builder unmittelbar bewusst |
| 4 | Annahmen-Log | Macht implizite Entscheidungen explizit korrigierbar |
| 5 | Cool-Down-Phase | Frischer Blick vor Go-Live deckt Müdigkeitsfehler auf |

---

## 10. Cross-AI-Review-Mechanismus

Im Solo-Setup ist Cross-AI-Review der einzige strukturelle Vier-Augen-Mechanismus.

### Pflicht-Status

- Tier 1: empfohlen
- Tier 2: verpflichtend
- Tier 3: verpflichtend, plus zusätzlich Empfehlung externer Human-Audit

### Standardisiertes Review-Briefing

Der Skill erzeugt ein Briefing mit folgender Struktur:

1. Projekt-Kontext (Tier, Nutzerzahl, Datentyp)
2. Funktionsbeschreibung
3. Liste der getroffenen Annahmen
4. Liste der adressierten und aufgeschobenen Iceberg-Aspekte
5. Konkrete Review-Aufträge:
   - Sicherheitslücken-Suche
   - DSGVO-Konformitäts-Prüfung
   - Last-Verhalten bei 10x Skala
   - Edge Cases
6. Erwartetes Output-Format (Findings priorisiert: Kritisch / Wichtig / Nice-to-have)

### Multi-Tool-Tauglichkeit

Der Skill liefert das Briefing mit vorbereiteten Varianten für mindestens:
- Codex / GPT-Familie
- Gemini
- Cursor
- Aider
- Eine zweite Claude-Instanz

### Adversarial-Review-Modus

Zusätzlich zum neutralen Review-Briefing liefert der Skill ein "Greife dieses System an"-Briefing für Tier 3, das die Review-KI in eine Pen-Tester-Rolle versetzt.

### Empfehlung

Das Review-KI sollte ein anderes Modell sein als das Build-KI. Verschiedene Modelle haben verschiedene blinde Flecken.

---

## 11. Review-Zyklen

| Ebene | Frequenz | Trigger | Inhalt |
|---|---|---|---|
| Mikro | Pro Projekt | Automatisch nach Build | Iceberg-Report, Cross-AI-Review |
| Meso | Quartalsweise | Automatischer GitHub Issue / Kalender-Eintrag | Trigger-Treffer-Quote, Tier-Klassifizierungs-Fehler, neue Themen, Tool-Aktualität |
| Makro | Jährlich oder bei Großereignis | Jahreswechsel, neue Regulierung, Sicherheitsvorfall in der Branche, neues Major-Release der Build-KI | Strategische Komplettprüfung, ggf. mit bezahltem externen Sparringspartner |

**Verantwortlich:** Der Solo-Builder selbst. Der Skill erzwingt die Reviews durch automatisierte Erinnerungen.

---

## 12. Dokumentationspflichten

Für jedes mit dem Skill gebaute Projekt erzeugt der Skill verpflichtend:

- `README.md` mit Tier-Einstufung, Verwendungszweck, Datenflüssen, Setup-Anleitung
- `ICEBERG-REPORT.md` mit dem letzten Audit-Zustand
- `THIRD-PARTY-SERVICES.md` mit Liste aller Drittanbieter (für Auftragsverarbeitungsverträge)
- `BUS-FACTOR-PLAN.md` mit Notfall-Übergabe-Anleitung
- `SUNSET-PLAN.md` mit Anleitung zum sauberen Abschalten in der Zukunft
- `MAINTAINER.md` mit aktiver Kontaktperson

**Future-Self-Tauglichkeit:** Die Dokumentation ist so geschrieben, dass der Builder selbst in 12 Monaten noch durchblickt – und potenziell ein Käufer das Projekt ohne den Builder weiterführen kann.

Kein Build gilt als "fertig", solange diese Dokumente fehlen. Der Skill blockiert die Fertigstellung sonst.

---

## 13. Open-Source-Strategie

### Repo-Struktur

```
iceberg-aware-builder/
├── README.md
├── REQUIREMENTS.md
├── LICENSE (MIT)
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CHANGELOG.md
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
├── skill/
│   └── SKILL.md
├── references/
│   ├── classification-questions.md
│   ├── production-checklist.md
│   ├── managed-services-recommendations.md
│   ├── cross-ai-review-templates.md
│   └── dsgvo-self-assessment.md
├── profiles/
│   ├── default.yaml
│   ├── medical.yaml
│   ├── ecommerce.yaml
│   ├── saas.yaml
│   ├── education.yaml
│   └── README.md
├── examples/
│   ├── tier-1-internal-tool/
│   ├── tier-2-customer-app/
│   └── tier-3-payment-flow/
├── docs/
│   ├── quickstart.md
│   ├── configuration.md
│   └── faq.md
└── tests/
    └── trigger-tests.md
```

### Lizenzierung

- MIT License für maximale Verbreitung und kommerzielle Nutzbarkeit
- Klare Namensnennung des Projekts in Forks erwünscht, nicht erzwungen

### Community-Mechanismen

- Issue-Templates für Bug-Reports, Feature-Requests, neue Branchenprofile
- Pull-Request-Template mit Review-Checkliste
- GitHub Discussions für Erfahrungsaustausch
- Klare Roadmap im Repo
- Showcase-Sektion für Tools, die mit dem Skill gebaut wurden (mit Permission)

### Maintainer-Pflichten

- Best-effort-Antwort auf Issues innerhalb 7 Tagen
- Quartalsweise Releases (mind. ein Patch- oder Minor-Release pro Quartal, sonst wirkt das Repo tot)
- Transparente Versionierung mit Release-Notes
- Aktive Begleitung der Discussions

### Tracking

Forks, Stars, Issues, Discussions als einziger Pulse-Check für Adoption – ohne Tracking-Tools, ohne Telemetrie im Skill selbst.

---

## 14. Eskalation & Pause-Trigger

### Cross-AI-Review als ersetzender Mechanismus für fehlendes Team

Siehe Abschnitt 10.

### Externe Pay-per-Use-Services als ersetzender Mechanismus für fehlende Inhouse-Expertise

| Bedarf | Empfohlene Lösung | Realistische Preisspanne |
|---|---|---|
| Senior-Dev-Code-Audit | Codementor, Toptal, lokale Freelance-Netzwerke, Upwork | 200–500 € einmalig pro Tier-3-Projekt |
| Externer DSB-Stundeneinsatz | Lokale DSB-Anbieter, ggf. virtuell | 80–150 € / Stunde |
| Sicherheits-Audit | Spezialisierte Pentester | 1.000–3.000 € pro Audit |

Der Skill liefert eine kuratierte, regelmäßig aktualisierte Liste von Anbietern und vermerkt explizit: keine Affiliate-Links, keine versteckten Empfehlungen.

### Selbst-Reflexion als ersetzender Mechanismus für fehlende Geschäftsführung

Jährliches schriftliches Risiko-Statement durch den Solo-Builder an sich selbst, durch den Skill strukturiert und vorlagengestützt.

### Pause-Trigger als letzte Reißleine

Wenn der Skill bei einem Tier-3-Projekt zu hohe Risiken erkennt, verweigert er den weiteren Build und zwingt zu einer expliziten Pause-Entscheidung. Der Solo-Builder kann den Pause-Trigger nur durch bewusste Bestätigung mit Begründung umgehen, die im Annahmen-Log dokumentiert wird.

---

## 15. Solo-Builder-Spezifika

| Aspekt | Mechanismus |
|---|---|
| Bus-Faktor-1-Bewusstsein | Eigene Audit-Domäne G, Pflicht-Dokument BUS-FACTOR-PLAN.md |
| Cool-Down-Phasen | Verpflichtend für Tier 2 und 3 vor Go-Live |
| Energie-Management | Müdigkeitswarnung bei Build-Sessions > 3 Stunden |
| Wöchentlicher 30-Minuten-Selbst-Check | Automatische Erinnerung für aktive Tools |
| Single-Point-of-Failure-Liste | Pflichtbestandteil pro Projekt |
| Verkaufsfähigkeit | Doku so geschrieben, dass Projekt potenziell übergeben werden kann |
| Mentale Externalisierung | Annahmen-Log macht implizite Entscheidungen sichtbar |

---

## 16. Konfigurations-Layer

Zentrales Konfigurationsfile pro Nutzer: `iceberg.config.yaml`

### Beispielstruktur

```yaml
# Iceberg-Aware Builder Configuration
# Liegt im Home-Verzeichnis des Builders oder pro Projekt im Root

profile: default                    # default | medical | ecommerce | saas | education | custom
language: de                        # de | en
region: eu                          # eu | us | global
hosting_preference: eu_only         # eu_only | eu_preferred | any

risk_tolerance: balanced            # conservative | balanced | experimental

managed_services_preference:
  hosting: vercel                   # vercel | netlify | cloudflare | self-hosted
  database: supabase                # supabase | firebase | planetscale | self-hosted
  auth: clerk                       # clerk | auth0 | supabase | self-hosted
  payments: stripe
  monitoring: sentry

brand:                              # optional, leer lassen für markenneutrale Outputs
  name: ""
  primary_color: ""
  tonality: ""

review:
  cross_ai_review_required_from_tier: 2
  cool_down_hours_tier_2: 24
  cool_down_hours_tier_3: 168
  external_audit_required_from_tier: 3

reminders:
  weekly_self_check: true
  quarterly_review: true
  annual_review: true
```

### Anpassbarkeit

- Jeder Wert ist überschreibbar
- Branchenprofile sind YAML-Dateien, die die config überlagern
- Community kann eigene Profile per Pull Request beisteuern

---

## 17. Vertrauensaufbau & Disclaimer

Damit andere Solo-Builder dem Skill vertrauen können, muss er folgende Eigenschaften erfüllen:

- Transparente Quellen für jede Empfehlung (warum gerade dieser Service?)
- Keine Affiliate-Links, keine versteckten Sponsoring-Empfehlungen
- Klarer Disclaimer in der README: "Dieser Skill ersetzt keine Rechts-, Sicherheits- oder Steuerberatung"
- Klarer Disclaimer: "Trotz aller Sorgfalt verbleibt das Restrisiko beim Builder"
- Optional: TÜV-ähnlicher externer Review des Skills selbst, sobald Verbreitung dies rechtfertigt
- Vollständig öffentlicher Source-Code, kein verschlüsselter oder kompilierter Anteil

---

## 18. Out-of-Scope

Was der Skill explizit NICHT leistet:

- Ersatz für Rechtsberatung, Steuerberatung oder Datenschutzberatung
- Ersatz für Pen-Testing oder professionelle Sicherheits-Audits
- Garantie der Produktionsreife – Verantwortung verbleibt beim Builder
- Automatische Code-Reparatur (der Skill erkennt Lücken, schlägt Fixes vor, der Builder entscheidet)
- Hosting-, Deploy- oder Infrastruktur-Management
- Zertifizierung nach DSGVO, ISO 27001, SOC 2 etc.
- Übersetzung in andere Sprachen als Deutsch und Englisch (in v1, weitere Sprachen via Community)

---

## 19. Acceptance Criteria

Der Skill gilt als release-fähig (v1.0.0), wenn folgende Kriterien erfüllt sind:

| ID | Kriterium |
|---|---|
| AC-01 | Trigger-Test bestanden: 19 von 20 verschiedenen Bau-Anfragen lösen den Skill korrekt aus |
| AC-02 | Klassifizierungs-Test bestanden: identische Anfragen führen in 95 % zur gleichen Tier-Einstufung |
| AC-03 | Iceberg-Report wird in jedem Build automatisch erzeugt |
| AC-04 | Cross-AI-Review-Briefing ist für mindestens drei Ziel-KIs vorhanden |
| AC-05 | Mindest-Dokumentation wird automatisch erzeugt |
| AC-06 | Konfigurations-Layer funktioniert für mindestens drei Branchenprofile |
| AC-07 | Repo-Struktur vollständig vorhanden inkl. Lizenz, Contribution-Guide, Security Policy |
| AC-08 | README enthält 5-Minuten-Quickstart |
| AC-09 | Mindestens drei Beispiel-Builds pro Tier dokumentiert |
| AC-10 | Lesetest mit Nicht-Technikern bestanden (Outputs verständlich) |
| AC-11 | Phase 2.5 läuft mindestens drei Tools für mind. drei Stacks (Node, Python, Container) sauber durch |
| AC-12 | Walkthrough produziert eine `WALKTHROUGH.md` mit allen 12 Stress-Fragen pro Schritt |
| AC-13 | Lehrgeschichten-Auswahl trifft den Kontext (Stack/Daten-Typ) in mindestens 80% der Test-Builds |
| AC-14 | Pause-Trigger-Schritte produzieren alle 5 Artefakte (REVIEW-ADVERSARIAL, WALKTHROUGH, SECURITY-AUDIT, BUS-FACTOR/SUNSET, Risiko-Statement) |
| AC-15 | Senior-Modus zeigt messbare Unterschiede im Antwortverhalten (Kürze, "Ich weiß nicht", priorisierte Findings) |

---

## 20. Roadmap

### v0.1 (MVP)
- Skill-Kern mit 3-Phasen-Logik
- Default-Profil
- Deutsche Sprache
- Cross-AI-Review-Briefing für Codex und Gemini

### v0.2 (aktuell)
- **Phase 2.5 — Automatische Sicherheits-Tools** (`references/automated-security-tools.md`)
- **Code-Walkthrough** mit 12 Stress-Fragen pro kritischem Pfad (`references/code-walkthrough.md`)
- **Lehrgeschichten** echter Solo-Builder-Vorfälle (`references/incident-stories.md`)
- **Schärferer Pause-Trigger** mit 5 Schritten + Schluss-Frage (`references/pause-trigger-checklist.md`)
- **Senior-Modus** für die Build-KI (`references/senior-mode-prompts.md`)
- Zusätzliche Pflicht-Dokumente: `SECURITY-AUDIT.md`, `WALKTHROUGH.md`

### v0.3
- Englische Sprachversion
- Drei Branchenprofile (Medical, E-Commerce, SaaS)
- Vollständige Beispiel-Builds pro Tier (statt Skizzen)
- Erweiterte DSGVO-Self-Assessment-Checkliste
- Erste Community-Profile aufgenommen
- Discussions-Bereich aktiviert

### v1.0
- Acceptance Criteria vollständig erfüllt
- Erste externe Reviews und Showcase-Builds
- Stabile API für Profile

### Spätere Versionen (>v1)
- Weitere Sprachen
- Branchenprofile für Legal, Finance, Education
- Integration mit weiteren Build-KIs
- Optionaler TÜV-ähnlicher externer Review des Skills

---

## 21. Glossar

| Begriff | Bedeutung |
|---|---|
| Build-KI | Die KI, mit der primär gebaut wird (z. B. Claude Code, Cursor) |
| Review-KI | Eine zweite KI, die den Build prüft (z. B. Codex, Gemini) |
| Iceberg-Layer | Alle Produktionsthemen unter der Wasseroberfläche |
| MVP-Layer | Sichtbare Funktionalität, was der Endnutzer wahrnimmt |
| Tier | Risikoklasse eines Projekts (1 / 2 / 3) |
| Solo-Builder | Einzelperson, die eigenständig mit KI Software baut |
| Bus-Faktor | Anzahl Personen, deren Ausfall ein Projekt zum Erliegen brächte (Solo = 1) |
| Cool-Down-Phase | Wartezeit zwischen Build-Fertigstellung und Go-Live |
| Pause-Trigger | Mechanismus, der einen Build bei zu hohem Risiko aktiv stoppt |
| Cross-AI-Review | Code-Review durch eine andere KI als die Build-KI |
| Audit-Domäne | Strukturierter Themenbereich der Iceberg-Prüfung |
| Branchenprofil | YAML-Konfiguration für branchenspezifische Defaults |

---

## 22. Beitrag & Lizenz

### Lizenz

MIT License (siehe `LICENSE`-Datei im Repo).

### Beitrag

Alle sind eingeladen, beizutragen. Anleitung in `CONTRIBUTING.md`. Besonders willkommen sind:

- Neue Branchenprofile
- Übersetzungen
- Beispiel-Builds für die Showcase-Sektion
- Verbesserungen der Audit-Domänen
- Neue Cross-AI-Review-Templates

### Sicherheitslücken im Skill selbst

Bitte vertraulich an die in `SECURITY.md` genannte Adresse melden, nicht öffentlich als Issue.

---

*Ende der Anforderungsspezifikation v1.0.0*
