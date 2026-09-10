# Research — Portal Certificados: historial y descargas

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Resuelve el contexto técnico de TKT-066 / HU-12 / HU-13 sobre el esqueleto `/descargas` de TKT-060. No quedan ítems NEEDS CLARIFICATION: la spec ya cerró reloj de cliente, columnas, índice N, transición en memoria, DV y catálogo `tiposDocumento`.

## R1 — Completar `DescargasComponent` en `/descargas` (no nueva ruta ni otro nombre de pantalla)

**Decision**: Sustituir la maqueta estática de `features/descargas/DescargasComponent` en la ruta existente `/descargas`. MUST NOT crear `/historial`, ni un segundo componente de pantalla (`HistorialCertificadosComponent` del ticket es el **mismo** flujo: las specs de pantalla viven en `descargas.component.spec.ts`).

**Rationale**: FR-001 / US6 / ADR-0001. TKT-060 ya dejó breadcrumb, copy de 60 días y CTA. El ticket nombra `HistorialCertificadosComponent` como artefacto de construcción; la spec manda completar el esqueleto, no reinventar la dirección.

**Alternatives considered**: Nueva ruta `/historial` — viola FR-001; renombrar el componente — cambio cosmética que rompe specs y lazy import ya cableados; dejar la maqueta y montar otra feature al lado — duplica UI.

## R2 — Consumir 008 y 011; no modificar backends

**Decision**: Esta feature solo **consume**:

| Recurso | Servicio | Puerto |
|---|---|---|
| `GET /api/v1/solicitudes` | `descargas-api` | 8082 |
| `GET /api/v1/descargas/url` | `descargas-api` | 8082 |
| `GET /api/v1/catalogos/tiposDocumento` | `solicitudes-api` | 8081 |

MUST NOT invocar `GET /api/v1/certificadosOrden` (HU-17). MUST NOT pedir el binario al API. MUST NOT implementar catálogos ni cambiar RN-16.

**Rationale**: FR-033 / supuestos de la spec. Contratos canónicos: [api-descargas.md](../008-servicio-descargas/contracts/api-descargas.md), [api-consulta-solicitudes.md](../011-consulta-solicitudes/contracts/api-consulta-solicitudes.md).

**Alternatives considered**: Reimplementar historial en el portal — prohibido; stream binario — contradice RNF-19 y 008; hardcodear tipos de documento — viola FR-004.

## R3 — Proxy de desarrollo: match exacto a `:8082` vs prefijo a `:8081`

**Decision**: Convertir `proxy.conf.json` en `proxy.conf.js` (array de contextos) y actualizar `angular.json` → `proxyConfig`. Orden:

1. `pathname === '/api/v1/solicitudes'` **o** `pathname` comienza por `/api/v1/descargas` → `http://localhost:8082`
2. resto de `/api` → `http://localhost:8081` (catálogos y futuros recursos de `solicitudes`)

`environment.development.ts` sigue con `apiBaseUrl: ''` (URLs relativas). Producción: el SPA no enruta por puerto; el API gateway / ingress institucional MUST distinguir `GET /api/v1/solicitudes` (historial, sin path extra) de `GET /api/v1/solicitudes/{id}/…` (8081). Esta feature no cambia infra de despliegue.

**Rationale**: Un proxy por prefijo `/api/v1/solicitudes` enviaría `…/solicitudes/{id}/pago-url` al servicio de descargas. 009 R9 ya anticipó “TKT-066 MAY añadir regla a `:8082`”.

**Alternatives considered**: Todo `/api` a 8082 — rompe catálogos y liquidación; URLs absolutas `:8081`/`:8082` en el cliente — CORS local frágil; un BFF nuevo — fuera de alcance y Constitución I.

## R4 — Servicios HTTP: `CatalogosService` + `CertificadosService`; HttpClient nunca en el componente

**Decision**:

- `CatalogosService` (`providedIn: 'root'`): solo `GET /api/v1/catalogos/tiposDocumento`. Esta pantalla MUST NOT pedir `municipios`, `sedes`, `formasPago` ni `opcionesBusqueda`.
- `CertificadosService` (mismo alcance): `listarHistorial(tipo, numero, page, size=10)` y `obtenerUrlTemporal(archivo)`.
- Ambos desenvuelven envelope `ApiResponse<T>`. HttpClient **solo** aquí (FR-027).

**Rationale**: TKT-066 pide `CertificadosService`. El catálogo es de `solicitudes` (011) y lo reutilizará TKT-061; extraerlo evita acoplar tipos de ID al historial. Spec FR-027 prohíbe HttpClient en la pantalla, no un único servicio.

**Alternatives considered**: Un solo servicio que mezcle 8081 y 8082 — peor cohesión; HttpClient en el componente — viola FR-027 y la regla Angular del repo.

## R5 — Identidad de negocio en el formulario; sesión M2M transversal; guarda sin cablear

**Decision**:

- Tipo + número los ingresa el solicitante. MUST NOT leerlos del JWT ni de `sessionStorage`.
- Credencial de canal: interceptor existente (`ccb.certificados.accessToken`). Sin token, historial/URL/catálogo salen sin `Authorization` → 401 → interceptor navega a `/login`.
- MUST NOT registrar `authGuard` en `/descargas` (mismo criterio que 009). MUST NOT implementar Cognito, MAUC ni OAuth depósitos.
- Pruebas del servicio: con token inyectado en `sessionStorage` → listado mapeado; sin token → error 401 (el interceptor se cubre en sus propias specs).

**Rationale**: FR-007 / FR-025 / FR-026 / US5.6. La spec habla de fallo al **consultar o pedir URL**, no de ocultar el formulario.

**Alternatives considered**: Cablear la guarda — anticipa MAUC/depósitos y cambia el contrato 009; tomar el documento del claim — viola FR-007; login de usuario en este ticket — fuera de alcance.

## R6 — Reloj de cliente vs `expiraEn`; ticket 403 del almacenamiento se descarta

**Decision**: Inyectar un `Reloj` (`ahora(): Date`, default `new Date()`) para tests. Tras un 200 de URL, retener `{ url, expiraEn }` **solo** en la fila en memoria. Vigente ⇔ `reloj.ahora() < Date.parse(expiraEn)`. Si venció → botón “Regenerar URL” **sin** llamar a S3 ni al API. URL aún vigente → reutilizar sin nuevo GET. MUST NOT interpretar HTTP 403 del bucket. MUST NOT persistir la URL en `sessionStorage` / `localStorage`.

**Rationale**: Clarificación Q1 / FR-020 / FR-024. TKT-066 aún menciona “URL expirada (403)”; la spec lo sustituye.

**Alternatives considered**: Detectar 403 de S3 — clarificación lo rechazó; `setTimeout` de 15 min fijo — ignora el instante absoluto del API; persistir en sessionStorage — viola RNF-19 / FR-024.

## R7 — Descarga en el cliente: `<a>` programático, sin visor ni blob del API

**Decision**: Helper `iniciarDescarga(url, nombreArchivo)`: crea `<a href="{url}">`, `download` = nombre del historial, `rel="noopener"`, `click()`, elimina el nodo. MUST NOT `window.open`. MUST NOT `HttpClient.get` del binario (ni al API ni a S3). MUST NOT pdf.js ni previsualización. El tipo (PDF/ZIP/otro) es opaco; `Content-Disposition` del almacenamiento, si existe, manda en el navegador.

**Rationale**: FR-018 / FR-019 / CA-13.1. Abrir pestaña vacía es el defecto del legado que la spec prohíbe.

**Alternatives considered**: `window.open(url)` — pestaña vacía/bloqueada; fetch blob desde S3 — exige CORS del bucket y interpreta el contenido; pedir bytes a `descargas-api` — 008 lo prohíbe.

## R8 — Extender `CcbResultList` y `CcbSelect`; no forkear la lista

**Decision**:

- `CcbResultList`: input opcional `totalResultados` (el índice N; default = `filas.length` para no romper la maqueta de búsqueda); input `mostrarChevron` (default `true`); celdas con `ng-template` por `clave` para Solicitud multilínea y Estado (badge + CTA). Filas **sin** `href` se renderizan como bloque, no como `<a>`.
- Paginación **en la feature**, debajo de la lista: botones `.btn` “Anterior” y “Siguiente” (`page` 0-based, `size=10`). Anterior disabled en `page === 0`; Siguiente disabled si `(page + 1) * size >= totalElements`. Cambio de página reutiliza el último criterio exitoso. MUST NOT numerador de páginas.
- `CcbSelect`: implementar `ControlValueAccessor` para el formulario reactivo; placeholder “Seleccione”; MUST NOT sustituir por `<select>` nativo ni texto libre.

**Rationale**: FR-008 / FR-009 / FR-035. El índice actual usa `filas.length` (tamaño de página) y las filas son enlaces con chevron: eso sirve a búsqueda, no a descargas (N = `totalElements`, acción = Descargar).

**Alternatives considered**: Tabla HTML / DataTable de kit — guía §14 y ADR-0001; fork `DescargasResultList` — duplica hover/móvil; N = `filas.length` — viola clarificación Q3; numerador de páginas — viola FR-009 (solo Anterior/Siguiente).

## R9 — Validación de formulario y dígito NIT (sin checksum)

**Decision**: `ReactiveFormsModule`. Antes de llamar al historial:

| Campo | Regla |
|---|---|
| Tipo | Obligatorio; vacío / “Seleccione” → tooltip de campo; no llama API |
| Número | Obligatorio; solo espacios ≡ vacío; charset: id `"5"` (Pasaporte) → `[A-Za-z0-9]+`; resto → `^\d+$` |
| DV | Visible solo si tipo id `"2"` (NIT). Obligatorio: exactamente `^[0-9]$`. MUST NOT módulo 11. MUST NOT concatenarse ni enviarse al API |

