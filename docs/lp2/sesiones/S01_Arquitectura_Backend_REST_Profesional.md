# S1 - Arquitectura backend REST profesional

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una aplicación que crece sin estructura termina en un solo bloque que nadie se atreve a tocar. Un backend profesional se organiza desde el primer día: capas claras, módulos con una responsabilidad, configuración por ambiente y un contrato que otros pueden consumir. En esta sesión creas ese backend y expones el catálogo de solo lectura.

### 1.2 Índice

1. Estructura del proyecto backend y dependencias.
2. Configuración por ambientes, ORM, driver y conexión a Oracle.
3. Endpoint de verificación, recurso REST inicial y DTO.
4. Contrato, versionado básico de API y documentación OpenAPI.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Construir y verificar** un backend REST modular conectado a Oracle, con configuración por ambiente, recurso inicial, DTO y documentación OpenAPI.

### 1.4 Producto de sesión

`bomerp-backend` ejecutable en el puerto 8080 y 8081, conectado a `Oracle`, con salud `Actuator`, `Swagger`, lectura de categorías y productos con `DTO` y `MapStruct`, errores `404` uniformes y `ModularityTests` en verde.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Leer el sílabo de la Unidad I y el caso de 1.6. Instalar Java 21, Visual Studio Code y Docker Desktop. Define el nombre de tu proyecto. | Sílabo del curso y esta guía. |
| Clase presencial | El backend se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica, lo completa y verifica en su equipo. | Pasos 3.1 a 3.14 de esta guía. |
| Evaluación formativa | Revisión del backend ejecutando con dos instancias. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el catálogo que nadie puede cambiar

Un equipo escribió en una sola clase la consulta, las reglas y la respuesta del catálogo. Funciona, pero cada cambio rompe otra cosa, la base de datos queda expuesta tal cual al cliente y no hay forma de saber si la aplicación está sana. Otro equipo separó capas, devolvió DTO y publicó un contrato.

**Preguntas de análisis**

**Activación de conocimientos previos**

1. ¿Qué diferencia hay entre una página web y una API?
2. ¿Qué ocurre si el cliente recibe directamente las tablas de la base?

**Comprensión**

1. ¿Qué capa recibe la petición y cuál consulta la base?
2. ¿Por qué una prueba puede verificar los límites mejor que un documento?

### 1.7 Ubicación en el curso

- Unidad: U1 - Backend REST empresarial.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción.
- Producto de unidad: Backend REST empresarial con ORM, CRUD, objetos relacionados, operación cabecera–detalle, consultas, reportes, CORS, logs y pruebas.
- Avance del producto en esta sesión: proyecto backend conectado a Oracle con el catálogo de solo lectura.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: Backend base"] --> B["S2: CRUD de Producto"] --> C["S3: Objetos relacionados"] --> D["S4: Cabecera–detalle"] --> E["S5: Consultas y CORS"] --> F["S6: Evaluación U1"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Componentes del backend en la sesión**

```mermaid
flowchart TB
    CL["Cliente: Swagger o consola"] -->|HTTP + JSON| C["Controller"]
    C --> S["Service"]
    S --> M["Mapper (MapStruct)"]
    S --> R["Repository (JPA)"]
    R --> DB[("Oracle: esquema BOM_CATALOGO")]
    C -. error .-> H["GlobalExceptionHandler"]
    S -. error .-> H
```

Lectura del diagrama: el controlador recibe la petición y delega; el servicio concentra la lógica y convierte entre entidad y DTO con el *mapper*; el repositorio consulta Oracle. Los errores de cualquier capa llegan a un solo manejador. Todo esto vive en **un único proyecto** organizado en módulos.

### 2.2 Estructura del proyecto backend y dependencias

Un **backend REST** es una aplicación que expone recursos por HTTP (Hypertext Transfer Protocol) y devuelve JSON (JavaScript Object Notation). En este curso es **una sola aplicación Spring Boot** dividida en **módulos de negocio**: paquetes con una responsabilidad clara cuyos límites verifica `Spring Modulith`, en vez de documentarlos solo por convención. Es un *monolito modular*: un ejecutable, límites explícitos.

Cada módulo se organiza por **capas**:

**Tabla 2. Capas dentro de cada módulo**

| Capa | Responsabilidad | No debe |
|---|---|---|
| `controller` | Recibir la petición y devolver la respuesta. | Acceder a la base de datos. |
| `dto` | Definir lo que entra y sale por la API (Data Transfer Object). | Ser la entidad de la base. |
| `service` | Aplicar reglas y delimitar transacciones. | Conocer detalles de HTTP. |
| `mapper` | Convertir entre DTO y entidad. | Aplicar reglas. |
| `repository` | Consultar y guardar entidades. | Contener reglas de negocio. |
| `entity` | Representar las tablas. | Salir al exterior. |

