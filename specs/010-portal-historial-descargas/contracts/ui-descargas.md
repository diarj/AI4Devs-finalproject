# Contract: UI — `/descargas` historial y descarga

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Pantalla transaccional que **completa** el esqueleto de [ui-routes-stubs.md](../../009-portal-certificados/contracts/ui-routes-stubs.md) § maqueta `/descargas`. Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.3 y checklist §12. Bloques: [ui-shared-blocks.md](../../009-portal-certificados/contracts/ui-shared-blocks.md). Distintivo: [ui-estado-badge.md](./ui-estado-badge.md).

Ruta: **`/descargas`** (lazy `DescargasComponent`). MUST NOT otra dirección. MUST NOT stepper.

## Shell de página

| Elemento | Contrato |
|---|---|
| `CcbPageHeader` | Reutilizar. Crumbs: Solicitudes (`/inicio`) › Descarga de certificados (activo, sin link) |
| Título | `h3.rotulo` “Descarga de certificados” |
| Info | Copy **exacto**: “Una vez se aprueba el pago cuenta con 60 días calendario para hacer la descarga y la verificación ilimitada del certificado.” |
| Atrás | Control existente hacia `/inicio`; el patrón TKT-060 permite repetirlo debajo del formulario |
| Stepper | MUST NOT |

## Formulario

Orden de controles. Labels **encima**. Requeridos con marca institucional (`<abbr title="Required">*</abbr>` o equivalente ya usado en el canal).

| Campo | Control | Contrato |
|---|---|---|
| Tipos de Identificación | `CcbSelect` (`.dropdown-campo`) | Placeholder “Seleccione”. Opciones = catálogo. MUST NOT texto libre ni lista hardcodeada |
| Número de Identificación | `input.form-control` | Placeholder legado ya en la maqueta (“Digíte el número de identificación”). Tooltip `.campo-validacion-tooltip` si vacío o charset inválido |
| Dígito de Verificación | `input.form-control` | Visible **solo** si tipo id `"2"`. Label encima. Obligatorio `0–9` un carácter. Placeholder alineado al legado de búsqueda (“Digíte el digito de verificación”). MUST NOT checksum |
| Buscar | `button.btn` type submit | Disabled mientras `consultando`. Copy “Buscar” |

Validación **antes** de GET historial (CA-12.4): tipo ausente, número vacío/charset, DV inválido si NIT → tooltip de campo; cero llamadas.

Formulario reactivo (`ReactiveFormsModule`). Estado con signals.

## Resultados

Reutilizar `CcbResultList` extendido (no tabla Bootstrap/Material).

| Viewport | Contrato |
|---|---|
| Índice | “Se encontraron N resultados…” con **N = `totalElements`**, no el tamaño de página |
| Columnas | Exactamente **Solicitud** y **Estado** |
| Solicitud | Principal: número de orden (enlace) y fecha `dd/MM/yyyy` en líneas distintas; secundaria: tipo de certificado si viene informado. MUST NOT matrícula |
| Estado | Badge ([ui-estado-badge.md](./ui-estado-badge.md)) + CTA si aplica |
| Hover/foco | `--ccb-lista-hover` |
| Móvil | Encabezado oculto; `.label` por celda |
| Chevron / `href` | MUST NOT (la acción es Descargar, no navegar). `mostrarChevron=false` |
| Vacío 200 | Texto CA-12.2: “No se encontraron solicitudes para el documento ingresado en los últimos 60 días”. MUST NOT toast de fallo ni `ErrorMessage` de error técnico |
| Paginación | Controles “Anterior” y “Siguiente” (`.btn`) bajo la lista. Size 10. `page` 0-based. Anterior disabled en `page === 0`; Siguiente disabled si `(page + 1) * size >= totalElements`. Cambio de página **sin** reingresar documento ni pulsar Buscar. N no cambia. MUST NOT numerador de páginas |

MUST NOT: filtro de fechas, consulta por matrícula, descarga masiva, correo, visor PDF.

## CTA de descarga por fila

| Condición | UI |
|---|---|
| `disponibleParaDescarga` y `archivo` no vacío | Botón `.btn` “Descargar” |
| URL en memoria vigente | Mismo botón; reutiliza URL; no GET |
| URL en memoria vencida (`ahora >= expiraEn`) | Botón “Regenerar URL”; no llama almacenamiento para detectar vencimiento |
| No disponible / sin archivo / PAGADA en proceso | MUST NOT botón Descargar. Texto exactamente “Pagada — En proceso de generación” (CA-12.3) si aplica |
| 404 en esa fila | Aviso CA-13.2; el botón “Descargar” **permanece** (reintento) |
| 409 en esa fila | Sin botón usable + “El estado actual de la solicitud no permite generar la URL de descarga” |
| Click | MUST NOT `window.open`. `iniciarDescarga` con la URL temporal |

Agnóstico a PDF/ZIP/otro. MUST NOT previsualizar.

## Carga y errores de pantalla

| Caso | Bloque |
|---|---|
| Carga catálogo / historial / URL | `LoadingSpinner` (barra superior institucional) |
| Catálogo fallido | `ErrorMessage` (`.alert-error-bg`) |
| 400 historial | `ErrorMessage` amigable |
| 404 archivo | “El archivo no está disponible temporalmente” (`ErrorMessage` o aviso de fila). Sin id ni nombre de archivo. El botón “Descargar” permanece |
| 409 | “El estado actual de la solicitud no permite generar la URL de descarga”; sin botón usable en esa fila |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” |
| 401 / 503 | Interceptores existentes (no reimplementar) |

MUST NOT revelar stack, `correlationId`, puertos ni nombres internos de S3.

## Accesibilidad (WCAG 2.1 AA)

- Labels asociados; `aria-invalid` + `aria-describedby` en campos con tooltip.
- Foco visible; teclado en select, Buscar, Anterior/Siguiente, Descargar; Regenerar URL cuando el CTA está visible.
- Contraste de badges (tokens `--ccb-*`).
- Iconos decorativos `aria-hidden="true"`.

## Responsive y navegadores

Usable en Chrome, Edge, Firefox y Safari; escritorio y viewport estrecho (RNF-31).

## Copy que MUST preservarse

“Descarga de certificados”, “Buscar”, “Descargar”, “Atrás”, “Anterior”, “Siguiente”, texto de 60 días, “Regenerar URL”, mensaje CA-12.2, “Pagada — En proceso de generación”, mensaje CA-13.2, “El estado actual de la solicitud no permite generar la URL de descarga”, “Demasiadas solicitudes; reintente más tarde”. MUST NOT sinónimos de producto.
