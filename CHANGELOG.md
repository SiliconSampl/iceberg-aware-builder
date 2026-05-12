# Changelog

Alle nennenswerten Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format orientiert sich an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), und dieses Projekt folgt [Semantic Versioning](https://semver.org/lang/de/).

## [0.2.0] — 2026-05-12

### Hinzugefügt — Die fünf Awareness-Hebel

Diese Release ist die Antwort auf die Frage "Wie kommen wir von 70% Abdeckung auf 90–95%?". Sie addiert fünf strukturelle Hebel, die zusammen geschätzt 23–33% zusätzliche Awareness produzieren.

- **Phase 2.5 (Hardening) — Automatische Sicherheits-Tools**  
  Der Skill führt nach jedem Build automatische Tools aus (`npm audit`, `pip-audit`, `trufflehog`, `semgrep`, Online-Tools wie Mozilla Observatory, SSL Labs, securityheaders.com) und übersetzt deren Output in priorisierte deutsche Klartext-Empfehlungen.  
  Reference: `references/automated-security-tools.md`.
- **Phase 3.2 (Code-Walkthrough)**  
  Der Skill zwingt zu einem strukturierten Walkthrough des kritischsten User-Pfads mit 12 Stress-Fragen pro Schritt. Pflicht ab Tier 2, mindestens zwei Pfade bei Tier 3.  
  Reference: `references/code-walkthrough.md`.
- **Lehrgeschichten echter Solo-Builder-Vorfälle**  
  11 anonymisierte Stories zu Stripe-Webhooks, IDOR, Backup-Versagen, OpenAI-Kostenfallen, DSGVO-Logs etc. Werden in Phase 1.4 (Tier 3) und in Phase 2 kontextspezifisch eingeblendet.  
  Reference: `references/incident-stories.md`.
- **Pause-Trigger geschärft — 5 strukturierte Schritte mit Artefakten**  
  Statt "7 Tage warten" gibt es jetzt fünf konkrete Schritte (Adversarial-Review, Walkthrough, Auto-Tools, Bus-Factor/Sunset, Risiko-Statement), jeder mit einem Artefakt, das in den Build zurückfließt. Plus die explizite Schluss-Frage bei Tier 3 ("Privatvermögen garantieren?").  
  Reference: `references/pause-trigger-checklist.md`.
- **Senior-Modus für die Build-KI**  
  Vier konkrete Prompts versetzen die KI in eine "müder, leicht zynischer Senior"-Rolle. Wirkt gegen die Default-Hilfsbereitschaft, die "kein Problem" antwortet, wo eines ist.  
  Reference: `references/senior-mode-prompts.md`.

### Geändert

- `skill/SKILL.md` auf v0.2.0 angehoben, Phasen-Struktur erweitert: 1 → 2 → 2.5 → 3 statt nur 1 → 2 → 3.
- Pflicht-Dokumentation um zwei Dateien erweitert: `SECURITY-AUDIT.md` (Phase 2.5) und `WALKTHROUGH.md` (Phase 3.2).
- Cool-Down-Phase: ergänzt um Pflicht-Schritte aus `pause-trigger-checklist.md` — Zeit ist Untergrenze, nicht Endpunkt.
- Tier-3-Schluss-Frage ("Privatvermögen-Garantie") als expliziter Bestandteil des Pause-Triggers.
- `iceberg-report.md`-Template um Risiko-Statement und Verweise auf neue Artefakte erweitert.

### Reference-Dateien (neu)

- `references/automated-security-tools.md` — Stack-spezifische Tool-Listen + Online-Tools + CI-Integration.
- `references/code-walkthrough.md` — 12 Stress-Fragen, Pfad-Auswahl, Template für `WALKTHROUGH.md`.
- `references/incident-stories.md` — 11 anonymisierte Vorfälle, gruppiert nach Kategorie.
- `references/pause-trigger-checklist.md` — 5 Schritte mit Artefakten + Schluss-Frage.
- `references/senior-mode-prompts.md` — 4 konkrete Senior-Personas für verschiedene Phasen.

### Awareness-Bilanz

| Hebel | Geschätzter Gewinn | Aufwand zur Umsetzung |
|---|---|---|
| Automatische Tools | 8–10% | mittel |
| Code-Walkthrough | 6–8% | mittel |
| Lehrgeschichten | 4–6% | hoch (Sammeln + Pflegen) |
| Schärferer Pause-Trigger | 3–5% | niedrig |
| Senior-Modus | 2–4% | niedrig |
| **Summe** | **23–33%** | **14–24 Stunden** |

### Out-of-Scope für diese Version

- Englische Sprachversion (auf v0.3 verschoben)
- Branchenprofile (medical, ecommerce, saas) (auf v0.3 verschoben)
- Beispiel-Builds (Tier 1/2/3) — bleiben Platzhalter, vollständige Builds folgen v0.3
- Adversarial-Review-Modus als separates Reference-File (wird bereits via Senior-Modus + Cross-AI-Templates abgedeckt)

---

## [0.1.0] — Initial Release

### Hinzugefügt

- Initiale Repo-Struktur
- `REQUIREMENTS.md` mit vollständiger Anforderungsspezifikation
- `skill/SKILL.md` (3-Phasen-Logik: Klassifizierung → Build → Audit)
- Default-Branchenprofil (`profiles/default.yaml`)
- Reference-Dateien:
  - `references/classification-questions.md`
  - `references/production-checklist.md` (7 Audit-Domänen)
  - `references/managed-services-recommendations.md`
  - `references/cross-ai-review-templates.md` (4 Briefings: Standard, Adversarial, DSGVO, Performance)
  - `references/dsgvo-self-assessment.md`
  - `references/external-audit-providers.md`
  - `references/bus-factor-template.md`
  - `references/sunset-plan-template.md`
- Repo-Doku: README, LICENSE (MIT), CONTRIBUTING, CODE_OF_CONDUCT, SECURITY
- GitHub-Templates: Issue-Templates (Bug, Feature, Translation, Profile), Pull-Request-Template, FUNDING
- Quickstart, Configuration-Doc, FAQ
- Trigger-Test-Set (20 Anfragen für AC-01)

---

*Frühere Versionen existieren nicht. v0.1.0 war Initial Setup, v0.2.0 fügt die fünf Awareness-Hebel hinzu.*
