# Konfiguration

Diese Datei erklärt jede Option in der `iceberg.config.yaml`. Die Datei kann an zwei Orten liegen:

| Pfad | Geltungsbereich |
|---|---|
| `~/.iceberg.config.yaml` | Global, für alle Projekte des Builders |
| `<projekt>/iceberg.config.yaml` | Nur für dieses Projekt |

Wenn beide existieren, gewinnt die projekt-spezifische.

## Vollständige Beispielkonfiguration

Siehe [profiles/default.yaml](../profiles/default.yaml).

## Optionen im Detail

### `profile`

Welches Branchenprofil aktiv ist. Profile überlagern die Defaults.

| Wert | Bedeutung |
|---|---|
| `default` | Universell, branchenneutral (Default) |
| `medical` | Healthcare, Medizinprodukte (geplant v0.2) |
| `ecommerce` | Online-Handel (geplant v0.2) |
| `saas` | SaaS-Produkte (geplant v0.2) |
| `education` | Bildung (geplant) |
| `custom` | Eigenes Profil unter `profiles/custom.yaml` |

### `language`

Sprache der Skill-Outputs. Aktuell unterstützt: `de`. Geplant: `en` (v0.2), weitere via Community.

### `region`

Geografischer Schwerpunkt. Beeinflusst Compliance- und Hosting-Defaults.

| Wert | Bedeutung |
|---|---|
| `eu` | Europäische Union, DSGVO-Standard |
| `us` | USA, andere Datenschutz-Regime |
| `uk` | UK-spezifische Anpassungen |
| `global` | Kein geografischer Filter |

### `hosting_preference`

Wie streng der Skill bei Hosting-Empfehlungen filtert.

| Wert | Bedeutung |
|---|---|
| `eu_only` | Nur EU-Hosting akzeptieren – relevant z.B. für medizinische Daten |
| `eu_preferred` | EU bevorzugen, andere Regionen erlaubt mit Begründung (Default) |
| `any` | Kein geografischer Filter |

### `risk_tolerance`

Wie streng der Skill prüft.

| Wert | Bedeutung |
|---|---|
| `conservative` | Im Zweifel höher klassifizieren, mehr Pflicht-Checks |
| `balanced` | Ausgewogen (Default) |
| `experimental` | Schnellere Builds, weniger Pflicht-Checks. Nur für Tier 1 empfohlen. |

### `managed_services_preference`

Deine Lieblings-Stacks. Leerer String bedeutet: Skill schlägt situativ vor.

```yaml
managed_services_preference:
  hosting: vercel
  database: supabase
  auth: clerk
  payments: stripe
  monitoring: sentry
  email: resend
  analytics_privacy: plausible
```

Vollständige Liste der unterstützten Werte: siehe `profiles/default.yaml`.

### `brand`

Optionale Marken-Defaults. Wenn leer, arbeitet der Skill markenneutral.

```yaml
brand:
  name: "Mein Solo-Business"
  primary_color: "#2A4365"
  tonality: "professionell, klar, ohne Tech-Jargon"
  legal_entity: "Vorname Nachname, Stadt"
  contact_email: "kontakt@example.com"
```

### `review`

Steuert die Pflicht-Schritte nach dem Build.

| Option | Default | Bedeutung |
|---|---|---|
| `cross_ai_review_required_from_tier` | `2` | Ab welcher Tier-Stufe ist Cross-AI-Review verpflichtend? |
| `cool_down_hours_tier_1` | `0` | Wartezeit für Tier 1 |
| `cool_down_hours_tier_2` | `24` | Wartezeit für Tier 2 (24h Standard) |
| `cool_down_hours_tier_3` | `168` | Wartezeit für Tier 3 (7 Tage Standard) |
| `external_audit_required_from_tier` | `3` | Ab welcher Tier-Stufe wird bezahlter externer Audit empfohlen? |
| `preferred_review_ai` | `""` | Welche zweite KI bevorzugst du für Reviews? |

### `reminders`

| Option | Default | Bedeutung |
|---|---|---|
| `weekly_self_check` | `true` | Wöchentliche 30-Minuten-Erinnerung für aktive Tools |
| `quarterly_review` | `true` | Quartalsweise Re-Audit-Erinnerung |
| `annual_review` | `true` | Jährlicher strategischer Review |
| `fatigue_warning_hours` | `3` | Müdigkeitswarnung nach X Stunden Build-Session |

### `advanced`

Erweiterte Optionen, die das Skill-Verhalten an den Rändern beeinflussen.

| Option | Default | Bedeutung |
|---|---|---|
| `enforce_documentation` | `true` | Build wird nicht als fertig betrachtet ohne Pflicht-Dokumentation |
| `block_tier_3_without_audit_plan` | `true` | Tier-3-Builds werden ohne dokumentierten Audit-Plan verweigert |
| `pause_trigger_threshold` | `critical` | Wann der Pause-Trigger greift |
| `cost_projection_users` | `[1000, 10000, 100000]` | Nutzerzahlen für Kostenprojektion |

## Validierung

Geplant ab v0.3: automatische YAML-Validierung über GitHub Actions.

Bis dahin: bei Fehlern in der Config gibt der Skill beim Start eine Warnung aus und nutzt die Defaults.

## Migration zwischen Versionen

Bei Breaking Changes im Konfigurationsformat:

- Major-Versionen kündigen Breaking Changes vorab im CHANGELOG an
- Migration-Anleitungen erscheinen unter `docs/migration/`
- Alte Felder werden mindestens eine Minor-Version lang weiter unterstützt
