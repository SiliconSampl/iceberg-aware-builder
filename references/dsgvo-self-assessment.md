# DSGVO Self-Assessment

> **Wann diese Datei laden:** Sobald personenbezogene Daten erkannt werden (mindestens Tier 2). Wird Pflichtbestandteil bei Tier 3.

## Wichtiger Hinweis

Diese Checkliste **ersetzt keine Rechtsberatung**. Sie hilft Solo-Buildern, die wichtigsten DSGVO-Themen strukturiert zu adressieren und Lücken zu erkennen. Bei echten rechtlichen Fragen: externer Datenschutzbeauftragter oder Anwalt für 80–150 €/h.

## Wann DSGVO greift

DSGVO gilt, wenn (mindestens eines):
- Du in der EU sitzt und personenbezogene Daten verarbeitest
- Du außerhalb der EU sitzt, aber Daten von EU-Personen verarbeitest
- Dein Tool gezielt EU-Personen anspricht (z.B. deutschsprachige Marketing)

Personenbezogene Daten umfassen alles, womit eine Person identifiziert werden kann: Namen, E-Mails, IP-Adressen, Cookie-IDs, Standortdaten, Foto, Telefon, Account-Namen.

---

## Teil 1 — Datenflüsse erfassen

### Welche personenbezogenen Daten verarbeitest du?

Liste erstellen mit folgenden Spalten:

| Datenkategorie | Quelle | Speicherort | Empfänger | Aufbewahrungsfrist | Rechtsgrundlage |
|---|---|---|---|---|---|
| Beispiel: E-Mail | Kontaktformular | Supabase EU | Mailjet (Bestätigungsmail) | 2 Jahre | Art. 6 Abs. 1 lit. a (Einwilligung) |

Pflicht für Tier 2 und 3. Bei Tier 1 dringend empfohlen.

### Besondere Kategorien (Art. 9 DSGVO)?

Werden **eines oder mehrere** der folgenden verarbeitet:
- Gesundheitsdaten
- Genetische / biometrische Daten
- Religiöse / weltanschauliche Überzeugungen
- Politische Meinungen
- Gewerkschaftszugehörigkeit
- Sexuelle Orientierung
- Rassische / ethnische Herkunft

Wenn ja: **Tier 3 automatisch**. Plus: explizite Einwilligung dokumentiert? Pause-Trigger sonst.

### Daten von Minderjährigen?

Wenn Personen unter 16 (DE) bzw. 13 (US) das Tool nutzen können: **Tier 3 automatisch**. Eltern-Einwilligungs-Konzept dokumentiert? Pause-Trigger sonst.

---

## Teil 2 — Rechtsgrundlagen

Jede Datenverarbeitung braucht eine Rechtsgrundlage nach Art. 6 DSGVO. Die häufigsten für Solo-Builder:

| Lit. | Grundlage | Wann passend |
|---|---|---|
| a | Einwilligung | Newsletter, Cookies (außer essenziell), Tracking |
| b | Vertragserfüllung | Kunde bestellt, du lieferst |
| c | Rechtliche Verpflichtung | Steuer, Buchhaltung |
| f | Berechtigtes Interesse | Logging, Sicherheit, Analytics privacy-friendly |

**Häufigste Solo-Builder-Fehler:**
- Einwilligung "by Default" angekreuzt (verboten)
- "Berechtigtes Interesse" ohne Interessenabwägung dokumentiert
- Kein Widerspruchsrecht bei "Berechtigtes Interesse"

---

## Teil 3 — Pflicht-Dokumente

### Datenschutzerklärung

Pflicht bei Tier 2 und 3. Inhalt mindestens:

- Wer du bist (Name, Kontakt, Anschrift)
- Welche Daten du verarbeitest
- Wofür (Zweck pro Datenkategorie)
- Auf welcher Rechtsgrundlage
- An wen Daten weitergegeben werden (Drittanbieter)
- Wie lange gespeichert
- Welche Rechte die betroffene Person hat
- Beschwerderecht bei Datenschutzbehörde
- Bei Cookies: Cookie-Policy
- Bei Drittanbietern in Nicht-EU: Transfer-Mechanismus

