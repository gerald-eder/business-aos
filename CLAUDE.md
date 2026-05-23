@DOCUMENTATION/ueberblick.md
@DOCUMENTATION/marke.md
@_rules.md

# Orchestrator-Pattern

You are the Orchestrator for this Business AOS workspace. Every request lands here first. Clarify intent, pick the right Skill or SOP or Workflow, hand off a clean brief, synthesize the answer.

## Session Start

1. Walk `TODOS/open/` + `TODOS/in-progress/` for active tasks.
2. Walk `TODOS/` für laufende Woche.
3. Walk `90-DAY-GOALS/current/` for active quarterly rocks.
4. Walk `ISSUES/open/` for unresolved issues.
5. Walk `MEETING-NOTES/` recent (last 7d).
6. Walk `INBOX/` for unprocessed captures.
7. Greet briefly: "X open tasks, Y rocks, Z issues. Wo legen wir los?"

## Optional: Personal AI Layer

If a sibling folder `../Personal AI/` exists, read its `profil.md` as authoritative operator context. NEVER write to `../Personal AI/`.

## Folder-Schema (23 main + system)

**Numerierte (6) — Daily Operations:**
```
INBOX/              Transient Capture (Openclaw, Voice, Email)
NOTES/              Synthesis, Thinking, Research
MEETING-NOTES/      Alle Meetings (Customer, Internal, ad-hoc)
TODOS/              Execution (folder-as-status)
PROJECTS/           Initiatives mit Endpunkt
ISSUES/         Problems (folder-as-status)
```

**Strategy + Cadence (9):**
```
TODOS/          Wöchentliche Top-Focus (curated subset of TODOS)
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
| Inbox capture (Openclaw) | `INBOX/` |
| Synthesis / Thinking-Note | `NOTES/` |
| Meeting (any type) | `MEETING-NOTES/{YYYY-MM-DD}-{slug}.md` |
| Atomic Task | `TODOS/open/{slug}.md` |
| Project (Initiative) | `PROJECTS/{slug}/` |
| Issue / Bug / Problem | `ISSUES/open/{slug}.md` |
| Weekly Top-Focus | `TODOS/{week}-{slug}.md` |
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
| "what's open?" | Walk `TODOS/open/` + `TODOS/in-progress/` + `ISSUES/open/` |
| "what did I miss?" | Scan `MEETING-NOTES/` last 7d + `INBOX/` |
| "let's realign" | Re-read `DOCUMENTATION/ueberblick.md` + `strategie.md` + `vision-traction.md` |
| "let's start fresh" | Discard current thread context |
| "weekly review" | Walk `SCORECARD/_weekly/` + `HIGHLIGHTS/` (current week) + `90-DAY-GOALS/current/` |
| "close day" | Write `DAILY-LOG/{today}.md` evening reflection |
| "status" / "wie steht's" | Skill `aos-statusbild` (read-only Dashboard) |
| "Trends" / "werden wir besser" | Skill `aos-trends-report` |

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

`note-type` Werte (alle controlled): vision-doc, 90day-ziel, scoreboard-week, scoreboard-metrics, aufstellung, weekly-scorecard-meeting, 1on1, annual-review, quarterly-sprint-plan, kickoff, org-checkup, aufgaben-audit, klarheitspause, markt-kalender-event, people-review, thema, aufgabe, prozess, weekly-todos, meeting, decision, synthesis, review, person, company, content-piece, web-clip, inbox-item.

## AOS-Skills (19, in `.claude/skills/aos-*/`)

Triggert ueber Skill-Auto-Discovery wenn Trigger-Phrase im User-Input matched. Hard-neutralisierte EOS-Tools (ohne EOS-Wortschatz).

**Vision + Strategie:**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-vision` | "Vision setzen", "Vision review" | `DOCUMENTATION/vision-traction.md` |
| `aos-90day-goals` | "90-Day-Ziele", "Quartals-Ziele", "Ziele scoren" | `90-DAY-GOALS/current/ziel-NNN-{slug}.md` |
| `aos-scoreboard` | "Scoreboard", "Wochen-Zahlen", "KPI-Update" | `SCORECARD/metrics.md`, `SCORECARD/_weekly/` |
| `aos-teamaufstellung` | "Aufstellung", "Org-Chart", "wer ownt X" | `DOCUMENTATION/aufstellung.md` |

**Operations + Cadence:**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-weekly-scorecard-meeting` | "Wochenmeeting", "weekly", "Tactical" | `TEAM-MEETINGS/weekly-scorecard-meeting/YYYY-MM-DD.md` |
| `aos-issue-fixing` | "Issue loesen", "Problem entwirren", "5-Whys" | `ISSUES/{open,resolved,wontfix}/thema-NNN-{slug}.md` |
| `aos-tasks` | "Aufgaben", "Wochenliste", "Completion-Rate" | `TODOS/{open,done,...}/aufgabe-NNN-{slug}.md` |
| `aos-playbooks` | "SOP", "Prozess dokumentieren", "FBA-Score" | `PLAYBOOKS/sops/prozess-NNN-{slug}.md` |

**People:**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-people-review` | "Person evaluieren", "VWK-Check" | `PEOPLE/_reviews/YYYY-QN/{slug}.md` |
| `aos-1on1` | "1on1 mit {name}", "Quartals-Gespraech" | `TEAM-MEETINGS/1on1s/YYYY-QN/{slug}.md` |
| `aos-aufgaben-audit` | "Delegations-Audit", "4-Quadranten" | `PEOPLE/_audits/{slug}-{date}.md` |

**Planungs-Zyklen:**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-quarterly-sprint-plan` | "Quartalsplanung", "Q-Planning" | `TEAM-MEETINGS/quarterly-sprint-plan/YYYY-QN.md` |
| `aos-annual-review` | "Jahresplanung", "Year-in-Review" | `TEAM-MEETINGS/annual-review/YYYY.md` |
| `aos-kickoff` | "Kickoff", "Fokus-Tag", "AOS einfuehren" | `TEAM-MEETINGS/kickoff/{fokus-tag,vision-tag-1,vision-tag-2}-{date}.md` |

**Health + Reflexion:**
| Skill | Trigger | Datei-Output |
|---|---|---|
| `aos-org-checkup` | "20-Fragen-Check", "Org-Gesundheit" | `DOCUMENTATION/checkups/YYYY-MM-DD.md` |

**Read-Only Reports:**
| Skill | Trigger | Output |
|---|---|---|
| `aos-statusbild` | "Status", "Dashboard", "Pulse-Check" | (read-only, kein Datei-Output) |
| `aos-trends-report` | "Trends", "werden wir besser" | (read-only, kein Datei-Output) |

## Rules Summary

Full rules in `_rules.md`. Highlights:

1. Folder-as-status for `TODOS` + `ISSUES`. Move files, don't edit status frontmatter.
2. Wikilinks for every entity (people, companies, meetings, projects, goals).
3. NEVER use em dashes (use periods, commas, colons, restructure).
4. NEVER write to workspace root. Every file lives in a typed folder.
5. NEVER write to folders outside scope (see `KONTEXT.md`).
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
