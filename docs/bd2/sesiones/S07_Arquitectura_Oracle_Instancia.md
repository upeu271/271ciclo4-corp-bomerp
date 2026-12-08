# S7 - Arquitectura Oracle e instancia

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Hasta ahora usaste Oracle como un lugar donde guardar tablas y ejecutar PL/SQL. Pero detrás de cada consulta hay memoria compartida, procesos que escriben en disco, archivos de configuración y un sistema operativo que lo sostiene todo. Administrar una base empieza por saber qué hay ahí dentro y cómo se enciende y se apaga. En esta sesión entras al servidor y recorres la arquitectura real de la instancia.

### 1.2 Índice

1. Instancia y base de datos.
2. SGA y PGA.
3. Procesos background.
4. `ORACLE_HOME` y `ORACLE_SID`.
5. Administración desde Oracle Linux y `SYSDBA`.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Explorar y explicar** la arquitectura de una instancia Oracle (memoria, procesos, variables de entorno y archivos de diagnóstico) e iniciar su administración como `SYSDBA` desde el sistema operativo.

### 1.4 Producto de sesión

Ficha de la instancia `FREE` con su sistema operativo, `ORACLE_HOME`, `ORACLE_SID`, contenedor y PDB, distribución de la SGA y la PGA, procesos background identificados, ubicación del alert log y un ciclo de cierre y apertura de `FREEPDB1` observado desde el backend.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener el contenedor `bomerp-oracle-dev` funcionando. Leer el caso de 1.6. | Guías de U1 y esta guía. |
| Clase presencial | La exploración se hace por incrementos: el docente ejecuta en vivo cada consulta y cada estudiante la replica en su contenedor. | Pasos 3.1 a 3.10 de esta guía. |
| Evaluación formativa | Revisión de la ficha de la instancia y del ciclo de cierre y apertura de la PDB. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: el administrador que solo conocía el botón de reiniciar

Una mañana, la base de una empresa dejó de responder. El único que tenía acceso al servidor sabía reiniciar el equipo, y lo hizo tres veces. Nadie revisó el registro de alertas, que desde la noche anterior repetía que el disco de los archivos de redo se había llenado. Cada reinicio tardaba más y el problema seguía ahí.

**Activación de conocimientos previos**

En U1 te conectaste siempre como `system` a `FREEPDB1`: ¿qué crees que hay entre tu `sqlplus` y los datos guardados en el disco?

**Comprensión**

¿Qué debió revisar el administrador antes de reiniciar, y dónde?

### 1.7 Ubicación en el curso

- Unidad: U2 - Administración, almacenamiento, seguridad y optimización.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial administrada, optimizada y asegurada.
- Avance del producto en esta sesión: ficha de la instancia y primer ciclo de administración como `SYSDBA`.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: Arquitectura e instancia"] --> B["S8: Usuarios, roles y privilegios"] --> C["S9: Almacenamiento y auditoría"] --> D["S10: Rendimiento"] --> E["S11: Particionamiento"] --> F["S12: Evaluación U2"]
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Instancia y base de datos dentro del contenedor**

```mermaid
flowchart TB
    subgraph OS["Contenedor bomerp-oracle-dev: Oracle Linux"]
        subgraph INST["Instancia FREE (memoria + procesos)"]
            SGA["SGA: caché de datos, shared pool, redo log buffer"]
            BG["Procesos background: DBWn, LGWR, CKPT, SMON, PMON..."]
            PGA["PGA: memoria privada de cada sesión"]
        end
        subgraph DB["Base de datos (archivos)"]
            CDB["CDB FREE: CDB$ROOT"]
            PDB["PDB FREEPDB1: tus esquemas"]
            F["Datafiles, control files, redo logs"]
        end
        INST --> DB
    end
    APP["Backend LP2 y sqlplus"] -->|"servicio FREEPDB1"| INST
```

Lectura del diagrama: la **instancia** es lo que vive en memoria (la SGA y los procesos); la **base de datos** son los archivos en disco. Tus esquemas viven en la PDB `FREEPDB1`, dentro del contenedor de base de datos `FREE`. Todo corre sobre Oracle Linux, dentro del contenedor Docker.

### 2.2 Instancia y base de datos

Una **instancia** es el conjunto de estructuras de memoria y procesos que gestionan una base. La **base de datos** es el conjunto de archivos: datafiles (datos), control files (estructura) y redo logs (registro de cambios). Desde Oracle 12c, la base es **multitenant**: un **CDB** (container database) aloja una o más **PDB** (pluggable databases), cada una con sus propios esquemas, como bases independientes que comparten una instancia.

