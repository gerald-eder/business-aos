---
type: folder-readme-template
scope: todos-subfolder
applies_to: 03-TODOS/ — Business AOS
---

## What's here

Operative TODOs, folder-as-status. Eine .md Datei pro TODO. Owner ist Pflicht (Wikilink auf PEOPLE-Stub). Merged WEEKLY-TODOS-Konzept rein über `source:` Frontmatter.

## Frontmatter spec

```yaml
---
type: todo
status: open | in-progress | done | cancelled    # implicit via folder location
owner: [[PEOPLE/Naveed/Naveed]]                  # MANDATORY — wikilink to PEOPLE stub
source: weekly-scorecard-meeting | daily-huddle | 1on1 | quarterly-sprint-plan | adhoc | gerald
week: 2026-W21                                    # ISO week tag (set by source meeting)
due: 2026-05-25                                   # YYYY-MM-DD, default = +7 days
priority: 1 | 2 | 3 | 4 | 5                      # 1 = highest
business: umsatzai | edervest | ...              # optional, default = personal
project: agentanna | second-brain-setup | ...    # optional
seat: head-of-sales | ceo | ...                  # optional, from teamaufstellung
blocked_by: [task-slug-1, task-slug-2]           # optional, list of dependencies
blocks: [task-slug-3]                            # optional, what this unlocks
tags: [setup, infra]                             # AI taggt automatisch
created: 2026-05-20
---
```

**Owner ist non-negotiable.** Skills die TODOs schreiben müssen `owner:` als Wikilink auf einen `PEOPLE/{name}/{name}.md` Stub setzen. Existiert der Stub nicht: auto-erstellen bevor TODO geschrieben wird.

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

- **„Top 5 Tasks für Business X"** → `03-TODOS/open/` + sort by `priority` + `due`
- **„Was ist überfällig?"** → Bases-Query: `WHERE due < today AND status IN [open, in-progress]`
- **„Cross-business Übersicht"** → grep über 03-TODOS/open/ files
- **„Tasks pro Project"** → frontmatter filter `project: {slug}`

## Anti-patterns

- NIE Status in frontmatter UND folder location parallel pflegen. Folder ist canonical.
- NIE Tasks ohne `priority` oder `due` anlegen (sonst kein sort-key)
- NIE Body-Text ohne frontmatter. Frontmatter ist Pflicht.
