---
deprecated: true
deprecation-note: Consolidated into meeting-routine skills. See PHASE2-MIGRATION.md.

name: aos-aufgaben-audit
description: Use when user asks for "Aufgaben-Audit", "Delegations-Audit", "was sollte ich delegieren", "Audit fuer {name}", "Delegate-Plan", "wo bin ich Energie-Sink", "4-Quadranten-Audit", "Aufgaben kategorisieren", "wo verdiene ich meinen Stundenlohn". Categorizes a leader's tasks into the 4-Quadrant matrix based on Mag-es / Kann-es. Ziel: 80%+ Zeit in Quadrant 1. Writes to "PEOPLE/_audits/{slug}-{date}.md".
---

# Aufgaben-Audit-Skill

Kategorisiert die Aufgaben + Verantwortungen einer Person in eine 4-Quadranten-Matrix basierend auf Freude + Faehigkeit. Identifiziert was zu behalten ist, was delegiert werden soll, und erstellt Aktionsplaene um Aufgaben abzugeben die nicht zur "Liebe-es-und-bin-toll-darin"-Quadrant gehoeren.

**Nicht fuer:** People-Evaluation (`aos-people-review`), Org-Struktur (`aos-teamaufstellung`), Performance-Konversationen (`aos-1on1`). Dies ist ein **Leadership-Development-Tool**, um Fokus zu schaerfen.

## Trigger

User sagt: "Aufgaben-Audit", "Delegations-Audit", "Delegate-Audit", "was sollte ich delegieren", "Audit fuer {name}", "wo bin ich Energie-Sink", "4-Quadranten", "Aufgaben kategorisieren", "wo verdiene ich meinen Stundenlohn", "highest-and-best-use".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `PEOPLE/_audits/{slug}-{date}.md` | Audit-File pro Person + Datum |
| `DOCUMENTATION/aufstellung.md` | Source der Sitz-Verantwortungen (read) |
| `PEOPLE/{slug}.md` | People-Profil (read) |

## Audit-File-Format

```yaml
---
note-type: aufgaben-audit
person: anna-mueller
sitz: VP Sales
date: 2026-02-15
status: aktiv   # aktiv | reviewed | stale
quadrant_counts:
  liebe_toll: 5         # Liebe-es / Bin-toll-darin
  mag_gut: 3            # Mag-es / Bin-gut-darin
  nicht_mag_gut: 4      # Mag-es-nicht / Bin-gut-darin
  nicht_mag_nicht_gut: 2  # Mag-es-nicht / Bin-nicht-gut-darin
delegation_progress:
  delegiert: 3
  total: 6
  prozent: 50
last_reviewed: 2026-02-15
---
```

**File-Naming:** `firstname-lastname-YYYY-MM-DD.md`. Person-zentriert.

## Die 4 Quadranten

| Quadrant | Freude | Faehigkeit | Aktion | Prio |
|---|---|---|---|---|
| **Q1 Liebe-es / Bin-toll-darin** | Hoch | Hoch | Behalten | - |
| **Q2 Mag-es / Bin-gut-darin** | Mittel | Hoch | Delegieren wenn moeglich | Niedrig |
| **Q3 Mag-es-nicht / Bin-gut-darin** | Niedrig | Hoch | Bald delegieren | Mittel |
| **Q4 Mag-es-nicht / Bin-nicht-gut-darin** | Niedrig | Niedrig | Sofort delegieren | Hoch |

**Ziel: 80%+ Zeit in Quadrant 1.** Aufgaben in Q3 + Q4 drain Energie und werden oft Bottleneck weil die Person sie verzoegert oder unter-performt.

## Modi

### Modus A: Audit fuehren

User sagt "Aufgaben-Audit fuer {name}".

**Schritt 1.** Kontext laden:
- `PEOPLE/{slug}.md`
- `DOCUMENTATION/aufstellung.md` -> Sitz-Sektion + 5 Rollen extrahieren

**Schritt 2.** Aufgaben-Inventar bauen.

Quellen pro Person:
- 5 Rollen aus ihrer Sitz-Sektion (Aufstellung).
- Aktuelle laufende Projekte aus `PROJECTS/`.
- Wiederkehrende Verantwortungen aus `PLAYBOOKS/sops/` mit `owner: {slug}`.
- Top-Down: "Was machst du in einer typischen Woche?" als 10-20 Aktivitaeten sammeln.

Liste mit 15-30 Aufgaben/Verantwortungen pro Person ist Standard.

**Schritt 3.** Pro Aufgabe 2 Fragen:

1. **Magst du es?**
   - Liebe (Hoch)
   - Mag (Mittel)
   - Mag-nicht (Niedrig)

