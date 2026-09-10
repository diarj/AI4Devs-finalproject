# ADR-0001 — Librería de componentes UI para los frontends Angular 22

- **Estado:** Aceptada (enmendada 2026-08-12)
- **Fecha:** 2026-07-17
- **Enmienda:** 2026-08-12 — se sustituye PrimeNG 22 (licencia PrimeUI) por `@spartan-ng/brain` MIT
- **Decisores:** Arquitectura de Software CCB
- **Ámbito:** `frontend/portal-certificados`, `frontend/portal-verificacion`
- **Relacionado con:** PRD §15.2 (Stack Frontend), AGENTS.md (2 apps Angular 22)

---

## Contexto

El proyecto es la **migración** del canal digital de certificados electrónicos existente
(`CERTIFICADOS_ELECTRONICOS_NET`) hacia dos SPAs en **Angular 22**. El sitio actual está
construido con **AngularJS 1.x + jQuery + Bootstrap 3 + angular-ui-bootstrap**.

Restricción dura del negocio: **el estilo corporativo de la CCB no puede modificarse**. La
identidad visual del sitio actual es **CSS corporativo propio construido sobre Bootstrap**, no
un tema de ninguna librería de componentes. Sus elementos clave, extraídos del código actual
(`CCB.Certificados.Presentacion/Content/style.css`), son:

| Elemento | Valor en el sitio actual |
| --- | --- |
| Tipografía corporativa | `TradeGothicLTPro` (Linotype, licencia comercial MyFonts) + variantes `-Light` y `-Bd2`; fallback HelveticaNeue/Helvetica/Arial |
| Archivos de fuente | `Content/fonts/302991_0_0.{eot,woff2,woff,ttf,svg}` (y `_1_0`, `_2_0`) |
| Azul institucional (primario) | `#033864` |
| Azul secundario / enlaces | `#1864a1` |
| Acento magenta CCB | `#d11848` |
| Color de texto | `#1d1d26`; grises `#808080` / `#a9aaaa` |
| Logo | `images/logo-ccb.svg` + rótulo "Servicio Virtual" |
| Estructura | Header off-canvas, `.rotulo-servicio` con `<h1>`, menú principal + submenú, grid Bootstrap |

El lenguaje visual es **plano, cuadrado, sobrio e institucional**, deliberadamente alejado de
Material Design.

La decisión a tomar: qué librería de componentes usar en Angular 22, dado que el diseño ya está
definido, es inmutable, y **no se pagará licencia comercial de UI**.

## Compatibilidad con Angular 22 (verificada 2026-08-12)

| Librería | Versión | Angular 22 | Licencia |
| --- | --- | --- | --- |
| Angular Material | 22.x | Nativa | MIT |
| `@spartan-ng/brain` | 1.3.x | `>=21 <23` | MIT |
| PrimeNG 22 | 22.0.0 | Oficial | PrimeUI (Community/Commercial) |
| Optimus UI | 1.0.x | Peers Angular 21 (v2 en roadmap) | MIT (fork) |

## Decisión

Se adopta **`@spartan-ng/brain` (solo la capa headless)**, combinado con **Tailwind CSS 4** y un
**tema corporativo CCB propio** que reproduce fielmente la identidad del sitio actual.

MUST NOT instalar `@spartan-ng/helm` ni el preset Tailwind de helm/shadcn (equivalente visual de
Aura). Los primitivos se envuelven en componentes `Ccb*` (`CcbSelect`, diálogos, etc.) mapeados a
clases `--ccb-*`. El stepper visual de la librería MUST NOT usarse; se usa `CcbStepper`.

Cuando el requisito es reproducir un diseño corporativo fijo hecho a medida, el criterio de
selección no es "qué librería trae más componentes", sino **cuál impone menos su propio lenguaje
visual** y **puede usarse sin licencia de pago**:

- **Angular Material** es fuertemente opinado: sus componentes traen la anatomía de Material
  Design incrustada (ripple, elevación, form-fields con label flotante, shape tokens). Aunque se
  cambien los colores mediante design tokens, los componentes seguirían "sabiendo" a Google.
- **`@spartan-ng/brain`** aporta **solo comportamiento y accesibilidad** (ARIA, foco, teclado,
  overlay CDK) y el equipo pone el **100 % del CSS**, lo que permite **reproducir el diseño pixel
  a pixel**. Select, dialog, calendar y combobox cubren el portal transaccional; tablas de
  historial se componen con HTML + clases CCB (`CcbResultList`), no con un DataTable de kit.
- **PrimeNG 22** cumple el criterio headless, pero desde v22 exige licencia PrimeUI. CCB no
  califica para Community (ingresos/plantilla) y no pagará Commercial.

## Consecuencias

