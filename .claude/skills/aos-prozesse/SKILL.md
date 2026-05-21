---
name: aos-prozesse
description: Use when user asks for "Prozess dokumentieren", "SOP anlegen", "wie machen wir X", "Prozess vereinfachen", "Prozess auditen", "FBA-Score", "welche Prozesse haben wir", "Schritte fuer Y", "Prozess updaten". Documents, simplifies, and audits the core processes. Each process has one owner, an FBA-Score (Followed-By-All, 0-100), and a numbered checklist of steps. Target FBA: 80%+.
---

# Prozesse-Skill

Dokumentiert, vereinfacht und auditiert die Kern-Prozesse der Firma. Jede Firma hat eine Handvoll Prozesse die als Checkliste dokumentiert, auf das Wesentliche vereinfacht, und von allen befolgt werden muessen.

## Trigger

User sagt: "Prozess dokumentieren", "SOP anlegen", "wie machen wir X", "Prozess vereinfachen", "Prozess updaten", "welche Prozesse haben wir", "Prozesse auditen", "FBA-Score", "Schritte fuer Y reduzieren", "Onboarding-Prozess", "Sales-Prozess".

## Heutiger Kontext

- Datum: !`date +%Y-%m-%d`

## Daten-Folder

| File | Zweck |
|---|---|
| `PLAYBOOK LIBRARY/sops/prozess-NNN-{slug}.md` | Prozess-Files |
| `DOCUMENTATION/vision-traction.md` | Sweet-Spot + Beweisbarer Prozess (Alignment) |
| `DOCUMENTATION/aufstellung.md` | Owner-Validation |

## Prozess-File-Format

```yaml
---
note-type: prozess
id: prozess-001
title: "Kunden-Onboarding"
owner: gerald
fba_score: 85
last_audited: 2026-02-14
status: aktiv       # draft | aktiv | abgekuendigt
created: 2026-01-15
---

# Kunden-Onboarding

## Zweck

Warum existiert dieser Prozess. Welches Ergebnis sichert er.

## Schritte

1. **Begruessungs-Email senden** innerhalb 1 Stunde nach Vertragsabschluss.
2. **Kickoff-Call schedulen** binnen 48 Stunden.
3. **Setup-Doku verschicken** mit Login + Onboarding-Checklist.
4. **Welcome-Pack zuschicken** physisches Welcome-Kit.
5. **Erstes Check-in nach 7 Tagen** via Anruf.
6. **30-Tage-Review** strukturierter Call.

## Notizen

Aenderungen, Begruendungen, Datums-Verlauf.
```

**Status-Werte:**
- `draft` - in Bearbeitung, noch nicht im Einsatz
- `aktiv` - dokumentiert + im Einsatz, FBA-pflichtig
- `abgekuendigt` - nicht mehr befolgt (Historie)

**File-Naming:** `prozess-NNN-slug.md`.

**FBA-Score (Followed-By-All):** Prozentwert 0-100. Wie konsistent wird der Prozess befolgt? Target 80%+.

## Modi

### Modus A: Dokumentieren

Neuer Prozess oder bestehender updaten.

**Schritt 1.** Pruefen: neuer oder Update?
- User nennt bestehenden Prozess: zum Editieren laden.
- User will neuen: weiter.

Bei Updates: bestehendes File lesen, aktuellen Stand zeigen, Aenderungen besprechen.

**Schritt 2.** Kontext reviewn:
- **Sweet-Spot + Beweisbarer Prozess** aus `DOCUMENTATION/vision-traction.md`. Prozesse muessen alignen mit wie die Firma operiert.
- **Existing Prozesse** in `PLAYBOOK LIBRARY/sops/`. Duplikate vermeiden.

"Du hast aktuell N dokumentierte Prozesse: {titel-liste}."

**Schritt 3.** Pro neuer Prozess sammle:

1. **Titel** kurz, spezifisch ("Kunden-Onboarding", "Sales-Prozess", "Deployment-Pipeline")
2. **Owner** eine Person, accountable (nie geteilt)
3. **Zweck** warum existiert er, welches Ergebnis
4. **Schritte** nummerierte Checkliste

Beim Schritte-Sammeln User leiten:
- Jeder Schritt mit Verb starten ("Senden", "Reviewn", "Schedulen", "Erstellen").
- Aim 5-20 Schritte. Mehr als 20: vorschlagen splitten.
- Spezifisch genug dass jemand Neues folgen koennte.
- Verschachtelte Schritte (1.1, 1.2) erlaubt fuer komplexe Schritte. Max 2 Ebenen tief.

