# Tecnologías de Nuxt Calendar

## Lenguajes

| Lenguaje                          | Dónde se usa                                                                |
| --------------------------------- | --------------------------------------------------------------------------- |
| **TypeScript** (modo estricto)    | Todo el código: servidor, cliente, esquemas y utilidades compartidas, tests |
| **Vue 3 (SFC, `<script setup>`)** | Páginas, layouts y componentes                                              |
| **SQL (PostgreSQL)**              | Migraciones generadas por Drizzle (`server/db/migrations`)                  |
| **CSS** (Tailwind v4)             | Estilos vía Nuxt UI y utilidades de Tailwind                                |
| **JSON**                          | Traducciones es/en (`i18n/locales`)                                         |

## Stack

| Capa          | Tecnología                                                                  | Por qué                                                                              |
| ------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Framework     | **Nuxt 4** (Vue 3 + Nitro)                                                  | SSR, rutas de API y PWA en una sola aplicación                                       |
| UI            | **Nuxt UI 4** + **Tailwind CSS 4** + iconos Lucide                          | Componentes accesibles, modo claro/oscuro y mobile-first                             |
| ORM           | **Drizzle ORM** + drizzle-kit                                               | Esquema tipado en TypeScript y migraciones SQL versionadas                           |
| Base de datos | **PGlite** (Postgres embebido) en local · **PostgreSQL** en producción      | Mismo dialecto y migraciones en los dos entornos, sin instalar nada para desarrollar |
| Autenticación | **nuxt-auth-utils** (sesión en cookie sellada) + contraseñas con **scrypt** | Sesiones sin estado en servidor; OAuth de Google opcional                            |
| Validación    | **Zod 4**                                                                   | Esquemas compartidos cliente/servidor (`shared/schemas`) con mensajes i18n           |
| Fechas        | **date-fns 4** + **@date-fns/tz**                                           | Zonas horarias y cambios de horario (DST) correctos                                  |
| Recurrencia   | **rrule**                                                                   | Reglas RFC 5545 con excepciones por ocurrencia                                       |
| i18n          | **@nuxtjs/i18n**                                                            | Español por defecto e inglés                                                         |
| PWA           | **@vite-pwa/nuxt** (Workbox)                                                | Instalable y con lectura sin conexión                                                |

## Calidad y herramientas

| Herramienta                                | Uso                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------- |
| **Vitest** + @nuxt/test-utils + happy-dom  | Tests unitarios y de servicios (contra PGlite real)                       |
| **Playwright**                             | e2e sobre la build de producción en escritorio (Chrome) y móvil (Pixel 7) |
| **ESLint** (`@nuxt/eslint`) + **Prettier** | Lint y formato comunes a mis proyectos Nuxt                               |
| **vue-tsc** (`nuxt typecheck`)             | Comprobación de tipos                                                     |
| **GitHub Actions**                         | CI: lint, typecheck, tests unitarios y build en cada push                 |
| **Docker**                                 | `Dockerfile` (producción fuera de Vercel)                                 |
| **Vercel** (Nuxt nativo, Fluid compute)    | Hosting de la instancia en uso                                            |

## Instalación y configuración

**Requisitos**: Node 22+ y npm. Nada más para desarrollar: la BD es PGlite (Postgres en WASM) dentro de `.data/`.
Para los e2e, una vez: `npx playwright install chromium`.

```bash
npm install                # instala, prepara Nuxt y activa el hook de Git (.githooks)
cp .env.example .env       # Windows: copy .env.example .env
npm run dev                # http://localhost:3000 (migra al arrancar)
```

| Variable                                  | Para qué                                                         | Local      |
| ----------------------------------------- | ---------------------------------------------------------------- | ---------- |
| `DATABASE_URL`                            | Postgres real (`postgres://…`). Vacía = PGlite en `.data/pglite` | vacía      |
| `DATABASE_URL_UNPOOLED`                   | Conexión directa para migraciones (Neon)                         | vacía      |
| `NUXT_APP_SECRET`                         | Sella la cookie de sesión (32+ caracteres)                       | cualquiera |
| `NUXT_OAUTH_GOOGLE_CLIENT_ID` / `_SECRET` | Acceso con Google (opcional)                                     | vacías     |
| `NUXT_OAUTH_APPLE_*`                      | Acceso con Apple (opcional; ver `.env.example`)                  | vacías     |
| `NUXT_PUBLIC_DEMO`                        | Muestra credenciales de prueba en `/login`                       | vacía      |
| `NUXT_ADMIN_EMAILS`                       | Administradores de la instancia (`/admin`)                       | opcional   |

Producción (Vercel + Neon): [DESPLIEGUE.md](./DESPLIEGUE.md).
