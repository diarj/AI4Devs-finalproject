# Research — Consulta inicial del servicio de solicitudes

**Feature**: `011-consulta-solicitudes` | **Date**: 2026-08-13

## R1 — Layout de módulos (con `solicitudes-domain`)

**Decision**: Usar los cuatro módulos Gradle ya existentes (`solicitudes-domain`, `solicitudes-application`, `solicitudes-infrastructure`, `solicitudes-api`). Formatters, VOs y filtro RN-09/RN-10 viven en `domain`. Queries/handlers/ports en `application` (Java puro). Handlers se instancian como `@Bean` en `SolicitudesConfig` (espejo de `DescargasConfig`), no con `@Service`.

**Rationale**: TKT-030/031 nombran `solicitudes-domain` y el módulo ya existe (`ccb.pure-java` + `shared-kernel`). ArchUnit de `solicitudes-api` ya prohíbe Spring/Axis/CXF en domain y application.

**Alternatives considered**: Meter dominio en `application` como en descargas — innecesario aquí; el módulo domain ya está.

## R2 — Cableado de `solicitudes-api` (Security + scan)

**Decision**: Ampliar `SolicitudesApplication` al patrón 008: `@Import(SecurityConfig.class)`, `@ComponentScan` de `shared.web` (GlobalExceptionHandler) y `SolicitudesConfig` que escanea `solicitudes.infrastructure`. Añadir en `solicitudes-api` las dependencias de validation, security/oauth2, JDBC, Redis y Bucket4j (hoy solo web/actuator/shared-auth).

**Rationale**: El andamiaje (TKT-001) dejó el Application mínimo; 003 cableó SOAP en infrastructure pero el API aún no importa Security ni escanea adaptadores. Sin este wiring los GET autenticados y el `TiendaSoapAdapter` no arrancan.

**Alternatives considered**: SecurityFilterChain local — viola política centralizada de `shared-auth`.

## R3 — Autenticación de GET vs invalidación de caché

**Decision**:

| Recurso | Credencial |
|---|---|
| GET inscritos / certificados / catálogos | JWT Cognito M2M del **canal** (Resource Server actual: issuer + JWKS + audiencia del `client_id` de canal) |
| DELETE `/api/v1/catalogos/cache` | JWT cuyo claim `client_id` **es igual** a `COGNITO_BACKOFFICE_CLIENT_ID`. Propiedad vacía → 403 a todos (fail-closed) |
| Health / readiness | Público |

Token de canal en DELETE → HTTP **403**, sin evict, **aunque** traiga el scope `solicitudes.admin`. Sin token → 401/403. Tercer cliente (ni canal ni backoffice) → **401** en audiencia. MAUC no se valida.

JWKS, issuer y CORS **no** se reabren (TKT-002). `AudienceValidator` de `shared-auth` acepta un **segundo** `client_id` solo si `security.cognito.backoffice-client-id` está definido y no vacío. Esa propiedad se setea **solo** en `solicitudes-api`; descargas/verificación la dejan vacía y el comportamiento de TKT-002 no cambia. No se introduce API key (eso es TKT-051).

La autorización del DELETE vive en `solicitudes-api` (filtro o comprobación local de `jwt.client_id`). El scope `solicitudes.admin` es el que el app client de backoffice pide en Cognito (operación); **no** es regla OR en código.

**Rationale**: Clarificación Q2 + FR-023/FR-024 + constitución VI (“credenciales de servicio dedicadas” = app client, no scope). Mismo User Pool, mismo esquema OAuth2.

**Alternatives considered**: OR de scope y/o `client_id` — agujero (token de canal con el scope). Solo scope — no cumple “credencial dedicada”. API key en `X-API-Key` — esquema nuevo, reservado a app móvil. Relajar DELETE a cualquier JWT autenticado — viola SC-011. Decoder JWKS local en `solicitudes-api` — reabre el Resource Server.

## R4 — Normalización de matrícula y NIT (dominio)

**Decision**: `MatriculaFormatter` y `NitFormatter` en `solicitudes-domain` (no en `shared-kernel` en este corte).

- Matrícula: solo dígitos, longitud ≤ 8; pad-left a 8. Nula/vacía/no numérica/> 8 → `FormatoInvalidoException`.
- NIT: solo dígitos, longitud ≤ 15; pad-left a 15. Letras/símbolos/> 15 → `FormatoInvalidoException` con el texto exacto CA-01.5.
- Criterios en blanco o solo espacios: `trim`; quedan ausentes. Cero criterios de negocio → `FormatoInvalidoException` **antes** de invocar el registro. `page`/`size` no cuentan.

TKT-048 podrá extraerlos al kernel; no es requisito de este corte.

