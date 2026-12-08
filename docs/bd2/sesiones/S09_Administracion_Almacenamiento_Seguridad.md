# S9 - Administración del almacenamiento y seguridad

## 1. Introducción

Tiempo: 20 min.

### 1.1 Presentación de la sesión

Los datos de una empresa viven en archivos concretos dentro de un disco, y su historia de cambios, en otros archivos que pueden reciclarse o conservarse. Decidir dónde se guarda cada cosa, cuánto puede crecer y si los cambios se archivan determina si mañana se podrá recuperar la base. Al mismo tiempo, una base asegurada debe poder responder quién entró y qué hizo. En esta sesión organizas el almacenamiento físico, activas el archivado de cambios y enciendes la auditoría.

### 1.2 Índice

1. Tablespaces, segmentos, extents y datafiles.
2. Redo logs, undo y archivelog.
3. Auditoría de sentencias y de acceso.
4. Herramientas gráficas de administración.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Configurar** el almacenamiento de la base, **revisar** sus componentes físicos y **activar** evidencias de auditoría de sentencias y de acceso.

### 1.4 Producto de sesión

Tablespace `TS_BOMERP` con su datafile dentro del volumen persistente, `VENTAS` reubicada con sus índices reconstruidos, redo logs y undo revisados, base en modo `ARCHIVELOG` con su FRA (Fast Recovery Area) en el volumen, y políticas de auditoría unificada sobre ventas, conexiones y accesos fallidos con evidencia en `UNIFIED_AUDIT_TRAIL`.

### 1.5 Metodología

**Tabla 1. Metodología de la sesión**

| Actividades a Realizar en el Periodo | Orientaciones generales (Orientaciones Metodológicas) | Material de estudio recomendado |
|---|---|---|
| Revisión previa individual | Tener los roles y usuarios de S8. Leer el caso de 1.6. | Guías de S7 y S8, y esta guía. |
| Clase presencial | La configuración se hace por incrementos: el docente ejecuta en vivo cada cambio y lo verifica, y cada estudiante lo replica en su contenedor. | Pasos 3.1 a 3.11 de esta guía. |
| Evaluación formativa | Revisión de la base en `ARCHIVELOG` y de un acceso denegado registrado en la auditoría. La evidencia se completa fuera del aula. | Indicaciones de entrega (4.3), rúbrica de evaluación (4.6). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la base que solo se podía recuperar hasta el domingo

Una empresa respaldaba su base cada domingo. Un jueves falló el disco y el respaldo devolvió la base al estado del domingo: cuatro días de ventas perdidos. La base trabajaba en modo `NOARCHIVELOG`, así que los cambios de esos días se habían reciclado. Para colmo, alguien había borrado registros el miércoles y no había forma de saber quién: nunca se encendió la auditoría.

**Activación de conocimientos previos**

En S7 viste que el proceso LGWR escribe los redo logs: ¿qué crees que pasa con esos archivos cuando se llenan?

**Comprensión**

¿Qué dos configuraciones habrían permitido recuperar los cuatro días y saber quién borró los registros?

### 1.7 Ubicación en el curso

- Unidad: U2 - Administración, almacenamiento, seguridad y optimización.
- Producto del curso: Base de datos empresarial Oracle operativa, administrada, optimizada, auditada y resiliente.
- Producto de unidad: Base de datos empresarial administrada, optimizada y asegurada.
- Avance del producto en esta sesión: almacenamiento organizado, archivado de cambios y auditoría activa.

**Figura 1. Roadmap del producto de la unidad**

```mermaid
flowchart TB
    A["S7: Arquitectura e instancia"] --> B["S8: Usuarios, roles y privilegios"] --> C["S9: Almacenamiento y auditoría"] --> D["S10: Rendimiento"] --> E["S11: Particionamiento"] --> F["S12: Evaluación U2"]
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#111;
    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class A,B done;
    class C today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Arquitectura de la sesión

**Figura 2. Almacenamiento lógico, físico y auditoría**

```mermaid
flowchart TB
    subgraph LOG["Almacenamiento lógico"]
        TS["Tablespace TS_BOMERP"] --> SEG["Segmento: tabla VENTAS"]
        SEG --> EXT["Extents"]
        EXT --> BLK["Bloques"]
    end
    TS --> DF[("Datafile en /opt/oracle/oradata")]
    LGWR["LGWR"] --> REDO[("Redo logs: se reciclan")]
    REDO -->|"ARCHIVELOG: copia antes de reciclar"| FRA[("FRA en /opt/oracle/oradata/fra")]
    AUD["Políticas de auditoría unificada"] --> UAT[("UNIFIED_AUDIT_TRAIL")]
