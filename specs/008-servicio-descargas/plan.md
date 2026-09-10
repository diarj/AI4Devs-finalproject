# Implementation Plan: Servicio de Descargas de Certificados

**Branch**: `008-servicio-descargas` | **Date**: 2026-08-11 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/008-servicio-descargas/spec.md`

## Summary

Implementar el API autenticado del microservicio `descargas` (puerto 8082) para EPIC-03 (TKT-020, TKT-021, TKT-022 / HU-12, HU-13, HU-17): historial paginado de solicitudes de los últimos 60 días (RN-16, zona `America/Bogota`) reimplementado en JDBC sin invocar el SP local; URLs pre-firmadas S3 de 15 minutos con transición a DESCARGADA (regenerable); consulta de certificados por número de orden; rate limit compartido 100 req/s por IP (Bucket4j + Redis) con fallback permisivo. Se apoya en módulos `descargas-*` existentes, `shared-kernel` / `shared-auth` / `shared-contracts`, esquema de solicitudes ya presente y tablas de verificación (005). Clean Architecture + CQRS + TDD. Sin frontend, sin SOAP, sin DDL nuevo, sin stream binario.

## Technical Context

**Language/Version**: Java 25 LTS (Eclipse Temurin); Spring Boot 4.1.x; Gradle 9.x (Kotlin DSL).

**Primary Dependencies**: Spring Web / Validation / JDBC / Security OAuth2 Resource Server (`shared-auth`), AWS SDK v2 S3 + S3Presigner, Spring Data Redis (Lettuce), Bucket4j (+ extensión Redis), JUnit 5, Mockito, AssertJ, ArchUnit, MockMvc, Testcontainers (SQL Server, Redis, LocalStack S3).

**Storage**: SQL Server 2022 — tablas existentes `sv_*`, `ta_estado_grafo`, `dbo.certificados` (sin Liquibase en este servicio). Amazon S3 — objetos por `sv_cotizaciones.archivo`. Redis 7 — buckets de rate limit (`rate:descargas:{ip}`).

**Testing**: TDD obligatorio (Red → Green → Refactor) por capa: domain/application unitarios → JDBC IT → S3 IT (LocalStack) → MockMvc / SpringBootTest rate limit + Cognito mock. Cobertura ≥ 80% en lógica de aplicación/dominio. ArchUnit: application no depende de Spring ni de infrastructure.

**Target Platform**: JVM en contenedores Linux; servicio `descargas-api` en 8082; Compose local (SQL Server + Redis + LocalStack).

**Project Type**: Microservicio REST autenticado (Cognito M2M) dentro del monorepo Gradle (módulos existentes `descargas-application` / `descargas-infrastructure` / `descargas-api` — sin módulo `descargas-domain` separado; VO/entidades en `application` + `shared-kernel`).

**Performance Goals**: Historial P95 < 2 s (SC-005 / CA-12.6). Rate limit 100 req/s por IP compartido entre las 3 operaciones de negocio.

**Constraints**: JWT Cognito obligatorio en los 3 endpoints de negocio; historial solo servicios 10/19/20; ventana 60 días Bogotá; URL S3 solo pre-firmada 15 min; sin stream binario; sin documento en generación de URL; sin invocar SP de listado local; sin secretos en YAML; CORS `*.ccb.org.co`; sin frontend (TKT-066); sin linked-server / afiliados.

**Scale/Scope**: 3 endpoints REST + filter de rate limit + adaptadores JDBC/S3/Redis; excepciones de dominio y mapeo HTTP (400/401/403/404/409/429; 422 solo si aplica `ReglaNegocioException` transversal); extensión de `StorageService` con pre-firmadas; wiring `shared-auth` en `descargas-api`. Estado no permitido de descarga → **409** `ConflictoEstadoException`.

## Constitution Check

*GATE: Debe pasar antes de Phase 0. Re-evaluado tras Phase 1.*

| Principio | Aplicabilidad | Cumplimiento del plan |
|---|---|---|
| I. Stack Tecnológico Fijo | Alta | Java 25, Spring Boot 4.1, SQL Server, Redis 7, AWS SDK v2, Cognito. Bucket4j alineado a XI / patrón 006. ✅ |
| II. Clean Architecture + CQRS | Alta | Queries/commands + handlers en `application`; ports; JDBC/S3/Redis en `infrastructure`; controllers en `api`. ArchUnit. ✅ |
| III. Base de Datos | Alta | Solo `NamedParameterJdbcTemplate`; sin JPA; reimplementar listado local (no invocar SP); sin Liquibase/DDL en esta feature; linked-server fuera de alcance. ✅ |
| IV. Integraciones SOAP | N/A | Explicitamente fuera de alcance. ✅ |
| V. Resiliencia e Idempotencia | Alta | Regeneración de URL sin duplicar transición; fallback permisivo rate limit; timeouts S3 explícitos. ✅ |
| VI. Auth y CORS | **Central** | Resource Server Cognito en los 3 endpoints; health público; CORS centralizado `*.ccb.org.co`. ✅ |
| VII. Seguridad y Protección de Datos | Alta | URLs pre-firmadas 15 min (RNF-19); sin secretos en repo; pad documento sin loguear PII; Jakarta Validation en borde. ✅ |
| VIII. TDD — NO NEGOCIABLE | Alta | Tests primero por capa según TKT-020..022 + US4 rate limit. ✅ |
| IX. Calidad | Alta | Dominio en español; infra/config en inglés; commits convencionales. ✅ |
| X. Observabilidad | Media | `correlationId` vía filter existente; logs JSON; alerta archivo ausente = log + counter Micrometer `descargas.archivo_ausente`. ✅ |
| XI. Rendimiento y Capacidad | Alta | P95 historial < 2 s; Bucket4j + Redis 100 req/s por IP cupo compartido. ✅ |

**Resultado del gate (pre-Phase 0)**: PASS — sin violaciones que requieran Complexity Tracking.

**Re-evaluación post-Phase 1**: PASS. Contratos y data-model no introducen JPA, SOAP, DDL nuevo, frontend ni stream binario. Pre-firmadas S3 alineadas a constitución VII (a diferencia de Base64 en verificación pública).

## Project Structure

### Documentation (this feature)

```text
specs/008-servicio-descargas/
├── plan.md              # This file
├── research.md          # Phase 0
├── data-model.md        # Phase 1
├── quickstart.md        # Phase 1
├── contracts/
│   ├── api-descargas.md
│   ├── rate-limit.md
│   └── error-mapping.md
└── tasks.md             # /speckit-tasks — NO creado aquí
```

### Source Code (repository root)

```text
shared/
├── shared-kernel/          # DomainException, ApiResponse, Result
├── shared-auth/            # SecurityConfig Resource Server + CORS; GlobalExceptionHandler
├── shared-contracts/       # StorageService: + generarUrlPrefirmada(...) / UrlTemporal
└── shared-web/             # CorrelationIdFilter, IpExtractor (si aplica)

