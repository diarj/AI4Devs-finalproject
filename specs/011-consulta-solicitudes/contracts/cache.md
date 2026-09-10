# Contract: Caché — consulta de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Redis 7 como aceleración, no como almacén primario (TKT-004 / RF-36).

## Catálogo de certificados por matrícula

| Clave | TTL | PUT cuando | NO PUT |
|---|---|---|---|
| `catalogo:certificados:{matricula8}` | `cache.catalogo-certificados.ttl` (default 5m) | Inscrito resuelto + Tienda OK (lista filtrada, incluida vacía por matrícula cancelada) | 503; timeout; CB abierto; matrícula no resuelta |

HIT: no invocar registro mercantil ni TiendaWS.

Redis no disponible (GET o PUT): **fail-open**. GET → MISS (resolver inscrito + Tienda). PUT fallido no convierte en error una consulta ya exitosa. Log WARN. MUST NOT 5xx solo por caché.

## Catálogos institucionales

| Clave | TTL | Origen en MISS |
|---|---|---|
| `catalogo:institucional:tiposDocumento` | `cache.catalogos.tiposDocumento.ttl` (default 24h) | `ta_clase_identificacion` |
| `catalogo:institucional:municipios` | `cache.catalogos.municipios.ttl` (default 24h) | `ta_municipios` |
| `catalogo:institucional:sedes` | `cache.catalogos.sedes.ttl` (default 1h) | `ta_Sede` |
| `catalogo:institucional:formasPago` | `cache.catalogos.formasPago.ttl` (default 24h) | Dominio: 1 Presencial, 2 Electrónico |
| `catalogo:institucional:opcionesBusqueda` | `cache.catalogos.opcionesBusqueda.ttl` (default 24h) | Dominio: 1–5 Matrícula … Proponente |
| `catalogo:institucional:opcionesBusquedaEspecial` | `cache.catalogos.opcionesBusquedaEspecial.ttl` (default 24h) | Dominio: 1–4 Matrícula/Inscripción … Palabra Clave (sin Proponente) |

- MISS / vencida: leer origen (JDBC o `CatalogosEstaticos`), PUT, responder 200.
- HIT: no consultar el origen.
- Redis no disponible: leer origen, responder 200, log WARN (no 5xx).
- `DELETE /api/v1/catalogos/cache` (solo backoffice): evict de las **seis** claves. El GET siguiente es MISS.

## Prohibiciones

- Cachear PII más allá de la matrícula ya normalizada en la clave de certificados.
- Cachear cuerpos 401/403/429/503.
- Usar la caché de TiendaWS del adaptador SOAP (el adaptador de 003 no cachea fallback).
