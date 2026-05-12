# External Audit Providers

> **Wann diese Datei laden:** Bei Tier 3 nach Build-Abschluss. Optional bei Tier 2 mit besonderem Risiko (z.B. erste Version eines geplanten Tier-3-Projekts).

## Zweck

Solo-Builder haben keinen Senior-Dev-Kollegen, kein QA-Team, keinen Datenschutzbeauftragten im Haus. Diese Datei zeigt **konkrete bezahlbare Wege**, externe Expertise punktuell einzukaufen — meist für 200–500 € pro Tier-3-Projekt.

## Grundprinzipien dieser Liste

- **Keine Affiliate-Links, keine Provisions-Beziehungen.** Wenn ein Anbieter bezahlt, würde er hier nicht landen.
- **Realistische Preisspannen.** Stand: aktuelles Halbjahr, halbjährlich überprüft.
- **Mehrere Optionen pro Bedarf.** Damit Solo-Builder vergleichen können.
- **Klare Hinweise**, wo welcher Anbieter passt — und wo nicht.

---

## Wann externer Audit?

| Situation | Empfehlung |
|---|---|
| Tier 1 ohne sensible Daten | nicht nötig |
| Tier 2 ohne besondere Kategorien | optional |
| Tier 2 mit personenbezogenen Daten | DSGVO-Audit empfehlenswert |
| Tier 3 generell | Pflicht-Empfehlung vor Go-Live |
| Tier 3 mit Geld-Transaktionen | Code-Audit + DSGVO-Audit |
| Tier 3 mit Gesundheitsdaten | Code-Audit + DSGVO-Audit + DSFA |
| Erstmaliges Live-Gehen mit echten Nutzern | Mindestens 2-h-Sanity-Check |
| Nach kritischem Vorfall | unabhängiger Audit |

---

## Kategorie 1 — Senior-Dev-Code-Audit

**Was ist das:** Ein erfahrener Entwickler liest deinen Code, prüft Architektur, Sicherheit, Wartbarkeit. 1–4 Stunden, schriftlicher Bericht.

**Realistische Preisspanne:** 80–250 €/Stunde, je nach Plattform und Erfahrungsgrad. Für ein typisches Tier-3-Projekt insgesamt 200–500 €.

### Wo finden

**Codementor**
- Globale Plattform für stundenweise Entwickler-Beratung
- Profile mit Reviews, Spezialisierungen, Stundensätze
- Vorteil: schnelle Verfügbarkeit, viele Spezialisten
- Nachteil: Qualitätsstreuung, gute Vorab-Recherche nötig
- Preisspanne: 60–200 €/h

**Toptal**
- Pre-vetted Senior-Engineers
- Höheres Qualitätsniveau, höherer Preis
- Vorteil: solide Qualitätskontrolle
- Nachteil: teurer, langsamer Onboarding
- Preisspanne: 100–250 €/h

**Upwork**
- Größter Marktplatz, sehr breite Auswahl
- Vorteil: viele Optionen
- Nachteil: hohe Streuung, viel Recherche-Aufwand
- Preisspanne: 30–150 €/h (Vorsicht bei sehr günstigen Angeboten)

**Lokale Freelance-Netzwerke (DACH-Raum)**
- malt.de, freelance.de, gulp.de, freelancermap
- Vorteil: deutschsprachig, EU-Kontext, AVV einfacher
- Nachteil: oft längere Vertragsverhandlungen
- Preisspanne: 80–180 €/h

**Persönliche Netzwerke**
- LinkedIn-Kontakte, ehemalige Kollegen, lokale Tech-Meetups
- Vorteil: Vertrauen vorab da, oft günstiger oder im Tausch
- Nachteil: nicht immer verfügbar
- Preisspanne: oft Verhandlungssache, manchmal Tausch-Geschäft

### Tipps zur Auftragsvergabe

1. **Klares Briefing schreiben.** Tier-Stufe, Stack, Ziel des Audits, Deadline.
2. **Iceberg-Report mitgeben.** Spart dem Auditor Zeit.
3. **Mehrere Angebote einholen.** Mindestens 3 vergleichen.
4. **NDA unterschreiben lassen**, wenn Code Geschäftsgeheimnisse enthält.
5. **Schriftliches Ergebnis verlangen.** Keine mündlichen Audits.
6. **Folge-Termin einplanen** für Rückfragen zum Bericht.

---

