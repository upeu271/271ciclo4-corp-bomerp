# S14 - Monitoreo y diagnóstico

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Cuando el sistema se pone lento o una pantalla se queda esperando, el primer reflejo es reiniciar algo. Reiniciar borra la evidencia y no corrige la causa: la próxima vez pasará lo mismo. La base de datos sabe en todo momento quién está conectado, qué está haciendo cada sesión, a quién espera, qué objetos están dañados y cuánto espacio queda. Saber preguntárselo convierte una emergencia en un diagnóstico. En esta sesión monitoreas sesiones, bloqueos, objetos y rendimiento con las vistas administrativas y las herramientas de Oracle.

### 1.2 Índice

1. Vistas V$ y DBA_.
2. Sesiones y bloqueos.
3. Rendimiento.
4. Enterprise Manager Express y Oracle Cloud Control.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Monitorear** sesiones, bloqueos, objetos y rendimiento usando vistas administrativas y herramientas Oracle, y **diagnosticar** la causa de un problema antes de actuar.

### 1.4 Producto de sesión

Consultas de monitoreo sobre `V$SESSION`, `V$SYSMETRIC`, `V$SQL`, `DBA_OBJECTS`, `DBA_SEGMENTS` y `DBA_TABLESPACE_USAGE_METRICS`; un bloqueo real entre dos sesiones (y con el backend) diagnosticado con `BLOCKING_SESSION` y resuelto; el panel de sesiones de SQL Developer for VS Code; y el script de chequeo diario `16_monitoreo.sql` con umbrales y acciones.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener la base recuperada de S13 y el backend de LP2 conectado. Leer el caso de 1.6. | Guías de S7, S10 y S13, y esta guía. |
| Clase presencial | El monitoreo se construye por incrementos: el docente provoca y diagnostica en vivo cada situación, y cada estudiante la replica en su contenedor. | Pasos 3.1 a 3.9 de esta guía. |
| Evaluación formativa | Revisión del bloqueo diagnosticado y del script de chequeo diario. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la caja que se congelaba a las once

Todos los días, cerca de las once de la mañana, las cajas de una tienda se quedaban esperando al anular ventas. El equipo reiniciaba el servidor de aplicaciones y todo volvía a funcionar. Tras semanas así, alguien consultó la base durante el congelamiento: una sesión abierta desde una herramienta de reportes había ejecutado un `UPDATE` sin confirmar y mantenía bloqueadas las filas de ventas hasta que el analista se iba a almorzar.

**Activación de conocimientos previos**

En S4 de LP2 la venta y el stock se guardan en una sola transacción: ¿qué hace Oracle con las filas que una transacción modificó y todavía no confirmó?

**Comprensión**

¿Qué tendrías que preguntarle a la base, durante el congelamiento, para encontrar la sesión responsable sin reiniciar nada?

### 1.7 Ubicación en el curso

- Unidad: U3 - Continuidad del negocio y operación empresarial.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Avance del producto en esta sesión: monitoreo y diagnóstico de la operación diaria.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S13: Backup y Recovery"] --> B["S14: Monitoreo y diagnóstico"] --> C["S15: Evaluación U3"] --> D["S16: Continuación de la evaluación"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A done;
    class B today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Qué se monitorea y dónde se mira**

```mermaid
flowchart TB
    DBA["Administrador"] --> SQL["Consultas a vistas V$ y DBA_"]
    DBA --> GUI["SQL Developer for VS Code"]
    SQL --> SES["Sesiones: V$SESSION"]
    SQL --> BLQ["Bloqueos: BLOCKING_SESSION y eventos de espera"]
    SQL --> OBJ["Objetos y espacio: DBA_OBJECTS, DBA_SEGMENTS, DBA_TABLESPACE_USAGE_METRICS"]
    SQL --> REN["Rendimiento: V$SYSMETRIC y V$SQL"]
    APP["Backend LP2 (pool de BOMERP_APP)"] --> SES
    SES --> CHK["16_monitoreo.sql: chequeo diario con umbrales"]
    BLQ --> CHK
    OBJ --> CHK
    REN --> CHK
```

