---
name: aos-quarterly-sprint-plan
description: Use when user asks for "Quartalsplanung", "Quartals-Pulse", "naechstes Quartal planen", "Q-Planning", "Ziele scoren und neue setzen", "Ende-Quartal-Review und Planung", "Quartals-Session". Half-day strategic session between weekly Wochenmeeting and Jahresplanung. Score outgoing 90-Day-Ziele, review Scoreboard trends, V/TO check, IDS sweep, set new 90-Day-Ziele. Writes to "TEAM-MEETINGS/quarterly-sprint-plan/YYYY-QN.md".
---

# Quartalsplanung-Skill

Strategischer Halbtag am Quartals-Ende. Outgoing-Quartal scoren, Scoreboard-Trends, Vision-Check, Themen-Sweep, neue 90-Day-Ziele setzen.

**Nicht fuer:** 1-on-1-Quartals-Gespraeche (`aos-1on1`), Jahresplanung mit Vision-Refresh (`aos-annual-review`), Wochenmeetings (`aos-weekly-scorecard-meeting`).

## Trigger

User sagt: "Quartalsplanung", "Quartals-Pulse", "naechstes Quartal planen", "Q-Planning", "Ende-Quartal-Review", "Quartals-Session", "Quartals-Offsite", "Q2 vorbereiten".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/quarterly-sprint-plan/YYYY-QN.md` | Session-Notes (eine pro Quartal) |
| `90-DAY-GOALS/current/` + `archive/YYYY-QN/` | Ziel-Files (read + scoring + neue anlegen) |
| `SCORECARD/_weekly/` | 13-Wochen-Trend |
| `SCORECARD/metrics.md` | Metric-Definitionen |
| `DOCUMENTATION/vision-traction.md` | 1-Jahres-Plan fuer Alignment |
| `ISSUES/open/` | Long-Term Themen |
| `ISSUES/resolved/` | Geloeste Themen (Count) |
| `DOCUMENTATION/aufstellung.md` | Owner-Validation |

## 6-Sektionen-Agenda (Halbtag)

| Nr | Sektion | Fokus | Zeit |
|---|---|---|---|
| 1 | Outgoing-Ziele scoren | Outgoing 90-Day-Ziele scoren, Wins celebraten | 30 min |
| 2 | Scoreboard-Review | 13-Wochen-Trends, Patterns | 20 min |
| 3 | Vision-Check | Alignment bestaetigen, 1-Jahres-Plan-Fortschritt | 20 min |
| 4 | Themen-Sweep | Long-Term Themen via Identify-Discuss-Solve | 60 min |
| 5 | Neue Ziele setzen | Q+1-Ziele aligned mit 1-Jahres-Plan | 45 min |
| 6 | Schluss | Kern-Entscheidungen, Kaskaden, Aktionen | 15 min |

## Quarter-Determination

Default ist das outgoing-Quartal (das gerade endet). Wenn in:
- Maerz: outgoing = Q1, planning fuer Q2.
- Juni: outgoing = Q2, planning fuer Q3.
- September: outgoing = Q3, planning fuer Q4.
- Dezember: outgoing = Q4, **aber dann nutze Jahresplanung statt Quartalsplanung**.

## Workflow

### Setup

1. Outgoing-Quartal bestimmen.
2. Anwesende abfragen.
3. File anlegen: `TEAM-MEETINGS/quarterly-sprint-plan/YYYY-QN.md`:

```yaml
---
note-type: quarterly-sprint-plan
quarter: 2026-Q1
date: 2026-03-28
location: Office
attendees: [gerald, anna, lukas, sarah]
---
```

### Sektion 1: Outgoing-Ziele scoren (30 min)

`aos-90day-goals` Modus C antriggern.

Pro Ziel: "Fertig oder nicht fertig?" Binary.

Summary nach Scoring:

```
Q1 2026 Outgoing-Scorecard
Fertig: 5/7 (71%)
Target: 80%+

