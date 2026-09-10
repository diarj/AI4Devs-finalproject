---
description: "Task list for feature implementation"
---

# Tasks: Portal Certificados — Historial y Descargas

**Input**: Design documents from `specs/010-portal-historial-descargas/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-028 + plan Technical Context). Ciclo Red → Green → Refactor. Spec `.spec.ts` **antes** de badge, servicios HTTP, validación, vigencia de URL y pantalla. Sustituir la maqueta TKT-060 de `/descargas`; MUST NOT crear otra ruta. MUST NOT modificar microservicios Java (`descargas-*`, `solicitudes-*`) ni `portal-verificacion`. MUST NOT Cognito SDK, MAUC, OAuth depósitos, pdf.js, `@ngrx/signals`, Angular Material, visor PDF ni `GET /api/v1/certificadosOrden`.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1…US6)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- App: `frontend/portal-certificados/`
- Feature: `frontend/portal-certificados/src/app/features/descargas/`
- Core: `frontend/portal-certificados/src/app/core/`
- Shared UI: `frontend/portal-certificados/src/app/shared/ui/`
- Tema: `frontend/portal-certificados/src/styles/ccb/`
- Proxy: `frontend/portal-certificados/proxy.conf.js` (reemplaza `proxy.conf.json`)
- Contratos: `specs/010-portal-historial-descargas/contracts/`
- Guía visual: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.3 / checklist §12

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Proxy partido 8082/8081 y modelos de vista del cliente sobre el scaffold TKT-060. Sin `ng new`, sin dependencias npm nuevas.

- [x] T001 Reemplazar `frontend/portal-certificados/proxy.conf.json` por `frontend/portal-certificados/proxy.conf.js` (array: `pathname === '/api/v1/solicitudes'` o `pathname.startsWith('/api/v1/descargas')` → `http://localhost:8082`; resto `/api` → `http://localhost:8081`) y apuntar `proxyConfig` en `frontend/portal-certificados/angular.json` a `proxy.conf.js` según `specs/010-portal-historial-descargas/contracts/client-api-historial-descargas.md`; MUST NOT relajar CORS en el SPA; `environment.development.ts` permanece con `apiBaseUrl: ''`
- [x] T002 [P] Crear modelos de vista en `frontend/portal-certificados/src/app/features/descargas/historial.models.ts` (`CriterioConsulta`, `EstadoSolicitud` de los ocho valores 008, `SolicitudHistorial` con `urlTemporal` / `disponibleParaDescarga` / `archivo`, `PaginaHistorial` con `totalElements` como N del índice, `UrlTemporal` `{ url, expiraEn }`) alineados a `specs/010-portal-historial-descargas/data-model.md`
- [x] T003 [P] Crear envelope `ApiResponse<T>` en `frontend/portal-certificados/src/app/core/http/api-response.ts` e ítem de catálogo `{ id, etiqueta }` en `frontend/portal-certificados/src/app/core/catalogos/catalogo.models.ts`; MUST NOT hardcodear opciones de `tiposDocumento`

**Checkpoint**: Proxy compilable; modelos de cliente existen; cero deps nuevas.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Reloj inyectable, CVA de `CcbSelect`, extensión de `CcbResultList`, validación pura de documento y clases CSS de distintivos. **Bloquea** todas las user stories.

**⚠️ CRITICAL**: No iniciar US1–US6 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

> **NOTE: Write these tests FIRST; ensure they FAIL before implementation**

