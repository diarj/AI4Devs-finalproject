# Contract — Configuración de Resiliencia (Circuit Breaker)

**Feature**: `003-integraciones-soap-legacy`

Este contrato define la configuración de circuit breaker que cada integración DEBE respetar (Resilience4j, ver research.md D3/D4).

## Instancias

Tres instancias, nombradas `pup`, `tienda`, `shd` (una por integración), declaradas bajo `resilience4j.circuitbreaker.instances.*` en `application.yml` (perfil base + overrides por ambiente).

## Valores por defecto (idénticos en las 3 instancias; overridables por variable de entorno — ver data-model.md)

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pup:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 5
        minimum-number-of-calls: 5
        failure-rate-threshold: 100
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 1
        automatic-transition-from-open-to-half-open-enabled: true
      tienda:
        # mismos valores que pup
      shd:
        # mismos valores que pup
```

## Reglas

- **R1**: `sliding-window-size` y `minimum-number-of-calls` MUST ser iguales entre sí y de valor `5` por defecto, para que "abrir el circuito" equivalga exactamente a "5 fallos consecutivos" (FR-004) y no a una tasa de fallo parcial sobre una ventana mayor.
- **R2**: `failure-rate-threshold` MUST ser `100` por defecto (todas las llamadas de la ventana deben fallar para abrir).
- **R3**: Ante `CallNotPermittedException` (circuito abierto) o cualquier otra excepción no clasificada de la llamada envuelta con `CircuitBreaker#executeCallable` (API programática, research D3 — refinado en `/speckit.implement` por testabilidad; equivalente funcional al `fallbackMethod` de la anotación `@CircuitBreaker`), el adaptador MUST lanzar `IntegracionNoDisponibleException` — MUST NOT devolver un valor por defecto, `null`, ni un dato cacheado (clarificación de `/speckit.clarify`, sesión 2026-08-05).
- **R4**: Ninguna instancia MUST tener configurado `@Retry` (FR-010: sin reintento automático).
- **R5**: Toda propiedad de esta tabla MUST ser sobrescribible por variable de entorno por ambiente (Principio VII: nada hardcodeado); los defaults viven en el perfil base de `application.yml`.

## Verificación

- IT con WireMock (`contracts/soap-adapters.md`, C5.4): 5 fallos simulados → circuit abierto → 6ª llamada sin request real.
- Tras `wait-duration-in-open-state` (30 s por defecto), una llamada exitosa en `HALF_OPEN` MUST cerrar el circuito (`automatic-transition-from-open-to-half-open-enabled: true`); no cubierto por IT rápido (requeriría esperar 30 s reales) — se documenta como escenario manual/quickstart, no bloqueante para CI.
