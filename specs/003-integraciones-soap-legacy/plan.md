# Implementation Plan: Integraciones SOAP Legacy (PUP, TiendaWS, SHD)

**Branch**: `003-integraciones-soap-legacy` | **Date**: 2026-08-05 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/003-integraciones-soap-legacy/spec.md`

## Summary

Generar clientes SOAP tipados para los tres servicios WCF/legacy —PUP (`ModuloPrincipal`), TiendaWS y SHD— a partir de los WSDL ya versionados en el repositorio, y envolverlos en tres adaptadores de infraestructura (`PupSoapAdapter`, `TiendaSoapAdapter`, `ShdSoapAdapter`) con timeout explícito por integración (10 s / 8 s / 8 s) y circuit breaker (Resilience4j) que abre tras 5 fallos consecutivos. **Generación dividida por binding real del WSDL** (hallazgo de `research.md` D9, no visible en `/speckit.plan` original): PUP es `document/literal` → Apache CXF 4.x + `wsdl2java`; TiendaWS y SHD son **`rpc/encoded`** (generados originalmente por Apache Axis 1.x) → **incompatibles con CXF** (`Rpc/encoded wsdls are not supported with CXF`) → se generan con **Apache Axis 1.4** ([ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)). El fallback del circuit breaker y el mapeo de faults SOAP lanzan siempre una excepción de dominio tipada (`IntegracionTimeoutException` / `IntegracionNoDisponibleException` / `IntegracionFaultException`, nuevas en `shared-kernel`) — uniforme para las 3 integraciones sin importar el runtime SOAP subyacente; no hay reintento automático en el adaptador ni dato cacheado como fallback (clarificaciones de `/speckit.clarify`). `application`/`domain` solo conocen los Ports; el código generado, CXF y Axis quedan aislados en `solicitudes-infrastructure` (ArchUnit INV-1, extendido en esta feature para incluir `org.apache.axis..`). Cada adaptador se prueba con WireMock (éxito, timeout, fault, apertura de circuit breaker) sin depender de los servicios reales.

## Technical Context

**Language/Version**: Java 25 LTS (Eclipse Temurin) — sin cambios respecto al andamiaje (`001`).

**Primary Dependencies**: Para **PUP** (document/literal) — Apache CXF 4.1.7 (`cxf-rt-frontend-jaxws`, `cxf-rt-transports-http`) como runtime del cliente SOAP generado, con `JaxWsProxyFactoryBean` para instanciarlo y `HTTPConduit` para fijar `connectionTimeout`/`receiveTimeout`; plugin Gradle `io.mateo.cxf-codegen` 2.5.0 (tarea tipada `Wsdl2Java`) para generar el código en tiempo de build. Para **TiendaWS/SHD** (rpc/encoded, incompatibles con CXF — research D9) — **Apache Axis 1.4** (`axis:axis`) como generador (`org.apache.axis.wsdl.WSDL2Java`, invocado desde 2 tareas Gradle `JavaExec` propias) y runtime (`org.apache.axis.client.Stub#setTimeout`) ([ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)). Para las 3 integraciones — Resilience4j 2.4.0 vía `resilience4j-spring-boot4` (autoconfigura un `CircuitBreakerRegistry` desde `application.yml`), consumido con la API programática `CircuitBreakerRegistry`/`executeCallable`, no la anotación `@CircuitBreaker` (research D3, refinado en `/speckit.implement` por testabilidad en IT sin `ApplicationContext` completo — y porque `spring-boot-starter-aop` no existe como artefacto publicado para Spring Boot 4.1.x, verificado en Maven Central), uniforme sin importar el runtime SOAP subyacente; WireMock 3.13.2 (`org.wiremock:wiremock` + `org.wiremock:wiremock-junit5`) como doble de servicio SOAP en las pruebas de integración. Todas las dependencias nuevas se justifican en [ADR-0004](../../docs/adr/ADR-0004-dependencias-integraciones-soap.md) (CXF/Resilience4j/WireMock/cxf-codegen) y [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md) (Axis 1.4) (Principio I).

