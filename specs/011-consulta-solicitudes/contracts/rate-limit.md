# Contract: Rate limiting — consulta de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Patrón operativo alineado a [008 rate-limit](../../008-servicio-descargas/contracts/rate-limit.md) y [006 rate-limit](../../006-servicio-publico-verificacion/contracts/rate-limit.md), con clave Redis propia.

## Alcance

| Incluido | Excluido |
|---|---|
| `GET /api/v1/inscritos` | `/health`, `/health/**`, `/actuator/health/**` |
| `GET /api/v1/inscritos/{matricula}/certificados` | `DELETE /api/v1/catalogos/cache` |
| `GET /api/v1/catalogos/{tipo}` | Cualquier otra ruta futura (liquidación, etc.) |

## Política

| Parámetro | Valor |
|---|---|
| Capacidad | 100 tokens |
| Refill | 100 tokens / segundo |
| Dimensión | Por IP del cliente |
| Cupo | **Único compartido** entre los tres GET |
| Clave Redis | `rate:solicitudes:{ip}` |
| IP | Primera de `X-Forwarded-For` si existe; si no, remote addr |

## Respuesta al exceder

- HTTP **429 Too Many Requests**
- Header `Retry-After: 1` (segundos; para clientes no browser)
- Cuerpo `ApiResponse` con `error.code` = `RATE_LIMIT_EXCEDIDO` y `error.message` = `Demasiadas solicitudes; reintente más tarde`
- **CORS:** MUST NOT añadir `Retry-After` a `exposedHeaders` (constitución VI: solo `X-Correlation-Id`). El portal usa el mensaje del cuerpo, no el header.

## Fallback

Si Redis o el bucket no están disponibles:

1. **Permitir** la solicitud (fail-open).
2. Registrar WARN/ERROR operativo con `correlationId`.
3. No degradar a rechazo masivo 429/503 por caída del limitador.

## Aislamiento

El exceso de una IP no afecta a otra. El cupo de `solicitudes` es independiente de `descargas` y `verificacion`.
