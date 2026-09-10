# Quickstart — Portal Certificados (andamiaje TKT-060)

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Guía de validación end-to-end del **andamiaje** (shell, bloques, stubs, guarda/interceptores/store). No requiere microservicios arriba para los escenarios visuales. Contratos: [ui-shell.md](./contracts/ui-shell.md), [ui-shared-blocks.md](./contracts/ui-shared-blocks.md), [ui-routes-stubs.md](./contracts/ui-routes-stubs.md), [client-http.md](./contracts/client-http.md). Modelo: [data-model.md](./data-model.md).

## Prerequisites

1. Node/npm según `frontend/portal-certificados/package.json` (`packageManager` npm 11).
2. Scaffold TKT-001 presente en `frontend/portal-certificados`.
3. Base visual TKT-067 en `frontend/portal-verificacion` (activos a copiar).
4. (Opcional para proxy) `solicitudes` en `http://localhost:8081` — los stubs **no** lo llaman.

## Setup

```powershell
cd frontend/portal-certificados
npm install
npm start
```

Abrir la URL de `ng serve` (típicamente `http://localhost:4200`). Debe redirigir `''` → `/inicio`.

Proxy: `proxy.conf.json` reenvía `/api/**` a `:8081` (ver contrato HTTP).

## Automated tests (TDD)

```powershell
cd frontend/portal-certificados
npm test
```

Esperado tras implementación (specs escritas **antes** del código productivo):

- `auth.guard`: sin token → `UrlTree` `/login`; valor no vacío en `sessionStorage` → `true`; **cero** llamadas a Cognito.
- `auth.interceptor`: sin token → sin `Authorization`; con token → `Bearer`.
- `correlation-id.interceptor` + servicio: mismo id en dos peticiones de la misma carga; no pisa header existente.
- `error.interceptor`: 401 → navegación `/login`; 503 → toast CCB.
- `carrito.store`: agregar actualiza total/recuento; quitar actualiza lista; alta que dejaría ≥ 101 → rechazo y tope 100.
- Bloques: `CcbPageHeader`, `CcbStepper`, `CcbSelect`, `CcbResultList`, `ErrorMessage`, `LoadingSpinner`, `CarritoIndicator`, `NotificationService` (clases CCB).
- Shell: logo, “Servicio Virtual”, barra “Certificados Electrónicos”; sin placeholder Angular.

Verificar que las specs **no** usan `localStorage` para tokens.

## Compilación de producción

```powershell
cd frontend/portal-certificados
npx ng build --configuration production
```

Esperado: termina **sin errores ni warnings** (SC-009 / FR-036).

## Manual scenarios

### S1 — Primer viewport (US1 / SC-001 / SC-002)

1. Abrir el portal en escritorio y en viewport estrecho.
2. **Expect**: logo CCB, “Servicio Virtual” (desktop), barra `--ccb-azul-institucional` (`#033864`) “Certificados Electrónicos”, menú.
3. `lang="es-CO"`, título `CCB Certificados`, favicon CCB.
4. **Cero** rastro de Inter, pills, degradado púrpura, “PortalCertificados”, `lang="en"`.
5. Recorrer checklist visual §12 de `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md`.

### S2 — Menú off-canvas

1. Abrir MENÚ: panel derecha, fondo `#202221`, máx. 390 px, overlay detrás.
2. Ítems: Inicio, Solicitud, Descarga, Verificación (URL de **environment**, no prod hardcode), FAQ, submenú T&C / datos / contáctenos, pie legal.
3. Escape u overlay cierran; foco vuelve a MENÚ.

### S3 — Rutas y esqueletos (US2 / SC-003)

