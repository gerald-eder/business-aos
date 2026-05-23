---
name: aos-monthly-business-review
description: Use when user asks for "Monthly Business Review", "MBR", "Monatsreview", "Monats-Pulse", "Course-Correction", "Monatszahlen", "wo stehen wir diesen Monat". 2-4h deep look into operational health, budget tracking, scorecard trends, and whether frontline execution is aligning with broader strategic targets. Writes to "TEAM-MEETINGS/monthly-business-review/YYYY-MM.md".
---

# Monthly-Business-Review-Skill

Scalable OS Monthly Business Review. Brücke zwischen Weekly Scorecard Meetings (tactical) und Quarterly Sprint Plans (strategic). Course-Correction. 2-4 Stunden.

## Trigger

User sagt: "Monthly Business Review", "MBR starten", "Monatsreview", "Monats-Pulse", "Course-Correction", "Monatszahlen", "Sprint-Halbzeit-Check".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Aktueller Monat: !`date +%Y-%m`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/monthly-business-review/YYYY-MM.md` | Monats-Output |
| `SCORECARD/_weekly/` | Trend-Source der letzten 4 Wochen |
| `90-DAY-GOALS/current/` | Sprint-Goals Mid-Quarter-Check |
| `TODOS/done/` | Completion-Rate der letzten 4 Wochen |
| `ISSUES/resolved/` + `open/` | Issue-Resolution-Rate |
| `DOCUMENTATION/vision-traction.md` | Strategy-Alignment-Check |

## Agenda (2-4h)

1. **Scorecard Trends** (30-45 min) — alle Metrics letzte 4 Wochen. Welche Trends positiv/negativ? Welche Metrics korrigieren?
2. **Budget-Tracking** (30 min) — actuals vs forecast. Wo überzogen? Wo unterausgeschöpft?
3. **90-Day-Goals Mid-Check** (30-45 min) — pro Sprint-Goal: on-track / at-risk / off-track. Was muss umgesteuert werden?
4. **Strategy-Alignment** (30 min) — passt operative Execution zur Vision/Traction-Doc? Wo Drift?
5. **Operational Health** (30 min) — Team-Capacity, Bottlenecks im Org-Chart, Process-Drift
6. **Course-Correction-Decisions** (30 min) — was ändern wir konkret für den Rest des Quartals?

## Output-Format

```yaml
---
note-type: monthly-business-review
month: 2026-05
quarter: 2026-Q2
moderator: gerald
duration_min: 180
status: complete
created: 2026-05-31
---

# Monthly Business Review 2026-05

## Scorecard Trends
- MRR: 12.4k → 14.1k (+14%, on-track)
- ...

## Budget
- ...

## 90-Day-Goals Mid-Check
- Skalierer 100 Members: at-risk (60 erreicht, 40 in 6 Wochen)
- ...

## Course-Corrections
- TODO Gerald: Funnel-Test Variation B → TODOS/open/funnel-variation-b.md
- ...
```

## Skill-Logik (Phase 2 Build)

1. Lade Scorecard-Trends der letzten 4 Wochen aus `SCORECARD/_weekly/`.
2. Aggregate TODOs done/cancelled letzten Monat → Completion-Rate pro Owner.
3. Check 90-Day-Goals Status (auto vs manual update).
4. Generate Briefing-Pack.
5. Walk durch 6 Sections.
6. Course-Corrections → TODOs (Owner mandatory) + ggf. ISSUES.

## Status: STUB

Body needs Phase 2 expansion — Skill funktioniert als Template-Anker, voller Walk-Through-Code kommt im nächsten Sprint.