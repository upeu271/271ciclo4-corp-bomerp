# S2 - CRUD REST completo de una entidad principal

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Leer datos es solo la mitad del trabajo: un sistema real también registra, corrige y retira información, y debe rechazar lo que no tiene sentido antes de que llegue a la base de datos. Cuando algo sale mal, el cliente necesita una respuesta clara y el equipo necesita encontrar el error en los registros. En esta sesión completas el ciclo de vida del recurso principal y lo proteges con validaciones, errores uniformes, trazabilidad y pruebas automáticas.

### 1.2 Índice

1. Entidad ORM, repositorio, servicio y controlador.
2. DTO y mapeo.
3. Validaciones.
4. Manejo global de excepciones.
5. Logs y pruebas de API.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** el CRUD REST completo de una entidad principal, con DTO de entrada validado, mapeo automático, errores uniformes, trazabilidad por petición y pruebas automatizadas de la API.

### 1.4 Producto de sesión

API de `Producto` con `GET`, `GET /{id}`, `POST`, `PUT` y `DELETE`; `ProductoRequest` validado con Bean Validation; `ProductoMapper` con `toEntity` y `actualizar`; respuestas `400` y `404` uniformes; `X-Trace-ID` en cada respuesta y en los logs; y `ProductoControllerTest` en verde.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el backend de S1 arrancando con Oracle. Leer el caso de 1.6 y repasar qué hace cada capa. | Guía de S1 y esta guía. |
| Clase presencial | El CRUD se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión del CRUD con casos válidos, `400` y `404`, y de las pruebas en verde. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el precio negativo que nadie vio entrar

Una tienda abrió su API para que el área de compras registrara productos. A la semana aparecieron productos sin nombre y uno con precio negativo. Cuando un usuario reclamó un error, el equipo revisó los registros del servidor, pero había miles de líneas y ninguna permitía saber qué petición había fallado. Otro equipo validaba cada dato al entrar, respondía con el campo exacto que estaba mal y marcaba cada petición con un identificador.

**Activación de conocimientos previos**

En LP1 registraste datos desde un formulario: ¿qué pasaba cuando el usuario dejaba un campo vacío?

**Comprensión**

¿Qué dos cosas hacía el segundo equipo que le permitían rechazar el error a tiempo y encontrarlo después?

### 1.7 Ubicación en el curso

- Unidad: U1 - Backend REST empresarial.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción.
- Producto de unidad: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.
- Avance del producto en esta sesión: CRUD completo de `Producto`, validado, trazable y probado.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Backend base"] --> B["S2: CRUD de Producto"] --> C["S3: Objetos relacionados"] --> D["S4: Cabecera–detalle"] --> E["S5: Consultas y CORS"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Recorrido de una petición de escritura**

```mermaid
flowchart TB
    CL["Cliente: Swagger o consola"] -->|"POST / PUT / DELETE + JSON"| F["CorrelationIdFilter: asigna X-Trace-ID"]
    F --> C["ProductoController: @Valid"]
    C -->|"ProductoRequest"| S["ProductoServiceImpl: @Transactional + log"]
    S --> M["ProductoMapper: toEntity / actualizar"]
    S --> R["ProductoRepository"]
    R --> DB[("Oracle: BOM_CATALOGO.PRODUCTOS")]
    C -. "400 / 404" .-> H["GlobalExceptionHandler"]
    S -. "404" .-> H
```

Lectura del diagrama: toda petición pasa primero por un filtro que le asigna un identificador de traza. El controlador valida el DTO de entrada antes de llamar al servicio; el servicio convierte el DTO en entidad, guarda dentro de una transacción y deja un registro en el log. Cualquier error, sea de validación o de recurso inexistente, termina en el mismo manejador global.

### 2.2 Entidad ORM, repositorio, servicio y controlador

Un **CRUD** (Create, Read, Update, Delete) agrupa las cuatro operaciones básicas sobre un recurso. En REST cada operación se expresa con un método HTTP sobre la misma ruta:

**Tabla 2. Contrato de la sesión**

| Método y ruta | Propósito | Éxito | Error |
|---|---|---:|---|
| `GET /api/v1/productos` | Listar productos | 200 | 500 |
| `GET /api/v1/productos/{id}` | Obtener uno | 200 | 404 |
| `POST /api/v1/productos` | Registrar | 201 | 400 |
| `PUT /api/v1/productos/{id}` | Actualizar | 200 | 400, 404 |
| `DELETE /api/v1/productos/{id}` | Eliminar | 204 | 404 |

La **entidad** y el **repositorio** de S1 no cambian: `JpaRepository` ya ofrece `save`, `findById` y `delete`. El trabajo de hoy está en el **servicio**, que delimita cada escritura con `@Transactional`, y en el **controlador**, que traduce cada operación al código HTTP correcto: `201 Created` al registrar y `204 No Content` al eliminar.

### 2.3 DTO y mapeo

Lo que entra y lo que sale por la API son contratos distintos. `ProductoRequest` describe lo que el cliente **envía** (sin `id`, porque lo genera Oracle); `ProductoResponse` describe lo que **recibe**. Un **mapper** convierte entre DTO y entidad. Con MapStruct basta declarar los métodos en una interfaz y el compilador genera la implementación:

**Tabla 3. Métodos de `ProductoMapper`**

| Método | Convierte | Se usa en |
|---|---|---|
| `toResponse` | Entidad → DTO de salida | Todas las lecturas y respuestas |
| `toEntity` | DTO de entrada → entidad nueva | Registrar |
| `actualizar` | DTO de entrada → entidad existente (`@MappingTarget`) | Actualizar |

`@Mapping(target = "id", ignore = true)` impide que el mapeo toque el identificador: en un registro lo genera Oracle y en una actualización lo fija la ruta.

### 2.4 Validaciones

**Bean Validation** permite declarar reglas sobre los campos del DTO (`@NotBlank`, `@Size`, `@NotNull`, `@DecimalMin`, `@PositiveOrZero`) y activarlas con `@Valid` en el controlador. Si una regla falla, Spring rechaza la petición **antes** de ejecutar el método.

La validación del DTO no es la única defensa. Las restricciones `CHECK` de Oracle (`CK_PRODUCTO_PRECIO`, `CK_PRODUCTO_STOCK`) protegen la tabla aunque alguien escriba en ella sin pasar por el backend, y el servicio valida lo que depende del estado de la base, como que el `id` exista.

### 2.5 Manejo global de excepciones

Un **manejador global** (`@RestControllerAdvice`) convierte cada tipo de excepción en una respuesta HTTP con el mismo formato. Así el cliente siempre recibe `status`, `error` y `message`, y en los errores de validación, un mapa con el mensaje de cada campo:

```json
{
  "status": 400,
  "error": "Bad Request",
  "message": "Datos inválidos",
  "errores": { "nombre": "El nombre es obligatorio" }
}
```

### 2.6 Logs y pruebas de API

Un **log** útil responde quién hizo qué y cuándo. El **identificador de correlación** (`X-Trace-ID`) se asigna a cada petición, viaja en la respuesta y aparece en cada línea de log que esa petición produce: con él se filtran las líneas de una sola petición entre miles.

Una **prueba de API** ejecuta peticiones contra el controlador y verifica códigos y contenido. `@WebMvcTest` levanta solo la capa web y reemplaza el servicio por un simulado (`@MockitoBean`): la prueba es rápida y no necesita Oracle.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del CRUD REST completo de `Producto` (Producto de la sesión en 1.4).

