# Data Model — Portal Certificados (cliente, TKT-060)

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Modelo de **vista y estado en el SPA**. No hay tablas nuevas, DDL ni persistencia de negocio. Los APIs de `solicitudes` / `descargas` se consumen en TKT-061…066.

## Entities (client-side)

### Shell corporativo Servicio Virtual CCB

Presente en **todas** las rutas. No es una entidad mutable de negocio.

| Campo / pieza | Reglas |
|---|---|
| Logo | `logo-ccb.svg`; `alt` descriptivo (Cámara de Comercio de Bogotá) |
| Rótulo marca | Texto “Servicio Virtual” (visible en escritorio; puede ocultarse bajo umbral de la guía) |
| Barra de servicio | Fondo `--ccb-azul-institucional`; `<h1>` “Certificados Electrónicos” |
| Menú off-canvas | Fondo `--ccb-menu-fondo`, máx. 390 px, derecha, `z-index` 99 |
| Overlay | `z-index` 98; clic cierra el menú |
| Escape | Cierra el menú; foco vuelve al botón MENÚ |
| Pie legal | “Cámara de Comercio de Bogotá / Todos los derechos reservados” |
| Ítems | Ver [contracts/ui-shell.md](./contracts/ui-shell.md) |

### Tema de marca (`--ccb-*`)

Fuente de verdad: `src/styles/ccb/_tokens.scss` (copia de verificación **más** extensiones).

| Token nuevo (TKT-060) | Valor | Uso |
|---|---|---|
| `--ccb-input-bg` | `#f6f6f6` | Fondo input/select |
| `--ccb-input-borde` | `#7f7f7f` | Borde `.dropdown-campo` |
| `--ccb-lista-hover` | `#dfe4e9` | Hover filas de resultados |

MUST NOT hardcodear hex en componentes de feature. La barra/heading de `CarritoIndicator` (TOTAL / ver detalle) usa `--ccb-azul-institucional` (MUST NOT `#337ab7`). Barra de carga usa el mismo token (MUST NOT `#29d`).

### Sesión de acceso

| Campo | Tipo | Reglas |
|---|---|---|
| `clave` | constante | `ccb.certificados.accessToken` |
| `valor` | string \| null | Leído de `sessionStorage` |
| `presente` | boolean | `valor` no nulo y no vacío (tras trim) |

- MUST NOT escribir en `localStorage`.
- MUST NOT validar firma ni expiración JWT.
- MUST NOT obtener el token desde Cognito en esta feature.
- Las pruebas inyectan el valor en `sessionStorage`.
- Vacío, ausente o solo whitespace (tras trim) ≡ sin sesión (guarda → `/login`; interceptor sin `Authorization`).

### Identificador de correlación

| Campo | Tipo | Reglas |
|---|---|---|
| `valor` | UUID (string) | Generado **una vez** al arrancar la SPA |
| Header | `X-Correlation-Id` | Todas las peticiones HTTP del portal |

- MUST NOT generar un id distinto por petición.
- Al recargar el documento se genera uno nuevo (nuevo ciclo de DI).
- MUST NOT mostrarse en toasts ni copy de usuario.

### ItemCarrito

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | string | Identidad de línea en el store (opaco en TKT-060) |
| `descripcion` | string | Texto visible; puede ser stub |
| `cantidad` | number entero ≥ 1 | Unidades de esta línea |
| `valor` | number \| omitido | Opcional; recálculo de subtotal es TKT-062 |

### Carrito (base)

| Campo | Tipo | Reglas |
|---|---|---|
| `items` | `ItemCarrito[]` | Lista en memoria |
| `unidades` | computed | `sum(item.cantidad)` |
| `total` | computed | Suma de `valor` si existe; si no, puede ser 0 en TKT-060 |
| `rechazadoPorTope` | signal boolean / motivo | `true` tras un `agregar` que dejaría ≥ 101 unidades |

**Invariante**: `unidades ≤ 100` siempre. Un intento que dejaría 101+ **no** muta `items`.

