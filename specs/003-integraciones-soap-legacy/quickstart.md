# Quickstart — Validación de Integraciones SOAP Legacy

**Feature**: `003-integraciones-soap-legacy` | **Date**: 2026-08-05

Guía de validación. No contiene código de implementación.

## Prerrequisitos

- Andamiaje `001` compilando; JDK 25.
- WSDL versionados en `solicitudes-infrastructure/src/main/resources/wsdl/` (ver research.md D8).
- No se requiere acceso a los servicios legacy reales para ninguno de los escenarios siguientes (todos usan WireMock).

## Escenario 1 — Generación de clientes tipados (valida SC-001)

> **Nota (research D9/D9-PUP, [ADR-0005](./ADR-0005-axis-integraciones-rpc-encoded.md))**: PUP es `document/literal` (CXF); TiendaWS/SHD son `rpc/encoded` (incompatibles con CXF) → generados con Apache Axis 1.4. **Validado con acceso real** a la red QA CCB y Maven Central: la generación de TiendaWS/SHD es exitosa sin ajustes; la de PUP (`wsdl2javaPup`) falla de forma reproducible por una colisión de `ObjectFactory` JAXB en un tipo legacy no relacionado con `RealizarLiquidacion` — el SEI/DTOs de PUP realmente usados son de autoría manual (`solicitudes-infrastructure/.../soap/pup/`), no generados; `wsdl2javaPup` queda como intento best-effort que no bloquea el build.

```bash
./gradlew :solicitudes:solicitudes-infrastructure:wsdl2javaTiendaAxis :solicitudes:solicitudes-infrastructure:wsdl2javaShdAxis
```

**Esperado**: `BUILD SUCCESSFUL`; se generan clases Java para `TiendaWS.wsdl`/`ShdWS.wsdl` (Axis 1.4, bajo `build/generated/sources/axisWsdl2Java`) — verificado; el `PortType` generado usa el sufijo `_PortType` (p. ej. `ShdWS_PortType`). ArchUnit (INV-1) sigue pasando (el código generado no es visible desde `domain`/`application`).

## Escenario 2 — Liquidación PUP resiliente (valida US1, SC-002/SC-003)

```bash
./gradlew :solicitudes:solicitudes-infrastructure:test --tests "*PupSoapAdapterIT"
```

**Esperado**:
- Respuesta exitosa de WireMock → `LiquidacionResult` mapeado correctamente.
- Delay de WireMock > 10 s → `IntegracionTimeoutException`.
- 5 fallos consecutivos simulados → la 6ª llamada lanza `IntegracionNoDisponibleException` sin que WireMock reciba un 6º request (`verify(exactly(5), ...)`).

## Escenario 3 — Catálogo y representantes TiendaWS (valida US2)

```bash
./gradlew :solicitudes:solicitudes-infrastructure:test --tests "*TiendaSoapAdapterIT"
```

**Esperado**: `consultarDetalleMatricula`/`obtenerSaldoAfiliado`/`determinarTipoCertificadoExpedir` mapeados a DTOs; timeout a 8 s; circuit breaker igual que en Escenario 2.

## Escenario 4 — Matrícula principal SHD (valida US3)

```bash
./gradlew :solicitudes:solicitudes-infrastructure:test --tests "*ShdSoapAdapterIT"
```

**Esperado**: `consultarPropietario` mapeado a `MatriculaPrincipalResult`; timeout a 8 s; circuit breaker igual que en Escenario 2.

## Escenario 5 — Fault de negocio traducido (valida FR-006)

- En `PupSoapAdapterIT`, WireMock responde un SOAP Fault `ErrorServicioFault`.

**Esperado**: se lanza `IntegracionFaultException` (nunca la excepción CXF cruda ni un fault SOAP sin traducir).

## Escenario 6 — Sin reintento automático (valida FR-010)

- En cualquier `*SoapAdapterIT`, simular un único fallo (sin llegar a abrir el circuit breaker).

**Esperado**: WireMock recibe exactamente 1 request (no reintentos); se lanza la excepción correspondiente en la primera llamada del caller.

## Escenario 7 — Separación de capas (valida FR-009, SC-005)

```bash
./gradlew build
```

**Esperado**: `BUILD SUCCESSFUL`; el `ArchitectureTest` de `solicitudes` (INV-1) falla si alguna clase de `domain`/`application` importa `org.apache.cxf..` **o** `org.apache.axis..`.

## Referencias

- [contracts/soap-adapters.md](./contracts/soap-adapters.md)
- [contracts/resilience-config.md](./contracts/resilience-config.md)
- [data-model.md](./data-model.md) · [research.md](./research.md) (D9: generación dividida CXF/Axis)
- [ADR-0004](../../docs/adr/ADR-0004-dependencias-integraciones-soap.md) (CXF/Resilience4j/WireMock)
- [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md) (Axis 1.4 — TiendaWS/SHD)
