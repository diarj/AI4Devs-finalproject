# Data Model — Portal Certificados: flujo estándar (cliente)

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Modelo de **vista y estado en el SPA**. No hay DDL, tablas nuevas ni persistencia de negocio. Los APIs canónicos viven en [011](../011-consulta-solicitudes/data-model.md) y [012](../012-flujo-estandar-solicitudes/data-model.md). Este documento describe lo que las tres pantallas retienen y muestran.

## Entities (client-side)

### Criterio de búsqueda

Una opción institucional y el valor ingresado. La identidad **no** proviene de la credencial de canal.

| Campo | Tipo | Reglas |
|---|---|---|
| `opcionId` | string | `id` de `opcionesBusqueda` (`"1"`…`"5"`). Vacío / “Seleccione” → inválido; MUST NOT consultar |
| `tipoDocumento` | string \| null | Solo si `opcionId === "2"`. Valor = `id` de `tiposDocumento`. Vacío → inválido |
| `valor` | string | Tal como lo escribió el usuario (sin pad). Solo espacios ≡ vacío |
| `digitoVerificacion` | string \| null | Solo si tipo `"2"` (NIT). Exactamente `^[0-9]$`. MUST NOT checksum. MUST NOT enviarse ni concatenarse |
| `page` | number | 0-based. Default 0. Al “Buscar Inscritos” se reinicia a 0. Al cambiar de página se reutiliza el último criterio **válido y exitoso** |
| `size` | number | Fijo **20**. MUST NOT ser control de usuario. Máximo del API = 50; el portal no ofrece otro size |

**Mapeo a query** (un solo criterio de negocio):

| `opcionId` | Parámetro | Validación local extra |
|---|---|---|
| `"1"` | `matricula` | `^\d+$` |
| `"2"` | `nit` | `^\d+$` y longitud ≤ 15; si tipo NIT, DV obligatorio |
| `"3"` | `razonSocial` | no vacío; anti-duplicado 500 ms en disparos del CTA |
| `"4"` | `palabraClave` | no vacío; anti-duplicado 500 ms en disparos del CTA |
| `"5"` | `numeroProponente` | no vacío |

**Invariantes**

- MUST NOT pad-8 ni pad-15 (eso es el servicio).
- MUST NOT buscar al escribir.
- MUST NOT usar `opcionesBusquedaEspecial`.
- MUST NOT tomar el criterio del JWT.

### Ítem de catálogo institucional

Proyección de `GET /api/v1/catalogos/{tipo}` (`{ id, etiqueta }`).

| Recurso | Uso |
|---|---|
| `opcionesBusqueda` | Selector “Opciones de Búsqueda”. La pantalla muestra **toda** la lista |
| `tiposDocumento` | Selector “Tipos de Identificación” (búsqueda si opción Identificación; formulario de solicitante). NIT = `id === "2"` |

- Catálogo no disponible → lista vacía, aviso institucional, MUST NOT consultar inscritos ni liquidar.
- MUST NOT hardcodear opciones. Si el recurso añade o retira ítems, la pantalla refleja esa lista.

### Inscrito (fila de resultados / contexto seleccionado)

Mapeo de un ítem de `data.content` de `GET /api/v1/inscritos`.

| Campo | Origen API | Uso en vista |
|---|---|---|
| `matricula` | `matricula` | Identidad; query de `/carrito`; POST liquidación (solo el **actual**) |
| `razonSocial` | `razonSocial` | Columna nombre; contexto; línea de carrito al agregar |
| `organizacionJuridica` | `tipoMatricula` | Columna organización jurídica |
| `numeroProponente` | `numeroProponente` | Columna Nº proponente; query `proponente` del href si viene |
| `estadoMatricula` | `estadoMatricula` | Activa / Cancelada |
| `estadoProponente` | `estadoProponente` | Columna estado de proponente |
| `esAfiliado` | `esAfiliado` | Se reenvía al liquidar; MUST NOT badges gratuitos en esta feature |
| `nit` | `nit` | No se muestra como columna del legado; no se usa como identidad de negocio del solicitante |

**Inscrito seleccionado** (memoria de sesión de página):

- Conserva al menos: `matricula`, `esAfiliado`, `estadoProponente`, `razonSocial`.
- Elegir otro **sustituye** este contexto y carga el catálogo nuevo; MUST NOT vaciar el carrito.
- Se pierde al recargar. MUST NOT `localStorage` / `sessionStorage`.
- `/carrito?matricula=` sin contexto (o matrícula distinta) → resolver con `GET /inscritos?matricula=` (`page` 0) **antes** del catálogo.
- `/liquidacion` no usa query: sin contexto → orientar a buscar (FR-047).

### Página de inscritos