**Propósito de la actividad:** completar el patrón de escritura que replicarás en cada recurso del proyecto.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado. Las pruebas están en PowerShell; en macOS o Linux usa `curl` o Swagger.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Declarar el DTO de entrada con sus reglas.
- **3.3** Registrar un producto.
- **3.4** Responder el 400 con el detalle de cada campo.
- **3.5** Actualizar un producto.
- **3.6** Eliminar un producto.
- **3.7** Trazar cada petición.
- **3.8** Probar la API con pruebas automatizadas.
- **3.9** Verificar los límites con Spring Modulith.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S1, no desde su propio avance individual.

```powershell
git clone --branch s01-arquitectura-backend https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Levanta Oracle y el backend de S1:

```powershell
docker start bomerp-oracle-dev
cd lp2/bomerp-backend
.\mvnw.cmd spring-boot:run
```

En otra terminal:

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos"
```

**Producto del paso:** los tres productos sembrados en S1.

**Error frecuente:** `Connection refused` en el puerto 1521. El contenedor está detenido o todavía no está `healthy`; revisa con `docker ps`.

### 3.2 Declarar el DTO de entrada con sus reglas

**Necesidad:** describir qué datos debe enviar el cliente para registrar un producto, y cuáles no son aceptables.

**`catalogo/producto/dto/ProductoRequest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.dto;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;
import jakarta.validation.constraints.Size;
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
public class ProductoRequest {

    @NotBlank(message = "El nombre es obligatorio")
    @Size(max = 120, message = "El nombre admite como máximo 120 caracteres")
    private String nombre;

    @NotNull(message = "El precio es obligatorio")
    @DecimalMin(value = "0.0", message = "El precio no puede ser negativo")
    private BigDecimal precio;

    @NotNull(message = "El stock es obligatorio")
    @PositiveOrZero(message = "El stock no puede ser negativo")
    private Integer stock;
}
```

Las reglas repiten las de la tabla (`NOT NULL`, longitud 120 y los `CHECK`): el DTO responde rápido y con un mensaje claro; Oracle sigue siendo la última línea de defensa.

**Producto del paso:** `ProductoRequest` compilando, sin campo `id`.

### 3.3 Registrar un producto

**Necesidad:** que el cliente pueda crear un producto y reciba el registro con el `id` que generó Oracle.

**`catalogo/producto/mapper/ProductoMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.mapstruct.Mapping;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoRequest;
```

Dentro de la interfaz:

```java
    @Mapping(target = "id", ignore = true)
    Producto toEntity(ProductoRequest request);
```

**`catalogo/producto/service/ProductoService.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoRequest;
```

Dentro de la interfaz:

```java
    ProductoResponse crear(ProductoRequest request);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoRequest;
```

Dentro de la clase:

```java
    @Override
    @Transactional
    public ProductoResponse crear(ProductoRequest request) {
        Producto guardado = productoRepository.save(productoMapper.toEntity(request));
        return productoMapper.toResponse(guardado);
    }
```

**`catalogo/producto/controller/ProductoController.java`** (agrega)

Arriba, con los otros `import`:

```java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.ResponseStatus;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoRequest;
```

Dentro de la clase:

```java
    @Operation(summary = "Registra un producto")
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProductoResponse crear(@Valid @RequestBody ProductoRequest request) {
        return productoService.crear(request);
    }
```

**Prueba:**

```powershell
$nuevo = @{ nombre = "Monitor 24"; precio = 650.00; stock = 10 } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/api/v1/productos" -ContentType "application/json" -Body $nuevo
```

**Producto del paso:** el producto registrado con `id` 4 y el código `201` (compruébalo en Swagger, `POST /api/v1/productos`).

**Error frecuente:** al compilar aparece `Unmapped target property: "id"`. Falta `@Mapping(target = "id", ignore = true)` en `toEntity`.

**Error frecuente:** registras un producto con precio negativo y responde `500` con `ORA-02290: check constraint violated`. Falta `@Valid` antes de `@RequestBody`: sin él, Spring ignora las reglas del DTO y el dato llega hasta Oracle.

### 3.4 Responder el 400 con el detalle de cada campo

