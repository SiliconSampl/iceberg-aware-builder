# Managed Services Recommendations

> **Wann diese Datei laden:** Wenn der Skill konkrete Anbieter-Vorschläge ausspricht, z.B. für Hosting, Datenbank, Auth, Payments, Monitoring. Wenn der User eigene Präferenzen in `iceberg.config.yaml` gesetzt hat, deren Werte nutzen.

## Zweck

Solo-Builder haben keine Zeit, jede Architektur-Entscheidung selbst zu erforschen. Diese Datei gibt **neutrale, begründete** Empfehlungen für die wichtigsten Service-Kategorien, immer mit mindestens einer Alternative.

## Grundprinzipien dieser Liste

- **Keine Affiliate-Links.** Keine versteckten Sponsoring-Beziehungen.
- **Mindestens eine Alternative pro Empfehlung.** Vendor-Lock-in soll bewusste Entscheidung sein.
- **Begründung statt Behauptung.** Warum gerade dieser Service?
- **EU-Hosting-Optionen klar markiert.** Wichtig für DSGVO-Region-Konfiguration.
- **Free-Tier-Verfügbarkeit erwähnt**, falls vorhanden.
- **Stand der Empfehlungen:** quartalsweise überprüft, im Repo unter `CHANGELOG.md` dokumentiert.

---

## Hosting

### Empfehlung: Vercel
- **Stärken:** Null-Konfiguration für Next.js, automatisches CDN, gute DX, EU-Region verfügbar
- **Schwächen:** teuer ab Tier 2, eigene Infrastruktur (Vendor-Lock-in)
- **Free-Tier:** ja, für Hobby-Projekte ausreichend
- **EU-Hosting:** ja (frankfurt, dublin)
- **Wann passend:** Frontend-lastige Projekte, Tier 1–2

### Alternative: Netlify
- **Stärken:** ähnlich wie Vercel, etwas neutraler bei Frameworks
- **Schwächen:** weniger Next.js-Integration
- **Wann passend:** statische Sites, Jamstack, Tier 1–2

### Alternative: Cloudflare Pages / Workers
- **Stärken:** sehr günstig, weltweites Edge-Netzwerk, EU-Hosting möglich
- **Schwächen:** Edge-Runtime-Einschränkungen
- **Wann passend:** Globale Tools mit hohem Traffic, alle Tiers

### Alternative für Self-Managed: Hetzner Cloud
- **Stärken:** EU-Hosting (Deutschland), sehr günstig, volle Kontrolle
- **Schwächen:** mehr DevOps-Aufwand, kein Auto-CDN
- **Wann passend:** Solo-Builder mit DevOps-Erfahrung, DSGVO-strikte Tier-3-Projekte

---

## Datenbank

### Empfehlung: Supabase
- **Stärken:** PostgreSQL + Auth + Storage in einem, gute DX, OSS-Backbone
- **Schwächen:** noch jung, manche Enterprise-Features fehlen
- **Free-Tier:** ja, großzügig
- **EU-Hosting:** ja (frankfurt)
- **Wann passend:** schnelle Builds Tier 1–2, oft auch Tier 3 mit Vorsicht

### Alternative: Neon
- **Stärken:** Serverless PostgreSQL, automatische Skalierung, Branching-Datenbanken (toll für Tests)
- **Schwächen:** keine eingebaute Auth
- **EU-Hosting:** ja
- **Wann passend:** PostgreSQL-only, ohne Auth-Bedarf

### Alternative: PlanetScale
- **Stärken:** MySQL-kompatibel, sehr skalierbar, gute Branching-Funktion
- **Schwächen:** kein FK-Constraint-Support, US-fokussiert
- **Wann passend:** wenn MySQL-Stack vorhanden

### Alternative: Firebase Firestore
- **Stärken:** Realtime-Sync out-of-the-box, Google-Ökosystem
- **Schwächen:** NoSQL-Denkmodell, Vendor-Lock-in stark, US-Hosting
- **Wann passend:** Realtime-Apps, Mobile-First, kein DSGVO-Druck

---

## Authentifizierung

