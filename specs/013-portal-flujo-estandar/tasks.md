---
description: "Task list for feature implementation"
---

# Tasks: Portal Certificados — Flujo Estándar (Búsqueda, Carrito, Liquidación y Pago)

**Input**: Design documents from `specs/013-portal-flujo-estandar/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-039 + plan Technical Context). Ciclo Red → Green → Refactor. Spec `.spec.ts` **antes** de validación, servicios HTTP, almacén de carrito ampliado, store de inscrito y cada pantalla. Tras el verde: extraer operador anti-duplicado 500 ms y directiva anti-doble-clic. Sustituir las maquetas TKT-060 de `/buscar-inscritos`, `/carrito` y `/liquidacion`; MUST NOT crear otra ruta. MUST NOT modificar microservicios Java (`solicitudes-*`, `descargas-*`) ni `portal-verificacion`. MUST NOT Cognito SDK, MAUC, OAuth depósitos, `@ngrx/signals`, Angular Material, helm, `proxy.conf.js` ni `features/descargas/`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1…US7)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- App: `frontend/portal-certificados/`
- Búsqueda: `frontend/portal-certificados/src/app/features/busqueda/`
- Carrito: `frontend/portal-certificados/src/app/features/carrito/`
- Liquidación: `frontend/portal-certificados/src/app/features/liquidacion/`
- Core: `frontend/portal-certificados/src/app/core/`
- Shared: `frontend/portal-certificados/src/app/shared/`
- Proxy: `frontend/portal-certificados/proxy.conf.js` (**SIN CAMBIO** — 010 ya parte 8082/8081)
- Rutas: `frontend/portal-certificados/src/app/app.routes.ts` (se mantienen; MUST NOT `authGuard`)
- Contratos: `specs/013-portal-flujo-estandar/contracts/`
- Guía visual: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.2 / §6.4 / §6.5 / checklist §12

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Modelos de vista del cliente sobre el scaffold TKT-060. Sin `ng new`, sin dependencias npm nuevas, sin tocar proxy ni rutas.

- [X] T001 Crear modelos de búsqueda en `frontend/portal-certificados/src/app/features/busqueda/inscrito.models.ts` (`CriterioBusqueda` con `opcionId` / `tipoDocumento` / `valor` / `digitoVerificacion` / `page` / `size=20`, `Inscrito` con `matricula` / `razonSocial` / `organizacionJuridica` ← `tipoMatricula` / `numeroProponente` / `estadoMatricula` / `estadoProponente` / `esAfiliado` / `nit`, `PaginaInscritos` con `filas` / `page` / `size` / `totalElements` nullable / `mensaje`) alineados a `specs/013-portal-flujo-estandar/data-model.md`; MUST NOT pad-8 ni pad-15
- [X] T002 [P] Ampliar `ItemCarrito` en `frontend/portal-certificados/src/app/shared/carrito/item-carrito.model.ts` (`tipoCertificadoId`, `precioUnitario`, `matricula`, `razonSocial?`; conservar `id` / `descripcion` / `cantidad`) y crear `TipoCertificadoCatalogo` (`id` / `nombre` / `descripcion` / `precioUnitario`) en `frontend/portal-certificados/src/app/features/carrito/catalogo.models.ts`; MUST NOT campo de descuento ni badge gratuito
- [X] T003 [P] Crear modelos de liquidación en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.models.ts` (`SolicitanteFormulario` con correo obligatorio y opcionales, `LineaLiquidacion` `{ tipoCertificadoId, cantidad, descripcion }` **sin** matrícula, `PayloadLiquidacion` con `matricula` + `esAfiliado?` del inscrito **actual**, `ResultadoLiquidacion` con `solicitudId` / `numeroOrden` / `total` / `fechaLimitePago?` / `urlPasarela?` / `confirmacionInmediata` / `unidadesCubiertas?` / `unidadesConCosto?`) según `specs/013-portal-flujo-estandar/data-model.md` y `contracts/client-api-flujo-estandar.md`

**Checkpoint**: Modelos de cliente existen; `proxy.conf.js` y `app.routes.ts` intactos; cero deps nuevas.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Validación pura de criterio, catálogo `opcionesBusqueda`, store de inscrito y carrito ampliado. **Bloquea** todas las user stories.

**⚠️ CRITICAL**: No iniciar US1–US7 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

> **NOTE: Write these tests FIRST; ensure they FAIL before implementation**

- [X] T004 [P] Unit test Red `validacion-criterio.spec.ts` en `frontend/portal-certificados/src/app/features/busqueda/validacion-criterio.spec.ts`: criterio vacío / solo espacios inválido; Identificación + NIT (`tipoDocumento === "2"`) con letras o longitud > 15 → mensaje exacto CA-01.5; matrícula (`opcionId === "1"`) no numérica inválida; DV NIT ausente / más de un carácter / no `^[0-9]$` inválido; MUST NOT checksum; MUST NOT concatenar DV al valor; `opcionId` vacío / “Seleccione” inválido — falla hasta T008
- [X] T005 [P] Unit test Red en `frontend/portal-certificados/src/app/core/catalogos/catalogos.service.spec.ts`: `listarOpcionesBusqueda()` → `GET {apiBaseUrl}/api/v1/catalogos/opcionesBusqueda`; 200 → `{ id, etiqueta }[]`; fallo → error y **cero** lista inventada; MUST NOT pedir `opcionesBusquedaEspecial` / `municipios` / `sedes` / `formasPago`; el spec existente de `listarTiposDocumento()` (no pide `opcionesBusqueda`) MUST seguir verde — falla hasta T009
- [X] T006 [P] Unit test Red `contexto-inscrito.store.spec.ts` en `frontend/portal-certificados/src/app/shared/inscrito/contexto-inscrito.store.spec.ts`: `seleccionar` sustituye matrícula / `esAfiliado` / `estadoProponente` / `razonSocial`; `limpiar` deja el contexto vacío; MUST NOT vaciar `CarritoStore`; MUST NOT escribir `localStorage` / `sessionStorage` — falla hasta T010
- [X] T007 [P] Unit test Red en `frontend/portal-certificados/src/app/shared/carrito/carrito.store.spec.ts`: `agregar` con `tipoCertificadoId` + misma `matricula` incrementa cantidad (no duplica fila); distinta `matricula` → línea nueva aunque el tipo coincida; `actualizarCantidad` (`+` / `−`) recalcula `subtotal` / `total` = Σ `cantidad * precioUnitario`; quitar si cantidad llega a 0; intento que dejaría ≥ 101 → `false` + `rechazadoPorTope` **sin** mutar `items` ni `unidades` (el copy CA-03.2 es de T023, no del store); `unidades` = suma de **todas** las líneas; MUST NOT `BehaviorSubject` ni persistir; actualizar el spec TKT-060 que usaba `item.valor` para usar `precioUnitario` — falla hasta T011

