# S7 - Creación y arquitectura de la SPA

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un backend sin pantallas solo lo pueden usar quienes saben escribir peticiones HTTP. Para que lo use el administrador o el vendedor hace falta una aplicación en el navegador, ordenada, con un menú claro y que muestre los errores en palabras que se entiendan. En esta sesión creas esa aplicación, su estructura y su navegación, y completas en ella el primer CRUD conectado al backend.

### 1.2 Índice

1. Proyecto frontend.
2. Layout, menú, sidebar y encabezado.
3. Módulos y componentes.
4. Rutas y navegación.
5. Servicios HTTP y CRUD de una tabla independiente.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Crear y conectar** una SPA con layout, navegación por rutas, servicios HTTP y el CRUD completo de una tabla independiente que consume el backend REST.

### 1.4 Producto de sesión

Proyecto `bomerp-frontend` en Angular 22 con layout de encabezado y menú lateral, rutas con carga diferida, interceptor que envía `X-Trace-ID`, `CategoriaService` y las pantallas de lista y formulario de categorías, que crean, editan y eliminan mostrando los mensajes de error del backend.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Instalar Node.js LTS. Tener el backend de U1 con CORS funcionando. Leer el caso de 1.6. | Guía de S5 y esta guía. |
| Clase presencial | La SPA se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.13 de esta guía. |
| Evaluación formativa | Revisión del CRUD de categorías funcionando desde el navegador, incluido un error del backend mostrado en pantalla. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la pantalla que decía "error 409"

Un equipo terminó su primera pantalla y la mostró a la administradora de la tienda. Al intentar borrar una categoría apareció el mensaje "Http failure response: 409 Conflict". Ella no supo si había roto algo, volvió a intentarlo tres veces y llamó a soporte. El backend ya enviaba el motivo exacto: la categoría tenía productos. La pantalla simplemente no lo mostraba.

**Activación de conocimientos previos**

En LP1 construiste pantallas que recargaban la página completa en cada acción: ¿qué cambia cuando la página se arma en el navegador y solo pide datos al servidor?

**Comprensión**

¿Qué debió mostrar la pantalla en lugar del código 409, y de dónde podía sacarlo?

### 1.7 Ubicación en el curso

- Unidad: U2 - Frontend SPA empresarial seguro.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.
- Avance del producto en esta sesión: SPA con layout, navegación y el CRUD de categorías.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: SPA y CRUD independiente"] --> B["S8: CRUD dependiente"] --> C["S9: Cabecera–detalle y reportes"] --> D["S10: Seguridad backend"] --> E["S11: Seguridad frontend"] --> F["S12: Evaluación U2"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. La SPA y el backend**

```mermaid
flowchart TB
    U["Navegador: localhost:4200"] --> R["Router: elige el componente según la URL"]
    R --> L["Layout: encabezado y menú"]
    L --> LIST["CategoriaList"]
    L --> FORM["CategoriaForm"]
    LIST --> S["CategoriaService"]
    FORM --> S
    S -->|"HttpClient + interceptor X-Trace-ID"| API["bomerp-backend: localhost:8080/api/v1/categorias"]
    API -. "error con message" .-> ME["mensajeDeError: texto para el usuario"]
```

Lectura del diagrama: el navegador carga la aplicación una sola vez. El router muestra, dentro del layout, el componente que corresponde a la URL. Los componentes no hablan con el backend: lo hace el servicio, a través de `HttpClient`, y un interceptor agrega a cada petición el identificador de traza. Cuando el backend responde un error, una función lo convierte en un mensaje para la persona.

### 2.2 Proyecto frontend

Una **SPA** (Single Page Application) es una aplicación que el navegador carga una vez y que, al navegar, cambia de pantalla sin recargar la página: solo pide datos al backend en JSON. Angular es un framework para construirla en TypeScript. Su CLI (Command Line Interface) crea el proyecto, genera piezas y ejecuta un servidor de desarrollo con recarga automática.

### 2.3 Layout, menú, sidebar y encabezado

