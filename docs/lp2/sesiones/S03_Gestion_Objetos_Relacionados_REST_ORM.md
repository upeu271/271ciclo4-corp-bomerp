# S3 - Gestión de objetos relacionados mediante REST y ORM

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Los datos de un negocio no viven aislados: un producto pertenece a una categoría, una venta a un cliente. Relacionarlos bien evita registros huérfanos, respuestas que se repiten sin fin y consultas que se multiplican sin que nadie lo note. En esta sesión conectas la entidad principal con su clasificación, validas que cada referencia exista y controlas qué se navega y qué se devuelve.

### 1.2 Índice

1. Asociaciones entre entidades y repositorios.
2. DTO relacionados y prevención de ciclos de serialización.
3. Validación de referencias.
4. Navegación controlada y servicios de la entidad relacionada.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** recursos REST que gestionan una entidad principal y su entidad de clasificación, con la asociación en el ORM, DTO relacionados sin ciclos, referencias validadas y navegación controlada.

### 1.4 Producto de sesión

CRUD completo de `Categoria`; `Producto` asociado a `Categoria` con `@ManyToOne`; `ProductoResponse` con `CategoriaResumen`; `categoriaId` validado (`400`); `GET /api/v1/categorias/{id}/productos`; `@EntityGraph` contra el problema N+1; nombre de categoría único y categoría con productos protegida (`409`); y pruebas en verde.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el CRUD de S2 funcionando y sus pruebas en verde. Leer el caso de 1.6. | Guía de S2 y esta guía. |
| Clase presencial | La relación se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.11 de esta guía. |
| Evaluación formativa | Revisión de un producto con su categoría, una referencia inválida, un `409` y las pruebas en verde. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la respuesta que nunca terminaba

Un equipo relacionó productos y categorías en ambos sentidos y devolvió las entidades tal cual. Al pedir un producto, la respuesta traía su categoría, la categoría traía todos sus productos, cada producto otra vez su categoría, y el servidor terminó con un error de memoria. Días después, alguien borró una categoría y decenas de productos quedaron apuntando a algo que ya no existía.

**Activación de conocimientos previos**

En BD1 relacionaste tablas con claves foráneas: ¿qué impide una clave foránea?

**Comprensión**

¿Qué tendría que devolver la API de un producto para mostrar su categoría sin volver a entrar a sus productos?

### 1.7 Ubicación en el curso

- Unidad: U1 - Backend REST empresarial.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción.
- Producto de unidad: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.
- Avance del producto en esta sesión: catálogo completo con productos asociados a su categoría.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Backend base"] --> B["S2: CRUD de Producto"] --> C["S3: Objetos relacionados"] --> D["S4: Cabecera–detalle"] --> E["S5: Consultas y CORS"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Catálogo con objetos relacionados**

```mermaid
flowchart TB
    CL["Cliente"] -->|"/api/v1/productos"| PC["ProductoController"]
    CL -->|"/api/v1/categorias y /{id}/productos"| CC["CategoriaController"]
    PC --> PS["ProductoServiceImpl: valida categoriaId"]
    CC --> CS["CategoriaServiceImpl: nombre único, sin productos al eliminar"]
    CC --> PS
    PS --> PR["ProductoRepository: @EntityGraph"]
    PS --> CR["CategoriaRepository"]
    CS --> CR
    CS --> PR
    PR --> DB[("PRODUCTOS.ID_CATEGORIA → CATEGORIAS.ID")]
```

Lectura del diagrama: las dos clases del módulo `catalogo` se apoyan entre sí dentro del mismo módulo. El servicio de productos valida que la categoría exista antes de asignarla; el de categorías impide nombres repetidos y eliminar una categoría con productos. La relación solo se navega de producto a categoría; para ir de una categoría a sus productos hay una ruta dedicada.

### 2.2 Asociaciones entre entidades y repositorios

