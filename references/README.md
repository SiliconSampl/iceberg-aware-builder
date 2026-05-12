# References

Reference-Dateien werden vom Skill **on-demand** geladen – nicht permanent im Kontext. So bleibt der Skill-Kern schlank und fokussiert.

## Aktive Reference-Dateien (v0.2)

### Klassifizierung & Build (v0.1-Basis)

| Datei | Zweck | Wann lädt der Skill sie |
|---|---|---|
| `classification-questions.md` | Vertiefte Klassifizierungsfragen für Tier-Einstufung | Wenn der Builder eine Tier-Frage nicht klar beantworten kann |
| `production-checklist.md` | Vollständige Iceberg-Checkliste (alle 7 Domänen detailliert) | Bei jedem Iceberg-Report (Phase 3) |
| `managed-services-recommendations.md` | Aktuelle Service-Empfehlungen mit Begründungen und Alternativen | Wenn der Skill eine konkrete Anbieter-Empfehlung ausspricht |
| `dsgvo-self-assessment.md` | Strukturierte DSGVO-Selbstprüfungs-Checkliste | Wenn personenbezogene Daten erkannt werden |

### Hardening, Walkthrough & Persona (neu in v0.2)

| Datei | Zweck | Wann lädt der Skill sie |
|---|---|---|
| `automated-security-tools.md` | Stack-spezifische Tool-Listen, Online-Tools, CI-Integration | Phase 2.5 (jeder Tier-2-/-3-Build) |
| `code-walkthrough.md` | 12 Stress-Fragen pro kritischem User-Pfad | Phase 3.2 (jeder Tier-2-/-3-Build) |
| `incident-stories.md` | Echte Solo-Builder-Vorfälle als Lehrgeschichten | Phase 1.4 (Tier 3) + Phase 2 (bei Risiko-Patterns) |
| `pause-trigger-checklist.md` | 5 strukturierte Pause-Schritte mit Artefakten + Schluss-Frage | Phase 1.5 / 3.4 bei Pause-Trigger |
| `senior-mode-prompts.md` | 4 Anti-Defaults-Prompts für die Build-KI | Phasen 2.5, 3.2, 3.3 — immer vor kritischen Schritten |

### Audit & Übergabe (v0.1-Basis)

| Datei | Zweck | Wann lädt der Skill sie |
|---|---|---|
| `cross-ai-review-templates.md` | Briefing-Vorlagen für Codex, Gemini, Cursor, Aider, zweite Claude-Instanz | Phase 3 bei Tier 2 oder 3 |
| `external-audit-providers.md` | Kuratierte, neutrale Liste von Audit-Anbietern mit Preisspannen | Tier 3 nach Build-Abschluss |
| `bus-factor-template.md` | Vorlage für BUS-FACTOR-PLAN.md | Phase 3 |
| `sunset-plan-template.md` | Vorlage für SUNSET-PLAN.md | Phase 3 |

## Geplante Reference-Dateien (>v0.2)

- `industry-medical-references.md` — Zusatz-Pflichten für Medical-Profile (v0.3)
- `industry-ecommerce-references.md` — Zusatz-Pflichten für E-Commerce (v0.3)
- `cost-projection-templates.md` — Kostenmodelle für gängige Stacks (v0.3)
- `incident-response-template.md` — Was tun, wenn was kaputt geht (v1.0)

## Konvention

- Jede Reference-Datei beginnt mit einem kurzen "Wann nutze ich das?"-Block.
- Inhalte sind als handlungsleitende Checklisten formuliert, nicht als Lehrtext.
- Quellen werden zitiert, wenn sie regulatorisch oder normativ relevant sind.
- Kein Marketing-Sprech, kein Tech-Jargon ohne Erklärung.
- Reference-Dateien sind **eigenständig nutzbar** — der Skill referenziert sie, aber sie funktionieren auch als alleinstehende Doku.

## Lade-Reihenfolge im Skill

Der Skill lädt Reference-Dateien immer just-in-time, nicht prophylaktisch:

1. **Phase 1:** ggf. `classification-questions.md`, `incident-stories.md` (Tier 3)
2. **Phase 2:** `managed-services-recommendations.md`, `incident-stories.md` (bei Risiko-Patterns)
3. **Phase 2.5:** `automated-security-tools.md`, `senior-mode-prompts.md`
4. **Phase 3:** `production-checklist.md`, `code-walkthrough.md`, `cross-ai-review-templates.md`, `dsgvo-self-assessment.md`, `bus-factor-template.md`, `sunset-plan-template.md`
5. **Pause-Trigger:** `pause-trigger-checklist.md`, `external-audit-providers.md` (Tier 3)

Damit bleibt der Kontext-Verbrauch je Phase minimal.
