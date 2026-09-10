# Feature Specification: Portal Certificados — Historial y Descargas

**Feature Branch**: `010-portal-historial-descargas`

**Created**: 2026-08-13

**Status**: Ready for planning

**Input**: User description: "Implementar el módulo de historial y descargas del Portal Certificados (EPIC-06 / TKT-066 / HU-12, HU-13 / RF-21, RF-22, RF-23, RF-24, RF-37 / RN-16 / RNF-04, RNF-19) como pantalla transaccional de la SPA `frontend/portal-certificados`. El solicitante consulta sus solicitudes de los últimos 60 días por tipo y número de documento, ve estados visuales diferenciados y descarga el archivo emitido mediante una URL temporal de 15 minutos. No es un rediseño: completa el esqueleto `/descargas` dejado por TKT-060 con el look & feel del Servicio Virtual CCB."

## Clarifications

### Session 2026-08-13

- Q: ¿Cómo debe el portal detectar que la URL temporal expiró y mostrar «Regenerar URL» (CA-13.3), sin volver a buscar el historial? → A: Reloj en cliente: usar `expiraEn` en memoria; al vencer, mostrar «Regenerar URL» sin llamar al almacenamiento.
- Q: ¿Qué datos debe ver el solicitante en cada fila del historial, además del estado? → A: Dos columnas; la celda **Solicitud** incluye número, fecha, tipo de certificado y matrícula como líneas secundarias.
- Q: ¿Qué número debe mostrar el índice «Se encontraron N resultados…»? → A: N = total de la consulta en la ventana de 60 días; la página sigue mostrando como máximo 10 filas.
- Q: Tras un «Descargar» exitoso, ¿debe la fila pasar a «Descargada» sin volver a buscar el historial? → A: Actualizar en memoria esa fila a DESCARGADA tras URL exitosa; no reconsultar el historial.
- Q: Si el tipo es NIT, ¿qué validación aplica al Dígito de Verificación? → A: Obligatorio si NIT: exactamente 1 dígito (0–9); sin checksum.
- Q: ¿Tipos de Identificación es una lista desplegable y de dónde salen las opciones? → A: Sí: selector institucional (no texto libre). Las opciones se cargan con `GET /api/v1/catalogos/{tipo}` (`tiposDocumento`). Esta pantalla no carga municipios, sedes, formas de pago ni opciones de búsqueda.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Consultar el historial de solicitudes recientes (Priority: P1) 🎯 MVP

Como solicitante (público, afiliado o de depósitos) que ya pagó o tiene trámites recientes, quiero consultar mis solicitudes de certificados de los últimos 60 días indicando mi tipo y número de documento, para ver el estado de cada una y saber cuáles puedo descargar, sin exponer un historial ilimitado.

**Why this priority**: Es el valor central de HU-12 / RF-21 / RF-37 / RN-16 y el punto de entrada de la pantalla. Sin listado no hay forma de descubrir archivos descargables. Sustituye la maqueta estática de `/descargas` (TKT-060) por el flujo real.

**Independent Test**: Con un documento que tenga solicitudes dentro y fuera de la ventana de 60 días, completar el formulario, pulsar “Buscar” y verificar que solo aparecen las recientes, paginadas de 10 en 10 con “Anterior” / “Siguiente”, con columnas Solicitud y Estado, y que cada celda Solicitud muestra número, fecha, tipo de certificado y matrícula; con un documento sin solicitudes, verificar el mensaje informativo de negocio (no un error técnico).

**Acceptance Scenarios**:

1. **Given** el solicitante en “Descarga de certificados”, **When** carga la pantalla, **Then** ve breadcrumb “Solicitudes › Descarga de certificados”, título “Descarga de certificados”, el texto institucional de 60 días calendario y el formulario (lista desplegable institucional **Tipos de Identificación** con placeholder “Seleccione” → Número de Identificación → Dígito de Verificación solo si el tipo es NIT → “Buscar”), **sin** stepper. Las opciones del desplegable MUST provenir del catálogo `tiposDocumento`; MUST NOT ser un campo de texto libre ni una lista fija en la pantalla.
2. **Given** tipo y número de documento válidos y solicitudes de los últimos 60 días, **When** pulsa “Buscar”, **Then** ve una lista con índice “Se encontraron N resultados…” donde **N es el total de la consulta** (no el tamaño de la página), columnas **Solicitud** y **Estado**, ordenada por fecha descendente, en páginas de 10 registros. La celda **Solicitud** MUST mostrar número de cotización/orden, fecha `dd/MM/yyyy`, tipo de certificado y matrícula (número y fecha como línea principal; tipo y matrícula como líneas secundarias). MUST NOT añadirse columnas extra (CA-12.1, CA-12.6).
3. **Given** resultados en escritorio, **When** se muestra la lista, **Then** las columnas son visibles y la fila reacciona al hover/foco con el color institucional de lista. **When** el viewport es móvil, **Then** el encabezado de columnas se oculta y cada celda muestra su etiqueta.
4. **Given** un documento sin solicitudes en los últimos 60 días (respuesta exitosa con lista vacía y mensaje de negocio), **When** consulta, **Then** ve “No se encontraron solicitudes para el documento ingresado en los últimos 60 días” (CA-12.2), sin error técnico ni aviso de fallo.
5. **Given** una solicitud pagada cuyo archivo aún no está emitido (`disponibleParaDescarga` = no), **When** aparece en el listado, **Then** se muestra exactamente “Pagada — En proceso de generación” (CA-12.3) y MUST NOT aparecer el botón “Descargar”.
6. **Given** solicitudes con más de 60 días, **When** consulta, **Then** esas solicitudes MUST NOT aparecer (CA-12.5). El portal MUST NOT ofrecer filtro de fechas ni ampliar la ventana: confía en el corte que ya aplica el servicio de descargas.
7. **Given** más de una página de resultados, **When** el solicitante pulsa “Anterior” o “Siguiente”, **Then** ve la página pedida **sin** volver a ingresar el documento ni pulsar “Buscar” de nuevo, y el índice N MUST seguir siendo el total de la consulta (no el número de filas de esa página). MUST NOT mostrarse un numerador de páginas.
8. **Given** una consulta en curso, **When** el solicitante intenta pulsar “Buscar” otra vez, **Then** el botón está deshabilitado (evita doble clic).

