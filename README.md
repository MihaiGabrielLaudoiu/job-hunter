# Job Hunter · Radar

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
![Source: private](https://img.shields.io/badge/source-private-lightgrey.svg)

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

## How it works

1. **Collect** — offers are gathered from public job boards, remote job boards and company career pages.
2. **Filter** — profile, work mode, salary floor and include/exclude keywords narrow the feed in real time.
3. **Score** — each offer receives an affinity score from 0 to 100, with transparent reasons such as profile fit, matching stack tags, salary range and recency.
4. **Review** — the feed ranks offers by affinity; save the ones you like and open the original posting, or receive alerts when new matching offers appear.

```mermaid
flowchart LR
    A["Job boards &<br/>career pages"] --> B["Offer aggregator"]
    B --> C["Profile & role matcher"]
    C --> D{"Smart filters"}
    D -->|"Modality · Salary ·<br/>Keywords · Stack"| E["Affinity score<br/>0 to 100"]
    D -->|"Excluded"| X["Hidden"]
    E --> F["Live filtered feed"]
    E --> G["Saved offers"]
    E --> H["New-offer alerts"]
```

## Demo data

All offers shown in the screenshots are clean, realistic **demo data**: fictional companies such as *NovaStack Labs*, *Aleph Security*, *Cloudforge Iberia* and *Cobalt Systems*, with `example.com` links. No real CVs, personal details, emails, phone numbers or infrastructure endpoints are displayed in this presentation.

## Source & license

This repository is a **visual presentation only**: it contains screenshots and documentation, with no source code. The implementation lives in a private repository. Published materials in this repository are licensed under the [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).
