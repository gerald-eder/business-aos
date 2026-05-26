---
type: folder-readme
scope: big5-meetings
applies_to: TEAM-MEETINGS/ — Business AOS
---

## What's here

Top-Tier strategische Recurring Meetings. NICHT zu verwechseln mit `../02-MEETING-NOTES/` (= alle Meetings).

Big-5 = die 5 wichtigsten regelmäßigen Strategie-Termine die als Cadence laufen. Pro Big-5 ein Sub-Folder mit der gesamten Meeting-Serie.

## Empfohlene Big-5

| # | Meeting | Cadence | Owner | Format |
|---|---|---|---|---|
| 1 | **Weekly Leadership (L10)** | Weekly Mo 10:00 | Integrator | 90min EOS-L10 |
| 2 | **Monthly Strategy Review** | Monthly 1st Friday | Visionary | 2h Vision-Check |
| 3 | **Quarterly Off-Site** | Quarterly | Leadership-Team | Full day 90-Day Goals-Setting |
| 4 | **Annual Planning** | Annually Q4 | Leadership-Team | 2-3 days V/TO + Year-Plan |
| 5 | **Board / Investor Update** | Quarterly | CEO | 1h Performance-Report |

(Anpassbar pro Firma. Was deine 5 wichtigsten Strategie-Cadences sind, lebt hier.)

## Struktur

```
TEAM-MEETINGS/
├── weekly-l10/
│   ├── 2026-W21-l10.md
│   ├── 2026-W22-l10.md
│   └── ...
├── monthly-strategy/
│   ├── 2026-05-strategy.md
│   └── ...
├── quarterly-offsite/
│   └── 2026-Q2-offsite.md
├── annual-planning/
│   └── 2026-annual-planning.md
└── board-update/
    └── 2026-Q1-board-update.md
```

## Frontmatter spec

```yaml
---
type: big5-meeting
big5_type: weekly-l10 | monthly-strategy | quarterly-offsite | annual-planning | board-update
date: 2026-05-20
attendees:
  - "[[../PEOPLE/{name}]]"
agenda:
  - "Segue (5min)"
  - "Headlines from Customers + Team (5min)"
  - "Scorecard Review (5min)"
  - "90-Day Goal Review (5min)"
  - "To-Do List Review (5min)"
  - "Headlines (10min)"
  - "IDS (Identify, Discuss, Solve) (60min)"
  - "Conclude + Rate (5min)"
duration_min: 90
rating: 8/10
status: scheduled | completed | cancelled
linked_issues: ["[[../05-ISSUES/open/{slug}]]"]
linked_milestones: ["[[../90-DAY-GOALS/current/{slug}]]"]
created: 2026-05-20
---
```

## L10 Agenda Template

EOS Level-10 Meeting hat fixe Sektionen. Template in `../DOCUMENTATION/templates/weekly-l10.md`.

## Lookup patterns

- **„Last L10"** → `weekly-l10/` sorted by date DESC
- **„Open Issues from L10s"** → grep `linked_issues:` Wikilinks
- **„Rock-Progress aus Quarterly Off-Site"** → `quarterly-offsite/{current-quarter}.md`

## Anti-Patterns

- KEIN ad-hoc Meeting hier. Customer-Calls, 1-on-1s, Sales-Calls leben in `../02-MEETING-NOTES/`.
- KEIN L10 ohne Rating. Jedes Meeting wird am Ende auf 10-Skala bewertet.
- KEINE Issues-Discussion hier — Issues werden gefiltert und in `../05-ISSUES/open/` geöffnet, dann im IDS verarbeitet.
