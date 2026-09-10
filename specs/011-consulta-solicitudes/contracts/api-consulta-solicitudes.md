# Contract: API de consulta del servicio de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Servicio: `solicitudes-api` (puerto **8081**). Envelope: `ApiResponse<T>` ([contrato 002](../../002-nucleo-compartido-seguridad/contracts/error-handling.md)).

## Autenticación y CORS

- `Authorization: Bearer <JWT Cognito M2M>` **obligatorio** en los tres GET de negocio.
- `DELETE /api/v1/catalogos/cache`: JWT cuyo `client_id` **es** `COGNITO_BACKOFFICE_CLIENT_ID`. Token de canal → **403** (aunque traiga `solicitudes.admin`). Propiedad vacía → 403 a todos. Tercer cliente → **401**.
- Sin token / token inválido → **401/403**.
- MAUC no habilita ni sustituye estos recursos.
- CORS: orígenes `https://*.ccb.org.co` (localhost:4200 solo no-prd); métodos GET, DELETE, OPTIONS; headers `Authorization`, `Content-Type`, `X-Correlation-Id`; exposed `X-Correlation-Id`.

## Rate limiting

Cupo compartido 100 req/s por IP sobre los tres GET. Ver [rate-limit.md](./rate-limit.md). Health e invalidación excluidos.

## Caché

Ver [cache.md](./cache.md).

---

## GET `/api/v1/inscritos`

Búsqueda en el registro mercantil (HU-01 / TKT-030 / RF-01).

### Query parameters

| Parámetro | Obligatorio | Descripción |
|---|---|---|
| `matricula` | Condicional | Se normaliza a 8 dígitos |
| `nit` | Condicional | Solo dígitos, máx. 15; se normaliza a 15 |
| `razonSocial` | Condicional | |
| `palabraClave` | Condicional | |
| `numeroProponente` | Condicional | |
| `page` | No | **0-based**, default **0**. Se reenvía al registro **sin** convertir. Negativo → 400 |
| `size` | No | Default **20**, máximo **50** |

Al menos un criterio de negocio (tras `trim`) es obligatorio. Campos solo espacios = ausentes.

### 200 OK (con resultados)

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "matricula": "00012345",
        "nit": "900123456",
        "razonSocial": "ACME S.A.S.",
        "estadoMatricula": "Activa",
        "esAfiliado": false,
        "tipoMatricula": "Sociedad",
        "direccion": "Cra 1 # 2-3",
        "estadoProponente": null,
        "numeroProponente": null
      }
    ],
    "page": 0,
    "size": 20,
    "totalElements": 1,
    "mensaje": null
  },
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

`totalElements` puede ser `null` si el registro no lo envía.

### 200 OK (sin coincidencias)

Misma estructura con `content: []` y:

```json
"mensaje": "No se encontraron inscritos con los criterios ingresados"
```

### Errores

| Condición | HTTP | `error.code` | `error.message` (cuando es estable) |
|---|---|---|---|
| Sin criterios / solo espacios | 400 | `VALIDACION` | — |
| NIT no numérico o > 15 | 400 | `VALIDACION` | `El NIT debe contener solo dígitos y máximo 15 caracteres` |
| Matrícula no numérica o > 8 | 400 | `VALIDACION` | — |
| `size` > 50, `size` ≤ 0, `page` < 0 | 400 | `VALIDACION` | — |
| Sin JWT | 401/403 | — | — |
| Rate limit | 429 | ver rate-limit | — |
| Registro caído / timeout 5 s | 503 | `SERVICIO_NO_DISPONIBLE` | `El servicio de búsqueda no está disponible en este momento, intente nuevamente` |

MUST NOT: 404 por “sin resultados”; inventar inscritos; consultar el registro si la validación falla.

---

## GET `/api/v1/inscritos/{matricula}/certificados`

Catálogo web por matrícula (HU-02 / TKT-031). `{matricula}` se normaliza a 8 dígitos.

### Flujo obligatorio

1. Resolver inscrito en el registro (matrícula normalizada).
2. Si no existe → 200 vacío CA-02.4, **sin** Tienda, **sin** cachear como emitible.
3. Si registro caído → 503, **sin** Tienda.
4. Si existe → Tienda `...ConValor` → filtro RN-09 (+ RN-10 si estado 2800/2802) → 200. Cachear resultado filtrado.

### 200 OK (con tipos)

