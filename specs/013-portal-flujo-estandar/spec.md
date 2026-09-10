# Feature Specification: Portal Certificados — Flujo Estándar (Búsqueda, Carrito, Liquidación y Pago)

**Feature Branch**: `013-portal-flujo-estandar`

**Created**: 2026-08-14

**Status**: Draft

**Input**: User description: "Implementar el flujo estándar del Portal Certificados (EPIC-06 / TKT-061, TKT-062 / HU-01, HU-02, HU-03, HU-10, HU-11 / RF-01, RF-02, RF-03, RF-04, RF-05, RF-06, RF-07, RF-08, RF-14 / RN-02, RN-03, RN-09, RN-10, RN-12 / RNF-01, RNF-02, RNF-31, RNF-33) como pantallas transaccionales de la SPA `frontend/portal-certificados`. El solicitante busca un inscrito, ve el catálogo filtrado de esa matrícula, arma un carrito de hasta 100 unidades, diligencia sus datos (correo obligatorio) y liquida: si el total > $0 va a la pasarela; si el total = $0 ve confirmación inmediata. No es un rediseño: completa los esqueletos `/buscar-inscritos`, `/carrito` y `/liquidacion` dejados por TKT-060 con el look & feel del Servicio Virtual CCB."

## Clarifications

### Session 2026-08-14

- Q: Si el solicitante elige otro inscrito con ítems ya en el carrito, ¿se vacía, se confirma o se permite mezclar matrículas? → A: Conservar el carrito y permitir matrículas mixtas; el POST de liquidación envía solo la matrícula (e indicador de afiliado) del inscrito actualmente seleccionado.
- Q: Si se entra a `/carrito?matricula=` sin inscrito en memoria (enlace, recarga), ¿basta el query, se redirige a buscar o se resuelve el inscrito? → A: El query resuelve el inscrito con `GET /inscritos?matricula=` y luego carga el catálogo; FR-047 solo aplica si no hay query ni inscrito en memoria.
- Q: ¿La búsqueda por razón social o palabra clave se dispara al escribir o solo con “Buscar Inscritos”? → A: Solo el CTA “Buscar Inscritos” (y el cambio de página); 500 ms es anti-doble-disparo / no duplicar el mismo criterio en vuelo, no búsqueda al escribir.
- Q: Tras redirigir a la pasarela, ¿cómo se recupera el usuario si abandona o vuelve? → A: Esta feature termina en el redirect; no hay pantalla de retorno ni `sessionStorage`. Recuperación solo si Atrás/bfcache aún tiene el id en memoria; si no, `/descargas`.
- Q: ¿Qué hacen “Adicionar otros certificados” y “Nueva Busqueda”? → A: Ambos CTA navegan a `/buscar-inscritos` (el carrito se conserva).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Buscar un inscrito en el registro mercantil (Priority: P1) 🎯 MVP

Como solicitante público que entra a “Solicitud de certificados”, quiero buscar un inscrito por matrícula, identificación, razón social, palabra clave o número de proponente, para identificar a quién le voy a pedir certificados antes de armar el carrito.

**Why this priority**: Es el valor central de HU-01 / TKT-061 / RF-01 y el único punto de entrada del flujo estándar. Sin inscrito identificado no hay catálogo (US2), carrito (US3) ni liquidación (US4). Sustituye la maqueta estática de `/buscar-inscritos` (TKT-060) por el flujo real.

**Independent Test**: Cargar `/buscar-inscritos`, elegir cada opción de búsqueda, completar el criterio, pulsar “Buscar Inscritos” y verificar lista paginada o mensaje de vacío. Con NIT con letras, matrícula no numérica, criterio vacío o dígito de verificación ausente, verificar error en el campo **sin** consultar el registro. Con registro caído, verificar aviso institucional. Cambiar de página sin reingresar el criterio.

**Acceptance Scenarios**:

1. **Given** el solicitante en “Solicitud de certificados”, **When** carga `/buscar-inscritos`, **Then** ve el encabezado de página institucional, título “Búsqueda empresa”, stepper en paso 1 (BUSQUEDA actual; CERTIFICADOS y PAGO pendientes) y el formulario con CTA “Buscar Inscritos”. MUST reutilizar el encabezado de página y el stepper compartidos. MUST NOT reinventar el shell.
2. **Given** la pantalla, **When** se muestra el formulario, **Then** el primer campo es **Opciones de Búsqueda** (selector institucional, placeholder “Seleccione”). Las opciones MUST cargarse del catálogo institucional `opcionesBusqueda` (1 Matrícula, 2 Identificación, 3 Razón Social, 4 Palabra Clave, 5 Proponente). MUST NOT hardcodearse esa lista en la pantalla. MUST NOT usarse `opcionesBusquedaEspecial`.
3. **Given** la opción Identificación, **When** se elige, **Then** aparece **Tipos de Identificación** (catálogo `tiposDocumento`, placeholder “Seleccione”). **When** la opción no es Identificación, **Then** ese campo no se muestra.
4. **Given** Identificación y tipo NIT, **When** se muestra el formulario, **Then** el label del criterio es el de NIT, aparece **Dígito de Verificación** (obligatorio, exactamente 1 dígito 0–9, sin checksum, placeholder del legado “Digíte el digito de verificación”) y el párrafo institucional en negrita: «El criterio de búsqueda por tipo de identificación NIT aplica para consultar Personas Jurídicas.». **When** el tipo no es NIT, **Then** no se muestran el dígito ni ese párrafo.
5. **Given** un criterio válido (un solo criterio de negocio por búsqueda), **When** pulsa “Buscar Inscritos”, **Then** el portal envía al servicio de consulta ya publicado el valor ingresado (matrícula → `matricula`, identificación → `nit`, razón social → `razonSocial`, palabra clave → `palabraClave`, proponente → `numeroProponente`) **sin** rellenar ceros a la izquierda: eso lo hace el servicio. Página inicial `page` 0, `size` 20 (máximo 50).
6. **Given** coincidencias, **When** llegan resultados, **Then** se muestra la lista institucional (no una tabla de apariencia ajena): índice “Se encontraron N resultados…” donde N es el total de la consulta si el servicio lo envía; si ese total no viene, N es el tamaño de la página visible. Columnas del legado: nombre/razón social, organización jurídica, Nº proponente, estado de matrícula (Activa / Cancelada), estado de proponente. Escritorio: columnas visibles; móvil: encabezado oculto y etiqueta por celda. Hover/foco con el color institucional de lista. Cada fila es un enlace a ancho completo hacia el catálogo/carrito de esa matrícula (`/carrito?matricula={matricula}` y, si aplica, `proponente`).
7. **Given** más de una página, **When** el solicitante cambia de página, **Then** ve la página pedida **sin** reingresar el criterio (CA-01.3). El 95 % de las búsquedas válidas se perciben en menos de 2 segundos (RNF-01).
8. **Given** una consulta en curso, **When** intenta pulsar “Buscar Inscritos” otra vez, **Then** el botón está deshabilitado.
9. **Given** cualquier opción de búsqueda, **When** el solicitante escribe en el criterio, **Then** MUST NOT dispararse una consulta. La búsqueda MUST ocurrir solo al pulsar “Buscar Inscritos” (o al cambiar de página con el criterio de la última búsqueda exitosa). **Given** razón social o palabra clave, **When** pulsa el CTA más de una vez, **Then** las consultas del mismo criterio se espacian al menos 500 ms y MUST NOT duplicarse mientras una sigue en vuelo.
10. **Given** respuesta exitosa sin coincidencias (lista vacía y mensaje de negocio), **When** se muestra, **Then** ve “No se encontraron inscritos con los criterios ingresados” (CA-01.2). MUST NOT avanzar al catálogo. MUST NOT tratarse como error técnico ni aviso de fallo.

---

### User Story 2 - Ver el catálogo de certificados de la matrícula elegida (Priority: P1)

Como solicitante que ya eligió un inscrito, quiero ver los tipos de certificado emitibles para esa matrícula —nombre y valor unitario— y ajustar la cantidad de cada uno con `+` / `-`, para decidir qué pedir **antes** de confirmar.

**Why this priority**: Completa HU-02 / TKT-061 / RF-02 / RF-08. Es el segundo paso del flujo. El catálogo ya llega filtrado por el servicio (RN-09 / RN-10); el portal no vuelve a excluir tipos ni inventa precios.

**Independent Test**: Elegir un inscrito con tipos emitibles y verificar la tabla **Tipo de certificado** | **Cantidad** con `Valor c/u $` y `+` / `-`. Elegir una matrícula sin tipos y verificar mensaje de negocio con salida a buscar otro inscrito. Simular catálogo no disponible y verificar aviso institucional sin continuar. Abrir `/carrito?matricula=` sin inscrito en memoria y verificar que se resuelve el inscrito (búsqueda por matrícula) y luego el catálogo; sin query ni memoria, orientar a buscar.

**Acceptance Scenarios**:

