---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-statusbild
description: Use when user asks for "Status", "Statusbild", "Dashboard", "State of the Business", "wie steht's", "wo stehen wir", "Pulse-Check", "Ueberblick", "Quick-Snapshot", "Big-Picture", "State der Firma". Read-only aggregated view across all AOS components. Used before Wochenmeetings, Weekly-Reviews, or any time leadership needs the big picture. Never writes data files.
---

# Statusbild-Skill

State-of-the-Business Summary. Read-only Dashboard das Daten aus allen AOS-Skills in einen einzigen View aggregiert. Pulse-Check vor Wochenmeeting, Weekly-Review, oder wenn Crew das grosse Bild braucht.

## Trigger

User sagt: "Status", "Statusbild", "Dashboard", "State of the Business", "wie steht's", "wo stehen wir", "Pulse-Check", "Ueberblick", "Quick-Snapshot", "Big-Picture", "State der Firma", "show me the state".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`
- Woche: !`date +%G-W%V`

## Daten-Folder (alle read-only)

| File | Zweck |
|---|---|
| `DOCUMENTATION/vision-traction.md` | V-Doc (Sweet-Spot, Plaene) |
| `90-DAY-GOALS/current/` | Ziele aktuelles Quartal |
| `SCORECARD/metrics.md` | Metric-Defs |
| `SCORECARD/_weekly/YYYY-WNN.md` | Wochen-Werte |
| `ISSUES/open/` | Offene Themen |
| `PEOPLE/` | Personen-Files |
| `DOCUMENTATION/aufstellung.md` | Org-Struktur |
| `TODOS/open/` + `in-progress/` | Aktuelle Aufgaben |
| `MARKT-KALENDER/events.md` | Bevorstehende Events |

## Design-Prinzipien

- **Read-only.** Dashboard schreibt NIE Daten-Files. Liest und summarized.
- **Graceful degradation.** Fehlende Daten zeigen Guidance, nicht Errors. Neue Repos mit teilweisem Setup gehen weiterhin.
- **Cross-Skill-Koordination.** Jede Sektion schlaegt zugehoerigen Skill fuer Action vor. Statusbild zeigt Daten, andere Skills aendern sie.

## Workflow

Single Modus: read all available data + summarize.

### Schritt 1: Periode bestimmen

- Aktuelles Quartal: Jan-Mar=Q1, Apr-Jun=Q2, Jul-Sep=Q3, Oct-Dec=Q4. Format `YYYY-QN`.
- Aktuelle ISO-Woche: Format `YYYY-WNN`.

### Schritt 2: Vision-Snapshot

Read `DOCUMENTATION/vision-traction.md`.

Display:
- 10-Jahres-Ziel (1 Zeile)
- 3-Jahres-Bild Headline (1 Zeile)
- 1-Jahres-Plan: 3-7 Ziele mit aktuellem Fortschritt-Schaetzer

Wenn nicht existiert: "Kein Vision-Doc. Run `aos-vision` to create one."

### Schritt 3: 90-Day-Ziele-Snapshot

Read alle `90-DAY-GOALS/current/`.

Display:
```
90-Day-Ziele Q1 2026 (5)

Im Plan:
  ziel-001 Beta-Programm starten (gerald) - 2/3 Meilensteine
  ziel-002 VP Sales onboarded (anna) - 3/4 Meilensteine
  ziel-003 CRM live (lukas) - 4/4 Meilensteine

Ausserhalb Plan:
  ziel-004 Onboarding-Redesign (anna) - 1/4 Meilensteine, 1 ueberfaellig
  ziel-005 Partner-Programm (gerald) - 0/3 Meilensteine

