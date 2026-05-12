# Pause-Trigger — Strukturierte Verzögerung statt Daumendrehen

> **Wann diese Datei laden:** Wenn der Skill den Pause-Trigger in Phase 1.5 oder Phase 3 aktiviert. Statt "warte 7 Tage" gibt es **5 konkrete Schritte**, deren Artefakte jeweils in den Build zurückfließen.

## Zweck

Cool-Down-Phasen funktionieren nur, wenn der Solo-Builder in der Zeit **arbeitet** — nicht zu früh launcht und nicht passiv abwartet. Dieser Checkliste ersetzt das "7 Tage warten"-Gefühl mit fünf konkreten Schritten, die jeweils ein Artefakt erzeugen.

**Geschätzter Awareness-Gewinn: 3–5%.** Plus: bessere Akzeptanz der Cool-Down-Phase, weil sie nicht mehr wie Bürokratie wirkt.

---

## Die 5 Pause-Trigger-Schritte

Der Skill stellt sie als nummerierte Liste mit konkreten Deliverables vor. Erst wenn alle fünf Artefakte existieren, gilt die Pause als "abgehakt" — nicht nach Stundenzahl.

---

### Schritt 1 — Adversarial-Review durch zweite KI

**Was tun:** `cross-ai-review-templates.md` Briefing 2 (Pen-Tester-Modus) in eine **andere KI als die Build-KI** kopieren.

**Artefakt:** `REVIEW-ADVERSARIAL.md` mit allen Findings, gegliedert nach Schwere.

**Zeitbedarf:** 30–60 Minuten (Review-Setup) + Wartezeit auf KI-Antwort.

**Warum das wirkt:** Eine zweite KI hat strukturell andere blinde Flecken. Die Pen-Tester-Rolle verändert das Antwortverhalten von "freundlich-bestätigend" zu "kritisch-suchend".

---

### Schritt 2 — Code-Walkthrough für mindestens einen kritischen Pfad

**Was tun:** `code-walkthrough.md` öffnen, kritischen Pfad wählen, die 12 Stress-Fragen pro Schritt durcharbeiten.

**Artefakt:** `WALKTHROUGH.md` mit Antworten auf jede Stress-Frage und einer Risiko-Bewertung pro Schritt.

**Zeitbedarf:** 30–90 Minuten pro Pfad, je nach Komplexität.

**Warum das wirkt:** Schreiben zwingt zur konkreten Antwort, "wird irgendwie abgefangen" wird unbequem.

---

### Schritt 3 — Automatische Tools laufen lassen + Findings einarbeiten

**Was tun:** `automated-security-tools.md` öffnen, alle für den Stack passenden Tools ausführen, Findings priorisieren und einarbeiten.

**Artefakt:** `SECURITY-AUDIT.md` mit Tool-Outputs und Maßnahmen pro Finding (gefixt / aufgeschoben mit Begründung).

**Zeitbedarf:** 30–60 Minuten Setup + Fix-Zeit pro Finding.

**Warum das wirkt:** Mechanische Tools finden Klassen von Fehlern, die kein Mensch zuverlässig erkennt — und die jede KI mitsamt der Build-KI übersieht.

---

### Schritt 4 — Bus-Faktor- und Sunset-Plan finalisieren

**Was tun:** `BUS-FACTOR-PLAN.md` und `SUNSET-PLAN.md` ausfüllen — **wirklich ausfüllen**, nicht nur Template kopieren.

**Artefakt:** Beide Dokumente mit echten Namen, Kontakten, Konten, Fristen.

**Zeitbedarf:** 60–120 Minuten beim ersten Mal. Bei Folge-Projekten meist 30–45 Minuten.

**Warum das wirkt:** Erst beim Ausfüllen merkst du, was du noch nicht weißt (z.B. wer die Vertrauensperson wäre, wo die API-Keys liegen, was bei Sunset mit den Daten passiert).

---

### Schritt 5 — Ein-Satz-Risiko-Statement schreiben

**Was tun:** Den folgenden Satz vervollständigen und auf 1–2 Sätze begrenzen:

> "Wenn dieses Tool morgen einen Vorfall hat, ist mein größtes Risiko ____, und mein erster Schritt wäre ____."

**Artefakt:** Eintrag in `ICEBERG-REPORT.md` unter "Risiko-Statement".

**Zeitbedarf:** 5–15 Minuten — aber nur, wenn du wirklich nachdenkst.

**Warum das wirkt:** Es zwingt zur ehrlichen Selbsteinschätzung. Wenn dein erster Schritt "ich googel was tun" lautet, brauchst du Schritt 1–4 nochmal.

---

## Die unangenehme Schluss-Frage (Tier 3)

Bei Tier-3-Projekten endet die Pause-Phase mit einer Frage, die der Skill bewusst stellt:

> **"Bist du bereit, dein Privatvermögen für diesen Launch zu garantieren? Wenn nein, was fehlt dir, damit du es wärst?"**

