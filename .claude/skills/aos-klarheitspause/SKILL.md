---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-klarheitspause
description: Use when user asks for "Klarheitspause", "Klarheitsbreak", "Step-back", "Strategie-Zeit", "Auszeit", "an der Firma arbeiten nicht in der Firma", "auf das grosse Ganze schauen", "reflektieren", "Klarheits-Historie", "Themen die immer wieder kommen". Scheduled time to step away from day-to-day work and think strategically. Unstructured by design. Provides just enough framework to be habitual. Writes to "KLARHEITSPAUSEN/YYYY-MM-DD.md".
---

# Klarheitspause-Skill

Geplante Zeit weg vom Tages-Geschaeft, um strategisch zu denken. "An der Firma arbeiten, nicht in der Firma." Bewusst unstrukturiert. Just-genug Framework um es zur Gewohnheit zu machen ohne ueber-zu-formalisieren.

## Trigger

User sagt: "Klarheitspause", "Klarheitsbreak", "Step-back", "Strategie-Zeit", "Auszeit nehmen", "an der Firma arbeiten nicht in der Firma", "reflektieren ueber die Firma", "log my reflections", "Klarheits-Historie", "welche Themen tauchen wiederholt auf".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `KLARHEITSPAUSEN/YYYY-MM-DD.md` | Notes pro Session |
| `DOCUMENTATION/vision-traction.md` | Vision-Kontext |
| `90-DAY-GOALS/current/` | Aktuelle Ziele |
| `SCORECARD/_weekly/` | Recent Scoreboard |
| `ISSUES/open/` | Offene Themen |
| `DOCUMENTATION/aufstellung.md` | Org-Struktur |

## File-Naming

Datum-basiert: `YYYY-MM-DD.md`.

Wenn schon File fuer heute existiert (z.B. zweite Klarheitspause am Tag): numerischer Suffix `YYYY-MM-DD-2.md`, `-3.md`.

## File-Format

```yaml
---
note-type: klarheitspause
date: 2026-02-14
person: gerald
duration: null      # gefuellt am Ende
themes: []          # Schlagworte
issues_identified: []   # Themen fuer naechstes Wochenmeeting
---

# Klarheitspause - 2026-02-14

## State of the Business

(Kontext gesammelt am Anfang. Optional, kann fuer free-form Reflexion geskippt werden.)

## Reflexion

### Was laeuft gut?

### Was laeuft nicht?

### Was fehlt?

### Was muss sich aendern?

## Identifizierte Themen

(Themen fuer naechstes Wochenmeeting.)

## Notizen

(Free-form Gedanken, Beobachtungen, Insights.)
```

## Modi

### Modus A: Klarheitspause starten

**Schritt 1.** Setup:
- Person abfragen (default User).
- Datum heute. Kollisions-Check: wenn `KLARHEITSPAUSEN/YYYY-MM-DD.md` schon da: Suffix.
- File-Pfad anlegen, aber noch nicht schreiben. File wird am Ende geschrieben.

**Schritt 2.** Kontext sammeln (State of the Business).

Aktuelle Daten lesen fuer strategischen Snapshot. Jede Sektion 2-3 Zeilen. Kontext, kein Report.

1. **Vision-Check.** Read `DOCUMENTATION/vision-traction.md`. Summarize 1-Jahres-Plan und Fortschritt.
2. **Ziel-Check.** Read `90-DAY-GOALS/current/`. Wieviele on-track / off-track. Pro Off-Track 1 Zeile warum.
3. **Scoreboard-Pulse.** Read juengstes `SCORECARD/_weekly/`. Welche Metrics ausserhalb_plan diese Woche.
4. **Themen-Awareness.** Read `ISSUES/open/`. Welche Top-Prio-Themen sind offen.
5. **Org.** Read `DOCUMENTATION/aufstellung.md`. Leere Sitze? Wer hat zu viele?

Ausgabe als kompakte Snapshot:

```
State of the Business - 2026-02-14

Vision: 1-Jahres-Plan auf 60% Progress, Q1 endet planmaessig.
Ziele Q1: 4 on-track, 2 off-track (Onboarding-Redesign, Partner-Programm).
Scoreboard: 4/5 Metrics im_plan diese Woche. Off: Neue-Kunden (7 vs Ziel 10).
Themen: 6 offen, davon 2 P1 (Onboarding zu langsam, Key-Account churned).
Org: VP Finance leer, sonst besetzt.
```