```

Lectura del diagrama: las tablas viven en tablespaces, que se guardan en datafiles del disco. Los cambios pasan por los redo logs, que se reutilizan en círculo; en modo `ARCHIVELOG`, cada redo lleno se copia a la FRA antes de reutilizarse, y eso permite recuperar hasta el último cambio. Las políticas de auditoría registran en una vista quién hizo qué.

### 2.2 Tablespaces, segmentos, extents y datafiles

**Tabla 2. Estructuras de almacenamiento**

| Estructura | Tipo | Qué es |
|---|---|---|
| Tablespace | Lógica | Contenedor con nombre donde se ubican tablas e índices |
| Segmento | Lógica | El espacio que ocupa un objeto (una tabla, un índice) |
| Extent | Lógica | Bloque de espacio contiguo que se asigna a un segmento cuando crece |
| Bloque | Lógica | La unidad mínima de lectura y escritura (8 KB por defecto) |
| Datafile | Física | Archivo del sistema operativo que guarda un tablespace |

Separar los datos de la aplicación en su propio tablespace permite controlar su crecimiento, su cuota y su respaldo por separado.

### 2.3 Redo logs, undo y archivelog

Los **redo logs** registran cada cambio para poder rehacerlo tras una caída; son un grupo de archivos que se usan en círculo. El **undo** guarda la versión anterior de los datos para poder deshacer una transacción y para que otras sesiones lean datos consistentes mientras alguien modifica. En modo **`ARCHIVELOG`**, cada redo log lleno se copia (se archiva) antes de reutilizarse; sin él, los cambios posteriores al último respaldo se pierden.

### 2.4 Auditoría de sentencias y de acceso

La **auditoría unificada** registra eventos en una sola vista, `UNIFIED_AUDIT_TRAIL`. Se configura con **políticas**: `CREATE AUDIT POLICY` define qué acciones auditar (sentencias sobre tablas, conexiones) y `AUDIT POLICY` la activa, para todos o para usuarios concretos. Cada registro guarda el usuario, la acción, el objeto, la hora y el código de retorno: un `0` es éxito; un `1031`, un permiso denegado.

### 2.5 Herramientas gráficas de administración

Enterprise Manager Express es la consola web integrada de Oracle, pero no está disponible en la base de datos de este contenedor. Las mismas vistas que consultas con SQL se pueden explorar con **SQL Developer para VS Code**, la extensión oficial de Oracle: muestra tablespaces, usuarios, roles y objetos sin escribir consultas.

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

**Actividad:** configuración guiada del almacenamiento, el archivado de cambios y la auditoría de BomERP (Producto de la sesión en 1.4).

**Propósito de la actividad:** dejar la base preparada para recuperarse hasta el último cambio (U3) y para responder quién hizo qué.

**Orientaciones metodológicas:** se configura por incrementos pequeños: un cambio, su verificación en el diccionario de datos y su efecto. Si te atrasas, copia de la guía lo que te falta y continúa con el grupo. Usa dos terminales: `bash` en el contenedor y `sqlplus`.

**Actividades para realizar:**

- **3.1** Verificar el punto de partida.
- **3.2** Crear el tablespace de la aplicación.
- **3.3** Mover `VENTAS` al tablespace nuevo.
- **3.4** Reconstruir los índices.
- **3.5** Revisar los redo logs y el undo.
- **3.6** Preparar la FRA dentro del volumen.
- **3.7** Activar el modo `ARCHIVELOG`.
- **3.8** Auditar las sentencias sobre ventas.
- **3.9** Auditar las conexiones y los accesos fallidos.
- **3.10** Explorar con una herramienta gráfica y conectar con ADS y LP2.
- **3.11** Documentar y subir el avance.

### 3.1 Verificar el punto de partida

```powershell
docker exec -it bomerp-oracle-dev sqlplus system/123456@localhost:1521/FREEPDB1
```

```sql
SET LINESIZE 200
SELECT TABLESPACE_NAME, CONTENTS, STATUS FROM DBA_TABLESPACES;
SELECT SEGMENT_NAME, SEGMENT_TYPE, TABLESPACE_NAME, ROUND(BYTES / 1024 / 1024, 1) AS MB
FROM DBA_SEGMENTS WHERE OWNER = 'BOM_VENTAS' ORDER BY BYTES DESC;
```

**Producto del paso:** los tablespaces de `FREEPDB1` y los segmentos de `BOM_VENTAS`, todos en `USERS`.

### 3.2 Crear el tablespace de la aplicación

**Necesidad:** separar los datos de la aplicación, con un límite de crecimiento.

```sql
CREATE TABLESPACE TS_BOMERP
    DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/ts_bomerp01.dbf' SIZE 100M
    AUTOEXTEND ON NEXT 50M MAXSIZE 1G;

