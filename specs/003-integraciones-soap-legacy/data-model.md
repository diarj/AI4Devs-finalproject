# Data Model — Integraciones SOAP Legacy (PUP, TiendaWS, SHD)

**Feature**: `003-integraciones-soap-legacy` | **Date**: 2026-08-05

Esta feature no introduce entidades de negocio persistentes. El "modelo" relevante son los **Ports** que `application` expone hacia `domain`/casos de uso, los **DTOs de infraestructura** que mapean las respuestas SOAP, la **jerarquía de excepciones de integración** y el **esquema de configuración de resiliencia**.

## Ports (`solicitudes-application/.../ports/`)

Interfaces puras (sin dependencia de CXF ni de ningún tipo generado); implementadas por los adaptadores en `solicitudes-infrastructure`.

| Port | Método | Entrada | Salida | Excepciones declaradas |
|---|---|---|---|---|
| `PupLiquidacionPort` | `realizarLiquidacion` | `servicioLiquidarId`, datos de la solicitud a liquidar | `LiquidacionResult` (DTO) | `IntegracionTimeoutException`, `IntegracionNoDisponibleException`, `IntegracionFaultException` |
| `TiendaCatalogoPort` | `obtenerCatalogoCertificados` | criterios de negocio (matrícula, tipo de proponente) | `List<TipoCertificadoDisponible>` (DTO) | idem |
| `TiendaRepresentantesPort` | `consultarDetalleMatricula` | `numMatricula` (pad-left 8 dígitos) | `DetalleMatriculaResult` (incluye representantes legales, propietarios, establecimientos) | idem |
| `TiendaRepresentantesPort` | `obtenerSaldoAfiliado` | `numMatricula` | `SaldoAfiliacionResult` | idem |
| `ShdMatriculaPort` | `consultarMatriculaPrincipal` | `numMatricula` | `MatriculaPrincipalResult` | idem |

Todos los métodos son de solo lectura excepto `realizarLiquidacion` (transaccional en el legacy, pero esta feature no gestiona la transacción de negocio — eso es de TKT-032).

## DTOs de infraestructura (contratos, no entidades de dominio ricas)

- **`LiquidacionResult`**: resultado de `RealizarLiquidacion` (PUP) — número de orden/cotización, total liquidado, estado de la liquidación. Campos exactos del mensaje SOAP se confirman al generar el cliente (`wsdl2java`); el DTO de infraestructura mapea 1:1 lo que exponga la respuesta generada.
- **`TipoCertificadoDisponible`**: tipo de certificado, descripción, atributos de expedición (`determinarTipoCertificadoExpedir`/`...Valor`, TiendaWS).
- **`DetalleMatriculaResult`**: `idOrganizacion`/`desIdOrganizacion`, `idEstadoMat`/`desIdEstadoMat`, `idClase`/`desIdClase`, `fecConstitucion`, `fecVigencia` — subconjunto relevante del DTO real `ConsultarDetalleMatriculaOutDTO` (TiendaWS.wsdl, inspección directa durante `/speckit.implement`). **Corrección sobre la versión original de este documento**: `ConsultarDetalleMatriculaOutDTO` NO contiene `representantesLegales`/`propietarios`/`establecimientos` — esos 3 campos pertenecen a `ConsultarInformacionInscritoWsOutDTO` (operación `consultarInscrito`, fuera del alcance de Ports de esta feature). La validación de representante legal para afiliados (AGENTS.md) requerirá, en una feature de negocio posterior, invocar `consultarInscrito` — no cubierto por `TiendaRepresentantesPort` tal como está definido aquí. El adaptador NO expone el DTO completo del WSDL, solo los campos consumidos por Ports.
- **`SaldoAfiliacionResult`**: saldo disponible por matrícula (`obtenerSaldoAfiliado`, TiendaWS).
- **`MatriculaPrincipalResult`**: `numMatriculaEstablecimiento`, `numMatriculaPropietario` (`consultarPropietario`, SHD).

(Se modelan como contratos de infraestructura — Key Entities del spec; las entidades ricas de dominio, si las hay, pertenecen a las features de negocio que consumen estos Ports.)

