# Sunset-Plan Template

> **Wann diese Datei laden:** In Phase 3 beim Erzeugen des `SUNSET-PLAN.md` für jedes Projekt. Pflicht ab Tier 2.

## Was ist ein Sunset-Plan?

Ein Sunset-Plan beschreibt, **wie ein Tool sauber abgeschaltet wird**, wenn es nicht mehr gebraucht wird. Er wird **vor dem Live-Gehen** geschrieben — nicht erst, wenn das Ende absehbar ist.

## Warum schon vor dem Live-Gehen?

Solo-Projekte sterben oft heimlich:
- Der Builder verliert Interesse, Domain läuft ab, Daten verschwinden
- Kosten laufen weiter, weil niemand kündigt
- Nutzer stehen vor "Service nicht verfügbar" ohne Vorwarnung
- DSGVO-Daten werden nicht ordentlich gelöscht

Ein vorher dokumentierter Sunset-Plan verhindert das. Er ist auch eine **Verkaufs-Vorbereitung** — wer das Tool verkaufen oder übergeben möchte, braucht diese Doku.

## Wer braucht einen Sunset-Plan?

| Tier | Sunset-Plan |
|---|---|
| 1 | Optional, aber empfohlen |
| 2 | Pflicht |
| 3 | Pflicht plus jährliche Aktualisierung |

---

## Drei Sunset-Szenarien

Der Plan deckt drei realistische Endings ab:

| Szenario | Was passiert |
|---|---|
| **Geplante Abschaltung** | Tool wird kontrolliert beendet, Nutzer rechtzeitig informiert |
| **Verkauf / Übergabe** | Tool geht an neuen Maintainer / Käufer |
| **Notfall-Abschaltung** | Tool muss schnell vom Netz (Sicherheitsvorfall, rechtl. Druck) |

---

## Template: SUNSET-PLAN.md

Das folgende Template wird in jedes Projekt unter `SUNSET-PLAN.md` ausgerollt.

