---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-tasks
description: Use when user asks for "Aufgaben anzeigen", "Was steht offen", "Aufgabe anlegen", "Aufgabe abhaken", "Aufgabe markieren als erledigt", "Wochenliste", "ueberfaellig", "Completion-Rate", "Meine Aufgaben", "Wochen-Top-Fokus". Manages concrete actions with owner, due date, source. Target completion-rate 90%+ pro Woche. File-per-task with folder-as-status.
---

# Aufgaben-Skill

Verwaltet die konkreten Aktionen die zwischen Meetings und Execution liegen. Jede Aufgabe hat genau einen Owner, ein Faelligkeitsdatum, und eine Source. Crew-Target: 90%+ Completion-Rate pro Woche.

## Trigger

User sagt: "Aufgaben", "Was steht offen", "Was ist heute auf meiner Liste", "Aufgabe anlegen", "Neue Aufgabe", "Aufgabe abhaken", "fertig markieren", "Aufgabe X erledigt", "ueberfaellig", "Completion-Rate", "Wochenliste", "Top-Fokus diese Woche", "Was hatten wir letzte Woche".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `TODOS/open/aufgabe-NNN-{slug}.md` | Offen |
| `TODOS/in-progress/` | In Bearbeitung |
| `TODOS/done/` | Fertig |
| `TODOS/cancelled/` | Storniert |
| `TODOS/YYYY-WNN.md` | Wochen-Top-Fokus (kurierte Subset, Wikilinks zu TODOS) |

## Aufgabe-File-Format

```yaml
---
id: aufgabe-001
title: "Proposal an Acme schicken"
owner: gerald
due: 2026-02-20
source: weekly-scorecard-meeting   # weekly-scorecard-meeting | issue-loesung | 1on1 | adhoc
created: 2026-02-13
completed_on:           # gefuellt beim Abhaken
---

# {Titel}

## Kontext

Warum noetig. Worauf bezieht es sich.

## Notizen

Verlauf, Updates.
```

**Status:** Folder-Location. Move = Status-Change. Frontmatter trackt nicht den Status.

**Source-Werte:**
- `weekly-scorecard-meeting` - erzeugt im Wochenmeeting Sektion 7
- `issue-loesung` - aus Identify-Discuss-Solve
- `1on1` - aus 1-on-1
- `adhoc` - ausserhalb Meeting

**Ueberfaellig:** `due` < heute AND in `open/` oder `in-progress/`. Wird berechnet, nicht gespeichert.

**File-Naming:** `aufgabe-NNN-slug.md`. NNN sequentiell.

## Modi

### Modus A: List

User fragt was offen ist.

**Schritt 1.** Read alle Files in `TODOS/open/` + `TODOS/in-progress/`. Parse Frontmatter.

Wenn leer: "Keine offenen Aufgaben. Saubere Crew. Use diesen Skill oder Wochenmeeting/Issue-Loesung um neue anzulegen."

**Schritt 2.** Filter. Default: nur `open/` + `in-progress/`. Wenn "show completed": `done/` inkludieren.

**Schritt 3.** Ueberfaellig berechnen.
- `due` < heute: ueberfaellig, Tage zaehlen.
- `due` = heute: "heute faellig".
- `due` > heute: Tage uebrig zeigen.

30+ Tage ueberfaellig: Warnung. Diskutieren oder neu committen.

**Schritt 4.** Display gruppiert nach Owner, sortiert nach Faelligkeit:

```
Offene Aufgaben (7 total, 2 ueberfaellig)

Gerald (3 Aufgaben):
  aufgabe-003  Proposal schicken           faellig 20.02.  3 Tage uebrig
  aufgabe-007  Hiring-Pipeline reviewn     faellig 18.02.  1 Tag uebrig
  aufgabe-001  Onboarding-Doc updaten      faellig 10.02.  ! 4 Tage ueberfaellig

Anna (2 Aufgaben):
  aufgabe-005  Dashboard-Report fixen      faellig 22.02.  8 Tage uebrig
  aufgabe-004  Vendor-Call schedulen       faellig 15.02.  heute faellig

Lukas (2 Aufgaben):
  aufgabe-006  Q2-Budget drafted           faellig 28.02.  14 Tage uebrig
  aufgabe-002  Partnership-Agreement       faellig 12.02.  ! 2 Tage ueberfaellig
```

