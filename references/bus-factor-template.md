# Bus-Factor-Plan Template

> **Wann diese Datei laden:** In Phase 3 beim Erzeugen des `BUS-FACTOR-PLAN.md` für jedes Projekt. Pflicht ab Tier 2.

## Was ist der Bus-Faktor?

Der Bus-Faktor ist die Anzahl der Personen, deren plötzlicher Ausfall ein Projekt zum Erliegen bringt. Bei Solo-Buildern ist der Bus-Faktor immer **1** — das bedeutet: wenn dir morgen etwas zustößt (Krankheit, Unfall, Burnout, Tod), liegt das Projekt brach.

Diese Realität ist unangenehm. Sie zu ignorieren ist verantwortungslos, sobald andere Menschen oder echte Daten beteiligt sind.

## Warum das wichtig ist

- **Kunden** stehen ohne funktionierendes Tool da
- **Daten** sind potenziell unzugänglich oder gehen verloren
- **Verträge** laufen weiter, obwohl niemand erfüllt
- **Domains, Hosting, SaaS-Konten** kosten Geld, das niemand stoppt
- **Familie / Erben** stehen vor unmöglicher Aufgabe ohne Doku

## Wer braucht einen Bus-Factor-Plan?

| Tier | Bus-Factor-Plan |
|---|---|
| 1 | Empfohlen |
| 2 | Pflicht |
| 3 | Pflicht plus jährliche Aktualisierung |

---

## Template: BUS-FACTOR-PLAN.md

Das folgende Template wird in jedes Projekt unter `BUS-FACTOR-PLAN.md` ausgerollt. Inhalte werden vom Solo-Builder ausgefüllt — der Skill kann initiale Werte aus dem Build-Prozess vorbefüllen.

