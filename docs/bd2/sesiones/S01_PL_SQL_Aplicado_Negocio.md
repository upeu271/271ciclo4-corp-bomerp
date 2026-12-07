# S1 - PL/SQL aplicado al negocio

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

¿Dónde debería vivir la regla que calcula el valor de un producto o la que impide un precio negativo: en el backend o en la base de datos? El backend valida, pero hay reglas que conviene resolver también en Oracle, centralizadas y disponibles sin importar qué cliente llame. Hoy creas el esquema del catálogo y tu primera lógica transaccional en PL/SQL.

### 1.2 Índice

1. Esquema, usuarios y tablas del caso empresarial.
2. Funciones PL/SQL.
3. Procedimientos PL/SQL.
4. Parámetros `IN`, `OUT` e `IN OUT`.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Crear y probar** el esquema y las tablas de un caso empresarial en Oracle, con una función y procedimientos PL/SQL que usan parámetros `IN`, `OUT` e `IN OUT`.

### 1.4 Producto de sesión

Esquema `BOM_CATALOGO` en `Oracle` con las tablas `CATEGORIAS` y `PRODUCTOS`, datos semilla, la función `FN_VALOR_INVENTARIO_PRODUCTO` y los procedimientos `SP_REGISTRAR_PRODUCTO` y `SP_APLICAR_DESCUENTO_PRODUCTO`, con scripts reproducibles.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Instalar Docker Desktop y definir el nombre del proyecto. Leer el caso de 1.6. | Sílabo del curso y esta guía. |
| Clase presencial | El esquema y la lógica se construyen por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica y verifica en su equipo. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de la función y los procedimientos con datos válidos. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el cálculo que dependía de quién llamaba

El backend de un equipo calcula el valor de inventario de cada producto. El reporte de otra área, hecho con SQL directo, lo calcula distinto. Nadie sabe cuál es el correcto, y una carga masiva dejó productos con precio negativo porque no pasó por el backend.

**Preguntas de análisis**

**Activación de conocimientos previos**

1. ¿Qué diferencia hay entre calcular `precio * stock` en Java y hacerlo en una función de la base?
2. ¿Qué puede saltarse la validación del backend?

**Comprensión**

1. ¿Qué regla pondrías en una restricción de la tabla y cuál en un procedimiento?
2. ¿Por qué un parámetro `IN OUT` es distinto de tener un `IN` y un `OUT`?

### 1.7 Ubicación en el curso

- Unidad: U1 - Programación y optimización (Oracle XE).
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Motor transaccional Oracle optimizado.
- Avance del producto en esta sesión: esquema, datos y primera lógica transaccional.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: PL/SQL aplicado"] --> B["S2: Triggers y auditoría"] --> C["S3: Excepciones"] --> D["S4: Optimización de consultas"] --> E["S5: Índices"] --> F["S6: Evaluación U1"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Esquema `BOM_CATALOGO` y su lógica en el servidor**

```mermaid
flowchart TB
    subgraph ORA["Oracle: esquema BOM_CATALOGO"]
        FN["FN_VALOR_INVENTARIO_PRODUCTO"]
        SP1["SP_REGISTRAR_PRODUCTO"]
        SP2["SP_APLICAR_DESCUENTO_PRODUCTO"]
        T[("CATEGORIAS y PRODUCTOS")]
        SP1 --> T
        FN -. lee .-> T
    end
    APP["Cualquier cliente: backend, script o SQL directo"] --> SP1
    APP --> FN
    APP --> SP2
```

Lectura del diagrama: el procedimiento de registro escribe en `PRODUCTOS`; la función solo lee y calcula; el procedimiento de descuento transforma un valor que recibe. La regla vive en Oracle y protege los datos **sin importar quién llame**.

### 2.2 Esquema, usuarios y tablas del caso empresarial

PL/SQL (Procedural Language/SQL) permite ubicar lógica transaccional cerca de los datos. Para eso hace falta primero un **esquema** propio: en Oracle, un esquema es el conjunto de objetos de un usuario. `BOM_CATALOGO` es el **dueño** de las tablas; `BOMERP_APP` es el usuario técnico que usará el backend, y no es dueño de nada: solo recibe los permisos que necesita (**mínimo privilegio**).

**Figura 3. Tablas `CATEGORIAS` y `PRODUCTOS`**

```mermaid
erDiagram
    CATEGORIAS o|--o{ PRODUCTOS : "FK_PRODUCTO_CATEGORIA"
    CATEGORIAS {
        NUMBER ID PK
        VARCHAR2 NOMBRE
        VARCHAR2 DESCRIPCION
    }
    PRODUCTOS {
        NUMBER ID PK
        NUMBER ID_CATEGORIA FK
        VARCHAR2 NOMBRE
        NUMBER PRECIO
        NUMBER STOCK
    }
```

