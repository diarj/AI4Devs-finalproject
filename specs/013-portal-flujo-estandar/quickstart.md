# Quickstart — Portal Certificados: flujo estándar

**Feature**: `013-portal-flujo-estandar` | **Date**: 2026-08-14

Guía de validación end-to-end de TKT-061 / TKT-062 (HU-01, HU-02, HU-03, HU-10, HU-11) sobre `/buscar-inscritos`, `/carrito` y `/liquidacion`. Contratos: [client-api-flujo-estandar.md](./contracts/client-api-flujo-estandar.md), [ui-buscar-inscritos.md](./contracts/ui-buscar-inscritos.md), [ui-carrito.md](./contracts/ui-carrito.md), [ui-liquidacion.md](./contracts/ui-liquidacion.md). Modelo: [data-model.md](./data-model.md).

## Prerequisites

1. Node/npm según `frontend/portal-certificados/package.json` (`packageManager` npm 11).
2. Andamiaje TKT-060 presente (shell, `CcbPageHeader`, `CcbStepper`, `CcbSelect`, `CcbResultList`, interceptores, `CarritoStore` inicial).
3. TKT-066 (`/descargas`) ya entregado — **no** se valida ni se modifica aquí.
4. Para escenarios con red real:
   - `solicitudes-api` en `http://localhost:8081` (011 + 012 + JWT M2M).
   - Token no vacío en `sessionStorage` clave `ccb.certificados.accessToken` (las pruebas lo inyectan; no hay login de usuario en este ticket).
5. Credenciales y datos de prueba según `specs/011-consulta-solicitudes/quickstart.md` y `specs/012-flujo-estandar-solicitudes/quickstart.md`.

## Setup

```powershell
cd frontend/portal-certificados
npm install
npm start
```

Abrir `http://localhost:4200/buscar-inscritos` (o hub → Solicitud). Proxy: ver contrato HTTP (8081 para este flujo; 8082 solo historial, no usado aquí).

## Automated tests (TDD)

```powershell
cd frontend/portal-certificados
npm test
```

Esperado (specs **antes** del código productivo):

- Validación de criterio: vacío, NIT letras/>15 (CA-01.5), matrícula no numérica, DV `^[0-9]$`; **cero** checksum; **cero** HTTP si inválido.
- `CatalogosService`: 200 `opcionesBusqueda` y `tiposDocumento`; fallo → error, **cero** lista inventada.
- `InscritosService`: 200 → página mapeada; NIT inválido **antes** de llamar; 503 se propaga; `listarCertificados` desenvuelve `tipos`.
- `CarritoStore` ampliado: `+` / `−` recalcula subtotal; quitar; 101 rechazado (CA-03.2) sin perder selección; línea conserva `matricula`; cambiar de inscrito **no** vacía el store.
- `LiquidacionService`: 201 → `{ solicitudId, total, numeroOrden, urlPasarela? }`; 422 tope; GET `pago-url`; MUST NOT construir URL.
- `BusquedaComponent`: no consulta al escribir; CTA disabled en vuelo; 200 vacío = CA-01.2 (no toast técnico); paginación reutiliza criterio; selectores = catálogos (no lista fija de la maqueta).
- `CarritoComponent`: instrucción de tope 100; **RESULTADOS**; tabla **Tipo de certificado** | **Cantidad**; `Valor c/u $`; `+` / `-`; `/carrito?matricula=` resuelve inscrito **antes** del catálogo; FR-047 sin query/memoria; “Nueva Busqueda” / “Adicionar otros certificados” → `/buscar-inscritos` con carrito intacto; Confirmar disabled si vacío. Con ≥ 1 unidad: **DETALLE** + heading TOTAL colapsable; expandir → Tipo de certificado / Cantidad / Valor / X. MUST NOT “Agregar al carrito” ni “Nombre o razón social”.
- Datos / liquidación: correo inválido → Liquidar disabled y **cero** POST; botón disabled en vuelo; total > 0 + URL → `assign` a esa URL; total = 0 → confirmación con número de orden **sin** pasarela; segundo Liquidar post-éxito no reutiliza el 201.
- Tras el verde: operador anti-duplicado 500 ms y directiva anti-doble-clic cubiertos por spec.
- Specs de shell/interceptores/`/descargas` **siguen verdes**. El spec de maqueta “CTA Buscar Inscritos no-op / sin lista” se **sustituye** por el flujo real.

Verificar que las specs **no** escriben carrito, inscrito ni `solicitudId` en `localStorage` / `sessionStorage`.

