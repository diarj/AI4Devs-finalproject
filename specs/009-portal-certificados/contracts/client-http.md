# Contract: Cliente HTTP, sesión y proxy

**Feature**: `009-portal-certificados` | **Date**: 2026-08-12

Este portal **no** publica API. El contrato es el comportamiento del cliente hacia `/api/**` y el almacenamiento de sesión. Los OpenAPI de backend viven en `specs/001`…`008`; TKT-060 no los consume aún.

## sessionStorage

| Clave | Uso |
|---|---|
| `ccb.certificados.accessToken` | Único almacén de credencial en TKT-060 |

- Lectura: valor no vacío (trim) ⇒ sesión presente.
- Escritura: las pruebas inyectan; el portal **no** obtiene el token (sin Cognito, sin MAUC, sin OAuth depósitos).
- MUST NOT usar `localStorage` para tokens (specs deben espiar solo `sessionStorage`).

## `authGuard`

```text
canActivate():
  si !presente → UrlTree hacia /login
  si presente  → true
```

- MUST NOT invocar Cognito ni decodificar JWT.
- MUST NOT registrarse en las rutas de feature de TKT-060.
- MUST existir y estar cubierto por specs (inyección de `sessionStorage`).

## Interceptor de autenticación

| Condición | Header |
|---|---|
| Sin token / vacío | No se agrega `Authorization` |
| Token no vacío | `Authorization: Bearer {token}` |

No modifica otros headers salvo el de autorización.

## Interceptor de correlación

| Condición | Header |
|---|---|
| Toda petición del portal | `X-Correlation-Id: {uuid-de-sesion-de-pagina}` |
| Header ya presente | Se conserva (no se sobrescribe) |

El UUID se genera **una vez** al arrancar la SPA y se reutiliza hasta recargar. MUST NOT generar un id por petición (diferente a `007-portal-verificacion`).

## Interceptor de error

| HTTP | Efecto UI |
|---|---|
| 401 | Navegación a `/login` |
| 503 | Toast `NotificationService` tipo error, clase `.alert-error-bg`, mensaje “El servicio no está disponible en este momento. Intente más tarde.” |
| Otros | Sin contrato adicional en TKT-060 |

MUST NOT revelar stack, cuerpo técnico ni correlation id al usuario.

## HttpClient

- MUST usarse solo en servicios (`providedIn: 'root'` o equivalente).
- MUST NOT inyectarse en componentes.
- Interceptors funcionales registrados con `provideHttpClient(withInterceptors([...]))`.
- Orden sugerido: correlación → auth → error (el de error observa la respuesta).

## Proxy de desarrollo

`proxy.conf.json` (cableado en `ng serve`):

```json
{
  "/api": {
    "target": "http://localhost:8081",
    "secure": false,
    "changeOrigin": true
  }
}
```

`environment.development.ts`: `apiBaseUrl: ''` (URLs relativas `/api/...`).  
`environment.ts`: host público del canal (`https://certificados.ccb.org.co` o el que defina despliegue).

`portalVerificacionUrl` es **otro** campo de environment (menú), no el `apiBaseUrl`.

## CORS

Responsabilidad de los microservicios (constitución VI): orígenes `https://*.ccb.org.co` en prod; localhost solo no-prod. El SPA no relaja CORS. Despliegue previsto: `certificados.ccb.org.co`.
