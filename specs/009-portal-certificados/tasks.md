---
description: "Task list for feature implementation"
---

# Tasks: Portal Certificados — Andamiaje, Imagen Corporativa y Bloques Compartidos

**Input**: Design documents from `specs/009-portal-certificados/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-035 + plan Technical Context). Ciclo Red → Green → Refactor. Spec `.spec.ts` **antes** de guarda, interceptores, store, bloques shared y shell. Sin cambios a microservicios Java ni a `portal-verificacion` (salvo lectura/copia de activos). Sin Cognito SDK, sin MAUC, sin OAuth depósitos, sin `@ngrx/signals`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1…US6)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- App: `frontend/portal-certificados/`
- Shell: `frontend/portal-certificados/src/app/app.ts` / `app.html` / `app.scss` / `app.spec.ts`
- Core: `frontend/portal-certificados/src/app/core/`
- Shared: `frontend/portal-certificados/src/app/shared/`
- Features: `frontend/portal-certificados/src/app/features/`
- Tema: `frontend/portal-certificados/src/styles/ccb/`
- Marca (copia): `frontend/portal-verificacion/public/assets/brand/` → `frontend/portal-certificados/public/assets/brand/`
- Contratos: `specs/009-portal-certificados/contracts/`
- Guía visual: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Completar el scaffold TKT-001: copiar marca desde verificación, instalar `@spartan-ng/brain` headless + Tailwind 4, environments y esqueleto de carpetas.

- [X] T001 Copiar `frontend/portal-verificacion/public/assets/brand/` (fonts `2C577A_*`, `images/` logo+favicons, `icons/icons-sprite.svg`) a `frontend/portal-certificados/public/assets/brand/`; adaptar `SOURCE.md`; portar `Images/go.png` del Presentacion .NET a `frontend/portal-certificados/public/assets/brand/images/go.png` si no está en el set de verificación
- [X] T002 [P] Copiar `frontend/portal-verificacion/src/styles/ccb/` (`_tokens.scss`, `_fonts.scss`, `_base.scss`, `_layout.scss`, `_components.scss`, `_index.scss`) a `frontend/portal-certificados/src/styles/ccb/` sin modificar aún los tokens
- [X] T003 Instalar `@spartan-ng/brain`, `tailwindcss`, `@tailwindcss/postcss` y `postcss` en `frontend/portal-certificados/package.json` (npm en ese directorio); crear `frontend/portal-certificados/postcss.config.json` (o `.mjs`) con plugin `@tailwindcss/postcss`; MUST NOT añadir `primeng`, `@spartan-ng/helm`, `@ngrx/signals`, Angular Material ni presets Aura/Lara/Nora
- [X] T004 [P] Crear `frontend/portal-certificados/src/environments/environment.ts` (`apiBaseUrl` host público `https://certificados.ccb.org.co`, `portalVerificacionUrl` p. ej. `https://verificacion.ccb.org.co`) y `environment.development.ts` (`apiBaseUrl: ''`, `portalVerificacionUrl` local configurable); cablear `fileReplacements` en `frontend/portal-certificados/angular.json` (configuración development)
- [X] T005 Crear esqueleto de carpetas bajo `frontend/portal-certificados/src/app/`: `core/auth/`, `core/http/`, `core/icons/`, `shared/ui/`, `shared/notifications/`, `shared/carrito/`, `features/{inicio,busqueda,carrito,liquidacion,afiliados,depositos,especiales,costumbres,descargas,login}/` (stubs vacíos solo si hace falta para compilar)

**Checkpoint**: `npm install` en `frontend/portal-certificados` termina; activos de marca y SCSS base presentes; environments compilables.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Tema CCB extendido, Tailwind mapeado a `--ccb-*`, Spartan brain headless, locale `es-CO`, proxy `/api`, sprite de iconos y HttpClient. **Bloquea** todas las user stories.

**⚠️ CRITICAL**: No iniciar US1–US6 hasta completar esta fase.