Una **asociación** en el ORM representa en objetos lo que en la base es una clave foránea. `@ManyToOne` dice que muchos productos pertenecen a una categoría; `@JoinColumn(name = "ID_CATEGORIA")` indica la columna que guarda la referencia.

**Tabla 2. Opciones de la asociación `Producto` → `Categoria`**

| Opción | Valor | Por qué |
|---|---|---|
| Dirección | Solo de `Producto` a `Categoria` | Una categoría no necesita cargar sus productos para existir |
| `fetch` | `LAZY` | La categoría se lee solo si alguien la usa |
| `optional` y `nullable` | `false` | Un producto siempre tiene categoría |

Con `LAZY`, listar productos y leer la categoría de cada uno dispara una consulta por cada categoría distinta: el **problema N+1**. `@EntityGraph(attributePaths = "categoria")` le pide al repositorio traer productos y categorías en una sola consulta.

### 2.3 DTO relacionados y prevención de ciclos de serialización

Un **ciclo de serialización** ocurre cuando A contiene a B y B contiene a A: el convertidor a JSON recorre la relación sin fin. Se evita devolviendo **DTO** y no entidades, y anidando solo un resumen: `ProductoResponse` lleva `CategoriaResumen` (`id` y `nombre`), que no tiene productos.

```json
{ "id": 1, "nombre": "Teclado mecanico", "precio": 180.50, "stock": 25,
  "categoria": { "id": 1, "nombre": "Perifericos" } }
```

### 2.4 Validación de referencias

Una **referencia** es un identificador que apunta a otro recurso: `categoriaId` en `ProductoRequest`. Validarla tiene dos partes: que venga (`@NotNull`, responde `400` por campo) y que exista (lo comprueba el servicio consultando la base). Si no existe, el error es del dato enviado, no de la ruta: se responde `400`, no `404`.

**Tabla 3. Errores del catálogo con objetos relacionados**

| Situación | Excepción | Código |
|---|---|---:|
| Falta `categoriaId` | `MethodArgumentNotValidException` | 400 |
| `categoriaId` no existe | `ReferenciaInvalidaException` | 400 |
| El producto o la categoría de la ruta no existe | `ResourceNotFoundException` | 404 |
| Nombre de categoría repetido o categoría con productos | `ConflictoException` | 409 |

### 2.5 Navegación controlada y servicios de la entidad relacionada