Lectura del diagrama: las vistas de Oracle muestran el estado vivo (V$) y el estado guardado en el diccionario (DBA_). Las conexiones del backend son sesiones como cualquier otra. Lo que se revisa a mano una vez se convierte en un chequeo diario con umbrales, para enterarse antes que los usuarios.

### 2.2 Vistas V$ y DBA_

Las **vistas `V$`** (vistas dinámicas de rendimiento) muestran el estado **en memoria** de la instancia en este instante: sesiones, esperas, sentencias, métricas. Se reinician al reiniciar la instancia. Las **vistas `DBA_`** muestran el **diccionario de datos**: objetos, usuarios, segmentos, tablespaces; persisten porque describen lo que está guardado.

**Tabla 2. Vistas de monitoreo de la sesión**

| Vista | Tipo | Responde |
|---|---|---|
| `V$SESSION` | Dinámica | ¿Quién está conectado, qué hace y a quién espera? |
| `V$SQL` | Dinámica | ¿Qué sentencias consumen más tiempo? |
| `V$SYSMETRIC` | Dinámica | ¿Cómo está la carga en el último minuto? |
| `DBA_OBJECTS` | Diccionario | ¿Hay objetos inválidos? |
| `DBA_SEGMENTS` | Diccionario | ¿Qué ocupa más espacio? |
| `DBA_TABLESPACE_USAGE_METRICS` | Diccionario | ¿Cuánto queda en cada tablespace? |

### 2.3 Sesiones y bloqueos

Una **sesión** es una conexión activa a la base; cada conexión del pool del backend es una sesión de `BOMERP_APP`. Un **bloqueo** (*lock*) ocurre cuando una transacción modifica filas y otra quiere modificar las mismas: la segunda **espera** hasta que la primera confirme o deshaga. En `V$SESSION`, la sesión que espera muestra el evento `enq: TX - row lock contention` y, en `BLOCKING_SESSION`, el identificador de la que la bloquea.

### 2.4 Rendimiento

El rendimiento se observa en dos niveles: el **sistema** (métricas como sesiones activas promedio o tiempo de base por segundo, en `V$SYSMETRIC`) y las **sentencias** (tiempo, ejecuciones y lecturas por `SQL_ID`, en `V$SQL`, como en S10). Una métrica de sistema dice que algo anda mal; la sentencia dice qué.

### 2.5 Enterprise Manager Express y Oracle Cloud Control

**Enterprise Manager Express** era la consola web incluida en cada base Oracle para monitorear una sola instancia; en Oracle Database 23ai ya no se incluye. **Oracle Enterprise Manager Cloud Control** es la plataforma empresarial que monitorea muchas bases y servidores desde un solo lugar, con alertas, historial y planes de mantenimiento; requiere su propio servidor y repositorio. En el laboratorio, **SQL Developer for VS Code** cumple el rol de consola gráfica sobre las mismas vistas.

**Tabla 3. Herramientas de monitoreo**

| Herramienta | Alcance | Disponible en el laboratorio |
|---|---|---|
| Consultas a V$ y DBA_ | Una base, todo lo que expone el diccionario | Sí |
| SQL Developer for VS Code | Una base, con paneles y reportes | Sí |
| Enterprise Manager Express | Una instancia, consola web | No: retirada en 23ai |
| Enterprise Manager Cloud Control | Muchas bases y servidores | No: requiere infraestructura propia |

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** monitoreo y diagnóstico guiados de la base de BomERP en operación (Producto de la sesión en 1.4).

**Propósito de la actividad:** encontrar la causa de un problema con evidencia de la base antes de reiniciar nada.

**Orientaciones metodológicas:** se construye por incrementos pequeños: una pregunta, la consulta que la responde y su interpretación. El bloqueo de 3.3 se trabaja con tres terminales abiertas a la vez. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. No avances sin ver el resultado esperado.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Inventariar las sesiones.
- **3.3** Provocar y diagnosticar un bloqueo.
- **3.4** Resolver el bloqueo.
- **3.5** Revisar objetos y espacio.
- **3.6** Medir el rendimiento del sistema y de las sentencias.
- **3.7** Monitorear con SQL Developer for VS Code.
- **3.8** Construir el chequeo diario.
- **3.9** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

