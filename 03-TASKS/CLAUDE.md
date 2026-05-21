---
type: folder-readme-template
scope: tasks-subfolder
applies_to: 03-TASKS/ — Business AOS
---

## What's here

Operative Tasks, folder-as-status. Eine .md Datei pro Task.

## Frontmatter spec

```yaml
---
type: task
status: open | in-progress | done | cancelled    # implicit via folder location
due: 2026-05-25                                    # YYYY-MM-DD, optional
priority: 1 | 2 | 3 | 4 | 5                       # 1 = highest
business: umsatzai | edervest | ...               # optional, default = personal
project: agentanna | second-brain-setup | ...     # optional
owner: gerald | agent:openclaw | agent:anna       # optional
blocked_by: [task-slug-1, task-slug-2]            # optional, list of dependencies
blocks: [task-slug-3]                             # optional, what this unlocks
tags: [setup, infra]                              # AI taggt automatisch
created: 2026-05-20
---
```

## Filename convention

`{slug}.md` in kebab-case, English oder DE. Beispiele:
- `setup-call-hamacher.md`
- `pricing-review-q3.md`
- `cleverclemens-broker-pipeline.md`

## Folder-as-status pattern

| Folder | Bedeutung |
|---|---|
| `open/` | nicht gestartet |
| `in-progress/` | aktiv |
| `done/` | erledigt |
| `cancelled/` | dropped |

Status wechseln = File zwischen Foldern moven (`mv open/task.md in-progress/`).

## Lookup patterns

- **„Top 5 Tasks für Business X"** → `03-TASKS/open/` + sort by `priority` + `due`
- **„Was ist überfällig?"** → Bases-Query: `WHERE due < today AND status IN [open, in-progress]`
- **„Cross-business Übersicht"** → grep über 03-TASKS/open/ files
- **„Tasks pro Project"** → frontmatter filter `project: {slug}`

## Anti-patterns

- NIE Status in frontmatter UND folder location parallel pflegen. Folder ist canonical.
- NIE Tasks ohne `priority` oder `due` anlegen (sonst kein sort-key)
- NIE Body-Text ohne frontmatter. Frontmatter ist Pflicht.
