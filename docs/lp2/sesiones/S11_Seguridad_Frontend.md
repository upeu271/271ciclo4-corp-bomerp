# S11 - Seguridad frontend

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Con el backend protegido, la SPA dejó de funcionar: todas sus peticiones reciben `401`. Ahora la aplicación del navegador tiene que iniciar sesión, conservar el token mientras dure, renovarlo cuando venza y mostrar a cada persona solo las opciones que su rol permite. Todo eso sin guardar contraseñas ni exponer el token más de lo necesario. En esta sesión integras la SPA con el servidor de identidad y proteges su navegación y sus acciones.

### 1.2 Índice

1. Login y sesión.
2. Almacenamiento y expiración del token.
3. Guards e interceptores.
4. Menú por permisos y rutas protegidas.
5. Manejo de 401 y 403.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Integrar** la SPA con el backend seguro mediante el flujo Authorization Code con PKCE, y **proteger** la navegación y las acciones según los permisos del usuario.

### 1.4 Producto de sesión

`bomerp-frontend` con inicio y cierre de sesión en Keycloak por Authorization Code con PKCE, sesión en `sessionStorage` con renovación del token, interceptor que envía `Authorization: Bearer`, `authGuard` y `rolGuard` en las rutas, pantalla **Sin permiso**, menú y botones según el rol, y mensajes claros para `401` y `403`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el backend de S10 y Keycloak funcionando con los tres usuarios de laboratorio. Leer el caso de 1.6. | Guía de S10 y esta guía. |
| Clase presencial | La seguridad de la SPA se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la matriz de accesos con los tres usuarios. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el botón que el vendedor no debía ver

En una aplicación, el menú mostraba a todos el botón **Anular venta**. El backend rechazaba la acción a los vendedores, pero ellos veían un error rojo cada vez que lo intentaban y llamaban a soporte. En otra, para "no perder la sesión", el token se guardaba sin fecha de vencimiento: una computadora compartida dejó la sesión de un supervisor abierta durante días.

**Activación de conocimientos previos**

En S10 obtuviste un token enviando usuario y contraseña desde la terminal: ¿por qué no conviene que la SPA haga lo mismo?

**Comprensión**

¿Qué debió hacer la pantalla con el botón y qué debió hacer la aplicación con el token de la computadora compartida?

### 1.7 Ubicación en el curso

- Unidad: U2 - Frontend SPA empresarial seguro.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.
- Avance del producto en esta sesión: SPA con inicio de sesión y control de acceso por rol.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: SPA y CRUD independiente"] --> B["S8: CRUD dependiente"] --> C["S9: Cabecera–detalle y reportes"] --> D["S10: Seguridad backend"] --> E["S11: Seguridad frontend"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Inicio de sesión con Authorization Code y PKCE**

```mermaid
flowchart TB
    U["Usuario en la SPA"] -->|"1. Iniciar sesión"| S["AuthService: genera code_verifier y code_challenge"]
    S -->|"2. redirige con code_challenge"| KC["Pantalla de login de Keycloak"]
    KC -->|"3. vuelve a /auth/callback con code"| CB["AuthCallback"]
    CB -->|"4. code + code_verifier"| T["Keycloak: endpoint de token"]
    T -->|"5. access, refresh e id token"| S
    S --> I["authInterceptor: Authorization Bearer"]
    I --> API["bomerp-backend"]
    API -. "401" .-> I
    I -. "renueva con refresh token" .-> T
```

Lectura del diagrama: la SPA nunca recibe la contraseña. Redirige a la pantalla de Keycloak, que devuelve un código de un solo uso; la SPA lo cambia por los tokens demostrando con el `code_verifier` que es la misma aplicación que inició el proceso. Desde ahí, el interceptor agrega el token a cada petición y, si el backend responde `401`, intenta renovarlo una vez antes de pedir un nuevo inicio de sesión.

### 2.2 Login y sesión

El **flujo Authorization Code** separa la pantalla de login (en Keycloak) de la aplicación: la SPA no ve la contraseña. **PKCE** (Proof Key for Code Exchange) protege el código: la SPA genera un secreto aleatorio (`code_verifier`), envía solo su huella SHA-256 (`code_challenge`) al iniciar y el secreto al canjear el código. Quien robe el código no tiene el secreto. El parámetro `state` asegura que la respuesta corresponde a un login que esta pestaña inició. La **sesión** de la SPA es el conjunto de tokens vigentes.

