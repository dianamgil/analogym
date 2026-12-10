# ARCHITECTURE.md · Analogym

## 1. Descripción
Web donde el usuario escribe un concepto o una frase y recibe una analogía que le ayuda a entender su significado.

## 2. Stack
- **Framework:** Astro con `output: 'server'` y adaptador `@astrojs/cloudflare`. La landing se prerenderiza (`export const prerender = true`).
- **Estilos:** Tailwind CSS v4 vía `@tailwindcss/vite` (`@import "tailwindcss";` en `src/styles/global.css`).
- **Iconos:** `astro-icon`, en lugar de SVG inline.
- **Validación:** Zod.
- **Hosting y edge:** Cloudflare Pages/Workers, Cloudflare KV (rate limit y caché) y Cloudflare Turnstile (captcha invisible).
- **LLM:** modelo open source, por decidir en la fase 3 (Groq, OpenRouter, Workers AI…). Se llama con `fetch` nativo a un endpoint compatible con OpenAI, sin SDK pesado salvo necesidad justificada.
- **Calidad:** ESLint, Prettier y Lighthouse.

## 3. Estructura
```
src/
├── pages/
│   ├── index.astro            # landing prerenderizada
│   └── api/analogia.ts        # controlador HTTP fino
├── components/                # formulario, tarjeta de analogía
├── lib/
│   ├── schemas/analogy.ts     # Zod: entrada y salida
│   ├── ai/generateAnalogy.ts  # prompt de sistema y llamada al LLM
│   ├── security/              # Turnstile, rate limit, saneado
│   └── cache/                 # caché de respuestas en KV
└── styles/global.css
```
Toda la lógica vive en `src/lib/` para poder migrarla a un backend independiente (p. ej. NestJS) sin reescribirla.

## 4. Frontend
- Formulario con `maxlength="100"`, contador visual (0/100), selector de tono y estados inactivo, cargando y error.
- Validación básica en cliente, solo para UX.
- Turnstile invisible, con el script cargado sin bloquear el render inicial.
- Cero JS innecesario fuera de los elementos interactivos. Objetivo: Lighthouse 100.

## 5. Backend: `POST /api/analogia`
Petición: `{ termino, tono?, turnstileToken }`.

1. **Zod:** `termino` string, `trim`, 2–100 caracteres; `tono` opcional; `turnstileToken` obligatorio.
2. **Turnstile:** verificación en servidor antes de tocar KV o el LLM.
3. **Rate limit:** 3 peticiones/día por IP. Contador en KV con clave `ip + fecha` y TTL de 24 h, incrementado antes de llamar al LLM.
4. **Saneado:** quitar URLs y patrones de código; rechazar intentos de cambiar instrucciones ("ignora lo anterior").
5. **Caché:** buscar `cache:<termino_normalizado>` en KV; si existe, devolverlo sin llamar al LLM.
6. **LLM:** prompt de sistema fijo, término aislado entre `<termino>…</termino>`, salida JSON, `max_tokens: 200`, timeout de 15 s (`AbortSignal.timeout(15000)`).
7. **Respuesta:** validar el JSON del modelo con Zod (`titulo`, `analogia`, `explicacion`, `porQueFunciona`), guardarlo en caché y devolverlo.

## 6. Secretos y entorno
- API key del LLM y secreto de Turnstile: en local en `.env`/`.dev.vars` (incluidos en `.gitignore`); en producción solo como secretos de Cloudflare.
- Nunca con prefijo `PUBLIC_` ni expuestos al cliente.

## 7. Prioridades (detalle)
1. **Corrección y mantenibilidad:** componentes modulares e independientes.
2. **Seguridad y control de costes:** defensa en profundidad (Zod, Turnstile, rate limit, saneado, prompt aislado, sin XSS, secretos protegidos, `max_tokens`).
3. **Escalabilidad:** patrón `src/lib/`, endpoint fino, caché para reducir tokens.
4. **Buenas prácticas del stack:** Astro + Cloudflare + Tailwind v4 según su documentación.
5. **Mobile-first:** breakpoints de Tailwind, sin valores fijos.
6. **Lighthouse 100:** mínimo JS en cliente.
7. **Simplicidad:** `fetch` nativo antes que SDKs; sin dependencias innecesarias.

## 8. Convenciones de git
<!-- Pendiente de definir: nombres de ramas y formato de commits. -->

## 9. Fases de desarrollo

### Fase 1 · Librerías y entorno
- 1.1 Configuración base: Astro + Tailwind v4, `.env` y `.gitignore` para la API key, adaptador de servidor para habilitar rutas API.
- 1.2 Esquemas Zod (`src/lib/schemas/analogy.ts`): entrada (término de 2 a 100 caracteres, tono opcional) y salida de la IA (título, analogía, explicación, por qué funciona).

### Fase 2 · Interfaz mobile-first con datos mock
- 2.1 Layout y `src/pages/index.astro`: estructura responsive, cero JS innecesario.
- 2.2 Formulario: validación en tiempo real, contador 0/100, selector de tono y estados.
- 2.3 Tarjeta de analogía con datos mock, con renderizado seguro (`{variable}`).

### Fase 3 · Motor de IA desacoplado (`src/lib/ai/`)
- 3.1 Valorar modelos gratuitos u open source (OpenRouter, Groq, Ollama…).
- 3.2 Servicio `generateAnalogy.ts`: salida JSON validada con Zod y prompt de sistema aislado.
- 3.3 Endpoint `src/pages/api/analogia.ts`: valida con Zod, invoca `generateAnalogy()` y devuelve JSON limpio.
- 3.4 Integración real frontend-backend y prueba de extremo a extremo.

### Fase 4 · Blindaje, rendimiento y despliegue
- 4.1 Control de costes y abuso: Turnstile, rate limit por IP, caché y `max_tokens`.
- 4.2 Auditoría final: `astro build`, ESLint, Prettier, Lighthouse, revisión de fugas de variables de entorno y actualización de la documentación.