# S10 - Seguridad backend

*Por: Angel Sullon Macalupu @asullom - 2027*

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Hasta hoy, cualquiera que conozca la dirección del backend puede registrar productos, vender o anular ventas. Un sistema empresarial necesita saber quién hace cada petición y si tiene permiso para hacerla, sin que cada aplicación guarde contraseñas por su cuenta. En esta sesión delegas la identidad en un servidor especializado y proteges cada endpoint según el rol de quien llama.

### 1.2 Índice

1. Usuarios y hash de contraseñas.
2. Autenticación con JWT.
3. Roles y permisos.
4. Protección de endpoints.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** la autenticación con JWT y la autorización por roles sobre los endpoints del backend, usando un servidor de identidad que gestiona los usuarios y sus contraseñas.

### 1.4 Producto de sesión

Keycloak con su propia base PostgreSQL en `compose-dev.yml`; realm `bomerp` con los roles `ADMIN`, `SUPERVISOR` y `VENDEDOR`, el cliente `bomerp-frontend` y tres usuarios; `bomerp-backend` como servidor de recursos que valida el JWT y aplica permisos por rol a cada endpoint; Swagger con el botón **Authorize**; y `SeguridadTest` y `RolesDelTokenTest` en verde.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el backend de U1 y sus pruebas en verde. Descargar con anticipación las imágenes de Keycloak y PostgreSQL. Leer el caso de 1.6. | Guías de U1 y esta guía. |
| Clase presencial | La seguridad se construye por incrementos: el docente configura en vivo cada pieza y cada estudiante la replica y la verifica en su equipo. | Pasos 3.1 a 3.12 de esta guía. |
| Evaluación formativa | Revisión de un token real, un `401`, un `403` y una operación permitida por rol. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la tabla de usuarios con contraseñas legibles

Una empresa guardaba los usuarios de su sistema en una tabla con la contraseña tal como se escribía. Un respaldo de la base terminó en una memoria USB perdida, y con él todas las contraseñas; muchos empleados usaban la misma en su correo. Además, cualquier usuario autenticado podía anular ventas: el sistema solo preguntaba "¿quién eres?", nunca "¿puedes hacer esto?".

**Activación de conocimientos previos**

En LP1 construiste un inicio de sesión: ¿dónde y cómo guardabas la contraseña?

**Comprensión**

¿Qué dos preguntas distintas debe responder el sistema antes de anular una venta?

### 1.7 Ubicación en el curso

- Unidad: U2 - Frontend SPA empresarial seguro.
- Producto del curso: Aplicación Full-Stack empresarial integrada, optimizada, monitoreada, estabilizada y preparada para producción, con evidencias y sustentación técnica.
- Producto de unidad: Frontend SPA empresarial seguro, conectado al backend, con navegación modular, CRUD de tablas independientes y dependientes, formularios transaccionales, consultas, reportes y control de acceso.
- Avance del producto en esta sesión: backend protegido con JWT y permisos por rol.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: SPA y CRUD independiente"] --> B["S8: CRUD dependiente"] --> C["S9: Cabecera–detalle y reportes"] --> D["S10: Seguridad backend"] --> E["S11: Seguridad frontend"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Autenticación con Keycloak y autorización en el backend**

```mermaid
flowchart TB
    C["Cliente: curl hoy, la SPA en S11"] -->|"1. usuario y contraseña"| KC["Keycloak: realm bomerp"]
    KC --> KDB[("PostgreSQL de Keycloak: usuarios y hash")]
    KC -->|"2. JWT firmado con roles"| C
    C -->|"3. Authorization: Bearer JWT"| API["bomerp-backend: servidor de recursos"]
    API -->|"4. valida la firma con las claves públicas del realm"| KC
    API --> SEC["SecurityConfig: ¿el rol puede hacer esto?"]
    SEC -->|"sí"| CTRL["Controladores"]
    SEC -->|"no"| E["401 o 403"]
```

Lectura del diagrama: el backend nunca ve contraseñas. El cliente se autentica con Keycloak y recibe un token firmado que lleva sus roles. En cada petición, el backend verifica la firma del token con las claves públicas de Keycloak y decide, según el rol, si deja pasar la petición al controlador.

### 2.2 Usuarios y hash de contraseñas