descargas/
├── descargas-application/     # pure Java (ccb.pure-java)
│   └── .../application/
│       ├── domain/            # EstadoSolicitud, SolicitudDescargable, reglas registrarDescarga
│       ├── ports/             # SolicitudRepository, CertificadoPorOrdenRepository, StorageService
│       ├── ListarSolicitudesQuery + ListarSolicitudesHandler
│       ├── GenerarUrlDescargaCommand + GenerarUrlDescargaHandler  # escritura: estado + trazabilidad
│       └── ConsultarCertificadosOrdenQuery + ConsultarCertificadosOrdenHandler
├── descargas-infrastructure/
│   └── .../infrastructure/
│       ├── persistence/       # JDBC repos NamedParameterJdbcTemplate
│       ├── storage/           # S3StorageService (Presigner + head/exists)
│       └── ratelimit/         # RateLimitFilter, RateLimitConfig (Bucket4j + Redis)
└── descargas-api/
    ├── build.gradle.kts       # shared-auth, redis, aws, bucket4j, validation, jdbc
    └── .../api/
        ├── DescargasApplication.java   # scan shared.auth + shared.web
        ├── SolicitudesController.java  # GET /api/v1/solicitudes
        ├── DescargaController.java     # GET /api/v1/descargas/url
        └── CertificadosOrdenController.java  # GET /api/v1/certificadosOrden
```

**Structure Decision**: Seguir el monorepo real de 3 módulos `descargas-*` (sin crear `descargas-domain`). Dominio de descargas como paquete dentro de `application` (Java puro). Extender `StorageService` en `shared-contracts` para pre-firmadas reutilizables. Rate limit como filter en infrastructure, patrón espejo de `verificacion`. Security únicamente vía `shared-auth`.

## Complexity Tracking

> Sin violaciones de constitución que justifiquen desviaciones.
