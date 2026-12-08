# S3 - Manejo de excepciones y robustez

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Todo procedimiento termina encontrándose con un dato que no esperaba: una categoría que no existe, un producto borrado, un porcentaje absurdo. Si el error llega crudo al cliente, nadie entiende qué pasó; si se oculta, nadie se entera. En esta sesión haces que la lógica PL/SQL falle con mensajes claros, registre cada error aunque la operación se deshaga y siga trabajando cuando un solo dato falla.

### 1.2 Índice

1. Excepciones predefinidas.
2. Excepciones personalizadas.
3. Registro de errores.
4. Tolerancia a fallos.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Incorporar y probar** el manejo de excepciones predefinidas y personalizadas en procedimientos y funciones PL/SQL, con registro de errores que sobrevive a la reversión y procesamiento tolerante a fallos.

### 1.4 Producto de sesión

Tabla `LOG_ERRORES`, procedimiento autónomo `SP_REGISTRAR_ERROR`, `SP_REGISTRAR_PRODUCTO` y `SP_APLICAR_DESCUENTO_PRODUCTO` con excepciones propias, función `FN_OBTENER_PRECIO_PRODUCTO` con `NO_DATA_FOUND` y procedimiento por lotes `SP_AJUSTAR_PRECIOS_CATEGORIA` que continúa ante fallos; todo probado con casos válidos e inválidos.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los scripts de S1 y S2 ejecutados. Leer el caso de 1.6. | Guías de S1 y S2 y esta guía. |
| Clase presencial | El manejo de errores se construye por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica y verifica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de un error con mensaje propio, del registro en `LOG_ERRORES` y del lote tolerante a fallos. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el proceso nocturno que se detuvo en el producto 3

Una tienda actualizaba sus precios cada noche con un procedimiento que recorría miles de productos. Una noche, el producto número 3 tenía un dato inválido: el procedimiento se detuvo, ningún precio se actualizó y el único rastro fue un código `ORA-` en la pantalla de un operador que ya se había ido. A la mañana siguiente nadie supo qué producto falló ni por qué.

**Activación de conocimientos previos**

En S2 viste que `ORA-20001` detiene un `UPDATE`: ¿qué le pasa al resto de la operación cuando una fila falla?

**Comprensión**

¿Qué tres cosas debió hacer el procedimiento con el producto 3 para no perder la noche ni el rastro del error?

### 1.7 Ubicación en el curso

- Unidad: U1 - Programación y optimización (Oracle XE).
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Motor transaccional Oracle optimizado.
- Avance del producto en esta sesión: lógica PL/SQL con errores controlados, registrados y tolerantes a fallos.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: PL/SQL aplicado"] --> B["S2: Triggers y auditoría"] --> C["S3: Excepciones"] --> D["S4: Optimización de consultas"] --> E["S5: Índices"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Camino de un error en la lógica PL/SQL**

```mermaid
flowchart TB
    P["Procedimiento o función"] -->|"error de Oracle o regla violada"| E["Sección EXCEPTION"]
    E --> L["SP_REGISTRAR_ERROR: transacción autónoma"]
    L --> T[("LOG_ERRORES: queda aunque se deshaga la operación")]
    E -->|"RAISE_APPLICATION_ERROR con mensaje claro"| C["Cliente: backend, script o lote"]
    E -.->|"en un lote: registra y continúa"| P
```

Lectura del diagrama: cuando algo falla, la sección `EXCEPTION` decide. Primero registra el error en una transacción independiente, para que el registro no se pierda si la operación se deshace. Luego, o bien devuelve al cliente un error con un mensaje que se entiende, o bien, en un proceso por lotes, anota el fallo y sigue con el siguiente dato.

### 2.2 Excepciones predefinidas

Una **excepción** es un error que interrumpe el bloque y salta a su sección `EXCEPTION`. Oracle trae **excepciones predefinidas** con nombre para los errores más comunes:

**Tabla 2. Excepciones predefinidas frecuentes**

