---
name: aos-jahresplanung
description: Use when user asks for "Jahresplanung", "Jahres-Offsite", "naechstes Jahr planen", "Year-in-Review", "Vision-Refresh fuers Jahr", "Strategie-Wochenende", "Jahres-Review {year}". The most comprehensive yearly session (typical 2-day offsite). Refresh the Vision, review outgoing year, set new 1-Year Plan, establish Q1 90-Day-Ziele. Writes to "BIG5-MEETINGS/jahresplanung/YYYY.md".
---

# Jahresplanung-Skill

Das umfangreichste Jahres-Meeting (typisch 2-Tage Offsite). Vision-Refresh, Year-in-Review, neuer 1-Jahres-Plan, Q1-Ziele.

## Trigger

User sagt: "Jahresplanung", "Jahres-Offsite", "naechstes Jahr planen", "Year-in-Review", "Vision-Refresh", "Jahres-Review {Jahr}", "Strategie-Wochenende".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`

## Daten-Folder

| File | Zweck |
|---|---|
| `BIG5-MEETINGS/jahresplanung/YYYY.md` | Session-Notes (eine pro Jahr) |
| `DOCUMENTATION/vision-traction.md` | V/TO (read + update bei Refresh) |
| `90-DAY GOALS/current/` + `archive/` | Ziele fuer Year-in-Review-Scoring |
| `SCOREBOARD/_weekly/` | Wochen-Daten (Trend-Analyse) |
| `SCOREBOARD/metrics.md` | Metric-Definitionen |
| `05-ISSUE LIST/open/` | Long-Term Themen-Liste |
| `05-ISSUE LIST/resolved/` | Geloeste Themen (Count fuer Year-Summary) |
| `DOCUMENTATION/aufstellung.md` | Aufstellung (Org-Checkup) |
| `PEOPLE/` | People-Analyzer-Daten |

## 7-Sektionen-Agenda (2 Tage)

| Nr | Sektion | Fokus |
|---|---|---|
| 1 | Year-in-Review | Q4-Ziele scoren, Jahres-Scoreboard-Trends, Wins celebraten |
| 2 | Vision-Refresh | 3-Jahres-Bild updaten, neuer 1-Jahres-Plan mit messbaren Zielen |
| 3 | Themen-Sweep | Long-Term Themen via Identify-Discuss-Solve weg |
| 4 | Org-Checkup | Aufstellung reviewn, People-Analyzer fuer alle |
| 5 | Q1-Ziele setzen | Erstes-Quartal-Ziele aligned mit neuem 1-Jahres-Plan |
| 6 | Scoreboard updaten | Wochen-Metriken reviewn und updaten fuer neues Jahr |
| 7 | Schluss | Kern-Entscheidungen, Kaskaden-Botschaften, naechste Schritte |

## Year-Determination

- **In Q4 (Okt-Dez):** "Naechstes Jahr" = current+1. "Outgoing" = current.
- **In Q1 (Jan-Mar):** "Naechstes Jahr" = current. "Outgoing" = current-1.
- **Q2-Q3 (Mai-Sep):** Warnung: Jahresplanung gehoert ans Q4/Q1-Boundary. Welches Jahr planen?

## Kern-Prinzipien

- **Reviewt das KOMPLETTE Vision-Doc.** Nicht nur 1-Jahres-Plan. Alle 8 Sektionen pruefen.
- **10-Jahres-Ziel + Sweet-Spot wechseln selten** (wenn ueberhaupt). Bestaetigen ob noch resonant, kein Druck zu updaten.
- **3-Jahres-Bild updaten** um Fortschritt und Bedingungen zu reflektieren.
- **1-Jahres-Plan komplett neu** jedes Jahr, 3-7 messbare Ziele.
- **Q1-Ziele beim Jahresplanung setzen** aligned mit neuem 1-Jahres-Plan.
- **Alle Crew-Members muessen anwesend sein.** Wenn jemand fehlt: notieren, weitermachen.

## Workflow

### Setup

1. Jahr bestimmen (siehe Year-Determination oben).
2. Anwesende abfragen.
3. File anlegen: `BIG5-MEETINGS/jahresplanung/YYYY.md` mit Frontmatter:

```yaml
---
note-type: jahresplanung
year: 2027
date_start: 2026-12-15
date_end: 2026-12-16
attendees: [gerald, anna, lukas, sarah]
---
```

### Sektion 1: Year-in-Review (3-4 Stunden)

**Q4-Ziele scoren:** `aos-90day-goals` Modus C antriggern fuer Q4-Quartal.

**Jahres-Scoreboard-Trends:** Read alle Files in `SCOREBOARD/_weekly/` des outgoing Jahrs. Pro Metric:
- Jahres-Avg vs Ziel.
- Anzahl Wochen im_plan vs ausserhalb_plan.
- Trends ueber 4 Quartale.

**Themen-Stats:**
- Resolved: count in `05-ISSUE LIST/resolved/` mit Datum im outgoing Jahr.
- Outstanding: count in `05-ISSUE LIST/open/`.

**Wins celebraten:** Top 5-10 Wins des Jahres explicit naming. In `HIGHLIGHTS/{YYYY}-jahres-wins.md` festhalten.

### Sektion 2: Vision-Refresh (3-4 Stunden)

`aos-vision` antriggern mit "Vision review fuer naechstes Jahr".

- Kernwerte: bestaetigen oder updaten.
- Sweet-Spot: bestaetigen.
- 10-Jahres-Ziel: bestaetigen oder rare-case-update.
- Marketing-Strategie: ICP + 3 Alleinstellungsmerkmale + Beweisbarer Prozess + Garantie reviewn.
- 3-Jahres-Bild: updaten basierend auf Fortschritt.
- **1-Jahres-Plan: komplett neu.** 3-7 messbare Ziele die das 3-Jahres-Bild voranbringen.

Write zurueck nach `DOCUMENTATION/vision-traction.md`.

### Sektion 3: Themen-Sweep (1-2 Stunden)

Pro Thema in `05-ISSUE LIST/open/` mit `priority >= 3`:
- Loest sich das von alleine im naechsten Jahr? Ja: lassen.
- Braucht Aktion? `aos-issue-loesen` Modus C/D antriggern.

Long-Term-Themen die seit > 90 Tagen offen sind: explicit angehen oder verwerfen.

### Sektion 4: Org-Checkup (2 Stunden)

`aos-aufstellung` Modus C (Audit) antriggern.

Plus: `aos-people-review` Modus B (Quartals-People-Review) fuer alle Crew.

Findings:
- Leere Sitze: besetzen oder zusammenlegen.
- Under-Bar Personen: Pfad festlegen (Coaching / Sitz-Wechsel / Off-board).
- Aufstellung-Updates: neue Sitze, geaenderte Rollen.

### Sektion 5: Q1-Ziele setzen (2 Stunden)

`aos-90day-goals` Modus A antriggern fuer naechstes Quartal Q1.

Alignment-Check: jedes Q1-Ziel muss zu einem 1-Jahres-Plan-Ziel zeigen. Sonst raus.

3-7 Ziele pro Crew-Member.

### Sektion 6: Scoreboard updaten (1 Stunde)

`aos-scoreboard` Modus A antriggern fuer Metric-Definitionen-Review.

Pro Metric fragen:
- Ist sie noch die richtige Zahl fuer neues Jahr?
- Ist Schwelle noch realistisch?
- Sollten neue Metrics dazu?
- Sollten alte raus?

5-15 Metrics fuer neues Jahr.

### Sektion 7: Schluss (1 Stunde)

Kern-Entscheidungen aus dem Offsite festhalten.

Kaskaden-Botschaften: was muss an die Crew kommuniziert werden?

Naechste Schritte: Q1-Wochenmeetings starten ab welchem Datum, Quartalsplanung Q1 wann.

### File schreiben

Komplettes Jahres-File schreiben. Diff zeigen. Reminder: Git commit.

## Guardrails

- **Reviewt das KOMPLETTE Vision-Doc.** Alle 8 Sektionen.
- **10-Jahres-Ziel braucht starken Grund fuer Update.** Nur wenn fundamentaler Strategie-Shift.
- **1-Jahres-Plan ist neu.** Nicht "leichtes Tweaken vom letzten Jahr".
- **Q1-Ziele aligned mit 1-Jahres-Plan.** Wenn nicht: ausschliessen.
- **2-Tage-Format respektieren.** Nicht versuchen in 4 Stunden zu komprimieren.
- **Alle Crew dabei.** Wenn jemand fehlt: notieren.
- **Save am Ende.** Komplettes File einmal nach Sektion 7.
- **Niemals em-dashes.**

## Verknuepfte Skills

Dieser Skill orchestriert. Triggert andere Skills:

- `aos-vision` (Modus update) fuer Vision-Refresh
- `aos-90day-goals` (Modus C scoring) fuer Q4, (Modus A setting) fuer Q1
- `aos-scoreboard` (Modus A define + Modus C trend)
- `aos-issue-loesen` (Modus C solve) fuer Themen-Sweep
- `aos-aufstellung` (Modus C audit)
- `aos-people-review` (Modus B quartals-review)