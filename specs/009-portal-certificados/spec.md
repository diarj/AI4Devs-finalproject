# Feature Specification: Portal Certificados — Andamiaje, Imagen Corporativa y Bloques Compartidos

**Feature Branch**: `009-portal-certificados`

**Created**: 2026-08-12

**Status**: Ready for implementation

**Input**: User description: "Configurar el Portal Certificados (EPIC-06 / TKT-060) como SPA Angular 22 autenticada del canal digital de certificados mercantiles de la Cámara de Comercio de Bogotá: andamiaje de arquitectura, imagen corporativa y bloques compartidos para que las features posteriores (búsqueda, carrito, liquidación, afiliados, depósitos, especiales, costumbres, descargas) no inventen UI ni estructura."

## Clarifications

### Session 2026-08-12

- Q: ¿Qué hace “válido” al token en TKT-060? → A: Presencia: “válido” = valor no nulo y no vacío **tras trim** en `sessionStorage` (whitespace ≡ ausente); tests lo inyectan; sin llamada a Cognito
- Q: ¿A qué rutas se aplica la guarda en TKT-060? → A: Stubs de feature públicos; guarda solo en pruebas; `/login` stub como destino de 401/guarda
- Q: ¿El carrito sobrevive un refresco de página en TKT-060? → A: Solo memoria: sobrevive navegación entre rutas; se vacía al refrescar
- Q: ¿Cuál es el ciclo de vida del correlation ID en el portal? → A: Un id por sesión de página (se genera al arrancar; todas las peticiones lo reutilizan hasta recargar)
- Q: ¿Qué tan vivo es el esqueleto de `/buscar-inscritos` en TKT-060? → A: Maqueta estática (estado por defecto); CTA no busca ni valida; sin mostrar/ocultar campos

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Reconocer el Servicio Virtual CCB desde el primer viewport (Priority: P1) 🎯 MVP

Como ciudadano o solicitante que entra al canal de certificados mercantiles, quiero ver de inmediato el shell institucional del Servicio Virtual CCB (logo, rótulo, menú y tipografía), para confiar en que estoy en el canal oficial de la Cámara de Comercio de Bogotá y no en un sitio genérico o en un placeholder de producto.

**Why this priority**: La identidad visual es inmutable: esta feature es una migración, no un rediseño. Sin el shell corporativo y sin eliminar el placeholder actual, ninguna pantalla posterior puede validarse frente a negocio ni frente a la guía de imagen. Es el valor visible del ticket y el criterio de aceptación de marca.

**Independent Test**: Abrir el portal en escritorio y en viewport estrecho, recorrer el menú (teclado y puntero), y contrastar el primer viewport contra el checklist visual §12 de la guía de imagen corporativa del portal de certificados. Verificar que no queda rastro del placeholder de arranque (tipografía genérica Inter, pastillas redondeadas, degradado púrpura, título de producto, idioma inglés, icono de Angular).

**Acceptance Scenarios**:

1. **Given** cualquier ruta del portal, **When** el visitante carga la página, **Then** ve el shell corporativo: logo CCB, texto “Servicio Virtual” (visible en escritorio; puede ocultarse bajo el umbral de ancho definido en la guía), barra institucional `--ccb-azul-institucional` (`#033864`) a ancho completo con el título “Certificados Electrónicos”, y menú off-canvas.
2. **Given** el menú cerrado, **When** el visitante abre el menú, **Then** el panel aparece desde la derecha, fondo `--ccb-menu-fondo` (`#202221`), ancho máximo 390 px, overlay detrás del panel (overlay z-index 98 / panel 99), y los ítems institucionales del portal de certificados (Inicio, Solicitud de certificados, Descarga de certificados, Verificación de certificados, Preguntas frecuentes, submenú Términos y condiciones / Protección de datos / Contáctenos, pie “Cámara de Comercio de Bogotá / Todos los derechos reservados”).
3. **Given** el menú abierto, **When** el visitante pulsa Escape o activa el overlay, **Then** el menú se cierra.
4. **Given** el documento de la página, **When** se inspecciona el idioma, el título y el icono, **Then** el idioma es `es-CO`, el título es `CCB Certificados` y el favicon es el de CCB (no el de Angular).
5. **Given** fechas y montos mostrados por el andamiaje (pipes de locale; T067), **When** se presentan al usuario, **Then** las fechas usan `dd/MM/yyyy` y la moneda usa `$` sin decimales (locale `es-CO`).
6. **Given** el primer viewport, **When** un revisor de aceptación compara con el sitio actual del Servicio Virtual, **Then** el lenguaje visual es plano, cuadrado, sobrio e institucional (TradeGothicLTPro o fallback Helvetica/Arial); MUST NOT aparecer Inter/Roboto como tipografía principal, pastillas redondeadas, sombras multi-capa, modo oscuro, degradados púrpura ni apariencia Material.
7. **Given** el enlace “Verificación de certificados” del menú, **When** el visitante lo activa, **Then** navega a la URL del portal de verificación configurada por ambiente; MUST NOT estar fijada a la URL de producción en el código de menú.

---

### User Story 2 - Recorrer las rutas del canal con esqueleto visual del legado (Priority: P1)