```markdown
# Sunset-Plan

**Projekt:** [Name]
**Letzte Aktualisierung:** [YYYY-MM-DD]
**Aktueller Maintainer:** [Name, Kontakt]
**Tier:** [1/2/3]

---

## Zweck dieses Dokuments

Dieser Plan beschreibt, wie das Tool sauber beendet, übergeben oder im 
Notfall abgeschaltet wird. Er ist gleichermaßen relevant für:

- mich selbst, wenn ich das Tool eines Tages einstelle
- meine Vertrauensperson (siehe `BUS-FACTOR-PLAN.md`)
- einen potenziellen Käufer / Übernehmer
- meinen Anwalt / Steuerberater im Erbfall

---

## Szenario A: Geplante Abschaltung

### Wann dieses Szenario greift
- Ich entscheide bewusst, das Tool nicht mehr weiterzuführen
- Geschäftsmodell trägt sich nicht mehr
- Strategischer Pivot
- Persönliche Veränderung

### Vorlauf-Zeit
- **Tier 1:** mind. 4 Wochen Vorankündigung an Nutzer (falls welche existieren)
- **Tier 2:** mind. 3 Monate Vorankündigung
- **Tier 3:** mind. 6 Monate Vorankündigung, plus Übergangs-Lösung

### Schritt-für-Schritt-Plan

**T-180 Tage (bei Tier 3) / T-90 (Tier 2) / T-30 (Tier 1):**

1. **Nutzer informieren** über das geplante Ende
   - E-Mail an alle aktiven Nutzer
   - Banner im Tool selbst
   - Vorlage liegt in: [Pfad]

2. **Datenexport-Möglichkeit anbieten**
   - Selfservice-Export-Funktion vorhanden? [ja/nein]
   - Falls nein: manueller Export-Prozess
   - DSGVO-Frist: spätestens 30 Tage vor Abschaltung muss Export möglich sein

3. **Alternativen empfehlen** (falls vorhanden)
   - Konkurrenz-Tools: [Liste]
   - Migrations-Anleitung: [Pfad oder TBD]

**T-30 Tage:**

4. **Erinnerung an alle Nutzer**, dass Tool in 30 Tagen abgeschaltet wird
5. **Prüfen, ob alle Daten exportiert** wurden, die exportiert werden sollten
6. **Verträge mit Drittanbietern kündigen** (mit Wirkung zum Sunset-Datum)

**T-7 Tage:**

7. **Letzte Erinnerung** an Nutzer
8. **Final-Backup** der Datenbank für Aufbewahrungsfristen
9. **Rechtliche Aufbewahrungspflichten** prüfen (Buchhaltung 10 Jahre, etc.)

**T-0 (Sunset-Tag):**

10. **Tool offline nehmen**
    - Frontend: 410-Status-Page mit Hinweis auf Sunset
    - Backend-APIs: 410 Gone
    - Login deaktivieren
11. **DNS-Eintrag** auf Sunset-Page umleiten
12. **Drittanbieter-Konten kündigen / pausieren**

**T+30 Tage:**

13. **Daten endgültig löschen** (außer rechtliche Aufbewahrungspflichten)
14. **Domain entscheiden:** behalten, verkaufen, auslaufen lassen
15. **Code-Repository** archivieren (nicht löschen — könnte später gebraucht werden)

**T+90 Tage:**

16. **Buchhaltung abschließen**, alle Drittanbieter-Verträge final geprüft
17. **Steuerlich** alles dokumentiert (Verlust / Geschäftsaufgabe?)

---

## Szenario B: Verkauf / Übergabe

### Wann dieses Szenario greift
- Jemand möchte das Tool kaufen
- Übergabe an Mitarbeiter oder Partner
- Übergang in eine andere Rechtsform

### Was muss übergeben werden

**Technisch:**
- [ ] Code-Repository (Transfer oder Klone an Käufer)
- [ ] Datenbank (Migration oder Zugang)
- [ ] Drittanbieter-Konten (Owner-Wechsel oder Neuanlage durch Käufer)
- [ ] Domain (Transfer beim Registrar)
- [ ] DNS-Konfiguration
- [ ] SSL-Zertifikate
- [ ] Monitoring-Zugänge
- [ ] CI/CD-Pipelines

**Geschäftlich:**
- [ ] Kundenliste (mit datenschutzrechtlicher Prüfung!)
- [ ] Aktive Verträge / SLAs
- [ ] Marken- / Logo-Rechte
- [ ] Social-Media-Accounts
- [ ] Zahlungsstrukturen (Stripe-Konto-Übertragung oder neu anlegen)
- [ ] Buchhaltungsunterlagen

**Rechtlich:**
- [ ] Kaufvertrag / Übergabevertrag (mit Anwalt)
- [ ] DSGVO: Auftragsverarbeitungsverträge umstellen
- [ ] Nutzer informieren über neuen Verantwortlichen (DSGVO Art. 13)
- [ ] Steuer: Veräußerung dokumentieren

### Übergabe-Doku

Folgende Dokumente werden vor Übergabe finalisiert:
- [ ] Aktueller `README.md`
- [ ] Aktueller `ICEBERG-REPORT.md`
- [ ] `THIRD-PARTY-SERVICES.md` aktuell
- [ ] `BUS-FACTOR-PLAN.md` (Käufer trägt sich als neuer Maintainer ein)
- [ ] Onboarding-Dokument für den Käufer (wo läuft was, wie deploye ich, wie reagiere ich auf Vorfälle)
- [ ] Letzte 12 Monate der Hauptmetriken (MRR, MAU, etc.) als Bewertungsbasis

### Übergangs-Begleitung

- **Begleitzeitraum:** [z.B. 30 Tage / 90 Tage] in dem ich Käufer unterstütze
- **Form:** [E-Mail, wöchentlicher Call, dedizierte Slack-Channel]
- **Vergütung der Begleitung:** [im Kaufpreis enthalten / extra]

---

## Szenario C: Notfall-Abschaltung

### Wann dieses Szenario greift
- Akuter Sicherheitsvorfall (Datenleck, Hack)
- Behördlicher Druck (Cease-and-Desist, einstweilige Verfügung)
- Schwerer rechtlicher Konflikt
- Zahlungsanbieter sperrt Konto und Auszahlungen
- Hosting-Anbieter kündigt fristlos

### Sofort-Maßnahmen (innerhalb 1 Stunde)

1. **Tool offline nehmen**
   - Schnellste Methode: DNS-Eintrag entfernen oder Hosting-Pause
   - Anleitung: [Schritt-für-Schritt für die schnellste Option]
2. **Status-Page setzen**
   - Aktivierung: [wo, wie]
3. **Datenbank-Snapshot anfertigen** (forensisch wichtig)
4. **Vertrauensperson informieren** (siehe `BUS-FACTOR-PLAN.md`)

### Innerhalb 24 Stunden

5. **Nutzer informieren**
   - E-Mail-Vorlage: [Pfad]
   - Klare Aussage: warum offline, ab wann zurück oder dauerhaft offline
6. **DSGVO-Datenpanne prüfen** (72-Stunden-Frist!)
   - Falls personenbezogene Daten betroffen: Meldung an Aufsichtsbehörde
   - Vorlage für Behörden-Meldung: [Pfad]
   - Ggf. Betroffene direkt informieren (Art. 34 DSGVO)
7. **Externer Hilfe einschalten** (siehe `external-audit-providers.md`)
   - Bei Hack: spezialisierter Pen-Tester für Forensik
   - Bei rechtlichem Druck: Anwalt für IT-Recht

### Innerhalb 7 Tage

8. **Entscheidung treffen:** wieder online bringen oder dauerhaft sunset?
9. **Alle relevanten Stellen informieren:**
   - Zahlungsanbieter (Stripe etc.)
   - Drittanbieter mit Datenfluss
   - Versicherung (falls Cyber-Versicherung vorhanden)

### Was nicht zu tun ist im Notfall
- **Nicht:** Daten löschen vor forensischer Sicherung (Beweismittel!)
- **Nicht:** Schuldzuweisungen oder Geständnisse vor Anwaltsberatung
- **Nicht:** Nutzer beschwichtigen mit unhaltbaren Versprechen
- **Nicht:** Allein handeln, wenn juristisch oder forensisch komplex

---

## Aufbewahrungspflichten (DACH-Raum)

Auch nach Sunset müssen bestimmte Daten aufbewahrt werden — automatisches Löschen ist hier rechtswidrig.

| Datenkategorie | Frist | Quelle |
|---|---|---|
| Buchhaltungsunterlagen | 10 Jahre | § 257 HGB, § 147 AO |
| Geschäftsbriefe | 6 Jahre | § 257 HGB |
| Verträge | 3 Jahre nach Vertragsende (Verjährung) | BGB |
| Personenbezogene Daten | bis zur Erfüllung des Zwecks, dann löschen | DSGVO Art. 5 |
| Logs mit personenbezogenen Daten | meist max. 6 Monate | branchen-/anwendungsabhängig |

**Vorgehen:** Buchhaltungsrelevante Daten in einem Archiv-Speicher 10 Jahre halten. Personenbezogene Daten im Live-System löschen, sobald nicht mehr nötig.

---

## Domain-Strategie nach Sunset

| Option | Wann sinnvoll |
|---|---|
| Behalten | Marke geschätzt, mögliche Wiederbelebung, Verkauf später |
| Verkaufen | Etablierte Domain, klares Käufer-Interesse |
| Auslaufen lassen | Niemand wird sie haben wollen |
| Auf Sunset-Page redirecten | Kunden sollen Erklärung sehen, mind. 12 Monate |

**Wichtig:** Wenn Domain nach Sunset verloren geht und neu registriert wird, kann jemand E-Mails abfangen, die noch an alte Adressen gehen. Bei Tier 2 / 3: Domain mind. 24 Monate behalten oder kontrolliert übergeben.

---

## Daten-Vernichtungs-Bestätigung

Bei Tier 3 mit besonderen Datenkategorien sollte die Datenlöschung dokumentiert sein.

```
Daten-Vernichtungs-Protokoll

