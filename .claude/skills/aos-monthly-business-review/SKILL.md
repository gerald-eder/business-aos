---
name: aos-monthly-business-review
description: Use when user asks for "Monthly Business Review", "MBR", "Monatsreview", "Monats-Pulse", "Course-Correction", "Monatszahlen", "wo stehen wir diesen Monat", "Sprint-Halbzeit-Check". 2-4h deep look into operational health, budget tracking, scorecard trends, and whether frontline execution is aligning with broader strategic targets. Bridge between weekly tactical and quarterly strategic. Writes to "TEAM-MEETINGS/monthly-business-review/YYYY-MM.md".
---

# Monthly-Business-Review-Skill

Scalable OS Monthly Business Review. Brücke zwischen Weekly Scorecard Meetings (tactical) und Quarterly Sprint Plans (strategic). Course-Correction-Session. 2-4 Stunden.

## Trigger

User sagt: "Monthly Business Review", "MBR starten", "Monatsreview", "Monats-Pulse", "Course-Correction", "Monatszahlen", "Sprint-Halbzeit-Check", "wie läuft der Monat".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Aktueller Monat: !`date +%Y-%m`
- Aktuelles Quartal: !`date +%Y-Q`$([ "$(date +%m)" -le 3 ] && echo 1 || ([ "$(date +%m)" -le 6 ] && echo 2 || ([ "$(date +%m)" -le 9 ] && echo 3 || echo 4)))

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/monthly-business-review/YYYY-MM.md` | Monats-Output |
| `SCORECARD/_weekly/` | Trend-Source der letzten 4 Wochen |
| `90-DAY-GOALS/current/` | Sprint-Goals Mid-Quarter-Check |
| `03-TODOS/done/` | Completion-Rate der letzten 4 Wochen |
| `05-ISSUES/resolved/` + `open/` | Issue-Resolution-Rate |
| `DOCUMENTATION/vision-traction.md` | Strategy-Alignment-Check |
| `DOCUMENTATION/team/aufstellung.md` | Owner-Validation für Action-Items |

## Agenda (2-4h)

| Nr | Sektion | Zeit | Zweck |
|---|---|---|---|
| 1 | Pre-Brief | 15 min | Briefing-Pack aus Daten generieren |
| 2 | Scorecard Trends | 30-45 min | Letzte 4 Wochen pro Metric |
| 3 | Budget-Tracking | 30 min | Actuals vs Forecast |
| 4 | 90-Day-Goals Mid-Check | 30-45 min | Sprint-Goals Status |
| 5 | Strategy-Alignment | 30 min | Operative vs Vision/Traction |
| 6 | Operational Health | 30 min | Team-Capacity, Bottlenecks, Process-Drift |
| 7 | Course-Corrections | 30 min | Konkrete Änderungen für Quartal-Rest |

## Workflow

### Schritt 1: Pre-Brief (15 min)

Generiere Briefing-Pack automatisch:

1. **Scorecard-Aggregation:** Glob `SCORECARD/_weekly/YYYY-Www-*.md` letzte 4 Wochen. Pro Metric: 4 Werte + Trend (steigend/fallend/flat) + Status vs Target.
2. **Goal-Status:** Read alle `90-DAY-GOALS/current/*.md`. Pro Goal: status + progress%, last_updated.
3. **TODO-Completion:** Count `03-TODOS/done/*.md` mit `created` in letzten 30 Tagen vs total created. Completion-Rate.
4. **Issue-Resolution:** Count `05-ISSUES/resolved/*.md` vs `open/*.md` mit `created` in letzten 30 Tagen.

Output: 1-Seiter Briefing am Top des Meeting-Files.

### Schritt 2: Scorecard Trends (30-45 min)

Pro Metric in `SCORECARD/_weekly/`:

```
Metric: MRR
  W18: 11.2k (target 12k, off-track)
  W19: 11.8k (target 12k, off-track)
  W20: 12.4k (target 12k, on-track)
  W21: 14.1k (target 12k, on-track)
  Trend: ↑ +26% over 4 weeks
  Verdict: COURSE-CORRECTING — keep
```

Per Metric Entscheidung: on-track / accelerating / decelerating / off-track → action.

Off-track → Course-Correction-Liste (Section 7).

### Schritt 3: Budget-Tracking (30 min)

Read finanzielle Source (extern, z.B. Stripe/CopeCart/Buchhaltung).

| Kategorie | Forecast Monat | Actual Monat | Delta | Status |
|---|---|---|---|---|
| Revenue | 50k | 47k | -6% | warning |
| Ads-Spend | 8k | 12k | +50% | over |
| Tools | 2k | 2.1k | +5% | OK |

Over-Budget → Course-Correction.

### Schritt 4: 90-Day-Goals Mid-Check (30-45 min)

Read alle `90-DAY-GOALS/current/*.md`. Pro Goal:

```
Goal: Skalierer Community 100 Members
  Owner: gerald
  Progress: 60/100 (60%)
  Days into Sprint: 45/90 (50%)
  Verdict: AT-RISK (Progress lags Days)
  Action: Funnel-Variation B testen → TODO
```

Status-Buckets:
- **on-track**: Progress% >= Days%
- **at-risk**: Progress% within 10pp of Days%
- **off-track**: Progress% < Days% - 10pp

At-Risk + Off-Track → Course-Correction.

### Schritt 5: Strategy-Alignment (30 min)

Read `DOCUMENTATION/vision-traction.md`. Check:

- Spiegeln die laufenden 90-Day-Goals das 1-Year-Plan?
- Spiegelt das Scorecard die Sweet-Spot-Customer-Metrics?
- Drift zwischen täglicher Arbeit und Strategy?

Frage: "Was machen wir gerade, das NICHT zur Vision passt? Was passt zur Vision, das wir NICHT machen?"

Drift → entweder Vision updaten (via `aos-vision`) oder Operative anpassen.

### Schritt 6: Operational Health (30 min)

- **Team-Capacity:** wer ist überlastet / unterausgelastet? (Cross-Check Team-Aufstellung)
- **Bottlenecks:** wo staut Arbeit sich (Process-Lens)?
- **Process-Drift:** welche Playbooks/Skills werden nicht mehr befolgt (FBA-Score)?
- **Org-Health:** Vibe-Check — Team-Energy, Conflict-Signals, Burn-Out-Risk

Issues hier → 05-ISSUES/open/ oder Course-Correction-TODO.

### Schritt 7: Course-Corrections (30 min)

Aggregiere alle Action-Triggers aus Section 2-6 zu konkreten Course-Corrections.

Pro Course-Correction:
- WAS ändert sich
- WER ownt
- WANN fällig
- WIE messen wir Erfolg

→ Inline-Action: schreibe `03-TODOS/open/{slug}.md` mit Frontmatter `source: monthly-business-review`, `owner: [[PEOPLE/...]]`, `due: ...`, `week: YYYY-Www`. **Owner ist mandatory.**

## Output-Format

```yaml
---
note-type: monthly-business-review
month: 2026-05
quarter: 2026-Q2
moderator: gerald
attendees: [gerald, naveed]
duration_min: 180
todos_created: 7
status: complete
created: 2026-05-31
---

# Monthly Business Review 2026-05

## Briefing
- MRR trend: ↑ +26% over 4 weeks
- 90-Day-Goals: 1 on-track, 2 at-risk, 1 off-track
- TODO completion: 78% (under 90% target)
- Issue resolution: 4 resolved / 3 new open

## 1. Scorecard Trends
...

## 2. Budget
...

## 3. 90-Day-Goals Mid-Check
- Skalierer 100 Members: AT-RISK (60/100, 50% time)
- ...

## 4. Strategy-Alignment
- Drift: Content-Engine läuft ohne Vision-Linkage. Add to Q2-Goals.
- ...

## 5. Operational Health
- ...

## 6. Course-Corrections (7 TODOs)
- Gerald: Funnel-Variation B testen, due 2026-06-15 → 03-TODOS/open/funnel-variation-b.md
- ...
```

## Skill-Logik

1. Check ob für diesen Monat schon MBR existiert. Falls ja: re-open vs neu.
2. Generate Briefing-Pack (Schritt 1).
3. Walk durch Sections 2-7 sequenziell.
4. Course-Corrections schreiben als TODOs mit `source: monthly-business-review` + mandatory owner.
5. Save Meeting-File.
6. Summary: "MBR done in X min. Y Course-Corrections. Z TODOs created."

## Guardrails

- **Daten zuerst, Diskussion danach.** Briefing-Pack first, sonst wird's Bauchgefühl-Theater.
- **Course-Corrections sind konkret + datiert + ge-ownt.** Nicht „wir sollten mal".
- **Vision-Drift wird benannt, nicht beschönigt.**
- **MBR ist nicht Quarterly.** Course-Correction, nicht neue Goals setzen.
- **Niemals em-dashes.**

## Anti-Patterns

- Stundenlanges Wieder-Diskutieren von Issues die im Weekly schon mehrfach durch waren → 05-ISSUES/open/ delegieren.
- MBR als verlängertes Weekly missbrauchen → Strategy-Alignment ist der Unterschied.
- Course-Corrections ohne Owner → wird nie passieren.