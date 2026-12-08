# S13 - Optimización y preparación para producción

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una aplicación que funciona en la computadora de quien la programó todavía no está lista para nadie más. En producción, la primera carga debe ser liviana, las consultas repetidas no deben golpear la base una y otra vez, los registros deben informar sin delatar datos sensibles, el monitoreo no debe abrir puertas y ninguna contraseña puede vivir en el código. Además, el sistema debe arrancar igual en cualquier servidor. En esta sesión optimizas la aplicación y preparas su configuración de producción, con evidencias antes y después.

### 1.2 Índice

1. Lazy Loading y Code Splitting.
2. Caché del navegador.
3. Caché con Redis.
4. Logging.
5. Monitoreo básico.
6. Buenas prácticas de despliegue.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Optimizar** la aplicación Full-Stack midiendo antes y después, y **preparar** su configuración básica de producción con secretos fuera del código y un despliegue reproducible.

### 1.4 Producto de sesión

`bomerp-frontend` con la carga diferida medida, presupuestos de tamaño en `angular.json`, `environment.prod.ts` y una imagen Nginx; `bomerp-backend` con validación de caché HTTP por `ETag` en `GET /api/v1/categorias`, caché de categorías en Redis con invalidación, perfil `application-prod.yml` con secretos por variables de entorno, logs sobrios y Actuator mínimo, imagen Docker propia; y un stack de producción en `compose.yml` con `bomerp-oracle-prod`, `bomerp-keycloak-prod`, `bomerp-keycloak-db-prod`, `bomerp-redis-prod`, `bomerp-backend-prod` y `bomerp-frontend-prod`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el backend y la SPA de S11 funcionando en DEV. Leer el caso de 1.6. | Guías de S10 y S11, y esta guía. |
| Clase presencial | La preparación para producción se construye por incrementos: el docente mide y configura en vivo cada pieza y cada estudiante la replica y verifica en su equipo. | Pasos 3.1 a 3.12 de esta guía. |
| Evaluación formativa | Revisión de las mediciones antes y después y del stack de producción corriendo. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la configuración que viajó a producción sin que nadie la mirara

Un equipo copió a producción el mismo archivo de configuración que usaba en desarrollo. Con él viajaron la contraseña de la base escrita en texto plano, los registros en el nivel más detallado y el monitoreo con todos sus puntos abiertos, incluido el que muestra las variables de entorno. Nadie decidió exponer esos datos: simplemente nadie volvió a mirar el archivo. Al mismo tiempo, la pantalla de inicio descargaba la aplicación completa, aunque el usuario solo fuera a registrar una venta.

**Activación de conocimientos previos**

En S1 separaste la configuración en `application.yml` y `application-dev.yml`: ¿qué datos de `application-dev.yml` no deberían existir en un repositorio?

**Comprensión**

¿Qué tendría que cambiar en la configuración de producción para que el caso no se repita, y cómo demostrarías que la SPA no descarga pantallas que el usuario no abrió?

### 1.7 Ubicación en el curso

- Unidad: U3 - Proyecto Integrador Full-Stack.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Avance del producto en esta sesión: aplicación optimizada con evidencias y stack de producción reproducible.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Optimización y producción"] --> B["S14: Integración y estabilización"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Stack de producción de BomERP**

```mermaid
flowchart TB
    NAV["Navegador"] -->|"4300"| FE["bomerp-frontend-prod: Nginx con la SPA compilada"]
    NAV -->|"48080: login"| KC["bomerp-keycloak-prod"]
    NAV -->|"48088: API con token"| BE["bomerp-backend-prod: perfil prod"]
    BE -->|"claves públicas por red interna"| KC
    BE -->|"caché de categorías"| RD["bomerp-redis-prod"]
    BE -->|"BOMERP_APP"| OR[("bomerp-oracle-prod")]
    KC --> KDB[("bomerp-keycloak-db-prod")]
    ENV[".env: secretos fuera del repositorio"] -.-> BE
    ENV -.-> OR
    ENV -.-> KC
```

Lectura del diagrama: el navegador habla con tres puertas públicas: la SPA, Keycloak y la API. Dentro de la red de Docker, el backend consulta Redis antes que Oracle y descarga las claves de Keycloak por su nombre interno. Ningún contenedor de producción comparte nombre, puerto ni volumen con los de desarrollo, y todas las contraseñas llegan desde un archivo `.env` que no se versiona.

### 2.2 Lazy Loading y Code Splitting

**Lazy Loading** (carga diferida) descarga el código de una pantalla solo cuando el usuario navega a ella. **Code Splitting** es el mecanismo del compilador que lo hace posible: divide la aplicación en archivos independientes llamados **chunks**. En BomERP ya existe desde S7, porque cada ruta usa `loadComponent: () => import(...)`. Lo nuevo es **medirlo** y fijar un **presupuesto** (*budget*): un tamaño máximo que, si se supera, hace fallar la compilación.