**Positivas**
- Fidelidad total al estilo corporativo CCB inmutable.
- Licencia MIT: sin clave, sin aviso de licencia en UI, sin asiento por desarrollador.
- Reutilización directa de la fuente `TradeGothicLTPro` y de la paleta corporativa.
- A11y heredada de CDK (mejor punto de partida que PrimeNG unstyled).

**Negativas / riesgos a gestionar**
- No hay DataTable server-side ni file-upload de kit: historial (TKT-066) y depósitos se
  implementan con bloques CCB propios.
- **Licencia de fuente:** `TradeGothicLTPro` es de Linotype/MyFonts. **Debe confirmarse con la CCB
  que la licencia web cubre el nuevo despliegue** antes de producción; si no, fallback
  Helvetica/Arial.
- El modo headless traslada al equipo el mantenimiento del CSS corporativo (no hay tema listo).
- `portal-verificacion` sigue sin el kit (desviación acotada TKT-067); si más adelante necesita
  primitivos, MUST usar brain, no helm.

## Alternativas consideradas

1. **Angular Material** — Descartada: su fortaleza (Material Design coherente) es justo lo que
   aquí sobra. Reproducir un look no-Material exige luchar contra el framework.
2. **PrimeNG 22 + licencia Commercial** — Descartada por decisión de no pagar licencia PrimeUI.
3. **PrimeNG 21 MIT** — Descartada: peers de Angular 21; no es compatible de forma limpia con
   Angular 22.
4. **Optimus UI / Angulux** (forks MIT de PrimeNG) — Descartadas hoy: Optimus aún peers Angular 21;
   Angulux es demasiado inmaduro para un canal público CCB.
5. **Spartan helm (shadcn)** — Descartada: impone radius, sombras y paleta ajenos a CCB.
6. **Enfoque mixto (kit distinto por portal)** — Descartada: duplica mantenimiento.

## Notas de implementación (para fases posteriores)

- Portar los `@font-face` de `TradeGothicLTPro` y sus archivos de fuente.
- Trasladar la paleta (`#033864`, `#1864a1`, `#d11848`, `#1d1d26`) a design tokens / variables CSS
  compartidas entre ambos portales.
- Reconstruir el layout corporativo (header off-canvas, `rotulo-servicio`, logo SVG, menú/submenú,
  footer "Todos los derechos reservados") como componentes standalone compartidos.
- El esqueleto del tema corporativo se abordará en una tarea posterior (no incluido en este ADR).

### Actualización 2026-07-30 — Portal de verificación (TKT-067)

Se materializó el esqueleto de imagen corporativa en `frontend/portal-verificacion`:

| Elemento | Ubicación |
| --- | --- |
| Guía de uso | [`docs/IMAGEN_CORPORATIVA_PORTAL_VERIFICACION.md`](../IMAGEN_CORPORATIVA_PORTAL_VERIFICACION.md) |
| Tokens + SCSS activo | `frontend/portal-verificacion/src/styles/ccb/` |
| Fuentes / logo / sprite | `frontend/portal-verificacion/public/assets/brand/` |
| Extracto CSS legacy (referencia) | `frontend/portal-verificacion/src/assets/brand/legacy/` |
| Shell HTML (logo, menú, rótulo) | `frontend/portal-verificacion/src/app/app.html` |

**Nota sobre fuentes:** el CSS legacy apunta a `302991_*`, archivos ausentes en el repo .NET.
Se versionaron los `2C577A_*` disponibles (misma familia TradeGothicLTPro). Ver la guía
de imagen corporativa §1 y §8 (licencia).

`portal-certificados` deberá reutilizar el mismo set de tokens/activos cuando inicie su
tema (idealmente extrayendo un paquete/shared brand común).

### Actualización 2026-08-12 — Portal de certificados (TKT-060)

Guía obligatoria de look & feel transaccional (búsqueda, descargas, stepper,
listas, selects, hub de inicio), reutilizando el tema de verificación:

[`docs/IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md`](../IMAGEN_CORPORATIVA_PORTAL_CERTIFICADOS.md)

Referencias del canal actual: [buscar-inscritos](https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/buscar-inscritos),
[descargas](https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/descargas).
Fuente de código: `CERTIFICADOS_ELECTRONICOS_NET/CCB.Certificados.Presentacion`.

### Enmienda 2026-08-12 — Licencia PrimeUI

PrimeNG 22 dejó de ser MIT y exige clave PrimeUI (Community o Commercial). CCB no pagará
licencia. Se sustituye PrimeNG 22 unstyled por `@spartan-ng/brain` (MIT, Angular 22),
conservando el criterio original del ADR: **headless + 100 % CSS CCB**. Prohibido helm/shadcn.
