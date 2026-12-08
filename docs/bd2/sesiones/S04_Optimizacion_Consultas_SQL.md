# S4 - Optimización de consultas SQL

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una consulta que responde al instante con cien filas puede tardar minutos con un millón. La diferencia no se ve en el texto de la consulta, sino en el camino que la base elige para resolverla. En esta sesión aprendes a ver ese camino, a entender por qué la base lo eligió y a escribir consultas que le permitan elegir mejor, con evidencia y no con intuición.

### 1.2 Índice

1. Cost Based Optimizer (CBO).
2. Explain Plan.
3. `DBMS_STATS`.
4. Buenas prácticas SQL.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Analizar y mejorar** consultas representativas del proyecto a partir de sus planes de ejecución y de las estadísticas del optimizador, justificando cada cambio con evidencia.

### 1.4 Producto de sesión

Esquema `BOM_VENTAS` con `VENTAS` y `DETALLE_VENTAS` y 100 000 ventas de prueba, estadísticas recolectadas con `DBMS_STATS`, planes de ejecución estimados y reales de tres consultas frecuentes, y una consulta reescrita con estimación mejorada.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los scripts de S1 a S3 ejecutados. Leer el caso de 1.6. | Guías de S1 a S3 y esta guía. |
| Clase presencial | El análisis se construye por incrementos: el docente ejecuta en vivo cada consulta y su plan, y cada estudiante lo replica y compara en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de un plan de ejecución explicado y de una consulta reescrita con su evidencia. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el reporte que funcionaba en desarrollo

El reporte de ventas del mes respondía en un segundo en la computadora del desarrollador, que tenía cien ventas de prueba. En producción, con un año de ventas, tardaba más de un minuto y bloqueaba a los vendedores. El equipo agregó más memoria al servidor y nada cambió: nadie había mirado cómo la base resolvía la consulta.

**Activación de conocimientos previos**

En BD1 escribiste consultas con `WHERE` y `JOIN`: ¿cómo crees que la base encuentra las filas que pides?

**Comprensión**

¿Qué debió revisar el equipo antes de comprar más memoria?

### 1.7 Ubicación en el curso

- Unidad: U1 - Programación y optimización (Oracle XE).
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Motor transaccional Oracle optimizado.
- Avance del producto en esta sesión: esquema de ventas con volumen y consultas analizadas con planes de ejecución.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: PL/SQL aplicado"] --> B["S2: Triggers y auditoría"] --> C["S3: Excepciones"] --> D["S4: Optimización de consultas"] --> E["S5: Índices"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Cómo decide Oracle el camino de una consulta**

```mermaid
flowchart TB
    Q["Consulta SQL"] --> CBO["Cost Based Optimizer"]
    ST[("Estadísticas: filas, valores distintos, histogramas")] --> CBO
    CBO --> P1["Plan A: lectura completa de la tabla"]
    CBO --> P2["Plan B: acceso por índice"]
    P1 --> E["Plan elegido: el de menor costo estimado"]
    P2 --> E
    E --> R["Ejecución y resultado"]
```

Lectura del diagrama: Oracle no ejecuta la consulta tal como está escrita. El optimizador genera varios caminos posibles, estima el costo de cada uno con las estadísticas de las tablas y elige el más barato. Si las estadísticas son malas o la consulta impide usar un camino, la elección será mala aunque el SQL "esté bien".

### 2.2 Cost Based Optimizer (CBO)

El **optimizador basado en costos** (CBO) estima cuántas filas devuelve cada paso (**cardinalidad**) y cuánto cuesta producirlas, y elige el plan de menor **costo**. El costo es una estimación interna, no segundos: sirve para comparar planes de una misma consulta.

**Tabla 2. Operaciones frecuentes de un plan**