Un **hash** es el resultado de aplicar a la contraseña una función de una sola vía: con el hash se puede comprobar una contraseña, pero no recuperarla. Los algoritmos para contraseñas (Argon2, PBKDF2, BCrypt) son lentos a propósito y agregan una **sal** distinta por usuario, para que adivinar millones de contraseñas sea impráctico. Un **servidor de identidad** como Keycloak gestiona los usuarios, guarda solo el hash y aplica políticas de contraseña; las aplicaciones no almacenan contraseñas.

### 2.3 Autenticación con JWT

Un **JWT** (JSON Web Token) es un token firmado con tres partes separadas por puntos: encabezado, contenido (*claims*) y firma. Lleva quién es el usuario (`sub`, `preferred_username`), cuándo vence (`exp`) y sus roles (`realm_access.roles`). Cualquiera puede **leerlo**, pero nadie puede **modificarlo** sin invalidar la firma. Keycloak lo emite siguiendo **OpenID Connect** (OIDC), un estándar sobre OAuth 2.0.

Un backend que acepta tokens y no los emite es un **servidor de recursos** (*resource server*): no tiene sesión ni inicio de sesión propio; es *stateless*, como decidió ADS en S4.

### 2.4 Roles y permisos

Un **rol** agrupa permisos según la función de la persona. Un **permiso** es la autorización para una operación concreta:

**Tabla 2. Permisos por rol en BomERP**

| Operación | `VENDEDOR` | `SUPERVISOR` | `ADMIN` |
|---|:---:|:---:|:---:|
| Consultar categorías y productos | Sí | Sí | Sí |
| Registrar, editar y eliminar catálogo | No | No | Sí |
| Registrar ventas | Sí | Sí | No |
| Consultar ventas | Sí | Sí | Sí |
| Anular ventas | No | Sí | Sí |
| Ver reportes de ventas | No | Sí | Sí |

### 2.5 Protección de endpoints

Spring Security evalúa cada petición contra una lista de reglas, **en orden**: la primera que coincide decide. Las reglas específicas van primero y la general (`anyRequest().authenticated()`) al final.

**Tabla 3. Respuestas de seguridad**

