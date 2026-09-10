# Implementation Plan: Portal Certificados — Historial y Descargas

**Branch**: `010-portal-historial-descargas` | **Date**: 2026-08-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/010-portal-historial-descargas/spec.md`

## Summary

Completar la ruta existente `/descargas` de `frontend/portal-certificados` (EPIC-06 / TKT-066 / HU-12, HU-13) sustituyendo la maqueta de TKT-060 por el flujo real: formulario institucional (catálogo `tiposDocumento`, número, dígito NIT), historial paginado de 60 días contra `descargas-api` (8082), distintivos de estado con tokens `--ccb-*`, y descarga mediante URL temporal de 15 minutos retenida solo en memoria de la fila. Reloj de cliente para “Regenerar URL”. Sin stepper, sin visor PDF, sin MAUC, sin modificar microservicios.

## Technical Context

**Language/Version**: TypeScript ~5.x / Angular 22 (standalone, signals, lazy `loadComponent`); Node/npm según `packageManager` del scaffold (`npm@11`). Locale `es-CO` ya cableado en TKT-060.

**Primary Dependencies**: `@angular/common` (HttpClient — solo en servicios), `@angular/forms` (`ReactiveFormsModule`), `@angular/router` (ruta existente), `@spartan-ng/brain` ya instalado (`CcbSelect`). Vitest del scaffold. Sin Cognito SDK, sin pdf.js, sin `@ngrx/signals`, sin Material.

**Storage**: `sessionStorage` **solo** para la credencial de canal ya definida (`ccb.certificados.accessToken`). URL temporal `{ url, expiraEn }` y transición CERTIFICADO_EMITIDO → DESCARGADA **solo en memoria de la fila**. MUST NOT `localStorage`. MUST NOT persistir URLs.

**Testing**: TDD obligatorio (Red → Green → Refactor): specs antes de badge, servicios HTTP, validación, vigencia de URL y pantalla. `ng test` (Vitest). Checklist visual guía §6.3 / §12 y smoke a11y/navegadores en [quickstart.md](./quickstart.md).

**Target Platform**: SPA estática en `certificados.ccb.org.co`; desarrollo `ng serve` (`http://localhost:4200`) con proxy partido: historial/URL → `:8082`, catálogo → `:8081`.

**Project Type**: Frontend SPA (Angular) en monorepo. No modifica módulos Java `descargas-*` ni `solicitudes-*`. Consume contratos 008 y 011.

**Performance Goals**: Inicio perceptible de descarga P95 < 3 s para archivos < 5 MB (RNF-04 / SC-005). Feature sigue lazy-loaded. Sin SLA 3G de verificación.

**Constraints**: Imagen CCB inmutable (guía §6.3, ADR-0001); WCAG 2.1 AA; Chrome/Edge/Firefox/Safari; JWT M2M vía interceptor existente; ventana 60 días solo en backend; URL S3 15 min; sin CORS en el SPA; copy legado (“Buscar”, “Descargar”, “Atrás”, “Descarga de certificados”); HttpClient nunca en el componente.

**Scale/Scope**: 1 pantalla (`/descargas`) + 2 servicios HTTP + 1 badge extraído a shared + extensión de `CcbResultList` / CVA de `CcbSelect` + proxy de desarrollo. Fuera: HU-17, MAUC, depósitos, búsqueda, carrito, visor PDF, backends.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Angular 22. Reutiliza Spartan brain + Tailwind 4 de ADR-0001 (ya en TKT-060). Sin deps nuevas. ✅ |
| II. Clean Architecture + CQRS | Baja (FE) | HttpClient solo en servicios; pantalla con signals. No aplica capas Java. ✅ |
| III. Base de Datos | N/A | Portal no toca SQL Server/JPA/SP. ✅ |
| IV. Integraciones SOAP | N/A | Fuera de alcance. ✅ |
| V. Resiliencia e Idempotencia | Media | “Buscar” disabled en vuelo; reutiliza URL vigente; regeneración explícita. ✅ |
| VI. Auth y CORS | **Central** | JWT M2M vía interceptor 009; sin MAUC; CORS en microservicios. Proxy local no relaja prod. ✅ |
| VII. Seguridad y Protección de Datos | Alta | URL 15 min solo en memoria; sin PII/stack/`correlationId` en UI; sin secrets en repo. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Specs primero (TKT-066 / FR-028). ✅ |
| IX. Calidad | Alta | Reglas Angular; copy/dominio UI en español; commits convencionales. ✅ |
| X. Observabilidad | Media | `X-Correlation-Id` de sesión de página (ya TKT-060). Dynatrace es de APIs. ✅ |
| XI. Rendimiento y Capacidad | Media | P95 percibido < 3 s en descarga; lista paginada size 10; lazy feature. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS. Sin violaciones de constitución.