**Navegación controlada** significa que la API decide qué relaciones se recorren y con qué ruta, en vez de exponer colecciones completas. Para ver los productos de una categoría se publica `GET /api/v1/categorias/{id}/productos`, que consulta solo lo necesario. Con eso, `Categoria` tiene su propio CRUD y sus reglas, y ninguna operación deja productos huérfanos.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de la relación entre `Producto` y `Categoria` (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener el patrón de entidad principal con clasificación que replicarás en tu proyecto y que la SPA consumirá en U2.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Completar el CRUD de `Categoria`.
- **3.3** Hacer obligatoria la categoría en Oracle.
- **3.4** Asociar `Producto` con `Categoria`.
- **3.5** Devolver la categoría sin ciclos.
- **3.6** Validar la categoría al registrar y actualizar.
- **3.7** Navegar de una categoría a sus productos.
- **3.8** Evitar el problema N+1.
- **3.9** Proteger el nombre y la eliminación de una categoría.
- **3.10** Probar la relación.
- **3.11** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S2, no desde su propio avance individual.

```powershell
git clone --branch s02-crud-rest https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

```powershell
docker start bomerp-oracle-dev
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

**Producto del paso:** las pruebas de S2 en verde y el backend respondiendo en `http://localhost:8080/api/v1/productos`.

### 3.2 Completar el CRUD de `Categoria`

Es el mismo patrón de S2, ahora para `Categoria`.

**`catalogo/categoria/dto/CategoriaRequest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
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
public class CategoriaRequest {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(max = 80, message = "El nombre admite como máximo 80 caracteres")
    private String nombre;

    @Size(max = 200, message = "La descripción admite como máximo 200 caracteres")
    private String descripcion;
}
```

**`catalogo/categoria/mapper/CategoriaMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.mapstruct.Mapping;
import org.mapstruct.MappingTarget;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaRequest;
```

Dentro de la interfaz:

```java
    @Mapping(target = "id", ignore = true)
    Categoria toEntity(CategoriaRequest request);

    @Mapping(target = "id", ignore = true)
    void actualizar(CategoriaRequest request, @MappingTarget Categoria categoria);
```

**`catalogo/categoria/service/CategoriaService.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaRequest;
```

Dentro de la interfaz:

```java
    CategoriaResponse crear(CategoriaRequest request);

    CategoriaResponse actualizar(Long id, CategoriaRequest request);

    void eliminar(Long id);
```

**`catalogo/categoria/service/CategoriaServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaRequest;
```

Dentro de la clase:

```java
    @Override
    @Transactional
    public CategoriaResponse crear(CategoriaRequest request) {
        return categoriaMapper.toResponse(categoriaRepository.save(categoriaMapper.toEntity(request)));
    }

    @Override
    @Transactional
    public CategoriaResponse actualizar(Long id, CategoriaRequest request) {
        Categoria categoria = buscarOFallar(id);
        categoriaMapper.actualizar(request, categoria);
        return categoriaMapper.toResponse(categoria);
    }

    @Override
    @Transactional
    public void eliminar(Long id) {
        Categoria categoria = buscarOFallar(id);
        categoriaRepository.delete(categoria);
    }
```

**`catalogo/categoria/controller/CategoriaController.java`** (agrega)

Arriba, con los otros `import`:

```java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.ResponseStatus;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaRequest;
```

Dentro de la clase:

```java
    @Operation(summary = "Registra una categoría")
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CategoriaResponse crear(@Valid @RequestBody CategoriaRequest request) {
        return categoriaService.crear(request);
    }

    @Operation(summary = "Actualiza una categoría")
    @PutMapping("/{id}")
    public CategoriaResponse actualizar(@PathVariable Long id, @Valid @RequestBody CategoriaRequest request) {
        return categoriaService.actualizar(id, request);
    }

    @Operation(summary = "Elimina una categoría sin productos")
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        categoriaService.eliminar(id);
    }
```

**Prueba:**

```powershell
@{ nombre = "Audio"; descripcion = "Parlantes y audifonos" } | ConvertTo-Json | Set-Content $env:TEMP\audio.json
curl.exe -i -X POST http://localhost:8080/api/v1/categorias -H "Content-Type: application/json" -d "@$env:TEMP\audio.json"
```

**Producto del paso:** `201` con la categoría `Audio` y su `id`.

### 3.3 Hacer obligatoria la categoría en Oracle

**Necesidad:** que la base tampoco acepte productos sin categoría. En S1 la columna se dejó opcional a propósito; antes de exigirla, hay que asignar una categoría a los productos que no tienen.

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT ID, NOMBRE FROM BOM_CATALOGO.PRODUCTOS WHERE ID_CATEGORIA IS NULL;

UPDATE BOM_CATALOGO.PRODUCTOS
SET ID_CATEGORIA = (SELECT ID FROM BOM_CATALOGO.CATEGORIAS WHERE NOMBRE = 'Perifericos')
WHERE ID_CATEGORIA IS NULL;
COMMIT;

ALTER TABLE BOM_CATALOGO.PRODUCTOS MODIFY (ID_CATEGORIA NOT NULL);
EXIT;
```

**Producto del paso:** `Table altered.` La regla "todo producto tiene categoría" queda en la tabla, no solo en el código.

**Error frecuente:** `ORA-02296: cannot enable (BOM_CATALOGO.) - null values found`. Quedó algún producto sin categoría: vuelve a ejecutar el `UPDATE` y el `COMMIT`.

### 3.4 Asociar `Producto` con `Categoria`

**Necesidad:** que el producto conozca su categoría como objeto, no como un número suelto.

**`catalogo/producto/entity/Producto.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.entity.Categoria;
```

Dentro de la clase, después de `stock`:

```java
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "ID_CATEGORIA", nullable = false)
    private Categoria categoria;