---

### User Story 2 - Distinguir el estado de cada solicitud de un vistazo (Priority: P1)

Como solicitante, quiero ver el estado de cada solicitud con un distintivo de color legible, para saber de inmediato si el certificado ya se emitió, está en proceso, fue devuelto o venció.

**Why this priority**: RF-24 es parte del valor visible del listado. Sin estados diferenciados el historial no es usable para decidir si se puede descargar.

**Independent Test**: Mostrar una fila por cada estado que el servicio de descargas ya expone y verificar color, texto legible y contraste; comprobar que “Descargada” sigue ofreciendo descarga cuando el servicio la marca disponible.

**Acceptance Scenarios**:

1. **Given** una solicitud en estado CERTIFICADO_EMITIDO, **When** se muestra en la lista, **Then** el distintivo usa la clase visual de éxito (`badge-verde`) y un texto legible (p. ej. “Certificado emitido”).
2. **Given** una solicitud PAGADA, **When** se muestra, **Then** el distintivo usa `badge-azul` y, si no hay archivo, exactamente “Pagada — En proceso de generación” (CA-12.3).
3. **Given** una solicitud DEVUELTA, **When** se muestra, **Then** el distintivo usa `badge-rojo`.
4. **Given** una solicitud VENCIDA, **When** se muestra, **Then** el distintivo usa `badge-gris`.
5. **Given** los demás estados que el servicio ya expone (CREADA, GENERADA, ORDEN_PAGO_GENERADA, DESCARGADA), **When** se muestran, **Then** cada uno tiene color y texto legibles. DESCARGADA permanece descargable si el servicio indica `disponibleParaDescarga` = sí (se puede volver a obtener la URL temporal).
6. **Given** una fila CERTIFICADO_EMITIDO, **When** el servicio entrega una URL temporal exitosa, **Then** esa fila MUST pasar en memoria a DESCARGADA (distintivo de éxito y texto legible de descargada) **sin** reconsultar el historial, y MUST seguir ofreciendo descarga.
7. **Given** cualquier distintivo de estado, **When** se evalúa el contraste, **Then** cumple WCAG 2.1 nivel AA. Los colores MUST resolverse solo con tokens de marca (`--ccb-*`); MUST NOT hardcodearse valores hex en el componente de esta pantalla.
8. **Given** el distintivo ya funcionando en esta pantalla, **When** se cierra el ciclo de construcción, **Then** queda disponible como bloque compartido del portal para reutilizarlo en backoffice.

---

### User Story 3 - Descargar el archivo oficial ya emitido (Priority: P1)

Como solicitante que ve una solicitud disponible para descarga, quiero obtener el archivo oficial con un clic, para usarlo en trámites legales y comerciales, sin que el portal abra una pestaña vacía ni me muestre un visor.

**Why this priority**: Completa el happy path de HU-13 / RF-22 / RF-23 / RNF-19. Es el medio de entrega del documento oficial.

**Independent Test**: En una fila con descarga disponible, pulsar “Descargar” y verificar que el archivo llega al usuario a partir de una URL temporal de 15 minutos; en una fila no disponible, verificar que no hay botón; ante archivo ausente, verificar el mensaje de no disponibilidad temporal sin datos internos y que el botón “Descargar” permanece.

**Acceptance Scenarios**:

1. **Given** una fila con `disponibleParaDescarga` = sí (equivalente legado: certificado emitido), **When** se muestra, **Then** aparece el botón “Descargar”. MUST NOT aparecer en filas no disponibles.
2. **Given** el solicitante pulsa “Descargar”, **When** el servicio de descargas entrega una URL temporal vigente, **Then** el portal inicia la descarga del archivo en el cliente usando esa URL. MUST NOT pedir el binario al servicio de descargas ni abrir una pestaña vacía. Si la fila estaba en CERTIFICADO_EMITIDO, MUST actualizarse en memoria a DESCARGADA **sin** reconsultar el historial.
3. **Given** cualquier tipo de archivo emitido (PDF, ZIP u otro), **When** se descarga, **Then** el portal MUST NOT interpretar, previsualizar ni transformar el contenido. El visor de PDF pertenece al Portal de Verificación, no a esta pantalla.
4. **Given** un archivo menor a 5 MB en condiciones representativas, **When** el solicitante pulsa “Descargar”, **Then** percibe el inicio de la descarga en P95 menor a 3 segundos (RNF-04).
5. **Given** que el archivo no está en el almacenamiento (respuesta de no encontrado), **When** intenta descargar, **Then** ve “El archivo no está disponible temporalmente” (CA-13.2). MUST NOT mostrarse identificador de solicitud ni nombre de archivo (esos datos son para la alerta interna de soporte, no para la pantalla). MUST conservar el botón “Descargar” en esa fila (el usuario MAY reintentar). MUST NOT tratar el 404 como expiración de URL ni como 409.
6. **Given** un conflicto de estado (HTTP 409 `CONFLICTO_ESTADO`), **When** intenta descargar, **Then** ve “El estado actual de la solicitud no permite generar la URL de descarga” (o `error.message` del envelope si coincide) y MUST NOT permanecer un botón de descarga usable para esa fila.
7. **Given** una fila sin nombre de archivo, **When** el solicitante no tiene botón de descarga o el nombre está vacío, **Then** el portal MUST NOT invocar el servicio de URL temporal.
8. **Given** una URL temporal, **When** se obtiene, **Then** el portal MAY retenerla solo en memoria de esa fila junto con `expiraEn`. MUST NOT persistirla fuera de esa memoria de pantalla, MUST NOT reutilizarla cuando `reloj.ahora() >= Date.parse(expiraEn)` y MUST NOT exponer una dirección pública permanente del almacenamiento (RNF-19). La vigencia es de 15 minutos.