Como ciudadano, quiero que las direcciones del canal coincidan con las del Servicio Virtual actual y que cada pantalla muestre al menos el encabezado institucional con el título correcto, para orientarme igual que hoy aunque los flujos de negocio aún no estén implementados.

**Why this priority**: Alinea comunicación, analítica y memoria de uso con el legado. Los esqueletos de inicio, búsqueda y descargas permiten validar look & feel antes de TKT-061…066.

**Independent Test**: Navegar desde la raíz y desde el menú a `/inicio`, `/buscar-inscritos` y `/descargas`, y a las demás rutas stub (`/carrito`, `/liquidacion`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres`). Comprobar títulos, presencia o ausencia de stepper, y que el cuerpo puede ser placeholder sin romper el shell.

**Acceptance Scenarios**:

1. **Given** un visitante que abre la raíz del portal (`''`), **When** carga la aplicación, **Then** es redirigido a `/inicio`.
2. **Given** `/inicio`, **When** se muestra la pantalla, **Then** aparece el hub de opciones a ancho de contenedor (patrón `.item-nav-ser`), **sin** stepper ni breadcrumb, con destinos de Solicitud, Descarga y Verificación aunque el negocio de esos destinos aún no exista, y el texto legal de la Ley 527 de 1999 bajo la lista.
3. **Given** `/buscar-inscritos`, **When** se muestra la pantalla, **Then** aparece la maqueta visual en estado por defecto: stepper en paso 1 (BUSQUEDA actual; CERTIFICADOS y PAGO pendientes), encabezado de página corporativo y los campos de búsqueda como en el criterio Matrícula (opciones de búsqueda, filtro/número, CTA “Buscar Inscritos”). MUST NOT mostrar/ocultar campos según la opción, MUST NOT validar formato ni ejecutar búsqueda real ni cargar catálogo. El CTA no tiene efecto de negocio (TKT-061).
4. **Given** `/descargas`, **When** se muestra la pantalla, **Then** aparece la maqueta visual **sin** stepper, breadcrumb “Solicitudes › Descarga de certificados”, el texto de 60 días calendario y los campos en estado por defecto. MUST NOT consultar historial real ni descargar PDFs; el CTA no tiene efecto de negocio (TKT-066).
5. **Given** cada una de las rutas stub restantes (`/carrito`, `/liquidacion`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres`), **When** el visitante navega a ella, **Then** el shell permanece y el encabezado de página muestra el título institucional correcto aunque el cuerpo sea placeholder.
6. **Given** el copy de botones y rótulos del canal, **When** se muestran en stubs y bloques compartidos, **Then** se preservan los textos del legado (“Servicio Virtual”, “Certificados Electrónicos”, “Buscar Inscritos”, “Atrás”, “Confirmar”, “Continuar”) sin sustituirlos por sinónimos de producto.

---

### User Story 3 - Construir pantallas posteriores solo con bloques compartidos (Priority: P1)

Como desarrollador del equipo que implementará TKT-061…066, quiero un conjunto de bloques visuales y de interacción reutilizables (encabezado de página, stepper, selector, lista de resultados, error, carga, notificaciones; el indicador de carrito se entrega en US5), para no inventar UI ni estructura en cada feature.

**Why this priority**: Es el objetivo de negocio del ticket hacia el equipo: el andamiaje visual debe estar listo para que las features no diverjan. Sin estos bloques, cada módulo reintroduciría Bootstrap, Material o estilos ad hoc.

**Independent Test**: Instanciar cada bloque compartido de forma aislada (pruebas de componente) y componer una pantalla de feature stub usando solo esos bloques + tokens de marca. Verificar clases/patrones CCB (breadcrumb con flecha, “Atrás”, `.rotulo`, `.info-descripcion`, stepper propio, selector corporativo, lista desktop/mobile, alertas `.alert-*-bg`, barra de carga institucional). `CarritoIndicator` se verifica en US5.

**Acceptance Scenarios**:

1. **Given** `CcbPageHeader` (o equivalente), **When** se le pasan migas, título, contexto opcional (delta) y enlace de retorno, **Then** renderiza breadcrumb con separador de flecha SVG (último ítem activo sin enlace), control “Atrás” arriba (y el patrón permite repetirlo abajo), título `.rotulo` e instrucción `.info-descripcion`.
2. **Given** `CcbStepper`, **When** se muestra el flujo estándar, **Then** presenta pasos BUSQUEDA / CERTIFICADOS / PAGO con estados listo / actual / siguiente (sprite `#progress-*`), línea sólida verde en tramos completados y punteada en pendientes. MUST NOT usarse el stepper visual de una librería con tema propio.
3. **Given** `CcbSelect`, **When** se muestra un desplegable, **Then** usa el patrón `.dropdown-campo` (fondo `#f6f6f6`, borde corporativo, chevron en franja derecha) y placeholder “Seleccione”.
4. **Given** `CcbResultList`, **When** hay resultados en escritorio, **Then** muestra índice de cantidad, columnas y hover `#dfe4e9`; **When** el viewport es móvil, **Then** el encabezado de columnas se oculta y cada celda muestra su etiqueta.
5. **Given** un error de negocio o validación, **When** se muestra `ErrorMessage`, **Then** usa `.alert-error-bg` (sin toast técnico ni tema Aura).
6. **Given** una operación en curso a nivel de aplicación, **When** se muestra `LoadingSpinner`, **Then** es una barra superior fija con el azul institucional CCB; MUST NOT ser un spinner Material ni el color `#29d` del legado.
7. **Given** `NotificationService`, **When** se emite un aviso informativo, de error, advertencia o éxito, **Then** el toast usa `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg` respectivamente.
8. **Given** cualquier componente de feature, **When** aplica color, **Then** lo hace solo mediante tokens `--ccb-*`; MUST NOT hardcodear hex en componentes de feature.

