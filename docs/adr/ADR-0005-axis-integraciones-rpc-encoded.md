# ADR-0005 — Apache Axis 1.4 para los clientes SOAP de TiendaWS y SHD (rpc/encoded)

- **Estado:** Aceptada
- **Fecha:** 2026-08-05
- **Decisores:** Arquitectura de Software CCB
- **Ámbito:** `gradle/libs.versions.toml`; módulo `solicitudes-infrastructure` (generación de código + runtime SOAP de TiendaWS/SHD)
- **Relacionado con:** Constitución §I (stack fijo + ADR para deps nuevas), §IV (integraciones SOAP legacy); feature `003-integraciones-soap-legacy`; research D9; [ADR-0004](./ADR-0004-dependencias-integraciones-soap.md) (CXF/Resilience4j/WireMock, sin cambios)

---

## Contexto

Durante la ejecución de `/speckit.implement` (fase de Setup) se inspeccionó el `binding` SOAP real de los 3 WSDL versionados (`ModuloPrincipal.wsdl`, `TiendaWS.wsdl`, `ShdWS.wsdl`), verificación que no se había hecho a nivel de detalle de binding durante `/speckit.plan`/`/speckit.tasks`:

| WSDL | `wsdlsoap:binding style` | `use` | Compatible con CXF `wsdl2java` |
|---|---|---|---|
| `ModuloPrincipal.wsdl` (PUP) | `document` | `literal` | Sí |
| `TiendaWS.wsdl` | `rpc` | **`encoded`** | **No** |
| `ShdWS.wsdl` | `rpc` | **`encoded`** | **No** |

TiendaWS y SHD son servicios generados originalmente por **Apache Axis 1.x** (namespaces `intf`/`impl`, tipos `ArrayOf_<hash>_nillable_<Tipo>` que extienden `soapenc:Array` — la firma característica del *SOAP encoding* de Axis 1.x). Apache CXF **rechaza en tiempo de generación** cualquier WSDL con binding rpc/encoded:

```text
org.apache.cxf.tools.common.ToolException: Rpc/encoded wsdls are not supported with CXF
```

Esto no es un problema de configuración: JAX-WS 2.0 (JSR 224, §5.1) prohíbe explícitamente el soporte de rpc/encoded porque no es WS-I Basic Profile compliant. Ningún flag de CXF 4.x lo habilita. [ADR-0004](./ADR-0004-dependencias-integraciones-soap.md) y `research.md` (D1/D2, versión original) asumieron un único mecanismo de generación (CXF) para las 3 integraciones; esa premisa era incorrecta para TiendaWS/SHD.

## Decisión

Se autoriza añadir al version catalog (consumido únicamente por `solicitudes-infrastructure`, generación de código + runtime de TiendaWS/SHD) las siguientes dependencias de **Apache Axis 1.4**:

| Artefacto | Versión | Uso |
| --- | --- | --- |
| `axis:axis` | 1.4 | Runtime del cliente generado (`org.apache.axis.client.Stub`, `Call`) + herramienta `org.apache.axis.wsdl.WSDL2Java` para generación de código |
| `axis:axis-wsdl4j` | 1.5.1 | Parser WSDL usado internamente por `WSDL2Java` (dependencia runtime documentada de Axis 1.4) |
| `commons-logging:commons-logging` | 1.0.4 | Dependencia runtime de Axis 1.4 |
| `commons-discovery:commons-discovery` | 0.2 | Dependencia runtime de Axis 1.4 |

(`axis-jaxrpc`/`axis-saaj` llegan transitivamente vía la relocación de Maven de `axis:axis:1.4` — no se declaran a mano.)

Mecanismo de generación: una `Configuration` Gradle dedicada (`axisWsdl2Java`) con las dependencias anteriores, consumida por dos tareas `JavaExec` (`wsdl2javaTiendaAxis`, `wsdl2javaShdAxis`) que invocan `org.apache.axis.wsdl.WSDL2Java` con `-p <paquete> -o <directorio>`. No existe plugin Gradle mantenido equivalente a `cxf-codegen-gradle` para Axis 1.4 (herramienta de 2006); se acepta el `JavaExec` manual como excepción puntual a la preferencia general por plugins tipados (D1 de `research.md`), documentada aquí en vez de en una nueva entrada del catálogo de plugins.

Timeout (FR-003, 8 s para ambas integraciones): `((org.apache.axis.client.Stub) port).setTimeout(timeoutMs)` — API nativa de Axis 1.4, equivalente funcional al `HTTPConduit` de CXF usado para PUP. El circuit breaker (Resilience4j, `@CircuitBreaker`) y las 3 excepciones de dominio (`shared-kernel`) son idénticos para las 3 integraciones — Resilience4j envuelve la llamada al método del adaptador, no el cliente SOAP subyacente, así que no distingue CXF de Axis.

Aislamiento de capas: `solicitudes-domain`/`solicitudes-application` **MUST NOT** depender de `org.apache.axis..` (se extiende el INV-1 de ArchUnit, ya existente, que hoy solo prohíbe `org.apache.cxf..`). El código generado por Axis y los adaptadores viven exclusivamente en `solicitudes-infrastructure`, igual que el código generado por CXF.