**Storage**: N/A — esta feature no persiste datos; los DTOs SOAP son objetos de infraestructura en memoria, mapeados a Ports que consumirán features de negocio posteriores (p. ej. TKT-032).

**Testing**: JUnit 5 + AssertJ + Mockito (ya provisto por `ccb.java-base`); WireMock (`@WireMockTest`) para IT de cada adaptador cubriendo éxito, timeout, fault SOAP (`ErrorServicioFault` en PUP) y apertura de circuit breaker; ArchUnit ya existente (`solicitudes/.../ArchitectureTest`, INV-1) verifica que `domain`/`application` no dependan de `org.apache.cxf..` — no requiere cambios.

**Target Platform**: JVM en contenedores Linux; el código vive en `solicitudes-infrastructure` (consumido por `solicitudes-api`, puerto 8081). Sin cambios de plataforma ni de despliegue.

**Project Type**: Backend — adaptadores de infraestructura dentro de un monorepo ya existente (no es un servicio nuevo ni tiene superficie de UI).

**Performance Goals**: Cumplir los timeouts fijados por la constitución (PUP 10 s, TiendaWS 8 s, SHD 8 s) sin latencia añadida relevante por el adaptador; sostener el SLA agregado de liquidación P95 < 10 s (Principio XI) cuando estos adaptadores se integren en el flujo de negocio.

**Constraints**: `domain`/`application` MUST NOT depender de `org.apache.cxf..` (INV-1, ArchUnit); los WSDL MUST estar versionados en el repositorio y nunca descargarse en runtime (FR-001, FR-007); el adaptador MUST NOT reintentar automáticamente una llamada fallida (FR-010); el fallback del circuit breaker MUST ser siempre una excepción de dominio de "servicio no disponible", sin dato cacheado ni valor por defecto (FR-004, clarificación); los servicios WCF legacy MUST NOT modificarse (FR-007).

**Scale/Scope**: 3 adaptadores SOAP (PUP, TiendaWS, SHD) + 1 configuración de cliente CXF compartida + 3 IT con WireMock + 3 excepciones nuevas en `shared-kernel` + 3 Ports nuevos en `solicitudes-application` + config de resiliencia externalizada en los 5 perfiles de `application.yml` ya existentes (004) + 1 ADR nueva.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | CXF 4.x, `wsdl2java`/`cxf-codegen` y Resilience4j están explícitamente previstos por el Principio IV; las versiones concretas (CXF 4.1.7, Resilience4j 2.4.0, cxf-codegen 2.5.0, WireMock 3.13.2) se fijan en el version catalog y se justifican en [ADR-0004](../../docs/adr/ADR-0004-dependencias-integraciones-soap.md). Apache Axis 1.4 (TiendaWS/SHD, rpc/encoded — incompatible con CXF, research D9) es una dependencia nueva fuera del stack ya fijado, justificada en [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md). ✅ |
| II. Clean Architecture + CQRS | Alta | Adaptadores y clases generadas (CXF y Axis) viven exclusivamente en `solicitudes-infrastructure`; `application` solo conoce los Ports (`PupLiquidacionPort`, `TiendaCatalogoPort`, `TiendaRepresentantesPort`, `ShdMatriculaPort`); ArchUnit INV-1 (ya existente, extendido en esta feature) rompe el build si `domain`/`application` importan `org.apache.cxf..` **u** `org.apache.axis..`. ✅ |
| III. Base de Datos | N/A | Esta feature no accede a datos. ✅ |
| IV. Integraciones SOAP Legacy | Central | Es el objeto mismo de la feature: CXF 4.x + `wsdl2java`, WSDL versionados en `solicitudes-infrastructure/src/main/resources/wsdl/`, timeouts explícitos (10 s/8 s/8 s), circuit breaker tras 5 fallos consecutivos, sin modificar los servicios legacy. ✅ |
| V. Resiliencia e Idempotencia | Parcial | El circuit breaker + timeout cubren la resiliencia de esta feature; sin reintento automático en el adaptador (FR-010), consistente con "no reintentar sin clave de idempotencia". La idempotencia de negocio (UC-15, doble clic) es de features posteriores que consumirán estos Ports. ✅ (diferido justificado) |
| VI. Autenticación y CORS | N/A | Esta feature no expone endpoints propios; es infraestructura interna consumida por `application`. ✅ |
| VII. Seguridad y Datos | Alta | Los WSDL inspeccionados (PUP, TiendaWS, SHD) no declaran WS-Security ni credenciales embebidas (verificado por inspección directa, ver research.md D-Seg); URLs/timeouts ya se externalizan por variable de entorno (004); sin PII en logs del adaptador. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | FR-008 exige IT con WireMock (éxito, timeout, fault, circuit breaker) escritas antes de cada adaptador; ciclo Red-Green-Refactor por integración (TKT-003). ✅ |
| IX. Calidad | Alta | ArchUnit ya cubre INV-1; nomenclatura española para Ports/excepciones de dominio, inglesa para el paquete de infraestructura `soap`/`config`. ✅ |
| X. Observabilidad | Parcial | Micrometer ya está en `solicitudes-api`; el starter de Resilience4j expone métricas de circuit breaker sin trabajo adicional. Un dashboard específico queda fuera de alcance (Out of Scope del spec, `/speckit.clarify`). ✅ |
| XI. Rendimiento y Capacidad | Alta | Timeouts explícitos evitan cascadas de latencia; el circuit breaker protege el SLA de liquidación P95 < 10 s ante fallos del legacy. ✅ |

