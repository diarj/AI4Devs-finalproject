---
description: "Task list for feature implementation"
---

# Tasks: Flujo estándar de liquidación, pago, emisión y devolución

**Input**: Design documents from `specs/012-flujo-estandar-solicitudes/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-042 + plan Technical Context). Ciclo Red → Green → Refactor por capa: domain → application (Mockito) → JDBC IT → WireMock IT → GreenMail IT → MockMvc → concurrencia. Cobertura ≥ 80 % en `solicitudes-domain`. Sin MAUC, afiliados servicio 4, SHD, especiales, depósitos, portal, JPA ni DDL/Liquibase.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1–US5)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- Domain (Java puro): `solicitudes/solicitudes-domain/`
- Application (Java puro + ports): `solicitudes/solicitudes-application/`
- Infrastructure (JDBC/SOAP/Redis/SMTP/Lambda): `solicitudes/solicitudes-infrastructure/`
- API (controllers + Spring Boot): `solicitudes/solicitudes-api/`
- Shared: `shared/shared-kernel/`, `shared/shared-auth/` (JWKS/issuer/CORS **no** se reabren)
- Catálogo: `gradle/libs.versions.toml`
- Contratos: `specs/012-flujo-estandar-solicitudes/contracts/`

Paquete raíz: `co.org.ccb.certificados.solicitudes`. Handlers Java puro cableados como `@Bean` en `SolicitudesConfig` (espejo 011). Reutilizar `PupLiquidacionPort.realizarLiquidacion(36L, …)` y `MatriculaFormatter` — **no** reescribir PUP ni WCF. Reutilizar audiencia opt-in de backoffice (`security.cognito.backoffice-client-id`).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Añadir mail/GreenMail y parametrizar YAML nuevo (timeout Lambda, pasarela, CB `encriptacion`, TTL de idempotencia). El microservicio `solicitudes-api` (8081), JDBC, Redis, Bucket4j, Cognito y `PupSoapAdapter` ya existen (specs 003/011).

- [X] T001 Crear `docs/adr/ADR-0006-dependencias-smtp-flujo-estandar.md` (si aún no está versionada) y declarar en `gradle/libs.versions.toml` el alias `spring-boot-starter-mail` (BOM Spring Boot, sin versión explícita) y `greenmail-junit5` (`com.icegreen:greenmail-junit5` 2.1.x Jakarta) según esa ADR
- [X] T002 [P] Actualizar `solicitudes/solicitudes-infrastructure/build.gradle.kts`: `implementation` `spring-boot-starter-mail`; `testImplementation` GreenMail JUnit 5 (IT de correo CA-15.4 / CA-16.1)
- [X] T003 [P] Actualizar `solicitudes/solicitudes-api/build.gradle.kts` con `spring-boot-starter-mail` si el worker `@Scheduled` de reintento vive en el contexto de la app; no duplicar GreenMail si los IT SMTP quedan en infrastructure
- [X] T004 Completar placeholders **sin secretos** en `solicitudes/solicitudes-api/src/main/resources/application.yml` y `.env.example`: `integrations.aws-encrypt.timeout-ms` (default 2000), `integrations.pasarela.base-url` (`PASARELA_BASE_URL`), CB Resilience4j instancia `encriptacion` (espejo COUNT_BASED de 5 fallos de `pup`), `solicitudes.idempotencia.lock-ttl` (30s) y `result-ttl` (10s), `spring.mail.host/port/username/password` solo `${SPRING_MAIL_*}` / `${SMTP_*}`; documentar `PASARELA_CALLBACK_SECRET` vacío en `.env.example`

**Checkpoint**: `./gradlew :solicitudes:solicitudes-api:dependencies` resuelve mail; YAML lista timeouts/CB/idempotencia/pasarela sin secretos en claro.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Dominio compartido (carrito, fecha 31-dic, máquina de estados, mensajes CA), ports de persistencia/idempotencia y extracción de `BackofficeAccess`. **Sin** controllers de liquidación/pago/emisión/devolución. **Bloquea** US1–US5.

**⚠️ CRITICAL**: No iniciar US1–US5 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

- [X] T005 [P] Unit test Red `MensajesFlujoEstandarTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/MensajesFlujoEstandarTest.java`: constantes exactas CA-03.2 (`El máximo de certificados por transacción es 100`), CA-10.4 (`La orden de pago ha expirado`), CA-16.2 (`Solo se pueden devolver solicitudes en estado PAGADA`), CA-16.3 (`El motivo es obligatorio`) y FR-043 (`Demasiadas solicitudes; reintente más tarde`) — falla hasta T011
- [X] T006 [P] Unit test Red `FechaLimitePagoTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/FechaLimitePagoTest.java`: 31-dic del año de creación en zona `America/Bogota`; `estaVencida(hoy)` verdadero solo si fecha calendario < hoy Bogotá; una PAGADA el 31-dic no se considera vencida el 1-ene — falla hasta T012
- [X] T007 [P] Unit test Red `CarritoTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/CarritoTest.java`: vacío → `FormatoInvalidoException`; cantidad ≤ 0 → `FormatoInvalidoException`; consolidar líneas del mismo `tipoCertificadoId` (sumar cantidades) **antes** del tope; 100 unidades válidas; 101+ → `ReglaNegocioException` con texto CA-03.2; tope = suma de cantidades, no número de tipos — falla hasta T013
- [X] T008 [P] Unit test Red `SolicitanteTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/SolicitanteTest.java`: correo obligatorio y formato válido; ausente/`usuario@` → `FormatoInvalidoException`; segundo nombre/apellido/teléfono/dirección opcionales — falla hasta T014
- [X] T009 Unit test Red `SolicitudTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/SolicitudTest.java`: `generar()` → grafo 6; `generarOrdenPago()` → grafo 13; `registrarPago(recibo)` solo desde ORDEN_PAGO_GENERADA; ya PAGADA → no-op; `estaVencida(hoy)` es consulta (no muta ni inserta grafo); `marcarVencida()` **no existe**; `registrarPagoEnCero()` solo con total 0 y orden ya generada; `marcarCertificadoGenerado()` solo desde PAGADA (ya emitida → no-op); `devolver(motivo)` solo desde PAGADA (ya 29 → no-op; motivo blanco → excepción con CA-16.3); transiciones inválidas → `ConflictoEstadoException`; MUST NOT implementar CREADA ni DESCARGADA — falla hasta T016
- [X] T010 Unit test Red `BackofficeAccessTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/BackofficeAccessTest.java`: `client_id` == `COGNITO_BACKOFFICE_CLIENT_ID` → permitido; token de canal → denegado; propiedad vacía → denegado fail-closed; scope `solicitudes.admin` no es regla OR — falla hasta T017

### Implementation foundational

- [X] T011 Crear `MensajesFlujoEstandar` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/MensajesFlujoEstandar.java`; Green T005
- [X] T012 Implementar `FechaLimitePago` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/FechaLimitePago.java`; Green T006
- [X] T013 Crear `LineaCarrito` y `Carrito` (consolidar por tipo, tope 100) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/`; Green T007
- [X] T014 Crear `Solicitante` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/Solicitante.java`; Green T008
- [X] T015 [P] Crear `Cotizacion` (recibo vacío = no PAGADA; recibo `"0"` = pago en cero; `archivo` nulo hasta emisión; estado 4 Proceso / 6 Aprobada) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/Cotizacion.java` según `data-model.md`
- [X] T016 Crear `EstadoSolicitud` (GENERADA/ORDEN_PAGO_GENERADA/PAGADA/CERTIFICADO_EMITIDO/DEVUELTA; VENCIDA **derivada**) y `Solicitud` (`TipoSolicitud=1`, `id_servicio_neg_virtual=10`, matrícula pad-8 vía `MatriculaFormatter` **antes** de PUP) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/`; Green T009
- [X] T017 Extraer `BackofficeAccess` desde la comprobación de `CatalogosController` a `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/BackofficeAccess.java`; refactorizar `CatalogosController.java` para reutilizarlo **sin** cambiar semántica DELETE; **no** reabrir JWKS/issuer/CORS de `shared-auth`; Green T010
- [X] T018 [P] Crear ports Java puro `SolicitudPersistenciaPort` y `IdempotenciaLiquidacionPort` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/` (nombres de negocio; el handler **no** lleva `@Transactional`)
- [X] T019 Confirmar que `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/ArchitectureTest.java` sigue verde (domain/application sin Spring ni infrastructure) y que `ConsultaExceptionHandler` + `GlobalExceptionHandler` ya mapean `FormatoInvalidoException`→400, `ReglaNegocioException`→422, `ConflictoEstadoException`→409, `RecursoNoEncontradoException`→404, integraciones→502/503 — **no** ampliar `shared-kernel`

