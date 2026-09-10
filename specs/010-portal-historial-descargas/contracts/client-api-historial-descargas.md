# Contract: Cliente HTTP — historial, URL temporal y catálogo de tipos

**Feature**: `010-portal-historial-descargas` | **Date**: 2026-08-14

Contrato de **consumo** desde `portal-certificados`. Servidor canónico:

- Historial y URL: [api-descargas.md](../../008-servicio-descargas/contracts/api-descargas.md), [error-mapping.md](../../008-servicio-descargas/contracts/error-mapping.md)
- Catálogo: [api-consulta-solicitudes.md](../../011-consulta-solicitudes/contracts/api-consulta-solicitudes.md) (`GET /api/v1/catalogos/{tipo}`)
- Sesión / interceptores: [client-http.md](../../009-portal-certificados/contracts/client-http.md) — **reutilizar, no reimplementar**

Esta feature **no** publica API.

## Base

- `apiBaseUrl` de environment (dev: `''` → relativo `/api/...` vía proxy).
- Envelope `ApiResponse<T>`: el cliente desenvuelve `data`. MUST NOT mostrar `correlationId` ni stack.
- Headers (interceptores 009): `Authorization: Bearer {token}` si hay sesión; `X-Correlation-Id` de sesión de página.
- HttpClient **solo** en `CatalogosService` y `CertificadosService`.

## Proxy de desarrollo

Reemplazar `proxy.conf.json` por `proxy.conf.js` (array). `angular.json` → `proxyConfig: "proxy.conf.js"`.

```javascript
module.exports = [
  {
    context: (pathname) =>
      pathname === '/api/v1/solicitudes' || pathname.startsWith('/api/v1/descargas'),
    target: 'http://localhost:8082',
    secure: false,
    changeOrigin: true,
  },
  {
    context: '/api',
    target: 'http://localhost:8081',
    secure: false,
    changeOrigin: true,
  },
];
```

| Pathname | Destino |
|---|---|
| `/api/v1/solicitudes` (sin segmentos extra) | `descargas-api` :8082 |
| `/api/v1/descargas/**` | `descargas-api` :8082 |
| `/api/v1/catalogos/**` | `solicitudes-api` :8081 |
| `/api/v1/solicitudes/{id}/…` | `solicitudes-api` :8081 (no coincide el primer contexto) |

MUST NOT relajar CORS en el SPA. Prod: gateway institucional; fuera del alcance de implementación de este ticket.

## Operaciones

### 1. Catálogo de tipos de identificación

```http
GET {apiBaseUrl}/api/v1/catalogos/tiposDocumento
```

- Cuándo: al cargar `/descargas`.
- Éxito (`200`): opciones del `CcbSelect` = `data[]` `{ id, etiqueta }`. Valor enviado al historial = `id`.
- MUST NOT llamar otros `{tipo}` (`municipios`, `sedes`, `formasPago`, `opcionesBusqueda`, `opcionesBusquedaEspecial`).
- MUST NOT inventar una lista fija si falla.

| HTTP | Acción UI |
|---|---|
| 200 | Rellena el desplegable; placeholder “Seleccione” |
| 401 | Interceptor → `/login` |
| 503 | Toast interceptor |
| 404 / 429 / red / 5xx | Aviso institucional; desplegable vacío; MUST NOT consultar historial |

### 2. Historial paginado

```http
GET {apiBaseUrl}/api/v1/solicitudes?tipoDocumento={id}&numeroDocumento={numero}&page={page}&size=10
```

- Cuándo: “Buscar” con formulario válido, o cambio de página con el último criterio exitoso.
- Query: `tipoDocumento` = id numérico del catálogo (string); `numeroDocumento` = texto del usuario (sin DV, sin pad); `page` 0-based; `size=10`.
- MUST NOT enviar dígito de verificación, fechas ni matrícula.

| HTTP / cuerpo | Acción UI |
|---|---|
| 200 `totalElements > 0` | Lista; índice N = `totalElements`; filas = `content` |
| 200 `totalElements === 0` | Copy CA-12.2 (preferir `data.mensaje` si presente) — **no** error técnico |
| 400 | `ErrorMessage` amigable; sin pila |
| 401 | Interceptor → `/login` |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” (o `error.message` si coincide) |
| 503 | Toast interceptor |
| Red / 5xx | Aviso institucional |

Mapeo mínimo de cada ítem de `content` → fila de vista: ver [data-model.md](../data-model.md). Fechas ISO con offset → `dd/MM/yyyy`.

MUST NOT: recalcular 60 días; llamar este recurso si el formulario es inválido o el catálogo no cargó.

### 3. URL temporal

```http
GET {apiBaseUrl}/api/v1/descargas/url?archivo={nombre}
```

- Cuándo: “Descargar” **sin** URL vigente en la fila, o “Regenerar URL”.
- `archivo` = `sv_cotizaciones.archivo` ya expuesto en el historial (query-encoded).
- MUST NOT llamar si `archivo` está vacío.
- MUST NOT llamar para **detectar** expiración (eso es el reloj local).
- MUST NOT pedir el binario.

| HTTP | Acción UI |
|---|---|
| 200 `{ url, expiraEn }` | Guardar en la fila; `iniciarDescarga(url, archivo)`; si estado era CERTIFICADO_EMITIDO → DESCARGADA en memoria |
| 400 | Mensaje amigable |
| 401 | Interceptor → `/login` |
| 404 `ARCHIVO_NO_ENCONTRADO` | “El archivo no está disponible temporalmente”. MUST NOT mostrar `solicitudId` ni `archivo`. MUST conservar el botón “Descargar” (reintento). MUST NOT tratar como 409 ni como expiración |
| 409 `CONFLICTO_ESTADO` | “El estado actual de la solicitud no permite generar la URL de descarga” (o `error.message` si coincide); `disponibleParaDescarga = false` en esa fila |
| 429 | `ErrorMessage` “Demasiadas solicitudes; reintente más tarde” (o `error.message` si coincide) |
| 503 | Toast interceptor |

Reutilizar URL en memoria si `ahora < expiraEn`. Si `ahora >= expiraEn`, CTA “Regenerar URL” (mismo `archivo`, sin nueva búsqueda).

## Prohibiciones del cliente

- MUST NOT `GET /api/v1/certificadosOrden`.
- MUST NOT `window.open` ni pestaña vacía.
- MUST NOT HttpClient contra S3 ni contra el binario del API.
- MUST NOT persistir `url` fuera de la memoria de la fila.
- MUST NOT loguear PII, token ni URL pre-firmada completa.
- MUST NOT configurar CORS.
- MUST NOT reimplementar interceptores, guarda, correlation id ni `NotificationService`.
