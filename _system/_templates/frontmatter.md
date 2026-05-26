---
note-type: synthesis
status: active
business:
area:
tags: [docs, convention]
topics: [frontmatter]
projects: []
processed: true
note-to-ai:
---

# Universal Frontmatter Convention

Single Source of Truth fuer YAML-Frontmatter in jedem `.md`-File. Kompatibel mit Obsidian-Properties (siehe `.obsidian/types.json`) und mit allen AOS-Skills.

## Core 9 Properties

Jede Note hat diese 9 Properties (auch wenn manche leer sind):

```yaml
---
note-type:        # discriminator, controlled vocabulary
status:           # workflow-status
business:         # business-routing
area:             # area-routing (personal)
tags: []          # tag-liste
topics: []        # multitext, konzept-refs
projects: []      # multitext, projekt-refs (wikilinks oder URLs)
processed: false  # workflow-flag (nur inbox + clippings)
note-to-ai:       # freitext fuer KI-triage / KI-context
---
```

## Property-Details

### `note-type` (text, pflicht)

Discriminator-Property. Welcher Typ Note ist das. Bestimmt:
- welcher Skill darauf operiert
- welche zusaetzlichen Properties Pflicht sind
- wo die Note hingehoert (Folder-Routing)

**Wertebereich (controlled):**

| Wert | Beschreibung | Skill |
|---|---|---|
| `vision-doc` | Vision-Traction-Doc | aos-vision |
| `90day-ziel` | Quartals-Ziel | aos-90day-goals |
| `scoreboard-week` | Wochen-Scoreboard-Eintrag | aos-scoreboard |
| `scoreboard-metrics` | Metric-Definitionen | aos-scoreboard |
| `aufstellung` | Org-Chart | aos-teamaufstellung |
| `weekly-scorecard-meeting` | 90-min Tactical | aos-weekly-scorecard-meeting |
| `1on1` | Quartals-1on1 | aos-1on1 |
| `annual-review` | Jahres-Offsite | aos-annual-review |
| `quarterly-sprint-plan` | Halbtag Quartals-Session | aos-quarterly-sprint-plan |
| `kickoff` | AOS-Einfuehrungs-Session | aos-kickoff |
| `org-checkup` | 20-Fragen-Health-Assessment | aos-org-checkup |
| `aufgaben-audit` | 4-Quadranten-Delegations-Audit | aos-aufgaben-audit |
| `klarheitspause` | Strategie-Reflexion | aos-klarheitspause |
| `markt-kalender-event` | Event im Kalender | aos-markt-kalender |
| `people-review` | Quartals-Personen-Review | aos-people-review |
| `thema` | Issue im Issue-Loesen-Prozess | aos-issue-fixing |
| `aufgabe` | Aufgabe / Task | aos-tasks |
| `prozess` | SOP / Prozess-Doku | aos-playbooks |
| `weekly-todos` | Wochenliste | aos-tasks |
| `meeting` | Ad-hoc Meeting (Customer, Vendor, etc.) | - |
| `decision` | Decision Record | - |
| `synthesis` | Thinking-Note, Research-Synthese | - |
| `review` | Review-Note (Code, Content, etc.) | - |
| `person` | Personen-Profil | - |
| `company` | Firmen-Profil | - |
| `content-piece` | Veroeffentlichte Content-Einheit | - |
| `content-source` | Inspirations-Quelle / Swipe | - |
| `web-clip` | Web-Clipper-Capture | - |
| `inbox-item` | Ungeroutete Inbox-Note | - |

### `status` (text)

Workflow-Status. Folder-as-Status-Folders (`03-TODOS/`, `05-ISSUES/`) ignorieren das.

**Wertebereich:**
- `draft` — Entwurf
- `active` — laufend
- `done` — erledigt
- `archived` — historisch
- `paused` — pausiert
- `cancelled` — verworfen

### `business` (text)

Business-Routing. Eine Note gehoert zu maximal einem Business. Wenn personal: leer lassen.

**Wertebereich** (controlled, customer-konfigurierbar; Default-Liste siehe `DOCUMENTATION/ueberblick.md`):

```
umsatzai | skalierer | dealmakingclub | geraldeder | edervest |
techtable | cleverclemens | finanzinger
```

### `area` (text)

Personal-Life-Area-Routing. Nur fuer Personal-AOS (oder personal Sub-Layer eines KMU). Wenn business: leer lassen.

**Wertebereich:**

```
health | family | finance | learning | leisure |
network | environment | spirituality
```

### `tags` (multitext)

Freie Tag-Liste. Hierarchisch mit `/` erlaubt (`#ai/claude`, `#business/umsatzai`).

### `topics` (multitext)

Konzept-Referenzen. Cross-Cutting Topics die ueber Tag-Hierarchie hinausgehen. Hub-Pages in `LIBRARY/topics/{topic}.md` bei 10+ Notes pro Topic.

### `projects` (multitext)

Projekt-Referenzen. Wikilinks zu `04-PROJECTS/{slug}/` oder Notion-URLs.

