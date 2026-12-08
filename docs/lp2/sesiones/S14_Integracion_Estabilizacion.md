# S14 - Integración y estabilización

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando cada módulo funciona por separado, todavía falta probar que funcionan juntos, con el volumen real de datos y con varias personas usando el sistema. Un listado que respondía al instante con diez filas puede tardar segundos con cien mil; una regla que se cumplía en una pantalla puede romperse en otra; y cuando algo sale mal, alguien preguntará quién hizo el cambio. En esta sesión pagas la deuda que deja el crecimiento: limitas los listados, registras quién hace cada operación, pruebas el flujo completo de punta a punta y estabilizas lo que encuentres.

### 1.2 Índice

1. Paginación de listados con alto volumen.
2. Integración funcional de módulos.
3. Auditoría.
4. Pruebas end-to-end.
5. Corrección de errores y estabilización.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Incorporar** paginación donde el volumen la justifique, **integrar** los módulos con auditoría de las operaciones y **ejecutar** pruebas end-to-end hasta estabilizar el flujo principal.

### 1.4 Producto de sesión

`GET /api/v1/ventas/buscar` paginado con `Pagina<VentaResumen>` y un tamaño máximo; el listado sin límite `GET /api/v1/ventas` retirado; la consulta de ventas de la SPA con controles **Anterior** y **Siguiente**; auditoría con Spring Data JPA (`CREADO_POR`, `MODIFICADO_POR`, `MODIFICADO_EN`) tomada del usuario del token; `FlujoVentaE2ETest` que recorre catálogo, venta, rechazo por stock y anulación con tres roles; y la bitácora de estabilización con los hallazgos corregidos.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener DEV funcionando como en S13, con las ventas de prueba de BD2 (S4 y S10). Leer el caso de 1.6. | Guías de S5, S9 y S13, y esta guía. |
| Clase presencial | La estabilización se construye por incrementos: el docente mide y corrige en vivo cada hallazgo y cada estudiante lo replica y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la prueba end-to-end en verde y de la bitácora de estabilización. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la consulta que funcionaba hasta que llegaron los datos

Un sistema de ventas pasó todas sus pruebas con veinte registros. Al año, la pantalla de consulta pedía todas las ventas de una vez: el servidor tardaba varios segundos, el navegador se congelaba y, en horas punta, la base dejaba esperando al registro de ventas. El mismo mes, una venta apareció anulada y nadie pudo decir quién la anuló.

**Activación de conocimientos previos**

En BD2 S4 cargaste 100 000 ventas en la misma base que usa el backend: ¿qué devolvería hoy `GET /api/v1/ventas`?

**Comprensión**

¿Qué tendría que cambiar en la API y en la pantalla para que la consulta responda igual de rápido con un millón de ventas, y qué dato faltaba para saber quién anuló la venta?

### 1.7 Ubicación en el curso

- Unidad: U3 - Proyecto Integrador Full-Stack.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Avance del producto en esta sesión: aplicación integrada, auditada y estabilizada con prueba end-to-end.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Optimización y producción"] --> B["S14: Integración y estabilización"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Flujo principal integrado y auditado**

```mermaid
flowchart TB
    ADM["admin1: crea categoría y producto"] --> CAT["Módulo catalogo"]
    VEN["vendedor1: registra la venta"] --> VTA["Módulo ventas"]
    VTA -->|"descuenta stock"| CAT
    VTA --> AUD["Auditoría JPA: CREADO_POR = vendedor1"]
    SUP["supervisor1: anula la venta"] --> VTA
    VTA -->|"repone stock"| CAT
    VTA --> AUD2["Auditoría JPA: MODIFICADO_POR = supervisor1"]
    CON["Consulta paginada: 20 ventas por página"] --> VTA
    E2E["FlujoVentaE2ETest recorre todo el flujo"] -.-> ADM
```

Lectura del diagrama: tres roles recorren el flujo principal y cruzan los dos módulos. Cada cambio sobre la venta queda firmado con el usuario del token, sin que el código del caso de uso lo pida. La consulta ya no trae todas las ventas, sino una página. Una sola prueba recorre el flujo entero para detectar cualquier ruptura entre módulos.

### 2.2 Paginación de listados con alto volumen

