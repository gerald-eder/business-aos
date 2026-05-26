---
type: folder-readme
scope: knowledge-wiki-synthesis
applies_to: 01-NOTES/ — Business AOS
---

## What's here

Thinking-Notes, Framework-Applications, Cross-Reading-Synthesis. Was die Firma „durchdacht hat" — Erkenntnisse aus Lesen, Reflektieren, Verknüpfen mehrerer Inputs.

Im Notion Company OS entspricht das der „Notizen" DB unter Firmen Wiki.

## Frontmatter spec

```yaml
---
type: synthesis-note
note_type: synthesis | thinking | research | framework-applied
status: active | archived
sources:
  - "Book: 100M Leads, Hormozi"
  - "Podcast: ..., {{guest}}"
  - "https://..."
related_project: "[[../../../04-PROJECTS/{slug}]]"     # optional
related_business_area: marketing | sales | product | ops | finance | hr
tags: [tag1, tag2]                                  # minimum 2 tags
created: 2026-05-20
---
```

## Filename convention

`{slug}.md` in kebab-case, descriptive title.

Beispiele:
- `pricing-experiment-q3-synthesis.md`
- `customer-feedback-pattern-analysis.md`
- `framework-jtbd-applied-to-umsatzai.md`
- `book-100m-leads-applied.md`

## note_type values

| Value | Bedeutung |
|---|---|
| `synthesis` | Verarbeitung von mehreren Inputs zu einer Erkenntnis |
| `thinking` | Strukturiertes Denken zu einem offenen Thema |
| `research` | Recherche-Outcome, mit Quellen |
| `framework-applied` | Externes Framework auf unsere Firma angewendet |

## Lookup patterns

- **„Synthesis-Notes zu Pricing"** → grep tag `#pricing`
- **„Aktive synthesis"** → `note_type: synthesis AND status: active`
- **„Notes pro Project"** → `related_project: [[../../../04-PROJECTS/{slug}]]`

## Sibling-Folders im Wiki

| Folder | Bedeutung |
|---|---|
| `../glossary/` | Begriffsdefinitionen, kein eigenes Denken |
| `../history/` | Was geschehen ist, rückblickend |
| `../competitors/` | Wettbewerber-Profile + Analysis |
| `../market/` | Markt-/Industry-Research |
| `synthesis/` (hier) | Eigene Erkenntnisse + Framework-Applications |

## Anti-Patterns

- KEINE Tasks hier. → `../../../03-TODOS/`
- KEINE Decisions hier. → `../../../DECISIONS/`
- KEINE Meeting-Notes hier. → `../../../02-MEETING-NOTES/`
- KEINE Synthesis ohne `sources:` Frontmatter. Wir wollen wissen woher die Insights kommen.
- Stale Notes älter 90 Tage ohne update → archivieren oder löschen
