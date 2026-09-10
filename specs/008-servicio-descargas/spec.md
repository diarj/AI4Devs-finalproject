# Feature Specification: Servicio de Descargas de Certificados

**Feature Branch**: `008-servicio-descargas`

**Created**: 2026-08-11

**Status**: Ready for implementation

**Input**: EPIC-03 / TKT-020, TKT-021, TKT-022 / HU-12, HU-13, HU-17 / RF-21, RF-22, RF-23, RF-24, RF-31 (complementario), RF-37 / RN-16 — Implementar el servicio backend de descargas (puerto 8082) para que los solicitantes consulten el historial de certificados de los últimos 60 días, obtengan URLs temporales para descargar archivos emitidos desde el almacenamiento definitivo y, de forma complementaria, permitan al backoffice/motor de generación consultar los certificados asociados a un número de orden.

## Clarifications

### Session 2026-08-11

- Q: ¿Se puede regenerar la URL de descarga si el estado ya es DESCARGADA? → A: Sí (opción B): se permite generar URL desde CERTIFICADO_EMITIDO o DESCARGADA; el estado permanece o pasa a DESCARGADA; la trazabilidad de transición a DESCARGADA solo en el primer cambio (regeneraciones posteriores no exigen ni duplican esa transición)
- Q: ¿Cómo se computa la ventana RN-16 de 60 días? → A: Opción A — corte de 60 días calculado en zona horaria `America/Bogota` (alineado al servicio de verificación)
- Q: ¿Qué autorización se exige al generar URL por `archivo`? → A: Opción A — token M2M válido + `archivo` existente (y estado permitido) basta; no se exige ni valida tipo/número de documento del solicitante en esa operación
- Q: ¿Cómo se representa el historial vacío? → A: Opción B — HTTP 200 con página/lista vacía y campo `mensaje` informativo de negocio estable (p. ej. texto de CA-12.2)
- Q: ¿Formato de `expiraEn` en la URL temporal? → A: Opción A — ISO-8601 con offset (instante absoluto legible)
- Q: ¿Debe aplicarse rate limiting en el servicio de descargas? → A: Sí (requerimiento explícito post-clarify): máximo 100 req/s por IP, cupo compartido entre historial, URL de descarga y consulta por orden; fallback permisivo si el mecanismo no está disponible; no aplica a health/readiness (mismo patrón operativo que verificación)

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consultar historial de certificados del solicitante (Priority: P1) 🎯 MVP

Como solicitante (público, afiliado o de depósitos), quiero consultar el historial de mis solicitudes de certificados de los últimos 60 días indicando mi tipo y número de documento, para ver el estado de cada solicitud y saber cuáles puedo descargar.

**Why this priority**: Es el valor central de HU-12 / TKT-020 y el punto de entrada del servicio de descargas. Sin historial no hay forma de descubrir archivos descargables; la URL de descarga (US2) depende de los datos que este listado expone.

**Independent Test**: Con un documento que tenga solicitudes dentro y fuera de la ventana de 60 días, consultar el historial y verificar que solo aparecen las recientes, con estado legible y marca de disponibilidad de descarga; con documento sin solicitudes, verificar mensaje informativo sin error técnico.

**Acceptance Scenarios**:

1. **Given** un solicitante con tipo y número de documento válidos y solicitudes de los servicios de negocio virtual 10 (estándar), 19 (especiales) y/o 20 (depósitos) dentro de los últimos 60 días, **When** consulta su historial, **Then** el sistema retorna una lista paginada con fecha, tipo de certificado, matrícula, estado legible e indicación de si está disponible para descarga, ordenada por fecha descendente (CA-12.1, CA-12.6).
2. **Given** un documento sin solicitudes en la ventana de 60 días, **When** consulta el historial, **Then** el sistema responde HTTP 200 con página/lista vacía y un campo `mensaje` informativo (p. ej. “No se encontraron solicitudes para el documento ingresado en los últimos 60 días”), sin error técnico (CA-12.2).
3. **Given** una solicitud pagada cuyo archivo aún no ha sido generado por el motor externo, **When** aparece en el historial, **Then** se muestra en estado “En proceso de generación” (o equivalente legible) **sin** opción de descarga (CA-12.3).
4. **Given** que faltan `tipoDocumento` o `numeroDocumento`, o están vacíos, **When** se intenta consultar, **Then** el sistema rechaza la solicitud con error de validación (HTTP 400) y no ejecuta la consulta de negocio (CA-12.4).
5. **Given** solicitudes con más de 60 días de antigüedad respecto a la fecha/hora de consulta en zona `America/Bogota`, **When** se consulta el historial, **Then** esas solicitudes **no** aparecen; la ventana de 60 días (RN-16) se aplica automáticamente sin parámetro adicional del usuario (CA-12.5).
6. **Given** un volumen alto de solicitudes en la ventana (p. ej. más de 500), **When** se consulta el historial, **Then** los resultados se entregan paginados (tamaño de página por defecto 10), ordenados por fecha descendente, con tiempo de respuesta P95 menor a 2 segundos (CA-12.6).