**Resultado del gate**: PASS. Las áreas "Parcial/N/A" corresponden a alcance de features posteriores (idempotencia de negocio, dashboards, endpoints), no a violaciones. Sin entradas en *Complexity Tracking*.

## Project Structure

### Documentation (this feature)

```text
specs/003-integraciones-soap-legacy/
├── plan.md                        # Este archivo
├── research.md                    # Phase 0 — decisiones técnicas
├── data-model.md                  # Phase 1 — Ports, DTOs, excepciones, config de resiliencia
├── quickstart.md                  # Phase 1 — guía de validación
├── contracts/
│   ├── soap-adapters.md           # Contrato por adaptador: operaciones, timeout, mapeo de errores
│   └── resilience-config.md       # Contrato de configuración del circuit breaker
├── checklists/
│   └── requirements.md            # Checklist de calidad de la spec (ya existente)
└── tasks.md                       # Phase 2 (generado por /speckit.tasks — NO por /speckit.plan)
```

### Source Code (repository root)

```text
certificados-electronicos/
├── docs/adr/
│   ├── ADR-0004-dependencias-integraciones-soap.md   # justifica CXF/Resilience4j/WireMock/cxf-codegen (PUP)
│   └── ADR-0005-axis-integraciones-rpc-encoded.md    # (+) justifica Axis 1.4 (TiendaWS/SHD, rpc/encoded)
│
├── gradle/libs.versions.toml       # (+) cxf, cxf-codegen (plugin), resilience4j, wiremock, axis
│
├── solicitudes/solicitudes-infrastructure/
│   ├── build.gradle.kts            # (+) plugin cxf-codegen (PUP), Configuration axisWsdl2Java + JavaExec (Tienda/SHD), runtime CXF+Axis, Resilience4j
│   └── src/main/
│       ├── resources/wsdl/         # (+) WSDL versionados (movidos desde /wsdl/ del repo raíz)
│       │   ├── ModuloPrincipal.wsdl    # PUP (renombrado desde wcfccbcertificadoselectronicos.xml) — CXF
│       │   ├── TiendaWS.wsdl           # Axis 1.4 (rpc/encoded)
│       │   └── ShdWS.wsdl              # Axis 1.4 (rpc/encoded)
│       └── java/co/org/ccb/certificados/solicitudes/infrastructure/soap/
│           ├── config/SoapClientConfig.java      # CXF: JaxWsProxyFactoryBean + HTTPConduit (PUP)
│           ├── config/AxisClientConfig.java      # (+) Axis: Stub#setTimeout (TiendaWS/SHD)
│           ├── PupSoapAdapter.java               # implementa PupLiquidacionPort (CXF)
│           ├── TiendaSoapAdapter.java            # implementa TiendaCatalogoPort/TiendaRepresentantesPort (Axis)
│           └── ShdSoapAdapter.java               # implementa ShdMatriculaPort (Axis)
│
├── solicitudes/solicitudes-application/
│   └── src/main/java/co/org/ccb/certificados/solicitudes/application/ports/
│       ├── PupLiquidacionPort.java
│       ├── TiendaCatalogoPort.java
│       ├── TiendaRepresentantesPort.java
│       └── ShdMatriculaPort.java
│
├── shared/shared-kernel/
│   └── src/main/java/co/org/ccb/certificados/shared/kernel/
│       ├── IntegracionTimeoutException.java      # (+)
│       ├── IntegracionNoDisponibleException.java # (+)
│       └── IntegracionFaultException.java        # (+)
│
├── shared/shared-auth/
│   └── src/main/java/co/org/ccb/certificados/shared/web/GlobalExceptionHandler.java  # (+) 3 handlers nuevos
│
├── solicitudes/solicitudes-api/src/main/resources/
│   ├── application.yml             # (+) resilience4j.circuitbreaker.instances.{pup,tienda,shd}.*
│   ├── application-dev.yml … application-prd.yml   # sin cambios estructurales (solo overrides si aplica)
│
└── solicitudes/solicitudes-infrastructure/src/test/java/co/org/ccb/certificados/solicitudes/infrastructure/soap/
    ├── PupSoapAdapterIT.java       # WireMock: éxito, timeout 10s, fault, circuit breaker
    ├── TiendaSoapAdapterIT.java    # WireMock: éxito, timeout 8s, fault, circuit breaker
    └── ShdSoapAdapterIT.java       # WireMock: éxito, timeout 8s, fault, circuit breaker
```