SELECT TABLESPACE_NAME, FILE_NAME, ROUND(BYTES / 1024 / 1024) AS MB, AUTOEXTENSIBLE
FROM DBA_DATA_FILES WHERE TABLESPACE_NAME = 'TS_BOMERP';
```

La ruta del datafile se escribe **completa y dentro de `/opt/oracle/oradata`**: es la carpeta que `compose-dev.yml` monta como volumen. Un archivo fuera de ella se pierde al recrear el contenedor.

**Producto del paso:** `TS_BOMERP` con su datafile de 100 MB en `/opt/oracle/oradata/FREE/FREEPDB1/`.

**Error frecuente:** después de recrear el contenedor, `FREEPDB1` queda en `MOUNTED` con `ORA-01157: cannot identify/lock data file`. El datafile se creó sin ruta absoluta y quedó fuera del volumen. Recupera la PDB como `SYSDBA` con `ALTER DATABASE DATAFILE '<ruta>' OFFLINE DROP;` y `ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;`, y vuelve a crear el tablespace con la ruta correcta.

### 3.3 Mover `VENTAS` al tablespace nuevo

```sql
ALTER USER BOM_VENTAS QUOTA UNLIMITED ON TS_BOMERP;
ALTER TABLE BOM_VENTAS.VENTAS MOVE TABLESPACE TS_BOMERP;