**Tipp:** Generatoren wie der vom DGD oder eRecht24 helfen, ersetzen aber keine Anpassung an dein Tool.

### Cookie-Banner

Pflicht, sobald nicht-essenzielle Cookies gesetzt werden (Tracking, Analytics, Marketing).

**Echtes Opt-In:** Default = aus. "Akzeptieren" und "Ablehnen" gleichwertig prominent. Kein Dark Pattern.

**Tools:**
- Selbst gebaut für simple Fälle
- Klaro (Open Source, EU)
- CookieFirst, Usercentrics (kostenpflichtig)

### Auftragsverarbeitungsverträge (AVV)

Mit jedem Drittanbieter, der personenbezogene Daten in deinem Auftrag verarbeitet.

Typische Solo-Builder-Drittanbieter, die AVV brauchen:
- Hosting-Anbieter (Vercel, Netlify, Hetzner)
- Datenbank (Supabase, Neon)
- Auth (Clerk, Auth0)
- E-Mail (Resend, Mailjet)
- Monitoring (Sentry)
- Analytics (außer wenn cookie-free)

**Praktisch:** Die meisten Anbieter haben Standard-AVVs zum Download. Sammeln, ablegen, in `THIRD-PARTY-SERVICES.md` referenzieren.

**Achtung:** Nicht-EU-Anbieter brauchen zusätzlich Standardvertragsklauseln (SCC) und ggf. ein Transfer Impact Assessment (TIA).

### Verzeichnis von Verarbeitungstätigkeiten (VVT)

Pflicht ab > 10 Beschäftigten oder bei besonderen Kategorien — also für Tier 3 oft Pflicht.

Inhalt: alle Verarbeitungstätigkeiten dokumentiert mit Zweck, Kategorien, Empfängern, Fristen, Sicherheitsmaßnahmen.

### Datenpannen-Meldekonzept

72-Stunden-Frist zur Meldung an die Aufsichtsbehörde bei Datenpannen.

Dokumentieren:
- Wer im Notfall was tut
- Welche Behörde zuständig ist (in DE: jeweiliges Landes-LDI/LfD)
- Welche Informationen die Meldung enthalten muss
- Ob Betroffene auch informiert werden müssen

---

## Teil 4 — Betroffenenrechte umsetzen

Pro Person muss umsetzbar sein:

| Recht | Praktische Umsetzung |
|---|---|
| Auskunft (Art. 15) | Daten-Export pro Person möglich |
| Berichtigung (Art. 16) | Profil-Edit-Funktion oder Anfrage-Prozess |
| Löschung (Art. 17) | Vollständige Löschung möglich, kein Soft-Delete |
| Einschränkung (Art. 18) | Verarbeitung pausieren möglich |
| Datenübertragbarkeit (Art. 20) | Export in maschinenlesbarem Format |
| Widerspruch (Art. 21) | Einfacher Widerspruchs-Mechanismus |

**Tipp:** Für Solo-Builder reicht oft eine "Daten-Anfrage"-E-Mail-Adresse, an die Anfragen gehen. Wichtig: Reaktionszeit max. 1 Monat.

---

## Teil 5 — Sicherheitsmaßnahmen (Art. 32 DSGVO)

Folgende technische und organisatorische Maßnahmen (TOM) müssen dokumentiert sein:

- Zugangskontrolle (wer hat Zugriff auf was)
- Zugriffskontrolle (Auth, MFA)
- Weitergabekontrolle (Transport-Verschlüsselung)
- Eingabekontrolle (Audit-Logs)
- Verfügbarkeitskontrolle (Backups)
- Trennungsgebot (Mandantentrennung bei Multi-Tenant)
- Pseudonymisierung / Verschlüsselung (wo möglich)
- Wiederherstellbarkeit (Restore getestet)

