---
name: aos-1on1
description: Use when user asks for "1-on-1 fuer {name}", "Quartals-1on1", "Manager-Direct-Check-in", "wer braucht 1on1", "1on1 schedulen", "1on1 Review", "Bilateral mit X", "Quartals-Gespraech". Formal quarterly check-in between manager and direct report. Two-way dialogue with 5-point agenda. Not a performance review. Writes to "TEAM-MEETINGS/1on1s/YYYY-QN/{slug}.md".
---

# 1-on-1-Skill

Formale Quartals-Bilaterals zwischen Manager und Direct-Reports. Zwei-Wege-Dialog ueber Alignment, Rollen-Zufriedenheit, Hindernisse. Kein Performance-Review. 5-Punkte-Agenda.

## Trigger

User sagt: "1on1 fuer {name}", "Quartals-1on1 mit {name}", "Manager-Check-in", "wer braucht 1on1", "Bilateral mit {name}", "Quartals-Gespraech", "1on1 schedulen", "1on1-Historie fuer {name}".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/1on1s/YYYY-QN/{slug}.md` | 1on1-Files pro Quartal |
| `DOCUMENTATION/vision-traction.md` | Kernwerte (read-only) |
| `DOCUMENTATION/aufstellung.md` | Sitze + Reporting-Struktur |
| `90-DAY-GOALS/current/` | Ziele fuer 90-Day Goals-Review-Sektion |
| `PEOPLE/{slug}.md` | People-Analyzer-Profil (read-only) |

## 1on1-File-Format

```yaml
---
note-type: 1on1
person: anna-mueller
manager: gerald
quarter: 2026-Q1
date: 2026-03-15
kernwerte_rating: 4   # Anzahl + Ratings out of total
vwk_status: pass      # pass | fail | evaluating
ziele_completion: 80  # Prozent oder null
---

# 1on1 Anna Mueller - Q1 2026

## 1. Kernwerte-Alignment

Wie lebt Anna die Kernwerte? Beobachtungen + Anna's eigene Sicht.

## 2. VWK (Versteht / Will / Kann)

Versteht sie ihren Sitz noch? Will sie ihn noch? Kann sie ihn noch?

## 3. Ziel-Review

Wie liefen ihre 90-Day-Ziele dieses Quartal?

## 4. Rollen-Erwartungen

Sind die 5 Rollen ihres Sitzes klar? Werden sie erfuellt?

## 5. Feedback in beide Richtungen

Was laeuft, was nicht, was braucht sie.

## Aktionen

