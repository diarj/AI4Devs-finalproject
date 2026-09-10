# Feature Specification: Consulta inicial del servicio de solicitudes

**Feature Branch**: `011-consulta-solicitudes`

**Created**: 2026-08-13

**Status**: Ready for implementation

**Input**: User description: "Implementar el primer corte de consulta del servicio backend de solicitudes (EPIC-04 / TKT-030, TKT-031, TKT-037 / HU-01, HU-02 / RF-01, RF-02, RF-08, RF-35, RF-36 / RN-09, RN-10, RN-12, RN-13 / RNF-01) en el microservicio `solicitudes` (puerto 8081). El solicitante identifica un inscrito, ve los tipos de certificado emitibles para esa matrícula y el canal obtiene catálogos institucionales estáticos sin consultar el almacén en cada carga. No es liquidación ni carrito: habilita el punto de entrada del flujo estándar para que TKT-032 y el portal (TKT-061) consuman contratos reales."

## Clarifications

### Session 2026-08-13

- Q: Al consultar certificados, ¿cómo se obtiene el estado de proponente (RN-10) y qué ocurre si el inscrito no se puede resolver? → A: Siempre se resuelve primero el inscrito en el registro mercantil. Matrícula desconocida → HTTP 200 + lista vacía + "No hay certificados disponibles para esta matrícula". Registro caído o timeout → HTTP 503, sin invocar el catálogo mercantil. Luego se aplican RN-09/RN-10.
- Q: ¿Quién puede invalidar la caché de catálogos institucionales (`DELETE /catalogos/cache`)? → A: Solo el JWT cuyo `client_id` sea `COGNITO_BACKOFFICE_CLIENT_ID`. Token del canal → HTTP 403 aunque traiga el scope `solicitudes.admin`. Si la propiedad está vacía → 403 para todos (fail-closed). GET de catálogos sigue exigiendo token del canal. El Resource Server (JWKS, issuer, CORS) no se reabre; solo se acepta de forma opt-in un segundo `client_id` de backoffice en `AudienceValidator`.
- Q: ¿Quién pagina la búsqueda de inscritos y cuál es el tamaño máximo de página? → A: Este servicio reenvía `page`/`size` al registro mercantil y retransmite esa página. `page` es **0-based** (default **0**, inválido si `< 0`); `size` default 20, máximo 50. MUST NOT convertir el índice (no sumar 1). El registro es la fuente del contenido de la página.
- Q: ¿Debe aplicarse rate limiting en los recursos de esta feature? → A: Sí. Máximo 100 req/s por IP, cupo compartido entre búsqueda, catálogo de certificados y GET de catálogos institucionales. Al exceder → HTTP **429**, `error.code` = `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"** (indicación de espera para el portal; el header `Retry-After: 1` MAY ir, pero MUST NOT añadirse a CORS `exposedHeaders`). Fallback permisivo si el mecanismo no está disponible; no aplica a health/readiness ni a la invalidación de caché (backoffice).
- Q: ¿Cómo se tratan los criterios de búsqueda en blanco o solo espacios? → A: Se recortan; un valor solo de espacios cuenta como ausente. Si no queda ningún criterio de negocio → HTTP 400, sin invocar el registro.
- Q: ¿De dónde salen formas de pago y opciones de búsqueda (no hay `ta_*` confirmada)? → A: Son **listas fijas de dominio**, no tablas. `formasPago`: 1 Presencial, 2 Electrónico. `opcionesBusqueda`: 1 Matrícula, 2 Identificación, 3 Razón Social, 4 Palabra Clave, 5 Proponente. `opcionesBusquedaEspecial` (no afiliados): 1 Matrícula/Inscripción, 2 Identificación, 3 Razón Social, 4 Palabra Clave (sin Proponente). `tiposDocumento`, `municipios` y `sedes` siguen leyéndose de `ta_clase_identificacion`, `ta_municipios` y `ta_Sede`. MUST NOT inventar ítems ni crear DDL. El portal MUST NOT hardcodear estas listas: las consume del recurso.
- Q: Ante catálogo mercantil caído, ¿cuál es el texto 503 (CA-02.3)? → A: `"El servicio no está disponible en este momento. Intente más tarde."` (mismo texto que el interceptor 503 del portal). MUST NOT filtrar el nombre de la integración (`TiendaWS…`). Si lo que cayó es el registro al resolver el inscrito, se usa CA-01.4.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Buscar un inscrito en el registro mercantil (Priority: P1) 🎯 MVP

Como solicitante (público o afiliado), quiero buscar un inscrito en el registro mercantil por matrícula, NIT, razón social, palabra clave o número de proponente, para identificar a la persona natural o jurídica a la que voy a solicitar certificados.

**Why this priority**: Es el valor central de HU-01 / TKT-030 / RF-01 y el único punto de entrada del flujo estándar. Sin inscrito identificado no hay catálogo (US2) ni liquidación posterior (TKT-032). El portal (TKT-061) consume este contrato; no se implementa aquí la pantalla.

**Independent Test**: Con una matrícula conocida ingresada sin ceros a la izquierda, buscar y verificar que se normaliza a 8 dígitos y se retornan los datos del inscrito; con criterios sin coincidencias, verificar lista vacía y mensaje informativo (no error); con NIT inválido, verificar rechazo de validación sin consultar el registro; con todos los criterios vacíos o solo espacios, verificar HTTP 400 sin consultar el registro; con el registro mercantil caído, verificar indisponibilidad amigable.

**Acceptance Scenarios**:

1. **Given** un inscrito existente con matrícula `00012345` y un consumidor autenticado del canal, **When** busca por matrícula `12345`, **Then** el sistema normaliza la matrícula a 8 dígitos (`00012345`) **antes** de consultar el registro mercantil y retorna el inscrito con al menos: matrícula, NIT, razón social, estado de matrícula, indicador de afiliado (`esAfiliado`), tipo de matrícula y dirección (CA-01.1).
2. **Given** criterios de búsqueda que no coinciden con ningún inscrito, **When** se ejecuta la búsqueda, **Then** el sistema responde de forma exitosa (HTTP 200) con lista vacía y el mensaje informativo estable **"No se encontraron inscritos con los criterios ingresados"**; MUST NOT tratarse como recurso no encontrado (HTTP 404) (CA-01.2).
3. **Given** una razón social o palabra clave que coincide con más de 50 inscritos, **When** se ejecuta la búsqueda, **Then** el sistema reenvía `page` y `size` al registro mercantil (mismos valores, **sin** convertir el índice), retransmite esa página y el consumidor puede pedir la página siguiente; el 95 % de las búsquedas válidas responden en menos de 2 segundos (CA-01.3 / RNF-01). Sin `page` se usa **0** (0-based); sin `size` se usa 20; `size` mayor a 50 o `page` negativo MUST rechazarse con HTTP 400 **sin** consultar el registro.
4. **Given** que el registro mercantil está caído o no responde dentro de 5 segundos, **When** se ejecuta una búsqueda válida, **Then** el sistema responde HTTP 503 con el mensaje amigable **"El servicio de búsqueda no está disponible en este momento, intente nuevamente"**, registra el incidente en logs con `correlationId` y MUST NOT inventar inscritos (CA-01.4).
5. **Given** un NIT con caracteres no numéricos o con longitud mayor a 15 dígitos, **When** se intenta buscar, **Then** el sistema rechaza con error de validación (HTTP 400) y el mensaje **"El NIT debe contener solo dígitos y máximo 15 caracteres"**, **sin** invocar el registro mercantil (CA-01.5).
6. **Given** un NIT numérico de menos de 15 dígitos, **When** la búsqueda es válida, **Then** el sistema lo normaliza con ceros a la izquierda hasta 15 dígitos **antes** de consultar el registro (RN-13).
7. **Given** que no se envía ningún criterio de búsqueda, que todos los enviados están vacíos o solo contienen espacios, o que faltan credenciales válidas del canal, **When** se invoca la consulta, **Then** sin criterios de negocio (tras recortar espacios) → HTTP 400 **sin** invocar el registro; sin credenciales → HTTP 401/403. MAUC MUST NOT exigirse ni validarse en esta operación. Un criterio con valor real junto a otros campos vacíos MUST buscarse con normalización habitual.

---

### User Story 2 - Consultar los certificados emitibles para una matrícula (Priority: P1)

Como solicitante que ya identificó un inscrito, quiero ver los tipos de certificado que puedo pedir para esa matrícula, con nombre, descripción y precio, para decidir qué solicitar **antes** de armar un carrito o liquidar.

**Why this priority**: Completa HU-02 / TKT-031 / RF-02 / RF-08. Es el segundo paso del flujo estándar. TKT-032 y TKT-061 dependen de este catálogo filtrado; sin él no hay selección de certificados.

**Independent Test**: Con una matrícula activa, consultar el catálogo y verificar que no aparecen los tipos excluidos del canal web; con proponente en estado 2800 o 2802, verificar que además no aparece el tipo 7; con matrícula inexistente en el registro, verificar lista vacía y mensaje de negocio **sin** invocar el catálogo mercantil; con el registro mercantil caído, verificar 503 **sin** invocar el catálogo; con matrícula sin tipos emitibles, verificar lista vacía y mensaje de negocio; con el catálogo mercantil no disponible, verificar que no se puede continuar; con Redis de certificados caído, verificar MISS (sí registro/Tienda, no 5xx de caché).

**Acceptance Scenarios**:

1. **Given** un inscrito con matrícula activa y catálogo mercantil disponible, **When** se consultan los certificados de esa matrícula (normalizada a 8 dígitos), **Then** el sistema **primero** resuelve el inscrito en el registro mercantil, **después** consulta el catálogo mercantil y retorna los tipos disponibles con nombre, descripción y precio unitario, **excluyendo siempre** los IDs 8, 13, 14, 19, 20, 21, 22, 23, 24, 25, 26, 27 y 28 (RN-09 / RF-08 / CA-02.1). MUST NOT inventarse ni fijarse en el servicio una lista de tipos: el contenido proviene del catálogo mercantil y solo se filtra por reglas de negocio.
2. **Given** que el inscrito es proponente en estado **2800** o **2802**, **When** se consulta el catálogo, **Then** se excluye **además** el ID 7 (Inscripción de Documentos), junto con los IDs de RN-09 (RN-10 / CA-02.2).
3. **Given** un proponente (u otro inscrito) en **cualquier estado distinto** de 2800 y 2802, **When** se consulta el catálogo, **Then** el ID 7 permanece si el catálogo mercantil lo ofrece; MUST NOT excluirse el ID 7 fuera de esos dos estados.
4. **Given** que el catálogo mercantil no responde en 8 segundos o el aislamiento de fallos ya entregado indica que el servicio no está disponible, **When** se consulta (inscrito ya resuelto), **Then** el sistema responde HTTP 503 con el mensaje **"El servicio no está disponible en este momento. Intente más tarde."** (CA-02.3) y **no permite continuar**. MUST NOT devolverse un catálogo cacheado desde el adaptador de integración. MUST NOT filtrarse el nombre de la integración al cliente.
5. **Given** una matrícula cuyo estado no permite emitir ningún certificado (p. ej. cancelada) o cuyo catálogo, tras aplicar exclusiones, queda vacío, **When** se consulta, **Then** el sistema responde HTTP 200 con lista vacía y el mensaje **"No hay certificados disponibles para esta matrícula"** (CA-02.4). MUST NOT usarse HTTP 404 para este caso de negocio.
6. **Given** una matrícula que **no existe** en el registro mercantil, **When** se consultan sus certificados, **Then** el sistema responde HTTP 200 con lista vacía y el mismo mensaje CA-02.4, y MUST NOT invocar el catálogo mercantil. MUST NOT usarse HTTP 404.
7. **Given** que el registro mercantil está caído o no responde dentro de 5 segundos, **When** se consultan certificados de una matrícula, **Then** el sistema responde HTTP 503 con el mensaje CA-01.4 y MUST NOT invocar el catálogo mercantil. MUST NOT aplicarse RN-09/RN-10 sobre un catálogo parcial ni omitirse RN-10.
8. **Given** una consulta reciente del catálogo de la misma matrícula cuyo resultado aún está vigente en caché, **When** se vuelve a consultar, **Then** la respuesta se entrega desde caché y MUST NOT invocarse de nuevo el registro mercantil ni el catálogo mercantil (RF-36). El tiempo de vigencia (TTL) MUST ser configurable.
9. **Given** que la caché de certificados no está disponible, **When** se consulta una matrícula, **Then** el sistema se comporta como MISS: resuelve el inscrito y consulta el catálogo mercantil; MUST NOT responder 5xx solo porque Redis esté caído. Un PUT fallido MUST NOT convertir en error una consulta ya exitosa.
10. **Given** que faltan credenciales válidas del canal, **When** se consulta el catálogo, **Then** se rechaza con HTTP 401/403. MAUC MUST NOT aplicarse.

---

### User Story 3 - Obtener catálogos institucionales para formularios (Priority: P2)

Como canal digital (portal u otro consumidor autenticado), quiero obtener listas de referencia estáticas —tipos de documento, municipios, sedes, formas de pago, opciones de búsqueda y opciones de búsqueda especial para no afiliados— para armar formularios sin consultar el origen en cada carga de pantalla.

**Why this priority**: Cumple TKT-037 / RF-35 / RF-36. No es el happy path del solicitante, pero desbloquea pantallas posteriores (incluida TKT-061 y el historial que ya consume `tiposDocumento`). Puede entregarse en paralelo a US1/US2 una vez exista el servicio.

**Independent Test**: Pedir un tipo JDBC (`tiposDocumento`) dos veces y verificar que la segunda no consulta `ta_*`; pedir `formasPago` / `opcionesBusqueda` / `opcionesBusquedaEspecial` y verificar los ítems fijos exactos **sin** JDBC; pedir un tipo desconocido y verificar 404; simular caché caída y verificar 200 desde el origen (tabla o dominio); invalidar la caché **con credenciales de backoffice** y verificar que el siguiente pedido de un tipo JDBC vuelve a la tabla; intentar invalidar con token del canal y verificar HTTP 403.

**Acceptance Scenarios**:

1. **Given** un tipo respaldado por tabla (`tiposDocumento`, `municipios`, `sedes`) y caché vacía o vencida, **When** el canal lo solicita, **Then** el sistema lee `ta_clase_identificacion` / `ta_municipios` / `ta_Sede`, guarda el resultado en caché y responde HTTP 200 (RF-35, RF-36). MUST NOT invocarse SP locales.
2. **Given** `formasPago`, `opcionesBusqueda` u `opcionesBusquedaEspecial` y caché vacía o vencida, **When** el canal lo solicita, **Then** el sistema responde HTTP 200 con la lista fija de dominio (ítems exactos de FR-018), guarda en caché y MUST NOT consultar SQL Server.
3. **Given** que el mismo tipo se solicitó hace un instante y la entrada de caché sigue vigente, **When** se solicita de nuevo, **Then** la respuesta proviene de la caché **sin** consultar el origen (tabla o dominio).
4. **Given** que la caché no está disponible, **When** se solicita un tipo conocido, **Then** el sistema responde HTTP 200 desde el origen (tabla o dominio); MUST NOT fallar la operación solo porque la caché esté caída.
5. **Given** un `{tipo}` que no pertenece a los seis tipos publicados, **When** se solicita, **Then** el sistema responde HTTP 404.
6. **Given** un operador interno autenticado con **credenciales dedicadas de backoffice/administración**, **When** invalida la caché de catálogos, **Then** se borran las seis entradas; el siguiente pedido de un tipo JDBC vuelve a leer la tabla; el de un tipo fijo vuelve al dominio.
7. **Given** que faltan credenciales válidas del canal, **When** se consulta un catálogo institucional, **Then** se rechaza con HTTP 401/403. MAUC MUST NOT aplicarse.
8. **Given** un consumidor autenticado solo con token del canal (aunque el JWT traiga el scope `solicitudes.admin`), **When** intenta invalidar la caché, **Then** el sistema responde HTTP 403 y MUST NOT borrar entradas.
9. **Given** cualquier tipo publicado, **When** se define la vigencia de caché, **Then** el TTL MUST ser configurable **por tipo** (un catálogo más estático puede durar más que uno más dinámico).

---

### Edge Cases

- ¿Qué ocurre si la matrícula llega sin ceros a la izquierda? → Se normaliza a 8 dígitos antes de consultar el registro o el catálogo (RN-12).
- ¿Qué ocurre si el NIT llega sin ceros a la izquierda pero es solo dígitos y tiene ≤ 15 caracteres? → Se normaliza a 15 dígitos y sí se consulta el registro (RN-13).
- ¿Qué ocurre si el NIT tiene letras, símbolos o más de 15 dígitos? → HTTP 400, sin consulta externa (CA-01.5).
- ¿Qué ocurre si la matrícula tiene más de 8 dígitos o caracteres no numéricos? → HTTP 400 de validación, sin consulta externa.
- ¿Qué ocurre si no se envía ningún criterio de búsqueda, o todos están vacíos o solo tienen espacios? → Se recortan; quedan ausentes → HTTP 400; MUST NOT invocarse el registro mercantil. `page`/`size` no cuentan como criterio de negocio.
- ¿Qué ocurre si hay 0 coincidencias? → HTTP 200, lista vacía + mensaje CA-01.2; no 404.
- ¿Qué ocurre si hay 1–50 coincidencias? → HTTP 200 con la página que devolvió el registro (o la primera por defecto: `page` 0, `size` 20).
- ¿Qué ocurre si hay más de 50 coincidencias? → El consumidor pide la página siguiente (`page`/`size` reenviados al registro sin convertir el índice); P95 < 2 s (CA-01.3). MUST NOT materializarse aquí la lista completa.
- ¿Qué ocurre si `size` es mayor a 50, no es positivo o `page` es negativo? → HTTP 400 de validación, sin consulta al registro.
- ¿Qué ocurre si el registro mercantil supera 5 segundos o está caído? → HTTP 503 + mensaje CA-01.4 + log con `correlationId`.
- ¿Qué ocurre si el inscrito es proponente 2800 o 2802? → El catálogo web excluye también el ID 7 (RN-10).
- ¿Qué ocurre si el inscrito es proponente en otro estado? → El ID 7 permanece si el catálogo mercantil lo ofrece.
- ¿Qué ocurre si la matrícula está cancelada o no tiene tipos emitibles tras el filtro? → HTTP 200, lista vacía + mensaje CA-02.4; no 404.
- ¿Qué ocurre si la matrícula no existe en el registro mercantil al consultar certificados? → Se resuelve el inscrito primero; HTTP 200, lista vacía + mensaje CA-02.4; MUST NOT invocarse el catálogo mercantil; no 404.
- ¿Qué ocurre si el registro mercantil está caído o supera 5 segundos al consultar certificados? → HTTP 503 + CA-01.4; MUST NOT invocarse el catálogo mercantil; MUST NOT omitirse RN-10 ni devolver un catálogo solo con RN-09.
- ¿Qué ocurre si el catálogo mercantil no responde o el aislamiento de fallos está abierto? → HTTP 503 + CA-02.3 (`"El servicio no está disponible en este momento. Intente más tarde."`); no se continúa; MUST NOT filtrarse `TiendaWS` ni otro nombre de integración. (Solo se llega a este paso si el inscrito ya se resolvió.)
- ¿Qué ocurre en un acierto de caché del catálogo de certificados? → Se responde el resultado vigente; no se vuelve a consultar el registro mercantil ni el catálogo mercantil.
- ¿Qué ocurre si Redis de certificados no está disponible? → Se trata como MISS: se resuelve el inscrito y se consulta Tienda. MUST NOT 5xx solo por caché. Un PUT fallido no convierte en error una consulta ya exitosa.
- ¿Qué ocurre si se pide un tipo de catálogo institucional desconocido? → HTTP 404.
- ¿Qué ocurre si se pide `formasPago`? → HTTP 200 con exactamente 1 Presencial y 2 Electrónico; MUST NOT consultar SQL Server.
- ¿Qué ocurre si se pide `opcionesBusqueda`? → HTTP 200 con exactamente 1 Matrícula, 2 Identificación, 3 Razón Social, 4 Palabra Clave, 5 Proponente; MUST NOT consultar SQL Server.
- ¿Qué ocurre si se pide `opcionesBusquedaEspecial`? → HTTP 200 con exactamente 1 Matrícula/Inscripción, 2 Identificación, 3 Razón Social, 4 Palabra Clave; MUST NOT incluir Proponente ni consultar SQL Server.
- ¿Qué ocurre si la caché institucional no está disponible? → Los tipos JDBC responden 200 desde `ta_*`; los tipos fijos responden 200 desde el dominio (degradado).
- ¿Qué ocurre tras invalidar la caché de catálogos (solo backoffice)? → El siguiente GET de un tipo JDBC vuelve a la tabla; el de un tipo fijo vuelve al dominio.
- ¿Qué ocurre si el canal (token de portal/M2M de negocio) intenta invalidar la caché? → HTTP 403 aunque el JWT traiga `solicitudes.admin`; las entradas permanecen. Un tercer `client_id` (ni canal ni backoffice) → 401 en el Resource Server.
- ¿Qué ocurre sin token del canal? → 401/403 en búsqueda, catálogo de certificados y GET de catálogos institucionales. La invalidación sin credencial de backoffice → 401/403.
- ¿Qué ocurre si una IP supera 100 req/s en los GET de negocio? → HTTP 429, `error.code` = `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"** (esa es la indicación de espera para el canal). Header `Retry-After: 1` opcional para clientes no browser. MUST NOT añadir `Retry-After` a CORS `exposedHeaders`. Otras IPs no afectadas. Health/readiness e invalidación de caché no consumen este cupo.
- ¿Qué ocurre si el mecanismo de rate limiting no está disponible? → Fallback permisivo + registro del incidente; el servicio sigue atendiendo.
- ¿Qué ocurre con un token MAUC en lugar del token del canal? → No habilita el acceso; MAUC no protege ni sustituye estos recursos.
- ¿Qué ocurre con un origen fuera de `*.ccb.org.co`? → Rechazo según la política CORS institucional ya entregada.

