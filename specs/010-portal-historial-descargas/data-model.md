# Data Model — Portal Certificados: historial y descargas (cliente)

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Modelo de **vista y estado en el SPA**. No hay DDL, tablas nuevas ni persistencia de negocio. Los APIs canónicos viven en [008](../008-servicio-descargas/data-model.md) y [011](../011-consulta-solicitudes/data-model.md). Este documento describe lo que la pantalla retiene y muestra.

## Entities (client-side)

### Criterio de consulta

Identidad de **negocio** ingresada por el solicitante. No proviene de la sesión M2M.

| Campo | Tipo | Reglas |
|---|---|---|
| `tipoDocumento` | string (id de catálogo) | Obligatorio. Valor = `id` de `tiposDocumento` (p. ej. `"1"`, `"2"`). Vacío / null / placeholder “Seleccione” → inválido; MUST NOT consultar historial |
| `numeroDocumento` | string | Obligatorio. Tal como lo escribió el usuario (sin pad-left). Solo espacios ≡ vacío |
| `digitoVerificacion` | string \| null | Solo si `tipoDocumento === "2"` (NIT). Exactamente un carácter `0–9`. MUST NOT checksum. MUST NOT enviarse al API ni concatenarse al número |
| `page` | number | 0-based. Default 0. Al “Buscar” se reinicia a 0. Al cambiar de página se reutiliza el último criterio **válido y exitoso** |
| `size` | number | Fijo **10**. MUST NOT ser control de usuario |

**Charset del número** (validación local, FR-005):

| `tipoDocumento` | Patrón |
|---|---|
| `"5"` (Pasaporte) | `^[A-Za-z0-9]+$` |
| Cualquier otro id del catálogo | `^\d+$` |

**Invariantes**

- MUST NOT tomar tipo/número del JWT ni de `sessionStorage`.
- MUST NOT recalcular ni enviar ventana de 60 días (RN-16 es del servicio).
- MUST NOT filtrar por fechas ni matrícula.

### Item de catálogo `tiposDocumento`

Proyección de `GET /api/v1/catalogos/tiposDocumento` (`{ id, etiqueta }`).

| Campo | Tipo | Uso en pantalla |
|---|---|---|
| `id` | string | Valor del `CcbSelect`; query `tipoDocumento` del historial |
| `etiqueta` | string | Texto visible (Cédula de Ciudadanía, NIT, …) |

- La pantalla muestra **toda** la lista que retorne el recurso (sin filtro propio).
- NIT = `id === "2"` → mostrar DV.
- Pasaporte = `id === "5"` → charset alfanumérico.
- Catálogo no disponible → lista vacía, aviso institucional, MUST NOT consultar historial.
- MUST NOT hardcodear opciones.

### Solicitud del historial (fila de vista)

Mapeo de un ítem de `data.content` de `GET /api/v1/solicitudes` más estado **local** de descarga.

| Campo | Origen | Reglas de vista |
|---|---|---|
| `solicitudId` | API | Identidad de fila en memoria (no se muestra como dato técnico al usuario) |
| `numeroOrden` | API | Línea principal de la celda **Solicitud** |
| `fechaSolicitud` | API ISO-8601 con offset | Mostrar `dd/MM/yyyy` (`es-CO`). MUST NOT mostrar hora |
| `tipoCertificado` | API | Línea secundaria de **Solicitud** |
| `matricula` | API | Dato de API; MUST NOT mostrarse en la celda (paridad legado) |
| `estado` | API + memoria | Nombre de enum de 008 si el API lo envía; vacío si el `id_estado` de `ta_estado_grafo` no se reconoce. Distintivo gris + `estadoLegible` de catálogo. Tras URL 200 desde CERTIFICADO_EMITIDO → `DESCARGADA` en esta fila |
| `estadoLegible` | API + memoria | Texto del distintivo. Tras esa transición local: “Descargada” |
| `archivo` | API | Nombre/clave S3. Vacío/null → MUST NOT pedir URL |
| `disponibleParaDescarga` | API + memoria | Botón “Descargar” solo si `true` **y** `archivo` no vacío. Tras 409 → `false` en esa fila |
| `urlTemporal` | memoria | `{ url, expiraEn }` o ausente. MUST NOT persistir fuera de la fila |
| `urlVencida` | computed | `urlTemporal` presente y `reloj.ahora() >= expiraEn` → mostrar “Regenerar URL” |

**Celda Solicitud** (exactamente estas líneas; MUST NOT columnas extra):

1. Principal: `{numeroOrden}` (enlace) y fecha `dd/MM/yyyy` en líneas distintas
2. Secundaria: tipo de certificado, solo si viene informado
3. MUST NOT matrícula (el legado no la pinta en esta lista)

**Celda Estado**: distintivo (ver [ui-estado-badge.md](./contracts/ui-estado-badge.md)) + CTA de descarga si aplica.

### Página de historial

