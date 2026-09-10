# Quickstart — Portal Certificados: historial y descargas

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Guía de validación end-to-end de TKT-066 (HU-12 / HU-13) sobre `/descargas`. Contratos: [client-api-historial-descargas.md](./contracts/client-api-historial-descargas.md), [ui-descargas.md](./contracts/ui-descargas.md), [ui-estado-badge.md](./contracts/ui-estado-badge.md). Modelo: [data-model.md](./data-model.md).

## Prerequisites

1. Node/npm según `frontend/portal-certificados/package.json` (`packageManager` npm 11).
2. Andamiaje TKT-060 presente (`shell`, `CcbPageHeader`, `CcbSelect`, `CcbResultList`, interceptores).
3. Para escenarios con red real:
   - `solicitudes-api` en `http://localhost:8081` (catálogo `tiposDocumento` + JWT M2M).
   - `descargas-api` en `http://localhost:8082` (historial + URL).
   - Token no vacío en `sessionStorage` clave `ccb.certificados.accessToken` (las pruebas lo inyectan; no hay login de usuario en este ticket).
4. Credenciales/ Cognito y datos de prueba del entorno local según `specs/008-servicio-descargas/quickstart.md` y `specs/011-consulta-solicitudes/quickstart.md`.

## Setup

```powershell
cd frontend/portal-certificados
npm install
npm start
```

Abrir `http://localhost:4200/descargas` (o hub → Descarga). Proxy: ver contrato HTTP (8082 historial/URL, 8081 catálogo).

## Automated tests (TDD)

```powershell
cd frontend/portal-certificados
npm test
```

Esperado (specs **antes** del código productivo):

- Badge: mapeo de los ocho estados → clases `badge-*`; colores vía `--ccb-*`.
- `CatalogosService`: 200 → opciones `{ id, etiqueta }`; fallo → error, **cero** lista inventada.
- `CertificadosService`: con token → página mapeada (`totalElements`, filas); sin token → error 401; `obtenerUrlTemporal` → `{ url, expiraEn }`; 404/409 mapeados.
- Validación: tipo/número vacíos, charset, DV NIT `^[0-9]$` y ausencia de checksum; MUST NOT llamar historial.
- Reloj: `ahora >= expiraEn` → vencida sin HTTP; `ahora < expiraEn` → reutiliza URL.
- `DescargasComponent`: CA-12.2 vacío; CA-12.3 sin Descargar; N = total no page size; Descargar no abre pestaña; emitido→descargada en memoria; Regenerar URL sin nueva búsqueda; catálogo alimenta el `CcbSelect`.
- `CcbResultList`: índice usa `totalResultados` cuando se pasa.
- Specs existentes de shell/interceptores **siguen verdes**. El spec de maqueta “CTA Buscar no-op / sin lista” se **sustituye** por el flujo real.

Verificar que las specs **no** persisten la URL en `localStorage` / `sessionStorage`.

## Compilación

```powershell
cd frontend/portal-certificados
npx ng build --configuration production
```

Esperado: termina sin errores. Chunk de `descargas` sigue lazy (no en el bundle inicial de `/inicio`).

## Manual scenarios

### S1 — Carga de pantalla (US1 / US6 / SC-011 / SC-014)

1. Abrir `/descargas` **sin** stepper.
2. **Expect**: breadcrumb “Solicitudes › Descarga de certificados”, título y texto de 60 días, `CcbSelect` “Seleccione” con opciones iguales a `GET /api/v1/catalogos/tiposDocumento`, número, **sin** DV, CTA “Buscar”, Atrás.
3. Catálogo caído: aviso institucional; desplegable vacío; Buscar no consulta historial.

### S2 — Validación (US5 / SC-004)

1. Buscar con tipo en “Seleccione” o número vacío → tooltip de campo; **cero** llamadas a `/api/v1/solicitudes`.
2. Tipo NIT (`id` 2): aparece DV; DV vacío o `"12"` o `"A"` → tooltip; no llama historial.
3. Cédula con letras → tooltip. Pasaporte (`id` 5) acepta alfanumérico.
4. MUST NOT checksum NIT.

### S3 — Historial con resultados (US1 / US2 / SC-001 / SC-009)

1. Inyectar token. Documento con solicitudes en 60 días (mezcla de estados).
2. Buscar → índice “Se encontraron N…” con N = total (p. ej. 23), no 10.
3. Dos columnas; celda Solicitud con orden, fecha `dd/MM/yyyy`, tipo y matrícula.
4. Ocho estados con badge de color; PAGADA sin archivo = “Pagada — En proceso de generación” **sin** Descargar (SC-003).
5. Página 2 con “Siguiente” **sin** reingresar documento; N no cambia. MUST NOT numerador de páginas.
6. Hover/foco `--ccb-lista-hover`; en viewport estrecho, labels por celda y encabezado oculto.

### S4 — Vacío de negocio (SC-002)

Documento sin solicitudes en 60 días → exactamente el mensaje CA-12.2. **No** toast de error.

### S5 — Descarga y memoria (US3 / US4 / SC-005…008)

1. Fila CERTIFICADO_EMITIDO + archivo → “Descargar”.
2. Click → GET `/api/v1/descargas/url?archivo=…` → descarga en el cliente (no pestaña vacía, no visor).
3. La **misma fila** pasa a DESCARGADA **sin** nuevo GET de historial.
4. Segundo click antes de `expiraEn` → **cero** GET de URL (reutiliza).
5. Avanzar reloj de cliente (spec) o esperar `expiraEn` → “Regenerar URL” **sin** llamar a S3.
6. Regenerar → nuevo GET URL, misma fila, sin nueva búsqueda.
7. Archivo ausente (404) → CA-13.2; sin id ni nombre en pantalla; el botón “Descargar” **sigue** usable.
8. 409 → “El estado actual de la solicitud no permite generar la URL de descarga”; botón ya no usable en esa fila.

### S6 — Sesión (SC-010)

1. Sin `sessionStorage` token: Buscar o Descargar → 401 → `/login`.
2. MUST NOT modo anónimo. MUST NOT login MAUC en esta pantalla.

### S7 — Marca y a11y (US6 / SC-011 / SC-013)

1. Recorrer guía §6.3 y checklist §12: mismos bloques, copy legado, tokens `--ccb-*`, sin Material/pills.
2. Teclado, foco, contraste de badges AA.
3. Chrome, Edge, Firefox, Safari; escritorio y móvil.

## Notas

- Pad-15 del documento y pad-8 de matrícula son del **servicio**; el portal no los aplica.
- P95 < 3 s (SC-005) se valida en condiciones representativas (red local / staging), no como assert de Vitest.
- HU-17 (`/api/v1/certificadosOrden`) no forma parte de esta guía.
