# Contract: UI — Rutas y stubs

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Carga diferida por feature (FR-011). Guarda de autenticación **no** se declara en estas rutas (FR-029 / FR-034).

## Tabla de rutas

| Path | Feature | Título / cuerpo TKT-060 |
|---|---|---|
| `''` | — | Redirect a `/inicio` |
| `/inicio` | `inicio` | Hub `.item-nav-ser`; **sin** stepper ni breadcrumb |
| `/buscar-inscritos` | `busqueda` | Maqueta estática §6.2; stepper paso 1 |
| `/descargas` | `descargas` | Maqueta estática §6.3; **sin** stepper |
| `/carrito` | `carrito` | `CcbPageHeader` título “Carro de compras” (o copy legado equivalente); cuerpo placeholder |
| `/liquidacion` | `liquidacion` | Header institucional; cuerpo placeholder |
| `/afiliados` | `afiliados` | Header institucional; cuerpo placeholder (hijos en TKT-063) |
| `/depositos` | `depositos` | Header institucional; cuerpo placeholder (hijos en TKT-064) |
| `/especiales` | `especiales` | Header institucional; cuerpo placeholder (hijos en TKT-065) |
| `/costumbres` | `costumbres` | Header institucional; cuerpo placeholder (hijos en TKT-065) |
| `/login` | `login` | Header institucional; **sin** formulario MAUC ni OAuth depósitos |

Cada feature MUST cargarse solo al navegar a su ruta (SC-010).

## Hub `/inicio`

| Elemento | Contrato |
|---|---|
| Layout | Ancho de contenedor; lista `.item-nav-ser` |
| Destinos | Solicitud → `/buscar-inscritos`; Descarga → `/descargas`; Verificación → `environment.portalVerificacionUrl` |
| Stepper / breadcrumb | MUST NOT |
| Legal | Texto Ley 527 de 1999 bajo la lista |
| Iconos | Sprite CCB (no Glyphicon); flecha `go.png` o SVG equivalente |

## Maqueta `/buscar-inscritos`

Estado **por defecto** (criterio Matrícula). MUST NOT show/hide según opción, MUST NOT validar formato, MUST NOT llamar al API.

| Elemento | Contrato |
|---|---|
| Stepper | Paso 1 actual (BUSQUEDA); CERTIFICADOS y PAGO pendientes |
| `CcbPageHeader` | Título de búsqueda de inscritos (copy legado) |
| Campos visibles | Opciones de Búsqueda (valor Matrícula), filtro/número, CTA **“Buscar Inscritos”** |
| CTA | Sin efecto de negocio (no-op) |

Campos condicionales (tipos de ID, dígito NIT, `.mensajeNit`) **no** se muestran/ocultan en TKT-060.

## Maqueta `/descargas`

| Elemento | Contrato |
|---|---|
| Stepper | MUST NOT |
| Breadcrumb | Solicitudes › Descarga de certificados |
| `.info-descripcion` | 60 días calendario para descarga y verificación ilimitada (copy legado) |
| Campos | Estado por defecto (tipos / número); CTA **“Buscar”** sin efecto |
| Historial / PDF | MUST NOT consultarse ni descargarse |

## Copy institucional (MUST preservar)

“Servicio Virtual”, “Certificados Electrónicos”, “Buscar Inscritos”, “Atrás”, “Confirmar”, “Continuar”, “Buscar”, “Nueva Busqueda” (guía §10). MUST NOT sustituir por sinónimos de producto.

## Accesibilidad (stubs y bloques)

- Contraste y foco visibles (WCAG 2.1 AA).
- Menú operable por teclado; Escape cierra.
- CTA y campos con label asociado.
- Iconos decorativos `aria-hidden="true"`.