| Excepción | Ocurre cuando | `SQLCODE` |
|---|---|---:|
| `NO_DATA_FOUND` | Un `SELECT ... INTO` no encuentra filas | 100 |
| `TOO_MANY_ROWS` | Un `SELECT ... INTO` encuentra más de una fila | -1422 |
| `DUP_VAL_ON_INDEX` | Se viola una clave primaria o única | -1 |
| `VALUE_ERROR` | Un valor no cabe en la variable o no se puede convertir | -6502 |
| `ZERO_DIVIDE` | Se divide entre cero | -1476 |

`SQLCODE` devuelve el número del error y `SQLERRM` su mensaje.

### 2.3 Excepciones personalizadas

Hay dos formas de crear excepciones propias:

- **Dar nombre a un error de Oracle** que no lo tiene, con `PRAGMA EXCEPTION_INIT`: por ejemplo, `ORA-02291` (clave foránea sin padre) pasa a llamarse `e_categoria_inexistente`.
- **Crear un error del negocio** con `RAISE_APPLICATION_ERROR(-20xxx, 'mensaje')`, como en S2.

**Tabla 3. Códigos de error del negocio en `BOM_CATALOGO`**

| Código | Significado | Lo lanza |
|---:|---|---|
| -20001 | El precio baja más del 50% en un ajuste | `TRG_PRODUCTO_PRECIO_BU` (S2) |
| -20010 | La categoría no existe | `SP_REGISTRAR_PRODUCTO` |
| -20011 | Porcentaje de descuento fuera de rango | `SP_APLICAR_DESCUENTO_PRODUCTO` |
| -20012 | El producto no existe | `FN_OBTENER_PRECIO_PRODUCTO` |
| -20013 | Precio o stock negativo | `SP_REGISTRAR_PRODUCTO` |

Llevar esta tabla evita que dos objetos usen el mismo código para cosas distintas.

### 2.4 Registro de errores

Registrar un error parece simple: un `INSERT` en una tabla de log. El problema es que si después se relanza el error, Oracle **deshace** también ese `INSERT`. La solución es registrar desde un procedimiento con `PRAGMA AUTONOMOUS_TRANSACTION`: corre en una transacción **independiente**, hace su propio `COMMIT` y el registro sobrevive aunque la operación principal se deshaga.

### 2.5 Tolerancia a fallos

Un proceso es **tolerante a fallos** cuando un error en un dato no detiene el procesamiento de los demás. En PL/SQL se logra con un bloque `BEGIN ... EXCEPTION ... END` **dentro** del ciclo: si una fila falla, Oracle deshace solo esa sentencia, el error se registra y el ciclo continúa.