## Compilación

```powershell
cd frontend/portal-certificados
npx ng build --configuration production
```

Esperado: termina sin errores. Chunks de `busqueda`, `carrito` y `liquidacion` siguen lazy (no en el bundle inicial de `/inicio`). Chunk de `descargas` sin cambios de esta feature.

## Manual scenarios

### S1 — Búsqueda (US1 / US6 / SC-001…003 / SC-018)

1. Abrir `/buscar-inscritos`. Stepper paso 1. Título “Búsqueda empresa”. `CcbSelect` de opciones = `GET /catalogos/opcionesBusqueda`.
2. Identificación → aparece tipos = `tiposDocumento`. Tipo NIT → DV + párrafo de personas jurídicas.
3. Criterio vacío / NIT con letras / matrícula `ABC` / DV vacío → error de campo; **cero** llamadas a `/api/v1/inscritos`.
4. Criterio válido + token → lista o CA-01.2. N = `totalElements` si viene. Columnas del legado. Fila = enlace a `/carrito?matricula=`.
5. Página 2 **sin** reingresar criterio. MUST NOT búsqueda al escribir. Segundo click del CTA (nombre/palabra) no duplica in-flight.
6. Sin token → 401 → `/login`.

### S2 — Catálogo (US2 / SC-004 / SC-005)

1. Elegir inscrito con tipos → stepper paso 2; instrucción de tope 100; **RESULTADOS**; tabla **Tipo de certificado** | **Cantidad**; `Valor c/u $`; `+` / `-`.
2. Recarga de `/carrito?matricula=` (sin memoria) → GET inscritos por matrícula **luego** catálogo. Sin query y sin memoria → orientar a buscar; cero catálogo.
3. Catálogo 200 vacío → CA-02.4 + “Nueva Busqueda” → `/buscar-inscritos` (si había líneas de otra matrícula, se conservan).
4. 503 → toast institucional; no se revela TiendaWS.
5. Inscrito afiliado → mismos precios; sin badges gratuitos.

### S3 — Carrito (US3 / SC-006)

1. Ajustar cantidades con `+` / `−` en la tabla de tipos. El número de fila es tipo + matrícula actual.
2. Elegir **otro** inscrito con ítems en el carrito → líneas previas intactas; catálogo del nuevo.
3. Unidad 101 → CA-03.2; carrito en 100.
4. Confirmar disabled si vacío; si hay unidades → `/liquidacion`. Con ≥ 1 unidad: **DETALLE** + TOTAL / Ver detalle; expandir la franja muestra líneas y **X**.
5. “Adicionar otros certificados” (visible con catálogo aunque las cantidades estén en 0) → `/buscar-inscritos` con carrito intacto.
6. Recargar → carrito vacío.

### S4 — Liquidación y pago (US4 / US5 / SC-007…013)

1. Correo inválido → Liquidar disabled; cero POST.
2. Formulario válido + token → POST `/api/v1/liquidaciones` con matrícula del inscrito **actual**, `esAfiliado` de ese inscrito, líneas **sin** matrícula. Carrito mixto: igual.
3. 201 total > 0 + URL → (conteos solo si vienen) redirect a **esa** URL. Fin.
4. 201 total > 0 sin URL → aviso; GET `pago-url`; si falla, no reliquidar.
5. 201 total = 0 → confirmación en `/liquidacion` con número de orden; sin pasarela; sin MAUC.
6. 422 → CA-03.2; datos y carrito intactos. 503 → aviso; reintentar.
7. Liquidar disabled durante el POST. Segundo Liquidar **después** del 201 = orden nueva.
8. GET `pago-url` vencida → CA-10.4 + nueva solicitud.
9. MUST NOT pantalla de retorno ni `sessionStorage` de `solicitudId`.

### S5 — Marca y a11y (US7 / SC-015…017)

1. Recorrer guía §6.2 / §6.4 / §6.5 y checklist §12: mismos bloques, copy legado, tokens `--ccb-*`, stepper correcto.
2. `/descargas` **sin** cambios.
3. Teclado, foco, contraste AA en las tres pantallas.
4. Chrome, Edge, Firefox, Safari; escritorio y viewport estrecho.

## Notas

- Pad-8 / pad-15, RN-09 / RN-10 y fecha 31-dic son del **servicio**; el portal no los aplica.
- P95 < 2 s (búsqueda) y < 10 s (liquidación) se validan en condiciones representativas, no como assert de Vitest.
- El callback de pasarela y TKT-063 (MAUC) no forman parte de esta guía.
