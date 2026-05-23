---
name: aos-weekly-scorecard-meeting
description: Use when user asks for "Wochenmeeting starten", "Weekly Tactical", "weekly", "Wochen-Stand-up", "let's run our weekly", "Wochen-Meeting vorbereiten", "Letztes Wochenmeeting review", "Was waren unsere Aufgaben". Runs the 90-minute weekly tactical meeting with 7-section agenda (Segue / Scoreboard / Ziel-Review / Headlines / Aufgaben-Review / Themen-Loesung / Schluss). Supports live mode and transcript mode. Writes to "TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md".
---

# Wochenmeeting-Skill

Fuehrt das 90-Minuten Wochen-Tactical-Meeting der Fuehrungs-Crew. Strikte 7-Sektionen-Agenda mit Time-Boxen. Keeps team aligned, accountable, problems solved.

## Trigger

User sagt: "Wochenmeeting starten", "Weekly Tactical", "weekly", "Wochen-Stand-up", "Wochen-Meeting vorbereiten", "Letztes Wochenmeeting review", "Was waren unsere Aufgaben", "Run our weekly".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Woche: !`date +%G-W%V`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md` | Meeting-Notes |
| `SCORECARD/_weekly/` | Aktuelles Scoreboard |
| `90-DAY-GOALS/current/` | Aktuelle Ziele |
| `ISSUES/open/` | Offene Themen |
| `TEAM-MEETINGS/weekly-scorecard-meeting/` | Vorherige Meetings (fuer Aufgaben-Review) |
| `DOCUMENTATION/aufstellung.md` | Aufstellung (Owner-Validation fuer Aufgaben) |

## Agenda (90 Minuten)

| Nr | Sektion | Zeit | Zweck |
|---|---|---|---|
| 1 | Segue | 5 min | Persoenliche + berufliche gute Nachricht |
| 2 | Scoreboard | 5 min | Wochen-Zahlen reviewen |
| 3 | Ziel-Review | 5 min | Status der 90-Day-Ziele |
| 4 | Headlines | 5 min | Kunden- und Team-News |
| 5 | Aufgaben-Review | 5 min | Letzte-Woche-Aufgaben checken |
| 6 | Themen-Loesung | 60 min | Identify-Discuss-Solve top Themen |
| 7 | Schluss | 5 min | Neue Aufgaben, Kaskaden-Botschaften, Rating |

## Workflow Live-Mode

### Schritt 1: Setup

1. Datum: heute oder vom User abfragen.
2. Teilnehmer: fragen wer dabei ist. Default aus letztem Wochenmeeting.
3. Meeting-File anlegen: `TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md` aus Template.

Wenn schon ein File fuer heute existiert: "Heute gibt es schon ein Meeting-File. Oeffnen oder neues?"

### Schritt 2: Segue (5 min)

Jeden fragen: "Eine persoenliche + eine berufliche gute Nachricht."

Aufnehmen in Segue-Sektion.

### Schritt 3: Scoreboard-Review (5 min)

1. Read juengstes File in `SCORECARD/_weekly/`.
2. Metric-Tabelle mit Status zeigen.
3. Pro **ausserhalb_plan** Metric: vermerken fuer Themen-Liste.

```
Scoreboard W07:
  Woechentlicher Umsatz: 52K (Ziel 50K) [OK]
  Neue Kunden: 7 (Ziel 10) [X] -> Themen-Liste?
  NPS: 72 (Ziel 70) [OK]
```

Fragen: "Off-Track-Metrics auf heutige Themen-Liste?"

Wenn keine Scoreboard-Daten: "Keine Scoreboard-Daten fuer diese Woche. Skippen oder jetzt eintragen?" Bei "jetzt": Skill `aos-scoreboard` Modus B antriggern.

### Schritt 4: Ziel-Review (5 min)

1. Read alle in `90-DAY-GOALS/current/`.
2. Status pro Ziel:

```
Ziel-Review Q2 2026:
  Beta-Programm (gerald): im_plan
  VP Sales (anna): ausserhalb_plan -> Themen-Liste?
  CRM-Implementation (lukas): im_plan