La **paginación** divide un listado en **páginas** de tamaño fijo: el cliente pide una página y recibe sus filas junto con el total de filas y de páginas. En la base, solo se leen las filas de esa página (`OFFSET ... FETCH NEXT ... ROWS ONLY` en Oracle) más una consulta de conteo. El servidor debe fijar un **tamaño máximo**, porque un cliente que pida `tamanio=1000000` vuelve al problema original.

**Tabla 2. Cuándo paginar**

| Listado | Crece sin límite | Decisión |
|---|---|---|
| Ventas | Sí, cada día | Paginar con tamaño máximo |
| Productos | Lentamente | Paginar cuando supere unos cientos |
| Categorías | No | Sin paginar |

### 2.3 Integración funcional de módulos

La **integración funcional** verifica que los módulos cumplan juntos un proceso de negocio completo: en BomERP, que una venta descuente el stock del catálogo, que un rechazo no deje cambios a medias y que una anulación lo reponga. Cada módulo puede tener sus pruebas en verde y el proceso fallar en la unión.

### 2.4 Auditoría

La **auditoría** registra quién hizo cada operación y cuándo. Spring Data JPA la automatiza: `@CreatedBy`, `@LastModifiedBy` y `@LastModifiedDate` se llenan solos al guardar, a partir de un `AuditorAware` que dice quién es el usuario actual. En BomERP, ese usuario sale del claim `preferred_username` del token de Keycloak.

### 2.5 Pruebas end-to-end

Una **prueba end-to-end** (de extremo a extremo) recorre el sistema completo, sin simulados entre capas: controlador, seguridad, servicio, repositorio y base de datos reales. Con `@SpringBootTest` y `MockMvc`, la petición atraviesa toda la aplicación; solo el token se simula con `jwt()`, porque Keycloak no es parte de lo que se prueba.

**Tabla 3. Pruebas del proyecto**

| Tipo | Ejemplo | Qué es real | Qué se simula |
|---|---|---|---|
| Controlador | `VentaControllerTest` | Controlador y seguridad | Servicio |
| End-to-end | `FlujoVentaE2ETest` | Todo el backend y la base | Solo el token |

### 2.6 Corrección de errores y estabilización

**Estabilizar** es buscar fallas con intención, corregirlas y dejar una prueba que impida que vuelvan (**prueba de no regresión**). La **bitácora de estabilización** registra cada hallazgo con su causa, su corrección y su evidencia.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** integración y estabilización guiadas del flujo principal de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar el flujo de venta listo para el volumen real y para responder quién hizo cada cambio, con una prueba que lo garantice.

**Orientaciones metodológicas:** se construye por incrementos pequeños: medir, corregir y volver a medir. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Medir el listado sin límite.
- **3.3** Paginar la búsqueda de ventas.
- **3.4** Paginar la consulta en la SPA.
- **3.5** Agregar las columnas de auditoría.
- **3.6** Registrar quién crea y modifica cada venta.
- **3.7** Mostrar la auditoría en la SPA.
- **3.8** Probar el flujo de extremo a extremo.
- **3.9** Verificar la integración y cerrar la bitácora.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S13, no desde su propio avance individual.

```powershell
git clone --branch s13-optimizacion-produccion https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Levanta DEV (`docker compose -f compose-dev.yml up -d`, backend y `ng serve`) y confirma que `bomerp-redis-dev` está en ejecución.

**Producto del paso:** inicias sesión en `http://localhost:4200` y la consulta de ventas responde.

### 3.2 Medir el listado sin límite

**Necesidad:** saber cuánto cuesta hoy pedir todas las ventas.

Con la función `Obtener-Token` de S10 (3.9):