**Checkpoint**: Máquina de estados, tope 100, fecha 31-dic, mensajes CA y audiencia backoffice reutilizable. User stories pueden empezar.

---

## Phase 3: User Story 1 - Liquidar un carrito de certificados estándar (Priority: P1) 🎯 MVP

**Goal**: `POST /api/v1/liquidaciones` (JWT canal) liquida contra PUP `servicioId=36`, `TipoSolicitud=1`, `id_servicio_neg_virtual=10`. Validaciones **antes** de PUP. Persistencia atómica JDBC (solicitante + solicitud + 1 línea por tipo + cotización + trazas 6 y 13). Idempotencia **solo en vuelo**. Respuesta 201 con `solicitudId`, total, `numeroOrden`, `fechaLimitePago`. URL de pasarela MAY omitirse aquí (US2 la completa). MUST NOT usar servicio 4/34/35 ni MAUC.

**Independent Test**: Carrito válido + solicitante con correo → 201, filas en `sv_solicitante`/`sv_solicitud`/`sv_preliquidacion`/`sv_cotizaciones`/`sv_trazabilidad` (6 luego 13), matrícula a PUP = pad-8, `fec_finalizacion` = 31-dic año en curso. 101 unidades → 422 CA-03.2 y **cero** PUP. Correo `usuario@` → 400 y cero PUP. PUP timeout → 503 y **cero** filas del intento. Doble POST idéntico en vuelo → un `solicitudId` y un PUP. Mismo POST tras el 201 → orden nueva. Sin JWT → 401/403 (quickstart Escenario 2 / SC-001..006).

### Tests for User Story 1 (TDD) ⚠️

> **NOTE: Escribir tests FIRST; deben FALLAR antes de implementar dominio/handlers.**

