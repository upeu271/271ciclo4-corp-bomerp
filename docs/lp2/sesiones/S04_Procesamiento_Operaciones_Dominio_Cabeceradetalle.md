# S4 - Procesamiento de operaciones del dominio con cabecera–detalle

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una venta no es un registro: es una operación con varias partes que deben cumplirse juntas. Se guarda la cabecera, cada línea de detalle, el total y el descuento de stock de cada producto; si una sola parte falla, nada debe quedar a medias. En esta sesión construyes esa operación completa, con sus cálculos, sus estados y la garantía de que se registra entera o no se registra.

### 1.2 Índice

1. DTO compuesto y colección de detalles.
2. Cálculos y estados.
3. Actualización de existencias.
4. Registro atómico, commit y rollback mediante transacciones ORM.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** un recurso REST cabecera–detalle que calcula subtotales y total, actualiza existencias, maneja estados y conserva sus invariantes con una transacción que confirma todo o revierte todo.

### 1.4 Producto de sesión

Módulo `ventas` con `Venta`, `DetalleVenta` y `EstadoVenta`; `POST /api/v1/ventas` que registra la venta y descuenta stock en una sola transacción; `PATCH /api/v1/ventas/{id}/anular` que repone stock; `409` por stock insuficiente sin cambios a medias; `ProductoService` publicado como interfaz nombrada; y `VentaControllerTest` y `ModularityTests` en verde.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el catálogo de S3 funcionando y sus pruebas en verde. Leer el caso de 1.6. | Guía de S3 y esta guía. |
| Clase presencial | La operación se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.12 de esta guía. |
| Evaluación formativa | Revisión de una venta registrada, un rollback comprobado y una anulación. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la venta que se guardó a medias

Un sistema registraba la cabecera de la venta, luego cada línea y luego descontaba el stock, cada paso por separado. Un día la tercera línea falló por falta de stock: la venta quedó registrada con dos líneas, el total incluía la tercera y el stock de los dos primeros productos ya se había descontado. El cierre de caja no cuadró y nadie supo cuál era la cifra correcta.

**Activación de conocimientos previos**

En BD1 escribiste `COMMIT` y `ROLLBACK`: ¿qué garantiza una transacción?

**Comprensión**

¿Qué debió pasar con la cabecera, las dos primeras líneas y el stock cuando falló la tercera?

### 1.7 Ubicación en el curso

- Unidad: U1 - Backend REST empresarial.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción.
- Producto de unidad: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.
- Avance del producto en esta sesión: venta con detalle registrada de forma atómica, con stock y estados.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Backend base"] --> B["S2: CRUD de Producto"] --> C["S3: Objetos relacionados"] --> D["S4: Cabecera–detalle"] --> E["S5: Consultas y CORS"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Registro de una venta en una sola transacción**

```mermaid
flowchart TB
    CL["Cliente"] -->|"POST /api/v1/ventas"| VC["VentaController: @Valid"]
    VC --> VS["VentaServiceImpl.registrar: @Transactional"]
    subgraph TX["Una transacción: todo o nada"]
        VS -->|"por cada línea"| PS["ProductoService.descontarStock (módulo catalogo)"]
        VS --> M["VentaMapper"]
        VS --> VR["VentaRepository.save: cabecera + detalles"]
    end
    DB[("Oracle FREEPDB1<br/>BOM_CATALOGO.PRODUCTOS<br/>BOM_VENTAS.VENTAS y DETALLE_VENTAS")]
    PS -->|"actualiza stock"| DB
    VR -->|"inserta cabecera y detalles"| DB
    PS -. "stock insuficiente: 409 y rollback" .-> H["GlobalExceptionHandler"]
```

Lectura del diagrama: el módulo `ventas` no toca la tabla de productos; le pide al servicio de `catalogo` que descuente el stock de cada línea. Todo ocurre dentro de la transacción del método `registrar`: si una línea falla, la excepción atraviesa la transacción y Oracle deshace también lo ya descontado y la cabecera.

### 2.2 DTO compuesto y colección de detalles