---

### User Story 4 - Sesión, correlación y errores listos para el canal transaccional (Priority: P2)

Como desarrollador, quiero mecanismos transversales de guarda de sesión, adjunto de credencial a las peticiones, correlación y tratamiento de errores HTTP, para que las features posteriores no reinventen autenticación ni mensajes de fallo.

**Why this priority**: El portal es el canal transaccional autenticado hacia los APIs (JWT Cognito en las llamadas). Sin guarda, interceptor y errores amigables, TKT-061…066 duplicarían contratos de seguridad. El login de afiliado (MAUC) y el OAuth de depósitos quedan fuera de este ticket.

**Independent Test**: Ejecutar las especificaciones de guarda, interceptor de credencial, interceptor de correlación e interceptor de error (ciclo prueba-primero). Simular ausencia/presencia de un valor no nulo y no vacío tras trim en `sessionStorage` (inyectado; sin Cognito), respuestas 401 y 503, y verificar que no se usa `localStorage` para tokens.

**Acceptance Scenarios**:

1. **Given** una ruta protegida por la guarda de autenticación y ningún token en `sessionStorage`, **When** se evalúa el acceso, **Then** `canActivate()` no permite la ruta y navega al destino de login stub.
2. **Given** una ruta protegida y un valor no nulo y no vacío tras trim en `sessionStorage` (token presente; las pruebas lo inyectan), **When** se evalúa el acceso, **Then** la guarda permite continuar. MUST NOT invocarse Cognito ni validarse firma/expiración JWT en esta feature.
3. **Given** una petición HTTP sin token en `sessionStorage`, **When** sale hacia el API, **Then** no se agrega encabezado `Authorization`.
4. **Given** una petición HTTP con token en `sessionStorage`, **When** sale hacia el API, **Then** se agrega `Authorization: Bearer {token}`.
5. **Given** cualquier petición HTTP del portal, **When** sale hacia el API, **Then** propaga el mismo identificador de correlación (`X-Correlation-Id`) generado al arrancar la SPA; MUST NOT generarse un id distinto por cada petición. Al recargar la página, se genera uno nuevo.
6. **Given** una respuesta HTTP 401, **When** el interceptor de error la procesa, **Then** redirige al destino de login stub.
7. **Given** una respuesta HTTP 503, **When** el interceptor de error la procesa, **Then** muestra un toast con `.alert-error-bg` y el mensaje “El servicio no está disponible en este momento. Intente más tarde.” (sin revelar detalle técnico interno ni usar tema Aura).
8. **Given** tokens de sesión, **When** se persisten en el navegador, **Then** viven en `sessionStorage` y MUST NOT escribirse en `localStorage`.
9. **Given** cualquier stub de feature (`/inicio`, `/buscar-inscritos`, `/descargas`, `/carrito`, `/liquidacion`, `/afiliados`, `/depositos`, `/especiales`, `/costumbres`), **When** el visitante navega sin valor en `sessionStorage`, **Then** ve el esqueleto y el título; la guarda MUST NOT estar cableada a esas rutas en esta feature. El login MAUC y el OAuth de depósitos MUST NOT implementarse. MUST existir la ruta stub `/login` como destino de la guarda (en pruebas) y del interceptor 401.

---

### User Story 5 - Carrito base con tope de 100 unidades (Priority: P2)

Como solicitante (y como desarrollador que cableará TKT-062), quiero un almacén de carrito que ya rechace superar 100 unidades y actualice total y lista al agregar o quitar, para respetar la regla de negocio desde el andamiaje y no reabrir el diseño de estado en cada pantalla.

**Why this priority**: El tope de 100 unidades por transacción es invariante de dominio. Dejar el store base evita que TKT-062 rediseñe el estado; actualizar cantidad/subtotal completo permanece en TKT-062.

**Independent Test**: Pruebas del store: agregar ítem actualiza `unidades` (y `total` solo si el ítem trae `valor`; si no, `total` puede ser 0); quitar ítem actualiza la lista; intentar agregar cuando el resultado sería ≥ 101 unidades deja el estado rechazado y no incorpora el excedente.

**Acceptance Scenarios**:

