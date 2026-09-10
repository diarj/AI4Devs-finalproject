# Contract: UI — `/liquidacion` (datos, liquidar, confirmación $0)

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Paso 3 del flujo estándar. Guía: `docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md` §6.5, §10 y checklist §12. Bloques: [ui-shared-blocks.md](../../009-portal-certificados/contracts/ui-shared-blocks.md).

Ruta: **`/liquidacion`** (lazy `LiquidacionComponent`). MUST NOT query `solicitudId`. MUST NOT `/confirmacion`. La confirmación $0 es un **hijo** en esta misma ruta.

## Shell de página

| Elemento | Contrato |
|---|---|
| `CcbStepper` | `pasoActual=3` (PAGO actual; BUSQUEDA y CERTIFICADOS listos) |
| `CcbPageHeader` | Fase búsqueda: delta “Carro de compras”, título “Búsqueda Solicitante”. Fase datos: delta “Búsqueda solicitante”, título “Datos solicitante”. Atrás → `/carrito` |
| Sin inscrito en memoria | FR-047: orientar a buscar; **cero** GET solicitantes ni POST liquidación |

## Fase 1 — Búsqueda Solicitante (CA-03.6)

Labels **encima**. MUST NOT mostrar nombres, correo, términos ni “Liquidar”.

| Campo | Obligatorio | Contrato |
|---|---|---|
| Tipos de Identificación | Sí | `CcbSelect`; opciones = `tiposDocumento`; placeholder “Seleccione” |
| Número de Identificación | Sí | `input.form-control`; placeholder “Digíte el número de identificación” |
| Digito de Verificación | Solo NIT (`id === "2"`) | Exactamente 1 dígito 0–9; placeholder “Digíte el digito de verificación”. MUST NOT mostrarse si el tipo no es NIT |
| Párrafo NIT | Solo NIT | «El criterio de búsqueda por tipo de identificación NIT aplica para consultar Personas Jurídicas.» |

Validación **antes** de GET (copy legado):

| Tipo | Número | Dígito | Mensaje |
|---|---|---|---|
| `1` (Cédula) | no numérico o > 15 | — | “Máximo 15 Caracteres, y solo numérico” |
| `2` (NIT) | no numérico o > 9 | — | “Máximo 9 Caracteres, y solo numérico” |
| `2` (NIT) | — | ausente / no dígito / > 1 | “Máximo 1 Caracter, y solo numérico” |
| otro | > 15 | — | “Máximo 15 Caracteres alfanumérico” |

CTA centrado **Buscar**. Disabled en vuelo. MUST NOT buscar al escribir. NIT: el `numeroDocumento` enviado es `{numero}{digito}`.

`GET /api/v1/solicitantes?tipoDocumento={id}&numeroDocumento={valor}` (el servicio llama `ObtenerDatosCliente`). 200 con o sin hallazgo → fase 2. 503 → aviso; conservar tipo/número.

## Formulario del solicitante (fase 2 — tras Buscar)

Labels **encima**. Requeridos con `<abbr title="Required">*</abbr>` (o marca institucional ya usada). `ReactiveFormsModule`.

| Campo | Obligatorio | Contrato |
|---|---|---|
| Primer nombre | Sí | Precargado si PUP lo envió; editable solo si no hubo hallazgo |
| Primer apellido | Sí | — |
| Correo | **Sí** | Formato email. Inválido/ausente → error de campo; “Liquidar”/“Continuar” **disabled**; cero POST (CA-03.4) |
| Segundo nombre | No | — |
| Segundo apellido | No | — |
| Teléfono | No | `.help-block`: 7–10 caracteres |
| Dirección | No | `.help-block`: mínimo 10 |
| Términos | Sí | Checkbox + enlace **subrayado** al PDF `https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf` |

CTA centrado: “Liquidar” (el legado también usa “Continuar” como equivalente; el botón de envío de esta pantalla es **Liquidar**). Disabled si el formulario es inválido, el carrito está vacío o hay liquidación en curso (CA-03.5).

Fecha límite: mostrar `dd/MM/yyyy` **solo** si el 201 trae `fechaLimitePago`. MUST NOT calcular 31-dic.

## Tras liquidar

| Resultado | UI |
|---|---|
| 201 total > $0 + URL | Si vienen `unidadesCubiertas` / `unidadesConCosto`, informarlas **antes** de salir (CA-11.3). Luego redirect de página a `urlPasarela`. Fin de feature |
| 201 total > $0 sin URL | Aviso; reconsultar `pago-url`; si falla, mismo aviso; MUST NOT reliquidar |
| 201 total = $0 / `confirmacionInmediata` | Vista de confirmación **en esta ruta**: número de orden + pagada / en generación. Sin pasarela. Sin login de afiliado (CA-11.1) |
| 422 tope | CA-03.2; conservar formulario y carrito |
| 400 | Error en el campo; conservar datos |
| 502 / fallo de liquidación | Aviso amigable; conservar; reintentar (CA-03.3) |
| 409 vencida (reconsulta) | “La orden de pago ha expirado” + CTA de **nueva** solicitud (reenviar POST) |
| Segundo Liquidar tras 201 | Orden nueva (no reutilizar la respuesta en silencio) |

MUST NOT construir la URL. MUST NOT `sessionStorage` de `solicitudId`. MUST NOT implementar retorno desde pasarela. Si Atrás/bfcache aún tiene el id → MAY reconsultar `pago-url`; si no → el usuario usa `/descargas`.

## Carga y errores

| Caso | Bloque |
|---|---|
| Carga `tiposDocumento` / POST / GET pago-url | `LoadingSpinner`; CTA disabled |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” |
| 401 / 503 | Interceptores existentes |

MUST NOT revelar PUP, Lambda, `correlationId` ni stack.

## Accesibilidad (WCAG 2.1 AA)

Labels, `abbr` de requeridos, foco, teclado, `aria-invalid` en correo/campos, contraste del CTA disabled vs enabled, checkbox + nombre del enlace de términos.

## Fuera de esta pantalla

Callback de pasarela, historial `/descargas`, MAUC, afiliados, depósitos.
