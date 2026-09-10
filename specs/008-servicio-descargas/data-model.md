# Data Model — Servicio de Descargas (aplicación)

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

Modelo de aplicación sobre el esquema físico existente (`sv_*`, `ta_estado_grafo`, `dbo.certificados`). **Sin DDL nuevo** en esta feature. Detalle físico: [MODELO_DATOS_Y_PROCEDIMIENTOS.md](../../docs/MODELO_DATOS_Y_PROCEDIMIENTOS.md) §2 / §7.6 y [005 data-model](../005-modelo-datos-verificaciones/data-model.md).

## Entidades de dominio / aplicación

### Estado del historial (`ta_estado_grafo`)

El listado (HU-12) se alinea a `SCISP_Obtener_ListadoSolicitudesDescarga`:

- Último `sv_trazabilidad.id_item` por solicitud.
- `INNER JOIN ta_estado_grafo` sobre `trz.id_estado`.
- `estadoLegible` = `ta_estado_grafo.descripcion` (catálogo institucional).
- MUST NOT rechazar ni omitir la fila porque el `id_estado` no exista en un enum de aplicación.

### EstadoSolicitud (enum, solo URL / HU-13)

Ciclo de vida usado al generar URL y, si el `id_estado` coincide, para `disponibleParaDescarga` y el campo opcional `estado` del API.

| Valor | `id_estado` canónico | Disponibilidad descarga | Notas |
|---|---|---|---|
| `CREADA` | 1 | No | |
| `GENERADA` | **6** | No | Grafo institucional |
| `ORDEN_PAGO_GENERADA` | **13** | No | Grafo institucional |
| `PAGADA` | 14 | No | Sin archivo → “En proceso de generación”. En solicitudes no hay nodo de grafo; se deriva del recibo |
| `CERTIFICADO_EMITIDO` | **9** | **Sí** | SP / solicitudes. Alias de lectura **15** (mapeo anterior de descargas) |
| `DESCARGADA` | **16** | **Sí** | Lo escribe este servicio al emitir URL |
| `DEVUELTA` | **29** | No | SP / solicitudes. Alias de lectura **17** |
| `VENCIDA` | 18 | No | Derivada en solicitudes; no se persiste en este corte |

Un `id_estado` de catálogo que no esté en esta tabla se expone en el historial con su descripción y `disponibleParaDescarga=false`. El campo API `estado` se omite.

### SolicitudDescargable (read model / historial)

| Atributo | Origen | Reglas |
|---|---|---|
| `solicitudId` | `sv_solicitud.id_solicitud` | PK de negocio |
| `fechaSolicitud` | `sv_solicitud.fec_inicio` | Orden desc; filtro RN-16; API: ISO-8601 con offset Bogotá |
| `tipoCertificado` | `sv_preliquidacion.descripcion_servicio` (agregado) o equivalente legible | Obligatorio en respuesta |
| `matricula` | `sv_solicitud.num_matricula` | MUST pad-left a 8 dígitos al exponer |
| `estado` | Último `sv_trazabilidad` → `ta_estado_grafo` | Nombre de enum **solo** si el `id_estado` se reconoce (URL). Si no, se omite |
| `estadoLegible` | `ta_estado_grafo.descripcion` | Siempre el texto de catálogo (salvo PAGADA reconocida sin archivo → “En proceso de generación”) |
| `archivo` | `sv_cotizaciones.archivo` | Nullable; clave S3 |
| `numeroOrden` | `sv_cotizaciones.num_cotizacion` | Informativo |
| `disponibleParaDescarga` | Derivado | `true` solo CERTIFICADO_EMITIDO / DESCARGADA |
| `idServicioNegVirtual` | `sv_solicitud.id_servicio_neg_virtual` | Solo 10, 19, 20 en listado |

**Reglas**

- `disponibleParaDescarga == true` solo si el `id_estado` se reconoce como CERTIFICADO_EMITIDO o DESCARGADA. Un id de catálogo no reconocido → fila visible, `disponibleParaDescarga=false`, sin excepción.
- Si estado **PAGADA** (id reconocido) y `archivo` null → `estadoLegible` indica “En proceso de generación” (o equivalente); sin opción de descarga.
- Otros `id_estado` (reconocidos o no) con `archivo` null → `estadoLegible` = `ta_estado_grafo.descripcion` (no el texto de “en generación”); sin opción de descarga.
- Documento del solicitante: pad-left 15 antes de comparar (`sv_solicitante.num_id` / join por `id_solicitante`).
- `fechaSolicitud` al exponer: ISO-8601 con offset `America/Bogota`.

