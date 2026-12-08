# S11 - Particionamiento y escalabilidad

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Una tabla de ventas crece todos los días y nunca deja de crecer. Con los años, las consultas del mes actual tienen que convivir con millones de filas antiguas, y borrar los datos viejos se vuelve una operación que bloquea la base durante horas. Dividir la tabla en partes que la base puede ignorar, agregar o eliminar por separado cambia por completo ese panorama. En esta sesión diseñas el particionamiento de las tablas de alto volumen y mides su efecto.

### 1.2 Índice

1. Range, Hash y List Partitioning.
2. Composite Partition.
3. Estrategias para grandes volúmenes.
4. Impacto en el rendimiento.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Diseñar y evaluar** una estrategia de particionamiento para tablas de alto volumen, comprobando su impacto en el rendimiento y en la administración de los datos.

### 1.4 Producto de sesión

Tabla `VENTAS_PARTICIONADA` por rango mensual con intervalo automático, poda de particiones verificada en el plan, poda rota por una función y su corrección, variantes Hash, List y Composite, comparación medida entre `DROP PARTITION` y `DELETE`, y la estrategia documentada para `VENTAS`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los datos de S4 y S10 y el tablespace de S9. Leer el caso de 1.6. | Guías de S4, S9 y S10, y esta guía. |
| Clase presencial | El particionamiento se construye por incrementos: el docente crea en vivo cada variante y mide su plan, y cada estudiante lo replica en su contenedor. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la poda de particiones en el plan y de la medición de `DROP PARTITION`. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la limpieza anual que detuvo la tienda

Cada enero, una empresa borraba las ventas de hace cinco años con un `DELETE`. Con los años, el borrado pasó de minutos a varias horas: generaba enormes cantidades de redo y undo, bloqueaba la tabla y las ventas del día se encolaban. Además, el reporte del mes actual leía la tabla completa, incluidas las filas de cinco años atrás que nunca le interesaban.

**Activación de conocimientos previos**

En S9 viste que cada cambio genera redo y undo: ¿qué crees que genera un `DELETE` de millones de filas?

**Comprensión**

¿Qué tendría que ofrecer la base para eliminar un año completo sin borrar fila por fila y para que el reporte del mes ignore los años viejos?

### 1.7 Ubicación en el curso

- Unidad: U2 - Administración, almacenamiento, seguridad y optimización.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial administrada, optimizada y asegurada.
- Avance del producto en esta sesión: estrategia de particionamiento para las tablas de alto volumen.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: Arquitectura e instancia"] --> B["S8: Usuarios, roles y privilegios"] --> C["S9: Almacenamiento y auditoría"] --> D["S10: Rendimiento"] --> E["S11: Particionamiento"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C,D done;
    class E today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Una tabla lógica, muchas particiones físicas**

```mermaid
flowchart TB
    Q["SELECT ... WHERE FECHA en abril"] --> T["VENTAS_PARTICIONADA (una tabla para la aplicación)"]
    T --> P1["Partición enero"]
    T --> P2["Partición febrero"]
    T --> P3["Partición marzo"]
    T --> P4["Partición abril: la única que se lee"]
    T -.-> PN["Partición mayo: se crea sola al llegar la primera venta"]
    D["DROP PARTITION de enero"] -.-> P1
```

Lectura del diagrama: para la aplicación sigue habiendo una sola tabla. Por dentro, cada mes es un segmento independiente: la consulta de abril lee solo abril (poda), el mes nuevo se crea automáticamente y el mes viejo se elimina de una vez, sin borrar fila por fila.

### 2.2 Range, Hash y List Partitioning

El **particionamiento** divide una tabla en **particiones** según el valor de una **clave de partición**, cada una guardada como un segmento propio.

**Tabla 2. Estrategias básicas de particionamiento**

| Estrategia | Reparte por | Conviene cuando | Ejemplo |
|---|---|---|---|
| Range | Rangos de valores, en orden | Los datos se consultan y se archivan por periodos | Ventas por mes |
| Interval | Range con particiones creadas automáticamente | El rango crece sin fin | Un mes nuevo sin intervención |
| Hash | Una función hash del valor | Se busca repartir la carga de forma pareja, sin orden | Ventas por `ID` en 4 partes |
| List | Una lista explícita de valores | Hay pocos valores con significado de negocio | Ventas por estado |

