---
name: aos-kickoff
description: Use when user asks for "Kickoff", "AOS kickoff", "Fokus-Tag", "Vision-Tag 1", "Vision-Tag 2", "Start AOS", "Implementation starten", "Erste Session", "wir starten neu", "AOS einfuehren", "wie fangen wir an", "Founder-Onboarding". The implementation kickoff sequence: Focus Day introduces all tools and creates initial drafts (full day). Vision Building Day 1 deep dives into Vision component (~30 days later). Vision Building Day 2 completes the Vision-Doc and sets first formal 90-Day-Ziele (~30 days after VB Day 1). These are one-time sessions, distinct from recurring rhythms.
---

# Kickoff-Skill

Die AOS-Implementation-Kickoff-Folge. Drei foundational Sessions wo eine Crew zum ersten Mal AOS implementiert.

1. **Fokus-Tag** Tag 1. Fuehrt alle AOS-Tools ein, erstellt initiale Drafts. Typisch Vollzeit-Tag.
2. **Vision-Tag 1** ~30 Tage spaeter. Deep-Dive in Vision-Komponente. Halb- bis Vollzeit.
3. **Vision-Tag 2** ~30 Tage nach Vision-Tag 1. Complettet Vision-Doc, setzt erste formale 90-Day-Ziele.

Nach allen drei Sessions: Uebergang in regulaeren AOS-Rhythmus (Wochenmeeting, Quartalsplanung, Jahresplanung).

## Trigger

User sagt: "Kickoff", "Fokus-Tag", "Vision-Tag 1", "Vision-Tag 2", "Start AOS", "Implementation starten", "Erste Session", "wir starten neu", "AOS einfuehren", "wie fangen wir an", "Founder-Onboarding", "erste EOS-Session".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `TEAM-MEETINGS/kickoff/fokus-tag-YYYY-MM-DD.md` | Fokus-Tag Session |
| `TEAM-MEETINGS/kickoff/vision-tag-1-YYYY-MM-DD.md` | Vision-Tag 1 |
| `TEAM-MEETINGS/kickoff/vision-tag-2-YYYY-MM-DD.md` | Vision-Tag 2 |
| `DOCUMENTATION/vision-traction.md` | Vision-Doc (read + update) |
| `DOCUMENTATION/aufstellung.md` | Aufstellung (read + update) |
| `90-DAY-GOALS/current/` | erste Ziele aus Vision-Tag 2 |
| `SCORECARD/metrics.md` | erste Metric-Defs |
| `ISSUES/open/` | erste Themen-Liste |

## File-Naming

- `fokus-tag-YYYY-MM-DD.md`
- `vision-tag-1-YYYY-MM-DD.md`
- `vision-tag-2-YYYY-MM-DD.md`

Alle in `TEAM-MEETINGS/kickoff/`.

## Modi

Dieser Skill hat drei Modi. Fragen welche Session laeuft.

### Modus 1: Fokus-Tag

Die erste Vollzeit-Session zum AOS-Start.

#### Setup

1. Datum + Anwesende abfragen.
2. Check ob File schon existiert: `TEAM-MEETINGS/kickoff/fokus-tag-*.md`. Wenn ja: "Eine Fokus-Tag-Session existiert schon ({date}). Oeffnen, anhaengen, oder neu?"
3. Check Vision-Doc: `DOCUMENTATION/vision-traction.md`. Wenn schon gefuellt: "Vision-Doc hat schon Inhalt. Fokus-Tag laeuft typisch wenn AOS frisch startet. Weiter?"

#### Agenda Fokus-Tag (1 Tag)

| Nr | Sektion | Zeit |
|---|---|---|
| 1 | AOS-Konzept-Intro | 60 min |
| 2 | Sweet-Spot draften | 60 min |
| 3 | Aufstellung draften | 90 min |
| 4 | Scoreboard erste Metrics | 60 min |
| 5 | 90-Day-Ziele-Konzept | 60 min |
| 6 | Themen-Liste erste Themen | 30 min |
| 7 | Wochenmeeting-Cadence festlegen | 30 min |
| 8 | Naechste Schritte | 30 min |

#### Inhalte

**1. AOS-Konzept-Intro.** Vorstellen der 6 Saeulen (Vision / Team / Daten / Themen / Prozess / Umsetzung) und der Tools die wir zu jeder haben.

**2. Sweet-Spot draften.** `aos-vision` Modus partial. Nur Sektion 2 (Sweet-Spot): Antrieb + Nische. Erste Version. Wird in Vision-Tag 1 verfeinert.

**3. Aufstellung draften.** `aos-teamaufstellung` Modus B Sub-Modus "Sitz anlegen" mehrfach. Pro Crew-Member: aktuelle Sitze identifizieren. 5 Rollen pro Sitz drafted. Wird in Vision-Tag 1 verfeinert.

**4. Scoreboard erste Metrics.** `aos-scoreboard` Modus A. 5-10 Metrics drafted. Owner + Ziel-Schwellen. Detail-Refinement spaeter.

**5. 90-Day-Ziele-Konzept erklaeren.** Noch keine echten Ziele setzen, das passiert in Vision-Tag 2. Aber: erklaeren was ein 90-Day-Ziel ist, dass es ein Owner + messbares Ergebnis braucht.

**6. Themen-Liste erste Themen.** `aos-issue-fixing` Modus B. Alle Themen die der Crew einfallen jetzt aufschreiben. Roh, ohne IDS-Stage.

**7. Wochenmeeting-Cadence festlegen.** Wann ist das wochentliche Tactical? Wer ist dabei?

