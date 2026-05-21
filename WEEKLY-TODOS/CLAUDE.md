---
type: folder-readme
scope: weekly-todos
applies_to: WEEKLY-TODOS/ — Business AOS
---

## What's here

Wöchentliche Top-Fokus-Tasks. Eine Datei pro Woche mit den 3-7 Items die diese Woche zwingend erledigt werden.

Differenz zu `../03-TASKS/`: dort leben ALLE atomic Tasks. Hier leben nur die Top-Fokus-Auswahl der laufenden Woche als curated Subset (Wikilinks zu 03-TASKS-Files).

Im scalable.co Company OS entspricht das der „Weekly To-Dos" DB.

## Filename convention

`{YYYY-Www}-{slug}.md`, z.B.:
- `2026-W21-customer-onboarding-sprint.md`
- `2026-W22-pricing-finalize.md`

Optional: eine generische `current-week.md` für die laufende Woche, vorletzte Woche `last-week.md` rotated.

## Frontmatter spec

```yaml
---
type: weekly-todo
week: 2026-W21
owner: "[[../PEOPLE/{name}]]"
status: planned | in-progress | reviewed
tasks:
  - "[[../03-TASKS/in-progress/customer-onboarding-acme]]"
  - "[[../03-TASKS/open/pricing-page-rewrite]]"
parent_milestone: "[[../90-DAY GOALS/current/q2-2026-30-customers]]"
created: 2026-05-20
---
```

## Body Structure

```markdown
## This Week's Top Focus

1. [[../03-TASKS/in-progress/...]] — Why this matters
2. [[../03-TASKS/open/...]] — Why this matters
3. ...

## Friday Review

- Done: ...
- Carried over: ...
- Lessons: → [[../HIGHLIGHTS/{slug}]]
```

## Lookup patterns

- **„Diese Woche"** → grep `week: current_ISO_week`
- **„Was hat funktioniert?"** → Friday-Review-Section

## Anti-Patterns

- KEINE neuen Tasks hier inventieren. Wikilinks zu existierenden 03-TASKS-Files.
- KEINE Weekly-File für „falls die Woche kommt" — nur die laufende Woche.
- KEINE >10 Items in Weekly-Focus. Max 7. Lieber rigoros priorisieren.
