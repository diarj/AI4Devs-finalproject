# Feature Specification: Flujo estándar de liquidación, pago, emisión y devolución

**Feature Branch**: `012-flujo-estandar-solicitudes`

**Created**: 2026-08-14

**Status**: Draft

**Input**: User description: "Implementar el segundo corte del servicio backend de solicitudes (EPIC-04 / TKT-032, TKT-033, TKT-034, TKT-035, TKT-036 / HU-03, HU-10, HU-11, HU-15, HU-16 / RF-03, RF-04, RF-05, RF-06, RF-07, RF-14, RF-31, RF-32, RF-33, RF-34 / RN-01, RN-02, RN-03, RN-07, RN-12, RN-14, RN-15 / RNF-02) en el microservicio `solicitudes` (puerto 8081). Completa el flujo estándar después de la consulta ya entregada (spec 011): carrito de hasta 100 unidades, datos del solicitante (email obligatorio), liquidación contra **WCF Pagos** `RealizarLiquidacion(WcfInDtoEntidad, idSolicitudAplicativo)` (servicioId=36, TipoSolicitud=1, id_servicio_neg_virtual=10) con persistencia de solicitante/solicitud **antes** del SOAP (paridad legado), pasarela si total > $0, pago en cero si total = $0, notificación de PDF generado y devolución de solicitudes PAGADAS. No es búsqueda, catálogo, MAUC, afiliados servicioId=4, SHD, especiales, depósitos ni portal."

## Clarifications

### Session 2026-08-14

- Q: Si la pasarela reenvía un callback de pago válido para una orden ya PAGADA, ¿qué debe hacer el servicio? → A: HTTP 200 idempotente: no cambia estado, no duplica recibo ni reescribe la cotización.
- Q: Cuando el total es > $0 por saldo parcial, ¿de dónde salen las unidades cubiertas y las unidades con costo? → A: Del resultado de la liquidación institucional: este servicio retransmite el desglose; MUST NOT calcularlo con precios de catálogo.
- Q: ¿Cómo se materializa el estado VENCIDA si el grafo no documenta un id para vencimiento? → A: No se persiste: se deriva solo de “fecha límite < hoy” al leer o al intentar pagar; el job diario no es obligatorio.
- Q: Después de una liquidación ya respondida con éxito, si llega el mismo payload, ¿qué debe ocurrir? → A: Solo protege peticiones concurrentes en vuelo; el POST posterior crea una orden nueva.
- Q: Tras un fallo de WCF Pagos, ¿qué filas locales MAY quedar? → A: Solicitante + solicitud + grafo **6** MAY permanecer (paridad legado). MUST NOT crearse cotización. El reintento crea una **orden nueva**. MUST NOT usarse el WCF CEA de afiliados (`PUP_WSDL_URL`) para servicio 36.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Liquidar un carrito de certificados estándar (Priority: P1) 🎯 MVP

Como solicitante público, quiero seleccionar certificados (hasta 100 unidades), diligenciar mis datos —con un correo válido y obligatorio— y liquidar la solicitud, para obtener una orden de pago con fecha límite el 31 de diciembre del año en curso.

**Why this priority**: Es el valor central de HU-03 / TKT-032 / RF-03 a RF-05 / RF-14. Sin liquidación no hay pasarela (US2), pago en cero (US3), emisión (US4) ni devolución (US5). El portal (TKT-062) consume este contrato; no se implementa aquí la pantalla.

**Independent Test**: Con un carrito válido (cada línea con `idServicio` tarifario TiendaWS y `tipoCertificadoId`) y datos de solicitante correctos, liquidar y verificar que quedan registrados solicitante, solicitud, grafo 6, luego una línea por tipo, orden y grafo 13, y que la respuesta incluye número de orden y total. Con más de 100 unidades, verificar rechazo sin liquidar. Con correo inválido, verificar rechazo de validación sin liquidar. Con fallo de WCF Pagos, verificar que **no** queda cotización y que se puede reintentar. Con doble envío idéntico **en vuelo**, verificar una sola orden; con el mismo payload **después** de la respuesta, verificar una orden nueva.

**Acceptance Scenarios**:

1. **Given** un inscrito identificado (spec 011), un carrito de 3 certificados para la matrícula `00012345` (suma de unidades ≤ 100, cada línea con `idServicio` tarifario p. ej. `01010101` y `tipoCertificadoId`) y datos de solicitante con correo válido, **When** el canal confirma, **Then** el sistema (1) persiste solicitante + solicitud (`TipoSolicitud=1`, `id_servicio_neg_virtual=10`) + grafo **6** y cierra esa TX; (2) invoca **WCF Pagos** `RealizarLiquidacion(WcfInDtoEntidad, idSolicitudAplicativo)` con `servicioId=36`, cabecera `CANTIDAD` = unidades totales, ítem `ID_SERVICIO` = tarifario, `ID_SERVICIO_LIQUIDAR` = `certificadoId`, `NUM_PROPONENTE` = proponente o matrícula; (3) persiste `num_cliente` (NUMERO_CLIENTE de Pagos) + cotización + grafo **13**. MUST NOT escribir `sv_preliquidacion`. MUST NOT usarse `PUP_WSDL_URL` / `parametrosLiquidarDTO` ni `numsolicitud=0`. La matrícula MUST normalizarse a 8 dígitos **antes** de persistir y de liquidar (RN-12). La fecha límite de pago MUST ser el **31 de diciembre del año en curso** (RN-03 / RF-14). El estado de negocio resultante con total > $0 es **ORDEN_PAGO_GENERADA** (grafo **13**). La respuesta incluye al menos `solicitudId`, total, número de orden y, si aplica, URL de pasarela (CA-03.1).
2. **Given** un carrito cuya suma de unidades es **101 o más**, **When** se intenta liquidar, **Then** el sistema rechaza con HTTP **422**, mensaje **"El máximo de certificados por transacción es 100"** (RN-02 / CA-03.2) y MUST NOT invocar WCF Pagos ni persistir solicitud, cotización ni líneas.
3. **Given** un carrito y datos válidos, **When** WCF Pagos falla (tiempo agotado o fault SOAP), **Then** el sistema MUST NOT crear cotización. Solicitante + solicitud + grafo **6** MAY permanecer (paridad legado). Responde de forma que el canal pueda reintentar sin perder los datos ya ingresados (el reintento crea orden nueva). El incidente MUST quedar trazable por `correlationId`. MUST NOT inventarse una orden (CA-03.3).
4. **Given** un correo con formato inválido (p. ej. `usuario@`) o ausente, o una línea **sin** `idServicio` tarifario, **When** se intenta liquidar, **Then** el sistema valida **antes** de invocar WCF Pagos, responde HTTP **400** con error en el campo correspondiente y MUST NOT continuar (CA-03.4).
5. **Given** dos confirmaciones idénticas **en vuelo** (doble clic o reintento concurrente del mismo payload: misma identidad de solicitante, misma matrícula y mismas líneas de carrito, la primera aún sin responder), **When** se procesan ambas, **Then** solo la primera liquida; la segunda retorna **la misma** respuesta (mismo `solicitudId`, mismo número de orden) sin duplicar registros ni una segunda liquidación institucional (CA-03.5). **Given** que la primera ya respondió con éxito, **When** llega un POST idéntico posterior, **Then** MUST crearse una **orden nueva** (no se reutiliza la clave).
6. **Given** un carrito vacío, una línea con cantidad menor o igual a 0, o falta de credenciales válidas del canal, **When** se invoca la liquidación, **Then** carrito vacío o cantidad inválida → HTTP **400** en el campo correspondiente, **sin** liquidar; sin credenciales → HTTP 401/403. MAUC MUST NOT exigirse ni validarse en esta operación.