- [X] T020 [P] [US1] Extender IT `PupSoapAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PupSoapAdapterIT.java` (+ fixture XML parseable, p. ej. `numeroSolicitudOrden` numérico; el fixture `ORD-0001` de TKT-003 permanece para el corte 003): mapear `itemsLiquidados` (`DetallesPreliquidacionDTO`: cantidad, `totalLiquidacion`, `idServicio`, valorUnitario); orden no numérica → `IntegracionFaultException`; **siempre** `realizarLiquidacion(36L, …)` — Red hasta T026
- [X] T021 [P] [US1] Unit test `LiquidarSolicitudHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/LiquidarSolicitudHandlerTest.java`: matrícula `12345` → PUP con `00012345`; correo inválido / carrito vacío / cantidad ≤ 0 → `FormatoInvalidoException` **antes** de PUP; 101 unidades tras consolidar → `ReglaNegocioException` CA-03.2 antes de PUP; 100 exactos sí liquida; PUP timeout → no persistir; éxito total > $0 → persistir en un acto (grafo 6+13, cotización estado 4); lock en vuelo → mismo `solicitudId` sin segundo PUP; tras éxito el result TTL no reutiliza orden — Red hasta T027
- [X] T022 [P] [US1] IT JDBC `JdbcSolicitudRepositoryIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/JdbcSolicitudRepositoryIT.java` (Testcontainers SQL Server): INSERT `sv_solicitante` (KeyHolder), `sv_solicitud` (tipo 1, servicio 10, pad-8, `fec_finalizacion` 31-dic), **una** `sv_preliquidacion` por tipo, `sv_cotizaciones` (`num_cotizacion` int), `sv_trazabilidad` 6 luego 13; rollback si falla un paso → **cero** huérfanos; MUST NOT invocar `Insertar_svSolicitante` / `Insertar_svSolicitud` / `Insertar_svCotizaciones` / `Insertar_sv_trazabilidad` / `Insertar_svPreliquidacion`; MUST NOT copiar `id_solicitante` a `num_cliente` — Red hasta T028
- [X] T023 [P] [US1] Test `RedisIdempotenciaAdapterTest` (Redis Testcontainer o mock) en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisIdempotenciaAdapterTest.java`: clave SHA-256 canónica `{tipoDoc, numDoc, correo, matricula8, líneas ordenadas}`; `SET NX` lock TTL 30 s + result TTL 10 s; Redis caído → lock in-process + WARN, no rechaza liquidación — Red hasta T029
- [X] T024 [US1] MockMvc `LiquidacionesControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/LiquidacionesControllerTest.java`: 201 envelope `ApiResponse` según `contracts/api-flujo-estandar.md`; 400 correo/carrito; 422 CA-03.2; 401/403 sin JWT; 503 PUP timeout; Jakarta `@Email`/`@NotBlank` en borde; MUST NOT exigir MAUC — Red hasta T030

### Implementation for User Story 1

- [X] T025 [P] [US1] Extender `LiquidacionResult` (y record de ítem liquidado) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/LiquidacionResult.java` con líneas institucionales; si `itemsLiquidados` nulo/vacío → lista vacía (no inventar `unidadesCubiertas`/`unidadesConCosto`)
- [X] T026 [US1] Mapear `itemsLiquidados` y parsear `numsolicitudOrden` a int en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PupSoapAdapter.java`; PUP **antes** de abrir TX JDBC; Green T020
- [X] T027 [US1] Crear `LiquidarSolicitudCommand` + `LiquidarSolicitudHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`: validar → lock idempotencia → `realizarLiquidacion(36L, …)` → persistir → escribir result → liberar lock; handler Java puro (sin `@Transactional`); Green T021
- [X] T028 [US1] Implementar `JdbcSolicitudRepository` (`NamedParameterJdbcTemplate` + `@Transactional` **en infrastructure**) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/JdbcSolicitudRepository.java`; Green T022
- [X] T029 [US1] Implementar `RedisIdempotenciaAdapter` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisIdempotenciaAdapter.java` según `contracts/idempotencia.md`; Green T023
- [X] T030 [US1] Crear `LiquidacionesController` `POST /api/v1/liquidaciones` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/LiquidacionesController.java`; registrar `@Bean` del handler en `SolicitudesConfig.java`; JWT canal (Resource Server existente); HTTP 201; Green T024
- [X] T031 [US1] IT de concurrencia de doble clic en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/LiquidacionIdempotenciaIT.java`: dos threads mismo payload, primera aún sin responder → un `solicitudId` y un PUP; POST posterior al 201 → otro `solicitudId` (SC-005)
- [X] T032 [US1] Timer Micrometer de liquidación (P95 < 10 s, SC-006 / RNF-02) y logs JSON con `correlationId` **sin** documento/NIT/correo/tokens en `LiquidarSolicitudHandler` / `JdbcSolicitudRepository` / `PupSoapAdapter`

**Checkpoint**: MVP US1 — liquidación estándar atómica, idempotente en vuelo, sin pasarela todavía.

---

## Phase 4: User Story 2 - Pagar la orden por la pasarela electrónica (Priority: P1)

**Goal**: `GET /api/v1/solicitudes/{id}/pago-url` (JWT canal) encripta `solicitudId` (Lambda ≤ 2 s, CB `encriptacion`) y arma URL con `IdServicio=36`. `POST /api/v1/pagos/confirmacion` autentica con HMAC de pasarela (cadena local `permitAll`, **no** Cognito). Callback válido → PAGADA (recibo + cotización 6, **sin** nueva traza de grafo). Reenvío válido sobre ya PAGADA → 200 idempotente. VENCIDA derivada (`fecha límite < hoy`) → 409 CA-10.4 sin job diario. Lambda caída → 503, grafo 13 intacto.

**Independent Test**: Orden liquidada total > $0 → URL con `IdServicio=36` y token; Lambda caída → 503 y sigue grafo 13; `fec_finalizacion` < hoy → 409 `La orden de pago ha expirado`; callback firma válida → PAGADA; reenvío → 200 sin duplicar recibo; firma mala → 401; JWT canal no sustituye la firma; abandono (sin callback) permanece grafo 13 (quickstart Escenario 3 / SC-007..010).

**Depends on**: solicitud persistida en grafo 13 (US1). Puede usar fixtures JDBC de orden sin pasar por POST liquidación en los tests de callback.

### Tests for User Story 2 (TDD) ⚠️

- [X] T033 [P] [US2] Unit test `ObtenerUrlPagoHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/ObtenerUrlPagoHandlerTest.java`: grafo 13 vigente → `EncriptacionPort.proteger` + URL; vencida → `ConflictoEstadoException` CA-10.4 **sin** Lambda; ya PAGADA/emitida/devuelta → 409; Lambda timeout → `IntegracionTimeoutException` y estado intacto; inexistente → `RecursoNoEncontradoException` — Red hasta T041
- [X] T034 [P] [US2] IT WireMock `EncriptacionRestClientIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/rest/EncriptacionRestClientIT.java`: HTTPS a `AWS_ENCRYPT_URL`, timeout 2 s, CB `encriptacion` (5 fallos); delay > 2 s / 5xx / CB abierto → excepción de integración; secreto/token solo por env — Red hasta T039
- [X] T035 [P] [US2] Unit test `ConfirmarPagoHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/ConfirmarPagoHandlerTest.java`: firma inválida no llega al handler (se prueba en controller); grafo 13 vigente → recibo + estado 6, **cero** traza nueva; ya PAGADA → no-op (no reescribe recibo ni estado de cotización); vencida → CA-10.4; inexistente → 404 — Red hasta T045
- [X] T036 [P] [US2] Unit test `HmacPasarelaAutenticidadAdapterTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/pasarela/HmacPasarelaAutenticidadAdapterTest.java`: HMAC-SHA256 del cuerpo crudo con `PASARELA_CALLBACK_SECRET`; firma ausente/incorrecta → rechazo; log sin PII — Red hasta T043
- [X] T037 [P] [US2] MockMvc `PagoControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/PagoControllerTest.java`: GET pago-url 200 con `urlPasarela`; 409 CA-10.4; 503 Lambda; 401/403 sin JWT; envelope según contrato — Red hasta T042
- [X] T038 [US2] MockMvc `PasarelaCallbackControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/PasarelaCallbackControllerTest.java`: POST `/api/v1/pagos/confirmacion` **sin** JWT; firma válida 200; reenvío 200 idempotente; firma mala 401 sin cambio; vencida 409 CA-10.4; 404; JWT de canal **no** se exige ni sustituye la firma; documentar cabecera/query reales en el fixture (p. ej. `X-Pasarela-Firma`) — Red hasta T046

### Implementation for User Story 2

- [X] T039 [US2] Crear `EncriptacionPort` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/EncriptacionPort.java` e implementar `EncriptacionRestClient` (RestClient, timeout `integrations.aws-encrypt.timeout-ms`, CB `encriptacion`) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/rest/EncriptacionRestClient.java`; Green T034
- [X] T040 [US2] Implementar `PasarelaPagoUrlBuilder` (`{PASARELA_BASE_URL}?IdServicio=36&{paramId}={token}`; `IdServicio=36` constante de dominio **no** parametrizable a 4/34/35; host no hardcodeado) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/pasarela/PasarelaPagoUrlBuilder.java`
- [X] T041 [US2] Crear `ObtenerUrlPagoQuery` + `ObtenerUrlPagoHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; Green T033
- [X] T042 [US2] Crear `PagoController` `GET /api/v1/solicitudes/{id}/pago-url` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/PagoController.java`; registrar bean en `SolicitudesConfig.java`; Green T037
- [X] T043 [US2] Crear `PasarelaAutenticidadPort` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/PasarelaAutenticidadPort.java` e implementar `HmacPasarelaAutenticidadAdapter` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/pasarela/HmacPasarelaAutenticidadAdapter.java`; Green T036
- [X] T044 [US2] Crear `PasarelaCallbackSecurityConfig` (`@Order(HIGHEST_PRECEDENCE)`, `securityMatcher` **solo** `/api/v1/pagos/confirmacion`, `permitAll`) en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/PasarelaCallbackSecurityConfig.java`; MUST NOT tocar JWKS/issuer/CORS de `shared-auth`
- [X] T045 [US2] Crear `ConfirmarPagoCommand` + `ConfirmarPagoHandler` y método JDBC de recibo (`num_recibo_pago` + `estado=6`) en `JdbcSolicitudRepository.java`; Green T035
- [X] T046 [US2] Crear `PasarelaCallbackController` `POST /api/v1/pagos/confirmacion` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/PasarelaCallbackController.java`; registrar beans; Green T038
- [X] T047 [US2] Tras persistir liquidación total > $0 en `LiquidarSolicitudHandler`, intentar armar `urlPasarela`; si Lambda falla, **omitir** el campo (orden ya en grafo 13); el canal reintenta GET pago-url (CA-10.3). MUST NOT meter la Lambda dentro de la TX JDBC