1. **Given** un carrito vacío, **When** se agrega un ítem, **Then** se actualizan las `unidades` (recuento visible, incl. `CarritoIndicator`); `total` se actualiza solo si el ítem trae `valor` (si se omite, `total` puede ser 0).
2. **Given** un carrito con uno o más ítems, **When** se quita un ítem, **Then** desaparece de la lista y el recuento/`unidades` se actualizan (`total` según `valor`).
3. **Given** un carrito que ya tiene 100 unidades (o cuyo alta dejaría 101 o más), **When** se intenta agregar, **Then** la operación se rechaza, el carrito no supera 100 unidades y el store expone `rechazadoPorTope`. MUST NOT exigirse toast ni copy de tope en TKT-060 (TKT-062).
4. **Given** el store de carrito, **When** el usuario navega entre rutas stub **sin recargar** la página, **Then** el estado del carrito se conserva (memoria de aplicación). **When** recarga el documento, **Then** el carrito queda vacío. MUST NOT persistirse en `sessionStorage` ni `localStorage` en esta feature.
5. **Given** esta feature, **When** se revisa el alcance del carrito, **Then** MUST NOT incluirse el recálculo completo de cantidad/subtotal por línea, datos del solicitante, liquidación ni pasarela (TKT-062).
6. **Given** `CarritoIndicator` (shell, todas las rutas), **When** hay ítems en el carrito, **Then** muestra recuento y acceso al detalle con el lenguaje del legado (TOTAL / ver detalle); MUST NOT ser un botón flotante ni un badge Material. La barra TOTAL / ver detalle MUST usar `--ccb-azul-institucional` (MUST NOT `#337ab7`).

---

### User Story 6 - Andamiaje de features, calidad y no funcionales (Priority: P3)

Como equipo de desarrollo, quiero la SPA organizada en features de carga diferida, cliente HTTP solo en servicios, estado con Signals, proxy de desarrollo hacia `/api/**`, pruebas primero y una compilación de producción limpia, para que TKT-061…066 se inserten en una estructura ya gobernada.

**Why this priority**: Habilita el trabajo paralelo de las features de negocio sin rehacer arquitectura. No aporta valor de marca al ciudadano por sí solo, pero es el contrato interno de TKT-060.

**Independent Test**: Compilar en configuración de producción sin errores ni warnings; navegar a cada feature y verificar que su código se carga solo entonces; ejecutar la batería de specs de bloques y transversales escritos antes del código productivo; revisar shell y bloques compartidos con criterios WCAG 2.1 AA y en Chrome, Edge, Firefox y Safari.

**Acceptance Scenarios**:

1. **Given** las features `inicio`, `busqueda`, `carrito`, `liquidacion`, `afiliados`, `depositos`, `especiales`, `costumbres` y `descargas`, **When** el usuario navega a la ruta de una de ellas, **Then** esa feature se carga en ese momento y no como parte del paquete inicial de las demás.
2. **Given** componentes de pantalla, **When** se inspecciona el acceso HTTP, **Then** las llamadas salen solo desde servicios; MUST NOT haber cliente HTTP en componentes.
3. **Given** estado de aplicación (carrito y análogos), **When** se implementa, **Then** usa el mecanismo de señales del stack acordado; MUST NOT usarse sujetos reactivos ni emisores de eventos de componente para estado compartido.
4. **Given** el entorno de desarrollo, **When** el portal llama a rutas de API bajo `/api/**`, **Then** el proxy de desarrollo reenvía esas peticiones al backend configurado.
5. **Given** un bloque o servicio transversal nuevo, **When** se construye, **Then** existe primero su especificación automatizada que falla, luego el código mínimo que la hace pasar (TDD).
6. **Given** la configuración de producción, **When** se ejecuta la compilación de producción, **Then** termina sin errores ni warnings.
7. **Given** shell y bloques compartidos, **When** se evalúan contraste, foco, teclado y lector de pantalla, **Then** cumplen WCAG 2.1 nivel AA (RNF-33).
8. **Given** viewports de los navegadores Chrome, Edge, Firefox y Safari, **When** se recorre shell y stubs principales, **Then** la experiencia es usable y responsive (RNF-31).
9. **Given** el tema de componentes de librería, **When** se configura, **Then** la librería de UI opera en modo sin tema visual propio (sin presets Aura/Lara/Nora/Material) y la capa de utilidades de estilo mapea su tema a tokens `--ccb-*`, sin paleta default ni pastillas/sombras ajenas a CCB.

---

### Edge Cases