**Error frecuente:** usar `WHEN OTHERS THEN NULL`. Silencia el error: la operación "funciona", pero el dato quedó mal y nadie lo sabe. `WHEN OTHERS` debe registrar el error y, salvo en un lote tolerante, relanzarlo con `RAISE`.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** incorporación guiada del manejo de excepciones y del registro de errores en la lógica del catálogo (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener procedimientos que fallan con mensajes claros, dejan rastro de cada error y toleran fallos en procesos por lotes.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba que dispare el error. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear la tabla de errores.
- **3.3** Registrar errores en una transacción autónoma.
- **3.4** Controlar los errores del registro de productos.
- **3.5** Validar el porcentaje de descuento.
- **3.6** Controlar un producto inexistente con `NO_DATA_FOUND`.
- **3.7** Comprobar que el registro sobrevive a la reversión.
- **3.8** Procesar un lote tolerante a fallos.
- **3.9** Conectar con ADS y LP2.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker start bomerp-oracle-dev
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET SERVEROUTPUT ON
SELECT OBJECT_NAME, OBJECT_TYPE, STATUS FROM DBA_OBJECTS
WHERE OWNER = 'BOM_CATALOGO' AND OBJECT_TYPE IN ('PROCEDURE', 'FUNCTION', 'TRIGGER')
ORDER BY OBJECT_TYPE, OBJECT_NAME;
```

**Producto del paso:** la función y los dos procedimientos de S1 y los dos triggers de S2, todos `VALID`. Todos los pasos de hoy se ejecutan como `system`.

### 3.2 Crear la tabla de errores

```sql
CREATE TABLE BOM_CATALOGO.LOG_ERRORES (
    ID_LOG NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    OBJETO VARCHAR2(60) NOT NULL,
    CODIGO_ERROR NUMBER,
    MENSAJE_ERROR VARCHAR2(500),
    FECHA_EVENTO TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    USUARIO_ORACLE VARCHAR2(128) DEFAULT USER NOT NULL
);
```

Como la auditoría de S2, no tiene claves foráneas: un error debe poder registrarse aunque el dato que lo causó no exista.

**Producto del paso:** `Table created.`

### 3.3 Registrar errores en una transacción autónoma

**Necesidad:** un solo lugar para registrar errores, que no se deshaga cuando la operación falle.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_REGISTRAR_ERROR(
    p_objeto IN VARCHAR2,
    p_codigo IN NUMBER,
    p_mensaje IN VARCHAR2
) IS
    PRAGMA AUTONOMOUS_TRANSACTION;
BEGIN
    INSERT INTO BOM_CATALOGO.LOG_ERRORES (OBJETO, CODIGO_ERROR, MENSAJE_ERROR)
    VALUES (p_objeto, p_codigo, SUBSTR(p_mensaje, 1, 500));
    COMMIT;
END;
/
```

El `COMMIT` confirma solo el registro del error, no la operación de quien lo llamó.

**Producto del paso:** `Procedure created.`

**Error frecuente:** `ORA-06519: active autonomous transaction detected and rolled back`. Falta el `COMMIT` al final del procedimiento autónomo.

### 3.4 Controlar los errores del registro de productos

**Necesidad:** que registrar un producto con una categoría inexistente o un precio negativo devuelva un mensaje del negocio y deje rastro, y que cualquier otro error inesperado también quede registrado.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(
    p_id_categoria IN NUMBER,
    p_nombre IN VARCHAR2,
    p_precio IN NUMBER,
    p_stock IN NUMBER,
    p_id_producto OUT NUMBER
) IS
    e_categoria_inexistente EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_categoria_inexistente, -2291);
    e_regla_violada EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_regla_violada, -2290);
BEGIN
    INSERT INTO BOM_CATALOGO.PRODUCTOS (ID_CATEGORIA, NOMBRE, PRECIO, STOCK)
    VALUES (p_id_categoria, p_nombre, p_precio, p_stock)
    RETURNING ID INTO p_id_producto;
EXCEPTION
    WHEN e_categoria_inexistente THEN
        BOM_CATALOGO.SP_REGISTRAR_ERROR('SP_REGISTRAR_PRODUCTO', SQLCODE, SQLERRM);
        RAISE_APPLICATION_ERROR(-20010, 'La categoria ' || p_id_categoria || ' no existe');
    WHEN e_regla_violada THEN
        BOM_CATALOGO.SP_REGISTRAR_ERROR('SP_REGISTRAR_PRODUCTO', SQLCODE, SQLERRM);
        RAISE_APPLICATION_ERROR(-20013, 'El precio y el stock no pueden ser negativos');
    WHEN OTHERS THEN
        BOM_CATALOGO.SP_REGISTRAR_ERROR('SP_REGISTRAR_PRODUCTO', SQLCODE, SQLERRM);
        RAISE;
END;
/
```

`WHEN OTHERS` registra lo que no se anticipó y lo **relanza** con `RAISE`: el cliente sigue enterándose del error original.

**Prueba:**

```sql
DECLARE
    v_id NUMBER;
BEGIN
    BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(999999, 'Producto sin categoria', 50, 5, v_id);
END;
/
```

```sql
DECLARE
    v_id NUMBER;
BEGIN
    BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(1, 'Producto invalido', -5, 10, v_id);
