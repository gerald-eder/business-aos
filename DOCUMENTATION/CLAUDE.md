---
type: folder-readme
scope: documentation
applies_to: DOCUMENTATION/ — Business AOS
---

## What's here

Firmen-Dokumentation. Was die Firma definiert (Identity), wie sie organisiert ist (Team), was sie weiß (Glossary, History), welche Templates sie nutzt.

NICHT hier: Wettbewerber/Markt (→ `../INTELLIGENCE/`), Skills/SOPs (→ `../PLAYBOOK LIBRARY/`), Value-Engines (→ `../VALUE ENGINE MAP/`).

Im EOS Minimal entspricht das der „Documentation" Page. Im scalable.co verteilt auf Who-We-Are + Wiki + Team.

## Files & Sub-Folder

```
DOCUMENTATION/
├── ueberblick.md           Who We Are: Firma, Branche, Operating Model, Legal, Mission
├── marke.md                Brand Story, Voice, Tone-Spectrum
├── strategie.md            Annual Strategy + OKRs
├── wunschkunde-icp.md      Ideal Customer Profile
├── tools.md                Tech-Stack + Vendors
├── richtlinien.md          Verbindliche Policies
├── vision-traction.md      EOS V/TO (10y + 3y + 1y)
├── annual-goals/           Annual Company Goals (cascade-source für 90-DAY GOALS)
├── team/                   Org-Struktur: aufstellung, teams, job-roles
├── glossary/               Firmen-Begriffe + Definitionen
├── history/                Wichtige Firmen-Events, Pivots, Milestones
└── templates/              Wiederverwendbare File-Templates
```

## Wann was

| Frage | File |
|---|---|
| "Wer sind wir?" | `ueberblick.md` |
| "Wie reden wir?" | `marke.md` |
| "Wer ist unser Kunde?" | `wunschkunde-icp.md` |
| "Wo wollen wir hin?" | `strategie.md` + `vision-traction.md` |
| "Was nutzen wir?" | `tools.md` |
| "Was sind unsere Regeln?" | `richtlinien.md` |
| "Wer macht was?" | `team/aufstellung.md` |
| "Wie heißt {term} bei uns?" | `glossary/{term}.md` |
| "Was geschah am {event}?" | `history/{event}.md` |
| "Wie sieht ein neuer {type} aus?" | `templates/{type}.md` |

## annual-goals/ Frontmatter

```yaml
---
type: annual-goal
horizon: annual
period: 2026
status: on-track | at-risk | off-track | achieved
owner: "[[../../PEOPLE/{name}]]"
key_results:
  - "KR1: ..."
linked_rocks:
  - "[[../../90-DAY GOALS/current/{slug}]]"
target_date: 2026-12-31
created: 2026-01-01
---
```

## Anti-Patterns

- KEINE Tasks hier. Tasks → `../03-TASKS/`
- KEINE Decisions hier. Decisions → `../DECISIONS/`
- KEIN duplicate Inhalt zwischen `strategie.md` und `vision-traction.md`. Strategie = aktuelle Periode, V/TO = langfristiges Framework.
- KEIN Profile von Personen hier. Personen → `../PEOPLE/{slug}.md`
