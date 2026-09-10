# Contract: UI — Distintivo de estado de solicitud

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Bloque visual de RF-24. Ciclo TDD en la feature; **después** de verde se extrae a `shared/ui/ccb-estado-solicitud-badge/` para backoffice (FR-016).

## Selector y API

```text
ccb-estado-solicitud-badge
  inputs: estado (enum string), texto (string, estadoLegible)
```

MUST ser standalone. MUST NOT HttpClient.

## Mapeo estado → clase

| `estado` | Clase | Token de color (MUST) |
|---|---|---|
| `CERTIFICADO_EMITIDO` | `badge-verde` | `--ccb-exito` |
| `DESCARGADA` | `badge-verde` | `--ccb-exito` |
| `PAGADA` | `badge-azul` | `--ccb-azul-institucional` |
| `CREADA` | `badge-azul` | `--ccb-azul-institucional` |
| `GENERADA` | `badge-azul` | `--ccb-azul-institucional` |
| `ORDEN_PAGO_GENERADA` | `badge-azul` | `--ccb-azul-institucional` |
| `DEVUELTA` | `badge-rojo` | `--ccb-error` |
| `VENCIDA` | `badge-gris` | `--ccb-gris` |

Estado desconocido: `badge-gris` + el `texto` recibido (degradación segura). MUST NOT lanzar.

## Estilos

- Definir `.badge-verde`, `.badge-azul`, `.badge-rojo`, `.badge-gris` en `src/styles/ccb/_components.scss`.
- Colores **solo** `var(--ccb-*)`. MUST NOT hex en el componente.
- Contraste del par fondo/texto MUST cumplir WCAG 2.1 AA (fondo con alpha institucional + texto oscuro, o texto del token sobre fondo claro suficiente).
- MUST NOT pills Material, `rounded-full` ni paleta Tailwind default.

## Texto

El componente muestra `texto` (legible). No infiere copy salvo que el padre ya haya sustituido PAGADA-sin-archivo por “Pagada — En proceso de generación” (CA-12.3) o la transición local a “Descargada”.

## Tests (antes del productivo)

- CERTIFICADO_EMITIDO → `.badge-verde`
- PAGADA → `.badge-azul`
- DEVUELTA → `.badge-rojo`
- VENCIDA → `.badge-gris`
- DESCARGADA → `.badge-verde`
- CREADA / GENERADA / ORDEN_PAGO_GENERADA → `.badge-azul`
- El SCSS de la clase resuelve `var(--ccb-exito)` / `--ccb-error` / etc. (no `#ec423d` suelto en el componente)