```

`ProductoMapper` no debe llenar esta asociación desde el DTO: la asigna el servicio después de validarla. Indícalo en los dos métodos que reciben `ProductoRequest`:

**`catalogo/producto/mapper/ProductoMapper.java`** (agrega)

Sobre `toEntity` y sobre `actualizar`, debajo del `@Mapping` que ya tienen:

```java
    @Mapping(target = "categoria", ignore = true)
```

**Producto del paso:** el backend arranca y `ddl-auto: validate` no reporta errores: la columna `ID_CATEGORIA` coincide con la asociación.

**Error frecuente:** al listar productos aparece `LazyInitializationException: could not initialize proxy - no Session`. Se leyó la categoría fuera de la transacción: la conversión a DTO debe hacerse dentro del método del servicio marcado con `@Transactional`.

### 3.5 Devolver la categoría sin ciclos

**Necesidad:** mostrar en cada producto a qué categoría pertenece, sin arrastrar sus productos.

**`catalogo/categoria/dto/CategoriaResumen.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.dto;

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
public class CategoriaResumen {

    private Long id;
    private String nombre;
}
```

**`catalogo/categoria/mapper/CategoriaMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResumen;
```

Dentro de la interfaz:

```java
    CategoriaResumen toResumen(Categoria categoria);
```

**`catalogo/producto/dto/ProductoResponse.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResumen;
```

Dentro de la clase, después de `stock`:

```java
    private CategoriaResumen categoria;
```

**`catalogo/producto/mapper/ProductoMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.mapper.CategoriaMapper;
```

Cambia la anotación de la interfaz para que use el mapper de categorías:

```java
@Mapper(componentModel = "spring", uses = CategoriaMapper.class)
```

MapStruct ve que `Producto.categoria` es una `Categoria` y `ProductoResponse.categoria` es un `CategoriaResumen`, y usa `toResumen` para convertirla.

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos/1" | ConvertTo-Json
```

**Producto del paso:** el producto con `"categoria": {"id": 1, "nombre": "Perifericos"}`.

### 3.6 Validar la categoría al registrar y actualizar

**Necesidad:** que todo producto nuevo o modificado tenga una categoría que exista.

**`exception/ReferenciaInvalidaException.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.exception;

public class ReferenciaInvalidaException extends RuntimeException {

    public ReferenciaInvalidaException(String mensaje) {
        super(mensaje);
    }
}
```

**`exception/GlobalExceptionHandler.java`** (agrega)

Dentro de la clase:

```java
    @ExceptionHandler(ReferenciaInvalidaException.class)
    public ResponseEntity<Map<String, Object>> handleReferencia(ReferenciaInvalidaException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Bad Request");
        body.put("message", ex.getMessage());
        return ResponseEntity.badRequest().body(body);
    }
```

**`catalogo/producto/dto/ProductoRequest.java`** (agrega)

Dentro de la clase, después de `stock`:

```java
    @NotNull(message = "La categoria es obligatoria")
    private Long categoriaId;
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.entity.Categoria;
import pe.edu.upeu.bomerp.catalogo.categoria.repository.CategoriaRepository;
import pe.edu.upeu.bomerp.exception.ReferenciaInvalidaException;
```

Junto a los otros campos:

```java
    private final CategoriaRepository categoriaRepository;
```

Al final de la clase:

```java
    private Categoria buscarCategoria(Long categoriaId) {
        return categoriaRepository.findById(categoriaId)
                .orElseThrow(() -> new ReferenciaInvalidaException("La categoria " + categoriaId + " no existe"));
    }
```

Y asigna la categoría en `crear` y en `actualizar`, que quedan así:

```java
    @Override
    @Transactional
    public ProductoResponse crear(ProductoRequest request) {
        Producto producto = productoMapper.toEntity(request);
        producto.setCategoria(buscarCategoria(request.getCategoriaId()));
        Producto guardado = productoRepository.save(producto);
        log.info("Producto creado: id={}, nombre={}", guardado.getId(), guardado.getNombre());
        return productoMapper.toResponse(guardado);
    }

    @Override
    @Transactional
    public ProductoResponse actualizar(Long id, ProductoRequest request) {
        Producto producto = buscarOFallar(id);
        productoMapper.actualizar(request, producto);
        producto.setCategoria(buscarCategoria(request.getCategoriaId()));
        log.info("Producto actualizado: id={}", id);
        return productoMapper.toResponse(producto);
    }
```

**Prueba:**

```powershell
@{ nombre = "Monitor 24"; precio = 650.00; stock = 10; categoriaId = 1 } | ConvertTo-Json | Set-Content $env:TEMP\monitor.json
curl.exe -i -X POST http://localhost:8080/api/v1/productos -H "Content-Type: application/json" -d "@$env:TEMP\monitor.json"
@{ nombre = "Monitor 24"; precio = 650.00; stock = 10; categoriaId = 99 } | ConvertTo-Json | Set-Content $env:TEMP\monitor99.json
curl.exe -i -X POST http://localhost:8080/api/v1/productos -H "Content-Type: application/json" -d "@$env:TEMP\monitor99.json"
```

**Producto del paso:** `201` con la categoría anidada, y `400` con "La categoria 99 no existe".

### 3.7 Navegar de una categoría a sus productos

**Necesidad:** ver los productos de una categoría sin que la entidad `Categoria` cargue una colección.

**`catalogo/producto/repository/ProductoRepository.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.util.List;
```

Dentro de la interfaz:

```java
    List<Producto> findByCategoriaId(Long categoriaId);
```

Spring Data deduce la consulta del nombre del método: `categoria.id = ?`.

**`catalogo/producto/service/ProductoService.java`** (agrega)

Dentro de la interfaz:

```java
    List<ProductoResponse> listarPorCategoria(Long categoriaId);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Dentro de la clase:

```java
    @Override
    @Transactional(readOnly = true)
    public List<ProductoResponse> listarPorCategoria(Long categoriaId) {
        if (!categoriaRepository.existsById(categoriaId)) {
            throw new ResourceNotFoundException("Categoria no encontrada: " + categoriaId);
        }
        return productoRepository.findByCategoriaId(categoriaId).stream()
                .map(productoMapper::toResponse)
                .toList();
    }
```

Aquí la categoría inexistente sí es `404`: es parte de la **ruta**, no de los datos enviados.

**`catalogo/categoria/controller/CategoriaController.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;
```

Junto al otro campo:

```java
    private final ProductoService productoService;
```

Dentro de la clase:

```java
    @Operation(summary = "Lista los productos de una categoría")
    @GetMapping("/{id}/productos")
    public List<ProductoResponse> listarProductos(@PathVariable Long id) {
        return productoService.listarPorCategoria(id);
    }
```

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/categorias/1/productos"
curl.exe -i http://localhost:8080/api/v1/categorias/99/productos
```

**Producto del paso:** los productos de `Perifericos` y `404` para la categoría 99.

### 3.8 Evitar el problema N+1

**Necesidad:** listar productos con su categoría en una sola consulta. Observa primero el problema: llama a `GET /api/v1/productos` y cuenta en la consola cuántos `select` imprime Hibernate (`show-sql: true` de S1). Hay uno para los productos y otro por cada categoría distinta.

**`catalogo/producto/repository/ProductoRepository.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.data.jpa.repository.EntityGraph;
```

Dentro de la interfaz, el `findAll` heredado redefinido y el `@EntityGraph` sobre `findByCategoriaId`:

```java
    @Override
    @EntityGraph(attributePaths = "categoria")
    List<Producto> findAll();

    @EntityGraph(attributePaths = "categoria")
```

