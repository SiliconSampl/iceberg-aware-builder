# FAQ

## Allgemein

### Brauche ich Programmierkenntnisse, um den Skill zu nutzen?

Nein. Der Skill ist ausdrücklich für Solo-Builder ohne formelle Entwickler-Ausbildung gedacht. Er übersetzt produktionsrelevante Themen in verständliche Sprache und zwingt deine Build-KI, vor dem Code zuerst die richtigen Fragen zu stellen.

Was du können solltest: deine eigene Build-KI bedienen (Claude Code, Cursor etc.) und die Antworten verstehen, die der Skill dir spiegelt.

### Funktioniert der Skill mit anderen Tools als Claude Code?

Der Skill ist primär für Claude Code geschrieben, aber das Konzept ist portierbar. Du kannst die `SKILL.md` als System-Prompt oder Custom-Instructions in andere Tools kopieren. Volle Trigger-Automatik gibt es aber nur in Claude Code.

### Wird mein Code an Anthropic oder andere Anbieter gesendet?

Der Skill selbst sendet nichts. Was deine Build-KI mit deinem Code macht, hängt von der jeweiligen KI ab – nicht vom Skill. Der Skill enthält keine Telemetrie, kein Tracking, keine Verbindungen zu externen Servern.

### Ist der Skill kostenpflichtig?

Nein. MIT-Lizenz, kostenlos für privat und kommerziell. Empfehlungen für externe Audits oder Managed Services sind freiwillig und ohne Affiliate-Beziehung.

## Klassifizierung

### Mein Projekt liegt zwischen zwei Tiers, was tun?

Höher einstufen. Im Zweifel nach oben, nicht nach unten. Tier-2-Behandlung schadet einem eigentlich-Tier-1-Projekt nicht – Tier-1-Behandlung kann ein Tier-2-Projekt töten.

### Was, wenn ich nur ein Wochenend-Experiment baue?

Wahrscheinlich Tier 1. Setz `risk_tolerance: experimental` in deiner Config. Aber: sobald andere Menschen das Tool nutzen oder echte Daten reinkommen, wechselst du in Tier 2.

### Mein Projekt verarbeitet "nur" E-Mail-Adressen, ist das schon Tier 2?

E-Mail-Adressen sind personenbezogene Daten nach DSGVO. Ja, das ist Tier 2. Das ist kein Beinbruch – Tier 2 bedeutet nur, dass der Skill genauer hinschaut, nicht dass dein Projekt komplizierter wird.

### Tier 3 verlangt externen Audit – bin ich da gezwungen?

Nein, gezwungen ist niemand. Der Skill empfiehlt es dringend und dokumentiert deine Begründung, wenn du es überspringst. Bei echtem Geld oder Gesundheitsdaten würde ich es nie überspringen.

## Cross-AI-Review

### Welche zweite KI eignet sich für Reviews?

Empfehlung: ein anderes Modell als das Build-Modell. Verschiedene Modelle haben verschiedene blinde Flecken. Wenn du mit Claude baust, lass GPT/Codex oder Gemini reviewen.

### Was, wenn ich keinen Zugang zu einer zweiten KI habe?

Bei Tier 1 ist das okay. Bei Tier 2 und 3 ist es ein Problem. Mindestens eine zweite Claude-Instanz mit klar getrenntem Kontext kann viele Fehler aufdecken – auch das ist besser als nichts.

### Wie lang ist das Cross-AI-Review-Briefing?

Skaliert mit der Projektgröße. Typisch zwischen 30 und 200 Zeilen. Du kopierst es in die Review-KI und bekommst priorisierte Findings zurück.

## Cool-Down-Phase

### 7 Tage Cool-Down bei Tier 3 ist viel. Geht das nicht schneller?

Geht. Aber: Solo-Builder sind nach langen Build-Sessions müde. Müde Augen übersehen Fehler. 7 Tage Abstand bringt frischen Blick zurück.

Du kannst die Zeit in der Config ändern (`cool_down_hours_tier_3`). Der Skill dokumentiert die Änderung im Annahmen-Log.

### Was mache ich in der Cool-Down-Phase?

