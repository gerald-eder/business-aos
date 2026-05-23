---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-issue-fixing
description: Use when user asks for "Issue loesen", "Problem entwirren", "Themen-Liste anzeigen", "neues Thema", "diskutieren und loesen", "wir haben ein Problem", "5-Whys auf X", "Thema schliessen", "Thema {x} markieren als geloest". Implements the Identify-Discuss-Solve 3-stage process. Writes to "ISSUES/open/" then moves to "ISSUES/resolved/".
---

# Issue-Loesen-Skill

Strukturiertes 3-Stufen-Verfahren zum Loesen von Problemen. Identify (Wurzel finden via 5-Whys) -> Discuss (Perspektiven sammeln) -> Solve (mindestens eine Aufgabe mit Owner + Faelligkeit). Jedes Thema bekommt eine Wurzel, eine fokussierte Diskussion, und eine Aktion.

## Trigger

User sagt: "Issue loesen", "Problem entwirren", "Themen-Liste", "neues Thema", "wir haben ein Problem", "Identify-Discuss-Solve auf X", "5-Whys auf Y", "Thema schliessen", "geloest markieren", "was sind offene Themen".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `ISSUES/open/thema-NNN-{slug}.md` | Offene Themen |
| `ISSUES/resolved/thema-NNN-{slug}.md` | Geloeste Themen (Archiv) |
| `ISSUES/in-progress/` | In Bearbeitung |
| `ISSUES/wontfix/` | Verworfen |

## Thema-File-Format

```yaml
---
note-type: thema
id: thema-001
title: "Onboarding ist zu langsam"
priority: 1          # 1 (kritisch) - 5 (nice-to-have)
category: prozess    # team | prozess | daten | vision | umsetzung
ids_stage: identifiziert  # identifiziert | diskutiert | geloest
created: 2026-02-06
owner: gerald        # wer treibt die Loesung
---

# Onboarding ist zu langsam

## Genanntes Problem

Was der Initiator sagt. Symptom-Ebene.

## Wurzel (5-Whys)

1. Warum laeuft das? -> Antwort 1
2. Warum dann das? -> Antwort 2
3. Was verursacht das? -> Antwort 3
4. ... bis Wurzel erreicht (meist 3-5 Stufen)

**Echte Wurzel:** [...]

## Diskussion

Pro Teilnehmer eine Perspektive. Verbatim oder close paraphrase.

## Loesung

Mindestens eine Aufgabe:

- [ ] Aktion (Owner) - Faellig YYYY-MM-DD

## Notizen

Datierter Verlauf.
```

**Priority-Stufen:**
- `1` Kritisch, zuerst loesen
- `2` Hoch, bald loesen
- `3` Mittel, wenn Zeit erlaubt
- `4` Niedrig, wenn Kapazitaet
- `5` Nice-to-have

**Kategorien (5 Typen, neutralisiert):**
- `team` - right person, right seat
- `prozess` - Systeme, Workflows, Effizienz
- `daten` - Metrics, Reporting, Info-Luecken
- `vision` - Alignment mit Vision, Sweet-Spot
- `umsetzung` - Execution, Accountability, Follow-Through

**IDS-Stufen:**
- `identifiziert` - Wurzel gefunden, noch nicht diskutiert
- `diskutiert` - Perspektiven da, noch nicht geloest
- `geloest` - Aufgaben angelegt, File nach `resolved/`

**File-Naming:** `thema-NNN-slug.md`.

## Modi

### Modus A: Themen-Liste

User fragt nach offenen Themen.

1. Read alle Files in `ISSUES/open/`. Parse Frontmatter.
2. Sortiert nach Priority (1 zuerst), dann Created-Datum:

```
Offene Themen (6 total):
P1  thema-003  Onboarding zu langsam      [prozess]      identifiziert
P1  thema-007  Key-Account churned         [team]         diskutiert
P2  thema-001  Reporting-Luecken           [daten]        identifiziert
P3  thema-005  Marketing-Spend misaligned  [vision]       identifiziert
P4  thema-002  Office WiFi unzuverlaessig  [prozess]      identifiziert
P5  thema-008  Team-Foto auf Webseite      [prozess]      identifiziert
```

