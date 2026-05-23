---
name: aos-12-quarter-plan
description: Use when user asks for "12-Quarter Plan", "3-Jahres-Strategie", "Long-Range Planning", "BHAG setzen", "Strategic Vision", "3-year roadmap", "wo wollen wir in 3 Jahren stehen". Rolling 12-quarter (3-year) strategic plan. Revisited at annual review + quarterly sprint plans. Writes to "TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md".
---

# 12-Quarter-Plan-Skill

Scalable OS Long-Range Strategic Planning. 3-Jahres-Horizont, rolling. Wird beim Annual Review komplett refreshed und beim Quarterly Sprint Plan an den Rand angesehen ("sind wir noch auf Kurs zur 3-Jahres-Vision?").

## Trigger

User sagt: "12-Quarter Plan", "3-Jahres-Strategie", "Long-Range Planning", "BHAG setzen", "Strategic Vision", "3-year roadmap", "wo wollen wir in 3 Jahren stehen", "Strategie refreshen".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Aktuelles Quartal: !`date +%Y-Q` (ggf. via formula)

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md` | Snapshot zum Refresh-Datum |
| `DOCUMENTATION/vision-traction.md` | Vision Source — 10-Year Goal, 3-Year Picture, 1-Year Plan |
| `90-DAY-GOALS/current/` | Aktuelle Sprint-Goals als Quarter-0 |
| `SCORECARD/metrics.md` | Long-Range-KPIs |

## Konzept

12 Quarters = 36 Monate = 3 Jahre. Plan ist nicht ein einmaliges Dokument sondern ein **rolling forecast**: jedes Quartal verschiebt sich der Horizont um 1 Quartal nach vorne.

```
Q0 (current)  Q1   Q2   Q3   Q4   Q5   Q6   Q7   Q8   Q9   Q10  Q11
   |Now|     |    | Y1 |    |    | Y2 |    |    | Y3 |    |
   Sprint-Goals (90-day, executable)         Strategic Bets (directional)
```

## Sections

1. **BHAG / 10-Year North Star** — was ist die Vision? (from vision-traction.md, refresh prüfen)
2. **3-Year Picture (Quarter 12 Target)** — Revenue, Team-Size, Product-Reife, Markt-Position
3. **Year-1 Plan (Quarter 4 Target)** — konkrete Meilensteine
4. **Year-2 Plan (Quarter 8 Target)** — Strategic Bets, weniger Detail
5. **Year-3 Plan (Quarter 12 Target)** — Direction, Outcome-Vision
6. **Strategic Bets** — was sind die 3-5 großen Wetten der nächsten 3 Jahre?
7. **Constraints + Risks** — was muss erreicht werden, was kann scheitern?
8. **Quarter-by-Quarter Milestones** — Tabelle Q1-Q12 mit Top-Milestone pro Quartal

## Output-Format

```yaml
---
note-type: 12-quarter-plan
revision_date: 2026-05-23
quarter_horizon: 12
status: active
created: 2026-05-23
---

# 12-Quarter Plan — Revision 2026-05

## BHAG
Standard-AI-Vertriebsplattform für KMUs im DACH-Raum, 8 Businesses parallel mit AI-Agents als operativem Layer.

## 3-Year Picture (Q12, 2029-05)
- Revenue: 3 Mio EUR/Jahr aggregiert
- Team: 12 FTE
- UmsatzAI: 100+ aktive Kunden
- ...

## Year-1 Milestones
- Q1: UmsatzAI 30 Kunden
- Q2: Skalierer Community 100 Members
- ...

## Strategic Bets
1. UmsatzAI als Default-AI-Sales-Platform DACH
2. Skalierer als Network-Hub
3. ...

## Quarter Milestones
| Q | Date | Top-Milestone |
|---|---|---|
| Q1 | 2026-Q3 | UmsatzAI 15 Kunden |
| Q2 | 2026-Q4 | Skalierer 50 Members |
| ... | ... | ... |
| Q12 | 2029-Q2 | 3 Mio EUR Annual Revenue |
```

## Skill-Logik (Phase 2 Build)

1. Lese aktuelle `vision-traction.md` für 10-Year + 3-Year + 1-Year Sections.
2. Vergleiche mit letztem 12-Quarter-Plan (`TEAM-MEETINGS/12-quarter-plan/*.md`, neuestes).
3. Walk durch 8 Sections, frage was sich geändert hat.
4. Output neues Plan-File mit Revision-Date.
5. Update `vision-traction.md` 3-Year-Picture wenn Drift.
6. Cross-Check: matchen Quarter-Milestones zu den Sprint-Goals der nächsten 4 Quartale?

## Status: STUB

Body needs Phase 2 expansion — Skill funktioniert als Template-Anker, voller Walk-Through-Code kommt im nächsten Sprint.