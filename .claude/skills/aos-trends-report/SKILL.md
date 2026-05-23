---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-trends-report
description: Use when user asks for "Trends", "Werden wir besser", "Quartals-Vergleich", "Ziel-Completion-History", "Scoreboard-Trends", "Org-Checkup-Vergleich", "Themen-Resolution-Pattern", "Progress-Report", "AOS-Gesundheit ueber Zeit". Longitudinal analysis across all components. Answers "are we getting better?". While statusbild zeigt heute, trends report zeigt die Bewegung. Read-only.
---

# Trends-Report-Skill

Longitudinale AOS-Gesundheits-Verlaeufe. Wie verbessert sich die Organisation ueber Zeit ueber alle 6 Saeulen. Waehrend `aos-statusbild` heute zeigt, beantwortet `aos-trends-report` die Frage die jeder Coach stellt: "Werden wir besser?"

## Trigger

User sagt: "Trends", "Werden wir besser", "Progress-Report", "Quartals-Vergleich", "Ziel-Completion-History", "Scoreboard-Trends", "Org-Checkup-Vergleich", "Themen-Resolution-Pattern", "AOS-Gesundheit ueber Zeit", "Compare Q1 to Q2", "Rock-Completion-History".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder (alle read-only)

| File | Zweck |
|---|---|
| `90-DAY-GOALS/current/` + `archive/YYYY-QN/` | Ziele pro Quartal |
| `SCORECARD/_weekly/YYYY-WNN.md` | Wochen-Werte ueber Zeit |
| `SCORECARD/metrics.md` | Metric-Defs |
| `DOCUMENTATION/checkups/*.md` | Org-Checkup-Results |
| `ISSUES/open/` + `resolved/` | Themen-Resolution-Rate |
| `TODOS/done/` + Counts in `open/` | Aufgaben-Completion |
| `TEAM-MEETINGS/weekly-scorecard-meeting/*.md` | Wochenmeeting-Ratings + Cadence |

## Design-Prinzipien

- **Read-only.** Schreibt NIE Daten.
- **Graceful degradation.** Arbeitet mit dem was da ist. Ein Quartal Ziele? Zeige das. Keine Checkups? Skip mit Guidance. Niemals Error.
- **Cross-Skill-Koordination.** Pro Trend-Sektion zugehoerigen Skill fuer Action vorschlagen.
- **Minimum 2 Datenpunkte.** Fuer meaningful Trends. Bei 1 Datenpunkt: Baseline zeigen + "Mehr Daten noetig fuer Trend-Analyse".

## Quartal + Wochen-Calculations

- **Aktuelles Quartal:** Jan-Mar = Q1, Apr-Jun = Q2, Jul-Sep = Q3, Oct-Dec = Q4. Format `YYYY-QN`.
- **Aktuelle ISO-Woche:** Format `YYYY-WNN`.
- **Verfuegbare Quartale:** scan `90-DAY-GOALS/archive/` Subdirectory-Namen.
- **Trailing Periods:** "Letzte 4 Wochen" = juengste 4 Wochen-Files. "Letzte 13 Wochen" = juengste 13 (eines Quartals).

## Workflow

### Sektion 1: Ziel-Completion-Trend

Read alle Quartale aus `90-DAY-GOALS/archive/`. Skip `current/`.

Pro Quartal:
- Total Ziele.
- Davon fertig.
- Completion-Rate %.

```
Ziel-Completion-Trend
Quartal     Total  Fertig  Rate    Target
2025-Q2     6      4       67%     80%   [X]
2025-Q3     7      5       71%     80%   [X]
2025-Q4     6      5       83%     80%   [OK]
2026-Q1     7      6       86%     80%   [OK]

Trend: aufsteigend ueber 4 Quartale.
```

Pattern flaggen:
- 3+ Quartale unter Target: chronisches Ziel-Setting-Problem.
- 2+ Quartale Trend abwaerts: warnen.
- Verbesserung: celebraten.

### Sektion 2: Scoreboard-Konsistenz

Read alle `SCORECARD/_weekly/*.md`. Sort nach Woche.

Pro Metric:
- Wochen-Files mit Daten / Total-Wochen seit Definition (Konsistenz).
- Avg im_plan-Wochen %.
- Trend ueber letzte 13 vs vorherige 13 Wochen.

```
Scoreboard-Konsistenz (letzte 26 Wochen)
Metric            Logged    Im-Plan   Trend (last 13 vs prev 13)
Umsatz            26/26     85%       trend up (+5 ppts)
Neue Kunden       26/26     65%       trend flat
NPS               24/26     90%       trend up (+10 ppts)
Pipeline-EUR      22/26     70%       trend down (-5 ppts) [WARN]
MRR               26/26     92%       trend up (+8 ppts)

Aktion bei Pipeline-EUR: `aos-issue-fixing` fuer Ursachen-Analyse.
```