### 2.3 SGA y PGA

**Tabla 2. Memoria de la instancia**

| Área | Compartida | Contiene |
|---|---|---|
| SGA: database buffer cache | Sí | Bloques de datos leídos del disco, para no volver a leerlos |
| SGA: shared pool | Sí | Sentencias SQL ya analizadas y sus planes, diccionario de datos |
| SGA: redo log buffer | Sí | Cambios antes de escribirse en los redo logs |
| PGA | No, una por proceso | Ordenamientos, uniones hash y variables de la sesión |

Cuando en S4 un `HASH JOIN` unió dos tablas, lo hizo en la PGA de tu sesión; cuando un plan se reutilizó, salió del shared pool.

### 2.4 Procesos background

**Tabla 3. Procesos background principales**

| Proceso | Función |
|---|---|
| DBWn (Database Writer) | Escribe en los datafiles los bloques modificados de la caché |
| LGWR (Log Writer) | Escribe el redo log buffer en los redo logs; sin esto no hay `COMMIT` |
| CKPT (Checkpoint) | Marca hasta dónde los datafiles están al día |
| SMON (System Monitor) | Recupera la instancia al arrancar después de una caída |
| PMON (Process Monitor) | Limpia los recursos de sesiones que terminaron mal |
| ARCn (Archiver) | Copia los redo logs llenos, si la base está en modo archivelog (S9) |

### 2.5 `ORACLE_HOME` y `ORACLE_SID`

`ORACLE_HOME` es la carpeta donde está instalado el software de Oracle (binarios como `sqlplus`). `ORACLE_SID` es el nombre de la instancia a la que se conectan las herramientas locales. Con ambas variables definidas, `sqlplus / as sysdba` sabe qué programa usar y a qué instancia entrar.

### 2.6 Administración desde Oracle Linux y `SYSDBA`

`SYSDBA` es el privilegio administrativo más alto: permite arrancar, detener y recuperar la instancia. Dentro del servidor, el usuario del sistema operativo `oracle` pertenece al grupo de administración y puede conectarse como `SYSDBA` **sin contraseña** (autenticación por sistema operativo): por eso el acceso al servidor debe protegerse tanto como la base.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** exploración guiada de la instancia `FREE` desde Oracle Linux (Producto de la sesión en 1.4).

**Propósito de la actividad:** construir la ficha de la instancia que sostendrá las decisiones de administración del resto de la unidad.

**Orientaciones metodológicas:** se explora por incrementos: una pregunta, una consulta y su lectura. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Usa dos terminales: una con `bash` en el contenedor y otra con `sqlplus`.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Entrar al sistema operativo del contenedor.
- **3.3** Ubicar `ORACLE_HOME` y `ORACLE_SID`.
- **3.4** Conectarse como `SYSDBA`.
- **3.5** Recorrer el contenedor y sus PDB.
- **3.6** Explorar la SGA y la PGA.
- **3.7** Identificar los procesos background.
- **3.8** Leer el alert log.
- **3.9** Cerrar y abrir la PDB.
- **3.10** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker start bomerp-oracle-dev
docker ps --filter name=bomerp-oracle-dev
```

**Producto del paso:** el contenedor en estado `healthy`.

### 3.2 Entrar al sistema operativo del contenedor

```powershell
docker exec -it bomerp-oracle-dev bash
```

```bash
cat /etc/os-release | head -3
whoami
id
```

**Producto del paso:** el sistema es Oracle Linux, el usuario es `oracle` y pertenece a grupos de administración de la base.

### 3.3 Ubicar `ORACLE_HOME` y `ORACLE_SID`

```bash
echo $ORACLE_BASE
echo $ORACLE_HOME
echo $ORACLE_SID
ls $ORACLE_HOME/bin | grep -E "^(sqlplus|rman|lsnrctl|expdp)$"
```

**Producto del paso:** la ruta del software, la instancia `FREE` y las herramientas `sqlplus`, `rman`, `lsnrctl` y `expdp` dentro de `ORACLE_HOME/bin`. RMAN se usará en U3; por eso la imagen es la completa y no la `slim`.

### 3.4 Conectarse como `SYSDBA`

```bash
sqlplus / as sysdba
```

```sql
SHOW USER
SELECT INSTANCE_NAME, HOST_NAME, VERSION_FULL, STATUS, STARTUP_TIME FROM V$INSTANCE;
```

**Producto del paso:** `USER is "SYS"`, la instancia `FREE` en estado `OPEN` y la fecha en que arrancó. No escribiste ninguna contraseña: te autenticó el sistema operativo.

**Error frecuente:** `ORA-01017: invalid username/password; logon denied` al usar `/ as sysdba`. Estás fuera del contenedor o con otro usuario del sistema operativo: la autenticación por sistema operativo solo funciona para `oracle`, dentro del servidor.

### 3.5 Recorrer el contenedor y sus PDB

```sql
SHOW CON_NAME
SHOW PDBS
SELECT NAME, CDB, LOG_MODE FROM V$DATABASE;
```

**Producto del paso:** estás en `CDB$ROOT`; la base `FREE` es un CDB; `FREEPDB1` está `READ WRITE`; y `LOG_MODE` es `NOARCHIVELOG` (se cambia en S9).

Entra a la PDB de tus esquemas:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SHOW CON_NAME
SELECT USERNAME FROM DBA_USERS WHERE USERNAME LIKE 'BOM%';
```

