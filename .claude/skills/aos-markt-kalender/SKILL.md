---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-markt-kalender
description: Use when user asks for "Markt-Kalender", "Event hinzufuegen", "Konferenz schedulen", "Markt-Events", "Funding-Milestone", "Partner-Event", "was kommt im Quartal", "Team-Constraint", "Urlaubsblock", "Kalender". Manages rolling 6-month market calendar - conferences, launches, fundraising milestones, partner events, and team constraints. Single file with all events. Writes to "MARKT-KALENDER/events.md".
---

# Markt-Kalender-Skill

Rolling 6-Monats-Markt-Kalender. Externe Events, Partner-Milestones, Fundraising-Deadlines, Team-Constraints. Beeinflussen Quartalsplanung + 90-Day-Ziele.

## Trigger

User sagt: "Markt-Kalender", "Event adden", "Konferenz schedulen", "Markt-Events", "Funding-Milestone", "Partner-Event", "Team-Constraint", "Urlaubsblock", "was kommt naechstes Quartal", "Kalender", "Constraint diese Woche".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `MARKT-KALENDER/events.md` | Single File mit Tabelle aller Events |
| `DOCUMENTATION/vision-traction.md` | Strategischer Kontext fuer Event-Relevanz |
| `90-DAY-GOALS/current/` | Aktuelle Ziele (Alignment-Check) |
| `DOCUMENTATION/aufstellung.md` | Owner-Validation |

## Daten-Format

Single Markdown-Tabelle in `MARKT-KALENDER/events.md`. Pro Zeile ein Event:

| Field | Type | Required | Beschreibung |
|---|---|---|---|
| Datum | YYYY-MM-DD | Ja | Event-Datum (ISO 8601) |
| Event | string | Ja | Kurzer Event-Name |
| Typ | enum | Ja | partner / markt / funding / constraint |
| Owner | string | Ja | Verantwortliche Person, oder "Crew" bei constraints |
| Status | enum | Ja | upcoming / past / cancelled |
| Notes | string | Nein | Kurzer Kontext oder Outcome |

**Typ-Werte:**
- `partner` Partner-Milestones, Reviews, Joint-Events
- `markt` Konferenzen, Industry-Events, Product-Launches
- `funding` Investor-Meetings, Funding-Round-Targets, Pitch-Deadlines
- `constraint` Team-weite Feiertage, Buero-Schliessungen, Blackout-Perioden

**Status-Werte:**
- `upcoming` zukuenftig
- `past` gewesen (Notes mit Outcome)
- `cancelled` abgesagt

## File-Format

```markdown
---
note-type: markt-kalender
last_updated: 2026-02-15
---

# Markt-Kalender

| Datum | Event | Typ | Owner | Status | Notes |
|---|---|---|---|---|---|
| 2026-02-20 | SaaStr Annual | markt | gerald | upcoming | Sponsor-Booth + Talk Donnerstag |
| 2026-03-01 | Series-A-Pitch Acme | funding | gerald | upcoming | Target Pre-Money 10M |
| 2026-03-15 | Partner-Review Microsoft | partner | anna | upcoming | Quartals-Sync |
| 2026-04-01 | Team-Offsite Berlin | constraint | Crew | upcoming | Mo-Mi blockiert |
| 2026-01-15 | Demo-Day Berlin | markt | gerald | past | 3 Leads geclosed |
```

## Modi

### Modus A: View

User fragt nach Kalender.

**Schritt 1.** Read `MARKT-KALENDER/events.md`. Wenn nicht existiert: anlegen mit leerer Tabelle.

**Schritt 2.** Filter:
- Default: upcoming + heute oder spaeter, naechste 6 Monate.
- Bei "alle Events": komplette Tabelle.
- Bei "past Q1": nur status=past mit Datum in Q1.
- Bei "constraints": nur Typ=constraint.

**Schritt 3.** Display gruppiert nach Monat:

```
Markt-Kalender - naechste 6 Monate

Feb 2026:
  20.02. SaaStr Annual (markt, gerald)

Maerz 2026:
  01.03. Series-A-Pitch Acme (funding, gerald)
  15.03. Partner-Review Microsoft (partner, anna)
  28.03. Quartalsplanung Q1 -> Q2 (constraint, Crew)

April 2026:
  01-03.04. Team-Offsite Berlin (constraint, Crew)
  15.04. AI-Summit Wien (markt, gerald)

Mai 2026:
  -

Juni 2026:
  10.06. Investor-Update Q2 (funding, gerald)
  28.06. Quartalsplanung Q2 -> Q3 (constraint, Crew)

Juli 2026:
  -
```

### Modus B: Add Event

**Schritt 1.** Sammle:
1. **Datum** YYYY-MM-DD
2. **Event-Name** kurz, spezifisch
3. **Typ** partner / markt / funding / constraint
4. **Owner** wer ist verantwortlich (oder "Crew" wenn constraint)
5. **Notes** optional

**Schritt 2.** Validate:
- Datum >= heute (oder explicit past wenn Logging).
- Owner ist Person aus `PEOPLE/` oder "Crew" wenn constraint.
- Typ ist einer von 4 erlaubten.

**Schritt 3.** Alignment-Check.
- Conflict mit existing constraint? Wenn jemand am 20.02. SaaStr ist und am 22.02. Investor-Meeting: ok.
- Funding-Milestone vor Quartals-Ende: Quartals-Ziel betroffen? `90-DAY-GOALS/current/` checken.

**Schritt 4.** Zeile zur Tabelle adden. Sort nach Datum.

**Schritt 5.** `last_updated` Frontmatter auf heute.

Diff zeigen.

### Modus C: Update Status

User sagt "Event X als past markieren" oder Event ist vorbei.

**Schritt 1.** Event waehlen.

**Schritt 2.** Status auf `past` setzen.

**Schritt 3.** Notes ergaenzen mit Outcome.

```
Update SaaStr Annual:
  Status: upcoming -> past
  Notes: "Sponsor-Booth + Talk Donnerstag" -> "3 Leads geclosed, 50 Visitors, Talk lief gut. Folge-Up bis 28.02."
```

### Modus D: Quarterly View

User sagt "Kalender fuer Quartalsplanung" oder "was kommt naechstes Quartal".

**Schritt 1.** Bestimme Quartal.

**Schritt 2.** Filter Events im Quartal.

**Schritt 3.** Tabelle mit Spalten Datum / Event / Typ / Owner / Wochen-Bezug.

**Schritt 4.** Alignment mit 90-Day-Ziele zeigen:

```
Q2 2026 Kalender + Ziel-Alignment

Apr  01-03.04. Team-Offsite (constraint) - ziel-002 (Beta-Launch) Risiko: Crew nicht voll verfuegbar
Apr  15.04. AI-Summit Wien (markt) - ziel-003 (10 Speaker-Slots) Tier-1 Event
Mai  -
Jun  10.06. Investor-Update Q2 (funding) - Q2-Wins explicit darstellen
Jun  28.06. Quartalsplanung -> Q3 (constraint) - Q2-Ziele scoren
```

## Guardrails

- **Single File.** Nicht in 100 separate Event-Files splitten.
- **6-Monats-Window.** Default-View ist next 6 months. Aeltere/spaetere auf explicit request.
- **ISO-Datum.** YYYY-MM-DD, nicht 20/02/2026.
- **Typ-Enum.** Genau 4 Werte.
- **Constraint-Events brauchen "Crew" als Owner.** Nicht Einzelperson.
- **Past nicht loeschen.** History.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-quarterly-sprint-plan` - referenziert Quartal-View
- `aos-90day-goals` - Alignment-Check
- `aos-klarheitspause` - Schedule recurring Sessions
- `aos-annual-review` - reviewt Jahres-Kalender
