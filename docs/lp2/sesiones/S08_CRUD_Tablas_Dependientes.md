# S8 - CRUD de tablas dependientes

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando un dato depende de otro, la pantalla tiene que ayudar a elegir bien: nadie recuerda el identificador de una categoría, y nadie debería poder registrar un producto en una categoría que no existe. Además, al listar, la información relacionada debe verse junto al dato principal. En esta sesión construyes el CRUD de una tabla que depende de otra, con listas desplegables, filtros y validación de esa dependencia.

### 1.2 Índice

1. Selección de datos relacionados.
2. Listas desplegables.
3. Validación de dependencias.
4. Presentación de información relacionada.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar** un CRUD dependiente conectado al backend que resuelve la selección de sus datos relacionados con listas desplegables, valida la dependencia y presenta la información relacionada.

### 1.4 Producto de sesión

Pantallas de productos en `bomerp-frontend`: lista con la categoría de cada producto, filtro por categoría que usa `GET /api/v1/categorias/{id}/productos`, formulario con la lista desplegable de categorías, validación de la categoría en el formulario y en el backend, y aviso cuando no hay categorías para elegir.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el CRUD de categorías de S7 funcionando. Leer el caso de 1.6. | Guía de S7 y esta guía. |
| Clase presencial | Las pantallas se construyen por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del CRUD de productos, el filtro por categoría y una dependencia inválida rechazada. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el campo "código de categoría"

El primer formulario de productos de una tienda pedía escribir el código de la categoría. Los vendedores no los recordaban, escribían cualquier número y los productos terminaban en categorías equivocadas o en categorías que ya no existían. En el listado solo se veía "Categoría: 7", y nadie sabía qué era el 7.

**Activación de conocimientos previos**

En S3 el backend empezó a devolver cada producto con un resumen de su categoría: ¿qué datos trae ese resumen?

**Comprensión**

¿Qué dos cambios de pantalla habrían evitado los productos mal clasificados y el "Categoría: 7"?

### 1.7 Ubicación en el curso

- Unidad: U2 - Frontend SPA empresarial seguro.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.
- Avance del producto en esta sesión: CRUD de productos con su categoría.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: SPA y CRUD independiente"] --> B["S8: CRUD dependiente"] --> C["S9: Cabecera–detalle y reportes"] --> D["S10: Seguridad backend"] --> E["S11: Seguridad frontend"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Pantallas de productos y sus dos servicios**

```mermaid
flowchart TB
    PL["ProductoList: tabla y filtro"] --> PS["ProductoService"]
    PL --> CS["CategoriaService (de S7)"]
    PF["ProductoForm: lista desplegable"] --> PS
    PF --> CS
    PS -->|"/productos y /categorias/{id}/productos"| API["bomerp-backend"]
    CS -->|"/categorias"| API
```

Lectura del diagrama: las pantallas de productos usan dos servicios: el suyo y el de categorías, que ya existe. El de categorías alimenta la lista desplegable y el filtro; el de productos hace el CRUD y la consulta por categoría que el backend ya ofrece desde S3.

### 2.2 Selección de datos relacionados

Una **tabla dependiente** necesita una referencia a otra para existir: un producto no existe sin categoría. En la pantalla, la persona elige el dato relacionado **por su nombre**, y la aplicación envía su **identificador**. El formulario guarda el `categoriaId`; la persona nunca lo ve.

### 2.3 Listas desplegables

Una **lista desplegable** (`<select>`) muestra las opciones válidas, cargadas del backend al abrir la pantalla. Con formularios reactivos, `[ngValue]` asocia a cada opción su valor real, de cualquier tipo: aquí, el número del identificador, sin convertirlo a texto.

### 2.4 Validación de dependencias

La dependencia se valida en tres lugares, cada uno con un propósito:

**Tabla 2. Dónde se valida la dependencia**

| Lugar | Qué valida | Por qué |
|---|---|---|
| Formulario | Que se haya elegido una categoría | Avisa a la persona antes de enviar |
| Pantalla | Que exista al menos una categoría para elegir | Evita un formulario imposible de completar |
| Backend | Que la categoría exista en ese momento (`400`, S3) | Otra persona pudo eliminarla mientras se llenaba el formulario |

### 2.5 Presentación de información relacionada

