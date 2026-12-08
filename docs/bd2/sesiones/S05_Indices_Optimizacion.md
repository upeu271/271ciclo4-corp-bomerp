# S5 - Índices para optimización

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Un índice puede convertir una consulta de un minuto en una de milisegundos, y también puede no servir de nada o volver lentas las inserciones. La diferencia está en elegir bien: qué columnas, en qué orden, de qué tipo y para qué consulta. En esta sesión creas índices para las consultas que mediste en S4 y compruebas con el plan de ejecución si de verdad ayudan.

### 1.2 Índice

1. Índices B-Tree.
2. Índices Bitmap.
3. Function-Based Index.
4. Selectividad.
5. Estrategias de indexación.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Diseñar e implementar** índices pertinentes según las consultas frecuentes y la selectividad de sus columnas, y demostrar su efecto con planes de ejecución.

### 1.4 Producto de sesión

Índices `IX_DETALLE_VENTA`, `IX_VENTAS_ESTADO_FECHA`, `IX_VENTAS_DIA` (basado en función) y un índice Bitmap sobre una tabla de consulta histórica, con su plan antes y después, la selectividad de cada columna y una tabla de decisiones que incluye los índices que se descartaron.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los datos y las consultas de S4. Leer el caso de 1.6. | Guía de S4 y esta guía. |
| Clase presencial | Los índices se construyen por incrementos: el docente crea en vivo un índice y compara el plan, y cada estudiante lo replica en su equipo. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de un índice con su plan antes y después y de un índice descartado con su razón. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la tabla con doce índices

Para que "todo fuera rápido", un equipo creó un índice por cada columna de la tabla de ventas. Las consultas no mejoraron como esperaban: Oracle ignoraba la mayoría de los índices. En cambio, registrar una venta se volvió más lento, porque cada inserción tenía que actualizar doce estructuras.

**Activación de conocimientos previos**

En S4 viste un `TABLE ACCESS FULL` sobre `VENTAS`: ¿qué consulta te pareció la mejor candidata para un índice y por qué?

**Comprensión**

¿Por qué Oracle ignoraba la mayoría de esos doce índices?

### 1.7 Ubicación en el curso

- Unidad: U1 - Programación y optimización (Oracle XE).
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Motor transaccional Oracle optimizado.
- Avance del producto en esta sesión: índices justificados por consulta y selectividad, con evidencia.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S1: PL/SQL aplicado"] --> B["S2: Triggers y auditoría"] --> C["S3: Excepciones"] --> D["S4: Optimización de consultas"] --> E["S5: Índices"] --> F["S6: Evaluación U1"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. De la consulta frecuente al índice justificado**

```mermaid
flowchart TB
    Q["Consulta frecuente (S4)"] --> SEL["¿Qué tan selectivo es el filtro?"]
    SEL -->|"pocas filas"| TIPO["Elegir tipo y orden de columnas"]
    SEL -->|"muchas filas"| NO["No indexar: FULL es más barato"]
    TIPO --> CREA["Crear el índice y actualizar estadísticas"]
    CREA --> PLAN["Comparar el plan antes y después"]
    PLAN --> DEC["Mantener o eliminar"]
```

Lectura del diagrama: un índice no se crea "por si acaso". Se parte de una consulta real, se mide cuántas filas devuelve su filtro, y solo si son pocas se elige un tipo y un orden de columnas. Después se comprueba en el plan que Oracle lo usa y que mejora; si no, se elimina.

### 2.2 Índices B-Tree

Un **índice B-Tree** es un árbol ordenado de valores de una o más columnas, con la dirección (`ROWID`) de cada fila. Permite encontrar un valor o un rango leyendo pocos bloques. Es el tipo por defecto y el adecuado para tablas transaccionales. En un índice **compuesto**, el orden de las columnas importa: sirve para filtros sobre la primera columna, o sobre la primera y la segunda, pero no para filtros solo sobre la segunda.

### 2.3 Índices Bitmap