### Implementation foundational

- [X] T008 Implementar funciones puras en `frontend/portal-certificados/src/app/features/busqueda/validacion-criterio.ts` (`criterioValido`, mapeo `opcionId` → query `matricula`|`nit`|`razonSocial`|`palabraClave`|`numeroProponente`, mensaje CA-01.5); Green T004; MUST NOT pad; MUST NOT enviar `digitoVerificacion`
- [X] T009 Añadir `listarOpcionesBusqueda()` a `CatalogosService` en `frontend/portal-certificados/src/app/core/catalogos/catalogos.service.ts` (desenvuelve `ApiResponse`; HttpClient **solo** aquí); reutilizar `listarTiposDocumento()` de 010; Green T005
- [X] T010 Implementar `ContextoInscritoStore` (`providedIn: 'root'`, `signal` / `computed`) en `frontend/portal-certificados/src/app/shared/inscrito/contexto-inscrito.store.ts`; Green T006; MUST NOT HttpClient
- [X] T011 Ampliar `CarritoStore` en `frontend/portal-certificados/src/app/shared/carrito/carrito.store.ts`: `agregar` / `actualizarCantidad` / `quitar`; `total` = Σ `cantidad * precioUnitario` (retirar `valor`); tope 100 sobre la suma de todas las líneas; Green T007; el `CarritoIndicator` del shell sigue leyendo `unidades`

**Checkpoint**: Validación, catálogo de opciones, contexto de inscrito y carrito mixto listos. User stories pueden empezar.

---

## Phase 3: User Story 1 - Buscar un inscrito en el registro mercantil (Priority: P1) 🎯 MVP

**Goal**: Completar `/buscar-inscritos` con catálogos institucionales, formulario condicional (NIT + DV), búsqueda solo con CTA contra `GET /api/v1/inscritos` (`size` 20) y lista paginada del legado. Sustituye la maqueta TKT-060.

**Independent Test**: Cargar `/buscar-inscritos`, elegir cada opción, pulsar “Buscar Inscritos” y ver lista o CA-01.2. Criterio inválido → error de campo y **cero** HTTP. Cambio de página sin reingresar criterio. Escribir no dispara consulta. Quickstart S1.

### Tests for User Story 1 (TDD — escribir primero) ⚠️

- [X] T012 [P] [US1] Unit test Red `inscritos.service.spec.ts` en `frontend/portal-certificados/src/app/features/busqueda/inscritos.service.spec.ts`: `buscar(criterio, page, size=20)` → `GET /api/v1/inscritos` con **un** query (`matricula`|`nit`|`razonSocial`|`palabraClave`|`numeroProponente`) + `page` + `size=20`; 200 mapea `data.content` + `totalElements` + `mensaje`; 200 vacío conserva `mensaje` CA-01.2; NIT inválido **antes** de HTTP (cero `expectOne`); 503 se propaga; MUST NOT pad ni enviar DV; MUST NOT `listarCertificados` en este spec (US2) — falla hasta T014
- [X] T013 [US1] Unit test Red en `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.spec.ts`: **sustituir** el caso “CTA Buscar Inscritos no-op / sin lista”; carga `CcbSelect` de opciones = `opcionesBusqueda` (placeholder “Seleccione”, MUST NOT lista hardcodeada de la maqueta); Identificación → `tiposDocumento`; tipo NIT (`id === "2"`) → DV + párrafo exacto de personas jurídicas; criterio inválido → tooltip / error de campo y **cero** HTTP a `/api/v1/inscritos`; búsqueda válida → `CcbResultList` con columnas del legado, N = `totalElements` (p. ej. 23 ≠ 20) o `filas.length` si el total no viene, filas `href` `/carrito?matricula=` (+ `proponente` si aplica); 200 vacío → copy CA-01.2 exacto **sin** toast técnico; paginación Anterior/Siguiente reutiliza el último criterio **exitoso**; CTA disabled en vuelo; escribir en el input MUST NOT consultar; segundo click del CTA con el mismo `razonSocial`/`palabraClave` no duplica in-flight (espaciado ≥ 500 ms inline; extraer operador en T045); HttpClient ausente del componente — falla hasta T015–T016

### Implementation for User Story 1

- [X] T014 [US1] Implementar `InscritosService` (`providedIn: 'root'`) en `frontend/portal-certificados/src/app/features/busqueda/inscritos.service.ts`: `buscar` desenvuelve `ApiResponse` → `PaginaInscritos`; `size` fijo 20; Green T012; `listarCertificados` MAY quedar sin implementar hasta T020
- [X] T015 [US1] Sustituir la maqueta en `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.ts|.html|.scss` por formulario reactivo (`ReactiveFormsModule`) + `CcbSelect` CVA (opciones = catálogo mapeado `id` → `valor`); campos condicionales según `contracts/ui-buscar-inscritos.md`; CTA “Buscar Inscritos” disabled mientras `consultando()`; al init `GET opcionesBusqueda` + `GET tiposDocumento`; estado con `signal` / `computed`; MUST NOT `valueChanges` / `debounceTime` sobre el input; MUST NOT `authGuard`; MUST NOT leer criterio del JWT
- [X] T016 [US1] Implementar hijo `ResultadosBusquedaComponent` (NO ruta) en `frontend/portal-certificados/src/app/features/busqueda/resultados-busqueda.component.ts|.html` y cablearlo en `busqueda.component.ts|.html`: `CcbResultList` (`totalResultados=totalElements` si viene), columnas nombre / organización jurídica / Nº proponente / estado matrícula / estado proponente, hover `--ccb-lista-hover`, paginación Anterior/Siguiente (`.btn`, `page` 0-based, Anterior disabled en 0); `LoadingSpinner` en vuelo; Green T013; MUST NOT numerador de páginas ni tabla Bootstrap/Material

