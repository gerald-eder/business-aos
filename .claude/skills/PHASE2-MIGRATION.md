# Phase 2 Skill Migration — TBD

Phase 1 (this commit) renamed top-level folders + restructured TEAM-MEETINGS + renamed 4 skills + added 3 new skill stubs + marked 12 legacy skills as `deprecated: true`.

Phase 2 (next session) folds the legacy-skill content into the 10 final skills and deletes the deprecated folders.

## Final 10 Skills

| # | Skill | Type |
|---|---|---|
| 1 | aos-daily-huddle | Meeting (Cameron Herold, 7-12 min) |
| 2 | aos-weekly-scorecard-meeting | Meeting (L10, 60-90 min) |
| 3 | aos-monthly-business-review | Meeting (MBR, 2-4 h) |
| 4 | aos-quarterly-sprint-plan | Meeting (Sprint Planning, 1-2 d) |
| 5 | aos-annual-review | Meeting (Annual + 3-Year Retreat, 1-3 d) |
| 6 | aos-12-quarter-plan | Strategic (rolling 3-year forecast) |
| 7 | aos-1on1 | Meeting (per person, recurring) |
| 8 | aos-kickoff | Meeting (one-time onboarding) |
| 9 | aos-vision | Doc (V/TO refresh outside meetings) |
| 10 | aos-playbooks | Doc (Playbook + Skill library) |

## Deprecation Map (12 legacy → 10 final)

| Legacy Skill | Content Folds Into |
|---|---|
| aos-90day-goals | aos-quarterly-sprint-plan (setting+scoring) + aos-weekly-scorecard-meeting (status update) |
| aos-scoreboard | aos-weekly-scorecard-meeting (log) + aos-quarterly-sprint-plan (define+trends) |
| aos-tasks | aos-weekly-scorecard-meeting (todo review) + ad-hoc TODOS write (no own skill) |
| aos-issue-fixing | aos-weekly-scorecard-meeting (IDS section) |
| aos-teamaufstellung | aos-quarterly-sprint-plan (review) + aos-annual-review (restructure) |
| aos-people-review | aos-quarterly-sprint-plan (People Analyzer review section) |
| aos-aufgaben-audit | aos-1on1 (Delegate-Elevate audit section) |
| aos-org-checkup | aos-quarterly-sprint-plan (20-question health pulse) |
| aos-trends-report | aos-quarterly-sprint-plan (trends section) |
| aos-statusbild | aos-weekly-scorecard-meeting (pre-meeting brief) |
| aos-markt-kalender | DELETE — handled via Google Calendar + vision-traction.md „what's coming" |
| aos-klarheitspause | DELETE — personal practice, captured in JOURNAL/ |

## Phase 2 Steps

1. For each deprecated skill: read its body, extract the operational logic (agenda sections, scoring rules, FBA-score formula, file-formats), fold into the target meeting-skill body.
2. Rewrite target skill body to include the new section.
3. Test trigger phrases — make sure all the deprecated triggers still resolve (now via the meeting-skill rather than standalone).
4. Delete deprecated skill folders.
5. Update CLAUDE.md skill-routing index.
6. Update CHANGELOG.

## What stays from Phase 1

- All file structure (folders, sub-folders, skill folder renames).
- 3 new skill stubs (daily-huddle is complete, monthly-business-review + 12-quarter-plan are skeletons).
- Deprecation markers on 12 legacy skills.
- TODOS folder with `owner:` mandatory frontmatter.
- VALUE-ENGINE Excalidraw-based setup.