### 2.3 Almacenamiento y expiración del token

**Tabla 2. Dónde guardar los tokens**

| Lugar | Ventaja | Riesgo | Uso en BomERP |
|---|---|---|---|
| Memoria (solo la variable) | Lo más difícil de robar | Se pierde al recargar la página | — |
| `sessionStorage` | Sobrevive a recargas; desaparece al cerrar la pestaña | Lo puede leer un script malicioso de la propia página | Elegido |
| `localStorage` | Sobrevive a cerrar el navegador | Persiste en computadoras compartidas | Descartado |

El **access token** vence en minutos (5 por defecto en Keycloak). El **refresh token** permite pedir uno nuevo sin volver a escribir la contraseña. Si también vence, hay que iniciar sesión de nuevo.

### 2.4 Guards e interceptores

Un **guard** decide si una ruta se puede abrir: `authGuard` exige sesión y, si no la hay, inicia el login recordando a dónde se quería ir; `rolGuard` exige un rol y, si falta, lleva a **Sin permiso**. Un **interceptor** procesa todas las peticiones HTTP: `authInterceptor` agrega el token solo a las peticiones dirigidas al backend propio, nunca a otros sitios.

### 2.5 Menú por permisos y rutas protegidas

El **menú por permisos** muestra cada opción solo a los roles que pueden usarla, y lo mismo con los botones de cada pantalla. Esto es **experiencia de usuario**, no seguridad: quien manipule el navegador puede ver el botón oculto, pero el backend de S10 seguirá respondiendo `403`.

### 2.6 Manejo de 401 y 403

**Tabla 3. Qué hace la SPA ante cada respuesta**