Das klingt theatralisch — und ist es auch. Aber:

- Tier 3 bedeutet potenziell existenzielle Konsequenzen bei Fehlern.
- Solo-Builder haben oft keine GmbH-Haftungsbegrenzung am Tag-0.
- Diese Frage trennt "es funktioniert" von "ich kann es verantworten".

**Erwartete Reaktionen:**

| Antwort | Was der Skill macht |
|---|---|
| "Ja, ich kann es verantworten." | Launch freigeben. |
| "Nein, weil [konkrete Lücke]." | Skill behebt die Lücke zuerst — Launch wird verzögert. |
| "Die Frage ist absurd." | Skill erklärt, warum sie nicht absurd ist, und stellt sie nochmal. |

**Die Frage darf nicht übersprungen werden.** Sie steht im finalen Iceberg-Report dokumentiert mit der gegebenen Antwort.

---

## Mindest-Cool-Down-Zeit (auch wenn alle Schritte abgehakt sind)

Selbst wenn alle 5 Schritte schneller fertig sind, gilt eine **Mindest-Cool-Down-Zeit**, weil Müdigkeitsfehler nur durch Schlaf abgebaut werden:

| Tier | Mindest-Cool-Down (auch wenn Checkliste fertig) |
|---|---|
| 1 | 0 Stunden |
| 2 | 12 Stunden (eine Nacht Schlaf) |
| 3 | 72 Stunden (drei Nächte, mindestens ein voller Wochenend-Tag) |

Begründung: Frischer Blick auf das eigene Werk braucht physische Distanz, nicht nur Aktivitäts-Pausen.

---

## Was nicht als Pause-Aktivität zählt

Nicht jede Aktion in der Pause-Phase qualifiziert:

| Aktivität | Zählt als Pause-Schritt? |
|---|---|
| 5 Stunden Cross-AI-Review von Grund auf | ✅ Schritt 1 |
| "Ich gucke nochmal kurz drüber" | ❌ nicht ausreichend |
| Auto-Audit mit npm audit + Fixes | ✅ Schritt 3 |
| Logo-Animation polishen | ❌ keine Pause-Aktivität |
| BUS-FACTOR-PLAN.md mit Platzhaltern | ❌ Schritt 4 nur mit echten Inhalten |
| Einen 1-h-Spaziergang | ✅ zählt zur Mindest-Cool-Down-Zeit |
| Eltern anrufen, von Projekt erzählen | ✅ zählt zur Mindest-Cool-Down-Zeit (Außenperspektive) |

---

## Begründung für Schritt-Reihenfolge

Die Reihenfolge ist nicht zufällig:

1. **Adversarial-Review** zuerst — gibt Tasks, die in Schritt 3 mit Tools verifiziert werden können.
2. **Walkthrough** als Mensch-Schritt — kreuzt nicht mit dem KI-Review, sondern ergänzt es.
3. **Tools** als mechanische Schicht — finden Findings, die Mensch und KI nicht sehen.
4. **Bus-Factor / Sunset** als Außenperspektive — zwingt zur Vorstellung, dass jemand anderes übernimmt.
5. **Risiko-Statement** als Synthese — wenn die ersten vier Schritte sauber laufen, kommt das Statement von selbst.

---

## Anti-Selbstbetrugs-Hinweise

**"Ich habe ja alles im Kopf, das muss ich nicht schreiben."**
→ Doch. Nicht für dich — für den Future-Self in 6 Monaten, der den Code nochmal anfassen muss.

**"Ich kürze Schritt 4, ich habe noch keine Vertrauensperson."**
→ Das ist genau das Problem. Tier 3 ohne Vertrauensperson ist nicht Tier 3 bereit.

**"Ich überspringe Schritt 5, weil ich keine Antwort habe."**
→ Das ist die Antwort. Wenn du keine Antwort hast, ist das Tool noch nicht bereit.

---

## Reaktivierungs-Trigger

Auch bestehende Tools brauchen wiederholt einen Pause-Trigger:

| Ereignis | Pause-Trigger erneut durchlaufen |
|---|---|
| Größere Architektur-Änderung | ja (Tier-spezifisch) |
| Neuer Drittanbieter integriert | ja (vor allem Schritte 3+4) |
| Wechsel der Build-KI | ja (Schritt 1) |
| Sicherheitsvorfall | ja (alle Schritte) |
| Neuer Stack-Layer (z.B. KI/LLM-Integration) | ja (Schritt 1+2+3) |
| Wachstum > 10x | ja (Schritt 2 mit Performance-Pfad) |

---

## Update-Rhythmus

Diese Checkliste wird quartalsweise überprüft. Wenn sich herausstellt, dass ein Schritt zu schwach oder zu stark ist, wird er angepasst — mit Begründung im CHANGELOG.

Vorschläge als Issue mit Label `pause-trigger`.