### UrlDescargaTemporal

| Atributo | Tipo | Reglas |
|---|---|---|
| `url` | String | URL pre-firmada S3; nunca permanente/pública |
| `expiraEn` | Instant → ISO-8601 con offset | Vigencia 15 minutos desde emisión |

### CertificadoPorOrden (read model)

| Atributo API | Origen BD | Reglas |
|---|---|---|
| `codVerificacion` | `dbo.certificados.cod_verificacion` | 14 chars negocio |
| `cntVerificaciones` | `cnt_verificaciones` | Contador denormalizado |
| `cntVerificados` | `ctr_verificado` (BIT → 0/1) | Flag legacy “verificado” |

Filtro: `num_recibo = :numOrden` (trim). Sin escritura desde este servicio.

### Trazabilidad (write al descargar)

Al pasar CERTIFICADO_EMITIDO → DESCARGADA:

1. INSERT en `sv_trazabilidad` con nuevo `id_estado` = DESCARGADA, `id_solicitud`, `fec_inicio`.
2. No repetir INSERT en regeneraciones posteriores (estado ya DESCARGADA).

### Solicitante (criterio de consulta)

Identificado solo por `tipoDocumento` (`id_clase_identificacion`) + `numeroDocumento` (pad 15). No se deriva del JWT.

## Relaciones

```text
sv_solicitante 1 ──< N sv_solicitud
sv_solicitud 1 ──< N sv_cotizaciones
sv_solicitud 1 ──< N sv_trazabilidad ──> ta_estado_grafo
sv_solicitud 1 ──< N sv_preliquidacion
dbo.certificados (num_recibo = orden)  — independiente del historial de solicitudes
```

## Validaciones

| Regla | Dónde |
|---|---|
| `tipoDocumento` / `numeroDocumento` obligatorios no vacíos | API (Jakarta) + handler |
| Pad-left documento 15 | Application antes de repo |
| Ventana 60 días `America/Bogota` | Application (parámetro `:fechaDesde`) |
| Servicios IN (10,19,20) | SQL listado |
| `archivo` obligatorio no vacío para URL | API |
| Estado permitido para URL | Domain `registrarDescarga` / handler |
| Objeto existe en S3 | Storage port |
| `numOrden` obligatorio | API |
| Rate limit 100/s/IP | Filter (no dominio) |

## Persistencia (SQL de referencia)

### Historial (concepto — no SP)

```sql
-- Pseudológica: último estado por solicitud + filtro 60 días + pad documento
SELECT s.id_solicitud, s.fec_inicio, s.num_matricula, s.id_servicio_neg_virtual,
       c.num_cotizacion, c.archivo, c.fecha_cotizacion,
       trz.id_estado, eg.descripcion AS estado
FROM dbo.sv_solicitud s
INNER JOIN dbo.sv_solicitante sol ON sol.id_solicitante = s.id_solicitante
INNER JOIN dbo.sv_cotizaciones c ON c.id_solicitud = s.id_solicitud
INNER JOIN dbo.sv_trazabilidad trz ON trz.id_solicitud = s.id_solicitud
INNER JOIN dbo.ta_estado_grafo eg ON eg.id_estado = trz.id_estado
WHERE s.id_servicio_neg_virtual IN (10, 19, 20)
  AND sol.id_clase_identificacion = :tipoDocumento
  AND RIGHT(REPLICATE('0', 15) + LTRIM(RTRIM(sol.num_id)), 15) = :numeroDocumento
  AND s.fec_inicio >= :fechaDesde
  AND trz.id_item = (
      SELECT MAX(t2.id_item) FROM dbo.sv_trazabilidad t2 WHERE t2.id_solicitud = s.id_solicitud
  )
ORDER BY s.fec_inicio DESC
OFFSET :offset ROWS FETCH NEXT :size ROWS ONLY;
```

### Por orden

```sql
SELECT cod_verificacion, cnt_verificaciones, ctr_verificado
FROM dbo.certificados
WHERE LTRIM(RTRIM(num_recibo)) = :numOrden;
```

### Marcar descarga

```sql
INSERT INTO dbo.sv_trazabilidad (id_estado, id_solicitud, fec_inicio, ...)
VALUES (:idEstadoDescargada, :solicitudId, :ahora, ...);
```

## Fuera de alcance

- Invocar `SCISP_Obtener_ListadoSolicitudesDescarga` u otros SP locales de listado.
- SP linked server de matrículas (EPIC-05).
- DDL / Liquibase en `descargas`.
- Generación o modificación de PDFs/ZIPs.
- Stream binario desde el API.
