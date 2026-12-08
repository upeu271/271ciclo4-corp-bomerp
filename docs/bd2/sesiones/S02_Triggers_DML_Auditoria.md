# S2 - Triggers DML y auditoría

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una regla que depende de que cada programa la recuerde termina rompiéndose: basta un script o una herramienta que escriba directo en la tabla. Y cuando algo cambia sin explicación, hace falta saber qué valor tenía antes, cuál tiene ahora y quién lo cambió. En esta sesión haces que la base de datos aplique reglas y registre cambios por sí misma, sin importar quién escriba.

### 1.2 Índice

1. Triggers DML.
2. `:OLD` y `:NEW`.
3. Reglas automáticas de negocio.
4. Auditoría básica.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Implementar y probar** triggers DML que apliquen una regla de negocio y registren una auditoría básica de cambios, usando `:OLD` y `:NEW`.

### 1.4 Producto de sesión

Tabla `BOM_CATALOGO.PRODUCTO_AUDITORIA`, trigger de regla `TRG_PRODUCTO_PRECIO_BU` y trigger de auditoría `TRG_PRODUCTO_AUDITORIA` sobre `PRODUCTOS`, probados con casos válidos y rechazados, y con evidencia de un cambio hecho desde el backend de LP2.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los scripts de S1 ejecutados. Leer el caso de 1.6. | Guía de S1 y esta guía. |
| Clase presencial | Los triggers se construyen por incrementos: el docente escribe en vivo el patrón y cada estudiante lo replica y verifica en su equipo. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión de un caso rechazado y de la tabla de auditoría con registros. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el precio que bajó a la mitad

Una mañana, un producto amaneció con el precio a menos de la mitad y se vendieron decenas de unidades antes de que alguien lo notara. El backend validaba que el precio no fuera negativo, pero el cambio se hizo con una herramienta que escribía directo en la tabla. Nadie pudo decir quién lo hizo ni cuál era el precio original.

**Activación de conocimientos previos**

En S1 viste que un `CHECK` rechaza un precio negativo aunque no pases por el procedimiento: ¿por qué funciona sin importar quién escriba?

**Comprensión**

¿Qué dos cosas debió hacer la base de datos para evitar el problema y para poder explicarlo después?

### 1.7 Ubicación en el curso

- Unidad: U1 - Programación y optimización (Oracle XE).
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Motor transaccional Oracle optimizado.
- Avance del producto en esta sesión: reglas automáticas y auditoría de cambios sobre `PRODUCTOS`.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: PL/SQL aplicado"] --> B["S2: Triggers y auditoría"] --> C["S3: Excepciones"] --> D["S4: Optimización de consultas"] --> E["S5: Índices"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Triggers sobre `PRODUCTOS`**

```mermaid
flowchart TB
    APP["Cualquier cliente: backend LP2, script o SQL directo"] -->|"INSERT / UPDATE / DELETE"| T[("BOM_CATALOGO.PRODUCTOS")]
    T -->|"antes de escribir"| BU["TRG_PRODUCTO_PRECIO_BU: rechaza bajadas de más del 50%"]
    T -->|"después de escribir"| AU["TRG_PRODUCTO_AUDITORIA"]
    AU --> A[("PRODUCTO_AUDITORIA")]
```

Lectura del diagrama: cualquier escritura en `PRODUCTOS` pasa por dos triggers. El primero, **antes** de escribir, puede rechazar la operación. El segundo, **después** de escribir, deja constancia del cambio en otra tabla. Ninguno depende de que el cliente sepa que existen.

### 2.2 Triggers DML

Un **trigger** es un bloque PL/SQL que Oracle ejecuta automáticamente cuando ocurre un evento. Un trigger **DML** (Data Manipulation Language) responde a `INSERT`, `UPDATE` o `DELETE` sobre una tabla.

**Tabla 2. Momento y nivel de un trigger DML**

