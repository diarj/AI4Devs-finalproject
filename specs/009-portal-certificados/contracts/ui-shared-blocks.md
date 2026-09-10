# Contract: UI — Bloques compartidos

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Componentes standalone en `src/app/shared/`. Specs **antes** del código productivo (FR-035). Clases CCB afirmadas en las specs. Guía §5–§7.

## `CcbPageHeader`

| Input | Contrato |
|---|---|
| `crumbs` | Lista; último ítem `.active` **sin** enlace; separador flecha SVG `#arrow-right` (no `/` ni `>` de texto) |
| `titulo` | `h3.rotulo` (o equivalente con acento institucional) |
| `delta` | Opcional; `span.delta` encima del título |
| `info` | Opcional; `p.info-descripcion` |
| `backLink` | Control “Atrás” (`.btn-icon-text` + `#arrow-left`); el patrón permite repetirlo abajo |

MUST usarse en **todas** las rutas stub excepto el hub `/inicio` (sin breadcrumb ni stepper).

## `CcbStepper`

| Input | Contrato |
|---|---|
| Flujo TKT-060 | Estándar: BUSQUEDA / CERTIFICADOS / PAGO |
| `pasoActual` | 1–3; clase `.pasoN` en el contenedor (el CSS oculta SVG no aplicables) |
| Iconos | Sprite `#progress-ready` / `#progress-currently` / `#progress-next` |
| Línea | Sólida `--ccb-exito` en tramos completados; punteada `--ccb-gris` en pendientes |

MUST NOT usarse el stepper visual de kit (Spartan/PrimeNG). Flujo depósitos (INGRESAR / DILIGENCIAR / PAGAR) MAY parametrizarse; no es obligatorio cablearlo en stubs de TKT-060.

## `CcbSelect`

| Input | Contrato |
|---|---|
| Placeholder | “Seleccione” |
| Wrapper | `.dropdown-campo` |
| Fondo / borde | `--ccb-input-bg` / `--ccb-input-borde` |
| Chevron | `#arrow-right` rotado 90°, franja derecha |

Internamente MAY envolver Spartan `BrnSelect` headless mapeado a esas clases. MUST NOT `hlm-select` ni `p-select`.

## `CcbResultList`

| Viewport | Contrato |
|---|---|
| Desktop | Índice “Se encontraron N resultados…”; columnas; hover `--ccb-lista-hover` |
| Móvil | Header de columnas oculto; cada celda muestra su etiqueta |

Filas a ancho completo; chevron derecho. MUST NOT tablas striped Bootstrap ni DataTable con look Material.

## `ErrorMessage`

| Propiedad | Contrato |
|---|---|
| Clase | `.alert-error-bg` |
| Contenido | Mensaje de negocio/validación; icono `#alert-danger` si el sprite lo tiene |
| MUST NOT | Toast técnico, stack, tema Aura |

## `LoadingSpinner`

| Propiedad | Contrato |
|---|---|
| Forma | Barra superior **fija**, 2–3 px |
| Color | `--ccb-azul-institucional` |
| MUST NOT | Spinner Material; color `#29d` del legado |

## `NotificationService`

| Tipo | Clase CCB |
|---|---|
| info | `.alert-info-bg` |
| error | `.alert-error-bg` |
| advertencia | `.alert-warning-bg` |
| éxito | `.alert-succes-bg` (ortografía del legado) |

API mínima: `info|error|advertencia|exito(mensaje: string)`. Host visible en el shell. MUST NOT Aura.

## `CarritoIndicator`

| Propiedad | Contrato |
|---|---|
| Fuente | `CarritoStore` (signals) |
| Copy | Lenguaje legado TOTAL / ver detalle + recuento |
| MUST NOT | FAB, badge Material |
| Barra / heading | TOTAL / ver detalle; fondo `--ccb-azul-institucional` (MUST NOT `#337ab7`) |

## Tokens en features

Cualquier color en un componente de feature MUST resolverse con `var(--ccb-*)`. Extensiones nuevas van a `_components` / `_stepper` / `_result-list` / `_nav-hub`.
