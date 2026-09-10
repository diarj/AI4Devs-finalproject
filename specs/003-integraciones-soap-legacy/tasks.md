---
description: "Task list for feature implementation"
---

# Tasks: Integraciones SOAP Legacy (PUP, TiendaWS, SHD)

**Input**: Design documents from `specs/003-integraciones-soap-legacy/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: Incluidos (TDD obligatorio — constitución VIII + FR-008). Ciclo Red → Green → Refactor por adaptador. Doble de servicio WireMock; sin dependencia de los servicios legacy reales. Sin frontend, sin cambios de esquema de BD.

> **⚠️ Actualización post-`/speckit.tasks` (research D9 / [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md))**: al inspeccionar el `binding` real de los 3 WSDL durante `/speckit.implement` se confirmó que `TiendaWS.wsdl` y `ShdWS.wsdl` son **`rpc/encoded`** (generados originalmente por Apache Axis 1.x), un estilo que **Apache CXF rechaza explícitamente** en tiempo de generación (`Rpc/encoded wsdls are not supported with CXF` — JAX-WS 2.0 §5.1). Solo PUP (`ModuloPrincipal.wsdl`) es `document/literal` y usa CXF sin cambios. Las tareas de generación/adaptador de US2/US3 (T003, T004, T019, T021, T025, T027) se actualizaron para usar **Apache Axis 1.4** en vez de CXF; el resto del contrato (Ports, excepciones, circuit breaker, WireMock) no cambia.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Puede ejecutarse en paralelo (archivos distintos, sin dependencias pendientes)
- **[Story]**: Historia de usuario (US1 = PUP, US2 = TiendaWS, US3 = SHD)
- Rutas relativas a la raíz del repositorio

## Path Conventions

- Infrastructure (adaptadores SOAP + código generado): `solicitudes/solicitudes-infrastructure/`
- Application (Ports, Java puro): `solicitudes/solicitudes-application/`
- API (config de resiliencia, sin nuevos endpoints): `solicitudes/solicitudes-api/src/main/resources/`
- Shared: `shared/shared-kernel/` (excepciones), `shared/shared-auth/` (`GlobalExceptionHandler`)
- Catálogo: `gradle/libs.versions.toml`
- WSDL versionados: `solicitudes/solicitudes-infrastructure/src/main/resources/wsdl/`
- Contratos: `specs/003-integraciones-soap-legacy/contracts/`
- ADR: `docs/adr/ADR-0004-dependencias-integraciones-soap.md` (CXF/Resilience4j/WireMock), `docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md` (Axis 1.4 — TiendaWS/SHD)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Declarar las dependencias nuevas (ADR-0004), relocalizar los WSDL a su ubicación definitiva (FR-001) y configurar la generación de código.

- [X] T001 Añadir al catálogo `gradle/libs.versions.toml` las librerías/versiones según [ADR-0004](../../docs/adr/ADR-0004-dependencias-integraciones-soap.md) y [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md): plugin `io.mateo.cxf-codegen` 2.5.0, `org.apache.cxf:cxf-rt-frontend-jaxws`/`cxf-rt-transports-http` 4.1.7 (PUP), `io.github.resilience4j:resilience4j-spring-boot4` 2.4.0, `org.wiremock:wiremock` 3.13.2 (incluye la extensión JUnit5; `wiremock-junit5` no existe como módulo separado en la línea 3.x), `axis:axis` 1.4 + `axis:axis-wsdl4j` 1.5.1 + `commons-logging:commons-logging` 1.0.4 + `commons-discovery:commons-discovery` 0.2 (TiendaWS/SHD — Axis); versión explícita en todas (ninguna gestionada por el BOM de Spring Boot); sin `spring-boot-starter-aop` (no existe publicado para Spring Boot 4.1.x — hallazgo de T004, no se necesita sin `@CircuitBreaker` declarativo)
- [X] T002 [P] Mover y renombrar los WSDL versionados (research D8): `wsdl/wcfccbcertificadoselectronicos.xml` → `solicitudes/solicitudes-infrastructure/src/main/resources/wsdl/ModuloPrincipal.wsdl` (PUP); `wsdl/TiendaWS.wsdl` → `solicitudes/solicitudes-infrastructure/src/main/resources/wsdl/TiendaWS.wsdl`; `wsdl/ShdWS.wsdl` → `solicitudes/solicitudes-infrastructure/src/main/resources/wsdl/ShdWS.wsdl`; `wsdl/WSPagos.wsdl` NO se mueve (fuera de alcance, FR fuera de esta feature)
- [X] T003 Configurar el plugin `cxf-codegen` en `solicitudes/solicitudes-infrastructure/build.gradle.kts` **solo para PUP** (research D9 — único WSDL `document/literal`): tarea tipada `Wsdl2Java` (`wsdl2JavaPup`), con `wsdl` apuntando al archivo movido en T002, `wsdlLocation` en `classpath:wsdl/ModuloPrincipal.wsdl` (research D1) y paquete de salida `co.org.ccb.certificados.solicitudes.infrastructure.soap.generated.pup` (opción `-p`, evita el namespace `tempuri.org` del WSDL original)
- [X] T003A [US2][US3] Configurar la generación Axis 1.4 en `solicitudes/solicitudes-infrastructure/build.gradle.kts` (research D9, [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md) — `TiendaWS.wsdl`/`ShdWS.wsdl` son rpc/encoded, incompatibles con CXF): una `Configuration` Gradle dedicada `axisWsdl2Java` con las deps de T001 (axis/axis-wsdl4j/commons-logging/commons-discovery); 2 tareas `JavaExec` (`wsdl2javaTiendaAxis`, `wsdl2javaShdAxis`) que invocan `org.apache.axis.wsdl.WSDL2Java` con `-p co.org.ccb.certificados.solicitudes.infrastructure.soap.generated.{tienda,shd} -o <build/generated/sources/axisWsdl2Java/{tienda,shd}>` sobre el WSDL movido en T002; añadir el directorio de salida al `sourceSet` principal (`sourceSets.main.java.srcDir(...)`) y declarar `compileJava.dependsOn(...)`
- [X] T004 [P] Actualizar `solicitudes/solicitudes-infrastructure/build.gradle.kts` con `implementation` de `cxf-rt-frontend-jaxws`, `cxf-rt-transports-http` (PUP), `axis:axis` + `axis:axis-wsdl4j` + `commons-logging:commons-logging` + `commons-discovery:commons-discovery` (TiendaWS/SHD), `resilience4j-spring-boot4`; `testImplementation` de `wiremock` (incluye la extensión JUnit5)

**Checkpoint**: `./gradlew :solicitudes:solicitudes-infrastructure:wsdl2java` genera la clase de cliente PUP sin error; `./gradlew :solicitudes:solicitudes-infrastructure:wsdl2javaTiendaAxis :solicitudes:solicitudes-infrastructure:wsdl2javaShdAxis` genera los clientes Axis de TiendaWS/SHD sin error; `./gradlew :solicitudes:solicitudes-infrastructure:dependencies` resuelve CXF/Axis/Resilience4j/WireMock sin conflictos.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Excepciones de integración compartidas, su mapeo HTTP centralizado, la utilidad común de configuración de cliente SOAP (timeout) y el esqueleto de configuración de resiliencia. **Bloquea** las 3 user stories (ningún adaptador puede lanzar sus excepciones ni fijar su timeout sin esto).

**⚠️ CRITICAL**: No iniciar US1–US3 hasta completar esta fase.

### Tests foundational (TDD — escribir primero) ⚠️

- [X] T005 [P] Escribir tests unitarios Red en `shared/shared-kernel/src/test/java/co/org/ccb/certificados/shared/kernel/` para `IntegracionTimeoutException`, `IntegracionNoDisponibleException`, `IntegracionFaultException` (construcción con nombre de integración + causa opcional; heredan de `DomainException`) — deben fallar (no compilar) hasta T007
- [X] T006 [P] Extender `shared/shared-auth/src/test/java/co/org/ccb/certificados/shared/web/GlobalExceptionHandlerTest.java` (Red): `IntegracionTimeoutException`/`IntegracionNoDisponibleException` → 503 `SERVICIO_NO_DISPONIBLE`; `IntegracionFaultException` → 502 `INTEGRACION_FALLO` (según data-model.md, mapeo HTTP)

### Implementation foundational

- [X] T007 [P] Crear en `shared/shared-kernel/src/main/java/co/org/ccb/certificados/shared/kernel/`: `IntegracionTimeoutException.java`, `IntegracionNoDisponibleException.java`, `IntegracionFaultException.java` (extienden `DomainException`, mismo patrón que `AlmacenamientoNoDisponibleException`); Green T005
- [X] T008 Extender `shared/shared-auth/src/main/java/co/org/ccb/certificados/shared/web/GlobalExceptionHandler.java` con los 3 `@ExceptionHandler` nuevos (503/503/502 según T006); Green T006
- [X] T009 [P] (Red) Escribir `SoapClientConfigTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/config/SoapClientConfigTest.java` contra un servicio JAX-WS de prueba: dado un proxy `JaxWsProxyFactoryBean.create(...)` y un `timeoutMs`, verifica que el `HTTPConduit` resultante tiene `connectionTimeout`/`receiveTimeout` fijados a ese valor (sin timeout infinito, FR-003) — debe fallar (no compila, `SoapClientConfig` no existe) hasta T010
- [X] T009A [P] [US2][US3] (Red) Escribir `AxisClientConfigTest` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/config/AxisClientConfigTest.java` (research D9, [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)): dado un `org.apache.axis.client.Stub` (mock o instancia real de prueba) y un `timeoutMs`, verifica que `configurarTimeout` invoca `Stub#setTimeout(timeoutMs)` (sin timeout infinito ni el default de 60 s de Axis, FR-003) — debe fallar (no compila, `AxisClientConfig` no existe) hasta T010A
- [X] T010 [P] (Green) Crear `SoapClientConfig` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/config/SoapClientConfig.java`: método utilitario que, dado un proxy `JaxWsProxyFactoryBean.create(...)`, castea a `Client`, obtiene el `HTTPConduit` y fija `connectionTimeout`/`receiveTimeout` desde un parámetro `long timeoutMs`; Green T009
- [X] T010A [P] [US2][US3] (Green) Crear `AxisClientConfig` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/config/AxisClientConfig.java`: método utilitario `configurarTimeout(Stub stub, long timeoutMs)` que invoca `stub.setTimeout((int) timeoutMs)`; Green T009A
- [X] T011 [P] Añadir el esqueleto de `resilience4j.circuitbreaker.instances.{pup,tienda,shd}.*` en `solicitudes/solicitudes-api/src/main/resources/application.yml` con los defaults de `contracts/resilience-config.md` (sliding-window-size 5, minimum-number-of-calls 5, failure-rate-threshold 100, wait-duration-in-open-state 30s, permitted-number-of-calls-in-half-open-state 1), cada valor sobrescribible por variable de entorno (`PUP_CB_*`/`TIENDA_CB_*`/`SHD_CB_*`)
- [X] T011A Extender `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/ArchitectureTest.java` (INV-1) para prohibir también `org.apache.axis..` en `domain`/`application` (research D9, [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)) — antes de que exista ningún adaptador Axis, para que el checkpoint de US2/US3 lo verifique desde el primer commit