- [x] T004 [P] Unit test Red `reloj.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/reloj.spec.ts`: `Reloj.ahora()` por defecto ≈ `new Date()`; instancia de prueba acepta instante fijo — falla hasta T008
- [x] T005 [P] Unit test Red en `frontend/portal-certificados/src/app/shared/ui/ccb-select/ccb-select.component.spec.ts`: `ControlValueAccessor` (`writeValue` / `registerOnChange` / `registerOnTouched`); placeholder “Seleccione”; MUST NOT sustituir por `<select>` nativo ni texto libre — falla hasta T009
- [x] T006 [P] Unit test Red en `frontend/portal-certificados/src/app/shared/ui/ccb-result-list/ccb-result-list.component.spec.ts`: índice usa `totalResultados` cuando se pasa (N ≠ `filas.length`); `mostrarChevron=false` oculta chevron; fila sin `href` se renderiza como bloque no como `<a>`; celdas aceptan `ng-template` por `clave` — falla hasta T010; specs existentes de búsqueda (índice = `filas.length` por defecto) MUST seguir verdes
- [x] T007 [P] Unit test Red `validacion-documento.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/validacion-documento.spec.ts`: tipo vacío / “Seleccione” inválido; número vacío o solo espacios inválido; charset `id==="5"` → `^[A-Za-z0-9]+$`, resto → `^\d+$`; DV NIT `id==="2"` obligatorio `^[0-9]$`; MUST NOT checksum módulo 11; MUST NOT concatenar DV al número — falla hasta T011

### Implementation foundational

- [x] T008 Implementar `Reloj` inyectable (`ahora(): Date`, default `new Date()`) en `frontend/portal-certificados/src/app/features/descargas/reloj.ts`; Green T004
- [x] T009 Implementar `ControlValueAccessor` en `frontend/portal-certificados/src/app/shared/ui/ccb-select/ccb-select.component.ts` (proveedor `NG_VALUE_ACCESSOR`); Green T005; MUST NOT romper specs de placeholder / `.dropdown-campo` / Spartan brain
- [x] T010 Extender `CcbResultList` en `frontend/portal-certificados/src/app/shared/ui/ccb-result-list/ccb-result-list.component.ts|.html|.scss`: input opcional `totalResultados` (default `filas.length`), input `mostrarChevron` (default `true`), `ng-template` por `clave`, filas sin `href` como bloque; Green T006
- [x] T011 Implementar funciones puras en `frontend/portal-certificados/src/app/features/descargas/validacion-documento.ts` (`formularioHistorialValido`, charset, DV); Green T007; MUST NOT enviar `digitoVerificacion` al API
- [x] T012 [P] Añadir `.badge-verde` / `.badge-azul` / `.badge-rojo` / `.badge-gris` en `frontend/portal-certificados/src/styles/ccb/_components.scss` usando **solo** `var(--ccb-exito)` / `var(--ccb-azul-institucional)` / `var(--ccb-error)` / `var(--ccb-gris)` (contraste WCAG 2.1 AA: fondo con alpha institucional + texto); MUST NOT hex en componentes; MUST NOT pills Material ni `rounded-full`

**Checkpoint**: CVA, lista extensible, reloj, validación pura y tokens de badge listos. User stories pueden empezar.

---

## Phase 3: User Story 1 - Consultar el historial de solicitudes recientes (Priority: P1) 🎯 MVP

**Goal**: Completar `/descargas` con catálogo `tiposDocumento`, formulario institucional, consulta paginada de 60 días contra `descargas-api` (8082) y lista de dos columnas (Solicitud + Estado) con N = `totalElements`.

**Independent Test**: Documento con solicitudes dentro y fuera de 60 días → solo las recientes, páginas de 10 con Anterior/Siguiente, celda Solicitud con número/fecha/tipo/matrícula, índice N = total; documento sin solicitudes → mensaje CA-12.2 (no error técnico). Quickstart S1, S3, S4.

### Tests for User Story 1 (TDD — escribir primero) ⚠️