### `processed` (checkbox)

Workflow-Flag. Nur bei Inbox-Items und Web-Clippings gesetzt. Beim Triage: `false → true`.

Andere Notes (Meeting, Decision, Task, etc.) brauchen das Property nicht.

### `note-to-ai` (text)

Freitext-Hinweis an die KI. Use-Cases:
- Web-Clip: User schreibt vor Save was die KI mit dem Clip tun soll
- Manuelle Note: User gibt Triage-Hint ("competitor umsatzai", "research cleverclemens", "swipe nachbauen")
- AOS-Skills: optional Kontext fuer den Skill-Run

Beim Triage-Workflow parst die KI dieses Feld deterministisch (siehe `_rules.md` Triage-Konvention).

## Type-spezifische Pflicht-Properties

| note-type | Zusaetzlich Pflicht |
|---|---|
| `meeting` | `attendees: []`, `date: YYYY-MM-DD`, `meeting-type: customer\|internal\|1on1\|board` |
| `decision` | `decided: YYYY-MM-DD`, `decision-owner: [[PEOPLE/...]]`, `reversibility: reversible\|irreversible` |
| `aufgabe` | `id: aufgabe-NNN`, `owner: [[PEOPLE/...]]`, `due: YYYY-MM-DD`, `source: weekly-scorecard-meeting\|issue-loesung\|1on1\|adhoc` |
| `thema` | `id: thema-NNN`, `priority: 1-5`, `category: team\|prozess\|daten\|vision\|umsetzung`, `ids_stage: identifiziert\|diskutiert\|geloest` |
| `90day-ziel` | `id: ziel-NNN`, `owner: [[PEOPLE/...]]`, `quarter: YYYY-QN`, `due: YYYY-MM-DD` |
| `scoreboard-week` | `week: YYYY-WNN`, `recorded: YYYY-MM-DD`, `recorded_by: [[PEOPLE/...]]` |
| `1on1` | `person: [[PEOPLE/...]]`, `manager: [[PEOPLE/...]]`, `quarter: YYYY-QN`, `date: YYYY-MM-DD` |
| `weekly-scorecard-meeting` | `date: YYYY-MM-DD`, `attendees: []`, `avg_rating: float` |
| `org-checkup` | `date: YYYY-MM-DD`, `participants: []`, `overall_score: float`, `component_scores: {}` |
| `web-clip` | `clipping-type: article\|swipe\|product\|competitor\|youtube`, `source: URL`, `date: YYYY-MM-DD` |
| `person` | `person_type: employee\|contact\|candidate\|lead\|partner\|vendor`, `seat: [[DOCUMENTATION/aufstellung]]` |
| `prozess` | `id: prozess-NNN`, `owner: [[PEOPLE/...]]`, `fba_score: 0-100`, `last_audited: YYYY-MM-DD` |
| `kickoff` | `session: fokus-tag\|vision-tag-1\|vision-tag-2`, `date: YYYY-MM-DD`, `attendees: []` |

## Beispiele

### Meeting

```yaml
---
note-type: meeting
status: active
business: umsatzai
area:
tags: [meeting, customer]
topics: [onboarding]
projects: [[04-PROJECTS/umsatzai-onboarding-v2]]
processed: true
note-to-ai:
attendees: [[[PEOPLE/anna-mueller]], [[PEOPLE/gerald-eder]], [[PEOPLE/markus-knoll]]]
date: 2026-05-22
meeting-type: customer
---
```

### Web-Clip (Article)

```yaml
---
note-type: web-clip
status: active
business:
area:
tags: [web-clip]
topics: [marketing-psychology]
projects: []
processed: false
note-to-ai: "swipe fuer umsatzai linkedin, hook ist genial"
clipping-type: article
source: https://example.com/...
date: 2026-05-22
title: "..."
author: "..."
---
```

### 90-Day-Ziel

```yaml
---
note-type: 90day-ziel
status: active
business: umsatzai
area:
tags: [90-day-goal]
topics: [beta-launch]
projects: [[04-PROJECTS/umsatzai-beta-program]]
processed: true
note-to-ai:
id: ziel-001
owner: [[PEOPLE/gerald-eder]]
quarter: 2026-Q2
due: 2026-06-30
---
```

## Migration v4.0 → v4.1

Skills schreiben jetzt `note-type:` statt `type:`. Beim ersten Read alter Notes:
- Beide Felder akzeptieren (`type:` als Fallback).
- Beim naechsten Write `note-type:` setzen, `type:` entfernen.
- Migration-Lint-Skript optional spaeter.

## Property-Type-Mapping

Siehe `.obsidian/types.json`. Welche Property hat welchen Obsidian-Property-Type (text/multitext/checkbox/date/number).

## See Also

- `_rules.md §1a` — Universal Frontmatter Convention (Kurzfassung)
- `.obsidian/types.json` — Obsidian Property-Type-Mapping
- `.claude/skills/aos-*/SKILL.md` — Skills die diese Convention nutzen