1. **Given** un inscrito elegido (fila de resultados o navegación a `/carrito?matricula={matricula}`), **When** carga la pantalla, **Then** el stepper pasa a paso 2 (CERTIFICADOS actual; BUSQUEDA listo). Si no hay inscrito en memoria o la matrícula de la URL es distinta a la de memoria, el portal MUST resolver primero el inscrito con `GET /api/v1/inscritos?matricula=` (un criterio, `page` 0) y conservar matrícula, indicador de afiliado, estado de proponente y razón social; **después** pide el catálogo de esa matrícula. MUST NOT cargar el catálogo a ciegas sin inscrito resuelto. MUST NOT reaplicar exclusiones RN-09/RN-10 ni mostrar tipos que el servicio no envió.
2. **Given** tipos emitibles, **When** se muestran, **Then** ve el texto «Indique el tipo y número de certificados que requiere. La cantidad total que solicite en la misma transacción no podrá ser superior a 100.», el rótulo **RESULTADOS** y una tabla de dos columnas: **Tipo de certificado** (nombre del tipo y `Valor c/u $` sin decimales, locale `es-CO`) y **Cantidad** (`+`, `-` y el número; inicia en 0). Al pulsar `+`, el ítem (identificador, nombre, precio y matrícula del inscrito **entonces** seleccionado) entra o incrementa en el carrito. MUST NOT usarse “Agregar al carrito” ni el encabezado “Nombre o razón social” en esta tabla. MUST NOT pintarse la descripción del tipo.
3. **Given** catálogo vacío de negocio (respuesta exitosa con lista vacía y mensaje CA-02.4), **When** se muestra, **Then** ve “No hay certificados disponibles para esta matrícula” y el CTA “Nueva Busqueda”, que MUST navegar a `/buscar-inscritos`. MUST NOT continuar a liquidar.
4. **Given** que el catálogo mercantil no está disponible (aviso de servicio no disponible con texto CA-02.3), **When** se muestra, **Then** ve el toast institucional “El servicio no está disponible en este momento. Intente más tarde.” MUST NOT continuar la solicitud hasta que se recupere. MUST NOT mostrarse el nombre de la integración interna.
5. **Given** el inscrito seleccionado, **When** el solicitante arma el carrito o pasa a liquidar, **Then** se conservan en la sesión de página (memoria) al menos matrícula, indicador de afiliado, estado de proponente y razón social. MUST NOT persistirse en almacenamiento local del navegador.
6. **Given** que el inscrito tiene indicador de afiliado verdadero, **When** se recorre esta feature, **Then** el solicitante sigue el flujo estándar (precios de catálogo, sin badges gratuitos). El beneficio y el login de afiliado son otra feature.
7. **Given** ítems ya en el carrito, **When** el solicitante elige **otro** inscrito (fila de resultados o “Nueva Busqueda” + nueva selección), **Then** el carrito se conserva, el inscrito seleccionado pasa a ser el nuevo y el catálogo que se carga es el de la nueva matrícula. Las líneas existentes MUST conservar la matrícula con la que se agregaron. MUST NOT vaciarse el carrito ni pedirse confirmación. El tope de 100 unidades sigue siendo la suma de todas las líneas, sin importar matrícula.

---

### User Story 3 - Armar un carrito de hasta 100 unidades (Priority: P1)

Como solicitante que ya eligió certificados, quiero ver el carro de compras, ajustar cantidades y confirmar, para controlar lo que voy a liquidar sin superar el tope de 100 unidades por transacción.

**Why this priority**: HU-03 / TKT-062 / RF-03 / RN-02. Completa el almacén de carrito dejado por TKT-060 (agregar/quitar y tope) con recálculo de cantidad/subtotal, aviso visible y CTA “Confirmar”.

**Independent Test**: Ajustar cantidades con `+` / `-` en la tabla de tipos, verificar que la cantidad de fila refleja el store y que el tope 101 se rechaza con el carrito en 100. Carrito vacío → “Confirmar” deshabilitado y **cero** bloque DETALLE. Con ≥ 1 unidad → rótulo DETALLE + heading TOTAL; expandir → tabla de líneas con **Tipo de certificado** (no “Nombre o razón social”), Cantidad, Valor y X que quita la línea. Navegar entre búsqueda, carrito y liquidación sin recargar y verificar que el carrito se conserva; recargar y verificar que se vacía. Elegir otro inscrito con ítems en el carrito y verificar que las líneas se conservan y que el catálogo pasa a ser el del nuevo. Pulsar “Adicionar otros certificados” (visible con catálogo aunque las cantidades estén en 0) o “Nueva Busqueda” y verificar navegación a `/buscar-inscritos` con el carrito intacto.

**Acceptance Scenarios**:

1. **Given** `/carrito` con inscrito y tipos, **When** se muestra, **Then** el stepper está en paso 2, el título usa el contexto “Búsqueda empresa” sobre “Carro de compras”, el texto de instrucción es el del legado (tope 100), hay ficha de la matrícula seleccionada y la tabla de tipos con `+` / `-`. Si hay unidades, el bloque DETALLE refleja el recuento (MUST NOT duplicar el indicador del shell).
2. **Given** tipos emitibles, **When** el solicitante usa `+` / `-` en una fila, **Then** la cantidad de esa fila (tipo + matrícula actual) se actualiza en el carrito. `-` con cantidad 0 MUST NOT mutar. Las líneas de **otra** matrícula MUST conservarse en el store y distinguirse por matrícula de origen; MUST NOT mezclarse en el número de la fila actual. MUST NOT calcularse descuentos de afiliado ni mostrarse badges gratuitos. Con ≥ 1 unidad MUST aparecer el bloque **DETALLE** (heading TOTAL colapsable). MUST NOT usarse el encabezado legado incorrecto “Nombre o razón social” en la tabla de detalle.
3. **Given** un carrito con 100 unidades (suma de cantidades), **When** se intenta agregar la unidad 101 con `+`, **Then** la operación se rechaza, ve “El máximo de certificados por transacción es 100” (CA-03.2) y el carrito permanece en 100 **sin** perder la selección.
4. **Given** el recuento del carrito, **When** hay unidades y la ruta no es `/carrito` ni `/descargas`, **Then** el `CarritoIndicator` del shell muestra el total. En `/carrito` el heading TOTAL vive en el bloque DETALLE de la página (MUST NOT duplicarse el indicador del shell). MUST NOT usarse un FAB ni un badge Material.
5. **Given** el CTA “Confirmar” centrado, **When** el carrito tiene al menos una unidad, **Then** está habilitado y navega a `/liquidacion` conservando el carrito en memoria. **When** el carrito está vacío, **Then** está deshabilitado.
6. **Given** ítems en el carrito, **When** el solicitante navega entre `/buscar-inscritos`, `/carrito` y `/liquidacion` **sin recargar**, **Then** el carrito se conserva. **When** recarga la página, **Then** el carrito queda vacío. MUST NOT persistirse en almacenamiento local.
7. **Given** catálogo con tipos (aunque todas las cantidades estén en 0), **When** pulsa “Adicionar otros certificados”, **Then** navega a `/buscar-inscritos` y MUST conservar el carrito. El mismo destino MUST usarse para “Nueva Busqueda” (catálogo vacío). MUST NOT vaciarse el carrito ni inventarse una ruta distinta.
8. **Given** al menos una unidad en el carrito, **When** se muestra `/carrito`, **Then** aparece el rótulo **DETALLE** y una franja **TOTAL: $X** + **Ver detalle** + recuento de unidades + chevron. El detalle de líneas nace colapsado. **When** pulsa la franja o el chevron, **Then** se expande una tabla con **Tipo de certificado**, **Cantidad**, **Valor** y una columna sin encabezado con **X**. Cada fila MUST mostrar `{nombre}({matricula})` y el subtotal de esa línea. **When** pulsa **X**, **Then** se quita esa línea; si el carrito queda en 0 unidades, el bloque DETALLE desaparece.

---

### User Story 4 - Diligenciar datos del solicitante y liquidar (Priority: P1)

Como solicitante con un carrito válido, quiero ingresar mis datos —con correo obligatorio y válido— y liquidar, para obtener una orden de pago (o una confirmación inmediata si el total es $0) con fecha límite el 31 de diciembre del año en curso.

**Why this priority**: Completa HU-03 / TKT-062 / RF-04, RF-05, RF-14. Sin liquidación no hay pasarela (US5) ni confirmación en cero.

**Independent Test**: Completar el formulario con correo válido y liquidar; verificar que se conserva número de orden, total y fecha límite tal como las envía el servicio. Correo inválido → Liquidar deshabilitado y **cero** llamadas. Durante la liquidación, el botón permanece deshabilitado. Tope 100 del servicio → mensaje CA-03.2 sin perder carrito ni datos. Servicio caído → aviso y reintento sin perder lo ingresado.

**Acceptance Scenarios**:

1. **Given** `/liquidacion`, **When** se muestra, **Then** el stepper está en paso 3 (PAGO actual; BUSQUEDA y CERTIFICADOS listos). Primero ve **Búsqueda Solicitante** (copy legado): instrucción de identificación, **Tipos de Identificación** (`tiposDocumento`, placeholder “Seleccione”), **Número de Identificación** (placeholder “Digíte el número de identificación”) y CTA **Buscar**. Si el tipo es NIT (`id === "2"`), MUST aparecer **Digito de Verificación** (obligatorio, exactamente 1 dígito 0–9, placeholder “Digíte el digito de verificación”) y el párrafo de personas jurídicas. MUST NOT mostrarse aún nombres, correo, términos ni “Liquidar”. **When** pulsa “Buscar” con tipo y número válidos (y DV si NIT), **Then** el portal llama `GET /api/v1/solicitantes` (el servicio invoca `ObtenerDatosCliente` de WCF Pagos / PUP) y pasa a **Datos solicitante** con los campos restantes (labels encima; requeridos con marca institucional): primer nombre, primer apellido, correo obligatorio; segundo nombre, segundo apellido, teléfono y dirección opcionales. Ayudas: teléfono 7–10 caracteres, dirección mínimo 10. Checkbox de términos con enlace subrayado al PDF institucional del canal. MUST NOT invocarse SOAP desde el portal. MUST NOT buscar al escribir.
2. **Given** correo ausente o con formato inválido, **When** se evalúa el formulario, **Then** hay error en el campo, el botón “Liquidar” está deshabilitado y MUST NOT llamarse al servicio de liquidación (CA-03.4). “Continuar” es el nombre legado equivalente de ese mismo CTA; MUST NOT renderizarse un segundo botón.
3. **Given** formulario válido y carrito con ≤ 100 unidades (también si las líneas son de matrículas distintas), **When** pulsa “Liquidar”, **Then** el portal envía la liquidación estándar con: matrícula del inscrito **actualmente** seleccionado, indicador de afiliado de ese inscrito (si no hay dato → omitir o falso; MUST NOT consultarse de nuevo el registro ni el login de afiliado), datos del solicitante y líneas (`tipoCertificadoId`, `cantidad`, `descripcion`). MUST NOT enviarse una matrícula por línea (el contrato del servicio no la admite). El cliente HTTP MUST usarse solo en el servicio de aplicación de liquidación, no en la pantalla.
4. **Given** una liquidación exitosa, **When** llega la respuesta, **Then** el portal conserva identificador de solicitud, número de orden, total y fecha límite de pago **tal como las envía el servicio**. MUST NOT calcularse la fecha límite en el cliente (RN-03: 31 de diciembre del año en curso, mostrada si viene).
5. **Given** rechazo por tope 100 del servicio, **When** se muestra, **Then** ve “El máximo de certificados por transacción es 100” (CA-03.2) y MUST conservar carrito y datos del solicitante.
6. **Given** validación de campos del servicio, **When** se muestra, **Then** el error aparece en el campo correspondiente y MUST conservar los datos.
7. **Given** liquidación no disponible, **When** falla, **Then** ve un aviso institucional amigable, MUST NOT perder carrito ni datos, y puede reintentar (CA-03.3).
8. **Given** una liquidación en curso, **When** el solicitante intenta pulsar de nuevo, **Then** el botón está deshabilitado (anti-doble-clic CA-03.5). El servicio cubre peticiones idénticas **en vuelo**. **Given** que ya hubo una liquidación exitosa, **When** el solicitante insiste en “Liquidar” otra vez, **Then** MUST tratarse como orden nueva; MUST NOT reutilizarse en silencio la respuesta anterior.
9. **Given** una liquidación válida, **When** el solicitante espera el resultado, **Then** el tiempo percibido P95 es menor a 10 segundos (RNF-02). El portal MUST NOT imponer un tiempo de espera propio más agresivo que el del servicio.

---

### User Story 5 - Pagar en pasarela o confirmar cuando el total es $0 (Priority: P1)

Como solicitante que ya liquidó, quiero pagar en la pasarela electrónica si hay monto, o ver la confirmación inmediata si el total es $0, para dejar la solicitud pagada (o en generación) sin que el portal construya la URL de cobro ni simule el pago.

**Why this priority**: HU-10 / HU-11 / TKT-062 / RF-06 / RF-07. Cierra el happy path del flujo estándar. El cobro lo confirma el servicio; el portal solo redirige o muestra confirmación.

**Independent Test**: Liquidar con total > $0 y URL de pasarela → el navegador sale a esa URL (fin de esta feature). Liquidar con total > $0 sin URL → aviso, reconsultar URL de pago y redirigir; si esa consulta falla, mismo aviso **sin** reliquidar. Liquidar con total $0 → pantalla de confirmación con número de orden, **sin** pasarela. Orden vencida (reconsulta **antes** de salir) → “La orden de pago ha expirado” y opción de generar una nueva solicitud. Abandonar el pago: la orden sigue vigente en el servicio hasta el 31-dic; esta feature no implementa pantalla de retorno.

**Acceptance Scenarios**:

1. **Given** liquidación con total > $0 y URL de pasarela presente, **When** concluye, **Then** el navegador redirige a esa URL (servicio de negocio 36; el identificador ya va protegido en la URL). MUST NOT construirse la URL en el portal ni encriptarse el identificador de solicitud en el cliente.
2. **Given** total > $0 **sin** URL de pasarela (la preparación del cobro falló en la liquidación), **When** se muestra, **Then** hay un aviso de error, la orden sigue vigente y el portal reconsulta la URL de pago. Si esa consulta es exitosa, redirige. Si no está disponible, el mismo aviso y MUST NOT reliquidar (CA-10.3).
3. **Given** total > $0 y el servicio informa unidades cubiertas por beneficio y unidades con costo, **When** se va a redirigir, **Then** se informa esos conteos **antes** de salir (CA-11.3). MUST NOT calcularse con precios de catálogo. Si vienen nulos u omitidos, MUST NOT inventarse.
4. **Given** confirmación inmediata / total = $0, **When** concluye la liquidación, **Then** se muestra la pantalla de confirmación **sin** pasarela (CA-11.1): número de orden y que la solicitud quedó pagada / en generación. MUST NOT exigirse login de afiliado en esta pantalla.
5. **Given** liquidación con total > $0 y URL de pasarela, **When** el navegador ya redirigió, **Then** esta feature **termina**. MUST NOT implementarse pantalla de retorno, ruta nueva ni persistencia de `solicitudId` (ni `sessionStorage` ni `localStorage`). La orden permanece vigente en el servicio hasta el 31 de diciembre (CA-10.2). **Given** que el usuario vuelve con Atrás/bfcache y el identificador **aún** está en memoria, **Then** MAY reconsultar la URL de pago. **Given** que la memoria se perdió, **Then** la recuperación es `/descargas` (ya entregada); MUST NOT inventarse un aterrizaje en `/liquidacion?solicitudId=`.
6. **Given** una consulta de URL de pago que indica orden vencida, **When** se muestra, **Then** ve “La orden de pago ha expirado” (CA-10.4) y la opción de generar una **nueva** solicitud con los mismos datos (reenviar liquidación; el servicio crea orden nueva).
7. **Given** el cobro en la pasarela, **When** la pasarela confirma, **Then** esa confirmación la procesa el servicio. El portal MUST NOT implementar ni simular el callback de cobro.

---

### User Story 6 - Validar el formulario y tratar fallos sin exponer detalles técnicos (Priority: P2)

Como solicitante, quiero que el portal me avise en el campo si el criterio no es válido, y que los fallos de servicio se expliquen en lenguaje institucional, para no perder tiempo ni ver mensajes técnicos.

**Why this priority**: CA-01.2 a CA-01.5, CA-02.3, CA-03.2 a CA-03.4 y la experiencia de error del canal. Evita llamadas innecesarias y protege al usuario de volcados técnicos.

**Independent Test**: Criterio vacío, NIT con letras o mayor a 15 caracteres, matrícula no numérica, dígito de NIT ausente; simular validación del servicio, demasiadas solicitudes, servicio caído y ausencia de sesión. Verificar que no se consulta el registro ni se liquida cuando el formulario es inválido.

**Acceptance Scenarios**:

1. **Given** criterio vacío o solo espacios, **When** intenta buscar, **Then** ve error en el campo y MUST NOT invocar el servicio de inscritos.
2. **Given** Identificación + NIT con letras o longitud mayor a 15, **When** intenta buscar, **Then** ve en el campo “El NIT debe contener solo dígitos y máximo 15 caracteres” (CA-01.5) y MUST NOT llamar al servicio.
3. **Given** matrícula no numérica, **When** intenta buscar, **Then** ve error en el campo y MUST NOT llamar al servicio.
4. **Given** tipo NIT y dígito ausente, con más de un carácter o no dígito 0–9, **When** intenta buscar, **Then** ve error en ese campo y MUST NOT llamar al servicio. MUST NOT validarse checksum.
5. **Given** una respuesta de validación del servicio (búsqueda o liquidación), **When** se muestra, **Then** el mensaje es amigable en el campo, sin pila técnica.
6. **Given** demasiadas solicitudes, **When** se muestra, **Then** ve el toast “Demasiadas solicitudes; reintente más tarde”.
7. **Given** servicio de búsqueda, catálogo o liquidación no disponible, **When** falla, **Then** ve el toast institucional de error con el mensaje del servicio (CA-01.4, CA-02.3 o el genérico ya definido: “El servicio no está disponible en este momento. Intente más tarde.”).
8. **Given** que no hay sesión de acceso al canal, **When** se intenta buscar, consultar catálogo o liquidar, **Then** la petición falla como no autorizada y el mecanismo transversal existente redirige a inicio de sesión. MUST NOT haber modo anónimo. La identidad de negocio del inscrito y del solicitante la ingresa el usuario; MUST NOT tomarse de la credencial de acceso al canal. El login de afiliado MUST NOT aplicarse.

---

### User Story 7 - Completar los esqueletos existentes sin reinventar la identidad (Priority: P3)

Como CCB, dueña de la marca, del registro mercantil y de la pasarela, quiero que esta feature complete las rutas ya entregadas —misma dirección, mismos bloques, mismo lenguaje visual— para que la migración no se perciba como un rediseño.

**Why this priority**: Restricción institucional (ADR-0001, guía de imagen §6.2, §6.4, §6.5 y checklist §12). No aporta un flujo nuevo; garantiza que TKT-061/062 no rompan lo que TKT-060 ya dejó listo ni toquen `/descargas`.

**Independent Test**: Comparar `/buscar-inscritos`, `/carrito` y `/liquidacion` con la referencia viva del Servicio Virtual y con el checklist visual §12; verificar reutilización de encabezado, stepper, selector, lista, error, carga, avisos e indicador de carrito; recorrer teclado, contraste y los navegadores del canal.

**Acceptance Scenarios**:

1. **Given** las direcciones `/buscar-inscritos`, `/carrito` y `/liquidacion` ya existentes, **When** se entrega esta feature, **Then** el flujo real vive en esas mismas rutas. MUST NOT inventarse otra dirección.
2. **Given** el shell, el tema y los bloques compartidos del andamiaje, **When** se construyen las pantallas, **Then** se reutilizan. MUST NOT reinventarse shell, tema ni esos bloques.
3. **Given** el copy, **When** se muestra, **Then** se preservan los textos del legado **en la pantalla que los usa**: “Buscar Inscritos” (búsqueda); “RESULTADOS”, “Tipo de certificado”, “Cantidad”, “Valor c/u”, “DETALLE”, “TOTAL”, “Ver detalle”, “Confirmar”, “Nueva Busqueda”, “Adicionar otros certificados” (catálogo/carrito); “Buscar”, “Liquidar”, “Atrás” (liquidación). “Continuar” es alias de “Liquidar”, no un CTA extra. MUST NOT sustituirse por sinónimos de producto ni reintroducirse “Agregar al carrito”. MUST NOT usarse “Nombre o razón social” en la tabla de detalle del carrito.
4. **Given** `/descargas`, **When** se entrega esta feature, **Then** esa pantalla MUST NOT modificarse (ya entregada).
5. **Given** contraste, foco, teclado, labels e indicación de campo inválido, **When** se evalúan las tres pantallas, **Then** cumplen WCAG 2.1 nivel AA.
6. **Given** Chrome, Edge, Firefox y Safari, en escritorio y viewport estrecho, **When** se recorre búsqueda → catálogo → carrito → liquidación, **Then** la experiencia es usable y responsive.

---

### Edge Cases

- ¿Qué ocurre si no hay coincidencias? → Mensaje CA-01.2; no es fallo técnico; no se avanza al catálogo.
- ¿Qué ocurre si el criterio está vacío o solo tiene espacios? → Error en el campo; no se consulta el registro.
- ¿Qué ocurre si el NIT tiene letras o más de 15 caracteres? → Error CA-01.5 en el campo; no se consulta el registro. El relleno a 15 dígitos lo hace el servicio cuando el valor es válido.
- ¿Qué ocurre si la matrícula no es numérica? → Error en el campo; no se consulta. El relleno a 8 dígitos lo hace el servicio.
- ¿Qué ocurre si el tipo es NIT y falta el dígito de verificación? → Error en el campo; no se consulta. Sin checksum. El dígito no se concatena al NIT enviado.
- ¿Qué ocurre al cambiar de página? → Se reutiliza el criterio de la última búsqueda exitosa; no se pide reingresarlo.
- ¿Qué ocurre si el servicio no envía el total de coincidencias? → El índice N usa el tamaño de la página visible.
- ¿Qué ocurre si el solicitante escribe razón social o palabra clave? → No se consulta el registro hasta pulsar “Buscar Inscritos”. No hay búsqueda al escribir.
- ¿Qué ocurre si se pulsa “Buscar Inscritos” otra vez con el mismo criterio de nombre o palabra clave? → Se espacia al menos 500 ms y no se duplica la llamada en vuelo. El botón permanece deshabilitado mientras hay una consulta en curso.
- ¿Qué ocurre si el catálogo de la matrícula está vacío? → CA-02.4 y CTA “Nueva Busqueda” a `/buscar-inscritos`; no se liquida. El carrito, si tenía líneas de otra matrícula, se conserva.
- ¿Qué ocurre al pulsar “Adicionar otros certificados”? → Navega a `/buscar-inscritos` y conserva el carrito (mismo destino que “Nueva Busqueda”).
- ¿Qué ocurre si el catálogo no está disponible? → Toast CA-02.3; no se continúa hasta recuperarse; no se revela el nombre de la integración.
- ¿Qué ocurre si el inscrito es afiliado? → Flujo estándar (precios de catálogo). El indicador se reenvía al liquidar. Beneficio visual y login de afiliado quedan fuera.
- ¿Qué ocurre si elige otro inscrito con ítems ya en el carrito? → El carrito se conserva; el inscrito seleccionado y el catálogo pasan a ser los del nuevo; las líneas existentes mantienen la matrícula con la que se agregaron. No se pide confirmación ni se vacía el carrito.
- ¿Qué ocurre al liquidar un carrito con matrículas mixtas? → El POST envía la matrícula y el indicador de afiliado del inscrito **actualmente** seleccionado; las líneas van por tipo, cantidad y descripción. El contrato del servicio no admite matrícula por línea; el servicio consolida líneas del mismo tipo.
- ¿Qué ocurre al intentar la unidad 101? → Rechazo CA-03.2; el carrito permanece en 100 con la selección previa. El tope es la suma de todas las líneas, sin importar matrícula.
- ¿Qué ocurre si el carrito está vacío? → “Confirmar” deshabilitado; no se liquida.
- ¿Qué ocurre si se recarga la página con ítems en el carrito? → El carrito y el inscrito seleccionado se pierden (solo memoria de la sesión de página).
- ¿Qué ocurre si el correo es inválido? → Error en el campo; Liquidar deshabilitado; no se llama al servicio.
- ¿Qué ocurre si se pulsa Liquidar dos veces mientras la primera no responde? → El botón está deshabilitado; el servicio devuelve la misma orden si ambas van en vuelo.
- ¿Qué ocurre si se pulsa Liquidar otra vez **después** de un éxito? → Orden nueva; no se reutiliza la respuesta anterior en silencio.
- ¿Qué ocurre si la liquidación falla? → Aviso amigable; se conservan carrito y datos; se puede reintentar.
- ¿Qué ocurre si hay total > $0 sin URL de pasarela? → Aviso; se reconsulta la URL de pago; no se reliquida.
- ¿Qué ocurre si esa reconsulta tampoco está disponible? → Mismo aviso; la orden sigue vigente; no se reliquida.
- ¿Qué ocurre si el total es $0? → Confirmación inmediata sin pasarela; se muestra el número de orden.
- ¿Qué ocurre si el servicio trae unidades cubiertas y con costo? → Se informan antes de redirigir; no se recalculan. Si no vienen, no se inventan.
- ¿Qué ocurre si la orden venció? → “La orden de pago ha expirado”; se puede generar una solicitud nueva con los mismos datos.
- ¿Qué ocurre si el usuario abandona la pasarela? → La orden sigue vigente en el servicio hasta el 31-dic. Esta feature no implementa pantalla de retorno ni guarda el id. Si Atrás/bfcache aún tiene el id, MAY reconsultar la URL de pago; si no, la recuperación es `/descargas`.
- ¿Qué ocurre sin sesión de acceso al canal? → 401; el mecanismo transversal redirige a inicio de sesión; no hay modo anónimo.
- ¿Qué ocurre si se intenta tomar la identidad del inscrito o del solicitante de la credencial de acceso? → Queda prohibido; la ingresa el usuario.
- ¿Qué ocurre si se entra a `/carrito?matricula=` sin inscrito en memoria (enlace o recarga)? → Se resuelve el inscrito con `GET /inscritos?matricula=` y luego se carga el catálogo. Si esa búsqueda no trae coincidencias, CA-01.2 y se orienta a buscar; si el registro no está disponible, CA-01.4; MUST NOT cargar el catálogo a ciegas.
- ¿Qué ocurre si se entra a `/carrito` o `/liquidacion` sin `matricula` en la URL y sin inscrito en memoria? → No se consulta catálogo ni se liquida; se orienta a buscar un inscrito (FR-047). `/liquidacion` no usa query de matrícula: tras recarga se orienta a buscar.
- ¿Qué ocurre con `/descargas`? → No se toca.
- ¿Qué ocurre si se intenta persistir el carrito o el inscrito fuera de la memoria de la sesión de página? → Queda prohibido.

