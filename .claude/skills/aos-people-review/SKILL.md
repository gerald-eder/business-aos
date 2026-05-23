---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-people-review
description: Use when user asks for "Person evaluieren", "People-Review", "Quartals-People-Review", "ist X richtige Person richtiger Sitz", "VWK-Check", "wer ist unter der Latte", "team review", "Person {name} bewerten", "Kernwerte-Check fuer X". Evaluates team members on Core Values alignment plus VWK (Verstehen / Wollen / Kann). Three statuses: right-person-right-seat / under-bar / falscher-sitz. Writes to "PEOPLE/_reviews/YYYY-QN/{slug}.md".
---

# People-Review-Skill

Evaluiert ob Crew-Members die richtigen Personen (Kernwerte-Alignment) auf den richtigen Sitzen sind (VWK: Versteht es / Will es / Kann es). Verwaltet Bewertungen, fuehrt Quartals-Reviews, flaggt under-bar Faelle.

## Trigger

User sagt: "Person {name} evaluieren", "People-Review", "Quartals-People-Review", "VWK-Check fuer {name}", "ist X richtige Person fuer Sitz Y", "wer ist unter der Latte", "team review", "Kernwerte-Check".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`

## Daten-Folder

| File | Zweck |
|---|---|
| `PEOPLE/{slug}.md` | Personen-Profil (eine Datei pro Person, Kernwerte-Ratings + VWK aktuell) |
| `PEOPLE/_reviews/YYYY-QN/{slug}.md` | Quartal-Review-File |
| `PEOPLE/_alumni/{slug}.md` | Abgegangene Crew-Members (Historie) |
| `DOCUMENTATION/vision-traction.md` | Kernwerte-Source (read-only) |
| `DOCUMENTATION/aufstellung.md` | Sitze + Owner (Reference fuer VWK) |

## Personen-File-Format (Profil)

```yaml
---
note-type: person
person_type: employee
name: "Anna Mueller"
seat: "VP Sales"     # Wikilink-Anker auf Aufstellung
status: right-person-right-seat   # right-person-right-seat | under-bar | falscher-sitz | evaluating
gwc:
  versteht: true     # true | false | null
  will: true
  kann: true
core_values:         # pro Kernwert aus vision-traction.md eine Zeile
  relentless: "+"
  strong: "+"
  curious: "+"
  true: "+/-"
last_evaluated: 2026-02-15
created: 2026-01-02
departed: false
---

# Anna Mueller

## Profil

Kurz: Wer, Hintergrund, Strengths.

## Aktueller Sitz