**Schritt 5.** Summary:

```
Total offen: 7
Heute faellig: 1
Ueberfaellig: 2 (Gerald 1, Lukas 1)
```

### Modus B: Create

**Schritt 1.** Pro Aufgabe sammle:
1. **Titel** mit Verb starten: "Senden", "Reviewn", "Implementieren"
2. **Owner** eine Person
3. **Faelligkeit** YYYY-MM-DD. Default 7 Tage.
4. **Source** weekly-scorecard-meeting / issue-loesung / 1on1 / adhoc
5. **Kontext** 1-2 Saetze warum

**Schritt 2.** ID generieren. Scan `TODOS/*/`. Hoechste `aufgabe-NNN` + 1.

**Schritt 3.** Validate.
- **Owner ist eine Person.** Nicht geteilt.
- **Faelligkeit ist realistisch.** Nicht 6 Monate in der Zukunft (das ist ein Projekt, kein Task).
- **Titel ist aktion-orientiert.** Wenn vage: praezisieren.

**Schritt 4.** Write `TODOS/open/aufgabe-NNN-slug.md`. Diff zeigen.

### Modus C: Complete

**Schritt 1.** User sagt: "Aufgabe X erledigt" oder "fertig markieren aufgabe-NNN".

**Schritt 2.** Read File. Set `completed_on: today`. Move von `open/` oder `in-progress/` nach `done/`.

**Schritt 3.** Wenn aus `weekly-scorecard-meeting`-Source: notieren fuer naechste Wochen-Completion-Rate.

### Modus D: Cancel

**Schritt 1.** Begruendung (1-2 Saetze).

**Schritt 2.** Move nach `cancelled/`. Begruendung in Notizen.

### Modus E: Wochenliste

Curated Subset der wichtigsten Aufgaben fuer die laufende Woche.

**Schritt 1.** Read alle in `TODOS/open/` + `in-progress/`. Sortiert nach Faelligkeit.

**Schritt 2.** User waehlt: "Welche kommen auf die Wochenliste?" Typisch 5-10.

**Schritt 3.** Write `TODOS/YYYY-WNN.md` mit Wikilinks:

```markdown
---
note-type: weekly-todos
week: 2026-W07
created: 2026-02-13
---

# Top-Fokus Woche 07

1. [[TODOS/open/aufgabe-003-proposal-schicken]] - faellig 20.02. (gerald)
2. [[TODOS/open/aufgabe-005-dashboard-fixen]] - faellig 22.02. (anna)
...

## Notizen Wochen-Anfang

Was ist diese Woche der Erfolg.
```

### Modus F: Completion-Rate

**Schritt 1.** Read letzte Woche TODOS file.

**Schritt 2.** Pro referenzierte Aufgabe: pruefen ob jetzt in `done/`.

**Schritt 3.** Rate berechnen: done / total. Target 90%+.

```
Completion-Rate Woche 06: 6/8 (75%)
- Gerald: 3/3 (100%) [OK]
- Anna: 2/3 (67%) - 1 ueberfaellig
- Lukas: 1/2 (50%) - 1 verschoben
```

Unter 90%: Thema fuer naechstes Wochenmeeting Sektion 5.

## Guardrails

- **Folder-as-Status.** Frontmatter-`status:` wird nicht gepflegt. Move = Status.
- **Ein Owner.** Niemals geteilt.
- **Spezifischer Titel.** Mit Verb. Wenn vague: praezisieren.
- **Realistische Faelligkeit.** Multi-Monat-Aufgaben sind Projekte (`PROJECTS/`).
- **Source nicht inferieren.** Wenn unklar: fragen.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-weekly-scorecard-meeting` - erzeugt Aufgaben in Sektion 7, prueft Completion in Sektion 5
- `aos-issue-fixing` - erzeugt Aufgaben aus Solve-Stage
- `aos-1on1` - erzeugt Aufgaben aus 1-on-1
- `aos-90day-goals` - Meilensteine generieren Aufgaben