Una operación **cabecera–detalle** tiene un registro principal (la venta: fecha, estado, total) y una colección de registros dependientes (las líneas: producto, cantidad, precio, subtotal). El **DTO compuesto** `VentaRequest` lleva una lista de `DetalleVentaRequest`; `@Valid` sobre la lista valida cada línea, y `@NotEmpty` impide una venta sin líneas.

En el ORM, la cabecera tiene `@OneToMany(mappedBy = "venta", cascade = CascadeType.ALL)`: al guardar la venta se guardan sus detalles. Cada detalle guarda una **foto** del producto (`NOMBRE_PRODUCTO`, `PRECIO_UNITARIO`): si mañana el precio cambia, la venta de hoy conserva el que se cobró.

### 2.3 Cálculos y estados

Los **cálculos** los hace el servidor, nunca el cliente: subtotal = precio unitario × cantidad; total = suma de subtotales. Un **estado** describe en qué punto del ciclo de vida está la operación:

**Figura 3. Estados de una venta**

```mermaid
stateDiagram-v2
    [*] --> REGISTRADA: registrar
    REGISTRADA --> ANULADA: anular (repone stock)
    ANULADA --> [*]
```

Una venta anulada no se borra: se conserva con su estado. Por eso el usuario técnico del backend no tiene permiso `DELETE` sobre las tablas de ventas.

### 2.4 Actualización de existencias

Registrar una venta **descuenta** el stock de cada producto; anularla lo **repone**. La regla "no vender más de lo que hay" vive en `catalogo`, que es dueño del stock. `ventas` la usa a través de `ProductoService`, publicado como **interfaz nombrada** de Spring Modulith: el único punto de `catalogo` que otros módulos pueden tocar.

### 2.5 Registro atómico, commit y rollback mediante transacciones ORM

Una operación es **atómica** cuando se aplica completa o no se aplica. `@Transactional` abre una transacción al entrar al método: si termina bien, hace **commit**; si sale una excepción no controlada, hace **rollback**. Los métodos de `ProductoService` llamados desde `registrar` se **unen** a esa misma transacción, así que su descuento de stock también se revierte.

**Tabla 2. Contrato del módulo `ventas`**

| Método y ruta | Propósito | Éxito | Error |
|---|---|---:|---|
| `GET /api/v1/ventas` | Listar ventas con su detalle | 200 | — |
| `GET /api/v1/ventas/{id}` | Obtener una venta | 200 | 404 |
| `POST /api/v1/ventas` | Registrar y descontar stock | 201 | 400, 409 |
| `PATCH /api/v1/ventas/{id}/anular` | Anular y reponer stock | 200 | 404, 409 |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del módulo `ventas` con la operación cabecera–detalle (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener una operación del dominio que conserve sus invariantes, patrón de toda transacción de negocio del proyecto.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear el esquema de ventas.
- **3.3** Publicar el servicio de productos para otros módulos.
- **3.4** Crear las entidades de la venta.
- **3.5** Crear los DTO compuestos.
- **3.6** Crear el mapper y el repositorio.
- **3.7** Registrar la venta en una sola transacción.
- **3.8** Comprobar el rollback.
- **3.9** Anular una venta.
- **3.10** Probar la operación.
- **3.11** Verificar los límites con Spring Modulith.
- **3.12** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S3, no desde su propio avance individual.

```powershell
git clone --branch s03-objetos-relacionados https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

```powershell
docker start bomerp-oracle-dev
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

**Producto del paso:** las pruebas de S3 en verde y `GET /api/v1/productos` con la categoría de cada producto.

### 3.2 Crear el esquema de ventas

**Necesidad:** un esquema propio para las ventas, separado del catálogo. Si ya lo creaste en BD2 S4, solo verifica que exista y que `BOMERP_APP` tenga los permisos.

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
CREATE USER BOM_VENTAS IDENTIFIED BY "123456" QUOTA UNLIMITED ON USERS;
GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW, CREATE PROCEDURE, CREATE TRIGGER TO BOM_VENTAS;

CREATE TABLE BOM_VENTAS.VENTAS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    FECHA TIMESTAMP NOT NULL,
    ESTADO VARCHAR2(20) NOT NULL,
    TOTAL NUMBER(12,2) NOT NULL,
    CONSTRAINT CK_VENTA_TOTAL CHECK (TOTAL >= 0),
    CONSTRAINT CK_VENTA_ESTADO CHECK (ESTADO IN ('REGISTRADA', 'ANULADA'))
);