El **layout** es el marco común de todas las pantallas: un **encabezado** con la marca, un **menú lateral** (sidebar) con las opciones, y un área de contenido donde el router coloca la pantalla de la ruta activa (`<router-outlet>`).

### 2.4 Módulos y componentes

Un **componente** une una clase TypeScript con su plantilla HTML y su estilo. Desde Angular 17, los componentes son **independientes** (standalone): cada uno declara en `imports` lo que usa, sin módulos `NgModule`. La organización por módulos de negocio se hace con **carpetas**, igual que en el backend:

**Tabla 2. Estructura de carpetas de la SPA**

| Carpeta | Contiene | Ejemplo |
|---|---|---|
| `core/` | Lo que usa toda la aplicación, una sola vez | Layout, inicio, interceptor, manejo de errores |
| `features/<modulo>/<recurso>/` | Las pantallas, el servicio y el modelo de un recurso | `features/catalogo/categoria/` |
| `environments/` | La configuración por ambiente | URL del backend |

El estado de cada pantalla se guarda en **signals**: valores que, al cambiar, actualizan solo la parte de la plantilla que los usa.

### 2.5 Rutas y navegación

Las **rutas** asocian una URL con un componente. Con `loadComponent`, el código de cada pantalla se descarga solo cuando se visita (**carga diferida**): la aplicación inicial pesa menos. `routerLink` navega sin recargar y `routerLinkActive` marca la opción activa del menú.

### 2.6 Servicios HTTP y CRUD de una tabla independiente