- [x] T013 [P] [US1] Unit test Red `catalogos.service.spec.ts` en `frontend/portal-certificados/src/app/core/catalogos/catalogos.service.spec.ts`: `GET {apiBaseUrl}/api/v1/catalogos/tiposDocumento`; 200 → `{ id, etiqueta }[]`; fallo → error y **cero** lista inventada; MUST NOT pedir `municipios` / `sedes` / `formasPago` / `opcionesBusqueda` — falla hasta T016
- [x] T014 [P] [US1] Unit test Red `certificados.service.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/certificados.service.spec.ts`: `listarHistorial(tipo, numero, page, size=10)` → `GET /api/v1/solicitudes?tipoDocumento&numeroDocumento&page&size=10`; con token en `sessionStorage` (`ccb.certificados.accessToken`) mapea `data.content` + `totalElements`; 200 vacío conserva `mensaje`; sin token → error 401; MUST NOT enviar DV, fechas ni matrícula; MUST NOT pad-left 15 — falla hasta T017
- [x] T015 [US1] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: sustituir el caso “CTA Buscar no-op / sin lista”; carga `CcbSelect` con catálogo; placeholder “Seleccione”; DV oculto salvo tipo `id==="2"`; Buscar con tipo/número vacíos → **cero** HTTP a `/api/v1/solicitudes` (el tooltip corporativo lo afirma T035); búsqueda válida → lista dos columnas, N = `totalElements` (p. ej. 23 ≠ 10), celda Solicitud con orden + `dd/MM/yyyy` + tipo + matrícula, paginación Anterior/Siguiente reutiliza criterio sin reingresar documento, Buscar disabled en vuelo, 200 vacío → copy CA-12.2 exacto sin `ErrorMessage` técnico ni toast; MUST NOT stepper; HttpClient ausente del componente — falla hasta T018–T019

### Implementation for User Story 1

- [x] T016 [P] [US1] Implementar `CatalogosService` (`providedIn: 'root'`) en `frontend/portal-certificados/src/app/core/catalogos/catalogos.service.ts`: solo `listarTiposDocumento()`; desenvuelve `ApiResponse`; HttpClient **solo** aquí; Green T013
- [x] T017 [US1] Implementar `CertificadosService.listarHistorial` en `frontend/portal-certificados/src/app/features/descargas/certificados.service.ts` (mapper API → `PaginaHistorial` / `SolicitudHistorial`); `size` fijo 10; Green T014; `obtenerUrlTemporal` MAY quedar sin implementar hasta US3
- [x] T018 [US1] Sustituir el input de tipo de la maqueta en `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html|.scss` por formulario reactivo (`ReactiveFormsModule`) + `CcbSelect` CVA (label “Tipos de Identificación:”, placeholder “Seleccione”), número (`placeholder` legado “Digíte el número de identificación”), DV visible solo si NIT (`placeholder` “Digíte el digito de verificación”), CTA “Buscar” disabled mientras `consultando()`; al init `GET tiposDocumento`; estado con `signal` / `computed`; MUST NOT leer tipo/número del JWT ni de `sessionStorage`; MUST NOT `authGuard` en `/descargas`
- [x] T019 [US1] Renderizar resultados en `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html`: `CcbResultList` columnas **Solicitud** y **Estado**, `totalResultados=totalElements`, `mostrarChevron=false`, template multilínea de Solicitud (principal orden+fecha `DatePipe` `dd/MM/yyyy` `es-CO`; secundarias tipo y matrícula tal cual API); paginación Anterior/Siguiente (`.btn` bajo la lista, `page` 0-based, mismo criterio exitoso, N no cambia; Anterior disabled en página 0, Siguiente disabled si no hay página siguiente); vacío CA-12.2; `LoadingSpinner` durante catálogo/historial; Green T015; MUST NOT filtro de fechas, matrícula, stepper, numerador de páginas ni columnas extra

**Checkpoint**: MVP US1 — `/descargas` consulta historial real paginado. Distintivos de color y descarga aún no son el foco.

---

## Phase 4: User Story 2 - Distinguir el estado de cada solicitud de un vistazo (Priority: P1)

**Goal**: Distintivo de color + texto por los ocho estados del servicio, tokens `--ccb-*`, CA-12.3 en PAGADA sin archivo, extracción a shared tras el ciclo en verde.

