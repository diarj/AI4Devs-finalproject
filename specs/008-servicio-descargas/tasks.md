---
description: "Task list for feature implementation"
---

# Tasks: Servicio de Descargas de Certificados

**Input**: Design documents from `specs/008-servicio-descargas/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + plan Technical Context). Ciclo Red → Green → Refactor por capa. Sin frontend, sin DDL/Liquibase nuevo, sin SOAP, sin stream binario, sin linked-server/afiliados.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1, US2, US3, US4)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- Application (Java puro + domain embebido): `descargas/descargas-application/`
- Infrastructure (JDBC/S3/Redis/Bucket4j): `descargas/descargas-infrastructure/`
- API (controllers + Spring Boot): `descargas/descargas-api/`
- Shared: `shared/shared-kernel/`, `shared/shared-auth/`, `shared/shared-contracts/`
- Catálogo: `gradle/libs.versions.toml`
- Contratos: `specs/008-servicio-descargas/contracts/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Cablear dependencias Gradle del microservicio `descargas` (puerto 8082). El catálogo AWS/Redis/Bucket4j ya existe por 006/ADR-0003; no crear módulo `descargas-domain`.

- [X] T001 Verificar que `gradle/libs.versions.toml` ya declara AWS SDK v2 S3, Spring Data Redis, Bucket4j (+ Lettuce) y Testcontainers Redis/LocalStack/MSSQL; documentar en comentario de PR/commit si falta alguna entrada mínima para `S3Presigner` (mismo BOM `aws-sdk-s3`)
- [X] T002 [P] Actualizar `descargas/descargas-infrastructure/build.gradle.kts` con implementation: JDBC + MSSQL, AWS SDK S3 (+ URL connection client), Spring Data Redis, Bucket4j core/lettuce, `shared-auth` (si el filter/IpExtractor se usa desde infra); testImplementation Testcontainers MSSQL/Redis/LocalStack + starter-test
- [X] T003 [P] Actualizar `descargas/descargas-api/build.gradle.kts`: añadir `spring-boot-starter-validation`, `spring-boot-starter-security` / OAuth2 resource server, `spring-boot-starter-jdbc`, `spring-boot-starter-data-redis`, Bucket4j, `spring-security-test`, Testcontainers según IT MockMvc/rate-limit; mantener `shared-auth` + `shared-contracts` + application + infrastructure
- [X] T004 [P] Actualizar `descargas/descargas-application/build.gradle.kts`: añadir `api(project(":shared:shared-contracts"))` (handlers US2 usan `StorageService`)

**Checkpoint**: `./gradlew :descargas:descargas-api:dependencies` resuelve shared-auth, redis, aws, bucket4j, validation, jdbc sin errores.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Reuso de `ConflictoEstadoException` (409), extensión del port S3 para pre-firmadas, wiring Cognito/CORS/Clock y config. **Sin** enum/reglas de historial ni handlers de negocio. **Bloquea** US1–US4.

**⚠️ CRITICAL**: No iniciar US1–US4 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

- [X] T005 [P] Verificar cobertura existente de `ConflictoEstadoException` en `shared/shared-kernel/src/test/java/co/org/ccb/certificados/shared/kernel/DomainExceptionTest.java`; **no** crear `EstadoInvalidoException` — excepción canónica de estado no permitido de descarga
- [X] T006 [P] Verificar en `shared/shared-auth/src/test/java/co/org/ccb/certificados/shared/web/GlobalExceptionHandlerTest.java` que `ConflictoEstadoException` → HTTP **409** + `error.code=CONFLICTO_ESTADO` (test ya presente); alinear contratos a esta decisión — no usar 400/422 para estado de descarga
- [X] T007 [P] Extender tests de `StorageService` / contrato en `shared/shared-contracts/src/test/java/co/org/ccb/certificados/shared/contracts/StorageServiceUrlTemporalTest.java` (Red): record/tipo `UrlTemporal(url, expiraEn)` y firma `generarUrlPrefirmada(String, Duration)` — falla hasta T009

### Implementation foundational

