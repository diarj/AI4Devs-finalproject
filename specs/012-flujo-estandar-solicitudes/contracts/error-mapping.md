# Contract: Mapeo de errores — flujo estándar

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Extiende [002 error-handling](../../002-nucleo-compartido-seguridad/contracts/error-handling.md) y [011 error-mapping](../../011-consulta-solicitudes/contracts/error-mapping.md). Envelope `ApiResponse`.

## Tabla de mapeo

| Caso | HTTP | `error.code` | Origen típico |
|---|---|---|---|
| Correo, carrito, cantidad, matrícula, archivo sin `.`, código ≠ 14, motivo vacío | 400 | `VALIDACION` | Jakarta / `FormatoInvalidoException` |
| No autenticado / token inválido / firma de pasarela inválida | 401 | — | Spring Security o `PasarelaAutenticidadPort` |
| Token de canal en PUT backoffice; `COGNITO_BACKOFFICE_CLIENT_ID` vacío | 403 | — | `BackofficeAccess` |
| Solicitud/orden inexistente | 404 | `RECURSO_NO_ENCONTRADO` | `RecursoNoEncontradoException` |
| No PAGADA al emitir/devolver; ya PAGADA/emitida al pedir URL; VENCIDA al cobrar | 409 | `CONFLICTO_ESTADO` | `ConflictoEstadoException` |
| Más de 100 unidades | 422 | `REGLA_NEGOCIO` | `ReglaNegocioException` |
| Rate limit | 429 | `RATE_LIMIT_EXCEDIDO` | `RateLimitFilter` |
| PUP/Lambda timeout o CB abierto | 503 | `SERVICIO_NO_DISPONIBLE` | `IntegracionTimeoutException` / `IntegracionNoDisponibleException` |
| PUP fault SOAP | 502 | `INTEGRACION_FALLO` | `IntegracionFaultException` |
| Error no controlado | 500 | `ERROR_INTERNO` | Handler genérico |

El fallo SMTP **tras** persistir emisión/devolución **no** es 5xx de negocio: la operación responde 200 y el correo se reintenta.

## Mensajes estables

| Situación | HTTP | `error.message` |
|---|---|---|
| Tope de carrito | 422 | `El máximo de certificados por transacción es 100` |
| Orden no pagada vencida (GET pago-url o callback) | 409 | `La orden de pago ha expirado` |
| Devolver estado ≠ PAGADA | 409 | `Solo se pueden devolver solicitudes en estado PAGADA` |
| Motivo ausente/blanco | 400 | `El motivo es obligatorio` |
| Cupo 100 req/s | 429 | `Demasiadas solicitudes; reintente más tarde` |

Constantes en `MensajesFlujoEstandar` (domain). El portal (TKT-062) MAY mostrarlos tal cual.

## PII en logs

Prohibido registrar documento, NIT, correo o tokens en claro. Usar `correlationId` + `solicitudId` + tipo de operación. Alertas CA-11.2 / CA-16.4: códigos `ALERTA_PAGO_CERO_NO_AFILIADO` y `ALERTA_REEMBOLSO` (esta última con orden, monto y fecha; sin PII).
