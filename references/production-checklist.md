# Production Checklist

> **Wann diese Datei laden:** Bei jedem Iceberg-Report (Phase 3) und bei Bedarf während des Builds, um spezifische Domänen zu prüfen.

## Zweck

Dies ist die vollständige Iceberg-Checkliste über alle sieben Audit-Domänen. Jeder Punkt wird je Tier-Stufe als **Pflicht / Empfohlen / Optional** klassifiziert.

**Lese-Konvention:**

- ✅ = Pflicht für diese Tier-Stufe
- 🟡 = Empfohlen für diese Tier-Stufe
- ⚪ = Optional / nicht erforderlich
- 🚫 = Pause-Trigger: ohne dies blockiert der Skill den Build

---

## Domäne A — Sicherheit

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Authentifizierung über etablierten Anbieter (Auth0, Clerk, Supabase Auth, Firebase Auth) | ✅ | ✅ | ✅ |
| Niemals Passwörter selbst hashen oder speichern | ✅ | ✅ | ✅ |
| API-Keys und Secrets ausschließlich in Environment Variables | ✅ | ✅ | ✅ |
| HTTPS/SSL durchgängig, kein HTTP-Fallback | ✅ | ✅ | ✅ |
| Eingabevalidierung an Server-Seite (Client-Validierung allein reicht NIE) | ✅ | ✅ | ✅ |
| Output-Encoding gegen XSS | ✅ | ✅ | ✅ |
| Parameterisierte Queries gegen SQL-Injection | ✅ | ✅ | ✅ |
| Sichere Cookie-Defaults: httpOnly, secure, sameSite | ✅ | ✅ | ✅ |
| Rate Limiting auf öffentliche Endpoints | 🟡 | ✅ | ✅ |
| CORS restriktiv konfiguriert | 🟡 | ✅ | ✅ |
| Content Security Policy (CSP) Header gesetzt | ⚪ | 🟡 | ✅ |
| 2-Faktor-Authentifizierung für Admin-Zugänge | ⚪ | ✅ | ✅ |
| Brute-Force-Schutz auf Login | 🟡 | ✅ | ✅ |
| Dependency-Audit automatisiert (`npm audit`, `pip-audit`) | 🟡 | ✅ | ✅ |
| Penetrationstest durch externen Anbieter | ⚪ | ⚪ | ✅ |
| Keine Geheimnisse in Logs oder Error-Messages | ✅ | ✅ | ✅ |

---

## Domäne B — Datenschutz & Compliance

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Klar dokumentiert: welche personenbezogenen Daten verarbeitet werden | 🟡 | ✅ | ✅ |
| Datenflussdiagramm: woher kommen Daten, wohin gehen sie | ⚪ | ✅ | ✅ |
| Datenschutzerklärung vorhanden und aktuell | ⚪ | ✅ | ✅ |
| Cookie-Banner DSGVO-konform (echtes Opt-In, kein Dark-Pattern) | ⚪ | ✅ | ✅ |
| Auftragsverarbeitungsverträge (AVV) mit allen Drittanbietern unterschrieben | ⚪ | ✅ | ✅ |
| Hosting in EU für EU-Daten (oder Standardvertragsklauseln dokumentiert) | 🟡 | ✅ | ✅ |
| Löschkonzept dokumentiert (welche Daten wann automatisch gelöscht werden) | ⚪ | ✅ | ✅ |
| Auskunftsrecht umsetzbar (Daten-Export pro Person möglich) | ⚪ | ✅ | ✅ |
| Recht auf Vergessenwerden umsetzbar (vollständige Löschung pro Person möglich) | ⚪ | ✅ | ✅ |
| Bei besonderen Kategorien (Art. 9 DSGVO): explizite Einwilligung dokumentiert | – | – | 🚫 |
| Bei Daten von Minderjährigen: Eltern-Einwilligungs-Konzept | – | – | 🚫 |
| Datenpannen-Meldekonzept dokumentiert (72h-Frist!) | ⚪ | ✅ | ✅ |
| Datenschutz-Folgenabschätzung (DSFA) bei besonders riskanten Verarbeitungen | – | ⚪ | ✅ |
| Verzeichnis von Verarbeitungstätigkeiten geführt | ⚪ | 🟡 | ✅ |

