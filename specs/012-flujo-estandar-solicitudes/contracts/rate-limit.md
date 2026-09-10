# Contract: Rate limiting — canal de solicitudes (extensión 012)

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Extiende [011 rate-limit](../../011-consulta-solicitudes/contracts/rate-limit.md). Misma política, misma clave Redis; se añaden dos paths de canal.

## Alcance

| Incluido (cupo único) | Excluido |
|---|---|
| `GET /api/v1/inscritos` | `/health`, `/health/**`, `/actuator/health/**` |
| `GET /api/v1/inscritos/{matricula}/certificados` | `DELETE /api/v1/catalogos/cache` |
| `GET /api/v1/catalogos/{tipo}` | `POST /api/v1/pagos/confirmacion` |
| `POST /api/v1/liquidaciones` | `PUT /api/v1/solicitudes/{id}/estado` |
| `GET /api/v1/solicitudes/{id}/pago-url` | `PUT /api/v1/solicitudes/{id}/devolucion` |

## Política

| Parámetro | Valor |
|---|---|
| Capacidad | 100 tokens |
| Refill | 100 tokens / segundo |
| Dimensión | Por IP del cliente |
| Clave Redis | `rate:solicitudes:{ip}` |
| IP | Primera de `X-Forwarded-For` si existe; si no, remote addr |

Una IP que agota el cupo en los GET de consulta también ve 429 al liquidar, y viceversa.

## Respuesta al exceder

- HTTP **429**
- Header `Retry-After: 1` (MAY)
- `error.code` = `RATE_LIMIT_EXCEDIDO`
- `error.message` = `Demasiadas solicitudes; reintente más tarde`
- MUST NOT exponer `Retry-After` en CORS `exposedHeaders`

## Fallback

Redis/bucket no disponible → **permitir** (fail-open) + log con `correlationId`. MUST NOT 429/503 masivo por caída del limitador.
