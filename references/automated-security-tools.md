# Automated Security Tools

> **Wann diese Datei laden:** In Phase 2.5 (Hardening-Phase) jedes Tier-2- und Tier-3-Builds. Bei Tier 1 optional, aber sehr empfohlen — kostet ein paar Minuten und findet Klassen von Fehlern, die keine KI sieht.

## Zweck

KIs reviewen Code mit ihren eigenen blinden Flecken. Automatisierte Werkzeuge prüfen **mechanisch** gegen reale CVE-Datenbanken, bekannte Misconfigurations, fehlende HTTP-Header und SSL-Probleme. Sie ersetzen kein Cross-AI-Review — sie ergänzen es um die Lücke, die jede KI hat.

**Der größte Einzelhebel zum Awareness-Gewinn (geschätzt 8–10%).**

## Regel des Skills

In Phase 2.5 wird der User durch die folgenden Tools geführt. Der Skill liest oder erfragt deren Output und übersetzt ihn in deutsche Klartext-Empfehlungen mit drei Prioritäten:

- 🚨 **Sofort beheben** — bekannte kritische CVE / aktiv ausgenutzte Lücke
- ⚠️ **Vor Launch beheben** — bekannte Schwachstelle ohne aktives Exploit, aber behebbar
- 💡 **Im Auge behalten** — Misconfiguration ohne akute Gefahr

Keine Tool-Empfehlung ohne Begründung. Wenn ein Tool nicht passt (z.B. `npm audit` für ein Python-Projekt), wird die jeweilige Alternative genannt.

---

## Tool-Set pro Stack

### Node.js / TypeScript / Next.js

```bash
# 1. Standard-Audit (kostet 10 Sekunden)
npm audit --production

# 2. Verbesserte Variante (filtert Noise, gruppiert Findings)
npx better-npm-audit audit

# 3. Statisches Linting auf Security-Patterns
npx eslint . --no-eslintrc --config <(echo '{
  "extends": ["plugin:security/recommended-legacy"],
  "plugins": ["security"]
}')

# 4. Secrets-Scan (kostet 30 Sekunden, findet hartcodierte Keys)
npx trufflehog filesystem . --no-update
```

**Was der Skill mit den Outputs macht:**
- `npm audit` "high" oder "critical" → automatisch in Iceberg-Report als 🚨
- `npm audit` "moderate" → ⚠️
- Secrets-Scan-Treffer → IMMER 🚨 + Anweisung: Key rotieren, Git-History bereinigen

### Python

```bash
# 1. Dependency-Audit (PyPA-Tool, sehr verlässlich)
pip-audit

# 2. Alternative mit OSV-Datenbank
safety check --full-report

# 3. Code-Statik mit Security-Fokus
bandit -r . -lll  # -lll = nur high severity

# 4. Secrets-Scan
detect-secrets scan --baseline .secrets.baseline
```

### Rust / Go

```bash
# Rust
cargo audit
cargo deny check

# Go
govulncheck ./...
nancy sleuth < <(go list -json -deps ./...)
```

### Container / Dockerfile

```bash
# Aquasec Trivy — findet CVEs in Base-Images
trivy image <dein-image-tag>
trivy fs --security-checks vuln,config,secret .

# Hadolint für Dockerfile-Linting
hadolint Dockerfile
```

### Generisch (alle Stacks)

```bash
# Semgrep mit OWASP-Top-10-Regeln
semgrep --config auto .

# Gitleaks für Secrets in der Git-History
gitleaks detect --no-banner
```

---

## Online-Tools nach Deployment

Sobald das Tool live ist, **zusätzlich** diese URLs anwerfen (kostenfrei, public):

### Mozilla Observatory — HTTP-Security-Header

```
https://observatory.mozilla.org/analyze/<deine-domain.de>
```

**Was geprüft wird:**
- Content Security Policy (CSP)
- HTTP Strict Transport Security (HSTS)
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Subresource Integrity

**Ziel:** Mindestens Grade B+ bei Tier 2, Grade A bei Tier 3.

### securityheaders.com — Schnell-Check der Header

```
https://securityheaders.com/?q=<deine-domain.de>
```

Schnellerer, fokussierter Header-Check. Liefert konkrete Fix-Vorschläge (genau die `Header`-Zeilen, die du in `next.config.js`, `vercel.json` oder Nginx setzen musst).

### SSL Labs — TLS-Konfiguration

```
https://www.ssllabs.com/ssltest/analyze.html?d=<deine-domain.de>
```

**Was geprüft wird:**
- TLS-Version (1.2 minimum, 1.3 empfohlen)
- Cipher-Suite-Sicherheit
- Zertifikatsketten-Vollständigkeit
- HSTS-Preload-Status
- Bekannte Angriffe (BEAST, POODLE, Heartbleed, Logjam)

**Ziel:** Grade A. "A+" wenn HSTS-Preload aktiviert.