## Kategorie 2 — Sicherheits-Audit (Pen-Test)

**Was ist das:** Ein spezialisierter Sicherheitsforscher greift dein System gezielt an, dokumentiert Schwachstellen, gibt Mitigations-Empfehlungen.

**Realistische Preisspanne:** 1.000–5.000 € für ein typisches Solo-Builder-Tier-3-Projekt. Tageweise: 800–1.500 €.

**Wann nötig:**
- Geld-Transaktionen über das System
- Gesundheitsdaten verarbeitet
- Login-Bereich mit Kunden-Authentifizierung
- API öffentlich zugänglich
- Branche, in der Audits Pflicht sind (Banken, Health, etc.)

### Wo finden

**Spezialisierte Pen-Test-Anbieter (DACH)**
- Cure53 (Berlin) — sehr gutes Renommee
- HackmanIT — etablierter Anbieter
- SySS — fokussiert auf Web-Apps
- Internet Security AG (Schweiz)
- Preisspanne: 1.500–5.000 € pro Audit

**Bug-Bounty-Plattformen**
- HackerOne, Intigriti, YesWeHack
- Vorteil: pay-for-results, Community statt Einzelner
- Nachteil: Setup-Aufwand, nur sinnvoll bei dauerhaft öffentlichen Systemen
- Kosten: variabel, ab 500 € für ersten Setup, dann pay-per-finding

**OWASP-Mitglieder freiberuflich**
- Auf owasp.org Chapters lokal anfragen
- Vorteil: oft sehr erfahren, fair bepreist
- Nachteil: Verfügbarkeit unsicher
- Preisspanne: 100–200 €/h

### Was du vorab klären solltest

- **Scope:** welche URLs / Endpoints werden getestet?
- **Authentifizierung:** bekommt der Tester Test-Accounts?
- **Test-Umgebung:** Live-System oder Staging?
- **Zeitfenster:** wann wird getestet (wegen Logs / False-Positives)
- **Reporting-Format:** PDF, Markdown, mündlich?
- **Re-Test:** ist ein zweiter Test nach Behebung im Preis?

---

## Kategorie 3 — DSGVO-Audit / DSB-Beratung

**Was ist das:** Ein Datenschutzexperte prüft deine technische und rechtliche Umsetzung. Punktuell, nicht als laufende Beauftragung.

**Realistische Preisspanne:** 80–150 €/Stunde. Initial-Audit für Solo-Projekt: 300–800 €. Laufende Beauftragung als externer DSB: 100–400 €/Monat.

### Wo finden

**Externe DSB-Anbieter**
- ePrivacy (Hamburg) — etabliert, deutschlandweit
- DataGuard (München) — modern, viele Solo-Selbstständige
- ALGOSEC (online, deutschlandweit)
- Preisspanne: 80–150 €/h, Pakete ab 300 €

**Anwaltskanzleien IT-Recht**
- Höhere Stundensätze (200–400 €), aber bei Streitfällen unschlagbar
- Empfohlen, wenn mehrdeutige Rechtsfragen
- Beispiele: Härting Rechtsanwälte, Schürmann Rosenthal Dreyer
- Beratungspauschalen für Initial-Check oft 500–1.500 €

**Lokale Datenschutz-Behörden (kostenlos!)**
- LfD Bayern, BLfD Niedersachsen, etc.
- Bieten kostenlose Auskünfte für Selbstständige
- Vorteil: gratis, behördlich abgesegnet
- Nachteil: Antwortzeiten oft mehrere Wochen, keine konkrete Code-Beratung

### Was du vorab klären solltest

- **Aufgabe:** einmaliger Audit oder laufende Betreuung?
- **Branche:** kennt der Anbieter dein Feld (Health, Finance, etc.)?
- **AVV:** ist der Anbieter auch bereit, AVV mit dir zu unterschreiben?
- **Reporting:** schriftlicher Befund mit Handlungsempfehlungen?

---

## Kategorie 4 — Datenschutz-Folgenabschätzung (DSFA)

**Was ist das:** Detaillierte Risikoanalyse nach Art. 35 DSGVO. Pflicht bei besonders riskanten Verarbeitungen.

**Realistische Preisspanne:** 800–3.000 € für eine vollständige DSFA durch externen DSB.

**Wann nötig:** siehe `dsgvo-self-assessment.md` Teil 6.

**Wer macht das:** Externe DSBs, die DSFAs als Spezialisierung anbieten. Listen findest du über die einschlägigen Datenschutz-Verbände wie GDD oder BvD.

