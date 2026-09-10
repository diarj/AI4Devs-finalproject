# Quickstart — Validación del flujo estándar de solicitudes

**Feature**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14

Guía de escenarios ejecutables tras implementar TKT-032 a TKT-036. Sin código de producción embebido; detalle en [contracts/](./contracts/) y [data-model.md](./data-model.md).

## Prerrequisitos

- JDK 25, Gradle del monorepo, Docker (Testcontainers / Compose 004).
- SQL Server con tablas `sv_solicitante`, `sv_solicitud`, `sv_preliquidacion`, `sv_cotizaciones`, `sv_trazabilidad`, `dbo.certificados`, `ta_trazabilidad_api_notificarCertificados`, `ta_trazabilidad_api_devolverCertificados` (sin DDL de esta feature).
- Redis (locks de idempotencia, rate limit, cola de correo).
- Variables: `PAGOS_WSDL_URL`, `PUP_WSDL_URL` (solo afiliados; no se usa en este corte), `AWS_ENCRYPT_URL`, `PASARELA_BASE_URL`, `PASARELA_CALLBACK_SECRET`, SMTP, Cognito (`COGNITO_*`, `COGNITO_BACKOFFICE_CLIENT_ID`).
- Token M2M del **canal**, token de **backoffice**, y (para el callback) la prueba HMAC de pasarela. En local: mock `:8090` y `./deploy/scripts/local-cognito-token.sh` / `local-cognito-token.sh backoffice`.
- Dobles: WireMock para WCF Pagos (`RealizarLiquidacion` / `WcfInDtoEntidad`) y Lambda; GreenMail para SMTP. El stub CEA de TKT-003 permanece para afiliados, **no** para este POST.

## Escenario 1 — Tests automatizados (TDD / CI)

```bash
./gradlew :solicitudes:solicitudes-domain:test \
  :solicitudes:solicitudes-application:test \
  :solicitudes:solicitudes-infrastructure:test \
  :solicitudes:solicitudes-api:test
```

**Resultado esperado**: BUILD SUCCESSFUL; ArchUnit verde; máquina de estados y tope 100 en rojo→verde; JDBC IT: Pagos timeout deja solicitud GENERADA **sin** cotización; IT de doble clic en vuelo; MockMvc 201/400/422/409/401/403/503; GreenMail; rate limit cubre POST liquidación.

## Escenario 2 — Liquidación total > $0 (US1 / SC-001..006)

Con `solicitudes-api` en 8081 y Bearer del canal:

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  -H "Content-Type: application/json" \
  -H "X-Correlation-Id: qs-liq-1" \
  -d '{"matricula":"12345","esAfiliado":true,"solicitante":{"tipoDocumento":1,"numeroDocumento":"123","primerNombre":"Ana","primerApellido":"Perez","correo":"ana@ccb.org.co"},"lineas":[{"tipoCertificadoId":1,"idServicio":"01010101","cantidad":3}]}' \
  http://localhost:8081/api/v1/liquidaciones

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  -H "Content-Type: application/json" \
  -d '{"matricula":"12345","solicitante":{"tipoDocumento":1,"numeroDocumento":"123","primerNombre":"Ana","primerApellido":"Perez","correo":"usuario@"},"lineas":[{"tipoCertificadoId":1,"idServicio":"01010101","cantidad":1}]}' \
  http://localhost:8081/api/v1/liquidaciones

curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  -H "Content-Type: application/json" \
  -d '{"matricula":"12345","solicitante":{"tipoDocumento":1,"numeroDocumento":"123","primerNombre":"Ana","primerApellido":"Perez","correo":"ana@ccb.org.co"},"lineas":[{"tipoCertificadoId":1,"idServicio":"01010101","cantidad":101}]}' \
  http://localhost:8081/api/v1/liquidaciones
```

**Resultado esperado** ([api-flujo-estandar.md](./contracts/api-flujo-estandar.md)):

| Request | HTTP |
|---|---|
| Carrito válido, WCF Pagos total > 0 | 201; `solicitudId`, total, `numeroOrden`, `urlPasarela`; BD: solicitante + solicitud tipo 1 / servicio 10 + 1 línea + cotización + trazas 6 y 13; `fec_finalizacion` = 31-dic año en curso; matrícula enviada a Pagos = `00012345`; SOAP `ID_SERVICIO` del ítem = `01010101` |
| Lambda caída tras persistir | 201 **sin** `urlPasarela`; grafo 13; GET pago-url → 503 |
| Correo `usuario@` | 400 `VALIDACION`; **cero** WCF Pagos |
| 101 unidades | 422, mensaje exacto CA-03.2; **cero** WCF Pagos |
| WCF Pagos delay > 10 s | 503; **sin cotización**; solicitud GENERADA MAY permanecer |
| Sin Authorization | 401/403 |
| Dos POST idénticos concurrentes | Un `solicitudId`; un WCF Pagos |
| Mismo POST tras el 201 | Otro `solicitudId` |

## Escenario 3 — URL de pago, abandono y vencimiento (US2 / SC-007..010)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_CANAL" \
  http://localhost:8081/api/v1/solicitudes/$SOLICITUD_ID/pago-url
```