**Independent Test**: Una fila por cada estado expuesto; color/texto/contraste; “Descargada” sigue ofreciendo descarga cuando `disponibleParaDescarga` es sí. Quickstart S3 (badges).

### Tests for User Story 2 (TDD — escribir primero) ⚠️

- [x] T020 [P] [US2] Unit test Red `estado-solicitud-badge.component.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/estado-solicitud-badge.component.spec.ts` (ciclo en la feature): CERTIFICADO_EMITIDO / DESCARGADA → `.badge-verde`; PAGADA / CREADA / GENERADA / ORDEN_PAGO_GENERADA → `.badge-azul`; DEVUELTA → `.badge-rojo`; VENCIDA → `.badge-gris`; estado desconocido → `.badge-gris` sin throw; SCSS de la clase usa `var(--ccb-*)` no hex suelto en el componente — falla hasta T022
- [x] T021 [US2] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: los ocho estados visibles con distintivo; PAGADA sin archivo → texto exactamente “Pagada — En proceso de generación”; MUST NOT inferir el botón “Descargar” en este spec (visibilidad del CTA = T027) — falla hasta T023

### Implementation for User Story 2

- [x] T022 [US2] Implementar `CcbEstadoSolicitudBadge` standalone en `frontend/portal-certificados/src/app/features/descargas/estado-solicitud-badge.component.ts|.html|.scss` (inputs `estado`, `texto`); MUST NOT HttpClient; Green T020
- [x] T023 [US2] Cablear el distintivo en la celda **Estado** (template de `CcbResultList`) en `frontend/portal-certificados/src/app/features/descargas/descargas.component.html|.ts`; texto = `estadoLegible` salvo CA-12.3 (“Pagada — En proceso de generación”); Green T021
- [x] T024 [US2] Extraer el distintivo a `frontend/portal-certificados/src/app/shared/ui/ccb-estado-solicitud-badge/` (`ccb-estado-solicitud-badge.component.ts|.html|.scss|.spec.ts`); actualizar imports de la feature; mover/ajustar el spec; selector `ccb-estado-solicitud-badge` según `specs/010-portal-historial-descargas/contracts/ui-estado-badge.md`

**Checkpoint**: US1 + US2 — listado con estados de marca. Descarga aún pendiente.

---

## Phase 5: User Story 3 - Descargar el archivo oficial ya emitido (Priority: P1)

**Goal**: Botón “Descargar” solo si hay archivo y `disponibleParaDescarga`; URL temporal 15 min en memoria de la fila; `iniciarDescarga` sin pestaña vacía ni visor; emitido → DESCARGADA en memoria; 404/409 institucionales.

**Independent Test**: Fila disponible → archivo vía URL de 15 min; fila no disponible → sin botón; archivo ausente → CA-13.2 sin id ni nombre y botón Descargar permanece; 409 → copy FR-022 y sin botón usable. Quickstart S5 (pasos 1–3, 7–8).

### Tests for User Story 3 (TDD — escribir primero) ⚠️