---

### User Story 2 - Pagar la orden por la pasarela electrónica (Priority: P1)

Como solicitante que ya obtuvo una orden con total mayor a $0, quiero pagar en la pasarela electrónica de la CCB, para que mi solicitud quede PAGADA y el motor de generación pueda emitir el certificado.

**Why this priority**: Cumple HU-10 / TKT-033 / RF-06. Es el camino de cobro del flujo estándar. Sin pago confirmado no hay emisión (US4) ni devolución con reembolso (US5).

**Independent Test**: Con una orden ya liquidada y total > $0, obtener la URL de pago y verificar que incluye el identificador de solicitud protegido; confirmar un callback válido y verificar estado PAGADA (recibo + cotización 6, **sin** nueva fila de grafo); reenviar el mismo callback válido y verificar 200 sin duplicar recibo ni reescribir cotización; abandonar el pago y verificar que la orden sigue vigente hasta el 31-dic; simular encriptación no disponible y verificar 503 sin perder la orden; consultar o intentar pagar **después** del 31-dic y verificar que se trata como VENCIDA (derivado de la fecha límite) sin exigir un proceso diario previo.

**Acceptance Scenarios**:

1. **Given** una liquidación exitosa con total > $0 y número de orden, **When** el sistema prepara el cobro, **Then** encripta el identificador de solicitud (tiempo máximo **2 segundos**) y entrega la URL de la pasarela CCB con servicio de negocio **36** (no modificable). Tras un **callback de pago válido**, la solicitud pasa a **PAGADA**: se registra el recibo de pago y la cotización queda en estado **Aprobada (6)**. MUST NOT insertarse una nueva fila en `sv_trazabilidad` (no hay `id_estado` de grafo para PAGADA) (CA-10.1 / RF-06).
2. **Given** que el solicitante fue enviado a la pasarela, **When** cierra o cancela sin pagar, **Then** la solicitud permanece en **ORDEN_PAGO_GENERADA** (grafo **13**) con fecha límite el **31 de diciembre del año en curso**, y puede retomar el pago después sin reliquidar (CA-10.2).
3. **Given** una orden ya liquidada, **When** el servicio de encriptación del identificador no responde en 2 segundos o falla, **Then** el sistema responde HTTP **503**, la solicitud **no pierde** el estado **ORDEN_PAGO_GENERADA** y el incidente queda registrado. El solicitante puede reintentar el pago **sin** volver a liquidar (CA-10.3).
4. **Given** una orden en **ORDEN_PAGO_GENERADA** cuya fecha límite ya pasó (p. ej. generada en noviembre, consultada o cobrada el **2 de enero** del año siguiente), **When** se pide la URL de pago o llega un callback, **Then** el sistema la trata como **VENCIDA** **derivando** `fecha límite < hoy` (zona horaria institucional), comunica **"La orden de pago ha expirado"** y MUST NOT aceptar el cobro ni persistir un estado de grafo nuevo. MUST NOT exigirse un job diario previo para que el rechazo aplique (CA-10.4). El canal puede ofrecer una **nueva** solicitud con los mismos datos (la pantalla es TKT-062).
5. **Given** un callback de pago **inválido** (prueba de autenticidad ausente o incorrecta), **When** se recibe la confirmación, **Then** el sistema responde HTTP **401**, MUST NOT cambiar el estado y MUST registrar el intento.
6. **Given** una orden **ya PAGADA** y un callback de pago **válido** reenviado por la pasarela, **When** se recibe la confirmación, **Then** el sistema responde HTTP **200** idempotente: MUST NOT cambiar el estado, MUST NOT duplicar el recibo de pago ni reescribir el estado de cotización (mismo patrón que CA-15.3 y CA-16.5).
7. **Given** que faltan credenciales válidas del canal, **When** se pide la URL de pago, **Then** se rechaza con HTTP 401/403. El callback de la pasarela MUST autenticarse con la **prueba de autenticidad institucional de la pasarela**, no con el token del canal ni con MAUC.

---

### User Story 3 - Registrar pago en cero cuando el total es $0 (Priority: P1)

Como solicitante cuya liquidación institucional resulta en total $0 (beneficio de afiliado ya aplicado por la liquidación estándar o descuento completo), quiero que el sistema registre el pago en cero sin pasarela, para que la solicitud quede PAGADA de inmediato.

**Why this priority**: Cumple HU-11 / TKT-034 / RF-07 / RN-14. Es el único camino de cobro cuando no hay monto. Este corte **no** implementa el flujo de afiliados con liquidación servicio **4** ni MAUC (EPIC-05); sí aplica RN-14 sobre el resultado de la liquidación estándar (servicio **36**).

**Independent Test**: Liquidar un carrito cuyo total institucional es $0 y verificar PAGADA, bitácora y respuesta **sin** URL de pasarela. Liquidar con `esAfiliado` falso o ausente y total $0 y verificar que no se bloquea y queda una alerta de revisión. Liquidar con `esAfiliado=true` y total $0 y verificar pago en cero **sin** esa alerta. Liquidar con saldo parcial (total > $0 y desglose en el resultado institucional) y verificar redirección por el resto y que las unidades cubiertas/con costo coinciden con ese resultado, no con un recálculo de catálogo.

**Acceptance Scenarios**:

1. **Given** una liquidación estándar cuyo total institucional es **$0**, **When** el sistema recibe ese total, **Then** registra el pago en cero **automáticamente**, la solicitud pasa a **PAGADA**, se registra la bitácora y la respuesta MUST NOT incluir URL de pasarela; MUST indicar confirmación inmediata (p. ej. `confirmacionInmediata: true`) (CA-11.1 / RN-14).
2. **Given** una liquidación cuyo total institucional es **$0** y el payload trae `esAfiliado=false` o **omite** el indicador, **When** el sistema evalúa el pago en cero, **Then** **no bloquea**: registra el pago en cero, deja una **alerta para revisión** (trazable en operación, sin PII en claro) y MUST NOT exigir intervención humana ni MAUC (CA-11.2). **Given** `esAfiliado=true` y total $0, **When** se registra el pago en cero, **Then** MUST NOT exigirse esa alerta de revisión por no afiliado.
3. **Given** que el beneficio cubre solo parte de las unidades (p. ej. 3 de 5) y el total institucional es **> $0**, **When** concluye la liquidación, **Then** el sistema MUST NOT registrar pago en cero; entrega URL de pasarela por el **monto restante** e informa `unidadesCubiertas` y `unidadesConCosto` **tal como vienen en el resultado de la liquidación institucional** (CA-11.3). MUST NOT recalcular esas cantidades con precios de catálogo ni con una fórmula local. Si el resultado no trae desglose, MUST NOT inventar conteos: se redirige a pasarela por el total y esos campos MUST omitirse o ir nulos.