---

### User Story 4 - Regenerar el acceso cuando la URL temporal expiró (Priority: P2)

Como solicitante que no alcanzó a bajar el archivo en 15 minutos, quiero pedir un nuevo acceso con un clic, para no volver a buscar el historial ni reingresar el documento.

**Why this priority**: CA-13.3 / RNF-19. Cierra el único fallo esperado del happy path de descarga sin degradar la experiencia ni ampliar la ventana de historial.

**Independent Test**: Tras una URL obtenida con `expiraEn` conocido, avanzar el reloj de cliente a un instante igual o posterior y verificar que aparece “Regenerar URL” **sin** llamar al almacenamiento; al pulsarlo, se pide una URL nueva con el mismo archivo, sin nueva búsqueda del historial.

**Acceptance Scenarios**:

1. **Given** que el solicitante ya obtuvo una URL temporal y `reloj.ahora() >= Date.parse(expiraEn)`, **When** intenta descargar de nuevo, **Then** aparece el botón “Regenerar URL” (CA-13.3). MUST NOT invocarse el almacenamiento para detectar la expiración ni enviarse la URL vencida.
2. **Given** “Regenerar URL” visible, **When** el solicitante lo pulsa, **Then** el portal pide una nueva URL temporal con el **mismo** nombre de archivo de esa fila, **sin** reconsultar el historial y **sin** exigir que vuelva a pulsar “Buscar”.
3. **Given** una regeneración exitosa, **When** llega la nueva URL, **Then** se inicia de nuevo la descarga en el cliente, se reemplaza la URL en memoria junto con el nuevo `expiraEn`, el estado visible permanece DESCARGADA y MUST NOT reutilizarse la URL vencida ni reconsultarse el historial.
4. **Given** una URL aún vigente en memoria (`reloj.ahora() < Date.parse(expiraEn)`), **When** el solicitante pulsa “Descargar” otra vez, **Then** el portal reutiliza esa URL en memoria e inicia la descarga. MUST NOT pedir una URL nueva al servicio ni llamar al almacenamiento para comprobar vigencia. El instante igual a `expiraEn` MUST NOT reutilizar (US4.1).

---

### User Story 5 - Validar el formulario y tratar fallos sin exponer detalles técnicos (Priority: P2)

Como solicitante, quiero que el portal me avise en el campo si el tipo o el número no son válidos, y que los fallos de servicio se expliquen en lenguaje institucional, para no perder tiempo ni ver mensajes técnicos.

**Why this priority**: CA-12.4 y la experiencia de error del canal. Evita llamadas innecesarias y protege al usuario (y a soporte) de volcados técnicos.

**Independent Test**: Dejar tipo o número vacíos, ingresar caracteres no permitidos, dejar el dígito de NIT vacío o con más de un carácter, simular catálogo de tipos no disponible, y simular validación de negocio, 429, servicio caído y ausencia de sesión; verificar que no se consulta el historial en los casos de formulario inválido y que los mensajes son los institucionales.

**Acceptance Scenarios**:

1. **Given** tipo de documento vacío/ausente, o número vacío/ausente, o número con caracteres no permitidos, **When** el solicitante intenta buscar, **Then** ve error en el campo (ayuda/tooltip corporativo de validación) y el portal MUST NOT consultar el historial (CA-12.4).
2. **Given** el tipo NIT, **When** se muestra el formulario, **Then** aparece “Dígito de Verificación” (requerido, label encima del control). **When** el tipo no es NIT, **Then** ese campo no se muestra. **When** el tipo es NIT y el dígito está vacío, ausente, tiene más de un carácter o no es un dígito 0–9, **Then** ve error en ese campo y MUST NOT consultar el historial. MUST NOT validarse checksum (módulo 11 u otro) contra el número.
3. **Given** que el catálogo de tipos de documento no está disponible, **When** carga la pantalla o se pide el desplegable, **Then** se muestra un aviso institucional de error, el desplegable no se rellena con una lista inventada y MUST NOT consultarse el historial.
4. **Given** una respuesta de validación del servicio de historial, **When** se muestra, **Then** el mensaje es amigable, sin pila técnica.
5. **Given** el servicio de descargas no disponible, **When** falla la consulta o la petición de URL, **Then** se muestra un aviso institucional de error (no un tema visual ajeno a CCB).
6. **Given** HTTP 429 `RATE_LIMIT_EXCEDIDO` en historial o URL, **When** se muestra, **Then** ve “Demasiadas solicitudes; reintente más tarde” (o `error.message` del envelope si coincide) en `ErrorMessage`, sin stack ni `correlationId`.
7. **Given** que no hay sesión de acceso al canal, **When** se intenta consultar historial o pedir URL, **Then** la petición falla como no autorizada y el mecanismo transversal existente redirige a inicio de sesión. El portal MUST NOT ofrecer un modo anónimo contra estos recursos. La identidad de negocio (tipo + número) la ingresa el solicitante; MUST NOT tomarse de la sesión de acceso al canal. El login de afiliado (MAUC) MUST NOT aplicarse a esta pantalla.

---

### User Story 6 - Completar el esqueleto existente sin reinventar la identidad (Priority: P3)