- [x] T025 [P] [US3] Unit test Red `iniciar-descarga.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/iniciar-descarga.spec.ts`: crea `<a href="{url}" download rel="noopener">`, `click()`, elimina el nodo; MUST NOT `window.open`; MUST NOT `HttpClient.get` del binario — falla hasta T028
- [x] T026 [P] [US3] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/certificados.service.spec.ts`: `obtenerUrlTemporal(archivo)` → `GET /api/v1/descargas/url?archivo=` query-encoded; 200 → `{ url, expiraEn }`; 404 `ARCHIVO_NO_ENCONTRADO`; 409 `CONFLICTO_ESTADO`; MUST NOT llamar si `archivo` vacío — falla hasta T029
- [x] T027 [US3] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: “Descargar” solo si `disponibleParaDescarga` y `archivo` no vacío; PAGADA sin archivo MUST NOT botón; DESCARGADA con `disponibleParaDescarga` sigue descargable; click sin URL en memoria → GET URL e `iniciarDescarga`; CERTIFICADO_EMITIDO + 200 → esa fila pasa a DESCARGADA **sin** nuevo GET historial y sigue descargable; 404 → “El archivo no está disponible temporalmente” sin `solicitudId` ni nombre de archivo; el botón “Descargar” **sigue** usable; 409 → “El estado actual de la solicitud no permite generar la URL de descarga” y botón ya no usable en esa fila; MUST NOT persistir URL en `localStorage` / `sessionStorage` — falla hasta T030

### Implementation for User Story 3

- [x] T028 [P] [US3] Implementar `iniciarDescarga(url, nombreArchivo)` en `frontend/portal-certificados/src/app/features/descargas/iniciar-descarga.ts`; Green T025; MUST NOT pdf.js ni previsualización
- [x] T029 [US3] Implementar `CertificadosService.obtenerUrlTemporal` en `frontend/portal-certificados/src/app/features/descargas/certificados.service.ts`; Green T026
- [x] T030 [US3] Cablear CTA `.btn` “Descargar” por fila en `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html`: retener `{ url, expiraEn }` solo en memoria de la fila; transicionar CERTIFICADO_EMITIDO → DESCARGADA + texto “Descargada” sin reconsultar historial; 404 CA-13.2 conservando el botón; 409 copy FR-022 y `disponibleParaDescarga=false`; deshabilitar CTA en vuelo; Green T027; MUST NOT loguear PII, token ni URL pre-firmada completa

**Checkpoint**: Happy path HU-12 + HU-13 (consulta + descarga). Regeneración de URL vencida es US4.

---

## Phase 6: User Story 4 - Regenerar el acceso cuando la URL temporal expiró (Priority: P2)

**Goal**: Reloj de cliente vs `expiraEn`: mostrar “Regenerar URL” sin llamar al almacenamiento; reutilizar URL vigente; regenerar sin nueva búsqueda.

**Independent Test**: Avanzar reloj a `ahora >= expiraEn` → “Regenerar URL” sin HTTP a S3 ni a `/descargas/url` para detectar; al pulsar, nueva URL con el mismo `archivo` sin “Buscar”. Quickstart S5 (pasos 4–6).

### Tests for User Story 4 (TDD — escribir primero) ⚠️

- [x] T031 [P] [US4] Unit test Red `url-temporal.spec.ts` en `frontend/portal-certificados/src/app/features/descargas/url-temporal.spec.ts`: `ahora >= expiraEn` → vencida **sin** HTTP; `ahora < expiraEn` → vigente; ISO-8601 con offset — falla hasta T033
- [x] T032 [US4] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: URL vencida (Reloj inyectado) → CTA “Regenerar URL” sin llamar almacenamiento; Regenerar → GET URL mismo `archivo`, reemplaza memoria, inicia descarga, estado permanece DESCARGADA, **cero** GET historial; URL vigente + segundo “Descargar” → **cero** GET URL (reutiliza); MUST NOT interpretar HTTP 403 de S3 — falla hasta T034

### Implementation for User Story 4

- [x] T033 [P] [US4] Implementar `urlVigente` / `urlVencida` en `frontend/portal-certificados/src/app/features/descargas/url-temporal.ts` usando `Reloj.ahora()` vs `Date.parse(expiraEn)`; Green T031
- [x] T034 [US4] Cablear vigencia por fila en `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html`: CTA “Regenerar URL” vs “Descargar”; reutilizar URL vigente; Regenerar pide URL nueva; Green T032

**Checkpoint**: CA-13.3 / RNF-19 cerrados en cliente.

---

## Phase 7: User Story 5 - Validar el formulario y tratar fallos sin exponer detalles técnicos (Priority: P2)

**Goal**: Tooltips de campo (tipo, número, charset, DV NIT); catálogo caído sin lista inventada; 400/429 amigables; 401/503 vía interceptores existentes; sin modo anónimo ni MAUC.

**Independent Test**: Tipo/número vacíos, charset inválido, DV NIT vacío/`"12"`/`"A"`, catálogo caído, 400, 429 (“Demasiadas solicitudes; reintente más tarde”) y 503/401 → mensajes institucionales y cero historial cuando el formulario es inválido. Quickstart S2, S6.

### Tests for User Story 5 (TDD — escribir primero) ⚠️

- [x] T035 [P] [US5] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: “Seleccione” o número vacío → tooltip `.campo-validacion-tooltip` y cero GET historial; cédula con letras inválida; pasaporte `id==="5"` acepta alfanumérico; NIT DV vacío / `"12"` / `"A"` → tooltip en DV y cero historial; MUST NOT checksum; catálogo fallido → `ErrorMessage` institucional, desplegable vacío, Buscar no consulta historial — falla hasta T037
- [x] T036 [US5] Unit test Red en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts`: historial 400 → `ErrorMessage` amigable sin stack ni `correlationId`; 429 → “Demasiadas solicitudes; reintente más tarde”; 401 no se reimplementa (interceptor existente → `/login`); MUST NOT modo anónimo — falla hasta T038