## Requirements *(mandatory)*

### Functional Requirements

**Búsqueda de inscrito (TKT-061 / HU-01 / RF-01 / RNF-01)**

- **FR-001**: El portal MUST completar la ruta existente `/buscar-inscritos` con el flujo real de búsqueda. MUST NOT crear una ruta distinta.
- **FR-002**: La pantalla MUST mostrar título “Búsqueda empresa”, stepper paso 1 (BUSQUEDA actual; CERTIFICADOS y PAGO pendientes) y CTA “Buscar Inscritos”. MUST reutilizar el encabezado de página y el stepper compartidos.
- **FR-003**: El formulario MUST mostrar u ocultar campos según la opción elegida, en este orden: Opciones de Búsqueda (selector institucional, placeholder “Seleccione”, catálogo `opcionesBusqueda`); Tipos de Identificación (solo si la opción es Identificación, catálogo `tiposDocumento`); Filtro / Número de Identificación (el label cambia si opción = Identificación y tipo = NIT); Dígito de Verificación (solo si tipo = NIT: obligatorio, exactamente 1 dígito 0–9, sin checksum, placeholder del legado). MUST NOT usarse `opcionesBusquedaEspecial`. MUST NOT hardcodearse esas listas en la pantalla.
- **FR-004**: Si el tipo es NIT, la pantalla MUST mostrar el párrafo institucional en negrita: «El criterio de búsqueda por tipo de identificación NIT aplica para consultar Personas Jurídicas.»
- **FR-005**: Cada búsqueda MUST enviar un solo criterio de negocio: Matrícula → `matricula`; Identificación → `nit`; Razón Social → `razonSocial`; Palabra Clave → `palabraClave`; Proponente → `numeroProponente`. El portal MUST enviar el valor ingresado; MUST NOT rellenar matrícula a 8 dígitos ni NIT a 15 (eso lo hace el servicio).
- **FR-006**: El portal MUST validar en el cliente **antes** de consultar: criterio vacío o solo espacios; Identificación + NIT con letras o longitud > 15 → “El NIT debe contener solo dígitos y máximo 15 caracteres” (CA-01.5); matrícula no numérica; dígito de verificación ausente o no dígito cuando tipo = NIT. En todos esos casos MUST NOT invocarse el servicio.
- **FR-007**: “Buscar Inscritos” MUST deshabilitarse mientras la consulta está en curso.
- **FR-008**: La búsqueda MUST dispararse solo con “Buscar Inscritos” o con el cambio de página (FR-009). MUST NOT buscarse al escribir en ninguna opción. En razón social o palabra clave, disparos sucesivos del mismo criterio MUST espaciarse al menos 500 ms y MUST NOT duplicarse en vuelo.
- **FR-009**: La consulta MUST usar el servicio de inscritos ya publicado (`GET /api/v1/inscritos`), paginado (`page` 0-based default 0; `size` default 20, máximo 50). El cambio de página MUST reutilizar el criterio de la última búsqueda exitosa (CA-01.3).
- **FR-010**: El listado MUST reutilizar la lista institucional de resultados: índice “Se encontraron N resultados…” (N = total de la consulta si el servicio lo envía; si no, N = tamaño de la página visible); columnas nombre/razón social, organización jurídica, Nº proponente, estado de matrícula (Activa / Cancelada), estado de proponente; hover/foco institucional; en móvil, encabezado oculto y etiqueta por celda. Cada fila MUST ser enlace a ancho completo a `/carrito?matricula={matricula}` (y `proponente` si aplica).
- **FR-011**: Una búsqueda sin coincidencias (respuesta exitosa con lista vacía y mensaje de negocio) MUST mostrar “No se encontraron inscritos con los criterios ingresados” (CA-01.2), sin error técnico ni aviso de fallo, y MUST NOT avanzar al catálogo.

**Catálogo por matrícula (TKT-061 / HU-02 / RF-02, RF-08 / RN-09, RN-10)**

- **FR-012**: Al elegir un inscrito o al abrir `/carrito?matricula={matricula}`, el portal MUST pasar el stepper a paso 2. Si no hay inscrito en memoria o la matrícula de la URL difiere, MUST resolverlo primero con `GET /api/v1/inscritos?matricula=` (un criterio, `page` 0) y conservar al menos matrícula, indicador de afiliado, estado de proponente y razón social; **después** MUST cargar el catálogo (`GET /api/v1/inscritos/{matricula}/certificados`). MUST NOT cargar el catálogo sin inscrito resuelto. Sin coincidencias en esa resolución → CA-01.2 y orientar a buscar. Registro no disponible → CA-01.4. MUST NOT reaplicar exclusiones RN-09/RN-10 ni mostrar tipos no enviados por el servicio ni inventar precios.
- **FR-013**: Con tipos emitibles, el portal MUST mostrar el texto de instrucción del legado (tope 100), el rótulo **RESULTADOS** y una tabla de dos columnas: **Tipo de certificado** (nombre y `Valor c/u $` sin decimales, locale `es-CO`) y **Cantidad** (`+`, `-` y el número de esa fila; inicia en 0). `+` MUST agregar o incrementar la línea del tipo con la matrícula del inscrito **entonces** seleccionado. `-` MUST decrementar; en 0 MUST quitar la línea y MUST NOT mutar si ya está en 0. MUST NOT pintarse la descripción del tipo. MUST NOT usarse “Agregar al carrito” ni el encabezado “Nombre o razón social” en esta tabla. La línea conserva esa matrícula aunque luego se elija otro inscrito.
- **FR-014**: Un catálogo vacío de negocio MUST mostrar “No hay certificados disponibles para esta matrícula” (CA-02.4) y el CTA “Nueva Busqueda”, que MUST navegar a `/buscar-inscritos` sin vaciar el carrito. MUST NOT continuar a liquidar.
- **FR-015**: Si el catálogo no está disponible, el portal MUST mostrar el aviso institucional con el texto CA-02.3 (“El servicio no está disponible en este momento. Intente más tarde.”), MUST NOT continuar hasta recuperarse y MUST NOT revelar el nombre de la integración.
- **FR-016**: El inscrito seleccionado (matrícula, indicador de afiliado, estado de proponente, razón social) MUST conservarse en la memoria de la sesión de página para carrito y liquidación. Elegir **otro** inscrito MUST sustituir ese contexto y cargar el catálogo de la nueva matrícula; MUST NOT vaciar el carrito ni pedir confirmación. MUST NOT persistirse en almacenamiento local. MUST NOT tomarse la identidad de negocio de la credencial de acceso al canal.

**Carrito (TKT-062 / HU-03 / RF-03 / RN-02)**

- **FR-017**: El portal MUST completar la ruta existente `/carrito`. Stepper paso 2. Título con contexto “Búsqueda empresa” + “Carro de compras”. Texto de instrucción del legado (tope 100). Ficha de la matrícula seleccionada (razón social, Matrícula N°, Proponente N°, Tipo de organización). Si hay tipos en el catálogo, MUST mostrar “Adicionar otros certificados” (también con todas las cantidades en 0); al pulsarlo MUST navegar a `/buscar-inscritos` sin vaciar el carrito.
- **FR-018**: Las cantidades MUST ajustarse con `+` / `-` en la tabla de tipos (cantidad de la fila = tipo + matrícula **actual**). MAY contener líneas de matrículas distintas en el store; el número de cada fila MUST NOT incluir unidades de otra matrícula. El tope de 100 es la suma de cantidades de **todas** las líneas. MUST NOT calcular descuentos de afiliado ni badges gratuitos. Con ≥ 1 unidad, `/carrito` MUST mostrar el rótulo **DETALLE** y el heading colapsable **TOTAL: $X** + **Ver detalle** + recuento de unidades + chevron (fondo `--ccb-azul-institucional`, texto blanco). El detalle nace colapsado. Al expandir, MUST mostrar líneas con **Tipo de certificado** (MUST NOT “Nombre o razón social”), **Cantidad**, **Valor** (subtotal) y **X** para quitar esa línea. Cada fila MUST mostrar `{nombre}({matricula})`. Si el carrito queda en 0, el bloque DETALLE MUST ocultarse.
- **FR-019**: Un intento que dejaría 101 o más unidades (suma de cantidades) MUST rechazarse con “El máximo de certificados por transacción es 100” (CA-03.2); el carrito MUST permanecer en 100 sin perder la selección.
- **FR-020**: En rutas distintas de `/carrito` y `/descargas`, el recuento MUST reflejarse en `CarritoIndicator` del shell. En `/carrito` el heading TOTAL vive en el bloque DETALLE (MUST NOT duplicarse el indicador del shell). MUST NOT usarse FAB ni badge Material.
- **FR-021**: “Confirmar” MUST estar centrado, deshabilitado si el carrito está vacío, y MUST navegar a `/liquidacion` conservando el carrito en memoria.
- **FR-022**: El carrito MUST sobrevivir la navegación entre `/buscar-inscritos`, `/carrito` y `/liquidacion` y MUST vaciarse al recargar. MUST NOT persistirse en almacenamiento local.