## Requirements *(mandatory)*

### Functional Requirements

**Búsqueda de inscritos (TKT-030 / HU-01 / RF-01 / RN-12, RN-13 / RNF-01)**

- **FR-001**: El sistema MUST permitir buscar inscritos en el registro mercantil por uno o más de estos criterios: matrícula, NIT, razón social, palabra clave y número de proponente (RF-01). El recurso publicado para el canal es `GET /api/v1/inscritos`.
- **FR-002**: Al menos un criterio de negocio (matrícula, NIT, razón social, palabra clave o número de proponente) MUST ser obligatorio. Cada criterio MUST recortarse; un valor vacío o solo espacios MUST tratarse como ausente. Si tras recortar no queda ninguno, el sistema MUST responder HTTP 400 y MUST NOT invocar el registro mercantil. `page` y `size` MUST NOT satisfacer este requisito.
- **FR-003**: La matrícula MUST normalizarse con ceros a la izquierda hasta 8 dígitos **antes** de cualquier consulta al registro o al catálogo (RN-12). Una matrícula con caracteres no numéricos o longitud mayor a 8 MUST rechazarse con HTTP 400 sin consulta externa.
- **FR-004**: El NIT MUST aceptarse solo si contiene únicamente dígitos y tiene como máximo 15 caracteres. Si es válido y tiene menos de 15 dígitos, MUST normalizarse con ceros a la izquierda hasta 15 **antes** de consultar el registro (RN-13). Un NIT con caracteres no numéricos o longitud mayor a 15 MUST producir HTTP 400 con el mensaje **"El NIT debe contener solo dígitos y máximo 15 caracteres"** y MUST NOT invocar el registro mercantil (CA-01.5).
- **FR-005**: Cada inscrito retornado MUST exponer al menos: matrícula (ya normalizada a 8 dígitos), NIT, razón social, estado de matrícula, `esAfiliado`, tipo de matrícula y dirección (CA-01.1).
- **FR-006**: Una búsqueda sin coincidencias MUST responder HTTP 200 con lista/página vacía y el mensaje **"No se encontraron inscritos con los criterios ingresados"** (CA-01.2). MUST NOT usarse HTTP 404 para “sin resultados”.
- **FR-007**: Los resultados MUST entregarse paginados. `page` MUST ser **0-based** (default **0**); un `page` negativo MUST producir HTTP 400 **sin** invocar el registro. El `size` por defecto es 20 y el máximo es 50. Un `size` mayor a 50 o no positivo MUST producir HTTP 400 **sin** invocar el registro. Este servicio MUST reenviar al registro mercantil los mismos `page` y `size` ya validados y retransmitir la página que este devuelva; MUST NOT convertir el índice (no sumar 1) ni materializar ni recortar localmente la lista completa. Ante más de 50 coincidencias el consumidor MUST poder pedir la página siguiente (CA-01.3).
- **FR-008**: La consulta al registro mercantil MUST abandonarse si no hay respuesta en 5 segundos. En timeout o caída, el sistema MUST responder HTTP 503 con el mensaje **"El servicio de búsqueda no está disponible en este momento, intente nuevamente"** y registrar el error con `correlationId` (CA-01.4).
- **FR-009**: El indicador `esAfiliado` MUST exponerse como dato del inscrito. Esta feature MUST NOT iniciar login de afiliado ni liquidación con beneficio.

