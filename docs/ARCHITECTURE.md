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
- Ramas: main siempre desplegable. Una rama por subtarea: feat/1.1-cloudflare-adapter, fix/form-counter, docs/phases.
- Commits: Conventional Commits en inglés, una sola línea con formato type(file/scope): description en imperativo, donde file es el archivo o módulo afectado: feat(schemas): add Zod input schema, fix(form): correct 0/100 counter, docs(checkpoint): update current task, chore(wrangler): configure KV binding.
- Flujo: rama → commits pequeños → PR a main → revisión → merge (squash).
- Nunca: git push --force a main, ni subir .dev.vars o .env.

## 9. Fases de desarrollo

### Fase 1 · Base y despliegue
- 1.1 Adaptador `@astrojs/cloudflare`, `wrangler.jsonc`, `.dev.vars` y `.gitignore` completo.
- 1.2 Importar `global.css` en un layout base y comprobar que Tailwind v4 se aplica.
- 1.3 Primer despliegue de prueba en Cloudflare (página vacía) conectado a GitHub.

### Fase 2 · Frontend mobile-first
- 2.1 Layout y `src/pages/index.astro` prerenderizada, responsive y sin JS innecesario.
- 2.2 Formulario: `maxlength="100"`, contador 0/100, selector de tono y estados (inactivo, cargando, error).
- 2.3 Validación en cliente, solo para UX.
- 2.4 Tarjeta de analogía con datos mock y renderizado seguro (`{variable}`).

### Fase 3 · Validación con Zod
- 3.1 `src/lib/schemas/analogy.ts`: entrada (término 2–100, tono opcional, `turnstileToken`).
- 3.2 Esquema de salida del LLM (`titulo`, `analogia`, `explicacion`, `porQueFunciona`).

### Fase 4 · API con LLM simulado
- 4.1 `src/pages/api/analogia.ts` como controlador fino: valida con Zod y llama a `generateAnalogy()`.
- 4.2 `generateAnalogy()` devuelve un mock que cumple el esquema de salida.
- 4.3 Integración frontend-backend de extremo a extremo con el mock.

### Fase 5 · Modelo real
- 5.1 Elegir el proveedor (Groq, OpenRouter, Workers AI…).
- 5.2 Prompt de sistema con el término aislado en `<termino>`, salida JSON, `max_tokens: 200` y timeout de 15 s.
- 5.3 Sustituir el mock por la llamada real con `fetch` nativo y validar la salida con Zod.

### Fase 6 · Protección y producción
- 6.1 Turnstile verificado en el servidor.
- 6.2 Rate limit de 3 peticiones al día por IP en KV.
- 6.3 Saneado de la entrada y caché `cache:<termino_normalizado>` en KV.
- 6.4 Secretos en Cloudflare, CSP, auditoría de Lighthouse y despliegue final.