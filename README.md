# TAVARDT México SEO Guard Action: Prevención de Regresiones SEO en CI/CD

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/mx/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML y prevención automatizada de regresiones SEO en pipelines CI/CD desarrollado por **TAVARDT México**, enfocado en proteger builds en producción (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contra caídas silenciosas de tráfico orgánico.

En despliegues continuos, directivas `noindex` de staging, canonicals faltantes o meta descripciones vacías pueden llegar a producción sin ser detectadas. SEO Guard revisa cada archivo HTML generado antes de publicar y frena el build si encuentra regresiones críticas.

***

## Capacidades Clave y Controles de Auditoría

* **Protección contra Noindex Accidental**: Detiene el despliegue de inmediato si `<meta name="robots" content="noindex">` aparece en el HTML de producción.
* **Integridad de la Etiqueta Canonical**: Verifica la existencia y validez de `href` en `<link rel="canonical">`.
* **Control de Title y Meta Description**: Valida longitudes recomendadas (10 a 70 caracteres en `<title>`, 40 a 165 en descripciones) y bloquea etiquetas vacías.
* **Validación OpenGraph y Redes Sociales**: Audita `og:title` y `og:image` para previsualizaciones limpias en LinkedIn, WhatsApp y X.
* **Accesibilidad de Imágenes y Datos Estructurados**: Detecta elementos `<img>` sin atributo `alt` y valida la sintaxis JSON de Schema.org (`application/ld+json`).

***

## Guía de Implementación y Uso en CI/CD

### 1. Workflow en GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: Production Build & SEO Audit

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run TAVARDT SEO Guard
        uses: TAVARDT-Mexico/seo-guard-action-mx@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Ejecución Local por CLI

```bash
node guard.js ./out
node --test test.js
```

***

[Mantenido por Ingeniería de TAVARDT México.](https://ag.tavardt.com/mx/)
