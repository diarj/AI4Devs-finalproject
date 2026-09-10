# ADR-0004 — Dependencias Gradle de las integraciones SOAP legacy (PUP, TiendaWS, SHD)

- **Estado:** Aceptada
- **Fecha:** 2026-08-05
- **Decisores:** Arquitectura de Software CCB
- **Ámbito:** `gradle/libs.versions.toml`; módulo `solicitudes-infrastructure` (generación de código + runtime SOAP + circuit breaker); pruebas de integración de `solicitudes-infrastructure`
- **Relacionado con:** Constitución §I (stack fijo + ADR para deps nuevas), §IV (integraciones SOAP legacy, timeouts, circuit breaker), §V (resiliencia); feature `003-integraciones-soap-legacy`; research D1–D4, D7

---

## Contexto

El microservicio `solicitudes` (TKT-003 / EPIC-01) necesita:

- Generar clientes Java tipados a partir de tres WSDL legacy (PUP, TiendaWS, SHD) versionados en el repositorio, sin modificar los servicios legacy (Principio IV).
- Proteger cada llamada con un timeout explícito (10 s / 8 s / 8 s) y un circuit breaker que abra tras 5 fallos consecutivos (Principio IV/V).
- Probar cada adaptador con un doble de servicio SOAP en CI, sin depender de los servicios reales (FR-008).

El catálogo `gradle/libs.versions.toml` aún no declara ningún artefacto de Apache CXF, de generación `wsdl2java`, de Resilience4j ni de WireMock. Constitución §I exige que toda dependencia nueva se justifique con un ADR aprobado.

## Decisión

Se autoriza añadir al version catalog (y consumir en `solicitudes-infrastructure` según capa/alcance de test) las siguientes dependencias:

| Área | Librería / artefacto | Versión | Uso |
| --- | --- | --- | --- |
| Generación de código | Plugin Gradle `io.mateo.cxf-codegen` (`cxf-codegen-gradle`) | 2.5.0 | Tarea `Wsdl2Java` (wrapper de `wsdl2java` con caching incremental) para generar clientes desde los WSDL versionados |
| Runtime SOAP | `org.apache.cxf:cxf-rt-frontend-jaxws`, `org.apache.cxf:cxf-rt-transports-http` | 4.1.7 | `JaxWsProxyFactoryBean` + `HTTPConduit` para instanciar los puertos generados y fijar timeouts |
| Circuit breaker | `io.github.resilience4j:resilience4j-spring-boot4` | 2.4.0 (Resilience4j) | `CircuitBreakerRegistry` autoconfigurado desde `application.yml`, consumido con la API programática (`executeCallable`) — sin `spring-boot-starter-aop` (research D3, actualizado en `/speckit.implement`: el artefacto no existe para Spring Boot 4.1.x y no se necesita sin la anotación declarativa `@CircuitBreaker`) |
| Test — doble de servicio SOAP | `org.wiremock:wiremock` (incluye la extensión JUnit5 `@WireMockTest`; `wiremock-junit5` solo existe como módulo separado desde 4.0.0-beta.\*, evitada) + `org.wiremock:wiremock-jetty12` (el Jetty embebido en `wiremock` queda inutilizable por la versión de Jetty forzada por el BOM de Spring Boot 4.1.x; este módulo aporta un `HttpServerFactory` compatible vía `ServiceLoader`, hallazgo de `/speckit.implement`) | 3.13.2 | IT de cada adaptador (éxito, timeout, fault, circuit breaker) sin servicios reales |

Reglas de versionado:

- Se fijan versiones explícitas en el catalog para las cuatro áreas: ninguna está gestionada por el BOM de Spring Boot 4.1.x.
- `resilience4j-spring-boot4` es la primera versión estable de Resilience4j con soporte oficial de Spring Boot 4 (publicada 2026); si surge una incompatibilidad de arranque en la implementación, se autoriza sin nueva ADR sustituir el mecanismo de integración por la API programática de `resilience4j-circuitbreaker` (núcleo, sin autoconfiguración Spring) — no es un cambio de librería, solo de mecanismo de cableado.
- Se evita explícitamente la línea `wiremock` `4.0.0-beta.*` (pre-release) en favor de la última estable `3.13.2`.
- Secrets/endpoints de las integraciones ya se gestionan por variable de entorno (`004-infraestructura-config-cicd`); esta ADR no introduce ningún secreto nuevo.

Fuera de esta ADR: cambios de stack base (sustituir CXF por otro framework SOAP, sustituir Resilience4j por otra librería de resiliencia) requieren ADR nuevo.

## Alternativas consideradas

### `JavaExec` manual invocando `WSDLToJava` (rechazada)

Funciona y es el enfoque documentado por Apache CXF/Maven, pero no ofrece *up-to-date checks* nativos de Gradle y exige mantener a mano el classpath de `cxf-tools-wsdlto-*`. El plugin `cxf-codegen-gradle` cubre lo mismo con menos mantenimiento y está activamente mantenido (último push 2026-04).

### `spring-cloud-starter-circuitbreaker-resilience4j` (rechazada)

Añadiría Spring Cloud como dependencia transitiva sin que el monorepo lo use en ningún otro punto; `resilience4j-spring-boot4` provee la misma capacidad de autoconfiguración sin ese acoplamiento.

### Spring WS (`WebServiceTemplate`) en vez de CXF + `wsdl2java` (rechazada)

Constitución §IV fija explícitamente Apache CXF 4.x + `wsdl2java`; Spring WS usaría un stack de marshalling distinto y duplicaría capacidades ya cubiertas por el generador JAXB de CXF.

