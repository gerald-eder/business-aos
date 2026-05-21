---
type: folder-readme
scope: pipelines
applies_to: PIPELINES/ — Business AOS
---

## What's here

Process-Layer für Deal-/Talent-Pipelines. Jede Pipeline ist ein Funnel mit Stages. PIPELINES enthält PROZESS-Files (Deal-Records, Stage-Logs, Interview-Notes). Profile selbst leben in `../CRM/`.

Im Notion Company OS entspricht das den 4 Pipeline-DBs unter „Pipelines": Kunden Pipeline, People Pipeline (Recruiting), Financing Pipeline, M&A Deal-Pipeline.

## Struktur

```
PIPELINES/
├── kunden/                          # Sales Pipeline (Customer Acquisition)
├── talents/                         # Recruiting Pipeline
├── financing/                       # Capital Raising / Investor Pipeline
└── mergers-and-acquisitions/        # M&A Deal Flow
```

## Frontmatter spec (Deal-Record)

```yaml
---
type: deal
pipeline: kunden | talents | financing | mergers-and-acquisitions
stage: lead | qualified | proposal | negotiation | closed-won | closed-lost
value_eur: 50000                                  # estimated deal value
probability: 70                                   # 0-100
expected_close: 2026-08-15
company: "[[../../COMPANIES/{slug}]]"         # primary entity for kunden/m&a/financing
person: "[[../../PEOPLE/{slug}]]"             # primary entity for talents
owner: "[[../../PEOPLE/{name}]]"              # internal owner (sales-rep, recruiter)
last_activity: 2026-05-15
next_action: 2026-05-22
notes: |
  ...
tags: [enterprise, dach]
created: 2026-05-20
---
```

## Pipeline-spezifische Conventions

### kunden/ (Sales)

- `stage:` Lead → Qualified → Proposal → Negotiation → Closed-Won / Closed-Lost
- Filename: `{company-slug}-{deal-name}.md`
- Profile-Link: `company` (primary)

### talents/ (Recruiting)

- `stage:` Sourced → Screen → Interview-1 → Interview-2 → Offer → Hired / Rejected
- Filename: `{candidate-slug}-{role}.md`
- Profile-Link: `person` (`person_type: candidate` in CRM)

### financing/

- `stage:` Outreach → Pitch → Term-Sheet → Due-Diligence → Closed
- Filename: `{investor-slug}-{round}.md`
- Profile-Link: `company` (Investor) + `person` (Partner)

### mergers-and-acquisitions/

- `stage:` Identified → LOI → Due-Diligence → Negotiation → Closed
- Filename: `{target-slug}.md`
- Profile-Link: `company` (Target)

## Lookup patterns

- **„Pipeline-Value letzten Monat"** → sum `value_eur * (probability/100)` per stage
- **„Recruiting in Interview-Phase"** → `pipeline: talents AND stage: interview-*`
- **„Stale Deals"** → `last_activity < today - 14`

## Anti-Patterns

- KEINE People-/Company-Profile hier. Die leben in `../CRM/`. Hier nur Deal-/Process-Files mit Wikilinks.
- KEIN externer CRM-Bypass. Wenn GoHighLevel/HubSpot SSoT ist, Vault-Deals sind Stubs mit `external_crm_id`.
- KEIN Mix von Pipeline-Stages über Pipelines hinweg. Jede Pipeline hat eigene Stages.
