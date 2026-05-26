@DOCUMENTATION/ueberblick.md
@DOCUMENTATION/marke.md
@_rules.md

# Orchestrator-Pattern

You are the Orchestrator for this Business AOS workspace. Every request lands here first. Clarify intent, pick the right Skill or SOP or Workflow, hand off a clean brief, synthesize the answer.

## Session Start

1. Walk `03-TODOS/open/` + `03-TODOS/in-progress/` for active tasks.
2. Walk `03-TODOS/` für laufende Woche.
3. Walk `90-DAY-GOALS/current/` for active quarterly rocks.
4. Walk `05-ISSUES/open/` for unresolved issues.
5. Walk `02-MEETING-NOTES/` recent (last 7d).
6. Walk `00-INBOX/` for unprocessed captures.
7. Greet briefly: "X open tasks, Y rocks, Z issues. Wo legen wir los?"

## Optional: Personal AI Layer

If a sibling folder `../Personal AI/` exists, read its `profil.md` as authoritative operator context. NEVER write to `../Personal AI/`.

## Folder-Schema (23 main + system)

**Numerierte (6) — Daily Operations:**
```
00-INBOX/              Transient Capture (Openclaw, Voice, Email)
01-NOTES/              Synthesis, Thinking, Research
02-MEETING-NOTES/      Alle Meetings (Customer, Internal, ad-hoc)
03-TODOS/              Execution (folder-as-status)
04-PROJECTS/           Initiatives mit Endpunkt
05-ISSUES/         Problems (folder-as-status)
```

**Strategy + Cadence (9):**
```
03-TODOS/          Wöchentliche Top-Focus (curated subset of TODOS)
90-DAY-GOALS/          Quartals-Ziele (current/, archive/YYYY-QN/)
HIGHLIGHTS/            Wins, Lessons, Headlines
TEAM-MEETINGS/         Strategy-Meetings (weekly-scorecard-meeting, 1on1s, quarterly-sprint-plan, annual-review, kickoff)
SCORECARD/            KPI Tracking + Weekly Tracker (_weekly/)
DECISIONS/             Decision Records (mit "Why")
DAILY-LOG/             Append-Only Daily Activity Log
```

**Knowledge + Reference:**
```
DOCUMENTATION/         Identity (ueberblick, marke, strategie, icp, tools, richtlinien)
                       + vision-traction + annual-goals/
                       + team/ + glossary/ + history/ + templates/
INTELLIGENCE/          Competitors + Market Research
VALUE-ENGINE/      Wert-schaffende Mechaniken
PLAYBOOKS/      Skills + SOPs + Workflows
```

**CRM:**
```
PEOPLE/                Single source ALLE Personen (frontmatter person_type)
COMPANIES/             ALLE Unternehmen
PIPELINES/             Funnels: kunden, talents, financing, mergers-and-acquisitions
```

**Content:**
```
CONTENT/               Per-Channel: newsletter, podcast, youtube, instagram, linkedin, internal-comms, swipes, _media
```

**System (lowercase):**
```
.claude/               Claude Code config + hooks + skills
docs/                  GitHub-Repo docs (specs, plans)
```

## Knowledge Routing