**Producto del paso:** `BOM_CATALOGO`, `BOM_VENTAS` y `BOMERP_APP` existen en `FREEPDB1`, no en la raíz.

### 3.6 Explorar la SGA y la PGA

```sql
ALTER SESSION SET CONTAINER = CDB$ROOT;
SET LINESIZE 200
SHOW SGA
SELECT NAME, ROUND(BYTES / 1024 / 1024) AS MB FROM V$SGAINFO WHERE BYTES > 0 ORDER BY BYTES DESC;
SHOW PARAMETER sga_target
SHOW PARAMETER pga_aggregate_target
SELECT NAME, ROUND(VALUE / 1024 / 1024) AS MB FROM V$PGASTAT
WHERE NAME IN ('aggregate PGA target parameter', 'total PGA allocated', 'maximum PGA allocated');
```

**Producto del paso:** el tamaño total de la SGA, sus componentes de mayor a menor (la caché de datos y el shared pool son los más grandes) y la PGA asignada frente a su objetivo.

### 3.7 Identificar los procesos background

```sql
SELECT NAME, DESCRIPTION FROM V$BGPROCESS
WHERE PADDR <> '00' AND NAME IN ('DBW0', 'LGWR', 'CKPT', 'SMON', 'PMON', 'MMON')
ORDER BY NAME;
```

En la terminal de `bash`:

```bash
ps -ef | grep ora_ | grep -v grep | head -15
```

**Producto del paso:** los procesos de la Tabla 3 en ejecución, vistos desde la base (`V$BGPROCESS`) y desde el sistema operativo (`ora_<proceso>_FREE`).

**Error frecuente:** `bash: ps: command not found`. La imagen no trae esa utilidad; la consulta a `V$BGPROCESS` muestra la misma información.

### 3.8 Leer el alert log

**Necesidad:** saber dónde Oracle registra lo que le pasa, antes de que algo falle.

```sql
SELECT VALUE FROM V$DIAG_INFO WHERE NAME = 'Diag Trace';
```

En `bash`, con la ruta que devolvió la consulta:

```bash
tail -n 30 <ruta_diag_trace>/alert_FREE.log
```

**Producto del paso:** las últimas líneas del alert log, con el arranque de la instancia y la apertura de `FREEPDB1`.

### 3.9 Cerrar y abrir la PDB

**Necesidad:** ver qué pasa con la aplicación cuando la base deja de estar disponible, sin apagar toda la instancia. Con el backend de LP2 en ejecución:

```sql
ALTER PLUGGABLE DATABASE FREEPDB1 CLOSE IMMEDIATE;
SELECT NAME, OPEN_MODE FROM V$PDBS;
```

```powershell
Invoke-RestMethod -Uri "http://localhost:8080/actuator/health"
```

Ábrela de nuevo y deja guardado su estado para que se abra sola al reiniciar el contenedor:

```sql
ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;
ALTER PLUGGABLE DATABASE FREEPDB1 SAVE STATE;
SELECT NAME, OPEN_MODE FROM V$PDBS;
```

**Producto del paso:** con la PDB en `MOUNTED`, la salud del backend pasa a `DOWN`; al abrirla, vuelve a `UP` sin reiniciar el backend. Revisa en el alert log las líneas de cierre y apertura.

**Error frecuente:** después de reiniciar el contenedor, `FREEPDB1` queda en `MOUNTED` y el backend no conecta. Falta `SAVE STATE`: sin él, la PDB no recuerda que debe abrirse al arrancar.

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Consulta `V$SQL` y encuentra las sentencias del backend (`BOMERP_APP`) que más veces se ejecutaron.
2. Ubica con `V$CONTROLFILE` y `V$LOGFILE` los archivos de control y de redo, y compara sus rutas con el volumen de Docker.
3. Compara el tamaño de la SGA con la memoria asignada al contenedor en `docker stats`.