Como CCB, dueña de la marca y del documento oficial, quiero que esta pantalla complete el esqueleto ya entregado del canal —misma ruta, mismos bloques, mismo lenguaje visual— para que la migración no se perciba como un rediseño ni abra una dirección distinta.

**Why this priority**: Restricción institucional (ADR-0001, guía de imagen §6.3 y checklist §12). No aporta un flujo nuevo; garantiza que TKT-066 no rompa lo que TKT-060 ya dejó listo.

**Independent Test**: Comparar `/descargas` con la referencia viva del Servicio Virtual y con el checklist visual §12; verificar reutilización de encabezado, selector y lista de resultados; recorrer teclado, contraste y los navegadores del canal.

**Acceptance Scenarios**:

1. **Given** la dirección `/descargas` ya existente, **When** se entrega esta feature, **Then** el flujo real vive en esa misma ruta. MUST NOT inventarse otra dirección.
2. **Given** el shell, el tema y los bloques compartidos del andamiaje (encabezado de página, selector institucional de lista desplegable, lista de resultados, mensaje de error, indicador de carga, avisos), **When** se construye la pantalla, **Then** se reutilizan. Tipos de Identificación MUST usar ese selector (`.dropdown-campo`, placeholder “Seleccione”). MUST NOT reinventarse shell, tema ni esos bloques, ni sustituirse el desplegable por un campo de texto.
3. **Given** el copy de la pantalla, **When** se muestra, **Then** se preservan los textos del legado: “Descarga de certificados”, “Buscar”, “Descargar”, “Atrás”, y el texto de 60 días. MUST NOT sustituirse por sinónimos de producto.
4. **Given** labels y campos requeridos, **When** se muestran, **Then** el label va encima del control y los requeridos llevan la marca institucional de obligatorio.
5. **Given** contraste, foco, teclado y etiquetas (incl. indicación de campo inválido), **When** se evalúa la pantalla, **Then** cumple WCAG 2.1 nivel AA.
6. **Given** Chrome, Edge, Firefox y Safari, en escritorio y viewport estrecho, **When** se recorre consulta y descarga, **Then** la experiencia es usable y responsive.

---

### Edge Cases

- ¿Qué ocurre si el documento no tiene solicitudes en 60 días? → Mensaje de negocio CA-12.2; no es un fallo técnico.
- ¿Qué ocurre si hay solicitudes antiguas y recientes? → Solo aparecen las de la ventana de 60 días que ya recorta el servicio; el portal no recalcula ni ofrece fechas.
- ¿Qué ocurre en el límite exacto de 60 días? → Lo decide el servicio (corte en zona de Bogotá); el portal muestra lo que reciba.
- ¿Qué ocurre si la solicitud está pagada pero sin archivo? → “Pagada — En proceso de generación”; sin botón “Descargar”.
- ¿Qué ocurre si el estado es CERTIFICADO_EMITIDO o DESCARGADA y hay archivo? → Botón “Descargar” visible. Tras URL exitosa desde CERTIFICADO_EMITIDO, esa fila pasa en memoria a DESCARGADA (sigue descargable) sin nueva búsqueda.
- ¿Qué ocurre si el estado es CREADA, GENERADA, ORDEN_PAGO_GENERADA, PAGADA, DEVUELTA o VENCIDA? → Sin descarga, con distintivo de color según el mapeo de esta spec.
- ¿Qué ocurre si tipo o número están vacíos o el número tiene caracteres no permitidos? → Error en el campo; no se consulta el historial. Tipo vacío incluye dejar el desplegable en “Seleccione”.
- ¿Qué ocurre si el catálogo de tipos no está disponible? → Aviso institucional de error; no se inventa una lista fija; no se consulta el historial.
- ¿Qué ocurre si el tipo es NIT? → Se muestra Dígito de Verificación, obligatorio, exactamente 1 dígito (0–9), sin checksum. El número enviado al servicio es el número de identificación tal como lo escribió el usuario (el dígito no se concatena ni se envía como parámetro aparte).
- ¿Qué ocurre si el usuario cambia de página? → Controles “Anterior” y “Siguiente” (sin numerador). Se reutilizan tipo y número de la última búsqueda exitosa; no se pide reingresarlos. El índice N permanece el total de la consulta. Anterior está deshabilitado en la primera página; Siguiente, cuando no hay página siguiente.
- ¿Qué ocurre si hay más de 10 solicitudes en 60 días? → Páginas de 10 con “Anterior” / “Siguiente”; el índice muestra el total (p. ej. 23), no 10 ni el recuento de la última página.
- ¿Qué ocurre si pulsa “Buscar” dos veces seguidas? → El botón está deshabilitado mientras la consulta está en curso.
- ¿Qué ocurre si no hay sesión de acceso al canal? → La consulta o la petición de URL fallan como no autorizadas; el mecanismo transversal redirige a inicio de sesión.
- ¿Qué ocurre si el servicio responde validación de negocio? → Mensaje amigable, sin pila técnica.
- ¿Qué ocurre si el servicio no está disponible? → Aviso institucional de error.
- ¿Qué ocurre si el canal responde 429? → “Demasiadas solicitudes; reintente más tarde” en `ErrorMessage`; sin stack ni `correlationId`.
- ¿Qué ocurre si el archivo no está en el almacenamiento? → “El archivo no está disponible temporalmente”; el botón “Descargar” permanece (reintento). Soporte recibe la alerta en el backend, no en la pantalla.
- ¿Qué ocurre si el estado ya no admite descarga? → “El estado actual de la solicitud no permite generar la URL de descarga”; sin botón de descarga usable.
- ¿Qué ocurre si la URL temporal expiró? → El portal compara el reloj del cliente con `expiraEn` en memoria (`reloj.ahora() >= Date.parse(expiraEn)`); muestra “Regenerar URL” con el mismo archivo, sin nueva búsqueda y **sin** llamar al almacenamiento para detectar la expiración.
- ¿Qué ocurre si el nombre de archivo está vacío? → No se pide URL temporal.
- ¿Qué ocurre si el archivo es ZIP u otro, no PDF? → Se descarga igual; el portal no lo abre ni lo transforma.
- ¿Qué ocurre si el usuario intenta filtrar por fechas o por matrícula? → No hay esos controles en esta pantalla.
- ¿Qué ocurre con la matrícula y el tipo de certificado? → Se muestran como líneas secundarias dentro de la celda **Solicitud** (no como columnas propias). La matrícula se presenta tal como la envía el servicio (el relleno a 8 dígitos es responsabilidad del backend).
- ¿Qué ocurre con el número de documento? → Se envía tal como lo ingresó el usuario; el relleno a 15 dígitos lo hace el servicio.
- ¿Qué ocurre si se intenta persistir la URL temporal? → Queda prohibido fuera de la memoria de la fila. Mientras `reloj.ahora() < Date.parse(expiraEn)` se reutiliza esa URL en memoria; al vencer (`>=`) se pide una URL nueva solo con “Regenerar URL”.

