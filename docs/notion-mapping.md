# Notion Company OS ↔ Business AOS Mapping

Diese Datei dokumentiert die 1:1-Korrespondenz zwischen Business AOS Folder-Struktur und etablierten Notion-Templates. Wer Business AOS in Notion nachbauen will (oder umgekehrt), nutzt diese Tabelle als Mapping-Referenz.

## Referenz-Templates

| Template | Quelle | Style |
|---|---|---|
| **scalable.co Company OS** | team-e.notion.site | Komplettes Company OS mit 4 Pipelines, Job Roles, Wiki |
| **EOS Minimal Template** | team-e.notion.site (Simo) | EOS-Pure: V/TO, Goals, Rocks, Scorecard, Issues, To-Dos, L10-Meetings, People, Documentation |
| **Thomas Frank Ultimate Brain** | thomasjfrank.com | Tasks, Notes, Projects, Goals, People — universal |

## Mapping: Business AOS Folder ↔ Notion DBs

### Daily Operations

| Business AOS | scalable Company OS | EOS Minimal |
|---|---|---|
| `00-INBOX/` | (Quick-Capture Page) | (n/a) |
| `01-NOTES/` | **„Notizen"** DB (Firmen Wiki) | (Documentation) |
| `02-MEETING-NOTES/` | **„Meetings"** + **„Calls & Meetings Log"** | (Documentation pages) |
| `03-TASKS/` | **„Tasks"** (private nav) | **„To-Dos"** DB ⭐ |
| `04-PROJECTS/` | **„Projekte"** DB ⭐ | (n/a) |
| `05-ISSUE LIST/` | **„Probleme"** DB ⭐ | **„Issues List"** DB ⭐ |

### Strategy + Cadence

| Business AOS | scalable | EOS Minimal |
|---|---|---|
| `WEEKLY-TODOS/{week}.md` | **„Weekly To-Dos"** DB ⭐ | (Weekly view of To-Dos) |
| `90-DAY GOALS/current/{slug}.md` | **„90-Tage Sprint"** DB ⭐ | **„Rocks"** DB ⭐ |
| `HIGHLIGHTS/{week}-{slug}.md` | **„Updates & Announcements"** | **„Headlines"** DB ⭐ |
| `BIG5-MEETINGS/weekly-l10/{date}.md` | **„Meetings"** DB (Department = L10) | **„Level-10 Meetings"** DB ⭐ |
| `BIG5-MEETINGS/quarterly-offsite/` | (Off-Site Page) | (Quarterly Page) |
| `BIG5-MEETINGS/annual-planning/` | (Annual Planning Page) | (Annual Planning) |
| `SCOREBOARD/{metric}.md` | **„Company KPI Scoreboard"** DB ⭐ | **„Scorecard"** DB ⭐ |
| `SCOREBOARD/_weekly/{week}-{metric}.md` | (Weekly Update) | **„Scorecard Weekly Tracker"** ⭐ |
| `DECISIONS/{date}-{slug}.md` | (kein direktes Equivalent) | (Documentation) |
| `DAILY-LOG/{date}.md` | (Daily Note) | (n/a) |

### Knowledge + Reference

| Business AOS | scalable | EOS Minimal |
|---|---|---|
| `DOCUMENTATION/ueberblick.md` | **„Who We Are"** Page ⭐ | (Documentation) |
| `DOCUMENTATION/marke.md` | (Brand Wiki) | (Documentation) |
| `DOCUMENTATION/strategie.md` | **„Strategy"** Page ⭐ | (V/TO Mission section) |
| `DOCUMENTATION/wunschkunde-icp.md` | (Marketing Wiki) | (Documentation) |
| `DOCUMENTATION/tools.md` | **„Tools & Anbieter Verzeichnis"** ⭐ | (Documentation) |
| `DOCUMENTATION/richtlinien.md` | **„Richtlinien"** Page ⭐ | (Documentation) |
| `DOCUMENTATION/vision-traction.md` | „Strategy" + „Company Goals" | **„Vision/Traction Organizer"** ⭐ |
| `DOCUMENTATION/annual-goals/{slug}.md` | **„Company Goals"** DB ⭐ | **„Goals"** DB ⭐ |
| `DOCUMENTATION/team/aufstellung.md` | **„Mannschafts Aufstellung"** ⭐ | (Accountability Chart) |
| `DOCUMENTATION/team/teams.md` | **„Teams"** ⭐ | (n/a) |
| `DOCUMENTATION/team/job-roles/` | **„Job Roles"** DB ⭐ | (n/a) |
| `DOCUMENTATION/glossary/` | (Knowledge Wiki) | (Documentation) |
| `DOCUMENTATION/history/` | (Knowledge Wiki) | (Documentation) |
| `DOCUMENTATION/templates/` | (per-DB Templates) | (Page templates) |
| `INTELLIGENCE/competitors/` | (Wiki) | (n/a) |
| `INTELLIGENCE/market/` | (Wiki) | (n/a) |
| `VALUE ENGINE MAP/{engine}.md` | **„Value Engines"** Page ⭐ | (n/a) |
| `PLAYBOOK LIBRARY/skills/` | (Wiki Frameworks) | (Documentation) |
| `PLAYBOOK LIBRARY/sops/` | **„Playbook Library"** ⭐ | (Documentation) |
| `PLAYBOOK LIBRARY/workflows/` | „Playbook Library" | (Documentation) |