Un **servicio** concentra la comunicación con un recurso del backend: un método por operación, cada uno devuelve un `Observable` con la respuesta. Una **tabla independiente** es la que no depende de otra para existir, como `Categoria`; es el primer CRUD porque no necesita listas de datos relacionados. Un **interceptor** modifica todas las peticiones en un solo lugar, sin repetir código en cada servicio.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de la SPA `bomerp-frontend` con el CRUD de categorías (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener la estructura y el patrón de pantalla que se repetirán en cada recurso de la aplicación.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba en el navegador. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado. Deja el backend y la SPA corriendo en dos terminales distintas.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Instalar Node.js y la CLI de Angular.
- **3.3** Crear el proyecto.
- **3.4** Recorrer la estructura generada.
- **3.5** Crear el layout.
- **3.6** Configurar las rutas y la página de inicio.
- **3.7** Configurar el ambiente y la traza de peticiones.
- **3.8** Crear el modelo y el servicio de categorías.
- **3.9** Listar categorías.
- **3.10** Crear y editar categorías.
- **3.11** Eliminar y mostrar el error del backend.
- **3.12** Aplicar los estilos comunes.
- **3.13** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S5, no desde su propio avance individual. S6 fue evaluación, sin código nuevo.

```powershell
git clone --branch s05-consultas-reportes https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Levanta Oracle y el backend de U1. Comprueba que CORS acepta el origen de la SPA (S5):

```powershell
curl.exe -i -X OPTIONS http://localhost:8080/api/v1/categorias -H "Origin: http://localhost:4200" -H "Access-Control-Request-Method: DELETE"
```

**Producto del paso:** `200` con `Access-Control-Allow-Origin: http://localhost:4200`.

### 3.2 Instalar Node.js y la CLI de Angular

```powershell
winget install -e --id OpenJS.NodeJS.LTS
```

En macOS: `brew install node`. Cierra y abre la terminal, y verifica:

```powershell
node --version
npm --version
npm install -g @angular/cli@22
ng version
```

**Producto del paso:** Node.js en una versión LTS y `Angular CLI: 22.x.x`.

**Error frecuente:** `ng : File ...\ng.ps1 cannot be loaded because running scripts is disabled on this system`. PowerShell bloquea los scripts. Ejecuta una vez `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y vuelve a intentar.

### 3.3 Crear el proyecto

En la carpeta `lp2/` de tu repositorio, junto a `bomerp-backend`:

```powershell
cd lp2
ng new bomerp-frontend --routing --style=css --ssr=false
cd bomerp-frontend
ng serve
```

Si la CLI hace otras preguntas, acepta la opción por defecto. Abre `http://localhost:4200`.

**Producto del paso:** la página de bienvenida de Angular en el navegador.

### 3.4 Recorrer la estructura generada

**Tabla 3. Archivos principales del proyecto**

| Archivo | Para qué sirve | ¿Se toca hoy? |
|---|---|---|
| `package.json` | Dependencias y comandos | No |
| `angular.json` | Configuración de compilación | No |
| `src/main.ts` | Arranca la aplicación con `app.config.ts` | No |
| `src/app/app.config.ts` | Proveedores globales: router, HTTP | Sí |
| `src/app/app.routes.ts` | Rutas | Sí |
| `src/app/app.html` | Plantilla raíz | Sí |
| `src/styles.css` | Estilos de toda la aplicación | Sí |
| `public/` | Archivos que se copian tal cual al sitio | No |

**Producto del paso:** ubicas cada archivo de la tabla en el proyecto.

### 3.5 Crear el layout

**Necesidad:** un marco común con encabezado y menú para todas las pantallas.

```powershell
ng generate component core/layout
```

**`src/app/core/layout/layout.ts`** (reemplaza)

```typescript
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-layout',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  templateUrl: './layout.html',
  styleUrl: './layout.css',
})
export class Layout {}
```

**`src/app/core/layout/layout.html`** (reemplaza)

```html
<header class="encabezado">
  <a routerLink="/" class="marca">BomERP</a>
</header>

<div class="cuerpo">
  <nav class="menu">
    <p class="grupo">Catálogo</p>
    <a routerLink="/catalogo/categorias" routerLinkActive="activo">Categorías</a>
  </nav>

  <main class="contenido">
    <router-outlet />
  </main>
</div>
```

**`src/app/core/layout/layout.css`** (reemplaza)

```css
.encabezado {
  background: #1f3a5f;
  color: #fff;
  padding: 0.75rem 1.5rem;
}

.marca {
  color: #fff;
  font-size: 1.25rem;
  font-weight: 600;
  text-decoration: none;
}

.cuerpo {
  display: flex;
  min-height: calc(100vh - 3rem);
}

.menu {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  width: 14rem;
  padding: 1rem;
  background: #f2f4f7;
}

.menu a {
  padding: 0.4rem 0.6rem;
  border-radius: 4px;
  color: #1f3a5f;
  text-decoration: none;
}

.menu a.activo {
  background: #1f3a5f;
  color: #fff;
}

.grupo {
  margin: 0.75rem 0 0.25rem;
  font-size: 0.75rem;
  text-transform: uppercase;
  color: #667085;
}

.contenido {
  flex: 1;
  padding: 1.5rem;
}
```

**Producto del paso:** los tres archivos del layout. Todavía no se ve: falta la ruta.

### 3.6 Configurar las rutas y la página de inicio

```powershell
ng generate component core/inicio
```

**`src/app/core/inicio/inicio.ts`** (reemplaza)

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-inicio',
  templateUrl: './inicio.html',
})
export class Inicio {}
```

**`src/app/core/inicio/inicio.html`** (reemplaza)

```html
<h2>Bienvenido a BomERP</h2>
<p>Elige una opción del menú para empezar.</p>
```

Elimina `inicio.css` y `layout.spec.ts`/`inicio.spec.ts` si no los vas a usar. Reemplaza la plantilla raíz, que solo debe mostrar la ruta activa:

**`src/app/app.html`** (reemplaza)

```html
<router-outlet />
```

**`src/app/app.routes.ts`** (reemplaza)

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadComponent: () => import('./core/layout/layout').then((m) => m.Layout),
    children: [
      { path: '', loadComponent: () => import('./core/inicio/inicio').then((m) => m.Inicio) },
      {
        path: 'catalogo/categorias',
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-list').then((m) => m.CategoriaList),
      },
      {
        path: 'catalogo/categorias/nueva',
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-form').then((m) => m.CategoriaForm),
      },
      {
        path: 'catalogo/categorias/:id/editar',
        loadComponent: () =>
          import('./features/catalogo/categoria/categoria-form').then((m) => m.CategoriaForm),
      },
    ],
  },
  { path: '**', redirectTo: '' },
];
```