- [X] T008 [P] Reutilizar `ConflictoEstadoException` en reglas de descarga (sin tipo nuevo ni mapeo extra en `GlobalExceptionHandler` si T006 ya pasa). Reutilizar `ArchivoNoEncontradoException` / `AlmacenamientoNoDisponibleException` (404/503). Confirmar contratos `error-mapping.md` / `api-descargas.md` en 409 `CONFLICTO_ESTADO`
- [X] T009 Extender `shared/shared-contracts/src/main/java/co/org/ccb/certificados/shared/contracts/StorageService.java` con `UrlTemporal generarUrlPrefirmada(String nombreArchivo, Duration vigencia)` (+ record `UrlTemporal`); actualizar `verificacion/verificacion-infrastructure/.../storage/S3StorageService.java` para compilar (implementar pre-firmada o delegar/`UnsupportedOperationException` documentado hasta que descargas provea la implementación canónica); Green T007
- [X] T010 Cablear `descargas/descargas-api/src/main/java/co/org/ccb/certificados/descargas/api/DescargasApplication.java` con `@Import(SecurityConfig.class)` + `@ComponentScan` de `co.org.ccb.certificados.shared.web` (+ paquete api/infra según beans); bean `Clock` `ZoneId.of("America/Bogota")` (RN-16). Confirmar que `SecurityConfig` deja `/health**` público y exige JWT Cognito en `/api/v1/**` (excepto verificaciones públicas de otro servicio)
- [X] T011 [P] Completar placeholders en `descargas/descargas-api/src/main/resources/application.yml` y `.env.example` para Redis, AWS S3 (`AWS_*` / `aws.s3.*`), Cognito — **sin secretos en claro**; CORS `https://*.ccb.org.co` (ya plantillado)
- [X] T012 [P] Añadir/ajustar ArchUnit baseline en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/ArchitectureTest.java`: `descargas.application` no depende de Spring ni de `descargas.infrastructure`

**Checkpoint**: App importa shared-auth; port S3 con pre-firmadas; 409 conflicto de estado (`ConflictoEstadoException`); Clock Bogotá. User stories pueden empezar.

---

## Phase 3: User Story 1 - Consultar historial de certificados del solicitante (Priority: P1) 🎯 MVP

**Goal**: `GET /api/v1/solicitudes` autenticado lista paginada (default size 10) de solicitudes servicios 10/19/20 en ventana RN-16 (60 días `America/Bogota`), con estado legible, `disponibleParaDescarga`, mensaje CA-12.2 si vacío; pad documento 15; JDBC sin invocar SP local.

**Independent Test**: Documento con solicitudes dentro/fuera de 60 días → solo recientes + marca de descarga; sin resultados → 200 + `mensaje`; params vacíos → 400; sin JWT → 401/403 (quickstart Escenario 2 / SC-001..005).

### Tests + domain for User Story 1 (TDD) ⚠️

> **NOTE: Escribir tests FIRST; deben FALLAR antes de implementar dominio/handlers.**

- [X] T013 [US1] Unit test Red `EstadoSolicitudTest` / `SolicitudDescargableTest` en `descargas/descargas-application/src/test/java/co/org/ccb/certificados/descargas/application/domain/`: `disponibleParaDescarga` solo CERTIFICADO_EMITIDO/DESCARGADA; **PAGADA** sin archivo → estado legible de “En proceso de generación” sin descarga; otro estado no descargable (p. ej. GENERADA) sin archivo → legible de catálogo (no texto “en generación”); pad-left documento 15; pad-left matrícula 8 al exponer — falla hasta T014
- [X] T014 [US1] Green T013: crear `EstadoSolicitud`, `SolicitudDescargable` (+ helper normalización documento 15 y matrícula 8) en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/domain/`
- [X] T015 [P] [US1] Crear port `SolicitudRepository` (listado paginado por tipo/número documento + `fechaDesde`) en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/ports/SolicitudRepository.java`
- [X] T016 [P] [US1] Unit test `ListarSolicitudesHandlerTest` en `descargas/descargas-application/src/test/java/co/org/ccb/certificados/descargas/application/ListarSolicitudesHandlerTest.java`: pad 15; corte 60 días vía `Clock` Bogotá; página vacía + mensaje CA-12.2; orden fecha desc; no llama repo si params inválidos — Red hasta T019
- [X] T017 [P] [US1] IT JDBC `SolicitudJdbcRepositoryIT` en `descargas/descargas-infrastructure/src/test/java/co/org/ccb/certificados/descargas/infrastructure/persistence/SolicitudJdbcRepositoryIT.java` (Testcontainers SQL Server): filtros servicios 10/19/20, ventana, último estado trazabilidad, paginación OFFSET/FETCH; matrícula pad-8 al mapear si el seed no trae ceros — **prohibido** invocar `SCISP_Obtener_ListadoSolicitudesDescarga` — Red hasta T020
- [X] T018 [US1] MockMvc `SolicitudesControllerTest` en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/SolicitudesControllerTest.java`: 200 con/sin resultados + `mensaje`; `fechaSolicitud` ISO-8601 con offset Bogotá; 400 params; 401 sin JWT; envelope `ApiResponse` según `contracts/api-descargas.md` — Red hasta T021

