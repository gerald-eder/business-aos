---
type: folder-readme
scope: intelligence
applies_to: INTELLIGENCE/ — Business AOS
---

## What's here

Competitor- und Market-Research. Was passiert außerhalb der Firma das uns informiert.

## Struktur

```
INTELLIGENCE/
├── competitors/      Pro Competitor 1 File
└── market/           Market-Trends, Industry-Reports, Macro-Analysis
```

## competitors/ Frontmatter

```yaml
---
type: competitor-profile
competitor_name: "Acme Corp"
website: https://acme.com
positioning: "Premium / Mid-Market / Low-Cost"
status: direct | indirect | adjacent | legacy
last_review: 2026-05-20
pricing:
  starter: 99 EUR/mo
  pro: 299 EUR/mo
strengths: [strong-brand, ...]
weaknesses: [thin-product, ...]
sources:
  - https://...
tags: [dach, saas]
created: 2026-05-20
---
```

## market/ Frontmatter

```yaml
---
type: market-research
research_topic: "DACH SaaS Market 2026"
date: 2026-05-20
sources:
  - "Report: Gartner Magic Quadrant 2026"
  - "Industry Survey by Bitkom"
key_findings:
  - "..."
implications:
  - "..."
tags: [market, dach, saas]
created: 2026-05-20
---
```

## Filename convention

- competitors/ : `{competitor-slug}.md` (kebab-case)
- market/: `{topic-slug}-{YYYY-MM}.md`

## Lookup patterns

- **„Top-3 direct Competitors"** → competitors/ filter `status: direct` sorted by relevance
- **„Recent Market-Research"** → market/ sorted by date DESC
- **„Pricing-Comparison"** → grep `pricing:` across competitors/

## Anti-Patterns

- KEIN duplicate Research. Falls extern beauftragt: nur Synthesis hier, Original-Reports in `../DOCUMENTATION/templates/_reports/` oder Drive.
- KEINE veralteten Profiles. Quarterly review-Verpflichtung (siehe `last_review:`).
- KEINE Speculation ohne sources Frontmatter.