END;
/
```

**Producto del paso:** `ORA-20010: La categoria 999999 no existe` y `ORA-20013: El precio y el stock no pueden ser negativos`, en lugar de los códigos crudos de S1.

### 3.5 Validar el porcentaje de descuento

**Necesidad:** rechazar un descuento fuera de `0` a `100` antes de calcular. Aquí el error no lo genera Oracle: lo crea la regla.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO(
    p_precio IN OUT NUMBER,
    p_porcentaje_descuento IN NUMBER
) IS
BEGIN
    IF p_porcentaje_descuento < 0 OR p_porcentaje_descuento > 100 THEN
        BOM_CATALOGO.SP_REGISTRAR_ERROR('SP_APLICAR_DESCUENTO_PRODUCTO', -20011,
            'Porcentaje fuera de rango: ' || p_porcentaje_descuento);
        RAISE_APPLICATION_ERROR(-20011,
            'El porcentaje de descuento debe estar entre 0 y 100. Recibido: ' || p_porcentaje_descuento);
    END IF;
    p_precio := p_precio - (p_precio * p_porcentaje_descuento / 100);
END;
/
```

**Prueba:**

```sql
DECLARE
    v_precio NUMBER := 100;
BEGIN
    BOM_CATALOGO.SP_APLICAR_DESCUENTO_PRODUCTO(v_precio, 150);
END;
/
```

**Producto del paso:** `ORA-20011: El porcentaje de descuento debe estar entre 0 y 100. Recibido: 150`.

### 3.6 Controlar un producto inexistente con `NO_DATA_FOUND`

**Necesidad:** consultar el precio de un producto por su `id` y responder con claridad si no existe.

```sql
CREATE OR REPLACE FUNCTION BOM_CATALOGO.FN_OBTENER_PRECIO_PRODUCTO(
    p_id_producto IN NUMBER
) RETURN NUMBER IS
    v_precio NUMBER;
BEGIN
    SELECT PRECIO INTO v_precio
    FROM BOM_CATALOGO.PRODUCTOS
    WHERE ID = p_id_producto;
    RETURN v_precio;
EXCEPTION
    WHEN NO_DATA_FOUND THEN
        BOM_CATALOGO.SP_REGISTRAR_ERROR('FN_OBTENER_PRECIO_PRODUCTO', SQLCODE,
            'Producto no encontrado: ' || p_id_producto);
        RAISE_APPLICATION_ERROR(-20012, 'No existe un producto con id ' || p_id_producto);
END;
/
```

**Prueba:**

```sql
BEGIN
    DBMS_OUTPUT.PUT_LINE('Precio del producto 1: ' || BOM_CATALOGO.FN_OBTENER_PRECIO_PRODUCTO(1));
    DBMS_OUTPUT.PUT_LINE('Precio del producto 999999: ' || BOM_CATALOGO.FN_OBTENER_PRECIO_PRODUCTO(999999));
END;
/
```

**Producto del paso:** el precio del producto 1 y luego `ORA-20012: No existe un producto con id 999999`.

**Error frecuente:** `ORA-01422: exact fetch returns more than requested number of rows`. El `SELECT ... INTO` encontró varias filas: la condición debe identificar una sola, por eso se busca por `ID`.

### 3.7 Comprobar que el registro sobrevive a la reversión

**Pregunta:** los tres errores de 3.4 a 3.6 deshicieron sus operaciones; ¿quedó algún rastro?

```sql
SELECT OBJETO, CODIGO_ERROR, MENSAJE_ERROR, USUARIO_ORACLE
FROM BOM_CATALOGO.LOG_ERRORES
ORDER BY ID_LOG;
```

**Producto del paso:** cuatro filas: `-2291` y `-2290` de `SP_REGISTRAR_PRODUCTO`, `-20011` del descuento y `100` del producto inexistente. Los errores se relanzaron y sus operaciones se deshicieron, pero el registro se conservó gracias a la transacción autónoma.

**Error frecuente:** la tabla está vacía. `SP_REGISTRAR_ERROR` no tiene `PRAGMA AUTONOMOUS_TRANSACTION`: su `INSERT` se deshizo junto con la operación que falló.

### 3.8 Procesar un lote tolerante a fallos

**Necesidad:** ajustar el precio de todos los productos de una categoría sin que un producto con problema detenga a los demás.

