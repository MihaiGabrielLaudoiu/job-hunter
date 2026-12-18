# Job Hunter · Radar

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
![Source: private](https://img.shields.io/badge/source-private-lightgrey.svg)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Click](https://img.shields.io/badge/CLI-Click-4B8BFF)
![Rich](https://img.shields.io/badge/Terminal-Rich-8B5CF6)
![Playwright](https://img.shields.io/badge/Browser-Playwright-2EAD33?logo=playwright&logoColor=white)
![pdfplumber](https://img.shields.io/badge/PDF-pdfplumber-EF4444)
![Anthropic](https://img.shields.io/badge/LLM-Anthropic-D97757)
![PyYAML](https://img.shields.io/badge/Config-PyYAML-CB171E)

An intelligent job-offer radar: search by profile and role, filter by stack, location, salary and work mode, get an affinity score for every offer and follow new matching openings from one clean live feed.

![Job Hunter Radar dashboard](docs/screenshots/dashboard.png)

## What it is

**Job Hunter · Radar** is a smart aggregator for job openings. Instead of scrolling through dozens of boards, you describe the kind of role you are looking for and the radar filters, ranks and presents the offers that fit.

- **Profile selector** — combine target profiles with one click: *Systems & Networks*, *Web Dev Full-Stack*, *Cybersecurity* and *DevOps/Cloud*.
- **Modality** — filter by *Remote*, *Hybrid* or *On-site*.
- **Salary range** — set a minimum salary floor and hide offers below it.
- **Keywords** — add terms to include and terms to exclude to sharpen the results.
- **Affinity score** — every visible offer gets a 0–100 match score with readable reasons, based on role fit, stack coverage, salary and freshness.
- **Live filtered feed** — stack tags, location, modality, salary range, source and posting time at a glance.
- **Save & review** — bookmark interesting offers and reopen them from the saved view.
- **New-offer alerts** — follow fresh openings that match the active radar criteria (private engine).

## Screenshots

### Dashboard — incoming offers ranked by affinity

![Dashboard](docs/screenshots/dashboard.png)

### Filters — profiles, modality, salary floor and keywords

![Filters](docs/screenshots/filters.png)

### Saved — keep the offers you want to revisit

![Saved offers](docs/screenshots/saved.png)

## Architecture

The implementation is a **Python CLI built with Click** and a modular pipeline under `modules/`. Rich renders tables and progress panels, Playwright handles browser-based boards and forms, SQLite stores the application tracker, and YAML files hold CV profiles and search configuration.

```text
main.py                  Click CLI: search · apply · list · generate · login · run · setup
modules/
  searcher.py            International remote boards (RemoteOK, WeWorkRemotely, LinkedIn guest API, Indeed RSS, Wellfound, DDG)
  searcher_es.py         Spanish boards (Indeed.es RSS, InfoJobs, Tecnoempleo, LinkedIn ES)
  searcher_ats.py        Public ATS APIs (Greenhouse, Lever, Ashby, Workable)
  scraper.py             Job posting extraction (HTTP first, Playwright fallback; platform detection)
  scorer.py              Deterministic offline affinity scorer: score 0–100 + readable reasons
  generator.py           Tailored cover letters via LLM APIs using YAML CV profiles (ES / EN / RO)
  tracker.py             SQLite applications + atomic claims + URL normalization + found_jobs.jsonl
  applicator.py          Platform applicators (Greenhouse, Lever, InfoJobs, LinkedIn Easy Apply, manual fallback)
  company_enrich.py      Company website, contact email, careers page and ATS discovery with cache
  emailer.py             Gmail SMTP fallback with rate limiting and duplicate-recipient protection
  email_templates.py     Fixed, fact-checked application email templates (ES / EN / RO)
  sessions.py            Browser cookie sessions for platforms that require login
  config_loader.py       API key resolution from config / environment
config.yaml              Search queries, salary floor, profiles, application limits and delays
cv_profile*.yaml         Structured CV profiles consumed by the letter generator
data/                    applications.db · found_jobs.jsonl · sessions/ · caches and logs
letters/                 Generated cover letters
scripts                  scout.py (company contacts) · followup.py (email replies/bounces) · report.py (daily digest)
```

### How the pieces connect

1. **Search** — `searcher.py`, `searcher_es.py` and `searcher_ats.py` collect and deduplicate offers from job boards, remote boards and public ATS APIs. Found offers are persisted to `data/found_jobs.jsonl` so a crash does not lose them.
2. **Scrape** — `scraper.py` detects the platform and extracts title, company, location and description using HTTP first and Playwright as fallback.
3. **Score** — `scorer.py` is deterministic and offline: base score `35`, plus role fit (`+30`), target location or remote (`+20`), salary at/above the configured floor (`+20`), minus penalties for senior roles, >3 years experience, unsupported languages, non-IT sales, low-skill roles and excluded companies; clamped to `0–100` with reasons.
4. **Generate & apply** — `tracker.py` atomically claims each normalized URL, `generator.py` picks the matching CV profile and writes a tailored letter, and `applicator.py` routes to the platform flow or falls back to manual / email via `company_enrich.py` + `emailer.py`.
5. **Track** — statuses (`pending`, `applied`, `browser_opened`, `needs_manual`, `skipped`, `error`), letters, notes and contact emails live in `data/applications.db`.

### Data flow

```mermaid
flowchart LR
    JB["Job boards &<br/>career pages"] --> AGG["Aggregator<br/>searcher.py · searcher_es.py · searcher_ats.py"]
    AGG --> MATCH["Matcher & dedupe<br/>normalize_url · tracker.claim"]
    MATCH --> FILTER{"Smart filters<br/>profile · modality · salary · keywords"}
    FILTER -->|excluded| HIDDEN["Hidden / skipped"]
    FILTER -->|pass| SCORE["Affinity score<br/>score_job() 0–100 + reasons"]
    SCORE --> FEED["Live filtered feed"]
    SCORE --> ALERTS["New-offer alerts"]
    SCORE --> TRACK["Application tracker<br/>SQLite applications.db"]
    TRACK --> GEN["CV profile + letter generator<br/>generator.py"]
    GEN --> APPLY["Applicator / email fallback<br/>applicator.py · emailer.py"]
    APPLY --> TRACK
```

## CLI commands

Run from the project root with `python3 main.py <command>` (or the equivalent installed entry point).

| Command | What it does | Example |
|---|---|---|
| `search` | Search configured and ad-hoc queries across job boards; save results to `data/last_search.yaml`. | `python3 main.py search -q "devops junior remote" --limit 10` |
| `apply` | Scrape a job URL, generate a tailored letter, track it and apply (or open the browser). | `python3 main.py apply https://example.com/jobs/123 --dry-run` |
| `list` | List tracked applications and status counts from SQLite; filter by status. | `python3 main.py list --status applied --limit 30` |
| `generate` | Generate a cover letter only for a URL, without applying. | `python3 main.py generate https://example.com/jobs/123` |
| `login` | Save a reusable browser session/cookies for a platform (`linkedin` or `infojobs`). | `python3 main.py login linkedin --from-zen` |
| `run` | Full pipeline: search Spain/remote, score, filter, generate letters and apply. | `python3 main.py run --scope all --limit 10 --dry-run` |
| `setup` | Check API key, CV PDF, letters directory, database and config paths. | `python3 main.py setup` |

Useful `run` options: `--scope spain|remote|all`, `--limit N`, `--dry-run`, `--headless/--headed`, `--no-search` (process persisted offers only), `--agent NAME`, `--shard N/M`. Support modules exposed as scripts: `scout.py` (company contact discovery), `followup.py` (Gmail replies and bounces), `report.py` (daily digest).

> **Naming note:** the real CLI command for tracking is `list` (backed by `modules/tracker.py`); cover-letter generation is `generate` (backed by `modules/generator.py` + `cv_profile*.yaml`); company enrichment is `modules/company_enrich.py`, invoked automatically by `run` when needed, and `scout.py` for batch contact discovery. There are no separate `track`, `generate-cv` or `enrich` subcommands in the current `main.py`.

## Demo data

All offers shown in the screenshots are clean, realistic **demo data**: fictional companies such as *NovaStack Labs*, *Aleph Security*, *Cloudforge Iberia* and *Cobalt Systems*, with `example.com` links. No real CVs, personal details, emails, phone numbers or infrastructure endpoints are displayed in this presentation.

## Source & license

This repository is a **visual presentation and architecture documentation**: it contains screenshots and documentation, with no source code. The implementation lives in a private repository. Published materials in this repository are licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).