Oracle guarda los identificadores sin comillas en mayúsculas, por eso el código se escribe ya en mayúsculas. `ID_CATEGORIA` admite nulos a propósito: LP2 construye esa relación recién en su S3.

Alcance de S1: la primera lógica transaccional. Excepciones completas, auditoría, optimización y administración se desarrollan en las sesiones siguientes.

### 2.3 Funciones PL/SQL

Una **función** calcula y devuelve un valor sin modificar datos, y se puede usar dentro de una consulta SQL. Es el lugar para un cálculo del negocio que no debe repetirse en cada consulta.

### 2.4 Procedimientos PL/SQL

Un **procedimiento** ejecuta una acción, como registrar o actualizar, y puede declarar variables locales y validar antes de escribir. **Error frecuente:** no devolver el identificador generado: sin él, el cliente no sabe qué registró.

### 2.5 Parámetros `IN`, `OUT` e `IN OUT`

Un parámetro `IN` recibe un valor sin modificarlo; `OUT` devuelve un resultado sin necesitar valor de entrada; `IN OUT` hace ambas cosas sobre la misma variable. Sin parámetros, el procedimiento solo trabaja con valores fijos y no es reutilizable.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada del esquema `BOM_CATALOGO` y su primer motor transaccional (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener un esquema con datos y tres objetos PL/SQL probados que sirvan de patrón para las sesiones siguientes.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Cada paso indica su modo: **en vivo** (el docente escribe y tú escribes a la par) o **replica** (lo escribes tú). Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Definir el proyecto y la operación transaccional.
- **3.2** Levantar Oracle.
- **3.3** Crear los usuarios.
- **3.4** Crear las tablas y sembrar datos.
- **3.5** Crear la función de negocio.
- **3.6** Crear el procedimiento de registro.
- **3.7** Crear el procedimiento de descuento.
- **3.8** Probar la regla crítica y conectar con ADS y LP2.
- **3.9** Documentar y subir el avance.

### 3.1 Definir el proyecto y la operación transaccional

Si tu equipo aún no tiene nombre de proyecto, defínelo hoy: corto, en minúsculas, sin espacios. En la clase es `bomerp`. Los esquemas se nombran `<PROYECTO>_<MODULO>`; por eso el de la clase es `BOM_CATALOGO`.

**Tabla 2. Operación transaccional del motor Oracle**

| Elemento | Respuesta (BomERP) |
|---|---|
| Proceso principal | Registro y valorización del catálogo de productos |
| Entidad transaccional | `BOM_CATALOGO.PRODUCTOS` |
| Objetos PL/SQL de la sesión | Una función y dos procedimientos |
| Regla crítica | El precio y el stock nunca deben quedar negativos |

**Producto del paso:** tabla completada para tu proyecto, con una regla crítica concreta.

### 3.2 Levantar Oracle

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Una sola base para el ciclo.** BD2 y LP2 comparten la base. Si ya existe el contenedor `bomerp-oracle`, **no crees otro**: salta al comando de conexión.

**`compose-dev.yml`** (en `bd2/`):

```yaml
name: bomerp-oracle-dev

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

`ORACLE_PASSWORD` es la clave de `SYS` y `SYSTEM`. Son claves de laboratorio: no uses claves reales en el repositorio. Se usa la imagen completa (no la `slim`) porque más adelante necesitarás RMAN.

```powershell
docker compose -f compose-dev.yml up -d
docker ps
```

La primera vez tarda unos minutos: espera a que `docker ps` muestre `(healthy)`. Entra como administrador:

```powershell
docker exec -it bomerp-oracle sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT name, open_mode FROM v$pdbs;
```

**Producto del paso:** el prompt `SQL>` y la base `FREEPDB1` en `READ WRITE`.

**Error frecuente:** `ORA-12514` o conexión rechazada. El servicio debe ser `FREEPDB1` y el contenedor debe estar `healthy`.

### 3.3 Crear los usuarios

**Modo: en vivo.** El docente escribe y tú escribes a la par.

Dentro de `SQL>`, como `system`:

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

**Error frecuente:** `ORA-01920: user name conflicts with another user or role name`. Ya existe. En laboratorio puedes borrar y repetir: `DROP USER BOM_CATALOGO CASCADE;` (y lo mismo con `BOMERP_APP`).

### 3.4 Crear las tablas y sembrar datos

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** tener datos con los que probar la lógica antes de escribirla. Se conecta `system` y se califican los objetos con su dueño (`BOM_CATALOGO.`).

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

Verifica:

```sql
SELECT p.ID, p.NOMBRE, c.NOMBRE AS CATEGORIA, p.PRECIO, p.STOCK
FROM BOM_CATALOGO.PRODUCTOS p JOIN BOM_CATALOGO.CATEGORIAS c ON c.ID = p.ID_CATEGORIA;
```

**Producto del paso:** tres productos con su categoría.

**Error frecuente:** `ORA-01031: insufficient privileges` al crear tablas del esquema ajeno. Conéctate como `system`: calificar `BOM_CATALOGO.` exige un privilegio que `BOM_CATALOGO` no tiene.

### 3.5 Crear la función de negocio

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** calcular el valor de inventario de un producto en un solo lugar, para no repetir `precio * stock` en cada consulta. Parámetros solo de entrada (`IN`).

```sql
CREATE OR REPLACE FUNCTION BOM_CATALOGO.FN_VALOR_INVENTARIO_PRODUCTO(
    p_precio IN NUMBER,
    p_stock IN NUMBER
) RETURN NUMBER IS
BEGIN
    RETURN p_precio * p_stock;
END;
/
```

**Prueba:** la función se usa dentro de una consulta.

```sql
SELECT NOMBRE, BOM_CATALOGO.FN_VALOR_INVENTARIO_PRODUCTO(PRECIO, STOCK) AS VALOR_INVENTARIO
FROM BOM_CATALOGO.PRODUCTOS;
```

**Producto del paso:** `Teclado mecanico` con valor `4512.5`.

**Error frecuente:** `Warning: Function created with compilation errors.` Ejecuta `SHOW ERRORS` para ver la línea y el mensaje.

### 3.6 Crear el procedimiento de registro

**Modo: en vivo.** El docente escribe y tú escribes a la par.

**Necesidad:** registrar un producto y devolver su identificador. Combina parámetros `IN` y `OUT`.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(
    p_id_categoria IN NUMBER,
    p_nombre IN VARCHAR2,
    p_precio IN NUMBER,
    p_stock IN NUMBER,
    p_id_producto OUT NUMBER
) IS
BEGIN
    INSERT INTO BOM_CATALOGO.PRODUCTOS (ID_CATEGORIA, NOMBRE, PRECIO, STOCK)
    VALUES (p_id_categoria, p_nombre, p_precio, p_stock)
    RETURNING ID INTO p_id_producto;
END;
/
```

**Prueba:**

```sql
SET SERVEROUTPUT ON
DECLARE
    v_id NUMBER;
BEGIN
    BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(1, 'Audifonos', 95.00, 30, v_id);
    DBMS_OUTPUT.PUT_LINE('Producto registrado: ' || v_id);
    COMMIT;
END;
/
```

**Producto del paso:** el mensaje "Producto registrado" con un identificador nuevo.

**Error frecuente:** `ORA-02291: integrity constraint violated - parent key not found`. La categoría 1 no existe: usa el `ID` de una categoría real.

### 3.7 Crear el procedimiento de descuento

**Modo: replica.** Lo escribes tú, con la guía; el docente acompaña. Combina el patrón anterior con `IN OUT`.

**Necesidad:** ajustar un precio y devolverlo ajustado **en el mismo parámetro**.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO(
    p_precio IN OUT NUMBER,
    p_porcentaje_descuento IN NUMBER
) IS
BEGIN
    p_precio := p_precio - (p_precio * p_porcentaje_descuento / 100);
END;
/
```

**Prueba:**

```sql
DECLARE
    v_precio NUMBER(10,2) := 180.50;
BEGIN
    BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO(v_precio, 10);
    DBMS_OUTPUT.PUT_LINE('Precio con 10% de descuento: ' || v_precio);
END;
/
```

**Producto del paso:** `162.45`.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a la función un tercer parámetro de IVA con un valor por defecto.
2. Crea `SP_ACTUALIZAR_STOCK` que reciba el `id` y la cantidad y devuelva el stock resultante.
3. Crea una función que devuelva cuántos productos tiene una categoría.

### 3.8 Probar la regla crítica y conectar con ADS y LP2

**Modo: en vivo.** El docente escribe y tú escribes a la par.

La regla "el precio nunca es negativo" la protege la propia tabla, aunque alguien llame por otro camino:

```sql
DECLARE
    v_id NUMBER;
BEGIN
    BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(1, 'Producto invalido', -5, 10, v_id);
END;
/
```

Debe fallar con `ORA-02290: check constraint (BOM_CATALOGO.CK_PRODUCTO_PRECIO) violated`. Controlar ese error con un mensaje propio es el tema de S3.

Para que el backend de LP2 pueda invocar estos objetos algún día, otorga el permiso de ejecución (como `system`):

```sql
GRANT EXECUTE ON BOM_CATALOGO.FN_VALOR_INVENTARIO_PRODUCTO TO BOMERP_APP;
GRANT EXECUTE ON BOM_CATALOGO.SP_REGISTRAR_PRODUCTO TO BOMERP_APP;
GRANT EXECUTE ON BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO TO BOMERP_APP;
```

**Tabla 3. Matriz de integración BD2, ADS y LP2**

| Objeto BD2 | Decisión ADS | Endpoint o servicio LP2 |
|---|---|---|
| `SP_REGISTRAR_PRODUCTO` | Integridad: reglas transaccionales en servicio y en Oracle | `POST /api/v1/productos` (S2), regla equivalente |
| `FN_VALOR_INVENTARIO_PRODUCTO` | Centralizar un cálculo del negocio | Reporte de inventario (S5) |
| `SP_APLICAR_DESCUENTO_PRODUCTO` | Mantenibilidad: lógica reutilizable | `PUT /api/v1/productos/{id}` (S2), regla equivalente |

**Producto del paso:** el error `ORA-02290` observado y la matriz completada para tu proyecto.

### 3.9 Documentar y subir el avance

Guarda en `bd2/` un archivo por paso, ejecutables en orden (`01_usuarios.sql`, `02_tablas.sql`, `03_semillas.sql`, `04_plsql.sql`), y un `README.md` con cómo levantar Oracle y ejecutarlos. Las claves del laboratorio no van en archivos que uses fuera del curso.

```powershell
git add .
git commit -m "S1: esquema BOM_CATALOGO y primera logica PL/SQL"
git tag s01
git push origin main --tags
```

**Producto del paso:** repositorio con los scripts reproducibles y la etiqueta `s01`.

**Evidencia de aprendizaje:** Oracle levantado, esquema con tablas y datos, función y procedimientos probados con resultados correctos, el error `ORA-02290` observado y la matriz de integración.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Construye el esquema y la lógica transaccional de **tu proyecto**.

1. Define el nombre del proyecto y el esquema dueño de tus tablas.
2. Crea dos tablas relacionadas con restricciones y datos semilla.
3. Crea una función con parámetros `IN`, un procedimiento con `IN` y `OUT`, y uno con `IN OUT`, sobre tu dominio.
4. Prueba cada uno con un caso válido y un caso que viole una regla.
5. Guarda los scripts ejecutables en orden y documenta cómo reproducirlos.

### 4.2 Propósito

Demostrar que puedes crear un motor transaccional en Oracle sin seguir la guía paso a paso, sobre un problema propio.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S01_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué una regla crítica debe protegerse también en la base de datos y no solo en el backend?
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
- El nombre del proyecto del equipo aparece en el esquema y en el repositorio.
- Hay tablas con restricciones y datos semilla propios.
- La función y los dos procedimientos usan `IN`, `OUT` e `IN OUT` sobre el dominio del equipo.
- Hay evidencia de un caso válido y de uno que viola una regla.
- Los scripts se ejecutan en orden desde cero.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué el backend se conecta con un usuario que no es dueño de las tablas?
2. ¿Qué diferencia hay entre una función y un procedimiento?
3. ¿Para qué sirve el parámetro `IN OUT`?
4. ¿Qué protege la restricción `CHECK` que no protege el procedimiento?
5. ¿Qué error obtuviste y cómo lo diagnosticaste?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Esquema y tablas del caso* | 25 | Esquema, usuarios, tablas y datos coherentes con el dominio, con restricciones. | Estructura correcta con restricciones o datos incompletos. | Tablas sin restricciones o sin relación. | No hay estructura. | |
| 2. Función con parámetros `IN`* | 25 | Función útil al negocio, probada dentro de una consulta. | Función correcta con pruebas parciales. | Función que compila pero no se prueba. | No hay función. | |
| 3. Procedimientos con `IN`, `OUT` e `IN OUT`* | 25 | Dos procedimientos que usan los tres tipos de parámetro y se prueban con casos válidos e inválidos. | Usa los tres tipos con pruebas parciales. | Usa solo uno o dos tipos. | No hay procedimientos. | |
| 4. Reproducibilidad y documentación* | 25 | Los scripts se ejecutan en orden desde cero y la documentación lo explica. | Reproducible con vacíos menores. | Solo funciona en el equipo de origen. | No hay scripts. | |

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

**Resumen breve:** creaste un esquema con tablas y datos, y tres objetos PL/SQL que protegen y calculan reglas del negocio sin importar quién llame.

**Dinámica participativa:** en una ronda, cada estudiante dice qué regla de su proyecto pondría en Oracle y por qué.

**Metacognición:** ¿qué error de compilación te costó más entender?

**Proyección:** en S2 automatizarás reglas con triggers y dejarás registro de los cambios.

## Bibliografía

- Oracle. (s. f.). *Oracle Database PL/SQL language reference*. https://docs.oracle.com/en/database/oracle/oracle-database/
- Oracle. (s. f.). *Oracle Database Free documentation*. https://docs.oracle.com/en/database/oracle/oracle-database/