```sql
CREATE OR REPLACE PROCEDURE BOM_CATALOGO.SP_AJUSTAR_PRECIOS_CATEGORIA(
    p_id_categoria IN NUMBER,
    p_porcentaje IN NUMBER,
    p_actualizados OUT NUMBER,
    p_fallidos OUT NUMBER
) IS
BEGIN
    p_actualizados := 0;
    p_fallidos := 0;
    FOR r IN (SELECT ID, PRECIO FROM BOM_CATALOGO.PRODUCTOS WHERE ID_CATEGORIA = p_id_categoria) LOOP
        BEGIN
            UPDATE BOM_CATALOGO.PRODUCTOS
            SET PRECIO = ROUND(r.PRECIO * (1 + p_porcentaje / 100), 2)
            WHERE ID = r.ID;
            p_actualizados := p_actualizados + 1;
        EXCEPTION
            WHEN OTHERS THEN
                BOM_CATALOGO.SP_REGISTRAR_ERROR('SP_AJUSTAR_PRECIOS_CATEGORIA', SQLCODE,
                    'Producto ' || r.ID || ': ' || SQLERRM);
                p_fallidos := p_fallidos + 1;
        END;
    END LOOP;
END;
/
```

El bloque interno atrapa el error **de una fila**: Oracle deshace solo esa sentencia, el error queda registrado y el ciclo sigue. Aquí `WHEN OTHERS` sin `RAISE` es intencional, porque el fallo no se pierde: se cuenta y se registra.

**Prueba:** un aumento del 10% (válido) y una rebaja del 60%, que el trigger de S2 rechaza en cada fila.

```sql
DECLARE
    v_ok NUMBER;
    v_error NUMBER;
BEGIN
    BOM_CATALOGO.SP_AJUSTAR_PRECIOS_CATEGORIA(1, 10, v_ok, v_error);
    DBMS_OUTPUT.PUT_LINE('Aumento 10%: actualizados=' || v_ok || ', fallidos=' || v_error);
    BOM_CATALOGO.SP_AJUSTAR_PRECIOS_CATEGORIA(1, -60, v_ok, v_error);
    DBMS_OUTPUT.PUT_LINE('Rebaja 60%: actualizados=' || v_ok || ', fallidos=' || v_error);
    COMMIT;
END;
/

SELECT MENSAJE_ERROR FROM BOM_CATALOGO.LOG_ERRORES
WHERE OBJETO = 'SP_AJUSTAR_PRECIOS_CATEGORIA';
```

**Producto del paso:** el aumento actualiza todos los productos de la categoría con `fallidos=0`; la rebaja muestra `actualizados=0` y un fallido por producto, cada uno registrado con `ORA-20001`. El procedimiento terminó en ambos casos.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a `LOG_ERRORES` la columna `PILA` y guarda `DBMS_UTILITY.FORMAT_ERROR_BACKTRACE` para saber en qué línea ocurrió el error.
2. Haz que `SP_AJUSTAR_PRECIOS_CATEGORIA` rechace con `-20014` un porcentaje menor a `-100`, antes del ciclo.
3. Crea una vista con la cantidad de errores por objeto y por día.

### 3.9 Conectar con ADS y LP2

**Tabla 4. Matriz de integración BD2, ADS y LP2**

| Objeto BD2 | Decisión ADS | Relación con LP2 |
|---|---|---|
| `SP_REGISTRAR_PRODUCTO` con `-20010` y `-20013` | Integridad: la regla se cumple con cualquier cliente | LP2 valida lo mismo antes de llegar a Oracle: `400` por categoría inexistente (S3) y por precio negativo (S2) |
| `LOG_ERRORES` con transacción autónoma | Auditabilidad y diagnóstico | Complementa el `X-Trace-ID` de LP2: uno registra fallos dentro de Oracle; el otro, en el backend |
| `SP_AJUSTAR_PRECIOS_CATEGORIA` | Tolerancia a fallos en procesos por lotes | Ninguno directo: es un proceso de la base, sin endpoint |

