---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-teamaufstellung
description: Use when user asks for "Aufstellung anzeigen", "wer ist verantwortlich fuer X", "Org-Chart", "Seat anlegen", "neue Rolle definieren", "Sitz updaten", "wer ownt Sales", "Audit der Aufstellung", "wer hat keinen Owner", "leere Seats". Manages the organizational structure: seats, owners, and 5 key roles per seat. Each function has exactly one owner. Writes to "DOCUMENTATION/aufstellung.md".
---

# Aufstellung-Skill

Definiert die Org-Struktur. Wer ownt welchen Sitz, was sind die 5 Kernverantwortungen pro Sitz, wer berichtet an wen. Jede Funktion hat genau einen Owner. Eine Person kann mehrere Sitze owen, jeder Sitz braucht aber genau einen Owner.

## Trigger

User sagt: "Aufstellung anzeigen", "Org-Chart", "wer ist verantwortlich fuer X", "Seat anlegen", "neue Rolle definieren", "Sitz updaten", "wer ownt Sales", "Audit der Aufstellung", "leere Seats", "wer hat keinen Owner", "Verantwortungs-Struktur", "wie viele Sitze hat Gerald".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `DOCUMENTATION/aufstellung.md` | Single File mit allen Sitzen (source of truth) |
| `PEOPLE/{slug}/{slug}.md` | Personen-Profile (Cross-Reference fuer Audit) |

## Aufstellung-Struktur

Ein einziges Markdown-File. Struktur:

- **Firmen-Heading:** `## FirmenName` ganz oben + `*Last updated: YYYY-MM-DD*`
- **How-to-Use Block:** Anweisungen (bleiben bei Edits)
- **Sitze:** Pro Sitz `## SitzName` + Owner-Zeile + Rollen-Tabelle (5 Zeilen)

**Beispiel-Sitz:**

```markdown
## VP of Sales

**Owner:** [[PEOPLE/anna-mueller]]

| # | Rolle |
|---|---|
| 1 | Umsatz - Quartals-Ziele erreichen |
| 2 | Pipeline - 3x Coverage halten |
| 3 | Team - rekrutieren, coachen, halten |
| 4 | Prozess - Sales-Playbook durchsetzen |
| 5 | Reporting - Wochen-Forecast + Funnel-Metriken |
```

**Hierarchie:** implicit aus Reihenfolge. Visionary + Integrator oben, dann funktionale Sitze (Sales, Ops, Finance).

**Platzhalter:**
- `[Name]` fuer leeren Owner
- `[Verantwortung]` fuer undefinierte Rolle

## Modi

### Modus A: View

User fragt nach Org-Struktur.

**Schritt 1.** Read `DOCUMENTATION/aufstellung.md`.

Wenn nicht existiert: "Keine Aufstellung. Soll ich ein Template anlegen?"

**Schritt 2.** Parse Sitze:
- **Titel** aus `## SitzName`-Heading
- **Owner** aus `**Owner:**`-Zeile (oder "leer" wenn `[Name]`)
- **Rollen** aus nummerierter Tabelle
- **Rollen-Anzahl** wie viele non-Platzhalter

**Schritt 3.** Display:

```
Aufstellung - Edervest GmbH
Last updated: 2026-02-01

Visionary               Gerald Eder       5/5 Rollen
Integrator              Anna Mueller      5/5 Rollen
   VP Sales             Lukas Schmidt     5/5 Rollen
   VP Operations        Sarah Klein       4/5 Rollen
   VP Finance           [leer]            0/5 Rollen
```

Bei Detail-Frage: jeder Sitz mit voller Rollen-Tabelle.

**Schritt 4.** Summary:

```
5 Sitze | 4 besetzt | 1 leer | im Schnitt 3.8 Rollen pro Sitz
```

### Modus B: Update

#### Sub-Modus: Sitz anlegen

**Schritt 1.** Sammeln:
1. **Titel** "Welcher Sitz-Titel?" (z.B. "VP Product")
2. **Owner** "Wer ownt diesen Sitz?" (eine Person oder leer wenn Luecke)
3. **5 Rollen** "Was sind die 5 Kernverantwortungen?"
4. **Position** "Wo in der Hierarchie? Unter welchem Sitz oder Leadership-Ebene?"

**Schritt 2.** Validate:
- **Titel pflicht.** Wenn leer: nachfragen.
- **5 Rollen empfohlen.** Wenn weniger: warnen "Crew empfiehlt genau 5 Rollen pro Sitz. Du hast {N}. Mehr hinzu oder so speichern?".
- **Duplikat-Check.** Wenn gleicher Titel: "Sitz '{Titel}' existiert schon. Modifizieren statt anlegen?"

**Schritt 3.** Add zeigen:

```markdown
## VP Product

**Owner:** [[PEOPLE/lukas-schmidt]]

| # | Rolle |
|---|---|
| 1 | Roadmap - Quartals-Releases definieren |
| 2 | Discovery - Customer-Interviews monatlich |
| 3 | Specs - PRDs fuer alle Features |
| 4 | Launch - GTM mit Marketing alignen |
| 5 | Metrics - Adoption + Retention tracken |
```