| Opción | Cuándo se ejecuta | Para qué sirve |
|---|---|---|
| `BEFORE` | Antes de escribir la fila | Validar o rechazar; ajustar valores |
| `AFTER` | Después de escribir la fila | Registrar el cambio en otra tabla |
| `FOR EACH ROW` | Una vez por cada fila afectada | Acceder a los valores de esa fila |
| Sin `FOR EACH ROW` | Una vez por sentencia | Controles globales de la sentencia |

### 2.3 `:OLD` y `:NEW`

En un trigger de fila, `:OLD` contiene los valores **antes** del cambio y `:NEW` los valores **después**. En un `INSERT`, `:OLD` es nulo; en un `DELETE`, `:NEW` es nulo. Dentro del trigger, `INSERTING`, `UPDATING` y `DELETING` dicen qué evento lo disparó.

### 2.4 Reglas automáticas de negocio

Una **regla automática** es una validación que la base aplica sin que nadie la llame. Para rechazar una operación se usa `RAISE_APPLICATION_ERROR(-20001, 'mensaje')`: aborta la sentencia y devuelve un error con número entre `-20000` y `-20999`, reservados para errores del negocio. Una regla sobre una sola fila, como "el precio no baja más del 50%", es un buen caso: un `CHECK` no puede compararla con el valor anterior; un trigger sí.

### 2.5 Auditoría básica

La **auditoría** registra quién cambió qué y cuándo. La tabla de auditoría guarda el identificador, la acción, los valores anteriores y nuevos, la fecha y el usuario Oracle (`USER`). No lleva clave foránea hacia `PRODUCTOS`: el registro de un `DELETE` debe sobrevivir aunque el producto ya no exista.

**Error frecuente:** consultar la propia tabla `PRODUCTOS` dentro de un trigger de fila provoca `ORA-04091: table is mutating`. El trigger solo debe usar `:OLD` y `:NEW`.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** construcción guiada de los triggers de regla y auditoría sobre `PRODUCTOS` (Producto de la sesión en 1.4).

**Propósito de la actividad:** obtener una regla y una auditoría que se aplican solas, y verlas actuar sobre un cambio real del backend.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una necesidad, poco código y una prueba. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Definir la regla y el alcance de la auditoría.
- **3.3** Crear la tabla de auditoría.
- **3.4** Crear el trigger de regla.
- **3.5** Probar la regla con un caso válido y uno rechazado.
- **3.6** Crear el trigger de auditoría.
- **3.7** Verificar la auditoría.
- **3.8** Auditar un cambio hecho desde el backend.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker start bomerp-oracle-dev
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT ID, NOMBRE, PRECIO, STOCK FROM BOM_CATALOGO.PRODUCTOS;
```

**Producto del paso:** los productos de S1 listados. Todos los pasos de hoy se ejecutan como `system`.

**Error frecuente:** `ORA-00942: table or view does not exist`. Falta ejecutar los scripts de S1 en orden.

### 3.2 Definir la regla y el alcance de la auditoría

**Pregunta:** ¿qué cambio no debe permitirse y qué cambios deben quedar registrados?

**Tabla 3. Regla de negocio y alcance de la auditoría**

| Elemento | Respuesta (BomERP) |
|---|---|
| Tabla protegida | `BOM_CATALOGO.PRODUCTOS` |
| Regla automática | El precio no puede bajar más del 50% en un solo ajuste |
| Operaciones auditadas | `INSERT`, `UPDATE` y `DELETE` |
| Datos de cada evento | Producto, acción, precio y stock anterior y nuevo, fecha y usuario Oracle |

**Producto del paso:** la tabla completada para tu dominio.

### 3.3 Crear la tabla de auditoría

```sql
CREATE TABLE BOM_CATALOGO.PRODUCTO_AUDITORIA (
    ID_AUDITORIA NUMBER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    ID_PRODUCTO NUMBER NOT NULL,
    ACCION VARCHAR2(10) NOT NULL,
    PRECIO_ANTERIOR NUMBER(10,2),
    PRECIO_NUEVO NUMBER(10,2),
    STOCK_ANTERIOR NUMBER(10),
    STOCK_NUEVO NUMBER(10),
    FECHA_EVENTO TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
    USUARIO_ORACLE VARCHAR2(128) DEFAULT USER NOT NULL
);
```

`USUARIO_ORACLE` toma por defecto `USER`: el usuario de la sesión que hizo el cambio, sea `SYSTEM`, `BOMERP_APP` u otro.

**Producto del paso:** `Table created.`

### 3.4 Crear el trigger de regla

**Necesidad:** rechazar una bajada de precio mayor al 50%, comparando el valor anterior con el nuevo.

```sql
CREATE OR REPLACE TRIGGER BOM_CATALOGO.TRG_PRODUCTO_PRECIO_BU
BEFORE UPDATE OF PRECIO ON BOM_CATALOGO.PRODUCTOS
FOR EACH ROW
BEGIN
    IF :NEW.PRECIO < :OLD.PRECIO * 0.5 THEN
        RAISE_APPLICATION_ERROR(-20001,
            'El precio no puede bajar mas del 50% en un solo ajuste. Actual: '
            || :OLD.PRECIO || ', propuesto: ' || :NEW.PRECIO);
    END IF;