**Checkpoint**: MVP US1 — `/buscar-inscritos` consulta el registro real. Catálogo y carrito aún no son el foco.

---

## Phase 4: User Story 2 - Ver el catálogo de certificados de la matrícula elegida (Priority: P1)

**Goal**: En `/carrito`, resolver el inscrito (memoria o `GET /inscritos?matricula=`) **antes** de cargar `GET /inscritos/{matricula}/certificados`, pintar tipos con precio `$` y “Agregar al carrito” (línea conserva matrícula de origen). FR-047 si no hay query ni memoria.

**Independent Test**: Elegir inscrito con tipos → lista + agregar. Catálogo 200 vacío → CA-02.4 + “Nueva Busqueda” a `/buscar-inscritos` (carrito intacto). `/carrito?matricula=` sin memoria → resuelve inscrito luego catálogo. Sin query ni memoria → orientar a buscar; cero HTTP de catálogo. Quickstart S2.

### Tests for User Story 2 (TDD — escribir primero) ⚠️

- [X] T017 [P] [US2] Unit test Red en `frontend/portal-certificados/src/app/features/busqueda/inscritos.service.spec.ts`: `listarCertificados(matricula)` → `GET /api/v1/inscritos/{matricula}/certificados`; 200 desenvuelve `data.tipos` → `TipoCertificadoCatalogo[]`; 200 `tipos` vacío conserva `mensaje` CA-02.4; 503 se propaga; MUST NOT filtrar IDs ni inventar precios; MUST NOT pad de matrícula — falla hasta T020
- [X] T018 [P] [US2] Unit test Red `catalogo-certificados.component.spec.ts` en `frontend/portal-certificados/src/app/features/carrito/catalogo-certificados.component.spec.ts`: cada tipo muestra nombre, descripción, precio `$` sin decimales (`es-CO`) y CTA “Agregar al carrito”; al pulsar llama `CarritoStore.agregar` con `tipoCertificadoId`, nombre, `precioUnitario` y `matricula`/`razonSocial` del `ContextoInscritoStore` **entonces** actual; lista vacía → CA-02.4 + “Nueva Busqueda”; MUST NOT badges gratuitos ni exclusiones RN-09/RN-10; HttpClient ausente — falla hasta T021
- [X] T019 [US2] Unit test Red `carrito.component.spec.ts` en `frontend/portal-certificados/src/app/features/carrito/carrito.component.spec.ts`: stepper paso 2 + `CcbPageHeader` delta “Búsqueda empresa” / título “Carro de compras”; misma `matricula` en memoria → **cero** GET inscritos y sí GET catálogo; `?matricula=` distinta o sin memoria → GET `/inscritos?matricula=` (`page` 0) **luego** catálogo; 200 vacío de resolución → CA-01.2 y orientar a buscar (cero catálogo); sin query y sin memoria → FR-047 orientar a buscar (cero HTTP catálogo); 503 de registro → toast interceptor (cero catálogo); elegir otro inscrito sustituye contexto y recarga catálogo **sin** vaciar `CarritoStore` — falla hasta T022

### Implementation for User Story 2

- [X] T020 [US2] Implementar `InscritosService.listarCertificados` en `frontend/portal-certificados/src/app/features/busqueda/inscritos.service.ts`; Green T017
- [X] T021 [US2] Implementar hijo `CatalogoCertificadosComponent` (NO ruta) en `frontend/portal-certificados/src/app/features/carrito/catalogo-certificados.component.ts|.html|.scss`; Green T018; MUST NOT HttpClient
- [X] T022 [US2] Completar `CarritoComponent` en `frontend/portal-certificados/src/app/features/carrito/carrito.component.ts|.html|.scss`: `CcbStepper` `pasoActual=2`, aviso de tope 100 en `.info-descripcion`, orquestar resolución FR-012 / FR-047 + `LoadingSpinner` + cablear `CatalogoCertificadosComponent`; Green T019; MUST NOT ruta `/catalogo`; MUST NOT persistir inscrito

**Checkpoint**: US1 + US2 — inscrito elegido muestra catálogo real. Ajuste de cantidades y “Confirmar” aún no son el foco.

---

## Phase 5: User Story 3 - Armar un carrito de hasta 100 unidades (Priority: P1)

**Goal**: Completar el carro de compras en la misma `/carrito`: líneas con matrícula de origen, `+` / `−`, quitar, heading TOTAL institucional, “Confirmar” a `/liquidacion`, “Adicionar otros certificados” / “Nueva Busqueda” a `/buscar-inscritos` con carrito intacto.

**Independent Test**: Agregar, `+` / `−`, quitar, subtotal. Unidad 101 → CA-03.2 y carrito en 100. Vacío → Confirmar disabled. Otro inscrito conserva líneas. Recarga vacía el carrito. Quickstart S3.

### Tests for User Story 3 (TDD — escribir primero) ⚠️

- [X] T023 [US3] Unit test Red en `frontend/portal-certificados/src/app/features/carrito/carrito.component.spec.ts`: cada línea muestra nombre, cantidad, `+` / `−`, quitar, subtotal `$` y matrícula de origen (razón social si está); heading colapsable “TOTAL: $X” + “Ver detalle” + recuento + chevron con fondo `--ccb-azul-institucional` y texto blanco; Confirmar (`.btn` en `.center`) disabled si `unidades === 0` y navega a `/liquidacion` si ≥ 1; “Adicionar otros certificados” visible si `unidades ≥ 1` y navega a `/buscar-inscritos` sin vaciar el store; “Nueva Busqueda” (catálogo vacío) mismo destino y carrito intacto; intento 101 muestra CA-03.2 y no muta por encima de 100; MUST NOT descuentos ni persistir — falla hasta T024–T025

### Implementation for User Story 3