**Prueba:** vuelve a llamar a `GET /api/v1/productos` y cuenta otra vez.

**Producto del paso:** un solo `select` con `join` a `CATEGORIAS`, sin importar cuántos productos haya.

### 3.9 Proteger el nombre y la eliminación de una categoría

**Necesidad:** dos reglas que dependen del estado de la base: no repetir el nombre de una categoría y no eliminar una categoría que tiene productos. Prueba primero lo que pasa hoy:

```powershell
curl.exe -i -X DELETE http://localhost:8080/api/v1/categorias/1
```

Responde `500`: Oracle rechazó el borrado con `ORA-02292: integrity constraint violated - child record found`. El cliente merece un mensaje claro.

**`exception/ConflictoException.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.exception;

public class ConflictoException extends RuntimeException {

    public ConflictoException(String mensaje) {
        super(mensaje);
    }
}
```

**`exception/GlobalExceptionHandler.java`** (agrega)

Dentro de la clase:

```java
    @ExceptionHandler(ConflictoException.class)
    public ResponseEntity<Map<String, Object>> handleConflicto(ConflictoException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.CONFLICT.value());
        body.put("error", "Conflict");
        body.put("message", ex.getMessage());
        return ResponseEntity.status(HttpStatus.CONFLICT).body(body);
    }
```

**`catalogo/categoria/repository/CategoriaRepository.java`** (agrega)

Dentro de la interfaz:

```java
    boolean existsByNombreIgnoreCase(String nombre);

    boolean existsByNombreIgnoreCaseAndIdNot(String nombre, Long id);
```

**`catalogo/producto/repository/ProductoRepository.java`** (agrega)

Dentro de la interfaz:

```java
    boolean existsByCategoriaId(Long categoriaId);
```

**`catalogo/categoria/service/CategoriaServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.producto.repository.ProductoRepository;
import pe.edu.upeu.bomerp.exception.ConflictoException;
```

Junto a los otros campos:

```java
    private final ProductoRepository productoRepository;
```

Los tres métodos de escritura quedan así:

```java
    @Override
    @Transactional
    public CategoriaResponse crear(CategoriaRequest request) {
        if (categoriaRepository.existsByNombreIgnoreCase(request.getNombre())) {
            throw new ConflictoException("Ya existe una categoria con el nombre: " + request.getNombre());
        }
        return categoriaMapper.toResponse(categoriaRepository.save(categoriaMapper.toEntity(request)));
    }

    @Override
    @Transactional
    public CategoriaResponse actualizar(Long id, CategoriaRequest request) {
        Categoria categoria = buscarOFallar(id);
        if (categoriaRepository.existsByNombreIgnoreCaseAndIdNot(request.getNombre(), id)) {
            throw new ConflictoException("Ya existe una categoria con el nombre: " + request.getNombre());
        }
        categoriaMapper.actualizar(request, categoria);
        return categoriaMapper.toResponse(categoria);
    }

    @Override
    @Transactional
    public void eliminar(Long id) {
        Categoria categoria = buscarOFallar(id);
        if (productoRepository.existsByCategoriaId(id)) {
            throw new ConflictoException("La categoria " + id + " tiene productos y no se puede eliminar");
        }
        categoriaRepository.delete(categoria);
    }
```

**Prueba:**

```powershell
curl.exe -i -X POST http://localhost:8080/api/v1/categorias -H "Content-Type: application/json" -d "@$env:TEMP\audio.json"
curl.exe -i -X DELETE http://localhost:8080/api/v1/categorias/1
```

**Producto del paso:** `409` "Ya existe una categoria con el nombre: Audio" y `409` "La categoria 1 tiene productos y no se puede eliminar".

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a `CategoriaResponse` la cantidad de productos de cada categoría, sin cargar los productos.
2. Haz que `GET /api/v1/categorias/{id}/productos` acepte `?stockMinimo=10`.
3. Permite mover todos los productos de una categoría a otra con `PUT /api/v1/categorias/{id}/productos/mover/{destino}`.