Frage: "Sitz zur Aufstellung adden?"

**Schritt 4.** Write. Insert an passender Position. `---` Trenner. Last-Updated-Datum auf heute.

#### Sub-Modus: Sitz modifizieren

**Schritt 1.** Sitz waehlen. Aktuelle Aufstellung zeigen. "Welchen Sitz modifizieren?" Annehmen per Titel oder Owner-Namen.

**Schritt 2.** Aktuelle State zeigen.

**Schritt 3.** Aenderungen sammeln:
- **Owner** "Owner aendern?"
- **Rollen** "Welche Rollen updaten?" (nummerierte Liste, User updated per Nummer)
- **Titel** "Sitz umbenennen?"

**Schritt 4.** Diff zeigen:

```
Modifiziere: VP Sales

Owner: Lukas Schmidt -> Anna Mueller

Rollen geaendert:
  3. (war) Team - rekrutieren, coachen, halten
  3. (neu) Team - rekrutieren und Account-Executives entwickeln
```

Frage: "Aenderungen anwenden?"

**Schritt 5.** Write.

#### Sub-Modus: Sitz entfernen

**Schritt 1.** Sitz waehlen.

**Schritt 2.** Konfirmation. Sitz mit allen Details zeigen. Warnung:

"Sitz entfernen heisst diese Funktion hat keinen Owner mehr. Sicher?"

Wenn Owner: "Der Owner ({Person}) wird diesem Sitz nicht mehr zugewiesen. Eventuell anderem Sitz zuweisen oder People-Review machen?"

**Schritt 3.** Write. Sektion raus. Last-Updated.

**Immer diff vor Write zeigen.**

### Modus C: Audit

User will Aufstellung checken auf strukturelle Probleme, stale Daten, oder Mismatches mit People-Files.

**Schritt 1.** Strukturelle Checks. Pro Sitz:

| Check | Pass | Fail |
|---|---|---|
| Hat Owner | Name da | `[Name]` oder leer |
| Hat 5 Rollen | Genau 5 non-Platzhalter | Weniger oder mehr |
| Keine Platzhalter | Alle echten Text | Hat `[Verantwortung]` |
| Last-Updated | <= 180 Tage | Aelter |

**Schritt 2.** Cross-Reference mit `PEOPLE/`:

Read alle Files in `PEOPLE/` und vergleichen:

- **Owner in Aufstellung aber kein People-File:** Flag "{Owner} steht in aufstellung.md aber kein Profil in `PEOPLE/`. Anlegen?"
- **People-File referenziert Sitz der nicht existiert:** Flag "{Person}-File sagt seat: '{Sitz}', aber Aufstellung hat keinen solchen Sitz."
- **Namens-Mismatch (fuzzy):** Flag "Owner 'Mike' in aufstellung.md koennte 'Mike Torres' in `PEOPLE/mike-torres/` sein. Bestaetigen?"

Namens-Match case-insensitive, auf First-Name wenn voller Match auf People-File.

**Schritt 3.** Multi-Sitz + Leer-Sitz Detection:

- **Owner mit > 3 Sitzen:** Flag "{Owner} ownt {N} Sitze. Im Schnitt > 3 Sitze pro Person ist Burnout-Risiko."
- **Leere Sitze:** Flag "{Sitz} hat keinen Owner. Wann wird besetzt? Soll temporary Owner bestimmt werden?"

**Schritt 4.** Audit-Report:

```
Aufstellung-Audit 2026-02-15
=============================

Strukturell:
  [OK] 5 Sitze, 4 besetzt
  [OK] Last-Updated < 180 Tage
  WARN VP Operations hat nur 4/5 Rollen
  FAIL VP Finance ist leer

Cross-Reference:
  [OK] Alle 4 Owner haben People-Files
  WARN Marko (in VP Sales) hat noch kein Profil in PEOPLE/

Verteilung:
  Gerald: 2 Sitze
  Anna: 1 Sitz
  Lukas: 1 Sitz
  Sarah: 1 Sitz

Empfehlungen:
  1. VP Finance besetzen oder temporary Interim ernennen.
  2. VP Operations 5. Rolle ergaenzen.
  3. People-Profil fuer Marko anlegen.
```

## Guardrails

- **5 Rollen pro Sitz.** Warn wenn weniger.
- **Ein Owner pro Sitz.** Zwei Owner ist Anti-Pattern. Wenn shared: in zwei Sitze splitten.
- **Hierarchie via Reihenfolge.** Keine separate Reporting-Struktur-Property.
- **Diff vor Write.**
- **Last-Updated tracken.** Jeder Write updated Datum auf heute.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-90day-goals` - Owner-Validation gegen Aufstellung
- `aos-scoreboard` - Metric-Owner-Validation
- `aos-playbooks` - Prozess-Owner-Validation
- `aos-weekly-scorecard-meeting` - Aufgaben-Owner-Validation in Sektion 7
- `aos-people-review` - People-Files cross-referenzieren
- `aos-org-checkup` - "People"-Saeule referenziert Aufstellung

## Read-Only-Prinzip

Andere Skills lesen `DOCUMENTATION/aufstellung.md`. **Nur dieser Skill schreibt.**