---

### User Story 4 - Notificar que el certificado PDF está listo (Priority: P1)

Como motor de generación (backoffice), quiero avisar que el PDF ya está almacenado y listo, para que la solicitud pase a CERTIFICADO_EMITIDO, se registren los códigos de verificación y el solicitante reciba un correo con instrucciones de descarga.

**Why this priority**: Cumple HU-15 / TKT-035 / RF-31, RF-32, RF-33 / RN-01, RN-07, RN-15. Es el contrato que el motor de generación necesita para cerrar el ciclo. Sin este aviso el portal de descargas no tiene certificado emitido.

**Independent Test**: Con una solicitud PAGADA, notificar PDF listo (nombre con extensión, orden, códigos de 14 caracteres) y verificar estado emitido, códigos con vigencia de 60 días, correo enviado y HTTP 200. Repetir la misma notificación y verificar 200 sin duplicar traza ni correo. Notificar una orden inexistente o no pagada y verificar 404/409 sin cambios. Simular correo caído y verificar que el estado y los códigos sí quedan. Sin credencial de backoffice, verificar 401.

**Acceptance Scenarios**:

1. **Given** una solicitud **PAGADA** (recibo de pago registrado), un nombre de archivo **con extensión** (contiene `.`), número de orden y uno o más códigos de verificación de **14 caracteres alfanuméricos**, **When** el motor notifica `PUT /api/v1/solicitudes/{id}/estado`, **Then** el sistema asocia el archivo a la cotización, registra bitácora en estado **CERTIFICADO_EMITIDO** (grafo **9**), persiste los códigos en el registro institucional de códigos (`dbo.certificados`) con vigencia de **60 días calendario** desde la expedición (RN-01, RN-07), envía correo al solicitante (RN-15) y responde HTTP **200** (CA-15.1). MUST NOT invocarse el procedimiento legado de inserción de códigos en otra base.
2. **Given** un `solicitudId` u orden que no existe, **When** se notifica, **Then** HTTP **404**, sin modificar registros. **Given** una orden **sin** recibo de pago (no PAGADA), **When** se notifica, **Then** HTTP **409**, sin modificar registros. Ambos casos MUST auditarse (CA-15.2). El nombre de archivo sin `.` MUST rechazarse con validación (HTTP **400**).
3. **Given** una solicitud que **ya** tiene archivo asociado / estado **CERTIFICADO_EMITIDO**, **When** llega una segunda notificación idéntica (reintento del motor), **Then** HTTP **200** idempotente: MUST NOT duplicar bitácora, MUST NOT insertar códigos de nuevo y MUST NOT enviar un segundo correo (CA-15.3).
4. **Given** que la persistencia de estado, archivo y códigos ya concluyó y el correo institucional no está disponible, **When** se intenta notificar al solicitante, **Then** la operación de negocio **queda confirmada** (el certificado es descargable), el fallo de correo se registra y el envío se **encola para reintento**. MUST NOT revertirse el estado por fallo de correo (CA-15.4).
5. **Given** una petición sin credenciales de backoffice o con credenciales inválidas, **When** se notifica, **Then** HTTP **401**, MUST NOT procesarse y el intento MUST registrarse con la IP de origen (CA-15.5). Un token del canal (aunque traiga un alcance de administración) MUST recibir HTTP **403**. Se reutiliza la audiencia opt-in de backoffice de spec 011 (`client_id` = identificador de backoffice). Si ese identificador está vacío → 403 para todos (fail-closed).

---

### User Story 5 - Devolver una solicitud pagada que no se pudo generar (Priority: P2)

Como operador de backoffice, quiero devolver una solicitud PAGADA indicando el motivo, para informar al solicitante y, si hubo cobro, alertar a finanzas de un posible reembolso.

**Why this priority**: Cumple HU-16 / TKT-036 / RF-34. No es el happy path, pero desbloquea el cierre operativo cuando el motor no puede emitir. Puede entregarse después de US4; depende de solicitudes PAGADAS.

**Independent Test**: Devolver una PAGADA con motivo y verificar estado DEVUELTA, bitácora, correo con motivo y HTTP 200. Devolver una no pagada y verificar 409. Omitir el motivo y verificar 400. Devolver una ya devuelta y verificar 200 sin segunda traza. Devolver una pagada con total > $0 y verificar alerta de reembolso.

**Acceptance Scenarios**:

1. **Given** una solicitud en estado **PAGADA** y un motivo no vacío, **When** el backoffice invoca `PUT /api/v1/solicitudes/{id}/devolucion`, **Then** el sistema pasa a **DEVUELTA** (grafo **29**), registra bitácora y auditoría, envía correo al solicitante **incluyendo el motivo** y responde HTTP **200** (CA-16.1). Si el recurso recibe el identificador de solicitud, MUST resolverse la orden asociada (`num_cotizacion`); la clave de negocio de la devolución es la orden.
2. **Given** una solicitud en estado distinto de **PAGADA** (p. ej. GENERADA, ORDEN_PAGO_GENERADA, CERTIFICADO_EMITIDO o VENCIDA), **When** se intenta devolver, **Then** HTTP **409** con **"Solo se pueden devolver solicitudes en estado PAGADA"** y MUST NOT cambiar el estado (CA-16.2). Esta regla de producto **prevalece** sobre el legado que no exigía PAGADA.
3. **Given** una devolución sin campo `motivo` o con motivo vacío o solo espacios, **When** se valida, **Then** HTTP **400** indicando que **el motivo es obligatorio** (CA-16.3).
4. **Given** una solicitud PAGADA con total > $0 (cobro por pasarela), **When** se devuelve, **Then** además de DEVUELTA se marca como **candidata a reembolso**, se conserva el monto pagado y se genera una **alerta para el equipo de finanzas** con número de orden, monto y fecha de pago (CA-16.4). Si el total fue $0, MUST NOT generarse alerta de reembolso.
5. **Given** una orden **ya** en estado **DEVUELTA** (grafo **29**), **When** llega una segunda devolución, **Then** HTTP **200** idempotente, **sin** segunda traza ni segundo correo (CA-16.5).
6. **Given** que faltan credenciales de backoffice, **When** se invoca la devolución, **Then** HTTP **401**; con token del canal → HTTP **403**. Misma audiencia opt-in de spec 011 que US4. Toda invocación (éxito o error) MUST auditarse.