### 3.10 Probar la relación

**Necesidad:** que las pruebas cubran las nuevas reglas. Desde ahora `ProductoRequest` exige `categoriaId`: actualiza el JSON válido de `ProductoControllerTest` y agrega dos pruebas.

**`src/test/java/pe/edu/upeu/bomerp/catalogo/producto/controller/ProductoControllerTest.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResumen;
import pe.edu.upeu.bomerp.exception.ReferenciaInvalidaException;
```

Reemplaza la constante `VALIDO`:

```java
    private static final String VALIDO = """
            {"nombre": "Monitor 24", "precio": 650.00, "stock": 10, "categoriaId": 1}
            """;
```

En `obtenerExistenteResponde200`, agrega la categoría a la respuesta simulada y su verificación:

```java
                .id(1L).nombre("Teclado mecanico").precio(new BigDecimal("180.50")).stock(25)
                .categoria(CategoriaResumen.builder().id(1L).nombre("Perifericos").build()).build());
```

```java
                .andExpect(jsonPath("$.categoria.nombre").value("Perifericos"));
```

Al final de la clase:

```java
    @Test
    void crearSinCategoriaResponde400() throws Exception {
        String sinCategoria = """
                {"nombre": "Monitor 24", "precio": 650.00, "stock": 10}
                """;

        mockMvc.perform(post("/api/v1/productos").contentType(MediaType.APPLICATION_JSON).content(sinCategoria))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errores.categoriaId").value("La categoria es obligatoria"));
    }

    @Test
    void crearConCategoriaInexistenteResponde400() throws Exception {
        when(productoService.crear(any())).thenThrow(new ReferenciaInvalidaException("La categoria 99 no existe"));

        mockMvc.perform(post("/api/v1/productos").contentType(MediaType.APPLICATION_JSON).content(VALIDO))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("La categoria 99 no existe"));
    }
```

**`src/test/java/pe/edu/upeu/bomerp/catalogo/categoria/controller/CategoriaControllerTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.controller;

import static org.mockito.Mockito.doThrow;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.catalogo.categoria.service.CategoriaService;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;
import pe.edu.upeu.bomerp.exception.ConflictoException;

@WebMvcTest(CategoriaController.class)
class CategoriaControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private CategoriaService categoriaService;

    @MockitoBean
    private ProductoService productoService;

    @Test
    void eliminarCategoriaConProductosResponde409() throws Exception {
        doThrow(new ConflictoException("La categoria 1 tiene productos y no se puede eliminar"))
                .when(categoriaService).eliminar(1L);

        mockMvc.perform(delete("/api/v1/categorias/1"))
                .andExpect(status().isConflict())
                .andExpect(jsonPath("$.message").value("La categoria 1 tiene productos y no se puede eliminar"));
    }
}
```

`CategoriaController` ahora usa también `ProductoService`, por eso la prueba simula los dos.

```powershell
.\mvnw.cmd test
```

**Producto del paso:** `Tests run: 10, Failures: 0` y `BUILD SUCCESS`, incluido `ModularityTests`: `categoria` y `producto` se usan entre sí sin problema porque los dos están dentro del mismo módulo `catalogo`.

**Error frecuente:** `crearConDatosValidosResponde201` falla con `400`. La constante `VALIDO` todavía no tiene `categoriaId`.

### 3.11 Documentar y subir el avance

Actualiza la tabla de endpoints del `README.md` con el CRUD de categorías y la ruta `/{id}/productos`, y anota el `ALTER TABLE` de 3.3 en la sección de base de datos.

```powershell
git add .
git commit -m "S3: categoria con CRUD y producto asociado"
git tag s03
git push origin main --tags
```

**Producto del paso:** repositorio actualizado con la etiqueta `s03`.