| Operación | Significa | Suele ser buena cuando |
|---|---|---|
| `TABLE ACCESS FULL` | Lee todos los bloques de la tabla | Se necesita una gran parte de las filas |
| `INDEX RANGE SCAN` | Recorre un rango de un índice | Se necesita una pequeña parte de las filas |
| `TABLE ACCESS BY INDEX ROWID` | Lee las filas que el índice señaló | Después de un acceso por índice |
| `HASH JOIN` | Une dos conjuntos con una tabla hash en memoria | Ambos conjuntos son grandes |
| `NESTED LOOPS` | Por cada fila de un lado, busca en el otro | Un lado es pequeño y el otro tiene índice |
| `SORT` / `HASH GROUP BY` | Ordena o agrupa | Hay `ORDER BY` o `GROUP BY` |

### 2.3 Explain Plan

`EXPLAIN PLAN FOR <consulta>` guarda el plan **estimado** sin ejecutar la consulta, y `DBMS_XPLAN.DISPLAY` lo muestra. Para ver lo que **realmente** pasó, se ejecuta la consulta con la pista `/*+ GATHER_PLAN_STATISTICS */` y se consulta `DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST')`: muestra, por cada paso, las filas estimadas (`E-Rows`) y las reales (`A-Rows`). Una gran diferencia entre ambas es la pista principal de un mal plan.

### 2.4 `DBMS_STATS`

Las **estadísticas** describen las tablas: cantidad de filas, bloques, valores distintos por columna y su distribución. Se recolectan con `DBMS_STATS.GATHER_TABLE_STATS` o `GATHER_SCHEMA_STATS`. Después de una carga masiva, las estadísticas quedan desactualizadas y el optimizador estima mal: recolectarlas es parte de la carga.

### 2.5 Buenas prácticas SQL

**Tabla 3. Buenas prácticas con impacto en el plan**

| Práctica | Evita | Ejemplo |
|---|---|---|
| Comparar la columna sin funciones encima | Que el optimizador no pueda estimar ni usar índices | `FECHA >= :inicio` en vez de `TO_CHAR(FECHA, 'YYYY-MM') = :mes` |
| Pedir solo las columnas necesarias | Leer y transportar datos que no se usan | `SELECT ID, TOTAL` en vez de `SELECT *` |
| Usar variables de enlace (`:valor`) | Que cada valor distinto genere un plan nuevo | `WHERE ESTADO = :estado` |
| Filtrar antes de agrupar | Agrupar filas que después se descartan | `WHERE` antes que `HAVING` |
| Recolectar estadísticas después de cargar | Estimaciones basadas en una tabla vacía | `DBMS_STATS` al final de la carga |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** análisis guiado de las consultas frecuentes de ventas con planes de ejecución (Producto de la sesión en 1.4).

**Propósito de la actividad:** aprender a leer un plan y a justificar una mejora con evidencia, antes de decidir índices en S5.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una consulta, su plan y su lectura. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear el esquema de ventas.
- **3.3** Cargar un volumen de datos de prueba.
- **3.4** Recolectar estadísticas.
- **3.5** Leer el plan estimado de una consulta frecuente.
- **3.6** Comparar el plan estimado con el real.
- **3.7** Reescribir una consulta que el optimizador estima mal.
- **3.8** Analizar el plan de una consulta con unión y agrupación.
- **3.9** Conectar con ADS y LP2.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker start bomerp-oracle-dev
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 200
SET PAGESIZE 100
SELECT USERNAME FROM DBA_USERS WHERE USERNAME IN ('BOM_CATALOGO', 'BOMERP_APP', 'BOM_VENTAS');
```

**Producto del paso:** `BOM_CATALOGO` y `BOMERP_APP`, y `BOM_VENTAS` si ya hiciste LP2 S4. Todos los pasos de hoy se ejecutan como `system`.

### 3.2 Crear el esquema de ventas

**Necesidad:** el esquema donde vive la operación de venta. Es el mismo DDL de LP2 S4: si ya lo ejecutaste allí, salta al paso 3.3.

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
```

`BOMERP_APP` no recibe `DELETE`: en el dominio, una venta se anula, no se borra.

**Producto del paso:** el usuario `BOM_VENTAS` con sus dos tablas.

