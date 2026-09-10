# Imagen corporativa — Portal de Certificados

Guía **obligatoria** para TKT-060 (`portal-certificados`) y para todos los tickets FE
posteriores (TKT-061 … TKT-066). La identidad visual del **Servicio Virtual CCB** es
inmutable: el SPA Angular 22 debe reproducir el look & feel del canal actual en
[`linea.ccb.org.co/CertificadosElectronicosR`](https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/buscar-inscritos).

Relacionado: [ADR-0001](./adr/ADR-0001-libreria-componentes-frontend.md),
[IMAGEN_CORPORATIVA_PORTAL_VERIFICACION.md](./IMAGEN_CORPORATIVA_PORTAL_VERIFICACION.md)
(TKT-067 — mismo shell y tokens; este documento cubre el portal transaccional).

---

## 0. Principio

El sitio actual **no es un rediseño**. Es una migración. Quien implemente TKT-060
debe dejar el andamiaje visual listo para que las features (búsqueda, carrito,
descargas, depósitos, especiales) **no inventen UI**.

**Lenguaje visual:** plano, cuadrado, sobrio e institucional. Tipografía
TradeGothicLTPro. Paleta `#033864` / `#1864a1` / `#d11848`. Sin Inter, Roboto,
Material purple, pills redondeados, sombras multi-capa ni presets helm/shadcn/Aura/Lara.

Referencias vivas (comportamiento y composición de pantalla):

| Pantalla | URL |
| --- | --- |
| Búsqueda de inscritos | https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/buscar-inscritos |
| Descarga de certificados | https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/descargas |
| Inicio (hub) | https://linea.ccb.org.co/CertificadosElectronicosR/Index.html#/inicio |

---

## 1. Fuente de verdad (legado)

Proyecto: `CERTIFICADOS_ELECTRONICOS_NET/CCB.Certificados.Presentacion`
(no el de Verificación; ese ya se portó en TKT-067).

| Artefacto | Ruta en el sitio actual |
| --- | --- |
| Shell HTML (logo, menú, rótulo) | `Index.html` |
| Hub de inicio | `App/Inicio.html` |
| Búsqueda de inscritos | `App/Busquedas/BuscarInscritos.html` |
| Descarga de certificados | `App/Descargas/DescargaCertificados.html` |
| Carrito / catálogo | `App/Compras/Certificados.html` |
| Datos del solicitante | `App/Solicitante/Solicitantes.html` |
| Stepper estándar | `App/Directivas/Progreso.html` |
| Stepper depósitos | `App/Directivas/ProgresoDepositos.html` |
| Login depósitos | `App/Depositos/Login.html` |
| CSS corporativo | `Content/style.css` (desde TradeGothic ~L8040; no copiar Bootstrap completo) |
| Utilidades | `Content/sitio.css` |
| Logo | `Images/logo-ccb.svg` |
| Sprite de iconos | `App/Directivas/Iconos.html` |
| Flecha del hub | `Images/go.png` |
| Fuentes | `fonts/2C577A_{0,1,2}_0.{woff2,woff,ttf}` |

> El CSS legacy referencia `fonts/302991_*`, pero esos archivos **no están** en el
> repositorio .NET. Usar `2C577A_*` (misma familia TradeGothicLTPro), ya versionados
> en `frontend/portal-verificacion/public/assets/brand/fonts/`.

**No** copiar `bootstrap.css` / `supernice.css` al SPA nuevo. Extraer tokens y
clases CCB a SCSS propio (como en `portal-verificacion`).

---

## 2. Reutilizar lo ya portado (TKT-067)

`portal-verificacion` ya materializó el shell y los tokens. TKT-060 **debe
partir de esa base**, no reinventarla.