**Checkpoint**: US1 + US2 — cobro por pasarela y VENCIDA derivada sin job.

---

## Phase 5: User Story 3 - Registrar pago en cero cuando el total es $0 (Priority: P1)

**Goal**: Si PUP `totalLiquidacion == 0`, el **mismo acto** de liquidación registra recibo `"0"`, cotización 6, `confirmacionInmediata: true` y **sin** URL ni Lambda. `esAfiliado=false` o ausente → alerta `ALERTA_PAGO_CERO_NO_AFILIADO` (sin PII), no bloquea. `esAfiliado=true` → sin esa alerta. Total > $0 con desglose PUP → retransmitir `unidadesCubiertas`/`unidadesConCosto` (cantidad con `totalLiquidacion==0` vs `>0`); sin `itemsLiquidados` → omitir/nulos, no inventar. MUST NOT liquidar servicio 4 ni consultar el registro mercantil para la alerta.

**Independent Test**: Stub PUP total 0 → 201 PAGADA sin `urlPasarela`. `esAfiliado` false/omitido → misma 201 + log alerta. `esAfiliado:true` → sin alerta. Stub total > 0 e ítems mixtos → URL; conteos iguales a PUP, no a catálogo (quickstart Escenario 4 / SC-011).

**Depends on**: `LiquidarSolicitudHandler` y persistencia US1. Independiente de callback US2 salvo reutilizar `registrarPago`.

### Tests for User Story 3 (TDD) ⚠️

