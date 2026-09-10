# Contract: UI — Shell corporativo

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Alineado a [IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md](../../../docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md) §4 y §12, y a [spec.md](../spec.md) US1 / FR-001…004.

## Documento

| Elemento | Contrato |
|---|---|
| `html lang` | `es-CO` |
| `<title>` | `CCB Certificados` |
| Favicon | CCB (`/assets/brand/images/favico.png` y variantes), **no** `favicon.ico` de Angular |
| Tipografía | TradeGothicLTPro vía `@font-face`; fallback Helvetica/Arial; MUST NOT Inter/Roboto/Google Fonts |
| Placeholder Angular | MUST NOT permanecer (Inter, pills, degradado púrpura, “Hello”, título `PortalCertificados`) |

## Header (todas las rutas)

| Elemento | Contrato |
|---|---|
| Logo | SVG CCB; `alt` “Cámara de Comercio de Bogotá” (o equivalente descriptivo) |
| “Servicio Virtual” | Visible en escritorio; MAY ocultarse bajo el umbral de la guía |
| Botón MENÚ | Tres barras + label “MENÚ”; `aria-expanded`; `aria-controls` del panel |
| Barra servicio | Ancho completo; fondo `--ccb-azul-institucional`; `<h1>` “Certificados Electrónicos” |

## Menú off-canvas

| Propiedad | Contrato |
|---|---|
| Origen | Derecha |
| Fondo | `--ccb-menu-fondo` (`#202221`) |
| Ancho | `min(390px, 100%)` |
| Panel `z-index` | 99 |
| Overlay `z-index` | 98 |
| Cerrar | Escape, overlay, o navegación interna (`cerrarMenu`) |
| Foco al cerrar | Vuelve al botón MENÚ |

### Ítems

| Grupo | Texto | Destino |
|---|---|---|
| Principal | Inicio | `routerLink` `/inicio` |
| Principal | Solicitud de certificados | `routerLink` `/buscar-inscritos` |
| Principal | Descarga de certificados | `routerLink` `/descargas` |
| Principal | Verificación de certificados | `environment.portalVerificacionUrl` (MUST NOT hardcodear URL de producción) |
| Principal | Preguntas frecuentes | `https://www.ccb.org.co/Preguntas-frecuentes/Certificados-CCB-papel-en-blanco` |
| Submenú | Términos y condiciones | `https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf` |
| Submenú | Protección de datos | `https://www.ccb.org.co/Proteccion-de-datos-personales` |
| Submenú | Contáctenos | `https://www.ccb.org.co/Escribanos` |
| Pie | Cámara de Comercio de Bogotá / Todos los derechos reservados | texto, no enlace |

## Locale

| Concepto | Contrato |
|---|---|
| Fechas | `dd/MM/yyyy` (`es-CO`) |
| Moneda | `$` sin decimales |

## Anti-patrones (MUST NOT)

- Material, pills, sombras multi-capa, dark mode, degradados púrpura.
- `bootstrap.css` en el bundle.
- Presets Aura/Lara/Nora/Material, helm/shadcn o `primeng`.
- Chrome de login/logout en el shell (MAUC/depósitos no se implementan aquí).