### Empfehlung: Clerk
- **Stärken:** sehr gute DX, Magic Links, OAuth, MFA, Multi-Tenant out-of-the-box
- **Schwächen:** kostenpflichtig ab gewisser Nutzung, US-Hosting (für DSGVO-strikte Projekte prüfen)
- **Free-Tier:** ja, bis 10.000 monatlich aktive Nutzer
- **Wann passend:** B2C oder B2B Tier 1–2

### Alternative: Auth0
- **Stärken:** Enterprise-Standard, sehr ausgereift, viele Integrationen
- **Schwächen:** komplex, teuer ab gewisser Skala
- **EU-Hosting:** ja
- **Wann passend:** Tier 3, regulierte Branchen

### Alternative: Supabase Auth
- **Stärken:** integriert mit Supabase-Stack, kostenlos im Free-Tier
- **Schwächen:** weniger Enterprise-Features
- **Wann passend:** wenn ohnehin Supabase-Stack genutzt wird

### Alternative: Hanko, Logto (Open Source)
- **Stärken:** EU-Anbieter (Hanko), Open Source, self-hostable
- **Schwächen:** weniger reif, kleinere Community
- **Wann passend:** strikte DSGVO-Anforderungen, Open-Source-Pflicht

---

## Payments

### Empfehlung: Stripe
- **Stärken:** Industriestandard, beste DX, viele Funktionen (Subscriptions, Connect, Tax)
- **Schwächen:** US-Hosting (Daten gehen in die USA), Gebühren mittelhoch
- **Wann passend:** internationale Tier-2 / Tier-3-Projekte

### Alternative: Mollie
- **Stärken:** EU-Anbieter (Niederlande), DSGVO-freundlich, viele europäische Zahlungsmethoden
- **Schwächen:** weniger Features als Stripe, kleinere globale Reichweite
- **Wann passend:** EU-fokussierte Tier-2 / Tier-3-Projekte

### Alternative: Paddle
- **Stärken:** Merchant-of-Record (sie übernehmen Steuer-Compliance), für SaaS-Solos goldwert
- **Schwächen:** höhere Gebühren, weniger flexibel
- **Wann passend:** internationale SaaS, wo Steuer-Compliance abschreckt

### Wichtig
PCI-DSS: Die genannten Anbieter übernehmen das. **Niemals selbst Kreditkartendaten verarbeiten oder speichern** — das ist ein Pause-Trigger.

---

## Monitoring & Error Tracking

### Empfehlung: Sentry
- **Stärken:** Industriestandard, gute Stack-Traces, Replay-Sessions
- **Schwächen:** US-Hosting (für DSGVO mit Vorsicht)
- **Free-Tier:** ja, 5.000 errors/Monat
- **Wann passend:** alle Tiers

### Alternative: Better Stack (ehemals Logtail)
- **Stärken:** Logs + Uptime + Status-Page in einem, EU-Region
- **Schwächen:** weniger spezialisiert auf Code-Errors als Sentry
- **Wann passend:** wenn Uptime-Monitoring auch gebraucht wird

### Alternative: GlitchTip
- **Stärken:** Open Source, Sentry-API-kompatibel, self-hostable
- **Schwächen:** kleinere Community
- **Wann passend:** strikte DSGVO oder Self-Hosting-Pflicht

---

## E-Mail (transaktional)

### Empfehlung: Resend
- **Stärken:** sehr gute DX, modern, einfache Integration mit React-E-Mails
- **Schwächen:** US-Hosting (für DSGVO mit Vorsicht), noch jung
- **Free-Tier:** ja, 3.000/Monat
- **Wann passend:** Tier 1–2, moderne Stacks

### Alternative: Postmark
- **Stärken:** sehr hohe Zustellrate, Fokus auf Transaktions-E-Mails
- **Schwächen:** teurer
- **Wann passend:** kritische E-Mails (Passwort-Reset, Rechnungen)

### Alternative: Mailjet
- **Stärken:** EU-Anbieter (Frankreich), DSGVO-freundlich
- **Schwächen:** ältere DX
- **Wann passend:** EU-strikte Projekte

