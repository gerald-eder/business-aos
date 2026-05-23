---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-org-checkup
description: Use when user asks for "Org-Checkup", "Organisations-Gesundheit messen", "Six-Components-Score", "Team-Health-Assessment", "20-Fragen-Check", "wie gesund ist die Firma", "Checkup-Historie", "Score die Saeulen", "Alignment-Gap". 20-Frage Assessment ueber Six Key Components (Vision / Team / Daten / Themen / Prozess / Umsetzung). Each Crew-Member rates 1-5. Quarterly or semi-annually. Writes to "DOCUMENTATION/checkups/YYYY-MM-DD.md".
---

# Org-Checkup-Skill

20-Fragen-Assessment der Organisations-Gesundheit ueber die 6 Saeulen. Jeder Crew-Member rated 1-5. Scores pro Saeule + Overall. Quartalsweise oder halbjaehrlich. Misst Alignment-Gaps.

**Nicht fuer:** Einzel-Crew-Evaluation (`aos-people-review`), Vision-Refresh (`aos-annual-review`), Ziel-Setting (`aos-quarterly-sprint-plan`).

## Trigger

User sagt: "Org-Checkup", "Organisations-Gesundheit", "20-Fragen-Check", "Six-Components-Score", "Team-Health-Assessment", "wie gesund ist die Firma", "Checkup-Historie", "Alignment-Gap".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `DOCUMENTATION/checkups/YYYY-MM-DD.md` | Checkup-Result-File pro Session |
| `DOCUMENTATION/vision-traction.md` | Vision-Context (read) |
| `DOCUMENTATION/aufstellung.md` | Team-Struktur (read) |
| `90-DAY-GOALS/` | Umsetzung-Context |
| `SCORECARD/` | Daten-Context |
| `PEOPLE/` | Team-Context |
| `ISSUES/` | Themen-Context |

## Checkup-File-Format

```yaml
---
note-type: org-checkup
date: 2026-02-15
participants:
  - name: gerald
    ratings: [5, 4, 5, 4, 3, 4, 3, 4, 5, 4, 5, 4, 4, 5, 4, 3, 4, 5, 4, 3]
  - name: anna
    ratings: [4, 5, 4, 5, 4, 3, 4, 5, 4, 5, 4, 5, 5, 4, 5, 4, 3, 4, 5, 4]
status: complete   # in_progress | complete
overall_score: 4.2
component_scores:
  vision: 4.3
  team: 4.1
  daten: 4.0
  themen: 4.5
  prozess: 3.5
  umsetzung: 4.3
---
```

**Ratings-Array:** 20 Integers (1-5), index 0 = Frage 1, index 19 = Frage 20. `null` fuer nicht-beantwortet.

## Die 20 Standard-Fragen

### Vision (Fragen 1-6)

| Nr | Frage |
|---|---|
| 1 | Wir haben eine klare Vision schriftlich, kommuniziert, geteilt von allen. |
| 2 | Unsere Kernwerte sind klar. Wir heuern, reviewen, belohnen, feuern danach. |
| 3 | Unser Sweet-Spot (Antrieb + Nische) ist klar, alle alignen. |
| 4 | 10-Jahres-Ziel ist klar, kommuniziert, geteilt. |
| 5 | Zielmarkt ist klar, Marketing ist fokussiert. |
| 6 | 3 Alleinstellungsmerkmale sind klar, Marketing kommuniziert sie. |

### Team (Fragen 7-10)

| Nr | Frage |
|---|---|
| 7 | Aufstellung definiert die richtige Struktur, jeder Sitz hat 5 klare Rollen. |
| 8 | Jeder Crew-Member ist right-person (Kernwerte) und right-seat (VWK). |
| 9 | Wir fuehren formale Quartals-1on1s mit jedem Direct-Report. |
| 10 | Wir handhaben People-Issues schnell, nicht weichgespuelt. |

### Themen (Fragen 11-12)

| Nr | Frage |
|---|---|
| 11 | Wir haben eine offene Themen-Liste, die wir nutzen. |
| 12 | Wir nutzen Identify-Discuss-Solve konsistent, Themen werden geloest. |

### Umsetzung (Fragen 13-15)

| Nr | Frage |
|---|---|
| 13 | Jeder Crew-Member hat 3-7 Quartals-90-Day-Ziele, mit messbarem Outcome. |
| 14 | Wir haben woechentliche Tactical-Meetings mit der 7-Sektionen-Agenda. |
| 15 | Aufgaben werden mit Owner und Faelligkeit erfasst, Wochen-Completion >= 90%. |

### Prozess (Frage 16)

| Nr | Frage |
|---|---|
| 16 | Unsere Kern-Prozesse sind dokumentiert, vereinfacht, und werden von allen befolgt. |

### Daten (Fragen 17-20)