### 2.3 Caché del navegador

La cabecera `Cache-Control` indica al navegador si puede reutilizar una respuesta. Con `no-cache`, el navegador guarda la respuesta pero pregunta antes de usarla; si envía el **ETag** (una huella del contenido) en `If-None-Match` y el contenido no cambió, el servidor responde `304 Not Modified` sin cuerpo.

**Tabla 2. Política de caché por tipo de recurso**

| Recurso | Cambia | Política |
|---|---|---|
| JS y CSS compilados (nombre con huella) | Nunca: un build nuevo cambia el nombre | `public, max-age=31536000, immutable` |
| `index.html` | Con cada versión | `no-cache` |
| `GET /api/v1/categorias` | Rara vez | `no-cache, private` con `ETag` |
| Ventas y demás datos transaccionales | Siempre | `no-store` (lo que Spring Security envía por defecto) |

### 2.4 Caché con Redis

**Redis** es un almacén de datos en memoria que se usa como caché del servidor: evita repetir en Oracle una consulta cuyo resultado no cambió. Se justifica cuando muchas peticiones piden **el mismo** resultado y este cambia **poco**. El costo es la **invalidación**: toda escritura sobre los datos cacheados debe borrar la entrada (`@CacheEvict`), o el usuario verá datos viejos sin ningún error.

### 2.5 Logging

En producción, el nivel de log baja a `INFO`, se apaga el SQL de Hibernate y nunca se registran contraseñas ni tokens. El `traceId` de S5 sigue en cada línea: es lo que permite seguir una petición cuando alguien reporta un error.

### 2.6 Monitoreo básico

**Actuator** expone el estado de la aplicación. En producción solo se publican `health` e `info`, y `health` no muestra detalles: los componentes internos y sus versiones son información para un atacante. Desde S10, además, todo lo que no es público pide token.

### 2.7 Buenas prácticas de despliegue

**Tabla 3. DEV frente a PROD**

| Decisión | DEV | PROD |
|---|---|---|
| Configuración | `application-dev.yml` con valores de laboratorio | `application-prod.yml` con `${VARIABLE}` |
| Secretos | Claves de laboratorio | Archivo `.env` fuera del repositorio |
| Esquema de la base | Scripts ejecutados a mano | Script de inicialización que el contenedor ejecuta al nacer |
| Swagger | Activo | Apagado |
| Arranque | `.\mvnw.cmd spring-boot:run` y `ng serve` | Imágenes Docker y `docker compose up` |
| Contenedores | Sufijo `-dev`, puertos con prefijo `3` | Sufijo `-prod`, puertos con prefijo `4` |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** optimización medida y preparación guiada del stack de producción (Producto de la sesión en 1.4).

**Propósito de la actividad:** llevar BomERP de "funciona en mi computadora" a un sistema que cualquiera puede levantar en modo producción, con cada mejora demostrada.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una medición, un cambio y la misma medición después. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Medir los chunks de la SPA.
- **3.3** Fijar presupuestos de tamaño.
- **3.4** Validar la caché del navegador con ETag.
- **3.5** Cachear las categorías en Redis.
- **3.6** Configurar el perfil de producción.
- **3.7** Crear la base de producción desde cero.
- **3.8** Empaquetar el backend en una imagen.
- **3.9** Levantar el stack de producción del backend.
- **3.10** Publicar la SPA de producción.
- **3.11** Verificar de punta a punta.
- **3.12** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S11, no desde su propio avance individual. S12 fue evaluación, sin código nuevo.

```powershell
git clone --branch s11-seguridad-frontend https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

Levanta DEV como en S11: `docker compose -f compose-dev.yml up -d`, `.\mvnw.cmd spring-boot:run` en `lp2/bomerp-backend` y `ng serve` en `lp2/bomerp-frontend`.

**Producto del paso:** inicias sesión en `http://localhost:4200` con `admin1` y ves las categorías.

### 3.2 Medir los chunks de la SPA

**Necesidad:** saber cuánto descarga la SPA al abrir y qué deja para después.

```powershell
cd lp2/bomerp-frontend
ng build
```

**Tabla 4. Chunks medidos de BomERP (build de producción)**

| Tipo | Archivo | Tamaño | Transferido (comprimido) |
|---|---|---:|---:|
| Inicial | `main` y su chunk compartido | 288 kB | 81 kB |
| Diferido | `venta-form` | 5.5 kB | 2.3 kB |
| Diferido | `venta-consulta` | 5.4 kB | 1.9 kB |
| Diferido | `producto-form` | 4.5 kB | 1.7 kB |
| Diferido | `categoria-list` | 2.5 kB | 1.1 kB |