```
frontend/portal-verificacion/
├── public/assets/brand/     ← copiar a portal-certificados
│   ├── fonts/               TradeGothicLTPro
│   ├── images/              logo-ccb.svg, favicons
│   └── icons/               icons-sprite.svg
└── src/styles/ccb/          ← copiar y EXTENDER (no sustituir)
    ├── _tokens.scss
    ├── _fonts.scss
    ├── _base.scss
    ├── _layout.scss
    └── _components.scss
```

Destino obligatorio en TKT-060:

```
frontend/portal-certificados/
├── public/assets/brand/          ← mismos activos
├── src/styles/ccb/               ← tema CCB + extensiones transaccionales
│   ├── _tokens.scss
│   ├── _fonts.scss
│   ├── _base.scss
│   ├── _layout.scss
│   ├── _components.scss          ← botones, alerts, rotulo, forms (ya existen)
│   ├── _stepper.scss             ← NUEVO: .progress-info
│   ├── _result-list.scss         ← NUEVO: .lista-resultados
│   ├── _nav-hub.scss             ← NUEVO: .item-nav-ser
│   └── _spartan.scss             ← NUEVO: primitivos Spartan brain headless → clases CCB
└── src/assets/brand/legacy/      ← extractos CSS de referencia (no se importan al build)
```

`src/styles.scss` debe hacer `@use 'styles/ccb';`. El placeholder Angular
(Inter, degradados púrpura, pills) de `app.html` / `index.html` **se elimina**
en TKT-060.

Ideal a medio plazo: extraer `styles/ccb` + `assets/brand` a un paquete
compartido. Hasta entonces, duplicar y mantener ambos portales visualmente
idénticos en shell y tokens.

---

## 3. Tokens obligatorios

Usar siempre las variables CSS de `src/styles/ccb/_tokens.scss`.
**No** hardcodear hex en componentes de feature.

| Token | Valor | Uso |
| --- | --- | --- |
| `--ccb-azul-institucional` | `#033864` | Rótulo servicio, bordes de botón, enlaces, acento `.rotulo`, stepper labels, paneles de carrito |
| `--ccb-azul-icono` | `#153960` | Fill de iconos informativos |
| `--ccb-azul-enlace-secundario` | `#1864a1` | Acentos secundarios |
| `--ccb-magenta` | `#d11848` | Acento marca (logo) |
| `--ccb-texto` | `#1d1d26` | Texto body |
| `--ccb-texto-secundario` | `#606067` | Subtítulo `.rotulo .delta` |
| `--ccb-gris` / `--ccb-gris-claro` | `#808080` / `#a9aaaa` | Legal, "Servicio Virtual", línea punteada del stepper |
| `--ccb-borde` | `#d5d4d4` | Bordes de títulos, listas, hub |
| `--ccb-fondo` | `#ffffff` | Fondo de página |
| `--ccb-menu-fondo` | `#202221` | Off-canvas |
| `--ccb-input-bg` | `#f6f6f6` | Fondo de `input` / `select` |
| `--ccb-input-borde` | `#7f7f7f` | Borde del `.dropdown-campo` |
| `--ccb-lista-hover` | `#dfe4e9` | Hover de filas de resultados |
| `--ccb-error` | `#ec423d` | Alertas de error, estado módulo error |
| `--ccb-advertencia` | `#f0b229` | Alertas warning, estado incompleto |
| `--ccb-exito` | `#3fb34f` | Stepper completado, estado listo, badge emitido |
| `--ccb-disabled` | `#d5d4d4` | Botón inactivo |
| `--ccb-font-family` | `TradeGothicLTPro`, Helvetica… | Tipografía global |
| `--ccb-container-max` | `1170px` | `.container` |
| `--ccb-radius-btn` | `0.3em` | Único radio permitido (botones) |

**Extensiones de token en TKT-060** (añadir a `_tokens.scss`; no existen aún en
verificación): `--ccb-input-bg`, `--ccb-input-borde`, `--ccb-lista-hover`.