CREATE TABLE BOM_VENTAS.DETALLE_VENTAS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ID_VENTA NUMBER NOT NULL,
    ID_PRODUCTO NUMBER NOT NULL,
    NOMBRE_PRODUCTO VARCHAR2(120) NOT NULL,
    PRECIO_UNITARIO NUMBER(10,2) NOT NULL,
    CANTIDAD NUMBER(10) NOT NULL,
    SUBTOTAL NUMBER(12,2) NOT NULL,
    CONSTRAINT FK_DETALLE_VENTA FOREIGN KEY (ID_VENTA) REFERENCES BOM_VENTAS.VENTAS(ID),
    CONSTRAINT CK_DETALLE_CANTIDAD CHECK (CANTIDAD > 0),
    CONSTRAINT CK_DETALLE_SUBTOTAL CHECK (SUBTOTAL >= 0)
);

GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.VENTAS TO BOMERP_APP;
GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.DETALLE_VENTAS TO BOMERP_APP;
EXIT;
```

`DETALLE_VENTAS.ID_PRODUCTO` no tiene clave foránea hacia `BOM_CATALOGO.PRODUCTOS`: cada módulo es dueño de su esquema, y el detalle guarda una foto del producto. `BOMERP_APP` no recibe `DELETE`: una venta se anula, no se borra.

**Producto del paso:** el usuario `BOM_VENTAS`, sus dos tablas y los permisos de `BOMERP_APP`.

**Error frecuente:** `ORA-01920: user name 'BOM_VENTAS' conflicts with another user or role name`. Ya lo creaste en BD2: omite el `CREATE USER` y verifica las tablas.

### 3.3 Publicar el servicio de productos para otros módulos

**Necesidad:** que `ventas` pueda descontar y reponer stock sin tocar la tabla ni el repositorio de productos.

**`catalogo/producto/service/ProductoService.java`** (agrega)

Dentro de la interfaz:

```java
    ProductoResponse descontarStock(Long id, Integer cantidad);

    void reponerStock(Long id, Integer cantidad);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.exception.ConflictoException;
```

Dentro de la clase:

```java
    @Override
    @Transactional
    public ProductoResponse descontarStock(Long id, Integer cantidad) {
        Producto producto = productoRepository.findById(id)
                .orElseThrow(() -> new ReferenciaInvalidaException("El producto " + id + " no existe"));
        if (producto.getStock() < cantidad) {
            throw new ConflictoException("Stock insuficiente para " + producto.getNombre()
                    + ": disponible " + producto.getStock() + ", solicitado " + cantidad);
        }
        producto.setStock(producto.getStock() - cantidad);
        return productoMapper.toResponse(producto);
    }

    @Override
    @Transactional
    public void reponerStock(Long id, Integer cantidad) {
        Producto producto = buscarOFallar(id);
        producto.setStock(producto.getStock() + cantidad);
    }
```

`descontarStock` devuelve el producto: la venta necesita su nombre y precio, y así los obtiene en la misma llamada. Un producto inexistente en una línea es un dato inválido del cuerpo (`400`, como en S3); la falta de stock es un conflicto con el estado actual (`409`).

Publica el servicio y su DTO como **interfaces nombradas**, en dos archivos nuevos:

**`catalogo/producto/service/package-info.java`** (nuevo)

```java
@org.springframework.modulith.NamedInterface("producto-service")
package pe.edu.upeu.bomerp.catalogo.producto.service;
```

**`catalogo/producto/dto/package-info.java`** (nuevo)

```java
@org.springframework.modulith.NamedInterface("producto-dto")
package pe.edu.upeu.bomerp.catalogo.producto.dto;
```

**Producto del paso:** el proyecto compila. El repositorio y la entidad de producto siguen siendo internos de `catalogo`.

### 3.4 Crear las entidades de la venta

**`ventas/venta/entity/EstadoVenta.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.entity;