Las rutas de categorías apuntan a componentes que se crean en 3.9 y 3.10: hasta entonces `ng serve` mostrará un error de compilación en esas líneas. Puedes comentarlas por ahora.

**Producto del paso:** `http://localhost:4200` muestra el encabezado, el menú y el mensaje de bienvenida.

**Error frecuente:** la pantalla queda en blanco y la consola del navegador dice `NG04002: Cannot match any routes`. La ruta escrita no coincide con ninguna de `app.routes.ts`; revisa mayúsculas y barras.

### 3.7 Configurar el ambiente y la traza de peticiones

**Necesidad:** que la URL del backend no quede escrita en cada servicio, y que cada petición lleve un identificador de traza que el backend registre en su log (S2).

**`src/environments/environment.ts`** (nuevo)

```typescript
export const environment = {
  apiUrl: 'http://localhost:8080/api/v1',
};
```

**`src/app/core/interceptors/trace-id-interceptor.ts`** (nuevo)

```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const traceIdInterceptor: HttpInterceptorFn = (req, next) => {
  const conTraza = req.clone({ setHeaders: { 'X-Trace-ID': crypto.randomUUID() } });
  return next(conTraza);
};
```

**`src/app/app.config.ts`** (reemplaza)

```typescript
import {
  ApplicationConfig,
  provideBrowserGlobalErrorListeners,
  provideZonelessChangeDetection,
} from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';
import { traceIdInterceptor } from './core/interceptors/trace-id-interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZonelessChangeDetection(),
    provideRouter(routes),
    provideHttpClient(withInterceptors([traceIdInterceptor])),
  ],
};
```

Un mismo lugar convierte los errores del backend en un texto para la persona:

**`src/app/core/http/mensaje-error.ts`** (nuevo)

```typescript
import { HttpErrorResponse } from '@angular/common/http';

export function mensajeDeError(err: HttpErrorResponse, porDefecto: string): string {
  if (err.status === 0) {
    return 'No hay conexión con el servidor.';
  }
  const cuerpo = err.error;
  if (cuerpo?.errores) {
    return Object.values(cuerpo.errores).join(' ');
  }
  return cuerpo?.message ?? porDefecto;
}
```

Usa el formato uniforme que el backend construyó en U1: `errores` por campo para un `400` de validación, `message` para los demás. El estado `0` significa que la petición ni siquiera llegó: el backend está apagado o CORS la bloqueó.

**Producto del paso:** la aplicación sigue compilando.

### 3.8 Crear el modelo y el servicio de categorías

**`src/app/features/catalogo/categoria/categoria.model.ts`** (nuevo)

```typescript
export interface Categoria {
  id: number;
  nombre: string;
  descripcion: string | null;
}

export interface CategoriaRequest {
  nombre: string;
  descripcion: string;
}
```

Igual que en el backend, lo que se envía (`CategoriaRequest`) y lo que se recibe (`Categoria`) son contratos distintos.

**`src/app/features/catalogo/categoria/categoria-service.ts`** (nuevo)

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../../environments/environment';
import { Categoria, CategoriaRequest } from './categoria.model';

@Injectable({ providedIn: 'root' })
export class CategoriaService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/categorias`;

  listar(): Observable<Categoria[]> {
    return this.http.get<Categoria[]>(this.url);
  }

  obtener(id: number): Observable<Categoria> {
    return this.http.get<Categoria>(`${this.url}/${id}`);
  }

  crear(categoria: CategoriaRequest): Observable<Categoria> {
    return this.http.post<Categoria>(this.url, categoria);
  }

  actualizar(id: number, categoria: CategoriaRequest): Observable<Categoria> {
    return this.http.put<Categoria>(`${this.url}/${id}`, categoria);
  }

  eliminar(id: number): Observable<void> {
    return this.http.delete<void>(`${this.url}/${id}`);
  }
}
```

Cada método corresponde a una fila del contrato del backend (S2 y S3).

**Producto del paso:** los dos archivos compilan.