Un **índice Bitmap** guarda, por cada valor distinto, un mapa de bits con una posición por fila. Es muy compacto para columnas con **pocos valores distintos** y combina bien varios filtros con `AND` y `OR`. Su costo: al modificar una fila bloquea muchas otras, por eso **no** se usa en tablas con inserciones y actualizaciones concurrentes, sino en tablas de consulta o históricas.

### 2.4 Function-Based Index

Un **índice basado en función** guarda el resultado de una expresión, como `UPPER(NOMBRE)` o `TRUNC(FECHA)`. Permite que Oracle use un índice cuando la consulta aplica **esa misma** expresión sobre la columna, algo que un índice normal no puede hacer.

### 2.5 Selectividad

La **selectividad** de un filtro es la fracción de filas que devuelve. Un filtro que devuelve el 0.1% de la tabla es muy selectivo y aprovecha un índice; uno que devuelve el 40% no, porque saltar del índice a la tabla fila por fila cuesta más que leerla completa.

### 2.6 Estrategias de indexación

**Tabla 2. Estrategias de indexación**

| Estrategia | Por qué |
|---|---|
| Indexar las claves foráneas | Evita lecturas completas en uniones y bloqueos al modificar la tabla padre |
| Partir de consultas frecuentes medidas | Un índice sin consulta que lo use solo cuesta |
| Ordenar columnas compuestas: igualdad primero, rango después | El índice se recorre como un rango continuo |
| Preferir B-Tree en tablas transaccionales | Bitmap bloquea demasiado ante escrituras concurrentes |
| Recolectar estadísticas después de crear | El optimizador necesita conocer el índice |
| Medir el efecto en el plan y eliminar lo que no se usa | Cada índice hace más lentas las escrituras |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** diseño e implementación guiada de índices para las consultas de ventas (Producto de la sesión en 1.4).

**Propósito de la actividad:** decidir cada índice con una consulta y una medición, y descartar con la misma rigurosidad los que no convienen.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una consulta, su plan sin índice, el índice y su plan con índice. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Medir la selectividad de las columnas candidatas.
- **3.3** Indexar la clave foránea del detalle.
- **3.4** Crear un índice compuesto para estado y fecha.
- **3.5** Comprobar el orden de las columnas compuestas.
- **3.6** Crear un índice basado en función.
- **3.7** Crear un índice Bitmap en una tabla de consulta.
- **3.8** Descartar índices que no convienen.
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
SET SERVEROUTPUT OFF
SELECT TABLE_NAME, NUM_ROWS FROM DBA_TABLES WHERE OWNER = 'BOM_VENTAS';
SELECT INDEX_NAME, TABLE_NAME FROM DBA_INDEXES WHERE OWNER = 'BOM_VENTAS';
```

**Producto del paso:** las dos tablas con unas 100 000 filas y solo los índices de las claves primarias (`SYS_C...`), que Oracle crea solo.

### 3.2 Medir la selectividad de las columnas candidatas

**Pregunta:** ¿qué fracción de la tabla devuelve cada filtro frecuente?

```sql
SELECT ESTADO, COUNT(*), ROUND(COUNT(*) * 100 / SUM(COUNT(*)) OVER (), 2) AS PORCENTAJE
FROM BOM_VENTAS.VENTAS GROUP BY ESTADO;

SELECT COUNT(*) AS VENTAS_DE_UN_DIA FROM BOM_VENTAS.VENTAS WHERE TRUNC(FECHA) = TRUNC(SYSDATE) - 10;

