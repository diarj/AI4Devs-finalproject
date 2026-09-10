# Research — Portal Certificados: flujo estándar

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Resuelve el contexto técnico de TKT-061 / TKT-062 (HU-01, HU-02, HU-03, HU-10, HU-11) sobre los esqueletos `/buscar-inscritos`, `/carrito` y `/liquidacion` de TKT-060. No quedan ítems NEEDS CLARIFICATION: la spec ya cerró carrito mixto, resolución por query, disparo solo con CTA, fin en redirect y destino de “Nueva Busqueda” / “Adicionar otros certificados”.

## R1 — Completar las tres rutas existentes (no inventar direcciones)

**Decision**: Sustituir las maquetas estáticas de `BusquedaComponent`, `CarritoComponent` y `LiquidacionComponent` en `/buscar-inscritos`, `/carrito` y `/liquidacion`. MUST NOT crear `/catalogo`, `/confirmacion`, `/historial` ni un segundo componente de pantalla con otra URL. Los artefactos de ticket (`ResultadosBusquedaComponent`, `CatalogoCertificadosComponent`, `DatosSolicitanteComponent`, `ConfirmacionComponent`) son **hijos** de esas tres pantallas; sus specs pueden vivir junto al padre o en el hijo.

**Rationale**: FR-001 / FR-017 / FR-023 / FR-046 / US7. TKT-060 ya dejó stepper, header y copy. El ticket nombra componentes de construcción; la spec manda completar el esqueleto.

**Alternatives considered**: Ruta `/catalogo` — viola el patrón legado (catálogo + carrito en la misma pantalla); `/confirmacion` — inventa dirección; dejar maquetas y montar features al lado — duplica UI.

## R2 — Consumir 011 y 012; no modificar backends

**Decision**: Esta feature solo **consume**:

| Recurso | Servicio | Puerto |
|---|---|---|
| `GET /api/v1/catalogos/opcionesBusqueda` | `solicitudes-api` | 8081 |
| `GET /api/v1/catalogos/tiposDocumento` | `solicitudes-api` | 8081 |
| `GET /api/v1/inscritos` | `solicitudes-api` | 8081 |
| `GET /api/v1/inscritos/{matricula}/certificados` | `solicitudes-api` | 8081 |
| `POST /api/v1/liquidaciones` | `solicitudes-api` | 8081 |
| `GET /api/v1/solicitudes/{id}/pago-url` | `solicitudes-api` | 8081 |

MUST NOT invocar SOAP, RN-09/RN-10, PUP, Lambda, `POST /api/v1/pagos/confirmacion`, PUT estado/devolución, ni recursos de descargas (8082). MUST NOT hardcodear `opcionesBusqueda` ni `tiposDocumento`. MUST NOT usar `opcionesBusquedaEspecial`.

**Rationale**: FR-044 / supuestos de la spec. Contratos canónicos: [api-consulta-solicitudes.md](../011-consulta-solicitudes/contracts/api-consulta-solicitudes.md), [api-flujo-estandar.md](../012-flujo-estandar-solicitudes/contracts/api-flujo-estandar.md).

**Alternatives considered**: Reimplementar liquidación en el portal — prohibido; aplicar exclusiones RN-09/RN-10 en UI — viola FR-012; hardcodear opciones — viola FR-003 / SC-018.

## R3 — Proxy de desarrollo: sin cambio

**Decision**: Conservar `proxy.conf.js` de 010. `GET /api/v1/solicitudes` (exacto) y `/api/v1/descargas/**` → `:8082`. Resto de `/api` — incluidos inscritos, catálogos, `POST /liquidaciones` y `GET /solicitudes/{id}/pago-url` — → `:8081`. `environment.development.ts` sigue con `apiBaseUrl: ''`.

**Rationale**: El match exacto de 010 ya evita enviar `pago-url` a descargas. Esta feature no añade destinos.

**Alternatives considered**: Nueva regla por prefijo — riesgo de romper historial; URLs absolutas `:8081` en el cliente — CORS local frágil.

## R4 — Servicios HTTP: `CatalogosService` + `InscritosService` + `LiquidacionService`

**Decision**:

- `CatalogosService` (`core/catalogos`, ya 010): añadir `listarOpcionesBusqueda()`. Reutilizar `listarTiposDocumento()`. MUST NOT pedir `municipios`, `sedes`, `formasPago` ni `opcionesBusquedaEspecial` desde esta feature.
- `InscritosService` (`features/busqueda`, `providedIn: 'root'`): `buscar(criterio, page, size=20)` y `listarCertificados(matricula)`. Desenvuelve envelope `ApiResponse<T>`.
- `LiquidacionService` (`features/liquidacion`): `liquidar(payload)` y `obtenerPagoUrl(solicitudId)`.
- HttpClient **solo** aquí (FR-038). Las pantallas inyectan servicios/stores.