**Schritt 4.** Validate.
- **Owner ist eine Person.** Cross-check `DOCUMENTATION/aufstellung.md`. Wenn nicht zu Seat passt: flag.
- **Schritte sind aktion-orientiert.** Wenn vague oder beschreibend: praezisieren.
- **Anzahl im Sweet-Spot.** 5-20.
- **Vereinfachen ist Ziel.** Wenn 25 Schritte: "Welche koennen wir streichen oder mergen?"

**Schritt 5.** ID generieren. Scan `PLAYBOOK LIBRARY/sops/`. Hoechste `prozess-NNN` + 1.

**Schritt 6.** File schreiben. Diff zeigen.

### Modus B: List

User fragt nach allen Prozessen.

**Schritt 1.** Read alle Files in `PLAYBOOK LIBRARY/sops/`. Parse Frontmatter.

**Schritt 2.** Tabelle:

```
Dokumentierte Prozesse (5 total)
ID            Titel                Owner    Status     FBA   Last-Audit
prozess-001   Kunden-Onboarding    gerald   aktiv      85%   2026-02-14
prozess-002   Sales-Pipeline       anna     aktiv      62%   2026-01-20
prozess-003   Deployment           lukas    aktiv      90%   2026-02-01
prozess-004   Hiring               gerald   draft       -    -
prozess-005   Customer-Support     anna     aktiv      45%   2026-01-15  WARN
```

FBA unter 50%: WARN markieren - Prozess ist nur auf Papier.

### Modus C: Vereinfachen

User sagt "Prozess X vereinfachen".

**Schritt 1.** File lesen.

**Schritt 2.** Pro Schritt fragen: "Ist dieser Schritt absolut noetig? Was passiert wenn er weg ist?"
- Wenn nichts kaputt geht: Kandidat fuer Streichung.
- Wenn nur "Komfort": Kandidat fuer Optionalisierung.

**Schritt 3.** Schritte die mehrfach das Gleiche tun: mergen.

**Schritt 4.** Reihenfolge optimieren. Wenn Schritt 5 Daten aus Schritt 2 nutzt: zwischen 2 und 3 schieben.

**Schritt 5.** Vor-Nachher zeigen. User-Approval. File updaten.

### Modus D: FBA-Audit

User sagt "FBA reviewn" oder "wie gut werden Prozesse befolgt".

**Schritt 1.** Read alle aktiven Prozesse.

**Schritt 2.** Pro Prozess:
1. Owner fragen oder fragen lassen: "Wie oft wird Prozess X tatsaechlich vollstaendig durchlaufen? %"
2. Letzte 10 Instanzen pruefen (wenn Daten verfuegbar).

**Schritt 3.** FBA-Score updaten. `fba_score:` + `last_audited:` Frontmatter.

**Schritt 4.** Findings:
- **FBA >= 80%:** im Plan.
- **FBA 50-79%:** "Prozess wird unregelmaessig befolgt. Pruefen ob zu komplex oder Team nicht trainiert."
- **FBA < 50%:** "Prozess existiert nur auf Papier. Vereinfachen oder Aktiv-Status entziehen."

**Schritt 5.** Niedrig-FBA-Prozesse: vorschlagen als Thema im Wochenmeeting (`aos-issue-loesen`).

## Guardrails

- **Einfacher ist besser.** Wenn 25 Schritte: splitten oder vereinfachen.
- **Aktion-orientiert.** Schritte mit Verb. Nicht "Onboarding-Phase". Sondern "Welcome-Pack zuschicken".
- **Ein Owner.** Cross-check Aufstellung.
- **FBA ehrlich.** Nicht schoenen. Wenn 45%: das ist die Wahrheit. Loesung folgt.
- **Diff vor Write.**
- **Niemals em-dashes.**

## Verknuepfte Skills

- `aos-vision` - Beweisbarer Prozess aus Sweet-Spot
- `aos-aufstellung` - Owner-Validation
- `aos-issue-loesen` - niedrig-FBA wird Thema
- `aos-org-checkup` - Prozesse sind eine der 6 Saeulen

## Read-Only-Prinzip

Andere Skills lesen `PLAYBOOK LIBRARY/sops/`. **Nur dieser Skill schreibt dorthin.**