- [X] T024 [US3] Renderizar líneas + heading TOTAL + `+` / `−` / quitar en `frontend/portal-certificados/src/app/features/carrito/carrito.component.ts|.html|.scss` usando `CarritoStore`; montos `$` sin decimales (`es-CO`); MUST NOT azul genérico de kit
- [X] T025 [US3] Cablear CTAs en `frontend/portal-certificados/src/app/features/carrito/carrito.component.ts|.html`: “Confirmar” → `/liquidacion`; “Adicionar otros certificados” y “Nueva Busqueda” → `/buscar-inscritos` (carrito intacto); Green T023; MUST NOT inventar ruta

**Checkpoint**: US1–US3 — flujo búsqueda → catálogo → carrito usable. Liquidación aún no es el foco.

---

## Phase 6: User Story 4 - Diligenciar datos del solicitante y liquidar (Priority: P1)

**Goal**: Completar `/liquidacion` (paso 3) con formulario reactivo (correo obligatorio), `POST /api/v1/liquidaciones` (matrícula + `esAfiliado` del inscrito **actual**, líneas **sin** matrícula) y conservación de orden/total/fecha tal cual el 201. FR-047 si no hay inscrito en memoria.

**Independent Test**: Correo inválido → Liquidar disabled y **cero** POST. Formulario válido → 201 conserva `solicitudId` / `numeroOrden` / `total` / `fechaLimitePago` (no calcular 31-dic). 422 → CA-03.2 sin perder datos. Botón disabled en vuelo. Segundo Liquidar post-éxito = orden nueva. Quickstart S4 pasos 1–2, 6–7.

### Tests for User Story 4 (TDD — escribir primero) ⚠️

- [X] T026 [P] [US4] Unit test Red `liquidacion.service.spec.ts` en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.service.spec.ts`: `liquidar(payload)` → `POST /api/v1/liquidaciones`; 201 mapea `ResultadoLiquidacion`; body usa `matricula` + `esAfiliado` del payload (omitir o `false` si no hay dato), `solicitante.tipoDocumento` numérico, `lineas[]` **sin** matrícula; 422 tope se propaga; MUST NOT construir `urlPasarela`; MUST NOT cachear el 201; MUST NOT `obtenerPagoUrl` en este spec (US5) — falla hasta T029
- [X] T027 [P] [US4] Unit test Red `datos-solicitante.component.spec.ts` en `frontend/portal-certificados/src/app/features/liquidacion/datos-solicitante.component.spec.ts`: campos y ayudas según `contracts/ui-liquidacion.md`; `CcbSelect` tipos = `tiposDocumento`; correo ausente/inválido → error de campo y emite formulario inválido; checkbox de términos + enlace subrayado al PDF `https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf`; labels encima; requeridos con marca institucional; HttpClient ausente — falla hasta T030
- [X] T028 [US4] Unit test Red `liquidacion.component.spec.ts` en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.spec.ts`: stepper paso 3; sin inscrito en memoria → FR-047 orientar a buscar y **cero** POST; correo inválido o carrito vacío → “Liquidar” disabled y cero POST (CA-03.4); POST válido envía matrícula/`esAfiliado` del `ContextoInscritoStore` **actual** y líneas sin matrícula (carrito mixto igual); Liquidar disabled en vuelo (CA-03.5); 201 con `fechaLimitePago` → se muestra `dd/MM/yyyy` (`DatePipe` `es-CO`); 201 sin fecha → **cero** “31/12” inventado (FR-042); 422 → CA-03.2 y conserva formulario/carrito; 400 → error de campo y conserva datos; 502 → aviso amigable y permite reintentar (CA-03.3); segundo Liquidar **después** de un 201 dispara otro POST (orden nueva); MUST NOT timeout de cliente más agresivo que el del servicio; HttpClient ausente del componente — falla hasta T031

### Implementation for User Story 4

- [X] T029 [US4] Implementar `LiquidacionService` (`providedIn: 'root'`) en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.service.ts`: `liquidar` desenvuelve `ApiResponse` del 201; Green T026; `obtenerPagoUrl` MAY quedar sin implementar hasta T035
- [X] T030 [US4] Implementar hijo `DatosSolicitanteComponent` (NO ruta) en `frontend/portal-certificados/src/app/features/liquidacion/datos-solicitante.component.ts|.html|.scss` (`ReactiveFormsModule`); el hijo inyecta `CatalogosService` y al init llama `listarTiposDocumento()` (HttpClient permanece **solo** en `CatalogosService`; MUST NOT HttpClient en el hijo ni en `LiquidacionComponent`); Green T027
- [X] T031 [US4] Completar `LiquidacionComponent` en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.ts|.html|.scss`: `CcbStepper` `pasoActual=3`, `CcbPageHeader` título “Datos del solicitante”, Atrás → `/carrito`, orquestar FR-047 + `LoadingSpinner` + CTA “Liquidar” (`.center`; MUST NOT un segundo botón “Continuar”) + conservar resultado 201 en memoria de componente (`solicitudId` MUST NOT `sessionStorage` / `localStorage`) y mostrar `fechaLimitePago` con `DatePipe` `dd/MM/yyyy` `es-CO` **solo si viene**; Green T028; MUST NOT query `solicitudId`; MUST NOT flujos 4 / 34 / 35

**Checkpoint**: US1–US4 — se obtiene orden de pago. Redirect a pasarela y confirmación $0 aún no son el foco.

---

## Phase 7: User Story 5 - Pagar en pasarela o confirmar cuando el total es $0 (Priority: P1)

**Goal**: 201 total > $0 + URL → informar conteos **solo si vienen** y `location.assign(urlPasarela)` (fin de feature). Sin URL → reconsultar `GET /solicitudes/{id}/pago-url` y **no** reliquidar si falla. Total $0 → hijo `ConfirmacionComponent` en `/liquidacion`. 409 vencida → CA-10.4 + nueva solicitud.

**Independent Test**: Total > 0 + URL → assign a **esa** URL. Sin URL → GET pago-url; si falla, mismo aviso y cero POST extra. Total 0 → número de orden, sin pasarela, sin MAUC. Orden vencida → “La orden de pago ha expirado”. Cero pantalla de retorno. Quickstart S4 pasos 3–5, 8–9.