---

### User Story 2 - Obtener URL temporal para descargar el archivo emitido (Priority: P1)

Como solicitante que ya ve en el historial un certificado disponible para descarga, quiero obtener una URL temporal al archivo almacenado, para descargarlo de forma segura y dejar registrada la descarga en el ciclo de vida de la solicitud.

**Why this priority**: Completa el happy path de HU-13 / TKT-021. Es el medio de entrega del documento oficial; depende del historial (US1) para conocer el nombre del archivo, pero entrega valor de negocio por sí misma una vez conocido ese nombre.

**Independent Test**: Con un nombre de archivo existente en el almacenamiento, solicitar la URL y verificar vigencia de 15 minutos, cambio de estado a DESCARGADA y trazabilidad; con archivo inexistente, verificar rechazo 404 y alerta interna; regenerar tras expiración con el mismo flujo.

**Acceptance Scenarios**:

1. **Given** un nombre/clave de archivo válido presente en el almacenamiento definitivo y solicitud en estado CERTIFICADO_EMITIDO, **When** el solicitante solicita la URL de descarga, **Then** el sistema retorna `{ url, expiraEn }` con vigencia de 15 minutos (`expiraEn` en ISO-8601 con offset), marca la solicitud como DESCARGADA y registra la trazabilidad de esa transición (CA-13.1).
2. **Given** que el archivo no existe en el almacenamiento (inconsistencia emitido sin archivo), **When** se solicita la URL, **Then** el sistema responde 404 con mensaje de no disponibilidad temporal para el usuario y genera una alerta interna con identificador de solicitud y nombre de archivo (CA-13.2).
3. **Given** una URL temporal ya expirada y la solicitud ya en estado DESCARGADA, **When** el cliente regenera la URL con el mismo servicio, **Then** obtiene una nueva URL vigente de 15 minutos, el estado permanece DESCARGADA y no se exige una nueva transición de estado (CA-13.3).
4. **Given** cualquier archivo emitido (PDF, ZIP u otro), **When** se genera la URL, **Then** el servicio no interpreta ni transforma el contenido; solo entrega acceso temporal. El archivo **no** se transmite como stream binario desde este servicio; la descarga la realiza el cliente contra el almacenamiento con la URL temporal.
5. **Given** que falta el parámetro `archivo` o está vacío, **When** se solicita la URL, **Then** el sistema responde con error de validación (HTTP 400).
6. **Given** una solicitud en un estado distinto de CERTIFICADO_EMITIDO y DESCARGADA, **When** se solicita la URL de descarga, **Then** el sistema rechaza la operación con HTTP **409** (conflicto de estado).

---

### User Story 3 - Consultar certificados por número de orden (backoffice) (Priority: P2)

Como sistema de backoffice o motor de generación, quiero consultar los certificados asociados a un número de orden de pago, con sus códigos de verificación y contadores de uso, para validar el registro de certificados de una orden y monitorear verificaciones.

**Why this priority**: Cumple HU-17 / TKT-022 (RF-31 complementario). Es crítico para operación del motor externo, pero no forma parte del journey del solicitante ciudadano; es un recurso API distinto del historial.

**Independent Test**: Consultar una orden con N certificados y verificar la lista con códigos y contadores; orden sin certificados → lista vacía 200; sin `numOrden` → 400; durante registro parcial → solo los ya persistidos.