| Respuesta | Significa | La SPA |
|---|---|---|
| `401` | El token falta o venció | Renueva el token y repite la petición; si no puede, inicia el login |
| `403` | El rol no tiene permiso | Muestra "Tu rol no permite realizar esta acción." |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** integración guiada de la SPA con Keycloak y control de acceso por rol (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar la SPA segura y lista para sustentar el producto de la Unidad II.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una pieza, su configuración y una prueba con un usuario de laboratorio. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado. Usa una ventana privada del navegador para cambiar de usuario sin mezclar sesiones.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Configurar el ambiente con los datos de Keycloak.
- **3.3** Generar PKCE y leer el token.
- **3.4** Construir el servicio de sesión.
- **3.5** Recibir el retorno de Keycloak.
- **3.6** Enviar y renovar el token en cada petición.
- **3.7** Proteger las rutas con guards.
- **3.8** Mostrar el menú y las acciones según el rol.
- **3.9** Probar la matriz de accesos.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S10, no desde su propio avance individual.

```powershell
git clone --branch s10-seguridad-backend https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

En la consola de Keycloak, revisa el cliente `bomerp-frontend` de S10: *Standard flow* activo, *Valid redirect URIs* `http://localhost:4200/*`, *Web origins* `http://localhost:4200` y PKCE en `S256`.

**Producto del paso:** la SPA abre, pero las listas muestran errores: el backend responde `401` porque todavía no se envía token.

### 3.2 Configurar el ambiente con los datos de Keycloak

**`src/environments/environment.ts`** (reemplaza)

```typescript
export const environment = {
  apiUrl: 'http://localhost:8080/api/v1',
  keycloak: {
    issuer: 'http://localhost:38080/realms/bomerp',
    clientId: 'bomerp-frontend',
    redirectUri: 'http://localhost:4200/auth/callback',
    postLogoutRedirectUri: 'http://localhost:4200/',
  },
};
```

**Producto del paso:** la aplicación sigue compilando.

### 3.3 Generar PKCE y leer el token

**`src/app/core/auth/pkce.ts`** (nuevo)

```typescript
function base64Url(bytes: Uint8Array): string {
  let binario = '';
  bytes.forEach((byte) => (binario += String.fromCharCode(byte)));
  return btoa(binario).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
}

export function generarCodeVerifier(): string {
  return base64Url(crypto.getRandomValues(new Uint8Array(32)));
}

export async function generarCodeChallenge(verifier: string): Promise<string> {
  const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(verifier));
  return base64Url(new Uint8Array(hash));
}

export function generarState(): string {
  return base64Url(crypto.getRandomValues(new Uint8Array(16)));
}
```

`crypto.getRandomValues` genera bytes aleatorios seguros; `crypto.subtle.digest` calcula el SHA-256. Ambos son del navegador: no hace falta ninguna librería.

**`src/app/core/auth/jwt.ts`** (nuevo)

```typescript
export interface JwtPayload {
  sub: string;
  exp: number;
  name?: string;
  preferred_username?: string;
  realm_access?: { roles: string[] };
}

export function leerJwt(token: string): JwtPayload | null {
  const partes = token.split('.');
  if (partes.length !== 3) {
    return null;
  }
  try {
    const base64 = partes[1].replace(/-/g, '+').replace(/_/g, '/');
    const bytes = Uint8Array.from(atob(base64), (c) => c.charCodeAt(0));
    return JSON.parse(new TextDecoder().decode(bytes)) as JwtPayload;
  } catch {
    return null;
  }
}
```

`leerJwt` solo **lee** el contenido del token para mostrar el nombre y decidir qué mostrar en pantalla. No verifica la firma: eso lo hace el backend en cada petición.

**Producto del paso:** los dos archivos compilan.

### 3.4 Construir el servicio de sesión

**`src/app/core/auth/auth-service.ts`** (nuevo)

```typescript
import { Injectable, computed, signal } from '@angular/core';
import { environment } from '../../../environments/environment';
import { leerJwt } from './jwt';
import { generarCodeChallenge, generarCodeVerifier, generarState } from './pkce';

interface Sesion {
  accessToken: string;
  refreshToken: string;
  idToken: string;
  expiraEn: number;
}

interface RespuestaToken {
  access_token: string;
  refresh_token: string;
  id_token: string;
  expires_in: number;
}

const CLAVE_SESION = 'bomerp_sesion';
const CLAVE_VERIFIER = 'bomerp_pkce_verifier';
const CLAVE_STATE = 'bomerp_pkce_state';
const CLAVE_DESTINO = 'bomerp_destino';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly sesion = signal<Sesion | null>(this.restaurar());
  private readonly urlToken = `${environment.keycloak.issuer}/protocol/openid-connect/token`;

  readonly autenticado = computed(() => this.sesion() !== null);

  readonly roles = computed<string[]>(() => {
    const token = this.sesion()?.accessToken;
    return token ? (leerJwt(token)?.realm_access?.roles ?? []) : [];
  });

  readonly usuario = computed(() => {
    const token = this.sesion()?.accessToken;
    const datos = token ? leerJwt(token) : null;
    return datos ? (datos.name ?? datos.preferred_username ?? 'Usuario') : null;
  });

  tieneRol(...permitidos: string[]): boolean {
    return permitidos.some((rol) => this.roles().includes(rol));
  }

  accessToken(): string | null {
    return this.sesion()?.accessToken ?? null;
  }

  async iniciarLogin(destino = '/'): Promise<void> {
    const verifier = generarCodeVerifier();
    const state = generarState();
    sessionStorage.setItem(CLAVE_VERIFIER, verifier);
    sessionStorage.setItem(CLAVE_STATE, state);
    sessionStorage.setItem(CLAVE_DESTINO, destino);
    const parametros = new URLSearchParams({
      client_id: environment.keycloak.clientId,
      response_type: 'code',
      redirect_uri: environment.keycloak.redirectUri,
      scope: 'openid profile email',
      state,
      code_challenge: await generarCodeChallenge(verifier),
      code_challenge_method: 'S256',
    });
    location.href = `${environment.keycloak.issuer}/protocol/openid-connect/auth?${parametros}`;
  }

  async completarLogin(code: string, state: string): Promise<string> {
    const verifier = sessionStorage.getItem(CLAVE_VERIFIER);
    const stateEsperado = sessionStorage.getItem(CLAVE_STATE);
    sessionStorage.removeItem(CLAVE_VERIFIER);
    sessionStorage.removeItem(CLAVE_STATE);
    if (!verifier || state !== stateEsperado) {
      throw new Error('La respuesta de inicio de sesión no corresponde a esta pestaña.');
    }
    await this.pedirToken({
      grant_type: 'authorization_code',
      client_id: environment.keycloak.clientId,
      redirect_uri: environment.keycloak.redirectUri,
      code,
      code_verifier: verifier,
    });
    const destino = sessionStorage.getItem(CLAVE_DESTINO) ?? '/';
    sessionStorage.removeItem(CLAVE_DESTINO);
    return destino;
  }

  async refrescar(): Promise<boolean> {
    const refreshToken = this.sesion()?.refreshToken;
    if (!refreshToken) {
      return false;
    }
    try {
      await this.pedirToken({
        grant_type: 'refresh_token',
        client_id: environment.keycloak.clientId,
        refresh_token: refreshToken,
      });
      return true;
    } catch {
      this.limpiar();
      return false;
    }
  }

  cerrarSesion(): void {
    const idToken = this.sesion()?.idToken ?? '';
    this.limpiar();
    const parametros = new URLSearchParams({
      post_logout_redirect_uri: environment.keycloak.postLogoutRedirectUri,
      id_token_hint: idToken,
    });
    location.href = `${environment.keycloak.issuer}/protocol/openid-connect/logout?${parametros}`;
  }

  private async pedirToken(datos: Record<string, string>): Promise<void> {
    const respuesta = await fetch(this.urlToken, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams(datos),
    });
    if (!respuesta.ok) {
      throw new Error('Keycloak rechazó la solicitud de token.');
    }
    const token = (await respuesta.json()) as RespuestaToken;
    const sesion: Sesion = {
      accessToken: token.access_token,
      refreshToken: token.refresh_token,
      idToken: token.id_token,
      expiraEn: Date.now() + token.expires_in * 1000,
    };
    this.sesion.set(sesion);
    sessionStorage.setItem(CLAVE_SESION, JSON.stringify(sesion));
  }

  private limpiar(): void {
    this.sesion.set(null);
    sessionStorage.removeItem(CLAVE_SESION);
  }

  private restaurar(): Sesion | null {
    try {
      const guardada = sessionStorage.getItem(CLAVE_SESION);
      return guardada ? (JSON.parse(guardada) as Sesion) : null;
    } catch {
      return null;
    }
  }
}
```

**Tabla 4. Métodos de `AuthService`**

| Método | Qué hace |
|---|---|
| `iniciarLogin` | Guarda `code_verifier`, `state` y el destino, y redirige a Keycloak |
| `completarLogin` | Verifica el `state`, canjea el código por tokens y devuelve el destino |
| `refrescar` | Pide tokens nuevos con el refresh token; si falla, limpia la sesión |
| `cerrarSesion` | Limpia la sesión y cierra también la sesión de Keycloak |
| `autenticado`, `roles`, `usuario` | Signals derivados del token, para las pantallas |

**Producto del paso:** el servicio compila.

### 3.5 Recibir el retorno de Keycloak

**`src/app/core/auth/auth-callback.ts`** (nuevo)

```typescript
import { Component, OnInit, inject, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { AuthService } from './auth-service';

@Component({
  selector: 'app-auth-callback',
  template: `<p>{{ mensaje() }}</p>`,
})
export class AuthCallback implements OnInit {
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);
  private readonly auth = inject(AuthService);

  protected readonly mensaje = signal('Completando el inicio de sesión...');

  ngOnInit(): void {
    const parametros = this.route.snapshot.queryParamMap;
    const code = parametros.get('code');
    const state = parametros.get('state');
    if (!code || !state) {
      this.mensaje.set('No se pudo iniciar sesión.');
      return;
    }
    this.auth
      .completarLogin(code, state)
      .then((destino) => this.router.navigateByUrl(destino))
      .catch((error: Error) => this.mensaje.set(error.message));
  }
}
```

La ruta de retorno se declara en 3.7, junto con las demás.

**Producto del paso:** el componente compila.

### 3.6 Enviar y renovar el token en cada petición

**`src/app/core/interceptors/auth-interceptor.ts`** (nuevo)

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, from, switchMap, throwError } from 'rxjs';
import { environment } from '../../../environments/environment';
import { AuthService } from '../auth/auth-service';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith(environment.apiUrl)) {
    return next(req);
  }
  const auth = inject(AuthService);
  const conToken = () => {
    const token = auth.accessToken();
    return token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req;
  };

  return next(conToken()).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status !== 401) {
        return throwError(() => error);
      }
      return from(auth.refrescar()).pipe(
        switchMap((renovado) => {
          if (!renovado) {
            auth.iniciarLogin(location.pathname);
            return throwError(() => error);
          }
          return next(conToken());
        }),
      );
    }),
  );
};
```

**`src/app/app.config.ts`** (agrega)

Arriba, con los otros `import`:

```typescript
import { authInterceptor } from './core/interceptors/auth-interceptor';
```

Y registra el interceptor junto al de traza:

```typescript
    provideHttpClient(withInterceptors([traceIdInterceptor, authInterceptor])),
