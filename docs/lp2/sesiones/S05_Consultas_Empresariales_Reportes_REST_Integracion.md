# S5 - Consultas empresariales, reportes REST e integración con el futuro frontend

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Registrar operaciones es la mitad del valor de un sistema; la otra mitad es poder preguntarle cosas: qué se vendió esta semana, qué se anuló, qué producto sale más. Esas respuestas deben llegar rápidas, con solo los datos necesarios, y desde la pantalla que el usuario abra en su navegador. En esta sesión construyes las consultas y los reportes del negocio y preparas el backend para que la futura aplicación web pueda consumirlo.

### 1.2 Índice

1. Búsquedas y filtros combinados.
2. Ordenamiento.
3. Proyecciones y DTO de reporte.
4. Agregaciones.
5. Trazabilidad, logs y configuración CORS.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** consultas y reportes REST sobre la información de la operación cabecera–detalle, con filtros combinados, ordenamiento controlado, proyecciones y agregaciones, y configurar CORS para el futuro frontend.

### 1.4 Producto de sesión

`GET /api/v1/ventas/buscar` con filtros opcionales por estado y fechas y orden por campos permitidos; `GET /api/v1/ventas/reportes/por-estado` y `/mas-vendidos` con agregaciones JPQL; DTO de proyección `VentaResumen`, `VentaPorEstado` y `ProductoVendido`; errores `400` uniformes para parámetros; logs de cada consulta; CORS habilitado para `http://localhost:4200`; y pruebas en verde. Sin paginación.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener la operación de venta de S4 funcionando y sus pruebas en verde. Leer el caso de 1.6. | Guía de S4 y esta guía. |
| Clase presencial | Las consultas se construyen por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.11 de esta guía. |
| Evaluación formativa | Revisión de una búsqueda con filtros combinados, un reporte agregado y una petición CORS aceptada y otra rechazada. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el reporte que traía todo

Para saber cuánto se vendió por estado, la aplicación pedía todas las ventas con sus detalles y sumaba en el navegador. Con mil ventas funcionaba; con cien mil, la pantalla se congelaba y el servidor enviaba megabytes que nadie leía. Cuando por fin quisieron mostrarlo en la nueva aplicación web, el navegador bloqueó las peticiones con un error de CORS que nadie entendía.

**Activación de conocimientos previos**

En BD2 S4 comparaste una consulta con `TO_CHAR(FECHA, ...)` y otra con un rango de fechas: ¿por qué la segunda es mejor?

**Comprensión**

¿Dónde debió hacerse la suma por estado y qué debía viajar por la red?

### 1.7 Ubicación en el curso

- Unidad: U1 - Backend REST empresarial.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción.
- Producto de unidad: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.
- Avance del producto en esta sesión: consultas y reportes de ventas, y backend listo para la SPA.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Backend base"] --> B["S2: CRUD de Producto"] --> C["S3: Objetos relacionados"] --> D["S4: Cabecera–detalle"] --> E["S5: Consultas y CORS"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Consultas y reportes del módulo `ventas`**

```mermaid
flowchart TB
    SPA["Navegador: futura SPA en localhost:4200"] -->|"GET con Origin"| CORS["CorsConfig: ¿origen permitido?"]
    CORS --> VC["VentaController: /buscar"]
    CORS --> RC["ReporteVentaController: /reportes"]
    VC --> VS["VentaServiceImpl.buscar: valida y ordena"]
    RC --> RS["ReporteVentaServiceImpl: valida rangos"]
    VS --> VR["VentaRepository: JPQL con proyección"]
    RS --> VR
    VR --> DB[("BOM_VENTAS: la base filtra, agrupa y suma")]
```

Lectura del diagrama: la base hace el trabajo pesado (filtrar, agrupar, sumar) y devuelve solo lo que la pantalla necesita, en DTO pensados para cada consulta. Los reportes viven en su propio servicio, separado del que registra ventas. Antes de llegar a los controladores, CORS decide si el navegador puede leer la respuesta.

### 2.2 Búsquedas y filtros combinados

Un **filtro combinado** acepta varios criterios opcionales: si el cliente envía el estado, se filtra por estado; si no, se ignora. En JPQL (Jakarta Persistence Query Language) cada criterio opcional se escribe como `(:valor is null or campo = :valor)`. Las fechas se filtran como **rango semiabierto**, `fecha >= desde and fecha < hasta`, la misma práctica que BD2 S4 recomendó para que Oracle estime bien y pueda usar índices.