### Tests for User Story 5 (TDD — escribir primero) ⚠️

- [X] T032 [P] [US5] Unit test Red en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.service.spec.ts`: `obtenerPagoUrl(solicitudId)` → `GET /api/v1/solicitudes/{id}/pago-url`; 200 → `{ urlPasarela }`; 409 + “La orden de pago ha expirado” se propaga; 503 se propaga; MUST NOT construir ni encriptar URL; MUST NOT llamar si `solicitudId` es nulo — falla hasta T035
- [X] T033 [P] [US5] Unit test Red `confirmacion.component.spec.ts` en `frontend/portal-certificados/src/app/features/liquidacion/confirmacion.component.spec.ts`: muestra `numeroOrden` y copy de pagada / en generación; MUST NOT CTA de pasarela ni login de afiliado; MUST NOT HttpClient — falla hasta T036
- [X] T034 [US5] Unit test Red en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.spec.ts`: 201 `total > 0` + `urlPasarela` → si vienen `unidadesCubiertas`/`unidadesConCosto` se informan **antes** de `location.assign` (MUST NOT inventarlas ni recalcularlas); 201 `total > 0` sin URL → aviso + `obtenerPagoUrl`; GET 200 → assign; GET 503/red → mismo aviso y **cero** `liquidar` extra (CA-10.3); 201 `total = 0` / `confirmacionInmediata` → renderiza `ConfirmacionComponent` y **cero** assign; GET 409 CA-10.4 → “La orden de pago ha expirado” + CTA que reenvía `liquidar` (orden nueva); MUST NOT `sessionStorage` de `solicitudId` ni ruta `/liquidacion?solicitudId=` — falla hasta T037

### Implementation for User Story 5

- [X] T035 [US5] Implementar `LiquidacionService.obtenerPagoUrl` en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.service.ts`; Green T032
- [X] T036 [US5] Implementar hijo `ConfirmacionComponent` (NO ruta) en `frontend/portal-certificados/src/app/features/liquidacion/confirmacion.component.ts|.html|.scss`; Green T033
- [X] T037 [US5] Orquestar pasarela / $0 / reconsulta / vencida en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.ts|.html`: `window.location.assign(urlPasarela)` (no `window.open`); MAY reconsultar `pago-url` si Atrás/bfcache aún tiene `solicitudId` en memoria; Green T034; MUST NOT callback `POST /api/v1/pagos/confirmacion` ni pantalla de retorno

**Checkpoint**: Happy path del flujo estándar cerrado (pasarela o confirmación $0). Errores institucionales y marca se pulen en US6/US7.

---

## Phase 8: User Story 6 - Validar el formulario y tratar fallos sin exponer detalles técnicos (Priority: P2)

**Goal**: Cerrar CA-01.2…01.5, 429, 400 de servicio y 401 transversal en las tres pantallas. Cero stack / `correlationId` / nombres SOAP. Sin modo anónimo.

**Independent Test**: Criterio vacío, NIT con letras/>15, matrícula no numérica, DV inválido → error de campo y cero GET. 429 → “Demasiadas solicitudes; reintente más tarde”. 503 → toast interceptor. Sin token → 401 → `/login`. Quickstart S1 pasos 3 y 6.

### Tests for User Story 6 (TDD — escribir primero) ⚠️

- [X] T038 [P] [US6] Unit test Red en `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.spec.ts` y `frontend/portal-certificados/src/app/features/carrito/carrito.component.spec.ts`: 400 de inscritos/catálogo → `ErrorMessage` / tooltip amigable (`error.message` si CA-01.5) sin pila; 429 → copy exacto “Demasiadas solicitudes; reintente más tarde”; catálogo institucional fallido → desplegable vacío y **cero** GET inscritos / **cero** POST liquidación; MUST NOT revelar “REST Inscritos”, “TiendaWS”, `correlationId` ni stack — falla hasta T040
- [X] T039 [US6] Unit test Red en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.spec.ts`: 429 → mismo copy de rate limit; 400 de campos → error en el control y datos intactos; MUST NOT reimplementar interceptor 401/503 (el spec verifica que el componente no navega a `/login` por su cuenta ni pinta toast 503 propio); MUST NOT modo anónimo ni leer solicitante del JWT — falla hasta T041

### Implementation for User Story 6

- [X] T040 [US6] Mapear 400 / 429 / catálogo fallido en `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.ts|.html` y `frontend/portal-certificados/src/app/features/carrito/carrito.component.ts|.html` con `ErrorMessage` / tooltip `.campo-validacion-tooltip`; Green T038; MUST NOT extender interceptores de 009
- [X] T041 [US6] Mapear 400 / 429 de liquidación en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.ts|.html`; Green T039; 401/503 siguen en interceptores existentes

**Checkpoint**: Validación de borde y fallos institucionales cubiertos. Identidad visual se cierra en US7.

---

## Phase 9: User Story 7 - Completar los esqueletos existentes sin reinventar la identidad (Priority: P3)

**Goal**: Las tres rutas existentes lucen como el Servicio Virtual CCB: mismos bloques, copy legado, stepper correcto, WCAG 2.1 AA. `/descargas` intacta. Cero rutas nuevas.

**Independent Test**: Comparar con guía §6.2 / §6.4 / §6.5 / checklist §12 y referencia viva. Teclado, contraste, labels. Chrome/Edge/Firefox/Safari. `app.routes.spec.ts` y specs de `features/descargas/` siguen verdes.

### Tests for User Story 7 (TDD — escribir primero) ⚠️

