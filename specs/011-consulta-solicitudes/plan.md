# Implementation Plan: Consulta inicial del servicio de solicitudes

**Branch**: `011-consulta-solicitudes` | **Date**: 2026-08-13 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/011-consulta-solicitudes/spec.md`

## Summary

Implementar el primer corte de consulta del microservicio `solicitudes` (puerto 8081) para EPIC-04 (TKT-030, TKT-031, TKT-037 / HU-01, HU-02 / RF-01, RF-02, RF-08, RF-35, RF-36): búsqueda paginada de inscritos en el registro mercantil (REST, timeout 5 s); catálogo web de certificados por matrícula (TiendaWS ya entregado + RN-09/RN-10, resolviendo el inscrito primero); catálogos institucionales (JDBC `ta_*` para documento/municipios/sedes; listas fijas de dominio para formas de pago y opciones de búsqueda, incluida la especial de no afiliados) con caché Redis de TTL por tipo e invalidación solo con credencial de backoffice. Rate limit compartido 100 req/s por IP en los GET de negocio, fallback permisivo. Clean Architecture + CQRS + TDD. Sin liquidación, carrito, MAUC, frontend ni DDL nuevo.

## Technical Context

**Language/Version**: Java 25 LTS (Eclipse Temurin); Spring Boot 4.1.x; Gradle 9.x (Kotlin DSL).

**Primary Dependencies**: Spring Web / Validation / JDBC / Security OAuth2 Resource Server (`shared-auth`), Spring RestClient (registro mercantil), Apache Axis 1.4 + Resilience4j (TiendaWS ya entregado, ADR-0005), Spring Data Redis (Lettuce), Bucket4j (+ extensión Redis), JUnit 5, Mockito, AssertJ, ArchUnit, MockMvc, WireMock, Testcontainers (SQL Server, Redis).

**Storage**: SQL Server 2022 — tablas de catálogo existentes (`ta_clase_identificacion`, `ta_municipios`, `ta_Sede`) para `tiposDocumento` / `municipios` / `sedes`. `formasPago`, `opcionesBusqueda` y `opcionesBusquedaEspecial` son listas fijas de dominio (sin tabla). Redis 7 — caché de catálogos institucionales, caché del catálogo de certificados por matrícula, buckets de rate limit (`rate:solicitudes:{ip}`). Sin Liquibase en esta feature.

**Testing**: TDD obligatorio (Red → Green → Refactor) por capa: domain/application unitarios → WireMock IT (REST inscritos) → JDBC IT (catálogos) → MockMvc / SpringBootTest (auth, caché, rate limit). Cobertura ≥ 80 % en `solicitudes-domain`. ArchUnit: domain/application sin Spring ni infrastructure.

**Target Platform**: JVM en contenedores Linux; servicio `solicitudes-api` en 8081; Compose local (SQL Server + Redis).

**Project Type**: Microservicio REST autenticado (Cognito M2M) dentro del monorepo Gradle (módulos existentes `solicitudes-domain` / `solicitudes-application` / `solicitudes-infrastructure` / `solicitudes-api`).

**Performance Goals**: Búsqueda P95 < 2 s (SC-003 / RNF-01). Rate limit 100 req/s por IP compartido entre los tres GET de negocio.

**Constraints**: JWT Cognito obligatorio en los GET de negocio; `DELETE /catalogos/cache` solo si `jwt.client_id` es el de backoffice (403 con token de canal); `page` 0-based reenviado sin conversión; matrícula pad-left 8 y NIT pad-left 15 antes de salir; página `size` máximo 50; timeout REST 5 s / TiendaWS 8 s (503 de Tienda = CA-02.3); no cachear 503 ni matrícula no resuelta; sin secretos en YAML; CORS `*.ccb.org.co`; MAUC no protege estos recursos; sin liquidación/carrito/frontend.

**Scale/Scope**: 4 endpoints REST + filter de rate limit + adaptador REST de inscritos + reuso de `TiendaCatalogoPort` + JDBC de catálogos + dos cachés Redis. Envelope `ApiResponse`. Mensajes de negocio estables CA-01.2 / CA-01.4 / CA-01.5 / CA-02.3 / CA-02.4.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Java 25, Spring Boot 4.1, SQL Server, Redis 7, Cognito. RestClient + Bucket4j + Axis/Resilience4j ya en el monorepo. ✅ |
| II. Clean Architecture + CQRS | Alta | Queries + handlers en `application` (Java puro, beans en `SolicitudesConfig`); ports; REST/JDBC/Redis en `infrastructure`; controllers en `api`. ArchUnit existente. ✅ |
| III. Base de Datos | Alta | Solo `NamedParameterJdbcTemplate` para `ta_clase_identificacion`, `ta_municipios`, `ta_Sede`; listas fijas de formas de pago / opciones de búsqueda en domain (sin DDL); sin JPA; sin Liquibase; sin SP locales nuevos. ✅ |
| IV. Integraciones SOAP | Alta | Reutiliza `TiendaSoapAdapter` (timeout 8 s, CB `tienda`, sin catálogo de respaldo). No modifica WCF. REST Inscritos: timeout 5 s + CB `inscritos`. ✅ |
| V. Resiliencia e Idempotencia | Media | Timeouts explícitos; CB; fallback permisivo de rate limit y de caché institucional; no se cachean fallos. Idempotencia de liquidación fuera de alcance. ✅ |
| VI. Auth y CORS | **Central** | Resource Server Cognito en GET de negocio; health público; CORS centralizado. Audiencia dual **opt-in** (`backoffice-client-id` solo en `solicitudes-api`). DELETE cache se autoriza por `client_id` de backoffice en `solicitudes-api`, no por OR de scopes ni esquema nuevo. MAUC no se usa. ✅ |
| VII. Seguridad y Protección de Datos | Alta | Jakarta Validation en borde; sin PII/NIT en logs; secretos solo por env; pad de matrícula/NIT en dominio. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Tests primero por capa según TKT-030/031/037 + US rate limit. ✅ |
| IX. Calidad | Alta | Dominio en español; infra/config en inglés; commits convencionales. ✅ |
| X. Observabilidad | Media | `correlationId` vía `CorrelationIdFilter`; logs JSON; 503 de integraciones trazable. ✅ |
| XI. Rendimiento y Capacidad | Alta | P95 búsqueda < 2 s; Bucket4j + Redis 100 req/s por IP; caché Redis de catálogos. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS — sin violaciones que requieran Complexity Tracking.

**Re-evaluación post-Phase 1**: PASS. Contratos y data-model no introducen JPA, SOAP nuevo, DDL, frontend ni liquidación. El adaptador REST de inscritos y el filtro RN-09/RN-10 viven en capas correctas. La distinción canal vs backoffice reutiliza Cognito (`client_id` dedicado, audiencia opt-in), no API keys (TKT-051) ni OR de scopes.

## Project Structure

### Documentation (this feature)

```text
specs/011-consulta-solicitudes/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── api-consulta-solicitudes.md
│   ├── rate-limit.md
│   ├── cache.md
│   └── error-mapping.md
└── tasks.md             # /speckit-tasks — NO creado aquí
```

### Source Code (repository root)

```text
shared/
├── shared-kernel/          # DomainException, ApiResponse, Integracion*Exception
├── shared-auth/            # SecurityConfig Resource Server + CORS; GlobalExceptionHandler
└── shared-web/             # CorrelationIdFilter, IpExtractor (vía shared-auth)

