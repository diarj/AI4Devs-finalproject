# Data Model — Consulta inicial del servicio de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Modelo de aplicación. **Sin DDL nuevo**. `tiposDocumento`, `municipios` y `sedes` se leen de `ta_*` existentes ([MODELO_DATOS_Y_PROCEDIMIENTOS.md](../../docs/MODELO_DATOS_Y_PROCEDIMIENTOS.md) §3 / §9.3). `formasPago`, `opcionesBusqueda` y `opcionesBusquedaEspecial` son invariantes de dominio (FR-018). Inscritos y tipos de certificado **no** se persisten en este corte: llegan del registro mercantil y de TiendaWS.

## Entidades de dominio

### Matricula / Nit (formatters)

No son tablas. Son invariantes:

| Concepto | Regla | Excepción |
|---|---|---|
| Matrícula | Solo dígitos, ≤ 8 chars; pad-left a 8 **antes** de cualquier consulta | `FormatoInvalidoException` |
| NIT | Solo dígitos, ≤ 15 chars; pad-left a 15 **antes** de consultar el registro | `FormatoInvalidoException` + texto CA-01.5 |

### CriterioBusqueda

Filtros enviados por el canal + paginación.

| Campo | Tipo | Reglas |
|---|---|---|
| `matricula` | String? | Trim; vacío/espacios → ausente; si presente, normalizar o rechazar |
| `nit` | String? | Trim; vacío/espacios → ausente; si presente, normalizar o rechazar |
| `razonSocial` | String? | Trim; vacío/espacios → ausente |
| `palabraClave` | String? | Trim; vacío/espacios → ausente |
| `numeroProponente` | String? | Trim; vacío/espacios → ausente |
| `page` | int | **0-based**; default **0**; `< 0` → inválido (400, sin registro). Se reenvía al registro **sin** sumar 1 |
| `size` | int | Default **20**; máximo **50**; `≤ 0` o `> 50` → 400, sin registro |

**Invariante**: tras recortar, al menos un criterio de negocio. `page`/`size` no satisfacen esa regla.

### Inscrito

Persona natural o jurídica del registro mercantil (read model).

| Atributo | Origen | Reglas |
|---|---|---|
| `matricula` | Registro | Exponer ya normalizada a 8 dígitos |
| `nit` | Registro | Tal como lo entrega el registro (el pad-15 es para la **consulta**) |
| `razonSocial` | Registro | Obligatorio en respuesta de búsqueda |
| `estadoMatricula` | Registro | Texto/código de estado (Activa, Cancelada, …) |
| `esAfiliado` | Registro | Boolean; no inicia login MAUC |
| `tipoMatricula` | Registro | Tipo/organización jurídica |
| `direccion` | Registro | CA-01.1 |
| `estadoProponente` | Registro | Código usado para RN-10 (`2800` / `2802`); no lo envía el consumidor |
| `numeroProponente` | Registro | Opcional; útil para el portal |

Sin inscrito resuelto **no** hay consulta a TiendaWS.

### TipoCertificado

Tipo emitible para una matrícula (read model post-filtro).

| Atributo | Origen Tienda (`TipoCertificadoDisponible`) | Reglas |
|---|---|---|
| `id` | `idCertificado` | Entero de negocio |
| `nombre` | `descripcionTipoCertificado` | Obligatorio |
| `descripcion` | `mensaje` o, si vacío, el mismo nombre | No inventar copy |
| `precioUnitario` | `valorCertificado` | De `obtenerCatalogoCertificadosConValor`; no fijar precios |

### CatalogoWeb (regla, no entidad persistida)

Entrada: lista Tienda + `excluirId7`.

- Siempre quitar IDs `{8, 13, 14, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28}`.
- Si `estadoProponente ∈ {2800, 2802}` → quitar también `7`.
- En cualquier otro estado, el ID 7 permanece si Tienda lo ofrece.

### CatalogoInstitucional / ItemCatalogo