SELECT COUNT(*) AS LINEAS_DE_UNA_VENTA FROM BOM_VENTAS.DETALLE_VENTAS WHERE ID_VENTA = 500;
```

**Tabla 3. Selectividad de los filtros frecuentes**

| Filtro | Filas aproximadas | Porcentaje | ¿Candidato a índice? |
|---|---:|---:|---|
| `ESTADO = 'REGISTRADA'` | 95 000 | 95% | No |
| `ESTADO = 'ANULADA'` | 5 000 | 5% | Combinado con fecha |
| Ventas de un día | 270 | 0.3% | Sí |
| Detalle de una venta | 1 | 0.001% | Sí |

**Producto del paso:** la tabla completada con tus cifras.

### 3.3 Indexar la clave foránea del detalle

**Necesidad:** consultar el detalle de una venta, que es lo que hace `GET /api/v1/ventas/{id}` de LP2. Mide primero:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ ID, NOMBRE_PRODUCTO, SUBTOTAL
FROM BOM_VENTAS.DETALLE_VENTAS WHERE ID_VENTA = 500;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** `TABLE ACCESS FULL` sobre `DETALLE_VENTAS` y varios cientos de `Buffers` para devolver una sola fila.

Crea el índice y vuelve a medir:

```sql
CREATE INDEX BOM_VENTAS.IX_DETALLE_VENTA ON BOM_VENTAS.DETALLE_VENTAS (ID_VENTA);

SELECT /*+ GATHER_PLAN_STATISTICS */ ID, NOMBRE_PRODUCTO, SUBTOTAL
FROM BOM_VENTAS.DETALLE_VENTAS WHERE ID_VENTA = 500;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** `INDEX RANGE SCAN` sobre `IX_DETALLE_VENTA` seguido de `TABLE ACCESS BY INDEX ROWID BATCHED`, con `Buffers` de un solo dígito.

**Error frecuente:** `DISPLAY_CURSOR` muestra el plan de otra sentencia o el mensaje `cannot fetch plan`. Falta `SET SERVEROUTPUT OFF` (paso 3.1): con la salida activada, SQL*Plus ejecuta una llamada propia después de tu consulta.

### 3.4 Crear un índice compuesto para estado y fecha

**Necesidad:** las ventas anuladas del último mes, una consulta del auditor. Mide sin índice:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS
WHERE ESTADO = 'ANULADA' AND FECHA >= ADD_MONTHS(SYSDATE, -1);
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

Crea el índice con la columna de **igualdad** primero y la de **rango** después:

```sql
CREATE INDEX BOM_VENTAS.IX_VENTAS_ESTADO_FECHA ON BOM_VENTAS.VENTAS (ESTADO, FECHA);

SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS
WHERE ESTADO = 'ANULADA' AND FECHA >= ADD_MONTHS(SYSDATE, -1);
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** el plan pasa de `TABLE ACCESS FULL` a `INDEX RANGE SCAN` sobre `IX_VENTAS_ESTADO_FECHA`, y la columna `Buffers` baja de forma notoria. Anota las dos cifras.

### 3.5 Comprobar el orden de las columnas compuestas

**Pregunta:** ¿sirve el mismo índice para una consulta que filtra solo por fecha?

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*)
FROM BOM_VENTAS.VENTAS
WHERE FECHA >= TRUNC(SYSDATE) - 1;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** Oracle no recorre el índice como un rango continuo. Puede usar `INDEX SKIP SCAN` (salta entre los dos valores de `ESTADO`) o leer la tabla completa: la primera columna del índice no está en el filtro. Anota qué eligió y con cuántos `Buffers`.

### 3.6 Crear un índice basado en función

**Necesidad:** algunos reportes piden "las ventas del día" con `TRUNC(FECHA) = fecha`. La forma recomendada en S4 es el rango, pero cuando no se controla cómo se escribe la consulta (por ejemplo, una herramienta de reportes), un índice basado en función la atiende:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS WHERE TRUNC(FECHA) = TRUNC(SYSDATE) - 10;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));

CREATE INDEX BOM_VENTAS.IX_VENTAS_DIA ON BOM_VENTAS.VENTAS (TRUNC(FECHA));

BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS');
END;
/

SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*), SUM(TOTAL)
FROM BOM_VENTAS.VENTAS WHERE TRUNC(FECHA) = TRUNC(SYSDATE) - 10;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

Las estadísticas se recolectan de nuevo porque el índice crea una columna virtual oculta con el valor de `TRUNC(FECHA)`, y el optimizador necesita conocerla para estimar bien.

**Producto del paso:** el plan pasa de `TABLE ACCESS FULL` a `INDEX RANGE SCAN` sobre `IX_VENTAS_DIA`, y `E-Rows` queda cerca de `A-Rows`.

**Error frecuente:** el plan sigue en `FULL`. La expresión de la consulta debe ser **exactamente** la del índice: `TRUNC(FECHA, 'DD')` o `TO_DATE(TO_CHAR(FECHA))` no coinciden con `TRUNC(FECHA)`.

### 3.7 Crear un índice Bitmap en una tabla de consulta

**Necesidad:** una tabla histórica, solo para reportes, donde se combinan filtros de pocos valores. No se crea en `VENTAS`, que recibe escrituras concurrentes del backend.

```sql
CREATE TABLE BOM_VENTAS.VENTAS_HISTORICO AS
SELECT ID, FECHA, ESTADO, TOTAL,
       CASE WHEN TOTAL >= 1000 THEN 'ALTO' WHEN TOTAL >= 300 THEN 'MEDIO' ELSE 'BAJO' END AS RANGO_MONTO