---

## Kategorie 5 — Buchhaltung & Steuern (für SaaS)

**Was ist das:** Wenn du mit deinem Tool Geld einnimmst, brauchst du irgendwann Steuerberatung — gerade bei internationalen Verkäufen über Stripe / Paddle / Mollie.

**Realistische Preisspanne:** 80–200 €/h, oft Pauschalen für Solo-Selbstständige 100–300 €/Monat.

### Wo finden

**Online-Steuerberater (DACH)**
- Sevdesk (Plattform mit angeschlossenen Beratern)
- Lexoffice (Plattform mit Beratern)
- Smartsteuer + persönlicher Berater
- Lokale Steuerberater mit IT-Schwerpunkt

**Wichtig für Solo-Builder mit SaaS:**
- One-Stop-Shop (OSS) für EU-weite Mehrwertsteuer
- US-Verkäufe: Sales Tax über Paddle (Merchant of Record) elegant lösbar
- Bei Inhabergeführter Einzelfirma vs. UG/GmbH: Beratung lohnt sich früh

---

## Eskalations-Matrix

Wenn du nicht weißt, wen du brauchst:

| Symptom | Erst-Anlaufstelle |
|---|---|
| "Mein Code könnte unsicher sein" | Senior-Dev-Audit (Kategorie 1) |
| "Ich verstehe nicht, ob ich DSGVO-konform bin" | DSB-Beratung (Kategorie 3) |
| "Ich plane Tier 3 mit echtem Geld/Health-Daten" | Senior-Dev + Pen-Test + DSB (1+2+3) |
| "Ich habe einen Sicherheitsvorfall gehabt" | Spezialisierter Pen-Test-Anbieter, sofort |
| "Eine Behörde fragt nach" | Anwalt für IT-Recht, sofort |
| "Stripe lehnt Auszahlungen ab" | Steuerberater + Anwalt |
| "Ein Nutzer fordert Datenherausgabe" | DSB für Auskunfts-Prozess |

---

## Wenn das Budget nicht reicht

**Realität:** 500–3.000 € für Audits sind viel Geld für Solo-Builder am Anfang. Pragmatische Alternativen:

1. **Cross-AI-Review intensivieren** (mindestens 2 verschiedene KIs) — siehe `cross-ai-review-templates.md`
2. **Open-Source-Community-Reviews** — Reddit, Discord, Hacker News (Vorsicht: Code öffentlich!)
3. **Buddy-Reviews mit anderen Solo-Buildern** — gegenseitig prüfen, kostenfrei
4. **Tier-Reduktion erwägen** — kann das Projekt zunächst kleiner gestartet werden?
5. **Launch-Verzögerung** — bis Budget für Audit da ist
6. **Lokale Tech-Meetups** — manche Senior-Devs reviewen Code im Tausch gegen Bier oder Erfahrung

**Was nicht empfohlen wird:** Tier-3-Projekte ohne irgendeine externe Prüfung live zu schalten. Auch ein 200-€-Mini-Audit ist besser als gar nichts.

---

## Negativ-Liste (was wir nicht empfehlen)

| Anbieter-Typ | Warum nicht |
|---|---|
| "AI-Pen-Test"-Tools mit Auto-Reports | Generieren oft False Positives, ersetzen keinen Menschen |
| "Wir machen alles für 99 €"-Anbieter | Qualität meist katastrophal |
| Anbieter ohne schriftlichen Bericht | Mündliche Audits sind nicht prüfbar |
| Anbieter ohne klaren Scope | Kein Vergleich möglich, oft teure Nachforderungen |
| Selbstgebaute "DSGVO-Generatoren" als alleinige Lösung | Generatoren sind ein Start, nie das Ende |

---

## Update-Rhythmus

Diese Liste wird halbjährlich überprüft. Anbieter, die negativ auffallen, fliegen raus. Neue Anbieter werden nur nach unabhängiger Überprüfung aufgenommen.

Vorschläge oder Erfahrungsberichte als Issue mit Label `audit-providers`.

---

## Disclaimer

Diese Liste ist eine Orientierung, keine Garantie. Anbieter können sich ändern, Preise schwanken, Qualität variiert. Solo-Builder sollten eigene Recherche und Vorgespräche nicht überspringen.

Trotz aller Sorgfalt verbleibt das Restrisiko jedes Audits beim Builder.