### Implementation for User Story 1

- [X] T019 [US1] Crear `ListarSolicitudesQuery` + `ListarSolicitudesHandler` + DTO página (`content`, `page`, `size`, `totalElements`, `mensaje`) en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/`; Green T016
- [X] T020 [US1] Implementar `SolicitudJdbcRepository` con `NamedParameterJdbcTemplate` (SQL de referencia en `data-model.md`; joins `sv_solicitante`/`sv_solicitud`/`sv_cotizaciones`/`sv_trazabilidad`/`ta_estado_grafo`; opcional `sv_preliquidacion` para tipo legible) en `descargas/descargas-infrastructure/src/main/java/co/org/ccb/certificados/descargas/infrastructure/persistence/SolicitudJdbcRepository.java`; Green T017
- [X] T021 [US1] Crear `SolicitudesController` `GET /api/v1/solicitudes` con Jakarta Validation (`tipoDocumento`, `numeroDocumento` obligatorios; `page`/`size` default 0/10) en `descargas/descargas-api/src/main/java/co/org/ccb/certificados/descargas/api/SolicitudesController.java`; serializar `fechaSolicitud` con offset Bogotá; registrar beans; Green T018
- [X] T022 [US1] Verificar ArchUnit + que logs no registran documento completo en INFO (`descargas/descargas-api/...` / handler)

**Checkpoint**: MVP US1 — historial autenticado RN-16 paginado sin SP local.

---

## Phase 4: User Story 2 - Obtener URL temporal para descargar el archivo emitido (Priority: P1)

**Goal**: `GET /api/v1/descargas/url?archivo=` con JWT M2M genera URL S3 pre-firmada 15 min (`expiraEn` ISO-8601 con offset); CERTIFICADO_EMITIDO → DESCARGADA + trazabilidad; regeneración desde DESCARGADA sin duplicar transición; ausente S3 → 404 + alerta; sin stream binario ni documento del solicitante.

**Independent Test**: Archivo existente emitido → `{url, expiraEn}` + estado DESCARGADA; regenerar → 200 sin nueva transición; inexistente → 404 + métrica; estado inválido → **409**; `archivo` vacío → 400 (quickstart Escenario 3 / SC-006..008).

### Tests for User Story 2 (TDD) ⚠️

- [X] T023 [P] [US2] Unit test Red `RegistrarDescargaTest` (o reglas en domain) en `descargas/descargas-application/src/test/java/co/org/ccb/certificados/descargas/application/domain/RegistrarDescargaTest.java`: EMITIDO→DESCARGADA con trazabilidad; DESCARGADA→URL sin nueva transición; otros estados → `ConflictoEstadoException` — falla hasta T024
- [X] T024 [US2] Green T023: implementar regla `registrarDescarga` / transición en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/domain/`
- [X] T025 [P] [US2] Unit test `GenerarUrlDescargaHandlerTest` en `descargas/descargas-application/src/test/java/co/org/ccb/certificados/descargas/application/GenerarUrlDescargaHandlerTest.java`: **Command** con efectos de escritura; éxito; S3 ausente → `ArchivoNoEncontradoException` sin marcar descarga; estado inválido → `ConflictoEstadoException`; no exige documento — Red hasta T028
- [X] T026 [P] [US2] IT `S3StorageServiceIT` (pre-firmada + head/exists) en `descargas/descargas-infrastructure/src/test/java/co/org/ccb/certificados/descargas/infrastructure/storage/S3StorageServiceIT.java` (LocalStack): URL firmada vigencia 15 min; NoSuchKey → dominio; timeouts → `AlmacenamientoNoDisponibleException` — Red hasta T029
- [X] T027 [US2] MockMvc `DescargaControllerTest` en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/DescargaControllerTest.java`: 200 `{url, expiraEn}` ISO-8601 con offset; 400/404/**409**/503; sin JWT 401/403; cuerpo sin binario — Red hasta T030

### Implementation for User Story 2

- [X] T028 [US2] Extender port `SolicitudRepository` (find por `archivo`, insert trazabilidad DESCARGADA) + crear `GenerarUrlDescargaCommand` + `GenerarUrlDescargaHandler` + `UrlDescargaTemporal` en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/`; Green T025
- [X] T029 [US2] Implementar `S3StorageService` en `descargas/descargas-infrastructure/src/main/java/co/org/ccb/certificados/descargas/infrastructure/storage/S3StorageService.java` (+ `S3Config`): `S3Presigner` / `headObject`; `generarUrlPrefirmada`; Green T026
- [X] T030 [US2] Crear `DescargaController` `GET /api/v1/descargas/url` en `descargas/descargas-api/src/main/java/co/org/ccb/certificados/descargas/api/DescargaController.java`; serializar `expiraEn` con offset; Green T027
- [X] T031 [US2] Alerta interna FR-015: log estructurado WARN/ERROR con `correlationId`, `solicitudId`, `archivo` (sin URL pre-firmada completa ni PII) + counter Micrometer `descargas.archivo_ausente`; test en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/ArchivoAusenteMetricsTest.java` (o aserción en T027)
- [X] T032 [US2] Completar SQL JDBC de marcar descarga (`INSERT sv_trazabilidad`) en `SolicitudJdbcRepository` / método dedicado; IT de transición única (no duplicar en regeneración)

**Checkpoint**: US1 + US2 — happy path HU-12/HU-13 con URL temporal 15 min.

---

## Phase 5: User Story 3 - Consultar certificados por número de orden (Priority: P2)

**Goal**: `GET /api/v1/certificadosOrden?numOrden=` autenticado retorna lista `{codVerificacion, cntVerificaciones, cntVerificados}` desde `dbo.certificados`; vacía → `[]` 200; recurso **separado** del historial.

**Independent Test**: Orden con N certificados → N ítems; vacía → []; sin `numOrden` → 400; lectura parcial durante inserts (quickstart Escenario 4 / SC-009).

### Tests for User Story 3 (TDD) ⚠️

- [X] T033 [P] [US3] Unit test `ConsultarCertificadosOrdenHandlerTest` en `descargas/descargas-application/src/test/java/co/org/ccb/certificados/descargas/application/ConsultarCertificadosOrdenHandlerTest.java`: lista; vacía; `numOrden` vacío → validación sin repo — Red hasta T036
- [X] T034 [P] [US3] IT `CertificadoPorOrdenJdbcRepositoryIT` en `descargas/descargas-infrastructure/src/test/java/co/org/ccb/certificados/descargas/infrastructure/persistence/CertificadoPorOrdenJdbcRepositoryIT.java`: filtro `num_recibo` trim; mapeo `ctr_verificado` → 0/1; escenario FR-023: con N filas committeadas de una orden (p. ej. 6) el SELECT retorna solo esas N sin bloquear — Red hasta T037
- [X] T035 [US3] MockMvc `CertificadosOrdenControllerTest` en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/CertificadosOrdenControllerTest.java`: 200 lista/`[]`; 400; 401; contrato distinto de `/solicitudes` — Red hasta T038