Levanta el backend de LP2 y abre la SPA, para que haya sesiones reales de la aplicación.

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 200
SET PAGESIZE 100
COLUMN USERNAME FORMAT A15
COLUMN PROGRAM FORMAT A30
COLUMN EVENT FORMAT A35
SELECT COUNT(*) FROM BOM_VENTAS.VENTAS;
```

**Producto del paso:** la consulta responde y la SPA muestra ventas.

### 3.2 Inventariar las sesiones

**Pregunta:** ¿quién está conectado a la base ahora?

```sql
SELECT USERNAME, STATUS, PROGRAM, COUNT(*) AS SESIONES
FROM V$SESSION
WHERE TYPE = 'USER'
GROUP BY USERNAME, STATUS, PROGRAM
ORDER BY USERNAME;
```

**Producto del paso:** varias sesiones de `BOMERP_APP` en estado `INACTIVE` con programa de JDBC (el pool del backend, que mantiene conexiones abiertas aunque no las use) y tu sesión de `SYSTEM` en `ACTIVE`.

**Error frecuente:** concluir que `INACTIVE` es un problema. Una sesión inactiva está conectada sin ejecutar nada en este instante: es el estado normal de un pool. Lo anormal es una sesión inactiva con una **transacción abierta**, que es lo que se busca en 3.3.

### 3.3 Provocar y diagnosticar un bloqueo

**Necesidad:** reproducir el caso de 1.6 y encontrar al responsable con la base.

**Terminal A** (el "analista" que olvidó confirmar):

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SELECT MAX(ID) FROM BOM_VENTAS.VENTAS WHERE ESTADO = 'REGISTRADA';
UPDATE BOM_VENTAS.VENTAS SET TOTAL = TOTAL WHERE ID = :id_de_arriba;
```

Reemplaza `:id_de_arriba` por el número obtenido y **no** ejecutes `COMMIT`.

**SPA:** con `supervisor1`, busca esa venta en **Consultar ventas** y pulsa **Anular**. La pantalla se queda esperando.

**Terminal B** (el diagnóstico):

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 200
COLUMN USERNAME FORMAT A15
COLUMN EVENT FORMAT A35
SELECT SID, SERIAL#, USERNAME, STATUS, EVENT, BLOCKING_SESSION,
       ROUND(WAIT_TIME_MICRO / 1000000) AS SEGUNDOS_ESPERANDO, SQL_ID
FROM V$SESSION
WHERE BLOCKING_SESSION IS NOT NULL OR SID IN (SELECT BLOCKING_SESSION FROM V$SESSION);
```

**Producto del paso:** una sesión de `BOMERP_APP` con el evento `enq: TX - row lock contention` y, en `BLOCKING_SESSION`, el `SID` de la terminal A (usuario `SYSTEM`, estado `INACTIVE`). Anota el `SID` y el `SERIAL#` de la sesión bloqueadora.

**Error frecuente:** buscar el problema en el backend porque la pantalla es la que se congela. El backend solo espera: la causa está en otra sesión de la base.

### 3.4 Resolver el bloqueo

Hay dos caminos. El correcto es avisar a quien tiene la transacción abierta: en la **terminal A**, ejecuta `ROLLBACK;`. La SPA termina la anulación de inmediato.

Repite 3.3 y prueba el camino de emergencia, cuando el responsable no aparece: en la **terminal B**, reemplaza los números por los de la sesión bloqueadora.

```sql
ALTER SYSTEM KILL SESSION '123,45678' IMMEDIATE;
```

**Producto del paso:** con cualquiera de los dos caminos, la anulación en la SPA se completa; en la terminal A, la siguiente sentencia falla con `ORA-00028: your session has been killed`.

**Error frecuente:** matar la sesión de `BOMERP_APP` que espera, en lugar de la que bloquea. La espera desaparece un momento, pero la venta no se anula y el bloqueo sigue ahí para la siguiente petición.

### 3.5 Revisar objetos y espacio

