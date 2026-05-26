---
name: aos-vision
description: Use when user asks for "Vision setzen", "Vision review", "Strategie ueberarbeiten", "Vision-Doc updaten", "Wo wollen wir hin", "Vision-Traktion bauen", or wants to define/refresh the company vision document. Walks through 8 sections (Kernwerte, Sweet-Spot, 10-Jahres-Ziel, Marketing-Strategie, 3-Jahres-Bild, 1-Jahres-Plan, Top-Quartals-Ziele, offene Themen). Writes to DOCUMENTATION/vision-traction.md.
---

# Vision-Skill

Definiert oder aktualisiert das Vision-Dokument der Firma. Ein einziges File, acht Sektionen. Das ist das Strategie-Manifest, das jede andere Entscheidung (90-Day-Ziele, Scoreboard, Aufstellung) speist.

## Trigger

User sagt eines von: "Vision setzen", "Vision review", "Vision updaten", "Strategie ueberarbeiten", "Wo wollen wir hin", "10-Jahres-Ziel definieren", "Marketing-Strategie schaerfen", "3-Jahres-Bild malen", "1-Jahres-Plan setzen".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`
- Quartal: !`echo "$(date +%Y)-Q$(( ($(date +%-m) - 1) / 3 + 1 ))"`

## Workflow

### Schritt 1: Bestand erfassen

Read parallel:
- `DOCUMENTATION/vision-traction.md` (falls existiert)
- `DOCUMENTATION/ueberblick.md`
- `DOCUMENTATION/marke.md`
- `DOCUMENTATION/strategie.md`
- `DOCUMENTATION/wunschkunde-icp.md`

Wenn `vision-traction.md` existiert: Diff zeigen, fragen ob refresh oder ueberschreiben. Wenn nicht: neu anlegen.

### Schritt 2: Acht Sektionen durchgehen

Pro Sektion: kurze Erklaerung, dann User-Input einholen oder bestehenden Wert reviewen.

**1. Kernwerte (3-7 Stueck).** Nicht-verhandelbare Prinzipien. Du heuerst, feuerst, belohnst danach. Format: `**Wertname** - Was es in der Praxis heisst.`

**2. Sweet-Spot.** Schnittmenge aus Passion und Nische.
- Antrieb / Mission: warum existiert die Firma jenseits von Geld?
- Nische: was machst du nachweislich besser als alle anderen? Spezifisch.

**3. 10-Jahres-Ziel.** Ein einziges grosses messbares Ziel. Beispiel: "30 Mio EUR Umsatz" oder "100.000 zahlende Kunden DACH".

**4. Marketing-Strategie.**
- Zielmarkt: konkretes ICP (Demografie, Psychografie, Schmerzen).
- 3 Alleinstellungsmerkmale.
- Beweisbarer Prozess: dein wiederholbarer Liefer-Prozess, mit Namen.
- Garantie: was garantierst du? Soll mutig wirken.

**5. 3-Jahres-Bild.** Was sieht jemand der die Firma in 3 Jahren besucht? Messbar:
- Umsatz-Ziel
- Profit-Ziel
- Teamgroesse
- 3-5 Bullet-Points Zustands-Beschreibung

**6. 1-Jahres-Plan.** Was muss in 12 Monaten wahr sein damit das 3-Jahres-Bild realistisch bleibt?
- Umsatz-Ziel Jahresende
- Profit-Ziel Jahresende
- 3-5 messbare Meilensteine

**7. Top-Quartals-Ziele.** 3-7 Ziele fuer das laufende Quartal die das 1-Jahres-Ziel sichern. Diese werden später als einzelne 90-DAY-GOALS/current/{slug}.md Files angelegt (via aos-quarterly-sprint-plan).

**8. Offene Themen.** Liste der Probleme/Entscheidungen die noch ungeloest sind. Format: ein Bullet pro Thema, kurz. Später als 05-ISSUES/open/ getrackt und im aos-weekly-scorecard-meeting IDS-resolved.

### Schritt 3: File schreiben

Write to `DOCUMENTATION/vision-traction.md` mit Frontmatter:

```yaml
---
note-type: vision-doc
status: current
created: !`date +%Y-%m-%d`
last_review: !`date +%Y-%m-%d`
next_review: ein Jahr ab heute
tags: [vision, strategie, manifest]
---
```

Body: die 8 Sektionen als H2. Wikilinks fuer jede Person die als Owner auftaucht (`[[PEOPLE/{slug}]]`).

### Schritt 4: Naechste Schritte ausgeben

Knapper Output:
- Vision-Doc gespeichert: `DOCUMENTATION/vision-traction.md`
- Naechster Trigger: "90-Day-Ziele aus Vision ableiten" (→ via aos-quarterly-sprint-plan)
- Naechster Trigger: "Scoreboard aus Vision ableiten" (→ via aos-kickoff oder aos-annual-review)
- Naechster Review: in einem Jahr (oder bei Quartalsplanung naechster Refresh-Sektion 7)

## Anti-Patterns

- Vision-Doc nicht als Marketing-Text schreiben. Klartext, keine Wischi-Waschi-Formulierungen.
- 10-Jahres-Ziel ist EIN Ziel, nicht drei. Wenn du nicht waehlen kannst, war keines davon das Echte.
- Marketing-Strategie braucht messbare Antworten, nicht "Unsere Kunden sind alle die wachsen wollen".
- Niemals em-dashes. Punkte, Kommas, Doppelpunkte oder umformulieren.

## Ressourcen

- Template: keine separate Template-Datei. Sektionen-Liste lebt in diesem Skill.
- Verknuepfte Skills: `aos-annual-review`, `aos-quarterly-sprint-plan`, `aos-kickoff`.