<!--
Business AOS v4.1.0 — © 2026 Gerald Eder
Licensed under MIT License — see LICENSE
-->

# Business AOS

**Agent Operating System für ein Business.** Hartes EOS-Vokabular weg, AOS-Konvention rein. 23-Folder Markdown-Struktur plus 19 ausführbare Claude-Code-Skills die EOS-Workflows als Trigger-Phrasen verfügbar machen. Plus Universal-Frontmatter-Convention mit 9 Core-Properties + Obsidian-Web-Clipper-Templates. Klone das Repo, öffne in deinem AI-Tool, und deine KI kennt ab Sekunde 1: deine Firma, deine Goals, deine Kunden, deine Pipelines, deine Workflows.

---

## Was Business AOS ist

Ein Folder pro Business. 23 Top-Level-Folder + 19 AOS-Skills mit klarer Konvention:
- **00-05 nummeriert** = tägliche Operations (Inbox, Notes, Meetings, Tasks, Projects, Issues)
- **UPPERCASE** ohne Prefix = Strategy, Knowledge, CRM, Content
- **lowercase** = System (docs/, .claude/)

Markdown-Files die jede KI nativ liest. AOS-Workflows als `.claude/skills/aos-*/` Trigger-Skills.

---

## 23-Folder-Schema

### Numerierte Daily Operations (6)

| Folder | Inhalt |
|---|---|
| `00-INBOX/` | Transient Capture (Openclaw, Voice, Email) |
| `01-NOTES/` | Synthesis, Thinking, Research |
| `02-MEETING-NOTES/` | Alle Meetings (Customer, Internal, 1-on-1, Calls) |
| `03-TASKS/` | Execution (folder-as-status) |
| `04-PROJECTS/` | Initiatives mit Endpunkt |
| `05-ISSUE LIST/` | Problems (folder-as-status) |

### Strategy + Cadence (9)

| Folder | Inhalt |
|---|---|
| `WEEKLY-TODOS/` | Wöchentliche Top-Focus (curated subset of 03-TASKS) |
| `90-DAY GOALS/` | Quartals-Ziele (current/, archive/YYYY-QN/) |
| `HIGHLIGHTS/` | Wins, Lessons, Headlines |
| `BIG5-MEETINGS/` | Strategy-Cadences (wochenmeeting, 1on1s, quartalsplanung, jahresplanung, kickoff) |
| `SCOREBOARD/` | KPI Tracking + `_weekly/YYYY-WNN.md` |
| `DECISIONS/` | Decision Records (mit "Why") |
| `DAILY-LOG/` | Append-Only Daily Activity Log |
| `MARKT-KALENDER/` | Rolling 6-Monats-Event-Kalender (single file) |
| `KLARHEITSPAUSEN/` | Strategie-Reflexion-Sessions |

### Knowledge + Reference (4)

| Folder | Inhalt |
|---|---|
| `DOCUMENTATION/` | Identity (ueberblick, marke, strategie, icp, tools, richtlinien), vision-traction, annual-goals/, team/, glossary/, history/, templates/ |
| `INTELLIGENCE/` | Competitors + Market Research |
| `VALUE ENGINE MAP/` | Wert-schaffende Mechaniken |
| `PLAYBOOK LIBRARY/` | Skills + SOPs + Workflows |

### CRM (3)

| Folder | Inhalt |
|---|---|
| `PEOPLE/` | Single source ALLE Personen (frontmatter `person_type`) |
| `COMPANIES/` | ALLE Unternehmen |
| `PIPELINES/` | Funnels: kunden, talents, financing, mergers-and-acquisitions |

### Content (1)

| Folder | Inhalt |
|---|---|
| `CONTENT/` | Per-Channel: newsletter, podcast, youtube, instagram, linkedin, internal-comms, swipes, _media |

### System (2)

| Folder | Inhalt |
|---|---|
| `.claude/` | Claude Code config + hooks + skills |
| `docs/` | GitHub-Repo docs (specs, plans) |

---

## Was du bekommst