FROM BOM_VENTAS.VENTAS;

CREATE BITMAP INDEX BOM_VENTAS.BX_HIST_ESTADO ON BOM_VENTAS.VENTAS_HISTORICO (ESTADO);
CREATE BITMAP INDEX BOM_VENTAS.BX_HIST_RANGO ON BOM_VENTAS.VENTAS_HISTORICO (RANGO_MONTO);

BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS_HISTORICO');
END;
/

SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*)
FROM BOM_VENTAS.VENTAS_HISTORICO
WHERE ESTADO = 'ANULADA' AND RANGO_MONTO = 'ALTO';
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Producto del paso:** un plan con `BITMAP AND` entre los dos índices y `BITMAP CONVERSION COUNT`: Oracle cuenta combinando los mapas de bits, sin leer la tabla.

### 3.8 Descartar índices que no convienen

**Pregunta:** ¿qué índices **no** se crean y por qué?

**Tabla 4. Decisiones de indexación**

| Índice | Decisión | Evidencia |
|---|---|---|
| `IX_DETALLE_VENTA (ID_VENTA)` | Crear | Clave foránea; `Buffers` de cientos a un dígito |
| `IX_VENTAS_ESTADO_FECHA (ESTADO, FECHA)` | Crear | Consulta del auditor; `FULL` → `RANGE SCAN` |
| `IX_VENTAS_DIA (TRUNC(FECHA))` | Crear solo si hay reportes que no se pueden reescribir | La versión con rango no lo necesita |
| Bitmap en `VENTAS_HISTORICO` | Crear | Tabla de solo lectura con filtros de pocos valores |
| B-Tree solo en `ESTADO` | Descartar | `REGISTRADA` es el 95%: Oracle no lo usaría |
| Bitmap en `VENTAS.ESTADO` | Descartar | `VENTAS` recibe escrituras concurrentes del backend |
| Índice en `TOTAL` | Descartar | Ninguna consulta frecuente filtra por monto exacto |

Revisa el espacio que ocupan los índices:

```sql
SELECT SEGMENT_NAME, ROUND(BYTES / 1024 / 1024, 2) AS MB
FROM DBA_SEGMENTS WHERE OWNER = 'BOM_VENTAS' ORDER BY BYTES DESC;
```

**Producto del paso:** la tabla de decisiones con tus evidencias y el tamaño de cada índice.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Inserta 10 000 ventas con y sin los índices, y compara el tiempo con `SET TIMING ON`.
2. Crea un índice sobre `UPPER(NOMBRE)` en `BOM_CATALOGO.CATEGORIAS` y explica por qué en una tabla tan pequeña Oracle puede no usarlo.
3. Usa `ALTER INDEX ... MONITORING USAGE` y consulta `DBA_OBJECT_USAGE` para saber si un índice se usó.

### 3.9 Conectar con ADS y LP2

**Tabla 5. Matriz de integración BD2, ADS y LP2**