2. **Bist du gut darin?**
   - Top 5% (Toll)
   - Top 25% (Gut)
   - Average / unter Average (Nicht-gut)

**Schritt 4.** Klassifizieren in 4 Quadranten:
- Liebe + Toll/Gut -> Q1
- Mag + Toll/Gut -> Q2
- Mag-nicht + Toll/Gut -> Q3
- Mag-nicht + Nicht-gut -> Q4

**Schritt 5.** Tabelle pro Quadrant:

```
Q1 - Liebe-es / Bin-toll-darin (KEEP)
| # | Aufgabe | Source |
|---|---|---|
| 1 | Sales-Strategie | Sitz-Rolle 1 |
| 2 | Big-Customer-Calls | Sitz-Rolle 2 |

Q2 - Mag-es / Bin-gut-darin (delegieren wenn moeglich)
| # | Aufgabe | Source | Delegiert? | An wen |
|---|---|---|---|---|
| 1 | Forecast | Sitz-Rolle 5 | nein | - |

Q3 - Mag-es-nicht / Bin-gut-darin (bald delegieren)
| # | Aufgabe | Source | Delegiert? | An wen |
|---|---|---|---|---|
| 1 | CRM-Pflege | Sitz-Rolle 5 | nein | - |

Q4 - Mag-es-nicht / Bin-nicht-gut-darin (sofort delegieren)
| # | Aufgabe | Source | Delegiert? | An wen |
|---|---|---|---|---|
| 1 | Expense-Reports | Adhoc | nein | - |
```

**Schritt 6.** Zeit-Schaetzung. "Wieviel % deiner Wochen-Stunden gehen in jeden Quadrant?"

```
Aktuelle Verteilung:
Q1: 45% (Ziel: 80%+)
Q2: 25%
Q3: 20% [WARN]
Q4: 10% [WARN]
```

Wenn Q1 unter 80%: Aktionsplan.

**Schritt 7.** Delegations-Plan.

Pro Q3+Q4-Aufgabe:
- An wen delegierbar? Aus `PEOPLE/` Crew-Vorschlaege.
- Wann delegieren? Konkretes Datum.
- Was muss vorher passieren? Training? Aufstellungs-Update? Hire?

Aufgabe pro Delegation in `TODOS/open/` via `aos-tasks`.

**Schritt 8.** File schreiben. Diff zeigen.

### Modus B: Progress-Review

User sagt "Wie laeuft Anna's Delegations-Plan".

**Schritt 1.** Read juengstes `PEOPLE/_audits/{slug}-*.md`.

**Schritt 2.** Pro Q3+Q4-Aufgabe: Status (delegiert / in-progress / open).

**Schritt 3.** Progress-Tabelle:

```
Anna's Delegations-Plan (Audit 2026-01-15)
Delegated: 3/6 (50%)

Erledigt:
[OK] CRM-Pflege -> Sarah (seit 2026-02-01)
[OK] Expense-Reports -> Lukas (seit 2026-02-05)
[OK] Webseite-Updates -> Marko (seit 2026-02-10)

Offen:
[ ] Forecast (Q2 - planmaessig Q2-Anfang)
[ ] Tool-Selection-Recherchen (Q3)
[ ] Standard-Reply-Mails (Q4 - urgent)
```

**Schritt 4.** Wenn Delegate-% < 50% nach 90 Tagen seit Audit: Warnung.

### Modus C: List

User sagt "Wer hat aktive Audits".

**Schritt 1.** Glob `PEOPLE/_audits/*.md`. Sort nach `date` descending.

**Schritt 2.** Tabelle:

```
Aktive Aufgaben-Audits (3)
Person          Sitz         Q1-%    Delegate-%   Last
Anna Mueller    VP Sales     45%     50%          2026-01-15
Lukas Schmidt   VP Ops       70%     80%          2026-02-01
Gerald          Visionary    60%     30%          2025-12-10 [stale]
```

Stale: > 180 Tage seit `last_reviewed`.

## Guardrails

- **Q1-Ziel ist 80%+.** Wenn unter: Aktion noetig.
- **Q3+Q4 sind Delegations-Pflicht.** Nicht "vielleicht spaeter".
- **Eine Aufgabe pro Zeile.** Nicht "Sales-Strategie + Forecast + Coaching" als ein Item.
- **Source-Tracking.** Pro Aufgabe vermerken: aus Sitz-Rolle, aus Projekt, ad-hoc.
- **Re-Audit halbjaehrlich.** Wenn last_reviewed > 180 Tage: stale.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-teamaufstellung` - Sitz-Rollen-Source
- `aos-people-review` - Person-Profil
- `aos-tasks` - Delegation-Aufgaben
- `aos-org-checkup` - Saeule "Umsetzung" + "Team"