Datum: [YYYY-MM-DD]
Verantwortlicher: [Name]
Zweck: Sunset des Tools "[Name]"

Folgende Daten wurden gelöscht:
- Datenbank "[Name]" (Größe: X GB) am [Datum]
- Backups in [Speicherort] am [Datum]
- Logs in [Speicherort] am [Datum]

Folgende Daten wurden archiviert (Aufbewahrungsfrist):
- Buchhaltungsdaten in [Archiv] bis [Datum + 10 Jahre]

Bestätigt durch:
[Unterschrift / digitale Signatur]
```

---

## Aktualisierungs-Pflicht

Dieser Plan wird jährlich überprüft. Außerdem bei:
- Wechsel der wichtigsten Drittanbieter
- Änderung der rechtlichen Anforderungen
- Wesentliche Architektur-Änderung
- Neuen Datenkategorien im Tool

**Letzter Review:** [YYYY-MM-DD]
**Nächster Review fällig:** [YYYY-MM-DD]
```

---

## Hinweise zum Ausfüllen

### Wann der Plan tatsächlich aktiviert wird

Realistisch betrachtet: Solo-Builder schalten Tools ab, weil:
- Der Markt es nicht mehr trägt (häufigster Grund)
- Persönliche Lebensumstände sich ändern (Familie, Job, Krankheit)
- Bessere Alternative gefunden wurde
- Geschäftliches Pivot
- Verkaufsentscheidung