**Acceptance Scenarios**:

1. **Given** una orden con 3 certificados registrados, **When** se consulta por `numOrden`, **Then** el sistema retorna HTTP 200 con 3 ítems, cada uno con `codVerificacion`, `cntVerificaciones` y `cntVerificados` (CA-17.1).
2. **Given** una orden sin certificados asociados, **When** se consulta, **Then** el sistema retorna HTTP 200 con lista vacía `[]` (CA-17.2).
3. **Given** que falta `numOrden` o está vacío, **When** se invoca la consulta, **Then** el sistema responde HTTP 400 indicando que el número de orden es obligatorio (CA-17.3).
4. **Given** que el motor está registrando certificados de forma parcial (p. ej. 6 de 10), **When** se consulta en ese momento, **Then** se retornan solo los ya persistidos, sin bloquear ni esperar a los restantes (CA-17.4).
5. **Given** el recurso de consulta por orden, **When** se diseña o consume, **Then** es una API distinta del historial de solicitudes del solicitante; no se fusionan contratos ni se trata como filtro del mismo recurso.

---

### User Story 4 - Proteger el servicio de descargas contra abuso (Priority: P3)

Como operador del canal, quiero limitar la tasa de solicitudes por dirección IP en el servicio de descargas, para evitar abuso o ráfagas que degraden el historial, la emisión de URLs temporales o la consulta por orden.

**Why this priority**: Requisito de protección operativa del microservicio (alineado al patrón del canal digital). No aporta valor funcional al solicitante; se aplica sobre los tres recursos de negocio ya definidos.

**Independent Test**: Desde una misma IP superar 100 solicitudes en un segundo sumando historial + URL + consulta por orden y verificar rechazo con tiempo de espera; desde otra IP verificar que no se afecta; simular indisponibilidad del mecanismo y verificar fallback permisivo.

**Acceptance Scenarios**:

1. **Given** que desde una misma IP se han realizado 100 solicitudes en el mismo segundo a los recursos de negocio del servicio (historial, URL de descarga y/o consulta por orden), **When** llega la solicitud 101, **Then** el sistema la rechaza e informa cuántos segundos debe esperar antes de reintentar.
2. **Given** dos IPs distintas, **When** una excede el límite, **Then** la otra sigue operando sin restricción.
3. **Given** que el mecanismo de limitación de tasa no está disponible, **When** llega una solicitud de negocio, **Then** el sistema permite la solicitud (fallback permisivo), registra el incidente y no bloquea el servicio completo.
4. **Given** chequeos de salud del servicio, **When** se invocan, **Then** el límite de tasa MUST NOT aplicarse a health/readiness.

---

### Edge Cases