**Excepción documentada del legado:** el acordeón del carrito usa
`.panel-primary` de Bootstrap (`#337ab7` / `#428bca`). Eso **no** es paleta CCB.
En el SPA nuevo el heading del detalle del carrito usa
`--ccb-azul-institucional`. No reintroducir el azul Bootstrap.

**Barra de progreso HTTP:** el legado usa `#29d` (angular-loading-bar). En el
SPA nuevo la barra de loading global usa `--ccb-azul-institucional`.

---

## 4. Shell global (todas las rutas)

Réplica de `Index.html` + el shell ya implementado en
`frontend/portal-verificacion/src/app/app.html`.

1. **Header:** logo SVG + texto "Servicio Virtual" (oculto &lt; `md`) + botón MENÚ
   (tres barras `#d5d4d4` + label "MENÚ" en versales, letter-spacing 3px).
2. **Rótulo:** barra `#033864` a ancho completo con `<h1>` blanco
   "Certificados Electrónicos".
3. **Contenido:** `router-outlet` dentro de `.container` / `.principal`.
4. **Menú off-canvas:** fondo `#202221`, ancho máx. 390px, derecha.

### Ítems del menú (portal-certificados)

| Grupo | Texto | Destino |
| --- | --- | --- |
| Principal | Inicio | `routerLink` `/inicio` |
| Principal | Solicitud de certificados | `routerLink` `/buscar-inscritos` |
| Principal | Descarga de certificados | `routerLink` `/descargas` |
| Principal | Verificación de certificados | URL del `portal-verificacion` (env, no hardcode de producción en el menú de verificación) |
| Principal | Preguntas frecuentes | `https://www.ccb.org.co/Preguntas-frecuentes/Certificados-CCB-papel-en-blanco` |
| Submenú | Términos y condiciones | PDF CCB (ver §10) |
| Submenú | Protección de datos | `https://www.ccb.org.co/Proteccion-de-datos-personales` |
| Submenú | Contáctenos | `https://www.ccb.org.co/Escribanos` |
| Pie menú | Cámara de Comercio de Bogotá / Todos los derechos reservados | texto `#808080` 13px |

`index.html`: `lang="es-CO"`, `<title>CCB Certificados</title>`, favicon CCB
(no el de Angular). Locale Angular `es-CO` (fechas `dd/MM/yyyy`, moneda
`$` sin decimales: equivalente a `currency:"$":0` del legado).

Escape cierra el menú. Overlay z-index 98 / panel 99 (como el legado).

---

## 5. Anatomía de una pantalla de feature

Todas las pantallas transaccionales (búsqueda, descargas, carrito, solicitante,
depósitos, especiales) siguen **el mismo esqueleto**. Extraerlo en TKT-060 como
layout/componente compartido (`CcbPageShell` o equivalente), no copiarlo en
cada feature.

```
.container
  [stepper]                         ← solo flujos con pasos (no en descargas)
  ul.breadcrumb                     ← Solicitudes › … › actual
  .principal > .columna-unica
    .navegacion-superior            ← a.btn-icon-text "Atrás"
    h3.rotulo                       ← título; opcional span.delta (contexto)
    p.info-descripcion              ← instrucción de la pantalla
    [p.mensajeNit]                  ← solo si criterio = NIT
    fieldset
      form …                        ← .form-group + .form-control / .dropdown-campo
      [alertas]
      .center > button.btn          ← CTA principal centrado
      [resultados]                  ← .ingreso-busqueda-resultados
    .navegacion-inferior            ← mismo "Atrás" repetido abajo
```

### Breadcrumb

- Lista `ul.breadcrumb`, sin fondo Bootstrap.
- Separador: icono SVG `#arrow-right` del sprite (no `/` ni `>` de texto).
- Color y peso: `--ccb-azul-institucional`, bold.
- Último ítem: `.active`, sin enlace.

### Atrás

