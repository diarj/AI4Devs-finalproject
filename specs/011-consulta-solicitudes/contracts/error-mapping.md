# Contract: Mapeo de errores — consulta de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Extiende [002 error-handling](../../002-nucleo-compartido-seguridad/contracts/error-handling.md). Envelope `ApiResponse` con `success=false` y `error.code` / `error.message`.

## Tabla de mapeo

| Caso | HTTP | `error.code` | Origen típico |
|---|---|---|---|
| Criterios vacíos, NIT/matrícula inválidos, `page`/`size` inválidos | 400 | `VALIDACION` | `FormatoInvalidoException` / Jakarta Validation |
| No autenticado / token inválido | 401 | — | Spring Security |
| Token de canal en DELETE cache (`client_id` distinto del backoffice, con o sin scope) | 403 | — | Regla backoffice en `solicitudes-api` |
| `{tipo}` de catálogo desconocido | 404 | `RECURSO_NO_ENCONTRADO` | `RecursoNoEncontradoException` |
| Rate limit | 429 | `RATE_LIMIT_EXCEDIDO` | `RateLimitFilter` (`Retry-After: 1`; mensaje `Demasiadas solicitudes; reintente más tarde`) |
| Registro mercantil o TiendaWS no disponible / timeout / CB abierto | 503 | `SERVICIO_NO_DISPONIBLE` | `IntegracionTimeoutException` / `IntegracionNoDisponibleException` |
| Error no controlado | 500 | `ERROR_INTERNO` | Handler genérico |

## Mensajes de negocio que NO son error

| Situación | HTTP | Campo |
|---|---|---|
| Búsqueda sin coincidencias | 200 | `data.mensaje` = CA-01.2 |
| Catálogo vacío / matrícula inexistente | 200 | `data.mensaje` = CA-02.4 |

MUST NOT mapear esos casos a 404.

## Mensaje 429 estable

| Situación | `error.message` |
|---|---|
| Cupo de 100 req/s por IP excedido | `Demasiadas solicitudes; reintente más tarde` |

## Mensajes 503 estables

| Situación | `error.message` |
|---|---|
| Registro mercantil caído o > 5 s (búsqueda **o** resolución previa al catálogo) | `El servicio de búsqueda no está disponible en este momento, intente nuevamente` |
| TiendaWS timeout / CB abierto (inscrito ya resuelto) | `El servicio no está disponible en este momento. Intente más tarde.` |

## PII en logs

Prohibido registrar NIT, documento, tokens o cuerpos completos de inscritos en INFO. Usar `correlationId` + tipo de operación. Constitución VII.