### 2.3 Ordenamiento

`Sort` de Spring Data agrega el `order by` a la consulta. Ordenar por un campo que envía el cliente exige una **lista blanca**: solo se aceptan campos conocidos (`fecha`, `total`, `id`). Así nadie puede pedir un orden sobre un campo interno o inexistente.

### 2.4 Proyecciones y DTO de reporte

Una **proyección** pide a la base solo las columnas que se van a mostrar. Con `select new ...VentaResumen(...)`, JPQL construye el DTO directamente desde la consulta: no carga entidades ni detalles completos. Cada consulta tiene su DTO de reporte: `VentaResumen` para la búsqueda, `VentaPorEstado` y `ProductoVendido` para los reportes.

### 2.5 Agregaciones

Una **agregación** resume muchas filas en una: `count`, `sum`, `avg`, `min`, `max` con `group by`. Hacerla en la base es órdenes de magnitud más eficiente que traer las filas y sumar en Java o en el navegador. `Limit` de Spring Data recorta el resultado a los N primeros, sin convertirlo en paginación.

### 2.6 Trazabilidad, logs y configuración CORS

Cada consulta deja una línea de log con sus parámetros y la cantidad de resultados, y sigue llevando el `X-Trace-ID` de S2.

**CORS** (Cross-Origin Resource Sharing) es una regla del **navegador**: una página cargada desde `http://localhost:4200` no puede leer respuestas de `http://localhost:8080` salvo que el servidor lo autorice con cabeceras `Access-Control-Allow-*`. Antes de un `POST` o `PUT`, el navegador envía una petición previa `OPTIONS` (*preflight*) para preguntar si se permite. CORS **no** es seguridad del servidor: `curl` o Postman ignoran estas cabeceras; solo protege a los usuarios del navegador.

**Tabla 2. Contrato de consultas y reportes**