**Pregunta:** ¿hay algo dañado o a punto de llenarse?

```sql
COLUMN OWNER FORMAT A15
COLUMN OBJECT_NAME FORMAT A35
SELECT OWNER, OBJECT_TYPE, OBJECT_NAME, STATUS
FROM DBA_OBJECTS
WHERE STATUS = 'INVALID' AND OWNER IN ('BOM_CATALOGO', 'BOM_VENTAS');

SELECT OWNER, INDEX_NAME, STATUS FROM DBA_INDEXES
WHERE OWNER IN ('BOM_CATALOGO', 'BOM_VENTAS') AND STATUS NOT IN ('VALID', 'N/A');

COLUMN SEGMENT_NAME FORMAT A30
SELECT OWNER, SEGMENT_NAME, SEGMENT_TYPE, ROUND(BYTES / 1024 / 1024, 1) AS MB
FROM DBA_SEGMENTS
WHERE OWNER IN ('BOM_CATALOGO', 'BOM_VENTAS')
ORDER BY BYTES DESC FETCH FIRST 5 ROWS ONLY;

SELECT TABLESPACE_NAME, ROUND(USED_PERCENT, 1) AS PORCENTAJE_USADO
FROM DBA_TABLESPACE_USAGE_METRICS ORDER BY USED_PERCENT DESC;
```

**Producto del paso:** ningún objeto inválido ni índice inutilizable (o la lista de los que debes reconstruir), los cinco segmentos más grandes (las tablas de ventas de S4, S10 y S11 encabezan la lista) y el porcentaje usado de `TS_BOMERP` y `USERS`.

**Error frecuente:** un trigger de S2 aparece `INVALID`. Se modificó una tabla de la que depende; recompílalo con `ALTER TRIGGER BOM_CATALOGO.TRG_PRODUCTO_AUDITORIA COMPILE;` y revisa el error con `SHOW ERRORS` si no queda válido.

### 3.6 Medir el rendimiento del sistema y de las sentencias

```sql
COLUMN METRIC_NAME FORMAT A35
SELECT METRIC_NAME, ROUND(VALUE, 2) AS VALOR, METRIC_UNIT
FROM V$SYSMETRIC
WHERE GROUP_ID = 2
  AND METRIC_NAME IN ('Average Active Sessions', 'Database Time Per Sec',
                      'Host CPU Utilization (%)', 'Buffer Cache Hit Ratio',
                      'User Transaction Per Sec');

COLUMN TEXTO FORMAT A60
SELECT SQL_ID, EXECUTIONS, ROUND(ELAPSED_TIME / 1000000, 2) AS SEGUNDOS,
       SUBSTR(SQL_TEXT, 1, 60) AS TEXTO
FROM V$SQL
WHERE PARSING_SCHEMA_NAME = 'BOMERP_APP'
ORDER BY ELAPSED_TIME DESC FETCH FIRST 5 ROWS ONLY;
```

`GROUP_ID = 2` es el grupo de métricas del último minuto.

**Producto del paso:** las métricas del sistema con su unidad y las cinco sentencias del backend que más tiempo consumieron. Navega por la SPA (consulta y paginación de LP2 S14) y repite: las sentencias de búsqueda suben en ejecuciones.

**Tabla 4. Interpretación de las métricas**

| Métrica | Valor sano en el laboratorio | Qué indica si sube |
|---|---|---|
| `Average Active Sessions` | Menor que el número de CPU | Más trabajo del que la máquina procesa a la vez |
| `Database Time Per Sec` | Bajo y estable | Tiempo total de la base por segundo de reloj |
| `Host CPU Utilization (%)` | Menor que 80 | Presión de CPU en el equipo |
| `Buffer Cache Hit Ratio` | Alto | Lecturas resueltas en memoria |

### 3.7 Monitorear con SQL Developer for VS Code

En VS Code, con la extensión **SQL Developer** (Oracle), crea una conexión: usuario `system`, clave `123456`, host `localhost`, puerto `1521`, servicio `FREEPDB1`. Abre los informes de la conexión y busca los de **sesiones** y **bloqueos**. Repite el bloqueo de 3.3 y obsérvalo en el panel.

