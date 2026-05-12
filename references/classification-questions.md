# Classification Questions

> **Wann diese Datei laden:** Wenn die vier Standard-Klassifizierungsfragen aus Phase 1 der `SKILL.md` nicht eindeutig zu einer Tier-Einstufung führen, oder der User unsicher antwortet.

## Zweck

Tier-Klassifizierung ist die wichtigste Entscheidung im gesamten Skill. Eine falsche Einstufung führt entweder zu unnötiger Bürokratie (zu hoch) oder zu echtem Schaden (zu niedrig). Diese Datei enthält Vertiefungsfragen, die helfen, an den unscharfen Rändern Klarheit zu schaffen.

## Grundregel

**Im Zweifel höher einstufen, nicht niedriger.** Tier-2-Behandlung schadet einem Tier-1-Projekt nicht – Tier-1-Behandlung kann ein Tier-2-Projekt zerstören.

---

## Vertiefung 1 — Nutzer & Skala

Wenn der User unsicher ist:

- Ist das Tool nur für dich selbst, oder auch für andere?
- Wenn andere: Kennst du sie persönlich, oder sind das fremde Menschen?
- Können andere sich einfach selbst registrieren, oder gibt es einen kontrollierten Zugang?
- Ist das öffentlich auffindbar (Suchmaschinen, Social Media), oder nur über direkten Link?
- Realistisch in 12 Monaten: 1, 10, 100, 1.000 oder 10.000+ Nutzer?

**Klassifizierungs-Hinweise:**

| Antwort | Tendenz |
|---|---|
| Nur ich selbst | Tier 1 |
| Kleines bekanntes Team (< 10) | Tier 1 oder 2, je nach Daten |
| Externe Kunden, namentlich bekannt | Tier 2 |
| Offene Registrierung, fremde Menschen | Tier 2 minimum, oft Tier 3 |
| Öffentlich auffindbar mit > 50 erwarteten Nutzern | Tier 3 |

---

## Vertiefung 2 — Kritikalität

Wenn der User unsicher ist:

- Wenn das Tool morgen nicht erreichbar wäre – passiert was Schlimmes?
- Verlierst du Geld, wenn es ausfällt?
- Verlieren andere Geld, wenn es ausfällt?
- Verlierst du Vertrauen oder Reputation, wenn es ausfällt?
- Verarbeitet das Tool Daten, deren Verlust unwiderbringlich wäre?
- Hängen Geschäftsentscheidungen an den Outputs des Tools?
- Würde jemand klagen, wenn das Tool falsche Daten liefert?

**Klassifizierungs-Hinweise:**

| Antwort | Tendenz |
|---|---|
| Egal, kann eine Woche warten | Tier 1 |
| Lästig, aber überschaubar | Tier 1 oder 2 |
| Direkter Geschäftsverlust bei Ausfall | Tier 2 |
| Datenverlust unwiderbringlich | Tier 2 minimum |
| Klagerisiko bei Fehlfunktion | Tier 3 |
| Existenzbedrohend bei Ausfall | Tier 3 |

---

## Vertiefung 3 — Datensensibilität

Wenn der User "ich weiß nicht genau" antwortet, durchgehen:

### Personenbezogene Daten (DSGVO Art. 4)

- Namen
- E-Mail-Adressen
- IP-Adressen (auch nur in Logs)
- Telefonnummern
- Anschriften
- Geburtsdaten
- Foto, Stimme, Video
- IDs, Account-Namen, Pseudonyme

**Wenn auch nur eines davon zutrifft → mindestens Tier 2.**

### Besondere Kategorien (DSGVO Art. 9)

- Gesundheitsdaten, Krankheitsverläufe
- Genetische oder biometrische Daten
- Religiöse oder weltanschauliche Überzeugungen
- Politische Meinungen
- Gewerkschaftszugehörigkeit
- Sexuelle Orientierung
- Rassische oder ethnische Herkunft

**Wenn auch nur eines davon zutrifft → automatisch Tier 3.**

### Finanzdaten

- Kreditkartennummern (auch tokenized)
- Bankverbindungen
- Steuer-IDs
- Zahlungsbeträge mit Personenbezug

**Wenn auch nur eines davon zutrifft → automatisch Tier 3 (PCI-DSS-Bewusstsein nötig).**

### Daten von Minderjährigen