**Necesidad:** que el cliente sepa qué campo corregir. Prueba primero lo que pasa hoy con datos inválidos:

```powershell
@{ nombre = ""; precio = -1; stock = 5 } | ConvertTo-Json | Set-Content $env:TEMP\invalido.json
curl.exe -i -X POST http://localhost:8080/api/v1/productos -H "Content-Type: application/json" -d "@$env:TEMP\invalido.json"
```

El JSON va en un archivo temporal porque PowerShell altera las comillas cuando se pasan directo a `curl.exe`.

Responde `400`, pero sin decir qué falló. Agrega un manejador para los errores de validación:

**`exception/GlobalExceptionHandler.java`** (agrega)

Arriba, con los otros `import`:

```java
import java.util.LinkedHashMap;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
```

Dentro de la clase:

```java
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errores = new LinkedHashMap<>();
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            errores.putIfAbsent(error.getField(), error.getDefaultMessage());
        }
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.BAD_REQUEST.value());
        body.put("error", "Bad Request");
        body.put("message", "Datos inválidos");
        body.put("errores", errores);
        return ResponseEntity.badRequest().body(body);
    }
```

**Prueba:** repite el `curl.exe` anterior.

**Producto del paso:** `400` con `"errores": {"nombre": "El nombre es obligatorio", "precio": "El precio no puede ser negativo"}`.

### 3.5 Actualizar un producto

**Necesidad:** corregir los datos de un producto existente sin crear otro.

**`catalogo/producto/mapper/ProductoMapper.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.mapstruct.MappingTarget;
```

Dentro de la interfaz:

```java
    @Mapping(target = "id", ignore = true)
    void actualizar(ProductoRequest request, @MappingTarget Producto producto);
```

**`catalogo/producto/service/ProductoService.java`** (agrega)

Dentro de la interfaz:

```java
    ProductoResponse actualizar(Long id, ProductoRequest request);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Dentro de la clase:

```java
    @Override
    @Transactional
    public ProductoResponse actualizar(Long id, ProductoRequest request) {
        Producto producto = buscarOFallar(id);
        productoMapper.actualizar(request, producto);
        return productoMapper.toResponse(producto);
    }
```

No hace falta llamar a `save`: la entidad leída dentro de la transacción está **administrada** por JPA, y sus cambios se escriben en Oracle al terminar el método.

**`catalogo/producto/controller/ProductoController.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.web.bind.annotation.PutMapping;
```

Dentro de la clase:

```java
    @Operation(summary = "Actualiza un producto")
    @PutMapping("/{id}")
    public ProductoResponse actualizar(@PathVariable Long id, @Valid @RequestBody ProductoRequest request) {
        return productoService.actualizar(id, request);
    }
```

**Prueba:**

```powershell
@{ nombre = "Monitor 27"; precio = 899.90; stock = 8 } | ConvertTo-Json | Set-Content $env:TEMP\cambio.json
curl.exe -i -X PUT http://localhost:8080/api/v1/productos/4 -H "Content-Type: application/json" -d "@$env:TEMP\cambio.json"
curl.exe -i -X PUT http://localhost:8080/api/v1/productos/9999 -H "Content-Type: application/json" -d "@$env:TEMP\cambio.json"
```

**Producto del paso:** `200` con "Monitor 27" y `404` con "Producto no encontrado: 9999".

**Error frecuente:** la respuesta muestra los datos nuevos, pero Oracle conserva los anteriores. Al método del servicio le falta `@Transactional`: sin transacción, la entidad no está administrada y el cambio no se escribe.

### 3.6 Eliminar un producto

**`catalogo/producto/service/ProductoService.java`** (agrega)

Dentro de la interfaz:

```java
    void eliminar(Long id);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Dentro de la clase:

```java
    @Override
    @Transactional
    public void eliminar(Long id) {
        productoRepository.delete(buscarOFallar(id));
    }
```

**`catalogo/producto/controller/ProductoController.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.web.bind.annotation.DeleteMapping;
```