solicitudes/
├── solicitudes-domain/                 # Java puro (ccb.pure-java)
│   └── .../domain/
│       ├── MatriculaFormatter, NitFormatter
│       ├── Inscrito, TipoCertificado, ItemCatalogo
│       ├── CriterioBusqueda, CatalogoWeb, TipoCatalogo, CatalogosEstaticos
│       ├── FormatoInvalidoException
│       └── MensajesConsulta (textos CA-01.2 / CA-01.4 / CA-01.5 / CA-02.3 / CA-02.4)
├── solicitudes-application/            # Java puro
│   └── .../application/
│       ├── ports/
│       │   ├── InscritosPort            # NUEVO
│       │   ├── CatalogoInstitucionalPort
│       │   ├── CatalogoCertificadosCachePort
│       │   ├── CatalogoInstitucionalCachePort
│       │   └── TiendaCatalogoPort       # YA EXISTE — reutilizar ...ConValor
│       ├── BuscarInscritosQuery + BuscarInscritosHandler
│       ├── ConsultarCatalogoCertificadosQuery + ConsultarCatalogoCertificadosHandler
│       ├── ObtenerCatalogoInstitucionalQuery + ObtenerCatalogoInstitucionalHandler
│       └── InvalidarCacheCatalogosHandler
├── solicitudes-infrastructure/
│   └── .../infrastructure/
│       ├── rest/           # InscritosRestClient (RestClient, timeout 5 s, CB inscritos)
│       ├── persistence/    # JdbcCatalogosRepository
│       ├── cache/          # Redis adapters (certificados + institucionales)
│       └── ratelimit/      # RateLimitFilter, RateLimitConfig (espejo 008)
└── solicitudes-api/
    ├── SolicitudesApplication.java   # @Import SecurityConfig + scan shared.web
    ├── SolicitudesConfig.java        # @Bean handlers + scan infrastructure
    ├── InscritosController.java      # GET /api/v1/inscritos
    ├── CatalogoCertificadosController.java  # GET /inscritos/{matricula}/certificados
    └── CatalogosController.java      # GET /catalogos/{tipo}, DELETE /catalogos/cache
```

**Structure Decision**: Seguir el monorepo real de 4 módulos `solicitudes-*` (a diferencia de descargas, aquí sí existe `solicitudes-domain`). Handlers Java puro cableados como `@Bean` en `SolicitudesConfig` (patrón 008). Reutilizar `TiendaCatalogoPort` / `TiendaSoapAdapter` sin reescribir WCF. Rate limit como filter en infrastructure, clave Redis propia del microservicio. Security vía `shared-auth`; JWKS/issuer/CORS no se reabren; audiencia backoffice opt-in. La regla DELETE (`client_id` == backoffice) se aplica en `solicitudes-api`.

## Complexity Tracking

> Sin violaciones de constitución que justifiquen desviaciones.