| Campo | Tipo | Reglas |
|---|---|---|
| `filas` | `Inscrito[]` | Ítems de `content` (máx. 20) |
| `page` | number | 0-based |
| `size` | number | 20 |
| `totalElements` | number \| null | **N del índice** si el servicio lo envía; si `null`/ausente → N = `filas.length` |
| `mensaje` | string \| null | Si lista vacía: CA-01.2 (preferir `mensaje` del API) |

Vacío de negocio es **éxito**, no error técnico. MUST NOT avanzar al catálogo.

### Tipo de certificado del catálogo

Mapeo de `data.tipos[]` de `GET /api/v1/inscritos/{matricula}/certificados`.

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | number | `tipoCertificadoId` al agregar / liquidar |
| `idServicio` | string | Código tarifario TiendaWS (p. ej. `01010101`). MUST copiarse al carrito y al POST. MUST NOT inventarse |
| `nombre` | string | Visible + `descripcion` de la línea al liquidar |
| `descripcion` | string | Visible |
| `precioUnitario` | number | Mostrar `$` sin decimales (`es-CO`). MUST NOT inventar |

Lista vacía + mensaje CA-02.4 → no liquidar; CTA “Nueva Busqueda” → `/buscar-inscritos` (carrito intacto). MUST NOT filtrar IDs en el portal.

### Línea de carrito

Ampliación de `ItemCarrito` (TKT-060).

| Campo | Tipo | Reglas |
|---|---|---|
| `id` | string | Identidad de línea en memoria (no se envía) |
| `tipoCertificadoId` | number | Payload de liquidación |
| `idServicio` | string | Tarifario TiendaWS; MUST ir en el POST; copiado al agregar |
| `descripcion` | string | Nombre del tipo |
| `cantidad` | number | ≥ 1. `+` / `-`. Quitar si llega a 0 |
| `precioUnitario` | number | Precio al momento de agregar. MUST NOT recalcular con un catálogo posterior |
| `matricula` | string | Matrícula del inscrito **entonces** seleccionado. Se muestra. MUST NOT ir en el POST |
| `razonSocial` | string \| null | Si estaba en memoria al agregar; se muestra si existe |

**Agregación**: mismo `tipoCertificadoId` + misma `matricula` → sumar cantidad (si no rompe el tope). Distinta matrícula → línea nueva.

**Tope**: `unidades` = Σ `cantidad` de **todas** las líneas. Intento que dejaría ≥ 101 → rechazo CA-03.2; la selección previa no se pierde.

**Totales de vista**: `subtotal(línea) = cantidad * precioUnitario`; `total = Σ subtotales`. MUST NOT descuentos de afiliado.

**Persistencia**: sobrevive navegación entre las tres rutas. Se vacía al recargar. MUST NOT `localStorage` / `sessionStorage`.

### Solicitante (formulario)

| Campo | Obligatorio | Reglas |
|---|---|---|
| `tipoDocumento` | Sí | `id` de `tiposDocumento` |
| `numeroDocumento` | Sí | Tal como lo escribió el usuario |
| `primerNombre` | Sí | — |
| `primerApellido` | Sí | — |
| `correo` | **Sí** | Formato email. Ausente/inválido → Liquidar disabled; **cero** POST (CA-03.4) |
| `segundoNombre` | No | — |
| `segundoApellido` | No | — |
| `telefono` | No | Ayuda: 7–10 caracteres |
| `direccion` | No | Ayuda: mínimo 10 |
| `aceptaTerminos` | Sí | Checkbox; enlace al PDF institucional del canal general |

Vive en el formulario de `/liquidacion` (memoria de componente). Recarga → se pierde. Un fallo de liquidación MUST conservar los valores.

### Orden / resultado de liquidación

Mapeo de `data` del 201 de `POST /api/v1/liquidaciones`.

| Campo | Tipo | Reglas |
|---|---|---|
| `solicitudId` | number | Solo memoria. MUST NOT persistir. MAY usarse para `pago-url` si Atrás/bfcache aún lo tiene |
| `numeroOrden` | number | Visible en confirmación $0 |
| `total` | number | Mostrar `$` sin decimales. Bifurca pasarela vs confirmación |
| `fechaLimitePago` | string (fecha) | Mostrar `dd/MM/yyyy` **si viene**. MUST NOT calcular 31-dic en el cliente |
| `urlPasarela` | string \| null | Si presente y `total > 0` → redirect. MUST NOT construirla |
| `confirmacionInmediata` | boolean | `true` + total 0 → pantalla de confirmación |
| `unidadesCubiertas` | number \| null | Mostrar **antes** de redirigir solo si el servicio las envía |
| `unidadesConCosto` | number \| null | Igual. MUST NOT inventar ni recalcular con precios de catálogo |

### Confirmación (vista $0)