- ¿Qué ocurre si el documento tiene solicitudes antiguas (> 60 días) y recientes? → Solo aparecen las de la ventana RN-16 (corte en `America/Bogota`).
- ¿Qué ocurre en el límite exacto de 60 días (zona `America/Bogota`)? → Incluye solicitudes con fecha/hora ≥ (ahora en Bogotá − 60 días); las anteriores no aparecen.
- ¿Qué ocurre si la solicitud está pagada pero sin archivo? → Estado “En proceso de generación”, sin descarga.
- ¿Qué ocurre si el estado es CERTIFICADO_EMITIDO o DESCARGADA? → Disponible para descarga (`disponibleParaDescarga = true`).
- ¿Qué ocurre si el estado es otro (CREADA, GENERADA, ORDEN_PAGO_GENERADA, PAGADA, DEVUELTA, VENCIDA)? → No disponible para descarga.
- ¿Qué ocurre si el último `id_estado` es el grafo institucional **9** (CERTIFICADO_EMITIDO) o **16** (DESCARGADA)? → `disponibleParaDescarga=true`; la URL se permite (9 exige transición a 16).
- ¿Qué ocurre si el último `id_estado` es **29** (DEVUELTA)? → Se lista con `eg.descripcion`; sin descarga; URL → 409.
- ¿Qué ocurre si el último `id_estado` de `ta_estado_grafo` no está en el enum de URL (p. ej. 8)? → El historial MUST listar la fila con `eg.descripcion`; MUST NOT lanzar ni devolver 5xx. `disponibleParaDescarga=false`.
- ¿Qué ocurre con historial vacío? → HTTP 200, lista/página vacía + campo `mensaje` informativo; no error.
- ¿Qué ocurre si el número de documento llega sin ceros a la izquierda? → Se normaliza con pad-left a 15 dígitos antes de comparar.
- ¿Qué ocurre si la URL pre-firmada expira? → El cliente regenera con el mismo endpoint; estado ya DESCARGADA permanece; no hay stream binario desde el API.
- ¿Qué ocurre si se solicita URL con estado ya DESCARGADA? → Se permite; nueva URL 15 min; sin nueva transición de estado obligatoria.
- ¿Qué ocurre si se solicita URL con estado distinto de CERTIFICADO_EMITIDO/DESCARGADA? → Rechazo HTTP **409** (`CONFLICTO_ESTADO`).
- ¿Qué ocurre si el archivo existe en BD pero no en almacenamiento? → 404 + alerta interna (solicitudId / nombre).
- ¿Qué ocurre al consultar una orden mientras se insertan certificados? → Lectura parcial consistente (solo filas ya persistidas).
- ¿Qué ocurre sin credenciales de acceso al API? → 401/403 en los tres endpoints.
- ¿Qué ocurre si un cliente M2M válido conoce el nombre de `archivo`? → Puede obtener URL temporal sin enviar documento del solicitante (la posesión del nombre + token de canal es suficiente).
- ¿Qué ocurre con orígenes CORS fuera de `*.ccb.org.co`? → Rechazo según política institucional.
- ¿Qué ocurre si una IP supera 100 req/s en los recursos de negocio? → Rechazo con indicación de espera; otras IPs no afectadas.
- ¿Qué ocurre si el mecanismo de rate limiting no está disponible? → Fallback permisivo + registro del incidente; el servicio sigue atendiendo.
- ¿Qué ocurre con health/readiness respecto al rate limit? → Quedan excluidos del cupo.

## Requirements *(mandatory)*

### Functional Requirements

**Historial de solicitudes (TKT-020 / HU-12 / RF-21, RF-24, RF-37 / RN-16)**

- **FR-001**: El sistema MUST permitir consultar el historial de solicitudes de un solicitante mediante tipo y número de documento obligatorios (`tipoDocumento`, `numeroDocumento`). La identidad de negocio MUST NOT tomarse del token de acceso al canal; el token solo autentica el acceso al API (M2M).
- **FR-002**: El historial MUST limitarse automáticamente a los últimos 60 días desde la fecha/hora de consulta, calculados en zona horaria `America/Bogota` (RN-16); solicitudes más antiguas que ese corte MUST NOT aparecer.
- **FR-003**: Cada ítem del historial MUST incluir al menos: fecha de solicitud (ISO-8601 con offset de `America/Bogota`), tipo de certificado, matrícula (pad-left a 8 dígitos al exponer), estado legible tomado de `ta_estado_grafo.descripcion` e indicador de disponibilidad para descarga.
- **FR-004**: Un ítem MUST marcarse disponible para descarga solo cuando el `id_estado` de grafo se reconoce como CERTIFICADO_EMITIDO o DESCARGADA. Un `id_estado` de catálogo no reconocido MUST listarse igual (descripción de `ta_estado_grafo`, `disponibleParaDescarga=false`); MUST NOT rechazar el historial.
- **FR-005**: Una solicitud en estado PAGADA cuyo `archivo` es nulo/ausente MUST mostrarse con estado legible “En proceso de generación” (o texto equivalente de negocio) y `disponibleParaDescarga=false`. Otros estados no descargables MUST NOT usar ese texto solo por ausencia de archivo; se muestra su `estadoLegible` de catálogo (`ta_estado_grafo.descripcion`) y sin opción de descarga.
- **FR-006**: Un historial sin resultados MUST devolverse como HTTP 200 con página/lista vacía y un campo `mensaje` informativo de negocio (texto estable alineado a CA-12.2), sin error técnico.
- **FR-007**: La ausencia o vacío de `tipoDocumento` o `numeroDocumento` MUST producir error de validación HTTP 400.
- **FR-008**: Los resultados MUST estar paginados, ordenados por fecha de solicitud descendente, con tamaño de página por defecto de 10 registros.
- **FR-009**: El listado MUST considerar únicamente solicitudes de servicios de negocio virtual 10 (estándar), 19 (especiales) y 20 (depósitos).
- **FR-010**: El número de documento MUST normalizarse con pad-left a 15 dígitos antes de la comparación.
- **FR-011**: La lógica del listado legado de descarga (`SCISP_Obtener_ListadoSolicitudesDescarga`) MUST reimplementarse sobre el modelo de datos existente con consultas parametrizadas: último `sv_trazabilidad.id_item`, `INNER JOIN ta_estado_grafo`, descripción de catálogo. MUST NOT invocarse el procedimiento almacenado local de listado. MUST NOT validar el `id_estado` contra un enum cerrado. Los procedimientos con linked server de matrículas quedan fuera de esta funcionalidad.
- **FR-012**: El recurso de historial MUST ser distinto del recurso de consulta por orden; MUST NOT fusionarse contratos ni rutas.