- 200 con URL que incluye `IdServicio=36` y token.
- Lambda caída: 503; grafo sigue 13; no hace falta reliquidar.
- Reloj de prueba con `fec_finalizacion` < hoy: 409, `La orden de pago ha expirado` (sin job previo).
- Cerrar el browser en la pasarela: no hay callback; al reconsultar, sigue 13.

Callback ([pasarela.md](./contracts/pasarela.md)):

```bash
curl -s -i -H "X-Pasarela-Firma: $FIRMA" \
  -H "Content-Type: application/json" \
  -d '{"solicitudId":'"$SOLICITUD_ID"',"numeroRecibo":"R-1"}' \
  http://localhost:8081/api/v1/pagos/confirmacion
```

- Firma válida: 200, recibo persistido.
- Reenvío válido: 200, un solo recibo.
- Firma mala: 401, sin cambio.
- JWT de canal **no** se exige (y no sustituye la firma).

## Escenario 4 — Pago en cero (US3 / SC-011)

Mismo POST de liquidación con stub WCF Pagos `TOTAL_LIQUIDACION=0`.

- 201, `confirmacionInmediata: true`, **sin** `urlPasarela`, PAGADA (recibo `"0"`).
- `esAfiliado` false u omitido: mismo 201 + log `ALERTA_PAGO_CERO_NO_AFILIADO` (sin correo/documento).
- `esAfiliado: true`: 201 **sin** esa alerta.
- Stub con total > 0 sin desglose de ítems: URL de pasarela; `unidadesCubiertas` / `unidadesConCosto` omitidos o nulos (el legado estándar no mapea `itemsLiquidados`).

## Escenario 5 — Notificación de PDF (US4 / SC-012..016)

Con token de **backoffice** y solicitud ya PAGADA:

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_BACKOFFICE" \
  -H "Content-Type: application/json" \
  -d '{"archivo":"cert.pdf","numeroOrden":88001,"fechaExpedicion":"2026-08-14T15:00:00-05:00","codigosVerificacion":["ABC123XYZ45678"]}' \
  http://localhost:8081/api/v1/solicitudes/$SOLICITUD_ID/estado
```

| Caso | Esperado |
|---|---|
| Válido | 200; grafo 9; fila en `dbo.certificados` con `fec_vencimiento` = expedición+60; correo en GreenMail |
| Reintento | 200; una sola traza 9; un solo correo; códigos no duplicados |
| Archivo `certpdf` (sin `.`) | 400 |
| Código de 13 chars | 400 |
| Orden inexistente | 404 |
| Sin recibo | 409 |
| Token de canal | 403 |
| Sin token | 401 |
| SMTP caído tras persistir | 200 de negocio; códigos y grafo 9 quedan; ítem en cola Redis |

MUST NOT invocarse `SCISP_InsertaCodigosVerificacion`.

## Escenario 6 — Devolución (US5 / SC-017..019)

```bash
curl -s -i -H "Authorization: Bearer $TOKEN_BACKOFFICE" \
  -H "Content-Type: application/json" \
  -d '{"motivo":"No se pudo generar"}' \
  http://localhost:8081/api/v1/solicitudes/$SOLICITUD_ID/devolucion
```

- PAGADA + motivo: 200, grafo 29, correo con el motivo, fila en `ta_trazabilidad_api_devolverCertificados`.
- Total > $0: log `ALERTA_REEMBOLSO` con orden, monto, fecha.
- Total $0: sin esa alerta.
- Estado 13 / 9 / VENCIDA: 409, `Solo se pueden devolver solicitudes en estado PAGADA`.
- `"motivo":"   "`: 400, `El motivo es obligatorio`.
- Segunda devolución: 200, una sola traza 29.

## Escenario 7 — Rate limit y auth transversal (SC-020, SC-021)

- Más de 100 req/s combinando GET inscritos + POST liquidaciones desde una IP → 429 `RATE_LIMIT_EXCEDIDO`.
- El callback y los PUT de backoffice **no** consumen el cupo.
- Redis de rate limit caído → las peticiones se atienden (fail-open).