**Rationale**: RN-12, RN-13, FR-002..004, SC-001/SC-005/SC-015. Constitución: invariantes en domain protegidas por tests.

**Alternatives considered**: Validar solo en el controller — el handler de catálogo también normaliza el path `{matricula}`; duplicar en API rompe TDD de dominio.

## R5 — Contrato publicado vs REST Inscritos (downstream)

**Decision**: El recurso **publicado** es `GET /api/v1/inscritos` (query params). El registro mercantil se consume por **HTTP POST** a `INSCRITOS_REST_URL` (PRD / constitución IV), timeout `integrations.inscritos.timeout-ms` (default 5000). Circuit breaker Resilience4j instancia `inscritos` (misma política COUNT_BASED de 5 fallos que SOAP).

`InscritosPort.buscar(CriterioBusqueda)` reenvía criterios ya normalizados + `page`/`size`. El adaptador mapea el JSON downstream → `PaginaInscritos`. Los nombres de campo del POST se confirman en `InscritosRestClientIT` (WireMock) contra el contrato real del servicio; el VO interno no los expone.

Paginación: este servicio **no** materializa la lista completa. Convenio del canal (igual que descargas): `page` **0-based**, default **0**; `size` default 20, máximo 50. `size` > 50, ≤ 0 o `page` < 0 → 400 sin POST. Se reenvían **los mismos** `page`/`size` (MUST NOT sumar 1). Se retransmite `content` + `page` + `size`; `totalElements` solo si el registro lo envía (si no, omitir o null — no inventar). Si el contrato real del registro resultara 1-based, la traducción queda en el adaptador y se documenta en el IT; no se inventa ahora.

Timeout / CB abierto / red → `IntegracionTimeoutException` / `IntegracionNoDisponibleException` con mensaje CA-01.4. Sin resultados → página vacía (no excepción).

**Rationale**: FR-001, FR-007, FR-008, clarificación Q3. POST downstream + GET publicado es el patrón del PRD vs el contrato de canal.

**Alternatives considered**: Publicar POST en nuestro API — rompe el contrato ya anunciado a TKT-061. Paginar en memoria — prohibido por spec.

## R6 — Inscrito y estado de proponente (RN-10)

**Decision**: VO `Inscrito` incluye como mínimo CA-01.1 **más** `estadoProponente` (y `numeroProponente` si el registro lo trae). RN-10 se evalúa así: estado proponente es `2800` o `2802` (comparación por código, no por texto). El consumidor **no** envía un flag “restringido”.

Consulta de certificados: el handler **siempre** resuelve el inscrito por matrícula normalizada (`InscritosPort.buscar` con solo matrícula, `size=1`, o `obtenerPorMatricula` si el adaptador lo encapsula).

| Resultado de resolución | Siguiente paso |
|---|---|
| Lista vacía | HTTP 200, `[]`, mensaje CA-02.4; **no** Tienda; **no** cachear como catálogo emitible |
| Timeout / caída registro | HTTP 503, mensaje CA-01.4; **no** Tienda |
| Inscrito hallado | Tienda `obtenerCatalogoCertificadosConValor`; filtrar RN-09 (+ RN-10 si aplica); cachear el resultado filtrado. Timeout/CB Tienda → HTTP 503 con **CA-02.3** (el handler sustituye el mensaje de infraestructura; MUST NOT filtrar `TiendaWS…`) |

**Rationale**: Clarificación Q1 + FR-014. El portal (§6.2 imagen corporativa) también muestra estado de proponente.

**Alternatives considered**: Pedir `esProponenteRestringido` al canal — rechazado en spec. Aplicar solo RN-09 si el registro falla — omitiría RN-10.

## R7 — Filtro del catálogo web (RN-09 / RN-10)

**Decision**: `CatalogoWeb.filtrar(List<TipoCertificado>, boolean excluirId7)` en domain. IDs excluidos siempre: `8, 13, 14, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28` como constante de dominio (invariante, no YAML). ID 7 solo si `excluirId7`. El contenido (nombre, descripción, precio) proviene de Tienda (`TipoCertificadoDisponible` → VO): `idCertificado`, `descripcionTipoCertificado` como nombre, `mensaje` o la misma descripción como `descripcion`, `valorCertificado` como precio. Si Tienda no trae un segundo texto, `descripcion` puede repetir el nombre; **no** inventar precios.

Usar **`obtenerCatalogoCertificadosConValor`**, no la variante sin valor (FR-011 exige precio unitario).

IDs excluidos **no** se hardcodean en el controller ni en el portal.

**Rationale**: Constitución “Reglas de Dominio Invariantes”; TKT-031 `CatalogoFilterTest`; FR-011..013.