public enum EstadoVenta {
    REGISTRADA,
    ANULADA
}
```

**`ventas/venta/entity/Venta.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name = "VENTAS", schema = "BOM_VENTAS")
@Getter
@Setter
@NoArgsConstructor
public class Venta {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    private Long id;

    @Column(name = "FECHA", nullable = false)
    private LocalDateTime fecha;

    @Enumerated(EnumType.STRING)
    @Column(name = "ESTADO", nullable = false, length = 20)
    private EstadoVenta estado;

    @Column(name = "TOTAL", nullable = false, precision = 12, scale = 2)
    private BigDecimal total;

    @OneToMany(mappedBy = "venta", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<DetalleVenta> detalles = new ArrayList<>();

    public void agregarDetalle(DetalleVenta detalle) {
        detalle.setVenta(this);
        detalles.add(detalle);
    }
}
```

`agregarDetalle` enlaza los dos lados de la relación: sin `detalle.setVenta(this)`, Oracle recibiría `ID_VENTA` nulo.

**`ventas/venta/entity/DetalleVenta.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name = "DETALLE_VENTAS", schema = "BOM_VENTAS")
@Getter
@Setter
@NoArgsConstructor
public class DetalleVenta {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "ID_VENTA", nullable = false)
    private Venta venta;

    @Column(name = "ID_PRODUCTO", nullable = false)
    private Long productoId;

    @Column(name = "NOMBRE_PRODUCTO", nullable = false, length = 120)
    private String nombreProducto;

    @Column(name = "PRECIO_UNITARIO", nullable = false, precision = 10, scale = 2)
    private BigDecimal precioUnitario;

    @Column(name = "CANTIDAD", nullable = false)
    private Integer cantidad;

    @Column(name = "SUBTOTAL", nullable = false, precision = 12, scale = 2)
    private BigDecimal subtotal;
}
```

El detalle guarda `productoId` como número, no como entidad `Producto`: así `ventas` no depende de una entidad interna de `catalogo`.

**Producto del paso:** el backend arranca y `ddl-auto: validate` no reporta errores con las tablas de 3.2.

**Error frecuente:** `Schema-validation: missing table [BOM_VENTAS.VENTAS]`. El backend se conectó antes de crear las tablas, o `BOMERP_APP` no tiene el permiso `SELECT` sobre ellas.

### 3.5 Crear los DTO compuestos

**`ventas/venta/dto/DetalleVentaRequest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;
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
public class DetalleVentaRequest {

    @NotNull(message = "El producto es obligatorio")
    private Long productoId;

    @NotNull(message = "La cantidad es obligatoria")
    @Positive(message = "La cantidad debe ser mayor que cero")
    private Integer cantidad;
}
```

**`ventas/venta/dto/VentaRequest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotEmpty;
import java.util.List;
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
public class VentaRequest {

    @NotEmpty(message = "La venta debe tener al menos un detalle")
    @Valid
    private List<DetalleVentaRequest> detalles;
}
```

El cliente solo envía **qué** y **cuánto**. No envía precios, subtotales ni total: los calcula el servidor con los datos del catálogo.

**`ventas/venta/dto/DetalleVentaResponse.java`** (nuevo)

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
public class DetalleVentaResponse {

    private Long productoId;
    private String nombreProducto;
    private BigDecimal precioUnitario;
    private Integer cantidad;
    private BigDecimal subtotal;
}
```

**`ventas/venta/dto/VentaResponse.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;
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
public class VentaResponse {

    private Long id;
    private LocalDateTime fecha;
    private String estado;
    private BigDecimal total;
    private List<DetalleVentaResponse> detalles;
}
```

**Producto del paso:** los cuatro DTO compilando.

### 3.6 Crear el mapper y el repositorio

