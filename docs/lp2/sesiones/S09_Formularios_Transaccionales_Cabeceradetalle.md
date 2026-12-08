# S9 - Formularios transaccionales con cabecera–detalle

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Registrar una venta en una pantalla no es llenar campos fijos: el vendedor agrega y quita productos, ve cómo cambia el total con cada línea y necesita saber, antes de confirmar, si algo no cuadra. Después, alguien tiene que consultar lo vendido, ver el detalle y, si hace falta, anular. En esta sesión construyes el formulario transaccional de la venta y la pantalla de consulta y reporte que consumen el backend.

### 1.2 Índice

1. Detalle dinámico.
2. Cálculos y validaciones.
3. Confirmación de la operación.
4. Consultas y reportes.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar** una operación cabecera–detalle en la SPA, con líneas dinámicas, cálculos en vivo, validaciones y confirmación, y una vista de consulta y reporte que consume el backend.

### 1.4 Producto de sesión

Pantalla **Nueva venta** con un `FormArray` de líneas que se agregan y quitan, subtotales y total calculados con `computed`, aviso de stock, confirmación antes de enviar y errores del backend en pantalla; y pantalla **Consultar ventas** con filtros por estado y fechas, resumen por estado, detalle de cada venta y anulación.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el CRUD de productos de S8 funcionando y repasar los endpoints de ventas de S4 y S5. Leer el caso de 1.6. | Guías de S4, S5 y S8, y esta guía. |
| Clase presencial | Las pantallas se construyen por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de una venta registrada desde la pantalla, una rechazada por stock y una anulada desde la consulta. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el total que el vendedor calculaba a mano

En una tienda, la pantalla de ventas tenía cinco filas fijas. Para vender seis productos había que registrar dos ventas; para vender uno, dejar cuatro filas vacías que a veces se enviaban con errores. El total no se veía hasta guardar, así que el vendedor lo calculaba aparte en una calculadora y, cuando no coincidía, nadie sabía cuál estaba bien.

**Activación de conocimientos previos**

En S4 el backend recibió una venta como una lista de líneas y calculó el total: ¿qué datos envía el cliente y cuáles calcula el servidor?

**Comprensión**

¿Qué tres cosas debía hacer la pantalla para que el vendedor no necesitara la calculadora ni las filas fijas?

### 1.7 Ubicación en el curso

- Unidad: U2 - Frontend SPA empresarial seguro.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.
- Avance del producto en esta sesión: registro de ventas con detalle y consulta con reporte.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: SPA y CRUD independiente"] --> B["S8: CRUD dependiente"] --> C["S9: Cabecera–detalle y reportes"] --> D["S10: Seguridad backend"] --> E["S11: Seguridad frontend"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Pantallas de ventas y endpoints que consumen**

```mermaid
flowchart TB
    VF["VentaForm: FormArray de líneas, total con computed"] --> PS["ProductoService: productos con precio y stock"]
    VF --> VS["VentaService"]
    VC["VentaConsulta: filtros, resumen, detalle, anular"] --> VS
    VS -->|"POST /ventas"| API["bomerp-backend"]
    VS -->|"GET /ventas/buscar y /reportes/por-estado"| API
    VS -->|"GET /ventas/{id} y PATCH /ventas/{id}/anular"| API
```

Lectura del diagrama: el formulario usa los productos para mostrar precios, calcular subtotales y avisar del stock, pero envía al backend solo producto y cantidad. La consulta usa los endpoints de búsqueda y reporte de S5, y los de detalle y anulación de S4.

### 2.2 Detalle dinámico

Un **detalle dinámico** es una lista de grupos de campos que crece y se reduce mientras se llena el formulario. En formularios reactivos se representa con un `FormArray`: cada elemento es un `FormGroup` con `productoId` y `cantidad`. La plantilla recorre `lineas.controls` con `@for` y asocia cada fila con `[formGroupName]="i"`.

### 2.3 Cálculos y validaciones