```

**Producto del paso:** la aplicación compila; las peticiones todavía no llevan token porque nadie ha iniciado sesión.

**Error frecuente:** el token aparece en peticiones a otros sitios (por ejemplo, un servicio externo). Falta la condición `req.url.startsWith(environment.apiUrl)`: el token solo debe viajar al backend propio.

### 3.7 Proteger las rutas con guards

**`src/app/core/guards/auth-guard.ts`** (nuevo)

```typescript
import { inject } from '@angular/core';
import { CanActivateFn } from '@angular/router';
import { AuthService } from '../auth/auth-service';

export const authGuard: CanActivateFn = async (_route, estado) => {
  const auth = inject(AuthService);
  if (auth.autenticado()) {
    return true;
  }
  await auth.iniciarLogin(estado.url);
  return false;
};
```

**`src/app/core/guards/rol-guard.ts`** (nuevo)

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from '../auth/auth-service';

export function rolGuard(...permitidos: string[]): CanActivateFn {
  return () => {
    const auth = inject(AuthService);
    return auth.tieneRol(...permitidos) ? true : inject(Router).parseUrl('/sin-permiso');
  };
}
```

**`src/app/core/sin-permiso/sin-permiso.ts`** (nuevo)

```typescript
import { Component } from '@angular/core';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-sin-permiso',
  imports: [RouterLink],
  template: `
    <h2>Sin permiso</h2>
    <p>Tu rol no permite abrir esta pantalla.</p>
    <a routerLink="/">Volver al inicio</a>
  `,
})
export class SinPermiso {}
```