### 2.3 Composite Partition

El **particionamiento compuesto** combina dos estrategias: primero divide por una (por ejemplo, Range por mes) y cada partición se subdivide por otra (por ejemplo, Hash por `ID`). Permite podar por fecha y además repartir cada mes en partes parejas.

### 2.4 Estrategias para grandes volúmenes

**Tabla 3. Decisiones de una estrategia de particionamiento**

| Decisión | Pregunta | Para ventas |
|---|---|---|
| Clave de partición | ¿Por qué columna filtran las consultas frecuentes y por cuál se archiva? | `FECHA` |
| Granularidad | ¿Cuántas filas por partición? | Mensual |
| Índices | ¿Locales (uno por partición) o globales? | Locales cuando incluyen la clave |
| Ciclo de vida | ¿Qué se hace con las particiones viejas? | Eliminar o mover a almacenamiento barato |

### 2.5 Impacto en el rendimiento

La **poda de particiones** (*partition pruning*) hace que el optimizador descarte, antes de ejecutar, las particiones que no pueden tener filas de la consulta. En el plan se ve en las columnas `Pstart` y `Pstop`: si son iguales, se leyó una sola partición. La poda **se rompe** si la consulta aplica una función sobre la clave, como en S4. Eliminar una partición (`DROP PARTITION`) es un cambio en el diccionario, casi instantáneo, en lugar de borrar fila por fila.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** diseño y evaluación guiados del particionamiento de las ventas (Producto de la sesión en 1.4).

**Propósito de la actividad:** decidir con mediciones cómo crecerá la tabla de ventas durante años sin degradar el sistema.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una estructura, un plan y una medición. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear la tabla particionada por rango mensual.
- **3.3** Verificar la poda de particiones.
- **3.4** Romper la poda con una función y corregirla.
- **3.5** Comprobar la creación automática de particiones.
- **3.6** Crear las variantes Hash y List.
- **3.7** Crear la variante Composite.
- **3.8** Medir `DROP PARTITION` frente a `DELETE`.
- **3.9** Definir la estrategia para `VENTAS`.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 220
SET PAGESIZE 100
SET SERVEROUTPUT OFF
SELECT COUNT(*), MIN(FECHA), MAX(FECHA) FROM BOM_VENTAS.VENTAS;
```

**Producto del paso:** unas 130 000 ventas (S4 y S10) repartidas en el último año.

### 3.2 Crear la tabla particionada por rango mensual

**Necesidad:** una copia de las ventas dividida por mes, con particiones nuevas creadas automáticamente.

```sql
CREATE TABLE BOM_VENTAS.VENTAS_PARTICIONADA
TABLESPACE TS_BOMERP
PARTITION BY RANGE (FECHA) INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
(PARTITION P_INICIAL VALUES LESS THAN (TIMESTAMP '2020-01-01 00:00:00'))
AS SELECT ID, FECHA, ESTADO, TOTAL FROM BOM_VENTAS.VENTAS;

EXEC DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS_PARTICIONADA');