### Implementation for User Story 5

- [x] T037 [US5] Cablear `validacion-documento.ts` en `buscar()` de `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html`: labels encima, `aria-invalid` + `aria-describedby` en campos con tooltip, marca institucional de obligatorio; Green T035
- [x] T038 [US5] Mapear errores de pantalla en `frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html` con `ErrorMessage` (`.alert-error-bg`) para catálogo caído / 400 / 429 (“Demasiadas solicitudes; reintente más tarde”); reutilizar interceptores 401 → `/login` y 503 toast de `frontend/portal-certificados/src/app/core/http/error.interceptor.ts` y `frontend/portal-certificados/src/app/core/auth/auth.interceptor.ts` **sin reimplementarlos**; Green T036; MUST NOT MAUC en esta pantalla

**Checkpoint**: CA-12.4 y errores institucionales cubiertos.

---

## Phase 8: User Story 6 - Completar el esqueleto existente sin reinventar la identidad (Priority: P3)

**Goal**: Misma ruta `/descargas`, mismos bloques TKT-060, copy legado, WCAG 2.1 AA, responsive en los cuatro navegadores. No es un rediseño.

**Independent Test**: Comparar `/descargas` con guía §6.3 / checklist §12 y con el Servicio Virtual; teclado, contraste, Chrome/Edge/Firefox/Safari. Quickstart S1, S7. SC-011, SC-013.

### Tests for User Story 6 (TDD — escribir primero) ⚠️

- [x] T039 [US6] Completar / ajustar specs en `frontend/portal-certificados/src/app/features/descargas/descargas.component.spec.ts` y `frontend/portal-certificados/src/app/app.routes.spec.ts`: ruta sigue `/descargas` (lazy `DescargasComponent`); breadcrumb “Solicitudes › Descarga de certificados”; título “Descarga de certificados”; copy exacto de 60 días; CTAs “Buscar”, “Descargar”, “Atrás”; MUST NOT stepper; MUST NOT `authGuard` en la ruta; MUST NOT `primeng` / Material / pills — falla hasta T040–T041. Copy “Regenerar URL” lo afirma T032/T034 (US4), no este spec.

### Implementation for User Story 6