---

### Edge Cases

- ¿Qué ocurre si la matrícula llega sin ceros a la izquierda al liquidar? → Se normaliza a 8 dígitos antes de persistir y de liquidar (RN-12).
- ¿Qué ocurre si el carrito tiene exactamente 100 unidades? → Es válido; se liquida.
- ¿Qué ocurre si el carrito tiene 101 unidades (varias líneas cuya suma supera 100)? → HTTP 422, mensaje CA-03.2, sin liquidar. El tope es la **suma de cantidades**, no el número de tipos.
- ¿Qué ocurre si hay dos líneas del mismo tipo? → El dominio consolida cantidades del mismo tipo **en memoria** (tope 100) antes de WCF Pagos; MUST NOT persistirse en `sv_preliquidacion`. Si tras consolidar se supera 100, 422.
- ¿Qué ocurre con cantidad ≤ 0 o carrito vacío? → HTTP 400, sin liquidar.
- ¿Qué ocurre con correo ausente o mal formado? → HTTP 400 en el campo, sin liquidar (CA-03.4).
- ¿Qué ocurre si el servicio de liquidación institucional (WCF Pagos) falla a mitad de la operación? → MUST NOT crearse cotización. Solicitante + solicitud + grafo **6** MAY permanecer (paridad legado). El canal reintenta y MAY obtener una orden nueva (CA-03.3). El error vive en logs con `correlationId`.
- ¿Qué ocurre si WCF Pagos responde OK y la persistencia de cotización falla? → Rollback de la **segunda** TX JDBC; log con `correlationId`; el canal reintenta y MAY obtener una orden nueva (FR-010). Este corte MUST NOT compensar/anular la orden en WCF Pagos.
- ¿Qué ocurre con doble clic / dos peticiones idénticas **en vuelo**? → Una sola liquidación institucional y el mismo `solicitudId` (CA-03.5). Un POST idéntico **después** de la primera respuesta exitosa MUST crear una **orden nueva**; MUST NOT reutilizarse la clave. Un carrito distinto también MUST crear una orden nueva.
- ¿Qué ocurre si el total > $0 y la encriptación del identificador cae **en el POST de liquidación**? → HTTP **201** **sin** `urlPasarela`; la orden queda en **ORDEN_PAGO_GENERADA**; el canal reconsulta `GET .../pago-url`.
- ¿Qué ocurre si la encriptación cae en **GET pago-url**? → HTTP **503**; la orden permanece en **ORDEN_PAGO_GENERADA**; se reintenta la URL de pago, no la liquidación (CA-10.3).
- ¿Qué ocurre si el usuario abandona la pasarela? → Sigue en grafo **13** hasta el 31-dic (CA-10.2).
- ¿Qué ocurre el 1 de enero (o después) con una orden no pagada del año anterior? → Se trata como **VENCIDA** al leer o al intentar pagar, porque `fecha límite < hoy`; mensaje **"La orden de pago ha expirado"**; no se cobra ni se escribe un id de grafo de vencimiento. Un job diario MUST NOT ser requisito para este comportamiento (CA-10.4).
- ¿Qué ocurre con un callback de pasarela inválido? → HTTP 401, sin cambio de estado.
- ¿Qué ocurre si la pasarela reenvía un callback **válido** de una orden ya **PAGADA**? → HTTP **200** idempotente: no cambia estado, no duplica recibo ni reescribe la cotización.
- ¿Qué ocurre si el total = $0? → Pago en cero automático, **PAGADA**, sin URL de pasarela (CA-11.1).
- ¿Qué ocurre si el total = $0 en un no afiliado (`esAfiliado` falso o ausente en el payload)? → No se bloquea; alerta de revisión (CA-11.2). MUST NOT consultarse el registro mercantil ni MAUC para decidir la alerta. Con `esAfiliado=true` y total $0 → pago en cero sin esa alerta.
- ¿Qué ocurre si el beneficio cubre solo parte de las unidades? → No hay pago en cero; pasarela por el resto; `unidadesCubiertas` / `unidadesConCosto` se retransmiten del resultado institucional (CA-11.3). MUST NOT calcularse con precios de catálogo. Sin desglose en ese resultado → no se inventan conteos (campos omitidos o nulos).
- ¿Qué ocurre si el nombre de archivo del PDF no tiene extensión (sin `.`)? → HTTP 400; no se emite.
- ¿Qué ocurre si la orden notificada no existe? → HTTP 404. ¿Sin recibo de pago? → HTTP 409 (CA-15.2).
- ¿Qué ocurre si el código de verificación no tiene 14 caracteres alfanuméricos? → HTTP 400; no se persisten códigos inválidos (RN-07).
- ¿Qué ocurre si el motor reenvía la misma notificación? → HTTP 200, sin duplicar traza, códigos ni correo (CA-15.3).
- ¿Qué ocurre si el correo institucional está caído tras persistir la emisión? → Estado y códigos quedan; el correo se reintenta; no hay rollback (CA-15.4).
- ¿Qué ocurre si se intenta devolver una solicitud no PAGADA? → HTTP 409, mensaje CA-16.2.
- ¿Qué ocurre si se omite el motivo de devolución? → HTTP 400 (CA-16.3).
- ¿Qué ocurre al devolver una orden ya DEVUELTA? → HTTP 200 idempotente, sin segunda traza (CA-16.5).
- ¿Qué ocurre al devolver una PAGADA con total > $0? → Alerta de reembolso a finanzas (CA-16.4). Con total $0 → sin alerta de reembolso.
- ¿Qué ocurre sin token del canal en liquidación o URL de pago? → 401/403. ¿Sin credencial de backoffice en emisión/devolución? → 401. ¿Token del canal en emisión/devolución? → 403.
- ¿Qué ocurre con un origen fuera de `*.ccb.org.co`? → Rechazo según la política CORS institucional ya entregada.
- ¿Qué ocurre si una IP supera 100 req/s en los recursos de canal de esta feature (liquidación y URL de pago)? → HTTP **429**, `error.code` = `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"**. El callback de pasarela y los recursos de backoffice (emisión, devolución) MUST NOT consumir este cupo. Fallback permisivo si el mecanismo no está disponible.

## Requirements *(mandatory)*

### Functional Requirements

**Liquidación estándar (TKT-032 / HU-03 / RF-03, RF-04, RF-05, RF-14 / RN-02, RN-03, RN-12 / RNF-02)**

- **FR-001**: El sistema MUST permitir liquidar una solicitud estándar con carrito y datos de solicitante. El recurso publicado para el canal es `POST /api/v1/liquidaciones`.
- **FR-002**: El carrito MUST aceptar como máximo **100 unidades** (suma de cantidades) por transacción (RN-02 / RF-03). Superar el tope MUST producir HTTP **422** con **"El máximo de certificados por transacción es 100"** y MUST NOT invocar el servicio de liquidación ni persistir. Exactamente 100 unidades MUST aceptarse.
- **FR-003**: El correo del solicitante MUST ser obligatorio y con formato válido. Un correo ausente o inválido MUST producir HTTP **400** en ese campo **antes** de liquidar (CA-03.4). Segundo nombre, segundo apellido, teléfono y dirección MAY omitirse.
- **FR-004**: Un carrito vacío o una línea con cantidad ≤ 0 MUST producir HTTP **400** en el campo correspondiente, sin liquidar.
- **FR-005**: La matrícula MUST normalizarse a 8 dígitos **antes** de liquidar y de persistir (RN-12).
- **FR-006**: La liquidación estándar MUST invocarse a **WCF Pagos** (`RealizarLiquidacion(WcfInDtoEntidad, idSolicitudAplicativo)`) con servicio de negocio **36**, tipo de solicitud **1** e identificador de servicio de negocio virtual **10** (RF-04). Cada línea MUST traer `idServicio` tarifario de TiendaWS (p. ej. `01010101`) **y** `tipoCertificadoId` (catálogo). Cabecera SOAP: `ID_SERVICIO_LIQUIDAR=36`, `CANTIDAD` = unidades totales. Ítem: `ID_SERVICIO` = tarifario, `ID_SERVICIO_LIQUIDAR` = `certificadoId`, `NUM_MATRICULA`, `NUM_PROPONENTE` = proponente o matrícula si vacío. Cabecera MUST NOT incluir `ID_SERVICIO`/`NUM_MATRICULA`/`NUM_PROPONENTE` ni emitir `xsi:nil` (WCF Pagos NRE). MUST NOT usarse el WCF CEA de afiliados (`PUP_WSDL_URL` / `parametrosLiquidarDTO`) ni `numsolicitud=0`. MUST NOT usarse el servicio **4** (afiliados), **34** (especiales) ni **35** (depósitos) en este corte.
- **FR-007**: Persistencia en **dos actos JDBC** (constitución 2.0.0 / paridad legado C#): (1) solicitante + solicitud + grafo **6**, TX cerrada **antes** del SOAP; (2) `num_cliente` = `NUMERO_CLIENTE` de Pagos + cotización + grafo **13** **después** de WCF Pagos exitoso. MUST NOT escribir `sv_preliquidacion`. MUST NOT mantener conexión de BD durante el SOAP. Si Pagos falla, MUST NOT quedar cotización; la solicitud GENERADA MAY permanecer; el canal MUST poder reintentar (CA-03.3).
- **FR-008**: La fecha límite de pago MUST ser el **31 de diciembre del año en curso** (RN-03 / RF-14), persistida en la solicitud.
- **FR-009**: Tras una liquidación exitosa con total > $0, el estado de negocio MUST ser **ORDEN_PAGO_GENERADA** (grafo **13**), con traza **GENERADA** (grafo **6**) persistida **antes** de WCF Pagos. La respuesta MUST incluir `solicitudId`, total, número de orden y URL de pasarela cuando la encriptación responde (CA-03.1). Si la encriptación falla tras persistir, MUST omitirse `urlPasarela` y MUST NOT revertirse la orden (grafo 13).
- **FR-010**: Dos peticiones de liquidación **en vuelo** con la misma clave de idempotencia (misma identidad de solicitante —tipo y número de documento—, mismo correo, misma matrícula ya normalizada y mismas líneas de carrito —tipo y cantidad—) MUST producir **una sola** liquidación institucional y el mismo `solicitudId` (CA-03.5). Cuando la primera petición **ya respondió** con éxito, un POST con la misma clave MUST crear una **orden nueva**. Un carrito distinto MUST ser una orden nueva.
- **FR-011**: El 95 % de las liquidaciones válidas MUST concluir en menos de **10 segundos** (RNF-02).
- **FR-012**: La persistencia MUST reutilizar las tablas institucionales existentes (`sv_solicitante`, `sv_solicitud`, `sv_cotizaciones`, `sv_trazabilidad`). MUST NOT invocarse los procedimientos locales de inserción equivalentes. MUST NOT escribir `sv_preliquidacion` ni invocar `Insertar_svPreliquidacion` / `SCISP_Actualizar_PresolicitudDetalle`. MUST NOT crearse ni versionarse esquema nuevo en este corte. MUST NOT usarse un mapeo objeto-relacional de entidades. `num_cliente` MUST ser el `NUMERO_CLIENTE` de WCF Pagos; MUST NOT copiarse `id_solicitante` a `num_cliente`.

**Pasarela de pagos (TKT-033 / HU-10 / RF-06 / RN-03)**

- **FR-013**: Si el total > $0, el sistema MUST entregar la URL de la pasarela CCB con servicio de negocio **36** (no modificable) (RF-06). El identificador de solicitud MUST protegerse mediante el servicio institucional de encriptación (tiempo máximo **2 segundos**) antes de armar la URL.
- **FR-014**: El canal MUST poder reconsultar la URL de pago de una orden en **ORDEN_PAGO_GENERADA** (`GET /api/v1/solicitudes/{id}/pago-url`) sin reliquidar.
- **FR-015**: Si la encriptación no responde en 2 segundos o falla, el sistema MUST responder HTTP **503**, MUST NOT alterar el estado **ORDEN_PAGO_GENERADA** y MUST registrar el incidente (CA-10.3).
- **FR-016**: El sistema MUST exponer un recurso de **confirmación de pago** para el callback de la pasarela. Un callback **válido** sobre una orden en **ORDEN_PAGO_GENERADA** MUST pasar la solicitud a **PAGADA** (recibo no vacío + estado de cotización **6**). MUST NOT insertar una fila de grafo (CA-10.1). Un callback **inválido** MUST responder HTTP **401** y MUST NOT cambiar el estado. Un callback **válido** sobre una orden **ya PAGADA** MUST responder HTTP **200** idempotente: MUST NOT cambiar el estado, MUST NOT duplicar el recibo ni reescribir la cotización. La autenticidad MUST validarse con la prueba institucional de la pasarela, no con el token del canal.
- **FR-017**: Un pago abandonado MUST dejar la solicitud en **ORDEN_PAGO_GENERADA** (grafo **13**) hasta el 31 de diciembre del año en curso (CA-10.2).
- **FR-018**: Una orden en **ORDEN_PAGO_GENERADA** MUST tratarse como **VENCIDA** cuando `fecha límite < hoy` (día calendario institucional) al consultar la URL de pago o al recibir un callback. El intento MUST rechazarse con **"La orden de pago ha expirado"** (CA-10.4). MUST NOT persistirse un estado de grafo de vencimiento ni exigirse un job diario para que el rechazo aplique. Las solicitudes ya PAGADAS, emitidas o devueltas MUST NOT verse afectadas: una PAGADA el 31-dic sigue PAGADA el 1-ene.

**Pago en cero (TKT-034 / HU-11 / RF-07 / RN-14)**

- **FR-019**: Si el total institucional es **$0**, el sistema MUST registrar el pago en cero en el mismo acto de liquidación, pasar a **PAGADA** y MUST NOT incluir URL de pasarela; MUST indicar confirmación inmediata (CA-11.1 / RF-07 / RN-14). El pago en cero MUST rechazarse como operación aislada si el total no es $0 o el estado no es el posterior a la orden generada.
- **FR-020**: El payload de liquidación MUST aceptar el indicador `esAfiliado` ya conocido por el canal (spec 011). Un total $0 con `esAfiliado=false` o **ausente** MUST **no bloquear**: se registra el pago en cero y MUST dejarse una alerta de revisión operativa (CA-11.2). Un total $0 con `esAfiliado=true` MUST registrar el pago en cero **sin** esa alerta. MUST NOT resolverse de nuevo el inscrito en el registro mercantil ni exigirse MAUC para esta decisión.
- **FR-021**: Si el total es **> $0** por unidades no cubiertas, el sistema MUST seguir el camino de pasarela (FR-013). `unidadesCubiertas` y `unidadesConCosto` MUST copiarse del resultado de la liquidación institucional (CA-11.3). MUST NOT calcularse con precios de catálogo ni con una fórmula local. Si el resultado no incluye desglose, esos campos MUST omitirse o ser nulos; MUST NOT inventarse conteos.

**Notificación de certificado generado (TKT-035 / HU-15 / RF-31, RF-32, RF-33 / RN-01, RN-07, RN-15)**

- **FR-022**: El motor de generación MUST poder notificar un PDF listo en `PUT /api/v1/solicitudes/{id}/estado` (RF-31). El cuerpo MUST incluir nombre de archivo, orden y códigos de verificación.
- **FR-023**: El nombre de archivo MUST contener un `.` (extensión). Si no, HTTP **400**. La orden MUST existir; si no, HTTP **404**. MUST existir recibo de pago no vacío (PAGADA); si no, HTTP **409** (CA-15.2).
- **FR-024**: En éxito, el sistema MUST asociar el archivo a la cotización, insertar bitácora **CERTIFICADO_EMITIDO** (grafo **9**) y responder HTTP **200** (CA-15.1).
- **FR-025**: Los códigos MUST ser de **14 caracteres alfanuméricos** (RN-07). MUST persistirse en `dbo.certificados` con vigencia de **60 días calendario** desde la fecha de expedición (RN-01 / RF-32). MUST NOT invocarse el procedimiento legado que escribe códigos en otra base. Un código de longitud o alfabeto inválido MUST producir HTTP **400**.
- **FR-026**: Si la cotización **ya** tiene archivo asociado, la notificación MUST responder HTTP **200** sin duplicar bitácora, códigos ni correo (CA-15.3).
- **FR-027**: El sistema MUST enviar correo al solicitante cuando el certificado queda disponible (RN-15 / RF-33). El correo del destinatario MUST obtenerse de los datos del solicitante asociados a la orden o a la solicitud (reimplementando la consulta local; MUST NOT invocarse el procedimiento legado). Si el correo institucional falla, MUST NOT revertirse la persistencia; MUST encolarse reintento y registrarse el fallo (CA-15.4).
- **FR-028**: Toda notificación (éxito o error) MUST auditarse en la bitácora de API de notificación ya existente. MUST NOT usarse la bitácora de verificación pública (deprecada).

**Devolución (TKT-036 / HU-16 / RF-34)**

- **FR-029**: El backoffice MUST poder devolver una solicitud PAGADA en `PUT /api/v1/solicitudes/{id}/devolucion` con motivo obligatorio (RF-34). Si el recurso recibe `id` de solicitud, MUST resolverse la orden (`num_cotizacion`).
- **FR-030**: El motivo MUST ser obligatorio y no vacío (tras recortar espacios). Ausente o vacío → HTTP **400** (CA-16.3).
- **FR-031**: Solo una solicitud **PAGADA** MUST poder devolverse. Cualquier otro estado → HTTP **409** con **"Solo se pueden devolver solicitudes en estado PAGADA"** (CA-16.2). Esta regla prevalece sobre el legado.
- **FR-032**: En éxito, el estado MUST ser **DEVUELTA** (grafo **29**), con bitácora, auditoría y correo al solicitante que incluye el motivo (CA-16.1).
- **FR-033**: Si la orden **ya** está en grafo **29**, MUST responder HTTP **200** sin segunda traza ni segundo correo (CA-16.5).
- **FR-034**: Si el total pagado > $0, MUST marcarse candidata a reembolso y MUST generarse una alerta para finanzas con orden, monto y fecha de pago (CA-16.4). Si el total fue $0, MUST NOT alertarse reembolso.
- **FR-035**: Toda devolución (éxito o error) MUST auditarse en la bitácora de API de devolución ya existente. Orden inexistente → HTTP **404**.

**Acceso, seguridad, calidad y operación (transversal)**

- **FR-036**: Liquidación y consulta de URL de pago MUST exigir un token válido del Resource Server institucional del API (modelo máquina a máquina del canal). Sin credenciales → HTTP 401/403. MAUC MUST NOT proteger ni sustituir estos recursos.
- **FR-037**: Notificación de estado y devolución MUST autorizarse **solo** si el `client_id` del JWT es igual al identificador de backoffice ya definido en spec 011. Si esa propiedad está vacía → HTTP **403** a cualquier invocación (fail-closed). Un token del canal MUST recibir HTTP **403**. Sin token o token inválido → HTTP **401**. El Resource Server (emisor, claves, CORS) MUST NOT reabrirse; solo se reutiliza la audiencia dual opt-in.
- **FR-038**: El servicio MUST aplicar la política CORS institucional ya entregada (orígenes `*.ccb.org.co`; orígenes de desarrollo solo en no-productivo).
- **FR-039**: Cada solicitud MUST registrarse en logs estructurados con `correlationId`. MUST NOT registrarse documento, NIT, correo ni tokens en claro.
- **FR-040**: Los secretos MUST suministrarse solo por variables de entorno; MUST NOT almacenarse en texto claro en configuración versionada.
- **FR-041**: Esta feature MUST NOT buscar inscritos, devolver catálogo web ni catálogos institucionales (ya entregados en spec 011). MUST NOT implementar login MAUC, liquidación de afiliados (servicio **4**), consulta de matrícula principal, especiales, depósitos ni pantallas del portal.
- **FR-042**: Toda regla de negocio nueva de esta feature (tope de 100 unidades, fecha límite 31-dic, máquina de estados, idempotencia de liquidación y de notificación, pago en cero, vigencia de códigos, motivo obligatorio de devolución) MUST especificarse con una prueba que falle **antes** de escribir el comportamiento (constitución VIII). El ciclo aplica al dominio, al caso de uso y al recurso publicado.
- **FR-043**: Liquidación y URL de pago MUST aplicar un límite de 100 req/s por IP (cupo compartido entre esos dos recursos de canal). Health, readiness, callback de pasarela, notificación de emisión y devolución MUST quedar fuera del cupo. Al exceder → HTTP **429**, `error.code` = `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"**. MAY incluirse `Retry-After: 1`. MUST NOT añadirse `Retry-After` a CORS `exposedHeaders`. Si el mecanismo no está disponible, el servicio MUST seguir atendiendo (fallback permisivo) y MUST registrar el incidente.