`a.btn-icon-text`: recuadro 2.5rem con borde institucional + icono `#arrow-left`
+ texto "Atrás". Hover: recuadro relleno `#033864`, icono blanco.
**Siempre** arriba y abajo (patrón del legado).

### Título `.rotulo`

- Borde 1px `#d5d4d4` en top/right/bottom; acento izquierdo 5px `#033864`.
- Padding 25px 15px. Título bold ~1.4em negro.
- Contexto previo (si aplica): `span.delta` encima, 1.25rem, color `#606067`
  (ej. "Búsqueda empresa" sobre "Carro de compras").

### CTA

`.btn`: fondo blanco, texto y borde `#033864`, padding `1rem 2rem`, radio
`0.3em`. Hover: fondo `#033864`, texto blanco. Disabled: borde/texto `#d5d4d4`.
El CTA principal va en `.center` (centrado). No usar `btn-primary` de Bootstrap
ni `p-button` / `hlm-button` con tema Aura o shadcn.

---

## 6. Patrones de pantalla a conservar

### 6.1 Hub de inicio (`/inicio`)

Lista de opciones a ancho de contenedor, **sin** stepper ni breadcrumb.

Cada opción es un `.item-nav-ser.list-group-item`:

- Altura mínima 70px, bordes horizontales `#d5d4d4`, sin radio.
- Izquierda: `h2` en `#033864` (Solicitud / Descarga / Verificación).
- Derecha: flecha `Images/go.png` (portar a `assets/brand/images/go.png`) o
  equivalente SVG del sprite.
- Iconos Glyphicon del legado se sustituyen por símbolos del sprite CCB
  (`#list-alt` / documento, download, check). No cargar Glyphicons.

Texto legal bajo la lista (Ley 527 de 1999) en color de body.

### 6.2 Búsqueda de inscritos (`/buscar-inscritos`) — TKT-061, andamiaje en TKT-060

Stepper **paso 1** (BUSQUEDA actual, CERTIFICADOS y PAGO pendientes).

Campos, en este orden:

1. **Opciones de Búsqueda** — select corporativo. Valores del legado:
   Matrícula, Identificación, Razón Social, Palabra Clave, Proponente.
2. **Tipos de Identificación** — visible solo si la opción lo requiere.
   Valores: CÉDULA DE CIUDADANÍA, NIT, CÉDULA DE EXTRANJERÍA, PASAPORTE.
3. **Filtro** / **Número de Identificación** (el label cambia si opción =
   Identificación y tipo = NIT).
4. **Dígito de Verificación** — solo NIT. Placeholder "Digíte el digito de
   verificación".
5. CTA **Buscar Inscritos**.

Si tipo = NIT: párrafo `.mensajeNit` (bold):
«El criterio de búsqueda por tipo de identificación NIT aplica para consultar
Personas Jurídicas.»

Resultados: ver §7 (lista). Cada fila navega al carrito/catálogo de esa
matrícula. Mostrar nombre, organización jurídica, Nº proponente, estado de
matrícula (Activa / Cancelada) y estado de proponente.

### 6.3 Descarga de certificados (`/descargas`) — TKT-066, andamiaje en TKT-060

**Sin stepper.** Breadcrumb: Solicitudes › Descarga de certificados.

Texto `.info-descripcion`:
«Una vez se aprueba el pago cuenta con 60 días calendario para hacer la
descarga y la verificación ilimitada del certificado.»

Campos: Tipos de Identificación → Número de Identificación → Dígito de
Verificación (si NIT) → CTA **Buscar**.

Resultados: columnas **Solicitud** (número de cotización + fecha `dd/MM/yyyy`)
y **Estado**. Botón `.btn` de descarga **solo** cuando el certificado está
emitido (legado: `estadoId === 9`). El botón no abre una pestaña vacía: usa la
URL pre-firmada S3 del API de descargas.

### 6.4 Carrito (referencia para `CarritoIndicator` / store visual)

Stepper **paso 2**. Título con `.delta` "Búsqueda empresa" + "Carro de compras".