Una **responsabilidad única** guía la división en módulos: un módulo administra una sola capacidad del negocio, aunque tenga varias operaciones y entidades. `catalogo` administra qué se vende, a qué precio y en qué categoría; no registra ventas.

### 2.3 Configuración por ambientes, ORM, driver y conexión a Oracle

Un **ORM** (Object-Relational Mapping) traduce entre objetos Java y tablas; aquí lo hace JPA (Jakarta Persistence API) con Hibernate. El **driver** JDBC (Java Database Connectivity) de Oracle abre la conexión. Los datos de conexión no van en el código: se declaran por **ambiente** (`application-dev.yml`) y se activan con un perfil.

La base la crea y administra BD2: el backend se conecta con un usuario técnico, `BOMERP_APP`, que **no es dueño** de las tablas y solo tiene los permisos que necesita. `ddl-auto: validate` hace que Hibernate compare las entidades con las tablas y avise si no coinciden, sin crear ni alterar nada.

### 2.4 Endpoint de verificación, recurso REST inicial y DTO

Un **endpoint de verificación** confirma que la aplicación arrancó y llega a la base de datos (`/actuator/health`). El **recurso inicial** es el primer sustantivo del dominio expuesto por la API. Un **DTO** define el contrato: la API devuelve `CategoriaResponse`, nunca la entidad, para no exponer la estructura interna ni provocar referencias circulares más adelante.

### 2.5 Contrato, versionado básico de API y documentación OpenAPI

El **contrato** incluye rutas, datos y errores. Se versiona en la URL (`/api/v1/...`), de modo que un cambio incompatible se publica como `v2` sin romper a los consumidores. **OpenAPI** describe el contrato de forma legible por máquinas; `SpringDoc` lo genera del código y lo muestra en Swagger UI.

**Tabla 3. Contrato de la sesión**

