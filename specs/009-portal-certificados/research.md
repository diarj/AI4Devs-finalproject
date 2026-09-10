# Research — Portal Certificados (andamiaje TKT-060)

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

## R1 — Partir del Portal de Verificación, no de `ng new`

**Decision**: Completar el scaffold existente `frontend/portal-certificados` (TKT-001). Copiar `public/assets/brand/` y `src/styles/ccb/` desde `frontend/portal-verificacion` y **extender** el tema (no sustituirlo). Eliminar por completo el placeholder de Angular en `app.html` / `index.html` / `styles.scss`.

**Rationale**: Spec FR-005 / FR-009 y guía §2. TKT-067 ya materializó shell, tokens `--ccb-*`, TradeGothicLTPro y sprite. Extraer un paquete npm de marca queda fuera de este ticket; duplicar activos es aceptable.

**Alternatives considered**: `ng new` en vacío — ignora el scaffold y TKT-001; extraer paquete compartido ahora — FR-009 lo prohíbe en este ticket; reinventar tokens — rompería paridad visual entre portales.

## R2 — Spartan brain headless + Tailwind 4 (alinear ADR-0001 enmendado)

**Decision**: Instalar **`@spartan-ng/brain`** (MIT) y **Tailwind CSS 4** (`@tailwindcss/postcss`). Mapear `@theme` a `--ccb-*`. Envolver primitivos en `Ccb*` (p. ej. `CcbSelect` → `BrnSelect`). Prohibido `@spartan-ng/helm`, presets shadcn/Aura/Lara/Nora/Material y `primeng`. El stepper visual de kit **no** se usa.

**Rationale**: ADR-0001 enmendado 2026-08-12 (PrimeNG 22 exige licencia PrimeUI; CCB no la pagará). Brain cubre el criterio headless + Angular 22. Tailwind solo para layout/espaciado; colores vía tokens.

**Alternatives considered**: PrimeNG 22 Commercial — rechazada (no se paga licencia); PrimeNG 21 / Optimus UI — peers Angular 21; Angular Material — prohibido por ADR-0001; helm/shadcn — impone look ajeno a CCB.

## R3 — Extensiones SCSS transaccionales

**Decision**: Tras copiar `_tokens`, `_fonts`, `_base`, `_layout`, `_components`, añadir:

| Archivo | Contenido |
|---|---|
| `_tokens.scss` | Extender con `--ccb-input-bg` (`#f6f6f6`), `--ccb-input-borde` (`#7f7f7f`), `--ccb-lista-hover` (`#dfe4e9`) |
| `_stepper.scss` | `.progress-info`, `.paso{1-3}`, sprite `#progress-*` |
| `_result-list.scss` | `.lista-resultados` / `.ingreso-busqueda-resultados` |
| `_nav-hub.scss` | `.item-nav-ser` |
| `_spartan.scss` | Primitivos brain headless → clases CCB |
| `_layout.scss` | Overlay de menú `z-index: 98` (el panel ya es 99 en verificación; el overlay no existe allí) |

Portar `Images/go.png` del Presentacion a `public/assets/brand/images/go.png` si no está en el set de verificación. Ampliar el sprite si faltan glifos de §9 de la guía (`progress-*`, `arrow-left`, etc.).

**Rationale**: Guía §2–§7 / FR-006. Hex solo en tokens; features usan `var(--ccb-*)`.

**Alternatives considered**: Copiar `bootstrap.css` — FR-009; hardcodear hex en componentes — FR-007; omitir overlay — viola FR-001 (Escape + overlay cierran el menú).

## R4 — Correlation ID de sesión de página (no por petición)

**Decision**: Un `CorrelationIdService` (`providedIn: 'root'`) genera **un** UUID al construirse (arranque de la SPA) y lo reexpone. El interceptor **siempre** envía ese valor en `X-Correlation-Id` (no genera uno nuevo por request). Al recargar el documento, el servicio se recrea y el id cambia. Si el request ya trae el header, se conserva.