Comprueba la carga diferida en el navegador: abre las herramientas de desarrollo (`F12`), pestaña **Network**, filtro **JS**. Entra a **Inicio**, limpia la lista y navega a **Nueva venta**: aparece un archivo nuevo, el chunk de `venta-form`.

**Producto del paso:** la tabla con tus tamaños reales y una captura de Network con el chunk descargado al navegar.

**Error frecuente:** medir con `ng serve`. El servidor de desarrollo no minifica ni comprime; los tamaños reales salen de `ng build`.

### 3.3 Fijar presupuestos de tamaño

**Necesidad:** que la compilación falle si una pantalla crece sin control.

**`angular.json`** (reemplaza `budgets` y agrega `fileReplacements` en `configurations.production`)

```json
"budgets": [
  { "type": "initial", "maximumWarning": "350kB", "maximumError": "500kB" },
  { "type": "bundle", "name": "venta-form", "maximumWarning": "10kB", "maximumError": "20kB" },
  { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
],
"fileReplacements": [
  { "replace": "src/environments/environment.ts", "with": "src/environments/environment.prod.ts" }
],
```

**`src/environments/environment.prod.ts`** (nuevo)

```typescript
export const environment = {
  apiUrl: 'http://localhost:48088/api/v1',
  keycloak: {
    issuer: 'http://localhost:48080/realms/bomerp',
    clientId: 'bomerp-frontend',
    redirectUri: 'http://localhost:4300/auth/callback',
    postLogoutRedirectUri: 'http://localhost:4300/',
  },
};
```

`ng build` usa la configuración `production` y reemplaza el archivo de ambiente; `ng serve` sigue usando `environment.ts`.

**Prueba:** cambia temporalmente el `maximumError` de `venta-form` a `4kB` y ejecuta `ng build`.

**Producto del paso:** con `4kB`, el build falla con `venta-form exceeded maximum budget. Budget 4.00 kB was not met by 1.45 kB with a total of 5.45 kB`; con `20kB`, compila. Deja `20kB`.

### 3.4 Validar la caché del navegador con ETag

**Necesidad:** que el navegador no vuelva a descargar las categorías si no cambiaron, sin arriesgar que muestre una lista vieja.

**`src/main/java/pe/edu/upeu/bomerp/HttpCacheConfig.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.filter.ShallowEtagHeaderFilter;

@Configuration
public class HttpCacheConfig {

    @Bean
    public FilterRegistrationBean<ShallowEtagHeaderFilter> etagFilter() {
        FilterRegistrationBean<ShallowEtagHeaderFilter> registro = new FilterRegistrationBean<>(new ShallowEtagHeaderFilter());
        registro.addUrlPatterns("/api/v1/categorias");
        return registro;
    }
}
```

**`src/main/java/pe/edu/upeu/bomerp/catalogo/categoria/controller/CategoriaController.java`** (reemplaza el método `listar` y agrega los imports)

```java
import org.springframework.http.CacheControl;
import org.springframework.http.ResponseEntity;
```

```java
    @Operation(summary = "Lista las categorías registradas")
    @GetMapping
    public ResponseEntity<List<CategoriaResponse>> listar() {
        return ResponseEntity.ok()
                .cacheControl(CacheControl.noCache().cachePrivate())
                .body(categoriaService.listar());
    }
```

`ShallowEtagHeaderFilter` calcula la huella del cuerpo y responde `304` si coincide con la que envía el navegador. `private` impide que un servidor intermedio comparta la respuesta entre usuarios.

**`src/test/java/pe/edu/upeu/bomerp/catalogo/categoria/controller/CacheHttpTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp.catalogo.categoria.controller;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.HttpCacheConfig;
import pe.edu.upeu.bomerp.SecurityConfig;
import pe.edu.upeu.bomerp.catalogo.categoria.dto.CategoriaResponse;
import pe.edu.upeu.bomerp.catalogo.categoria.service.CategoriaService;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;

@WebMvcTest(CategoriaController.class)
@Import({SecurityConfig.class, HttpCacheConfig.class})
@WithMockUser(roles = "VENDEDOR")
class CacheHttpTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private JwtDecoder jwtDecoder;

    @MockitoBean
    private CategoriaService categoriaService;

    @MockitoBean
    private ProductoService productoService;

    @Test
    void categoriasSinCambiosResponde304() throws Exception {
        when(categoriaService.listar()).thenReturn(List.of(new CategoriaResponse(1L, "Perifericos", "Perifericos de computo")));

        String etag = mockMvc.perform(get("/api/v1/categorias"))
                .andExpect(status().isOk())
                .andExpect(header().string("Cache-Control", "no-cache, private"))
                .andReturn().getResponse().getHeader("ETag");

        mockMvc.perform(get("/api/v1/categorias").header("If-None-Match", etag))
                .andExpect(status().isNotModified());
    }

    @Test
    void productosDeCategoriaNoSeGuardanEnCache() throws Exception {
        mockMvc.perform(get("/api/v1/categorias/1/productos"))
                .andExpect(status().isOk())
                .andExpect(header().string("Cache-Control", "no-cache, no-store, max-age=0, must-revalidate"));
    }
}
```

