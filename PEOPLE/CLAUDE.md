---
type: folder-readme
scope: people
applies_to: PEOPLE/ — Business AOS
---

## What's here

Single Source of Truth für ALLE Personen die mit dieser Firma in Beziehung stehen: Employees, Externe Kontakte, Recruiting-Talents, Sales-Leads, Partner, Vendors. EINE physische Folder, differenziert via Frontmatter.

Im scalable.co Company OS entspricht das der „Kontakte" DB + „Mitarbeiter Verzeichnis".

## Frontmatter spec

```yaml
---
type: person
person_type: employee | contact | candidate | lead | partner | vendor
name: "Max Mustermann"
role: "Founder" | "CMO" | "Buchhaltung" | ...
company: "[[../COMPANIES/{slug}]]"
email: max@example.com                  # NIE in Repo wenn sensitive — env-var ref
phone: +43...                           # NIE in Repo wenn sensitive
linkedin: https://linkedin.com/in/...
location: Wien, AT
team:                                   # nur bei person_type: employee
  - "[[../DOCUMENTATION/team/teams|sales]]"
last_interaction: 2026-05-15
tags: [sales-team, technical]
created: 2026-05-20
---
```

## Filename convention

`{firstname-lastname}.md` (kebab-case). Beispiele:
- `max-mustermann.md`
- `anna-mueller.md`

## person_type values

| Value | Bedeutung |
|---|---|
| `employee` | Aktiver Mitarbeiter der Firma |
| `contact` | Externer Kontakt (Customer-Side, Partner-Side, etc.) |
| `candidate` | Recruiting-Kandidat (im Funnel via PIPELINES/talents/) |
| `lead` | Sales-Lead (im Funnel via PIPELINES/kunden/) |
| `partner` | Strategischer Partner |
| `vendor` | Service-Provider, Lieferant |

## Lookup patterns

- **„Alle Mitarbeiter"** → grep `person_type: employee`
- **„Sales-Team"** → grep `team: [[../DOCUMENTATION/team/teams|sales]]`
- **„Aktive Leads"** → grep `person_type: lead AND last_interaction > today - 30`
- **„Talent-Pool"** → grep `person_type: candidate`

## External CRM Integration

Falls operatives CRM extern existiert (z.B. GoHighLevel Sub-Account):
- File hier ist Stub mit `external_crm_id:` Frontmatter
- Voll-Daten leben im externen System
- Repo hat nur brain-relevant fields (Notes, Last-Interaction, Tags)

## Anti-Patterns

- KEINE zweite People-DB irgendwo. Recruiting-Talents leben hier mit `person_type: candidate`, NICHT in `../PIPELINES/talents/people/`.
- KEINE sensitive PII (Geburtstag, Adresse) wenn nicht zwingend nötig. Compliance.
- People NIE als plain text — IMMER Wikilinks aus anderen Files.
