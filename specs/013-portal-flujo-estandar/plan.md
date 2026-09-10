# Implementation Plan: Portal Certificados — Flujo Estándar (Búsqueda, Carrito, Liquidación y Pago)

**Branch**: `013-portal-flujo-estandar` | **Date**: 2026-08-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/013-portal-flujo-estandar/spec.md`

## Summary

Completar las rutas existentes `/buscar-inscritos`, `/carrito` y `/liquidacion` de `frontend/portal-certificados` (EPIC-06 / TKT-061, TKT-062 / HU-01, HU-02, HU-03, HU-10, HU-11) sustituyendo las maquetas de TKT-060 por el flujo real: búsqueda de inscrito contra `solicitudes-api` (8081), catálogo filtrado en la misma `/carrito`, carrito en memoria (tope 100, matrículas mixtas permitidas) y liquidación estándar (`servicioId` 36). Total > $0 → redirect a la URL de pasarela que envía el servicio; total = $0 → confirmación inmediata en `/liquidacion`. Sin pantalla de retorno, sin MAUC, sin modificar microservicios ni `/descargas`.

## Technical Context

**Language/Version**: TypeScript ~5.x / Angular 22 (standalone, signals, lazy `loadComponent`); Node/npm según `packageManager` del scaffold (`npm@11`). Locale `es-CO` ya cableado en TKT-060.

**Primary Dependencies**: `@angular/common` (HttpClient — solo en servicios), `@angular/forms` (`ReactiveFormsModule`), `@angular/router` (rutas existentes), `@spartan-ng/brain` ya instalado (`CcbSelect`). Vitest del scaffold. Sin Cognito SDK, sin `@ngrx/signals`, sin Material, sin helm.

**Storage**: `sessionStorage` **solo** para la credencial de canal ya definida (`ccb.certificados.accessToken`). Inscrito seleccionado, carrito, datos del solicitante y `solicitudId` **solo en memoria de la sesión de página**. MUST NOT `localStorage`. MUST NOT persistir carrito, inscrito ni `solicitudId`.

**Testing**: TDD obligatorio (Red → Green → Refactor): specs antes de servicios HTTP, validación, almacén de carrito ampliado y cada pantalla. Tras el verde: operador compartido anti-duplicado (500 ms) y directiva anti-doble-clic. `ng test` (Vitest). Checklist visual guía §6.2 / §6.4 / §6.5 / §12 y smoke a11y/navegadores en [quickstart.md](./quickstart.md).

**Target Platform**: SPA estática en `certificados.ccb.org.co`; desarrollo `ng serve` (`http://localhost:4200`) con proxy ya partido (010): historial/URL descarga → `:8082`; resto de `/api` (inscritos, catálogos, liquidación, `pago-url`) → `:8081`. **Sin cambio de proxy.**

**Project Type**: Frontend SPA (Angular) en monorepo. No modifica módulos Java `solicitudes-*` ni `descargas-*`. Consume contratos 011 y 012. No toca `portal-verificacion`.

**Performance Goals**: Búsqueda válida P95 percibido < 2 s (RNF-01 / SC-001). Liquidación válida P95 percibido < 10 s (RNF-02 / SC-009). El portal MUST NOT imponer timeout de cliente más agresivo que el del servicio. Features siguen lazy-loaded.

**Constraints**: Imagen CCB inmutable (guía §6.2, §6.4, §6.5, ADR-0001); WCAG 2.1 AA; Chrome/Edge/Firefox/Safari; JWT M2M vía interceptor existente; tope 100 unidades (suma de todas las líneas); fecha límite solo la del servicio; sin CORS en el SPA; copy legado; HttpClient nunca en el componente; sin búsqueda al escribir; sin login de afiliado.

**Scale/Scope**: 3 rutas existentes + 3 servicios HTTP (catálogos extendido, inscritos/catálogo, liquidación/pago-url) + 1 store de inscrito + ampliación de `CarritoStore` + 2 extraídos post-verde (operador RxJS, directiva). Fuera: MAUC, especiales, depósitos, `/descargas`, backends, callback de pasarela.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Angular 22. Reutiliza Spartan brain + Tailwind 4 de ADR-0001 (ya en TKT-060). Sin deps nuevas. ✅ |
| II. Clean Architecture + CQRS | Baja (FE) | HttpClient solo en servicios; pantallas con signals. No aplica capas Java. ✅ |
| III. Base de Datos | N/A | Portal no toca SQL Server/JPA/SP. ✅ |
| IV. Integraciones SOAP | N/A | Fuera de alcance (FR-044). ✅ |
| V. Resiliencia e Idempotencia | Alta | CTA búsqueda disabled en vuelo; 500 ms anti-duplicado del mismo criterio; Liquidar disabled en vuelo; segundo Liquidar post-éxito = orden nueva; no reliquidar si falta URL. ✅ |
| VI. Auth y CORS | **Central** | JWT M2M vía interceptor 009; sin MAUC; CORS en microservicios. Proxy local no relaja prod. ✅ |
| VII. Seguridad y Protección de Datos | Alta | Sin PII/stack/`correlationId` en UI; correo validado en borde; sin secrets; `solicitudId` no persiste. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Specs primero (FR-039 / TKT-061 / TKT-062). ✅ |
| IX. Calidad | Alta | Reglas Angular; copy/dominio UI en español; commits convencionales. ✅ |
| X. Observabilidad | Media | `X-Correlation-Id` de sesión de página (ya TKT-060). Dynatrace es de APIs. ✅ |
| XI. Rendimiento y Capacidad | Media | P95 búsqueda < 2 s; P95 liquidación < 10 s; size 20; lazy features. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS. Sin violaciones de constitución.

