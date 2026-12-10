
 
# CHECKPOINT.md · Analogym

## Estado actual
- **Fase en curso:** 1 · Base y despliegue
- **Subtarea actual:** 1.2 · Layout base con Tailwind v4
- **Hecho:**
  - Astro 7.5 + Tailwind v4 instalados (`@tailwindcss/vite` en `astro.config.mjs`, `@import "tailwindcss"` en `global.css`).
  - Documentación movida a `docs/` y cargada desde `CLAUDE.md`.
  - Convenciones de git definidas (ARCHITECTURE.md §8).
  - `src/layouts/BaseLayout.astro` creado; importa `global.css`.
- **Pendiente:**
  - 1.2 · Completar `BaseLayout` (`<html lang="es">`, `<head>`, `<slot />`), usarlo en `index.astro` y comprobar que Tailwind se aplica.
  - 1.1 · Adaptador `@astrojs/cloudflare`, `wrangler.jsonc`, `.dev.vars` y `.gitignore` corregido (`.wrangler/`, `!.env.example`, quitar `.CLAUDE.md`, `.AGENTS.md` y `.docs/`).
  - 1.3 · Primer despliegue de prueba en Cloudflare conectado a GitHub.
- **Decisiones abiertas:** proveedor y modelo LLM (fase 5.1); modo de salida del adaptador (estática con `prerender = false` en la API o `output: 'server'`).