- [X] T048 [P] [US3] Extender `LiquidarSolicitudHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/LiquidarSolicitudHandlerTest.java`: total 0 → `registrarPagoEnCero`, cero `EncriptacionPort`; `esAfiliado=false`/null → señal de alerta; `esAfiliado=true` → sin alerta; total > 0 → no pago en cero; `registrarPagoEnCero` con total ≠ 0 → rechazo de dominio — Red hasta T051
- [X] T049 [P] [US3] Extender `PupSoapAdapterIT` con fixture de `itemsLiquidados` mixtos (total línea 0 vs > 0) y fixture total 0 **sin** ítems (campos de desglose omitidos) en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PupSoapAdapterIT.java` — Red hasta T054
- [X] T050 [US3] Extender `LiquidacionesControllerTest`: 201 `confirmacionInmediata: true` sin `urlPasarela`; 201 con `unidadesCubiertas`/`unidadesConCosto` copiados; sin desglose → campos nulos/ausentes — Red hasta T054

### Implementation for User Story 3

- [X] T051 [US3] En `Solicitud.registrarPagoEnCero()` y `LiquidarSolicitudHandler`: mismo acto 6+13+recibo `"0"`+cotización 6; **no** hay endpoint público aislado de pago en cero; Green T048
- [X] T052 [US3] Persistir recibo `"0"` y `estado=6` en la TX de `JdbcSolicitudRepository.java` cuando total PUP = 0 (estado 4 solo si total > $0)
- [X] T053 [US3] Emitir log estructurado `ALERTA_PAGO_CERO_NO_AFILIADO` + contador Micrometer (`solicitudId`, `correlationId`; **sin** documento/correo) cuando total 0 y `esAfiliado` false o ausente; copiar `esAfiliado` a `sv_preliquidacion.ctr_afiliado`
- [X] T054 [US3] Agregar `unidadesCubiertas`/`unidadesConCosto` desde líneas PUP en la respuesta 201 (CA-11.3); Green T049 y T050

**Checkpoint**: US1–US3 — ambos caminos de cobro (pasarela y pago en cero) sobre liquidación estándar 36.

---

## Phase 6: User Story 4 - Notificar que el certificado PDF está listo (Priority: P1)

**Goal**: `PUT /api/v1/solicitudes/{id}/estado` (solo `client_id` backoffice) asocia archivo (MUST contener `.`), inserta grafo 9, persiste códigos `^[A-Z0-9]{14}$` en `dbo.certificados` (vigencia 60 días calendario, `America/Bogota`) y envía correo. Idempotente si `archivo` ya no es nulo. SMTP caído tras commit → 200, cola Redis `email:retry`, **sin** rollback. Auditoría `ta_trazabilidad_api_notificarCertificados` **siempre**. MUST NOT invocar `SCISP_InsertaCodigosVerificacion` ni usar `ta_trazabilidad_api_verificarCertificados`.

**Independent Test**: PAGADA + archivo con `.` + códigos 14 chars → 200, grafo 9, fila en `dbo.certificados` con `fec_vencimiento` = expedición+60, correo GreenMail. Reintento → 200 sin duplicar traza/códigos/correo. Archivo sin `.` / código 13 chars → 400. Inexistente → 404. Sin recibo → 409. Token canal → 403. Sin token → 401. SMTP caído → 200 de negocio + ítem en cola (quickstart Escenario 5 / SC-012..016).

**Depends on**: solicitud PAGADA (US2 o US3). Los tests pueden sembrar recibo vía JDBC.

### Tests for User Story 4 (TDD) ⚠️

- [X] T055 [P] [US4] Unit test Red `CodigoVerificacionTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/CodigoVerificacionTest.java`: `^[A-Z0-9]{14}$`; longitud/alfabeto inválido → `FormatoInvalidoException`; vigencia = expedición + 60 días calendario Bogotá — falla hasta T056
- [X] T056 [US4] Green T055: crear VO `CodigoVerificacion` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/CodigoVerificacion.java` (módulo `solicitudes-domain`; **no** acoplar a `verificacion-*`)
- [X] T057 [P] [US4] Unit test `NotificarCertificadoHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/NotificarCertificadoHandlerTest.java`: PAGADA + archivo con `.` + códigos válidos → archivo + grafo 9 + INSERT códigos + correo **después** de persistir; `archivo` ya presente → 200 sin segunda traza/códigos/correo (auditoría sí); sin `.` / código inválido → 400 y **cero** persistencia de códigos; no PAGADA → 409; inexistente → 404; SMTP lanza tras persistir → negocio OK + encolar — Red hasta T063
- [X] T058 [P] [US4] IT JDBC `JdbcCodigosVerificacionRepositoryIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/JdbcCodigosVerificacionRepositoryIT.java`: INSERT parametrizado `dbo.certificados` (`cod_verificacion`, `num_recibo` CHAR(10) pad/recorte, `nom_archivo` recorte 30, `fec_cargue`, `fec_vencimiento`); nombre completo en `sv_cotizaciones.archivo` nvarchar(256); MUST NOT llamar `SCISP_InsertaCodigosVerificacion` — Red hasta T064
- [X] T059 [P] [US4] IT GreenMail `SpringEmailNotificationAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/mail/SpringEmailNotificationAdapterIT.java`: destinatario por JOIN cotización–solicitud–solicitante (reimplementar `SCISP_Obtener_DatosSolicitante`, **no** invocar el SP); plantilla de emisión con instrucciones de descarga; SMTP caído → excepción de puerto, no 5xx de negocio — Red hasta T065
- [X] T060 [P] [US4] Test `RedisEmailRetryAdapterTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisEmailRetryAdapterTest.java`: lista `email:retry` (tipo, solicitudId, plantilla, correlationId; **sin** correo en claro si se re-resuelve por id); Redis caído → log ERROR + reintento in-process acotado — Red hasta T065
- [X] T061 [US4] MockMvc `EstadoSolicitudControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/EstadoSolicitudControllerTest.java`: 200; 400 archivo/código; 404; 409; 401; 403 canal y fail-closed si backoffice vacío; auditoría en error también — Red hasta T066

### Implementation for User Story 4