**Rationale**: TKT-061 pide `InscritosService`. El catálogo institucional ya vive en `core/` (010 lo anticipó para TKT-061). Liquidación es otro agregado (012).

**Alternatives considered**: Un solo servicio que mezcle inscritos + liquidación — peor cohesión; HttpClient en el componente — viola FR-038; tercer `CatalogosFlujoService` — duplica 8081.

## R5 — Identidad de negocio en formularios; sesión M2M transversal; guarda sin cablear

**Decision**:

- Criterio de inscrito y datos del solicitante los ingresa el usuario. MUST NOT leerlos del JWT ni de `sessionStorage`.
- Credencial de canal: interceptor existente (`ccb.certificados.accessToken`). Sin token, inscritos/catálogo/liquidación salen sin `Authorization` → 401 → interceptor navega a `/login`.
- MUST NOT registrar `authGuard` en las tres rutas (mismo criterio que 009/010). MUST NOT implementar Cognito, MAUC ni OAuth depósitos.
- `esAfiliado` del POST se copia del inscrito **actualmente** seleccionado (dato de 011). Ausente → omitir o `false`. MUST NOT volver a consultar el registro ni el login de afiliado para ese flag.

**Rationale**: FR-036 / FR-037 / US6.8. La spec habla de fallo al **consultar o liquidar**, no de ocultar el formulario.

**Alternatives considered**: Cablear la guarda — anticipa MAUC y cambia el contrato 009; tomar el documento del claim — viola FR-037; login de afiliado — TKT-063, fuera de alcance.

## R6 — Búsqueda solo con CTA; 500 ms no es “al escribir”

**Decision**: La consulta MUST dispararse solo con “Buscar Inscritos” o con el cambio de página (último criterio **exitoso**). MUST NOT `valueChanges` / `debounceTime` sobre el input. En razón social o palabra clave, disparos **sucesivos del CTA** con el mismo criterio se espacian ≥ 500 ms y MUST NOT duplicarse en vuelo. El botón permanece disabled mientras hay consulta. Tras el verde, extraer el anti-duplicado + espaciado a un operador RxJS en `core/rxjs/`.

Mapeo de `opcionesBusqueda.id` → query (un solo criterio):

| `id` | Query | Campos extra |
|---|---|---|
| `"1"` | `matricula` | — |
| `"2"` | `nit` | `tiposDocumento`; si tipo `"2"` (NIT) → DV + `.mensajeNit` |
| `"3"` | `razonSocial` | anti-duplicado 500 ms |
| `"4"` | `palabraClave` | anti-duplicado 500 ms |
| `"5"` | `numeroProponente` | — |

El portal envía el valor **tal como lo escribió el usuario**. MUST NOT pad-8 ni pad-15. El DV MUST NOT concatenarse al NIT.

**Rationale**: Clarificación Q3 / FR-008. El ticket TKT-061 aún dice `debounceTime(500)` “para búsqueda por nombre”; la spec lo sustituye.

**Alternatives considered**: Búsqueda al escribir — clarificación lo rechazó; 500 ms en todas las opciones — innecesario en matrícula/NIT/proponente de un solo disparo.

## R7 — Catálogo en `/carrito`; resolver inscrito antes de pedir tipos

**Decision**: Al elegir fila o abrir `/carrito?matricula=`:

1. Si no hay inscrito en memoria **o** la matrícula de la URL difiere → `GET /api/v1/inscritos?matricula=` (`page` 0, un criterio). Conservar matrícula, `esAfiliado`, `estadoProponente`, `razonSocial` (y el resto del inscrito).
2. **Después** → `GET /api/v1/inscritos/{matricula}/certificados`.
3. Sin query y sin memoria → FR-047: orientar a buscar; **cero** llamadas a catálogo.
4. Resolución 200 vacía → CA-01.2 y orientar a buscar; **cero** catálogo.
5. Registro 503 → toast interceptor (CA-01.4 / genérico); **cero** catálogo.

MUST NOT reaplicar RN-09/RN-10 ni mostrar tipos que el servicio no envió. Precios: locale `es-CO`, `Valor c/u $` sin decimales. `+` en la tabla incluye `tipoCertificadoId`, nombre, precio y la **matrícula entonces seleccionada**. MUST NOT “Agregar al carrito”.

**Rationale**: FR-012 / clarificación Q2. Cargar el catálogo a ciegas perdería `esAfiliado` para el POST.