**`ventas/venta/mapper/VentaMapper.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.mapper;

import org.mapstruct.Mapper;
import org.mapstruct.Mapping;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.ventas.venta.dto.DetalleVentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.DetalleVentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.entity.DetalleVenta;
import pe.edu.upeu.bomerp.ventas.venta.entity.Venta;

@Mapper(componentModel = "spring")
public interface VentaMapper {

    VentaResponse toResponse(Venta venta);

    DetalleVentaResponse toDetalleResponse(DetalleVenta detalle);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "venta", ignore = true)
    @Mapping(target = "subtotal", ignore = true)
    @Mapping(target = "productoId", source = "producto.id")
    @Mapping(target = "nombreProducto", source = "producto.nombre")
    @Mapping(target = "precioUnitario", source = "producto.precio")
    @Mapping(target = "cantidad", source = "request.cantidad")
    DetalleVenta toDetalle(DetalleVentaRequest request, ProductoResponse producto);
}
```

`toDetalle` combina **dos fuentes**. Con dos fuentes, MapStruct llena por su cuenta cualquier propiedad que solo una de ellas tenga: `ProductoResponse` tiene `id`, y sin `@Mapping(target = "id", ignore = true)` el detalle recibiría como su propio `id` el del producto, sin ningún aviso. Por eso cada campo del detalle se declara de forma explícita.

**`ventas/venta/repository/VentaRepository.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.repository;

import java.util.List;
import java.util.Optional;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.bomerp.ventas.venta.entity.Venta;

public interface VentaRepository extends JpaRepository<Venta, Long> {

    @Override
    @EntityGraph(attributePaths = "detalles")
    List<Venta> findAll();

    @Override
    @EntityGraph(attributePaths = "detalles")
    Optional<Venta> findById(Long id);
}
```

Como en S3, `@EntityGraph` trae la cabecera y sus detalles en una sola consulta.

**Producto del paso:** el proyecto compila sin advertencias de MapStruct.

### 3.7 Registrar la venta en una sola transacción

**Necesidad:** registrar cabecera, detalles, total y descuentos de stock como una sola operación.

**`ventas/venta/service/VentaService.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.service;

import java.util.List;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;

public interface VentaService {

    List<VentaResponse> listar();

    VentaResponse obtener(Long id);

    VentaResponse registrar(VentaRequest request);

    VentaResponse anular(Long id);
}
```

**`ventas/venta/service/VentaServiceImpl.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.service;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;
import pe.edu.upeu.bomerp.exception.ConflictoException;
import pe.edu.upeu.bomerp.exception.ResourceNotFoundException;
import pe.edu.upeu.bomerp.ventas.venta.dto.DetalleVentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.entity.DetalleVenta;
import pe.edu.upeu.bomerp.ventas.venta.entity.EstadoVenta;
import pe.edu.upeu.bomerp.ventas.venta.entity.Venta;
import pe.edu.upeu.bomerp.ventas.venta.mapper.VentaMapper;
import pe.edu.upeu.bomerp.ventas.venta.repository.VentaRepository;

@Slf4j
@Service
@RequiredArgsConstructor
public class VentaServiceImpl implements VentaService {

    private final VentaRepository ventaRepository;
    private final VentaMapper ventaMapper;
    private final ProductoService productoService;

    @Override
    @Transactional(readOnly = true)
    public List<VentaResponse> listar() {
        return ventaRepository.findAll().stream()
                .map(ventaMapper::toResponse)
                .toList();
    }

    @Override
    @Transactional(readOnly = true)
    public VentaResponse obtener(Long id) {
        return ventaMapper.toResponse(buscarOFallar(id));
    }

    @Override
    @Transactional
    public VentaResponse registrar(VentaRequest request) {
        Venta venta = new Venta();
        venta.setFecha(LocalDateTime.now());
        venta.setEstado(EstadoVenta.REGISTRADA);
        BigDecimal total = BigDecimal.ZERO;

        for (DetalleVentaRequest linea : request.getDetalles()) {
            ProductoResponse producto = productoService.descontarStock(linea.getProductoId(), linea.getCantidad());
            DetalleVenta detalle = ventaMapper.toDetalle(linea, producto);
            detalle.setSubtotal(producto.getPrecio().multiply(BigDecimal.valueOf(linea.getCantidad())));
            venta.agregarDetalle(detalle);
            total = total.add(detalle.getSubtotal());
        }

        venta.setTotal(total);
        Venta guardada = ventaRepository.save(venta);
        log.info("Venta registrada: id={}, lineas={}, total={}", guardada.getId(), guardada.getDetalles().size(), total);
        return ventaMapper.toResponse(guardada);
    }

    @Override
    @Transactional
    public VentaResponse anular(Long id) {
        Venta venta = buscarOFallar(id);
        if (venta.getEstado() == EstadoVenta.ANULADA) {
            throw new ConflictoException("La venta " + id + " ya esta anulada");
        }
        for (DetalleVenta detalle : venta.getDetalles()) {
            productoService.reponerStock(detalle.getProductoId(), detalle.getCantidad());
        }
        venta.setEstado(EstadoVenta.ANULADA);
        log.info("Venta anulada: id={}", id);
        return ventaMapper.toResponse(venta);
    }

    private Venta buscarOFallar(Long id) {
        return ventaRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Venta no encontrada: " + id));
    }
}
```