### Implementación manual de circuit breaker (contador + estado) (rechazada)

Reinventa una librería madura (detección de estado `OPEN`/`HALF_OPEN`/`CLOSED`, métricas, configuración externalizable) sin ninguna ganancia frente a Resilience4j.

## Consecuencias

**Positivas**

- Cumple constitución §I (deps justificadas) y §IV/§V (CXF + circuit breaker + timeout explícito).
- Una sola ADR cubre el conjunto de dependencias de las tres integraciones SOAP de esta feature.
- El plugin `cxf-codegen-gradle` y `resilience4j-spring-boot4` mantienen el build 100% Gradle Kotlin DSL sin introducir Maven ni Spring Cloud.

**Negativas / riesgos**

- Superficie de supply-chain adicional (CXF, Resilience4j, WireMock, plugin de terceros `cxf-codegen-gradle`). Mitigación: versiones fijadas en el catalog centralizado + revisión en PR.
- `resilience4j-spring-boot4` es reciente (primera versión estable para Boot 4); mitigación de compatibilidad documentada arriba (mecanismo programático como plan B, sin cambiar de librería).
- El plugin `cxf-codegen-gradle` no es oficial de Apache (es un proyecto de terceros activamente mantenido); mitigación: es un wrapper delgado sobre las clases oficiales de `org.apache.cxf:cxf-tools-wsdlto-*`, reemplazable por el enfoque `JavaExec` manual (D1, alternativa) sin cambiar el runtime generado si el plugin dejara de mantenerse.

## Adenda — Validación real (sesión posterior de `/speckit.implement`, con acceso a red)

Al ejecutar el build real contra Maven Central y la red QA de CCB se confirmaron/ajustaron varios puntos de esta ADR:

- **PUP**: el WSDL versionado tenía un defecto de codificación (`encoding="utf-16"` declarado, bytes reales UTF-8 — corregido, una línea). Tras corregirlo, `wsdl2javaPup` (CXF) sigue fallando de forma reproducible por una colisión de `ObjectFactory` JAXB en un tipo del esquema legacy no relacionado con `RealizarLiquidacion` (ver research D9-PUP). El SEI/DTOs de PUP son de **autoría manual** (JAX-WS/JAXB, campos verificados contra el XSD real), no generados; la tarea `wsdl2JavaPup` permanece en el build como intento best-effort (no bloquea `compileJava`). Esto **no invalida** el uso de CXF como runtime (`JaxWsProxyFactoryBean` sigue siendo el mecanismo de invocación) — solo el origen del código del SEI.
- **TiendaWS/SHD (Axis 1.4)**: generación exitosa sin ajustes; los tipos generados usan el sufijo `_PortType` (p. ej. `ShdWS_PortType`), detalle de convención de Axis no anticipable sin generación real.
- **`spring-boot-starter-aop` no existe publicado para Spring Boot 4.1.x** (verificado directamente en Maven Central) — no se necesita de todos modos, ver research D3 (API programática del circuit breaker, no `@CircuitBreaker` declarativo).
- **`org.wiremock:wiremock-junit5` no existe como módulo separado en la línea 3.x** (solo desde `4.0.0-beta.*`) — la extensión JUnit5 va en el artefacto principal `wiremock`.
- **Conflicto de Jetty**: el BOM de Spring Boot 4.1.x fuerza `jetty-bom:12.1.10`, incompatible con el Jetty 11 embebido por defecto en `wiremock` y con el Jetty 12.0.x que trae `wiremock-jetty12`. Se añade `org.wiremock:wiremock-jetty12` + exclusión de `org.eclipse.jetty*` de `wiremock` + `resolutionStrategy.eachDependency` forzando `12.1.10` en `testRuntimeClasspath`.
- **CXF `HttpClientHTTPConduit`** (default en CXF 4.x) mostró truncamiento de respuestas con delay/error 5xx en los IT con WireMock/Jetty 12; se fuerza el conduit clásico (`-Dorg.apache.cxf.transport.http.forceURLConnection=true` en la tarea `test`) para estabilidad de los escenarios de timeout.

Ninguno de estos hallazgos cambia las decisiones de esta ADR (CXF/Resilience4j/WireMock siguen siendo las librerías correctas); son ajustes de configuración/compatibilidad de versión descubiertos al ejecutar el build real, documentados aquí y en research.md (D9-PUP, D9-Jetty/Spring) para no repetir el mismo diagnóstico.

## Cumplimiento y trazabilidad

| Artefacto | Uso |
| --- | --- |
| `gradle/libs.versions.toml` | Declaración de librerías (tarea de Setup en `tasks.md`) |
| `solicitudes/solicitudes-infrastructure/build.gradle.kts` | Consumo del plugin + runtime CXF + Resilience4j + WireMock (test) |
| `specs/003-.../research.md` D1–D4, D7 | Enlace a esta ADR |
| Constitución 1.0.0 §I / §IV / §V | Justificación normativa |

## Referencias

- Constitución §I, §IV, §V
- `specs/003-integraciones-soap-legacy/research.md` (D1, D2, D3, D4, D7)
- `specs/003-integraciones-soap-legacy/contracts/soap-adapters.md`
- `specs/003-integraciones-soap-legacy/contracts/resilience-config.md`
- [ADR-0003](./ADR-0003-dependencias-verificacion-publica.md) (precedente de formato y de rechazo de Resilience4j para *rate limiting*, no para circuit breaker)