Fuera de esta ADR: cualquier reemplazo de Axis 1.4 (p. ej. si TiendaWS/SHD migran algún día a un binding document/literal del lado del proveedor) permitiría volver a CXF y retirar esta dependencia sin nueva ADR, siempre que se documente en `research.md`.

## Alternativas consideradas

### Editar una copia local del WSDL (`use="encoded"` → `use="literal"`) y generar con CXF (rechazada)

Es un workaround documentado en la comunidad CXF/JAX-WS y evitaría añadir una dependencia nueva. Se rechaza porque el servicio real serializa los tipos `ArrayOf_*` con `SOAP-ENC:Array` (arrays con `soapenc:arrayType`); forzar un binding "literal" sobre ese mismo WSDL no garantiza que el databinding JAXB de CXF deserialice correctamente esa forma de array — el riesgo de una deserialización silenciosamente incorrecta solo se manifestaría contra el servicio real (SHD/TiendaWS reales), nunca contra WireMock (que reproduce el fixture que el propio equipo escribe). Es un riesgo de calidad de datos de negocio inaceptable para una integración que alimenta la validación de afiliados y el catálogo de certificados.

### Cliente SOAP manual (plantillas de sobre XML + JAXB de mano, sin generador) (rechazada)

Evitaría cualquier dependencia de generación adicional, pero reimplementa a mano la serialización rpc/encoded (incluyendo `multiRef`/`href` para arrays, que Axis maneja internamente) para 4 operaciones — mayor esfuerzo de mantenimiento y mayor superficie de error que reutilizar el generador histórico diseñado exactamente para este encoding, sin ninguna ganancia de tipado adicional frente a los stubs generados por Axis.

### Renunciar a TiendaWS/SHD tipados (rechazada)

US2 (TiendaWS, catálogo/afiliados) y US3 (SHD, matrícula principal) son parte del alcance ya aprobado de `003-integraciones-soap-legacy`; HU-02 y HU-05 (backlog) dependen de estos Ports. No generar cliente tipado violaría FR-002.

## Consecuencias

**Positivas**

- Compatibilidad real con los 2 WSDL rpc/encoded sin reescribir su contrato ni asumir el riesgo de (de)serialización de arrays de la alternativa rechazada.
- El aislamiento de capas (ArchUnit INV-1 extendido) impide que el runtime legacy de Axis se filtre fuera de `solicitudes-infrastructure`; `application`/`domain` solo ven `TiendaCatalogoPort`/`TiendaRepresentantesPort`/`ShdMatriculaPort` (Java puro), igual que con PUP/CXF.
- El circuit breaker y el modelo de excepciones de integración son uniformes entre las 3 integraciones a pesar de usar 2 runtimes SOAP distintos — el consumidor de los Ports no distingue CXF de Axis.

**Negativas / riesgos**

- Apache Axis 1.4 no ha tenido una release desde 2006; es un runtime sin mantenimiento activo y con superficie de supply-chain antigua (Log4Shell-style CVEs históricos en librerías de esa época deben revisarse puntualmente en cada auditoría de dependencias). Mitigación: uso estrictamente interno (nunca expuesto a internet; solo hace llamadas salientes HTTP a TiendaWS/SHD desde `solicitudes-infrastructure`), sin deserializar entrada no confiable de terceros externos al perímetro CCB.
- No existe plugin Gradle mantenido para la generación (`JavaExec` manual sin *up-to-date checks* nativos, a diferencia de `cxf-codegen-gradle` de PUP). Mitigación: encapsulado en 2 tareas `JavaExec` simples y documentadas; sin lógica adicional que mantener más allá de invocar la herramienta.
- Dos runtimes SOAP distintos (CXF para PUP, Axis para TiendaWS/SHD) en el mismo módulo `solicitudes-infrastructure` añaden heterogeneidad. Mitigación: ambos quedan detrás de Ports idénticos en forma (Java puro, mismas 3 excepciones de dominio); la heterogeneidad es interna y no se propaga a `application`/`domain`.

## Cumplimiento y trazabilidad

| Artefacto | Uso |
| --- | --- |
| `gradle/libs.versions.toml` | Declaración de `axis`, `axis-wsdl4j`, `commons-logging`, `commons-discovery` |
| `solicitudes/solicitudes-infrastructure/build.gradle.kts` | `Configuration axisWsdl2Java` + tareas `JavaExec` (`wsdl2javaTiendaAxis`, `wsdl2javaShdAxis`) + runtime Axis |
| `solicitudes/solicitudes-api/src/test/java/.../ArchitectureTest.java` | INV-1 extendido: prohíbe `org.apache.axis..` en `domain`/`application` |
| `specs/003-.../research.md` D9 | Enlace a esta ADR |
| Constitución 1.0.0 §I / §IV | Justificación normativa |

## Referencias

- Constitución §I, §IV
- `specs/003-integraciones-soap-legacy/research.md` (D9)
- [ADR-0004](./ADR-0004-dependencias-integraciones-soap.md) (CXF/Resilience4j/WireMock — sin cambios; sigue aplicando íntegramente a PUP)
- Apache Axis 1.4 — <https://axis.apache.org/axis/> (artefactos y dependencias)
- Apache CXF — `Rpc/encoded wsdls are not supported with CXF` (`JAXWSDefinitionBuilder.checkSupported`)
