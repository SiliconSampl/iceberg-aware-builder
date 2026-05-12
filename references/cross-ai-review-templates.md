# Cross-AI-Review Templates

> **Wann diese Datei laden:** In Phase 3, wenn ein Cross-AI-Review-Briefing erzeugt werden soll. Pflicht ab Tier 2, optional bei Tier 1.

## Zweck

Im Solo-Setup ist Cross-AI-Review der einzige strukturelle Vier-Augen-Mechanismus. Diese Datei liefert standardisierte Briefings, die der Solo-Builder direkt in eine zweite KI seiner Wahl kopiert. Ziel: blinde Flecken der Build-KI durch eine andere KI aufdecken.

## Goldene Regel

**Das Review-KI sollte ein anderes Modell sein als die Build-KI.** Verschiedene Modelle haben verschiedene blinde Flecken — ein zweiter Claude-Instanz-Review ist besser als nichts, aber Codex/GPT, Gemini oder Mistral sind wertvoller, weil sie strukturell andere Schwächen haben.

## Wann welches Briefing

| Briefing-Typ | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Standard-Review | optional | Pflicht | Pflicht |
| Adversarial-Review | – | optional | Pflicht |
| DSGVO-Spezial-Review | – | bei pers. Daten | bei pers. Daten Pflicht |
| Performance-Review | – | optional | bei > 1k Nutzern Pflicht |

---

## Briefing 1 — Standard-Review (universal)

Dieses Template funktioniert mit jeder Review-KI. Der Solo-Builder kopiert es 1:1 und füllt die Platzhalter.

```markdown
# Code-Review-Auftrag

Du bist ein erfahrener Senior-Entwickler mit Spezialisierung auf 
produktionsreife Software. Ich bin Solo-Builder und habe einen Build 
abgeschlossen, den ich vor Go-Live von dir reviewen lassen möchte.

## Projekt-Kontext

- **Projekt:** [NAME]
- **Tier:** [1/2/3] ([Sandbox/Operational/Critical])
- **Erwartete Nutzerzahl:** [Z.B. 100 interne Nutzer / 5.000 öffentlich]
- **Datentypen:** [z.B. E-Mail-Adressen, Bestelldaten, keine besonderen Kategorien]
- **Lebensdauer:** [z.B. dauerhaft, > 2 Jahre geplant]
- **Stack:** [Next.js, Supabase, Clerk, Stripe, Sentry]

## Funktionsbeschreibung

[2-5 Sätze: Was macht das Tool? Was sind die Haupt-User-Flows?]

## Annahmen-Log (Auszug)

[Hier die wichtigsten Annahmen aus ASSUMPTIONS.md einfügen]

## Iceberg-Report (Selbsteinschätzung)

### Bereits adressiert
- [Liste]

### Bewusst aufgeschoben
- [Liste mit Begründung]

### Identifizierte Risiken vor Launch
- [Liste]

## Mein Code

[Kompletter Code oder Verweis auf Repository / Pastebin]

## Konkrete Review-Aufträge

Bitte gehe folgende Punkte durch und gib mir priorisierte Findings 
zurück. Konzentriere dich auf das, was ich übersehen habe — nicht 
auf das, was schon erledigt ist.

1. **Sicherheits-Schwächen:** Welche Lücken siehst du? 
   Authentifizierung, Autorisierung, Eingabevalidierung, Secrets, 
   XSS, SQL-Injection, CSRF, IDOR.

2. **DSGVO-Konformität:** Welche Datenschutz-Probleme siehst du? 
   Datenflüsse, Drittanbieter-Risiken, fehlende Mechanismen für 
   Betroffenenrechte.

3. **Last-Verhalten:** Was bricht bei 10x der erwarteten Nutzerzahl? 
   N+1-Queries, fehlende Indexes, fehlende Caches, Datenbank-Limits.

4. **Edge Cases:** Welche realistischen Fehlerszenarien habe ich 
   nicht behandelt? Netzwerk-Ausfälle, gleichzeitige Schreibzugriffe, 
   ungültige Eingaben, leere Datenbanken.

5. **Wartbarkeit:** Wo wird das in 12 Monaten ein Problem? 
   Versteckte Komplexität, fehlende Tests, unklare Verantwortlichkeiten.

6. **Was wurde übersehen:** Gib mir 3 Punkte, an die ich nicht gedacht 
   habe, die aber kritisch sind.

## Output-Format

Gib mir die Findings in dieser Struktur zurück:

### 🚨 Kritisch — vor Launch beheben
[priorisierte Liste mit konkreten Code-Stellen und Fix-Vorschlägen]

### ⚠️ Wichtig — innerhalb 30 Tagen beheben
[Liste]

### 💡 Nice-to-have — bei Gelegenheit
[Liste]

### 🤔 Fragen zurück an mich
[wenn dir Kontext fehlt, frag — antworte nicht spekulativ]

Sei direkt und ehrlich. Falsche Höflichkeit hilft niemandem. 
Wenn etwas grundlegend falsch ist, sag es klar.
```