**Evidencia de aprendizaje:** producto con su categoría resumida, `400` por referencia inválida, `404` en la ruta anidada, `409` al repetir nombre y al eliminar una categoría con productos, una sola consulta al listar y las pruebas en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Relaciona la **entidad principal de tu proyecto** con su entidad de clasificación.

1. Completa el CRUD de la entidad de clasificación con sus validaciones.
2. Asocia la entidad principal con `@ManyToOne` y exige la referencia en la tabla.
3. Devuelve la clasificación resumida en la respuesta de la entidad principal, sin ciclos.
4. Valida la referencia al registrar y actualizar, y publica la ruta que navega de la clasificación a sus elementos.
5. Impide eliminar una clasificación en uso y repetir su nombre; cubre estas reglas con pruebas.

### 4.2 Propósito

Demostrar que puedes relacionar dos recursos de tu dominio, con referencias validadas y respuestas sin ciclos, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S03_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado, por ejemplo la cantidad de consultas antes y después de `@EntityGraph`.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué la respuesta del producto lleva un resumen de su categoría y no la entidad? ¿Por qué una referencia inexistente en el cuerpo responde 400 y no 404?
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
- La entidad de clasificación del proyecto tiene CRUD completo con validaciones.
- La entidad principal se asocia con `@ManyToOne` y la columna es obligatoria en la tabla.
- La respuesta de la entidad principal incluye un resumen de la clasificación, sin ciclos.
- Hay evidencia de `400` por referencia inválida, `404` en la ruta anidada y `409` al eliminar una clasificación en uso.
- Hay evidencia de una sola consulta al listar con la relación.
- Las pruebas terminan en verde, incluido `ModularityTests`.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué la asociación es solo de producto a categoría?
2. ¿Qué es el problema N+1 y cómo lo resolviste?
3. ¿Por qué el mapper ignora `categoria` y la asigna el servicio?
4. ¿Qué pasaba antes de 3.9 al eliminar una categoría con productos?
5. ¿Por qué `categoria` y `producto` pueden usarse entre sí sin romper `ModularityTests`?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Asociación ORM y consultas eficientes* | 25 | `@ManyToOne` correcto, columna obligatoria en la tabla y una sola consulta al listar. | Asociación correcta con consultas N+1 sin resolver. | Asociación con errores de carga o sin restricción en la tabla. | Sin asociación funcional. | |
| 2. DTO relacionados sin ciclos* | 25 | Resumen anidado y ninguna entidad expuesta. | Resumen con un campo innecesario. | Entidades expuestas o ciclos posibles. | No devuelve la relación. | |
| 3. Referencias y reglas validadas* | 25 | `400` por referencia, `404` en la ruta y `409` por nombre repetido y por clasificación en uso. | Dos de las tres reglas cubiertas. | Una sola regla o mensajes genéricos. | Sin validación de referencias. | |
| 4. Navegación controlada y pruebas* | 25 | Ruta anidada funcional y pruebas en verde que cubren las reglas nuevas. | Ruta funcional con pruebas parciales. | Ruta sin pruebas. | Sin navegación controlada. | |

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

**Resumen breve:** `Producto` y `Categoria` quedaron relacionados en la base y en el ORM, la API devuelve la relación sin ciclos, cada referencia se valida y ninguna operación deja productos huérfanos.

**Dinámica participativa:** en una ronda, cada estudiante dice qué código HTTP devuelve su API para un error y por qué ese y no otro.

**Metacognición:** ¿qué regla de hoy pusiste en la base, cuál en el servicio y por qué en ambos lugares?

**Proyección:** en S4 registrarás una venta con su detalle en una sola transacción: si una línea falla, no se guarda nada.

## Bibliografía

- Hibernate. (s. f.). *Hibernate ORM user guide: Associations and fetching*. https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html
- MapStruct. (s. f.). *MapStruct reference guide*. https://mapstruct.org/documentation/stable/reference/html/
- Spring. (s. f.). *Spring Data JPA reference documentation: Entity graphs*. https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html