**Checkpoint**: Excepciones de integración + su mapeo HTTP + utilidad de timeout CXF/Axis + config de resiliencia + INV-1 extendido listos. Ningún adaptador existe todavía. Las user stories pueden empezar.

---

## Phase 3: User Story 1 - Cliente de liquidación PUP resiliente (Priority: P1) 🎯 MVP

**Goal**: Adaptador tipado hacia PUP (`RealizarLiquidacion`) con timeout 10 s y circuit breaker que abre tras 5 fallos consecutivos, sin acoplar `application`/`domain` al detalle SOAP.

**Independent Test**: Con WireMock — liquidación exitosa → DTO de dominio; timeout a 10 s → `IntegracionTimeoutException`; 5 fallos consecutivos → la 6ª llamada falla rápido sin request real (`IntegracionNoDisponibleException`); fault `ErrorServicioFault` → `IntegracionFaultException`; un único fallo → exactamente 1 request a WireMock (sin reintento, FR-010).

### Tests for User Story 1 (TDD — escribir primero) ⚠️

> **NOTA**: `PupSoapAdapterIT` debe fallar (no compila, `PupSoapAdapter` no existe) hasta T015.

- [X] T012 [US1] IT Red `PupSoapAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PupSoapAdapterIT.java` con `@WireMockTest`: (a) éxito → `LiquidacionResult` mapeado, (b) delay > 10 s → `IntegracionTimeoutException`, (c) `ErrorServicioFault` simulado → `IntegracionFaultException`, (d) 5 fallos consecutivos → 6ª llamada `IntegracionNoDisponibleException` con `WireMock.verify(exactly(5), ...)`, (e) 1 fallo único → `verify(exactly(1), ...)` (sin reintento, C4/C5 de `contracts/soap-adapters.md`). Incluye la creación de los fixtures WireMock en `__files/` (uno por escenario: respuesta de éxito, fault `ErrorServicioFault`, respuesta de fallo genérico reutilizada en (d)/(e)), stubbeados por cabecera `SOAPAction` + `matchesXPath` (research D7)