```powershell
$admin = Obtener-Token "admin1"
curl.exe -s -o NUL -w "%{http_code} %{size_download} bytes en %{time_total} s`n" http://localhost:8080/api/v1/ventas -H "Authorization: Bearer $admin"
curl.exe -s -o NUL -w "%{http_code} %{size_download} bytes en %{time_total} s`n" "http://localhost:8080/api/v1/ventas/buscar" -H "Authorization: Bearer $admin"
```

**Tabla 4. Medición antes y después de paginar**

| Petición | Antes: bytes y tiempo | Después: bytes y tiempo |
|---|---|---|
| `GET /api/v1/ventas` | Anota | Retirado: anota el código de error que responde |
| `GET /api/v1/ventas/buscar` sin filtros | Anota | Anota (20 ventas) |

**Producto del paso:** la columna "Antes" con tus valores: con las ventas de BD2, las dos peticiones devuelven varios megabytes.

### 3.3 Paginar la búsqueda de ventas

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/dto/Pagina.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import java.util.List;
import org.springframework.data.domain.Page;

public record Pagina<T>(List<T> contenido, int pagina, int tamanio, long totalElementos, int totalPaginas) {

    public static <T> Pagina<T> de(Page<T> page) {
        return new Pagina<>(page.getContent(), page.getNumber(), page.getSize(), page.getTotalElements(), page.getTotalPages());
    }
}
```

`Pagina` es el contrato propio de la API: el controlador no devuelve el `Page` de Spring Data, cuya forma en JSON depende de la versión de la librería.

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/repository/VentaRepository.java`** (reemplaza el método `buscar`, cambia los imports `Sort` por `Page` y `Pageable`, y elimina la sobrescritura de `findAll`)

```java
    @Query(value = """
            select new pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen(v.id, v.fecha, v.estado, v.total, size(v.detalles))
            from Venta v
            where (:estado is null or v.estado = :estado)
              and (:desde is null or v.fecha >= :desde)
              and (:hasta is null or v.fecha < :hasta)
            """,
            countQuery = """
            select count(v) from Venta v
            where (:estado is null or v.estado = :estado)
              and (:desde is null or v.fecha >= :desde)
              and (:hasta is null or v.fecha < :hasta)
            """)
    Page<VentaResumen> buscar(@Param("estado") EstadoVenta estado,
                              @Param("desde") LocalDateTime desde,
                              @Param("hasta") LocalDateTime hasta,
                              Pageable pagina);
```

`countQuery` es la consulta que calcula el total. Se escribe a mano porque Spring Data no puede deducirla de una consulta que construye DTO.

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/service/VentaService.java`** (reemplaza)

```java
package pe.edu.upeu.bomerp.ventas.venta.service;

import java.time.LocalDate;
import pe.edu.upeu.bomerp.ventas.venta.dto.Pagina;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;

public interface VentaService {

    VentaResponse obtener(Long id);

    VentaResponse registrar(VentaRequest request);

    VentaResponse anular(Long id);

    Pagina<VentaResumen> buscar(EstadoVenta estado, LocalDate desde, LocalDate hasta,
                                String ordenarPor, String direccion, int pagina, int tamanio);
}
```

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/service/VentaServiceImpl.java`** (elimina `listar`, agrega los imports `Page`, `PageRequest` y `Pagina`, y reemplaza `buscar`)

```java
    private static final Set<String> CAMPOS_ORDENABLES = Set.of("fecha", "total", "id");
    private static final int TAMANIO_MAXIMO = 100;

    @Override
    @Transactional(readOnly = true)
    public Pagina<VentaResumen> buscar(EstadoVenta estado, LocalDate desde, LocalDate hasta,
                                       String ordenarPor, String direccion, int pagina, int tamanio) {
        if (desde != null && hasta != null && hasta.isBefore(desde)) {
            throw new ParametroInvalidoException("La fecha hasta no puede ser anterior a la fecha desde");
        }
        if (!CAMPOS_ORDENABLES.contains(ordenarPor)) {
            throw new ParametroInvalidoException("No se puede ordenar por: " + ordenarPor);
        }
        if (pagina < 0 || tamanio < 1 || tamanio > TAMANIO_MAXIMO) {
            throw new ParametroInvalidoException("La pagina debe ser 0 o mayor y el tamanio entre 1 y " + TAMANIO_MAXIMO);
        }
        Sort orden = Sort.by("asc".equalsIgnoreCase(direccion) ? Sort.Direction.ASC : Sort.Direction.DESC, ordenarPor);
        Page<VentaResumen> ventas = ventaRepository.buscar(estado,
                desde == null ? null : desde.atStartOfDay(),
                hasta == null ? null : hasta.plusDays(1).atStartOfDay(),
                PageRequest.of(pagina, tamanio, orden));
        log.info("Busqueda de ventas: estado={}, desde={}, hasta={}, pagina={}, total={}",
                estado, desde, hasta, pagina, ventas.getTotalElements());
        return Pagina.de(ventas);
    }
