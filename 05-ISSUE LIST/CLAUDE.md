---
type: folder-readme-template
scope: issues-subfolder
applies_to: 05-ISSUE LIST/ — Business AOS
---

## What's here

Problems to resolve, folder-as-status. Issue vs Task: **Task = ich tue es, Issue = was zu lösen ist** (oft langlebiger, kann Tasks erzeugen).

## Frontmatter spec

```yaml
---
type: issue
status: open | in-progress | resolved | wontfix    # implicit via folder location
severity: critical | high | medium | low
business: umsatzai | edervest | ...                # optional
project: ...                                       # optional
discovered: 2026-05-20
resolved: 2026-06-01                               # filled when moving to resolved/
root_cause: brief description                      # filled when investigating
linked_tasks: [task-slug-1, task-slug-2]           # Tasks die das Issue lösen
tags: [bug, ui, infra, customer]
---
```

## Filename convention

`{slug}.md` in kebab-case. Beispiele:
- `vsl-page-doesnt-load-on-mobile.md`
- `granola-sync-fails-since-2026-05-15.md`
- `umsatzai-pricing-page-typo.md`

## Folder-as-status

| Folder | Bedeutung |
|---|---|
| `open/` | identifiziert, noch nicht angeschaut |
| `in-progress/` | aktiv investigated/fixed |
| `resolved/` | gelöst |
| `wontfix/` | bewusst nicht gelöst (mit Begründung im Body) |

## Issue vs Task

| Issue | Task |
|---|---|
| „VSL Page lädt nicht auf Mobile" | „Mobile-CSS fix für VSL Page schreiben" |
| Beschreibt **Problem** | Beschreibt **Action** |
| Kann mehrere Tasks erzeugen | Hat klaren Done-Zustand |
| Severity-driven | Priority-driven |

Wenn ein Issue klar 1:1 in einen Task übersetzt, kann es direkt als Task angelegt werden.

## Anti-patterns

- NIE Issues ohne `severity` (priorisierungs-blind)
- NIE Issues vergessen wenn linked_tasks abgeschlossen — Issue manually nach `resolved/` moven
- NIE Issue als Wunsch-Liste verwenden (das gehört in `ideas/` oder Notion-UB)