| Índice BD2 | Decisión ADS | Endpoint LP2 que lo aprovecha |
|---|---|---|
| `IX_DETALLE_VENTA` | Rendimiento de la operación principal | `GET /api/v1/ventas/{id}` (S4) |
| `IX_VENTAS_ESTADO_FECHA` | Rendimiento de las consultas del auditor (atributo 3 de S1) | `GET /api/v1/ventas/buscar?estado=ANULADA&desde=...` (S5) |
| Ninguno sobre `TOTAL` | Evitar costo sin beneficio | El orden por total se resuelve sobre las filas ya filtradas |

**Producto del paso:** la matriz con tus índices.

### 3.10 Documentar y subir el avance

Agrega en `bd2/` el script `10_indices.sql` con los índices que decidiste crear, y en el `README.md` la Tabla 4 con la evidencia de cada decisión.

```powershell
git add .
git commit -m "S5: indices justificados con planes de ejecucion"
git tag s05
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s05`.

**Evidencia de aprendizaje:** índices B-Tree, compuesto, basado en función y Bitmap, cada uno con su plan antes y después, y la tabla de decisiones con los índices descartados.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diseña los índices de **tu proyecto** a partir de sus consultas frecuentes.

1. Mide la selectividad de los filtros de tus tres consultas frecuentes de S4.
2. Indexa las claves foráneas de tus tablas de detalle.
3. Crea un índice compuesto justificado por el orden de sus columnas.
4. Crea un índice basado en función o un Bitmap, solo donde corresponda, y explica por qué.
5. Arma la tabla de decisiones con al menos dos índices descartados y su razón.

### 4.2 Propósito

Demostrar que puedes justificar cada índice de tu base con una consulta y una medición, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S05_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de los planes antes y después, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un índice que creaste y Oracle no usó, y por qué.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué un índice puede no mejorar una consulta? ¿Qué cuesta mantener un índice que nadie usa?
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
- Cada índice creado tiene una consulta frecuente y su plan antes y después.
- La selectividad de cada filtro está medida.
- El orden de las columnas compuestas está justificado.
- Hay al menos dos índices descartados con su razón.
- Los scripts se ejecutan en orden sobre una base limpia.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Por qué `ESTADO` va primero en `IX_VENTAS_ESTADO_FECHA`?
2. ¿Por qué no se crea un Bitmap en `VENTAS`?
3. ¿Cuándo un índice basado en función es la mejor opción y cuándo es mejor reescribir la consulta?
4. ¿Qué evidencia muestra que un índice mejora una consulta?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Selectividad y consultas frecuentes* | 25 | Selectividad medida para cada filtro, ligada a consultas frecuentes. | Selectividad medida con relación parcial a consultas. | Índices sin medición previa. | Sin análisis. | |
| 2. Tipos de índice pertinentes* | 25 | B-Tree, compuesto y un tipo especial elegidos con justificación. | Tipos correctos con justificación parcial. | Tipo inadecuado para el caso. | Sin índices. | |
| 3. Evidencia antes y después* | 25 | Plan y `Buffers` antes y después para cada índice. | Evidencia para la mayoría de los índices. | Evidencia solo del después. | Sin evidencia. | |
| 4. Decisiones y scripts reproducibles* | 25 | Tabla con índices descartados, scripts en orden y matriz con ADS y LP2. | Decisiones sin descartes o documentación parcial. | Scripts sin decisiones documentadas. | No se puede reproducir. | |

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

**Resumen breve:** creaste solo los índices que una consulta real justifica, elegiste su tipo y el orden de sus columnas según la selectividad, y comprobaste su efecto en el plan; también registraste los que no convenían.

**Dinámica participativa:** en una ronda, cada estudiante presenta un índice que descartó y explica por qué.

**Metacognición:** ¿qué índice estabas seguro de que ayudaría y el plan te contradijo?

**Proyección:** en S6 presentarás y sustentarás el motor transaccional Oracle optimizado de la Unidad I.

## Bibliografía

- Lewis, J. (2006). *Cost-based Oracle fundamentals*. Apress.
- Oracle. (s. f.). *Oracle Database concepts: Indexes and index-organized tables*. https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/indexes-and-index-organized-tables.html
- Oracle. (s. f.). *Oracle Database SQL tuning guide: Optimizer access paths*. https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/
