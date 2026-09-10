# Implementation Plan: Flujo estándar de liquidación, pago, emisión y devolución

**Branch**: `012-flujo-estandar-solicitudes` | **Date**: 2026-08-14 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/012-flujo-estandar-solicitudes/spec.md`

## Summary

Implementar el segundo corte del microservicio `solicitudes` (puerto 8081) para EPIC-04 (TKT-032 a TKT-036 / HU-03, HU-10, HU-11, HU-15, HU-16): liquidación estándar contra **WCF Pagos** (`servicioId=36`, `TipoSolicitud=1`, `id_servicio_neg_virtual=10`, contrato `WcfInDtoEntidad` + `idSolicitudAplicativo`), carrito ≤ 100 unidades, pasarela si total > $0, pago en cero si total = $0, notificación de PDF (códigos en `dbo.certificados`) y devolución de solicitudes PAGADAS. Continúa spec 011. Clean Architecture + CQRS + TDD. Sin MAUC, afiliados servicio 4, SHD, especiales, depósitos, portal ni DDL.

## Technical Context

**Language/Version**: Java 25 LTS (Eclipse Temurin); Spring Boot 4.1.x; Gradle 9.x (Kotlin DSL).

**Primary Dependencies**: Spring Web / Validation / JDBC / Mail / Security OAuth2 Resource Server (`shared-auth`), Apache CXF + Resilience4j (`PupSoapAdapter` ya entregado), Spring RestClient (Lambda de encriptación), Spring Data Redis (Lettuce), Bucket4j, JavaMailSender, JUnit 5, Mockito, AssertJ, ArchUnit, MockMvc, WireMock, GreenMail, Testcontainers (SQL Server, Redis).

**Storage**: SQL Server 2022 — tablas existentes `sv_solicitante`, `sv_solicitud`, `sv_preliquidacion`, `sv_cotizaciones`, `sv_trazabilidad`, `dbo.certificados`, `ta_trazabilidad_api_notificarCertificados`, `ta_trazabilidad_api_devolverCertificados`. Redis 7 — rate limit (`rate:solicitudes:{ip}`), locks de idempotencia en vuelo, cola de reintento de correo. Sin Liquibase / sin DDL en esta feature.

**Testing**: TDD obligatorio (Red → Green → Refactor) por capa: domain (máquina de estados, tope 100, fecha 31-dic, código 14 chars) → application (handlers Mockito) → JDBC IT (rollback atómico) → WireMock IT (PUP ya cubierto; Lambda) → GreenMail IT → MockMvc (auth canal/backoffice, callback, 422/409/503) → concurrencia de doble clic. Cobertura ≥ 80 % en `solicitudes-domain`. ArchUnit: domain/application sin Spring ni infrastructure.

**Target Platform**: JVM en contenedores Linux; servicio `solicitudes-api` en 8081; Compose local (SQL Server + Redis).

**Project Type**: Microservicio REST (Cognito M2M en canal; audiencia backoffice opt-in; callback de pasarela con prueba institucional) dentro del monorepo Gradle (módulos existentes `solicitudes-domain` / `solicitudes-application` / `solicitudes-infrastructure` / `solicitudes-api`).

**Performance Goals**: Liquidación P95 < 10 s (SC-006 / RNF-02). Encriptación ≤ 2 s. Rate limit 100 req/s por IP compartido con los GET de spec 011.

**Constraints**: JWT canal en liquidación y URL de pago; PUT estado/devolución solo `client_id` de backoffice (fail-closed); callback autenticado por la pasarela, no por Cognito; matrícula pad-8 antes de WCF Pagos; tope 100 unidades; fecha límite 31-dic año en curso; VENCIDA derivada (sin job); idempotencia de liquidación solo en vuelo; códigos 14 alfanuméricos / 60 días en `dbo.certificados`; sin SP locales; sin JPA; sin secretos en YAML; CORS `*.ccb.org.co`; MAUC no protege estos recursos; liquidación estándar **siempre** WCF Pagos servicio 36 (MUST NOT CEA / `PUP_WSDL_URL`).

**Scale/Scope**: 5 recursos REST nuevos + extensión del rate limit + persistencia JDBC del flujo + reuso de PUP + Lambda + SMTP + locks Redis. Envelope `ApiResponse`. Mensajes estables CA-03.2 / CA-10.4 / CA-16.2 / CA-16.3.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Java 25, Spring Boot 4.1, SQL Server, Redis 7, Cognito. CXF/PUP, RestClient, Bucket4j ya en el monorepo. JavaMail + GreenMail justificados en [ADR-0006](../../docs/adr/ADR-0006-dependencias-smtp-flujo-estandar.md). ✅ |
| II. Clean Architecture + CQRS | Alta | Commands + handlers en `application` (Java puro, beans en `SolicitudesConfig`); domain con máquina de estados; JDBC/SOAP/SMTP/Redis en `infrastructure`; controllers en `api`. ArchUnit existente. ✅ |
| III. Base de Datos | **Central** | Solo `NamedParameterJdbcTemplate`; dos TX JDBC (TX1 solicitante+solicitud+grafo 6 **antes** de WCF Pagos; TX2 `num_cliente`+cotización+grafo 13 **después**; sin `sv_preliquidacion`); SOAP fuera de la TX (constitución 2.0.0); sin JPA; sin Liquibase; sin invocar SP locales ni `SCISP_InsertaCodigosVerificacion`. Códigos → `dbo.certificados`. ✅ |
| IV. Integraciones SOAP | Alta | Reutiliza `PupSoapAdapter` (timeout 10 s, CB `pup`, `servicioId=36`). No modifica WCF. Lambda 2 s + CB `encriptacion`. Pasarela = redirect, no SOAP. ✅ |
| V. Resiliencia e Idempotencia | **Central** | Idempotencia en vuelo (liquidación) y 200 idempotente (callback PAGADA, emisión, devolución). Timeouts explícitos; CB; fallback permisivo de Redis. Sin job de vencimiento. ✅ |
| VI. Auth y CORS | **Central** | Resource Server en canal; backoffice por `client_id` (mismo opt-in 011); callback con cadena local `permitAll` + prueba institucional (excepción constitucional VI 1.3.0; no reabre JWKS/issuer/CORS). MAUC no se usa. ✅ |
| VII. Seguridad y Protección de Datos | Alta | Jakarta Validation en borde; sin PII/tokens en logs; secretos solo por env; pad de matrícula en dominio. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Tests primero por capa según TKT-032..036, con las correcciones del spec (sin job VENCIDA; idempotencia solo en vuelo). ✅ |
| IX. Calidad | Alta | Dominio en español (`LiquidarSolicitudHandler`, `CodigoVerificacion`); infra/config en inglés; commits convencionales. ✅ |
| X. Observabilidad | Alta | `correlationId`; logs JSON; alertas operativas estructuradas; timer Micrometer de liquidación. ✅ |
| XI. Rendimiento y Capacidad | Alta | P95 liquidación < 10 s; Bucket4j + Redis 100 req/s; PUP 10 s / Lambda 2 s. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS — sin violaciones que requieran Complexity Tracking.

**Re-evaluación post-Phase 1**: PASS. Contratos y data-model no introducen JPA, DDL, frontend, MAUC ni servicio CEA 4/34/35. El `SecurityFilterChain` local del callback es aditivo, no reabre el Resource Server y queda cubierto por la excepción VI 1.3.0. VENCIDA se deriva. La idempotencia de liquidación no reutiliza órdenes ya respondidas. WCF Pagos queda fuera de las TX JDBC (III 2.0.0). Enmienda 2026-09-01: el SOAP de liquidación estándar es WCF Pagos, no CEA.

## Project Structure

### Documentation (this feature)

```text
specs/012-flujo-estandar-solicitudes/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── api-flujo-estandar.md
│   ├── pasarela.md
│   ├── idempotencia.md
│   ├── rate-limit.md
│   └── error-mapping.md
└── tasks.md             # /speckit-tasks — NO creado aquí
```

### Source Code (repository root)

```text
shared/
├── shared-kernel/          # DomainException, ApiResponse, ReglaNegocioException,
│                           # ConflictoEstadoException, RecursoNoEncontradoException, Integracion*
├── shared-auth/            # SecurityConfig Resource Server + CORS (NO reabrir JWKS/issuer)
└── shared-web/             # CorrelationIdFilter, IpExtractor, GlobalExceptionHandler

