# Contract: Cliente HTTP — inscritos, catálogo, liquidación y URL de pago

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Contrato de **consumo** desde `portal-certificados`. Servidor canónico:

- Inscritos, catálogo por matrícula, catálogos institucionales: [api-consulta-solicitudes.md](../../011-consulta-solicitudes/contracts/api-consulta-solicitudes.md)
- Liquidación y `pago-url`: [api-flujo-estandar.md](../../012-flujo-estandar-solicitudes/contracts/api-flujo-estandar.md), [error-mapping.md](../../012-flujo-estandar-solicitudes/contracts/error-mapping.md), [idempotencia.md](../../012-flujo-estandar-solicitudes/contracts/idempotencia.md)
- Sesión / interceptores: [client-http.md](../../009-portal-certificados/contracts/client-http.md) — **reutilizar, no reimplementar**

Esta feature **no** publica API.

## Base

- `apiBaseUrl` de environment (dev: `''` → relativo `/api/...` vía proxy).
- Envelope `ApiResponse<T>`: el cliente desenvuelve `data`. MUST NOT mostrar `correlationId` ni stack.
- Headers (interceptores 009): `Authorization: Bearer {token}` si hay sesión; `X-Correlation-Id` de sesión de página.
- HttpClient **solo** en `CatalogosService`, `InscritosService` y `LiquidacionService`.

## Proxy de desarrollo

**Sin cambio** respecto a [010](../../010-portal-historial-descargas/contracts/client-api-historial-descargas.md).

| Pathname | Destino |
|---|---|
| `/api/v1/solicitudes` (sin segmentos extra) | `descargas-api` :8082 |
| `/api/v1/descargas/**` | `descargas-api` :8082 |
| `/api/v1/catalogos/**` | `solicitudes-api` :8081 |
| `/api/v1/inscritos/**` | `solicitudes-api` :8081 |
| `/api/v1/liquidaciones` | `solicitudes-api` :8081 |
| `/api/v1/solicitudes/{id}/pago-url` | `solicitudes-api` :8081 |

MUST NOT relajar CORS en el SPA. Prod: gateway institucional; fuera del alcance de este ticket.

## Operaciones

### 1. Catálogo `opcionesBusqueda`

```http
GET {apiBaseUrl}/api/v1/catalogos/opcionesBusqueda
```

- Cuándo: al cargar `/buscar-inscritos`.
- Éxito (`200`): opciones del `CcbSelect` = `data[]` `{ id, etiqueta }`.
- MUST NOT usar `opcionesBusquedaEspecial`.
- MUST NOT inventar una lista fija si falla.

| HTTP | Acción UI |
|---|---|
| 200 | Rellena “Opciones de Búsqueda”; placeholder “Seleccione” |
| 401 | Interceptor → `/login` |
| 503 | Toast interceptor |
| 404 / 429 / red / 5xx | Aviso institucional; desplegable vacío; MUST NOT buscar inscritos |

### 2. Catálogo `tiposDocumento`

```http
GET {apiBaseUrl}/api/v1/catalogos/tiposDocumento
```

- Cuándo: al cargar `/buscar-inscritos` (campo condicional) y al cargar `/liquidacion`.
- Reutilizar `CatalogosService.listarTiposDocumento()` de 010.
- NIT = `id === "2"` → DV + `.mensajeNit` en búsqueda.
- MUST NOT llamar `municipios`, `sedes`, `formasPago`.

| HTTP | Acción UI |
|---|---|
| 200 | Rellena el `CcbSelect`; placeholder “Seleccione” |
| 401 / 503 | Igual que §1 |
| Fallo | Aviso; desplegable vacío; MUST NOT buscar / liquidar |

### 3. Búsqueda de inscritos

```http
GET {apiBaseUrl}/api/v1/inscritos?{criterio}={valor}&page={page}&size=20
```

- Cuándo: “Buscar Inscritos” con formulario válido, cambio de página con el último criterio exitoso, o resolución de `/carrito?matricula=` (`page` 0, solo `matricula`).
- `{criterio}` ∈ `matricula` \| `nit` \| `razonSocial` \| `palabraClave` \| `numeroProponente` — **uno**.
- `valor` = texto del usuario (sin DV, sin pad). `page` 0-based. `size=20`.
- MUST NOT llamar si el formulario es inválido o el catálogo de opciones no cargó.
- MUST NOT dispararse al escribir.

| HTTP / cuerpo | Acción UI |
|---|---|
| 200 con `content.length > 0` | Lista; N = `totalElements` si viene, si no `content.length` |
| 200 `content` vacío | CA-01.2 (preferir `data.mensaje`) — **no** error técnico; no avanzar |
| 400 | Tooltip / `ErrorMessage` amigable (`error.message` si CA-01.5) |
| 401 | Interceptor → `/login` |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” |
| 503 | Toast interceptor |

Mapeo de fila: ver [data-model.md](../data-model.md). Href: `/carrito?matricula={matricula}` (+ `proponente` si hay número).

### 4. Catálogo de certificados por matrícula

```http
GET {apiBaseUrl}/api/v1/inscritos/{matricula}/certificados
```

- Cuándo: **después** de tener inscrito resuelto (memoria o §3 por query).
- `{matricula}` = valor del inscrito (el servicio normaliza a 8). MUST NOT pad en el cliente.
- MUST NOT llamar sin inscrito resuelto (FR-012 / FR-047).
- MUST NOT filtrar IDs ni inventar precios.