**`src/app/app.routes.ts`** (reemplaza)

```typescript
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth-guard';
import { rolGuard } from './core/guards/rol-guard';

export const routes: Routes = [
  {
    path: 'auth/callback',
    loadComponent: () => import('./core/auth/auth-callback').then((m) => m.AuthCallback),
  },
  {
    path: '',
    loadComponent: () => import('./core/layout/layout').then((m) => m.Layout),
    children: [
      { path: '', loadComponent: () => import('./core/inicio/inicio').then((m) => m.Inicio) },
      {
        path: 'catalogo/categorias',
        canActivate: [authGuard],
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-list').then((m) => m.CategoriaList),
      },
      {
        path: 'catalogo/categorias/nueva',
        canActivate: [authGuard, rolGuard('ADMIN')],
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-form').then((m) => m.CategoriaForm),
      },
      {
        path: 'catalogo/categorias/:id/editar',
        canActivate: [authGuard, rolGuard('ADMIN')],
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-form').then((m) => m.CategoriaForm),
      },
      {
        path: 'catalogo/productos',
        canActivate: [authGuard],
        loadComponent: () =>
          import('./features/catalogo/producto/producto-list').then((m) => m.ProductoList),
      },
      {
        path: 'catalogo/productos/nuevo',
        canActivate: [authGuard, rolGuard('ADMIN')],
        loadComponent: () =>
          import('./features/catalogo/producto/producto-form').then((m) => m.ProductoForm),
      },
      {
        path: 'catalogo/productos/:id/editar',
        canActivate: [authGuard, rolGuard('ADMIN')],
        loadComponent: () =>
          import('./features/catalogo/producto/producto-form').then((m) => m.ProductoForm),
      },
      {
        path: 'ventas/nueva',
        canActivate: [authGuard, rolGuard('VENDEDOR', 'SUPERVISOR')],
        loadComponent: () => import('./features/ventas/venta/venta-form').then((m) => m.VentaForm),
      },
      {
        path: 'ventas',
        canActivate: [authGuard],
        loadComponent: () => import('./features/ventas/venta/venta-consulta').then((m) => m.VentaConsulta),
      },
      {
        path: 'sin-permiso',
        loadComponent: () => import('./core/sin-permiso/sin-permiso').then((m) => m.SinPermiso),
      },
    ],
  },
  { path: '**', redirectTo: '' },
];
```