[[DOCUMENTATION/aufstellung#VP Sales]]

## Notizen

Datierte Beobachtungen.
```

**File-Naming:** `firstname-lastname.md`. Lowercase, Bindestriche. Person-zentriert (uebersteht Rollen-Wechsel).

## Status-Werte

| Status | Bedeutung | Wann |
|---|---|---|
| `right-person-right-seat` | Besteht Kernwerte + VWK | Alle Kernwerte +, alle VWK true |
| `under-bar` | Faellt durch Kernwerte ODER VWK | 3+ Strikes bei Werten, oder ein VWK false |
| `falscher-sitz` | Richtige Person, falscher Sitz | Kernwerte ok, VWK faellt fuer aktuellen Sitz |
| `evaluating` | Noch nicht bewertet | Neuer Hire (< 90 Tage) oder unvollstaendige Bewertung |

## Kernwerte-Rating

| Rating | Bedeutung |
|---|---|
| `+` | Lebt diesen Wert meistens |
| `+/-` | Manchmal demonstriert, manchmal nicht |
| `-` | Selten oder nie demonstriert |

**Three-Strikes-Regel:** Drei oder mehr `+/-` oder `-` Ratings = "wrong person" (Kernwert-Misalignment). Kritischer Flag, erfordert Aktion.

## VWK (Versteht/Will/Kann)

| Buchstabe | Frage |
|---|---|
| **V** Versteht es | Versteht die Person die Erwartungen und Rolle? |
| **W** Will es | Hat die Person echten Drive fuer diesen Sitz? |
| **K** Kann es | Hat die Person die Kapazitaet (Skills, Zeit, Energie)? |

Alle 3 muessen `true` fuer einen Sitz. Wenn eines `false`: falscher-sitz oder under-bar.

## Modi

### Modus A: Einzel-Evaluation

User sagt "{name} evaluieren".

**Schritt 1.** Read `PEOPLE/{slug}.md` (oder anlegen wenn nicht existiert).

**Schritt 2.** Kernwerte aus `DOCUMENTATION/vision-traction.md` lesen.

**Schritt 3.** Pro Kernwert fragen: "Wie ratest du {Name} fuer Wert '{Wert}'? Lebt sie das? + / +/- / -"
Mit Beispiel oder Beobachtung erlaeutern.

**Schritt 4.** VWK pro aktueller Sitz:
- "Versteht {Name} die Erwartungen ihres Sitzes ({Sitz})? Ja/Nein"
- "Will sie diesen Sitz, hat echten Drive dafuer? Ja/Nein"
- "Kann sie ihn, hat sie Skills + Zeit + Energie? Ja/Nein"

**Schritt 5.** Status berechnen:
- Alle Kernwerte `+` + alle VWK true: `right-person-right-seat`
- 3+ Strikes Kernwerte (>=3 von `+/-` oder `-`): `under-bar`
- Kernwerte ok aber ein VWK false: `falscher-sitz`
- Sonst: `evaluating`

**Schritt 6.** Frontmatter updaten. `last_evaluated:` setzen. Diff zeigen.

**Schritt 7.** Bei under-bar oder falscher-sitz: Aktion vorschlagen.

```
[Name] ist under-bar (3 Kernwerte +/-).

Drei mogliche Pfade:
1. Klare Erwartungen + Coaching-Plan (30-60 Tage Frist)
2. Sitz wechseln (Skill aos-teamaufstellung)
3. Person off-board

Welcher Pfad?
```

### Modus B: Quartals-People-Review

User sagt "Quartals-People-Review" oder "Wer ist under-bar".

**Schritt 1.** Read alle Files in `PEOPLE/` (filter `person_type: employee`).

**Schritt 2.** Pro Person: ist `last_evaluated` aelter als 90 Tage? Dann full Evaluation triggern (Modus A).

**Schritt 3.** Falls Quartal-Review-File anzulegen: `PEOPLE/_reviews/YYYY-QN/{slug}.md`:

```markdown
---
note-type: people-review
quarter: 2026-Q1
person: anna-mueller
reviewed_by: gerald
date: 2026-02-15
status_before: right-person-right-seat
status_after: right-person-right-seat
---

# Quartals-Review Anna Mueller - Q1 2026

## Kernwerte

| Wert | Rating | Beobachtung |
|---|---|---|
| Relentless | + | Hat Beta-Launch vorgezogen trotz Druck. |
| Strong | + | Konsistent fit + klar. |
| Curious | + | Hat 2 neue Tools selbst eingefuehrt. |
| True | +/- | In Q4-Forecast war zu optimistisch. |

## VWK

- V Versteht: true
- W Will: true
- K Kann: true

## Status

right-person-right-seat (unchanged)

## Naechste Schritte

- Coaching zu Forecast-Disziplin.
- Quartals-Review Q2: 2026-05-15.
```

**Schritt 4.** Tabelle aller Crew-Members fuer das Quartal:

```
Q1 2026 - People-Status (5 Members)
Name              Sitz          Status                       Aktion
Anna Mueller      VP Sales      right-person-right-seat      -
Lukas Schmidt     VP Ops        right-person-right-seat      -
Sarah Klein       VP Finance    falscher-sitz                Sitz-Wechsel pruefen
Mike Torres       Marketing     under-bar                    Coaching-Plan 30 Tage
Gerald Eder       Visionary     right-person-right-seat      -
```

**Schritt 5.** Eskalation: under-bar Faelle als Thema in `ISSUES/open/` anlegen (via `aos-issue-fixing`).

### Modus C: Under-Bar List

User fragt "wer ist unter der Latte".

**Schritt 1.** Glob alle `PEOPLE/*.md`. Filter `status: under-bar` oder `falscher-sitz`.

**Schritt 2.** Liste mit Begruendung:

```
Under-Bar / Falscher-Sitz (2)

1. Sarah Klein - falscher-sitz (VP Finance)
   - V: true, W: false, K: true
   - "Will nicht in Finance, will in Customer-Success"
   - Letztes Eval: 2026-02-01

2. Mike Torres - under-bar
   - Kernwerte: 2x +/-, 1x -
   - VWK ok aber Werte-Strikes
   - Coaching-Plan 30 Tage aktiv seit 2026-02-10
```

### Modus D: Off-board

Wenn Person die Crew verlaesst.

**Schritt 1.** Move `PEOPLE/{slug}.md` nach `PEOPLE/_alumni/{slug}.md`.

**Schritt 2.** Frontmatter updaten: `departed: true`, `departed_on:`.

**Schritt 3.** `DOCUMENTATION/aufstellung.md`: Owner-Zeile auf `[Name]` setzen falls die Person Sitz-Owner war. Skill `aos-teamaufstellung` antriggern fuer Update.

## Guardrails

- **Diff vor Write.** Insbesondere bei Status-Changes.
- **Kernwerte aus vision-traction.md.** Nicht erfinden. Wenn keine Kernwerte: zuerst `aos-vision` antriggern.
- **VWK ist binary.** Kein "halb". Wenn unsicher: `null`, dann nochmal pruefen.
- **Three-Strikes ist hart.** 3+ schlechte Ratings = under-bar. Diskussion nicht ueber Status, sondern ueber Aktion.
- **Person-zentriertes Naming.** File ueberlebt Rollen-Wechsel. Status + Sitz aktualisieren, File nicht umbenennen.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-vision` - Kernwerte-Source
- `aos-teamaufstellung` - Sitze + Owner
- `aos-1on1` - Quartals-1-on-1 referenziert People-Review
- `aos-issue-fixing` - under-bar wird Thema
- `aos-aufgaben-audit` - Delegate-Audit pro Person
- `aos-org-checkup` - "People"-Saeule

## Read-Only-Prinzip

Andere Skills lesen `PEOPLE/`. **Nur dieser Skill schreibt Personen-Files + Reviews.**