Idealerweise nichts am Projekt. Lass es ruhen. Wenn du nicht still sitzen kannst: Cross-AI-Review starten, Pflicht-Dokumentation finalisieren, externes Audit beauftragen.

## DSGVO und Recht

### Macht mich der Skill DSGVO-konform?

Nein. Der Skill hilft dir, die wichtigsten Themen zu adressieren und Lücken zu finden. Er ersetzt keine Rechtsberatung, keinen Datenschutzbeauftragten und keine Behördenanmeldung.

Bei echten Datenschutz-Fragen: externer DSB oder Anwalt für 80–150 €/h.

### Brauche ich als Solo-Builder einen DSB?

Hängt vom Verarbeitungsumfang ab. In Deutschland aktuell oft nicht zwingend, aber bei besonderen Datenkategorien (Gesundheit etc.) doch. Im Zweifel: Anwalt oder DSB für eine Stunde fragen.

### Was, wenn mein Tool außerhalb der EU genutzt wird?

Ändert wenig. Solange du in der EU sitzt oder Daten von EU-Bürgern verarbeitest, gilt DSGVO. Setz `region: eu` in der Config, der Skill prüft entsprechend.

## Bus-Faktor und Sunset

### Muss ich wirklich einen Bus-Faktor-Plan schreiben?

Ja, bei Tier 2 und 3. Klingt morbide, ist aber realistisch: Solo-Projekte sterben oft, weil niemand nach dem Builder die Zugänge findet. 30 Minuten BUS-FACTOR-PLAN.md schreiben rettet Jahre an Arbeit.

### Was kommt in den Sunset-Plan?

Wer schaltet das Tool wann ab? Wer löscht die Daten? Wer informiert die Nutzer? Was passiert mit der Domain? Wer kündigt die Verträge mit Drittanbietern? Eine knappe Seite reicht.

## Projekt-spezifisch

### Mein Build dauert schon 5 Stunden, der Skill warnt mich – stimmt das?

Ja. Studien zeigen: Fehlerquoten steigen drastisch nach 3–4 Stunden konzentrierter Arbeit. Solo-Builder treffen müde Entscheidungen, die teuer werden. Der Skill ist dein eingebauter Coach.

### Kann ich den Skill in mehreren Projekten parallel nutzen?

Ja. Jedes Projekt bekommt seinen eigenen Annahmen-Log, eigene Iceberg-Reports, eigene Pflicht-Dokumente. Die globale Config gilt für alle, projekt-spezifische Configs überlagern sie.

### Was, wenn ich den Skill in der Mitte eines bestehenden Projekts einsetzen will?

Geht. Sag deiner Build-KI: "Audit dieses bestehende Projekt nach Iceberg-Standards." Der Skill startet dann in Phase 3 (Audit & Report) statt in Phase 1.

## Beitrag

### Ich habe einen Vorschlag, wie reiche ich ihn ein?

[CONTRIBUTING.md](../CONTRIBUTING.md) lesen, dann Issue oder Pull Request öffnen. Beiträge sind ausdrücklich willkommen.

### Ich habe einen Bug gefunden

Bug-Report-Template nutzen. Bei Sicherheitsbug: NICHT als öffentliches Issue – siehe [SECURITY.md](../SECURITY.md).

### Ich möchte ein Branchenprofil beitragen

Profile-Issue-Template, dann Pull Request. Details: [profiles/README.md](../profiles/README.md).

## Sonstiges

### Warum heißt das Iceberg-Aware Builder?

Eisberg-Metapher: Vibe Coding zeigt nur die Spitze (UI, Demo, Happy Path). Der eigentliche Aufwand liegt unter der Wasseroberfläche (Sicherheit, Skalierung, Compliance, Betrieb). Der Skill macht den Unterbau sichtbar und behandelbar.

### Wer steht hinter dem Projekt?

Solo-Builder, die anderen Solo-Buildern helfen wollen. Maintainer-Liste im Repo. Beiträge ausdrücklich willkommen.

### Wo finde ich Hilfe, wenn meine Frage hier nicht beantwortet ist?

GitHub Discussions des Repos. Bitte nicht für Sicherheitsfragen oder Bugs – dafür gibt es eigene Wege.