- Texto de instrucción del legado (tope 100) en `.info-descripcion`.
- Rótulo **RESULTADOS**. Tabla de dos columnas: **Tipo de certificado**
  (nombre + `Valor c/u $`) y **Cantidad** (`+` / `-` `.btn` y el número).
- CTA **Adicionar otros certificados** si hay tipos (también con cantidades en 0).
- Con ≥ 1 unidad: rótulo **DETALLE** y heading colapsable TOTAL / Ver detalle /
  recuento / chevron (`--ccb-azul-institucional`, texto blanco). Tabla de líneas:
  **Tipo de certificado** (MUST NOT “Nombre o razón social”), **Cantidad**,
  **Valor**, **X**. CTA **Confirmar** centrado debajo.
- `CarritoIndicator` del shell en otras rutas del flujo (no en `/carrito` ni
  `/descargas`) para no duplicar el heading TOTAL.
- Alertas de afiliado: `.alert.alert-info-bg` + icono `#alert-info`.

`CarritoIndicator` (TKT-060) debe poder vivir en el shell o en el heading del
detalle usando este mismo lenguaje (no un FAB ni un badge Material).

### 6.5 Formularios de solicitante / login depósitos

`/liquidacion` tiene **dos fases** (paridad `BuscarSolicitantes.html` → `Solicitantes.html`):

1. **Búsqueda Solicitante** — Tipos de Identificación, Número de Identificación,
   Digito de Verificación (solo NIT, 1 dígito) y CTA **Buscar**.
2. **Datos solicitante** — nombres, teléfono, e-mail, dirección, T&C y CTA
   **Liquidar** / Continuar.

- Label encima del control (`display: block`). Requeridos: `<abbr title="Required">*</abbr>`.
- Ayudas: `.help-block` (teléfono 7–10, dirección mín. 10).
- Checkbox de T&C con enlace subrayado al PDF correspondiente.
- CTA centrado **Buscar** (fase 1) y **Liquidar** / Continuar (fase 2), disabled hasta el formulario de esa fase sea válido.

---

## 7. Componentes compartidos que TKT-060 debe dejar listos

Estos son los bloques visuales que las features posteriores **reutilizan**.
Implementarlos en `src/app/shared/` (o `src/app/ui/`) con clases CCB, specs
primero (TDD del ticket).

| Componente TKT-060 | Clases / patrón legado | Notas |
| --- | --- | --- |
| Shell (`app.html`) | header + `.rotulo-servicio` + off-canvas | Copiar de `portal-verificacion` |
| `CcbPageHeader` | breadcrumb + Atrás + `.rotulo` + `.info-descripcion` | Inputs: crumbs, título, delta, backLink |
| `CcbStepper` | `.progress-info.paso{1-3}` + sprite `#progress-*` | Estándar: BUSQUEDA / CERTIFICADOS / PAGO. Depósitos: INGRESAR / DILIGENCIAR / PAGAR |
| `CcbSelect` | `.dropdown-campo` + chevron rotado 90° | Fondo `#f6f6f6`, borde `#7f7f7f`, icono en franja derecha 53px. Spartan `BrnSelect` headless mapeado aquí |
| `CcbResultList` | `.ingreso-busqueda-resultados` | Índice "Se encontraron N resultados…"; header de columnas oculto en mobile; hover `#dfe4e9`; chevron derecho |
| `ErrorMessage` | `.alert.alert-error-bg` + `#alert-danger` | Fondo `rgba(236,66,61,.2)`, sin borde. No toast técnico |
| `LoadingSpinner` | barra superior fija | Color `--ccb-azul-institucional`. No spinner Material |
| `NotificationService` | toasts = `.alert-info-bg` / `.alert-error-bg` / `.alert-warning-bg` / `.alert-succes-bg` | Servicio propio. Nunca Aura/helm |
| `CarritoIndicator` | recuento + acceso al detalle | Tipografía CCB; no FAB |