Los roles de cada ruta son los de la Tabla 2 de S10: la SPA y el backend aplican la misma tabla de permisos.

**Prueba:** abre `http://localhost:4200/catalogo/productos` sin sesión.

**Producto del paso:** la SPA redirige a la pantalla de login de Keycloak; al entrar como `vendedor1`, vuelve a **Productos** y la lista carga.

**Error frecuente:** Keycloak muestra `Invalid parameter: redirect_uri`. El cliente no tiene `http://localhost:4200/*` en *Valid redirect URIs* o la SPA corre en otro puerto.

### 3.8 Mostrar el menú y las acciones según el rol

**`src/app/core/layout/layout.ts`** (reemplaza)

```typescript
import { Component, inject } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';
import { AuthService } from '../auth/auth-service';

@Component({
  selector: 'app-layout',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  templateUrl: './layout.html',
  styleUrl: './layout.css',
})
export class Layout {
  protected readonly auth = inject(AuthService);
}
```

**`src/app/core/layout/layout.html`** (reemplaza)

```html
<header class="encabezado">
  <a routerLink="/" class="marca">BomERP</a>
  <div class="sesion">
    @if (auth.autenticado()) {
      <span>{{ auth.usuario() }} ({{ auth.roles().join(', ') }})</span>
      <button type="button" (click)="auth.cerrarSesion()">Cerrar sesión</button>
    } @else {
      <button type="button" (click)="auth.iniciarLogin()">Iniciar sesión</button>
    }
  </div>
</header>

<div class="cuerpo">
  @if (auth.autenticado()) {
    <nav class="menu">
      <p class="grupo">Catálogo</p>
      <a routerLink="/catalogo/categorias" routerLinkActive="activo">Categorías</a>
      <a routerLink="/catalogo/productos" routerLinkActive="activo">Productos</a>
      <p class="grupo">Ventas</p>
      @if (auth.tieneRol('VENDEDOR', 'SUPERVISOR')) {
        <a routerLink="/ventas/nueva" routerLinkActive="activo">Nueva venta</a>
      }
      <a routerLink="/ventas" routerLinkActive="activo" [routerLinkActiveOptions]="{ exact: true }">Consultar ventas</a>
    </nav>
  }

  <main class="contenido">
    <router-outlet />
  </main>
</div>
```

**`src/app/core/layout/layout.css`** (agrega)

Reemplaza la regla `.encabezado` y agrega `.sesion`:

```css
.encabezado {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #1f3a5f;
  color: #fff;
  padding: 0.75rem 1.5rem;
}

.sesion {
  display: flex;
  gap: 0.75rem;
  align-items: center;
}
```

**`src/app/core/http/mensaje-error.ts`** (agrega)

Después de la condición del estado `0`:

```typescript
  if (err.status === 403) {
    return 'Tu rol no permite realizar esta acción.';
  }
```

En las pantallas, oculta las acciones que el rol no puede hacer. En `categoria-list.ts` y `producto-list.ts`:

**`src/app/features/catalogo/categoria/categoria-list.ts`** (agrega)

Arriba, con los otros `import`:

```typescript
import { AuthService } from '../../../core/auth/auth-service';
```

Como primer campo de la clase:

```typescript
  protected readonly auth = inject(AuthService);
```

**`src/app/features/catalogo/categoria/categoria-list.html`** (agrega)

Envuelve el enlace **Nueva categoría** y las acciones de cada fila con la condición de rol:

```html
@if (auth.tieneRol('ADMIN')) {
  <a routerLink="/catalogo/categorias/nueva" class="boton">Nueva categoría</a>
}
```