```

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/controller/VentaController.java`** (elimina el método `listar` y reemplaza `buscar`)

```java
    @Operation(summary = "Busca ventas por estado y rango de fechas, con orden y paginación")
    @GetMapping("/buscar")
    public Pagina<VentaResumen> buscar(
            @RequestParam(required = false) EstadoVenta estado,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta,
            @RequestParam(defaultValue = "fecha") String ordenarPor,
            @RequestParam(defaultValue = "desc") String direccion,
            @RequestParam(defaultValue = "0") int pagina,
            @RequestParam(defaultValue = "20") int tamanio) {
        return ventaService.buscar(estado, desde, hasta, ordenarPor, direccion, pagina, tamanio);
    }
```

`GET /api/v1/ventas` se retira porque ninguna pantalla lo usa y devolvía todas las ventas con su detalle; la consulta de una venta sigue en `GET /api/v1/ventas/{id}`.

**Prueba:** reinicia el backend y repite las mediciones de 3.2. Luego:

```powershell
curl.exe -i "http://localhost:8080/api/v1/ventas/buscar?pagina=1&tamanio=5" -H "Authorization: Bearer $admin"
curl.exe -i "http://localhost:8080/api/v1/ventas/buscar?tamanio=500" -H "Authorization: Bearer $admin"
```

**Producto del paso:** la columna "Después" de la Tabla 4; la segunda página trae cinco ventas con `totalElementos` y `totalPaginas`; `tamanio=500` responde `400` con el mensaje del tamaño máximo.

### 3.4 Paginar la consulta en la SPA

**`src/app/features/ventas/venta/venta.model.ts`** (agrega)

```typescript
export interface Pagina<T> {
  contenido: T[];
  pagina: number;
  tamanio: number;
  totalElementos: number;
  totalPaginas: number;
}
```

**`src/app/features/ventas/venta/venta-service.ts`** (agrega `Pagina` al import del modelo y reemplaza el inicio y el retorno de `buscar`)

```typescript
  buscar(filtro: FiltroVentas, pagina: number, tamanio: number): Observable<Pagina<VentaResumen>> {
    let params = new HttpParams().set('pagina', pagina).set('tamanio', tamanio);
```

```typescript
    return this.http.get<Pagina<VentaResumen>>(`${this.url}/buscar`, { params });
```

**`src/app/features/ventas/venta/venta-consulta.ts`** (agrega las señales después de `ventas` y reemplaza el inicio de `buscar`)

```typescript
  protected readonly pagina = signal(0);
  protected readonly totalPaginas = signal(0);
  protected readonly totalElementos = signal(0);
  private readonly tamanio = 20;
```

```typescript
  protected buscar(pagina = 0): void {
    this.error.set(null);
    this.detalle.set(null);
    const filtro = this.filtro.getRawValue();
    this.ventaService.buscar(filtro, pagina, this.tamanio).subscribe({
      next: (datos) => {
        this.ventas.set(datos.contenido);
        this.pagina.set(datos.pagina);
        this.totalPaginas.set(datos.totalPaginas);
        this.totalElementos.set(datos.totalElementos);
      },
```

En `anular`, cambia `next: () => this.buscar(),` por `next: () => this.buscar(this.pagina()),` para quedarte en la misma página.

**`src/app/features/ventas/venta/venta-consulta.html`** (agrega después de la tabla de ventas)

```html
@if (totalPaginas() > 1) {
  <p class="paginacion">
    <button type="button" [disabled]="pagina() === 0" (click)="buscar(pagina() - 1)">Anterior</button>
    Página {{ pagina() + 1 }} de {{ totalPaginas() }} ({{ totalElementos() }} ventas)
    <button type="button" [disabled]="pagina() + 1 >= totalPaginas()" (click)="buscar(pagina() + 1)">Siguiente</button>
  </p>
}
```

**Prueba:** borra las fechas del filtro y busca.