### Stepper — reglas

Tres iconos por paso en el sprite: `#progress-ready` (check verde),
`#progress-currently` (paso actual), `#progress-next` (círculo pendiente).
La clase `.pasoN` en el contenedor **oculta** los SVG que no aplican
(el legado lo hace con CSS, no con `*ngIf` de tres plantillas).

- Línea sólida verde `#3fb34f` = tramo completado.
- Línea punteada `#808080` = tramo pendiente.
- Label del paso completado en `#3fb34f`.
- Borde inferior del bloque: `#d5d4d4`.
- En mobile, padding de ítems `0 1.2em`.

No usar el stepper visual de kit. MUST usar `CcbStepper`.

### Lista de resultados — reglas

- Desktop: fila con nombre (~62 % ancho) + columna secundaria + chevron
  absoluto a la derecha.
- Mobile: header `.encabezado` **oculto**; cada celda muestra su `.label`
  (Nombre o razón social / Matrícula / Estado).
- Filas son enlaces a ancho completo, padding 20px 0, borde inferior `#d5d4d4`.
- Hover/focus: fondo `#dfe4e9`.

### Select corporativo — reglas

No usar el `<select>` nativo desnudo ni el dropdown Material. El control es
un wrapper `.dropdown-campo`:

- Fondo `#f6f6f6`, borde 1px `#7f7f7f`, sombra inset mínima (la del legado).
- Chevron `#arrow-right` rotado 90°, en contenedor derecho con borde izquierdo.
- Altura de control 44px. Radio 0.
- Primera opción: "Seleccione" (con espacio inicial en el legado; en el SPA
  basta el placeholder "Seleccione").

### Alertas

| Clase | Uso |
| --- | --- |
| `.alert-error-bg` | Validación / error de negocio (NIT inválido, sin resultados de dígito) |
| `.alert-info-bg` | Afiliado, 60 días, mensajes informativos |
| `.alert-warning-bg` | Advertencias |
| `.alert-succes-bg` | Éxito (fondo `rgba(63,179,79,.2)`) |
| `.alert-info` | Borde institucional, sin fondo (verificación / info 60 días con icono) |

Estructura: `.alert-body` con SVG + `.alert-heading`. Radio del alert
`0.5em` (el legado lo permite aquí; **no** en botones ni inputs).

---

## 8. Spartan brain headless + Tailwind 4 (ADR-0001)

TKT-060 instala **`@spartan-ng/brain`** (MIT, headless) y **Tailwind CSS 4**. El tema
CCB manda; las librerías no aportan look. MUST NOT `@spartan-ng/helm` ni `primeng`.

### Spartan brain — mapeo obligatorio

| Primitivo / bloque | Mapeo CCB |
| --- | --- |
| Botones | `.btn` / `.btn-icon-text` (HTML CCB; no helm button) |
| `BrnSelect` | `.dropdown-campo` vía `CcbSelect` |
| Toasts | `.alert-*-bg` vía `NotificationService` propio |
| Dialog | `.certificado-modal` (borde `#808080`, padding 40/20, ancho ~630px) |
| Tabla historial | HTML + clases CCB (`CcbResultList` / bordes `#d5d4d4`, hover `#dfe4e9`). MUST NOT DataTable de kit ni zebra Material |
| Stepper | **evitar** kit; usar `CcbStepper` |
| Loading HTTP | barra 2–3px, `--ccb-azul-institucional` |
| File upload (depósitos) | zona con borde `#d5d4d4`; rechazo no-PDF con `.alert-error-bg` |

Prohibido importar helm, temas Aura, Lara, Nora o Material.

### Tailwind 4 — uso permitido vs prohibido

**Permitido:** layout (`flex`, `grid`, `gap`, `w-full`, breakpoints),
espaciado que ya existe en el legado (`mb-8` ≈ `2rem` del `.rotulo`).
Colores **solo** vía tokens: `bg-[var(--ccb-azul-institucional)]` o un
`@theme` de Tailwind mapeado a `--ccb-*`.

