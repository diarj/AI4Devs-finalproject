# Research — Servicio de Descargas de Certificados

**Feature**: `008-servicio-descargas` | **Date**: 2026-08-11

## R1 — Layout de módulos (sin `descargas-domain`)

**Decision**: No crear módulo Gradle `descargas-domain`. Colocar VO/entidades/reglas (`EstadoSolicitud`, `SolicitudDescargable`, `registrarDescarga`) en `descargas-application` (paquete `domain` o raíz), reutilizando `shared-kernel` para excepciones base. ArchUnit verifica que `application` no depende de Spring ni de `infrastructure`.

**Rationale**: El monorepo solo declara tres módulos `descargas-*` (igual que `verificacion-*`). Los tickets TKT-020/021 nombran `descargas-domain`, pero ese módulo no existe en `settings.gradle.kts`.

**Alternatives considered**: Añadir `descargas-domain` al settings — más alineado al layout de `solicitudes` futuro, pero cambia el andamiaje fuera del alcance mínimo.

## R2 — Autenticación Cognito M2M (Resource Server)

**Decision**: Cablear `shared-auth` en `descargas-api` (`@SpringBootApplication(scanBasePackages = "co.org.ccb.certificados")` o `@Import`/`@ComponentScan` de `shared.auth` + `shared.web`). Los tres recursos de negocio exigen JWT Cognito válido; health/readiness permanecen públicos. CORS centralizado vía `SecurityConfig` (`https://*.ccb.org.co` + localhost solo no-prd).

**Rationale**: Constitución VI + FR-025/FR-026. `descargas-api` ya declara dependencia a `shared-auth` pero aún no expone controladores de negocio.

**Alternatives considered**: SecurityFilterChain local solo en descargas — viola política centralizada; usar MAUC para proteger endpoints — contradice constitución (MAUC = login afiliado, no API).

## R3 — Identidad de negocio vs token (historial)

**Decision**: `GET /api/v1/solicitudes` exige query params obligatorios `tipoDocumento` + `numeroDocumento`. El JWT solo autentica al consumidor del canal (portal/BFF). Pad-left de `numeroDocumento` a 15 dígitos en aplicación antes de JDBC. No se leen claims de documento del token.

**Rationale**: Clarificación + FR-001 / FR-010 / TKT-020.

**Alternatives considered**: Derivar documento del JWT — rechazado en clarify/spec.

## R4 — Ventana RN-16 en `America/Bogota`

**Decision**: Calcular el corte en aplicación: `ZonedDateTime.now(ZoneId.of("America/Bogota")).minusDays(60)` → `Instant`/`LocalDateTime` pasado como parámetro nombrado a JDBC (`fechaDesde`). Filtrar por `sv_solicitud.fec_inicio >= :fechaDesde` (o la fecha de cotización/trazabilidad acordada en el SQL de listado, preferencia: `fec_inicio` de solicitud alineada a HU-12). **No** depender de la zona horaria del servidor SQL Server.

**Rationale**: Clarificación Q2:A; alineado al cómputo de vigencia en verificación (006).

**Alternatives considered**: `DATEADD(day, -60, GETDATE())` en SQL — depende del TZ del servidor BD; vistas `VW_CCB*Lastyear` (~1 año) — legado, no RN-16.

## R5 — Reimplementación JDBC del listado (no invocar SP)

**Decision**: `SolicitudRepository` con `NamedParameterJdbcTemplate` sobre tablas base:

- `sv_solicitud` + `sv_solicitante` + `sv_cotizaciones` + `sv_trazabilidad` + `ta_estado_grafo`
- Opcional: `sv_preliquidacion` para `descripcion_servicio` como tipo de certificado legible
- Filtros: `id_clase_identificacion = :tipoDocumento`, pad-left 15 de `num_id`, `id_servicio_neg_virtual IN (10,19,20)`, ventana 60 días, último `id_item` de trazabilidad por solicitud
- Paginación: `ORDER BY fec_inicio DESC OFFSET :offset ROWS FETCH NEXT :size ROWS ONLY` (default `size=10`)
- **Prohibido** invocar `SCISP_Obtener_ListadoSolicitudesDescarga`
- SP linked server (`SCISP_MatriculasDescarga`, etc.) fuera de alcance

**Rationale**: Constitución III + FR-011 + §7.6 del modelo de datos + TKT-020.

**Alternatives considered**: Invocar el SP y filtrar 60 días en memoria — viola constitución; usar vistas Lastyear — ventana incorrecta.

## R6 — Estados, disponibilidad y mensaje “en generación”

**Decision**:

| Concepto | Regla |
|---|---|
| Listado HU-12 | Paridad `SCISP_Obtener_ListadoSolicitudesDescarga`: último `id_item` + `ta_estado_grafo.descripcion`. MUST NOT validar el `id_estado` contra un enum |
| Enum `EstadoSolicitud` | Solo URL (HU-13) y, si el id coincide, `disponibleParaDescarga` / campo `estado` del API |
| `disponibleParaDescarga` | `true` solo si el id se reconoce como CERTIFICADO_EMITIDO o DESCARGADA |
| Pagada sin archivo | Si el id se reconoce como PAGADA y `archivo` null → “En proceso de generación”; si no, descripción de catálogo |
| Historial vacío | HTTP 200, página vacía, `mensaje` estable CA-12.2 |

**Rationale**: FR-003..006, edge cases del spec, CA-12.3.

**Alternatives considered**: Disponibilidad solo por presencia de `archivo` sin mirar estado — permitiría descargas en estados inválidos.