Pattern:
- Konsistenz < 80%: Logging-Discipline.
- 4+ Wochen ausserhalb in Folge: chronisches Problem.

### Sektion 3: Org-Checkup-Progression

Read alle `DOCUMENTATION/checkups/*.md`. Sort nach Datum.

Component-Scores ueber Zeit:

```
Org-Checkup-Trend
              2025-08  2025-11  2026-02  Trend
Vision        3.5      4.0      4.3      trend up
Team          3.8      4.0      4.1      trend up (slow)
Daten         3.0      3.5      4.0      trend up
Themen        4.0      4.3      4.5      trend up
Prozess       2.5      3.0      3.5      trend up (slow) [WARN]
Umsetzung     4.0      4.2      4.3      trend up

Overall       3.5      3.8      4.2      trend up

Aktion bei Prozess (Saeule < 4 nach 3 Checkups): `aos-playbooks` Modus C/D.
```

Wenn weniger als 2 Checkups: "Mehr Checkups noetig fuer Trend. `aos-org-checkup`."

### Sektion 4: Themen-Resolution

Read `ISSUES/resolved/`. Parse Frontmatter fuer Resolution-Datum.

Pro Quartal:
- Themen-Erstellungs-Count.
- Themen-Resolution-Count.
- Avg-Tage-zur-Loesung.

```
Themen-Resolution
Quartal     Geschaffen  Geloest   Open-am-Ende  Avg-Tage-zur-Loesung
2025-Q3     12          10        2             18 Tage
2025-Q4     14          13        3             14 Tage
2026-Q1     11          10        4             12 Tage

Trend: Resolution-Geschwindigkeit verbessert sich.
Backlog: leicht wachsend (2 -> 4).
```

### Sektion 5: Aufgaben-Completion

Read `TODOS/done/` mit `completed_on` Frontmatter + `TODOS/` Historie.

Pro Woche letzte 8:
- Aufgaben referenced in TODOS.
- Davon in `done/`.
- Completion-Rate %.

```
Wochen-Completion-Rate (letzte 8 Wochen)
W00  75%      W04  82%
W01  80%      W05  85%
W02  78%      W06  88%
W03  85%      W07  92%

Avg: 83% (Target 90%+)
Trend: aufsteigend.

Pro Owner letzte 4 Wochen:
gerald   88% (target 90%)
anna     92%
lukas    78% [WARN]
```

### Sektion 6: Wochenmeeting-Gesundheit

Read alle `TEAM-MEETINGS/weekly-scorecard-meeting/*.md`. Parse avg_rating + Datum.

```
Wochenmeeting-Gesundheit (letzte 13 Wochen)
Ratings (Target 8+):
W00  8.0     W07  8.5     W11  8.8
W01  7.5     W08  8.2     W12  9.0
W02  8.0     W09  8.5
W03  7.8     W10  7.5
W04  8.2
W05  8.5
W06  8.5

Avg: 8.3
Cadence: 13/13 Wochen gehalten [OK]
```

Patterns:
- Rating drops 2+ Wochen unter 8: warnen.
- Cadence-Bruch (Wochen verpasst): warnen.

### Sektion 7: Composite Health-Trajectory

Aggregiere Sub-Scores. Berechne Composite ueber Zeit.

```
AOS-Health-Composite (Quartals-Verlauf)
              Q2'25   Q3'25   Q4'25   Q1'26
Ziel-Rate     67%     71%     83%     86%
Score-Rate    72%     78%     82%     85%
Checkup       3.5     3.8     4.0     4.2
Themen-Vel    -       -       18d     14d
Tasks-Rate    75%     80%     83%     85%
WM-Rating     7.8     8.0     8.3     8.5

Trajectory: SOLID upward.

Highlights:
+ Ziel-Completion ueber Target seit 2 Quartalen.
+ Checkup-Score 4.2 (Strong).
- Pipeline-EUR Metric needs attention.
- Lukas under Wochen-Completion-Target.
```

## Guardrails

- **NIEMALS schreiben.**
- **Mindestens 2 Datenpunkte fuer Trend.**
- **Pro Sektion eine Tabelle plus 1-3 Pattern-Bullets.**
- **Aktion-Vorschlaege konkret.** Mit Skill-Namen.
- **Niemals em-dashes.**

## Verknuepfte Skills

Liest aus:
- `aos-90day-goals` (Quartale)
- `aos-scoreboard` (Wochen-Files)
- `aos-org-checkup` (Checkup-Files)
- `aos-issue-fixing` (Themen-Resolution)
- `aos-tasks` (Completion-Rate)
- `aos-weekly-scorecard-meeting` (Ratings + Cadence)

Schreibt nichts.