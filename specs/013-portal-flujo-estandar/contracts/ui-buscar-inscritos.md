# Contract: UI — `/buscar-inscritos`

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Pantalla transaccional que **completa** el esqueleto de [ui-routes-stubs.md](../../009-portal-certificados/contracts/ui-routes-stubs.md) § maqueta `/buscar-inscritos`. Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.2, §7 y checklist §12. Bloques: [ui-shared-blocks.md](../../009-portal-certificados/contracts/ui-shared-blocks.md).

Ruta: **`/buscar-inscritos`** (lazy `BusquedaComponent`). MUST NOT otra dirección.

## Shell de página

| Elemento | Contrato |
|---|---|
| `CcbStepper` | `pasoActual=1` (BUSQUEDA actual; CERTIFICADOS y PAGO pendientes) |
| `CcbPageHeader` | Reutilizar. Crumbs: Solicitudes (`/inicio`) › Búsqueda de empresa (activo). Título `h3.rotulo` “Búsqueda empresa”. Atrás → `/inicio` |
| Info | Instrucción institucional ya usada en la maqueta (“Por favor, diligencia…”) |
| Copy CTA | Exactamente “Buscar Inscritos” |

MUST NOT reinventar shell, stepper ni header.

## Formulario

Orden de controles. Labels **encima**. Formulario reactivo.

| # | Campo | Control | Visibilidad / contrato |
|---|---|---|---|
| 1 | Opciones de Búsqueda | `CcbSelect` | Siempre. Placeholder “Seleccione”. Opciones = `opcionesBusqueda`. MUST NOT lista hardcodeada. MUST NOT `opcionesBusquedaEspecial` |
| 2 | Tipos de Identificación | `CcbSelect` | Solo si opción `id === "2"`. Placeholder “Seleccione”. Opciones = `tiposDocumento` |
| 3 | Filtro / Número de Identificación | `input.form-control` | Siempre (si hay opción). El **label** cambia a Número / NIT cuando opción = Identificación y tipo = NIT |
| 4 | Dígito de Verificación | `input.form-control` | Solo tipo NIT (`tiposDocumento` id `"2"`). Obligatorio `^[0-9]$`. Placeholder legado “Digíte el digito de verificación”. MUST NOT checksum |
| — | `.mensajeNit` | `p` bold | Solo tipo NIT. Texto exacto: «El criterio de búsqueda por tipo de identificación NIT aplica para consultar Personas Jurídicas.» |
| 5 | Buscar Inscritos | `button.btn` en `.center` | Disabled mientras `consultando`. type button/submit. MUST NOT disparar al escribir |

Validación **antes** de GET (CA-01.5 y FR-006): vacío/espacios; NIT con letras o > 15; matrícula no numérica; DV ausente/inválido → tooltip `.campo-validacion-tooltip` (o patrón de error de campo ya usado); **cero** HTTP.

Razón social / palabra clave: segundo click del CTA con el mismo valor se espacia ≥ 500 ms y no duplica in-flight.

## Resultados

Reutilizar `CcbResultList` (no tabla Bootstrap/Material).

| Viewport | Contrato |
|---|---|
| Índice | “Se encontraron N resultados…”. N = `totalElements` si el API lo envía; si no, tamaño de la página visible |
| Columnas | Nombre/razón social, organización jurídica (`tipoMatricula`), Nº proponente, estado de matrícula (Activa / Cancelada), estado de proponente |
| Filas | Enlace a ancho completo + chevron. `href` = `/carrito?matricula={matricula}` (`proponente` si aplica) |
| Hover/foco | `--ccb-lista-hover` |
| Móvil | Encabezado oculto; `.label` por celda |
| Vacío 200 | Exactamente CA-01.2: “No se encontraron inscritos con los criterios ingresados”. MUST NOT toast de fallo ni avanzar |
| Paginación | “Anterior” / “Siguiente” (`.btn`) bajo la lista. `size` 20. `page` 0-based. Anterior disabled en `page === 0`; Siguiente disabled si no hay `totalElements` y la página vino corta, o si `(page + 1) * size >= totalElements`. Cambio de página **sin** reingresar criterio. MUST NOT numerador de páginas |

## Carga y errores

| Caso | Bloque |
|---|---|
| Carga catálogo / búsqueda | `LoadingSpinner` |
| Catálogo fallido | `ErrorMessage`; desplegable vacío |
| 400 | Tooltip / `ErrorMessage` amigable; sin pila |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” |
| 401 / 503 | Interceptores existentes |

MUST NOT revelar stack, `correlationId` ni “REST Inscritos”.

## Accesibilidad (WCAG 2.1 AA)

Labels asociados, foco visible, contraste de `.btn` / lista / errores, teclado (select, CTA, filas-enlace, paginación), `aria-invalid` / tooltip en campo inválido.

## Fuera de esta pantalla

Catálogo de certificados, carrito, liquidación, `/descargas`, MAUC.