**Prohibido:** paleta default (`blue-600`, `slate-*`, `violet-*`),
`rounded-full`, `rounded-xl`, `shadow-lg` / `shadow-md`, `font-sans` que
cargue Inter/system, `bg-gradient-*`, pills.

El `@theme` de Tailwind 4 debe declarar:

```css
@theme {
  --font-sans: var(--ccb-font-family);
  --color-ccb-azul: var(--ccb-azul-institucional);
  --color-ccb-texto: var(--ccb-texto);
  --color-ccb-borde: var(--ccb-borde);
  --radius-ccb-btn: var(--ccb-radius-btn);
}
```

---

## 9. Iconografía

Sprite único: `/assets/brand/icons/icons-sprite.svg` (el de TKT-067, ampliado
si faltan glifos del Presentacion).

```html
<svg class="icon" aria-hidden="true">
  <use href="/assets/brand/icons/icons-sprite.svg#arrow-left"></use>
</svg>
```

Símbolos mínimos para TKT-060 (ya están en el sprite de verificación o en
`Iconos.html` del Presentacion):

`arrow-left`, `arrow-right`, `alert-info`, `alert-danger`, `alert-warning`,
`progress-ready`, `progress-currently`, `progress-next`, `icon-close`,
`help-tooltip`, `info`.

No Glyphicon, no Font Awesome, no iconos de kit con look default.

---

## 10. Textos, locale y enlaces a preservar

| Concepto | Valor |
| --- | --- |
| Título HTML | `CCB Certificados` |
| Rótulo de servicio | Certificados Electrónicos |
| Marca header | Servicio Virtual |
| Vigencia descarga/verificación | 60 días calendario, verificación ilimitada |
| Tope de carrito | 100 unidades en la misma transacción |
| Términos (canal general) | `https://recursos.ccb.org.co/ccb/servicios_linea/tyc/Terminos_Y_condiciones_verificacion_Certificados_Electronicos.pdf` |
| Términos depósitos | PDF TyC depósitos estados financieros CCB |
| Círculo de afiliados | `https://www.ccb.org.co/Circulo-de-Afiliados` |
| Clave virtual (login depósitos) | servicio de clave CCB (enlace "¿Olvidó su contraseña?") |
| Moneda | `$` sin decimales, locale `es-CO` |
| Fecha | `dd/MM/yyyy` |

Copy de botones del legado (respetar, no "modernizar"): **Buscar Inscritos**,
**Buscar**, **Atrás**, **Confirmar**, **Continuar**, **Adicionar otros
certificados**, **Nueva Busqueda**.

---

## 11. Cómo aplicar el tema en el código (TKT-060)

1. Eliminar el template default de Angular en `app.html` (Inter / pills /
   degradados). Sustituir por el shell CCB.
2. `src/styles.scss`: `@use 'styles/ccb';` + entrada Tailwind. No desactivar
   el tema CCB.
3. Features: **clases CCB primero**. Tailwind solo para layout. Hex solo en
   `_tokens.scss`.
4. Si hace falta un estilo nuevo: extender `_components.scss` /
   `_result-list.scss` / `_stepper.scss` con `var(--ccb-*)`.
5. Spartan brain: primitivos → esas clases (solo dentro de `Ccb*`). Specs de componentes shared deben
   afirmar clases CCB (ej. el CTA tiene `.btn`, el error tiene `.alert-error-bg`).
6. Tipografía: no cargar Google Fonts.

Estructura de features lazy-loaded (rutas alineadas al legado para no romper
comunicación/analítica):