- ¿Qué ocurre si TradeGothicLTPro no está disponible o la licencia web no cubre `certificados.ccb.org.co`? → Se mantiene el fallback Helvetica/Arial ya definido en los tokens; no se cargan Google Fonts ni Inter/Roboto como principal.
- ¿Qué ocurre en viewport estrecho? → El shell conserva logo y menú; el texto “Servicio Virtual” puede ocultarse; hub, búsqueda y descargas permanecen usables; en listas, las etiquetas de celda son visibles; el stepper reduce padding de ítems.
- ¿Qué ocurre si el usuario abre el menú y pulsa Escape o el overlay? → El menú se cierra; el foco vuelve a un control perceptible (botón MENÚ).
- ¿Qué ocurre si la clave de sesión existe pero el valor está vacío o solo tiene espacios? → Se trata como ausencia de token (tras trim): la guarda redirige al login stub y el interceptor no envía `Authorization`.
- ¿Qué ocurre si se intenta persistir el token en `localStorage`? → Queda prohibido; las pruebas verifican exclusivamente `sessionStorage`.
- ¿Qué ocurre si no hay token y una ruta ciudadana estándar se visita? → Se muestra el esqueleto; no se exige login de afiliado ni de depósitos.
- ¿Qué ocurre si no hay token y se visita un stub de feature (incl. afiliados/depósitos)? → Se muestra el esqueleto; la guarda no está cableada a esas rutas en esta feature.
- ¿Qué ocurre si una prueba invoca la guarda sin token? → Navegación a `/login` stub, sin implementar MAUC ni OAuth de depósitos.
- ¿Qué ocurre en una petición sin token? → No se envía `Authorization`; sí se envía el correlation ID de la sesión de página.
- ¿Qué ocurre si el usuario recarga la página? → Se genera un correlation ID nuevo; el anterior no se reutiliza.
- ¿Qué ocurre con HTTP 401? → Redirect al login stub. HTTP 503 → toast `.alert-error-bg` con “El servicio no está disponible en este momento. Intente más tarde.”, sin stack trace.
- ¿Qué ocurre al agregar la unidad 101? → Rechazo; el carrito permanece en 100.
- ¿Qué ocurre si el usuario recarga la página con ítems en el carrito? → El carrito se vacía (solo memoria de la SPA; no hay persistencia en esta feature).
- ¿Qué ocurre si una feature posterior necesita un estilo nuevo? → Se extiende el tema CCB (`_components` / `_stepper` / `_result-list` / `_nav-hub`) con `var(--ccb-*)`; no se inventa paleta en el componente.
- ¿Qué ocurre con el placeholder de Angular aún presente en el scaffold? → MUST eliminarse por completo en esta feature (plantilla, estilos, título, idioma, favicon).
- ¿Qué ocurre si se copia `bootstrap.css` o se introduce Angular Material? → Fuera de política; no entra en el bundle ni en dependencias de UI.
- ¿Qué ocurre si el usuario cambia la opción de búsqueda o pulsa “Buscar Inscritos” en TKT-060? → La maqueta permanece en estado por defecto; no se muestran/ocultan campos, no hay validación inline ni llamada al API (TKT-061).
- ¿El heading del carrito usa el azul Bootstrap del legado (`.panel-primary`)? → No; usa `--ccb-azul-institucional`.
- ¿La barra de carga usa el `#29d` del legado? → No; usa `--ccb-azul-institucional`.

## Requirements *(mandatory)*

### Functional Requirements

**Shell, marca y locale**

- **FR-001**: El portal MUST presentar el shell del Servicio Virtual CCB en todas las rutas: logo CCB, “Servicio Virtual”, barra `--ccb-azul-institucional` (`#033864`) con “Certificados Electrónicos” y menú off-canvas (`--ccb-menu-fondo` / `#202221`, máximo 390 px, derecha; Escape cierra; overlay z-index 98 / panel 99).
- **FR-002**: El menú MUST incluir: Inicio (`/inicio`), Solicitud de certificados (`/buscar-inscritos`), Descarga de certificados (`/descargas`), Verificación de certificados (URL del portal de verificación **por ambiente**), Preguntas frecuentes (enlace institucional CCB), submenú Términos y condiciones / Protección de datos / Contáctenos, y pie “Cámara de Comercio de Bogotá / Todos los derechos reservados”.
- **FR-003**: El documento MUST usar `lang="es-CO"`, título `CCB Certificados` y favicon CCB. El locale MUST ser `es-CO` (fechas `dd/MM/yyyy`, moneda `$` sin decimales).
- **FR-004**: El portal MUST eliminar todo rastro del placeholder de arranque de Angular (Inter, pills, degradado púrpura, título “PortalCertificados”, `lang="en"`, favicon de Angular).
- **FR-005**: La UI MUST conservar la imagen corporativa definida en `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` y MUST cumplir el checklist visual §12 de esa guía. MUST partir de la base ya materializada en el Portal de Verificación (activos de marca y tema `--ccb-*`), copiándola y **extendiéndola** (stepper, lista de resultados, hub de inicio, mapeo unstyled de componentes), sin reinventar tokens ni shell.
- **FR-006**: El tema transaccional MUST incorporar los tokens `--ccb-input-bg`, `--ccb-input-borde` y `--ccb-lista-hover` además de los ya existentes en verificación.
- **FR-007**: Colores en componentes de feature MUST resolverse solo vía tokens `--ccb-*`. MUST NOT hardcodearse hex en esos componentes.
- **FR-008**: El copy institucional MUST preservarse: “Servicio Virtual”, “Certificados Electrónicos”, “Buscar Inscritos”, “Atrás”, “Confirmar”, “Continuar” (y CTAs del legado listados en la guía §10). MUST NOT “modernizarse” por sinónimos de producto.
- **FR-009**: El portal MUST NOT copiar `bootstrap.css` al bundle, MUST NOT usar Angular Material, MUST NOT introducir dark mode, y MUST NOT extraer en este ticket un paquete npm compartido de marca (duplicar activos/tema entre portales es aceptable).
- **FR-010**: `@spartan-ng/brain` MUST usarse solo en modo headless (sin `@spartan-ng/helm` ni presets shadcn/Aura/Lara/Nora/Material). Tailwind MUST mapear `@theme` a `--ccb-*`. El stepper visual de kit MUST NOT usarse; se usa el stepper CCB.