- [X] T062 [P] [US4] Crear ports `CodigoVerificacionPort`, `NotificacionCorreoPort` y `ColaReintentoCorreoPort` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/`
- [X] T063 [US4] Crear `NotificarCertificadoCommand` + `NotificarCertificadoHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; correo **después** de commit; Green T057
- [X] T064 [US4] Implementar persistencia de archivo + grafo 9 + `dbo.certificados` + auditoría `ta_trazabilidad_api_notificarCertificados` (try/finally, también en error) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/` (`JdbcSolicitudRepository` y/o `JdbcCodigosVerificacionRepository`); Green T058
- [X] T065 [US4] Implementar `SpringEmailNotificationAdapter` y `RedisEmailRetryAdapter` + worker `@Scheduled` con backoff acotado en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/mail/` y `.../cache/`; Green T059 y T060
- [X] T066 [US4] Crear `EstadoSolicitudController` `PUT /api/v1/solicitudes/{id}/estado` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/EstadoSolicitudController.java` usando `BackofficeAccess`; registrar beans en `SolicitudesConfig.java`; Green T061

**Checkpoint**: Ciclo de emisión cerrado: PAGADA → CERTIFICADO_EMITIDO + códigos + correo reintentable.

---

## Phase 7: User Story 5 - Devolver una solicitud pagada que no se pudo generar (Priority: P2)

**Goal**: `PUT /api/v1/solicitudes/{id}/devolucion` (misma audiencia backoffice) exige motivo no vacío (trim). Solo PAGADA → grafo 29, auditoría `ta_trazabilidad_api_devolverCertificados`, correo con motivo. Ya 29 → 200 sin segunda traza ni segundo correo. Total pagado > $0 (recibo ≠ `"0"`) → log `ALERTA_REEMBOLSO` (orden, monto, fecha; sin PII). Total $0 → sin alerta. CA-16.2 prevalece sobre el legado. Clave de negocio = `num_cotizacion` resuelta desde `{id}`.

**Independent Test**: PAGADA + motivo → 200, grafo 29, correo con motivo, fila de auditoría. Total > $0 → `ALERTA_REEMBOLSO`. Total $0 → sin esa alerta. Estado 13/9/VENCIDA → 409 CA-16.2. Motivo `"   "` → 400 CA-16.3. Segunda devolución → 200, una sola traza 29. Auth 401/403 (quickstart Escenario 6 / SC-017..019).

**Depends on**: PAGADA (US2/US3) y puertos de correo (US4 T062/T065). Puede sembrar PAGADA por JDBC.

### Tests for User Story 5 (TDD) ⚠️

- [X] T067 [P] [US5] Unit test `DevolverSolicitudHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/DevolverSolicitudHandlerTest.java`: PAGADA + motivo → grafo 29 + correo con motivo; ya 29 → no-op; no PAGADA → `ConflictoEstadoException` CA-16.2; motivo blanco → CA-16.3; total > $0 → señal reembolso; total 0 / recibo `"0"` → sin alerta; inexistente → 404 — Red hasta T069
- [X] T068 [US5] MockMvc `DevolucionControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/DevolucionControllerTest.java`: 200; 400 CA-16.3; 409 CA-16.2; 404; 401; 403 canal / fail-closed; auditoría en éxito y error — Red hasta T072

### Implementation for User Story 5

- [X] T069 [US5] Crear `DevolverSolicitudCommand` + `DevolverSolicitudHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; resolver `num_cotizacion` desde `solicitudId`; Green T067
- [X] T070 [US5] Persistir grafo 29 y auditoría `ta_trazabilidad_api_devolverCertificados` (`Orden`, `Observaciones`) en `JdbcSolicitudRepository.java` (try/finally también en error)
- [X] T071 [US5] Reutilizar `NotificacionCorreoPort` con plantilla de devolución que **incluye el motivo**; mismo patrón commit-then-mail + cola `email:retry` que US4
- [X] T072 [US5] Crear `DevolucionController` `PUT /api/v1/solicitudes/{id}/devolucion` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/DevolucionController.java` con `BackofficeAccess`; registrar bean; Green T068
- [X] T073 [US5] Emitir log `ALERTA_REEMBOLSO` + métrica (orden, monto, fecha de pago; sin PII) solo si cobro > $0; MUST NOT transferir dinero ni crear columna DDL

**Checkpoint**: US1–US5 — flujo estándar completo hasta cierre operativo por devolución.

---

## Phase 8: Rate limiting (FR-043 / SC-021)

**Purpose**: Extender el filtro Bucket4j existente (clave `rate:solicitudes:{ip}`, 100 req/s, fail-open) para incluir `POST /api/v1/liquidaciones` y `GET /api/v1/solicitudes/{id}/pago-url` en el **mismo** cupo que los GET de spec 011. Excluir health, DELETE cache, callback de pasarela, PUT estado y PUT devolución. MUST NOT añadir `Retry-After` a CORS `exposedHeaders`.

**Independent Test**: >100 req/s mezclando GET inscritos + POST liquidaciones desde una IP → 429 `RATE_LIMIT_EXCEDIDO` + `Demasiadas solicitudes; reintente más tarde`; callback y PUT backoffice no consumen cupo; Redis caído → fail-open (quickstart Escenario 7 / `contracts/rate-limit.md` / SC-021).

**Depends on**: rutas US1 (POST) y US2 (GET pago-url). El unit del filter puede prototiparse tras US1.

### Tests (TDD) ⚠️

- [X] T074 [P] Extender `RateLimitFilterTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/ratelimit/RateLimitFilterTest.java`: cupo compartido GET 011 + POST `/api/v1/liquidaciones` + GET `/api/v1/solicitudes/{id}/pago-url`; **no** filtra `POST /api/v1/pagos/confirmacion` ni `PUT .../estado` ni `PUT .../devolucion`; health y DELETE cache siguen fuera; 429 + mensaje FR-043 — Red hasta T076
- [X] T075 Extender `RateLimitIntegrationTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/RateLimitIntegrationTest.java`: ráfaga cruzada consulta+liquidación → 429; callback/PUT no limitados; Redis down → fail-open — Red hasta T076

### Implementation

- [X] T076 Ampliar `shouldNotFilter` / inclusión de paths en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/ratelimit/RateLimitFilter.java` (hoy solo GET); actualizar javadoc (ya no son “tres GET”); Green T074 y T075

**Checkpoint**: Canal de solicitudes (consulta + liquidación + URL de pago) protegido con un solo bucket por IP.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Auth/CORS/PII, gate de latencia, quickstart y documentación. No reabrir Resource Server ni añadir frontend.