**Catálogo de certificados por matrícula (TKT-031 / HU-02 / RF-02, RF-08 / RN-09, RN-10 / RF-36)**

- **FR-010**: El sistema MUST permitir consultar los tipos de certificado disponibles para una matrícula. El recurso publicado es `GET /api/v1/inscritos/{matricula}/certificados`. La matrícula del recurso MUST normalizarse a 8 dígitos antes de consultar (RN-12).
- **FR-011**: Cada tipo retornado MUST incluir al menos nombre, descripción y precio unitario. El contenido MUST provenir del catálogo mercantil institucional; MUST NOT inventarse ni fijarse en este servicio una lista de tipos o de precios.
- **FR-012**: El catálogo web MUST excluir **siempre** los IDs 8, 13, 14, 19, 20, 21, 22, 23, 24, 25, 26, 27 y 28 (RN-09 / RF-08 / CA-02.1).
- **FR-013**: Si el inscrito es proponente en estado 2800 o 2802, el catálogo MUST excluir **además** el ID 7 (RN-10 / CA-02.2). En cualquier otro estado el ID 7 MUST permanecer si el catálogo mercantil lo ofrece.
- **FR-014**: El estado de proponente usado para RN-10 MUST tomarse de los datos del inscrito en el registro mercantil (el mismo que expone la búsqueda). Toda consulta de certificados MUST resolver primero ese inscrito (matrícula ya normalizada). Si no existe → HTTP 200, lista vacía y mensaje CA-02.4, **sin** invocar el catálogo mercantil. Si el registro está caído o supera 5 segundos → HTTP 503 con mensaje CA-01.4, **sin** invocar el catálogo mercantil. MUST NOT pedirse al consumidor que envíe “es proponente restringido”. MUST NOT aplicarse RN-09/RN-10 sobre un catálogo cuando el inscrito no se pudo resolver.
- **FR-015**: Si el catálogo mercantil no responde en 8 segundos o el aislamiento de fallos ya entregado indica indisponibilidad, el sistema MUST responder HTTP 503 con el mensaje **"El servicio no está disponible en este momento. Intente más tarde."** (CA-02.3) y MUST NOT permitir continuar. MUST NOT sustituirse la respuesta por un catálogo de respaldo inventado. MUST NOT exponerse al cliente el nombre de la integración (`TiendaWS` u otro). El handler MUST sustituir el mensaje de infraestructura por CA-02.3.
- **FR-016**: Si no hay tipos emitibles tras aplicar las exclusiones (p. ej. matrícula cancelada), el sistema MUST responder HTTP 200 con lista vacía y el mensaje **"No hay certificados disponibles para esta matrícula"** (CA-02.4). MUST NOT usarse HTTP 404 para este caso.
- **FR-017**: El resultado del catálogo de certificados MUST cachearse con TTL configurable (RF-36). Un acierto de caché para la misma matrícula (ya normalizada) MUST NOT volver a invocar el registro mercantil ni el catálogo mercantil. La clave de caché MUST incorporar la matrícula normalizada para no mezclar exclusiones de distintos inscritos. MUST NOT cachearse una respuesta 503 ni el resultado de una matrícula no resuelta como si fuera un catálogo emitible. Si la caché no está disponible, el recurso MUST comportarse como MISS: resolver el inscrito y consultar el catálogo mercantil. MUST NOT fallar solo por ausencia de caché. Un PUT fallido MUST NOT convertir en error una consulta ya exitosa.