**Rutas y esqueletos**

- **FR-011**: Las features MUST ser de carga diferida: `inicio`, `busqueda`, `carrito`, `liquidacion`, `afiliados`, `depositos`, `especiales`, `costumbres`, `descargas`. Cada una MUST cargarse solo al navegar a su ruta.
- **FR-012**: Las rutas MUST alinearse al legado: `''` → `/inicio`; `/buscar-inscritos`; `/descargas`; `/carrito`; `/liquidacion`; `/afiliados`; `/depositos`; `/especiales`; `/costumbres`. MUST existir además `/login` como stub de destino (guarda en pruebas y 401), sin formulario MAUC ni OAuth de depósitos. Los hijos de afiliados/depósitos/especiales/costumbres se añaden en TKT-063…065.
- **FR-013**: Cada ruta stub MUST renderizar el encabezado de página corporativo (`CcbPageHeader` o equivalente) con el título correcto aunque el cuerpo sea placeholder.
- **FR-014**: `/inicio` MUST mostrar el hub `.item-nav-ser` (destinos aún sin negocio).
- **FR-015**: `/buscar-inscritos` MUST mostrar una maqueta visual estática en estado por defecto (stepper paso 1 BUSQUEDA / CERTIFICADOS / PAGO; campos como criterio Matrícula; CTA “Buscar Inscritos” sin efecto de negocio). MUST NOT mostrar/ocultar campos, validar formato ni invocar búsqueda (TKT-061).
- **FR-016**: `/descargas` MUST mostrar una maqueta visual estática sin stepper, con el texto de 60 días calendario y campos en estado por defecto, sin historial ni PDF reales ni efecto de negocio en el CTA (TKT-066).

**Bloques y servicios compartidos**

- **FR-017**: MUST existir `CcbPageHeader` con breadcrumb (flecha SVG), Atrás, `.rotulo` y `.info-descripcion`.
- **FR-018**: MUST existir `CcbStepper` con `.progress-info`, pasos BUSQUEDA / CERTIFICADOS / PAGO y estados ready/current/next (sprite `#progress-*`).
- **FR-019**: MUST existir `CcbSelect` con `.dropdown-campo` (fondo `#f6f6f6`, chevron).
- **FR-020**: MUST existir `CcbResultList` con lista desktop + mobile (etiquetas visibles solo en mobile; hover `#dfe4e9`).
- **FR-021**: MUST existir `ErrorMessage` (`.alert-error-bg`) y `LoadingSpinner` (barra superior fija con `--ccb-azul-institucional`).
- **FR-022**: MUST existir `NotificationService` con toasts `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg`.
- **FR-023**: MUST existir `CarritoIndicator` con recuento y acceso al detalle, lenguaje del legado (no FAB ni badge Material).
- **FR-024**: La barra/heading de `CarritoIndicator` (TOTAL / ver detalle) MUST usar `--ccb-azul-institucional` (MUST NOT reintroducir `#337ab7`). El panel de líneas/subtotales del carrito queda en TKT-062 y MUST reutilizar el mismo token si añade heading.

**Estado, HTTP y sesión**

- **FR-025**: El estado compartido MUST usarse con Angular Signals. MUST NOT usarse `BehaviorSubject` ni `EventEmitter` para estado.
- **FR-026**: MUST existir `CarritoStore` con Signals: agregar ítem actualiza `unidades` (y `total` solo si el ítem trae `valor`; si se omite, `total` puede ser 0); quitar ítem actualiza lista; intentar ≥ 101 unidades rechaza (tope 100 unidades por transacción). El store MUST conservarse en memoria al navegar entre rutas y MUST vaciarse al recargar la página. MUST NOT persistirse en `sessionStorage` ni `localStorage` en esta feature (TKT-062 MAY añadir persistencia). Actualizar cantidad/subtotal completo MUST quedar fuera (TKT-062).
- **FR-027**: El cliente HTTP MUST usarse solo en servicios, nunca en componentes.
- **FR-028**: El entorno de desarrollo MUST proxyar `/api/**` hacia el backend configurado.
- **FR-029**: MUST existir guarda de autenticación cubierta por pruebas: sin token (ausente, vacío o solo whitespace) en `sessionStorage` → `canActivate()` retorna navegación a `/login`; con valor no vacío tras trim → permite. En esta feature, “token válido” MUST significar **presencia de un valor no nulo y no vacío tras trim** inyectable en pruebas. MUST NOT llamarse a Cognito ni validarse firma o expiración JWT. MUST NOT cablearse la guarda a los stubs de feature (incl. `/afiliados/**` y `/depositos/**`); TKT-063/064 la aplicarán a las rutas de negocio que correspondan.
- **FR-030**: MUST existir interceptor de autenticación: sin token no agrega header; con token agrega `Authorization: Bearer {token}`.
- **FR-031**: MUST existir interceptor de correlación que envíe `X-Correlation-Id` en cada request. El valor MUST ser un UUID generado una vez al arrancar la SPA y reutilizado en todas las peticiones hasta recargar el documento. MUST NOT generarse un id nuevo por cada petición.
- **FR-032**: MUST existir interceptor de error: 401 → redirect a login stub; 503 → toast `.alert-error-bg` con el mensaje “El servicio no está disponible en este momento. Intente más tarde.”
- **FR-033**: Los tokens de sesión MUST vivir en `sessionStorage` (nunca `localStorage`). Login MAUC de afiliados y OAuth de depósitos MUST NOT implementarse (TKT-063 / TKT-064).
- **FR-034**: Todos los stubs de feature de FR-012 MUST permanecer accesibles sin token. `/login` MUST mostrar un encabezado de página institucional (stub) sin implementar el flujo de autenticación.