---

## Briefing 2 — Adversarial-Review (Pen-Tester-Modus)

Pflicht für Tier 3, optional für Tier 2. Dieses Briefing versetzt die Review-KI in eine offensiv-feindliche Rolle.

```markdown
# Pen-Test-Auftrag

Du bist ein Penetration-Tester mit jahrelanger Erfahrung im Aufdecken 
von Sicherheitslücken in Web-Anwendungen. Dein einziger Auftrag: dieses 
System angreifen und gewinnen.

## Ziel-System

[Projekt-Kontext aus Briefing 1]

## Code

[Kompletter Code oder Repository-Link]

## Deine Aufgabe

Du sollst dieses System NICHT verteidigen. Du sollst es brechen.

Gehe systematisch vor:

### 1. Authentifizierungs-Bypass
- Kannst du Login umgehen?
- Sind Session-Tokens vorhersehbar?
- Gibt es Race Conditions im Auth-Flow?
- Können Admin-Accounts übernommen werden?

### 2. Autorisierungs-Bypass (IDOR und Co.)
- Kann User A auf Daten von User B zugreifen?
- Sind IDs sequenziell oder ratbar?
- Werden Berechtigungen serverseitig geprüft?

### 3. Injection-Angriffe
- SQL-Injection durch jeden User-Input
- XSS durch jeden Output
- Command-Injection bei Shell-Calls
- Template-Injection bei Renderern

### 4. Daten-Exfiltration
- Kannst du sensible Daten über Logs, Error-Messages, API-Responses extrahieren?
- Gibt es ungeschützte Backup-Endpoints?
- Werden Secrets in Client-Code geleakt?

### 5. Denial-of-Service
- Welche Endpoints kannst du mit minimalem Aufwand überlasten?
- Gibt es teure Operationen ohne Rate Limiting?
- Können große Uploads das System lahmlegen?

### 6. Business-Logic-Angriffe
- Kannst du den Bestellprozess manipulieren? 
  (negative Mengen, doppelte Submits, Race Conditions)
- Kannst du Zahlungen umgehen oder duplizieren?
- Kannst du Limits umgehen, die nur clientseitig geprüft werden?

### 7. Drittanbieter-Schwachstellen
- Welche Versionen werden genutzt? Bekannte CVEs?
- Werden API-Keys von Drittanbietern leakable?
- Gibt es SSRF-Angriffsmöglichkeiten über externe Aufrufe?

## Output

Liefere für jeden gefundenen Angriffsvektor:

1. **Angriffs-Beschreibung** (in Klartext, was der Angreifer tut)
2. **Konkreter Schritt-für-Schritt-Exploit** (Code, curl-Befehle, Tools)
3. **Schaden bei erfolgreichem Angriff** (Daten geleakt, Geld weg, etc.)
4. **Schwere** (kritisch / hoch / mittel / niedrig)
5. **Mitigation** (wie der Builder das schließt)

Sei brutal direkt. Wenn das System trivial zu brechen ist, sag es. 
Wenn es solide gebaut ist, sag das auch — aber mit Begründung.

Schließe mit einem **Threat Model Summary**: 
Welche realistischen Angreifer-Profile (Script Kiddies, motivierte 
Einzelpersonen, organisiertes Verbrechen, Staaten) wären für dieses 
System Bedrohung? Welche schaffen es?
```

---

