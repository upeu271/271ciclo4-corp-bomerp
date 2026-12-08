# S10 - Optimización del rendimiento

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

En U1 mejoraste consultas una por una, cuando ya sabías cuál era lenta. En producción la pregunta es otra: de todo lo que corrió en la última hora, ¿qué consumió más tiempo y por qué? Para responderla hace falta mirar la carga de trabajo completa, encontrar las sentencias que más pesan y recién entonces analizar su plan. En esta sesión diagnosticas el rendimiento de la base con evidencia histórica y aplicas una mejora medida.

### 1.2 Índice

1. Explain Plan y Cost Based Optimizer.
2. `DBMS_STATS`.
3. Automatic Workload Repository (AWR).
4. Índices en el análisis de rendimiento.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Analizar** el rendimiento de la base sobre una carga de trabajo real con planes, estadísticas, AWR e índices, y **justificar** una mejora con mediciones antes y después.

### 1.4 Producto de sesión

Carga de trabajo representativa entre dos snapshots de AWR, informe AWR con las sentencias más costosas, diagnóstico equivalente con vistas `V$`, plan real de la peor consulta, estadísticas obsoletas detectadas y actualizadas, e índice `IX_VENTAS_FECHA` justificado con `Buffers` antes y después.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los datos de S4, los índices de S5 y el almacenamiento de S9. Leer el caso de 1.6. | Guías de S4, S5 y S9, y esta guía. |
| Clase presencial | El diagnóstico se hace por incrementos: el docente ejecuta en vivo cada medición y cada estudiante la replica en su contenedor. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de las sentencias más costosas de la carga y de la mejora con su medición. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: optimizar la consulta equivocada

Los usuarios se quejaban de que el sistema estaba lento por las tardes. El equipo pasó una semana optimizando el reporte mensual, la consulta más compleja que tenían. No mejoró nada: el reporte se ejecutaba dos veces al mes. Lo que pesaba era una consulta simple de búsqueda de ventas que corría miles de veces por hora sin el índice adecuado.

**Activación de conocimientos previos**

En S4 leíste el plan de una consulta que ya sabías que era frecuente: ¿cómo sabías que era frecuente?

**Comprensión**

¿Qué información le faltaba al equipo para elegir la consulta correcta antes de optimizar?

### 1.7 Ubicación en el curso

- Unidad: U2 - Administración, almacenamiento, seguridad y optimización.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial administrada, optimizada y asegurada.
- Avance del producto en esta sesión: diagnóstico de la carga de trabajo y mejora medida.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: Arquitectura e instancia"] --> B["S8: Usuarios, roles y privilegios"] --> C["S9: Almacenamiento y auditoría"] --> D["S10: Rendimiento"] --> E["S11: Particionamiento"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B,C done;
    class D today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Del síntoma a la mejora medida**

```mermaid
flowchart TB
    S1["Snapshot inicial de AWR"] --> W["Carga de trabajo"]
    W --> S2["Snapshot final de AWR"]
    S2 --> R["Informe AWR: ¿qué consumió más?"]
    W --> V["Vistas V$: lo mismo, en memoria"]
    R --> TOP["Sentencia más costosa"]
    V --> TOP
    TOP --> PLAN["Plan real y estadísticas"]
    PLAN --> M["Mejora: índice, estadísticas o reescritura"]
    M --> MED["Medición antes y después"]
```

Lectura del diagrama: el diagnóstico empieza por la carga completa, no por una consulta elegida a ojo. AWR compara dos instantes y dice qué sentencias consumieron más; las vistas `V$` dan la misma respuesta para lo que todavía está en memoria. Solo entonces se analiza el plan de la culpable y se mide si la mejora sirvió.

### 2.2 Explain Plan y Cost Based Optimizer

`EXPLAIN PLAN` muestra el plan **estimado** antes de ejecutar; `DBMS_XPLAN.DISPLAY_CURSOR` muestra el plan **real** de una sentencia ya ejecutada, identificada por su `SQL_ID`. El optimizador (S4) elige el plan de menor costo con las estadísticas que tiene: si están desactualizadas, el plan puede ser malo aunque la consulta y los índices sean buenos.

### 2.3 `DBMS_STATS`

