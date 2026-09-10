# Quickstart — Validación de la consulta de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

Guía de escenarios ejecutables tras implementar TKT-030, TKT-031 y TKT-037. Sin código de producción embebido; detalle en [contracts/](./contracts/) y [data-model.md](./data-model.md).

## Prerrequisitos

- JDK 25, Gradle del monorepo, Docker (Testcontainers / Compose 004).
- SQL Server con tablas `ta_clase_identificacion`, `ta_municipios`, `ta_Sede` (no se requieren tablas de formas de pago ni de opciones de búsqueda).
- Redis disponible (Compose o Testcontainer).
- Variables `INSCRITOS_REST_URL`, `TIENDA_WSDL_URL`, Cognito (`COGNITO_*`) y opcionalmente `COGNITO_BACKOFFICE_CLIENT_ID` / `COGNITO_BACKOFFICE_SCOPE` según `.env.example`.
- Token M2M del **canal** y, para invalidación, token de **backoffice**. En local: mock `:8090` y `./deploy/scripts/local-cognito-token.sh` / `local-cognito-token.sh backoffice`.
- Dobles: WireMock para REST Inscritos (y Tienda si no se usa el IT SOAP ya entregado).

## Escenario 1 — Tests automatizados (TDD / CI)

```bash
./gradlew :solicitudes:solicitudes-domain:test \
  :solicitudes:solicitudes-application:test \
  :solicitudes:solicitudes-infrastructure:test \
  :solicitudes:solicitudes-api:test
```

**Resultado esperado**: BUILD SUCCESSFUL; ArchUnit verde; formatters y `CatalogoWeb` en rojo→verde; WireMock IT de inscritos; JDBC IT de catálogos; MockMvc 400/200/403/503; rate limit IT.

## Escenario 2 — Búsqueda de inscritos (US1 / SC-001..005, SC-015)

Con `solicitudes-api` en 8081 y Bearer del canal:

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos?matricula=12345"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos?nit=ABC"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos?matricula=%20&nit="

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos?razonSocial=ACME&size=51"

curl -s -i \
  "http://localhost:8081/api/v1/inscritos?matricula=12345"
```

**Resultado esperado** ([api-consulta-solicitudes.md](./contracts/api-consulta-solicitudes.md)):

| Request | HTTP |
|---|---|
| Matrícula `12345` existente | 200; el registro recibió `00012345`; inscrito con campos CA-01.1 |
| Sin coincidencias | 200, `content: []`, mensaje CA-01.2 |
| NIT con letras | 400, mensaje CA-01.5, **cero** POST al registro |
| Solo espacios / sin criterios | 400, **cero** POST |
| `size=51` | 400, **cero** POST |
| Sin Authorization | 401/403 |
| Registro caído (WireMock delay > 5 s) | 503, mensaje CA-01.4, log con `correlationId` |

## Escenario 3 — Catálogo de certificados (US2 / SC-006..009, SC-013)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos/12345/certificados"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/inscritos/99999999/certificados"
```

**Resultado esperado**:

- Matrícula activa: 200 con tipos que **no** incluyen IDs 8, 13, 14, 19–28; cada ítem tiene nombre, descripción y precio.
- Proponente 2800/2802: además **sin** ID 7.
- Otro estado: ID 7 presente si Tienda lo ofrece.
- Matrícula inexistente: 200, `tipos: []`, mensaje CA-02.4, **cero** llamadas a Tienda.
- Registro caído: 503 CA-01.4, **cero** llamadas a Tienda.
- Tienda caída (inscrito ya resuelto): 503 CA-02.3 (`El servicio no está disponible en este momento. Intente más tarde.`), no se continúa, no se filtra `TiendaWS`.
- Segunda llamada inmediata a la misma matrícula resuelta: 200 desde caché (cero registro, cero Tienda).
- Redis de certificados caído: 200 como MISS (sí registro/Tienda si aplican); no 5xx solo por caché.

## Escenario 4 — Catálogos institucionales (US3 / SC-010, SC-011)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/tiposDocumento"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/tiposDocumento"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/formasPago"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/opcionesBusquedaEspecial"

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/desconocido"

curl -s -i -X DELETE -H "Authorization: Bearer $TOKEN_CANAL" \
  "http://localhost:8081/api/v1/catalogos/cache"

curl -s -i -X DELETE -H "Authorization: Bearer $TOKEN_BACKOFFICE" \
  "http://localhost:8081/api/v1/catalogos/cache"
```

**Resultado esperado**: primer GET `tiposDocumento` 200 desde `ta_*`; segundo desde caché (JDBC no se invoca dos veces); `formasPago` 200 con 1 Presencial y 2 Electrónico (**cero** JDBC); `opcionesBusquedaEspecial` 200 con 4 ítems y **sin** Proponente; tipo desconocido → 404; DELETE con token de canal (con o sin `solicitudes.admin`) → 403 y caché intacta; DELETE con `client_id` backoffice → 204 y el siguiente GET JDBC vuelve a la tabla. Redis caído → GET sigue 200.

## Escenario 5 — Rate limit (SC-014)

Ráfaga > 100 req/s desde una IP a los GET de negocio → 429 + `error.code` = `RATE_LIMIT_EXCEDIDO` + mensaje `Demasiadas solicitudes; reintente más tarde` (+ `Retry-After: 1`); otra IP no afectada; `/health` y DELETE cache no consumen el cupo; Redis del limitador caído → las peticiones siguen atendidas (fail-open).