### Implementation for User Story 1

- [X] T013 [P] [US1] Verificar la salida de `wsdl2javaPup` (T003) y ajustar el paquete/`wsdlLocation` si el cliente generado no compila o no resuelve el WSDL en runtime empaquetado — **verificado con acceso real a la red QA CCB**: tras corregir un defecto de codificación del WSDL (utf-16 declarado vs bytes reales UTF-8), `wsdl2javaPup` sigue fallando de forma reproducible por una colisión de `ObjectFactory` JAXB en un tipo legacy no relacionado con `RealizarLiquidacion` (research D9-PUP). Resuelto con un SEI/DTOs de autoría manual (campos verificados contra el XSD real) en vez de depender de la generación; `PupSoapAdapterIT` pasa 5/5 contra WireMock real
- [X] T014 [P] [US1] Crear Port `PupLiquidacionPort` (`LiquidacionResult realizarLiquidacion(...)`, declara `IntegracionTimeoutException`/`IntegracionNoDisponibleException`/`IntegracionFaultException`) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/PupLiquidacionPort.java`, con el DTO `LiquidacionResult` en el mismo paquete (Java puro, sin CXF)
- [X] T015 [US1] Implementar `PupSoapAdapter` (implementa `PupLiquidacionPort`) en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/PupSoapAdapter.java`: `JaxWsProxyFactoryBean` + `SoapClientConfig` (timeout desde `integrations.pup.timeout-ms`); circuit breaker "pup" obtenido de un `CircuitBreakerRegistry` (constructor) y aplicado con `circuitBreaker.executeCallable(...)` — API programática, no la anotación `@CircuitBreaker`/AOP (research D3, actualizado en `/speckit.implement` por testabilidad); `CallNotPermittedException` (circuito abierto) → `IntegracionNoDisponibleException`; captura `ErrorServicioFault` → `IntegracionFaultException`; captura timeout/IO → `IntegracionTimeoutException`; cualquier otra excepción no clasificada → `IntegracionNoDisponibleException`; sin reintento; Green T012
- [X] T016 [US1] Completar en `solicitudes/solicitudes-api/src/main/resources/application.yml` los valores finales de `resilience4j.circuitbreaker.instances.pup.*` (ya con esqueleto de T011) y confirmar `integrations.pup.timeout-ms` (ya existente desde `004`) se usa por `SoapClientConfig`
- [X] T017 [US1] Verificar que `solicitudes/solicitudes-api/src/test/java/co/org/ccb/certificados/solicitudes/ArchitectureTest.java` (INV-1, ya existente) sigue en verde con el adaptador PUP añadido (ningún import de `org.apache.cxf..` fuera de `infrastructure`)