Los **cálculos en vivo** (subtotal, total) se derivan del estado del formulario. `toSignal` convierte los cambios del formulario en un signal, y `computed` recalcula el total solo cuando cambian las líneas o la lista de productos. Las **validaciones** de la pantalla (producto elegido, cantidad mayor que cero, aviso de stock) ayudan a la persona; el backend vuelve a calcular y a validar todo, porque es el único que conoce el stock en el instante de registrar.

### 2.4 Confirmación de la operación

Una operación que mueve dinero y stock merece una **confirmación** con un resumen ("2 líneas por S/ 496.00") antes de enviarse. Si el backend la rechaza, el mensaje que devuelve (`409` por stock insuficiente) se muestra tal cual: la pantalla no adivina el motivo.

### 2.5 Consultas y reportes

La pantalla de consulta envía los filtros como parámetros de la URL (`HttpParams`) y solo incluye los que tienen valor, igual que el backend los trata como opcionales. Muestra el **resumen por estado** que la base calculó, la lista de ventas y, a pedido, el detalle de una venta.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del registro de ventas y de su consulta con reporte (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener el patrón de formulario transaccional y de pantalla de consulta para las operaciones del proyecto.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba en el navegador. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear los modelos de venta.
- **3.3** Crear el servicio de ventas.
- **3.4** Agregar las rutas y el menú.
- **3.5** Construir el formulario con detalle dinámico.
- **3.6** Probar los cálculos y las validaciones.
- **3.7** Confirmar y registrar la venta.
- **3.8** Construir la consulta y el reporte.
- **3.9** Anular desde la consulta.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S8, no desde su propio avance individual.

```powershell
git clone --branch s08-crud-dependientes https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Con el backend y `ng serve` en ejecución, revisa en **Productos** que haya al menos dos productos con stock.

**Producto del paso:** productos con stock disponibles para vender.

### 3.2 Crear los modelos de venta

**`src/app/features/ventas/venta/venta.model.ts`** (nuevo)

```typescript
export interface DetalleVenta {
  productoId: number;
  nombreProducto: string;
  precioUnitario: number;
  cantidad: number;
  subtotal: number;
}

export interface Venta {
  id: number;
  fecha: string;
  estado: 'REGISTRADA' | 'ANULADA';
  total: number;
  detalles: DetalleVenta[];
}

export interface VentaRequest {
  detalles: { productoId: number; cantidad: number }[];
}

export interface VentaResumen {
  id: number;
  fecha: string;
  estado: 'REGISTRADA' | 'ANULADA';
  total: number;
  lineas: number;
}

export interface VentaPorEstado {
  estado: 'REGISTRADA' | 'ANULADA';
  cantidad: number;
  monto: number;
}

export interface FiltroVentas {
  estado: string;
  desde: string;
  hasta: string;
}
```

Los modelos copian los DTO del backend: `Venta` y `DetalleVenta` (S4), `VentaResumen` y `VentaPorEstado` (S5). `VentaRequest` solo lleva producto y cantidad.

**Producto del paso:** el modelo compila.

### 3.3 Crear el servicio de ventas

**`src/app/features/ventas/venta/venta-service.ts`** (nuevo)

```typescript
import { HttpClient, HttpParams } from '@angular/common/http';
import { Injectable, inject } from '@angular/core';
import { Observable } from 'rxjs';
import { environment } from '../../../../environments/environment';
import { FiltroVentas, Venta, VentaPorEstado, VentaRequest, VentaResumen } from './venta.model';

@Injectable({ providedIn: 'root' })
export class VentaService {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.apiUrl}/ventas`;

  registrar(venta: VentaRequest): Observable<Venta> {
    return this.http.post<Venta>(this.url, venta);
  }

  obtener(id: number): Observable<Venta> {
    return this.http.get<Venta>(`${this.url}/${id}`);
  }

  anular(id: number): Observable<Venta> {
    return this.http.patch<Venta>(`${this.url}/${id}/anular`, null);
  }

  buscar(filtro: FiltroVentas): Observable<VentaResumen[]> {
    let params = new HttpParams();
    if (filtro.estado) params = params.set('estado', filtro.estado);
    if (filtro.desde) params = params.set('desde', filtro.desde);
    if (filtro.hasta) params = params.set('hasta', filtro.hasta);
    return this.http.get<VentaResumen[]>(`${this.url}/buscar`, { params });
  }

  resumirPorEstado(desde: string, hasta: string): Observable<VentaPorEstado[]> {
    const params = new HttpParams().set('desde', desde).set('hasta', hasta);
    return this.http.get<VentaPorEstado[]>(`${this.url}/reportes/por-estado`, { params });
  }
}
```

`buscar` agrega a `HttpParams` solo los filtros con valor: un filtro vacío no se envía y el backend lo ignora.

**Producto del paso:** el servicio compila.

### 3.4 Agregar las rutas y el menú

**`src/app/app.routes.ts`** (agrega)

Dentro de `children`, después de las rutas de productos:

```typescript
      {
        path: 'ventas/nueva',
        loadComponent: () => import('./features/ventas/venta/venta-form').then((m) => m.VentaForm),
      },
      {
        path: 'ventas',
        loadComponent: () => import('./features/ventas/venta/venta-consulta').then((m) => m.VentaConsulta),
      },
```

**`src/app/core/layout/layout.html`** (agrega)

Debajo del enlace de productos:

```html
    <p class="grupo">Ventas</p>
    <a routerLink="/ventas/nueva" routerLinkActive="activo">Nueva venta</a>
    <a routerLink="/ventas" routerLinkActive="activo" [routerLinkActiveOptions]="{ exact: true }">Consultar ventas</a>
```

`exact: true` evita que **Consultar ventas** quede marcada también al estar en `/ventas/nueva`.

**Producto del paso:** el grupo **Ventas** en el menú.

### 3.5 Construir el formulario con detalle dinámico

```powershell
ng generate component features/ventas/venta/venta-form --flat --skip-tests --style=none
```

**`src/app/features/ventas/venta/venta-form.ts`** (reemplaza)

```typescript
import { CurrencyPipe } from '@angular/common';
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, computed, inject, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { FormArray, FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { Producto } from '../../catalogo/producto/producto.model';
import { ProductoService } from '../../catalogo/producto/producto-service';
import { VentaService } from './venta-service';

@Component({
  selector: 'app-venta-form',
  imports: [ReactiveFormsModule, CurrencyPipe],
  templateUrl: './venta-form.html',
})
export class VentaForm implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly productoService = inject(ProductoService);
  private readonly ventaService = inject(VentaService);
  private readonly router = inject(Router);

  protected readonly productos = signal<Producto[]>([]);
  protected readonly guardando = signal(false);
  protected readonly error = signal<string | null>(null);

  protected readonly form = this.fb.group({
    lineas: this.fb.array([this.nuevaLinea()]),
  });

  private readonly valores = toSignal(this.form.valueChanges, { initialValue: this.form.getRawValue() });

  protected readonly total = computed(() =>
    (this.valores().lineas ?? []).reduce(
      (suma, linea) => suma + this.subtotalDe(linea?.productoId ?? null, linea?.cantidad ?? null),
      0,
    ),
  );

  get lineas(): FormArray {
    return this.form.controls.lineas;
  }

  ngOnInit(): void {
    this.productoService.listar().subscribe({
      next: (datos) => this.productos.set(datos),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar los productos.')),
    });
  }

  private nuevaLinea() {
    return this.fb.group({
      productoId: this.fb.control<number | null>(null, Validators.required),
      cantidad: this.fb.control<number | null>(1, [Validators.required, Validators.min(1)]),
    });
  }

  protected agregarLinea(): void {
    this.lineas.push(this.nuevaLinea());
  }

  protected quitarLinea(indice: number): void {
    if (this.lineas.length > 1) {
      this.lineas.removeAt(indice);
    }
  }

  protected producto(id: number | null): Producto | undefined {
    return this.productos().find((p) => p.id === id);
  }

  protected subtotalDe(productoId: number | null, cantidad: number | null): number {
    const producto = this.producto(productoId);
    return producto && cantidad ? producto.precio * cantidad : 0;
  }

  protected excedeStock(indice: number): boolean {
    const linea = this.lineas.at(indice).value;
    const producto = this.producto(linea.productoId);
    return !!producto && linea.cantidad > producto.stock;
  }

  protected registrar(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }
    const lineas = this.form.getRawValue().lineas;
    if (!confirm(`¿Registrar la venta de ${lineas.length} línea(s) por un total de S/ ${this.total().toFixed(2)}?`)) {
      return;
    }
    this.guardando.set(true);
    this.error.set(null);
    const venta = { detalles: lineas.map((l) => ({ productoId: l.productoId!, cantidad: l.cantidad! })) };
    this.ventaService.registrar(venta).subscribe({
      next: () => this.router.navigate(['/ventas']),
      error: (err: HttpErrorResponse) => {
        this.error.set(mensajeDeError(err, 'No se pudo registrar la venta.'));
        this.guardando.set(false);
      },
    });
  }
}
```

**Tabla 2. Piezas del formulario transaccional**

| Pieza | Qué hace |
|---|---|
| `lineas: this.fb.array([...])` | El detalle dinámico; empieza con una línea |
| `agregarLinea` / `quitarLinea` | Agregan o quitan un `FormGroup`; siempre queda al menos uno |
| `valores = toSignal(form.valueChanges)` | Convierte cada cambio del formulario en un signal |
| `total = computed(...)` | Suma los subtotales; se recalcula al cambiar líneas o productos |
| `excedeStock(i)` | Avisa si la cantidad supera el stock conocido |
| `registrar()` | Valida, confirma y envía solo producto y cantidad |

**`src/app/features/ventas/venta/venta-form.html`** (reemplaza)

```html
<h2>Nueva venta</h2>

<form [formGroup]="form" (ngSubmit)="registrar()">
  <table>
    <thead>
      <tr>
        <th>Producto</th>
        <th>Precio</th>
        <th>Cantidad</th>
        <th>Subtotal</th>
        <th></th>
      </tr>
    </thead>
    <tbody formArrayName="lineas">
      @for (linea of lineas.controls; track linea; let i = $index) {
        <tr [formGroupName]="i">
          <td>
            <select formControlName="productoId">
              <option [ngValue]="null" disabled>Selecciona un producto</option>
              @for (producto of productos(); track producto.id) {
                <option [ngValue]="producto.id" [disabled]="producto.stock === 0">
                  {{ producto.nombre }} (stock {{ producto.stock }})
                </option>
              }
            </select>
          </td>
          <td>{{ producto(linea.value.productoId)?.precio ?? 0 | currency: 'PEN' : 'S/ ' }}</td>
          <td>
            <input type="number" min="1" formControlName="cantidad" />
            @if (excedeStock(i)) {
              <p class="error">Supera el stock disponible.</p>
            }
          </td>
          <td>{{ subtotalDe(linea.value.productoId, linea.value.cantidad) | currency: 'PEN' : 'S/ ' }}</td>
          <td>
            <button type="button" (click)="quitarLinea(i)" [disabled]="lineas.length === 1">Quitar</button>
          </td>
        </tr>
      }
    </tbody>
  </table>

  <div class="acciones">
    <button type="button" (click)="agregarLinea()">Agregar línea</button>
    <strong>Total: {{ total() | currency: 'PEN' : 'S/ ' }}</strong>
  </div>

  @if (form.invalid && form.touched) {
    <p class="error">Cada línea necesita un producto y una cantidad mayor que cero.</p>
  }

  @if (error()) {
    <p class="error">{{ error() }}</p>
  }

  <div class="acciones">
    <button type="submit" [disabled]="guardando()">Registrar venta</button>
  </div>
</form>
```

Los productos sin stock aparecen deshabilitados en la lista: la persona los ve, pero no puede elegirlos.

**Producto del paso:** la pantalla **Nueva venta** con una línea, el botón **Agregar línea** y el total en S/ 0.00.

**Error frecuente:** `Cannot find control with path: 'lineas -> 0 -> productoId'`. Falta `formArrayName="lineas"` en el `<tbody>` o `[formGroupName]="i"` en la fila.

### 3.6 Probar los cálculos y las validaciones

**Prueba:** elige `Teclado mecanico` con cantidad 2; agrega una línea con `Mouse optico` y cantidad 3; cambia la cantidad del teclado a 100; quita la segunda línea.

**Producto del paso:** cada subtotal y el total cambian al instante (S/ 496.00 con 2 y 3 unidades); con 100 teclados aparece "Supera el stock disponible."; al quitar una línea, el total se recalcula.

### 3.7 Confirmar y registrar la venta

**Prueba 1:** deja la cantidad del teclado en 100 y pulsa **Registrar venta**; acepta la confirmación.

**Prueba 2:** corrige la cantidad a 2, registra de nuevo y acepta.

**Producto del paso:** la primera venta se rechaza con el mensaje del backend "Stock insuficiente para Teclado mecanico: disponible ..., solicitado 100" y nada se descuenta; la segunda se registra y la pantalla pasa a **Consultar ventas**.

El aviso de la pantalla no bloquea el envío a propósito: el stock que conoce la pantalla puede estar desactualizado, y quien decide es el backend.

### 3.8 Construir la consulta y el reporte

```powershell
ng generate component features/ventas/venta/venta-consulta --flat --skip-tests --style=none
```

**`src/app/features/ventas/venta/venta-consulta.ts`** (reemplaza)

```typescript
import { CurrencyPipe, DatePipe } from '@angular/common';
import { HttpErrorResponse } from '@angular/common/http';
import { Component, OnInit, inject, signal } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';
import { mensajeDeError } from '../../../core/http/mensaje-error';
import { Venta, VentaPorEstado, VentaResumen } from './venta.model';
import { VentaService } from './venta-service';

@Component({
  selector: 'app-venta-consulta',
  imports: [ReactiveFormsModule, CurrencyPipe, DatePipe],
  templateUrl: './venta-consulta.html',
})
export class VentaConsulta implements OnInit {
  private readonly fb = inject(FormBuilder);
  private readonly ventaService = inject(VentaService);

  protected readonly ventas = signal<VentaResumen[]>([]);
  protected readonly resumen = signal<VentaPorEstado[]>([]);
  protected readonly detalle = signal<Venta | null>(null);
  protected readonly error = signal<string | null>(null);

  private readonly hoy = new Date().toLocaleDateString('en-CA');

  protected readonly filtro = this.fb.nonNullable.group({
    estado: [''],
    desde: [this.hoy],
    hasta: [this.hoy],
  });

  ngOnInit(): void {
    this.buscar();
  }

  protected buscar(): void {
    this.error.set(null);
    this.detalle.set(null);
    const filtro = this.filtro.getRawValue();
    this.ventaService.buscar(filtro).subscribe({
      next: (datos) => this.ventas.set(datos),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo buscar las ventas.')),
    });
    if (filtro.desde && filtro.hasta) {
      this.ventaService.resumirPorEstado(filtro.desde, filtro.hasta).subscribe({
        next: (datos) => this.resumen.set(datos),
        error: () => this.resumen.set([]),
      });
    }
  }

  protected verDetalle(id: number): void {
    this.ventaService.obtener(id).subscribe({
      next: (venta) => this.detalle.set(venta),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo cargar la venta.')),
    });
  }

  protected anular(venta: VentaResumen): void {
    if (!confirm(`¿Anular la venta ${venta.id}? Se repondrá el stock de sus productos.`)) {
      return;
    }
    this.ventaService.anular(venta.id).subscribe({
      next: () => this.buscar(),
      error: (err: HttpErrorResponse) => this.error.set(mensajeDeError(err, 'No se pudo anular la venta.')),
    });
  }
}
```

`toLocaleDateString('en-CA')` da la fecha **local** en formato `aaaa-mm-dd`. Con `toISOString()` se obtendría la fecha en UTC: en Perú, después de las 7 p. m., el filtro tomaría el día siguiente y no mostraría las ventas de hoy.

**`src/app/features/ventas/venta/venta-consulta.html`** (reemplaza)

```html
<h2>Consultar ventas</h2>

<form [formGroup]="filtro" (ngSubmit)="buscar()" class="filtro">
  <label>
    Estado
    <select formControlName="estado">
      <option value="">Todos</option>
      <option value="REGISTRADA">Registrada</option>
      <option value="ANULADA">Anulada</option>
    </select>
  </label>
  <label>
    Desde
    <input type="date" formControlName="desde" />
  </label>
  <label>
    Hasta
    <input type="date" formControlName="hasta" />
  </label>
  <button type="submit">Buscar</button>
</form>

@if (error()) {
  <p class="error">{{ error() }}</p>
}

<h3>Resumen por estado</h3>
<table>
  <thead>
    <tr>
      <th>Estado</th>
      <th>Ventas</th>
      <th>Monto</th>
    </tr>
  </thead>
  <tbody>
    @for (fila of resumen(); track fila.estado) {
      <tr>
        <td>{{ fila.estado }}</td>
        <td>{{ fila.cantidad }}</td>
        <td>{{ fila.monto | currency: 'PEN' : 'S/ ' }}</td>
      </tr>
    } @empty {
      <tr>
        <td colspan="3">Sin ventas en el rango.</td>
      </tr>
    }
  </tbody>
</table>

<h3>Ventas</h3>
<table>
  <thead>
    <tr>
      <th>N.º</th>
      <th>Fecha</th>
      <th>Estado</th>
      <th>Líneas</th>
      <th>Total</th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    @for (venta of ventas(); track venta.id) {
      <tr>
        <td>{{ venta.id }}</td>
        <td>{{ venta.fecha | date: 'dd/MM/yyyy HH:mm' }}</td>
        <td [class.error]="venta.estado === 'ANULADA'">{{ venta.estado }}</td>
        <td>{{ venta.lineas }}</td>
        <td>{{ venta.total | currency: 'PEN' : 'S/ ' }}</td>
        <td class="acciones">
          <button type="button" (click)="verDetalle(venta.id)">Detalle</button>
          @if (venta.estado === 'REGISTRADA') {
            <button type="button" (click)="anular(venta)">Anular</button>
          }
        </td>
      </tr>
    } @empty {
      <tr>
        <td colspan="6">No hay ventas con esos filtros.</td>
      </tr>
    }
  </tbody>
</table>

@if (detalle(); as venta) {
  <h3>Detalle de la venta {{ venta.id }}</h3>
  <table>
    <thead>
      <tr>
        <th>Producto</th>
        <th>Precio</th>
        <th>Cantidad</th>
        <th>Subtotal</th>
      </tr>
    </thead>
    <tbody>
      @for (linea of venta.detalles; track linea.productoId) {
        <tr>
          <td>{{ linea.nombreProducto }}</td>
          <td>{{ linea.precioUnitario | currency: 'PEN' : 'S/ ' }}</td>
          <td>{{ linea.cantidad }}</td>
          <td>{{ linea.subtotal | currency: 'PEN' : 'S/ ' }}</td>
        </tr>
      }
    </tbody>
  </table>
}
```

Agrega al final de `src/styles.css` el estilo del formulario de filtros en una fila:

```css
.filtro {
  flex-direction: row;
  flex-wrap: wrap;
  align-items: flex-end;
  max-width: none;
}
```

**Prueba:** busca con los filtros de hoy, luego solo las `ANULADA`, y pulsa **Detalle** en una venta.

**Producto del paso:** el resumen por estado, la lista de ventas de hoy y el detalle con el nombre y el precio cobrado de cada línea.

### 3.9 Anular desde la consulta

**Prueba:** anula la venta de 3.7 y revisa el stock en **Productos**.

**Producto del paso:** la venta pasa a `ANULADA` (sin botón **Anular**), el resumen por estado se actualiza y el stock del teclado vuelve a su valor anterior.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Impide elegir el mismo producto en dos líneas de la venta.
2. Agrega a la consulta el reporte de productos más vendidos de S5.
3. Agrega un botón para limpiar los filtros y volver a los de hoy.

### 3.10 Documentar y subir el avance

```powershell
ng build
git add .
git commit -m "S9: venta con detalle dinamico y consulta con reporte"
git tag s09
git push origin main --tags
```

**Producto del paso:** `ng build` sin errores y el repositorio con la etiqueta `s09`.

**Evidencia de aprendizaje:** una venta registrada desde la pantalla con su total calculado en vivo, una venta rechazada por stock con el mensaje del backend, la consulta con resumen y detalle, y una anulación que repuso el stock.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Implementa la pantalla de la **operación cabecera–detalle de tu proyecto** y su consulta.

1. Construye el formulario con un detalle dinámico que agregue y quite líneas.
2. Calcula subtotales y total en vivo, y avisa de las reglas que la pantalla puede anticipar.
3. Pide confirmación con un resumen antes de enviar y muestra el error del backend si rechaza la operación.
4. Construye la consulta con filtros opcionales, un reporte agregado y el detalle de cada registro.
5. Permite el cambio de estado de la operación desde la consulta.

### 4.2 Propósito

Demostrar que puedes construir un formulario transaccional y su consulta sobre tu propio dominio, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S09_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué la pantalla calcula el total si el backend lo vuelve a calcular? ¿Por qué el aviso de stock no bloquea el envío?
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
- El formulario de la operación del proyecto agrega y quita líneas.
- Subtotales y total se recalculan en vivo.
- Hay confirmación antes de enviar y el error del backend se muestra en pantalla.
- La consulta tiene filtros opcionales, un reporte agregado y el detalle de un registro.
- El cambio de estado se puede hacer desde la consulta.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué es un `FormArray` y cómo se relaciona con el detalle de la venta?
2. ¿Por qué el total es un `computed` y no una variable que se actualiza a mano?
3. ¿Qué datos envía el formulario al backend y cuáles no?
4. ¿Por qué la fecha por defecto del filtro usa la fecha local?

### 4.6 Rúbrica de evaluación

**Tabla 3. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Detalle dinámico* | 25 | Líneas que se agregan y quitan, con al menos una siempre presente. | Detalle dinámico con un caso sin controlar. | Número fijo de líneas. | Sin detalle. | |
| 2. Cálculos y validaciones* | 25 | Subtotales y total en vivo, validaciones por línea y aviso de reglas del negocio. | Cálculos correctos con validación parcial. | Total solo al guardar. | Sin cálculos. | |
| 3. Confirmación y errores del backend* | 25 | Confirmación con resumen y mensaje del backend al rechazar. | Confirmación sin resumen o error genérico. | Sin confirmación. | Sin manejo de errores. | |
| 4. Consulta, reporte y cambio de estado* | 25 | Filtros, reporte agregado, detalle y cambio de estado desde la consulta. | Tres de los cuatro elementos. | Solo lista. | Sin consulta. | |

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

**Resumen breve:** la venta se arma línea por línea con el total a la vista, se confirma antes de enviarse y el backend tiene la última palabra; la consulta resume, detalla y permite anular.

**Dinámica participativa:** cada estudiante muestra una venta rechazada y lee en voz alta el mensaje que vio el vendedor.

**Metacognición:** ¿qué regla del negocio decidiste anticipar en la pantalla y cuál dejaste solo en el backend?

**Proyección:** hasta hoy cualquiera puede registrar o anular ventas. En S10 el backend exigirá identificarse y tener el rol adecuado para cada acción.

## Bibliografía

- Angular. (s. f.). *Angular documentation: Reactive forms (FormArray)*. https://angular.dev/guide/forms/reactive-forms
- Angular. (s. f.). *Angular documentation: Signals and RxJS interop*. https://angular.dev/ecosystem/rxjs-interop