**Datos del solicitante y liquidación (TKT-062 / HU-03 / RF-04, RF-05, RF-14 / RN-03 / RNF-02)**

- **FR-023**: El portal MUST completar la ruta existente `/liquidacion`. Stepper paso 3 (PAGO actual; BUSQUEDA y CERTIFICADOS listos). La pantalla MUST nacer en **Búsqueda Solicitante**: tipo de identificación (`tiposDocumento`), número, CTA **Buscar** y, si tipo = NIT (`id === "2"`), Digito de Verificación (1 dígito 0–9). Tras una búsqueda exitosa MUST mostrar **Datos solicitante** con labels encima; requeridos con marca institucional. Campos de datos: primer nombre, primer apellido, correo obligatorio; segundo nombre, segundo apellido, teléfono y dirección opcionales. Ayudas: teléfono 7–10, dirección mínimo 10. Checkbox de términos con enlace subrayado al PDF institucional del canal. MUST NOT mostrar el formulario de datos ni “Liquidar” antes de “Buscar”.
- **FR-024**: Correo ausente o inválido MUST mostrar error en el campo, MUST deshabilitar “Liquidar” y MUST NOT llamar al servicio (CA-03.4). “Continuar” es el alias legado de ese CTA; MUST NOT haber un segundo botón con ese rótulo.
- **FR-025**: El botón de liquidar MUST deshabilitarse mientras la operación está en curso (CA-03.5). Tras un éxito, un segundo “Liquidar” por insistencia del usuario MUST tratarse como orden nueva; MUST NOT reutilizarse en silencio la respuesta anterior.
- **FR-026**: La liquidación MUST invocarse con `POST /api/v1/liquidaciones` (servicio de negocio estándar 36). Payload: matrícula del inscrito **actualmente** seleccionado, indicador de afiliado de ese inscrito (omitir o falso si no hay dato), solicitante y líneas (`tipoCertificadoId`, `idServicio` tarifario de TiendaWS, `cantidad`, `descripcion`). `idServicio` MUST copiarse del tipo de catálogo al agregar al carrito (p. ej. `01010101`); MUST NOT enviarse el id de catálogo como tarifario. MUST NOT enviarse matrícula por línea (el contrato del servicio no la admite). Un carrito mixto MUST liquidarse igual: todas las líneas quedan asociadas en el servicio a la matrícula del inscrito actual. El cliente HTTP MUST usarse solo en el servicio de aplicación de liquidación. MUST NOT invocarse flujos de afiliados, especiales ni depósitos. MUST NOT consultarse de nuevo el registro ni el login de afiliado para el indicador.
- **FR-027**: Ante éxito, el portal MUST conservar identificador de solicitud, número de orden, total y fecha límite **tal como las envía el servicio**. MUST NOT calcular la fecha límite en el cliente.
- **FR-028**: Rechazo por tope 100 del servicio MUST mostrar CA-03.2 y conservar carrito y datos. Validación de campos MUST mostrarse en el campo y conservar datos. Liquidación no disponible MUST mostrar aviso amigable, conservar carrito y datos, y permitir reintentar (CA-03.3). El portal MUST NOT imponer un tiempo de espera propio más agresivo que el del servicio (P95 percibido < 10 s, RNF-02).

**Pago: pasarela o confirmación en cero (TKT-062 / HU-10, HU-11 / RF-06, RF-07)**

- **FR-029**: Si total > $0 y hay URL de pasarela, el portal MUST redirigir el navegador a esa URL. MUST NOT construir la URL ni encriptar el identificador de solicitud.
- **FR-030**: Si total > $0 y no hay URL de pasarela, el portal MUST avisar, conservar la orden y reconsultar `GET /api/v1/solicitudes/{id}/pago-url`. Si esa consulta no está disponible, MUST mostrar el mismo aviso y MUST NOT reliquidar (CA-10.3).
- **FR-031**: Si el servicio informa unidades cubiertas y unidades con costo, el portal MUST mostrarlas **antes** de redirigir (CA-11.3). MUST NOT calcularlas. Si vienen nulas u omitidas, MUST NOT inventarlas.
- **FR-032**: Si hay confirmación inmediata / total = $0, el portal MUST mostrar la pantalla de confirmación **sin** pasarela (CA-11.1): número de orden y que la solicitud quedó pagada / en generación. MUST NOT exigirse login de afiliado.
- **FR-033**: Tras redirigir a la pasarela, esta feature MUST terminar. MUST NOT implementarse pantalla de retorno, `/liquidacion?solicitudId=` ni persistencia de `solicitudId`. El abandono MUST dejar la orden vigente en el servicio hasta el 31 de diciembre (CA-10.2). Si Atrás/bfcache aún tiene el identificador en memoria, el portal MAY reconsultar la URL de pago. Si la memoria se perdió, la recuperación MUST ser `/descargas` (ya entregada). MUST NOT implementarse el historial en esta feature.
- **FR-034**: Orden vencida MUST mostrar “La orden de pago ha expirado” (CA-10.4) y la opción de generar una nueva solicitud con los mismos datos (reenviar liquidación).
- **FR-035**: El portal MUST NOT implementar ni simular el callback de confirmación de pago. Ese recurso pertenece al servicio.

**Sesión, errores, calidad e identidad**

- **FR-036**: Las llamadas de esta feature MUST reutilizar los mecanismos transversales ya entregados (credencial de acceso al canal, identificador de correlación, tratamiento de no autorizado y de servicio no disponible). MUST NOT reimplementarse. Sin credencial, esos recursos MUST fallar como no autorizados; no hay modo anónimo. Ante demasiadas solicitudes el portal MUST mostrar “Demasiadas solicitudes; reintente más tarde”. Ante validación del servicio, mensaje amigable en el campo, sin pila técnica. Ante servicio no disponible, toast institucional con el mensaje del servicio o el genérico ya definido.
- **FR-037**: El login de afiliado MUST NOT aplicarse. La identidad de negocio del inscrito y del solicitante la ingresa el usuario; MUST NOT tomarse de la credencial de acceso al canal.
- **FR-038**: El cliente HTTP MUST usarse solo en los servicios de aplicación de esta feature (inscritos, catálogo, liquidación), nunca en las pantallas. El estado MUST usarse con el mecanismo de señales del stack acordado. El formulario MUST ser reactivo.
- **FR-039**: El desarrollo MUST seguir TDD: especificación automatizada en rojo antes del servicio, del almacén de carrito ampliado y de cada pantalla; luego el mínimo que la hace pasar; después extraer el anti-duplicado / espaciado de 500 ms del CTA de búsqueda a un operador compartido y el anti-doble-clic a una directiva reutilizable. MUST NOT especificarse búsqueda al escribir.
- **FR-040**: Las tres pantallas MUST cumplir WCAG 2.1 nivel AA (contraste, foco, teclado, labels, indicación de campo inválido) (RNF-33).
- **FR-041**: Las tres pantallas MUST ser responsive y usables en Chrome, Edge, Firefox y Safari (RNF-31).
- **FR-042**: Fechas MUST mostrarse `dd/MM/yyyy` y montos `$` sin decimales (locale `es-CO`).
- **FR-043**: El portal MUST NOT configurar ni relajar CORS; esa política permanece en los microservicios.
- **FR-044**: Esta feature MUST NOT llamar integraciones SOAP desde el portal, MUST NOT aplicar RN-09/RN-10 en el portal, MUST NOT liquidar contra el servicio institucional desde el cliente, MUST NOT encriptar el identificador de solicitud y MUST NOT recibir el callback de pasarela. El portal MUST consumir `GET /api/v1/solicitantes` (CA-03.6); la invocación a `ObtenerDatosCliente` de WCF Pagos / PUP es responsabilidad de `solicitudes-api`. MUST NOT invocarse SOAP PUP/WCF Pagos desde el SPA.
- **FR-045**: El copy MUST preservar, **en la pantalla que corresponde**, “Buscar Inscritos”, “RESULTADOS”, “Tipo de certificado”, “Cantidad”, “Valor c/u”, “DETALLE”, “TOTAL”, “Ver detalle”, “Confirmar”, “Atrás”, “Buscar”, “Liquidar”, “Nueva Busqueda”, “Adicionar otros certificados”. “Continuar” es alias de “Liquidar” (no un CTA distinto). MUST NOT “modernizarse” por sinónimos de producto ni reintroducirse “Agregar al carrito”. MUST NOT usarse “Nombre o razón social” en la tabla de detalle. “Nueva Busqueda” y “Adicionar otros certificados” MUST navegar ambos a `/buscar-inscritos` y MUST conservar el carrito.
- **FR-048**: “Buscar” en `/liquidacion` MUST validar en el cliente **antes** de consultar: tipo ausente; número vacío; Cédula (`id === "1"`) no numérica o > 15 caracteres; NIT (`id === "2"`) no numérico o > 9 caracteres; dígito ausente, no dígito o más de 1 carácter cuando tipo = NIT; otros tipos > 15 caracteres. En esos casos MUST NOT invocarse el servicio. Si tipo = NIT, el número enviado MUST ser `{numero}{digito}` (concatenación del legado). El portal MUST usar `GET /api/v1/solicitantes?tipoDocumento=&numeroDocumento=`. MUST NOT buscar al escribir. MUST deshabilitar “Buscar” mientras la consulta está en curso. Si PUP no halla al cliente, MUST avanzar igual y dejar nombres editables (paridad con el modal “sin datos” del legado). Si el servicio no está disponible, MUST avisar y MUST NOT perder tipo/número.
- **FR-046**: Las pantallas MUST reutilizar shell, tema y bloques compartidos del andamiaje. MUST NOT reinventarlos. MUST NOT tocar `/descargas`. MUST NOT introducir un tema visual ajeno a CCB ni inventar rutas distintas de `/buscar-inscritos`, `/carrito` y `/liquidacion`.
- **FR-047**: Si el usuario entra a `/carrito` **sin** `matricula` en la URL y **sin** inscrito en memoria, o a `/liquidacion` sin inscrito en memoria, el portal MUST NOT consultar catálogo ni liquidar; MUST orientar a buscar un inscrito. Una URL `/carrito?matricula=` MUST resolverse según FR-012; no aplica este rechazo.