Oracle recolecta estadísticas automáticamente en una ventana nocturna, pero una carga masiva o un movimiento de tabla (S9) puede dejarlas **obsoletas** antes de esa ventana. `DBA_TAB_STATISTICS.STALE_STATS = 'YES'` indica que cambió más del 10% de las filas desde la última recolección.

### 2.4 Automatic Workload Repository (AWR)

**AWR** toma **snapshots** periódicos (por defecto, cada hora) de las estadísticas de rendimiento de toda la instancia y los conserva como historial. Un **informe AWR** compara dos snapshots: sentencias con más tiempo, más lecturas y más ejecuciones, y los eventos de espera más frecuentes.

**Tabla 2. Plan de una consulta frente a AWR**

| | Plan de ejecución | AWR |
|---|---|---|
| Alcance | Una sentencia | Toda la carga entre dos instantes |
| Pregunta | ¿Cómo se ejecuta esta consulta? | ¿Qué consumió más en este periodo? |
| Historial | No | Sí, según la retención configurada |
| Licencia | Incluido | En producción requiere Oracle Diagnostics Pack |

En el contenedor de laboratorio, AWR se usa con fines de aprendizaje. En una base productiva sin esa licencia, las vistas `V$SQL` y `V$SESSION` responden la pregunta para lo que sigue en memoria.

### 2.5 Índices en el análisis de rendimiento

Un índice solo se justifica si una sentencia **costosa y frecuente** lo usa y la medición mejora. Los indicadores para comparar son `Buffers` (bloques leídos), `A-Rows` y el tiempo, no el costo del optimizador, que es una estimación.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** diagnóstico guiado del rendimiento de BomERP sobre una carga de trabajo (Producto de la sesión en 1.4).

**Propósito de la actividad:** aprender a elegir qué optimizar a partir de la evidencia de toda la carga, y a demostrar la mejora.

**Orientaciones metodológicas:** se diagnostica por incrementos: medir, leer, decidir y volver a medir. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Los pasos de AWR se ejecutan como `SYSDBA` dentro del contenedor.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Detectar estadísticas obsoletas.
- **3.3** Tomar el snapshot inicial.
- **3.4** Generar una carga de trabajo.
- **3.5** Tomar el snapshot final y generar el informe AWR.
- **3.6** Leer el informe.
- **3.7** Confirmar con las vistas `V$`.
- **3.8** Analizar el plan real de la sentencia más costosa.
- **3.9** Aplicar y medir la mejora.
- **3.10** Documentar y conectar con ADS y LP2.

### 3.1 Verificar el punto de partida

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 220
SET PAGESIZE 100
SELECT TABLE_NAME, NUM_ROWS, LAST_ANALYZED FROM DBA_TABLES WHERE OWNER = 'BOM_VENTAS';
SELECT INDEX_NAME, STATUS FROM DBA_INDEXES WHERE TABLE_OWNER = 'BOM_VENTAS';
```

**Producto del paso:** las tablas con sus estadísticas de S4 y todos los índices en `VALID` (S9).

### 3.2 Detectar estadísticas obsoletas

**Necesidad:** saber si el optimizador trabaja con datos viejos. Inserta un volumen nuevo, como el que llega en una temporada alta:

```sql
INSERT INTO BOM_VENTAS.VENTAS (FECHA, ESTADO, TOTAL)
SELECT SYSTIMESTAMP - NUMTODSINTERVAL(DBMS_RANDOM.VALUE(0, 30), 'DAY'), 'REGISTRADA', ROUND(DBMS_RANDOM.VALUE(10, 2000), 2)
FROM DUAL CONNECT BY LEVEL <= 30000;
COMMIT;

EXEC DBMS_STATS.FLUSH_DATABASE_MONITORING_INFO;

