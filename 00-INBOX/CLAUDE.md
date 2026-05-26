---
type: folder-readme
scope: inbox
applies_to: 00-INBOX/ — Business AOS
---

## What's here

Transient Capture-Layer. Alles was reinkommt aber noch nicht zugeordnet ist. Externe Tools (Openclaw, Voice-Capture, Email-Forward, Browser-Clipper) schreiben hier rein.

## Sub-Folder

| Folder | Contents |
|---|---|
| `_files/` | Binaries: PDFs, Screenshots, Fotos, XLS, DOCX, PPTX. Underscore-Prefix signalisiert System-Folder. |
| `voice/` | Voice-Memo Transkripte (Granola, Fireflies, Otter). Eine `.md` pro Memo. |
| `meetings/` | Rohe Meeting-Notes vor Triage. Nach Processing → `02-MEETING-NOTES/{date}-{slug}.md`. |
| `web/` | Web-Clippings, Article-Saves, Competitor-Inspiration. Markdown-Export von Reader-Apps. |
| (root) | Quick-Capture Markdown-Notes ohne klare Kategorie. |

Binaries die zu einer permanenten Note gehoeren: in `_attachments/` Sub-Folder der jeweiligen Note (z.B. `02-MEETING-NOTES/2026-05-24-acme-call/_attachments/deck.pdf`).

## Frontmatter spec

```yaml
---
type: inbox-item
captured_from: openclaw | voice | email | manual
captured_at: 2026-05-20T18:30:00Z
status: unprocessed | triaged | actioned
suggested_target: TODOS | DECISIONS | MEETING-NOTES | ...
tags: []
created: 2026-05-20
---
```

## Filename convention

`{YYYY-MM-DD}-{HHMM}-{slug}.md` für Timeline-Sort.

## Triage-Rule

INBOX hat eine Halbwertszeit. Items >7 Tage ohne Triage gelten als "lost".

Triage = Datei nach TODOS / DECISIONS / MEETING-NOTES / PROJECTS / NOTES verschieben.

## Anti-Patterns

- KEIN langfristiges Storage hier. INBOX ist transient.
- KEIN Self-Reply ("inbox bearbeiten" Tasks im INBOX). Triage = move out.
- KEIN Auto-Routing per AI ohne Operator-Review. Triage ist bewusste Klassifikation.
- KEIN paralleler `raw/` Folder. INBOX IST der Raw-Layer.