**Re-evaluación post-Phase 1**: PASS. Contratos de cliente, data-model y quickstart no introducen Cognito SDK, JPA, SOAP, pantalla de retorno, persistencia de carrito/`solicitudId`, ni cambios a backends. El proxy de 010 ya enruta `pago-url` a 8081. Catálogo y carrito conviven en `/carrito`. Confirmación $0 vive en `/liquidacion` (sin ruta nueva).

## Project Structure

### Documentation (this feature)

```text
specs/013-portal-flujo-estandar/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── client-api-flujo-estandar.md
│   ├── ui-buscar-inscritos.md
│   ├── ui-carrito.md
│   └── ui-liquidacion.md
└── tasks.md             # /speckit-tasks — NOT created here
```

### Source Code (repository root)

```text
frontend/portal-certificados/
├── proxy.conf.js                    # SIN CAMBIO (010 ya parte 8082/8081)
└── src/app/
    ├── app.routes.ts                # rutas se mantienen
    ├── core/
    │   ├── catalogos/               # + listarOpcionesBusqueda()
    │   ├── http/                    # interceptores: NO reimplementar
    │   └── rxjs/                    # NUEVO post-verde: antiDuplicadoCriterio
    ├── shared/
    │   ├── carrito/                 # store ampliado (cantidad, matrícula, tope)
    │   ├── inscrito/                # NUEVO: contexto inscrito seleccionado
    │   └── ui/
    │       ├── ccb-page-header/     # reutilizar
    │       ├── ccb-stepper/         # reutilizar
    │       ├── ccb-select/          # reutilizar (CVA ya en 010)
    │       ├── ccb-result-list/     # reutilizar (totalResultados ya en 010)
    │       ├── error-message/       # reutilizar
    │       ├── loading-spinner/     # reutilizar
    │       ├── carrito-indicator/   # reutilizar (unidades del store)
    │       └── prevent-double-click/  # NUEVO post-verde
    └── features/
        ├── busqueda/
        │   ├── busqueda.component.ts|html|scss|spec.ts
        │   ├── inscritos.service.ts|spec.ts
        │   ├── validacion-criterio.ts|spec.ts
        │   └── resultados-busqueda.component.ts   # hijo, NO ruta
        ├── carrito/
        │   ├── carrito.component.ts|html|scss|spec.ts
        │   └── catalogo-certificados.component.ts|spec.ts  # hijo, NO ruta
        ├── liquidacion/
        │   ├── liquidacion.component.ts|html|scss|spec.ts
        │   ├── datos-solicitante.component.ts|spec.ts      # hijo, NO ruta
        │   ├── confirmacion.component.ts|spec.ts           # hijo, NO ruta
        │   └── liquidacion.service.ts|spec.ts
        └── descargas/               # MUST NOT tocar
```

**Structure Decision**: Extender `frontend/portal-certificados` (no `ng new`, no segundo SPA). Las tres rutas de TKT-060 se **completan**; no se inventan direcciones. Los nombres de ticket (`ResultadosBusquedaComponent`, `CatalogoCertificadosComponent`, `DatosSolicitanteComponent`, `ConfirmacionComponent`) son **hijos** de las pantallas existentes, no rutas. `InscritosService` cubre búsqueda + catálogo (mismo agregado 011). `CatalogosService` de 010 se **extiende** con `opcionesBusqueda` (reusa `tiposDocumento`). Shared solo recibe el operador RxJS y la directiva **después** del ciclo en verde. Sin tocar `portal-verificacion` ni módulos Java.

## Complexity Tracking

> Sin violaciones de constitución. Decisiones de alcance (no gates fallidos):

| Decisión | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Catálogo + carrito en `/carrito` | Patrón del legado y supuesto de la spec | Ruta `/catalogo` — viola FR-001 / FR-046 |
| Confirmación $0 en `/liquidacion` (hijo) | FR-032 / FR-046: sin ruta nueva | `/confirmacion` — inventa dirección |
| Carrito mixto (matrícula por línea) | Clarificación Q1 | Vaciar al cambiar de inscrito — la spec lo rechazó |
| POST con matrícula del inscrito **actual** | Contrato 012 no admite matrícula por línea | Enviar matrícula por ítem — el API la ignora / 400 |
| 500 ms solo entre disparos del CTA | Clarificación Q3 | `debounceTime` al escribir — viola FR-008 |
| No cambiar `proxy.conf.js` | 010 ya enruta `solicitudes/{id}/pago-url` a 8081 | Nueva regla — riesgo de romper historial 8082 |
| No cablear `authGuard` | Reutilizar 401 del interceptor (FR-036); 009/010 no cablearon stubs | Guardar las rutas — cambia el contrato del andamiaje |
| Extender `CatalogosService` (no un tercero) | `tiposDocumento` ya vive en `core/catalogos` (010) | Servicio de catálogos por feature — duplica 8081 |
