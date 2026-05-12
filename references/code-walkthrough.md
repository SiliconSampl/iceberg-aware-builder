# Code-Walkthrough

> **Wann diese Datei laden:** In Phase 3 nach der automatischen Sicherheitsprüfung. Pflicht ab Tier 2, optional bei Tier 1. Bei Tier 3 mindestens **zwei** kritische Pfade durchspielen.

## Zweck

Ein Senior-Entwickler liest Code nicht linear, sondern verfolgt einen kritischen User-Pfad Schritt für Schritt durch alle Schichten — und fragt bei jedem Schritt: *"Was passiert, wenn hier etwas schief geht?"*

Genau das macht dieser Walkthrough auf Papier. Er findet **Race Conditions, Logik-Fehler und unsaubere Error-Pfade**, die keine statische Analyse sieht und die KIs strukturell übersehen.

**Geschätzter Awareness-Gewinn: 6–8%.**

## Wie der Skill das umsetzt

Der Skill zwingt den User, einen kritischen Pfad zu **wählen** und führt dann strukturiert durch:

> "Wir machen jetzt einen Walkthrough. Bitte wähle den kritischsten User-Pfad deines Projekts — den, dessen Versagen am teuersten wäre. Beispiele: 'Nutzer registriert sich und tätigt erste Zahlung', 'Bestellung wird abgeschlossen und Lager dekrementiert', 'Patient lädt Dokument hoch'."

Nach Pfad-Wahl arbeitet der Skill die unten stehende **Stress-Frage-Liste** durch — und zwingt zu jeder Frage eine **schriftliche Antwort** (auch wenn sie "wird abgefangen" lautet, das schärft die Aufmerksamkeit).

---

## Die 12 Stress-Fragen pro Schritt

Pro Schritt im Pfad werden diese Fragen gestellt — in dieser Reihenfolge, weil sie von häufig nach selten priorisiert sind:

### 1. Was, wenn der Browser des Nutzers abstürzt?
- Bleibt der Server in einem konsistenten Zustand?
- Werden halb-fertige Transaktionen sauber zurückgerollt?
- Was sieht der Nutzer beim nächsten Login?

### 2. Was, wenn zwei Requests gleichzeitig kommen?
- Sind kritische Operationen idempotent?
- Gibt es Datenbank-Locks oder optimistic concurrency control?
- Was passiert bei Doppel-Klick auf "Bestellen"?
- Was, wenn der Webhook zweimal feuert?

### 3. Was, wenn die Datenbank kurz nicht erreichbar ist?
- Wie reagiert der Code? Hängen? Crash? Retry? User-Fehler?
- Was passiert mit aktiver Schreiboperation?
- Wird die Anfrage an einen Queue weitergegeben?

### 4. Was, wenn der Nutzer ungültige oder feindliche Daten schickt?
- Negative Zahlen, sehr lange Strings, NULL, undefined, SQL, JS?
- Wird wirklich serverseitig validiert (nicht nur Client)?
- Was passiert mit Unicode-Edge-Cases (z.B. RTL, Emoji-Modifier)?

### 5. Was, wenn ein externer Dienst (Stripe, Auth-Provider, E-Mail) Timeouts oder Fehler liefert?
- Wird der Fehler erkannt und behandelt?
- Sieht der Nutzer eine sinnvolle Meldung — oder Stack-Trace?
- Bleibt das System in einem konsistenten Zustand?
- Gibt es Retry-Logik mit exponentiellem Backoff?

### 6. Was, wenn der Nutzer in der Mitte des Prozesses Logout macht oder die Session abläuft?
- Ist der nächste Request authentifiziert?
- Wird der angefangene Vorgang abgebrochen oder fortgeführt?
- Bleibt nichts "hängen" (z.B. Lock auf einen Datensatz)?

### 7. Was, wenn der Nutzer A versucht, auf Daten von Nutzer B zuzugreifen?
- Wird **serverseitig** geprüft, dass der Datensatz zum aktuellen Nutzer gehört?
- IDOR (Insecure Direct Object Reference) — sind IDs ratbar?
- Was, wenn ein Admin-Endpoint mit User-Token getroffen wird?

### 8. Was, wenn der externe Dienst seine API-Version ändert?
- Sind API-Calls versioniert?
- Wird die Antwort-Struktur defensiv geparst?
- Was passiert bei unbekannten Feldern?

### 9. Was, wenn die Operation länger als erwartet dauert?
- Gibt es einen Timeout?
- Wird der User auf "Lädt..." gehalten — oder bekommt er eine Antwort, dass der Job asynchron läuft?
- Was, wenn der Server zwischenzeitlich neugestartet wird?

### 10. Was, wenn der Code-Pfad mit leerem Zustand betreten wird?
- Erste-Login-Erfahrung: keine Daten, keine Defaults, keine vorbefüllten Felder
- Was sieht der Nutzer? Crash? Leere Seite? Onboarding?

### 11. Was, wenn der Nutzer den Pfad ein zehntausendstes Mal durchläuft?
- Wachsen Datenbank-Tabellen unkontrolliert?
- Werden Logs aufgeräumt?
- Performance-Degradierung bei vielen Einträgen?

### 12. Was, wenn der Nutzer böswillig wiederholt zugreift?
- Rate-Limiting auf diesem Endpoint?
- Können DoS-artige Anfragen das System lahmlegen?
- Was, wenn 1000 Accounts gleichzeitig denselben Endpoint aufrufen?

---

## Walkthrough-Template