SELECT TABLE_NAME, NUM_ROWS, STALE_STATS FROM DBA_TAB_STATISTICS WHERE OWNER = 'BOM_VENTAS';
```

**Producto del paso:** `VENTAS` con `STALE_STATS = YES`: tiene 30 000 filas más que las que el optimizador conoce.

### 3.3 Tomar el snapshot inicial

En otra terminal, como `SYSDBA` en el contenedor:

```powershell
docker exec -it bomerp-oracle-dev bash
```

```bash
sqlplus / as sysdba
```

```sql
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
SELECT SNAP_ID, BEGIN_INTERVAL_TIME FROM DBA_HIST_SNAPSHOT ORDER BY SNAP_ID DESC FETCH FIRST 2 ROWS ONLY;
```

**Producto del paso:** el `SNAP_ID` inicial anotado.

**Error frecuente:** `ORA-20023: Missing database id or instance number` o un error sobre `CONTROL_MANAGEMENT_PACK_ACCESS`. El paquete de diagnóstico está desactivado en tu instancia; documenta el mensaje y continúa con el diagnóstico por vistas `V$` de 3.7.

### 3.4 Generar una carga de trabajo

**Necesidad:** una carga parecida a la del negocio: muchas búsquedas de ventas recientes y algunos reportes. En la terminal de `system`:

```sql
DECLARE
    v_total NUMBER;
BEGIN
    FOR i IN 1 .. 300 LOOP
        SELECT COUNT(*) INTO v_total FROM BOM_VENTAS.VENTAS
        WHERE FECHA >= TRUNC(SYSDATE) - MOD(i, 7) AND FECHA < TRUNC(SYSDATE) - MOD(i, 7) + 1;
    END LOOP;
    FOR i IN 1 .. 20 LOOP
        SELECT SUM(d.SUBTOTAL) INTO v_total
        FROM BOM_VENTAS.VENTAS v JOIN BOM_VENTAS.DETALLE_VENTAS d ON d.ID_VENTA = v.ID
        WHERE v.ESTADO = 'REGISTRADA' AND v.FECHA >= ADD_MONTHS(SYSDATE, -1);
    END LOOP;
END;
/
```

La primera consulta busca las ventas de un día, como `GET /api/v1/ventas/buscar?desde=...&hasta=...` de LP2, y se repite 300 veces; el reporte mensual, solo 20.

Si llevas LP2, puedes generar la carga desde el backend con un token de `admin1` (S10):

```powershell
1..100 | ForEach-Object { Invoke-RestMethod -Uri "http://localhost:8080/api/v1/ventas/buscar?desde=2027-04-01&hasta=2027-04-01" -Headers @{ Authorization = "Bearer $admin" } | Out-Null }
```

**Producto del paso:** el bloque terminado sin errores.

### 3.5 Tomar el snapshot final y generar el informe AWR

En la terminal `SYSDBA`:

```sql
EXEC DBMS_WORKLOAD_REPOSITORY.CREATE_SNAPSHOT;
SELECT SNAP_ID FROM DBA_HIST_SNAPSHOT ORDER BY SNAP_ID DESC FETCH FIRST 2 ROWS ONLY;

SET LINESIZE 200
SET PAGESIZE 0
SET LONG 1000000
SET TRIMSPOOL ON
SPOOL /opt/oracle/oradata/awr_s10.txt
SELECT OUTPUT FROM TABLE(DBMS_WORKLOAD_REPOSITORY.AWR_REPORT_TEXT(
    (SELECT DBID FROM V$DATABASE), 1, &snap_inicial, &snap_final));
SPOOL OFF
```

Cuando SQL*Plus lo pida, escribe los dos `SNAP_ID`. Copia el informe a tu equipo:

```powershell
docker cp bomerp-oracle-dev:/opt/oracle/oradata/awr_s10.txt .\awr_s10.txt
```

**Producto del paso:** el archivo `awr_s10.txt` con el informe del periodo.

### 3.6 Leer el informe

Abre `awr_s10.txt` y ubica estas secciones:

**Tabla 3. Secciones del informe AWR que se leen primero**

| Sección | Qué buscar | Qué decide |
|---|---|---|
| *Top 10 Foreground Events by Total Wait Time* | Si domina `DB CPU` o una espera de lectura | Si el problema es de cálculo o de lectura de disco |
| *SQL ordered by Elapsed Time* | Las sentencias con más tiempo total y su `SQL Id` | Qué sentencia optimizar primero |
| *SQL ordered by Executions* | Las que más veces se ejecutaron | Si el costo viene de pocas ejecuciones caras o de muchas baratas |
| *SQL ordered by Gets* | Las que más bloques leyeron | Candidatas a índices |

**Producto del paso:** el `SQL Id` de la sentencia con más tiempo total y su número de ejecuciones. Comprueba que es la búsqueda por día, ejecutada 300 veces, y no el reporte mensual: es el caso de 1.6 resuelto con evidencia.

### 3.7 Confirmar con las vistas `V$`

**Necesidad:** la misma respuesta sin depender de AWR. Como `system` en `FREEPDB1`:

```sql
SELECT SQL_ID, EXECUTIONS, ROUND(ELAPSED_TIME / 1e6, 2) AS SEGUNDOS, BUFFER_GETS,
       ROUND(BUFFER_GETS / NULLIF(EXECUTIONS, 0)) AS BUFFERS_POR_EJECUCION,
       SUBSTR(SQL_TEXT, 1, 60) AS SENTENCIA