SELECT INDEX_NAME, STATUS, TABLESPACE_NAME FROM DBA_INDEXES
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS';
```

**Producto del paso:** `VENTAS` en `TS_BOMERP` y todos sus índices (la clave primaria y los de S5) en estado `UNUSABLE`: mover una tabla cambia la dirección física de sus filas, y los índices apuntaban a las direcciones viejas.

**Error frecuente:** `ORA-01950: no privileges on tablespace 'TS_BOMERP'`. Falta la cuota de `BOM_VENTAS` sobre el tablespace: el dueño de la tabla necesita espacio en el destino.

### 3.4 Reconstruir los índices

**Necesidad:** devolver los índices a `VALID` antes de que el backend los use. Genera las sentencias con una consulta:

```sql
SELECT 'ALTER INDEX ' || OWNER || '.' || INDEX_NAME || ' REBUILD TABLESPACE TS_BOMERP;' AS SENTENCIA
FROM DBA_INDEXES
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS' AND STATUS = 'UNUSABLE';
```

Copia y ejecuta cada sentencia que devuelve, y verifica:

```sql
SELECT INDEX_NAME, STATUS, TABLESPACE_NAME FROM DBA_INDEXES
WHERE TABLE_OWNER = 'BOM_VENTAS' AND TABLE_NAME = 'VENTAS';
```

**Producto del paso:** todos los índices de `VENTAS` en `VALID` y en `TS_BOMERP`.

**Error frecuente:** el backend responde `500` en `GET /api/v1/ventas/{id}` con `ORA-01502: index ... is in unusable state`. Quedó un índice sin reconstruir; repite la consulta de este paso.

### 3.5 Revisar los redo logs y el undo

```sql
SELECT GROUP#, SEQUENCE#, ROUND(BYTES / 1024 / 1024) AS MB, MEMBERS, STATUS FROM V$LOG;
SELECT MEMBER FROM V$LOGFILE;
SELECT NAME, LOG_MODE FROM V$DATABASE;
SELECT TABLESPACE_NAME, CONTENTS FROM DBA_TABLESPACES WHERE CONTENTS = 'UNDO';
SHOW PARAMETER undo_retention
```

Los redo logs y el modo de archivado son del CDB completo: todas las PDB los comparten, por eso se ven igual desde `FREEPDB1`.

**Producto del paso:** los grupos de redo (uno `CURRENT`), sus archivos dentro de `/opt/oracle/oradata`, la base en `NOARCHIVELOG`, el tablespace de undo y su retención en segundos.

### 3.6 Preparar la FRA dentro del volumen

**Necesidad:** un lugar persistente donde archivar los redo logs. En la terminal `bash` del contenedor:

```powershell
docker exec -it bomerp-oracle-dev bash
```

```bash
mkdir -p /opt/oracle/oradata/fra
ls -ld /opt/oracle/oradata/fra
sqlplus / as sysdba
```

```sql
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = 10G SCOPE = BOTH;
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST = '/opt/oracle/oradata/fra' SCOPE = BOTH;
SHOW PARAMETER db_recovery_file_dest
```

**Producto del paso:** la FRA configurada en `/opt/oracle/oradata/fra`, dentro del volumen, con un límite de 10 GB.

### 3.7 Activar el modo `ARCHIVELOG`

**Necesidad:** que ningún cambio se pierda entre respaldos. El cambio exige reiniciar la instancia: detén antes el backend de LP2.

En la misma sesión `sqlplus / as sysdba`:

```sql
SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
SHOW PDBS
ARCHIVE LOG LIST
```

Fuerza un cambio de redo y comprueba que se archivó:

```sql
ALTER SYSTEM SWITCH LOGFILE;
SELECT SEQUENCE#, NAME, ARCHIVED FROM V$ARCHIVED_LOG ORDER BY SEQUENCE# DESC FETCH FIRST 3 ROWS ONLY;
```

**Producto del paso:** `Database log mode: Archive Mode`, `FREEPDB1` en `READ WRITE` (por el `SAVE STATE` de S7) y un archivo de redo archivado dentro de `/opt/oracle/oradata/fra`. Levanta de nuevo el backend.

**Error frecuente:** después del `STARTUP`, `FREEPDB1` aparece `MOUNTED` y el backend no conecta. Falta el `SAVE STATE` de S7: ábrela con `ALTER PLUGGABLE DATABASE FREEPDB1 OPEN;` y guarda su estado.

### 3.8 Auditar las sentencias sobre ventas

Conéctate otra vez a `FREEPDB1` como `system` (la auditoría de tus esquemas se configura en la PDB):

```sql
CREATE AUDIT POLICY POL_AUDITORIA_VENTAS
    ACTIONS INSERT, UPDATE, DELETE ON BOM_VENTAS.VENTAS,
            INSERT, UPDATE, DELETE ON BOM_VENTAS.DETALLE_VENTAS;
AUDIT POLICY POL_AUDITORIA_VENTAS;