END;
/
```

`UPDATE OF PRECIO` limita el trigger a las sentencias que tocan esa columna: cambiar solo el nombre no lo dispara.

**Producto del paso:** `Trigger created.`

**Error frecuente:** `Warning: Trigger created with compilation errors.` Ejecuta `SHOW ERRORS TRIGGER BOM_CATALOGO.TRG_PRODUCTO_PRECIO_BU` para ver la línea.

### 3.5 Probar la regla con un caso válido y uno rechazado

Caso válido (baja 25%):

```sql
UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 135.38 WHERE NOMBRE = 'Teclado mecanico';
COMMIT;
```

Caso rechazado (baja 75%):

```sql
UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 30 WHERE NOMBRE = 'Teclado mecanico';
```

**Producto del paso:** el primer `UPDATE` responde `1 row updated.`; el segundo falla con:

```text
ORA-20001: El precio no puede bajar mas del 50% en un solo ajuste. Actual: 135.38, propuesto: 30
```

### 3.6 Crear el trigger de auditoría

**Necesidad:** dejar constancia de cada escritura en `PRODUCTOS`, con los valores antes y después.

```sql
CREATE OR REPLACE TRIGGER BOM_CATALOGO.TRG_PRODUCTO_AUDITORIA
AFTER INSERT OR UPDATE OR DELETE ON BOM_CATALOGO.PRODUCTOS
FOR EACH ROW
DECLARE
    v_accion VARCHAR2(10);
BEGIN
    IF INSERTING THEN
        v_accion := 'INSERT';
    ELSIF UPDATING THEN
        v_accion := 'UPDATE';
    ELSE
        v_accion := 'DELETE';
    END IF;

    INSERT INTO BOM_CATALOGO.PRODUCTO_AUDITORIA
        (ID_PRODUCTO, ACCION, PRECIO_ANTERIOR, PRECIO_NUEVO, STOCK_ANTERIOR, STOCK_NUEVO)
    VALUES
        (COALESCE(:NEW.ID, :OLD.ID), v_accion, :OLD.PRECIO, :NEW.PRECIO, :OLD.STOCK, :NEW.STOCK);
END;
/
```

`COALESCE(:NEW.ID, :OLD.ID)` toma el identificador del valor que exista: en un `DELETE`, `:NEW.ID` es nulo.

**Producto del paso:** `Trigger created.`

### 3.7 Verificar la auditoría

Ejecuta un registro, un ajuste válido, un ajuste rechazado y una eliminación:

```sql
SET SERVEROUTPUT ON
DECLARE
    v_id NUMBER;
