---
type: folder-readme
scope: company-templates
applies_to: DOCUMENTATION/templates/ — Business AOS
---

## What's here

Wiederverwendbare Templates für neue Notes/Meetings/Decisions/Projects. Eine .md-Datei pro Template-Typ. Variablen via `{{PLACEHOLDER}}` Syntax.

## Empfohlene Templates

| File | Zweck |
|---|---|
| `task.md` | Frontmatter-Skelett für neue Task in `../../03-TODOS/open/` |
| `project.md` | Project-Page-Setup mit Milestones-Sektion |
| `meeting.md` | Meeting-Note mit Attendees + Agenda + Action-Items |
| `decision.md` | Decision Record (Options + Choice + Why + Reversibility) |
| `goal-annual.md` | Annual Goal mit Owner + KPI + Milestones |
| `goal-quarterly.md` | Quarterly Milestone (90-Day Goals) mit Sub-Tasks |
| `weekly-l10.md` | EOS Level-10 Meeting Agenda |
| `1-on-1.md` | 1-on-1 Note-Skelett |
| `competitor-profile.md` | Competitor-Research-Skelett |
| `swipe.md` | Swipe-Inspiration mit URL + Why-we-like-it |
| `sop.md` | SOP-Skelett mit Trigger + Steps + Failure-Modes |
| `playbook.md` | Workflow-Skelett |
| `customer-onboarding.md` | Customer-Onboarding Note (per-customer) |
| `content-piece.md` | Content-Piece (Channel-agnostic) |
| `scorecard-entry.md` | Weekly KPI-Entry |

## Template Format

```markdown
---
type: {{TYPE}}
status: {{STATUS}}
{{additional frontmatter}}
created: {{DATE}}
---

# {{TITLE}}

## {{SECTION_1}}

{{PROMPT_OR_EXAMPLE}}

## {{SECTION_2}}

...
```

## Wie Templates verwenden

- **Mit Templater (Obsidian-Plugin):** Templates auto-fillen via Tab-Trigger
- **Mit Claude Code:** „Lege Task an aus template" → Claude liest Template, fragt nach Variablen, schreibt File
- **Manuell:** `cp DOCUMENTATION/templates/task.md 03-TODOS/open/{slug}.md` + manuell ausfüllen

## Anti-Patterns

- KEIN Template ohne Frontmatter-Skelett. Frontmatter ist Pflicht in jeder Note.
- KEIN Doppel-Wartung zwischen DOCUMENTATION/templates/ und `_system/_templates/` im Vault. Templates leben im Repo, der Vault kann symlinken.