`anular` queda escrito desde ahora; se prueba en 3.9.

**`ventas/venta/controller/VentaController.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaRequest;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.service.VentaService;

@Tag(name = "Ventas")
@RestController
@RequestMapping("/api/v1/ventas")
@RequiredArgsConstructor
public class VentaController {

    private final VentaService ventaService;

    @Operation(summary = "Lista las ventas con su detalle")
    @GetMapping
    public List<VentaResponse> listar() {
        return ventaService.listar();
    }

    @Operation(summary = "Consulta una venta con su detalle")
    @GetMapping("/{id}")
    public VentaResponse obtener(@PathVariable Long id) {
        return ventaService.obtener(id);
    }

    @Operation(summary = "Registra una venta y descuenta el stock")
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public VentaResponse registrar(@Valid @RequestBody VentaRequest request) {
        return ventaService.registrar(request);
    }

    @Operation(summary = "Anula una venta y repone el stock")
    @PatchMapping("/{id}/anular")
    public VentaResponse anular(@PathVariable Long id) {
        return ventaService.anular(id);
    }
}
```

**Prueba:** dos teclados (180.50) y tres mouse (45.00).

```powershell
@{ detalles = @(@{ productoId = 1; cantidad = 2 }, @{ productoId = 2; cantidad = 3 }) } | ConvertTo-Json -Depth 3 | Set-Content $env:TEMP\venta.json
curl.exe -i -X POST http://localhost:8080/api/v1/ventas -H "Content-Type: application/json" -d "@$env:TEMP\venta.json"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos/1"
```

**Producto del paso:** `201` con estado `REGISTRADA`, dos detalles con su subtotal y `total` 496.00; el stock del producto 1 baja de 25 a 23.

**Error frecuente:** al registrar aparece un error que menciona `ID_VENTA` nulo o la propiedad `venta` sin valor. Los detalles se agregaron con `venta.getDetalles().add(...)` en lugar de `venta.agregarDetalle(...)`, que enlaza los dos lados de la relación.

### 3.8 Comprobar el rollback

**Necesidad:** demostrar que una venta con una línea imposible no deja cambios a medias. La primera línea es válida; la segunda pide más stock del que hay.

```powershell
@{ detalles = @(@{ productoId = 1; cantidad = 1 }, @{ productoId = 2; cantidad = 999 }) } | ConvertTo-Json -Depth 3 | Set-Content $env:TEMP\venta-mala.json
curl.exe -i -X POST http://localhost:8080/api/v1/ventas -H "Content-Type: application/json" -d "@$env:TEMP\venta-mala.json"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos/1"
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas"
```

**Producto del paso:** `409` con "Stock insuficiente para Mouse optico: disponible 57, solicitado 999"; el stock del producto 1 **sigue en 23**, aunque la primera línea alcanzó a descontarlo, y el listado de ventas solo muestra la venta de 3.7.

**Error frecuente:** el stock del producto 1 queda en 22. Falta `@Transactional` en `registrar`: cada descuento se confirmó por separado y no hubo nada que revertir.

