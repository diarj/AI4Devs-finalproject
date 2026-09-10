# Data Model — Flujo estándar de solicitudes

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Modelo de aplicación sobre tablas **ya existentes**. **Sin DDL**. Columnas: [MODELO_DATOS_Y_PROCEDIMIENTOS.md](../../docs/MODELO_DATOS_Y_PROCEDIMIENTOS.md) §2, §4.1, §4.3 y spec 005 (`dbo.certificados`).

## Entidades de dominio

### Solicitante

Persona que pide los certificados. Se inserta en `sv_solicitante` en el acto de liquidación.

| Atributo | Columna | Reglas |
|---|---|---|
| `id` | `id_solicitante` | IDENTITY |
| `tipoDocumento` | `id_clase_identificacion` | Obligatorio |
| `numeroDocumento` | `num_id` | Obligatorio; identidad de la clave de idempotencia |
| `primerNombre` / `primerApellido` | `nom1_solicitante` / `ape1_solicitante` | Obligatorios |
| `segundoNombre` / `segundoApellido` | `nom2_*` / `ape2_*` | Opcionales |
| `nombreCompleto` | `nombre_completo` | Concatenado al persistir |
| `correo` | `mail_cliente` | **Obligatorio**, formato email; 400 si ausente/inválido **antes** de WCF Pagos |
| `telefono` / `movil` / `direccion` | `num_telefono` / `num_movil` / `direccion` | Opcionales |
| `esAfiliado` | — (payload, no columna) | Solo para alerta CA-11.2; no se re-resuelve en el registro |

### Carrito / LineaCarrito

No es tabla propia hasta consolidar en preliquidación.

| Atributo | Reglas |
|---|---|
| `tipoCertificadoId` | Obligatorio (id de catálogo; SOAP ítem `ID_SERVICIO_LIQUIDAR`) |
| `idServicio` | Obligatorio; código tarifario TiendaWS (SOAP ítem `ID_SERVICIO`, p. ej. `01010101`); 400 si ausente |
| `cantidad` | Entero **> 0**; ≤ 0 → 400 |
| `descripcion` / `valorUnitario` | Informativos; el **total a cobrar** lo dicta WCF Pagos |

**Invariantes**:

- Carrito vacío → 400, sin WCF Pagos.
- Consolidar líneas del mismo tipo (sumar cantidades) **antes** de validar el tope y de persistir.
- Suma de cantidades ≤ **100** (100 válido; 101+ → 422, texto CA-03.2, sin WCF Pagos).

### Solicitud

Pedido estándar. Tabla `sv_solicitud`.

| Atributo | Columna | Reglas |
|---|---|---|
| `id` | `id_solicitud` | IDENTITY; se expone como `solicitudId` |
| `tipoSolicitud` | `TipoSolicitud` | **1** (estándar) |
| `servicioNegocioVirtual` | `id_servicio_neg_virtual` | **10** |
| `matricula` | `num_matricula` | Pad-left **8** dígitos **antes** de WCF Pagos y de persistir (RN-12) |
| `solicitanteId` | `id_solicitante` | FK |
| `fechaInicio` | `fec_inicio` | Creación |
| `fechaLimitePago` | `fec_finalizacion` | **31-dic del año de creación**, zona `America/Bogota` (RN-03) |
| `numClientePup` | `num_cliente` | Número de cliente PUP si viene; MUST NOT copiar `id_solicitante` aquí |

### Cotizacion

Orden de pago. Tabla `sv_cotizaciones` (PK compuesta `id_solicitud` + `num_cotizacion`).

| Atributo | Columna | Reglas |
|---|---|---|
| `numeroOrden` | `num_cotizacion` | Entero parseado del `NUMERO_SOLICITUD` de WCF Pagos |
| `reciboPago` | `num_recibo_pago` | Vacío = no PAGADA. Callback: recibo institucional. Pago en cero: `"0"` |
| `estado` | `estado` | 4=Proceso (orden generada, total > $0); **6=Aprobada** cuando PAGADA |
| `archivo` | `archivo` | Nombre del PDF; nulo hasta emisión; presencia ⇒ idempotencia CA-15.3 |
| `fecha` | `fecha_cotizacion` | Fecha de liquidación |
| `total` | — (no hay columna de total) | Se retiene del resultado WCF Pagos en la respuesta; no se inventa en catálogo |

**PAGADA** (estado de negocio) = recibo no vacío. No hay `id_estado` de grafo para PAGADA.

### Preliquidacion

Tabla `sv_preliquidacion` **existe** en el esquema institucional. El flujo estándar **MUST NOT** insertarla: el legado C# (`LiquidacionAsync`) no llama `Insertar_svPreliquidacion`. El carrito vive solo en el request SOAP y en la respuesta HTTP. `id_preliquidacion` en QAS **no** es IDENTITY.