**Catálogos institucionales estáticos (TKT-037 / RF-35, RF-36)**

- **FR-018**: El sistema MUST exponer `GET /api/v1/catalogos/{tipo}` para seis tipos. MUST NOT crearse esquema nuevo. El portal MUST NOT fijar estas listas: las consume del recurso.
  - Origen **JDBC** (tablas existentes; MUST NOT invocarse SP locales): `tiposDocumento` → `ta_clase_identificacion`; `municipios` → `ta_municipios`; `sedes` → `ta_Sede`.
  - Origen **dominio** (listas fijas; MUST NOT consultar SQL Server ni inventar ítems):
    - `formasPago`: `1` Presencial, `2` Electrónico.
    - `opcionesBusqueda`: `1` Matrícula, `2` Identificación, `3` Razón Social, `4` Palabra Clave, `5` Proponente.
    - `opcionesBusquedaEspecial` (no afiliados): `1` Matrícula/Inscripción, `2` Identificación, `3` Razón Social, `4` Palabra Clave. MUST NOT incluir Proponente.
- **FR-019**: La primera solicitud de un tipo (caché vacía o vencida) MUST leer el origen (tabla `ta_*` o constante de dominio, según FR-018) y guardar el resultado en caché. Una segunda solicitud inmediata del mismo tipo MUST responder desde caché sin volver al origen (RF-36).
- **FR-020**: El TTL de caché MUST ser configurable por tipo de catálogo.
- **FR-021**: Si la caché no está disponible, el recurso MUST responder HTTP 200 leyendo el origen (modo degradado). MUST NOT fallar solo por ausencia de caché.
- **FR-022**: Un `{tipo}` desconocido MUST responder HTTP 404.
- **FR-023**: El sistema MUST exponer `DELETE /api/v1/catalogos/cache` como recurso interno de administración. MUST autorizarse **solo** si el claim `client_id` del JWT es igual a `COGNITO_BACKOFFICE_CLIENT_ID` (`security.cognito.backoffice-client-id`). Si esa propiedad está vacía, el DELETE MUST responder HTTP 403 a cualquier invocación (fail-closed). Un token del canal (otro `client_id`) MUST recibir HTTP 403 y MUST NOT invalidar, **aunque** traiga el scope `solicitudes.admin`. Un JWT de un tercer cliente (ni canal ni backoffice) MUST rechazarse en el Resource Server (HTTP 401). El scope `solicitudes.admin` es el que el cliente de backoffice pide en Cognito (operación); MUST NOT usarse como regla OR de autorización. Tras una invalidación autorizada, el siguiente GET MUST volver al origen (tabla o dominio) y a guardar en caché. MUST evictarse las seis claves.