```

3. Schneller Check. Keine Diskussion. Off-Track raus an Themen-Liste.

### Schritt 5: Headlines (5 min)

"Welche Headlines muessen geteilt werden? Kunden-News, Team-News, was muss die Crew wissen?"

Aufnehmen als Bullets. Keine Diskussion.

### Schritt 6: Aufgaben-Review (5 min)

1. Read das letzte Wochenmeeting-File.
2. Finde "Neue Aufgaben" Tabelle aus Schluss-Sektion.
3. Pro Aufgabe: "Fertig oder nicht?"

```
Aufgaben-Review (vom Meeting 2026-02-06):
  [ ] Proposal an Acme schicken (gerald) - Fertig? [j/n]
  [ ] Interviews schedulen (anna) - Fertig? [j/n]
```

4. Completion-Rate ausrechnen. Target 90%+.
5. Unter 90%: vermerken, nicht moralisieren. Daten.

### Schritt 7: Themen-Loesung (60 min)

Das ist der Kern.

**7a Themen-Liste bauen:**
- Off-Track Scoreboard (aus Schritt 3)
- Off-Track Ziele (aus Schritt 4)
- Offene Themen aus `ISSUES/open/`
- Neue Themen von Teilnehmern

Fragen: "Welche anderen Themen sollen heute drauf?"

**7b Priorisieren:**
Top 3 wichtigste Themen waehlen. Die werden geloest. Rest bleibt fuer naechste Woche.

**7c Identify-Discuss-Solve pro Thema:**

1. **Identify** Was ist das echte Problem? Tiefer als Symptom. 5-Whys nutzen wenn Wurzel unklar.
2. **Discuss** Jeder bringt seine Perspektive. Kein Loesungs-Sprung. Fokussiert.
3. **Solve** Was ist die Aktion? Mindestens eine Aufgabe mit Owner und Faelligkeit. Cross-Check `DOCUMENTATION/aufstellung.md` ob Owner zum Seat passt.

Aufnehmen in Themen-Loesung-Sektion. Bei neuen Themen die persistent sind: Skill `aos-issue-fixing` antriggern fuer File in `ISSUES/open/`.

### Schritt 8: Schluss (5 min)

**Neue Aufgaben:**

| Aufgabe | Owner | Faellig |
|---|---|---|
| [Aktion] | [Name] | [YYYY-MM-DD] |

**Kaskaden-Botschaften:** "Was muss an die Crew kommuniziert werden?"

**Meeting-Rating:** Jeder rated 1-10. Schnitt rechnen. Target 8+.
Unter 8: "Was koennen wir naechste Woche besser?"

### Schritt 9: File speichern

1. Komplettes File zeigen.
2. Final-Edits abfragen.
3. Write `TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md`.
4. Frontmatter mit avg_rating updaten.
5. Reminder: "Git commit nicht vergessen."

## Workflow Transcript-Mode

Hybrid: Crew nutzt Sprachmemo (Apple Voice Memos o.ae.), Transkript wird an zwei Break-Points an Claude gefuettert.

### Wann

User sagt "Hier ist mein Transcript" oder "Fuell mir das aus", oder Transcript wird gepastet statt live durchgegangen.

### Break 1 - vor Themen-Loesung

Aufnahme stoppen nach Aufgaben-Review. Transcript einfuegen + sagen:
- Wer war dabei (Namen, da Voice Memos keine Speaker labelt)
- Das deckt Sektionen 1-5

Claude:
1. Parsed das Transcript und fuellt Sektionen 1-5.
2. Baut die Themen-Liste aus Off-Track + offenen Themen + Discussed-im-Talk.
3. Schlaegt Top-3-Prio basierend auf was diskutiert wurde.
4. Flaggt Luecken (fehlende Scoreboard-Werte, unklare Aufgaben-Stati) bevor Themen-Loesung beginnt.

Die Crew geht in Themen-Loesung mit fertig-priorisierter Liste.

### Break 2 - vor Schluss

Aufnahme stoppen nach Themen-Loesung. Transcript einfuegen.

Claude:
1. Parsed jedes diskutierte Thema, fuellt Identify-Discuss-Solve.
2. Extrahiert alle Aufgaben mit Owner + Faelligkeit.
3. Flaggt Aufgaben ohne Owner oder Faelligkeit.
4. Drafted Kaskaden-Botschaften aus Entscheidungen.
5. Praesentiert die Schluss-Sektion ready-zum-Vorlesen.

Crew bestaetigt Aufgaben-Liste und Rating. Nichts aus Erinnerung rekonstruieren.

### Transcript-Tipps

- **Teilnehmer-Namen oben.** Format: "Teilnehmer: Gerald, Anna, Lukas". Voice Memos labelt nicht.
- **Kein Cleanup.** Filler-Words, Crosstalk, halbe Saetze ok. Claude nutzt Bedeutung, nicht Politur.
- **Ein Paste pro Break.** Nicht beide Segmente kombinieren. Break-Point ist wo Themen-Loesungs-Prep den meisten Wert addiert.
- **Implizite Themen ok.** Wenn dasselbe Problem dreimal auftaucht ueber verschiedene Topics: Claude flaggt es als potentielle Wurzel.

### Transcript-Guardrails

- **Niemals Owner inferieren.** Wenn Aufgabe keinen klaren Owner hat: fragen, nicht raten.
- **Niemals Faelligkeit inferieren.** Gleiche Regel. Default "naechste Woche" ist faul.
- **Discuss-Section verbatim.** Close Paraphrase aus dem Transcript. Wichtig fuer wer fehlte.
- **Save am Ende.** Komplettes File einmal geschrieben, nach Break 2 + Schluss-Bestaetigung. Nicht inkrementell.

## Output-Format

Meeting-File folgt Template:
- YAML-Frontmatter: date, attendees, avg_rating
- 7 nummerierte Sektionen mit Inhalt
- Aufgaben-Tabelle in Schluss-Sektion

Waehrend Meeting: Sektion-Header mit Time-Box anzeigen.

## Guardrails

- **Time-Boxes respektieren.** 90 Minuten total. Sektion nicht ausdehnen ohne Trade-Off zu acknowledgen.
- **Themen-Loesung kriegt am meisten Zeit.** Wenn Crew durch Segue/Scoreboard/Ziele/Headlines/Aufgaben rusht: Bank-Zeit fuer Themen-Loesung. Aber keine Sektion ganz skippen.
- **Top 3 nur.** Themen-Loesung loest Top 3. Rest naechste Woche.
- **Echte Daten pullen.** Scoreboard + Ziel-Review aus Files, nicht User-Recital.
- **Vorheriges Meeting referenzieren.** Aufgaben-Review aus letztem File, nicht Memory.
- **Skills nicht auto-invoken.** Wenn Themen-Loesungs-Arbeit ein Tracking-Worth-Issue erzeugt: `aos-issue-fixing` empfehlen, User entscheidet.
- **Ein Meeting pro Tag.** Wenn File fuer Datum existiert: bestaetigen vor Overwrite.
- **Save am Ende.** Komplettes File einmal, nicht inkrementell.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-scoreboard` - liefert Wochen-Zahlen
- `aos-90day-goals` - liefert Ziel-Status
- `aos-tasks` - neue Aufgaben aus Themen-Loesung
- `aos-issue-fixing` - persistent Themen werden File
- `aos-teamaufstellung` - Owner-Seat-Validation

## Orchestrierungs-Prinzip

Wochenmeeting ist Orchestrator. Liest aus mehreren Skills waehrend Meeting, aber deferred fuer formale Create/Update-Operationen. Meeting-File ist das einzige File das dieser Skill direkt schreibt.