**Rationale**: Clarificación Q4 / FR-031. El interceptor de `portal-verificacion` genera un id **por petición ausente**; copiarlo tal cual **viola** esta spec.

**Alternatives considered**: Id por request (patrón 007) — rechazado por clarificación; persistir el id en `sessionStorage` — sobreviviría un refresh y contradice “al recargar, se genera uno nuevo” de forma innecesaria (el singleton de Angular ya vive el ciclo de la página).

## R5 — Guarda e interceptor de credencial: presencia, no Cognito

**Decision**:

- Clave de `sessionStorage`: constante `ccb.certificados.accessToken`. **Nunca** `localStorage`.
- “Token válido” = valor **no vacío** (trim). Vacío o ausente = sin sesión.
- `authGuard`: sin token → `UrlTree` a `/login`; con valor no vacío → `true`. **No** llama a Cognito ni valida JWT.
- `authInterceptor`: sin token no agrega `Authorization`; con token agrega `Bearer {token}`.
- La guarda **no** se declara en las rutas de feature de TKT-060 (stubs públicos). Existe, está testeada y se exporta para TKT-063/064.
- `/login` es stub con `CcbPageHeader`; sin formulario MAUC ni OAuth de depósitos.

**Rationale**: Clarificaciones Q1–Q2 / FR-029…034. MAUC y depósitos son TKT-063/064.

**Alternatives considered**: Validar JWT/JWKS ahora — fuera de alcance y no testeable sin Cognito; cablear la guarda a todas las rutas — impediría validar shell/títulos sin token; implementar MAUC en `/login` — viola el alcance.

## R6 — Interceptor de error y notificaciones CCB

**Decision**: Interceptor funcional: **401** → `Router.navigate` a `/login`; **503** → `NotificationService` con toast `.alert-error-bg` y mensaje “El servicio no está disponible en este momento. Intente más tarde.” (sin stack ni `correlationId` en UI). `NotificationService` propio con signals + host en el shell (clases `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg`). TKT-060 no usa toast de kit.

**Rationale**: FR-022 / FR-032. Servicio propio es más TDD-friendly y garantiza las clases CCB sin pelear la anatomía de `p-toast`.

**Alternatives considered**: Solo `p-toast` con tema default — viola unstyled/Aura; `window.alert` — no es lenguaje CCB; re-obtener token Cognito en 401 (regla Angular genérica) — no hay Cognito en este ticket; el destino es el stub `/login`.

## R7 — `CarritoStore` con Signals nativos (ámbito aplicación)

**Decision**: Injectable `providedIn: 'root'` con `signal` / `computed` (sin `@ngrx/signals` en este ticket). Estado **solo en memoria**: sobrevive navegación entre rutas; se vacía al recargar. Operaciones: `agregar`, `quitar`. Tope: si `unidadesActuales + cantidadNueva >= 101`, **rechazar** (no mutar la lista; exponer señal de rechazo). No persistir en `sessionStorage`/`localStorage`. Recálculo completo de cantidad/subtotal por línea queda en TKT-062.

**Rationale**: FR-025/026 y clarificación Q3. Constitución I: `@ngrx/signals` sería dependencia nueva sin ADR; las reglas Angular lo mencionan como opción para estado compartido, pero un store raíz con signals cubre el tope 100 y el recuento del `CarritoIndicator`. TKT-062 MAY migrar a SignalStore si hace falta (con ADR si se añade el paquete).

**Alternatives considered**: `@ngrx/signals` ahora — costo de dependencia sin ADR para un store mínimo; `BehaviorSubject` — prohibido por FR-025; persistir el carrito — contradice Q3 / TKT-062.

## R8 — Rutas lazy alineadas al legado

**Decision**: `loadChildren` / `loadComponent` por feature. Redirect `''` → `/inicio`. Rutas:

| Feature | Ruta | Cuerpo TKT-060 |
|---|---|---|
| inicio | `/inicio` | Hub `.item-nav-ser` (sin stepper ni breadcrumb) |
| busqueda | `/buscar-inscritos` | Maqueta **estática** estado Matrícula; stepper paso 1; CTA sin efecto |
| descargas | `/descargas` | Maqueta **estática** sin stepper; texto 60 días; CTA sin efecto |
| carrito | `/carrito` | Stub + `CcbPageHeader` (título legado) |
| liquidacion | `/liquidacion` | Stub + header |
| afiliados | `/afiliados` | Stub + header (hijos TKT-063) |
| depositos | `/depositos` | Stub + header (hijos TKT-064) |
| especiales | `/especiales` | Stub + header (hijos TKT-065) |
| costumbres | `/costumbres` | Stub + header (hijos TKT-065) |
| login | `/login` | Stub institucional; destino de guarda/401 |

HttpClient **solo** en servicios (`core` / futuros `*.service.ts`). Stubs de TKT-060 no invocan API.

**Rationale**: FR-011…016, guía §11. Maquetas estáticas: clarificación Q5.

**Alternatives considered**: Hash routing `#/` como el legado — innecesario en Angular 22 PathLocationStrategy y rompería el proxy; un solo bundle eager — viola FR-011/SC-010; maqueta de búsqueda con show/hide — es TKT-061.

## R9 — Proxy de desarrollo y environments

**Decision**: `proxy.conf.json` reenvía `/api/**` a `http://localhost:8081` (`solicitudes`). `environment.development.ts`: `apiBaseUrl: ''` (relativo, pasa por proxy), `portalVerificacionUrl` local configurable. `environment.ts` (prod): `apiBaseUrl` y `portalVerificacionUrl` del host público (`certificados.ccb.org.co` / `verificacion.ccb.org.co`). El enlace de menú “Verificación de certificados” **lee** `environment.portalVerificacionUrl` (FR-002).

**Rationale**: FR-028. El canal transaccional habla primero con `solicitudes:8081`. TKT-066 MAY añadir regla a `:8082`; TKT-067 ya vive en otro SPA.

**Alternatives considered**: Llamadas absolutas a `:8081` sin proxy — CORS en local más frágil; hardcodear URL de producción del portal de verificación en el menú — viola FR-002.

## R10 — Locale `es-CO`, TDD y a11y

**Decision**: `lang="es-CO"` en `index.html`; `{ provide: LOCALE_ID, useValue: 'es-CO' }` + `registerLocaleData` (MUST NOT `provideLocale`). Fechas `dd/MM/yyyy`; moneda `$` sin decimales. Título `CCB Certificados`; favicon CCB (mismos archivos que verificación). Ciclo TDD: spec que falla **antes** del componente/servicio/guarda/interceptor/store. Shell y bloques: labels, foco, teclado, `aria-expanded` del menú, overlay cierra y devuelve foco al botón MENÚ, errores `role="alert"` / `aria-live`. Checklist visual §12 en quickstart.

**Rationale**: FR-003, FR-035…038, constitución VIII, RNF-31/33.

**Alternatives considered**: Dejar `lang="en"` del scaffold — viola FR-004; diferir a11y — es criterio de aceptación del ticket; Google Fonts / Inter — prohibido.

## R11 — Licencia TradeGothicLTPro

**Decision**: Copiar `@font-face` y archivos `2C577A_*` desde verificación (mismos que TKT-067). Fallback Helvetica/Arial ya en tokens. Confirmación de licencia para `certificados.ccb.org.co` es un gate **antes de producción** (FR-040), no un bloqueo de implementación.

**Rationale**: Guía §13 / ADR-0001. Los `302991_*` del CSS legacy no están en el repo .NET.

**Alternatives considered**: Cargar Inter/Roboto si faltan woff — prohibido; bloquear el ticket hasta confirmar licencia — el fallback ya está definido.
