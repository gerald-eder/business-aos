# Changelog

Alle nennenswerten Änderungen an AI OS werden hier dokumentiert.

Format folgt [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versionierung folgt [Semantic Versioning](https://semver.org/lang/de/).

## [3.0.0] — 2026-05-20

### BREAKING

- **Komplettes Folder-Schema neu.** v2 hatte 11 Default-Team-Folder (kunden/, projekte/, mitarbeiter/, marketing/, fulfillment/, finance-hr-admin/, vertrieb/, meetings-intern/, prozesse/, ablage/, 00-inbox/). v3 hat 21 semantisch konsolidierte Folder mit klarer Naming-Convention.
- **Folder-Naming-Convention:**
  - `00-05` Prefix: Daily Operations Folder (Inbox, Notes, Meetings, Tasks, Projects, Issues). Numerierung signalisiert Workflow-Reihenfolge.
  - UPPERCASE ohne Prefix: Strategy, Knowledge, CRM, Content Layers.
  - lowercase: System-Folder (`docs/`, `.claude/`).
- **EOS + scalable.co + Hormozi + EOS-Minimal Compatible.** v3 ist 1:1-kompatibel mit EOS-Minimal Notion-Template (Simo) UND scalable.co Company OS (team-e), plus Hormozi-Frameworks als Skills.

### Added — 21-Folder-Schema

**Numerierte Daily Operations (6):**

- `00-INBOX/` — Transient Capture (Openclaw, Voice, Email)
- `01-NOTES/` — Synthesis, Thinking, Research
- `02-MEETING-NOTES/` — Alle ad-hoc Meetings (Customer, Internal, 1-on-1)
- `03-TASKS/` — Execution (folder-as-status: open/in-progress/done/cancelled)
- `04-PROJECTS/` — Initiatives mit Endpunkt
- `05-ISSUE LIST/` — Problems (folder-as-status: open/in-progress/resolved/wontfix)

**Strategy + Cadence (7):**

- `WEEKLY-TODOS/` — Wöchentliche Top-Focus (curated subset of 03-TASKS via Wikilinks)
- `90-DAY GOALS/` — Quarterly Rocks (current/, archive/)
- `HIGHLIGHTS/` — Wins, Lessons, EOS-Headlines
- `BIG5-MEETINGS/` — Top-Tier Recurring Strategy Meetings (L10, Off-Site, Annual, Board)
- `SCOREBOARD/` — KPI Scoreboard + Weekly Tracker
- `DECISIONS/` — Decision Records (mit "Why")
- `DAILY-LOG/` — Append-Only Daily Activity Log

**Knowledge + Reference (4):**

- `DOCUMENTATION/` — Identity (ueberblick, marke, strategie, wunschkunde-icp, tools, richtlinien), vision-traction, annual-goals/, team/ (aufstellung + teams + job-roles), glossary/, history/, templates/
- `INTELLIGENCE/` — Competitor + Market Research
- `VALUE ENGINE MAP/` — Wert-schaffende Mechaniken
- `PLAYBOOK LIBRARY/` — skills/ (atomic AI capabilities), sops/ (Standard Operating Procedures), workflows/ (orchestrated multi-step)

**CRM (3):**

- `PEOPLE/` — Single source ALLE Personen (frontmatter `person_type:` employee | contact | candidate | lead | partner | vendor)
- `COMPANIES/` — Single source ALLE Unternehmen
- `PIPELINES/` — 4 Funnels: kunden, talents (Recruiting), financing, mergers-and-acquisitions

**Content (1):**

- `CONTENT/` — Per-Channel: newsletter, podcast, youtube, instagram, linkedin, internal-comms (Vision Memos, CEO Updates), swipes (External Inspiration), _media (Brand-Assets, Logos, Decks)

### Added — Specs + Docs

- **Folder-as-status für 03-TASKS + 05-ISSUE LIST.** Status ist Folder-Location, nicht Frontmatter-Property. Move file = change status.
- **Sub-Folder CLAUDE.md per Folder.** Jeder Top-Level + wichtige Mid-Level-Folder hat eigenes Routing-Manifest mit Frontmatter-Spec, Filename-Convention, Lookup-Patterns, Anti-Patterns.
- **`docs/notion-mapping.md`** — dokumentiert 1:1-Mapping zwischen Folder und Notion Company OS DBs (scalable.co + EOS-Minimal).
- **Hormozi-Framework-Integration.** Core 4 als atomic Skill in `PLAYBOOK LIBRARY/skills/hormozi-core-4.md`, plus Value-Equation, Grand-Slam-Offer, Money-Models, Lead-Magnets als weitere Skills.
- **EOS-Cascade explicit.** `_rules.md` §14 dokumentiert Goal-Hierarchy von V/TO → Annual → 90-Day Rocks → Projects → Tasks → Weekly-Focus → Daily-Log.

### Changed

- **Identity-Files moved to `DOCUMENTATION/`.** `ueberblick.md`, `marke.md`, `strategie.md`, `wunschkunde-icp.md`, `tools.md`, `richtlinien.md` leben jetzt unter `DOCUMENTATION/`.
- **`company/` Folder abgeschafft.** Inhalt aufgelöst nach `DOCUMENTATION/`, `VALUE ENGINE MAP/`, `01-NOTES/`, `INTELLIGENCE/`.
- **PEOPLE + COMPANIES als Top-Level.** Vorher `CRM/people/` + `CRM/companies/`, jetzt direkt als Top-Level-Folder.
- **`GOALS/` aufgesplittet.** Milestones → `90-DAY GOALS/`, Headlines → `HIGHLIGHTS/`, V/TO + Annual → `DOCUMENTATION/`.
- **`SCORECARDS/` → `SCOREBOARD/`** (EOS-Minimal-Naming).
- **`PLAYBOOKS/` → `PLAYBOOK LIBRARY/`** (scalable.co-Naming).
- **`MEETING-NOTES/` → `02-MEETING-NOTES/`** + neu: `BIG5-MEETINGS/` für strategische Cadences separat.
- **Neue Folder:** `00-INBOX/`, `WEEKLY-TODOS/`, `BIG5-MEETINGS/`, `DAILY-LOG/`, `VALUE ENGINE MAP/`.
- **CLAUDE.md, AGENTS.md, _rules.md, INSTALL.md, KONTEXT.md, README.md** alle neu geschrieben für v3-Schema.

### Removed

- Alle v2-Default-Team-Folder: `marketing/`, `vertrieb/`, `fulfillment/`, `finance-hr-admin/`, `mitarbeiter/`, `meetings-intern/`, `kunden/`, `projekte/`, `prozesse/`, `ablage/`, `00-inbox/`.
- v2-Konzept "Team = Mini-Firma mit eigenen Sub-Foldern". v3 trennt Org-Struktur (`DOCUMENTATION/team/`) von Operations (03-TASKS, 04-PROJECTS, 02-MEETING-NOTES, etc.) sauber.
- `company/` Wrapper-Folder.
- `CRM/` Wrapper-Folder.

### Migration

For users on v2.0.0:

1. Pull the v3.0.0 main branch.
2. Sicherung erstellen (`cp -r "Business AOS" "Business AOS v2-backup"`).
3. Manuell migrieren:
   - `kunden/unternehmen/` → `COMPANIES/`
   - `kunden/personen/` → `PEOPLE/` (mit `person_type: contact` Frontmatter ergänzen)
   - `kunden/meetings/` + `meetings-intern/` → `02-MEETING-NOTES/` (mit `meeting_type:` Frontmatter)
   - `projekte/{name}/` → `04-PROJECTS/{slug}/`
   - `mitarbeiter/{name}/` → `PEOPLE/{slug}.md` (mit `person_type: employee`)
   - `prozesse/sops/` → `PLAYBOOK LIBRARY/sops/`
   - `prozesse/workflows/` → `PLAYBOOK LIBRARY/workflows/`
   - `prozesse/richtlinien/` → `DOCUMENTATION/richtlinien.md`
   - `marketing/`, `vertrieb/`, etc. → Outputs nach `CONTENT/{channel}/` ODER `PIPELINES/kunden/`, Org-Struktur nach `DOCUMENTATION/team/`
   - `ueberblick.md`, `marke.md`, `strategie.md`, `wunschkunde-icp.md`, `tools.md` → `DOCUMENTATION/`
   - `00-inbox/` content → `00-INBOX/`
4. `.claude/skills/` bleibt unverändert (auto-discovered by Claude Code).

## [2.0.0] — 2026-05-19

### BREAKING

- **Repo split.** `gerald-eder/agentic-os` renamed to `gerald-eder/business-aos`. The personal layer has moved to the new repo `gerald-eder/personal-ai`. Old clones with the personal layer still work, but updates will only land in the business layer.
- **Single-business scope.** Multi-biz folder `_weitere-unternehmen/` removed. One repo clone = one business. For multiple businesses, clone the repo multiple times.
- **Flattened structure.** All content from former `firma/*` is now at repo root.

### Added

- Optional sibling-detection: if `../Personal AI/` exists, business CLAUDE.md loads it as operator context.
- `bootstrap` playbook now includes folder-auto-rename to standardize the workspace folder name to `Business AOS`.

### Changed

- `CLAUDE.md`, `AGENTS.md`, `_rules.md`, `KONTEXT.md`, `README.md`, `INSTALL.md` all rewritten as business-scoped.
- Skills `audit`, `level-up`, `check-sync-status` rescoped to business layer only.

### Removed

- `personal/` folder (extracted to `gerald-eder/personal-ai`).
- `firma/_weitere-unternehmen/` (multi-biz concept dropped).
- `promote-multi-biz` playbook (if it existed).

### Migration

For users on v0.5.x or v1.0-dev:

1. Pull the v2.0.0 main branch.
2. If you had content in `firma/`, it now lives at repo root.
3. If you had content in `personal/`, clone `gerald-eder/personal-ai` as a sibling.
4. If you used `_weitere-unternehmen/`, that data is preserved in your local v1.0-dev branch; create separate Business AOS clones per business and move content manually.

## [0.5.0] — 2026-05-11

### Changed

- **Komplettes Cleanup aller User-facing Files:**
  - Branding-Verweise entfernt (kein Skalierer, kein UmsatzAI)
  - Tool-Pflicht-Verweise entfernt (kein Dropbox-Brand, kein Cowork, kein Anthropic, kein "Team Plan")
  - Anrede durchgehend "du" statt "Sie"
  - "KMU 2-15 Mitarbeiter" entfernt — generisch fuer Teams jeder Groesse
  - Cloud-Sync als Voraussetzung entfernt — funktioniert lokal und im Cloud-Storage
- **README.md komplett neu** — simpel, du-Anrede, keine Brand-/Tool-Spezifik
- **INSTALL.md komplett neu** — minimal, drei Setup-Optionen (lokal / Cloud / Git)
- **AGENTS.md** in Englisch generisch gehalten ohne Marken- oder Tool-Bias

### Architecture Decision

- **AI OS ist eine Folder-Struktur, kein Setup-Stack.** Sie funktioniert in jedem Markdown-faehigen Editor, mit jedem AI-Tool, lokal oder geteilt. Rationale: keine Tool-Bindung, keine Plan-Pflicht, kein Branding-Lock-in. Was bleibt: die Struktur und die Logik dahinter.

## [0.4.2] — 2026-05-11

### Changed

- **Files in `01-Firma Home/` umbenannt** auf pragmatischen Englisch/Deutsch-Mix (Ben-AI-Schema-Anlehnung):
  - `unsere-leistungen.md` → `organization.md`
  - `markenstimme.md` → `brand.md`
  - `unsere-kunden.md` → `wunschkunde-icp.md`
  - `strategie.md` → `strategy.md`
  - `unsere-tools.md` → `tools.md`
  - `stakeholder.md` bleibt (denglish, kurz)
- Alle Verweise in AGENTS, README, INSTALL, Onboard-Skill, audit-Skill, Default-Team-kontext, R-001 aktualisiert.

### Architecture Decision

- **Pragmatischer Naming-Mix.** Deutsch + Englisch je nachdem was klarer und kuerzer ist. Rationale: Office-Worker in DACH verstehen beide Sprachen. Klarheit + Konsistenz mit Industrie-Standards (Ben AI Context-Files) schlaegt strikte Eindeutschung.

## [0.4.1] — 2026-05-11

### Changed

- **Firmenweite Projekte unter `01-Firma Home/projekte/`** statt eigenem Top-Level-Folder. Konsistent mit "Mini-Firma"-Logik: jeder Container hat seine Projekte (Teams haben `projekte/`, jetzt auch Firma Home).
- Renumerierung: `05-Mitarbeiter/` → `04-Mitarbeiter/` (Top-Level wird kompakter).

### Architecture Decision

- **Projekte gehoeren zum jeweiligen Container.** Firmen-weite Projekte unter `01-Firma Home/projekte/`, team-spezifische unter `02-Teams/<team>/projekte/`. Rationale: ein Projekt hat immer einen Verantwortungs-Kontext — entweder Team oder Firma. Top-Level-Folder fuer alles Projekt-bezogene war redundant.

## [0.4.0] — 2026-05-11

### Changed

- **Onboard-Skill auf 4 Modi aufgebohrt:**
  - **Firma** (Erst-Setup): 7-Sektionen-Interview befuellt alle 6 Files in `01-Firma Home/` plus Mitarbeiter-Roster. Akzeptiert hochgeladene Dokumente (Brand-Brief, Pitch-Deck, ICP-Doc) zur Anreicherung.
  - **Team** (neuer Team-Folder): 4 Sektionen — Wer-wir-sind, Tools, Regeln, Glossar. Schreibt `02-Teams/<team>/kontext.md` + Skill-Vorschlaege.
  - **Unternehmen** (neuer externer Firmen-Folder): 5 Sektionen — Stammdaten, Beziehung, Schluesselpersonen, Was-wir-machen, Tonalitaet. Schreibt `03-CRM/Unternehmen/<slug>/kontext.md`.
  - **Person** (neuer externer Personen-Folder): 4 Sektionen — Basis, Verlauf, Persoenliches, Strategische Relevanz. Schreibt `03-CRM/Personen/<slug>/kontext.md` plus Backlink im Unternehmen.

### Architecture Decision

- **Onboard ist das EINE Setup-Tool fuer alle vier Bereiche.** Statt vier separate Skills (`onboard`, `neuer-kunde`, `neue-person`, `neues-team`) ein zentraler Skill mit Modus-Auswahl. Rationale: konsistente UX, ein Trigger-Verb, eine Wartungsstelle. Voice-Sample-Paste-Rule bleibt erhalten (kein Wispr-Flow-Verweis — Tool-Empfehlungen gehoeren nicht in den Skill).

## [0.3.3] — 2026-05-11

### Changed

- **CRM-Container eingefuehrt.** Unternehmen, Personen und externe Meetings wandern unter `03-CRM/`:
  - `03-Unternehmen/` → `03-CRM/Unternehmen/`
  - `04-Personen/` → `03-CRM/Personen/`
  - `07-Meetings/external/*` → `03-CRM/Meetings/` (nur externe)
- **Interne Meetings wandern in den jeweiligen Team-Folder** unter `02-Teams/<team>/meetings/`. Standups, Wochen-Reviews, Retrospektiven gehoeren zum Team, nicht ins CRM.
- Renumerierung:
  - `05-Projekte/` → `01-Firma Home/projekte/`
  - `06-Mitarbeiter/` → `04-Mitarbeiter/`
- README, AGENTS, INSTALL aktualisiert auf neue Struktur.

### Added

- `03-CRM/README.md` erklaert warum die drei Sub-Folder zusammen sind: Unternehmen (mit wem), Personen (mit wem konkret), Meetings (was wurde besprochen) — Wikilinks bauen das Wissens-Geflecht.
- `02-Teams/<team>/meetings/` als Standard-Sub-Folder fuer interne Team-Meetings.

### Architecture Decisions

- **CRM-Light als eigene Container-Schicht.** Statt Unternehmen, Personen und externe Meetings nebeneinander auf Top-Level: ein semantischer CRM-Container der die Zusammenhaenge sichtbar macht. Rationale: KMU ohne CRM-Tool nutzen diese drei Folder als Lightweight-CRM, deshalb gehoeren sie auch visuell zusammen.
- **Interne Meetings im Team-Folder.** Standups, Wochen-Reviews, Retros sind Team-Operations — sie gehoeren zum Team, nicht ins CRM. Konsistent mit "Team = Mini-Firma": jedes Team hat seine eigenen Meetings.

## [0.3.2] — 2026-05-11

### Added

- `02-Teams/marketing-vertrieb/website/` (team-spezifischer Sub-Container, leer ausser README)
- Hinweis in `_neues-team/README`: jedes Team kann eigene Sub-Container anlegen wenn sinnvoll (Beispiele: Marketing hat `website/`, Fulfillment koennte `lager/` haben, Finance koennte `buchhaltung/`)

## [0.3.1] — 2026-05-11

### Changed

- **Teams aus `07-` nach `02-` verschoben.** Direkt nach `01-Firma Home/` — Teams sind der Hauptarbeitsbereich, gehoeren nach Firma.
- **Meetings aus `08-` nach `07-` verschoben.** Konsekutive Nummerierung nachdem `02-Vorlagen/` weggefallen ist.

### Removed

- **`02-Vorlagen/` Folder entfernt.** Vorlagen sind in der Praxis team-spezifisch — kein Bedarf fuer firmenweiten Vorlagen-Container. Team-spezifische Vorlagen leben in `02-Teams/<team>/vorlagen/`.
- `meeting-protokoll.md` verschoben nach `03-CRM/Meetings/_protokoll-vorlage.md` (gehoert dorthin wo Meetings liegen).

### Architecture Decision

- **Keine zentralen Vorlagen.** Was firmenweit als Template gilt, ist entweder Brand-Voice-Regel (gehoert in `01-Firma Home/brand.md`) oder team-spezifisch (gehoert in `02-Teams/<team>/vorlagen/`). Ein zentraler Vorlagen-Container war unklar und unbefuellt. Rationale: KISS, kein Folder ohne klaren Pflegeauftrag.

## [0.3.0] — 2026-05-11

### Changed

- **Folder-Renames + Renumerierung:**
  - `01-Firma/` → `01-Firma Home/` (mit Leerzeichen, SharePoint-Style)
  - `03-Kunden/` → `03-CRM/Unternehmen/` (alle externen Firmen, nicht nur Kunden)
  - `01-Firma Home/projekte/` → `01-Firma Home/projekte/` (Platz fuer Personen)
  - `04-Mitarbeiter/` → `04-Mitarbeiter/`
  - `06-Teams/` → `07-Teams/`
  - `03-CRM/Meetings/` → `08-Meetings/`
- `02-Vorlagen/` enthaelt nur noch firmenweite Templates (meeting-protokoll). Team-spezifische Vorlagen wandern in die Team-Folder.

### Added

- **`03-CRM/Personen/`** (NEU): pro externe Person ein Sub-Folder mit kontext.md. Ansprechpartner, Beirat, Investoren, Berater. Sub-Vorlage `_neue-person/`.
- **`03-CRM/Unternehmen/`** mit `_neues-unternehmen/`-Vorlage. Frontmatter mit `beziehung: [kunde, lieferant, partner, berater, beirat, mitbewerber]` — ein Unternehmen kann mehrere Beziehungs-Typen haben.
- **`08-Meetings/internal/` + `external/`** Sub-Struktur. External-Meetings haben Wikilinks zu `[[03-CRM/Unternehmen/...]]` und `[[03-CRM/Personen/...]]` — Backlinks bauen Wissens-Geflecht ueber Jahre auf.
- **Team-Folder als Mini-Firma**: jeder Team-Folder hat jetzt `kontext.md`, `vorlagen/`, `projekte/` (mit `_neues-projekt/`-Sub-Vorlage inkl. briefing, status, entscheidungen, outputs), `referenzen/`, `ablage/`, `.claude/skills/`.
- Team-spezifische Vorlagen verschoben: `angebot.md`, `linkedin-post.md`, `kunden-onboarding.md` aus `02-Vorlagen/` → `07-Teams/marketing-vertrieb/vorlagen/`.
- README erklaert "CRM-Light durch Wikilinks" — wie Unternehmen + Personen + Meetings sich gegenseitig referenzieren.

### Architecture Decisions

- **Externe Firmen + Personen als zentrale Wissens-Schicht.** Statt CRM-Tool zu fordern: AI OS modelliert Unternehmen und Personen als eigene Folder. Meetings verlinken via Wikilinks. Ueber Jahre baut sich Kunden-/Kontakt-Wissen auf, das in jedem Cloud-Sync-Editor zugaenglich ist. Rationale: viele KMU haben kein CRM, AI OS soll die Luecke fuellen.
- **Team = Mini-Firma.** Jedes Team hat strukturell dieselbe Tiefe wie die Firma (Identitaet, Vorlagen, Projekte, Referenzen, Skills). Vorlagen leben dort wo sie genutzt werden, nicht zentral. Rationale: team-spezifische Outputs sind die Mehrheit; zentrale Vorlagen sind nur das wirklich firmenweit Universelle.
- **Meetings zentral mit internal/external-Split.** Statt verstreuter Meeting-Notes in Kunden-/Projekt-Foldern: zentrale Heimat in `03-CRM/Meetings/`. Wikilinks erzeugen die Verteilung. Rationale: Cross-Team-Suche, Wissens-Aufbau, klare Heimat fuer Transkripte.

## [0.2.0] — 2026-05-11

### Changed

- Brand-Name: "Agentic OS" → "AI OS — Agentic Operating System für KMUs"
- GitHub-Repo-Description white-label-konform (keine Quellen-Attribution mehr)
- `05-Team/` umbenannt zu `04-Mitarbeiter/` (klarere Semantik: Menschen, nicht AI-Specialists)
- `06-Meetings/` umbenannt zu `03-CRM/Meetings/` (macht Platz für `06-Teams/`)
- README.md, INSTALL.md, AGENTS.md auf neue Struktur aktualisiert

### Added

- `06-Teams/` neuer Top-Level-Folder für Funktions-Teams
- 3 Default-Teams vorbefüllt: `marketing-vertrieb/`, `fulfillment/`, `finance-hr-admin/` (jeweils mit `kontext.md` + `.claude/skills/`)
- `06-Teams/_neues-team/` als Vorlage zum Duplizieren für weitere Teams
- `01-Firma Home/strategy.md` (Ziele, Prioritäten, Metriken)
- `01-Firma Home/stakeholder.md` (externe Partner, Schlüsselpersonen)
- README erklärt das Drei-Schichten-Modell (Firma / Team / Mitarbeiter) explizit
- INSTALL hat einen "Wo gehören Files hin?"-Abschnitt

### Architecture Decisions

- **Ein Cloud-Folder pro Firma, mehrere Schichten als Sub-Folder** statt physisch getrennter Folder-Wurzeln. Permissions kommen vom Cloud-Sync pro Sub-Folder. Rationale: weniger Setup-Friktion für Office-Worker, Pfade variieren nicht pro Mitarbeiter-Rechner.
- **Kein Sub-Folder pro Mitarbeiter.** `04-Mitarbeiter/` enthält nur einen Roster (`team-mitglieder.md`) mit optionaler Präferenz-Spalte pro Person. Rationale: Brand-Voice ist firmenweit (`01-Firma Home/brand.md`), persönliche Files pro Person bringen für KMU mehr Pflegeaufwand als Wert.

## [0.1.0] — 2026-05-09

### Initial release

- 9 Hauptordner-Struktur (Inbox, Wissen, Vorlagen, Kunden, Projekte, Team, Meetings, Archiv)
- 4 AI-Spezialisten (Larry, Penn, Pax, Nolan) mit Routing-Tabelle
- Team-Wissen-Layer mit SOPs, Workflows, Richtlinien, Session-Logs
- 5 Skills für Claude Code: audit, onboard, level-up, neuer-kunde, session-abschluss
- Vorlagen für Markenstimme, ICP, Angebot, Meeting-Protokoll, LinkedIn-Post
- 3 Standard-SOPs (Mitarbeiter onboarden, Kunde anlegen, Meeting vorbereiten)
- Tool-agnostisch: AGENTS.md als Standard für Claude, Codex, Cursor, Gemini
- ADAPTER-PROMPT.md für Tool-Initialisierung
- README, INSTALL Guide, MIT License
