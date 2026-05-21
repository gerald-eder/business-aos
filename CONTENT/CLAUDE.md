---
type: folder-readme
scope: content
applies_to: CONTENT/ — Business AOS
---

## What's here

ALLER Content dieser Firma. Per Channel ein Folder. Plus Swipe-Inspiration, plus Media-Assets als Sub-Folder.

Im Notion Company OS entspricht das der „Marketing" Spalte (Content Engine DB) PLUS „Neuigkeiten" (Updates & Announcements).

## Struktur

```
CONTENT/
├── newsletter/         Email-Newsletter (intern + extern)
├── podcast/            Podcast-Episoden
├── youtube/            YouTube-Videos
├── instagram/          Instagram-Posts + Reels
├── linkedin/           LinkedIn-Posts
├── internal-comms/     Vision Memos, CEO Updates, Headlines (internal newsletter)
├── swipes/             External Inspiration: gute Beispiele die wir studieren
└── _media/             Visual Assets: Logos, Pitch-Decks, Photo/Video raw
```

## Content-Piece Frontmatter spec

```yaml
---
type: content-piece
channel: newsletter | podcast | youtube | instagram | linkedin | internal-comms
status: idea | drafting | review | scheduled | published | archived
publish_date: 2026-06-01
posted_url: https://...
owner: "[[../../PEOPLE/{name}]]"
related_project: "[[../../04-PROJECTS/{slug}]]"     # optional
target_audience: ICP | warm-leads | customers | team
hook: "Erster Satz oder Headline-Hook"
tags: [topic, format]
created: 2026-05-20
---
```

## Filename convention

`{YYYY-MM-DD}-{slug}.md` falls dated content, sonst `{slug}.md` für evergreen pieces.

## Sub-Folder conventions

### newsletter/, podcast/, youtube/, instagram/, linkedin/

Eine .md per Piece. Optional Sub-Folder pro Saison/Serie: `youtube/founder-stories/{episode}.md`.

### internal-comms/

Vision Memos, CEO Updates, Company Headlines, Org-Announcements.

```yaml
type: internal-comm
comm_type: vision-memo | ceo-update | headline | announcement
audience: all-team | leadership | specific-team
```

### swipes/

External inspiration. Eine .md per Swipe mit URL + Why-we-like-it.

```yaml
type: swipe
swipe_type: ad | landing-page | email | post | video
source_url: https://...
why: "Was funktioniert hier"
applicable_to: newsletter | ads | landing-pages
tags: [hook, structure, design]
```

### _media/

Binary Visual Assets. Underscore-Prefix = nicht-textuell. Kann groß werden, deshalb optional `.gitignore` für große Dateien (Videos, hochauflösende Photos) + `git-lfs` Hinweis. Brand-Files (Logos, Decks) sollten ins Repo.

## Hormozi Core 4 Mapping

Hormozi's 4 Acquisition-Channels finden hier ihre Output-Heimat:

- **Warm Outreach** → CRM-Notes + `PIPELINES/kunden/` (kein Content-Folder)
- **Cold Outreach** → Templates in `internal-comms/` oder `swipes/`, Sequences via Lemlist o.ä.
- **Paid Ads** → Ad-Creatives in `_media/`, Strategy in `PLAYBOOK LIBRARY/sops/paid-ads.md`
- **Content** → newsletter, podcast, youtube, instagram, linkedin

Framework-Erklärung selbst: `../PLAYBOOK LIBRARY/skills/hormozi-core-4.md`.

## Anti-Patterns

- KEINE People-Profile hier. Author wird via Wikilink zu `../PEOPLE/{name}` referenziert.
- KEINE Tasks hier. Production-Tasks gehören nach `../03-TASKS/` mit `project:` Frontmatter.
- KEINE großen Binary-Assets ungated commiten. `.gitignore` + git-lfs Hinweis im README.
