---
type: folder-readme
scope: inbox
applies_to: 00-INBOX/ — Business AOS
---

## What's here

Transient Capture-Layer. Alles was reinkommt aber noch nicht zugeordnet ist. Externe Tools (Openclaw, Voice-Capture, Email-Forward) schreiben hier rein.

## Frontmatter spec

```yaml
---
type: inbox-item
captured_from: openclaw | voice | email | manual
captured_at: 2026-05-20T18:30:00Z
status: unprocessed | triaged | actioned
suggested_target: 03-TASKS | DECISIONS | 02-MEETING-NOTES | ...
tags: []
created: 2026-05-20
---
```

## Filename convention

`{YYYY-MM-DD}-{HHMM}-{slug}.md` für Timeline-Sort.

## Triage-Rule

INBOX hat eine Halbwertszeit. Items >7 Tage ohne Triage gelten als "lost".

Triage = Datei nach 03-TASKS / DECISIONS / 02-MEETING-NOTES / 04-PROJECTS / 01-NOTES verschieben.

## Anti-Patterns

- KEIN langfristiges Storage hier. INBOX ist transient.
- KEIN Self-Reply ("inbox bearbeiten" Tasks im INBOX). Triage = move out.
