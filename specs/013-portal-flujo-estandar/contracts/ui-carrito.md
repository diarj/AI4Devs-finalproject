# Contract: UI — `/carrito` (catálogo + carro de compras)

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Catálogo y carrito **conviven** en esta ruta (patrón del legado). Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.4, §7 y checklist §12. Bloques: [ui-shared-blocks.md](../../009-portal-certificados/contracts/ui-shared-blocks.md).

Ruta: **`/carrito`** (lazy `CarritoComponent`). Query opcional `matricula` (+ `proponente`). MUST NOT `/catalogo`.

## Shell de página

| Elemento | Contrato |
|---|---|
| `CcbStepper` | `pasoActual=2` (CERTIFICADOS actual; BUSQUEDA listo; PAGO pendiente) |
| `CcbPageHeader` | `delta` “Búsqueda empresa”; título “Carro de compras”; Atrás → `/buscar-inscritos` |
| Info | Texto de instrucción del legado (tope 100) en `.info-descripcion` |
| `CarritoIndicator` | Recuento = `CarritoStore.unidades` en rutas distintas de `/carrito` y `/descargas`. En `/carrito` el heading TOTAL es el bloque DETALLE |

## Resolución de inscrito (antes de pintar catálogo)

| Entrada | Contrato |
|---|---|
| Memoria con la misma `matricula` que la URL (o sin URL y con memoria) | Usar contexto; luego GET catálogo |
| URL `?matricula=` distinta o sin memoria | GET inscritos por matrícula (`page` 0) → guardar contexto → GET catálogo |
| URL `?matricula=` 200 vacío | CA-01.2; orientar a buscar; **cero** catálogo |
| Sin query y sin memoria | FR-047: orientar a buscar; **cero** HTTP de catálogo |
| Registro 503 | Toast interceptor; **cero** catálogo |

MUST NOT cargar el catálogo a ciegas.

## Catálogo

Instrucción (copy exacto): «Indique el tipo y número de certificados que requiere. La cantidad total que solicite en la misma transacción no podrá ser superior a 100.»

Rótulo centrado **RESULTADOS**. Tabla de dos columnas (solo tipos que envió el servicio):

| Elemento | Contrato |
|---|---|
| Encabezado | **Tipo de certificado** \| **Cantidad**. MUST NOT “Nombre o razón social” |
| Tipo | `nombre` + `Valor c/u $` sin decimales, locale `es-CO` |
| Cantidad | `+` / `-` (`.btn`) y el número de esa fila (tipo + matrícula actual; inicia en 0). Orden legado: `+` luego `-` luego el número |
| `+` | Alta o incremento: línea con `tipoCertificadoId`, nombre, `precioUnitario`, `matricula` (y `razonSocial` si hay) del inscrito **entonces** actual |
| `-` | Decrementa; en 0 quita la línea. Con cantidad 0 MUST NOT mutar |
| Descripción | MUST NOT pintarse |
| CTA “Agregar al carrito” | MUST NOT |

| Caso | UI |
|---|---|
| Lista vacía de negocio | CA-02.4: “No hay certificados disponibles para esta matrícula” + “Nueva Busqueda” → `/buscar-inscritos` (carrito intacto). MUST NOT RESULTADOS ni Confirmar/liquidar |
| 503 catálogo | Toast CA-02.3 / genérico. MUST NOT nombre de integración. MUST NOT continuar hasta recuperarse |
| Inscrito `esAfiliado` | Flujo estándar: precios de catálogo, **sin** badges gratuitos |

MUST NOT reaplicar RN-09/RN-10. Escritorio: dos columnas; móvil: cabecera oculta y etiqueta por celda. Hover/foco `#dfe4e9`.

## Carro de compras

| Elemento | Contrato |
|---|---|
| Cantidad | Se edita en la tabla de tipos (`+` / `-`). El número de fila es tipo + matrícula **actual** |
| Mixto | Permitido. Otras matrículas permanecen en el store y en el detalle; MUST NOT mezclarse en el número de la fila actual del catálogo |
| Tope | Intento 101 → “El máximo de certificados por transacción es 100”; carrito permanece en 100 **sin** perder selección |
| DETALLE | Visible solo si `unidades ≥ 1`, debajo de “Adicionar otros certificados”. Rótulo **DETALLE**. Franja `--ccb-azul-institucional` (texto blanco): **TOTAL: $X** (sin decimales, `es-CO`) + **Ver detalle** + badge con `unidades` + chevron. Nace colapsado. Clic en la franja expande/colapsa. MUST NOT duplicar `CarritoIndicator` del shell en esta ruta |
| Tabla de líneas | Encabezados **Tipo de certificado** \| **Cantidad** \| **Valor** \| (vacío). MUST NOT “Nombre o razón social”. Fila: `{nombre}({matricula})`, cantidad, subtotal `$`, **X** (quita la línea). Escritorio: cuatro columnas; móvil: cabecera oculta y etiqueta por celda |
| Recuento (otras rutas) | `CarritoIndicator` del shell en rutas distintas de `/carrito` y `/descargas` |
| Confirmar | `.btn` en `.center`. Disabled si `unidades === 0`. Si ≥ 1 → `/liquidacion` (memoria intacta) |
| Adicionar otros certificados | Visible si hay tipos en el catálogo (también con cantidades en 0). Navega a `/buscar-inscritos`. MUST NOT vaciar el carrito |

MUST NOT descuentos de afiliado. Recarga → carrito vacío (solo memoria).

## Carga y errores

| Caso | Bloque |
|---|---|
| Resolviendo inscrito / catálogo | `LoadingSpinner` |
| 400 | `ErrorMessage` amigable |
| 429 | `ErrorMessage` de rate limit |
| 401 / 503 | Interceptores existentes |

## Accesibilidad (WCAG 2.1 AA)

Labels de cantidad, botones `+` / `-` y **X** (eliminar línea) con nombre accesible, foco, teclado, `aria-expanded` en la franja DETALLE, contraste del heading TOTAL (blanco sobre azul institucional).

## Fuera de esta pantalla

Formulario de solicitante, pasarela, `/descargas`, MAUC.
