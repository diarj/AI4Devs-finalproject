# Contract — Adaptadores SOAP (PUP, TiendaWS, SHD)

**Feature**: `003-integraciones-soap-legacy`

Este contrato define lo que cada adaptador de infraestructura DEBE cumplir. Es verificable por los IT con WireMock (`PupSoapAdapterIT`, `TiendaSoapAdapterIT`, `ShdSoapAdapterIT`) y por ArchUnit (INV-1, extendido en esta feature).

> **Nota (research D9 / [ADR-0005](../../../docs/adr/ADR-0005-axis-integraciones-rpc-encoded.md))**: `TiendaWS.wsdl`/`ShdWS.wsdl` son `rpc/encoded` — incompatibles con CXF `wsdl2java`. `TiendaSoapAdapter`/`ShdSoapAdapter` usan clientes generados por **Apache Axis 1.4**, no CXF. El contrato de comportamiento (C1–C6) es idéntico para las 3 integraciones; solo cambia el mecanismo interno de generación/timeout (`org.apache.axis.client.Stub#setTimeout` en vez de `HTTPConduit`), invisible para `application`/`domain`.

## C1 — Timeout explícito por integración

| Integración | Timeout | Variable de entorno | Comportamiento al exceder |
|---|---|---|---|
| PUP | 10 s | `PUP_TIMEOUT_MS` (default `10000`) | `IntegracionTimeoutException` |
| TiendaWS | 8 s | `TIENDA_TIMEOUT_MS` (default `8000`) | `IntegracionTimeoutException` |
| SHD | 8 s | `SHD_TIMEOUT_MS` (default `8000`) | `IntegracionTimeoutException` |

El timeout infinito queda PROHIBIDO (FR-003): `connectionTimeout` y `receiveTimeout` del `HTTPConduit` MUST fijarse siempre a un valor finito.

## C2 — Operaciones cubiertas por Port (ver data-model.md y research.md D6 para el mapeo a la operación real del WSDL)

| Port | Operación real del WSDL | WSDL fuente |
|---|---|---|
| `PupLiquidacionPort.realizarLiquidacion` | `RealizarLiquidacion` | `ModuloPrincipal.wsdl` |
| `TiendaCatalogoPort.obtenerCatalogoCertificados` | `determinarTipoCertificadoExpedir` / `determinarTipoCertificadoExpedirValor` | `TiendaWS.wsdl` |
| `TiendaRepresentantesPort.consultarDetalleMatricula` | `consultarDetalleMatricula` | `TiendaWS.wsdl` |
| `TiendaRepresentantesPort.obtenerSaldoAfiliado` | `obtenerSaldoAfiliado` | `TiendaWS.wsdl` |
| `ShdMatriculaPort.consultarMatriculaPrincipal` | `consultarPropietario` | `ShdWS.wsdl` |

## C3 — Mapeo de errores (ver data-model.md para el mapeo HTTP completo)

| Situación | Excepción lanzada por el adaptador |
|---|---|
| Respuesta exitosa | (ninguna — se retorna el DTO mapeado) |
| Timeout de la llamada (excede C1) | `IntegracionTimeoutException` |
| Circuit breaker abierto (fallback, tras 5 fallos consecutivos) | `IntegracionNoDisponibleException` |
| Fault SOAP de negocio (p. ej. `ErrorServicioFault` de PUP) | `IntegracionFaultException` |
| Cualquier otra excepción de CXF/red no clasificada | `IntegracionNoDisponibleException` (no se propaga la excepción cruda; FR-006) |

## C4 — Sin reintento automático (FR-010)

Cada intento fallido MUST contarse de inmediato hacia el umbral del circuit breaker (5 fallos consecutivos); el adaptador MUST NOT reintentar la llamada por sí mismo. Verificable en IT: ante un único fallo simulado en WireMock, el adaptador MUST realizar exactamente 1 request (no 2 o más).

## C5 — Doble de servicio en pruebas (WireMock, FR-008)

Cada `*SoapAdapterIT` MUST cubrir, sin depender de los servicios reales:

1. **Éxito**: respuesta SOAP válida → DTO de dominio correctamente mapeado.
2. **Timeout**: WireMock configurado con `withFixedDelay` mayor al timeout de la integración → `IntegracionTimeoutException`.
3. **Fault de negocio**: WireMock responde un SOAP Fault (o, en PUP, un `ErrorServicioFault`) → `IntegracionFaultException`.
4. **Circuit breaker**: 5 fallos consecutivos simulados → la 6ª llamada falla rápido (`IntegracionNoDisponibleException`) SIN que WireMock reciba un 6º request (verificable con `WireMock.verify(exactly(5), ...)`).

## C6 — Aislamiento de capas (ArchUnit, INV-1 extendido en esta feature)

`solicitudes-domain`/`solicitudes-application` MUST NOT depender de `org.apache.cxf..` **ni de** `org.apache.axis..` (INV-1). El código generado por `wsdl2java` (PUP) y por Axis 1.4 `WSDL2Java` (TiendaWS/SHD), y los 3 adaptadores, viven exclusivamente en `solicitudes-infrastructure`.

## C7 — Serialización JAXB de `WcfInDtoEntidad` (WCF Pagos)

`PagosLiquidacionAdapter` (spec 012, `PAGOS_WSDL_URL`) MUST omitir campos `null` en el request. MUST NOT usar `@XmlElement(nillable = true)` en strings del DTO de **entrada**: CXF emitiría `xsi:nil` en cabecera (`ID_SERVICIO`, `NUM_MATRICULA`, `NUM_PROPONENTE`) y en ítems no mapeados; WCF Pagos responde HTTP 500 (`Object reference not set to an instance of an object`). Verificable en `PagosLiquidacionAdapterIT`: el cuerpo MUST NOT contener `xsi:nil`; la cabecera (fuera de `ArrayWcfInDtoEntidad`) MUST NOT contener esos tres elementos. El DTO de **respuesta** (`WcfOutDtoEntidad`) MAY seguir con `nillable` para leer nulos institucionales y MUST declarar `@XmlAnyElement` para miembros extra del DataContract (`ACTIVO`, `ArrayWcfOutDtoEntidad`, …); sin eso CXF falla el unmarshall de un 200 real.