**Producto del paso:** la tabla muestra 20 ventas con "Página 1 de ..." y el total; **Siguiente** y **Anterior** cambian de página, y en Network cada petición pesa unos pocos kilobytes.

**Error frecuente:** después de buscar con otro filtro, la tabla queda en la página 7 de un resultado que solo tiene 2. El botón **Buscar** llama a `buscar()` sin argumento, que empieza en la página 0; si lo enlazaste a `buscar(pagina())`, cada filtro nuevo hereda la página anterior.

### 3.5 Agregar las columnas de auditoría

**Necesidad:** un lugar en la tabla para guardar quién registró y quién modificó por última vez cada venta.

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
ALTER TABLE BOM_VENTAS.VENTAS ADD (
    CREADO_POR VARCHAR2(60),
    MODIFICADO_POR VARCHAR2(60),
    MODIFICADO_EN TIMESTAMP
);
EXIT;
```

Las columnas aceptan nulos porque las ventas ya existentes no tienen ese dato.

**`lp2/bomerp-backend/db/init/01_esquema.sql`** (agrega, dentro de `CREATE TABLE BOM_VENTAS.VENTAS`, después de `TOTAL`)

```sql
    CREADO_POR VARCHAR2(60),
    MODIFICADO_POR VARCHAR2(60),
    MODIFICADO_EN TIMESTAMP,
```

El script solo corre cuando la base de producción nace. Si `bomerp-oracle-prod` ya existe, aplícale el mismo `ALTER TABLE` con `docker exec -it bomerp-oracle-prod sqlplus system@localhost:1521/FREEPDB1` (la clave es `ORACLE_PASSWORD` de tu `.env`) antes de reconstruir el backend de producción.

**Producto del paso:** `DESC BOM_VENTAS.VENTAS` muestra las tres columnas nuevas, y el script de producción las incluye.

**Error frecuente:** el backend de producción no arranca con `Schema-validation: missing column [creado_por] in table [bom_ventas.ventas]`. Se agregó la columna en DEV y en el script, pero no en la base de producción que ya existía.

### 3.6 Registrar quién crea y modifica cada venta

**`src/main/java/pe/edu/upeu/bomerp/AuditoriaConfig.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import java.util.Optional;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.domain.AuditorAware;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationToken;

@Configuration
@EnableJpaAuditing(auditorAwareRef = "usuarioActual")
public class AuditoriaConfig {

    @Bean
    public AuditorAware<String> usuarioActual() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
                .filter(Authentication::isAuthenticated)
                .map(AuditoriaConfig::nombreDelUsuario);
    }

    private static String nombreDelUsuario(Authentication autenticacion) {
        if (autenticacion instanceof JwtAuthenticationToken token
                && token.getToken().hasClaim("preferred_username")) {
            return token.getToken().getClaimAsString("preferred_username");
        }
        return autenticacion.getName();
    }
}
```

`@EnableJpaAuditing` va en su propia clase por la misma razón que `@EnableCaching` en S13: las pruebas `@WebMvcTest` no cargan JPA y fallarían si la anotación estuviera en `BomerpBackendApplication`. El nombre sale de `preferred_username` (`vendedor1`), más legible que `sub`, que es un identificador interno de Keycloak.

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/entity/Venta.java`** (agrega `@EntityListeners(AuditingEntityListener.class)` sobre `@Table`, los imports y los campos antes de `detalles`)

```java
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
```

```java
    @CreatedBy
    @Column(name = "CREADO_POR", length = 60, updatable = false)
    private String creadoPor;

    @LastModifiedBy
    @Column(name = "MODIFICADO_POR", length = 60)
    private String modificadoPor;

    @LastModifiedDate
    @Column(name = "MODIFICADO_EN")
    private LocalDateTime modificadoEn;
```

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/dto/VentaResponse.java`** (agrega después de `total`)

```java
    private String creadoPor;
    private String modificadoPor;
    private LocalDateTime modificadoEn;
```

MapStruct los copia solo, porque tienen el mismo nombre en la entidad y en el DTO.

**`src/main/java/pe/edu/upeu/bomerp/ventas/venta/service/VentaServiceImpl.java`** (reemplaza el final de `anular`)

```java
        venta.setEstado(EstadoVenta.ANULADA);
        Venta anulada = ventaRepository.saveAndFlush(venta);
        log.info("Venta anulada: id={}, por={}", id, anulada.getModificadoPor());
        return ventaMapper.toResponse(anulada);
