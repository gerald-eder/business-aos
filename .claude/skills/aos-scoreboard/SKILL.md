---
name: aos-scoreboard
description: Use when user asks for "Scoreboard eintragen", "KPI Update", "Wochenmetrics", "Zahlen der Woche", "Metric definieren", "Metric anlegen", "wie laufen unsere Zahlen", "Trend-Analyse", "welche Metrics sind ausserhalb Plan". Manages weekly Scoreboard. Three modes: define metrics, log weekly, trend-analysis. Writes to "SCOREBOARD/metrics.md" + "SCOREBOARD/_weekly/".
---

# Scoreboard-Skill

Verwaltet das woechentliche Scoreboard. 5 bis 15 Zahlen die auf einen Blick zeigen wie gesund das Business ist. Metriken definieren, Werte loggen, Trends erkennen.

## Trigger

User sagt: "Scoreboard eintragen", "Zahlen der Woche", "KPI-Update", "Metric definieren", "Wie laufen unsere Zahlen", "Trend-Analyse", "Was ist ausserhalb Plan", "Wochen-Review".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Woche: !`date +%G-W%V`

## Daten-Folder

| File | Zweck |
|---|---|
| `SCOREBOARD/metrics.md` | Metric-Definitionen (Name, Owner, Ziel, Schwellen) |
| `SCOREBOARD/_weekly/YYYY-WNN.md` | Woechentliche Eintraege |
| `DOCUMENTATION/aufstellung.md` | Seat-Owner-Validation |

**Wochen-Format:** ISO 8601 `YYYY-WNN`. Beispiel `2026-W07`. Woche 1 ist die mit dem ersten Donnerstag des Jahres.

## Metric-Status

Pro Metric wird der aktuelle Wert gegen das Ziel geprueft:
- **im_plan** (gruen) - erreicht oder uebertroffen
- **ausserhalb_plan** (rot) - unter Ziel-Schwelle

## Modi

### Modus A: Metric definieren

Wenn Scoreboard neu oder Metric hinzu.

**Schritt 1.** Read `SCOREBOARD/metrics.md`. Wenn nicht existiert: anlegen.

Aktuelle Tabelle zeigen.

**Schritt 2.** Pro neuer Metric sammle:

1. **Metric-Name** was wird gemessen? Beispiel "Woechentlicher Umsatz", "Neue Kunden", "Webseiten-Besucher".
2. **Owner** eine Person die verantwortlich ist.
3. **Ziel** Target-Wert. Beispiel "50.000 EUR", "10".
4. **Frequenz** woechentlich (Standard) oder monatlich.
5. **Gruen-Schwelle** ab wann "im_plan". Beispiel ">= 50.000".
6. **Rot-Schwelle** ab wann "ausserhalb_plan". Beispiel "< 50.000".

**Schritt 3.** Validate:
- **5-15 Metrics total.** Weniger: blinde Flecken. Mehr: Fokus verloren.
- **Ein Owner pro Metric.** Nicht geteilt.
- **Messbar.** Eine spezifische Zahl, nicht subjektiv.
- **Leading Indicators bevorzugen.** Aktivitaet (Calls, Demos) ist besser als Ergebnis (Umsatz) weil frueher.
- **Seat-Alignment.** Cross-check gegen `DOCUMENTATION/aufstellung.md`. Wenn Metric nicht zu Seat passt: flag.

**Schritt 4.** Update `SCOREBOARD/metrics.md` mit neuer Zeile. Diff zeigen.

Format `SCOREBOARD/metrics.md`:

```markdown
---
note-type: scoreboard-metrics
last_review: 2026-04-01
---

# Scoreboard-Metrics

| Metric | Owner | Ziel | Frequenz | Gruen | Rot |
|---|---|---|---|---|---|
| Woechentlicher Umsatz | gerald | 50.000 EUR | woechentlich | >= 50.000 | < 50.000 |
| Neue Kunden | anna | 10 | woechentlich | >= 10 | < 10 |
```

### Modus B: Woche loggen

**Schritt 1.** Bestimme Woche. User-Angabe oder aktuelle ISO-Woche.

Wenn `SCOREBOARD/_weekly/YYYY-WNN.md` existiert: fragen "Woche NN existiert schon. Updaten oder andere Woche?".