| Método y ruta | Propósito | Éxito | Error |
|---|---|---:|---|
| `GET /api/v1/categorias` | Listar categorías | 200 | 500 |
| `GET /api/v1/categorias/{id}` | Obtener una | 200 | 404 |
| `GET /api/v1/productos` | Listar productos | 200 | 500 |
| `GET /api/v1/productos/{id}` | Obtener uno | 200 | 404 |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del backend `bomerp-backend` hasta exponer el catálogo de solo lectura (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un backend que sirva de patrón para los módulos siguientes.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Cada paso indica su modo: **en vivo** (el docente escribe y tú escribes a la par) o **replica** (lo escribes tú). Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado. Las pruebas están en PowerShell; en macOS o Linux usa `curl` o Swagger.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir el proyecto, su responsabilidad y crearlo.
- **3.3** Levantar Oracle.
- **3.4** Crear los usuarios.
- **3.5** Crear las tablas y sembrar datos.
- **3.6** Configurar la aplicación.
- **3.7** Verificar salud, recarga en caliente y OpenAPI.
- **3.8** Listar categorías.
- **3.9** Obtener una categoría y responder el 404.
- **3.10** Listar productos.
- **3.11** Obtener un producto.
- **3.12** Ejecutar dos instancias.
- **3.13** Verificar los límites con Spring Modulith.
- **3.14** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
java --version
javac --version
docker version
git --version
```

Java debe mostrar la versión 21. Si falta, instálala y abre una terminal nueva:

```powershell
winget install --id EclipseAdoptium.Temurin.21.JDK --exact
winget install -e --id Microsoft.VisualStudioCode
```

En macOS: `brew install --cask temurin@21 visual-studio-code`. En Linux usa el paquete `temurin-21-jdk` del repositorio de Adoptium.

Instala las extensiones de Visual Studio Code:

```powershell
code --install-extension vscjava.vscode-java-pack
code --install-extension vmware.vscode-boot-dev-pack
```

**Producto del paso:** Java 21, Docker en ejecución, Git y Visual Studio Code con sus extensiones.

**Error frecuente:** `Ctrl+Shift+P` y "Spring" no muestran comandos. El paquete de extensiones está instalado pero deshabilitado: actívalo en el panel de extensiones.

### 3.2 Definir el proyecto, su responsabilidad y crearlo

Antes de generar código, define el **nombre de tu proyecto**: corto, en minúsculas, sin espacios, tildes ni guiones. Lo usarás durante todo el ciclo. En la clase es `bomerp`.

**Tabla 4. Dónde se usa el nombre del proyecto**

| Elemento | Patrón | Ejemplo de clase |
|---|---|---|
| Repositorio | `271ciclo4-<campus>-<proyecto>` | `271ciclo4-corp-bomerp` |
| Package base | `pe.edu.upeu.<proyecto>` | `pe.edu.upeu.bomerp` |
| Package de un módulo | `pe.edu.upeu.<proyecto>.<modulo>` | `pe.edu.upeu.bomerp.catalogo` |
| Artifact Id | `<proyecto>-backend` | `bomerp-backend` |
| Contenedor de Oracle | `<proyecto>-oracle` | `bomerp-oracle` |

Cambiar el nombre después obliga a mover carpetas y editar todos los archivos.

**Define la responsabilidad del módulo antes de crearlo.** Escríbela en una frase, y también lo que queda fuera:

```text
catalogo administra qué se vende, a qué precio y en qué categoría.
No registra ventas, compras ni usuarios.
```

Si la frase necesita un "y además", son dos módulos.

**Crear el proyecto.** En Visual Studio Code: `Ctrl+Shift+P` → **Spring Initializr: Create a Maven Project**. Genéralo en la carpeta `lp2/` de tu repositorio.

**Tabla 5. Configuración del proyecto**

| Campo | Valor |
|---|---|
| Spring Boot | 4.1.x estable, o la versión 4.x estable que ofrezca el asistente |
| Lenguaje y Java | Java, 21 |
| Group Id | `pe.edu.upeu` |
| Artifact Id | `bomerp-backend` |
| Package name | `pe.edu.upeu.bomerp` |
| Packaging | Jar |
| Dependencias | Spring Web, Validation, Lombok, Spring Boot DevTools, SpringDoc OpenAPI WebMvc UI, Spring Boot Actuator, Spring Data JPA, Oracle Driver, Spring Modulith |

Si el asistente genera `spring-boot-starter-webmvc` o varios *starters* de prueba, es lo esperado en Spring Boot 4.

**Agregar `MapStruct`.** No aparece en Spring Initializr: se agrega a mano en el `pom.xml`. Dentro de `<dependencies>`:

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.6.3</version>
</dependency>
```

En el `maven-compiler-plugin` que generó Initializr hay dos bloques `<annotationProcessorPaths>` (compilación y pruebas). En **los dos**, agrega `mapstruct-processor` **después** de `lombok`:

```xml
<annotationProcessorPaths>
    <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </path>
    <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>1.6.3</version>
    </path>
</annotationProcessorPaths>
```

Recarga el proyecto Maven en Visual Studio Code. El proyecto trae Maven Wrapper: no necesitas instalar Maven. Ejecútalo una primera vez:

```powershell
cd lp2/bomerp-backend
.\mvnw.cmd spring-boot:run
```

En macOS o Linux usa `./mvnw spring-boot:run`. Debe **fallar** con este mensaje, porque todavía no hay base de datos configurada:

```text
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.
```

**Producto del paso:** proyecto en `lp2/bomerp-backend`, con el nombre del proyecto en el package.

### 3.3 Levantar Oracle

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Una sola base para el ciclo.** BD2 y LP2 comparten la misma base de datos. Si ya levantaste el contenedor `bomerp-oracle` en BD2 S1, **no crees otro**: salta al comando de conexión.

**`compose-dev.yml`** (en `lp2/bomerp-backend`):

```yaml
name: bomerp-backend-dev

services:
  oracle:
    image: gvenzl/oracle-free:23
    container_name: bomerp-oracle
    restart: unless-stopped
    ports:
      - "1521:1521"
    environment:
      ORACLE_PASSWORD: 123456
      TZ: America/Lima
    volumes:
      - oracle-data:/opt/oracle/oradata
    healthcheck:
      test: ["CMD", "healthcheck.sh"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 60s

volumes:
  oracle-data:
```

`ORACLE_PASSWORD` es la clave de `SYS` y `SYSTEM` (el equivalente a `root`); el backend no la usa. Son claves de laboratorio: no uses claves reales en el repositorio.

```powershell
docker compose -f compose-dev.yml up -d
docker ps
```

La primera vez, Oracle tarda unos minutos en iniciar. Espera a que `docker ps` muestre `(healthy)`.

Entra como administrador y comprueba la base:

```powershell
docker exec -it bomerp-oracle sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT name, open_mode FROM v$pdbs;
```

**Producto del paso:** el prompt `SQL>` y la base `FREEPDB1` en `READ WRITE`. Déjalo abierto para los dos pasos siguientes.

**Error frecuente:** `ORA-12514` o conexión rechazada. El servicio debe ser `FREEPDB1` y el contenedor debe estar `healthy`.

### 3.4 Crear los usuarios

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** un usuario dueño de las tablas y otro, sin ese poder, para el backend (mínimo privilegio). Si ya hiciste BD2 S1, ya existen: solo verifica.

Dentro de `SQL>`, como administrador:

```sql
CREATE USER BOM_CATALOGO IDENTIFIED BY "123456" QUOTA UNLIMITED ON USERS;
CREATE USER BOMERP_APP IDENTIFIED BY "123456";

GRANT CREATE SESSION, CREATE TABLE, CREATE VIEW, CREATE PROCEDURE, CREATE TRIGGER TO BOM_CATALOGO;
GRANT CREATE SESSION TO BOMERP_APP;
```

Verifica:

```sql
SELECT username, account_status FROM dba_users WHERE username IN ('BOM_CATALOGO', 'BOMERP_APP');
```

**Producto del paso:** dos usuarios en estado `OPEN`.

**Error frecuente:** `ORA-01920: user name 'BOM_CATALOGO' conflicts with another user or role name`. Ya lo creaste antes; sigue con las tablas.

### 3.5 Crear las tablas y sembrar datos

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** tener datos que leer desde el backend, sin programar todavía el registro.

```sql
CREATE TABLE BOM_CATALOGO.CATEGORIAS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    NOMBRE VARCHAR2(80) NOT NULL UNIQUE,
    DESCRIPCION VARCHAR2(200)
);

CREATE TABLE BOM_CATALOGO.PRODUCTOS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ID_CATEGORIA NUMBER,
    NOMBRE VARCHAR2(120) NOT NULL,
    PRECIO NUMBER(10,2) NOT NULL,
    STOCK NUMBER(10) NOT NULL,
    CONSTRAINT FK_PRODUCTO_CATEGORIA FOREIGN KEY (ID_CATEGORIA) REFERENCES BOM_CATALOGO.CATEGORIAS(ID),
    CONSTRAINT CK_PRODUCTO_PRECIO CHECK (PRECIO >= 0),
    CONSTRAINT CK_PRODUCTO_STOCK CHECK (STOCK >= 0)
);

GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.CATEGORIAS TO BOMERP_APP;
GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.PRODUCTOS TO BOMERP_APP;
```

Siembra datos sin enviar los `ID`: los genera Oracle.

```sql
INSERT INTO BOM_CATALOGO.CATEGORIAS (NOMBRE, DESCRIPCION) VALUES ('Perifericos', 'Perifericos de computo');
INSERT INTO BOM_CATALOGO.CATEGORIAS (NOMBRE, DESCRIPCION) VALUES ('Oficina', 'Articulos de oficina');

INSERT INTO BOM_CATALOGO.PRODUCTOS (ID_CATEGORIA, NOMBRE, PRECIO, STOCK)
VALUES ((SELECT ID FROM BOM_CATALOGO.CATEGORIAS WHERE NOMBRE = 'Perifericos'), 'Teclado mecanico', 180.50, 25);
INSERT INTO BOM_CATALOGO.PRODUCTOS (ID_CATEGORIA, NOMBRE, PRECIO, STOCK)
VALUES ((SELECT ID FROM BOM_CATALOGO.CATEGORIAS WHERE NOMBRE = 'Perifericos'), 'Mouse optico', 45.00, 60);
INSERT INTO BOM_CATALOGO.PRODUCTOS (ID_CATEGORIA, NOMBRE, PRECIO, STOCK)
VALUES ((SELECT ID FROM BOM_CATALOGO.CATEGORIAS WHERE NOMBRE = 'Oficina'), 'Cuaderno A4', 8.90, 120);

COMMIT;
```

Verifica y sal:

```sql
SELECT ID, NOMBRE FROM BOM_CATALOGO.CATEGORIAS;
SELECT ID, NOMBRE, PRECIO, STOCK FROM BOM_CATALOGO.PRODUCTOS;
EXIT;
```

**Producto del paso:** dos categorías y tres productos.

**Error frecuente:** `ORA-01031: insufficient privileges` al crear las tablas. Conéctate como `system`: calificar `BOM_CATALOGO.` exige un privilegio que `BOM_CATALOGO` no tiene.

### 3.6 Configurar la aplicación

**Modo: en vivo.** El docente escribe y tú escribes a la par.

En `src/main/resources`, reemplaza `application.properties` por `application.yml` (elimina el `.properties`):

```yaml
spring:
  application:
    name: bomerp-backend
  profiles:
    active: dev
```

Crea `application-dev.yml`:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:oracle:thin:@localhost:1521/FREEPDB1
    username: BOMERP_APP
    password: 123456
    driver-class-name: oracle.jdbc.OracleDriver
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true
    show-sql: true
  devtools:
    restart:
      enabled: true
      quiet-period: 2s
      poll-interval: 3s
    livereload:
      enabled: true

springdoc:
  swagger-ui:
    path: /swagger-ui.html

logging:
  level:
    pe.edu.upeu.bomerp: DEBUG

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

Los valores de `quiet-period` y `poll-interval` dan tiempo a que el editor termine de compilar antes de que DevTools reinicie. Ejecuta la aplicación:

```powershell
.\mvnw.cmd spring-boot:run
```

**Producto del paso:** la aplicación arranca en el puerto 8080 y `http://localhost:8080/actuator/health` responde `"status":"UP"`.

**Error frecuente:** `ORA-01017: invalid username/password` o `ORA-12514`. Revisa el usuario `BOMERP_APP`, su clave y que el servicio sea `FREEPDB1`.

### 3.7 Verificar salud, recarga en caliente y OpenAPI

**Modo: en vivo.** El docente escribe y tú escribes a la par.

Con la aplicación corriendo, crea este controlador temporal:

**`HelloController.java`** (nuevo, en `pe.edu.upeu.bomerp`)

```java
package pe.edu.upeu.bomerp;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/api/v1/hello")
    public String holaMundo() {
        return "Hola BomERP";
    }
}
```

Al guardar, la terminal muestra que DevTools reinició la aplicación sola (`Restarting due to ... class path change`).

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/hello"
```

**Documentación OpenAPI.** Crea la configuración que da título y versión a la documentación:

**`OpenApiConfig.java`** (nuevo, en `pe.edu.upeu.bomerp`)

```java
package pe.edu.upeu.bomerp;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {

    @Bean
    OpenAPI bomErpOpenApi() {
        return new OpenAPI()
                .info(new Info()
                        .title("BomERP API")
                        .version("v1")
                        .description("Contrato REST del backend"));
    }
}
```

Abre `http://localhost:8080/swagger-ui/index.html`: aparece "BomERP API v1" con el endpoint `hello`.

**Producto del paso:** `hello` responde, DevTools reinicia solo y Swagger muestra el contrato.

### 3.8 Listar categorías

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** ver desde la API las categorías que ya están en Oracle. Es el recorrido mínimo por todas las capas.

Antes de escribir: ¿qué capa recibe la petición y cuál consulta la base?

**`catalogo/categoria/entity/Categoria.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name = "CATEGORIAS", schema = "BOM_CATALOGO")
@Getter
@Setter
@NoArgsConstructor
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    private Long id;

    @Column(name = "NOMBRE", nullable = false, length = 80)
    private String nombre;

    @Column(name = "DESCRIPCION", length = 200)
    private String descripcion;
}
```

**`catalogo/categoria/repository/CategoriaRepository.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.bomerp.catalogo.categoria.entity.Categoria;

public interface CategoriaRepository extends JpaRepository<Categoria, Long> {
}
```

**`catalogo/categoria/dto/CategoriaResponse.java`** (nuevo)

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
public class CategoriaResponse {

    private Long id;
    private String nombre;
    private String descripcion;
}
```

**`catalogo/categoria/mapper/CategoriaMapper.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.mapper;

import org.mapstruct.Mapper;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResponse;
import pe.edu.upeu.bomerp.catalogo.categoria.entity.Categoria;

@Mapper(componentModel = "spring")
public interface CategoriaMapper {

    CategoriaResponse toResponse(Categoria categoria);
}
```

**`catalogo/categoria/service/CategoriaService.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.service;

import java.util.List;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResponse;

public interface CategoriaService {

    List<CategoriaResponse> listar();
}
```

**`catalogo/categoria/service/CategoriaServiceImpl.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.service;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResponse;
import pe.edu.upeu.bomerp.catalogo.categoria.mapper.CategoriaMapper;
import pe.edu.upeu.bomerp.catalogo.categoria.repository.CategoriaRepository;

@Service
@RequiredArgsConstructor
public class CategoriaServiceImpl implements CategoriaService {

    private final CategoriaRepository categoriaRepository;
    private final CategoriaMapper categoriaMapper;

    @Override
    @Transactional(readOnly = true)
    public List<CategoriaResponse> listar() {
        return categoriaRepository.findAll().stream()
                .map(categoriaMapper::toResponse)
                .toList();
    }
}
```

**`catalogo/categoria/controller/CategoriaController.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResponse;
import pe.edu.upeu.bomerp.catalogo.categoria.service.CategoriaService;

@Tag(name = "Categorías")
@RestController
@RequestMapping("/api/v1/categorias")
@RequiredArgsConstructor
public class CategoriaController {

    private final CategoriaService categoriaService;

    @Operation(summary = "Lista las categorías registradas")
    @GetMapping
    public List<CategoriaResponse> listar() {
        return categoriaService.listar();
    }
}
```

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/categorias"
```

**Producto del paso:** la respuesta trae las categorías sembradas, sin exponer la entidad.

**Error frecuente:** `No qualifying bean of type '...CategoriaMapper'`. Falta `mapstruct-processor` en el `pom.xml`. Si ya está, detén la aplicación y vuelve a ejecutarla para que genere la implementación.

**Error frecuente:** `Schema-validation: missing column`. El nombre de una columna en la entidad no coincide con la tabla.

### 3.9 Obtener una categoría y responder el 404

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** pedir una sola categoría y responder bien cuando no existe, con un mensaje que el cliente pueda entender.

**`exception/ResourceNotFoundException.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.exception;

public class ResourceNotFoundException extends RuntimeException {

    public ResourceNotFoundException(String mensaje) {
        super(mensaje);
    }
}
```

**`exception/GlobalExceptionHandler.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.exception;

import java.time.Instant;
import java.util.HashMap;
import java.util.Map;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(ResourceNotFoundException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", Instant.now().toString());
        body.put("status", HttpStatus.NOT_FOUND.value());
        body.put("error", "Not Found");
        body.put("message", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(body);
    }
}
```

**`catalogo/categoria/service/CategoriaService.java`** (agrega)

Dentro de la clase:

```java
    CategoriaResponse obtener(Long id);
```

**`catalogo/categoria/service/CategoriaServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.categoria.entity.Categoria;
import pe.edu.upeu.bomerp.exception.ResourceNotFoundException;
```

Dentro de la clase:

```java
    @Override
    @Transactional(readOnly = true)
    public CategoriaResponse obtener(Long id) {
        return categoriaMapper.toResponse(buscarOFallar(id));
    }

    private Categoria buscarOFallar(Long id) {
        return categoriaRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Categoria no encontrada: " + id));
    }
```

**`catalogo/categoria/controller/CategoriaController.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.web.bind.annotation.PathVariable;
```

Dentro de la clase:

```java
    @Operation(summary = "Consulta una categoría por id")
    @GetMapping("/{id}")
    public CategoriaResponse obtener(@PathVariable Long id) {
        return categoriaService.obtener(id);
    }
```

`exception` es un paquete compartido por todos los módulos. Declara en un archivo nuevo que es **abierto**, para que Spring Modulith permita usarlo desde cualquier módulo:

**`exception/package-info.java`** (nuevo)

```java
@org.springframework.modulith.ApplicationModule(type = org.springframework.modulith.ApplicationModule.Type.OPEN)
package pe.edu.upeu.bomerp.exception;
```

**Prueba:**

```powershell
curl.exe -i http://localhost:8080/api/v1/categorias/1
curl.exe -i http://localhost:8080/api/v1/categorias/9999
```

**Producto del paso:** `200` con la categoría 1 y `404` con el mensaje "Categoria no encontrada: 9999".

### 3.10 Listar productos

**Modo: en vivo.** El docente escribe y tú escribes a la par. Es el mismo patrón de 3.8. En este punto `Producto` **no conoce** `Categoria`: la relación se construye en S3.

**Necesidad:** exponer el segundo recurso del catálogo con las mismas capas.

**`catalogo/producto/entity/Producto.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Table(name = "PRODUCTOS", schema = "BOM_CATALOGO")
@Getter
@Setter
@NoArgsConstructor
public class Producto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "ID")
    private Long id;

    @Column(name = "NOMBRE", nullable = false, length = 120)
    private String nombre;

    @Column(name = "PRECIO", nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(name = "STOCK", nullable = false)
    private Integer stock;
}
```

**`catalogo/producto/repository/ProductoRepository.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import pe.edu.upeu.bomerp.catalogo.producto.entity.Producto;

public interface ProductoRepository extends JpaRepository<Producto, Long> {
}
```

**`catalogo/producto/dto/ProductoResponse.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.dto;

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
public class ProductoResponse {

    private Long id;
    private String nombre;
    private BigDecimal precio;
    private Integer stock;
}
```

**`catalogo/producto/mapper/ProductoMapper.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.mapper;

import org.mapstruct.Mapper;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.entity.Producto;

@Mapper(componentModel = "spring")
public interface ProductoMapper {

    ProductoResponse toResponse(Producto producto);
}
```

**`catalogo/producto/service/ProductoService.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.service;

import java.util.List;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;

public interface ProductoService {

    List<ProductoResponse> listar();
}
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.service;

import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.mapper.ProductoMapper;
import pe.edu.upeu.bomerp.catalogo.producto.repository.ProductoRepository;

@Service
@RequiredArgsConstructor
public class ProductoServiceImpl implements ProductoService {

    private final ProductoRepository productoRepository;
    private final ProductoMapper productoMapper;

    @Override
    @Transactional(readOnly = true)
    public List<ProductoResponse> listar() {
        return productoRepository.findAll().stream()
                .map(productoMapper::toResponse)
                .toList();
    }
}
```

**`catalogo/producto/controller/ProductoController.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.producto.controller;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import pe.edu.upeu.bomerp.catalogo.producto.dto.ProductoResponse;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;

@Tag(name = "Productos")
@RestController
@RequestMapping("/api/v1/productos")
@RequiredArgsConstructor
public class ProductoController {

    private final ProductoService productoService;

    @Operation(summary = "Lista los productos registrados")
    @GetMapping
    public List<ProductoResponse> listar() {
        return productoService.listar();
    }
}
```

**Prueba:**

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/v1/productos"
```

**Producto del paso:** los tres productos sembrados, sin exponer la entidad.

### 3.11 Obtener un producto

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña. Es el mismo patrón de 3.9.

**`catalogo/producto/service/ProductoService.java`** (agrega)

Dentro de la clase:

```java
    ProductoResponse obtener(Long id);
```

**`catalogo/producto/service/ProductoServiceImpl.java`** (agrega)

Arriba, con los otros `import`:

```java
import pe.edu.upeu.bomerp.catalogo.producto.entity.Producto;
import pe.edu.upeu.bomerp.exception.ResourceNotFoundException;
```

Dentro de la clase:

```java
    @Override
    @Transactional(readOnly = true)
    public ProductoResponse obtener(Long id) {
        return productoMapper.toResponse(buscarOFallar(id));
    }

    private Producto buscarOFallar(Long id) {
        return productoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Producto no encontrado: " + id));
    }
```

**`catalogo/producto/controller/ProductoController.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.web.bind.annotation.PathVariable;
```

Dentro de la clase:

```java
    @Operation(summary = "Consulta un producto por id")
    @GetMapping("/{id}")
    public ProductoResponse obtener(@PathVariable Long id) {
        return productoService.obtener(id);
    }
```

**Prueba:**

```powershell
curl.exe -i http://localhost:8080/api/v1/productos/1
curl.exe -i http://localhost:8080/api/v1/productos/9999
```

**Producto del paso:** `200` con el producto 1 y `404` con "Producto no encontrado: 9999".

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega `@Operation` con un resumen a `hello` y revisa cómo cambia Swagger.
2. Crea un perfil `prod` en `application-prod.yml` con la conexión tomada de variables de entorno.
3. Agrega `GET /api/v1/productos/{id}/valor-inventario` que devuelva `precio * stock`.

### 3.12 Ejecutar dos instancias

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña.

Un backend debe poder escalar horizontalmente: varias copias idénticas, cada una en su puerto. Con el puerto fijo en `8080`, una segunda copia no arranca. Abre **otra terminal** en la carpeta del proyecto:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"
```

En macOS o Linux: `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8081`.

```powershell
Invoke-RestMethod -Uri "http://localhost:8081/api/v1/hello"
Invoke-RestMethod -Uri "http://localhost:8081/actuator/health"
```

**Producto del paso:** las dos instancias (8080 y 8081) responden, conectadas a la misma base.

**Error frecuente:** `Port 8080 was already in use`. La primera instancia sigue en ese puerto: levanta la segunda en 8081. Cierra la segunda con `Ctrl+C` antes de seguir.

### 3.13 Verificar los límites con Spring Modulith

**Modo: en vivo.** El docente escribe y tú escribes a la par.

Los límites entre módulos no se dejan en un documento: se **verifican** con una prueba. Crea:

**`src/test/java/pe/edu/upeu/bomerp/ModularityTests.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

class ModularityTests {

    ApplicationModules modules = ApplicationModules.of(BomerpBackendApplication.class);

    @Test
    void verifiesModularStructure() {
        modules.verify();
    }
}
```

Si tu clase principal tiene otro nombre, usa el que generó Initializr. Ejecuta la prueba:

```powershell
.\mvnw.cmd test -Dtest=ModularityTests
```

**Producto del paso:** la prueba termina en `BUILD SUCCESS`. Para ver que la regla protege, escribe en `CategoriaController` un `import` de `ProductoRepository` y vuelve a ejecutarla: debe fallar si ese acceso cruza un límite. Revierte el cambio.

### 3.14 Documentar y subir el avance

Crea `lp2/bomerp-backend/README.md` con: la responsabilidad del módulo, requisitos, cómo levantar Oracle y la aplicación, tabla de endpoints y cómo comprobar la salud.

Verifica que `target/`, `logs/` y `.env` estén en `.gitignore` y sube el avance:

```powershell
git add .
git commit -m "S1: backend base con catalogo de solo lectura"
git tag s01
git push origin main --tags
```

**Producto del paso:** repositorio en GitHub con el backend, su `README.md` y la etiqueta `s01`.

**Evidencia de aprendizaje:** backend arrancado con dos instancias, salud `UP`, categorías y productos listados desde Oracle, `404` controlado, Swagger con el contrato y `ModularityTests` en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Construye el backend de **tu proyecto** desde cero y expón su primer recurso de solo lectura.

1. Define el nombre de tu proyecto y la responsabilidad de tu primer módulo, en una frase y con lo que queda fuera.
2. Crea el proyecto con tu nombre en el package.
3. Conéctalo a una base Oracle con tu propio esquema, tablas y datos de prueba.
4. Expón un recurso con `DTO`, mapper, servicio y controlador, y el `404` controlado.
5. Documenta el contrato en Swagger y verifica los límites con `ModularityTests`.

### 4.2 Propósito

Demostrar que puedes construir un backend modular sin seguir la guía paso a paso, sobre un problema propio.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S01_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el controlador devuelve un DTO y no la entidad? ¿Qué problema evita verificar los límites con una prueba?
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
- El nombre del proyecto del equipo aparece en el package, el Artifact Id y el repositorio.
- El `README.md` declara la responsabilidad del módulo y lo que queda fuera.
- El backend arranca desde cero siguiendo su `README.md`.
- Hay evidencia de un caso de éxito y de un `404`.
- Se ven dos instancias respondiendo en puertos distintos.
- `ModularityTests` termina en verde.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Cuál es la responsabilidad de tu módulo y qué dejaste fuera por pertenecer a otro?
2. ¿Por qué el servicio devuelve un DTO?
3. ¿Qué hace `ddl-auto: validate` y por qué no `update`?
4. ¿Por qué el backend se conecta con `BOMERP_APP` y no con `SYSTEM`?
5. ¿Qué verifica `ModularityTests`?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Backend configurado y conectado a la base* | 25 | Arranca por ambiente, conecta con un usuario de mínimo privilegio y la salud es `UP`. | Arranca y conecta, con configuración parcial. | Arranca solo con ayuda o sin salud verificable. | No conecta. | |
| 2. Recurso REST con DTO y capas* | 25 | Controller, service, mapper y repository separados; el cliente nunca recibe la entidad. | Capas presentes con una mezcla menor. | Capas mezcladas o entidad expuesta. | No hay recurso funcional. | |
| 3. Errores controlados y contrato documentado* | 25 | `404` uniforme y Swagger con el contrato completo. | Uno de los dos está completo. | Documentación o errores incompletos. | Sin evidencia. | |
| 4. Ejecución reproducible y límites verificados* | 25 | Se reproduce con el `README.md`, hay dos instancias y `ModularityTests` en verde. | Reproducible con vacíos menores. | Solo una instancia o sin prueba de límites. | No se puede reproducir. | |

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

**Resumen breve:** construiste un backend modular con una sola responsabilidad por módulo, datos propios en Oracle, un contrato versionado y límites verificados por una prueba.

**Dinámica participativa:** en una ronda, cada estudiante dice en una frase qué dejó fuera de su módulo y por qué.

**Metacognición:** ¿en qué paso te trabaste y cómo lo resolviste?

**Proyección:** hoy solo se lee. En S2 se completa el CRUD de `Producto` con validaciones, errores y pruebas.

## Bibliografía

- Oracle. (s. f.). *Oracle Database Free documentation*. https://docs.oracle.com/en/database/oracle/oracle-database/
- Spring. (s. f.). *Spring Boot reference documentation*. https://docs.spring.io/spring-boot/
- Spring. (s. f.). *Spring Modulith reference documentation*. https://docs.spring.io/spring-modulith/reference/
- Springdoc. (s. f.). *SpringDoc OpenAPI documentation*. https://springdoc.org/