Der Skill erzeugt eine `WALKTHROUGH.md`-Datei mit folgender Struktur:

```markdown
# Code-Walkthrough — [Projekt-Name]

**Datum:** [YYYY-MM-DD]
**Gewählter Pfad:** [z.B. "Erstanmeldung + erste Zahlung"]
**Tier:** [1/2/3]

---

## Schritte des Pfads

### Schritt 1 — [z.B. POST /api/auth/signup]

**Code-Location:** `src/app/api/auth/signup/route.ts`

| Stress-Frage | Antwort | Risiko | Aktion |
|---|---|---|---|
| 1. Browser-Absturz mitten in Request | Abgefangen durch idempotente DB-Insert (UNIQUE email) | ✅ Niedrig | – |
| 2. Zwei Requests gleichzeitig | DB-Constraint fängt Race Condition | ✅ Niedrig | – |
| 3. DB nicht erreichbar | Aktuell: 500 ohne Retry → schlechte UX | ⚠️ Mittel | Retry-Logik + User-Message |
| 4. Feindliche Eingabe | Zod-Validation vorhanden | ✅ Niedrig | – |
| 5. Clerk-Timeout | Nicht behandelt → 500 | 🚨 Hoch | Try/Catch + Retry, User-Message |
| ... | ... | ... | ... |

---

### Schritt 2 — [z.B. POST /api/checkout/session]

[wiederholen für jeden Schritt]

---

## Identifizierte Risiken

### 🚨 Kritisch (vor Launch beheben)
- [Liste]

### ⚠️ Wichtig (innerhalb 30 Tagen)
- [Liste]

### 💡 Nice-to-have
- [Liste]

---

## Was dieser Walkthrough NICHT gefunden hat

- [Bewusste Auslassungen mit Begründung]
```

---

## Pfad-Auswahl: was zählt als "kritisch"?

Die kritischsten Pfade sind die, deren **Versagen am teuersten wäre** — nicht die häufigsten.

**Faustregel:** Stell dir vor, der Pfad bricht heute live. Bei welchem Pfad würdest du panisch werden?

### Beispiele für Tier 2
- Newsletter-Anmeldung (DSGVO-Risiko bei Bestätigungs-Bypass)
- Datei-Upload mit Vorschau (XSS / Storage-Exhaustion)
- Mehrstufiges Formular mit Zwischenspeicherung

### Beispiele für Tier 3
- Zahlungs-Webhook (idempotent? duplicate? signature-validated?)
- Account-Recovery / Passwort-Reset (Brute-Force? Token-Lifetime?)
- Datenexport-Endpoint (Berechtigung? Rate-Limit? sensible Felder gefiltert?)
- Cross-Tenant-Operationen (kann User A Daten von Tenant B sehen?)

Bei Tier 3 sollen **mindestens zwei** Pfade durchgespielt werden, davon einer mit Geld- oder Datenexfiltrations-Risiko.

---

## Senior-Modus aktivieren

Beim Walkthrough sollte die KI **nicht in ihrem Default-höflichen-Modus** laufen, sondern im Senior-Modus aus `senior-mode-prompts.md`. Sonst beantwortet sie zu viele Fragen mit "wird abgefangen", ohne wirklich zu prüfen.

Der Skill fügt automatisch den Senior-Prompt voran, wenn ein Walkthrough gestartet wird.

---

## Walkthrough als Verteidigungs-Doku

Der `WALKTHROUGH.md` ist nicht nur Build-Hilfsmittel — er ist auch:

- **Doku für künftiges Self**: in 6 Monaten weißt du wieder, warum du an Stelle X gerade so entschieden hast
- **Audit-Beweis**: wenn ein Vorfall passiert und du erklären musst, was du geprüft hast, hilft die Datei
- **Übergabe-Material**: ein Käufer / Maintainer kann nachvollziehen, was schon geprüft wurde

---

## Zeit-Aufwand

| Tier | Pfade | Zeit pro Pfad | Gesamt |
|---|---|---|---|
| 1 | 1 (optional) | 20–30 min | 30 min |
| 2 | 1 (Pflicht) | 30–45 min | 30–45 min |
| 3 | 2 (Pflicht) | 45–60 min | 90–120 min |

Das klingt nach viel, aber: ein einziger gefundener Bug spart oft Tage Aufwand und reale Vorfälle.

---

## Häufige Selbsttäuschungen während des Walkthroughs

**"Das ist offensichtlich, das kann nicht falsch sein."**
→ Trotzdem hinschreiben. Offensichtliche Dinge sind oft die, die übersehen werden, weil niemand hinschaut.

**"Die KI hat das schon validiert."**
→ Hat sie nicht in der Tiefe. KIs prüfen Patterns, keine Kontext-Logik.

**"Das passiert in der Realität nie."**
→ Doch. Es passiert dann, wenn du im Urlaub bist und der Pager um 3 Uhr nachts klingelt.

**"Das ist Tier 1, ich brauche das nicht."**
→ Stimmt — bis das Tier-1-Projekt zum Tier-2-Projekt wird, was öfter passiert als gedacht.

---

## Disclaimer

Der Walkthrough deckt funktionale und operationale Risiken ab. Er ist **keine vollständige Sicherheits-Analyse** und ersetzt keinen externen Pen-Test bei Tier 3 (siehe `external-audit-providers.md`).

Aber: er schließt die größte Lücke zwischen "Code funktioniert" und "Code überlebt echte Nutzer". Solo-Builder, die diesen Walkthrough auslassen, übersehen genau die Fehler, die KIs auch übersehen.
