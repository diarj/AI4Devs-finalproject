# Contract: Idempotencia

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Tres operaciones idempotentes, con semánticas distintas.

## 1. Liquidación — solo peticiones en vuelo (CA-03.5 / FR-010)

**No** es un `Idempotency-Key` de largo plazo. Tras la primera respuesta **exitosa**, el mismo payload MUST crear una **orden nueva**.

### Clave

SHA-256 canónico de:

- tipo y número de documento del solicitante
- correo
- matrícula **ya** normalizada a 8 dígitos
- líneas del carrito **consolidadas y ordenadas** (`tipoCertificadoId`, `cantidad`)

Un carrito distinto ⇒ otra clave ⇒ otra orden.

### Redis

| Clave | TTL default | Rol |
|---|---|---|
| `idem:liquidacion:lock:{hash}` | 30 s (`SET NX`) | Un solo hilo llama a PUP |
| `idem:liquidacion:result:{hash}` | 10 s | Los concurrentes leen el mismo `solicitudId` |

Tras escribir el result se libera el lock. Cuando el result expira, un POST idéntico es una liquidación nueva.

Redis caído: lock in-process + WARN; no se rechaza la liquidación (fail-open de la coordinación, no del negocio).

### Prueba obligatoria

Dos threads con el mismo payload, la primera aún sin responder → un solo `solicitudId`, una sola llamada PUP, una sola fila de solicitud. Un POST posterior al 201 → otro `solicitudId`.

## 2. Callback de pago ya PAGADA (CA-10.1 reenvío)

Clave natural: la cotización ya tiene `num_recibo_pago` no vacío.

- Primera confirmación válida: escribe recibo + estado cotización 6. MUST NOT insertar fila de grafo.
- Reenvío válido: HTTP **200**, MUST NOT cambiar recibo ni reescribir el estado de cotización.

## 3. Notificación de PDF y devolución (CA-15.3 / CA-16.5)

| Recurso | Señal de “ya aplicado” | Reintento |
|---|---|---|
| PUT estado | `sv_cotizaciones.archivo` no nulo | 200; sin traza 9 extra, sin códigos extra, sin segundo correo |
| PUT devolucion | último `sv_trazabilidad.id_estado` = **29** | 200; sin traza extra, sin segundo correo |

La auditoría `ta_trazabilidad_api_*` SÍ se registra en cada invocación (éxito o error), como el legado.

## Fuera de alcance

- Idempotencia de GET pago-url (es consulta; puede reencriptar).
- Reutilizar orden liquidada como “la misma compra” días después.
- Tabla DDL de claves de idempotencia.