**Schritt 2.** Read `SCOREBOARD/metrics.md`.

**Schritt 3.** Pro Metric: "Wert fuer {Metric-Name} diese Woche?"

Wert annehmen und automatisch Status berechnen:
- Vergleich gegen Gruen/Rot-Schwellen.
- Set `im_plan` oder `ausserhalb_plan`.

**Schritt 4.** Write `SCOREBOARD/_weekly/YYYY-WNN.md`.

Format:

```markdown
---
note-type: scoreboard-entry
week: 2026-W07
recorded: 2026-02-15
recorded_by: gerald
---

| Metric | Owner | Ziel | Aktuell | Status |
|---|---|---|---|---|
| Woechentlicher Umsatz | gerald | 50.000 EUR | 52.000 EUR | im_plan |
| Neue Kunden | anna | 10 | 7 | ausserhalb_plan |

## Notizen

- Umsatz wegen Sonderdeal mit Acme.
- Neue Kunden unter Plan, Bouncer-Cleanup verzoegert.
```

Diff zeigen. User-Approval.

**Schritt 5.** Off-Track-Hinweis. Pro ausserhalb_plan-Metric: "Sollte in naechstem Wochenmeeting diskutiert werden. Bei 3+ Wochen in Folge: Thema via `aos-issue-loesen` anlegen."

### Modus C: Trend-Analyse

**Schritt 1.** Read alle Files in `SCOREBOARD/_weekly/`. Sort nach Wochen-Nummer. Fokus auf letzte 13 Wochen (ein Quartal).

**Schritt 2.** Trend-Tabelle pro Metric:

```
Woechentlicher Umsatz (gerald) - Ziel: 50.000 EUR
W01: 48K [X]  W02: 51K [OK]  W03: 49K [X]  W04: 55K [OK]
W05: 52K [OK]  W06: 47K [X]  W07: 53K [OK]  W08: 50K [OK]
W09: 54K [OK]  W10: 51K [OK]  W11: 48K [X]  W12: 52K [OK]
W13: 55K [OK]

Im Plan: 9/13 Wochen (69%)
Aktuelle Serie: 1 Woche im Plan
```

**Schritt 3.** Patterns flaggen:
- **3+ Wochen in Folge ausserhalb_plan:** "Metric '{Name}' seit {N} Wochen ausserhalb. Systemisches Problem. Thema via `aos-issue-loesen` anlegen."
- **Trending down ueber 4+ Wochen:** auch wenn einzelne Wochen ok, fallender Trend flaggen.
- **>50% ausserhalb_plan:** "Ist das Ziel realistisch? Oder dahinter ein groesseres Problem?"

**Schritt 4.** Eskalation. Bei 3+ Wochen Off-Track:
"Metric '{Name}' seit {N} Wochen ausserhalb_plan. Das ist Pattern, nicht One-Off.
1. Thema anlegen zur Ursachen-Analyse (Skill `aos-issue-loesen`).
2. Pruefen ob Ziel angepasst werden muss.
3. In naechstem Wochenmeeting diskutieren."

## Guardrails

- **Diff vor Write.** Immer Approval.
- **Keine Metric ueberspringen.** Beim Wochen-Log: alle definierten Metriken abfragen. Wenn Wert fehlt: als "missing" markieren, nicht stillschweigend skippen.
- **Wochen-Format pruefen.** `YYYY-WNN` mit NN 01-53.
- **Metric-Definitionen respektieren.** Schwellen aus `metrics.md` automatisch anwenden. User darf Status nicht manuell ueberschreiben.
- **Eskalation nicht alarmistisch.** Trend-Flag sind Vorschlaege. Daten objektiv, User entscheidet.
- **Beim Wochenmeeting:** Nur aktuelle Woche zeigen. Trend-Analyse separat.
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-wochenmeeting` - liest aktuelles Scoreboard in Sektion 2
- `aos-issue-loesen` - off-track Metrics werden zu Issues
- `aos-jahresplanung` - reviewt Metric-Set jaehrlich
- `aos-quartalsplanung` - reviewt Trends pro Quartal
- `aos-aufstellung` - Seat-Owner-Validation

## Read-Only-Prinzip

Andere Skills lesen `SCOREBOARD/`. **Nur dieser Skill schreibt dorthin.**