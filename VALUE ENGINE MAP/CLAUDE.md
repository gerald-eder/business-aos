---
type: folder-readme
scope: value-engine-map
applies_to: VALUE ENGINE MAP/ — Business AOS
---

## What's here

Die Mechaniken die Wert in dieser Firma schaffen. Eine Engine = ein wiederholbarer Mechanismus der Input in messbaren Wert umwandelt.

Im scalable.co Company OS entspricht das „Value Engines" unter Firmen Wiki.

## Struktur

```
VALUE ENGINE MAP/
├── value-engines.md           (Übersicht aller Engines)
├── customer-acquisition.md    (Lead → Customer Engine)
├── customer-delivery.md       (Customer → Outcome Engine)
├── product-development.md     (Idea → Shipped Engine)
└── ...
```

`value-engines.md` ist die Map-Overview. Pro Engine ein eigenes File mit Details.

## Frontmatter (pro Engine)

```yaml
---
type: value-engine
engine_name: "Customer Acquisition"
engine_category: marketing | sales | product | ops | finance
stages: [lead, qualified, proposal, won, onboarded]
input: "Cold prospect"
output: "Paying customer"
owner: "[[../PEOPLE/{name}]]"
kpi: "[[../SCOREBOARD/customer-acquisition-rate]]"
playbook: "[[../PLAYBOOK LIBRARY/workflows/sales-engine]]"
health: green | yellow | red
last_review: 2026-05-20
created: 2026-05-20
---
```

## Engine-Beispiele

| Engine | Input | Output | Owner |
|---|---|---|---|
| Customer Acquisition | Cold Prospect | Paying Customer | Sales-Lead |
| Customer Delivery | Onboarded Customer | Successful Outcome | Fulfillment-Lead |
| Product Development | Validated Idea | Shipped Feature | Product-Lead |
| Content Engine | Topic-Idea | Published Piece | Content-Lead |
| Hiring Engine | Open Role | Filled Position | HR-Lead |

## Engine-Health-Check

Quarterly per Engine reviewen:
- Throughput konstant?
- Bottleneck identifiziert?
- KPI on-target?
- Playbook aktuell?

## Lookup patterns

- **„Welche Engine ist red?"** → grep `health: red`
- **„Engine-Owner pro Bereich"** → `engine_category: {X} AND owner:`

## Anti-Patterns

- KEINE Tasks hier. Tasks → `../03-TASKS/`
- KEIN duplicate Process-Docs. Process-Detail lebt in `../PLAYBOOK LIBRARY/workflows/`, hier nur Engine-Definition.
- KEINE Engine ohne KPI. Ohne Messung keine Engine.