| Campo | Reglas |
|---|---|
| `numeroOrden` | Obligatorio en pantalla |
| Estado | Copy de pagada / en generación. Sin pasarela. Sin login de afiliado |

### Sesión de acceso (ya TKT-060)

No se modela de nuevo. Clave `ccb.certificados.accessToken`. Ausente → 401 en inscritos/catálogo/liquidación → `/login`. Identidad de negocio ≠ sesión.

## Validation rules (resumen)

1. Criterio vacío / solo espacios → tooltip; cero GET inscritos.
2. Identificación + NIT con letras o longitud > 15 → CA-01.5; cero GET.
3. Matrícula no numérica → tooltip; cero GET.
4. Tipo NIT y DV ausente / no un dígito 0–9 → tooltip; cero GET. MUST NOT checksum.
5. Correo ausente/inválido → Liquidar disabled; cero POST.
6. Carrito vacío → Confirmar disabled; cero POST.
7. Unidades ≥ 101 (cliente o 422) → CA-03.2; no mutar por encima de 100.
8. `/carrito` o `/liquidacion` sin inscrito resoluble → orientar a buscar; cero catálogo / cero POST.
9. MUST NOT validar en el cliente las exclusiones RN-09/RN-10.

## State transitions

### Búsqueda (`/buscar-inscritos`)

```text
[*] --> Idle : carga + GET opcionesBusqueda [+ tiposDocumento si hace falta]
Idle --> CatalogoError : catálogo falló
Idle --> Listo : catálogos OK
Listo --> Validando : Buscar Inscritos
Validando --> Listo : campos inválidos (tooltips; cero HTTP)
Validando --> Consultando : válido
Consultando --> Resultados : 200 con filas
Consultando --> Vacio : 200 lista vacía (CA-01.2)
Consultando --> ErrorNegocio : 400
Consultando --> Login : 401 (interceptor)
Consultando --> ErrorServicio : 503 (toast interceptor) / 429
Resultados --> Consultando : cambio de página (mismo criterio exitoso)
Resultados --> Carrito : click fila → /carrito?matricula=
```

“Buscar Inscritos” disabled en vuelo. Razón social / palabra clave: mismo criterio espaciado ≥ 500 ms; no duplicar in-flight.

### Catálogo + carrito (`/carrito`)

```text
[*] --> OrientarBuscar : sin query y sin inscrito (FR-047)
[*] --> Resolviendo : query distinta / sin memoria → GET inscritos?matricula=
Resolviendo --> OrientarBuscar : 200 vacío (CA-01.2)
Resolviendo --> ErrorServicio : 503 (CA-01.4)
Resolviendo --> CargandoCatalogo : inscrito resuelto
CargandoCatalogo --> Catalogo : 200 con tipos
CargandoCatalogo --> CatalogoVacio : 200 tipos [] (CA-02.4)
CargandoCatalogo --> ErrorServicio : 503 (CA-02.3)
Catalogo --> Catalogo : Agregar / + / − / quitar (tope 100)
Catalogo --> Busqueda : Nueva Busqueda | Adicionar otros certificados
Catalogo --> Liquidacion : Confirmar (unidades ≥ 1)
```

Cambiar de inscrito: sustituye contexto + recarga catálogo; carrito intacto.

### Liquidación (`/liquidacion`)

```text
[*] --> OrientarBuscar : sin inscrito en memoria (FR-047)
[*] --> Formulario : inscrito + carrito en memoria
Formulario --> Formulario : correo/campos inválidos (Liquidar disabled)
Formulario --> Liquidando : Liquidar (botón disabled)
Liquidando --> Formulario : 400 / 422 / 502 / 503 (conserva datos)
Liquidando --> Login : 401
Liquidando --> Confirmacion : 201 total = 0 / confirmacionInmediata
Liquidando --> AvisoUnidades : 201 total > 0 y conteos presentes
Liquidando --> Redirigiendo : 201 total > 0 + urlPasarela
Liquidando --> ReconsultandoUrl : 201 total > 0 sin urlPasarela
ReconsultandoUrl --> Redirigiendo : GET pago-url 200
ReconsultandoUrl --> AvisoUrl : GET falla / 503 (no reliquidar)
ReconsultandoUrl --> OrdenVencida : 409 CA-10.4
OrdenVencida --> Liquidando : nueva solicitud (mismo payload)
Redirigiendo --> [*] : assign(urlPasarela) — fin de feature
```

Segundo Liquidar **después** de un 201 = nueva transición `Liquidando` (orden nueva).

## Fuera de este modelo

- Login MAUC, representante legal, badges gratuitos (TKT-063).
- Especiales, depósitos, SHD, Kardex.
- Historial `/descargas` (010).
- Callback de pasarela, notificación PDF, devolución (012 servidor).
- Pad-8 / pad-15, RN-09 / RN-10, fecha 31-dic (backend).