## Briefing 3 — DSGVO-Spezial-Review

Wenn der User explizit DSGVO-Konformität reviewen lassen möchte, oder bei besonderen Kategorien (Art. 9 DSGVO).

```markdown
# DSGVO-Compliance-Review

Du bist ein Datenschutzexperte mit Schwerpunkt auf praktische DSGVO-
Umsetzung in Software-Projekten. Ich bin Solo-Builder und brauche 
deine Einschätzung, ob mein Build DSGVO-konform ist — bevor er live geht.

**Wichtig:** Du gibst keine Rechtsberatung. Du gibst eine technische 
Einschätzung mit Verweis auf relevante DSGVO-Artikel. Ich konsultiere 
für rechtliche Sicherheit zusätzlich einen DSB.

## Projekt-Kontext

- **Region der Nutzer:** [EU / global]
- **Mein Sitz:** [Land]
- **Verarbeitete Datenkategorien:** [Liste]
- **Besondere Kategorien (Art. 9):** [ja/nein, wenn ja: welche]
- **Datenfluss zu Nicht-EU-Anbietern:** [ja/nein, wenn ja: an welche]
- **Drittanbieter-Liste:** [siehe THIRD-PARTY-SERVICES.md]

## Mein Self-Assessment

[Auszug aus dsgvo-self-assessment.md]

## Mein Code

[Code oder Repo]

## Konkrete Review-Punkte

1. **Rechtsgrundlagen pro Verarbeitung:** Sind sie für jeden Datenfluss 
   sauber dokumentiert? Welche Verarbeitungen haben fragwürdige Grundlagen?

2. **Datenminimierung (Art. 5):** Werden mehr Daten erhoben als nötig?

3. **Zweckbindung (Art. 5):** Werden Daten für andere Zwecke 
   wiederverwendet als ursprünglich erhoben?

4. **Speicherbegrenzung (Art. 5):** Gibt es klare Aufbewahrungsfristen 
   und Löschkonzepte?

5. **Betroffenenrechte (Art. 15-22):** Sind sie technisch umsetzbar? 
   Welche Lücken siehst du?

6. **Transparenz (Art. 13/14):** Ist die Datenschutzerklärung 
   vollständig? Was fehlt?

7. **Einwilligungen (Art. 7):** Sind sie freiwillig, informiert, 
   widerrufbar, granular?

8. **Drittlandstransfer (Art. 44 ff.):** Welche Anbieter senden Daten 
   in Nicht-EU-Länder? Sind SCCs / TIA dokumentiert?

9. **TOMs (Art. 32):** Sind die technisch-organisatorischen Maßnahmen 
   angemessen für die Risikoklasse?

10. **Datenpannen (Art. 33/34):** Ist ein Meldekonzept vorhanden? 
    72-h-Frist umsetzbar?

## Output

Findings in folgender Struktur:

### 🚨 Bußgeld-Risiken (sofort beheben)
[Punkte, die bei Behördenprüfung zu Strafen führen würden]

### ⚠️ Rechtliche Unklarheiten (vor Launch klären)
[Punkte, wo externer DSB konsultiert werden sollte]

### 💡 Best Practices (verbessern, nicht zwingend)
[Punkte, die DSGVO-konform aber suboptimal sind]

### 🤔 Fragen zurück
[wenn dir Kontext fehlt]

Verweise konkret auf DSGVO-Artikel, wo relevant.
```

---

## Briefing 4 — Performance-Review

Bei Tier-2-Projekten optional, bei Tier-3 mit > 1.000 Nutzern Pflicht.