**Acceso, seguridad, calidad y operación (transversal)**

- **FR-024**: Búsqueda, catálogo de certificados y GET de catálogos institucionales MUST exigir un token válido del Resource Server institucional del API (modelo máquina a máquina del canal). Sin credenciales → HTTP 401/403. La invalidación de caché MUST usar credenciales de backoffice (FR-023), no el token del canal. MAUC MUST NOT proteger ni sustituir estos recursos.
- **FR-025**: El servicio MUST aplicar la política CORS institucional ya entregada (orígenes `*.ccb.org.co`; orígenes de desarrollo solo en no-productivo).
- **FR-026**: Cada solicitud MUST registrarse en logs estructurados con `correlationId`. MUST NOT registrarse NIT, documento u otros datos personales en claro.
- **FR-027**: Los secretos MUST suministrarse solo por variables de entorno; MUST NOT almacenarse en texto claro en configuración versionada.
- **FR-028**: Esta feature MUST NOT liquidar, crear solicitante, carrito, cotización, trazabilidad, orden de pago ni notificación de backoffice.
- **FR-029**: Toda regla de negocio nueva de esta feature (normalización de matrícula y NIT, filtro del catálogo web, exclusión por estado de proponente, mensajes de vacío e indisponibilidad) MUST especificarse con una prueba que falle **antes** de escribir el comportamiento (constitución VIII). El ciclo aplica al dominio, al caso de uso y al recurso publicado.
- **FR-030**: Los GET de negocio de esta feature (búsqueda, catálogo de certificados y catálogos institucionales) MUST aplicar un límite de 100 req/s por IP con cupo compartido entre esos tres recursos. Health y readiness MUST quedar fuera del cupo. La invalidación de caché (backoffice) MUST NOT consumir este cupo. Al exceder el cupo el sistema MUST responder HTTP **429** con `error.code` = `RATE_LIMIT_EXCEDIDO` y el mensaje **"Demasiadas solicitudes; reintente más tarde"**. MAY incluir el header `Retry-After: 1`. MUST NOT añadir `Retry-After` a CORS `exposedHeaders`. La indicación de espera para el canal (TKT-061) es el mensaje del cuerpo, no el header. Si el mecanismo de límite no está disponible, el servicio MUST seguir atendiendo (fallback permisivo) y MUST registrar el incidente.