In allen Fällen ist es **besser, einen Plan in der Schublade zu haben** als improvisieren zu müssen.

### Häufige Fehler beim Sunset

| Fehler | Konsequenz |
|---|---|
| Sunset zu kurzfristig kommuniziert | Nutzer verlieren Daten, schlechte Reputation |
| Aufbewahrungspflichten ignoriert | Rechtliche Probleme bei Behördenprüfung |
| Domain einfach auslaufen lassen | E-Mail-Hijacking-Risiko |
| Drittanbieter nicht gekündigt | Kosten laufen weiter, Verträge automatisch verlängert |
| Daten nicht ordentlich gelöscht | DSGVO-Verstoß |
| Code-Repo gelöscht statt archiviert | Wenn später jemand Fragen hat: nichts mehr da |

### Verkaufs-Checklisten-Tipp

Solo-Tools werden regelmäßig auf Plattformen wie microacquire.com, acquire.com oder tinyacquisitions.com gehandelt. Die Käufer dort haben oft Standard-Checklisten — wenn dein Sunset-Plan diese Punkte schon enthält, wird die Übergabe deutlich smoother.

Typische Käufer-Anforderungen:
- 12 Monate Finanz-Historie
- Tech-Stack-Doku
- Kunden-Konzentrations-Analyse (was passiert, wenn der größte Kunde geht?)
- DSGVO-Status
- Anstehende Wartungs-/Migrations-Themen

---

## Wechselbeziehung mit Bus-Factor-Plan

`BUS-FACTOR-PLAN.md` und `SUNSET-PLAN.md` greifen ineinander:

- **Bus-Factor-Plan** = "Was passiert, wenn ich plötzlich nicht mehr kann?"
- **Sunset-Plan** = "Wie wird das Tool kontrolliert beendet?"

Im Notfall folgt die Vertrauensperson erst dem Bus-Factor-Plan (Übersicht verschaffen) und entscheidet dann, ob Szenario A, B oder C aus dem Sunset-Plan greift.

---

## Disclaimer

Dieser Plan deckt operative und technische Aspekte ab. Für **steuerliche, rechtliche und unternehmerische Spezialfragen** (Geschäftsaufgabe, Veräußerungsgewinn, GmbH-Liquidation, Marken-Übergang) wird zusätzlich Steuerberater und Anwalt konsultiert.

Sunset-Pläne wirken auf den ersten Blick pessimistisch — sie sind in Wahrheit das Gegenteil: Sie ermöglichen es dem Solo-Builder, ohne Schuldgefühle zu starten, weil das saubere Ende schon mitgedacht ist.