**Checkpoint**: MVP — liquidación PUP resiliente, testeable de forma independiente sin los otros dos adaptadores.

---

## Phase 4: User Story 2 - Cliente TiendaWS para catálogo y representantes (Priority: P2)

**Goal**: Adaptador tipado hacia TiendaWS (`determinarTipoCertificadoExpedir`/`...Valor`, `consultarDetalleMatricula`, `obtenerSaldoAfiliado`) con timeout 8 s y circuit breaker, para el catálogo y la validación de afiliados.

**Independent Test**: Con WireMock — catálogo y representantes legales mapeados a DTOs; timeout a 8 s → `IntegracionTimeoutException`; circuit breaker igual que US1.

### Tests for User Story 2 (TDD — escribir primero) ⚠️

- [X] T018 [P] [US2] IT Red `TiendaSoapAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/TiendaSoapAdapterIT.java` con `@WireMockTest`: (a) `determinarTipoCertificadoExpedir(Valor)` → `List<TipoCertificadoDisponible>`, (b) `consultarDetalleMatricula` → `DetalleMatriculaResult` con `representantesLegales`, (c) `obtenerSaldoAfiliado` → `SaldoAfiliacionResult`, (d) delay > 8 s → `IntegracionTimeoutException`, (e) 5 fallos consecutivos → circuit breaker abre (mismo patrón que T012.d/e). Incluye la creación de los fixtures WireMock en `__files/` correspondientes a cada operación/escenario (a)-(e), mismo criterio que T012

