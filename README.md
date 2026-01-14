# Mati 3D - Sitio de impresion 3D

Landing page para Mati 3D, un servicio de impresion 3D en Catapilco, Chile. El sitio presenta los servicios, procesos, materiales y una experiencia 3D interactiva en tiempo real.

## Tecnologias

- Astro
- Three.js (via CDN)
- HTML/CSS/JS

## Funcionalidades

- Hero con CTA y metricas
- Secciones de servicios, procesos, materiales y portafolio
- Viewer 3D interactivo con OrbitControls
- Parallax suave y animaciones

## Requisitos

- Node.js 18+ recomendado

## Comandos

```sh
npm install
npm run dev
npm run build
npm run preview
```

## Estructura basica

```text
/
├── public/
│   └── favicon.svg
├── src/
│   └── pages/
│       └── index.astro
├── astro.config.mjs
└── package.json
```

## Configuracion de contenido

- Copys principales y SEO: `src/pages/index.astro`
- Secciones del sitio y estilos: `src/pages/index.astro`
- Enlaces de contacto (WhatsApp/Instagram): `src/pages/index.astro`

## Notas

- El viewer 3D carga Three.js desde `unpkg.com` en runtime.
- Si deseas personalizar el branding, actualiza `site.name` y `site.tagline` en `src/pages/index.astro`.