### CRM

| Business AOS | scalable | EOS Minimal |
|---|---|---|
| `PEOPLE/{slug}.md` | **„Kontakte"** DB ⭐ + „Mitarbeiter Verzeichnis" | **„People"** DB ⭐ |
| `COMPANIES/{slug}.md` | **„Unternehmen"** DB ⭐ | (n/a, eigene DB nötig) |
| `PIPELINES/kunden/{slug}.md` | **„Kunden Pipeline"** DB ⭐ | (n/a) |
| `PIPELINES/talents/{slug}.md` | **„People Pipeline"** DB ⭐ (Recruiting) | (n/a) |
| `PIPELINES/financing/{slug}.md` | **„Financing Pipeline"** DB ⭐ | (n/a) |
| `PIPELINES/mergers-and-acquisitions/{slug}.md` | **„M&A Deal Pipeline"** DB ⭐ | (n/a) |

### Content

| Business AOS | scalable | EOS Minimal |
|---|---|---|
| `CONTENT/{channel}/` | **„Content Engine"** DB ⭐ (mit Channel-Property) | (n/a) |
| `CONTENT/internal-comms/{slug}.md` | **„Updates & Announcements"** ⭐ | (n/a) |
| `CONTENT/swipes/{slug}.md` | (Inspiration in Wiki) | (n/a) |
| `CONTENT/_media/` | (Asset Library / Files-DB) | (n/a) |

## Naming-Convention

| Convention | Beispiel | Begründung |
|---|---|---|
| `00-05` Prefix | `00-INBOX`, `03-TASKS` | Daily Operations Workflow-Reihenfolge sichtbar |
| UPPERCASE | `DECISIONS`, `PEOPLE` | Top-Level Operational + Knowledge Folders |
| lowercase | `docs/`, `.claude/` | System-Folders (nicht business-content) |
| Leerzeichen erlaubt | `05-ISSUE LIST`, `90-DAY GOALS`, `VALUE ENGINE MAP`, `PLAYBOOK LIBRARY` | Lesbarkeit > Shell-Quoting |
| kebab-case (Sub-Folder) | `90-DAY GOALS/current/`, `PIPELINES/mergers-and-acquisitions/` | Konsistenz |

## Bidirektionaler Sync — Konzept

Wer Business AOS UND Notion parallel betreibt, kann via Notion-API + Markdown-Sync-Tools eine Richtung als Single-Source definieren:

- **Repo-als-SSoT:** Markdown ist canonical, Notion mirrors via Sync-Tool (lese-optimiert für Stakeholder ohne Repo-Access)
- **Notion-als-SSoT:** Notion ist canonical, Markdown wird per Webhook gepullt (gut für Teams die in Notion arbeiten)

In Geralds Setup (Vault: AI OS, Execution: Notion Ultimate Brain + Content OS) wird die Trennung gemacht:
- **Notion = Execution-Layer:** Tasks, Projects, Goals, People, Content-Pieces leben in Notion
- **Vault = Knowledge-Layer:** Identity, Decisions, Meeting-Notes, Playbooks, Wiki leben im Vault

Diese Business AOS Vorlage ist neutral zwischen beiden Patterns. Wer alles in einem Repo halten will, nutzt es als All-in-One. Wer Notion als Execution-Layer hat, nutzt es als Stub-Repo mit `notion_id:`-Frontmatter pro Entity.

## Frontmatter für Notion-Sync

Wenn Vault-Files auf Notion-Pages verlinken sollen:

```yaml
---
notion_id: 2bca0184-d7dd-81f6-...
notion_db: ub-tasks | scalable-projekte | content-os-pieces | ...
notion_url: https://www.notion.so/...
notion_last_synced: 2026-05-20T17:00:00Z
---
```

Routing-Detail siehe AI OS Vault `_rules.md` §11 (notion-canonical-rules) und §21 (notion-linking-pattern).