FROM V$SQL
WHERE SQL_TEXT LIKE '%BOM_VENTAS.VENTAS%' AND SQL_TEXT NOT LIKE '%V$SQL%'
ORDER BY ELAPSED_TIME DESC
FETCH FIRST 5 ROWS ONLY;
```

**Producto del paso:** la búsqueda por día en primer lugar por tiempo total, con su `SQL_ID` y sus `Buffers` por ejecución.

### 3.8 Analizar el plan real de la sentencia más costosa

```sql
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('&sql_id', NULL, 'TYPICAL'));
```

Escribe el `SQL_ID` de 3.7 cuando lo pida.

**Producto del paso:** el plan real. La búsqueda filtra **solo por fecha**: el índice `IX_VENTAS_ESTADO_FECHA` de S5 tiene `ESTADO` primero, por eso Oracle lee la tabla completa o recurre a un `INDEX SKIP SCAN`. Anota la operación y los `Buffers` por ejecución.

### 3.9 Aplicar y medir la mejora

**Decisión:** la búsqueda por fecha es la sentencia más costosa y la más frecuente; un índice cuya primera columna sea `FECHA` la atiende. Actualiza también las estadísticas obsoletas de 3.2.

Mide antes:

```sql
SET SERVEROUTPUT OFF
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*) FROM BOM_VENTAS.VENTAS
WHERE FECHA >= TRUNC(SYSDATE) - 3 AND FECHA < TRUNC(SYSDATE) - 2;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

Aplica la mejora:

```sql
CREATE INDEX BOM_VENTAS.IX_VENTAS_FECHA ON BOM_VENTAS.VENTAS (FECHA) TABLESPACE TS_BOMERP;
EXEC DBMS_STATS.GATHER_TABLE_STATS(ownname => 'BOM_VENTAS', tabname => 'VENTAS');
SELECT TABLE_NAME, NUM_ROWS, STALE_STATS FROM DBA_TAB_STATISTICS WHERE OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS';
```

