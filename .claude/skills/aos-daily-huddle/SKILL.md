---
name: aos-daily-huddle
description: Use when user asks for "Daily Huddle starten", "Standup", "Tages-Huddle", "Morning Sync", "daily check-in", "huddle starten", "wer ist blockiert", "Tagesfokus". Runs Cameron Herold's 7-12 min Daily Huddle with 5 sections (Good News / Numbers / Priorities / Stucks / Message). No problem-solving inside, take it offline. Writes to "TEAM-MEETINGS/daily-huddle/YYYY-MM-DD.md".
---

# Daily-Huddle-Skill

Cameron Herold's "heartbeat of the company". Tägliche 7-12 min Synchronisation. Sport-Huddle-Format: alle stehen, einer moderiert, jeder spricht kurz, kein Problem-Solving im Meeting selbst.

## Trigger

User sagt: "Daily Huddle", "Standup starten", "Morning Sync", "daily check-in", "Tages-Huddle", "wer ist heute blockiert", "kurzer Check-in".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/daily-huddle/YYYY-MM-DD.md` | Tagessessment |
| `03-TODOS/open/` | Output: jede Priority wird zu TODO (Owner mandatory) |
| `05-ISSUES/open/` | Stucks die nicht in <60 sec lösbar sind |

## Hard Rules

- Total Time Cap: **12 min**, hard stop bei 15 min
- Alle stehen (impliziert in Skill-Body: Reminder am Top des Templates)
- **NIE Problem-Solving im Huddle.** „Take it offline" Rule: Stuck → Notiz wer mit wem sprechen muss, nach Huddle
- Jeder spricht, auch wenn nur 10 sec
- Same time every day (Skill checkt ob heute schon gemacht)

## 5-Section Agenda (Cameron Herold)

### 1. Good News (1-2 min)

Jeder ein Quick-Win (personal oder business). 30-60 sec pro Person.

- Sets energy
- Trains team to look for progress
- Creates bonding

### 2. Numbers / KPIs (2-3 min)

Jeder reportet die EINE Metric die er ownt: target vs actual, on-track / off-track. Keine Stories.

Format: „My number: target X, actual Y — on/off track"

→ Off-track wird als ISSUE notiert, nicht im Huddle gelöst.

### 3. Priorities for Today (3-5 min)

Top 1-3 Priorities pro Person. Nur was die Firma vorwärts bewegt, keine generische Task-Liste.

→ Jede Priority wird zu `03-TODOS/open/{slug}.md` mit Owner.

### 4. Stucks / Bottlenecks (2-3 min)

EINE Frage: „Where are you stuck?"

- Short, factual, no solving
- Leader notiert wer mit wem sprechen muss

→ Stucks die >5 min Diskussion brauchen werden zu `05-ISSUES/open/{slug}.md`.

### 5. One Company-wide Message (0-1 min, optional)

Leader teilt 1 Update das alle wissen sollen: New hire, Policy change, Sales win, Customer feedback.

Reduziert Slack-Chaos.

## Output-Format

```yaml
---
note-type: daily-huddle
date: 2026-05-23
moderator: gerald
duration_min: 9
status: complete
created: 2026-05-23
---

# Daily Huddle 2026-05-23

## 1. Good News
- Gerald: Maikai unterzeichnet Vertrag
- Naveed: Pipeline-Clean-up done

## 2. Numbers
- Gerald (Demos gebucht): target 5, actual 3 — off-track
- Naveed (Response-Time): target <5min, actual 3min — on-track

## 3. Priorities Today
- Gerald: Proposal Hamacher, Funnel-Review CleverClemens
- Naveed: 3 Calls heute, Setup Bicannovea

## 4. Stucks
- Naveed: blockiert Login IT → mit Gerald nach Huddle

## 5. Message
- Landing Page geht Freitag live

## Take-it-offline Pairs
- Naveed ↔ Gerald: IT-Login (post-huddle, 5 min)
```

## Skill-Logik

1. Check ob heute schon Daily Huddle gemacht (`TEAM-MEETINGS/daily-huddle/{today}.md` existiert?). Falls ja: Re-Open vs Neu erstellen?
2. Frage Teilnehmer (Default: Crew aus DOCUMENTATION/teamaufstellung.md).
3. Walk through 5 Sections sequenziell.
4. Bei Section 3 (Priorities): Jede Priority → TODOS mit Owner + `source: daily-huddle`, `due: heute`, `week: YYYY-Www`.
5. Bei Section 4 (Stucks): >5 min Diskussion → ISSUES mit Owner + `source: daily-huddle`.
6. Output-File mit allen Sections.
7. Summary: „Daily Huddle in X min. Y TODOs created. Z Stucks logged. After-Huddle Pairs: A↔B."

## Cameron's Golden Rules (im Body am Top zeigen)

- Be ruthless with time — this is not a discussion.
- Everyone must speak, even if only 10 sec.
- Leader keeps the pace.
- Problem → "Take it offline."
- Run it daily, even if someone is missing.

→ "The heartbeat of your company."