**URL temporal de descarga (TKT-021 / HU-13 / RF-22, RF-23)**

- **FR-013**: El sistema MUST generar una URL temporal de acceso al archivo en el almacenamiento definitivo a partir del nombre/clave del objeto (`archivo`), con vigencia de 15 minutos, retornando `{ url, expiraEn }` donde `expiraEn` MUST ser un instante en ISO-8601 con offset.
- **FR-013a**: Para generar la URL MUST bastar un token M2M válido del canal más un `archivo` existente asociado a una solicitud en estado permitido; MUST NOT exigirse `tipoDocumento`/`numeroDocumento` ni vincular la autorización de esta operación a la identidad de negocio del solicitante.
- **FR-014**: La generación de URL MUST permitirse solo si la solicitud asociada está en CERTIFICADO_EMITIDO o DESCARGADA. Si el estado es CERTIFICADO_EMITIDO, tras generar la URL exitosamente el sistema MUST pasar a DESCARGADA y registrar la trazabilidad de esa transición. Si ya está DESCARGADA, MUST emitir una nueva URL y MUST NOT exigir ni duplicar la transición de estado.
- **FR-014a**: Solicitudes en cualquier otro estado MUST NOT obtener URL de descarga; el rechazo MUST ser HTTP **409** (`ConflictoEstadoException` / `CONFLICTO_ESTADO`). MUST NOT usar 400 ni 422 para este caso.
- **FR-015**: Si el archivo no existe en el almacenamiento, el sistema MUST responder 404 al cliente y emitir una alerta interna con identificador de solicitud y nombre de archivo.
- **FR-016**: El servicio MUST ser agnóstico al tipo de contenido del archivo (PDF, ZIP u otro); MUST NOT interpretar ni transformar el contenido.
- **FR-017**: El acceso al archivo MUST realizarse únicamente mediante URL temporal; MUST NOT exponerse URL pública permanente del almacenamiento.
- **FR-018**: Este servicio MUST NOT transmitir el binario del archivo al cliente; la descarga la realiza el cliente contra el almacenamiento usando la URL temporal. URLs expiradas se regeneran invocando de nuevo el mismo flujo.
- **FR-019**: La ausencia o vacío del parámetro `archivo` MUST producir error de validación HTTP 400.

**Consulta por número de orden (TKT-022 / HU-17 / RF-31 complementario)**

- **FR-020**: El sistema MUST permitir consultar los certificados asociados a un número de orden obligatorio (`numOrden`), retornando para cada uno `codVerificacion`, `cntVerificaciones` y `cntVerificados`.
- **FR-021**: Una orden sin certificados MUST retornar HTTP 200 con lista vacía.
- **FR-022**: La ausencia o vacío de `numOrden` MUST producir HTTP 400.
- **FR-023**: Durante el registro parcial de certificados de una orden, la consulta MUST retornar solo los ya persistidos (nivel de aislamiento de lectura committed), sin bloquear ni esperar a los pendientes.
- **FR-024**: Este recurso MUST permanecer separado del historial de solicitudes del solicitante.

**Acceso, seguridad y operación (transversal)**