### 3.9 Listar categorías

```powershell
ng generate component features/catalogo/categoria/categoria-list --flat --skip-tests --style=none
```

**`src/app/features/catalogo/categoria/categoria-list.ts`** (reemplaza)

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, inject, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { Categoria } from './categoria.model';
import { CategoriaService } from './categoria-service';

@Component({
  selector: 'app-categoria-list',
  imports: [RouterLink],
  templateUrl: './categoria-list.html',
})
export class CategoriaList implements OnInit {
  private readonly categoriaService = inject(CategoriaService);

  protected readonly categorias = signal<Categoria[]>([]);
  protected readonly cargando = signal(false);
  protected readonly error = signal<string | null>(null);

  ngOnInit(): void {
    this.cargar();
  }

  protected cargar(): void {
    this.cargando.set(true);
    this.error.set(null);
    this.categoriaService.listar().subscribe({
      next: (datos) => {
        this.categorias.set(datos);
        this.cargando.set(false);
      },
      error: (err: HttpErrorResponse) => {
        this.error.set(mensajeDeError(err, 'No se pudo cargar las categorías.'));
        this.cargando.set(false);
      },
    });
  }

  protected eliminar(categoria: Categoria): void {
    if (!confirm(`¿Eliminar la categoría "${categoria.nombre}"?`)) {
      return;
    }
    this.categoriaService.eliminar(categoria.id).subscribe({
      next: () => this.cargar(),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo eliminar.')),
    });
  }
}
```

`eliminar` queda escrito desde ahora; se prueba en 3.11.

**`src/app/features/catalogo/categoria/categoria-list.html`** (reemplaza)

```html
<h2>Categorías</h2>

<a routerLink="/catalogo/categorias/nueva" class="boton">Nueva categoría</a>

@if (error()) {
  <p class="error">{{ error() }}</p>
}

@if (cargando()) {
  <p>Cargando...</p>
} @else {
  <table>
    <thead>
      <tr>
        <th>Nombre</th>
        <th>Descripción</th>
        <th></th>
      </tr>
    </thead>
    <tbody>
      @for (categoria of categorias(); track categoria.id) {
        <tr>
          <td>{{ categoria.nombre }}</td>
          <td>{{ categoria.descripcion }}</td>
          <td class="acciones">
            <a [routerLink]="['/catalogo/categorias', categoria.id, 'editar']">Editar</a>
            <button type="button" (click)="eliminar(categoria)">Eliminar</button>
          </td>
        </tr>
      } @empty {
        <tr>
          <td colspan="3">No hay categorías registradas.</td>
        </tr>
      }
    </tbody>
  </table>
}
```

**Prueba:** entra a **Categorías** desde el menú. Abre las herramientas del navegador (`F12`), pestaña **Red**, y revisa la petición a `/api/v1/categorias`.

**Producto del paso:** la tabla con las categorías de Oracle y, en la petición, la cabecera `X-Trace-ID`. Busca ese valor en `logs/bomerp.log` del backend.

**Error frecuente:** la consola muestra `blocked by CORS policy`. El backend no tiene configurado el origen `http://localhost:4200` (S5) o no está corriendo.

### 3.10 Crear y editar categorías

**Necesidad:** un solo formulario que sirva para registrar y para editar.

```powershell
ng generate component features/catalogo/categoria/categoria-form --flat --skip-tests --style=none
```

**`src/app/features/catalogo/categoria/categoria-form.ts`** (reemplaza)

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { ActivatedRoute, Router, RouterLink } from '@angular/router';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { CategoriaService } from './categoria-service';