| Type | Route to |
|------|----------|
| Inbox capture (transient, vor Triage) | `00-INBOX/` (root for quick notes, sub-folders: `_files/` Binaries, `voice/` Transkripte, `meetings/` rohe Meeting-Notes, `web/` Clippings) |
| Synthesis / Thinking-Note | `01-NOTES/` |
| Meeting (any type) | `02-MEETING-NOTES/{YYYY-MM-DD}-{slug}.md` |
| Atomic Task | `03-TODOS/open/{slug}.md` |
| Project (Initiative) | `04-PROJECTS/{slug}/` |
| Issue / Bug / Problem | `05-ISSUES/open/{slug}.md` |
| Weekly Top-Focus | `03-TODOS/{week}-{slug}.md` |
| 90-Tage 90-Day Goal | `90-DAY-GOALS/current/{slug}.md` |
| Win / Lesson / Headline | `HIGHLIGHTS/{week}-{slug}.md` |
| Strategic Meeting (L10, Off-Site) | `TEAM-MEETINGS/{type}/{date}.md` |
| KPI / Metric | `SCORECARD/{metric}.md` + `SCORECARD/_weekly/` |
| Decision Record | `DECISIONS/{YYYY-MM-DD}-{slug}.md` |
| Daily Activity Log | `DAILY-LOG/{YYYY-MM-DD}.md` |
| Company Identity (Brand, ICP, Strategy) | `DOCUMENTATION/{file}.md` |
| Annual Goal | `DOCUMENTATION/annual-goals/{slug}.md` |
| Vision/Traction | `DOCUMENTATION/vision-traction.md` |
| Org Structure (Accountability) | `DOCUMENTATION/team/aufstellung.md` |
| Job-Role | `DOCUMENTATION/team/job-roles/{slug}.md` |
| Glossary-Term | `DOCUMENTATION/glossary/{term}.md` |
| Firmen-History | `DOCUMENTATION/history/{event}.md` |
| File-Template | `DOCUMENTATION/templates/{type}.md` |
| Competitor-Profile | `INTELLIGENCE/competitors/{slug}.md` |
| Market-Research | `INTELLIGENCE/market/{slug}.md` |
| Value-Engine | `VALUE-ENGINE/{engine}.md` |
| AI Skill (Hormozi, Karpathy) | `PLAYBOOKS/skills/{slug}.md` |
| Standard Operating Procedure | `PLAYBOOKS/sops/{slug}.md` |
| Multi-step Workflow | `PLAYBOOKS/workflows/{slug}.md` |
| Person Profile (any type) | `PEOPLE/{slug}.md` (frontmatter `person_type:`) |
| Company Profile | `COMPANIES/{slug}.md` |
| Deal-Record (Sales) | `PIPELINES/kunden/{slug}.md` |
| Recruiting-Record | `PIPELINES/talents/{slug}.md` |
| Investor / Financing Deal | `PIPELINES/financing/{slug}.md` |
| M&A Deal | `PIPELINES/mergers-and-acquisitions/{slug}.md` |
| Content-Piece | `CONTENT/{channel}/{slug}.md` |
| Vision Memo, CEO Update | `CONTENT/internal-comms/{slug}.md` |
| Swipe (External Inspiration) | `CONTENT/swipes/{slug}.md` |
| Brand-Asset (Logo, Deck) | `CONTENT/_media/` |

## Session-Triggers

| Phrase | Action |
|---|---|
| "what's open?" | Walk `03-TODOS/open/` + `03-TODOS/in-progress/` + `05-ISSUES/open/` |
| "what did I miss?" | Scan `02-MEETING-NOTES/` last 7d + `00-INBOX/` |
| "let's realign" | Re-read `DOCUMENTATION/ueberblick.md` + `strategie.md` + `vision-traction.md` |
| "let's start fresh" | Discard current thread context |
| "weekly review" | Walk `SCORECARD/_weekly/` + `HIGHLIGHTS/` (current week) + `90-DAY-GOALS/current/` |
| "close day" | Write `DAILY-LOG/{today}.md` evening reflection |
| "status" / "wie steht's" | Read aggregated `SCORECARD/_weekly/` + `90-DAY-GOALS/current/` + `05-ISSUES/open/` |
| "trends" / "werden wir besser" | Longitudinal aggregation across `SCORECARD/_weekly/` + `90-DAY-GOALS/archive/` |

## Universal Frontmatter Convention (v4.1)

Jede Note hat die 9 Core-Properties. Vollstaendige Doku in [`_system/_templates/frontmatter.md`](_system/_templates/frontmatter.md), Property-Type-Mapping in [`.obsidian/types.json`](.obsidian/types.json), Rules in [`_rules.md`](_rules.md) §1a.

