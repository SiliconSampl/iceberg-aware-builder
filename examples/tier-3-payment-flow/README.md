# Beispiel: Payment Flow (Tier 3)

> 🚧 **Status:** Platzhalter. Vollständiger Beispiel-Build folgt in v0.2.

## Skizze des Beispiels

**Anfrage:** "Bau mir eine Payment-Flow-Integration mit Stripe für mein digitales Produkt."

**Tier-Klassifizierung:** 3 (Critical)
- Nutzer: zahlende Kunden
- Datensensibilität: Zahlungsdaten (auch wenn via Stripe extern verarbeitet)
- Kritikalität: hoch (Ausfall = direkter finanzieller Schaden)
- Lebensdauer: > 24 Monate

**Was im finalen Beispiel enthalten sein wird:**

- Originale Anfrage und Klassifizierungs-Dialog
- Pflicht-Bestätigung der fünf Top-Risiken vor Build
- Generierter Code (anonymisiert)
- ICEBERG-REPORT.md mit vollständiger Domänen-Abdeckung
- DSGVO-Self-Assessment komplett
- Adversarial-Review-Briefing und Beispiel-Findings
- Empfehlung externer Audit mit konkreten Anbieter-Vorschlägen und Preisen
- 7-Tage-Cool-Down-Phase-Doku
- Pause-Trigger-Beispiel (wann der Skill den Build verweigert hat und warum)
- THIRD-PARTY-SERVICES.md inkl. PCI-DSS-Hinweisen
- BUS-FACTOR-PLAN.md mit Notfall-Übergabe-Detail
- SUNSET-PLAN.md mit Rückerstattungs-Szenarien
- Reflexion: was Tier 3 strukturell anders macht