@Component({
  selector: 'app-categoria-form',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './categoria-form.html',
})
export class CategoriaForm implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly categoriaService = inject(CategoriaService);
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);

  protected readonly id = signal<number | null>(null);
  protected readonly guardando = signal(false);
  protected readonly error = signal<string | null>(null);

  protected readonly form = this.fb.nonNullable.group({
    nombre: ['', [Validators.required, Validators.maxLength(80)]],
    descripcion: ['', [Validators.maxLength(200)]],
  });

  ngOnInit(): void {
    const id = this.route.snapshot.paramMap.get('id');
    if (id) {
      this.id.set(Number(id));
      this.categoriaService.obtener(Number(id)).subscribe({
        next: (categoria) =>
          this.form.setValue({ nombre: categoria.nombre, descripcion: categoria.descripcion ?? '' }),
        error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar la categoría.')),
      });
    }
  }

  protected guardar(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    this.guardando.set(true);
    this.error.set(null);
    const datos = this.form.getRawValue();
    const id = this.id();
    const peticion = id ? this.categoriaService.actualizar(id, datos) : this.categoriaService.crear(datos);
    peticion.subscribe({
      next: () => this.router.navigate(['/catalogo/categorias']),
      error: (err: HttpErrorResponse) => {
        this.error.set(mensajeDeError(err, 'No se pudo guardar la categoría.'));
        this.guardando.set(false);
      },
    });
  }

  protected invalido(campo: 'nombre' | 'descripcion'): boolean {
    const control = this.form.controls[campo];
    return control.invalid && control.touched;
  }
}
```

Las reglas del formulario repiten las del backend (`@NotBlank`, `@Size`): avisan a la persona al instante. El backend sigue validando, porque cualquiera puede enviar una petición sin pasar por esta pantalla.

**`src/app/features/catalogo/categoria/categoria-form.html`** (reemplaza)

```html
<h2>{{ id() ? 'Editar categoría' : 'Nueva categoría' }}</h2>

<form [formGroup]="form" (ngSubmit)="guardar()">
  <label>
    Nombre
    <input type="text" formControlName="nombre" />
  </label>
  @if (invalido('nombre')) {
    <p class="error">El nombre es obligatorio y admite como máximo 80 caracteres.</p>
  }

  <label>
    Descripción
    <textarea formControlName="descripcion" rows="3"></textarea>
  </label>
  @if (invalido('descripcion')) {
    <p class="error">La descripción admite como máximo 200 caracteres.</p>
  }

  @if (error()) {
    <p class="error">{{ error() }}</p>
  }

  <div class="acciones">
    <button type="submit" [disabled]="guardando()">Guardar</button>
    <a routerLink="/catalogo/categorias">Cancelar</a>
  </div>
</form>
```

**Prueba:** registra la categoría `Audio`, edítala y luego intenta registrar otra con el nombre `audio`.

**Producto del paso:** la nueva categoría aparece en la lista; la edición se guarda; el nombre repetido muestra "Ya existe una categoria con el nombre: audio", el mensaje del `409` del backend (S3).

### 3.11 Eliminar y mostrar el error del backend

**Prueba:** elimina `Audio` (sin productos) y luego intenta eliminar `Perifericos`.

**Producto del paso:** `Audio` desaparece de la lista; `Perifericos` muestra "La categoria 1 tiene productos y no se puede eliminar" en lugar de un código de error.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega un campo de búsqueda que filtre la tabla por nombre sin volver a llamar al backend.
2. Muestra un mensaje de éxito durante tres segundos después de guardar.
3. Deshabilita el botón **Eliminar** mientras la petición está en curso.

### 3.12 Aplicar los estilos comunes

**`src/styles.css`** (reemplaza)

```css
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  color: #1d2939;
}

table {
  width: 100%;
  margin-top: 1rem;
  border-collapse: collapse;
}

th,
td {
  padding: 0.5rem;
  border-bottom: 1px solid #e4e7ec;
  text-align: left;
}

form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  max-width: 28rem;
}