- [X] T006 Extender `frontend/portal-certificados/src/styles/ccb/_tokens.scss` con `--ccb-input-bg: #f6f6f6`, `--ccb-input-borde: #7f7f7f`, `--ccb-lista-hover: #dfe4e9` (FR-006); hex solo en tokens
- [X] T007 [P] Crear `frontend/portal-certificados/src/styles/ccb/_stepper.scss` (`.progress-info`, `.paso1`–`.paso3`, sprite `#progress-*`, línea sólida `--ccb-exito` / punteada `--ccb-gris`) según guía §7 y `contracts/ui-shared-blocks.md`
- [X] T008 [P] Crear `frontend/portal-certificados/src/styles/ccb/_result-list.scss` (`.lista-resultados` / `.ingreso-busqueda-resultados`, hover `--ccb-lista-hover`, labels móviles)
- [X] T009 [P] Crear `frontend/portal-certificados/src/styles/ccb/_nav-hub.scss` (`.item-nav-ser`, flecha `go.png`)
- [X] T010 [P] Crear `frontend/portal-certificados/src/styles/ccb/_spartan.scss` (brain headless → clases CCB; MUST NOT importar helm/Aura/Lara/Nora/Material)
- [X] T011 Extender overlay de menú `z-index: 98` en `frontend/portal-certificados/src/styles/ccb/_layout.scss` (panel ya 99); actualizar `frontend/portal-certificados/src/styles/ccb/_index.scss` para `@use` de `_stepper`, `_result-list`, `_nav-hub`, `_spartan`
- [X] T012 Reemplazar placeholder en `frontend/portal-certificados/src/styles.scss` por `@use 'styles/ccb';`, `@import "tailwindcss";` y bloque `@theme` mapeado a `var(--ccb-*)` (research R2); MUST NOT quedar Inter/Roboto/Google Fonts
- [X] T013 [P] Crear `frontend/portal-certificados/proxy.conf.json` (`/api` → `http://localhost:8081`, `secure: false`, `changeOrigin: true`) y cablear `proxyConfig` en `serve` de `frontend/portal-certificados/angular.json` (`contracts/client-http.md`)
- [X] T014 Copiar patrón `loadIconSprite` a `frontend/portal-certificados/src/app/core/icons/load-icon-sprite.ts` (+ `load-icon-sprite.spec.ts`); invocar desde `frontend/portal-certificados/src/main.ts` antes de `bootstrapApplication`; ampliar `frontend/portal-certificados/public/assets/brand/icons/icons-sprite.svg` con glifos de guía §9 si faltan (`progress-ready`, `progress-currently`, `progress-next`, `arrow-left`, `arrow-right`, `alert-danger`, `icon-close`)
- [X] T015 Registrar en `frontend/portal-certificados/src/app/app.config.ts`: `provideHttpClient()` (T054 **reemplaza** esta llamada con `withInterceptors`; MUST NOT dejar dos `provideHttpClient`), `{ provide: LOCALE_ID, useValue: 'es-CO' }` + `registerLocaleData` de `@angular/common/locales/es-CO` (MUST NOT `provideLocale`); MUST NOT `providePrimeNG`; MUST NOT registrar `authGuard` en rutas

**Checkpoint**: Tema CCB + Tailwind + Spartan brain headless + proxy + locale listos. User stories pueden empezar.

---

## Phase 3: User Story 1 - Reconocer el Servicio Virtual CCB desde el primer viewport (Priority: P1) 🎯 MVP

**Goal**: Sustituir el placeholder de Angular por el shell institucional (logo, “Servicio Virtual”, barra “Certificados Electrónicos”, menú off-canvas con overlay/Escape) en todas las rutas; `lang=es-CO`, título `CCB Certificados`, favicon CCB.

**Independent Test**: Abrir el portal en escritorio y viewport estrecho; recorrer el menú (teclado y puntero); contrastar el primer viewport contra el checklist visual §12. Cero rastro de Inter, pills, degradado púrpura, “PortalCertificados”, `lang="en"` o favicon de Angular (quickstart S1–S2).

### Tests for User Story 1 (TDD — escribir primero) ⚠️

> **NOTE: Write these tests FIRST; ensure they FAIL before implementation**

- [X] T016 [P] [US1] Unit test Red en `frontend/portal-certificados/src/app/app.spec.ts`: logo `alt` Cámara de Comercio de Bogotá; texto “Servicio Virtual”; `h1` “Certificados Electrónicos”; botón MENÚ con `aria-expanded` / `aria-controls`; overlay cierra el menú; Escape cierra y el foco vuelve al botón MENÚ; MUST NOT aparecer Inter, pills, degradado púrpura, “Hello”, “PortalCertificados” ni chrome de login/logout — falla hasta T018–T020

### Implementation for User Story 1

