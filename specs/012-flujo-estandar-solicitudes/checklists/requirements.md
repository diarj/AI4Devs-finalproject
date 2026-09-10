# Specification Quality Checklist: Flujo estándar de liquidación, pago, emisión y devolución

**Purpose**: Validate specification completeness and quality before proceeding to planning
**Created**: 2026-08-14
**Feature**: [spec.md](../spec.md)

## Content Quality

- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

## Requirement Completeness

- [x] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Success criteria are technology-agnostic (no implementation details)
- [x] All acceptance scenarios are defined
- [x] Edge cases are identified
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

## Feature Readiness

- [x] All functional requirements have clear acceptance criteria
- [x] User scenarios cover primary flows
- [x] Feature meets measurable outcomes defined in Success Criteria
- [x] No implementation details leak into specification

## Notes

- Validación 2026-08-14 (iteración 1): todos los ítems pasan. No hay marcadores `[NEEDS CLARIFICATION]`.
- Las rutas `POST /api/v1/liquidaciones`, `GET /api/v1/solicitudes/{id}/pago-url`, callback de confirmación de pago, `PUT /api/v1/solicitudes/{id}/estado` y `PUT /api/v1/solicitudes/{id}/devolucion`, junto con los códigos HTTP de negocio (200 idempotente, 400, 401, 403, 404, 409, 422, 429, 503), son el **contrato de consumo** que TKT-062 y el motor de generación necesitan; no son un diseño de framework. Mismo criterio que `011-consulta-solicitudes` y `008-servicio-descargas`.
- Servicio de liquidación institucional, pasarela CCB, encriptación del identificador y correo institucional se nombran por su rol de negocio. Identificadores de negocio no modificables (`servicioId=36`, tipo de solicitud 1, servicio virtual 10, grafo 6/13/9/29) quedan en los FR porque son invariantes de producto, no elección de stack. Java, Spring, JDBC, JPA, Liquibase, Lambda y el detalle SOAP quedan en dependencias ya entregadas o en fuera de alcance.
- TDD (constitución VIII) es restricción de gobernanza: prueba en rojo antes del dominio, del caso de uso y del recurso. Los SC miden resultados de negocio (CA-03, CA-10, CA-11, CA-15, CA-16, P95 < 10 s, cero llamadas de liquidación ante carrito inválido o correo inválido, rollback sin huérfanos, idempotencia).
- Criterios de aceptación preservados: CA-03.1–CA-03.5, CA-10.1–CA-10.4, CA-11.1–CA-11.3, CA-15.1–CA-15.5, CA-16.1–CA-16.5.
- Alcance acotado: no búsqueda/catálogo (spec 011), no MAUC ni liquidación de afiliados servicio 4 (EPIC-05), no especiales/depósitos (EPIC-05/06), no pantallas del portal (TKT-062), no historial/descarga (EPIC-03), no generar PDF, no invocar SP locales ni de códigos en otra base, no DDL, no reabrir el Resource Server. Se reutiliza la audiencia opt-in de backoffice de spec 011.
- CA-11.2 (total $0 en no afiliado) se documenta como **no bloqueante** + alerta de revisión, alineado con TKT-034. CA-16.2 (solo PAGADA) prevalece sobre el legado de devolución.
- Idempotencia de liquidación: misma identidad + correo + matrícula + líneas, concurrente (doble clic). No impide una orden nueva con otro carrito.