**Structure Decision**: Se reutiliza la estructura de módulos del andamiaje (`001`): todo el código SOAP (generado + adaptadores, tanto CXF como Axis) vive en `solicitudes-infrastructure`, los Ports en `solicitudes-application`, y las excepciones de integración en `shared-kernel` (mismo patrón que `AlmacenamientoNoDisponibleException` de `002`/`006`, reutilizable si otro servicio necesitara consumir estos Ports en el futuro). El `GlobalExceptionHandler` centralizado (`shared-auth`, ya existente desde `002`) se extiende con 3 `@ExceptionHandler` nuevos en vez de crear un manejador de errores separado para `solicitudes`. Los WSDL se relocalizan desde `/wsdl/` (repo raíz, donde llegaron del spike de descarga) a `solicitudes-infrastructure/src/main/resources/wsdl/`, conforme a FR-001; `WSPagos.wsdl` (pasarela de pagos, `servicioId=36`, flujo de redirección sin cliente SOAP) permanece fuera de esta feature — no es PUP/TiendaWS/SHD. **Generación dividida** (research D9, [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)): PUP usa el plugin `cxf-codegen`; TiendaWS/SHD (rpc/encoded, incompatibles con CXF) usan Apache Axis 1.4 vía tareas `JavaExec` propias — ambos runtimes quedan igualmente aislados en `solicitudes-infrastructure` por ArchUnit INV-1 (extendido para prohibir también `org.apache.axis..` en `domain`/`application`).

## Complexity Tracking

> No aplica. El Constitution Check pasó sin violaciones; las áreas "Parcial/N/A" son alcance de otras features, no desviaciones de la constitución.
