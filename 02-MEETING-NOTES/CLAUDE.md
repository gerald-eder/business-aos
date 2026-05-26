---
type: folder-readme
scope: meeting-notes
applies_to: 02-MEETING-NOTES/ — Business AOS
---

## What's here

Single source für ALLE Meetings dieser Firma. External (Kunden, Partner, Investoren) UND internal (Team-Syncs, 1-on-1s). Plus „Calls & Meetings Log" (kurze Call-Records).

## Frontmatter spec

```yaml
---
type: meeting
meeting_type: kunden | partner | investor | team-sync | 1-on-1 | call-log | board
date: 2026-05-20
attendees:
  - "[[../PEOPLE/{name}]]"
  - "[[../PEOPLE/{name}]]"
company: "[[../COMPANIES/{name}]]"     # optional, falls extern
project: "[[../04-PROJECTS/{slug}]]"          # optional
duration_min: 45
status: scheduled | completed | cancelled
tasks_created: [task-slug-1, task-slug-2]  # optional
tags: [meeting, {sales|product|hr|...}]
created: 2026-05-20
---
```

## Filename convention

`{YYYY-MM-DD}-{slug}.md`, kebab-case.

Beispiele:
- `2026-05-20-hamacher-setup-call.md`
- `2026-05-20-team-sync-marketing.md`
- `2026-05-20-1on1-{name}.md`

## Sub-Folder?

Optional. Bei >100 Meetings/Jahr: `02-MEETING-NOTES/{YYYY}/` Jahres-Subfolder. Sonst flach.

## Lookup patterns

- **„Meetings diese Woche"** → Bases-Query `WHERE date BETWEEN this_week`
- **„Alle Meetings mit Hamacher"** → grep für wikilink `[[../COMPANIES/hamacher]]`
- **„Calls & Meetings Log letzten 30 Tage"** → `meeting_type: call-log AND date > today - 30`
- **„Action Items aus Meeting X"** → frontmatter `tasks_created` Array

## Granola-Integration

Falls Granola als Transcriber genutzt wird: Granola schreibt direkt nach 02-MEETING-NOTES/. Filename-Template + Frontmatter-Sync via Granola-MCP.

## Anti-Patterns

- KEIN Meeting ohne `attendees` + `meeting_type`
- KEIN Action-Item im Body OHNE entsprechenden Task in `../03-TODOS/open/`
- People/Companies NIE als plain text — IMMER Wikilinks