### Key Entities

- **Criterio de búsqueda**: Una opción institucional (`opcionesBusqueda`) y el valor ingresado por el solicitante. Si la opción es Identificación, incluye tipo de documento (`tiposDocumento`). Si el tipo es NIT, el dígito de verificación es obligatorio en pantalla (1 dígito 0–9, sin checksum) y no se concatena al valor enviado. Un solo criterio de negocio por consulta. La identidad no proviene de la credencial de acceso al canal.
- **Inscrito seleccionado**: Resultado elegido: matrícula, razón social, organización jurídica, número de proponente, estado de matrícula, estado de proponente e indicador de afiliado. Vive en la memoria de la sesión de página; se pierde al recargar. Si la URL trae `matricula` y no hay contexto (o difiere), se vuelve a resolver con la búsqueda publicada antes de cargar el catálogo. Cambiar de inscrito sustituye este contexto y no vacía el carrito. El indicador de afiliado del inscrito **actual** se reenvía al liquidar; no se vuelve a consultar salvo esa resolución por URL.
- **Tipo de certificado del catálogo**: Ítem emitible para la matrícula, con identificador, nombre, descripción y precio unitario. El conjunto lo define el servicio (ya filtrado); el portal no excluye IDs ni inventa precios.
- **Carrito**: Colección de líneas (tipo, cantidad, precio, matrícula de origen) con tope de 100 unidades (suma de cantidades de todas las líneas). MAY mezclar matrículas. Cada línea conserva y muestra la matrícula con la que se agregó. Subtotal recalculado en pantalla. Sobrevive la navegación entre las tres rutas y el cambio de inscrito; se vacía al recargar. No persiste fuera de la memoria de la sesión de página. No aplica descuentos de afiliado. Al liquidar, el servicio recibe una sola matrícula (la del inscrito actual) y consolida líneas del mismo tipo.
- **Solicitante**: Persona que pide los certificados. Atributos: tipo y número de documento, primer nombre, primer apellido, **correo obligatorio**; segundo nombre, segundo apellido, teléfono y dirección opcionales. Aceptación de términos.
- **Orden de pago / liquidación**: Resultado del servicio: identificador de solicitud, número de orden, total, fecha límite (31-dic del año en curso, mostrada no calculada), URL de pasarela opcional, confirmación inmediata, y opcionalmente unidades cubiertas / unidades con costo. El portal no construye la URL ni simula el cobro.
- **Confirmación**: Pantalla posterior a un total $0 (o equivalente de confirmación inmediata): número de orden y estado pagada / en generación, sin pasarela y sin login de afiliado.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100 % de las búsquedas de prueba con criterio válido, el solicitante ve la lista paginada del inscrito (o el mensaje de vacío) en las columnas del legado, puede cambiar de página sin reingresar el criterio, y el 95 % de esas búsquedas se perciben en menos de 2 segundos (CA-01.1, CA-01.3 / RNF-01). El 0 % de las pruebas dispara una consulta al escribir; el 100 % de las búsquedas de negocio se originan en “Buscar Inscritos” o en el cambio de página.
- **SC-002**: El 100 % de las búsquedas sin coincidencias muestran “No se encontraron inscritos con los criterios ingresados” y el 0 % se presentan como fallo técnico ni avanzan al catálogo (CA-01.2).
- **SC-003**: El 100 % de los intentos con criterio vacío, NIT con letras o longitud > 15, matrícula no numérica, o dígito de NIT ausente/inválido, muestran error en el campo y el 0 % consulta el registro (CA-01.5). El 0 % de las pruebas valida checksum del NIT.
- **SC-004**: El 100 % de las selecciones de inscrito con tipos emitibles muestran instrucción de tope 100, **RESULTADOS**, tabla **Tipo de certificado** | **Cantidad**, `Valor c/u $` sin decimales y `+` / `-` que incorporan el ítem correcto (CA-02.5). El 0 % de las pruebas muestra un tipo que el servicio no envió, reaplica exclusiones en el portal (CA-02.1) o pinta “Agregar al carrito”. El 100 % de las entradas a `/carrito?matricula=` sin inscrito en memoria resuelven primero el inscrito por búsqueda y luego el catálogo; el 0 % carga el catálogo a ciegas. El 100 % de las entradas a `/carrito` o `/liquidacion` sin query de matrícula y sin memoria orientan a buscar sin consultar catálogo ni liquidar.
- **SC-005**: El 100 % de los catálogos vacíos de negocio muestran “No hay certificados disponibles para esta matrícula” y “Nueva Busqueda” lleva a `/buscar-inscritos` sin vaciar el carrito; el 0 % continúa a liquidar (CA-02.4). El 100 % de las pulsaciones de “Adicionar otros certificados” (catálogo con tipos, aunque las cantidades estén en 0) navegan a `/buscar-inscritos` y conservan el carrito.
- **SC-006**: El 100 % de los intentos de unidad 101 se rechazan con “El máximo de certificados por transacción es 100” y el carrito permanece en 100 sin perder la selección (CA-03.2 / RN-02). El 100 % de los carritos de exactamente 100 unidades permiten confirmar si el resto es válido. El 100 % de las pruebas que eligen otro inscrito con ítems en el carrito conservan esas líneas (matrícula de origen intacta) y el 0 % vacía el carrito. El 100 % de las liquidaciones de un carrito mixto envían la matrícula del inscrito actualmente seleccionado y **cero** matrícula por línea.
- **SC-007**: El 100 % de los correos ausentes o mal formados dejan “Liquidar” deshabilitado y producen **cero** llamadas al servicio de liquidación (CA-03.4).
- **SC-008**: El 100 % de las liquidaciones en curso mantienen el botón deshabilitado (CA-03.5). El 100 % de los “Liquidar” posteriores a un éxito se tratan como orden nueva (no se reutiliza en silencio la respuesta anterior).
- **SC-009**: El 95 % de las liquidaciones válidas se perciben concluidas en menos de 10 segundos (RNF-02). El 100 % de los fallos de liquidación conservan carrito y datos y permiten reintentar (CA-03.3).
- **SC-010**: El 100 % de las liquidaciones de prueba con total > $0 y URL de pasarela redirigen el navegador a esa URL sin que el portal construya la dirección (CA-10.1). El 100 % de las que llegan sin URL reconsultan la URL de pago y, si esa consulta falla, no reliquidan (CA-10.3).
- **SC-011**: El 100 % de las liquidaciones con total $0 / confirmación inmediata muestran la pantalla de confirmación con número de orden y **sin** pasarela (CA-11.1). El 0 % exige login de afiliado en esa pantalla.
- **SC-012**: Cuando el servicio informa unidades cubiertas y con costo, el 100 % de las pruebas las muestran antes de redirigir y el 0 % las recalcula con precios de catálogo (CA-11.3). Cuando no vienen, el 0 % las inventa.
- **SC-013**: El 100 % de las órdenes vencidas de prueba (reconsulta **antes** de salir) muestran “La orden de pago ha expirado” y ofrecen generar una solicitud nueva (CA-10.4). El 100 % de los abandonos de pago de prueba dejan la orden vigente hasta el 31-dic en el servicio (CA-10.2). El 0 % de las pruebas de esta feature implementa pantalla de retorno, `sessionStorage` de `solicitudId` o `/liquidacion?solicitudId=`.
- **SC-014**: El 100 % de las consultas o liquidaciones de prueba sin sesión de acceso al canal fallan como no autorizadas y el usuario es redirigido a inicio de sesión; el 0 % obtiene inscritos, catálogo u orden en modo anónimo.
- **SC-015**: El 100 % de revisores de aceptación reconocen `/buscar-inscritos`, `/carrito` y `/liquidacion` como el Servicio Virtual CCB (mismos copy y bloques, stepper correcto) y el 0 % encuentra una ruta nueva, un rediseño, un tema visual ajeno o un cambio en `/descargas`.
- **SC-016**: Un solicitante que ya conoce el inscrito completa el recorrido búsqueda → catálogo → carrito → datos → liquidación en menos de 5 minutos en el primer intento (hasta ver pasarela o confirmación).
- **SC-017**: Las tres pantallas son usables en Chrome, Edge, Firefox y Safari, en escritorio y viewport estrecho, en el 100 % de los recorridos de aceptación (RNF-31).
- **SC-018**: El 100 % de las cargas de prueba con catálogos disponibles muestran Opciones de Búsqueda y Tipos de Identificación como selectores institucionales cuyas opciones coinciden con los catálogos `opcionesBusqueda` y `tiposDocumento`; el 0 % usa listas fijas en la pantalla.

