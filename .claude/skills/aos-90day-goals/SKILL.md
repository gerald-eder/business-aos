---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-90day-goals
description: Use when user asks for "90-Day-Ziele setzen", "Quartals-Ziele definieren", "90er", "Ziele tracken", "Quartals-Review", "Ziele scoren", "wie laufen unsere 90er", "Was machen wir die naechsten 90 Tage". Manages 3-7 priorities per person per quarter. Three modes: setting (start of quarter), tracking (weekly), scoring (end of quarter, binary). Writes to "90-DAY-GOALS/current/" or archive.
---

# 90-Day-Goals-Skill

Verwaltet die 3-7 wichtigsten Prioritaeten der naechsten 90 Tage. Jedes Ziel hat genau einen Owner, ein messbares Ergebnis, und einen Faelligkeitstermin am Quartalsende.

## Trigger

User sagt: "90-Day-Ziele setzen", "Quartals-Ziele", "90er definieren", "Ziele tracken", "Wie laufen unsere 90er", "Quartals-Scorecard", "Ziele scoren", "Ende-Quartal-Review", "Neue Ziele anlegen".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`
- Quartalsende: !`python3 -c "import datetime as d; t=d.date.today(); q=(t.month-1)//3; ends=[(3,31),(6,30),(9,30),(12,31)]; m,dd=ends[q]; print(d.date(t.year,m,dd))"`

## Daten-Folder

| File | Zweck |
|---|---|
| `90-DAY-GOALS/current/ziel-NNN-{slug}.md` | Laufende Ziele |
| `90-DAY-GOALS/archive/YYYY-QN/` | Abgeschlossene Quartale |
| `DOCUMENTATION/vision-traction.md` | 1-Jahres-Plan (fuer Alignment-Check) |
| `DOCUMENTATION/aufstellung.md` | Aufstellung (Seat-Owner-Validation) |

## Ziel-File-Format

```yaml
---
note-type: 90day-ziel
id: ziel-001
title: "Beta-Programm starten"
owner: gerald
quarter: 2026-Q2
status: im_plan    # im_plan | ausserhalb_plan | fertig | verworfen
created: 2026-04-01
due: 2026-06-30
tags: [90-day-goal]
# Optional Meilensteine (strukturiert mit Faelligkeiten):
# milestones:
#   - title: "Beta-Invitation-System gebaut"
#     due: 2026-04-15
#     status: todo
# Optional Anhaenge:
# attachments:
#   - path: "90-DAY-GOALS/current/spec.pdf"
#     label: "Beta-Spec"
---

# {Titel}

## Messbares Ergebnis

Was heisst "fertig"? Spezifisch genug dass jemand Drittes verifizieren koennte.

## Meilensteine

- [ ] Erster Meilenstein
- [ ] Zweiter Meilenstein
- [ ] Dritter Meilenstein

## Notizen

