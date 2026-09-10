# ADR-0006 — SMTP institucional y GreenMail (flujo estándar de solicitudes)

- **Estado:** Aceptada
- **Fecha:** 2026-08-14
- **Decisores:** Arquitectura de Software CCB
- **Ámbito:** `gradle/libs.versions.toml`; módulos `solicitudes-infrastructure` / `solicitudes-api`
- **Relacionado con:** Constitución §I (stack fijo + ADR para deps nuevas), §VII (secretos por env); feature `012-flujo-estandar-solicitudes` FR-027 / FR-032 / CA-15.4; research R11 / R15; T001–T003 de `tasks.md`

---

## Contexto

HU-15 (notificación de PDF listo) y HU-16 (devolución) envían correo al solicitante
con `JavaMailSender` contra el SMTP institucional CCB. El catálogo
`gradle/libs.versions.toml` no declara `spring-boot-starter-mail` ni un doble SMTP
para IT. Constitución I exige que toda dependencia nueva se justifique con ADR
aprobado. CA-15.4 exige que un fallo SMTP **tras** persistir emisión/devolución no
sea 5xx de negocio: el correo se reintenta.

## Decisión

Se autoriza añadir al version catalog (y consumir en `solicitudes-infrastructure`
y, si el worker `@Scheduled` vive en el contexto de la app, en `solicitudes-api`)
las siguientes dependencias:

| Área | Librería / artefacto | Uso |
| --- | --- | --- |
| SMTP | `org.springframework.boot:spring-boot-starter-mail` | `JavaMailSender` en infrastructure; versión vía BOM Spring Boot 4.1.x |
| IT | `com.icegreen:greenmail-junit5` 2.1.x (Jakarta Mail) | IT de emisión, devolución y fallo SMTP (CA-15.4 / CA-16.1) |

Reglas:

- Preferir la versión gestionada por el BOM de Spring Boot 4.1.x para el starter.
- Fijar versión explícita de GreenMail en el catalog (el BOM no la gestiona).
- Host, puerto y credenciales solo por variables de entorno (`SPRING_MAIL_*` / `SMTP_*`);
  MUST NOT almacenarse en YAML en texto claro.
- El fallo SMTP tras commit MUST encolarse (`email:retry` en Redis) y MUST NOT
  revertir el estado de negocio.

Fuera de esta ADR: sustituir JavaMail por otro transporte, o introducir tabla
outbox (DDL), requieren ADR nuevo.

## Alternativas consideradas

### Tabla outbox en SQL Server (rechazada)

Exige DDL en este corte; el spec y el plan lo prohíben. Redis lista `email:retry`
cubre el reintento sin esquema nuevo (research R11).

### Fallar la emisión si SMTP cae (rechazada)

CA-15.4 lo prohíbe: el certificado debe quedar descargable aunque el correo falle.

### Cliente SMTP propio fuera del starter (rechazada)

Innecesario; el BOM de Spring Boot ya gestiona Jakarta Mail y `JavaMailSender`.

## Consecuencias

**Positivas**
- Cumple constitución I (deps justificadas) y VII (secretos por env).
- Desbloquea T001–T003 y los IT GreenMail de US4/US5.

**Negativas / riesgos**
- Superficie de supply-chain adicional (GreenMail solo en test). Mitigación:
  versión en catalog centralizado + revisión en PR.
- Compatibilidad GreenMail 2.x ↔ Jakarta Mail del BOM Spring Boot 4.1 debe
  validarse en `SpringEmailNotificationAdapterIT`.

## Cumplimiento y trazabilidad

| Artefacto | Uso |
| --- | --- |
| `gradle/libs.versions.toml` | Declaración de librerías (T001) |
| `solicitudes-*/build.gradle.kts` | Consumo por capa (T002–T003) |
| `specs/012-flujo-estandar-solicitudes/research.md` R11 / R15 | Enlace a esta ADR |
| Constitución 1.3.0 §I / §VII | Justificación normativa |

## Referencias

- Constitución §I, §VII
- `specs/012-flujo-estandar-solicitudes/research.md` (R11, R15)
- `specs/012-flujo-estandar-solicitudes/spec.md` FR-027, FR-032, CA-15.4
- Hallazgo C3 — análisis `/speckit-analyze` de 2026-08-14