| Método y ruta | Parámetros | Éxito | Error |
|---|---|---:|---|
| `GET /api/v1/ventas/buscar` | `estado`, `desde`, `hasta` (opcionales); `ordenarPor`, `direccion` | 200 | 400 |
| `GET /api/v1/ventas/reportes/por-estado` | `desde`, `hasta` (obligatorios) | 200 | 400 |
| `GET /api/v1/ventas/reportes/mas-vendidos` | `desde`, `hasta`, `limite` (1 a 50) | 200 | 400 |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de las consultas y reportes de ventas y de la configuración CORS (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar el backend listo para que la SPA de U2 muestre listados, filtros y reportes.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Preparar los errores de parámetros.
- **3.3** Definir la proyección de la búsqueda.
- **3.4** Buscar ventas con filtros combinados y orden.
- **3.5** Probar los filtros y el orden.
- **3.6** Resumir las ventas por estado.
- **3.7** Listar los productos más vendidos.
- **3.8** Configurar CORS para el futuro frontend.
- **3.9** Probar CORS.
- **3.10** Probar los reportes.
- **3.11** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S4, no desde su propio avance individual.

```powershell
git clone --branch s04-cabecera-detalle https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Levanta el backend y registra datos para consultar: dos ventas, y anula la segunda.

```powershell
@{ detalles = @(@{ productoId = 1; cantidad = 2 }, @{ productoId = 2; cantidad = 3 }) } | ConvertTo-Json -Depth 3 | Set-Content $env:TEMP\venta1.json
@{ detalles = @(@{ productoId = 2; cantidad = 1 }) } | ConvertTo-Json -Depth 3 | Set-Content $env:TEMP\venta2.json
curl.exe -s -X POST http://localhost:8080/api/v1/ventas -H "Content-Type: application/json" -d "@$env:TEMP\venta1.json"
curl.exe -s -X POST http://localhost:8080/api/v1/ventas -H "Content-Type: application/json" -d "@$env:TEMP\venta2.json"
```

Anula la venta que acabas de registrar (usa su `id`):

```powershell
curl.exe -i -X PATCH http://localhost:8080/api/v1/ventas/2/anular
```

**Producto del paso:** al menos una venta `REGISTRADA` y una `ANULADA` del día de hoy.

### 3.2 Preparar los errores de parámetros

**Necesidad:** que un parámetro de consulta inválido, de tipo equivocado o faltante responda `400` con el mismo formato que los demás errores.

**`exception/ParametroInvalidoException.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.exception;

public class ParametroInvalidoException extends RuntimeException {

    public ParametroInvalidoException(String mensaje) {
        super(mensaje);
    }
}
```

**`exception/GlobalExceptionHandler.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;
import org.springframework.web.bind.MissingServletRequestParameterException;
```

Dentro de la clase:

```java
    @ExceptionHandler(ParametroInvalidoException.class)
    public ResponseEntity<Map<String, Object>> handleParametro(ParametroInvalidoException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Bad Request");
        body.put("message", ex.getMessage());
        return ResponseEntity.badRequest().body(body);
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<Map<String, Object>> handleTipo(MethodArgumentTypeMismatchException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Bad Request");
        body.put("message", "Valor invalido para el parametro " + ex.getName() + ": " + ex.getValue());
        return ResponseEntity.badRequest().body(body);
    }

    @ExceptionHandler(MissingServletRequestParameterException.class)
    public ResponseEntity<Map<String, Object>> handleFaltante(MissingServletRequestParameterException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Bad Request");
        body.put("message", "Falta el parametro obligatorio: " + ex.getParameterName());
        return ResponseEntity.badRequest().body(body);
    }
```

**Tabla 3. Errores de parámetros**

| Situación | Excepción | Ejemplo |
|---|---|---|
| Regla del negocio sobre un parámetro | `ParametroInvalidoException` | `hasta` anterior a `desde` |
| Tipo equivocado | `MethodArgumentTypeMismatchException` | `estado=XYZ` |
| Parámetro obligatorio ausente | `MissingServletRequestParameterException` | Reporte sin `desde` |

**Producto del paso:** el proyecto compila.

### 3.3 Definir la proyección de la búsqueda

**Necesidad:** una búsqueda que devuelva solo lo que el listado muestra, sin cargar los detalles completos.

**`ventas/venta/dto/VentaResumen.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class VentaResumen {

    private Long id;
    private LocalDateTime fecha;
    private EstadoVenta estado;
    private BigDecimal total;
    private Integer lineas;
}
```

El orden y los tipos de los campos importan: JPQL llama al constructor que genera `@AllArgsConstructor` con los valores de la consulta, en ese mismo orden.

**Producto del paso:** `VentaResumen` compilando.

### 3.4 Buscar ventas con filtros combinados y orden

**`ventas/venta/repository/VentaRepository.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.time.LocalDateTime;
import org.springframework.data.domain.Sort;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;
```

Dentro de la interfaz:

```java
    @Query("""
            select new pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen(v.id, v.fecha, v.estado, v.total, size(v.detalles))
            from Venta v
            where (:estado is null or v.estado = :estado)
              and (:desde is null or v.fecha >= :desde)
              and (:hasta is null or v.fecha < :hasta)
            """)
    List<VentaResumen> buscar(@Param("estado") EstadoVenta estado,
                              @Param("desde") LocalDateTime desde,
                              @Param("hasta") LocalDateTime hasta,
                              Sort orden);
```

`size(v.detalles)` cuenta las líneas en la base, sin traerlas. El parámetro `Sort` no aparece en el texto de la consulta: Spring Data agrega el `order by`.

**`ventas/venta/service/VentaService.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.time.LocalDate;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;
```

Dentro de la interfaz:

```java
    List<VentaResumen> buscar(EstadoVenta estado, LocalDate desde, LocalDate hasta, String ordenarPor, String direccion);
```

**`ventas/venta/service/VentaServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.time.LocalDate;
import java.util.Set;
import org.springframework.data.domain.Sort;
import pe.edu.upeu.bomerp.exception.ParametroInvalidoException;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen;
```

Dentro de la clase:

```java
    private static final Set<String> CAMPOS_ORDENABLES = Set.of("fecha", "total", "id");

    @Override
    @Transactional(readOnly = true)
    public List<VentaResumen> buscar(EstadoVenta estado, LocalDate desde, LocalDate hasta, String ordenarPor, String direccion) {
        if (desde != null && hasta != null && hasta.isBefore(desde)) {
            throw new ParametroInvalidoException("La fecha hasta no puede ser anterior a la fecha desde");
        }
        if (!CAMPOS_ORDENABLES.contains(ordenarPor)) {
            throw new ParametroInvalidoException("No se puede ordenar por: " + ordenarPor);
        }
        Sort orden = Sort.by("asc".equalsIgnoreCase(direccion) ? Sort.Direction.ASC : Sort.Direction.DESC, ordenarPor);
        List<VentaResumen> ventas = ventaRepository.buscar(estado,
                desde == null ? null : desde.atStartOfDay(),
                hasta == null ? null : hasta.plusDays(1).atStartOfDay(),
                orden);
        log.info("Busqueda de ventas: estado={}, desde={}, hasta={}, resultados={}", estado, desde, hasta, ventas.size());
        return ventas;
    }
```

El cliente envía fechas sin hora (`2027-04-30`) y piensa en días completos. El servicio las convierte en el rango semiabierto: desde el inicio de `desde` hasta el inicio del día **siguiente** a `hasta`.

**`ventas/venta/controller/VentaController.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.time.LocalDate;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.RequestParam;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResumen;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;
```

Dentro de la clase:

```java
    @Operation(summary = "Busca ventas por estado y rango de fechas, con orden")
    @GetMapping("/buscar")
    public List<VentaResumen> buscar(
            @RequestParam(required = false) EstadoVenta estado,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta,
            @RequestParam(defaultValue = "fecha") String ordenarPor,
            @RequestParam(defaultValue = "desc") String direccion) {
        return ventaService.buscar(estado, desde, hasta, ordenarPor, direccion);
    }
```

**Producto del paso:** el backend reinicia y Swagger muestra `GET /api/v1/ventas/buscar` con sus cinco parámetros.

**Error frecuente:** al arrancar aparece `Cannot set property ... no appropriate constructor in class VentaResumen` o similar. El orden o el tipo de los campos de `VentaResumen` no coincide con el `select new`: `size(...)` devuelve `Integer`.

### 3.5 Probar los filtros y el orden

```powershell
$hoy = Get-Date -Format "yyyy-MM-dd"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/buscar"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/buscar?estado=ANULADA"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/buscar?desde=$hoy&hasta=$hoy&ordenarPor=total&direccion=asc"
curl.exe -i "http://localhost:8080/api/v1/ventas/buscar?estado=XYZ"
curl.exe -i "http://localhost:8080/api/v1/ventas/buscar?ordenarPor=nombre"
```

**Producto del paso:** todas las ventas de la más reciente a la más antigua; solo la anulada con `lineas` 1; las de hoy de menor a mayor total; y dos `400`: "Valor invalido para el parametro estado: XYZ" y "No se puede ordenar por: nombre".

### 3.6 Resumir las ventas por estado

**Necesidad:** cuántas ventas y cuánto monto hay por estado en un rango, calculado en la base.

**`ventas/venta/dto/VentaPorEstado.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import java.math.BigDecimal;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class VentaPorEstado {

    private EstadoVenta estado;
    private Long cantidad;
    private BigDecimal monto;
}
```

**`ventas/venta/repository/VentaRepository.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaPorEstado;
```

Dentro de la interfaz:

```java
    @Query("""
            select new pe.edu.upeu.bomerp.ventas.venta.dto.VentaPorEstado(v.estado, count(v), sum(v.total))
            from Venta v
            where v.fecha >= :desde and v.fecha < :hasta
            group by v.estado
            order by v.estado
            """)
    List<VentaPorEstado> resumirPorEstado(@Param("desde") LocalDateTime desde, @Param("hasta") LocalDateTime hasta);
```

Los reportes tienen su propio servicio: no cambian por las mismas razones que el registro de ventas (ADS S3).

**`ventas/venta/service/ReporteVentaService.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.service;

import java.time.LocalDate;
import java.util.List;
import pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaPorEstado;

public interface ReporteVentaService {

    List<VentaPorEstado> resumirPorEstado(LocalDate desde, LocalDate hasta);

    List<ProductoVendido> masVendidos(LocalDate desde, LocalDate hasta, int limite);
}
```

**`ventas/venta/service/ReporteVentaServiceImpl.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.service;

import java.time.LocalDate;
import java.util.List;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.domain.Limit;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.bomerp.exception.ParametroInvalidoException;
import pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaPorEstado;
import pe.edu.upeu.bomerp.ventas.venta.repository.VentaRepository;

@Slf4j
@Service
@RequiredArgsConstructor
public class ReporteVentaServiceImpl implements ReporteVentaService {

    private final VentaRepository ventaRepository;

    @Override
    @Transactional(readOnly = true)
    public List<VentaPorEstado> resumirPorEstado(LocalDate desde, LocalDate hasta) {
        validarRango(desde, hasta);
        log.info("Reporte de ventas por estado: desde={}, hasta={}", desde, hasta);
        return ventaRepository.resumirPorEstado(desde.atStartOfDay(), hasta.plusDays(1).atStartOfDay());
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProductoVendido> masVendidos(LocalDate desde, LocalDate hasta, int limite) {
        validarRango(desde, hasta);
        if (limite < 1 || limite > 50) {
            throw new ParametroInvalidoException("El limite debe estar entre 1 y 50");
        }
        log.info("Reporte de productos mas vendidos: desde={}, hasta={}, limite={}", desde, hasta, limite);
        return ventaRepository.masVendidos(desde.atStartOfDay(), hasta.plusDays(1).atStartOfDay(), Limit.of(limite));
    }

    private void validarRango(LocalDate desde, LocalDate hasta) {
        if (hasta.isBefore(desde)) {
            throw new ParametroInvalidoException("La fecha hasta no puede ser anterior a la fecha desde");
        }
    }
}
```

El servicio ya declara el segundo reporte, que se completa en 3.7: el proyecto no compila hasta terminar ese paso.

**`ventas/venta/controller/ReporteVentaController.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import java.time.LocalDate;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaPorEstado;
import pe.edu.upeu.bomerp.ventas.venta.service.ReporteVentaService;

@Tag(name = "Reportes de ventas")
@RestController
@RequestMapping("/api/v1/ventas/reportes")
@RequiredArgsConstructor
public class ReporteVentaController {

    private final ReporteVentaService reporteVentaService;

    @Operation(summary = "Cantidad y monto de ventas por estado en un rango de fechas")
    @GetMapping("/por-estado")
    public List<VentaPorEstado> porEstado(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta) {
        return reporteVentaService.resumirPorEstado(desde, hasta);
    }

    @Operation(summary = "Productos más vendidos en un rango de fechas")
    @GetMapping("/mas-vendidos")
    public List<ProductoVendido> masVendidos(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate desde,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate hasta,
            @RequestParam(defaultValue = "5") int limite) {
        return reporteVentaService.masVendidos(desde, hasta, limite);
    }
}
```

**Producto del paso:** las tres clases escritas; se prueban al terminar 3.7.

### 3.7 Listar los productos más vendidos

**Necesidad:** los N productos con más unidades vendidas en un rango, sin contar las ventas anuladas.

**`ventas/venta/dto/ProductoVendido.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import java.math.BigDecimal;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ProductoVendido {

    private Long productoId;
    private String nombreProducto;
    private Long unidades;
    private BigDecimal monto;
}
```

**`ventas/venta/repository/VentaRepository.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.data.domain.Limit;
import pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido;
```

Dentro de la interfaz:

```java
    @Query("""
            select new pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido(d.productoId, d.nombreProducto, sum(d.cantidad), sum(d.subtotal))
            from DetalleVenta d
            where d.venta.estado = pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta.REGISTRADA
              and d.venta.fecha >= :desde and d.venta.fecha < :hasta
            group by d.productoId, d.nombreProducto
            order by sum(d.cantidad) desc
            """)
    List<ProductoVendido> masVendidos(@Param("desde") LocalDateTime desde, @Param("hasta") LocalDateTime hasta, Limit limite);
```

**Prueba:**

```powershell
$hoy = Get-Date -Format "yyyy-MM-dd"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/reportes/por-estado?desde=$hoy&hasta=$hoy"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/reportes/mas-vendidos?desde=$hoy&hasta=$hoy&limite=1"
curl.exe -i "http://localhost:8080/api/v1/ventas/reportes/por-estado?hasta=$hoy"
curl.exe -i "http://localhost:8080/api/v1/ventas/reportes/mas-vendidos?desde=$hoy&hasta=$hoy&limite=0"
```

**Producto del paso:** una fila por estado con su cantidad y monto; el producto más vendido de hoy sin contar la venta anulada; `400` "Falta el parametro obligatorio: desde" y `400` "El limite debe estar entre 1 y 50".

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega al reporte por estado el promedio por venta con `avg(v.total)`.
2. Crea un reporte de ventas por día del rango, con la cantidad y el monto de cada día.
3. Agrega a la búsqueda un filtro opcional `totalMinimo`.

### 3.8 Configurar CORS para el futuro frontend

**Necesidad:** que la SPA que correrá en `http://localhost:4200` pueda consumir la API desde el navegador.

**`CorsConfig.java`** (nuevo, en `pe.edu.upeu.bomerp`)

```java
package pe.edu.upeu.bomerp;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Value("${app.cors.allowed-origins:http://localhost:4200}")
    private String[] origenesPermitidos;

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins(origenesPermitidos)
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE")
                .allowedHeaders("Content-Type", "Authorization", "X-Trace-ID")
                .exposedHeaders("X-Trace-ID")
                .maxAge(3600);
    }
}
```

Los orígenes salen de la configuración, no del código: en producción será otro dominio. Agrégalo a `application-dev.yml`:

```yaml
app:
  cors:
    allowed-origins: http://localhost:4200
```

`exposedHeaders("X-Trace-ID")` permite que la SPA lea el identificador de traza de S2 para reportar errores.

**Producto del paso:** el backend reinicia sin errores.

**Error frecuente:** la consola del navegador muestra `blocked by CORS policy: No 'Access-Control-Allow-Origin' header`. El origen no coincide exactamente: `http://127.0.0.1:4200` y `http://localhost:4200` son orígenes distintos, igual que un puerto diferente.

### 3.9 Probar CORS

**Necesidad:** comprobar lo que hará el navegador. Simula la petición previa (`OPTIONS`) desde el origen permitido y desde otro:

```powershell
curl.exe -i -X OPTIONS http://localhost:8080/api/v1/productos -H "Origin: http://localhost:4200" -H "Access-Control-Request-Method: POST"
curl.exe -i -X OPTIONS http://localhost:8080/api/v1/productos -H "Origin: http://otro-sitio.example" -H "Access-Control-Request-Method: POST"
```

**Producto del paso:** `200` con `Access-Control-Allow-Origin: http://localhost:4200` para el primero, y `403 Invalid CORS request` para el segundo.

### 3.10 Probar los reportes

**`src/test/java/pe/edu/upeu/bomerp/ventas/venta/controller/ReporteVentaControllerTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.controller;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyInt;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.math.BigDecimal;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.exception.ParametroInvalidoException;
import pe.edu.upeu.bomerp.ventas.venta.dto.ProductoVendido;
import pe.edu.upeu.bomerp.ventas.venta.service.ReporteVentaService;

@WebMvcTest(ReporteVentaController.class)
class ReporteVentaControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ReporteVentaService reporteVentaService;

    @Test
    void masVendidosRespondeLaLista() throws Exception {
        when(reporteVentaService.masVendidos(any(), any(), anyInt())).thenReturn(List.of(
                ProductoVendido.builder().productoId(2L).nombreProducto("Mouse optico")
                        .unidades(3L).monto(new BigDecimal("135.00")).build()));

        mockMvc.perform(get("/api/v1/ventas/reportes/mas-vendidos?desde=2027-04-01&hasta=2027-04-30"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].unidades").value(3));
    }

    @Test
    void sinFechaDesdeResponde400() throws Exception {
        mockMvc.perform(get("/api/v1/ventas/reportes/por-estado?hasta=2027-04-30"))
                .andExpect(status().isBadRequest());
    }

    @Test
    void rangoInvertidoResponde400() throws Exception {
        when(reporteVentaService.resumirPorEstado(any(), any()))
                .thenThrow(new ParametroInvalidoException("La fecha hasta no puede ser anterior a la fecha desde"));

        mockMvc.perform(get("/api/v1/ventas/reportes/por-estado?desde=2027-04-30&hasta=2027-04-01"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("La fecha hasta no puede ser anterior a la fecha desde"));
    }
}
```

```powershell
.\mvnw.cmd test
```

**Producto del paso:** `Tests run: 18, Failures: 0` y `BUILD SUCCESS`, con `ModularityTests` en verde.

### 3.11 Documentar y subir el avance

Agrega al `README.md` el contrato de consultas y reportes (Tabla 2) con un ejemplo de cada uno, y la propiedad `app.cors.allowed-origins`. Revisa en `logs/bomerp.log` que cada consulta dejó su línea.

```powershell
git add .
git commit -m "S5: consultas, reportes agregados y CORS"
git tag s05
git push origin main --tags
```

**Producto del paso:** repositorio actualizado con la etiqueta `s05`.

**Evidencia de aprendizaje:** búsqueda con filtros combinados y orden controlado, dos reportes agregados en la base, errores `400` uniformes para parámetros, CORS aceptado y rechazado, y las pruebas en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Construye las consultas y reportes de **la operación de tu proyecto** y prepara tu backend para su frontend.

1. Implementa una búsqueda con al menos dos filtros opcionales y orden por campos permitidos.
2. Devuelve la búsqueda en un DTO de proyección construido en la consulta.
3. Implementa dos reportes agregados, uno de ellos con un top N.
4. Responde `400` con el formato uniforme para parámetros inválidos, de tipo equivocado y faltantes.
5. Configura CORS para el origen de tu frontend y prueba un origen aceptado y uno rechazado.

### 4.2 Propósito

Demostrar que puedes consultar y resumir la información de tu dominio de forma eficiente y dejar la API lista para un cliente web, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S05_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué los reportes se calculan en la base y no en el navegador? ¿Qué protege CORS y qué no protege?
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
- La búsqueda del proyecto combina al menos dos filtros opcionales y ordena solo por campos permitidos.
- La búsqueda y los reportes devuelven DTO de proyección, no entidades.
- Hay dos reportes agregados calculados en la base.
- Los parámetros inválidos responden `400` con el formato uniforme.
- Hay evidencia de un origen CORS aceptado y uno rechazado.
- Las pruebas terminan en verde, incluido `ModularityTests`.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Cómo funciona un filtro opcional en tu consulta?
2. ¿Por qué el filtro de fechas usa `<` en el límite superior?
3. ¿Por qué se usa una lista blanca para ordenar?
4. ¿Qué diferencia hay entre `Limit` y paginación?
5. ¿Por qué `curl` no se ve afectado por CORS y el navegador sí?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Búsqueda con filtros y orden* | 25 | Filtros opcionales combinados, rango de fechas semiabierto y orden con lista blanca. | Filtros correctos con un caso sin cubrir. | Filtros fijos u orden sin control. | Sin búsqueda. | |
| 2. Proyecciones y agregaciones* | 25 | DTO construidos en la consulta y dos reportes agregados en la base. | Un reporte agregado o proyección parcial. | Agregación hecha en Java. | Sin reportes. | |
| 3. Errores de parámetros y trazabilidad* | 25 | `400` uniformes para los tres casos y log de cada consulta. | Errores uniformes con un caso faltante. | Errores con formatos distintos. | Sin manejo de errores. | |
| 4. CORS y pruebas* | 25 | Origen aceptado y rechazado demostrados, y pruebas en verde. | CORS funcional sin prueba de rechazo. | CORS con `*` o sin evidencia. | Sin CORS. | |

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

**Resumen breve:** la base filtra, ordena y resume; la API devuelve solo lo que cada pantalla necesita y responde errores de parámetros con claridad; y el navegador ya puede consumir el backend desde el origen de la futura SPA.

**Dinámica participativa:** en una ronda, cada estudiante muestra un reporte de su proyecto y explica qué pregunta del negocio responde.

**Metacognición:** ¿qué consulta de hoy habrías resuelto trayendo todo y sumando en Java si no hubieras visto el caso?

**Proyección:** en S6 presentarás y sustentarás el backend REST completo de la Unidad I.

## Bibliografía

- MDN Web Docs. (s. f.). *Cross-Origin Resource Sharing (CORS)*. https://developer.mozilla.org/es/docs/Web/HTTP/CORS
- Spring. (s. f.). *Spring Data JPA reference documentation: Query methods and projections*. https://docs.spring.io/spring-data/jpa/reference/
- Spring. (s. f.). *Spring Framework reference documentation: CORS*. https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html