- [x] T040 [US6] Alinear markup en `frontend/portal-certificados/src/app/features/descargas/descargas.component.html|.scss` a `specs/010-portal-historial-descargas/contracts/ui-descargas.md`: reutilizar `CcbPageHeader`, `CcbSelect` `.dropdown-campo`, `CcbResultList`, `ErrorMessage`, `LoadingSpinner`; labels encima; requeridos con marca institucional; Atrás hacia `/inicio` (patrón TKT-060, incluso repetido bajo el formulario si ya existía); hover `--ccb-lista-hover`; móvil encabezado oculto + `.label` por celda; Green parcial T039
- [x] T041 [US6] Cerrar a11y WCAG 2.1 AA en `frontend/portal-certificados/src/app/features/descargas/descargas.component.html`: foco visible, teclado en select / Buscar / paginación Anterior-Siguiente / Descargar; Regenerar URL cuando el CTA está visible (US4); iconos decorativos `aria-hidden="true"`; confirmar `frontend/portal-certificados/src/app/app.routes.ts` path `descargas` sin guarda; Green T039; specs de shell/interceptores 009 MUST seguir verdes

**Checkpoint**: TKT-066 no se percibe como rediseño. Identidad CCB intacta.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Validación E2E del quickstart, build de producción y prohibiciones transversales.

- [x] T042 Ejecutar `npm test` en `frontend/portal-certificados` (Vitest): specs nuevas en verde **y** specs TKT-060 (shell, interceptores, `CcbResultList` default, `CcbSelect`, busqueda) siguen verdes; confirmar que ningún spec persiste la URL en `localStorage` / `sessionStorage`
- [x] T043 [P] Ejecutar `npx ng build --configuration production` en `frontend/portal-certificados`; verificar que el chunk de `descargas` sigue lazy (no en el bundle inicial de `/inicio`)
- [x] T044 Recorrer `specs/010-portal-historial-descargas/quickstart.md` S1–S7 (automatizado donde hay spec; S5 P95 < 3 s y S7 navegadores/checklist §12 en smoke manual); anotar desviaciones en el PR, no cambiar backends
- [x] T045 [P] Verificar prohibiciones en el diff de `frontend/portal-certificados/`: MUST NOT CORS en el SPA, MUST NOT MAUC, MUST NOT `GET /api/v1/certificadosOrden`, MUST NOT pdf.js / visor, MUST NOT modificar módulos Java, MUST NOT secrets en repo, MUST NOT `HttpClient` en `descargas.component.ts`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empieza de inmediato
- **Foundational (Phase 2)**: Depende de Setup — **BLOQUEA** todas las user stories
- **User Stories (Phase 3+)**: Todas dependen de Foundational
  - US1 (P1) no depende de otras stories — MVP
  - US2 (P1) se integra a la lista de US1 (celda Estado) pero el badge se construye y testea solo
  - US3 (P1) se integra a las filas de US1; la transición a DESCARGADA usa el distintivo de US2
  - US4 (P2) depende de tener URL en memoria (US3)
  - US5 (P2) puede avanzar en paralelo a US2/US3 en validación de formulario; el mapeo 404/409 de descarga se afirma en US3 y no se duplica
  - US6 (P3) cierra copy/a11y/ruta sobre la pantalla ya funcional
- **Polish (Phase 9)**: Depende de las stories que se entreguen (mínimo US1 para demo; P1 completo = US1+US2+US3)

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencias de otras stories
- **User Story 2 (P1)**: Tras Phase 2 — necesita la celda Estado de US1 para cablear; el componente badge es independiente
- **User Story 3 (P1)**: Tras US1 (filas con `archivo` / `disponibleParaDescarga`); US2 recomendada antes para ver DESCARGADA con `badge-verde`
- **User Story 4 (P2)**: Tras US3 (`urlTemporal` en memoria)
- **User Story 5 (P2)**: Tras US1 (formulario + `buscar()`); 401/503 ya existen en interceptores 009
- **User Story 6 (P3)**: Tras US1 como mínimo; idealmente tras US3–US5 para el checklist visual completo

### Within Each User Story

- Tests MUST escribirse y FALLAR antes de la implementación
- Modelos (Phase 1) antes de servicios
- Servicios HTTP antes de orquestación en el componente
- Badge: spec en feature → verde → extraer a `shared/ui` (T024)
- Story completa y testeable antes de subir de prioridad

### Parallel Opportunities