- **FR-025**: Los tres endpoints del servicio MUST exigir autenticación con token válido del proveedor de identidad institucional del API (Resource Server); sin credenciales → 401/403.
- **FR-026**: El servicio MUST aplicar CORS únicamente a orígenes `*.ccb.org.co` (más orígenes de desarrollo solo en ambientes no productivos, según política institucional).
- **FR-027**: Cada solicitud MUST registrarse en logs estructurados con `correlationId`.
- **FR-028**: Los secretos MUST suministrarse solo por variables de entorno; MUST NOT almacenarse en texto claro en configuración versionada.
- **FR-029**: El servicio MUST NOT generar ni modificar archivos de certificados (motor externo); solo consulta historial, distribuye acceso temporal y marca descarga / consulta por orden.
- **FR-030**: La persistencia MUST realizarse sobre el esquema existente con acceso parametrizado desde la aplicación; MUST NOT introducir lógica de negocio nueva en la base de datos ni un mapeo objeto-relacional acoplado al dominio.

**Rate limiting (protección del servicio)**

- **FR-031**: El sistema MUST limitar las solicitudes de negocio del servicio de descargas a un máximo de 100 por segundo por dirección IP, con un cupo único compartido entre historial, generación de URL temporal y consulta por orden.
- **FR-032**: Al exceder el límite, el sistema MUST rechazar la solicitud e informar el tiempo de espera antes de reintentar.
- **FR-033**: El límite MUST aplicarse de forma independiente por IP; el exceso de una IP MUST NOT afectar a otras.
- **FR-034**: Si el mecanismo de limitación no está disponible, el sistema MUST permitir las solicitudes (fallback permisivo) y registrar el incidente, en lugar de bloquear el servicio completo.
- **FR-035**: El límite de tasa MUST aplicarse a los tres recursos de negocio del servicio; MUST NOT aplicarse a los chequeos de salud (health/readiness).

### Key Entities

- **SolicitudDescargable**: Representa una solicitud del solicitante en el historial; atributos relevantes: fecha, tipo de certificado, matrícula, estado del ciclo de vida, nombre de archivo (si existe), indicador de disponibilidad para descarga.
- **Estado de grafo (`ta_estado_grafo`)**: Catálogo institucional del último `sv_trazabilidad.id_estado`. El historial MUST mostrar su `descripcion` y MUST NOT exigir que el id esté en un enum de aplicación.
- **EstadoSolicitud**: Enum de aplicación para generar URL (HU-13) y, si el id de grafo coincide, marcar descarga: CREADA, GENERADA, ORDEN_PAGO_GENERADA, PAGADA, CERTIFICADO_EMITIDO, DESCARGADA, DEVUELTA, VENCIDA. Solo CERTIFICADO_EMITIDO y DESCARGADA habilitan descarga y generación de URL; la transición con trazabilidad a DESCARGADA ocurre una vez (desde CERTIFICADO_EMITIDO).
- **UrlDescargaTemporal**: Credencial de acceso de corta duración (15 min) al objeto en almacenamiento definitivo; incluye URL y `expiraEn` en ISO-8601 con offset.
- **CertificadoPorOrden**: Certificado asociado a un número de orden de pago; atributos: código de verificación y contadores de verificaciones / verificados.
- **Solicitante**: Identificado por tipo y número de documento (normalizado a 15 dígitos); no se deriva del token M2M del canal.
- **Trazabilidad**: Registro de cambio de estado (p. ej. a DESCARGADA) asociado a la solicitud.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un solicitante con solicitudes recientes obtiene el historial de los últimos 60 días (corte `America/Bogota`) con estados correctos y marca de descarga en al menos el 99 % de las consultas válidas de prueba (CA-12.1, CA-12.5).
- **SC-002**: Consultas sin resultados retornan HTTP 200 con lista vacía y `mensaje` informativo claro; no se reportan como fallos técnicos (CA-12.2).
- **SC-003**: Solicitudes pagadas sin archivo aparecen como “en proceso de generación” y no ofrecen descarga en el 100 % de los casos de prueba (CA-12.3).
- **SC-004**: Parámetros de documento ausentes o vacíos producen rechazo de validación en el 100 % de los casos (CA-12.4).
- **SC-005**: El 95 % de las consultas de historial bajo carga representativa responden en menos de 2 segundos, con paginación y orden por fecha descendente (CA-12.6).
- **SC-006**: Ante archivo válido y estado CERTIFICADO_EMITIDO, con token M2M válido, el 100 % de las pruebas exitosas reciben URL con vigencia de 15 minutos, `expiraEn` en ISO-8601 con offset, estado DESCARGADA y trazabilidad de la transición (CA-13.1).
- **SC-007**: Ante archivo ausente, el 100 % de las pruebas reciben indicación de no disponibilidad al usuario y generan alerta interna usable por soporte (CA-13.2).
- **SC-008**: Tras expiración de la URL (estado ya DESCARGADA), el solicitante puede regenerar acceso con el mismo flujo sin rebuscar el certificado ni forzar una nueva transición de estado; el archivo no es accesible por URL pública permanente (CA-13.3).
- **SC-009**: Consultas por orden retornan códigos y contadores correctos; órdenes vacías → lista vacía; sin orden → rechazo de validación; lecturas durante registro parcial son consistentes con lo ya persistido (CA-17.1–CA-17.4).
- **SC-010**: El 100 % de las invocaciones a los tres recursos sin credenciales válidas son rechazadas (401/403).
- **SC-011**: Una IP que supera 100 req/s en los recursos de negocio es rechazada con indicación de espera; otra IP concurrente no se ve afectada; si el mecanismo de límite no está disponible, el servicio sigue atendiendo (fallback permisivo) y el incidente queda registrado.