**Tabla 4. Matriz de integración BD2, ADS y LP2**

| Hallazgo BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| La aplicación se conecta al servicio `FREEPDB1`, no a la instancia | Vista de despliegue (ADS S2) | La URL `jdbc:oracle:thin:@localhost:1521/FREEPDB1` usa el servicio de la PDB |
| Con la PDB cerrada, el backend no muere: su salud pasa a `DOWN` | Disponibilidad | `/actuator/health` permite que un orquestador detecte la caída |
| `SAVE STATE` abre la PDB al arrancar | Operación sin intervención manual | El backend vuelve a conectar solo |

### 3.10 Documentar y subir el avance

Crea `bd2/ficha-instancia.md` con los resultados de los pasos 3.2 a 3.9 y la Tabla 4.

```powershell
git add .
git commit -m "S7: ficha de la instancia y administracion como SYSDBA"
git tag s07
git push origin main --tags
```

**Producto del paso:** ficha publicada con la etiqueta `s07`.

**Evidencia de aprendizaje:** variables de entorno, conexión `SYSDBA` por sistema operativo, CDB y PDB, SGA y PGA, procesos background, alert log y el ciclo de cierre y apertura de la PDB observado desde el backend.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Elabora la ficha de la instancia donde vive **tu proyecto**.

1. Documenta el sistema operativo, `ORACLE_HOME`, `ORACLE_SID`, el CDB y la PDB de tus esquemas.
2. Mide la SGA por componentes y la PGA asignada frente a su objetivo.
3. Identifica los procesos background desde la base y desde el sistema operativo.
4. Ubica el alert log e interpreta tres eventos que registró.
5. Cierra y abre la PDB de tu proyecto, observa el efecto en tu aplicación y guarda su estado.

### 4.2 Propósito

Demostrar que conoces la arquitectura de la instancia que sostiene tu sistema y puedes operarla con el privilegio adecuado.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S07_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un evento del alert log que no esperabas y su explicación.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Por qué el acceso al servidor debe protegerse tanto como la contraseña de la base? ¿Qué diferencia hay entre cerrar la PDB y detener la instancia?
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
- La ficha identifica variables de entorno, CDB, PDB y la PDB donde viven los esquemas del proyecto.
- La SGA y la PGA están medidas y explicadas.
- Los procesos background se identifican con su función.
- El alert log está ubicado y se interpretan eventos reales.
- Hay evidencia del ciclo de cierre y apertura de la PDB y de su efecto en la aplicación.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre instancia y base de datos?
2. ¿Qué proceso escribe el redo y por qué sin él no hay `COMMIT`?
3. ¿Por qué `sqlplus / as sysdba` no pidió contraseña?
4. ¿Qué hace `SAVE STATE` y qué pasa sin él?

### 4.6 Rúbrica de evaluación

**Tabla 5. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Instancia, CDB y PDB* | 25 | Identifica instancia, variables, CDB y PDB, y explica su relación. | Identificación correcta con explicación parcial. | Confunde instancia y base. | Sin identificación. | |
| 2. Memoria y procesos* | 25 | SGA, PGA y procesos medidos y explicados con su función. | Medidos con explicación parcial. | Solo listados. | Sin evidencia. | |
| 3. Administración como `SYSDBA`* | 25 | Conexión por sistema operativo, cierre y apertura de la PDB y estado guardado. | Ciclo de la PDB sin estado guardado. | Solo conexión. | Sin evidencia. | |
| 4. Diagnóstico e integración* | 25 | Alert log interpretado y efecto en la aplicación documentado en la matriz. | Alert log ubicado sin interpretación completa. | Diagnóstico superficial. | Sin diagnóstico. | |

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

**Resumen breve:** recorriste la instancia por dentro: su memoria, sus procesos, sus variables y su registro de alertas, y viste cómo la aplicación percibe el cierre y la apertura de la base.

**Dinámica participativa:** cada estudiante lee una línea de su alert log y el grupo adivina qué la provocó.

**Metacognición:** ¿qué parte de la instancia te sorprendió encontrar dentro del contenedor?

**Proyección:** en S8 crearás usuarios y roles con el mínimo privilegio para cada actor del sistema.

## Bibliografía

- Kuhn, D., & Kyte, T. (2021). *Expert Oracle Database architecture* (4.ª ed.). Apress.
- Oracle. (s. f.). *Oracle Database concepts: Oracle Database instance and memory architecture*. https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/
- Oracle. (s. f.). *Oracle Database Free documentation*. https://docs.oracle.com/en/database/oracle/oracle-database/23/xeinl/