BEGIN
    BOM_CATALOGO.SP_REGISTRAR_PRODUCTO(1, 'Mouse inalambrico', 80.00, 40, v_id);
    UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 60.00 WHERE ID = v_id;
    DBMS_OUTPUT.PUT_LINE('Producto de prueba: ' || v_id);
    COMMIT;
END;
/

UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 20.00 WHERE NOMBRE = 'Mouse inalambrico';

DELETE FROM BOM_CATALOGO.PRODUCTOS WHERE NOMBRE = 'Mouse inalambrico';
COMMIT;
```

```sql
SELECT ID_PRODUCTO, ACCION, PRECIO_ANTERIOR, PRECIO_NUEVO, USUARIO_ORACLE
FROM BOM_CATALOGO.PRODUCTO_AUDITORIA
ORDER BY ID_AUDITORIA;
```

**Producto del paso:** tres filas para el producto de prueba: `INSERT` (nulo → 80), `UPDATE` (80 → 60) y `DELETE` (60 → nulo), todas con `USUARIO_ORACLE = SYSTEM`. El ajuste a 20 no aparece: el trigger `BEFORE` lo rechazó y la fila nunca se escribió.

**Error frecuente:** la auditoría no muestra el `UPDATE` de 3.5. Es correcto: el trigger de auditoría se creó después.

### 3.8 Auditar un cambio hecho desde el backend

**Necesidad:** comprobar que la regla y la auditoría actúan también cuando escribe la aplicación, que se conecta con `BOMERP_APP`.

Con el backend de LP2 en ejecución (S2), actualiza un producto desde la API:

```powershell
@{ nombre = "Mouse optico"; precio = 40.00; stock = 60 } | ConvertTo-Json | Set-Content $env:TEMP\mouse.json
curl.exe -i -X PUT http://localhost:8080/api/v1/productos/2 -H "Content-Type: application/json" -d "@$env:TEMP\mouse.json"
```

```sql
SELECT ID_PRODUCTO, ACCION, PRECIO_ANTERIOR, PRECIO_NUEVO, USUARIO_ORACLE
FROM BOM_CATALOGO.PRODUCTO_AUDITORIA
WHERE ID_PRODUCTO = 2;
```

Si no llevas LP2, haz el mismo cambio conectado como `BOMERP_APP`:

```powershell
docker exec -it bomerp-oracle-dev sqlplus BOMERP_APP/123456@localhost:1521/FREEPDB1
```

```sql
UPDATE BOM_CATALOGO.PRODUCTOS SET PRECIO = 40.00 WHERE ID = 2;
COMMIT;
```

**Producto del paso:** una fila `UPDATE` (45 → 40) con `USUARIO_ORACLE = BOMERP_APP`. La base sabe que el cambio vino de la aplicación, aunque la aplicación no sepa que existe la auditoría.

**Tabla 4. Matriz de integración BD2, ADS y LP2**

| Objeto BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| `TRG_PRODUCTO_PRECIO_BU` | Integridad: la regla se cumple sin importar el cliente | Un `PUT` que baje más del 50% falla: Oracle devuelve `ORA-20001` y el backend responde `500` |
| `TRG_PRODUCTO_AUDITORIA` | Auditabilidad (Tabla 4 de ADS S1) | Ninguno: el backend no necesita saber que existe |
| `PRODUCTO_AUDITORIA` | Trazabilidad de cambios | Complementa el `X-Trace-ID` de los logs del backend |

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Agrega a la auditoría una columna `NOMBRE_ANTERIOR` y regístrala solo cuando el nombre cambie.
2. Crea un trigger `BEFORE INSERT` que guarde el nombre del producto en mayúsculas.
3. Escribe una consulta que muestre, por producto, cuántos cambios de precio tuvo.

### 3.9 Documentar y subir el avance

Agrega en `bd2/` el script `05_triggers.sql` con la tabla y los dos triggers, y en el `README.md` cómo probarlos.

```powershell
git add .
git commit -m "S2: triggers de regla y auditoria sobre productos"
git tag s02
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s02`.

**Evidencia de aprendizaje:** regla que rechaza un ajuste inválido, auditoría con `INSERT`, `UPDATE` y `DELETE`, y un cambio hecho por `BOMERP_APP` registrado con su usuario.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Implementa triggers de regla y auditoría en **tu proyecto**.

1. Define una regla que dependa del valor anterior de una fila y que un `CHECK` no pueda expresar.
2. Crea la tabla de auditoría de tu tabla principal, sin clave foránea hacia ella.
3. Implementa el trigger de regla con `RAISE_APPLICATION_ERROR` y pruébalo con un caso válido y uno rechazado.
4. Implementa el trigger de auditoría para `INSERT`, `UPDATE` y `DELETE`.
5. Muestra un cambio hecho por el usuario técnico de la aplicación registrado en la auditoría.

### 4.2 Propósito

Demostrar que puedes hacer que la base aplique reglas y registre cambios por sí misma, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S02_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué una regla en un trigger protege más que la misma regla en el backend? ¿Qué costo tiene ponerla en la base?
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
- La regla compara `:OLD` con `:NEW` y rechaza un caso con un error del rango `-20000` a `-20999`.
- La auditoría registra `INSERT`, `UPDATE` y `DELETE` con valores anteriores y nuevos.
- La tabla de auditoría no tiene clave foránea hacia la tabla auditada.
- Hay evidencia de un cambio registrado con el usuario técnico de la aplicación.
- Los scripts se ejecutan en orden sobre una base limpia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué la regla va en un trigger `BEFORE` y la auditoría en uno `AFTER`?
2. ¿Qué valor tiene `:OLD` en un `INSERT`?
3. ¿Por qué el ajuste rechazado no aparece en la auditoría?
4. ¿Por qué la tabla de auditoría no tiene clave foránea?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Trigger de regla de negocio* | 25 | Compara `:OLD` y `:NEW`, rechaza con mensaje claro y se prueba con caso válido y rechazado. | Funciona con una prueba incompleta. | Regla trivial o sin caso rechazado. | No implementa la regla. | |
| 2. Trigger de auditoría* | 25 | Registra los tres eventos con valores anteriores, nuevos, fecha y usuario. | Registra los eventos con datos parciales. | Registra solo un evento. | No implementa auditoría. | |
| 3. Evidencia con el usuario de la aplicación* | 25 | Cambio hecho por el usuario técnico y registrado con su nombre. | Evidencia parcial del usuario técnico. | Solo cambios hechos como administrador. | Sin evidencia. | |
| 4. Scripts reproducibles e integración* | 25 | Scripts en orden, `README.md` y matriz con ADS y LP2. | Scripts reproducibles con documentación parcial. | Scripts con pasos manuales sin documentar. | No se puede reproducir. | |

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

**Resumen breve:** la base ahora aplica una regla que ningún `CHECK` podía expresar y registra cada cambio con el usuario que lo hizo, sin depender de que el cliente coopere.

**Dinámica participativa:** en una ronda, cada estudiante lee una fila de su auditoría y cuenta qué pasó con ese producto.

**Metacognición:** ¿qué regla de tu proyecto pondrías en un trigger y cuál dejarías solo en el backend?

**Proyección:** en S3 el error `ORA-20001` dejará de ser un mensaje crudo: manejarás excepciones predefinidas y propias, y registrarás los errores.

## Bibliografía

- Feuerstein, S., & Pribyl, B. (2014). *Oracle PL/SQL programming* (6.ª ed.). O'Reilly Media.
- Oracle. (s. f.). *Oracle Database PL/SQL language reference: PL/SQL triggers*. https://docs.oracle.com/en/database/oracle/oracle-database/23/lnpls/plsql-triggers.html