**Producto del paso:** la matriz completada para tu proyecto.

### 3.10 Documentar y subir el avance

Agrega en `bd2/` el script `06_excepciones.sql` con la tabla, el procedimiento autónomo y los objetos reescritos, y la Tabla 3 de códigos de error en el `README.md`.

```powershell
git add .
git commit -m "S3: excepciones, registro autonomo de errores y lote tolerante"
git tag s03
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s03`.

**Evidencia de aprendizaje:** errores con mensajes del negocio, `LOG_ERRORES` con registros que sobrevivieron a la reversión y un lote que terminó a pesar de los fallos.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Incorpora el manejo de errores en la lógica PL/SQL de **tu proyecto**.

1. Crea la tabla de errores y un procedimiento autónomo para registrarlos.
2. Nombra con `PRAGMA EXCEPTION_INIT` al menos un error de Oracle en uno de tus procedimientos.
3. Crea al menos un error del negocio con `RAISE_APPLICATION_ERROR` y documenta tus códigos en una tabla.
4. Maneja `NO_DATA_FOUND` en una función que busque por identificador.
5. Construye un proceso por lotes que continúe ante fallos y registre cada uno.

### 4.2 Propósito

Demostrar que puedes hacer robusta la lógica de tu base de datos, con errores claros, registrados y que no detienen el trabajo, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S03_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado a partir de `LOG_ERRORES`.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el registro de errores necesita una transacción autónoma? ¿Cuándo es correcto no relanzar un error?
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
- Hay al menos una excepción predefinida y dos personalizadas, cada una disparada por un caso de prueba.
- Los códigos de error del negocio están documentados y no se repiten.
- El registro de errores conserva las filas aunque la operación se deshaga.
- Ningún `WHEN OTHERS` silencia un error sin registrarlo.
- El proceso por lotes termina e informa cuántos datos fallaron.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre `PRAGMA EXCEPTION_INIT` y `RAISE_APPLICATION_ERROR`?
2. ¿Qué pasaría con `LOG_ERRORES` sin `PRAGMA AUTONOMOUS_TRANSACTION`?
3. ¿Por qué `WHEN OTHERS THEN NULL` es peligroso?
4. ¿Qué se deshace cuando falla una fila dentro del lote?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Excepciones predefinidas y personalizadas* | 25 | Predefinida, `EXCEPTION_INIT` y `RAISE_APPLICATION_ERROR`, cada una probada, con códigos documentados. | Dos de los tres tipos, probados. | Excepciones sin casos de prueba. | No maneja excepciones. | |
| 2. Registro de errores* | 25 | Registro autónomo que sobrevive a la reversión, demostrado. | Registro funcional sin transacción autónoma. | Registro parcial. | Sin registro de errores. | |
| 3. Tolerancia a fallos* | 25 | Lote que continúa, cuenta y registra cada fallo. | Lote que continúa sin informar los fallos. | Lote que se detiene al primer error. | Sin proceso por lotes. | |
| 4. Scripts reproducibles e integración* | 25 | Scripts en orden, `README.md` con códigos y matriz con ADS y LP2. | Scripts reproducibles con documentación parcial. | Scripts con pasos manuales sin documentar. | No se puede reproducir. | |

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

**Resumen breve:** la lógica del catálogo ahora falla con mensajes del negocio, deja rastro de cada error aunque la operación se deshaga y procesa lotes sin detenerse ante un dato malo.

**Dinámica participativa:** en una ronda, cada estudiante lee una fila de su `LOG_ERRORES` y explica qué la causó.

**Metacognición:** ¿qué error de tu proyecto preferirías que se detuviera y cuál que se registrara y continuara?

**Proyección:** en S4 crearás el esquema de ventas y medirás cómo ejecuta Oracle las consultas, para mejorarlas con evidencia.

## Bibliografía

- Feuerstein, S., & Pribyl, B. (2014). *Oracle PL/SQL programming* (6.ª ed.). O'Reilly Media.
- Oracle. (s. f.). *Oracle Database PL/SQL language reference: PL/SQL error handling*. https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-error-handling.html