---

## Domäne C — Skalierung & Performance

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Datenbank-Indexes auf häufig abgefragten Spalten | ⚪ | 🟡 | ✅ |
| N+1-Queries vermieden | 🟡 | ✅ | ✅ |
| Caching für teure Operationen (Redis, Edge-Cache, in-memory) | ⚪ | 🟡 | ✅ |
| CDN für statische Assets | ⚪ | 🟡 | ✅ |
| Datenbank-Connection-Pooling konfiguriert | ⚪ | ✅ | ✅ |
| Lange Operationen asynchron (Queue, Background Job) | ⚪ | ✅ | ✅ |
| API-Pagination bei Listen-Endpoints | 🟡 | ✅ | ✅ |
| Lasttest mit realistischen Szenarien durchgeführt | ⚪ | ⚪ | ✅ |
| Auto-Scaling konfiguriert (oder bewusst dagegen entschieden) | ⚪ | 🟡 | ✅ |
| Datenbank-Skalierungs-Pfad bekannt (Read-Replicas, Sharding-Strategie) | ⚪ | ⚪ | ✅ |

---

## Domäne D — Verlässlichkeit & Betrieb

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Automatisierte Backups konfiguriert | 🟡 | ✅ | ✅ |
| Backup-Frequenz: mind. wöchentlich (T2), mind. täglich (T3) | – | ✅ | ✅ |
| Backup-Restore mindestens einmal getestet | ⚪ | ✅ | ✅ |
| Backups verschlüsselt und in zweiter Region gelagert | ⚪ | 🟡 | ✅ |
| Monitoring eingerichtet (Sentry, Logtail, Better Stack o.ä.) | 🟡 | ✅ | ✅ |
| Alerts bei kritischen Fehlern aktiv | ⚪ | ✅ | ✅ |
| Strukturierte Logs (JSON), keine sensiblen Daten in Logs | ✅ | ✅ | ✅ |
| Health-Check-Endpoint vorhanden | ⚪ | ✅ | ✅ |
| Uptime-Monitoring extern (UptimeRobot, BetterStack) | ⚪ | ✅ | ✅ |
| Rollback-Strategie dokumentiert | ⚪ | ✅ | ✅ |
| Datenbank-Migrations rückwärts ausführbar | ⚪ | ✅ | ✅ |
| Status-Page bei Tier-3-Projekten | ⚪ | ⚪ | ✅ |
| Incident-Response-Plan dokumentiert | ⚪ | 🟡 | ✅ |

---

## Domäne E — Code-Qualität

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Code in Git versioniert | ✅ | ✅ | ✅ |
| Sinnvolle Commit-Messages | 🟡 | ✅ | ✅ |
| README mit Setup, Deployment, Troubleshooting | ✅ | ✅ | ✅ |
| Linter konfiguriert (ESLint, Ruff, etc.) | 🟡 | ✅ | ✅ |
| Code-Formatter konfiguriert (Prettier, Black, etc.) | ⚪ | ✅ | ✅ |
| Type-Checking aktiv (TypeScript, mypy, etc.) | 🟡 | ✅ | ✅ |
| Tests für kritische User-Pfade | ⚪ | ✅ | ✅ |
| CI/CD-Pipeline mit automatischen Tests | ⚪ | 🟡 | ✅ |
| Code-Coverage > 60% bei kritischen Pfaden | ⚪ | ⚪ | ✅ |
| Jeder externe API-Call gekapselt mit Error-Handling | ✅ | ✅ | ✅ |
| Keine TODO-Kommentare ohne Issue-Verweis | ⚪ | 🟡 | ✅ |

---