### Trazabilidad (grafo)

Tabla `sv_trazabilidad`. Usuario de APIs de backoffice: `'USER_API'`.

| `id_estado` | Nombre | Cuándo se inserta |
|---|---|---|
| 6 | GENERADA | Acto de liquidación (siempre) |
| 13 | ORDEN_PAGO_GENERADA | Acto de liquidación (siempre en este corte) |
| 9 | CERTIFICADO_EMITIDO | Notificación de PDF (si `archivo` aún nulo) |
| 29 | DEVUELTA | Devolución (si último estado ≠ 29) |

VENCIDA **no** genera fila. El pago (recibo) **no** genera un `id_estado` nuevo.

### CodigoVerificacion

Tabla `dbo.certificados` (spec 005). MUST NOT usar `certificados_verificacion` ni la bitácora de verificación deprecada.

| Atributo | Columna | Reglas |
|---|---|---|
| `codigo` | `cod_verificacion` | PK; `^[A-Z0-9]{14}$`; inválido → 400, nada se persiste de códigos |
| `recibo` | `num_recibo` | CHAR(10); del recibo de la cotización |
| `nombreArchivo` | `nom_archivo` | VARCHAR(30); recortar si el nombre de cotización es más largo |
| `fechaCargue` | `fec_cargue` | Expedición |
| `fechaVencimiento` | `fec_vencimiento` | Expedición + **60 días calendario** (RN-01) |
| flags | `ctr_*` | Defaults (no verificado, no anulado, no vencido) |

### Devolucion

No es tabla propia. Acto sobre una PAGADA: traza 29 + auditoría `ta_trazabilidad_api_devolverCertificados` + correo con motivo. Alerta de reembolso solo si el cobro fue > $0 (recibo ≠ `"0"` y total > 0).

### ClaveIdempotenciaLiquidacion

No es tabla. Hash Redis (ver [idempotencia.md](./contracts/idempotencia.md)). Protege **solo** peticiones en vuelo.

## Máquina de estados

```text
                    ┌─────────────┐
                    │  GENERADA 6 │
                    └──────┬──────┘
                           │ mismo acto
                    ┌──────▼──────────────┐
                    │ ORDEN_PAGO_GEN. 13  │
                    └──────┬──────────────┘
           total=0 │       │ callback válido
           recibo  │       │ recibo institucional
           "0"     │       │
                    ┌──────▼──────┐
              ┌─────│   PAGADA    │ (recibo; sin id grafo)
              │     └──────┬──────┘
              │            │ PUT estado (archivo con '.')
              │     ┌──────▼──────────────┐
              │     │ CERTIFICADO_EMIT. 9 │
              │     └─────────────────────┘
              │ PUT devolucion + motivo
              └────► DEVUELTA 29

ORDEN_PAGO_GENERADA + fechaLímite < hoy  ⇒  VENCIDA (solo lectura)
PAGADA / 9 / 29  no vencen el 1-ene.
```

Transiciones inválidas → `ConflictoEstadoException` (409). Reintentos idempotentes (ya PAGADA / ya archivo / ya 29) → éxito sin mutar.

## Validaciones de borde (antes de efectos)

| Regla | HTTP | Persistencia / PUP |
|---|---|---|
| Correo ausente o inválido | 400 | No |
| Carrito vacío o cantidad ≤ 0 | 400 | No |
| Suma cantidades > 100 | 422 | No |
| Matrícula no numérica / > 8 | 400 | No |
| Archivo sin `.` | 400 | No |
| Código ≠ 14 A–Z0–9 | 400 | No códigos |
| Motivo vacío/blanco | 400 | No |
| Orden inexistente | 404 | No |
| No PAGADA al emitir o devolver | 409 | No |
| Orden vencida al pagar | 409 | No cobro |

## Auditoría API (siempre, también en error)

| Tabla | Operación |
|---|---|
| `ta_trazabilidad_api_notificarCertificados` | PUT estado |
| `ta_trazabilidad_api_devolverCertificados` | PUT devolucion (`Orden`, `Observaciones`) |

MUST NOT usar `ta_trazabilidad_api_verificarCertificados`.

## Relaciones

```text
sv_solicitante 1 ──< N sv_solicitud
sv_solicitud   1 ──< N sv_cotizaciones
sv_solicitud   1 ──< N sv_trazabilidad     (6, 13, 9, 29)
sv_cotizaciones.archivo / num_recibo  →  hechos PAGADA / EMITIDO
dbo.certificados N por emisión (códigos)
```

## Fuera de alcance

- Tablas de afiliados, cartas, depósitos, `sv_generacion` (el motor es externo).
- Crear columnas para VENCIDA, total o candidata a reembolso.
- Invocar SP locales o el de códigos en otra BD.
