# TAVARDT Australia SEO Guard Action: CI/CD Search Regression Prevention

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Technical%20Audit-5b3cf5.svg)](https://tools.tavardt.com/au/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Automated CI/CD search regression prevention and static HTML auditor engineered by **TAVARDT Australia**, protecting production web builds (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) from silent organic traffic loss.

In modern deployment pipelines, staging `noindex` tags, broken canonical links, or stripped metadata can reach production unnoticed. SEO Guard audits every exported HTML file before release and stops the build if critical search regressions are detected.

***

## Core Capabilities and Audit Controls

* **Accidental Noindex Defence**: Halts deployment immediately if `<meta name="robots" content="noindex">` leaks into production HTML.
* **Canonical Tag Integrity**: Verifies presence and valid non-empty `href` values in `<link rel="canonical">`.
* **Title & Meta Description Guardrails**: Enforces length thresholds (10-70 chars for `<title>`, 40-165 chars for descriptions) and blocks empty tags.
* **OpenGraph & Social Validation**: Audits `og:title` and `og:image` tags for LinkedIn, X, and messaging previews.
* **Image Accessibility & Structured Data**: Flags `<img>` elements missing `alt` attributes and validates `<script type="application/ld+json">` Schema.org syntax.

***

## Implementation and CI/CD Usage

### 1. GitHub Actions Workflow (`.github/workflows/deploy.yml`)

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
        uses: TAVARDT-Australia/seo-guard-action-au@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Local CLI Execution

```bash
node guard.js ./out
node --test test.js
```

***

[Maintained by TAVARDT Australia Engineering.](https://ag.tavardt.com/au/)