**Prueba:** `.\mvnw.cmd test`. En el navegador, abre **Categorías** dos veces y revisa en Network la petición `categorias`: la segunda vez muestra `304`.

**Producto del paso:** pruebas en verde y el `304` en Network.

**Error frecuente:** usar `CacheControl.maxAge(...)` en la lista de categorías. El navegador reutiliza la respuesta sin preguntar y, después de crear una categoría, la lista no la muestra hasta que vence el tiempo.

### 3.5 Cachear las categorías en Redis

**Pregunta:** la lista de categorías se pide en cada pantalla de productos, del formulario de venta y de filtros, y cambia muy poco. ¿Conviene guardarla en memoria del servidor?

**`pom.xml`** (agrega)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**`compose-dev.yml`** (agrega, dentro de `services`)

```yaml
  redis:
    image: redis:7.4-alpine
    container_name: bomerp-redis-dev
    restart: unless-stopped
    ports:
      - "36379:6379"
```

**`src/main/resources/application-dev.yml`** (agrega, dentro de `spring:`)

```yaml
  data:
    redis:
      port: 36379
  cache:
    redis:
      time-to-live: 10m
```

**`src/main/java/pe/edu/upeu/bomerp/CacheConfig.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableCaching
public class CacheConfig {
}
```

`@EnableCaching` vive en su propia clase y no en `BomerpBackendApplication`: así las pruebas `@WebMvcTest`, que no tienen Redis, no la cargan.

**`src/main/java/pe/edu/upeu/bomerp/catalogo/categoria/dto/CategoriaResponse.java`** (reemplaza la declaración de la clase)

```java
import java.io.Serializable;
```

```java
public class CategoriaResponse implements Serializable {
```

**`src/main/java/pe/edu/upeu/bomerp/catalogo/categoria/service/CategoriaServiceImpl.java`** (agrega los imports, `@Slf4j` sobre `@Service` y las anotaciones de caché)

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
```

```java
    @Override
    @Cacheable("categorias")
    @Transactional(readOnly = true)
    public List<CategoriaResponse> listar() {
        log.info("Listando categorias desde la base de datos");
        return categoriaRepository.findAll().stream()
                .map(categoriaMapper::toResponse)
                .toList();
    }
```

En `crear`, `actualizar` y `eliminar`, agrega sobre `@Transactional`:

```java
    @CacheEvict(value = "categorias", allEntries = true)
```

```powershell
docker compose -f compose-dev.yml up -d
.\mvnw.cmd spring-boot:run
```

**Prueba:** abre **Categorías** tres veces y revisa la consola del backend; luego crea una categoría y vuelve a abrir la lista. En otra terminal:

```powershell
docker exec -it bomerp-redis-dev redis-cli KEYS "*"
docker exec -it bomerp-redis-dev redis-cli TTL "categorias::SimpleKey []"
```

**Producto del paso:** la línea `Listando categorias desde la base de datos` aparece solo la primera vez; `KEYS` muestra `categorias::SimpleKey []` con un `TTL` cercano a `600`; después de crear una categoría la clave desaparece, la lista muestra la nueva categoría y la línea del log vuelve a aparecer una vez.

**Error frecuente:** `/actuator/health` responde `503` con `"status":"DOWN"` y la SPA sigue funcionando. Redis no está levantado: Actuator incluye su salud en el estado general. Ejecuta `docker compose -f compose-dev.yml up -d`.

**Error frecuente:** `SerializationException` con `NotSerializableException: ...CategoriaResponse` al listar. El caché de Redis guarda los objetos serializados con Java; el DTO debe implementar `Serializable`.

**Producto del paso:** anota en la Tabla 5 la decisión con su justificación.

**Tabla 5. Decisión sobre Redis**

| Endpoint | Se repite igual | Cambia | Decisión |
|---|---|---|---|
| `GET /api/v1/categorias` | En cada pantalla de catálogo y de venta | Rara vez | Redis con invalidación |
| `GET /api/v1/productos` | Sí | En cada venta (stock) | Sin Redis: se invalidaría casi siempre |
| `GET /api/v1/ventas/buscar` | No: cada filtro es distinto | Siempre | Sin Redis |

### 3.6 Configurar el perfil de producción

**Necesidad:** una configuración sin un solo secreto escrito, con logs sobrios, Actuator mínimo y Swagger apagado.

**`src/main/resources/application-prod.yml`** (nuevo)

```yaml
spring:
  datasource:
    url: jdbc:oracle:thin:@${DB_HOST}:${DB_PORT}/${DB_NAME}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: oracle.jdbc.OracleDriver
  jpa:
    open-in-view: false
    show-sql: false
    hibernate:
      ddl-auto: validate
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
  cache:
    redis:
      time-to-live: 10m
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${KEYCLOAK_ISSUER_URI}
          jwk-set-uri: ${KEYCLOAK_JWK_SET_URI}

