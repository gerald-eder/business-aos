---
name: aos-12-quarter-plan
description: Use when user asks for "12-Quarter Plan", "3-Jahres-Strategie", "Long-Range Planning", "BHAG setzen", "Strategic Vision", "3-year roadmap", "wo wollen wir in 3 Jahren stehen", "Strategie refreshen". Rolling 12-quarter (3-year) strategic plan. Revisited at annual review + quarterly sprint plans for course alignment. Writes to "TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md" + updates vision-traction.md 3-year section.
---

# 12-Quarter-Plan-Skill

Scalable OS Long-Range Strategic Planning. 3-Jahres-Horizont, rolling. Wird beim Annual Review komplett refreshed und beim Quarterly Sprint Plan an den Rand angesehen ("sind wir noch auf Kurs zur 3-Jahres-Vision?").

## Trigger

User sagt: "12-Quarter Plan", "3-Jahres-Strategie", "Long-Range Planning", "BHAG setzen", "Strategic Vision", "3-year roadmap", "wo wollen wir in 3 Jahren stehen", "Strategie refreshen", "Long-Range refresh".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Aktuelles Jahr: !`date +%Y`
- 3-Jahres-Horizont-Ende: !`date -v+3y +%Y` (macOS) oder !`date -d "+3 years" +%Y` (linux)

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md` | Snapshot zum Refresh-Datum |
| `DOCUMENTATION/vision-traction.md` | Vision-Source (10-Year + 3-Year + 1-Year Sections) |
| `90-DAY-GOALS/current/` + `archive/` | Sprint-Goal-History für Kalibrierung |
| `SCORECARD/metrics.md` | Long-Range-KPIs Definition |
| `DOCUMENTATION/annual-goals/` | Annual-Goal-Cascade |

## Konzept

12 Quarters = 36 Monate = 3 Jahre. Plan ist nicht ein einmaliges Dokument sondern ein **rolling forecast**: jedes Quartal verschiebt sich der Horizont um 1 Quartal nach vorne.

```
Q0      Q1      Q2     Q3     Q4     Q5     Q6     Q7     Q8     Q9     Q10    Q11    Q12
|Now|   ----- Year 1 -----    ----- Year 2 -----    ----- Year 3 -----
Sprint  detailed milestones    directional bets       BHAG-Horizont
```

## Agenda (1-2h Solo-Refresh, oder Halbtag mit Team)

| Nr | Sektion | Zeit | Zweck |
|---|---|---|---|
| 1 | BHAG / 10-Year North Star | 15 min | Vision aus vision-traction prüfen |
| 2 | 3-Year Picture (Q12 Target) | 20 min | Revenue, Team, Product, Markt |
| 3 | Year-1 Plan (Q4 Target) | 20 min | Detaillierte Milestones |
| 4 | Year-2 Plan (Q8 Target) | 15 min | Strategic Bets, weniger Detail |
| 5 | Year-3 Plan (Q12 Target) | 15 min | Direction, Outcome-Vision |
| 6 | Strategic Bets | 15 min | 3-5 große Wetten |
| 7 | Constraints + Risks | 10 min | Was muss erreicht werden, was kann scheitern |
| 8 | Quarter-by-Quarter Milestones | 15 min | Tabelle Q1-Q12 |
| 9 | Calibration | 10 min | Cross-Check mit Sprint-Goal-History |

## Workflow

### Schritt 1: BHAG / 10-Year North Star (15 min)

Read `DOCUMENTATION/vision-traction.md` Section „10-Year Goal" + „Core Values".

Frage:
- Steht die BHAG noch? Hat sich Markt / Persönliches / Ambition verschoben?
- Wenn ja: was ist die neue 10-Year-Vision?

→ Wenn BHAG ändert: update vision-traction.md direkt (Skill `aos-vision`) und fortsetze.

### Schritt 2: 3-Year Picture (Q12 Target, 20 min)

Definiere konkret was in 3 Jahren wahr sein muss damit die BHAG plausibel ist:

| Dimension | Heute (Q0) | Q12 Target |
|---|---|---|
| Revenue | 30k/mo | 250k/mo |
| Team | 1 founder + 1 AI agent | 8 FTE + 4 AI agents |
| Product | UmsatzAI MVP | DACH-Default-AI-Platform |
| Markt-Position | 5 Kunden | 200 Kunden |
| Personal | Solo-Founder | CEO + Operator-Team |

### Schritt 3: Year-1 Plan (Q4 Target, 20 min)

Detaillierte Milestones für die nächsten 12 Monate. Was muss in jedem Quartal Q1-Q4 erreicht sein?

```
Q1 (current quarter): UmsatzAI 15 Kunden, Skalierer Community 50 Members
Q2: UmsatzAI 30 Kunden, MBR-Rhythmus etabliert
Q3: 100k MRR, Anna-Agent v2
Q4: 150k MRR, 1st Hire (Operations)
```

Diese Year-1-Milestones werden später (im Quarterly Sprint Plan) in 90-Day-Goals übersetzt.

### Schritt 4: Year-2 Plan (Q8 Target, 15 min)

Weniger Detail, mehr Direction. Welche Plattform-/Team-/Markt-Bewegungen müssen Year 2 passieren?

```
Q5-Q8: 5 FTE built, 2nd-Product launched, DE-Markt-Expansion
```

### Schritt 5: Year-3 Plan (Q12 Target, 15 min)

Outcome-Vision. Wenn Year 1+2 funktionieren, wie sieht Year 3 aus?

### Schritt 6: Strategic Bets (15 min)

3-5 große Wetten der nächsten 3 Jahre:

1. UmsatzAI als Default-AI-Sales-Platform DACH (Plattform-Bet)
2. Skalierer als Network-Hub für Founders (Community-Bet)
3. Hermes Autonomous Worker als USP (Tech-Bet)
4. ...

Per Bet: Confidence-Level (high/medium/low), Reasoning, Kill-Criteria.

### Schritt 7: Constraints + Risks (10 min)

- **Constraints**: Was muss zwingend erreicht werden (Cash, Hires, Tech-Breakthroughs)?
- **Risks**: Was kann den Plan killen (Markt-Shift, AI-Disruption, Health, Burnout)?
- **Mitigations**: Was tun wir gegen die top-3 Risks?

### Schritt 8: Quarter-by-Quarter Milestones (15 min)

| Q | Date | Top-Milestone |
|---|---|---|
| Q1 | 2026-Q3 | UmsatzAI 15 Kunden |
| Q2 | 2026-Q4 | Skalierer 50 Members |
| Q3 | 2027-Q1 | 100k MRR |
| Q4 | 2027-Q2 | 1st Hire |
| ... | ... | ... |
| Q12 | 2029-Q2 | 250k MRR, 8 FTE |

### Schritt 9: Calibration (10 min)

Cross-Check: passen die Q1-Q4 Milestones zu den **letzten 4 Sprint-Goal-Completion-Raten** (aus `90-DAY-GOALS/archive/`)?

```
Last 4 Sprints Completion-Rate: 65%
=> Year-1 Plan ist 35% zu ambitiös wenn velocity gleich bleibt
=> Entweder: Plan kürzen, Velocity steigern (Hire?), oder Risiko akzeptieren
```

## Output-Format

```yaml
---
note-type: 12-quarter-plan
revision_date: 2026-05-23
quarter_horizon: 12
horizon_start: 2026-Q3
horizon_end: 2029-Q2
status: active
created: 2026-05-23
---