| HTTP / cuerpo | Acción UI |
|---|---|
| 200 `tipos.length > 0` | Tabla **Tipo de certificado** \| **Cantidad**; `Valor c/u $`; `+` / `-` |
| 200 `tipos` vacío | CA-02.4 + “Nueva Busqueda” → `/buscar-inscritos` |
| 400 | `ErrorMessage` amigable |
| 401 | Interceptor → `/login` |
| 429 | `ErrorMessage` de rate limit |
| 503 | Toast interceptor (CA-02.3 / genérico). MUST NOT revelar “TiendaWS” |

### 5. Búsqueda de solicitante (CA-03.6)

```http
GET {apiBaseUrl}/api/v1/solicitantes?tipoDocumento={id}&numeroDocumento={valor}
```

- Cuándo: “Buscar” en `/liquidacion` con tipo y número válidos (y DV si NIT).
- `tipoDocumento` = `id` numérico del catálogo. `numeroDocumento` = texto del usuario; si tipo = NIT, `{numero}{digito}`.
- El servicio invoca `ObtenerDatosCliente` de WCF Pagos / PUP. MUST NOT SOAP en el portal.
- MUST NOT llamar si el formulario de búsqueda es inválido. MUST NOT dispararse al escribir.

| HTTP / cuerpo | Acción UI |
|---|---|
| 200 `encontrado` verdadero | Fase datos; precarga nombres; nombres deshabilitados |
| 200 `encontrado` falso / nombres vacíos | Fase datos; nombres editables (paridad “sin datos”) |
| 400 | Error de campo / aviso; **cero** avance |
| 401 | Interceptor → `/login` |
| 429 | `ErrorMessage` de rate limit |
| 503 | Toast interceptor / aviso; conservar tipo y número |

### 6. Liquidación estándar

```http
POST {apiBaseUrl}/api/v1/liquidaciones
Content-Type: application/json
```

```json
{
  "matricula": "{inscritoActual.matricula}",
  "esAfiliado": false,
  "solicitante": {
    "tipoDocumento": 1,
    "numeroDocumento": "…",
    "primerNombre": "…",
    "segundoNombre": null,
    "primerApellido": "…",
    "segundoApellido": null,
    "correo": "…",
    "telefono": null,
    "direccion": null
  },
  "lineas": [
    { "tipoCertificadoId": 1, "idServicio": "01010101", "cantidad": 2, "descripcion": "MATRICULA MERCANTIL" }
  ]
}
```

- Cuándo: “Liquidar” con formulario válido, carrito ≥ 1 unidad, inscrito en memoria.
- `tipoDocumento` del body = número (`Number(id)` del catálogo).
- `esAfiliado`: copiar del inscrito actual; omitir o `false` si no hay dato.
- MUST NOT enviar matrícula por línea.
- MUST enviar `idServicio` tarifario copiado del catálogo (MUST NOT el id numérico de tipo).
- MUST NOT cachear un 201 para un segundo click **después** del éxito (orden nueva).
- MUST NOT llamar si el correo es inválido.

| HTTP | Acción UI |
|---|---|
| 201 `total > 0` + `urlPasarela` | Mostrar conteos si vienen; `location.assign(urlPasarela)` |
| 201 `total > 0` sin `urlPasarela` | Aviso; §7; no reliquidar en el fallo de §7 |
| 201 `confirmacionInmediata` / `total = 0` | Confirmación en `/liquidacion` (número de orden) |
| 400 | Error en campo; conservar datos |
| 401 | Interceptor → `/login` |
| 422 | CA-03.2; conservar carrito y datos |
| 429 | `ErrorMessage` de rate limit |
| 502 | Aviso amigable; conservar; reintentar |
| 503 | Toast interceptor; conservar; reintentar |

Conservar `solicitudId`, `numeroOrden`, `total`, `fechaLimitePago` **tal cual**. MUST NOT calcular la fecha límite.

### 7. Reconsulta de URL de pago

```http
GET {apiBaseUrl}/api/v1/solicitudes/{solicitudId}/pago-url
```

- Cuándo: 201 sin `urlPasarela`; o Atrás/bfcache con `solicitudId` aún en memoria.
- MUST NOT llamar si no hay `solicitudId` en memoria.
- MUST NOT reliquidar si este GET falla.

| HTTP | Acción UI |
|---|---|
| 200 `{ urlPasarela }` | `location.assign` |
| 409 + “La orden de pago ha expirado” | CA-10.4 + CTA de nueva liquidación |
| 409 otro | Aviso de conflicto; no reliquidar |
| 404 | Aviso; no reliquidar |
| 401 | Interceptor → `/login` |
| 503 / red | Mismo aviso de “URL no disponible”; no reliquidar |

## Prohibiciones del cliente

- MUST NOT `POST /api/v1/pagos/confirmacion` ni simular el cobro.
- MUST NOT PUT estado / devolución.
- MUST NOT GET historial (`/api/v1/solicitudes` exacto) ni `/api/v1/descargas/**` desde esta feature.
- MUST NOT construir la URL de pasarela ni encriptar `solicitudId`.
- MUST NOT pad-left de matrícula/NIT.
- MUST NOT aplicar RN-09 / RN-10.
- MUST NOT HttpClient en componentes.
- MUST NOT persistir carrito, inscrito o `solicitudId` fuera de la memoria de página.
- MUST NOT loguear PII, token ni URL de pasarela completa.
- MUST NOT configurar CORS.
- MUST NOT reimplementar interceptores, guarda, correlation id ni `NotificationService`.