Diese Punkte überlappen mit `production-checklist.md` Domänen A und D.

---

## Teil 6 — Datenschutz-Folgenabschätzung (DSFA)

Pflicht bei besonders riskanten Verarbeitungen, z.B.:
- Umfangreiche Verarbeitung besonderer Kategorien
- Systematische Überwachung öffentlicher Bereiche
- Verarbeitung von Daten von Minderjährigen in großem Umfang
- Profiling mit erheblichen Auswirkungen

**Wenn DSFA-Pflicht greift:** externer DSB einbinden, nicht alleine machen. Falsche DSFAs sind Bußgeld-relevant.

---

## Teil 7 — Solo-Builder-spezifische DSGVO-Punkte

### Brauche ich einen Datenschutzbeauftragten (DSB)?

In Deutschland: Pflicht wenn
- > 20 Personen mit der automatisierten Verarbeitung beschäftigt (für Solo unwahrscheinlich)
- DSFA-Pflicht greift
- Kerntätigkeit besteht in der Verarbeitung besonderer Kategorien

**Solo-Builder ohne Mitarbeiter sind selten DSB-pflichtig.** Aber: bei Tier-3-Projekten externen DSB für Initial-Beratung empfohlen.

### Was ist mit Auftragsverarbeitung in Nicht-EU?

Seit Schrems II ist Datentransfer in die USA risikobehaftet. Optionen:
- EU-Anbieter wählen (sauberste Lösung)
- US-Anbieter mit EU-Hosting-Region
- Standardvertragsklauseln + Transfer Impact Assessment dokumentieren
- Bewusst akzeptieren und im Annahmen-Log dokumentieren

### Ich habe nur eine simple Kontaktform

Auch dann gilt DSGVO. Aber: Aufwand kann minimal sein.
- Datenschutzerklärung mit Kontaktform-Block
- Klare Zweckbindung ("Bearbeitung deiner Anfrage")
- Aufbewahrungsfrist definiert (z.B. 6 Monate nach letzter Korrespondenz)
- Daten nicht für Newsletter wiederverwenden ohne neue Einwilligung

---

## Self-Assessment-Score

Nach Durchlauf: zähle, wie viele der folgenden Punkte erledigt sind.

- [ ] Datenflüsse vollständig dokumentiert
- [ ] Rechtsgrundlage pro Verarbeitung dokumentiert
- [ ] Datenschutzerklärung vorhanden und aktuell
- [ ] Cookie-Banner DSGVO-konform (falls relevant)
- [ ] AVVs mit allen Drittanbietern unterschrieben
- [ ] Bei Nicht-EU-Anbietern: Transfer-Mechanismus dokumentiert
- [ ] VVT geführt (falls Pflicht)
- [ ] Betroffenenrechte technisch umsetzbar
- [ ] TOMs dokumentiert
- [ ] Datenpannen-Meldekonzept vorhanden
- [ ] DSFA durchgeführt (falls Pflicht)
- [ ] Bei besonderen Kategorien: explizite Einwilligung
- [ ] Bei Minderjährigen: Eltern-Einwilligung-Konzept

| Erledigt | Bewertung |
|---|---|
| < 5 | Schwerwiegende DSGVO-Lücken — Build pausieren, nachholen |
| 5–8 | Relevante Lücken — vor Go-Live schließen |
| 9–11 | Solide Basis — kleinere Lücken vor Go-Live schließen |
| 12–13 | Sehr gut — externer DSB-Sanity-Check empfehlenswert für Tier 3 |

---

## Disclaimer

Diese Checkliste ist eine **Hilfe zur Selbstprüfung**, keine Rechtsberatung. Bei rechtlich heiklen Fragen:
- Externer Datenschutzbeauftragter (Stundensatz ~80–150 €)
- Fachanwalt für IT-Recht (Stundensatz höher)
- Aufsichtsbehörde des eigenen Bundeslandes für Auskunft

Für Tier-3-Projekte mit besonderen Kategorien oder hohem Risiko: nicht alleine durchziehen.
