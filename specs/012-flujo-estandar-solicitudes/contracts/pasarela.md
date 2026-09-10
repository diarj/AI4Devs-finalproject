# Contract: Pasarela de pagos e identificador protegido

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

La pasarela CCB **no se modifica** (`servicioId=36` fijo). Este servicio se adapta: encripta el `solicitudId`, arma la URL de redirect y recibe el callback.

## URL de cobro

Plantilla (host y path base por env `PASARELA_BASE_URL`):

```text
{PASARELA_BASE_URL}?IdServicio=36&{paramId}={token}
```

- `IdServicio=36` es invariante de dominio (MUST NOT parametrizarse a 4/34/35 en este corte).
- `{paramId}` y el formato del `{token}` los define la pasarela; el `PasarelaPagoUrlBuilder` los aísla. El IT de infraestructura confirma el query string real; el API publicado solo expone `urlPasarela` opaca.

Token: `EncriptacionPort.proteger(solicitudId)` → HTTPS a `AWS_ENCRYPT_URL`, timeout **2 s**, CB `encriptacion`. Fallo → HTTP **503** en GET pago-url; orden intacta (grafo 13).

## Callback publicado

`POST /api/v1/pagos/confirmacion`

- **Sin** JWT Cognito y **sin** MAUC.
- Cadena de seguridad local (`permitAll` solo esta ruta) en `solicitudes-api`.
- Fuera del rate limit del canal.
- CSRF ya deshabilitado en `shared-auth`.

### Prueba de autenticidad

Port `PasarelaAutenticidadPort`. Secreto solo en env `PASARELA_CALLBACK_SECRET`. Default de implementación: HMAC-SHA256 del cuerpo crudo; cabecera concreta (p. ej. `X-Pasarela-Firma`) se fija en el IT contra el contrato institucional. Ausente o incorrecta → **401**, log con `correlationId` + IP, **sin** PII, **sin** cambio de estado.

Si la pasarela usa otro esquema (query token, basic), **solo** cambia el adapter.

### Payload (mapeo)

El JSON/form institucional se traduce a:

| Campo de dominio | Uso |
|---|---|
| `solicitudId` y/o `numCotizacion` | Resolver la cotización |
| `numeroRecibo` | `sv_cotizaciones.num_recibo_pago` |

Nombres de campo del wire se documentan en el IT (`PasarelaCallbackControllerTest` / fixture), no en el dominio.

### Semántica (FR-016)

| Estado hallado | HTTP | Persistencia |
|---|---|---|
| Grafo 13, no vencida, sin recibo | 200 | Escribe recibo + estado cotización 6 |
| Ya tiene recibo (PAGADA) | 200 | **No** reescribe recibo ni estado de cotización |
| VENCIDA derivada | 409 | Mensaje `La orden de pago ha expirado` |
| No existe | 404 | — |
| Firma inválida | 401 | — |

Abandonar la pasarela **no** llama a este recurso: la solicitud permanece en grafo 13 hasta el 31-dic.

## Fuera de alcance

- Modificar `servicioId` o el WCF de cobro.
- Ejecutar el reembolso contable (solo alerta CA-16.4).
- Reliquidar tras un 503 de encriptación.