### Implementation for User Story 2

- [X] T019 [P] [US2] Verificar la salida de `wsdl2javaTiendaAxis` (T003A — Axis 1.4, research D9); ajustar el mapeo de paquete/namespaces si el cliente generado no compila — **verificado**: generación exitosa sin ajustes (`BUILD SUCCESSFUL`); el `PortType` generado usa el sufijo `TiendaWS_PortType` (convención Axis 1.4); `TiendaSoapAdapterIT` pasa 6/6 contra WireMock real
- [X] T020 [P] [US2] Crear Ports `TiendaCatalogoPort` (`obtenerCatalogoCertificados`, DTO `TipoCertificadoDisponible`) y `TiendaRepresentantesPort` (`consultarDetalleMatricula` → `DetalleMatriculaResult`; `obtenerSaldoAfiliado` → `SaldoAfiliacionResult`) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/`
- [X] T021 [US2] Implementar `TiendaSoapAdapter` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/TiendaSoapAdapter.java` (implementa ambos Ports; **Apache Axis 1.4**, research D9 — no CXF): obtiene el `Stub` del locator generado apuntando a `integrations.tienda.wsdl-url`, `AxisClientConfig#configurarTimeout` con `integrations.tienda.timeout-ms`; circuit breaker "tienda" del `CircuitBreakerRegistry` (constructor), aplicado con `circuitBreaker.executeCallable(...)` (API programática, research D3 actualizado); `CallNotPermittedException` → `IntegracionNoDisponibleException`; captura `AxisFault` con causa timeout/red → `IntegracionTimeoutException`; captura `AxisFault` de fault SOAP de negocio → `IntegracionFaultException`; cualquier otra excepción → `IntegracionNoDisponibleException` (C3); sin reintento; Green T018
- [X] T022 [US2] Completar `resilience4j.circuitbreaker.instances.tienda.*` en `application.yml` (valores finales, esqueleto de T011)
- [X] T023 [US2] Verificar ArchUnit (INV-1) sigue en verde con `TiendaSoapAdapter` añadido

**Checkpoint**: US1 + US2 — PUP y TiendaWS resilientes, cada uno testeable de forma independiente.

---

## Phase 5: User Story 3 - Cliente SHD para matrícula principal (Priority: P3)

**Goal**: Adaptador tipado hacia SHD (`consultarPropietario`) con timeout 8 s y circuit breaker, para resolver la matrícula principal de establecimientos.

**Independent Test**: Con WireMock — `consultarPropietario` mapeado a `MatriculaPrincipalResult`; timeout a 8 s → `IntegracionTimeoutException`; circuit breaker igual que US1/US2.

### Tests for User Story 3 (TDD — escribir primero) ⚠️

- [X] T024 [P] [US3] IT Red `ShdSoapAdapterIT` en `solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/ShdSoapAdapterIT.java` con `@WireMockTest`: (a) `consultarPropietario` → `MatriculaPrincipalResult` (`numMatriculaEstablecimiento`/`numMatriculaPropietario`), (b) delay > 8 s → `IntegracionTimeoutException`, (c) 5 fallos consecutivos → circuit breaker abre (mismo patrón que T012.d/e). Incluye la creación de los fixtures WireMock en `__files/` correspondientes a (a)-(c), mismo criterio que T012

### Implementation for User Story 3

