---
type: folder-readme
scope: 90-day-goals
applies_to: 90-DAY-GOALS/ — Business AOS
---

## What's here

EOS "90-Day Goals": Top 3-7 quartalsweise Milestones die die Firma in 90 Tagen erreichen will. Jeder 90-Day Goal hat einen Owner, Definition-of-Done, und cascadet aus einem Annual Goal.

Im scalable.co Company OS entspricht das der „90-Tage Sprint" DB.

## Struktur

```
90-DAY-GOALS/
├── current/        Laufende Quarter (Q2 2026)
│   ├── q2-2026-30-paying-customers.md
│   ├── q2-2026-product-v2-launch.md
│   └── ...
└── archive/        Vergangene Quartals
    └── q1-2026-{slug}.md
```

## Filename convention

`{YYYY-QX}-{slug}.md`, z.B.:
- `current/q2-2026-30-paying-customers.md`
- `archive/q1-2026-website-relaunch.md`

## Frontmatter spec

```yaml
---
type: 90-day-goal
quarter: 2026-Q2
status: on-track | at-risk | off-track | achieved | dropped
owner: "[[../PEOPLE/{name}]]"
parent_annual_goal: "[[../DOCUMENTATION/annual-goals/{slug}]]"
key_results:
  - "KR1: messbares Outcome 1"
  - "KR2: messbares Outcome 2"
linked_projects:
  - "[[../04-PROJECTS/{slug}]]"
target_date: 2026-06-30
progress_percent: 60
last_review: 2026-05-20
tags: [revenue, growth]
created: 2026-04-01
---
```

## Body Structure

```markdown
## Definition of Done
{{Was muss am 30.06.2026 erreicht sein, damit dieser 90-Day Goal "achieved" ist?}}

## Why this matters
{{Wie cascadet das aus dem Annual Goal?}}

## Weekly Check-ins
- W14: status on-track, progress 15%
- W15: status on-track, progress 25%
- ...

## Blockers
- ...

## Linked
- Parent: [[../DOCUMENTATION/annual-goals/...]]
- Projects: [[../04-PROJECTS/...]]
```

## Rock-Limit

Max 7 90-Day Goals pro Quarter pro Firma. Lieber 3 große 90-Day Goals komplett-shippen als 12 halbgar.

## Lookup patterns

- **„Aktuelle 90-Day Goals"** → `current/` filter `status: on-track OR at-risk`
- **„Off-track 90-Day Goals"** → grep `status: off-track`
- **„90-Day Goals zu Goal X"** → grep `parent_annual_goal: [[...annual-goals/{slug}]]`

## Anti-Patterns

- KEIN 90-Day Goal ohne `parent_annual_goal:`. Jeder 90-Day Goal cascadet hoch.
- KEIN 90-Day Goal ohne `key_results:`. Ohne measurable Outcome ist es kein Rock.
- KEIN Rock-File für Zukunfts-Quarter erstellen bevor Quarterly-Planning passiert ist.
- Status-Updates wöchentlich. Wer 90-Day Goal nicht updated → flag in L10.