## Requirements *(mandatory)*

### Functional Requirements

**Pantalla y consulta de historial (HU-12 / RF-21, RF-24, RF-37 / RN-16)**

- **FR-001**: El portal MUST completar la ruta existente `/descargas` con el flujo real de historial y descarga. MUST NOT crear una ruta distinta ni un stepper en esta pantalla.
- **FR-002**: La pantalla MUST mostrar breadcrumb “Solicitudes › Descarga de certificados”, título “Descarga de certificados” y el texto institucional: “Una vez se aprueba el pago cuenta con 60 días calendario para hacer la descarga y la verificación ilimitada del certificado.”
- **FR-003**: El formulario MUST incluir, en este orden: **Tipos de Identificación** (lista desplegable institucional, no campo de texto libre), Número de Identificación, Dígito de Verificación (solo si el tipo es NIT) y la acción “Buscar”. Labels encima del control; campos requeridos con la marca institucional de obligatorio. El desplegable MUST reutilizar el selector compartido del andamiaje (`.dropdown-campo`) con placeholder “Seleccione”. Si el tipo es NIT, el dígito MUST ser obligatorio y MUST ser exactamente un carácter 0–9. MUST NOT aplicarse validación de checksum.
- **FR-004**: Las opciones de Tipos de Identificación MUST cargarse con `GET /api/v1/catalogos/{tipo}` usando `{tipo}` = `tiposDocumento` (RF-35). El valor enviado al servicio de descargas MUST ser el identificador numérico de clase que entrega ese catálogo. MUST NOT hardcodearse la lista en la pantalla. Esta pantalla MUST NOT solicitar otros tipos de catálogo (`municipios`, `sedes`, `formasPago`, `opcionesBusqueda`). El catálogo institucional incluye, entre otros, Cédula de Ciudadanía, NIT, Cédula de Extranjería y Pasaporte; la pantalla muestra lo que retorne el recurso, sin filtrar a una lista propia.
- **FR-005**: El portal MUST validar en el cliente **antes** de consultar: tipo o número vacíos/ausentes, o número con caracteres no permitidos (dígitos para cédulas y NIT; alfanumérico para pasaporte); y, si el tipo es NIT, dígito de verificación vacío, con más de un carácter o no numérico → error en el campo y MUST NOT invocar el servicio de historial (CA-12.4).
- **FR-006**: “Buscar” MUST deshabilitarse mientras la consulta está en curso.
- **FR-007**: La consulta de historial MUST usar el servicio de descargas ya publicado (tipo de documento, número de documento y paginación; tamaño por defecto 10). La identidad de negocio MUST ser la del formulario. MUST NOT tomarse de la sesión de acceso al canal. El portal MUST NOT recalcular ni ampliar la ventana de 60 días.
- **FR-008**: El listado MUST reutilizar el bloque de resultados institucional (no una tabla con apariencia ajena al canal): exactamente dos columnas, **Solicitud** y **Estado**; índice “Se encontraron N resultados…” donde **N MUST ser el total de la consulta** en la ventana de 60 días que entrega el servicio, no el número de filas de la página actual; hover/foco institucional; en móvil, encabezado oculto y etiqueta por celda. La celda **Solicitud** MUST incluir número de cotización/orden y fecha `dd/MM/yyyy` como línea principal, y tipo de certificado y matrícula como líneas secundarias (CA-12.1). MUST NOT añadirse columnas visibles extra.
- **FR-009**: Los resultados MUST paginarse de 10 en 10, en el orden que entrega el servicio (fecha descendente). El cambio de página MUST reutilizar los criterios de la última búsqueda exitosa y MUST conservar el mismo N total en el índice. Los controles MUST ser “Anterior” y “Siguiente” (botones `.btn` bajo la lista; Anterior deshabilitado en `page === 0`; Siguiente deshabilitado si `(page + 1) * size >= totalElements`). MUST NOT mostrarse un numerador de páginas.
- **FR-010**: Un historial vacío (respuesta exitosa con lista vacía y mensaje de negocio) MUST mostrar “No se encontraron solicitudes para el documento ingresado en los últimos 60 días” (CA-12.2), sin error técnico ni aviso de fallo.
- **FR-011**: Una solicitud PAGADA no disponible para descarga MUST mostrar exactamente “Pagada — En proceso de generación” (CA-12.3) y MUST NOT mostrar “Descargar”. MUST NOT inventar un plazo de generación.
- **FR-012**: El portal MUST NOT ofrecer filtro de fechas, consulta por matrícula, historial de más de 60 días, descarga masiva ni envío del archivo por correo.

