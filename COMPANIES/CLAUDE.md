---
type: folder-readme
scope: companies
applies_to: COMPANIES/ — Business AOS
---

## What's here

Single Source of Truth für ALLE Unternehmen mit denen wir interagieren: Kunden, Prospects, Partner, Vendors, Competitors (Vermerk), Investoren.

Im scalable.co Company OS entspricht das der „Unternehmen" DB unter Pipelines.

## Frontmatter spec

```yaml
---
type: company
company_type: kunde | prospect | partner | vendor | competitor | investor
name: "Hamacher GmbH"
website: https://hamacher.com
industry: Beratung
size: 10-50
status: active | inactive | churned
hq: Wien, AT
founded: 2015
related_people:
  - "[[../PEOPLE/{slug}]]"
related_pipeline: "[[../PIPELINES/kunden/{slug}]]"   # optional
related_competitor_intel: "[[../INTELLIGENCE/competitors/{slug}]]"   # optional, bei competitor
tags: [kunde, dach]
created: 2026-05-20
---
```

## Filename convention

`{slug}.md` (kebab-case, kein GmbH/Inc-Suffix). Beispiele:
- `hamacher.md`
- `acme-corp.md`

## Lookup patterns

- **„Aktive Customers"** → grep `company_type: kunde AND status: active`
- **„Prospect-Pipeline"** → grep `company_type: prospect` + `../PIPELINES/kunden/`
- **„Vendors"** → grep `company_type: vendor`
- **„Companies pro Industry"** → grep `industry: {X}`

## Cross-References

- Personen einer Company → wikilinks zu `../PEOPLE/` (via `company:` Frontmatter dort)
- Active Deal → `../PIPELINES/kunden/{slug}.md` mit `company:` Wikilink hierher
- Wenn Competitor: optional zusätzlicher Profile in `../INTELLIGENCE/competitors/{slug}.md`

## Anti-Patterns

- KEINE People-Profile hier. Personen leben in `../PEOPLE/` mit `company:` Wikilink hierher.
- KEINE Sensitive-Daten (Verträge, Pricing-Briefe). Die leben im Drive oder externen Vault.
- KEIN doppeltes Profile zwischen `COMPANIES/{slug}.md` und `INTELLIGENCE/competitors/{slug}.md`. COMPANIES hat das Basis-Profile, INTELLIGENCE hat die Wettbewerbs-Analyse.