NIT y Pasaporte se reconocen por `id` del catálogo (`"2"` / `"5"`), no por lista fija de etiquetas. El número viaja tal como lo escribió el usuario. “Buscar” disabled mientras `consultando()`.

**Rationale**: FR-003 / FR-005 / clarificaciones Q5–Q6. IDs institucionales documentados en supuestos de la spec.

**Alternatives considered**: Checksum NIT — clarificación lo prohibió; concatenar DV — el servicio no tiene ese parámetro; charset por etiqueta — frágil si el catálogo cambia el copy.

## R10 — Estados visuales y extracción del distintivo

**Decision**: Clases `.badge-verde` / `.badge-azul` / `.badge-rojo` / `.badge-gris` en `src/styles/ccb/_components.scss` con **solo** `var(--ccb-*)` (éxito `--ccb-exito`, en curso `--ccb-azul-institucional`, error `--ccb-error`, inactivo `--ccb-gris`). Contraste WCAG 2.1 AA (fondo con alpha institucional + texto). Ciclo TDD: spec del badge en la feature → verde → extraer `CcbEstadoSolicitudBadge` a `shared/ui/` (FR-016).

Mapeo:

| `estado` | Clase | Texto |
|---|---|---|
| CERTIFICADO_EMITIDO | `badge-verde` | `estadoLegible` del API |
| DESCARGADA | `badge-verde` | `estadoLegible` (tras URL exitosa desde emitido: “Descargada” en memoria) |
| PAGADA | `badge-azul` | exactamente “Pagada — En proceso de generación” si no hay archivo |
| CREADA, GENERADA, ORDEN_PAGO_GENERADA | `badge-azul` | `estadoLegible` |
| DEVUELTA | `badge-rojo` | `estadoLegible` |
| VENCIDA | `badge-gris` | `estadoLegible` |

Tras GET URL 200 si la fila estaba CERTIFICADO_EMITIDO: mutar **esa fila** a DESCARGADA + `disponibleParaDescarga=true` **sin** reconsultar historial.

**Rationale**: FR-013…016 / RF-24. Hex en el componente está prohibido.

**Alternatives considered**: Hardcode hex — viola FR-015; pills Material — ADR-0001; reconsultar historial tras descarga — clarificación Q4.

## R11 — Errores: reutilizar interceptores; mapear 404/409/400 en la feature

**Decision**:

| Caso | UI |
|---|---|
| 401 | Interceptor existente → `/login` |
| 503 | Interceptor existente → toast institucional |
| Historial 200 vacío | Copy CA-12.2 en zona de resultados (no toast de fallo) |
| Catálogo caído / 5xx distinto de 503 ya toasteado | `ErrorMessage`; desplegable vacío; no buscar |
| 400 / validación API | `ErrorMessage` amigable; sin stack ni `correlationId` |
| 404 `ARCHIVO_NO_ENCONTRADO` | “El archivo no está disponible temporalmente”; sin id ni nombre de archivo; el botón “Descargar” permanece |
| 409 `CONFLICTO_ESTADO` | “El estado actual de la solicitud no permite generar la URL de descarga”; quitar/deshabilitar “Descargar” en esa fila |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” (no extender el interceptor en este ticket) |
| Archivo vacío | No llamar URL |

**Rationale**: FR-010 / FR-021 / FR-022 / FR-025. 009 solo contrató 401 y 503 en el interceptor.

**Alternatives considered**: Ampliar el interceptor a 404/409 — mezclaría toasts globales con mensajes de fila; mostrar `correlationId` — constitución VII / 009.

## R12 — TDD, signals y locale

**Decision**: Orden Red-Green-Refactor (FR-028 / TKT-066). El **orden de ejecución canónico es `tasks.md`** (Phase 2 foundational: Reloj, CVA, lista, validación, CSS de badge **antes** de US1–US6). La lista siguiente es temática (qué specs existen), no el grafo de dependencias:

1. `estado-solicitud-badge.component.spec.ts` (mapeo de clases) — US2, tras Phase 2
2. `certificados.service.spec.ts` (historial mapeado; 401; URL)
3. `catalogos.service.spec.ts` (`tiposDocumento`; fallo → no lista inventada)
4. Validación pura (charset, DV) y `Reloj` / vigencia de URL — Phase 2 / US4
5. `descargas.component.spec.ts` (vacío CA-12.2, pagada sin archivo, descarga, regenerar sin nueva búsqueda, N = total)
6. Extensión `CcbResultList` / CVA de `CcbSelect` — Phase 2 (bloquea stories)
7. Refactor: extraer badge a `shared/ui`

Estado de pantalla con `signal` / `computed` (no `BehaviorSubject`). Fechas con `DatePipe` + `LOCALE_ID` `es-CO` → `dd/MM/yyyy`. `ng test` (Vitest).

**Rationale**: Constitución VIII; reglas Angular del repo; FR-027 / FR-031.

**Alternatives considered**: Specs después del componente — viola TDD; `@ngrx/signals` para estado local de una pantalla — dependencia innecesaria (009 R7).