### Key Entities

- **Solicitante**: Persona que pide los certificados. Atributos mínimos: tipo y número de documento, nombres, apellidos, **correo obligatorio**. Teléfono y dirección opcionales. El indicador `esAfiliado` viaja en el payload de liquidación (origen spec 011) para CA-11.2; no es un dato que este corte vuelva a resolver en el registro mercantil.
- **Solicitud**: Pedido estándar (tipo **1**, servicio de negocio virtual **10**) asociado a una matrícula normalizada a 8 dígitos y a un solicitante. Fecha límite de pago = 31-dic del año en curso. Estados de negocio de este corte: **GENERADA** (grafo 6), **ORDEN_PAGO_GENERADA** (grafo 13), **PAGADA** (recibo de pago registrado), **CERTIFICADO_EMITIDO** (grafo 9), **DEVUELTA** (grafo 29). **VENCIDA** no es un estado persistido: es la lectura de una **ORDEN_PAGO_GENERADA** cuya fecha límite es anterior a hoy.
- **Carrito / Preliquidación**: Conjunto de líneas del pedido. Cada línea tiene tipo de certificado, cantidad y valor. Máximo 100 unidades en total. En persistencia, **una fila por tipo**.
- **Cotización / Orden de pago**: Resultado de la liquidación institucional: número de orden, total, estado de cotización, recibo de pago (cuando hay cobro o pago en cero) y nombre de archivo (cuando el PDF está listo).
- **Trazabilidad**: Bitácora de cambios de estado de grafo de la solicitud (6, 13, 9, 29). El vencimiento no genera una traza de grafo.
- **Pago**: Hecho de cobro. Puede ser confirmación de pasarela (total > $0) o pago en cero (total = $0). Se materializa en `sv_cotizaciones.num_recibo_pago` y `estado=6`. No genera traza de grafo. El abandono no es un pago.
- **CodigoVerificacion**: Código de **14 caracteres alfanuméricos** asociado al certificado emitido, con vigencia de **60 días calendario** desde la expedición. Vive en el registro institucional de códigos existente.
- **Devolucion**: Acto de backoffice sobre una solicitud PAGADA, con motivo obligatorio. Puede originar alerta de reembolso si hubo cobro > $0.
- **ClaveIdempotenciaLiquidacion**: Identidad de solicitante + correo + matrícula normalizada + líneas del carrito (tipo y cantidad). Protege solo peticiones **en vuelo** (doble clic); no reutiliza una orden ya respondida ni impide una orden nueva con el mismo o distinto carrito después.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100 % de las liquidaciones válidas con total > $0 dejan solicitante, solicitud, una línea por tipo, orden y bitácora (grafo 6 y luego 13), con fecha límite igual al 31 de diciembre del año en curso, y la respuesta incluye `solicitudId`, total y número de orden (CA-03.1 / RN-03). Cuando la encriptación del identificador responde a tiempo, la respuesta MUST incluir también URL de pasarela con servicio 36. Si la encriptación falla tras persistir, el 100 % de esas pruebas responden **201** **sin** `urlPasarela`, conservan grafo 13 y el canal reconsulta `GET .../pago-url` (CA-10.3).
- **SC-002**: El 100 % de los carritos con más de 100 unidades se rechazan con el texto **"El máximo de certificados por transacción es 100"** y **cero** invocaciones al servicio de liquidación (CA-03.2 / RN-02). El 100 % de los carritos de exactamente 100 unidades se aceptan si el resto es válido.
- **SC-003**: Ante fallo del servicio de liquidación, el 100 % de las pruebas quedan **sin** cotización ni filas huérfanas de ese intento, el incidente es trazable por `correlationId` y el canal puede reintentar (CA-03.3).
- **SC-004**: El 100 % de los correos ausentes o mal formados se rechazan con validación en el campo y **cero** invocaciones al servicio de liquidación (CA-03.4).
- **SC-005**: El 100 % de los dobles envíos idénticos **en vuelo** (misma clave de idempotencia, la primera aún sin responder) producen un solo `solicitudId` y una sola liquidación institucional (CA-03.5). El 100 % de los POST idénticos **posteriores** a una respuesta exitosa crean una orden nueva.
- **SC-006**: El 95 % de las liquidaciones válidas concluyen en menos de 10 segundos (RNF-02).
- **SC-007**: El 100 % de las órdenes con total > $0 entregan URL de pasarela con identificador protegido y servicio de negocio 36 **en GET pago-url** cuando la encriptación está disponible; un callback válido deja la solicitud **PAGADA** con recibo y **sin** nueva fila de grafo (CA-10.1). El 100 % de los reenvíos válidos sobre una orden ya PAGADA responden HTTP 200 sin duplicar recibo ni reescribir la cotización.
- **SC-008**: El 100 % de los pagos abandonados permanecen en **ORDEN_PAGO_GENERADA** hasta el 31-dic (CA-10.2).
- **SC-009**: Ante encriptación no disponible, el 100 % de las pruebas reciben indisponibilidad (HTTP 503), la orden sigue en **ORDEN_PAGO_GENERADA** y no hace falta reliquidar (CA-10.3).
- **SC-010**: El 100 % de las órdenes no pagadas cuya fecha límite es anterior a hoy, al consultar URL de pago o al recibir callback **sin** un job diario previo, se tratan como **VENCIDA** y muestran **"La orden de pago ha expirado"**; ninguna PAGADA, emitida o devuelta se vence (CA-10.4).
- **SC-011**: El 100 % de las liquidaciones con total $0 quedan **PAGADA** sin URL de pasarela y con confirmación inmediata (CA-11.1). El 100 % de los total $0 con `esAfiliado` falso o ausente se registran igual y dejan alerta de revisión; el 100 % con `esAfiliado=true` no dejan esa alerta (CA-11.2). El 100 % de los saldos parciales (total > $0) redirigen a pasarela; cuando el resultado institucional trae desglose, `unidadesCubiertas` y `unidadesConCosto` coinciden con ese resultado y no con un recálculo local (CA-11.3).
- **SC-012**: El 100 % de las notificaciones válidas de PDF sobre una PAGADA dejan estado **CERTIFICADO_EMITIDO**, códigos de 14 caracteres con vigencia de 60 días en el registro institucional de códigos, y correo al solicitante (CA-15.1 / RN-01 / RN-07 / RN-15).
- **SC-013**: El 100 % de las notificaciones sobre orden inexistente responden “no encontrada”; el 100 % sobre orden no pagada responden conflicto de estado; ninguna modifica registros (CA-15.2).
- **SC-014**: El 100 % de las segundas notificaciones idénticas responden éxito sin duplicar bitácora, códigos ni correo (CA-15.3).
- **SC-015**: Ante correo institucional caído, el 100 % de las emisiones válidas **conservan** estado emitido y códigos, y el envío queda pendiente de reintento (CA-15.4).
- **SC-016**: El 100 % de las notificaciones sin credencial de backoffice se rechazan (401) y el intento queda registrado (CA-15.5). El 100 % de los intentos con token del canal reciben 403.
- **SC-017**: El 100 % de las devoluciones de una PAGADA con motivo dejan estado **DEVUELTA**, bitácora, auditoría y correo que incluye el motivo (CA-16.1).
- **SC-018**: El 100 % de los intentos de devolver un estado distinto de PAGADA reciben **"Solo se pueden devolver solicitudes en estado PAGADA"** y no cambian el estado (CA-16.2). El 100 % de las devoluciones sin motivo se rechazan con validación (CA-16.3).
- **SC-019**: El 100 % de las devoluciones con total > $0 generan alerta de reembolso a finanzas con orden, monto y fecha; el 100 % de las de total $0 no la generan (CA-16.4). El 100 % de las segundas devoluciones de la misma orden responden éxito sin segunda traza (CA-16.5).
- **SC-020**: El 100 % de las invocaciones a liquidación y URL de pago sin credenciales válidas del canal son rechazadas (401/403); ninguna exige ni acepta MAUC como sustituto.
- **SC-021**: Una IP que supera 100 req/s en liquidación y URL de pago recibe HTTP **429** con `RATE_LIMIT_EXCEDIDO` y **"Demasiadas solicitudes; reintente más tarde"**; el callback y los recursos de backoffice no cuentan en el cupo; si el mecanismo de límite no está disponible, el servicio sigue atendiendo.