**Estados visuales (RF-24)**

- **FR-013**: Cada solicitud MUST mostrar un distintivo de color y texto legible. Mapeo mínimo: CERTIFICADO_EMITIDO → `badge-verde`; PAGADA → `badge-azul`; DEVUELTA → `badge-rojo`; VENCIDA → `badge-gris`.
- **FR-014**: Los estados CREADA, GENERADA y ORDEN_PAGO_GENERADA MUST usar `badge-azul` (familia “en curso”) y el texto legible que envíe el servicio. DESCARGADA MUST usar `badge-verde` y permanecer descargable cuando el servicio lo indique. Tras una petición de URL exitosa desde CERTIFICADO_EMITIDO, el portal MUST actualizar esa fila en memoria a DESCARGADA (distintivo y texto) **sin** reconsultar el historial.
- **FR-015**: Los colores del distintivo MUST resolverse solo con tokens `--ccb-*` (éxito institucional para emitido/descargada; error institucional para devuelta). MUST NOT hardcodearse hex en el componente de esta feature.
- **FR-016**: Tras cumplir el comportamiento en esta pantalla, el distintivo MUST quedar extraído como bloque compartido del portal para reutilizarlo en backoffice.

**Descarga del archivo (HU-13 / RF-22, RF-23 / RNF-04, RNF-19)**

- **FR-017**: El botón “Descargar” MUST mostrarse solo cuando el servicio marque la solicitud disponible para descarga.
- **FR-018**: Al pulsar “Descargar” **sin** una URL vigente en memoria de esa fila, el portal MUST pedir al servicio de descargas una URL temporal de 15 minutos usando el nombre de archivo que el historial ya expuso, retener `{ url, expiraEn }` solo en memoria de la fila e iniciar la descarga en el cliente con esa URL. Si la fila estaba en CERTIFICADO_EMITIDO y la petición de URL fue exitosa, MUST marcarla en memoria como DESCARGADA **sin** reconsultar el historial. Si ya hay una URL en memoria y `reloj.ahora() < Date.parse(expiraEn)`, MUST reutilizarla e iniciar la descarga **sin** pedir otra URL. MUST NOT solicitar el binario al servicio ni abrir una pestaña vacía.
- **FR-019**: El portal MUST ser agnóstico al tipo de contenido (PDF, ZIP u otro). MUST NOT interpretar, previsualizar ni transformar el archivo. MUST NOT incorporar visor de PDF en esta pantalla.
- **FR-020**: Si `reloj.ahora() >= Date.parse(expiraEn)` de la URL en memoria, el portal MUST mostrar “Regenerar URL” y MUST NOT enviar esa URL al almacenamiento ni invocar el almacenamiento para detectar la expiración. Al pulsar “Regenerar URL”, MUST pedir una URL nueva con el mismo archivo, sin reconsultar el historial ni exigir una nueva búsqueda (CA-13.3).
- **FR-021**: Si el archivo no está disponible (HTTP 404 `ARCHIVO_NO_ENCONTRADO`), el portal MUST mostrar “El archivo no está disponible temporalmente” (CA-13.2) y MUST NOT revelar identificador de solicitud ni nombre de archivo. MUST conservar el botón “Descargar” en esa fila (el usuario MAY reintentar). MUST NOT tratar el 404 como expiración de URL ni como 409.
- **FR-022**: Si el estado no admite descarga (HTTP 409 `CONFLICTO_ESTADO`), el portal MUST mostrar “El estado actual de la solicitud no permite generar la URL de descarga” (o `error.message` del envelope si coincide) y MUST NOT dejar un botón de descarga usable en esa fila.
- **FR-023**: Si el nombre de archivo está vacío, el portal MUST NOT pedir URL temporal.
- **FR-024**: El portal MUST NOT persistir la URL temporal fuera de la memoria de la fila, MUST NOT reutilizarla cuando `reloj.ahora() >= Date.parse(expiraEn)` y MUST NOT exponer una dirección pública permanente del almacenamiento.

**Sesión, errores y calidad**

- **FR-025**: Las llamadas de historial, de URL y de catálogo de tipos MUST reutilizar los mecanismos transversales ya entregados (credencial de acceso al canal, identificador de correlación, tratamiento de no autorizado y de servicio no disponible). MUST NOT reimplementarse. Sin credencial, esos recursos MUST fallar como no autorizados; no hay modo anónimo. Ante HTTP 429 `RATE_LIMIT_EXCEDIDO` el portal MUST mostrar “Demasiadas solicitudes; reintente más tarde” (o `error.message` del envelope si coincide) en `ErrorMessage`; MUST NOT ampliar el interceptor de 009 para este código.
- **FR-026**: MAUC SSO MUST NOT aplicarse a esta pantalla. El login de afiliado y el acceso de depósitos quedan fuera de esta feature.
- **FR-027**: El cliente HTTP MUST usarse solo en el servicio de aplicación de esta feature, nunca en el componente de pantalla. El estado de la pantalla MUST usarse con el mecanismo de señales del stack acordado.
- **FR-028**: El desarrollo MUST seguir TDD: especificación automatizada en rojo antes del servicio, del distintivo de estado y de la pantalla; luego el mínimo que la hace pasar; después extraer el distintivo a compartidos.
- **FR-029**: La pantalla MUST cumplir WCAG 2.1 nivel AA (contraste de distintivos, foco, teclado, labels, indicación de campo inválido).
- **FR-030**: La pantalla MUST ser responsive y usable en Chrome, Edge, Firefox y Safari.
- **FR-031**: Las fechas MUST mostrarse en locale `es-CO` como `dd/MM/yyyy`.
- **FR-032**: El portal MUST NOT configurar ni relajar CORS; esa política permanece en los microservicios.
- **FR-033**: Esta feature MUST NOT modificar el servicio de descargas, MUST NOT implementar el recurso de catálogos, MUST NOT cambiar la ventana de 60 días, MUST NOT invocar procedimientos almacenados y MUST NOT acceder al almacenamiento con credenciales propias.
- **FR-034**: El copy MUST preservar “Buscar”, “Descargar”, “Atrás”, “Anterior”, “Siguiente” y “Descarga de certificados”. MUST NOT “modernizarse” por sinónimos de producto.
- **FR-035**: La pantalla MUST reutilizar el encabezado de página y el selector institucionales del andamiaje. Tipos de Identificación MUST ser ese selector desplegable. MUST NOT reinventar shell, tema ni bloques compartidos ya entregados.