- [X] T077 [P] Verificar CORS institucional en los 5 recursos nuevos (POST liquidaciones, GET pago-url, POST confirmación, PUT estado, PUT devolución) + OPTIONS; `exposedHeaders` solo `X-Correlation-Id`; JWT canal en liquidación/pago-url (SC-020); PUT solo `client_id` backoffice; callback **sin** JWT — tests MockMvc existentes
- [X] T078 [P] Revisar logs: prohibido documento, NIT, correo y tokens en claro; `correlationId` + `solicitudId` + tipo de operación; alertas `ALERTA_PAGO_CERO_NO_AFILIADO` / `ALERTA_REEMBOLSO` sin PII (`LiquidarSolicitudHandler`, `ConfirmarPagoHandler`, `NotificarCertificadoHandler`, `DevolverSolicitudHandler`, adapters)
- [X] T079 Crear IT/smoke de latencia SC-006 `LiquidarSolicitudLatencyIT` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/LiquidarSolicitudLatencyIT.java`: P95 < 10 s con WireMock PUP rápido; 101 unidades sigue 422 con **cero** PUP; gate de regresión, no carga de producción
- [X] T080 Ejecutar suite: `./gradlew :solicitudes:solicitudes-domain:test :solicitudes:solicitudes-application:test :solicitudes:solicitudes-infrastructure:test :solicitudes:solicitudes-api:test` (+ spotless si aplica) — BUILD SUCCESSFUL; cobertura ≥ 80 % en `solicitudes-domain`; ArchUnit verde
- [X] T081 Ejecutar validación de `specs/012-flujo-estandar-solicitudes/quickstart.md` (Escenarios 1–7)
- [X] T082 [P] Actualizar `README.md` (raíz) y `.env.example`: `solicitudes-api` 8081 ahora expone liquidación/pago/emisión/devolución; rate limit cubre POST liquidaciones y GET pago-url; enlace a `specs/012-flujo-estandar-solicitudes/`; recordatorio de `PASARELA_CALLBACK_SECRET` / SMTP / `AWS_ENCRYPT_TIMEOUT_MS`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup (T001–T004) — **bloquea** US1–US5
- **User Story 1 (Phase 3)**: Depende de Foundational — 🎯 MVP
- **User Story 2 (Phase 4)**: Depende de Foundational + persistencia grafo 13 (US1 T028)
- **User Story 3 (Phase 5)**: Depende de `LiquidarSolicitudHandler` (US1 T027); independiente del callback US2
- **User Story 4 (Phase 6)**: Depende de Foundational + solicitud PAGADA (sembrable por JDBC; producción vía US2 o US3)
- **User Story 5 (Phase 7)**: Depende de PAGADA + puertos de correo US4 (T062/T065)
- **Rate limit (Phase 8)**: Depende de rutas US1 y US2; unit del filter prototipable tras US1
- **Polish (Phase 9)**: Depende de las stories del release; T079 requiere US1 operativa

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencia de otras stories — **MVP**
- **User Story 2 (P1)**: Requiere orden en ORDEN_PAGO_GENERADA; independiente de pago en cero
- **User Story 3 (P1)**: Extiende el handler de liquidación; no espera Lambda ni callback
- **User Story 4 (P1)**: Independiente de pasarela si hay fixture PAGADA; reutiliza `BackofficeAccess`
- **User Story 5 (P2)**: Independiente de emisión si hay fixture PAGADA; reutiliza correo de US4
- **Rate limit (FR-043)**: Independiente de dominio; se engancha a POST liquidación y GET pago-url

### Within Each User Story

1. Tests Red (FAIL) antes de implementación
2. Domain/VOs → ports → handlers → JDBC/SOAP/SMTP/Redis → controllers
3. Checkpoint antes de la siguiente prioridad

### Parallel Opportunities

- T002–T003 en paralelo tras T001
- T005–T008 y T015/T018 en paralelo
- Tras Foundational: US1 primero (MVP); luego US2 y US3 en paralelo (Dev A pasarela, Dev B pago en cero)
- US4 puede arrancar con fixtures PAGADA en paralelo a US2 si hay capacidad
- US5 tras puertos de correo de US4
- Tests [P] de cada story en paralelo; adapters/handlers según dependencias
- Rate limit filter (T074) prototipable en paralelo tras US1; IT (T075) cuando exista GET pago-url

---

## Parallel Example: User Story 1

```bash
# Tras T016 (Solicitud Green) y T018 (ports), lanzar en paralelo:
Task: "PupSoapAdapterIT itemsLiquidados en solicitudes/solicitudes-infrastructure/src/test/.../PupSoapAdapterIT.java"
Task: "LiquidarSolicitudHandlerTest en solicitudes/solicitudes-application/src/test/.../LiquidarSolicitudHandlerTest.java"
Task: "JdbcSolicitudRepositoryIT en solicitudes/solicitudes-infrastructure/src/test/.../JdbcSolicitudRepositoryIT.java"
Task: "RedisIdempotenciaAdapterTest en solicitudes/solicitudes-infrastructure/src/test/.../RedisIdempotenciaAdapterTest.java"
```

## Parallel Example: User Story 2 + User Story 3 (tras MVP US1)

```bash
# Dev A (US2):
Task: "EncriptacionRestClientIT + ObtenerUrlPagoHandlerTest + PasarelaCallbackControllerTest"

# Dev B (US3):
Task: "LiquidarSolicitudHandlerTest pago en cero + PupSoapAdapterIT items mixtos"
```

## Parallel Example: User Story 4 (fixtures PAGADA)

```bash
Task: "CodigoVerificacionTest en solicitudes/solicitudes-domain/src/test/..."
Task: "NotificarCertificadoHandlerTest en solicitudes/solicitudes-application/src/test/..."
Task: "JdbcCodigosVerificacionRepositoryIT en solicitudes/solicitudes-infrastructure/src/test/..."
Task: "SpringEmailNotificationAdapterIT en solicitudes/solicitudes-infrastructure/src/test/..."
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup
2. Completar Phase 2: Foundational (CRITICAL)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: liquidación independiente (quickstart Escenario 2)
5. Demo/deploy parcial si aplica

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 liquidación atómica → MVP (desbloquea TKT-032 / portal TKT-062)
3. US2 pasarela + callback → cobro total > $0 (TKT-033)
4. US3 pago en cero → cobro total = $0 (TKT-034)
5. US4 notificación PDF → emisión (TKT-035)
6. US5 devolución → cierre operativo (TKT-036)
7. Rate limit → protección 100 req/s del canal
8. Polish → SC-006 + quickstart