| Nr | Frage |
|---|---|
| 17 | Wir haben ein Scoreboard mit 5-15 Wochen-Metriken. |
| 18 | Jede Metric hat einen Owner und ein klares Ziel. |
| 19 | Wir loggen Wochen-Werte konsistent. |
| 20 | Wir managen Trends und Off-Track-Metrics aktiv. |

## Rating-Guide

- **5** Strong - laeuft konsistent + sichtbar
- **4** Good - im Plan, gelegentliche Luecken
- **3** Needs Attention - tlw da, tlw fehlt
- **2** Weak - kaum vorhanden, viel Luecke
- **1** Missing - existiert praktisch nicht

## Modi

### Modus A: Checkup fuehren

**Schritt 1.** Setup:
- Datum (default heute).
- Teilnehmer abfragen.
- File anlegen mit `status: in_progress`.

**Schritt 2.** Pro Teilnehmer:
- Alle 20 Fragen abklappern.
- Pro Frage: Rating 1-5 + optional 1-Zeilen-Kommentar.
- Speichern als Array.

**Schritt 3.** Component-Scores berechnen (Avg der zugehoerigen Fragen pro Saeule):

```python
vision = avg(ratings[0:6])         # Fragen 1-6
team = avg(ratings[6:10])           # Fragen 7-10
themen = avg(ratings[10:12])        # Fragen 11-12
umsetzung = avg(ratings[12:15])     # Fragen 13-15
prozess = ratings[15]               # Frage 16
daten = avg(ratings[16:20])         # Fragen 17-20
```

Cross-participant Avg pro Saeule.

**Schritt 4.** Overall-Score: Avg aller 20 Fragen ueber alle Teilnehmer.

**Schritt 5.** Component-Tabelle + Visualization:

```
Org-Checkup 2026-02-15 (2 Teilnehmer)

Saeule        Score   Rating
Vision        4.3     [OK] Good
Team          4.1     [OK] Good
Daten         4.0     [OK] Good
Themen        4.5     [OK] Good
Prozess       3.5     [!] Needs Attention
Umsetzung     4.3     [OK] Good

Overall: 4.2 [OK] Good
```

**Schritt 6.** Alignment-Gaps. Pro Frage: Spread zwischen Teilnehmern. Wenn > 2 Punkte: flag.

```
Alignment-Gaps (Spread > 2):
Frage 8 "right-person/right-seat":
  gerald: 5
  anna: 2
  Spread: 3 - bringen wir in naechstes Wochenmeeting.
```

**Schritt 7.** Aktionen:
- Saeule < 3.0: Pflicht-Thema in `ISSUES/open/` via `aos-issue-fixing`.
- Saeule 3.0-3.9: Schwacher Bereich, in naechster Quartalsplanung adressieren.
- Alignment-Gaps: in naechstes Wochenmeeting Sektion 6.

**Schritt 8.** File schreiben mit `status: complete`. Diff zeigen.

### Modus B: Historie

User sagt "Checkup-Historie".

**Schritt 1.** Glob `DOCUMENTATION/checkups/*.md`. Sort nach Datum.

**Schritt 2.** Trend-Tabelle Saeulen ueber Zeit:

```
Org-Checkup-Trend
              2025-08  2025-11  2026-02
Vision        3.5      4.0      4.3   trend up
Team          3.8      4.0      4.1   trend up
Daten         3.0      3.5      4.0   trend up
Themen        4.0      4.3      4.5   trend up
Prozess       2.5      3.0      3.5   trend up (slow)
Umsetzung     4.0      4.2      4.3   trend up

Overall       3.5      3.8      4.2   trend up
```

**Schritt 3.** Patterns flaggen:
- Saeule die ueber 2+ Checkups < 3.5 ist: chronisches Problem.
- Saeule trending down: review warum.

### Modus C: Compare

User sagt "Compare letzte Checkups".

**Schritt 1.** Read letzten 2 Files.

**Schritt 2.** Diff pro Saeule + pro Frage. Insbesondere wer von welcher Bewertung auf was gewechselt ist.

## Guardrails

- **20 Fragen exakt.** Nicht erfinden, nicht auslassen.
- **Pro Teilnehmer alle 20.** Wenn Teilnehmer abbricht: `null` lassen.
- **Rating ist 1-5 Integer.** Keine Komma-Werte.
- **Component-Mapping konstant.** Vision = 1-6 etc.
- **Alignment-Gaps explicit machen.** Spread > 2 = Thema.
- **Quartalsweise oder halbjaehrlich.** Nicht monatlich. Sonst keine Bewegung erkennbar.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-vision` - Source fuer Vision-Saeule
- `aos-teamaufstellung` - Source fuer Team-Saeule
- `aos-scoreboard` - Source fuer Daten-Saeule
- `aos-issue-fixing` - Source fuer Themen-Saeule
- `aos-playbooks` - Source fuer Prozess-Saeule
- `aos-90day-goals` - Source fuer Umsetzung-Saeule
- `aos-people-review` - referenziert in Team-Fragen