```markdown
# Bus-Factor-Plan

**Projekt:** [Name]
**Letzte Aktualisierung:** [YYYY-MM-DD]
**Aktueller Maintainer:** [Name, Kontakt]
**Status des Projekts:** [aktiv / Wartungsmodus / Sunset geplant]

---

## Wenn ich morgen ausfalle

Dieser Plan ist für die Person gedacht, die im Notfall mein Projekt 
übernehmen oder sauber abwickeln muss. Sie soll ohne mich verstehen, 
was zu tun ist.

### Vertrauensperson(en) für den Notfall

| Rolle | Name | Kontakt | Zugriff auf |
|---|---|---|---|
| Primär-Vertrauensperson | [Name] | [E-Mail / Telefon] | Passwort-Manager-Notfall |
| Steuerberater | [falls vorhanden] | [Kontakt] | Buchhaltung, Verträge |
| Anwalt / DSB | [falls vorhanden] | [Kontakt] | Rechts-/Compliance-Fragen |

---

## 1. Zugänge & Geheimnisse

### Passwort-Manager
- **Tool:** [z.B. Bitwarden, 1Password]
- **Notfall-Zugang aktiviert für:** [Vertrauensperson-Name]
- **Wie der Notfall-Zugang funktioniert:** [Kurze Beschreibung des Prozesses]

### Wichtige Konten (Top-Level)
| Service | Zweck | Wo Login-Daten | Was im Notfall tun |
|---|---|---|---|
| Domain-Registrar | Domains halten | Passwort-Manager | NICHT verlieren — Domains sind unersetzlich |
| Hosting | App läuft hier | Passwort-Manager | Bei Sunset: nach Datenexport kündigen |
| Datenbank | Daten liegen hier | Passwort-Manager | Backup vor Schließung machen |
| Auth-Provider | Logins | Passwort-Manager | Nutzer informieren bei Wechsel |
| Payment-Provider | Geldfluss | Passwort-Manager | Auszahlungs-Konto prüfen, Verträge kündigen |
| E-Mail-Service | Notifications | Passwort-Manager | Domain-Owner informieren |
| Monitoring | Error-Tracking | Passwort-Manager | Kann gekündigt werden |
| GitHub / Git-Hosting | Code | Passwort-Manager | Repo entweder transferieren oder archivieren |

### Wo Geheimnisse liegen
- **API-Keys:** [welcher Passwort-Manager-Eintrag / welche .env-Datei lokal / welche Cloud]
- **SSH-Keys:** [Speicherort + Backup-Speicherort]
- **Verschlüsselungs-Schlüssel:** [Ort + Wiederherstellungs-Anleitung]
- **2FA-Backup-Codes:** [Speicherort, idealerweise offline]

---

## 2. Wie das Tool läuft

### Architektur in 3 Sätzen
[Knappe Beschreibung: was läuft wo, was hängt woran]

Beispiel:
> Frontend liegt auf Vercel (vercel.com/myaccount/myproject). Datenbank 
> ist Supabase (frankfurt). Auth über Clerk. Payments über Stripe. 
> E-Mails über Resend. Monitoring via Sentry.

### Deploy-Prozess
- **Wie wird deployed:** [z.B. push auf main → Vercel deployed automatisch]
- **Wer kann deployen:** [Wer hat Repo-Zugang]
- **Was tun bei Deploy-Problemen:** [Rollback-Anleitung]

### Wichtige laufende Prozesse
- [Cron-Jobs, Background Jobs, Schedulers — welche, wo, was passiert wenn sie ausfallen]

---

## 3. Verträge & Kosten

### Laufende Kosten pro Monat
| Service | Kosten | Vertragslaufzeit | Kündigungsfrist | Vertrag liegt |
|---|---|---|---|---|
| [Beispiel: Vercel Pro] | 20 €/Monat | monatlich | jederzeit | E-Mail-Account |
| [Beispiel: Supabase Pro] | 25 €/Monat | monatlich | jederzeit | E-Mail-Account |
| [Beispiel: Domain] | 12 €/Jahr | jährlich | 30 Tage vor Ablauf | Domain-Registrar |

**Gesamt monatlich:** [Summe]

### Wo sind die Rechnungen
- **Buchhaltungs-Tool:** [z.B. sevdesk, lexoffice]
- **Login-Daten:** Passwort-Manager
- **Steuerberater-Zugang:** [ja/nein]

### Auftragsverarbeitungsverträge (AVV)
- **Sammlung liegt:** [Pfad / Cloud-Speicher]
- **Jahres-Review:** wer prüft, ob Anbieter sich geändert haben

---

## 4. Kunden & Verpflichtungen

### Aktuelle Kunden / Nutzer
- **Anzahl:** [aktuell]
- **Kontaktliste:** [wo gespeichert]
- **Vertragliche Verpflichtungen:** [SLA, Verfügbarkeitszusagen, etc.]

### Wenn ich ausfalle, müssen Kunden informiert werden über:
- E-Mail-Liste in [Tool/Datei]
- Vorlage für Notfall-Mail in [Pfad]
- Frist: innerhalb 7 Tagen ab Ausfall, ASAP bei Tier 3

### Wenn das Tool sofort abgeschaltet werden müsste
- **Sofort-Abschalt-Anleitung:** siehe `SUNSET-PLAN.md`
- **Wer hat Berechtigung dazu:** [Vertrauensperson]

---

## 5. Code & Daten-Hoheit

### Code-Repository
- **Wo:** [GitHub / GitLab / etc.]
- **Owner:** [Account]
- **Im Notfall:** Repo an [Vertrauensperson] transferieren oder archivieren

### Daten-Backups
- **Wo liegen Backups:** [Speicherort]
- **Frequenz:** [täglich / wöchentlich / monatlich]
- **Restore-Anleitung:** [Pfad zu README oder Skript]
- **Letzter erfolgreicher Restore-Test:** [Datum]

### Geistiges Eigentum
- **Wem gehört der Code:** [mir / Firma X / Lizenzfrei OSS]
- **Lizenz:** [MIT / proprietär / etc.]
- **Verkauf möglich:** [ja/nein, Bedingungen]

---

## 6. Was im konkreten Notfall zu tun ist

### Szenario A: Ich bin nur kurzzeitig ausgefallen (Krankheit, Urlaub > 2 Wochen ungeplant)
1. Vertrauensperson informiert Kunden via Vorlagen-E-Mail
2. Kein Deploy, kein Code-Change — nur Monitoring beobachten
3. Bei Ausfällen: Service-Provider kontaktieren (alle haben 24/7-Support)
4. Bei kritischen Bugs: ggf. Rollback durch Vertrauensperson

### Szenario B: Ich bin dauerhaft nicht mehr verfügbar
1. Vertrauensperson aktiviert Notfall-Zugang im Passwort-Manager
2. Entscheidung: Projekt übernehmen, verkaufen oder abwickeln?
3. Bei Übernahme/Verkauf: siehe `SUNSET-PLAN.md` Abschnitt "Übergabe an Nachfolger"
4. Bei Abwicklung: siehe `SUNSET-PLAN.md` Abschnitt "Sauberes Abschalten"

### Szenario C: Akuter Sicherheitsvorfall
1. Wenn Vertrauensperson nicht technisch genug ist:
   - Externer Dienstleister anrufen: [Name + Kontakt aus `external-audit-providers.md`]
   - Diensteanbieter informieren (Hosting, DB)
2. Bei DSGVO-Datenpanne: 72-Stunden-Frist beachten
   - Behörde: [zuständige Aufsichtsbehörde]
   - DSB: [Kontakt falls extern]

---

## 7. Verkaufs-Tauglichkeit

Falls jemand das Tool kaufen oder übernehmen möchte:

- **Bewertungs-Indikatoren:** [Umsatz, Nutzerzahl, MRR]
- **Übergabe-Aufwand:** [realistische Schätzung in Stunden]
- **Was im Verkauf enthalten ist:** [Code, Domains, Marke, Kundenliste, Verträge]
- **Was nicht enthalten ist:** [persönliche Konten, falls genutzt]
- **Mindestpreis-Vorstellung:** [optional]

---

## 8. Aktualisierungs-Pflicht

Dieser Plan wird **mindestens einmal pro Jahr** aktualisiert. Im Iceberg-Aware-Builder ist das als jährlicher Review eingeplant.

Außerdem aktualisieren bei:
- Wechsel der Vertrauensperson
- Neuer Drittanbieter hinzugekommen
- Domain umgezogen
- Größere Architektur-Änderung
- Vertragsänderungen

**Letzter Review:** [YYYY-MM-DD]
**Nächster Review fällig:** [YYYY-MM-DD]

---

## 9. Sicherheits-Hinweise

- **Diesen Plan NICHT öffentlich machen.** Er enthält Hinweise auf Konten, Strukturen, möglicherweise sensible Anbieter-Listen.
- **Im verschlüsselten Repo / privaten Storage halten.** Nicht im öffentlichen GitHub.
- **Vertrauensperson hat Klartext-Kopie**, idealerweise offline (gedruckt im Tresor) plus digital (verschlüsselt).
- **Niemals API-Keys oder Passwörter direkt in diesem Dokument.** Nur Verweise auf den Passwort-Manager.
```