app:
  cors:
    allowed-origins: ${CORS_ALLOWED_ORIGINS}

springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false

logging:
  level:
    root: INFO
    pe.edu.upeu.bomerp: INFO

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-details: never
```

`issuer-uri` es la dirección que el navegador usa para iniciar sesión y la que aparece en el campo `iss` del token; `jwk-set-uri` es la dirección por la que el backend, dentro de Docker, descarga las claves públicas. Dentro de un contenedor, `localhost` es el propio contenedor: por eso las claves se piden a `keycloak:8080`, el nombre del servicio.

**Producto del paso:** el archivo creado; se prueba en 3.11.

**Error frecuente:** el backend de producción no arranca con `Could not resolve placeholder 'CORS_ALLOWED_ORIGINS'`. Falta una variable de entorno: cada `${...}` de este archivo debe tener su valor en `compose.yml` o en `.env`.

### 3.7 Crear la base de producción desde cero

**Necesidad:** que la base de producción nazca con el esquema exacto que el código valida, sin copiar datos de prueba de DEV.

**`lp2/bomerp-backend/db/init/01_esquema.sql`** (nuevo)

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;

CREATE USER BOM_CATALOGO NO AUTHENTICATION QUOTA UNLIMITED ON USERS;
CREATE USER BOM_VENTAS NO AUTHENTICATION QUOTA UNLIMITED ON USERS;

CREATE TABLE BOM_CATALOGO.CATEGORIAS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    NOMBRE VARCHAR2(80) NOT NULL UNIQUE,
    DESCRIPCION VARCHAR2(200)
);

CREATE TABLE BOM_CATALOGO.PRODUCTOS (
    ID NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ID_CATEGORIA NUMBER NOT NULL,
    NOMBRE VARCHAR2(120) NOT NULL,
    PRECIO NUMBER(10,2) NOT NULL,
    STOCK NUMBER(10) NOT NULL,
    CONSTRAINT FK_PRODUCTO_CATEGORIA FOREIGN KEY (ID_CATEGORIA) REFERENCES BOM_CATALOGO.CATEGORIAS(ID),
    CONSTRAINT CK_PRODUCTO_PRECIO CHECK (PRECIO >= 0),
    CONSTRAINT CK_PRODUCTO_STOCK CHECK (STOCK >= 0)
);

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

GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.CATEGORIAS TO BOMERP_APP;
GRANT SELECT, INSERT, UPDATE, DELETE ON BOM_CATALOGO.PRODUCTOS TO BOMERP_APP;
GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.VENTAS TO BOMERP_APP;
GRANT SELECT, INSERT, UPDATE ON BOM_VENTAS.DETALLE_VENTAS TO BOMERP_APP;
```

La imagen de Oracle ejecuta los scripts de `/container-entrypoint-initdb.d` una sola vez, cuando la base nace, conectada como administrador a la base contenedora: por eso el script empieza entrando a `FREEPDB1`. `BOMERP_APP` lo crea la propia imagen con las variables `APP_USER` y `APP_USER_PASSWORD`, antes de ejecutar el script. Los dueños `BOM_CATALOGO` y `BOM_VENTAS` se crean `NO AUTHENTICATION`: guardan tablas, pero nadie puede iniciar sesión con ellos, así que no necesitan contraseña.

**Producto del paso:** el script con el mismo esquema que el código valida (S1, S3 y S4).

### 3.8 Empaquetar el backend en una imagen

**`lp2/bomerp-backend/Dockerfile`** (nuevo)

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /app
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw -q dependency:go-offline
COPY src src
RUN ./mvnw -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**`lp2/bomerp-backend/.dockerignore`** (nuevo)

```text
target
logs
.env
```

La primera etapa compila con el JDK; la segunda solo lleva el JRE y el `.jar`, por eso la imagen final es más liviana. Las dependencias se descargan en una capa propia, antes de copiar el código: si solo cambia el código, Docker reutiliza esa capa.

**Producto del paso:** los dos archivos; la imagen se construye en 3.9.