```html
            @if (auth.tieneRol('ADMIN')) {
              <a [routerLink]="['/catalogo/categorias', categoria.id, 'editar']">Editar</a>
              <button type="button" (click)="eliminar(categoria)">Eliminar</button>
            }
```

Repite lo mismo en `producto-list.ts` y `producto-list.html` con el enlace **Nuevo producto** y sus acciones.

**`src/app/features/ventas/venta/venta-consulta.ts`** (agrega)

Arriba, con los otros `import`:

```typescript
import { AuthService } from '../../../core/auth/auth-service';
```

Como primer campo de la clase:

```typescript
  protected readonly auth = inject(AuthService);
```

Y pide el resumen solo si el rol puede verlo:

```typescript
    if (filtro.desde && filtro.hasta && this.auth.tieneRol('SUPERVISOR', 'ADMIN')) {
```

**`src/app/features/ventas/venta/venta-consulta.html`** (agrega)

Envuelve la sección **Resumen por estado** (el `<h3>` y su tabla) en `@if (auth.tieneRol('SUPERVISOR', 'ADMIN')) { ... }` y condiciona el botón **Anular**:

```html
          @if (venta.estado === 'REGISTRADA' && auth.tieneRol('SUPERVISOR', 'ADMIN')) {
```

**Producto del paso:** con `vendedor1`, el menú no muestra acciones de administración, la consulta no muestra el resumen ni **Anular**, y el encabezado muestra su nombre y su rol.

### 3.9 Probar la matriz de accesos

**Tabla 5. Matriz de accesos**

| Prueba | `vendedor1` | `supervisor1` | `admin1` |
|---|---|---|---|
| Ver **Nueva venta** en el menú | Sí | Sí | No |
| Registrar una venta | Sí | Sí | — |
| Ver **Anular** y el resumen por estado | No | Sí | Sí |
| Ver **Nuevo producto**, **Editar**, **Eliminar** | No | No | Sí |
| Escribir `/catalogo/productos/nuevo` en la barra | **Sin permiso** | **Sin permiso** | Formulario |

**Prueba 401:** en **Realm settings** → **Tokens**, baja *Access Token Lifespan* a 1 minuto, espera dos minutos y recarga una lista. En la pestaña **Red** verás un `401`, una petición a `/token` y la petición original repetida con éxito. Vuelve el valor a 5 minutos.

**Prueba de cierre:** pulsa **Cerrar sesión** y luego vuelve atrás con el navegador.

**Producto del paso:** la tabla completada con capturas, el `401` renovado sin que la persona lo note y, después de cerrar sesión, ninguna pantalla protegida se abre sin volver a iniciar sesión.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Muestra un aviso un minuto antes de que venza la sesión, usando `expiraEn`.
2. Crea una directiva `*siRol="'ADMIN'"` que reemplace los `@if` de roles.
3. Haz que, si varias peticiones reciben `401` a la vez, el token se renueve una sola vez.

### 3.10 Documentar y subir el avance

Agrega al `README.md` del frontend la Tabla 5 y los usuarios de laboratorio de S10.

```powershell
ng build
git add .
git commit -m "S11: SPA con login PKCE, guards, interceptor y menu por rol"
git tag s11
git push origin main --tags
```

**Producto del paso:** `ng build` sin errores y el repositorio con la etiqueta `s11`.

**Evidencia de aprendizaje:** inicio y cierre de sesión con Keycloak, token en cada petición, renovación ante un `401`, rutas protegidas por guard, pantalla **Sin permiso** y la matriz de accesos de los tres roles.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Integra la SPA de **tu proyecto** con tu servidor de identidad.

1. Implementa el inicio y cierre de sesión con Authorization Code y PKCE.
2. Guarda la sesión con su expiración y renueva el token ante un `401`.
3. Protege las rutas con guards de sesión y de rol, y agrega una pantalla de falta de permiso.
4. Muestra el menú y los botones según el rol, aplicando la misma tabla de permisos del backend.
5. Prueba la matriz de accesos de todos tus roles.

### 4.2 Propósito

