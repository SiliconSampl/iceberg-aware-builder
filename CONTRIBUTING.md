# Beitragen zum Iceberg-Aware Builder

Danke, dass du beitragen möchtest. Dieses Dokument erklärt, wie du das tun kannst – und welche Erwartungen wir aneinander haben.

## Grundprinzipien

Vier Werte leiten alles, was hier passiert:

- **Solo-Tauglichkeit:** Jede Anforderung muss ohne zweite Person erfüllbar bleiben
- **Universalität:** Keine Branchen-, Marken- oder Länder-Annahmen im Default-Verhalten
- **Transparenz:** Empfehlungen werden begründet, keine Affiliate-Links, keine versteckten Sponsoring-Beziehungen
- **Proportionalität:** Aufwand skaliert mit Risiko, nicht jedes Projekt braucht die volle Behandlung

Pull Requests, die diesen Prinzipien widersprechen, werden mit Begründung abgelehnt.

## Wie du beitragen kannst

### 🐞 Bug melden

1. Prüfe, ob es bereits ein offenes Issue gibt.
2. Falls nicht, erstelle ein neues Issue mit dem Bug-Report-Template.
3. Beschreibe Reproduktion, erwartetes und tatsächliches Verhalten.

### ✨ Feature vorschlagen

1. Öffne ein Issue mit dem Feature-Request-Template.
2. Begründe, warum das Feature mit den vier Grundprinzipien vereinbar ist.
3. Diskussion findet im Issue statt, vor jedem Code.

### 🌍 Übersetzung beitragen

1. Öffne ein Issue mit dem Translation-Request-Template.
2. Wähle eine Zielsprache, die noch nicht abgedeckt ist.
3. Übersetze beginnend mit der `SKILL.md`, dann die Reference-Dateien.
4. Bitte einen Muttersprachler um Review, bevor der PR eingereicht wird.

### 🏭 Branchenprofil beitragen

1. Lies `profiles/README.md` für die Profilstruktur.
2. Erstelle eine neue YAML-Datei nach Vorlage von `default.yaml`.
3. Begründe im PR, welche branchenspezifischen Annahmen das Profil trifft und auf welcher Quelle sie beruhen.
4. Vermeide hartcodierte Anbieternamen ohne neutrale Alternative.

### 📚 Beispiel-Build beitragen

1. Wähle ein Tier (1, 2 oder 3), für das du ein Beispiel hast.
2. Lege es unter `examples/tier-X-<dein-beispielname>/` ab.
3. Inkludiere mindestens README, ICEBERG-REPORT und einen anonymisierten Annahmen-Auszug.
4. Sensible Daten gründlich entfernen, bevor du committest.

### 🔧 Audit-Domäne erweitern

1. Diskutiere die Erweiterung zuerst in einem Issue.
2. Begründe, warum die Erweiterung nicht in eine bestehende Domäne passt.
3. Halte die Domänen-Beschreibung kompakt – der Skill darf nicht durch Aufblähung unbrauchbar werden.

## Pull-Request-Prozess

1. Forke das Repo.
2. Erstelle einen Branch: `feature/<kurze-beschreibung>` oder `fix/<kurze-beschreibung>`.
3. Mache deine Änderungen, halte Commits klein und sprechend.
4. Aktualisiere `CHANGELOG.md` unter `## [Unreleased]`.
5. Stelle sicher, dass deine Änderungen nicht eines der vier Grundprinzipien verletzen.
6. Öffne einen Pull Request mit dem PR-Template.
7. Antworte auf Review-Kommentare innerhalb angemessener Zeit.

## Commit-Konventionen

Wir nutzen [Conventional Commits](https://www.conventionalcommits.org/) leichtgewichtig:

- `feat: ...` für neue Features
- `fix: ...` für Bugfixes
- `docs: ...` für reine Dokumentations-Änderungen
- `profile: ...` für Branchenprofile
- `i18n: ...` für Übersetzungen
- `chore: ...` für Wartungsarbeiten

Beispiel: `feat: Pause-Trigger für Tier-3-Projekte`

## Versionierung

Wir nutzen [Semantic Versioning](https://semver.org/lang/de/) (MAJOR.MINOR.PATCH):

- **MAJOR:** Breaking Change im Skill-Verhalten oder Konfigurationsformat
- **MINOR:** Neue Features, abwärtskompatibel
- **PATCH:** Bugfixes, Doku-Verbesserungen

## Reaktionszeiten

Best-effort: Antworten auf Issues und PRs innerhalb von 7 Tagen. Maintainer sind Solo-Builder ohne dediziertes Wartungsteam – Geduld wird gegenseitig erwartet.

## Was wir NICHT annehmen

- Affiliate-Links oder versteckte Sponsoring-Empfehlungen
- Empfehlungen ohne nachvollziehbare Quelle
- Branchenspezifika im Default-Profil (gehören in eigene Profile)
- Telemetrie oder Tracking im Skill selbst
- Funktionen, die einen zweiten Menschen voraussetzen

## Verhaltenskodex

Wir folgen dem [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Bitte lies ihn vor deinem ersten Beitrag.

## Sicherheitslücken

Bitte NICHT als öffentliches Issue melden. Anleitung in [SECURITY.md](SECURITY.md).

## Lizenz für deinen Beitrag

Mit dem Einreichen eines Pull Requests erklärst du dich einverstanden, dass dein Beitrag unter der [MIT-Lizenz](LICENSE) veröffentlicht wird.