Fortschritt, Blocker, Kontext pro Woche hier.
```

**Status-Werte:**
- `im_plan` - laeuft nach Plan
- `ausserhalb_plan` - hinten oder at-risk
- `fertig` - erledigt (nur End-of-Quartal setzen)
- `verworfen` - nicht mehr Prio (nur End-of-Quartal setzen)

**File-Naming:** `ziel-NNN-slug.md`. NNN = zero-padded sequentielle ID. Slug = Titel lowercase, Bindestriche, keine Umlaute.

## Modi

### Modus A: Ziele setzen (Start des Quartals)

**Schritt 1.** Frage Quartal ab oder nutze laufendes. Wenn fuer vergangenes Quartal: warnen.

**Schritt 2.** Read parallel:
- `DOCUMENTATION/vision-traction.md` (1-Jahres-Plan)
- `90-DAY-GOALS/current/` (bestehende Ziele)
- `DOCUMENTATION/aufstellung.md` (Seat-Owner)

**Schritt 3.** Pro Ziel sammle:
1. **Titel** kurz und spezifisch
2. **Owner** eine Person (niemals geteilt)
3. **Messbares Ergebnis** was heisst fertig
4. **2-4 Meilensteine**
5. **Optional Meilensteine mit Faelligkeit** Frage: "Faelligkeitsdaten zu Meilensteinen?" Wenn ja: title, due (YYYY-MM-DD), status (default todo). Mehr als 7 Meilensteine: Warnen.
6. **Optional Anhaenge** Frage: "Supporting Docs?"

**Schritt 4.** Validate:
- **3-7 Ziele pro Person.** Weniger als 3: fragen ob mehr noetig. Mehr als 7: Flag "zu viele Ziele fuer {person}".
- **Alignment.** Jedes Ziel sollte auf ein 1-Jahres-Ziel zeigen. Flag wenn nicht.
- **Faelligkeit.** Letzter Tag des Quartals.
- **Seat-Alignment.** Cross-check gegen Aufstellung. Wenn Owner nicht zu Seat passt: flag.

**Schritt 5.** ID generieren. Scan `90-DAY-GOALS/current/`. Hoechste `ziel-NNN` + 1. Wenn leer: `ziel-001`.

**Schritt 6.** File schreiben. Vorher User-Diff zeigen. Frage: "Anlegen?"

**Schritt 7.** Wiederholen oder Summary anzeigen:

| Ziel | Owner | Faellig |
|---|---|---|
| Beta-Programm | gerald | 2026-06-30 |

### Modus B: Tracking (woechentlich)

**Schritt 1.** Read alle Files in `90-DAY-GOALS/current/`. Parse Frontmatter.

**Schritt 2.** Status-Tabelle:

| Ziel | Owner | Status | Meilensteine | Notes |
|---|---|---|---|---|
| Beta-Programm | gerald | im_plan | 2/3 fertig | im Plan |
| VP Sales | anna | ausserhalb_plan | 0/4 (1 ueberfaellig) | keine Kandidaten |

**Meilenstein-Berechnung:**
- Frontmatter-`milestones`-Array vorhanden: zaehle `status: done` vs total. "N/M fertig". Ueberfaellig (due in der Vergangenheit + nicht done): "N/M (X ueberfaellig)".
- Sonst: Markdown-Checkliste in Body parsen (`[x]` vs `[ ]`).

**Anhaenge:** Wenn `attachments`-Array, unter Tabelle anzeigen.

**Schritt 3.** Status-Update. Wenn ein Ziel-Status sich aendert: Diff zeigen, Approval, Notiz mit Datum in Notes-Sektion.

### Modus C: Scoring (Ende des Quartals)

**Schritt 1.** Read alle in `90-DAY-GOALS/current/`.

**Schritt 2.** Pro Ziel: **"Fertig oder nicht fertig?"** Binaer. Kein partial credit.
- Update Status zu `fertig` oder `verworfen`.

**Schritt 3.** Diff zeigen, Approval pro Status-Change.

**Schritt 4.** Quartals-Scorecard:

```
Q1 2026 - 90-Day-Goal-Scorecard
Fertig: 4/6 (67%)
Target: 80%+

[OK] Beta-Programm (gerald)
[OK] VP Sales (anna)
[OK] CRM-Implementation (lukas)
[X] Onboarding-Redesign (gerald) - verworfen
[OK] ISO-Cert (sarah)
[X] Partner-Programm (gerald) - verworfen
```

Unter 80%: "Unter Target. Wars zu ambitioniert oder Execution-Probleme? Thema fuer naechstes Wochenmeeting."

**Schritt 5.** Archive. Move files von `90-DAY-GOALS/current/` nach `90-DAY-GOALS/archive/YYYY-QN/`.

## Guardrails

- **Immer Diff zeigen vor Write.** Niemals Ziel-File ohne Approval modifizieren.
- **Ein Owner pro Ziel.** Wenn User mehrere zuweist: erklaeren, in mehrere Ziele splitten.
- **3-7 pro Person.** Warn, nicht block.
- **Binary scoring nur.** Kein "halb fertig", kein Prozent.
- **Meilenstein-Status-Werte:** nur `todo`, `in_progress`, `done`.
- **Quartal-Grenzen respektieren.** Ziel in `2026-Q1/` gehoert nicht in Q2. Neues Ziel anlegen, altes archivieren.
- **V/TO-Crossref.** Beim Setzen: 1-Jahres-Plan vergleichen. Wenn Misalignment: `aos-vision` empfehlen.
- **ID-Eindeutigkeit.** Immer existing files scannen.
- **Niemals em-dashes.** Punkte, Kommas, Doppelpunkte.

## Verknuepfte Skills

- `aos-vision` - 1-Jahres-Plan als Quelle
- `aos-weekly-scorecard-meeting` - liest Ziele in Sektion 3 (90-Day Goal Review)
- `aos-1on1` - referenziert Ziel-Progress im 1-on-1
- `aos-annual-review` - End-Q4-Scoring + Q1-Setup
- `aos-quarterly-sprint-plan` - End-Quartal-Scoring + Next-Quartal-Setup
- `aos-tasks` - Meilensteine generieren To-Dos im Wochenmeeting

## Read-Only-Prinzip

Andere Skills lesen `90-DAY-GOALS/`. **Nur dieser Skill schreibt dorthin.** Single Source of Truth fuer Quartals-Prioritaeten.
