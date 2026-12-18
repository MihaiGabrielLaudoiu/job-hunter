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

Un radar inteligente de ofertas de empleo: busca por perfil y rol, filtra por stack, ubicación, salario y modalidad, obtén una puntuación de afinidad para cada oferta y sigue las nuevas vacantes que encajan contigo desde un único feed limpio y en vivo.

![Job Hunter Radar dashboard](docs/screenshots/dashboard.png)

## Qué es

**Job Hunter · Radar** es un agregador inteligente de ofertas de empleo. En lugar de revisar decenas de portales, describes el tipo de puesto que buscas y el radar filtra, ordena y presenta las ofertas que encajan.

- **Selector de perfil** — combina perfiles objetivo con un clic: *Systems & Networks*, *Web Dev Full-Stack*, *Cybersecurity* y *DevOps/Cloud*.
- **Modalidad** — filtra por *Remoto*, *Híbrido* o *Presencial*.
- **Rango salarial** — define un salario mínimo y oculta las ofertas por debajo.
- **Palabras clave** — añade términos a incluir y a excluir para afinar los resultados.
- **Puntuación de afinidad** — cada oferta visible recibe un score de coincidencia de 0 a 100 con motivos legibles, basado en encaje de rol, cobertura de stack, salario y frescura.
- **Feed filtrado en vivo** — etiquetas de stack, ubicación, modalidad, rango salarial, fuente y antigüedad de un vistazo.
- **Guardar y revisar** — marca ofertas interesantes y vuelve a ellas desde la vista de guardadas.
- **Alertas de ofertas nuevas** — sigue las vacantes recientes que cumplen los criterios activos del radar (motor privado).

## Capturas

### Dashboard — ofertas entrantes ordenadas por afinidad

![Dashboard](docs/screenshots/dashboard.png)

### Filtros — perfiles, modalidad, salario mínimo y palabras clave

![Filtros](docs/screenshots/filters.png)

### Guardadas — conserva las ofertas que quieras revisar

![Ofertas guardadas](docs/screenshots/saved.png)

## Arquitectura

La implementación es una **CLI de Python con Click** y un pipeline modular bajo `modules/`. Rich pinta tablas y paneles de progreso, Playwright gestiona portales y formularios con navegador, SQLite guarda el tracker de candidaturas y los ficheros YAML contienen los perfiles de CV y la configuración de búsqueda.

```text
main.py                  CLI Click: search · apply · list · generate · login · run · setup
modules/
  searcher.py            Portales remotos internacionales (RemoteOK, WeWorkRemotely, LinkedIn guest API, Indeed RSS, Wellfound, DDG)
  searcher_es.py         Portales España (Indeed.es RSS, InfoJobs, Tecnoempleo, LinkedIn ES)
  searcher_ats.py        APIs públicas de ATS (Greenhouse, Lever, Ashby, Workable)
  scraper.py             Extracción de ofertas (HTTP primero, fallback Playwright; detección de plataforma)
  scorer.py              Scorer determinista offline de afinidad: score 0–100 + motivos legibles
  generator.py           Cartas de presentación personalizadas vía APIs LLM usando perfiles YAML (ES / EN / RO)
  tracker.py             SQLite de candidaturas + claims atómicos + normalización de URLs + found_jobs.jsonl
  applicator.py          Aplicadores por plataforma (Greenhouse, Lever, InfoJobs, LinkedIn Easy Apply, fallback manual)
  company_enrich.py      Descubrimiento de web, email de contacto, página de empleo y ATS de la empresa con caché
  emailer.py             Fallback por Gmail SMTP con rate limiting y protección de destinatarios duplicados
  email_templates.py     Plantillas fijas y verificadas de email de candidatura (ES / EN / RO)
  sessions.py            Sesiones/cookies de navegador para plataformas que requieren login
  config_loader.py       Resolución de API key desde configuración / entorno
config.yaml              Consultas de búsqueda, salario mínimo, perfiles, límites y delays de candidatura
cv_profile*.yaml         Perfiles de CV estructurados que consume el generador de cartas
data/                    applications.db · found_jobs.jsonl · sessions/ · cachés y logs
letters/                 Cartas de presentación generadas
scripts                  scout.py (contactos de empresa) · followup.py (respuestas/rebotes de email) · report.py (resumen diario)
```

### Cómo encajan las piezas

