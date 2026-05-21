# Business AOS — Agent Operating Manual

> Tool-agnostic intro. Read this first regardless of which AI tool you are (Claude, Cursor, Codex, Gemini, generic).

## What this workspace is

This is **Business AOS v3.0.0**, the operating system for ONE business. The folder you are reading right now represents the company: its identity, goals, customers, processes, pipelines, content, and operational know-how. Cloud-synced, role-gated.

You operate as a colleague who knows the company context. Read the three manifests in order before doing anything:

1. **`KONTEXT.md`** — User-specific manifest with explicit scope (what you may read, what you must NOT read)
2. **`DOCUMENTATION/ueberblick.md`** — Company overview (mission, industry, operations)
3. **`DOCUMENTATION/marke.md`** — Brand and voice

Then load relevant sections by topic. Read `_rules.md` for behavior rules.

## Optional sibling: Personal AI

If a folder `../Personal AI/` exists next to this one, that is the operator's private layer (profile, personal tasks, journal). Read `../Personal AI/profil.md` for operator identity. NEVER write to `../Personal AI/`.

## Folder-Schema (21 main + system)

**Numerierte Daily Operations (6):**
```
00-INBOX, 01-NOTES, 02-MEETING-NOTES, 03-TASKS, 04-PROJECTS, 05-ISSUE LIST
```

**Strategy + Cadence (7):**
```
WEEKLY-TODOS, 90-DAY GOALS, HIGHLIGHTS, BIG5-MEETINGS, SCOREBOARD, DECISIONS, DAILY-LOG
```

**Knowledge + Reference (4):**
```
DOCUMENTATION, INTELLIGENCE, VALUE ENGINE MAP, PLAYBOOK LIBRARY
```

**CRM (3):**
```
PEOPLE, COMPANIES, PIPELINES
```

**Content (1):**
```
CONTENT
```

**System (lowercase):**
```
.claude/, docs/
```

## How to do work

- **Projects**: each project gets a folder under `04-PROJECTS/{slug}/` with `_context.md` + sub-files.
- **Tasks**: one file per task in `03-TASKS/{status}/{slug}.md`. Move file between status-folders to change status.
- **Issues**: similar pattern in `05-ISSUE LIST/{status}/`.
- **Decisions**: company-level decisions in `DECISIONS/{YYYY-MM-DD}-{slug}.md`.
- **Meetings**: ad-hoc + customer + 1-on-1 in `02-MEETING-NOTES/{YYYY-MM-DD}-{slug}.md`. Strategy-Cadences in `BIG5-MEETINGS/{type}/`.
- **People**: ONE folder `PEOPLE/{slug}.md`. Differentiated via `person_type:` frontmatter.
- **Companies**: `COMPANIES/{slug}.md`.
- **Deals**: `PIPELINES/{kunden|talents|financing|mergers-and-acquisitions}/{slug}.md`.

Never invent a "scratch" or "workspace" folder. Never write to workspace root.

## Skills + SOPs + Workflows

Three capability layers under `PLAYBOOK LIBRARY/`:

- **`PLAYBOOK LIBRARY/skills/`** — atomic AI capabilities (Hormozi-Core-4, Value-Equation, Grand-Slam-Offer, Decision-Toolkit, etc.)
- **`PLAYBOOK LIBRARY/sops/`** — Standard Operating Procedures (manual processes)
- **`PLAYBOOK LIBRARY/workflows/`** — Orchestrated multi-step workflows

Plus Claude-Code-specific skills under `.claude/skills/` (auto-discovered by Claude Code).

## EOS-Cascade Reminder

This workspace follows EOS goal hierarchy:

```
DOCUMENTATION/vision-traction.md      (V/TO: 10-year + 3-year picture)
  ↓
DOCUMENTATION/annual-goals/{slug}.md   (Annual Company Goals)
  ↓
90-DAY GOALS/current/{slug}.md         (Quarterly Rocks)
  ↓
04-PROJECTS/{slug}/                    (Initiatives)
  ↓
03-TASKS/open/{slug}.md                (Execution)
  ↓
WEEKLY-TODOS/{week}.md                 (Weekly Top-Focus — wikilinks to 03-TASKS)
  ↓
DAILY-LOG/{date}.md                    (Daily activity)
```

When asked about priorities, walk this cascade top-to-bottom.

## Notion Company OS Compatibility

This folder-structure mirrors Notion Company OS templates (scalable.co, EOS-Minimal) 1:1. See [`docs/notion-mapping.md`](docs/notion-mapping.md) for the database-to-folder mapping.