**8. Naechste Schritte.**
- Vision-Tag 1 in ~30 Tagen schedulen.
- Erstes Wochenmeeting starten naechste Woche.
- Pre-Work fuer Vision-Tag 1: Crew denkt ueber Kernwerte, 10-Jahres-Ziel, Marketing.

#### File schreiben

```yaml
---
note-type: kickoff
session: fokus-tag
date: 2026-02-15
attendees: [gerald, anna, lukas]
next_session: vision-tag-1
next_session_target_date: 2026-03-15
---
```

Body: jede Sektion mit Output. Drafts werden auch in die zugehoerigen Files geschrieben (`DOCUMENTATION/vision-traction.md`, `DOCUMENTATION/aufstellung.md`, `SCORECARD/metrics.md`, `ISSUES/open/`).

### Modus 2: Vision-Tag 1

~30 Tage nach Fokus-Tag. Deep-Dive in Vision.

#### Setup

1. Check ob Fokus-Tag existiert. Wenn nicht: "Vor Vision-Tag 1 kommt Fokus-Tag. Erst der oder direkt weiter?"
2. Datum + Anwesende.
3. File `TEAM-MEETINGS/kickoff/vision-tag-1-YYYY-MM-DD.md` anlegen.

#### Agenda Vision-Tag 1

Vision-Sektionen 1-4 vom Vision-Doc:

| Nr | Sektion |
|---|---|
| 1 | Kernwerte (3-7) |
| 2 | Sweet-Spot finalize (Antrieb + Nische) |
| 3 | 10-Jahres-Ziel |
| 4 | Marketing-Strategie (Zielmarkt, 3 Alleinstellungs, Beweisbarer Prozess, Garantie) |

#### Inhalte

**1. Kernwerte.** Gemeinsam 3-7 Werte definieren die das Verhalten der Crew beschreiben. Pro Wert ein Verhalten das er ein-/ausschliesst.

**2. Sweet-Spot.** Antrieb + Nische klar.

**3. 10-Jahres-Ziel.** EIN grosses, messbares Ziel.

**4. Marketing-Strategie.**

Iterative Diskussion. Wenn Konsens: in `DOCUMENTATION/vision-traction.md` schreiben via `aos-vision`.

#### Naechste Schritte

- Vision-Tag 2 in ~30 Tagen schedulen.
- Crew lebt Kernwerte fuer 30 Tage, beobachtet was passt.

### Modus 3: Vision-Tag 2

~30 Tage nach Vision-Tag 1. Complettet Vision-Doc, setzt erste formale 90-Day-Ziele.

#### Setup

1. Check ob Vision-Tag 1 existiert.
2. Datum + Anwesende.
3. File anlegen.

#### Agenda Vision-Tag 2

Vision-Sektionen 5-8:

| Nr | Sektion |
|---|---|
| 1 | Kernwerte + Sweet-Spot refresh (was hat sich gelebt) |
| 2 | 3-Jahres-Bild |
| 3 | 1-Jahres-Plan |
| 4 | Erste echte 90-Day-Ziele setzen |
| 5 | Themen-Liste konsolidieren |
| 6 | Aufstellung finalisieren |

#### Inhalte

**1. Refresh.** "Wie haben wir die Kernwerte gelebt? Was hat sich bewahrt?"

**2. 3-Jahres-Bild.** Messbar: Umsatz, Profit, Headcount, 3-5 State-Bullets.

**3. 1-Jahres-Plan.** Was muss in 12 Monaten wahr sein damit 3-Jahres-Bild realistisch bleibt? 3-7 messbare Ziele.

**4. Erste 90-Day-Ziele.** `aos-90day-goals` Modus A. Pro Crew-Member 3-7 Ziele aligned mit 1-Jahres-Plan.

**5. Themen-Liste konsolidieren.** Themen aus Fokus-Tag durchgehen. Welche sind noch relevant? Priorisieren, kategorisieren.

**6. Aufstellung finalisieren.** Refinements aus letzten 60 Tagen. Owner-Updates, Rollen-Tweaks.

#### Schluss

Uebergang in regulaeren Rhythmus:
- Wochenmeetings sind etabliert.
- Quartalsplanung Q+1 schedulen.
- Jahresplanung am Ende des aktuellen Jahres schedulen.

```yaml
---
note-type: kickoff
session: vision-tag-2
date: 2026-04-15
attendees: [gerald, anna, lukas]
kickoff_complete: true
next_quarterly-sprint-plan: 2026-06-28
next_annual-review: 2026-12-15
---
```

## Guardrails

- **3 Sessions, einmalig.** Nicht jaehrlich wiederholen. Jaehrlich kommt `aos-annual-review`.
- **30-Tage-Abstand.** Nicht in einer Woche durchpressen. Crew braucht Zeit zum Leben + Beobachten.
- **Drafts ok in Fokus-Tag.** Vision-Doc + Aufstellung + Scoreboard duerfen Draft sein. Polish kommt in Vision-Tag 1+2.
- **Echte 90-Day-Ziele erst in Vision-Tag 2.** Vorher sind Ziele Konzept, nicht commitment.
- **Crew muss vollstaendig dabei sein.** Wenn jemand fehlt: verschieben.
- **Save am Ende jeder Session.** Files updaten in einem Rutsch, nicht inkrementell.
- **Niemals em-dashes.**

## Verknuepfte Skills

Orchestrator. Triggert:

- `aos-vision` (Vision-Doc bauen)
- `aos-teamaufstellung` (Aufstellung erstellen)
- `aos-scoreboard` (Metrics definieren)
- `aos-90day-goals` (erste Ziele setzen)
- `aos-issue-fixing` (Themen-Liste anlegen)
- `aos-weekly-scorecard-meeting` (Cadence start)
- `aos-quarterly-sprint-plan` (next-up schedule)