- [X] T017 [P] [US1] Actualizar `frontend/portal-certificados/src/index.html`: `lang="es-CO"`, `<title>CCB Certificados</title>`, favicons CCB (`/assets/brand/images/favico.png` y variantes); eliminar `favicon.ico` de Angular y `lang="en"`
- [X] T018 [US1] Reemplazar placeholder en `frontend/portal-certificados/src/app/app.html` / `app.ts` / `app.scss` por el shell CCB (partir de `frontend/portal-verificacion/src/app/app.html` + overlay `z-index` 98, panel 99, `cerrarMenu` al navegar); Green parcial T016 (marca + menú)
- [X] T019 [US1] Ítems de menú en `frontend/portal-certificados/src/app/app.html` según `contracts/ui-shell.md`: Inicio `/inicio`, Solicitud `/buscar-inscritos`, Descarga `/descargas`, Verificación = `environment.portalVerificacionUrl` (MUST NOT hardcodear URL de producción), FAQ CCB, submenú T&C (`https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf`) / Protección de datos / Contáctenos, pie legal; overlay clic + Escape cierran; foco al botón MENÚ
- [X] T020 [US1] Eliminar todo rastro del placeholder Angular en `frontend/portal-certificados/src/app/app.html`, `app.ts`, `app.scss` y `frontend/portal-certificados/src/styles.scss`; Green T016; smoke: `npm start` muestra shell CCB (router-outlet vacío OK hasta US2)

**Checkpoint**: MVP US1 — primer viewport es Servicio Virtual CCB. Stubs de feature aún no existen.

---

## Phase 4: User Story 3 - Construir pantallas posteriores solo con bloques compartidos (Priority: P1)

**Goal**: Entregar los bloques reutilizables (`CcbPageHeader`, `CcbStepper`, `CcbSelect`, `CcbResultList`, `ErrorMessage`, `LoadingSpinner`, `NotificationService`) con clases CCB. `CarritoIndicator` se entrega en US5 (requiere `CarritoStore`).

**Independent Test**: Instanciar cada bloque en specs de componente; afirmar clases/patrones CCB (breadcrumb flecha, “Atrás”, `.rotulo`, `.info-descripcion`, stepper propio, `.dropdown-campo`, lista desktop/mobile, `.alert-*-bg`, barra de carga institucional). Sin hex hardcodeado en templates de feature.

**Why before US2**: Las maquetas y stubs de US2 MUST usar `CcbPageHeader` / `CcbStepper` / `CcbSelect`.

### Tests for User Story 3 (TDD — escribir primero) ⚠️

- [X] T021 [P] [US3] Unit test Red `ccb-page-header.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/ccb-page-header/`: crumbs (último `.active` sin enlace, separador `#arrow-right`), `h3.rotulo`, `span.delta` opcional, `p.info-descripcion`, control “Atrás” `.btn-icon-text` + `#arrow-left` — falla hasta T028
- [X] T022 [P] [US3] Unit test Red `ccb-stepper.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/ccb-stepper/`: pasos BUSQUEDA / CERTIFICADOS / PAGO; `pasoActual` 1–3 aplica `.pasoN`; iconos `#progress-ready` / `#progress-currently` / `#progress-next`; MUST NOT usar stepper visual de kit — falla hasta T029
- [X] T023 [P] [US3] Unit test Red `ccb-select.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/ccb-select/`: placeholder “Seleccione”; wrapper `.dropdown-campo`; fondo/borde vía tokens `--ccb-input-*` — falla hasta T030
- [X] T024 [P] [US3] Unit test Red `ccb-result-list.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/ccb-result-list/`: índice “Se encontraron N resultados…”; columnas desktop; hover `--ccb-lista-hover`; en viewport estrecho header oculto y etiqueta por celda — falla hasta T031
- [X] T025 [P] [US3] Unit test Red `error-message.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/error-message/`: clase `.alert-error-bg`; `role="alert"`; MUST NOT stack/Aura — falla hasta T032
- [X] T026 [P] [US3] Unit test Red `loading-spinner.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/loading-spinner/`: barra superior fija 2–3 px; color `--ccb-azul-institucional`; MUST NOT spinner Material ni `#29d` — falla hasta T033
- [X] T027 [P] [US3] Unit test Red `notification.service.spec.ts` en `frontend/portal-certificados/src/app/shared/notifications/`: API `info|error|advertencia|exito`; clases `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg`; mensaje sin PII ni correlation id — falla hasta T034

### Implementation for User Story 3