## Jerarquía de excepciones (`shared-kernel`, nuevas)

```text
DomainException (ya existe)
├── IntegracionTimeoutException       — timeout de una llamada SOAP individual
├── IntegracionNoDisponibleException  — fallback del circuit breaker abierto (sin caché ni default)
└── IntegracionFaultException         — fault de negocio SOAP traducido (p. ej. ErrorServicioFault de PUP)
```

Cada excepción recibe el nombre de la integración (`"PUP"`, `"TiendaWS"`, `"SHD"`) y, cuando aplica, la causa original (`Throwable`) — nunca se propaga la excepción SOAP/CXF cruda hacia `application`/`domain` (FR-006).

### Mapeo a HTTP (extiende `contracts/error-handling.md` de `002-nucleo-compartido-seguridad`)

| Excepción | HTTP | `error.code` |
|---|---|---|
| `IntegracionTimeoutException` | 503 | `SERVICIO_NO_DISPONIBLE` |
| `IntegracionNoDisponibleException` | 503 | `SERVICIO_NO_DISPONIBLE` |
| `IntegracionFaultException` | 502 | `INTEGRACION_FALLO` |

## Esquema de configuración de resiliencia (`application.yml`, todos los perfiles)

Extiende la sección `integrations.*` ya existente (de `004-infraestructura-config-cicd`) con una sección `resilience4j.circuitbreaker.instances.*` paralela, una por integración (`pup`, `tienda`, `shd`):

| Propiedad | Variable de entorno | Default |
|---|---|---|
| `integrations.pup.timeout-ms` (ya existe) | `PUP_TIMEOUT_MS` | `10000` |
| `resilience4j.circuitbreaker.instances.pup.sliding-window-size` | `PUP_CB_WINDOW_SIZE` | `5` |
| `resilience4j.circuitbreaker.instances.pup.minimum-number-of-calls` | `PUP_CB_MIN_CALLS` | `5` |
| `resilience4j.circuitbreaker.instances.pup.failure-rate-threshold` | `PUP_CB_FAILURE_RATE` | `100` |
| `resilience4j.circuitbreaker.instances.pup.wait-duration-in-open-state` | `PUP_CB_WAIT_DURATION` | `30s` |
| `resilience4j.circuitbreaker.instances.pup.permitted-number-of-calls-in-half-open-state` | `PUP_CB_HALF_OPEN_CALLS` | `1` |

(Idéntico patrón para `tienda`/`TIENDA_*` y `shd`/`SHD_*`, reutilizando `integrations.tienda.timeout-ms` / `integrations.shd.timeout-ms` ya existentes.)

## Invariantes verificables

- **INV-1** (ya existente, ArchUnit; **extendido en esta feature**): `solicitudes-domain`/`solicitudes-application` no dependen de `org.apache.cxf..` **ni de** `org.apache.axis..` (research D9 — TiendaWS/SHD usan Axis 1.4 por ser rpc/encoded, incompatibles con CXF; [ADR-0005](../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md)). Los Ports y DTOs de esta feature son Java puro; no se rompe.
- **INV-C1**: Cada Port declara únicamente las 3 excepciones de integración (`IntegracionTimeoutException`, `IntegracionNoDisponibleException`, `IntegracionFaultException`); ningún Port propaga tipos de CXF (`javax.xml.ws.*`, clases generadas) ni de Axis (`org.apache.axis.*`) en su firma.
- **INV-C2**: El circuit breaker de cada integración abre si y solo si las últimas 5 llamadas fallaron (ver research.md D4); verificable con WireMock devolviendo 5 fallos consecutivos seguido de una 6ª llamada que debe fallar rápido sin request real.
- **INV-C3**: Ningún adaptador reintenta automáticamente una llamada fallida (FR-010); verificable contando las invocaciones recibidas por WireMock ante un único fallo simulado (debe ser exactamente 1).

## Transiciones de estado

No aplica: el circuit breaker tiene sus propios estados internos (Resilience4j: `CLOSED` → `OPEN` → `HALF_OPEN` → `CLOSED`/`OPEN`), gestionados enteramente por la librería; esta feature no modela una máquina de estados de negocio.