Lista de referencia para formularios.

| Atributo | Tipo | Reglas |
|---|---|---|
| `tipo` | enum slug | Seis valores: `tiposDocumento`, `municipios`, `sedes` (JDBC); `formasPago`, `opcionesBusqueda`, `opcionesBusquedaEspecial` (dominio) |
| `id` | String | Identificador estable para el portal (en `tiposDocumento`: id de clase; en fijos: `"1"`, `"2"`, …) |
| `etiqueta` | String | Texto visible |

Listas fijas (`CatalogosEstaticos`):

| Slug | Ítems (`id` → etiqueta) |
|---|---|
| `formasPago` | 1 Presencial; 2 Electrónico |
| `opcionesBusqueda` | 1 Matrícula; 2 Identificación; 3 Razón Social; 4 Palabra Clave; 5 Proponente |
| `opcionesBusquedaEspecial` | 1 Matrícula/Inscripción; 2 Identificación; 3 Razón Social; 4 Palabra Clave |

Mapeo JDBC: [research R9](./research.md). Sin escritura. MUST NOT persistir las listas fijas.

### PaginaInscritos

| Atributo | Reglas |
|---|---|
| `content` | Lista de `Inscrito` de **esta** página (la que devolvió el registro) |
| `page` | Página pedida/retransmitida |
| `size` | Tamaño pedido/retransmitido |
| `totalElements` | Solo si el registro lo envía; no inventar |
| `mensaje` | CA-01.2 si `content` vacío; null si hay resultados |

### ResultadoCatalogoCertificados

| Atributo | Reglas |
|---|---|
| `tipos` | Lista filtrada (puede ser vacía) |
| `mensaje` | CA-02.4 si vacía; null si hay tipos |

## Relaciones (flujo, no FK)

```text
CriterioBusqueda ──busca──> PaginaInscritos ──contiene──> Inscrito
Inscrito.matricula ──resuelve──> (1) Inscrito
Inscrito.estadoProponente ──alimenta──> CatalogoWeb
TiendaWS ──lista bruta──> CatalogoWeb ──filtra──> TipoCertificado[]
tipo slug JDBC ──lee ta_*──> ItemCatalogo[]
tipo slug estático ──CatalogosEstaticos──> ItemCatalogo[]
```

## Transiciones de estado

Esta feature **no** cambia estados de `sv_solicitud` ni escribe trazabilidad.

Única “transición” operativa: entradas de caché (vigente → vencida / evict). No se cachean 503 ni matrícula no resuelta.

## Validación (resumen)

| Entrada | Resultado |
|---|---|
| Sin criterios de negocio (tras trim) | 400, sin registro |
| NIT no numérico o > 15 | 400, mensaje CA-01.5, sin registro |
| Matrícula no numérica o > 8 | 400, sin registro / sin Tienda |
| `size` > 50, `size` ≤ 0, `page` < 0 | 400, sin registro |
| Tipo de catálogo desconocido | 404 |
| Registro o Tienda no disponible | 503 |
| Cero coincidencias / cero tipos emitibles / matrícula inexistente (certificados) | 200 + mensaje de negocio |

## Persistencia

| Uso | Mecanismo | Tablas / claves |
|---|---|---|
| Catálogos JDBC | `NamedParameterJdbcTemplate` | `ta_clase_identificacion`, `ta_municipios`, `ta_Sede` |
| Catálogos fijos | Dominio (`CatalogosEstaticos`) | `formasPago`, `opcionesBusqueda`, `opcionesBusquedaEspecial` (sin tabla) |
| Caché certificados | Redis | `catalogo:certificados:{matricula8}` |
| Caché institucional | Redis | `catalogo:institucional:{tipo}` |
| Rate limit | Redis + Bucket4j | `rate:solicitudes:{ip}` |

Prohibido: JPA, SP locales para estos listados, INSERT/UPDATE transaccional, Liquibase.