## Domäne F — Wirtschaftlichkeit

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Kostenprojektion für 1k / 10k / 100k Nutzer dokumentiert | 🟡 | ✅ | ✅ |
| API-Limits gesetzt, um Kostenfallen zu verhindern | ✅ | ✅ | ✅ |
| Budget-Alerts auf Cloud-Konten konfiguriert | 🟡 | ✅ | ✅ |
| Vendor-Lock-in-Bewertung dokumentiert (wie schwer wäre Anbieter-Wechsel?) | ⚪ | 🟡 | ✅ |
| Mindestens eine Alternative pro kritischem Anbieter bekannt | ⚪ | 🟡 | ✅ |
| Payment-Provider mit klaren Gebühren-Strukturen (Stripe, Mollie, Paddle) | – | ✅ | ✅ |
| Wiederkehrende Kosten transparent dokumentiert | 🟡 | ✅ | ✅ |
| Cost-per-User berechnet und überwacht | ⚪ | 🟡 | ✅ |

---

## Domäne G — Bus-Faktor (Solo-spezifisch)

Diese Domäne ist Solo-Builder-Pflicht. Sie behandelt das Risiko, dass das Projekt an einer einzelnen Person hängt.

| Prüfpunkt | T1 | T2 | T3 |
|---|---|---|---|
| Liste aller Konten, API-Keys, Domains, die nur an dir hängen | 🟡 | ✅ | ✅ |
| Zugangsdaten in Passwort-Manager mit Notfall-Zugang (Bitwarden, 1Password) | 🟡 | ✅ | ✅ |
| Notfall-Übergabe-Dokument für eine Vertrauensperson | ⚪ | ✅ | ✅ |
| Technische Doku ausreichend, um Projekt ohne dich weiterzuführen | ⚪ | 🟡 | ✅ |
| Domain-Namen auf einen Account gebucht, dessen Verlust nicht das Ende bedeutet | 🟡 | ✅ | ✅ |
| Geschäftskritische Drittanbieter-Konten (Stripe, Hosting): Vererbungs-Konzept | – | 🟡 | ✅ |
| Schriftliche "Wenn ich morgen nicht mehr kann"-Anleitung | ⚪ | 🟡 | ✅ |
| Zwei-Personen-Prinzip für kritische Aktionen, wo möglich (auch wenn die zweite Person extern ist) | ⚪ | ⚪ | 🟡 |

**Hinweis:** Bus-Faktor-Doku ist die unbeliebteste Aufgabe für Solo-Builder, aber die wertvollste, wenn sie gebraucht wird. Ein Tier-3-Projekt ohne Bus-Faktor-Plan ist ein potenzieller Notfall in Verkleidung.

---

## Verwendung beim Iceberg-Report

Beim Erstellen des `ICEBERG-REPORT.md` (siehe SKILL.md Phase 3.1) werden die Punkte dieser Checkliste durchgegangen und in drei Kategorien einsortiert:

1. **✅ Erledigt** — Punkt ist im Build adressiert
2. **⚠️ Bewusst aufgeschoben** — Punkt ist nicht adressiert, aber die Tier-Stufe lässt das zu
3. **🚨 Muss vor Launch behoben werden** — Punkt ist Pflicht für die Tier-Stufe und fehlt noch

**Pause-Trigger-Punkte (🚫)** in der Tabelle blockieren den Build aktiv. Sie können nur durch explizite Begründung im Annahmen-Log umgangen werden.

---

## Erweiterungen pro Branchenprofil

Branchenprofile (siehe `profiles/`) können diese Checkliste **erweitern**, nicht reduzieren. Beispiele:

- `medical.yaml` ergänzt: PVV-Anforderungen, MDR-Hinweise, ePA-Schnittstellen
- `ecommerce.yaml` ergänzt: Widerrufsrecht-Doku, Versand-Logik, Buchhaltungs-Schnittstellen
- `saas.yaml` ergänzt: Multi-Tenant-Sicherheit, Subscription-Lifecycle, Trial-Logik

Default-Profil enthält keine branchenspezifischen Erweiterungen.

---

## Aktualisierung dieser Checkliste

Diese Checkliste wird quartalsweise im Repo überprüft. Vorschläge zur Erweiterung als Issue mit Label `production-checklist` einreichen. Begründung mit Quelle (Studie, Vorfall, Best Practice) erforderlich.
