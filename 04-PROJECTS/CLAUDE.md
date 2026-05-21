---
type: folder-readme-template
scope: projects-subfolder
applies_to: 04-PROJECTS/ — Business AOS
---

## What's here

Initiatives mit klarem Scope + Endpunkt. Ein Sub-Folder pro Project mit `_context.md` + `next-steps.md`.

## Project-Folder-Struktur

```
04-PROJECTS/
  {project-slug}/
    _context.md         # Brief: Goal, Scope, Deadline, Stakeholders
    next-steps.md       # Top 3-5 Priorities, manuell oder AI-gepflegt
    {note-files}.md     # Optional: Research, Decisions, Sub-Plans
```

## Frontmatter spec (`_context.md`)

```yaml
---
type: project
status: planned | doing | ongoing | done | paused | cancelled
project-type: venture | client | internal | research
business: umsatzai | edervest | ...                # optional, parent business
start: 2026-05-20
deadline: 2026-Q3                                  # optional, target end
owner: gerald | agent:openclaw                     # primary responsible
goal: 'one-sentence goal statement'
success-criteria:
  - 'Measurable outcome 1'
  - 'Measurable outcome 2'
tags: [setup, launch, migration]
---
```

## `next-steps.md` — was du jeden Tag siehst

Format: top 3-5 actionable next steps, sortiert nach priority. AI pflegt das nach Task-Updates:

```markdown
## Next Steps (Top 5)

1. [[../../03-TASKS/open/task-slug-1]] — kurzbeschreibung, due 2026-05-22
2. [[../../03-TASKS/open/task-slug-2]] — kurzbeschreibung, due 2026-05-25
3. ...
```

Wenn ich frage „Was läuft in Project X?" → AI liest `next-steps.md` + queryt offene Tasks mit `project: {slug}`.

## Lookup patterns

- **„Status aller Projekte"** → Bases-Query: `WHERE type = project AND status IN [doing, ongoing]`
- **„Top Priorities pro Project"** → grep über alle `04-PROJECTS/*/next-steps.md`
- **„Tasks für Project X"** → frontmatter filter `project: {slug}` über 03-TASKS/

## Project vs Business

| Project | Business |
|---|---|
| Hat Endpunkt (Deadline, „done" Status) | Ongoing, kein Endpunkt |
| Lebt in `04-PROJECTS/{slug}/` | Lebt in `BUSINESSES/{slug}/` |
| `project-type: venture | client | internal` | `business_type: brand-business | legal-entity | ...` |
| Beispiel: „agentanna-launch-2026-q3" | Beispiel: „umsatzai" |

Ein Business KANN Projects haben (`BUSINESSES/umsatzai/04-PROJECTS/q3-funnel-optimization/`).

## Anti-patterns

- NIE Project ohne `goal` + `success-criteria` (kein Done-Definition)
- NIE Business als Project anlegen (Edervest, UmsatzAI sind ongoing Businesses, nicht Projects)
- NIE Tasks in `04-PROJECTS/{slug}/tasks/` — Tasks gehören in `03-TASKS/{status}/` mit `project:` frontmatter
