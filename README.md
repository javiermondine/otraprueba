# Sitio Prueba – Standardized with Eleventy (11ty)

## Overview
This repository contains "Sitio Prueba", a test web platform originally built with Microsoft Power Pages and now standardized into a clean, modern static site generated with **Eleventy (11ty)**.

### Key Changes
- **Removed** Heavy inline styles and non-semantic HTML from Power Pages export
- **Converted** To modern Nunjucks templates with semantic HTML5
- **Extracted** All CSS into a single, optimized stylesheet (`assets/css/main.css`)
- **Automated** Build & serve with Eleventy v3

## Structure
```
Sitio Prueba/
├── src/
│   ├── _includes/
│   │   └── layout.njk          # Base template (header, footer, nav)
│   └── index.njk               # Homepage (Página Principal)
├── assets/
│   └── css/
│       └── main.css            # Global stylesheet
├── _site/                      # Output directory (generated)
├── .eleventy.js                # Eleventy config
├── package.json
└── web-pages/                  # Original Power Pages export (archived)
```

## Quick Start

### Install Dependencies
```bash
npm install
```

### Build
```bash
npm run build
```

### Serve Locally (Development)
```bash
npm run serve
```
Then open `http://localhost:8080` in your browser.

## Deployment
The `_site` directory contains the generated static site, ready to deploy on:
- Vercel
- Netlify
- Cloudflare Pages
- Any static hosting

Just push this branch or merge to `main` and configure your host to build and deploy `_site`.

---
*Standardized on 2026-02-06 using Eleventy 3.x*