- [X] T042 [P] [US7] Unit test Red en `frontend/portal-certificados/src/app/app.routes.spec.ts` (ampliar, no reescribir): `/buscar-inscritos`, `/carrito` y `/liquidacion` siguen lazy `loadComponent` **sin** `canActivate`; MUST NOT existir paths `catalogo`, `confirmacion` ni `liquidacion` con query de `solicitudId` como ruta nueva; specs de `frontend/portal-certificados/src/app/features/descargas/*.spec.ts` MUST seguir verdes sin cambios de esta feature — falla hasta T044 si alguien tocó rutas o descargas
- [X] T043 [US7] Unit test Red de copy y shell **por pantalla** (MUST NOT exigir el catálogo completo de FR-045 en cada spec): `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.spec.ts` → “Buscar Inscritos” + `CcbPageHeader` + `CcbStepper` paso 1; `frontend/portal-certificados/src/app/features/carrito/carrito.component.spec.ts` → “Agregar al carrito”, “Confirmar”, “Nueva Busqueda”, “Adicionar otros certificados” + header/stepper paso 2; `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.spec.ts` → “Liquidar” y “Atrás” (backLink) + header/stepper paso 3; “Continuar” es **alias** de “Liquidar” (FR-024), MUST NOT aparecer como CTA extra; MUST NOT sinónimos de producto — falla hasta T044

### Implementation for User Story 7

- [X] T044 [US7] Ajustar markup/estilos en `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.html|.scss`, `frontend/portal-certificados/src/app/features/carrito/carrito.component.html|.scss` y `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.html|.scss` (y hijos) a guía §6.2 / §6.4 / §6.5 / §12: tokens `--ccb-*`, labels asociados, `aria-invalid` en campos inválidos, foco visible, contraste del heading TOTAL y CTA disabled vs enabled, `+` / `−` con nombre accesible; Green T042–T043; MUST NOT tocar `frontend/portal-certificados/src/app/features/descargas/`; MUST NOT hex suelto ni tema ajeno a CCB

**Checkpoint**: Las tres pantallas son el Servicio Virtual CCB. Extraer operador/directiva en polish.

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: Extracciones post-verde (FR-039), verificación de no persistencia, `ng test` / `ng build` y smoke del quickstart.

- [X] T045 Extraer el anti-duplicado + espaciado ≥ 500 ms del CTA de búsqueda (mismo criterio `razonSocial`/`palabraClave`, no duplicar in-flight) a operador RxJS en `frontend/portal-certificados/src/app/core/rxjs/anti-duplicado-criterio.ts` + `frontend/portal-certificados/src/app/core/rxjs/anti-duplicado-criterio.spec.ts`; usarlo desde `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.ts`; MUST NOT `debounceTime` al escribir; specs de US1 siguen verdes
- [X] T046 Extraer anti-doble-clic a directiva `[appPreventDoubleClick]` en `frontend/portal-certificados/src/app/shared/ui/prevent-double-click/prevent-double-click.directive.ts` + `frontend/portal-certificados/src/app/shared/ui/prevent-double-click/prevent-double-click.directive.spec.ts`; aplicarla al CTA “Liquidar” (y MAY al CTA “Buscar Inscritos”) en `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.html` / `frontend/portal-certificados/src/app/features/busqueda/busqueda.component.html`; el disabled en vuelo de US1/US4 MUST seguir verde
- [X] T047 [P] Verificar en specs de `frontend/portal-certificados/src/app/shared/carrito/carrito.store.spec.ts`, `frontend/portal-certificados/src/app/shared/inscrito/contexto-inscrito.store.spec.ts` y `frontend/portal-certificados/src/app/features/liquidacion/liquidacion.component.spec.ts` que carrito, inscrito y `solicitudId` **no** se escriben en `localStorage` / `sessionStorage` (salvo la credencial de canal `ccb.certificados.accessToken` ya de 009)
- [X] T048 Ejecutar `npm test` y `npx ng build --configuration production` en `frontend/portal-certificados/`: todos los specs verdes (incl. shell, interceptores y `features/descargas/`); chunks `busqueda` / `carrito` / `liquidacion` siguen lazy (no en el bundle inicial de `/inicio`); chunk de `descargas` sin cambios de esta feature; recorrer smoke S1–S5 de `specs/013-portal-flujo-estandar/quickstart.md` (P95 < 2 s / < 10 s es observación, no assert Vitest)

---

## Phase 11: Alineación visual del catálogo (legado / CA-02.5)

**Goal**: Sustituir las tarjetas “Agregar al carrito” por la tabla de dos columnas del Servicio Virtual: instrucción de tope 100, **RESULTADOS**, **Tipo de certificado** | **Cantidad**, `Valor c/u $`, `+` / `-`. Quitar heading TOTAL / Ver detalle / Quitar. “Adicionar otros certificados” visible con catálogo aunque las cantidades estén en 0.

**Independent Test**: Tipos emitibles → instrucción + RESULTADOS + columnas Tipo de certificado / Cantidad + `Valor c/u` + `+` / `-` (cantidad 0). `+` crea/incrementa con matrícula actual. `-` baja; en 0 no muta. Tope 101 → CA-03.2. Catálogo vacío → CA-02.4 sin RESULTADOS. Confirmar disabled si vacío.

### Tests (TDD — escribir primero) ⚠️

- [X] T049 [P] [US2] Actualizar Red `catalogo-certificados.component.spec.ts`: instrucción exacta; rótulo RESULTADOS; encabezados **Tipo de certificado** y **Cantidad** (MUST NOT “Nombre o razón social”); cada fila nombre + `Valor c/u $` sin decimales + `+` / `-` + cantidad 0; MUST NOT descripción ni “Agregar al carrito”; `+` llama `CarritoStore.agregar` / incrementa con inscrito entonces actual; `-` con 0 no muta; lista vacía → CA-02.4 + “Nueva Busqueda” **sin** RESULTADOS; MUST NOT badges ni RN-09/RN-10 — falla hasta T050
- [X] T050 [P] [US3] Actualizar Red `carrito.component.spec.ts`: instrucción de tope 100; “Adicionar otros certificados” visible con catálogo y 0 unidades; Confirmar disabled si vacío y navega si ≥ 1; intento 101 vía `+` muestra CA-03.2; MUST NOT “Agregar al carrito”, “Quitar” ni heading TOTAL / Ver detalle — falla hasta T051

### Implementation

- [X] T051 [US2] Reescribir `CatalogoCertificadosComponent` a tabla legado (`catalogo-certificados.component.ts|.html|.scss`); Green T049; MUST NOT HttpClient
- [X] T052 [US3] Ajustar `CarritoComponent` (`carrito.component.ts|.html|.scss`): instrucción legado en el catálogo; quitar sección TOTAL / líneas / Quitar; “Adicionar…” cuando hay catálogo; Green T050

