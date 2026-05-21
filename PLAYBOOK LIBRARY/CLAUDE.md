---
type: folder-readme
scope: playbooks
applies_to: PLAYBOOK LIBRARY/ — Business AOS
---

## What's here

Alles was die Firma „weiß zu tun": atomic Skills, Standard Operating Procedures, Multi-Step Workflows. Reusable Know-how, das AI + Team gleichermaßen nutzen.

Im Notion Company OS entspricht das der „Playbook Library" + AI-Skills + Team-SOPs.

## Struktur

```
PLAYBOOK LIBRARY/
├── skills/         Atomic AI skills (Hormozi-Frameworks, Karpathy-Patterns, etc.)
├── sops/           Standard Operating Procedures (manuelle Prozess-Schritte)
└── workflows/      Orchestrated Multi-Step Workflows (skills + sops + tools kombiniert)
```

## skills/ — Atomic AI Capabilities

Single-concern, callable in many contexts. Typisch: ein Framework oder eine Technique.

Beispiele:
- `hormozi-core-4.md` — Acquisition-Channel-Framework (Warm/Cold/Ads/Content)
- `hormozi-value-equation.md` — Dream-Outcome / Perceived-Likelihood / Time / Effort
- `hormozi-grand-slam-offer.md` — Offer-Design Framework
- `hormozi-money-models.md` — Pricing-Modelle
- `karpathy-3-ops.md` — Ingest / Query / Lint Wiki-Modell
- `decision-toolkit.md` — Reversible vs Irreversible Decisions

### skills/ Frontmatter spec

```yaml
---
type: skill
skill_name: "Hormozi Core 4"
category: marketing | sales | product | ops | strategy | framework
when_to_use: "When designing acquisition channel mix"
related_skills: [hormozi-value-equation, hormozi-grand-slam-offer]
source: "100M$ Leads, Alex Hormozi"
created: 2026-05-20
---
```

## sops/ — Standard Operating Procedures

Schritt-für-Schritt-Anleitung für wiederkehrende Tätigkeiten. Owner-bound, audit-fähig.

Beispiele:
- `sales-discovery-call.md`
- `customer-onboarding.md`
- `monthly-financial-close.md`
- `new-hire-onboarding.md`
- `incident-response.md`

### sops/ Frontmatter spec

```yaml
---
type: sop
sop_name: "Customer Onboarding"
owner: "[[../../PEOPLE/{name}]]"
trigger: "When a customer signs the contract"
output: "Customer fully set up + first-week check-in scheduled"
last_review: 2026-05-20
version: 1.0
tags: [sales, onboarding]
created: 2026-05-20
---

## Steps

1. ...
2. ...

## Failure Modes

- ...
```

## workflows/ — Orchestrated Processes

Multi-Step Workflows die mehrere Skills + SOPs + Tools verknüpfen. Können automatisierbar sein (n8n, GHL-Workflow, Zapier).

Beispiele:
- `content-engine.md` — End-to-end Content-Production-Workflow
- `weekly-l10-meeting.md` — EOS Level-10 Meeting Workflow
- `quarterly-planning.md` — V/TO + Milestones-Setting + Cascade

### workflows/ Frontmatter spec

```yaml
---
type: workflow
workflow_name: "Content Engine"
duration: ongoing | one-time | weekly | monthly | quarterly
owner: "[[../../PEOPLE/{name}]]"
skills_used: [hormozi-content, framework-x]
sops_used: [video-production, newsletter-publishing]
tools_used: [airtable, notion, lemlist]
automation: manual | partial | full
created: 2026-05-20
---
```

## Hormozi Core 4 Integration

Hormozi's Framework ist atomic skill in `skills/hormozi-core-4.md`. Per Channel:
- Warm Outreach SOP → `sops/warm-outreach.md`
- Cold Outreach SOP → `sops/cold-outreach.md`
- Paid Ads SOP → `sops/paid-ads-meta.md`, `sops/paid-ads-google.md`
- Content Workflow → `workflows/content-engine.md`

## Anti-Patterns

- KEIN Mix von skills + sops in einer Datei. Trennen.
- KEINE Workflows ohne klaren Trigger + Output. Definition-of-done muss explizit sein.
- KEINE SOPs ohne Owner. Wer pflegt das Dokument?
- KEIN „we should do X" ohne Versions-Frontmatter + last_review.