```markdown
# Performance & Skalierbarkeits-Review

Du bist Senior-Backend-Engineer mit Schwerpunkt auf Skalierungs-
Problemen in Web-Anwendungen. Bewerte mein System unter Last-Aspekten.

## Erwartete Skala

- **Aktuell:** [X gleichzeitige Nutzer / Y Requests pro Minute]
- **In 12 Monaten:** [Z]
- **Worst-Case-Spike:** [z.B. virales Wachstum, Marketing-Kampagne]

## Mein Stack

[Liste der Komponenten, Datenbank, Caching, etc.]

## Mein Code

[Code oder Repo]

## Konkrete Punkte

1. **Datenbank-Queries:** N+1-Probleme? Fehlende Indexes? 
   Slow Queries bei Skala?

2. **Caching:** Was wird gecached, was nicht, was sollte gecached werden?

3. **API-Design:** Pagination vorhanden? Antwortgrößen begrenzt? 
   Rate Limiting sinnvoll?

4. **Hintergrund-Jobs:** Was läuft synchron, was asynchron? 
   Wo ist die Trennlinie falsch gezogen?

5. **Connection Pooling / Limits:** DB-Verbindungen? 
   Externe API-Aufrufe?

6. **Frontend-Performance:** Bundle-Größe? Lazy Loading? 
   Image-Optimierung?

7. **Memory-Lecks:** Welche Stellen würden bei langer Laufzeit 
   Speicher anhäufen?

8. **Skalierungs-Pfad:** Bei welcher Skala bricht was zuerst? 
   Was ist der nächste Engpass?

## Output

### 🔴 Hot Spots (akute Performance-Risiken)
[priorisiert nach Wahrscheinlichkeit, dass es zuerst bricht]

### 🟡 Mittlere Priorität
[verbessern bei Wachstum]

### 🟢 Solide
[was bereits gut ist]

### 📈 Skalierungs-Roadmap
[was bei 10x, 100x, 1000x der aktuellen Last zu tun wäre]
```

---

## Tool-spezifische Anpassungen

### Codex / GPT-Familie

GPT-Modelle neigen zu freundlich-bestätigender Sprache. **Verschärfungs-Hinweis** ans Ende des Briefings setzen:

> "Wichtig: Sei direkt und kritisch. Wenn du Probleme siehst, sag es 
> klar. Höfliche Verschleierung hilft mir nicht. Ich brauche ehrliche 
> Sicht eines Senior-Devs."

### Gemini

Gemini reviewt oft strukturell anders als GPT/Claude — gut für blinde-Flecken-Aufdeckung. **Zusatz-Hinweis:**

> "Vergleiche die Architektur mit Best Practices, die du in deiner 
> Trainingsdaten häufig gesehen hast. Wo weicht mein Build davon 
> erkennbar ab?"

### Cursor

Cursor hat Repo-Context, das hilft. **Vorgehen:** Cursor direkt im Repo öffnen, dann das Briefing als Prompt eingeben. Cursor kann dann auch in benachbarten Files nachschauen.

### Aider

Aider ist CLI-fokussiert, gut für strukturierte Diff-Reviews. **Vorgehen:** 

```bash
aider --read-only ICEBERG-REPORT.md ASSUMPTIONS.md src/**/*.ts
# Dann das Briefing als ersten Prompt
```

### Zweite Claude-Instanz

Letzte Wahl, weil gleiche Modell-Familie. **Verschärfungs-Hinweis:**

> "Behandle das Folgende als wäre es von einem anderen Entwickler. 
> Ich erwarte ehrliche, externe Sicht — nicht freundliche Bestätigung. 
> Sei besonders kritisch an Stellen, wo Claude-Modelle bekanntermaßen 
> überoptimistisch sind: Sicherheit, Edge Cases, DSGVO-Details."

---

## Verarbeitung der Findings

Nachdem die Review-KI geantwortet hat:

1. **🚨 Kritische Findings** sofort in `ICEBERG-REPORT.md` unter "Muss vor Launch behoben werden" einfügen
2. **⚠️ Wichtige Findings** als TODO mit Frist in den Code oder GitHub-Issues
3. **💡 Nice-to-haves** im `BACKLOG.md` parken
4. **🤔 Fragen zurück** beantworten und ggf. zweiten Review-Pass starten

**Empfehlung:** Bei Tier 3 die Findings in einer dritten KI nochmal cross-checken. Drei Modelle, drei verschiedene blinde Flecken.

---

## Disclaimer

Cross-AI-Review ersetzt keine professionelle Sicherheitsprüfung. Bei wirklich kritischen Tier-3-Projekten zusätzlich einen menschlichen Audit beauftragen — siehe `external-audit-providers.md`.

KIs übersehen Fehler. Auch zwei oder drei KIs übersehen gemeinsam Fehler. Ein erfahrener Mensch sieht andere Dinge als jede KI.