**Checkpoint**: `/carrito` luces como el Servicio Virtual (ficha + tabla de tipos + Confirmar).

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup — **BLOQUEA** US1–US7
- **US1 (Phase 3)**: Depende de Phase 2 — 🎯 MVP
- **US2 (Phase 4)**: Depende de Phase 2 + `InscritosService.buscar` (T014) para resolver `?matricula=`
- **US3 (Phase 5)**: Depende de Phase 2 (`CarritoStore`) + US2 (hay tipos que agregar)
- **US4 (Phase 6)**: Depende de US2/US3 (inscrito + líneas en memoria) + Phase 2
- **US5 (Phase 7)**: Depende de US4 (`liquidar` + `solicitudId` en memoria)
- **US6 (Phase 8)**: Depende de las pantallas US1–US5 (mapeo de error sobre el flujo ya verde)
- **US7 (Phase 9)**: Depende de US1–US5 (copy/a11y sobre markup real)
- **Polish (Phase 10)**: Depende de US1 (operador) y US4 (directiva); T048 al final

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencia de otras stories
- **User Story 2 (P1)**: Integra T014 (`buscar` por query); testeable sembrando `ContextoInscritoStore`
- **User Story 3 (P1)**: Integra US2; testeable sembrando `CarritoStore`
- **User Story 4 (P1)**: Integra stores de US2/US3
- **User Story 5 (P1)**: Integra el 201 de US4
- **User Story 6 (P2)**: Capa de errores sobre US1–US5
- **User Story 7 (P3)**: Capa de marca/a11y sobre las tres rutas

### Within Each User Story

- Specs en Rojo **antes** del código productivo
- Modelos (Phase 1) → stores/validación (Phase 2) → servicios HTTP → pantallas → hijos
- Historia completa y testeable antes de subir de prioridad
- Extraer operador/directiva **después** del verde (T045–T046)

### Parallel Opportunities

- T002 / T003 (modelos)
- T004 / T005 / T006 / T007 (specs foundational)
- T012 ∥ (T005 ya verde) — `inscritos.service.spec.ts` vs pantallas aún no
- T017 / T018 (specs US2)
- T026 / T027 (specs US4)
- T032 / T033 (specs US5)
- T038 ∥ T042 (errores vs rutas) en archivos distintos
- T047 ∥ preparación de T048

---

## Parallel Example: User Story 1

```bash
# Specs en paralelo (Red) tras Phase 2:
Task: "inscritos.service.spec.ts buscar en frontend/portal-certificados/src/app/features/busqueda/inscritos.service.spec.ts"
Task: "Sustituir no-op en frontend/portal-certificados/src/app/features/busqueda/busqueda.component.spec.ts"

# Implementación:
Task: "InscritosService.buscar en frontend/portal-certificados/src/app/features/busqueda/inscritos.service.ts"
Task: "Formulario reactivo en frontend/portal-certificados/src/app/features/busqueda/busqueda.component.ts|.html"
Task: "ResultadosBusquedaComponent + CcbResultList + paginación"
```

## Parallel Example: User Story 4