1. **Búsqueda** — `searcher.py`, `searcher_es.py` y `searcher_ats.py` recopilan y deduplican ofertas de portales, portales remotos y APIs públicas de ATS. Las ofertas encontradas se persisten en `data/found_jobs.jsonl` para no perderlas si el proceso se corta.
2. **Scraping** — `scraper.py` detecta la plataforma y extrae título, empresa, ubicación y descripción usando HTTP primero y Playwright como fallback.
3. **Puntuación** — `scorer.py` es determinista y offline: base `35`, más encaje de rol (`+30`), ubicación objetivo o remoto (`+20`), salario igual o superior al mínimo configurado (`+20`), menos penalizaciones por puesto senior, más de 3 años de experiencia, idiomas no hablados, ventas fuera de IT, roles de baja cualificación y empresas excluidas; acotado a `0–100` con motivos.
4. **Generar y aplicar** — `tracker.py` reserva atómicamente cada URL normalizada, `generator.py` elige el perfil de CV que corresponde y escribe una carta personalizada, y `applicator.py` enruta al flujo de la plataforma o cae a manual / email mediante `company_enrich.py` + `emailer.py`.
5. **Seguimiento** — estados (`pending`, `applied`, `browser_opened`, `needs_manual`, `skipped`, `error`), cartas, notas y emails de contacto viven en `data/applications.db`.

### Flujo de datos

```mermaid
flowchart LR
    JB["Portales de empleo y<br/>páginas de carrera"] --> AGG["Agregador<br/>searcher.py · searcher_es.py · searcher_ats.py"]
    AGG --> MATCH["Matcher y dedupe<br/>normalize_url · tracker.claim"]
    MATCH --> FILTER{"Filtros inteligentes<br/>perfil · modalidad · salario · palabras clave"}
    FILTER -->|Descartadas| HIDDEN["Ocultas / skipped"]
    FILTER -->|Pasan| SCORE["Puntuación de afinidad<br/>score_job() 0–100 + motivos"]
    SCORE --> FEED["Feed filtrado en vivo"]
    SCORE --> ALERTS["Alertas de ofertas nuevas"]
    SCORE --> TRACK["Tracker de candidaturas<br/>SQLite applications.db"]
    TRACK --> GEN["Perfil de CV + generador de cartas<br/>generator.py"]
    GEN --> APPLY["Aplicador / fallback email<br/>applicator.py · emailer.py"]
    APPLY --> TRACK
```

## Comandos CLI

Ejecuta desde la raíz del proyecto con `python3 main.py <comando>` (o el entry point equivalente instalado).

| Comando | Qué hace | Ejemplo |
|---|---|---|
| `search` | Busca las consultas configuradas y las indicadas en portales; guarda resultados en `data/last_search.yaml`. | `python3 main.py search -q "devops junior remote" --limit 10` |
| `apply` | Scrapea una URL, genera carta personalizada, la registra y aplica (o abre el navegador). | `python3 main.py apply https://example.com/jobs/123 --dry-run` |
| `list` | Lista candidaturas registradas y contadores por estado desde SQLite; filtra por estado. | `python3 main.py list --status applied --limit 30` |
| `generate` | Genera solo la carta de presentación para una URL, sin aplicar. | `python3 main.py generate https://example.com/jobs/123` |
| `login` | Guarda una sesión/cookies reutilizable para una plataforma (`linkedin` o `infojobs`). | `python3 main.py login linkedin --from-zen` |
| `run` | Pipeline completo: busca España/remoto, puntúa, filtra, genera cartas y aplica. | `python3 main.py run --scope all --limit 10 --dry-run` |
| `setup` | Comprueba API key, CV PDF, directorio de cartas, base de datos y rutas de configuración. | `python3 main.py setup` |

Opciones útiles de `run`: `--scope spain|remote|all`, `--limit N`, `--dry-run`, `--headless/--headed`, `--no-search` (procesa solo ofertas persistidas), `--agent NAME`, `--shard N/M`. Módulos de apoyo expuestos como scripts: `scout.py` (descubrimiento de contactos de empresa), `followup.py` (respuestas y rebotes de Gmail), `report.py` (resumen diario).

> **Nota de nombres:** el comando real de seguimiento es `list` (respaldado por `modules/tracker.py`); la generación de cartas es `generate` (respaldada por `modules/generator.py` + `cv_profile*.yaml`); el enriquecimiento de empresa es `modules/company_enrich.py`, que `run` invoca automáticamente cuando hace falta, y `scout.py` para descubrimiento por lotes. No existen subcomandos separados `track`, `generate-cv` ni `enrich` en el `main.py` actual.

## Datos de demostración

Todas las ofertas que aparecen en las capturas son **datos demo** limpios y realistas: empresas ficticias como *NovaStack Labs*, *Aleph Security*, *Cloudforge Iberia* y *Cobalt Systems*, con enlaces de `example.com`. En esta presentación no se muestran CVs reales, datos personales, correos, teléfonos ni direcciones de infraestructura.

## Código y licencia

Este repositorio es **una presentación visual y documentación de arquitectura**: contiene capturas y documentación, sin código fuente. La implementación se mantiene en un repositorio privado. Los materiales publicados en este repositorio están bajo la [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).
