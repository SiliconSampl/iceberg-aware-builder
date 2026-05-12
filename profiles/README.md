# Branchenprofile

Profile überlagern das Default-Verhalten des Skills mit branchenspezifischen Annahmen, Compliance-Anforderungen und bevorzugten Tools.

## Verfügbare Profile (geplant)

| Datei | Branche | Status |
|---|---|---|
| `default.yaml` | Universell, branchenneutral | ✅ verfügbar |
| `medical.yaml` | Healthcare, Medizinprodukte | 🔄 v0.2 |
| `ecommerce.yaml` | Online-Handel, Shops | 🔄 v0.2 |
| `saas.yaml` | SaaS-Produkte, Plattformen | 🔄 v0.2 |
| `education.yaml` | Bildung, Schulen, Lernplattformen | 📋 geplant |
| `legal.yaml` | Recht, Anwalts-Tools | 📋 geplant |
| `finance.yaml` | Finanz, Buchhaltung | 📋 geplant |

## So nutzt du ein Profil

In deiner `iceberg.config.yaml`:

```yaml
profile: medical
```

Der Skill lädt zuerst `default.yaml`, dann `medical.yaml` darüber. Werte aus dem Branchenprofil überschreiben die Defaults. Werte aus deiner persönlichen `iceberg.config.yaml` überschreiben das Branchenprofil.

**Reihenfolge der Priorität (niedrig → hoch):**

1. `default.yaml`
2. Branchenprofil (z.B. `medical.yaml`)
3. Persönliche `iceberg.config.yaml`

## So baust du ein eigenes Profil

### 1. Vorlage kopieren

```bash
cp profiles/default.yaml profiles/<branche>.yaml
```

### 2. Anpassen

Setze nur die Werte, die für deine Branche **abweichend** vom Default sein sollen. Lass alles andere weg – es wird automatisch aus `default.yaml` ergänzt.

Beispiel für ein minimales Medical-Profil:

```yaml
profile: medical
hosting_preference: eu_only
risk_tolerance: conservative

review:
  cross_ai_review_required_from_tier: 1
  external_audit_required_from_tier: 2
  cool_down_hours_tier_2: 72
```

### 3. Begründen

Für jeden abweichenden Wert: kurze Begründung als YAML-Kommentar darüber.

```yaml
hosting_preference: eu_only
# Begründung: Patientendaten unterliegen strengeren Lokalisierungs-Anforderungen.
# Quelle: DSGVO Art. 9, BDSG-neu.
```

### 4. Testen

Probiere das Profil mit mindestens drei Beispiel-Builds aus, bevor du den PR einreichst.

### 5. Pull Request

Nutze das [Profil-Issue-Template](../.github/ISSUE_TEMPLATE/profile_request.md), um die Diskussion zu starten – dann erst den PR.

## Was Profile NICHT sollten

- Hartcodierte Anbieternamen ohne neutrale Alternative
- Affiliate-Links oder versteckte Sponsoring-Empfehlungen
- Annahmen, die nur in einem einzelnen Land oder Unternehmen gelten
- Werbung für eigene Produkte oder Dienstleistungen

Profile, die diese Regeln verletzen, werden mit Begründung abgelehnt.

## Format-Validierung

Geplant ab v0.3: automatische YAML-Validierung über GitHub Actions. Bis dahin: bitte sorgfältig prüfen.

## Feedback zu Profilen

Falls du ein Profil nutzt und es Lücken oder Fehler entdeckst: Issue öffnen mit Label `profile`. Profile leben von Praxis-Feedback.