## Assumptions

- El primer corte de consulta (spec 011 / TKT-030, TKT-031, TKT-037) ya está entregado: inscrito, catálogo web y catálogos institucionales. Este corte **continúa** ese flujo; no lo reabre.
- El andamiaje del microservicio de solicitudes, el Resource Server institucional, CORS `*.ccb.org.co` y la audiencia opt-in de backoffice ya están entregados (TKT-001, TKT-002, spec 011). JWKS, emisor y CORS **no** se reabren.
- El adaptador del servicio institucional de liquidación (PUP) con tiempo máximo 10 s y aislamiento de fallos ya está entregado (TKT-003). Este corte lo reutiliza con servicio de negocio **36**; no modifica el servicio legado.
- La configuración por ambiente ya está entregada (TKT-007). Tiempos de espera (liquidación 10 s, encriptación 2 s) y secretos se parametrizan; no se codifican en claro.
- Las tablas `sv_solicitante`, `sv_solicitud`, `sv_preliquidacion`, `sv_cotizaciones`, `sv_trazabilidad`, `dbo.certificados` y las bitácoras de API de notificación y devolución **ya existen**. No hay cambio de esquema en este corte. La lógica de los procedimientos locales de inserción/actualización equivalentes se reimplementa en el servicio; **no** se invocan. **No** se invoca el procedimiento de códigos que escribe en otra base: los códigos nuevos van a `dbo.certificados` (spec 005).
- **PAGADA** es el estado de negocio en el que la cotización tiene recibo de pago (pasarela o pago en cero). **VENCIDA** se **deriva** al leer o al intentar pagar: orden aún en **ORDEN_PAGO_GENERADA** y fecha límite (31-dic del año de la orden) anterior a hoy. MUST NOT persistirse un id de grafo de vencimiento ni depender de un job diario. El grafo institucional documentado para este corte es 6, 13, 9 y 29.
- La clave de idempotencia de liquidación cubre **solo** el doble clic en vuelo (mismo payload concurrente). Tras la primera respuesta exitosa, el mismo payload MUST crear una orden nueva. No es un bloqueo de largo plazo.
- El callback de la pasarela es un recurso de confianza institucional (prueba de autenticidad de la pasarela). El protocolo exacto de esa prueba lo define la pasarela (no modificable); el servicio se adapta. Un callback inválido no cambia estado.
- El pago en cero de este corte aplica al **resultado** de la liquidación estándar (servicio 36) cuando el total es $0 (RN-14: beneficio ya reflejado o descuento completo). El flujo MAUC + liquidación servicio **4** + validación de representante es EPIC-05 / TKT-040+. Para CA-11.2, `esAfiliado` viaja en el payload (origen spec 011); falso o ausente + total $0 → alerta de revisión, no bloqueo. MUST NOT reconsultarse el registro mercantil en la liquidación solo para esa alerta.
- La alerta de reembolso a finanzas es una señal operativa (evento/registro trazable con orden, monto y fecha). No transfiere dinero ni abre un expediente en un sistema de tesorería en este corte.
- El reintento de correo usa una cola de trabajo del propio servicio; no se pierde el aviso al solicitante de forma silenciosa. El contenido del correo de emisión incluye instrucciones de descarga; el de devolución incluye el motivo.
- TKT-062 (pantallas del portal: carrito, formulario, redirección a pasarela) consume estos contratos y está fuera de alcance. Los mensajes aquí definidos son el texto estable que el portal puede mostrar tal cual.
- TDD (constitución VIII) es obligatorio: prueba en rojo antes del dominio, del caso de uso y del recurso. No sustituye los criterios de éxito de negocio.
- El rate limiting reutiliza el contrato del canal ya usado en spec 011 y en verificación/descargas: 100 req/s por IP, HTTP 429, `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"**, fallback permisivo. Callback y backoffice quedan fuera del cupo (como la invalidación de caché en spec 011).

## Out of Scope

- Búsqueda de inscritos, catálogo web por matrícula y catálogos institucionales (spec 011 / TKT-030, TKT-031, TKT-037).
- Login MAUC, liquidación de afiliados (servicio de negocio **4**), validación de representante legal, matrícula principal SHD, certificados especiales, depósitos financieros, costumbres mercantiles y app móvil (EPIC-05 / EPIC-06).
- Pantallas del Portal Certificados (TKT-062 consume estos contratos; no se implementan aquí).
- Historial y descarga de PDFs (EPIC-03 / TKT-020–022, ya entregados). Verificación pública de códigos (EPIC-02).
- Invocar los procedimientos locales de inserción/actualización de solicitante, solicitud, preliquidación, cotización, trazabilidad, notificación de PDF, devolución u obtención de datos del solicitante. Invocar el procedimiento de códigos en otra base. Crear o versionar tablas nuevas (no hay cambio de esquema). Usar mapeo objeto-relacional de entidades.
- Modificar servicios WCF legacy, la pasarela (`servicioId=36`) o reabrir emisor / claves / CORS del Resource Server.
- Generar el PDF (el motor de generación es externo). Exponer el archivo por otro medio que no sea el flujo de descargas ya entregado.
- Ejecutar el reembolso contable; solo la alerta a finanzas cuando total > $0.