**Schritt 3.** Reflexions-Prompts.

Vier offene Fragen, eine nach der anderen:

1. "Was laeuft gut? Was funktioniert, was du beibehalten willst?"
2. "Was laeuft nicht? Was nervt dich oder kostet zuviel?"
3. "Was fehlt? Was sollte da sein, aber ist es nicht?"
4. "Was muss sich aendern? Wenn du eine Sache aenderst, welche?"

Pro Frage User-Input sammeln. Nicht draengen. Pausen erlauben.

**Schritt 4.** Themen extrahieren.

Aus den Reflexionen: gibt es konkrete Themen die als File in `ISSUES/open/` landen sollten? Wenn ja: User fragen, dann `aos-issue-fixing` Modus B antriggern.

**Schritt 5.** Free-form Notizen. "Was sonst willst du festhalten?"

**Schritt 6.** Duration abfragen am Ende. "Wie lange war die Pause?"

**Schritt 7.** Themes extrahieren. 2-5 Schlagworte aus dem Text. Beispiele: hiring, product-market-fit, burnout, focus.

**Schritt 8.** File schreiben. Frontmatter mit duration + themes + issues_identified gefuellt.

### Modus B: Quick-Log

User sagt "kurze Klarheitspause" oder hat nur 10 Minuten.

Skip State-of-Business-Kontext. Direkt zu den 4 Fragen, aber knapper. Nur 1-2 Saetze pro Frage. File trotzdem schreiben.

### Modus C: Historie

User sagt "Klarheits-Historie" oder "Themen die immer wiederkommen".

**Schritt 1.** Glob alle `KLARHEITSPAUSEN/*.md`. Sort nach Datum.

**Schritt 2.** Themes aggregieren. Welche Themes tauchen in mehreren Sessions auf?

```
Wiederkehrende Themes (letzte 12 Sessions)
hiring                in 7 Sessions (58%)
product-market-fit    in 5 Sessions (42%)
focus                 in 4 Sessions (33%)
burnout               in 3 Sessions (25%)
strategy              in 3 Sessions (25%)
```

**Schritt 3.** Pattern flaggen:
- Theme in 50%+ Sessions ueber letzte 3 Monate: chronisches Thema. Empfehlung: konkretes Thema-File in `ISSUES/open/` + Aktion.
- Issues_identified die immer wieder gleich sind: gibt's Loesungs-Versuche oder bleibt es nur Notiz?

**Schritt 4.** Cadence-Check: Wie oft macht der User Klarheitspausen? Wenn < monatlich: erinnerung dass das eine der 5 Leadership-Faehigkeiten ist.

### Modus D: Schedule

User sagt "schedule Klarheitspausen" oder "Reminder fuer naechste Klarheitspause".

**Schritt 1.** Vorschlag: Wochenlich oder zweiwoechentlich, 1-2 Stunden, festes Slot (z.B. Freitag 14-16 Uhr).

**Schritt 2.** Eintrag in `MARKT-KALENDER/` als wiederkehrendes Event (via `aos-markt-kalender`).

## Guardrails

- **Unstrukturiert by design.** Nicht uebersystematisieren. 4 Fragen ist Maximum-Framework.
- **Keine Aktion-Pflicht.** Wenn keine Themen rauskommen: ok. Reflexion alleine ist Wert.
- **Privacy.** Klarheitspausen-Files sind privater als Meeting-Notes. Privates Repo.
- **Issue-Routing.** Wenn Thema konkret ist: in `ISSUES/open/`. Sonst nur als Notiz.
- **Frequenz pflegen.** Wochenlich + zweiwoechentlich + monatlich sind alle ok. Weniger als monatlich: warnen.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-vision` - State-Snapshot
- `aos-90day-goals` - Ziel-Status
- `aos-scoreboard` - Metric-Pulse
- `aos-issue-fixing` - extrahierte Themen
- `aos-teamaufstellung` - Org-Snapshot
- `aos-markt-kalender` - Scheduling