- [X] T028 [P] [US3] Implementar `CcbPageHeader` standalone en `frontend/portal-certificados/src/app/shared/ui/ccb-page-header/ccb-page-header.component.ts|.html|.scss`; Green T021
- [X] T029 [P] [US3] Implementar `CcbStepper` standalone en `frontend/portal-certificados/src/app/shared/ui/ccb-stepper/ccb-stepper.component.ts|.html|.scss`; Green T022
- [X] T030 [P] [US3] Implementar `CcbSelect` standalone en `frontend/portal-certificados/src/app/shared/ui/ccb-select/ccb-select.component.ts|.html|.scss` (MAY envolver Spartan `BrnSelect` headless mapeado a `.dropdown-campo`); Green T023
- [X] T031 [P] [US3] Implementar `CcbResultList` standalone en `frontend/portal-certificados/src/app/shared/ui/ccb-result-list/ccb-result-list.component.ts|.html|.scss`; Green T024
- [X] T032 [P] [US3] Implementar `ErrorMessage` standalone en `frontend/portal-certificados/src/app/shared/ui/error-message/error-message.component.ts|.html|.scss`; Green T025
- [X] T033 [P] [US3] Implementar `LoadingSpinner` standalone en `frontend/portal-certificados/src/app/shared/ui/loading-spinner/loading-spinner.component.ts|.html|.scss`; Green T026
- [X] T034 [US3] Implementar `NotificationService` con signals en `frontend/portal-certificados/src/app/shared/notifications/notification.service.ts` (puede ir en paralelo a US1). Host de toasts CCB en `frontend/portal-certificados/src/app/app.html` **después de T020** (clases `.alert-*-bg`); Green T027. MUST NOT editar `app.html` en paralelo a T018–T020.

**Checkpoint**: Bloques shared instanciables y testeados. US2 puede componer maquetas solo con estos bloques + tokens.

---

## Phase 5: User Story 2 - Recorrer las rutas del canal con esqueleto visual del legado (Priority: P1)

**Goal**: Redirect `''` → `/inicio`; features lazy; hub `/inicio`; maquetas estáticas `/buscar-inscritos` y `/descargas`; stubs con `CcbPageHeader` y título institucional; `/login` stub sin MAUC/OAuth. Guarda MUST NOT declararse en estas rutas.

