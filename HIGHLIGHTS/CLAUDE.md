---
type: folder-readme
scope: highlights
applies_to: HIGHLIGHTS/ — Business AOS
---

## What's here

Wins, Lessons, Customer-Wins, Team-Wins. Kurze positive Signale die wir bewusst sichtbar machen.

Im EOS entspricht das den „Headlines" (Customer-Headlines + Employee-Headlines) die jedes Level-10 Meeting eröffnen.

## Filename convention

`{YYYY-Www}-{slug}.md`, z.B.:
- `2026-W21-customer-hamacher-signed.md`
- `2026-W21-team-anna-promoted.md`

## Frontmatter spec

```yaml
---
type: highlight
highlight_type: customer-win | team-win | product-milestone | revenue-milestone | lesson
week: 2026-W21
related_goal: "[[../90-DAY GOALS/current/{slug}]]"   # optional
related_person: "[[../PEOPLE/{name}]]"               # optional
related_company: "[[../COMPANIES/{name}]]"           # optional
tags: [win, sales]
created: 2026-05-20
---
```

## Body Structure

Max 3-5 Sätze. Kurz, spezifisch, mit Datum + Person + Outcome.

```markdown
## What happened
{{Wer, was, wann}}

## Why this matters
{{Bedeutung für Firma}}

## Credits
- Driven by: [[../PEOPLE/{name}]]
- Supported by: [[../PEOPLE/{name}]]
```

## Lookup patterns

- **„Wins diese Woche"** → grep `week: current_ISO_week AND highlight_type LIKE '*-win'`
- **„Lessons this quarter"** → grep `highlight_type: lesson`
- **„Headlines für L10"** → letzte 7 Tage filter

## Anti-Patterns

- KEINE Lobhudelei ohne Substanz. Highlight muss messbar / sichtbar sein.
- KEINE negativen Items hier. Probleme → `../05-ISSUE LIST/open/`. Lessons sind OK (positive Framing).
- Maximal 1 Highlight pro Item-Type pro Woche. Wenn zu viele "Wins" → die wichtigsten 3 wählen.
