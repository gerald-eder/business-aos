---
type: folder-readme
scope: company-team
applies_to: DOCUMENTATION/team/ — Business AOS
---

## What's here

Org-Layer: wer arbeitet hier mit welcher Verantwortung. NICHT People-Profile (die leben in `../../PEOPLE/`), sondern die Struktur die diese Personen einnehmen.

Im Notion Company OS entspricht das der Spalte „Team": Mannschafts Aufstellung + Mitarbeiter Verzeichnis + Teams + Job Roles.

## Files

| File | Inhalt |
|---|---|
| `aufstellung.md` | EOS Accountability Chart (Visionary, Integrator, Team-Leads) |
| `teams.md` | Teams-Übersicht (Sales, Marketing, Product, Operations, Finance) |
| `job-roles/` | Detail-Job-Definitions (eine Datei pro Rolle) |

## Job-Role Frontmatter spec

```yaml
---
type: job-role
role_name: "Sales Development Representative"
team: sales
reports_to: "[[../aufstellung#Sales-Lead]]"
core_responsibilities:
  - "..."
required_skills: [outbound-sales, crm-management, ...]
person_in_role: "[[../../../PEOPLE/{name}]]"   # leer wenn Open Seat
status: filled | open
created: 2026-05-20
---
```

## Anti-Patterns

- KEINE People-Profile hier. Profile leben in `../../PEOPLE/` mit `person_type: employee`
- KEINE Hierarchie-Org-Chart. EOS Accountability ist Rollen-basiert, nicht Manager-basiert
- KEINE doppelten Definitionen zwischen aufstellung.md und teams.md — eine Sicht pro File