---

## Hinweise zum Ausfüllen

### Wer ist die Vertrauensperson?

Sie sollte:
- **Erreichbar** sein (nicht im selben Auto wie du, idealerweise andere Stadt)
- **Vertrauenswürdig** genug, um Kunden-Informationen zu sehen
- **Erwachsen** und entscheidungsfähig (juristisch, organisatorisch)
- **Eingewilligt** haben, diese Rolle zu übernehmen — nicht ohne Wissen einsetzen

Häufige Wahl: Lebenspartner, langjähriger Freund, Geschwister, Steuerberater, Anwalt.

**Was die Vertrauensperson nicht sein muss:** technisch versiert. Sie organisiert die Übergabe oder Abwicklung — die technische Arbeit wird ggf. an externe Dienstleister vergeben.

### Notfall-Zugang einrichten

**Bitwarden Premium / Enterprise:** Hat eingebauten Notfall-Zugang. Person wird hinterlegt, kann nach selbstgewählter Wartezeit (z.B. 7 Tage) Zugang anfordern. Du wirst informiert und kannst innerhalb der Wartezeit ablehnen — wenn nicht, bekommt die Person Vollzugriff.

**1Password:** Hat eine ähnliche Funktion ("Familienverwaltung" / "Notfallkit").

**Alternativ:** Tresor / Banktresor mit Master-Passwort und Anleitung zum digitalen Zugang.

### Häufige Fehler beim Bus-Factor-Plan

| Fehler | Konsequenz |
|---|---|
| Vertrauensperson nicht informiert | Niemand weiß im Ernstfall, was zu tun ist |
| Nur digital, kein offline-Backup | Wenn der Cloud-Account auch dich verlangt: Plan unzugänglich |
| Veraltete Anbieter-Liste | Wichtige Verträge werden nicht abgewickelt |
| Plan auf öffentlichem GitHub | Sicherheits-Risiko |
| Domain auf einem Privatkonto, das niemand kennt | Domain läuft ab, kein Zugriff möglich |
| Keine 2FA-Backup-Codes | Notfall-Zugang scheitert an 2FA |

---

## Disclaimer

Dieser Bus-Factor-Plan deckt die operativen Aspekte ab. Für **rechtliche Nachfolge-Regelung** (Erbschaft des Geschäfts, GmbH-Anteile, Marken, Patente): zusätzlich Anwalt einschalten und Testament / Vorsorgevollmacht prüfen.

Solo-Builder unterschätzen oft, dass Tools in der Hand von Erben juristisch komplex werden. Eine Stunde Anwalt für 200 € ist deutlich günstiger als ein jahrelanges Erbschaftsverfahren ohne Plan.