**Producto del paso:** captura del panel con la sesión bloqueada y la bloqueadora, que muestra la misma información que la consulta de 3.3.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Consulta `V$SESSION_LONGOPS` mientras ejecutas un `SELECT COUNT(*)` sobre la tabla particionada de S11.
2. Escribe una consulta que liste las sesiones de `BOMERP_APP` inactivas desde hace más de una hora con `LAST_CALL_ET`.
3. Configura en `PERFIL_BOMERP_CONSULTA` (S8) un `IDLE_TIME` y explica cómo evitaría el caso de 1.6.

### 3.8 Construir el chequeo diario

**`bd2/16_monitoreo.sql`** (nuevo)

```sql
SET LINESIZE 200
SET PAGESIZE 100
PROMPT === 1. Sesiones bloqueadas (umbral: ninguna) ===
SELECT SID, USERNAME, EVENT, BLOCKING_SESSION, ROUND(WAIT_TIME_MICRO / 1000000) AS SEGUNDOS
FROM V$SESSION WHERE BLOCKING_SESSION IS NOT NULL;

PROMPT === 2. Objetos invalidos de la aplicacion (umbral: ninguno) ===
SELECT OWNER, OBJECT_TYPE, OBJECT_NAME FROM DBA_OBJECTS
WHERE STATUS = 'INVALID' AND OWNER IN ('BOM_CATALOGO', 'BOM_VENTAS');

PROMPT === 3. Tablespaces sobre 80% (umbral: ninguno) ===
SELECT TABLESPACE_NAME, ROUND(USED_PERCENT, 1) AS PORCENTAJE_USADO
FROM DBA_TABLESPACE_USAGE_METRICS WHERE USED_PERCENT > 80;

PROMPT === 4. Sesiones del pool (umbral: hasta 10) ===
SELECT STATUS, COUNT(*) AS SESIONES FROM V$SESSION
WHERE USERNAME = 'BOMERP_APP' GROUP BY STATUS;

PROMPT === 5. Accesos fallidos de las ultimas 24 horas (S9) ===
SELECT DBUSERNAME, COUNT(*) AS INTENTOS FROM UNIFIED_AUDIT_TRAIL
WHERE ACTION_NAME = 'LOGON' AND RETURN_CODE <> 0 AND EVENT_TIMESTAMP > SYSTIMESTAMP - INTERVAL '1' DAY
GROUP BY DBUSERNAME;
```

```powershell
docker cp bd2/16_monitoreo.sql bomerp-oracle-dev:/tmp/16_monitoreo.sql
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1 @/tmp/16_monitoreo.sql
```

**Tabla 5. Umbrales y acciones del chequeo diario**

| Chequeo | Umbral | Acción |
|---|---|---|
| Sesiones bloqueadas | Ninguna | Identificar la bloqueadora (3.3) y avisar o terminarla (3.4) |
| Objetos inválidos | Ninguno | Recompilar y revisar el error |
| Tablespace sobre 80 % | Ninguno | Agregar un datafile dentro del volumen (S9) |
| Sesiones del pool | Hasta 10 (el pool de Hikari) | Revisar si el backend deja conexiones abiertas |
| Accesos fallidos | Sin ráfagas | Revisar el origen con la auditoría (S9) |

**Producto del paso:** el script ejecutado sin errores y la Tabla 5 con tus resultados del día.

**Error frecuente:** `docker cp` falla con una ruta extraña que empieza con `C:/Program Files/Git/...`. Git Bash convierte las rutas que empiezan con `/`; ejecuta el comando en PowerShell, como en la guía.

### 3.9 Documentar y subir el avance

**Tabla 6. Matriz de integración BD2, ADS y LP2**

| Monitoreo en BD2 | Atributo (ADS) | Efecto en LP2 |
|---|---|---|
| Bloqueos diagnosticados en la base | Disponibilidad | La pantalla que espera no se arregla reiniciando el backend |
| Sesiones del pool | Rendimiento | El pool de Hikari define cuántas sesiones abre el backend |
| Objetos y espacio | Operación continua | Un objeto inválido aparece como `500` en la API |