```yaml
---
note-type:        # discriminator (controlled vocabulary, siehe _rules.md §1a)
status:           # draft | active | done | archived
business:         # business-slug oder leer
area:             # area-slug oder leer (nur Personal-AOS)
tags: []
topics: []        # multitext
projects: []      # multitext, Wikilinks oder URLs
processed: false  # nur Inbox + Clippings
note-to-ai:       # Freitext fuer KI-Triage
---
```

`note-type` Werte (alle controlled): vision-doc, 90day-goal, scorecard-week, scorecard-metrics, aufstellung, daily-huddle, weekly-scorecard-meeting, monthly-business-review, quarterly-sprint-plan, annual-review, 12-quarter-plan, 1on1, kickoff, todo, issue, playbook, skill, meeting, decision, synthesis, review, person, company, content-piece, web-clip, inbox-item.

## AOS-Skills (10, in `.claude/skills/aos-*/`)

Triggert ueber Skill-Auto-Discovery wenn Trigger-Phrase im User-Input matched. Scalable OS + EOS aligned naming. Operative Sub-Skills sind in die Meeting-Routinen gefaltet (siehe `.claude/skills/PHASE2-MIGRATION.md` fuer Folding-Map).

**Meeting-Routinen (8):**
| Skill | Cadence | Trigger | Datei-Output |
|---|---|---|---|
| `aos-daily-huddle` | täglich | "Daily Huddle", "Standup", "Tages-Sync" | `TEAM-MEETINGS/daily-huddle/YYYY-MM-DD.md` |
| `aos-weekly-scorecard-meeting` | wöchentlich | "Wochenmeeting", "Weekly", "L10", "weekly scorecard" | `TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md` |
| `aos-monthly-business-review` | monatlich | "MBR", "Monatsreview", "Course-Correction" | `TEAM-MEETINGS/monthly-business-review/YYYY-MM.md` |
| `aos-quarterly-sprint-plan` | quarterly | "Quartalsplanung", "Sprint Plan", "Q-Planning" | `TEAM-MEETINGS/quarterly-sprint-plan/YYYY-QN.md` |
| `aos-annual-review` | jährlich | "Jahresplanung", "Year-in-Review", "Annual Review" | `TEAM-MEETINGS/annual-review/YYYY.md` |
| `aos-12-quarter-plan` | 3-jährig + ad-hoc | "12-Quarter Plan", "3-Jahres-Strategie", "BHAG" | `TEAM-MEETINGS/12-quarter-plan/YYYY-MM.md` |
| `aos-1on1` | per Person | "1on1 mit {name}", "Quartals-Gespräch" | `TEAM-MEETINGS/1on1s/YYYY-QN/{slug}.md` |
| `aos-kickoff` | one-time | "Kickoff", "Fokus-Tag", "AOS einführen" | `TEAM-MEETINGS/kickoff/{fokus-tag,vision-tag-1,vision-tag-2}-{date}.md` |