**Error frecuente:** `./mvnw: not found` o `/bin/sh^M: bad interpreter` al construir. Git convirtió los saltos de línea de `mvnw` al formato de Windows. Crea `lp2/bomerp-backend/.gitattributes` con la línea `mvnw text eol=lf`, ejecuta `git add --renormalize .` y vuelve a construir.

### 3.9 Levantar el stack de producción del backend

**Necesidad:** Oracle, Keycloak, Redis y el backend de producción, separados de los de DEV.

**`lp2/bomerp-backend/compose.yml`** (nuevo)

```yaml
name: bomerp-backend-prod

services:
  oracle:
    image: gvenzl/oracle-free:23
    container_name: bomerp-oracle-prod
    restart: unless-stopped
    ports:
      - "41521:1521"
    environment:
      ORACLE_PASSWORD: ${ORACLE_PASSWORD}
      APP_USER: ${DB_USERNAME}
      APP_USER_PASSWORD: ${DB_PASSWORD}
      TZ: America/Lima
    volumes:
      - oracle-data-prod:/opt/oracle/oradata
      - ./db/init:/container-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "healthcheck.sh"]
      interval: 10s
      timeout: 5s
      retries: 30
      start_period: 60s

  keycloak-db:
    image: postgres:17-alpine
    container_name: bomerp-keycloak-db-prod
    restart: unless-stopped
    ports:
      - "45432:5432"
    environment:
      POSTGRES_DB: bomerp_keycloak
      POSTGRES_USER: bomerp_keycloak
      POSTGRES_PASSWORD: ${KEYCLOAK_DB_PASSWORD}
    volumes:
      - keycloak-db-data-prod:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bomerp_keycloak -d bomerp_keycloak"]
      interval: 10s
      timeout: 5s
      retries: 10

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.0
    container_name: bomerp-keycloak-prod
    restart: unless-stopped
    command: start-dev --import-realm
    depends_on:
      keycloak-db:
        condition: service_healthy
    ports:
      - "48080:8080"
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KEYCLOAK_ADMIN_USERNAME}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db:5432/bomerp_keycloak
      KC_DB_USERNAME: bomerp_keycloak
      KC_DB_PASSWORD: ${KEYCLOAK_DB_PASSWORD}
      KC_HOSTNAME: http://localhost:48080
    volumes:
      - ./keycloak-import:/opt/keycloak/data/import

  redis:
    image: redis:7.4-alpine
    container_name: bomerp-redis-prod
    restart: unless-stopped
    ports:
      - "46379:6379"

  backend:
    build: .
    container_name: bomerp-backend-prod
    restart: unless-stopped
    depends_on:
      oracle:
        condition: service_healthy
      keycloak:
        condition: service_started
      redis:
        condition: service_started
    ports:
      - "48088:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      DB_HOST: oracle
      DB_PORT: 1521
      DB_NAME: FREEPDB1
      DB_USERNAME: ${DB_USERNAME}
      DB_PASSWORD: ${DB_PASSWORD}
      REDIS_HOST: redis
      REDIS_PORT: 6379
      KEYCLOAK_ISSUER_URI: http://localhost:48080/realms/bomerp
      KEYCLOAK_JWK_SET_URI: http://keycloak:8080/realms/bomerp/protocol/openid-connect/certs
      CORS_ALLOWED_ORIGINS: http://localhost:4300

volumes:
  oracle-data-prod:
  keycloak-db-data-prod:
```

`compose.yml`, sin sufijo, es el archivo que Docker Compose usa por defecto: producción arranca con `docker compose up`, sin `-f`. `KC_HOSTNAME` fija la dirección pública de Keycloak: los tokens llevan siempre `iss` = `http://localhost:48080/realms/bomerp`, aunque el backend hable con Keycloak por la red interna. `--import-realm` crea el realm desde `keycloak-import/` la primera vez que Keycloak arranca. Localmente se mantiene `start-dev` porque no hay certificado; en un servidor real se usa `start` con HTTPS y un certificado.

**`lp2/bomerp-backend/.env.example`** (nuevo; se versiona sin valores reales)

```text
ORACLE_PASSWORD=cambia-esta-clave
DB_USERNAME=BOMERP_APP
DB_PASSWORD=cambia-esta-clave
KEYCLOAK_DB_PASSWORD=cambia-esta-clave
KEYCLOAK_ADMIN_USERNAME=admin
KEYCLOAK_ADMIN_PASSWORD=cambia-esta-clave
```

Copia `.env.example` como `.env` y escribe tus claves. `.env` ya está en el `.gitignore` de la raíz del repositorio: nunca se sube. `DB_USERNAME` debe ser `BOMERP_APP`, porque el script de 3.7 otorga los permisos a ese usuario.

