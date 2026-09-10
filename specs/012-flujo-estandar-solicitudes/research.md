# Research — Flujo estándar de liquidación, pago, emisión y devolución

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Este corte continúa [011-consulta-solicitudes](../011-consulta-solicitudes/plan.md). El Resource Server, CORS, audiencia opt-in de backoffice, `PupSoapAdapter` (TKT-003) y el rate limit del canal ya están entregados. Las aclaraciones de `spec.md` (sesión 2026-08-14) prevalecen sobre TKT-032/033 cuando hay conflicto.

---

## R1 — Layout y cableado (continuar 011)

**Decision**: Seguir los cuatro módulos `solicitudes-*`. Dominio en español en `solicitudes-domain`. Commands/handlers/ports en `solicitudes-application` (Java puro, `@Bean` en `SolicitudesConfig`). JDBC, PUP, Lambda, SMTP, Redis y el filtro de rate limit en `solicitudes-infrastructure`. Controllers en `solicitudes-api`. ArchUnit existente no se relaja.

**Rationale**: Constitución II; mismo patrón que 011/008. TKT-032 nombra `solicitudes-domain`.

**Alternatives considered**: Meter la máquina de estados en `application` — viola invariantes en domain. `@Service` en handlers — 011 ya rechazó eso.

---

## R2 — Máquina de estados vs grafo institucional

**Decision**: El grafo persistido en `sv_trazabilidad.id_estado` de este corte es **solo** 6, 13, 9 y 29.

| Estado de negocio | Cómo se materializa |
|---|---|
| GENERADA | Traza grafo **6** |
| ORDEN_PAGO_GENERADA | Traza grafo **13** (tras 6, mismo acto de liquidación si total > $0) |
| PAGADA | `sv_cotizaciones.num_recibo_pago` no nulo y no vacío + `estado` cotización **6** (Aprobada). **No** hay `id_estado` de grafo para PAGADA |
| CERTIFICADO_EMITIDO | Traza grafo **9** + `sv_cotizaciones.archivo` asociado |
| DEVUELTA | Traza grafo **29** |
| VENCIDA | **Derivado** al leer: último grafo **13**, sin recibo, y `fec_finalizacion` (fecha calendario) **< hoy** en zona `America/Bogota`. MUST NOT insertar traza ni job diario |

Transiciones de dominio (`Solicitud`):

- Liquidación total > $0: `generar()` → 6, `generarOrdenPago()` → 13.
- Liquidación total = $0: mismo 6+13 y, en el mismo acto, `registrarPagoEnCero()` → PAGADA (recibo `"0"`).
- Callback válido / pago en cero: `registrarPago(recibo)` solo desde ORDEN_PAGO_GENERADA (o, para cero, inmediatamente tras generar la orden). Ya PAGADA → no-op idempotente.
- `estaVencida(hoy)` es consulta, no mutación. `marcarVencida()` **no existe**.
- `marcarCertificadoGenerado()` solo desde PAGADA; si ya emitida → no-op.
- `devolver(motivo)` solo desde PAGADA; si ya 29 → no-op.

MUST NOT implementar CREADA ni DESCARGADA (TKT-032 las menciona; el spec no). MUST NOT implementar el `@Scheduled` de vencimientos de TKT-033.

**Rationale**: Clarificaciones Q3 y Assumptions del spec. Constitución: invariantes protegidas por tests.

**Alternatives considered**: Job diario que persista un id de vencimiento — rechazado en spec. Inventar grafo PAGADA — no está documentado.

---

## R3 — Persistencia JDBC atómica (sin SP locales, sin JPA, sin DDL)

**Decision**: Un port `SolicitudPersistenciaPort` (nombres de negocio) implementado con `NamedParameterJdbcTemplate` + `@Transactional` **en infrastructure** (el handler es Java puro: no lleva `@Transactional`). El acto de liquidación escribe, en una sola TX de aplicación:

1. `sv_solicitante` (identity vía `KeyHolder` / `OUTPUT INSERTED`)
2. `sv_solicitud` (`TipoSolicitud=1`, `id_servicio_neg_virtual=10`, `num_matricula` ya pad-8, `fec_finalizacion` = 31-dic del año en curso)
3. Tras Pagos: `sv_solicitud.num_cliente` = `NUMERO_CLIENTE` de WCF (paridad `ActualizarSolicitudAsync(solicitudId, ClienteId)`). MUST NOT copiar `id_solicitante`.
4. `sv_cotizaciones` (`num_cotizacion` de Pagos, estado **4** Proceso si total > $0; estado **6** y recibo `"0"` si total = $0)
5. `sv_trazabilidad` grafo **6** (TX1) y luego **13** (TX2)

MUST NOT insertar en `sv_preliquidacion` ni invocar `Insertar_svPreliquidacion` / `SCISP_Actualizar_PresolicitudDetalle` (el legado C# no los llama; QAS no tiene IDENTITY en `id_preliquidacion`).

Referencia de columnas: [MODELO_DATOS_Y_PROCEDIMIENTOS.md](../../docs/MODELO_DATOS_Y_PROCEDIMIENTOS.md) §2 y §7.1. Reimplementar la lógica de `Insertar_svSolicitante`, `Insertar_svSolicitud`, `Insertar_svCotizaciones`, `Insertar_sv_trazabilidad`. MUST NOT invocar esos SP. MUST NOT copiar el `CATCH`/`return` que traga errores de cotización y trazabilidad.

PUP/WCF Pagos se invoca **después** de TX1 (solicitante + solicitud + grafo 6) y **antes** de TX2 (`num_cliente` + cotización + grafo 13). Si WCF Pagos falla → sin cotización; solicitud GENERADA MAY permanecer. Si la TX2 falla tras Pagos exitoso → rollback local de cotización; el reintento del canal crea una orden nueva (permitido por FR-010).

Emisión y devolución: TX propias (archivo + grafo 9 + `dbo.certificados`; o grafo 29). Auditoría `ta_trazabilidad_api_*` **siempre**, también en error (try/finally, fuera o al final de la TX de negocio). Correo **después** de commit (R11).

**Rationale**: Constitución III; RF-007/FR-012; CA-03.3.

**Alternatives considered**: `@Transactional` en el handler — mete Spring en application. Una TX que englobe el SOAP de 10 s — anti-patrón, lock de conexión. Invocar SP — prohibido.

---

## R4 — Liquidación WCF Pagos (contrato legado, servicio 36)

**Decision**: La liquidación **estándar** MUST usar **WCF Pagos** (`PAGOS_WSDL_URL`, `RealizarLiquidacion(WcfInDtoEntidad objdto, int idSolicitudAplicativo)`), no `PupSoapAdapter` / `parametrosLiquidarDTO` / `PUP_WSDL_URL`. Ese contrato CEA queda para afiliados (`servicioId=4`). Timeout 10 s y CB (instancia `pagos` o reutilizar política COUNT_BASED de 5 fallos).

Mapeo del payload (paridad `ServicioNegocio.LiquidacionAsync` del legado):

- Cabecera: `ID_SERVICIO_LIQUIDAR=36`, `CANTIDAD` = **unidades totales** (no número de líneas), `FECHA_LIMITE_PAGO=YYYY-12-31`, datos completos del solicitante (nombres, tipo/número, correo, dirección, tel; país/municipio MAY ir vacíos). MUST NOT serializar `xsi:nil` ni enviar en cabecera `ID_SERVICIO`, `NUM_MATRICULA` ni `NUM_PROPONENTE` (el legado y SoapUI **omiten** esos elementos; WCF Pagos NRE con `Object reference not set…` si llegan nulos). Campos de solicitante ausentes MAY ir como elemento vacío (`""`), no como `xsi:nil`.
- Ítem: `ID_SERVICIO` = tarifario TiendaWS (`01010101`, **no** el id de catálogo), `ID_SERVICIO_LIQUIDAR` = `certificadoId` numérico, `NUM_MATRICULA`, `NUM_PROPONENTE` = proponente o matrícula si vacío, `CTR_TIPO_CORREO=0`, `CANTIDAD` de la línea. MUST NOT emitir `xsi:nil` en el resto de miembros del mismo DTO (JAXB MUST omitir nulos; `@XmlElement(nillable=true)` está prohibido en el request).
- `idSolicitudAplicativo` = `solicitudId` **real** (persistido en TX1). MUST NOT `numsolicitud=0`.

Resultado: `NUMERO_SOLICITUD`, `TOTAL_LIQUIDACION`, `VALOR_IMPUESTO`, `TotalValorBaseIva`, `CORREO_ELECTRONICO`, `NUMERO_CLIENTE`. El DataContract de salida trae más miembros (`ACTIVO`, `ArrayWcfOutDtoEntidad`, etc.): JAXB MUST ignorarlos (`@XmlAnyElement` en `WcfOutDtoEntidad`); si no, un 200 de Pagos se traduce en 503 por `Unmarshalling Error`. El legado estándar **no** mapea `itemsLiquidados`; `unidadesCubiertas`/`unidadesConCosto` MAY omitirse/nulos.

- `numeroSolicitudOrden` / `NUMERO_SOLICITUD` → `sv_cotizaciones.num_cotizacion` (`int`). Parsear dígitos; si no es numérico → `IntegracionFaultException` (no persistir cotización).

Validaciones **antes** de persistir TX1 y de WCF Pagos: correo, carrito no vacío, cantidades > 0, `idServicio` tarifario presente, tope 100 (tras consolidar por tipo), matrícula pad-8.

Fallo WCF Pagos (timeout / CB / fault) → sin cotización; HTTP 503 o 502. Solicitud GENERADA MAY permanecer.

**Rationale**: FR-006 / CA-03.1 / paridad `CCB.Certificados.ServiciosExternos.Negocio.ServicioNegocio.LiquidacionAsync`. Constitución III 2.0.0 y IV.

**Alternatives considered**: Seguir liquidando contra CEA con `numsolicitud=0` — rechazado (HTTP 500 institucional en QAS). Recalcular cubiertas con precios de catálogo — prohibido.

---

## R5 — Idempotencia de liquidación solo en vuelo

**Decision**: Clave = SHA-256 canónico de `{tipoDocumento, numeroDocumento, correo, matricula8, lineas ordenadas por tipoId+cantidad}`. Redis:

| Clave | Uso |
|---|---|
| `idem:liquidacion:lock:{hash}` | `SET NX` + TTL (default 30 s, ≥ timeout PUP) |
| `idem:liquidacion:result:{hash}` | Resultado JSON del primer éxito, TTL corto (default 10 s) para que los hilos concurrentes lo lean |

Flujo: adquirir lock → liquidar y persistir → escribir result → borrar lock. Si no hay lock: esperar el result (backoff acotado). Si el result existe → devolver el **mismo** `solicitudId`. Tras expirar el result, el mismo payload MUST crear **orden nueva**. Un carrito distinto es otra clave.

Fallback si Redis no está: lock in-process por hash (solo protege hilos del mismo nodo) + log WARN; no tumbar la liquidación.

MUST NOT reutilizar la clave como idempotencia de largo plazo (TKT-032 “segunda llamada idéntica → misma respuesta” queda **restringido** a en-vuelo, per Q4).

**Rationale**: FR-010 / CA-03.5 / clarificación Q4. Constitución V. Réplicas → Redis, no `synchronized` global.

**Alternatives considered**: Tabla de idempotencia (DDL) — prohibido en este corte. Header `Idempotency-Key` — el spec fija la clave de negocio. `@Idempotent` AOP — el ticket lo sugiere como refactor; no es el diseño inicial.

---

## R6 — Encriptación Lambda y URL de pasarela

**Decision**: Port `EncriptacionPort.proteger(solicitudId)` implementado con RestClient, timeout **2 s**, CB `encriptacion` (misma política COUNT_BASED de 5 fallos que PUP). URL y timeout: `integrations.aws-encrypt.url` (ya en YAML) + `integrations.aws-encrypt.timeout-ms` (nuevo, default 2000). Secreto/token de la Lambda solo por env.

`PasarelaPagoUrlBuilder` (infra/config): `{PASARELA_BASE_URL}` + `IdServicio=36` (constante de dominio, no modificable) + identificador protegido. El nombre exacto del query param del token se confirma en el IT contra el contrato institucional; el builder lo aísla. MUST NOT hardcodear host de pasarela.

- POST liquidación total > $0: persistir primero; luego intentar armar URL. Si la Lambda falla, la orden **ya** está en grafo 13; la respuesta 201 **omite** `urlPasarela`; el canal reintenta `GET .../pago-url` (CA-10.3 → 503, estado intacto).
- GET ` /api/v1/solicitudes/{id}/pago-url`: JWT canal; si vencida → 409 + mensaje estable; si ya PAGADA/emitida/devuelta → 409; Lambda caída → 503.

**Rationale**: FR-013..015, constitución IV (timeout 2 s). Separar persistencia de encriptación evita rollback por un fallo de cobro.

**Alternatives considered**: Fallar toda la liquidación si cae Lambda — el spec exige conservar ORDEN_PAGO_GENERADA. Meter la Lambda dentro de la TX JDBC — no.

---

## R7 — Callback de pasarela (prueba institucional, no Cognito)

**Decision**: Recurso publicado `POST /api/v1/pagos/confirmacion`. **No** lleva JWT del canal ni MAUC.

En `solicitudes-api`, un `SecurityFilterChain` adicional (`@Order(HIGHEST_PRECEDENCE)`) con `securityMatcher` **solo** de esa ruta y `permitAll`. JWKS, issuer y CORS de `shared-auth` **no** se reabren. El callback no entra al cupo de rate limit.

Autenticidad: port `PasarelaAutenticidadPort` en application; adapter con secreto `PASARELA_CALLBACK_SECRET` (env). Algoritmo default HMAC-SHA256 del cuerpo; cabecera/query exactos se fijan en el IT. Firma ausente o incorrecta → HTTP **401**, sin cambio de estado, log sin PII.

Cuerpo institucional se mapea a comando de dominio (`solicitudId` y/o `numCotizacion`, `numeroRecibo`). Un callback válido:

- ORDEN_PAGO_GENERADA vigente → recibo + estado cotización 6; HTTP 200. Sin nueva traza de grafo.
- Ya PAGADA (recibo presente) → 200 idempotente, sin reescribir recibo ni estado de cotización.
- VENCIDA derivada → 409, mensaje de expiración, sin cobro.
- Orden inexistente → 404.

**Rationale**: FR-016, constitución VI (callback no es Resource Server del canal). Cadena local evita ensuciar `shared-auth` de descargas/verificación.

**Alternatives considered**: `permitAll` global en `shared-auth` — ensancha otros servicios. API key Cognito en el callback — el spec exige la prueba de la pasarela.

---

## R8 — Pago en cero y alerta CA-11.2

**Decision**: Si `totalLiquidacion == 0`, en el **mismo acto** (R3): recibo `"0"`, cotización 6, confirmación inmediata, **sin** URL ni Lambda. `esAfiliado` viaja en el payload (dato de 011); no se reconsulta el registro ni MAUC.

- `esAfiliado=true` + total 0 → pago en cero, sin alerta.
- `esAfiliado=false` o ausente + total 0 → pago en cero + log estructurado `ALERTA_PAGO_CERO_NO_AFILIADO` (solicitudId, correlationId; **sin** documento/correo) + contador Micrometer. No bloquea.
- Total > 0 → camino pasarela; retransmitir desglose (R4).

`registrarPagoEnCero()` en dominio rechaza total ≠ 0 o estado distinto de “orden ya generada”. No hay endpoint público aislado de pago en cero en este corte (FR-019).

**Rationale**: FR-019..021, Q2, Q5.

**Alternatives considered**: Tabla de alertas (DDL) — no. Bloquear no afiliado — CA-11.2 lo prohíbe. Liquidación servicio 4 — EPIC-05.

---

## R9 — Autorización canal vs backoffice (reuso 011)

**Decision**: Extraer la comprobación de `CatalogosController` a un colaborador de `solicitudes-api` (p. ej. `BackofficeAccess`):

| Recurso | Credencial |
|---|---|
| POST `/liquidaciones`, GET `/solicitudes/{id}/pago-url` | JWT M2M del **canal** |
| PUT `/solicitudes/{id}/estado`, PUT `/solicitudes/{id}/devolucion` | JWT cuyo `client_id` **es** `COGNITO_BACKOFFICE_CLIENT_ID`. Vacío → 403 fail-closed. Token de canal → **403**. Sin token → **401** |
| POST `/pagos/confirmacion` | Prueba de pasarela (R7) |
| Health | Público |

MAUC MUST NOT validarse. Scope `solicitudes.admin` no es regla OR.

**Rationale**: FR-036/037; spec 011 R3.

**Alternatives considered**: Reabrir decoder JWKS — prohibido. API key TKT-051 — otro corte.

---

## R10 — Códigos de verificación en `dbo.certificados`

**Decision**: VO `CodigoVerificacion` en `solicitudes-domain` (no acoplar al módulo `verificacion`). Patrón `^[A-Z0-9]{14}$` (mismo que spec 005 / RN-07). Vigencia = fecha de expedición + **60 días calendario** (`America/Bogota`). INSERT parametrizado en `dbo.certificados` (`cod_verificacion`, `num_recibo`, `nom_archivo`, `fec_cargue`, `fec_vencimiento`). MUST NOT invocar `SCISP_InsertaCodigosVerificacion`.

`nom_archivo` en esa tabla es `VARCHAR(30)` (spec 005); `sv_cotizaciones.archivo` es `nvarchar(256)`. Persistir el nombre completo en la cotización; en `certificados.nom_archivo` recortar a 30 si hace falta (columna legado, sin DDL). Recibo: `CHAR(10)` — recortar/pad según el valor de `num_recibo_pago`.

Idempotencia CA-15.3: si `archivo` ya no es nulo → 200, sin INSERT de códigos, sin segunda traza 9, sin segundo correo. Auditoría API sí.

**Rationale**: FR-025/026, constitución III excepción “hecho ya en tabla local”.

**Alternatives considered**: Reusar la clase de `verificacion-application` — acopla microservicios. Invocar el SP de otra BD — prohibido.

---

## R11 — Correo institucional y reintento sin DDL

**Decision**: Port `NotificacionCorreoPort`. Adapter `JavaMailSender` (`spring-boot-starter-mail`). Host/puerto/credenciales solo por env (`SPRING_MAIL_*` / `SMTP_*`). Destinatario: JDBC reimplementando `SCISP_Obtener_DatosSolicitante` (join cotización–solicitud–solicitante por `id_solicitud` y/o `num_cotizacion`); MUST NOT invocar el SP.

Tras **commit** de emisión o devolución: intentar envío. Si SMTP falla: log, **no** revertir, encolar en Redis lista `email:retry` (payload: tipo, solicitudId, plantilla, correlationId; **sin** correo en claro si se puede resolver de nuevo por id). Worker `@Scheduled` con backoff acotado. Redis caído: log ERROR y reintento in-process acotado; MUST NOT 5xx de negocio por el correo (CA-15.4).

Plantillas: emisión = instrucciones de descarga; devolución = incluye el motivo. Tests: GreenMail.

**Rationale**: FR-027, RN-15, sin esquema nuevo. Deps: [ADR-0006](../../docs/adr/ADR-0006-dependencias-smtp-flujo-estandar.md).

**Alternatives considered**: Tabla outbox (DDL) — fuera de alcance. Fallar la emisión si SMTP cae — CA-15.4 lo prohíbe.

---

## R12 — Alertas operativas (revisión y reembolso)

**Decision**: Sin tablas nuevas.

- CA-11.2: log `ALERTA_PAGO_CERO_NO_AFILIADO` + métrica (R8).
- CA-16.4: si total pagado > $0 (recibo distinto de `"0"` y monto > 0), log `ALERTA_REEMBOLSO` con `num_cotizacion`, monto, fecha de pago + métrica. Total $0 → no alertar. No se transfiere dinero.

**Rationale**: Assumptions del spec (“señal operativa”).

**Alternatives considered**: Expediente en tesorería — fuera de alcance. Columna `candidata_reembolso` — DDL.

---

## R13 — Rate limiting: ampliar el cupo del canal

**Decision**: Misma clave Redis `rate:solicitudes:{ip}`, 100 req/s, fallback permisivo, `Retry-After: 1` no expuesto en CORS. Extender `RateLimitFilter` para incluir además:

- `POST /api/v1/liquidaciones`
- `GET /api/v1/solicitudes/{id}/pago-url`

Siguen **dentro** del cupo los GET de 011. **Fuera**: health, DELETE cache, POST confirmación de pago, PUT estado, PUT devolución.

**Rationale**: FR-043 + assumption “reutiliza el contrato de 011”. Un solo bucket por IP del microservicio.

**Alternatives considered**: Bucket aparte de 100 solo para liquidación — duplica política. Incluir callback/backoffice — el spec los excluye.

---

## R14 — Zona horaria, fecha límite y tope de carrito

**Decision**:

- Zona institucional: `America/Bogota` (igual que verificación).
- `fec_finalizacion` = 31 de diciembre del **año de creación** de la solicitud, fecha calendario (RN-03). Comparar `fechaLímite.toLocalDate() < hoyBogota`.
- Tope = **suma de cantidades** tras consolidar líneas del mismo tipo. 100 exactos = válido. 101+ → `ReglaNegocioException` con texto **"El máximo de certificados por transacción es 100"** → HTTP 422 (`REGLA_NEGOCIO` ya mapeado en `GlobalExceptionHandler`).
- Correo: Jakarta `@Email` + `@NotBlank` en el borde; VO de dominio si el handler se invoca sin controller. 400 `VALIDACION` en el campo, antes de PUP.

**Rationale**: FR-002, FR-003, FR-008, FR-018.

**Alternatives considered**: UTC midnight — puede vencer un día antes en Bogotá. Contar tipos en vez de unidades — contradice el spec.

---

## R15 — Dependencias y configuración nueva

**Decision**: Añadir `spring-boot-starter-mail` y GreenMail según [ADR-0006](../../docs/adr/ADR-0006-dependencias-smtp-flujo-estandar.md) (infrastructure/api según capa). JDBC, Redis, Bucket4j, validation, security ya están. YAML nuevo (no secretos):

```yaml
integrations.aws-encrypt.timeout-ms: ${AWS_ENCRYPT_TIMEOUT_MS:2000}
integrations.pasarela.base-url: ${PASARELA_BASE_URL:}
integrations.smtp: # host/username/password solo ${...}
resilience4j.circuitbreaker.instances.encriptacion: # espejo pup, ventana 5
solicitudes.idempotencia.lock-ttl: ${SOLICITUDES_IDEMPOTENCIA_LOCK_TTL:30s}
solicitudes.idempotencia.result-ttl: ${SOLICITUDES_IDEMPOTENCIA_RESULT_TTL:10s}
```

Secretos: `AWS_ENCRYPT_URL`, `PASARELA_CALLBACK_SECRET`, SMTP. Micrometer timer P95 liquidación < 10 s (RNF-02).

**Rationale**: Constitución I y VII.

**Alternatives considered**: Codificar URL de pasarela en el binario — prohibido.

---

## R16 — Envelope, excepciones y mensajes estables

**Decision**: `ApiResponse<T>`. Excepciones de `shared-kernel` existentes: `ReglaNegocioException` 422, `ConflictoEstadoException` 409, `RecursoNoEncontradoException` 404, integraciones 503/502. `FormatoInvalidoException` → 400 vía `ConsultaExceptionHandler` (ampliar a mensajes de este corte o un advice hermano). Textos en `MensajesFlujoEstandar` (domain):

| Código | Texto |
|---|---|
| CA-03.2 | `El máximo de certificados por transacción es 100` |
| CA-10.4 | `La orden de pago ha expirado` |
| CA-16.2 | `Solo se pueden devolver solicitudes en estado PAGADA` |
| CA-16.3 | `El motivo es obligatorio` |
| FR-043 | `Demasiadas solicitudes; reintente más tarde` |

POST liquidación exitosa → **201**. PUT estado/devolución y callback → **200**. PII prohibida en logs.

**Rationale**: Consistencia 002/011; TKT-032 pide 201 al crear.

**Alternatives considered**: 200 en POST create — menos alineado al ticket y a REST.

---

## Clarificaciones resueltas

Todas las marcas NEEDS CLARIFICATION del Technical Context se cierran con R1–R16. Ninguna queda abierta: el protocolo fino de HMAC/query param de pasarela se **adapta** en el adapter (R6/R7) y se fija en IT, sin bloquear el diseño de dominio.
