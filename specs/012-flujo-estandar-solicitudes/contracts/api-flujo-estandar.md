# Contract: API del flujo estándar de solicitudes

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Servicio: `solicitudes-api` (puerto **8081**). Envelope: `ApiResponse<T>` ([contrato 002](../../002-nucleo-compartido-seguridad/contracts/error-handling.md)). Modelo: [data-model.md](../data-model.md). Errores: [error-mapping.md](./error-mapping.md).

## Autenticación y CORS

| Recurso | Credencial |
|---|---|
| `GET /api/v1/solicitantes` | JWT Cognito M2M del **canal** |
| `POST /api/v1/liquidaciones` | JWT Cognito M2M del **canal** |
| `GET /api/v1/solicitudes/{id}/pago-url` | JWT del **canal** |
| `POST /api/v1/pagos/confirmacion` | Prueba institucional de la pasarela ([pasarela.md](./pasarela.md)). **No** JWT de canal ni MAUC |
| `PUT /api/v1/solicitudes/{id}/estado` | JWT cuyo `client_id` **es** `COGNITO_BACKOFFICE_CLIENT_ID` |
| `PUT /api/v1/solicitudes/{id}/devolucion` | Igual que estado |

- Propiedad de backoffice vacía → **403** a cualquier PUT de este corte (fail-closed). Token de canal en PUT → **403** (aunque traiga `solicitudes.admin`). Sin token en recursos de canal/backoffice → **401/403**.
- MAUC no habilita ni sustituye estos recursos.
- CORS: sin cambios respecto a 011 (POST/PUT ya están en `allowedMethods`). MUST NOT añadir `Retry-After` a `exposedHeaders`.

## Rate limiting

Cupo compartido 100 req/s por IP sobre los GET de 011 **más** liquidación y URL de pago. Callback y backoffice excluidos. Ver [rate-limit.md](./rate-limit.md).

---

## GET `/api/v1/solicitantes`

Búsqueda del pagador en WCF Pagos / PUP (`ObtenerDatosCliente`) antes de diligenciar (HU-03 / CA-03.6). El portal MUST NOT invocar SOAP.

```http
GET /api/v1/solicitantes?tipoDocumento=1&numeroDocumento=1234567890
```

`tipoDocumento` y `numeroDocumento` son obligatorios. Si el tipo es NIT, el canal ya concatenó el dígito de verificación al número. Vacío o ausente → **400** `VALIDACION` **antes** de PUP.

### 200 OK

```json
{
  "success": true,
  "data": {
    "tipoDocumento": 1,
    "numeroDocumento": "1234567890",
    "primerNombre": "ANA",
    "segundoNombre": null,
    "primerApellido": "PEREZ",
    "segundoApellido": null,
    "telefono": null,
    "direccion": null,
    "encontrado": true
  }
}
```

`encontrado` es verdadero si PUP devolvió `NumeroIdentificacion` no vacío. Sin hallazgo → **200** con `encontrado: false` y nombres nulos (el canal deja el formulario editable). Timeout / fault PUP → **503**.

---

## POST `/api/v1/liquidaciones`

Liquidación estándar (HU-03 / TKT-032 / RF-03..05, RF-14). Idempotencia en vuelo: [idempotencia.md](./idempotencia.md).

### Cuerpo

```json
{
  "matricula": "12345",
  "esAfiliado": false,
  "solicitante": {
    "tipoDocumento": 1,
    "numeroDocumento": "1234567890",
    "primerNombre": "Ana",
    "segundoNombre": null,
    "primerApellido": "Pérez",
    "segundoApellido": null,
    "correo": "ana@example.com",
    "telefono": null,
    "direccion": null
  },
  "lineas": [
    { "tipoCertificadoId": 1, "idServicio": "01010101", "cantidad": 2, "descripcion": "MATRICULA MERCANTIL" }
  ]
}
```

`esAfiliado` MAY omitirse (se trata como ausente → alerta CA-11.2 si total = $0). `matricula` se normaliza a 8 dígitos. Líneas del mismo tipo se consolidan antes del tope 100. `idServicio` es el **código tarifario** de TiendaWS (obligatorio; 400 si falta). MUST NOT enviarse el id de catálogo como `idServicio`.

### 201 Created — total > $0

```json
{
  "success": true,
  "data": {
    "solicitudId": 1001,
    "total": 55000,
    "numeroOrden": 88001,
    "urlPasarela": "https://pasarela.example/TiendaPagos/VerOrdenPago?IdServicio=36&id=…",
    "confirmacionInmediata": false,
    "unidadesCubiertas": 3,
    "unidadesConCosto": 2,
    "fechaLimitePago": "2026-12-31"
  }
}
```

Si WCF Pagos no trae desglose de ítems, omitir `unidadesCubiertas` y `unidadesConCosto` (o `null`). Si la encriptación falla tras persistir, omitir `urlPasarela`; la orden queda en grafo 13; el canal usa GET pago-url.

### 201 Created — total = $0

Sin `urlPasarela`. `"confirmacionInmediata": true`. Estado de negocio PAGADA (recibo `"0"`).

### Errores

