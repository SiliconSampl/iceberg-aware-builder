# Quickstart

Dieses Dokument bringt dich in unter 10 Minuten zum ersten produktiven Einsatz des Skills.

## Voraussetzungen

- Eine KI-Build-Umgebung: Claude Code, Cursor, Aider oder vergleichbar
- Optional: Zugang zu einer zweiten KI für Cross-Review (Codex, Gemini, eine zweite Claude-Instanz)
- Git installiert
- Ein Terminal

## Schritt 1: Repo holen

```bash
git clone https://github.com/SiliconSampl/iceberg-aware-builder.git
cd iceberg-aware-builder
```

## Schritt 2: Skill installieren

### Für Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r skill ~/.claude/skills/iceberg-aware-builder
cp -r references ~/.claude/skills/iceberg-aware-builder/references
```

### Für andere Tools

Andere Tools haben andere Skill-Mechanismen. Bis zur offiziellen Unterstützung kannst du die `SKILL.md` als System-Prompt oder als Custom-Instructions verwenden. Details in den jeweiligen Tool-Docs.

## Schritt 3: Konfiguration anlegen

```bash
cp profiles/default.yaml ~/.iceberg.config.yaml
```

Öffne die Datei und passe an:

- `language`: deine bevorzugte Output-Sprache
- `region`: dein geografischer Schwerpunkt
- `risk_tolerance`: wie streng der Skill prüfen soll
- `managed_services_preference`: deine Lieblings-Stacks (optional)

Wenn du dir unsicher bist: lass die Defaults stehen, der Skill funktioniert sofort.

## Schritt 4: Erster Test

Öffne deine KI-Build-Umgebung und sage:

> Bau mir ein kleines Tool, das eingehende Kontaktanfragen in einer Datenbank speichert und mir per E-Mail benachrichtigt.

Was sollte passieren:

1. Der Skill lädt sich automatisch
2. Er stellt vier Klassifizierungsfragen
3. Er stuft das Projekt in Tier 1, 2 oder 3 ein
4. Er spiegelt das Verstandene in einfacher Sprache zurück
5. Erst nach deiner Bestätigung beginnt der Code

Wenn das nicht passiert: prüfe, ob der Skill am richtigen Ort liegt und ob die Trigger-Description-Begriffe in deiner Anfrage vorkommen.

## Schritt 5: Beispiel durchspielen

Im Repo gibt es drei Beispiele:

```bash
ls examples/
# tier-1-internal-tool
# tier-2-customer-app
# tier-3-payment-flow
```

Jedes Beispiel enthält die ursprüngliche Anfrage, den finalen Iceberg-Report und die Pflicht-Dokumentation. So siehst du sofort, was der Skill produziert.

## Schritt 6: Cross-AI-Review aktivieren

Bei Tier 2 oder 3 produziert der Skill am Ende ein Review-Briefing. Kopiere es in eine zweite KI deiner Wahl.

Empfehlung: nutze ein anderes Modell als beim Bau. Wenn du mit Claude gebaut hast, lass GPT/Codex oder Gemini reviewen.

## Schritt 7: Erinnerungen einrichten

Der Skill empfiehlt automatisch:

- Wöchentliche 30-Minuten-Selbst-Checks für aktive Tools
- Quartalsweise Re-Audits
- Jährliche Strategie-Reviews

Trage dir die Termine direkt in deinen Kalender ein, sobald der Skill sie vorschlägt. Solo-Builder vergessen sonst.

## Häufige Probleme

### Der Skill triggert nicht

- Prüfe, ob du Bau-, Tool- oder Feature-Begriffe verwendest
- Prüfe, ob die `SKILL.md` an der richtigen Stelle liegt
- Prüfe, ob die Description in der `SKILL.md` zu deiner Anfrage passt

### Die Klassifizierung wirkt zu streng

- Setze in der Config `risk_tolerance: experimental`
- Beachte: für Tier 3 bleibt die strenge Prüfung, das ist Absicht

### Der Skill verlangt zu viel Dokumentation

- Bei Tier 1 ist die Doku-Pflicht minimal
- Bei Tier 2 und 3 ist sie nicht-verhandelbar – das schützt dich

### Cool-Down nervt

- Bei Tier 2 sind 24 Stunden in der Config anpassbar (`cool_down_hours_tier_2`)
- Bei Tier 3 sind 7 Tage Default und nur mit ausdrücklicher Begründung im Annahmen-Log umgehbar

## Weiter

- [docs/configuration.md](configuration.md) – alle Config-Optionen erklärt
- [docs/faq.md](faq.md) – häufige Fragen
- [REQUIREMENTS.md](../REQUIREMENTS.md) – vollständige Spezifikation