SELECT POLICY_NAME, ENABLED_OPTION, ENTITY_NAME FROM AUDIT_UNIFIED_ENABLED_POLICIES
WHERE POLICY_NAME = 'POL_AUDITORIA_VENTAS';
```

Registra una venta desde la SPA o el backend de LP2 y consulta:

```sql
SELECT EVENT_TIMESTAMP, DBUSERNAME, ACTION_NAME, OBJECT_NAME, RETURN_CODE
FROM UNIFIED_AUDIT_TRAIL
WHERE UNIFIED_AUDIT_POLICIES LIKE '%POL_AUDITORIA_VENTAS%'
ORDER BY EVENT_TIMESTAMP DESC FETCH FIRST 5 ROWS ONLY;
```

**Producto del paso:** los `INSERT` sobre `VENTAS` y `DETALLE_VENTAS` registrados con `DBUSERNAME = BOMERP_APP` y `RETURN_CODE = 0`.

**Error frecuente:** `ORA-46401: No new traditional AUDIT configuration is allowed`. Se usó la sintaxis antigua `AUDIT ... BY ACCESS`; en esta versión solo se configura con políticas de auditoría unificada.

### 3.9 Auditar las conexiones y los accesos fallidos

```sql
CREATE AUDIT POLICY POL_SESIONES_APP ACTIONS LOGON, LOGOFF;
AUDIT POLICY POL_SESIONES_APP BY BOMERP_APP, BOMERP_REPORTES;
AUDIT POLICY ORA_LOGON_FAILURES;
```

Genera evidencia: conéctate como `BOMERP_REPORTES` con una clave equivocada, luego con la correcta, e intenta un borrado prohibido (S8):

```powershell
docker exec -it bomerp-oracle-dev sqlplus BOMERP_REPORTES/claveMala@localhost:1521/FREEPDB1
docker exec -it bomerp-oracle-dev sqlplus BOMERP_REPORTES/Reportes2027@localhost:1521/FREEPDB1
```

```sql
DELETE FROM BOM_VENTAS.VENTAS WHERE ID = 1;
EXIT;
```

Como `system`:

```sql
SELECT EVENT_TIMESTAMP, DBUSERNAME, ACTION_NAME, OBJECT_NAME, RETURN_CODE
FROM UNIFIED_AUDIT_TRAIL
WHERE DBUSERNAME = 'BOMERP_REPORTES'
ORDER BY EVENT_TIMESTAMP DESC FETCH FIRST 5 ROWS ONLY;
```

**Producto del paso:** un `LOGON` con `RETURN_CODE = 1017` (clave equivocada), un `LOGON` con `0` y un `DELETE` sobre `VENTAS` con `RETURN_CODE = 1031`: el intento quedó registrado aunque fue rechazado. Es la respuesta al caso de 1.6.

**Error frecuente:** la consulta no devuelve el evento recién generado. Espera unos segundos y repite la consulta; los registros de auditoría pueden escribirse con un breve retraso.

### 3.10 Explorar con una herramienta gráfica y conectar con ADS y LP2

En Visual Studio Code, instala la extensión **SQL Developer for VS Code** (de Oracle), crea una conexión a `localhost:1521/FREEPDB1` con `system` y explora el tablespace `TS_BOMERP`, los usuarios y roles de S8 y la vista `UNIFIED_AUDIT_TRAIL`.

**Tabla 3. Matriz de integración BD2, ADS y LP2**

| Configuración BD2 | Decisión ADS | Efecto en LP2 |
|---|---|---|
| `ARCHIVELOG` con FRA persistente | Disponibilidad y recuperación (U3) | Ninguna venta confirmada se pierde entre respaldos |
| Auditoría de ventas por usuario de base | Auditabilidad (atributo 2 de S1) | Las escrituras de `BOMERP_APP` quedan registradas, además del `X-Trace-ID` del backend |
| Auditoría de accesos fallidos | Seguridad | Un ataque de contraseña contra `BOMERP_APP` queda registrado |

**Reto para quien termina antes** (elige uno; no está resuelto en la guía):

1. Crea una política que audite solo las sentencias de `BOMERP_REPORTES` que fallan, con `WHEN 'SYS_CONTEXT(...)'`.
2. Agrega un segundo miembro a un grupo de redo dentro del volumen (multiplexación) y explica qué protege.
3. Calcula cuánto creció la FRA después de diez `ALTER SYSTEM SWITCH LOGFILE`.

**Producto del paso:** una captura de la herramienta gráfica y la matriz completada.

### 3.11 Documentar y subir el avance

Agrega en `bd2/` el script `12_almacenamiento_auditoria.sql` con el tablespace, el movimiento, la reconstrucción y las políticas, y documenta en el `README.md` el procedimiento de `ARCHIVELOG` (se ejecuta como `SYSDBA` dentro del contenedor).

```powershell
git add .
git commit -m "S9: tablespace, archivelog y auditoria unificada"
git tag s09
git push origin main --tags
```

**Producto del paso:** repositorio con el script reproducible y la etiqueta `s09`.

**Evidencia de aprendizaje:** tablespace con datafile persistente, tabla reubicada con índices válidos, base en `ARCHIVELOG` con un redo archivado, y la auditoría con una escritura del backend, un acceso fallido y un borrado rechazado.

## 4. Crea: actividad autónoma

Tiempo: 3h fuera del aula.

### 4.1 Actividad

Organiza el almacenamiento y la auditoría de la base de **tu proyecto**.

1. Crea el tablespace de tu aplicación con su datafile dentro del volumen persistente y mueve tu tabla transaccional.
2. Reconstruye los índices afectados y verifica que la aplicación sigue funcionando.
3. Revisa los redo logs y el undo, y activa el modo `ARCHIVELOG` con una FRA persistente.
4. Crea políticas de auditoría para tus tablas críticas, las conexiones y los accesos fallidos.
5. Genera y muestra evidencia de una escritura de la aplicación, un acceso fallido y una operación rechazada.

### 4.2 Propósito

Demostrar que puedes dejar la base de tu proyecto recuperable y auditable, sin seguir la guía paso a paso.

Esta actividad autónoma se desarrolla sobre el proyecto de fin de ciclo del equipo. El producto de la unidad se construye por acumulación de los avances de cada sesión; por eso, la evidencia de esta sesión debe incorporarse a la documentación del proyecto.

### 4.3 Indicaciones

Entrega un PDF con el siguiente nombre:

```text
S09_BD2_Equipo##_ApellidoNombre.pdf
```

Cada captura de pantalla del informe debe mostrar, sin recortar, el reloj del sistema (fecha y hora) y tu usuario o foto de perfil (Windows, VS Code o navegador) visibles en pantalla.

#### 4.3.1 Estructura del informe

**Datos del estudiante:** nombre, equipo, sesión, rol o aporte realizado, link de GitHub.

**Evidencia técnica:** capturas con una breve explicación, organizadas en los mismos bloques de la rúbrica (4.6).

**Error o hallazgo:** un error real diagnosticado.

**Reflexión técnica breve** (5 a 8 líneas):

```text
¿Qué se pierde en una caída si la base está en NOARCHIVELOG? ¿Por qué auditar también los intentos rechazados?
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
- El tablespace del proyecto tiene su datafile con ruta absoluta dentro del volumen persistente.
- La tabla movida tiene todos sus índices en `VALID`.
- La base está en `ARCHIVELOG` con la FRA dentro del volumen y al menos un redo archivado.
- Las políticas de auditoría están activas y hay evidencia de éxito, de acceso fallido y de operación rechazada.
- Los scripts y el procedimiento de `ARCHIVELOG` están documentados.
- Cada captura muestra reloj y usuario o perfil; las fechas son coherentes con los commits de GitHub.
- Incluye un error o hallazgo, la reflexión y el Anexo de feedback.