solicitudes/
├── solicitudes-domain/                 # Java puro
│   └── .../domain/
│       ├── MatriculaFormatter          # YA EXISTE — reutilizar
│       ├── Solicitud, Solicitante, Carrito, LineaCarrito
│       ├── Cotizacion, CodigoVerificacion
│       ├── EstadoSolicitud, FechaLimitePago
│       ├── LimiteSolicitudException    # o ReglaNegocioException
│       └── MensajesFlujoEstandar
├── solicitudes-application/            # Java puro
│   └── .../application/
│       ├── ports/
│       │   ├── PupLiquidacionPort      # YA EXISTE — liquidar(36, …); extender LiquidacionResult
│       │   ├── SolicitudPersistenciaPort
│       │   ├── EncriptacionPort
│       │   ├── PasarelaAutenticidadPort
│       │   ├── CodigoVerificacionPort
│       │   ├── NotificacionCorreoPort
│       │   ├── ColaReintentoCorreoPort
│       │   └── IdempotenciaLiquidacionPort
│       ├── LiquidarSolicitudCommand + LiquidarSolicitudHandler
│       ├── ObtenerUrlPagoQuery + ObtenerUrlPagoHandler
│       ├── ConfirmarPagoCommand + ConfirmarPagoHandler
│       ├── NotificarCertificadoCommand + NotificarCertificadoHandler
│       └── DevolverSolicitudCommand + DevolverSolicitudHandler
├── solicitudes-infrastructure/
│   └── .../infrastructure/
│       ├── soap/PupSoapAdapter         # YA EXISTE — mapear itemsLiquidados
│       ├── persistence/                # JdbcSolicitudRepository, JdbcCodigos, auditoría API
│       ├── rest/EncriptacionRestClient
│       ├── mail/SpringEmailNotificationAdapter
│       ├── pasarela/PasarelaPagoUrlBuilder, HmacPasarelaAutenticidadAdapter
│       ├── cache/RedisIdempotenciaAdapter, RedisEmailRetryAdapter
│       └── ratelimit/RateLimitFilter   # ampliar paths de canal
└── solicitudes-api/
    ├── SolicitudesConfig.java          # @Bean handlers nuevos
    ├── BackofficeAccess.java           # client_id == backoffice (fail-closed)
    ├── LiquidacionesController.java    # POST /api/v1/liquidaciones
    ├── PagoController.java             # GET .../pago-url
    ├── PasarelaCallbackController.java # POST /api/v1/pagos/confirmacion
    ├── EstadoSolicitudController.java  # PUT .../estado
    ├── DevolucionController.java       # PUT .../devolucion
    └── PasarelaCallbackSecurityConfig  # FilterChain local permitAll del callback
```

**Structure Decision**: Extender el monorepo real de 4 módulos `solicitudes-*`. Handlers Java puro cableados como `@Bean` en `SolicitudesConfig` (patrón 011/008). Reutilizar `PupLiquidacionPort` y `MatriculaFormatter`. Rate limit: mismo filtro y misma clave Redis, más dos paths de canal. Security vía `shared-auth`; JWKS/issuer/CORS no se reabren; audiencia backoffice opt-in reutilizada. El callback de pasarela usa una cadena local, no un cambio global de `SecurityConfig`.

## Complexity Tracking

> Sin violaciones de constitución que justifiquen desviaciones.