Demostrar que puedes asegurar la navegación y las acciones de tu SPA según los permisos de cada persona, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S11_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado con la pestaña **Red** del navegador.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué ocultar un botón no es seguridad? ¿Qué protege PKCE que no protegía el envío de usuario y contraseña desde la SPA?
```

**Anexo: Feedback de la sesión** (última hoja del PDF)

1. ¿Cuál es el aprendizaje más importante que te llevas de la clase de hoy?
2. ¿Qué punto de la clase te resultó más confuso o te dejó con dudas?
3. ¿Tienes alguna pregunta que te gustaría que sea respondida la siguiente clase?
4. Sobre tu nivel de comprensión: ¡Entendido! / Más o menos / Necesito ayuda.
5. ¿Cómo puedo ayudarte a comprender mejor el tema?
6. ¿Cómo te autoevaluarías? Muy comprometido/a / Comprometido/a / Poco comprometido/a.
7. Mi satisfacción con la clase fue... (del 1 al 10).

### 4.4 Criterios mínimos de aceptación

- El archivo respeta el nombre solicitado.
- La SPA del proyecto inicia y cierra sesión con Authorization Code y PKCE, sin recibir contraseñas.
- La sesión tiene expiración y el token se renueva ante un `401`.
- Las rutas están protegidas por guards de sesión y de rol.
- El menú y los botones siguen la misma tabla de permisos que el backend.
- La matriz de accesos de todos los roles está probada.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué es el `code_verifier` y por qué nunca viaja al iniciar el login?
2. ¿Por qué se eligió `sessionStorage` y no `localStorage`?
3. ¿Qué hace el interceptor cuando recibe un `401`?
4. ¿Por qué el token no se envía a cualquier URL?
5. ¿Qué pasa si alguien muestra el botón oculto y lo pulsa?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Login y sesión* | 25 | Authorization Code con PKCE y `state`, inicio y cierre de sesión completos. | Login funcional sin cierre en el servidor de identidad. | Login con usuario y contraseña desde la SPA. | Sin login. | |
| 2. Almacenamiento y expiración del token* | 25 | Almacenamiento justificado, expiración controlada y renovación ante `401`. | Almacenamiento correcto sin renovación. | Token sin expiración controlada. | Sin manejo del token. | |
| 3. Guards, interceptores y rutas protegidas* | 25 | Guards de sesión y rol, interceptor limitado al backend y pantalla sin permiso. | Guards e interceptor con un caso sin cubrir. | Solo guard de sesión. | Rutas abiertas. | |
| 4. Menú por permisos y manejo de 401/403* | 25 | Menú y botones por rol, mensajes de `403` y matriz de accesos probada. | Menú por rol con matriz parcial. | Solo menú, sin botones ni mensajes. | Todo visible para todos. | |

\* Agregado manual (el criterio no es cita literal del sílabo).

Nota final = suma de (`Peso` / 100 × `Puntos del nivel obtenido`) = ____ / 20.

Para usar la rúbrica con IA, solicita:

```text
Evalúa el PDF usando la rúbrica de la sesión (A=20, B=15, C=10, D=5).
Justifica cada nivel, verifica reloj y usuario visibles y coherencia con los commits.
Calcula la nota: suma de (Peso/100 × Puntos). Indica 2 fortalezas y 2 recomendaciones.
```

## 5. Cierre

Tiempo: 5 min.

**Resumen breve:** la SPA inicia sesión sin ver contraseñas, cuida el token y lo renueva, protege sus rutas y muestra a cada persona solo lo que su rol permite, mientras el backend sigue siendo quien decide.

**Dinámica participativa:** en parejas, uno intenta abrir una pantalla prohibida para su rol y el otro explica qué capa lo detuvo.

**Metacognición:** ¿qué parte del flujo de login te costó más entender y qué te ayudó a verla?

**Proyección:** en S12 presentarás y sustentarás la SPA segura integrada al backend.

## Bibliografía

- Internet Engineering Task Force. (2015). *RFC 7636: Proof Key for Code Exchange by OAuth Public Clients*. https://www.rfc-editor.org/rfc/rfc7636
- Internet Engineering Task Force. (2025). *RFC 9700: Best Current Practice for OAuth 2.0 Security*. https://www.rfc-editor.org/rfc/rfc9700
- Angular. (s. f.). *Angular documentation: Route guards and HTTP interceptors*. https://angular.dev/
- Keycloak. (s. f.). *Securing applications and services guide*. https://www.keycloak.org/docs/latest/securing_apps/