### 3.3 Cargar un volumen de datos de prueba

**Necesidad:** con diez filas todos los planes parecen buenos. Se cargan 100 000 ventas repartidas en el último año, una de cada veinte anulada, con un detalle cada una.

```sql
INSERT INTO BOM_VENTAS.VENTAS (FECHA, ESTADO, TOTAL)
SELECT SYSTIMESTAMP - NUMTODSINTERVAL(DBMS_RANDOM.VALUE(0, 365), 'DAY'),
       CASE WHEN MOD(LEVEL, 20) = 0 THEN 'ANULADA' ELSE 'REGISTRADA' END,
       ROUND(DBMS_RANDOM.VALUE(10, 2000), 2)
FROM DUAL
CONNECT BY LEVEL <= 100000;

INSERT INTO BOM_VENTAS.DETALLE_VENTAS (ID_VENTA, ID_PRODUCTO, NOMBRE_PRODUCTO, PRECIO_UNITARIO, CANTIDAD, SUBTOTAL)
SELECT ID, 1, 'Producto de prueba', TOTAL, 1, TOTAL
FROM BOM_VENTAS.VENTAS;

COMMIT;

SELECT ESTADO, COUNT(*) FROM BOM_VENTAS.VENTAS GROUP BY ESTADO;
```

`CONNECT BY LEVEL` genera filas a partir de `DUAL`; `DBMS_RANDOM` reparte fechas y montos.

**Producto del paso:** unas 95 000 ventas `REGISTRADA` y 5 000 `ANULADA` (más las que hayas registrado desde LP2).

### 3.4 Recolectar estadísticas

**Necesidad:** que el optimizador conozca el tamaño real de las tablas. Mira primero lo que sabe:

```sql
SELECT TABLE_NAME, NUM_ROWS, LAST_ANALYZED
FROM DBA_TABLES WHERE OWNER = 'BOM_VENTAS';
```

Recolecta las estadísticas del esquema:

```sql
BEGIN
    DBMS_STATS.GATHER_SCHEMA_STATS(ownname => 'BOM_VENTAS');
END;
/

SELECT TABLE_NAME, NUM_ROWS, LAST_ANALYZED
FROM DBA_TABLES WHERE OWNER = 'BOM_VENTAS';

SELECT COLUMN_NAME, NUM_DISTINCT, HISTOGRAM
FROM DBA_TAB_COL_STATISTICS
WHERE OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS';
```

**Producto del paso:** `NUM_ROWS` cercano a 100 000 en ambas tablas, con fecha de análisis de hoy, y `ESTADO` con 2 valores distintos.

**Error frecuente:** `NUM_ROWS` sigue vacío. El `BEGIN ... END;` no terminó con `/` en una línea sola, y SQL*Plus no lo ejecutó.

### 3.5 Leer el plan estimado de una consulta frecuente

**Necesidad:** saber cómo resuelve Oracle una de las consultas más frecuentes del negocio: las ventas anuladas.

```sql
EXPLAIN PLAN FOR
SELECT ID, FECHA, TOTAL
FROM BOM_VENTAS.VENTAS
WHERE ESTADO = 'ANULADA';

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

**Producto del paso:** un plan con `TABLE ACCESS FULL` sobre `VENTAS` y una columna `Rows` cercana a 50 000. Si ya consultaste antes las ventas por estado, Oracle pudo haber creado el histograma por su cuenta y verás desde el inicio una cifra cercana a 5 000.

Lee la columna `Rows`: el optimizador estima la mitad de la tabla porque solo sabe que hay **dos** valores distintos y supone que se reparten por igual. En realidad son 5 000. Esa diferencia se corrige con un **histograma** de `ESTADO`, que las estadísticas crean cuando la columna se usa en filtros:

```sql
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS',
        method_opt => 'FOR COLUMNS ESTADO SIZE 254');
END;
/