label {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

input,
select,
textarea {
  padding: 0.4rem;
  font: inherit;
}

.acciones {
  display: flex;
  gap: 0.75rem;
  align-items: center;
}

.boton {
  display: inline-block;
  padding: 0.4rem 0.8rem;
  background: #1f3a5f;
  color: #fff;
  border-radius: 4px;
  text-decoration: none;
}

.error {
  color: #b42318;
}
```

Compila la versión de producción para comprobar que no hay errores:

```powershell
ng build
```

**Producto del paso:** las pantallas con un estilo uniforme y `ng build` terminado sin errores, con un archivo separado por cada pantalla (carga diferida).

### 3.13 Documentar y subir el avance

Crea `lp2/bomerp-frontend/README.md` con los requisitos, cómo instalar (`npm install`), cómo ejecutar (`ng serve`) y qué backend necesita. Verifica que `node_modules/` y `dist/` estén en `.gitignore` (Angular ya los agrega).

```powershell
git add .
git commit -m "S7: SPA con layout, rutas y CRUD de categorias"
git tag s07
git push origin main --tags
```

**Producto del paso:** repositorio con el frontend y la etiqueta `s07`.

**Evidencia de aprendizaje:** SPA con layout y menú, rutas con carga diferida, CRUD de categorías desde el navegador, mensajes del backend en pantalla y `X-Trace-ID` en la petición y en el log.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Crea la SPA de **tu proyecto** y el CRUD de su tabla independiente.

1. Crea el proyecto con el nombre de tu proyecto (`<proyecto>-frontend`) y su layout con el menú de tus módulos.
2. Configura las rutas con carga diferida y el ambiente con la URL de tu backend.
3. Envía un identificador de traza en cada petición y verifica que llegue al log del backend.
4. Implementa la lista y el formulario de tu tabla independiente, con validaciones equivalentes a las del backend.
5. Muestra en pantalla los mensajes de error del backend en lugar de códigos.

### 4.2 Propósito

Demostrar que puedes construir la estructura de una SPA y conectarla a tu backend, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S07_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado con las herramientas del navegador.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el formulario valida si el backend ya valida? ¿Qué ganas al cargar cada pantalla solo cuando se visita?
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
- La SPA del proyecto tiene layout con encabezado y menú, y rutas con carga diferida.
- La tabla independiente del proyecto tiene lista, registro, edición y eliminación conectados al backend.
- Los mensajes de error del backend se muestran en pantalla.
- Cada petición lleva un identificador de traza visible en el log del backend.
- `ng build` termina sin errores.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué hace `<router-outlet>` en el layout?
2. ¿Por qué la pantalla no llama a `HttpClient` directamente?
3. ¿Qué significa un error con estado `0`?
4. ¿Qué gana la aplicación con `loadComponent`?
5. ¿Por qué el modelo distingue `Categoria` de `CategoriaRequest`?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Estructura y layout de la SPA* | 25 | Carpetas `core` y `features`, layout con encabezado y menú, y estilos comunes. | Estructura correcta con un elemento faltante. | Estructura desordenada o layout incompleto. | Sin estructura. | |
| 2. Rutas y navegación* | 25 | Rutas con carga diferida, navegación sin recarga y opción activa marcada. | Rutas correctas sin carga diferida. | Navegación parcial. | Sin rutas. | |
| 3. Servicio HTTP y CRUD independiente* | 25 | Servicio con las cinco operaciones y CRUD completo desde el navegador. | CRUD con una operación faltante. | Solo lista. | Sin conexión al backend. | |
| 4. Errores y trazabilidad* | 25 | Mensajes del backend en pantalla y traza visible en la petición y en el log. | Mensajes en pantalla sin traza. | Errores genéricos. | Sin manejo de errores. | |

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

**Resumen breve:** la SPA tiene su marco, su navegación y su primer CRUD; habla con el backend a través de un servicio, deja una traza en cada petición y muestra los errores con las palabras del negocio.

**Dinámica participativa:** cada estudiante muestra en su pantalla un error del backend y la frase que vio la persona usuaria.

**Metacognición:** ¿qué parte de la SPA se parece a lo que ya hacías en el backend y cuál es completamente nueva para ti?

**Proyección:** en S8 construirás el CRUD de productos, que depende de las categorías: listas desplegables y validación de dependencias.

## Bibliografía

- Angular. (s. f.). *Angular documentation*. https://angular.dev/
- Angular. (s. f.). *Angular documentation: HTTP client*. https://angular.dev/guide/http
- MDN Web Docs. (s. f.). *Single-page application (SPA)*. https://developer.mozilla.org/en-US/docs/Glossary/SPA