Sobald das Tool potenziell von Personen unter 16 (in DE) bzw. 13 (in den USA) genutzt werden kann.

**Automatisch Tier 3.** Spezielle Regeln zur Eltern-Einwilligung gelten.

### Geschäftliche Daten Dritter

- Kundenlisten anderer Unternehmen
- Verträge, NDAs, Geschäftsgeheimnisse
- B2B-Korrespondenz

**Mindestens Tier 2, oft Tier 3 wegen Vertragspflichten.**

---

## Vertiefung 4 — Lebensdauer

Wenn der User unsicher ist:

- Ist das ein Wegwerf-Experiment für ein Wochenende?
- Eine Kampagne mit klarem Ende?
- Ein dauerhaftes Tool ohne geplantes Sunset?
- Wirst du es selbst pflegen, oder soll es auch ohne dich laufen?
- Wirst du es in 12 Monaten noch nutzen?
- In 5 Jahren?

**Klassifizierungs-Hinweise:**

| Antwort | Tendenz |
|---|---|
| Wegwerf-Experiment, < 1 Monat | Tier 1 |
| Kampagne mit Enddatum, < 6 Monate | Tier 1 oder 2 |
| Langfristig, > 12 Monate | Tier 2 minimum |
| Soll auch ohne mich laufen können | Tier 3 (Bus-Faktor!) |

---

## Sonderfälle

### "Erstmal zum Testen, dann sehen wir weiter"

Häufige Ausrede, die in Tier-3-Projekten endet, ohne dass es jemand merkt. **Vorgehen:** Frag konkret, ob auch nur ein einziger echter Nutzer Daten reingeben wird. Wenn ja, ist es kein Test mehr, sondern bereits Tier 2.

### "Es ist nur ein internes Tool"

Auch interne Tools können Tier 3 sein, wenn sie:
- Patientendaten oder besondere Kategorien verarbeiten
- Geschäftskritische Prozesse steuern
- Anbindungen an externe Systeme haben (CRM, ERP, Banking)

**Frage:** Was passiert, wenn die Daten dieses internen Tools öffentlich werden?

### "Das ist nur ein Prototyp für eine Demo"

Demos werden gerne in Produktion übernommen, "weil es ja schon läuft". **Vorgehen:** Frag explizit, ob nach der Demo Code wiederverwendet wird. Wenn ja, gleich richtig bauen.

### "Das ist Open Source, das nutzt eh keiner"

Open-Source-Projekte können stark wachsen. Wenn jemand anders deinen Code in einem Tier-2-Kontext einsetzt und der Code Lücken hat, fällt das auf den ursprünglichen Builder zurück. **Vorgehen:** Open-Source-Projekte behandeln wie Tier 2 minimum, mit klarer Doku der Limitationen.

### "Ich habe noch keinen Use Case, ich experimentiere"

Solange wirklich keine echten Daten und keine echten Nutzer involviert sind: Tier 1. **Aber:** Sobald Real-World-Daten reinkommen, sofort hochstufen.

### Mischfälle

Wenn ein Projekt Komponenten unterschiedlicher Risikostufen hat (z.B. öffentliche Marketing-Seite + interner Admin-Bereich):

**Regel:** Höchstes Tier gewinnt für das Gesamtprojekt. Einzelne Komponenten können dann strenger oder lockerer behandelt werden, aber die Gesamtinfrastruktur orientiert sich am höchsten Tier.

---

## Wenn der User Tier-Diskussion vermeiden will

Manche User wollen "einfach loslegen" und überspringen die Klassifizierung. Diese Reaktion ernst nehmen, aber nicht nachgeben:

> "Verstehe, du willst loslegen. Genau deshalb stelle ich diese Fragen jetzt — sie dauern 2 Minuten, aber ersparen uns später 2 Wochen Schaden. Lass uns die vier Fragen schnell durchgehen, dann bauen wir."

Bei wiederholter Weigerung: das Projekt **automatisch als Tier 2 behandeln** und das transparent kommunizieren:

> "Da du die Klassifizierung überspringen möchtest, behandle ich das Projekt als Tier 2 (Operational). Das ist die sicherere Annahme. Wenn das übertrieben ist, können wir später runterstufen."

**Niemals automatisch Tier 1 als Default annehmen, wenn klassifiziert werden soll, aber nicht kann.** Tier 1 darf nur bei klarer Bestätigung gesetzt werden.
