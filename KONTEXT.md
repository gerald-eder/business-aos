# KONTEXT — Workspace Scope and Permissions

Scope-gating manifest for this Business AOS workspace. Edit per operator / per team to control what AI agents may read or write.

## Identity

- **Workspace owner:** {fill during bootstrap}
- **Primary user role:** {ceo | sales | marketing | product | operations | finance-hr}
- **Setup mode:** {solo | team-cloud | team-enterprise}

## Scope — What AI may READ

By default: all folders in this workspace EXCEPT folders listed in "Restricted" below.

## Scope — What AI may WRITE

By default: all folders in this workspace EXCEPT:
- `LICENSE`, `VERSION`, `CHANGELOG.md`, `README.md`, `INSTALL.md` (template files)
- Any folder in "Restricted" below

## Restricted (per operator decision)

Add folder paths here that the current AI role should NOT touch. Examples:

```text
# Add restricted paths, one per line, relative to workspace root
# DECISIONS/                                  (read-only for non-CEO roles)
# PIPELINES/financing/                        (only finance role)
# PIPELINES/mergers-and-acquisitions/         (only CEO + legal)
# PEOPLE/                                     (read-only for marketing role, write-OK for sales/HR)
# DOCUMENTATION/team/job-roles/               (read-only for non-HR)
# SCOREBOARD/                                 (read-only for non-leadership)
# BIG5-MEETINGS/board-update/                 (only CEO + board)
```

## Role-based Defaults (suggestions)

| Role | Can write to |
|---|---|
| `ceo` | All folders |
| `sales` | `03-TASKS/`, `PEOPLE/`, `COMPANIES/`, `PIPELINES/kunden/`, `02-MEETING-NOTES/`, `HIGHLIGHTS/` |
| `marketing` | `CONTENT/`, `03-TASKS/`, `02-MEETING-NOTES/`, `COMPANIES/`, `HIGHLIGHTS/` |
| `product` | `04-PROJECTS/`, `03-TASKS/`, `05-ISSUE LIST/`, `DECISIONS/` |
| `operations` | `PLAYBOOK LIBRARY/sops/`, `PLAYBOOK LIBRARY/workflows/`, `03-TASKS/`, `SCOREBOARD/` |
| `finance-hr` | `PIPELINES/financing/`, `PIPELINES/talents/`, `DOCUMENTATION/team/`, `SCOREBOARD/` |

## Sibling Workspace Awareness

If a sibling folder `../Personal AI/` exists:
- READ access OK for operator identity context.
- WRITE access FORBIDDEN.

## Sync Layer

- **Provider:** {google-drive | onedrive | dropbox | none}
- **Local mount:** {auto-detected during bootstrap}
- **Cloud-Drive stub-detection:** run `.claude/skills/check-sync-status` periodically.
