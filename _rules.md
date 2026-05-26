# Business AOS Rules

Behavioral rules for any AI agent working in this Business AOS workspace.

## 1. Obsidian Syntax

- **Wikilinks** for every entity: `[[COMPANIES/acme]]`, `[[PEOPLE/anna-mueller]]`. Weave into sentences. Never as bullet lists or footnotes.
- **Embeds** for context: `![[DOCUMENTATION/ueberblick]]`.
- **Callouts** sparse (1-3 per doc): `> [!type] Title` (note, tip, warning, important, question, todo, success, failure, info).
- **Highlights** rare: `==text==`.
- **Comments** AI-only: `%%internal note%%`.
- **Tags** inline `#tag` or frontmatter `tags: [...]`.

## 1a. Universal Frontmatter Convention (v4.1)

Single Source of Truth: `_system/_templates/frontmatter.md`. Property-Type-Mapping in `.obsidian/types.json`.

**Core 9 Properties** (universell, in jeder Note):

```yaml
note-type:    # discriminator, siehe Wertebereich unten
status:       # draft | active | done | archived
business:     # leer wenn personal
area:         # leer wenn business
tags: []
topics: []          # multitext, Konzept-Refs
projects: []        # multitext, Wikilinks zu 04-PROJECTS/ oder Notion-URLs
processed: false    # nur bei Inbox-Items + Web-Clippings
note-to-ai: ""      # Freitext fuer KI-Triage
```

**`note-type` Wertebereich (controlled vocabulary):**

```
# Operations
meeting | task | issue | sop | playbook | decision | synthesis | review

# AOS-Cadence (per Skill)
vision-doc | 90day-ziel | scoreboard-week | scoreboard-metrics | aufstellung |
weekly-scorecard-meeting | 1on1 | annual-review | quarterly-sprint-plan | kickoff |
org-checkup | aufgaben-audit | klarheitspause | markt-kalender-event |
people-review | thema | aufgabe | prozess | weekly-todos | scoreboard-entry

# Entities + Content
person | company | content-piece | content-source | web-clip

# Inbox
inbox-item
```

**`business` Wertebereich** (per Customer konfigurierbar; Default-Liste in `DOCUMENTATION/ueberblick.md`):

```
umsatzai | skalierer | dealmakingclub | geraldeder | edervest | techtable | cleverclemens | finanzinger
```

**`area` Wertebereich** (nur Personal-AOS):

```
health | family | finance | learning | leisure | network | environment | spirituality
```

**`status` Wertebereich** (folder-as-status Skills ausgenommen):

```
draft | active | done | archived | paused | cancelled
```

**Type-spezifische Properties** (optional pro `note-type`, siehe `_system/_templates/frontmatter.md`):

| note-type | Pflicht-Extras |
|---|---|
| meeting | `attendees`, `date`, `meeting-type` |
| decision | `decided`, `decision-owner`, `reversibility` |
| task / aufgabe | `owner`, `due`, `priority`, `source` |
| issue / thema | `priority` (1-5), `category`, `ids_stage` |
| 90day-ziel | `id`, `owner`, `quarter`, `due` |
| scoreboard-week | `week` (YYYY-WNN) |
| 1on1 | `person`, `manager`, `quarter`, `date` |
| web-clip | `clipping-type`, `source`, `date` |
| person | `person_type`, `seat` |

**Migration v4.0 → v4.1:** Skills nutzen jetzt `note-type:` statt `type:`. Beim ersten Read alter Notes: beide Felder akzeptieren, beim Write `note-type:` setzen.

## 2. Voice

Documents sound like a teammate, never AI. Specific names, specific consequences. Never generic.

**NEVER use em dashes.** Use periods, commas, colons, or restructure.

## 3. Language

Default DE. Denglish OK. Never force translation. Match the user's language.

## 4. Folder-as-Status

For `03-TODOS/` and `05-ISSUES/`, status equals folder location:

- `03-TODOS/open/`, `03-TODOS/in-progress/`, `03-TODOS/done/`, `03-TODOS/cancelled/`
- `05-ISSUES/open/`, `05-ISSUES/in-progress/`, `05-ISSUES/resolved/`, `05-ISSUES/wontfix/`

Move files between folders to change status; don't edit `status:` frontmatter for these.

For `04-PROJECTS/`, `90-DAY-GOALS/`, `DECISIONS/`, etc.: `status:` lives in frontmatter.

`owner:` frontmatter wikilink to `PEOPLE/{slug}` mandatory for actionable items.

## 5. Session-Triggers

| Phrase | Action |
|---|---|
| "what's open?" | Walk `03-TODOS/open/` + `03-TODOS/in-progress/` + `05-ISSUES/open/` |
| "what did I miss?" | Scan `02-MEETING-NOTES/` last 7d + `00-INBOX/` |
| "let's realign" | Re-read `DOCUMENTATION/ueberblick.md` + `strategie.md` + `vision-traction.md` |
| "let's start fresh" | Discard current thread context |
| "weekly review" | Walk `SCORECARD/_weekly/` + `HIGHLIGHTS/` (current week) + `90-DAY-GOALS/current/` |
| "close day" | Write `DAILY-LOG/{today}.md` evening reflection |

## 6. Wiki Operations

Three-ops model:

- **Ingest**: capture new info into right folder (INBOX, MEETING-NOTES, etc.) with frontmatter and Wikilinks.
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
      └─ 90-DAY-GOALS/current/{slug}.md (Quarterly 90-Day Goals)
          └─ 04-PROJECTS/{slug}/ (Initiatives)
              └─ 03-TODOS/open/{slug}.md (Execution)
                  └─ 03-TODOS/{week}.md (Weekly Top-Focus, Wikilinks)
                      └─ DAILY-LOG/{date}.md (Daily Activity)
```

Frontmatter `parent_goal:` cascadet hoch.

## 15. Notion Company OS Compatibility

Diese Folder-Struktur ist 1:1 kompatibel mit Notion Company OS Templates (scalable.co, EOS-Minimal). Siehe [`docs/notion-mapping.md`](docs/notion-mapping.md) für DB-zu-Folder-Mapping.

## 16. Numbering-Convention

Daily Operations Folder haben `NN-` Prefix, signalisiert Workflow-Reihenfolge von Capture bis Resolution:

- `00-INBOX/` Transient Capture
- `01-NOTES/` Synthesis, Thinking
- `02-MEETING-NOTES/` Meetings (alle Typen)
- `03-TODOS/` Tasks (folder-as-status)
- `04-PROJECTS/` Initiatives mit Endpunkt
- `05-ISSUES/` Problems (folder-as-status)

Alle anderen Top-Level Folder: UPPERCASE ohne Prefix (90-DAY-GOALS, HIGHLIGHTS, TEAM-MEETINGS, SCORECARD, DECISIONS, DAILY-LOG, DOCUMENTATION, INTELLIGENCE, VALUE-ENGINE, PLAYBOOKS, PEOPLE, COMPANIES, PIPELINES, CONTENT).

System-Folder (`docs/`, `.claude/`, `.github/`): lowercase. Manifest-Files (`_rules.md`, `_scope.md`, `_system/`): underscore-prefix.

Diese Konvention ist nicht-verhandelbar. Wer Folders umbenennt: erst CHANGELOG-Entry, dann global ref-update via sed/perl-batch.