## R7 — URL pre-firmada S3 (`expiraEn` ISO-8601 con offset)

**Decision**: Extender el port en `shared-contracts` con `UrlTemporal generarUrlPrefirmada(String nombreArchivo, Duration vigencia)` (o record equivalente `{ url, expiraEn }`). Implementación en `descargas-infrastructure` con AWS SDK v2 `S3Presigner` / `S3Client.headObject` (o `GetObject` metadata) para comprobar existencia. Vigencia fija **15 minutos**. `expiraEn` serializado como ISO-8601 **con offset** (p. ej. `2026-08-11T20:34:00-05:00`). El API **no** hace stream del binario.

**Rationale**: Clarificación Q5:A + FR-013..018 + RNF-19 / constitución VII. Verificación (006) sigue con Base64 (ADR-0002); descargas usa pre-firmadas.

**Alternatives considered**: Reutilizar solo `descargarComoBase64` — viola contrato de descargas; URL pública del bucket — prohibido.

## R8 — Autorización de URL por `archivo` (sin documento)

**Decision**: `GET /api/v1/descargas/url?archivo=` con JWT M2M válido + `archivo` existente + estado permitido basta. No se exigen ni validan `tipoDocumento`/`numeroDocumento` en esta operación. Resolver solicitud vía `sv_cotizaciones.archivo`.

**Rationale**: Clarificación Q3:A + FR-013a. El portal/BFF es responsable de no filtrar nombres de archivo a terceros.

**Alternatives considered**: Revalidar documento del solicitante en cada URL — rechazado en clarify.

## R9 — Transición a DESCARGADA e idempotencia de regeneración

**Decision**:

1. Estado CERTIFICADO_EMITIDO + objeto S3 OK → generar URL → transición a DESCARGADA + INSERT trazabilidad.
2. Estado ya DESCARGADA + objeto S3 OK → nueva URL; **sin** nueva fila de transición obligatoria.
3. Cualquier otro estado → `ConflictoEstadoException` → HTTP **409** `CONFLICTO_ESTADO`.
4. Objeto ausente en S3 → 404 + alerta interna (log estructurado + counter Micrometer `descargas.archivo_ausente`) con `solicitudId` + nombre.

**Rationale**: Clarificación Q1:B + FR-014/014a/015 + CA-13.1..13.3.

**Alternatives considered**: Bloquear regeneración tras DESCARGADA — rechazado; duplicar trazabilidad en cada regeneración — ruido operativo.

## R10 — Consulta por orden (`dbo.certificados.num_recibo`)

**Decision**: `GET /api/v1/certificadosOrden?numOrden=` consulta `dbo.certificados` filtrando por `num_recibo = :numOrden` (CHAR(10); normalizar trim). Respuesta por ítem:

| Campo API | Columna BD |
|---|---|
| `codVerificacion` | `cod_verificacion` |
| `cntVerificaciones` | `cnt_verificaciones` |
| `cntVerificados` | `ctr_verificado` como 0/1 (flag legacy “verificado”) |

Orden sin filas → `[]` 200. Lectura no bloqueante (CA-17.4). Recurso **separado** de `/api/v1/solicitudes`.

**Rationale**: HU-17 / TKT-022 / FR-020..024; esquema 005. HU-17 solo menciona `cntVerificados`; el ticket/spec exigen ambos campos — se exponen ambos mapeando el bit a entero.

**Alternatives considered**: Contar filas de `certificados_verificacion` como `cntVerificados` — más costoso y redundante con `cnt_verificaciones`; fusionar con historial — prohibido por FR-012/024.

## R11 — Rate limiting Bucket4j + Redis (espejo de 006)

**Decision**: `OncePerRequestFilter` sobre las tres rutas de negocio (`/api/v1/solicitudes`, `/api/v1/descargas/**`, `/api/v1/certificadosOrden`). Capacidad 100, refill 100/s, key Redis `rate:descargas:{ip}`, cupo único compartido. IP vía `IpExtractor` (primera de `X-Forwarded-For`). Excluir `/health**`. Fallback **permisivo** si Redis/bucket falla + log WARN. 429 + `Retry-After: 1`.

**Rationale**: Clarificación Q6 + FR-031..035; mismo patrón operativo que verificación (constitución XI).

**Alternatives considered**: Cupos por endpoint — rechazado; fail-closed — bloquearía el canal; reutilizar key `rate:verificacion:{ip}` — mezclaría cupos entre microservicios.

## R12 — Envelope `ApiResponse` y paginación

**Decision**: Respuestas de éxito/error con envelope `ApiResponse<T>` de `shared-kernel`. Historial: página con `content`, `page`, `size`, `totalElements` (o equivalente del proyecto) + `mensaje` nullable (solo informativo cuando vacío). URL: `data: { url, expiraEn }`. Orden: `data: [ ... ]`.

**Rationale**: Consistencia con 002/006 y `GlobalExceptionHandler`.

**Alternatives considered**: Cuerpos planos solo en descargas — rompe estándar compartido.

## R13 — Dependencias y wiring

**Decision**: Reutilizar en `descargas-api` / `descargas-infrastructure` las dependencias ya catalogadas para verificación (AWS SDK v2 S3 + Presigner, Spring Data Redis, Bucket4j). Añadir JDBC starter si falta en infrastructure. Sin Liquibase en descargas (tablas existentes). Sin SOAP/CXF en este servicio.

**Rationale**: Constitución I; ADR-0003 ya justifica Redis/Bucket4j/AWS para el monorepo.

**Alternatives considered**: Rate limit in-memory — incorrecto con múltiples réplicas.