**Llevar el realm a producción.** En la consola de DEV (`http://localhost:38080`, realm `bomerp`): **Realm settings** → **Action** → **Partial export**, activa **Include groups and roles** e **Include clients** y exporta. Guarda el archivo como `lp2/bomerp-backend/keycloak-import/bomerp-realm.json`. Antes de levantar, ábrelo y reemplaza `localhost:4200` por `localhost:4300` (las direcciones de retorno de la SPA de producción) y cambia `"directAccessGrantsEnabled": true` por `false` en el cliente `bomerp-frontend`: en producción nadie envía su contraseña a la API.

```powershell
cd lp2/bomerp-backend
docker compose up -d --build
docker ps
```

La exportación parcial no incluye usuarios. Cuando `bomerp-keycloak-prod` esté arriba, entra a `http://localhost:48080` con el administrador de `.env` y crea en el realm `bomerp` los usuarios de producción con sus roles, como en S10.

**Producto del paso:** cinco contenedores, todos con sufijo `-prod`: `bomerp-oracle-prod` (`healthy`), `bomerp-keycloak-db-prod`, `bomerp-keycloak-prod`, `bomerp-redis-prod` y `bomerp-backend-prod`; `docker logs bomerp-oracle-prod` muestra `DONE: running /container-entrypoint-initdb.d/01_esquema.sql` y `DATABASE IS READY TO USE!`.

**Error frecuente:** `bomerp-backend-prod` se reinicia con `Schema-validation: missing table [BOM_CATALOGO.CATEGORIAS]`. El volumen `oracle-data-prod` ya existía de un intento anterior y el script no volvió a ejecutarse: solo corre cuando la base nace. Si la base de producción todavía no tiene datos reales, recréala con `docker compose down` y `docker volume rm bomerp-backend-prod_oracle-data-prod`.

### 3.10 Publicar la SPA de producción

**`lp2/bomerp-frontend/nginx.conf`** (nuevo)

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache";
    }

    location ~* \.(js|css|woff2?|svg|png|ico)$ {
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;
}
```

`try_files ... /index.html` hace que una ruta de la SPA, como `/ventas`, cargue la aplicación al recargar la página en lugar de dar `404`. Los archivos compilados llevan una huella en el nombre, por eso pueden guardarse un año; `index.html` se revalida siempre para descubrir la versión nueva.

**`lp2/bomerp-frontend/Dockerfile`** (nuevo)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npx ng build

FROM nginx:1.27-alpine
COPY --from=build /app/dist/bomerp-frontend/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

**`lp2/bomerp-frontend/.dockerignore`** (nuevo)

```text
node_modules
dist
.angular
```

**`lp2/bomerp-frontend/compose.yml`** (nuevo)

```yaml
name: bomerp-frontend-prod

services:
  frontend:
    build: .
    container_name: bomerp-frontend-prod
    restart: unless-stopped
    ports:
      - "4300:80"
```

La SPA tiene su propio `compose.yml` porque Nginx no llama al backend: es el navegador el que habla con `48088` y `48080`.

```powershell
cd lp2/bomerp-frontend
docker compose up -d --build
```

**Producto del paso:** `bomerp-frontend-prod` en ejecución y `http://localhost:4300` muestra la SPA.

### 3.11 Verificar de punta a punta

```powershell
curl.exe -i http://localhost:48088/actuator/health
curl.exe -i http://localhost:48088/actuator/env
curl.exe -i http://localhost:48088/swagger-ui.html
curl.exe -i http://localhost:48088/api/v1/categorias
docker logs bomerp-backend-prod --tail 20
```

**Tabla 6. Verificación del backend de producción**

| Petición | Resultado esperado | Qué demuestra |
|---|---|---|
| `/actuator/health` | `200` con `{"groups":["liveness","readiness"],"status":"UP"}`, sin detalles | Salud visible sin exponer componentes |
| `/actuator/env` | `401` | No está publicado y, además, la seguridad lo protege |
| `/swagger-ui.html` | `401` | Swagger apagado en producción |
| `/api/v1/categorias` sin token | `401` | La API sigue protegida |
| Logs | Sin líneas `DEBUG` ni SQL | Logging de producción |

Luego, en `http://localhost:4300`, inicia sesión con un usuario de producción, crea una categoría y registra una venta. En Network, las peticiones van a `localhost:48088` y la de categorías responde `304` la segunda vez.

**Producto del paso:** la Tabla 6 con tus resultados y la venta registrada desde la SPA de producción.

**Error frecuente:** la SPA de producción inicia sesión, pero todas las peticiones responden `401` y el log del backend dice `The iss claim is not valid`. Keycloak se levantó sin `KC_HOSTNAME` y el token lleva otro emisor, o `KEYCLOAK_ISSUER_URI` no coincide letra por letra con `http://localhost:48080/realms/bomerp`.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega `info` al build: muestra en `/actuator/info` la versión del `pom.xml`.
2. Mide con Network el tiempo de la primera carga de `http://localhost:4300` frente a `http://localhost:4200` y explica la diferencia.
3. Agrega un healthcheck al servicio `backend` de `compose.yml` usando `/actuator/health`.

