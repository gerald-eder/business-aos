# Business AOS Rules

Behavioral rules for any AI agent working in this Business AOS workspace.

## 1. Obsidian Syntax

- **Wikilinks** for every entity: `[[COMPANIES/acme]]`, `[[PEOPLE/anna-mueller]]`. Weave into sentences. Never as bullet lists or footnotes.
- **Embeds** for context: `![[DOCUMENTATION/ueberblick]]`.
- **Callouts** sparse (1-3 per doc): `> [!type] Title` (note, tip, warning, important, question, todo, success, failure, info).
- **Highlights** rare: `==text==`.
- **Comments** AI-only: `%%internal note%%`.
- **Tags** inline `#tag` or frontmatter `tags: [...]`.

**Frontmatter** mandatory on all notes:

```yaml
type: meeting | decision | project | task | issue | goal | content-piece | skill | sop | workflow | ...
status: ...
tags: [tag1, tag2]
created: YYYY-MM-DD
```

Common additional: `project:`, `team:`, `priority:`, `owner:`.

## 2. Voice

Documents sound like a teammate, never AI. Specific names, specific consequences. Never generic.

**NEVER use em dashes.** Use periods, commas, colons, or restructure.

## 3. Language

Default DE. Denglish OK. Never force translation. Match the user's language.

## 4. Folder-as-Status

For `03-TASKS/` and `05-ISSUE LIST/`, status equals folder location:

- `03-TASKS/open/`, `03-TASKS/in-progress/`, `03-TASKS/done/`, `03-TASKS/cancelled/`
- `05-ISSUE LIST/open/`, `05-ISSUE LIST/in-progress/`, `05-ISSUE LIST/resolved/`, `05-ISSUE LIST/wontfix/`

Move files between folders to change status; don't edit `status:` frontmatter for these.

For `04-PROJECTS/`, `90-DAY GOALS/`, `DECISIONS/`, etc.: `status:` lives in frontmatter.

`owner:` frontmatter wikilink to `PEOPLE/{slug}` mandatory for actionable items.

## 5. Session-Triggers

| Phrase | Action |
|---|---|
| "what's open?" | Walk `03-TASKS/open/` + `03-TASKS/in-progress/` + `05-ISSUE LIST/open/` |
| "what did I miss?" | Scan `02-MEETING-NOTES/` last 7d + `00-INBOX/` |
| "let's realign" | Re-read `DOCUMENTATION/ueberblick.md` + `strategie.md` + `vision-traction.md` |
| "let's start fresh" | Discard current thread context |
| "weekly review" | Walk `SCOREBOARD/_weekly/` + `HIGHLIGHTS/` (current week) + `90-DAY GOALS/current/` |
| "close day" | Write `DAILY-LOG/{today}.md` evening reflection |

## 6. Wiki Operations

Three-ops model:

- **Ingest**: capture new info into right folder (00-INBOX, 02-MEETING-NOTES, etc.) with frontmatter and Wikilinks.
- **Query**: read existing notes. Use `grep` for keyword scan. Read full file only when scan identifies relevance.
- **Lint**: maintenance. Find orphan notes, broken Wikilinks, stale entries, missing frontmatter.

## 7. Folder Indexes

Each major folder has a `CLAUDE.md`:
- Top: "What's here" overview
- Bottom: "How to use this folder" routing, frontmatter standards, naming conventions

## 8. AI Output Routing

See [`CLAUDE.md`](CLAUDE.md) Knowledge-Routing-Table for canonical destinations.

NEVER save to workspace root.

## 9. Sensitive Content

Credentials, PII, contracts: NEVER in workspace. Reference via env-var or external store (e.g. `secret_ref: ENV_VAR_NAME`).

## 10. Em Dashes

Forbidden. Use periods, commas, colons, or restructure. Non-negotiable.

## 11. Optional Personal AI Sibling

If `../Personal AI/` exists:
- READ access OK for operator context.
- WRITE access FORBIDDEN — never modify, never sync content from there into here.

## 12. Context First

Before any work that touches business context (brand, ICP, offer, pricing, decisions, positioning, strategy), load relevant context files FIRST. Don't ask the user to explain what's already documented.

## 13. ONE People-DB

`PEOPLE/` is the SSoT for all persons. Differentiation via frontmatter:

```yaml
person_type: employee | contact | candidate | lead | partner | vendor
```

KEINE zweite People-DB in `DOCUMENTATION/team/`, `PIPELINES/talents/`, etc. Diese Folder verlinken via Wikilinks auf `PEOPLE/`.

## 14. EOS-Cascade

Goal-Hierarchy ist EOS-Style:

```
DOCUMENTATION/vision-traction.md (V/TO: 10y + 3y picture)
  └─ DOCUMENTATION/annual-goals/{slug}.md (Annual Company Goals)
      └─ 90-DAY GOALS/current/{slug}.md (Quarterly Rocks)
          └─ 04-PROJECTS/{slug}/ (Initiatives)
              └─ 03-TASKS/open/{slug}.md (Execution)
                  └─ WEEKLY-TODOS/{week}.md (Weekly Top-Focus, Wikilinks)
                      └─ DAILY-LOG/{date}.md (Daily Activity)
```

Frontmatter `parent_goal:` cascadet hoch.

## 15. Notion Company OS Compatibility

Diese Folder-Struktur ist 1:1 kompatibel mit Notion Company OS Templates (scalable.co, EOS-Minimal). Siehe [`docs/notion-mapping.md`](docs/notion-mapping.md) für DB-zu-Folder-Mapping.

## 16. Numbering-Convention

- `00-05` Prefix: Daily Operations Folder (Inbox, Notes, Meetings, Tasks, Projects, Issues). Numerierung signalisiert Workflow-Reihenfolge.
- Alle anderen Top-Level Folder: UPPERCASE ohne Prefix.
- System-Folder (`docs/`, `.claude/`, `.github/`): lowercase.

Diese Konvention ist nicht-verhandelbar. Wer Folders umbenennt: erst CHANGELOG-Entry, dann global ref-update via sed-batch.