### Key Entities

- **Inscrito**: Persona natural o jurídica del registro mercantil. Atributos mínimos: matrícula (8 dígitos), NIT, razón social, estado de matrícula, `esAfiliado`, tipo de matrícula, dirección. El estado de proponente (2800/2802 u otro) se toma de este inscrito **antes** de filtrar el catálogo; sin inscrito resuelto no hay consulta al catálogo mercantil.
- **CriterioBusqueda**: Conjunto de filtros enviados por el canal (matrícula, NIT, razón social, palabra clave, número de proponente) más `page` y `size`. Cada filtro de negocio se recorta; vacío o solo espacios = ausente. Al menos un filtro de negocio es obligatorio. Matrícula y NIT se normalizan o se rechazan antes de salir al registro. `page` es 0-based, default 0; `size` por defecto 20, máximo 50. `page`/`size` se reenvían al registro **sin** convertir el índice y no sustituyen un filtro de negocio.
- **TipoCertificado**: Tipo emitible para una matrícula, con identificador, nombre, descripción y precio unitario. El conjunto visible en el canal web es el catálogo mercantil menos las exclusiones RN-09 y, si aplica, RN-10.
- **CatalogoInstitucional**: Lista de referencia identificada por tipo. Seis slugs: `tiposDocumento`, `municipios`, `sedes` (origen JDBC / `ta_*`); `formasPago`, `opcionesBusqueda`, `opcionesBusquedaEspecial` (origen dominio, ítems de FR-018). Se sirve con caché de TTL configurable.
- **ItemCatalogo**: Elemento de un catálogo (`id` y `etiqueta` visibles para formularios). En tipos fijos el `id` es el número de negocio (`"1"`, `"2"`, …). El portal no fija estos valores.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100 % de las búsquedas por matrícula válida, el valor consultado al registro tiene 8 dígitos (ceros a la izquierda si hacía falta) y el inscrito retornado incluye matrícula, NIT, razón social, estado, `esAfiliado`, tipo de matrícula y dirección (CA-01.1 / RN-12).
- **SC-002**: El 100 % de las búsquedas sin coincidencias responden como éxito con lista vacía y el texto **"No se encontraron inscritos con los criterios ingresados"**; ninguna se reporta como “no encontrado” técnico (CA-01.2).
- **SC-003**: El 95 % de las búsquedas válidas, incluida una con más de 50 coincidencias navegada por páginas de como máximo 50, responden en menos de 2 segundos (CA-01.3 / RNF-01). El 100 % de las peticiones con `size` > 50 se rechazan con validación y cero invocaciones al registro.
- **SC-004**: Ante registro mercantil caído o sin respuesta en 5 segundos, el 100 % de las pruebas reciben el mensaje **"El servicio de búsqueda no está disponible en este momento, intente nuevamente"** y el incidente queda trazable por `correlationId` (CA-01.4).
- **SC-005**: El 100 % de los NIT con caracteres no numéricos o longitud mayor a 15 se rechazan con validación y **cero** invocaciones al registro mercantil (CA-01.5).
- **SC-006**: El 100 % de los catálogos web excluyen los IDs 8, 13, 14 y 19–28, con nombre, descripción y precio en los tipos restantes (CA-02.1 / RN-09).
- **SC-007**: El 100 % de las consultas de proponente en estado 2800 o 2802 excluyen también el ID 7; en cualquier otro estado el ID 7 no se excluye por esta regla (CA-02.2 / RN-10).
- **SC-008**: Ante catálogo mercantil no disponible, el 100 % de las pruebas reciben HTTP 503 con el texto **"El servicio no está disponible en este momento. Intente más tarde."** (CA-02.3) y no pueden continuar; no se entrega un catálogo inventado ni el nombre de la integración.
- **SC-009**: El 100 % de las matrículas sin tipos emitibles **y** el 100 % de las matrículas inexistentes en el registro responden como éxito con lista vacía y el texto **"No hay certificados disponibles para esta matrícula"** (CA-02.4); en el caso inexistente el catálogo mercantil no se invoca.
- **SC-010**: Tras una primera carga de un catálogo institucional, una segunda solicitud inmediata del mismo tipo no vuelve al origen (tabla o dominio); el TTL es distinto o configurable por tipo; si la caché no está disponible, la solicitud sigue siendo exitosa. El 100 % de las respuestas de `formasPago`, `opcionesBusqueda` y `opcionesBusquedaEspecial` coinciden con los ítems de FR-018 y no invocan SQL Server (criterios TKT-037 / RF-36).
- **SC-011**: Tras invalidar la caché de catálogos **con JWT cuyo `client_id` es el de backoffice**, la siguiente solicitud de un tipo JDBC vuelve a leer la tabla y la de un tipo fijo vuelve al dominio. El 100 % de los intentos de invalidación con token del canal (aunque traiga `solicitudes.admin`) reciben HTTP 403 y no borran la caché.
- **SC-012**: El 100 % de las invocaciones a búsqueda, catálogo de certificados y GET de catálogos institucionales sin credenciales válidas del canal son rechazadas (401/403); ninguna exige ni acepta MAUC como sustituto.
- **SC-013**: Ante registro mercantil caído o sin respuesta en 5 segundos durante la consulta de certificados, el 100 % de las pruebas reciben HTTP 503 con CA-01.4 y **cero** invocaciones al catálogo mercantil.
- **SC-014**: Una IP que supera 100 req/s en los GET de negocio recibe HTTP **429** con `error.code` = `RATE_LIMIT_EXCEDIDO` y el texto **"Demasiadas solicitudes; reintente más tarde"**; otra IP concurrente no se ve afectada; health/readiness e invalidación de caché no cuentan en el cupo; si el mecanismo de límite no está disponible, el servicio sigue atendiendo (fallback permisivo) y el incidente queda registrado.
- **SC-015**: El 100 % de las búsquedas sin ningún criterio de negocio tras recortar espacios (incluidos todos vacíos o solo espacios) se rechazan con validación y **cero** invocaciones al registro; una búsqueda con al menos un criterio con valor real y el resto vacíos sí consulta el registro.

