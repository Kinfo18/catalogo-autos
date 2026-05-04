# Catálogo Toyota

Landing page elegante y oscura del catálogo de lanzamientos Toyota construida con **Astro**.

## Stack

- Astro (latest, output: static)
- HTML/CSS/JS vanilla (sin frameworks JS adicionales)
- @astrojs/sitemap
- Google Fonts: Inter + Bebas Neue

## Setup

```bash
npm install
npm run dev    # http://localhost:4321
npm run build  # genera /dist
npm run preview
```

## Estructura

```
src/
├── layouts/BaseLayout.astro      # head, meta, schema AutoDealer
├── pages/index.astro             # landing principal
├── components/
│   ├── Navbar.astro              # sticky glassmorphism
│   ├── Hero.astro                # acordeón de imágenes
│   ├── SpecsCards.astro          # tarjetas con reveal hover
│   ├── WhyToyota.astro           # bloque EEAT
│   ├── FAQ.astro                 # acordeón + JSON-LD FAQPage
│   ├── CTA.astro                 # call to action
│   ├── ContactForm.astro         # formulario validado
│   └── Footer.astro
└── styles/global.css             # tokens y reset
public/
├── images/                       # logo + 8 imágenes de modelos
└── robots.txt
```

## Modelos

- Toyota GR Supra — negro / rojo
- Toyota bZ4X — negro / rojo
- Toyota RAV4 GR Sport — negro / blanco
- Toyota Sienna — negro / azul

## Deploy — Cloudflare Pages

- Build command: `npm run build`
- Output: `dist`
- Env: `NODE_VERSION = 20`
- Conectar repositorio para deploy automático en `main`
