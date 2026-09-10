# Implementation Plan: Portal Certificados — Andamiaje, Imagen Corporativa y Bloques Compartidos

**Branch**: `009-portal-certificados` | **Date**: 2026-08-12 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/009-portal-certificados/spec.md`

## Summary

Completar el SPA Angular 22 `frontend/portal-certificados` (EPIC-06 / TKT-060) sobre el scaffold TKT-001: sustituir el placeholder de Angular por el shell del Servicio Virtual CCB, copiar y extender el tema `--ccb-*` ya materializado en `portal-verificacion`, instalar `@spartan-ng/brain` **headless** + Tailwind 4 mapeado a tokens, y dejar bloques compartidos, features lazy-loaded (stubs/maquetas), guarda/interceptores (presencia de token en `sessionStorage`, correlation id de sesión de página) y `CarritoStore` (tope 100 unidades, solo memoria). Sin búsqueda real, liquidación, MAUC, OAuth depósitos ni consumo de APIs de negocio (TKT-061…066).

## Technical Context

**Language/Version**: TypeScript ~5.x / Angular 22 (componentes standalone, signals, lazy routes); Node/npm según `packageManager` del scaffold (`npm@11`). Locale `es-CO`.

**Primary Dependencies**: `@angular/common` (HttpClient, interceptors funcionales), `@angular/router` (guarda), `@angular/forms` (disponible; maquetas estáticas no validan). **`@spartan-ng/brain`** headless (sin helm). **Tailwind CSS 4** (`@tailwindcss/postcss`) con `@theme` → `--ccb-*`. Tema SCSS CCB (`src/styles/ccb/` copiado de verificación + `_stepper` / `_result-list` / `_nav-hub` / `_spartan`). Vitest del scaffold. Sin `@ngrx/signals` en este ticket (research R7). Sin Cognito SDK.

**Storage**: `sessionStorage` **solo** para el valor de credencial (`ccb.certificados.accessToken`). Carrito y correlation id en memoria del proceso de la página. MUST NOT `localStorage` para tokens ni carrito.

**Testing**: TDD obligatorio (Red → Green → Refactor): spec `.spec.ts` antes de guarda, interceptores, store, bloques shared y shell. `ng test` (Vitest). Checklist visual §12 y smoke a11y/navegadores en [quickstart.md](./quickstart.md).

**Target Platform**: SPA estática en `certificados.ccb.org.co`; desarrollo `ng serve` (p. ej. `http://localhost:4200`) con proxy `/api/**` → `http://localhost:8081`.

**Project Type**: Frontend SPA (Angular) en monorepo. No modifica microservicios Java. Consume APIs en tickets posteriores; este ticket deja el cliente HTTP y el proxy listos.

**Performance Goals**: Features lazy-loaded (SC-010). Sin SLA de 3G propio de verificación (RNF-32); el bundle inicial es shell + tema, no las nueve features.

**Constraints**: Imagen corporativa inmutable (guía + ADR-0001); WCAG 2.1 AA (RNF-33); Chrome/Edge/Firefox/Safari (RNF-31); tope 100 unidades; token = presencia no vacía (sin Cognito); guarda no cableada a stubs; correlation id único por carga de página; CORS prod `*.ccb.org.co`; sin Material, Bootstrap CSS, Aura, Inter/Roboto, paquete npm de marca.

**Scale/Scope**: 1 shell + 8 bloques shared + 9 features lazy + stub `/login` + 3 interceptores + 1 guarda + 1 store. Maquetas reales solo en `/inicio`, `/buscar-inscritos`, `/descargas`.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Angular 22. `@spartan-ng/brain` headless + Tailwind 4 justificados por **ADR-0001** enmendado (no es desviación). Sin Cognito SDK ni Material ni PrimeNG. ✅ |
| II. Clean Architecture + CQRS | Baja (FE) | Separación `core` / `shared` / `features/*`. HttpClient solo en servicios. No aplica capas Java. ✅ |
| III. Base de Datos | N/A | Portal no toca SQL Server/Liquibase/JPA. ✅ |
| IV. Integraciones SOAP | N/A | Fuera de alcance. ✅ |
| V. Resiliencia e Idempotencia | Media | Tope 100 unidades (rechazo, no mutación). Stubs sin POST de liquidación. ✅ |
| VI. Auth y CORS | **Central** | Guarda/interceptor por **presencia** en `sessionStorage`; sin Cognito/MAUC/OAuth depósitos. `/login` stub. CORS lo aplican los APIs; origen previsto `certificados.ccb.org.co`. ✅ |
| VII. Seguridad y Protección de Datos | Alta | Sin secrets en repo; tokens no en `localStorage`; toasts sin PII/stack; environments para URLs. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Specs primero para guarda, interceptores, store y bloques (TKT-060 / FR-035). ✅ |
| IX. Calidad | Alta | Convenciones `.cursor/rules/angular-frontend.mdc`; commits convencionales; copy/dominio UI en español. ✅ |
| X. Observabilidad | Media | `X-Correlation-Id` de **sesión de página** (FR-031). Dynatrace APM es de microservicios. ✅ |
| XI. Rendimiento y Capacidad | Media | Lazy features; Spartan brain sin helm/presets pesados. Tope 100 es invariante de dominio. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS. Sin violaciones de constitución. La duplicación de activos de marca (vs paquete npm) está **permitida** por FR-009, no es excepción constitucional.

