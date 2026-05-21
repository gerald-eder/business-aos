---
type: folder-readme-template
scope: scorecards-subfolder
applies_to: SCOREBOARD/ — Business AOS
---

## What's here

Metrics tracking, weekly cadence. Pro Metric eine Definitions-Datei + wöchentliche Entries.

## Two-File-Pattern

```
SCOREBOARD/
  {metric-slug}.md                        # measurable definition (target, unit, threshold)
  _weekly/
    {YYYY-Www}-{metric-slug}.md           # weekly entry (value, status, delta)
```

## Frontmatter — Definition file `{metric}.md`

```yaml
---
type: measurable
name: MRR
unit: EUR | count | percent | hours
target: 50000
target_period: weekly | monthly | quarterly | annual
direction: up-is-good | down-is-good
critical_threshold: 30000          # rot
yellow_threshold: 40000            # gelb (target ist grün)
business: umsatzai | edervest | ... # optional
data_source: stripe-mcp | manual | mcp-gsheet | notion-mcp
owner: gerald | agent:openclaw
status: active | paused | retired
created: 2026-05-20
---
```

## Frontmatter — Weekly Entry `_weekly/{YYYY-Www}-{metric}.md`

```yaml
---
type: scorecard-entry
measurable: [[../mrr]]
week: 2026-W21
value: 32000
delta_vs_last_week: +2000
delta_vs_target: -18000
status: green | yellow | red
recorded_by: agent:openclaw | gerald | human:naveed
recorded_at: 2026-05-25T18:00:00Z
note: 'Optional context about anomalies'
---
```

## EOS Scorecard-Mapping

Klassisches EOS-Scorecard hat 5-15 weekly metrics pro Business. Beispiele:

| Business | Metric | Target weekly |
|---|---|---|
| UmsatzAI | New leads | 50 |
| UmsatzAI | Closed deals | 2 |
| UmsatzAI | MRR | 5k EUR delta |
| Skalierer | Community signups | 10 |
| Gerald Eder | YouTube subs delta | 200 |

Aggregated dashboard: `SCOREBOARD/_dashboard.md` (auto-generated weekly).

## Lookup patterns

- **„Wo stehen wir diese Woche?"** → list `_weekly/{current-week}-*.md` per business
- **„Trend letzte 4 Wochen?"** → grep entries für metric, sort by week
- **„Rote Metrics?"** → Bases-Query: `WHERE type = scorecard-entry AND status = red AND week = current-week`

## Anti-patterns

- NIE Metric ohne `target` + `direction` (kein Done-Zustand)
- NIE manuell Daten eintragen wenn `data_source: stripe-mcp` (automatisierbar)
- NIE Vanity-Metrics tracken (Instagram-Likes ohne Business-Outcome)