La lista muestra el **nombre** de la categoría, no su número, porque el backend ya lo envía anidado en `categoria`. Un **filtro** permite ver solo los productos de una categoría usando la ruta que el backend publicó para esa navegación: la base filtra, no el navegador.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del CRUD de productos con su categoría (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener el patrón de pantalla para todo dato que dependa de otro en el proyecto.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba en el navegador. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear el modelo de producto.
- **3.3** Crear el servicio de productos.
- **3.4** Agregar las rutas y la opción del menú.
- **3.5** Listar productos con su categoría.
- **3.6** Filtrar por categoría.
- **3.7** Crear el formulario con la lista desplegable.
- **3.8** Validar la dependencia.
- **3.9** Probar el CRUD dependiente.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S7, no desde su propio avance individual.

```powershell
git clone --branch s07-arquitectura-spa https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Con el backend y `ng serve` en ejecución, abre `http://localhost:4200/catalogo/categorias`.

**Producto del paso:** el CRUD de categorías de S7 funcionando.

### 3.2 Crear el modelo de producto

**`src/app/features/catalogo/producto/producto.model.ts`** (nuevo)

```typescript
export interface CategoriaResumen {
  id: number;
  nombre: string;
}

export interface Producto {
  id: number;
  nombre: string;
  precio: number;
  stock: number;
  categoria: CategoriaResumen;
}

export interface ProductoRequest {
  nombre: string;
  precio: number;
  stock: number;
  categoriaId: number;
}
```

El modelo copia el contrato del backend: el producto que se **recibe** trae la categoría anidada; el que se **envía** solo lleva `categoriaId`.

**Producto del paso:** el modelo compila.

### 3.3 Crear el servicio de productos

**`src/app/features/catalogo/producto/producto-service.ts`** (nuevo)

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../../environments/environment';
import { Producto, ProductoRequest } from './producto.model';

@Injectable({ providedIn: 'root' })
export class ProductoService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/productos`;

  listar(): Observable<Producto[]> {
    return this.http.get<Producto[]>(this.url);
  }

  listarPorCategoria(categoriaId: number): Observable<Producto[]> {
    return this.http.get<Producto[]>(`${environment.apiUrl}/categorias/${categoriaId}/productos`);
  }

  obtener(id: number): Observable<Producto> {
    return this.http.get<Producto>(`${this.url}/${id}`);
  }

  crear(producto: ProductoRequest): Observable<Producto> {
    return this.http.post<Producto>(this.url, producto);
  }

  actualizar(id: number, producto: ProductoRequest): Observable<Producto> {
    return this.http.put<Producto>(`${this.url}/${id}`, producto);
  }

  eliminar(id: number): Observable<void> {
    return this.http.delete<void>(`${this.url}/${id}`);
  }
}
```

`listarPorCategoria` usa la ruta anidada de S3: el backend filtra en la base.

**Producto del paso:** el servicio compila.

### 3.4 Agregar las rutas y la opción del menú

**`src/app/app.routes.ts`** (agrega)

Dentro de `children`, después de las rutas de categorías:

```typescript
      {
        path: 'catalogo/productos',
        loadComponent: () =>
          import('./features/catalogo/producto/producto-list').then((m) => m.ProductoList),
      },
      {
        path: 'catalogo/productos/nuevo',
        loadComponent: () =>
          import('./features/catalogo/producto/producto-form').then((m) => m.ProductoForm),
      },
      {
        path: 'catalogo/productos/:id/editar',
        loadComponent: () =>
          import('./features/catalogo/producto/producto-form').then((m) => m.ProductoForm),
      },
```

**`src/app/core/layout/layout.html`** (agrega)

Debajo del enlace de categorías:

```html
    <a routerLink="/catalogo/productos" routerLinkActive="activo">Productos</a>
```

**Producto del paso:** la opción **Productos** en el menú. La pantalla aparece en el paso siguiente.

### 3.5 Listar productos con su categoría

```powershell
ng generate component features/catalogo/producto/producto-list --flat --skip-tests --style=none
```

**`src/app/features/catalogo/producto/producto-list.ts`** (reemplaza)

```typescript
import { CurrencyPipe } from '@angular/common';
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, inject, signal } from '@angular/core';
import { RouterLink } from '@angular/router';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { Categoria } from '../categoria/categoria.model';
import { CategoriaService } from '../categoria/categoria-service';
import { Producto } from './producto.model';
import { ProductoService } from './producto-service';

@Component({
  selector: 'app-producto-list',
  imports: [RouterLink, CurrencyPipe],
  templateUrl: './producto-list.html',
})
export class ProductoList implements OnInit {
  private readonly productoService = inject(ProductoService);
  private readonly categoriaService = inject(CategoriaService);

  protected readonly productos = signal<Producto[]>([]);
  protected readonly categorias = signal<Categoria[]>([]);
  protected readonly categoriaSeleccionada = signal<number | null>(null);
  protected readonly cargando = signal(false);
  protected readonly error = signal<string | null>(null);

  ngOnInit(): void {
    this.categoriaService.listar().subscribe({
      next: (datos) => this.categorias.set(datos),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar las categorías.')),
    });
    this.cargar();
  }

  protected filtrar(valor: string): void {
    this.categoriaSeleccionada.set(valor ? Number(valor) : null);
    this.cargar();
  }

  protected cargar(): void {
    this.cargando.set(true);
    this.error.set(null);
    const categoriaId = this.categoriaSeleccionada();
    const peticion = categoriaId
      ? this.productoService.listarPorCategoria(categoriaId)
      : this.productoService.listar();
    peticion.subscribe({
      next: (datos) => {
        this.productos.set(datos);
        this.cargando.set(false);
      },
      error: (err: HttpErrorResponse) => {
        this.error.set(mensajeDeError(err, 'No se pudo cargar los productos.'));
        this.cargando.set(false);
      },
    });
  }

  protected eliminar(producto: Producto): void {
    if (!confirm(`¿Eliminar el producto "${producto.nombre}"?`)) {
      return;
    }
    this.productoService.eliminar(producto.id).subscribe({
      next: () => this.cargar(),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo eliminar.')),
    });
  }
}
```

La pantalla carga **dos** cosas al abrir: las categorías para el filtro y los productos. `filtrar` se completa en 3.6.

**`src/app/features/catalogo/producto/producto-list.html`** (reemplaza)

```html
<h2>Productos</h2>

<div class="acciones">
  <a routerLink="/catalogo/productos/nuevo" class="boton">Nuevo producto</a>
  <label>
    Categoría
    <select #filtro (change)="filtrar(filtro.value)">
      <option value="">Todas</option>
      @for (categoria of categorias(); track categoria.id) {
        <option [value]="categoria.id">{{ categoria.nombre }}</option>
      }
    </select>
  </label>
</div>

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
        <th>Categoría</th>
        <th>Precio</th>
        <th>Stock</th>
        <th></th>
      </tr>
    </thead>
    <tbody>
      @for (producto of productos(); track producto.id) {
        <tr>
          <td>{{ producto.nombre }}</td>
          <td>{{ producto.categoria.nombre }}</td>
          <td>{{ producto.precio | currency: 'PEN' : 'S/ ' }}</td>
          <td [class.error]="producto.stock === 0">{{ producto.stock }}</td>
          <td class="acciones">
            <a [routerLink]="['/catalogo/productos', producto.id, 'editar']">Editar</a>
            <button type="button" (click)="eliminar(producto)">Eliminar</button>
          </td>
        </tr>
      } @empty {
        <tr>
          <td colspan="5">No hay productos para mostrar.</td>
        </tr>
      }
    </tbody>
  </table>
}
```

El pipe `currency` da formato de moneda al precio, y `[class.error]` resalta en rojo los productos sin stock.

**Producto del paso:** la tabla de productos con el nombre de su categoría y el precio en soles.

### 3.6 Filtrar por categoría

**Prueba:** en la pantalla de productos, elige `Oficina` en la lista **Categoría**. En la pestaña **Red** del navegador, observa la petición.

**Producto del paso:** solo los productos de `Oficina`, obtenidos con `GET /api/v1/categorias/2/productos`; al elegir **Todas**, vuelve a `GET /api/v1/productos`.

**Error frecuente:** el filtro no cambia nada y la petición lleva `/categorias/NaN/productos`. El valor de la opción llegó vacío: revisa que cada `<option>` tenga `[value]="categoria.id"`.

### 3.7 Crear el formulario con la lista desplegable

```powershell
ng generate component features/catalogo/producto/producto-form --flat --skip-tests --style=none
```

**`src/app/features/catalogo/producto/producto-form.ts`** (reemplaza)

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { ActivatedRoute, Router, RouterLink } from '@angular/router';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { Categoria } from '../categoria/categoria.model';
import { CategoriaService } from '../categoria/categoria-service';
import { ProductoService } from './producto-service';

@Component({
  selector: 'app-producto-form',
  imports: [ReactiveFormsModule, RouterLink],
  templateUrl: './producto-form.html',
})
export class ProductoForm implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly productoService = inject(ProductoService);
  private readonly categoriaService = inject(CategoriaService);
  private readonly route = inject(ActivatedRoute);
  private readonly router = inject(Router);

  protected readonly id = signal<number | null>(null);
  protected readonly categorias = signal<Categoria[]>([]);
  protected readonly categoriasCargadas = signal(false);
  protected readonly guardando = signal(false);
  protected readonly error = signal<string | null>(null);

  protected readonly form = this.fb.group({
    nombre: this.fb.nonNullable.control('', [Validators.required, Validators.maxLength(120)]),
    precio: this.fb.control<number | null>(null, [Validators.required, Validators.min(0)]),
    stock: this.fb.control<number | null>(null, [Validators.required, Validators.min(0)]),
    categoriaId: this.fb.control<number | null>(null, Validators.required),
  });

  ngOnInit(): void {
    this.categoriaService.listar().subscribe({
      next: (datos) => {
        this.categorias.set(datos);
        this.categoriasCargadas.set(true);
      },
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar las categorías.')),
    });

    const id = this.route.snapshot.paramMap.get('id');
    if (id) {
      this.id.set(Number(id));
      this.productoService.obtener(Number(id)).subscribe({
        next: (producto) =>
          this.form.setValue({
            nombre: producto.nombre,
            precio: producto.precio,
            stock: producto.stock,
            categoriaId: producto.categoria.id,
          }),
        error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar el producto.')),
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
    const valor = this.form.getRawValue();
    const datos = {
      nombre: valor.nombre,
      precio: valor.precio!,
      stock: valor.stock!,
      categoriaId: valor.categoriaId!,
    };
    const id = this.id();
    const peticion = id ? this.productoService.actualizar(id, datos) : this.productoService.crear(datos);
    peticion.subscribe({
      next: () => this.router.navigate(['/catalogo/productos']),
      error: (err: HttpErrorResponse) => {
        this.error.set(mensajeDeError(err, 'No se pudo guardar el producto.'));
        this.guardando.set(false);
      },
    });
  }

  protected invalido(campo: 'nombre' | 'precio' | 'stock' | 'categoriaId'): boolean {
    const control = this.form.controls[campo];
    return control.invalid && control.touched;
  }
}
```

Los campos numéricos empiezan en `null`, no en `0`: así `Validators.required` detecta que la persona no escribió nada. Al editar, `setValue` llena `categoriaId` con el identificador de la categoría anidada, y la lista desplegable muestra su nombre.

**`src/app/features/catalogo/producto/producto-form.html`** (reemplaza)

```html
<h2>{{ id() ? 'Editar producto' : 'Nuevo producto' }}</h2>

@if (categoriasCargadas() && categorias().length === 0) {
  <p class="error">
    No hay categorías registradas. <a routerLink="/catalogo/categorias/nueva">Registra una</a> antes de
    crear productos.
  </p>
}

<form [formGroup]="form" (ngSubmit)="guardar()">
  <label>
    Nombre
    <input type="text" formControlName="nombre" />
  </label>
  @if (invalido('nombre')) {
    <p class="error">El nombre es obligatorio y admite como máximo 120 caracteres.</p>
  }

  <label>
    Categoría
    <select formControlName="categoriaId">
      <option [ngValue]="null" disabled>Selecciona una categoría</option>
      @for (categoria of categorias(); track categoria.id) {
        <option [ngValue]="categoria.id">{{ categoria.nombre }}</option>
      }
    </select>
  </label>
  @if (invalido('categoriaId')) {
    <p class="error">La categoría es obligatoria.</p>
  }

  <label>
    Precio
    <input type="number" step="0.01" formControlName="precio" />
  </label>
  @if (invalido('precio')) {
    <p class="error">El precio es obligatorio y no puede ser negativo.</p>
  }

  <label>
    Stock
    <input type="number" step="1" formControlName="stock" />
  </label>
  @if (invalido('stock')) {
    <p class="error">El stock es obligatorio y no puede ser negativo.</p>
  }

  @if (error()) {
    <p class="error">{{ error() }}</p>
  }

  <div class="acciones">
    <button type="submit" [disabled]="guardando() || categorias().length === 0">Guardar</button>
    <a routerLink="/catalogo/productos">Cancelar</a>
  </div>
</form>
```

**Prueba:** registra `Monitor 24` en `Perifericos`, con precio 650 y stock 10; luego edítalo y cámbialo a `Oficina`.

**Producto del paso:** el producto aparece en la lista con su categoría; al editar, la lista desplegable ya muestra la categoría actual.

**Error frecuente:** al editar, la lista desplegable aparece en "Selecciona una categoría" aunque el producto tiene una. Se usó `[value]` en lugar de `[ngValue]`: `[value]` convierte el identificador en texto y no coincide con el número del formulario.

### 3.8 Validar la dependencia

**Prueba 1 (formulario):** abre **Nuevo producto** y pulsa **Guardar** sin elegir categoría.

**Prueba 2 (backend):** registra la categoría `Temporal`. Abre **Nuevo producto**, elige `Temporal` y no guardes todavía. En otra pestaña, elimina `Temporal`. Vuelve a la primera pestaña y guarda.

**Producto del paso:** la primera prueba muestra "La categoría es obligatoria." sin llamar al backend; la segunda muestra el mensaje del backend "La categoria N no existe" (`400` de S3), porque la categoría desapareció mientras se llenaba el formulario.

### 3.9 Probar el CRUD dependiente

**Prueba:** elimina `Monitor 24`. Luego intenta eliminar la categoría `Perifericos` desde su pantalla.

**Producto del paso:** el producto se elimina; la categoría no, y se muestra "La categoria 1 tiene productos y no se puede eliminar". La dependencia se protege en ambos sentidos.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a la lista una columna con el valor de inventario (precio × stock) de cada producto.
2. Conserva el filtro elegido al volver de editar un producto, usando un parámetro de la URL.
3. Muestra junto a cada categoría de la lista desplegable cuántos productos tiene.

### 3.10 Documentar y subir el avance

Actualiza el `README.md` del frontend con las nuevas pantallas.

```powershell
ng build
git add .
git commit -m "S8: CRUD de productos con su categoria"
git tag s08
git push origin main --tags
```

**Producto del paso:** `ng build` sin errores y el repositorio con la etiqueta `s08`.

**Evidencia de aprendizaje:** productos listados con su categoría, filtro resuelto por el backend, formulario con lista desplegable, dependencia validada en el formulario y en el backend, y la categoría con productos protegida.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Implementa el CRUD de la **tabla dependiente de tu proyecto**.

1. Crea el modelo y el servicio de la tabla dependiente, con la consulta por su dato relacionado.
2. Muestra en la lista el nombre del dato relacionado, no su identificador.
3. Agrega un filtro por el dato relacionado resuelto por el backend.
4. Construye el formulario con una lista desplegable que envíe el identificador.
5. Valida la dependencia en el formulario y muestra el error del backend cuando el dato relacionado ya no existe.

### 4.2 Propósito

Demostrar que puedes construir pantallas para datos que dependen de otros, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S08_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el backend valida la categoría si la pantalla solo permite elegir categorías existentes? ¿Qué gana el filtro al resolverse en el backend?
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
- La tabla dependiente del proyecto tiene lista, registro, edición y eliminación conectados al backend.
- La lista muestra el nombre del dato relacionado.
- El filtro por dato relacionado se resuelve en el backend.
- El formulario usa una lista desplegable y valida la dependencia.
- Hay evidencia del error del backend cuando el dato relacionado ya no existe.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre `[value]` y `[ngValue]` en la lista desplegable?
2. ¿Por qué los campos numéricos del formulario empiezan en `null`?
3. ¿Qué petición hace el filtro y quién filtra los datos?
4. ¿Qué pasa si eliminan la categoría mientras llenas el formulario?

### 4.6 Rúbrica de evaluación

**Tabla 3. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. CRUD dependiente conectado* | 25 | Lista, registro, edición y eliminación funcionando contra el backend. | CRUD con una operación faltante. | Solo lista y registro. | Sin conexión al backend. | |
| 2. Selección con lista desplegable* | 25 | Lista cargada del backend, valor real enviado y selección correcta al editar. | Lista funcional con un detalle al editar. | Identificador escrito a mano. | Sin selección. | |
| 3. Validación de dependencias* | 25 | Validación en formulario, aviso sin datos relacionados y error del backend mostrado. | Dos de los tres lugares. | Solo en el formulario. | Sin validación. | |
| 4. Información relacionada y filtro* | 25 | Nombre del dato relacionado en la lista y filtro resuelto por el backend. | Nombre visible con filtro en el navegador. | Identificador en la lista. | Sin información relacionada. | |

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

**Resumen breve:** los productos se registran eligiendo su categoría por nombre, se listan con la categoría visible, se filtran en el backend y la dependencia se protege en el formulario, en la pantalla y en el servidor.

**Dinámica participativa:** cada estudiante muestra la prueba de las dos pestañas y explica por qué el formulario no podía detectarla.

**Metacognición:** ¿en qué otra parte de tu proyecto una persona elige un dato por su nombre y la aplicación envía su identificador?

**Proyección:** en S9 construirás el formulario de venta: una cabecera con líneas que se agregan y quitan, cálculos en vivo y un reporte con filtros.

## Bibliografía

- Angular. (s. f.). *Angular documentation: Reactive forms*. https://angular.dev/guide/forms/reactive-forms
- Angular. (s. f.). *Angular documentation: Pipes*. https://angular.dev/guide/templates/pipes