```

**Prueba:** registra una venta con `vendedor1` y anúlala con `supervisor1` desde la SPA; luego consulta `GET /api/v1/ventas/{id}`.

**Producto del paso:** la respuesta muestra `"creadoPor":"vendedor1"` y `"modificadoPor":"supervisor1"` con la hora de la anulación.

**Error frecuente:** la respuesta de `anular` muestra `modificadoPor` con el usuario que registró la venta, aunque en la base queda el supervisor. Los campos de auditoría se llenan cuando Hibernate envía el `UPDATE` (al hacer *flush*), que normalmente ocurre al terminar la transacción, después de armar la respuesta. `saveAndFlush` envía el cambio antes de mapear.

### 3.7 Mostrar la auditoría en la SPA

**`src/app/features/ventas/venta/venta.model.ts`** (agrega en `Venta`, después de `total`)

```typescript
  creadoPor: string | null;
  modificadoPor: string | null;
  modificadoEn: string | null;
```

**`src/app/features/ventas/venta/venta-consulta.html`** (agrega después del título del detalle)

```html
  <p>
    Registrada por {{ venta.creadoPor ?? 'sin dato' }}.
    Último cambio: {{ venta.modificadoPor ?? 'sin dato' }}, {{ venta.modificadoEn | date: 'dd/MM/yyyy HH:mm' }}.
  </p>
```

**Producto del paso:** el detalle de una venta nueva muestra quién la registró; el de una venta de prueba de BD2 muestra "sin dato".

### 3.8 Probar el flujo de extremo a extremo

**Necesidad:** una prueba que recorra el flujo principal con los tres roles y detecte cualquier ruptura entre módulos.

**`src/test/java/pe/edu/upeu/bomerp/FlujoVentaE2ETest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import com.jayway.jsonpath.JsonPath;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.request.MockHttpServletRequestBuilder;

@SpringBootTest
@AutoConfigureMockMvc
class FlujoVentaE2ETest {

    @Autowired
    private MockMvc mockMvc;

    private static MockHttpServletRequestBuilder como(String usuario, String rol, MockHttpServletRequestBuilder peticion) {
        return peticion.with(jwt()
                .jwt(token -> token.claim("preferred_username", usuario))
                .authorities(new SimpleGrantedAuthority("ROLE_" + rol)));
    }

    private Integer crear(String usuario, String rol, String url, String json) throws Exception {
        String respuesta = mockMvc.perform(como(usuario, rol, post(url))
                        .contentType(MediaType.APPLICATION_JSON).content(json))
                .andExpect(status().isCreated())
                .andReturn().getResponse().getContentAsString();
        return JsonPath.read(respuesta, "$.id");
    }

    @Test
    void registrarYAnularUnaVentaMantieneElStockYDejaAuditoria() throws Exception {
        String sufijo = String.valueOf(System.nanoTime());
        Integer categoriaId = crear("admin1", "ADMIN", "/api/v1/categorias",
                "{\"nombre\": \"E2E " + sufijo + "\", \"descripcion\": \"Prueba\"}");
        Integer productoId = crear("admin1", "ADMIN", "/api/v1/productos",
                "{\"nombre\": \"Producto E2E\", \"precio\": 10.00, \"stock\": 5, \"categoriaId\": " + categoriaId + "}");

        Integer ventaId = crear("vendedor1", "VENDEDOR", "/api/v1/ventas",
                "{\"detalles\": [{\"productoId\": " + productoId + ", \"cantidad\": 2}]}");
        mockMvc.perform(como("vendedor1", "VENDEDOR", get("/api/v1/productos/" + productoId)))
                .andExpect(jsonPath("$.stock").value(3));

        mockMvc.perform(como("vendedor1", "VENDEDOR", post("/api/v1/ventas"))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"detalles\": [{\"productoId\": " + productoId + ", \"cantidad\": 10}]}"))
                .andExpect(status().isConflict());
        mockMvc.perform(como("vendedor1", "VENDEDOR", get("/api/v1/productos/" + productoId)))
                .andExpect(jsonPath("$.stock").value(3));