## Assumptions

- El andamiaje del microservicio de solicitudes y las capas de dominio / aplicación / infraestructura / API ya existen (TKT-001).
- La protección de endpoints como Resource Server institucional (máquina a máquina) y CORS `*.ccb.org.co` ya están entregados (TKT-002). JWKS, issuer y CORS **no** se reabren. Esta feature **extiende de forma opt-in** `AudienceValidator` para un segundo `client_id` de backoffice (`security.cognito.backoffice-client-id`); si la propiedad está vacía, el comportamiento de TKT-002 no cambia (descargas/verificación). Los GET de negocio exigen token del canal. `DELETE /catalogos/cache` se autoriza por `client_id` de backoffice (FR-023), no por un esquema de auth nuevo ni por OR de scopes.
- El adaptador del catálogo mercantil (TiendaWS) con timeout de 8 s y aislamiento de fallos ya está entregado (TKT-003). Ante fallo, el adaptador señala “servicio no disponible” y **no** devuelve un catálogo cacheado propio. Esta feature reutiliza ese puerto; no modifica WCF legacy.
- La caché institucional local ya está disponible (TKT-004). Se usa como aceleración, no como almacén primario de catálogos.
- La configuración por ambiente ya está entregada (TKT-007). TTL de caché y timeouts se parametrizan; no se codifican secretos.
- Las tablas `ta_clase_identificacion`, `ta_municipios` y `ta_Sede` ya existen; no hay migración de esquema. Formas de pago y opciones de búsqueda **no** tienen `ta_*`: son invariantes de dominio (FR-018). `opcionesBusquedaEspecial` es el catálogo de búsqueda para no afiliados (sin Proponente); TKT-061 lo consume, no se implementa la pantalla aquí.
- El registro mercantil se consulta por el servicio REST de inscritos ya conocido por el canal (timeout 5 s). El contrato de combinación de criterios (AND/OR) y el contenido de cada página los define ese servicio; este corte recorta criterios, trata vacío/espacios como ausente, envía los criterios ya normalizados o rechazados **y** `page`/`size` (**0-based**, default `page=0` / `size=20`, máximo 50) **sin** convertir el índice, y retransmite la página. MUST NOT descargarse aquí el resultado completo para paginarlo en memoria. El portal puede enviar campos no usados como cadena vacía; eso no es un criterio.
- El estado de proponente 2800/2802 viaja en los datos del inscrito (registro mercantil). No se pide un flag extra al consumidor. La consulta de certificados siempre resuelve ese inscrito primero; matrícula desconocida = vacío de negocio (CA-02.4), no 404; registro caído = 503 sin catálogo mercantil.
- La caché del catálogo de certificados se clavea por matrícula normalizada para no reutilizar exclusiones de otro inscrito. No se cachean 503 ni matrículas no resueltas como catálogo emitible. Redis caído = MISS + log WARN; el origen (registro + Tienda) sigue siendo la fuente.
- Tamaño de página por defecto de la búsqueda: `page` 0, `size` 20. Máximo: 50 por petición. El umbral de “más de 50 coincidencias” (CA-01.3) se cubre pidiendo más páginas al registro, no con un tope duro del total ni con paginación local de la lista completa.
- Los formateadores de matrícula (8 dígitos) y NIT (15 dígitos) nacen en el dominio de solicitudes. Un corte posterior (TKT-048) los reutilizará; extraerlos al núcleo compartido es un refactor opcional, no un requisito de este corte.
- TKT-061 (pantallas del portal) consume estos contratos y está fuera de alcance. Los mensajes de negocio aquí definidos son el texto estable que el portal puede mostrar tal cual.
- TDD (constitución VIII) es obligatorio: prueba en rojo antes del dominio, del caso de uso y del recurso. No sustituye los criterios de éxito de negocio.
- Código CCB `0204` no cambia en este corte; no se expone un recurso nuevo por ese código.
- El rate limiting de esta feature usa el mismo umbral y contrato de error del canal de verificación y de descargas: 100 req/s por IP, HTTP 429, `RATE_LIMIT_EXCEDIDO`, mensaje **"Demasiadas solicitudes; reintente más tarde"**, fallback permisivo y exclusión de health/readiness. `Retry-After` no se añade a CORS `exposedHeaders`. La invalidación de caché queda fuera del cupo porque exige credencial de backoffice.