Aktion: `aos-90day-goals` Modus B fuer Tracking-Update, oder `aos-issue-fixing` fuer Off-Track-Ursache.
```

Wenn leer: "Keine 90-Day-Ziele fuers Quartal. `aos-quarterly-sprint-plan` oder `aos-90day-goals` Modus A."

### Schritt 4: Scoreboard-Snapshot

Read juengstes `SCORECARD/_weekly/*.md`.

Display:
```
Scoreboard Woche 07 (5/5 Metrics)
| Metric | Owner | Ziel | Aktuell | Status |
|---|---|---|---|---|
| Umsatz | gerald | 50K | 52K | im_plan |
| Neue Kunden | anna | 10 | 7 | ausserhalb_plan |
| NPS | lukas | 70 | 72 | im_plan |
| Pipeline-EUR | anna | 200K | 180K | ausserhalb_plan |
| MRR | gerald | 30K | 31K | im_plan |

Aktion: `aos-scoreboard` Modus C fuer Trend, oder `aos-issue-fixing` bei persistenten Off-Track.
```

Wenn fehlt: "Keine Scoreboard-Daten Woche {NN}. `aos-scoreboard` Modus B."

### Schritt 5: Themen-Snapshot

Read alle `ISSUES/open/`.

Display:
```
Offene Themen (4)
P1  thema-003  Onboarding zu langsam     [prozess]    identifiziert
P1  thema-007  Key-Account churned         [team]       diskutiert
P2  thema-001  Reporting-Luecken           [daten]      identifiziert
P3  thema-005  Marketing-Spend             [vision]     identifiziert

Aktion: `aos-issue-fixing` Modus C bei Themen die diskutiert sind.
```

Wenn leer: "Keine offenen Themen."

### Schritt 6: Team-Snapshot

Read alle `PEOPLE/*.md` + `DOCUMENTATION/aufstellung.md`.

Display:
```
Crew (5 Members)
Status                              Count
right-person-right-seat             3
falscher-sitz                       1 (Sarah)
under-bar                           1 (Mike)
evaluating                          0

Aufstellung: 5 Sitze, 4 besetzt, 1 leer (VP Finance).

Aktion: `aos-people-review` fuer under-bar/falscher-sitz, `aos-teamaufstellung` fuer leeren Sitz.
```

### Schritt 7: Aufgaben-Snapshot

Read `TODOS/open/` + `in-progress/`.

Display:
```
Aktive Aufgaben (12 offen, 3 in-progress)
Heute faellig: 2
Ueberfaellig: 1 (gerald, 4 Tage)

Top-Owner:
  gerald: 5 offen, 1 ueberfaellig
  anna: 3 offen
  lukas: 4 offen

Aktion: `aos-tasks` Modus A fuer Details, Modus F fuer Completion-Rate.
```

### Schritt 8: Event-Snapshot

Read `MARKT-KALENDER/events.md`. Filter `upcoming` next 30 Tage.

Display:
```
Naechste 30 Tage (4 Events)
20.02. SaaStr Annual (markt, gerald)
01.03. Series-A-Pitch Acme (funding, gerald)
15.03. Partner-Review Microsoft (partner, anna)
28.03. Quartalsplanung Q1 -> Q2 (constraint)
```

### Schritt 9: Composite-Score

Berechne kompaktes Pulse-Rating:

- Vision: existiert? + last_review < 6 Monate -> 1 Punkt
- 90-Day-Ziele: % im_plan -> Wert
- Scoreboard: % im_plan diese Woche -> Wert
- Themen: Anzahl P1 offen + > 3 = warn
- Team: Anzahl right-person-right-seat / total Crew
- Aufgaben: Ueberfaellig-Count

Display:
```
Pulse 2026-02-15
Vision     [OK] gepflegt
Ziele      60% im_plan
Daten      60% im_plan
Themen     2 P1 offen
Team       3/5 right-person-right-seat
Aufgaben   1 ueberfaellig

Overall: SOLID mit Aufmerksamkeits-Punkten
```

## Guardrails

- **NIEMALS schreiben.** Dieser Skill ist read-only.
- **Graceful degradation.** Wenn Daten fehlen: Guidance + Skill-Empfehlung.
- **Pro Sektion 5-10 Zeilen.** Snapshot, kein Report. Wenn User Details will: zugehoerigen Skill triggern.
- **Niemals em-dashes.**

## Verknuepfte Skills

Liest aus:
- `aos-vision`
- `aos-90day-goals`
- `aos-scoreboard`
- `aos-issue-fixing`
- `aos-people-review`
- `aos-teamaufstellung`
- `aos-tasks`
- `aos-markt-kalender`

Schreibt nichts.