SELECT PARTITION_NAME, HIGH_VALUE, NUM_ROWS
FROM DBA_TAB_PARTITIONS
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS_PARTICIONADA'
ORDER BY PARTITION_POSITION;
```

`P_INICIAL` es la única partición declarada; todas las demás las crea Oracle, una por mes, al insertar.

**Producto del paso:** unas trece particiones con nombres del sistema (`SYS_P...`), cada una con las ventas de un mes, y `P_INICIAL` vacía.

**Error frecuente:** `ORA-14400: inserted partition key does not map to any partition`. Se creó un Range sin `INTERVAL` y llegó una fecha mayor que la última partición. Con `INTERVAL`, Oracle crea la partición que falta.

### 3.3 Verificar la poda de particiones

**Necesidad:** comprobar que la consulta del mes actual lee solo ese mes.

```sql
EXPLAIN PLAN FOR
SELECT COUNT(*), SUM(TOTAL) FROM BOM_VENTAS.VENTAS_PARTICIONADA
WHERE FECHA >= TRUNC(SYSDATE, 'MM') AND FECHA < ADD_MONTHS(TRUNC(SYSDATE, 'MM'), 1);

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(FORMAT => 'BASIC +PARTITION +COST'));
```

**Producto del paso:** la operación `PARTITION RANGE SINGLE` (o `ITERATOR` sobre una sola) con `Pstart` y `Pstop` iguales, a veces marcados como `KEY` cuando el valor se calcula al ejecutar. Compara el costo con el mismo filtro sobre `VENTAS` (sin particionar).

**Error frecuente:** confundir `PARTITION RANGE SINGLE` con "la tabla tiene una sola partición". `SINGLE` describe lo que **esta consulta** leyó.

### 3.4 Romper la poda con una función y corregirla

**Pregunta:** ¿qué pasa con la poda si la consulta envuelve la clave de partición en una función?

```sql
EXPLAIN PLAN FOR
SELECT COUNT(*), SUM(TOTAL) FROM BOM_VENTAS.VENTAS_PARTICIONADA
WHERE TO_CHAR(FECHA, 'YYYY-MM') = TO_CHAR(SYSDATE, 'YYYY-MM');

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY(FORMAT => 'BASIC +PARTITION +COST'));
```

**Producto del paso:** `PARTITION RANGE ALL`, con `Pstart = 1` y `Pstop` igual a la última partición: lee todos los meses. La misma pregunta de negocio, escrita como rango (3.3), poda; escrita con función, no. Es la regla de S4 aplicada a particiones.

### 3.5 Comprobar la creación automática de particiones

```sql
INSERT INTO BOM_VENTAS.VENTAS_PARTICIONADA (ID, FECHA, ESTADO, TOTAL)
VALUES (999999, ADD_MONTHS(SYSTIMESTAMP, 3), 'REGISTRADA', 100);
COMMIT;

SELECT PARTITION_NAME, HIGH_VALUE FROM DBA_TAB_PARTITIONS
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS_PARTICIONADA'
ORDER BY PARTITION_POSITION DESC FETCH FIRST 2 ROWS ONLY;
```

**Producto del paso:** una partición nueva para el mes de dentro de tres meses, creada por Oracle al insertar. Nadie tuvo que preverla.

### 3.6 Crear las variantes Hash y List

**Hash por `ID`**, para repartir la carga en partes parejas:

```sql
CREATE TABLE BOM_VENTAS.VENTAS_HASH
TABLESPACE TS_BOMERP
PARTITION BY HASH (ID) PARTITIONS 4
AS SELECT ID, FECHA, ESTADO, TOTAL FROM BOM_VENTAS.VENTAS;
```

**List por `ESTADO`**, para separar las anuladas:

```sql
CREATE TABLE BOM_VENTAS.VENTAS_LIST
TABLESPACE TS_BOMERP
PARTITION BY LIST (ESTADO) (
    PARTITION P_REGISTRADA VALUES ('REGISTRADA'),
    PARTITION P_ANULADA VALUES ('ANULADA')
)
AS SELECT ID, FECHA, ESTADO, TOTAL FROM BOM_VENTAS.VENTAS;

EXEC DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS_HASH');
EXEC DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS_LIST');

SELECT TABLE_NAME, PARTITION_NAME, NUM_ROWS FROM DBA_TAB_PARTITIONS
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME IN ('VENTAS_HASH', 'VENTAS_LIST')
ORDER BY TABLE_NAME, PARTITION_POSITION;
```

**Producto del paso:** cuatro particiones Hash con cantidades casi iguales y dos particiones List: unas 125 000 registradas y unas 5 000 anuladas.

**Error frecuente:** `ORA-14400` al insertar en `VENTAS_LIST` una venta con un estado nuevo. List solo acepta los valores declarados; si el negocio agrega estados, hace falta una partición `DEFAULT`.

### 3.7 Crear la variante Composite

```sql
CREATE TABLE BOM_VENTAS.VENTAS_COMPUESTA
TABLESPACE TS_BOMERP
PARTITION BY RANGE (FECHA) INTERVAL (NUMTOYMINTERVAL(1, 'MONTH'))
SUBPARTITION BY HASH (ID) SUBPARTITIONS 4
(PARTITION P_INICIAL VALUES LESS THAN (TIMESTAMP '2020-01-01 00:00:00'))
AS SELECT ID, FECHA, ESTADO, TOTAL FROM BOM_VENTAS.VENTAS;