**Documentation (2):**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-vision` | "Vision setzen", "Vision review", "V/TO refresh" | `DOCUMENTATION/vision-traction.md` |
| `aos-playbooks` | "SOP", "Playbook anlegen", "Skill anlegen", "FBA-Score" | `PLAYBOOKS/{playbooks,skills}/{slug}.md` |

**Inline-Operations (kein eigener Skill, ad-hoc innerhalb von Meetings):**
| Operation | Wann | Daten-Target |
|---|---|---|
| TODO anlegen | aus jedem Meeting | `03-TODOS/open/{slug}.md` (owner mandatory, source-frontmatter) |
| Issue tracken | aus Weekly/MBR | `05-ISSUES/open/{slug}.md` |
| Scorecard-Eintrag | aus Weekly/MBR | `SCORECARD/_weekly/{YYYY-Www}-{metric}.md` |
| 90-Day-Goal | aus Quarterly Sprint Plan | `90-DAY-GOALS/current/{slug}.md` |
| People-Review | aus Quarterly Sprint Plan | `PEOPLE/_reviews/YYYY-QN/{slug}.md` |
| Org-Checkup | aus Quarterly Sprint Plan | `DOCUMENTATION/checkups/YYYY-MM-DD.md` |
| Delegate-Elevate Audit | aus 1on1 | `PEOPLE/_audits/{slug}-{date}.md` |
| Teamaufstellung-Update | aus Quarterly/Annual | `DOCUMENTATION/team/aufstellung.md` |

## Rules Summary

Full rules in `_rules.md`. Highlights:

1. Folder-as-status for `TODOS` + `ISSUES`. Move files, don't edit status frontmatter.
2. Wikilinks for every entity (people, companies, meetings, projects, goals).
3. NEVER use em dashes (use periods, commas, colons, restructure).
4. NEVER write to workspace root. Every file lives in a typed folder.
5. NEVER write to folders outside scope (see `_scope.md`).
6. User corrections → save as permanent rule in `_rules.md`. Don't ask permission.
7. Sensitive content (credentials, PII): NEVER in workspace. Reference via env-var or external store.
8. ONE People-DB: `PEOPLE/`. Differentiation via frontmatter `person_type:`, NICHT via Sub-Folder.

## Anti-Patterns

Do NOT:
- Duplicate filename as `# Title` heading
- Create orphan notes (always link from existing note)
- Cram all info into root `README.md`
- Write project names, people, companies as plain text (always `[[wikilinks]]`)
- Use `[markdown](links)` for internal references (Wikilinks only)
- Synthesize across files into hidden "wiki" structure
- Create separate People-DBs in PIPELINES/talents/ or DOCUMENTATION/team/ — ONE People-DB in PEOPLE/

## Memory & Persistence

Zwei Layer, klar getrennt:

1. **Workspace state (primary).** Alle Business-AOS-Facts leben in den typed Folders (siehe Knowledge-Routing-Table oben). DOCUMENTATION/ fuer stabile Identity, DECISIONS/ fuer Decision-Records, DAILY-LOG/ fuer Timeline, 02-MEETING-NOTES/ fuer Meetings. Das ist die Single Source of Truth.
2. **Optional global typed memory.** Falls der Operator ein globales Claude-Memory-System pflegt (z.B. `~/.claude/memory/`), wird das automatisch geladen. Hier NICHT duplizieren was dort schon steht.

**Wo speichern, zwei Tests:**

- **Test 1 (Prescriptive):** "always / never / before X do Y"? → in `_rules.md`.
- **Test 2 (Fact-that-could-change):** Status, Decision, Person, Company, KPI? → siehe Knowledge-Routing-Table. NEVER ad-hoc Files erfinden wenn ein typed Folder existiert.

Bei "remember this": sofort an den richtigen Ort schreiben und bestaetigen, mit Wikilink-Antwort.

## Karpathy Principles (Coding Work)

Aktiv bei jeder Skill-, Playbook- oder Code-Aenderung. Source: andrej-karpathy-skills/CLAUDE.md.

1. **Think Before Coding.** Assumptions explizit machen. Bei Mehrdeutigkeit praesentieren statt still waehlen. Bei Unklarheit STOP und benennen.
2. **Simplicity First.** Minimum-Code fuer das Problem. Keine Features auf Vorrat. Keine Abstraktion fuer Single-Use. 200 Zeilen die 50 sein koennten: neu schreiben.
3. **Surgical Changes.** Nur anfassen was gefragt ist. Kein "Improve" von Nachbarcode. Bestehenden Stil matchen. Pre-existing dead code nur loeschen wenn beauftragt.
4. **Goal-Driven Execution.** Erfolgskriterium definieren, dann loopen bis verifiziert. "Add validation" → "Schreib Tests fuer invalid inputs, dann make them pass".