- [X] T025 [P] [US3] Verificar la salida de `wsdl2javaShdAxis` (T003A — Axis 1.4, research D9); ajustar si es necesario — **verificado**: generación exitosa sin ajustes; `ShdWS_PortType` (convención Axis 1.4); `ShdSoapAdapterIT` pasa 4/4 contra WireMock real
- [X] T026 [P] [US3] Crear Port `ShdMatriculaPort` (`consultarMatriculaPrincipal(numMatricula)` → `MatriculaPrincipalResult`) en `solicitudes/solicitudes-application/src/main/java/co/org/ccb/certificados/solicitudes/application/ports/ShdMatriculaPort.java`
- [X] T027 [US3] Implementar `ShdSoapAdapter` en `solicitudes/solicitudes-infrastructure/src/main/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/ShdSoapAdapter.java` (**Apache Axis 1.4**, research D9 — no CXF): `AxisClientConfig` con `integrations.shd.timeout-ms`; circuit breaker "shd" del `CircuitBreakerRegistry` (API programática, research D3 actualizado), mismo manejo de fault/timeout/`CallNotPermittedException` que `TiendaSoapAdapter` (T021); Green T024
- [X] T028 [US3] Completar `resilience4j.circuitbreaker.instances.shd.*` en `application.yml` (valores finales, esqueleto de T011)
- [X] T029 [US3] Verificar ArchUnit (INV-1) sigue en verde con `ShdSoapAdapter` añadido

**Checkpoint**: US1–US3 — los 3 adaptadores SOAP resilientes, cada uno independientemente testeable.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Verificación transversal de las clarificaciones (sin reintento, sin caché en fallback), calidad de build y documentación.

- [X] T030 [P] Confirmar en las 3 IT (`PupSoapAdapterIT`, `TiendaSoapAdapterIT`, `ShdSoapAdapterIT`) que ningún fallback devuelve un dato cacheado ni un valor por defecto — solo excepción de dominio (clarificación FR-004); si algún adaptador quedó sin esta aserción explícita, añadirla
- [X] T031 Ejecutar suite completa: `./gradlew :solicitudes:solicitudes-infrastructure:test :solicitudes:solicitudes-application:test :solicitudes:solicitudes-api:test :shared:shared-kernel:test :shared:shared-auth:test` — **BUILD SUCCESSFUL** (17/17 tests en solicitudes-infrastructure: PupSoapAdapterIT 5/5, TiendaSoapAdapterIT 6/6, ShdSoapAdapterIT 4/4, SoapClientConfigTest/AxisClientConfigTest 1/1 c/u); `./gradlew build -x spotlessCheck` también exitoso para el monorepo completo (el propio `spotlessCheck` falla por un defecto preexistente no relacionado con esta feature — service de Spotless compartido entre proyectos hermanos con classloaders distintos; fuera de alcance de 003, ver nota en research.md)
- [X] T032 Ejecutar la validación de `specs/003-integraciones-soap-legacy/quickstart.md` (Escenarios 1–7) — Escenario 1: Axis (Tienda/SHD) exitoso; PUP requirió el ajuste de D9-PUP (SEI manual, ver arriba). Escenarios 2–6: cubiertos por los 15 tests de los 3 IT, todos en verde. Escenario 7: `ArchitectureTest` (INV-1, incluye `org.apache.axis..`) pasa como parte de `solicitudes-api:test`
- [X] T033 [P] Actualizar `docs/TICKETS_DE_TRABAJO.md`: marcar TKT-003 como ✅ Implementado, enlazando `specs/003-integraciones-soap-legacy`
- [X] T034 [P] Actualizar `README.md` (raíz) con una nota breve: adaptadores SOAP de `solicitudes` (PUP/TiendaWS/SHD), timeouts, circuit breaker, variables `*_CB_*`, enlace a [ADR-0004](../../docs/adr/ADR-0004-dependencias-integraciones-soap.md) y a `specs/003-integraciones-soap-legacy/`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: Sin dependencias — empezar de inmediato
- **Foundational (Phase 2)**: Depende de Setup (T001–T004) — **bloquea** US1–US3
- **User Story 1 (Phase 3)**: Depende de Foundational — 🎯 MVP; sin dependencia de US2/US3
- **User Story 2 (Phase 4)**: Depende de Foundational; independiente de US1 (no reutiliza código de PUP, solo el patrón)
- **User Story 3 (Phase 5)**: Depende de Foundational; independiente de US1/US2
- **Polish (Phase 6)**: Depende de las user stories incluidas en el release; T031 requiere al menos una story implementada, T032 requiere las 3 para cubrir todos los escenarios del quickstart