| Element | Beschreibung |
|---|---|
| **23-Folder-Schema** | Operations + Strategy + Cadence + Knowledge + CRM + Content. Klare Naming-Convention. |
| **19 AOS-Skills** | Ausfuehrbare Claude-Code-Skills für Vision, 90-Day-Ziele, Scoreboard, Wochenmeeting, Issue-Loesen, People-Review, 1on1, Quartalsplanung, Jahresplanung, Org-Checkup, Aufgaben-Audit, Klarheitspause, Kickoff, Aufstellung, Aufgaben, Prozesse, Markt-Kalender, Statusbild, Trends-Report. Hart neutralisiert (kein EOS-Vokabular). |
| **Universal Frontmatter Convention** | 9 Core-Properties (note-type, status, business, area, tags, topics, projects, processed, note-to-ai) für alle Notes. Controlled vocabulary fuer `note-type`. Doku in `_system/_templates/frontmatter.md`, Obsidian-Mapping in `.obsidian/types.json`. |
| **Web-Clipper-Templates** | 3 Templates (Standard / Swipe / Product) in `_system/_templates/web-clipper/`. Auto-Routing via `business` + `area` Frontmatter, AI-Triage via `note-to-ai` Property. |
| **Ziel-Cascade** | Vision → 1-Jahres-Plan → 90-Day-Ziele → Projekte → Aufgaben → Wochenliste → Daily-Log |
| **ONE-People-DB** | `PEOPLE/` SSoT. Employees, Contacts, Talents, Leads via `person_type:` Frontmatter. Plus `_reviews/` + `_audits/` Sub-Container. |
| **4 Pipelines** | Kunden, Talents, Financing, Mergers & Acquisitions |
| **BIG5-MEETINGS** | Strategy-Cadences mit Sub-Foldern (wochenmeeting, 1on1s, quartalsplanung, jahresplanung, kickoff) |
| **Sub-Folder CLAUDE.md** | Jeder Top-Level + wichtige Mid-Level Folder hat eigenes Routing-Manifest |
| **Hormozi-Integration** | Core 4, Value Equation, Grand Slam Offer als Skills in `PLAYBOOK LIBRARY/skills/` (komplementaer zu AOS-Skills) |
| **Notion-Mapping** | `docs/notion-mapping.md` dokumentiert Folder ↔ Notion-DB-Mapping (scalable.co + EOS-Minimal) |
| **Tool-agnostisch** | `AGENTS.md` lesen Claude, Codex, Cursor, Gemini nativ |

---

## Quick Start

```bash
git clone https://github.com/gerald-eder/business-aos.git "Business AOS"
cd "Business AOS"
# Open in your AI tool (Claude Code, Cursor, etc.)
# Run the bootstrap playbook to customize for your company
```

Details in [`INSTALL.md`](INSTALL.md).

---

## Frameworks-Integration

| Framework | Integration |
|---|---|
| **EOS (Entrepreneurial Operating System)** | `DOCUMENTATION/vision-traction.md` (V/TO), `90-DAY GOALS/` (Rocks), `SCOREBOARD/`, `05-ISSUE LIST/`, `DOCUMENTATION/team/aufstellung.md` (Accountability Chart), `BIG5-MEETINGS/weekly-l10/`, `HIGHLIGHTS/` (Headlines) |
| **scalable.co Company OS** | 1:1 Folder-Mapping siehe [`docs/notion-mapping.md`](docs/notion-mapping.md) |
| **Hormozi Core 4** | `PLAYBOOK LIBRARY/skills/hormozi-core-4.md` (Framework) + per-Channel SOPs in `PLAYBOOK LIBRARY/sops/` |
| **Hormozi Value Equation, Grand Slam Offer** | `PLAYBOOK LIBRARY/skills/hormozi-*.md` |
| **Karpathy 3-Ops (Ingest/Query/Lint)** | `_rules.md` §6 |

---

## Optional: Personal AI Companion

Wer als Solopreneur einen privaten Layer für sich selbst will (Profil, Aufgaben, Tagebuch, Notizen), kann zusätzlich [Personal AI](https://github.com/gerald-eder/personal-ai) als Sibling klonen:

```
~/ai-os/
  Business AOS/      # this repo
  Personal AI/       # github.com/gerald-eder/personal-ai
```

Beide Repos erkennen den jeweiligen Sibling automatisch. Beide funktionieren auch alleine.

---

## License

MIT. See [`LICENSE`](LICENSE).