### Alternative: SendGrid
- **Stärken:** sehr ausgereift, viele Features
- **Schwächen:** komplexere DX, US-Hosting
- **Wann passend:** wenn Marketing-E-Mails dazukommen

---

## Datei-Storage

### Empfehlung: Cloudflare R2
- **Stärken:** S3-kompatibel, keine Egress-Kosten (!), günstig
- **Schwächen:** noch jung
- **EU-Hosting:** ja
- **Wann passend:** alle Tiers

### Alternative: Supabase Storage
- **Stärken:** integriert mit Supabase-Stack
- **Schwächen:** Limits im Free-Tier
- **Wann passend:** wenn Supabase ohnehin genutzt wird

### Alternative: Backblaze B2
- **Stärken:** sehr günstig, S3-kompatibel
- **Schwächen:** US-Hosting, weniger Edge-Features
- **Wann passend:** Backup-Storage

---

## Privacy-Friendly Analytics

### Empfehlung: Plausible
- **Stärken:** EU-Anbieter (Estland), DSGVO-konform ohne Cookie-Banner, sehr gute Doku
- **Schwächen:** kostenpflichtig (kein Free-Tier)
- **Wann passend:** alle Tiers, wo Tracking nötig aber DSGVO-Stress vermieden werden soll

### Alternative: Umami
- **Stärken:** Open Source, self-hostable, modern
- **Schwächen:** Self-Hosting-Aufwand
- **Wann passend:** technisch versierte Solo-Builder

### Alternative: Matomo
- **Stärken:** OSS, sehr feature-reich, EU-Hosting möglich
- **Schwächen:** komplex, schwerer als Plausible
- **Wann passend:** wenn Marketing-Insights nötig sind

### Was nicht empfohlen wird

**Google Analytics 4 ohne explizite Begründung.** Datenfluss in die USA, DSGVO-Risiko, Cookie-Banner-Pflicht. Wenn der User darauf besteht: im Annahmen-Log dokumentieren, mit Hinweis auf Risiken.

---

## CDN

In der Regel im Hosting-Anbieter inkludiert (Vercel, Netlify, Cloudflare). Bei Self-Hosting:

### Empfehlung: Cloudflare
- **Stärken:** Free-Tier sehr großzügig, EU-Server, viele Sicherheits-Features
- **Wann passend:** alle Self-Hosted-Setups

### Alternative: bunny.net
- **Stärken:** EU-Anbieter (Slowenien), sehr günstig
- **Wann passend:** EU-strikte Projekte, kosten-sensible

---

## Was bewusst NICHT empfohlen wird

| Service | Grund |
|---|---|
| AWS direkt | zu komplex für Solo-Builder, Vendor-Lock-in stark, Kosten unvorhersehbar |
| Google Cloud direkt | gleiche Gründe wie AWS |
| Self-Hosting auf eigenem Server | Bus-Faktor-Risiko zu hoch für Solo |
| MongoDB Atlas (für Tier 2+) | NoSQL ohne klare Notwendigkeit ist meist Overkill |
| Heroku | seit Salesforce-Übernahme Preisstruktur unattraktiv |

---

## Wenn der User schon einen Stack hat

Wenn die `iceberg.config.yaml` bereits `managed_services_preference`-Werte enthält, **diese nutzen** und nicht überstimmen. Falls die User-Wahl bekannte Probleme hat (z.B. `auth: self-hosted` für Tier 3), das **einmalig** kommentieren:

> "Du hast 'self-hosted Auth' konfiguriert. Bei Tier 3 ist Eigenbau-Auth ein hohes Risiko. Möchtest du das beibehalten oder auf einen etablierten Anbieter wechseln?"

Bei Bestätigung des Users: respektieren und im Annahmen-Log dokumentieren.

---

## Update-Rhythmus

Diese Empfehlungen werden quartalsweise überprüft. Service-Wechsel, Preisänderungen, neue Anbieter, ausgestiegene Anbieter — alle Änderungen dokumentiert in `CHANGELOG.md`.

Vorschläge für neue Services oder Korrekturen als Issue mit Label `managed-services`.