SELECT COUNT(DISTINCT PARTITION_NAME) AS PARTICIONES, COUNT(*) AS SUBPARTICIONES
FROM DBA_TAB_SUBPARTITIONS
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS_COMPUESTA';
```

**Producto del paso:** cada partición mensual dividida en cuatro subparticiones Hash.

### 3.8 Medir `DROP PARTITION` frente a `DELETE`

**Necesidad:** comparar las dos formas de eliminar las ventas del mes más antiguo.

```sql
SET TIMING ON

SELECT COUNT(*) FROM BOM_VENTAS.VENTAS_PARTICIONADA
WHERE FECHA < ADD_MONTHS(TRUNC(SYSDATE, 'MM'), -11);

DELETE FROM BOM_VENTAS.VENTAS_HASH
WHERE FECHA < ADD_MONTHS(TRUNC(SYSDATE, 'MM'), -11);
COMMIT;

ALTER TABLE BOM_VENTAS.VENTAS_PARTICIONADA
DROP PARTITION FOR (ADD_MONTHS(TRUNC(SYSDATE, 'MM'), -12));

SET TIMING OFF
```

`DROP PARTITION FOR (...)` identifica la partición por un valor que contiene, sin conocer su nombre del sistema.

**Tabla 4. Medición de la eliminación**

| Método | Filas eliminadas | Tiempo (`Elapsed`) | Genera redo y undo por fila |
|---|---:|---|---|
| `DELETE` en `VENTAS_HASH` | Anota | Anota | Sí |
| `DROP PARTITION` en `VENTAS_PARTICIONADA` | Las del mes | Anota | No |

**Producto del paso:** la tabla con tus tiempos reales. El `DROP PARTITION` tarda una fracción del `DELETE` porque no recorre filas: es la respuesta al caso de 1.6.

**Error frecuente:** después del `DROP PARTITION`, un índice global queda `UNUSABLE`. Usa `ALTER TABLE ... DROP PARTITION ... UPDATE GLOBAL INDEXES` o prefiere índices locales en tablas particionadas.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Crea un índice local sobre `ESTADO` en `VENTAS_PARTICIONADA` y verifica en `DBA_IND_PARTITIONS` que tiene una partición por mes.
2. Agrega a `VENTAS_LIST` una partición `DEFAULT` e inserta una venta con un estado nuevo.
3. Mueve la partición más antigua a otro tablespace con `ALTER TABLE ... MOVE PARTITION`.

### 3.9 Definir la estrategia para `VENTAS`

**Tabla 5. Estrategia de particionamiento para BomERP**

| Tabla | Estrategia | Clave | Índices | Ciclo de vida |
|---|---|---|---|---|
| `VENTAS` | Range con intervalo mensual | `FECHA` | Locales; la clave primaria como global | Conservar cinco años en línea; archivar y eliminar por partición |
| `DETALLE_VENTAS` | Por referencia a `VENTAS` (*reference partitioning*) | La clave foránea `ID_VENTA` | Locales | Se elimina junto con la partición de su venta |
| `PRODUCTOS`, `CATEGORIAS` | Sin particionar | — | — | Pocas filas; no lo justifican |

La tabla real `VENTAS` no se convierte hoy: pasar una tabla con datos a particionada se planifica en una ventana de mantenimiento, con `DBMS_REDEFINITION` o `ALTER TABLE ... MODIFY PARTITION BY`, y se verifica con el backend detenido.

**Tabla 6. Matriz de integración BD2, ADS y LP2**

| Decisión BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| Particionar ventas por mes | Escalabilidad (ADS S4) | Ninguno en el código: JPA sigue viendo una tabla |
| La poda exige filtrar por rango de fecha | Rendimiento | `GET /api/v1/ventas/buscar` ya filtra con `fecha >= desde AND fecha < hasta` (S5) |
| Eliminar por partición | Operación sin interrupciones | La limpieza no bloquea el registro de ventas |

**Producto del paso:** la estrategia y la matriz para tu proyecto.

### 3.10 Documentar y subir el avance

Agrega en `bd2/` el script `14_particionamiento.sql` con las tablas, los planes y las mediciones, y en el `README.md` la Tabla 5.

```powershell
git add .
git commit -m "S11: particionamiento de ventas con poda y DROP PARTITION medidos"
git tag s11
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s11`.

**Evidencia de aprendizaje:** tabla particionada por mes con intervalo, poda verificada y rota por una función, variantes Hash, List y Composite, eliminación medida y la estrategia para las tablas reales.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diseña el particionamiento de la tabla de mayor crecimiento de **tu proyecto**.

1. Elige la tabla y la clave de partición a partir de las consultas frecuentes y del ciclo de vida de los datos.
2. Crea una copia particionada con la estrategia elegida y carga un volumen representativo.
3. Verifica la poda en el plan de una consulta frecuente y muestra cómo una función la rompe.
4. Crea al menos otra variante y compárala con la elegida.
5. Mide la eliminación de un periodo completo y documenta la estrategia para la tabla real.

### 4.2 Propósito

Demostrar que puedes preparar tu base para crecer durante años, con decisiones medidas, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S11_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las estructuras, los planes y las mediciones, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué la clave de partición debe coincidir con los filtros frecuentes? ¿Qué gana la operación diaria con DROP PARTITION?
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
- La clave y la estrategia de partición se justifican con las consultas y el ciclo de vida del proyecto.
- La poda se verifica con `Pstart` y `Pstop`, y se muestra cómo una función la rompe.
- Hay al menos dos variantes comparadas.
- La eliminación de un periodo está medida frente a un `DELETE`.
- La estrategia para la tabla real está documentada.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué significan `Pstart` y `Pstop` iguales en el plan?
2. ¿Por qué `TO_CHAR(FECHA, ...)` rompe la poda?
3. ¿Qué ventaja tiene el intervalo frente a un Range con particiones fijas?
4. ¿Por qué `DROP PARTITION` es más rápido que `DELETE`?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Estrategia y clave de partición* | 25 | Clave y estrategia justificadas por consultas y ciclo de vida, con variantes comparadas. | Estrategia correcta con justificación parcial. | Estrategia sin justificación. | Sin particionamiento. | |
| 2. Poda de particiones verificada* | 25 | Poda verificada, rota por una función y corregida. | Poda verificada sin mostrar la ruptura. | Plan sin interpretar. | Sin plan. | |
| 3. Administración de particiones* | 25 | Creación automática comprobada y eliminación medida frente a `DELETE`. | Eliminación sin medición. | Solo creación. | Sin administración. | |
| 4. Estrategia para la tabla real e integración* | 25 | Estrategia completa con índices y ciclo de vida, y matriz con ADS y LP2. | Estrategia sin índices o sin matriz. | Estrategia parcial. | Sin estrategia. | |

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

**Resumen breve:** dividiste las ventas por mes, comprobaste que la consulta del mes lee solo lo necesario, que una función puede arruinarlo y que eliminar un mes completo es casi instantáneo.

**Dinámica participativa:** cada estudiante muestra su comparación entre `DELETE` y `DROP PARTITION` y lee los tiempos.

**Metacognición:** ¿qué tabla de tu proyecto crecerá más y en cuánto tiempo necesitaría particionarse?

**Proyección:** en S12 presentarás y sustentarás la base de datos administrada, optimizada y asegurada de la Unidad II.

## Bibliografía

- Oracle. (s. f.). *Oracle Database VLDB and partitioning guide*. https://docs.oracle.com/en/database/oracle/oracle-database/23/vldbg/
- Oracle. (s. f.). *Oracle Database SQL language reference: CREATE TABLE partitioning clauses*. https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/