| Condición | HTTP | `error.code` | `error.message` (estable) |
|---|---|---|---|
| Correo ausente/inválido | 400 | `VALIDACION` | campo correo |
| Carrito vacío / cantidad ≤ 0 / `idServicio` ausente | 400 | `VALIDACION` | campo correspondiente |
| Matrícula inválida | 400 | `VALIDACION` | — |
| Suma unidades > 100 | 422 | `REGLA_NEGOCIO` | `El máximo de certificados por transacción es 100` |
| Sin JWT | 401/403 | — | — |
| Rate limit | 429 | ver rate-limit | — |
| WCF Pagos timeout / CB | 503 | `SERVICIO_NO_DISPONIBLE` | — |
| WCF Pagos fault de negocio | 502 | `INTEGRACION_FALLO` | — |

MUST NOT: invocar WCF Pagos si la validación falla; crear cotización si Pagos falla; exigir MAUC; usar servicioId 4/34/35; usar `PUP_WSDL_URL` / `parametrosLiquidarDTO` en este recurso.

El SOAP `RealizarLiquidacion` MUST omitir elementos no asignados (sin `xsi:nil`). Cabecera MUST NOT incluir `ID_SERVICIO`, `NUM_MATRICULA` ni `NUM_PROPONENTE` (solo van en cada ítem). QAS WCF Pagos responde 500 NRE si esos campos de cabecera llegan nulos.

Doble clic **en vuelo** → ambas respuestas 201 con el **mismo** `solicitudId`. POST idéntico **después** de la primera respuesta → **orden nueva**.

---

## GET `/api/v1/solicitudes/{id}/pago-url`

Reconsulta de URL (HU-10 / FR-014). `{id}` = `solicitudId`.

### 200 OK

```json
{
  "success": true,
  "data": { "urlPasarela": "https://…IdServicio=36…" }
}
```

### Errores

| Condición | HTTP | `error.code` | `error.message` |
|---|---|---|---|
| No existe | 404 | `RECURSO_NO_ENCONTRADO` | — |
| VENCIDA (`fecha límite < hoy`, aún grafo 13 sin recibo) | 409 | `CONFLICTO_ESTADO` | `La orden de pago ha expirado` |
| Ya PAGADA / emitida / devuelta | 409 | `CONFLICTO_ESTADO` | — |
| Lambda timeout/falla | 503 | `SERVICIO_NO_DISPONIBLE` | — (estado 13 intacto) |
| Sin JWT / rate limit | 401/403 / 429 | — | — |

MUST NOT reliquidar. MUST NOT exigir job diario para VENCIDA.

---

## POST `/api/v1/pagos/confirmacion`

Callback de pasarela. Contrato de autenticidad y payload: [pasarela.md](./pasarela.md).

| Condición | HTTP | Efecto |
|---|---|---|
| Firma válida, orden en 13 vigente | 200 | Recibo + cotización 6 (PAGADA) |
| Firma válida, ya PAGADA | 200 | Sin duplicar recibo ni reescribir cotización |
| Firma inválida/ausente | 401 | Sin cambio |
| VENCIDA | 409 | Mensaje CA-10.4; sin cobro |
| Orden inexistente | 404 | Sin cambio |

---

## PUT `/api/v1/solicitudes/{id}/estado`

Notificación de PDF (HU-15 / TKT-035). `{id}` = `solicitudId`; el cuerpo trae la orden; MUST coincidir con la cotización de esa solicitud.

### Cuerpo

```json
{
  "archivo": "cert_88001.pdf",
  "numeroOrden": 88001,
  "fechaExpedicion": "2026-08-14T15:00:00-05:00",
  "codigosVerificacion": ["ABC123XYZ45678"]
}
```

`archivo` MUST contener `.`. Cada código MUST ser 14 caracteres `[A-Z0-9]`.

### 200 OK

Estado CERTIFICADO_EMITIDO (grafo 9), archivo en cotización, códigos en `dbo.certificados` (vigencia 60 días), correo encolado/enviado. Segunda llamada con archivo ya asociado → **200** sin duplicar traza, códigos ni correo.

### Errores

| Condición | HTTP |
|---|---|
| Archivo sin `.` / código inválido | 400 `VALIDACION` |
| Orden/solicitud no existe | 404 |
| Sin recibo (no PAGADA) | 409 `CONFLICTO_ESTADO` |
| Sin token | 401 |
| Token de canal / backoffice vacío | 403 |

Fallo SMTP **después** de persistir → 200 de negocio; correo a reintento (CA-15.4). Auditoría API **siempre**.

---

## PUT `/api/v1/solicitudes/{id}/devolucion`

Devolución (HU-16 / TKT-036). Clave de negocio = `num_cotizacion` resuelta desde `{id}`.

### Cuerpo

```json
{ "motivo": "No fue posible generar el certificado" }
```

Motivo obligatorio tras `trim`. Vacío → 400, mensaje `El motivo es obligatorio`.

### 200 OK

Grafo 29, correo con motivo, auditoría. Ya 29 → 200 sin segunda traza ni segundo correo. Total > $0 → alerta `ALERTA_REEMBOLSO` (orden, monto, fecha). Total $0 → sin esa alerta.

### Errores

| Condición | HTTP | `error.message` |
|---|---|---|
| Motivo vacío | 400 | `El motivo es obligatorio` |
| No existe | 404 | — |
| Estado ≠ PAGADA (p. ej. 13, 9, VENCIDA, GENERADA) | 409 | `Solo se pueden devolver solicitudes en estado PAGADA` |
| Auth | 401 / 403 | — |

CA-16.2 prevalece sobre el legado que no exigía PAGADA.
