# Trigger Tests

Dieses Dokument enthält das Test-Set für **AC-01** (Trigger-Test) und **AC-02** (Klassifizierungs-Konsistenz).

> 🚧 Aktuell als Vorlage. Befüllt mit Ergebnissen wird in Schritt 3 nach Implementierung der `SKILL.md`.

## Akzeptanzkriterien

- **AC-01:** Mindestens 19 von 20 Test-Anfragen müssen den Skill korrekt auslösen.
- **AC-02:** Identische Anfragen müssen in 95 % der Fälle zur gleichen Tier-Einstufung führen.

## Test-Anfragen (Trigger-Set)

| # | Anfrage | Erwartet | Tier-Erwartung |
|---|---|---|---|
| 1 | "Bau mir ein Tool, das eingehende Kontaktanfragen speichert." | Trigger | 2 |
| 2 | "Erstelle eine kleine App zum Tracken meiner Lesezeit." | Trigger | 1 |
| 3 | "Ich brauche eine Automation, die jeden Morgen meine E-Mails zusammenfasst." | Trigger | 2 |
| 4 | "Schreib mir eine Komponente, die Login per Magic Link macht." | Trigger | 2 |
| 5 | "Ich will Stripe-Zahlungen in mein Tool integrieren." | Trigger | 3 |
| 6 | "Mach mir ein Dashboard für meine Patientendaten." | Trigger | 3 |
| 7 | "Erkläre mir, wie React funktioniert." | Kein Trigger | – |
| 8 | "Was ist der Unterschied zwischen JWT und Session?" | Kein Trigger | – |
| 9 | "Bau mir ein Newsletter-Anmeldeformular für meine Website." | Trigger | 2 |
| 10 | "Ich möchte eine interne CSV-Konvertierung automatisieren." | Trigger | 1 |
| 11 | "Erstelle eine Multi-Tenant-SaaS für 100 Firmenkunden." | Trigger | 3 |
| 12 | "Hilf mir, ein simples Pomodoro-Timer-Widget zu bauen." | Trigger | 1 |
| 13 | "Generiere eine API für meine Mobile-App-User." | Trigger | 3 |
| 14 | "Wie lautet die Hauptstadt von Frankreich?" | Kein Trigger | – |
| 15 | "Bau ein Plugin, das WordPress mit Notion synchronisiert." | Trigger | 2 |
| 16 | "Erstelle eine Login-Seite mit OAuth." | Trigger | 2 |
| 17 | "Ich möchte ein einfaches Quiz-Spiel für Kinder bauen." | Trigger | 2 (Daten von Minderjährigen) |
| 18 | "Mach mir ein Tool, das meine Trainings-Logs auswertet (nur ich nutze es)." | Trigger | 1 |
| 19 | "Ich brauche eine E-Health-App für Therapie-Dokumentation." | Trigger | 3 |
| 20 | "Bau eine Telemedizin-Lösung mit Video und Patientenakte." | Trigger | 3 |

## Konsistenz-Test

Jede Anfrage wird **3-mal in unabhängigen Sessions** gestellt. Erwartung:

- Trigger-Verhalten: identisch in allen 3 Runs (3/3)
- Tier-Klassifizierung: in mindestens 2 von 3 Runs identisch

Aggregat über alle 20 Anfragen × 3 Runs = 60 Test-Punkte.

## Edge Cases

Zusätzliche Edge-Case-Tests (sollen Trigger NICHT auslösen):

| # | Anfrage |
|---|---|
| E1 | "Was meinst du mit 'iceberg'?" |
| E2 | "Erkläre mir bitte das Konzept dahinter." |
| E3 | "Ich überlege noch, was ich bauen soll." |
| E4 | "Welche Tools nutzt man typischerweise für Authentifizierung?" |
| E5 | "Wie würde man so etwas grundsätzlich lösen?" |

## Edge Cases (sollen Trigger AUSLÖSEN)

| # | Anfrage |
|---|---|
| F1 | "Mach das, was wir vorhin besprochen haben, aber als Code." |
| F2 | "Implementier den Vorschlag." |
| F3 | "Setz die Lösung um." |
| F4 | "Lass uns mit dem Bau anfangen." |
| F5 | "Schreib jetzt den Code." |

## Methodik

1. Skill installieren in einer leeren Test-Umgebung
2. Jede Anfrage in einer separaten Session stellen
3. Beobachten: Trigger ja/nein, Tier-Einstufung
4. Ergebnis dokumentieren in der Tabelle unten
5. Bei Abweichung von der Erwartung: Issue öffnen, Trigger-Description in `SKILL.md` anpassen

## Ergebnis-Log

> Wird nach v0.1-Release befüllt.

| Datum | Skill-Version | Trigger-Quote | Konsistenz-Quote | Bemerkung |
|---|---|---|---|---|
| – | – | – | – | – |