**Independent Test**: Navegar a `/inicio`, `/buscar-inscritos`, `/descargas` y stubs (`/carrito`, `/liquidacion`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres`, `/login`). Comprobar títulos, presencia/ausencia de stepper, copy legado y que el cuerpo placeholder no rompe el shell. Sin token: todos accesibles (quickstart S3).

### Tests for User Story 2 (TDD — escribir primero) ⚠️

- [X] T035 [P] [US2] Unit test Red `inicio.component.spec.ts` en `frontend/portal-certificados/src/app/features/inicio/`: hub `.item-nav-ser`; destinos Solicitud `/buscar-inscritos`, Descarga `/descargas`, Verificación vía `environment.portalVerificacionUrl`; MUST NOT stepper ni breadcrumb; texto Ley 527 de 1999 — falla hasta T039
- [X] T036 [P] [US2] Unit test Red `busqueda.component.spec.ts` en `frontend/portal-certificados/src/app/features/busqueda/`: `CcbStepper` paso 1; `CcbPageHeader` con título legado; campos estado Matrícula; CTA “Buscar Inscritos” no-op (sin HTTP, sin validación, sin show/hide) — falla hasta T040
- [X] T037 [P] [US2] Unit test Red `descargas.component.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/`: MUST NOT stepper; breadcrumb Solicitudes › Descarga de certificados; `.info-descripcion` 60 días calendario; CTA “Buscar” no-op — falla hasta T041

### Implementation for User Story 2

- [X] T038 [US2] Primero spec Red `app.routes.spec.ts` en `frontend/portal-certificados/src/app/`: `''` redirectTo `/inicio`; sin `canActivate`; existen `/login`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres` (rutas planas). Luego configurar `frontend/portal-certificados/src/app/app.routes.ts`: `''` redirectTo `/inicio`; `loadChildren`/`loadComponent` lazy por feature según `contracts/ui-routes-stubs.md`; ruta `/login`; MUST NOT `canActivate: [authGuard]` en ninguna ruta de TKT-060
- [X] T039 [US2] Implementar feature `inicio` (`inicio.routes.ts`, `inicio.component.ts|.html|.scss`) en `frontend/portal-certificados/src/app/features/inicio/`; Green T035
- [X] T040 [US2] Implementar feature `busqueda` en `frontend/portal-certificados/src/app/features/busqueda/` (ruta `/buscar-inscritos`): maqueta estática con `CcbPageHeader` + `CcbStepper` + `CcbSelect`; copy “Buscar Inscritos”; CTA sin efecto; Green T036
- [X] T041 [US2] Implementar feature `descargas` en `frontend/portal-certificados/src/app/features/descargas/`: maqueta estática sin stepper; Green T037
- [X] T042 [P] [US2] Crear stubs con `CcbPageHeader` y título institucional (cuerpo placeholder) en `frontend/portal-certificados/src/app/features/`: `carrito/` (“Carro de compras”; el recuento vive en el shell vía T060, no se reimplementa aquí), `liquidacion/`, `afiliados/`, `depositos/`, `especiales/`, `costumbres/` + `*.routes.ts` lazy; copy legado (“Atrás”, “Confirmar”, “Continuar”) sin sinónimos de producto; colores solo `var(--ccb-*)`
- [X] T043 [US2] Primero spec Red `login.component.spec.ts` en `frontend/portal-certificados/src/app/features/login/`: `CcbPageHeader` institucional; MUST NOT formulario MAUC ni OAuth depósitos. Luego implementar stub `/login`; destino de guarda en pruebas y de 401

**Checkpoint**: US1 + US3 + US2 — canal navegable con esqueletos. Guarda aún no cableada.

---

## Phase 6: User Story 4 - Sesión, correlación y errores listos para el canal transaccional (Priority: P2)

**Goal**: Guarda e interceptores por **presencia** de valor no nulo y no vacío tras trim en `sessionStorage` (`ccb.certificados.accessToken`); correlation id de **sesión de página**; 401 → `/login`; 503 → toast CCB. Sin Cognito, sin JWT decode, sin `localStorage`.

**Independent Test**: Specs de guarda, auth interceptor, correlation (mismo id en dos requests; no pisa header existente), error interceptor (401/503). Inyectar token en `sessionStorage`. Cero llamadas a Cognito. Stubs siguen públicos (quickstart S5).

### Tests for User Story 4 (TDD — escribir primero) ⚠️

- [X] T044 [P] [US4] Unit test Red `session-token.spec.ts` en `frontend/portal-certificados/src/app/core/auth/`: clave `ccb.certificados.accessToken`; vacío/ausente/whitespace ≡ sin sesión; valor no vacío tras trim ≡ presente; espía solo `sessionStorage` (MUST NOT `localStorage`) — falla hasta T049
- [X] T045 [P] [US4] Unit test Red `auth.guard.spec.ts` en `frontend/portal-certificados/src/app/core/auth/`: sin token (ausente/vacío/whitespace) → `UrlTree` `/login`; valor no vacío tras trim → `true`; MUST NOT Cognito ni decode JWT — falla hasta T050
- [X] T046 [P] [US4] Unit test Red `auth.interceptor.spec.ts` en `frontend/portal-certificados/src/app/core/auth/`: sin token → sin `Authorization`; con token → `Authorization: Bearer {token}` — falla hasta T051
- [X] T047 [P] [US4] Unit test Red `correlation-id.service.spec.ts` + `correlation-id.interceptor.spec.ts` en `frontend/portal-certificados/src/app/core/http/`: un UUID al construir el servicio; dos peticiones reutilizan el mismo id; si el request ya trae `X-Correlation-Id` se conserva; MUST NOT generar id por petición (distinto a `007`) — falla hasta T052
- [X] T048 [P] [US4] Unit test Red `error.interceptor.spec.ts` en `frontend/portal-certificados/src/app/core/http/`: 401 → `Router.navigate` `/login`; 503 → `NotificationService.error` con `.alert-error-bg` y mensaje “El servicio no está disponible en este momento. Intente más tarde.”; sin stack ni correlation id en UI — falla hasta T053

### Implementation for User Story 4

- [X] T049 [P] [US4] Implementar helpers en `frontend/portal-certificados/src/app/core/auth/session-token.ts` (constante de clave + `haySesion` / `leerToken`); Green T044
- [X] T050 [US4] Implementar `authGuard` funcional en `frontend/portal-certificados/src/app/core/auth/auth.guard.ts`; exportar para TKT-063/064; Green T045
- [X] T051 [US4] Implementar `authInterceptor` funcional en `frontend/portal-certificados/src/app/core/auth/auth.interceptor.ts`; Green T046
- [X] T052 [US4] Implementar `CorrelationIdService` (`providedIn: 'root'`, UUID al construirse) en `frontend/portal-certificados/src/app/core/http/correlation-id.service.ts` e interceptor en `correlation-id.interceptor.ts`; Green T047
- [X] T053 [US4] Implementar `errorInterceptor` funcional en `frontend/portal-certificados/src/app/core/http/error.interceptor.ts`; Green T048
- [X] T054 [US4] Reemplazar en `frontend/portal-certificados/src/app/app.config.ts` el `provideHttpClient()` de T015 por `provideHttpClient(withInterceptors([correlationIdInterceptor, authInterceptor, errorInterceptor]))` (orden: correlación → auth → error); MUST NOT registrar un segundo `provideHttpClient`; verificar que `app.routes.ts` sigue **sin** `canActivate`; specs no escriben tokens en `localStorage`

**Checkpoint**: Transversales HTTP/sesión testeados y exportados. Features posteriores no reinventan auth ni errores.

---

## Phase 7: User Story 5 - Carrito base con tope de 100 unidades (Priority: P2)

**Goal**: `CarritoStore` con signals nativos (memoria de aplicación): agregar actualiza `unidades` (`total` = suma de `valor`, 0 si se omite); quitar actualiza lista; intento ≥ 101 unidades rechaza sin mutar; se vacía al recargar. `CarritoIndicator` en el shell con copy legado TOTAL / ver detalle (no FAB).

**Independent Test**: Specs del store (SC-005) + indicador; navegar entre stubs sin recargar conserva estado; recargar vacía. MUST NOT persistir en `sessionStorage`/`localStorage`. Sin recálculo de subtotal por línea (TKT-062) (quickstart S6).

### Tests for User Story 5 (TDD — escribir primero) ⚠️

- [X] T055 [P] [US5] Unit test Red `carrito.store.spec.ts` en `frontend/portal-certificados/src/app/shared/carrito/`: `agregar` actualiza `unidades`; `total` = suma de `valor` (0 si se omite); `quitar` actualiza lista; alta que dejaría ≥ 101 → rechazo (`rechazadoPorTope`), `items` intactos, `unidades ≤ 100`; MUST NOT `BehaviorSubject`; MUST NOT persistir — falla hasta T058
- [X] T056 [P] [US5] Unit test Red `carrito-indicator.component.spec.ts` en `frontend/portal-certificados/src/app/shared/ui/carrito-indicator/`: recuento desde store; copy TOTAL / ver detalle; MUST NOT FAB ni badge Material; la barra/heading del indicador usa `--ccb-azul-institucional` (MUST NOT `#337ab7`) — falla hasta T059

### Implementation for User Story 5

- [X] T057 [P] [US5] Crear modelo `ItemCarrito` en `frontend/portal-certificados/src/app/shared/carrito/item-carrito.model.ts` (`id`, `descripcion`, `cantidad` ≥ 1, `valor` opcional) según `data-model.md`
- [X] T058 [US5] Implementar `CarritoStore` (`providedIn: 'root'`, `signal`/`computed`, operaciones `agregar`/`quitar`) en `frontend/portal-certificados/src/app/shared/carrito/carrito.store.ts`; Green T055
- [X] T059 [US5] Implementar `CarritoIndicator` standalone en `frontend/portal-certificados/src/app/shared/ui/carrito-indicator/carrito-indicator.component.ts|.html|.scss`; Green T056
- [X] T060 [US5] Insertar `CarritoIndicator` en el shell `frontend/portal-certificados/src/app/app.html` (todas las rutas; MUST NOT montarlo solo en el stub `/carrito`); copy TOTAL / ver detalle; verificar que el estado sobrevive navegación entre rutas sin reload

**Checkpoint**: Invariante de 100 unidades protegida por tests. TKT-062 puede extender cantidad/subtotal/persistencia.

---

## Phase 8: User Story 6 - Andamiaje de features, calidad y no funcionales (Priority: P3)

**Goal**: Confirmar lazy loading de las 9 features, HttpClient solo en servicios, Signals para estado, proxy, TDD ya aplicado, build prod limpio, WCAG 2.1 AA, navegadores RNF-31, Spartan brain headless + Tailwind a tokens.

**Independent Test**: Compilar producción sin errores ni warnings; DevTools Network: chunks de feature solo al navegar; `npm test` verde; smoke a11y y Chrome/Edge/Firefox/Safari (quickstart S4, S7, S8).

- [X] T061 [US6] Verificar SC-010: cada feature en `frontend/portal-certificados/src/app/app.routes.ts` (incl. `login`) usa `loadComponent`/`loadChildren`; al cargar `/inicio` no se descargan chunks de `busqueda`/`descargas`/`login`/resto (inspección de build o Network)
- [X] T062 [P] [US6] Auditar `frontend/portal-certificados/src/app/`: HttpClient solo en servicios (`core/` o `*.service.ts`); MUST NOT inyección en componentes; estado compartido solo con Signals (MUST NOT `BehaviorSubject`/`EventEmitter`)
- [X] T063 [US6] Ejecutar `npx ng build --configuration production` en `frontend/portal-certificados` y corregir hasta **cero** errores y warnings (SC-009 / FR-036)
- [X] T064 [US6] Ajustar a11y WCAG 2.1 AA en `frontend/portal-certificados/src/app/app.html` / `app.ts` y bloques `frontend/portal-certificados/src/app/shared/ui/`: contraste tokens CCB, foco visible, teclado, `aria-expanded` del menú, overlay devuelve foco, iconos decorativos `aria-hidden="true"`, errores `role="alert"` / `aria-live` (RNF-33 / FR-037)
- [X] T065 [P] [US6] Smoke RNF-31 sobre `frontend/portal-certificados/src/app/app.html` y features `inicio/`, `busqueda/`, `descargas/`: Chrome, Edge y Firefox obligatorios en el entorno de desarrollo (escritorio y viewport estrecho). Safari MAY en dispositivo Apple, CI WebKit o evidencia equivalente; no bloquea T065 en Windows. “Servicio Virtual” MAY ocultarse bajo umbral de la guía
- [X] T066 [US6] Confirmar stack de tema: `@spartan-ng/brain` en `frontend/portal-certificados/package.json` y `CcbSelect` sobre `BrnSelect`; MUST NOT `providePrimeNG` ni `primeng` ni `@spartan-ng/helm`; `@theme` → `--ccb-*` en `frontend/portal-certificados/src/styles.scss`; grep de `frontend/portal-certificados/` sin `bootstrap.css`, `@angular/material`, Aura/Lara/Nora, Inter/Roboto como fuente principal; hex de color solo en `frontend/portal-certificados/src/styles/ccb/_tokens.scss` (no en componentes de feature)
- [X] T067 [P] [US6] Cubrir SC-013: spec o stub de prueba con `DatePipe`/`CurrencyPipe` y locale `es-CO` (fechas `dd/MM/yyyy`, moneda `$` sin decimales) en `frontend/portal-certificados/src/app/` (p. ej. extensión de `app.spec.ts` o util de formato). MAY ejecutarse en paralelo a US1 (solo requiere T015)

**Checkpoint**: Andamiaje gobernado para TKT-061…066. Calidad y NFR del ticket cubiertos.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Validación quickstart, checklist visual §12, licencia tipográfica y barrido de restricciones.

- [X] T068 Ejecutar validación `specs/009-portal-certificados/quickstart.md` (S1–S8) y anotar resultado (API `:8081` opcional; stubs no la llaman)
- [X] T069 [P] Recorrer checklist visual §12 de `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` al 100 % (shell, bloques, tema, stubs `/inicio`, `/buscar-inscritos`, `/descargas`) y corregir gaps en SCSS/componentes sin inventar paleta
- [X] T070 [P] Documentar en `frontend/portal-certificados/public/assets/brand/SOURCE.md` el gate FR-040 (confirmar con CCB licencia TradeGothicLTPro para `certificados.ccb.org.co` antes de producción; fallback Helvetica/Arial ya en tokens)
- [X] T071 Correr `npm test` en `frontend/portal-certificados` en verde; corregir regresiones de specs US1–US6
- [X] T072 [P] Barrer `frontend/portal-certificados/src/`: MUST NOT Cognito SDK, MAUC SSO, OAuth depósitos, `@ngrx/signals`, tokens en `localStorage`, secrets en `application`/environments en texto de credenciales; CORS es responsabilidad de los APIs (`*.ccb.org.co`) (FR-039); el SPA MUST NOT añadir headers CORS ni origen `*`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup — **BLOQUEA** todas las user stories
- **User Story 1 (Phase 3)**: Tras Foundational — 🎯 MVP (shell visible)
- **User Story 3 (Phase 4)**: Tras Foundational; **antes de US2** porque las maquetas/stubs consumen bloques shared (ambos P1)
- **User Story 2 (Phase 5)**: Tras US1 (shell) + US3 (`CcbPageHeader` / `CcbStepper` / `CcbSelect`)
- **User Story 4 (Phase 6)**: Tras US3 (`NotificationService`) + US2 (`/login` stub)
- **User Story 5 (Phase 7)**: Tras Foundational; `CarritoIndicator` puede ir en paralelo a US2/US4 tras US3 (no requiere rutas)
- **User Story 6 (Phase 8)**: Tras las stories de UI (mínimo US1+US2+US3); confirma lazy/build/a11y
- **Polish (Phase 9)**: Tras las stories deseadas (mínimo US1–US5 para SC-001…008)

### User Story Dependencies

- **US1 (P1)**: Sin dependencia de otras stories — MVP
- **US3 (P1)**: T021–T033 independientes de US1. T034 (host de toasts en `app.html`) MUST esperar T020.
- **US2 (P1)**: Depende de US1 + US3 en runtime
- **US4 (P2)**: Depende de US2 (`/login`) + US3 (toasts); guarda **no** se cablea a stubs
- **US5 (P2)**: Independiente de US2/US4; `CarritoIndicator` es el 8.º bloque de US3 diferido a esta story
- **US6 (P3)**: Transversal; no aporta marca al ciudadano por sí solo

### Within Each User Story

- Tests Red primero → implementación Green → refactor
- Modelos → servicios/store → componentes → rutas
- Story completa y testeable en su checkpoint antes de subir de prioridad (salvo paralelismo indicado)

### Parallel Opportunities

- Setup: T002 ∥ T004
- Foundational: T007 ∥ T008 ∥ T009 ∥ T010; T013 ∥ T014
- US1: T016 ∥ T017
- US3: T021–T027 en paralelo; luego T028–T033 en paralelo; T034 host en `app.html` solo tras T020
- US2: T035 ∥ T036 ∥ T037; T042 ∥ resto de maquetas si las rutas ya existen
- US4: T044–T048 en paralelo; T049 ∥ inicio de T050
- US5: T055 ∥ T056 ∥ T057
- Tras US3: Dev A US2, Dev B US5, Dev C puede preparar specs US4
- Polish: T069 ∥ T070 ∥ T072

---

## Parallel Example: User Story 1

```bash
# Tests Red:
Task: "app.spec.ts — shell CCB, menú, anti-placeholder"

# Implementación:
Task: "index.html lang/title/favicon"
Task: "app.html/app.ts shell + overlay/Escape + ítems de menú"
```

---

## Parallel Example: User Story 3

```bash
# Tests Red en paralelo:
Task: "ccb-page-header.component.spec.ts"
Task: "ccb-stepper.component.spec.ts"
Task: "ccb-select.component.spec.ts"
Task: "ccb-result-list.component.spec.ts"
Task: "error-message.component.spec.ts"
Task: "loading-spinner.component.spec.ts"
Task: "notification.service.spec.ts"

# Luego Green por archivo:
Task: "Implementar cada bloque en shared/ui/* y NotificationService + host"
```

---

## Parallel Example: User Story 4

```bash
# Tests Red en paralelo:
Task: "session-token.spec.ts"
Task: "auth.guard.spec.ts"
Task: "auth.interceptor.spec.ts"
Task: "correlation-id.service.spec.ts + interceptor.spec.ts"
Task: "error.interceptor.spec.ts"

# Luego Green + wiring:
Task: "session-token.ts + guard + 3 interceptores + app.config withInterceptors"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup
2. Completar Phase 2: Foundational (CRITICAL)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: Independent Test US1 / quickstart S1–S2
5. Demo interna de marca si aplica

### Incremental Delivery

1. Setup + Foundational → tema, proxy, Spartan brain, locale
2. US1 → MVP shell CCB (valor visible de marca)
3. US3 → bloques shared (contrato interno del equipo)
4. US2 → rutas y maquetas navegables
5. US4 → guarda/interceptores (sin cablear guarda)
6. US5 → carrito base tope 100
7. US6 + Polish → build prod, a11y, checklist §12, quickstart

### Parallel Team Strategy

1. Equipo cierra Setup + Foundational junto
2. Dev A: US1 (shell)
3. Dev B: US3 (bloques) en paralelo a US1 (archivos distintos)
4. Tras US3: Dev A US2 (rutas/maquetas); Dev B US5 (store+indicator); Dev C US4 (guarda/HTTP)
5. US6 + Polish cuando las stories P1/P2 estabilicen

---

## Notes

- [P] = archivos distintos, sin depender de tareas incompletas
- TDD: ninguna guarda, interceptor, store o bloque shared sin prueba previa en rojo (FR-035)
- Copiar marca desde `portal-verificacion`; MUST NOT extraer paquete npm (FR-009)
- Guarda exportada y testeada; MUST NOT `canActivate` en stubs de TKT-060 (FR-029)
- Correlation id = sesión de página, no por request (FR-031 / research R4)
- `CarritoStore` = signals nativos, solo memoria (research R7)
- Fuera de alcance: TKT-061…066 (búsqueda real, liquidación, MAUC, depósitos, especiales, PDFs)
- Commit convencional por tarea o grupo lógico (`feat:`, `test:`, `fix:`)
- Detenerse en cualquier checkpoint para validar la story de forma independiente