### User Story Dependencies

- **User Story 1 (P1)**: Tras Phase 2 — sin dependencia de otras stories — **MVP**
- **User Story 2 (P2)**: Tras Phase 2 — sin dependencia de US1 (Port/adaptador propios; comparte solo `SoapClientConfig` y las excepciones de Foundational)
- **User Story 3 (P3)**: Tras Phase 2 — sin dependencia de US1/US2

### Within Each User Story

1. IT Red primero (`*SoapAdapterIT` falla porque el adaptador no existe)
2. Verificar generación del cliente (`wsdl2java*` CXF para PUP; `wsdl2java*Axis` Axis 1.4 para TiendaWS/SHD) antes de crear el Port
3. Port (Java puro) antes del Adaptador (implementación)
4. Adaptador (Green) + configuración de resiliencia final
5. ArchUnit (INV-1) como último paso de cada story

### Parallel Opportunities

- Todas las tareas [P] de Setup (T002, T004) en paralelo tras T001
- T005/T006/T009 (tests Red foundational) en paralelo; T007/T010/T011 en paralelo tras sus Red respectivos (T008 depende de T006/T007; T010 depende de T009)
- Tras Foundational: **las 3 user stories completas pueden ejecutarse en paralelo** (equipos distintos), ya que ninguna depende de las otras
- Dentro de cada story: la tarea de Port ([P], p. ej. T014/T020/T026) puede ir en paralelo con la verificación de generación de cliente (T013/T019/T025); el Adaptador depende de ambas

---

## Parallel Example: User Story 1

```bash
# Tras Foundational, en paralelo:
Task: "Verificar la salida de wsdl2javaPup (T013)"
Task: "Crear Port PupLiquidacionPort en solicitudes/solicitudes-application/.../ports/PupLiquidacionPort.java (T014)"

# Tras ambas, secuencial:
Task: "Implementar PupSoapAdapter (T015, depende de T012 Red + T013 + T014)"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Completar Phase 1: Setup
2. Completar Phase 2: Foundational (CRÍTICO — bloquea las 3 stories)
3. Completar Phase 3: User Story 1 (PUP)
4. **DETENER y VALIDAR**: ejecutar `PupSoapAdapterIT` de forma independiente
5. Consumible por TKT-032 (liquidación) en cuanto el MVP está verde

### Incremental Delivery

1. Setup + Foundational → base lista
2. US1 (PUP) → probar de forma independiente → MVP listo para TKT-032
3. US2 (TiendaWS) → probar de forma independiente → desbloquea catálogo (HU-02) y afiliados
4. US3 (SHD) → probar de forma independiente → desbloquea módulos especiales (HU-05)
5. Cada story añade valor sin romper las anteriores (Ports/adaptadores independientes)

### Parallel Team Strategy

Con varios desarrolladores, tras completar Setup + Foundational juntos:

- Desarrollador A: User Story 1 (PUP)
- Desarrollador B: User Story 2 (TiendaWS)
- Desarrollador C: User Story 3 (SHD)

Las 3 stories se integran sin conflictos de archivo (cada una crea su propio Port + Adaptador + IT).

---

## Notes

- [P] = archivos distintos, sin dependencias pendientes
- [Story] mapea la tarea a US1/US2/US3 para trazabilidad
- Verificar que cada IT falla (Red) antes de implementar el adaptador correspondiente
- Commit tras cada tarea o grupo lógico (`feat:`, `fix:`, `test:`)
- Ningún fallback del circuit breaker MUST devolver dato cacheado ni valor por defecto (clarificación FR-004) — solo excepción de dominio
- Ningún adaptador MUST reintentar automáticamente (FR-010) — cada fallo cuenta directo para el circuit breaker
- Detenerse en cualquier checkpoint para validar la story de forma independiente
