<p align="center">
  <a href="https://tools.tavardt.com/mx/analizador-meta-tags-seo/">
    <img src="https://ag.tavardt.com/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# SEO Guard Action: Prevención de Regresiones SEO en CI/CD

[![Technical Audit](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/mx/analizador-meta-tags-seo/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML listo para producción y guardián automatizado de SEO en pipelines CI/CD desarrollado por **TAVARDT México**, enfocado en proteger builds web (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) contra pérdidas silenciosas de tráfico orgánico.

Para evitar desindexaciones graves en buscadores, integra esta Action directamente en tu workflow de despliegue antes de publicar los archivos. La revisión automática bloquea fugas de `noindex` de staging, canonicals rotos y metadatos faltantes.

***

## Capacidades Clave y Arquitectura Defensiva

* **Protección contra Noindex Accidental**: Detiene el despliegue de inmediato si `<meta name="robots" content="noindex">` aparece en el HTML de producción.
* **Integridad de la Etiqueta Canonical**: Verifica la presencia y el atributo `href` válido de `<link rel="canonical">` en todas las páginas exportadas.
* **Control de Title y Meta Description**: Valida longitudes recomendadas (10 a 70 caracteres en `<title>`, 40 a 165 en descripciones) y rechaza etiquetas vacías.
* **Validación OpenGraph y Redes Sociales**: Audita `og:title` y `og:image` para asegurar vistas previas limpias en LinkedIn, WhatsApp y X.
* **Accesibilidad de Imágenes y Schema.org**: Detecta elementos `<img>` sin atributo `alt` y valida la sintaxis JSON de datos estructurados (`application/ld+json`).

***

## Vectores de Riesgo e Impacto Operacional

Publicar builds estáticos sin controles automatizados de SEO expone a las empresas a caídas repentinas en Google y vistas previas rotas. SEO Guard mitiga cuatro riesgos críticos:

* **Fuga de Noindex desde Staging**: Directivas de prueba publicadas en producción eliminan el sitio completo de Google y Bing silenciosamente.
* **Canonical Faltante o Roto**: Indexación duplicada y dilución de autoridad orgánica entre URLs con y sin diagonal final.
* **Pérdida de Metadatos en Cambios de Plantilla**: Actualizaciones que eliminan `<title>` o `<meta name="description">`, afectando el CTR orgánico.
* **Datos Estructurados JSON-LD Inválidos**: Errores de sintaxis en bloques Schema.org que invalidan resultados enriquecidos en buscadores.

***

## Guía de Implementación e Integración

Agrega el paso de verificación en `.github/workflows/deploy.yml` justo después de tu comando de build estático:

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

### Ejecución Local por CLI

```bash
node guard.js ./out
node --test test.js
```

***

## Preguntas Técnicas Frecuentes

### ¿Por qué SEO Guard trata meta robots noindex como una falla crítica?

Una sola directiva noindex de staging filtrada a producción puede sacar páginas clave o todo el dominio de Google en pocos días.

### ¿Funciona esta Action con Next.js static export, Astro y Hugo?

Sí. SEO Guard audita cualquier carpeta HTML exportada (como ./out, ./dist o ./build) sin plugins específicos ni llamadas externas.

### ¿Cómo maneja las páginas 404 y redirecciones durante la auditoría?

Las páginas 404 estándar, plantillas _not-found, archivos de verificación y stubs meta-refresh se omiten automáticamente para evitar falsos positivos.

### ¿Puedo ejecutar SEO Guard sin frenar el pipeline por advertencias?

Sí. Los errores críticos (title faltante, noindex accidental, JSON-LD inválido) detienen el build cuando fail-on-error es true, mientras que los avisos solo se registran.

### ¿Cómo validar los metadatos en URLs reales después del despliegue?

Combina esta validación CI/CD con el Analizador de Meta Tags SEO en línea de TAVARDT México para revisar respuestas HTTP en vivo.

***

## Enlaces Útiles

* **Portal Corporativo:** https://ag.tavardt.com/mx/
* **Analizador de Meta Tags SEO:** https://tools.tavardt.com/mx/analizador-meta-tags-seo/
* **Suite de Diagnósticos:** https://tools.tavardt.com/mx/
* **Contacto Técnico:** https://ag.tavardt.com/mx/contacto/

***

### Licencia
Publicado bajo la Licencia MIT. Consulta [LICENSE](LICENSE) para más detalles.

***

© 2026 TAVARDT. Todos los derechos reservados.
