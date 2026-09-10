# Contract: Mapeo de errores — descargas

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

Extiende el contrato base de [002 error-handling](../../002-nucleo-compartido-seguridad/contracts/error-handling.md). Envelope `ApiResponse` con `success=false` y `error.code` / `error.message`.

## Tabla de mapeo

| Caso | HTTP | `error.code` (orientativo) | Origen típico |
|---|---|---|---|
| Validación de entrada (params vacíos/ausentes) | 400 | `VALIDACION` | Jakarta Validation / assert controller |
| No autenticado / token inválido | 401 | — | Spring Security |
| Forbidden (scopes) | 403 | — | Spring Security |
| Archivo no encontrado en S3 / cotización | 404 | `ARCHIVO_NO_ENCONTRADO` | `ArchivoNoEncontradoException` |
| Solicitud/archivo no resoluble | 404 | `RECURSO_NO_ENCONTRADO` | Handler |
| Estado no permite descarga | 409 | `CONFLICTO_ESTADO` | `ConflictoEstadoException` → `GlobalExceptionHandler` |
| Rate limit | 429 | `RATE_LIMIT_EXCEDIDO` | `RateLimitFilter` (+ `Retry-After: 1`) |
| S3 / almacenamiento no disponible | 503 | `SERVICIO_NO_DISPONIBLE` | `AlmacenamientoNoDisponibleException` |
| Error no controlado | 500 | `ERROR_INTERNO` | Handler genérico |

**Decisión de estado inválido**: **409** con `ConflictoEstadoException` y `error.code=CONFLICTO_ESTADO` (handler compartido ya existente). No crear `EstadoInvalidoException`. No usar 400 ni 422 para conflicto de estado de descarga.

## Alertas internas (FR-015)

Cuando el archivo falta en S3:

1. Respuesta al cliente: **404** con mensaje de no disponibilidad temporal (sin detalles de infraestructura).
2. Alerta interna: log estructurado WARN/ERROR con `correlationId`, `solicitudId`, `archivo` + counter Micrometer `descargas.archivo_ausente`.

## Historial vacío

**No es error**: HTTP **200** con lista/página vacía y `mensaje` informativo. No mapear a 404.

## PII en logs

Prohibido registrar documento completo, tokens o URL pre-firmada completa en INFO. Enmascarar cuando sea imprescindible (constitución VII).