Mide después, con la misma consulta:

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ COUNT(*) FROM BOM_VENTAS.VENTAS
WHERE FECHA >= TRUNC(SYSDATE) - 3 AND FECHA < TRUNC(SYSDATE) - 2;
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(FORMAT => 'ALLSTATS LAST'));
```

**Tabla 4. Medición de la mejora**

| Medición | Antes | Después |
|---|---|---|
| Operación de acceso | `TABLE ACCESS FULL` o `INDEX SKIP SCAN` | `INDEX RANGE SCAN` sobre `IX_VENTAS_FECHA` |
| `Buffers` | Anota el valor | Anota el valor |
| `STALE_STATS` de `VENTAS` | `YES` | `NO` |

**Producto del paso:** la tabla con tus cifras reales. La mejora se justifica por la reducción de `Buffers` en la sentencia que más pesaba en la carga.

**Error frecuente:** el "después" sigue igual. Se midió con otra fecha o el plan anterior seguía en memoria; ejecuta exactamente la misma consulta después de crear el índice y recolectar las estadísticas.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Repite la carga de 3.4 y genera un segundo informe AWR; compara el tiempo total de la búsqueda por día.
2. Consulta `DBA_HIST_SQLSTAT` para ver la evolución de una `SQL_ID` entre los dos snapshots.
3. Decide si `IX_VENTAS_ESTADO_FECHA` sigue siendo necesario con el nuevo índice y justifica con su uso.

### 3.10 Documentar y conectar con ADS y LP2

**Tabla 5. Matriz de integración BD2, ADS y LP2**

| Hallazgo BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| La búsqueda por fecha domina la carga | Rendimiento (atributo 3 de ADS S1) | `GET /api/v1/ventas/buscar` sin estado usa `IX_VENTAS_FECHA` |
| Las estadísticas quedan obsoletas tras cargas masivas | Operación de la base | Las cargas de datos incluyen `DBMS_STATS` al final |
| AWR requiere licencia en producción | Restricción de costos | El diagnóstico productivo se apoya en `V$SQL` |

Agrega en `bd2/` el script `13_rendimiento.sql` con la carga, el índice y las mediciones, y adjunta `awr_s10.txt`.

```powershell
git add .
git commit -m "S10: diagnostico de carga con AWR y mejora medida"
git tag s10
git push origin main --tags
```

**Producto del paso:** repositorio con el script, el informe y la etiqueta `s10`.

**Evidencia de aprendizaje:** estadísticas obsoletas detectadas, informe AWR leído, la sentencia más costosa identificada por AWR y por `V$SQL`, su plan real y la mejora medida.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Diagnostica el rendimiento de la base de **tu proyecto** con una carga de trabajo.

1. Genera una carga representativa de tus consultas frecuentes entre dos snapshots de AWR.
2. Genera y lee el informe AWR, e identifica la sentencia más costosa.
3. Confirma el resultado con las vistas `V$`.
4. Analiza el plan real de esa sentencia y detecta si las estadísticas están obsoletas.
5. Aplica una mejora y mídela antes y después.

### 4.2 Propósito

Demostrar que puedes elegir qué optimizar a partir de la evidencia de la carga completa y justificar la mejora, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S10_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué optimizar la consulta más compleja no siempre mejora el sistema? ¿Qué aporta AWR que un plan de ejecución no aporta?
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
- La carga de trabajo del proyecto representa consultas reales con su frecuencia.
- El informe AWR (o su diagnóstico equivalente con `V$`) identifica la sentencia más costosa.
- El plan real de esa sentencia está explicado.
- Las estadísticas obsoletas se detectan y se actualizan.
- La mejora tiene medición antes y después.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué compara un informe AWR?
2. ¿Por qué la búsqueda por día pesó más que el reporte mensual?
3. ¿Qué indica `STALE_STATS = YES`?
4. ¿Por qué `IX_VENTAS_ESTADO_FECHA` no servía para la búsqueda solo por fecha?

### 4.6 Rúbrica de evaluación

**Tabla 6. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. AWR y carga de trabajo* | 25 | Carga representativa entre snapshots y secciones clave del informe interpretadas. | Informe generado con lectura parcial. | Carga sin relación con el negocio. | Sin informe. | |
| 2. Diagnóstico con vistas `V$` y planes* | 25 | Sentencia más costosa confirmada con `V$SQL` y su plan real explicado. | Diagnóstico correcto con plan sin explicar. | Plan de una consulta elegida a ojo. | Sin diagnóstico. | |
| 3. Estadísticas con `DBMS_STATS`* | 25 | Obsolescencia detectada, actualizada y verificada. | Actualizadas sin detectar la obsolescencia. | Recolección sin verificación. | Sin estadísticas. | |
| 4. Mejora medida e integración* | 25 | Mejora con `Buffers` antes y después y matriz con ADS y LP2. | Mejora medida sin matriz. | Mejora sin medición. | Sin mejora. | |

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

**Resumen breve:** elegiste qué optimizar mirando la carga completa, no la consulta más llamativa, y demostraste la mejora con mediciones sobre la sentencia que de verdad pesaba.

**Dinámica participativa:** cada estudiante muestra su sentencia más costosa y cuántas veces se ejecutó.

**Metacognición:** ¿qué consulta de tu proyecto habrías optimizado primero sin el informe y cuál resultó ser la importante?

**Proyección:** en S11 diseñarás el particionamiento de las tablas que crecerán con los años.

## Bibliografía

- Oracle. (s. f.). *Oracle Database performance tuning guide: Automatic Workload Repository*. https://docs.oracle.com/en/database/oracle/oracle-database/23/tgdba/
- Oracle. (s. f.). *Oracle Database licensing information user manual: Diagnostics Pack*. https://docs.oracle.com/en/database/oracle/oracle-database/23/dblic/
- Oracle. (s. f.). *Oracle Database SQL tuning guide*. https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/