**Re-evaluación post-Phase 1**: PASS. Contratos UI/HTTP, data-model de cliente y quickstart no introducen Cognito, JPA, SOAP, ni cambios a backends. Spartan brain/Tailwind permanecen justificados por ADR-0001. Correlation id de sesión (distinto al interceptor de `007`) está explicitado en research R4 y contrato HTTP. `CarritoStore` con signals nativos evita dependencia `@ngrx/signals` sin ADR.

## Project Structure

### Documentation (this feature)

```text
specs/009-portal-certificados/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── ui-shell.md
│   ├── ui-shared-blocks.md
│   ├── ui-routes-stubs.md
│   └── client-http.md
└── tasks.md             # /speckit-tasks — NOT created here
```

### Source Code (repository root)

```text
frontend/portal-certificados/
├── public/assets/brand/                 # Copia desde portal-verificacion + go.png
│   ├── fonts/                           # TradeGothicLTPro 2C577A_*
│   ├── images/                          # logo-ccb.svg, favicons, go.png
│   └── icons/                           # icons-sprite.svg (ampliar glifos §9 si faltan)
├── src/assets/brand/legacy/             # Extractos CSS de referencia (no al bundle)
├── proxy.conf.json                      # /api → localhost:8081
├── src/
│   ├── styles/ccb/
│   │   ├── _tokens.scss                 # + --ccb-input-bg/borde, --ccb-lista-hover
│   │   ├── _fonts.scss
│   │   ├── _base.scss
│   │   ├── _layout.scss                 # + overlay z-index 98
│   │   ├── _components.scss
│   │   ├── _stepper.scss                # NUEVO
│   │   ├── _result-list.scss            # NUEVO
│   │   ├── _nav-hub.scss                # NUEVO
│   │   ├── _spartan.scss                # NUEVO
│   │   └── _index.scss
│   ├── styles.scss                      # @use ccb + @import tailwindcss + @theme
│   ├── environments/
│   │   ├── environment.ts               # apiBaseUrl prod, portalVerificacionUrl
│   │   └── environment.development.ts
│   ├── index.html                       # lang=es-CO, title CCB Certificados, favicon CCB
│   ├── main.ts
│   └── app/
│       ├── app.ts / app.html / app.scss / app.spec.ts   # Shell CCB (sin placeholder)
│       ├── app.config.ts                # router, HttpClient+interceptors, locale
│       ├── app.routes.ts                # '' → inicio; lazy features; /login
│       ├── core/
│       │   ├── auth/
│       │   │   ├── auth.guard.ts|.spec.ts
│       │   │   ├── auth.interceptor.ts|.spec.ts
│       │   │   └── session-token.ts     # clave sessionStorage + helpers
│       │   ├── http/
│       │   │   ├── correlation-id.service.ts|.spec.ts
│       │   │   ├── correlation-id.interceptor.ts|.spec.ts
│       │   │   └── error.interceptor.ts|.spec.ts
│       │   └── icons/
│       │       └── load-icon-sprite.ts  # patrón portal-verificacion
│       ├── shared/
│       │   ├── ui/
│       │   │   ├── ccb-page-header/
│       │   │   ├── ccb-stepper/
│       │   │   ├── ccb-select/
│       │   │   ├── ccb-result-list/
│       │   │   ├── error-message/
│       │   │   ├── loading-spinner/
│       │   │   └── carrito-indicator/
│       │   ├── notifications/
│       │   │   └── notification.service.ts|.spec.ts
│       │   └── carrito/
│       │       ├── item-carrito.model.ts
│       │       └── carrito.store.ts|.spec.ts
│       └── features/
│           ├── inicio/                  # hub .item-nav-ser
│           ├── busqueda/                # /buscar-inscritos maqueta estática
│           ├── descargas/               # maqueta estática
│           ├── carrito/
│           ├── liquidacion/
│           ├── afiliados/
│           ├── depositos/
│           ├── especiales/
│           ├── costumbres/
│           └── login/                   # stub destino 401/guarda
├── package.json                         # + @spartan-ng/brain, tailwindcss, @tailwindcss/postcss, postcss
└── angular.json                         # proxyConfig en serve
```

**Structure Decision**: Extender el scaffold `frontend/portal-certificados` (no `ng new`). Copiar marca desde `frontend/portal-verificacion` y extender SCSS transaccional. Features lazy según `.cursor/rules/angular-frontend.mdc`. Guarda exportada pero **no** aplicada a rutas de feature. Sin tocar módulos Java ni `portal-verificacion` (salvo lectura/copia de activos).

## Complexity Tracking

> Sin violaciones de constitución. Decisiones de alcance (no gates fallidos):

| Decisión | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Duplicar `assets/brand` + `styles/ccb` en este portal | FR-009 / guía §2: no extraer paquete npm en TKT-060 | Paquete compartido ahora — fuera de alcance y acoplaba el release de verificación |
| Signals nativos en `CarritoStore` (no `@ngrx/signals`) | Tope 100 + recuento no requieren el paquete; Constitución I exige ADR para deps nuevas | NgRx SignalStore — la regla Angular lo sugiere para estado compartido, pero el store de TKT-060 es mínimo; TKT-062 MAY adoptarlo con ADR |
| Correlation id de sesión ≠ interceptor de `007` | Clarificación Q4 / FR-031 | Copiar `correlationIdInterceptor` de verificación — generaría un id por request |
| Overlay de menú (ausente en verificación) | FR-001: overlay z-index 98 / Escape | Solo panel 99 — no hay superficie de cierre ni foco documentado |
| Guarda no cableada a stubs | Clarificación Q2 / FR-029 | Proteger todas las rutas — impediría validar shell sin token y anticiparía MAUC/depósitos |