### 3.9 Anular una venta

**Necesidad:** revertir una venta conservando su registro.

**Prueba:**

```powershell
curl.exe -i -X PATCH http://localhost:8080/api/v1/ventas/1/anular
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos/1"
curl.exe -i -X PATCH http://localhost:8080/api/v1/ventas/1/anular
```

**Producto del paso:** `200` con estado `ANULADA`, el stock del producto 1 vuelve a 25, y el segundo intento responde `409` "La venta 1 ya esta anulada".

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Si una venta trae dos líneas del mismo producto, combínalas en una sola antes de descontar.
2. Agrega a `VentaResponse` la cantidad total de unidades vendidas.
3. Impide anular una venta registrada hace más de 24 horas, con `409`.

### 3.10 Probar la operación

**`src/test/java/pe/edu/upeu/bomerp/ventas/venta/controller/VentaControllerTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.ventas.venta.controller;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.math.BigDecimal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.exception.ConflictoException;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.service.VentaService;

@WebMvcTest(VentaController.class)
class VentaControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private VentaService ventaService;

    @Test
    void registrarVentaValidaResponde201() throws Exception {
        when(ventaService.registrar(any())).thenReturn(VentaResponse.builder()
                .id(1L).estado("REGISTRADA").total(new BigDecimal("451.00")).build());

        mockMvc.perform(post("/api/v1/ventas").contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"detalles": [{"productoId": 1, "cantidad": 2}, {"productoId": 2, "cantidad": 2}]}
                                """))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.estado").value("REGISTRADA"));
    }

    @Test
    void registrarSinDetallesResponde400() throws Exception {
        mockMvc.perform(post("/api/v1/ventas").contentType(MediaType.APPLICATION_JSON).content("{\"detalles\": []}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errores.detalles").value("La venta debe tener al menos un detalle"));

        verify(ventaService, never()).registrar(any());
    }

    @Test
    void registrarConCantidadCeroResponde400() throws Exception {
        mockMvc.perform(post("/api/v1/ventas").contentType(MediaType.APPLICATION_JSON)
                        .content("{\"detalles\": [{\"productoId\": 1, \"cantidad\": 0}]}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errores['detalles[0].cantidad']").value("La cantidad debe ser mayor que cero"));
    }

    @Test
    void registrarSinStockResponde409() throws Exception {
        when(ventaService.registrar(any()))
                .thenThrow(new ConflictoException("Stock insuficiente para Teclado mecanico: disponible 25, solicitado 30"));

        mockMvc.perform(post("/api/v1/ventas").contentType(MediaType.APPLICATION_JSON)
                        .content("{\"detalles\": [{\"productoId\": 1, \"cantidad\": 30}]}"))
                .andExpect(status().isConflict());
    }

    @Test
    void anularVentaYaAnuladaResponde409() throws Exception {
        when(ventaService.anular(1L)).thenThrow(new ConflictoException("La venta 1 ya esta anulada"));

        mockMvc.perform(patch("/api/v1/ventas/1/anular"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("La venta 1 ya esta anulada"));
    }
}
```

El error de una línea llega con la ruta del campo: `detalles[0].cantidad`.

```powershell
.\mvnw.cmd test
```

**Producto del paso:** `Tests run: 15, Failures: 0` y `BUILD SUCCESS`.

### 3.11 Verificar los límites con Spring Modulith

`ModularityTests` ya pasó en 3.10. Para ver qué protege la interfaz nombrada, mueve temporalmente los dos `package-info.java` de 3.3 fuera del proyecto y ejecuta solo esa prueba:

```powershell
.\mvnw.cmd test -Dtest=ModularityTests
```

**Producto del paso:** sin las interfaces nombradas la prueba falla con `Module 'ventas' depends on non-exposed type pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse within module 'catalogo'!`. Devuelve los dos archivos a su lugar y vuelve a ejecutarla: `BUILD SUCCESS`.

### 3.12 Documentar y subir el avance

Agrega al `README.md` el contrato de ventas (Tabla 2), el script de 3.2 y un ejemplo de venta en JSON.