```json
{
  "success": true,
  "data": {
    "tipos": [
      {
        "id": 1,
        "nombre": "MATRICULA MERCANTIL",
        "descripcion": "MATRICULA MERCANTIL",
        "precioUnitario": 12500.00
      }
    ],
    "mensaje": null
  },
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

La lista **nunca** incluye IDs 8, 13, 14, 19–28. Si el inscrito es proponente 2800/2802, **nunca** incluye el ID 7.

### 200 OK (sin tipos emitibles o matrícula inexistente)

```json
"tipos": [],
"mensaje": "No hay certificados disponibles para esta matrícula"
```

### Errores

| Condición | HTTP | `error.code` | Notas |
|---|---|---|---|
| Matrícula inválida | 400 | `VALIDACION` | Sin registro ni Tienda |
| Sin JWT | 401/403 | — | |
| Rate limit | 429 | ver rate-limit | |
| Registro caído / timeout 5 s | 503 | `SERVICIO_NO_DISPONIBLE` | Mensaje CA-01.4; cero llamadas a Tienda |
| Tienda timeout 8 s / CB abierto | 503 | `SERVICIO_NO_DISPONIBLE` | Mensaje CA-02.3; no continuar; no catálogo inventado; MUST NOT filtrar `TiendaWS` |

MUST NOT: 404 para vacío de negocio; cachear 503; 5xx solo porque Redis de certificados esté caído.

---

## GET `/api/v1/catalogos/{tipo}`

Catálogos institucionales (TKT-037 / RF-35). `{tipo}` ∈ `tiposDocumento` | `municipios` | `sedes` | `formasPago` | `opcionesBusqueda` | `opcionesBusquedaEspecial`.

Origen: `tiposDocumento` / `municipios` / `sedes` → JDBC (`ta_*`). `formasPago` / `opcionesBusqueda` / `opcionesBusquedaEspecial` → listas fijas de dominio (cero SQL).

### 200 OK (tipo JDBC, ejemplo `tiposDocumento`)

```json
{
  "success": true,
  "data": [
    { "id": "1", "etiqueta": "Cédula de Ciudadanía" },
    { "id": "2", "etiqueta": "NIT" }
  ],
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

Primera carga (caché fría): lee origen (tabla o dominio) y guarda. Segunda inmediata: desde caché. Redis caído: 200 desde el origen.

### 200 OK (tipos fijos)

`GET /api/v1/catalogos/formasPago`:

```json
"data": [
  { "id": "1", "etiqueta": "Presencial" },
  { "id": "2", "etiqueta": "Electrónico" }
]
```

`GET /api/v1/catalogos/opcionesBusqueda`:

```json
"data": [
  { "id": "1", "etiqueta": "Matrícula" },
  { "id": "2", "etiqueta": "Identificación" },
  { "id": "3", "etiqueta": "Razón Social" },
  { "id": "4", "etiqueta": "Palabra Clave" },
  { "id": "5", "etiqueta": "Proponente" }
]
```

`GET /api/v1/catalogos/opcionesBusquedaEspecial` (no afiliados; **sin** Proponente):

```json
"data": [
  { "id": "1", "etiqueta": "Matrícula/Inscripción" },
  { "id": "2", "etiqueta": "Identificación" },
  { "id": "3", "etiqueta": "Razón Social" },
  { "id": "4", "etiqueta": "Palabra Clave" }
]
```

### Errores

| Condición | HTTP | `error.code` |
|---|---|---|
| `{tipo}` desconocido | 404 | `RECURSO_NO_ENCONTRADO` |
| Sin JWT | 401/403 | — |
| Rate limit | 429 | ver rate-limit |

---

## DELETE `/api/v1/catalogos/cache`

Invalidación interna. **No** consume el cupo de rate limit.

| Credencial | HTTP | Efecto |
|---|---|---|
| JWT con `client_id` = `COGNITO_BACKOFFICE_CLIENT_ID` | 204 | Evict de las seis claves institucionales |
| Token de canal (otro `client_id`, con o sin `solicitudes.admin`) | 403 | Sin evict |
| `backoffice-client-id` vacío | 403 | Fail-closed; sin evict |
| Tercer cliente (ni canal ni backoffice) | 401 | Rechazo de audiencia |
| Sin token | 401/403 | Sin evict |

Tras 204, el siguiente GET de un tipo JDBC vuelve a la tabla; el de un tipo fijo vuelve al dominio.