### crt.sh — Certificate-Transparency-Logs

```
https://crt.sh/?q=<deine-domain.de>
```

Zeigt alle jemals für deine Domain ausgestellten Zertifikate. Nützlich, um zu prüfen, ob jemand unbemerkt Zertifikate auf deinen Namen ausgestellt hat (Phishing-Indikator).

### Have I Been Pwned — bekannte Leaks der Domain

```
https://haveibeenpwned.com/DomainSearch
```

Erfordert Domain-Verifikation. Liefert eine Liste von E-Mail-Adressen deiner Domain, die in bekannten Datenpannen aufgetaucht sind. Wertvoll vor Launch — zeigt, ob alte Accounts kompromittiert sind, bevor neue Nutzer dazukommen.

---

## Mini-Walkthrough Phase 2.5

Der Skill führt diesen Ablauf:

1. **Stack erkennen** aus `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Dockerfile`.
2. **Passende Tools auswählen** (siehe Tabellen oben).
3. **Befehle ausgeben** — entweder durch tatsächliches Ausführen (wenn die Build-KI Shell-Zugriff hat) oder als Copy-Paste-Block.
4. **Outputs einsammeln** — User wird gebeten, die Reports zurückzukopieren, falls automatisches Lesen nicht möglich ist.
5. **Findings übersetzen** — pro Treffer drei Zeilen Deutsch: was, warum kritisch, wie fixen.
6. **In Iceberg-Report integrieren** — alle 🚨-Findings unter "Muss vor Launch behoben werden", alle ⚠️-Findings unter "Bewusst aufgeschoben mit Frist".

## Beispiel-Output

```
=== Phase 2.5 — Automatische Sicherheits-Audits ===

Stack erkannt: Next.js + Supabase + Stripe

→ npm audit --production
  ❌ 1 high severity: lodash@4.17.20 → CVE-2021-23337 (Command Injection)
     Fix: npm install lodash@4.17.21
  ⚠️ 2 moderate severity: minimist@1.2.5 → CVE-2021-44906
     Fix: npm install minimist@1.2.6

→ trufflehog filesystem .
  ❌ STRIPE_SECRET_KEY in .env.example gefunden — bitte sofort rotieren!
  ❌ SUPABASE_SERVICE_ROLE in git history (commit a3f4b21) — Rotation Pflicht!

→ Mozilla Observatory (deine-domain.de)
  Grade: D (Score 35/100)
  Fehlt: CSP, X-Frame-Options, HSTS

Findings werden in ICEBERG-REPORT.md übertragen.
```

---

## False Positives ehrlich behandeln

Automatische Tools haben False-Positive-Quoten. Der Skill **nimmt nicht jedes Finding ungeprüft auf** — sondern markiert unklare Fälle:

> 🤔 `npm audit` meldet eine Vulnerability in einer Dev-Dependency (`@types/...`). Diese landet nicht im Produktiv-Build. Du kannst sie aufschieben — aber dokumentier die Entscheidung im Annahmen-Log.

Regel: **Wenn unsicher, lieber als ⚠️ einstufen, nicht als 🚨.** Der Solo-Builder soll nicht durch Panik handeln.

---

## CI-Integration (ab Tier 2 empfohlen)

Die obigen Tools sollten **automatisch bei jedem Push** laufen. Beispiel-GitHub-Action (kann vom Skill in `.github/workflows/security.yml` generiert werden):

```yaml
name: Security Audit
on: [push, pull_request]
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm audit --production --audit-level=moderate
      - uses: gitleaks/gitleaks-action@v2
      - uses: github/codeql-action/init@v3
        with:
          languages: javascript
      - uses: github/codeql-action/analyze@v3
```

Bei Tier 3: zusätzlich Trivy und Semgrep einbinden, ggf. Dependabot oder Renovate für automatische Updates aktivieren.

---

## Was diese Tools NICHT finden

Damit kein falsches Sicherheitsgefühl entsteht:

- **Business-Logic-Lücken** (z.B. negative Mengen im Bestellprozess) — dafür `code-walkthrough.md`
- **Race Conditions** — dafür `code-walkthrough.md` + Senior-Modus
- **Logik-Bugs in eigener Authentifizierung** — dafür Verbot, Auth selbst zu bauen (siehe SKILL.md 2.3)
- **DSGVO-Lücken auf Prozessebene** — dafür `dsgvo-self-assessment.md`
- **Bekannte Indie-Hacker-Katastrophen** — dafür `incident-stories.md`

Tools sind eine **Schicht** des Audit-Stacks, kein Ersatz für die anderen.

---

## Update-Rhythmus

Diese Tool-Liste wird quartalsweise im Repo überprüft. Neue Tools, geänderte Empfehlungen oder ausgestiegene Anbieter werden im CHANGELOG dokumentiert.

Vorschläge als Issue mit Label `automated-tools`.