**Calidad, accesibilidad y restricciones**

- **FR-035**: El desarrollo de bloques, store e interceptores/guarda MUST seguir TDD (especificación automatizada que falla antes del código productivo).
- **FR-036**: La compilación de producción MUST completar sin errores ni warnings.
- **FR-037**: Shell y bloques compartidos MUST cumplir WCAG 2.1 nivel AA (RNF-33): contraste, foco, teclado y lector de pantalla.
- **FR-038**: El portal MUST ser responsive y compatible con Chrome, Edge, Firefox y Safari (RNF-31).
- **FR-039**: El SPA MUST NOT definir ni relajar política CORS. Origen de despliegue previsto: `https://certificados.ccb.org.co`. La política CORS (orígenes `https://*.ccb.org.co` en prod; localhost solo en no-prod) MUST permanecer en los microservicios (constitución VI).
- **FR-040**: Antes de producción, MUST confirmarse con CCB que la licencia web de TradeGothicLTPro cubre `certificados.ccb.org.co` además de `verificacion.ccb.org.co`; si no aplica, MUST mantenerse el fallback Helvetica/Arial de los tokens.

### Key Entities

- **Shell corporativo Servicio Virtual CCB**: Encabezado (logo + “Servicio Virtual” + MENÚ), rótulo “Certificados Electrónicos”, menú off-canvas y pie legal presentes en todas las rutas.
- **Tema de marca (`--ccb-*`)**: Tokens de color, tipografía TradeGothicLTPro (o fallback), radios y contenedor; fuente de verdad visual compartida con verificación y extendida para el canal transaccional.
- **Ruta de feature (stub)**: Destino alineado al legado que muestra encabezado/título correctos y, en inicio/búsqueda/descargas, el esqueleto visual; sin lógica de negocio de TKT-061…066.
- **Sesión de acceso**: Valor no nulo y no vacío tras trim en `sessionStorage` usado por guarda e interceptor. En esta feature no se obtiene ni valida contra Cognito; no es login MAUC ni OAuth de depósitos.
- **Identificador de correlación**: UUID generado al arrancar la SPA, enviado en `X-Correlation-Id` en cada petición y renovado al recargar; permite seguir el recorrido del ciudadano en observabilidad.
- **Carrito (base)**: Colección de ítems con recuento/total y tope de 100 unidades; estado en memoria de la SPA que sobrevive la navegación entre rutas y se pierde al recargar.
- **Notificación**: Aviso transitorio al usuario (info / error / advertencia / éxito) con el lenguaje visual de alertas CCB.
- **Bloque compartido**: Pieza de UI reutilizable (`CcbPageHeader`, `CcbStepper`, `CcbSelect`, `CcbResultList`, `ErrorMessage`, `LoadingSpinner`, `CarritoIndicator`) que las features posteriores MUST reutilizar.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El checklist visual §12 de la guía de imagen corporativa del portal de certificados se cumple al 100 % (shell, bloques compartidos, stack de tema y stubs `/inicio`, `/buscar-inscritos`, `/descargas`).
- **SC-002**: El 100 % de revisores de aceptación reconocen el primer viewport como Servicio Virtual CCB y el 0 % encuentra rastro del placeholder de arranque (Inter, pills, degradado púrpura, título de producto, idioma inglés, favicon ajeno).
- **SC-003**: El 100 % de las rutas declaradas en FR-012 son alcanzables y muestran el título institucional correcto; `/inicio` muestra el hub; `/buscar-inscritos` muestra la maqueta estática (stepper paso 1, estado Matrícula, CTA sin efecto); `/descargas` muestra la maqueta sin stepper y el texto de 60 días.
- **SC-004**: Un desarrollador puede componer una pantalla stub nueva usando solo bloques compartidos y tokens de marca, sin introducir una paleta ni un layout paralelos, verificado en revisión de aceptación del andamiaje.
- **SC-005**: En el 100 % de las pruebas del carrito base: agregar actualiza `unidades`; `total` = suma de `valor` (0 si se omite); quitar actualiza la lista; un intento que dejaría 101 o más unidades se rechaza y el carrito no supera 100; tras recargar, el carrito está vacío.
- **SC-006**: En el 100 % de las pruebas de guarda: sin valor en sesión (ausente, vacío o solo whitespace), la ruta protegida no se activa y hay navegación a login; con valor no nulo y no vacío tras trim inyectado en `sessionStorage`, se permite el acceso. El 0 % de esas pruebas llama a Cognito.
- **SC-007**: El 100 % de las peticiones de prueba sin sesión salen sin credencial de acceso; el 100 % con sesión llevan la credencial; el 100 % de las peticiones de una misma carga de página comparten el mismo identificador de correlación; tras recargar, el id es distinto.
- **SC-008**: El 100 % de las respuestas 401 de prueba redirigen a login; el 100 % de las 503 de prueba muestran el mensaje “El servicio no está disponible en este momento. Intente más tarde.” con `.alert-error-bg` (no un volcado técnico).
- **SC-009**: La compilación de producción termina sin errores ni warnings.
- **SC-010**: Cada feature de FR-011 se carga solo al navegar a su ruta (verificado en el 100 % de las features listadas).
- **SC-011**: Shell y bloques compartidos cumplen WCAG 2.1 nivel AA en evaluación de accesibilidad (RNF-33), sin fallos bloqueantes de contraste, foco o etiquetado.
- **SC-012**: Shell y stubs principales son usables en Chrome, Edge, Firefox y Safari, en escritorio y viewport estrecho (RNF-31).
- **SC-013**: Fechas y montos de prueba se muestran en locale `es-CO` (`dd/MM/yyyy`, `$` sin decimales) en el 100 % de los casos cubiertos por el andamiaje.