## Assumptions

- El andamiaje monorepo y los módulos `descargas-*` ya existen (TKT-001).
- La seguridad compartida como Resource Server del proveedor de identidad institucional del API ya está disponible (TKT-002).
- Las tablas de solicitudes, cotizaciones, trazabilidad y estados ya existen en la base de datos corporativa; este servicio las consume sin crear esquema nuevo de solicitudes.
- Las tablas de verificaciones necesarias para la consulta por orden están disponibles (TKT-005).
- El motor de generación de archivos (backoffice) es externo y escribe el nombre del archivo en la cotización cuando el certificado está emitido; este servicio no genera PDFs/ZIPs.
- El almacenamiento definitivo de archivos es el repositorio institucional de objetos; el acceso al cliente es solo por URL temporal de 15 minutos.
- El portal frontend de historial/descargas (TKT-066 / EPIC-06) está fuera de alcance; este especifica el backend.
- El flujo de afiliados y los procedimientos de matrículas con linked server (EPIC-05) están fuera de alcance.
- Solicitudes, liquidación, carrito y pago (EPIC-04), verificación pública (EPIC-02) y notificaciones/devoluciones (HU-15, HU-16) están fuera de alcance.
- El tamaño de página por defecto del historial es 10 registros (alineado a CA-12.6 / HU-12).
- En historial vacío, el backend incluye un `mensaje` de negocio; el portal (TKT-066) puede mostrarlo tal cual.
- La ventana RN-16 de 60 días se evalúa en zona `America/Bogota`, consistente con el cómputo de vigencia del canal de verificación.
- Los estados legibles expuestos al consumidor son `ta_estado_grafo.descripcion` del último ítem de trazabilidad (paridad SCISP). El enum de aplicación no cierra el catálogo del historial.
- La identidad M2M del token autentica al consumidor del API (portal/BFF/backoffice), no sustituye el documento del solicitante en el historial.
- La generación de URL por `archivo` no revalida la identidad del solicitante; el portal/BFF es responsable de no exponer nombres de archivo a terceros no autorizados.
- El rate limiting del servicio de descargas usa el mismo umbral operativo del canal de verificación: 100 req/s por IP, cupo compartido entre los tres recursos de negocio, fallback permisivo y exclusión de health/readiness.

## Out of Scope

- Portal frontend de historial y descargas (TKT-066 / EPIC-06).
- Flujo de afiliados y procedimientos de matrículas con linked server.
- Solicitudes, liquidación PUP, carrito y pago.
- Servicio público de verificación y portal de verificación.
- Notificación de backoffice / devoluciones (HU-15, HU-16).
- Stream binario del archivo desde el API de descargas.
- Creación/versionado de tablas de solicitudes (ya existen).
- Generación de PDFs/ZIPs por este servicio.