| Código | Significa | Cuándo |
|---:|---|---|
| 401 Unauthorized | No sé quién eres | Sin token, token vencido o firma inválida |
| 403 Forbidden | Sé quién eres, pero no puedes | El rol no tiene permiso para esa operación |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** integración guiada de Keycloak y protección de los endpoints de `bomerp-backend` (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar el backend listo para que la SPA inicie sesión en S11 y para que cada rol vea solo lo que le corresponde.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una pieza, su configuración y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Levantar Keycloak con su propia base.
- **3.3** Crear el realm y los roles.
- **3.4** Crear el cliente.
- **3.5** Crear los usuarios.
- **3.6** Obtener y leer un token.
- **3.7** Convertir el backend en servidor de recursos.
- **3.8** Proteger los endpoints por rol.
- **3.9** Probar con tokens reales.
- **3.10** Autorizar Swagger.
- **3.11** Probar la seguridad automáticamente.
- **3.12** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Punto de partida común: todo el equipo comienza exactamente desde donde quedó S9, no desde su propio avance individual.

```powershell
git clone --branch s09-formularios-cabecera-detalle https://github.com/upeu271/271ciclo4-corp-bomerp.git
```

```powershell
.\mvnw.cmd test
docker images | Select-String "keycloak|postgres"
```

**Producto del paso:** las pruebas de U1 en verde. Si las imágenes `quay.io/keycloak/keycloak:26.8.0` y `postgres:17-alpine` no están, se descargarán en el paso siguiente.

### 3.2 Levantar Keycloak con su propia base

**Necesidad:** un servidor de identidad con su propia base de datos, separada de Oracle: si la base de la aplicación cae, las identidades siguen a salvo, y viceversa.

**`compose-dev.yml`** (agrega)

Dentro de `services`, después de `oracle`:

```yaml
  keycloak-db:
    image: postgres:17-alpine
    container_name: bomerp-keycloak-db-dev
    restart: unless-stopped
    ports:
      - "35432:5432"
    environment:
      POSTGRES_DB: bomerp_keycloak
      POSTGRES_USER: bomerp_keycloak
      POSTGRES_PASSWORD: 123456
    volumes:
      - keycloak-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bomerp_keycloak -d bomerp_keycloak"]
      interval: 10s
      timeout: 5s
      retries: 10

  keycloak:
    image: quay.io/keycloak/keycloak:26.8.0
    container_name: bomerp-keycloak-dev
    restart: unless-stopped
    command: start-dev
    depends_on:
      keycloak-db:
        condition: service_healthy
    ports:
      - "38080:8080"
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin123
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://keycloak-db:5432/bomerp_keycloak
      KC_DB_USERNAME: bomerp_keycloak
      KC_DB_PASSWORD: 123456
```

Y en `volumes`, al final del archivo:

```yaml
  keycloak-db-data:
```

El puerto del host es `38080` y no `8080`, porque `8080` ya lo usa el backend. `start-dev` es el modo de desarrollo (sin HTTPS obligatorio); producción usa `start` con HTTPS, en U3.

```powershell
docker compose -f compose-dev.yml up -d
docker ps
```

**Producto del paso:** `bomerp-keycloak-dev` y `bomerp-keycloak-db-dev` en ejecución, y la consola en `http://localhost:38080` con el usuario `admin` y la clave `admin123`.

**Error frecuente:** la consola no abre y `docker logs bomerp-keycloak-dev` muestra `Connection refused` hacia la base. Keycloak arrancó antes que PostgreSQL: el `depends_on` con `service_healthy` lo evita; espera a que la base esté `healthy` y reinicia el contenedor de Keycloak.

### 3.3 Crear el realm y los roles

Un **realm** es un espacio aislado de usuarios, roles y clientes. El realm `master` es solo para administrar Keycloak; la aplicación usa el suyo.

1. En la consola, abre el selector de realms (arriba a la izquierda) → **Create realm**. *Realm name*: `bomerp` → **Create**.
2. Con `bomerp` como realm activo: **Realm roles** → **Create role**, y crea `ADMIN`, `SUPERVISOR` y `VENDEDOR`.
3. **Realm settings** → **Tokens**: revisa *Access Token Lifespan* (por defecto, 5 minutos).

**Producto del paso:** el realm `bomerp` con sus tres roles.

### 3.4 Crear el cliente

Un **cliente** es la aplicación que pide tokens. La SPA de S11 será un cliente **público**: corre en el navegador y no puede guardar un secreto.

1. **Clients** → **Create client**. *Client type*: `OpenID Connect`; *Client ID*: `bomerp-frontend` → **Next**.
2. *Client authentication*: **Off**. *Authentication flow*: deja **Standard flow** y marca **Direct access grants** → **Next**.
3. *Valid redirect URIs*: `http://localhost:4200/*`; *Valid post logout redirect URIs*: `http://localhost:4200/*`; *Web origins*: `http://localhost:4200` → **Save**.
4. En la pestaña **Advanced** del cliente, en *Proof Key for Code Exchange Code Challenge Method*, elige `S256` → **Save**.

*Direct access grants* permite pedir un token enviando usuario y contraseña directamente, sin pasar por la pantalla de Keycloak. Se activa solo para probar desde la terminal en desarrollo; la SPA usará el *Standard flow* con PKCE (Proof Key for Code Exchange) en S11, y en producción se desactiva.

**Producto del paso:** el cliente `bomerp-frontend`, público, con PKCE obligatorio.

### 3.5 Crear los usuarios

Por cada usuario de la Tabla 4: **Users** → **Add user**; completa *Username*, *Email*, *First name* y *Last name*, marca *Email verified* → **Create**. Luego, pestaña **Credentials** → **Set password**: `Bomerp2027!` con *Temporary* en **Off**. Por último, pestaña **Role mapping** → **Assign role** → filtro **Realm roles** → elige su rol.

**Tabla 4. Usuarios de laboratorio**

| Username | Email | Rol |
|---|---|---|
| `vendedor1` | `vendedor1@bomerp.com` | `VENDEDOR` |
| `supervisor1` | `supervisor1@bomerp.com` | `SUPERVISOR` |
| `admin1` | `admin1@bomerp.com` | `ADMIN` |

Son claves de laboratorio: nunca uses claves reales en una guía ni en el repositorio.

**Producto del paso:** tres usuarios con su rol. En **Realm settings** → **Policies** → **Password policy** puedes ver y endurecer las reglas de contraseña del realm; Keycloak guarda solo el hash.

**Error frecuente:** al pedir el token en 3.6 responde `"Account is not fully set up"`. Al usuario le falta *First name*, *Last name* o *Email*, o la contraseña quedó como *Temporary*: Keycloak le exige completar su perfil antes de emitirle un token.

### 3.6 Obtener y leer un token

```powershell
$login = Invoke-RestMethod -Method Post -Uri "http://localhost:38080/realms/bomerp/protocol/openid-connect/token" `
  -ContentType "application/x-www-form-urlencoded" `
  -Body "grant_type=password&client_id=bomerp-frontend&username=vendedor1&password=Bomerp2027!"
$login.access_token
```

Lee el contenido del token (la parte del medio, en Base64):

```powershell
$partes = $login.access_token.Split('.')
$medio = $partes[1].Replace('-', '+').Replace('_', '/')
$medio = $medio.PadRight($medio.Length + (4 - $medio.Length % 4) % 4, '=')
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($medio)) | ConvertFrom-Json | Select-Object iss, preferred_username, realm_access, exp
```

**Producto del paso:** `iss` es `http://localhost:38080/realms/bomerp`, `preferred_username` es `vendedor1` y `realm_access.roles` incluye `VENDEDOR`. El token se puede leer sin ninguna clave: por eso nunca debe llevar datos secretos.

### 3.7 Convertir el backend en servidor de recursos

**Necesidad:** que el backend exija un token válido emitido por el realm `bomerp`.

**`pom.xml`** (agrega)

Dentro de `<dependencies>`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

**`src/main/resources/application-dev.yml`** (agrega)

Dentro de `spring:`:

```yaml
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:38080/realms/bomerp
```

Con `issuer-uri`, el backend descarga de Keycloak las claves públicas del realm y rechaza cualquier token que no esté firmado por él o cuyo `iss` no coincida.

Recarga Maven y reinicia el backend.

```powershell
curl.exe -i http://localhost:8080/api/v1/productos
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
```

**Producto del paso:** la API responde `401` sin token. La salud también queda protegida hasta el paso siguiente.

### 3.8 Proteger los endpoints por rol

**Necesidad:** traducir la Tabla 2 a reglas. Keycloak envía los roles en `realm_access.roles`; Spring Security espera autoridades con el prefijo `ROLE_`. Un convertidor los une.

**`SecurityConfig.java`** (nuevo, en `pe.edu.upeu.bomerp`)

```java
package pe.edu.upeu.bomerp;

import java.util.Collection;
import java.util.List;
import java.util.Map;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(jwt -> {
            Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
            if (realmAccess == null || !(realmAccess.get("roles") instanceof Collection<?> roles)) {
                return List.<GrantedAuthority>of();
            }
            return roles.stream()
                    .map(rol -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + rol))
                    .toList();
        });
        return converter;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, JwtAuthenticationConverter converter) throws Exception {
        http
                .cors(Customizer.withDefaults())
                .csrf(csrf -> csrf.disable())
                .sessionManagement(sesion -> sesion.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health", "/swagger-ui.html", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/v1/categorias/**", "/api/v1/productos/**").authenticated()
                        .requestMatchers("/api/v1/categorias/**", "/api/v1/productos/**").hasRole("ADMIN")
                        .requestMatchers(HttpMethod.PATCH, "/api/v1/ventas/*/anular").hasAnyRole("SUPERVISOR", "ADMIN")
                        .requestMatchers("/api/v1/ventas/reportes/**").hasAnyRole("SUPERVISOR", "ADMIN")
                        .requestMatchers(HttpMethod.POST, "/api/v1/ventas").hasAnyRole("VENDEDOR", "SUPERVISOR")
                        .requestMatchers("/api/v1/ventas/**").hasAnyRole("VENDEDOR", "SUPERVISOR", "ADMIN")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> jwt.jwtAuthenticationConverter(converter)));
        return http.build();
    }
}
```

**Tabla 5. Decisiones de `SecurityConfig`**

| Línea | Por qué |
|---|---|
| `cors(Customizer.withDefaults())` | La seguridad respeta el CORS de S5; sin esto, la petición previa del navegador recibiría `401` |
| `csrf(csrf -> csrf.disable())` | CSRF protege sesiones con cookie; aquí no hay cookie, el token viaja en una cabecera |
| `STATELESS` | El backend no crea sesiones: cada petición se valida por su token |
| `permitAll()` para salud y Swagger | Deben responder sin iniciar sesión |
| Reglas de ventas en ese orden | `/ventas/*/anular` y `/ventas/reportes/**` van antes que la regla general de `/ventas/**` |

**Producto del paso:** el backend arranca y `/actuator/health` vuelve a responder sin token.

**Error frecuente:** un supervisor recibe `403` al anular. La regla general `/api/v1/ventas/**` quedó **antes** que la de `anular`: la primera regla que coincide decide.

### 3.9 Probar con tokens reales

```powershell
function Obtener-Token($usuario) {
  (Invoke-RestMethod -Method Post -Uri "http://localhost:38080/realms/bomerp/protocol/openid-connect/token" `
    -ContentType "application/x-www-form-urlencoded" `
    -Body "grant_type=password&client_id=bomerp-frontend&username=$usuario&password=Bomerp2027!").access_token
}
$vendedor = Obtener-Token "vendedor1"
$admin = Obtener-Token "admin1"

curl.exe -i http://localhost:8080/api/v1/productos -H "Authorization: Bearer $vendedor"
curl.exe -i -X DELETE http://localhost:8080/api/v1/productos/3 -H "Authorization: Bearer $vendedor"
curl.exe -i -X PATCH http://localhost:8080/api/v1/ventas/1/anular -H "Authorization: Bearer $vendedor"
curl.exe -i "http://localhost:8080/api/v1/ventas/buscar" -H "Authorization: Bearer $admin"
```

**Producto del paso:** el vendedor lista productos (`200`), no puede eliminar ni anular (`403`); el administrador consulta ventas (`200`).

**Error frecuente:** con un token recién obtenido responde `401` y el log del backend dice `The iss claim is not valid`. El token se pidió a `http://127.0.0.1:38080` y el backend espera `http://localhost:38080`: el emisor debe coincidir exactamente.

### 3.10 Autorizar Swagger

**Necesidad:** probar la API protegida desde Swagger, con un botón para pegar el token.

**`OpenApiConfig.java`** (reemplaza)

```java
package pe.edu.upeu.bomerp;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import io.swagger.v3.oas.models.Components;
import io.swagger.v3.oas.models.security.SecurityRequirement;
import io.swagger.v3.oas.models.security.SecurityScheme;

@Configuration
public class OpenApiConfig {

    @Bean
    OpenAPI bomErpOpenApi() {
        return new OpenAPI()
                .info(new Info()
                        .title("BomERP API")
                        .version("v1")
                        .description("Contrato REST del backend"))
                .components(new Components().addSecuritySchemes("bearer",
                        new SecurityScheme().type(SecurityScheme.Type.HTTP).scheme("bearer").bearerFormat("JWT")))
                .addSecurityItem(new SecurityRequirement().addList("bearer"));
    }
}
```

**Prueba:** abre `http://localhost:8080/swagger-ui/index.html`, pulsa **Authorize**, pega el token de `supervisor1` (sin la palabra `Bearer`) y ejecuta `GET /api/v1/ventas/reportes/por-estado`.

**Producto del paso:** el reporte responde `200` desde Swagger; con el token de `vendedor1`, `403`.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega al log de cada venta registrada el `preferred_username` del token.
2. Crea un rol `AUDITOR` que solo pueda ver los reportes y pruébalo.
3. Activa en Keycloak una política de contraseñas de al menos 10 caracteres con un número y comprueba que se aplica.

### 3.11 Probar la seguridad automáticamente

**Necesidad:** que una regla mal ordenada o un permiso de más se detecten sin levantar Keycloak.

Las pruebas de controlador de U1 ahora reciben `401`: no envían token. Cada una necesita la configuración de seguridad, un usuario simulado con el rol que exige su endpoint y un `JwtDecoder` simulado (el que normalmente se conecta a Keycloak).

**`src/test/java/pe/edu/upeu/bomerp/catalogo/producto/controller/ProductoControllerTest.java`** (agrega)

Arriba, con los otros `import`:

```java
import org.springframework.context.annotation.Import;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.test.context.support.WithMockUser;
import pe.edu.upeu.bomerp.SecurityConfig;
```

Debajo de `@WebMvcTest(ProductoController.class)`:

```java
@Import(SecurityConfig.class)
@WithMockUser(roles = "ADMIN")
```

Debajo del campo `mockMvc`:

```java
    @MockitoBean
    private JwtDecoder jwtDecoder;
```

Haz lo mismo en `CategoriaControllerTest` (rol `ADMIN`), `VentaControllerTest` y `ReporteVentaControllerTest` (rol `SUPERVISOR`).

Ahora, una prueba que recorre los permisos de la Tabla 2 con tokens simulados:

**`src/test/java/pe/edu/upeu/bomerp/SeguridadTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.delete;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import pe.edu.upeu.bomerp.catalogo.producto.controller.ProductoController;
import pe.edu.upeu.bomerp.catalogo.producto.service.ProductoService;
import pe.edu.upeu.bomerp.ventas.venta.controller.VentaController;
import pe.edu.upeu.bomerp.ventas.venta.dto.VentaResponse;
import pe.edu.upeu.bomerp.ventas.venta.service.VentaService;

@WebMvcTest({ProductoController.class, VentaController.class})
@Import(SecurityConfig.class)
class SeguridadTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProductoService productoService;

    @MockitoBean
    private VentaService ventaService;

    @MockitoBean
    private JwtDecoder jwtDecoder;

    private static SimpleGrantedAuthority rol(String nombre) {
        return new SimpleGrantedAuthority("ROLE_" + nombre);
    }

    @Test
    void sinTokenResponde401() throws Exception {
        mockMvc.perform(get("/api/v1/productos"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void vendedorPuedeListarProductos() throws Exception {
        when(productoService.listar()).thenReturn(List.of());

        mockMvc.perform(get("/api/v1/productos").with(jwt().authorities(rol("VENDEDOR"))))
                .andExpect(status().isOk());
    }

    @Test
    void vendedorNoPuedeEliminarProductos() throws Exception {
        mockMvc.perform(delete("/api/v1/productos/1").with(jwt().authorities(rol("VENDEDOR"))))
                .andExpect(status().isForbidden());
    }

    @Test
    void adminPuedeEliminarProductos() throws Exception {
        mockMvc.perform(delete("/api/v1/productos/1").with(jwt().authorities(rol("ADMIN"))))
                .andExpect(status().isNoContent());
    }

    @Test
    void vendedorPuedeRegistrarVentas() throws Exception {
        when(ventaService.registrar(any())).thenReturn(VentaResponse.builder().id(1L).estado("REGISTRADA").build());

        mockMvc.perform(post("/api/v1/ventas").with(jwt().authorities(rol("VENDEDOR")))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"detalles\": [{\"productoId\": 1, \"cantidad\": 1}]}"))
                .andExpect(status().isCreated());
    }

    @Test
    void vendedorNoPuedeAnularVentas() throws Exception {
        mockMvc.perform(patch("/api/v1/ventas/1/anular").with(jwt().authorities(rol("VENDEDOR"))))
                .andExpect(status().isForbidden());
    }

    @Test
    void supervisorPuedeAnularVentas() throws Exception {
        when(ventaService.anular(1L)).thenReturn(VentaResponse.builder().id(1L).estado("ANULADA").build());

        mockMvc.perform(patch("/api/v1/ventas/1/anular").with(jwt().authorities(rol("SUPERVISOR"))))
                .andExpect(status().isOk());
    }
}
```

`jwt().authorities(...)` simula un token ya validado con esos roles: la prueba verifica las **reglas**, no la firma.

Y una prueba del convertidor de roles, sin Spring:

**`src/test/java/pe/edu/upeu/bomerp/RolesDelTokenTest.java`** (nuevo)

```java
package pe.edu.upeu.bomerp;

import static org.assertj.core.api.Assertions.assertThat;

import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.oauth2.jwt.Jwt;

class RolesDelTokenTest {

    private final SecurityConfig config = new SecurityConfig();

    @Test
    void convierteRealmAccessEnRoles() {
        Jwt jwt = Jwt.withTokenValue("token").header("alg", "none").subject("u1")
                .claim("realm_access", Map.of("roles", List.of("VENDEDOR", "offline_access")))
                .build();

        assertThat(roles(jwt)).containsExactlyInAnyOrder("ROLE_VENDEDOR", "ROLE_offline_access");
    }

    @Test
    void sinRealmAccessNoHayRoles() {
        Jwt jwt = Jwt.withTokenValue("token").header("alg", "none").subject("u1").claim("scope", "openid").build();

        assertThat(roles(jwt)).isEmpty();
    }

    private List<String> roles(Jwt jwt) {
        return config.jwtAuthenticationConverter().convert(jwt).getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .filter(autoridad -> autoridad.startsWith("ROLE_"))
                .toList();
    }
}
```

La prueba filtra las autoridades que empiezan con `ROLE_` porque Spring Security agrega por su cuenta otra autoridad que indica cómo se autenticó la petición (`FACTOR_BEARER`).

```powershell
.\mvnw.cmd test
```

**Producto del paso:** `Tests run: 27, Failures: 0` y `BUILD SUCCESS`.

**Error frecuente:** las pruebas fallan con `No qualifying bean of type 'org.springframework.security.oauth2.jwt.JwtDecoder'`. Falta el `@MockitoBean JwtDecoder` en esa clase de prueba.

### 3.12 Documentar y subir el avance

Agrega al `README.md` cómo levantar Keycloak, la Tabla 2 de permisos, la Tabla 4 de usuarios de laboratorio y cómo obtener un token.

```powershell
git add .
git commit -m "S10: backend protegido con Keycloak y permisos por rol"
git tag s10
git push origin main --tags
```

**Producto del paso:** repositorio actualizado con la etiqueta `s10`.

**Evidencia de aprendizaje:** Keycloak con su base propia, un token leído con sus roles, respuestas `401` y `403` reales, una operación permitida por rol desde Swagger y las pruebas de seguridad en verde.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Protege el backend de **tu proyecto** con un servidor de identidad.

1. Crea el realm de tu proyecto con al menos tres roles que correspondan a funciones reales de tu negocio.
2. Elabora la tabla de permisos por rol de tus operaciones.
3. Configura tu backend como servidor de recursos y traduce la tabla de permisos a reglas.
4. Demuestra con tokens reales un `401`, un `403` y una operación permitida para cada rol.
5. Escribe pruebas automáticas que verifiquen los permisos de al menos tres operaciones.

### 4.2 Propósito

Demostrar que puedes proteger tu propio backend con autenticación y permisos por rol, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S10_LP2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué gana tu sistema al no guardar contraseñas? ¿Por qué un JWT se puede leer sin clave y aun así es seguro?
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
- El servidor de identidad del proyecto tiene su propia base, un realm, roles del negocio y usuarios de laboratorio.
- La tabla de permisos por rol coincide con las reglas del backend.
- Hay evidencia de un `401`, un `403` y operaciones permitidas con tokens reales.
- Las pruebas automáticas verifican permisos de al menos tres operaciones y terminan en verde.
- Ninguna contraseña real aparece en el repositorio.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un `401` y un `403`?
2. ¿Cómo sabe el backend que un token lo emitió tu realm y no otro?
3. ¿Por qué el orden de las reglas importa?
4. ¿Por qué el backend desactiva CSRF y aun así es seguro?
5. ¿Qué prueba con `jwt()` y qué no prueba?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Usuarios y servidor de identidad* | 25 | Servidor de identidad con base propia, realm, roles del negocio y usuarios sin claves reales. | Configuración correcta con un elemento faltante. | Roles genéricos o sin usuarios de prueba. | Sin servidor de identidad. | |
| 2. Autenticación con JWT* | 25 | Backend que valida el emisor y la firma, con un token real leído y explicado. | Validación correcta sin explicar el token. | Token aceptado sin validar el emisor. | Sin autenticación. | |
| 3. Roles, permisos y protección de endpoints* | 25 | Tabla de permisos fiel a las reglas, con `401`, `403` y permitidos demostrados. | Reglas correctas con evidencia parcial. | Solo autenticación, sin roles. | Endpoints abiertos. | |
| 4. Pruebas de seguridad* | 25 | Pruebas de permisos y del convertidor de roles en verde. | Pruebas de permisos sin el convertidor. | Pruebas solo del caso permitido. | Sin pruebas. | |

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

**Resumen breve:** el backend ya no guarda ni ve contraseñas: confía en tokens firmados por Keycloak y decide por rol qué puede hacer cada persona, con reglas que se prueban solas.

**Dinámica participativa:** en una ronda, cada estudiante dice una operación de su proyecto y qué rol puede hacerla.

**Metacognición:** ¿qué parte de la seguridad pensabas que hacía el backend y en realidad la hace el servidor de identidad?

**Proyección:** en S11 la SPA iniciará sesión con Keycloak, enviará el token en cada petición y mostrará solo las opciones que el rol permite.

## Bibliografía

- Keycloak. (s. f.). *Keycloak documentation: Server administration guide*. https://www.keycloak.org/docs/latest/server_admin/
- OWASP. (s. f.). *Password storage cheat sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- Spring. (s. f.). *Spring Security reference: OAuth 2.0 resource server JWT*. https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html
