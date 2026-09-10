---
description: "Task list for feature implementation"
---

# Tasks: Consulta inicial del servicio de solicitudes

**Input**: Design documents from `specs/011-consulta-solicitudes/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-029 + plan Technical Context). Ciclo Red → Green → Refactor por capa. Sin liquidación, carrito, MAUC, frontend, SOAP nuevo ni DDL/Liquibase.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1, US2, US3)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- Domain (Java puro): `solicitudes/solicitudes-domain/`
- Application (Java puro + ports): `solicitudes/solicitudes-application/`
- Infrastructure (REST/JDBC/Redis/Bucket4j): `solicitudes/solicitudes-infrastructure/`
- API (controllers + Spring Boot): `solicitudes/solicitudes-api/`
- Shared: `shared/shared-kernel/`, `shared/shared-auth/`
- Catálogo: `gradle/libs.versions.toml`
- Contratos: `specs/011-consulta-solicitudes/contracts/`

Paquete raíz: `co.org.ccb.certificados.solicitudes`. Handlers Java puro cableados como `@Bean` en `SolicitudesConfig` (espejo 008). Reutilizar `TiendaCatalogoPort.obtenerCatalogoCertificadosConValor` — **no** reescribir TiendaWS.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Completar dependencias Gradle del microservicio `solicitudes` (puerto 8081). El catálogo AWS/Redis/Bucket4j/JDBC/security ya existe; el API hoy solo declara web/actuator/`shared-auth`.

- [x] T001 Verificar que `gradle/libs.versions.toml` ya declara JDBC, MSSQL, Spring Data Redis, Bucket4j (+ Lettuce), validation, security, OAuth2 resource server, `spring-security-test`, Testcontainers MSSQL y WireMock; **no** añadir entradas nuevas salvo hueco real documentado
- [x] T002 [P] Actualizar `solicitudes/solicitudes-infrastructure/build.gradle.kts` con implementation: `spring-boot-starter-jdbc`, `mssql-jdbc`, `spring-boot-starter-web` (RestClient), `spring-boot-starter-data-redis`, Bucket4j core/lettuce, `shared-auth` (IpExtractor para rate limit); testImplementation Testcontainers MSSQL/JUnit + starter-test (WireMock ya está)
- [x] T003 [P] Actualizar `solicitudes/solicitudes-api/build.gradle.kts`: añadir `spring-boot-starter-validation`, `spring-boot-starter-security`, `spring-boot-starter-oauth2-resource-server`, `spring-boot-starter-jdbc`, `spring-boot-starter-data-redis`, Bucket4j, `spring-security-test`, Testcontainers (IT MockMvc/rate-limit/caché); mantener `shared-auth` + `shared-contracts` + application + infrastructure

**Checkpoint**: `./gradlew :solicitudes:solicitudes-api:dependencies` resuelve shared-auth, redis, jdbc, bucket4j, validation, oauth2 sin errores.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Cablear Cognito/CORS, config YAML, formatters RN-12/RN-13, mensajes CA estables, 400 de `FormatoInvalidoException` y audiencia de backoffice. **Sin** handlers de búsqueda/catálogo ni controllers de negocio. **Bloquea** US1–US3.

**⚠️ CRITICAL**: No iniciar US1–US3 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

- [x] T004 [P] Unit test Red `MatriculaFormatterTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/MatriculaFormatterTest.java`: `12345` → `00012345`; 8 dígitos sin cambio; nula/vacía/no numérica/> 8 → `FormatoInvalidoException` — falla hasta T010
- [x] T005 [P] Unit test Red `NitFormatterTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/NitFormatterTest.java`: pad-left a 15; 15 dígitos sin cambio; letras/símbolos/> 15 → `FormatoInvalidoException` con texto exacto CA-01.5 — falla hasta T011
- [x] T006 [P] Unit test Red `MensajesConsultaTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/MensajesConsultaTest.java`: constantes exactas CA-01.2, CA-01.4, CA-01.5, **CA-02.3** (`El servicio no está disponible en este momento. Intente más tarde.`), CA-02.4 — falla hasta T012
- [x] T007 [P] Extender `shared/shared-auth/src/test/java/co/org/ccb/certificados/shared/auth/SecurityConfigTest.java` (Red): JWT con `client_id`/`aud` del canal válido; JWT con `COGNITO_BACKOFFICE_CLIENT_ID` distinto también válido **solo** cuando la propiedad opt-in está definida y no vacía; propiedad **vacía** + JWT de un tercer cliente → rechazado (regresión descargas/verificación); JWT de un tercer cliente con propiedad seteada → rechazado — falla hasta T013
- [x] T008 Unit test Red `ConsultaExceptionHandlerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/ConsultaExceptionHandlerTest.java`: `FormatoInvalidoException` → HTTP 400 + `error.code=VALIDACION` + mensaje de dominio; no 422 ni 500 — falla hasta T016

### Implementation foundational

- [x] T009 [P] Crear `FormatoInvalidoException` (extiende `DomainException`) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/FormatoInvalidoException.java`
- [x] T010 Implementar `MatriculaFormatter` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/MatriculaFormatter.java`; Green T004
- [x] T011 Implementar `NitFormatter` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/NitFormatter.java`; Green T005
- [x] T012 Crear `MensajesConsulta` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/MensajesConsulta.java`; Green T006
- [x] T013 Extender `CognitoProperties` + `AudienceValidator` en `shared/shared-auth/src/main/java/co/org/ccb/certificados/shared/auth/` para audiencia dual **opt-in** (`security.cognito.backoffice-client-id`; vacío = comportamiento TKT-002); cablear en `SecurityConfig.java` **sin** reabrir JWKS/issuer/CORS ni introducir API key; Green T007
- [x] T014 Cablear `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/SolicitudesApplication.java` con `@Import(SecurityConfig.class)` + `@ComponentScan` de `co.org.ccb.certificados.shared.web` (GlobalExceptionHandler) y del paquete api; health público; JWT Cognito en `/api/v1/**`; MAUC no se valida
- [x] T015 Crear `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/SolicitudesConfig.java` con `@ComponentScan("co.org.ccb.certificados.solicitudes.infrastructure")`; aún sin beans de handlers
- [x] T016 Crear `@RestControllerAdvice` local `ConsultaExceptionHandler` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/ConsultaExceptionHandler.java` (`FormatoInvalidoException` → 400 `VALIDACION`); **no** ampliar `shared-kernel`; Green T008
- [x] T017 Completar placeholders en `solicitudes/solicitudes-api/src/main/resources/application.yml` y `.env.example`: `integrations.inscritos.timeout-ms` (default 5000), CB Resilience4j instancia `inscritos` (mismo COUNT_BASED de 5 fallos que `tienda`), TTL `cache.catalogo-certificados` y `cache.catalogos.{tipo}` por env (incl. `opcionesBusquedaEspecial`), `security.cognito.backoffice-client-id` (autorización DELETE) y `backoffice-scope` (operativo Cognito, no OR), `solicitudes.rate-limit.enabled` — **sin secretos en claro**
- [x] T018 Confirmar que `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/ArchitectureTest.java` y `HealthEndpointTest.java` siguen verdes con el wiring nuevo (domain/application sin Spring/Axis/infra)

**Checkpoint**: App importa shared-auth; formatters RN-12/RN-13; 400 de formato; audiencia backoffice **opt-in** (vacío = TKT-002); YAML de timeouts/caché/CB. User stories pueden empezar.

---

## Phase 3: User Story 1 - Buscar un inscrito en el registro mercantil (Priority: P1) 🎯 MVP

**Goal**: `GET /api/v1/inscritos` autenticado busca en el registro mercantil (POST downstream, timeout 5 s, CB `inscritos`), reenvía `page`/`size` (default 20, máx. 50) y retransmite la página. Matrícula pad-8 y NIT pad-15 **antes** de salir. Sin coincidencias → 200 + CA-01.2. Timeout/caída → 503 + CA-01.4. Sin criterios (tras trim) / NIT inválido / `size`>50 → 400 **sin** POST.

**Independent Test**: Matrícula `12345` → el registro recibe `00012345` y el inscrito trae campos CA-01.1; sin coincidencias → 200 + mensaje CA-01.2 (no 404); NIT con letras → 400 CA-01.5 y cero POST; criterios solo espacios → 400 y cero POST; `size=51` → 400; registro delay > 5 s → 503 CA-01.4; sin JWT → 401/403 (quickstart Escenario 2 / SC-001..005, SC-015).

### Tests + domain for User Story 1 (TDD) ⚠️

> **NOTE: Escribir tests FIRST; deben FALLAR antes de implementar dominio/handlers.**

- [x] T019 [US1] Unit test Red `CriterioBusquedaTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/CriterioBusquedaTest.java`: trim; espacios = ausente; cero criterios de negocio → `FormatoInvalidoException` (`page`/`size` no cuentan); `page` **0-based** default 0 / `size` default 20; `size`>50, `size`≤0, `page`<0 → excepción; matrícula/NIT presentes se normalizan o rechazan — falla hasta T020
- [x] T020 [US1] Green T019: crear `CriterioBusqueda` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/CriterioBusqueda.java`
- [x] T021 [P] [US1] Crear VOs `Inscrito` y `PaginaInscritos` (`content`, `page`, `size`, `totalElements` nullable, `mensaje`) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/` según `data-model.md` (incluir `estadoProponente` / `numeroProponente` para RN-10 en US2)
- [x] T022 [P] [US1] Crear port `InscritosPort` (`buscar(CriterioBusqueda): PaginaInscritos`; timeout/caída → `IntegracionTimeoutException` / `IntegracionNoDisponibleException` con mensaje CA-01.4) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/InscritosPort.java`
- [x] T023 [P] [US1] Unit test `BuscarInscritosHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/BuscarInscritosHandlerTest.java`: matrícula `12345` → port con `00012345`; NIT letras → `FormatoInvalidoException` **antes** del port; criterios vacíos/espacios → excepción sin port; `size=51` sin port; página vacía + mensaje CA-01.2; timeout → excepción de integración CA-01.4 — Red hasta T026
- [x] T024 [P] [US1] IT WireMock `InscritosRestClientIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/rest/InscritosRestClientIT.java`: POST a `INSCRITOS_REST_URL` con criterios ya normalizados + **el mismo** `page`/`size` del canal (MUST NOT sumar 1); mapeo JSON → `PaginaInscritos`; lista vacía (no excepción); delay > 5 s / 5xx / CB abierto → excepción de integración CA-01.4; **no** inventar `totalElements` si el registro no lo envía — Red hasta T027
- [x] T025 [US1] MockMvc `InscritosControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/InscritosControllerTest.java`: 200 con/sin resultados + `data.mensaje` CA-01.2; 400 NIT/criterios/`size`; 401 sin JWT; 503 CA-01.4; envelope `ApiResponse` según `contracts/api-consulta-solicitudes.md`; MUST NOT 404 por “sin resultados” — Red hasta T028

### Implementation for User Story 1

- [x] T026 [US1] Crear `BuscarInscritosQuery` + `BuscarInscritosHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; construir `CriterioBusqueda` y no invocar el port si la validación falla; Green T023
- [x] T027 [US1] Implementar `InscritosRestClient` (Spring RestClient, timeout `integrations.inscritos.timeout-ms`, CB `inscritos`) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/rest/InscritosRestClient.java` (+ config de RestClient en el mismo paquete `.../rest/` o `.../rest/config/`); Green T024
- [x] T028 [US1] Crear `InscritosController` `GET /api/v1/inscritos` (Jakarta Validation de query params) en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/InscritosController.java`; registrar `@Bean` del handler en `SolicitudesConfig.java`; Green T025
- [x] T029 [US1] Verificar que logs INFO de búsqueda no registran NIT ni cuerpo de inscrito; usar `correlationId` + tipo de operación (`InscritosRestClient` / handler / `ConsultaExceptionHandler`)

**Checkpoint**: MVP US1 — búsqueda autenticada paginada por el registro, sin 404 de negocio.

---

## Phase 4: User Story 2 - Consultar los certificados emitibles para una matrícula (Priority: P1)

**Goal**: `GET /api/v1/inscritos/{matricula}/certificados` resuelve **primero** el inscrito (matrícula pad-8); si no existe → 200 vacío CA-02.4 **sin** Tienda y **sin** cachear; si registro caído → 503 CA-01.4 **sin** Tienda; si existe → `obtenerCatalogoCertificadosConValor` + filtro RN-09 (+ RN-10 si estado 2800/2802) + caché Redis `catalogo:certificados:{matricula8}`. Tienda timeout/CB → 503 CA-02.3, no catálogo inventado, no filtrar `TiendaWS`.

**Independent Test**: Matrícula activa → tipos con nombre/descripción/precio **sin** IDs 8, 13, 14, 19–28; proponente 2800/2802 → además sin ID 7; otro estado → ID 7 si Tienda lo ofrece; matrícula inexistente → 200 CA-02.4 y cero Tienda; registro caído → 503 CA-01.4 y cero Tienda; Tienda caída (inscrito resuelto) → 503 CA-02.3; segunda llamada inmediata → HIT de caché (cero registro, cero Tienda); Redis de certificados caído → MISS (sí origen, no 5xx de caché) (quickstart Escenario 3 / SC-006..009, SC-013).

**Depends on**: `InscritosPort` + `Inscrito` (US1 T021/T022/T027). `TiendaCatalogoPort` / `TiendaSoapAdapter` ya entregados (003) — reutilizar, no reescribir.

### Tests + domain for User Story 2 (TDD) ⚠️

- [x] T030 [P] [US2] Unit test Red `CatalogoWebTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/CatalogoWebTest.java`: siempre excluye IDs `{8,13,14,19,20,21,22,23,24,25,26,27,28}`; `excluirId7=true` (estados 2800/2802) excluye también 7; `excluirId7=false` conserva 7 si viene en la lista; no inventa precios ni nombres — falla hasta T031
- [x] T031 [US2] Green T030: crear `TipoCertificado` y `CatalogoWeb.filtrar(...)` (IDs RN-09 como constante de dominio, **no** YAML) en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/`
- [x] T032 [P] [US2] Crear port `CatalogoCertificadosCachePort` (get/put; clave conceptual `catalogo:certificados:{matricula8}`) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/CatalogoCertificadosCachePort.java`
- [x] T033 [P] [US2] Unit test `ConsultarCatalogoCertificadosHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/ConsultarCatalogoCertificadosHandlerTest.java`: HIT caché → cero `InscritosPort` y cero Tienda; MISS + inscrito hallado → `obtenerCatalogoCertificadosConValor` (no la variante sin valor) + RN-09/RN-10 + PUT; lista vacía post-filtro → mensaje CA-02.4 y SÍ cachear; inscrito no resuelto → CA-02.4, **cero** Tienda, **cero** PUT; timeout registro → 503 CA-01.4, cero Tienda, cero PUT; timeout/CB Tienda → excepción/503 con mensaje **CA-02.3** (no `TiendaWS…`), cero PUT; **GET caché lanza → MISS** (sí registro, sí Tienda, cero 5xx de caché); **PUT lanza → 200 igual** — Red hasta T036
- [x] T034 [P] [US2] IT `RedisCatalogoCertificadosCacheAdapterIT` (o unit del adapter con Redis mock/Testcontainer) en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisCatalogoCertificadosCacheAdapterIT.java`: PUT/GET por matrícula 8; TTL `cache.catalogo-certificados.ttl`; claves distintas no se mezclan; Redis/get-put fail-open (`get` → empty, `put` no propaga) — Red hasta T037
- [x] T035 [US2] MockMvc `CatalogoCertificadosControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/CatalogoCertificadosControllerTest.java`: 200 con tipos / 200 vacío CA-02.4; matrícula inválida 400 sin registro ni Tienda; 401; 503 registro = CA-01.4; 503 Tienda = **CA-02.3**; envelope según contrato; MUST NOT 404 de negocio ni filtrar `TiendaWS` — Red hasta T038

### Implementation for User Story 2

- [x] T036 [US2] Crear `ConsultarCatalogoCertificadosQuery` + `ConsultarCatalogoCertificadosHandler` + `ResultadoCatalogoCertificados` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; mapear `TipoCertificadoDisponible` → `TipoCertificado` (`idCertificado`, `descripcionTipoCertificado`, `mensaje` o nombre, `valorCertificado`); timeout/CB Tienda → CA-02.3; GET/PUT caché fallido → MISS / 200 (fail-open); Green T033
- [x] T037 [US2] Implementar `RedisCatalogoCertificadosCacheAdapter` (fail-open: `get` → empty, `put` no lanza, log WARN) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisCatalogoCertificadosCacheAdapter.java`; Green T034
- [x] T038 [US2] Crear `CatalogoCertificadosController` `GET /api/v1/inscritos/{matricula}/certificados` en `solicitudes/solicitudes-api/src/main/java/co/org/ccb/certificados/solicitudes/api/CatalogoCertificadosController.java`; registrar beans en `SolicitudesConfig.java`; Green T035
- [x] T039 [US2] Verificar que el handler **no** usa `@Cacheable` en application; logs sin PII; ArchUnit verde; Redis caído no produce 5xx de caché

**Checkpoint**: US1 + US2 — entrada del flujo estándar (inscrito + catálogo web filtrado) lista para TKT-032/TKT-061.

---

## Phase 5: User Story 3 - Obtener catálogos institucionales para formularios (Priority: P2)

**Goal**: `GET /api/v1/catalogos/{tipo}` (whitelist de **6** slugs). JDBC solo para `tiposDocumento` / `municipios` / `sedes` (`ta_*`). `formasPago`, `opcionesBusqueda` y `opcionesBusquedaEspecial` salen de `CatalogosEstaticos` (cero SQL). Caché Redis TTL **por tipo**, degradación al origen si Redis cae. Tipo desconocido → 404. `DELETE /api/v1/catalogos/cache` solo si `jwt.client_id` == `COGNITO_BACKOFFICE_CLIENT_ID` → 204 + evict de las seis claves; token de canal (con o sin scope) → 403 sin evict; propiedad vacía → 403 fail-closed.

**Independent Test**: Primer GET `tiposDocumento` → JDBC + PUT; segundo inmediato → caché (JDBC no se invoca dos veces); GET `formasPago` / `opcionesBusqueda` / `opcionesBusquedaEspecial` → ítems exactos FR-018 y **cero** JDBC; tipo desconocido → 404; Redis caído → 200 desde origen; DELETE canal (con o sin scope) → 403 y caché intacta; DELETE con `client_id` backoffice → 204 y el siguiente GET es MISS (quickstart Escenario 4 / SC-010, SC-011).

**Independiente de US1/US2** salvo Foundational (auth + YAML TTL).

### Tests for User Story 3 (TDD) ⚠️

- [x] T040 [P] [US3] Unit test Red `TipoCatalogoTest` + `CatalogosEstaticosTest` en `solicitudes/solicitudes-domain/src/test/java/co/org/ccb/certificados/solicitudes/domain/`: slugs `tiposDocumento|municipios|sedes|formasPago|opcionesBusqueda|opcionesBusquedaEspecial`; JDBC vs estático; desconocido → no parseable / señal para 404; ítems exactos FR-018 (`formasPago` 1–2, `opcionesBusqueda` 1–5 con Proponente, `opcionesBusquedaEspecial` 1–4 **sin** Proponente y etiqueta `Matrícula/Inscripción`) — falla hasta T041
- [x] T041 [US3] Green T040: crear enum/whitelist `TipoCatalogo` (fuente JDBC/ESTATICO) + VO `ItemCatalogo` (`id`, `etiqueta`) + `CatalogosEstaticos` en `solicitudes/solicitudes-domain/src/main/java/co/org/ccb/certificados/solicitudes/domain/`
- [x] T042 [P] [US3] Crear ports `CatalogoInstitucionalPort` (solo slugs JDBC) y `CatalogoInstitucionalCachePort` (get/put/evictAll; claves `catalogo:institucional:{tipo}` de los seis slugs) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/`
- [x] T043 [P] [US3] Unit test `ObtenerCatalogoInstitucionalHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/ObtenerCatalogoInstitucionalHandlerTest.java`: HIT → cero origen; MISS JDBC → leer `ta_*` + PUT; MISS estático → `CatalogosEstaticos`, **cero** JDBC, + PUT; Redis/cache fail-open → origen, 200, sin 5xx; tipo desconocido → `RecursoNoEncontradoException` — Red hasta T047
- [x] T044 [P] [US3] Unit test `InvalidarCacheCatalogosHandlerTest` en `solicitudes/solicitudes-application/src/test/java/co/org/ccb/certificados/solicitudes/application/InvalidarCacheCatalogosHandlerTest.java`: `evictAll` de las **seis** claves — Red hasta T047
- [x] T045 [P] [US3] IT JDBC `JdbcCatalogosRepositoryIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/JdbcCatalogosRepositoryIT.java` (Testcontainers SQL Server): mapear **solo** `ta_clase_identificacion`, `ta_municipios`, `ta_Sede`; SQL parametrizado; **prohibido** invocar `SCISP_ObtenerSede` / SP locales; **prohibido** leer `formasPago` / opciones de búsqueda desde BD — Red hasta T048
- [x] T046 [US3] MockMvc `CatalogosControllerTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/CatalogosControllerTest.java`: GET JDBC 200; GET `formasPago` / `opcionesBusqueda` / `opcionesBusquedaEspecial` 200 con ítems FR-018; tipo desconocido 404 `RECURSO_NO_ENCONTRADO`; GET sin JWT 401/403; DELETE con token de canal (con o sin `solicitudes.admin`) 403 **sin** evict; DELETE con `client_id` backoffice 204 y siguiente GET es MISS; JWT de tercer cliente 401; Redis caído en GET → 200 — Red hasta T050

### Implementation for User Story 3

- [x] T047 [US3] Crear `ObtenerCatalogoInstitucionalQuery` + `ObtenerCatalogoInstitucionalHandler` + `InvalidarCacheCatalogosHandler` en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/`; Green T043 y T044
- [x] T048 [US3] Implementar `JdbcCatalogosRepository` con `NamedParameterJdbcTemplate` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/persistence/JdbcCatalogosRepository.java`; Green T045
- [x] T049 [US3] Implementar `RedisCatalogoInstitucionalCacheAdapter` (TTL por tipo desde `cache.catalogos.{tipo}.ttl`; fail-open + log WARN) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/cache/RedisCatalogoInstitucionalCacheAdapter.java`
- [x] T050 [US3] Crear `CatalogosController` (`GET /api/v1/catalogos/{tipo}`, `DELETE /api/v1/catalogos/cache`) + autorización DELETE en `solicitudes-api`: `jwt.client_id` == `security.cognito.backoffice-client-id`; propiedad vacía → 403 fail-closed; token de canal → 403 **aunque** traiga `solicitudes.admin`; **no** reabrir JWKS; registrar beans en `SolicitudesConfig.java`; Green T046

**Checkpoint**: US1–US3 — contratos de consulta publicados; invalidación de caché solo backoffice.

---

## Phase 6: Rate limiting (FR-030 / SC-014)

**Purpose**: Filter Bucket4j + Redis 100 req/s por IP, cupo **compartido** entre los tres GET de negocio; clave `rate:solicitudes:{ip}`; 429 + `Retry-After: 1`; fallback permisivo; health e invalidación de caché excluidos.

**Independent Test**: >100 req/s misma IP mezclando inscritos / certificados / catálogos → 429 + `RATE_LIMIT_EXCEDIDO` + `Demasiadas solicitudes; reintente más tarde`; otra IP OK; Redis down → fail-open + log; `/health` y `DELETE /catalogos/cache` no cuentan (quickstart Escenario 5 / `contracts/rate-limit.md` / SC-014).

**Depends on**: al menos las rutas GET de US1–US3 para el IT completo; el filter puede prototiparse tras US1.

### Tests (TDD) ⚠️

- [x] T051 [P] Unit test `RateLimitFilterTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/ratelimit/RateLimitFilterTest.java`: cupo compartido en `GET /api/v1/inscritos`, `GET .../certificados`, `GET /api/v1/catalogos/{tipo}`; 429 + `Retry-After: 1` + `RATE_LIMIT_EXCEDIDO` + mensaje `Demasiadas solicitudes; reintente más tarde`; IP vía `IpExtractor`; **no** filtra `/health**` ni `DELETE /api/v1/catalogos/cache`; fallback permisivo + log WARN; clave distinta de `rate:descargas:` / `rate:verificacion:` — Red hasta T053
- [x] T052 IT `RateLimitIntegrationTest` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/RateLimitIntegrationTest.java` (Testcontainers Redis `GenericContainer` redis:7-alpine + JWT mock): ráfaga >100/s → 429; segunda IP OK; `/health` y DELETE cache no limitados; Redis detenido → fail-open — Red hasta T054

### Implementation

- [x] T053 Crear `RateLimitConfig` / `RateLimitGate` / `Bucket4jRateLimitGate` (capacidad 100, refill 100/s, key `rate:solicitudes:{ip}`) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/ratelimit/` — patrón de `descargas/.../ratelimit/`; Green T051
- [x] T054 Implementar `RateLimitFilter` (`OncePerRequestFilter` sobre los tres GET; excluir health y DELETE cache) + registrar en el contexto Spring de `solicitudes-api`; respuesta 429 + `RATE_LIMIT_EXCEDIDO` + mensaje `Demasiadas solicitudes; reintente más tarde` alineada a `ApiResponse`; **MUST NOT** añadir `Retry-After` a CORS `exposedHeaders`; Green T052

**Checkpoint**: Canal de solicitudes protegido sin rechazo total si Redis cae.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Calidad transversal, gate SC-003, quickstart y documentación mínima.

- [x] T055 [P] Verificar CORS en los 4 recursos: GET/DELETE/OPTIONS; `exposedHeaders` solo `X-Correlation-Id` (constitución VI); JWT canal en los tres GET; DELETE autorizado solo por `client_id` backoffice (SC-011/SC-012) en tests MockMvc existentes (`InscritosControllerTest`, `CatalogoCertificadosControllerTest`, `CatalogosControllerTest`)
- [x] T056 [P] Revisar logs: sin NIT, documento ni cuerpos de inscrito en INFO; `correlationId` en MDC; 503 de integraciones trazable (`InscritosRestClient`, `TiendaSoapAdapter` ya entregado)
- [x] T057 Crear IT/smoke de latencia SC-003 `BuscarInscritosLatencyIT` en `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/api/BuscarInscritosLatencyIT.java`: P95 < 2 s sobre búsqueda con WireMock rápido / datos representativos; `size=51` sigue siendo 400 con cero POST; gate de regresión local/CI, no carga de producción
- [x] T058 Ejecutar suite: `./gradlew :solicitudes:solicitudes-domain:test :solicitudes:solicitudes-application:test :solicitudes:solicitudes-infrastructure:test :solicitudes:solicitudes-api:test :shared:shared-auth:test` (+ spotless si aplica) — BUILD SUCCESSFUL; cobertura ≥ 80% en `solicitudes-domain`; ArchUnit verde
- [x] T059 Ejecutar validación de `specs/011-consulta-solicitudes/quickstart.md` (Escenarios 1–5)
- [x] T060 [P] Actualizar `README.md` (raíz) y comentario Redis en `.env.example`: `solicitudes-api` 8081 ahora expone inscritos/certificados/catálogos autenticados Cognito, rate limit `rate:solicitudes:{ip}`, enlace a `specs/011-consulta-solicitudes/`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup (T001–T003) — **bloquea** US1–US3
- **User Story 1 (Phase 3)**: Depende de Foundational — 🎯 MVP
- **User Story 2 (Phase 4)**: Depende de Foundational + `InscritosPort`/adaptador REST (US1 T022/T027); reutiliza TiendaWS de 003
- **User Story 3 (Phase 5)**: Depende de Foundational; **independiente** de US1/US2
- **Rate limit (Phase 6)**: Depende de Foundational; IT completa requiere las 3 rutas GET (US1–US3); puede prototipar filter tras US1
- **Polish (Phase 7)**: Depende de las stories del release; T057 requiere US1 operativa

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencia de otras stories — **MVP**
- **User Story 2 (P1)**: Requiere resolución de inscrito (`InscritosPort`) + `MatriculaFormatter`; independiente de catálogos institucionales
- **User Story 3 (P2)**: Independiente de registro mercantil y TiendaWS; mismo auth/wiring; DELETE exige T013 (audiencia opt-in) + T050 (`client_id` backoffice)
- **Rate limit (FR-030)**: Independiente de dominio; se engancha a los tres GET

### Within Each User Story

1. Tests Red (FAIL) antes de implementación
2. Domain/VOs → ports → handlers → REST/JDBC/Redis → controllers
3. Checkpoint antes de la siguiente prioridad

### Parallel Opportunities

- T002–T003 en paralelo tras T001
- T004–T007 en paralelo; T009 puede ir con T004
- Tras Foundational: US3 puede ir en paralelo con US1; US2 tras port/adaptador US1
- Dentro de cada story: tests [P] en paralelo; adapters/handlers según dependencias
- Rate limit filter (T051/T053) puede prototiparse en paralelo tras US1, IT (T052/T054) cuando existan las 3 rutas

---

## Parallel Example: User Story 1

```bash
# Tras T020 (CriterioBusqueda Green), lanzar en paralelo:
Task: "Unit test BuscarInscritosHandlerTest en solicitudes/solicitudes-application/src/test/.../BuscarInscritosHandlerTest.java"
Task: "IT InscritosRestClientIT en solicitudes/solicitudes-infrastructure/src/test/.../InscritosRestClientIT.java"
Task: "Port InscritosPort + VOs Inscrito/PaginaInscritos"
```

## Parallel Example: User Story 3 (independiente de US1/US2)

```bash
Task: "ObtenerCatalogoInstitucionalHandlerTest en solicitudes/solicitudes-application/src/test/..."
Task: "JdbcCatalogosRepositoryIT en solicitudes/solicitudes-infrastructure/src/test/..."
Task: "InvalidarCacheCatalogosHandlerTest en solicitudes/solicitudes-application/src/test/..."
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup
2. Completar Phase 2: Foundational (CRITICAL)
3. Completar Phase 3: User Story 1
4. **STOP and VALIDATE**: búsqueda independiente (quickstart Escenario 2)
5. Demo/deploy parcial si aplica

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 búsqueda inscritos → MVP (desbloquea TKT-061 búsqueda)
3. US2 catálogo certificados → journey solicitante hasta selección (desbloquea TKT-032)
4. US3 catálogos institucionales → formularios + historial `tiposDocumento`
5. Rate limit → protección operativa 100 req/s
6. Polish → SC-003 + quickstart

### Parallel Team Strategy

1. Equipo completa Setup + Foundational
2. Dev A: US1 → US2; Dev B: US3; Dev C: prototipo rate limit tras US1 mínimo
3. Integrar rate limit cuando las 3 rutas GET existan

---

## Notes

- [P] = archivos distintos, sin dependencias pendientes
- [Story] label solo en fases de user story (US1–US3)
- TDD: Red → Green → Refactor; ninguna lógica nueva en domain/application sin prueba previa (FR-029)
- Reutilizar `TiendaCatalogoPort.obtenerCatalogoCertificadosConValor`; no modificar WCF; no JPA; no Liquibase; no frontend; no liquidación
- No cachear 503 ni matrícula no resuelta; no 404 para vacío de negocio (CA-01.2 / CA-02.4)
- Commits convencionales: `feat:`, `fix:`, `test:`, `docs:`
- Stop en cualquier checkpoint para validar la story de forma independiente