```powershell
git add .
git commit -m "S4: venta cabecera-detalle con stock, estados y rollback"
git tag s04
git push origin main --tags
```

**Producto del paso:** repositorio actualizado con la etiqueta `s04`.

**Evidencia de aprendizaje:** una venta registrada con su total calculado, el stock descontado, un intento fallido que no dejó cambios, una anulación que repuso el stock y las pruebas en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Implementa la **operación cabecera–detalle de tu proyecto** en un módulo propio.

1. Crea el esquema y las tablas de la cabecera y el detalle, sin permiso de borrado para el usuario técnico.
2. Publica como interfaz nombrada el servicio del módulo que la operación necesita.
3. Implementa el registro con DTO compuesto, cálculos en el servidor y una sola transacción.
4. Implementa un cambio de estado que revierta el efecto de la operación.
5. Demuestra un rollback real y cubre los casos inválidos con pruebas.

### 4.2 Propósito

Demostrar que puedes implementar una operación del dominio que conserve sus invariantes, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S04_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el cliente no envía precios ni total? ¿Qué garantiza que una línea sin stock no deje cambios a medias?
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
- La operación cabecera–detalle del proyecto se registra con un solo `POST` y calcula sus totales en el servidor.
- Hay evidencia de un rollback: un intento fallido que no dejó cambios en ninguna tabla.
- Un cambio de estado revierte el efecto de la operación y no puede aplicarse dos veces.
- El módulo usa el servicio de otro módulo a través de una interfaz nombrada.
- Las pruebas terminan en verde, incluido `ModularityTests`.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué hace `@Transactional` cuando una línea lanza una excepción?
2. ¿Por qué el detalle guarda el nombre y el precio del producto?
3. ¿Por qué `ventas` usa `ProductoService` y no `ProductoRepository`?
4. ¿Qué pasaría en `toDetalle` sin `@Mapping(target = "id", ignore = true)`?
5. ¿Por qué el usuario técnico no puede borrar ventas?

### 4.6 Rúbrica de evaluación

**Tabla 3. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Cabecera–detalle con DTO compuesto* | 25 | Un solo `POST` con detalles validados por línea y cálculos en el servidor. | Operación correcta con una validación faltante. | Cálculos en el cliente o detalles sin validar. | No registra la operación. | |
| 2. Transacción y rollback* | 25 | Rollback demostrado sin cambios a medias en ninguna tabla. | Transacción correcta sin evidencia de rollback. | Cambios a medias en algún caso. | Sin transacción. | |
| 3. Estados y existencias* | 25 | Cambio de estado que revierte el efecto y rechaza repetirse con `409`. | Estados correctos sin revertir el efecto. | Estado sin reglas. | Sin estados. | |
| 4. Límites entre módulos y pruebas* | 25 | Interfaz nombrada, `ModularityTests` y pruebas de la operación en verde. | Pruebas en verde con límites sin declarar. | Pruebas parciales. | Sin pruebas. | |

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

**Resumen breve:** la venta se registra completa o no se registra: cabecera, detalles, total y stock viajan en una sola transacción, y la anulación revierte su efecto sin borrar la historia.

**Dinámica participativa:** en una ronda, cada estudiante explica qué invariante protege su operación del proyecto y cómo comprobó que se cumple.

**Metacognición:** ¿qué parte de la operación habrías dejado fuera de la transacción si no hubieras probado el rollback?

**Proyección:** en S5 consultarás las ventas con filtros, ordenamientos y reportes agregados, y prepararás el backend para que la SPA lo consuma desde el navegador.

## Bibliografía

- Hibernate. (s. f.). *Hibernate ORM user guide: Transactions*. https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html
- MapStruct. (s. f.). *MapStruct reference guide: Mapping methods with several source parameters*. https://mapstruct.org/documentation/stable/reference/html/
- Spring. (s. f.). *Spring Framework reference documentation: Transaction management*. https://docs.spring.io/spring-framework/reference/data-access/transaction.html
- Spring. (s. f.). *Spring Modulith reference documentation: Named interfaces*. https://docs.spring.io/spring-modulith/reference/fundamentals.html