- T002 / T003 (modelos distintos)
- T004 / T005 / T006 / T007 (specs foundational)
- T008 / T009 / T010 / T011 / T012 tras sus specs (archivos distintos; T009 y T010 no tocan la feature)
- T013 / T014 (specs de servicios)
- T016 paralelo a T017
- T020 paralelo al resto de US2 tests
- T025 / T026 (helpers vs servicio URL)
- T028 paralelo a T029
- T031 / T033 (vigencia pura) en paralelo a trabajo de US5 sobre el formulario
- T043 / T045 en polish

---

## Parallel Example: User Story 1

```bash
# Specs de servicios en paralelo (Red):
Task: "Unit test CatalogosService en frontend/portal-certificados/src/app/core/catalogos/catalogos.service.spec.ts"
Task: "Unit test CertificadosService.listarHistorial en frontend/portal-certificados/src/app/features/descargas/certificados.service.spec.ts"

# Implementación de servicios en paralelo tras Red:
Task: "Implementar CatalogosService en frontend/portal-certificados/src/app/core/catalogos/catalogos.service.ts"
Task: "Implementar listarHistorial en frontend/portal-certificados/src/app/features/descargas/certificados.service.ts"

# Luego pantalla (depende de CVA + CcbResultList + servicios):
Task: "Formulario reactivo en frontend/portal-certificados/src/app/features/descargas/descargas.component.ts|.html"
Task: "Lista + paginación + vacío CA-12.2 en el mismo componente"
```

## Parallel Example: User Story 3

```bash
# Specs en paralelo (Red):
Task: "iniciar-descarga.spec.ts en frontend/portal-certificados/src/app/features/descargas/"
Task: "obtenerUrlTemporal en certificados.service.spec.ts"

# Implementación en paralelo:
Task: "iniciar-descarga.ts"
Task: "CertificadosService.obtenerUrlTemporal"

# Luego orquestación en descargas.component.ts (CTA + memoria + 404/409)
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup (proxy + modelos)
2. Completar Phase 2: Foundational (CVA, lista, reloj, validación, CSS badge)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: documento con/sin historial, N = total, páginas de 10, sin stepper
5. Demo `/descargas` como consulta real (sin descarga aún)

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 → historial usable (MVP)
3. US2 → estados de marca
4. US3 → descarga (P1 completo / HU-13)
5. US4 → Regenerar URL (CA-13.3)
6. US5 → validación y errores institucionales
7. US6 → identidad visual / a11y
8. Polish → quickstart + build

Cada story añade valor sin romper las anteriores. La maqueta TKT-060 se sustituye de forma incremental (el spec “Buscar no-op” desaparece en T015).

### Parallel Team Strategy

Con varios desarrolladores, tras Phase 2:

- **A**: US1 (catálogo + historial + pantalla)
- **B**: US2 (badge + CSS ya en T012) en archivos `estado-solicitud-badge.*` / `shared/ui/ccb-estado-solicitud-badge/`
- **C**: `iniciar-descarga` + `obtenerUrlTemporal` (US3) en archivos distintos al componente hasta el cableado

US4 espera a US3. US5 puede validar el formulario en paralelo a US2 si US1 ya tiene `buscar()`.

---

## Notes

- [P] = archivos distintos, sin depender de tareas incompletas del mismo archivo
- [USn] mapea a historias de `spec.md` (US1…US6)
- TDD: Red → Green → Refactor; cobertura de `domain` Java N/A (esta feature es solo SPA)
- HttpClient **nunca** en `descargas.component.ts` (FR-027)
- URL temporal **solo** en memoria de la fila (FR-024 / RNF-19)
- Ventana 60 días y pad-15/pad-8 son del **backend**; el portal no los recalcula
- Commits convencionales: `feat:`, `fix:`, `test:`, `refactor:`
- Verificar que cada spec **falle** antes de implementar
- Evitar: nueva ruta `/historial`, fork de lista, hex en el badge, `window.open`, visor PDF, CORS en el SPA