Wenn leer: "Keine offenen Themen. Saubere Crew. Neues anlegen wenn was hochkommt."

### Modus B: Thema anlegen (Identify)

**Schritt 1.** Frage: "Was ist das Thema? Kurzer Titel."

**Schritt 2.** 5-Whys Wurzel suchen.

Niemals erste Antwort als Wurzel akzeptieren. Symptom != Ursache.

1. "Warum laeuft das?" -> Antwort
2. "Warum dann das?" -> Antwort
3. "Was verursacht das?" -> Antwort
4. ... bis Wurzel klar (typisch 3-5 Stufen)

Beide festhalten: das genannte Problem UND die Wurzel.

**Schritt 3.** Klassifizieren.

Kategorie fragen oder vorschlagen: team / prozess / daten / vision / umsetzung.

**Schritt 4.** Priority setzen. 1-5.

**Schritt 5.** Owner zuweisen. Eine Person die die Loesung treibt.

**Schritt 6.** ID generieren. Scan `ISSUES/open/` + `resolved/`. Hoechste `thema-NNN` + 1.

**Schritt 7.** File schreiben in `ISSUES/open/`. Diff zeigen, Approval.

### Modus C: Thema diskutieren (Discuss)

Wenn User sagt "lass das diskutieren" oder es im Wochenmeeting drankommt.

**Schritt 1.** Read das Thema-File.

**Schritt 2.** Diskussion sammeln. Pro Teilnehmer:
- "{Name}, deine Perspektive auf das Thema?"
- Aufnehmen als close paraphrase.

**Schritt 3.** Update File. `ids_stage: diskutiert`. Discussion-Sektion fuellen.

### Modus D: Thema loesen (Solve)

**Schritt 1.** Read das Thema-File. Auf `diskutiert`-Stage.

**Schritt 2.** Frage: "Was ist die Aktion? Welche Aufgabe(n) loesen das?"

Pro Aufgabe sammle:
- Aktion (mit Verb beginnen: "Senden", "Reviewn", "Implementieren")
- Owner (eine Person)
- Faelligkeit (default 7 Tage)

Mindestens eine Aufgabe. Validate gegen `DOCUMENTATION/aufstellung.md` dass Owner zum Seat passt.

**Schritt 3.** Aufgaben in `TODOS/open/` anlegen (via Skill `aos-tasks` oder direkt). Source-Tag: `from-thema-NNN`.

**Schritt 4.** Update Thema-File. `ids_stage: geloest`. Loesung-Sektion mit Aufgaben-Links.

**Schritt 5.** File move: `ISSUES/open/thema-NNN-slug.md` -> `ISSUES/resolved/thema-NNN-slug.md`.

Reminder: "Git commit nicht vergessen."

### Modus E: Thema verwerfen (Wontfix)

**Schritt 1.** Begruendung sammeln (1-3 Saetze). Wer entschieden hat, warum.

**Schritt 2.** Move zu `ISSUES/wontfix/`. Begruendung in Notizen.

## Output-Format

- **List:** sortierte Themen-Tabelle.
- **Create:** Thema-File mit Frontmatter + 5-Whys + Klassifikation.
- **Discuss:** Update File mit Perspektiven.
- **Solve:** Update File mit Aufgaben + Move nach `resolved/`.

## Guardrails

- **Niemals erste-Antwort als Wurzel.** Mindestens 3 Whys.
- **Keine Loesung ohne mindestens eine Aufgabe.** Solve braucht Owner + Faelligkeit.
- **Eine Person als Owner.** Geteilte Ownership ist nicht.
- **Move statt Loeschen.** Geloeste Themen bleiben im Archiv. History.
- **Priority-Schwellen pruefen.** 1-5. Nicht 6.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-weekly-scorecard-meeting` - Sektion 6 (Themen-Loesung) nutzt diesen Skill
- `aos-tasks` - generierte Aufgaben aus Solve
- `aos-scoreboard` - persistente Off-Track Metric -> Thema
- `aos-90day-goals` - persistente Off-Track Ziele -> Thema
- `aos-people-review` - person-bezogene Themen
- `aos-teamaufstellung` - Seat-Owner-Validation