EXPLAIN PLAN FOR
SELECT ID, FECHA, TOTAL FROM BOM_VENTAS.VENTAS WHERE ESTADO = 'ANULADA';

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);
```

**Producto del paso:** la estimación de `Rows` baja a un valor cercano a 5 000. El plan sigue siendo `FULL` porque todavía no hay índice; la estimación correcta es lo que permitirá que el índice de S5 se use cuando convenga.

### 3.6 Comparar el plan estimado con el real

**Necesidad:** comprobar si la estimación coincide con lo que ocurre al ejecutar.

```sql
SET SERVEROUTPUT OFF

SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS
WHERE ESTADO = 'ANULADA';

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

`SET SERVEROUTPUT OFF` evita que `DISPLAY_CURSOR` muestre el plan de una llamada interna de SQL*Plus en vez del de tu consulta.

**Producto del paso:** el plan con `E-Rows` (estimadas) y `A-Rows` (reales) cercanas a 5 000, y la columna `Buffers` con los bloques leídos.

### 3.7 Reescribir una consulta que el optimizador estima mal

**Necesidad:** el reporte de ventas del mes actual. Una forma frecuente de escribirlo aplica una función sobre la columna:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS
WHERE TO_CHAR(FECHA, 'YYYY-MM') = TO_CHAR(SYSDATE, 'YYYY-MM');

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

Compara `E-Rows` con `A-Rows`: con una función encima de `FECHA`, el optimizador no puede usar las estadísticas de la columna y aplica un porcentaje fijo (alrededor de 1 000 filas), lejos de las reales. Reescríbela como un **rango** sobre la columna sin funciones:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS
WHERE FECHA >= TRUNC(SYSDATE, 'MM')
  AND FECHA < ADD_MONTHS(TRUNC(SYSDATE, 'MM'), 1);

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** el mismo resultado en ambas versiones, pero en la segunda `E-Rows` queda cerca de `A-Rows`. Además, en S5 solo la segunda podrá usar un índice sobre `FECHA`.

**Error frecuente:** las dos versiones devuelven cantidades distintas. La segunda usa `<` en el límite superior: si usas `<=` con el primer día del mes siguiente, incluyes ventas de ese día.

### 3.8 Analizar el plan de una consulta con unión y agrupación

**Necesidad:** el reporte de unidades y montos por estado, que une la cabecera con su detalle.

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ v.ESTADO, COUNT(*) AS LINEAS, SUM(d.SUBTOTAL) AS MONTO
FROM BOM_VENTAS.VENTAS v
JOIN BOM_VENTAS.DETALLE_VENTAS d ON d.ID_VENTA = v.ID
WHERE v.FECHA >= ADD_MONTHS(SYSDATE, -3)
GROUP BY v.ESTADO;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** un plan con `HASH JOIN` entre las dos tablas y un `HASH GROUP BY` al final. Explica por qué Oracle eligió `HASH JOIN`: los dos conjuntos son grandes y `DETALLE_VENTAS.ID_VENTA` no tiene índice todavía.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Reescribe una consulta con `SELECT *` pidiendo solo tres columnas y compara la columna `Bytes` del plan.
2. Ejecuta la misma consulta con dos valores literales distintos y con una variable de enlace, y compara en `V$SQL` cuántos cursores se generaron.
3. Agrega un filtro en `HAVING` que debería ir en `WHERE` y compara `A-Rows` antes del agrupamiento.

### 3.9 Conectar con ADS y LP2

**Tabla 4. Matriz de integración BD2, ADS y LP2**

| Hallazgo BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| Las ventas por estado y por rango de fecha son las consultas frecuentes | Rendimiento (atributo 3 de ADS S1) | Los filtros de S5 de LP2 usan estado y fechas |
| Un filtro por fecha debe ser un rango, no una función sobre la columna | Mantenibilidad del rendimiento | LP2 S5 filtra con `fecha >= desde AND fecha < hasta` |
| `DETALLE_VENTAS.ID_VENTA` sin índice obliga a `HASH JOIN` en todo el volumen | Rendimiento | Se resuelve en S5 de BD2 con un índice |