### 3.12 Documentar y subir el avance

Agrega al `README.md` de cada proyecto las Tablas 4, 5 y 6, y los pasos para levantar producción a partir de `.env.example`. Verifica que `.env` no aparezca en `git status`.

```powershell
git status
git add .
git commit -m "S13: optimizacion medida, Redis, perfil prod y stack de produccion"
git tag s13
git push origin main --tags
```

**Producto del paso:** repositorio con la etiqueta `s13` y sin ningún secreto.

**Evidencia de aprendizaje:** chunks medidos y presupuestos que fallan al excederse, `304` con `ETag`, Redis con invalidación demostrada, perfil de producción sin secretos y el stack de producción verificado de punta a punta.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Optimiza y prepara para producción **tu proyecto**.

1. Mide los chunks de tu SPA, demuestra la carga diferida y fija presupuestos.
2. Aplica `Cache-Control` y `ETag` a una consulta que cambie poco y demuestra el `304`.
3. Mide si alguna consulta de tu proyecto justifica Redis; impleméntalo con invalidación o justifica por qué no.
4. Crea el perfil de producción, el script de la base y las imágenes del backend y la SPA.
5. Levanta tu stack de producción y verifícalo con la tabla de 3.11.

### 4.2 Propósito

Demostrar que puedes optimizar con mediciones y dejar tu proyecto listo para que cualquier persona lo levante en modo producción, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S13_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las mediciones antes y después, del código y de los contenedores de producción, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué decisión de esta sesión tomaste midiendo y no por intuición? ¿Qué dato de tu proyecto estaba a punto de llegar al repositorio y no debía?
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
- Los chunks están medidos con `ng build` y la carga diferida se demuestra en Network.
- Un presupuesto hace fallar el build al excederse.
- Se demuestra un `304` con `ETag` y una decisión sobre Redis respaldada por una medición.
- El perfil de producción no contiene ningún secreto y `.env` no está en el repositorio.
- El stack de producción corre con contenedores `-prod` y se verifica con la tabla de 3.11.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué la lista de categorías usa `no-cache` con `ETag` y no `max-age`?
2. ¿Qué pasaría si `crear` no tuviera `@CacheEvict`?
3. ¿Por qué el backend en Docker descarga las claves de `keycloak:8080` y valida el emisor `localhost:48080`?
4. ¿Cuándo se ejecuta `01_esquema.sql` y cuándo no?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Optimización del frontend medida* | 25 | Chunks medidos, carga diferida demostrada y presupuesto probado. | Medición sin presupuesto probado. | Solo la salida de `ng build`. | Sin medición. | |
| 2. Caché del navegador y del servidor* | 25 | `304` demostrado y decisión sobre Redis medida, con invalidación comprobada. | Ambas cachés sin invalidación comprobada. | Solo una de las cachés. | Sin caché. | |
| 3. Configuración de producción segura* | 25 | Secretos por variables, logs sobrios, Actuator mínimo y Swagger apagado, verificados. | Configuración correcta sin verificación. | Configuración con algún secreto escrito. | Sin perfil de producción. | |
| 4. Despliegue reproducible* | 25 | Stack `-prod` con imágenes propias, base creada por script y verificación de punta a punta. | Stack funcionando sin verificación completa. | Stack parcial. | Sin stack de producción. | |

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

**Resumen breve:** mediste la carga de la SPA y le pusiste un límite, evitaste descargas y consultas repetidas con dos niveles de caché, y dejaste un stack de producción que nace desde cero, sin secretos en el código.

**Dinámica participativa:** cada estudiante muestra una medición antes y después y explica la decisión que tomó con ella.

**Metacognición:** ¿qué parte de la configuración de producción no habrías revisado si no hubieras tenido que levantarla desde cero?

**Proyección:** en S14 incorporarás paginación, auditoría y pruebas de punta a punta, y estabilizarás el flujo principal.

## Bibliografía

- Angular. (s. f.). *Configuring application environments and budgets*. https://angular.dev/tools/cli/build
- Docker. (s. f.). *Multi-stage builds*. https://docs.docker.com/build/building/multi-stage/
- Keycloak. (s. f.). *Configuring the hostname*. https://www.keycloak.org/server/hostname
- MDN Web Docs. (s. f.). *HTTP caching*. https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
- Spring. (s. f.). *Spring Boot reference: Caching, Actuator endpoints and OAuth2 resource server*. https://docs.spring.io/spring-boot/reference/