**Alternatives considered**: Confiar solo en el query sin resolver — no hay `esAfiliado`; persistir inscrito en `sessionStorage` — viola FR-016.

## R8 — Carrito mixto; inscrito y líneas son almacenes distintos

**Decision**:

- `ContextoInscritoStore` (signals, `providedIn: 'root'`): inscrito actual. Sustituir al elegir otro. Se pierde al recargar.
- `CarritoStore` (ya TKT-060): ampliar `ItemCarrito` con `tipoCertificadoId`, `precioUnitario`, `matricula`, `razonSocial?`. Operaciones: `agregar`, `actualizarCantidad` (`+` / `-`), `quitar`. `total` = Σ `cantidad * precioUnitario`. Tope = suma de **todas** las cantidades, sin importar matrícula.
- Elegir otro inscrito MUST NOT vaciar el carrito ni pedir confirmación. Cada línea muestra la matrícula (y razón social si se guardó al agregar).
- Mismo `tipoCertificadoId` + misma `matricula` → incrementar cantidad de esa línea (no duplicar fila). Distinta matrícula → línea nueva aunque el tipo coincida.
- MUST NOT descuentos ni badges gratuitos. MUST NOT persistir.

**Rationale**: Clarificación Q1 / FR-016 / FR-018 / FR-022.

**Alternatives considered**: Vaciar al cambiar de inscrito — clarificación lo rechazó; un solo store mezclado — peor cohesión; persistir en sessionStorage — viola FR-022.

## R9 — Liquidación: una matrícula (la actual); líneas sin matrícula

**Decision**: `POST /api/v1/liquidaciones` con:

- `matricula` + `esAfiliado` del inscrito **actualmente** seleccionado (omitir o `false` si no hay dato).
- `solicitante` del formulario (correo obligatorio).
- `lineas[]`: `{ tipoCertificadoId, idServicio, cantidad, descripcion }` — **cero** matrícula por línea. `idServicio` = tarifario TiendaWS copiado del catálogo. Un carrito mixto se liquida igual: el servicio asocia todo a la matrícula actual y consolida tipos repetidos.

MUST NOT invocar flujos 4 / 34 / 35. MUST NOT calcular `fechaLimitePago` (mostrar la del 201). Tras un 201, un segundo “Liquidar” por insistencia = **orden nueva** (no cachear el 201 en silencio). En vuelo: botón disabled; el servicio cubre el doble POST idéntico.

`/liquidacion` no usa query de matrícula. Sin inscrito en memoria (recarga) → FR-047.

**Rationale**: FR-026 / FR-025 / contrato 012.

**Alternatives considered**: Enviar matrícula por línea — el API no la admite; reutilizar el 201 en cliente — viola FR-025; reliquidar si falta URL — viola FR-030.

## R10 — Pasarela vs confirmación $0; feature termina en el redirect

**Decision**:

| Resultado 201 | UI |
|---|---|
| `total > 0` y `urlPasarela` presente | Informar `unidadesCubiertas` / `unidadesConCosto` **solo si vienen** (no inventar); luego `window.location.assign(urlPasarela)`. Feature **termina**. |
| `total > 0` sin `urlPasarela` | Aviso; `GET …/pago-url`; si 200 → redirect; si no → mismo aviso, **no** reliquidar. |
| `confirmacionInmediata` / `total = 0` | Hijo `ConfirmacionComponent` **en** `/liquidacion`: número de orden + pagada / en generación. Sin pasarela. Sin login de afiliado. |

MUST NOT construir la URL ni encriptar `solicitudId`. MUST NOT implementar callback. MUST NOT `sessionStorage` de `solicitudId`. MUST NOT ruta `/liquidacion?solicitudId=`. Si Atrás/bfcache aún tiene el id en memoria → MAY reconsultar `pago-url`. Si se perdió → `/descargas` (ya entregada).

GET `pago-url` 409 + mensaje CA-10.4 → “La orden de pago ha expirado” + CTA de **nueva** liquidación (mismo formulario/carrito).

**Rationale**: Clarificación Q4 / FR-029…035.

**Alternatives considered**: Pantalla de retorno — clarificación la rechazó; `sessionStorage` del id — viola FR-033; `window.open` — sale del patrón de redirect de página.

## R11 — Errores: reutilizar interceptores; mapear 400/422/429/409 en la feature

**Decision**:

| Caso | UI |
|---|---|
| 401 | Interceptor existente → `/login` |
| 503 | Interceptor existente → toast genérico institucional (FR-036 permite el genérico ya definido; no especializar el interceptor con el copy CA-01.4 del API) |
| Búsqueda 200 vacía | Copy CA-01.2 en zona de resultados (no toast de fallo) |
| Catálogo 200 vacío | CA-02.4 + “Nueva Busqueda” → `/buscar-inscritos` (carrito intacto) |
| Catálogo / liquidación 400 | `ErrorMessage` o tooltip de campo; conservar datos |
| Liquidación 422 tope | CA-03.2; conservar carrito y datos |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” (no extender el interceptor) |
| 502 `INTEGRACION_FALLO` | Aviso amigable; conservar; reintentar (tratar como no disponible de negocio, no toast 503) |
| GET pago-url 409 vencida | CA-10.4 + nueva solicitud |
| GET pago-url 503 | Mismo aviso que “URL no disponible”; no reliquidar |
| Validación local | Tooltip de campo; **cero** HTTP |

MUST NOT revelar stack, `correlationId`, nombres SOAP (PUP/Tienda/SHD) ni puertos.

**Rationale**: FR-036 / 009 solo contrató 401 y 503 en el interceptor. Igual criterio que 010.

**Alternatives considered**: Ampliar el interceptor a 422/429/409 — mezclaría toasts globales con mensajes de campo; mostrar el 503 específico de búsqueda en UI aparte — duplicaría el toast ya disparado.

## R12 — TDD, signals, formularios reactivos y extracciones post-verde

**Decision**: Orden Red-Green-Refactor (FR-039). El **orden canónico es `tasks.md`** (Phase 2). Temático:

1. `validacion-criterio.spec.ts` (vacío, NIT letras/>15, matrícula no numérica, DV; sin checksum)
2. `inscritos.service.spec.ts` (200 mapeado; NIT inválido **antes** de HTTP; 503; escribir no dispara — eso es de pantalla)
3. `catalogos.service.spec.ts` (+ `opcionesBusqueda`; fallo → no lista inventada)
4. `carrito.store.spec.ts` ampliado (cantidad/subtotal, quitar, tope 101, matrícula por línea, mixto)
5. `contexto-inscrito` (sustituir inscrito no vacía carrito)
6. `liquidacion.service.spec.ts` (201; 422; sin URL → no construye; pago-url)
7. Specs de pantalla: búsqueda (CA-01.2, paginación, CTA disabled, no al escribir), carrito/catálogo, datos (correo inválido deshabilita Liquidar), confirmación (total 0 / redirect)
8. Refactor: operador anti-duplicado + directiva `[appPreventDoubleClick]`

Estado con `signal` / `computed` (no `BehaviorSubject`). Formularios `ReactiveFormsModule`. Montos `$` sin decimales; fechas `dd/MM/yyyy`. `ng test` (Vitest).

**Rationale**: Constitución VIII; reglas Angular; FR-038 / FR-039 / FR-042.

**Alternatives considered**: Specs después del componente — viola TDD; `@ngrx/signals` para estado de tres pantallas — dependencia innecesaria (009 R7); extraer operador/directiva **antes** del verde — el ticket manda extraer tras ciclos en verde.

## R13 — UI: reutilizar bloques; copy legado; no tocar `/descargas`

**Decision**: Reutilizar `CcbPageHeader`, `CcbStepper` (paso 1/2/3), `CcbSelect` (CVA ya en 010), `CcbResultList` (`totalResultados` = `totalElements` si viene; si no, tamaño de página visible), `ErrorMessage`, `LoadingSpinner`, `CarritoIndicator`, `NotificationService`. Paginación de búsqueda en la feature: “Anterior” / “Siguiente”, `size` 20, `page` 0-based (mismo patrón que 010, distinto size). Filas de inscritos **con** `href` `/carrito?matricula={matricula}` (`proponente` si aplica) y chevron.

Copy exacto **por pantalla**: “Buscar Inscritos”; “RESULTADOS”, “Tipo de certificado”, “Cantidad”, “Valor c/u”, “DETALLE”, “TOTAL”, “Ver detalle”, “Confirmar”, “Nueva Busqueda”, “Adicionar otros certificados”; “Liquidar”, “Atrás”. “Continuar” es alias de “Liquidar”, no un CTA extra. MUST NOT “Agregar al carrito”. MUST NOT “Nombre o razón social” en la tabla de detalle. Ambos CTA de nueva búsqueda → `/buscar-inscritos` **con carrito intacto**.

Términos: enlace subrayado a `https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf`.

MUST NOT tocar `features/descargas`. MUST NOT tema ajeno a CCB.

**Rationale**: FR-045 / FR-046 / guía §6.2, §6.4, §6.5, §10, §12 / ADR-0001.

**Alternatives considered**: Tabla HTML — guía §14; numerador de páginas — inconsistente con 010; cambiar copy — viola FR-045.