- [ ] Aktion (Owner) - Faellig YYYY-MM-DD
```

**File-Naming:** `firstname-lastname.md`. Matched mit `PEOPLE/`-Naming.

## 5-Punkte-Agenda

| Nr | Sektion | Fokus |
|---|---|---|
| 1 | Kernwerte-Alignment | Wie lebt {Person} die Werte? |
| 2 | VWK | Versteht / Will / Kann sie ihren Sitz noch? |
| 3 | Ziel-Review | Wie liefen ihre Quartals-Ziele? |
| 4 | Rollen-Erwartungen | Sind Rollen klar, werden sie erfuellt? |
| 5 | Feedback in beide Richtungen | Was laeuft, was nicht, was braucht sie |

## Kern-Prinzipien

- **Jeder Direct-Report kriegt ein Gespraech pro Quartal.** Nicht optional.
- **Zwei-Wege-Konversation.** Person redet so viel wie Manager. Dialog, nicht Vortrag.
- **Referenzieren, nicht neu evaluieren.** Kernwerte + VWK kommen aus People-Analyzer (`aos-people-review`). Hier nicht neu raten.
- **Alles dokumentieren.** Files bleiben fuer Referenz. Git-History.

## Modi

### Modus A: 1on1 fuehren

**Schritt 1.** Setup:
- Datum (default heute).
- Person + Manager bestimmen.
- Quartal-Folder anlegen: `TEAM-MEETINGS/1on1s/YYYY-QN/`.

**Schritt 2.** Kontext laden:
- `PEOPLE/{slug}.md` - aktuelles Status + Kernwerte-Ratings + VWK.
- `90-DAY-GOALS/current/` - alle Ziele wo Person = Owner.
- `DOCUMENTATION/aufstellung.md` - aktueller Sitz + 5 Rollen.

**Schritt 3.** Sektion 1 Kernwerte (5 min):
- Aktuelle Ratings aus People-Analyzer zeigen.
- Pro Wert mit `+/-` oder `-`: "Anna, du hast 'True' als +/- - kannst du das aus deiner Sicht teilen?"
- Auf Beispiele + Beobachtungen lenken.

**Schritt 4.** Sektion 2 VWK (5 min):
- "Versteht: ist dein Sitz immer noch klar? Was hat sich aendert?"
- "Will: bist du noch energiziert von dem Sitz oder lieber was anderes?"
- "Kann: hast du Kapazitaet (Skills/Zeit/Energie) fuer den Sitz?"

**Schritt 5.** Sektion 3 Ziel-Review (10 min):
- Pro Ziel: Status + Lessons + Blocker.
- Kein Re-Scoring (nicht hier, das geht ueber `aos-90day-goals` oder `aos-quarterly-sprint-plan`).

**Schritt 6.** Sektion 4 Rollen-Erwartungen (10 min):
- 5 Rollen aus Aufstellung durchgehen.
- Pro Rolle: "Klar? Erfuellt? Hindernisse?"

**Schritt 7.** Sektion 5 Feedback in beide Richtungen (15 min):
- Frage Person: "Was laeuft? Was nicht? Was brauchst du?"
- Manager: "Was siehst du? Was beobachte ich?"
- Symmetrisch. Manager hoert mindestens so viel wie er redet.

**Schritt 8.** Aktionen:
- Konkrete To-Dos aus dem Gespraech.
- Pro Aktion: Owner + Faelligkeit.

**Schritt 9.** File schreiben. Diff zeigen. Aktionen via `aos-tasks` anlegen.

### Modus B: 1on1 Schedule

User fragt "wer braucht 1on1".

**Schritt 1.** Read `TEAM-MEETINGS/1on1s/YYYY-QN/` (laufendes Quartal).

**Schritt 2.** Read alle `PEOPLE/{slug}.md` mit `person_type: employee`.

**Schritt 3.** Vergleich. Pro Person: gibt es ein 1on1-File in laufendem Quartal? Wenn nein: auf "needs 1on1"-Liste.

**Schritt 4.** Output:

```
1on1-Status Q1 2026 (Stichtag 2026-03-01)

Erledigt (2):
  [OK] Anna Mueller (2026-02-10)
  [OK] Sarah Klein (2026-02-18)

Ausstehend (3):
  - Lukas Schmidt
  - Mike Torres
  - Marko Petrov

Quartal endet 2026-03-31. Empfehlung: in den naechsten 4 Wochen alle 3 fuehren.
```

### Modus C: 1on1-Historie

User sagt "1on1-Historie fuer {Person}".

**Schritt 1.** Glob `TEAM-MEETINGS/1on1s/*/{slug}.md`. Sort nach Quartal.

**Schritt 2.** Trend-Tabelle:

```
1on1-Historie Anna Mueller
Quartal     Kernwerte   VWK     Ziel-Completion
2025-Q3     4/4         pass    100%
2025-Q4     4/4         pass    75%
2026-Q1     3/4         pass    80%
```

**Schritt 3.** Patterns flaggen:
- Kernwerte verschlechtern sich ueber 2+ Quartale.
- VWK Status-Change.
- Ziel-Completion trends.

## Guardrails

- **Nicht Performance-Review.** Kein Salary-Talk, kein Hire/Fire. Das gehoert in andere Konversationen.
- **Two-Way.** Wenn nur Manager redet: stop, fragen.
- **Privacy.** 1on1-Files sind sensitive. Privates Repo.
- **Kein Re-Evaluieren.** Wenn Kernwert-Rating sich aenderte: erst `aos-people-review` machen, dann 1on1 referenziert.
- **Aktionen sind echt.** Wenn keine Aktion: ok, schreibe "Keine Aktionen" rein. Nicht erfinden.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-people-review` - Kernwerte + VWK-Source
- `aos-90day-goals` - Ziele die Person ownt
- `aos-teamaufstellung` - Sitz + 5 Rollen
- `aos-tasks` - Aktionen aus dem 1on1
- `aos-vision` - Kernwerte-Source (read)

## Read-Only-Prinzip

Andere Skills lesen `TEAM-MEETINGS/1on1s/`. **Nur dieser Skill schreibt 1on1-Files.**