```bash
# Specs en paralelo (Red):
Task: "liquidacion.service.spec.ts en frontend/portal-certificados/src/app/features/liquidacion/"
Task: "datos-solicitante.component.spec.ts en el mismo directorio"

# Implementación en paralelo (archivos distintos):
Task: "LiquidacionService.liquidar"
Task: "DatosSolicitanteComponent"

# Luego orquestación en liquidacion.component.ts (FR-047 + POST + disabled)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup (modelos)
2. Completar Phase 2: Foundational (validación, catálogos, stores)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: opciones de catálogo, CA-01.2, paginación, cero búsqueda al escribir, cero HTTP si inválido
5. Demo `/buscar-inscritos` como consulta real (catálogo/carrito aún maqueta+store)

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 → búsqueda usable (MVP / TKT-061 HU-01)
3. US2 → catálogo por matrícula (TKT-061 HU-02)
4. US3 → carrito 100 unidades (TKT-062 HU-03 parte carrito)
5. US4 → datos + liquidar (TKT-062 HU-03 parte liquidación)
6. US5 → pasarela / $0 (TKT-062 HU-10 / HU-11)
7. US6 → errores institucionales
8. US7 → marca / a11y
9. Polish → operador + directiva + quickstart + build

Cada story añade valor sin romper las anteriores. La maqueta TKT-060 se sustituye de forma incremental (el spec “CTA no-op” desaparece en T013).

### Parallel Team Strategy

Con varios desarrolladores, tras Phase 2:

- **A**: US1 (`inscritos.service.ts` `buscar` + `busqueda.component.*` + `resultados-busqueda.*`)
- **B**: stores ya listos — puede adelantar specs US2/US3 en `catalogo-certificados.*` / `carrito.component.spec.ts` (no mergear `inscritos.service.ts` hasta T014)
- **C**: modelos + specs de `LiquidacionService` (T026) en archivos de `features/liquidacion/` sin tocar búsqueda

US2 espera T014 para la resolución por query. US5 espera T029. US6/US7 entran cuando las tres pantallas existen.

---

## Notes

- [P] = archivos distintos, sin depender de tareas incompletas del mismo archivo
- [USn] mapea a historias de `spec.md` (US1…US7)
- TDD: Red → Green → Refactor; cobertura `domain` Java N/A (esta feature es solo SPA)
- HttpClient **nunca** en componentes (FR-038) — solo `CatalogosService`, `InscritosService`, `LiquidacionService`
- Carrito, inscrito y `solicitudId` **solo** memoria de página (FR-016 / FR-022 / FR-033)
- Pad-8 / pad-15, RN-09 / RN-10 y fecha 31-dic son del **servicio**; el portal no los aplica
- POST de liquidación: una matrícula (la del inscrito **actual**); **cero** matrícula por línea
- Copy legado exacto; “Nueva Busqueda” y “Adicionar otros certificados” → `/buscar-inscritos` con carrito intacto
- Commits convencionales: `feat:`, `fix:`, `test:`, `refactor:`
- Verificar que cada spec **falle** antes de implementar
- Evitar: rutas `/catalogo` o `/confirmacion`, `authGuard`, MAUC, persistir carrito/`solicitudId`, construir URL de pasarela, callback de cobro, tocar `/descargas`, cambiar `proxy.conf.js`, búsqueda al escribir

---

## Phase 12: Alineación visual del DETALLE (legado / US3)

**Goal**: Tras `+` (unidades ≥ 1) mostrar el rótulo **DETALLE** y la franja TOTAL / Ver detalle / recuento / chevron. Expandir revela la tabla de líneas con **Tipo de certificado** (corrección del legado “Nombre o razón social”), **Cantidad**, **Valor** y **X**. Ocultar `CarritoIndicator` del shell en `/carrito` para no duplicar el heading.

**Independent Test**: Carrito vacío → cero DETALLE. `+` → DETALLE + TOTAL colapsado. Clic en la franja → filas `{nombre}({matricula})` + X. X quita la línea; última línea oculta el bloque. MUST NOT “Nombre o razón social”.

### Tests (TDD — escribir primero) ⚠️

- [X] T053 [P] [US3] Unit test Red `detalle-carrito.component.spec.ts`: con ítems pinta DETALLE, TOTAL `$`, Ver detalle, recuento; tabla oculta hasta expandir; encabezado **Tipo de certificado** (MUST NOT “Nombre o razón social”); fila `{nombre}({matricula})`, cantidad, subtotal; X llama `quitar`; MUST NOT FAB — falla hasta T055
- [X] T054 [P] [US3] Actualizar Red `carrito.component.spec.ts`: 0 unidades → cero DETALLE / Ver detalle; tras `+` aparece DETALLE; expandir muestra la línea; X deja el carrito en 0 y oculta DETALLE — falla hasta T056
- [X] T054b [P] Actualizar Red `app.spec.ts`: TOTAL del shell en `/inicio` con ítems; MUST NOT `ccb-carrito-indicator` en `/carrito` ni `/descargas` — falla hasta T057

### Implementation

- [X] T055 [US3] Implementar `DetalleCarritoComponent` en `frontend/portal-certificados/src/app/features/carrito/detalle-carrito.component.ts|.html|.scss`; Green T053
- [X] T056 [US3] Cablear `app-detalle-carrito` en `carrito.component.html` si `unidades ≥ 1` (después de “Adicionar…”, antes de Confirmar); Green T054
- [X] T057 Ocultar `CarritoIndicator` del shell en `/carrito` (`app.ts`); Green T054b

**Checkpoint**: `/carrito` replica el acordeón DETALLE del Servicio Virtual, con el encabezado correcto.

---

## Phase 13: Búsqueda del solicitante (CA-03.6 / legado)

**Goal**: `/liquidacion` nace como “Búsqueda Solicitante” (tipo + número + Buscar; DV si NIT). “Buscar” llama `GET /api/v1/solicitantes` (`ObtenerDatosCliente` en `solicitudes-api`). Luego se muestra “Datos solicitante”.

### Tests (TDD — escribir primero)

- [X] T058 [P] [US4] Unit test Red `BuscarSolicitanteHandlerTest` + `SolicitantesControllerTest`: tipo/número vacíos → 400 **antes** de PUP; éxito mapea nombres y `encontrado`; PUP timeout → 503 — falla hasta T060–T061
- [X] T059 [P] [US4] Unit test Red `datos-solicitante.component.spec.ts` / `liquidacion.service.spec.ts`: al cargar solo tipo + número + Buscar; NIT → Digito de Verificación (1 dígito); Buscar válido → `GET /api/v1/solicitantes` con NIT concatenado; inválido → cero HTTP; 200 → fase datos — falla hasta T062–T063

### Implementation

- [X] T060 [US4] Port `DatosClientePort` + `BuscarSolicitanteHandler` + DTOs SOAP `ObtenerDatosCliente` en `PupSoapAdapter` / `IServicioDistribuido`; Green T058 (capa application)
- [X] T061 [US4] `GET /api/v1/solicitantes` en `solicitudes-api` (`SolicitantesController`); JWT de canal; Green T058 (capa api)
- [X] T062 [US4] `LiquidacionService.buscarSolicitante`; Green T059 (servicio HTTP)
- [X] T063 [US4] Dos fases en `DatosSolicitanteComponent` + `LiquidacionComponent` (Buscar → datos; Liquidar solo en fase datos); Green T059

**Checkpoint**: paridad con `BuscarSolicitantes.html` / `ObtenerDatosCliente` del Servicio Virtual.

---

## Phase 14: Convergencia legado — `idServicio` tarifario (FR-026)

**Goal**: El portal copia el código tarifario de TiendaWS del catálogo al carrito y lo envía en `POST /api/v1/liquidaciones` (`lineas[].idServicio`). MUST NOT usar `tipoCertificadoId` como tarifario.

**Independent Test**: Catálogo con `idServicio: "01010101"` → `+` persiste el campo → Liquidar POST incluye `"idServicio":"01010101"`.

### Tests (TDD — escribir primero)

- [X] T064 [P] [US4] Actualizar Red `inscritos.service.spec.ts` / `catalogo.models.ts`: `listarCertificados` mapea `idServicio` desde `data.tipos[]` — falla hasta T067
- [X] T065 [P] [US3] Actualizar Red `carrito.store.spec.ts`: `agregar` conserva `idServicio`; MUST NOT perderlo al incrementar cantidad — falla hasta T068
- [X] T066 [US4] Actualizar Red `liquidacion.component.spec.ts` / `liquidacion.service.spec.ts`: POST `lineas[]` incluye `idServicio` tarifario y **cero** matrícula por línea — falla hasta T069

### Implementation

- [X] T067 Ampliar `TipoCertificadoCatalogo` + mapeo HTTP; Green T064
- [X] T068 Ampliar `ItemCarrito` + `CarritoStore.agregar`; Green T065
- [X] T069 Ampliar `LineaLiquidacion` + `construirPayload`; Green T066
- [X] T070 `ng test` del portal (specs de catálogo, carrito, liquidación en verde)

**Checkpoint**: el POST de Liquidar envía el tarifario que el legado pone en `ID_SERVICIO`.