**Ciclo de vida**

```text
vacío ──agregar──► con ítems ──quitar──► (vacío | con ítems)
              │
              └── si unidades+alta ≥ 101 ──► rechazo (items intactos)

navegación entre rutas (sin reload) ──► estado conservado
reload del documento ──► vacío (nuevo singleton)
```

MUST NOT persistirse en `sessionStorage` ni `localStorage` en esta feature.

### Notificación

| Campo | Tipo | Valores |
|---|---|---|
| `tipo` | enum | `info` \| `error` \| `advertencia` \| `exito` |
| `mensaje` | string | Copy amigable; sin detalle técnico |
| `claseCcb` | derivado | `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg` |

- 503 del interceptor → tipo `error`, mensaje “El servicio no está disponible en este momento. Intente más tarde.”.
- Tope 100: el store expone el rechazo; el copy de legado queda disponible para pantallas posteriores (MAY mostrarse vía notificación si un stub lo consume).

### Bloque compartido (catálogo de UI)

No son entidades de persistencia; son el contrato de reutilización para TKT-061…066.

| Bloque | Inputs principales | Salida visual |
|---|---|---|
| `CcbPageHeader` | crumbs, título, delta?, backLink? | breadcrumb flecha SVG, Atrás, `.rotulo`, `.info-descripcion` |
| `CcbStepper` | paso actual 1–3 (flujo estándar) | BUSQUEDA / CERTIFICADOS / PAGO; ready/current/next |
| `CcbSelect` | opciones, placeholder “Seleccione” | `.dropdown-campo` |
| `CcbResultList` | filas, columnas, índice N | desktop columnas; mobile labels por celda |
| `ErrorMessage` | mensaje | `.alert-error-bg` |
| `LoadingSpinner` | visible (signal) | barra superior fija institucional |
| `CarritoIndicator` | recuento/total del store | TOTAL / ver detalle; no FAB |

### Ruta de feature (stub)

| Campo | Tipo | Reglas |
|---|---|---|
| `path` | string | Alineado a [contracts/ui-routes-stubs.md](./contracts/ui-routes-stubs.md) |
| `titulo` | string | Título institucional en `CcbPageHeader` (excepto hub `/inicio`) |
| `lazy` | boolean | `true` — código de la feature no entra en el bundle inicial de las demás |
| `guarda` | — | MUST NOT estar cableada en TKT-060 |
| `cuerpo` | enum | `hub` \| `maqueta-busqueda` \| `maqueta-descargas` \| `placeholder` |

`/buscar-inscritos`: estado visual **fijo** criterio Matrícula; MUST NOT show/hide, validar ni HTTP.  
`/descargas`: sin stepper; texto 60 días; MUST NOT historial ni PDF.

## Validation rules (cliente)

| Regla | Origen |
|---|---|
| Tope 100 unidades por transacción | FR-026 / invariante de constitución |
| Token = presencia no vacía en `sessionStorage` | FR-029 |
| Prohibido `localStorage` para tokens | FR-033 |
| Correlation id único por carga de página | FR-031 |
| Locale fechas `dd/MM/yyyy`, moneda `$` sin decimales | FR-003 |
| Copy institucional sin sinónimos de producto | FR-008 |

## State transitions (sesión / HTTP)

```text
sessionStorage vacío ──guarda (solo tests)──► UrlTree /login
sessionStorage no vacío ──guarda──► true

HTTP sin token ──auth interceptor──► sin Authorization; sí X-Correlation-Id
HTTP con token ──auth interceptor──► Authorization: Bearer + X-Correlation-Id

HTTP 401 ──error interceptor──► navigate /login
HTTP 503 ──error interceptor──► toast error CCB
```

## Fuera de este modelo (tickets posteriores)

- Inscrito, catálogo, solicitante, liquidación, pasarela (TKT-061/062).
- Sesión MAUC y OAuth depósitos (TKT-063/064).
- Historial de descargas y PDF S3 (TKT-066).
- Persistencia del carrito y subtotales por línea (TKT-062).