### Implementation for User Story 3

- [X] T036 [P] [US3] Crear read model `CertificadoPorOrden`, port `CertificadoPorOrdenRepository`, `ConsultarCertificadosOrdenQuery` + `ConsultarCertificadosOrdenHandler` en `descargas/descargas-application/src/main/java/co/org/ccb/certificados/descargas/application/`; Green T033
- [X] T037 [US3] Implementar `CertificadoPorOrdenJdbcRepository` (`SELECT` sobre `dbo.certificados WHERE LTRIM(RTRIM(num_recibo)) = :numOrden`) en `descargas/descargas-infrastructure/src/main/java/co/org/ccb/certificados/descargas/infrastructure/persistence/CertificadoPorOrdenJdbcRepository.java`; Green T034
- [X] T038 [US3] Crear `CertificadosOrdenController` `GET /api/v1/certificadosOrden` en `descargas/descargas-api/src/main/java/co/org/ccb/certificados/descargas/api/CertificadosOrdenController.java`; Green T035

**Checkpoint**: US1–US3 — historial + URL + consulta backoffice por orden (HU-17).

---

## Phase 6: User Story 4 - Proteger el servicio de descargas contra abuso (Priority: P3)

**Goal**: Filter Bucket4j + Redis 100 req/s por IP, cupo **compartido** entre historial, URL y orden; key `rate:descargas:{ip}`; 429 + `Retry-After: 1`; fallback permisivo; health excluido.