### 4.5 Preguntas de defensa

1. ¿Qué diferencia hay entre un tablespace y un datafile?
2. ¿Por qué los índices quedaron `UNUSABLE` al mover la tabla?
3. ¿Por qué la FRA y los datafiles deben estar dentro de `/opt/oracle/oradata`?
4. ¿Qué significa un `RETURN_CODE` de `1031` en la auditoría?

### 4.6 Rúbrica de evaluación

**Tabla 4. Rúbrica de evaluación**

| Criterio | Peso (%) | A (20 pts) | B (15 pts) | C (10 pts) | D (5 pts) | Nivel obtenido |
|---|---:|---|---|---|---|---:|
| 1. Tablespaces y datafiles* | 25 | Tablespace con datafile persistente, tabla movida e índices reconstruidos. | Tablespace correcto con índices sin verificar. | Datafile fuera del volumen. | Sin tablespace propio. | |
| 2. Redo logs, undo y archivelog* | 25 | Componentes revisados, `ARCHIVELOG` activo con FRA persistente y redo archivado. | `ARCHIVELOG` activo sin evidencia de archivado. | Solo revisados. | Sin revisión. | |
| 3. Auditoría de sentencias y de acceso* | 25 | Políticas activas con evidencia de éxito, fallo de acceso y operación rechazada. | Políticas activas con evidencia parcial. | Políticas creadas sin activar. | Sin auditoría. | |
| 4. Scripts reproducibles e integración* | 25 | Scripts en orden, procedimiento documentado y matriz con ADS y LP2. | Scripts con documentación parcial. | Pasos manuales sin documentar. | No se puede reproducir. | |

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

**Resumen breve:** los datos de la aplicación tienen su propio espacio persistente, los cambios se archivan antes de reciclarse y la base registra quién escribió, quién entró y quién intentó lo que no debía.

**Dinámica participativa:** cada estudiante lee una fila de su `UNIFIED_AUDIT_TRAIL` y el grupo deduce qué ocurrió.

**Metacognición:** ¿qué configuración de hoy habrías omitido sin el caso de 1.6?

**Proyección:** en S10 analizarás el rendimiento de la base con planes, estadísticas y los informes de carga de trabajo.

## Bibliografía

- Oracle. (s. f.). *Oracle Database administrator's guide: Managing archived redo log files and tablespaces*. https://docs.oracle.com/en/database/oracle/oracle-database/23/admin/
- Oracle. (s. f.). *Oracle Database security guide: Configuring audit policies*. https://docs.oracle.com/en/database/oracle/oracle-database/23/dbseg/
- Oracle. (s. f.). *Oracle SQL Developer for VS Code*. https://www.oracle.com/database/sqldeveloper/vscode/