[OK] Beta-Programm (gerald)
[OK] VP Sales onboarded (anna)
[OK] CRM live (lukas)
[OK] ISO-Cert (sarah)
[OK] Q1-Umsatz-Ziel (gerald)
[X] Onboarding-Redesign (anna) - verworfen
[X] Partner-Programm (gerald) - verworfen
```

Wins explicit naming. In `HIGHLIGHTS/{quarter}-wins.md` festhalten.

Move outgoing Ziele von `90-DAY-GOALS/current/` nach `90-DAY-GOALS/archive/YYYY-QN/`.

### Sektion 2: Scoreboard-Review (20 min)

`aos-scoreboard` Modus C antriggern (Trend-Analyse).

Letzte 13 Wochen pro Metric. Patterns:
- 3+ Wochen Folge ausserhalb_plan -> Thema fuer Themen-Sweep.
- Trending down ueber 4+ Wochen -> Thema oder Metric-Definition review.

### Sektion 3: Vision-Check (20 min)

Read `DOCUMENTATION/vision-traction.md` Sektion 6 (1-Jahres-Plan).

Pro 1-Jahres-Plan-Ziel:
- Wie weit sind wir? Prozent oder Status.
- Sind wir on-track fuer Jahres-Ende oder muessen wir Q2 stark beschleunigen?

3-Jahres-Bild kurz reviewn: noch relevant? (Selten Update, das geht zur Jahresplanung.)

Kein vollstaendiger Vision-Refresh hier. Wenn die Vision substantiell aenderungsbeduerftig: `aos-vision` separat triggern.

### Sektion 4: Themen-Sweep (60 min)

`aos-issue-fixing` Modus A antriggern (Liste anzeigen) + Modus C (Solve) fuer Top-Themen.

Themen-Liste fuer Quartalsplanung:
- Off-Track Outgoing-Ziele (warum versemmelt?)
- Off-Track Scoreboard-Metrics (3+ Wochen)
- Open Themen mit `priority <= 2`
- Themen die seit 60+ Tagen offen sind

Top 3-5 Themen heute loesen. Rest auf `ISSUES/open/` lassen oder verwerfen.

### Sektion 5: Neue Ziele setzen (45 min)

`aos-90day-goals` Modus A antriggern.

Pro Crew-Member 3-7 Ziele setzen. Pro Ziel:
1. Titel
2. Owner
3. Messbares Ergebnis
4. 2-4 Meilensteine
5. Alignment-Check gegen 1-Jahres-Plan (pflicht)
6. Seat-Alignment gegen Aufstellung

Faelligkeit = Ende des kommenden Quartals.

### Sektion 6: Schluss (15 min)

Kern-Entscheidungen: was haben wir heute beschlossen?

Kaskaden-Botschaften: an wen kommunizieren?

Aktionen: konkrete To-Dos fuer naechste 2-4 Wochen. Via `aos-tasks`.

Naechste Sitzung: Q+1-Wochenmeeting startet wann, Quartalsplanung naechstes Quartal wann.

### File schreiben

Komplettes File mit allen 6 Sektionen + Frontmatter. Diff zeigen.

```yaml
---
note-type: quarterly-sprint-plan
quarter: 2026-Q1
date: 2026-03-28
attendees: [gerald, anna, lukas, sarah]
outgoing_completion_rate: 71
new_ziele_count: 22
themen_resolved: 3
---
```

## Guardrails

- **Halbtag-Format.** Nicht 2-3 Tage ausweiten (das ist Jahresplanung).
- **Outgoing-Scoring ist binary.** Kein "halb fertig".
- **Neue Ziele aligned mit 1-Jahres-Plan.** Hartes Gate.
- **Vision-Updates kommen zur Jahresplanung.** Hier nur Check.
- **Themen-Sweep ist Loesung, nicht nur Liste.** Top 3-5 wirklich solven.
- **Save am Ende.** Komplettes File einmal.
- **Niemals em-dashes.**

## Verknuepfte Skills

Orchestrator. Triggert:

- `aos-90day-goals` Modus C (scoring outgoing) + Modus A (setting new)
- `aos-scoreboard` Modus C (trend analysis)
- `aos-issue-fixing` Modus A (list) + Modus C (solve)
- `aos-vision` (read 1-Jahres-Plan, kein update)
- `aos-teamaufstellung` (read fuer Owner-Validation)
- `aos-tasks` (Aktionen aus Schluss)
