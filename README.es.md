# Job Hunter · Radar

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
![Source: private](https://img.shields.io/badge/source-private-lightgrey.svg)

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

## Cómo funciona

1. **Recopila** — las ofertas se reúnen desde portales de empleo públicos, portales de trabajo remoto y páginas de carrera de empresas.
2. **Filtra** — perfil, modalidad, salario mínimo y palabras clave a incluir/excluir acotan el feed en tiempo real.
3. **Puntúa** — cada oferta recibe una puntuación de afinidad de 0 a 100, con motivos transparentes como encaje de perfil, etiquetas de stack, rango salarial y antigüedad.
4. **Revisa** — el feed ordena las ofertas por afinidad; guarda las que te interesen y abre la publicación original, o recibe alertas cuando aparezcan nuevas ofertas compatibles.

```mermaid
flowchart LR
    A["Portales de empleo y<br/>páginas de carrera"] --> B["Agregador de ofertas"]
    B --> C["Emparejador de perfil y rol"]
    C --> D{"Filtros inteligentes"}
    D -->|"Modalidad · Salario ·<br/>Palabras clave · Stack"| E["Puntuación de afinidad<br/>0 a 100"]
    D -->|"Descartadas"| X["Ocultas"]
    E --> F["Feed filtrado en vivo"]
    E --> G["Ofertas guardadas"]
    E --> H["Alertas de ofertas nuevas"]
```

## Datos de demostración

Todas las ofertas que aparecen en las capturas son **datos demo** limpios y realistas: empresas ficticias como *NovaStack Labs*, *Aleph Security*, *Cloudforge Iberia* y *Cobalt Systems*, con enlaces de `example.com`. En esta presentación no se muestran CVs reales, datos personales, correos, teléfonos ni direcciones de infraestructura.

## Código y licencia

Este repositorio es **solo una presentación visual**: contiene capturas y documentación, sin código fuente. La implementación se mantiene en un repositorio privado. Los materiales publicados en este repositorio están bajo la [GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0).