**Producto del paso:** la matriz con tus hallazgos.

### 3.10 Documentar y subir el avance

Agrega en `bd2/` los scripts `07_ventas.sql` (DDL y permisos), `08_carga_prueba.sql` (volumen y estadísticas) y `09_planes.sql` (consultas analizadas), y en `README.md` una tabla con cada consulta, su plan y su lectura.

```powershell
git add .
git commit -m "S4: esquema de ventas y analisis de planes de ejecucion"
git tag s04
git push origin main --tags
```

**Producto del paso:** repositorio con los scripts reproducibles y la etiqueta `s04`.

**Evidencia de aprendizaje:** estadísticas recolectadas, un plan estimado y uno real explicados, y una consulta reescrita cuya estimación se acercó a la realidad.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Analiza y mejora las consultas frecuentes de **tu proyecto**.

1. Carga un volumen de prueba de al menos 50 000 filas en tu tabla transaccional.
2. Recolecta estadísticas y muestra `NUM_ROWS` y los valores distintos de las columnas que filtras.
3. Elige tres consultas frecuentes del negocio y muestra su plan estimado y su plan real.
4. Reescribe al menos una consulta con una buena práctica y demuestra la mejora con `E-Rows`, `A-Rows` o `Buffers`.
5. Registra qué consultas necesitarán un índice en S5 y por qué.

### 4.2 Propósito

Demostrar que puedes justificar el rendimiento de una consulta con planes y estadísticas, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S04_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de los planes con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** una estimación equivocada del optimizador y su causa.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el optimizador puede elegir un mal plan aunque la consulta esté bien escrita? ¿Qué evidencia usarías para convencer a tu equipo de reescribir una consulta?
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
- La tabla transaccional del proyecto tiene un volumen de prueba y estadísticas recolectadas.
- Cada consulta analizada muestra su plan y una lectura de las operaciones principales.
- Hay al menos una comparación entre filas estimadas y reales.
- Una consulta reescrita muestra evidencia de mejora.
- Los scripts se ejecutan en orden sobre una base limpia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué significa el costo de un plan y por qué no son segundos?
2. ¿Qué indica una gran diferencia entre `E-Rows` y `A-Rows`?
3. ¿Por qué `TO_CHAR(FECHA, ...)` perjudica la estimación?
4. ¿Cuándo un `TABLE ACCESS FULL` es la mejor opción?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Volumen y estadísticas* | 25 | Volumen representativo y estadísticas verificadas con `NUM_ROWS` y valores distintos. | Estadísticas recolectadas sin verificación. | Volumen insuficiente para conclusiones. | Sin estadísticas. | |
| 2. Lectura de planes de ejecución* | 25 | Planes estimados y reales explicados operación por operación. | Planes correctos con explicación parcial. | Planes sin explicación. | Sin planes. | |
| 3. Mejora con evidencia* | 25 | Consulta reescrita con mejora demostrada en estimación o lecturas. | Reescritura con evidencia parcial. | Reescritura sin evidencia. | Sin mejora. | |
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

**Resumen breve:** viste cómo decide Oracle el camino de una consulta, por qué las estadísticas cambian esa decisión y cómo una consulta mal escrita impide que el optimizador estime bien.

**Dinámica participativa:** en una ronda, cada estudiante muestra un plan y explica en una frase su operación más costosa.

**Metacognición:** ¿qué consulta de tu proyecto creías rápida y el plan te mostró lo contrario?

**Proyección:** en S5 crearás índices para las consultas de hoy y medirás si el optimizador los usa y cuánto mejoran.

## Bibliografía

- Lewis, J. (2006). *Cost-based Oracle fundamentals*. Apress.
- Oracle. (s. f.). *Oracle Database SQL tuning guide*. https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/
- Oracle. (s. f.). *Oracle Database PL/SQL packages and types reference: DBMS_STATS and DBMS_XPLAN*. https://docs.oracle.com/en/database/oracle/oracle-database/23/arpls/