Dentro de la clase:

```java
    @Operation(summary = "Elimina un producto")
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void eliminar(@PathVariable Long id) {
        productoService.eliminar(id);
    }
```

**Prueba:**

```powershell
curl.exe -i -X DELETE http://localhost:8080/api/v1/productos/4
curl.exe -i http://localhost:8080/api/v1/productos/4
```

**Producto del paso:** `204` al eliminar y `404` al volver a consultarlo.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega `@Schema(example = "Monitor 24")` a los campos de `ProductoRequest` y revisa cómo cambia Swagger.
2. Haz que registrar un producto con un nombre que ya existe responda `409 Conflict`.
3. Agrega `PATCH /api/v1/productos/{id}/stock` que solo cambie el stock.

### 3.7 Trazar cada petición

**Necesidad:** encontrar en el log las líneas de una sola petición.

**`filter/CorrelationIdFilter.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.filter;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.UUID;
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String HEADER = "X-Trace-ID";
    private static final String MDC_KEY = "traceId";

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String traceId = request.getHeader(HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString();
        }
        MDC.put(MDC_KEY, traceId);
        response.setHeader(HEADER, traceId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.remove(MDC_KEY);
        }
    }
}
```

Si el cliente ya trae un `X-Trace-ID`, se respeta; si no, se genera. El **MDC** (Mapped Diagnostic Context) guarda el valor durante la petición para que el log lo imprima, y `finally` lo limpia para que no se mezcle con la siguiente.

**`src/main/resources/logback-spring.xml`** (nuevo)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <property name="PATRON" value="%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{traceId:-sin-traza}] %-5level %logger{36} - %msg%n"/>

    <appender name="CONSOLA" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${PATRON}</pattern>
        </encoder>
    </appender>

    <appender name="ARCHIVO" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/bomerp.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/bomerp-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>7</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>${PATRON}</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLA"/>
        <appender-ref ref="ARCHIVO"/>
    </root>
</configuration>
```

Ahora registra en el log cada escritura. En `ProductoServiceImpl`:

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import lombok.extern.slf4j.Slf4j;
```

Sobre la clase, junto a `@Service`:

```java
@Slf4j
```

Y una línea de log al final de cada escritura, antes del `return` (o al final, en `eliminar`):

```java
        log.info("Producto creado: id={}, nombre={}", guardado.getId(), guardado.getNombre());
```

```java
        log.info("Producto actualizado: id={}", id);
```

```java
        log.info("Producto eliminado: id={}", id);
```

Detén la aplicación con `Ctrl+C` y vuelve a ejecutarla para que tome la nueva configuración de logs. Luego registra un producto con un identificador de traza propio.

**Prueba:**

```powershell
@{ nombre = "Parlante"; precio = 59.90; stock = 15 } | ConvertTo-Json | Set-Content $env:TEMP\parlante.json
curl.exe -i -X POST http://localhost:8080/api/v1/productos -H "Content-Type: application/json" -H "X-Trace-ID: demo-001" -d "@$env:TEMP\parlante.json"
Select-String -Path logs\bomerp.log -Pattern "demo-001"
```

**Producto del paso:** la respuesta trae `X-Trace-ID: demo-001` y el log muestra `[demo-001] INFO ... Producto creado`.

**Error frecuente:** el log muestra `[sin-traza]` en las líneas de la petición. El filtro no se registró: revisa que tenga `@Component` y que esté dentro de `pe.edu.upeu.bomerp`.

### 3.8 Probar la API con pruebas automatizadas

**Necesidad:** comprobar en segundos, sin Oracle, que el contrato se cumple, y que un cambio futuro no lo rompa sin que nadie lo note.