### Parallel Team Strategy

1. Equipo completa Setup + Foundational
2. Dev A: US1 → US2 → rate limit
3. Dev B: US3 (tras handler US1) → US4 (fixtures PAGADA) → US5
4. Integrar rate limit cuando existan POST liquidación y GET pago-url

---

## Notes

- [P] = archivos distintos, sin dependencias pendientes
- [Story] label solo en fases de user story (US1–US5)
- TDD: Red → Green → Refactor; ninguna lógica nueva en domain/application sin prueba previa (FR-042)
- Reutilizar `PupLiquidacionPort` con servicio **36** implementado por **WCF Pagos** (`PagosLiquidacionAdapter`); no modificar WCF; no JPA; no Liquibase; no frontend; no MAUC; no servicio 4/34/35; MUST NOT `PupSoapAdapter` / CEA en liquidación estándar
- Idempotencia de liquidación **solo en vuelo**; POST idéntico tras 201 = orden nueva
- VENCIDA se deriva; MUST NOT job `@Scheduled` de vencimiento ni grafo de vencimiento
- Códigos nuevos → `dbo.certificados`; MUST NOT `SCISP_InsertaCodigosVerificacion`
- Callback: cadena local `permitAll`; autenticidad HMAC, no Cognito
- Commits convencionales: `feat:`, `fix:`, `test:`, `docs:`
- Stop en cualquier checkpoint para validar la story de forma independiente

---

## Phase 10: Convergencia legado — WCF Pagos (constitución 2.0.0)

**Goal**: Alinear `POST /api/v1/liquidaciones` al canal legado. TX1 (solicitante + solicitud + grafo 6) **antes** del SOAP; WCF Pagos `RealizarLiquidacion(WcfInDtoEntidad, solicitudId)`; TX2 (preliquidación + cotización + grafo 13). Ítems con tarifario `idServicio`. MUST NOT CEA / `numsolicitud=0`.

**Independent Test**: Payload con `idServicio=01010101` → SOAP contra `PAGOS_WSDL_URL` (no `PUP_WSDL_URL`); `idSolicitudAplicativo` = id persistido; timeout Pagos → 503 **sin** cotización. Línea sin `idServicio` → 400 **antes** de SOAP.

### Tests (TDD — escribir primero)

- [X] T083 [P] [US1] Unit test `LiquidarSolicitudHandlerTest`: flujo éxito → `persistirSolicitudInicial` **antes** de `realizarLiquidacion`; `DatosLiquidacion.solicitudId` = id persistido; `cantidadUnidades` = suma de cantidades; ítem `idServicio` tarifario + `tipoCertificadoId`; timeout Pagos → **no** `completarLiquidacion` (sí puede haber quedado TX1); línea sin `idServicio` → `FormatoInvalidoException` antes de persistir y de SOAP; MUST NOT `numsolicitud="0"` — Red hasta T088
- [X] T084 [P] [US1] IT WireMock `PagosLiquidacionAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PagosLiquidacionAdapterIT.java`: SOAP Action `http://tempuri.org/IServicioDistribuido/RealizarLiquidacion`; body `WcfInDtoEntidad` + `idSolicitudAplicativo`; NS `CCB.Pagos.Dominio.ModuloPrincipal.Entidades`; ítem `ID_SERVICIO=01010101`, `ID_SERVICIO_LIQUIDAR` = certificadoId, cabecera `CANTIDAD` = unidades; respuesta `NUMERO_SOLICITUD` parseable; fault/timeout → excepción de integración; MUST NOT pegar a `wcfccbcertificadoselectronicosafil` — Red hasta T089
- [X] T085 [P] [US1] IT JDBC `JdbcSolicitudRepositoryIT`: `persistirSolicitudInicial` inserta solicitante + solicitud + grafo 6 **sin** preliq ni cotización; `completarLiquidacion` inserta preliq + cotización + grafo 13; fallo en completar **no** borra la solicitud GENERADA — Red hasta T090
- [X] T086 [US1] MockMvc `LiquidacionesControllerTest`: línea sin `idServicio` → 400; 503 Pagos timeout **no** exige cero filas de solicitante/solicitud — Red hasta T091

### Implementation

- [X] T087 Extender `PupLiquidacionPort.DatosLiquidacion` / `ItemLiquidacion` y `LiquidarSolicitudCommand.Linea` con `idServicio`, `solicitudId`, `cantidadUnidades`, datos de solicitante para SOAP; `SolicitudPersistenciaPort` parte `persistirLiquidacion` en `persistirSolicitudInicial` + `completarLiquidacion`
- [X] T088 [US1] `LiquidarSolicitudHandler`: validar → lock → TX1 → WCF Pagos → TX2; Green T083
- [X] T089 [US1] `PagosLiquidacionAdapter` `@Component` único de `PupLiquidacionPort` para este corte; `PupSoapAdapter` deja de implementar el port (CEA queda para afiliados); Green T084
- [X] T090 [US1] `JdbcSolicitudRepository` dos TX; Green T085
- [X] T091 [US1] Validación Jakarta `idServicio` `@NotBlank` en DTO API; Green T086
- [X] T092 [P] [US1] Catalogo backend: `ConsultarCatalogoCertificadosHandler.mapear` MUST incluir `idServicio` de TiendaWS (no descartarlo)
- [X] T093 Ejecutar suite Gradle de `solicitudes-*` (TDD verde; ArchUnit; cobertura domain ≥ 80 %)
- [X] T094 Actualizar `AGENTS.md` / este `tasks.md` como cierre de convergencia (esta fase)

**Checkpoint**: liquidación estándar en QAS/local pega a `/WCFPagos/.../basic` con `solicitudId` real; el toast 503 de CEA deja de reproducirse con carrito válido.