**Independent Test**: >100 req/s misma IP mezclando las 3 rutas → 429; otra IP OK; Redis down → fail-open + log; health no cuenta (quickstart Escenario 5 / `contracts/rate-limit.md` / SC-011).

### Tests for User Story 4 (TDD) ⚠️

- [X] T039 [P] [US4] Unit test `RateLimitFilterTest` en `descargas/descargas-infrastructure/src/test/java/co/org/ccb/certificados/descargas/infrastructure/ratelimit/RateLimitFilterTest.java`: cupo compartido en las 3 rutas; 429 + `Retry-After: 1`; IP vía `IpExtractor`; fallback permisivo + log WARN — espejo de verificación, key distinta — Red hasta T041
- [X] T040 [US4] IT `RateLimitIntegrationTest` en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/RateLimitIntegrationTest.java` (Testcontainers Redis + JWT mock): ráfaga >100/s → 429; segunda IP OK; `/health` no limitado; Redis detenido → fail-open — Red hasta T042

### Implementation for User Story 4

- [X] T041 [US4] Crear `RateLimitConfig` / `RateLimitGate` / `Bucket4jRateLimitGate` (capacidad 100, refill 100/s, key `rate:descargas:{ip}`) en `descargas/descargas-infrastructure/src/main/java/co/org/ccb/certificados/descargas/infrastructure/ratelimit/` — patrón de `verificacion/.../ratelimit/`; Green T039
- [X] T042 [US4] Implementar `RateLimitFilter` (`OncePerRequestFilter` sobre `/api/v1/solicitudes`, `/api/v1/descargas/**`, `/api/v1/certificadosOrden`; excluir health) + registrar en contexto Spring de `descargas-api`; respuesta 429 + `RATE_LIMIT_EXCEDIDO` alineado a `ApiResponse`; **MUST NOT** añadir `Retry-After` a CORS `exposedHeaders`; Green T040

**Checkpoint**: Canal de descargas protegido sin rechazo total si Redis cae.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Calidad transversal, gate SC-005, quickstart y documentación mínima.

- [X] T043 [P] Verificar CORS en las 3 rutas: GET/OPTIONS; `exposedHeaders` solo `X-Correlation-Id` (constitución VI); JWT obligatorio (SC-010) en tests MockMvc existentes
- [X] T044 [P] Revisar logs/métricas: sin PII de documento ni URL pre-firmada completa en INFO; `correlationId` en MDC; counter `descargas.archivo_ausente` solo en flujo US2
- [X] T045 Crear IT/smoke de latencia SC-005 `ListarSolicitudesLatencyIT` en `descargas/descargas-api/src/test/java/co/org/ccb/certificados/descargas/api/ListarSolicitudesLatencyIT.java`: P95 &lt; 2 s sobre historial con datos representativos (Testcontainers); gate de regresión local/CI, no carga de producción
- [X] T046 Ejecutar suite: `./gradlew :descargas:descargas-application:test :descargas:descargas-infrastructure:test :descargas:descargas-api:test :shared:shared-contracts:test :shared:shared-auth:test :shared:shared-kernel:test` (+ spotless si aplica) — BUILD SUCCESSFUL; cobertura ≥ 80% en lógica application/domain de descargas
- [X] T047 Ejecutar validación de `specs/008-servicio-descargas/quickstart.md` (Escenarios 1–5)
- [X] T048 [P] Actualizar `README.md` (raíz) con nota breve: `descargas-api` 8082, endpoints autenticados Cognito, rate limit Redis `rate:descargas:{ip}`, URLs S3 15 min, enlace a `specs/008-servicio-descargas/`, métrica `descargas.archivo_ausente`, gate SC-005

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup (T001–T004) — **bloquea** US1–US4
- **User Story 1 (Phase 3)**: Depende de Foundational — 🎯 MVP
- **User Story 2 (Phase 4)**: Depende de Foundational + dominio/repo de solicitud (US1 T014/T015/T020); preferible tras US1
- **User Story 3 (Phase 5)**: Depende de Foundational; **independiente** de US1/US2 (solo JDBC `dbo.certificados`)
- **User Story 4 (Phase 6)**: Depende de Foundational; IT completa requiere las 3 rutas (US1–US3); puede prototipar filter tras US1
- **Polish (Phase 7)**: Depende de las stories del release; T045 requiere US1 operativa

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencia de otras stories — **MVP**
- **User Story 2 (P1)**: Requiere `SolicitudRepository` + estados (US1) + `StorageService.generarUrlPrefirmada` (T009)
- **User Story 3 (P2)**: Independiente de historial/S3; mismo auth/wiring
- **User Story 4 (P3)**: Independiente de dominio; se engancha a las 3 rutas de negocio

### Within Each User Story

1. Tests Red (FAIL) antes de implementación
2. Domain/models → ports → handlers → JDBC/S3 → controllers
3. Checkpoint antes de la siguiente prioridad

### Parallel Opportunities

- T002–T004 en paralelo tras T001
- T005–T007 en paralelo; T008/T011/T012 en paralelo tras tests Red
- Tras Foundational: US3 puede ir en paralelo con US1; US2 tras repo US1
- Dentro de cada story: tests [P] en paralelo; repos/handlers según dependencias

---

## Parallel Example: User Story 1

```bash
# Tras T014 (domain Green), lanzar en paralelo:
Task: "Unit test ListarSolicitudesHandlerTest en descargas/descargas-application/src/test/.../ListarSolicitudesHandlerTest.java"
Task: "IT SolicitudJdbcRepositoryIT en descargas/descargas-infrastructure/src/test/.../SolicitudJdbcRepositoryIT.java"
Task: "Port SolicitudRepository en descargas/descargas-application/src/main/.../ports/SolicitudRepository.java"
```

## Parallel Example: User Story 3 (independiente)

```bash
Task: "ConsultarCertificadosOrdenHandlerTest en descargas/descargas-application/src/test/..."
Task: "CertificadoPorOrdenJdbcRepositoryIT en descargas/descargas-infrastructure/src/test/..."
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup
2. Completar Phase 2: Foundational (CRITICAL)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: historial independiente (quickstart Escenario 2)
5. Demo/deploy parcial si aplica

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 historial → MVP
3. US2 URL pre-firmada → journey solicitante completo
4. US3 consulta por orden → backoffice/motor
5. US4 rate limit → protección operativa
6. Polish → SC-005 + quickstart

### Parallel Team Strategy

1. Equipo completa Setup + Foundational
2. Dev A: US1 → US2; Dev B: US3; Dev C: prototipo US4 tras US1 mínimo
3. Integrar rate limit cuando las 3 rutas existan

---

## Notes

- [P] = archivos distintos, sin dependencias pendientes
- [Story] label solo en fases de user story
- TDD: Red → Green → Refactor; ninguna lógica nueva en application sin prueba previa
- No invocar SP local de listado; no linked-server; no stream binario; no frontend
- Commits convencionales: `feat:`, `fix:`, `test:`, `docs:`
- Stop en cualquier checkpoint para validar la story de forma independiente
