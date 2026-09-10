# Quickstart — Validación del servicio de descargas

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

Guía de escenarios ejecutables tras implementar TKT-020..022 (+ rate limit). Sin código de producción embebido; detalle en [contracts/](./contracts/).

## Prerrequisitos

- JDK 25, Gradle del monorepo, Docker (Testcontainers / Compose 004).
- SQL Server con tablas `sv_*`, `ta_estado_grafo` y `dbo.certificados` (005 aplicada para certificados).
- Redis disponible (Compose o Testcontainer).
- S3 o LocalStack; variables `AWS_*` / `aws.s3.*` / Cognito según `.env.example`.
- Token M2M Cognito de prueba, o mock local en `:8090` (`deploy/docker/docker-compose.oauth2-mock.yml` + `deploy/scripts/local-cognito-token.sh`).
- Datos de prueba:
  - Solicitante con solicitudes dentro y fuera de 60 días (`America/Bogota`), servicios 10/19/20.
  - Una solicitud CERTIFICADO_EMITIDO con `archivo` presente en el bucket.
  - Una solicitud PAGADA sin `archivo`.
  - Filas en `dbo.certificados` con `num_recibo` conocido.

## Escenario 1 — Tests automatizados (TDD / CI)

```bash
./gradlew :descargas:descargas-application:test \
  :descargas:descargas-infrastructure:test \
  :descargas:descargas-api:test \
  :shared:shared-contracts:test
```

**Resultado esperado**: BUILD SUCCESSFUL; ArchUnit verde; IT JDBC/S3/Redis y MockMvc según plan.

## Escenario 2 — Historial (US1 / SC-001..005)

Con `descargas-api` en 8082 y Bearer token:

```bash
curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/solicitudes?tipoDocumento=1&numeroDocumento=123456789"

curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/solicitudes?tipoDocumento=1&numeroDocumento="

curl -s -i \
  "http://localhost:8082/api/v1/solicitudes?tipoDocumento=1&numeroDocumento=123456789"
```

**Resultado esperado** ([api-descargas.md](./contracts/api-descargas.md)):

| Request | HTTP |
|---|---|
| Documento con historial reciente | 200, página con ítems ≤ 60 días, orden desc |
| Documento sin historial | 200, `content: []` + `mensaje` CA-12.2 |
| Params vacíos | 400 |
| Sin Authorization | 401/403 |
| Ítem **PAGADA** sin archivo | sin descarga; estado legible “En proceso de generación” |
| `fechaSolicitud` | ISO-8601 con offset Bogotá |

## Escenario 3 — URL pre-firmada (US2 / SC-006..008)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/descargas/url?archivo=Sol_12345_67890.zip"

curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/descargas/url?archivo=NO_EXISTE.zip"
```

**Resultado esperado**: 200 con `url` + `expiraEn` ISO-8601 con offset; solicitud pasa a DESCARGADA (primera vez) con trazabilidad; regenerar con mismo `archivo` → 200 sin exigir nueva transición; archivo ausente → 404 + alerta/log; estado no permitido → **409** `CONFLICTO_ESTADO`; sin stream binario en la respuesta.

## Escenario 4 — Certificados por orden (US3 / SC-009)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/certificadosOrden?numOrden=ORD1234567"

curl -s -i -H "Authorization: Bearer $TOKEN" \
  "http://localhost:8082/api/v1/certificadosOrden"
```

**Resultado esperado**: 200 con lista `{codVerificacion, cntVerificaciones, cntVerificados}`; orden vacía → `[]`; sin `numOrden` → 400.

## Escenario 5 — Rate limit (US4 / SC-011)

Desde la misma IP, ráfaga > 100 req/s mezclando historial + URL + orden (IT `RateLimitIntegrationTest`).

**Resultado esperado**: a partir del request 101 → 429 con `Retry-After: 1`. Otra IP no afectada. Con Redis detenido: requests pasan (fallback permisivo) + log de incidente ([rate-limit.md](./contracts/rate-limit.md)). Health no cuenta en el cupo.

## Referencias

- Spec: [spec.md](./spec.md)
- Plan / research: [plan.md](./plan.md), [research.md](./research.md)
- Modelo app: [data-model.md](./data-model.md)
- Errores: [contracts/error-mapping.md](./contracts/error-mapping.md)
