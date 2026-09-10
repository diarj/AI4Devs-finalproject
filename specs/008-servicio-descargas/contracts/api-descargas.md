# Contract: API autenticada de descargas

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

Servicio: `descargas-api` (puerto **8082**). Envelope: `ApiResponse<T>` ([contrato 002](../../002-nucleo-compartido-seguridad/contracts/error-handling.md)).

## Autenticación y CORS

- `Authorization: Bearer <JWT Cognito M2M>` **obligatorio** en las tres rutas de negocio.
- Sin token / token inválido → **401/403**.
- CORS: orígenes `https://*.ccb.org.co` (perfil local puede ampliar según 004); métodos GET, OPTIONS; headers `Authorization`, `Content-Type`, `X-Correlation-Id`; exposed `X-Correlation-Id`.

## Rate limiting

Cupo compartido 100 req/s por IP sobre las tres rutas. Ver [rate-limit.md](./rate-limit.md). Health excluido.

---

## GET `/api/v1/solicitudes`

Historial paginado del solicitante (HU-12 / TKT-020). **No** confundir con `/api/v1/certificadosOrden`.

### Query parameters

| Parámetro | Obligatorio | Descripción |
|---|---|---|
| `tipoDocumento` | Sí | Clase de identificación (`id_clase_identificacion`) |
| `numeroDocumento` | Sí | Documento; se normaliza pad-left a 15 dígitos |
| `page` | No | Página 0-based (default 0) |
| `size` | No | Tamaño (default **10**) |

### 200 OK (con resultados)

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "solicitudId": 12345,
        "fechaSolicitud": "2026-08-01T10:15:00-05:00",
        "tipoCertificado": "Existencia y Representación Legal",
        "matricula": "00012345",
        "estado": "CERTIFICADO_EMITIDO",
        "estadoLegible": "Certificado emitido",
        "archivo": "Sol_12345_67890.zip",
        "disponibleParaDescarga": true,
        "numeroOrden": 67890
      }
    ],
    "page": 0,
    "size": 10,
    "totalElements": 1,
    "mensaje": null
  },
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

- `fechaSolicitud`: ISO-8601 **con offset** de `America/Bogota` (p. ej. `2026-08-01T10:15:00-05:00`), coherente con el corte RN-16. No usar datetime “naive” sin zona.

### 200 OK (sin resultados)

Misma estructura con `content: []`, `totalElements: 0` y:

```json
"mensaje": "No se encontraron solicitudes para el documento ingresado en los últimos 60 días"
```

### Errores

| Condición | HTTP | `error.code` (orientativo) |
|---|---|---|
| Params ausentes/vacíos | 400 | `VALIDACION` |
| Sin JWT | 401/403 | — |
| Rate limit | 429 | ver rate-limit |

**Notas**

- Solo servicios `10`, `19`, `20`.
- Ventana RN-16: últimos 60 días en `America/Bogota`.
- Orden: fecha descendente.
- `estadoLegible` es `ta_estado_grafo.descripcion` del último `sv_trazabilidad.id_item` (paridad SCISP). MUST NOT fallar el listado si el `id_estado` no está en el enum de URL.
- `estado` (nombre de enum) se omite cuando el `id_estado` de catálogo no se reconoce; el distintivo del portal usa `badge-gris` y el texto de catálogo.
- Pagada reconocida sin archivo: `disponibleParaDescarga: false`, `estadoLegible` de proceso de generación (CA-12.3).

---

## GET `/api/v1/descargas/url`

URL temporal al objeto en S3 (HU-13 / TKT-021).

### Query parameters

| Parámetro | Obligatorio | Descripción |
|---|---|---|
| `archivo` | Sí | Nombre/clave en S3 (`sv_cotizaciones.archivo`) |

Ejemplo: `GET /api/v1/descargas/url?archivo=Sol_12345_67890.zip`

### 200 OK

```json
{
  "success": true,
  "data": {
    "url": "https://s3.amazonaws.com/...?X-Amz-Signature=...",
    "expiraEn": "2026-08-11T20:34:00-05:00"
  },
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

- `expiraEn`: ISO-8601 **con offset** (instante absoluto).
- Vigencia: **15 minutos**.
- Autorización: JWT válido + `archivo` existente + estado permitido; **no** se exige documento del solicitante.
- Tras éxito desde CERTIFICADO_EMITIDO → estado DESCARGADA + trazabilidad.
- Desde DESCARGADA → nueva URL sin nueva transición obligatoria.

### Errores

| Condición | HTTP | Notas |
|---|---|---|
| `archivo` ausente/vacío | 400 | `VALIDACION` |
| Estado no permitido | 409 | `CONFLICTO_ESTADO` (`ConflictoEstadoException`; ver error-mapping) |
| Objeto ausente en S3 | 404 | `ARCHIVO_NO_ENCONTRADO`; alerta interna |
| S3 no disponible | 503 | `SERVICIO_NO_DISPONIBLE` |
| Sin JWT | 401/403 | |
| Rate limit | 429 | |

**Prohibido**: devolver el binario; devolver URL pública permanente del bucket.

---

## GET `/api/v1/certificadosOrden`

Certificados por número de orden (HU-17 / TKT-022). API **distinta** del historial.

### Query parameters

| Parámetro | Obligatorio | Descripción |
|---|---|---|
| `numOrden` | Sí | Número de orden / recibo (`dbo.certificados.num_recibo`) |

### 200 OK

```json
{
  "success": true,
  "data": [
    {
      "codVerificacion": "ABCDEFGH123456",
      "cntVerificaciones": 3,
      "cntVerificados": 1
    }
  ],
  "error": null,
  "correlationId": "...",
  "timestamp": "..."
}
```

Orden sin certificados → `data: []` (200). Lectura parcial consistente durante registro del motor.

### Errores

| Condición | HTTP | Notas |
|---|---|---|
| `numOrden` ausente/vacío | 400 | `VALIDACION` |
| Sin JWT | 401/403 | |
| Rate limit | 429 | |

---

## Health (fuera del contrato de negocio)

- `GET /health`, `GET /health/readiness` — públicos, **sin** rate limit de negocio.