### Key Entities

- **Criterio de consulta**: Tipo de identificación (elegido en la lista desplegable alimentada por el catálogo `tiposDocumento`) y número de documento ingresados por el solicitante. Si el tipo es NIT, el dígito de verificación es obligatorio en pantalla (exactamente 1 dígito 0–9, sin checksum) y no forma parte de la identidad enviada al servicio. La identidad de negocio de la consulta no proviene de la sesión de acceso al canal.
- **Solicitud del historial**: Ítem de los últimos 60 días con número de orden/cotización, fecha, tipo de certificado, matrícula, estado, texto legible, nombre de archivo (si existe) e indicación de si se puede descargar. En pantalla, número + fecha + tipo + matrícula viven en la celda **Solicitud**; el estado en la celda **Estado**.
- **Estado de solicitud**: Ciclo de vida visible: CREADA, GENERADA, ORDEN_PAGO_GENERADA, PAGADA, CERTIFICADO_EMITIDO, DESCARGADA, DEVUELTA, VENCIDA. Solo CERTIFICADO_EMITIDO y DESCARGADA habilitan descarga cuando el servicio lo marca.
- **URL temporal de descarga**: Acceso de 15 minutos al archivo oficial en el almacenamiento definitivo. Se pide por el nombre de archivo del historial. El portal retiene `{ url, expiraEn }` solo en memoria de la fila; vigente ⇔ `reloj.ahora() < Date.parse(expiraEn)`; vencida ⇔ `>=`. No se persiste; no se sonda el almacenamiento para detectar expiración; se regenera con “Regenerar URL” si está vencida.
- **Archivo emitido**: Documento oficial (PDF, ZIP u otro) que el portal entrega al usuario sin interpretarlo. El portal no es dueño del almacenamiento ni del motor que lo genera.
- **Distintivo de estado**: Indicador visual de color y texto reutilizable (éxito / en curso / error / inactivo) alineado a la marca CCB.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100 % de las consultas de prueba con documento válido, el solicitante ve solo solicitudes de los últimos 60 días, con estado correcto, indicación de descarga, y en cada fila el número de orden/cotización, la fecha, el tipo de certificado y la matrícula dentro de la celda **Solicitud**, en páginas de 10, con índice N igual al total de la consulta (no al tamaño de página), y ordenadas de la más reciente a la más antigua (CA-12.1, CA-12.5, CA-12.6).
- **SC-002**: El 100 % de las consultas sin resultados muestran “No se encontraron solicitudes para el documento ingresado en los últimos 60 días” y el 0 % se presentan como fallo técnico (CA-12.2).
- **SC-003**: El 100 % de las solicitudes pagadas sin archivo aparecen como “Pagada — En proceso de generación” y el 0 % ofrece botón “Descargar” (CA-12.3).
- **SC-004**: El 100 % de los intentos con tipo o número vacío (incluido el desplegable en “Seleccione”), número con caracteres no permitidos, o (si el tipo es NIT) dígito de verificación vacío/inválido, muestran error en el campo y el 0 % llega a consultar el historial (CA-12.4). El 0 % de las pruebas valida checksum del NIT.
- **SC-005**: El 95 % de las descargas de archivos menores a 5 MB, en condiciones representativas, inician de forma perceptible para el usuario en menos de 3 segundos (RNF-04).
- **SC-006**: Ante archivo válido y disponible, el 100 % de las descargas de prueba usan una URL temporal de 15 minutos y no una dirección pública permanente (CA-13.1, RNF-19). Si la fila partía de CERTIFICADO_EMITIDO, el 100 % de esas pruebas la muestran como DESCARGADA **sin** una nueva búsqueda del historial.
- **SC-007**: Ante archivo ausente, el 100 % de las pruebas muestran “El archivo no está disponible temporalmente” y el 0 % revela identificador de solicitud o nombre de archivo (CA-13.2); el botón “Descargar” permanece usable.
- **SC-008**: Tras `reloj.ahora() >= Date.parse(expiraEn)` (reloj de cliente; en prueba, instante simulado), el 100 % de las pruebas muestran “Regenerar URL” **sin** haber llamado al almacenamiento para detectar la expiración, y logran un nuevo acceso **sin** volver a buscar el historial (CA-13.3).
- **SC-009**: El 100 % de los estados de prueba (los ocho del servicio) muestran distintivo de color y texto legible; el 100 % de los distintivos evaluados cumplen contraste WCAG 2.1 AA.
- **SC-010**: El 100 % de las consultas o peticiones de URL de prueba sin sesión de acceso al canal fallan como no autorizadas y el usuario es redirigido a inicio de sesión; el 0 % obtiene historial o archivo en modo anónimo.
- **SC-011**: El 100 % de revisores de aceptación reconocen `/descargas` como la pantalla del Servicio Virtual CCB (sin stepper, mismo copy y mismos bloques), y el 0 % encuentra una ruta nueva, un rediseño o un tema visual ajeno.
- **SC-012**: Un solicitante que ya conoce tipo y número completa la consulta del historial en menos de 1 minuto en el primer intento (formulario + “Buscar” + lista o mensaje vacío).
- **SC-013**: La pantalla es usable en Chrome, Edge, Firefox y Safari, en escritorio y viewport estrecho, en el 100 % de los recorridos de aceptación de consulta y descarga (RNF-31).
- **SC-014**: El 100 % de las cargas de pantalla de prueba con catálogo disponible muestran Tipos de Identificación como lista desplegable institucional cuyas opciones coinciden con `GET /api/v1/catalogos/tiposDocumento`; el 0 % usa un campo de texto o una lista fija en la pantalla. Ante catálogo no disponible, el 100 % muestran aviso institucional y el 0 % consultan el historial.