| Feature TKT-060 | Ruta legado | Ruta nueva |
| --- | --- | --- |
| inicio (hub) | `/inicio` | `/inicio` (redirect `''` → `/inicio`) |
| busqueda | `/buscar-inscritos` | `/buscar-inscritos` |
| carrito | `/matriculas/inicio` | `/carrito` (query `matricula`, `proponente`) |
| liquidacion | solicitante / resumen | `/liquidacion` |
| descargas | `/descargas` | `/descargas` |
| afiliados | `/login-afiliados` … | `/afiliados/...` |
| depositos | `/login-depositos` … | `/depositos/...` |
| especiales | varias | `/especiales/...` |
| costumbres | `/certificados-costumbres` | `/costumbres/...` |

Los **stubs** de TKT-060 (rutas + `loadComponent`) deben renderizar el
`CcbPageHeader` con el título correcto aunque el cuerpo sea un placeholder.
Así el look & feel se valida antes de TKT-061+.

---

## 12. Checklist de aceptación visual (TKT-060)

### Shell y marca

- [ ] Logo CCB + "Servicio Virtual" visibles en el primer viewport (desktop)
- [ ] Barra `#033864` con "Certificados Electrónicos"
- [ ] Tipografía TradeGothicLTPro (o fallback Helvetica/Arial) en body y títulos
- [ ] Menú off-canvas `#202221` con los ítems de §4
- [ ] `index.html` en `es-CO`, título "CCB Certificados", favicon CCB
- [ ] **Cero** rastro del placeholder Angular (Inter, pills, degradado púrpura)

### Andamiaje de UI compartida

- [ ] `CcbPageHeader` con breadcrumb (flecha SVG), Atrás, `.rotulo`, `.info-descripcion`
- [ ] `CcbStepper` con pasos BUSQUEDA / CERTIFICADOS / PAGO y estados ready/current/next
- [ ] `CcbSelect` con `.dropdown-campo` (fondo `#f6f6f6`, chevron)
- [ ] `CcbResultList` desktop + mobile (labels visibles solo en mobile)
- [ ] `ErrorMessage` = `.alert-error-bg`; `NotificationService` no usa Aura
- [ ] `LoadingSpinner` = barra superior institucional
- [ ] `CarritoIndicator` coherente con el detalle TOTAL del legado

### Stack

- [ ] Spartan **brain** headless; ningún helm/Aura/Lara importado
- [ ] Tailwind `@theme` mapeado a `--ccb-*`; sin `rounded-full` / `shadow-lg` en UI CCB
- [ ] Activos en `public/assets/brand/` (mismos que verificación)
- [ ] Contraste WCAG 2.1 AA (RNF-33)
- [ ] Responsive Chrome, Edge, Firefox, Safari (RNF-31)

### Stubs de ruta

- [ ] `/inicio` muestra el hub `.item-nav-ser` (aunque los destinos aún no tengan negocio)
- [ ] `/buscar-inscritos` muestra el esqueleto de §6.2 (stepper paso 1)
- [ ] `/descargas` muestra el esqueleto de §6.3 (sin stepper, texto 60 días)

---

## 13. Licencia de fuente

`TradeGothicLTPro` es propiedad de Linotype/MyFonts (build ID 2905978 en el CSS
legacy; pageviews licenciados: 250.000). Confirmar con CCB que la licencia web
cubre el nuevo despliegue (`certificados.ccb.org.co`) **además** de
`verificacion.ccb.org.co` antes de producción. Si no aplica, mantener el stack
de fallback ya definido en los tokens.

---

## 14. Qué no hacer

- No introducir Angular Material ni CDK de aspecto Material.
- No "mejorar" el diseño (cards con sombra, botones pill, bottom nav, dark mode).
- No usar tablas HTML con look Bootstrap striped para búsqueda/descargas: usar
  `.lista-resultados`.
- No dejar el `app.html` default de `ng new`.
- No copiar `bootstrap.css` completo al bundle.
- No cambiar copy institucional ("Servicio Virtual", "Certificados Electrónicos",
  "Buscar Inscritos") por sinónimos de producto.
