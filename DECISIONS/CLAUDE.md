---
type: folder-readme-template
scope: decisions-subfolder
applies_to: DECISIONS/ — Business AOS
---

## What's here

Decision Records. Was wurde entschieden, WANN, WARUM, was sind die Alternativen die verworfen wurden.

## Frontmatter spec

```yaml
---
type: decision
status: decided | revisited | reversed
decided_at: 2026-05-20
revisited_at: 2026-06-15                           # optional
business: umsatzai | edervest | ...                # optional
project: ...                                       # optional
owner: gerald
stakeholders: [[10-PEOPLE/Naveed/Naveed]]          # optional, who else involved
linked_meetings: [[02-MEETING-NOTES/2026-05-20-pricing-call]]   # optional
reversibility: reversible | irreversible
tags: [pricing, strategy, hire]
---
```

## Filename convention

`{YYYY-MM-DD}-{slug}.md`. Beispiele:
- `2026-05-20-folder-numbering-removal.md`
- `2026-05-17-skalierer-pricing-270eur.md`
- `2026-06-15-hire-vs-agency-content.md`

## Body-Struktur

```markdown
## Decision
One-sentence what was decided.

## Why
Context, motivation, constraints.

## Alternatives considered
- Option A: rejected because ...
- Option B: rejected because ...

## Risks
What could go wrong.

## Rollback
If reversible: how to revert.

## Follow-ups
Tasks/Projects this decision triggers.
```

## Reversibility-Rule

Per `context/me.md`:
- **Reversible**: decide fast, document only if pattern emerges
- **Irreversible / high-stake**: pflicht-Decision-Record mit Options + Risks

## Lookup patterns

- **„Warum haben wir X gemacht?"** → grep DECISIONS/ for keyword
- **„Decisions zu Business Y"** → frontmatter filter `business: y`
- **„Recent decisions"** → sort by `decided_at` desc, top 10

## Anti-patterns

- NIE Decision ohne `Why`-Section (verliert Wert nach 6 Monaten)
- NIE Decision retroactiv ändern — neuen Record mit `status: revisited` anlegen, link zum Original
- NIE Tasks als Decisions tracken (gehören in 03-TASKS/)
