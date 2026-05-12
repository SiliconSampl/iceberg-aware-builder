# Iceberg-Aware Builder

> Ein Claude-Code-Skill, der Solo-Builder vor unsichtbaren Produktionsrisiken schützt.
> **v0.2 — fünf Awareness-Hebel, die zusammen 90–95% Iceberg-Abdeckung erreichen.**

[![Version](https://img.shields.io/badge/Version-0.2.0-blue.svg)](CHANGELOG.md)
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-green.svg)](LICENSE)
[![Status: aktiv](https://img.shields.io/badge/Status-aktiv-brightgreen.svg)](#roadmap)
[![Sprache: DE](https://img.shields.io/badge/Sprache-DE-blue.svg)](#sprachen)
[![Beiträge willkommen](https://img.shields.io/badge/Beiträge-willkommen-brightgreen.svg)](CONTRIBUTING.md)

---

## Worum geht's

Vibe Coding mit KI senkt die Hürde, Software zu bauen. Aber jede App hat zwei Seiten:

```
                    SICHTBAR (was die KI gerne baut)
        ┌─────────────────────────────────┐
        │  UI · Happy Path · Demo-Logik   │
        ├─────────────────────────────────┤
        │                                 │
        │   Auth · Backups · DSGVO        │
        │   Rate Limiting · Logging       │
        │   Skalierung · Monitoring       │
        │   Verschlüsselung · Caching     │
        │   Notfall-Plan · Sunset · ...   │
        │                                 │
        └─────────────────────────────────┘
              UNSICHTBAR (Produktionsrealität)
```

Die untere Hälfte wird gerne ignoriert – bis echte Nutzer, echte Daten oder echtes Geld im Spiel sind. Dieser Skill macht den Unterbau sichtbar und behandelbar.

## Für wen

Solo-Builder ohne Entwicklerteam, ohne QA, ohne Code-Review-Kollegen. Menschen, die mit Claude Code, Cursor, Aider, Lovable, Bolt oder v0 alleine bauen und die Verantwortung für das Ergebnis selbst tragen.

## Was der Skill tut (v0.2)

Bei jedem Bau-Auftrag in Claude Code triggert der Skill automatisch eine **3+1-Phasen-Logik**:

1. **Phase 1 — Vor dem Build:** Klassifizierung in Tier 1 / 2 / 3 nach Nutzerzahl, Datensensibilität, Kritikalität und Lebensdauer.
2. **Phase 2 — Während des Builds:** Inline-Kommentare, Annahmen-Log, automatische Mindeststandards, Müdigkeitswarnung, kontextspezifische **Lehrgeschichten** aus echten Vorfällen.
3. **Phase 2.5 — Hardening (neu):** Automatische Sicherheits-Tools (`npm audit`, `pip-audit`, `trufflehog`, `semgrep`, Mozilla Observatory, SSL Labs etc.) — mit deutscher Klartext-Übersetzung.
4. **Phase 3 — Nach dem Build:** Strukturierter **Code-Walkthrough** des kritischsten User-Pfads, Cross-AI-Review-Briefing, Pflicht-Dokumentation, Cool-Down mit **5 konkreten Pause-Trigger-Schritten**.

Bei Tier 3 verweigert der Skill den Weiterbau, wenn er zu hohe Risiken erkennt – als letzte Reißleine für Solo-Builder. Die Schluss-Frage des Pause-Triggers lautet bewusst unangenehm: *"Bist du bereit, dein Privatvermögen für diesen Launch zu garantieren?"*

## Die fünf Hebel in v0.2

| Hebel | Awareness-Gewinn | Wo im Skill | Reference |
|---|---|---|---|
| **Automatische Sicherheits-Tools** | 8–10% | Phase 2.5 | [automated-security-tools.md](references/automated-security-tools.md) |
| **Code-Walkthrough** | 6–8% | Phase 3.2 | [code-walkthrough.md](references/code-walkthrough.md) |
| **Echte Lehrgeschichten** | 4–6% | Phasen 1.4 / 2.7 | [incident-stories.md](references/incident-stories.md) |
| **Schärferer Pause-Trigger** | 3–5% | Phasen 1.5 / 3.4 | [pause-trigger-checklist.md](references/pause-trigger-checklist.md) |
| **Senior-Modus für die KI** | 2–4% | Phasen 2.5 / 3.2 / 3.3 | [senior-mode-prompts.md](references/senior-mode-prompts.md) |
| **Summe** | **23–33%** | — | — |

## 5-Minuten-Quickstart

### Voraussetzungen

- Claude Code installiert (oder eine kompatible KI-Build-Umgebung)
- Optional: zweite KI für Cross-Review (Codex, Gemini, Cursor, Aider, oder eine zweite Claude-Instanz)
- Optional, aber empfohlen: `npm`, `pip` o.ä. installiert, damit Phase-2.5-Tools laufen können

### Installation

```bash
# Repo klonen
git clone https://github.com/SiliconSampl/iceberg-aware-builder.git
cd iceberg-aware-builder

# Skill nach Claude Code kopieren
mkdir -p ~/.claude/skills/iceberg-aware-builder
cp -r skill/* ~/.claude/skills/iceberg-aware-builder/
cp -r references ~/.claude/skills/iceberg-aware-builder/references

# Konfiguration anlegen (optional)
cp profiles/default.yaml ~/.iceberg.config.yaml
```

### Erster Test

Öffne Claude Code und sage zum Beispiel:

> "Bau mir ein kleines Tool, das eingehende Kontaktanfragen in einer Datenbank speichert und mir per E-Mail benachrichtigt."

Der Skill sollte automatisch laden, vier Klassifizierungsfragen stellen und das Projekt einer Tier-Stufe zuordnen, bevor Code geschrieben wird.

Detaillierte Anleitung: [docs/quickstart.md](docs/quickstart.md).

## Beispiele

| Beispiel | Tier | Beschreibung |
|---|---|---|
| [Internal Notes Tool](examples/tier-1-internal-tool/) | 1 | Internes Tool für eine Person, keine sensiblen Daten |
| [Customer Onboarding App](examples/tier-2-customer-app/) | 2 | Echte Kunden, echte Daten, geschäftsrelevant |
| [Payment Flow](examples/tier-3-payment-flow/) | 3 | Geld-Transaktionen, geschäftskritisch |

> Die Beispiele sind aktuell als Skizzen vorhanden — vollständige Builds folgen in v0.3.

## Sprachen

- 🇩🇪 Deutsch (Master, ab v0.1)
- 🇬🇧 Englisch (geplant ab v0.3)
- Weitere Sprachen via Community-Beiträge

## Konfiguration

Anpassbar über `iceberg.config.yaml` (Home-Verzeichnis oder Projekt-Root):

- Branchenprofil aktivieren (medical, ecommerce, saas, education, custom)
- Region und Hosting-Präferenz (eu_only, eu_preferred, any)
- Bevorzugte Managed Services
- Risikotoleranz (conservative, balanced, experimental)
- Sprache der Outputs
- v0.2-spezifisch: Phase 2.5 ein/aus, Senior-Modus ein/aus, Pause-Trigger-Schritte als Pflicht

Details: [docs/configuration.md](docs/configuration.md).

## Was der Skill NICHT leistet

Damit hier kein Missverständnis aufkommt:

- Kein Ersatz für Rechts-, Steuer- oder Datenschutzberatung
- Kein Ersatz für professionelle Pen-Tests oder Sicherheits-Audits
- Keine Garantie der Produktionsreife – die Verantwortung verbleibt beim Builder
- Keine automatische Code-Reparatur (der Skill erkennt Lücken, schlägt Fixes vor, du entscheidest)
- Keine Zertifizierung nach DSGVO, ISO 27001, SOC 2 oder vergleichbaren Standards
- Kein Ersatz für echten Senior-Entwickler — der Senior-Modus simuliert die Haltung, nicht die Erfahrung

## Roadmap

| Version | Inhalt | Status |
|---|---|---|
| v0.1 | Skill-Kern, 3-Phasen-Logik, Default-Profil, Deutsch | ✅ erledigt |
| v0.2 | Phase 2.5 (Auto-Tools), Walkthrough, Lehrgeschichten, schärferer Pause-Trigger, Senior-Modus | ✅ **aktuelle Version** |
| v0.3 | Englische Sprachversion, drei Branchenprofile (Medical, E-Commerce, SaaS), vollständige Beispiel-Builds | 📋 geplant |
| v1.0 | Alle Acceptance Criteria erfüllt, erste externe Reviews, stabile Profile-API | 📋 geplant |

Vollständige Anforderungsspezifikation: [REQUIREMENTS.md](REQUIREMENTS.md).

## Beitrag

Beiträge sind ausdrücklich willkommen. Besonders:

- Neue **Lehrgeschichten** für `references/incident-stories.md`
- Neue Branchenprofile
- Übersetzungen
- Beispiel-Builds für die Showcase-Sektion
- Verbesserungen der Audit-Domänen
- Neue Cross-AI-Review-Templates
- Neue Tool-Empfehlungen für `references/automated-security-tools.md`

Lies bitte [CONTRIBUTING.md](CONTRIBUTING.md) und [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Sicherheit

Sicherheitslücken im Skill selbst bitte vertraulich melden. Anleitung in [SECURITY.md](SECURITY.md).

## Lizenz

[MIT](LICENSE) – kommerziell und privat frei nutzbar.

## Disclaimer

Dieser Skill wird ohne jede Gewährleistung bereitgestellt. Trotz aller Sorgfalt verbleibt das Restrisiko für jedes gebaute Projekt beim Builder selbst. Der Skill ersetzt keine fachliche Beratung in rechtlichen, steuerlichen, datenschutz- oder sicherheitsbezogenen Fragen.

Die fünf Awareness-Hebel in v0.2 bringen die Iceberg-Abdeckung schätzungsweise auf 90–95%. Die letzten 5–10% bleiben Lücke, weil sie nur durch echte Erfahrung schließbar sind — kein Skill kann ersetzen, dass du einmal einen 3-Uhr-nachts-Anruf wegen eines Live-Vorfalls erlebt hast. Bei Tier 3 bleibt menschlicher Audit Pflicht.