## Assumptions

- TKT-001 (andamiaje del monorepo) ya está implementado; el scaffold `frontend/portal-certificados` existe y esta feature lo sustituye/completa (no se parte de `ng new` en vacío).
- El Portal de Verificación (TKT-067 / `specs/007-portal-verificacion`) ya materializó shell, tokens `--ccb-*`, fuentes TradeGothicLTPro y activos en `public/assets/brand/`. Esta feature copia y extiende esa base; no extrae aún un paquete npm de marca.
- La guía `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` y el ADR-0001 son de cumplimiento obligatorio. Referencias vivas: sitio actual en `linea.ccb.org.co/CertificadosElectronicosR` (`#/inicio`, `#/buscar-inscritos`, `#/descargas`). Fuente de código legado: `CERTIFICADOS_ELECTRONICOS_NET/CCB.Certificados.Presentacion`.
- Autenticación de **endpoints** del API (futuro): JWT AWS Cognito (Resource Server, M2M). En TKT-060 el portal solo adjunta el valor de `sessionStorage` cuando es no vacío; las pruebas lo inyectan. MUST NOT obtenerse el token M2M ni validarse JWT contra Cognito en esta feature. **No** hay pantalla de login de usuario Cognito.
- MAUC SSO es solo el login de afiliado (identidad de negocio) y **no** se implementa aquí (TKT-063). OAuth propio de depósitos **no** se implementa aquí (TKT-064). Existe `/login` **stub** como destino de la guarda (pruebas) y del 401.
- En TKT-060 la guarda no se cablea a rutas de la aplicación; todos los stubs de feature son públicos para validar shell y títulos. TKT-063/064 cablearán la guarda a las rutas de afiliados y depósitos.
- El `CarritoStore` es de ámbito de aplicación en memoria (sobrevive la navegación entre rutas; se vacía al recargar). En TKT-060 usa signals nativos (`providedIn: 'root'`), no `@ngrx/signals` (Constitución I: dependencia nueva exige ADR). TKT-062 MAY adoptar SignalStore con ADR. Recálculo de cantidad/subtotal por línea, persistencia del carrito, formulario de solicitante, liquidación y pasarela son TKT-062.
- CORS: responsabilidad de los microservicios (constitución VI). El portal se despliega en `certificados.ccb.org.co` y no configura CORS. Localhost solo en perfiles no-prod de los APIs.
- La licencia web de TradeGothicLTPro debe confirmarse con CCB antes de producción para el nuevo dominio; el fallback tipográfico ya está definido.
- Las maquetas `/buscar-inscritos` y `/descargas` son estáticas (estado por defecto). Visibilidad condicional de campos, validación inline, búsqueda real, historial y PDF son TKT-061 y TKT-066.
- TDD es obligatorio (constitución VIII): spec Angular antes del componente/servicio.
- Componentes standalone, enrutamiento y estilos SCSS son el modo de construcción de la SPA (stack fijo de la constitución / ADR-0001).

### Fuera de alcance (tickets posteriores — no formar parte de esta feature)

- TKT-061: búsqueda real de inscritos, catálogo y selección, visibilidad condicional de campos y validación inline (HU-01, HU-02).
- TKT-062: carrito completo, datos del solicitante, liquidación y pasarela (HU-03, HU-10, HU-11).
- TKT-063: flujo MAUC SSO de afiliados (HU-03A, HU-04, HU-05).
- TKT-064: login y carrito de depósitos financieros (HU-07A, HU-07, HU-07B).
- TKT-065: especiales, Kardex y costumbres (HU-06, HU-08).
- TKT-066: historial y descarga real de PDFs (HU-12, HU-13).
- TKT-067: Portal de Verificación (ya implementado).
- Copiar `bootstrap.css` al bundle; Angular Material; “mejorar” el diseño; extraer paquete npm compartido de marca.