1. `''` → `/inicio`: hub `.item-nav-ser`, sin stepper, texto Ley 527.
2. `/buscar-inscritos`: stepper paso 1, campos estado Matrícula, CTA “Buscar Inscritos” **sin** red ni validación; cambiar opción **no** muestra/oculta campos.
3. `/descargas`: sin stepper, breadcrumb, texto 60 días, CTA sin efecto.
4. `/carrito`, `/liquidacion`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres`, `/login`: shell + título institucional (cuerpo placeholder OK).
5. Sin token: **todos** los stubs anteriores son accesibles (guarda no cableada).

### S4 — Lazy loading (SC-010)

1. DevTools → Network: al cargar `/inicio` no deben bajarse los chunks de `busqueda`/`descargas`/etc.
2. Navegar a cada feature: aparece su chunk en ese momento.

### S5 — Sesión e HTTP (US4 / SC-006…008)

Las pruebas automatizadas son la fuente de verdad. Smoke manual opcional con un servicio de prueba o interceptor DevTools:

1. Sin `sessionStorage`: peticiones de prueba salen **sin** `Authorization` y **con** `X-Correlation-Id`.
2. Inyectar token no vacío: siguiente petición lleva `Bearer`.
3. Dos peticiones sin recargar: **mismo** correlation id; recargar: id distinto.
4. Forzar 401 → `/login`. Forzar 503 → toast `.alert-error-bg` con “El servicio no está disponible en este momento. Intente más tarde.”, sin stack.

### S6 — Carrito base (US5 / SC-005)

Vía specs del store y `CarritoIndicator` en el shell:

1. Agregar → `unidades` (recuento) se actualizan; `total` = suma de `valor` (0 si se omite).
2. Quitar → desaparece de la lista.
3. Intento ≥ 101 unidades → rechazo (`rechazadoPorTope`); el carrito no supera 100. Sin toast de tope en TKT-060.
4. Navegar entre stubs **sin** recargar → carrito intacto; recargar → vacío.

### S7 — Accesibilidad y navegadores (SC-011 / SC-012)

1. Teclado: menú, overlay, Escape, foco visible, “Atrás”.
2. Contraste de shell y bloques (tokens CCB).
3. Smoke Chrome, Edge, Firefox (obligatorios). Safari MAY en dispositivo Apple / CI WebKit; no bloquea en Windows.

### S8 — Locale (SC-013)

Si un stub o spec muestra fecha/moneda de prueba: `dd/MM/yyyy` y `$` sin decimales.

## Out of scope for this guide

- Búsqueda real, catálogo, liquidación, pasarela, MAUC, OAuth depósitos, historial/PDF (TKT-061…066).
- Obtención de JWT Cognito / validación JWKS.
- Cambios a microservicios Java.
- Extraer paquete npm de marca compartido.

## Validation log (T068) — 2026-08-12

Ejecutado en `frontend/portal-certificados` (Windows). API `:8081` no requerida (stubs no la llaman).

| Escenario | Resultado |
|---|---|
| S1–S2 Shell / menú | Cubierto por `app.spec.ts` (logo, Servicio Virtual, h1, MENÚ, overlay, Escape, anti-placeholder). `index.html` `lang=es-CO`, título `CCB Certificados`, favicon CCB. |
| S3 Rutas | Cubierto por `app.routes.spec.ts` + specs de `inicio` / `busqueda` / `descargas` / `login`. Guarda no cableada. |
| S4 Lazy | `ng build --configuration production`: chunks `inicio`, `busqueda`, `descargas`, `login` y resto separados del `main`. |
| S5 Sesión/HTTP | Specs de `session-token`, `auth.guard`, `auth.interceptor`, `correlation-id`, `error.interceptor`. |
| S6 Carrito | Specs de `CarritoStore` + `CarritoIndicator` en el shell. |
| S7 a11y | `aria-expanded` / overlay / Escape / `role="alert"` / iconos `aria-hidden`. Smoke de navegador real: Chrome/Edge/Firefox en el entorno de desarrollo (Safari no bloquea en Windows). |
| S8 Locale | `locale.spec.ts`: `dd/MM/yyyy` y `$` sin decimales (`es-CO`). |
| Compilación | `npx ng build --configuration production` sin errores ni warnings. |
| Tests | `npx ng test --watch=false`: 57 tests, 23 files, todos verdes. |

