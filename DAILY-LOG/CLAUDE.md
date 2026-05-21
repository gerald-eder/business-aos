---
type: folder-readme
scope: daily-log
applies_to: DAILY-LOG/ — Business AOS
---

## What's here

Tägliches Append-Only Log. AI-Sessions + Operator schreiben hier rein was an dem Tag passiert ist. Wikilinks zu Tasks, Meetings, Decisions die heute relevant waren.

Im Vault-Pattern entspricht das den „DAILY/{date}.md" Files.

## Filename convention

`{YYYY-MM-DD}.md` — eine Datei pro Tag.

## Frontmatter spec

```yaml
---
type: daily-log
date: 2026-05-20
day_of_week: Mittwoch
energy: 1-5
focus_score: 1-5
tags: [daily]
created: 2026-05-20
---
```

## Body Structure

```markdown
## Morning Brief
- Top focus heute: ...
- Open from Weekly: → [[../WEEKLY-TODOS/2026-W21-...]]

## Activity
- 09:00 — meeting with [[../PEOPLE/{name}]] → [[../02-MEETING-NOTES/2026-05-20-...]]
- 11:00 — closed task [[../03-TASKS/done/...]]
- 14:00 — decision: [[../DECISIONS/2026-05-20-...]]
- 16:00 — started project [[../04-PROJECTS/{slug}]]

## Evening Reflection
- What worked: ...
- What didn't: ...
- Tomorrow's top focus: ...
```

## Append-Only Rule

Daily-Logs werden NICHT rückwirkend editiert. Korrekturen kommen in den Folge-Tag.

## Lookup patterns

- **„Letzte 7 Tage"** → `DAILY-LOG/2026-05-*.md` last 7 by date
- **„Was passierte am 2026-05-15?"** → direkt `DAILY-LOG/2026-05-15.md`
- **„Pattern in Energy/Focus"** → frontmatter aggregate über Zeit

## Anti-Patterns

- KEIN Daily-Log für Zukunfts-Tage anlegen.
- KEINE Tasks hier inventieren. Wikilinks zu existing TASKS-Files.
- KEIN Replace eines bestehenden Daily-Logs. Append only.