# 12-Quarter Plan — Revision 2026-05

## BHAG (10-Year)
Standard-AI-Vertriebsplattform für KMUs im DACH-Raum, 8 Businesses parallel mit AI-Agents als operativem Layer.

## 3-Year Picture (Q12, 2029-05)
- Revenue: 3 Mio EUR/Jahr aggregiert
- Team: 8 FTE + 4 AI Agents
- UmsatzAI: 200+ Kunden
- ...

## Year-1 Milestones (Q1-Q4)
- Q1: UmsatzAI 15 Kunden
- Q2: Skalierer 50 Members
- ...

## Year-2 Bets (Q5-Q8)
- ...

## Year-3 Direction (Q9-Q12)
- ...

## Strategic Bets
1. **UmsatzAI als Default-AI-Sales-Platform DACH** (high confidence, kill if <20 Kunden Q4)
2. ...

## Constraints + Risks
- Constraints: 200k Funding by Q6, 1st FTE Hire by Q4
- Top-3 Risks: ...

## Quarter-by-Quarter
| Q | Date | Top-Milestone |
|---|---|---|
| ... | ... | ... |

## Calibration vs Sprint-Goal-History
Last-4-Sprints completion: 65%
Plan ambitious by ~35% — accept, hire, or trim?
```

## Skill-Logik

1. Read `DOCUMENTATION/vision-traction.md` für 10-Year + 3-Year + 1-Year Sections.
2. Read `90-DAY-GOALS/archive/` für Completion-Rate-Trend.
3. Walk durch 9 Sections.
4. Bei BHAG-Change: prompt user ob `aos-vision` refresh läuft.
5. Save als datiertes Snapshot-File (`TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md`).
6. Update `vision-traction.md` 3-Year-Picture Section wenn Drift.
7. Summary: "12-Quarter Plan refreshed. BHAG: [keep/change]. Y Strategic Bets. Z Risks. Velocity-Calibration: X%."

## Guardrails

- **Direction-over-Detail**: Year 2-3 sind direction, nicht Excel-Plan. Year 1 ist konkret, Rest ist Vektor.
- **Kalibrierung mit Vergangenheit.** Plan-Ambition muss zu historischer Velocity passen, sonst Lüge.
- **Strategic Bets brauchen Kill-Criteria.** Sonst werden sie zu Sunk-Cost-Anker.
- **Refresh-Cadence: jährlich beim Annual Review + ad-hoc bei großen Markt-Shifts.**
- **Niemals em-dashes.**

## Anti-Patterns

- 12-Quarter-Plan als detaillierten Excel-Forecast bauen → nutzlos, wird nie nachgehalten.
- BHAG-Refresh ohne Vision-Doc-Update → Drift zwischen 12-Quarter-Plan und Operating-Vision.
- Strategic Bets ohne Confidence + Kill-Criteria → kein Pruning möglich.
- Year-2-3 detaillieren wie Year 1 → False Precision, verbrennt Zeit.