## Out of Scope

- Liquidación PUP, carrito, alta de solicitante, cotización, trazabilidad, pasarela, pago en cero, notificación de backoffice y devolución (TKT-032 a TKT-036).
- Login MAUC, liquidación de afiliados, matrícula principal SHD, especiales, depósitos, costumbres mercantiles y app móvil (EPIC-05).
- Pantallas del Portal Certificados (TKT-061 consume estos contratos; no se implementan aquí).
- Historial y descarga de certificados (EPIC-03 / TKT-020–022, ya entregados).
- Modificar servicios WCF legacy, stored procedures locales, o reabrir JWKS / issuer / CORS del Resource Server (TKT-002). La audiencia dual opt-in de backoffice no es un esquema de auth nuevo.
- Inventar listas fijas de tipos de documento o de certificados en el servicio: el catálogo web se **filtra** por reglas de negocio; no se hardcodea el contenido del catálogo mercantil.
- Inventar ítems distintos a FR-018 en `formasPago` / `opcionesBusqueda` / `opcionesBusquedaEspecial`, o persistir esas listas en tablas nuevas.
- Crear o versionar tablas de catálogos (las tres `ta_*` de tipos/municipios/sedes ya existen; no hay changelog de esquema en esta feature).
- Países, municipios con jurisdicción CCB, CIIU y CIIU SHD (`Obtener_ListadoGenericoCombo` tipos 1, 4, 5, 6) — TKT-052 / EPIC-05.