**Alternatives considered**: Lista de IDs en `application.yml` — el ticket lo sugiere como refactor opcional; la invariante debe seguir testeada en domain. Inventar catálogo fijo — prohibido.

## R8 — Caché del catálogo de certificados

**Decision**: Port `CatalogoCertificadosCachePort` (get/put) implementado con Redis. Clave: `catalogo:certificados:{matricula8}`. TTL: `cache.catalogo-certificados.ttl` (Duration, env, p. ej. default 5 m).

- PUT solo tras inscrito **resuelto** + Tienda **exitosa** (lista filtrada, incluida vacía por matrícula cancelada).
- NO put en 503, timeout, CB abierto, ni matrícula no resuelta.
- HIT: no invocar registro ni Tienda.
- Redis caído: **fail-open**. GET lanza o no responde → el handler trata como MISS (sí registro, sí Tienda). PUT lanza → se loguea WARN y se entrega el 200 igual. MUST NOT 5xx solo por caché. El adapter no propaga fallos de Redis (`get` → empty, `put` no lanza).

No usar `@Cacheable` en application (Spring en capa pura). El ticket menciona `@Cacheable` en API; el port explícito cumple RF-36 y evita cachear excepciones.

**Rationale**: FR-017, SC-013. Control fino que `@Cacheable` no da para “no cachear no-resuelto”. Misma degradación que FR-021 y que el rate limit: Redis es aceleración, no origen.

**Alternatives considered**: `@Cacheable` en el controller — cachearía 200 vacíos de matrícula inexistente si el handler los devuelve igual que un catálogo vacío real. Fail-closed si Redis cae — tumbaría el catálogo web sin que fallen registro ni Tienda.

## R9 — Catálogos institucionales: JDBC vs listas fijas de dominio

**Decision**: `GET /api/v1/catalogos/{tipo}` con enum/whitelist de **seis** slugs. Tipo desconocido → `RecursoNoEncontradoException` (404). Ítem: `{ id, etiqueta }` (el portal de historial usa el id numérico de `tiposDocumento`).

| Slug | Origen | Notas |
|---|---|---|
| `tiposDocumento` | `ta_clase_identificacion` | §9.3: 1 CC, 2 NIT, 3 CE, 5 Pasaporte, etc. SQL parametrizado; no invocar SP |
| `municipios` | `ta_municipios` | Catálogo geográfico existente |
| `sedes` | `ta_Sede` | `SCISP_ObtenerSede` existe; **no** invocarlo: SQL parametrizado sobre la tabla |
| `formasPago` | Dominio (`CatalogosEstaticos`) | Fijo: `1` Presencial, `2` Electrónico. **Cero** JDBC |
| `opcionesBusqueda` | Dominio (`CatalogosEstaticos`) | Fijo: `1` Matrícula, `2` Identificación, `3` Razón Social, `4` Palabra Clave, `5` Proponente. **Cero** JDBC |
| `opcionesBusquedaEspecial` | Dominio (`CatalogosEstaticos`) | Búsqueda especial para no afiliados: `1` Matrícula/Inscripción, `2` Identificación, `3` Razón Social, `4` Palabra Clave. **Sin** Proponente. **Cero** JDBC |

`CatalogoInstitucionalPort` (JDBC) solo cubre los tres slugs de tabla. El handler, si `TipoCatalogo.esEstatico()`, lee `CatalogosEstaticos.listar(tipo)` y no llama al port JDBC. Sin Liquibase, sin seed, sin ítems extra.

**Rationale**: Clarificación U2 + FR-018. RF-35 nombra formas de pago y opciones de búsqueda; no hay `ta_*` para esas listas. Constitución III: no inventar esquema. Constitución invariantes: listas de negocio en domain (no en el portal).

**Alternatives considered**: Descubrir `ta_*` en el IT de staging — rechazado: las listas son fijas. Hardcodear en TKT-061 — viola que el portal consuma el recurso. Invocar `get_ta_clase_identificacion` / `SCISP_ObtenerSede` — SP local, se reimplementa en JDBC solo para los tres tipos de tabla.

## R10 — Caché institucional: TTL por tipo, degradación, evict

**Decision**: Port `CatalogoInstitucionalCachePort` (get/put/evictAll). Claves `catalogo:institucional:{tipo}` (seis slugs). TTL **por tipo** vía `cache.catalogos.{tipo}.ttl` (env). Redis caído → el handler lee el origen (JDBC o `CatalogosEstaticos`) y responde 200 (fail-open de caché, log WARN). DELETE evictAll de las **seis** claves solo si pasó la autorización de backoffice.

No `@Cacheable` en application. No fallar el GET porque Redis no esté.