Agrega `16_monitoreo.sql` y las Tablas 5 y 6 al `README.md`.

```powershell
git add .
git commit -m "S14: monitoreo de sesiones, bloqueos, objetos y rendimiento"
git tag s14
git push origin main --tags
```

**Producto del paso:** repositorio con el script de chequeo y la etiqueta `s14`.

**Evidencia de aprendizaje:** inventario de sesiones, bloqueo provocado, diagnosticado y resuelto, objetos y espacio revisados, métricas y sentencias interpretadas, el panel de SQL Developer y el chequeo diario con umbrales.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Monitorea y diagnostica la base de **tu proyecto**.

1. Inventaría las sesiones con tu aplicación conectada e interpreta sus estados.
2. Provoca un bloqueo sobre tu operación principal desde la aplicación, diagnostícalo y resuélvelo.
3. Revisa objetos, índices, segmentos y espacio de tus esquemas.
4. Interpreta las métricas del sistema y las sentencias más costosas de tu aplicación.
5. Construye tu chequeo diario con umbrales y acciones.

### 4.2 Propósito

Demostrar que puedes encontrar la causa de un problema en tu base con evidencia, antes de actuar, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S14_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas de las consultas, del bloqueo, del panel gráfico y del chequeo diario, con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué problema de tu proyecto habrías "resuelto" reiniciando y cuál era su causa real? ¿Qué chequeo te avisaría antes que los usuarios?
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
- Las sesiones de la aplicación están identificadas e interpretadas.
- El bloqueo se provoca desde la aplicación, se diagnostica con `BLOCKING_SESSION` y se resuelve sobre la sesión correcta.
- Objetos, índices, segmentos y espacio están revisados.
- Las métricas y las sentencias costosas están interpretadas.
- El chequeo diario tiene umbrales y acciones.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre una vista `V$` y una `DBA_`?
2. ¿Cómo identificaste la sesión bloqueadora y por qué no se mata la que espera?
3. ¿Por qué hay sesiones `INACTIVE` de `BOMERP_APP` todo el tiempo?
4. ¿Qué haría Cloud Control que tu chequeo diario no hace?

### 4.6 Rúbrica de evaluación

**Tabla 7. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Vistas V$ y DBA_* | 25 | Objetos, espacio y sesiones consultados e interpretados. | Consultas sin interpretación. | Consultas parciales. | Sin consultas. | |
| 2. Sesiones y bloqueos* | 25 | Bloqueo provocado desde la aplicación, diagnosticado y resuelto sobre la sesión correcta. | Bloqueo diagnosticado sin resolver. | Bloqueo entre dos terminales, sin la aplicación. | Sin bloqueo. | |
| 3. Rendimiento* | 25 | Métricas y sentencias interpretadas con la aplicación en uso. | Métricas sin sentencias. | Valores sin interpretación. | Sin medición. | |
| 4. Herramientas y chequeo diario* | 25 | Panel gráfico y chequeo diario con umbrales y acciones. | Chequeo sin umbrales. | Solo consultas sueltas. | Sin chequeo. | |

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

**Resumen breve:** preguntaste a la base quién estaba conectado, quién bloqueaba a quién, qué estaba dañado y cuánto trabajo tenía, y convertiste esas preguntas en un chequeo diario.

**Dinámica participativa:** cada estudiante muestra la consulta que encontró la sesión bloqueadora y explica cómo la leyó.

**Metacognición:** ¿qué señal de tu base revisarías primero la próxima vez que algo "se ponga lento"?

**Proyección:** en S15 presentarás y sustentarás la base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.

## Bibliografía

- Oracle. (s. f.). *Oracle Database reference: Dynamic performance views*. https://docs.oracle.com/en/database/oracle/oracle-database/23/refrn/
- Oracle. (s. f.). *Oracle Database 2 day + performance tuning guide*. https://docs.oracle.com/en/database/oracle/oracle-database/23/tdppt/
- Oracle. (s. f.). *Oracle SQL Developer for VS Code*. https://www.oracle.com/database/sqldeveloper/vscode/