## Assumptions

- TKT-060 (`specs/009-portal-certificados`) ya entregó shell CCB, tokens de marca, bloques compartidos (encabezado de página, stepper, selector, lista de resultados, mensaje de error, indicador de carga, avisos, indicador de carrito), interceptores de credencial / correlación / no autorizado / servicio no disponible, proxy de desarrollo, almacén de carrito en memoria (tope 100, se vacía al recargar) y las rutas `/buscar-inscritos`, `/carrito` y `/liquidacion` como maquetas estáticas. Esta feature **sustituye** esas maquetas; no reabre el andamiaje.
- TKT-066 (`specs/010-portal-historial-descargas`) ya entregó `/descargas`. Esta feature **no** la modifica.
- El corte de consulta (`specs/011-consulta-solicitudes`, TKT-030 / TKT-031 / TKT-037) ya publicó búsqueda paginada de inscritos, catálogo filtrado por matrícula y catálogos institucionales. Esta feature **consume** esos contratos; no los modifica. El portal no reaplica RN-09/RN-10.
- El corte de liquidación (`specs/012-flujo-estandar-solicitudes`, TKT-032 / TKT-033 / TKT-034) ya publicó liquidación estándar, URL de pago y pago en cero. Esta feature **consume** esos contratos; no los modifica. No implementa el callback de pasarela, la notificación de PDF ni la devolución.
- La credencial de acceso al canal (JWT del proveedor institucional, modelo máquina a máquina) la adjunta el interceptor ya existente. Un request de negocio sin credencial falla como no autorizado. No hay pantalla de login de usuario en este ticket. MAUC SSO no aplica (TKT-063).
- Catálogo y carrito conviven en `/carrito` (patrón del legado): al elegir inscrito se carga la tabla de tipos con `+` / `-`; “Confirmar” vive en la misma ruta. `/liquidacion` es el paso 3 (datos + liquidar). “Nueva Busqueda” (catálogo vacío) y “Adicionar otros certificados” (catálogo con tipos) navegan ambos a `/buscar-inscritos` y conservan el carrito.
- El carrito MAY mezclar matrículas. Elegir otro inscrito no vacía el carrito. El POST de liquidación envía solo la matrícula (e `esAfiliado`) del inscrito actualmente seleccionado; el servicio consolida líneas del mismo tipo. Cada línea muestra en pantalla la matrícula con la que se agregó.
- `/carrito?matricula=` sin inscrito en memoria (o con matrícula distinta) se resuelve con `GET /api/v1/inscritos?matricula=` y después se carga el catálogo. Sin query y sin memoria —o en `/liquidacion` sin memoria— se orienta a buscar (FR-047). La recarga vacía el carrito; el query solo recupera el inscrito, no las líneas.
- Opciones de búsqueda: 1 Matrícula, 2 Identificación, 3 Razón Social, 4 Palabra Clave, 5 Proponente, obtenidas del recurso `opcionesBusqueda`. Tipos de documento del recurso `tiposDocumento`. Si el recurso añade o retira ítems, la pantalla refleja esa lista.
- Dígito de Verificación: fidelidad visual y obligatoriedad cuando el tipo es NIT; exactamente 1 dígito (0–9); sin checksum. No se concatena al NIT. El NIT viaja tal como lo escribió el usuario.
- El PDF de términos del canal general es el institucional ya documentado en la guía de imagen del portal (`recursos.ccb.org.co` / términos y condiciones de certificados electrónicos).
- Fecha límite de pago: el servicio la envía (31 de diciembre del año en curso). El portal la muestra; no la calcula.
- `esAfiliado` del payload de liquidación se copia del inscrito seleccionado (dato de spec 011). Ausente → omitir o falso. El servicio usa ese dato para alertas de pago en cero; el portal no muestra esa alerta operativa.
- Unidades cubiertas / con costo: solo se muestran si el servicio las envía. En esta feature el flujo de afiliados con liquidación distinta no está activo; el desglose puede venir nulo.
- Pago abandonado: esta feature termina en el redirect. No hay pantalla de retorno ni persistencia del id. Recuperación posterior = `/descargas`. Reconsultar `pago-url` solo si Atrás/bfcache aún tiene el identificador en memoria.
- TDD es obligatorio (constitución VIII). Artefactos de construcción del ticket: servicio de inscritos (éxito / NIT inválido antes de llamar / servicio caído / escribir no dispara consulta; 500 ms solo entre disparos sucesivos del CTA con el mismo criterio de nombre o palabra clave), servicio o pantalla de catálogo (tabla Tipo de certificado / Cantidad; `+` / `-`; `Valor c/u`), almacén de carrito ampliado (cantidad/subtotal, tope 101), pantalla de datos del solicitante (correo inválido deshabilita Liquidar), servicio de liquidación (éxito / tope 100 / URL de pago no disponible), pantallas de carrito y confirmación (botón deshabilitado durante la llamada; total > 0 → pasarela; total = 0 → confirmación). Cliente HTTP solo en servicios. Estado con señales. Formulario reactivo. Tras el verde: operador compartido de anti-duplicado del CTA y directiva anti-doble-clic.
- Referencia viva: `https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/buscar-inscritos`. Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.2, §6.4, §6.5 y checklist §12. ADR-0001. Fuente legado: `CERTIFICADOS_ELECTRONICOS_NET/CCB.Certificados.Presentacion`.
- Dependencias ya implementadas: TKT-060, TKT-030, TKT-031, TKT-032, TKT-033, TKT-034. TKT-061 es prerequisito de TKT-062 **dentro de esta misma spec**.
- CORS es responsabilidad de los microservicios (constitución VI). El portal no lo configura.

### Fuera de alcance

- Reimplementar o modificar el servicio de solicitudes (`specs/011-consulta-solicitudes`, `specs/012-flujo-estandar-solicitudes`). El portal consume los contratos existentes; no llama SOAP, no aplica RN-09/RN-10, no liquida contra el servicio institucional desde el cliente, no encripta el identificador de solicitud, no recibe el callback de pasarela.
- Login de afiliado, validación de representante legal, clasificación visual de certificados gratuitos, cierre de sesión de afiliado (TKT-063).
- Matrícula principal de establecimientos (HU-05).
- Especiales, negativo no matriculado, Kardex, costumbres (TKT-065). `opcionesBusquedaEspecial` no se usa aquí.
- Depósitos financieros y su acceso propio (TKT-064).
- Historial y descarga de archivos (TKT-066, ya entregado). MUST NOT modificarse `/descargas`.
- Notificación de PDF (HU-15) y devolución (HU-16): son del servicio / backoffice.
- Andamiaje del portal, shell, tema, interceptores y almacén de carrito inicial (ya en TKT-060); esta feature los completa, no los reescribe.
- Persistencia del carrito o del inscrito seleccionado fuera de la memoria de la sesión de página, o entre recargas.
- Tema visual ajeno a CCB, “mejorar” el diseño, copiar la hoja de estilos genérica del legado, inventar rutas distintas de `/buscar-inscritos`, `/carrito`, `/liquidacion`.