**`src/test/java/pe/edu/upeu/bomerp/catalogo/producto/controller/ProductoControllerTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.controller;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.mockito.Mockito.doThrow;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.put;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.math.BigDecimal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;
import pe.edu.upeu.bomerp.exception.ResourceNotFoundException;

@WebMvcTest(ProductoController.class)
class ProductoControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProductoService productoService;

    private static final String VALIDO = """
            {"nombre": "Monitor 24", "precio": 650.00, "stock": 10}
            """;

    @Test
    void crearConDatosValidosResponde201() throws Exception {
        when(productoService.crear(any())).thenReturn(ProductoResponse.builder()
                .id(4L).nombre("Monitor 24").precio(new BigDecimal("650.00")).stock(10).build());

        mockMvc.perform(post("/api/v1/productos").contentType(MediaType.APPLICATION_JSON).content(VALIDO))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value(4));
    }

    @Test
    void crearConNombreVacioResponde400SinLlegarAlServicio() throws Exception {
        String invalido = """
                {"nombre": "", "precio": 650.00, "stock": 10}
                """;

        mockMvc.perform(post("/api/v1/productos").contentType(MediaType.APPLICATION_JSON).content(invalido))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errores.nombre").value("El nombre es obligatorio"));

        verify(productoService, never()).crear(any());
    }

    @Test
    void actualizarInexistenteResponde404() throws Exception {
        when(productoService.actualizar(eq(9999L), any()))
                .thenThrow(new ResourceNotFoundException("Producto no encontrado: 9999"));

        mockMvc.perform(put("/api/v1/productos/9999").contentType(MediaType.APPLICATION_JSON).content(VALIDO))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.message").value("Producto no encontrado: 9999"));
    }

    @Test
    void eliminarExistenteResponde204() throws Exception {
        mockMvc.perform(delete("/api/v1/productos/1"))
                .andExpect(status().isNoContent());
    }

    @Test
    void eliminarInexistenteResponde404() throws Exception {
        doThrow(new ResourceNotFoundException("Producto no encontrado: 9999")).when(productoService).eliminar(9999L);

        mockMvc.perform(delete("/api/v1/productos/9999"))
                .andExpect(status().isNotFound());
    }

    @Test
    void obtenerExistenteResponde200() throws Exception {
        when(productoService.obtener(1L)).thenReturn(ProductoResponse.builder()
                .id(1L).nombre("Teclado mecanico").precio(new BigDecimal("180.50")).stock(25).build());

        mockMvc.perform(get("/api/v1/productos/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.nombre").value("Teclado mecanico"));
    }
}
```

`crearConNombreVacioResponde400SinLlegarAlServicio` comprueba dos cosas: el `400` y que el servicio **nunca** se llamó. Ejecuta las pruebas del controlador:

```powershell
.\mvnw.cmd test -Dtest=ProductoControllerTest
```

**Producto del paso:** `Tests run: 6, Failures: 0` y `BUILD SUCCESS`.

**Error frecuente:** `No qualifying bean of type 'ProductoService'`. Falta `@MockitoBean` sobre el campo del servicio: `@WebMvcTest` no crea servicios ni repositorios.

### 3.9 Verificar los límites con Spring Modulith

`filter` es un paquete nuevo directamente bajo `pe.edu.upeu.bomerp`, así que Spring Modulith lo trata como otro módulo. Ejecuta todas las pruebas:

```powershell
.\mvnw.cmd test
```

**Producto del paso:** `ModularityTests` y `ProductoControllerTest` en verde: el filtro no depende de ningún módulo de negocio.

### 3.10 Documentar y subir el avance

Actualiza la tabla de endpoints de `lp2/bomerp-backend/README.md` con los cinco del contrato (Tabla 2) y agrega cómo ejecutar las pruebas. Verifica que `logs/` esté en `.gitignore`:

```powershell
git add .
git commit -m "S2: CRUD completo de producto con validaciones, trazas y pruebas"
git tag s02
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con el CRUD, su `README.md` actualizado y la etiqueta `s02`.

**Evidencia de aprendizaje:** las cinco operaciones de `Producto` respondiendo con su código, `400` con el detalle de cada campo, `404` controlado, `X-Trace-ID` en la respuesta y en el log, y las pruebas en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Completa el CRUD de la **entidad principal de tu proyecto** sobre el backend que creaste en S1.

1. Crea el DTO de entrada con las reglas que exige tu negocio y que coincidan con las restricciones de tu tabla.
2. Implementa registrar, actualizar y eliminar con mapper, servicio transaccional y controlador.
3. Responde `400` con el detalle de cada campo y `404` cuando el recurso no exista.
4. Agrega el identificador de traza a cada petición y un log en cada escritura.
5. Escribe al menos cinco pruebas del controlador, incluido un caso inválido que no llegue al servicio.

### 4.2 Propósito

Demostrar que puedes construir y proteger el CRUD completo de un recurso propio, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S02_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado, con el `X-Trace-ID` de la petición que lo produjo.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué se valida en el DTO si Oracle ya tiene restricciones CHECK? ¿Qué ganas al poder probar el controlador sin la base de datos?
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
- La entidad principal del proyecto del equipo tiene las cinco operaciones con su código HTTP correcto.
- El DTO de entrada no tiene `id` y sus reglas coinciden con las restricciones de la tabla.
- Hay evidencia de un `400` con el detalle por campo y de un `404`.
- El log muestra una escritura con su identificador de traza.
- Las pruebas del controlador terminan en verde e incluyen un caso inválido.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué `ProductoRequest` no tiene `id`?
2. ¿Qué pasa si quitas `@Valid` del controlador?
3. ¿Por qué `actualizar` no necesita llamar a `save`?
4. ¿Cómo encuentras en el log todas las líneas de una petición?
5. ¿Por qué la prueba del controlador no necesita Oracle?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. CRUD completo con capas y DTO* | 25 | Las cinco operaciones con su código HTTP, DTO de entrada y salida separados y mapper. | Cinco operaciones con un código o capa mejorable. | Operaciones incompletas o entidad expuesta. | No hay CRUD funcional. | |
| 2. Validaciones y errores uniformes* | 25 | `400` con detalle por campo y `404` con el mismo formato; reglas alineadas con la tabla. | Validación y errores presentes, con un caso sin cubrir. | Validación parcial o errores sin formato común. | Sin validación ni manejo de errores. | |
| 3. Trazabilidad y logs* | 25 | `X-Trace-ID` en respuesta y log, y un log por escritura; un error diagnosticado con su traza. | Traza presente con logs incompletos. | Logs sin identificador de traza. | Sin evidencia de logs. | |
| 4. Pruebas de API* | 25 | Cinco o más pruebas en verde, incluido un caso inválido que no llega al servicio. | Pruebas en verde con casos parciales. | Pruebas solo del caso exitoso. | Sin pruebas. | |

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

**Resumen breve:** completaste el ciclo de vida de `Producto`: el DTO valida lo que entra, el mapper convierte sin código repetido, el manejador responde errores uniformes, cada petición deja una traza y las pruebas protegen el contrato.

**Dinámica participativa:** en una ronda, cada estudiante muestra un `X-Trace-ID` de su log y explica qué petición lo generó.

**Metacognición:** ¿qué error de hoy habrías tardado más en encontrar sin el identificador de traza?

**Proyección:** en S3 `Producto` conocerá a su `Categoria`: una relación entre entidades, con referencias validadas y sin ciclos al serializar.

## Bibliografía

- Hibernate. (s. f.). *Hibernate Validator reference guide*. https://docs.jboss.org/hibernate/validator/
- MapStruct. (s. f.). *MapStruct reference guide*. https://mapstruct.org/documentation/stable/reference/html/
- Spring. (s. f.). *Spring Boot reference documentation: Testing*. https://docs.spring.io/spring-boot/reference/testing/
- Spring. (s. f.). *Spring Framework reference documentation: Validation*. https://docs.spring.io/spring-framework/reference/core/validation.html
