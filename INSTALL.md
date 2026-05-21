# Business AOS Install Guide

## Prerequisites

- Git
- An AI coding tool (Claude Code, Cursor, Codex, Gemini CLI)
- `gh` CLI (optional, for repo creation)
- macOS or Linux (Windows via WSL)

## Install

```bash
cd ~
mkdir -p ai-os
cd ai-os
git clone https://github.com/gerald-eder/business-aos.git "Business AOS"
cd "Business AOS"
```

## Bootstrap

Open the workspace in your AI tool, then invoke the `bootstrap` playbook. It will:

1. Verify the folder name is `Business AOS` (auto-rename if needed).
2. Ask for setup mode: `solo`, `team-cloud`, or `team-enterprise`.
3. Configure workspace location (move to Cloud-Drive mount if team mode).
4. Configure git remotes (`origin` = your repo, `upstream` = `gerald-eder/business-aos`).
5. Walk through company onboarding (fill `DOCUMENTATION/*.md`).
6. Detect optional `../Personal AI/` sibling.

## Folder-Schema Overview

After bootstrap, your workspace has 21 top-level folders + system folders.

**Numerierte Daily Operations:**

| Folder | Purpose |
|---|---|
| `00-INBOX/` | Transient capture |
| `01-NOTES/` | Synthesis + thinking |
| `02-MEETING-NOTES/` | All meetings |
| `03-TASKS/` | Execution (folder-as-status) |
| `04-PROJECTS/` | Initiatives |
| `05-ISSUE LIST/` | Problems (folder-as-status) |

**Strategy + Cadence:**

| Folder | Purpose |
|---|---|
| `WEEKLY-TODOS/` | Weekly Top-Focus |
| `90-DAY GOALS/` | Quarterly Rocks |
| `HIGHLIGHTS/` | Wins + Lessons |
| `BIG5-MEETINGS/` | Top-Tier Strategy Cadences |
| `SCOREBOARD/` | KPI Tracking |
| `DECISIONS/` | Decision Records |
| `DAILY-LOG/` | Daily Activity Log |

**Knowledge + Reference:**

| Folder | Purpose |
|---|---|
| `DOCUMENTATION/` | Identity + Team + Wiki + Templates |
| `INTELLIGENCE/` | Competitors + Market Research |
| `VALUE ENGINE MAP/` | Value-Creating Mechanics |
| `PLAYBOOK LIBRARY/` | Skills + SOPs + Workflows |

**CRM:**

| Folder | Purpose |
|---|---|
| `PEOPLE/` | All Persons (SSoT) |
| `COMPANIES/` | All Companies (SSoT) |
| `PIPELINES/` | Sales / Recruiting / Financing / M&A Funnels |

**Content:**

| Folder | Purpose |
|---|---|
| `CONTENT/` | Per-Channel + Swipes + Media |

## Where do new files go?

Use the Knowledge Routing Table in [`CLAUDE.md`](CLAUDE.md). Quick guide:

- "I had a meeting" → `02-MEETING-NOTES/{date}-{slug}.md`
- "I had a Level-10 meeting" → `BIG5-MEETINGS/weekly-l10/{date}.md`
- "I have a new task" → `03-TASKS/open/{slug}.md`
- "This is the top-focus this week" → `WEEKLY-TODOS/{week}.md`
- "I made a strategic decision" → `DECISIONS/{date}-{slug}.md`
- "I met a new person" → `PEOPLE/{slug}.md`
- "I have a new sales lead" → `PIPELINES/kunden/{slug}.md`
- "I'm writing a newsletter" → `CONTENT/newsletter/{slug}.md`
- "I want to document a process" → `PLAYBOOK LIBRARY/sops/{slug}.md`
- "We had a customer win" → `HIGHLIGHTS/{week}-{slug}.md`

## Combined Install (with Personal AI)

If you also want the Personal AI companion:

```bash
cd ~/ai-os
git clone https://github.com/gerald-eder/personal-ai.git "Personal AI"
cd "Personal AI"
# Run Personal AI's bootstrap playbook
```

Both repos will auto-detect each other.

## Setup Modes

- **solo** — single operator, local-only, GitHub as backup
- **team-cloud** — 5-20 people, Cloud-Drive primary (Google Drive, OneDrive, Dropbox)
- **team-enterprise** — 50+ people, Cloud-Drive plus MDM

## Migration from v2.0.0

If you used Business AOS v2.0.0 (folder names: `kunden/`, `projekte/`, `mitarbeiter/`, etc.), see [`CHANGELOG.md`](CHANGELOG.md) v3.0.0 entry for migration steps. v3.0.0 is a BREAKING release.
