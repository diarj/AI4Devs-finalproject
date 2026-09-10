# Contract: Rate limiting servicio de descargas

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

Patrón operativo alineado a [006 rate-limit](../../006-servicio-publico-verificacion/contracts/rate-limit.md), con clave Redis propia del microservicio.

## Alcance

| Incluido | Excluido |
|---|---|
| `GET /api/v1/solicitudes` | `/health`, `/health/**`, `/actuator/health/**` |
| `GET /api/v1/descargas/url` | Cualquier otra ruta del servicio |
| `GET /api/v1/certificadosOrden` | |

## Política

| Parámetro | Valor |
|---|---|
| Capacidad | 100 tokens |
| Refill | 100 tokens / segundo |
| Dimensión | Por IP del cliente |
| Cupo | **Único compartido** entre las tres operaciones |
| Clave Redis | `rate:descargas:{ip}` |
| IP | Primera de `X-Forwarded-For` si existe; si no, remote addr |

## Respuesta al exceder

- HTTP **429 Too Many Requests**
- Header `Retry-After: 1` (segundos)
- Cuerpo alineado a `ApiResponse` cuando sea posible (`error.code` p. ej. `RATE_LIMIT_EXCEDIDO`)
- **CORS:** MUST NOT añadir `Retry-After` a `exposedHeaders` (constitución VI: solo `X-Correlation-Id`)

## Fallback

Si Redis o el algoritmo de bucket no están disponibles:

1. **Permitir** la solicitud (fail-open).
2. Registrar WARN/ERROR operativo.
3. No degradar a rechazo masivo 429/503 por caída del limitador.

## Aislamiento

El exceso de una IP no afecta el cupo de otra IP. El cupo de `descargas` es independiente del de `verificacion`.