## Assumptions

- TKT-060 (`specs/009-portal-certificados`) ya entregó shell CCB, tokens `--ccb-*`, bloques compartidos (encabezado de página, selector, lista de resultados, mensaje de error, indicador de carga, avisos), interceptores de credencial / correlación / no autorizado / servicio no disponible, proxy de desarrollo y la ruta `/descargas` como maqueta estática. Esta feature **sustituye** esa maqueta; no reabre el andamiaje.
- TKT-020 y TKT-021 (`specs/008-servicio-descargas`) ya implementaron el historial paginado (ventana de 60 días en zona de Bogotá, servicios 10/19/20, historial vacío como respuesta exitosa con mensaje, pagada sin archivo no descargable) y la URL temporal de 15 minutos con `expiraEn` en ISO-8601 con offset (regenerable desde emitido o descargada; agnóstica al tipo de archivo). Esta feature **consume** ese contrato; no lo modifica. La expiración en pantalla se detecta comparando el reloj del cliente con `expiraEn`; no se interpreta un HTTP 403 del almacenamiento.
- La credencial de acceso al canal (JWT del proveedor institucional, modelo máquina a máquina) la adjunta el interceptor ya existente. Las pruebas del servicio de esta feature cubren: con credencial → listado mapeado al modelo de pantalla; sin credencial → error no autorizado. No hay pantalla de login de usuario en este ticket.
- Tipos de identificación: lista desplegable institucional (selector compartido, placeholder “Seleccione”). Las opciones se obtienen de `GET /api/v1/catalogos/{tipo}` con `{tipo}` = `tiposDocumento` (RF-35 / TKT-037). El valor enviado al historial es el identificador numérico del ítem del catálogo. Esta pantalla no consume `municipios`, `sedes`, `formasPago` ni `opcionesBusqueda`. No se implementa el recurso de catálogos en este ticket: solo se consume. El catálogo institucional cubre, entre otros, 1 Cédula de Ciudadanía, 2 NIT, 3 Cédula de Extranjería, 5 Pasaporte; si el recurso añade o retira ítems, la pantalla refleja esa lista.
- Dígito de Verificación: fidelidad visual y obligatoriedad en pantalla cuando el tipo es NIT; exactamente 1 dígito (0–9); sin checksum. No se concatena al número ni se envía como parámetro del servicio. El número viaja tal como lo escribió el usuario.
- Caracteres permitidos en el número: dígitos para cédulas y NIT; alfanumérico para pasaporte. Espacios solos equivalen a vacío.
- El servicio no expone tiempo estimado de generación; la pantalla no inventa un plazo. El copy de CA-12.3 es exactamente “Pagada — En proceso de generación”.
- La matrícula se muestra como la envía el servicio, como línea secundaria de la celda **Solicitud** junto al tipo de certificado. El relleno a 8 dígitos (matrícula) y a 15 (documento) es responsabilidad del backend. El listado conserva exactamente dos columnas (guía §6.3); no se añaden columnas de tipo ni de matrícula.
- CORS es responsabilidad de los microservicios (constitución VI). El portal no lo configura.
- TDD es obligatorio (constitución VIII). Artefactos de construcción del ticket: servicio de aplicación de certificados (cliente HTTP solo ahí), pantalla de descargas/historial sobre la feature `descargas` existente, distintivo de estado extraído a compartidos tras el ciclo en verde. Estado de pantalla con señales; formulario reactivo.
- Referencia viva: `https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/descargas`. Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.3 y checklist §12. ADR-0001. Fuente legado: `CERTIFICADOS_ELECTRONICOS_NET/CCB.Certificados.Presentacion`.
- El equipo de soporte recibe la alerta de archivo ausente desde el backend; el portal solo muestra el mensaje al usuario.

### Fuera de alcance

- Reimplementar o modificar el microservicio de descargas (TKT-020, TKT-021, TKT-022), la ventana RN-16, procedimientos almacenados o el acceso directo al almacenamiento.
- Consulta de certificados por número de orden (HU-17 / TKT-022): recurso distinto, backoffice/motor de generación.
- Entrega del archivo como flujo binario desde el API; visor PDF; verificación de código (HU-14 / TKT-067).
- Búsqueda de inscritos, catálogo de certificados por matrícula, carrito, liquidación, pasarela (TKT-061, TKT-062).
- Implementar `GET /api/v1/catalogos/{tipo}` (TKT-037 / RF-35, RF-36): esta feature solo consume `tiposDocumento`. MUST NOT cargar en `/descargas` municipios, sedes, formas de pago ni opciones de búsqueda.
- Login MAUC de afiliados (TKT-063) y acceso de depósitos (TKT-064).
- Especiales, Kardex, costumbres (TKT-065).
- Andamiaje del portal, shell, tema e interceptores (ya en TKT-060).
- Filtro de fechas por el usuario, historial de más de 60 días, consulta por matrícula en esta pantalla, descarga masiva, envío del archivo por correo (HU-15 es otro ticket).
- Angular Material, “mejorar” el diseño, copiar la hoja de estilos genérica del legado, inventar una ruta distinta de `/descargas`.