**Rationale**: FR-019..023, SC-010/SC-011, clarificación Q2.

**Alternatives considered**: Un solo TTL para los seis tipos — rechazado (FR-020). Fail-closed si Redis cae — viola FR-021.

## R11 — Rate limiting (espejo 008 / 006)

**Decision**: `OncePerRequestFilter` sobre:

- `GET /api/v1/inscritos` (incluye `.../certificados`)
- `GET /api/v1/catalogos/{tipo}`

Excluir: `/health**`, `DELETE /api/v1/catalogos/cache`. Capacidad 100, refill 100/s, clave `rate:solicitudes:{ip}`, IP vía `IpExtractor`. 429 + `Retry-After: 1` + `RATE_LIMIT_EXCEDIDO` + mensaje `Demasiadas solicitudes; reintente más tarde`. MUST NOT exponer `Retry-After` en CORS. Fallback permisivo + log. Cupo independiente de `descargas` y `verificacion`.

**Rationale**: Clarificación Q4 + FR-030 + constitución XI.

**Alternatives considered**: Cupos por endpoint — rechazado. Reutilizar `rate:descargas:{ip}` — mezcla microservicios.

## R12 — Envelope, mensajes y excepciones

**Decision**: `ApiResponse<T>` de `shared-kernel`. Éxito con lista/página vacía es **200** + `mensaje` informativo (nunca 404). `FormatoInvalidoException` (domain) → 400 `VALIDACION` mediante un `@RestControllerAdvice` local en `solicitudes-api` (no hace falta ampliar `shared-kernel` en este corte). Integraciones → handler existente 503 `SERVICIO_NO_DISPONIBLE`. El handler de certificados MUST mapear timeout/CB de Tienda a **CA-02.3** (`"El servicio no está disponible en este momento. Intente más tarde."`) para no filtrar `"TiendaWS no está disponible…"`. Tipo de catálogo desconocido → `RecursoNoEncontradoException` 404.

Textos estables en `MensajesConsulta` (domain): CA-01.2, CA-01.4, CA-01.5, CA-02.3, CA-02.4.

**Rationale**: Consistencia 002/008/009; CA-01.2 / CA-02.4 no son 404. CA-02.3 alinea el 503 de Tienda con el interceptor del portal.

**Alternatives considered**: 404 para “sin inscritos” — prohibido. 422 `ReglaNegocioException` para NIT inválido — es validación de entrada (400). Reusar CA-01.4 cuando cae Tienda — el usuario vería “servicio de búsqueda” siendo el catálogo mercantil.

## R13 — Dependencias y configuración nueva

**Decision**: Añadir a `solicitudes-api` / `solicitudes-infrastructure` (según capa): `spring-boot-starter-jdbc`, `validation`, `security`, `oauth2-resource-server`, `data-redis`, `bucket4j-core`, `bucket4j-lettuce`, `mssql-jdbc`. Infrastructure ya tiene WireMock y Resilience4j.

YAML (valores no secretos; URLs/TTL por env):

```yaml
integrations.inscritos.timeout-ms: ${INSCRITOS_TIMEOUT_MS:5000}
resilience4j.circuitbreaker.instances.inscritos: # misma forma que tienda
cache.catalogo-certificados.ttl: ${CACHE_CATALOGO_CERTIFICADOS_TTL:5m}
cache.catalogos.tiposDocumento.ttl: ${CACHE_CATALOGOS_TIPOS_DOCUMENTO_TTL:24h}
cache.catalogos.municipios.ttl: ${CACHE_CATALOGOS_MUNICIPIOS_TTL:24h}
cache.catalogos.sedes.ttl: ${CACHE_CATALOGOS_SEDES_TTL:1h}
cache.catalogos.formasPago.ttl: ${CACHE_CATALOGOS_FORMAS_PAGO_TTL:24h}
cache.catalogos.opcionesBusqueda.ttl: ${CACHE_CATALOGOS_OPCIONES_BUSQUEDA_TTL:24h}
cache.catalogos.opcionesBusquedaEspecial.ttl: ${CACHE_CATALOGOS_OPCIONES_BUSQUEDA_ESPECIAL_TTL:24h}
security.cognito.backoffice-client-id: ${COGNITO_BACKOFFICE_CLIENT_ID:}
# operativo (el app client backoffice pide este scope en Cognito); la autorización del DELETE es por client_id, no OR
security.cognito.backoffice-scope: ${COGNITO_BACKOFFICE_SCOPE:solicitudes.admin}
solicitudes.rate-limit.enabled: true
```

**Rationale**: Constitución I; 004 ya declaró `INSCRITOS_REST_URL` sin timeout.

**Alternatives considered**: Rate limit in-memory — incorrecto con réplicas.