Mapeo de `data` de listado.

| Campo | Tipo | Reglas |
|---|---|---|
| `filas` | `SolicitudHistorial[]` | Ítems de `content` (máx. 10) |
| `page` | number | Página actual 0-based |
| `size` | number | 10 |
| `totalElements` | number | **N del índice** “Se encontraron N resultados…”. MUST NOT usarse `filas.length` como N |
| `mensaje` | string \| null | Si `totalElements === 0`, mostrar CA-12.2 (usar `mensaje` del API si coincide; fallback al copy institucional) |

Historial vacío es **éxito de negocio**, no error técnico.

### URL temporal de descarga

| Campo | Tipo | Reglas |
|---|---|---|
| `url` | string | Presigned S3. Solo en memoria de la fila |
| `expiraEn` | string ISO-8601 con offset | Comparar con `Reloj.ahora()` en el cliente |

Transiciones locales de la fila:

```text
sin url  --GET url 200-->  {url, expiraEn} vigente
                            si estado era CERTIFICADO_EMITIDO → DESCARGADA
vigente  --Descargar-->     reutiliza url (no GET)
vencida  --UI-->            CTA “Regenerar URL” (no llama almacenamiento)
vencida  --Regenerar 200--> reemplaza {url, expiraEn}; estado permanece DESCARGADA
409      --UI-->            “El estado actual de la solicitud no permite generar la URL de descarga”; disponibleParaDescarga = false
404      --UI-->            “El archivo no está disponible temporalmente”; el botón Descargar permanece
archivo vacío               no hay GET
```

### Distintivo de estado

| `estado` | Clase CSS | Familia |
|---|---|---|
| CERTIFICADO_EMITIDO | `badge-verde` | éxito (`--ccb-exito`) |
| DESCARGADA | `badge-verde` | éxito |
| PAGADA | `badge-azul` | en curso (`--ccb-azul-institucional`) |
| CREADA | `badge-azul` | en curso |
| GENERADA | `badge-azul` | en curso |
| ORDEN_PAGO_GENERADA | `badge-azul` | en curso |
| DEVUELTA | `badge-rojo` | error (`--ccb-error`) |
| VENCIDA | `badge-gris` | inactivo (`--ccb-gris`) |

Texto: `estadoLegible` del API, salvo PAGADA sin archivo → exactamente “Pagada — En proceso de generación” (CA-12.3) y DESCARGADA local → “Descargada”.

### Sesión de acceso (ya TKT-060)

No se modela de nuevo. Clave `ccb.certificados.accessToken`. Ausente → 401 en catálogo/historial/URL → redirect `/login`. Identidad de negocio ≠ sesión.

### Reloj de cliente

| Campo | Tipo | Reglas |
|---|---|---|
| `ahora()` | `Date` | Default `new Date()`. Tests inyectan instante fijo |

MUST NOT usarse para recortar los 60 días (eso es backend, zona Bogotá).

## Validation rules (resumen)

1. Formulario inválido → error en campo (tooltip corporativo) → cero llamadas a historial.
2. Catálogo ausente → aviso; cero llamadas a historial.
3. `archivo` vacío → cero llamadas a URL.
4. URL vencida en memoria → cero llamadas a almacenamiento para “detectar” expiración.
5. MUST NOT validar checksum NIT.
6. MUST NOT enviar `digitoVerificacion` al servicio.

## State transitions (pantalla)

```text
[*] --> Idle : carga pantalla + GET tiposDocumento
Idle --> CatalogoError : catálogo falló
Idle --> Listo : catálogo OK, formulario vacío
Listo --> Validando : Buscar
Validando --> Listo : campos inválidos (tooltips)
Validando --> Consultando : válido
Consultando --> Resultados : 200 con totalElements > 0
Consultando --> Vacio : 200 con totalElements = 0 (mensaje CA-12.2)
Consultando --> ErrorNegocio : 400
Consultando --> Login : 401 (interceptor)
Consultando --> ErrorServicio : 503 (toast interceptor) / 429
Resultados --> Consultando : cambio de página (mismo criterio)
Resultados --> PidiendoUrl : Descargar sin URL vigente
PidiendoUrl --> Descargando : 200 → iniciarDescarga; fila emitido→descargada
PidiendoUrl --> Regenerar : (no: la expiración es local)
Resultados --> Descargando : Descargar con URL vigente
Resultados --> PidiendoUrl : Regenerar URL
PidiendoUrl --> NoDisponible : 404 (CA-13.2)
PidiendoUrl --> Conflicto : 409 (sin botón usable)
```

“Buscar” y CTAs de descarga/regeneración se deshabilitan mientras su petición está en curso.

## Fuera de este modelo

- Códigos de verificación / `certificadosOrden` (HU-17).
- Carrito, inscritos, liquidación, MAUC, depósitos.
- Objeto S3, pad-15, pad-8, corte RN-16 (backend).