**Re-evaluación post-Phase 1**: PASS. Contratos de cliente, data-model y quickstart no introducen Cognito SDK, JPA, SOAP, visor PDF, ni cambios a backends. Proxy partido es solo desarrollo. Reloj de cliente (no 403 de S3) alinea RNF-19. Badge y lista reutilizan tokens `--ccb-*`.

## Project Structure

### Documentation (this feature)

```text
specs/010-portal-historial-descargas/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── client-api-historial-descargas.md
│   ├── ui-descargas.md
│   └── ui-estado-badge.md
└── tasks.md             # /speckit-tasks — NOT created here
```

### Source Code (repository root)

```text
frontend/portal-certificados/
├── proxy.conf.js                    # NUEVO (reemplaza proxy.conf.json)
├── angular.json                     # proxyConfig → proxy.conf.js
├── src/
│   ├── styles/ccb/_components.scss  # + .badge-verde|azul|rojo|gris (tokens)
│   ├── environments/                # sin cambio de forma; apiBaseUrl ''
│   └── app/
│       ├── app.routes.ts            # /descargas se mantiene
│       ├── core/                    # interceptores/guarda: NO reimplementar
│       ├── shared/ui/
│       │   ├── ccb-select/          # + ControlValueAccessor
│       │   ├── ccb-result-list/     # + totalResultados, templates, chevron opcional
│       │   ├── error-message/       # reutilizar
│       │   ├── loading-spinner/     # reutilizar
│       │   └── ccb-estado-solicitud-badge/   # extraído tras verde
│       └── features/descargas/
│           ├── descargas.component.ts|html|scss|spec.ts
│           ├── certificados.service.ts|spec.ts
│           ├── catalogos.service.ts|spec.ts   # o core/catalogos si se extrae igual
│           ├── reloj.ts|spec.ts
│           ├── iniciar-descarga.ts|spec.ts
│           └── validacion-documento.ts|spec.ts
```

**Structure Decision**: Extender `frontend/portal-certificados` (no `ng new`, no segundo SPA). La pantalla permanece en `features/descargas`. Servicios HTTP junto a la feature (catálogo extraíble a `core/` si TKT-061 lo necesita; en este ticket puede nacer en la feature y subirse a `core/catalogos` si evita ciclo). Shared solo recibe el badge **después** del ciclo en verde y las extensiones mínimas de lista/select. Sin tocar `portal-verificacion` ni módulos Java.

## Complexity Tracking

> Sin violaciones de constitución. Decisiones de alcance (no gates fallidos):

| Decisión | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| `proxy.conf.js` con match exacto `/api/v1/solicitudes` → 8082 | Historial vive en descargas; `solicitudes/{id}/pago-url` vive en 8081 | Prefijo `/api/v1/solicitudes` → 8082 enviaría pago-url al servicio incorrecto |
| Extender `CcbResultList` (N total, templates, sin href) | FR-008: dos columnas ricas + índice = `totalElements` | Fork de lista o tabla HTML — viola guía §14 y FR-035 |
| Reloj de cliente vs `expiraEn` | Clarificación Q1 / CA-13.3 | 403 de S3 (texto del ticket) — la spec lo rechazó |
| No cablear `authGuard` en `/descargas` | Reutilizar 401 del interceptor (FR-025); 009 no cableó stubs | Guardar la ruta — cambia el contrato del andamiaje y anticipa MAUC |
| `CatalogosService` aparte de `CertificadosService` | Catálogo es 8081 / RF-35; historial es 8082 | Un servicio mezclado — peor cohesión y reuso TKT-061 |