        mockMvc.perform(como("supervisor1", "SUPERVISOR", patch("/api/v1/ventas/" + ventaId + "/anular")))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.estado").value("ANULADA"))
                .andExpect(jsonPath("$.creadoPor").value("vendedor1"))
                .andExpect(jsonPath("$.modificadoPor").value("supervisor1"));
        mockMvc.perform(como("vendedor1", "VENDEDOR", get("/api/v1/productos/" + productoId)))
                .andExpect(jsonPath("$.stock").value(5));

        mockMvc.perform(como("supervisor1", "SUPERVISOR", patch("/api/v1/ventas/" + ventaId + "/anular")))
                .andExpect(status().isConflict());
    }

    @Test
    void laBusquedaDeVentasEstaPaginada() throws Exception {
        mockMvc.perform(como("supervisor1", "SUPERVISOR", get("/api/v1/ventas/buscar"))
                        .param("pagina", "0").param("tamanio", "5"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.pagina").value(0))
                .andExpect(jsonPath("$.tamanio").value(5))
                .andExpect(jsonPath("$.contenido.length()").value(org.hamcrest.Matchers.lessThanOrEqualTo(5)));

        mockMvc.perform(como("supervisor1", "SUPERVISOR", get("/api/v1/ventas/buscar"))
                        .param("tamanio", "500"))
                .andExpect(status().isBadRequest());
    }
}
```

La prueba arranca la aplicación completa con el perfil `dev`: usa Oracle y Redis de DEV, que deben estar levantados. Crea su propia categoría y su propio producto con un nombre único, para no depender del stock que otra persona o una ejecución anterior haya modificado. `jwt()` reemplaza solo la validación del token; lo demás corre de verdad.

```powershell
.\mvnw.cmd test
```

**Producto del paso:** todas las pruebas en verde, incluidas las dos de `FlujoVentaE2ETest`.

**Error frecuente:** `FlujoVentaE2ETest` falla con `Failed to load ApplicationContext` y, más abajo, un error de conexión a Oracle o a Redis. La prueba end-to-end necesita la infraestructura de DEV: levanta `compose-dev.yml` y vuelve a ejecutar.

### 3.9 Verificar la integración y cerrar la bitácora

Recorre en la SPA el flujo de la Figura 2 con los tres usuarios, en ventanas privadas distintas.

**Tabla 5. Verificación de la integración funcional**

| Paso | Usuario | Resultado esperado |
|---|---|---|
| Crear categoría y producto | `admin1` | `201`; la categoría aparece de inmediato en la lista (caché invalidada) |
| Registrar venta | `vendedor1` | El stock baja |
| Registrar venta sin stock suficiente | `vendedor1` | Mensaje del backend; el stock no cambia |
| Consultar ventas sin filtros | `supervisor1` | Página 1 de varias, 20 filas |
| Anular venta | `supervisor1` | El stock vuelve; el detalle muestra quién anuló |
| Anular de nuevo | `supervisor1` | Mensaje "ya esta anulada" |

**Tabla 6. Bitácora de estabilización**

| N.º | Hallazgo | Causa | Corrección | Evidencia de no regresión |
|---|---|---|---|---|
| 1 | La consulta de ventas devolvía megabytes | Listados sin paginar sobre 100 000 ventas | Paginación con tamaño máximo; `GET /ventas` retirado | `laBusquedaDeVentasEstaPaginada` |
| 2 | No se sabía quién anuló una venta | Sin auditoría | Auditoría JPA con el usuario del token | `registrarYAnular...`: `modificadoPor` |
| 3 | `anular` devolvía el auditor anterior | Auditoría aplicada al hacer *flush* | `saveAndFlush` antes de mapear | `registrarYAnular...`: `modificadoPor` |
| 4 | Tu hallazgo | | | |

**Producto del paso:** la Tabla 5 completa y al menos un hallazgo propio en la Tabla 6.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Pagina `GET /api/v1/productos` y su pantalla con el mismo contrato `Pagina`.
2. Agrega auditoría a `Producto` y muestra quién cambió el precio por última vez.
3. Agrega a `FlujoVentaE2ETest` el caso de un vendedor que intenta anular (`403`).

### 3.10 Documentar y subir el avance

Agrega al `README.md` las Tablas 4, 5 y 6. Reconstruye producción para llevar los cambios: en `lp2/bomerp-backend`, `docker compose up -d --build`; en `lp2/bomerp-frontend`, lo mismo.

```powershell
git add .
git commit -m "S14: paginacion, auditoria JPA, prueba end-to-end y bitacora de estabilizacion"
git tag s14
git push origin main --tags
```

**Producto del paso:** repositorio con la etiqueta `s14` y producción actualizada.

**Evidencia de aprendizaje:** medición antes y después de paginar, consulta paginada en la SPA, auditoría con el usuario del token, prueba end-to-end en verde y la bitácora de estabilización.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Integra y estabiliza **tu proyecto**.

1. Mide tus listados con el volumen de prueba de BD2 y pagina el que lo justifique, con tamaño máximo.
2. Pagina la pantalla correspondiente de tu SPA.
3. Agrega auditoría a tu entidad transaccional y muéstrala en la SPA.
4. Escribe una prueba end-to-end de tu flujo principal con al menos dos roles y un caso de rechazo.
5. Recorre la integración funcional y registra al menos tres hallazgos en tu bitácora.

### 4.2 Propósito

Demostrar que puedes llevar tu sistema del funcionamiento por módulos a un flujo integrado, auditado y estable con datos reales, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S14_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las mediciones, del código, de la prueba end-to-end y de la SPA, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado, que también figure en tu bitácora.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué falla encontró tu prueba end-to-end que las pruebas de controlador no podían encontrar? ¿Qué listado de tu proyecto no necesitó paginación y por qué?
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
- La paginación se justifica con una medición antes y después y tiene tamaño máximo.
- La SPA navega entre páginas con el total visible.
- La auditoría registra el usuario del token y se muestra en la SPA.
- La prueba end-to-end recorre el flujo principal con dos roles y un rechazo, y está en verde.
- La bitácora tiene al menos tres hallazgos con su prueba de no regresión.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué el servidor fija un tamaño máximo de página?
2. ¿Para qué sirve `countQuery` en la búsqueda paginada?
3. ¿De dónde sale el valor de `CREADO_POR` y por qué hizo falta `saveAndFlush`?
4. ¿Qué es real y qué se simula en `FlujoVentaE2ETest`?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Paginación con alto volumen* | 25 | Medición antes y después, tamaño máximo y SPA paginada. | Paginación sin medición o sin tamaño máximo. | Solo en el backend. | Sin paginación. | |
| 2. Auditoría* | 25 | Usuario del token registrado al crear y modificar, visible en la SPA. | Auditoría sin mostrar en la SPA. | Auditoría manual parcial. | Sin auditoría. | |
| 3. Pruebas end-to-end* | 25 | Flujo principal con dos o más roles y un rechazo, en verde. | Flujo sin rechazo o con un solo rol. | Prueba que no recorre el flujo completo. | Sin prueba end-to-end. | |
| 4. Integración y estabilización* | 25 | Verificación funcional completa y bitácora con tres hallazgos y su no regresión. | Bitácora sin pruebas de no regresión. | Verificación sin bitácora. | Sin verificación. | |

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

**Resumen breve:** limitaste los listados al volumen real, firmaste cada operación con el usuario que la hizo, recorriste el flujo completo con una sola prueba y dejaste registrado cada error corregido.

**Dinámica participativa:** cada estudiante lee un hallazgo de su bitácora y la prueba que impide que vuelva.

**Metacognición:** ¿qué falla de tu proyecto solo apareció cuando probaste con varios roles o con muchos datos?

**Proyección:** en S15 presentarás la demostración funcional y sustentarás técnicamente el Proyecto Integrador Full-Stack.

## Bibliografía

- Spring. (s. f.). *Spring Data JPA reference: Auditing*. https://docs.spring.io/spring-data/jpa/reference/auditing.html
- Spring. (s. f.). *Spring Data JPA reference: Paging and sorting*. https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html
- Spring. (s. f.). *Spring Security reference: Testing OAuth 2.0 with jwt()*. https://docs.spring.io/spring-security/reference/servlet/test/mockmvc/oauth2.html
